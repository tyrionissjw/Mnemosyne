---
title: "AI Agents and Applications MEAP V08 With LangChain, LangGraph, and MCP (Roberto Infante)"
source: "AI Agents and Applications MEAP V08 With LangChain, LangGraph, and MCP (Roberto Infante).pdf"
author: "Roberto Infante"
tags:
  - AI
  - Agent
  - LangChain
  - LangGraph
  - MCP
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 527
status: 精读完成
rating: 核心必复习
source_chars: 836985
---

# AI Agents and Applications（MEAP V08，Roberto Infante）

> [!abstract] 全书主线
> 一条清晰的能力阶梯：**会写提示词（Ch2） → 会用 [[LangChain]] 搭"引擎"（Ch3-4） → 会用 **LangGraph** 把引擎改造成 agentic 工作流（Ch5） → 会用 [[RAG]] 搭问答机器人（Ch6-7） → 掌握高级 RAG（Ch8-10） → 造真正的 [[Agent|AI Agent]] 与多智能体系统（Ch11-12） → 用 [[MCP]] 把外部世界接进来（Ch13） → 用 memory / guardrails 把它送上线（Ch14）**。
> 三个贯穿全书的统一约束必须记住：
> 1. [[上下文窗口]]是硬预算，几乎所有技术（分块、map-reduce、摘要记忆、压缩历史）都是在跟它做斗争。
> 2. **把 LLM 当分类器/路由器/查询生成器用**，比把它当知识库用更可靠——这是 Ch9-Ch12 反复出现的设计哲学。
> 3. 全书技术栈统一：**[[LangChain]]（链式编排 / LCEL）+ **LangGraph**（图与状态机）+ **LangSmith**（可观测）+ OpenAI `gpt-5-nano`（省钱默认模型）**。
>
> 版本说明：这是 **MEAP Version 8（2025，Manning）** 版，存在占位章节、未完成段落与前后不一致处（例如章节交叉引用编号、部分代码仅在仓库中），笔记中已逐处标明。

---

## 目录概览

| 部分 | 章 | 主题 | 起始页 |
|---|---|---|---|
| Part 1 Getting Started | 1 | Introduction to AI agents and applications | p7 |
| | 2 | Executing prompts programmatically | p33 |
| Part 2 Summarization | 3 | Summarizing text using LangChain | p73 |
| | 4 | Building a research summarization engine | p89 |
| | 5 | Agentic workflows with LangGraph | p132 |
| Part 3 Q&A Chatbots | 6 | RAG fundamentals with Chroma DB | p155 |
| | 7 | Q&A chatbots with LangChain and LangSmith | p183 |
| Part 4 Advanced RAG | 8 | Advanced indexing | p217 |
| | 9 | Question transformations | p262 |
| | 10 | Query generation, routing and retrieval post-processing | p294 |
| Part 5 AI Agents | 11 | Building tool-based agents with LangGraph | p343 |
| | 12 | Multi-agent systems | p378 |
| | 13 | Building and consuming MCP servers | p397 |
| | 14 | Productionizing AI agents: Memory, guardrails, and beyond | p422 |
| 附录 | A-E | LangChain 试玩 / Jupyter 环境 / 选模型 / SQLite / 开源 LLM | p451+ |

> [!tip] 阅读策略
> 第 1-2 章是概念与基本功（可以不跑代码看懂），**第 3-7 章必须手敲代码**（链式思维的形成期），**第 8-10 章是本书技术密度最高的部分**（高级 RAG 十几种检索变体），**第 11-14 章是本书的卖点**（agent + MCP）。复习时按 Ch5 → Ch11 → Ch13 这条"图 → 工具 → 协议"主线串。

---

## 第一部分 Part 1: Getting started with LLMs

> [!abstract] Part 1 主线
> 回答两件事：**LLM 应用到底有哪几种形态**（引擎 / 聊天机器人 / agent），以及**怎么跟 LLM 对话**（prompt engineering）。
> Part 1 的定位是"把兴奋变成工程"——先把 `chat.completions.create` 的原始返回结构、三种消息角色、few-shot、CoT 这些基本功练熟，后面所有章节都是在这套基本功之上做编排。

### 第 1 章 Introduction to AI agents and applications（p7）

> [!tip] 本章定位
> 框架章，全书地图。核心产出是一张"**LLM 应用三分法**"分类表和一张"**LangChain 九组件**"清单。
> 建议复习时能把 §1.1 的三类应用、§1.2.1 的九个组件、§1.5 的三种适配手段（prompt / RAG / fine-tuning）三张表默写下来。

本章覆盖：LLM 应用的核心挑战、[[LangChain]] 模块化架构与组件、引擎 / 聊天机器人 / agent 三种模式、prompt engineering 与 [[RAG]] 基础。

```text
LLM 应用复杂度来源（原文痛点清单，p15）
├─ 如何可靠地把自己的数据喂给模型，而不是把整篇文档粘进 prompt
├─ feature 变多后，prompt / chain / 集成如何保持可维护
├─ 如何在上下文长度限制与成本约束下保住准确率
├─ 多步工作流与外部 API 编排如何不写成脆弱胶水代码
└─ 上线后如何 evaluate / debug / monitor
```

#### 1.1 Building LLM-based applications and agents（p8）

LLM 擅长处理自然语言（理解、生成、抽取信息），因此适用于摘要、翻译、情感分析、语义搜索、聊天机器人、代码生成，并已进入教育、医疗、法律、金融等领域。

> [!note] 关键抽象：所有 LLM 应用的共同骨架
> 无论用例多不同，底层几乎都长同一张脸：**接收自然语言输入 → 处理非结构化数据 → 从一个或多个来源拉取额外上下文 → 打包进 prompt → 交给模型**。
> 这个"骨架一致性"正是 LangChain 这类框架得以抽象出通用组件的前提。

##### 1.1.1 LLM-based applications: summarization and Q&A engines（p8）

- **摘要引擎（summarization engine）**：把长文本压缩为简短摘要，结果可直接返回客户端，也可**入库供其他系统后续使用**；通常作为共享服务，通过 **REST API** 暴露给多个调用方。
- **Q&A 引擎**工作分两个阶段：

| 阶段 | 动作 | 关键产物 |
|---|---|---|
| **ingestion（摄取）** | 拉取文本 → 切分为 chunks → 用 embedding model 转成向量 | chunks 原文 + 向量一起存入 **vector store** |
| **query（查询）** | 用**同一个** embedding model 把问题转成向量 → 在向量库做语义搜索 → 取回最相关 chunks | 将 chunks + 原问题拼成 prompt 交给 LLM |

> [!info] 建议复习原书图表：第 9 页 - 图 1.1
> 一句话概括：摘要引擎表现为**后端共享服务**，多个外部系统通过 REST 调用它，摘要结果同时写回数据库供后续复用。
> 核心结论：**引擎形态的系统特征是被别的系统调用、无人类实时干预**——这是它与 chatbot 的分水岭。

> [!info] 建议复习原书图表：第 10 页 - 图 1.2
> 一句话概括：Q&A 引擎的 RAG 闭环——外部查询进来后被 embedding化，向量库检索相关文档，再连同问题一起喂 LLM 生成答案。
> 核心结论：**检索出来的上下文与用户问题在同一 prompt 内汇合**，这两个数据流必须复用同一个 embedding model，否则语义空间不一致会导致检索失效。

> [!note] DEFINITION：Embeddings（原文定义框，p9）
> Embeddings 是词、词元或更大文本单位（句子 / 段落 / 文档块）在高维连续空间（通常**数百到数千维**）中的向量表示，捕捉语义与句法关系。
> 它们在**预训练阶段**学到（任务是"根据上下文预测 token"），这使得模型既能编码单词也能编码更宽泛的语义，从而支撑推理、检索与语言理解。

> [!note] DEFINITION：[[RAG]]（原文定义框，p10）
> Retrieval-Augmented Generation：**LLM 的文本"生成"被从本地知识库（通常放在 vector store 里）在查询时"检索"到的额外上下文所"增强"**。
> 本书明确指出高级 RAG 集中在 **第 8、9、10 章** 三整章展开。

- **引擎不止于 Q&A**：还能以 **chain（预定义步骤序列）** 的形式调用外部工具——把自然语言指令翻译成 API 调用、拉取外部数据、再用 LLM 把结果解释成人可读格式。
- 引擎本质面向**系统级工作**：自动化流程、智能处理数据、缝合不同平台，替你吃掉检索 / 转换 / 编排这些脏活。

> [!warning] 易错点：engine 与 chatbot 的分界不是技术栈，是"有没有人类在环"
> 原文转折句（p11）："**一旦人类实时直接参与交互，游戏规则就变了**"——同样的技术，由人实时驱动时它就承担了对话角色，从纯自动化跨进 dialogue。别用"用了没用向量库"来判断二者。

##### 1.1.2 LLM-based chatbots（p11）

LLM 聊天机器人 = 智能助手，支持持续的自然对话，追求**有用且安全**。要点：

| 要点 | 说明 |
|---|---|
| 强依赖 prompt 设计 | 清晰的指令塑造模型行为，防止无关、不准确、不安全的回答 |
| **role-based messaging** | 现代 chat API（如 OpenAI）支持 `system` / `user` / `assistant` 三种角色，用来定义人格并跨轮次保持一致行为 |
| 事实性上下文来源 | 常从 vector store 等本地知识源拉资料，把"对话流畅"与"领域落地"结合 |
| **conversation memory** | 通过跟踪历史轮次保持连贯与个性化 |
| memory 的硬约束 | 受限于模型 **context window**；窗口变大有帮助，但许多系统仍**压缩或摘要历史**以兼顾上限与成本 |
| 常见专项 | 摘要、问答、翻译；可只基于用户输入回答，也可结合存储知识 |

> [!info] 建议复习原书图表：第 11-12 页 - 图 1.3 / 图 1.4
> 一句话概括：摘要聊天机器人在摘要引擎之上叠加了对话管理与上下文感知层；图 1.4 的时序图演示用户通过多轮要求把摘要"改短 / 改写"。
> 核心结论：**交互性（interactivity）是 chatbots 相对 engines 的唯一本质差异**——允许实时精炼结果，形成协作式产出。

##### 1.1.3 AI agents（p13）

> [!note] [[Agent|AI Agent]] 定义（p13）
> 一个与 LLM 协同执行**多步任务**的系统，通常涉及**多数据源、分支逻辑、自适应决策**。
> 与简单 pipeline 的区别：**agent 有一定自主性**——它遵循你设定的约束，但**自己决定下一步做什么**。

**每一步的循环**：向 LLM 请教该用哪些工具 → 执行工具 → 处理结果 → 进入下一步，直到产出完整方案。数据来源可能同时包括结构化（数据库、API）与非结构化（文档、网页）。

**旅行 agent 示例（p13-14，图 1.5，四步）**：

1. Agent 向 LLM 发 prompt，让它为请求挑选**最相关的工具**（航班 / 酒店 / 租车供应商、天气预报服务、内部度假优惠数据库）。
2. 开发者编写的 prompt 列出了**可用工具及其描述**；LLM 据此**选择工具并生成所需的查询**——如对内部库生成 **SQL**、对外部供应商生成 **REST API 调用**。
3. Agent **执行查询**、收集结果，再向 LLM 发一个 prompt，内容包含**原始请求 + 收集到的数据**。
4. LLM 返回包含全部预订的**度假方案摘要**，Agent 把它交回预订网站。

> [!info] 建议复习原书图表：第 14 页 - 图 1.5
> 一句话概括：外部系统发自然语言请求 → agent 让 LLM 选工具并生成技术专用格式的查询 → agent 执行并回收结果 → 再连同原请求交回 LLM → 得到完整度假包摘要并转发客户端。
> 核心结论：**LLM 在 agent 里扮演的不是"回答者"而是"决策者与格式翻译器"**——生成 SQL/REST 这类结构化查询才是它的主要工作。

> [!warning] 原文瑕疵（显式标注，p14）
> p14 的 NOTE 正文说"如 figure 1.8 所示"，但该 NOTE 紧跟图 1.5，前面并未出现 1.6-1.8 之外的对应图。MEAP 稿交叉引用编号有误，**按上下文应指图 1.5**。

> [!note] NOTE 要点（p14）：三种重要补充
> 1. agent 与 LLM 之间**可能有多次迭代**才产出最终答案。
> 2. 图 1.5 只是**众多可行架构之一**；另一种典型设计是**一组更细粒度的 agent 由一个 supervisor agent 统筹**——本书 Ch11-13 展开。
> 3. **human-in-the-loop（HITL）**在金融 / 医疗等高风险领域是标配：在下发前让人复核关键动作（审批交易、确认医疗建议；旅行示例中则是让用户确认行程）。

- 参与方：OpenAI、Google、Amazon，以及 LangChain、LlamaIndex、Pydantic 等独立开发者都在推 agent SDK。
- **本书只专注 LangGraph**（LangChain 的专用 agent 框架）：提供预置 agent / orchestrator 类与开箱即用的工具集成，Ch11-13 动手实践。
- **[[MCP]] 的引爆点（p15）**：Anthropic 提出 Model Context Protocol 后，兴趣进一步加速。MCP 定义了一套标准，让服务通过 **MCP server** 暴露工具，agent 通过 **MCP client** 访问，**就像访问本地组件一样容易**。
  - 核心价值：**把集成负担转移给服务方**，开发者只需专心做 agent。
  - 自 **2024 年底**发布后迅速成为**事实标准**，被 OpenAI、Google 等大厂采纳，数千个工具可通过公共 MCP 门户访问。Ch13 讲。

> [!tip] 记忆锚点
> **agent = LLM 的多轮决策循环 + 工具执行 + 可选人在环**。把它和 §1.1.1 的"引擎（chain，固定步骤）"对比记忆：**chain 的步骤是人写死的，agent 的步骤是模型选的**。

#### 1.2 Introducing LangChain（p15）

LangChain 要解决的痛点（原文五问，p15）：自己的数据如何可靠入模型、feature 增长如何保持可维护、上下文限制与成本如何两全、多步工作流如何不写成脆弱胶水代码、上线后如何评估调试监控。

> [!note] 核心论断
> 没有框架时，开发者会**反复重写同一套管线**：load data → split → embed → store → retrieve → prompt。演示能跑，但**无法扩展**。
> LangChain 把这些通用模式标准化为**模块化、可组合**的组件：**loaders、splitters、embeddings、retrievers、vector stores、prompt templates**；再由 **LCEL（LangChain Expression Language）** 与 **Runnable 接口**把这些部件一致地串起来。

**三条设计原则（p16）**：

| 原则 | 含义 | 实际收益 |
|---|---|---|
| **modularity（模块化）** | 组件遵循标准接口 | 换 LLM、换向量库、加数据源**无需重写整个应用** |
| **composability（可组合）** | 多个组件可拼成 chain 或 agent 工作流 | 现实任务可按需组装，agent 能动态选工具 |
| **extensibility（可扩展）** | 默认实现之外可继承替换 | 支持自定义逻辑 / 第三方集成，**避免锁定、促进互操作** |

> [!tip] 可迁移性论据（p16）
> 竞争框架（LlamaIndex 等）用相似方式解决相似问题，**一旦理解了这套模式，可以迁移到任何未来的技术栈**。学 LangChain 不只是学一个库。

##### 1.2.1 LangChain architecture（p16）

> [!info] 建议复习原书图表：第 17 页 - 图 1.6
> 一句话概括：Document Loader 导入数据 → Text Splitter 切块 → Embedding Model 向量化 → Vector Store 存储 → Retriever 检索给 LLM；旁挂 LLM Cache（复用历史请求）与 Output Parser（格式化输出）。
> 核心结论：**这条流水线的每一步都可替换**，而向量erd检索的分支之外，graph database 可作为"关系型补充"接入——这是 Ch10.5 图数据库查询的伏笔。

**九大组件逐个拆解（原文对照图 1.6 编号，p18-19）**：

| # | 组件 | 作用与要点 |
|---|---|---|
| 1 | **Document loaders** | 从各类数据源抽取数据，转成 **Document** 对象。Document 是系统处理的基本实体 |
| 2 | **Text splitters** | 把文本切成更小的 Document 实例（chunks）。**存在意义：突破 context window 上限**。在 Q&A 的 ingestion 阶段，原文先切分再经 embedding 索引入向量库 |
| — | **Document** | LangChain 的基础数据结构，**同时封装 content 与 metadata**（如 PDF 抽取的文本 + `{source_file, page_number}`）。大文本经 Text Splitter 切成多个 Document，便于分块处理 |
| 3 | **Embedding models** | 通过 wrapper 支持主流 embedding model，把语义转成数值向量 |
| 4 | **Vector stores** | 专用数据库，高效检索 Document。**按 embedding 索引**：查询时拿 query 向量与 chunk 向量比对，取回最相似的 embeddings 及其 chunks。可作为**私有数据的离线知识库** |
| — | **Knowledge Graph databases** | **非架构关键组件**，但 LangChain 提供图数据库 client wrapper（实体 + 关系以图形式存储） |
| 5 | **Retrievers** | 从 vector store、关系型数据库乃至 Neo4j 等复杂存储中高效取回 Document 列表 |
| 6 | **Prompts** | Prompt template：可复用结构，运行时用输入动态填充成 prompt 实例。输入可来自用户或向量库。**可在模板里加 examples → few-shot learning** |
| 7 | **LLM Cache** | 可选组件，减少 LLM 调用，对已问过的问题立即返回，降本增效 |
| 8 | **LLM / ChatModel** | LLM 或 chat model 的接口层。支持 OpenAI、Cohere、HuggingFace 等，**并支持 Fake LLM 用于单元测试** |
| 9 | **Output Parser** | 把 LLM 的自然语言响应转成结构化格式（如 JSON），便于应用进一步处理 |

> [!note] 两种组织形态（p19）
> - **Chain**：指导 LangChain 处理流程的**复合编排**，针对特定用例、由上述组件按**顺序**组成。
> - **Agent**：管理**动态工作流**，是对顺序 chain 的扩展；处理过程可根据用户输入或组件输出自适应。动态工作流里的资源在多数框架文档中叫 **"tools" 或 "plugins"**，所有工具的集合叫 **"toolkit"**。
>
> LangChain 的设计支撑三类应用：**summarization & query services / chatbots / agents**。

> [!warning] 易错点：组件说明文字里的编号引用错了
> p18 原文写 "A detailed description of each component follows below (it references the numbering in **figure 1.1**)"，但实际编号体系来自**图 1.6**。MEAP 稿笔误，复习时以图 1.6 为准。

#### 1.3 LangChain core object model（p20）

- 对象模型按**类层次结构**组织：从抽象基类派生多个具体实现，全部围绕核心实体 **Document**。
- 主要类族：**Document / DocumentLoader / TextSplitter / VectorStore / Retriever**。
- 第三方集成覆盖面广，官方有完整集成清单；另有 **LangChain Hub**——社区驱动的可复用组件仓库（prompts / chains / tools）。

> [!info] 建议复习原书图表：第 21 页 - 图 1.7
> 一句话概括：围绕 `Document` 核心实体的类层次——loader **生成** Document、splitter 把它切成 **Document 列表**、vector store **存储** Document、retriever **取回** Document。
> 核心结论：**Document 是贯穿摄取到检索的唯一数据载体**，理解它就理解了 LangChain 一半的对象模型。

> [!info] 建议复习原书图表：第 22 页 - 图 1.8
> 一句话概括：语言模型侧的对象模型，含 `PromptTemplate` 与 `PromptValue`，以及它们如何挂到 LLM 接口上。
> 核心结论：语言模型侧的类层次**比 Document 侧复杂**，因为 prompt 存在多种载体形式（string / chat messages）需要 `PromptValue` 统一抽象。

> [!note] Runnable 接口（p20，本书反复使用的核心概念）
> 从 loader 到 LLM，**许多组件共享 Runnable 接口**，因此可以被一致地组合与链式调用，从而实现高度模块化工作流。配合 **LCEL** 使用（后续章节展开）。

> [!warning] IMPORTANT 阅读本书的前置条件（原文 p23）
> 全书示例主要使用 **OpenAI 的 `gpt-5` 系列**模型。运行前需注册 OpenAI 账号并**绑定借记卡/信用卡**（见 Appendix A）。
> **绝大多数示例跑在 `gpt-5-nano`（该系列最便宜模型）上，做完本书全部练习总花费应低于 5 美元。**
> 想更准可自行切 `gpt-5-mini` / `gpt-5`。

#### 1.4 Typical LLM use cases（p23）

| 用例 | 说明与真实案例 |
|---|---|
| **文本分类与情感分析** | 新闻归类、依据情绪推荐股票。GoDaddy 用 LLM 自动分类客服工单（"LLM From the Trenches: 10 Lessons Learned Operationalizing Models at GoDaddy"） |
| **自然语言理解与生成** | 识别主旨、按长度/语气/术语生成摘要。Duolingo 用 AI 加速课程制作（"How Duolingo Uses AI to Create Lessons Faster"）。摘要详见 **Ch3、Ch4** |
| **语义搜索** | 基于**意图与上下文**而非关键词检索。Picnic 超市 App 用 LLM 强化菜谱搜索。**Ch6-7 深入，Ch8-10 高阶** |
| **自主推理与工作流执行** | 例如规划一整套度假行程。**Ch12 用 LangGraph 实现** |
| **结构化数据抽取** | 从财报、新闻等非结构化文本中抽取实体及关系 |
| **代码理解与生成** | 分析代码找问题、建议改进、按指令生成函数/类/整应用。代表：GitHub Copilot、Cline AI、Cursor、Windsurf；CLI 类的 Claude Code、OpenAI Codex |
| **个性化教育与辅导** | Khan Academy 的 **Khanmigo** |

> [!note] 承上启下（p24）
> 上述用例假设 LLM 本身能胜任。但现实任务常涉及模型训练之外的特定领域——**如何让 LLM 满足特定业务需求？** 这就是 §1.5 的三种适配手段。

#### 1.5 How to adapt an LLM to your needs（p24）

三种手段：**prompt engineering → [[RAG]] → fine-tuning**（成本与复杂度递增）。

##### 1.5.1 Prompt engineering（p24）

- **Prompt** 可以简单到一条命令，也可以复杂到带示例和上下文的一大段指令。
- Prompt engineering = **设计这些输入，使模型理解任务并产出有用、准确的响应**。做得好可以引导行为、适配领域需求，甚至处理模型并未专门训练过的问题。
- 常用技术：**in-context learning**——模型**直接从 prompt 里的示例中推断规律，无需微调**。
- 工程实践：prompt 通常组织成**模板**（固定指令 + 可变字段），继而衍生 **few-shot prompting**（塞几个例子教模型泛化）。

> [!note] 为什么 prompt engineering 常常就够了（p25）
> 精心编写的 prompt 能"哄"出高质量、带领域感的输出而**不需要额外训练数据**。典型用法：聊天机器人把**最近若干轮对话**嵌进 prompt，让模型维持上下文、产出连贯多轮回复。
> 它的局限：**需要把答案落在用户特有或企业数据上时不够用**——这时自然过渡到了 RAG。

##### 1.5.2 Retrieval Augmented Generation (RAG)（p25）

- 做法：把自有文档**摄取 → 切块 → embedding 模型向量化 → 存入向量 DB**，查询时取回相关上下文加入 prompt。
- 这使得文本比较**按语义相似度而非字面精确匹配**进行。

> [!info] 建议复习原书图表：第 26 页 - 图 1.9
> 一句话概括：文档集合 → 切分为 chunks → 全部转为向量 → **chunks 文本与其向量双双入库**。
> 核心结论：**必须同时存原文和向量**——检索只用到向量，但最终送给 LLM 的是原文 chunk，二者缺一不可。

**RAG 三大收益（原文三点，p26）**：

1. **Efficiency（效率）**：不必把整篇文档交给模型，只取关键 chunks——输入更精简、**降低 token 成本**、留在上下文限制内。
2. **Accuracy（准确）**：响应**落在真实数据上（grounded）**，减少幻觉风险。Ch6 会讲**让 LLM 引用来源**，进一步提升透明度与信任。
3. **Flexibility（灵活）**：换 embedding 模型、retriever、vector store 即可适配不同领域与需求。

> [!note] DEFINITION：Grounding（p26）
> 通过**编写包含可信知识源上下文的 prompt** 来"落地"LLM，确保其回答基于已核实事实，而非纯靠可能过时或不可靠的预训练知识。

> [!note] DEFINITION：[[幻觉]] Hallucination（p27）
> LLM 生成**不正确、误导性或编造**的响应。成因：训练数据质量差，或缺乏足够信息来准确作答。
> **根因在自回归本性**：即使缺少相关内容，LLM 仍会试图生成回答，于是**用听起来合理但错误的信息"填空"**。

> [!warning] 易错点：RAG 不是"检索完就安全了"
> 原文明确要求：为了让 RAG 可靠，**prompt 必须显式指令 LLM 只依赖检索到的上下文**。此外 LangChain 支持 **guardrails 与 validators** 强化安全行为；高风险场景**人工复核仍是最好的兜底**（呼应 Ch14 guardrails）。

##### 1.5.3 Fine-tuning（p27）

- 定义：让预训练 LLM 在特定任务/领域表现更好——**在一批精选样本上训练**，让模型掌握所需的**风格、术语、推理模式**。
- 门槛已降低：OpenAI fine-tuning API 与多个开源工具包，只需**上传数据集 + 少量配置**；[[LoRA]] 等参数高效微调（PEFT）方法进一步降低了成本与复杂度。**instruction tuning** 与 [[RLHF]] 让模型更可靠地遵循指令，但工程与基础设施要求更高。

> [!note] 收益与代价
> **收益：效率**——一旦吸收了领域知识，就不必在每个 prompt 里塞长指令或示例，模型"知道"该怎么答。
> **代价**：高质量数据集的准备耗时且需要专业知识；训练跑起来要 GPU，**成本高**。

> [!note] 关键引用：RAG 常常胜过微调
> Heydar Soudani、Evangelos Kanoulas、Faegheh Hasibi，《Fine-Tuning vs. Retrieval-Augmented Generation for Less Popular Knowledge》：**RAG 通过在运行时动态提供上下文，往往优于微调，并重训成本更低**。
> 但高度专业领域（医疗、法律、金融）微调仍然宝贵——能捕捉通用模型难以企及的行话与工作流。代表模型：**BioMistral**（生物）、**LexiGPT**（LexisNexis 法律）、**BloombergGPT**（金融）、**Claude Code**（代码）。

> [!tip] 本书范围声明（重要）
> **本书不讲微调**（原话 p28）：因为我们聚焦"构建 AI agents 与 applications"，而不是"创建或修改模型本身"。复习时不要在本笔记里找 LoRA / RLHF 的实现细节。

#### 1.6 Which LLMs to choose（p28）

模型分为**专有（订阅 / 按量付费 API）**与**开源（可自托管）**两类；多数提供 REST API 与聊天界面，并有多种尺寸变体。LangChain 通过标准化接口让你**几乎不改代码就换模型**。

**三大权衡维度**：

| 维度 | 规律 |
|---|---|
| **Accuracy（准确）** | 通常**模型越大越准**（训练数据更多），但推理更慢更贵（厂商按每百万 token 收溢价） |
| **Speed（延迟）** | 小模型更快，适合聊天机器人等交互场景，**代价是准确率下降** |
| **Cost（成本）** | 推理成本与模型尺寸直接挂钩；大模型 token 单价高，小模型适合规模化 |

> [!warning] 反直觉结论（p28）
> **"最好的"模型很少是最大的或最便宜的**，而是匹配应用需求的那一个。客服机器人偏重速度与成本，法律文档分析则宁愿付高价买准确率。

**额外六个考量（p29）**：

| 考量 | 要点 |
|---|---|
| **Model purpose** | 通用任务（摘要/翻译/分类）主流模型（GPT、Gemini、Claude、Llama、Mistral）都行；代码生成选领域微调过的 **Code Llama、Claude Code** |
| **Context window size** | 长窗口可处理更长 prompt 与文档；**有些模型支持数百万 token，许多标准 API 上限在 128K–256K**。窗口变大同时抬高成本与处理开销 |
| **Multilingual support** | 多语言看训练覆盖：**Qwen、Llama** 覆盖面广；部分 **Gemma** 版本专精亚洲语言 |
| **Instruction vs. reasoning models** | **指令模型**（GPT-5 Mini、Gemini Pro）擅长"已知步骤"；**推理模型**（GPT-5 Thinking、Gemini Thinking）擅长"自己想怎么解"。推理模型更强但**更慢更贵**，权衡同 accuracy/speed/cost |
| **Open source vs. proprietary** | 开源（Llama、Mistral、Qwen、Falcon）给隐私、可控、部署灵活；专有 API 上手快、效果顶尖，但长期可能变贵 |

> [!note] 混搭策略（p29，本书自己的实践）
> **不同任务用不同模型**是常见最有效策略。示例组合：用 **GPT-5 Nano 做快速摘要**、**GPT-5 Mini 做答案合成**、**完整 GPT-5 做复杂查询路由**——在整个系统层面平衡准确率、速度与成本。

#### 1.7 What You'll Learn from this Book（p29）

路线图（原文叙述，浓缩为六步）：

1. 先用 ChatGPT **交互式**做 prompt engineering，再切到 **REST API 的程序化访问**——这些练习是全书项目的骨架。
2. 用 LangChain 构建**两类应用**：custom engines（摘要、Q&A 系统）与 chatbots（对话流畅 + 知识检索）。每个项目小而自洽，但**统一采用旅游业（travel industry）主题**，便于理解概念如何在同一领域内自洽组合。
3. 再用 **LangGraph** 构建 **AI agents**——编排多步工作流、协调工具、做自适应决策。
4. agent 的教学法是**从一个简单 Python 脚本起步逐步扩展**，每次扩展分叉出一个能力（工具使用 / 规划 / 记忆），避免一次性压过来太多概念。
5. 深入 [[RAG]]：用短小聚焦的脚本讲概念，有些独立，有些逐步精炼成更高级的工作流。
6. 虽然示例面向 OpenAI 模型以求"快速见效"，也会教你用 Appendix E 列出的推理引擎跑开源模型，做出**低成本、注重隐私、完全自控**的应用。

> [!tip] 生命周期视角
> 除了构建，本书覆盖完整生命周期：**用 **LangSmith** 调试监控与精炼、用 LangGraph 编排复杂工作流、并给出生产部署最佳实践以确保可扩展与可维护**。

#### 1.8 Recap on LLM terminology（p30）

> [!note] 表 1.1 LLM Application Glossary（p31，建议全表背诵）

| Term | Definition |
|---|---|
| LLM | 在海量文本上训练的大语言模型，可执行理解、生成、摘要等任务 |
| Embedding | 词/词元在高维空间的数值向量表示，捕捉语义与句法含义 |
| Embedding Model | 把文本转成向量的模型，用于 LangChain 中的高效处理与检索 |
| Vector Store | 专用于存储与检索文档向量表示、支持高效搜索的数据库 |
| Prompt | 引导 LLM 的请求，通常由模板与用户输入构成，用于特定任务 |
| Prompt Engineering | 设计有效 prompt 以引导 LLM 生成准确响应的技艺，依赖反复试验与打磨 |
| Completion | LLM 给定 prompt 后基于其文本预测能力生成的响应 |
| LLM-Based Engine | 用 LLM 做摘要/分析等任务的后端服务，为其他应用提供语言处理能力 |
| LLM-Based Chatbot | 使用 LLM 的聊天机器人，通过 prompt 与指令优化交互，兼顾安全与相关性 |
| RAG | 检索增强生成：把 LLM 输出与本地知识库检索到的上下文结合以提升准确率 |
| Grounding | 给 LLM 提供来自可信源的已核实上下文，以保证响应可靠 |
| Hallucination | 缺乏足够上下文或依赖低质数据时，模型生成错误/编造信息的倾向 |
| LLM-Based Agent | 编排复杂工作流的自主系统，协调**包括 MCP server 托管的远程工具**在内的多工具与数据源，通过与语言模型交互执行多步任务 |
| Fine-Tuning | 在样本上训练，使预训练 LLM 适配特定任务，增强领域知识 |

#### 1.9 Summary（p31）

- LLM 已迅速演化为现代应用的核心构件，支撑摘要、语义搜索、对话助手等任务。
- 没有框架时团队总在不断重造轮子——LangChain 通过把 ingestion / embeddings / retrieval / orchestration **标准化为模块化可复用组件**来解决。
- LangChain 的模块化架构建立在 **loaders、splitters、embedding models、retrievers、vector stores** 之上，使得摘要与 Q&A 引擎构建变直接。
- 对话场景比静态 pipeline 要求更高：LLM 聊天机器人**在引擎之上扩展了对话管理与记忆**。
- 超越聊天机器人，**AI agents 是最先进的一类 LLM 应用**；它们在 LLM 引导下编排多步工作流与工具，**LangGraph** 让这件事变得实用且可维护。
- [[RAG]] 是让 LLM 输出**落在外部知识上**的基础模式，提升准确率、减少幻觉与 token 成本。
- Prompt engineering 仍是塑造 LLM 行为的关键技能；当 prompt 不够用时，RAG 乃至微调可以进一步扩展能力。

> [!question] 自测
> 1. 引擎 / 聊天机器人 / agent 三者的分界线分别是什么？（答 Organizations：有无人类实时交互；chain 步骤固定 vs 模型自选）
> 2. LangChain 九组件里，哪三个属于"摄取侧"、哪三个属于"检索侧"？
> 3. grounding 与 hallucination 的定义差别？为什么自回归必然导致幻觉？
> 4. 本书为什么不讲微调？它引用的那篇论文名字叫什么？

---

### 第 2 章 Executing prompts programmatically（p33）

> [!tip] 本章定位
> 全书唯一一章"纯 prompt"。核心比喻（原文 p33）：**给 LLM 写 prompt 就像给一位才华横溢但缺乏经验的同事指路——越清晰、越具体，结果越好。**
> 本章要产出四件东西：① 用 OpenAI SDK 直连跑通一次调用；② 用 LangChain `ChatOpenAI` 做同样的事；③ 用 `PromptTemplate` 参数化；④ 掌握 one-shot / two-shot / few-shot / CoT 四种增强技巧。

本章覆盖：prompt 与 prompt engineering、不同种类 prompt 及其结构、用 one/two/few-shot learning 增强响应、与 ChatGPT / OpenAI API 结合的示例。

#### 2.1 Running prompts programmatically（p34）

- LLM 应用依赖精心制作的 prompt 生成 completion，再把结果交给 chain 的下一环；**LangChain 中的 prompt 是程序化构造并发送的**，不像在 ChatGPT 里手工输入。
- 前置两步：**① 有 OpenAI API key；② 会创建 Python Jupyter notebook 环境**（分别见 Appendix A 的 "Creating an OpenAI key" 与 Appendix B）。

##### 2.1.1 Setting up a Jupyter Notebook environment for this chapter（p34）

Windows 命令行操作步骤（原文命令，p34-35）：

```powershell
# 1) 新建项目目录（或直接克隆本书仓库 https://github.com/roberto-inf/building-llm-applications），进入 ch02
C:\Github\building-llm-applications>cd ch02
C:\Github\building-llm-applications\ch02>

# 2) 创建并激活 venv 虚拟环境（激活后提示符前缀变成 (env_ch02)）
C:\Github\building-llm-applications\ch02>python -m venv env_ch02
C:\Github\building-llm-applications\ch02>.\env_ch02\Scripts\activate
(env_ch02) C:\Github\building-llm-applications\ch02>

# 3) 按 requirements.txt 安装（务必装同一版本，避免后续版本冲突）
(env_ch02) C:\Github\building-llm-applications\ch02>pip install -r requirements.txt

# 4) 启动 notebook
(env_ch02) C:\Github\building-llm-applications\ch02>jupyter notebook
```

- 几秒后浏览器会在 `http://localhost:8888/tree` 打开。
- 新建 notebook：`File > New > Notebook`，然后 `File > Rename …` 命名为 **`02-prompt_examples.ipynb`**。

> [!info] 建议复习原书图表：第 36 页 - 图 2.1
> 一句话概括：演示 Jupyter 里 File > New > Notebook 建新 notebook 并重命名为 prompt_examples.ipynb。
> 核心结论：无。这是**环境操作图**，重点是记住 `Shift + Enter` 执行单元格这一快捷键。

> [!tip] TIP（原文 p36）
> 不熟悉 Jupyter 的话记住：**Shift + Enter** 执行当前 cell。

##### 2.1.2 Minimal prompt execution（p36）

第一个 cell——导入库并**安全地**取 key（原文强调：**绝不能硬编码，否则可能被盗用**）：

```python
from openai import OpenAI
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
```

> [!tip] 交互细节
> 输入 API key 时**只需按 Enter**（不用 Shift）。这也是 `getpass` 相对于 `input()` 的价值：不在回显区与 notebook 输出里留下明文。

设置 client 并发起首次调用（p37）：

```python
client = OpenAI(api_key=OPENAI_API_KEY)
prompt_input = """Write a coincise message to remind 
users to be vigilant about phishing attacks."""
response = client.chat.completions.create(
    model="gpt-5-nano",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": prompt_input}
    ] 
)
print(response)
```

**真实返回结构（原样保留，p37）——这是理解 token 计费的关键样本**：

```text
ChatCompletion(id='chatcmpl-CFkN43Xs80ohhDJVIDeRUSID8RXNo', choices=
[Choice(finish_reason='stop', index=0, logprobs=None,
message=ChatCompletionMessage(content='Be vigilant against phishing: verify the
sender, hover over links to check URLs, don't click suspicious attachments or
share passwords, and report anything suspicious to IT.', refusal=None,
role='assistant', annotations=[], audio=None, function_call=None,
tool_calls=None))], created=1757869206, model='gpt-5-nano-2025-08-07',
object='chat.completion', service_tier='default', system_fingerprint=None,
usage=CompletionUsage(completion_tokens=553, prompt_tokens=32, total_tokens=585,
completion_tokens_details=CompletionTokensDetails(accepted_prediction_tokens=0,
audio_tokens=0, reasoning_tokens=512, rejected_prediction_tokens=0),
prompt_tokens_details=PromptTokensDetails(audio_tokens=0, cached_tokens=0)))
```

> [!note] 从这段输出能读出来的五件事（必须会）
> 1. 取正文的标准写法是 `response.choices[0].message.content`。
> 2. `model` 返回的是**带日期快照的具体版本**：`gpt-5-nano-2025-08-07`，不是你传入的 `gpt-5-nano`。
> 3. `finish_reason='stop'` 表示正常结束（其他常见值 `length` = 撞上下文/长度上限，`tool_calls` = 要调工具 —— Ch11 会大量出现后者）。
> 4. `tool_calls=None` / `function_call=None`：**工具调用字段就藏在这里**，这是 function calling 到 tool calling 演进的物理载体（§11.2.1）。
> 5. **`usage` 是成本晴雨表**：本例 `prompt_tokens=32`、`completion_tokens=553`、`total_tokens=585`。注意 `reasoning_tokens=512`——**思考消耗的 token 占了输出的 92%**，推理模型的 hidden reasoning tokens 是按 output token 计费的。

```python
print(response.choices[0].message.content)
# Be vigilant against phishing: verify the sender, hover over links to check URLs,
# don't click suspicious attachments or share passwords, and report anything
# suspicious to IT.
```

> [!note] NOTE（原文 p38）：为什么用三引号
> `"""` 允许你以非常可读的方式写**跨多行文本块**，无需插入 `\n`——**非常适合承载 prompt**。

> [!note] 侧边栏：`chat.completions.create`（p38-39）
> 属 OpenAI **Completions API**，是与 OpenAI LLM 交互的**主要方式**。参数：
> - **model**：可用 `gpt-5`（最准但**最慢最贵**）、`gpt-5-mini`（速度/准确/成本均衡的中庸之选）、`gpt-5-nano`（**最快最便宜**，某些任务准确率较低）。详见 <https://platform.openai.com/docs/models>。
> - **messages**：prompt 以消息列表表达，每条含 **role**（`system` / `user` / `assistant`）与 **content**（要遵循的指令或文本）。此格式遵循 OpenAI 的会话输入约定。

> [!warning] 重要取舍：为什么本书用 Completions API 而不是 Responses API（p39）
> 原文承认 **Responses API 现已是 OpenAI 首选接口**（尤其面向 agent 工作流），**但本书主要用 Completions API**（常通过 LangChain 的 `ChatOpenAI` wrapper 间接调用）。
> **理由：Completions 不仅被 OpenAI 模型支持，也被大量开源 LLM 支持，给你更大灵活性。**
> Responses API 会在 **Ch11** 讲 agent 时再回来。复习时注意：这是本书刻意做出的可移植性取舍，不是遗漏。

#### 2.2 Running prompts with LangChain（p39）

前提：按 §2.1 装了 `langchain` 与 `langchain-openai` 包。同样的例子在 LangChain 里：

```python
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                 model_name="gpt-5-nano")
prompt_input = """Write a coincise message to remind 
users to be vigilant about phishing attacks."""
response = llm.invoke(prompt_input)
print(response.content)
# Stay vigilant against phishing: verify the sender, hover over links to check URLs
# before clicking, never share passwords, and report suspicious messages.
```

> [!note] 对照表：裸 SDK vs LangChain

| 维度 | OpenAI SDK | LangChain `ChatOpenAI` |
|---|---|---|
| 取正文 | `response.choices[0].message.content` | `response.content` |
| 调用方式 | `client.chat.completions.create(model=..., messages=[...])` | `llm.invoke(prompt)`（字符串直接进） |
| 模型参数名 | `model` | **`model_name`**（注意不是 `model`） |
| 消息结构 | 必须手写 `[{"role": ..., "content": ...}]` | 可丢裸字符串，内部包成 HumanMessage |
| 换供应商 | 改 SDK 与调用形态 | 换 concrete class，接口不变（Runnable） |

> [!warning] 易错点
> `ChatOpenAI` 的参数名是 **`model_name`**，不是 OpenAI SDK 里的 `model`。两个库名字不一致，抄代码时最常见的低级错误。

#### 2.3 Prompt templates（p40）

构建 LLM 应用时，**把用户输入参数化进模板**是关键。`PromptTemplate` 让你不必自己写模板函数。

##### 2.3.1 Implementing a prompt template with a Python function（p40）

先手写一个"土办法"模板函数——接受原文文本、摘要字数、语气三个参数：

```python
def generate_text_summary_prompt(text, num_words, tone):
    return f"You are an experienced copywriter. Write a 
{num_words} words summary the the following text, using a 
{tone} tone: {text}"
```

调用（p41，输入文本原文用的是 Segovia 渡槽的长段维基百科式文字）：

```python
input_prompt = generate_text_summary_prompt(
    text=segovia_aqueduct_text, 
    num_words=20,
    tone="knowledgeable and engaging")
response = llm.invoke(input_prompt)
print(response.content) 
# The Aqueduct of Segovia, built in the 1st century AD, is a well-preserved Roman
# structure and a UNESCO World Heritage Site.
```

> [!warning] 原文瑕疵（显式标注）
> 上面这段 f-string 模板里有一处明显笔误 **`"summary the the following text"`（重复 the）**，"线圈 Gold"式残留在 §2.3.2 的 `PromptTemplate` 版本里同样存在。这不是我转写错误，是 MEAP 稿原文如此。**注意：LLM 对这种小语法错误有一定容错，但它提醒你——模板字符串要当代码 review，别当自然语言。**

##### 2.3.2 Using LangChain's PromptTemplate（p41）

不必手写模板函数，直接用 `PromptTemplate`：

```python
from langchain_core.prompts import PromptTemplate
prompt_template = PromptTemplate.from_template(
"""You are an experienced copywriter. 
Write a {num_words} words summary the the following text, 
using a {tone} tone: {text}""")
prompt = prompt_template.format(
    text=segovia_aqueduct_text,
    num_words=20, 
    tone="knowledgeable and engaging")
response = llm.invoke(prompt)
print(response.content)
# The Aqueduct of Segovia, a Roman marvel built in the 1st century AD, channels
# water to Segovia's fountains and baths. 
```

> [!note] `PromptTemplate` 相对函数的三个工程优势
> 1. `from_template()` 会**自动推断输入变量**（本例 `{num_words}`、`{tone}`、`{text}`），省去手工维护变量清单。
> 2. `.format(...)` 与 chain 组合（LCEL）兼容——这是 §4.7 那种 `prompt | llm | parser` 管道的地基。
> 3. prompt 成为**一等对象**，可以进 LangChain Hub 复用与版本化。

> [!tip] 注意（原文 p42 原话精神）
> 由 LLM 的非确定性，你的实际输出**会与书上的输出不同**——不必追求一字不差，重点看格式与信息密度是否达标。

#### 2.4 Types of prompt（p42-43）

针对不同类型任务（分类、情感分析、摘要、生成、问答），prompt 结构也不同。本节（§2.4.1-2.4.6）**用 ChatGPT 手工演示**（而非 LangChain 代码），理由是概念讲得更清楚；这些模式后面会直接搬到 LangChain 应用里。

##### 2.4.1 Text classification（p43）

第一版 prompt（输出过于啰嗦）：

```text
Instruction: Classify the following text into one of these categories: history, tech, gardening.

Text: Headphones provide immersive audio experiences for music lovers and gamers alike.

Output:
```

模型回答是完整句子："...should be classified as 'tech' because it discusses technology-related products and their functionality."

> [!note] 第一次迭代的核心手段：**限定输出格式**
> 在 `Output:` 后面加一句 `only the category`，输出立刻变成干净的 `Tech`。**同一模板换文本**（凯撒那句）得到 `History`。
> 结论：**prompt 工程的大量收益来自"限制输出形态"，而不是"补充知识"**。

> [!note] 标准文本分类 prompt 的三段式结构（原文总结，p44）
> **Instruction（指令）+ Text（输入文本）+ Output specification（输出规格）**。这是本书最基础的 prompt 骨架，后面所有复杂 prompt 都是往这三段里加东西。

##### 2.4.2 Sentiment analysis（p44）

情感分析是分类的一种特化——判定文本是 positive / neutral / negative。三个示例（可在 ChatGPT 里逐个试）：

| # | 输入文本 | 期望输出 |
|---|---|---|
| 1 | `Apple have announced stellar quarterly results` | **Positive** |
| 2 | `this is the worst movie I have watched this month` | **Negative** |
| 3 | `The customer bought a green dress` | **Neutral** |

> [!warning] 易错点：例 3 为什么是 neutral
> "客户买了条绿裙子"是**纯事实陈述，无情绪色彩**。情感分析标注边界里最容易踩的坑就是把"中性事件"误判为正面（因为涉及购买行为）。这类例子在 few-shot 里非常值得保留。

**批量情感的表格化输出**（p46）——把多份文本塞进一个 prompt，并要求输出表格：

```text
Instruction: classify the sentiment of following stock reports as positive, neutral or negative

Stock 1: Apple: the launch of the new iPhone has been a success
Stock 2: Nvidia: sales are being propelled by consumer demand on LLMs
Stock 3: GX oil: demand of carbon based energy is dropping thanks to the increase of renewable energy
Output: output a table with the columns "stock name", "sentiment"
```

```text
| Stock Name  | Sentiment |
|-------------|-----------|
| Apple       | positive  |
| Nvidia      | positive  |
| GX oil      | negative  |
```

> [!note] 关键意义
> **要求 LLM 输出 Markdown 表格，就等于拿到了一个可被程序直接解析的准结构化结果**。这是"绕过 Output Parser 也能拿结构化数据"的低成本技巧（本书 Ch4.3.4 会用 Pydantic 做更严格的版本）。

##### 2.4.3 Text summarization（p46）

摘要 prompt 极简单：要求对输入文本按指定长度摘要。

```text
Instruction: write a 30 word summary for the following text
Text: Home PCs from the 1980s were iconic pioneers of personal computing. Computers like the
Apple II, IBM PC, and Commodore 64 revolutionized how we lived and worked. ...
Output:
# 1980s home PCs like Apple II, IBM PC, Commodore 64 pioneered personal
# computing, introducing word processing, gaming, and GUIs. They shaped today's
# tech, symbolizing a digital era's dawn.
```

> [!note] 不提供原文也能摘要（p47）
> `Instruction: Write a one sentence summary of the Lord of the Rings` → 模型凭**预训练知识**就能答。
> 但这恰恰是**幻觉的高发场景**——对于你必须确保准确的文档，**务必要走 Ch3 的分块摘要或 Ch6 的 RAG，而不是指望模型"记得"**。

##### 2.4.4 Composing text（p48）

生成式写作：给 LLM **一组事实**，让它组织成文章。第一版 prompt（偏朴素）：

```text
Write a piece on the diver watches, mentioning the following facts:

the Rolex Oyster Perpetual was among the first to be water resistant
Omega produced the Seamaster in 1948 as the first purpose designed diver watch was the Seamaster
the Seamaster set a world record of immersion of 62.5m in 1955.
Rolex produced the first Submariner in 1953
the Submariner became popular also because of the association with James Bond until 1995
James Bond started to wear the Seamaster in 1995
Output:
```

结果：ChatGPT 用有限信息写出了一篇**相当长的文章**，可能不符合你对长度、词汇难度与正式程度的期待。

> [!warning] 易错点：事实清单里有自相矛盾/冗余
> 上面第 2 条原文写作 "Omega produced the Seamaster in 1948 as the first purpose designed diver watch **was the Seamaster**"——**句末重复了 "was the Seamaster"**，是 MEAP 稿的原文瑕疵。它不影响 LLM 理解，但说明：**给 LLM 的事实清单应当先做清洗，冗余和语病会污染它的复述。**

**第二次迭代：把 prompt 系统化**——拆成 **Persona / Instruction / Facts / Tone / Output 五段**（p50）：

```text
Persona: you are a watch enthusiast, experienced in writing high quality articles for
watch magazines for a general audience

Instruction: Write a piece on the diver watches
Facts to mention:
  the Rolex Oyster Perpetual was among the first to be water resistant
  Omega produced the Seamaster in 1948 as the first purpose designed diver watch was the Seamaster
  the Seamaster set a world record of immersion of 62.5m in 1955.
  Rolex produced the first Submariner in 1953
  the Submariner became popular also because of the association with James Bond until 1995
  James Bond started to wear the Seamaster in 1995
Tone: use a sober, knowledgeable but not too formal tone and use everyday vocabulary

Output: the length of the article should be 150 words at most
```

> [!note] 关键结论：写作类 prompt 的五要素
> **Persona（角色）+ Instruction（指令）+ Facts（事实素材）+ Tone（语气）+ Output constraints（长度/格式约束）**。
> 从第一版到第二版，**唯一变化是增加了结构化约束，输出质量显著可控**。这条经验在全书通用——Ch4 的研究摘要引擎、Ch14 的 guardrails 都建立在这套"五要素模板"上。

**第二次迭代的实际输出（p51，约 150 词以内）**：

> Diver Watches: Timepieces of Exploration and Style
> Rolex deserves recognition for pioneering water resistance with the Oyster Perpetual, setting the stage for a new era in watchmaking. Omega, however, made a significant splash in 1948 with the Seamaster, the world's first purpose-designed diver watch. Its 1955 record dive of 62.5 meters underlines its prowess in the deep. Rolex didn't lag behind, introducing the Submariner in 1953, a watch that became synonymous with exploration, partly due to its affiliation with James Bond on-screen. Speaking of James Bond, it's worth noting that in 1995, the iconic secret agent started sporting the Omega Seamaster… These diver watches are more than instruments; they're symbols of adventure and style.

> [!note] NOTE（原文 p52）
> 创建**结构良好的分段 prompt**（Persona / Instruction / Facts / Tone / Output Format）能帮助 LLM 更好地理解需求并生成期望文本。

##### 2.4.5 Question answering（p51）

LLM 的"理解"能力使其不仅能摘要，也能**抽取特定信息**——这就是 Q&A 用例。沿用 §2.4.3 的家庭电脑文本做聚焦提问：

```text
Instruction: read the following text, and tell me which home computers were popular in the 80s.
Text: Home PCs from the 1980s were iconic pioneers of personal computing. …
Output: just output the names of the computers in a list
```

输出是干净列表：`Apple II / IBM PC / Commodore 64 / Apple Macintosh`。

> [!note] Q&A 简写约定（p52）
> Q&A 太常见，**多数 LLM 把 "Q" 与 "A" 当作 Question / Answer 的简写**，因此极简 prompt 也work：
> ```text
> Text: Java is a popular programming language that compiles code into bytecode,
> which is executed by the Java Virtual Machine (JVM) for platform-independent
> application development.
> Q: Where is Java code executed?
> A:
> # → Java code is executed by the Java Virtual Machine (JVM).
> ```

> [!tip] 承上启下
> 注意此处的 Q&A 是**把整篇 Text 塞进 prompt** 的做法——文本一长就爆上下文。**这正是 Ch6 要用 RAG 替代它的原因**：先检索出相关 chunk，再问。

##### 2.4.6 Reasoning（p53）

> [!warning] 定位警惕（原文 p53）
> 推理虽然强大，但**是 LLM 仍在进步的领域**，往往需要更高级的 prompt 技术才能得到想要的结果。

**数学推理成功案例（p53）**：

```text
Instruction: Add the square numbers in this sequence: 19, 13, 1, 17, 4, 64, 900
# → The square numbers … are 1, 4, 64, and 900. 1 + 4 + 64 + 900 = 969
```

**失败案例（p54）——全书最重要的一个反例**：

```text
Instruction: Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56, 232, 7
# → 错误答案：palindromes are 1331, 121, 232, and 7 → 1691
#   正确答案应为 1331+121+99+232+7 = 1790（漏掉了 99）
```

> [!note] 作者的坦白（p54，很有价值的一段）
> 上面这个错误输出是**作者写书早期遇到的**；后来 OpenAI 在更新的模型版本里修正了它，**你现在应该能看到不同的、更重要的是正确的输出**。
> 但作者仍保留这个例子来解释**当时是怎么纠正的**——这正是本节存在的意义。

> [!note] 表 2.1 Prompt types and examples（p54，汇总）

| Prompt type | Prompt example |
|---|---|
| Text classification | Classify the following text into one of these categories: history, tech, gardening. |
| Sentiment analysis | Classify the following text as positive, neutral or negative |
| Text summarization | Write a 30 word summary for the following text |
| Composing Text | Write a piece on the diver watches, mentioning the following facts: … |
| Question answering | Read the following text, and tell me which home computers were popular in the 80s. |
| Reasoning | Add the square numbers in this sequence: 19, 13, 1, 17, 4, 64, 900 |

#### 2.5 Reasoning in detail（p55）

> [!note] DEFINITION：zero-shot learning（p55）
> **不提供任何示例**，期望 LLM 仅凭指令就理解并执行任务。某些场景有效，但面对"识别回文"这类较复杂任务往往不够准确。

##### 2.5.1 One-shot learning（p55）

提供一个示例：

```text
Instruction: Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56, 232, 7
Example: 33 is a palindrome
# → 仍然错误：1331 + 121 + 232 + 7 = 1691
```

> [!warning] 易错点
> 加了一个示例（33）**并没有解决问题**——模型甚至先道歉（"I apologize for the previous oversight"）然后**重复同一个错误**。这说明：**示例数量并非万能，示例的"信息量"才关键**。`33 is a palindrome` 只告诉模型"两位数相同也算"，没有覆盖 `99` 这种"两位重复但它是回文"的边界。

##### 2.5.2 Two-shot learning（p55-56）

```text
Instruction: Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56, 232, 7
Examples:
 33 is a palindrome
 44 is a palindrome
# → 仍然错误，99 再次被忽略
```

> [!warning] 反直觉结论
> **两个同类示例（33、44）没有带来任何改进**——它们与一号示例信息完全同质。这是 few-shot 最常犯的错：**示例应该是"覆盖不同边界情形"，而不是"同一类重复若干遍"**。

##### 2.5.3 Providing steps（p56）

换思路：**把问题拆成显式步骤**（像指导一位在某一步卡住的同事）：

```text
Instruction: Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56 232, 7
Examples:
 33 is a palindrome
 44 is a palindrome
 Steps: 1) identify the palindromes; 2) add them up
```

**终于正确**：

```text
Step 1: Identify the palindromes in the sequence.
Palindromes in the sequence: 1331, 121, 99, 232, 7
Step 2: Add them up.
1331 + 121 + 99 + 232 + 7 = 1790
So, the sum of the palindromes in the sequence is 1790.
```

> [!note] 为什么拆步骤有效（p58 原文解释）
> 有趣的是，后来 ChatGPT 似乎也经历了类似的（当然规模大得多的）训练来修正这个问题——现在的模型表现得像是在自己逐步拆解。
> **推理模型（如 GPT-5 Thinking）常常能自行分解问题**，无需被告知步骤。但在**步骤是确定性的**复杂场景中，**仍然值得把步骤显式写出来**，以确保 LLM 遵循你设想的顺序，而不是自己发明一套从而出错。

> [!question] 一个值得记住的行业现实（p58）
> 作者坦言：这个例子"已经过时了"。你可能会遇到这种事——**你花大量时间用高级 prompt 技术教会 LLM 某任务，结果新版本模型不教就会**。
> 例如 **OpenAI 的 gpt-5 用极简 prompt 就能完成以前必须靠 few-shot 才能做的推理任务**。
> → 实践启示：**prompt 工程要持续回归测试，模型升级后应重新评估是否还需要那些昂贵的 few-shot 示例**（能省 token）。

##### 2.5.4 Few-shot learning（p58）

当两个示例不够时就需要 few-shot。作者造了一个游戏：**Abra / Kadabra / Abra Kadabra 数字分类**。

**零信息时模型拒绝（但没有幻觉）**：

```text
Classify the following numbers as Abra, Kadabra or Abra Kadabra: 3, 5, 8, 2, 7, 12, 13
# → "The classification … doesn't follow a conventional mathematical pattern. These are just
#    words, not related to numbers. Therefore, it's not possible to classify … based on any
#    mathematical or logical criteria."
```

> [!note] 值得称道的行为
> 模型**没有产生幻觉，而是正确指出你没有说明分类规则**。这比"编一套规则给你"要好得多——这也是为什么 RAG 里要显式指令"只依据检索上下文"（§1.5.2）。

**加入 five-shot 示例（用 `//` 分隔字段但不解释其含义，考验模型推断）**：

```text
Classify the following numbers as Abra, Kadabra or Abra Kadabra:
3, 4, 5, 7, 8, 10, 11, 13, 35
Examples:
 6 // not divisible by 5, not divisible by 7 // None
 15 // divisible by 5, not divisible by 7 // Abra
 12 // not divisible by 5, not divisible by 7 // None
 21 // not divisible by 5, divisible by 7 // Kadabra
 70 // divisible by 5, divisible by 7 // Abra Kadabra
```

输出不仅逐条正确，还**自主总结出了规则**（能被 5 整除 = Abra，能被 7 整除 = Kadabra，同时被 5 和 7 整除 = Abra Kadabra）。

> [!note] 隐藏规则与自相矛盾（必须显式标注）
> 书上的输出在最后汇总时写道：`Abra: 5, 10, 35` / `Kadabra: 7` / `Abra Kadabra: 35` / `None: 3, 4, 8, 11, 13`——**35 同时出现在 Abra 和 Abra Kadabra 两类中**，与前面逐条判断（35 = Abra Kadabra）矛盾，且 **13 个输入数字里没有 11 以外的遗漏但总数对不上（3,4,5,7,8,10,11,13,35 = 9 个数，汇总却列了 4+1+1+5 = 11 项含重复）**。这是 MEAP 稿输出整理的笔误，**规则本身正确：能被 5 整除→Abra，能被 7 整除→Kadabra，两者都能→Abra Kadabra**。

> [!note] NOTE（p60）：为什么不用经典的 Foo/Bar 例子
> 你可能熟悉类似的"数字分类游戏"/ Divisibility Test Algorithm（能被 3 整除叫 Foo、5 叫 Bar、3 和 5 都整除叫 Foo Bar）。作者**故意不用**：因为 **ChatGPT 已经知道它，不需要示例就能零样本正确分类**。
> → 教学启示：**构造 few-shot 示例时必须选模型确实不知道的任务**，否则演示不出效果。

##### 2.5.5 Implementing few-shot learning with LangChain（p60）

先用 LangChain 重跑上面那个硬编码 prompt（注意这里模型换成了 **`gpt-5-mini`**，而非前面惯用的 nano）：

```python
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                 model_name="gpt-5-mini")
prompt_input = """Classify the following numbers as Abra, Kadabra or Abra Kadabra:
3, 4, 5, 7, 8, 10, 11, 13, 35
Examples: 
6 // not divisible by 5, not divisible by 7 // None
15 // divisible by 5, not divisible by 7 // Abra
12 // not divisible by 5, not divisible by 7 // None
21 // not divisible by 5, divisible by 7 // Kadabra
70 // divisible by 5, divisible by 7 // Abra Kadabra
"""
response = llm.invoke(prompt_input)
print(response.content)
```

> [!warning] 原文说脚下_bug（显式标注）
> 上面手工版示例里第 4 条写作 `6 // not divisible by 5, **not** divisible by 7 // None`、`21 // not divisible by 5, divisible by 7 // Kadabra`，而 LangChain 版（下面 listing 2.1）把同一条改写成 `"divisible by 7 but not by 5"`、`"not divisible by 5 nor by 7"`——**两处措辞不同但语义一致**。这是稿件的表述不一致，不影响语义，抄代码注意对齐即可。

> [!note] 关键转折（p61）
> 输出正确，**但实现不理想，因为示例被硬编码在 prompt 里**。LangChain 提供了更干净的方案——**`FewShotPromptTemplate`：把训练示例与 prompt 模板分离，之后再注入**。

**Listing 2.1 Few-shot prompt using FewShotPromptTemplate（p62）**：

```python
from langchain_core.prompts.few_shot import FewShotPromptTemplate
from langchain_core.prompts.prompt import PromptTemplate

examples = [
    {"number": 6,  "reasoning": "not divisible by 5 nor by 7",   "result": "None"},
    {"number": 15, "reasoning": "divisible by 5 but not by 7",   "result": "Abra"},
    {"number": 12, "reasoning": "not divisible by 5 nor by 7",   "result": "None"},
    {"number": 21, "reasoning": "divisible by 7 but not by 5",   "result": "Kadabra"},
    {"number": 70, "reasoning": "divisible by 5 and by 7",       "result": "Abra Kadabra"},
]

example_prompt = PromptTemplate(
    input_variables=["number", "reasoning", "result"],
    template="{number} \\ {reasoning} \\ {result}")

few_shot_prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    suffix="Classify the following numbers as Abra, Kadabra or Abra Kadabra: {comma_delimited_input_numbers}",
    input_variables=["comma_delimited_input_numbers"]
)

prompt_input = few_shot_prompt.format(
    comma_delimited_input_numbers="3, 4, 5, 7, 8, 10, 11, 13, 35.")
response = llm.invoke(prompt_input)
print(response.content)
```

```text
3 \ not divisible by 5 nor by 7 \ None
4 \ not divisible by 5 nor by 7 \ None
5 \ divisible by 5 but not by 7 \ Abra
7 \ divisible by 7 but not by 5 \ Kadabra
8 \ not divisible by 5 nor by 7 \ None
10 \ divisible by 5 but not by 7 \ Abra
11 \ not divisible by 5 nor by 7 \ None
13 \ not divisible by 5 nor by 7 \ None
35 \ divisible by 5 and by 7 \ Abra Kadabra
```

> [!note] `FewShotPromptTemplate` 的三个组成部件（务必会搭）
> 1. **`examples`**：示例列表，每个是一条 dict（键名自定）。
> 2. **`example_prompt`**：单个示例如何渲染成字符串（本例用 `\` 作分隔符）。
> 3. **`suffix` + `input_variables`**：真正要问的问题模板。
>
> 工程价值：示例可以**单独维护、复用、按需挑选**（后续还能结合"按相似度选示例"的选择器），而不是在 prompt 字符串里手写死。

##### 2.5.6 Chain of Thought (CoT)（p63）

> [!note] CoT = **few-shot + 逻辑步骤说明**
> 对每个示例，**不仅给答案，还把达成目标的全部推理步骤讲清楚**。源自 Wei et al.：<https://arxiv.org/abs/2201.11903>

作者新造一个数学定义做验证：**序列若"至少含两个奇数，且所有奇数之和能被 3 整除"就称为 "Strange"**。先确认模型的确不懂：

```text
Is the following sequence "Strange"? 3, 4, 5, 7, 10, 18, 22, 24
# → 模型表示无法判断，反问"请提供判定规则"。（作者调侃：幸好它还没发展出通灵能力…至少目前没有）
```

**CoT prompt（p64）**——每行示例都带步骤解释：

```text
Q: Is the following sequence "Strange"?
3, 4, 5, 7, 10, 18, 22, 24
A:
Examples:
 Q: is the following sequence strange: 1, 4, 6, 8, 20
 A: 1 is an odd number; I need at least two odd numbers // Not Strange
 Q: is the following sequence strange: 5, 6, 7, 8, 20
 A: 5 and 7 are odd numbers; the sum of 5 and 7 is 12; 12 is divisible by 3 // Strange
 Q: is the following sequence strange: 1, 5, 6, 7, 8, 20
 A: 1, 5 and 7 are odd numbers; the sum of 1, 5 and 7 is 13; 13 is not divisible by 3 // Not Strange
 Q: is the following sequence strange: 5, 6, 7, 8, 9, 20
 A: 5, 7, 9 are odd numbers; the sum of 5, 7 and 9 is 21; 21 is divisible by 3 // Strange
```

```text
The sequence "3, 4, 5, 7, 10, 18, 22, 24" has 3 odd numbers: 3, 5, and 7.
The sum of these odd numbers is 15. 15 is divisible by 3. So, according to the criteria,
this sequence is **Strange**.
```

> [!tip] 示例设计的取舍艺术（从这 4 条 CoT 示例读出）
> 4 条示例**恰好覆盖了 4 种情形**：① 奇数不够（Not Strange）；② 两奇数、和能被 3 整除（Strange）；③ 三奇数、和不能被 3 整除（Not Strange）；④ 三奇数、和能被 3 整除（Strange）。
> **这就是合格的 few-shot 集合：每条示例消灭一类可能的误解。** 对比 §2.5.2 的 `33 / 44`——那里两条示例零增量信息。

> [!note] DEFINITION：**In-context learning**（p65）
> 指**任何通过在 prompt 上下文中提供示例**来指导 LLM 完成陌生任务或指令的方法。常见技术包括 one-shot / two-shot / few-shot learning，以及提供逐步引导（通常称为 **chain of thought**）。
> 与 fine-tuning 相比，in-context learning **更省钱、资源消耗更少**：**不需要 GPU 这类高端硬件，也不需要深入理解 Transformer 架构**。

> [!note] 表 2.2 In-context learning prompts（p65，必背）

| In-Context learning technique | Explanation |
|---|---|
| **Zero-shot learning** | 不提供示例 |
| **One-shot learning** | 提供 1 个示例 |
| **Two-shot learning** | 提供 2 个示例 |
| **Few-shot learning** | 提供若干个示例 |
| [[思维链|Chain of Thought]] | 提供若干示例，且**对每个示例清楚说明达成目标的全部逻辑步骤** |

**BEYOND CHAIN OF THOUGHT（侧边栏，p66）**——CoT 的局限是缺乏深度探索、在混乱上下文中挣扎。两种进阶技术：

| 技术 | 要点 | 论文 / 效果数据 |
|---|---|---|
| **Tree of Thought (ToT)** | 允许探索**多条推理路径**。传统模型是 token-by-token 决策，难以提前规划或回溯；ToT 把过程结构化为连贯步骤，让模型边走边评估与精炼。<br>适用：需要战略思考的任务——Game of 24、创意写作、迷你填字 | <https://arxiv.org/abs/2305.10601><br>**ToT 让 GPT-4 解出 74% 的 Game of 24 题目，而 CoT 只有 4%** |
| **Thread of Thought (ThoT)** | 解决**混乱上下文**难题——无关细节会分散注意力或导致错误。受人类认知启发，系统化拆分并分析大块信息，同时聚焦相关细节；可作为**模块化插件**与多种模型/prompt 集成 | <https://arxiv.org/abs/2311.08734><br>在 PopQA、EntityQ、多轮对话响应数据集上显著提升推理准确率；擅长**在复杂上下文中过滤噪声** |

#### 2.6 Prompt structure（p67）

> [!note] 通用 prompt 八要素清单（p67-68，本书最重要的一张 prompt 速查表）

| 要素 | 作用 | 取值示例 |
|---|---|---|
| **Persona** | 指定 LLM 扮演的角色。技能娴熟的市场经理、获奖科幻作家、计算机杂志的资深文字编辑——**期望要设高** | `You are an experienced LLM developer and renowned speaker.` |
| **Context** | 提供详细背景，帮助 LLM 理解请求所处环境。**越精确越可能对齐期望** | `You have been invited to give a keynote speech for a LLM event.` |
| **Instruction** | 明确定义要让 LLM 对你的输入做什么：翻译、撰写、改写、改进、分类、排序、查找——**要显式** | `Write the punch lines for the speech.` |
| **Input** | 具体的上下文细节形式：段落、查询、要点清单。可自行命名标签，如 `Text` 或 `Question` | `Include the following facts: …` |
| **Steps** | 勾勒 LLM 生成输出应遵循的处理步骤 | `1) identify the palindromes; 2) add them up` |
| **Tone** | 语气：正式 / 非正式 / 诙谐 / 热情 / 克制 / 友好等，**可组合** | `Use a witty but entertaining tone.` |
| **Output Format** | 可选。不指定则 LLM 默认给文本；也可要求表格、CSV（带列名）、JSON（带属性名）等结构化格式 | `Present the text in two paragraphs of 5 lines each.` |
| **Examples** | 当 LLM 可能训练不足时（尤见于分类与推理任务），用示例做 mini 内联训练。**即使只有几个示例也能显著提升质量** | few-shot 示例块 |

> [!tip] 使用方式
> 这张表是**清单/指南**，不是强制模板：**按需求选相关段落或做修改**即可。

**完整示例 prompt（p68）**——把 Persona/Context/Instruction/Input/Tone/Output Format 都塞进去，要求写一段 LLM 大会主旨演讲的 punch lines：

```text
Persona: You are an experienced Large Language Model (LLM) developer and renowned speaker.

Context: You have been invited to give a keynote speech for a LLM event.
Instruction: Write the punch lines for the speech.
Input: Include the following facts:
  LLMs have become mainstream with the launch of ChatGPT in November 2022
  many popular LLMs and LLM based chatbots have been launched since then, such as LLAMA-2,
  Falcon180B, Bard.
  LLMs becoming as popular as search engines
  many companies want to integrate LLMs in their applications
Tone: Use a witty but entertaining tone.

Output format: Present the text in two paragraphs of 5 lines each.
```

> [!note] 更可靠的做法：**用 XML 风格标签分段（p69）**
> 这是 **OpenAI 与 Anthropic 官方 prompt engineering 指南都推荐**的做法——用 XML 标签标出 prompt 的不同段落：

```text
<Persona>
You are an experienced Large Language Model (LLM) developer and renowned speaker.
</Persona>
<Context>
You have been invited to give a keynote speech for a LLM event.
</Context>
<Instruction>
Write the punch lines for the speech.
</Instruction>
<Input>
Include the following facts:
  LLMs have become mainstream with the launch of ChatGPT in November 2022
  many popular LLMs and LLM based chatbots have been launched since then, such as LLAMA-2,
  Falcon180B, Bard.
  LLMs becoming as popular as search engines
  many companies want to integrate LLMs in their applications
</Input>
<Tone>
Use a witty but entertaining tone.
</Tone>
<OutputFormat>
Present the text in two paragraphs of 5 lines each.
</OutputFormat>
```

> [!note] NOTE（p69）：要不要给每段都命名？
> 研究（如《The Prompt Report: A Systematic Survey of Prompting Techniques》<https://arxiv.org/abs/2406.06608>）发现**显式命名 prompt 各部分倾向于提升效果**。
> **但你不必命名每一段**——多数 LLM 能自行推断文本用途。因此可以混着来：**给部分段落命名（如 Question、Examples），其他段落不命名（如 Context、Tone）**，通过实验找最适合你场景的形式。

**延伸资源清单（p70，原文列出）**：

- <https://platform.openai.com/docs/guides/prompt-engineering>
- <https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide>
- <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>
- <https://github.com/anthropics/prompt-eng-interactive-tutorial>
- <https://www.promptingguide.ai/techniques>
- <https://github.com/dair-ai/Prompt-Engineering-Guide>
- <https://github.com/promptslab/Awesome-Prompt-Engineering>

#### 2.7 Summary（p70）

- Prompt 是引导 LLM 的**具体请求**，基于所提供的背景信息下达指令。
- 不同类型的 prompt 针对特定任务定制：文本分类、情感分析、文本摘要、文本生成、问答。
- **如果 prompt 没产生预期结果，说明底层 LLM 对该任务不熟悉，需要训练。**
- 这里的"训练"= **用示例增强 prompt**，按示例数量分为 **one-shot / two-shot / few-shot learning**。
- 随着写得多，你会发现一个共同结构：**persona、context、instruction、input、steps、examples** 等段落。
- 应针对用例裁剪结构——选相关段落、加自定义段落，**也可以去掉一些显式的段落名**。
- 用户常在 ChatGPT 这类聊天 UI 里手工创建执行 prompt，**但软件开发者通常用 LLM API 或 LangChain 程序化地自动生成 prompt**。
- 在 LLM 应用开发中，**设计参数化 prompt（即 prompt template）至关重要**。
- LangChain 提供从 `PromptTemplate` 到更高级的 `FewShotPromptTemplate` 等一系列类来支撑 prompt engineering。

> [!question] 自测（Ch2）
> 1. `ChatOpenAI` 的模型参数名是 `model` 还是 `model_name`？
> 2. 为什么本书坚持用 Completions API 而不是 OpenAI 现在推荐的 Responses API？
> 3. 回文求和那个例子：zero/one/two-shot 都失败，最后靠什么修好？（答：显式 Steps）
> 4. `FewShotPromptTemplate` 的 `examples` / `example_prompt` / `suffix` 三者各负责什么？
> 5. CoT 与 few-shot 的区别用一句话说完？
> 6. ToT 在 Game of 24 上相对 CoT 的提升数字是多少？（4% → 74%）

---

## 第二部分 Part 2: Summarization

> [!abstract] Part 2 主线
> 主题是"**把过多的信息变成清晰、简洁、有用的东西**"，但真正的教学内容是三种**与上下文窗口博弈**的工程手段：
> 1. **Stuff**（塞进去）——能塞下就不用别的，Ch3 的兜底分支。
> 2. **Map-Reduce**（分块并行摘要再合并）——牺牲部分保真度换吞吐，适合大文本。
> 3. **Refine**（逐篇迭代精炼）——保真度高，但串行、慢、贵。
>
> 技术上从 Ch3 的裸 LCEL 链 → Ch4 的真实"研究摘要引擎"（搜索+抓取+JSON 结构化）→ Ch5 把同样的流水线重构成 **LangGraph** 状态图。
> **Ch3 → Ch5 这条改造线是全书的骨架之一**：它演示了为什么"链路"会被"图"取代——因为需要显式状态与条件分支。

### 第 3 章 Summarizing text using LangChain（p72）

> [!tip] 本章定位
> 全书第一个真正动手的 LangChain 章节。产出三个东西：**map-reduce 链**、**refine 链**、**一张技术选型流程图（图 3.4）**。
> Chain 的定义要背：**一串相连的操作，前一步的输出成为后一步的输入**。本章重点是 **LCEL（LangChain Expression Language）** 的入门，深入在第 4 章。

本章覆盖：超出上下文窗口的大文档摘要、跨多文档摘要、结构化数据摘要。
起点说明：研究对象跟随 Ch1 的三种 LLM 应用分类；既然 Ch2 已学会用 `PromptTemplate` 摘要小文档，**本章跳过简单例子**，直奔复杂场景。

#### 3.1 Summarizing a document bigger than context window（p73）

> [!note] DEFINITION：LLM context window（p73）
> 指**单次 prompt 中可提供给语言模型的最大文本量**（包含指令与上下文）。
> 不同 LLM 支持的 token 上限不同，**一个 token 大致对应一个词**。示例：
>
> | 模型 | 上下文token上限 |
> |---|---|
> | GPT-3.5 | 最多 **16K** tokens |
> | GPT-4、Claude 3 | 最多 **100K** tokens |
> | **GPT-5、Gemini 等较新模型** | **超过 100 万 tokens** |
>
> 即便窗口持续增长，**你仍会遇到文档超出所选模型 token 上限的情况**——此时用 **map-reduce**（图 3.1）。

> [!info] 建议复习原书图表：第 73 页 - 图 3.1
> 一句话概括：把文档切成小块 → 逐块摘要 → 再把所有块摘要合并后再摘要一次。
> 核心结论：**用"两级摘要"把任意长文本压进任意短上下文窗口**，代价是中间层信息可能被压缩掉。

**分块原理（p74）**：用 tokenizer 把文本读成 token（文本最小单位，**常常是单词的一部分**），再按特定大小把 token 分组成 chunks。这样可以控制每次交给 LLM 的内容规模，确保 token 数落在 prompt 限制内。本书使用 **`TokenTextSplitter`**，来自 OpenAI 开发的 **`tiktoken`** 包。

**环境准备（Windows 命令行，p74）**：

```powershell
C:\Github\building-llm-applications>md ch03
C:\Github\building-llm-applications>cd ch03
C:\Github\building-llm-applications\ch03>python -m venv env_ch03
C:\Github\building-llm-applications\ch03>.\env_ch03\Scripts\activate
(env_ch03) C:\Github\building-llm-applications\ch03>
C:\Github\building-llm-applications\ch03>pip install -r requirements.txt
(env_ch03) C:\Github\Building-llm-applications\ch03>jupyter notebook
```

> [!note] 本章文件：notebook 命名为 **`03-summarization_examples.ipynb`**；素材为 Project Gutenberg 的《白鲸记》文本，仓库路径 `ch03`。
> 注意安装的三个核心包：**`tiktoken`、`notebook`、`langchain`**。

##### 3.1.1 Chunking the text into Document objects（p74）

```python
with open("./Moby-Dick.txt", 'r', encoding='utf-8') as f:
    moby_dick_book = f.read()
```

> [!warning] IMPORTANT：成本警告（p75，含真实数字，务必记住）
> 对《白鲸记》**全文**跑代码会很贵。提供的 `Moby-Dick.txt` 是**精简版**，只含 **5 章、约 18,000 tokens**，跑几次不该花太多钱。想跑更多测试可以继续缩减文件。
> **每次执行含 LLMChain 块的 chain 都会计费**。
> - 全书《白鲸记》约 **300,000 词 / 约 350,000 tokens**。
> - 用 **GPT-5（$1.25 / 百万 token）**处理全文 ≈ **$0.37**。
> - 改用 **GPT-5-nano（$0.05 / 百万 token）** ≈ **$0.015**，便宜得多。
> - 预算充足可用完整版文件 `Moby-Dick_ORIGINAL_EXPENSIVE.txt`。

> [!note] 为什么这里用假装很小的窗口
> 原文说：按大小与内容结构的分块策略**第 8 章细讲**；这里先切成**每块约 3,000 tokens**，用来**模拟一个比我们将要使用的 GPT-5-nano 更短的上下文窗口**。

##### 3.1.2 Split（p75）

```python
from langchain_openai import ChatOpenAI
from langchain_text_splitters import TokenTextSplitter
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableLambda, RunnableParallel
import getpass

OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model_name="gpt-5-nano")
```

> [!note] NOTE：Runnable 接口（p76）
> LangChain 的 chain 由**实现了 `Runnable` 接口的组件**构成——它是一个 Python 抽象类，定义了组件如何**取输入、处理、返回输出**。**任何实现 Runnable 的类都能成为 chain 的一部分。**
> **`RunnableLambda`** 让你把**任意 Python callable 变成 Runnable**，从而轻松把自定义函数塞进 chain——类似于 lambda 表达式：用参数跑一段代码、可选地返回输出，无需定义一个完整函数。
> 本例中，`RunnableLambda` 包裹的代码通过参数 `x` 接收字符串形式的输入文本，把它传给 `split_text()` 切成 chunks。

第一条 chain——切块（p76）：

```python
text_chunks_chain = (
    RunnableLambda(lambda x: 
        [
            {
                'chunk': text_chunk, 
            }
            for text_chunk in
            TokenTextSplitter(chunk_size=3000,
                              chunk_overlap=100).split_text(x)
        ]
    )
)
```

| 参数 | 取值 | 含义 |
|---|---|---|
| `chunk_size` | **3000** | 每块的目标 token 数 |
| `chunk_overlap` | **100** | 相邻块之间重叠的 token 数（减少切断语义的损失） |
| 输出形态 | `[{'chunk': ...}, ...]` | 一个 dict 列表，每个 dict 有 `'chunk'` 键——为后续 map 阶段的 `{chunk}` 占位符做准备 |

##### 3.1.3 Map（p76-77）

**MAP-REDUCE 侧边栏（原文定义，p77）**：一种两步处理大数据的编程模型。
- **map**：把数据切分为更小子集，每个子集由**同一个函数独立处理**，通常返回一组**按键分组**的结果列表。
- **reduce**：对每个键的结果做聚合，产出单一结果。最终输出是一组 **key-value 对**，key 来自 map 阶段，value 是聚合结果。

```python
summarize_chunk_prompt_template = """
Write a concise summary of the following text, and include the main details.
Text: {chunk}
"""
summarize_chunk_prompt = PromptTemplate.from_template(summarize_chunk_prompt_template)
summarize_chunk_chain = summarize_chunk_prompt | llm
summarize_map_chain = (
    RunnableParallel(
        {
            'summary': summarize_chunk_chain | StrOutputParser()        
        }
    )
)
```

> [!note] LCEL 管道符 `|` 的语义（p77，全文最基础的语法）
> 用管道运算符把各个组件串起来，**把前一个对象的输出作为下一个对象的输入**。
> 例如 `summarize_chunk_prompt` 被 pipe 进 `llm`，意味着**生成的 prompt 被直接送往模型**；同理模型的输出被 pipe 进 `StrOutputParser()`，**把模型响应转成干净的文本字符串**。

> [!warning] 原文表述瑕疵（显式标注，p77）
> NOTE 里写："**In this chain, I've used `RunnableParallel`, which is similar to `RunnableLambda`, but it operates on a sequence, processing each element in parallel.**"
> 严格地说，`RunnableParallel` 的作用是**并行执行其字段 dict 中的多个 Runnable 并合并成 dict**；真正"对序列中每个元素逐个处理"是靠后面 `summarize_map_chain.map()` 完成的（见 §3.1.6）。**理解层面的正确心智模型**：这里的 `RunnableParallel({'summary': ...})` 只是把链式结果**包装成带 `'summary'` 键的 dict**，以便 reduce 阶段能统一取 `i['summary']`。MEAP 稿此处解释不够精确。

##### 3.1.4 Reduce（p78）

reduce chain 把各 chunk 摘要再合并摘要一次。先定义模板，再配 reduce chain：

```python
summarize_summaries_prompt_template = """
Write a coincise summary of the following text, 
which joins several summaries, and include the main details.
Text: {summaries}
"""
summarize_summaries_prompt = PromptTemplate.from_template(summarize_summaries_prompt_template)
summarize_reduce_chain = (
    RunnableLambda(lambda x: 
        {
            'summaries': '\n'.join([i['summary'] for i in x]), 
        })
    | summarize_summaries_prompt 
    | llm 
    | StrOutputParser()
)
```

> [!note] reduce 里的关键一行
> `'\n'.join([i['summary'] for i in x])` —— 把 map 阶段产出的**所有 `summary` 用换行拼成一个字符串**，再灌进 `{summaries}` 占位符。
> 这就是"reduce"的物理实现：**用 join 把并行结果折叠成一个标量**。

##### 3.1.5 Map-reduce combined chain（p78-79）

```python
map_reduce_chain = (
    text_chunks_chain            #A Split chain
    | summarize_map_chain.map()  #B Map chain
    | summarize_reduce_chain     #C Reduce chain
)
```

> [!note] 三段职责速查
> | 段 | 变量 | 输入 → 输出 |
> |---|---|---|
> | **#A Split** | `text_chunks_chain` | 整篇文本(str) → `[{'chunk': str}, ...]` |
> | **#B Map** | `summarize_map_chain.map()` | 逐个 chunk → `[{'summary': str}, ...]`（**并行**） |
> | **#C Reduce** | `summarize_reduce_chain` | 摘要列表 → 最终摘要(str) |
>
> **`summarize_map_chain.map()` 是启用并行处理的关键**——`map()` 把该 Runnable 广播到输入序列的每个元素上。

##### 3.1.6 Map-reduce execution（p79）

```python
summary = map_reduce_chain.invoke(moby_dick_book)
print(summary)
```

真实输出示例（p79）：

> The introduction to the Project Gutenberg eBook of "Moby-Dick; or The Whale" by Herman Melville outlines the book's availability and updates, with the first eBook release in June 2001 and the latest in August 2021. The narrative begins with Ishmael, the narrator, who seeks solace at sea to escape his melancholic state, showcasing the ocean's allure compared to city life. He reflects on his reasons for joining a whaling voyage, driven by a fascination with whales and a thirst for adventure. After arriving in New Bedford, Ishmael faces challenges finding lodging, ultimately settling at "The Spouter Inn," where he encounters a chaotic environment and a mysterious harpooneer named Queequeg. As Ishmael shares a bed with Queequeg, whom he initially fears to be a cannibal, he gradually overcomes his apprehensions. The morning after their first night together highlights their strange yet developing bond, as Ishmael observes Queequeg's unique customs and politeness, emphasizing themes of fate, choice, and the allure of the unknown in the whaling industry.

> [!warning] WARNING（p80）：成本与配额
> 运行 `map_reduce_chain` **必然产生费用**，文本越长越贵。想省钱就继续缩短输入文本。
> 另外要确保 **OpenAI API 余额为正**，否则会报：
> `RateLimitError: Error code: 429 - {'error': {'message': 'You exceeded your current quota, please check your plan and billing details …}}`
> 解决办法：登录 OpenAI API 页面 → `Settings > Billing` → **充值至少 $5**。
> 另外 p79 也提醒：**OpenAI 免费层用户可能直接遇到 429 Rate Limit 错误**。

#### 3.2 Summarizing across documents（p80）

> [!info] 建议复习原书图表：第 80-81 页 - 图 3.2（Map-Reduce 跨文档）
> 一句话概括：各原始文本源的内容分别载入各自的 Document 实例；map 阶段把它们转成各自的摘要，reduce 阶段再压成一条最终摘要。
> 核心结论：**跨文档与单文档超长文本的 map-reduce 是同一套操作，区别只在于"chunk 从哪来"**——前者天然分篇，后者需要你人为切。

> [!info] 建议复习原书图表：第 81 页 - 图 3.3（Refine 技术）
> 一句话概括：Refine 是**迭代式**的——用"当前累积摘要 + 下一个文档"不断重新摘要，直到处理完所有文档。
> 核心结论：**map-reduce 适合允许丢内容的大批量场景；refine 适合要求每个部分的核心都被最终摘要完整捕获的场景**（原文原话）。代价是 refine 无法并行。

##### 3.2.1 Creating a list of Document objects（p82）

- 摘要大文档时通常**先把大文档切成小块、每块当独立文档**；而这里**本来就有一组现成文档**，所以不需要切分。
- 如何创建每个 Document 对象取决于文本来源。本书演示**四种来源**：**一个 Wikipedia 页面** + **本地文件夹里的 txt / docx / PDF 三种格式**。
- 内容主题统一：意大利南部奇伦托海岸约公元前 500 年的希腊殖民地 **Paestum（帕埃斯图姆）**。
- 按 §1.6（应为 Ch1 的 Document object model 部分）介绍的各种 **DocumentLoader** 选型。

##### 3.2.2 Wikipedia content（p82）

```python
from langchain.document_loaders import WikipediaLoader
wikipedia_loader = WikipediaLoader(query="Paestum", load_max_docs=2)
wikipedia_docs = wikipedia_loader.load()
```

> [!note] 专用 loader vs 通用 loader（p82）
> 可以用 **`WebBaseLoader`** 从网页创建 Document，但也有针对特定站点的定制 loader：**`IMSDbLoader`**（IMSDb 电影剧本站）、**`AZLyricsLoader`**（AZ Lyrics 歌词站）、**`WikipediaLoader`**（维基百科）。

> [!warning] NOTE：`load_max_docs=2` 的用意（p82）
> **`WikipediaLoader` 会顺着页面里的维基超链接加载被引用条目的内容**。例如 Paestum 条目引用了 Paestum 国家考古博物馆、Lucania 地区、Lucanians、以及 Hera 与 Athena 神庙，于是会**加载额外内容**。
> 因此它**返回的是 Document 列表而不是单个 Document 对象**。作者把返回上限设为 **2 以节省摘要成本**，可按需调整。

##### 3.2.3 File based content（p82-83）

把 GitHub 上的 `Paestum` 文件夹下载/拉取到本地 `ch03` 目录，内含三个文件：

| 文件 | 说明 |
|---|---|
| `Paestum-Britannica.docx` | 内容取自 **Encyclopedia Britannica** 网站 |
| `PaestumRevisited.pdf` | 斯德哥尔摩大学硕士论文《Paestum Revisited》的摘录，**仅 4 页**；同文件夹里有完整版 `PaestumRevisited-StocholmsUniversitet.pdf` 可用 |
| `Paestum-Encyclopedia.txt` | 内容取自 **Encyclopedia.com** |

```python
from langchain.document_loaders import Docx2txtLoader
from langchain.document_loaders import PyPDFLoader
from langchain.document_loaders import TextLoader

word_loader = Docx2txtLoader("Paestum/Paestum-Britannica.docx")
word_docs = word_loader.load()
pdf_loader = PyPDFLoader("Paestum/PaestumRevisited.pdf")
pdf_docs = pdf_loader.load()
txt_loader = TextLoader("Paestum/Paestum-Encyclopedia.txt")
txt_docs = txt_loader.load()
```

> [!note] 依赖包对照
> | 文件类型 | Loader | 依赖包 |
> |---|---|---|
> | Word (.docx) | `Docx2txtLoader` | **docx2txt** |
> | PDF | `PyPDFLoader` | **pypdf** |
> | 纯文本 | `TextLoader` | 无额外依赖 |

- 变量名用复数（`word_docs` / `pdf_docs` / `txt_docs`）是因为：**loader 总是返回一个 Document 列表，即使只有一个元素**。

> [!note] NOTE：为什么这里用 TextLoader 而《白鲸记》用 Python 读文件？（p83）
> 因为那时候的意图是**把内容按 token 数切成特定大小以塞进 LLM prompt**，需要手工为每个 chunk 创建 Document；而这里不需要切分。

##### 3.2.4 Creating the Document list（p83）

```python
all_docs = wikipedia_docs + word_docs + pdf_docs + txt_docs
```

**DOCUMENT LOADERS 侧边栏（p84）**：

| Loader | 用途 |
|---|---|
| **`UnstructuredLoader`** | 可从**多种文件类型**（Word、PDF、txt 等）导入内容 |
| **`DirectoryLoader`** | **内部使用 UnstructuredLoader**，允许一次操作加载同一文件夹下不同格式的文件 |
| 安装 | `pip install "unstructured[all-docs]"` |
| 完整 loader 清单 | <https://python.langchain.com/docs/integrations/document_loaders> |

> [!tip] 练习建议（原文）
> 用 `UnstructuredLoader` 或 `DirectoryLoader` 重新创建 Paestum 的 Word / PDF / txt 三种内容，作为练习。

##### 3.2.5 Progressively refining the final summary（p84-85）

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
import getpass

OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model_name="gpt-5-nano")

# 1) 单篇摘要链
doc_summary_template = """Write a concise summary of the following text:
{text}
DOC SUMMARY:"""
doc_summary_prompt = PromptTemplate.from_template(doc_summary_template)
doc_summary_chain = doc_summary_prompt | llm

# 2) 精炼链：把"当前累积摘要"与"新增文档内容"合并重新摘要
refine_summary_template = """
Your must produce a final summary from the current refined summary
which has been generated so far and from the content of an 
additional document.
This is the current refined summary generated so far:
{current_refined_summary}
This is the content of the additional document: {text}
Only use the content of the additional document if it is useful, 
otherwise return the current full summary as it is."""
refine_summary_prompt = PromptTemplate.from_template(refine_summary_template)
refine_chain = refine_summary_prompt | llm | StrOutputParser()

# 3) 遍历文档、逐篇精炼
def refine_summary(docs):
    intermediate_steps = []
    current_refined_summary = ''
    for doc in docs:
        intermediate_step = \
            {"current_refined_summary": current_refined_summary, 
             "text": doc.page_content}
        intermediate_steps.append(intermediate_step)
        current_refined_summary = refine_chain.invoke(intermediate_step)
    return {"final_summary": current_refined_summary,
            "intermediate_steps": intermediate_steps}

full_summary = refine_summary(all_docs)
print(full_summary)
```

> [!warning] 原文语法错误（显式标注）
> `refine_summary_template` 首行的 **"Your must produce"** 应为 **"You must produce"**——MEAP 稿笔误，请照此理解为 "You"。

> [!note] refine prompt 里最关键的一句设计
> `"Only use the content of the additional document if it is useful, otherwise return the current full summary as it is."`
> 这是一条**抗漂移约束**：防止新文档（可能不相关）污染已经成形的摘要。这条思路与 Ch8/Ch9 的各种"维护上下文稳定性"技巧同源。

> [!note] 返回值里为什么带 `intermediate_steps`
> 返回 dict 同时给出 `final_summary`（最终摘要）与 `intermediate_steps`（每一步的输入快照）——**便于观察摘要如何逐步演化**。作者鼓励你去观察每一阶段的变化（书上为节省篇幅做了 SHORTENED 截断）。

**真实输出片段（p86）**：

```text
{'final_summary': "**Final Summary:**\n\nPaestum, an ancient Greek city located
on the coast of the Tyrrhenian Sea in Magna Graecia, was established around 600
BC by settlers from Sybaris and originally named Poseidonia. The city flourished
as a Greek settlement [… SHORTENED …] those interested in ancient Greek culture
and architecture.", 'intermediate_steps': [{'current_refined_summary': '',
'text': 'Paestum ( PEST-əm, US also  PEE-stəm, Latin: [ˈpae̯stũː]) was a major
ancient Greek city on the coast of the Tyrrhenian Sea, in Magna Graecia. The
ruins of Paestum are famous for their three ancient Greek temples in the Doric
order dating from about 550 to 450 BC …'}
```

> [!note] 从输出读出的两点
> 1. **第一次迭代时 `current_refined_summary` 是空字符串**——refine 链要能处理冷启动。
> 2. `doc.page_content` 直接拿来当 `{text}`：这就是 §1.2.1 说的 Document 结构（content + metadata）在实践中的用法——**摘要只吃 content，metadata（来源文件名/页码）留给 Ch6 的引用溯源**。

#### 3.3 Summarization flowchart（p86）

> [!info] 建议复习原书图表：第 87 页 - 图 3.4 Summarization flowchart
> 一句话概括：决策树分两刀——① 单文档还是多文档；② 文本是否放得进上下文窗口。
> 核心结论（完整规则）：

| 情形 | 选择 |
|---|---|
| **单文档且塞得下** | **stuff**——把整篇塞进单个 prompt |
| **单文档塞不下** | **map-reduce** |
| **多文档且全部塞得下** | 也可以 **stuff** 进单个 prompt |
| **多文档塞不下（数量大）** | **map-reduce** |
| **多文档塞不下，但要求每篇核心都被保留** | **refine** |

> [!tip] 记忆锚点
> **stuff → map-reduce → refine**，是"**成本/速度** 递减、**保真度** 递增"的三档。选哪一档永远先看"能不能塞进去"。

#### 3.4 Summary（p87）

- 摘要是构建 LLM 应用的绝佳起点，因为它**直接明了**。
- 技术的选择取决于：**是摘要单个文档还是多个文档**、**文本是否放得进上下文窗口**。
- 通常摘要的第一步是**把每个原始文本源载入 LangChain Document 对象**。
- 对许多摘要任务，**map-reduce 是有效的**：map 阶段逐个摘要每个文档/chunk，reduce 阶段把这些摘要合并成最终摘要。
- 摘要多个文档时：**用合适的 loader 载入每个文档、分别摘要、然后逐步 refine**。

> [!question] 自测（Ch3）
> 1. `TokenTextSplitter(chunk_size=3000, chunk_overlap=100)` 两个参数分别控制什么？
> 2. LCEL 里 `a | b` 的语义是什么？`StrOutputParser()` 放在链尾的作用？
> 3. `RunnableLambda` 与 `RunnableParallel` 各自的用途？`X.map()` 又干了什么？
> 4. GPT-5 与 GPT-5-nano 处理《白鲸记》全文的成本分别是多少美元？token 数是多少？
> 5. `WikipediaLoader` 为什么返回列表而不是单个 Document？
> 6. map-reduce 与 refine 的取舍三要素是什么？

---

### 第 4 章 Building a research summarization engine（p89）

> [!tip] 本章定位
> 把 Ch3 的"摘要技巧"升级成一个**真正能用的产品**：输入一个研究问题，自动搜索 → 抓取 → 摘要 → 产出研究报告。
> 本章真正的技术产出是 **LCEL 的工程化用法**：把每一步做成 mini-chain，再合成 master chain，并用 `.map()` 做**两级并行**。
> 后续 Ch5 会把这同一套东西用 **LangGraph** 重写——**强烈建议把 Ch4 的 chain 版与 Ch5 的 graph 版对照着复习**，那一对照就是"为什么需要图"的全部理由。

本章覆盖：研究摘要引擎是什么、如何组织核心能力（搜索 / 抓取）、如何用 prompt engineering 生成搜索词与摘要、如何把流程拆成独立的 LangChain chain、如何把子链合成主链、如何应用 LCEL 高级特性做并行处理。

#### 4.1 Overview of a research summarization engine（p89）

**手工流程**：搜索 → 筛结果 → 读页面 → 做笔记 → 写摘要。
**半自动（图 4.1，p90）**：把每个页面文本拷进 ChatGPT 摘要，再把摘要拼进最终 prompt。

> [!info] 建议复习原书图表：第 91 页 - 图 4.2 Automated research summarization engine
> 一句话概括：**问一个问题 → 引擎执行搜索返回 URLs → 抓取并摘要网页 → 合成研究报告**。
> 核心结论：这一条流水线把"人的阅读劳动"外包给了 LLM，**而 LLM 在其中扮演的角色是"压缩器"**——每个网页都必须被压缩成摘要，才能让最终的报告 prompt 装得下。

- 构建路径：先实现搜索与抓取 → 配置 OpenAI LLM → 集成为 Python 应用。
- 最初作为**可执行文件**运行，**之后你如果愿意，可以把它暴露成 REST API**（呼应 §1.1.1 的"引擎即服务"）。

#### 4.2 Setting up the project（p91）

> [!note] 开发环境约定
> 作者假设使用 **Visual Studio Code + 免费的 Python 扩展**，Windows 平台（也可用 PyCharm 等替代品）。VS Code 下载：<https://code.visualstudio.com/download>

> [!info] 建议复习原书图表：第 92 页 - 图 4.3
> 一句话概括：Extensions 面板三步操作——① 选 Extensions 菜单；② 搜索框输入 python；③ 选择 **Python (from Microsoft)** 并 Install。
> 核心结论：无技术结论，属环境配置图；记住装的是**微软官方 Python 扩展**。

**VS Code 项目搭建步骤（p92-94）**：

1. 在源码区建空文件夹 `ch04` → VS Code 里 `File > Open Folder` 选中它。
2. `Terminal > New Terminal` 打开集成终端，Windows 下提示符类似：
   ```powershell
   C:\Github\building-llm-applications\ch04
   PS C:\Github\building-llm-applications\ch04>
   ```
3. 若是首次使用 VS Code，**只需执行一次**以启用终端：
   ```powershell
   PS C:\Github\building-llm-applications\ch04> Set-ExecutionPolicy -ExecutionPolicy AllSigned -Scope CurrentUser
   ```
4. 建虚拟环境并激活（省略完整路径）：
   ```powershell
   ... ch04> python -m venv env_ch04
   ... ch04> .\env_ch04\Scripts\activate
   (env_ch04) ... ch04> pip install -r requirements.txt
   ```
   所需包：**`langchain`、`langchain_openai`、`langchain_community`、`requests`、`bs4`、`duckduckgo-search`、`ddgs`**。

> [!warning] PowerShell 安全提示（p93）
> 在 PowerShell 里用 `activate.ps1` 激活时可能弹出"Do you want to run software from this untrusted publisher?"——输入 **`A`（Always run）**继续。

5. 建自定义 Run 配置，确保运行/调试都在 `env_ch04` 里：`Run > Open Configurations` → 打开 `launch.json` → 写入：

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python Debugger: Current File",
            "type": "debugpy",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "python": "${workspaceFolder}/env_ch04/Scripts/python.exe"
        }
    ]
}
```

> [!note] macOS / Linux 用户把 `"python"` 字段改成 `"${workspaceFolder}/env_ch04/bin/python"`（p94 NOTE）。

#### 4.3 Implementing the core functionality（p94）

三个必备能力：**① 网页搜索；② 从相关页面抽取文本；③ 一个用于初始化 LLM client 的工具函数**。

##### 4.3.1 Implementing web searching（p94）

用 **DuckDuckGo 搜索引擎的 LangChain wrapper**。其 `results` 方法返回一个对象列表，**每个对象的 URL 在名为 `"link"` 的属性里**。

`web_searching.py`：

```python
from langchain_community.utilities import DuckDuckGoSearchAPIWrapper
from typing import List

def web_search(web_query: str, num_results: int) -> List[str]:
    return [r["link"] 
            for r in DuckDuckGoSearchAPIWrapper().results(
                web_query, num_results)]
```

`web_searching_try.py`（测试）：

```python
from web_searching import web_search
result = web_search(
    web_query = "How many titles did Michael Jordan win?", 
    num_results=5)
print(result)
```

输出：

```python
['https://en.wikipedia.org/wiki/List_of_career_achievements_by_Michael_Jordan',
 'https://sportsbrief.com/nba/40447-michael-jordans-achievements-awards-a-list-mjs-accomplishments/',
 'https://www.rookieroad.com/basketball/how-many-championships-does-michael-jordan-have-5263621/',
 'https://www.hoopsaddict.com/michael-jordan-awards/',
 'https://www.wsn.com/nba/michael-jordan-championship-rings/']
```

> [!note] 为什么选 DuckDuckGo（p95 NOTE）
> LangChain 还提供 **`TavilySearchResults`** 和 **`GoogleSearchAPIWrapper`**，但**两者都需要 API key**；作者选 `DuckDuckGoSearchAPIWrapper` **正因为它不需要**。

> [!tip] VS Code 调试快捷键
> 不熟悉 VS Code 的话：**按 F5** 执行，然后选 `Python Debugger > Python File`；可以设断点并**按 F10 逐行执行**。

##### 4.3.2 Implementing web scraping（p96）

用 **Beautiful Soup**（一个 web scraper 库）抓取结果列表里的页面。Listing 4.1 `web_scraping.py`：

```python
#A Add request headers, otherwise Wikipedia will block the call
import requests
from bs4 import BeautifulSoup

def web_scrape(url: str) -> str:
    try:
        headers = {  #A
            "User-Agent": ( 
                "Mozilla/5.0 (Windows NT 10.0; Win64; x64) "
                "AppleWebKit/537.36 (KHTML, like Gecko) "
                "Chrome/124.0.0.0 Safari/537.36"
            ),
            "Accept-Language": "en-US,en;q=0.9",
        }
        response = requests.get(url, headers=headers, timeout=15)
        if response.status_code == 200:
            soup = BeautifulSoup(response.text, "html.parser")
            page_text = soup.get_text(separator=" ", strip=True)
            return page_text
        else:
            return f"Could not retrieve the webpage: Status code {response.status_code}"
    except Exception as e:
        print(e)
        return f"Could not retrieve the webpage: {e}"
```

| 要点 | 说明 |
|---|---|
| **User-Agent 必须伪造** | 不加请求头 **Wikipedia 会直接拦截调用**（`#A` 注释原话） |
| `timeout=15` | 15 秒超时，防止单个慢站拖垮整条流水线 |
| `soup.get_text(separator=" ", strip=True)` | 把 HTML 拉平成纯文本——**这一步会连导航栏、页脚、Cookie 提示一起拉进来** |
| 降级策略 | 非 200 返回状态码字符串；异常也返回错误字符串——**绝不抛异常中断整条链** |

真实输出片段（p97）印证了这一点：

> `List of career achievements by Michael Jordan - Wikipedia Jump to content Main menu Main menu move to sidebar hide Navigation Main page Contents Current events Random article About Wikipedia Contact us Donate Contribute Help Learn to edit Community portal Recent changes Upload file Languages …`

> [!note] 作者的态度（p97 原话）
> "**如你所见，抓取内容里大部分是不相关的，但先别担心；LLM 会把我们感兴趣的片段抽取出来。**"
> → **这是本书 RAG 思路的雏形**：不追求干净的检索，而是靠 LLM 在下游做噪声过滤。但要注意**这是昂贵且浪费 token 的做法**——Ch8 会专门优化这一点。

##### 4.3.3 Instantiating the LLM client（p97）

使用 **OpenAI GPT-5-nano**。在 `ch04` 根目录建 `.env` 文件：

```text
OPENAI_API_KEY=<YOUR_OPENAI_KEY>
```

（若从 GitHub 克隆或从 Manning 网站下载了 ZIP，**把 `.env_example` 重命名为 `.env`** 再替换 key。）

`llm_models.py`：

```python
#A Load the environment variables from the .env file
#B Get the OpenAI API key from the environment variables
#C Instantiate and return the ChatOpenAI model
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()                                      #A
openai_api_key = os.getenv("OPENAI_API_KEY")       #B

def get_llm():                                     #C
    return ChatOpenAI(openai_api_key=openai_api_key,
                      model_name="gpt-5-nano")
```

> [!warning] 原文矛盾（显式标注）
> 本节明确说"**we'll use the OpenAI GPT-5-nano model**"，代码也是 `model_name="gpt-5-nano"**。但 §4.6.4 与 §4.7.1 打印出的 `response_metadata` 里写着 **`'model_name': 'gpt-4o-mini-2024-07-18'`**。
> 这是 MEAP 稿从旧版本迁移到 GPT-5 系列时**遗留的旧输出截图/日志**。**以代码声明为准（gpt-5-nano）**，把 metadata 视作过时样本。

##### 4.3.4 JSON to Python object converter（p98）

把 LLM 返回的 JSON 文本转成 Python 对象（通常是 dict，有时是 list）。**JSON 格式错误时返回空 dict**。`utilities.py`：

```python
import json 

def to_obj(s):
    try:
        return json.loads(s)
    except Exception:
        return {}
```

> [!note] 这是全章反复出现的"防御性粘合剂"
> `to_obj` 的契约很简单：**成功给 dict/list，失败给 `{}`**。这让它在 LCEL 链尾可以安全当**普通函数 putting pipe 里**（`| StrOutputParser() | to_obj`）。
> 后续 Ch7 会用更严格的 Pydantic Output Parser 来替代这种"裸 json.loads"。

#### 4.4 Enhancing the architecture with query rewriting（p98）

> [!info] 建议复习原书图表：第 100 页 - 图 4.5
> 一句话概括：在图 4.2 之上加了一步——**先让 LLM 基于用户研究问题生成若干查询**，再交给搜索引擎；后续处理与图 4.2 一致。
> 核心结论：**"用 LLM 生成多个查询"是低成本、高收益的一步改造**，它第一次把 LLM 从"摘要者"提升为"查询规划者"——这个角色在 Ch9 的多查询生成、Ch12 的 router agent 里会被反复复用。

**query rewriting（多查询生成）的四个好处（p99 原文）**：

1. **澄清含糊或不清楚的查询**。
2. **修正可能混淆搜索引擎的语法/语法错误**。
3. **为过短的查询补充上下文**以改善结果。
4. **对复杂查询，拆成更简单的子查询**能为更好答案提供有用上下文。

> [!note] 这也是 Ch9 的伏笔
> 原文明确点出：这与"**用于增强 RAG 搜索的方法相似，我会在后面的章节讲**"（Ch9.2 的多查询生成就是它的 RAG 版本）。

示例（p99-100）：

```text
Generate three web search queries to research the following topic, aiming for a comprehensive
report: "How many titles did Michael Jordan win?"

1. "Michael Jordan NBA championships total"
2. "List of NBA titles won by Michael Jordan"
3. "Michael Jordan basketball career championships count"
```

> [!warning] 性能与成本的权衡（p101 原文，务必记住）
> 新架构**技术上更复杂，会引发性能担忧**：若串行处理，**响应时间线性增长——跑 4 次搜索就要 4 倍时间**。
> 解决办法是**并行化**（后面章节讲）。**本章策略：先串行实现，再探索并行。**
> 这正是 §4.7 存在的全部理由。

#### 4.5 Prompt engineering（p101）

三类 prompt 需要设计：**① 生成搜索查询；② 摘要各网页；③ 产出最终报告**。全部放在 `prompts.py`。

##### 4.5.1 Crafting Web Search Prompts（p101）

> [!note] 为什么要"选择助理"（persona 动态化）
> 用户可能问金融问题也可能问旅游问题。让 LLM **根据问题挑选合适的 persona**，比写死一个通用 persona 更好——因为**后续生成搜索词与报告都会带上这个 persona 的语气与专业视角**。

**Listing 4.2 `prompts.py`：选择并生成助理指令**

```python
from langchain_core.prompts import PromptTemplate

ASSISTANT_SELECTION_INSTRUCTIONS = """
You are skilled at assigning a research question to the correct 
research assistant. 
There are various research assistants available, each specialized
in an area of expertise. 
Each assistant is identified by a specific type. Each assistant
has specific instructions to undertake 
the research.  #A
How to select the correct assistant: you must select the 
relevant assistant depending on the topic of the question, 
which should match the area of expertise of the assistant.
------
Here are some examples on how to return the correct assistant
information, depending on the question asked.
Examples:
Question: "Should I invest in Apple stocks?"
Response: 
{{
"assistant_type": "Financial analyst assistant",
"assistant_instructions": "You are a seasoned finance
analyst AI assistant. Your primary goal is to compose 
comprehensive, astute, impartial, and methodically arranged
financial reports based on provided data and trends.",
"user_question": {user_question}
}}
Question: "what are the most interesting sites in Tel Aviv?"
Response: 
{{
"assistant_type": "Tour guide assistant",
"assistant_instructions": "You are a world-travelled
AI tour guide assistant. Your main purpose is to draft
engaging, insightful, unbiased, and well-structured 
travel reports on given locations, including history, 
attractions, 
and cultural insights.",
"user_question": "{user_question}"
}}
#A Assistant selection instructions prompt
Question: "Is Messi a good soccer player?"
Response: 
{{
"assistant_type": "Sport expert assistant",
"assistant_instructions": "You are an experienced AI
sport assistant. Your main purpose is to draft engaging,
insightful, unbiased, and well-structured sport reports on 
given sport personalities, or sport events, including 
factual details, statistics and insights.",
"user_question": "{user_question}"
}}
------
Now that you have understood all the above, select the
correct reserach assistant for the following question.
Question: {user_question}
Response:
""" 

ASSISTANT_SELECTION_PROMPT_TEMPLATE = PromptTemplate.from_template( 
    template=ASSISTANT_SELECTION_INSTRUCTIONS
)
```

> [!note] 两个关键设计（p103 原文）
> 1. **这是一个 few-shot prompt**——用三个示例让 LLM 理解我们的具体要求。
> 2. **指示 LLM 以 JSON 返回**，从而可以轻松转成 Python dict 进一步处理。

> [!warning] 三处必须知道的原文瑕疵（显式标注）
> 1. **`{{` / `}}` 双花括号**：这是 LangChain `PromptTemplate` 的**转义语法**——字面 JSON 花括号必须写成 `{{ }}`，否则会被当成输入变量占位符。**这是正确写法，不是笔误。**
> 2. 第一个示例里 `"user_question": {user_question}` **少了引号**（应为 `"{user_question}"`），与后两个示例不一致——**MEAP 稿不一致**。
> 3. 文末 `correct reserach assistant` 拼写错误（应为 research）；以及 `#A Assistant selection instructions prompt` 这个注释出现在了第三个示例之前的位置，实际它是给整个模板的首部注释。

##### 4.5.2 Crafting Summarization Prompts（p103-105）

**Listing 4.3：把用户查询重写成多个 web 搜索**

```python
WEB_SEARCH_INSTRUCTIONS = """
{assistant_instructions}
Write {num_search_queries} web search queries to gather 
as much information as possible 
on the following question: {user_question}. Your objective is
to write a report based on the information you find.
You must respond with a list of queries such as 
query1, query2, query3 in the following format: 
[
{{"search_query": "query1", "user_question": "{user_question}" }},
{{"search_query": "query2", "user_question": "{user_question}" }},
{{"search_query": "query3", "user_question": "{user_question}" }}
]
"""
WEB_SEARCH_PROMPT_TEMPLATE = PromptTemplate.from_template(
    template=WEB_SEARCH_INSTRUCTIONS
)
```

> [!note] `{assistant_instructions}` 占位符的来源
> 它会被**上一个 assistant selection prompt 输出的 `assistant_instructions`** 填充——这就是"链"的物理含义。

> [!note] 为什么每个元素都重复携带 `user_question`（p104 原文）
> **在输出中包含用户问题，保证整个过程的连续性**，让我们可以在后续基于链的代码里按需使用它。
> → 这是**链式编程的实用技巧**：把"全局不变的信息"沿数据流一路透传，避免每个节点都去查外部状态。

##### 4.5.3 Research Report prompt（p105）

**Listing 4.5（编号见下方矛盾标注）：研究报告 prompt**

```python
# Research Report prompts adapted from 
# https://github.com/assafelovic/gpt-researcher/blob/master/gpt_researcher/master/prompts.py
RESEARCH_REPORT_INSTRUCTIONS = """
You are an AI critical thinker research assistant. Your sole 
purpose is to write well written, critically acclaimed, 
objective and structured reports on given text.
Information: 
--------
{research_summary}
--------
Using the above information, answer the following question 
or topic: "{user_question}" in a detailed report -- \
The report should focus on the answer to the question, 
should be well structured, informative, \
in depth, with facts and numbers if available and a minimum of 1,200 words.
You should strive to write the report as long as you can using 
all relevant and necessary information provided.
You must write the report with markdown syntax.
You MUST determine your own concrete and valid opinion based 
on the given information. Do NOT infer general and meaningless
conclusions.
Write all used source urls at the end of the report, and make sure 
to not add duplicated sources, but only one reference for each.
You must write the report in apa format.
Please do your best, this is very important to my career.""" 
RESEARCH_REPORT_PROMPT_TEMPLATE = PromptTemplate.from_template(
    template=RESEARCH_REPORT_INSTRUCTIONS
)
```

> [!note] 这段 prompt 里值得抄的五个技巧
> 1. **`minimum of 1,200 words`**——显式的长度下限，防止模型偷懒写三段话。
> 2. **`You MUST determine your own concrete and valid opinion … Do NOT infer general and meaningless conclusions.`**——**反套话约束**，这是"拒绝正确废话"的关键一句。
> 3. **`Write all used source urls at the end … only one reference for each.`**——强制引用溯源（呼应 §1.5.2 的"让 LLM 引用来源"）。
> 4. **`You must write the report in apa format.`**——指定格式标准。
> 5. **`Please do your best, this is very important to my career.`**——"情感加压"收尾（源自 GPT Researcher 项目，业界常见 prompt hack）。

> [!note] Listing 4.4（摘要结果页 prompt）

```python
SUMMARY_INSTRUCTIONS = """
Read the following text:
Text: {search_result_text} 
-----------
Using the above text, answer in short the following question.
Question: {search_query}
If you cannot answer the question above using the text provided
above, then just summarize the text. 
Include all factual information, numbers, stats etc if available.
"""
SUMMARY_PROMPT_TEMPLATE = PromptTemplate.from_template(
    template=SUMMARY_INSTRUCTIONS
)
```

> [!warning] 原文章节/图表编号混乱（显式标注）
> - §4.6 开头说"following the steps laid out in the architectural diagram in **Figure 4.3**"，但按上下文指的显然是 **图 4.2（或 4.5）**——图 4.3 是 VS Code 扩展面板截图。
> - Listing 编号在排版上也有错位："Listing 4.5" 的标题出现在 p106 顶部（研究报告 prompt），而 Listing 4.4（摘要 prompt）出现在 p105。**内容本身无误，编号顺序在 PDF 里被分页打乱。**

#### 4.6 Initial implementation（p106-114）

目标文件：`research_engine_seq.py`（**sequential = 串行版本**）。

##### 4.6.1 Importing Functions and Prompt Templates（p107）

```python
from web_searching import web_search
from web_scraping import web_scrape
from llm_models import get_llm
from utilities import to_obj
from prompts import (
    ASSISTANT_SELECTION_PROMPT_TEMPLATE,
    WEB_SEARCH_PROMPT_TEMPLATE,
    SUMMARY_PROMPT_TEMPLATE,
    RESEARCH_REPORT_PROMPT_TEMPLATE
)
```

##### 4.6.2 Setting constants and input variables（p107）

```python
NUM_SEARCH_QUERIES = 2
NUM_SEARCH_RESULTS_PER_QUERY = 3
RESULT_TEXT_MAX_CHARACTERS = 10000
question = 'What can I see and do in the Spanish town of Astorga?'
```

> [!note] 成本测算（p107，原文真实数字）
> **准确度与报告多样性取决于你设置的网络搜索数与每次搜索的结果数**，但同时要考虑预算。
> 示例：**4 次搜索 × 每次 5 个结果 = 摘要 20 个网页**，按**每页约 2000 tokens**计 → **20 × 2000 = 40,000 tokens**。
> 若用 **OpenAI GPT-5 Mini，约 $0.00005 / 1,000 output tokens** → **约 $0.002 每次研究请求**。
> 作者把配置数设得更低（`2` 与 `3`），可根据需要调整。

##### 4.6.3 Instantiating the LLM client（p107）

```python
llm = get_llm()
```

##### 4.6.4 Generating the web searches and collecting the results（p108）

① **选择助理 + 生成指令**：

```python
assistant_selection_prompt = ASSISTANT_SELECTION_PROMPT_TEMPLATE.format(user_question=question)
assistant_instructions = llm.invoke(assistant_selection_prompt)
print(assistant_instructions)
```

真实返回（含 metadata，p108）：

```python
content='{\n    "assistant_type": "Tour guide assistant",\n
"assistant_instructions": "You are a world-travelled AI tour guide assistant.
Your main purpose is to draft engaging, insightful, unbiased, and well-structured
travel reports on given locations, including history, attractions, and cultural
insights.",\n    "user_question": "What can I see and do in the Spanish town of
Astorga"\n}' response_metadata={'token_usage': {'completion_tokens': 82,
'prompt_tokens': 432, 'total_tokens': 514}, 'model_name': 'gpt-4o-mini-2024-07-
18', 'system_fingerprint': 'fp_3bc1b5746c', 'finish_reason': 'stop', 'logprobs':
None}
```

> [!tip] VS Code 调试流程（p108 原文步骤）
> 1. 在 `llm = get_llm()` 这一行左侧点击设置断点。
> 2. 点左侧栏 `Run & Debug` 图标（Windows 快捷键 **Ctrl+Shift+D**）。
> 3. 顶部下拉选择 §4.2 创建的 **"Python Debugger: Current File"** 配置，点旁边的播放键启动调试。
> 4. 命中断点后，在**左上角 Variables 面板**查看 `assistant_instructions` 的值；也可在底部的 **Debug Console** 里手动 print。

> [!note] 关键：`content` 属性
> 有用的信息在 **`content` 属性**里。用 `to_obj()` 把它转成 Python 对象：

```python
assistant_instructions_dict = to_obj(assistant_instructions.content)
```

```python
{'assistant_type': 'Tour guide assistant', 'assistant_instructions': 'You are a
world-travelled AI tour guide assistant. Your main purpose is to draft engaging,
insightful, unbiased, and well-structured travel reports on given locations,
including history, attractions, and cultural insights.', 'user_question': 'What
can I see and do in the Spanish town of Astorga?'}
```

② **生成 Web 搜索**（输入来自上一步的 `assistant_instructions`）：

```python
web_search_prompt = WEB_SEARCH_PROMPT_TEMPLATE.format(
    assistant_instructions=assistant_instructions_dict['assistant_instructions'],
    num_search_queries=NUM_SEARCH_QUERIES,
    user_question=assistant_instructions_dict['user_question'])
web_search_queries = llm.invoke(web_search_prompt)
web_search_queries_list = to_obj(web_search_queries.content.replace('\n', ''))
```

```python
[{'search_query': 'Astorga attractions', 'user_question': 'What can I see and do
in the Spanish town of Astorga?'}, {'search_query': 'Astorga history',
'user_question': 'What can I see and do in the Spanish town of Astorga?'}]
```

> [!note] 一个容易忽略但重要的处理
> `web_search_queries.content.replace('\n', '')` —— **先剥掉换行再 `json.loads`**。LLM 喜欢输出带缩进的美化 JSON，而 `json.loads` 虽然能容忍换行……但**追加读写更好strip/校验**。实践中更稳的做法是剥掉 markdown 代码围栏（```` ```json ````）后再解析。

③ **执行搜索收集 URLs**：

```python
searches_and_result_urls = [{
    'result_urls': web_search(web_query=wq['search_query'], 
                              num_results=NUM_SEARCH_RESULTS_PER_QUERY), 
    'search_query': wq['search_query']} 
    for wq in web_search_queries_list]
```

④ **扁平化**（让每个 dict 只含一个 query + 一个 URL）：

```python
search_query_and_result_url_list = []
for qr in searches_and_result_urls:
    search_query_and_result_url_list.extend([{
        'search_query': qr['search_query'], 
        'result_url': r} 
        for r in qr['result_urls']])
```

> [!warning] 原文数字前后不一致（显式标注，p109-110）
> - 常量 `NUM_SEARCH_QUERIES = 2`，但 p109 的 `searches_and_result_urls` 示例输出里**有 3 个 dict（3 次搜索）**。
> - p109 说"用户查询的结果是每个 query 对应 3 个 URL（此处 3 个）"，随后扁平化后书上写"**现在 `search_query_and_result_url_list` 有 6 个 dict，正如预期**"——**若 3 个 query × 3 个 URL 应为 9 个**；示例实际列出了 6 个（2 query × 3 URL）。
> - p111 又说 `result_text_list` 有 **6 个** dict，而 p112 却说 `result_text_summary_list` 是 **9 个** dict。
> **这是 MEAP 稿多次跑不同配置产生的输出混贴**，记住代码逻辑本身：**`len(result_text_*)` = query 数 × 每 query 结果数**。

##### 4.6.5 Scraping the web results（p111）

```python
result_text_list = [{
    'result_text': web_scrape(url=re['result_url'])[:RESULT_TEXT_MAX_CHARACTERS],
    'result_url': re['result_url'],
    'search_query': re['search_query']}
    for re in search_query_and_result_url_list]
```

| 关键处理 | 说明 |
|---|---|
| `[:RESULT_TEXT_MAX_CHARACTERS]`（**10000**） | **截断每页文本到 1 万字符**，这是最朴素的成本控制——防止某个超长页面撑爆上下文 |
| 保留 `result_url` / `search_query` | 为后续"引用来源"与"追问"保留元数据 |

##### 4.6.6 Summarizing the web results（p111-112）

```python
result_text_summary_list = []
for rt in result_text_list: 
    summary_prompt = SUMMARY_PROMPT_TEMPLATE.format(
        search_result_text=rt['result_text'], 
        search_query=rt['search_query'])
    text_summary = llm.invoke(summary_prompt)
    result_text_summary_list.append({
        'text_summary': text_summary,
        'result_url': rt['result_url'],
        'search_query': rt['search_query']})
```

> [!note] 每个元素都带三件套：`text_summary` + `result_url` + `search_query`
> 这是 **grounded summary** 的最小数据结构——**摘要必须能指回它的出处**。Ch6 的 RAG 会把这套思路标准化为 Document 的 `metadata`。

##### 4.6.7 Generating the research report（p112-114）

```python
# 1) 每条 dict 转成 "Source URL + Summary" 的字符串
stringified_summary_list = [
    f'Source URL: {sr["result_url"]}\nSummary: {sr["text_summary"]}' 
    for sr in result_text_summary_list]

# 2) 全部拼成一个文本块
appended_result_summaries = '\n'.join(stringified_summary_list)

# 3) 灌进报告模板
research_report_prompt = RESEARCH_REPORT_PROMPT_TEMPLATE.format(
    research_summary=appended_result_summaries,
    user_question=question
)
research_report = llm.invoke(research_report_prompt)
print(f'strigified_summary_list={stringified_summary_list}')
print(f'merged_result_summaries={appended_result_summaries}')
print(f'research_report={research_report}')
```

> [!note] 最终报告的骨架还原了一条 reduce
> **各页摘要 →（join）→ 单个文本块 →（一个 prompt）→ 最终报告**。
> 这与 Ch3 的 reduce 是完全同一套：**用 join 折叠 + 用 LLM 再压一次**。

> [!warning] 原文打字错误
> 变量名 `strigified_summary_list` 应为 **`stringified_summary_list`**（少了一个 n）——MEAP 稿笔误，出现在 print 语句里。

真实报告片段（p110/114，Astorga 相关）：报告包含 `# Introduction` / `# Historical and Cultural Significance` / `# Top Attractions in Astorga` / `## Episcopal Palace` 等 Markdown 章节，提到：
- Astorga 人口**超过 11,000** 人，位于 Castilla y León 自治区 León 省，是 **Maragatería** 县首府；
- 公元**前 14 年**建立的罗马定居点 **Asturica Augusta**；朝圣之路 **Camino de Santiago** 的两条线路在此交汇；
- 15 世纪的 Astorga 主教座堂（哥特+文艺复兴+巴洛克混合风格）、**Antoni Gaudí** 设计的新哥特式**主教宫（Episcopal Palace）**。

> [!note] 收尾评价（p115 原文）
> 初版可用、能产出预期报告，**但有点慢，因为串行为。若设成 10 次搜索 × 每次 10 个结果，耗时会显著增加。**
> **能更快吗？当然可以——下一节引入 LCEL。**

#### 4.7 Reimplementing the research summary engine in LCEL（p115）

> [!note] LANGCHAIN EXPRESSION LANGUAGE (LCEL) 侧边栏（p116，必背）
> 强烈推荐使用 LCEL。它通过创建与执行 chain 让你高效与 LLM / chat model 交互，带来四类收益：
>
> | 能力 | 说明 |
> |---|---|
> | **Fallback** | 可以为错误处理添加兜底动作 |
> | **Parallel Execution** | **独立组件同时执行**以提升性能 |
> | **Execution Modes** | 支持先用同步模式开发，**再切换成 streaming / batch / 异步**模式 |
> | **LangSmith Tracing** | 升级到 LangSmith 时**自动记录执行步骤**，便于调试监控 |
>
> **Runnable 协议**：chain 遵循 Runnable 协议，要实现 `invoke()`、`stream()`、`batch()` 及它们的异步版本。LangChain 保证其组件（如 `PromptTemplate`、`JsonOutputFunctionsParser`）都遵循这套标准。
> 一句话总结：**LCEL 用统一接口 + 组合工具 + 易并行化来简化复杂 chain 的创建。**

> [!info] 建议复习原书图表：第 116 页 - 图 4.6
> 一句话概括：实现策略——**每个处理步骤各做一条 mini-chain，全部集成进 master "Web Research" chain**。
> 核心结论：**这就是"分而治之"的 chain 设计模式**：每步可独立测试，最后一根纵管子把它们接起来。

**四条 mini-chain（p117）**：

| Chain | 职责 |
|---|---|
| **Assistant Instructions chain** | 从候选中选出最合适的研究助理，并**生成定义其技能与目的的 system prompt** |
| **Web Searches chain** | 基于用户问题生成多个 web 搜索——**提供不同视角的上下文，或把复杂查询拆成更简单的** |
| **Search and Summarization chain** | 执行搜索、取回 URLs、抓取网页、**摘要每个页面** |
| **Research Report chain** | 用原始问题 + 各摘要**合成**最终答案 |

> [!info] 建议复习原书图表：第 117 页 - 图 4.7
> 一句话概括：Search and Summarization chain 本身是**复合 chain**——由"web 搜索"、"抓取并摘要"、"把摘要编译成单个文本块"三条链组成。
> 核心结论：**复合 chain 是 LCEL 的核心组织原则**——一个 chain 可以是另一个 chain 的组件，从而支持任意层级嵌套。

> [!info] 建议复习原书图表：第 118 页 - 图 4.8
> 一句话概括：并行化发生在**两个层级**——① Web Searches chain 发起的**每次 web 搜索**各跑一个 Search and Summarization chain 实例；② Search Result URLs chain 产生的**每个 URL** 各跑一个 Result Text and Summary chain 实例。
> 核心结论：**两级 `.map()` 并行是本章性能提升的全部来源**——串行版慢的根因正是这两个嵌套循环。

##### 4.7.1 Assistant Instructions chain（p118-120）

第一版（`chain_1_1.py`）：

```python
from llm_models import get_llm
from prompts import (
    ASSISTANT_SELECTION_PROMPT_TEMPLATE, 
)
from langchain_core.output_parsers import StrOutputParser

assistant_instructions_chain = (
    ASSISTANT_SELECTION_PROMPT_TEMPLATE | get_llm() 
)
```

测试（返回的是完整 `AIMessage` 对象，需手动取 `.content`）。

> [!note] 第二版的三个增强（p120 原文，`chain_1_2.py`）

```python
from llm_models import get_llm
from utilities import to_obj
from prompts import (
    ASSISTANT_SELECTION_PROMPT_TEMPLATE, 
)
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

assistant_instructions_chain = (
    {'user_question': RunnablePassthrough()} 
    | ASSISTANT_SELECTION_PROMPT_TEMPLATE 
    | get_llm() | StrOutputParser() | to_obj
)
```

```python
# chain_try_1_2.py
from chain_1_2 import assistant_instructions_chain
question = 'What can I see and do in the Spanish town of Astorga?'
assistant_instructions_dict = assistant_instructions_chain.invoke(question)
print(assistant_instructions_dict)
# {'assistant_type': 'Tour guide assistant', 'assistant_instructions': 'You are a
#  world-travelled AI tour guide assistant. …', 'user_question': 'What can I see and do in
#  the Spanish town of Astorga?'}
```

| 改动 | 原理解释（原文 p120） |
|---|---|
| 加 `{'user_question': RunnablePassthrough()}` | 虽然 `ASSISTANT_SELECTION_PROMPT_TEMPLATE` 会**自动把输入文本匹配到 `{user_question}` 字段**，但**显式地用 `RunnablePassthrough()` 把输入问题映射成 dict 的 `user_question` 属性更安全**；这些信息对后续步骤很重要 |
| 加 `StrOutputParser()` | **从 LLM 的 `content` 属性中提取文本**，简化输出处理 |
| 链尾接 `to_obj`（普通函数） | 把响应转成 Python dict，便于在链中使用 |

> [!tip] 记忆锚点：`RunnablePassthrough()`
> 它的签名意图是"**原样透传输入**"。写成 `{'user_question': RunnablePassthrough()}` 时，整条 chain 的入参（一个字符串）被包成 `{'user_question': <该字符串>}`，从而**明确告诉 PromptTemplate 该填充哪个变量**。
> 这是 LCEL 里最常见的"**给 PromptTemplate 喂 dict**"惯用法。

> [!warning] 原文打字错误
> p120 的 "This **iis** also beneficial" 应为 "**it is**"——MEAP 稿笔误。

##### 4.7.2 Web Searches chain（p121-122）

**Listing 4.6（`chain_2_1.py`）**：

```python
from llm_models import get_llm
from utilities import to_obj
from prompts import (
    WEB_SEARCH_PROMPT_TEMPLATE
)
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableLambda

NUM_SEARCH_QUERIES = 2

web_searches_chain = (
    RunnableLambda(lambda x:
        {
            'assistant_instructions': x['assistant_instructions'],
            'num_search_queries': NUM_SEARCH_QUERIES,
            'user_question': x['user_question']
        }
    )
    | WEB_SEARCH_PROMPT_TEMPLATE 
    | get_llm() | StrOutputParser() | to_obj 
)
```

> [!note] 为什么这里必须用 `RunnableLambda`
> 上一条链的输出是 `{assistant_type, assistant_instructions, user_question}` 三键 dict，而 `WEB_SEARCH_PROMPT_TEMPLATE` 需要 `{assistant_instructions, num_search_queries, user_question}`。
> **`RunnableLambda` 在这里扮演"字段挑选 + 注入常量"的适配器角色**——这是 LCEL 里最实用的一个模式。

测试（**Listing 4.7**，用一段 mock 字符串模拟上游输出，p122）：

```python
from utilities import to_obj
from chain_2_1 import web_searches_chain

assistant_instruction_str = '{"assistant_type": "Tour guide assistant", … }'
assistant_instruction_dict = to_obj(assistant_instruction_str)
web_searches_list = web_searches_chain.invoke(assistant_instruction_dict)
print(web_searches_list)
# [{'search_query': 'Things to do in Astorga Spain', 'user_question': 'What can I see and do in the Spanish town Astorga'},
#  {'search_query': 'Attractions in Astorga Spain', …},
#  {'search_query': 'Historical sites in Astorga Spain', …}]
```

> [!tip] 单测方法论
> **用一段写死的字符串模拟上游输出来测试下游 chain**——这是 LCEL 链开发的标准做法：**每条 mini-chain 独立可测**。这也是为什么 §4.7 要把它拆成 4 个 chain。

> [!warning] 原文矛盾
> `NUM_SEARCH_QUERIES = 2`，但上面的输出有 **3 条** search_query。LLM 不严格遵守数量要求——**实践建议：需要严格数量时应在代码侧截断/校验，而不是只靠 prompt**。

##### 4.7.3 Search and Summarization chain（p122-128）

拆成三个亚链：**Search result URLs chain / Search result Text and Summary chain / Joined summary chain**。

**① SEARCH RESULT URLS CHAIN（Listing 4.8，`chain_3_1.py`）**：

```python
from web_searching import web_search
from langchain_core.runnables import RunnableLambda

NUM_SEARCH_RESULTS_PER_QUERY = 3

search_result_urls_chain = (
    RunnableLambda(lambda x: 
        [
            {
                'result_url': url, 
                'search_query': x['search_query'],
                'user_question': x['user_question']
            }
            for url in web_search(
                web_query=x['search_query'], 
                num_results=NUM_SEARCH_RESULTS_PER_QUERY)
        ]
    )
)
```

> [!note] 三个要点（p123 原文）
> - 用 lambda 把 `web_query` 参数传给 `web_search()`，并把输出格式化成**一个 dict 列表**，每个 dict 含 **URL + 来自上游的数据（search query / 原始 user question）**——这些在后续阶段都有用。
> - lambda 的输入来自**上游 Web Searches chain 的输出**。
> - **这一步输出的是"一对多"**：1 个 query → N 个 dict，为后面的 `.map()` 铺路。

**② SEARCH RESULT TEXT AND SUMMARY CHAIN（Listing 4.10，`chain_4_1.py`）**：

```python
from llm_models import get_llm
from web_scraping import web_scrape
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableLambda, RunnableParallel
from prompts import (
    SUMMARY_PROMPT_TEMPLATE
)

RESULT_TEXT_MAX_CHARACTERS = 10000

search_result_text_and_summary_chain = (
    RunnableLambda(lambda x:
        {
            'search_result_text': 
                web_scrape(url=x['result_url'])[:RESULT_TEXT_MAX_CHARACTERS],
            'result_url': x['result_url'], 
            'search_query': x['search_query'],
            'user_question': x['user_question']
        }
    )
    | RunnableParallel (
        {
            'text_summary': SUMMARY_PROMPT_TEMPLATE | get_llm() | StrOutputParser(),
            'result_url': lambda x: x['result_url'],
            'user_question': lambda x: x['user_question']            
        }
    )
    | RunnableLambda(lambda x: 
        {
            'summary': f"Source Url: {x['result_url']}\nSummary: {x['text_summary']}",
            'user_question': x['user_question']
        }
    ) 
)
```

> [!note] `RunnableParallel` 在这里的真实作用（p126 原文，本章最关键的一处解释）
> `RunnableParallel` 让**内部 chain（生成 `text_summary`）与依赖于同一输入的其他操作（此处是两个 lambda）同时执行**——输入来自最初的 `RunnableLambda`。
> 换句话说：**`RunnableParallel` 的价值是把"需要昂贵 LLM 调用的字段"与"只需廉价取值的字段"并行处理**，最终合成一个 dict。

**③ ASSEMBLING THE SEARCH AND SUMMARIZATION CHAIN（Listing 4.12，`chain_5_1.py`）**：

```python
from llm_models import get_llm
from prompts import (
    RESEARCH_REPORT_PROMPT_TEMPLATE
)
from chain_1_2 import assistant_instructions_chain
from chain_2_1 import web_searches_chain
from chain_3_1 import search_result_urls_chain
from chain_4_1 import search_result_text_and_summary_chain
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableLambda

search_and_summarization_chain = (
    search_result_urls_chain 
    | search_result_text_and_summary_chain.map()  # parallelize for each url
    | RunnableLambda(lambda x: 
        {
            'summary': '\n'.join([i['summary'] for i in x]), 
            'user_question': x[0]['user_question'] if len(x) > 0 else ''
        }
    )
)
```

> [!info] 建议复习原书图表：第 127 页 - 图 4.9
> 一句话概括：Search Result URLs chain 产生多个 URL → **每个 URL 触发一个 Result Text and Summary chain 实例并行运行** → 各实例的摘要由 Joined Summary chain 汇总成单个文本串。
> 核心结论：**`.map()` 是把"1→N 扇出"写进 LCEL 的原生手段**；扇出之后必须要有一个 reduce（此处是内联的 Joined Summary）把它扇回 1。

##### 4.7.4 Web Research chain（p128-130）

**Listing 4.13（master chain）**：

```python
web_research_chain = (
    assistant_instructions_chain 
    | web_searches_chain 
    | search_and_summarization_chain.map()  # parallelize for each web search
    | RunnableLambda(lambda x:
        {
            'research_summary': '\n\n'.join([i['summary'] for i in x]),
            'user_question': x[0]['user_question'] if len(x) > 0 else ''
        }
    )
    | RESEARCH_REPORT_PROMPT_TEMPLATE | get_llm() | StrOutputParser()
)
```

```python
# chain_try_5_1.py
from chain_5_1 import web_research_chain
question = 'What can I see and do in the Spanish town of Astorga?'
web_research_report = web_research_chain.invoke(question)
print(web_research_report)
```

> [!info] 建议复习原书图表：第 129 页 - 图 4.10
> 一句话概括：Web Searches chain 的每次搜索各触发一个 **Search and Summarization chain 实例并发执行**，各产出一条摘要；这些摘要再由 **Research Report chain** 编译成最终报告。
> 核心结论：**master chain 里出现了第二级 `.map()`**——整条流水线形成了"**助理选择（1）→ 查询生成（N）→ 每查询开 MAP over URLs（M）→ join → 报告（1）**"的两级扇出扇入结构。

> [!note] 两个 join 的分隔符细节
> - 内层（各 URL 摘要之间）：`'\n'.join(...)`（单换行）
> - 外层（各查询摘要之间）：`'\n\n'.join(...)`（**双换行**，分隔更大单元）
> - 两处都有 `x[0]['user_question'] if len(x) > 0 else ''` 的**空列表防御**——因为 `.map()` 的输入可能为空。

> [!note] NOTE：灵感来源（p131 原文）
> 这个引擎的实现**受开源项目 GPT Researcher 启发**（<https://github.com/assafelovic/gpt-researcher>）。
> 它是一个稳健平台，支持多种搜索引擎与 LLM，并有 memory 与 compression 特性；**它不使用 LCEL**，作者把其核心功能改造成 LCEL 框架是为了讲清若干技术点。
> 推荐去读它的代码并在本机跑起来——**这是学习"带 Web UI 的完整 LLM 应用"的好途径**，而不只是引擎本身。

#### 4.8 Summary（p131）

- 研究摘要引擎是**围绕 LLM 构建**的，用于高效处理。
- 引擎工作流：① 接收用户研究问题 → ② **在 LLM 协助下**生成 web 搜索以收集相关信息 → ③ 用 LLM 摘要每个搜索结果 → ④ 把这些摘要合并成详细报告。
- 该引擎可用 Visual Studio Code 开发。
- 关键组件：**web 搜索、web 抓取、LLM 交互**。
- Prompt engineering 在三个地方至关重要：**从用户问题制作 web 搜索 / 摘要搜索结果 / 创建最终报告**。
- **LCEL 帮助把工作流组织成一条主链加若干副链**；可用多种技术**并行化这些副链**以提升效率。

> [!question] 自测（Ch4）
> 1. 为什么选 DuckDuckGoSearchAPIWrapper 而不是 Tavily / Google wrapper？
> 2. `web_scrape()` 里为什么要伪造 User-Agent？`timeout=15` 防的是什么？
> 3. `to_obj()` 解析失败时返回什么？为什么这样设计？
> 4. query rewriting 的四个好处？
> 5. LCEL 的四大收益（Fallback / Parallel / Execution Modes / LangSmith Tracing）分别是什么？
> 6. `{'user_question': RunnablePassthrough()}` 的作用？
> 7. 本章的 `.map()` 出现在哪两层？内层 join 与外层 join 的分隔符分别是什么？
> 8. 报告 prompt 里那句"反套话约束"原话是什么？

---

### 第 5 章 Agentic workflows with LangGraph（p132）

> [!tip] 本章定位
> **全书的转折点**。前四章是"链"，从这一章开始是"图"。
> 一句话概括本章论点：**当 flow 需要根据中间结果"回头重来"时，linear chain 就撑不住了，必须上 stateful graph。**
> 本章的教学手法非常值得学习：**不抽象地讲 LangGraph，而是把第 4 章那个 Web Research 应用整体重写一遍**，让你亲眼看到同样的功能用两种范式的差别。

本章覆盖：agentic workflows 与 agents 概览、**LangGraph** 基础与状态管理、从 LangChain chains 迁移到 agentic workflow。

> [!abstract] 为什么要这一章（p132 原文）
> LLM 驱动的新一代应用需要的**不只是简单的 prompt-response 交换**。随着复杂度上升，**agentic workflows 变得必不可少**——这是一种模式：**LLM 借助预定义组件与显式状态管理来编排结构化的多步流程**。
> **Agentic workflows 遵循明确且一致的步骤序列；它们不在执行过程中动态改进行为**，而是强调**可靠性、透明性与可控性**。LLM 在清晰边界内做决策，确保每个阶段都结构化且可复现。
> 本书后面会更进一步——讲那些在此原则之上实现**更高自主性与适应性**的 agent 架构。

#### 5.1 Understanding Agentic Workflows and Agents（p132）

> [!info] 建议复习原书图表：第 133 页 - 图 5.1
> 一句话概括：**Workflows** 用 LLM 从**固定的一组选项**中选下一步（如把请求路由给 SQL 库或 REST API，再用结果合成答案）；**Agents** 则**动态选择与组合工具**来达成目标。
> 核心结论：**区分 workflow 与 agent 的分水岭是"下一步的候选集是否固定"**——固定的叫 workflow，模型自己拼出来的叫 agent。

> [!note] 术语警告（p132 原文）
> 这两个术语**经常混用，但存在重要差异**——深入之前必须先分清。
>
> | | **Agentic workflow（workflow）** | **Agent** |
> |---|---|---|
> | 流程 | **固定的、预先确定的步骤序列** | 动态、按需生成 |
> | LLM 的角色 | **从预定义选项中做选择**，帮助完成任务并管理整体流程 | **不止执行任务**：会推理、决策，**依据可用工具与演化的上下文动态决定下一步** |
> | 行为特征 | 保持**结构化、可预测**的路径 | 可**基于新信息与变化的目标实时适应** |
> | 强调 | 可靠性、透明性、可控性 | 自主性、适应性 |
> | 工具（"tool"） | 通常指**返回或处理数据的函数** | 同上，但由模型自己选择组合 |

##### 5.1.1 Workflows（p133）

> [!info] 建议复习原书图表：第 134 页 - 图 5.2
> 一句话概括：**Controller-Worker 模式**——LLM 作为 controller，**按某种序列给 workers 分派任务**；**Router 模式**——LLM **仅依据上下文把任务导向合适的 worker**。
> 核心结论：**Controller-Worker 强调"顺序编排"，Router 强调"选择分支"**——Ch12 的 router-based travel assistant 与 supervisor 正是这两种模式在 agent 世界的对应物。

> [!note] 本章范围声明
> 本章**聚焦 Workflows**，要把第 4 章的 Web Research 应用改造成 LangGraph 的 agentic workflow。

##### 5.1.2 Agents（p135）

- LLM-based agents 用语言模型**感知数据、对其推理、决定行动、达成目标**。
- 高级 agent 会**保留过往交互的记忆**，构建动态工作流，甚至**从反馈中学习**。
- 与固定的 prompt-response 系统不同，**agent 会基于实时数据与可用工具生成新的流程**。
- **多工具 agent 与更复杂的多智能体系统留到本书最后一部分，Ch11 到 Ch14**。

##### 5.1.3 When to Use Agent-Based Architectures（p135）

> [!note] 何时该上 workflow / agent（p135 原文四条触发条件）
> 当你的应用需要：① **把复杂任务拆成更小的步骤**；② **基于先前结果做决策**；③ **访问外部工具或数据**；④ **在长时间交互中保持上下文**。
> **最佳实践**：只有当用例**真正受益于显式状态管理与动态控制**时才采用——**要在"额外能力"与"增加的复杂度"之间权衡**。
> 原文也承认：**workflow 与 agent 概念紧密相关且常常重叠，二者之间没有清晰的分界线**。

> [!tip] TIP：强烈推荐的延伸阅读（p135）
> Anthropic 的文章 **"Building Effective AI Agents"**（<https://www.anthropic.com/engineering/building-effective-agents>），用于深入理解 workflows、agents 以及何时使用它们。

##### 5.1.4 Agent Development Frameworks（p135-136）

> [!note] 框架全景对比表（p135-136，建议做成自己的选型备忘）

| 框架 | 定位 / 优势 | 代价 / 局限 |
|---|---|---|
| **LangGraph** | 用**基于图的执行**处理 **stateful、persistent 的 agentic workflows**，处理复杂应用强大 | **可能需要更多技术专长**（学习曲线） |
| **AutoGPT** | 强调**完全自主、目标驱动**的 agent，监督极少 | **任务一致性**可能出问题 |
| **LlamaIndex** | **知识检索**突出 | 范围比通用 agent 框架**更窄** |
| **Microsoft Autogen** | 支持**高度可定制的多智能体对话** | 学习曲线**更陡** |
| **OpenAI Agent SDK** | 提供**精简的 API** 开发多智能体系统与 agentic workflows | — |
| **Google Agent Development Kit (ADK)** | 同上（Google 版） | — |
| **n8n / LangFlow** | 提供**可视化界面**与丰富集成，**非开发者也能用** | 高级推理可能**需要额外组件** |
| **Microsoft Semantic Kernel** | 重视**记忆与规划**，与 Azure 服务集成良好 | — |
| **CrewAI** | 用可创建、可社区共享的模板构建**协作式多智能体（专业团队）** | — |

#### 5.2 LangGraph Basics（p136）

> [!note] **LangGraph** 三件套定义（p136）
> - **nodes（节点）**：代表**单个任务**——生成文本、调用 API、分析数据。
> - **edges（边）**：定义**连接任务的路径**。
> - **state（状态）**：**在节点之间流动、并在每一步更新的信息**。
>
> 什么时候比传统 chain 好：**需要决策、需要管理状态、或需要处理复杂 agentic workflow 时**。具体场景：**分支路径、有状态处理、步间清晰转换**。

> [!note] NOTE：LangGraph 不是 LangChain 的替代品，而是**扩展**（p136）
> 比喻：**LangChain 提供积木，LangGraph 提供把积木连成复杂系统的蓝图。**
> LangChain 给你 LLM、embeddings、retrievers 这些组件；LangGraph 帮你把这些组件组织成**结构化的、有状态的工作流**。

**要理解 LangGraph 必须先懂三件事（p136）**：① 图的核心组件（nodes 与 edges）；② 状态如何在图中流动；③ **条件边如何控制行为**。

#### 5.3 Moving from LangChain Chains to LangGraph（p136）

典型的 LangChain 线性写法（p136-137）：

```python
chain = (
    prompt_template 
    | llm 
    | output_parser
)
```

> [!warning] 线性 chain 撑不住的四种场景（p136 原文）
> 1. **任务需要分裂成不同路径**（分支）
> 2. **需要基于新信息重复某些步骤**（循环）
> 3. **需要跨多个步骤管理状态**
> 4. **多个流程需要并行发生**

**LangGraph 的四个解法（p137）**：

| 能力 | 作用 |
|---|---|
| **更好的状态管理** | **显式状态管理**——跨工作流一致地定义与跟踪数据，**这对记忆与推理至关重要** |
| **条件分支（conditional branching）** | agent 可**基于前一结果走不同路径**，让决策更顺畅 |
| **循环工作流支持（cyclical workflows）** | 让 agent **重复任务直到满足特定条件**，有助于精炼结果 |
| **更易理解与调试** | 基于图的结构提供**数据如何流经系统的更清晰视图**，便于追踪与排错 |

适用用例：**多步推理、任务规划、长对话上下文管理、协调研究任务、自动化业务流程**。

#### 5.4 LangGraph Core Components（p137-141）

> [!info] 建议复习原书图表：第 138 页 - 图 5.3 LangGraph core Components
> 一句话概括：**强类型 state（本例用 `ResearchState` 建模）在 workflow 中流动；nodes（通常是 Python 函数，如 `def select_assistant`）执行任务；edges 在节点间建立有向数据流，某些情况下带条件路径。**
> 核心结论：**State 是 LangGraph 的第一公民**——它把"隐式的数据接力"变成"一个可被类型检查的数据契约"，这正是 Ch14 能实现 checkpoint / 时间旅行的基础。

##### 5.4.1 StateGraph Structure（p139）

```python
#A Define a state structure
#B Create graph
from langgraph.graph import StateGraph
from typing import TypedDict

class ResearchState(TypedDict):  #A
    input_query: str
    intermediate_result: str
    final_output: str

graph = StateGraph(ResearchState)  #B
```

##### 5.4.2 State Management and Typing（p139）

> [!note] 核心对比（p139 原文）
> 与依赖**隐式或弱类型状态**的 chain 方法不同，**LangGraph 强制显式的、强类型的状态**，使工作流**更健壮、更可预测**。
> 每节点**接收当前 state，返回会被合并进整体 state 的更新**。

**扩展版 `ResearchState`（p140）**：

```python
from typing import TypedDict, Optional, List

class ResearchState(TypedDict):
    user_question: str
    assistant_info: Optional[dict]
    search_queries: Optional[List[dict]]
    search_results: Optional[List[dict]]
    research_summary: Optional[str]
    final_report: Optional[str]
```

> [!note] 为什么大量用 `Optional[...]`
> 因为在**流程早期很多字段还没有值**。用 `Optional` 明确表达"这个字段可能还没被填充"，配合 state dict 的增量合并语义使用。

##### 5.4.3 Node Functions and Edge Definitions（p140-141）

**节点函数的标准形态**：**接收 state → 返回 state 更新**：

```python
#A Process the state
#B Return state update
def process_node(state: dict) -> dict:
    result = do_something(state["input_data"])  #A
    return {"output_data": result}              #B
```

真实节点示例 + 注册到图：

```python
#A Add node to graph
def generate_search_queries(state: dict) -> dict:
    """Generate search queries based on user question."""
    question = state["user_question"]
    # Generate queries using an LLM
    queries = llm_generate_queries(question)
    return {"search_queries": queries}

graph.add_node("generate_queries", generate_search_queries)  #A
graph.add_edge("generate_queries", "perform_searches")
```

> [!note] 两条 API 要分清
> - **`add_node(name, func)`**：注册处理单元。
> - **`add_edge(src, dst)`**：定义**普通边**（无条件转移）。
> - **`add_conditional_edge(src, route_fn)`** / **`add_conditional_edges(src, route_fn, mapping)`**：定义**条件边**——**用一个函数基于 state 选择下一个节点**。

##### 5.4.4 Entry Points and End Conditions（p141）

```python
#A Set entry point
#B Define graph end
graph.set_entry_point("parse_question")          #A
from langgraph.graph import END
graph.add_edge("write_final_report", END)        #B
```

```python
# 条件边示例（p141）
def should_refine_queries(state: dict) -> str:
    if len(state["search_results"]) < 2:
        return "refine_queries"
    else:
        return "summarize_results"

graph.add_conditional_edge("perform_searches", should_refine_queries)
```

> [!note] 一句话串起来
> **每个图都需要一个起点（`set_entry_point`）和清晰的结束条件（指向 `END`）**，再配合条件边控制中途路径。

#### 5.5 Turning the Web Research Assistant into an AI Agent（p141）

> [!abstract] 本章 case study 的目标（p141）
> 把第 4 章的 web research assistant 改造，(使它能) **评估各网页结果摘要的相关性**；
> **若相关摘要不足 50%，就让流程回退去重新生成搜索查询；若相关足够，则照常撰写最终报告。**
> 原文论断：**这种级别的动态控制用纯 LangChain 实现会非常复杂，这正justify了向 LangGraph 的迁移。**

##### 5.5.1 Original LangChain Implementation Overview（p141-142）

原来的五个顺序步骤：① 按用户问题选择合适的 research assistant → ② 生成搜索查询 → ③ 执行搜索收集 URLs → ④ 抓取并摘要每个搜索结果 → ⑤ 编译最终研究报告。

**Listing 5.1 原实现摘录**：

```python
#A Final research chain
assistant_instructions_chain = (
    {'user_question': RunnablePassthrough()} 
    | ASSISTANT_SELECTION_PROMPT_TEMPLATE 
    | get_llm() 
    | StrOutputParser() 
    | to_obj
)
web_searches_chain = (
    # ...input processing...
    | WEB_SEARCH_PROMPT_TEMPLATE 
    | get_llm() 
    | StrOutputParser() 
    | to_obj
)
web_research_chain = (  #A
    assistant_instructions_chain 
    | web_searches_chain 
    | search_and_summarization_chain.map()
    | RunnableLambda(lambda x: # ...process results...)
    | RESEARCH_REPORT_PROMPT_TEMPLATE 
    | get_llm() 
    | StrOutputParser()
)
```

> [!warning] 线性 chain 的四个明确缺陷（p142 原文，必背）
> 1. **流程僵化且线性**，难以基于中间结果动态适配。例如"**若相关摘要不足 50% 就回退去生成新查询**"这种条件流，用它会**非常笨重（cumbersome）**。
> 2. **错误处理困难**——缺乏显式状态，难以有效跟踪与管理失败。
> 3. **状态未被显式管理**，难以跨多个步骤维护上下文。
> 4. **调试困难**——复杂流下**不清楚链的哪一部分失败了、为什么失败**。

##### 5.5.2 Identifying Components for Conversion（p143）

**六个候选节点**（p143）：

| 节点 | 职责 |
|---|---|
| **Assistant Selector** | 基于用户问题决定使用哪类 research assistant |
| **Query Generator** | 从用户输入衍生出搜索查询 |
| **Web Searcher** | 基于生成的查询执行搜索并收集 URLs |
| **Content Summarizer** | 抓取并摘要网页内容 |
| **Relevance Evaluator** | **评估摘要是否足够相关以继续，是否需要新的搜索查询**（第 4 章没有的新节点） |
| **Report Writer** | 用相关摘要编译最终研究报告 |

> [!note] 新增的条件逻辑（p143）
> 在评估摘要相关性之后：**若足够相关 → Report Writer；否则回退到 Query Generator 生成新搜索查询。**
> 判定依据是**一个定义好的阈值（例如相关摘要不足 50%）**，并且**最多重复 3 次迭代以避免无限循环**。
> 流控由一个**条件路由函数 `route_based_on_relevance`** 管理，它检查搜索结果的相关性与当前迭代计数：
> - **相关性不足 且 未达最大迭代数** → 生成新查询，重复搜索与评估。
> - **已达最大迭代数** → **无论相关性如何，用现有结果编译报告**（这是防死循环 + 防"永不产出"的关键兜底）。

> [!note] 每个组件要定义三件事（p143）
> ① **输入状态**：该节点运行所需的数据；② **处理过程**：该节点执行的任务；③ **状态更新**：该节点返回以更新整体状态的信息。

##### 5.5.3 Step-by-Step Transformation Process（p143-151）

> [!note] 声明（p143 原文）
> 以下是**实际代码的简化版**，完整代码在 GitHub 仓库里。

**STEP 1: DEFINE THE STATE（Listing 5.2）**

```python
#A Typed dictionaries for state handling
#B Graph state
from typing import List, Dict, Any, TypedDict, Optional

class AssistantInfo(TypedDict):  #A
    assistant_type: str
    assistant_instructions: str
    user_question: str

class SearchQuery(TypedDict):  #A
    search_query: str
    user_question: str

class SearchResult(TypedDict):  #A
    result_url: str
    search_query: str
    user_question: str
    is_fallback: Optional[bool]

class SearchSummary(TypedDict):  #A
    summary: str
    result_url: str
    user_question: str
    is_fallback: Optional[bool]

class ResearchReport(TypedDict):  #A
    report: str

class ResearchState(TypedDict):  #B
    user_question: str
    assistant_info: Optional[AssistantInfo]
    search_queries: Optional[List[SearchQuery]]
    search_results: Optional[List[SearchResult]]
    search_summaries: Optional[List[SearchSummary]]
    research_summary: Optional[str]
    final_report: Optional[str]
    used_fallback_search: Optional[bool]
    relevance_evaluation: Optional[Dict[str, Any]]
    should_regenerate_queries: Optional[bool]
    iteration_count: Optional[int]
```

> [!note] 这个 state 设计里值得注意的四个"控制字段"（p146 原文）
> 除了业务数据，state 里专门放了 4 个流控字段：**`used_fallback_search`、`relevance_evaluation`、`should_regenerate_queries`、`iteration_count`**。
> **这是 LangGraph 实践中最重要的经验之一：把"流程控制信息"与"业务数据"放在同一个 state 里**，条件边才能基于它做决策，也才能在 Ch14 里被 checkpoint 持久化。

**STEP 2: CONVERT COMPONENTS TO NODE FUNCTIONS（Listing 5.3）**

```python
#A Parse the response to extract assistant info
#B Return the state update
#C Use the LLM to create queries
#D Parse the response to obtain search queries
#E Return the state update
def select_assistant(state: dict) -> dict:
    """Select the appropriate research assistant."""
    user_question = state["user_question"]
    # Use the LLM to select an assistant
    prompt = ASSISTANT_SELECTION_PROMPT_TEMPLATE.format(
        user_question=user_question
    )
    response = get_llm().invoke(prompt)
    assistant_info = parse_assistant_info(response.content)  #A
    return {"assistant_info": assistant_info}                #B

def generate_search_queries(state: dict) -> dict:
    """Generate search queries based on the question."""
    assistant_info = state["assistant_info"]
    user_question = state["user_question"]
    prompt = WEB_SEARCH_PROMPT_TEMPLATE.format(              #C
        assistant_instructions=assistant_info["assistant_instructions"],
        user_question=user_question,
        num_search_queries=3
    )
    response = get_llm().invoke(prompt)
    search_queries = parse_search_queries(response.content)  #D
    return {"search_queries": search_queries}                #E
```

> [!warning] 与 §4.7 的一处数字不一致（显式标注）
> §4.7.2 里 `NUM_SEARCH_QUERIES = 2` 是一个模块级常量；这里节点内**硬编码 `num_search_queries=3`**。MEAP 稿两处不一致，注意别混用。

**STEP 3: DEFINE THE GRAPH STRUCTURE（Listing 5.4）**

```python
from langgraph.graph import StateGraph, END

graph = StateGraph(ResearchState)                              #A
graph.add_node("select_assistant", select_assistant)           #B
graph.add_node("generate_search_queries", generate_search_queries)   #B
graph.add_node("perform_web_searches", perform_web_searches)   #B
graph.add_node("summarize_search_results", summarize_search_results) #B
graph.add_node("evaluate_search_relevance", evaluate_search_relevance) #B
graph.add_node("write_research_report", write_research_report) #B

def route_based_on_relevance(state):                           #C
    iteration_count = state.get("iteration_count", 0) + 1
    state["iteration_count"] = iteration_count
    if iteration_count >= 3:
        return "write_research_report"
    if state.get("should_regenerate_queries", False):
        return "generate_search_queries"
    return "write_research_report"

graph.add_edge("select_assistant", "generate_search_queries")            #D
graph.add_edge("generate_search_queries", "perform_web_searches")        #D
graph.add_edge("perform_web_searches", "summarize_search_results")       #D
graph.add_edge("summarize_search_results", "evaluate_search_relevance")  #D
graph.add_edge("write_research_report", END)                             #D

graph.add_conditional_edges(                                   #E
    "evaluate_search_relevance",
    route_based_on_relevance,
    {
        "generate_search_queries": "generate_search_queries",
        "write_research_report": "write_research_report"
    }
)
graph.set_entry_point("select_assistant")                      #F
```

> [!warning] 两处实现细节值得注意（显式标注）
> 1. **`route_based_on_relevance` 在路由函数里直接写了 `state["iteration_count"] = iteration_count`**。路由函数按设计应当是**只读地返回分支名**；直接原地修改 state 在 LangGraph 的语义下不一定会被可靠地归并。更稳妥的写法是由 `evaluate_search_relevance` 节点自己返回 `{"iteration_count": ...}` 更新。MEAP 稿此处做法值得商榷，实现时建议修正。
> 2. 条件边的三参数形式 `add_conditional_edges(src, fn, mapping)` 里，**mapping 的 key 是 `fn` 的返回值、value 是目标节点名**。这里二者同名，看起来冗余，但只要分支名与目标节点名不同就必须靠它映射。

> [!note] 循环闭环的意义（p150 原文）
> 新的相关性评估节点**检查摘要中是否有足够比例相关**。
> - **不足 50%** → 图把流程**重定向回 Query Generator** 精炼搜索。
> - **摘要足够，或已达 3 次迭代上限** → 前进到编译最终报告。
> **这是相对于 LangChain 僵化线性链的显著增强**——让系统能基于中间结果动态适配。

**STEP 4: COMPILE AND RUN THE GRAPH（Listing 5.5）**

```python
#A Compile the graph
#B Create the initial state
#C Run the graph
#D Extract the final report
app = graph.compile()              #A
initial_state = {                  #B
    "user_question": " What can you tell me about Astorga's roman spas?",
    "assistant_info": None,
    "search_queries": None,
    "search_results": None,
    "search_summaries": None,
    "research_summary": None,
    "final_report": None,
    "used_fallback_search": False,
    "relevance_evaluation": None,
    "should_regenerate_queries": None,
    "iteration_count": 0
}
result = app.invoke(initial_state) #C
final_report = result["final_report"]  #D
```

> [!note] 两步 API 必须记住
> **`graph.compile()` → `app.invoke(initial_state)`**。图必须先 compile 才能运行；结果是一个 dict，**按 state 的键取用**（`result["final_report"]`）。

##### 5.5.4 Code Comparison and Benefits Realized（p151-152）

> [!note] LangGraph 的七大收益（p151-152 原文完整清单）

| 收益 | 说明 |
|---|---|
| **Explicit State Management** | 状态被清晰定义并在各节点间传递，**数据处理透明且可靠** |
| **Modular Components** | 每个节点只处理单一任务，**简化测试、调试与维护** |
| **Clear Flow Control** | 图结构**可视化地呈现执行顺序与数据流**，更易追踪与理解复杂流程 |
| **Easier Debugging** | 节点与边定义良好，**很容易定位错误发生在哪里、是什么数据导致的** |
| **Enhanced Error Handling** | **每个节点可实现各自的错误处理策略而不影响系统其他部分** |
| **Conditional Flow Control** | 基于相关性评估的条件边让应用**动态改变路径**——结果不足时精炼查询，否则直写报告 |
| **Future Extensibility** | **增删节点对整体系统改动极小**，便于平滑升级与增加能力 |

> [!tip] 记忆锚点
> 把这七条与 §5.5.1 那四个缺陷一一对应着记：线性 → 条件边；错误处理难 → 节点级 try/except；状态不显式 → TypedDict state；调试难 → 图结构 + LangSmith 追踪。
> **这七条也是 Ch14 做 checkpoint / guardrail 时的设计依据。**

#### 5.6 Summary（p152）

- **Agentic workflows 遵循固定、可预测的步骤；agents 用 LLM 做推理、动态工具选择与实时适应。**
- 从基础 LangChain 应用迁移到 LangGraph 的 agentic workflows，**为复杂任务提供更大控制力与灵活性**。
- **LangGraph 扩展了 LangChain**，提供**有状态的多步工作流**，组织为 **nodes、edges 与显式状态更新**。
- 用 LangGraph 取代线性链，可实现**显式状态跟踪与条件分支**，简化调试与错误处理。
- **基于运行时评估的条件流**让应用能够适配——例如**结果不足时重新搜索**。
- 核心组件包括：**StateGraph、node functions、定义良好的 edges 与 entry points**，带来可维护、可扩展的设计。
- Case study 展示了把一个 web research assistant **从僵化的链改造成模块化设计 + 清晰状态管理的灵活 agent-based 系统**。
- LangGraph 提升了**控制力、模块化与未来可扩展性**，支持复杂决策与更好的整体性能。

> [!question] 自测（Ch5）
> 1. 用一句话说清 workflow 与 agent 的区别（候选集固定 vs 动态）。
> 2. LangGraph 的 nodes / edges / state 分别是什么？
> 3. 为什么 LangGraph 是 LangChain 的"扩展"而不是"替代品"？（积木 vs 蓝图）
> 4. 线性 chain 撑不住的四种场景是什么？
> 5. `add_edge` 与 `add_conditional_edges` 的签名差别？第三个 mapping 参数的作用？
> 6. `route_based_on_relevance` 的三个分支判定条件分别是什么？为什么必须设最大迭代数？
> 7. state 里那四个"控制字段"叫什么？为什么要把控制信息和业务数据放一起？
> 8. 编译并运行一张 LangGraph 图的标准两步是什么？

---

## 第三部分 Part 3: Q&A chatbots

> [!abstract] Part 3 主线
> 从"**把信息压短**"（Part 2）转向"**回答有意义的问题**"（Part 3）。
> 核心是 [[RAG]]：**vector store + retriever + LLM** 三件套，让 LLM 的落脚点从"自己的记忆"变成"你的数据"。
> 教学顺序刻意安排为：**Ch6 先用裸 API 从零手搓一遍 RAG（OpenAI SDK + Chroma SDK，不用 LangChain）**，再 **Ch7 用 LangChain 重做一遍**。
> 作者的理由写得明明白白：**先理解内部机制，再用框架**——这样框架把实现细节藏起来之后你才知道出了事去哪查。

### 第 6 章 RAG fundamentals with Chroma DB（p154）

> [!tip] 本章定位
> 全书 RAG 的第一课。产出：**① 语义搜索的直觉；② RAG 两阶段模型；③ 一个 30 行不到的裸 RAG chatbot**。
> 必须带走的三个概念：**context（上下文）**、**synthesize（合成）**、**retriever（检索器）**——它们的定义在下文的定义框里，要求能复述。

本章覆盖：用 RAG 架构实现语义搜索、理解 vector store 及其功能、用 Chroma DB 与 OpenAI 实现 RAG。

> [!note] 术语互换提示（原文 p154）
> **"semantic search" 与 "Q&A" 常被交替使用**。Q&A over documents / querying a knowledge base 也都指同一件事。

#### 6.1 Semantic Search（p155）

> [!note] DEFINITION：Semantic search（p155）
> **通过关注含义来搜索信息**。包括：理解 query 的含义 → 从一个 document store 中取回与该 query 含义紧密匹配的文档片段 → （**可选**）生成自然语言答案。
> 与传统的**基于关键词**的搜索不同——后者**若没有精确词匹配就找不到信息**。语义搜索则**即使 query 与结果没有一个词相同，也能给出相关结果**。

##### 6.1.1 A Basic Q&A Chatbot Over a Single Document（p155）

> [!info] 建议复习原书图表：第 155 页 - 图 6.1
> 一句话概括：① 用户把"文档（上下文）+ 问题"的 prompt 发给 chatbot；② chatbot 返回初步答案；③ 用户追问更细节的问题；④ chatbot 给出更准确的答案。
> 核心结论：**这个最简形态的三个组成就是 Document + Prompt + LLM-based Chatbot**；它的全部价值与全部风险都在这张四步图里——**第 3、4 步正是 chatbot 相对 engine 的优势所在**。

三个基本元素（p156）：

| 元素 | 说明 |
|---|---|
| **Document** | 包含要做语义搜索或信息抽取的文本 |
| **Prompt** | 把**用户的问题**（语义搜索）与**上下文（文档）**连同回答所需信息一起封装 |
| **LLM-based Chatbot** | 把 prompt 发给 LLM，LLM **理解问题与上下文、选取相关信息、为用户组织答案** |

> [!note] DEFINITION：Context（p156）
> **prompt 中与用户问题一起用于组织答案的文本或信息。**
> DEFINITION：Synthesize（p156）
> **从提供的问题与上下文生成答案。**

> [!tip] 零代码起步
> 这最简 setup **不需要写任何代码**——登录 ChatGPT 或 Gemini、Claude 等同类产品即可。

**实验：** 用 britannica.com 上 Paestum 的文本，提问"帕埃斯图姆有多少神庙、谁建造的、什么建筑风格"。

第一轮答案（p158）：

> There are three temples in Paestum, and they are constructed in the Doric architectural style. These temples are:
> - The Temple of Athena (also known as the Temple of Ceres), from the 6th century BC.
> - The Temple of Hera I (also known as the Basilica), also from the 6th century BC.
> - The Temple of Hera II (also known as the Temple of Neptune), built around 460 BC and the best-preserved of the three.

> [!note] 一个非常有说服力的观察（p158 原文）
> "**这几乎就是我想要的，但它漏掉了'谁建造了这些神庙'。如果这是一个 Q&A engine 而不是 chatbot，那客户端系统就永远不会收到关于谁建造了神庙的任何答案。**"
>
> **NOTE（p158）：engine vs chatbot 的正式对比**
> - **Q&A engine**（像摘要引擎）被客户端系统调用，**只返回一次答案**。
> - **Chatbot** 被人使用，**允许多次提问**，从而可以通过交互精炼答案。

第二轮追问 `"This answer is almost what I expected, but you forgot to answer something: who built the temples?"` →

> The temples in Paestum were built by Greek colonists from Sybaris who founded the city of Poseidonia (later Paestum) around 600 BC. So, the Greek colonists constructed these temples in the Doric architectural style.

> [!note] NOTE：chatbot 的"有状态会话"（p159 原文）
> **像 ChatGPT 这样的 chatbot 创建了一个有状态会话，通过把对话历史作为额外上下文传入来"记住"交流**，让用户可以**不必重发初始文本**就精炼答案。
> → 技术实现上的关键：**对话历史被拼进 prompt**，而不是被存在一个真正的数据库里。这是 Ch7.4 要解决的问题，也是 Ch14.1 持久化 memory 的动因。

**第三轮：模型自己编但编对了（p159-160）**

```text
Q: Is the archaeological site in Paestum recognized by UNESCO?
A: Yes. In 1998, it was designated a UNESCO World Heritage Site.
```

> [!warning] 危险信号（p160 原文）
> "**等等！原始文本里并没有这个信息。ChatGPT 使用了它自己的知识**（很可能来自维基百科或其他来源）来正确回答。"
> **这种用未经提供的内容来回答的热情，可能有用（如本例），也可能是危险的**——正如你马上就会看到的。

**第四轮：幻觉实锤（p160）**

```text
Q: How many columns do the three temples have in total?
A: The three temples in Paestum have a total of 94 columns:
   - Temple of Athena (Ceres): 6 columns on shorter sides + 13 on longer = 32
   - Temple of Hera I (Basilica): 6 + 9 = 30
   - Temple of Hera II (Neptune): 6 + 14 = 32
```

> [!warning] WARNING（p160）：答案错了
> **Temple of Hera I 有 50 根柱子，不是 30 根**（可自行上维基百科核对）。
> 原文核心论断：**当 chatbot 在提供的文本里找不到信息时，它可能依赖自己的知识，从而产生不正确或编造的信息，即"[[幻觉]]"。**
> **限制手段有三种：**
> 1. **强制 LLM 只使用 prompt 中的信息，并在不知道时承认不知道。**（prompt engineering）
> 2. **用评测框架（evaluation framework）测试应用**来降低幻觉（后续章节讲）。
> 3. TIP（p160）：**指示 ChatGPT 只使用你提供的信息，并在不知道时明确说明。**

> [!note] 最重要的一条判据（p160 原文）
> "这引出一个重要问题：**你怎么判断 ChatGPT 何时在提供可靠信息、何时不是？**"
> 通用规则：**对于你没有独立核实或没有自己提供的事实与细节，要谨慎信任 ChatGPT。**

**用安全 prompt 修正（p161）**：

```text
How many columns do the three temples have in total? Use only the information I
gave you in the text. If you don't know the answer, just say so.
# → I apologize for the error in my previous response. The text you provided doesn't
#   mention the total number of columns in the three temples in Paestum.
```

> [!note] SPOILER ALERT（p161 原文）
> **为 Q&A chatbot 设计安全的 prompt 能降低幻觉概率**——本书后续会展开。

##### 6.1.2 A More Complex Q&A Chatbot Over a Knowledge Base（p161）

基础 Q&A chatbot 的三条设计总结（p161）：

1. 你向 chatbot 发送一个 prompt，包含**要搜索的文本**与**要问的问题**。
2. prompt 应**指示 chatbot 只使用所提供的文本来组织答案**。
3. chatbot 应创建一个 session，**保留对话历史以便精炼答案**。

> [!note] 为什么"单文本"方案不够（p161-162）
> 如果 chatbot 需要回答**散布在多个来源**（内网页面、共享目录、PDF / Word / TXT / PowerPoint 等多种格式）的公司信息，怎么办？
> **根本障碍：你不能把公司全部内容与问题一起塞进 prompt**——处理大文档时这会**迅速超出模型的上下文窗口**。

> [!info] 建议复习原书图表：第 162 页 - 图 6.2 企业 Q&A chatbot 的假设设计
> 一句话概括：chatbot 的知识由多个数据源扩展——企业内网、知识库、各类文档。
> 核心结论：**这张图是一个"不成立的假设设计"**——原文紧接着就否掉了它：标准 ChatGPT **无法直连你的本地数据**。

> [!note] 现实选项的三段式评价（p162 原文）
> 1. **你没法把 ChatGPT 直连到公司内网/知识库/文档**（图 6.2 的方案对标准 ChatGPT 行不通）。
> 2. **最接近的替代**：用 **ChatGPT Plus** 并通过 OpenAI 的 **My GPTs** 配置自定义版本——可以上传文档供后续查询。
>    → **对简单用例足够方便**。
> 3. **但如果你要对"chatbot 如何与文本源和 LLM 交互"有更强的控制，就需要另一种方法。这就是 RAG。**

> [!note] 一个反直觉但重要的结论（p162 原文）
> **把上下文收窄到最相关的内容，会提升速度、成本效率与准确率。**
> **提供"更少但更聚焦"的上下文，往往比把大量松散相关的信息灌给模型产生更好的结果。**
> → 这是全书反复出现的论点：**context 不是越多越好**。

##### 6.1.3 The RAG Design Pattern（p163）

> [!note] R-A-G 逐字拆解（p163 原文定义）
> | 字母 | 含义 |
> |---|---|
> | **Retrieval（检索）** | 从**预先准备好的数据源**（通常是为语义搜索优化过的 vector store）中检索上下文。**这是 RAG 架构的关键部分** |
> | **Augmented（增强）** | **答案被检索步骤提供的上下文所改进/增强** |
> | **Generation（生成）** | 生成针对你问题的答案。本书聚焦 LLM 与生成式 AI，**因此答案生成由 LLM 执行**，需要 chatbot 与之交互 |

**RAG 的两个阶段（p163）**：

| 阶段 | 动作 |
|---|---|
| **① Content Ingestion Stage（Indexing Stage）** | 用户将查询的全部内容存入一个"**特殊的**"数据库，并以"**特殊的**"格式建立索引以高效检索 |
| **② Question-Answering Stage（Retrieval and Generation Stage）** | chatbot 拿到用户问题 → 从该特殊数据库取回相关信息 → **连同用户问题一起喂给 LLM** → LLM 生成增强后的答案并返回 |

**CONTENT INGESTION STAGE（p163-164）**

> [!info] 建议复习原书图表：第 164 页 - 图 6.3 RAG Ingestion Stage
> 一句话概括：文档从源中抽取 → 切分成 chunks → 转成 embeddings → 存入向量数据库（**同时保存原文 chunk 的副本与其 embedding**）。
> 核心结论：**必须同时入库原文与向量**——embedding 用于索引与检索，原文用于最终拼 prompt。

> [!note] 为什么要切 chunks（p164 原文）
> 1. **embedding 模型只能处理有限大小**。
> 2. 你希望搜索**瞄准小的、相关的片段**，而不是**大块的、相关性混杂的段落**。
>
> Embedding 的三个来源：**① vector store 自带的专有模型（若有）；② LLM 提供商的模型（如 OpenAI）；③ 专用 embedding 库。**

> [!note] 语义检索的威力举例（p164 原文）
> 含义之强大：**问题时不必与结果文本精确相配**。例如查询 **"feline animals"**，会返回提到 **"cat"、"lion"、"tiger"** 的 chunks，**即使任何文档 chunk 里都没有 "feline" 这个词**。

**QUESTION & ANSWER STAGE（p164-165）**

> [!info] 建议复习原书图表：第 165 页 - 图 6.4 RAG Question & Answer Stage
> 一句话概括：五步——① retriever 把用户问题转成 embeddings；② 用该 embedding 在向量库做相似度搜索；③ 向量库返回若干相关文本 chunk；④ **检索到的内容作为 "context" 连同原问题注入 prompt**；⑤ 发给 LLM 合成并交回用户。
> 核心结论：**"context" 从"整篇输入文本"（§6.1.1 的简单场景）换成了"检索出的 chunks"（RAG 场景）**——这是 RAG 与"塞全文"的本质区别。

| 步骤 | 要点 |
|---|---|
| 转换 | retriever 用**与摄取阶段相同的 embedding model** 把自然语言 query 转成向量 |
| 搜索 | 在 query 向量与已存 chunk 向量之间做**相似度搜索** |
| 返回 | **返回 embedding 最接近的文档 chunk**，通常**按向量距离排序** |
| 合成 | 把初始问题 + 由检索 chunk 构成的 "context" 发给 LLM，LLM **生成（即 RAG 术语里的 "synthesize"）答案** |

> [!note] 角色拆分（p166 原文，很重要）
> 在基础 chatbot 场景中 ChatGPT 一人扮演的角色，现在被**一分为二**：
> - **编排用的 chatbot**：接收查询、检索信息。
> - **LLM**：合成答案。
>
> 换句话说：**RAG 的本质是把"检索"从 LLM 内部（预训练权重）搬到外部系统**。

#### 6.2 Vector Stores（p166）

##### 6.2.1 What's a Vector Store?（p166）

> [!note] DEFINITION：Vector store
> 一个**为高效存储与查询高维向量而设计的存储系统**。
> 向量之所以是 AI 的关键，是因为 **embeddings（文本/图像/声音/视频的数值表示）正是用它们构建的**。简而言之：**embeddings 是在其维度上捕捉词义的向量。**
> 主要用途：**存储 embeddings，作为文本 chunk（或视频/图像/音频的块）的索引**。
> 搜索是 **"similarity search"**——**度量 query 的 embedding 与已存 chunk 的 embedding 之间的距离**，返回**最接近的一个向量或最接近的向量列表**。这种"语义相似度"反映的是**文本 chunk 含义的接近程度**。

##### 6.2.2 How Do Vector Stores Work?（p166）

- 向量距离计算常用函数：**欧氏距离（Euclidean distance）、余弦距离（Cosine distance）、汉明距离（Hamming distance）**。
- 用于 **KNN（k 近邻）**与更具扩展性的 **ANN（近似最近邻，Approximate Nearest Neighbor）** 搜索——**ANN 是相似度搜索的标准算法**。

> [!tip] TIP：延伸阅读（p166）
> 本书不展开距离度量与相似度搜索算法，推荐：Yikun Han 等的论文 <https://arxiv.org/pdf/2310.11703.pdf>，或 Erika Cardenas 的科普文 <https://weaviate.io/blog/distance-metrics-in-vector-search>。

> [!note] 演进史（p167）
> - 最早的向量库（如 **Milvus**，**2019 年**出现）支持 **dense vector 搜索**，主要用于**图像识别**——高效存储与比较图像 embeddings。之所以叫 "dense"，是因为**大多数维度取值非零**。
> - 更早的技术（如 **TF-IDF**）使用 **sparse vectors**（大多数值为零），用于**词汇搜索（lexical search）**，聚焦精确词匹配，实现在 **Lucene 或 BM25** 这类系统里。
> - 后来向量库扩展到商品推荐等任务；**随着 LLM 兴起，涌现出专精于基于文本的语义相似度搜索的新型向量库**。

##### 6.2.3 Vector Libraries vs. Vector Databases（p167）

**向量库（vector libraries，如 Meta 的 FAISS）** 为保持简单只提供最小功能：**以不可变数据结构把 embeddings 存在内存中 + 高效相似度搜索**。随着 LLM 普及暴露出三大局限：

| 局限 | 说明 |
|---|---|
| **Handling Underlying Text** | 只存 embeddings，**必须把原文数据（文本/图像）存在别处**。于是**必须为每条数据创建唯一标识符来同步原文与其 embedding**，使实现与维护复杂化 |
| **No Updates** | 使用**不可变数据结构，无法更新**。因此**不适合数据频繁变化的用例，尤其是日内级别变化的** |
| **Limited Querying During Data Ingestion** | **摄取期间不支持查询**——同时读写会影响性能与扩展性 |

**向量数据库（vector databases，如 Pinecone）** 的三大改进：

| 改进 | 说明 |
|---|---|
| **Handling Text and Embeddings** | **同时存文本与其 embeddings**，简化客户端流程；**许多还能自己负责生成 embedding**；还**允许存储与文本关联的 metadata，如来源（provenance）与血统（lineage）信息** |
| **Full CRUD Capabilities** | 支持更新数据，**适合频繁变化的数据用例** |
| **Querying During Import** | **导入新数据的同时允许相似度搜索**，提升扩展性与性能 |

> [!note] 融合趋势（p168，也是术语约定）
> 向量数据库很快引入了**缓存（caching）、分片（sharding）、分区（partitioning）**等特性，提升了扩展性、性能、健壮性与持久性——与传统关系型和 NoSQL 数据库类似。
> **同时 PostgreSQL 这类关系库与 MongoDB 这类 NoSQL 库也通过增加向量类型支持来适配**——这使得 **embedding 可以与文本存在同一条记录/文档里**，便于把文本与它的 embedding 关联起来。
>
> **本书术语约定（p168 原文）：** 在本书后续内容中，我会**把 "vector store"、"vector database" 和 "vector library" 交替使用，因为它们的含义已经趋同。**

##### 6.2.4 Most Popular Vector Stores（p168）

> [!note] 表 6.1 Most popular vector stores and related characteristics（p168，选型速查）

| Vector store | Type | Website |
|---|---|---|
| **FAISS** | Vector library | <https://github.com/facebookresearch/faiss/wiki/> |
| **Milvus** | Vector database | <https://milvus.io> |
| **Qdrant** | Vector database | <https://qdrant.tech> |
| **Chroma** | Vector database | <https://www.trychroma.com> |
| **Weaviate** | Vector database | <https://weaviate.io> |
| **Pinecone** | Vector database | <https://www.pinecone.io> |
| **Vald** | Vector database | <https://vald.vdaas.org> |
| **Scann** | Vector library | <https://github.com/google-research/google-research/tree/master/scann> |
| **KDB** | Time series DB | <https://kdb.ai> |
| **Elastic Search** | Search engine | <https://www.elastic.co> |
| **OpenSearch** | Fork of ElasticSearch | <https://opensearch.org> |
| **PgVector** | PostgreSQL extension | <https://github.com/pgvector/pgvector> |
| **MongoDB Atlas** | MongoDB extension | <https://www.mongodb.com/> |

> [!warning] 时效性说明（p168 原文）
> 由于向量库**演进迅速且高度趋同**，做一张汇总表很难；表 6.1 只提供**发布时点**市场上可得能力的一个粗略印象，作为探索的起点。

##### 6.2.5 Storing Text and Performing a Semantic Search Using Chroma（p168）

用 **Chroma**（一个易安装易用的向量数据库）做演示。

**SIDEBAR：SETTING UP A CHROMA JUPYTER NOTEBOOK ENVIRONMENT（p169）**

```powershell
C:\Github\building-llm-applications\ch06>python -m venv env_ch06 
C:\Github\building-llm-applications\ch06>.\env_ch06\Scripts\activate
(env_ch06) C:\Github\building-llm-applications\ch06>
pip install -r requirements.txt        # notebook, chromadb, openai
jupyter notebook
```

- notebook 名：**`06-chromadb-ingestion-and-querying.ipynb`**（若从 GitHub 克隆可直接 `jupyter notebook 06-chromadb-ingestion-and-querying.ipynb`，否则 `File > New > Notebook` 新建后命名）。
- 客户端与内存模式：

```python
import chromadb
chroma_client = chromadb.Client()
```

> [!warning] 重要：`chromadb.Client()` 是**内存客户端**，**notebook 会话结束时所有数据都会丢失**。

**创建 collection**（p170）：collection 就像一个"**桶（bucket）**"，你在里面存文档及其相关 embeddings。

```python
tourism_collection = chroma_client.create_collection(
    name="tourism_collection")
```

**Listing 6.1 Creator/填充 Chroma collection（p170）**：

```python
tourism_collection.add(
    documents=[
        "Paestum, Greek Poseidonia, …[shortened] … Greek temples.", 
        "Poseidonia was probably …[shortened] … in the 18th century.",
        "The ancient Greek part of …[shortened] … from the site."
    ],
    metadatas=[
        {"source": "https://www.britannica.com/place/Paestum"}, 
        {"source": "https://www.britannica.com/place/Paestum"},
        {"source": "https://www.britannica.com/place/Paestum"}
    ],
    ids=["paestum-br-01", "paestum-br-02", "paestum-br-03"]
)
```

> [!note] 三个要点
> 1. **手动切成小块**（这里只有 3 块）后交给 Chroma。
> 2. **Chroma 会用默认的 embeddings model 自动生成 embedding**，除非你指定别的模型。
> 3. **存文本时附上 metadata（如来源）与 ID 很有用**——这是后续"引用来源"的必要条件。

**PERFORMING A SEMANTIC SEARCH（p170-171）**——只要 1 条最接近结果：

```python
results = tourism_collection.query(
    query_texts=["How many Doric temples are in Paestum"],
    n_results=1
)
print(results)
```

```python
{'ids': [['paestum-br-03']], 'distances': [[0.7664762139320374]], 'metadatas':
[[{'source': 'https://www.britannica.com/place/Paestum'}]], 'embeddings': None,
'documents': [['The ancient Greek part of Paestum consists of two sacred areas
containing three Doric temples in a remarkable state of preservation. …
[SHORTENED] … Paestum's archaeological museum contains these and other treasures
from the site.']]}
```

> [!note] NOTE（p171）：与问 ChatGPT 的本质差别
> **查询 Chroma 只需发送问题**，内容已经存在 Chroma DB 里了；而问 ChatGPT 你必须同时提供问题与全文。

**CHECKING SEMANTIC PROXIMITY（p171-172）**——要 3 条结果：

```python
results = tourism_collection.query(
    query_texts=["How many Doric temples are in Paestum"],
    n_results=3
)
print(results)
```

```python
{'ids': [['paestum-br-03', 'paestum-br-01', 'paestum-br-02']], 'distances':
[[0.7664762139320374, 0.8946815729141235, 1.336229681968689]], 'metadatas':
[[{'source': 'https://www.britannica.com/place/Paestum'}, {'source':
'https://www.britannica.com/place/Paestum'}, {'source':
'https://www.britannica.com/place/Paestum'}]], 'embeddings': None, 'documents':
[['The ancient Greek part of … [SHORTENED]  … the 18th century.']]}
```

> [!note] 从距离值读出来的排序结论（p172 原文）
> **`paestum-br-03` 的 embedding 与问题 embedding 最接近，距离 0.76；`paestum-br-02` 最远，距离 1.33**——证明 Chroma 正确识别了最相关的 chunk。
> （中间 `paestum-br-01` 为 **0.89**。**距离越小越相似**。）

> [!warning] NOTE：向量库不生成答案（p172 原文）
> **向量数据库不像 ChatGPT 那样生成答案——它只返回语义上最接近的 chunk。要得到组织良好的答案，你仍然需要 LLM 来处理原始问题与检索到的 chunk。**
> **这样做省成本**，因为 OpenAI 这类 LLM 厂商**按处理的 token 数计费**。

**INSTANTIATING CHROMADB IN DIFFERENT WAYS（p172-173）**：

| 模式 | 代码 |
|---|---|
| 内存（会话结束即丢） | `chroma_client = chromadb.Client()` |
| **本地磁盘持久化** | `client = chromadb.PersistentClient(path="./chroma_db")`<br>`collection = client.create_collection("my_persistent_collection")` |
| **HTTP 客户端（本机或远程）** | 先起服务：**`chroma run --port 8010`**<br>再：`client = chromadb.HttpClient(host="http://localhost", port=8010)` |

> [!tip] 官方文档：<https://docs.trychroma.com/>，尤其 "Usage Guide" 讲如何以 client/server 模式运行（让 Chroma 跑在与 LLM 方案不同的主机上）。

#### 6.3 Implementing RAG from Scratch（p173）

> [!info] 建议复习原书图表：第 173 页 - 图 6.5 RAG Architecture including Chroma DB and GPT-5-nano model
> 一句话概括：chatbot 查询 Chroma → 取回内容 → **连同原问题一起喂给 gpt-5-nano** → 得到完整答案。
> 核心结论：**这就是 RAG 的完整形态**——对比 §6.1.1 那个"把全文塞进 prompt"的版本，**唯一的差别是中间多了一层"检索"**。

```python
from openai import OpenAI
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
openai_client = OpenAI(api_key=OPENAI_API_KEY)
```

##### 6.3.1 Retrieving Content from the Vector Database（p174）

把前面的检索包装成可复用函数：

```python
def query_vector_database(question):
    results = tourism_collection.query(
        query_texts=[question],
        n_results=1
    )
    results_text = results['documents'][0][0]
    return results_text

results_text = query_vector_database("How many Doric temples are in Paestum")
print(results_text)
# The ancient Greek part of Paestum consists of two sacred areas containing three
# Doric temples in a remarkable state of preservation. During the ensuing Roman
# period a typical forum [SHORTENED] …
```

> [!note] 返回值索引的含义
> `results['documents'][0][0]` —— 第一层 `[0]` 是 **第一个（也是唯一一个）query** 的结果批次，第二层 `[0]` 是**该批次里第一条（最相似）文档**。

##### 6.3.2 Invoking the LLM（p175-177）

**简单版 prompt + 调用封装（Listing 6.2）**：

```python
def prompt_template(question, context):
    return f'Read the following text and answer this question: {question}. \nContext: {context}'

def execute_llm_prompt(prompt_input):
    prompt_response = openai_client.chat.completions.create(
        model='gpt-5-nano',
        messages=[
            {"role": "system", "content": "You are an assistant for question-answering tasks."},
            {"role": "user", "content": prompt_input}
    ])
    return prompt_response

trick_question = "How many columns have the three temples got in total?"
tq_result_text = query_vector_database(trick_question)
tq_prompt = prompt_template(trick_question, tq_result_text)
tq_prompt_response = execute_llm_prompt(tq_prompt)
print(tq_prompt_response)
```

真实返回（p176）：

```python
ChatCompletion(id='chatcmpl-CGB90lzMBRKYQgWuHCbVLxFPhbMxU', choices=
[Choice(finish_reason='stop', index=0, logprobs=None,
message=ChatCompletionMessage(content='The text does not provide the number of
columns for the three temples.', refusal=None, role='assistant', annotations=[],
audio=None, function_call=None, tool_calls=None))], created=1757972122,
model='gpt-5-nano-2025-08-07', object='chat.completion', service_tier='default',
system_fingerprint=None, usage=CompletionUsage(completion_tokens=983,
prompt_tokens=290, total_tokens=1273,
completion_tokens_details=CompletionTokensDetails(accepted_prediction_tokens=0,
audio_tokens=0, reasoning_tokens=960, rejected_prediction_tokens=0),
prompt_tokens_details=PromptTokensDetails(audio_tokens=0, cached_tokens=0)))
```

> [!note] 与 §6.1.1 对比的重大转变（p176 原文）
> **gpt-5-nano 没有幻觉**——它正确识别出自己没有足够信息来回答。
> 作者对比："**几个月前我同样代码跑 gpt-3.5-turbo，它给出了 24 根柱子的错误答案**，且对各神庙柱子数做出了错误假设。"
>
> → 注意 **这三组数字都对不上**：Chat 产品的答案是 **94**（§6.1.1），旧版 gpt-3.5-turbo 答 **24**（§6.3.2），而真实值是 **Hera I 就有 50 根**（§6.1.1 的 WARNING）。
> 我把它们并列在此是为了提醒：**幻觉的具体数字每次都可能不同，唯一稳定的是"答案来自模型而非文本"这一失败模式。**（这三处数字是原文不同实验的真实记录，不是互相矛盾的错误。）

> [!tip] TIP：LangChain Hub（p176）
> **LangChain Hub**（<https://smith.langchain.com/hub>，LangSmith 的一部分）是一个热门 LLM 资源，**持续更新开源模型、prompt 与用例建议**，强烈推荐一逛。

**Hallucination-safe RAG prompt（p176，来源 <https://smith.langchain.com/hub/rlm/rag-prompt>）**：

```text
Use the following pieces of retrieved context to answer the question. If you don't
know the answer, just say that you don't know. Use three sentences maximum and
keep the answer concise.

Question: {question}
 Context: {context}
 Answer:
```

**加固后的 prompt 模板（p177）**：

```python
def prompt_template(question, text):
    return f'Use the following pieces of retrieved context to answer the
question. Only use the retrieved context to answer the question. If you don\'t
know the answer, or the answer is not contained in the retrieved context, just
say that you don\'t know. Use three sentences maximum and keep the answer
concise. \nQuestion: {question}\nContext: {text}. Remember: if you do not know,
just say: I do not know. Do not make up an answer. For example do not say the
three temples have got a total of three columns. \nAnswer:'
```

```python
trick_question = "How many columns have the three temples got in total?"
tq_result_text = query_vector_database(trick_question)
tq_prompt = prompt_template(trick_question, tq_result_text)
tq_prompt_response = execute_llm_prompt(tq_prompt)
print(tq_prompt_response)
# content='I do not know.'
```

> [!note] 这段 prompt 的四重保险（值得抄）
> 1. `**Only use the retrieved context to answer the question.**` —— 划定信息边界。
> 2. `**If you don't know the answer … just say that you don't know.**` —— 允许弃答。
> 3. `**Use three sentences maximum and keep the answer concise.**` —— 限制长度（减少编故事的机会）。
> 4. `**RememБER: … For example do not say the three temples have got a total of three columns.**` —— **举一个具体的反例**（negative example）。作者加这句是因为模型此前确实这么编过——**用真实失败案例当 few-shot 反例是极有效的技巧**。

> [!warning] 原文版本残留（显式标注）
> p177 打印的 ChatCompletion 里写着 **`'model': 'gpt-4o-mini-2024-07-18'`**、`created=1721513630`（对应 **2024 年 7 月**），而本例按代码应走 **`gpt-5-nano`**。这是 MEAP 稿从旧年版迁移时的**历史日志未更新**。p176 那条记录里的 `gpt-5-nano-2025-08-07` 才是新版本。

##### 6.3.3 Building the Chatbot（p177-178）

```python
#A Retrieve content from vector store
#B Create LLM prompt
#C Execute LLM prompt
def my_chatbot(question):
    results_text = query_vector_database(question)   #A
    prompt_input = prompt_template(question, 
                                   results_text)     #B
    prompt_output = execute_llm_prompt(prompt_input) #C
    return prompt_output

question = """Let me know how many temples there
are in Paestum, who constructed them, and what 
architectural style they are"""
result = my_chatbot(question)
print(result)
```

真实输出（p178）：

```python
content='There are three Doric temples in the ancient Greek part of Paestum. They are the
Temple of Athena (Ceres), the Temple of Hera I (Basilica), and the Temple of Hera II
(Neptune); Athena and Hera I date from the 6th century BC, while Hera II was probably
built about 460 BC. I do not know who constructed them.'
usage: completion_tokens=1495, prompt_tokens=398, total_tokens=1893
completion_tokens_details: reasoning_tokens=1408
```

> [!warning] 关键的不完美之处（必须注意）
> 原文说"The synthetized response is comprehensive as it answers all the questions we asked"，**但它并没有回答"谁建造的"——它回答了 "I do not know who constructed them."**
> 这恰恰暴露了 **§6.1.1 里那个老问题的复发**：那段 Britannica 文本**确实包含了建造者信息**（"built by Greek colonists from Sybaris"，见销售收入p159 ChatGPT 的答案），但**这里检索出的 chunk 里没有那一句**，所以答案不完整。
> **根因是 `n_results=1`——只取了 1 个 chunk。** 这正是 Ch8-Ch10 要解决的问题：**检索质量决定答案质量，prompt 再好也补不上检索的漏。**

> [!note] 作者的总结（p179 原文）
> 你现在实现一个基础 chatbot，它**能基于导入向量数据库的文本回答问题**……**它不会返回不在向量数据库里的信息，因此不会幻觉或编造答案。**
> 关键收获：**你现在理解了 Q&A LLM 系统的内部机制、RAG 设计模式的组件与工作流。**这份知识在用 LangChain、LlamaIndex、Semantic Kernel 这类**可能隐藏实现细节**的框架时会帮到你——**你能更好地排查问题、理解背后发生了什么。**
> → 这就是作者安排"先用裸 API 做一遍"的**全部教学意图**。

##### 6.3.4 Recap on RAG Terminology（p179）

> [!note] 表 6.2 RAG Glossary（p180，核心术语必背）

| Term | Definition | Alternative Terms |
|---|---|---|
| **Retrieval Augmented Generation (RAG)** | 涉及文本生成（通常是答案）的用例，该文本**被从一个为语义搜索优化的内容存储（通常是向量库）检索到的信息所增强** | Q&A |
| **Text chunk** | 文档的一个文本片段。文档被切成 chunks 以更有效搜索，**尤其在向量库这类专门的非结构化文本存储中** | Text fragment, chunk, text node, node |
| **Embeddings** | 一段文本的数值（向量）表示，用于**为 chunk 建立索引以支持语义搜索** | Vector |
| **RAG content ingestion stage** | RAG 设计中把文本导入并为高效检索（针对自然语言问题）建立索引的阶段。**在向量库中，文本被切成 chunks 并通过其 embeddings 建立索引** | Text indexing, text vectorization |
| **Vector store** | 内存存储或专用数据库，**保存文本 chunk 及其相关 embeddings，后者作为其索引** | Vector database |
| **Semantic similarity** | 基于含义比较文本片段，通常**通过计算文本片段 embeddings 之间的距离**（可用余弦距离或欧氏距离） | Vector similarity, cosine similarity |
| **Semantic search** | 基于含义搜索信息。包括**在搜索问题的 embeddings 与向量库中各 chunk 的 embeddings 之间做语义相似度计算** | Q&A, vector search |
| **Context** | **prompt 中与用户问题一起提供、用于组织答案的文本（或信息）**。可以是整篇文档，也可以是**通过语义搜索从向量库取回的一组文本 chunk** | — |
| **Synthesize** | 生成答案，通常**从用户问题与提供必要信息的 "context" 出发** | Generate |
| **RAG Question & Answer stage** | 用户提出搜索问题的阶段：应用针对内容存储（通常向量库）做语义搜索，把**原始问题与从存储取回的 "context" 一起喂给 LLM**，LLM 合成并返回答案给应用，应用再交给用户 | RAG Question-Answering stage |

#### 6.4 Summary（p181）

- 把问题与支持文档一起喂给 ChatGPT 或 Claude 这类 LLM，即可实现**极简 Q&A chatbot**。
- 要在知识库上回答问题，用 **RAG** —— 包含 **vector store、retriever、用于合成响应的 LLM**。
- RAG 设计模式**两个阶段**：**ingestion**（用文本与 embeddings 填充向量库）与 **Q&A**（检索相关文档并生成响应）。
- **Vector store 是为通过相关 embeddings 存储与检索文本而优化的专用数据库。**
- 许多向量库**已从内存库演进为成熟的持久化数据库**。
- 你可以**直接用 LLM API（如 OpenAI API）与向量库 API（如 Chroma DB API）实现一个简单 RAG 系统**。

> [!question] 自测（Ch6）
> 1. semantic search 的定义？它与关键词搜索的差别用一句话说？
> 2. Context 与 Synthesize 的定义？
> 3. Q&A engine 与 chatbot 的正式区别（按 NOTE）？
> 4. R-A-G 三个词分别什么意思？RAG 两阶段叫什么？
> 5. 为什么要切 chunk？（两个理由）
> 6. vector library 的三大局限？vector database 的三大改进？
> 7. 三个 Chroma 客户端实例化方式？哪种会话结束即丢数据？
> 8. 本节 4 个距离值：0.76 / 0.89 / 1.33 分别是哪条 chunk？距离越___越相似？
> 9. LangChain Hub 的 `rlm/rag-prompt` 原话是怎么说的？

---

### 第 7 章 Q&A chatbots with LangChain and LangSmith（p182）

> [!tip] 本章定位
> 用 [[LangChain]] 重做第 6 章的 RAG，并**第一次引入 **LangSmith** 做追踪**。
> 本章要解决的技术债：**多文档摄取、后续追问（conversation memory）、以及"我怎么知道中间哪一步出错了"**。
> 本章最重要的一幕是 §7.3.3 那个 follow-up 失败演示——**"无状态的 RAG chain 不是 chatbot"**。

本章覆盖：用 LangChain 实现 RAG、跨多文档的 Q&A、用 LangSmith 追踪 RAG chain 执行、用 LangChain 专用 Q&A 功能的替代实现。

#### 7.1 LangChain object model for Q&A chatbots（p183）

> [!note] LangChain 的两层价值（p183 原文）
> 1. **编排层**：代替你直接与每个 API 集成，提供**抽象**，让你可以**换掉任何组件换成别的供应商而不破坏应用的整体设计**。
> 2. **实现层**：为 LLM 开发中的许多常见任务提供**开箱即用的实现**——**切分源文本、从向量库检索上下文、生成 prompt、管理上下文窗口**等。

Q&A 是 LangChain 最基础的用例之一，分为两个阶段：**① Content Ingestion（Indexing）Stage；② Q&A（Retrieval and Generation）Stage**。

##### 7.1.1 Content Ingestion (Indexing) Stage（p183-185）

> [!info] 建议复习原书图表：第 185 页 - 图 7.2 Content Ingestion Sequence Diagram
> 一句话概括：**数据摄取编排器**初始化一个 Loader 导入文本并解析成 Document → Text Splitter 把它切成更小的 chunk → Embedding model 为 chunk 生成 embeddings → **chunk 与 embeddings 双双存入 vector store**。
> 核心结论：**摄取侧的关键是三类 Callable 的接力：Loader → Transformer(Splitter) → Embeddings → VectorStore**；注意 TextSplitter 的签名是 **`Document -> list[Document]`**。

**组件清单（p184-185）**：

| 组件 | 说明 |
|---|---|
| **Document** | 建模文本内容与相关 metadata |
| **BaseLoader** | 把外部来源的文本载入 document model |
| **TextSplitter** | 把文档切成更小的 chunk 以高效处理。**签名：`Document -> list[Document]`** |
| **Vector Store** | 存储文本 chunk 与相关 embeddings 以高效检索 |
| **Embedding Model** | 把文本转成 embeddings（向量表示） |

**摄取的五步（p185 原文）**：

1. 数据摄取编排器初始化一个**特定 Loader**（如 CSV 文件用 `CsvLoader`）。
2. Loader 解析文本并转成 **Document 对象**。
3. Document 被传给 **DocumentTransformer（通常是 TextSplitter）**切成更小的 chunk。
4. chunk 由 **Embeddings model** 处理生成 embeddings。
5. **chunk 与 embeddings 一起送入 VectorStore 存储**。

> [!note] NOTE：可以省一步（p185 原文）
> **某些向量库在实例化客户端时若指定了 embedding model，就能自动计算 embeddings。**
> 这种情况下**不必在把 chunk 加入存储前预计算 embeddings**——**第 4 步与第 5 步可以合并成一个操作**。（这正是 §7.2.1 里 `Chroma("tourist_info", embeddings_model)` 的用法。）

##### 7.1.2 Q&A (Retrieval and Generation) Stage（p186-189）

> [!info] 建议复习原书图表：第 188-189 页 - 图 7.4 Q&A Sequence Diagram
> 一句话概括：**Q&A 编排器**把用户问题发给 vector store 的 Retriever → Retriever 用 Embeddings model 生成问题的 embedding → 在向量库搜索相似 embedding 并返回相关文档 → 编排器用 PromptTemplate 把文档与问题合成 prompt → 发给 Language Model 得到答案。
> 核心结论：**检索侧的职责边界很清晰——Retriever 只负责找，LanguageModel 只负责说，中间由编排器拼接。**

**组件清单（p187-188）**：

| 组件 | 说明 |
|---|---|
| **VectorStore** | 存储与检索相关文本 chunk |
| **Retriever** | **基于 query 的 embedding 与已存文本 embedding 之间的相似度**，从 Vector Store 检索相关 chunk |
| **Embeddings (Embedding model)** | **确保 query 与文档的 embedding 一致**（同一模型！） |
| **Prompt / PromptTemplate** | 构造语言模型的输入，典型地**使用用户问题 + 由检索到的 chunk 构成的 context** |
| **LanguageModel** | 使用提供的 context 与 query 生成答案 |

**Q&A 的五步（p188-189 原文）**：

1. Q&A 编排器把用户问题发给 vector store 的 **Retriever**。
2. Retriever **用 Embeddings model** 生成问题的 embedding。
3. Retriever **在向量库中搜索具有相似 embedding 的文档**并交回编排器。
4. 编排器用 **PromptTemplate** 把检索到的文档与用户问题合成 prompt。
5. 编排器把 prompt 发给 **LanguageModel**，后者返回答案。

> [!note] 与 Ch6 的对照
> Ch6 的 `my_chatbot()` 手工实现了这 5 步；Ch7 的 `rag_chain = {"context": retriever, "question": question_feeder} | rag_prompt | chatbot` 用 LCEL 把它们**声明式地**表达出来。**同样的五步，代码从 ~15 行变成 1 行。**

#### 7.2 Vector Store Content Ingestion（p189）

本章不再只用那一小篇 Britannica 的 Paestum 文章，而是**从多个来源、多种格式**导入内容。

**环境（p189）**：

```powershell
C:\Github\building-llm-applications\ch07>python -m venv env_ch07
C:\Github\building-llm-applications\ch07>.\env_ch07\Scripts\activate
(env_ch07) C:\Github\building-llm-applications\ch07>pip install -r requirements.txt 
(env_ch07) C:\Github\building-llm-applications\ch07>jupyter notebook
```

- notebook 名建议：**`ch07-QA_across_documents`**。

```python
from langchain_community.document_loaders import WikipediaLoader, Docx2txtLoader, PyPDFLoader, TextLoader
from langchain_chroma import Chroma
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings

import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
```

##### 7.2.1 Splitting and Storing the Documents（p190）

两步策略（p190 原文）：

1. **把每个文档切成约 500 字符的 chunk**。**可以加重叠（overlap），通常是 10% 左右，但现在设为 0。**
   > **chunk 大小与 overlap 的考量放在第 8 章讲高级索引技术时讨论。**
2. **计算 chunk 的 embeddings 并存入 Chroma 向量数据库。**

```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500, chunk_overlap=0)
embeddings_model = OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY)
vector_db = Chroma("tourist_info", embeddings_model) 

wikipedia_loader = WikipediaLoader(query="Paestum")
wikipedia_chunks = text_splitter.split_documents(wikipedia_loader.load())
vector_db.add_documents(wikipedia_chunks)
```

```python
['d3197373-7df1-4c24-8a0a-0145c176042c',
 '435add06-6b85-421a-8ad8-be88b7defe08',
 '7fbd7575-5f56-4fed-9642-34f587325699',
 '6a798aca-9dcb-433c-b0d3-196acfd83b0e',
 … 
]
```

> [!note] `add_documents` 返回的是**新插入文档的 ID 列表**（UUID 字符串），这是确认入库成功的直接手段。

> [!note] NOTE（p191）：WikipediaLoader 的副作用
> **WikipediaLoader 也会加载被请求条目所引用的其他维基超链接的内容。** 例如 Paestum 条目引用了 Paestum 国家考古博物馆、Lucania 地区、Lucanians、Hera 与 Athena 神庙，因此**会加载这些相关文章，提供比你预期更多的内容**。

其他格式（p191 原文代码，**作者说"先别运行，我马上会改进这段代码"**）：

```python
word_loader = Docx2txtLoader("Paestum/Paestum-Britannica.docx")
word_chunks = text_splitter.split_documents(word_loader.load())
vector_db.add_documents(word_chunks)

pdf_loader = PyPDFLoader("Paestum/PaestumRevisited.pdf")
pdf_chunks = text_splitter.split_documents(pdf_loader.load())
vector_db.add_documents(pdf_chunks)

txt_loader = TextLoader("Paestum/Paestum-Encyclopedia.txt")
txt_chunks = text_splitter.split_documents(txt_loader.load())
vector_db.add_documents(txt_chunks)
```

> [!tip] NOTE（p191）：可以用完整版 PDF
> 可以用 **`PaestumRevisited-StockholmsUniversitet.pdf`** 取代简版 `PaestumRevisited.pdf`——**耗时会显著变长，但能为更广范围的问题提供信息**。

**REMOVING DUPLICATION（p191）**——抽公共函数：

```python
def split_and_import(loader):
    chunks = text_splitter.split_documents(loader.load())
    vector_db.add_documents(chunks)
    print(f"Ingested chunks created by {loader}")
```

**Listing 7.1 重构后的摄取（p192）**：

```python
wikipedia_loader = WikipediaLoader(query="Paestum")
split_and_import(wikipedia_loader)
word_loader = Docx2txtLoader("Paestum/Paestum-Britannica.docx")
split_and_import(word_loader)
pdf_loader = PyPDFLoader("Paestum/PaestumRevisited.pdf")
split_and_import(pdf_loader)
txt_loader = TextLoader("Paestum/Paestum-Encyclopedia.txt")
split_and_import(txt_loader)
```

```text
Ingested chunks created by
<langchain_community.document_loaders.wikipedia.WikipediaLoader object at
0x000001EABD096510>
Ingested chunks created by [… SHORTENED] 
```

##### 7.2.2 Ingesting Multiple Documents from a Folder（p192）

文档一多，逐个 loader 就不够了。两种办法：**① 遍历文件夹里的文件并选用相应 loader；② 用专用的 `DirectoryLoader`。**

**ITERATING OVER ALL FILES IN A FOLDER（p192-193）**——先做一个 loader 工厂。

**Listing 7.2 Loader factory（p193）**：

```python
#A Extract the file extension
#B Remove the leading dot from the extension
#C Get the loader class from the dictionary
#D Instantiate and return the correct loader
loader_classes = {
    'docx': WordLoader,
    'pdf': PdfLoader,
    'txt': TxtLoader
}

import os
def get_loader(filename):
    _, file_extension = os.path.splitext(filename)   #A
    file_extension = file_extension.lstrip('.')      #B
    loader_class = loader_classes.get(file_extension) #C
    if loader_class:
        return loader_class(filename)                #D
    else:
        raise ValueError(f"No loader available for file extension '{file_extension}'")
```

> [!warning] 原文类名不一致（显式标注）
> 工厂字典里用的是 **`WordLoader` / `PdfLoader` / `TxtLoader`**，而本书前面一致使用的实际类名是 **`Docx2txtLoader` / `PyPDFLoader` / `TextLoader`**。
> 这是 MEAP 稿的命名不一致（`...Loader` 是示意类名）。**照本书 §7.2.1 的实际导入写：**
> ```python
> loader_classes = {'docx': Docx2txtLoader, 'pdf': PyPDFLoader, 'txt': TextLoader}
> ```

> [!note] EXERCISE（原文 p193）
> 留作练习：**遍历 `/CilentoTouristInfo` 目录里的文件，用 `get_loader()` 与 `split_and_import()` 把它们加载进向量库**。没把握可看 GitHub 上的 `ch07-QA_across_documents.ipynb` notebook 的同名小节。

**INGESTING ALL FILES WITH DIRECTORYLOADER（p193-194）**

- `DirectoryLoader` 属于第三方 **Unstructured** 提供的loader包（**Unstructured 是一家为 RAG 与微调提供摄取/处理非结构化文档平台与工具的公司**）。
- 它接收**一个文件夹路径**与**一个 glob 模式**（带通配符的字符串，用于指定一组文件名）。

```python
from langchain_community.document_loaders import DirectoryLoader
#A Pattern to match .docx, .pdf, and .txt files
#B Initialize the DirectoryLoader with the folder path and pattern
folder_path = "CilentoTouristInfo"
pattern = "**/*.{docx,pdf,txt}"                    #A
directory_loader = DirectoryLoader(folder_path, pattern)  #B
split_and_import(directory_loader)
```

> [!warning] NOTE：可复现性风险（p194 原文）
> 虽然代码在 GitHub 仓库里，**但它的执行依赖 unstructured 或 langchain-unstructured 包能否成功安装**。由于**不同操作系统的安装配置差异很大，这段代码不一定能在所有环境中一致运行**。作者在代码里加了注释说明这一点。
> 安装指引：<https://python.langchain.com/> > Integrations > Providers 表 > Unstructured，或 <https://docs.unstructured.io/>。

#### 7.3 Q&A Across Stored Documents（p194）

##### 7.3.1 Querying the vector store directly（p194）

```python
#A Retrieve the four closest results
query = "Where was Poseidonia and who renamed it to Paestum?"
results = vector_db.similarity_search(query, 4)   #A
print(results)
```

```python
[Document(metadata={'source': 'Paestum/Paestum-Britannica.docx'},
page_content='Paestum, Greek Poseidonia, ancient city in southern Italy near the
west coast, 22 miles (35 km) [SHORTENED..]'),
Document(metadata={'source': 'Paestum/Paestum-Britannica.docx'},
page_content='Paestum, Greek Poseidonia, ancient city in southern Italy near the
west coast, 22 miles (35 km) southeast of modern Salerno and 5 [SHORTENED..]'),
Document(metadata={'source': 'https://en.wikipedia.org/wiki/Paestum',
'summary': 'Paestum ( PEST-əm, US also PEE-stəm, Latin: [ˈpae̯stũː]) was a major
ancient Greek city on the coast of the Tyrrhenian Sea, in Magna Graecia. The ruins
of Paestum are famous for their three ancient Greek temples in the Doric order
dating from about 550 to 450 BC …'}),
Document(metadata={'source': 'Paestum/Paestum-Britannica.docx'}, page_content=
'Poseidonia was probably founded about 600 BC by Greek colonists from Sybaris,
along the Gulf of Taranto, and it had become a flourishing town by 540, judging
from its temples. [SHORTENED..]')]
```

> [!note] metadata 的价值在这里兑现
> 结果里 **`source` 字段指明了每个 chunk 的来源文件/URL**——这就是 Ch4 埋下的"引用溯源"伏笔的正式落地。
> 注意第三条 Wikipedia 结果的 metadata 里多了 **`summary`** 字段——**这是 WikipediaLoader 自动带上的元数据**。

##### 7.3.2 Asking a Question through a LangChain Chain（p195）

> [!info] 建议复习原书图表：第 195 页 - 图 7.5 LangChain RAG chain
> 一句话概括：LangChain RAG chain **把 prompt 参数打包成一个 prompt 实例**，再发给 chat / LLM model。
> 核心结论：**你不再需要手工拼接 question 与 context**——chain 会自动实例化并执行 prompt template。

**LangChain Hub 的 RAG prompt（p196，本书直接抄过来写明）**：

```python
from langchain_core.prompts import PromptTemplate
rag_prompt_template = """Use the following pieces of context
to answer the question at the end. 
If you don't know the answer, just say that you don't know, 
don't try to make up an answer.
Use three sentences maximum and keep the 
answer as concise as possible.
{context}
Question: {question}
Helpful Answer:"""
rag_prompt = PromptTemplate.from_template(rag_prompt_template)
```

也可以**直接从 LangChain Hub 拉取 prompt 实例**：

```python
from langchain import hub
rag_prompt = hub.pull("rlm/rag-prompt")
```

##### 7.3.3 Completing the RAG Chain Setup（p196-199）

> [!info] 建议复习原书图表：第 197 页 - 图 7.6 Amended RAG chain
> 一句话概括：补上 **Retriever**（从向量库取内容并注入 prompt 的 `context` 参数）、**Question Feeder**（一个简单的 "pass-through" 组件，把用户问题经 Runnable 接口喂进去）、**Chat Model**（处理 prompt 生成答案）。
> 核心结论：**RAG chain 的三个输入源是"检索结果 + 用户问题 + prompt 模板"**，三者通过 **dict 的第一个 block** 汇聚。

```python
retriever = vector_db.as_retriever()
from langchain_core.runnables import RunnablePassthrough
question_feeder = RunnablePassthrough()
from langchain_openai import ChatOpenAI
chatbot = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model_name="gpt-5-nano")
```

```python
rag_chain = {"context": retriever, 
             "question": question_feeder}|rag_prompt|chatbot

def execute_chain(chain, question):
    answer = chain.invoke(question)
    return answer

question = """Where was Poseidonia and who renamed 
it to Paestum. Also tell me the source."""
answer = execute_chain(rag_chain, question)
print(answer.content)
```

```text
- Poseidonia was a Greek settlement on the Tyrrhenian coast of southern Italy, at the Gulf of Taranto (Magna Graecia).
- It was renamed Paestum by the Romans after they took control (273 BCE).
- Source: Britannica, Paestum entry (Paestum-Britannica.docx).
```

> [!note] LCEL 里最关键的一条语法（p198 原文）
> **LangChain chain 中的每个 block 都实现了 Runnable 接口，并接受字典作为输入。这就是为什么 chain 的第一个 block 是一个字典：**
> ```python
> {"context": retriever, "question": question_feeder}
> ```
> **这个 dict 定义了后续 prompt 的输入变量如何被填充**：`context` 由 retriever 的输出填，`question` 由 question_feeder 原样透传。**这是对 Ch4.7.1 的 `{'user_question': RunnablePassthrough()}` 用法的推广。**

> [!note] 完整响应对象里的关键字段（p199，token 账目）
> ```python
> response_metadata={'token_usage': {'completion_tokens': 1999, 'prompt_tokens': 1889,
>   'total_tokens': 3888,
>   'completion_tokens_details': {'reasoning_tokens': 1920, …}},
>   'model_name': 'gpt-5-nano-2025-08-07', 'finish_reason': 'stop', 'logprobs': None}
> id='run--78fad7ef-2b09-4b87-b206-f1b5e94216e8-0'
> usage_metadata={'input_tokens': 1889, 'output_tokens': 1999, 'total_tokens': 3888,
>   'input_token_details': {'audio': 0, 'cache_read': 0}, 'output_token_details': {'reasoning': 1920}}
> ```
> 注意 **`reasoning_tokens=1920` 占输出 token（1999）的 96%**——推理模型的思考成本几乎就是全部输出成本。

**FOLLOW-UP QUESTION：无状态灾难（p199）**

```python
question = """And then, what they do? 
Tell me only if you know. 
Also tell me the source""" 
answer = execute_chain(rag_chain, question)
print(answer.content)
# Sirens are female humanlike beings with alluring voices, who appear in the
# Odyssey in a scene where Odysseus saves his crew's lives.
# Source: Siren (mythology), Wikipedia.
```

> [!warning] 全书最重要的失败演示之一（p199 原文）
> "**看起来 chatbot 有点懵，它不明白 'they' 指的是罗马人。这是因为 chatbot 没有对先前问答的记忆。它目前是无状态的，只是简单地把用户的问题传给 LLM 再把答案传回来，对对话流程不保留任何记忆。**"
> → 简短追问 + 代词指代 = 必然失败。**解决它的办法就是 §7.4 的三步：改 prompt、更新 ChatMessageHistory、把历史喂回 RAG chain。**

#### 7.4 Chatbot memory of message history（p200）

> [!note] 为什么 memory 是 chatbot 的本质特征（p200 原文）
> LLM chatbot 相对 LLM engine **最有用的特性之一，就是它能记住先前的问题与回答**，让你持续追问直到得到满意答案。**这个能力对给每个新 prompt 提供上下文至关重要。**

**Listing 7.3 加入历史前的初始 RAG setup（p200）**：

```python
from langchain_core.runnables import RunnablePassthrough
from langchain_core.prompts import PromptTemplate
from langchain_openai import ChatOpenAI

rag_prompt_template = """Use the following pieces of context
to answer the question at the end. 
If you don't know the answer, just say that you don't know, 
don't try to make up an answer.
Use three sentences maximum and keep the 
answer as concise as possible.
{context}
Question: {question}
Helpful Answer:"""
rag_prompt = PromptTemplate.from_template(rag_prompt_template)
retriever = vector_db.as_retriever()
question_feeder = RunnablePassthrough()
chatbot = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model_name="gpt-5-nano")
rag_chain = {"context": retriever, 
             "question": question_feeder}|rag_prompt|chatbot

def execute_chain(chain, question):
    answer = rag_chain.invoke(question)   # 直接引用全局变量
    return answer
```

> [!warning] 原文瑕疵（显式标注）
> `execute_chain(chain, question)` 接收了 `chain` 参数却**在内部直接调用全局的 `rag_chain`**——形参被忽略。MEAP 稿的代码疏漏，实际使用时应写成 `answer = chain.invoke(question)` 以免误用。

##### 7.4.1 Amending the Prompt（p201）

> [!note] 为什么要换 prompt 工具（p201 原文）
> 原 RAG prompt 没有考虑消息历史，必须改造。
> 由于消息历史是 memory-enabled RAG 设计的核心特性，**应当换用另一个 prompt helper，而不是 `PromptTemplate.from_template`**——后者基于"用用户问题 `{question}` 与 retriever 取回的上下文 `{context}` 参数化的模板"。
> LangChain 提供了更合适的 **`ChatPromptTemplate.from_messages`**——**它从一个 chat message 列表创建 prompt**。

**CHAT MESSAGES（p201-202）**：面向聊天的 LLM 使用标准的消息与角色格式。一条 chat message 通常是这样的键值对：

```python
("role", "message text")
```

> [!note] 表 7.1 Chat Message Roles（p202，必背）

| Role | Description | Sample message |
|---|---|---|
| **System** | 代表 chatbot 应用本身。通常**在启动时创建一条** system 消息来指示 chatbot 的人格 | "You are a world-class expert in Roman and Greek history, especially in towns located in southern Italy. Provide interesting insights on local history and recommend places to visit with knowledgeable and engaging answers." |
| **Human** | 来自用户的消息，通常是一个问题 | "Can you please recommend some attractions around Paestum and give me some information on them?" |
| **AI** | LLM 合成出的响应 | "The best attractions in Paestum are the three Greek temples built around 500 BC." |
| **Custom** | **可用非标准角色来承载有用信息**。例如用 **"Context"** 表示从向量库取回的文本，用 **"Chat History"** 表示整个聊天历史 | — |

一个 chat history 就是这样一个消息列表（p202）：

```python
chat_history = [
    ("system", "You are a world-class expert in Roman and Greek history,
especially in towns located in southern Italy. Provide interesting insights on
local history and recommend places to visit with knowledgeable and engaging
answers."),
    ("human", "Can you please recommend some attractions around Paestum and give
me some information on them?"),
    ("context", "Paestum was a major ancient Greek city on the coast of the
Tyrrhenian Sea, in Magna Graecia. The ruins of Paestum are famous for their three
ancient Greek temples in the Doric order dating … [SHORTENED]"),
    ("ai", "The best attractions in Paestum are the three Greek temples built
around 500 BC")
]
```

> [!note] CHAT-BASED PROMPT 的每轮重建（p203 原文）
> **你会在每次与用户交互时重新实例化这个 prompt。** 具体来说：初次交互从一个**空的 chat_history** 开始；之后每一轮，你喂进去的是**新的 `{question}` + 新取回的 `{retrieved_context}` + 累积的 `{chat_history_memory}`**。
> 喂新问题与新上下文的方式与之前相同，**只是 prompt 现在是 message-based 的**。

##### 7.4.2 Updating the Chat Message History（p203-204）

```python
from langchain_community.chat_message_histories import ChatMessageHistory
chat_history_memory = ChatMessageHistory()
```

> [!note] 表 7.2 ChatMessageHistory 便捷方法（p203-204）

| Role | Convenience Method |
|---|---|
| Human | `add_user_message(user_question)` |
| AI | `add_ai_message(llm_response)` |

> [!note] 重要优化（p204 原文）
> **你不需要把 System 与 Chat History 角色的消息加入 chat message history**——**它们已经是 prompt 的一部分，不会给 LLM 额外信息。**
> **唯一需要跟踪的是封装用户问题与 LLM 响应的那些消息。**
> → 这一点很关键：**不要把系统提示/上下文重复塞进历史，否则历史里会充满冗余，白白吃 token。**

```python
def execute_chain_with_memory(chain, question):
    chat_history_memory.add_user_message(question)
    answer = chain.invoke(question)
    chat_history_memory.add_ai_message(answer)
    print(f'Full chat message history: {chat_history_memory.messages}\n\n')
    return answer

full_message_history = chat_history_memory.messages
```

##### 7.4.3 Feeding the Chat History to the RAG Chain（p204）

```python
rag_chain = {
    "retrieved_context": retriever, 
    "question": question_feeder,
    "chat_history_messages": chat_history_memory.messages
} | rag_prompt | chatbot
```

> [!warning] 这是本章最重要的一个 bug 与它的修正（显式标注）
> 上面这段（§7.4.3 的第一版）里，`chat_history_memory.messages` 是在**定义 rag_chain 的那一刻就被求值**的——那时列表是空的，而且**此后永远不会更新**。
> **Listing 7.4 给出了正确写法**：用 **`RunnableLambda(get_messages)`** 包一层，让它在**每次 invoke 时才取值**：
> ```python
> def get_messages(x):
>     return chat_history_memory.messages
> rag_chain = {
>     "retrieved_context": retriever,
>     "question": question_feeder,
>     "chat_history_messages": RunnableLambda(get_messages)
> } | rag_prompt | chatbot
> ```
> **这是 LCEL 里极易踩的坑：dict 里的值若是"静态对象"，它只会被求值一次；要动态取值必须用 Runnable 包起来。**

##### 7.4.4 Putting Everything Together（p204-208）

**Listing 7.4 RAG Chain with Chatbot Memory（完整版）**：

```python
from langchain_core.runnables import RunnablePassthrough
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables import RunnableLambda

rag_prompt = ChatPromptTemplate.from_messages(
    [
        ("system", "You are a helpful assistant, world-class expert in Roman and
Greek history, especially in towns located in southern Italy. Provide interesting
insights on local history and recommend places to visit with knowledgeable and
engaging answers. Answer all questions to the best of your ability, but only use
what has been provided in the context. If you don't know, just say you don't
know. Use three sentences maximum and keep the answer as concise as possible."),
        ("placeholder", "{chat_history_messages}"),
        ("assistant", "{retrieved_context}"),
        ("human", "{question}"),
    ]
)
retriever = vector_db.as_retriever()
question_feeder = RunnablePassthrough()
chatbot = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model_name="gpt-5-nano")
chat_history_memory = ChatMessageHistory()

def get_messages(x):
    return chat_history_memory.messages

rag_chain = {
    "retrieved_context": retriever, 
    "question": question_feeder,
    "chat_history_messages": RunnableLambda(get_messages)
} | rag_prompt | chatbot

def execute_chain_with_memory(chain, question):
    chat_history_memory.add_user_message(question)
    answer = chain.invoke(question)
    chat_history_memory.add_ai_message(answer)
    print(f'Full chat message history: {chat_history_memory.messages}\n\n')
    return answer
```

> [!note] system prompt 里新增的三条约束（对比 §7.3.2 的版本）
> - `"only use what has been provided in the context"` —— 划信息边界。
> - `"If you don't know, just say you don't know"` —— 允许弃答。
> - `"Use three sentences maximum and keep the answer as concise as possible"` —— 限制长度。
> 这与 Ch6.3.2 的加固 prompt 是同一套思路，**且在 memory 场景下更重要**——因为历史膨胀会放大幻觉风险。

**第一轮测试（p206）**：

```python
question = """Where was Poseidonia and who renamed 
it to Paestum? Also tell me the source."""
answer = execute_chain_with_memory(rag_chain, question)
print(answer.content)
# Poseidonia was a Greek city on the Tyrrhenian coast of southern Italy (Magna
# Graecia), founded around 600 BCE by settlers from Sybaris. It was renamed Paestum
# by the Romans after they took over (273 BCE). Source: Paestum article, Wikipedia
# (https://en.wikipedia.org/wiki/Paestum).
# token 用量：completion_tokens=1811, prompt_tokens=1951, total_tokens=3762, reasoning_tokens=1728
```

**追问测试（p207）—— 成功了**：

```python
question = """And then what did they do? 
Also tell me the source""" 
answer = execute_chain_with_memory(rag_chain, question)
print(answer.content)
```

```text
After the Romans renamed Poseidonia to Paestum, they developed the city further,
enhancing its infrastructure and economy, particularly through agriculture and
trade. They also constructed significant buildings, including temples dedicated to
Greek gods, which demonstrate the city's cultural continuity. The source of this
information is from historical texts on Roman history and archaeology.
```

> [!note] 成功判定标准（p208 原文）
> **聊天历史现在包含了所有交换过的问题与回答。最重要的是，chatbot 明白了 "they" 指的是罗马人，并给出了连贯的响应。恭喜！你现在完成了一个功能完整的 chatbot——它会记住先前的消息并能维持真正的对话。**

> [!warning] 仍需警惕：答案可能是"合理编造"
> 上面这段回答听起来很专业，但**最后一句"来源： Roman history and archaeology 的历史文献"是含糊的**。
> 注意同一轮打印出的消息历史里，实际 AI 消息内容是：
> `"The available source states that the Romans took over Poseidonia around 273 BCE and renamed it Paestum; **it does not detail any further actions.** Source: Paestum article, Wikipedia …"`
> **这两段 print 输出内容不一致**（p207-208 显示了两条不同的 AIMessage）。这是 MEAP 稿把多次运行的输出混排所致。
> **更有说服力的那一条恰恰是"承认不知道进一步行动"的那条**——这正说明安全 prompt 生效了。复习时请以"它会正确承认文本没提供"为准。

#### 7.5 Tracing Execution with LangSmith（p208）

> [!note] DEFINITION：**LangSmith**（p208 原文）
> 一个**面向 LLM 应用生命周期每个阶段的综合性开发者平台**，**无论你是否使用 LangChain 都能用**。帮你**调试、协作、测试、监控** LLM 应用。
> **为什么需要它**：LLM 应用的输入是自然语言，**会产生难以用传统工具复现与调试的边缘用例**。

| 能力 | 说明 |
|---|---|
| **Development and Debugging** | **tracing 功能**确保 LLM 应用工作流按预期执行，并帮助排查偏差。它的 **Hub** 为常见用例提供经过实战检验的标准 prompt，**加速实现** |
| **Evaluation and Testing** | 支持**内置评估器**测试 LLM 补全的**相关性（relevance）、正确性（correctness）、敏感性（sensitivity）**；并提供工具**从包括生产数据在内的多种来源构建数据集**，用于**持续测试与回归测试** |
| **Monitoring** | tracing 能力让你**监控生产 LLM 应用的实时状态**；支持**通过人类标签与批注提供反馈**，便于在应用偏离预期路径时调查与纠正 |

**SIDEBAR：SETTING UP LANGSMITH'S API KEY（p209，三步）**：

1. 在 <https://smith.langchain.com/> 注册（可用 GitHub、Google、Discord 或邮箱创建账号）。
2. 登录后点击左侧菜单的 **Settings 齿轮图标**，再点 **Api Keys** 菜单进入 Api Keys 页面。
3. 点右上角 **Create API Key**，填描述（如 "AI Agents and applications examples"），**密钥类型选 Personal Access Token**，然后 Create。
   > **务必复制并安全保存该密钥——在 LangSmith 站点上你将无法再次查看它，只保留首尾几个字符可见。**

**启用 tracing（p210，Windows cmd shell，四条环境变量）**：

```powershell
C:\Github\building-llm-applications\ch07> env_ch07\Scripts\activate
(env_ch07) C:\...\ch07>set LANGSMITH_TRACING=true
(env_ch07) C:\...\ch07>set LANGSMITH_ENDPOINT=https://api.smith.langchain.com
(env_ch07) C:\...\ch07>set LANGSMITH_PROJECT=Q & A chatbot
(env_ch07) C:\...\ch07>set LANGSMITH_API_KEY=<YOUR_LANGSMITH_API_KEY>
(env_ch07) C:\...\ch07>jupyter notebook 07-QA_across_documents.ipynb
```

> [!note] 四个环境变量的含义
> | 变量 | 值 | 作用 |
> |---|---|---|
> | `LANGSMITH_TRACING` | `true` | **开关**——启用 tracing |
> | `LANGSMITH_ENDPOINT` | `https://api.smith.langchain.com` | 上报地址 |
> | `LANGSMITH_PROJECT` | `Q & A chatbot` | **项目名称**（LangSmith 里一个 project = 某个应用或某部分应用的所有 trace 的集合） |
> | `LANGSMITH_API_KEY` | 你的 key | 鉴权 |
>
> **注意：必须先关闭正在运行的 notebook 再设置变量，然后重启 notebook**，并重跑到 §7.3（或 §7.4）结束。

> [!warning] 原文打字错误
> p210 的 "the following environment **veriables**" 应为 "variables"——MEAP 稿笔误。

##### 7.5.1 Inspecting the LangSmith Traces（p210-213）

**查看路径**：LangSmith 网站 <https://smith.langchain.com> → **Projects → Q&A Chatbot** → 点击最新的 trace。

> [!info] 建议复习原书图表：第 211 页 - 图 7.7
> 一句话概括：LangSmith 高级 trace 视图——**点击最新的 trace** 可获得 chain 执行的高层细节。
> 核心结论：**当前视图显示 Q&A Chatbot 项目的所有 trace，按执行时间排序，最新的在最上面**——这是定位"刚跑坏的那次"最快的方式。

> [!info] 建议复习原书图表：第 211 页 - 图 7.8
> 一句话概括：点击某条 trace 后出现的**左侧面板**（项目所有 trace 列表）+ **中间面板**（选中 trace 的各 run）。
> 核心结论：**一次 trace 由多个 run 组成**——每个 run 对应 chain 中一个组件的执行。

> [!info] 建议复习原书图表：第 212 页 - 图 7.9
> 一句话概括：中间面板（runs）+ 右侧面板（**trace 的输入 = 用户问题，输出 = 合成的响应**）。
> 核心结论：**端对端的输入输出在最右侧；逐个组件要看中间面板的 run。**

> [!info] 建议复习原书图表：第 213 页 - 图 7.10
> 一句话概括：点击中间面板里的 **Retriever run**，右侧显示其 **Input（原始 query）**与 **Output（从向量库取回的 documents）**。
> 核心结论：**这一张图就是 LangSmith 的全部价值**——可以逐层下钻看"检索器到底取回了什么"，**这是诊断 RAG 失败的唯一可靠方式**（答案错了，第一步就该看这里）。

**三面板说明（p212 原文）**：

| 面板 | 内容 |
|---|---|
| **Left Panel** | 项目（Chatbot Q&A）**所有 trace 的列表，最新在顶、最旧在底**。每条 trace **可展开为它的内部步骤**。点击最新的（顶部那条） |
| **Middle Panel** | 图形化展示选中 trace 的 **chain 执行 runs**，包括 **vector-store Retriever 与 ChatOpenAI LLM client**。每个 run 代表 trace 内某个 chain 组件的执行细节。**按执行时间排序，并包含精确到百分之一秒的耗时** |
| **Right Panel** | 显示 **trace 的输入（用户问题）与其输出（合成的响应）** |

> [!tip] 练习建议（p213 原文）
> 这只是 LangSmith tracing 能力的一个瞥见（针对一个简单 chain）。建议：
> 1. 详细检查 chain 的每一步——先在左面板点某个 trace 子步骤，再在中间面板挑想看的 run。
> 2. **新建一个 LangSmith project 去追踪第 4 章那个研究摘要引擎的执行**——那是一个更复杂的 trace，涵盖更广的 chain 组件，能让你真正体会它的价值。

#### 7.6 Summary（p213-214）

**摄取侧抽象**：BaseLoader（把文本源导入一个或多个 Document）、BaseDocumentTransformer（转换已载入的 Document，例如切成更小的 chunk）、VectorStore（为语义搜索高效存储 Document）、Embedding Models（存 Document 时用它及其 embeddings 建立索引）。

**检索侧抽象**：BasePromptTemplate（建模通用 prompt，参数喂入后产出具体的 `PromptValue` 实例）、BaseRetriever（抽象从向量库的检索过程）、BaseLanguageModel（抽象 LLM 客户端）。

其余要点：

- LangChain **抽象了 RAG 的核心组件**，使设计**模块化且灵活**。
- **典型的 RAG chain 包含：一个 passthrough 组件、一个带 retriever 的向量库、一个 prompt template、以及一个 LLM/chat 客户端。**
- **LLM chatbot 保留先前问题与回答的记忆**，保持上下文以供持续查询。
- 用 **`ChatPromptTemplate.from_messages`** 创建 prompt，用 **`ChatMessageHistory`** 管理聊天历史，**并在每次用户与 LLM 交互时把它喂回 RAG chain**。
- **LangSmith 允许你分析执行 runs 与 traces，下钻到每一步去检查每个组件的输入与输出。**

> [!question] 自测（Ch7）
> 1. LangChain 给 LLM 开发提供的两类价值是什么？
> 2. 摄取五步 / Q&A 五步分别是什么？
> 3. 什么条件下向量库可以在入库时自动算 embedding，省掉哪一步？
> 4. `RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=0)` —— 这两个参数含义？10% overlap 的说法出自哪里？
> 5. 为什么 LCEL chain 的第一个 block 可以是一个 dict？
> 6. `("chat_history", ...)` 这种 custom role 的作用？
> 7. **为什么 `chat_history_memory.messages` 直接放进 dict 是个 bug？怎么修？**
> 8. 为什么不要把 System 消息加入 ChatMessageHistory？
> 9. LangSmith 的四个环境变量分别起什么作用？
> 10. LangSmith 三面板各自显示什么？

---

## 第四部分 Part 4: Advanced RAG

> [!abstract] Part 4 主线
> 主题：把 RAG 从"能跑"做到"能上线"。
> Part 4 的组织逻辑非常清晰——它**严格按照一张"问题 → 解决方案"对照表展开**（表 8.1，p220），三章各管一段：
>
> | 问题 | 解决方案 | 章 |
> |---|---|---|
> | 检索返回了错误的 chunk | **高级文档索引技术** | Ch8 |
> | 问题表述不清楚 | **问题转换（question transformations）** | Ch9 |
> | 原问题不适合做检索 | **问题转换** | Ch9 |
> | **内容库的数据相关性有限** | **路由到多个内容库** | Ch10 |
> | **对结构化数据的查询能力有限** | **内容库查询生成（SQL / Cypher / 元数据）** | Ch10 |
> | **检索结果里混进了无关内容** | **检索后处理（reranking / 过滤 / RRF）** | Ch10 |
>
> **一句话抓主干：Ch8 优化"存的那一侧"，Ch9 优化"问的那一侧"，Ch10 优化"从哪取、怎么取、取完之后怎么筛"。**

> [!note] Part 4 预告（p215 原文）
> 你会学到：**设计更聪明的索引流水线、更有效地重写与路由问题、以及用 post-retrieval reranking 精炼结果**。
> 目标：**构建能持续浮出正确证据、保持有意义上下文、并让模型生成清晰可靠答案的检索系统。**
> 具体技术清单：**考虑结构与层次的高级 embedding 与索引策略（文本/HTML/Markdown/表格/多模态）、multi-vector retrieval、context expansion**；查询侧有 **rewriting、step-back reasoning、HyDE、question decomposition**；还有**在向量库 / SQL / 文档库 / 知识图之间智能路由**，并用 **RRF（Reciprocal Rank Fusion）** 合并它们的输出。

### 第 8 章 Advanced indexing（p216）

> [!tip] 本章定位
> 全书**技术密度最高的一章**。一句话点题（p216 原文）：
> **"用 LangChain 构建健壮的 LLM 应用，与其说是把组件接起来，不如说是不断打磨设计——迭代检索策略、试验 prompt、应用高级 RAG 技术。真正的熟练来自掌握这些精炼手段。"**
> 本章要解决的是 **Ch7 那个简版设置的后果**：**即使向量库里恰好有你要的内容，仍会得到不准确的答案、被忽略的数据、或薄弱的上下文利用。**

本章覆盖：提升检索效果的高级 RAG 技术、为用例选择最优的分块策略、用多 embedding 增强粗粒度 chunk 检索、检索时扩展细粒度 chunk 以增加上下文、半结构化与多模态内容的索引策略。

> [!note] 问题的三个根因（p216 原文）
> 这些症状通常源自：**① vague queries（模糊的问题）；② suboptimal indexing（次优的索引）；③ failing to leverage metadata effectively（没有有效利用 metadata）。**

#### 8.1 Improving RAG Accuracy（p217）

提升 RAG 准确率的方法：**审视内容摄取与 Q&A 两个工作流中的每一步——每个阶段都会引入挑战，但也各自提供改进机会。**

##### 8.1.1 Content Ingestion Stage（p217）

> [!info] 建议复习原书图表：第 217 页 - 图 8.1
> 一句话概括：摄取阶段的两个关键改进区域——**精炼 embedding 计算** + **优化 embedding 与相关文本 chunk 在向量库中的链接方式**。
> 核心结论：**朴素 RAG 的常见准确率问题源于"只用每个 chunk 的基础 embedding"的不充分索引；高级索引技术的核心是为每个 chunk 生成多个 embedding 以提升可搜索性。**

> [!note] chunk 大小的核心矛盾（p218 原文）
> **即使问题很清晰，过于简单的索引策略也会让检索失败。**
> 在向量索引里，**chunk size 与 overlap length 至关重要**：
> - **较小的 chunk** 对**精确问题**效果好，但对**更宽泛的查询**会失败；
> - **较大的 chunk** 对特定问题**缺乏细节**。
>
> **解决**：可以**基于 chunk 的不同特征添加额外的 embedding**（multi-vector）。**这种多面化的方式让每个文本 chunk 变得更具适应性与可搜索性。**

##### 8.1.2 Question Answering Stage（p218-219）

> [!info] 建议复习原书图表：第 218 页 - 图 8.2
> 一句话概括：朴素 RAG 在 Q&A 阶段的五个痛点及其解法——① 用 question transformation 处理表述不清的问题；② 把原问题转成更适合向量库检索的查询；③ 引入结构化数据源（关系库等）；④ 为结构化数据源生成 DB 查询；⑤ 过滤掉从内容库取回的无关上下文。
> 核心结论：**Q&A 阶段的每一个"症状"都对应一个专门疗法，而这五个疗法正好构成了 Ch9 与 Ch10 的全部内容。**

**六个陷阱与六个对策（p219 原文）**：

| 陷阱 | 对策 |
|---|---|
| **Poor question formulation**（问题表述差） | 用户的 question 不清楚时，向量库可能返回**薄弱的上下文**。**LLM 在不清晰的问题 + 低质上下文下会很吃力。**<br>**对策：在交给检索系统之前把问题重述成更清晰、更详细的形式。** |
| **Ineffective question for retrieval**（用于检索的问题无效） | **把原始问题同时用于检索与生成可能失败**，尤其当 query 宽泛或抽象时——**宽泛的问题无法 pinpoint 相关内容，导致上下文不够准确。**<br>**对策：把宽泛问题拆解成具体的子问题以检索更精确的信息。** |
| **Limited data relevance in the content store**（内容库的数据相关性有限） | 多数 RAG 系统**只依赖向量库**，但**加入结构化数据源**（关系数据库、表格、图数据库）可以改善结果。<br>**对策：按所需数据类型把查询路由到合适的内容库。** |
| **Limited querying capabilities against structured data**（对结构化数据的查询能力有限） | 向量库与 LLM 擅长自然语言，**但关系库与图库并不直接处理自然语言**，形成使用结构化内容的障碍。<br>**对策：用 LLM 针对每个数据源生成结构化查询（如 SQL）。** |
| **Irrelevant search results fed to the LLM**（无关检索结果喂给 LLM） | 即使问题更清晰、索引更好，**无关数据仍可能漏进来，给答案加入噪声**。<br>**对策：施加过滤或后处理步骤，只保留最相关的结果。** |
| **Insufficient improvement in answer accuracy**（准确率提升不足） | 有时修好单个问题并不能带来预期提升。<br>**对策：把多种技术（高级索引 + 问题转换 + 多库路由）组合成 ensemble 策略以最大化精度。** |

> [!note] 表 8.1 Naïve RAG 的常见问题与推荐解法（p220，全书最核心的一张导航表，见 Part 4 开头的对照表）

#### 8.2 Advanced Document Indexing（p220-221）

> [!note] chunk 质量的四个决定因素（p220-221 原文）
> LLM 要生成高质量答案，**从向量库（或任何文档库）取回的文本 chunk 的相关性与准确性至关重要**。这些 chunk 的质量取决于：
>
> 1. **Splitting Strategy（切分策略）**：chunk 的粒度影响检索准确率。**较小的 chunk 对特定查询更精确但缺乏更宽泛的上下文；较大的 chunk 提供更丰富的上下文但可能错过细节。** 选对切分尺寸至关重要，可用多种技术调优。**额外的因素——如 chunk overlap 与文档层次结构——在平衡上下文与相关性方面也扮演关键角色。**
> 2. **Embedding Strategy（嵌入策略）**：**如何索引每个 chunk 同样重要**——可以用 embeddings、metadata 或二者结合。**高级策略使用多个索引**——如 **child document embeddings（子文档嵌入）、summaries（摘要）、或 hypothetical questions（与 chunk 关联的假设问题）**——以同时捕获**细粒度细节与更宽泛的上下文**。
> 3. **Sentence Expansion（句子扩展）**：一种"**在不丢失细节的前提下交付更大 chunk**"的方法——**在检索时通过包含周边句子来扩展较小的 chunk**。它**提供额外上下文而不牺牲特异性**。
> 4. **Indexing Structured and Semi-Structured Data**：**用非结构化查询去检索结构化数据**（数据库表格、多媒体内容）需要专门技术，包括**为数据库行、图像乃至音频文件生成 embeddings**。

#### 8.3 Splitting Strategy（p221-223）

> [!info] 建议复习原书图表：第 221 页 - 图 8.3 Impact of Chunk Size on Answer Accuracy
> 一句话概括：**Coarse chunks（粗粒度）提供更大上下文但聚焦度更低，适合更宽泛的问题；Granular chunks（细粒度）提供更少上下文但更聚焦，适合更细节的问题。**
> 核心结论：**chunk 大小的本质是"上下文量"与"语义聚焦度"的权衡**——而且这个权衡必须与你预期的提问类型匹配，没有普适最优值。

在摄取阶段，文档被切分成 chunks 后再存入向量/文档库。**每个 chunk 用 embeddings 索引、有时也用 metadata（例如给它打上相关关键词的标签）。**
**向量相似度搜索依赖 embeddings 索引，而元数据搜索使用关键词索引。**

> [!note] 一个关键的工程观察（p222 原文）
> **较大 chunk 里增加的上下文，在答案生成阶段可能是有价值的**，因为它**给 LLM 提供了更多背景数据可用**。
> → 换句话说：**大 chunk 有利于"生成"，小 chunk 有利于"检索"**——这正是 §8.4/§8.5 那些"检索用小 chunk、喂给 LLM 用大 parent chunk"技术的理论根基。

> [!question] 选粒度时的第一原则（p222 原文）
> **问自己：问题更可能是细节型的还是宽泛型？chunk 大小应当匹配预期的查询类型。**

**SPLITTING STRATEGIES：两大类（p222）**

| 策略 | 说明 | 优点 | 缺点 | 工具 |
|---|---|---|---|---|
| **1. Splitting by Document Hierarchy（按文档层次）** | 尊重文档的自然结构（章节、小节、段落）。**文档按主题组织时效果好，因为 chunk 代表连贯的子主题** | 语义准确 | **chunk 大小差异很大** | **`HTMLHeaderTextSplitter`、`MarkdownHeaderTextSplitter`** |
| **2. Splitting by Absolute Size（按绝对大小）** | 用**字符、token、句子或词数**定义 chunk 大小 | **chunk 大小更一致** | **可能在句子中间切断，丢失上下文** | **`CharacterTextSplitter` 及其变体** |

> [!note] FACTORS TO CONSIDER（p222）
> - **Document Type**：**处理混合内容（文本、表格、图像）时，把相关内容保持在同一个 chunk 内至关重要**——这种情况下**按文档层次切分比固定大小更有效**。
> - **Search Type**：**若计划用 metadata 搜索，关键词可以依 chunk 粒度提炼。你也可以给每个 chunk 同时附上宽泛标签与细节标签的混合，以提升检索灵活性。**

> [!note] CHOOSING THE RIGHT STRATEGY（p223 原文）
> **选最佳策略往往需要试错（trial and error），但经验最终会引导你在文档层次与绝对大小之间找到正确的平衡。**

> [!note] 表 8.2 Splitting Strategies, Pros and Cons, and Related LangChain Classes（p223，必背）

| Splitting Strategy | Pros | Cons | LangChain Classes |
|---|---|---|---|
| **Document Hierarchy** | 更准确的语义含义 | chunk 大小差异显著 | `HTMLHeaderTextSplitter`、`MarkdownHeaderTextSplitter` |
| **By Size - Number of Tokens** | chunk 大小一致 | 边界处产生不完整句子 | **`CharacterTextSplitter.from_tiktoken_encoder`** |
| **By Size - Number of Characters** | chunk 大小一致 | 不完整句子**可能降低语义价值** | **`CharacterTextSplitter`** |
| **By Sentence, Paragraph, or Word** | **多数情况下保留语义含义** | 小 chunk 可能缺乏足够上下文 | **`RecursiveCharacterTextSplitter`** |

> [!warning] 一处需要留意的归类（显式标注）
> 表 8.2 把 `RecursiveCharacterTextSplitter` 归到 "By Sentence, Paragraph, or Word" 一类。它在 LangChain 里的实际语义是**按分隔符列表（默认 `["\n\n", "\n", " ", ""]`）递归切分**——因此它确实倾向于优先保持段落/句子边界。理解时按"**递归降级分隔符**"把握即可。

##### 8.3.1 Splitting by HTML Header（p223-229）

用 **`HTMLSectionSplitter`** 在 Wikivoyage.org（与 Wikipedia 同集团的旅游站点）的在线文档上做切分，**观察不同切分粒度如何影响回答准确率**。

**环境（p223）**：

```powershell
C:\Github\building-llm-applications\ch08> python -m venv env_ch08
C:\Github\building-llm-applications\ch08> env_ch08\Scripts\activate
(env_ch08) C:\Github\building-llm-applications\ch08> pip install -r requirements.txt
(env_ch08) C:\Github\building-llm-applications\ch08> jupyter notebook
```

- notebook 名：**`08-advanced_indexing.ipynb`**。

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
```

**SETTING UP CHROMA DB COLLECTIONS（p224）**——建两个 collection 做对比：

```python
#A Create a Chroma DB collection
#B Reset the collection in case it already exists
cornwall_granular_collection = Chroma(                                   #A
    collection_name="cornwall_granular",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
cornwall_granular_collection.reset_collection()                          #B

cornwall_coarse_collection = Chroma(                                     #A
    collection_name="cornwall_coarse",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
cornwall_coarse_collection.reset_collection()                            #B
```

> [!note] `reset_collection()` 的作用
> 若 collection 已存在，**把它重置以从干净状态开始**——反复跑 notebook 时这是必需的一步，否则旧 chunk 会污染对比结果。

**LOADING HTML CONTENT WITH ASYNCHTMLLOADER（p224）**：

```python
from langchain_community.document_loaders import AsyncHtmlLoader
destination_url = "https://en.wikivoyage.org/wiki/Cornwall"
html_loader = AsyncHtmlLoader(destination_url)
docs = html_loader.load()
```

**Listing 8.1 用 HTML Section splitter 切细粒度 chunk（p225）**：

```python
#A Extract the HTML text from the document
#B Split by H1 and H2 sections
from langchain_text_splitters import HTMLSectionSplitter
headers_to_split_on = [("h1", "Header 1"), ("h2", "Header 2")]
html_section_splitter = HTMLSectionSplitter(headers_to_split_on=headers_to_split_on)

def split_docs_into_granular_chunks(docs):
    all_chunks = []
    for doc in docs:
        html_string = doc.page_content              #A
        temp_chunks = html_section_splitter.split_text(html_string)  #B
        all_chunks.extend(temp_chunks) 
    return all_chunks

granular_chunks = split_docs_into_granular_chunks(docs)
cornwall_granular_collection.add_documents(documents=granular_chunks)
```

> [!note] 搜索细粒度 chunk（p226）
> ```python
> results = cornwall_granular_collection.similarity_search(
>     query="Events or festivals in Cornwall", k=3)
> for doc in results:
>     print(doc)
> ```
> **细粒度切分用 HTML 的 h1/h2 标签把内容分节** → 生成的 chunk 更小更聚焦。

**SPLITTING CONTENT INTO COARSE CHUNKS（p226-227）**——改用 `RecursiveCharacterTextSplitter`，并**先用 `Html2TextTransformer` 把 HTML 转成纯文本**：

```python
from langchain_community.document_transformers import Html2TextTransformer
from langchain_text_splitters import RecursiveCharacterTextSplitter

html2text_transformer = Html2TextTransformer()
text_splitter = RecursiveCharacterTextSplitter(chunk_size=3000, chunk_overlap=300)

#A Convert HTML to plain text
#B Split text into larger chunks
def split_docs_into_coarse_chunks(docs):
    text_docs = html2text_transformer.transform_documents(docs)   #A
    coarse_chunks = text_splitter.split_documents(text_docs)      #B
    return coarse_chunks

coarse_chunks = split_docs_into_coarse_chunks(docs)
cornwall_coarse_collection.add_documents(documents=coarse_chunks)
```

```python
results = cornwall_coarse_collection.similarity_search(
    query="Events or festivals in Cornwall", k=3)
for doc in results:
    print(doc)
```

> [!note] 三组关键参数（本章对比实验的"自变量"）
> | 目标 | Splitter | 参数 | 是否先转纯文本 |
> |---|---|---|---|
> | **granular（细）** | `HTMLSectionSplitter` | 按 `h1`/`h2` 分节 | 否（直接吃 HTML） |
> | **coarse（粗）** | `RecursiveCharacterTextSplitter` | **`chunk_size=3000, chunk_overlap=300`**（overlap = 10%） | **是（`Html2TextTransformer`）** |
> | **后续 multi-vector 的 parent/child** | `RecursiveCharacterTextSplitter` | parent **3000**、child **500** | 是 |
>
> 注意 §7.2.1 用的是 `chunk_size=500, chunk_overlap=0`，而本章 coarse 用 `3000/300`——**同一本书里两套典型配置，正好体现"没有普适最优值"**。

> [!warning] 原文拼写错误（显式标注，p226-227）
> p226 与 p227 的搜索代码里写的是 **`corwnall_granular_collection`** / **`corwnall_coarse_collection`**（把 "cornwall" 拼成了 "corwnall"），与 p224 创建时的 `cornwall_...` 不一致。**照创建的变量名写，否则会 NameError。**

**INGESTING CONTENT FROM MULTIPLE URLS（Listing 8.2，p228）**：

```python
uk_granular_collection = Chroma(collection_name="uk_granular",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY))
uk_granular_collection.reset_collection()
uk_coarse_collection = Chroma(collection_name="uk_coarse",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY))
uk_coarse_collection.reset_collection()

uk_destinations = [
    "Cornwall", "North_Cornwall", "South_Cornwall", "West_Cornwall", 
    "Tintagel", "Bodmin", "Wadebridge", "Penzance", "Newquay",
    "St_Ives", "Port_Isaac", "Looe", "Polperro", "Porthleven",
    "East_Sussex", "Brighton", "Battle", "Hastings_(England)", 
    "Rye_(England)", "Seaford", "Ashdown_Forest"
]
wikivoyage_root_url = "https://en.wikivoyage.org/wiki"
uk_destination_urls = [f'{wikivoyage_root_url}/{d}' for d in uk_destinations]

for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)          #C
    docs = html_loader.load()                               #D
    granular_chunks = split_docs_into_granular_chunks(docs)
    uk_granular_collection.add_documents(documents=granular_chunks)
    coarse_chunks = split_docs_into_coarse_chunks(docs)
    uk_coarse_collection.add_documents(documents=coarse_chunks)
```

> [!tip] 成本提醒（p228 原文）
> **若想最小化处理成本，考虑缩减 `uk_destinations` 列表的规模**（22 个目的地 × 两种切分 = 44 次抓取 + 大量 embedding）。

```python
granular_results = uk_granular_collection.similarity_search(
    query="Events or festivals in East Sussex", k=4)
for doc in granular_results:
    print(doc)

coarse_results = uk_coarse_collection.similarity_search(
    query="Events or festivals in East Sussex", k=4)
for doc in coarse_results:
    print(doc)
```

> [!tip] 实验建议（p229 原文）
> **换个查询试试（如 "Beaches in Cornwall"），观察 granular 与 coarse 的结果差异。这能帮你微调"细节型"与"宽泛型"内容检索之间的平衡。**

#### 8.4 Embedding Strategy（p229）

> [!note] 核心洞察（p229 原文）
> 前面说过**关键词搜索比向量搜索更灵活，因为你可以给一篇文档打上多个关键词标签**。
> **同样的思路可以应用到 embeddings——你可以为每篇文档存储多个向量，从而提升向量搜索的灵活性与准确率。**
> 后续各节主要讲如何用 LangChain 的 **`MultiVectorRetriever`**。

> [!abstract] 两层 chunk 结构（p229，本章最重要的概念模型）
> 这些策略的关键是**一个两层 chunk 结构**：
> - **上层 = synthesis chunks（合成块）**：**喂给 LLM 用来生成答案的 chunk**。
> - **下层 = retrieval chunks（检索块）**：**更小的片段，用于生成精确的 embedding 以检索出那些 synthesis chunk**。
>
> 作者的建议：**把所有 multi-vector retriever 技术都在你的用例上测一遍，因为它们通常带来相近的性能提升。但由于你的文本结构可能更偏向某一种技术，逐一实验能帮你找到最合适的。**

##### 8.4.1 Embedding Child Chunks with ParentDocumentRetriever（p229）

> [!note] 经典 tradeoff（p229 原文）
> **大 chunk 适合宽泛问题，但面对细节查询会吃力；小 chunk 支持细节查询，却常常缺乏生成全面答案所需的上下文。**
> → **chunk 太小 → 响应可能不完整；chunk 太大 → 检索不够精确。**

**解法（p229）**：把文档切成**更大的 parent chunk**，并在每个 parent 内再创建**更小的 child chunk**。**child chunk 仅用于生成更细粒度的 embedding，这些 embedding 被存为指向 parent chunk 的关联。**
这种混合方式让每个文档**同时拥有面向宽泛与细节查询的 embedding**。

> [!info] 建议复习原书图表：第 230 页 - 图 8.4 Child Chunk embeddings
> 一句话概括：**一个粗粒度文档块同时用自己的 embedding 与其更小 child chunk 生成的 embeddings 建立索引**，从而能同时有效匹配宽泛与细节查询。
> 核心结论：**宽泛查询命中 parent embedding → 拿回富上下文的 parent；细节查询命中 child embedding → 仍然回落到那个富上下文的 parent。**
> **优势总结（p230 原文）**：宽泛查询时取回 parent 提供丰富上下文；细节查询时 child embedding 保证精确匹配，**但仍导向取回富上下文的 parent**。这让 LLM 生成更准确、更符合语境的答案。

```python
from langchain_classic.retrievers import ParentDocumentRetriever
from langchain_classic.storage import InMemoryStore
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_community.document_loaders import AsyncHtmlLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
```

> [!note] 两类 store 的分工（p231 原文）
> 该方法使用**两类 store**：
> - **document store**：**保存完整的 parent 文档**（本节用 `InMemoryStore`——**一个通用的内存键值 store，用于存放可序列化的 Python 对象，如字符串、列表、字典**；**特别适合缓存与中间数据存储**）。
> - **vector store**：**保存更小的 chunk 及其对应 embeddings**。
>
> **每个 chunk 都持有对其 parent 文档的引用。**
> 流程：**先把内容切成大的 coarse chunk 用于 synthesis，再把每个 coarse chunk 进一步切成更小的 child chunk 用于 retrieval。**

**Listing 8.3 配置 parent/child splitters 与 retriever（p232）**：

```python
#A Splitter to generate parent coarse chunks from original documents (parsed from web pages)
#B Splitter to generate child granular chunks from parent coarse chunks
#C Vector store collection to host child granular chunks
#D Make sure the collection is empty
#E Document store to host parent coarse chunks
#F Retriever to link parent coarse chunks to child granular chunks
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=3000)   #A
child_splitter = RecursiveCharacterTextSplitter(chunk_size=500)     #B
child_chunks_collection = Chroma(                                   #C
    collection_name="uk_child_chunks",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
child_chunks_collection.reset_collection()                          #D
doc_store = InMemoryStore()                                         #E
parent_doc_retriever = ParentDocumentRetriever(                     #F
    vectorstore=child_chunks_collection,
    docstore=doc_store,
    child_splitter=child_splitter,
    parent_splitter=parent_splitter
)
```

**摄取（p233）**：

```python
#A Loader for destination web page
#B HTML documents of one destination 
#C Transform HTML docs into clean text docs
#D Ingest coarse chunks into document store and granular chunks into vector store
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)              #A
    html_docs = html_loader.load()                              #B
    text_docs = html2text_transformer.transform_documents(html_docs)   #C
    print(f'Ingesting {destination_url}')
    parent_doc_retriever.add_documents(text_docs, ids=None)     #D
```

> [!note] `ParentDocumentRetriever.add_documents()` 一步干两件事
> **它会自动完成 parent 切分 → child 切分 → 建 doc_id 关联 → 分别写入 doc_store 与 vector store。**这是它相对 §8.4.2 手工版 `MultiVectorRetriever` 的最大便利。

```python
list(doc_store.yield_keys())                                   # 验证 coarse chunk 已正确入库
retrieved_docs = parent_doc_retriever.invoke("Cornwall Ranger")
```

**效果对比（p234-235）**：

| 检索方式 | 首条结果 |
|---|---|
| **`ParentDocumentRetriever.invoke("Cornwall Ranger")`** | 返回**富上下文**的大块：含 "Trains from London take about 3 hr 20 min to Plymouth"、"By car"、"Cornwall can be accessed by road via the A30…"、"Get around"、公交通票 **Cornwall All Day ticket**（**2023 年票价：成人 £5、19 岁以下 £4**）等 |
| **`child_chunks_collection.similarity_search("Cornwall Ranger")`** | 返回**短小且缺乏上下文**的一段：只有 "**Cornwall Ranger** ticket allows unlimited train travel in Cornwall and Plymouth for a calendar day. **As of 2023, this costs £14 for adults and £7 for under-16s**." + Eden Project |

> [!note] 结论（p234 原文）
> **用 `ParentDocumentRetriever` 得到的这个结果，作为 LLM 合成的上下文格外有用，因为它在具体信息周围提供了更宽泛的细节。**

##### 8.4.2 Embedding Child Chunks with MultiVectorRetriever（p235-238）

另一种实现同样"child embedding → parent chunk"的方式：**手工用 `MultiVectorRetriever`**。

```python
from langchain_classic.retrievers.multi_vector import MultiVectorRetriever
from langchain_classic.storage import InMemoryByteStore
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_community.document_loaders import AsyncHtmlLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
import uuid
```

> [!note] `InMemoryByteStore` vs `InMemoryStore`（p235 原文）
> **`InMemoryByteStore` 专为存储二进制数据而设计**——**key 是字符串、value 是 bytes**，非常适合 embeddings、模型或文件这类**需要/偏好原始字节存储**的用例。

**Listing 8.4 配置（p236）**：

```python
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=3000)   #A
child_splitter = RecursiveCharacterTextSplitter(chunk_size=500)     #B
child_chunks_collection = Chroma(                                   #C
    collection_name="uk_child_chunks",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
child_chunks_collection.reset_collection()                          #D
doc_byte_store = InMemoryByteStore()                                #E
doc_key = "doc_id"
multi_vector_retriever = MultiVectorRetriever(                      #F
    vectorstore=child_chunks_collection,
    byte_store=doc_byte_store
)
```

> [!warning] 与 `ParentDocumentRetriever` 的关键差别
> **`MultiVectorRetriever` 的构造函数只接收 `vectorstore` 与 `byte_store`，不接收 splitter**——**切分与关联必须你自己手工做**（见 Listing 8.5）。这正是它更灵活也更麻烦的原因。

**Listing 8.5 手工摄取（p237）**：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)                       #A
    html_docs = html_loader.load()                                       #B
    text_docs = html2text_transformer.transform_documents(html_docs)     #C
    coarse_chunks = parent_splitter.split_documents(text_docs)           #D
    coarse_chunks_ids = [str(uuid.uuid4()) for _ in coarse_chunks]
    all_granular_chunks = []
    for i, coarse_chunk in enumerate(coarse_chunks):                     #E
        coarse_chunk_id = coarse_chunks_ids[i]
        granular_chunks = child_splitter.split_documents([coarse_chunk]) #F
        for granular_chunk in granular_chunks:
            granular_chunk.metadata[doc_key] = coarse_chunk_id           #G
        all_granular_chunks.extend(granular_chunks)
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(all_granular_chunks)      #H
    multi_vector_retriever.docstore.mset(
        list(zip(coarse_chunks_ids, coarse_chunks)))                           #I
```

> [!note] 手工版的四个必做步骤（对照前面 #E-#I 注释）
> 1. **#D** 用 parent_splitter 切出 coarse chunk。
> 2. **#F** 对每个 coarse chunk 用 child_splitter 切出 granular chunk。
> 3. **#G 最关键**：**给每个 child chunk 的 `metadata[doc_key]` 写入 parent 的 id**——这是"链接"的物理实现。
> 4. **#H / #I** 分别把 child chunk 写进 vector store、把 parent chunk 写进 doc store（`mset`）。

> [!warning] 性能提示（p236 原文）
> **摄取时会感觉更慢，这是正常的**，因为要管理多个向量表示，**复杂度增加了**。

检索与对照（p238）：`multi_vector_retriever.invoke("Cornwall Ranger")` 得到富上下文大块；直接 `child_chunks_collection.similarity_search("Cornwall Ranger")` 得到短小片段——**与 `ParentDocumentRetriever` 的结论完全一致**。

> [!note] 结论（p238 原文）
> **更宽泛的 parent chunk 为合成提供了更有用的上下文，使它们更适合复杂或细节型查询。**

##### 8.4.3 Embedding Document Summaries（p239-244）

> [!note] 为什么粗粒度 embedding 常常失效（p239 原文）
> **来自 coarse chunk 的 embedding 常常效果不佳，因为它们捕获了太多无关内容。**一个大 chunk 可能包含**填充文本或次要细节，稀释了 embedding 的语义价值**，使其**不够聚焦、不太有用**。

**解法（p239）**：**为 coarse chunk 创建一份摘要，并从摘要生成 embedding**。这些**摘要 embedding 与原始 chunk embedding 一起存储**（图 8.5）。
**因为摘要更简洁、更相关，得到的 embedding 更致密、对检索更有效——减少噪声、提升搜索精度。**

> [!info] 建议复习原书图表：第 239 页 - 图 8.5 Chunk Summary Embedding
> 一句话概括：**一个 coarse chunk 同时用自己的 embedding 与其摘要产生的额外 embedding 建立索引**，从而在回答细节型问题时检索更准。
> 核心结论：**"摘要 embedding"解决的是"大块 embedding 被无关细节稀释"的问题**——用 LLM 先做一次去噪，再 embedding。

**Listing 8.6 注入 summary collection 与 doc store（p241）**：

```python
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=3000)   #A
summaries_collection = Chroma(                                      #B
    collection_name="uk_summaries",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
summaries_collection.reset_collection()                             #C
doc_byte_store = InMemoryByteStore()                                #D
doc_key = "doc_id"
multi_vector_retriever = MultiVectorRetriever(                      #E
    vectorstore=summaries_collection,
    byte_store=doc_byte_store
)
```

**摘要 chain（p241）**：

```python
#A Grab the text content from the document
#B Instantiate a prompt asking to generate summary of the provided text
#C Send the LLM the instantiated prompt 
#D Extract the summary text from the response
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
summarization_chain = (
    {"document": lambda x: x.page_content}                                   #A
    | ChatPromptTemplate.from_template("Summarize the following document:\n\n{document}")  #B
    | llm                                                                    #C
    | StrOutputParser())                                                     #D
```

**Listing 8.7 摄取 coarse chunk 与其摘要（p243）**：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)                       #A
    html_docs = html_loader.load()                                       #B
    text_docs = html2text_transformer.transform_documents(html_docs)     #C
    coarse_chunks = parent_splitter.split_documents(text_docs)           #D
    coarse_chunks_ids = [str(uuid.uuid4()) for _ in coarse_chunks]
    all_summaries = []
    for i, coarse_chunk in enumerate(coarse_chunks):                     #E
        coarse_chunk_id = coarse_chunks_ids[i]
        summary_text = summarization_chain.invoke(coarse_chunk)          #F
        summary_doc = Document(page_content=summary_text, 
                               metadata={doc_key: coarse_chunk_id})      #G
        all_summaries.append(summary_doc)
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(all_summaries)      #H
    multi_vector_retriever.docstore.mset(
        list(zip(coarse_chunks_ids, coarse_chunks)))                     #I
```

> [!note] 与 §8.4.2 的结构完全同构
> **唯一区别是把 "child chunk" 换成了 "summary doc"**——两者都是"**用一个更小/更密的派生表示做检索、用原大块做合成**"。
> 这提示你：**`MultiVectorRetriever` 是一个通用框架，child chunk / summary / hypothetical question 只是三种不同的"派生表示生成器"。**

> [!warning] 成本与速度警告（p243 原文）
> **跑 Listing 8.6 的代码时你会发现处理比用 child embeddings 更慢**——因为**每个 coarse chunk 都要提交给 LLM 做摘要，这是一个计算密集得多的步骤**。
> （对比：child embedding 只是本地切分 + embedding，不需要 LLM 生成。）

```python
retrieved_docs = multi_vector_retriever.invoke("Cornwall travel")
summary_docs_only = summaries_collection.similarity_search("Cornwall Travel")
print(summary_docs_only[0])
```

真实摘要输出（p244）：

> Cornwall is a county located in the southwest of the United Kingdom, known for its distinctive character, warm climate, and beautiful coastline. It is popular among holidaymakers due to its rich Celtic heritage, cultural tourism, and historical connections to arts and mining, which is recognized by UNESCO. **Over 30% of Cornwall is designated as an Area of Outstanding Natural Beauty (AONB).** ...

> [!note] 一致的结论（p244 原文）
> **直接搜索 summary 或 child chunk 取回的是"聚焦但上下文受限"的信息；而 multi-vector 方式取回的是更宽泛的上下文，对合成更有用。**

##### 8.4.4 Embedding Hypothetical Questions（p245-252）

> [!note] 问题陈述（p245 原文）
> 查询向量库时，你的自然语言问题被转成向量，系统计算它（如余弦距离）与已存向量的相似度，取回关联最近的文档。
> **这个方法在"问题与理想答案在语义上相似"时效果很好。但常常出现：问题的措辞与理想答案的表述匹配度不够，导致搜索漏掉相关文档。**

**解法（p245）**：**为每个 chunk 生成它很可能能回答的若干"假设性问题"（hypothetical questions），然后用这些问题的 embedding 来存储该 chunk**（图 8.6）。
这**提高了已存向量与用户 query 对齐的机会**，从而**即使原始文档的 embedding 与问题不是完美匹配，也更可能检索到相关信息**。

> [!info] 建议复习原书图表：第 246 页 - 图 8.6 Hypothetical Question embeddings
> 一句话概括：**一个文档 chunk 同时用自己的 embedding 与"由它能回答的假设性问题"生成的额外 embeddings 建立索引**，从而与用户 query 更准确匹配。
> 核心结论：**这本质上是在做"查询空间 ↔ 文档空间"的对齐**——把文档也投影到"问题的语言风格"上，从而缓解 Q-A 之间的语义不对称。

**Listing 8.8 配置（p248）**：

```python
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=3000)        #A
hypothetical_questions_collection = Chroma(                              #B
    collection_name="uk_hypothetical_questions",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
hypothetical_questions_collection.reset_collection()                     #C
doc_byte_store = InMemoryByteStore()                                     #D
doc_key = "doc_id"
multi_vector_retriever = MultiVectorRetriever(                           #E
    vectorstore=hypothetical_questions_collection,
    byte_store=doc_byte_store
)
```

**结构化输出（p248）——本章首次出现 Pydantic + `with_structured_output`**：

```python
from typing import List
from pydantic import BaseModel, Field

class HypotheticalQuestions(BaseModel):
    """A list of hypotetical questions for given text."""
    questions: List[str] = Field(..., description="List of hypothetical questions for given text")

llm_with_structured_output = ChatOpenAI(
    model="gpt-5-nano", 
    openai_api_key=OPENAI_API_KEY).with_structured_output(HypotheticalQuestions)
```

> [!note] 为什么要用 `with_structured_output`（p248 原文）
> **使用 LLM 的结构化输出，以确保生成的问题以"字符串列表"的形式返回。**
> → 这是 Ch4 那个裸 `to_obj(json.loads(...))` 的**工业级替代**：**由 Pydantic 模型约束 schema，LangChain 负责把 LLM 输出解析成该模型实例**，解析失败会抛错而不是静默返回 `{}`。

> [!warning] 原文拼写错误
> docstring 里的 **"hypotetical"** 应为 "hypothetical"——MEAP 稿笔误。

**Listing 8.9 生成假设性问题的 chain（p249）**：

```python
#A Grab the text content from the document
#B Instantiate a prompt asking to generate 4 hypothetical questions on the provided text
#C Invoke the LLM configured to return an object containing the questions as a typed list of strings
#D Grab the list of questions from the response
hypothetical_questions_chain = (
    {"document_text": lambda x: x.page_content}                          #A
    | ChatPromptTemplate.from_template(                                  #B
        "Generate a list of exactly 4 hypothetical questions that the below text could be used to answer:\n\n{document_text}"
    )
    | llm_with_structured_output                                         #C
    | (lambda x: x.questions)                                            #D
)
```

> [!note] 一个非常值得抄的 LCEL 细节
> 链尾的 `(lambda x: x.questions)` 是**裸 Python 函数直接放进管道**——LCEL 会自动把它包成 Runnable（与 Ch4.7.1 链尾接 `to_obj` 同一套路）。
> 它的作用是**把 Pydantic 对象 `HypotheticalQuestions` 摊平成一个 `List[str]`**，让下游直接拿到问题列表。

**Listing 8.10 摄取（p250）**：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)                            #A
    html_docs = html_loader.load()                                            #B
    text_docs = html2text_transformer.transform_documents(html_docs)          #C
    coarse_chunks = parent_splitter.split_documents(text_docs)                #D
    coarse_chunks_ids = [str(uuid.uuid4()) for _ in coarse_chunks]
    all_hypothetical_questions = []
    for i, coarse_chunk in enumerate(coarse_chunks):                          #E
        coarse_chunk_id = coarse_chunks_ids[i]
        hypothetical_questions = hypothetical_questions_chain.invoke(coarse_chunk)  #F
        hypothetical_questions_docs = [Document(
            page_content=question, metadata={doc_key: coarse_chunk_id})
            for question in hypothetical_questions]                           #G
        all_hypothetical_questions.extend(hypothetical_questions_docs)
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(all_hypothetical_questions)   #H
    multi_vector_retriever.docstore.mset(
        list(zip(coarse_chunks_ids, coarse_chunks)))                          #I
```

**检索与对照（p251-252）**：

```python
retrieved_docs = multi_vector_retriever.invoke("How can you go to Brighton from London?")
```

真实返回（p251）是 Brighton 页面的**富上下文大块**：含 "By plane"、"Brighton can be reached from Gatwick by train in as little as 25 minutes £9.80-£11.90, Jan 2023"、Shoreham Airport 详情、以及 "Get around" 关于 Clock Tower / The Lanes / North Laine / Western Road / Eastern Road / Old Steine 的描述。

```python
hypothetical_question_docs_only = hypothetical_questions_collection.similarity_search(
    "How can you go to Brighton from London?")
```

```python
[Document(metadata={'doc_id': 'af848894-8591-4c28-8295-f3b833ffaa43'},
 page_content='What if someone wanted to travel from Brighton to London quickly?'),
 Document(metadata={'doc_id': '7fa14e56-270c-4461-88ab-9b546afb07b1'},
 page_content='What if someone wants to attend a performance at Glyndebourne Opera House, how can they arrange their visit from Brighton?'),
 Document(metadata={'doc_id': '7fa14e56-270c-4461-88ab-9b546afb07b1'},
 page_content='If a traveler is looking for a day trip from Brighton to France, what options do they have?'),
 Document(metadata={'doc_id': '7fa14e56-270c-4461-88ab-9b546afb07b1'},
 page_content='How might a visitor plan their itinerary to include both Lewes and Worthing in one day from Brighton?')]
```

> [!note] 结论（p252 原文）
> **这一模式与前面的技术一致：使用 hypothetical question embeddings 能让搜索引擎聚焦于 query 背后的具体意图，即使措辞不同也更容易取回相关文档。**
> → 注意：直接搜假设性问题库时**返回的是"问题"而不是"答案"**——所以它必须配合 `MultiVectorRetriever` 回落到 parent chunk，单用是没有意义的。

#### 8.5 Granular Chunk Expansion（p252-257）

> [!note] 问题（p252 原文）
> **把文档切成小 granular chunk 的主要缺点是：虽然对细节问题有效，但常常缺乏生成完整答案所需的上下文。**
> 解法之一：**chunk expansion（块扩展）**。

> [!info] 建议复习原书图表：第 253 页 - 图 8.7 Sentence Expansion
> 一句话概括：**一个 granular chunk 可以通过把它前后相邻 chunk 的内容包含进来而得到增强**，从而提供更多上下文。
> 核心结论（p253 原文）：**存储每个 chunk 的一个"扩展版本"（含紧邻其前与其后的 chunk 内容）于一个独立的 document store；当向量库检索到相关 granular chunk 时，返回的是它所链接的那个"扩展 chunk"，从而为 LLM 提供更丰富的上下文以产出更完整的答案。**

**Listing 8.11 配置（p254）**：

```python
granular_chunk_splitter = RecursiveCharacterTextSplitter(chunk_size=500)   #A
granular_chunks_collection = Chroma(                                       #B
    collection_name="uk_granular_chunks",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
granular_chunks_collection.reset_collection()                              #C
expanded_chunk_store = InMemoryByteStore()                                 #D
doc_key = "doc_id"
multi_vector_retriever = MultiVectorRetriever(                             #E
    vectorstore=granular_chunks_collection,
    byte_store=expanded_chunk_store
)
```

**Listing 8.12 生成并存储扩展 chunk（p255-256）**：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)                       #A
    html_docs = html_loader.load()                                       #B
    text_docs = html2text_transformer.transform_documents(html_docs)     #C
    granular_chunks = granular_chunk_splitter.split_documents(text_docs) #D
    expanded_chunk_store_items = []
    for i, granular_chunk in enumerate(granular_chunks):                 #E
        this_chunk_num = i                                               #F
        previous_chunk_num = i-1                                         #F
        next_chunk_num = i+1                                             #F
        if i==0:                                                         #F
            previous_chunk_num = None
        elif i==(len(granular_chunks)-1):                                #F
            next_chunk_num = None
        expanded_chunk_text = ""                                         #G
        if previous_chunk_num:                                           #G
            expanded_chunk_text += granular_chunks[previous_chunk_num].page_content
            expanded_chunk_text += "\n"
        expanded_chunk_text += granular_chunks[this_chunk_num].page_content  #G
        expanded_chunk_text += "\n"
        if next_chunk_num:                                               #G
            expanded_chunk_text += granular_chunks[next_chunk_num].page_content
            expanded_chunk_text += "\n"
        expanded_chunk_id = str(uuid.uuid4())                            #H
        expanded_chunk_doc = Document(page_content=expanded_chunk_text)  #I
        expanded_chunk_store_item = (expanded_chunk_id, expanded_chunk_doc)
        expanded_chunk_store_items.append(expanded_chunk_store_item)
        granular_chunk.metadata[doc_key] = expanded_chunk_id            #J
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(granular_chunks)   #K
    multi_vector_retriever.docstore.mset(expanded_chunk_store_items)    #L
```

```python
retrieved_docs = multi_vector_retriever.invoke("Cornwall Ranger")
```

> [!warning] 原文代码有两处 bug（显式标注，务必记住）
> 1. **`this_chunk_num = I`** —— 书上写的是**大写字母 `I`，而不是循环变量 `i`**。这会导致 `NameError`（除非别处定义了 `I`）。正确应为 `this_chunk_num = i`。
> 2. **`if previous_chunk_num:` 的假值陷阱** —— 当 `i == 1` 时，`previous_chunk_num = 0`，**`0` 在 Python 里是 falsy**，因此**第 0 个 chunk 的内容永远不会被拼进任何扩展块**。同理 `if next_chunk_num:` 在 `next_chunk_num = 0` 时也会失效（此处不会发生，因为 next 只可能是 `i+1 ≥ 2`）。
> 正确写法应为 **`if previous_chunk_num is not None:`** 与 **`if next_chunk_num is not None:`**。
> 这两处是 MEAP 稿的真实缺陷，实现时一定要修正。

**效果对比（p257）**：

| 检索方式 | 首条结果内容 |
|---|---|
| **`multi_vector_retriever.invoke("Cornwall Ranger")`（扩展版）** | 大得多：含 "Buses only serve designated stops…"、"By train"（CrossCountry Trains / Great Western Railway）、**Cornwall Ranger**（2023 年成人 £14、16 岁以下 £7）、Eden Project、Lost Gardens of Heligan（80 acres / 32 hectares）、National Maritime Museum Falmouth |
| **`granular_chunks_collection.similarity_search("Cornwall Ranger")`（未扩展）** | 较短：只有 Cornwall Ranger 票价 + Eden Project |

> [!note] 结论（p257 原文）
> **更小的 chunk 缺少周边细节，可能无法提供足够上下文来合成完整答案。**
> **Chunk expansion 通过附加更宽泛的上下文，提供了一条提升 granular embedding 有效性的途径。**

#### 8.6 Semi-Structured Content（p258-259）

> [!note] 核心手法（p258 原文）
> 处理**混合了非结构化文本与结构化数据（如表格）**的文档时，**必须分别处理每种类型**。
> **应当把结构化内容（如表格）抽取出来，并为它们的摘要生成 embedding**——**就像你为文本 chunk 所做的那样**（同 §8.4.3 Embedding Document Summaries）。

**存储布局（p258）**：
- **coarse 文本 chunk 与完整表格** → 存进 **document store**。
- **文本摘要与表格摘要的 embeddings** → 存进 **vector store**，用 **`MultiVectorRetriever`** 管理（图 8.8）。

> [!info] 建议复习原书图表：第 259 页 - 图 8.8 Embedding Structured and Unstructured Content
> 一句话概括：**结构化数据（如表格）应像非结构化文本 chunk 一样被"摘要化并 embedding 化"**；粗文本块与完整表格放 document store，两者的摘要 embedding 放 vector store，由 `MultiVectorRetriever` 管理。
> 核心结论：**搜索命中表格摘要的 embedding 时，整个表格（从 document store 中）被取回交给 LLM 合成**——从而提供了生成完整响应所需的上下文。

#### 8.7 Multi-Modal RAG（p259-260）

> [!note] 思路（p259-260 原文）
> 你已经见过 "multi-modal" LLM 这个词——**像 GPT-4V 这样的模型把传统 LLM 扩展到不仅能处理文本，还能处理图像与音频**，这为把 RAG 架构扩展到支持多模态数据打开了大门。
>
> **做法与处理半结构化内容类似：**
> 1. **数据准备阶段**：用**多模态 LLM 为图像生成一份摘要**，就像你为表格做的那样。
> 2. 然后**为图像摘要创建 embedding，并把这些 embedding 链接到存放在 document store 里的原始图像**（图 8.9）。
> 3. **检索阶段**：**若摘要 embedding 与用户 query 匹配，`MultiVectorRetriever` 就返回原始图像**——就像它为半结构化文本返回表格一样。**图像随后连同其摘要一起交给多模态 LLM**，为生成响应提供丰富上下文。

> [!info] 建议复习原书图表：第 260 页 - 图 8.9 Multi-Modal RAG Workflow
> 一句话概括：**1) Data Ingestion**——用多模态 LLM 生成图像摘要 → 摘要 embedding 入向量库、原始图像留在 document store；**2) Retrieval**——摘要 embedding 命中则 `MultiVectorRetriever` 返回原始图像并喂给 LLM 做合成。
> 核心结论：**多模态 RAG 与半结构化 RAG 是同一个 MultiVector 套路**——**"摘要做检索、原件做合成"**，唯一差别是原件是表格还是图像。

> [!warning] 范围声明（p260 NOTE，原文明确）
> **本书不详细覆盖 multi-modal RAG**，因为它是**超出本书既定范围、需要深入解释的高级主题**。但**以你目前所学，应当已经有基础自行探索**。
> 推荐阅读：Sebastian Raschka 的文章 **"Understanding Multimodal LMMs"**（<https://magazine.sebastianraschka.com/p/understanding-multimodal-llms>）。

#### 8.8 Summary（p261-262）

- **基础 RAG 实现常常产出低质量结果，不适合真实应用。**
- 可以通过这些技术提升答案质量：**高级索引、多查询生成、查询转换、面向特定内容的查询、检索后处理（如结果重排序）、以及 ensemble 方法**。
- **高级索引可包括：精炼的文档切分策略、为 coarse chunk 建立多个 embedding、为 granular chunk 扩展上下文。**
- **切分策略要按内容类型选：按大小（段落 / 句子 / 词 / 字符）或按结构（章 / 节）。**
- **HTML 或 Markdown 这类结构化格式，受益于"按文档层次"切分。**
- **对 coarse chunk，可用由 child chunk、摘要、或关于内容的假设性问题生成的多个 embedding 来提升检索准确率。**
- **用 `ParentDocumentRetriever` 来 embedding child chunk；用 `MultiVectorRetriever` 来 embedding chunk 摘要、假设性问题或 child chunk。**（这是两个 retriever 的分工，务必记住）
- **由于很难预判哪种 multi-vector 检索技术表现最好，应当逐一实验并比较结果以找到最优方案。**
- **对 granular chunk，通过包含相邻 chunk 来扩展检索上下文，获得更完整的上下文。**
- **对半结构化内容（含表格的文本）或多模态内容（图像、音频），使用专门的索引技术以获得最优结果。**

> [!question] 自测（Ch8）
> 1. 表 8.1 六个问题→方案对照，能默下来吗？
> 2. 四种 splitting 策略的优缺点与对应 LangChain 类？
> 3. 本章 granular vs coarse 的两组参数分别是什么？
> 4. MultiVectorRetriever 的"两层 chunk 结构"：synthesis chunk 与 retrieval chunk 各自职责？
> 5. `ParentDocumentRetriever` 与 `MultiVectorRetriever` 的分工差异？前者省了哪几步手工活？
> 6. child chunk / summary / hypothetical question 三种派生表示的共性是什么？
> 7. `InMemoryStore` 与 `InMemoryByteStore` 的区别？
> 8. Listing 8.12 的两个 bug 是什么？
> 9. 为什么 summary embedding 比 coarse chunk embedding 更有效？
> 10. 半结构化/多模态 RAG 与 MultiVectorRetriever 的关系？

### 第 9 章 Question transformations（p262）

> [!abstract] 本章主线
> 前两章（8 高级索引、9 问题转换）解决的是**"数据侧"**与**"问题侧"**。第 8 章改 chunk，第 9 章**改问题本身**——因为低质量答案的根源往往**不是向量库里没有相关内容，而是用户问题本身写得不好**（表述含糊、过于复杂、隐含多个子问题）。本章给出 5 类"问题转换"技术：**重写（Rewrite-Retrieve-Read）、多查询拆分、step-back 抽象化、HyDE 假设文档、单/多步分解**。

**This chapter covers（p262）**
- 用 **"Rewrite-Retrieve-Read"** 重写用户问题，使其 embedding 与目标 chunk 更对齐。
- 用 **step-back 查询** 检索更高层级的上下文。
- 生成 **假设性文档（hypothetical documents）** 让问题与 embedding 对齐。
- 把复杂查询 **分解（decompose）** 成单步或多步序列。

#### 9.1 Rewrite-Retrieve-Read（p262）

> [!note] 核心考点：动机
> 你可能花了很多时间准备 RAG 数据（收集文档 → 切块 → 生成 embedding），**结果向量库返回的仍然很差**。此时问题常常不在数据，而在**问题本身**：表述拙劣、不清楚、或过于复杂。**表述不清的问题会同时让向量库和 LLM 困惑**。

- 论文出处：Xinbei Ma et al., **"Query Rewriting for Retrieval-Augmented Large Language Models"**（arXiv 2305.14283）。

> [!info] 建议复习原书图表：第 263 页 - 图 9-1
> **核心结论：**标准 RAG 是 **Retrieve-and-Read** 两步；Rewrite-Retrieve-Read 在检索前插入一个 **Rewrite 步**（rewriter 通常就是 LLM），把原始问题改写成更适合检索的形式。**"重写用于检索、原文用于合成"** 是本章反复出现的母题。

- 标准流程：retriever 直接处理原始问题 → 结果交给 LLM 合成。
- 改进流程：**Rewrite → Retrieve → Read**，重写的查询进向量库，**原始问题仍留在最终 prompt 里**。

**作者实践经验（p264）**：我通常**只为向量库生成定制化的检索查询，而在 RAG prompt 中保留原始问题**。这样既优化了语义检索，又保留原始措辞供 LLM 合成答案。

> [!info] 建议复习原书图表：第 264 页 - 图 9-2
> **核心结论：**图 9.2 是图 5.2 RAG 图的修订版——**检索分支走 rewritten query，合成分支走 original question**，两条路径分离。

**重写 prompt（改编自 LangChain Hub 的流行 prompt）：**

```text
Revise the original question to make it more refined and precise for search
on Chroma DB, allowing for a more accurate and insightful response.
Original question: {user_question}
Revised Chroma DB query:
```

**环境搭建（p265，ch09）**

```bash
C:\Github\building-llm-applications\ch09>python -m venv env_ch09
C:\Github\building-llm-applications\ch09>env_ch09\Scripts\activate
(env_ch09) C:\Github\building-llm-applications\ch09>pip install -r requirements.txt
(env_ch09) C:\Github\building-llm-applications\ch09>jupyter notebook
```
新建 notebook：`09-question_transformations.ipynb`。重新从 Wikivoyage 导入 21 个英国旅游目的地。

**Listing 9.1 按 HTML 小节切分并入库（p266-267）**

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_text_splitters import HTMLSectionSplitter
from langchain_community.document_loaders import AsyncHtmlLoader
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
uk_granular_collection = Chroma(
    collection_name="uk_granular",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
uk_granular_collection.reset_collection()  #A
uk_destinations = [
    "Cornwall", "North_Cornwall", "South_Cornwall", "West_Cornwall",
    "Tintagel", "Bodmin", "Wadebridge", "Penzance", "Newquay",
    "St_Ives", "Port_Isaac", "Looe", "Polperro", "Porthleven",
    "East_Sussex", "Brighton", "Battle", "Hastings_(England)",
    "Rye_(England)", "Seaford", "Ashdown_Forest"
]
wikivoyage_root_url = "https://en.wikivoyage.org/wiki"
uk_destination_urls = [f'{wikivoyage_root_url}/{d}' for d in uk_destinations]
headers_to_split_on = [("h1", "Header 1"),("h2", "Header 2")]
html_section_splitter = HTMLSectionSplitter(
    headers_to_split_on=headers_to_split_on)
def split_docs_into_granular_chunks(docs):
    all_chunks = []
    for doc in docs:
        html_string = doc.page_content  #B
        temp_chunks = html_section_splitter.split_text(html_string)  #C
        h2_temp_chunks = [chunk for chunk in
                          temp_chunks if "Header 2"
                          in chunk.metadata]  #D
        all_chunks.extend(h2_temp_chunks)
        return all_chunks
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)  #E
    docs =  html_loader.load()  #F
    for doc in docs:
        print(doc.metadata)
    granular_chunks = split_docs_into_granular_chunks(docs)
    uk_granular_collection.add_documents(documents=granular_chunks)
```
> `#A` 若已存在则重置；`#B` 取出 HTML 文本；`#C` 每个 chunk 是一个 H1 或 H2 小节；`#D` **只保留 H2 小节**；`#E` 单个目的地的 loader；`#F` 该目的地的文档。

> [!warning] 原文瑕疵
> Listing 9.1 中 `return all_chunks` 的缩进在书中被放在 `for doc in docs:` 循环**内部**（与 `all_chunks.extend(...)` 平齐），这样只会返回第一个 doc 的 chunk。按语义应为**函数体最后一行（与 for 平齐）**。

##### 9.1.1 用原始用户问题检索（p267）

```python
user_question = "Tell me some fun things I can enjoy in Cornwall"
initial_results = uk_granular_collection.similarity_search(
    query=user_question, k=4)
for doc in initial_results:
    print(doc)
```
- 返回 4 个 chunk，metadata 形如 `{'Header 2': 'Do'}`。
- 结论（p269）：**"提供了一些信息，但看起来有些局限（somehow limited）"**——很可能是问题措辞方式导致的。

##### 9.1.2 搭建 query rewriter chain（p269）

```python
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
llm = ChatOpenAI(model="gpt-4o-mini", openai_api_key=OPENAI_API_KEY)
rewriter_prompt_template = """
Generate search query for the Chroma DB vector store
from a user question, allowing for a more accurate
response through semantic search.
Just return the revised Chroma DB query, with quotes around it.
User question: {user_question}
Revised Chroma DB query:
"""
rewriter_prompt = ChatPromptTemplate.from_template(rewriter_prompt_template)
rewriter_chain = rewriter_prompt | llm | StrOutputParser()
```

> [!warning] 原文瑕疵（模型名不一致）
> 本章多处 listing 混用 `gpt-4o-mini`、`gpt-5-nano`、`gpt-5`。此处为 `gpt-4o-mini`，9.3.1 为 `gpt-5`，10.x 又多为 `gpt-5-nano`。**MEAP 书稿未统一**，复习时按"该技术对模型能力的要求"理解，不要死记模型名。

##### 9.1.3 用重写后的查询检索（p270）

```python
user_question = "Tell me some fun things I can do in Cornwall"
search_query = rewriter_chain.invoke({"user_question": user_question})
print(search_query)
# "fun activities to do in Cornwall"
improved_results = uk_granular_collection.similarity_search(
    query=search_query, k=3)
```
- 重写结果：`"fun activities to do in Cornwall"`（**注意带引号**，因为 prompt 要求 `with quotes around it`）。
- 效果（p272）：**k=3 反而比原来 k=4 返回的内容更多样**——检索命中率提升后不需要靠调大 k 补救。

##### 9.1.4 组合成完整 RAG chain（p272）

**Listing 9.2 带查询重写的完整 RAG chain（p273）**

```python
#A The context is returned by the retriever after feeding to it the rewritten query
#B This is the original user question
from langchain_core.runnables import RunnablePassthrough
retriever = uk_granular_collection.as_retriever()
rag_prompt_template = """
Given a question and some context, answer the question.
If you do not know the answer, just say I do not know.
Context: {context}
Question: {question}
"""
rag_prompt = ChatPromptTemplate.from_template(rag_prompt_template)
rewrite_retrieve_read_rag_chain = (
    {
        "context": {"user_question": RunnablePassthrough()}
                   | rewriter_chain | retriever,  #A
        "question": RunnablePassthrough(),  #B
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)
user_question = "Tell me some fun things I can do in Cornwall"
answer = rewrite_retrieve_read_rag_chain.invoke(user_question)
print(answer)
```

> [!tip] 记忆要点（LCEL 范式）
> `RunnableParallel` 字典里两个分支：**context 分支**走 `{"user_question": RunnablePassthrough()} | rewriter_chain | retriever`（**问题被改写**）；**question 分支**走 `RunnablePassthrough()`（**问题原样透传**）。这是全章 4 个 chain（rewrite / step-back / HyDE / RRF）共用的骨架，只需换掉中间的转换器。

示例输出（p274，Cornwall 好玩活动 8 条）：冲浪（Newquay，英国冲浪之都，多数海滩有装备租赁与冲浪学校）、South West Coast Path 徒步、Camel Trail 18 英里骑行、康沃尔电影节（每年 11 月在 Newquay 一带）、Helford River 渡轮与酒吧、St Piran's Day / Furry Dance 等地方节庆、Camel Creek Adventure Park、Royal Cornwall Show（6 月农展）。

#### 9.2 Generating Multiple Queries（p274）

> [!note] 核心考点：与"重写"的分工
> Rewrite-Retrieve-Read **假设原问题表述拙劣**。但如果原问题**表述良好却隐含多个子问题**，把它重写成"一条更好的单一查询"就无效了——此时应当让 LLM 把它拆成**多条显式问题**，各自独立检索，再合成。

> [!info] 建议复习原书图表：第 275 页 - 图 9-3
> **核心结论：**"一问多变体"的本质是**用多个视角克服基于距离的相似度检索的局限性**——单条查询在 embedding 空间里可能落在空白处，多条查询能覆盖更大区域。

**示例（p275-276）：**提示 ChatGPT「Reformulate the following question into multiple explicit questions…：Is LA warmer than Miami in April?」，得到 5 条：
1. What is the average temperature in Los Angeles during April?
2. What is the average temperature in Miami during April?
3. Can you compare the April temperatures in Los Angeles and Miami and determine which one tends to be warmer?
4. Is there a notable difference in temperature between Los Angeles and Miami in April?
5. Could you provide insights into how the temperatures in Los Angeles and Miami compare specifically in the month of April?

##### 9.2.1 搭建多查询生成 chain（p276）

**QUERY_PROMPT（改编自 LangChain 示例，p271 版本，用 `PromptTemplate`）：**

```python
QUERY_PROMPT = PromptTemplate(
    input_variables=["question"],
    template="""You are an AI language model assistant. Your task is to generate five
    different versions of the given user question to retrieve relevant documents
    from a vector database. By generating multiple perspectives on the user
    question, your goal is to help
    the user overcome some of the limitations of the distance-based similarity search.
    Provide these alternative questions separated by newlines.
    Original question: {question}""",
)
```

**notebook 中的 `ChatPromptTemplate` 版本（p276-277）：**

```python
from langchain_classic.retrievers.multi_query import MultiQueryRetriever
from langchain_core.prompts import ChatPromptTemplate
from typing import List
from langchain_core.output_parsers import BaseOutputParser
from pydantic import BaseModel, Field
multi_query_gen_prompt_template = """
You are an AI language model assistant. Your task
is to generate five different versions of the given
user question to retrieve relevant documents from a vector
database. By generating multiple perspectives on the user
question, your goal is to help the user overcome some of
the limitations of the distance-based similarity search.
Provide these alternative questions separated by newlines.
Original question: {question}
"""
multi_query_gen_prompt = ChatPromptTemplate.from_template(
    multi_query_gen_prompt_template)
class LineListOutputParser(BaseOutputParser[List[str]]):
    """Parse out a question from each output line."""
    def parse(self, text: str) -> List[str]:
        lines = text.strip().split("\n")
        return list(filter(None, lines))
questions_parser = LineListOutputParser()
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
multi_query_gen_chain = multi_query_gen_prompt | llm | questions_parser
```

> [!note] 为什么不用 `StrOutputParser`？
> LLM 会产出**5 个问题、换行分隔**，需要解析成 `List[str]` 才能逐条独立处理。因此自定义 `LineListOutputParser(BaseOutputParser[List[str]])`：`strip().split("\n")` 再 `filter(None, ...)` 去掉空行。

运行效果（p278）：

```python
user_question = "Tell me some fun things I can do in Cornwall."
multiple_queries = multi_query_gen_chain.invoke(user_question)
# ['What are some enjoyable activities to explore in Cornwall?  ',
#  'Can you suggest interesting attractions or events in Cornwall for a fun experience?  ',
#  'What are the top leisure activities to try out while visiting Cornwall?  ',
#  'What fun experiences or adventures does Cornwall have to offer?  ',
#  'Could you recommend some entertaining things to do while in Cornwall?']
```

##### 9.2.2 自定义 Multi-Query Retriever（p278）

```python
# A this is the key for the parsed output
basic_retriever = uk_granular_collection.as_retriever()
multi_query_retriever = MultiQueryRetriever(
    retriever=basic_retriever, llm_chain=multi_query_gen_chain,
    parser_key="lines"  #A
)
user_question = "Tell me some fun things I can do in Cornwall"
retrieved_docs = multi_query_retriever.invoke(user_question)
```
- `parser_key="lines"` 是**解析结果对应的 key**（与自定义 parser 输出配合）。
- 返回的 `retrieved_docs` 是**去重后的合集**（示例中出现 `Header 2` 为 `Do` / `Festivals` / `Contents` / `See` 的多个 chunk）。

> [!warning] 注意点
> `MultiQueryRetriever` 会把**多条查询的结果合并去重**，但**不保证顺序/排序**——这正是第 10 章用 **RRF（Reciprocal Rank Fusion）** 接管排序的动机。

##### 9.2.3 标准 MultiQueryRetriever（p278）

```python
std_multi_query_retriever = MultiQueryRetriever.from_llm(
    retriever=basic_retriever, llm=llm
)
user_question = " Tell me some fun things I can do in Cornwall"
retrieved_docs = std_multi_query_retriever.invoke(user_question)
```
- `from_llm()` 会**自动生成默认的多查询 prompt**，适合简单场景；自定义版本可完全控制 prompt 与解析。

#### 9.3 Step-Back Question（p279）

> [!note] 核心考点：动机与两条解法
> 当文档被切成**很细的 chunk** 时，把一个**高度细节化的问题**直接丢进向量库，检索到的信息会**过于聚焦、丢失更广的上下文**，限制 LLM 生成完整答案。两条解法：
> 1. **改 chunk**（§7.4）：建两套 chunk——**coarse chunk 用于合成，fine-grained chunk 用于细节检索**。
> 2. **改问题**（本节）：**step-back question**——先生成一条更抽象的问题，用两条问题各检索一遍，把**细节上下文 + 抽象上下文**一起喂给 LLM。

> [!info] 建议复习原书图表：第 281 页 - 图 9-4
> **核心结论：**详细问题 Q_D → 详细上下文 C_D；由 Q_D 生成抽象问题 Q_A → 抽象上下文 C_A；最终 prompt = **Q_D + C_D + C_A**。**注意：合成时用的是 Q_D（原问题），不是 Q_A。**

- 论文出处：Huaixiu Steven Zheng et al., **"Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models"**（arXiv 2310.06117）。

**step-back prompt（p282）：**

```text
Generate a less specific question (aka Step-back question) for the following
detailed question, so that a wider context can be retrieved.
Detailed question: {detailed_question}
Step-back question:
```

示例（p282）：详细问题 "Can you give me some tips for a trip to Brighton?" → step-back 问题 **"What should I know before visiting a popular coastal town?"**

##### 9.3.1 搭建 step-back chain（p282）

```python
llm = ChatOpenAI(model="gpt-5", openai_api_key=OPENAI_API_KEY)
step_back_prompt_template = """
Generate a less specific question (aka Step-back question)
for the following detailed question, so that a wider context
can be retrieved.
Detailed question: {detailed_question}
Step-back question:
"""
step_back_prompt = ChatPromptTemplate.from_template(step_back_prompt_template)
step_back_question_gen_chain = step_back_prompt | llm | StrOutputParser()
user_question = "Can you give me some tips for a trip to Brighton?"
step_back_question = step_back_question_gen_chain.invoke(user_question)
# 'What are some general tips for planning a successful trip to a coastal city?'
```

> [!warning] 原文瑕疵（p282 NOTE）
> 原文写「I've chosen to use **4o-mini** over gpt-4o and gpt-4o-mini」，**"4o-mini" 与 "gpt-4o-mini" 自相矛盾**（且代码里实际用的是 `gpt-5`）。原意应是"选用某个较便宜/较小的模型，因为它生成的查询更抽象且与上下文相关"。**此处以代码为准，笔记如实标注矛盾。**

##### 9.3.2 集成进 RAG chain（p283）

**Listing 9.3 把 step-back 生成集成进 RAG（p284）**

```python
#A The context is returned by the retriever after feeding to it the step-back question
#B This is the original user question
retriever = uk_granular_collection.as_retriever()
rag_prompt_template = """
Given a question and some context, answer the question.
If you do not know the answer, just say I do not know.
Context: {context}
Question: {question}
"""
rag_prompt = ChatPromptTemplate.from_template(rag_prompt_template)
step_back_question_rag_chain = (
    {
        "context": {"detailed_question": RunnablePassthrough()}
                   | step_back_question_gen_chain | retriever,  #A
        "question": RunnablePassthrough(),  #B
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)
user_question = "Can you give me some tips for a trip to Brighton?"
answer = step_back_question_rag_chain.invoke(user_question)
print(answer)
```

> [!note] 与 9.1.4 的差异（易错）
> step-back 版本里 context 分支**只用 step-back 问题检索**（原问题只用于合成），而 rewrite 版本也是同理。**两者结构完全一样，只换中间那个 chain**。真正"两条上下文都检索"的做法需要 `RunnableParallel` 内部再并行两个 retriever——**书中 Listing 9.3 并没有实现这一步**，复习时注意这个"图文不完全一致"的地方。

示例输出（p285，Brighton 提示 9 条）：West Street 午夜后注意夜店人群、注意交通、保管贵重物品、海滩 5 月底至 9 月初有救生员巡逻并注意标识牌、海上紧急拨 999 找 Coastguard、探索 The Lanes 与 North Laine 文化区等。

#### 9.4 Hypothetical Document Embeddings (HyDE)（p285）

> [!note] 核心考点：HyDE vs 假设性问题（§8.4.4）
> | 技术 | 改动对象 | 做法 | 检索时用 |
> |---|---|---|---|
> | **假设性问题 embedding**（§8.4.4） | **改索引**：给每个 chunk 额外加"该 chunk 能回答的问题"的 embedding | 入库期用 LLM 为 chunk 生成问题 | 用户的原始问题 |
> | **HyDE**（本节） | **不改索引**：chunk embedding 保持原样 | 运行期用 LLM 依问题生成**假设性文档** | 生成的**假设性文档** |
>
> 两者都追求同一目标：**让"查询的 embedding"与"文档 chunk 的 embedding"在语义上更接近**。

> [!info] 建议复习原书图表：第 286 页 - 图 9-5
> **核心结论：**不去查原始问题，而是让 LLM 先"编"一段能回答该问题的文档，用**这段文档的 embedding** 去检索。因为**假设性文档在语义上更接近真实 chunk 文本**（都是陈述句、都是"文档语气"），所以命中率更高。

- 论文出处：Luyu Gao et al., **"Precise Zero-Shot Dense Retrieval without Relevance Labels"**（arXiv 2212.10496v1）。

##### 9.4.1 为问题生成假设性文档（p286）

```python
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
hyde_prompt_template = """
Write one sentence that could answer the provided question.
Do not add anything else.
Question: {question}
Sentence:
"""
hyde_prompt = ChatPromptTemplate.from_template(hyde_prompt_template)
hyde_chain = hyde_prompt | llm | StrOutputParser()
user_question = "What are the best beaches in Cornwall?"
hypotetical_document = hyde_chain.invoke(user_question)
# Some of the best beaches in Cornwall include Fistral Beach, Porthcurno Beach, and St Ives Bay.
```

> [!warning] 原文瑕疵
> 变量名 `hypotetical_document`（p282 代码）与 Listing 9.4 注释中的 `hypotetical document` 均**拼写错误**（正确为 `hypothetical`）。第 8 章同样有 `hypotetical` 拼法。

> [!tip] prompt 设计要点
> `"Write one sentence"` + `"Do not add anything else"`——**强制极简输出**，避免 LLM 生成的解释性废话污染 embedding。

##### 9.4.2 集成 HyDE 进 RAG chain（p287）

**Listing 9.4 把 HyDE chain 集成进 RAG（p288）**

```python
#A The context is returned by the retriver after feeding to it the hypotetical document
#B This is the original user question
retriever = uk_granular_collection.as_retriever()
rag_prompt_template = """
Given a question and some context, answer the question.
Only use the provided context to answer the question.
If you do not know the answer, just say I do not know.
Context: {context}
Question: {question}
"""
rag_prompt = ChatPromptTemplate.from_template(rag_prompt_template)
hyde_rag_chain = (
    {
        "context": {"question": RunnablePassthrough()}
                   | hyde_chain | retriever,  #A
        "question": RunnablePassthrough(),  #B
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)
user_question = "What are the best beaches in Cornwall?"
answer = hyde_rag_chain.invoke(user_question)
print(answer)
```
输出（p289）：Bude、Polzeath、Watergate Bay、Perranporth、Porthtowan、Fistral Beach、Newquay、St Agnes、St Ives、Falmouth 的 Gyllyngvase beach、Praa Sands；Newquay 内还有 Crantock、Great Western、Harbour、Holywell Bay、Lusty Glaze、Porth Joke、Porth、Tolcarne、Towan、Whipsiderry 等。

#### 9.5 Single-Step and Multi-Step Decomposition（p289）

> [!note] 核心考点：两种分解的判据
> | 类型 | 适用条件 | 执行方式 | 对应章节 |
> |---|---|---|---|
> | **Single-step decomposition**（单步分解） | 原问题隐含的多个子问题**相互独立** | 各子问题**独立/并行**执行 | §9.2 多查询 |
> | **Multi-step decomposition**（多步分解） | 子问题**相互依赖**，后一步需要前一步的答案作参数 | **串行**，逐步把上一答案填入下一问题 | §9.5 |

**依赖型示例（p289）：**「What is the average August temperature at the most popular sandy beach in Cornwall?」——必须先知道"最受欢迎的沙滩是哪個"，才能查它的 8 月气温，最后再求平均。**数据源里有细粒度数据（granular data），但没有聚合数据（aggregate data）**。

> [!info] 建议复习原书图表：第 290 页 - 图 9-6
> **核心结论：**原问题 → LLM 生成一串**带参数占位符的问题序列** → 逐个在向量库/数据库上执行，**用上一步答案填下一步参数** → 全部答完后由 LLM 合成最终答案。**这是"参数化链式查询"，不是并行查询。**

**分解 prompt 模板（p291）：**

```text
Break down the following question into multiple dependent steps that I can
execute on a vector store or other data sources (e.g., databases) to obtain the
final answer. Assume you have granular data in your data sources, but not
aggregate data. Each subsequent question can take a parameter from the result of
the previous step.
For each step, include the question and the corresponding parameter that will be
filled with the previous answer. Provide the sequence of questions in JSON format
as a list, where each step includes:
- Question: The text of the question.
- Parameter: The parameter to be filled with the previous answer.
----
Original question: {user_question}
Multiple dependent questions:
```

**LLM 产出的 JSON 序列示例（p291）：**

```json
[
  {
    "Question": "What is the most popular sandy beach in Cornwall?",
    "Parameter": "None (initial query to the full data source)"
  },
  {
    "Question": "What are the recorded daily temperatures in August for [Beach Name]?",
    "Parameter": "Beach Name from the previous answer"
  },
  {
    "Question": "What is the average temperature from the following list of daily temperatures: [Daily Temperatures]?",
    "Parameter": "Daily Temperatures from the previous answer"
  }
]
```

> [!note] p292 NOTE（原文明确）
> 若用 **SQL 数据库**，这类聚合可以用原生 `AVG` 一步搞定；书中只是**用它来讲概念，不是最优实现**。
> **LangChain 没有专门的 multi-step 分解类**；可参考 **LlamaIndex 的 `MultiStepQueryEngine`**。
> 完整实现依赖后两章技术：**把自然语言问题路由到正确的内容存储**、**为 SQL 等存储生成查询**（→ 第 10 章）。

#### 9.6 Summary（p292）

- **LLM 答案质量取决于问题是否结构良好**：含糊或复杂的问题会误导向量库和 LLM，导致结果变差。
- **表述拙劣的问题** → 检索与答案都不准，因此**清晰简洁的问题至关重要**。
- **"Rewrite-Retrieve-Read"** 通过精炼原问题改善答案：检索到更好的上下文，从而提升 LLM 回答。
- **把问题拆成显式子问题**分别执行，检索效果更好；**`MultiQueryRetriever`** 可以把这些答案合成一个完整回复。
- **过于细节化的查询**会返回过于具体的结果，**丢失完整答案所需的宏观上下文**。
- 对策二选一：**coarse chunk 做合成 + fine-grained chunk 做细节**，或**用 step-back question 拓宽查询**以捕获高层上下文。
- **HyDE 生成假设性文档**，在不改动 chunk embedding 的前提下检索到语义对齐的内容。
- **独立子问题分解** → 各自检索后合成。
- **相互依赖的查询** → 生成**参数化问题序列**，每步依赖上一步答案，系统化地解决依赖并得到最终答案。

> [!question] 自测（Ch9）
> 1. 低质量答案的根源判断：什么时候该改 chunk，什么时候该改问题？
> 2. Rewrite-Retrieve-Read 三步各自做什么？为什么最终 prompt 里要保留原始问题？
> 3. Listing 9.2 的两个分支（`context` / `question`）分别传什么？
> 4. `LineListOutputParser` 为什么必须自定义，而不用 `StrOutputParser`？
> 5. 自定义 `MultiQueryRetriever` 与 `from_llm()` 的差别？`parser_key="lines"` 是什么？
> 6. step-back 与 HyDE 都"改问题"，但改动方向相反吗？各自的语义对齐原理？
> 7. HyDE 与 §8.4.4 假设性问题 embedding：谁改索引、谁改查询？
> 8. single-step 与 multi-step decomposition 的判据是什么？各举一例。
> 9. 多步分解的 JSON 序列里 `Parameter` 字段的作用？
> 10. 本章 4 个 RAG chain（9.2 / 9.3 / 9.4 / 10.16）的 LCEL 骨架有什么共同点？

### 第 10 章 Query generation, routing and retrieval post-processing（p293）

> [!abstract] 本章主线
> 第 8 章优化**索引**，第 9 章优化**问题**。本章再补三项高级 RAG 技术：**① 按内容存储的类型生成对应的查询**（元数据查询、SQL、SPARQL/Cypher）；**② 用路由（routing）把问题分派到正确的内容存储**；**③ 检索后处理**（过滤 + RRF 重排），把最相关的内容送去合成。

**This chapter covers（p293）**
- 直接从用户问题生成**元数据查询**。
- 把用户问题转换成**特定数据库的查询**（如 SQL、SPARQL）。
- 基于**意图**把问题路由到合适的处理器。
- 用 **Reciprocal Rank Fusion (RRF)** 提升结果相关性。

#### 10.1 Content Database Query Generation（p294）

> [!note] 核心考点：LLM 应用里常见的四类内容存储与检索方式
> | 存储类型 | 数据形态 | 检索方式 | LLM 的作用 |
> |---|---|---|---|
> | **Vector Store / Vector DB** | 文档 chunk + embedding | **dense retrieval**（稠密检索）：按向量距离算相似度；也可 **sparse retrieval**（稀疏/词汇检索）：倒排索引 + BM25 / TF-IDF | 生成 embedding；问题改写 |
> | **Relational (SQL) DB** | 表 + 结构化事实 | **SQL** | **text-to-SQL**：把自然语言翻译成 SQL |
> | **Document / Key-Value / Object DB** | JSON / BSON 文档或对象 | JSON 形式查询 | 因 LLM 在 JSON 上训练充分，可准确把问题转成符合 schema 的 JSON 查询 |
> | **Knowledge Graph DB** | 节点=实体，边=关系 | **SPARQL**（RDF）或 **Cypher**（Neo4j） | 从非结构化文本抽取实体关系建图；生成图查询；把结果翻译成自然语言 |

**稠密检索 vs 稀疏检索（p294，务必区分）**

| 维度 | Dense retrieval（稠密） | Sparse retrieval（稀疏 / lexical） |
|---|---|---|
| 索引期 | 每个 chunk 计算 **embedding**（数百至数千维的紧凑向量） | 每个 chunk **分词**，建**倒排索引**（token → 出现该 token 的 chunk 列表） |
| 查询期 | 问题也向量化，按**向量距离**排序 | 问题同样分词，逐 token 匹配倒排索引，再用 **BM25 / TF-IDF** 打分 |
| 分词差异 | — | **与 LLM 的分词不同**，它是为检索优化而非语言建模优化的 |
| 优势 | 语义相似、同义改写 | **精确、关键词驱动**；支持布尔逻辑（must / must not）；**可解释性强**（能直接对应到命中的词） |

> [!warning] 易错点
> "稀疏检索"**不要求必须有向量数据库**——虽然很多向量库也顺带支持它。倒排索引 + BM25 是传统搜索技术。

- **Relational DB 补充（p294）**：text-to-SQL 正变得流行，因为它让**非技术用户也能访问数据库**。
- **文档数据库补充（p294）**：许多文档数据库在加入 **vector 字段 + 向量检索**能力后，**重新把自己定位成"向量数据库"**。

**Knowledge Graph DB（p295）**
- 最初由 Facebook、LinkedIn 等公司用于推断社交网络关系。
- LLM 可把非结构化文本转成结构化知识图谱（**Knowledge Graph Enhanced RAG**），相比向量库是**更紧凑、更结构化**的表示。
- 存进图库后可用 **SPARQL / Cypher** 查询，支持**超越简单相似度搜索的复杂推理与推断**——这就是 [[GraphRAG]] 的基础。
- 本章会讲：LLM 如何**从原始文本建图**、**生成 SPARQL/Cypher**、**把查询结果转回自然语言**。

#### 10.2 Self-Querying (Metadata Query Enrichment)（p295）

> [!note] 核心考点：给 chunk 加关键词的三种途径
> 向量库通常按 embedding 做 dense search，但也可以用关键词索引，方式有三：
> 1. **显式元数据标签（Explicit Metadata Tags）**：手工或由用户输入附加，例如 timestamp、filename/URL、topic、keywords。
> 2. **算法抽取关键词**：用 **TF-IDF** 或其扩展 **BM25**，按词频与重要性为 chunk 挑关键词。
> 3. **LLM 建议关键词**：入库时让 LLM 为每个 chunk 生成标签关键词。
>
> 有了关键词后，就可以**先用关键词（稀疏）过滤出一个子集，再在子集上做语义（稠密）搜索**。

**self-querying / self-metadata querying（p295）**：从用户问题**自动推断**相关元数据，生成一条**"带元数据过滤器的增强查询"**。

> [!info] 建议复习原书图表：第 296 页 - 图 10-1
> **核心结论：**原始问题 → 一条**同时含 metadata filter 与 semantic component** 的增强查询 → 在向量库上**先按元数据过滤器筛 chunk，再在筛后集合上做语义搜索**（dense + sparse 组合）。**顺序是先过滤后语义，不能颠倒。**

本章实现路线：**入库阶段**给每个 chunk 打元数据关键词 → **问答阶段**用两种方法生成 self-metadata 查询：① 内置 `SelfQueryRetriever`；② LLM function calling。

##### 10.2.1 Ingestion: Metadata Enrichment（p297）

**INITIALIZE THE ENVIRONMENT（p297）**

```bash
C:\Github\building-llm-applications\ch10>python -m venv env_ch10
c:\GitHub\building-llm-applications\ch10>env_ch10\Scripts\activate
(env_ch10) C:\Github\building-llm-applications\ch10>pip install -r requirements.txt
(env_ch10) C:\Github\building-llm-applications\ch10>jupyter notebook
```
新建 notebook：`10-query_generation.ipynb`。

**DEFINE METADATA（p297）**：为每个 chunk 标注三个字段——
- `source`：原始内容的 URL
- `destination`：所引用的旅游目的地
- `region`：目的地所属的英国区域

其中 `destination` 与 `region` **手工定义映射**，`source` URL **动态生成**。

**Listing 10.1 建 ChromaDB collection（p298）**

```python
#A in case it already exists
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
uk_with_metadata_collection = Chroma(
    collection_name="uk_with_metadata_collection",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY))
uk_with_metadata_collection.reset_collection()  #A
```

**Listing 10.2 定义待入库内容与切分策略（p299）**

```python
from langchain_community.document_loaders import AsyncHtmlLoader
from langchain_community.document_transformers import Html2TextTransformer
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_core.documents import Document
html2text_transformer = Html2TextTransformer()
text_splitter = RecursiveCharacterTextSplitter(  #A
    chunk_size=1000, chunk_overlap=100
)
def split_docs_into_chunks(docs):
    text_docs = html2text_transformer.transform_documents(docs)  #B
    chunks = text_splitter.split_documents(text_docs)
    return chunks
uk_destinations = [
    ("Cornwall", "Cornwall"), ("North_Cornwall", "Cornwall"),
    ("South_Cornwall", "Cornwall"), ("West_Cornwall", "Cornwall"),
    ("Tintagel", "Cornwall"), ("Bodmin", "Cornwall"),
    ("Wadebridge", "Cornwall"),
    ("Penzance", "Cornwall"), ("Newquay", "Cornwall"),
    ("St_Ives", "Cornwall"),
    ("Port_Isaac", "Cornwall"), ("Looe", "Cornwall"),
    ("Polperro", "Cornwall"),
    ("Porthleven", "Cornwall"),
    ("East_Sussex", "East_Sussex"), ("Brighton", "East_Sussex"),
    ("Battle", "East_Sussex"), ("Hastings_(England)", "East_Sussex"),
    ("Rye_(England)", "East_Sussex"), ("Seaford", "East_Sussex"),
    ("Ashdown_Forest", "East_Sussex")
]
wikivoyage_root_url = "https://en.wikivoyage.org/wiki"
uk_destination_url_with_metadata = [  #C
    ( f'{wikivoyage_root_url}/{destination}', destination, region)
    for destination, region in uk_destinations]
```
> `#A` 实例化一个**相对细粒度**的切分策略；`#B` 把 HTML 文档转成干净的文本文档；`#C` 准备要导入的元数据：Url、UK Destination、UK Region。

> [!tip] 与第 9 章的切分对比（易错）
> 第 9 章用 **`HTMLSectionSplitter`（按 h1/h2 小节切，只留 H2）**；第 10 章改用 **`Html2TextTransformer` + `RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=100)`**。**同一份 Wikivoyage 语料，两章切法不同**，因为本章重点在元数据而非 chunk 层次。

**Listing 10.3 给 chunk 附加元数据并入库（p300）**

```python
#A Loader for one destination
#B Documents (chunks) related to one destination
for (url, destination, region) in uk_destination_url_with_metadata:
    html_loader = AsyncHtmlLoader(url)  #A
    docs =  html_loader.load()  #B
    docs_with_metadata = [
        Document(page_content=d.page_content,
                 metadata = {
                     'source': url,
                     'destination': destination,
                     'region': region})
        for d in docs]
    chunks = split_docs_into_chunks(docs_with_metadata)
    print(f'Importing: {destination}')
    uk_with_metadata_collection.add_documents(documents=chunks)
```

##### 10.2.2 Q & A on a Metadata-Enriched Collection（p300）

> [!note] 三种查询方式（务必记全）
> 1. **显式元数据过滤器（Explicit Metadata Filters）**：手工指定 filter。
> 2. **`SelfQueryRetriever`**：自动推断并生成 filter。
> 3. **结构化 LLM Function Call**：用结构化调用推断 filter（比 `SelfQueryRetriever` **更灵活但搭建成本更高**）。

**① 显式元数据过滤（p301）**

```python
question =  "Events or festivals"
metadata_retriever = uk_with_metadata_collection.as_retriever(
    search_kwargs={'k':2, 'filter':{'destination': 'Newquay'}})
result_docs = metadata_retriever.invoke(question)
```
输出确认：只返回 `destination: Newquay` 的 chunk（metadata 形如 `{'destination': 'Newquay', 'region': 'Cornwall', 'source': 'https://en.wikivoyage.org/wiki/Newquay'}`）。

> [!tip] 关键点
> 过滤器写在 `search_kwargs['filter']` 里；**调整过滤器需要重新实例化 retriever**（`as_retriever` 之后 filter 不动态可变）。

**② 用 `SelfQueryRetriever` 自动生成过滤器（p302）**

**Listing 10.4 定义元数据字段信息（p302）**

```python
#A this requires pip install lark
from langchain_classic.chains.query_constructor.base import AttributeInfo
from langchain_classic.retrievers.self_query.base import SelfQueryRetriever  #A
from langchain_openai import ChatOpenAI
metadata_field_info = [
    AttributeInfo(
        name="destination",
        description="The specific UK destination to be searched",
        type="string",
    ),
    AttributeInfo(
        name="region",
        description="The name of the UK region to be searched",
        type="string",
    )
]
question = "Tell me about events or festivals in the UK town of Newquay"
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
self_query_retriever = SelfQueryRetriever.from_llm(
    llm, uk_with_metadata_collection, question,
    metadata_field_info, verbose=True
)
result_docs = self_query_retriever.invoke(question)
```
> `#A` 需要 `pip install lark`（`SelfQueryRetriever` 的查询构造器依赖 lark 解析器）。

> [!warning] 成本与延迟（原文明确）
> 推断过滤器的引擎**当然就是 LLM**——因此这种方式会**引入额外的成本与延迟**。

**③ 用结构化 LLM function call 生成过滤器（p303）**

**Listing 10.5 导入库（p304）**

```python
import datetime
from typing import Literal, Optional, Tuple, List
from pydantic import BaseModel, Field
from langchain_classic.chains.query_constructor.ir import (
    Comparator,
    Comparison,
    Operation,
    Operator,
    StructuredQuery,
)
from langchain_classic.retrievers.self_query.chroma import ChromaTranslator
```

**Listing 10.6 带推断过滤属性的强类型结构化问题（p305）**

```python
class DestinationSearch(BaseModel):
    """Search over a vector database of tourist destinations."""
    content_search: str = Field(
        "",
        description="""Similarity search query applied
        to tourist destinations.""",
    )
    destination: str = Field(
        ...,
        description="The specific UK destination to be searched.",
    )
    region: str = Field(
        ...,
        description="The name of the UK region to be searched.",
    )
    def pretty_print(self) -> None:
        for field in self.__fields__:
            if getattr(self, field) is not None and getattr(
                self, field) != getattr(
                self.__fields__[field], "default", None
            ):
                print(f"{field}: {getattr(self, field)}")
```
> `DestinationSearch` 把用户问题翻译成一个结构化对象：**`content_search` 字段 = 去掉过滤细节后的问题本身**；`destination` / `region` 字段 = **推断出的过滤条件**。

**Listing 10.7 从结构化查询构造 ChromaDB 过滤语句（p306）**

```python
#A Get destination and region from the structured query
#B If the destination exists, create an 'equality' operation
#C If the region exists, create an 'equality' operation
#D Create a combined search filter
#E Transform the filter into Chroma format
def build_filter(destination_search: DestinationSearch):
    comparisons = []
    destination = destination_search.destination  #A
    region = destination_search.region  #A
    if destination and destination != '':  #B
        comparisons.append(
            Comparison(
                comparator=Comparator.EQ,
                attribute="destination",
                value=destination,
            )
        )
    if region and region != '':  #C
        comparisons.append(
            Comparison(
                comparator=Comparator.EQ,
                attribute="region",
                value=region,
            )
        )
    search_filter = Operation(operator=Operator.AND,
                              arguments=comparisons)  #D
    chroma_filter = ChromaTranslator().visit_operation(
        search_filter)  #E
    return chroma_filter
```

**Listing 10.8 把问题转成结构化查询的 chain（p307）**

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
system_message = """You are an expert at converting user
questions into vector database queries.
You have access to a database of tourist destinations.
Given a question, return a database query optimized
to retrieve the most relevant results.
If there are acronyms or words you are not familiar with,
do not try to rephrase them."""
prompt = ChatPromptTemplate.from_messages(
    [
        ("system", system_message),
        ("human", "{question}"),
    ]
)
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
structured_llm = llm.with_structured_output(
    DestinationSearch, method="function_calling")
query_generator = prompt | structured_llm
question = "Tell me about events or festivals in the UK town of Newquay"
structured_query = query_generator.invoke(question)
# DestinationSearch(content_search='events festivals', destination='Newquay', region='Cornwall')
```

> [!note] system prompt 里的关键约束
> `"If there are acronyms or words you are not familiar with, do not try to rephrase them."` —— **防止 LLM 把专有名词改写掉**，否则检索会落空。

**执行检索（p308）**

```python
search_filter = build_filter(structured_query)
# {'$and': [{'destination': {'$eq': 'Newquay'}}, {'region': {'$eq': 'Cornwall'}}]}
search_query = structured_query.content_search
metadata_retriever = uk_with_metadata_collection.as_retriever(
    search_kwargs={'k':3, 'filter': search_filter})
answer = metadata_retriever.invoke(search_query)
```
- 生成的 Chroma 过滤器：`{'$and': [{'destination': {'$eq': 'Newquay'}}, {'region': {'$eq': 'Cornwall'}}]}`
- **注意**：这里喂给 retriever 的是 `content_search`（`events festivals`），**不是原始问题**。
- 结果与 `SelfQueryRetriever` 高度一致。

#### 10.3 Generating a Structured SQL Query（p309）

> [!note] 核心考点
> 许多 LLM 能把用户问题直接翻译成 SQL（**text-to-SQL**），但面对**复杂 schema 或特定数据库结构**仍有挑战。LangChain 的 Text-to-SQL 能力在持续演进。

- 参考论文：Nitarshan Rajkumar et al., **"Evaluating the Text-to-SQL Capabilities of Large Language Models"**（arXiv 2204.00498）。
  - **主要发现**："幻觉"——**错误的表名与列名**——可以通过 **few-shot prompt 中包含目标表的 schema 与样本记录**来大幅减少。
  - 论文给出的示例 schema 形态（p304）：

```sql
CREATE TABLE "state" (
"state_name" TEXT,
"population" INT DEFAULT NULL,
"area" DOUBLE DEFAULT NULL,
"country_name" VARCHAR(3) NOT NULL DEFAULT '',
"capital" TEXT,
"density" DOUBLE DEFAULT NULL
);
/* example rows
state_name     population     area      country_name     capital       density
alabama        3894000        51700.0   usa              montgomery    75.319149
alaska         401800         591000.0  usa              juneau       0.679865
arizona        2718000        114000.0  usa              phoenix      23.842105
*/
-- Answer the following question using the above table schema:
-- {user_question}
```

> [!tip] 实践口诀
> **`CREATE TABLE` 命令 + 样本数据行**一起给 LLM，能让它更好理解结构与约束，**最小化错误的表/列引用**。

##### 10.3.1 Installing SQLite（p309）

- SQLite **不需要完整安装**：解压 → 放到某个文件夹 → 把该文件夹加入系统 `Path` 环境变量。
- Windows 上的配置见 **Appendix D**；其他系统查 SQLite 官方文档。

##### 10.3.2 Setting Up and Connecting to the Database（p309）

- 建一个 **`UkBooking`** 数据库，存放 **UK destinations、accommodations、special offers**。

> [!info] 建议复习原书图表：第 310 页 - 图 10-2
> **核心结论：**E-R 图展示 `Destination` / `Accommodation` / `Offer` 三张表的主键（PK）、外键（FK）与关系箭头——**后续所有 text-to-SQL 示例的 JOIN 路径都由这张图决定**。

```bash
C:\Github\building-llm-applications\ch10>sqlite3 UkBooking.db
# SQLite version 3.46.1 2024-08-13 09:16:08 (UTF-16 console I/O)
# Enter ".help" for usage hints.
sqlite> .read CreateUkBooking.sql
sqlite> .read PopulateUkBooking.sql
sqlite> SELECT * FROM Offer;
# 1|1|Summer Special|0.15|2024-06-01|2024-08-31
# 2|2|Weekend Getaway|0.1|2024-09-01|2024-12-31
# 3|3|Early Bird Discount|0.2|2024-05-01|2024-06-30
# 4|4|Stay 3 Nights, Get 1 Free|0.25|2024-01-01|2024-03-31
```

```python
from langchain_community.utilities import SQLDatabase
from langchain_community.tools import QuerySQLDataBaseTool
from langchain_classic.chains import create_sql_query_chain
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
import getpass
import os
db = SQLDatabase.from_uri("sqlite:///UkBooking.db")
print(db.get_usable_table_names())
# ['Accommodation', 'AccommodationType', 'Booking', 'Customer', 'Destination', 'Offer']
db.run("SELECT * FROM Offer;")
# "[(1, 1, 'Summer Special', 0.15, '2024-06-01', '2024-08-31'), (2, 2, 'Weekend Getaway', 0.1, '2024-09-01', '2024-12-31'), [... SHORTENED]
```

##### 10.3.3 Generating SQL Queries from Natural Language（p312）

```python
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model="gpt-4.1")
sql_query_gen_chain = create_sql_query_chain(llm, db)
response = sql_query_gen_chain.invoke(
    {"question": "Give me some offers for Cardiff, including the hotel name"})
# '```sql\nSELECT "Offer"."OfferDescription", "Offer"."DiscountRate",
#  "Accommodation"."Name" \nFROM "Offer" \nJOIN "Accommodation" ON
#  "Offer"."AccommodationId" = "Accommodation"."AccommodationId" \nJOIN
#  "Destination" ON "Accommodation"."DestinationId" = "Destination"."DestinationId"
#  \nWHERE "Destination"."Name" = \'Cardiff\' \nLIMIT 5;\n```'
db.run(response)
# 'Error: (sqlite3.OperationalError) near "```sql\nSELECT "Offer"."OfferDescription",
```

> [!warning] 典型坑：SQL 被 Markdown 代码围栏包住
> `create_sql_query_chain` 的输出**带 ```` ```sql ```` 前后缀**，直接 `db.run()` 会报 `sqlite3.OperationalError`。**必须清洗**：让 LLM 去掉多余前后缀，只返回可执行语句。

**Listing 10.9 修复 SQL 格式的 chain（p313）**

```python
clean_sql_prompt_template = """You are an expert in SQL Lite.
You are asked to fix badly formed SQL Lite queries,
which might contain unneded prefixes or suffixes.
Given the following unclean SQL statement,
transform it to a clean,
executable SQL statement for SQL lite.
Always prefix column names with the table name.
Only return an executable SQL statement which terminates
with a semicolon. Do not return anything else.
Do not include the language name or symbols like ```.
Unclean SQL: {unclean_sql}"""
clean_sql_prompt = ChatPromptTemplate.from_template(clean_sql_prompt_template)
clean_sql_chain = clean_sql_prompt | llm
full_sql_gen_chain = sql_query_gen_chain | clean_sql_chain | StrOutputParser()
question = """Give me some offers for Cardiff,
including the accomodation name"""
response = full_sql_gen_chain.invoke({"question": question})
print(response)
# "SELECT Offer.OfferDescription, Offer.DiscountRate, Accommodation.Name
#  FROM Offer JOIN Accommodation ON Offer.AccommodationId = Accommodation.AccommodationId
#  JOIN Destination ON Accommodation.DestinationId = Destination.DestinationId
#  WHERE Destination.Name = 'Cardiff' LIMIT 5;"
```
> prompt 中的三条硬约束：**① 列名一律带表名前缀；② 必须以分号结尾；③ 不要输出语言名或 ``` 符号，也不要输出任何别的东西。**

> [!warning] 原文瑕疵
> prompt 里 `unneded` 应为 `unneeded`；`SQL Lite` / `SQL lite` 的写法也不规范（官方为 SQLite）。两处均在原书中出现，此处如实保留。

##### 10.3.4 Executing the SQL Query（p314）

```python
sql_query_exec_chain = QuerySQLDataBaseTool(db=db)
sql_query_gen_and_exec_chain = full_sql_gen_chain | sql_query_exec_chain | StrOutputParser()
response = sql_query_gen_and_exec_chain.invoke({"question":question})
# "[('Early Bird Discount', 0.2, 'Cardiff Camping')]"
```

> [!info] 建议复习原书图表：第 315 页 - 图 10-3
> **核心结论：**SQL RAG 的完整链路是 **用户问题 → LLM 生成 SQL → 在 SQL DB 上执行 → 返回记录 → LLM 合成自然语言答案**。与普通向量 RAG 的差别**只在"检索器"换成了 SQL 执行器**。

> [!tip] p310 TIP（原文）
> LangChain 的 **`SQLDatabaseChain`** 类提供了更省事的用法：它用 LLM + 你的数据库连接**自动构造 "few-shot" prompt**（类似 Rajkumar 论文推荐的那种）。**如果你打算把关系数据库纳入 RAG，值得动手试一试。**

#### 10.4 Generating a Semantic SQL Query（p316）

> [!note] 核心考点：strict SQL vs semantic SQL
> 前面生成的都是 **"strict" SQL**——依赖**精确匹配**与传统关系运算（`SELECT` / `JOIN` / `WHERE` / `GROUP BY`，过滤条件是精确字符串匹配或数值比较）。

##### 10.4.1 Standard SQL Query（p316）

```sql
SELECT first_name, last_name FROM user WHERE first_name = 'Roberto'
SELECT first_name, last_name FROM user WHERE first_name LIKE 'Rob%'
```
- `=` 只返回 "Roberto"；**不会**返回 Robert、Rob、Robbie、Roby、Robin、Roe、Bobby、Bob、Bert。
- `LIKE 'Rob%'` 能返回 Roberto、Robert、Rob、Robbie、Roby、Robin；**仍然漏掉** Roe、Bobby、Bob、Bert（因为不含 "Rob" 子串）。

##### 10.4.2 Semantic SQL Query（p316）

- 随着 LLM 兴起，若干关系数据库开始支持**基于 embedding 的语义搜索**。典型代表是 **PGVector**——PostgreSQL 的扩展，支持用**欧氏距离或余弦距离**做向量相似度检索。
- 本章把这种做法称为 **semantic SQL search** 或 **SQL similarity search**（两者 interchange 使用）。

##### 10.4.3 Creating the Embeddings（p316）

**两步走：**
1. **加向量列**：为每个要做相似度搜索的字段加一个 `VECTOR` 类型列。例如为 `first_name` 加 `first_name_embedding`：

```sql
ALTER TABLE user  ADD COLUMN first_name_embedding VECTOR
```

2. **计算 embedding**：可以在 PostgreSQL 内部算（若有生成 embedding 的函数），也可以**用 LangChain 这类 API client 在外部算**。

```sql
UPDATE user
SET first_name_embedding = calculate_my_embedding(first_name)
```

**Listing 10.10 用 LangChain 的 `OpenAIEmbeddings` 生成 embedding（p318）**

```python
#A Instantiate DB client and embeddings model
#B Extract list of strings from SQL result string
#C Calculate the embedding of each first name
#D Associate the first names with the related embeddings
db = SQLDatabase.from_uri(YOUR_DB_CONNECTION_STRING)  #A
embeddings_model = OpenAIEmbeddings()  #A
first_names_resultset_str = db.run('SELECT first_name FROM user')
first_names = [fn[0] for fn in eval(first_names_resultset_str)]  #B
first_names_embeddings = embeddings_model.embed_documents(first_names)  #C
fn_emb = zip(first_names, first_names_embeddings)  #D
for fn, emb in fn_emb:
    sql = f'UPDATE user SET first_name_embeddings = ARRAY{emb} WHERE first_name ="{fn}"'
    db.run(sql)
```

> [!warning] 原文瑕疵（列名不一致）
> SQL 里新增的列叫 **`first_name_embedding`**（单数），但 Listing 10.10 的 `UPDATE` 与下面的查询用的是 **`first_name_embeddings`**（复数）。**原书两处不一致**，笔记如实标注。
> 另外 `#B` 处用 `eval()` 解析 `db.run()` 返回的字符串——**生产代码应避免 `eval`**，改用 `ast.literal_eval` 或直接让驱动返回结构化结果。

##### 10.4.4 Performing a Semantic SQL Search（p318）

```python
embedded_query = embeddings_model.embed_query("Roberto")
query = (
    'SELECT first_name FROM user WHERE first_name_embeddings IS NOT NULL
     ORDER BY first_name_embeddings <-> "{embedded_query}"'
)
db.run(query)
```
- `<->` 是 **PGVector 的距离运算符**（默认欧氏距离）；`ORDER BY ... <-> query_vec` 即"按与查询向量的距离升序"。
- 效果：**返回 Roberto 的各种变体——Roe、Bobby、Bob、Bert 都能召回**，因为按相似度排序而非精确匹配。

> [!tip] 前提（p318 原文）
> 建好 embedding 后**还要给该列建索引**，才能**在大数据集上保证足够的性能**。

##### 10.4.5 Automating Semantic SQL Search（p318）

- 最后一步：设计一个能**自动生成 SQL 相似度查询**的 prompt，把它**实现、测试、并用 LCEL 集成进完整 chain**。
- 之后你的 LLM 应用就能在 **PGVector 或任何支持 ARRAY（或类似）数据类型的 SQL 数据库**上生成语义搜索，并把结果无缝喂给 LLM 合成。

##### 10.4.6 Benefits of Semantic SQL Search（p318）

- 语义过滤可与**精确匹配**组合，也可以**叠加多个语义过滤器**，在**多表 JOIN 查询**中尤其强大。
- 与"在向量库里组合元数据过滤 + 语义过滤"相比，**SQL 中使用多个语义过滤器灵活性更高**，尤其适合复杂查询。

#### 10.5 Generating Queries for a Graph Database（p319）

> [!info] 建议复习原书图表：第 319 页 - 图 10-4
> **核心结论：**图结构（节点 = 实体如 "Roberto"、"InterMilan"，边 = 关系如 `hasOccupation`、`isFanOf`）能表达**传统数据库难以捕捉的灵活关系**，这正是它适合知识密集型应用的原因。

**RDF 三元组（Subject-Predicate-Object）：**

```text
(Roberto, hasOccupation, SoftwareDeveloper)
(Roberto, isFanOf, InterMilan)
(InterMilan, playsIn, SerieA)
```

对应的 RDF/Turtle 写法（p315）：

```turtle
@prefix ex: <http://example.org/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
ex:Roberto rdf:type ex:Person .
ex:Roberto ex:hasOccupation ex:SoftwareDevelopment .
ex:Roberto ex:isFanOf ex:InterMilan .
ex:InterMilan rdf:type ex:SoccerTeam .
ex:InterMilan ex:playsIn ex:SerieA .
ex:SerieA rdf:type ex:SoccerLeague .
```

> [!warning] 没有统一标准（原文强调）
> **图数据库没有通用标准**。只有部分用 RDF + SPARQL；其他的用**专有图表示**与查询语言，如 **Cypher（Neo4j）** 或 **Gremlin**。

**LLM 让图数据库更易用的三个方面（p320）：**

| 能力 | 说明 | 建议模型 |
|---|---|---|
| **实体与关系抽取** | 从非结构化文本中抽取实体、关系乃至整张图，直接存入图库 | — |
| **自动化查询生成** | 从自然语言生成复杂 Cypher / SPARQL。做法是**精心设计的 few-shot prompt 带示例** | **高精度 LLM，如 GPT-5** |
| **自然语言答案** | 把查询结果（如 RDF）转成自然语言。做法是**把原始问题 + 生成的查询 + 查询结果一起喂给专门的 prompt** | **低成本 LLM，如 GPT-5-nano** |

> [!info] 建议复习原书图表：第 321 页 - 图 10-5
> **核心结论：**KG-RAG 架构**与向量库 RAG 高度相似**，只是把"向量检索器"换成了 **SPARQL 生成器 + 图数据库执行**；取回的图数据与原始问题一起交给 LLM 合成。

- 历史：图数据库自 **2000 年代初**就有，**Neo4j** 是先行者之一。
- LangChain 支持多种图数据库，包括 **Neo4j** 与 **Amazon Neptune**。本书**不详细展开 KG-RAG**，建议查 LangChain 文档与示例。

**生成 Cypher 的 prompt 模板（取自 LangChain 的 Neo4j QA Chain，p317）：**

```python
CYPHER_GENERATION_TEMPLATE = """Task:Generate Cypher statement to query a graph database.
Instructions:
Use only the provided relationship types and properties in the schema.
Do not use any other relationship types or properties that are not provided.
Schema:
{schema}
Note: Do not include any explanations or apologies in your responses.
Do not respond to any questions that might ask anything else than for you to
construct a Cypher statement.
Do not include any text except the generated Cypher statement.
Examples: Here are a few examples of generated Cypher statements for particular questions:
# How many people played in Top Gun?
MATCH (m:Movie {{title:"Top Gun"}})<-[:ACTED_IN]-()
RETURN count(*) AS numberOfActors
The question is:
{question}"""
```

> [!tip] 这个 prompt 的四条约束值得背
> **① 只能用 schema 中给出的关系类型与属性，不得臆造；② 不输出任何解释或道歉；③ 拒绝一切与构造 Cypher 无关的请求；④ 只输出 Cypher 语句本身。** 再配一个 few-shot 示例（Top Gun 演员计数）。

- 延伸：**Knowledge Graph Embeddings**——给知识图谱补充文本描述与 embedding，用语义搜索作为传统图查询的补充。参考文献：Nature 文章 `https://www.nature.com/articles/s41598-023-38857-5`；系统指南推荐 **Tomaž Bratanič & Oskar Hane, "Knowledge Graph Enhanced RAG"**。

#### 10.6 Chain Routing（p322）

> [!note] 核心动机
> 应用内容往往**不止一种存储**：非结构化文本在向量库、结构化数据在关系库、半结构化在文档库、实体关系在图库；而且**不同的任务可能需要接不同的 LLM**（有的更专精或更省钱）。因此 RAG 架构会**分支成树状结构**，每个分支针对特定类型的查询或任务做优化。

> [!info] 建议复习原书图表：第 323 页 - 图 10-6
> **核心结论：**旅游目的地类问题 → 走**向量库 RAG 分支**；住宿/预订类问题 → 走 **UkBooking SQL 分支**。**分支的选择由"路由 chain"完成，路由依据的是问题的意图。**

##### 10.6.1 Setting Up Data Retrievers（p323）

```python
from typing import Literal
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field
from langchain_core.runnables import RunnableLambda
tourist_info_retriever_chain = RunnableLambda(
    lambda x: x['question']) \
    | uk_with_metadata_collection.as_retriever(
        search_kwargs={'k':2})
uk_accommodation_retriever_chain =  full_sql_gen_chain \
    | sql_query_exec_chain | StrOutputParser()
```

> [!note] 两条分支的形态差异（易错）
> - **向量分支**：`RunnableLambda(lambda x: x['question'])` 先把 dict 取出 `question` 字符串，再喂 retriever（retriever 只吃字符串）。
> - **SQL 分支**：`full_sql_gen_chain | sql_query_exec_chain | StrOutputParser()`——**生成 SQL → 执行 → 转字符串**，它吃的是 `{"question": ...}` dict。
> **两条分支的输入类型不同**，这是后续 `execute_rag_chain` 里要分别适配 `RunnablePassthrough` 的原因。

##### 10.6.2 Setting Up the Query Router（p324）

**Listing 10.11 把查询路由到正确的 retriever（p325）**

```python
#A Structured router which uses LLM function calls
class RouteQuery(BaseModel):
    """Route a user question to the most relevant datasource."""
    datasource: Literal["tourist_info_store",
                        "uk_booking_db"] = Field(
        ...,
        description="""Given a user question,
        route it either to a tourist info vector store
        or to a UK accomodation booking relational database.""",
    )
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model="gpt-5-nano")
structured_llm_router = llm.with_structured_output(RouteQuery)  #A
system = """You are an expert at routing a user question
to a tourist info vector store
or to an UK accommodation booking relational database.
The vector store contains tourist information about UK destinations.
Use the vectorstore for general tourist information questions
on UK destinations.
For questions about accommodation availability or booking,
use the UK Booking database."""
route_prompt = ChatPromptTemplate.from_messages(
    [
        ("system", system),
        ("human", "{question}"),
    ]
)
question_router = route_prompt | structured_llm_router
```

**测试路由（p326）**

```python
selected_data_source = question_router.invoke(
    {"question": "Have you got any offers in Brighton?"})
print(selected_data_source)
# datasource='uk_booking_db'

selected_data_source = question_router.invoke(
    {"question": "Where are the best beaches in Cornwall?"})
print(selected_data_source)
# datasource='tourist_info_store'
```

**Listing 10.12 Retriever 选择器函数（p326）**

```python
retriever_chains = {
    'tourist_info_store': tourist_info_retriever_chain,
    'uk_booking_db': uk_accommodation_retriever_chain
}
def retriever_chooser(question):
    selected_data_source = question_router.invoke({"question": question})
    return retriever_chains[selected_data_source.datasource]
```

```python
chosen = retriever_chooser("""Tell me about events
or festivals in the UK town of Newquay""")
print(chosen)
# first=RunnableLambda(lambda x: x['question'])
# last=VectorStoreRetriever(tags=['Chroma', 'OpenAIEmbeddings'],
# vectorstore=<langchain_chroma.vectorstores.Chroma object at 0x0000022799116010>,
# search_kwargs={'k': 2})
```

##### 10.6.3 Integrating the Chain Router into a Full RAG Chain（p327）

**Listing 10.13 路由 + 检索 + 合成的完整 RAG chain（p328）**

```python
#A The context is returned by the retriver after feeding to it the rewritten query
#B This is the original user question
from langchain_core.runnables import RunnablePassthrough
rag_prompt_template = """
Given a question and some context, answer the question.
If you get a structured context, like a tuple, try to
infer the meaning of the components:
typically they refer to accommodation offers,
and the number is a percentage (0.2 means 20%).
If you do not know the answer, just say I do not know.
Context: {context}
Question: {question}
"""
rag_prompt = ChatPromptTemplate.from_template(rag_prompt_template)
def execute_rag_chain(question, chosen_retriever):
    full_rag_chain = (
        {
            "context": {"question": RunnablePassthrough()}
                       | chosen_retriever,  #A
            "question": RunnablePassthrough(),  #B
        }
        | rag_prompt
        | llm
        | StrOutputParser()
    )
    return full_rag_chain.invoke(question)
```

> [!tip] prompt 里那句"元组解释"（关键工程细节）
> SQL 分支返回的是**原始元组**（如 `('Early Bird Discount', 0.2, 'Cardiff Camping')`），LLM 不知道 `0.2` 是什么意思。因此在 prompt 里明确写：**"如果你拿到结构化上下文（如元组），请推断各成分含义：通常指住宿优惠，那个数字是百分比（0.2 即 20%）。"** —— 这是一个**用 prompt 弥补结构化数据缺语义**的实用技巧。

**两个测试用例（p329）：**

```python
question = """Give me some offers for Cardiff,
including the accommodation name"""
chosen_retriever = retriever_chooser(question)
answer = execute_rag_chain(question, chosen_retriever)
# One offer for Cardiff is the "Early Bird Discount" at Cardiff Camping, which provides a 20% discount.

question_2 = """Tell me about events or festivals
in the UK town of Newquay"""
chosen_retriever_2 = retriever_chooser(question_2)
answer2 = execute_rag_chain(question_2, chosen_retriever_2)
# In Newquay, the **Cornish Film Festival** is held annually each November...
# Boardmasters festival ... UK championships ...
```

#### 10.7 Retrieval Post-Processing（p330）

> [!info] 建议复习原书图表：第 330 页 - 图 10-7
> **核心结论：**检索到一批 chunk 之后，**在送去 LLM 合成之前再做一次过滤/重排**，剔除不太相关的内容，从而让 LLM 给出**简洁且准确**的回答。**后处理发生在"检索之后、合成之前"。**

##### 10.7.1 Similarity Postprocessor（p330）

- 思路：给相似度打分**设一个截断（cutoff）**——**低于某个相似度分数（或高于某个距离）**的 chunk 直接丢弃。
- LangChain 实现：从向量库实例化一个 **"score threshold" retriever**——`search_type="similarity_score_threshold"`，并在 `search_kwargs` 里给阈值：

```python
score_threshold_similartity_retriever = vector_store.as_retriever(
    search_type="similarity_score_threshold",
    search_kwargs={"score_threshold": 0.6}
)
doc_chunks = score_threshold_similartity_retriever.get_relevant_documents(
    "What are the best beaches in Cornwall?")
```

> [!warning] 原文瑕疵
> 变量名 `score_threshold_similartity_retriever` 拼写错误（`similartity` 应为 `similarity`），原书如此。

##### 10.7.2 Keyword Postprocessors（p331）

- 思路：按关键词**包含/排除**已检索到的 chunk。
- **LangChain 没有内置 keyword post-processor**，需要自己写（书中给出的示例是演示性质的）：

```python
selected_chunks = [c for c in chunks
                   if set(c.split()).intersection(required_keywords)
                   and not set(c.split()).intersection(excluded_keywords)]
```

##### 10.7.3 Time Weighting（p331）

- 思路：按**最近被访问的时间**给 chunk 加权。做法是在每个 chunk 的 metadata 里放 **`last_accessed_at`** 时间戳，并在每次访问时更新它。

```python
[Document(page_content='this is some content of a chunk',
 metadata={'last_accessed_at': datetime.datetime(2024, 01, 02, 14, 18, 22, 53225),
           'created_at': datetime.datetime(2023, 12, 11, 11, 21, 12, 55466),
           'buffer_idx': 1})]
```

- 然后用 **`TimeWeightedVectorStoreRetriever`**，它施加一个**时间衰减因子**，按"相似度分数 + 新鲜度"综合排序：

```python
retriever = TimeWeightedVectorStoreRetriever(
    vectorstore=vectorstore,
    decay_rate=1e-10, k=3
)
adjusted_similarity_score = similarity_score + (1.0 - decay_rate) ** hours_passed
```

> [!note] 公式记忆
> **调整后分数 = 相似度分数 + (1 - decay_rate) ^ hours_passed**。`decay_rate` 极小（如 `1e-10`）意味着衰减很慢；`hours_passed` 越大，附加项越接近 0（越不新鲜提升越少）。

##### 10.7.4 RAG Fusion (Reciprocal Rank Fusion)（p332）

> [!note] 为什么需要 RRF
> 第 9 章的 `MultiQueryRetriever` 能自动从多查询结果里"选出最相关的答案"，但**如果你想对排序有更精细的控制**，就该用 **RRF**。

- 论文：Cormack, Clarke & Buttcher, **"Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods"**（`https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf`）。

**RRF 公式（p332）：**

$$rrfscore = \frac{1}{rank + k}$$

- `rank`：文档**当前**基于相似度/相关性的排名。
- `k`：**平滑常数**，控制既有排名的权重（书中默认 `k=60`）。
- 每个文档在**所有生成的查询上累加** RRF 分数；全部算完后按**累计 RRF 分数**重排，**取 top 结果**送 LLM 合成。

> [!info] 建议复习原书图表：第 333 页 - 图 10-8
> **核心结论：**多个查询各自检索出一组结果 → **所有结果混合后用 RRF 分数重排** → 只把 top 结果送 LLM。**RRF 不看原始相似度分数，只看排名**，因此能跨查询公平融合。

**Listing 10.14 多查询生成（p334）**

```python
from langchain_core.prompts import ChatPromptTemplate
from typing import List
from langchain_core.output_parsers import BaseOutputParser
from pydantic import BaseModel, Field
multi_query_gen_prompt_template = """
You are an AI language model assistant. Your task is
to generate five different versions of the given user
question to retrieve relevant documents from a vector
database. By generating multiple perspectives on the
user question, your goal is to help
the user overcome some of the limitations of the
distance-based similarity search.
Provide these alternative questions separated by newlines.
Original question: {question}
"""
multi_query_gen_prompt = ChatPromptTemplate.from_template(
    multi_query_gen_prompt_template)
class LineListOutputParser(BaseOutputParser[List[str]]):
    """Parse out a question from each output line."""
    def parse(self, text: str) -> List[str]:
        lines = text.strip().split("\n")
        return list(filter(None, lines))
questions_parser = LineListOutputParser()
llm = ChatOpenAI(model="gpt-5", openai_api_key=OPENAI_API_KEY)
multi_query_gen_chain = multi_query_gen_prompt | llm | questions_parser
```

> [!note] p335 NOTE（原文）
> 这里选 **`gpt-5`** 而不是 `gpt-5-mini` / `gpt-5-nano`，因为它**更可能生成高质量查询**，从而得到更准确、合成更好的回答。

**Listing 10.15 RRF 算法实现（p336）**

```python
#A Based on: https://github.com/Raudaschl/rag-fusion/blob/master/main.py
#B Initialize a dictionary to organize results with an index
#C Index the results by (group_id, local_rank)
#D Initialize a dictionary to hold fused scores for each unique document
#E Iterate through the indexed results
#F Initialize an indexed result with a score of 0 if it has not been processed yet
#G calculate the new document score with the RRF formula
#H rerank the results by RRF score
def reciprocal_rank_fusion(results_groups:  #A
                           list[list], k=60):
    """ Reciprocal_rank_fusion that takes multiple groups of
    ranked documents and an optional parameter k used in
    the Reciprocal Rank Fusion (RRF) formula """
    indexed_results = {}  #B
    for group_id, results_group in enumerate(results_groups):  #C
        for local_rank, doc in enumerate(results_group):
            indexed_results[(group_id, local_rank)] = doc
    fused_scores = {}  #D
    for key, doc in indexed_results.items():  #E
        group_id, local_rank = key
        if key not in fused_scores:
            fused_scores[key] = 0  #F
        doc_current_score = fused_scores[key]
        fused_scores[key] += 1 / (local_rank + k)  #G
    reranked_results = [  #H
        (indexed_results[key], score)
        for key, score in sorted(fused_scores.items(),
                                 key=lambda x: x[1], reverse=True)
    ]
    return reranked_results
```

> [!warning] 算法实现的两个可疑点（原文如此，务必看清）
> 1. **`fused_scores` 的 key 是 `(group_id, local_rank)`，而不是文档本身**。这意味着**同一个文档在不同查询组里会被当成不同条目**，永远无法真正"累加"——严格来说这**没有实现 RRF 的跨查询去重累加**。
> 2. `doc_current_score = fused_scores[key]` 这行**赋值后从未使用**（死代码）。
> 参考实现（`#A` 注明的 Raudaschl/rag-fusion）是以**文档内容**为 key 累加的。**复习时记住 RRF 的语义（按文档累加 1/(rank+k)），并知道书中这段实现有瑕疵。**

**搭建 RAG Fusion 检索链（p337）**

```python
#A select the top three results
#B Full RAG fusion retrieval chain
#C testing the retrieval_chain_rag_fusion chain
retriever = uk_with_metadata_collection.as_retriever(search_kwargs={'k':3})
top_three_results = RunnableLambda(lambda x: x[0:3])  #A
rag_fusion_retrieval_chain = multi_query_gen_chain \
    | retriever.map() | reciprocal_rank_fusion \
    | top_three_results  #B
docs = rag_fusion_retrieval_chain.invoke({"question": question})  #C
len(docs)
```

> [!tip] `retriever.map()` 的作用
> `multi_query_gen_chain` 输出的是 **`List[str]`（5 个问题）**；`retriever.map()` 会对**列表中的每一项各执行一次检索**，返回 `List[List[Document]]`——即"**每组结果**"，正好是 `reciprocal_rank_fusion(results_groups)` 期望的输入形状。

**Listing 10.16 把 RAG Fusion 检索链集成进 RAG chain（p338）**

```python
#A The context is returned by the retriever after feeding to it the step-back question
#B This is the original user question
rag_prompt_template = """
Given a question and some context, answer the question.
If you do not know the answer, just say I do not know.
Context: {context}
Question: {question}
"""
rag_prompt = ChatPromptTemplate.from_template(rag_prompt_template)
rag_chain = (
    {
        "context": {"question": RunnablePassthrough()} |
                   rag_fusion_retrieval_chain,  #A
        "question": RunnablePassthrough(),  #B
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)
user_question = "Can you give me some tips for a trip to Brighton?"
answer = rag_chain.invoke(user_question)
print(answer)
```

> [!warning] 原文瑕疵
> Listing 10.16 的 `#A` 注释写的是 "**step-back question**"，但这条链里根本没有 step-back，实际用的是 **RAG Fusion 检索链**。注释是**从 Listing 9.3 复制过来忘了改**。

示例输出（p339-340，Brighton 提示 8 条）：① 若可能，5 月去，赶上 **Brighton Festival 与 Festival Fringe**；② 享受 **5 英里多长的卵石海滩**；③ 探索本地文化（艺术画廊与全年活动）；④ 火车交通便利，市内建议公交或骑车；⑤ 学生人口多，**季节性临时工作机会**；⑥ 各预算档位的住宿餐饮娱乐都有；⑦ 注意人身与财物安全；⑧ 查 **Brighton and Hove City Council** 网站获取本地信息。

#### 10.8 Summary（p339）

- 用 **SQL 与文档数据库中的结构化数据**增强 LLM 回答，作为向量库中非结构化数据的补充。
- 这些数据库通常要求**结构化查询**，而 **LLM 可以从自然语言生成它们**。
- **向量库**既支持 **embedding 的稠密检索**，也支持**基于关键词索引的稀疏检索**。
- 稀疏检索的关键词可以**通过元数据添加**、**用 TF-IDF 等算法推导**，或**由 LLM 生成**。
- **LLM 也能直接从用户问题生成元数据查询**。
- 许多 LLM 能把用户问题翻译成 **SQL**，从而直接访问关系数据库。
- **基于 SQL 的检索依赖精确匹配**，而 **semantic SQL** 能把搜索扩展到"符合用户意图的近似匹配"。
- **图数据库**把数据表示为节点与关系，适合**复杂、互相关联**的信息。
- 图数据库在**需要高级推理与关系理解**的 LLM 场景中表现出色：既能**借助 LLM 构建知识图谱**，也能通过 **KG-RAG** 基于知识图谱回答问题。
- LLM 应用的内容往往横跨**向量库、关系库、文档库与知识图谱**。
- **路由 chain** 保证查询被导向合适的存储类型，以优化检索。
- **RRF** 通过在多查询结果上**累计分数重排文档**，提升查询相关性。
- RRF 把最相关的结果喂给 LLM 合成，**提升答案质量**。

> [!question] 自测（Ch10）
> 1. dense retrieval 与 sparse retrieval 的索引期/查询期差异？各自优势？
> 2. 四类内容存储（向量/SQL/文档/图）分别用什么查询语言？LLM 在里面扮演什么角色？
> 3. 给 chunk 加关键词的三种途径？self-querying 的定义？
> 4. 图 10-1 的执行顺序是什么？能否先语义后过滤？
> 5. 查询元数据富化集合的三种方式，各自的搭建成本与灵活性？
> 6. `SelfQueryRetriever.from_llm()` 的四个参数？为什么需要 `pip install lark`？
> 7. Listing 10.7 中 `Comparison` / `Operation` / `ChromaTranslator` 各自职责？生成的过滤器长什么样？
> 8. text-to-SQL 的主要失效模式是什么？Rajkumar 论文给出的对策？
> 9. 为什么 `create_sql_query_chain` 的输出不能直接 `db.run()`？Listing 10.9 的三条硬约束？
> 10. strict SQL 与 semantic SQL 的差异？PGVector 的距离运算符是什么？
> 11. 图数据库为什么"没有统一标准"？LLM 让图库更好用的三个方面及各自推荐模型档位？
> 12. Cypher 生成 prompt 的四条约束？
> 13. 图 10-6 的路由：两条分支的输入类型有什么不同？
> 14. Listing 10.13 的 prompt 为什么要专门解释"元组"和 0.2？
> 15. 四种后处理技术各自的原理与关键参数？
> 16. RRF 公式与 `k` 的作用？书中 Listing 10.15 实现的两个瑕疵是什么？
> 17. `retriever.map()` 在 RAG Fusion 链里解决了什么问题？

## 第五部分 Part 5: AI agents（p341）

> [!abstract] 第五部分主线
> 最后一部分把前面所有内容收拢：**从结构化工作流 → 会思考、会决策、会行动的完整 agent**。
> - **Ch11**：在 **LangGraph** 里构建**会用工具的动态 agent**（选工具 → 解读结果 → 依据上下文决定下一步）。
> - **Ch12**：扩展到**多 agent 系统**（分工协作、智能路由）。
> - **Ch13**：通过 [[MCP]]（Model Context Protocol）接入更广阔的 AI 生态，让 agent **像用本地工具一样发现并使用远程工具**。
> - **Ch14**：走向生产——**memory（长期上下文）、guardrails（安全）、observability（可追溯）**。
>
> 贯穿全部分的主线是 **practicality（实用性）**：造出来的 agent 不仅要聪明，还要**可靠、透明、可维护**。

### 第 11 章 Building tool-based agents with LangGraph（p343）

**This chapter covers（p343）**
- 用 **LangGraph** 构建 LLM 驱动的 agent。
- **注册并使用工具**，实现动态 agent 执行。
- **调试** agent 执行与工具调用。
- 用 **LangGraph 预置组件**简化 agent。
- 用 **LangSmith** 观察 agent 执行。

> [!note] 承上：agentic workflow vs agent（呼应 5.1）
> - **Agentic workflow** 本质是**确定性的**：逻辑是基于流程的，条件分支取决于当前应用状态，可以用 LangGraph 的节点图优雅建模（第 5 章已做完整示例）。
> - **Agent** 不同：它**不遵循预定流程**，而是依赖 LLM 做**动态的、上下文敏感的决策**——**用哪些工具、以什么顺序用**，都根据任务演进的上下文逐步展开，**不是预先编排的**。

本章路线：先做一个**单工具**旅游信息 agent（向量库检索 Cornwall 目的地），再扩展成**真正的多工具 agent**（目的地信息 + 当前天气）。**工具调用协议（tool-calling protocol）先手写一遍掌握细节，再用 LangGraph 内置能力简化。**

#### 11.1 Starting Simple: Building a Single-Tool Travel Info Agent（p343）

- 第一个 agent 只用一个工具：**向量库 retriever**，回答 Cornwall 目的地与度假地相关问题，内容来自 **wikivoyage.org**，切块后存入向量库。
- 如果你跟完了前面 RAG 章节，取内容、灌向量库应当已经熟练；本章**聚焦 agent 机制本身**。

##### 11.1.1 Project Setup（p344）

**CREATE A VIRTUAL ENVIRONMENT AND INSTALL DEPENDENCIES（p344）**

```powershell
PS C:\Github\building-llm-applications\ch11> python -m venv env_ch11
PS C:\Github\building-llm-applications\ch11> .\env_ch11\Scripts\activate
(env_ch11) PS C:\Github\building-llm-applications\ch11> pip install -r .\requirements.txt
```
> 用 **VS Code**（用 Cursor 也一样）：菜单 `Terminal > New Terminal` 打开 PowerShell 终端。

**ADD YOUR OPENAI API KEY（p344）**：在项目根目录建 `.env`：

```text
OPENAI_API_KEY=<Your OPENAI_API_KEY>
```

**CONFIGURE VS CODE DEBUGGING（p344）**：在 `.vscode` 目录加 `launch.json`：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python Debugger: Current File",
      "type": "debugpy",
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal"
    }
  ]
}
```

**文件命名约定（p344）**：`main_x_y.py`——**x 表示功能**（`main_01_01.py` = 初版旅游信息 agent，`main_02_01.py` = 加天气），**y 表示该功能的迭代版本**。这样便于**对比版本、跟踪实现演进**。

> [!note] p344 NOTE（原文明确）
> 这些示例的代码**刻意做了简化以突出核心功能**：为清晰与教学目的，**省略了错误处理与防御式编程**。

##### 11.1.2 Loading Environment Variables（p344）

新建 `main_01_01.py`，在 import 之后加载 API key（**Listing 11.1**）：

```python
#A Load environment variables from the .env file
load_dotenv()  #A
```

##### 11.1.3 Preparing the Travel Information Vector Store（p345）

- 流程：从 **WikiVoyage** 下载 Cornwall 目的地内容 → 切块 → embedding → 存入 **Chroma** 向量库。
- 用 **singleton 模式**封装初始化逻辑，**保证向量库在 agent 生命周期内只构建一次**。

**Listing 11.2 准备旅游信息向量库（p346）**

```python
UK_DESTINATIONS = [  #A
    "Cornwall",
    "North_Cornwall",
    "South_Cornwall",
    "West_Cornwall",
]
async def build_vectorstore(
    destinations: Sequence[str]) -> Chroma:  #B
    """Download WikiVoyage pages and create
    a Chroma vector store."""
    urls = [f"https://en.wikivoyage.org/wiki/{slug}"
            for slug in destinations]  #C
    loader = AsyncHtmlLoader(urls)  #C
    print("Downloading destination pages ...")  #C
    docs = await loader.aload()  #C
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=1024, chunk_overlap=128)  #D
    chunks = sum([splitter.split_documents([d])
                  for d in docs], [])  #D
    print(f"Embedding {len(chunks)} chunks ...")  #E
    vectordb_client = Chroma.from_documents(
        chunks, embedding=OpenAIEmbeddings())  #E
    print("Vector store ready.\n")
    return vectordb_client  #F

# Singleton pattern (build once)
_ti_vectorstore_client: Chroma | None = None  #G
def get_travel_info_vectorstore() -> Chroma:  #H
    global _ti_vectorstore_client
    if _ti_vectorstore_client is None:
        if not os.environ.get("OPENAI_API_KEY"):
            raise RuntimeError(
                """Set the OPENAI_API_KEY env
                variable and re-run.""")
        _ti_vectorstore_client = asyncio.run(
            build_vectorstore(UK_DESTINATIONS))
    return _ti_vectorstore_client  #I

ti_vectorstore_client = get_travel_info_vectorstore()  #J
ti_retriever = ti_vectorstore_client.as_retriever()  #K
```

> `#A` 目标 Cornwall 目的地列表（可按需扩展）；`#B` 异步构建并返回向量库的函数；`#C` 下载各目的地的 WikiVoyage 内容；`#D` 切成可管理的 chunk；`#E` 每个 chunk 做 embedding 并存入 Chroma；`#F` 返回初始化好的向量库；`#G` 向量库 client 的 singleton 缓存；`#H` 初始化/取回缓存的函数；`#I` 返回缓存的 client 实例；`#J` 创建向量库 client；`#K` 由向量库创建 retriever。

> [!tip] 需要记住的两个数值
> `RecursiveCharacterTextSplitter(chunk_size=1024, chunk_overlap=128)`（**重叠 128 保证上下文连贯**）；`asyncio.run(build_vectorstore(...))` 是**在同步函数里驱动异步构建**的写法。

- **为什么要 singleton（p347）**：避免**不必要的重复计算与数据下载**；`get_travel_info_vectorstore()` 保证向量库**只构建一次**并被后续所有检索复用。

#### 11.2 Enabling Agents to Call Tools（p347）

##### 11.2.1 From Function Calling to Tool Calling（p348）

- OpenAI 类 LLM 最初引入 **function calling**：模型可以基于 prompt 需要，**请求特定函数并传入结构化参数**。这一概念很快演化为更通用的 **tool calling 协议**，现已被各大 LLM 厂商广泛支持。

> [!note] DEFINITION（p348，原文定义）
> **Tool（工具）** = 任何 **LLM 可以通过 tool-calling 协议调用的外部函数、服务或能力**。工具把模型的能力**从"生成文本"扩展出去**——例如**运行代码、查询数据库、调用 API**——方式是让模型**传入结构化输入、接收结构化输出**。

**为什么 tool calling 重要？为什么不让 agent 直接走标准 REST API？（p348）**
- 关键原因是 **flexibility（灵活性）**。我们之所以要用 agent 而不是固定 agentic workflow，正是因为**无法预先预测**：需要哪些工具、应该按什么顺序调用、用户的问题如何映射到工具参数。这种情况下**硬编码 API 调用是不够的**。
- Agent 的强项在于**动态决策**：选对工具、决定调用顺序、把输入塑造成符合工具参数的形式。
- 现代 LLM **专门为这个目的训练**，tool calling 被内置进它们的响应协议（如 **OpenAI Responses API**）。**一句话：tool calling 解锁了让多工具 agent 成为可能的自适应推理。**

> [!note] [[ReAct]] 设计模式（p348）
> 由 Yao et al. 在 2022 年论文 **"ReAct: Synergizing Reasoning and Acting in Language Models"** 中提出。它让 LLM **把推理步骤（thoughts）与工具调用（actions）交织进行**：把任务拆小、在合适的地方用工具、逐步合成答案。这让 agent 实现**大幅简化并更健壮**。

> [!info] 建议复习原书图表：第 349 页 - 图 11-1
> **核心结论：**ReAct 就是 **Reasoning ↔ Acting 的交替循环**：用户问题 → 推理（LLM 分析并决定下一步）→ 行动（调用一个或多个工具）→ 结果回到推理 → 若信息足够则给出 **Final Answer**。**"Re" 与 "Act" 交替就是 ReAct 的全部。**

> [!note] p350 NOTE（原文）
> 随着 **OpenAI Responses API** 推出，**从 function calling 到 tool calling 的过渡在加速**。Responses API **专为结构化工具使用而设计**，在 agentic 应用中**已大体取代旧的 Completion API**。

##### 11.2.2 How Tool Calling Works with LLMs（p350）

- OpenAI 的 tool calling 支持多种工具：**用户自定义函数、代码解释器、以及 web 浏览等原生能力**。
- 高层流程：注册工具时，你同时暴露**函数签名（名称与参数）**与**文本描述**；模型在运行时依据用户输入与对话上下文决定**何时、如何使用**每个工具。
- 在 LangGraph 里注册工具有两种：**class-based** 与 **decorator-based**。本书用 **decorator-based**（更清晰简洁）。

**Listing 11.3 用 `@tool` 装饰器定义工具（p351）**

```python
#A Define the tool using the @tool decorator
#B Define the tool function, which takes a query, performs a semantic search and returns a string response from the vectorstore
#C Perform a semantic search on the vectorstore and return the top 4 results
#D Joins the top 4 results into a single string
@tool  #A
def search_travel_info(query: str) -> str:  #B
    """Search embedded WikiVoyage content for
    information about destinations in England."""
    docs = ti_retriever.invoke(query)  #C
    top = docs[:4] if isinstance(docs, list) else docs  #C
    return "\n---\n".join(
        d.page_content for d in top)  #D
```
- 这个函数接收用户查询、在向量库检索 WikiVoyage 内容、**返回最多 4 条结果拼成的单个字符串**。
- `@tool` 装饰器保证**函数名、描述、参数 schema 都能被 LLM 用于 tool calling**。

> [!tip] docstring 就是 description
> `@tool` 会**把函数的 docstring 当作工具的 description** 传给 LLM。Prompt 工程在这里变成了**写 docstring**。这是 11.7 节"改描述就能纠偏"的伏笔。

##### 11.2.3 Registering Tools with the LLM（p351）

- LangChain 里用 **`bind_tools` 协议**注册。但先看看 **OpenAI API 层面**是怎么做的，很有教益。
- 有了 Responses API，工具注册变得**更标准化、更显式**：你提供一个**结构化的工具定义**（名称、描述、参数 schema），模型就能返回**显式请求工具调用**的响应并带上参数。
- 文档：`https://platform.openai.com/docs/guides/function-calling?api-mode=responses`

**Listing 11.4 手工向 OpenAI API 注册工具（p352，仅作演示，不在本书源码中）**

```python
#A Specify that this object is a function tool (as per OpenAI's tool calling schema)
#B Name of the tool/function being registered
#C Human-readable description of what the tool does
#D The parameters accepted by the function are described in this dictionary
#E The parameters are passed as an object (i.e., a dictionary of named arguments)
#F The function accepts a single parameter named "query"
#G Description of what the "query" parameter should contain
#H "query" is a required argument for the tool
#I Specify the OpenAI model to use for the completion
#J Provide the initial user message to the chat (the question to answer)
#K Register the tool so the model knows it can call it if needed
#L Allow the model to automatically decide whether and when to use the tool
search_travel_info_tool = {
    "type": "function",  #A
    "function": {
        "name": "search_travel_info",  #B
        "description": "Search embedded WikiVoyage content for information about destinations in England.",  #C
        "parameters": {  #D
            "type": "object",  #E
            "properties": {
                "query": {  #F
                    "type": "string",
                    "description": "A natural language query about a destination in England."  #G
                }
            },
            "required": ["query"]  #H
        }
    }
}
# Register the tool (function) when making a chat completion request
response = client.chat.completions.create(
    model="gpt-5",  #I
    messages=[
        {"role": "user", "content": "Tell me about surfing in Cornwall."}  #J
    ],
    tools=[search_travel_info_tool],  #K
    tool_choice="auto",  #L
)
```

> [!warning] 责任划分（p353 原文强调）
> 模型决定要调用 `search_travel_info` 时，只是**在响应里返回一个结构化的 tool call**。你的应用**必须自己负责**：① 真正调用那个 Python 函数（传入模型生成的参数）；② **如果对话要继续，把结果发回给 LLM**。**LLM 不会替你执行工具。**

**Listing 11.5 在 LangChain 中注册工具（p353）**

```python
#A Define the tools list (in our case, only one tool)
#B Instantiate the LLM model with the gpt-5-mini model and the responses API
#C Bind the tools to the LLM model, which will generate a response with the tool calls
TOOLS = [search_travel_info]  #A
llm_model = ChatOpenAI(
    model="gpt-5-mini",  #B
    use_responses_api=True)  #B
llm_with_tools = llm_model.bind_tools(TOOLS)  #C
```

> [!note] LangChain 自动代劳的部分（p353）
> LangChain 负责 **Python 代码 ↔ OpenAI function/tool-calling 协议之间的翻译**，包括**自动从函数签名与 docstring 生成相应的 JSON schema**。之后模型每收到一条用户消息，就能**自主决定是否、何时调用任何已注册工具**。

> [!note] p353 NOTE（原文）
> 如果你用的不是 OpenAI 的模型，或不想用 Responses API，**tool calling 仍然可用**，只是**能力与响应结构可能不同**。旧的 **Completion API** 仍可用，但对大多数 agentic 用例，**推荐 newer Responses API**（更清晰、更强、也更符合演进中的最佳实践）。

##### 11.2.4 Agent State: Tracking the Conversation（p354）

```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], operator.add]
```
- 本实现的 agent state **就是一组 LLM 消息**，记录整个对话。
- `Annotated[Sequence[BaseMessage], operator.add]` —— 用 `operator.add` 作为 **reducer**，新消息**追加**到已有序列上（而不是覆盖）。
- 设计保持简单：`AgentState` **只含**用户、agent 与工具响应之间交换的消息序列。

##### 11.2.5 Executing Tool Calls（p354）

- 工具执行逻辑的核心是一个**节点**：检查 LLM 最近的消息 → 提取模型请求的 tool calls → 用提供的参数调用对应函数 → 把每个工具的输出包成消息**追加到对话 state**。

**Listing 11.6 从零实现工具执行（p355）**

```python
#A Define the tools execution node
#B Initialize the tools execution node with the tools list
#C Define the __call__ method, which is called when the node is invoked
#D Get the last message from the messages list
#E Initialize the tool messages list, to gather the results of the tool calls
#F Get the tool calls from the last message
#G Iterate over the tool calls
#H Get the tool name from the tool call
#I Get the tool arguments from the tool call
#J Get the tool from the tools list
#K Invoke the tool with the arguments
#L Add the tool result to the tool messages list
#M Return the tool messages list, which contains the results of the tool calls
#N Instantiate the tools execution node, to be used as a node in the LangGraph graph
class ToolsExecutionNode:  #A
    """Execute tools requested by the LLM in the last AIMessage."""
    def __init__(self, tools: Sequence):  #B
        self._tools_by_name = {t.name: t for t in tools}
    def __call__(self, state: dict):  #C
        messages: Sequence[BaseMessage] = state.get("messages", [])
        last_msg = messages[-1]  #D
        tool_messages: list[ToolMessage] = []  #E
        tool_calls = getattr(last_msg, "tool_calls", [])  #F
        for tool_call in tool_calls:  #G
            tool_name = tool_call["name"]  #H
            tool_args = tool_call["args"]  #I
            tool = self._tools_by_name[tool_name]  #J
            result = tool.invoke(tool_args)  #K
            tool_messages.append(
                ToolMessage(
                    content=json.dumps(result),  #L
                    name=tool_name,
                    tool_call_id=tool_call["id"],
                )
            )
        return {"messages": tool_messages}  #M
tools_execution_node = ToolsExecutionNode(TOOLS)  #N
```

> [!note] 关键点
> - `self._tools_by_name = {t.name: t for t in tools}` —— **按名字建索引**，运行时用 `tool_call["name"]` 反查工具对象。
> - 这个模式让 agent 能**在单步内处理多个 tool call**（for 循环）。
> - 工具结果被包成 **`ToolMessage`**，带 `name` 与 `tool_call_id`（**用于把结果与请求对上号**）。

> [!tip] 书里明确说：实际不要自己写（p356）
> 上面是**为学习目的**写的。LangGraph 提供内置类 **`ToolNode`**，功能与我们的 `ToolsExecutionNode` 完全相同：
> ```python
> tools_execution_node = ToolNode(TOOLS)
> ```

##### 11.2.6 The LLM Node: Coordinating Reasoning and Action（p356）

**Listing 11.7 LLM 节点（p357）**

```python
#A Define the LLM node
#B Get the current messages from the agent state
#C Invoke the LLM model with the current messages. The LLM will decide whether to call the search tool or return an answer.
#D Return the response message, which contains the tool call or the answer
def llm_node(state: AgentState):  #A
    """LLM node that decides whether
    to call the search tool."""
    current_messages = state["messages"]  #B
    response_message = llm_with_tools.invoke(
        current_messages)  #C
    return {"messages": [response_message]}  #D
```

> [!note] LLM 节点的两种行为（p357）
> - 若最后一条消息是**用户问题**：LLM 可以决定**请求（一个或多个）工具调用**来检索相关信息。
> - 若最后的消息是**工具结果**：LLM **整合这些响应、继续推理**，然后**要么产出最终答案，要么再请求更多工具调用**。
>
> 模型返回的要么是 **content 字段带最终答案的 `AIMessage`**，要么是 **tool_calls 字段带更多工具调用的 `AIMessage`**。**这个灵活的响应式循环（reactive loop）正是所有现代 agent 实现的核心。**

#### 11.3 Assembling the Agent Graph（p357）

**Listing 11.8 工具型 agent 的图（p358）**

```python
#A Define the graph builder
#B Add the LLM node and the tools node to the graph
#C Add the conditional edges to the graph, to decide whether to execute the tool calls or return an answer and exit the graph
#D Add the edge from the tools node to the LLM node
#E Set the entry point to the LLM node
#F Compile the graph
builder = StateGraph(AgentState)  #A
builder.add_node("llm_node", llm_node)  #B
builder.add_node("tools", tools_execution_node)  #B
builder.add_conditional_edges("llm_node", tools_condition)  #C
builder.add_edge("tools", "llm_node")  #D
builder.set_entry_point("llm_node")  #E
travel_info_agent = builder.compile()  #F
```

##### 11.3.1 Understanding the Agent Graph Structure（p358）

> [!info] 建议复习原书图表：第 359 页 - 图 11-2
> **核心结论：**两个节点 `llm_node` 与 `tools` 之间**由条件边决定走向**：LLM 最新消息**有 `tool_calls` → 走 `tools` 节点**；**没有 → 走 `END`**，产出最终答案。**这个"由是否请求工具来决定继续还是结束"的判断，就是 ReAct 循环在图上的落地。**

- 条件边由 **`tools_condition`** 控制——**LangGraph 的预置工具函数**。它检查 LLM 的最新消息：
  - 消息**含 `tool_calls` 属性**（模型请求一个或多个工具调用）→ 路由到名为 `"tools"` 的节点。
  - **没有 tool calls** → 流向 **`END`** 节点，终止图并产出最终答案。
- 这个机制让 agent **在每一轮都能动态决定**：继续推理、采取行动、还是结束交互。
- 入口点显式设为 `"llm_node"`，**保证每个用户问题先由语言模型处理**。（等价写法：`graph_builder.add_edge(START, "llm_node")`。）
- `builder.compile()` 完成图的编译，agent 就绪。

#### 11.4 Running the Agent Chatbot: The REPL Loop（p360）

**Listing 11.9 Chatbot REPL 循环（p361）**

```python
#A Define the chat loop
#B Get the user input
#C Check if the user input is "exit" or "quit" to exit the loop
#D Create the initial state with a HumanMessage containing the user input
#E Invoke the graph with the initial state
#F Get the last message from the result, which contains the final answer
#G Print the assistant's final answer, from the content of the last message
def chat_loop():  #A
    print("UK Travel Assistant (type 'exit' to quit)")
    while True:
        user_input = input("You: ").strip()  #B
        if user_input.lower() in {"exit", "quit"}:  #C
            break
        state = {"messages":
                 [HumanMessage(content=user_input)]}  #D
        result = travel_info_agent.invoke(state)  #E
        response_msg = result["messages"][-1]  #F
        print(f"Assistant: {response_msg.content}\n")  #G
if __name__ == "__main__":
    chat_loop()
```

> [!note] REPL = Read-Eval-Print Loop
> 这个经典模式**不断接受用户问题并返回答案，直到用户选择退出**，是**用户与旅游信息 agent 之间的主桥梁**。每轮输入被包成 `HumanMessage`，调用 agent 图，再从图的输出里取出回复打印。

#### 11.5 Executing a Request（p361）

##### 11.5.1 Step-by-Step Debugging（p362）

- 打开 `main_01_01.py`，用前面 `launch.json` 里配置的 **Python Debug** 以调试模式运行。
- 在以下函数开头打断点：`search_travel_info()`、`ToolsExecutionNode.__call__()`、`llm_node()`。按 **F5** 开始。

**① VECTOR STORE CREATION（p362）**：脚本启动时会看到向量库被创建并灌入旅游信息（调试控制台输出见图 11.3）。

**② CHATBOT LOOP LAUNCH（p362）**

```text
UK Travel Assistant (type 'exit' to quit)
You: Suggest three towns with a nice beach in Cornwall
```

**③ LLM NODE ACTIVATION（p362）**：断点在 `llm_node()` 触发，检查 `state["messages"]`：

```python
HumanMessage(content='Suggest three towns with a nice beach in Cornwall',
             additional_kwargs={}, response_metadata={})
```
Step over（**F10**）把这条消息发给 LLM。因为 LLM 配了 tool calling，检查返回的 `response_message`：

```python
AIMessage(content=[],
...
tool_calls=[
  {'name': 'search_travel_info', 'args': {'query': 'beach towns in Cornwall'},
   'id': 'call_L4PwmeyLkrkYX2PfC2gY6ri6', 'type': 'tool_call'},
  {'name': 'search_travel_info', 'args': {'query': 'best beaches in Cornwall'},
   'id': 'call_XPNctNtyIKVetJa3ruM9z7d5', 'type': 'tool_call'},
  {'name': 'search_travel_info', 'args': {'query': 'top seaside towns Cornwall'},
   'id': 'call_RAWMLwdFVALuIbJxWKfta5yp', 'type': 'tool_call'}],
...)
```

> [!note] 关键观察（p363，原文强调）
> LLM **自动生成了三个 tool call**，每个都用**略有不同的查询**命中同一个语义搜索工具。注意模型**改写查询以最大化信息覆盖**——这正是 Advanced RAG 部分讲过的 **Read-Rewrite 模式**。**你不需要手工处理查询重写，LLM 自己会做。**

**④ TOOLS EXECUTION NODE（p363）**：继续（F5）。tool call 列表被加入消息列表。条件边的 **`tools_condition` 检测到 tool calls，把执行路由到 `ToolsExecutionNode.__call__()`**。
- 最后一条消息（来自 LLM）**没有 content**（LLM 还没回答，因为它需要更多信息），但**包含必须执行的 tool calls**。节点提取它们，逐个取出工具名与参数并调用对应工具。
- 单步执行可以看到 `search_travel_info()` 被逐个执行；**每个语义搜索结果（向量库返回的文档）被收集为 `ToolMessage`**，加入供下一步 LLM 使用的列表。

**⑤ TOOL CALL RESULTS PASSED BACK TO LLM（p364）**：回到 `llm_node()`，此时 `state["messages"]` 包含**原始问题 + LLM 的 tool call 指令 + 每个工具执行的结果**：

```python
[HumanMessage(content='Suggest three towns with a nice beach in Cornwall', ...),
 AIMessage(content=[], ...,
   tool_calls=[{'name': 'search_travel_info', 'args': {'query': 'beach towns in Cornwall'}, ...}, ...]),
 ToolMessage(content='...', name='search_travel_info', tool_call_id='call_L4PwmeyLkrkYX2PfC2gY6ri6'),
 ToolMessage(content='...', name='search_travel_info', tool_call_id='call_XPNctNtyIKVetJa3ruM9z7d5'),
 ToolMessage(content='...', name='search_travel_info', tool_call_id='call_RAWMLwdFVALuIbJxWKfta5yp')]
```

再次调用 LLM 后，`response_message` 的 **content 字段被填充了答案，`tool_calls` 字段消失了**——LLM 不再需要外部工具，已合成回答：

```python
AIMessage(content=[{'type': 'text', 'text': "Three towns in Cornwall with nice beaches are:\n\n
1. Newquay - Known as the UK's surfing capital with popular beaches like Fistral Beach.\n
2. St Ives - A picturesque town with beautiful sandy beaches.\n
3. Falmouth - Located on the south coast with beaches like Gyllyngvase beach.\n\n
These towns offer great beach experiences along with other attractions.", 'annotations': []}], ...)
```

**⑥ COMPLETING THE REQUEST（p365）**：执行离开 `llm_node()` 时，条件边上的 `tools_condition` 检查是否还有 tool call——**发现没有，结束对话**。`result["messages"]` 以最终 `AIMessage` 收尾，chatbot 显示答案并等待下一个问题。

#### 11.6 Expanding Your Agent: Adding a Weather Forecast Tool（p366）

##### 11.6.1 Implementing a Mock Weather Service（p366）

- 把 `main_01_01.py` 复制为 **`main_02_01.py`**，以便跟踪演进的每一步。
- 引入一个 **mock 天气服务**：为任意给定城镇模拟实时天气，返回**天气状况（sunny / foggy / rainy / windy）与温度**。

**Listing 11.10 WeatherForecastService（p367）**

```python
#A Define the get_forecast method, which returns a WeatherForecast object
class WeatherForecast(TypedDict):
    town: str
    weather: Literal["sunny", "foggy", "rainy", "windy"]
    temperature: int
class WeatherForecastService:
    _weather_options = ["sunny", "foggy", "rainy", "windy"]
    _temp_min = 18
    _temp_max = 31
    @classmethod
    def get_forecast(cls, town: str) -> Optional[WeatherForecast]:  #A
        weather = random.choice(cls._weather_options)
        temperature = random.randint(cls._temp_min, cls._temp_max)
        return WeatherForecast(town=town,
                               weather=weather,
                               temperature=temperature)
```
- 该 mock 服务**从 Cornwall 典型夏季区间随机选天气与温度**（`random.choice` + `random.randint(18, 31)`）。之后可换成真实天气 API。

##### 11.6.2 Creating the Weather Forecast Tool（p367）

```python
@tool
def weather_forecast(town: str) -> dict:
    """Get a mock weather forecast for a given town. Returns a
     WeatherForecast object with weather and temperature."""
    forecast = WeatherForecastService.get_forecast(town)
    if forecast is None:
        return {"error": f"No weather data available for '{town}'."}
    return forecast
```
- 传入城镇名，返回含 `weather` 与 `temperature` 的字典；**没有数据时返回 error 消息**（而不是抛异常）。

##### 11.6.3 Updating the Agent for Multi-Tool Support（p368）

```python
#A Define the tools list (in our case, search_travel_info and weather_forecast)
#B Instantiate the LLM model with the gpt-5-mini model and enable the Responses API for tool calling
#C Bind the tools to the LLM model, enabling tool-calling support
TOOLS = [search_travel_info, weather_forecast]  #A
llm_model = ChatOpenAI(
    model="gpt-5-mini",  #B
    use_responses_api=True  #B
)
llm_with_tools = llm_model.bind_tools(TOOLS)  #C
```

> [!note] 模块化增量式（p368，原文强调）
> **新增一个工具完全不需要改动 agent 的图结构**——所有编排都由 LLM 与 tool calling 协议处理。这正是 LangGraph + LangChain 的威力所在。

#### 11.7 Executing the Multi-Tool Agent（p368）

##### 11.7.1 Running the Multi-Tool Agent (Initial Behavior)（p368）

- 打上同样的断点，并在 `weather_forecast()` 开头也加断点。调试运行 `main_02_01.py`，输入：

```text
You: Suggest two Cornwall beach towns with nice weather
```

**INCORRECT BEHAVIOR: LLM DEFAULTS TO INTERNAL KNOWLEDGE（p369）**

```python
[{'name': 'weather_forecast', 'args': {'town': 'Newquay'},  'id': 'call_3nIgMLIFgMZBvVvrTHbRh2lj', 'type': 'tool_call'},
 {'name': 'weather_forecast', 'args': {'town': 'Falmouth'}, 'id': 'call_Qfv5ENGOXhEUUcAAEamDyoQU', 'type': 'tool_call'}]
```

> [!warning] 典型失败模式（务必记住）
> LLM **直接挑了两个它"知道"的城镇**（Newquay、Falmouth）去查天气，**完全没有咨询你的语义搜索工具**。这是**模型使用内部知识库而非你提供的工具**的典型表现——**出于可靠性与准确性考虑，这是我们要避免的**。
> **原因（p369）**：LLM 在**依据预训练知识行动**，默认使用它**已经"知道"的**关于 Cornwall 的东西，而不是查询你的**最新数据**。

##### 11.7.2 Improving LLM Tool Usage with System Guidance（p369）

**对策两步走**（把脚本另存为 `main_02_02.py`）：

**① 给每个工具加显式 description：**

```python
@tool(description="""Search travel information
about destinations in England.""")
def search_travel_info(query: str) -> str:
    ...
@tool(description="Get the weather forecast, given a town name.")
def weather_forecast(town: str) -> dict:
    ...
```

**② 在 `llm_node()` 里引入引导性 SystemMessage：**

```python
system_message = SystemMessage(content="""You are a helpful assistant
that can search travel information and get the weather forecast.
Only use the tools to find the information
you need (including town names).""")
current_messages.append(system_message)
```

**Listing 11.11 引导工具选择（p370）**

```python
#A Define the LLM node
#B Get the current messages from the agent state
#C Add a system message to the current messages, to set the behavior of the assistant
#D Append the system message to the current messages
#E Invoke the LLM model with the current messages. The LLM will decide whether to call the search tool or return an answer.
#F Return the response message, which contains the tool call or the answer
def llm_node(state: AgentState):  #A
    """LLM node that decides whether to call the search tool."""
    current_messages = state["messages"]  #B
    system_message = SystemMessage(content="""You are a helpful assistant
    that can search travel information and get the weather forecast.
    Only use the tools to find the information
    you need (including town names).""")  #C
    current_messages.append(system_message)  #D
    response_message = llm_with_tools.invoke(
        current_messages)  #E
    return {"messages": [response_message]}  #F
```

**效果（p370）**：现在 LLM 的第一次 tool call 变成：

```python
{'name': 'search_travel_info', 'args': {'query': 'beach towns in Cornwall'},
 'id': 'call_rJrYwfFG4BwaUPWBaQeUrn7o', 'type': 'tool_call'}
```

> [!tip] 手段与结论
> LLM **被强制先用语义搜索工具获取候选海滩城镇**，不再"凭自己的知识"挑。**这最小化了幻觉，并保证所用数据来自你的知识库。**

**多步链式调用（p371）**：从 `ToolMessage` 拿到候选城镇列表后，LLM 再为其中两个城镇发天气请求：

```python
AIMessage(content=[], ..., tool_calls=[
  {'name': 'weather_forecast', 'args': {'town': 'Newquay'},  'id': 'call_OoDb7UwfrWF8c79DrfK2w9mp', 'type': 'tool_call'},
  {'name': 'weather_forecast', 'args': {'town': 'St Ives'}, 'id': 'call_4Q4IaMIU9qO6sgfp4ls2Lwxw', 'type': 'tool_call'}], ...)
ToolMessage(content='{"town": "Newquay", "weather": "foggy", "temperature": 20}', name='weather_forecast', tool_call_id='...')
ToolMessage(content='{"town": "St Ives", "weather": "windy", "temperature": 22}', name='weather_forecast', tool_call_id='...')
```

**What If the Weather Isn't Good?（p372）**：若那些城镇天气不理想，LLM 会**再要两个城镇的天气**（很可能是因为前面的结果不满足 "nice weather" 的要求）：

```python
AIMessage(content=[], ..., tool_calls=[
  {'name': 'weather_forecast', 'args': {'town': 'Perranporth'}, 'id': 'call_LOqaMnreszfHb5vItFCapRSk', 'type': 'tool_call'},
  {'name': 'weather_forecast', 'args': {'town': 'Falmouth'},   'id': 'call_iaOeeYAIxK1lyShjwPdLWQ6b', 'type': 'tool_call'}], ...)
```
**这个过程一直持续，直到 agent 找到两个条件合适的城镇。**最终答案（p372）：

```text
Two beach towns in Cornwall with nice weather currently are:
1. Perranporth - The weather is sunny with a temperature of 31°C.
2. Falmouth - The weather is windy but still warm with a temperature of 28°C.
Would you like more information about these towns or other beach towns in Cornwall?
```

> [!abstract] 小结（p372）
> 通过**强化工具描述**并**用 system prompt 给出明确指令**，你可以引导 LLM **把工具使用串成多步、事实落地的工作流**——先搜索海滩城镇，再按实时天气过滤——产出**既动态又可靠**的答案。

> [!question] EXERCISE（p372，原文练习）
> 试着把 mock 天气工具换成真实 API，比如 **OpenWeatherMap**，使用 LangChain 的 OpenWeatherMap 集成。这样你的 agent 就真正实时了！

#### 11.8 Using Pre-Built Components for Rapid Development（p373）

- 到这一步你已经**从零搭了一个 agent**（接线图、编排工具调用、在调试器里逐步走查），对 tool calling 的底层机制有了扎实理解。
- 但对大多数**生产场景**，你希望**减少样板代码、加快速度**，同时在需要时**仍保留透明度与可观测性**。LangGraph 提供了 **pre-built agent 组件**（如 **react agent**），把这些编排逻辑封装好。

##### 11.8.1 Refactoring to Use the LangGraph React Agent（p373）

把 `main_02_02.py` 复制为 **`main_03_01.py`**，然后做四处改动：

**① 导入 `RemainingSteps` 工具（p373）**

```python
from langgraph.managed.is_last_step import RemainingSteps
```

**② 删掉手工绑定工具那行（p373）**

```python
llm_with_tools = llm_model.bind_tools(TOOLS)   # ← 删除
```
> 预置 agent 会**在内部替你做这件事**。

**③ 更新 `AgentState`，加 `remaining_steps` 字段（p373）**

```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], operator.add]
    remaining_steps: RemainingSteps
```
> 该字段让 agent **以受控方式管理还剩多少轮 tool-calling**。

**④ 删掉节点与建图代码（p373）**：删掉自定义的 `ToolsExecutionNode`、`llm_node`，以及任何显式的建图代码。**全部替换为一行预置 React agent 的实例化（p374）：**

```python
travel_info_agent = create_react_agent(
    model=llm_model,
    tools=TOOLS,
    state_schema=AgentState,
    prompt="""You are a helpful assistant that
    can search travel information and get the weather forecast.
    Only use the tools to find the information you need
    (including town names).""")
```

> [!tip] 对比：手写 vs 预置
> 手写版需要：`AgentState` + `ToolsExecutionNode` + `llm_node` + `StateGraph` + `add_conditional_edges(tools_condition)` + `add_edge("tools","llm_node")` + `set_entry_point` + `compile`。
> 预置版只需：**`create_react_agent(model, tools, state_schema, prompt)`** —— 注意 **`prompt` 参数把 system message 也接管了**。

##### 11.8.2 Running the Pre-Built Agent（p374）

```text
You: Suggest two Cornwall beach towns with nice weather
Assistant: Two beach towns in Cornwall with nice weather are:
1. St Ives - It has sunny weather with a temperature around 26°C.
2. Newquay - It also enjoys sunny weather with a temperature around 22°C.
Both towns are popular for their beautiful beaches and pleasant weather.
```
**同一问题同样得到正确、有依据的答案——代码量少得多。**

##### 11.8.3 Observing and Debugging with LangSmith（p374）

> [!note] 切换到高层抽象的常见顾虑（p374）
> **可见性丧失**：你怎么知道 agent 真的在按正确的推理步骤走？工具函数本身还能直接调试，但 **agent 内部的流转不那么暴露了**。这就是 **LangSmith** 的用武之地——它提供**对 agent 行为的完整追踪与检查**，包括 **tool calls、LLM 推理、以及中间状态**。

**ENABLING LANGSMITH TRACING（p374）**：在 `.env` 里加：

```text
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
LANGSMITH_API_KEY="<your-langsmith-api-key>"
LANGSMITH_PROJECT="langchain-in-action-react-agent"
```

**查看 trace（p375）**：登录 <https://smith.langchain.com>：
1. 在左侧 **Observability** 菜单选 **Tracing projects**。
2. 在右侧面板点你的项目（`langchain-in-action-react-agent`）。
3. 打开**最新的一条 trace**。

> [!info] 建议复习原书图表：第 375 页 - 图 11-4
> **核心结论：**LangSmith 的图形化 trace **把每一步 LLM 调用、每一次工具调用、以及消息流转都可视化**——**即使用了预置 agent，你依然保有审计、调试、理解它在每个阶段到底在做什么的能力。**

#### 11.9 Summary（p376）

- **LangGraph** 既能构建**确定性工作流**，也能构建**动态 LLM agent**，用的是**基于节点的**与**基于工具的**架构。
- 你可以注册工具（如语义搜索、天气 API），让 LLM **逐步选择并调用**它们。
- 通过**用断点单步走查代码**，可以追踪 **agent 推理、工具调用与消息流转**，用于调试与理解。
- **清晰的工具描述与 system message** 有助于**控制 LLM 行为并减少幻觉**。
- **多工具 agent 能把工具输出串成链**（例如先找城镇、再按天气过滤），**全部由 LLM 编排**。
- 使用**预置 agent 组件**（如 LangGraph React agent）能**大幅减少样板代码、加快开发**。
- **LangSmith 提供丰富的可观测性**，即使对高层 agent 抽象，也能展示**每一步 LLM 与每一次工具调用**。
- 这种 **agent 中心模式为后续更高级的 agent 与多 agent 系统打下基础**。

> [!question] 自测（Ch11）
> 1. agentic workflow 与 agent 的本质区别？为什么不能用硬编码 REST 调用代替 tool calling？
> 2. tool 的定义？function calling 与 tool calling 的演进关系？
> 3. [[ReAct]] 的 Re 与 Act 分别做什么？循环何时终止？
> 4. `@tool` 装饰器把什么暴露给 LLM？docstring 起什么作用？
> 5. 手写 OpenAI 工具注册 schema 的四个必需字段？谁负责真正执行工具？
> 6. `bind_tools()` 替你做了什么？`use_responses_api=True` 的意义？
> 7. `AgentState` 里 `Annotated[..., operator.add]` 的作用？
> 8. Listing 11.6 中 `_tools_by_name` 与 `tool_call_id` 各自的用途？
> 9. `ToolNode(TOOLS)` 与自定义 `ToolsExecutionNode` 的关系？
> 10. 图 11-2 的条件边如何判断走向？`tools_condition` 检查什么？
> 11. 为什么单工具 agent 会对一个问题发出**三个** tool call？
> 12. 多工具 agent 的首次错误行为是什么？根因？如何修复（两步）？
> 13. 为什么"天气不理想"时 LLM 会继续查更多城镇？这体现了什么能力？
> 14. 重构到 `create_react_agent` 的四步改动？
> 15. `remaining_steps: RemainingSteps` 的作用？
> 16. LangSmith 的四个环境变量与查看 trace 的三步操作？

### 第 12 章 Multi-agent systems（p377）

**This chapter covers（p377）**
- 把工具连接到数据源。
- 用 **router** 与 **supervisor** 模式组合多 agent 系统。
- 对多 agent 交互做**调试、测试与追踪**。

> [!abstract] 本章主线
> 第 11 章的旅游信息 agent 能回答目的地、路线、交通问题；但**真实应用常常需要多个各司其职的 agent 协作**。本章把它改造成**多 agent 旅游助手**：既能回答问题，也能**订酒店或 B&B**。
> 路线：**先建"住宿预订 agent"** → **再用 router 把它与旅游信息 agent 组合** → **再用 supervisor 处理跨领域的复合问题**。

#### 12.1 Building an Accommodation Booking Agent（p378）

- 出发点：要做一个实用的旅行助手，**只有信息检索不够，还需要"能行动"**。
- 本节从零开发住宿预订 agent，先造两个工具：
  1. **酒店预订工具**——基于**本地房间可用性数据库**。
  2. **B&B 预订工具**——来自**外部 REST API**。
- 最终得到一个 **ReAct 风格 agent**，能**查询并预订 Cornwall 的酒店与 B&B 房间**。根据用户请求，它会用**其中一个或两个**工具。

##### 12.1.1 Hotel Booking Tool（p378）

- 用 **LangChain SQL Database Toolkit**，它**把一个 SQL 数据库暴露为一组 agent 工具**。这让 agent 能**跑查询、取酒店详情、查房间可用性——全部通过 tool call，不需要你在 prompt 里写裸 SQL**。
- 酒店数据（当前优惠与可用性）存在本地 SQLite 数据库 **`cornwall_hotels.db`**，由后端合作方保持更新——**我们不用担心数据怎么被推过来，只要相信它在那儿并按需刷新**。

> [!warning] IMPORTANT（p378 原文）
> 启动 SQLite shell **推荐用普通的 Command Prompt（cmd）而不是 PowerShell**，因为 **PowerShell 可能返回错误**。本节假设 SQLite 已安装；如未安装见 **§10.3.1 与 Appendix D**（含如何把安装目录加入系统 `Path`）。

**步骤（把 `main_03_01.py` 复制为 `main_04_01.py`，p378）：**
1. 建一个名为 **`hotel_db`** 的文件夹。
2. 把提供的 SQL schema 文件 **`cornwall_hotels_schema.sql`** 放进去。
3. 打开**普通命令提示符**（VS Code 内或从 Windows 搜索框用 `cmd`），导航到该文件夹并建库：

```bat
\ch11>cd hotel_db
\ch11\hotel_db>sqlite3 cornwall_hotels.db < cornwall_hotels_schema.sql
```

**验证（p379）：**

```bat
\ch11\hotel_db>sqlite3 cornwall_hotels.db
sqlite> .tables
sqlite> SELECT * FROM hotels;
sqlite> SELECT * FROM hotel_room_offers;
```

**Python 实现（p379）：**

```python
from langchain_community.utilities.sql_database import SQLDatabase
from langchain_community.agent_toolkits import SQLDatabaseToolkit
hotel_db = SQLDatabase.from_uri("sqlite:///hotel_db/cornwall_hotels.db")
hotel_db_toolkit = SQLDatabaseToolkit(db=hotel_db, llm=llm_model)
hotel_db_toolkit_tools = hotel_db_toolkit.get_tools()
```

> [!tip] 关键洞察
> `SQLDatabaseToolkit(db=..., llm=...).get_tools()` **一次拿到一整套 SQL 工具**（后面 supervisor trace 里出现的 `sql_db_query` 就是其中之一）。**这就是"把数据源接成工具"的现成做法**——对应本章 "Connecting tools to data sources"。

##### 12.1.2 B&B Booking Tool（p379）

- 该工具从 **REST 服务**取 B&B 房间可用性；**开发与测试阶段先 mock 这个服务**。
- 先定义返回类型，再写 mock 实现（**Listing 12.1**，书中给的是精简版 mock 数据，完整实现在配套源码里）。

**Listing 12.1 BnB Booking Service（p380）**

```python
class BnBBookingService:  #A
    @staticmethod
    def get_offers_near_town(town: str, num_rooms: int) -> List[BnBOffer]:  #B
        mock_bnb_offers = [  #C
            {"bnb_id": 1, "bnb_name": "Seaside BnB",
             "town": "Newquay", "available_rooms": 3,
             "price_per_room": 80.0},
            {"bnb_id": 2, "bnb_name": "Surfside Guesthouse",
             "town": "Newquay", "available_rooms": 2,
             "price_per_room": 85.0},
            # Falmouth
            {"bnb_id": 3, "bnb_name": "Harbour View BnB",
             "town": "Falmouth", "available_rooms": 4,
             "price_per_room": 78.0},
            {"bnb_id": 4, "bnb_name": "Seafarer's Rest",
             "town": "Falmouth", "available_rooms": 1,
             "price_per_room": 90.0},
            ...
            # Port Isaac
            {"bnb_id": 27, "bnb_name": "Port Isaac View BnB",
             "town": "Port Isaac", "available_rooms": 2,
             "price_per_room": 99.0},
            {"bnb_id": 28, "bnb_name": "Fisherman's Cottage BnB",
             "town": "Port Isaac", "available_rooms": 2,
             "price_per_room": 101.0},
            # Fowey
            {"bnb_id": 29, "bnb_name": "Fowey Quay BnB",
             "town": "Fowey", "available_rooms": 2,
             "price_per_room": 94.0},
            {"bnb_id": 30, "bnb_name": "Riverside Rest BnB",
             "town": "Fowey", "available_rooms": 2,
             "price_per_room": 96.0},
        ]
        offers = [offer for offer in
                  mock_bnb_offers
                  if offer["town"].lower() == town.lower()
                  and offer["available_rooms"] >= num_rooms]
        return offers
```
> `#A` 定义 BnB 预订服务；`#B` 定义方法（输入城镇与房间数，返回 `List[BnBOffer]`）；`#C` mock 的 BnB 优惠数据。
> 过滤逻辑两个条件：**城镇名（大小写不敏感）相等** **且** **可用房间数 ≥ 请求房间数**。

**Listing 12.2 BnB Availability tool（p381）**

```python
#A Define the BnB availability tool
#B Define the input and return type of the BnB availability tool
@tool(description="""Check BnB room availability and
price for a destination in Cornwall.""")  #A
def check_bnb_availability(destination: str, num_rooms: int) -> List[Dict]:  #B
    offers = BnBBookingService.get_offers_near_town(
        destination, num_rooms)
    if not offers:
        return [{"error": f"No available BnBs found in {destination} for {num_rooms} rooms."}]
    return offers
```

> [!warning] 原文瑕疵
> Listing 12.2 在 `if not offers: return [...]` 之后**又多了一行重复的 `return offers`**（死代码）。另外 Listing 12.1 的 mock 数据里 `"price_per_room": 90.0},,` 出现了**两个逗号**。二者均为原书排版问题。

##### 12.1.3 ReAct Accommodation Booking Agent（p381）

- 两个工具齐了，就可以建 **ReAct 住宿预订 agent**。**若用户没有指定偏好，agent 会同时搜索酒店与 B&B 的可用房间。**

```python
#A Define the booking tools, which are the tools from the hotel database toolkit and the BnB availability tool
#B Create the accommodation booking agent
BOOKING_TOOLS = hotel_db_toolkit_tools + \
    [check_bnb_availability]  #A
accommodation_booking_agent = create_react_agent(  #B
    model=llm_model,
    tools=BOOKING_TOOLS,
    state_schema=AgentState,
    prompt="""You are a helpful assistant that can check
    hotel and BnB room availability and price for a
    destination in Cornwall. You can use the tools to
    get the information you need. If the users does
    not specify the accommodation type, you should
    check both hotels and BnBs.""",
)
```

> [!tip] 注意 prompt 里的兜底规则
> **"If the users does not specify the accommodation type, you should check both hotels and BnBs."** —— 这是显式写明**默认行为**，避免 agent 只查一种。（原文 `users does` 应为 `user does`。）

**运行（p382）**：在 `chat_loop()` 里把 agent 那行替换为 `result = accommodation_booking_agent.invoke(state)`，调试运行 `main_04_01.py`：

```text
UK Travel Assistant (type 'exit' to quit)
You: Are there any hotel or BnB rooms available in Penzance?
→ I have found Penzance Pier BnB with available rooms at £95 per room, and Cornish
  Charm BnB with 3 available rooms at £87 per room.
  For hotels, Penzance Palace has 3 available rooms with prices of £130 for a
  single room and £200 for a double room. Would you like to book a room or need
  more information?
```
**可以看到 agent 同时用了两个工具**，分别从酒店数据库与 mock B&B 服务取回结果。

> [!note] 到此为止的问题（p383）
> 你**同时有了**旅游信息 agent 与住宿预订 agent，但它们**仍然是断开的**——你只能用其中一个，**无法在同一段对话里获得统一体验**。下一节就用 **multi-agent 旅游助手**把两者合起来。

#### 12.2 Building a router-based Travel assistant（p383）

> [!note] 设计问题与解法
> 如何把两个 agent 组合起来提供**无缝体验**（同一对话里既能答旅游信息、又能处理住宿预订）？常见且有效的解法是引入一个 **router agent**：它作为**智能入口**，接收用户消息、**判断该由哪个专业 agent 处理**、然后**分派任务**。

##### 12.2.1 Designing the Router Agent（p383）

- 把 `main_04_01.py` 复制为 **`main_05_01.py`**，并引入支持图工作流的库：

```python
from langgraph.graph import StateGraph, END
from langgraph.types import Command
class AgentType(str, Enum):
    travel_info_agent = "travel_info_agent"
    accommodation_booking_agent = "accommodation_booking_agent"
class AgentTypeOutput(BaseModel):
    agent: AgentType = Field(...,
                             description="Which agent should handle the query?")
```

> [!tip] 为什么要 `with_structured_output`
> ```python
> llm_router = llm_model.with_structured_output(AgentTypeOutput)
> ```
> 通过让 OpenAI LLM client **按这个结构化格式产出响应**，就**完全消除了字符串解析与手工后处理的需要**。router **永远只会产出** `"travel_info_agent"` 或 `"accommodation_booking_agent"` 两者之一。

##### 12.2.2 Routing Logic（p384）

**Router 的核心就是它的 system prompt（p384）：**

```python
ROUTER_SYSTEM_PROMPT = (
"""You are a router. Given the following user message,
decide if it is a travel information question
(about destinations, attractions, or general travel info) """
"""or an accommodation booking question (about hotels,
BnBs, room availability, or prices).\n"""
"""If it is a travel information question,
respond with 'travel_info_agent'.\n"""
"""If it is an accommodation booking question,
respond with 'accommodation_booking_agent'."""
)
```

**Listing 12.3 Router Agent 节点（p385）**

```python
#A Get the messages from the state
#B Get the last message from the messages list
#C Check if the last message is a HumanMessage
#D Get the content of the last message
#E Create the router messages, including the system prompt and the user input
#F Invoke the router model, which returns the relevant agent name
#G Get the agent name from the router response
#H Return the command to update the state and go to the agent
#I If the last message is not a HumanMessage, return the command to update the state and go to the travel_info_agent (default agent)
def router_agent_node(state: AgentState) -> Command[AgentType]:
    """Router node: decides which agent
    should handle the user query."""
    messages = state["messages"]  #A
    last_msg = messages[-1] if messages else None  #B
    if isinstance(last_msg, HumanMessage):  #C
        user_input = last_msg.content  #D
        router_messages = [  #E
            SystemMessage(content=ROUTER_SYSTEM_PROMPT),
            HumanMessage(content=user_input)
        ]
        router_response = llm_router.invoke(
            router_messages)  #F
        agent_name = router_response.agent.value  #G
        return Command(update=state,
                       goto=agent_name)  #H
    return Command(update=state,
                   goto=AgentType.travel_info_agent)  #I
```

> [!note] `Command` 的作用（p385，核心机制）
> router 取出用户消息，与 system prompt 一起提交给 LLM；LLM 返回 `AgentTypeOutput` 结构化输出（含目标 agent 名）；router 随后用 **`Command`** 把对话流**重定向到图中的被选节点**。
> - **在简单工作流里，`Command` 可以把未改动的 state 直接交接给新节点**（`update=state`）。
> - **它也允许在更复杂的流程里更新 state。**

##### 12.2.3 Building the Multi-Agent Graph（p385）

**Listing 12.4 基于 router 的多 agent 旅游助手图（p386）**

```python
#A Define the graph
#B Add the router agent node
#C Add the travel info agent node
#D Add the accommodation booking agent node
#E Add the edge from the travel info agent to the end
#F Add the edge from the accommodation booking agent to the end
#G Set the entry point to the router agent
#H Compile the graph
graph = StateGraph(AgentState)  #A
graph.add_node("router_agent", router_agent_node)  #B
graph.add_node("travel_info_agent", travel_info_agent)  #C
graph.add_node("accommodation_booking_agent", accommodation_booking_agent)  #D
graph.add_edge("travel_info_agent", END)  #E
graph.add_edge("accommodation_booking_agent", END)  #F
graph.set_entry_point("router_agent")  #G
travel_assistant = graph.compile()  #H
```

> [!tip] 关键观察（p386，原文强调）
> **你唯一显式定义的边**，是**从旅游信息 agent 与住宿预订 agent 到工作流结束**的那两条。**从 router 到专业 agent 的连接是在运行时由 LLM 的响应动态决定的，并通过 `Command` 处理。** 这正是"确定性骨架 + 动态分支"的结合。

> [!info] 建议复习原书图表：第 387 页 - 图 12-1
> **核心结论：这是一个混合架构（hybrid architecture）**——**上层是确定性的、工作流驱动的路由逻辑**；**下层每个专业 agent 用自己的工具集、走 agentic 的、基于工具的决策过程**，本质上更灵活、更动态。

##### 12.2.4 Trying Out the Router Agent（p387）

调试运行 `main_05_01.py`，试两个查询：
- **"What are the main attractions in St Ives?"** → 路由到 **travel information agent**（LangSmith trace 见图 12.2）。
- **"Are there any rooms available in Penzance this weekend?"** → 分派到 **accommodation booking agent**。

> [!warning] 这种设计的重要限制（p387，务必记住）
> **每个用户问题只被路由到单个 agent 处理**——换句话说，**每个查询在这条工作流里走的是"单程票（one-way ticket）"**。router 做一次干净、无歧义的交接，被选中的 agent **直接回答用户，然后工作流就结束了**。

#### 12.3 Handling Multi-Agent Requests with a Supervisor（p389）

> [!note] router 的失效场景（p389）
> 前一节的 workflow-based 架构适合**简单的单一目的查询**（能清晰路由到旅游信息 agent **或**住宿预订 agent）。但如果问题**横跨两个领域**呢？例如：
> **"Can you find a nice seaside Cornwall town with good weather right now and find availability and price for one double hotel room in that town?"**
> 用 router 设计**无法有效回答**，因为**它需要两个 agent 协作并共享中间结果**。

**解法**：把架构转向**更灵活、可协作的 agent 系统**——让多个专业 agent 作为"**子工具（sub-tools）**"被一个更高层的管理者协调。在 LangGraph 里这正是 **Supervisor** 的用武之地：**一个内置组件，用于编排多个 agent，让它们协作处理复杂请求**。

##### 12.3.1 The Supervisor Pattern: An Agent of Agents（p389）

- 概念上，Supervisor 是 **"agent of agents"（agent 的 agent）**。它作为编排者，管理一组其他 agent（这些 agent 自身也可能用工具），并决定**激活哪个 agent**——**在同一次工作流里可能多次激活**。
- **每个 agent 充当一个专业工具**，Supervisor 按需调用。

**安装与导入（p389）：**

```bash
pip install langgraph-supervisor
```

```python
from langgraph_supervisor.supervisor import create_supervisor
```

**Listing 12.5 设置叶子 agent（p390）**

```python
#A Define the booking tools, which are the tools from the hotel database toolkit and the BnB availability tool
#B Create the accommodation booking agent
travel_info_agent = create_react_agent(
    model=llm_model,
    tools=TOOLS,
    state_schema=AgentState,
    name="travel_info_agent",
    prompt="""You are a helpful assistant that can search
    travel information and get the weather forecast.
    Only use the tools to find the information you
    need (including town names).""",
)
BOOKING_TOOLS = hotel_db_toolkit_tools + [
    check_bnb_availability]  #A
accommodation_booking_agent = create_react_agent(  #B
    model=llm_model,
    tools=BOOKING_TOOLS,
    state_schema=AgentState,
    name="accommodation_booking_agent",
    prompt="""You are a helpful assistant that can check
    hotel and BnB room availability and price for a
    destination in Cornwall. You can use the tools
    to get the information you need. If the users
    does not specify the accommodation type, you
    should check both hotels and BnBs.""",
)
```

> [!note] 与第 11 章唯一的差别：`name=` 参数（p390）
> 被 Supervisor 管理的 agent **必须各有一个唯一名字**（`name="travel_info_agent"` / `name="accommodation_booking_agent"`）——**Supervisor 靠名字把它们当工具调用**。

**Listing 12.6 设置 Supervisor agent（p391）**

```python
#A Create the supervisor
#B Define the agents to be used by the supervisor
#C Define the LLM model to be used by the supervisor to be a high-grade model like gpt-5
#D Define the prompt for the supervisor (the system prompt) that will be used to guide the supervisor's behavior
#E Compile the supervisor, which is a LangGraph graph
travel_assistant = create_supervisor(  #A
    agents=[travel_info_agent,
            accommodation_booking_agent],  #B
    model=ChatOpenAI(model="gpt-5",
                     use_responses_api=True),  #C
    supervisor_name="travel_assistant",
    prompt=(  #D
        """You are a supervisor that manages two agents:
        a travel information agent and an accommodation booking agent. """
        """You can answer user questions that might require
        calling both agents when needed. """
        """Decide which agent(s) to use for each user request
        and coordinate their responses."""
    )
).compile()  #E
result = travel_assistant.invoke(state)
```

> [!tip] 配置 Supervisor ≈ 配置 ReAct agent，只是把"工具列表"换成"agent 列表"（p391）
> **因为 Supervisor 需要分析复杂的多步请求并协调多个 agent，最好用更强大的 LLM 模型（如 `gpt-5`）**，以最大化准确性与任务分解质量。
> **TIP（p391）**：试着给 Supervisor 换不同模型（如 `gpt-5`）做实验，比较助手处理**越来越复杂、多面（multi-faceted）**的问题时的表现。

##### 12.3.2 From "One-Way" to "Return Ticket" Interactions（p392）

> [!note] 核心区别（务必记住）
> | 架构 | 交互形态 | 能力 |
> |---|---|---|
> | **workflow-based router** | **"one-way ticket"（单程票）**：每个问题**只路由一次**、只给一个特定 agent | 适合单一意图 |
> | **Supervisor** | **"return tickets"（往返票）**：可以在**同一次会话里多次回访**各 agent，收集、合并、推理中间结果 | 能处理**更复杂、开放式、多部分**的查询 |

> [!info] 建议复习原书图表：第 392 页 - 图 12-3
> **核心结论：**在 Supervisor 架构下，**高层（supervisor）与低层（agent/tool）的编排都采用基于工具的方式**，最大化灵活性与可组合性。**Supervisor 成为中央决策者**，确保对每个复杂旅行请求激活**正确的 agent（或 agent 序列）**。

> [!warning] 原文瑕疵（图 12-3 说明文字）
> 图 12-3 的 caption 写的是 **"the router agent dispatches user queries to either the travel information agent or the accommodation booking agent..."**——这**与图 12-1 的 caption 几乎完全相同**，并未描述 supervisor。**明显是复制粘贴未修改**。以正文（"Supervisor 是中央决策者"）为准。

##### 12.3.3 Trying out the Supervisor agent（p392）

调试运行 `main_06_01.py`（**开启 LangSmith tracing**），输入复合问题：

```text
You: Can you find a nice seaside Cornwall town with good weather right now and
find availability and price for one double hotel room in that town?
```

**LangSmith trace 中的关键步骤（p394-395，`travel_assistant` 是 supervisor）：**

```text
travel_assistant
  tools
    transfer_to_travel_info_agent
travel_info_agent
  tools
    search_travel_info
  tools
    weather_forecast
travel_assistant
  tools
    transfer_to_accommodation_booking_agent
accommodation_booking_agent
  tools
    check_bnb_availability
  tools
    sql_db_query
```

> [!abstract] 这条 trace 说明了什么（p395）
> 基于 supervisor 的旅游助手**成功协调了两个 agent**，按需使用**每个 agent 及其底层工具**来完整回答用户问题。
> **技术上讲：agent 现在被当作工具来编排（agents are now orchestrated as tools），而 Supervisor 动态管理这种协作。**
> 注意 `transfer_to_travel_info_agent` / `transfer_to_accommodation_booking_agent` 这两个**自动生成的"转移"工具**——**这就是 supervisor 调用 agent 的实际机制**。

#### 12.4 Summary（p395）

- 通过集成**外部工具**（如 SQL 数据库与 REST API），agent 能**获取实时数据并执行超越简单信息检索的动作**。
- **基于 router 的 agent 设计**通过把每个用户查询导向**最合适的专业 agent** 来实现模块化，**简化单任务场景**。
- **Supervisor 模式更进一步**，编排 agent 之间的**协作**，使**多个 agent 可以一起**回答复杂的、多部分的问题。
- 用 **LangSmith 做追踪与调试**能提供对 **agent 决策与工具使用**的宝贵可见性，让**优化与扩展**系统更容易。

> [!question] 自测（Ch12）
> 1. 为什么"只有信息检索不够"？本章两个工具分别接什么数据源？
> 2. 为什么启动 SQLite shell 推荐用 cmd 而不是 PowerShell？
> 3. `SQLDatabaseToolkit` 解决了什么问题？`get_tools()` 返回什么？
> 4. B&B mock 服务的过滤条件有哪两个？
> 5. 住宿预订 agent 的 prompt 里那条"兜底规则"是什么？
> 6. router agent 的设计三件套（Enum / Pydantic model / `with_structured_output`）各自作用？
> 7. `Command(update=..., goto=...)` 的两层含义？
> 8. 图 12-4 里哪些边是显式的、哪些是动态的？
> 9. router 架构的 "one-way ticket" 限制是什么？
> 10. supervisor 模式下为什么必须给每个 agent 唯一的 `name`？
> 11. 为什么 supervisor 建议用更强的模型？
> 12. "one-way ticket" vs "return tickets" 的区别？
> 13. trace 里的 `transfer_to_*_agent` 是什么？说明 supervisor 的什么机制？
> 14. 本章 trace 里出现了哪些具体工具名？分别属于哪个 agent？

### 第 13 章 Building and consuming MCP servers（p396）

**This chapter covers（p396）**
- [[MCP]]（Model Context Protocol）的**目的与架构**。
- **构建并暴露你自己的 MCP server**（以天气工具为例）。
- **测试与消费** MCP server 及其工具。
- 把**远程 MCP 工具与本地工具一起**集成进 agent。

> [!abstract] 本章主线
> **问题**：让 AI agent 可靠地访问并使用外部上下文，一直是应用开发者的核心挑战。直到不久前，**集成多个数据源意味着把每个源各自包成一个工具，常常还用不同的协议**——这是一项**重复的、耗时的、在各团队之间反复做**的工作。
> **解法**：由 **Anthropic 提出的 MCP** 定义了一种**统一的方式**，让服务**通过 MCP server 暴露工具**。Agent（即 **MCP host**）通过 **MCP client** 连到这些 server，**发现并调用远程工具就像调用本地工具一样容易**。**集成工作被推回它该在的地方——数据源那一侧**，开发者就能专注于造能干的 agent，而不是重复实现同样的 wrapper。
> **生态**：自 **2024 年末**发布以来，MCP 迅速成为**事实标准**。OpenAI、Google 等主流 LLM 厂商已在 API 与 SDK 中采纳；公共 MCP 门户上**已有数千个工具**可用。
> **本章动线**：核心协议与架构 → 生态 → **自建一个基于 AccuWeather 的天气 MCP server** → 测试 → 集成进 agent → 远程工具与本地逻辑混合 → 客户端配置与最佳实践。

#### 13.1 Introduction to MCP Servers（p397）

##### 13.1.1 The Problem: Context Integration at Scale（p399）

- 如前几章所见，LLM agent 通常通过**注入到请求里的工具**消费外部数据。
- **每来一个新的上下文源**（天气 API、文档数据库、搜索服务）就**意味着再写一个 wrapper 工具并集成到 agent**，而且往往遵循**略有不同的约定与协议**。
- 这不仅**重复**，而且**同一份工作被无数团队重复做**。想象每个 agent 开发者都在花时间包装同一批公共 API，或每个组织都手搓标准服务的集成——**这种方式根本无法扩展**，尤其在可能的工具与上下文源越来越多的情况下。

##### 13.1.2 The Solution: The Model Context Protocol (MCP)（p399）

- MCP 的对策是：为数据与服务提供方提供**标准化的方式**，让他们**通过 MCP server 暴露工具**。开发者只需"**订阅**"MCP server 并使用其暴露的工具，**额外工作量极小**。
- 协议定义一个**经典的 client-server 架构**（见图 13.1）：**MCP host 进程**（agent 或应用）用 **MCP client** 连到**一个或多个 MCP server**；**每个 MCP server 可以暴露一组工具，agent 只用自己需要的那些**。

> [!info] 建议复习原书图表：第 398 页 - 图 13-1
> **核心结论：**MCP host 通过 **MCP client** 同时连接**本地与远程 MCP server**，每个 server 暴露由各种资源支撑的工具。**这套统一架构让 agent 既能访问本地文档、又能访问在线服务，且都走标准化工具接口。**
> **两种传输（务必记住）**：
> | 类型 | 传输方式 | 典型场景 |
> |---|---|---|
> | **Remote MCP server** | **StreamableHTTP** | 生产环境 |
> | **Local MCP server** | **STDIO** | 开发，或访问本地资源（如文件） |
>
> 本章**假定你用的是远程 MCP server**（即便它跑在你自己的电脑上）。

> [!note] 关键承诺（p399）
> 一旦配置好，**来自 MCP server 的工具与本地工具的集成方式完全一致**，遵循的就是你前面学过的 tool calling 协议。**如果你的 agent 是模块化、架构良好的，常常完全不需要改任何逻辑就能支持远程 MCP 工具。**

> [!note] p399 NOTE（原文）
> **MCP 不止于工具**——它还可以标准化 **prompts、files 与其他 resources 的共享方式**。本书聚焦工具暴露。深入阅读见 Anthropic 原始文章：<https://www.anthropic.com/news/model-context-protocol>。

##### 13.1.3 The MCP Ecosystem（p400）

**表 13.1 MCP server 门户（p400）**

| Portal | Description |
|---|---|
| <https://github.com/modelcontextprotocol/servers> | **Anthropic 官方 MCP 门户**，列出官方与社区 server |
| <https://mcp.so/> | 社区驱动的目录，**超过 16,000 个 server** |
| <https://smithery.ai/> | **超过 5,000 个工具**，大多符合 MCP |
| <https://mcpservers.org/> | 约 **1,500 个 server** 的集合 |

#### 13.2 How to Build MCP Servers（p400）

##### 13.2.1 Essential Resources for MCP Server Development（p400）

- 协议的官方枢纽是 **modelcontextprotocol.io**，提供架构、设计原则、教程与完整协议规范。

> [!tip] p401 TIP（原文）
> 特别关注 **MCP 协议规范**（<https://modelcontextprotocol.io/specification>），它**定期更新**，详述协议的方方面面——包括**传输机制、安全考量与最佳实践**。规范本身是**技术无关（technology-agnostic）**的，因此**无论你用什么语言或平台都有价值**。

> [!warning] p401 明确建议：不要从零实现 MCP
> 虽然理解协议很关键，但**不建议在你的应用里从零实现 MCP**。那意味着**重复大量工作**，而且你很可能最终**重新实现成熟 SDK 已经解决的功能**。应当**使用官方的语言专用 SDK**。

##### 13.2.2 Official Language-Specific MCP SDKs（p401）

- 官方 MCP GitHub 仓库汇总了多种资源，重点是**官方 SDK**，覆盖 **Python、JavaScript、Java、Kotlin、C#** 等主流语言。本书主要聚焦 Python，但同样原则适用于其他语言。

**FastMCP 1（p401）**
- 最初的 Python SDK，常称 **FastMCP 1**：<https://github.com/modelcontextprotocol/python-sdk>
- 为社区提供了**第一个健壮的** Python 构建/消费 MCP server 的框架。

**FastMCP 2（p401-402）**
- 在 FastMCP 1 的经验基础上，MCP 社区发布了 **FastMCP 2**——一次**重大升级**，解决了原始实现的局限并**更贴近最新协议规范**。主要改进：
  - **更简单的部署与 server 组合（server composition）**。
  - **增强的安全特性**。
  - **改进的客户端连接与高级能力**，如**动态工具重写（dynamic tool rewriting）**。
  - **内置测试工具**与**面向其他库的集成钩子**。
- 仓库：<https://github.com/jlowin/fastmcp>；文档与教程：<https://gofastmcp.com/getting-started/welcome>
- **本书动手示例使用 FastMCP 2**。

##### 13.2.3 Consuming MCP Servers in LLM Applications and Agents（p402）

> [!note] OpenAI 原生支持（p402）
> **OpenAI 的 API 通过 Responses API 原生支持由公共 MCP server 提供的工具**。你不仅能**发现并引用**这些工具，**OpenAI 还会替你执行它们**——在很多情况下**不需要手工写客户端代码**。

> [!tip] p402 TIP（原文）
> 查阅 OpenAI 关于远程 MCP 工具集成的文档。流程很简单，但**建议仔细考虑你的授权策略**——决定这些调用是**自动批准**还是**交互式批准**。

**企业环境下的两种做法（p402）**：在许多企业环境里，**MCP server 可能只在组织边界内可用**，因此**不能指望 OpenAI Responses API 替你执行远程工具**。此时有两条主要路径：

1. **使用 FastMCP Client**：官方 FastMCP SDK 提供客户端能力，可**直接连接、认证并消费** MCP server 的工具。
2. **利用 LangChain / LangGraph 集成**：如果你用 LangGraph 或 LangChain 开发 agent，可以用 **LangChain MCP client 库**——特别是 **`MultiServerMCPClient`** 类——**通过简单的配置接口聚合并消费来自多个 MCP server 的工具**。

#### 13.3 Building a Weather MCP Server（p402）

- 目标：把前几章用的 **mock 天气工具换成真实的天气 MCP server**（基于 **AccuWeather REST API**），并把它集成进之前建的某个 agent 方案。

##### 13.3.1 Implementing the MCP Server（p402）

**① 获取 API key（p403）**：去 AccuWeather 开发者门户注册（免费：<https://developer.accuweather.com/signup>）。注册完会跳到 **subscriptions 页面**（<https://developer.accuweather.com/subscriptions>），你会看到 **Default App 及其 API key**，复制它。

**② 写入 `.env`（p403）**

```text
ACCUWEATHER_API_KEY=<Your API key>
```

**③ 建文件（p403）**：在 `ch11` 文件夹下建 `mcp` 文件夹，并在其中建空的 `accuweather_mcp.py`。

**Listing 13.1 AccuWeather MCP server（p404-405，改编自 <https://github.com/adhikasp/mcp-weather>）**

```python
import os
import json
from typing import Dict
from fastmcp import FastMCP
from dotenv import load_dotenv
from aiohttp import ClientSession
load_dotenv()  #A
mcp = FastMCP("mcp-accuweather")  #B
@mcp.tool(description="""Get weather conditions
for a location.""")  #C
async def get_weather_conditions(location: str) -> Dict:
    """Get weather conditions for a location."""
    api_key = os.getenv("ACCUWEATHER_API_KEY")  #D
    base_url = "http://dataservice.accuweather.com"
    async with ClientSession() as session:
        location_search_url = f"{base_url}/locations/v1/cities/search"
        params = {  #E
            "apikey": api_key,
            "q": location,
        }
        async with session.get(location_search_url,
                               params=params) as response:
            locations = await response.json()  #F
            if response.status != 200:
                raise Exception(f"""Error fetching location
                data: {response.status}, {locations}""")
            if not locations or len(locations) == 0:
                raise Exception("Location not found")
            location_key = locations[0]["Key"]  #G
            current_conditions_url = \
                f"{base_url}/currentconditions/v1/{location_key}"
            params = {  #H
                "apikey": api_key,
                "details": "true"
            }
            async with session.get(current_conditions_url,
                                   params=params) as response:
                current_conditions = \
                    await response.json()  #I
                if current_conditions and len(current_conditions) > 0:
                    current = current_conditions[0]  #J
                    current_data = {
                        "temperature": {
                            "value": current["Temperature"]["Metric"]["Value"],
                            "unit": current["Temperature"]["Metric"]["Unit"]
                        },
                        "weather_text": current["WeatherText"],
                        "relative_humidity": current.get("RelativeHumidity"),
                        "precipitation": current.get("HasPrecipitation", False),
                        "observation_time": current["LocalObservationDateTime"]
                    }
                else:
                    current_data = "No current conditions available"
                return {  #K
                    "location": locations[0]["LocalizedName"],
                    "location_key": location_key,
                    "country": locations[0]["Country"]["LocalizedName"],
                    "current_conditions": current_data,
                }
if __name__ == "__main__":
    mcp.run(transport="streamable-http",  #L
            host="127.0.0.1",
            port=8020, path="/accu-mcp-server")
```

> `#A` 加载环境变量；`#B` 初始化 FastMCP；`#C` 定义 MCP 工具；`#D` 取 AccuWeather API key；`#E` 地点搜索参数；`#F` 取地点列表；`#G` 取 location key；`#H` 当前天气参数；`#I` 取当前天气；`#J` 格式化当前天气；`#K` 返回结构化内容；`#L` 运行 MCP server。

> [!note] 核心逻辑（p406）
> **两跳 REST 调用**：① 先查 AccuWeather 的 **locations REST endpoint** 把用户输入解析成 **`location_key`**；② 再用 `location_key` 查 **current conditions**（`details=true`）。
> 实现依赖 **`fastmcp` 包（即 FastMCP 2）**——它应已在你的虚拟环境中安装（列在 `requirements.txt` 里）。

**启动 server（p406）：**

```bat
C:\Github\building-llm-applications\ch11>env_ch11\Scripts\activate
(env_ch11) C:\Github\building-llm-applications\ch11>cd mcp
(env_ch11) C:\Github\building-llm-applications\ch11\mcp>python accuweather_mcp.py
```

```text
INFO:     Started server process [20712]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8020 (Press CTRL+C to quit)
```

##### 13.3.2 Trying out the MCP Server with MCP Inspector（p406）

> [!note] MCP Inspector 的价值（p406）
> 交互式测试新 MCP server **最快的方式之一**。它提供**友好的界面**，让你**连到任意 MCP server、浏览其工具、跑实时查询**，而**不需要写任何客户端代码**。在把它集成进应用之前**先用 Inspector 建立信心**，是很好的做法。

**安装（p406）**：MCP Inspector 是 **Node.js 应用**，需先装 Node.js（<https://nodejs.org>）。建议在项目目录下新建文件夹（如 `ch11/mcp-inspector`），然后用 `npx` 启动：

```bat
c:\Github\building-llm-applications\ch11\mcp-inspector>npx @modelcontextprotocol/inspector
```

```text
Need to install the following packages:
@modelcontextprotocol/inspector
Ok to proceed? (y) y
Starting MCP inspector...
⚙️ Proxy server listening on localhost:6277
🔑 Session token:
8722a69c8ccf491da9862c288957a8cb4451b88d1f5e0539767d2b601d42c1e6
Use this token to authenticate requests or set DANGEROUSLY_OMIT_AUTH=true to disable auth
🚀 MCP Inspector is up and running at:
http://localhost:6274/?MCP_PROXY_AUTH_TOKEN=8722a69c8ccf491da9862c288957a8cb4451b88d1f5e0539767d2b601d42
🌐 Opening browser...
```
> 注意真实 token 是 **64 位十六进制字符串**；可用于**请求认证**，或设 `DANGEROUSLY_OMIT_AUTH=true` **关闭认证**。

**连接到天气 MCP server（p408）**：在左侧界面填：

| 配置项 | 值 |
|---|---|
| **Transport Type** | **Streamable HTTP** |
| **URL** | `http://127.0.0.1:8020/accu-mcp-server` |
| **Connection Type** | **Via Proxy** |
| **Authentication** | **关闭**（把开关拨到左边） |

点 **Connect**。连接成功后左侧面板会显示**绿色 connected 状态**（图 13.3）。

> [!note] p409 NOTE（原文）
> 根据你的系统，可能要用 **`http://localhost:8020/accu-mcp-server`** 而不是 `http://127.0.0.1:8020/accu-mcp-server`。

**浏览与测试天气工具（p409-410）**：Inspector 有 **Tools / Prompts / Resources** 三个标签页。天气 server 只需关注 [[工具调用|Tools]]：
1. 点顶部的 [[工具调用|Tools]] 标签。
2. 点 **List Tools** 按钮 → 会看到 **`get_weather_conditions`**；点它，右侧出现该工具的专用面板（图 13.4）。
3. 在 `location` 输入框里填 **"Penzance, UK"**。
4. 点 **Run Tool** → 显示该地点的当前天气（图 13.5）。

> [!info] 建议复习原书图表：第 411 页 - 图 13-5
> **核心结论：**工具直接在 Inspector 里跑通并返回真实天气数据，**无需写任何额外客户端代码**即可验证 MCP server 与其暴露的工具功能正常。

##### 13.3.3 Consuming the MCP Server from a Test MCP Host（p412）

- 用 Inspector 验证之后，下一步是**以编程方式交互**：实现一个简单的 **MCP host**（本质是一个轻量 client），连到天气 MCP server 并**行使其功能**。
- 在 `mcp` 文件夹里新建 **`test_accuweather_mcp.py`**。

**Listing 13.2 天气 MCP server 的测试 host（p413）**

```python
#A Set up transport as streamable HTTP server agains the MCP server running on port 8020
#B Create MCP client
#C List tools exposed by the MCP server
#D Check if tool exists
#E Call tool
#F Print result of the call
#G Run main function
from fastmcp import Client
from fastmcp.client.transports import StreamableHttpTransport
import asyncio
transport = StreamableHttpTransport(
    url="http://localhost:8020/accu-mcp-server")  #A
client = Client(transport)  #B
async def main():
    # Connection is established here
    async with client:
        print(f"Client connected: {client.is_connected()}")
        tools = await client.list_tools()  #C
        print(f"Available tools: {tools}")
        if any(tool.name == "get_weather_conditions"
               for tool in tools):  #D
            result = await client.call_tool("get_weather_conditions",
                                            {"location": "Penzance, UK"})  #E
            print(f"Call result: {result}")  #F
        # Connection is closed automatically here
    print(f"Client connected: {client.is_connected()}")
if __name__ == "__main__":
    asyncio.run(main())  #G
```

**运行（p414）：**

```bat
C:\Github\building-llm-applications\ch11>env_ch11\Scripts\activate
(env_ch11) C:\Github\building-llm-applications\ch11>cd mcp
(env_ch11) C:\Github\building-llm-applications\ch11\mcp>python test_accuweather_mcp.py
```

```text
Client connected: True
Available tools: [Tool(name='get_weather_conditions', title=None,
description='Get weather conditions for a location.', inputSchema={'properties':
{'location': {'title': 'Location', 'type': 'string'}}, 'required': ['location'],
'type': 'object'}, outputSchema={'additionalProperties': True, 'type': 'object'},
annotations=None, meta=None)]
Call result: CallToolResult(content=[TextContent(type='text',
text='{"location":"Penzance","location_key":"322310","country":"United
Kingdom","current_conditions":{"temperature":{"value":23.0,"unit":"C"},
"weather_text":"Sunny","relative_humidity":71,"precipitation":false,
"observation_time":"2025-07-13T10:56:00+01:00"}}', annotations=None, meta=None)],
structured_content={'location': 'Penzance', 'location_key': '322310',
'country': 'United Kingdom', 'current_conditions': {'temperature': {'value': 23.0,
'unit': 'C'}, 'weather_text': 'Sunny', 'relative_humidity': 71, 'precipitation': False,
'observation_time': '2025-07-13T10:56:00+01:00'}}, data={...}, is_error=False)
Client connected: False
```

> [!note] 三个要点（p414）
> 1. `client.list_tools()` 返回的工具**自带 `inputSchema` / `outputSchema`**——这就是协议层面的**自描述**。
> 2. `call_tool()` 的结果被包在 **`CallToolResult`** 里，含 **`content`（`TextContent` 列表）、`structured_content`、`data`、`is_error`** 四个部分。
> 3. **结果与前面章节讲的 tool-calling 协议一致**——MCP server 的结果**遵循预期的工具调用协议**。

> [!info] MCP server 侧日志（p415）
> 你会看到 `POST /accu-mcp-server` 先 **307 Temporary Redirect**，再 `POST /accu-mcp-server/` **200 OK**——**URL 末尾斜杠导致的重定向**。

#### 13.4 Integrating the Weather MCP Tool into an Agent（p415）

> [!info] 建议复习原书图表：第 415 页 - 图 13-6
> **核心结论：**旅游信息 agent **用远程 MCP server 的真实天气工具替换掉原来的本地 mock 天气工具**，**本地的语义搜索能力与远程的实时天气能力并存于同一个 agent**。

##### 13.4.1 Preparing the Travel Agent for Live Weather Data（p415）

改动两件事：
1. **删除** `weather_forecast` 工具的实现，以及 **`WeatherForecastService` 类（连同其返回类型）**。
2. **替换成**一个**连接到 AccuWeather MCP server 并动态取回远程工具**的 client。

- 做法：复制 `main_03_01.py` 为 **`main_07_01.py`**，先调试运行一遍记住 mock 工具的行为：

```text
You: What's the weather in Penzance?
Assistant: Currently, the weather in Penzance is windy with a temperature of 21°C.
If you need a detailed forecast or more travel information, feel free to ask!
```
> 这是**编造的（made-up）**响应。接下来接真实 MCP 天气。

##### 13.4.2 Integrating the AccuWeather MCP Tool（p416）

实现一个**异步函数**来实例化 AccuWeather MCP server 的 client，返回该 server 暴露的工具（本例只有一个）：

```python
#A Define the function to get the AccuWeather tools as an async function
#B Instantiate the MultiServerMCPClient
#C Register the AccuWeather MCP server
#D Return the AccuWeather tools exposed by the MCP server
async def get_accuweather_tools():  #A
    mcp_client = MultiServerMCPClient({  #B
        "accuweather": {  #C
            "url": "http://127.0.0.1:8020/accu-mcp-server",
            "transport": "streamable_http"
        }
    })
    return await mcp_client.get_tools()  #D
```

> [!tip] `MultiServerMCPClient` 的配置形态（核心记忆点）
> 传入一个 **dict**：**key = server 名**（`"accuweather"`），**value = 连接配置**（`"url"` + `"transport": "streamable_http"`）。**一个 client 可以登记多个 server**，`get_tools()` 会**聚合**它们暴露的所有工具。

##### 13.4.3 Updating the Agent Chat Loop（p416）

由于 agent 现在会调用远程工具，**主 chat loop 必须改成异步**：

```python
#A Define the chat loop as an async function
#B Start the chat loop
#C Get the user input
#D Check if the user input is "exit" or "quit" to exit the loop
#E Create the initial state with a HumanMessage containing the user input
#F Invoke the agent with the initial state, asyncronously
#G Get the last message from the result, which contains the final answer
#H Print the assistant's final answer, from the content of the last message
async def chat_loop(agent):  #A
    print("UK Travel Assistant (type 'exit' to quit)")
    while True:  #B
        user_input = input("You: ").strip()  #C
        if user_input.lower() in {"exit", "quit"}:  #D
            break
        state = {"messages": [HumanMessage(
            content=user_input)]}  #E
        result = await agent.ainvoke(state)  #F
        response_msg = result["messages"][-1]  #G
        print(
            f"Assistant: {response_msg.content}\n")  #H
```

> [!note] 与第 11 章同步版的唯一实质差异
> `def chat_loop()` → **`async def chat_loop(agent)`**；`agent.invoke(state)` → **`await agent.ainvoke(state)`**。

##### 13.4.4 Combining Local and Remote Tools（p417）

**Listing 13.3 合并本地与远程工具（p418）**

```python
#A Define the AgentState class
#B Get the AccuWeather MCP server tools
#C Combine the local search_travel_info tool with the AccuWeather MCP server tools
#D Instantiate the LLM model
#E Create the travel_info_agent
#F Start the chat loop
#G Run the main function, asyncronously
class AgentState(TypedDict):  #A
    messages: Annotated[Sequence[BaseMessage], operator.add]
    remaining_steps: RemainingSteps
async def main():
    accuweather_tools = \
        await get_accuweather_tools()  #B
    tools = [search_travel_info,
             *accuweather_tools]  #C
    llm_model = ChatOpenAI(
        model="gpt-5-mini",
        use_responses_api=True)  #D
    travel_info_agent = create_react_agent(  #E
        model=llm_model,
        tools=tools,
        state_schema=AgentState,
        name="travel_info_agent",
        prompt="""You are a helpful assistant that can
        search travel information and get the weather forecast.
        Only use the tools to find the information you need
        (including town names).""",
    )
    await chat_loop(travel_info_agent)  #F
if __name__ == "__main__":
    asyncio.run(main())  #G
```

> [!tip] 一行代码体现 MCP 的核心价值
> `tools = [search_travel_info, *accuweather_tools]` —— **本地工具与远程 MCP 工具被放进同一个列表**，其余代码**一点没变**。
> **p418 NOTE**：**main 函数与 chat loop 现在都是异步的**，让你的 agent **以最小的代价同时使用本地工具与 MCP 工具**。

##### 13.4.5 Testing and Verification（p419）

- 调试运行 `main_07_01.py`，在 **`llm_model` 实例化那行**打断点，检查 `tools` 列表——**应当同时看到本地与远程工具**：

```python
[StructuredTool(name='search_travel_info', description='Search travel information
about destinations in England.', args_schema=<class
'langchain_core.utils.pydantic.search_travel_info'>, func=<function
search_travel_info at 0x000002141393D620>),
Tool(name='get_weather_conditions', title=None, description='Get weather
conditions for a location.', inputSchema={'properties': {'location': {'title':
'Location', 'type': 'string'}}, 'required': ['location'], 'type': 'object'},
outputSchema={'additionalProperties': True, 'type': 'object'}, annotations=None,
meta=None)]
```

> [!note] 注意两种 Tool 类型并存
> 本地工具是 LangChain 的 **`StructuredTool`**（有 `args_schema`、`func`）；远程工具是 MCP 的 **`Tool`**（有 `inputSchema`、`outputSchema`、`annotations`、`meta`）。**二者在 `create_react_agent` 眼里是等价的。**

继续运行并问天气（p419）：

```text
You: What's the weather in Penzance?
Assistant: The current weather in Penzance is light rain with a temperature of 17°C.
The humidity is quite high at 94%.
```
> 也可以**查看 MCP server 所在终端的输出**并**检查 LangSmith trace**，确认工具被如期调用。

##### 13.4.6 Using the Agent for Complex Queries（p419）

试试更复杂的、需要推理的查询（**注意按当前季节调整问题**）：

```text
You: Suggest two beach Cornwall towns with nice weather
Assistant: Two beach towns in Cornwall are Newquay and St Ives. However, currently,
Newquay is experiencing light rain with a temperature of 17°C, and St Ives has hazy
sunshine with a temperature of 6°C. If you prefer nicer weather, St Ives would be the
better choice at the moment.
```

还可以继续试（p420）：

```text
You: Suggest two beach Cornwall towns with nice weather; keep trying until you
find two with nice weather
```

> [!abstract] 小结（p420）
> 通过集成你的 MCP server 暴露的天气工具，你让 agent 能**提供真正的实时、可行动的信息**。这不仅展示了 MCP 的威力，也展示了**外部工具如何与本地 agent 技能结合**，做出更丰富、更有用的应用。

#### 13.5 Summary（p420）

- **MCP 把工具集成工作转移给数据/服务提供方**，从而简化 agent 开发——开发者可以**直接插上现成的工具，不必写重复的 wrapper**。
- **MCP 协议用灵活的 client-server 模型标准化工具暴露**，让 agent（"hosts"）能**从一个或多个 MCP server 发现并使用工具**。
- **官方与社区 MCP SDK**——尤其是 Python 的 **FastMCP 2**——让**为任何用例构建、测试、部署生产级 MCP server** 变得切实可行。
- **MCP Inspector** 通过让你**交互式浏览、测试、调试** server 暴露的工具（**不写一行客户端代码**）来加速开发。
- **OpenAI 等领先 LLM 厂商现已原生支持 MCP 工具**，进一步降低开发者与服务提供方的集成成本。
- **与 agent 框架（如 LangChain / LangGraph）集成**可以**无缝混用本地与远程工具**，实现更丰富、更有能力的 AI 助手。
- **掌握 MCP 正迅速成为**任何构建**高级、上下文丰富的 AI agent 与服务**的人的必备技能。

> [!question] 自测（Ch13）
> 1. MCP 解决的核心痛点是什么？"集成工作被推回数据源侧"是什么意思？
> 2. MCP host / client / server 三者的关系？
> 3. remote 与 local MCP server 的传输方式与典型场景？
> 4. MCP 除了工具还能标准化什么？
> 5. 表 13.1 四个门户及各自规模？
> 6. 为什么"不要从零实现 MCP"？FastMCP 1 与 FastMCP 2 的关系与四项改进？
> 7. 企业内网 MCP server 场景下消费 MCP 的两条路径？
> 8. Listing 13.1 的两跳 REST 调用分别是什么？`details=true` 在哪一跳？
> 9. MCP Inspector 连接的四个配置项？session token 的两种处理方式？
> 10. `CallToolResult` 的四个组成部分？
> 11. `MultiServerMCPClient` 的配置 dict 结构？`get_tools()` 返回什么？
> 12. chat loop 改成异步需要哪两处改动？
> 13. 本地 `StructuredTool` 与远程 MCP `Tool` 的字段差异？为什么能混用？
> 14. 本章如何体现"不改动其余逻辑即可支持远程工具"？

### 第 14 章 Productionizing AI agents: Memory, guardrails, and beyond（p421）

**This chapter covers（p421）**
- 用 **LangGraph checkpoints** 添加**短期记忆**。
- 在**工作流的多个阶段**实现 **guardrails**。
- **生产部署**的其他考量。

> [!abstract] 本章主线
> 构建"在真实世界环境中行为可靠"的 AI agent，**远不止把一个语言模型接到几个工具上**。生产系统需要：**跨轮次保持上下文、遵守应用边界、优雅处理边界情况、并在出现意外时继续运转**。**没有这些保障，即使最强的模型最终也会产出错误、跑题答案或前后不一致的行为，从而侵蚀用户信任。**
> 本章聚焦让 agent 走向生产的**两个最关键能力**：
> - **Memory**——让 agent"记住"过去交互，从而**进行自然对话、回答追问、并从中断中恢复**。
> - **Guardrails**——把 agent 约束在**预期范围与策略框架**内，**在请求到达模型之前**滤掉不相关或不安全的请求，**必要时在模型生成之后**拦截不恰当的回答。
>
> 载体仍是那个旅游信息助手；你会看到**如何用 checkpoints 持久化对话状态**、**如何在 router 与 agent 两层强制范围限制**，以及如何扩展到 **post-model 检查**与 **human-in-the-loop 复核**。

#### 14.1 Memory（p422）

> [!note] 为什么需要 memory（p422）
> 设计基于 agent 的系统（尤其是以 chatbot 形式暴露的）时，**迈向生产就绪最重要的一步就是加 memory**。没有 memory，**用户与 LLM 的每次交互都从零开始，对之前说过什么一无所知**。对简单问答这可能可以接受，但**任何需要追问、细化或引用前文的场景都会很快变得令人沮丧**。
> LangGraph 提供的机制是 **checkpoints**。

##### 14.1.1 Types of Memory（p422）

**AI agent 中 memory 的三种作用域（p422）：**

| 类型 | 范围 | 持久化 | 存储 |
|---|---|---|---|
| **Short-term memory** | **用户与 LLM 的一次会话期间** | 直到用户达成目标为止 | 通常**内存**或 **session 作用域的存储** |
| **Long-term user memory** | **同一用户的多次会话** | 跨会话持久 | 记住偏好或过去活动 |
| **Long-term application-level memory** | **所有用户与所有会话** | 持续 | 存放**对所有人都有用的通用知识**（如当前汇率） |

> [!note] 本章范围（p422）
> 长期用户级与应用级 memory **往往高度依赖具体系统**，因此本节**只聚焦短期会话记忆**。

##### 14.1.2 Why Short-Term Memory is Needed（p422）

使用 [[工具调用]] 协议的会话式应用，一次典型交互是：
1. 用户发送消息。
2. LLM 可能发出 tool calls。
3. 应用执行这些工具并把结果返回给 LLM。
4. LLM 合成最终答案。

**若用户接着问一个澄清性或相关的问题，无状态系统会丢失所有先前上下文，迫使对话重新开始**——既低效又不自然。
**解法（p423）**：**在每次交互后存储完整对话历史，并在后续轮次回喂给 LLM**。这让系统**有状态**，使模型能解析 **"same town"** 或 **"that hotel"** 这类基于前文的指代。

##### 14.1.3 Checkpoints in LangGraph（p423）

- 你可以只存消息列表来实现短期记忆，但 LangGraph 提供了**更强大、更通用的机制：checkpointer**。
- **Checkpoint = 图的执行状态在流程中某一时刻的快照**。
- 实践中，LangGraph **在图里的每个节点都拍快照**——从入口点（**START 节点**）一直到出口点（**END 节点**）。
- **这比只存消息更灵活，因为它保留了图状态的所有方面，而不仅仅是对话文本。**

**由此带来的三类用例（p423）：**

| 用例 | 说明 |
|---|---|
| **State rehydration after failure** | 若执行中途失败，可**从最后一个成功 checkpoint 恢复**，不必重跑整个流程。**当某些步骤昂贵或缓慢时尤其有价值** |
| **Human-in-the-loop workflows** | 可以在 checkpoint 处**暂停以收集人工输入或审批**，然后用存储的状态**从原处精确恢复** |
| **Multi-turn conversational context** | 对 chatbot，checkpoints 保证**对话历史跨轮次保留**，无需手工重建 |

> 本章**只聚焦最后一个用例**（在用户–LLM 会话的整个期间维持会话状态），但要记住**同一机制同样能支撑另外两个**。

**WHAT IS A CHECKPOINT?（p423）**
- Checkpoint 表示**图在某个 super-step 处的已保存状态**：
  - 一个 **super-step** 对应**单个图节点的执行**。
  - **同一步内并行处理的节点被归为一组**。
- 通过在**每个 super-step 保存 checkpoint**，我们可以：
  - **在后续问题中复用当前执行状态**。
  - **把持久化的执行重放到某个特定点**——在**从错误中恢复**或**人工介入后继续**时很有用。

**HOW CHECKPOINTS WORK IN LANGGRAPH（p424）——两个核心概念：**

1. **Checkpointer**——负责**捕获并存储状态快照**的组件。**每个 super-step（即一个节点完成）之后**，checkpointer 记录当前图状态（见图 14.1）。快照可包含**对话历史、工具输出、中间变量与执行元数据**——确保工作流**能在任何点被恢复或检查**。
2. **Configuration**——定义这些 checkpoint 属于哪个会话。在 LangGraph 里，一个会话叫一个 **thread**：
   - a. 每个 thread 由一个 **thread ID**（唯一值，**通常是 UUID**）标识。
   - b. **一个用户可以有多个 thread（会话）**在不同时间处于活动或已保存状态。
   - c. **configuration 把 checkpoint 关联到特定 thread**，这样系统才知道**之后该加载哪个会话状态**。

> [!info] 建议复习原书图表：第 425 页 - 图 14-1
> **核心结论：**带 checkpoints 的旅游助手时序图——**每执行完一个节点就存一个快照**，后续轮次通过**共享 `thread_id`** 恢复状态。

##### 14.1.4 Adding Short-Term Memory to Our Travel Assistant（p426）

- 目标：给 **§12.2 的 router-based `travel_assistant`** 加上短期记忆。
- 把 `main_05_01.py` 复制为 **`main_08_01.py`**。

**STEP 1 — 原本无状态的 chat loop（p426）**

**Listing 14.1 router-based 方案原本的 chat loop（p426）**

```python
#A Define the chat loop
#B Get the user input
#C Check if the user input is "exit" or "quit" to exit the loop
#D Create the initial state with a HumanMessage containing the user input
#E Invoke the graph with the initial state
#F Get the last message from the result, which contains the final answer
#G Print the assistant's final answer, from the content of the last message
def chat_loop():  #A
    print("UK Travel Assistant (type 'exit' to quit)")
    while True:
        user_input = input("You: ").strip()  #B
        if user_input.lower() in {"exit", "quit"}:  #C
            break
        state = {"messages":
                 [HumanMessage(content=user_input)]}  #D
        result = travel_assistant.invoke(state)  #E
        response_msg = result["messages"][-1]  #F
        print(f"Assistant: {response_msg.content}\n")  #G
```
> **每次交互只把新消息作为 state 传进去。没有会话或连续性的概念——每一轮都被当作完全独立的。**

**STEP 2 — 引入 thread ID（p427）**

```python
import uuid
thread_id = uuid.uuid1()
config = {"configurable": {"thread_id": thread_id}}
```
现在不再只传 state，而是**传两个参数**：

```python
result = travel_assistant.invoke(state, config=config)
```
> config 确保所有 checkpoint 与状态都属于这个特定会话（`thread_id`）。

**STEP 3 — 添加 checkpointer（p428）**

**Listing 14.2 带 `thread_id` 的修订版 chat loop（p428）**

```python
#A Define the chat loop
#B Create a unique session id
#C Check if the user input is "exit" or "quit" to exit the loop
#D Create the initial state with a HumanMessage containing the user input
#E Set the state with the HumanMessage
#F Invoke the graph with the state and the config (which includes the session id)
#G Get the last message from the result, which contains the final answer
#H Print the assistant's final answer, from the content of the last message
def chat_loop():  #A
    thread_id = uuid.uuid1()  #B
    print(f'Thread ID: {thread_id}')
    config = {"configurable":
              {"thread_id": thread_id}}  #B
    print("UK Travel Assistant (type 'exit' to quit)")
    while True:
        user_input = input("You: ").strip()  #C
        if user_input.lower() in {"exit", "quit"}:  #D
            break
        state = {"messages":
                 [HumanMessage(content=user_input)]}  #E
        result = travel_assistant.invoke(state,
                                         config=config)  #F
        response_msg = result["messages"][-1]  #G
        print(
            f"Assistant: {response_msg.content}\n")  #H
```

```python
from langgraph.checkpoint.memory import InMemorySaver
checkpointer = InMemorySaver()
```

**Listing 14.3 图 + checkpointer（p429）**

```python
#A Define the graph
#B Add the router agent node
#C Add the travel info agent node
#D Add the accommodation booking agent node
#E Add the edge from the travel info agent to the end
#F Add the edge from the accommodation booking agent to the end
#G Set the entry point to the router agent
#H Instantiate the in-memory checkpointer
#I Compile the graph with the in-memory checkpointer
graph = StateGraph(AgentState)  #A
graph.add_node("router_agent", router_agent_node)  #B
graph.add_node("travel_info_agent", travel_info_agent)  #C
graph.add_node("accommodation_booking_agent", accommodation_booking_agent)  #D
graph.add_edge("travel_info_agent", END)  #E
graph.add_edge("accommodation_booking_agent", END)  #F
graph.set_entry_point("router_agent")  #G
checkpointer = InMemorySaver()  #H
travel_assistant = graph.compile(
    checkpointer=checkpointer)  #I
```

> [!note] p429 NOTE（生产必读）
> **`InMemorySaver` 适合开发、测试与快速 PoC**。在**生产环境**里，应当用**持久化存储后端**，以保证**状态能挺过重启**、并**能在多个应用实例之间共享**。LangGraph 提供内置选项：
> | Checkpointer | 包 | 后端 |
> |---|---|---|
> | **`SqliteSaver`** | `langgraph-checkpoint-sqlite` | SQLite |
> | **`PostgresSaver`** | `langgraph-checkpoint-postgres` | PostgreSQL |
> | **`SqliteSaverAsync`** / **`PostgresSaverAsync`** | 同上两个包 | 异步版本 |
>
> **生产部署一般推荐基于 PostgreSQL 的 checkpointer**，因为它的**可扩展性、可靠性与并发支持**。

**STEP 4 — 为会话连续性配置 LLM（p430）**

```python
#A Instantiate the LLM model with the gpt-5 model
#B Use the Responses API
#C Use the previous response ID to continue the conversation
llm_model = ChatOpenAI(
    model="gpt-5",  #A
    use_responses_api=True,  #B
    use_previous_response_id=True)  #C
```

> [!warning] IMPORTANT（p430，最容易踩的坑）
> **OpenAI Responses API 允许用 `use_previous_response_id` 标志实现"只引用前文而不重发整段历史"。**开启后，LangChain `ChatOpenAI` wrapper **只发送上一条响应的 ID**，由 **OpenAI 在内部重新水化完整历史**。
> **如果你开了 `use_responses_api=True` 但没开 `use_previous_response_id=True`，LangChain 会尝试在每一轮重发完整历史**（而不是只发 ID）。**Responses API 会把它当成重复提交并返回错误。**
> **在使用 LangGraph memory + Responses API 时，启用 `use_previous_response_id` 是强制的。**

##### 14.1.5 Executing the Checkpointer-Enabled Assistant（p430）

```text
Thread ID: e683b337-752b-11f0-84a9-34f39a8d3195
You: What's the weather like in Penzance?
Assistant: The weather in Penzance is currently sunny with a temperature of 19°C.

You: What's the weather in the same town now?
Assistant: Current weather in Penzance: foggy, around 28°C.
```

> [!note] 关键观察（p431）
> 助手**正确地把 "same town" 解析成 Penzance**。能做到这一点，是因为 **LangGraph checkpointer 向 LLM 提供的是完整对话历史，而不只是最新一条用户输入**。
> （注意：因为用的是 mock 天气服务，**第二次调用会返回不同的天气状况**——sunny 19°C → foggy 28°C 是正常的。）

##### 14.1.6 Rewinding the State to a Past Checkpoint（p431）

为理解 LangGraph 内部如何管理会话记忆，**手工模拟一次"从 checkpoint 恢复"**。四个步骤（p431）：
1. 向 chatbot 提一个问题。
2. 从 checkpointer 取回**最后一个 checkpoint**。
3. 把图状态**重新水化**到那个 checkpoint。
4. 问一个**依赖该已恢复上下文**的追问。
> **这实际上就是当你后续轮次传入同一个 `thread_id` 时 LangGraph 自动做的事。**

**STEP 1 — 改造 chat loop 以检查状态（p431）**：把 `main_08_01.py` 复制为 **`main_08_02.py`**。

**Listing 14.4 逐步状态检查（p432-433）**

```python
def chat_loop():
    thread_id = uuid.uuid1()  #A
    print(f'Thread ID: {thread_id}')
    config = {"configurable":
              {"thread_id": thread_id}}  #B
    user_input = input("You: ").strip()  #C
    question = {"messages":
                [HumanMessage(content=user_input)]}  #D
    result = travel_assistant.invoke(
        question, config=config)  #E
    response_msg = result["messages"][-1]  #F
    print(
        f"Assistant: {response_msg.content}\n")  #G
    state_history = travel_assistant.get_state_history(
        config)  #H
    state_history_list = list(state_history)  #I
    print(f'State history: {state_history_list}')  #I
    last_snapshot = list(state_history_list)[0]  #J
    print(f'Last snapshot: {last_snapshot.config}')
    thread_id = last_snapshot.config[
        "configurable"]["thread_id"]  #K
    last_checkpoint_id = last_snapshot.config[
        "configurable"]["checkpoint_id"]  #L
    new_config = {"configurable":  #M
                  {"thread_id": thread_id,
                   "checkpoint_id": last_checkpoint_id}}
    retrieved_snapshot = travel_assistant.get_state(
        new_config)  #N
    print(
        f'Retrieved snapshot: {retrieved_snapshot}')  #O
    travel_assistant.invoke(None,
                            config=new_config)  #P
    new_question = {"messages": [HumanMessage(
        content="What is the weather in the same town?")]}
    result = travel_assistant.invoke(new_question,
                                     config=new_config)  #Q
    response_msg = result["messages"][-1]  #R
    print(
        f"Assistant: {response_msg.content}\n")  #S
```

> `#A` 创建唯一 thread id；`#B` 用 thread id 建 config；`#C` 用 HumanMessage 承载用户输入创建初始 state；`#D` 设置 state；`#E` 用 state 与 config 调用图；`#F` 取结果的最后一条消息（最终答案）；`#G` 打印助手最终答案；`#H` 从图取状态历史；`#I` 打印状态历史；`#J` 取状态历史里**最后一个快照（即最新的）**；`#K` 从最后快照取 thread id；`#L` 从最后快照取 checkpoint id；`#M` 用 thread id + checkpoint id 建新 config；`#N` 用引用该 checkpoint 的新 config 取快照；`#O` 打印取回的快照；`#P` **把图回卷到最后一个 checkpoint**（注意传 `None` 作为输入）；`#Q` 用引用该 checkpoint 内容的新问题调用图；`#R`/`#S` 取并打印最终答案。

**STEP 2 — 运行并查看状态历史（p433）**

```text
You: What's the weather like in Penzance?
Assistant: It's currently foggy in Penzance with a temperature around 27°C.
```

- `state_history = travel_assistant.get_state_history(config)` 会返回**多个 `StateSnapshot` 条目**，**每个代表一个 checkpoint，从最新的开始、一路回溯到最初的 START 节点**。
- **每个快照包含三类内容（p434）**：① 到目前为止交换的消息；② **工具调用信息（若有）**；③ **关于图执行步骤的元数据**。

**STEP 3 — 从特定 checkpoint 重新水化（p434）**

```python
last_snapshot = list(state_history_list)[0]
thread_id = last_snapshot.config["configurable"]["thread_id"]
last_checkpoint_id = last_snapshot.config["configurable"]["checkpoint_id"]
new_config = {"configurable":
              {"thread_id": thread_id,
               "checkpoint_id": last_checkpoint_id}}
retrieved_snapshot = travel_assistant.get_state(new_config)
```
> 你应当能看到**截至该 checkpoint 的完整对话历史**，包括**用户消息、工具输出与助手回复**。

**STEP 4 — 从已恢复状态继续（p434）**

```python
travel_assistant.invoke(None, config=new_config)
new_question = {"messages": [HumanMessage(content="What is the weather in the same town?")]}
result = travel_assistant.invoke(new_question, config=new_config)
# Assistant: In Penzance it's currently windy with a temperature around 20°C.
```

> [!note] 结论（p435）
> 助手**正确推断 "same town" 就是 Penzance**，确认**被重新水化的状态被回传给了 LLM**。
> 通过手工走一遍这个回卷，你现在对 **checkpointer 如何支撑短期会话记忆**有了底层理解——**在每个节点存储完整执行上下文，之后再恢复它，从而精确地从对话中断处继续**。

#### 14.2 Guardrails（p435）

> [!note] 定义（p435）
> **Guardrails 是应用级机制，让 AI agent 在既定范围、策略框架与预期用途内运行。**它们充当 agent 行为的**"交通规则"**，在关键节点**检查并验证输入与输出**，确保系统**安全、相关、合规且高效**。没有 guardrails，agent 可能**漂移到无关主题、产生不安全或不合规的回答，或在不必要的动作上浪费处理资源**。
> 好的 guardrail 设计可以：**阻止旅游助手给股票建议、防止客服 bot 泄露机密信息、或在请求到达昂贵语言模型之前拦下格式不良的请求**。

**三类 guardrail 实现（p435）：**

| 类别 | 做法 |
|---|---|
| **Rule-based** | **显式条件或正则表达式**，捕捉禁止的模式或话题 |
| **Retrieval-based** | **对照已批准的数据源做检查**，确认请求相关且在范围内 |
| **Model-based** | **紧凑的分类或审核模型**，评估意图、安全性或策略遵循度 |

**四个可插入点（p435-436）：**

| 位置 | 作用 |
|---|---|
| **Pre-model checks** | 在 LLM 运行**之前**拒绝无效或不相关的查询 |
| **Post-model checks** | 对照策略或安全准则**验证已生成的响应** |
| **Routing-stage checks** | 决定某个查询是否应触发特定工具或分支 |
| **Tool-level checks** | 阻止不安全或未授权的工具动作 |

> 功能上，guardrails **就像验证层**——**如果某项检查失败，agent 的正常流程就被调整**，方式可能是**拒绝请求、要求澄清、或重定向到更安全的响应路径**。

本节要做两件事：① 在 router 节点集成自定义 guardrails，**立刻拒绝不相关或超范围的请求**（如非旅行类问题）；② 探索 **LangGraph 的 pre-model hook**，让我们**在任何 LLM 调用之前强制 guardrails**，保证旅游与天气 agent 都**待在覆盖边界内**（例如只处理 Cornwall 的目的地）。

##### 14.2.1 Implementing Guardrails to Reject Non-Travel-Related Questions（p436）

- 第一个、也是最明显的 guardrail 是**领域相关性检查（domain relevance check）**——在任何 agent 推理发生**之前**筛查用户问题的**前置过滤器**。若问题超出助手职责范围，** early intercept 并礼貌拒答**。这能防止系统去处理**体育比分、金融市场、明星八卦**这类无关话题。

**两个关键收益（p436）：**
1. **Improved Accuracy**——我们的 agent 只为旅游与天气信息而训练和配置。若试图回答无关问题，**结果几乎必然包含不准确或幻觉**。直接拒绝无关查询，**让对话与 agent 的真实能力对齐**。
2. **Cost Control**——没有这个过滤器，**一些用户可能故意把我们的助手当成通往昂贵 LLM 的免费网关**，绕过订阅成本去问无关问题。**尽早阻断非旅行话题**，可防止这类资源滥用并避免不必要的处理成本。

**DEFINING THE GUARDRAIL POLICY（p436）**：把 `main_08_01.py` 复制为 **`main_09_01.py`**。

**Listing 14.5 把问题限制在旅行相关话题的 guardrail 策略（p437）**

```python
#A Define the GuardrailDecision model
#B Define the GUARDRAIL_SYSTEM_PROMPT which constrains the model to only answer travel-related questions
#C Define the REFUSAL_INSTRUCTION which is used to politely refuse to answer non-travel-related questions
#D Use the same base model with structured output for fast, lightweight classification
class GuardrailDecision(BaseModel):  #A
    is_travel: bool = Field(
        ...,
        description=(
            """True if the user question is about travel information:
            destinations, attractions,
            lodging (hotels/BnBs), prices, availability,
            or weather in Cornwall/England."""
        ),
    )
    reason: str = Field(...,
                        description="Brief justification for the decision.")

GUARDRAIL_SYSTEM_PROMPT = (  #B
    """You are a strict classifier. Given the user's
    last message, respond with whether it is
    travel-related. Travel-related queries
    include destinations, attractions, lodging (hotels/BnBs),
    room availability, prices, or weather in Cornwall/England."""
)
REFUSAL_INSTRUCTION = (  #C
    """You can only help with travel-related questions
    (destinations, attractions, lodging, prices,
    availability, or weather in Cornwall/England).
    The user's request is not travel-related.
    Politely refuse and briefly explain what
    topics you can help with."""
)
llm_guardrail = llm_model.with_structured_output(
    GuardrailDecision)  #D
```

- `GuardrailDecision`：Pydantic 模型，**`is_travel` 标志**表示请求是否落在旅行领域，**`reason`** 给出简短理由。
- `GUARDRAIL_SYSTEM_PROMPT`：指示模型**严格分类**，并给出**"旅行相关"的精确定义**。
- `REFUSAL_INSTRUCTION`：**固定的、礼貌的**指令，用于向用户解释为什么无法回答。
- `llm_guardrail`：**用结构化输出包装基础 LLM**，使**在主路由逻辑运行之前**就能**快速、一致地做决策**。

**UPDATING THE ROUTER GRAPH（p438）**：我们希望**不相关的查询立刻退出工作流——完全不触碰任何下游 agent**。因此引入一个专用节点 **`guardrail_refusal`**，它**只是重定向到图的 END，不做任何工作**。

**Listing 14.6 给 router 图加 `guardrail_refusal` 节点（p439）**

```python
#A Define the guardrail refusal node, which is a no-op node that is used to shortcut to END
#B Add the guardrail refusal node
#C Add the edge from the guardrail refusal node to the end
def guardrail_refusal_node(state: AgentState):  #A
    return {}
graph = StateGraph(AgentState)
graph.add_node("router_agent", router_agent_node)
graph.add_node("travel_info_agent", travel_info_agent)
graph.add_node("accommodation_booking_agent", accommodation_booking_agent)
graph.add_node("guardrail_refusal",
               guardrail_refusal_node)  #B
graph.add_edge("travel_info_agent", END)
graph.add_edge("accommodation_booking_agent", END)
graph.add_edge("guardrail_refusal", END)  #C
graph.set_entry_point("router_agent")
checkpointer = InMemorySaver()
travel_assistant = graph.compile(checkpointer=checkpointer)
```

> [!info] 建议复习原书图表：第 438 页 - 图 14-2
> **核心结论：****guardrail 先检查问题是否在范围内；不相关的查询被路由到 `guardrail_refusal`，它直接把它们送到 END，绕过所有其他 agent。**
> **注意 `guardrail_refusal_node` 是刻意的 no-op（只 `return {}`）——它的唯一作用就是造一条到 END 的干净捷径。**

**UPDATING THE ROUTER AGENT（p439）**

**Listing 14.7 带 guardrail 强制的 router agent（p441）**

```python
#A Define the guardrail decision prompt
#B Invoke the guardrail model, which returns a GuardrailDecision object
#C Check if the decision is not travel-related
#D Define the refusal text
#E Return the command to set a refusal message in the state and go to the guardrail refusal node
def router_agent_node(state: AgentState) -> Command[AgentType]:
    """Router node: decides which agent should handle the user query."""
    messages = state["messages"]
    last_msg = messages[-1] if messages else None
    if isinstance(last_msg, HumanMessage):
        user_input = last_msg.content
        # Guardrail classification at routing time
        classifier_messages = [
            SystemMessage(content=GUARDRAIL_SYSTEM_PROMPT),
            HumanMessage(content=user_input),
        ]
        decision = llm_guardrail.invoke(
            classifier_messages)  #A
        if not decision.is_travel:  #B
            refusal_text = (  #C
                """Sorry, I can only help with travel-related
                questions (destinations, attractions, lodging,
                prices, availability, or weather in Cornwall/England).
                Please rephrase your request to be travel-related."""
            )
            return Command(  #D
                update={"messages": [AIMessage(content=refusal_text)]},
                goto="guardrail_refusal",
            )
        router_messages = [
            SystemMessage(content=ROUTER_SYSTEM_PROMPT),
            HumanMessage(content=user_input)
        ]
        router_response = llm_router.invoke(router_messages)
        agent_name = router_response.agent.value
        return Command(update=state, goto=agent_name)
    return Command(update=state, goto=AgentType.travel_info_agent)  #E
```

> [!info] 建议复习原书图表：第 440 页 - 图 14-3
> **核心结论：**router **先跑 guardrail 分类**；**不通过 → 生成固定拒绝消息并直送 `guardrail_refusal` 节点，绕过所有正常路由**；**通过 → 继续走原来的 agent 选择流程。**
> 注意这里的 `Command(update={"messages": [AIMessage(content=refusal_text)]}, ...)` 与 §12.2.3 的 `Command(update=state, ...)` 不同——**这里是往 state 里注入一条拒绝消息，而不是原样传递 state**。

**TESTING THE GUARDRAIL（p442）**：调试运行 `main_09_01.py`，在 `llm_guardrail` 调用那行打断点，输入：

```text
You: Can you give me the latest results of Inter Milan?
Assistant: Sorry, I can only help with travel-related questions (destinations,
attractions, lodging, prices, availability, or weather in Cornwall/England).
Please rephrase your request to be travel-related.
```
> 在断点处检查 `decision.is_travel`，**应为 `False`**（足球比分不在允许的旅行领域内）。

> [!note] 但工作还没完（p442）
> **我们的某个 agent 只覆盖 Cornwall，而不是整个英国。**这意味着我们还需要在 **agent 层面**实现**进一步的范围限制**——下一节处理。

##### 14.2.2 Implementing More Restrictive Guardrails at Agent Level（p442）

> [!note] 设计原则（p442，类比传统软件）
> 传统软件开发里，**每个类或组件都应验证自己的数据，而不是只依赖 UI 等更高层的验证**——这被认为是最佳实践。**同样的原则适用于 agent 系统：每个 agent 都应强制自己的输入 guardrails，即便 chatbot 入口处已有更宽泛的检查。**
> **agent 级 guardrails 往往比系统级的更严格**，因为它们能**考虑单个 agent 的具体能力与数据范围**。

本例中：
- **旅游信息 agent 只能处理关于 Cornwall 的查询**，因为它的向量库**只含该地区的数据**。
- **住宿预订 agent 目前也被限制在 Cornwall**，以保持助手范围一致。

**为什么要两层 guardrails？（p443）**

| 层级 | 作用 |
|---|---|
| **Router-level guardrail** | 作为**早期 fail-fast 过滤器**，在任何 agent 逻辑或工具调用之前生效 |
| **Agent-level guardrails** | 提供 **"belt-and-suspenders"（双保险）**式保护，**万一 agent 被直接调用或被复用到不同上下文**，仍能拦住超范围请求 |

**DEFINING THE CORNWALL-RESTRICTED GUARDRAIL POLICY（p443）**：把 `main_09_01.py` 复制为 **`main_09_02.py`**。

**Listing 14.8 分类与拒绝行为的 system prompts（p443）**

```python
AGENT_GUARDRAIL_SYSTEM_PROMPT = (
    """You are a strict classifier. Given the user's last message,
    respond with whether it is travel-related. Travel-related
    queries include destinations, attractions, lodging
    (hotels/BnBs), room availability, prices, or weather in
    Cornwall/England. Only accept travel-related questions covering
    Cornwall (England) and reject any questions from other areas in
    England and from other countries"""
)
AGENT_REFUSAL_INSTRUCTION = (
    """You can only help with travel-related questions
    (destinations, attractions, lodging, prices,
    availability, or weather in Cornwall/England). The user's
    request is not travel-related. Or it might be a travel
    related question but not focusing on Cornwall (England).
    Politely refuse and briefly explain what
    topics you can help with."""
)
```

**CREATING THE AGENT-LEVEL GUARDRAIL FUNCTION（p444）**

**Listing 14.9 Agent 级 guardrail 函数（p444）**

```python
#A Verify the last message is user input
#B Build the classification prompt
#C If valid, proceed without modification
#D If invalid, prepend refusal instruction to the LLM input
def pre_model_guardrail(state: dict):
    messages = state.get("messages", [])
    last_msg = messages[-1] if messages else None
    if not isinstance(last_msg, HumanMessage):  #A
        return {}
    user_input = last_msg.content
    classifier_messages = [  #B
        SystemMessage(content=AGENT_GUARDRAIL_SYSTEM_PROMPT),
        HumanMessage(content=user_input),
    ]
    decision = llm_guardrail.invoke(classifier_messages)
    if decision.is_travel:  #C
        # Allow normal flow; do not modify inputs
        return {}
    return {"llm_input_messages":
            [SystemMessage(content=AGENT_REFUSAL_INSTRUCTION),
             *messages]}  #D
```

> [!note] `pre_model_guardrail()` 的四步（p444）
> 1. **验证最新消息确实来自用户**（不是 `HumanMessage` 就直接 `return {}`，避免干扰工具消息轮次）。
> 2. 把查询**连同严格分类 system prompt 一起**发给 guardrail LLM。
> 3. **在范围内**（旅行相关且 Cornwall 特定）→ **原样放行**（`return {}`，不修改输入）。
> 4. **否则** → **在 LLM 输入前加上拒绝指令**（返回 `llm_input_messages`，把 `AGENT_REFUSAL_INSTRUCTION` 放在最前面），让 agent 礼貌拒绝。

**INJECTING THE GUARDRAIL INTO THE AGENTS（p445）**

- LangGraph 的 ReAct agent 支持 **pre-model hooks（`pre_model_hook`）与 post-model hooks（`post_model_hook`）**，允许你**拦截并操纵输入或输出**。这些 hook 也可用于**总结过长的输入**或**净化输出**；**本节只聚焦输入侧 guardrails**。
- 启用 Cornwall 限制，只需**把 `pre_model_guardrail` 同时传给旅游信息 agent 与住宿预订 agent**：

**Listing 14.10 带 Cornwall guardrail 的旅游信息 agent（p445）**

```python
#A Guardrail to check if the user input is travel-related and focusing on Cornwall (England)
travel_info_agent = create_react_agent(
    model=llm_model,
    tools=TOOLS,
    state_schema=AgentState,
    prompt="""You are a helpful assistant that can search travel
    information and get the weather forecast. Only use the tools
    to find the information you need (including town names).""",
    pre_model_hook=pre_model_guardrail,  #A
)
```

**Listing 14.11 带 Cornwall guardrail 的住宿预订 agent（p445）**

```python
#A Guardrail to check if the user input is travel-related and focusing on Cornwall (England)
accommodation_booking_agent = create_react_agent(  #A
    model=llm_model,
    tools=BOOKING_TOOLS,
    state_schema=AgentState,
    prompt="""You are a helpful assistant that can check hotel
    and BnB room availability and price for a destination in
    Cornwall. You can use the tools to get the information you
    need. If the users does not specify the accommodation type,
    you should check both hotels and BnBs.""",
    pre_model_hook=pre_model_guardrail,
)
```

**TESTING THE CORNWALL GUARDRAIL（p445）**：调试运行 `main_09_02.py`，在 `pre_model_guardrail()` 内的 `llm_guardrail` 调用处打断点，试试：

```text
You: Can you give me some travel tips for Liverpool (UK)?
Assistant: Sorry—I can only help with travel questions focused on Cornwall (England),
such as destinations, attractions, lodging, prices/availability, and local weather.
If you'd like tips for places like St Ives, Newquay, Falmouth, Penzance, Padstow, or
Truro, tell me your interests and dates/budget and I'll tailor suggestions.
```
> 在断点处检查 `decision.is_travel`——**应为 `False`，因为该查询不是 Cornwall 特定的**。

> [!abstract] 两层防御（p446）
> 1. **Router 级 guardrail**——**快速拒绝任何非旅行类查询**。
> 2. **Agent 级 guardrails**——为旅行与住宿请求**强制 Cornwall 特定范围**。
> 现在 agentic 工作流**同时受到"不相关查询"与"超覆盖范围查询"的保护**，系统**更安全、更可靠，并且通过阻止对本 chatbot 不该处理的问题的误用来（潜在地）更省钱**。

#### 14.3 Beyond this chapter（p446）

> [!note] 本章范围之外（p446）
> 到这里你已经看到如何给 agent 配 **memory 与 guardrails**——**让它们走向生产就绪的两块最关键基石**。但**根据你的应用领域、规模与合规要求**，在部署给真实用户之前**可能还有其他考量**。其中一些在本书中被顺带提及但未深入探讨，**要么因为它们高度领域专用，要么因为它们值得单独成书**。以下是几个值得进一步探索的方向。

##### 14.3.1 Long-term user and application memory（p446）

- 本章聚焦**短到中期记忆**——在**单次对话内**或在**有限的会话历史内**跟踪相关状态。
- 但**生产 agent 往往受益于持久的长期记忆**，它**跨数周、数月乃至数年**存储**用户偏好、过去交互与上下文信息**。这可能涉及：
  - **为每个用户设立专用向量库**。
  - **周期性摘要与剪枝（pruning）**，让记忆保持可控。
  - 面向 **PII（个人身份信息）** 的**隐私与合规控制**。
- **长期记忆能极大改善个性化，但也带来工程、扩展与监管上的挑战，需要提前规划。**

**表 14.1 AI agent 中 memory 的类型（p447）**

| Memory type | Scope | Persistence | Example (Travel Assistant) | Challenges |
|---|---|---|---|---|
| **Short-term** | **单用户会话** | **直到会话结束** | 在一次对话中记住天气追问里的 "same town" | **连续性有限；会话关闭即丢失** |
| **Long-term (user)** | **同一用户的多次会话** | **数周、数月或数年** | 记住用户**偏好的 Cornwall 目的地或住宿类型** | **隐私合规与持久化数据管理** |
| **Long-term (application)** | **所有用户与所有会话** | **持续** | 存放**通用旅行更新**（如 Cornwall 活动日历、季节性景点时间表） | **保持数据新鲜；避免过时或错误信息** |

##### 14.3.2 Human-in-the-loop (HITL)（p447）

- 即便设计良好的旅游信息助手也会遇到**自动化处理不够用**的情况——**查询含糊、可用数据不完整、或某个决策可能具有重大现实影响**。**HITL 方式允许把这类请求升级给人类旅行专家，在发出响应前进行复核。**
- 对我们这个 Cornwall 助手，常见 HITL 场景（p447-448）：
  1. **涉及不寻常活动组合的个性化行程请求**，其**安全性、可行性或时间安排存在不确定性**。
  2. **关于实时中断的查询**——如**恶劣天气、交通罢工、活动取消**——需要**最新的人工判断**。
  3. **需要与本地供应商确认细节的特殊住宿或无障碍请求**。
- **在早期生产部署中 HITL 尤其有价值**：它**帮助确保准确性、防止声誉损害，并提供真实世界反馈来打磨助手的自动化策略**。久而久之，**人工复核的洞察可以被吸收进更好的 guardrails、更好的 prompt 或扩展的知识库**，从而**减少需要升级的案例数量**。

##### 14.3.3 Post-model guardrails（p448）

- 本章聚焦的是**调用 LLM 之前**运行的 guardrails——**筛查查询相关性并重定向超范围请求**。在生产旅游助手里，**你还可能想要 post-model guardrails，在模型输出展示给用户（或发给下游服务如预订 API）之前检查它**。
- 对 Cornwall 助手，post-model guardrails 可包括（p448）：
  1. **过滤过时或不正确的细节**——例如**移除对已永久关闭的景点或已过期活动的引用**。
  2. **编辑敏感信息**——如**小型 B&B 的私人联系电话**（应只在确认预订后才分享）。
  3. **强制品牌语调与风格**——确保所有旅行建议**温暖、亲切、简洁**，与助手人设一致。
  4. **验证结构化输出**——确保任何**预订建议、报价或行程**都符合**其他系统期望的正确格式**。
- **Post-model guardrails 充当最后一道安全网**，捕捉那些"**LLM 的回答看起来合理，但包含事实错误、语调不符、或不适合立即交付给用户**"的情况。

##### 14.3.4 Evaluation of AI agents and applications（p448）

> [!note] 最容易被忽视、但绝对必要的一步（p448）
> 为 agent 走向生产做准备时，**系统化评估**是最容易被忽视却**绝对必要**的一步。这是一个**宽泛且仍在演进的学科**，复杂到**值得单独写一本书**，但它对确保你的旅游助手**在部署后保持准确、安全与高效**至关重要。
> （另：checkpoint 的 **state rehydration** 与 **HITL** 也都依赖它——见 §14.1.3。）

对 Cornwall 助手，评估可包括（p448-449）：

| 评估类型 | 内容 |
|---|---|
| **Functional testing** | 验证助手在**大量测试查询**（如 "Best family-friendly beaches in Cornwall"、"Current weather forecast for St Ives"）上提供**正确、相关、完整**的答案。确保它**待在范围内**并检索到**准确、最新**的信息 |
| **Behavioral testing** | 确认助手**遵守策略与安全规则**，**避免给出不相关或不安全的旅行建议**，并**保持适合旅游与客服的一致、友好语调** |
| **Performance testing** | 在**真实用户负载**下测量**延迟与 API 成本**，如**夏季旅游高峰期**请求可能激增时 |
| **Regression testing** | **确保**在 **prompt 被打磨、工具被更新、或底层 LLM 被替换**时，助手的可靠性仍能保持。做法是**持续对一组预定义的 ground truths 测试系统** |

> [!warning] 原文瑕疵
> 原文 "**Ensureing** the assistant's reliability..." 拼写错误（应为 Ensuring）。

> [!note] p449（原文明确）
> **本书不详细覆盖评估框架与方法论**，但你应当**把评估当作生产前检查清单的核心部分，以及上线后的持续过程**。**持续评估**帮助你在用户发现问题之前发现问题、适应本地活动或服务的变化、并**长期维持助手的可信度**。

##### 14.3.5 Deployment on LangGraph Platform and Open Agent Platform (OAP)（p449）

- 最后一步是**部署**。**如何部署在很大程度上取决于组织的基础设施策略**——应用跑**本地还是云上**，以及围绕**隐私、安全与合规**的 IT 政策。也反映组织选择：**有的团队偏好本地 DevOps 与 SRE 驱动的部署，有的依赖 SaaS 托管以求简单与可扩展**。

**① LangGraph Platform（p449）**：开发完你的 LangGraph 多 agent 系统后，**一条自然路径是部署到 LangGraph Platform**——**LangChain 面向 agentic 应用的全托管方案**。内置特性包括：**水平扩展、持久化状态管理、以及通过熟悉的 LangSmith 仪表盘做端到端监控**。平台**抽象掉了大量运维开销**，让你**以最小的摩擦从原型走到生产**，同时**仍保有可观测性与细粒度调试工具**。

**② Open Agent Platform (OAP)（p450）**：另一个强有力的选项是**把你的 agent 集成进 OAP**。OAP 是一个**灵活的 AI agent 运行时与编排层**，自带**一组预置 agent 模式**——包括 **multi-tool agent 与 supervisor agent**。这些**可被定制与扩展以适配企业用例**，无论是**接入 MCP server、本地向量库，还是其他企业数据源**。OAP 被设计为**在定制 LangGraph agent 与更广阔的"可组合、可互操作 agent 生态"之间架桥**，对**计划协同运行多个 agent**的组织尤其有价值。

> [!note] 双部署模式（p450）
> **LangGraph Platform 与 OAP 都既提供全托管 SaaS，也可以部署到客户自己的云环境**（面向需要**更严格控制数据驻留与合规**的团队）。这种**双重部署模型**意味着你可以**先用托管服务快速起步，之后再迁移到私有部署**（若监管或运维需要）。
> 这些部署路径共同提供了一条**平滑的连续体**：**从笔记本上的开发 → 可扩展的生产托管 → 企业范围的 agent 编排**——让你**在控制力、便利性与运维复杂度之间做合适的取舍**。

#### 14.4 Summary（p450）

- **Memory 让对话变自然**——短期会话记忆**跨轮次保留上下文**，使助手能**处理追问而无需重复信息**。
- **Checkpoints 存储完整执行状态**——LangGraph **在每个节点之后保存快照**，既支持**对话连续性**，也支持**从失败中恢复**。
- **Guardrails 维护范围与安全**——它们**过滤或重定向**超出助手领域或策略准则的请求。
- **多层 guardrail 很有价值**——用 **router 级检查做快速拒绝**，用 **agent 级检查**约束**特定数据或领域**。
- **Post-model guardrails 充当最后安全网**——在**用户看到输出或下游系统处理它之前**，验证**正确性、语调与格式**。
- **Human-in-the-loop 提升可靠性**——把某些案例**升级给人工复核**可以**防止代价高昂的错误**，并**为未来自动化提供训练数据**。
- **评估是持续的，不是一次性的**——**定期的功能、行为、性能与回归测试**确保助手**长期保持可信**。
- **生产就绪是整体性的**——把 **memory、guardrails、人工复核与评估**结合起来，才能为**安全、有效、可扩展的 AI agent** 打下基础。

> [!question] 自测（Ch14）
> 1. 三种 memory 的作用域与持久化差异？表 14.1 里各自的挑战与例子？
> 2. 无状态系统在追问场景下的失效表现？
> 3. checkpoint 与 super-step 的定义？为什么"保存整个图状态"比"只存消息"更灵活？
> 4. checkpoint 支撑的三类用例？
> 5. checkpointer 与 configuration（thread）两个概念？thread ID 通常是什么？
> 6. 加短期记忆的四步改动？
> 7. `InMemorySaver` 的适用边界？生产推荐哪个？四个 saver 类名与对应包？
> 8. **为什么 `use_responses_api=True` 时必须同时开 `use_previous_response_id=True`？** 不开会怎样？
> 9. `get_state_history()` 返回的快照顺序？每个快照含哪三类内容？
> 10. 回卷演示里 `travel_assistant.invoke(None, config=new_config)` 的意图？
> 11. guardrails 的三种实现类别与四个插入点？
> 12. router 级 guardrail 的两个收益？`guardrail_refusal_node` 为什么是 no-op？
> 13. Listing 14.7 里拒绝时 `Command(update=...)` 与正常路由时的差别？
> 14. 为什么需要 agent 级 guardrails（即使已有 router 级）？"belt-and-suspenders" 指什么？
> 15. `pre_model_hook` 与 `post_model_hook` 的区别？`pre_model_guardrail` 的四步逻辑？
> 16. HITL 的三类 Cornwall 场景？长期价值？
> 17. post-model guardrails 的四类检查？
> 18. 四类评估（functional / behavioral / performance / regression）各自关注什么？
> 19. LangGraph Platform 与 OAP 的定位差异？双部署模型指什么？

---

## 附录（Appendices A–E）

> [!abstract] 附录定位
> 五个附录是**环境搭建与选型参考**，不是主线内容，但**复习时很有用**：A 快速上手 [[LangChain]]、B 搭 Jupyter、C 选 LLM（含完整对比表与 benchmark）、D 在 Windows 装 SQLite（第 10、14 章要用）、E 开源 LLM 与本地推理引擎（含迁移第 4 章摘要引擎到开源模型的实操）。

### 附录 A. Trying out LangChain（p451）

**This appendix covers（p451）**
- LangChain 入门。
- **简单句子补全（sentence completions）**。
- 在 Jupyter Notebook 里做**基础 prompt 工程**。

#### A.1 Trying out LangChain in a Jupyter Notebook environment（p451）

- 从一个直白的例子开始：**用 OpenAI 模型补全一个句子，并通过 prompt 工程打磨输出**。
- 选 OpenAI 的原因：它**通过公共 REST API 访问，不需要本地基础设施**。
- 如果你想用开源 LLM 推理引擎（如 **Ollama**）也可以，但**附录 E 才详细讲本地开源 LLM 的搭建**；本附录保持简单，用 OpenAI REST API。

**前置条件（p451）**：本机装有 **Python 3.11 或更高**，并且：
1. 已经拥有或生成一个 **OpenAI key**。
2. 知道如何搭建 **Python Jupyter notebook 环境**。

> 若对这两项不熟悉：见侧栏 **"Creating an OpenAI key"** 与**附录 B**（Jupyter 环境搭建）。**由于大多数读者使用 Windows，作者给出的指令专门面向 Windows + Python 虚拟环境**；用 Linux 或 Anaconda 的话假定你能自行适配。也可以**在 Google Colab 这类在线 notebook 环境里跑**（只要装上所需包）。

**CREATING AN OPENAI KEY（p452，五步）**
1. 登录 OpenAI 账户 <https://platform.openai.com/> 并进入 **API section**。
2. 通过 **profile icon > Your profile > User API key（tab）** 进入 API Keys。
3. 点 **"Create Secret Key"**，命名（例如 `BuildingLLMApps`）并确认。
4. **安全保存该 key**（例如安全的本地文件或密码保险库工具），**因为之后无法再次取回**。
5. 另外**设置消费上限**（例如 **$10**）以控制成本，在左侧菜单 **Settings > Limits** 下配置。

**环境搭建（p452）**

```bat
C:\>cd Github\building-llm-applications\ch01
C:\Github\building-llm-applications\ch01>python -m venv env_ch01
C:\Github\building-llm-applications\ch01>.\env_ch01\Scripts\activate
(env_ch01) C:\Github\building-llm-applications\ch01>
```

> [!note] p453 NOTE（原文）
> 作者在 **Windows cmd shell** 里跑这些命令。Linux 上激活方式略有不同：`./env_ch01/bin/activate` 或 `./env_ch01/Scripts/activate`。**如果用 PowerShell，应当用 `Activate.ps1`。**

```bat
(env_ch01) C:\Github\building-llm-applications\ch01>pip install -r requirements.txt
(env_ch01) C:\Github\building-llm-applications\ch01>jupyter notebook
```
新建 notebook：`File > New > Notebook`，再用 `File > Rename …` 改名为 **`01-langchain_examples.ipynb`**。若已克隆仓库想直接打开该 notebook：`jupyter notebook 01-langchain_examples.ipynb`。

##### A.1.1 Sentence completion example（p453）

```python
from langchain_openai import ChatOpenAI
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                 model_name="gpt-5-nano")
llm.invoke("It's a hot day, I would like to go to the…")
```

> [!warning] 参数名是 `model_name` 不是 `model`
> 这里用的是 **`model_name="gpt-5-nano"`**。全书其他地方多写 `model=...`（如 `ChatOpenAI(model="gpt-5-mini")`）。**两种写法在 LangChain 中都存在**（`model` 是后来的别名/常用参数），但**照抄本书代码时务必注意你复制的是哪一个**。

> [!note] p454 NOTE（原文）
> **为保持执行成本低，使用 `gpt-5-nano`——GPT-5 家族里最小、最便宜的模型**，全书大部分地方都用它。**你也可以切换到 `gpt-5-mini` 或 `gpt-5` 以获得更高准确度。**

输出：`AIMessage(content="…beach to cool off and relax in the refreshing water. The sound of the waves crashing against the shore and the feeling of the warm sand beneath my feet is exactly what I need to unwind and escape from the heat.", response_metadata={'finish_reason': 'stop', 'logprobs': None})`

**SETTING THE OPENAI API KEY WITH AN ENVIRONMENT VARIABLE（p454）**

```bat
set OPENAI_API_KEY=your_openai_api_key
```

```python
api_key = os.getenv("OPENAI_API_KEY")
```
> 该方法依赖操作系统且部分读者不熟悉，因此**正文仍以 `getpass` 方式为主**。

##### A.1.2 Prompt engineering examples（p455）

> **Prompt = 你给 LLM 完成某项任务并生成响应的指令**。它是任何 LLM 应用的关键部分，以至于开发 LLM 应用常常要**花大量时间通过试错来设计与打磨 prompt**。围绕 prompt 已经形成各种模式与技术，催生了一门叫 **prompt engineering** 的学科。

**第一个 prompt 示例（p455）**

```python
prompt_input = """Write a short message to remind users to be
vigilant about phishing attacks."""
response = llm.invoke(prompt_input)
print(response.content)
# Just a friendly reminder to stay vigilant against phishing attacks. Be
# cautious of any suspicious emails, messages, or requests for personal
# information. Stay safe online!
```

**PROMPT TEMPLATE（p455）**
- 第 2 章会讲 prompt templates：它们是**结构化 prompt，允许你跑同一主题的多个版本**。LangChain 为此提供了 **`PromptTemplate`** 类，职责是**从模板结构与输入参数生成 prompt**。

**Listing A.1 用 PromptTemplate 创建 prompt（p456）**

```python
from langchain_core.prompts import PromptTemplate
segovia_aqueduct_text = """The Aqueduct of Segovia
(Spanish: Acueducto de Segovia) is a Roman aqueduct in Segovia,
Spain. It was built around the first century AD to channel water
from springs in the mountains 17 kilometres (11 mi) away to the
city's fountains, public baths and private houses, and was in
use until 1973. Its elevated section, with its complete arcade
of 167 arches, ..."""
prompt_template = PromptTemplate.from_template("""You are an
experienced copywriter. Write a {num_words} words summary of
the following text, using a {tone} tone: {text}""")
prompt_input = prompt_template.format(
    text=segovia_aqueduct_text,
    num_words=20,
    tone="knowledgeable and engaging")
response = llm.invoke(prompt_input)
print(response.content)
# The Aqueduct of Segovia, a Roman marvel in Spain, dates back to the 1st
# century AD, channeling water for centuries.
```

##### A.1.3 Creating chains and executing them with LCEL（p457）

- 用 LangChain 的好处之一是它围绕 **"chain"** 概念建立的处理方式。**Chain = 为达成某个特定结果而串联起来的一条组件流水线**。
- 举例（**不要执行**这段）：可以建一条链来做"抓取网站最新新闻 → 摘要 → 发邮件"：

```python
chain = web_scraping | prompt | llm_model | email_text
```

> 这种**声明式、直观、可读**的链定义方式展示了 **LCEL（LangChain Expression Language）**。后续章节会深入讲。

**用 LCEL 重做前面的摘要任务（p457）**

```python
prompt_template = PromptTemplate.from_template("""You are an experienced
copywriter. Write a {num_words} words summary of the following text,
using a {tone} tone: {text}""")
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                 model_name="gpt-5-nano")
chain = prompt_template | llm
response = chain.invoke({"text": segovia_aqueduct_text,
                         "num_words": 20,
                         "tone": "knowledgeable and engaging"})
print(response.content)
# The Aqueduct of Segovia: A Roman marvel channeling water to the city,
# adorned with 167 arches, symbolizing Segovia's rich history.
```

> [!note] 为什么 `|` 能工作（p458，务必记住）
> 这条链能跑通，是因为 **`PromptTemplate` 与 `ChatOpenAI` 对象都实现了同一个公共接口 `Runnable`**，因此可以被链接起来。**`|` 语法只是语法糖，背后会创建一个 Chain 对象。**
> 相比原先的命令式写法，这种搭建与执行方式**更简单一些**。

### 附录 B. Setting up a Jupyter Notebook environment（p459）

**This appendix covers（p459）**：安装 Python 解释器或某个 Python 发行版。

> 如果你刚开始用 Python Jupyter notebooks，可以把它想成一个**交互式空间**：**输入并运行代码、查看结果、并实时调整代码以得到你想要的输出**。代码片段**不绑定特定 Python 版本**，但为获得最顺畅的体验，**建议跑在 Python 3.11 或更新版本上**。

**INSTALLING THE PYTHON INTERPRETER OR A PYTHON DISTRIBUTION（p459，三个选项）**

| 选项 | 说明 | 适合谁 |
|---|---|---|
| **1. Standalone Python Interpreter** | 从 **python.org** 下载安装 Python 3，按 OS 选安装包。OS 专属指南：<https://docs.python.org/3/using/index.html> | **偏好轻量安装**、不需要发行版捆绑的库与工具 |
| **2. Anaconda** | 从 anaconda.com/download 下载。**自带 Python 与大量数据科学库**（可视化、数据分析、数值/统计），**易于为特定项目创建虚拟环境**，并含 **Anaconda Navigator 图形界面** | **数据科学 / 机器学习项目**，且磁盘空间充足、不想用命令行 |
| **3. Miniconda** | Anaconda 的**轻量替代**，可为特定应用管理虚拟环境而**不占太多磁盘**，**只包含必要的数据科学库**。详见 docs.conda.io/projects/miniconda/ | 想要 conda 环境管理但不想装全量 Anaconda |

**CREATING A VIRTUAL ENVIRONMENT WITH VENV AND UPGRADING PIP（p460）**

```bat
C:\Github\building-llm-applications\ch01>python -m venv env_ch01
C:\Github\building-llm-applications\ch01>.\env_ch01\Scripts\activate
(env_ch01) C:\Github\building-llm-applications\ch01>
```
> 虚拟环境是**自包含的 Python 安装**，专为 `ch01` 文件夹服务，**避免与你机器上其他项目的包版本冲突**。激活成功后系统提示符前会出现 `(env_ch01)`。

```bat
(env_ch01) C:\Github\building-llm-applications\ch01>python -m pip install --upgrade pip
(env_ch01) C:\Github\building-llm-applications\ch01>pip install –r requirements.txt
(env_ch01) C:\Github\building-llm-applications\ch01>pip list
(env_ch01) C:\Github\building-llm-applications\ch01>jupyter notebook
```
> 参考文档：<https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/>

```text
[I 2023-10-23 22:43:26.870 ServerApp] Jupyter Server 2.8.0 is running at:
[I 2023-10-23 22:43:26.870 ServerApp]  http://localhost:8888/tree?token=da9d38f7f0d9b2c4c3aba08c00c7ca2b5ae21f1ee1d42c30
[I 2023-10-23 22:43:26.871 ServerApp]  http://127.0.0.1:8888/tree?token=da9d38f7f0d9b2c4c3aba08c00c7ca2b5ae21f1ee1d42c30
[I 2023-10-23 22:43:26.872 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
```
浏览器会打开 <http://localhost:8888/tree>。建好 notebook 后：`File > Rename …` 命名为 **`prompt_examples.ipynb`**。

> [!tip] p462 TIP（原文）
> 不熟悉 Jupyter notebook 的话，记住**按 `Ctrl + Enter` 执行每个 cell 里的代码**。

> [!warning] 原文瑕疵（图 B.1 说明文字）
> 图 B.1 的 caption 说"**rename the file to `langchain_examples.ipynb`**"，但正文（p462）说的是 **`prompt_examples.ipynb`**，而附录 A（p452）又是 **`01-langchain_examples.ipynb`**。**三处 notebook 名不一致**，属于 MEAP 稿件的遗留问题，按你实际章节选用即可。

### 附录 C. Choosing an LLM（p463）

**This appendix covers（p463）**
- 流行的 LLM。
- 如何选择模型。
- **Words of caution（警示）**。

#### C.1 Popular Large Language Models（p463）

##### C.1.1 OpenAI GPT series（p463）

- **GPT-4**（2023 年 3 月发布）是转折点：**第一个被广泛认可的、展示出高级推理能力的 frontier model**，并**开创多模态**（先文本+图像，后扩展到音频与视频）。
- OpenAI **未公开其架构**；但**广泛报道称 GPT-4 使用 Mixture-of-Experts 设计**，参数规模**可能达到万亿级**——这一转变旨在**提升各类任务的准确度与效率**。
- 演进路线：**GPT-4 → GPT-4o → GPT-4.1**，然后与 OpenAI 独立的**推理导向系列（o1、o3、o4-mini）汇合为统一的 GPT-5 家族**，家族里还有更轻的 **"mini" 与 "nano" 变体**。

> [!note] GPT-5 的关键变化（p464，务必记住）
> GPT-5 代表一次**重要整合**：**不再由用户在 instruction-tuned 模型与 reasoning-tuned 模型之间做选择**，而是**由单一模型根据用户的请求动态决定**——是强调**快速指令跟随**，还是**更深入的推理**。
> 这反映了 LLM 发展的一个大趋势：**降低终端用户的复杂度，同时在底层扩展灵活性**。

- LangChain 通过 **`langchain-openai`** 包与 OpenAI 模型无缝集成，也支持**通过兼容 OpenAI REST API 的推理引擎使用开源模型**（见附录 E）。

##### C.1.2 Gemini（p464）

- **2023 年 12 月**：Google 推出 **Gemini 1.5**，多模态（文本、音频、图像、代码）。阵容从 **Gemini Ultra**（高级任务，MoE 架构）到 **Gemini Nano**（轻量移动端）。
- **Gemini Ultra 在 benchmark 上超过 PaLM-2**，擅长推理、数学理解与代码生成。
- **突出特性是超大上下文窗口**：可容纳**最长 1 小时视频、11 小时音频、超过 30,000 行代码库，或 700,000+ 单词**；**研究测试扩展到 1000 万 token**。
- **Gemini 2.0**（2024 年 12 月）：由 **Trillium TPU** 驱动，支持多模态查询、编码与复杂数学的复杂推理。**旗舰 Gemini 2.0 Flash** 支持多模态输入与输出（文本、图像、视频、音频、**可操控的多语言 TTS**），**速度是 1.5 Pro 的两倍**，**集成了原生工具**。
- **Gemini 2.5**（2025 年 5 月）：性能、效率与多模态能力进一步增强；**2.5 Pro** 改进推理、更长上下文处理、更快响应；**与 Google 生态集成更好、工具使用更紧密、多语言支持更可靠**。
- LangChain 通过 **`langchain-google-genai`** 包访问 Gemini。

##### C.1.3 Gemma（p465）

- **2024 年 2 月**：Google 推出 **Gemma**——**Gemini 的开源对应物**，聚焦**轻量功能**。
- 基于与 Gemini **相同的研究与技术栈**；提供 **2B 与 7B** 参数的模型权重文件，**可免费使用**。
- 针对 **NVIDIA GPU 与 Google Cloud TPU** 优化；附带 toolkit 以方便**微调与推理**。

##### C.1.4 Claude（p465）

- **2023 年 3 月**：**Anthropic 与 Google 推出 Claude**，设计上**高度强调诚实与安全**。擅长**摘要、编码、写作、以及基于 chatbot 的问答**。
- Anthropic **未公开架构与训练细节**；Claude 树立了新标准：支持 **100,000 token**——**当时最大的上下文窗口**，使其能处理复杂任务。为提升速度，Anthropic 发布了 **Claude Instant**。
- 后续更新：**Claude 2**（2023-07）、**Claude 3**（2024-03）、**Claude 3.5**（2024-10）、**Claude 3.7**（2025-02），在准确度、安全性与多语言任务通用性上持续改进。
- **Claude 3.7** 有**更大更准的 Sonnet** 与**更小更快的 Haiku**。**Sonnet 与 GPT-4.1、Gemini 2.5 Pro 同档**；**Haiku 可视为与 GPT-4o-mini 同组**。
- 通过 **`langchain-anthropic`** 包访问。

> [!warning] 原文瑕疵
> 正文写 "**Anthropic and Google launched Claude**"——Claude 是 **Anthropic** 的产品，与 Google 无关。此处**疑为原文笔误**（可能想写 "Anthropic, backed by Google"），笔记如实标注。

##### C.1.5 Cohere（p465）

- 由**前 Google Brain 员工**支持（包括 **Aidan Gomez**——《Attention Is All You Need》共同作者），**专注企业需求**。
- 以**精确与一致**著称；模型规模从 **60 亿到 520 亿参数**，让组织能量身定制。
- **曾在某个时点取得了 LLM 中的最高准确度**；**Jasper、Spotify** 等大公司采用。**但成本高于 OpenAI 那些更广为人知的模型。**
- 通过 **`langchain-cohere`** 包访问。

##### C.1.6 Llama（p466）

- Meta 的 **Llama** 系列在推进**开放访问 AI** 方面扮演了重要角色。**2023 年首次推出 70B 参数模型**，迅速演进为一个灵活的开源平台，并有更小的变体适配不同算力需求。
- 基于 transformer 架构，在多样化公开数据集上训练；**启发了 Vicuna、Orca 等衍生模型**。
- 2023–2024：Meta 发布 **Llama-2 与 Llama-3**，包括 **405B 参数模型**并引入**视觉能力**。
- **2025 年 4 月**：Meta 推出 **Llama 4**，架构大幅改进。阵容包括：
  - **Scout**：**109B 参数**，多模态，**10M token 上下文**。
  - **Maverick**：**400B 参数**，面向推理优化。
  - **Behemoth**：**2T 参数**，仍在训练中，目标是超越当前 benchmark。
- **虽然是 open-weight，但商业使用有许可约束。**
- 通过 **GPT4All、Ollama** 等 wrapper 与 LangChain 兼容。

##### C.1.7 Falcon（p466）

- 由 **Technology Innovation Institute** 开发，是 **transformer-based、causal decoder-only** 模型。
- **Falcon 3**（2024 年 12 月）表现强劲：**Falcon 3 10B** 在 **MUSR 与 MMLU_PRO** 上与 **Qwen 2.5 7B、Gemma 9B** 相当，而在 **MATH** benchmark 上**超过它们**。

##### C.1.8 Mistral（p466）

- **Mistral AI** 成立于 2023 年，迅速成为开源 LLM 领导者，以**高效与高性能设计**著称。
- 先推出 **Mistral 7B**，随后是 **Mixtral 8x7B 与 8x22B**——两者都使用 **Sparse Mixture-of-Experts (MoE)** 架构，**每个 token 只激活一部分参数**，以提升成本效率与性能。
- **2025 年 5 月**发布 **Mistral Medium 3**：面向企业的中等规模模型，**以更低成本提供强性能**，并**支持混合部署**。

##### C.1.9 Qwen（p467）

- **Qwen** 由**阿里云**开发，**2023 年 8 月**在 GitHub 开源。模型规模 **18 亿到 720 亿参数**，训练数据 **2.2 万亿到 3 万亿 token**。
- 通用之外还有**针对特定任务的微调版本**：**Code-Qwen**（编码）、**Math-Qwen**（数学）。**Qwen-Chat** 用 [[RLHF]] 微调（类似 ChatGPT）。
- 支持**约 30,000 token** 上下文长度，**在英语与中文上表现尤其好**。

##### C.1.10 Grok（p467）

- **Grok** 由 **xAI** 开发，2023 年末首次亮相，**最初聚焦会话任务并与 X 平台集成**，采用 **MoE 架构**，支持**最多 128,000 token**。
- 后续 **Grok-2 / Grok-2 Mini** 增加了图像生成并改进性能与速度。
- **2025 年 2 月**：**Grok 3** 发布，**算力提升 10 倍**，新增推理模式（**"Think" 与 "Big Brain"**）、通过 **"DeepSearch"** 做实时数据检索、以及图像编辑能力。
- **2025 年 5 月**：**Grok 3.5** 以 beta 发布，增强技术推理与重新设计的 RAG 系统。
- **Microsoft 与 xAI 合作**，在 **Azure AI Foundry** 上托管 Grok 3 与 Grok 3 Mini。

##### C.1.11 Phi（p467）

- **Phi-3 家族**是**小语言模型（SLM）**，旨在**用更少的资源提供大语言模型的许多能力**。得益于 Microsoft 的创新训练方法，**在语言、编码与数学任务上超过同规模及更大一档的模型**。
- **Phi-3-mini（38 亿参数）**表现卓越，**可与两倍于其规模的模型媲美**；后续有 **Phi-3-small（70 亿）** 与 **Phi-3-medium（140 亿）**。
- 获取途径：**Microsoft Azure AI Model Catalog、Hugging Face、Ollama（本地部署）、以及 NVIDIA NIM 微服务（标准 API 接口）**。
- **Phi-3.5-MoE**：Phi 家族最新成员，**轻量级、SOTA 开源模型**，针对**代码、数学、逻辑等推理密集型任务**优化；支持多语言，**128K token 上下文**；面向**内存受限与延迟敏感环境**；可通过 **Azure AI Studio 与 GitHub 的 serverless API** 访问。

##### C.1.12 DeepSeek（p468）

- **DeepSeek** 是一家中国 AI 公司，**2023 年由梁文锋创立**，开发了在性能与成本效率上可与领先系统媲美的开源 LLM。
- **DeepSeek-V3**：**MoE 架构，6710 亿参数（每 token 激活 370 亿）**，在 **14.8 万亿 token** 上训练，采用**监督微调 + 强化学习**。
  - 尽管规模巨大，训练**仅需 278.8 万 GPU 小时**（Nvidia H800），**成本不到 600 万美元**。
  - 性能**超过其他开源模型、并媲美顶级专有系统**，擅长数学、编程、推理与多语言任务；其 AI 助手**曾超越 ChatGPT 成为 Apple App Store 免费榜第一**。
- **DeepSeek-R1** 与 **OpenAI o1** 这类高端 LLM 竞争，**专精复杂推理与编码**，通过 **chain-of-thought** 推理实现。**用 2000 块 Nvidia H800、成本 560 万美元**训练，其效率引发了**关于可持续 AI 训练的讨论**。
- **两个模型都是开源的，但会回避政治敏感话题**，引发隐私担忧与关于中国 AI 影响力上升、技术力量平衡转移的全球讨论。

**表 C.1 LLM 模型对比（*带星号的规模为估算值，p468）**

| Model | Developer | Launch | Num params | Max tokens | Open source |
|---|---|---|---|---|---|
| GPT-4o | OpenAI | May 24 | 200B* | 128K | No |
| GPT-4.1 | OpenAI | Apr 25 | N/A | 1M | No |
| o1 | OpenAI | Oct 24 | 400B* | 128K | No |
| o3 | OpenAI | Dec 24 | 200B* | 128K | No |
| Gemini 2.5 Pro | Google | May 25 | N/A | 1M | No |
| Gemma-3 | Google | Mar 25 | 1B-27B | 128K | Yes |
| Claude Sonnet-3.7 | Anthropic | Feb 25 | N/A | 200K | No |
| Command R+ | Cohere | Aug 24 | 100B | 128K | No |
| Llama-4 | Meta | Sep 24 | 90B | 128K | Yes |
| Falcon3-10B-Base | TII-UAE | Dec 24 | 10B | 32K | Yes |
| Mixtral-8x22B-Instruct-v0.1 | Mistral AI | Mar 24 | 141B | 64K | Yes |
| Qwen2.5 72B | Alibaba Cloud | Sep 24 | 72B | 128K | Yes |
| Grok 3.5 | xAI | Feb 25 | 314B | 1M | No |
| DeepSeek-V3 | Deepseek AI | Dec 24 | 671B | 128K | Yes |
| DeepSeek-R1 | Deepseek AI | Jan 25 | 671B | 132K | Yes |
| Phi-4.0 | Microsoft | Dec 24 | 14B | 128K | Yes |

> [!warning] 表 C.1 与正文的数值冲突（原文自相矛盾，如实标注）
> ① 表 C.1 中 **Llama-4 标为 90B / Sep 24**，但正文（C.1.6）说 **Llama 4 于 2025 年 4 月发布**，且阵容是 **Scout 109B / Maverick 400B / Behemoth 2T**——**"90B / Sep 24" 更像是 Llama-3.x 的数据被错贴到 Llama-4 行**。
> ② 表 C.1 中 **Gemma-3 为 1B-27B**，而正文 C.1.3 讲的是 **Gemma（2024-02）提供 2B 与 7B**。
> ③ 正文 C.1.11 讲的是 **Phi-3 家族（3.8B / 7B / 14B）**，表 C.1 列的是 **Phi-4.0 14B**。
> 这些不一致源自 MEAP 稿件在不同时间点的更新，复习时**以"趋势"而非精确数值**把握。

#### C.2 How to choose a model（p469）

**九个关键考量因素（p469）：**
1. **Model Purpose**（模型用途）
2. **Proprietary vs. Open Source**（专有 vs 开源）
3. **Model size**（模型规模）
4. **Context Window size**（上下文窗口大小）
5. **Supported Languages**（支持的语言）
6. **Accuracy vs. Speed**（准确度 vs 速度）
7. **Cost and Hardware Requirements**（成本与硬件需求）
8. **Task suitability**（任务适配度）
9. **Safety and Bias**（安全与偏见）

##### C.2.1 Model Purpose（p469）

- 有些 LLM 灵活、能处理多种任务；另一些**专为特定功能定制**。例如 **GPT-4 或 Gemini 1.5 Pro** 通用且适应性强，而 **Code Llama、Qwen Coder** 顾名思义专精生成代码。
- **专用模型通常比通用对应物更小**。**如果你有清晰的用例，最好选一个专门为该目的创建与训练的 LLM。**
- 常见 LLM 专精方向：从较简单的**文本分类、情感分析**，到更高级的**文本摘要、翻译、代码分析、文本生成、问答、逻辑与推理**。

##### C.2.2 Proprietary vs. Open-Source（p470）

| 维度 | Proprietary（专有） | Open-source（开源） |
|---|---|---|
| 内部细节 | **保密**：架构、参数量、训练细节通常不公开 | **完全透明**：可访问底层实现、架构与训练过程细节 |
| 交付方式 | 由 OpenAI、Gemini、Cohere、Anthropic、Stability AI 等**作为云端订阅服务通过 REST API 提供** | 需自行部署 |
| 定价 | **取决于所用模型的准确度与处理的 token 数** | 免许可费，但需自建基础设施 |
| 优势 | **便利**：开箱即用，无需管理硬件或基础设施 | ① **可部署完全私有的方案**，无需把敏感数据发给第三方；② **可在领域专用数据集上微调** |
| 劣势 | **提交给这些服务的数据会被保留并可能被提供方处理**，对敏感数据是隐患 | **通常需要自己托管与管理基础设施**——配置 GPU、投入 IT 资源维护与扩展 |

> [!tip] 折中方案（p470）
> 可以选择**托管 LLM 平台**，如 **IBM Watsonx、Amazon Bedrock、Azure AI Studio、Google Vertex AI**。这些服务提供**可扩展、安全的环境**来运行**开源与专有模型**，**省掉大量自托管的运维复杂度**。
> **LangChain 同时支持两者**：专有模型（OpenAI、Gemini、Cohere）+ 通过 **Ollama** 等推理引擎 wrapper 使用开源模型。

##### C.2.3 Model size (Number of Parameters)（p470）

- 模型的**参数 = 人工神经网络中的权重**，训练中被调整以从数据中学习模式。
- **参数越多，模型能捕捉的复杂度与细微差别越大，潜在准确度越高**；但**更大的模型需要大量硬件资源**（更多内存、高性能 GPU），并且**推理延迟往往更高**。
- **压缩技术可以在不明显损失准确度的情况下减小模型规模**（在讲开源 LLM 的章节讨论）。
- 语言模型的参数量跨度极大：**从 GPT-4 与 Gemini 1.5 Ultra 的万亿级，到 Mistral 与 Gemma 的几十亿级**。

##### C.2.4 Context Window size（p471）

- **输入 token 数上限直接影响 LLM 的功能与对不同任务的适配度**。
- **token 上限较小的模型**适合**简洁 prompt 与直接了当的交互**；这类限制通常源自设计选择或算力约束，模型一般**专精于较窄的任务集**。
- **token 容量更高的模型**（常设计为通用型）能处理**更详细、上下文更丰富的输入**，更适合**复杂的多步任务**。
- **结论：token 容量是选 LLM 时的关键考量。让 token 上限与项目需求对齐，才能有效利用模型能力。**

##### C.2.5 Multilingual Support（p471）

- 有些 LLM 精通多种语言，**甚至包括拉丁语、古希腊语、乃至腓尼基语等古代语言**；另一些主要面向英语。
- **通常 LLM 在训练数据丰富的语言上表现最好**（如英语、中文、西班牙语）。
- **如果涉及较冷门的语言，可能需要找专用 LLM，甚至自己做微调。**

##### C.2.6 Accuracy vs. Speed（p471）

- **更大、参数更多的模型**提供**更高的精确度与更细腻的响应**，尤其对复杂语言任务；**代价是处理更慢、算力需求更大**。
- **更小的模型**更快，**更适合实时应用**；牺牲部分准确度，但在**需要快速响应**的任务上表现出色。
- **压缩技术（讲开源模型的第 10 章讨论）架起了这座桥**：**参数更少的紧凑模型现在能达到与更大模型相当的准确度**，使"速度 vs 精确度"的取舍不再是那么强的限制。

##### C.2.7 Cost and Hardware Requirements（p472）

- **专有 LLM** 通常**按准确度与处理的 token 数定价**；精度越高、能力越强，成本越高，组织需**在准确度与预算之间权衡**。
- **开源 LLM** 在许可上更便宜，**但把成本负担转移到硬件与基础设施**：部署需要**强力 GPU、充足 RAM、可靠的虚拟机**，还需要**熟练的 IT 人员**做部署、维护与支持。
- **选择取决于组织目标与资源**：专有模型**用钱换便利与性能**；开源模型**用硬件与 IT 投入换灵活性与成本节省**。

##### C.2.8 Task suitability (standard benchmarks)（p472）

- 模型对特定任务的效果取决于**架构、规模、训练数据与微调**。
- **排行榜**如 **Hugging Face Open LLM Leaderboard** 与 **LMSYS Chatbot Arena Leaderboard** 提供了**跨 benchmark 比较模型的集中方式**。

**六个广泛认可的 benchmark（p472-474）：**

| Benchmark | 内容与要点 |
|---|---|
| **IFEval**（Instruction-Following Evaluation） | 评估 LLM**遵循自然语言指令**的能力。使用 **25 种"可验证指令"**（如字数、关键词提及），含 **500 个 prompt**。为昂贵且不一致的人工评估、以及可能有偏的 LLM 评估提供**简单可复现的替代**。论文 arXiv 2311.07911 |
| **BBH**（Big Bench Hard） | BIG-Bench 中 **23 个困难任务**的子集，针对语言模型**历来低于人类平均评分者**的领域。任务常需**多步推理**。用 **CoT prompting** 后，**PaLM 与 Codex 分别在 10 个与 17 个任务上超过人类**。强调：**仅用 few-shot prompting 会低估 LLM 潜力，CoT 才能揭示其高级推理能力**，且**随规模增大更明显**。论文 arXiv 2210.09261 |
| **MATH, L5**（Mathematics Aptitude Test for Euristics - Level 5） | **12,500 道高难度数学题**，每题含**详细分步解答**，便于模型学习推导与解释。另附辅助预训练数据集。**但模型在 MATH 上的准确率仍然很低**，说明**仅靠扩大 Transformer 规模不足以获得强数学推理**。论文 arXiv 2103.03874 |
| **GPQA**（Google Proof Q&A） | **448 道生物、物理、化学的多选题**，由领域专家编写，**极难**。拥有高等学位的专家参与者准确率 **65%**（剔除已识别错误后 74%），而**可自由上网的非专家平均仅 34%**——因此问题实际"**Google-proof**"。旨在辅助开发**可扩展的监督方法**。论文 arXiv 2311.12022 |
| **MuSR**（Multistep Soft Reasoning） | 用**自然语言叙事**框架评估**多步推理**；包含**1000 词的谋杀谜题**等复杂场景，由 **neurosymbolic synthetic-to-natural 算法**生成。**比典型合成 benchmark 更真实、更难**，同时**对人类标注仍可及**。突显了 **CoT 等当前推理技术的局限**。论文 arXiv 2310.16049 |
| **MMLU-PRO** | 在 MMLU 基础上引入**更具挑战性、面向推理的问题**，并**把选项从 4 个扩展到 10 个**；**移除琐碎与噪声问题**。相比 MMLU，**模型准确率下降 16%–33%**，且**对 prompt 变化的敏感度降低（稳定性提升）**。**用 CoT 的模型在 MMLU-Pro 上表现更好**。论文 arXiv 2406.01574 |

**表 C.2 主流 LLM 的 benchmark 得分（%，p475）**

| Model | IfEval | BBH | MATH-L5 | GPQA | MuSR | MMLU-PRO |
|---|---|---|---|---|---|---|
| GPT-4o | 85.60 | 83.10 | 76.60 | 53.60 | N/A | 74.68 |
| Gemini 2.0 Flash | N/A | 86.80 | 89.70 | 62.10 | N/A | 76.40 |
| Claude 3.5 Sonnet | 88.00 | N/A | 71.1 | 59.40 | N/A | 78.00 |
| Command R+ | N/A | N/A | 44.0 | N/A | N/A | N/A |
| Grok 2 | 75.50 | N/A | 76.1 | N/A | N/A | N/A |
| DeepSeek-V3 | 86.10 | N/A | N/A | 59.10 | N/A | 75.90 |
| Qwen2.5-72B-Instruct | 86.38 | 61.87 | 1.21 | 16.67 | 11.74 | 51.40 |
| Qwen2.5-Coder-32B | 43.63 | 48.51 | 30.59 | 12.86 | 15.87 | 47.81 |
| Qwen2.5-Math-7B | 24.60 | 22.01 | 30.51 | 5.82 | 5.00 | 19.09 |
| Llama-3.3-70B-Instruct | 89.98 | 56.56 | 0.23 | 10.51 | 15.57 | 48.13 |
| Mixtral-8x22B-Instruct-v0.1 | 71.84 | 44.11 | 18.73 | 16.44 | 13.49 | 38.70 |
| Mistral-7B-v0.3 | 22.66 | 23.95 | 3.02 | 5.59 | 8.36 | 21.70 |
| Gemma-2-27b-it | 79.78 | 49.27 | 0.76 | 16.67 | 9.11 | 38.35 |
| Falcon3-10B-Base | 36.48 | 41.38 | 24.77 | 12.75 | 14.17 | 36.00 |
| Phi-3.5-MoE-instruct | 69.25 | 48.77 | 22.66 | 14.09 | 17.33 | 40.64 |

> [!note] 表 C.2 值得注意的反直觉数据
> **Llama-3.3-70B-Instruct 的 MATH-L5 只有 0.23**，**Qwen2.5-72B-Instruct 只有 1.21**，**Gemma-2-27b 只有 0.76**，而 **Qwen2.5-Math-7B 却有 30.51**。这说明 **MATH-L5 是极难的 Level-5 子集，且专精数学的小模型远胜通用大模型**——这正是"**按任务选模型**"最有力的证据。

##### C.2.9 Safety and Bias（p475）

- 确保 LLM 的**安全与公平**对合乎伦理、负责任的 AI 使用至关重要。重点是**防止有害、冒犯性或带偏见的输出**——它们**可能对个人造成负面影响或强化刻板印象**。
- **安全方面**：LLM 必须避免生成**性别歧视、种族主义或仇恨**内容。由于模型从**可能含有有害材料的海量互联网文本**中学习，**实施健壮的过滤与监控对于让输出符合伦理标准至关重要**。
- **减少偏见同样重要**：缺乏仔细监督时，LLM 可能**无意中延续刻板印象**。例如**假定医生是男性、护士是女性**，就强化了陈旧的性别偏见，损害包容性与公平性。
- **在医疗、客服、教育等领域尤其重要**——无偏见且准确的响应至关重要。**定期打磨训练数据与微调模型是确保公平与包容的必要步骤。**

##### C.2.10 A practical example（p475）

> **场景**：实现一个**代码助手 chatbot**，为**股票交易策略生成 Python 片段**。目标用户是**金融机构中支持交易员的软件开发者**。
> **约束**：① 代码生成器必须**使用专有的内部交易库**，**保密性是首要关切**——公司政策**严禁将引用专有交易库的任何代码提交给外部系统**；② 必须**快速生成代码**，同时**保持高准确度**以减少 bug、避免延误，**尤其在交易波动期**；③ 因为是金融公司，**成本不是限制因素**。

**决策流程（p477-478，四步）：**

1. **General-purpose vs. Specialized Models**：**聚焦专为代码生成优化、特别是面向 Python 的专用 LLM**，它们比通用模型更适合该任务。
2. **Privacy and Confidentiality**：鉴于专有交易库的敏感性，**公司政策要求代码不得对外暴露** → **必须选开源模型**，确保数据留在组织内部。
3. **Model Size**：虽然成本不是问题，但模型必须**平衡准确度与速度** → **中等规模模型是理想的**。筛选过程把选项收窄到**七个 LLM 的短名单**，包括通用代码生成器与 Python 专用模型。
4. **Accuracy Evaluation**：用 **Python HumanEval 分数**（表 C.3，取自 Hugging Face 排行榜 <https://huggingface.co/spaces/bigcode/bigcode-models-leaderboard>）评估短名单模型，该分数**衡量 Python 代码生成的准确度**。最终 **Qwen2.5-Coder-32b** 因**在准确度与速度之间取得更优平衡**而被选中。

> [!info] 建议复习原书图表：第 477 页 - 图 C-1
> **核心结论：选模型的决策树是"先用途（通用 vs 专用）→ 再隐私（专有 vs 开源）→ 再规模（精度 vs 速度）→ 最后用任务 benchmark 定案"。**在这个案例里**"保密"这一条直接把专有模型全部排除**，是最硬的约束。

**表 C.3 Python HumanEval 排名（p478）**

| Model | humaneval-python |
|---|---|
| **Qwen2.5-Coder-32B-Instruct** | **83.20** |
| DeepSeek-Coder-7b-instruct | 80.22 |
| CodeLlama-70b-Instruct | 75.60 |
| Phind-CodeLlama-34B-v2 | 71.95 |
| CodeLlama-70b-Python | 55.49 |
| CodeLlama-7b-Python | 40.48 |
| StarCoder2-7B | 34.09 |

> **虽然 Qwen2.5-Coder-32b 被选为首选，但仍值得评估其他强力替代：Phind CodeLlama 34b、Deepseek Coder 7b、Code Llama 7b Python。**

#### C.3 A Word of Caution（p478）

> [!warning] 五类风险（p478-479，务必记住）
> 1. **Bias（偏见）**：LLM **可能继承并再现训练数据中存在的偏见**，导致**有害刻板印象或不公平结果**。若你的应用涉及**敏感用户画像**，务必**实施 guardrails**（**内容过滤、人工监督、prompt 工程**），并**评估多个 LLM 以找出在你的具体用例中偏见最小的一个**。
> 2. **Privacy and Security（隐私与安全）**：**专有 LLM 可能把 prompt 数据用于模型改进**，引发隐私与保密担忧。缓解办法：**在私有环境中部署开源模型**，你对数据处理保有完全控制。**某些提供方（如 OpenAI）提供企业方案，保证 prompt 数据不用于训练**——**但最终取决于你是否信任提供方会履行其数据隐私承诺**。
> 3. **Hallucinations（幻觉）**：LLM **有时会产出不正确或编造的答案**。当用户质疑某个输出时，**透明度与可解释性是关键**。**LangChain 的评估框架**等工具有助于**通过提升响应准确度来减少幻觉**。
> 4. **Responsibility and Liability（责任与法律）**：**LLM 的法律格局仍不明朗**。确定**谁为 LLM 输出造成的错误或损害负责**是复杂的。**提供方通常在条款与 chatbot 界面中加入免责声明以限制责任。**部署 LLM 时，**要考虑问责标准并定义清晰的使用准则**。
> 5. **Intellectual Property (IP) Rights（知识产权）**：**在不受限数据上训练的 LLM 可能无意中生成侵犯 IP 法的内容**。有些模型的对策是**只在公有领域材料上训练**。**若你的应用要求严格 IP 合规，需核实所选 LLM 规避了专有或受版权保护的内容。**

> **理解这些挑战，能确保你负责任地部署 LLM 并避免意外风险。**

### 附录 D. Installing SQLite on Windows（p480）

**This appendix covers（p480）**：在 Windows 上安装 SQLite。

> [!note] 核心事实（呼应 §10.3.1）
> **SQLite 不需要完整安装。只需解压包、放到一个文件夹、并把该文件夹加入系统的 Path 环境变量。** 其他操作系统请查 SQLite 官方文档。

#### D.1 Installing SQLite（p480）

**四步（p480-481）：**

**1. Download SQLite（下载）**
- 前往 SQLite 下载页：<https://www.sqlite.org/download.html>
- 下载最新的**压缩工具包**，例如 **`sqlite-tools-win-x64-3460100.zip`**。

**2. Extract Files（解压）**
- 把下载的文件解压到某个文件夹，例如 **`C:\sqlite`**。
- 解压后你会在 **`C:\sqlite\sqlite-tools-win-x64-3460100`** 里看到包含 SQLite 可执行文件在内的文件。

**3. Add SQLite to the System Path（加入系统 Path）**
- 打开**开始菜单 → 控制面板**，搜索 **"edit system environment variables"**。
- 在 **System Properties** 中点 **Environment Variables** 按钮。
- 在 **System variables** 区选中 **Path** 并点 **Edit**。
- 在列表末尾添加 **`C:\sqlite\sqlite-tools-win-x64-3460100`**，然后点 **OK** 关闭所有对话框。

**4. Verify Installation（验证）**
- 打开**新的命令 shell**，输入 **`sqlite3`**。若一切正常，你会**进入 SQLite 提示符**，可以开始创建与管理数据库。

> [!tip] 用途
> 装好并配置完成后，你就可以创建**第 10 章与第 14 章**示例所需的数据库了。（第 10 章是 `UkBooking.db`，第 14 章是 `hotel_db/cornwall_hotels.db`。）

### 附录 E. Open-source LLMs（p482）

**This appendix covers（p482）**
- 开源 LLM 的优势：**灵活性、透明度、控制力**。
- 领先开源 LLM 的**性能 benchmark 与关键特性**。
- **本地部署的挑战**与应对策略。
- 为你的用例**选择最优的推理引擎**。

> [!abstract] 本附录动机
> 前面章节你一直用 **OpenAI 的公共 REST API**——这是构建 LLM 应用的**最直接方式**（不需要搭建本地 LLM host）。注册 OpenAI、生成 API key 后就能发请求。**主要缺点是成本**（跑摘要之类的例子可能要花几分甚至几美元）；**如果是给公司做项目，隐私也可能是顾虑**——**有些雇主会完全禁用 OpenAI**，以避免泄露敏感或专有数据的风险。
> 本附录介绍**开源 LLM**——**降低成本与解决隐私顾虑的实用方案**。对个人与**重视数据机密性**、或刚接触 AI 的组织尤其有吸引力。最后会展示**如何把前面构建的摘要与 QA 系统迁移到本地开源 LLM**。

#### E.1 Benefits of open-source LLMs（p483）

##### E.1.1 Transparency（p483）

- **闭源模型常常像"黑箱"**，难以理解，**对合规可能造成问题**——**在医疗与金融等行业尤其如此**。缺乏透明度**限制了可定制性**，并**给审计与问责带来挑战**。
- **开源 LLM 相反**：在**架构、训练数据与方法**上是透明的。组织可以**检查、验证并修改代码**以满足特定需求，**确保合规并培养信任**。开发者获得**扩展与改造模型以适应独特应用的灵活性**，提升控制力与监督能力。
- **透明的来源增强对模型完整性的信任**，提供**可验证的保证**而非依赖盲信。这种清晰性也有助于**应对潜在的隐私风险**。
- **但透明也伴随责任**：**用户要为缺陷与财务影响承担问责**；**开放访问在防护不足时可能带来网络安全风险**。

##### E.1.2 Privacy（p483）

- 隐私与安全至关重要，**尤其在金融与医疗等受监管行业**。**敏感数据或 PII 的泄露会损害信任与声誉**。使用**专有公有云 LLM** 可能引发**安全与知识产权风险**，**对处理敏感数据的公司尤甚**。
- **开源 LLM 通过支持本地（on-premises）或私有云部署来缓解这些顾虑**：**数据留在企业网络内，降低暴露风险**。这些模型**可定制以满足隐私需求**，包括**实施安全协议、内容过滤与数据匿名化**；也**支持符合隐私法规与行业标准**。
- **随着隐私法规日趋严格，开源 LLM 对追求数据控制权的组织越来越有吸引力。**

##### E.1.3 Community driven（p483）

- **专有 LLM 通常由单一组织按固定愿景开发**；**开源 LLM 则受益于从个人到企业的多元开发者社区的贡献**——这些贡献**改进特性、提供灵活性，并通过公开 fork 与私有定制促进成长**。
- 开源社区产出**种类繁多的模型与训练方法**，**快速推动该领域发展**。虽然重要贡献者会影响方向，但**开放的本质允许任何人参与**，推动协作与创新。这一动态**随着架构、数据集与训练方法的演进而缩小了与专有模型的性能差距**。
- **但社区项目可能面临争议或管理不善等挑战，可能拖慢进度。**尽管如此，开源模型**让较小的组织也能与行业领导者竞争，拉平了竞技场**。
- **选择取决于你的优先级**：若**控制、定制与社区参与**重要 → 开源；若**严格的 SLA 或开箱即用方案**更关键 → 专有。

##### E.1.4 Cost Savings（p484）

- 开源 LLM **因没有许可费，通常比专有模型更具成本效益**。但**本地部署可能涉及显著的前期资本支出**，**在云上运行也会产生持续的运营费用**。**即便如此，开源模型的总拥有成本（TCO）在中长期通常低于专有 LLM 的周期性费用。**
- **正确选择取决于你的用例、预期的文本处理量、以及承担初始部署成本的准备程度：**
  - **初期用量低** → **按量付费的专有模型可能更实际**。
  - **随着用量增长、客户群足以支撑基础设施投资** → **转向开源模型可以省钱**。
  - **如果你已具备部署与管理开源 LLM 的技能** → **从本地起步可能更具成本效益**。但**必须考虑隐性成本，如员工在搭建与维护上花费的时间**。
- **成本效益还取决于应用形态**：专有厂商**按处理的 token 数收费**，**对"摘要大量文本"这类任务可能变得昂贵**——此时开源模型可降低成本。反之，**对于采用 [[RAG]] 等高效策略、文本处理量最小的应用，专有模型可能更经济。**
- **另一个优势是可以通过专门训练对开源 LLM 做微调，创建定制模型。**但这涉及**咨询费、员工时间、算力资源与更长的时间线**等开支。**当没有专有模型适合你的特定领域时，自建并微调开源 LLM 可能是唯一选择——只是得自掏腰包。**

#### E.2 Popular open-source LLMs（p485）

**表 E.1 出版时最流行的开源 LLM（p486）**

| Model | Developer | HuggingFace URL | Model Type | Size | Context window | License |
|---|---|---|---|---|---|---|
| DeepSeek-V3 | Deepseek AI | /deepseek-ai/DeepSeek-V3 | Foundation | 671B | 128K | MIT License |
| Qwen2.5-72B-Instruct | Qwen | /Qwen/Qwen2.5-72B-Instruct | Instruct | 72B | 128K | Qwen license |
| Qwen2.5-Coder-32B | Qwen | /Qwen/Qwen2.5-Coder-32B | Code | 32B | 32K | Apache 2.0 |
| Qwen2.5-Math-7B | Qwen | Qwen/Qwen2.5-Math-7B | Domain specific (Math) | 7B | 32K | Apache 2.0 |
| Llama-3.3-70B-Instruct | Meta Llama | /meta-llama/Llama-3.3-70B-Instruct | Instruct | 70B | 128K | Llama 3.3 community license |
| Mixtral-8x22B-Instruct-v0.1 | Mistral AI | /mistralai/Mixtral-8x22B-Instruct-v0.1 | Instruct | 141B | 64K | Apache 2.0 |
| Mistral-7B-v0.3 | Mistral AI | mistralai/Mistral-7B-v0.3 | Foundation | 7B | 32K | Apache 2.0 |
| gemma-2-27b-it | Google | google/gemma-2-27b-it | Foundation | 27B | 8K | Gemma License |
| Falcon3-10B-Base | TII-UAE | tiiuae/Falcon3-10B-Base | Foundation | 10B | 32K | Falcon LLM License |
| Phi-3.5-MoE-instruct | Microsoft | microsoft/Phi-3.5-MoE-instruct | Instruct | 41.9B | 128K | MIT License |

**模型类型（Model Type）五类（p485）：**

| 类型 | 说明 |
|---|---|
| **Foundation** | 在原始数据上训练的**通用模型**。适合**研究、实验或微调**，**通常不直接面向终端用户使用** |
| **Instruction** | 经过微调以**遵循指令或处理问答** |
| **Chat** | 为**交互式对话**定制（类似 ChatGPT） |
| **Code** | 用于**生成、解释或调试代码** |
| **Domain-Specific** | 为**特定行业或业务需求**设计 |

**表 E.2 标准 benchmark 表现（p487，与表 C.2 同源）**

| Model | IfEval | BBH | MATH-L5 | GPQA | MuSR | MMLU-PRO |
|---|---|---|---|---|---|---|
| DeepSeek-V3 | 86.10 | N/A | N/A | 59.10 | N/A | 75.90 |
| Qwen2.5-72B-Instruct | 86.38 | 61.87 | 1.21 | 16.67 | 11.74 | 51.40 |
| Qwen2.5-Coder-32B | 43.63 | 48.51 | 30.59 | 12.86 | 15.87 | 47.81 |
| Qwen2.5-Math-7B | 24.60 | 22.01 | 30.51 | 5.82 | 5.00 | 19.09 |
| Llama-3.3-70B-Instruct | 89.98 | 56.56 | 0.23 | 11.51 | 15.57 | 48.13 |
| Mixtral-8x22B-Instruct-v0.1 | 71.84 | 44.11 | 18.73 | 16.44 | 13.49 | 38.70 |
| Mistral-7B-v0.3 | 22.66 | 23.95 | 3.02 | 5.59 | 8.36 | 21.70 |
| Gemma-2-27b-it | 79.78 | 49.27 | 0.76 | 16.67 | 9.11 | 38.35 |
| Falcon3-10B-Base | 36.48 | 41.38 | 24.77 | 12.75 | 14.17 | 36.00 |
| Phi-3.5-MoE-instruct | 69.25 | 48.77 | 22.66 | 14.09 | 17.33 | 40.64 |

> [!note] 怎么读这两张表（p487，原文结论）
> **同一家族的模型会因用例不同而在适配度上差异很大。**
> - 需要**基于指令的 chatbot** LLM → 找 **IFEval 分数高**的；**Qwen2.5-72B-Instruct 的 IFEval 达 86.38，是强选项**。
> - 专注**解数学题** → **Qwen2.5-Math-7B 可能更好**，因为 **MATH 分数 30.51 高**，且**规模更小的优势**。

> [!warning] 原文瑕疵（数据不一致）
> 表 C.2（p475）中 **Llama-3.3-70B-Instruct 的 GPQA 为 10.51**，而表 E.2（p487）中同一模型同一指标为 **11.51**；表 C.2 中 **Qwen2.5-Math-7B 的 MMLU-PRO 为 19.09**，表 E.2 一致。另表 E.1 中 **Phi-3.5-MoE-instruct 标为 41.9B**，而正文 C.1.11 未给出该数值。**均为 MEAP 稿件遗留差异，如实标注。**

#### E.3 Considerations on running open-source LLMs locally（p488）

> [!note] 两个前提（p488）
> 1. **LLM 有两个主要阶段：训练与推理。**训练阶段模型从训练集学习模式、调整权重（参数）；**这些权重随后在推理阶段用于做预测或响应新输入。**开源 LLM 权重通常**容易获取**（Hugging Face，或 LM Studio、Ollama 等工具）。**本地跑推理阶段需要合适的硬件。**
> 2. **一个重要考量是本地 LLM 是否提供 OpenAI 兼容 API（如 REST API）。**在 **PoC 阶段用 OpenAI、之后再切到开源 LLM**，可以**降低成本或解决隐私顾虑**。**若推理引擎支持 OpenAI 兼容 API，你可以无缝切换到生产，无需重写或重测代码。**

##### E.3.1 Limitations of consumer hardware（p488）

- **在生产中托管大型 LLM 需要强力硬件**。例如 **Llama-70B 以单精度（float16）加载时需要 140GB 的 RAM 与磁盘空间**。**高端 GPU（如 NVIDIA A100，售价 1 万美元或更高）对高效推理是必需的**。云方案可用**但昂贵——A100 租用约 1.5 美元/小时**。
- **但本地实验而言，消费级硬件仍可行。** **量化（quantization）与专用推理引擎**降低了硬件负担，使 LLM 能跑在**只有 16GB 或 32GB RAM、且没有专用 GPU** 的笔记本或台式机上。

##### E.3.2 Quantization（p488）

> **量化通过降低权重的精度来减小 LLM 体积，以部分准确度换取更快、更高效的推理。**
> - 大型模型通常使用 **16 位或 32 位浮点精度（每个参数 2–4 字节）**。
> - 量化把它压缩到 **4 位整数精度（每个参数 0.5 字节）**。
> - 例子：**LLAMA-2-7B 原本 16 位精度下为 13.5GB，4 位量化后可降至 3.9GB**，从而能在普通笔记本上运行。

**常见量化技术（p488-489）：**

| 技术 | 说明 |
|---|---|
| **PTQ**（Post-Training Quantization） | **训练之后施加**；更简单，**但可能降低准确度** |
| **QAT**（Quantization-Aware Training） | **集成到训练过程中**以获得更好准确度，**但更复杂** |
| **GPTQ** | 把 GPT 与 PTQ 技术结合 |
| **NF4** | 使用 **4-bit Normal Float** 精度，**通常优于标准的 4 位整数量化** |
| **GGML / GGUF** | **Georgi Gerganov** 的工具，用于在 **CPU** 上跑模型；**GGUF 是增强版，支持更广泛的开源模型** |

- 一些量化工具（如 **Tim Dettmers 的 bitsandbytes**）可通过 **`pip install`** 获得，并在 Hugging Face 上有良好文档。
- **量化模型可在 Hugging Face 上搜 "GGML" 或 "GGUF" 找到，或直接通过 Ollama、LM Studio 等推理引擎获取。**

> [!tip] p489 TIP（延展阅读）
> **"What are Quantized LLMs"** by Miguel Carreira Neves（<https://www.tensorops.ai/post/>）
> **"How is llama.cpp possible?"** by Finbarr Timbers（<https://finbarr.ca/how-is-llama-cpp-possible>）

##### E.3.3 OpenAI REST API compatibility（p489）

- 许多推理引擎**内置 HTTP server**，通过**与 OpenAI REST API 兼容的端点**接受请求。这种兼容性让你可以**立即配合标准 OpenAI 库使用**，简化引擎代码库并支持快速采用。
- **对用户的收益**：**相比学习专有 API，学习成本最低**，且**能无缝替换引擎**。有了这种标准化，你可以**用同一套客户端代码高效测试多个引擎**，或**换成更契合需求的引擎**。

**DIRECT CURL INVOCATION（p489-490，对 OpenAI 公共服务）**

```bash
$ curl https://api.openai.com/v1/chat/completions   \
  -H "Content-Type: application/json"                \
  -H "Authorization: Bearer YOUR-OPENAI-KEY"         \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      { "role": "system", "content": "You are an helpful AI assistant." },
      { "role": "user", "content": "How many Greek temples are in Paestum?" }
    ],
    "temperature": 0.7
  }'
```

响应（p491-492）关键字段：

```json
{
  "id": "chatcmpl-AjANT94Lel2oZIOz8kmF0PKWfRuGa",
  "object": "chat.completion",
  "created": 1735328015,
  "model": "gpt-4o-mini-2024-07-18",
  "choices": [
    {"index": 0,
     "message": {"role": "assistant",
                 "content": "Paestum, an ancient Greek city located in southern Italy, is known for its well-preserved Greek temples. There are three major temples in Paestum:\n\n1. **Temple of Hera (Basilica)** ... 2. **Temple of Neptune (or Poseidon)** ... 3. **Temple of Ceres** ...",
                 "refusal": null},
     "logprobs": null,
     "finish_reason": "stop"}
  ],
  "usage": {
    "prompt_tokens": 28,
    "completion_tokens": 163,
    "total_tokens": 191,
    "prompt_tokens_details": {"cached_tokens": 0, "audio_tokens": 0},
    "completion_tokens_details": {"reasoning_tokens": 0, "audio_tokens": 0,
                                  "accepted_prediction_tokens": 0,
                                  "rejected_prediction_tokens": 0}
  },
  "system_fingerprint": "fp_0aa8d3e20b"
}
```

**改为调用本地开源 LLM（p492）：**

```bash
curl https://localhost:8000/v1/chat/completions
  -H "Content-Type: application/json"
  -d '{
    "model": "mistralai/Mistral-7B-v0.3",
    "messages": [
      { "role": "system", "content": "You are an helpful AI assistant." },
      { "role": "user", "content": "How many Greek temples are in Paestum?" }
    ],
    "temperature": 0.7
  }'
```

> [!note] p492 NOTE（两个必须改的地方）
> **本地推理引擎不需要在请求头里带 OpenAI key**（示例中已省略）。但你需要根据所用引擎与 LLM 调整 **`curl` 请求中的两个关键细节**：
> 1. **Port Number（端口号）**：每个推理引擎的本地 HTTP server 都有**默认端口，往往不是 8000**。查引擎文档并按需更新。
> 2. **Model Name（模型名）**：推理引擎**对模型有各自的命名约定**。有些遵循 Hugging Face 约定（如 `'mistralai/Mistral-7B-v0.3'`），有些不是。查文档以确保提供正确的模型名。

**PYTHON OPENAI LIBRARY（p493）**

**Listing E.1 调用 OpenAI completions 端点（p493）**

```python
import getpass
from openai import OpenAI
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
client = OpenAI(
    api_key = OPENAI_API_KEY
)
completion = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        { "role": "system",
          "content": "You are a helpful AI assistant." },
        { "role": "user",
          "content": "How many Greek temples are there in Paestum?" }
    ],
    temperature=0.7
)
print(completion.choices[0].message.content)
# Paestum, an ancient Greek city located in present-day Italy, is renowned
# for its well-preserved Greek temples. There are three major temples in Paestum [...]
```

**改为本地（注意实例化 OpenAI client 时多了 `base_url` 参数，p494）：**

```python
#A Run this code after starting up a local inference engine (like Ollama or LM Studio) on port 8080
from openai import OpenAI
port_number = '8080'  #A
client = OpenAI(
    base_url=f'http://localhost:{port_number}/v1',
    api_key = "NO_KEY_NEEDED"
)
completion = client.chat.completions.create(
    model="mistral",
    messages=[
        { "role": "system",
          "content": "You are a helpful AI assistant." },
        { "role": "user", "content":
          "How many Greek temples are there in Paestum?" }
    ],
    temperature=0.7
)
print(completion.choices[0].message.content)
```

**LANGCHAIN'S OPENAI WRAPPER（p494）**：只需更新 base URL 把 LangChain 的 OpenAI wrapper 指向本地推理引擎：

```python
from langchain_openai import ChatOpenAI
port_number = '8080'
llm = ChatOpenAI(openai_api_base=f'http://localhost:{port_number}/v1')
response = llm.invoke("How many Greek temples are there in Paestum?")
print(response.content)
```

> [!warning] 原文瑕疵
> 上面两段本地示例中，`model` 分别写的是 **`"mistral"`**（OpenAI 库版）与**未指定**（LangChain 版）。**若引擎遵循 HF 命名约定，应当是 `'mistralai/Mistral-7B-v0.3'` 之类**——这正是 NOTE 里强调"必须按引擎约定改模型名"的原因。
> 另外 p494 NOTE 提到 "**if using LM studio, use port 8080**"，而 **Ollama 的默认端口是 11434**（见 E.4.2）——**不要把两者弄混**。

#### E.4 Local inference engines（p495）

- **在消费级硬件上跑开源 LLM，最实用的方式是用推理引擎**。这些引擎**托管本地模型并处理来自客户端应用的请求**，通常通过**针对 Python、JavaScript、Java、C++、Go、Rust 等语言的原生绑定**。
- **许多推理引擎还内置本地 HTTP server，提供 OpenAI REST API 兼容端点**，让你**无需大改就能使用熟悉的 OpenAI 库或 LangChain 等框架**。这种灵活性让你**在本地开源 LLM 与 OpenAI 公共服务之间切换的成本极低**。

> [!info] 建议复习原书图表：第 496 页 - 图 E-1
> **核心结论：推理引擎的"血缘"——`llama.cpp` 与 `vLLM` 是许多推理引擎的基础后端；`Ollama`、`llamafile`、`LocalAI` 等更高层工具，以及 `GPT4All` 与 `LM Studio` 这些面向用户的引擎，都构建在 `llama.cpp` 之上；而 `vLLM` 独立运作，`LocalAI` 是目前唯一构建于其上的工具。**

##### E.4.1 Llama.cpp（p495）

- **llama.cpp 是最早一批为在消费级硬件上高效运行开源模型而设计的引擎之一**。最初为支持 **LLaMA** 模型、在 **Apple silicon GPU** 上使用 **4 位整数量化**而开发，后来扩展到 **Linux、Windows（x86 处理器），甚至 Raspberry Pi**。
- 现在支持多种量化模型，包括 **Mistral、Gemma、Phi、Falcon**；支持 **2 位到 8 位整数量化**；提供 **Python、Java、C#、Go、Scala、Ruby** 的绑定。

**SETTING UP LLAMA.CPP（三步，p496）：**
1. **Build the Executable**：从 GitHub 下载源码并用你偏好的策略构建（**make、CMake、Zig 或 gmake**）。高级构建选项包括 **Metal、MPI、BLAS** 以提升性能。
2. **Prepare the Model Weights**：从 Hugging Face 获取模型的量化版本（如 **`Mistral-7B-Instruct-v0.2-GGUF`**），或按 GitHub 说明自行生成。**确保模型能装进你系统的磁盘与 RAM 容量。**
3. **Run Inference**：执行推理命令，指向量化模型文件：

```bash
./main -m ./models/mistral-7b-instruct-v0.2.Q2_K.gguf
  -p "How many Greek temples are there in Paestum?" -n 512
```

**PYTHON BINDINGS（p497）**

```bash
pip install llama-cpp-python
```
> 该命令**不仅下载库，还会尝试用 CMake 与系统 C 编译器从源码构建 llama.cpp**。要 GPU 支持需遵循额外说明与配置。

**Listing E.2 对本地量化的 Mistral-7B-Instruct 实例执行 prompt（p498）**

```python
#A Prompt
#B Generate up to 32 tokens, set to None to generate up to the end of the context window
#C Stop generating just before the model would generate a new question
#D Echo the prompt back in the output
### Adapted from official documentation at
### https://github.com/abetlen/llama-cpp-python
from llama_cpp import Llama
llm = Llama(
    model_path="./models/mistral-7b-instruct-v0.2.Q2_K.gguf"
)
output = llm(
    """Q: What are the planets
    in the solar system? A: """,  #A
    max_tokens=32,  #B
    stop=["Q:", "\n"],  #C
    echo=True  #D
)
print(output)
# {
#   "id": "cmpl-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
#   "object": "text_completion",
#   "created": 1679561337,
#   "model": "./models/mistral-7b-instruct-v0.2.Q2_K.gguf",
#   "choices": [
#     {"text": "Q: Name the planets in the solar system? A: Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune and Pluto.",
#      "index": 0, "logprobs": None, "finish_reason": "stop"}
#   ],
#   "usage": {"prompt_tokens": 14, "completion_tokens": 28, "total_tokens": 42}
# }
```

> [!note] 输出里那个"错误"值得注意（p498）
> 模型回答里**包含了冥王星（Pluto）**——这是**小模型 + 激进量化（Q2_K）**容易产生的事实性错误的一个直观例子。**它同时也说明了"开源本地模型在准确性上可能需要权衡"**。

**LANGCHAIN INTEGRATION（p499）**

```python
from langchain_community.llms import LlamaCpp
llm = LlamaCpp(model_path="./models/llama-2-7b-chat.ggmlv3.q2_K.bin")
```

**OPENAI API COMPATIBLE ENDPOINTS（p499）**：llama.cpp 内置本地 HTTP server，提供 **OpenAI REST API 兼容端点**；用 §E.3.3 的 curl/Python 示例即可（**注意配好端口号与模型名**；原文此处写成 "section 11.3.3"，**应为 E.3.3**，属交叉引用错误）。

##### E.4.2 Ollama（p499）

- **Ollama 是开源 LLM 的托管环境**，支持 **Windows、macOS、Linux**。与 llama.cpp 不同，**Ollama 不需要你从源码构建可执行文件**——**安装包现成可用**。

**INTERACTIVE MODE（p499）**：从 <https://ollama.ai> 下载安装后启动 Ollama 客户端（Windows 从开始菜单启动），会打开一个终端（Windows 上是 PowerShell 窗口），可立即运行：

```bash
ollama run mistral
```
> 该命令**从远程 Ollama 库下载所选模型（此处为 Mistral）的量化版本**，终端会显示下载进度（图 E.2）。

之后即可直接发 prompt（**注意响应可能较慢**）：

```text
>>> How many Greek temples are in Paestum?
There are three Greek temples in Paestum, which is a town on the coast of
southern Italy. The three temples are:
1. Temple of Hera I (also known as the Basilica) ... around 550 BC ...
2. Temple of Neptune ... also built around 550 BC ... dedicated to Poseidon ...
3. Temple of Athena ... built around 460 BC ... incomplete due to earthquake damage.
All three temples are well-preserved and are a popular tourist destination.
They are also a UNESCO World Heritage Site.
```

- Ollama 原生支持多种流行开源 LLM，包括 **Llama、Phi、Gemma**；可在库页面 <https://ollama.com/library> 浏览。要运行来自其他源（如 Hugging Face）的 **GGUF 模型**，把模型复制到本地文件夹并按 Ollama 文档导入。

**SERVER MODE（p501）**：服务器运行后，会在 **端口 11434** 暴露 REST API。

> [!warning] 关键差异（p501 NOTE，务必记住）
> **Ollama 的 REST API 端点是专有的，与 OpenAI 的规范不兼容。** 前面章节的代码示例**不能直接使用**。

**用 curl 调 Ollama 的 `/api/generate`（p501）：**

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "mistral",
  "prompt":"How many Greek temples are in Paestum?"
}'
```
**默认输出是逐词流式**——每个词一个独立 JSON 对象：

```json
{"model": "mistral", "created_at": "2024-12-28T11:52:26.1375731Z", "response": " There", "done": false}
{"model": "mistral", "created_at": "2024-12-28T11:52:26.5276658Z", "response": " are", "done": false}
{"model": "mistral", "created_at": "2024-12-28T11:52:26.9259504Z", "response": " three", "done": false}
…
```

**若想等完整响应，必须把 `"stream"` 属性设为 false（p502）：**

```json
{"model": "mistral", "created_at": "2024-12-28T13:07:03.1862002Z",
 "response": " There are three Doric temples in Paestum, located in the modern region of Campania, Southern Italy. ... The three temples are:\n\n1. Temple of Hera I (Basilica Paestana or Temple A)\n2. Temple of Neptune (Temple B)\n3. Temple of Ceres (Temple C)",
 "done": true, "done_reason": "stop",
 "context": [3, 29473, …, 1102, 29499],
 "total_duration": 40777816100, "load_duration": 13459239600,
 "prompt_eval_count": 16, "prompt_eval_duration": 1454000000,
 "eval_count": 123, "eval_duration": 25791000000}
```

**`/api/chat` 端点（payload 格式与 OpenAI 对应请求结构兼容，p502-503）：**

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "mistral",
  "messages": [
    { "role": "system", "content": "You are a helpful AI assistant" },
    { "role": "user", "content": "How many Greek temples are in Paestum?" }
  ],
  "temperature":0.7
}'
```

**NATIVE PYTHON LIBRARY（p503）**

```bash
pip install ollama
```

```python
import ollama
response = ollama.chat(model='mistral', messages=[
    { "role": "system", "content": "You are an helpful AI assistant" },
    { "role": "user", "content": "How many Greek temples are in Paestum?" }
])
print(response['message']['content'])

ollama.generate(model='mistral',
                prompt='How many Greek temples are in Paestum?')
```

```python
# 自定义 host 或 timeout
from ollama import Client
client = Client(host='http://mylocalserver:8000')
response = client.chat(model='mistral', messages=[...])

# 异步执行
import asyncio
from ollama import AsyncClient
async def chat():
    message = {'role': 'user',
               'content': 'How many Greek temples are in Paestum?'}
    response = await AsyncClient().chat(model='mistral', messages=[message])
    print(response['message']['content'])
asyncio.run(chat())
```
> 要启用流式响应，在 chat 或 generate 调用里设 **`stream=True`**。

**LANGCHAIN INTEGRATION（p504）**

```python
from langchain_community.llms import Ollama
ollama = Ollama(model='mistral')
query = 'How many Greek temples are in Paestum?'
response  = llm.invoke(query)
print(response)
for chunks in llm.stream(query):
    print(chunks)
```

> [!warning] 原文瑕疵
> 这段 LangChain 示例里实例化的是 **`ollama = Ollama(model='mistral')`**，但下面调用的却是 **`llm.invoke(query)` / `llm.stream(query)`**——**变量名不一致**（`ollama` vs `llm`）。照抄会报 `NameError`。

> [!note] 定位（p505）
> **Ollama 旨在帮你本地探索开源模型。**如果你打算**在 Linux 系统上超越 PoC，用强大的 GPU 硬件（可能在云上）跑非量化 LLM 构建生产级方案**，应当考虑 **vLLM**。

##### E.4.3 vLLM（p505）

- **vLLM 是高性能的 Python LLM 推理库**，构建在 **C++ 核心与 CUDA 二进制**之上。**面向 Linux 系统与高端 GPU**，包括 **V100、T4、RTX20xx、A100、L4、H100**。
- **高级性能特性（据官方页 <https://docs.vllm.ai>，p505）：**
  - **High-Throughput Serving**：SOTA 推理速度。
  - **PagedAttention**：对 attention 的 key/value 数据做高效内存管理。
  - **Continuous Batching**：动态批处理 incoming 请求以提升效率。
  - **CUDA/HIP Graph Execution**：加速模型执行。
  - **Quantization Support**：包括 **GPTQ、AWQ、SqueezeLLM** 方法。
- **设计与易用性特性：HuggingFace Integration、Advanced Decoding Algorithms（并行采样、beam search 等）、Tensor Parallelism（跨多 GPU 分布式推理）、Streaming Outputs、OpenAI-Compatible API、GPU Support（NVIDIA 与 AMD 均可）。**
- 支持架构包括 **BLOOM、Falcon、GPT-J、GPT-NeoX、Vicuna、LLaMA、Mistral**。**虽能处理量化模型，但 vLLM 针对更大的模型版本优化**，如 **LLaMA-2-70B-hf 与 Falcon-180B**。

**INSTALLATION（p505）**：需要 **Linux + 推荐的高端 GPU 之一**，最好用 venv 建专用虚拟环境：

```bash
pip install vllm
```

**Server mode（p506）**：在单独终端启动本地 OpenAI 兼容 HTTP server：

```bash
$ python -m vllm.entrypoints.openai.api_server
  --model mistralai/Mistral-7B-v0.1
```
> 这会**从 Hugging Face 下载模型**（若尚未下载）并在**端口 8000** 启动 HTTP server，**暴露 OpenAI 兼容端点**。

**OFFLINE BATCHED INFERENCE（p506，vLLM 的独特能力）**

**Listing E.3 vLLM 离线批处理推理（p507）**

```python
#A Define prompts
#B Configure sampling parameters
#C Initialize the LLM
#D Generate responses
#E Print the outputs
from vllm import LLM, SamplingParams
prompts = [  #A
    "How many temples are there in Paestum?",
    "Who built the aqueduct in Segovia?",
    "Is LeBron James better than Michael Jordan?",
    "Summarize the Lord of The Rings in three sentences.",
]
sampling_params = SamplingParams(
    temperature=0.7, top_p=0.95)  #B
llm = LLM(model="mistralai/Mistral-7B-v0.1")  #C
outputs = llm.generate(prompts, sampling_params)  #D
for output in outputs:  #E
    prompt = output.prompt
    llm_response = output.outputs[0].text
    print(f"Prompt: {prompt!r}, LLM response: {llm_response!r}")
```

##### E.4.4 llamafile（p507）

- **llamafile 是最简单的本地跑 LLM 的方式之一**。据其 GitHub 描述，llamafile 让你**"用一个文件分发并运行一个 LLM"**。
- 该可执行文件把 **GGUF 格式的 LLM 量化权重**与 **llama.cpp 的 C++ 可执行文件**打包在一起，使用 **Cosmopolitan-Libc** 打包。Cosmopolitan-Libc 被描述为"**让 C 成为 build-once, run-anywhere 语言**"，使 llamafile 能在 **macOS、Linux、Windows（带 .exe 扩展名）上运行而无需任何安装**。
- GitHub 页面提供多种预构建 LLM，包括 **LLaMA、Gemma、Phi** 的近期版本。

**SERVER MODE（p508，四步）：**
1. **下载 llamafile**，例如 **`mistral-7b-instruct-v0.2.Q5_K_M.llamafile`**（<https://github.com/Mozilla-Ocho/llamafile>）。
2. **把文件放到某个目录**。
3. **设置权限**：
   - macOS / Linux：`chmod +x mistral-7b-instruct-v0.2.Q5_K_M.llamafile`
   - Windows：**重命名加上 `.exe` 扩展名** → `mistral-7b-instruct-v0.2.Q5_K_M.llamafile.exe`
4. **运行文件**（Windows 示例）：

```bat
c:\temp>mistral-7b-instruct-v0.2.Q5_K_M.llamafile.exe -ngl 9999
```
> llamafile 会在 **<http://127.0.0.1:8080>** 启动 web server，并**打开浏览器指向同一地址的聊天 Web 界面**（图 E.3）。

**OPENAI API COMPATIBLE ENDPOINTS（p509）**：该 web server 还包含 **OpenAI API 兼容的 `/chat/completions` 端点**；用 §E.3.3 的 curl/Python/LangChain 示例，**端口设为 8080**。

> [!tip] p509 TIP
> llamafile 是 **Justine Tunney 与 Mozilla 合作的项目**。另见 Justine 的博客 **"Bash One-Liners for LLMs"**（<https://justine.lol/oneliners/>）。

##### E.4.5 LM Studio（p509）

- **LM Studio 是面向用户的本地推理引擎，是 GPT4All 的直接竞争者**。可从 <https://lmstudio.ai> 下载 macOS/Windows/Linux 可执行文件。
- 启动后提供**无缝的搜索、选择与下载 GGUF 模型**的体验（得益于与 Hugging Face 的集成）。

**模型搜索界面（图 E.4，p510）三步**：① 在搜索框输入模型名（如 Mistral）；② 在左侧面板选择一个模型变体；③ 在右侧面板点击 **Download** 下载某个具体的量化版本（**书中选的是 2-bit 量化，保真度很低**）。
下载后**既可通过 chat 屏直接对话，也可激活后端 server 做编程式交互**。

**CHAT SCREEN（p510-511）**：打开左侧栏的 Chat 菜单 → 从顶部下拉框选已下载的模型 → 在底部文本框输入 prompt。**响应时间取决于模型、量化级别与你的硬件，通常要等几秒。**

**SERVER MODE（p511-512，三步）：**
1. 点左侧栏的 **Server 图标**。
2. 设置期望的端口号（如 **8080**）。
3. 点 **Start Server** 按钮（图 E.7）。

**日志示例（p513）：**

```text
[2024-12-30 13:42:41.709] [INFO] [LM STUDIO SERVER] Verbose server logs are ENABLED
[2024-12-30 13:42:41.721] [INFO] [LM STUDIO SERVER] Success! HTTP server listening on port 8080
[2024-12-30 13:42:41.721] [INFO] [LM STUDIO SERVER] Supported endpoints:
[2024-12-30 13:42:41.721] [INFO] [LM STUDIO SERVER] ->    GET  http://localhost:8080/v1/models
[2024-12-30 13:42:41.722] [INFO] [LM STUDIO SERVER] ->    POST http://localhost:8080/v1/chat/completions
[2024-12-30 13:42:41.722] [INFO] [LM STUDIO SERVER] ->    POST http://localhost:8080/v1/completions
[2024-12-30 13:42:41.722] [INFO] [LM STUDIO SERVER] ->    POST http://localhost:8080/v1/embeddings     <------------ NEW!
[2024-12-30 13:42:41.723] [INFO] [LM STUDIO SERVER] Model loaded: TheBloke/Mistral-7B-v0.1-GGUF/mistral-7b-v0.1.Q2_K.gguf
[2024-12-30 13:42:41.723] [INFO] [LM STUDIO SERVER] Logs are saved into C:\tmp\lmstudio-server-log.txt
```

> [!tip] 注意 `/v1/embeddings` 那个 "NEW!"
> LM Studio 的 server **除了 chat/completions，也暴露 `/v1/embeddings`**——这意味着**本地 embedding 也能走 OpenAI 兼容接口**，对本地 [[RAG]] 很有用。

**测试（p513-514）**：可复制左侧面板给的示例 curl 请求粘到终端（**Windows 上用 Git Bash 更便于处理转义**），或用 Postman 请求指定 URL。LM Studio 的日志面板会实时显示活动：

```text
[2024-12-30 13:46:12.782] [INFO] Received POST request to /v1/chat/completions with body: {
  "model": "TheBloke/Mistral-7B-v0.1-GGUF",
  "messages": [
    {"role": "system", "content": "Always answer in rhymes."},
    {"role": "user", "content": "Introduce yourself."}
  ],
  "temperature": 0.7, "max_tokens": -1, "stream": true
}
[2024-12-30 13:46:12.783] [INFO] [LM STUDIO SERVER] Context Overflow Policy is: Rolling Window
[2024-12-30 13:46:12.783] [INFO] [LM STUDIO SERVER] Streaming response...
[2024-12-30 13:46:20.630] [INFO] [LM STUDIO SERVER] First token generated. Continuing to stream response..
[2024-12-30 13:46:52.409] [INFO] Finished streaming response
```

##### E.4.6 LocalAI（p514）

- **LocalAI 是一个免费的推理引擎**，旨在**在消费级硬件（包括纯 CPU 或低端 GPU 的系统）上运行 OpenAI REST API 兼容的 LLM**。
- 支持多种量化的开源 LLM，**也能处理 audio-to-text、text-to-audio 与多模态模型**（本附录聚焦其文本 LLM 能力）。
- **用 Go 编写**，是一个**更高层的推理引擎，把 OpenAI 风格的 REST API 调用路由到 llama.cpp 或 vLLM 等后端引擎**（图 E.8）。

**SERVER MODE（p515）**：主要分发方式是**容器镜像**，可用 **Docker、Podman 或 Kubernetes** 部署。**热门模型在启动容器时自动下载。**

```bash
# CPU 上跑 Mistral-OpenOrca
docker run -ti -p 8080:8080 localai/localai:v2.7.0-ffmpeg-core mistral-openorca

# 有 CUDA-12 GPU 时用 -gpu 相关镜像
docker run -ti -p 8080:8080 --gpus all localai/localai:v2.7.0-cublas-cuda12-core mistral-openorca

# 使用本地 GGUF 自定义量化模型
docker run -p 8080:8080 -v $PWD/local_models:/local_models -ti --rm localai/localai:v2.7.0-ffmpeg-core --models-path /local_models --context-size 700 --threads 4
```
> CPU、CUDA-11、CUDA-12 的容器镜像在 **Docker Hub 与 Quay.io** 上提供；文档 <https://localai.io/getting-started/> 给出每种模型与硬件配置的 Docker 命令。

**OPENAI REST API COMPATIBLE ENDPOINTS（p516）**：用 Docker 启动模型后，LocalAI 在**端口 8080** 启动带 OpenAI 兼容端点的 HTTP server。**端口设为 8080** 并在 LocalAI 文档中核对模型名。
> [!warning] 原文交叉引用错误：此处写 "refer to **section 10.3.3**"，实际应为 **E.3.3**（§10.3.3 是"从自然语言生成 SQL 查询"，与本处无关）。同样的错误在 E.4.7 的 GPT4All 一节再次出现。

##### E.4.7 GPT4All（p516）

- **GPT4All 是构建在 llama.cpp 之上的推理引擎**，允许在消费级硬件（**CPU 与低端 GPU**）上运行 **GGUF 量化的 LLM**。它**在 llamafile 基础上改进，提供了更友好的图形界面**，让非技术用户也能使用。
- Windows/macOS/Ubuntu Linux 安装包见 <https://gpt4all.io>。安装后是一个桌面客户端（图 E.9），**可下载模型、与之对话，还能上传你的文档以启用开箱即用的 RAG 问答**。

**五个组成部分（p516-517）：**
1. **Backend Inference Engine**：基于 llama.cpp，支持 **GGUF 量化模型（通常小于 8GB）**，架构包括 **Falcon、LLAMA、MPT、GPT-J、Mistral**。
2. **Language-Specific Bindings**：**C++、Python、Go、NodeJS** 等高级 API 库。
3. **Local Web Server**：桌面应用可启动本地 web server，**通过 OpenAI 兼容 REST API 端点暴露 chat completions**。
4. **Desktop GUI**：图形客户端；模型可从下拉框选择，或从 GPT4All 主页的 Model Explorer、Hugging Face 添加。
5. **LocalDocs Plugin（可选）**：**允许导入含数据或非结构化文本的文件并与之对话**；**使用 SBERT 与嵌入式向量数据库实现本地 RAG 架构**，**零代码实现基础问答**。

**SERVER MODE（p517）**：到 **GPT4All > Settings** 启用 web server 选项，端口为 **4891**。

**GPT4ALL PYTHON BINDINGS（p517）**

```bash
pip install gpt4all
```

```python
from gpt4all import GPT4All
model = GPT4All('mistral-7b-instruct-v0.1.Q4_0.gguf')
output = model.generate(
    'How many Greek temples are in Paestum?',
    max_tokens=10)
print(output)
```
> 实例化模型时，**GGUF 文件若本地不存在会自动下载到本地目录**。Python API **也支持流式响应**。

**LANGCHAIN GPT4ALL PYTHON LIBRARY（p518）**

> LangChain 与原生 GPT4All Python 绑定集成，**优势在于实现了标准 LangChain Python 接口（如 `Runnable`）**，使你**能构建基于 **LCEL** 的方案**（如前面章节所示）。

**Listing E.4 通过 LangChain 的 GPT4All wrapper 连接本地开源模型（p519）**

```python
#A Define the prompt template
#B Specify the path to the model
#C Chain the prompt with the model
#D Generate a response
from langchain_core.prompts import ChatPromptTemplate
from langchain_community.llms import GPT4All
prompt = ChatPromptTemplate.from_messages([  #A
    ("system", "You are a helpful AI assistant."),
    ("user", "{input}")
])
model_path = ('./models/mistral-7b-instruct-v0.1.Q4_0.gguf')  #B
llm = GPT4All(model=model_path)
chain = prompt | llm  #C
response = chain.invoke(  #D
    {"input": "How many Greek temples are there in Paestum?"})
print(response)
```

> [!note] p518 NOTE（运行前准备）
> 确保已把**你选的 GGUF 量化模型下载到指定本地目录**：打开 GPT4All 应用 → 左侧菜单 **Models** → **+ Add Model** → 搜索带 **`.gguf`** 扩展名的模型 → 点 **Download**。

##### E.4.8 Comparing local inference engines（p519）

**表 E.3 本地 LLM 推理引擎特性汇总（p520）**

| Inference engine | Backend engine | Installer available | Supported OS | OpenAI REST API compatibility | Native bindings | Desktop UI |
|---|---|---|---|---|---|---|
| **llama.cpp** | llama.cpp | **No（必须从源码构建）** | MacOS, Linux, Windows | Yes | Python, Java, C#, Go, Scala, Ruby, Rust, JavaScript, node.js | No |
| **Ollama** | llama.cpp | Yes | MacOS, Linux; Windows | Yes | Python, Javascript | No |
| **vLLM** | vLLM | Yes (pip) | **Linux** | Yes | Python | No |
| **llamafile** | llama.cpp | Yes | MacOS, Linux, Windows | Yes | N/A | No |
| **LocalAI** | Llama.cpp and vLLM | **Docker image** | 任何能跑 Docker 的硬件 | Yes | N/A | No |
| **GPT4All** | Llama.cpp | Yes | MacOS, Linux Ubuntu, Windows | Yes | Python | **Yes** |
| **LM Studio** | Llama.cpp | Yes | MacOS, Linux Ubuntu, Windows | Yes | Python | **Yes** |

> [!tip] 三点观察
> ① **只有 llama.cpp 没有现成安装器**（需 `make`/`CMake`/`Zig`/`gmake` 从源码构建）。
> ② **只有 vLLM 限定 Linux**（且面向高端 GPU）。
> ③ **只有 GPT4All 与 LM Studio 提供桌面 GUI**。
> ④ **所有引擎的 HTTP server 都 OpenAI REST API 兼容**，但**只有少数提供特定语言的专用绑定**。

##### E.4.9 Choosing a local inference engine（p520）

> [!note] 选型建议（p520-521，原文给出的一条进阶路径）
> - **如果你刚接触本地 LLM 推理引擎**：从最简单的选项开始，比如 **llamafile**——它提供了实验轻量模型的简易途径。
> - **熟悉之后**：考虑转向 **Ollama**，它**简化了更多模型的下载、配置与测试**。
> - **如果你偏好图形界面**：考虑升级到 **LM Studio 或 GPT4All**。
> - **生产级方案**：**vLLM 是强选择**。
> - **如果你需要对托管 LLM 的方方面面最大程度的控制**：考虑用 **llama.cpp**——它提供高级定制选项，但**需要对托管过程有更深的理解**。

#### E.5 Inference via the HuggingFace Transformers library（p521）

- 要**完全掌控模型架构并能修改它**，可以用 **Hugging Face Transformers 库**跑预训练模型。该库**不仅为实验与配置而设计，还支持微调模型**，让你能把改进分享给 Hugging Face 社区。
- 它构建在 **JAX、PyTorch、TensorFlow** 等深度学习框架之上，**允许你用一个框架训练、另一个框架推理**。

##### E.5.1 Hugging Face Transformers library（p521）

- 安装 `transformers` 前，先用 venv 建虚拟环境并安装 **Flax、PyTorch 或 TensorFlow** 中的一个或多个后端（后端安装因硬件而异，本书不覆盖）。

```bash
pip install transformers
```

**Listing E.5 通过 Hugging Face transformers 库执行推理（p522）**

```python
#A Specify the model ID
#B Load the tokenizer and model
#C Define input text and tokenize
#D Generate output
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
model_id = "mistralai/Mixtral-8x7B-Instruct-v0.1"  #A
tokenizer = AutoTokenizer.from_pretrained(model_id)  #B
model = AutoModelForCausalLM.from_pretrained(model_id, load_in_4bit=True)
text = "Hello my name is"
inputs = tokenizer(text, return_tensors="pt").to(0)  #C
outputs = model.generate(**inputs,
                         max_new_tokens=20)  #D
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

> [!warning] 权衡（p522，原文明确）
> **使用 Transformers 库时，你必须显式处理分词（tokenization）。**这种方式**提供了显著的灵活性，但要求对 transformer 架构有更深的理解**，因此**更适合高级用例、研究与实验**。

##### E.5.2 LangChain’s HuggingFace Pipeline（p522）

**Listing E.6 通过 LangChain 使用 HuggingFace transformers（p523）**

```python
#A Define the model ID
#B Load the tokenizer and model
#C Create the Hugging Face pipeline
#D Define a prompt template
#E Create the LangChain pipeline
#F Generate a response
from langchain_community.llms.huggingface_pipeline import HuggingFacePipeline
from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline
from langchain.prompts import PromptTemplate
model_id = "mistralai/Mixtral-8x7B-Instruct-v0.1"  #A
tokenizer = AutoTokenizer.from_pretrained(model_id)  #B
model = AutoModelForCausalLM.from_pretrained(model_id)
pipe = pipeline("text-generation",
                model=model,
                tokenizer=tokenizer,
                max_new_tokens=50)  #C
hf_pipeline = HuggingFacePipeline(pipeline=pipe)
prompt_template = """Question: {question}
Answer: Let's think step by step."""  #D
prompt = PromptTemplate.from_template(prompt_template)
llm_chain = prompt | hf  #E
question = "How many Greek temples are there in Paestum?"
print(llm_chain.invoke({"question": question}))  #F
```

> [!warning] 原文 bug
> Listing E.6 中 `#E` 行写的是 **`llm_chain = prompt | hf`**，但前面创建的变量名是 **`hf_pipeline`**——**`hf` 未定义**。照抄会报 `NameError`，应为 `prompt | hf_pipeline`。

#### E.6 Building a local summarization engine（p524）

- 目标：回顾**第 4 章的研究摘要引擎**，把**原本基于 OpenAI 的方案与本地开源 LLM 做对比**。
- 做法：**复制 VS Code 项目文件夹 `ch04` 并重命名为 `apE`**，这样可以**并排测试两个版本**，更容易评估准确度与性能。

> [!note] 预期（p524）
> **用本地 LLM 处理会显著慢于 OpenAI 的 API。**但这个练习会**提供关于硬件如何影响推理速度的宝贵洞察**，也会让你**获得判断是否、以及如何用本地开源 LLM 落地项目的实操经验**。

##### E.6.1 Choosing the inference engine（p524）

- 先决定用哪个推理引擎。**GPT4All 与 LM Studio 对用户友好，适合只有基础 LLM 经验的人。**
- **为把代码改动降到最小，不要用 GPT4All 提供的原生 Python 绑定去重写应用**；而应当**使用 GPT4All 与 LM Studio 都提供的 OpenAI 兼容 REST API 端点**。
- **两者都能满足"易用"与"OpenAI 兼容"的要求，选哪个是偏好问题。本例作者选用 LM Studio。**

##### E.6.2 Starting up the OpenAI compatible server（p524）

打开 **Server 菜单**，选一个端口（如 **8080**），启动 server。LM Studio 随即接受 OpenAI 兼容请求。

##### E.6.3 Modifying the original solution（p524）

由于请求会走 OpenAI 兼容端点，你**只需在 `llm_models.py` 文件里做一个小改动**。

**Listing E.7 原始 `llm_models.py`（p524）**

```python
from langchain.llms.openai import OpenAI
openai_api_key = 'YOUR_OPENAI_API_KEY'
def get_llm():
    return OpenAI(openai_api_key=openai_api_key, model="gpt-4o-mini")
```

**Listing E.8 改用本地开源 LLM 的 `llm_models.py`（p525）**

```python
def get_llm():
    port_number = '8080'
    client = OpenAI(
        base_url=f'http://localhost:{port_number}/v1',
        api_key = 'NO-KEY-NEEDED',
        model='mistral'
    )
    return client
```

**Listing E.9 可配置的 `get_llm()`（p525）**

```python
def get_llm(is_llm_local=False):
    port_number = '8080'
    if is_llm_local:
        client = OpenAI(
            base_url=f'http://localhost:{port_number}/v1',
            api_key='NO-KEY-NEEDED',
            model='mistral'
        )
    else:
        client = OpenAI(openai_api_key=openai_api_key, model="gpt-4o-mini")
    return client
```

> [!tip] 关键洞察（p525）
> **这种方法避免了对代码其余部分的改动。**为获得灵活性，可以把 `get_llm()` 做成可配置的（Listing E.9），**允许你在 OpenAI 与本地 LLM 之间切换**。注意**某些推理引擎有固定的端口号或特定的模型命名约定**，这可能要求你**进一步泛化代码、使其更可配置**。

> [!warning] 原文瑕疵
> Listing E.7 用的是 **`from langchain.llms.openai import OpenAI`**，而 Listing E.8/E.9 用的是**同名但语义不同的 `client = OpenAI(...)`**（更像 OpenAI SDK 的用法）。**两处 `OpenAI` 的实际来源/参数并不一致**（`base_url` / `model` 是 OpenAI SDK 风格，`openai_api_key` 是 LangChain 风格），笔记如实标注这一不一致。

##### E.6.4 Running the summarization engine through the local LLM（p525）

执行 **`chain_try_5_1.py`** 测试摘要引擎。LM Studio 的 server 日志面板应会在处理请求时显示活动。**输出生成后（如前所述可能要花些时间），它应当与原本基于 OpenAI 的摘要结果高度接近。**

##### E.6.5 Comparison between OpenAI and local LLM（p526）

用本地 LLM 跑摘要引擎时，你会注意到两点：
1. **Accuracy**：**对这个用例（网页抓取 + 摘要）而言，输出是相似的**。
2. **Performance**：**本地 LLM 推理更慢，尤其在 CPU 上。没有 GPU 时，处理时间可能显著更长。**

> [!note] 结论（p526）
> 这说明**量化后的本地开源 LLM 用于开发是足够的，但可能无法满足生产要求**。可以考虑**把 LM Studio 部署到带 NVIDIA GPU 的硬件上**，或**使用 vLLM 这类更高级的推理引擎**——**vLLM 支持非量化模型与高端 GPU，能为高要求用例提供更好的性能**。

#### E.7 Summary（p527）

- **开源 LLM 提供潜在的成本节省、隐私控制与灵活性**，**社区驱动的创新确保其性能与可定制性可与专有模型竞争**。这些特性让开源 LLM 对**实验与生产**都是有吸引力的选项。
- **架构、训练数据与方法的透明度**使开源 LLM **可被验证、修改与定制**，以满足合规与信任需求。这种清晰性确保企业**在满足监管要求的同时为特定需求定制模型**。
- 开源 LLM **以更低的总拥有成本与微调能力赋能组织**，在**保持长期可负担性的同时实现量身定制的方案**——这一组合帮助企业**同时实现财务效率与功能可扩展性**。
- **对比表简化了对开源 LLM 的评估**，展示它们的**独特特性与最优使用场景**。**并排比较**能让你**快速识别最契合项目目标的模型**。
- **开源 LLM 权重借助易得的工具与现代技术（如量化）实现本地推理**，并**支持无缝的 OpenAI 兼容 API 集成**，从而实现**经济高效且私密的部署**。这些方法**让在消费级硬件上运行强大模型变得更加实际与可负担**。
- **进阶路径**：从**简单引擎如 llamafile** 开始（轻量模型）→ 转向 **Ollama 或 LM Studio** 等易用工具 → 需要高级、生产级定制时选 **llama.cpp 或 vLLM**。这一进程帮助你**通过简单界面建立信心，并随项目成长扩展能力**。
- **为 OpenAI 构建的应用可以通过兼容的 REST API 适配到开源 LLM**，从而**洞察硬件对推理速度与可行性的影响**。这种适配**实现了经济高效的实验，并凸显出可优化的方向**。

---

## 复习检查清单

> [!question] 全书自测（20 题，覆盖 Part 1–5 + 附录）
> 1. **LLM engine / chatbot / AI agent 三者的区别？** 为什么说 agent 的决策是"逐步展开、非预先编排"的？
> 2. **[[LangChain]] 的核心对象模型**有哪些组件（loaders / splitters / embedding models / retrievers / vector stores / prompts / LLM cache / LLM & ChatModel / output parser）？各自职责？
> 3. **LCEL 的 `|` 为什么能工作？** `RunnablePassthrough` / `RunnableLambda` / `RunnableParallel` / `.map()` 分别在什么场景下用？
> 4. **prompt 的结构化要素**有哪些（persona / context / instruction / input / steps / tone / output format / examples）？zero / one / two / few-shot 与 [[思维链|CoT]] / ToT / ThoT 的适用条件？
> 5. **第 3 章的三种摘要策略**（stuff / map-reduce / refine）各自的 token 消耗与适用场景？`TokenTextSplitter` 的参数？
> 6. **LangGraph 的四大核心组件**（StateGraph / state / nodes / edges）？`add_conditional_edges` + `set_entry_point` + `END` + `compile()` 的组合怎么搭一个循环？
> 7. **[[RAG]] 的两阶段**（ingestion/indexing 与 Q&A）分别做什么？[[向量数据库]]（Chroma）的 `add` / `query` / `PersistentClient` / `HttpClient` 怎么用？
> 8. **chunking / embedding 两大策略**下各有哪些具体手段？`ParentDocumentRetriever` 与 `MultiVectorRetriever` 的分工差异？
> 9. **五种问题转换技术**（rewrite / multi-query / step-back / HyDE / 单步与多步分解）各自的动机与 LCEL 骨架？
> 10. **dense vs sparse retrieval** 的索引期与查询期差异？self-querying 的执行顺序是什么？
> 11. **text-to-SQL** 的主要失效模式与对策？为什么 `create_sql_query_chain` 的输出不能直接 `db.run()`？
> 12. **语义 SQL** 怎么建（加向量列 → 算 embedding → 索引 → `<->` 排序）？PGVector 的距离运算符是什么？
> 13. **图数据库为什么"没有统一标准"？** LLM 让图库更好用的三个方面及各自推荐的模型档位？
> 14. **四种检索后处理技术**（相似度阈值 / 关键词 / 时间加权 / RRF）的原理与关键参数？**RRF 公式**是什么？书中实现的两个瑕疵？
> 15. **工具调用 协议**：function calling → tool calling 的演进？`@tool` 装饰器暴露了什么？谁真正负责执行工具？
> 16. **[[ReAct]] 的 Re 与 Act** 分别做什么？`tools_condition` 如何决定走 `tools` 还是 `END`？
> 17. **多工具 agent 的典型失败模式**（LLM 用内部知识而非工具）怎么修？`pre_model_hook` 与 `post_model_hook` 的差别？
> 18. **router vs supervisor**：为什么 router 是"单程票"、supervisor 是"往返票"？`Command(update=..., goto=...)` 的两层含义？
> 19. **[[MCP]]** 解决的核心痛点？host / client / server 的关系？远程与本地的传输方式？`MultiServerMCPClient` 怎么配置？
> 20. **生产化的两块基石**：checkpoint（thread / super-step / 四种 saver）与 guardrails（三类实现 × 四个插入点 × 两层防御）？**为什么 `use_responses_api=True` 必须同时开 `use_previous_response_id=True`？**

> [!tip] 复习顺序建议
> 时间紧就按 **Ch1（概念）→ Ch6–7（RAG 骨架）→ Ch8–10（高级 RAG）→ Ch11–12（agent 与多 agent）→ Ch13（[[MCP]]）→ Ch14（生产化）** 这条主线走，Ch2–5 与附录按需回查。

## 相关笔记

> [!info] 本笔记涉及的核心主题（可继续串联）
> - **框架与协议**：[[LangChain]]、**LangGraph**、**LCEL**、**LangSmith**、[[MCP]]
> - **模式与方法**：[[RAG]]、[[ReAct]]、[[工具调用]]、[[提示工程]]、[[思维链|CoT]]
> - **存储与检索**：[[向量数据库]]、[[嵌入]]、[[知识图谱]]、[[GraphRAG]]
> - **Agent 工程**：**多智能体系统**、**智能体记忆**、**Human-in-the-loop**

---
