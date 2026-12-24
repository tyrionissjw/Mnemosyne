---
title: "AI Agents and Applications: With LangChain, LangGraph, and MCP"
source: "AI Agents and Applications With LangChain, LangGraph, and MCP (Roberto Infante) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Roberto Infante"
tags:
  - AI
  - Agent
  - LangChain
  - LangGraph
  - MCP
  - RAG
  - 复习笔记
date: 2026-11-04
type: review-note
pages: 450
status: 精读完成
rating: 核心必复习
source_chars: 903171
---

# AI Agents and Applications: With LangChain, LangGraph, and MCP

> [!abstract] 全文主线
> 本书沿**五部分能力阶梯**展开，从"会写提示词"一路走到"能上生产的 Agent 系统"：
> 1. **提示词编程**（Part 1，Ch1–2）：[[大语言模型]]（LLM）应用全景 + 用 OpenAI API 与 [[LangChain]] 把 [[提示工程]] 自动化（PromptTemplate、one/two/few-shot、[[思维链]] CoT）。
> 2. **摘要引擎与 agentic 工作流**（Part 2，Ch3–5）：超上下文窗口的 MapReduce 摘要链 → 网络研究摘要引擎（LCEL 编排）→ 用 [[LangGraph]] 状态图重构为 AI agent。
> 3. **RAG 问答机器人**（Part 3，Ch6–7）：ChromaDB 从零手写 [[RAG]] → LangChain RAG 组件 + [[LangSmith]] 追踪。
> 4. **高级 RAG**（Part 4，Ch8–10）：高级索引（ParentDocumentRetriever / MultiVectorRetriever）、查询变换（Rewrite-Retrieve-Read、HyDE、step-back）、查询生成与路由（SQL/图数据库）、检索后处理（RRF）。
> 5. **工具型 Agent / 多智能体 / [[MCP]] / 生产化**（Part 5，Ch11–14）：LangGraph 工具型 Agent → 多智能体（router / Supervisor）→ 构建与消费 MCP server → 记忆（checkpoint）、护栏、human-in-the-loop。
> 附录 A–E：试用 LangChain、Jupyter 环境搭建、LLM 选型、Windows 装 SQLite、开源 LLM。
> 全书示例统一以**旅行行业**为背景域，默认用 OpenAI GPT-5 家族（以最便宜的 GPT-5-nano 为主，全书示例总花费 < $5）（p26）。
> 注意：本笔记基于本书**正式出版终版**（Manning，2026，450 页，书名页 p1/p5，版权页 p6）。库中另有同书 MEAP V08 版笔记，两者页码体系不同；本篇按终版 PDF 页码独立成篇，复习时勿混用页码。

## 目录：brief contents（p8）与 contents（p10）

> [!tip] 目录页复习定位
> brief contents（p8）与 contents（p10）两页目录可合并复习——它们给出全书 5 部分 14 章 + 5 附录的骨架，是"能力阶梯"的官方版。用下面这张表代替翻目录：

| Part | 主题 | 章 | 书页（PDF 页） |
|---|---|---|---|
| Part 1 | Getting started with LLMs | Ch1 Introduction to AI agents and applications；Ch2 Executing prompts programmatically | 3 / 27（p31 / p55） |
| Part 2 | Summarization | Ch3 Summarizing text using LangChain；Ch4 Building a research summarization engine；Ch5 Agentic workflows with LangGraph | 55 / 69 / 103（p81 / p95 / p129） |
| Part 3 | Q&A Chatbots | Ch6 RAG fundamentals with ChromaDB；Ch7 Q&A chatbots with LangChain and LangSmith | 121 / 143（p149 / p171） |
| Part 4 | Advanced RAG | Ch8 Advanced indexing；Ch9 Question transformations；Ch10 Query generation, routing, and retrieval postprocessing | 173 / 205 / 228（p201 / p233 / p256） |
| Part 5 | AI Agents | Ch11 Building tool-based agents with LangGraph；Ch12 Multi-agent systems；Ch13 Building and consuming MCP servers；Ch14 Productionizing AI agents | 267 / 293 / 308 / 327（p295 / p321 / p336 / p355） |
| 附录 | — | A Trying out LangChain；B Jupyter 环境；C Choosing an LLM；D Windows 装 SQLite；E Open source LLMs | 351 / 357 / 360 / 375 / 377（p379 起） |

> [!note] 目录页关键结论
> 五部分是**严格递进**关系：不会写提示词（Ch2）就做不好摘要链（Ch3–4），不懂 RAG（Ch6–7）就上不了高级 RAG（Ch8–10），前面每一层都是后面 Agent（Ch11–14）的积木。原书页码与 PDF 页码固定偏移 **+28**（如书页 3 = PDF p31）。

## preface（p18）

**核心考点**
- 时间线：2022 年末 [[大语言模型]] 从"实验演示"变为"真正有用"——从一段摘要脚本成长为能回答问题的 chatbot，再成为其他团队想试用的服务（p18）。
- 作者判断：LLM 让软件"说人话"——改合同、把日志变成答案、写代码、规划下一步，再调用工具与数据完成任务；结合检索与工具使用，应用从"僵硬的机器"变成"协作伙伴"（p18）。
- 但**生产化并不简单**：要整合数据流、设计有效提示、用检索 grounding 答案、编排多步工作流、监控部署后的行为（p18）。

**关键解析：本书的写作立场（p19）**
- 作者多次遇到"刚写完的章节几周后就过时"，因此本书**不追新参数与短期最佳实践**，而聚焦已被验证稳定的**概念、架构与设计模式**。
- 框架分工的原话表述：[[LangChain]] 标准化基础组件（loaders、splitters、embeddings、retrievers、vector stores、prompts），省去每个项目重造管道；[[LangGraph]] 把工作流结构化为图并协调 agent 循环；[[LangSmith]] 提供调试与评估的可观测性（p19）。
- "为什么是现在"：基础终于稳定到可教，且需求空前——开发团队要的是不绑定单一厂商、不追逐短期技巧的实践指导（p19）。

> [!warning] 复习提醒
> Preface 的价值在于立场声明：遇到 LLM 领域快速迭代时，优先复习"稳定模式"（RAG、chain/agent 架构、prompt 结构），而不是记某个具体模型版本号的参数细节。

## acknowledgments（p20）

一句话带过（非考点，仅备查）：感谢早期反馈者 Juan-Mauro Bozzano、Romulus Corneanu、 Carolyn Kao、Ivan Lin；Deusto 大学的 David Bujan、Diego López-de-Ipiña；Manning 的 Michael Stephens（选题支持）、开发编辑 Dustin Archibald、技术审校 Andrew Freed 与 Antowan Batts；约 40 位评审人；妻子 Estrella 与女儿 Bianca、Clio（p20–21）。

## about this book（p22）

> [!abstract] 本节主线
> 定位（p22）：一本**动手、项目导向**的书——从可复用提示设计 + RAG grounding 起步，进到 agentic 工作流与多智能体，再到 LangSmith 调试与生产化；目标是"构建用户可以信任的 AI 方案"。

### Who should read this book（p22）

- 目标读者：想用 LangChain / LangGraph / MCP 构建**生产级** AI agent 与应用的开发者和技术型读者（p22）。
- 前置要求（明确清单，p22）：
  1. 基础 Python；
  2. 标准开发者工作流（终端跑命令、管理虚拟环境）；
  3. 会启动 Jupyter Notebook 或在 VS Code 里写 Python（有帮助，加速）；
  4. **不需要**任何 LLM 应用开发经验；玩过 ChatGPT / Claude / Gemini 有益。
- 典型画像（p23）：想超越简单 API 调用的软件工程师；想把 RAG 原型变可靠应用的数据科学家/ML 工程师；评估可行性与部署的技术负责人/产品经理；学生与自学者。

### How this book is organized: A road map（p23）

14 章 5 部分，可从头读到尾，也可按需跳读（正文有交叉引用补齐断层）（p23）。

| Part | 一句话路线图（p23–25） |
|---|---|
| Part 1（Ch1–2） | LLM 强项/短板、框架必要性、三种应用模式（engines/chatbots/agents）；Ch1 全景图，Ch2 动手提示设计（persona、context、instructions、inputs、examples、one/few-shot、CoT，用 PromptTemplate / FewShotPromptTemplate + OpenAI API 自动生成与迭代） |
| Part 2（Ch3–5） | 摘要：Ch3 单大文档/多文档/结构化数据的摘要链（Document、MapReduce vs refine、LCEL）；Ch4 研究摘要引擎（search→fetch→summarize→compose 子链 + LCEL 编排）；Ch5 从线性链到 LangGraph（显式 state/nodes/edges、条件分支、重构研究助手） |
| Part 3（Ch6–7） | 问答：Ch6 用 OpenAI + ChromaDB 从第一性原理实现 RAG（ingestion、embeddings、语义检索、最小 Q&A chatbot）；Ch7 用 LangChain RAG 组件重建 + LangSmith 追踪（loaders、transformers、vector stores、retrievers、chat memory） |
| Part 4（Ch8–10） | 扩展检索：Ch8 更聪明的 chunking、粗/细双层 embedding（ParentDocumentRetriever、MultiVectorRetriever）、半结构化与多模态；Ch9 强化查询本身（rewrite–retrieve–read、step-back、HyDE、问题分解）；Ch10 路由到不同后端（向量库/SQL/文档库/知识图谱）+ 生成后端专属查询（SQL/SPARQL）+ Reciprocal Rank Fusion（RRF）后处理 |
| Part 5（Ch11–14） | 决策与行动：Ch11 LangGraph 工具型 Agent（注册/调用工具，单工具→多工具）；Ch12 多智能体（router 与 Supervisor 模式）；Ch13 MCP（构建/测试/消费 MCP server 与第三方 MCP 工具）；Ch14 生产化（checkpoints 记忆、分层护栏、human-in-the-loop、持续评估） |

### How to read this book（p25）

- 新手：**顺序读 Part 1–3**，再进 Part 4 高级主题（p25）。
- 只关心 Agent 的读者：浏览 Ch1–2 拿术语 → 完成 Ch3–7 的摘要与 RAG 基础 → 主攻 Part 5（p25）。
- 每章都有可运行示例与 next steps，便于渐进吸收进真实项目（p25）。

### About the code（p25）

**核心考点（硬性数字与命令）**
- 语言与环境：全部 Python，普通开发者笔记本即可运行，**无需特殊硬件**；目标 Python **3.11+**，用 pip + 虚拟环境；每章目录带 `requirements.txt`（p25–26）。
- 代码获取：Manning 官网 www.manning.com/books/ai-agents-and-applications，GitHub 镜像 https://mng.bz/rZlZ（含更新与勘误）；liveBook 在线版 https://livebook.manning.com/book/ai-agents-and-applications 可取可执行片段（p25–26）。
- 两种项目形态（p26）：部分章节是**跟随叙事的 Jupyter Notebook**（重解释与实验），部分是**可端到端运行的独立 VS Code 项目**（也支持 Cursor）（重结构与复用）；两者共用同一批底层模块，行为一致。
- 依赖外部服务的示例（模型 API、web search）需自备凭据，用环境变量或本地 `.env` 提供（p26）。
- 模型与成本：示例主要用 **OpenAI GPT-5 家族**；须注册 OpenAI 账号并绑卡（附录 A 有指引）；大多数示例跑 **GPT-5-nano**（最便宜），**完成全书示例总花费 < $5**（p26）。
- 可复现性（p26）：agent 系统天然非确定性，结果可能与书中略有出入；需要复现时作者会**固定随机种子、约束 temperature、附样本 transcript**。

> [!warning] 排版约定（易误读）
> 书中代码为适应版面被重排过（换行、缩进），少数清单含折行标记（➥）；清单中的注释常被移到正文描述——照书敲代码时注意 ➥ 处需接上一行（p25）。

### liveBook discussion forum（p26）

购书附 liveBook 讨论区访问权（可对整书或具体段落评论、提问），入口 https://livebook.manning.com/book/ai-agents-and-applications/discussion。作者参与属自愿且无偿；论坛与历史讨论在书在印期间持续可访问（p26）。非考点，知道入口即可。

## about the author（p27）

Roberto Infante：25 年以上经验的软件工程师，主业在**金融**（投行、资管、券商、交易所）；现任某对冲基金 treasury 的量化开发负责人，同时主导多个生成式 AI 项目；另著有 *Building Ethereum Dapps*（p27）。——背景解释了本书为何以金融/旅行等真实业务域举例。

## about the cover illustration（p28）

封面图 "Djiebedji, ou officier des munitionnaires"（军械军官），出自《Album of Turkish Costume Paintings》（1808–1826，George Arents Collection，纽约公共图书馆）。Manning 惯例：用几个世纪前地域服饰文化的多样性致敬计算机行业的创造力（p28）。非考点。

## Part 1 Getting started with LLMs（p29）

> [!tip] Part 1 定位
> Part 1 回答"为什么 + 怎么入门"：LLM 擅长什么、在哪里挣扎、为什么需要 LangChain / LangGraph / LangSmith 这类框架才能做出可靠的真世界系统；给出三大架构模式（**engines、chatbots、agents**）与两大核心技术（[[提示工程]] 与 [[RAG]]），并把"日常最重要的技能"——设计与执行提示词——落到可运行代码上（p29）。

> [!info] 建议复习原书图表：第 2 页 - 封底 Epilogue 图（RAG 检索与生成总览）
> 核心结论：封底即点题全书核心管线——**用户问题先经过 Retrieval 变成带检索上下文的 Prompt，再交给 Generation**；RAG 的本质就是"检索在前、生成在后"。

> [!info] 建议复习原书图表：第 2 页 - 封底 RAG Q&A Stage 五步交互图
> 核心结论：完整 Q&A 闭环 = ①问题转向量 → ②向量库相似检索 → ③返回相关 chunks → ④问题 + chunks 组装 prompt → ⑤LLM 合成回答；这条五步链是 Ch6–7 及全书 RAG 章节的复用骨架。

### 第 1 章 Introduction to AI agents and applications（p31）

> [!abstract] 第 1 章主线
> 建立**三层递进的世界观**：LLM 应用（engine）→ [[聊天机器人]]（chatbot）→ [[Agent]]（自主多步执行）；随后拆解 [[LangChain]] 的架构（图 1.6 的 9 组件）与核心对象模型（图 1.7/1.8 的类族）；给出典型用例清单、适配 LLM 的三条路（[[提示工程]] / [[RAG]] / [[微调]]）与模型选型方法论。本章是全书的"地图章"（p31）。

#### 1.1 Building LLM-based applications and agents（p32）

**核心考点：三类 LLM 系统（p32）**

| 类别 | 定义 | 关键特征 | 典型例子 |
|---|---|---|---|
| LLM-based applications / engines | 交付**特定、有界**能力的后端系统 | 被调用→产出→**停止**；不决定下一步，不延续工作 | 摘要引擎、Q&A 引擎、语义搜索 |
| Chatbots | 维持多轮上下文的**对话界面** | 以对话与交互式 Q&A 为主，不独立采取行动 | 客服机器人、摘要聊天机器人 |
| AI agents | 用 LLM **选择动作、规划、执行多步工作**的（半）自主系统 | 可循环（观察→决定→行动→观察）、协调多工具/API、根据中间结果/错误/新信息调整下一步 | 旅行打包 agent |

**关键解析**
- 三类的共性：都接收自然语言输入、处理非结构化数据、从一或多处拉取额外上下文、打包成 prompt 交给模型（p32）。
- LLM 的天然强项 = 理解/生成/抽取文本，因此渗透进教育、医疗、法律、金融等各行业（p32）。

##### 1.1.1 LLM-based applications: Summarization and Q&A engines（p32）

**摘要引擎（p32–33）**：把长文压缩为简短摘要的后端工具；常部署为**共享服务，经 REST API 暴露**，多系统按需调用；结果可直接返回客户端，或存 DB 供其他应用后用（图 1.1）。

> [!info] 建议复习原书图表：第 33 页 - 图 1.1（摘要引擎服务化流程）
> 核心结论：五步服务化闭环 = ①客户端经 REST API 送文档 → ②引擎把文档放进 prompt 送 LLM → ③LLM 返回摘要 → ④引擎存储摘要 → ⑤经 REST API 返回；**engine 的标志是"流程固定、一次性完成、不自决策"**。

**Q&A 引擎（p33–34）**：两阶段工作——
1. **Content ingestion（摄取）**：拉入文本 → 切块（chunks） → 转 [[嵌入]]（embeddings，捕获语义的数学向量） → 向量与原文块**都**存入 [[向量数据库]]。
2. **Query（查询）**：用户问题 → 用同一 embedding 模型转向量 → 在向量库上做语义搜索 → 检索最相关块 → 块 + 原问题拼成 prompt → 送 LLM 生成回答。
- 该工作流即 **[[RAG]]**（[[检索增强生成]]，Retrieval-Augmented Generation），已成为现代 LLM 应用的基石模式（p34）。
- 结果质量取决于：检索相关性、切块策略、模型行为（p34）。

> [!note] 定义框（p33）：Embeddings
> [[嵌入]] = 词/token/句子/段落/文档块在高维连续空间（**数百到数千维**）中的向量表示；捕获语义与句法关系；通常在**预训练阶段**通过大规模语料"由上下文预测 token"学得。

> [!note] 定义框（p34）：RAG
> [[RAG]]（检索增强生成）= 一种设计模式：LLM 的文本生成被**查询时从本地知识库（常为向量库）检索到的附加上下文**所增强。

> [!info] 建议复习原书图表：第 34 页 - 图 1.2（RAG 式 Q&A 引擎）
> 核心结论：六步——①客户端提交查询 → ②查询转为 embedding 向量库查询 → ③向量库返回匹配文档 → ④检索文档 + 查询一起送 LLM → ⑤LLM 合成答案 → ⑥返回答案与元数据；**"同一 embedding 模型贯穿摄取与查询两阶段"是正确检索的前提**。

**引擎的扩展能力（p35）**：不止 Q&A——还可按**预定义步骤序列（chains）**调外部工具：如把自然语言指令转成 API 调用、拉外部数据、再让 LLM 解读并以人类可读格式呈现。

> [!warning] 最核心的一句对比（p35，必背）
> **"Engines run workflows, agents manage workflows."** —— engine 执行预先设计好的分支逻辑；agent 用 LLM 在**运行时**规划与调整（选工具、按中间结果修订计划、循环到停止条件）。代价是 agent 牺牲了可预测性换取灵活性。

##### 1.1.2 LLM-based chatbots（p35）

**核心考点**
- 定位：智能助手，支持与 LLM 的持续自然对话；不同于简单问答脚本，目标是**既有用又安全**（p35）。
- 两大技术支柱（p35）：
  1. **Prompt 设计 + 角色化消息**：现代 chat API（如 OpenAI）支持 role-based 消息格式（**system / user / assistant**），可定义助手 persona 并在整个会话中强制一致行为；
  2. **事实上下文注入**：从本地知识源（如 [[向量数据库]]）拉取事实，兼顾"对话流畅"与"领域 grounding"。
- **对话记忆（conversation memory）**：跟踪早前轮次保持连贯与个性化；记忆上限 = 模型 **context window**；大窗口有帮助，但很多系统仍要**压缩/摘要对话历史**以控制长度与成本（p35）。
- 摘要 chatbot = 摘要引擎 + **对话管理 + 上下文感知层**（图 1.3，p36）。

> [!info] 建议复习原书图表：第 36 页 - 图 1.3（摘要聊天机器人架构）
> 核心结论：chatbot 与 engine 架构同源（文档→prompt→LLM→摘要），差别只在**增加了人机交互层**——engine 面向系统，chatbot 面向用户实时协作。

> [!info] 建议复习原书图表：第 37 页 - 图 1.4（用户与 chatbot 协作精炼摘要的时序图）
> 核心结论：图 1.4 用"先给 1000 词摘要、用户要求只要 2–3 句、得到 50 词摘要"的往返演示了 chatbot 的本质价值——**实时迭代（interactivity）**，这是 engine 做不到的。

**关键解析（p35–36）**：engine 与 chatbot 的决定性差异 = **interactivity**：想要更短、更口语的摘要，直接开口即可；这种来回使产出更贴身、更上下文感知。

##### 1.1.3 AI agents（p36）

**核心考点：AI agent 定义（p36）**
- 与 LLM 协作执行**多步任务**的系统：常涉及多数据源、分支逻辑、自适应决策；**在开发者设定的约束内，自己选择下一步做什么**。
- 循环机制：每一步**咨询 LLM 决定用哪些工具 → 执行工具 → 处理结果 → 继续**，直到产出完整方案；可同时融合结构化源（DB/API）与非结构化源（文档/网页）。

**旅行打包 agent 四步流程（p37–38，图 1.5）**
1. agent 发 prompt 请 LLM **选出与请求相关的工具**（航班/酒店/租车 REST、天气预报、内部 holiday deals 库）；
2. 在**开发者写好的"工具清单 + 描述"prompt** 引导下，LLM 选定工具并**生成对应查询**（对 deals 库生成 SQL、对外部服务生成 REST 调用）；
3. agent 执行查询、收集结果，再把**原始请求 + 收集到的数据**组装成新 prompt 发给 LLM；
4. LLM 产出包含全部预订的完整度假方案，agent 返回给预订网站。

> [!info] 建议复习原书图表：第 38 页 - 图 1.5（AI agent 组装度假套餐的工作流）
> 核心结论：agent 与 LLM 之间**多轮往返**（选工具→生成查询→执行→汇总），工具集涵盖 REST API、SQL 库、Python 解释器与 [[向量数据库]]；图 1.5 只是**一种可能架构**，替代方案是"若干细粒度 agent + 顶层 Supervisor"（即 Ch12 的多智能体模式）。

**关键解析与边界（p38–39）**
- **Human-in-the-loop**：金融、医疗等高风险域常加入人工审核节点（批准交易、确认医疗建议）后才定稿（p38）。
- 生态（p38）：OpenAI、Google、Amazon 以及独立开发者（LangChain、LlamaIndex、Pydantic）都在发布 agent SDK；**本书专注 LangGraph**（LangChain 的专用 agent 框架），提供预置 agent/orchestrator 类与现成工具集成。
- **MCP（p39）**：Anthropic 推出 [[MCP]]（Model Context Protocol），定义了服务经 **MCP server** 暴露工具的标准；agent 通过 **MCP client** 像本地组件一样访问它们——**集成负担转移到服务方**。2024 年末发布后迅速成为事实标准，被 OpenAI、Google 等采纳，公共 MCP portal 已有数千工具可用；Ch13 将自建 MCP server 并接入 agent。
- 定位判断（p39）：AI agent 是 LLM 应用的**最先进形态**，用满 LLM 的理解/生成/推理能力驱动复杂自动化工作流。

#### 1.2 Introducing LangChain（p39）

**核心考点：无框架的五大痛点（p39）**
1. 如何可靠地把自有数据送进模型，而不是把整篇文档贴进 prompt？
2. 功能增长后，prompts / chains / integrations 如何保持可维护？
3. 如何在上下文限制与成本之内保住准确率？
4. 多步工作流与 API 调用如何编排成不脆弱的代码？
5. 上线后如何评估、调试、监控行为？

**LangChain 的回应（p39–40）**：统一积木——loaders 摄取、splitters 切块、embeddings + vector stores 索引、retrievers 查询时只拉最相关上下文；prompt 模板 + 结构化 chain 组合实现复用；LCEL 与 Runnable 接口统一编排工具调用与处理步骤，并为 tracing/调试/评估提供清晰结构。

**三大设计原则（p40）**：
- **Modularity（模块化）**：组件遵循标准接口，换 LLM、换向量库、加数据连接器都不用重写整个应用；
- **Composability（可组合性）**：多组件组成 chains 或 agent 工作流，动态选对工具；
- **Extensibility（可扩展性）**：默认实现之外可随时替换为自定义逻辑或第三方集成，避免 lock-in。

> [!tip] 学习迁移价值（p40）
> 竞争框架用相似方式解决相似问题——学会 [[LangChain]] 的这套模式，就是学会了可迁移到任何技术栈的通用心智模型。

##### 1.2.1 LangChain architecture（p40）

**标准工作流（图 1.6，p41）**：多种来源的文本 → 包装为 Document 对象 → 切成小 chunks → 过 embedding 模型转向量 → 原始 chunks + 向量都存入 [[向量数据库]]（部分场景引入**知识图谱 DB**，如 Neo4j）→ retriever 检索 → 组装 prompt → LLM 生成 → output parser 结构化。

> [!info] 建议复习原书图表：第 41 页 - 图 1.6（LangChain 架构全景）
> 核心结论：LangChain 的数据面是 9 个编号组件的**单向管线**（loader→splitter→embedding→vector store→retriever→prompt→cache→model→parser）；但管线不是死的——组件可排成**图**（LangGraph）处理分支与循环，这正是 Ch5/Ch11 的主题。

**9 组件职责表（按图 1.6 编号，p42–43）**

| # | 组件 | 职责 |
|---|---|---|
| 1 | Document loaders | 从文件/网页/SaaS/数据库抽取内容，转为 LangChain Document 对象 |
| 2 | Text splitters | 把大文本切成更小的 chunks/Document，适配上下文限制，便于嵌入、索引、检索 |
| — | Document | LangChain **核心容器**：内容 + 元数据（source、page number、author、timestamp），从摄取到检索贯穿始终 |
| 3 | Embedding models | 文本→语义向量，支撑相似度检索与匹配 |
| 4 | Vector stores | 存储 embeddings（及关联 Document）的专用数据库，支撑 RAG 语义检索 |
| — | Knowledge graph DB | 存实体与关系；需要"建模并查询概念间连接"而非文本相似时使用 |
| 5 | Retrievers | 查询一个或多个后端（向量库、SQL、图），返回与用户问题最相关的 Documents |
| 6 | Prompts | 可复用模板：用户输入 + 检索上下文（可选示例）→ 最终请求 |
| 7 | LLM cache | 可选层：复用历史响应，降延迟与成本 |
| 8 | LLM / chat model | 生成输出的 LLM 接口；支持多供应商，还有测试用的 mock/fake 模型 |
| 9 | Output parser | 模型响应→结构化格式（如 JSON），让下游处理更可靠 |

**Chain vs Agent（p43）**
- **Chain**：上述组件按特定用例组成的**序列式复合处理流**。
- **Agent**：管理**动态工作流**、扩展顺序 chain；处理可随用户输入或组件输出自适应调整。动态工作流中的资源在多数框架文档中称 **tools 或 plugins**，全部工具的集合称 **toolkit**。

> [!note] 图数据库与 agent（p41–42）
> 向量库是 RAG 的骨架，但 agent（相对 engine 只做单次检索即返回）常需要**更长效的记忆**、跨时间追踪实体关系，并据此规划下一步动作（选工具/选检索目标）；LangChain 已集成 Neo4j 等，可使用图式记忆或规划组件。

##### 1.2.2 LangChain's core object model（p43）

**核心考点**：对象模型按**类族（class hierarchy）组织**——从抽象基类派生多个具体实现；两组类族分别围绕 **Document** 与 **LLM** 两个核心实体（p43）。学会这套对象模型 = 学会 LLM 应用的通用组装心智模型。

> [!info] 建议复习原书图表：第 44 页 - 图 1.7（围绕 Document 的对象模型）
> 核心结论：`BaseLoader`（TextLoader、CsvLoader、DirectoryLoader、UnstructuredHTMLLoader、WebBaseLoader 等）**创建** Document；`BaseDocumentTransformer → TextSplitter`（CharacterTextSplitter、HTMLHeaderTextSplitter、LatexTextSplitter 等）把一个 Document **变换为 Document 列表**；`VectorStore`（Chroma、Cassandra、FAISS、PGVector 等）**存储** Document；`BaseRetriever`（VectorStoreRetriever→ChromaRetriever/FAISSRetriever，另有 ArxivRetriever、WikipediaRetriever 等）**返回** Document——Document 是唯一贯穿全链路的核心实体。

**五个主类（p45）**：`Document`、`DocumentLoader`、`TextSplitter`、`VectorStore`、`Retriever`。另有 **LangChain Hub**：社区驱动的仓库，用于发现与共享 prompts、chains、tools（p45）。

> [!info] 建议复习原书图表：第 46 页 - 图 1.8（围绕 LLM 的对象模型）
> 核心结论：PromptTemplate 系（`BasePromptTemplate` → String/Pipeline/FewShotPromptTemplate；`BaseChatPromptTemplate` → ChatPromptTemplate；`BaseMessagePromptTemplate` → Human/AI/SystemMessagePromptTemplate + MessagesPlaceholder）从模板与参数**生成 PromptValue**（StringPromptValue / ChatPromptValue）；模型侧 `BaseLanguageModel` 分两支——`BaseLLM → LLM/Anthropic/GPT4All/BaseOpenAI/OpenLLM`（一次性指令）与 `BaseChatModel → ChatOpenAI/ChatGooglePalm/ChatCohere/SimpleChatModel`（交互式、保留历史）。

> [!warning] 易混淆：LLM 模型 vs Chat 模型（图 1.8 注释，p46）
> - **LLM 模型**：适合**一次性（one-off）指令**，由客户端查询引擎调用；
> - **Chat 模型**：适合**聊天机器人**——接受交互式指令并**保留历史**供参考。
> 第 2 章起的 `ChatOpenAI` 属于后一支。

> [!note] 架构级共性：Runnable 接口（p45）
> 从 loaders 到 LLMs 的许多组件共享 **[[Runnable]] 接口**——这让对象能以一致方式被组合与串联（pipe），是 LCEL（LangChain Expression Language）的地基；后续章节深入。

> [!note] NOTE 框（p45）
> 本书示例主要用 OpenAI GPT-5 家族；跑通全书示例需 OpenAI 账号 + 绑卡（附录 A 指引）；大多数示例用最便宜的 **GPT-5-nano**，全部练习总花费 **< $5**。

#### 1.3 Typical LLM use cases（p47）

**核心考点：七大用例 + 真实公司案例（p47）**

| 用例 | 内容 | 公司案例 |
|---|---|---|
| 文本分类与情感分析 | 新闻分类、按情绪荐股、工单分类 | GoDaddy 自动分类客服工单（"LLM from the Trenches"，mng.bz/8X52） |
| 自然语言理解与生成 | 提取主题、按长度/语气/术语定制摘要 | Duolingo 用 AI 加速课程制作（mng.bz/Ewpl） |
| 语义搜索 | 按**意图与上下文**而非关键词查知识库 | Picnic 超市 App 的食谱搜索增强（mng.bz/NwW2） |
| 自主推理与工作流执行 | 如规划完整度假套餐并管理每一步 | ——（即 Ch11 的 travel agent） |
| 结构化数据抽取 | 从财报/新闻等非结构化文本抽取实体与关系 | —— |
| 代码理解与生成 | 找问题、改进、生成函数/类到整应用 | GitHub Copilot、Cline、Cursor、Windsurf；CLI 工具 Claude Code、Codex |
| 个性化教育与辅导 | 交互式家教与反馈 | Khan Academy 的 Khanmigo |

**关键解析（p47）**：这些用例默认 LLM"称职"；但真实任务常涉及超出预训练的领域/场景——这正是 1.4 节三条适配路线的出发点。

#### 1.4 How to adapt an LLM to your needs（p48）

三种技术（按投入从轻到重）：[[提示工程]] → [[RAG]] → [[微调]]。

**三路线对比总表（综合 p48–51）**

| 维度 | Prompt engineering | RAG | Fine-tuning |
|---|---|---|---|
| 做法 | 设计输入指令 + 上下文示例 | 查询时从本地知识库（向量库）检索相关块注入 prompt | 用领域数据集**继续训练**模型 |
| 知识更新 | 改 prompt 即时生效 | 换/加文档即时生效（动态、运行时） | 必须重新训练 |
| 成本 | 最低（无训练） | 中（embedding 调用 + 向量库） | 高（数据准备 + GPU 训练） |
| token 成本 | few-shot 示例占 token | 只传关键 chunks，**省 token** | 训好后 prompt 可更短（知识已"内化"） |
| 适用边界 | 通用任务，多数场景够用 | 需要事实 grounding、私有/企业数据 | 深度领域行话与流程（医、法、金融） |

##### 1.4.1 Prompt engineering（p48）

- 提示可简单到一条命令，也可复杂到"指令 + 示例 + 上下文"的块（p48）。
- 核心机制是 **in-context learning**（[[上下文学习]]）：模型直接从 prompt 内嵌的示例推断模式，**无需微调**（p48）。
- 实践形态：**模板化**（固定指令 + 变量字段的 prompt 模板，便于复用与管理）与 **few-shot prompting**（给少量示例教模型泛化到相似输入）（p48）。
- 力量上限（p48）：好提示常能走很远，是轻量而高效的工具；但答案需要 grounding 在用户/企业数据时，就轮到 RAG。

##### 1.4.2 RAG（p48）

- 做法：不依赖预训练知识，**从本地知识库（通常是 [[向量数据库]]）检索相关上下文加进 prompt**（p48）。
- 建库流程（p49）：文档摄取 → 切块 → embedding 模型转向量 → 存入向量库。

> [!info] 建议复习原书图表：第 49 页 - 图 1.9（文本摄取入向量库）
> 核心结论：四步——①文本文档送摄取脚本 → ②请 LLM 供应商计算各 chunk 的 embeddings → ③返回 embeddings → ④把 **chunks 与其 embeddings 成对**存入向量库；注意 embedding 计算是外包给 LLM 供应商的 API 完成的。

**RAG 三大收益（p49）**
1. **Efficiency**：只检索关键块而非整文档——输入精简、token 成本降低、适配上下文限制；
2. **Accuracy**：回答基于真实数据，降低 [[幻觉]]（hallucination）风险；后续章节还会教让 LLM**引用来源**；
3. **Flexibility**：换 embedding 模型、retriever 或向量库即可适配不同领域。

> [!note] 定义框（p49）：Grounding
> **Grounding** = 构造包含"来自可信知识源（常存于向量库）的上下文"的 prompt，让 LLM 基于核实过的事实作答，而非仅依赖可能过时/不可靠的预训练知识。

> [!warning] 定义框（p50）：Hallucination + RAG 的可靠性纪律
> [[幻觉]] = LLM 生成错误、误导或捏造的回复；根源：训练数据质量差或信息不足时，由于**自回归（auto-regressive）**本性，模型也会硬生成——用"听起来合理但错误"的内容填补空白。
> 纪律（p50）：让 RAG 可靠，prompt 必须**明确指示 LLM 只依据检索到的上下文作答**；LangChain 另有 guardrails 与 validator 强化安全；高风险场景**human-in-the-loop 仍是最后一道防线**。

##### 1.4.3 Fine-tuning（p50）

- 定义：用**精选数据集**（承载目标风格、术语、推理模式）继续训练预训练 LLM（p50）。
- 门槛已降（p50）：传统需专门 ML 框架 + 强算力；如今 OpenAI fine-tuning API 与若干开源工具包只需**上传数据集 + 少量配置**。
- 收益与代价（p50）：收益 = **效率**——模型"内化"领域知识后，不必每个 prompt 塞长指令与示例；代价 = 高质量数据集费时费专业能力 + 训练常需 GPU。
- 降本技术（p50）：**[[LoRA]]**（Low-Rank Adaptation）等参数高效微调；相关技术还有 **instruction tuning** 与 **[[RLHF]]**（Reinforcement Learning from Human Feedback）——更可靠地遵循指令，但工程与基础设施投入更大。
- **RAG vs 微调的研究结论（p50–51）**：论文 *"Fine-Tuning vs. RAG for Less Popular Knowledge"*（Soudani、Kanoulas、Hasibi，arXiv 2403.01432）表明 **RAG 常胜出微调**——运行时动态提供上下文，降成本与重训需求。
- 仍不可替代的领域（p51）：医学、法律、金融等专深领域，微调捕捉行话与流程的能力通用模型难以匹敌；例子：**BioMistral**（生物/生命科学）、**LexiGPT**（LexisNexis 法律）、**BloombergGPT**（金融）、Claude Code（代码）。
- 边界声明（p51）：**本书不覆盖微调**——聚焦构建 agent 与应用，而非制造/修改模型本身。

#### 1.5 Which LLMs to choose（p51）

**核心考点：三因子权衡（p51）**

| 因子 | 规律 | 适配场景 |
|---|---|---|
| Accuracy | 大模型更准（训练数据更多），但更慢更贵（按百万 token 收溢价） | 法律文档分析优先准确率 |
| Speed（latency） | 小模型响应快 | 交互式应用/chatbot，响应性优先 |
| Cost | 推理成本直接随模型规模走 | 大规模部署看重 |

> [!note] 核心结论（p51–52）
> "最好"的模型很少是最大或最便宜的，而是**匹配应用需求**的那个：客服 chatbot 偏速度与成本，法律分析工具宁可高价也要准确率。

**附加考量（p52）**
- **Model purpose**：通用任务（摘要/翻译/分类）主流模型（GPT、Gemini、Claude、Llama、Mistral）皆可；代码生成选专调模型（Code Llama、Claude Code）。
- **Context window**：更长窗口处理更长文档；有的模型支持数百万 token，多数标准 API 上限 **128K–256K**；大窗口同时带来成本与处理开销。
- **Multilingual**：Qwen、Llama 覆盖广；某些 Gemma 版本专精亚洲语言。
- **Instruction vs Reasoning 模型**：instruction 模型（GPT-5-mini、Gemini Pro）适合**已知步骤**的任务；reasoning 模型（GPT-5 Thinking、Gemini Thinking）自己想怎么解——更强但更慢更贵。
- **Open source vs Proprietary**：开源（Llama、Mistral、Qwen、Falcon）给隐私、控制与部署灵活性；专有 API 更易上手、常开箱即最优，但长期可能贵。

> [!tip] 混合策略（p52，全书反复用到）
> 同一工作流用不同模型分工：**GPT-5-nano 做快速摘要 → GPT-5-mini 做答案合成 → 完整 GPT-5 做复杂查询路由**，在系统级平衡准确率/速度/成本。附录 C 专门讲 LLM 选型。

#### 1.6 What you'll learn from this book（p52）

**学习路径（p52–53）**
1. 先 [[提示工程]]：ChatGPT 交互实验 → REST API 程序化访问（全书的骨干练习）；
2. 用 [[LangChain]] 建两大类应用：**engines**（摘要、Q&A）与 **chatbots**（对话流畅 + 知识检索）；项目小而自足，但共享**旅行行业**背景域；
3. 用 [[LangGraph]] 建 AI agent：从简单 Python 脚本起步，逐步扩展出**工具使用、规划、记忆**等分支能力；
4. 深入 [[RAG]]：短小聚焦的脚本 → 渐进精化成高级工作流；
5. 开源路线：示例虽用 OpenAI，但可通过附录 E 的推理引擎改用开源模型（省钱、隐私、可控）；
6. 全生命周期：[[LangSmith]] 调试/监控/精化、LangGraph 编排、生产部署最佳实践。
- 类比（p52）：LLM 交互之于现代软件，如同 2000 年代初网站之于服务器应用——一个正在加速的新通道。

#### Summary（第 1 章小结，p53）

> [!note] 官方 Summary 要点（p53–54）
> - LLM 系统三形态：**engines**（特定任务，如摘要）/ **chatbots**（带记忆的往返对话）/ **agents**（自主多步执行 + 工具选择）。
> - [[嵌入]] 把文本转为语义向量；文本块与向量**成对**存向量库，支撑高效相似检索。
> - [[RAG]] 在生成前从知识库拉相关信息，把回答 grounding 到真实文档。
> - LangChain 三原则：modularity（换实现容易）、composability（经 LCEL 组链）、extensibility（自定义 loader/retriever/tool）。
> - Document 是基本积木（文本 + 元数据）；核心组件：BaseLoader、TextSplitters、Embedding 模型、VectorStores、BaseRetriever、BaseLanguageModel。
> - **[[Runnable]] 接口 + LCEL** 让所有组件平滑协作，可用管道符 `|` 组链。
> - Prompt 工程塑造模型行为；few-shot 在 prompt 内给示例教模式。
> - 选模型平衡三维：accuracy / speed / cost；客服 chatbot 偏速度成本，法律分析偏准确率。
> - 分工示例：GPT-5-nano 摘要、GPT-5-mini 合成、GPT-5 路由。
> - RAG vs 微调：RAG 运行时动态上下文（省成本免重训）；微调内化领域知识（专深任务更高效）。

#### 复习检查清单：第1章

- [ ] 1. LLM 应用按自主性分哪三类？各自的一句话定义是什么？
- [ ] 2. engine 与 agent 的本质区别是什么？（提示：决策逻辑放在哪里）
- [ ] 3. 摘要引擎服务化的完整 5 步流程是什么？（图 1.1）
- [ ] 4. Q&A 引擎的两阶段各做什么？embedding 模型在两阶段中扮演什么角色？
- [ ] 5. Embedding 的定义是什么？典型维度量级？通常在哪个训练阶段学到？
- [ ] 6. RAG 的标准定义是什么？
- [ ] 7. 聊天机器人保证"有用且安全"的两大技术支柱是什么？
- [ ] 8. 对话记忆的天然上限是什么？系统常用的两个应对手段是什么？
- [ ] 9. summarization engine 与 summarization chatbot 的决定性差异是什么？
- [ ] 10. 旅行 agent 生成度假方案的 4 步流程是什么？LLM 在第 2 步生成什么？
- [ ] 11. Human-in-the-loop 适用于什么场景？在旅行例子中插在哪里？
- [ ] 12. MCP 是什么？由谁推出、何时发布？它把集成负担转移给了谁？
- [ ] 13. 不用框架时开发 LLM 应用的五大痛点是什么？
- [ ] 14. LangChain 的三大设计原则是什么？各自含义？
- [ ] 15. 按图 1.6 的编号，列出 LangChain 架构的 9 个组件及各自职责。
- [ ] 16. Document 对象封装什么内容？元数据字段有哪些？
- [ ] 17. 在 LangChain 术语中，chain 与 agent 的定义区别是什么？tools/plugins/toolkit 分别指什么？
- [ ] 18. LangChain 的 LLM 模型与 chat 模型分别适合什么场景？（图 1.8）
- [ ] 19. Runnable 接口的作用是什么？组件用什么运算符串联？
- [ ] 20. 适配 LLM 的三条路按投入轻重怎么排序？各自的知识更新成本？
- [ ] 21. RAG 的三大收益是什么？grounding 与 hallucination 的定义各是什么？
- [ ] 22. "Fine-Tuning vs. RAG"论文的结论是什么？三个领域微调模型的例子？
- [ ] 23. 模型选型的三个主因子和五个附加考量分别是什么？LoRA 和 RLHF 解决什么问题？
- [ ] 24. instruction 模型与 reasoning 模型的区别是什么？各自的例子？
- [ ] 25. 书中给出的"一工作流三模型"混合分工策略是什么？

### 第 2 章 Executing prompts programmatically（p55）

> [!abstract] 第 2 章主线
> 把 [[提示工程]] 从"网页里手敲"升级为"代码里程序化执行"：OpenAI API 最小调用 → [[LangChain]] ChatOpenAI → PromptTemplate 模板化 → 六种提示类型逐个实操（分类/情感/摘要/创作/问答/推理）→ 推理详解（zero/one/two/few-shot、提供步骤、CoT，及 LangChain FewShotPromptTemplate 实现）→ 总结出带 XML 标签的**提示结构模板**。类比记忆：给 LLM 写 prompt 就像"给聪明但没经验的新同事下指令"（p55）。

#### 2.1 Running prompts programmatically（p56）

**核心考点**：与在 ChatGPT 界面手输不同，LangChain 应用的 prompt 是**程序化构造并发送**的，作为更大工作流的一部分（p56）。第 6–7 章会把这套管线接到 [[ChromaDB]] 向量库上。

**前置检查（p56）**：
1. 已有 OpenAI API key；
2. 会创建 Python Jupyter Notebook 环境。
不满足则查附录 A（API key）与附录 B（Jupyter 环境）。

##### 2.1.1 Setting up the environment for this chapter（p56）

**核心考点：环境搭建命令（Windows，p56–57）**

```bat
:: 1. 创建并进入项目目录（或直接 clone 本书仓库 https://mng.bz/YZma）
C:\Github\building-llm-applications\ch02>

:: 2. 创建并激活虚拟环境（venv）
C:\Github\building-llm-applications\ch02>python -m venv env_ch02
C:\Github\building-llm-applications\ch02>.\env_ch02\Scripts\activate

:: 激活成功后提示符变为：
(env_ch02) C:\Github\building-llm-applications\ch02>

:: 3. 安装依赖（Jupyter + OpenAI 等）
(env_ch02) C:\Github\building-llm-applications\ch02>pip install -r requirements.txt

:: 4. 启动 notebook
(env_ch02) C:\Github\building-llm-applications\ch02>jupyter notebook
```

- 启动后浏览器打开 `http://localhost:8888/tree`；`File > New > Notebook` 新建并重命名为 `02-prompt_examples.ipynb`（p57）。
- 自建环境务必按 `requirements.txt` 安装**相同版本**，避免后续版本冲突（p57）。

> [!tip] 操作提示（p57）
> Jupyter cell 执行用 **Shift-Enter**。作者假设你已完成：虚拟环境 + OpenAI 库 + Jupyter 启动。

> [!warning] 原文疑似笔误（p56–57）
> 命令示例中的目录名是 `C:\Github\building-llm-applications\ch02`——这是作者上一本书（*Building LLM Applications with LangChain*）的仓库名，本章实际给出的本书仓库是 https://mng.bz/YZma；照抄路径时注意区分，用本书仓库目录名亦可。另：p57 先说把 notebook 重命名为 `prompt_examples.ipynb`，下一段又说命名为 `02-prompt_examples.ipynb`，两处不一致，以带章号前缀的后者为准。

> [!info] 建议复习原书图表：第 57 页 - 图 2.1（在 Jupyter 中新建 Notebook）
> 核心结论：所有提示实验都在 notebook 的 cell 中完成（Shift-Enter 执行）——本章及后续多章采用"notebook 跟随叙事"的项目形态（对照 p26 的两种形态说明）。

##### 2.1.2 Minimal prompt execution（p58）

**核心考点：最小可运行代码（p58）**

```python
from openai import OpenAI
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')  # 永远不要硬编码 key

client = OpenAI(api_key=OPENAI_API_KEY)

prompt_input = """Write a concise message to remind 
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

- 原始 `response` 是一个 `ChatCompletion` 对象：包含 `id`、`choices[0].message.content`（正文）、`finish_reason='stop'`、`model='gpt-5-nano-2025-08-07'`、`usage` 等字段（p58）。
- 提取正文的惯用法（p58）：`print(response.choices[0].message.content)`，输出示例：

```
Be vigilant against phishing: verify the sender, hover over links to check 
URLs, don't click suspicious attachments or share passwords, and report 
anything suspicious to IT.
```

- **usage 字段细节（真实输出，p58）**：`completion_tokens=553`、`prompt_tokens=32`、`total_tokens=585`，其中 `reasoning_tokens=512`——即使这么小的任务，GPT-5-nano 也会消耗大量"推理 token"。

> [!note] 两个 Python/编码细节（p58–59）
> - 用 `getpass.getpass()` 而非硬编码，防止 API key 泄露；
> - 三引号 `"""..."""` 让多行 prompt 可读且无需手写 `\n`，是构造 prompt 的理想写法。
> - LLM 非确定性：输出与书页可能略有差异（gpt-5-nano 是 GPT-5 家族最小最便宜的型号，全书默认它）。

#### 2.2 Running prompts with LangChain（p59）

**核心考点：`chat.completions.create` 签名（p59）**

```python
client.chat.completions.create(
  model="gpt-5-nano",
  messages=[
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": prompt_input}
  ]
)
```

- **model**：三档选择——GPT-5（最准/最慢/最贵）→ GPT-5-mini（均衡）→ GPT-5-nano（最快/最便宜，部分任务精度略低）（p59）。
- **messages**：消息列表，每条含 `role`（system / user / assistant）+ `content`（指令或文本），遵循 OpenAI 对话输入的结构约定（p59）。

> [!warning] Completions API vs Responses API（p59，重要架构决策）
> OpenAI 当前**首选接口是 Responses API**（尤其适合 agent 工作流），但**本书主要用 Completions API**（且多经 LangChain 的 `ChatOpenAI` 间接调用）。理由：Completions 不仅 OpenAI 支持，**大量开源 LLM 也兼容**，更灵活。Responses API 推迟到 Ch11（AI agents）再讲。

**LangChain 等价实现（p60）**——2.1 已装好 `langchain` 与 `langchain-openai` 包，[[ChatOpenAI]] 是 [[LangChain]] 对话模型的门面类：

```python
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                 model_name="gpt-5-nano")
response = llm.invoke(prompt_input)
print(response.content)
```

输出示例（与裸 API 版语义等价）：
```
Stay vigilant against phishing: verify the sender, hover over links to check 
URLs before clicking, never share passwords, and report suspicious messages.
```

> [!note] 对比结论（p59–60）
> 裸 OpenAI API：自己组 `messages` 列表、解析 `response.choices[0].message.content`；LangChain `ChatOpenAI`：**字符串直接进（`llm.invoke(prompt)`）、`.content` 直接出**，还换来供应商可替换性——这正是 1.2 节 modularity 原则的第一次兑现。

#### 2.3 Prompt templates（p60）

**动机（p60）**：真实应用需要**带参数的灵活模板**（用户输入填空）——[[LangChain]] 的 `PromptTemplate` 类让你免写自定义函数就能管理与复用参数化 prompt。

##### 2.3.1 Implementing a prompt template with a Python function（p60）

用普通 Python 函数实现"摘要模板"（三个参数：text、num_words、tone）（p60）：

```python
def generate_text_summary_prompt(text, num_words, tone):
    return f"You are an experienced copywriter. Write a {num_words} words \
    summary of the following text, using a {tone} tone: {text}"
```

测试语料：Segovia 罗马水道桥的长文（p60–61，含 167 拱廊、17 km 引水、1985 年列入 UNESCO、Géza Alföldy 考证 Domitian 时期建造、完工年份 98 AD→2016 年考古证据指向 112 AD 后等事实）。调用（p61）：

```python
input_prompt = generate_text_summary_prompt(
    text=segovia_aqueduct_text,
    num_words=20,
    tone="knowledgeable and engaging")
response = llm.invoke(input_prompt)
print(response.content)
```

输出示例（p61）：
```
The Aqueduct of Segovia, built in the 1st century AD, is a well-preserved 
Roman structure and a UNESCO World Heritage Site.
```

##### 2.3.2 Using LangChain's PromptTemplate（p61）

**核心考点：`PromptTemplate.from_template` + `format`（p61）**

```python
from langchain_core.prompts import PromptTemplate
prompt_template = PromptTemplate.from_template(
"""You are an experienced copywriter. 
Write a {num_words} words summary of the following text, 
using a {tone} tone: {text}""")

prompt = prompt_template.format(
    text=segovia_aqueduct_text,
    num_words=20,
    tone="knowledgeable and engaging")

response = llm.invoke(prompt)
print(response.content)
```

输出示例（p62）：
```
The Aqueduct of Segovia, a Roman marvel built in the 1st century AD, channels 
water to Segovia's fountains and baths.
```

> [!note] 对比结论
> 占位符 `{num_words}` / `{tone}` / `{text}` 在运行时被 `format()` 填充——**prompt 结构与动态内容分离**；相比 2.3.1 的 f-string 函数，[[PromptTemplate]] 是框架一等公民，可直接接入 chain（第 3 章起大量使用），2.5.5 还会升级到 [[FewShotPromptTemplate]]。

#### 2.4 Prompt types（p62）

**总览（p62）**：不同任务需要不同设计的 prompt：文本分类、情感分析、摘要、创作、问答、推理。本节用 ChatGPT 演示概念（简单直接），学到的模式直接迁移到后续 LangChain 应用。

##### 2.4.1 Text classification（p62）

**标准三要素结构（p62）**：`INSTRUCTION`（指令）+ `TEXT`（输入文本）+ `OUTPUT`（输出规格）。

```
INSTRUCTION Classify the following text into one of these categories: history, tech, gardening.
TEXT Headphones provide immersive audio experiences for music lovers and gamers alike.
```

- 无 OUTPUT 约束时，模型返回**过度详细**的解释（"应分类为 tech，因为它讨论……"）（p62）。
- 加上 `OUTPUT only the category` 后收敛为 `Tech`；换文本（Julius Caesar 句）得 `History`（p63）。

> [!warning] 易错点（p62–63）
> 分类任务**忘记写输出规格**是新手常见错误——LLM 默认会"好心"解释推理过程，导致输出无法程序化解析。先加 OUTPUT 约束再谈集成。

##### 2.4.2 Sentiment analysis（p63）

情感分析 = 分类任务的特例，标签为 positive / neutral / negative（p63）：

```
INSTRUCTION Classify the following text as positive, neutral or negative 
TEXT Apple has announced stellar quarterly results
→ Positive
TEXT this is the worst movie I have watched this month
→ Negative
TEXT The customer bought a green dress
→ Neutral
```

**批量 + 表格输出技巧（p63–64）**：多文本一次分类，并要求表格化输出以便程序处理：

```
INSTRUCTION classify the sentiment of following stock reports as positive, neutral or negative
Stock 1: Apple: the launch of the new iPhone has been a success
Stock 2: Nvidia: sales are being propelled by consumer demand on LLMs
Stock 3: GX oil: demand of carbon based energy is dropping thanks to the increase of renewable energy
OUTPUT output a table with the columns "stock name", "sentiment"
```

模型输出（p64）：

| Stock Name | Sentiment |
|---|---|
| Apple | positive |
| Nvidia | positive |
| GX oil | negative |

##### 2.4.3 Text summarization（p64）

两种形态（p64）：
1. **给定文本摘要**：`INSTRUCTION write a 30 word summary for the following text` + 1980s 家用电脑文本 → 输出约 30 词的摘要（Apple II、IBM PC、Commodore 64、GUI、数字革命）。
2. **已知文本摘要**：`Write a one sentence summary of the Lord of the Rings` → 模型直接凭训练知识作答（魔戒远征队摧毁魔戒拯救中土）。

##### 2.4.4 Composing text（p64）

- 场景：[[大语言模型]] 属**生成式 AI**——给定事实清单生成连贯文章（p64）。
- 第一版 prompt（p64）：`Write a piece on the diver watches, mentioning the following facts:` + 6 条事实（Rolex Oyster Perpetual 防水先驱；Omega 1948 年 Seamaster 首款专用潜水表；1955 年 Seamaster 创 62.5 m 潜水纪录；Rolex 1953 年首款 Submariner；Submariner 因 James Bond（至 1995）走红；1995 年起 Bond 改戴 Seamaster）。
- 第一版输出问题（p65）：篇幅过长、词汇复杂、语气太正式。

> [!warning] 原文笔误（p64–65）
> 原文事实条目写作 "Omega produced the Seamaster in 1948 as the first purpose designed diver watch was the Seamaster"——句式重复啰嗦，疑为排版/编辑笔误，语义应为"Seamaster 是 1948 年首款专为潜水设计的手表"。两处（第一版与重构版 prompt）均如此照录，复习时不必纠结语法。

**重构版结构化 prompt（p65）**——显式分节后输出完全符合预期（≤150 词）：

```
PERSONA you're a watch enthusiast, experienced in writing high quality articles for watch 
magazines for a general audience 
INSTRUCTION Write a piece on the diver watches
Facts to mention: （同上 6 条）
TONE use a sober, knowledgeable but not too formal tone and use everyday vocabulary 
OUTPUT the length of the article should be 150 words at most
```

> [!note] 原书 NOTE（p66）
> 用**命名分节**（Persona / Instruction / Facts / Tone / Output Format）结构化 prompt，能显著帮助 LLM 理解需求、产出预期文本——这是 2.6 节通用模板的雏形。

##### 2.4.5 Question answering（p66）

- 对同一 1980s 家用电脑文本提问（p66）：

```
INSTRUCTION read the following text, and tell me which home computers were popular in the 80s.
TEXT （1980s 家用电脑文本）
OUTPUT just output the names of the computers in a list
```

输出（p67）：Apple II、IBM PC、Commodore 64、Apple Macintosh（注意：Macintosh 也被列入，因为正文提到 GUI）。

- **Q/A 简写约定（p67）**：Q&A 用例太常见，多数 LLM 直接理解 `Q:` / `A:` 记号：

```
Text Java is a popular programming language that compiles code into bytecode, which is 
executed by the Java Virtual Machine (JVM) for platform-independent application development.
Q: Where is Java code executed?
A:
→ Java code is executed by the Java Virtual Machine (JVM).
```

##### 2.4.6 Reasoning（p67）

> [!warning] 推理是 LLM 仍在改进的弱项（p67）
> 简单数学推理可用：`Add the square numbers in this sequence: 19, 13, 1, 17, 4, 64, 900` → 正确识别 1、4、64、900 并求和 **969**。
> 但更难的回文任务**当场翻车**：`Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56, 232, 7` → 模型漏掉了 **99**（99 是回文），只算 1331+121+232+7=**1691**；正确答案是 1331+121+99+232+7=**1790**。这个失败案例是 2.5 节所有进阶技术的引子（p67）。

> [!info] 建议复习原书图表：第 68 页 - 表 2.1（Prompt types and examples）
> 核心结论：六种提示类型各配一条代表性模板——分类（"classify into categories"）、情感（"classify as positive/neutral/negative"）、摘要（"write a 30-word summary"）、创作（"write a piece mentioning facts"）、问答（"tell me which…"）、推理（"add the square numbers…"）；**选对类型 = 选对句式骨架**。

> [!note] 历史注脚（p67–68）
> 作者坦承该回文错误是写作早期版本模型的真实输出；新版模型已能零样本答对。书中保留错误过程是为了演示**如何用提示技术修复**（one/two-shot、提供步骤）——这正是 2.5 的教学线索。

#### 2.5 Reasoning in detail（p68）

**起点概念（p68）**：**zero-shot learning**（[[零样本学习]]）= prompt 中**不给任何示例**，仅靠指令让 LLM 完成任务；简单任务可行，复杂推理（如回文识别）不可靠。

**进阶技术演进线（以回文求和为贯穿案例）**：zero-shot 错 → one-shot 错 → two-shot 错 → 提供步骤对 ✔ → few-shot（AbraKadabra）→ CoT（strange 序列）。

##### 2.5.1 One-shot learning（p68）

给**一个**示例（p68）：

```
INSTRUCTION Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56, 232, 7
EXAMPLE 33 is a palindrome 
```

结果：模型道歉并表示重新计算，**仍漏 99，答案还是 1691**——单示例不足以教会概念（p68）。

##### 2.5.2 Two-shot learning（p69）

给**两个**示例（p69）：

```
INSTRUCTION Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56, 232, 7
Examples: 
33 is a palindrome 
44 is a palindrome 
```

结果：**依然错误**（1691，99 再次被忽略）——示例数量不是万能药，概念边界（两位重复数字也算回文）仍未传达（p69）。

##### 2.5.3 Providing steps（p69）

**破局方案：显式给出解题步骤**（p69）：

```
INSTRUCTION Sum the palindromes in this sequence: 13, 1331, 121, 73, 99, 56, 232, 7
Examples: 
33 is a palindrome 
44 is a palindrome 
Steps: 1) identify the palindromes; 2) add them up
```

输出（p69）：Step 1 正确识别 1331、121、**99**、232、7；Step 2 求和 **1790** ✔。

> [!warning] 原文笔误（p69）
> 该 prompt 原文把序列写作 `13, 1331, 121, 73, 99, 56 232, 7`——**56 与 232 之间漏了逗号**（前文各版均有逗号）。属排版笔误，照抄代码时请补上。

**关键解析（p70）**
- 类比：就像指导一位在流程某一步卡壳的同事——把步骤拆开、每步说清楚。
- 时代注脚（p70）：现在把**原始零样本** prompt 再发给 ChatGPT，已能自动分步得出 1790——推理模型（如 GPT-5 Thinking）常**自主分解问题**，无需告知步骤；但**复杂或步骤确定的场景仍应显式列出步骤**，确保 LLM 按既定顺序执行而非自创流程（自创可能出错）。
- 教训（p70）：你花大力气用提示工程教会模型的能力，可能被下一个模型版本"原生掌握"——提示工程投入要考虑时效。

##### 2.5.4 Few-shot learning（p70）

**核心考点：AbraKadabra 游戏规则（p70）**（书中未明说，由示例反推）：
- 能被 5 整除 → **Abra**；能被 7 整除 → **Kadabra**；能被 5 和 7 同时整除 → **Abra Kadabra**；都不能整除 → **None**。

**第一步：零样本试探（p70）**——`Classify the following numbers as Abra, Kadabra or Abra Kadabra: 3, 5, 8, 2, 7, 12, 13`。模型**拒绝**（不是幻觉！）：指出这些只是无规则的词，无法按数学或逻辑标准分类（p70–71）。

**第二步：few-shot prompt（p71）**——不解释规则，给 5 个格式化示例（字段间用 `//` 分隔，**不解释字段含义，信任 LLM 自己破译**）：

```
Classify the following numbers as Abra, Kadabra or Abra Kadabra:
3, 4, 5, 7, 8, 10, 11, 13, 35
Examples: 
6 // not divisible by 5, not divisible by 7 // None
15 // divisible by 5, not divisible by 7 // Abra
12 // not divisible by 5, not divisible by 7 // None
21 // not divisible by 5, divisible by 7 // Kadabra
70 // divisible by 5, divisible by 7 // Abra Kadabra
```

输出（p71）：逐条正确分类（3/4/8/11/13→None；5/10→Abra；7→Kadabra；35→Abra Kadabra），并**自己归纳出整除规则**（p71）。

> [!warning] 原文输出自相矛盾（p71）
> 书中该示例的汇总部分写为 `Abra: 5, 10, 35 / Kadabra: 7 / Abra Kadabra: 35 / None: 3, 4, 8, 11, 13`——**35 同时出现在 Abra 与 Abra Kadabra 两个类别里**；按规则（同时被 5、7 整除）35 应只归 Abra Kadabra，且其上方的逐条明细也判 35 为 Abra Kadabra。此为原文展示输出的内部矛盾（或排版讹误），复习时以逐条明细 + 规则为准。

> [!note] 原书 NOTE（p71–72）
> 类似的经典游戏是 Stack Overflow 上的"divisibility test"（被 3 整除叫 Foo、被 5 整除叫 Bar、都被整除叫 Foo Bar，mng.bz/GwzJ）——**ChatGPT 训练里见过**，零样本即可做对；所以作者自创 AbraKadabra 游戏来演示真正的 few-shot 教学。

##### 2.5.5 Implementing few-shot learning with LangChain（p72）

**第一步：硬编码版（p72）**——示例直接写死在 prompt 字符串里（模型改用 **gpt-5-mini**）：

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

输出正确（逐行 `3 \ not divisible by 5 nor by 7 \ None` 等）——但实现不理想：**示例硬编码**（p72）。

**第二步：FewShotPromptTemplate 版（p72–73，清单 2.1）**——示例与模板分离、后注入：

```python
from langchain_core.prompts.few_shot import FewShotPromptTemplate
from langchain_core.prompts.prompt import PromptTemplate

examples = [
  {"number": 6,  "reasoning": "not divisible by 5 nor by 7", "result": "None"},
  {"number": 15, "reasoning": "divisible by 5 but not by 7", "result": "Abra"},
  {"number": 12, "reasoning": "not divisible by 5 nor by 7", "result": "None"},
  {"number": 21, "reasoning": "divisible by 7 but not by 5", "result": "Kadabra"},
  {"number": 70, "reasoning": "divisible by 5 and by 7",     "result": "Abra Kadabra"}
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

输出仍正确：`3 \ not divisible by 5 nor by 7 \ None` …… `35 \ divisible by 5 and by 7 \ Abra Kadabra`（p73）。

> [!info] 建议复习原书图表：第 72 页 - 代码清单 2.1（FewShotPromptTemplate 完整实现）
> 核心结论：四个关键件——`examples`（dict 列表，数据与模板解耦）、`example_prompt`（每个示例的渲染格式）、`suffix`（真正的任务指令 + 输入占位符）、`input_variables`；换数据/换格式/换任务三者互不影响，这是"结构复用"的教科书示范。

> [!note] 两处细节变化（p72–73）
> 1. 模型从 gpt-5-nano 换成 **gpt-5-mini**（本小节起）；
> 2. 示例分隔符从 ChatGPT 版的 `//` 改成了 `\\`（template 字符串里为转义的单个反斜杠），故输出行用 `\` 分隔——两版分隔符不一致，属作者有意/无意的小改动，注意别混淆。

##### 2.5.6 Chain of Thought（p74）

**核心考点：CoT 定义（p74）**：[[思维链]]（CoT，Wei et al.，arXiv 2201.11903）= **few-shot + 给每个示例配上完整逻辑步骤** 的组合技术。

**演示任务（p74）**：自造 "strange" 序列定义——一个序列是 **strange** ⟺ ①含**至少两个奇数** 且 ②**全部奇数之和能被 3 整除**。

**零样本试探（p74）**：`Is the following sequence "strange"? 3, 4, 5, 7, 10, 18, 22, 24` → 模型承认不知道 "strange" 的定义（没开发出读心术），要求补充规则。

**CoT prompt（p74–75）**——4 个示例，每个附推理链：

```
Q: Is the following sequence "strange"?
3, 4, 5, 7, 10, 18, 22, 24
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

模型输出（p74）：3、5、7 为奇数，和为 15，15 被 3 整除 → **Strange** ✔（正确且给出思考过程）。练习建议：换数字集再试；观察序列只有一个奇数时的行为（p75）。

**In-context learning 定义框（p75）**：[[上下文学习]] = 用 **prompt 上下文内的示例**教 LLM 执行陌生任务的任何方法；常见技术：one-shot / two-shot / [[少样本学习]] / 分步指导（即 [[思维链]]）。**与微调对比**：无需 GPU、无需懂 transformer 架构，成本远低（p75）。

> [!info] 建议复习原书图表：第 75 页 - 表 2.2（In-context learning prompts）
> 核心结论：五档技术速查——zero-shot（无示例）/ one-shot（1 例）/ two-shot（2 例）/ few-shot（数例）/ CoT（数例 **且每例附完整逻辑步骤**）；选择依据 = 任务复杂度与概念陌生度。

> [!info] 建议复习原书图表：第 75 页 - "Beyond Chain of Thought" 专栏（ToT 与 ThoT）
> 核心结论：CoT 的两个继任者解决两类短板——**Tree of Thought（ToT，arXiv 2305.10601）** 让模型探索**多条推理路径**、支持评估/回溯/前瞻（Game of 24 上 GPT-4 解出率 **74% vs CoT 的 4%**）；**Thread of Thought（ThoT，arXiv 2311.08734）** 专治**混乱上下文**（无关细节干扰），系统性分解大块信息并聚焦相关细节（在 PopQA、EntityQ、多轮对话数据集上显著提升准确率）。

#### 2.6 Prompt structure（p76）

**核心考点：通用提示结构模板（p76–77）**——把本章所有元素归纳为 8 个可选节：

| 节 | 作用 | 要点 |
|---|---|---|
| Persona | 指定 LLM 扮演的角色 | 营销经理、科幻作家、技术编辑……"把期望设高" |
| Context | 详细的背景信息 | 越精确越可能对齐预期 |
| Instruction | 要求 LLM 对输入执行的动作 | 翻译/写作/改写/分类/排序/查找……必须明确 |
| Input | 具体输入内容 | 段落/问题/要点列表；可加标签（Text、Question 等） |
| Steps | 生成输出应遵循的处理步骤 | 即 2.5.3 的"提供步骤" |
| Tone | 答复语气 | 正式/非正式/机智/热情/克制/友好，可组合 |
| Output format | 期望输出格式（可选） | 未指定则默认文本；可要表格、CSV（含列名）、JSON（含属性名）等 |
| Examples | 内联"迷你训练" | 分类与推理类任务尤其有效，几个示例即可显著提质 |

> [!tip] 用法纪律（p77）
> 这是一份**检查清单，不是必填表**——按需选取相关节、自行增删；这正是本书各示例 prompt 的通用语法。

**完整示例（p77）**——含多数元素的分节 prompt：

```
PERSONA You're an experienced Large Language Model (LLM) developer and renowned speaker. 
CONTEXT You've been invited to give a keynote speech for a LLM event. 
INSTRUCTION Write the punch lines for the speech. 
INPUT Include the following facts: 
- LLMs have become mainstream with the launch of ChatGPT in November 2022
- many popular LLMs and LLM based chatbots have been launched since then, such as LLAMA-2, Falcon180B, Bard.
- LLMs becoming as popular as search engines
- many companies want to integrate LLMs in their applications
TONE Use a witty but entertaining tone.
OUTPUT FORMAT Present the text in two paragraphs of 5 lines each.
```

模型输出两段机智的演讲金句（如"ChatGPT 是摇滚巨星的返场""LLM 成了数字时代的 Beatles""公司抢着集成 LLM 像淘金热，只不过淘的是语言的金子"）（p77）。

**更可靠的结构化：XML 风格标签（p77–78）**——OpenAI 与 Anthropic 官方提示工程指南推荐，用 XML 标签标记各节：

```xml
<Persona>
You're an experienced Large Language Model (LLM) developer and renowned speaker.
</Persona>
<Context>
You've been invited to give a keynote speech for a LLM event. 
</Context>
<Instruction>
Write the punch lines for the speech. 
</Instruction>
<Input>
Include the following facts: 
- LLMs have become mainstream with the launch of ChatGPT in November 2022
- many popular LLMs and LLM based chatbots have been launched since then, such as LLAMA-2, Falcon180B, Bard.
- LLMs becoming as popular as search engines
- many companies want to integrate LLMs in their applications
</Input>
<Tone>
Use a witty but entertaining tone.
</Tone>
<OutputFormat>
Present the text in two paragraphs of 5 lines each.
</OutputFormat>
```

> [!note] 原书 NOTE（p78）
> 研究（*The Prompt Report: A Systematic Survey of Prompting Techniques*，arXiv 2406.06608）发现**显式命名 prompt 各部分通常提升效果**；但不必每节都命名——多数 LLM 能自行推断文本用途，可以只命名部分节（如 Question、Examples），其余（Context、Tone）留白。**实验出最适合你任务与模型的组合**。

**延伸资源（p78）**：promptingguide.ai/techniques、github.com/dair-ai/Prompt-Engineering-Guide 及 4 个 mng.bz 短链资源。

#### Summary（第 2 章小结，p79）

> [!note] 官方 Summary 要点（p79）
> - Prompt = 指令 + 上下文（领域知识、约束等背景信息）；清晰具体的 prompt 胜过含糊的。
> - 不同任务适配不同指令模式：分类（类别标签/情感分值）、生成（原创内容）、抽取（从文本拉事实）。
> - 输出不对时，常因 LLM 缺少该任务格式的训练样例——补 few-shot 示例或细化指令即可修复。
> - Few-shot 演示期望的响应模式：one-shot 一例、two-shot 两例……更多示例更一致但 token 更贵。
> - 标准提示组成：persona（角色）、context（背景）、instruction（任务）、input（数据）、style（语气/格式）、examples（模式）；并非每节必需。
> - 可省略、重排、扩展各节——按需加约束、输出格式规格、多步推理指令。
> - API 化提示自动化：变量注入模板 + 程序化执行，把"单次请求"扩展到"数千变体"（如从数据库/CSV 批量生成产品描述）。
> - 模板占位符：运行时替换的 `{variable_name}`——**结构与动态内容分离**。
> - LangChain 三件套：`PromptTemplate`（基本变量替换）、`FewShotPromptTemplate`（按输入相似度动态选示例）、`ChatPromptTemplate`（结构化多轮对话）。
> - CoT：让 LLM 先给分步推理再给最终答案；指令如 "Let's think step-by-step" 或显式列出推理步骤。
> - XML 标签强制分节（`<persona>`、`<context>`、`<instruction>`、`<input>`、`<examples>`）——遵循 OpenAI 与 Anthropic 提示工程指南。
> - OpenAI API 消息格式：`messages=[{"role": "system", "content": "..."}, {"role": "user", "content": "..."}]`，角色含 system / user / assistant。

#### 复习检查清单：第2章

- [ ] 1. 写出本章环境搭建的完整命令序列（venv 创建、激活、装依赖、启动 Jupyter）。
- [ ] 2. 为什么用 `getpass.getpass()` 获取 API key？多行 prompt 为什么用三引号？
- [ ] 3. 裸 OpenAI API 的最小提示执行代码包含哪些消息角色？如何从 response 对象提取正文？
- [ ] 4. `chat.completions.create` 的两个关键参数是什么？GPT-5 / mini / nano 三档怎么选？
- [ ] 5. 本书为什么主要用 Completions API 而不是 OpenAI 首选的 Responses API？Responses API 留到哪章讲？
- [ ] 6. 写出 ChatOpenAI 的最小实例化与调用代码。它与裸 API 在输入输出形态上的差异？
- [ ] 7. 为什么要 prompt 模板？Python f-string 函数版与 `PromptTemplate.from_template` 版各怎么写？
- [ ] 8. `PromptTemplate` 的占位符语法与 `format()` 的用法分别是什么？
- [ ] 9. 列出六种提示类型，各给一句代表性指令。
- [ ] 10. 标准文本分类 prompt 的三要素是什么？不写 OUTPUT 规格会发生什么？
- [ ] 11. 批量情感分析如何让输出可程序化处理？（提示：表格 + 列名）
- [ ] 12. 回文数案例中模型错在哪？错误答案与正确答案分别是多少？
- [ ] 13. zero/one/two-shot learning 分别给几个示例？回文案例中 one-shot 和 two-shot 为什么仍然失败？
- [ ] 14. "Providing steps"为什么能修复回文错误？给出的两条步骤是什么？
- [ ] 15. AbraKadabra 游戏的完整分类规则是什么？零样本时模型如何反应（幻觉还是拒绝）？
- [ ] 16. few-shot 示例的 `//` 分隔格式妙在哪里？为什么作者不用经典的 Foo/Bar 游戏？
- [ ] 17. `FewShotPromptTemplate` 的四个关键参数（examples / example_prompt / suffix / input_variables）各是什么作用？
- [ ] 18. CoT 的定义（相对 few-shot 多了什么）？"strange" 序列的判定规则是什么？
- [ ] 19. 序列 3, 4, 5, 7, 10, 18, 22, 24 是 strange 吗？写出推理过程。
- [ ] 20. ToT 与 ThoT 分别解决 CoT 的什么短板？Game of 24 上的对比数据？
- [ ] 21. 通用 prompt 结构的 8 个节是什么？哪些是可选的？
- [ ] 22. XML 标签结构化 prompt 的依据是什么？"The Prompt Report" 的结论与作者的建议？
- [ ] 23. in-context learning 的定义是什么？与微调相比成本优势体现在哪里？
- [ ] 24. OpenAI 消息格式中 system / user / assistant 三种角色各承担什么？

## Part 2 Summarization（p81）

> [!abstract] 本篇主线：信息压缩三部曲
> Part 2 的主题是「把过多的信息变成清晰、简洁、有用的东西」，演进路径为三步：
> 1. [[摘要]]技术本身（[[MapReduce]] / refine，处理超出上下文窗口或跨多文档的场景，用 [[LCEL]] 串联）
> 2. 研究摘要引擎（搜索→抓取→摘要→报告的模块化链）
> 3. 用 [[LangGraph]] 把工作流升级为 [[Agentic工作流]]（显式状态管理 + 条件分支）
>
> 这三步是后续「自主 AI Agent」的地基。

- 覆盖章节：第3章（文本摘要，p83）、第4章（研究摘要引擎，p97）、第5章（LangGraph agentic workflow，p131）
- 关键决策链：文档多不多 → 装不装得进上下文窗口 → 选 stuff / MapReduce / refine

---

### 第 3 章 Summarizing text using LangChain（p83）

> [!tip] 本章定位
> 第1章讲过 LLM 应用的三大类型：摘要引擎、聊天机器人、AI Agent。本章用 [[LangChain]]（重点是 [[LCEL]]）搭建**摘要链**，是下一章研究摘要引擎的直接前置。第2章已讲过小文档的 PromptTemplate 摘要，本章跳过，专攻复杂场景。

**本章覆盖**：
- 超出 LLM [[上下文窗口]]的大文档摘要
- 跨多文档摘要

> [!note] Chain 的定义
> Chain（链）= 一串相连接的操作，**前一步的输出是后一步的输入**——天然适合自动化摘要这类流水线任务。LCEL 中链的组件都实现 `Runnable` 接口。

#### 3.1 Summarizing a document bigger than the context window（p84）

**问题**：每个 LLM 都有最大 prompt 尺寸（[[上下文窗口]]，context window）。窗口虽在变大，但文档仍可能超限，此时用 [[MapReduce]]。

> [!note] DEFINITION：LLM context window
> 上下文窗口 = 单次 prompt 中能提供给语言模型的**最大文本量**（指令 + 上下文都算在内）。1 token ≈ 1 个词。典型数值（p85）：
>
> | 模型 | 上下文窗口 |
> |---|---|
> | GPT-3.5 | 16,000 tokens |
> | GPT-4 / Claude 3 | 100,000 tokens |
> | GPT-5 / Gemini | > 1,000,000 tokens |

**通用策略**：切分成块（[[文档分块]]）→ 每块各出摘要（map）→ 把中间摘要合并出最终摘要（reduce）。分块依赖 tokenizer（把文本切成 token，再按指定大小分组），本章用 tiktoken 包的 `TokenTextSplitter`（OpenAI 开发的分词器）。

**项目环境搭建**（p85）：
```bash
md ch03 && cd ch03
python -m venv env_ch03
.\env_ch03\Scripts\activate
pip install -r requirements.txt    # tiktoken, notebook, langchain
jupyter notebook                    # 新建 03-summarization_examples.ipynb
```

> [!info] 建议复习原书图表：第 84 页 - 图 3.1
> 一句话概括：大文档 → Splitter 切块 → map 对每个 chunk 摘要 → reduce 把所有 chunk 摘要合并成最终摘要；
> 核心结论是**「切分-映射-归约」三段式让任意长文档都能被有限上下文窗口的 LLM 处理**。

##### 3.1.1 Chunking the text into Document objects（p85）

示例语料：Project Gutenberg 的《Moby Dick》文本文件。

```python
with open("./Moby-Dick.txt", 'r', encoding='utf-8') as f:
    moby_dick_book = f.read()
```

> [!warning] 成本红线（数字要记住）
> - 教学版 `Moby-Dick.txt` 只有 5 章，约 **18,000 tokens**，跑几次不贵。
> - 完整版 `Moby-Dick_ORIGINAL_EXPENSIVE.txt` ≈ 300,000 词 ≈ **350,000 tokens**。
> - GPT-5 价格 **$1.25/百万 tokens** → 全文跑一次 ≈ **$0.37**。
> - 换 GPT-5-nano（**$0.05/百万 tokens**）→ ≈ **$0.015**，便宜 25 倍。
> - 每次执行含 LLM 调用的链都会计费；测试次数多就进一步缩减文本。

本章为了模拟「上下文窗口小于模型」的场景，按 **约 3,000 tokens/块** 切分（更细的分块策略在第8章展开）。

##### 3.1.2 Split（p86）

导入与准备：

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

切分链（LCEL 管道写法）：

```python
text_chunks_chain = (
    RunnableLambda(lambda x:
        [
            {'chunk': text_chunk}
            for text_chunk in
               TokenTextSplitter(chunk_size=3000,
                                 chunk_overlap=100).split_text(x)
        ]
    )
)
```

> [!note] 关键机制：Runnable / RunnableLambda
> - LangChain 链的组件都实现 **`Runnable`** 接口——一个抽象 Python 类，定义组件如何接收输入、处理、返回输出。
> - **`RunnableLambda`** 把任意 Python callable 包装成 Runnable，无需单独写类即可加入链。此处它接收字符串 `x`，交给 `split_text()` 切块，并给每块包上 `{'chunk': ...}` 字典。
> - `chunk_overlap=100`：块间保留 100 token 重叠，缓解边界信息丢失。

##### 3.1.3 Map（p87）

map 链：对每个文档块跑同一个摘要 prompt，各块**独立并行**处理。

```python
summarize_chunk_prompt_template = """
Write a concise summary of the following text, and include the main details.
Text: {chunk}
"""
summarize_chunk_prompt = PromptTemplate.from_template(summarize_chunk_prompt_template)
summarize_chunk_chain = summarize_chunk_prompt | llm

summarize_map_chain = (
    RunnableParallel(
        {'summary': summarize_chunk_chain | StrOutputParser()}
    )
)
```

- 管道符 `|`：把前一个组件的输出作为后一个的输入（prompt → llm → StrOutputParser）。
- `StrOutputParser()` 把模型响应转成干净的纯文本字符串。

> [!note] RunnableParallel
> 类似 RunnableLambda，但作用于**序列**：对序列中每个元素并行执行内部链。喂给它一组 chunk，每个 chunk 被并行摘要。

> [!note] DEFINITION：MapReduce（p87-88）
> MapReduce 是两步式大数据处理模型：
> 1. **map**：把数据拆成小子集，每个子集被**同一个函数独立**处理，返回按 key 分组的结果列表；
> 2. **reduce**：按 key 把 map 结果**聚合**成单一结果。
> 最终输出 = key–value 对列表（key 来自 map，value 来自 reduce 聚合）。

##### 3.1.4 Reduce（p88）

reduce 链：把 map 产出的各块摘要合并成单一字符串再摘要。比 map 略多一步预处理（拼接）：

```python
summarize_summaries_prompt_template = """
Write a concise summary of the following text,
which joins several summaries, and include the main details.
Text: {summaries}
"""
summarize_summaries_prompt = PromptTemplate.from_template(summarize_summaries_prompt_template)

summarize_reduce_chain = (
    RunnableLambda(lambda x:
        {'summaries': '\n'.join([i['summary'] for i in x])}
    )
    | summarize_summaries_prompt
    | llm
    | StrOutputParser()
)
```

关键点：lambda 先用 `'\n'.join(...)` 把 map 输出的多个 `{'summary': ...}` 字典拼成一个字符串，填入 `{summaries}` 占位符。

##### 3.1.5 MapReduce combined chain（p88）

把三条链拼成一条总链：

```python
map_reduce_chain = (
   text_chunks_chain
   | summarize_map_chain.map()
   | summarize_reduce_chain
)
```

> [!warning] 易错点：`.map()` 不能省
> `summarize_map_chain.map()` 是**并行处理各 chunk 的关键**——没有 `.map()`，`RunnableParallel` 不会对输入列表逐元素展开执行，整个并行摘要失效。

##### 3.1.6 MapReduce execution（p89）

```python
summary = map_reduce_chain.invoke(moby_dick_book)
```

输出示例（节选）：摘要正确覆盖了 Ishmael 出海动机、New Bedford 住宿、The Spouter Inn 遇见 Queequeg、两人从戒备到建立友谊等主线细节——说明 chunk → 中间摘要 → 最终摘要的信息保真路径可行。

> [!warning] 运行期两大坑
> 1. **成本随文本长度线性上升**——想省钱先缩短输入。
> 2. **免费额度会撞 429**：`RateLimitError: Error code: 429 - 'You exceeded your current quota...'`。解法：OpenAI API 页面 → Settings > Billing → 充值至少 **$5**。

#### 3.2 Summarizing across documents（p89）

**场景转变**：不再是「一篇超长文」，而是「多个来源（Wikipedia 网页 + Word/PDF/TXT 本地文件）的洞见合并」。流程与 MapReduce 相似（图 3.2）：每个来源载入为一个 [[Document]] 对象 → map 各自摘要 → reduce 合并。

> [!info] 建议复习原书图表：第 90 页 - 图 3.2
> 一句话概括：跨文档 MapReduce 时序图——Loader 把 Web/Word/PDF/TXT 各来源载入为 Document，map 转 Document 摘要，reduce 归并成单摘要；
> 核心结论是**跨文档摘要与单文档 MapReduce 共用同一 map→reduce 骨架，只是把「切分」换成了「加载」**。

> [!info] 建议复习原书图表：第 91 页 - 图 3.3
> 一句话概括：refine 技术时序图——先摘要第一个 Document，之后每一步把「当前摘要 + 下一个文档」一起送 LLM 精炼；
> 核心结论是**refine 是迭代式滚动摘要，与 MapReduce 的并行归约是两条对偶路线**。

> [!note] MapReduce vs refine 选型（本章核心对比）
>
> | 维度 | [[MapReduce]] | [[refine]] |
> |---|---|---|
> | 处理方式 | 各块独立并行摘要，再 reduce | 逐个文档**串行**滚动精炼当前摘要 |
> | 上下文保留 | 有内容损失（可接受时选它） | 每个 chunk 的核心都被完整吸收 |
> | 速度/成本 | 并行快、token 少 | 串行慢、总 token 多 |
> | 适用 | 大文本量、允许损失 | 要求每部分要点都进最终摘要 |

##### 3.2.1 Creating a list of Document objects（p91）

- 超长文档场景：先切块，**每块视作一个文档**；
- 跨文档场景：**无需切分**，一开始就是一组现成文档，每个来源用对应的 DocumentLoader 生成 Document。
- 示例数据集：意大利南部 Cilento 海岸的希腊殖民地 **Paestum**（约公元前 500 年），四个来源 = Wikipedia 页面 + TXT/DOCX/PDF 各一。

##### 3.2.2 Wikipedia content（p91）

通用 `WebBaseLoader` 可以抓网页，但 LangChain 还提供针对特定站点的 loader：`IMSDbLoader`（电影剧本库）、`AZLyricsLoader`（歌词站）、`WikipediaLoader`（维基百科）。

```python
from langchain.document_loaders import WikipediaLoader
wikipedia_loader = WikipediaLoader(query="Paestum", load_max_docs=2)
wikipedia_docs = wikipedia_loader.load()
```

> [!warning] WikipediaLoader 会「顺藤摸瓜」
> 文章内超链接（如 National Archeological Museum of Paestum、Lucania、Lucanians、Hera/Athena 神庙）也会被抓取加载，所以返回的是 **Document 列表而非单个 Document**。`load_max_docs=2` 就是为了控制摘要成本。

##### 3.2.3 File-based content（p92）

Paestum 子文件夹三份文件：
- `Paestum-Britannica.docx` —— 大英百科内容（依赖 docx2txt 包）
- `PaestumRevisited.pdf` —— 斯德哥尔摩大学硕士论文节选（仅 4 页；完整版 `PaestumRevisited-StocholmsUniversitet.pdf` 同目录）（依赖 pypdf 包）
- `Paestum-Encyclopedia.txt` —— Encyclopedia.com 内容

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

> [!warning] 变量名用复数的含义
> loader **永远返回文档列表**（即使只有一个元素），所以是 `word_docs` 而非 `word_doc`。这也是为什么后续可以直接用 `+` 拼接列表。

> [!note] 为什么 Moby-Dick 用 Python 读文件而这里用 TextLoader？
> Moby 场景需要**手动控制 token 数**以匹配 LLM prompt 限制，所以要自己切块、自己构造 Document；这里只需整篇加载，交给 loader 即可。

##### 3.2.4 Creating the Document list（p93）

```python
all_docs = wikipedia_docs + word_docs + pdf_docs + txt_docs
```

四源合并为一个 Document 列表，随后用 refine 技术摘要。

> [!tip] 举一反三：UnstructuredLoader / DirectoryLoader
> - `UnstructuredLoader`：一个 loader 吃多种文件类型（Word/PDF/TXT…）。
> - `DirectoryLoader`：内部用 UnstructuredLoader，**一次加载同文件夹下不同格式文件**。
> - 安装：`pip install "unstructured[all-docs]"`。
> - 练习：用这两者重建 Paestum 三份文档。全部 loader 清单见 https://mng.bz/EwmR 。

##### 3.2.5 Progressively refining the final summary（p93）

准备 LLM（同前，`gpt-5-nano`），然后两条链 + 一个循环函数：

```python
doc_summary_template = """Write a concise summary of the following text:
{text}
DOC SUMMARY:"""
doc_summary_prompt = PromptTemplate.from_template(doc_summary_template)
doc_summary_chain = doc_summary_prompt | llm

refine_summary_template = """
You must produce a final summary from the current refined summary
which has been generated so far and from the content of an
additional document.
This is the current refined summary generated so far:
{current_refined_summary}
This is the content of the additional document: {text}
Only use the content of the additional document if it is useful,
otherwise return the current full summary as it is."""
refine_summary_prompt = PromptTemplate.from_template(refine_summary_template)
refine_chain = refine_summary_prompt | llm | StrOutputParser()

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
```

要点拆解：
1. **refine prompt 的防护句**："Only use the content of the additional document if it is useful, otherwise return the current full summary as it is"——无用文档不会污染已有摘要。
2. **循环即滚动状态机**：`current_refined_summary` 从空串起步，每轮与新文档 `doc.page_content` 一起 invoke `refine_chain`，结果回写为下一轮的当前摘要。
3. 返回值带 `intermediate_steps`，可观察摘要逐轮演化（如从 Wikipedia 首轮摘要逐步吸收 Britannica/论文/百科内容）。
4. 输出示例中 final_summary 正确给出：Paestum 位于 Tyrrhenian 海岸 Magna Graecia、约公元前 600 年由 Sybaris 移民建立、原名 Poseidonia、以三座保存完好的多立克神庙（约 550–450 BC）闻名等硬事实。

#### 3.3 Summarization flowchart（p95）

> [!info] 建议复习原书图表：第 95 页 - 图 3.4
> 一句话概括：摘要技术选型流程图；
> 核心结论是**两个决策点——「单文档还是多文档」和「装不装得进上下文窗口」——就能唯一确定 stuff / MapReduce / refine 的选择**。

决策表（由图 3.4 展开）：

| 场景 | 装得进上下文窗口？ | 推荐技术 |
|---|---|---|
| 单文档 | 是 | Stuff prompt（整篇塞进一个 prompt） |
| 单文档 | 否 | Split + [[MapReduce]] |
| 多文档 | 是 | Stuff prompt（全部塞一个 prompt） |
| 多文档 | 否 | MapReduce（量大、求快）或 [[refine]]（求每篇要点齐全） |

> [!warning] 图 3.4 的读法注意
> 单文档且超窗时流程图给的是 MapReduce「或 refine」；多文档超窗时同样两者可选。区分二者的**不是文档数量，而是你对完整性 vs 速度/成本的取舍**——正文（p96）与图注一致，不要误记成「多文档只能 refine」。

#### Summary（p96）

> [!note] 本章小结关键句
> - 文本摘要把文档压成保留关键信息的短版本：执行报告、文章摘要、内容预览。按文档数量与大小分层：单短文档直接 prompting，中等长度用 chaining，超窗大语料用 MapReduce 或 Refine。
> - LangChain **Document 对象**包裹原始文本 + 元数据（来源、页码、时间戳），让溯源信息贯穿整条处理管线。
> - MapReduce 适合超窗文档（如 100 页报告）且并行速度优先；refine 每步都能看到「当前摘要 + 下一块」，保留更多上下文但串行、token 总量更高。
> - 模板：`PromptTemplate.from_template(template_string)`；管道：`summarize_chunk_chain = summarize_chunk_prompt | llm`。
> - 并行 map：定义 `summarize_map_chain` 后用 `.map()` + `RunnableParallel` 同时作用于所有 chunk。

#### 复习检查清单：第3章

- [ ] 1. 什么是 chain？它在摘要自动化中为什么是理想结构？
- [ ] 2. 上下文窗口的定义是什么？GPT-3.5 / GPT-4 / GPT-5 的窗口各多大（数量级）？
- [ ] 3. 文档超出上下文窗口时的三段式标准策略是什么？每段各做什么？
- [ ] 4. tokenizer 在分块中扮演什么角色？本章用的具体类和包是什么？
- [ ] 5. `TokenTextSplitter(chunk_size=3000, chunk_overlap=100)` 两个参数各是什么含义？为何要有 overlap？
- [ ] 6. Runnable 接口定义了什么？RunnableLambda 与 RunnableParallel 各解决什么问题？
- [ ] 7. 写出 MapReduce 组合链的 LCEL 代码骨架（text_chunks_chain | map.map() | reduce）。
- [ ] 8. `summarize_map_chain.map()` 中的 `.map()` 去掉会发生什么？
- [ ] 9. reduce 链为什么比 map 链多一个 RunnableLambda 前置步骤？它做了什么？
- [ ] 10. map 阶段各 chunk 的 prompt 是同一个还是各自不同？为什么这符合 MapReduce 模型定义？
- [ ] 11. 用 MapReduce 概念定义说出 map 步骤和 reduce 步骤各自的输入/输出。
- [ ] 12. 运行 map_reduce_chain 遇到 429 RateLimitError 的两种处理办法是什么？
- [ ] 13. 教学 vs 完整版 Moby Dick 各约多少 token？用 GPT-5 与 GPT-5-nano 摘要完整版各花多少钱？
- [ ] 14. 跨文档摘要与单大文档摘要在流程上的唯一差别是什么（切分 vs 加载）？
- [ ] 15. 为什么 WikipediaLoader 返回 Document 列表？`load_max_docs=2` 控制什么？
- [ ] 16. Docx2txtLoader / PyPDFLoader / TextLoader 分别依赖哪些第三方包？
- [ ] 17. 为什么 loader 返回的变量名总用复数？
- [ ] 18. Moby-Dick 用 Python `open()` 读而 Paestum.txt 用 TextLoader 读，原因是什么？
- [ ] 19. UnstructuredLoader 与 DirectoryLoader 的区别是什么？DirectoryLoader 内部用什么？
- [ ] 20. refine 技术的循环状态机中，「状态」是哪个变量？每轮 LLM 收到哪两部分输入？
- [ ] 21. refine prompt 里防止无用文档污染摘要的关键句是什么？
- [ ] 22. `refine_summary()` 返回的 `intermediate_steps` 有什么复习/调试价值？
- [ ] 23. MapReduce 与 refine 在完整性、速度、token 成本三个维度上如何取舍？
- [ ] 24. 图 3.4 的两个决策点是什么？写出 4 种场景对应的推荐技术。
- [ ] 25. 为什么说「多文档超窗 → refine」并不准确？选 refine 的真正判据是什么？
- [ ] 26. Document 对象除了文本还带什么？为什么管线中要保留它们？

---

### 第 4 章 Building a research summarization engine（p97）

> [!tip] 本章定位
> 在第3章摘要技术之上，构建一个**全自动研究摘要引擎**：接收用户问题 → 生成多路 web 搜索 → 抓取网页 → 逐页摘要 → 汇编成结构化研究报告。实现两版：先易读的顺序执行版（4.6），再用 [[LCEL]] 重写为并行链版（4.7）。本章同时是 [[LCEL]] 的进阶实战（RunnableParallel / .map() / RunnablePassthrough）。

**本章覆盖**：研究摘要引擎原理、搜索/摘要的提示工程、把流程拆成 LangChain 链、子链接成主链、并行处理的高级 LCEL。

#### 4.1 Overview of a research summarization engine（p98）

**人工痛点**：研究一个主题（NBA 球员 / 旅游地 / 股票）= 搜索 → 筛结果 → 读页面 → 记笔记 → 汇总。

> [!info] 建议复习原书图表：第 98 页 - 图 4.1
> 一句话概括：半自动方案时序图——用户自己搜索、把每个搜索结果粘贴给 ChatGPT 摘要、再让 ChatGPT 汇编总报告；
> 核心结论是**人工充当「调度器」，LLM 只做摘要和汇编，自动化空间全部在调度层**。

> [!info] 建议复习原书图表：第 99 页 - 图 4.2
> 一句话概括：全自动引擎 8 步时序——研究请求 → 引擎 web 搜索 → 搜索引擎 API 返回结果 → LLM 摘要 → 汇编研究报告 → 返回用户；
> 核心结论是**把人工调度替换为程序编排后，引擎 = 搜索 API + HTML 解析 + LLM 调用三件套的自动组合**。

构建顺序：先实现 web searching 与 [[网络抓取]]，再配 LLM 客户端，最后集成为 Python 应用（先可执行程序，日后可包成 REST API）。

#### 4.2 Setting up the project（p99）

- IDE 假设：VS Code + 微软官方 Python 扩展（也可 PyCharm）。
- 建目录 `C:\Github\building-llm-applications\ch04` → VS Code File > Open Folder → Terminal > New Terminal。
- Windows 首次需放行脚本执行：`Set-ExecutionPolicy -ExecutionPolicy AllSigned -Scope CurrentUser`（一次即可）。
- 虚拟环境：`python -m venv env_ch04` → `.\env_ch04\Scripts\activate`；PowerShell 提示 untrusted publisher 时输入 `A`（Always run）。
- 依赖包：`langchain, langchain_openai, langchain_community, requests, bs4, duckduckgo-search, ddgs`（`pip install -r requirements.txt`）。

自定义调试配置 `launch.json`（保证 F5 运行/调试都用 env_ch04 的解释器）：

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

> [!warning] 平台差异
> macOS/Linux 下 `"python"` 字段要改为 `"${workspaceFolder}/env_ch04/bin/python"`。

#### 4.3 Implementing the core functionality（p101）

对照图 4.2，引擎需要三个底层能力：web 搜索、网页文本提取、LLM 客户端初始化（外加一个 JSON 转换小工具）。

##### 4.3.1 Implementing web searching（p101）

用 LangChain 的 [[DuckDuckGo]] 搜索 wrapper（`results` 方法返回对象列表，每个对象在 `"link"` 属性中带结果 URL）。`web_searching.py`：

```python
from langchain_community.utilities import DuckDuckGoSearchAPIWrapper
from typing import List

def web_search(
    web_query: str,
    num_results: int) -> List[str]:
    return [r["link"]
        for r in DuckDuckGoSearchAPIWrapper().results(
            web_query, num_results)]
```

测试（`web_searching_try.py`，F5 运行，F10 逐行）：

```python
from web_searching import web_search
result = web_search(
    web_query = "How many titles did Michael Jordan win?",
    num_results=5)
print(result)   # 输出 5 个 URL 的列表
```

> [!note] 为什么选 DuckDuckGoSearchAPIWrapper
> LangChain 还提供 `TavilySearchResults` 和 `GoogleSearchAPIWrapper`，但都需要 API key；**DuckDuckGo wrapper 免 key**，最适合教学。

##### 4.3.2 Implementing web scraping（p102）

用 [[Beautiful Soup]] 抓取网页。`web_scraping.py`（Listing 4.1）：

```python
import requests
from bs4 import BeautifulSoup

def web_scrape(url: str) -> str:
    try:
        headers = {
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

关键设计点：
1. **必须带 User-Agent 请求头**，否则 Wikipedia 直接拒绝请求（反爬）。
2. `timeout=15` 防止请求悬挂。
3. `soup.get_text(separator=" ", strip=True)` 把整页 HTML 抽成纯文本。
4. 失败路径**返回错误字符串而非抛异常**——让上层流水线继续处理其余页面。
5. 实测输出里大量导航菜单/页脚噪音——**不用清洗，交给 LLM 自己提取相关部分**。

##### 4.3.3 Instantiating the LLM client（p103）

`.env`（ch04 根目录）：`OPENAI_API_KEY=<YOUR_OPENAI_KEY>`。`llm_models.py`：

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import os

load_dotenv()                          # 从 .env 加载环境变量
openai_api_key = os.getenv("OPENAI_API_KEY")  # 取出 key

def get_llm():
    return ChatOpenAI(openai_api_key=openai_api_key,
                 model_name="gpt-5-nano")
```

##### 4.3.4 JSON to Python object converter（p104）

`utilities.py`：把 LLM 输出的 JSON 文本转成 Python 字典/列表；**JSON 畸形时返回空字典**而非崩溃：

```python
import json

def to_obj(s):
    try:
        return json.loads(s)
    except Exception:
        return {}
```

#### 4.4 Enhancing the architecture with query rewriting（p104）

**改进点**：不把原始研究问题直接丢给搜索引擎，而是**先让 LLM 把它改写成多个搜索查询**——即 [[查询重写]]（query rewriting / multiple query generation），与增强 RAG 检索的技术同源（后续章节展开）。

[[查询重写]]的收益：
1. 澄清含糊/歧义查询
2. 修正会误导搜索引擎的语法/拼写错误
3. 给过短查询补充上下文
4. **把复杂问题拆成多个简单查询**（核心收益），为综合报告提供多角度素材

实例：`"How many titles did Michael Jordan win?"` → 让 LLM 生成 3 个查询：
1. "Michael Jordan NBA championships total"
2. "List of NBA titles won by Michael Jordan"
3. "Michael Jordan basketball career championships count"

> [!info] 建议复习原书图表：第 105 页 - 图 4.3
> 一句话概括：图 4.2 的复现（作者为讲解方便重印）；
> 核心结论是**引入查询重写前的基础架构要熟记于心，修订版（图 4.4）只是在此之上加一个 LLM 前置步骤**。

> [!info] 建议复习原书图表：第 106 页 - 图 4.4
> 一句话概括：加入查询重写后的修订架构——研究请求 → LLM 改写成 n 个搜索 → 并行/逐个搜索 → 摘要 → 报告；
> 核心结论是**架构只增加了一个「请求重写」LLM 步骤，其余流程不变，但搜索质量与覆盖面显著提升**。

> [!warning] 代价与对策
> 查询变多 → 顺序执行时**响应时间线性增长**（4 次搜索 ≈ 4 倍时长）。对策是并行化（4.7 节用 LCEL 实现）。本章先做顺序版。

#### 4.5 Prompt engineering（p106）

在组装 4.3 的积木前，先造三类 prompt：搜索查询生成、单页摘要、最终报告。

##### 4.5.1 Crafting web search prompts（p106）

**设计思想**：按问题领域给 LLM 一个**人设（persona）**来生成更专业的查询，如金融问题配 "experienced finance analyst AI assistant"。而人设本身也由一个 **few-shot prompt 动态选择**。

`prompts.py` 之 ASSISTANT_SELECTION_INSTRUCTIONS（Listing 4.2，节选）：

```python
ASSISTANT_SELECTION_INSTRUCTIONS = """
You are skilled at assigning a research question to the correct
research assistant.
...（规则说明）...
Examples:
Question: "Should I invest in Apple stocks?"
Response:
{{
    "assistant_type": "Financial analyst assistant",
    "assistant_instructions": "You are a seasoned finance analyst AI
    assistant. Your primary goal is to compose comprehensive, astute,
    impartial, and methodically arranged financial reports...",
    "user_question": {user_question}
}}
Question: "what are the most interesting sites in Tel Aviv?"
Response: {{ "assistant_type": "Tour guide assistant", ... }}
Question: "Is Messi a good soccer player?"
Response: {{ "assistant_type": "Sport expert assistant", ... }}
------
Now that you have understood all the above, select the correct
research assistant for the following question.
Question: {user_question}
Response:
"""
ASSISTANT_SELECTION_PROMPT_TEMPLATE = PromptTemplate.from_template(
    template=ASSISTANT_SELECTION_INSTRUCTIONS)
```

两大特征：**few-shot**（3 个示例教 LLM 输出格式）+ **要求 JSON 输出**（便于 `to_obj` 转 dict）。

> [!warning] 模板里 `{{ }}` 双花括号的含义
> `PromptTemplate` 会把单花括号视为变量占位符；示例 JSON 必须写成 `{{...}}` 转义，才会在渲染后变成字面 `{...}`，只有 `{user_question}` 是真正的注入点。漏写双花括号是初学者高频错误。

WEB_SEARCH_INSTRUCTIONS（Listing 4.3）：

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
    template=WEB_SEARCH_INSTRUCTIONS)
```

- `{assistant_instructions}` 由上一步的选择结果填充；
- 每个查询对象里**冗余携带 `user_question`**——保证 user_question 在整条管线中随数据流动、随时可用（链条式代码的关键设计）。

##### 4.5.2 Crafting summarization prompts（p109）

SUMMARY_INSTRUCTIONS（Listing 4.4）——**问答式摘要**，比普通摘要更聚焦：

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
    template=SUMMARY_INSTRUCTIONS)
```

降级策略：页面答不了该查询时退回普通摘要，并强制保留事实、数字、统计。

##### 4.5.3 Research report prompt（p109）

RESEARCH_REPORT_INSTRUCTIONS（Listing 4.5，改编自开源项目 [[GPT Researcher]]）：

```python
RESEARCH_REPORT_INSTRUCTIONS = """
You are an AI critical thinker research assistant. Your sole
purpose is to write well written, critically acclaimed,
objective and structured reports on given text.
Information:
--------
{research_summary}
--------
Using the above information, answer the following question
or topic: "{user_question}" in a detailed report --
The report should focus on the answer to the question,
should be well structured, informative,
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
    template=RESEARCH_REPORT_INSTRUCTIONS)
```

> [!note] 报告 prompt 的五个硬约束
> 1. 至少 **1,200 词**、尽量用尽所给信息；2. **Markdown 语法**；3. 必须给出**具体有效的观点**（不许空泛结论）；4. 文末列**去重的来源 URL**；5. **APA 格式**。「this is very important to my career」这类强调句对输出质量有可测的提升。

#### 4.6 Initial implementation（p110）

顺序执行版 `research_engine_seq.py`，按图 4.4 流程逐步落地，刻意**易读优先**（并行化留给 4.7）。

##### 4.6.1 Importing functions and prompt templates（p110）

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

##### 4.6.2 Setting constants and input variables（p111）

```python
NUM_SEARCH_QUERIES = 2
NUM_SEARCH_RESULTS_PER_QUERY = 3
RESULT_TEXT_MAX_CHARACTERS = 10000

question = 'What can I see and do in the Spanish town of Astorga?'
```

> [!warning] 常量的成本账（示例数字）
> 4 搜索 × 5 结果 = 20 页 × 约 2,000 tokens ≈ 40,000 tokens。GPT-5 mini 输出价约 **$0.00005 / 1,000 输出 token** → 一次研究请求 ≈ **$0.002**。搜索数与每搜索结果数直接决定报告的**准确性与多样性**，也直接决定账单，设值前先做预算。

##### 4.6.3 Instantiating the LLM client（p111）

```python
llm = get_llm()
```

##### 4.6.4 Generating the web searches and collecting the results（p111）

第一步：选助手拿指令（在 `llm = get_llm()` 行打断点，VS Code Run & Debug / Ctrl-Shift-D，Variables 面板或 Debug Console 检查变量）：

```python
assistant_selection_prompt = ASSISTANT_SELECTION_PROMPT_TEMPLATE.format(user_question=question)
assistant_instructions = llm.invoke(assistant_selection_prompt)
assistant_instructions_dict = to_obj(assistant_instructions.content)
```

实际输出（Astorga 问题）→ `assistant_type: "Tour guide assistant"`；token_usage：completion 82 + prompt 432 = 514。**有效信息在 `.content` 属性里**，`to_obj` 转成 Python dict。

第二步：生成搜索查询：

```python
web_search_prompt = WEB_SEARCH_PROMPT_TEMPLATE.format(
    assistant_instructions=assistant_instructions_dict['assistant_instructions'],
    num_search_queries=NUM_SEARCH_QUERIES,
    user_question=assistant_instructions_dict['user_question'])
web_search_queries = llm.invoke(web_search_prompt)
web_search_queries_list = to_obj(
    web_search_queries.content.replace('\n', ''))
```

输出示例：`[{'search_query': 'Astorga attractions', 'user_question': ...}, {'search_query': 'Astorga history', 'user_question': ...}]`。

> [!warning] 细节：`replace('\n', '')`
> LLM 有时会在 JSON 数组中输出换行导致 `json.loads` 失败，先删掉 `\n` 再 `to_obj`，是这类 JSON 解析的常见补救。

第三步：执行搜索并**展平（flatten）**：

```python
searches_and_result_urls = [{
    'result_urls': web_search(
       web_query=wq['search_query'],
       num_results=NUM_SEARCH_RESULTS_PER_QUERY),
    'search_query': wq['search_query']}
    for wq in web_search_queries_list]

search_query_and_result_url_list = []
for qr in searches_and_result_urls:
    search_query_and_result_url_list.extend([{
        'search_query': qr['search_query'],
        'result_url': r}
        for r in qr['result_urls']])
```

展平后每条记录 = 一个 (search_query, result_url) 对（2 查询 × 3 结果 = 6 条），为逐 URL 抓取做准备。

##### 4.6.5 Scraping the web results（p113）

```python
result_text_list = [{
    'result_text': web_scrape(
        url=re['result_url'])[:RESULT_TEXT_MAX_CHARACTERS],
    'result_url': re['result_url'],
    'search_query': re['search_query']}
    for re in search_query_and_result_url_list]
```

- `[:RESULT_TEXT_MAX_CHARACTERS]` 截断到 10,000 字符，控制 prompt 体积与费用。
- 输出的 `result_text` 实测满是站点导航噪音（"Main menu… Donate… Create account…"），照 4.3.2 的结论交给 LLM 过滤。

##### 4.6.6 Summarizing the web results（p114）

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

每条记录保留 summary + URL + query 三元组（URL 供报告引用，query 供溯源）。

> [!warning] 原文数字前后不一致
> 正文说该列表「a list of nine dictionaries」（9 条），但按 `NUM_SEARCH_QUERIES=2 × NUM_SEARCH_RESULTS_PER_QUERY=3` 的设定与前后示例（6 条字典）推断应为 6 条。以代码与常量为准，疑为原书残留旧配置的笔误。

##### 4.6.7 Generating the research report（p115）

先字符串化每条摘要再拼接：

```python
stringified_summary_list = [
    f'Source URL: {sr["result_url"]}\nSummary: {sr["text_summary"]}'
        for sr in result_text_summary_list]
appended_result_summaries = '\n'.join(stringified_summary_list)

research_report_prompt = RESEARCH_REPORT_PROMPT_TEMPLATE.format(
    research_summary=appended_result_summaries,
    user_question=question
)
research_report = llm.invoke(research_report_prompt)
```

运行整个脚本约 1 分钟，输出 Markdown 报告（含 `# Introduction` / `# Historical and Cultural Significance` 等章节，正确提到罗马城墙、15 世纪大教堂（哥特/文艺复兴/巴洛克混合）、高迪设计的新哥特式主教宫、Camino de Santiago 两条路线交汇等事实）。

> [!tip] 版本局限 → 下一节动机
> 顺序版正确但慢：若 10 搜索 × 10 结果，耗时大幅增加。解药 = LCEL 并行化（4.7）。

#### 4.7 Reimplementing the research summary engine in LCEL（p117）

[[LCEL]] 把 web 搜索、抓取、摘要等组件组织成**链/管线**，附带高级特性：

> [!note] LCEL 四大收益
> 1. **Fallback**——错误处理时可加降级动作；
> 2. **并行执行**——独立组件同时跑；
> 3. **执行模式**——同步写好后可切 streaming / batch / 异步；
> 4. **LangSmith tracing**——升级后自动记录执行步骤，便于调试监控。
>
> 链遵循 **Runnable 协议**：必须实现 `invoke()` / `stream()` / `batch()` 及各自的异步版本；框架组件（PromptTemplate、JsonOutputFunctionsParser 等）都遵守该标准。

> [!info] 建议复习原书图表：第 118 页 - 图 4.5
> 一句话概括：链式引擎总架构——四个 mini-chain（Assistant Instructions / Web Searches / Search and Summarization / Research Report）组装进主 Web Research chain；
> 核心结论是**「每个处理步骤 = 一条 mini-chain，主链只做编排」的分层设计让复杂工作流可组合、可并行**。

> [!info] 建议复习原书图表：第 118 页 - 图 4.6
> 一句话概括：Search and Summarization chain 内部由 Search Results URL chain、Search Results Text and Summary chain、Joined Summaries chain 三个子链组成；
> 核心结论是**复合链可以继续嵌套复合链，LCEL 的组合单位是递归的**。

> [!info] 建议复习原书图表：第 119 页 - 图 4.7
> 一句话概括：并行化架构图——Web Searches chain 的每个搜索各起一个 Search and Summarization 实例（1-a/1-b/1-c…），每个 URL 再各起一个 Text and Summary 实例；
> 核心结论是**并行发生在两层：搜索级（chain.map() on search_and_summarization_chain）与 URL 级（chain.map() on text_and_summary_chain）**。

##### 4.7.1 Assistant Instructions chain（p119）

第一版 `chain_1_1.py`（最小链）：

```python
from llm_models import get_llm
from prompts import ASSISTANT_SELECTION_PROMPT_TEMPLATE
from langchain_core.output_parsers import StrOutputParser

assistant_instructions_chain = (
    ASSISTANT_SELECTION_PROMPT_TEMPLATE | get_llm()
)
```

`chain_try_1_1.py` 直接 `invoke(question)` 得到 AIMessage（content + response_metadata 含 token_usage）。**有效信息在 content，需手工取**。

第二版 `chain_1_2.py`（生产级）：

```python
from llm_models import get_llm
from utilities import to_obj
from prompts import ASSISTANT_SELECTION_PROMPT_TEMPLATE
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

assistant_instructions_chain = (
    {'user_question': RunnablePassthrough()}
    | ASSISTANT_SELECTION_PROMPT_TEMPLATE
    | get_llm() | StrOutputParser() | to_obj
)
```

三个增强点：
1. **`RunnablePassthrough()`** 把外部输入（一个字符串）显式绑进 `{'user_question': ...}` 字典——比隐式自动匹配更稳，且 user_question 后续要反复用；
2. **`StrOutputParser()`** 自动从 AIMessage 的 content 属性抽取文本；
3. **`to_obj`** 直接作为链组件，输出即 Python dict。

##### 4.7.2 Web Searches chain（p121）

`chain_2_1.py`（Listing 4.6）：

```python
from llm_models import get_llm
from utilities import to_obj
from prompts import WEB_SEARCH_PROMPT_TEMPLATE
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

前置 RunnableLambda 负责把上一链输出的 dict 整形为 prompt 模板需要的字段（并注入常量 `NUM_SEARCH_QUERIES`）。

测试技巧（Listing 4.7）：**mock 输入**——手写字符串版的 assistant instructions，`to_obj` 转 dict 后 invoke，验证本链行为与上下游解耦：

```python
web_searches_list = web_searches_chain.invoke(assistant_instruction_dict)
# → [{'search_query': 'Things to do in Astorga Spain', ...}, ...]
```

> [!tip] mock 输入测试法
> 给中间链喂手造的上游输出样本，可以单独调试每条 mini-chain，这是分模块开发复合链的标准工作法。

##### 4.7.3 Search and Summarization chain（p122）

按图 4.6 拆三个子链：Search Result URLs chain、Search Result Text and Summary chain、Joined Summaries chain。

**SEARCH RESULT URLS CHAIN**（`chain_3_1.py`）：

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

一个 lambda 同时做两件事：调 `web_search()` + 把输出整形为「每 URL 一条 dict，且继承 search_query / user_question」的列表（上下文继续随数据流动）。

**SEARCH RESULT TEXT AND SUMMARY CHAIN**（`chain_4_1.py`，Listing 4.10）：

```python
from llm_models import get_llm
from web_scraping import web_scrape
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableLambda, RunnableParallel
from prompts import SUMMARY_PROMPT_TEMPLATE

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
            'text_summary': SUMMARY_PROMPT_TEMPLATE
               | get_llm() | StrOutputParser(),
            'result_url': lambda x: x['result_url'],
            'user_question': lambda x: x['user_question']
        }
    )
    | RunnableLambda(lambda x:
        {
            'summary':
               f"Source Url: {x['result_url']}\nSummary: {x['text_summary']}",
            'user_question': x['user_question']
        }
    )
)
```

三段式结构：
1. RunnableLambda：抓网页并截断，透传 URL / query / question；
2. RunnableParallel：**摘要链与两个纯透传 lambda 共享同一输入、同时执行**——`text_summary` 走 LLM，`result_url` / `user_question` 无损穿过；
3. 尾部 lambda：把 URL 与摘要拼成 `Source Url: ...\nSummary: ...` 字符串（报告引用格式在此就定型）。

> [!info] 建议复习原书图表：第 126 页 - 图 4.8
> 一句话概括：增强版 Search and Summarization 图——URL chain 产出 URL #1/#2/#3，各触发一个并行 Text and Summary 实例产出 Summary #1/#2/#3，Joined Summary 汇成一个文本块；
> 核心结论是**`.map()` 让「一个 URL = 一个链实例」的扇出并行成为一行代码的事**。

**ASSEMBLING THE SEARCH AND SUMMARIZATION CHAIN**（`chain_5_1.py`，Listing 4.12）：

```python
from llm_models import get_llm
from prompts import RESEARCH_REPORT_PROMPT_TEMPLATE
from chain_1_2 import assistant_instructions_chain
from chain_2_1 import web_searches_chain
from chain_3_1 import search_result_urls_chain
from chain_4_1 import search_result_text_and_summary_chain
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableLambda

search_and_summarization_chain = (
    search_result_urls_chain
    | search_result_text_and_summary_chain.map() # parallelize for each url
    | RunnableLambda(lambda x:
        {
            'summary': '\n'.join([i['summary'] for i in x]),
            'user_question': x[0]['user_question'] if len(x) > 0 else ''
        })
)
```

- `.map()`：URL 级并行（每个 dict 一个链实例）。
- **Joined Summaries 子链被直接内联**在主管道里而非独立成链：`'\n'.join` 合并所有摘要，`x[0]['user_question'] if len(x) > 0 else ''` 空列表防护后取回 user_question。

##### 4.7.4 Web Research chain（p127）

> [!info] 建议复习原书图表：第 127 页 - 图 4.9
> 一句话概括：Web Research chain 全景——Assistant Instructions → 多个 Web Search（#1、#2）→ 每个搜索扇出多个 Search and Summarization 实例 → Joined Summary → Research Report；
> 核心结论是**主链 = 搜索级 map() 的再次应用，与 URL 级 map() 构成双层并行架构**。

Listing 4.13（追加在 `chain_5_1.py`）：

```python
web_research_chain = (
    assistant_instructions_chain
    | web_searches_chain
    | search_and_summarization_chain.map() # parallelize for each web search
    | RunnableLambda(lambda x:
       {
           'research_summary': '\n\n'.join([i['summary'] for i in x]),
           'user_question': x[0]['user_question'] if len(x) > 0 else ''
        })
    | RESEARCH_REPORT_PROMPT_TEMPLATE | get_llm() | StrOutputParser()
)
```

测试（Listing 4.14）：

```python
from chain_5_1 import web_research_chain
question = 'What can I see and do in the Spanish town of Astorga?'
web_research_report = web_research_chain.invoke(question)
print(web_research_report)
```

输出为符合 prompt 要求的 Markdown 报告（Introduction / History of Astorga / Top Attractions…），历史事实如罗马定居点 Asturica Augusta 建于公元前 14 年、先后被西哥特人/摩尔人/基督徒统治等均正确落地。

> [!tip] 与 4.6 顺序版的本质区别
> 数据流完全相同，但两处 `.map()`（搜索级、URL 级）把线性耗时压成扇出并行；`RunnablePassthrough` / 透传 lambda 保证上下文字段全程随行——这就是「编排交给 LCEL，业务留在 mini-chain」的收益。

> [!note] 灵感来源：GPT Researcher
> 本引擎思想源自开源项目 **GPT Researcher**（https://github.com/assafelovic/gpt-researcher）：支持多搜索引擎与多 LLM，带 memory / compression 等特性，但**未用 LCEL**。作者把其核心功能改写为 LCEL 链用于教学；建议跑一遍该项目学习 web UI 集成等工程化内容。

#### Summary（p129）

> [!note] 本章小结关键句
> - 典型工作流：接受研究问题 → LLM 推理转成多路定向搜索查询 → 逐页抽取+摘要 → 合成统一报告；三核心操作（搜索 API / HTML 解析 / LLM 调用）**各自独立处理错误**。
> - 提示工程覆盖三阶段：查询生成（宽问题→定向词）、内容摘要（抽事实数字）、报告生成（带引用的综合结论）。
> - LCEL 管道符 `|` 串接；`RunnableParallel({...})` 同输入并发多操作；`.map()` 对列表逐元素并发；`RunnableLambda` 包装普通函数；`RunnablePassthrough` 保留输入同时旁路生成新值。
> - Runnable 协议方法：`.invoke()` / `.stream()` / `.batch()` + 异步版本。
> - 模块化建链（查询生成、URL 抓取、内容提取、摘要各自独立）再组合，是干净可维护的架构。

#### 复习检查清单：第4章

- [ ] 1. 研究摘要引擎替代人工的完整工作流有哪几步？三核心操作是什么？
- [ ] 2. 图 4.1 与图 4.2 的本质差异是什么（谁在做调度）？
- [ ] 3. 为什么选 DuckDuckGoSearchAPIWrapper 而非 Tavily/Google wrapper？
- [ ] 4. `web_scrape()` 为什么必须带 User-Agent 请求头？还有哪三个健壮性设计？
- [ ] 5. 抓取文本满是导航噪音，本书为什么选择不清洗？
- [ ] 6. `to_obj()` 在 JSON 畸形时返回什么？为什么不抛异常？
- [ ] 7. 查询重写的四大收益是什么？其中「核心收益」是哪条？
- [ ] 8. 查询重写带来什么性能问题？本章分几步解决？
- [ ] 9. ASSISTANT_SELECTION prompt 的两大设计特征是什么？三个 few-shot 示例分别对应什么领域？
- [ ] 10. prompt 模板中 `{{ }}` 与 `{ }` 的区别是什么？为什么示例 JSON 要双花括号？
- [ ] 11. WEB_SEARCH prompt 为什么每个查询对象里冗余携带 user_question？
- [ ] 12. SUMMARY prompt 的降级策略是什么？强制保留哪类信息？
- [ ] 13. RESEARCH_REPORT prompt 有哪五个硬约束（词数/格式/观点/来源/APA）？
- [ ] 14. 顺序版三个常量各控制什么？4×5 搜索的 token 与成本账怎么算？
- [ ] 15. 为什么 `web_search_queries.content` 要先 `replace('\n','')` 再转对象？
- [ ] 16. 为什么要做「(query, urls) → (query, url)」的展平？用什么代码模式实现？
- [ ] 17. 抓取结果为何截断到 10,000 字符？
- [ ] 18. 原文说 result_text_summary_list 有 9 条字典，与常量设定矛盾，正确应该是几条？如何识别这类笔误？
- [ ] 19. LCEL 的四大收益（Fallback/并行/执行模式/LangSmith）分别是什么？
- [ ] 20. Runnable 协议要求实现哪些方法？同步与异步版本？
- [ ] 21. chain_1_1 升级到 chain_1_2 增加了哪三个组件？各解决什么问题？
- [ ] 22. `RunnablePassthrough()` 在 Assistant Instructions chain 中的作用是什么？
- [ ] 23. `StrOutputParser()` 从 AIMessage 的哪个属性取文本？
- [ ] 24. Web Searches chain 前置 RunnableLambda 的整形职责有哪些？
- [ ] 25. mock 输入测试法怎么用？它为什么能解耦上下游？
- [ ] 26. Search Result Text and Summary chain 的三段式结构各做什么？RunnableParallel 里两个透传 lambda 的意义？
- [ ] 27. Joined Summaries 逻辑为什么内联而不是独立成链？空列表防护怎么写？
- [ ] 28. 整个引擎的并行发生在哪两层？分别用哪个运算符触发？
- [ ] 29. `web_research_chain` 从输入字符串到输出报告，数据形态经历哪几次变换？
- [ ] 30. 本项目灵感来自哪个开源项目？它比本书实现多了哪些特性、少了什么？

---

### 第 5 章 Agentic workflows with LangGraph（p131）

> [!tip] 本章定位
> LLM 应用正从「单轮 prompt–response」走向「结构化多步流程」。本章引入 [[Agentic工作流]]（agentic workflow）：LLM 在**预定义组件 + 显式状态管理**的框架内编排多步流程——强调可靠、透明、可复现；LLM 只在清晰边界内做决策。更自主的 agent 架构留到后续章节（part 5，第11–14章）。

**本章覆盖**：agentic workflow 与 agent 概览、[[LangGraph]] 基础与状态管理、从 LangChain 链迁移到 agentic workflow。

#### 5.1 Understanding agentic workflows and agents（p132）

LLM 驱动的 agent 类系统有**两种核心设计模式**（术语常被混用，必须分清）：

| 模式 | 定义 | 流程 | LLM 角色 |
|---|---|---|---|
| [[Agentic工作流]]（workflow） | 按**固定序列的预定义步骤**引导应用 | 静态（static flow） | 从**预定义选项中做选择**，帮系统完成任务与管理流程 |
| Agent | 超越任务执行：推理、决策、**动态决定下一步** | 动态（dynamic flow） | 基于可用工具与演化上下文实时选择并组合工具 |

> [!note] tool 的定义
> tool（工具）通常指**返回或处理数据的函数**。

> [!info] 建议复习原书图表：第 132 页 - 图 5.1
> 一句话概括：Workflow（Router → text-to-SQL / text-to-API 处理器 → 答案合成器，静态流）vs Agent（动态流自选工具组合）对比图；
> 核心结论是**两者都靠 LLM 驱动行为，分水岭在「LLM 在固定选项里选」还是「LLM 动态生成流程」**。

##### 5.1.1 Workflows（p133）

Workflow 用 LLM 从有限选项中挑下一步，典型实现两种模式：

> [!info] 建议复习原书图表：第 133 页 - 图 5.2
> 一句话概括：Controller-Worker（控制器给 text-to-SQL / text-to-API / 答案合成三个 worker 按序派活）与 Router（路由器按上下文把任务直接分给正确 worker）两种工作流模式图；
> 核心结论是**Controller-Worker = LLM 当「指挥」按序编排多 worker；Router = LLM 当「分流器」一步定向，都是静态流**。

本章聚焦 workflow：把第4章的 web research 应用从 LangChain 改造成 LangGraph 的 agentic workflow。

##### 5.1.2 Agents（p134）

Agent 用 LLM：感知数据 → 推理 → 决定动作 → 达成目标。高级 agent 还保留跨交互**记忆**、构建**动态工作流**、从反馈中学习。与固定 prompt–response 的区别：agent 基于**实时数据与可用工具生成新流程**。多工具 agent 与多 agent 系统在 part 5（第11–14章）展开。

##### 5.1.3 When to use agent-based architectures（p134）

- workflow 与 agent 概念紧密相关、常重叠，**没有截然的分界线**。
- 共同的最佳适用信号：任务需拆小步、需基于前步结果决策、需访问外部工具/数据、需在长交互中维持上下文。
> [!warning] 取舍提醒
> 只有当用例**真正受益于显式状态管理与动态控制**时才上 agentic 架构——收益要与增加的复杂度平衡。推荐延伸阅读 Anthropic《Building Effective Agents》（https://mng.bz/lZ0o）。

##### 5.1.4 Agent development frameworks（p134）

| 框架 | 特点 | 代价/短板 |
|---|---|---|
| AutoGPT | 全自主、目标驱动、极少监督 | 任务一致性易出问题 |
| CrewAI | 协作式多 agent「专业团队」，模板可社区共享 | — |
| **LangGraph** | 基于**图执行**的有状态、持久化 agentic workflow | 强大但需更多技术功底 |
| LlamaIndex | 知识检索见长 | 范围窄于通用 agent 框架 |
| Microsoft Autogen | 高度可定制的多 agent 对话 | 学习曲线陡 |
| Microsoft Semantic Kernel | 主打 memory 与 planning，与 Azure 集成好 | — |
| n8n / LangFlow | 可视化界面 + 大量集成，非开发者友好 | 高级推理需额外组件 |
| OpenAI Agent SDK / Google ADK | 流线型多 agent / agentic workflow API | — |

#### 5.2 LangGraph basics（p135）

[[LangGraph]] 构建在 LangChain 之上，管理**带分支路径、有状态处理、步骤间清晰转换**的复杂 agentic workflow。核心词汇：
- **节点（node）**：单个任务（生成文本、调 API、分析数据）；
- **边（edge）**：连接任务的有向路径；
- **状态（state）**：在节点间移动、每步更新的信息。

> [!note] LangGraph 与 LangChain 的关系（考点）
> **LangGraph 不是 LangChain 的替代品，而是扩展**：LangChain 提供**积木**（LLM、embeddings、retrievers），LangGraph 提供**蓝图**（把这些积木连成结构化、有状态的复杂系统）。

要用好 LangGraph 需掌握三件事：图的核心组件（节点/边）、状态如何流动、**条件边**如何控制行为。

#### 5.3 Moving from LangChain chains to LangGraph（p135）

LangChain 的线性链 `chain = (prompt_template | llm | output_parser)` 在复杂应用下有四个失效场景：
1. 任务需要**分叉成不同路径**；
2. 需要**根据新信息重复步骤**；
3. 需要**跨多步管理状态**；
4. 多个流程需要**并行**。

LangGraph 的四个对策：
1. **显式状态管理**——一致地定义与追踪数据（记忆与推理的前提）；
2. **条件分支**——按前步结果走不同路径，决策更顺滑；
3. **循环（cyclical）工作流**——重复任务直到满足条件，逐步精炼结果；
4. **图结构可视化**——数据流一目了然，更容易 trace 与修复问题。

适用场景：多步推理、任务规划、长对话上下文管理、研究任务协调、业务流程自动化。

#### 5.4 LangGraph core components（p136）

> [!info] 建议复习原书图表：第 136 页 - 图 5.3
> 一句话概括：LangGraph 核心组件图——强类型状态 `ResearchState` 流经各节点（`def select_assistant`、`def generate_search_queries`、`def perform_web_searches`、`def evaluate_relevance`、`def write_report`），边构成节点间的有向数据流（部分带条件路径）；
> 核心结论是**「一个 TypedDict 状态 + 一组 Python 函数节点 + 有向边（含条件边）」就是 LangGraph 应用的全部地基**。

- 每个应用的心脏是**状态对象**（如 `ResearchState`）：用 Python `TypedDict` 定义，保证组件间数据结构化、可类型检查。
- 节点 = 处理单元（生成查询、调 API、摘要、变换数据），通常是 Python 函数。
- **条件边**：按运行时状态定义动态执行路径；配合**入口点**与**结束条件**，完全掌控图从哪开始、怎么推进、何时结束。

##### 5.4.1 StateGraph structure（p137）

`StateGraph` 类定义建模工作流的图：

```python
from langgraph.graph import StateGraph
from typing import TypedDict

class ResearchState(TypedDict):
    input_query: str
    intermediate_result: str
    final_output: str

graph = StateGraph(ResearchState)   # 用状态类型建图
```

##### 5.4.2 State management and typing（p137）

与链式方法的**隐式/松散状态**不同，LangGraph 强制**显式、强类型**状态，工作流更健壮、可预测。扩展版状态：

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

节点收当前 state，返回**合并进整体状态**的更新：

```python
def process_node(state: dict) -> dict:
    result = do_something(state["input_data"])
    return {"output_data": result}   # 返回 state 更新（非全量替换）
```

##### 5.4.3 Node functions and edge definitions（p138）

节点函数模式（读 state → 处理 → 返回更新）：

```python
def generate_search_queries(state: dict) -> dict:
    """Generate search queries based on user question."""
    question = state["user_question"]
    queries = llm_generate_queries(question)
    return {"search_queries": queries}

graph.add_node("generate_queries", generate_search_queries)  # 注册节点
```

**普通边**（线性转移）：

```python
graph.add_edge("generate_queries", "perform_searches")
```

**条件边**（用函数按状态选下一节点）：

```python
def should_refine_queries(state: dict) -> str:
    if len(state["search_results"]) < 2:
        return "refine_queries"
    else:
        return "summarize_results"

graph.add_conditional_edge("perform_searches", should_refine_queries)
```

> [!warning] 条件边的返回值约定
> 路由函数**必须返回字符串**，且要匹配条件边映射表里的选项名（见 5.5.3 的 `add_conditional_edges(..., {选项: 节点名})` 完整写法）。返回别的值会路由失败。

##### 5.4.4 Entry points and end conditions（p138）

```python
graph.set_entry_point("parse_question")        # 入口

from langgraph.graph import END
graph.add_edge("write_final_report", END)      # 终点：到达 END 即停止并返回最终 state
```

（Summary 补充：也可用 `START` 常量标记起点；`compile()` 会校验图结构。）

#### 5.5 Turning the web research assistant into an AI agent（p138）

**案例目标**：把第4章 LangChain 版 web research assistant 升级为 agent 化系统——新增**相关性评估**：若摘要中相关者 **不足 50%**，流程**回流**重新生成搜索查询；足够则照常写报告。这种动态控制在纯 LangChain 里非常别扭，正好论证迁移到 LangGraph 的必要性。

> [!note] 循环与终止条件（本案例的 agentic 精髓）
> - **循环**：`evaluate_search_relevance → (不达标) → generate_search_queries → perform_web_searches → summarize_search_results → evaluate_search_relevance …`
> - **终止**：① 相关性达标 → 走 `write_research_report`；② 迭代数达到上限 **3 次** → 强制走 `write_research_report`（用手头结果出报告，防死循环）。

##### 5.5.1 Original LangChain implementation overview（p139）

原实现的五步：选助手 → 生成查询 → 搜索收 URL → 抓取摘要 → 编报告。核心代码（Listing 5.1 节选）：

```python
assistant_instructions_chain = (
    {'user_question': RunnablePassthrough()}
    | ASSISTANT_SELECTION_PROMPT_TEMPLATE
    | get_llm() | StrOutputParser() | to_obj
)
web_searches_chain = (
    # ...input processing...
    | WEB_SEARCH_PROMPT_TEMPLATE
    | get_llm() | StrOutputParser() | to_obj
)
web_research_chain = (
    assistant_instructions_chain
    | web_searches_chain
    | search_and_summarization_chain.map()
    | RunnableLambda(lambda x: # ...process results...
    | RESEARCH_REPORT_PROMPT_TEMPLATE
    | get_llm() | StrOutputParser()
)
```

线性链的四大局限：
1. **流程僵硬线性**，难以按中间结果动态调整（如「相关摘要 < 50% 就重造查询」很难写）；
2. **错误处理困难**——无显式状态，难跟踪/管理失败；
3. **状态无显式管理**，跨步维持上下文复杂；
4. **调试困难**——复杂流程里说不清哪一环、为什么失败。

##### 5.5.2 Identifying components for conversion（p140）

识别 6 个节点（每个节点 = 一个单一职责组件）：

| 节点 | 职责 |
|---|---|
| Assistant Selector | 按用户问题选研究助手类型 |
| Query Generator | 由用户输入生成搜索查询 |
| Web Searcher | 执行搜索、收集 URL |
| Content Summarizer | 抓取并摘要网页内容 |
| **Relevance Evaluator** | 评估摘要是否足够相关，决定继续还是重新查询 |
| Report Writer | 汇编最终研究报告 |

流程控制核心 = 条件路由函数 **`route_based_on_relevance`**：检查搜索结果相关性与当前迭代次数——相关性不足且未达上限 → 重新生成查询并重复搜索+评估；**达到最大迭代次数 → 用现有结果照常出报告**。每个组件都要定义三样东西：**输入状态 / 处理逻辑 / 状态更新**。

##### 5.5.3 Step-by-step transformation process（p140）

**STEP 1：定义状态**（Listing 5.2）——复合状态 + 内层类型：

```python
from typing import List, Dict, Any, TypedDict, Optional

class AssistantInfo(TypedDict):
    assistant_type: str
    assistant_instructions: str
    user_question: str

class SearchQuery(TypedDict):
    search_query: str
    user_question: str

class SearchResult(TypedDict):
    result_url: str
    search_query: str
    user_question: str
    is_fallback: Optional[bool]

class SearchSummary(TypedDict):
    summary: str
    result_url: str
    user_question: str
    is_fallback: Optional[bool]

class ResearchReport(TypedDict):
    report: str

class ResearchState(TypedDict):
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

> [!note] 状态设计的门道
> - 每个内层 TypedDict（`SearchQuery` / `SearchResult` / `SearchSummary`…）对应一种管线数据形态，与第4章链间流动的 dict 一一呼应——**迁移不是重造数据，而是给数据上类型**。
> - 控制字段单独建模：`should_regenerate_queries`（评估结论）与 `iteration_count`（循环保险丝）是为**条件路由**服务的。
> - 清晰的状态定义减少歧义、简化调试。

**STEP 2：组件转节点函数**（Listing 5.3，节选两例；其余同构）：

```python
def select_assistant(state: dict) -> dict:
    """Select the appropriate research assistant."""
    user_question = state["user_question"]
    prompt = ASSISTANT_SELECTION_PROMPT_TEMPLATE.format(
        user_question=user_question)
    response = get_llm().invoke(prompt)
    assistant_info = parse_assistant_info(response.content)  # 解析响应
    return {"assistant_info": assistant_info}                # 返回状态更新

def generate_search_queries(state: dict) -> dict:
    """Generate search queries based on the question."""
    assistant_info = state["assistant_info"]
    user_question = state["user_question"]
    prompt = WEB_SEARCH_PROMPT_TEMPLATE.format(
        assistant_instructions=assistant_info["assistant_instructions"],
        user_question=user_question,
        num_search_queries=3)
    response = get_llm().invoke(prompt)
    search_queries = parse_search_queries(response.content)
    return {"search_queries": search_queries}
```

> [!warning] 与第4章的配置差异
> 此处节点内 `num_search_queries=3`（第4章顺序版/LCEL 版常量为 2）。两章是同一应用的不同实现阶段，配置不必然同步——复现时以所用版本的代码为准。

> [!warning] 关于「REPL 调试」
> 本部分原文（p131–146）未出现 REPL 调试相关内容；第4章讲的是 **VS Code 断点调试**（F5 运行、F10 单步、Variables/Debug Console 面板）。若需 LangGraph 交互式调试，官方另有 REPL 支持，但不属于本书原文，不在此编造。

**STEP 3：定义图结构**（Listing 5.4）——节点 + 边 + 条件边 + 入口：

```python
from langgraph.graph import StateGraph, END

graph = StateGraph(ResearchState)

graph.add_node("select_assistant", select_assistant)
graph.add_node("generate_search_queries", generate_search_queries)
graph.add_node("perform_web_searches", perform_web_searches)
graph.add_node("summarize_search_results", summarize_search_results)
graph.add_node("evaluate_search_relevance", evaluate_search_relevance)
graph.add_node("write_research_report", write_research_report)

def route_based_on_relevance(state):
    iteration_count = state.get("iteration_count", 0) + 1
    state["iteration_count"] = iteration_count
    if iteration_count >= 3:                       # 终止条件②：达迭代上限
        return "write_research_report"
    if state.get("should_regenerate_queries", False):  # 终止条件①：不达标→循环
        return "generate_search_queries"
    return "write_research_report"

graph.add_edge("select_assistant", "generate_search_queries")
graph.add_edge("generate_search_queries", "perform_web_searches")
graph.add_edge("perform_web_searches", "summarize_search_results")
graph.add_edge("summarize_search_results", "evaluate_search_relevance")
graph.add_edge("write_research_report", END)

graph.add_conditional_edges(
    "evaluate_search_relevance",
    route_based_on_relevance,
    {
        "generate_search_queries": "generate_search_queries",
        "write_research_report": "write_research_report"
    }
)

graph.set_entry_point("select_assistant")
```

> [!note] 循环与终止的代码落点（本案例最重要的 10 行）
> - **循环**：`evaluate_search_relevance` 只有**出边是条件边**（没有普通出边），`should_regenerate_queries=True` 时路由回 `generate_search_queries`，形成闭环。
> - **终止**：`route_based_on_relevance` 每次被调用先 `iteration_count + 1`；`>= 3` 直接强制出报告——**上限兜底优先于相关性判断**，保证不死循环。
> - `add_conditional_edges` 第三个参数是「返回值 → 节点名」的映射表，函数返回字符串必须命中其中一项。

**STEP 4：编译并运行图**（Listing 5.5）：

```python
app = graph.compile()          # 编译：校验图结构，生成可执行应用

initial_state = {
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
result = app.invoke(initial_state)
final_report = result["final_report"]
```

要点：初始 state **显式列出全部字段**（含控制参数）；`compile()` 先校验结构；`invoke` 返回最终 state，从 `final_report` 字段取结果。示例问题换成 Astorga 的罗马浴场（roman spas）——一个可能需要多轮查询精炼的「冷门」主题，正好检验循环机制。

##### 5.5.4 Code comparison and benefits realized（p144）

LangGraph 相对线性链的七大收益：
1. **显式状态管理**——状态清晰定义并流经每个节点，数据处理透明可靠；
2. **模块化组件**——每节点单一任务，测试/调试/维护简单；
3. **清晰的流程控制**——图结构直观呈现执行顺序与数据流；
4. **更容易调试**——节点边界明确，错误出在哪、什么数据导致一目了然；
5. **更强的错误处理**——每节点可自带错误处理策略，互不影响；
6. **条件流控**——按相关性评估动态改道（重查 vs 写报告），纯 LangChain 难以实现；
7. **未来可扩展**——增删节点对全局改动极小。

#### Summary（p145）

> [!note] 本章小结关键句（p145-146）
> - Agentic workflow 按序执行预定义步骤；agent 动态选工具、按中间结果或错误调整路径。
> - LangGraph 用**有向图**建工作流：节点=处理函数，边=转移，**条件边**按运行时状态路由；研究助手案例靠它决定「继续搜索还是汇编结果」。
> - 状态管理用**类型化状态对象**，节点读写；**状态对单节点不可变（返回增量更新）、全图累积**。
> - `StateGraph(ResearchState)` 建图；`add_node("name", fn)` 加节点（节点函数尽量**纯函数**）；`add_edge` 连有向流；`set_entry_point`（或 `START`）定起点；`add_edge(node, END)` 定终点；**`app = graph.compile()` 编译后才可执行**。
> - 条件边：`add_conditional_edges("src", router_fn, {"opt1": "node1", "opt2": "node2"})`，router 返回**字符串**须命中选项。
> - **LangGraph 扩展而非取代 LangChain**——LangChain 组件（LLM、retrievers、embeddings）继续作为节点内积木。
> - LangGraph 保留执行历史与中间状态：可检查推理路径、从 checkpoint 重放、从历史决策分叉——这些在简单链里很难做到。

#### 复习检查清单：第5章

- [ ] 1. agentic workflow 与 agent 的定义各是什么？两者的分水岭在哪？
- [ ] 2. 「LLM 在预定义选项中做选择」描述的是哪种模式？它强调哪三个性质？
- [ ] 3. Controller-Worker 与 Router 两种 workflow 模式的区别是什么？
- [ ] 4. tool 在本书语境下的定义是什么？
- [ ] 5. workflow/agent 的最佳适用信号有哪四条？什么时候**不该**上 agentic 架构？
- [ ] 6. 列举至少 5 个 agent 开发框架及其定位/短板（含 LangGraph 的定位）。
- [ ] 7. LangGraph 中节点、边、状态分别是什么？各举一例。
- [ ] 8. 「LangGraph 不是 LangChain 的替代而是扩展」——积木与蓝图的比喻怎么对应两者？
- [ ] 9. LangChain 线性链在哪四种场景下失效？LangGraph 的四个对策分别是什么？
- [ ] 10. 写出 StateGraph 最小骨架：TypedDict 状态 + 建图语句。
- [ ] 11. 节点函数的输入/输出约定是什么？返回的是全量状态还是增量更新？
- [ ] 12. 条件边的路由函数必须返回什么类型？与映射表的关系是什么？
- [ ] 13. 入口点和终点分别怎么设置？END / START 常量的作用是什么？
- [ ] 14. 本案例的循环由哪条边构成？两条终止条件分别是什么（相关性、迭代上限）？
- [ ] 15. `route_based_on_relevance` 中 `iteration_count` 为什么在函数内自增？上限检查为什么放在相关性检查之前？
- [ ] 16. ResearchState 里的 `should_regenerate_queries` 与 `iteration_count` 各自服务于什么机制？
- [ ] 17. `add_conditional_edges` 的三个参数各是什么？
- [ ] 18. `graph.compile()` 做什么？为什么必须在 invoke 之前调用？
- [ ] 19. 初始 state 为什么要显式列出全部字段（包括 None 与 0/False）？
- [ ] 20. `app.invoke(initial_state)` 返回什么？如何取出最终报告？
- [ ] 21. LangGraph 版相对 LangChain 线性链的七大收益是什么？
- [ ] 22. 「状态对单节点不可变但全图累积」是什么意思？与增量更新如何呼应？
- [ ] 23. LangGraph 保留执行历史带来哪三个能力（检查/重放/分叉）？
- [ ] 24. 本案例与第4章实现相比，`num_search_queries` 取值有何不同？遇到这类不一致应如何处理？
- [ ] 25. 本书原文中是否出现「REPL 调试」？第4章讲的调试方式是什么？
- [ ] 26. 为什么说「相关性 < 50% 就回流重查」这种控制在纯 LangChain 中实现会很别扭？

---

## 复习检查清单（Part 2 总览）

- [ ] 1. Part 2 三章的演进主线是什么（摘要技术 → 研究引擎 → agentic 工作流）？
- [ ] 2. MapReduce / refine / stuff / 查询重写 / 条件边 / 状态图，各自解决本篇的哪个具体问题？
- [ ] 3. 从「固定 LCEL 链」到「LangGraph 图」，架构上多出的三种能力是什么？
- [ ] 4. 用户问题 → 最终研究报告的完整数据流，能在白板上画出 4.7 版与 5.5 版两种形态吗？

## 阶段索引：Part 2 相关概念

- [[LangChain]]
- [[LangGraph]]
- [[LCEL]]
- [[MapReduce]]
- [[文档分块]]
- [[StateGraph]]
- [[条件边]]
- [[Agentic工作流]]
- [[网络抓取]]
- [[摘要]]
- [[查询重写]]
- [[上下文窗口]]
- [[Runnable]]
- [[RunnableParallel]]

## Part 3 Q&A chatbots（p147）

> [!abstract] 本篇主线
> Part 3 从「信息摘要」转向「回答有意义的问题」，核心是 [[RAG]]（Retrieval-Augmented Generation）：让 LLM 在大型或私有知识库上做问答。RAG 组合三个关键组件——**向量存储（vector store）+ 检索器（retriever）+ 语言模型（LLM）**——先按语义相关性定位信息，再合成有依据（grounded）的答案，而不是仅依赖模型内部知识。
> 学习路径：先用直接 API 从零手写 RAG 各部件（第 6 章）→ 再换用 LangChain 的模块化 RAG 组件 + LangSmith 追踪调试（第 7 章）→ 最终得到一个能跨多源推理、处理后续问题（follow-up）、保持对话上下文的 [[问答机器人]]。

本篇的三个递进目标（p147）：

1. **理解内部机制**：手工实现文档摄取（ingest）、[[嵌入模型|嵌入]]（embedding）、基于语义相似度（而非关键词匹配）的检索，建立直觉。
2. **引入框架抽象**：用 LangChain 的模块化 RAG 组件简化开发、便于维护。
3. **可观测性**：用 [[LangSmith]] 监控、追踪、调试机器人推理的每一步，看清答案如何形成、为何返回某些结果。

> [!tip] 复习建议
> 本篇的价值在于「知道何时用直接 API 保持极简、何时用 LangChain 换取速度/模块化/可观测性」——这是后续构建智能体（主动帮用户查找并理解信息）的基础。

---

### 第 6 章 RAG fundamentals with ChromaDB（p149）

> [!abstract] 第 6 章主线
> 本章覆盖两个核心概念：**语义搜索（semantic search）**与 **RAG**。最终交付物：用 OpenAI（LLM）+ ChromaDB（[[向量数据库]]）的直接 API 实现一个基础 RAG 架构；第 7 章在此之上构建完整的 Q&A chatbot。
> 本章覆盖：① 用 RAG 架构实现语义搜索；② 理解 vector store 及其功能；③ 用 ChromaDB + OpenAI 实现 RAG。

术语澄清（p149–150）：semantic search、Q&A over documents、querying a knowledge base 三者在本书中基本同义混用；RAG 是驱动语义搜索系统的**设计模式**。

#### 6.1 Semantic search（p150）

> [!note] 定义：Semantic search（语义搜索）
> **按含义搜索信息**：理解查询的含义，从文档存储中检索与查询含义最接近的文档片段，并（可选地）生成自然语言答案。
> 与传统关键词搜索的区别：关键词搜索在**字面不匹配时失效**；语义搜索即使查询与结果**一个词都不共享**也能返回相关结果（例：查询 "feline animals" 能命中含 cat / lion / tiger 的块，即使文中没有 "feline" 一词，见 p157）。

[[语义搜索]]与摘要（summarization）、代码生成并列，是 LLM 最流行的用例之一，也是 LLM 与生成式 AI 热潮的关键驱动应用（p150）。

##### 6.1.1 A basic Q&A chatbot over a single document（p150）

最简场景：对**单个文档**提问（如把 Britannica 关于 Paestum 的文本整段贴给 ChatGPT）。三个组成要素（p150）：

| 要素 | 职责 |
|---|---|
| Document | 承载待搜索/待抽取信息的文本 |
| Prompt | 封装用户问题 + context（文档）|
| LLM-based chatbot | 把 prompt 发给 LLM，LLM 理解问题与上下文、选取相关信息、合成答案 |

两个关键定义（p150）：
- **Context**：prompt 中与用户问题一起提供的文本/信息，用于组织答案。
- **Synthesize（合成）**：基于问题 + 上下文生成答案。

> [!info] 建议复习原书图表：第 151 页 - 图 6-1
> 核心结论：最简 Q&A 流程是「(1) 用户提交含文档+问题的 prompt → (2) 初步答案 → (3) 用户追问更具体的问题 → (4) 更准确的答案」四步循环；**追问能逐步逼近完整答案**是这一模式的核心价值。

实测过程（p151–154，用 Britannica 的 Paestum 文本问 ChatGPT）：

1. 问「Paestum 有几座神庙、谁建的、什么建筑风格」→ 答对了 3 座多立克（Doric）神庙（Athena/Ceres、Hera I/Basilica、Hera II/Neptune），但**漏答了谁建的**。
2. 追问「你忘了回答谁建的」→ 正确补答：约公元前 600 年来自 Sybaris 的希腊殖民者建立 Poseidonia（后改名 Paestum）。**无需重发全文**——ChatGPT 记住了初始文本。
3. 问「Paestum 遗址是否被 UNESCO 认可」→ 原文没有该信息，ChatGPT 用自有知识答对了（1998 年入选世界遗产）。
4. 问「三座神庙总共有多少根柱子」→ **幻觉（hallucination）**：编造了每座神庙的柱数并算出总数 94；实际上 Hera I 神庙有 50 根柱子而非 30（可查 Wikipedia 核实）。
5. 用安全 prompt 重问（「只用我给的文本，不知道就说不知道」）→ 正确回答「文本没有提到柱子总数」。

> [!note] 关键概念：Q&A engine vs. chatbot（p152）
> - **Q&A engine**（如摘要引擎）：被客户端系统调用，**只返回一个答案**，没有纠错机会——若第一轮漏答（如「谁建的」），客户端就永远拿不到这部分信息。
> - **Chatbot**：由人使用，允许多轮提问，可通过交互**精炼答案**。
> - ChatGPT 这类 chatbot 之所以能追问，是因为它建立了**有状态会话（stateful session）**：把对话历史作为额外 context 传入，用户不必重发初始文本（p153）。

> [!warning] 幻觉（hallucination）——本章最重要的反面教训
> 当 chatbot 在给定文本中找不到信息时，它可能动用自有知识回答，产生**错误或编造的信息**，即 [[幻觉]]。同一个会话里 UNESCO 问题答对、柱子问题答错，说明**你无法事先判断哪次可信**。
> 一般原则：对未经独立核实或未由你提供的事实细节，不要信任 chatbot。
> 缓解手段：设计**安全 prompt**——指示「只使用我提供的信息；不知道就明说」（p154 TIP）。

##### 6.1.2 A more complex Q&A chatbot over a knowledge base（p154）

单文档方案的设计总结（p154）：

1. 发送一个包含待搜索文本 + 问题的 prompt；
2. prompt 应指示 chatbot **只基于所给文本**作答；
3. chatbot 应创建会话，保留对话历史以精炼答案。

企业级场景的挑战（p154）：

- 企业信息散落在 intranet 页面、共享文件夹、多格式文档（PDF/DOCX/TXT/PPT）中；
- **无法把全部内容塞进 prompt**：大文档会迅速超出模型的 context window；
- 收窄上下文到最相关的内容，反而**同时改善速度、成本与准确性**——「少而精」的上下文优于「多而杂」；
- 理想状态：chatbot 能自己访问企业知识库、只检索回答当前问题所需的内容，用户**只需自然提问**，无需每次手动提供背景。

> [!info] 建议复习原书图表：第 155 页 - 图 6-2
> 核心结论：假设性的企业 Q&A chatbot 设计——用 intranet/知识库/文档**扩展** chatbot 的知识，用户只发问题、chatbot 直接给答案；但**标准版 ChatGPT 无法直连本地数据**，最接近的替代是 ChatGPT Plus 的 My GPTs（上传文档供后续查询），要真正掌控 chatbot 与文本源、LLM 的交互方式，需要 RAG 设计模式。

##### 6.1.3 The RAG design pattern（p155）

> [!note] RAG 三个字母的含义（p155）
> - **R**etrieval（检索）：从预准备的数据源（通常是针对语义搜索优化过的 vector store）中检索 context——检索是 RAG 架构的核心环节。
> - **A**ugmented（增强）：答案被检索步骤提供的 context 所增强。
> - **G**eneration（生成）：生成问题的答案；本书语境下由 LLM 完成，chatbot 需与 LLM 交互。

RAG 设计模式的**两个阶段**（p156）：

| 阶段 | 别名 | 做什么 |
|---|---|---|
| 阶段 1：Content ingestion stage | indexing（索引） | 把所有待查询内容存入特殊数据库并按特殊格式索引，供高效检索 |
| 阶段 2：Question-answering stage | Q&A；retrieval and generation（检索与生成） | 接收用户问题 → 从数据库检索相关信息 → 与问题一起喂给 LLM → LLM 生成并返回增强后的答案 |

**阶段 1：Content ingestion（indexing）详解**（p156–157）：

流水线：`Extraction（抽取）→ Splitting（切块）→ Embedding（嵌入）→ Loading（装入 vector DB）`

- 文本从各源抽取后**切成小块（chunks）**，每个 chunk 转成一个 **embedding**（文本的数值向量表示）；
- **为什么必须切块**：① [[嵌入模型]] 只能处理有限长度；② 检索要瞄准**小的、相关性集中的**内容块，而不是大而杂的混合段落——[[文档分块]] 的质量直接决定检索质量（p157）；
- 嵌入来源三选一：vector store 自带的专有模型 / LLM 供应商的模型（如 OpenAI）/ 专用嵌入库（p157）；
- embeddings 与 chunks 一起存入 [[向量数据库]]；embedding 的作用是**为内容建立索引**，使查询文本不必与结果字面一致——"feline animals" 查询能命中 cat/lion/tiger（p157）。

> [!info] 建议复习原书图表：第 156 页 - 图 6-3
> 核心结论：RAG 摄取阶段的数据流——Word/PDF/HTML/Markdown/纯文本等源经 Extraction → Splitting 成 chunks → Embedding 成向量，最终 vector DB 同时保存**原始 chunk 副本 + 对应 embedding**；「切块 + 向量化」是后续语义检索的全部前提。

**阶段 2：Q&A（retrieval and generation）详解**（p157–158），五步工作流：

1. chatbot 通过 **retriever** 把用户问题转成 embedding；
2. retriever 用该 embedding 在 vector store 中做**相似度搜索**；
3. vector store 返回若干相关 text chunks；
4. 检索到的内容作为 **context** 连同原始用户问题装入 prompt；
5. chatbot 把 prompt 发给 LLM，LLM 合成（synthesize）响应并返回给用户。

机制细节（p157–158）：

- 问题向量化的**嵌入模型必须与摄取阶段相同**；
- 相似度搜索 = 问题向量 vs. 存储块向量的距离计算，store 返回 embedding 最接近的 chunks，**按向量距离排序**；
- 与单文档 Q&A 的本质区别：原来 ChatGPT 一身承担的角色，现在拆分为**编排型 chatbot**（接收查询、检索信息）+ **LLM**（合成答案）两部分；context 从「整篇输入文本」变成「从 vector store 检索出的 chunks」。

> [!info] 建议复习原书图表：第 158 页 - 图 6-4
> 核心结论：Q&A 阶段五步闭环——retriever 把问题转 embedding → 用 embedding 搜相关 chunks → vector DB 返回相关块 → chatbot 组装「问题 + 检索块」prompt → LLM 合成响应；**同一个 embedding 模型贯穿摄取与查询两端**是该图传达的隐性约束。

#### 6.2 Vector stores（p158）

本节回答三个问题：vector store 是什么、有什么用、市面上有哪些。

##### 6.2.1 What's a vector store?（p158）

- **定义**：为高效**存储和查询高维向量**而设计的存储系统（p158）。
- 向量在 AI 中的地位：[[嵌入|embeddings]]——文本/图像/声音/视频的数值表示——都构建在向量之上；embedding 是「把词义编码进各维度」的向量（p158–159）。
- 在 LLM/机器学习应用中的主要用途：存储充当**文本块索引**的 embeddings；检索即**相似度搜索**（[[向量检索]]）——度量查询 embedding 与存储块 embedding 的距离，返回最接近的向量（或向量列表）；这种语义相似度反映文本块含义的接近程度（p159）。

##### 6.2.2 How do vector stores work?（p159）

- 距离计算常用函数：**Euclidean distance、cosine distance、Hamming distance**（p159）；
- 支撑算法：KNN（k-Nearest Neighbors）与更具扩展性的 **ANN（Approximate Nearest Neighbor）搜索——后者是相似度搜索的标准算法**（p159）；
- > [!tip] 延伸阅读
> 距离度量与相似度搜索算法不在本书范围内，作者推荐：Yikun Han 等的论文（arxiv 2310.11703）与 Erika Shorten 的 "Distance Metrics in Vector Search"。

**历史脉络**（p159）——理解 dense vs. sparse 的关键：

| 时期 | 技术 | 向量形态 | 用途 |
|---|---|---|---|
| 早期 | TF-IDF、Lucene、BM25 | **sparse vector**（绝大多数维度为 0） | 词法搜索（lexical search），精确字面匹配 |
| 2019 起 | Milvus 等首批 vector store | **dense vector**（绝大多数维度非 0） | 稠密向量搜索，最初主要为**图像识别**（存取/比对图像 embedding） |
| 之后 | — | dense | 扩展到商品推荐；随 LLM 兴起，出现专攻**文本语义相似度搜索**的新 vector store |

##### 6.2.3 Vector libraries vs. vector databases（p159）

> [!note] 核心对比：vector library（如 Meta 的 FAISS）vs. vector database（如 Pinecone）
> vector library 为求简单只提供最小功能：**内存中**用**不可变数据结构**存 embeddings + 高效相似度搜索。随 LLM 采用规模扩大，暴露三大局限；vector database 针对性补齐（p159–160）：

| 维度 | Vector library（FAISS 等） | Vector database（Pinecone 等） |
|---|---|---|
| 底层文本处理 | 只存 embedding，原始文本/图片要另找地方存，需自建唯一 ID 做「原文 ↔ embedding」同步，实现与维护复杂 | **文本 + embedding 一起存**，简化客户端工作流；很多还能代为生成 embedding；可存 metadata（provenance、lineage 等溯源信息） |
| 数据更新 | 不可变数据结构，**无法更新**，不适合频繁变化（尤其日内变化）的数据 | 完整 **CRUD**（create/read/update/delete）能力 |
| 摄取期间查询 | 不支持（同时读写会伤性能与扩展性） | **边导入边查询** |

后续演进（p160）：vector database 很快加入缓存（caching）、分片（sharding）、分区（partitioning），在扩展性/性能/健壮性/持久性上对齐传统关系型与 NoSQL 数据库；反过来 PostgreSQL、MongoDB 等也通过**增加向量类型支持**完成适配——embedding 可与文本存在同一条记录/文档中，天然绑定。

> [!note] 术语约定
> 作者声明：本书余下部分将 **vector store / vector database / vector library 混用**，因为三者含义已趋同（p160）。

##### 6.2.4 Most popular vector stores（p160）

> [!info] 建议复习原书图表：第 160–161 页 - 表 6-1
> 核心结论：主流 vector store 按"专职库 vs. 传统数据库扩展"两条路线收敛——专职系（Milvus/Qdrant/Chroma/Weaviate/Pinecone/Vald）、库系（FAISS/ScaNN）、以及给存量系统加向量能力系（Elasticsearch/OpenSearch 搜索引擎、PgVector 的 PostgreSQL 扩展、MongoDB Atlas 扩展、KDB 时序库）；选型看部署约束与生态。

表 6-1 内容（p160–161）：

| Vector store | 类型 | 网站 |
|---|---|---|
| FAISS | Vector library | github.com/facebookresearch/faiss/wiki |
| Milvus | Vector database | milvus.io |
| Qdrant | Vector database | qdrant.tech |
| Chroma | Vector database | trychroma.com |
| Weaviate | Vector database | weaviate.io |
| Pinecone | Vector database | pinecone.io |
| Vald | Vector database | vald.vdaas.org |
| ScaNN | Vector library | mng.bz/dWaw |
| KDB | 时序数据库 | kdb.ai |
| Elasticsearch | 搜索引擎 | elastic.co |
| OpenSearch | Elasticsearch 的分支 | opensearch.org |
| PgVector | PostgreSQL 扩展 | github.com/pgvector/pgvector |
| MongoDB Atlas | MongoDB 扩展 | mongodb.com |

> [!warning] 注意
> 作者强调该表因市场**快速演化与趋同**而难以维护，只能反映出版时点的大致格局，作为探索起点（p160）。

##### 6.2.5 Storing text and performing a semantic search using Chroma（p161）

选择 [[ChromaDB]] 的理由：**易于安装使用**，pip 装包即可。环境搭建（p161–162）：

```text
# 1. 在 ch06 目录创建虚拟环境
python -m venv env_ch06
# 2. 激活（Windows）
.\env_ch06\Scripts\activate
# 3. 安装依赖（notebook、chromadb、openai）
pip install -r requirements.txt
# 4. 启动 Jupyter Notebook
jupyter notebook
```

**创建 in-memory 客户端与 collection**（p162）：

```python
import chromadb
chroma_client = chromadb.Client()   # 内存客户端：会话结束数据全丢

tourism_collection = chroma_client.create_collection(
    name="tourism_collection")      # collection = 存放文档及其 embedding 的"桶"
```

**插入内容**（p162，Listing 6-1）——手动切块成 3 个文档；Chroma 用**默认嵌入模型**自动生成 embedding（除非指定别的）；建议连同 metadata（来源）与 ID 一起存：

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

**执行语义搜索**（p162）——只发问题（内容已在库中，无需像 ChatGPT 那样附全文），只要最接近的 1 条：

```python
results = tourism_collection.query(
    query_texts=["How many Doric temples are in Paestum"],
    n_results=1
)
print(results)
```

返回结构（p163）：

```python
{'ids': [['paestum-br-03']],
 'distances': [[0.7664762139320374]],
 'metadatas': [[{'source': 'https://www.britannica.com/place/Paestum'}]],
 'embeddings': None,
 'documents': [['The ancient Greek part of Paestum consists of two sacred areas
   containing three Doric temples …']]}
```

Chroma 理解了查询含义，正确返回含答案的 chunk，附带来源 metadata 与查询-答案 embedding 间的距离。

**检查语义接近度**（p163）：把 `n_results` 改为 3，三个块的距离分别为：

| chunk | distance | 判定 |
|---|---|---|
| paestum-br-03 | 0.766 | 最接近（正确答案块） |
| paestum-br-01 | 0.895 | 次之 |
| paestum-br-02 | 1.336 | 最远 |

> [!note] 关键结论：vector DB ≠ 答案生成器（p163）
> 向量数据库**不生成答案**，只返回与查询语义最接近的文本块；要得到格式良好的答案仍需 LLM 处理「原始问题 + 检索块」。这样做还**省成本**——OpenAI 等按处理的 token 数计费。
> 补充资源：官方文档 docs.trychroma.com，特别是 Client-Server Mode 章节（把 Chroma 跑在与 LLM 方案分离的主机上）。

#### 6.3 Implementing RAG from scratch（p164）

目标：用 **GPT-5-nano + vector DB** 搭建完整 chatbot，回答 6.1.1 问过 ChatGPT 的同一组 Paestum 问题——但这次**只需发问题**，不用附带全文。

> [!info] 建议复习原书图表：第 164 页 - 图 6-5
> 核心结论：完整 RAG 架构的六步交互闭环——① 用户提问 → ② chatbot 把问题发给 ChromaDB → ③ 返回搜索结果 → ④ chatbot 组装「问题 + context」prompt 发给 GPT-5-nano → ⑤ 返回 completion → ⑥ chatbot 把答案交给用户；chatbot 是 ChromaDB 与 LLM 之间的**编排者**。

> [!note] 侧栏：ChromaDB 的三种实例化方式（p164）
> ```python
> # 1) 本地 in-memory（前文所用，会话结束丢数据）
> chroma_client = chromadb.Client()
>
> # 2) 本地 on-disk 持久化
> client = chromadb.PersistentClient(path="./chroma_db")
> collection = client.create_collection("my_persistent_collection")
>
> # 3) HTTP client/server 模式：先在命令行启动服务端
> #    chroma run --port 8010
> client = chromadb.HttpClient(host="http://localhost", port=8010)
> ```
> 客户端建好后，三种模式的交互方式完全一致。

初始化 OpenAI 客户端（p165）：

```python
from openai import OpenAI
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
openai_client = OpenAI(api_key=OPENAI_API_KEY)
```

##### 6.3.1 Retrieving content from the vector database（p165）

把 6.2.5 的语义搜索封装成可复用函数：

```python
def query_vector_database(question):
    results = tourism_collection.query(
        query_texts=[question],
        n_results=1
    )
    results_text = results['documents'][0][0]   # 取第一个文档的第一个（最相关）块
    return results_text
```

测试 `"How many Doric temples are in Paestum"` → 返回的 chunk 正确包含 "three Doric temples"（p165）。

##### 6.3.2 Invoking the LLM（p165）

两个函数（p165–166，Listing 6-2）——组合「问题 + 检索到的 context」并调用 LLM：

```python
def prompt_template(question, context):
    return f'Read the following text and answer this question: \
    {question}. \nContext: {context}'

def execute_llm_prompt(prompt_input):
    prompt_response = openai_client.chat.completions.create(
        model='gpt-5-nano',
        messages=[
            {"role": "system", "content": "You are an assistant \
            for question-answering tasks."},
            {"role": "user", "content": prompt_input}
        ])
    return prompt_response
```

**用简单 prompt 测试诱导幻觉的刁钻问题**（p166）：`"How many columns have the three temples got in total?"` → GPT-5-nano **没有幻觉**，正确回答 "The text does not provide the number of columns for the three temples."（输出对象中 `model='gpt-5-nano-2025-08-07'`，`prompt_tokens=290`，`reasoning_tokens=960`，`total_tokens=1273`）。
作者注：几个月前对 **GPT-3.5-turbo** 跑同样代码，它给出错误答案 24 根柱子并伴随意错误的每庙柱数假设。

**用更安全的 Q&A prompt**（p166–167）：幻觉可通用缓解——采用 [[LangChain Hub]]（LangSmith 的一部分，smith.langchain.com/hub）上著名的防幻觉 RAG prompt（rlm/rag-prompt）：

```text
Use the following pieces of retrieved context to answer the question. If you don't
know the answer, just say that you don't know. Use three sentences maximum and
keep the answer concise.
QUESTION {question}
CONTEXT {context}
ANSWER
```

更新后的 `prompt_template`（p167，作者在标准模板上又加了"Do not make up an answer"等强化语句）：

```python
def prompt_template(question, text):
    return f'Use the following pieces of retrieved context to \
    answer the question. Only use the retrieved context to \
    answer the question. If you don\'t know the answer, or \
    the answer is not contained in the retrieved context, \
    just say that you don\'t know. Use three sentences \
    maximum and keep the answer concise. \nQuestion: \
    {question}\nContext: {text}. Remember: if you do not \
    know, just say: I do not know. Do not make up an \
    answer. For example do not say the three temples have \
    got a total of three columns. \nAnswer:'
```

重发刁钻问题 → 模型干脆回答 **"I do not know."**（`completion_tokens=5`，`prompt_tokens=383`）。至此 chatbot 只会使用 vector DB 里的知识，否则明说不知道。

> [!warning] 原文输出与正文描述的模型不一致
> p167 该次输出的 ChatCompletion 对象里 `model='gpt-4o-mini-2024-07-18'`（且 `created=1721513630` 为 2024 年 7 月的时间戳），但正文叙述一直声称使用 GPT-5-nano。推断是作者早期跑的截图/输出未随模型升级同步更新；结论（安全 prompt 抑制幻觉）不受影响，但复现时应以自己实际配置的模型为准。

> [!tip] LangChain Hub
> smith.langchain.com/hub 是持续更新的 LLM 资源库（开源模型、prompt、用例建议），作者强烈推荐查看（p166）。

##### 6.3.3 Building the chatbot（p167）

三个函数串成最终 chatbot：

```python
def my_chatbot(question):
    results_text = query_vector_database(question)   # ① 从 vector store 检索内容
    prompt_input = prompt_template(question,
                                   results_text)     # ② 组装 LLM prompt
    prompt_output = execute_llm_prompt(
        prompt_input)                                 # ③ 执行 LLM prompt
    return prompt_output
```

用最初的问题测试（p168）：`"Let me know how many temples there are in Paestum, who constructed them, and what architectural style they are"` → 综合回答三座多立克神庙及年代，并诚实说 **"I do not know who constructed them."**（检索到的块里没有建造者信息，`reasoning_tokens=1408`，`total_tokens=1893`）。

> [!note] 本章关键收获（p168）
> 你已经理解 Q&A LLM 系统的**内部机制**与 RAG 设计模式的组件/工作流。当你转用 [[LangChain]]、LlamaIndex、Semantic Kernel 这类可能隐藏实现细节的框架时，这份理解让你能排障、能看懂幕后发生了什么。

##### 6.3.4 Recap of RAG terminology（p168）

> [!info] 建议复习原书图表：第 169 页 - 表 6-2
> 核心结论：RAG 术语速查表——同一概念在不同资料里常以不同名字出现（如 chunk/node、indexing/vectorization、cosine similarity/vector similarity），对齐别名是阅读 RAG 文献的基本功。

表 6-2 RAG 术语表（p169）：

| 术语 | 定义 | 别名 |
|---|---|---|
| Retrieval Augmented Generation (RAG) | 生成文本（通常是答案）并用从语义搜索优化过的内容库（通常 vector store）检索到的信息加以增强的用例 | Q&A |
| Text chunk | 文档的文本片段；文档切块以提升检索效果 | text fragment, chunk, text node, node |
| Embeddings | 文本片段的数值（向量）表示，为语义检索索引文本块 | vector |
| RAG content ingestion stage | 把文本导入并索引到内容库以支持自然语言检索的阶段；在 vector store 中文本切块并经关联 embedding 索引 | text indexing, text vectorization, indexing stage |
| Vector store | 保存文本块及其作为索引的 embedding 的内存库或专用数据库 | vector database |
| Semantic similarity | 基于含义比较文本，典型做法是计算 embedding 间距离（cosine 或 Euclidean） | vector similarity, cosine similarity |
| Semantic search | 基于含义搜索信息：对查询与文本块的 embedding 做语义相似度匹配 | Q&A, vector search |
| Context | prompt 中与用户问题一起提供、用于组织答案的文本/信息；可以是整篇文档，也可以是语义搜索检回的块列表 | – |
| Synthesize | （基于问题 + 提供信息的 context）生成答案 | generate |
| RAG question-answering stage | 用户提问 → 应用对内容库做语义搜索 → 把原始问题连同检回 context 喂给 LLM → LLM 合成并返回答案的阶段 | RAG Q&A stage; retrieval and generation stage |

#### Summary：第 6 章（p170）

- 基础 Q&A chatbot 把问题 + 支撑文档放进**单个 prompt** 直接送 LLM——简单场景可用，无法扩展到大型知识库。
- RAG 系统跨大型知识库答题：**向量搜索找相关文档 + LLM 合成连贯答案**。
- RAG 两个串行阶段：ingestion（文档→embedding→存入向量库）；retrieval（按查询 embedding 找相似文档→交给 LLM）。
- Vector store 是为基于 embedding 的相似度搜索优化的数据库，文本块与向量表示同存，返回语义最相似的结果。
- ChromaDB、Pinecone 等平台提供持久化存储与高级索引策略，支撑百万级文档的高效检索；按规模、延迟要求、部署约束选型。
- RAG 系统需要三类 API 集成：嵌入模型 API（OpenAI/Cohere/Google Vertex AI）、vector store 连接、生成答案的 LLM API；各服务都要配 key 与 endpoint。
- **嵌入维度在摄取与检索两端必须一致**：OpenAI `text-embedding-3-small` 为 1,536 维；换模型必须对整个语料重新嵌入。
- RAG 流水线：question → embed query → search vector store → retrieve documents → insert into prompt → generate answer with LLM。
- RAG 准确性取决于**切块质量与检索相关性**：糟糕切块（句中截断、上下文孤儿化）即使检索完美也会劣化结果。
- 调参 k（通常 2–8）：以 **k=4 为基线**，按内容密度与 context window 大小优化。

> [!warning] Summary 与正文的内容差异
> p170 的 Summary 引入了正文本章未展开的内容：`text-embedding-3-small` 的 1,536 维、切块质量问题（mid-sentence splits、orphaned context）、k 值调参（k=4 基线）。这些属于后续章节（第 8 章高级索引技术）预告性质的内容，复习时注意区分「本章已实证的」与「Summary 补充的」。

#### 复习检查清单：第 6 章

- [ ] 1. 语义搜索与传统关键词搜索的本质区别是什么？举一个「零共享词仍命中」的例子。
- [ ] 2. Context 和 Synthesize 在 RAG 语境下的定义分别是什么？
- [ ] 3. Q&A engine 与 chatbot 的关键区别是什么？为什么说 stateful session 是 chatbot 能追问精炼答案的前提？
- [ ] 4. 6.1.1 的四轮实测中，UNESCO 问题与柱子问题分别暴露了 LLM 的什么行为？为什么无法预先判断哪次回答可信？
- [ ] 5. 写出缓解幻觉的 prompt 设计两要素（只用提供文本 + 不知道就说不知道）。
- [ ] 6. RAG 三个字母各自代表什么？两阶段（ingestion / Q&A）各自做什么？
- [ ] 7. 摄取阶段的四步流水线（Extraction→Splitting→Embedding→Loading）中，为什么必须先切块？给出两条理由。
- [ ] 8. Q&A 阶段的五步工作流是什么？为什么查询端的嵌入模型必须与摄取端一致？
- [ ] 9. 与单文档 Q&A 相比，RAG 把 ChatGPT 的角色拆分成了哪两个部分？
- [ ] 10. sparse vector 与 dense vector 的区别是什么？TF-IDF/BM25 与 Milvus 分别属于哪类？
- [ ] 11. vector library（FAISS）的三大局限是什么？vector database 如何逐一补齐？
- [ ] 12. ChromaDB 三种实例化方式（in-memory / PersistentClient / HttpClient）的代码分别怎么写？各自适用场景？
- [ ] 13. `collection.add()` 的三个参数（documents/metadatas/ids）各有什么作用？`collection.query()` 返回结果包含哪些键？
- [ ] 14. p163 三个 chunk 的距离值分别是多少？distance 数值大小与相关性如何对应？
- [ ] 15. 为什么说"vector DB ≠ 答案生成器"？这种架构为什么省钱？
- [ ] 16. `my_chatbot()` 由哪三个函数组成？各自的输入输出是什么？
- [ ] 17. LangChain Hub 上的 rlm/rag-prompt 防幻觉要点有哪几条？
- [ ] 18. 列举 RAG 术语表中至少 5 组「术语 ↔ 别名」对应（如 semantic similarity ↔ cosine similarity）。

---

### 第 7 章 Q&A chatbots with LangChain and LangSmith（p171）

> [!abstract] 第 7 章主线
> 在第 6 章理解 RAG 设计模式的基础上，用 [[LangChain]] 对象模型管理「源文档 ↔ vector store ↔ LLM」的交互，用 [[LangSmith]] 的 tracing 工具监控与排障 chatbot 工作流，并演示 LangChain 专用 Q&A 类的替代实现。
> 本章覆盖：① 用 LangChain 实现 RAG；② 跨多文档 Q&A；③ 用 LangSmith 追踪 RAG 链执行；④ LangChain Q&A 专用功能的替代实现。

#### 7.1 LangChain object model for Q&A chatbots（p172）

LangChain 对 LLM 应用的最大价值（p172）：

- **编排**：协调 data loaders、vector stores、LLM 等组件间的通信；
- **可替换抽象**：不必直接对接各 API，任一组件可换供应商而**不破坏应用整体设计**；
- **开箱即用实现**：切分源文本、从 vector store 检索相关 context、生成 prompt、管理 context window 等常见任务。

Q&A 工作流分为与第 6 章同构的两阶段：**Content ingestion（indexing）**与 **Q&A（retrieval and generation）**（p172）。

##### 7.1.1 Content ingestion (indexing) stage（p172）

> [!info] 建议复习原书图表：第 173 页 - 图 7-1
> 核心结论：摄取阶段的类族静态结构——`Document` 是核心实体；`BaseLoader`（实现：TextLoader/CsvLoader/DirectoryLoader/UnstructuredHTMLLoader/WebBaseLoader…）负责装载、`BaseDocumentTransformer`（实现：CharacterTextSplitter/HTMLHeaderTextSplitter/LatexTextSplitter…）负责变换（切块提升向量检索精度）、`Embeddings`（实现：OpenAIEmbeddings/HuggingFaceEmbeddings/FastEmbeddings…）负责向量化、`VectorStore`（实现：Chroma/Cassandra/FAISS/PGVector…）负责存储；**四类抽象 + 一个核心实体**撑起整个摄取阶段。

五个组件的职责（p172）：

| 组件 | 职责 / 签名 |
|---|---|
| Document | 建模文本内容与相关 metadata |
| BaseLoader | 从外部源装载文本到 Document 模型 |
| TextSplitter | 把文档切成更小的 chunks；签名：`Document -> list[Document]` |
| VectorStore | 存储文本块与相关 embedding，供高效检索 |
| Embeddings | 把文本转成 embedding（向量表示），实为"嵌入模型" |

> [!info] 建议复习原书图表：第 174 页 - 图 7-2
> 核心结论：摄取时序图的五步消息流——① ingestor 初始化具体 Loader（如 CsvLoader）→ ② Loader 解析文本生成 Document → ③ Document 交给 DocumentTransformer（通常是 TextSplitter）切块 → ④ chunks 经 Embeddings 模型计算 embedding → ⑤ chunks + embeddings 存入 VectorStore；若 vector store 实例化时指定了嵌入模型，**④⑤ 可合并为一步**（store 自动算 embedding）。

##### 7.1.2 Q&A (retrieval and generation) stage（p174）

> [!info] 建议复习原书图表：第 175 页 - 图 7-3
> 核心结论：Q&A 阶段的类族——`BaseRetriever → VectorStoreRetriever →（ChromaRetriever/FAISSRetriever…）`负责按 embedding 相似度取块；prompt 侧的继承树（BasePromptTemplate → PromptTemplate/FewShotPromptTemplate；BaseChatPromptTemplate → ChatPromptTemplate + MessagesPlaceholder + Human/AI/SystemMessage）最终产出 `PromptValue`；模型侧 `BaseLanguageModel → BaseLLM（一次性指令，适合查询引擎）/ BaseChatModel（交互式指令 + 历史，适合 chatbot）`。**LLM 与 chat model 的分野决定了该用哪个基类**。

Q&A 阶段五个组件（p174）：

- **VectorStore**——存储并检索相关文本块；
- **Retriever**——基于查询 embedding 与已存 embedding 的相似度，从 vector store 检索相关块；
- **Embeddings（嵌入模型）**——保证查询与文档两侧 embedding 的一致性；
- **Prompt/PromptTemplate**——构造 LLM 输入，典型为「用户问题 + 由检索块组成的 context」；
- **LanguageModel**——利用 context 与查询生成答案。

> [!info] 建议复习原书图表：第 176 页 - 图 7-4
> 核心结论：Q&A 时序图五步——① Q&A orchestrator 把用户问题发给 vector store 的 Retriever → ② Retriever 用 Embeddings 模型生成问题 embedding → ③ Retriever 在 vector store 中搜索相似文档并返回 → ④ orchestrator 用 PromptTemplate 把「检索文档 + 用户问题」组装成 prompt（得到 PromptValue 实例）→ ⑤ prompt 发给 LanguageModel 合成答案并返回。

#### 7.2 Vector store content ingestion（p176）

本章实验升级语料：从单篇 Britannica 文章扩展为**多来源、多格式**的 Paestum 内容（Wikipedia、DOCX、PDF、TXT）。

环境准备（p177）：

```text
python -m venv env_ch07
.\env_ch07\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

```python
from langchain_community.document_loaders import WikipediaLoader, Docx2txtLoader, \
    PyPDFLoader, TextLoader
from langchain_chroma import Chroma
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings

import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
```

##### 7.2.1 Splitting and storing the documents（p177）

> [!note] 摄取参数（p177）
> - `chunk_size=500`（约 500 字符一块）；
> - `chunk_overlap=0`——**通常建议加约 10% 的 overlap**，本章暂设 0；切块尺寸与 overlap 的深入讨论在第 8 章（高级索引技术）。

三大件实例化（p177）：

```python
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500, chunk_overlap=0)
embeddings_model = OpenAIEmbeddings(
    openai_api_key=OPENAI_API_KEY)
vector_db = Chroma("tourist_info", embeddings_model)
```

「装载 → 切块 → 入库」三连（以 Wikipedia 为例，p177）：

```python
wikipedia_loader = WikipediaLoader(query="Paestum")
wikipedia_chunks = text_splitter.split_documents(
    wikipedia_loader.load())
vector_db.add_documents(wikipedia_chunks)
# 输出：自动生成的 UUID 列表，如
# ['d3197373-7df1-4c24-8a0a-0145c176042c',
#  '435add06-6b85-421a-8ad8-be88b7defe08', …]
```

> [!warning] WikipediaLoader 的"隐藏膨胀"
> `WikipediaLoader` 会**连同目标文章中引用的其他 Wikipedia 超链接文章一起装载**——Paestum 文章会连带装入 National Archaeological Museum of Paestum、Lucania 地区、Lucanians、Hera 与 Athena 神庙等条目，实际入库内容远超预期（p178）。

其他格式的处理方式同构（p178）：

```python
word_loader = Docx2txtLoader("Paestum/Paestum-Britannica.docx")
pdf_loader = PyPDFLoader("Paestum/PaestumRevisited.pdf")
txt_loader = TextLoader("Paestum/Paestum-Encyclopedia.txt")
# 每个 loader 都走 split_documents + add_documents
```

> [!tip]
> 可改用完整版 `PaestumRevisited-StockholmsUniversitet.pdf`（耗时明显更长），换取更宽的问题覆盖面（p178）。

##### 7.2.2 Removing duplication（p178）

四段"load → split → add"代码高度重复，抽取公共函数（p178，Listing 7-1）：

```python
def split_and_import(loader):
    chunks = text_splitter.split_documents(loader.load())
    vector_db.add_documents(chunks)
    print(f"Ingested chunks created by {loader}")
```

调用侧变成一行一个（p179）：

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

##### 7.2.3 Ingesting multiple documents from a folder（p179）

文档一多，逐个实例化 loader 不可维护。把文件放入文件夹（如 `/CilentoTouristInfo`）后有两种方案（p179）。

**方案 A：遍历文件夹 + loader 工厂**（p179，Listing 7-2）：

```python
loader_classes = {
    'docx': WordLoader,
    'pdf': PdfLoader,
    'txt': TxtLoader
}

import os
def get_loader(filename):
    _, file_extension = os.path.splitext(filename)  # 提取扩展名
    file_extension = file_extension.lstrip('.')     # 去掉前导点
    loader_class = loader_classes.get(file_extension)  # 从字典取 loader 类
    if loader_class:
        return loader_class(filename)               # 实例化并返回
    else:
        raise ValueError(f"No loader available for file "
                         f"extension '{file_extension}'")
```

**方案 B：专用的 DirectoryLoader**（p180）——来自第三方公司 Unstructured（提供面向 RAG 与微调的非结构化文档摄取平台/工具），接受文件夹路径 + glob 通配模式：

```python
from langchain_community.document_loaders import DirectoryLoader

folder_path = "CilentoTouristInfo"
pattern = "**/*.{docx,pdf,txt}"        # 匹配 .docx/.pdf/.txt
directory_loader = DirectoryLoader(folder_path, pattern)
split_and_import(directory_loader)
```

> [!warning] unstructured 包的跨平台安装问题
> DirectoryLoader 依赖 `unstructured` 或 `langchain-unstructured` 包及其依赖，安装步骤因操作系统而异（见 LangChain 文档 Integrations > Providers > Unstructured 或 docs.unstructured.io）；作者注明该代码在不同环境下**可能无法稳定运行**，GitHub 仓库中附有说明注释（p180）。

**练习（p180）**：遍历 `/CilentoTouristInfo` 下的文件，用 `get_loader()` + `split_and_import()` 完成入库；答案见作者 GitHub 的 ch07-QA_across_documents.ipynb。

#### 7.3 Q&A across stored documents（p180）

入库完成后先验证检索质量：这一步检验**摄取与切块策略是否奏效**——系统能否在用户提出跨源问题时浮出最相关的文本（p180–181）。

##### 7.3.1 Querying the vector store directly（p181）

```python
query = "Where was Poseidonia and who renamed it to Paestum?"
results = vector_db.similarity_search(query, 4)   # 取最接近的 4 条
print(results)
```

返回的 4 个 `Document` 的 metadata 显示来源混合：3 条来自 `Paestum/Paestum-Britannica.docx`，1 条来自 `https://en.wikipedia.org/wiki/Paestum`——**跨源检索生效**（p181）。但 vector store 只给块不给答案，格式化答案要靠 LangChain chain（p181）。

##### 7.3.2 Asking a question through a LangChain chain（p181）

> [!warning] 原文笔误：chapter 5 → 应为 chapter 6
> p181 写道 "Unlike when you implemented RAG using the OpenAI GPT-5-nano model directly in chapter 5"——用 OpenAI GPT-5-nano 直接实现 RAG 发生在**第 6 章**（6.3 节），此处章节号为笔误。

> [!info] 建议复习原书图表：第 182 页 - 图 7-5
> 核心结论：LangChain RAG chain 把「prompt 参数（{question, context}）→ prompt 实例 → chat/LLM model」打包成一条链——你**不再手工拼 prompt**，链自动实例化并执行 prompt template。

用 LangChain Hub 同款模板（此处显式复制而非 pull，p182）：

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

等价写法——直接从 Hub 拉取（p182）：

```python
from langchain import hub
rag_prompt = hub.pull("rlm/rag-prompt")
```

##### 7.3.3 Completing the RAG chain setup（p182）

> [!info] 建议复习原书图表：第 183 页 - 图 7-6
> 核心结论：补齐后的 RAG chain 三组件——**RunnablePassthrough**（问题直通组件，把用户问题原样喂给链）、**Retriever**（从 vector store 取内容注入 prompt 的 context 参数）、**Chat model**（处理 prompt 生成答案）；每个组件都实现 Runnable 接口。

实例化三个组件（p183）：

```python
retriever = vector_db.as_retriever()
from langchain_core.runnables import RunnablePassthrough
question_feeder = RunnablePassthrough()
from langchain_openai import ChatOpenAI
chatbot = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                     model_name="gpt-5-nano")
```

组装链（p183）——链中每个块都实现 [[Runnable]] 接口、接受字典输入，所以**第一个块是字典**：

```python
rag_chain = {"context": retriever,
             "question": question_feeder}|rag_prompt|chatbot

def execute_chain(chain, question):
    answer = chain.invoke(question)
    return answer
```

提问并检查答案（p184）：

```python
question = """Where was Poseidonia and who renamed
it to Paestum. Also tell me the source."""
answer = execute_chain(rag_chain, question)
print(answer.content)
```

答案要点：Poseidonia 是南意大利 Tyrrenian 海岸的希腊殖民城市（Magna Graecia，Taranto 湾）；公元前 273 年被罗马人接管后改名 Paestum；来源 Britannica（Paestum-Britannica.docx）。

完整答案对象的 [[LangSmith|trace 相关]]字段（p184，`print(answer)` 可见）：

```text
content='…'                     # 答案正文
additional_kwargs={'refusal': None}
response_metadata={
  'token_usage': {'completion_tokens': 1999, 'prompt_tokens': 1889,
                  'total_tokens': 3888,
                  'completion_tokens_details': {'reasoning_tokens': 1920, …},
                  'prompt_tokens_details': {'cached_tokens': 0, …}},
  'model_name': 'gpt-5-nano-2025-08-07',
  'id': 'chatcmpl-CGCV6EBbH29VRQ0siMkomrR0brmPt',
  'finish_reason': 'stop', 'logprobs': None}
id='run--78fad7ef-2b09-4b87-b206-f1b5e94216e8-0'
usage_metadata={'input_tokens': 1889, 'output_tokens': 1999,
                'total_tokens': 3888, …}
```

> [!note] 字段速记
> `answer.content` 是答案文本；`response_metadata.token_usage` / `usage_metadata` 给出输入/输出/推理 token 计数（`reasoning_tokens` 是推理型模型的隐藏开销，本例 1,920 > 输出正文 token 数）；`id` 为 run 级唯一标识，可在 LangSmith 中对账。

##### 7.3.4 Follow-up question（p184）

故意问一个**指代模糊**的后续问题，测试会话延续能力（p184）：

```python
question = """And then, what they do?
Tell me only if you know.
Also tell me the source"""
answer = execute_chain(rag_chain, question)
print(answer.content)
```

结果跑偏：chatbot 回答起了 **Sirens（海妖）**——它没意识到 "they" 指上一轮的 Romans（p184–185）。

> [!note] 根因（p185）
> 该 chatbot **无记忆**：它是有状态的（stateless）直通管道——把问题原样从用户传给 LLM 再传回，完全不保留对话流。修复方案见 7.4：引入 [[对话记忆]]（chat message history）。

#### 7.4 Chatbot memory of message history（p185）

LLM chatbot 相对 LLM engine 最有用的特性之一：**记住之前的问题与响应**，持续追问直到满意——这为每个新 prompt 提供了关键上下文（p185）。

改造基础：7.3 结束时的 RAG 设置（p185，Listing 7-3 完整复现）：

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
chatbot = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                     model_name="gpt-5-nano")
rag_chain = {"context": retriever,
             "question": question_feeder}|rag_prompt|chatbot
def execute_chain(chain, question):
    answer = rag_chain.invoke(question)
    return answer
```

改造分三步：① 改 prompt（7.4.1）→ ② 更新消息历史（7.4.2）→ ③ 把历史喂给链（7.4.3）。

##### 7.4.1 Amending the prompt（p186）

原 RAG prompt 只参数化了 `{question}` 与 `{context}`，无法容纳消息历史。改用 [[ChatPromptTemplate]] 的 `ChatPromptTemplate.from_messages`——**从聊天消息列表创建 prompt**（p186）。

**Chat messages 标准格式**（p186）：一条消息是键值对 `("role", "message text")`；聊天历史是此类消息的列表：

```python
chat_history = [
    ("system", """You are a world-class expert in Roman and
    Greek history, especially in towns located in southern Italy.
    Provide interesting insights on local history and recommend
    places to visit with knowledgeable and engaging answers."""),
    ("human", """Can you please recommend some attractions
    around Paestum and give me some information on them?"""),
    ("context", """Paestum was a major ancient Greek city on the
    coast of the Tyrrhenian Sea, in Magna Graecia. The ruins of
    Paestum are famous for their three ancient Greek temples in
    the Doric order dating … [SHORTENED]"""),
    ("ai", """The best attractions in Paestum are the three Greek
    temples built around 500 BC""")
]
```

三种标准角色 + 自定义角色（p186，表 7-1）：

| Role | 描述 | 示例 |
|---|---|---|
| "system" | 代表 chatbot 应用本身；启动时创建一条，规定 chatbot 的 persona | "You are a world-class expert in Roman and Greek history…" |
| "human" | 来自用户的消息（通常是提问） | "Can you please recommend some attractions around Paestum…" |
| "ai" | LLM 合成的响应 | "The best attractions in Paestum are the three Greek temples…" |
| 自定义 | 非标准角色，承载有用信息——如 "Context" 放 vector store 检索文本、"Chat History" 放完整历史 | – |

**消息化 prompt**（p187）：

```python
from langchain_core.prompts import ChatPromptTemplate
rag_prompt = ChatPromptTemplate.from_messages(
    [
        ("system", """You are a helpful assistant, world-class
        expert in Roman and Greek history, especially in towns
        located in southern Italy. Provide interesting insights
        on local history and recommend places to visit with
        knowledgeable and engaging answers. Answer all questions
        to the best of your ability, but only use what has been
        provided in the context. If you don't know, just say you
        don't know. Use three sentences maximum and keep
        the answer as concise as possible."""),
        ("placeholder", "{chat_history_messages}"),
        ("assistant", "{retrieved_context}"),
        ("human", "{question}"),
    ]
)
```

> [!warning] 原文此处用法需要辨析
> ① 该 prompt 用了非标准角色名 `"placeholder"` 与 `"assistant"`（表 7-1 中列举的标准角色是 system/human/ai），且 `("placeholder", "{chat_history_messages}")` 并非 LangChain 的标准 `MessagesPlaceholder` 类写法，而是以自定义角色 + 模板变量的方式占位；② 正文说明该 prompt **每次用户交互都要重新实例化**：初始交互 chat_history 为空，之后每轮喂入新的 `{question}`、新检索的 `{retrieved_context}` 与累积的 `{chat_history_messages}`（p187）；③ system 消息里同时写了 persona 与防幻觉约束（只用 context、不知道就说不知道、最多三句）——这是把两重控制合并进一条 system 消息的写法。

##### 7.4.2 Updating the chat message history（p187）

LangChain 提供 [[ChatMessageHistory]] 类建模聊天历史，作为 [[对话记忆]] 的载体（p187）：

```python
from langchain_community.chat_message_histories import ChatMessageHistory
chat_history_memory = ChatMessageHistory()
```

便捷方法（p188，表 7-2）：

| Role | 便捷方法 |
|---|---|
| Human | `add_user_message(user_question)` |
| AI | `add_ai_message(llm_response)` |

> [!note] 只追踪 human/ai 两类消息（p188）
> "system" 与 "chat_history" 角色的消息**不需要**写入历史——它们本就是 prompt 的一部分，对 LLM 不提供增量信息；需要跟踪的只有用户问题与 LLM 响应。

在执行函数中于 invoke 前后各写一笔（p188）：

```python
def execute_chain_with_memory(chain, question):
    chat_history_memory.add_user_message(question)   # 提问先入史
    answer = chain.invoke(question)
    chat_history_memory.add_ai_message(answer)       # 答案后入史
    print(f'Full chat message history: {chat_history_memory.messages}\n\n')
    return answer
```

通过 `chat_history_memory.messages` 属性可取回完整历史（`HumanMessage` / `AIMessage` 对象列表），每轮注入 prompt（p188）。

##### 7.4.3 Feeding the chat history to the RAG chain（p188）

用 LangChain Expression Language（LCEL）重定义链，新增 `chat_history_messages` 参数（p188）：

```python
rag_chain = {
    "retrieved_context": retriever,
    "question": question_feeder,
    "chat_history_messages": chat_history_memory.messages
} | rag_prompt | chatbot
```

`chat_history_messages` 这个 prompt 参数由对应的 `chat_history_memory.messages` 属性供值（p188）。

##### 7.4.4 Putting everything together（p188）

> [!info] 建议复习原书图表：第 188–189 页 - 清单 7-4（完整代码）
> 核心结论：带记忆 RAG 链的完整接线——历史通过 `RunnableLambda(get_messages)` **惰性取值**注入链（而非 7.4.3 的静态快照写法），每次 invoke 时读取 `chat_history_memory.messages` 的**当前值**；LCEL 把 retriever、prompt、memory、model 绑成单一连贯工作流。

完整代码（p189，Listing 7-4）：

```python
from langchain_core.runnables import RunnablePassthrough
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables import RunnableLambda
rag_prompt = ChatPromptTemplate.from_messages(
    [
        ("system", """You are a helpful assistant, world-class
            expert in Roman and Greek history, especially in towns
            located in southern Italy. Provide interesting insights
            on local history and recommend places to visit with
            knowledgeable and engaging answers. Answer all questions
            to the best of your ability, but only use what has been
            provided in the context. If you don't know, just say
            you don't know. Use three sentences maximum and keep
            the answer as concise as possible."""),
        ("placeholder", "{chat_history_messages}"),
        ("assistant", "{retrieved_context}"),
        ("human", "{question}"),
    ])
retriever = vector_db.as_retriever()
question_feeder = RunnablePassthrough()
chatbot = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                     model_name="gpt-5-nano")
chat_history_memory = ChatMessageHistory()

def get_messages(x):
    return chat_history_memory.messages      # invoke 时才读取当前历史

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

> [!warning] 7.4.3 与 7.4.4 两种接线的差异（原文未显式对比）
> 7.4.3 把 `chat_history_memory.messages`（一个 list 快照）直接放进链字典；7.4.4 改用 `RunnableLambda(get_messages)` 包装——前者在**链定义时**求值（历史不随轮次更新），后者在**每次 invoke 时**求值（历史始终最新）。正确做法是后者，复习时以 Listing 7-4 为准。
> 另注：p188 原文 "the complete code is given in listing 7,4" 中 "7,4" 为 "7.4" 的排版笔误。

**测试修正后的链**（p189–191）：

1. 第一问与之前相同（"Where was Poseidonia and who renamed it to Paestum? Also tell me the source."）→ 答案与无记忆版相近（希腊城市、Sybaris 殖民者、公元前 273 年罗马改名、来源 Wikipedia）；`HumanMessage` + `AIMessage`（含完整 `token_usage`，`reasoning_tokens=1728`）成对入史。
2. 再问同一个模糊追问（"And then what did they do? Also tell me the source"）→ 这次 chatbot **正确理解 "they" = Romans**，回答罗马人进一步发展城市、兴基建与经济（农业与贸易）、修建献给希腊诸神的重要建筑等；历史中已积累两轮 Human/AI 消息对。

> [!note] 里程碑结论（p191）
> 至此完成一个**记住既往消息、能维持正常对话**的全功能 chatbot。收尾之前还差一块：用 LangSmith 追踪链执行。

#### 7.5 Tracing execution with LangSmith（p191）

[[LangSmith]] 是覆盖 LLM 应用全生命周期的开发者平台——**不限于配合 LangChain 使用**（p191）。定位：LLM 应用因自然语言输入而不可预测，边缘案例难以用传统工具复现与调试，LangSmith 在三个阶段解决这些问题（p191–192）：

| 阶段 | 能力 |
|---|---|
| 开发与调试 | **tracing** 确保工作流按预期执行、排查偏差；Hub 提供久经考验的标准 prompt 加速实现 |
| 评估与测试 | 内置 evaluator（相关性、正确性、敏感性）；从多种来源（含生产数据）构建数据集，支撑持续/回归测试 |
| 监控 | 实时监控生产应用状态；支持人工标签与标注的反馈，应用偏离预期时可调查与纠正 |

> [!warning] 关于"评估（QA 生成器、正确性检查）"的覆盖范围说明
> 本页段（p191–198）对评估只给出上表的**平台级概述**（内置 evaluator + 数据集构建），并未展开 QA 生成器、正确性检查器等具体评估实现的代码与流程——这些内容位于本书后续章节（第 8 章起），不在第7章原文内。此处不做编造，复习评估实操时请转后续章节笔记。

**设置 LangSmith API key**（p192）：

1. 在 smith.langchain.com 注册（支持 GitHub/Google/Discord/邮箱）；
2. 登录后点左侧菜单 Settings 齿轮 → API Keys 菜单项；
3. 右上角 Create API Key → 填描述（如 "AI Agents and applications examples"）→ 选 **Personal Access Token** 类型 → 创建。
   **密钥只在创建时完整展示一次**，务必复制并妥善保存——之后站点上仅剩首尾几个字符可见。

**用环境变量开启 tracing**（p193，先关闭已在运行的 notebook，Windows cmd 下）：

```text
C:\...\ch07> env_ch07\Scripts\activate
(env_ch07) C:\...\ch07>set LANGSMITH_TRACING=true
(env_ch07) C:\...\ch07>set LANGSMITH_ENDPOINT=https://api.smith.langchain.com
(env_ch07) C:\...\ch07>set LANGSMITH_PROJECT=Q & A chatbot
(env_ch07) C:\...\ch07>set LANGSMITH_API_KEY=<YOUR_LANGSMITH_API_KEY>
(env_ch07) C:\...\ch07>jupyter notebook 07-QA_across_documents.ipynb
```

重跑 notebook 到 7.3 末（或选跑到 7.4），LangSmith 即捕获执行追踪，可在 dashboard 查看分析（p193）。

**Trace 界面三面板**（p193–195，术语：**project** = 一个应用或其一部分的全部 trace 集合；**trace** = 一次链执行；**run** = trace 内某个链组件的执行详情，按执行时间排序，时长精确到**百分之一秒**）：

- 入口：smith.langchain.com → Projects > Q&A Chatbot → 点击最新 trace。

> [!info] 建议复习原书图表：第 193 页 - 图 7-7
> 核心结论：LangSmith 高层 trace 列表——项目页按执行时间倒序排列全部 trace（最新在最上），点击任意一条进入执行详情。

> [!info] 建议复习原书图表：第 194 页 - 图 7-8
> 核心结论：trace 详情左侧面板列出项目全部 trace（可展开内部步骤），中间面板图形化展示所选 trace 的 **runs 序列**——能直观看到 vector-store retriever 与 ChatOpenAI LLM client 两个组件的先后与耗时。

> [!info] 建议复习原书图表：第 195 页 - 图 7-9
> 核心结论：中间面板（runs 序列）+ 右侧面板（所选 trace 的**输入 = 用户问题、输出 = 合成响应**）——一眼核对"进什么、出什么"。

> [!info] 建议复习原书图表：第 196 页 - 图 7-10
> 核心结论：点击中间面板的 **Retriever run** 可下钻——右侧显示该 run 的 Input（原始查询）与 Output（vector store 检回的 documents）；这正是排障 RAG"检索错了还是生成错了"的第一入口。

三面板分工总结（p194–195）：

| 面板 | 内容 |
|---|---|
| 左 | 项目全部 trace 列表（最新在顶），每个 trace 可展开内部步骤 |
| 中 | 所选 trace 的链执行 runs（含 vector-store retriever、ChatOpenAI LLM client），按时间排序、含精确到百分秒的时长 |
| 右 | 所选 trace/run 的输入与输出 |

> [!tip] 动手练习（p195）
> 作者建议逐个检查链步骤：从左面板点 trace 子步骤，再在中面板选 run 细看；进阶练习——为第 4 章的研究摘要引擎新建 LangSmith project 追踪执行，体验覆盖更多链组件的复杂 trace。

#### Summary：第 7 章（p196）

- LangChain 为 RAG 组件提供抽象类：vector store（ChromaDB→Pinecone）、嵌入模型（OpenAI→Cohere）、LLM（GPT→Cla）均可**最小代码改动**完成替换。
- 摄取阶段四类抽象：`BaseLoader`（导入文本源为带内容与 metadata 的 Document）；`BaseDocumentTransformer`（切块、实体抽取等变换，如处理语义边界的 `RecursiveCharacterTextSplitter`）；`VectorStore`（存块 + embedding，提供相似度搜索，实现含 ChromaDB/Pinecone/FAISS/Weaviate）；`Embeddings`（嵌入模型抽象层，支持 OpenAI/Cohere/Hugging Face/Google）。
- Q&A 检索阶段三类抽象：`BasePromptTemplate`（占位符运行时填充检索文档与用户问题）；`BaseRetriever`（相似度评分 + 过滤的文档检索，支持 metadata 过滤、混合搜索等自定义逻辑）；`BaseLanguageModel`（统一 LLM 供应商接口，改一个配置参数即可切换）。
- RAG 链用 LCEL 连接组件：问题 pass-through、取文档的 retriever、组装 prompt 的 template、生成答案的 LLM。
- 会话式 RAG 跨轮维护 chat history，使 "What about cost?" 这类后续问题能引用前文语境而无需复述整段对话。
- `ChatPromptTemplate.from_messages` 用 system 指令、历史数组、当前用户消息结构化会话 prompt；历史以 `HumanMessage`/`AIMessage` 对象列表传递。
- LangSmith 逐步记录链输入输出（检索、prompt 格式化、LLM 生成），揭示**检回了哪些文档、LLM 如何使用它们**。
- 用 `from langchain.schema import HumanMessage, AIMessage` 把历史存为交替的 Human/AI 消息对象，每轮 append 以维持上下文。
- 长对话的上下文压缩：**滑动窗口**（保留最近 N 轮）或**摘要**（定期浓缩历史），以控制在 token 限额内。

> [!warning] Summary 与正文的差异
> 最后两条（HumanMessage/AIMessage 的 schema 导入写法、滑动窗口/摘要式历史压缩）在正文本章是 Summary 层面的补充而非已演示内容——正文的记忆实现是 `ChatMessageHistory` + `add_user_message`/`add_ai_message`；压缩策略属于后续章节主题。复习时同样注意区分。

#### 复习检查清单：第 7 章

- [ ] 1. LangChain 对 Q&A 应用的两大价值（编排 + 可替换抽象）分别指什么？举一个"换组件不动设计"的例子。
- [ ] 2. 摄取阶段五组件（Document/BaseLoader/TextSplitter/VectorStore/Embeddings）各自的职责是什么？TextSplitter 的类型签名是什么？
- [ ] 3. 图 7-2 时序图的五步消息流是什么？什么情况下第 4、5 步可以合并？
- [ ] 4. Q&A 阶段五组件是什么？`BaseLLM` 与 `BaseChatModel` 分别适合什么使用场景？
- [ ] 5. 图 7-4 时序图的五步是什么？PromptValue 在哪一步产生？
- [ ] 6. 7.2.1 的切块参数是什么？overlap 通常建议多少？本章为何设为 0？
- [ ] 7. WikipediaLoader 会导致什么"意外膨胀"？原因是什么？
- [ ] 8. `split_and_import()` 解决了什么问题？写出它的三行核心逻辑。
- [ ] 9. 文件夹批量摄取的两种方案（loader 工厂 vs DirectoryLoader）各自怎么实现？DirectoryLoader 的 pattern 参数 `**/*.{docx,pdf,txt}` 含义是什么？
- [ ] 10. `get_loader()` 工厂函数中 `os.path.splitext`、`lstrip('.')`、`loader_classes.get` 各起什么作用？
- [ ] 11. `vector_db.similarity_search(query, 4)` 的第二个参数是什么含义？如何从返回结果验证跨源检索生效？
- [ ] 12. RAG 链 `{"context": retriever, "question": question_feeder} | rag_prompt | chatbot` 中，为什么第一个块必须是字典？RunnablePassthrough 的作用是什么？
- [ ] 13. `hub.pull("rlm/rag-prompt")` 与显式复制模板两种写法有何等价关系？该模板的防幻觉要点有哪些？
- [ ] 14. 答案对象的哪些字段给出 token 用量？`reasoning_tokens` 说明什么问题？
- [ ] 15. 7.3.4 中模糊追问 "And then, what they do?" 为什么会答成 Sirens？根因是什么？
- [ ] 16. 表 7-1 的四种消息角色（system/human/ai/自定义）各有什么用途？自定义角色的典型用法是什么？
- [ ] 17. 为什么 system 与 chat_history 消息不需要写入 ChatMessageHistory？
- [ ] 18. `execute_chain_with_memory()` 在 invoke 前后各做了什么？表 7-2 的两个便捷方法是什么？
- [ ] 19. 7.4.3 与 Listing 7.4 两种历史接线（list 快照 vs RunnableLambda）的差异是什么？为什么后者正确？
- [ ] 20. 带记忆后重问模糊追问，chatbot 的行为如何变化？这验证了什么？
- [ ] 21. LangSmith 三大阶段的定位（开发调试/评估测试/监控）各自提供什么能力？
- [ ] 22. 开启 LangSmith tracing 需要设置哪四个环境变量？各是什么取值？
- [ ] 23. LangSmith 中 project / trace / run 三层概念如何定义？三面板各显示什么？
- [ ] 24. 下钻 Retriever run 能看到什么输入与输出？这对 RAG 排障意味着什么？

## Part 4 Advanced RAG（p199）

> [!abstract] Part 4 主线：从「能跑」到「能用」的 RAG
> 本篇承接第 7 章的 [[RAG]] 基础架构，解决朴素 RAG 在真实场景中的三大顽疾：**查询模糊、索引欠佳、检索逻辑浅薄**。三条主线：
> 1. **索引侧**（第8章）：高级切块、多向量表示（summary / 假设性问题）、Parent-Child 检索、上下文扩展、半结构化与多模态索引；
> 2. **查询侧**（第9章）：查询重写、[[MultiQueryRetriever]]、[[Step-back]]、[[HyDE]]、问题分解；
> 3. **路由与融合**：在向量库、SQL、文档库、知识图谱之间路由查询，用 Reciprocal Rank Fusion（RRF）融合结果。
> 目标是让检索系统**稳定地召回到正确证据**，让模型生成有据、可靠、可扩展的答案。

- 朴素 RAG（第7章的最简版）的问题表象：答案不准、漏数据、上下文利用弱——**即使向量库里明明存着需要的内容**。
- 根因归类：vague queries（查询模糊）、suboptimal indexing（索引次优）、未有效利用 metadata。
- 本篇的价值判断：构建健壮 LLM 应用的功力**不在组件连线，而在设计迭代**——反复调检索策略、调 prompt、应用高级 RAG 技巧。

> [!tip] 复习定位
> 第8章管「入库时把东西放好」，第9章管「查询时把问题问对」。两章合起来覆盖 RAG 精度优化的两大杠杆，后续第10章（路由/重排）补齐第三块。

---

### 第 8 章 Advanced indexing（p201）

本章主题（This chapter covers）：
- 高级 RAG 技术（Advanced RAG techniques）
- 选择最优切块策略（chunk splitting strategies）
- 用多重嵌入增强粗粒度块检索（multiple embeddings to enhance coarse chunk retrieval）
- 检索时扩展细粒度块以补充上下文（expanding granular chunks）
- 半结构化与多模态内容的索引策略（semi-structured / multimodal content）

> [!note] 章内路线图
> 8.1 先诊断 RAG 精度问题 → 8.3 切块策略 → 8.4 嵌入策略（多向量） → 8.5 细粒度块扩展 → 8.6 半结构化 → 8.7 多模态。8.2 给出全局框架。

#### 8.1 Improving RAG accuracy（p202）

要提升 RAG 准确率，必须**同时检查两条工作流的每一步**：
- **内容摄入工作流**（content ingestion）：切块 → 嵌入 → 入库；
- **问答工作流**（Q&A）：理解查询 → 检索 → 生成。

每个阶段既可能引入问题，也都藏着改进机会。

##### 8.1.1 Content ingestion stage（p202）

- 检索准确率可以通过**与内容库特性对齐的摄入优化**来提升；只依赖基础索引会降低索引深度、削弱检索表现。
- 两个关键改进点（见 figure 8.1）：
  1. **精化嵌入计算**（refining embedding calculations）——不只用切块正文本身的嵌入；
  2. **优化嵌入与文本块的关联方式**——一个 chunk 可以挂**多个嵌入**（multiple embeddings per chunk），大幅提升可检索性（searchability）。

> [!info] 建议复习原书图表：第 202 页 - 图 8.1
> 该图展示摄入阶段的三步流程（脚本请求嵌入服务 → 返回嵌入 → 块与嵌入一起存入向量库）；
> 核心结论是**通常只对 chunk 正文算一个嵌入，但可以为同一 chunk 生成多个嵌入（摘要、假设性问题、子块等）使其更易被搜到**——这正是本章 8.4 多向量策略的总纲。

> [!note] chunk size 的两难（向量索引视角）
> - 小块：精确问题匹配好，宽泛查询失效；
> - 大块：上下文足，但细节语义被稀释。
> 解法方向：基于 chunk 的不同特征**追加多个嵌入**，让同一块同时适配多种查询粒度。

##### 8.1.2 Question-answering stage（p203）

Q&A 阶段的效果取决于系统**对用户查询的理解与加工精度**。原文给出六大问题及对应解法（与 figure 8.2、table 8.1 对应）：

| # | 问题 | 解法 | 对应本篇章节 |
|---|---|---|---|
| 1 | Poor question formulation（问题表述差） | 重述为更清晰、更详细的问题后再检索 | 第9章 [[查询重写]] |
| 2 | Ineffective question for retrieval（原问题不适合直接做检索词） | 把宽泛问题拆成具体子问题；将原问题改写成更合适的向量库搜索查询 | 第9章 multi-query / 分解 |
| 3 | Limited data relevance in content store（仅靠向量库，相关性受限） | 加入结构化数据源（关系库、表格、图数据库），**按数据类型路由查询** | Part 4 后续路由章 |
| 4 | Limited querying capabilities against structured data（结构化库不吃自然语言） | 用 LLM 生成结构化查询（如 SQL） | 后续章节 |
| 5 | Irrelevant search results fed to the LLM（噪声结果进入 prompt） | 检索后过滤 / 后处理（postprocessing）只留最相关结果 | 后续 reranking 章 |
| 6 | Insufficient improvement（单点修复仍不够） | **集成策略**（ensemble）：高级索引 + 查询变换 + 多库路由组合拳 | 全篇 |

> [!info] 建议复习原书图表：第 204 页 - 图 8.2
> 该图在 naive RAG Q&A 流程上标注了 5 个改进位点（①问题变换 ②检索查询生成 ③纳入关系库等额外内容库 ④生成结构化 DB 查询 ⑤过滤无关上下文）；
> 核心结论是**Q&A 阶段的每个箭头都可以插入一个 LLM 驱动的改进步骤**——这张图是整个 Part 4 的目录级地图。

> [!warning] 易错点
> Table 8.1 的措辞区分了两类"问题质量问题"：表述不清（formulation 差 → 重写清楚）与**表述清楚但不适配检索**（broad/abstract → 拆解/改写成搜索查询）。复习时不要把两者混为一谈：前者修的是语义清晰度，后者修的是"用户语言 → 检索语言"的转换。

#### 8.2 Advanced document indexing（p205）

LLM 生成高质量答案的前提：从向量库/文档库取回的 chunk **相关且准确**。原文把 chunk 质量归因于四个关键因素：

| 因素 | 核心权衡 | 技术手段 |
|---|---|---|
| **Splitting strategy**（切块策略） | 小块=精确但缺上下文；大块=上下文足但丢细节 | chunk size / overlap / 文档层级（详见 [[语义切块]]） |
| **Embedding strategy**（嵌入策略） | 单嵌入表达力有限 | 多索引：child embeddings、摘要、假设性问题（详见 [[多向量表示]]） |
| **Sentence expansion**（句子扩展） | 检索要小块的精度，生成要大块的上下文 | 检索小 chunk 后**连带取周围句子**（[[上下文扩展]]） |
| **Indexing structured/semi-structured data** | 结构化数据（表、多媒体）无法用普通文本切块直接处理 | 为数据库行、图片甚至音频生成嵌入（[[半结构化数据]]） |

> [!note] 关键结论
> 「sentence expansion」即 8.5 的 granular chunk expansion：**用小块做检索命中，返回时扩展成大块给 LLM**——在不牺牲检索精度的前提下补足生成所需上下文。这是"检索粒度与生成粒度解耦"思想的雏形，8.4 的 Parent-Child 结构是它的系统化实现。

#### 8.3 Splitting strategy（p205）

摄入阶段流程：文档 → 切块 → 存入向量库/文档库 → 每块用嵌入（有时加 metadata 关键词标签）索引。
- **向量相似度搜索**走嵌入索引；**元数据搜索**走关键词索引——两套索引并行。

**选择正确切块策略是提升 chunk 相关性最简单的杠杆**。理想状态：文档库返回所有相关块，且这些块给 LLM 足够上下文。

> [!info] 建议复习原书图表：第 206 页 - 图 8.3
> 该图对比 coarse chunking 与 granular chunking 在 Context/Detail 两轴上的取舍；
> 核心结论是**块的大小应匹配预期问题类型——细节型问题配小块，宽泛型问题配大块**，不存在普适最优尺寸。

- 小块（granular）：问题精确时，问题向量与相关小块向量匹配紧密；但宽泛问题下缺上下文。
- 大块（coarse）：覆盖宽主题，但细粒度语义信息被稀释；不过大块的额外背景对**生成阶段**有价值。
- 自检问题：*你的用户问题更可能是 detailed 还是 broad？* chunk size 必须匹配预期查询类型。

##### 8.3.1 Splitting strategies（p206）

切块维度不止"大小"，还有"怎么切"。两大主流方法：

| 方法 | 机制 | 优点 | 缺点 | LangChain 工具 |
|---|---|---|---|---|
| **按文档层级切**（document hierarchy） | 尊重文档自然结构（章、节、段落），chunk 对应连贯子主题 | 按主题组织的文档语义最准 | chunk 尺寸**波动大** | `HTMLHeaderTextSplitter`、`MarkdownHeaderTextSplitter` |
| **按绝对大小切**（absolute size） | 按字符数 / token 数 / 句子 / 词数定长切 | chunk 尺寸**一致** | 可能句中截断，边界出现不完整句子 | `CharacterTextSplitter` 及变体、`TokenTextSplitter` |

> [!warning] 易错点
> 按绝对大小切**必须实测调参**：没有一次到位的 magic number，需要在一个固定尺寸区间上做评估扫参（evaluating a range of fixed sizes）。

##### 8.3.2 Factors to consider（p207）

每个切块策略都要结合两个外部因素：

1. **文档类型**（Document type）——混合内容（文本+表格+图片）时，**保持相关内容在同一 chunk 内**至关重要 → 层级切块优于定长切块。
2. **搜索类型**（Search type）——若计划用 metadata 搜索，关键词粒度可随 chunk 粒度调整；还可以给每个 chunk 挂**宽泛+详细两级标签的混合**，增加检索灵活性。

##### 8.3.3 Choosing the right strategy（p207）

- 选择最优策略本质是 **trial and error + 经验积累**，最终在"文档层级"与"绝对大小"之间找到平衡。
- Table 8.2 汇总四类策略的优缺点与对应类：

| 切块策略 | 优点 | 缺点 | LangChain 类 |
|---|---|---|---|
| Document hierarchy | 语义更准 | 块尺寸波动显著 | `HTMLHeaderTextSplitter`、`MarkdownHeaderTextSplitter` |
| 按大小：token 数 | 尺寸一致 | 边界出现不完整句子 | `TokenTextSplitter` |
| 按大小：字符数 | 尺寸一致 | 不完整句子可能损害语义 | `CharacterTextSplitter` |
| 按句子/段落/词 | 多数情况下保住语义 | 小块可能上下文不足 | `RecursiveCharacterTextSplitter` |

> [!info] 建议复习原书图表：第 207 页 - 表 8.2
> 核心结论：**没有任何一种切块策略全优**——"尺寸一致"与"语义完整"互为代价，`RecursiveCharacterTextSplitter`（按句子/段落递归回退）是两者之间的工程折中。

##### 8.3.4 Splitting by HTML header（p207）

实战：用 [[Wikivoyage]]（www.wikivoyage.org，Wikipedia 同门的旅行站点）的康沃尔（Cornwall）页面做实验，对比**不同切分粒度对回答准确率的影响**。

**环境准备**（ch08）：

```bash
python -m venv env_ch08
env_ch08\Scripts\activate
pip install -r requirements.txt
jupyter notebook   # 保存为 08-advanced_indexing.ipynb
```

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
```

**建两个 [[ChromaDB]] collection**（granular 与 coarse 各一）：

```python
cornwall_granular_collection = Chroma(
    collection_name="cornwall_granular",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
cornwall_granular_collection.reset_collection()   # 已存在则清空重来

cornwall_coarse_collection = Chroma(
    collection_name="cornwall_coarse",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
cornwall_coarse_collection.reset_collection()
```

**用 AsyncHtmlLoader 抓取 HTML**：

```python
from langchain_community.document_loaders import AsyncHtmlLoader
destination_url = "https://en.wikivoyage.org/wiki/Cornwall"
html_loader = AsyncHtmlLoader(destination_url)
docs = html_loader.load()
```

**细粒度切分：HTMLSectionSplitter 按 H1/H2 切**（listing 8.1）：

```python
from langchain_text_splitters import HTMLSectionSplitter
headers_to_split_on = [("h1", "Header 1"), ("h2", "Header 2")]
html_section_splitter = HTMLSectionSplitter(
    headers_to_split_on=headers_to_split_on)

def split_docs_into_granular_chunks(docs):
    all_chunks = []
    for doc in docs:
        html_string = doc.page_content          # 提取 HTML 文本
        temp_chunks = html_section_splitter.split_text(html_string)  # 按 H1/H2 分节
        all_chunks.extend(temp_chunks)
    return all_chunks

granular_chunks = split_docs_into_granular_chunks(docs)
cornwall_granular_collection.add_documents(documents=granular_chunks)
```

细粒度检索：

```python
results = cornwall_granular_collection.similarity_search(
    query="Events or festivals in Cornwall", k=3)
for doc in results:
    print(doc)
```

**粗粒度切分：Html2TextTransformer + RecursiveCharacterTextSplitter**：

```python
from langchain_community.document_transformers import Html2TextTransformer
from langchain_text_splitters import RecursiveCharacterTextSplitter
html2text_transformer = Html2TextTransformer()
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=3000, chunk_overlap=300     # 大块 + 300 字符重叠
)

def split_docs_into_coarse_chunks(docs):
    text_docs = html2text_transformer.transform_documents(docs)  # HTML → 纯文本
    coarse_chunks = text_splitter.split_documents(text_docs)
    return coarse_chunks

coarse_chunks = split_docs_into_coarse_chunks(docs)
cornwall_coarse_collection.add_documents(documents=coarse_chunks)
```

> [!warning] 原文笔误标注（p209–210）
> 原书检索代码写作 `corwnall_granular_collection.similarity_search(...)` / `corwnall_coarse_collection.similarity_search(...)`——变量名拼错（corwnall → cornwall），照抄会 `NameError`，正确应为 `cornwall_granular_collection` / `cornwall_coarse_collection`。

**多 URL 摄入**（listing 8.2）：为多个英国目的地建立 `uk_granular` / `uk_coarse` 两个 collection，循环加载：

```python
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
    html_loader = AsyncHtmlLoader(destination_url)
    docs = html_loader.load()
    granular_chunks = split_docs_into_granular_chunks(docs)
    uk_granular_collection.add_documents(documents=granular_chunks)
    coarse_chunks = split_docs_into_coarse_chunks(docs)
    uk_coarse_collection.add_documents(documents=coarse_chunks)
```

对比实验：同一查询（如 `Events or festivals in East Sussex`，k=4）分别在 granular / coarse 两个 collection 上跑，观察返回差异；再换 `Beaches in Cornwall` 这类查询体会粒度对结果的影响。

> [!warning] 命名注意（正文 vs 代码）
> 本节标题是 *Splitting by HTML header*，8.3.1/8.3.3 的表格里推荐的是 `HTMLHeaderTextSplitter`，但实际代码用的是 `HTMLSectionSplitter`（按 H1/H2 分节）。两者都属"按 HTML 标题切块"家族，但不是同一个类——复习时注意区分：`HTMLHeaderTextSplitter` 按 header 拆分并把 header 写入 metadata；`HTMLSectionSplitter` 按 section 结构切分。原书未解释这一替换，属正文与代码不一致处。

> [!tip] 成本提示
> 原文提示：若想降低处理成本（嵌入调用费用），可**缩短 `uk_destinations` 列表**——多 URL 摄入实验的嵌入开销与目的地数量成正比。

#### 8.4 Embedding strategy（p211）

> [!abstract] 8.4 总纲：多向量检索（Multi-vector retrieval）
> 关键词搜索比向量搜索灵活的原因：**一个文档可以挂多个关键词**。同样的思想搬到嵌入上——**每个文档存多个向量**，即可提升向量搜索的灵活性与准确性。
> 所有策略共享一个**两层 chunk 结构**：
> - **上层 synthesis chunks**（合成块）：喂给 LLM 生成答案的大块；
> - **下层 retrieval chunks**（检索块）：小块，用来生成精确嵌入，命中后**取回其所属的合成块**。
> 实现主角是 LangChain 的 [[MultiVectorRetriever]] 与 [[ParentDocumentRetriever]]。

> [!note] 关键结论
> 原文建议**把你用例下的所有 multi-vector 技术都测一遍**：它们带来的性能提升通常相近，但文本结构可能让某一技特别占优。四种技术对照：
> | 技术 | 检索层是什么 | 实现类 | 额外成本 |
> |---|---|---|---|
> | 子块嵌入（Parent-Child） | 父块切出的子块 | `ParentDocumentRetriever` | 嵌入调用量增大 |
> | 子块嵌入（手动版） | 同上 | `MultiVectorRetriever` + 手动 ingestion | 同上，且代码更繁琐 |
> | 摘要嵌入 | 父块的 LLM 摘要 | `MultiVectorRetriever` + summarization chain | **LLM 调用**（最慢） |
> | 假设性问题嵌入 | 父块能回答的 N 个问题 | `MultiVectorRetriever` + 结构化输出链 | LLM 调用 |

##### 8.4.1 Embedding child chunks with ParentDocumentRetriever（p212）

**问题**：chunk size 的 context/detail 两难——块太小回答不完整，块太大检索不精确。

**解法（[[Parent-Child检索]]）**：文档切成**大 parent chunks**，每个 parent 内部再切**小 child chunks**；child chunks **只用来生成更细粒度的嵌入**，这些嵌入挂在 parent chunk 上。
- 宽泛查询 → 命中 parent 自身嵌入 → 取回大块（上下文丰富）；
- 细节查询 → 命中某个 child 嵌入 → 仍然取回**同一个 context 丰富的 parent 块**。

> [!info] 建议复习原书图表：第 212 页 - 图 8.4
> 该图展示一个 coarse chunk 挂 1 个自身嵌入 + 3 个 child chunk 嵌入；
> 核心结论是**检索粒度（child）与返回粒度（parent）解耦后，宽问题和细节问题都能命中，且最终返回的都是上下文充足的父块**。

**架构**：两类存储——
- **document store**：存完整 parent chunks（此处用 `InMemoryStore`，通用内存 KV 库，可存字符串/列表/字典等可序列化 Python 对象，适合缓存与中间数据）；
- **vector store**：存小 chunks 及其嵌入，每个 chunk 持有指回 parent 的引用。

导入与配置（listing 8.3）：

```python
from langchain_classic.retrievers import ParentDocumentRetriever
from langchain_classic.storage import InMemoryStore
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_community.document_loaders import AsyncHtmlLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter

parent_splitter = RecursiveCharacterTextSplitter(chunk_size=3000)  # 父块（粗）
child_splitter  = RecursiveCharacterTextSplitter(chunk_size=500)   # 子块（细）

child_chunks_collection = Chroma(
    collection_name="uk_child_chunks",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
child_chunks_collection.reset_collection()

doc_store = InMemoryStore()   # 存 parent 粗块

parent_doc_retriever = ParentDocumentRetriever(
    vectorstore=child_chunks_collection,   # 向量库存子块
    docstore=doc_store,                    # 文档库存父块
    child_splitter=child_splitter,
    parent_splitter=parent_splitter,
)
```

**摄入**：`add_documents()` 一次完成"父块入库 + 子块切分入向量库"：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)
    html_docs = html_loader.load()
    text_docs = html2text_transformer.transform_documents(html_docs)
    print(f'Ingesting {destination_url}')
    parent_doc_retriever.add_documents(text_docs, ids=None)
```

验证文档库：`list(doc_store.yield_keys())`。

**检索**（细节型查询）：

```python
retrieved_docs = parent_doc_retriever.invoke("Cornwall Ranger")
```

返回的 `retrieved_docs[0]` 是约 3000 字符的 South_Cornwall 父块（含 By car / Get around / By bus 等大段上下文）。

**对照组**：直接在子块 collection 上搜：

```python
child_docs_only = child_chunks_collection.similarity_search("Cornwall Ranger")
```

返回的是约 500 字符的子块（只有 Cornwall Ranger 票价 £14/£7 一小段）——**聚焦但缺上下文**。

> [!note] 关键结论
> 对比规律：**直接搜子块 = 精确但贫瘠；ParentDocumentRetriever = 同样命中精度，但返回的父块给 LLM 提供周边细节，更适合做合成（synthesis）的上下文**。

> [!warning] 细节
> 代码导入自 `langchain_classic.*`（而非 `langchain_community`）——本书使用 LangChain 新包结构中承载旧组件的 `langchain_classic` 命名空间，照抄旧教程的导入路径会失败。

##### 8.4.2 Embedding child chunks with MultiVectorRetriever（p215）

另一种把子块嵌入链接到大父块的方法：**手动搭建**同样的两层结构，用 [[MultiVectorRetriever]] + `InMemoryByteStore`。
- `InMemoryByteStore`：专为**二进制数据**设计的 KV 存储——key 是字符串、value 是 bytes；适合嵌入、模型、文件等需要原始字节存储的场景。

配置（listing 8.4）：

```python
from langchain_classic.retrievers.multi_vector import MultiVectorRetriever
from langchain_classic.storage import InMemoryByteStore
import uuid

parent_splitter = RecursiveCharacterTextSplitter(chunk_size=3000)
child_splitter  = RecursiveCharacterTextSplitter(chunk_size=500)
child_chunks_collection = Chroma(
    collection_name="uk_child_chunks",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
child_chunks_collection.reset_collection()

doc_byte_store = InMemoryByteStore()   # 注意：字节库而非普通 KV 库
doc_key = "doc_id"

multi_vector_retriever = MultiVectorRetriever(
    vectorstore=child_chunks_collection,
    byte_store=doc_byte_store,     # 参数名是 byte_store
)
```

**摄入**（listing 8.5，手动版：ParentDocumentRetriever 帮你做的事这里全要自己做）：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)
    html_docs = html_loader.load()
    text_docs = html2text_transformer.transform_documents(html_docs)
    coarse_chunks = parent_splitter.split_documents(text_docs)
    coarse_chunks_ids = [str(uuid.uuid4()) for _ in coarse_chunks]  # 每个父块一个 UUID
    all_granular_chunks = []
    for i, coarse_chunk in enumerate(coarse_chunks):
        coarse_chunk_id = coarse_chunks_ids[i]
        granular_chunks = child_splitter.split_documents([coarse_chunk])
        for granular_chunk in granular_chunks:
            granular_chunk.metadata[doc_key] = coarse_chunk_id  # 子块挂父块 ID
        all_granular_chunks.extend(granular_chunks)
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(all_granular_chunks)  # 子块入向量库
    multi_vector_retriever.docstore.mset(
        list(zip(coarse_chunks_ids, coarse_chunks)))                      # 父块入文档库
```

流程拆解（1→5）：
1. 父块切分 → 每个父块生成 `uuid4` 作 `doc_id`；
2. 每个父块切出子块；
3. **每个子块的 `metadata["doc_id"]` 写入其父块 ID**（链接的载体）；
4. 子块批量 `add_documents` 进向量库；
5. `(id, 父块)` 对列表 `mset` 进文档库。

> [!warning] 易错点
> 摄入明显更慢是**预期行为**——多向量表示的管理开销更大（每个子块都要算嵌入）。另外 `mset` 接受的是 `(key, value)` **对的列表**，不是两个独立列表。

**检索与对照**：

```python
retrieved_docs = multi_vector_retriever.invoke("Cornwall Ranger")
# 返回 South_Cornwall 父块（Trains from London… By car… 大段上下文）

child_docs_only = child_chunks_collection.similarity_search("Cornwall Ranger")
# 只返回 500 字符子块（Cornwall Ranger 票价信息）
```

结论与 8.4.1 完全一致：**父块上下文更适合复杂/细节查询的合成**。两种实现（自动 vs 手动）效果等价，`ParentDocumentRetriever` 是 `MultiVectorRetriever` 模式的"开箱即用"封装。

##### 8.4.3 Embedding document summaries（p217）

**问题**：粗块（coarse chunk）自身的嵌入常常**低效**——大块里塞了太多无关内容（filler text、次要细节），稀释嵌入的语义价值，导致嵌入不聚焦、检索效果差。

**解法**：为每个粗块生成 **LLM 摘要**，把摘要嵌入与原块嵌入**并列存储**。摘要更简洁、更相关 → 嵌入更"稠密"（denser）、噪声更少、检索精度更高。

> [!info] 建议复习原书图表：第 218 页 - 图 8.5
> 该图展示一个 coarse chunk 同时挂"自身嵌入 + 摘要嵌入"；
> 核心结论是**宽问题命中粗块自身嵌入，细节问题命中摘要嵌入，两条路都通向同一个粗块**——摘要扮演了"高信噪比的替身"角色。

配置（listing 8.6）：向量库存摘要，字节库存父块。

```python
from langchain_openai import ChatOpenAI
from langchain_core.documents import Document
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

parent_splitter = RecursiveCharacterTextSplitter(chunk_size=3000)
summaries_collection = Chroma(
    collection_name="uk_summaries",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
summaries_collection.reset_collection()
doc_byte_store = InMemoryByteStore()
doc_key = "doc_id"
multi_vector_retriever = MultiVectorRetriever(
    vectorstore=summaries_collection,
    byte_store=doc_byte_store,
)
```

**摘要链**（LCEL 三段式）：

```python
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
summarization_chain = (
    {"document": lambda x: x.page_content}                      # 取正文
    | ChatPromptTemplate.from_template(
        "Summarize the following document:\n\n{document}")      # 塞进 prompt
    | llm                                                       # 请求 LLM
    | StrOutputParser()                                         # 提取纯文本
)
```

**摄入**（listing 8.7）：与 8.4.2 骨架相同，唯一差别是检索层从"子块"换成"摘要文档"：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)
    html_docs = html_loader.load()
    text_docs = html2text_transformer.transform_documents(html_docs)
    coarse_chunks = parent_splitter.split_documents(text_docs)
    coarse_chunks_ids = [str(uuid.uuid4()) for _ in coarse_chunks]
    all_summaries = []
    for i, coarse_chunk in enumerate(coarse_chunks):
        coarse_chunk_id = coarse_chunks_ids[i]
        summary_text = summarization_chain.invoke(coarse_chunk)   # LLM 生成摘要
        summary_doc = Document(page_content=summary_text,
                               metadata={doc_key: coarse_chunk_id})
        all_summaries.append(summary_doc)
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(all_summaries)   # 摘要入向量库
    multi_vector_retriever.docstore.mset(
        list(zip(coarse_chunks_ids, coarse_chunks)))                  # 父块入文档库
```

**检索与对照**：

```python
retrieved_docs = multi_vector_retriever.invoke("Cornwall travel")
# 返回大父块，上下文丰富，适合喂给 LLM

summary_docs_only = summaries_collection.similarity_search("Cornwall Travel")
# 只返回一段摘要："Cornwall is a county located in the southwest…over 30% AONB…"
```

> [!warning] 性能提示
> 摘要版摄入**比子块嵌入更慢**——每个粗块都要提交给 LLM 做摘要，这是计算开销最大的一步。多向量换精度，代价是摄入时间与 LLM 调用费用。

> [!note] 关键结论
> 三次实验（子块×2、摘要）复现同一模式：**直接搜"替身"（子块/摘要）得到聚焦但缺上下文的结果；走 multi-vector 检索则取回宽上下文父块，更适合合成**。

##### 8.4.4 Embedding hypothetical questions（p221）

**问题**：向量检索把自然语言问题转成向量后与库内向量算相似度（如 cosine distance）。这套机制的前提是**问题的措辞与理想答案的措辞语义相近**；但问题措辞和答案措辞常常对不上 → 漏检。

**解法**（[[假设性问题]]嵌入）：入库时为每个 chunk 生成**它大概率能回答的若干假设性问题**，用这些**问题的嵌入**（而不是答案文本的嵌入）来索引该块。用户查询本身就是"问题"，与库内"假设问题"处于**同一措辞空间** → 命中率大幅提升。

> [!info] 建议复习原书图表：第 222 页 - 图 8.6
> 该图展示一个 coarse chunk 挂自身嵌入 + 3 个假设性问题嵌入；
> 核心结论是**把索引侧从"答案空间"搬到"问题空间"，让检索变成问题对问题的匹配，绕开问答措辞不对称这个根本性错配**。

配置（listing 8.8）：向量库专存假设性问题。

```python
hypothetical_questions_collection = Chroma(
    collection_name="uk_hypothetical_questions",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
hypothetical_questions_collection.reset_collection()
doc_byte_store = InMemoryByteStore()
doc_key = "doc_id"
multi_vector_retriever = MultiVectorRetriever(
    vectorstore=hypothetical_questions_collection,
    byte_store=doc_byte_store,
)
```

**问题生成链**（listing 8.9）：用 **Pydantic 结构化输出**保证 LLM 返回字符串列表：

```python
from typing import List
from pydantic import BaseModel, Field

class HypotheticalQuestions(BaseModel):
    """A list of hypothetical questions for given text."""
    questions: List[str] = Field(..., description="List of hypothetical questions for given text")

llm_with_structured_output = ChatOpenAI(
    model="gpt-5-nano",
    openai_api_key=OPENAI_API_KEY).with_structured_output(HypotheticalQuestions)

hypothetical_questions_chain = (
    {"document_text": lambda x: x.page_content}                  # 取正文
    | ChatPromptTemplate.from_template(
        "Generate a list of exactly 4 hypothetical questions "
        "that the below text could be used to answer:\n\n{document_text}")  # 恰好 4 个问题
    | llm_with_structured_output                                 # 返回类型化问题列表
    | (lambda x: x.questions)                                    # 取出列表
)
```

**摄入**（listing 8.10）：每个粗块 → 4 个问题 Document（都挂同一 `doc_id`）→ 入向量库；父块入文档库：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)
    html_docs = html_loader.load()
    text_docs = html2text_transformer.transform_documents(html_docs)
    coarse_chunks = parent_splitter.split_documents(text_docs)
    coarse_chunks_ids = [str(uuid.uuid4()) for _ in coarse_chunks]
    all_hypothetical_questions = []
    for i, coarse_chunk in enumerate(coarse_chunks):
        coarse_chunk_id = coarse_chunks_ids[i]
        hypothetical_questions = hypothetical_questions_chain.invoke(coarse_chunk)
        hypothetical_questions_docs = [Document(
            page_content=question, metadata={doc_key: coarse_chunk_id})
            for question in hypothetical_questions]     # 每个问题一个 Document
        all_hypothetical_questions.extend(hypothetical_questions_docs)
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(all_hypothetical_questions)
    multi_vector_retriever.docstore.mset(
        list(zip(coarse_chunks_ids, coarse_chunks)))
```

**检索**（问题型查询，效果最佳）：

```python
retrieved_docs = multi_vector_retriever.invoke("How can you go to Brighton from London?")
# 返回 Brighton 页面的父块（By plane / Gatwick 25 分钟 £9.80-£11.90 / Shoreham Airport…）
```

> [!tip] 与第9章 [[HyDE]] 的镜像关系
> 假设性问题嵌入（索引侧变换：把**文档**变成问题）与 [[HyDE]]（查询侧变换：把**问题**变成假想答案文档）是同一思想在管线两端的镜像——都是为了让查询与被检索对象进入同一语义空间。两者可对照复习。

> [!warning] 图注小笔误（p222）
> 图 8.6 中图内文字把 "questions" 拼作 "quesions"、且出现 "the the chunk" 重复词——不影响理解，属排版笔误。

#### 8.5 Granular chunk expansion（p225）

**问题**：细粒度小块对细节问题检索精准，但**缺生成完整答案所需的上下文**（这是 8.2 "sentence expansion" 因素的正式展开）。

**解法（chunk expansion / 上下文扩展）**：入库时为每个小块预生成一个**扩展版本**——包含它**前一个和后一个相邻块**的内容；扩展版存入独立 document store。检索时向量库命中小块 → 返回的是**链接的扩展块**，给 LLM 更丰富的上下文。实现载体还是 [[MultiVectorRetriever]]。

> [!info] 建议复习原书图表：第 226 页 - 图 8.7
> 该图展示细节问题命中某个 granular chunk 嵌入后，**连同其前后相邻块一起送进 LLM prompt**；
> 核心结论是**扩展只发生在"返回给 LLM"这一侧，嵌入索引仍保持小块的精度**——用最小存储代价换上下文连续性。

配置（listing 8.11）：向量库存小块，字节库存扩展块。

```python
granular_chunk_splitter = RecursiveCharacterTextSplitter(chunk_size=500)
granular_chunks_collection = Chroma(
    collection_name="uk_granular_chunks",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY),
)
granular_chunks_collection.reset_collection()
expanded_chunk_store = InMemoryByteStore()
doc_key = "doc_id"
multi_vector_retriever = MultiVectorRetriever(
    vectorstore=granular_chunks_collection,
    byte_store=expanded_chunk_store,
)
```

**摄入**（listing 8.12）：切小块 → 逐块拼接 前块+本块+后块 → 小块挂扩展块 ID：

```python
for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)
    html_docs = html_loader.load()
    text_docs = html2text_transformer.transform_documents(html_docs)
    granular_chunks = granular_chunk_splitter.split_documents(text_docs)
    expanded_chunk_store_items = []
    for i, granular_chunk in enumerate(granular_chunks):
        this_chunk_num = i
        previous_chunk_num = i - 1
        next_chunk_num = i + 1
        if i == 0:
            previous_chunk_num = None           # 首块无前块
        elif i == (len(granular_chunks) - 1):
            next_chunk_num = None               # 末块无后块
        expanded_chunk_text = ""
        if previous_chunk_num:
            expanded_chunk_text += granular_chunks[previous_chunk_num].page_content
            expanded_chunk_text += "\n"
        expanded_chunk_text += granular_chunks[this_chunk_num].page_content
        expanded_chunk_text += "\n"
        if next_chunk_num:
            expanded_chunk_text += granular_chunks[next_chunk_num].page_content
            expanded_chunk_text += "\n"
        expanded_chunk_id = str(uuid.uuid4())
        expanded_chunk_doc = Document(page_content=expanded_chunk_text)
        expanded_chunk_store_item = (expanded_chunk_id, expanded_chunk_doc)
        expanded_chunk_store_items.append(expanded_chunk_store_item)
        granular_chunk.metadata[doc_key] = expanded_chunk_id   # 小块 → 扩展块
    print(f'Ingesting {destination_url}')
    multi_vector_retriever.vectorstore.add_documents(granular_chunks)      # 小块入向量库
    multi_vector_retriever.docstore.mset(expanded_chunk_store_items)       # 扩展块入文档库
```

> [!warning] 原书代码 off-by-one 缺陷（p227–228）
> 边界判断用 `if previous_chunk_num:`（真值判断）而非 `if previous_chunk_num is not None:`。当 `i == 1` 时 `previous_chunk_num == 0`，**0 在 Python 中为假**——第 0 块的内容会被错误地排除在第 1 块的扩展文本之外。首块（`i==0`）情形恰好被 `None` 分支覆盖，所以这个 bug 只影响 `i==1` 这一个位置。复现实验或生产化时应改为 `is not None` 判断。

**检索与对照**：

```python
retrieved_docs = multi_vector_retriever.invoke("Cornwall Ranger")
# 返回扩展块：By train 段 + Cornwall Ranger 票价段 + See 段（Eden Project 等），约 3 个小块的连续内容

child_docs_only = granular_chunks_collection.similarity_search("Cornwall Ranger")
# 只返回单个 500 字符小块（Cornwall Ranger + 少量 See 内容），缺周边细节
```

> [!note] 关键结论
> 与 Parent-Child 的区别：Parent-Child 依赖**文档层级**（父块是切分树的上一层），chunk expansion 依赖**线性相邻**（前一块+后一块）；前者需要两个 splitter，后者只需要一个 splitter + 拼接逻辑。两者都是"小块检索、大块返回"。

#### 8.6 Semi-structured content（p229）

**场景**：文档混合了非结构化文本与结构化数据（如**表格**）——必须**分类处理**：
1. 抽出结构化内容（表格），为表格生成**摘要**并嵌入摘要（与文本块同等待遇，即 8.4.3 的摘要嵌入法）；
2. **document store** 存粗文本块 + 完整表格；
3. **vector store** 存文本块摘要嵌入 + 表格摘要嵌入，全部挂到 [[MultiVectorRetriever]]；
4. 检索命中表格摘要嵌入 → 返回**整张表**给 LLM 做合成。

> [!info] 建议复习原书图表：第 230 页 - 图 8.8
> 该图把 text coarse chunk 与 table coarse chunk 并排，各自挂"自身嵌入 + 摘要嵌入"；
> 核心结论是**表格只要被摘要化并嵌入，就能和文本一样被细节问题命中**——结构化与非结构化内容在同一个 MultiVectorRetriever 里无缝混检。

> [!warning] 原文笔误（p229）
> 正文写 "as discussed in section 1.4.3"——按内容应为 **8.4.3（Embedding document summaries）**，"1.4.3" 是章节号笔误。

#### 8.7 Multimodal RAG（p230）

- **多模态 LLM**（如 GPT-4V）把 LLM 扩展到文本 + 图片 + 音频 → RAG 架构可顺势支持多模态数据（即 [[多模态RAG]]）。
- 做法**与半结构化内容同构**（figure 9.9 的两阶段流程）：
  1. **Data ingestion**：用多模态 LLM 生成**图片摘要** → 摘要嵌入存向量库 → **原始图片**存 document store；
  2. **Retrieval**：摘要嵌入命中查询 → MultiVectorRetriever 返回**原图** → 原图连同摘要一起喂给多模态 LLM 合成。

> [!info] 建议复习原书图表：第 231 页 - 图 8.9
> 核心结论是**图片检索的钥匙是"图片摘要嵌入"，图片本体只在命中后才出场**——表格、图片、文本三种异构内容统一收敛到"摘要嵌入 → MultiVectorRetriever → 返回原件"这一个模式。

> [!note] 范围说明
> 原书明确声明**不深入展开多模态 RAG**（超出本书范围），只给思想框架；扩展阅读推荐 Sebastian Raschka 的文章 "Understanding Multimodal LMMs"（https://mng.bz/Jw0a）。

#### Summary 第8章（p231）

原文小结要点（含正文未展开的补充信息）：

- 朴素 RAG 常见失败：返回**语义相近但语境错误**的低相关文档；无法捕捉跨 chunk 的**多跳推理**（multi-hop reasoning）。
- 优化技术全景：高级切块、多向量索引（每文档多嵌入，[[多向量表示]]）、查询重写、**混合搜索（hybrid search：dense + sparse 检索结合）**。
- 高级索引三板斧：语义边界切块（而非定长字符）、**metadata 过滤**（日期范围、文档类型）、Parent-Child 关系（小块搜索、大块上下文）。
- 切块策略按内容结构选：
  - **Size-based**：按字符数（**500–1,000 字符**）、句子（**2–5 句**）或段落切——内容无显式结构时用；
  - **Structure-based**：按 Markdown header、书的章节、技术文档的 section 切——文档有清晰层级时用。
- HTML/Markdown 按**原生结构**（h1/h2 标签、section 边界）切块语义连贯性最好，优于任意字符上限。
- Parent-Child 索引：小 chunk 用于精确搜索，取回时返回大 parent chunk——原书举例：**200 字符子块指向 2,000 字符父文档**（注意：这是 Summary 里的示例数字，正文代码用的是 500 → 3,000）。
- `ParentDocumentRetriever`：嵌入子块、存父块引用；child_splitter 定搜索粒度，parent_splitter 定上下文尺寸。
- 多向量检索的表现**因内容类型与查询模式而异**——务必在自己的数据集上对比 ParentDocumentRetriever 与普通向量搜索再上线。
- Context expansion：检索时取回命中块**前后相邻的块**（命中期 5 → 连取 4 和 6）保证连续性。
- 半结构化文档（表格/图表/表单）需要**抽取库**：Unstructured.io 或自定义 parser；表格摘要/抽取数据与正文**分开嵌入**。
- `MarkdownHeaderTextSplitter` 把**父级 header 写进每个 chunk 的 metadata**，支持层级过滤与更好的上下文理解。
- Parent-child 的代价：**双份存储**（子块+父块都要存）+ 复杂度上升——上线前要用质量提升对冲存储与计算成本（benchmark）。
- `SemanticChunker`（补充，即 [[语义切块]]）：用**嵌入相似度检测自然断点**——`from langchain_experimental.text_splitter import SemanticChunker`，代价是摄入阶段额外的嵌入 API 调用。
- Metadata 过滤的**各向量库支持不一**：ChromaDB 支持 `where` 过滤器，但实现因平台而异，需查各自文档。
- Context window retrieval（补充实现思路）：按 document ID + 位置 metadata 取每个命中块前后 N 个块。

> [!warning] Summary 与正文的数字不一致
> Summary 说子块 200 字符指向 2,000 字符父文档，正文代码统一是 child 500 / parent 3000。两处均为示例性数字，以理解比例关系（子块约为父块的 1/6～1/10）为准，不必纠结具体值。

> [!warning] 关于 RAPTOR：第8章原文（p201–231）未覆盖
> 高级索引领域知名的 **RAPTOR**（Recursive Abstractive Processing for Tree-Organized Retrieval，对 chunk 做层次聚类、逐层摘要成摘要树再检索的技术）**在第8章原文中完全未出现**，本章的小结与代码实验也未涉及任何树状摘要索引。为避免编造，本笔记不作展开；如需复习 RAPTOR，请参考其原论文（Sarthi et al., 2024）或后续章节是否提及。本章中与之思想最接近的是 8.4.3 摘要嵌入与 Summary 提到的 coarse-to-fine 检索。

#### 复习检查清单：第8章

- [ ] 1. 朴素 RAG 即使向量库里有正确内容也答不好，原文归为哪三类根因？
- [ ] 2. Q&A 阶段的六大问题分别是什么？各自的标准解法是什么？（能画出 figure 8.2 的五个改进位点吗）
- [ ] 3. "表述不清的问题"与"不适配检索的问题"两种诊断对应的解法有何本质区别？
- [ ] 4. 大 chunk 与小 chunk 各适合什么类型的问题？为什么不能只看检索精度选块大小？
- [ ] 5. 四种切块策略（层级 / token 数 / 字符数 / 句子段落）各自的优缺点与对应 LangChain 类是什么？
- [ ] 6. 选择切块策略时要考虑哪两个外部因素？混合内容（文本+表格）时哪种策略更优？
- [ ] 7. `HTMLSectionSplitter` 按 H1/H2 切分的代码怎么写？与 `HTMLHeaderTextSplitter` 有何区别？
- [ ] 8. 粗粒度切分实验中 `RecursiveCharacterTextSplitter` 的参数是什么？`Html2TextTransformer` 起什么作用？
- [ ] 9. 多向量策略的两层 chunk 结构（synthesis chunks / retrieval chunks）各是什么角色？
- [ ] 10. Parent-Child 检索的机制：宽泛查询和细节查询分别命中什么嵌入？最终返回什么？
- [ ] 11. `ParentDocumentRetriever` 需要哪两类存储？分别存什么？实验里 parent/child 的 chunk_size 各是多少？
- [ ] 12. `InMemoryStore` 与 `InMemoryByteStore` 有什么区别？`MultiVectorRetriever` 用哪个参数接收后者？
- [ ] 13. 手动版 MultiVectorRetriever 摄入时，子块与父块是如何建立链接的（metadata 里的什么字段）？
- [ ] 14. 摘要嵌入解决粗块嵌入的什么缺陷？为什么摘要嵌入"更稠密"？
- [ ] 15. 假设性问题嵌入解决的根本错配是什么？它与用户查询处于什么共同的"空间"？
- [ ] 16. 假设性问题生成链如何用 Pydantic 结构化输出保证返回字符串列表？prompt 要求生成几个问题？
- [ ] 17. 四种多向量技术（子块×2 / 摘要 / 假设性问题）在额外成本上有何差异？哪种摄入最慢、为什么？
- [ ] 18. Chunk expansion 与 Parent-Child 在"大块从哪来"上有什么不同？
- [ ] 19. 原书 chunk expansion 代码里 `if previous_chunk_num:` 存在什么 bug？应如何修复？
- [ ] 20. 半结构化内容（表格）的索引方案是什么？命中表格摘要嵌入后返回给 LLM 的是什么？
- [ ] 21. 多模态 RAG 的两阶段流程是什么？图片本体存在哪、何时进入 LLM？
- [ ] 22. Summary 补充的 `SemanticChunker` 用什么信号决定切分边界？代价是什么？
- [ ] 23. Parent-child 检索的两项主要代价是什么？上线前应做什么评估？

---

### 第 9 章 Question transformations（p233）

> [!abstract] 第9章主线：问题侧的 RAG 优化
> 你可能花了大量时间做 RAG 数据准备（收集文档、切块、生成嵌入，第8章），向量库质量没问题，但结果依然差——**问题可能出在用户的提问本身**：措辞差、含糊、过于复杂。没被清晰简洁表述的问题会同时干扰向量库与 LLM。
> 本章四板斧（本章主题）：
> 1. **Rewrite-Retrieve-Read**：重写问题以对齐嵌入；
> 2. **多查询生成**：拆成多个显式问题；
> 3. **Step-back 查询**：退一步取更高层上下文；
> 4. **[[HyDE]] 假设文档**：生成假想答案文档对齐嵌入。
> （外加 9.5 的问题分解。）

#### 9.1 Rewrite-Retrieve-Read（p234）

**出处**：*"Query Rewriting for Retrieval-Augmented Large Language Models"*（Xinbei Ma et al., https://arxiv.org/pdf/2305.14283.pdf）。

| 工作流 | 流程 |
|---|---|
| 标准 Retrieve-and-Read | Input → Retriever → Documents → LLM（检索器直接处理原始问题） |
| **Rewrite-Retrieve-Read** | Input → **Rewriter（LLM 重写）** → Query → Retriever → Documents → LLM |

> [!info] 建议复习原书图表：第 234 页 - 图 9.1
> 核心结论：**在检索器之前插入一个 LLM Rewriter，把"用户的问题"先变成"检索器听得懂的问题"**——一步前置改写，整条 Retrieve-Read 链的输入质量随之提升。

> [!note] 作者的实践模式（figure 9.2，重要）
> 作者通常这样用 Rewrite-Retrieve-Read：
> - **改写后的查询** → 只喂给**检索器**（优化向量库语义搜索）；
> - **原始问题** → 保留在**答案合成 prompt** 里（LLM 面对用户真实意图作答）。
> 即"检索用改写版、生成用原版"，两者分工。figure 9.2 是在第5章 figure 5.2 的 RAG 图上修改而来。

一个极简重写 prompt（改编自 LangChain Hub 的流行模板）：

```text
Revise the original question to make it more refined and precise for search
on ChromaDB, allowing for a more accurate and insightful response.
Original question: {user_question}
Revised ChromaDB query:
```

**环境**（ch09）：`python -m venv env_ch09` → 激活 → `pip install -r requirements.txt` → `jupyter notebook`，新建 `09-question_transformations.ipynb`。

**数据准备**（listing 9.1）：复用第8章的 Wikivoyage UK 目的地数据，但这次切分函数**只保留 H2 小节**：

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
uk_granular_collection.reset_collection()
# uk_destinations / uk_destination_urls 同第8章（21 个英国目的地）

headers_to_split_on = [("h1", "Header 1"), ("h2", "Header 2")]
html_section_splitter = HTMLSectionSplitter(headers_to_split_on=headers_to_split_on)

def split_docs_into_granular_chunks(docs):
    all_chunks = []
    for doc in docs:
        html_string = doc.page_content
        temp_chunks = html_section_splitter.split_text(html_string)
        h2_temp_chunks = [chunk for chunk in temp_chunks
                          if "Header 2" in chunk.metadata]   # 只留 H2 小节
        all_chunks.extend(h2_temp_chunks)
    return all_chunks

for destination_url in uk_destination_urls:
    html_loader = AsyncHtmlLoader(destination_url)
    docs = html_loader.load()
    for doc in docs:
        print(doc.metadata)
        granular_chunks = split_docs_into_granular_chunks(docs)
        uk_granular_collection.add_documents(documents=granular_chunks)
```

> [!warning] 原书代码低效写法（p237）
> 摄入循环把 `split_docs_into_granular_chunks(docs)` 放在了 `for doc in docs:` 内部——每个 doc 迭代都对**全部 docs** 重新切分并整批 `add_documents`，造成重复摄入。功能上可跑（靠 collection 去重语义兜底或产生冗余），但正确写法应把切分与入库移到 doc 循环外，只执行一次。

##### 9.1.1 Retrieving content using the original user question（p237）

**基线**：先用原始问题直接搜，建立对比基准：

```python
user_question = "Tell me some fun things I can enjoy in Cornwall"
initial_results = uk_granular_collection.similarity_search(query=user_question, k=4)
for doc in initial_results:
    print(doc)
```

输出（节选）：返回 Newquay 冲浪、South West Coast Path、Camel Trail、Cornish Film Festival、Royal Cornwall Show 等 `metadata={'Header 2': 'Do'}` 的块——**有一些相关信息，但整体显得有限**，原因可能就出在问题的措辞上。

##### 9.1.2 Setting up the query rewriter chain（p238）

把用户问题改写成**适合 ChromaDB 语义搜索的查询**，搭一条 rewriter 链：

```python
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOpenAI(model="gpt-5-mini", openai_api_key=OPENAI_API_KEY)

rewriter_prompt_template = """
Generate search query for the ChromaDB vector store
from a user question, allowing for a more accurate
response through semantic search.
Just return the revised ChromaDB query, with quotes around it.
User question: {user_question}
Revised ChromaDB query:
"""
rewriter_prompt = ChatPromptTemplate.from_template(rewriter_prompt_template)

rewriter_chain = rewriter_prompt | llm | StrOutputParser()
```

链结构三段：prompt 模板（注入 `user_question`）→ LLM → `StrOutputParser()`（取纯文本查询）。prompt 要求**只返回带引号的改写查询**，避免模型输出解释性文字污染下游。

##### 9.1.3 Retrieving content with the rewritten query（p239）

用 rewriter 链生成改写查询并检索：

```python
user_question = "Tell me some fun things I can do in Cornwall"
search_query = rewriter_chain.invoke({"user_question": user_question})
print(search_query)
# 输出: "fun activities to do in Cornwall"

improved_results = uk_granular_collection.similarity_search(query=search_query, k=3)
for doc in improved_results:
    print(doc)
```

效果对比：

| | 原始问题（k=4） | 改写查询（k=3） |
|---|---|---|
| 查询词 | "Tell me some fun things I can enjoy in Cornwall" | "fun activities to do in Cornwall" |
| 结果特征 | 部分相关，**偏窄**，还混入 'Buy' 小节等噪声 | Do 小节内容**更集中**：冲浪、Coast Path、Camel Trail、电影节、Furry Dance、Golowan、Montol 等节日全景 |
| 覆盖面 | 信息有限 | **更多样的活动内容**，更贴合原始意图 |

> [!note] 关键结论
> 改写后的查询去掉了口语化措辞（"Tell me some…"），变成**名词短语式的关键词查询**，与库内旅游指南的措辞空间对齐——检索结果的多样性显著提升。

##### 9.1.4 Combining everything into a single RAG chain（p240）

把重写步骤整合进完整 RAG 链（listing 9.2）——注意**两条数据流**：context 流走改写链，question 流保留原问题：

```python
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
            | rewriter_chain | retriever,     # 改写后的查询 → 检索器
        "question": RunnablePassthrough(),      # 原始问题 → prompt
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)

user_question = "Tell me some fun things I can do in Cornwall"
answer = rewrite_retrieve_read_rag_chain.invoke(user_question)
print(answer)
```

LCEL 要点：外层 dict 的 key（`context` / `question`）对应 prompt 模板的占位符；`context` 分支先把输入包装成 `{"user_question": ...}` 喂给 `rewriter_chain`，其输出（改写查询）直接流入 `retriever`；`question` 分支用 `RunnablePassthrough()` 原样透传。

最终答案：LLM 列出冲浪（Newquay）、South West Coast Path、Camel Trail 骑行、Cornish Film Festival、Helford River、St Piran's Day / Furry Dance 等节日、Camel Creek Adventure Park、Royal Cornwall Show 共 8 类活动——**基于 Rewrite-Retrieve-Read 工作流的满意答案**。

> [!tip] prompt 细节
> `rag_prompt_template` 里的 "If you do not know the answer, just say I do not know" 是**防幻觉锚点**：上下文不足时宁可拒答，这是 RAG prompt 的通用最佳实践。

#### 9.2 Generating multiple queries（p241）

**前提反思**：Rewrite-Retrieve-Read 假设问题**措辞差**；但如果问题本身表述良好、只是**内含多个隐式问题**，改写成单一查询就无效了。此时应让 LLM 把原问题**拆成多个显式问题**，每个问题分别对向量库执行，答案再合成综合回复。

> [!info] 建议复习原书图表：第 242 页 - 图 9.3
> 该图展示 LLM App 从原问题生成 Q1/Q2/Q3 三个查询、分别检索得到 C1/C2/C3、再以 `Question(原问题) + Context(C1+C2+C3)` 合成答案；
> 核心结论是**"一问多查、结果并集"**——把单一查询无法覆盖的多意图，摊开成多个可并行执行的独立查询。

**示例**：问题 `Is LA warmer than Miami in April?`（改写 prompt：*Reformulate the following question into multiple explicit questions for my vector store…*）可拆出：
- What is the average temperature in Los Angeles during April?
- What is the average temperature in Miami during April?
- Can you compare the April temperatures in Los Angeles and Miami…?
- Is there a notable difference in temperature…?
- Could you provide insights into how the temperatures … compare …?

通用化价值：任何用户问题都能用这类 prompt 自动生成多查询——尤其适合**通用 LLM 应用**。

##### 9.2.1 Setting up the chain for generating multiple queries（p243）

导入（注意 `MultiQueryRetriever` 来自 `langchain_classic`）：

```python
from langchain_classic.retrievers.multi_query import MultiQueryRetriever
from langchain_core.prompts import ChatPromptTemplate
from typing import List
from langchain_core.output_parsers import BaseOutputParser
from pydantic import BaseModel, Field
```

多查询生成 prompt（改编自 LangChain 官方示例，要求生成 **5 个**变体、换行分隔）：

```python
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
multi_query_gen_prompt = ChatPromptTemplate.from_template(multi_query_gen_prompt_template)
```

> [!note] prompt 点睛之句
> "help the user overcome some of the **limitations of the distance-based similarity search**"——多查询的目的就是用**多个视角的措辞**弥补单一向量距离度量的局限。

**自定义输出解析器**（LLM 输出 5 行问题 → 字符串列表，不能用 `StrOutputParser`）：

```python
class LineListOutputParser(BaseOutputParser[List[str]]):
    """Parse out a question from each output line."""
    def parse(self, text: str) -> List[str]:
        lines = text.strip().split("\n")
        return list(filter(None, lines))   # 去空行

questions_parser = LineListOutputParser()
```

生成链与试跑：

```python
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
multi_query_gen_chain = multi_query_gen_prompt | llm | questions_parser

user_question = "Tell me some fun things I can do in Cornwall."
multiple_queries = multi_query_gen_chain.invoke(user_question)
# ['What are some enjoyable activities to explore in Cornwall?',
#  'Can you suggest interesting attractions or events in Cornwall for a fun experience?',
#  'What are the top leisure activities to try out while visiting Cornwall?',
#  'What fun experiences or adventures does Cornwall have to offer?',
#  'Could you recommend some entertaining things to do while in Cornwall?']
```

##### 9.2.2 Setting up a custom multi-query retriever（p244）

把标准检索器包进 [[MultiQueryRetriever]]，让它自动跑完"生成多查询 → 逐个检索 → 汇总"全流程：

```python
basic_retriever = uk_granular_collection.as_retriever()
multi_query_retriever = MultiQueryRetriever(
    retriever=basic_retriever,
    llm_chain=multi_query_gen_chain,   # 注入自定义生成链
    parser_key="lines",                # 解析输出所用的 key
)

user_question = "Tell me some fun things I can do in Cornwall"
retrieved_docs = multi_query_retriever.invoke(user_question)
```

结果特征：返回的文档来自多个 H2 小节——`Do`（冲浪、Coast Path）、`Festivals`（Tom Bawcock's Eve 等）、`Contents`（目录页块）、`See`（Cheesewring、St. Michael's Mount、Kynance Cove）——**覆盖面明显比单查询宽**，但也引入了 `Contents` 这类低价值目录块（多查询的噪声代价）。

##### 9.2.3 Using a standard MultiQueryRetriever instance（p246）

简单场景无需自定义链，用工厂方法一步到位：

```python
std_multi_query_retriever = MultiQueryRetriever.from_llm(
    retriever=basic_retriever, llm=llm
)
retrieved_docs = std_multi_query_retriever.invoke(
    " Tell me some fun things I can do in Cornwall")
```

`from_llm` 内部使用默认的多查询 prompt，输出与自定义版相似。选择：要控制 prompt/解析逻辑 → 自定义 `llm_chain`；要快速落地 → `from_llm`。

> [!warning] 边界提醒
> 有些问题**重写或多查询都不奏效**（原文 transition 语）——引出 9.3 step-back：换的不是措辞，而是问题的**抽象层级**。

#### 9.3 Step-back question（p246）

**问题**：高度细节的问题直接打到**小块索引**的向量库上，取回的信息**过于聚焦、缺大局观**，限制 LLM 生成全面答案。

**两条出路**：
1. （第8章 / section 7.4 的思路）在**文档侧**做粗细两层 chunk；
2. （本节）在**问题侧**动手——生成 **step-back question（后退问题）**：从用户的细节问题出发，构造一个**更宽泛的问题**去取**泛化上下文**，最后把**细节上下文 + 泛化上下文**一起给 LLM。

> [!info] 建议复习原书图表：第 247 页 - 图 9.4
> 该图展示 Q_D（细节问题）→ C_D（细节上下文）；Q_D → LLM 生成 Q_A（抽象问题）→ C_A（抽象上下文）；最终 prompt = `Question: Q_D, Context: C_D + C_A`；
> 核心结论是**一次提问、两级检索、双份上下文**——细节保精度、后退保广度。

- 出处：Huaixiu Steven Zheng et al., *"Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models"*（https://mng.bz/rZEy）。
- Step-back prompt 模板：

```text
Generate a less specific question (aka Step-back question)
for the following detailed question, so that a wider context
can be retrieved.
Detailed question: {detailed_question}
Step-back question:
```

- 示例：`Can you give me some tips for a trip to Brighton?` → step-back 问题：`"What should I know before visiting a popular coastal town?"`

##### 9.3.1 Setting up the chain to generate a step-back question（p248）

实现与 Rewrite-Retrieve-Read 模式几乎相同，只是 prompt 换了方向（更抽象而非更精确）：

```python
llm = ChatOpenAI(model="gpt-5", openai_api_key=OPENAI_API_KEY)   # 注意：用满血 gpt-5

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
# 输出: 'What are some general tips for planning a successful trip to a coastal city?'
```

> [!note] 为什么用 gpt-5 而非 nano/mini（作者原注）
> 作者实测：满血 **GPT-5** 生成的 step-back 问题"更抽象但仍语境相关"，最终答案也更连贯；同时鼓励读者**自行实验不同模型**对比输出差异。这是本章唯一用大模型的地方（其余多为 gpt-5-nano / gpt-5-mini）。

##### 9.3.2 Incorporating step-back question generation into the RAG chain（p248）

整合进 RAG（listing 9.3）——结构与 9.1.4 的 rewrite 链**同构**，context 分支换成 step-back 链：

```python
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
            | step_back_question_gen_chain
            | retriever,                    # 检索用的是 step-back 问题
        "question": RunnablePassthrough(),   # prompt 里保留原始细节问题
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)

user_question = "Can you give me some tips for a trip to Brighton?"
answer = step_back_question_rag_chain.invoke(user_question)
```

输出答案包含：West Street 深夜治安、交通注意、财物保管、海滩救生员（5 月末–9 月初）、海上急救拨 999 找 Coastguard、The Lanes / North Laine 文化区等——**通用海滨城市常识 + Brighton 特定细节**兼备。

> [!warning] 与原书描述的细微出入（figure 9.4 vs 代码）
> 图 9.4 描述的是**双路检索**（Q_D 取 C_D、Q_A 取 C_A，合并 C_D+C_A 进 prompt），但 listing 9.3 的代码**只用 step-back 问题检索了一路上下文**（context 分支只挂 step_back 链，没有并联 Q_D 的直检分支）。代码是图的简化版；复现"双上下文"需在 LCEL 的 context dict 里再加一条 Q_D → retriever 的并行分支。

#### 9.4 Hypothetical Document Embeddings (HyDE)（p250）

**与第8章假设性问题的镜像关系**：第8章 8.4.4 是在**索引侧**为 chunk 生成假设问题嵌入；[[HyDE]] 反过来——**保持原 chunk 嵌入不动**，在**查询侧**为用户问题生成**假设文档**（hypothetical documents）。

- 机制：LLM 生成"能回答该问题的假想文档"，用**假想文档（而非原问题）**去查向量库。因为假想文档与库内 chunk 文本**同属"答案措辞空间"**，语义距离更近，检索相关性更好。
- 出处：Luyu Gao et al., *"Precise Zero-Shot Dense Retrieval Without Relevance Labels"*（https://arxiv.org/pdf/2212.10496v1.pdf）。

> [!info] 建议复习原书图表：第 250 页 - 图 9.5
> 该图展示 LLM App 从原问题 O_Q 生成 3 个假设文档 HD1–HD3，分别检索得到 C1–C3 后合成答案；
> 核心结论是**用"假答案"搜真答案——查询从问题空间换到文档空间，绕开问答语义不对称**。

> [!warning] 图与实现不一致（p250 vs p251）
> 图 9.5 画的是生成 **3 个**假设文档分别检索；实际代码的 prompt 只要求写 **1 句话**（one sentence），单文档单检索。思想一致，粒度不同；想复现图示需把 prompt 改成生成多段文档并逐个检索。

##### 9.4.1 Generating a hypothetical document for the user question（p251）

实现套路依旧：设计生成链 → 塞进 RAG。HyDE prompt 要求**一句话、不加任何别的内容**：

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
hypothetical_document = hyde_chain.invoke(user_question)
# 输出: Some of the best beaches in Cornwall include Fistral Beach,
#        Porthcurno Beach, and St Ives Bay.
```

> [!warning] 原书代码笔误（p251）
> 代码变量写作 `hypotetical_document`（少一个 h），下一行文字又写作 `hypothetical_document`——前后不一致，属拼写笔误，以 `hypothetical_document` 为准。
>
> 另注意：假想答案里的具体地名（Fistral Beach 等）是 **LLM 编的**，可能错——但这没关系，HyDE 只用它的**嵌入**去找真文档，不用其内容做答案。

##### 9.4.2 Integrating the HyDE chain into the RAG chain（p251）

整合进 RAG（listing 9.4）——与 rewrite / step-back 链同构，context 分支挂 HyDE 链：

```python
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
            | hyde_chain | retriever,      # 检索用假设文档
        "question": RunnablePassthrough(),  # prompt 保留原问题
    }
    | rag_prompt
    | llm
    | StrOutputParser()
)

user_question = "What are the best beaches in Cornwall?"
answer = hyde_rag_chain.invoke(user_question)
```

> [!note] prompt 差异
> HyDE 版 `rag_prompt_template` 比 9.1.4 / 9.3.2 的多一句 **"Only use the provided context to answer the question."**——因为 LLM 刚刚自己"编"过一份假答案，必须用更强的约束**防止模型把假答案当真**（只用检索到的真实上下文作答）。

最终答案从检索上下文列出 Bude、Polzeath、Watergate Bay、Perranporth、Fistral Beach、Gyllyngvase 等真实海滩——检索确实通过假文档命中了正确的海滩段落。

#### 9.5 Single-step and multi-step decomposition（p252）

**9.2 的方法 = single-step decomposition（单步分解）**：原问题含多个**相互独立**的隐式问题 → 生成一组显式独立问题，可**分别（或并行）**执行。适用条件：问题独立、复杂问题能拆成简单的单步问题。

**multi-step decomposition（多步分解）**：问题**相互依赖**时（后一问的答案依赖前一问），需要另一种思路。
- 例：*"What is the average August temperature at the most popular sandy beach in Cornwall?"* —— 必须先知道哪个海滩最热门，再查该海滩 8 月温度，再求平均：**依赖链**。

**做法**：让 LLM 生成一个**战略计划**——把问题拆成一串**参数化的相互依赖查询**；每个查询带一个参数位，由上一步的答案填充。拿到参数化问题序列后逐步执行：存下每步答案 → 喂给下一步 → 直至得到最终上下文。

> [!info] 建议复习原书图表：第 253 页 - 图 9.6
> 该图展示 Q1 → C1 → (Q2+C1) → C2 → (Q3+C2) → C3 的接力式流程，最终 `Context: C1+C2+C3` 合成答案；
> 核心结论是**多步分解 = 把"检索"组织成带数据依赖的管线**，前一步输出是后一步输入——这正是后来 ReAct/agent 检索循环的雏形。

分解 prompt 模板（要求 **JSON 列表**输出，每步含 `Question` + `Parameter`）：

```text
Break down the following question into multiple dependent steps
That I can execute on a vector store or other data sources (e.g.,
databases) to obtain the final answer. Assume you have granular
data in your data sources, but not aggregate data. Each
subsequent question can take a parameter from the result of the
previous step.
For each step, include the question and the corresponding
parameter that will be filled with the previous answer.
Provide the sequence of questions in JSON format as a list,
where each step includes:
- Question: The text of the question.
- Parameter: The parameter to be filled with the previous answer.
—---
Original question: {user_question}
Multiple dependent questions:
```

ChatGPT 试跑（`What is the average August temperature at the most popular sandy beach in Cornwall?`）输出：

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

每个问题对向量库或 SQL 库执行，用上一步答案填参数位；最后一步完成后即拥有回答原问题的上下文。

> [!note] 原书两条备注
> 1. 若数据源是 SQL，可用原生函数（如 `AVG`）简化——上例是概念演示而非最优实现；
> 2. **LangChain 没有多步问题分解的专用类**；可参考 LlamaIndex 的 `MultiStepQueryEngine` 类寻找思路。该方法还依赖两项配套技术（下一章展开）：自然语言问题**路由**到相关内容库、为特定内容库（如 SQL 库）**生成查询**。

#### Summary 第9章（p255）

- 含糊或过于复杂的问题检索效果差：向量库匹配的是**语义相似度**，不是逻辑精确性。[[查询重写]]等查询优化手段把不清晰的查询变换成有效的检索输入。
- **查询重写（Rewrite-Retrieve-Read）**：搜索前用 LLM 把问题重写得更清晰、更具体。例："Fix my code" → "How to resolve ImportError: No module named pandas in Python?"
- **多查询检索**：生成 3–5 个问题变体，逐个检索并合并结果（Summary 提及可用 **Reciprocal Rank Fusion（[[RRF]]）** 合并）——捕捉同一意图的多样措辞。
- **RRF 公式**：$$\text{score}(d) = \sum_{i} \frac{1}{\text{rank}_i(d) + k}$$ 其中 $k$ 通常取 **60**；在多个查询结果列表中都出现的文档得分更高。
- **Coarse-to-fine 检索**（Summary 补充）：先用高层摘要块（**500 词**）定位相关章节，再在章节内用细粒度块（**100 词**）二次检索，逐步收窄。
- **Step-back prompting**：检索前先生成更宽泛的问题取基础性知识。例："How do I configure SSL in Flask?" → "What is SSL, and how do web frameworks handle it?"；含**两次检索**：先宽问题、后细节问题，两份上下文都进最终 prompt。
- **HyDE**：为用户问题生成假答案，用**假答案**（而非原问题）去搜相似文档。
- **查询分解**（[[问题分解]]）：把复杂问题拆成独立子问题。例："What are the performance differences between PostgreSQL and MongoDB for time-series data?" 拆成分别查两个数据库时序能力的独立查询。
- **选型建议（重要）**：务必在自己的数据集上实验——**MultiQueryRetriever 适合含糊/歧义问题；HyDE 擅长查询与文档措辞概念上差异大的场景**。

> [!warning] Summary 与正文的取舍差异
> Summary 提到的 RRF 合并、coarse-to-fine 两阶段检索**未在本章正文实现**（正文的多查询是简单并集去重）；RRF 将在本书后续章节展开。复习时把 Summary 的这两条当作"进阶预告"而非已学内容。

#### 复习检查清单：第9章

- [ ] 1. 第9章的出发点是什么？为什么"数据准备完美"仍可能得到低质量结果？
- [ ] 2. Rewrite-Retrieve-Read 的出处论文是什么？标准 Retrieve-and-Read 与它差在哪一步？
- [ ] 3. 作者实践 Rewrite-Retrieve-Read 的关键模式是什么（改写版和原版各喂给谁）？
- [ ] 4. 9.1.4 完整 RAG 链中，context 分支和 question 分支分别经过哪些组件？`RunnablePassthrough()` 起什么作用？
- [ ] 5. rewriter prompt 有哪两个关键约束（返回形式）？为什么需要它们？
- [ ] 6. 原始问题 "Tell me some fun things I can enjoy in Cornwall" 被改写成什么？效果对比的结论是什么？
- [ ] 7. 多查询生成适用于什么前提？它与 Rewrite-Retrieve-Read 假设的前提有何不同？
- [ ] 8. 多查询生成 prompt（LangChain 示例版）要求生成几个变体？它宣称要克服什么的局限？
- [ ] 9. `LineListOutputParser` 继承自哪个基类？`parse()` 方法做了什么？为什么不能用 `StrOutputParser`？
- [ ] 10. 自定义 MultiQueryRetriever 的三个构造参数是什么？`parser_key` 的作用？
- [ ] 11. 标准 MultiQueryRetriever 用哪个工厂方法创建？与自定义版的取舍是什么？
- [ ] 12. 多查询检索的收益与代价各是什么（结合返回的 Contents 目录块噪声）？
- [ ] 13. Step-back question 解决什么问题？与第8章"粗细两层 chunk"是同一问题的哪两种解法？
- [ ] 14. Step-back 的完整工作流（Q_D / Q_A / C_D / C_A）是怎样的？最终 prompt 由什么组成？
- [ ] 15. 作者在 step-back 生成上为什么选满血 gpt-5 而不是 nano/mini？
- [ ] 16. "Can you give me some tips for a trip to Brighton?" 的 step-back 问题是什么？
- [ ] 17. 原书 listing 9.3 与 figure 9.4 有什么不一致？如何改成真正的双上下文检索？
- [ ] 18. HyDE 与第8章"假设性问题嵌入"互为什么关系？各自改动的是索引侧还是查询侧？
- [ ] 19. HyDE 的出处论文是什么？为什么假想文档比原问题更容易命中库内 chunk？
- [ ] 20. HyDE 生成 prompt 的关键约束是什么？图 9.5（3 个文档）与代码（1 句话）有何出入？
- [ ] 21. HyDE 版 RAG prompt 比其他版本多哪一句？为什么要加？
- [ ] 22. 假想文档里 LLM 编造的地名是错的，为什么不影响最终答案的正确性？
- [ ] 23. single-step 与 multi-step decomposition 的适用条件有何区别？各举一例。
- [ ] 24. 多步分解 prompt 要求输出什么格式？每步包含哪两个字段？
- [ ] 25. "Cornwall 最热门沙滩的 8 月平均气温"被分解成哪三步？参数如何接力？
- [ ] 26. LangChain 是否有多步分解的专用类？原书推荐参考哪个框架的什么类？
- [ ] 27. RRF 的打分公式是什么？k 通常取多少？什么样的文档得分高？
- [ ] 28. 原书给的技术选型建议：什么问题用 MultiQueryRetriever，什么场景用 HyDE？
- [ ] 29. 本章三种 RAG 链（rewrite / step-back / HyDE）在 LCEL 结构上有何共同点？改动集中在哪个组件？
- [ ] 30. 第8章与第9章分别优化 RAG 管线的哪一端？两者如何组合（如假设性问题 + HyDE）？

### 第 10 章 Query generation, routing, and retrieval postprocessing（p256）

> [!abstract] 本章主线
> 第 8、9 章分别从「[[索引优化|高级索引]]」和「查询变换」两个方向提升 [[RAG]] 精度；本章补齐最后三块拼图：
> 1. **查询生成**——针对不同内容库（向量库 / 关系库 / 图库）生成对应格式的查询（[[Self-querying]] 元数据查询、[[Text-to-SQL]]、语义 SQL、SPARQL/Cypher）；
> 2. **[[查询路由]]**——用 LLM 分类用户意图，把问题分派给正确的检索链；
> 3. **[[检索后处理]]**——对检索结果做相似度阈值过滤、关键词过滤、时间加权、RRF 重排序，只把最相关的上下文送给 LLM。

> [!tip] 本章定位与复习建议
> 本章是「高级 RAG三部曲」的收官章，代码密度高（Listing 10.1–10.16），核心是把第 9 章的查询变换思想推广到**异构数据源**。复习时抓住三条主线：**自查询 → text-to-SQL → 路由 → 后处理**，每条主线都能独立成题。

**本章覆盖（原书 p256 侧栏）**：
- 直接从用户问题生成元数据查询
- 把用户问题转成数据库专属查询（SQL、SPARQL）
- 按意图把问题路由到合适的处理器
- 用 Reciprocal Rank Fusion（RRF）增强结果相关性

---

#### 10.1 Content database query generation（p257）

要让 LLM 拿到最好的信息，往往需要访问**向量库之外**的数据库。这些数据库大多存结构化数据、只接受结构化查询——「非结构化的用户问题 vs 结构化查询」这一鸿沟恰好可以由 LLM 来填补。

**四类常见内容库及检索方式对比：**

| 内容库 | 数据形态 | 检索方式 | LLM 可提供的帮助 |
|---|---|---|---|
| 向量库（vector store） | 文档块 + 嵌入 | **稠密检索**（dense）：数百~数千维向量按距离算相似度；**稀疏检索**（sparse/lexical）：[[倒排索引]] + [[BM25]]/[[TF-IDF]] 打分，支持布尔逻辑，可解释性强 | （第 8、9 章已覆盖） |
| 关系型（SQL）库 | 表格化结构事实 | SQL 查询 | [[Text-to-SQL]]：从自然语言生成 SQL，让非技术用户也能查库 |
| 文档/KV/对象库 | JSON 或 BSON 文档 | JSON 风格查询 | LLM 大量训练过 JSON 结构，能准确按 schema 生成查询 |
| 知识图谱库 | 节点（实体）+ 边（关系） | [[SPARQL]] / [[Cypher]] / Gremlin | 从非结构化文本抽取实体与关系建图（GraphRAG）；生成图查询；把查询结果转回自然语言 |

> [!note] 关键辨析：dense vs sparse 检索（p257）
> - **Dense retrieval**：基于 [[嵌入]] 向量的语义检索，靠向量距离度量相似性。
> - **Sparse retrieval（lexical）**：索引期对每个 chunk 分词并建 [[倒排索引]]（token → 出现该 token 的 chunk 列表）；查询期对问题同样分词、匹配倒排索引、用 [[BM25]] 或 [[TF-IDF]] 按词项统计排序。**注意：这里的分词是为搜索优化，与 LLM 的 tokenization 不是一回事。**
> - Sparse 擅长精确关键词查询、支持布尔逻辑（must / must not）、结果可直接追溯到匹配词，可解释性强。

> [!info] 补充（p258）
> 许多文档数据库在加入向量字段与相似度检索能力后被**重新包装为「向量数据库」**——这是行业命名演变，不是新技术品类。知识图谱库最早由 Facebook、LinkedIn 等用于社交关系推断；LLM 出现后，[[GraphRAG]]（把文本转成更紧凑的结构化图表示）成为新趋势。

---

#### 10.2 Self-querying（元数据查询增强）（p258）

向量库除了按嵌入做稠密检索，也可以利用**关键词级索引**。给 chunk 附上关键词的三种方式（p258）：

1. **显式元数据标签**——手工或由用户输入：时间戳、文件名/URL、主题、关键词；
2. **算法抽取**——用 [[TF-IDF]] 或 [[BM25]] 按词频/重要度自动找关键词；
3. **LLM 建议**——ingestion 时让 LLM 为每个 chunk 生成标签关键词。

有了关键词标签，就可以**先按关键词（稀疏）过滤、再在过滤后的子集上做语义（稠密）检索**。若 UI 支持用户显式筛选（如下拉框），可直接把选择写成 metadata filter；但更常见的做法是**从用户问题中自动推断元数据**——这就是 **self-querying（自查询 / self-metadata querying）**：把原始问题变换成「语义查询 + 元数据过滤」的增强查询。

> [!info] 建议复习原书图表：第 259 页 - 图 10.1
> Self-querying 工作流：用户问题先送 self-query generator（用 LLM 生成带 metadata filter 的增强查询），检索器先按 metadata filter 选 chunk，再在该子集上做语义搜索；原始问题同时进入 chatbot prompt 供 LLM 合成答案。
> 核心结论：**自查询 = 元数据过滤（sparse）与语义搜索（dense）的串行组合**，即一次查询同时利用两种检索。

##### 10.2.1 Ingestion: Metadata enrichment（p260）

目标：把英国旅游目的地数据重新导入新 collection，这次为每个 chunk 存元数据。

**环境初始化**（p260）：新建 venv `env_ch10` → `pip install -r requirements.txt` → 启动 Jupyter，新建 `10-query_generation.ipynb`。

**定义元数据**（三个字段，p260）：
- `source`——原始内容的 URL
- `destination`——该 chunk 所属旅游目的地
- `region`——目的地所在的英国区域

destination → region 的映射手工定义，source URL 动态生成。

**Listing 10.1：创建 ChromaDB collection（p260）**

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
import getpass
OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')
uk_with_metadata_collection = Chroma(
    collection_name="uk_with_metadata_collection",
    embedding_function=OpenAIEmbeddings(openai_api_key=OPENAI_API_KEY))
uk_with_metadata_collection.reset_collection()  # 防止 collection 已存在
```

**Listing 10.2：定义导入内容与切分策略（p261）**

```python
from langchain_community.document_loaders import AsyncHtmlLoader
from langchain_community.document_transformers import Html2TextTransformer
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_core.documents import Document

html2text_transformer = Html2TextTransformer()
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=100)          # 相对细粒度的切分
def split_docs_into_chunks(docs):
    text_docs = html2text_transformer.transform_documents(docs)
    chunks = text_splitter.split_documents(text_docs)
    return chunks

# (目的地, 区域) 映射：Cornwall 系 14 个 + East_Sussex 系 7 个，共 21 个目的地
uk_destinations = [
    ("Cornwall", "Cornwall"), ("North_Cornwall", "Cornwall"), ...
    ("East_Sussex", "East_Sussex"), ("Brighton", "East_Sussex"), ...
]
wikivoyage_root_url = "https://en.wikivoyage.org/wiki"
uk_destination_url_with_metadata = [
    (f'{wikivoyage_root_url}/{destination}', destination, region)
    for destination, region in uk_destinations]
```

**Listing 10.3：带元数据导入（p262）**

```python
for (url, destination, region) in uk_destination_url_with_metadata:
    html_loader = AsyncHtmlLoader(url)
    docs = html_loader.load()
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

> [!note] 实现要点
> - 元数据在 **chunk 切分之前**就挂到 Document 上——`split_documents` 会把 metadata 复制到每个 chunk；
> - 切分策略为 `chunk_size=1000, chunk_overlap=100`（细粒度）；
> - 数据源是 Wikivoyage 的 21 个英国目的地页面，两个 region（Cornwall / East_Sussex）。

##### 10.2.2 Q&A on a metadata-enriched collection（p262）

查询带元数据 collection 的**三种方式**（p262）：
1. **显式元数据过滤**——手工指定 filter；
2. **SelfQueryRetriever**——自动生成 filter（内部仍是 LLM，**有额外成本与延迟**）；
3. **结构化 LLM function call**——把问题映射到预定义元数据模板（比 SelfQueryRetriever 更灵活，但配置更繁琐）。

**方式 1：显式 filter（p262）**

```python
question = "Events or festivals"
metadata_retriever = uk_with_metadata_collection.as_retriever(
    search_kwargs={'k':2, 'filter':{'destination': 'Newquay'}})
result_docs = metadata_retriever.invoke(question)
```

返回结果全部满足 `metadata={'destination': 'Newquay', 'region': 'Cornwall', ...}`，验证 filter 生效。**要改过滤条件，必须用新参数重新实例化 retriever。**

**方式 2：SelfQueryRetriever（p263–264）**

```python
# 需要 pip install lark
from langchain_classic.chains.query_constructor.base import AttributeInfo
from langchain_classic.retrievers.self_query.base import SelfQueryRetriever
from langchain_openai import ChatOpenAI

metadata_field_info = [
    AttributeInfo(name="destination",
        description="The specific UK destination to be searched", type="string"),
    AttributeInfo(name="region",
        description="The name of the UK region to be searched", type="string"),
]

question = "Tell me about events or festivals in the UK town of Newquay"
llm = ChatOpenAI(model="gpt-5-nano", openai_api_key=OPENAI_API_KEY)
self_query_retriever = SelfQueryRetriever.from_llm(
    llm, uk_with_metadata_collection, question,
    metadata_field_info, verbose=True)
result_docs = self_query_retriever.invoke(question)
```

> [!note] SelfQueryRetriever 的工作机制
> `AttributeInfo` 描述每个可过滤字段的**名称 / 语义 / 类型**，LLM 据此从问题中**推断**过滤条件（本例推断出 `destination='Newquay'`），再结合语义查询执行组合检索。推断引擎就是 LLM 本身——所以每次查询都增加一次 LLM 调用的成本与延迟。

**方式 3：LLM function call 生成元数据过滤（p264–267）**

第一步（Listing 10.5–10.6，p264–265）：定义强类型结构 `DestinationSearch`，把问题翻译成结构化对象：

```python
class DestinationSearch(BaseModel):
    """Search over a vector database of tourist destinations."""
    content_search: str = Field("",
        description="Similarity search query applied to tourist destinations.")
    destination: str = Field(...,
        description="The specific UK destination to be searched.")
    region: str = Field(...,
        description="The name of the UK region to be searched.")
```

- `content_search`：去掉过滤细节后的**纯语义查询**部分；
- `destination` / `region`：LLM 推断出的过滤字段。

第二步（Listing 10.7，p265–266）：把 `DestinationSearch` 转成 [[ChromaDB]] 兼容 filter——用 `Comparison(comparator=Comparator.EQ, ...)` 构造相等比较、`Operation(operator=Operator.AND, ...)` 组合，再由 `ChromaTranslator().visit_operation(search_filter)` 翻译成 Chroma 格式：

```python
def build_filter(destination_search: DestinationSearch):
    comparisons = []
    if destination_search.destination != '':
        comparisons.append(Comparison(comparator=Comparator.EQ,
            attribute="destination", value=destination_search.destination))
    if destination_search.region != '':
        comparisons.append(Comparison(comparator=Comparator.EQ,
            attribute="region", value=destination_search.region))
    search_filter = Operation(operator=Operator.AND, arguments=comparisons)
    chroma_filter = ChromaTranslator().visit_operation(search_filter)
    return chroma_filter
```

第三步（Listing 10.8，p266）：用 LCEL 组装查询生成链——system prompt 要求「把用户问题转成向量库查询、不要改写不认识的缩写」，LLM 通过 `with_structured_output(DestinationSearch, method="function_calling")` 输出结构化结果：

```python
query_generator = prompt | structured_llm
structured_query = query_generator.invoke(
    "Tell me about events or festivals in the UK town of Newquay")
# → DestinationSearch(content_search='events festivals',
#                     destination='Newquay', region='Cornwall')
```

第四步（p267）：生成 filter 并执行组合检索：

```python
search_filter = build_filter(structured_query)
# → {'$and': [{'destination': {'$eq': 'Newquay'}},
#             {'region': {'$eq': 'Cornwall'}}]}
search_query = structured_query.content_search
metadata_retriever = uk_with_metadata_collection.as_retriever(
    search_kwargs={'k':3, 'filter': search_filter})
answer = metadata_retriever.invoke(search_query)
```

> [!info] 建议复习原书图表：第 265 页 - Listing 10.6/10.7（代码清单）
> 结构化自查询的核心链路：Pydantic 模型 → Comparison/Operation IR → ChromaTranslator → Chroma `$and/$eq` filter。
> 核心结论：**function-call 方式与 SelfQueryRetriever 结果等价，但把「推断什么、怎么过滤」的控制权交还给了开发者**。

> [!warning] 易错点
> `content_search` 是 LLM 剥离过滤词后剩下的语义查询（"events festivals"），**不要**把原始问题直接当语义查询用；`SelfQueryRetriever.from_llm` 的第三个位置参数是 question（本例传了），第 10.2.2 节两种方式输出一致的前提是 filter 推断正确。

---

#### 10.3 Generating a structured SQL query（p267）

LLM 能把用户问题转成 SQL，从而在 LLM 应用中直接访问关系数据库。但复杂 schema / 特定库结构下生成准确 SQL 仍有挑战。

**关键参考文献**（p268）：Rajkumar 等《Evaluating the Text-to-SQL Capabilities of Large Language Models》（arXiv:2204.00498）。主要发现：**幻觉（编造表名/列名）可以通过 few-shot prompt 显著减少**——prompt 中应包含目标表的 `CREATE TABLE` schema + 示例行：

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
state_name  population  area     country_name  capital    density
alabama     3894000     51700.0  usa           montgomery 75.319149
...
*/
-- Answer the following question using the above table schema:
-- {user_question}
```

> [!note] 核心结论
> **CREATE TABLE + 示例行** 让 LLM 理解结构与约束，最大程度减少错误的表/列引用——这是 [[Text-to-SQL]] 提示工程的黄金模式。

##### 10.3.1 Installing SQLite（p268）

[[SQLite]] 无需完整安装：解压包、放入文件夹、把该文件夹加入系统 `Path` 环境变量即可。Windows 细节见原书附录 D。

##### 10.3.2 Setting up and connecting to the database（p268）

创建 **UkBooking** 预订数据库（英国目的地、住宿、特惠 offer）。

> [!info] 建议复习原书图表：第 269 页 - 图 10.2
> UkBooking 数据库实体关系图（ERD）：6 张表——Destination、AccommodationType、Accommodation、Offer、Customer、Booking，PK/FK 用箭头连接。
> 核心结论：**多表 JOIN 是本节 SQL 生成的基础**——Accommodation 通过 DestinationId 关联 Destination、通过 AccommodationTypeId 关联类型；Offer 与 Booking 各自挂靠 Accommodation。

**建库与初始化（p269）**：

```
C:\Github\building-llm-applications\ch10>sqlite3 UkBooking.db
sqlite> .read CreateUkBooking.sql
sqlite> .read PopulateUkBooking.sql
sqlite> SELECT * FROM Offer;
1|1|Summer Special|0.15|2024-06-01|2024-08-31
2|2|Weekend Getaway|0.1|2024-09-01|2024-12-31
3|3|Early Bird Discount|0.2|2024-05-01|2024-06-30
4|4|Stay 3 Nights, Get 1 Free|0.25|2024-01-01|2024-03-31
```

**在 Jupyter 中连接（p270）**：

```python
from langchain_community.utilities import SQLDatabase
db = SQLDatabase.from_uri("sqlite:///UkBooking.db")
print(db.get_usable_table_names())
# ['Accommodation', 'AccommodationType', 'Booking', 'Customer', 'Destination', 'Offer']
db.run("SELECT * FROM Offer;")   # 验证连接
```

##### 10.3.3 Generating SQL queries from natural language（p270）

用 `create_sql_query_chain` 生成 SQL（p270，模型 gpt-4.1）：

```python
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model="gpt-4.1")
sql_query_gen_chain = create_sql_query_chain(llm, db)
response = sql_query_gen_chain.invoke(
    {"question": "Give me some offers for Cardiff, including the hotel name"})
```

生成的 SQL 是**正确的**，但被包在 Markdown 代码围栏里（` ```sql ... ``` `），直接 `db.run(response)` 会报 `sqlite3.OperationalError`——反引号不是合法 SQL 字符。

**Listing 10.9：清洗 SQL 格式的链（p271）**——再串一个 LLM 环节，专门去掉前后缀、要求「列名前缀表名、只返回以分号结尾的可执行 SQL、不要语言名和 ``` 符号」：

```python
clean_sql_prompt_template = """You are an expert in SQLite.
You are asked to fix badly formed SQLite queries,
which might contain unneeded prefixes or suffixes.
Given the following unclean SQL statement, transform it to a clean,
executable SQL statement for SQLite.
Always prefix column names with the table name.
Only return an executable SQL statement which terminates with a semicolon.
Do not return anything else.
Do not include the language name or symbols like ```.
Unclean SQL: {unclean_sql}"""
clean_sql_prompt = ChatPromptTemplate.from_template(clean_sql_prompt_template)
clean_sql_chain = clean_sql_prompt | llm
full_sql_gen_chain = sql_query_gen_chain | clean_sql_chain | StrOutputParser()
```

清洗后的输出（p272）：

```sql
SELECT Offer.OfferDescription, Offer.DiscountRate, Accommodation.Name
FROM Offer
JOIN Accommodation ON Offer.AccommodationId = Accommodation.AccommodationId
JOIN Destination ON Accommodation.DestinationId = Destination.DestinationId
WHERE Destination.Name = 'Cardiff'
LIMIT 5;
```

> [!info] 建议复习原书图表：第 271 页 - Listing 10.9（代码清单）
> 「生成链 + 清洗链」的两段式设计。
> 核心结论：**LLM 输出的 SQL 常带 Markdown 围栏等杂质，工程上需要显式的清洗环节（或输出解析器）才能执行**。

##### 10.3.4 Executing the SQL query（p272）

用 `QuerySQLDataBaseTool` 执行，串成「生成 + 清洗 + 执行」全链：

```python
sql_query_exec_chain = QuerySQLDataBaseTool(db=db)
sql_query_gen_and_exec_chain = full_sql_gen_chain | sql_query_exec_chain | StrOutputParser()
response = sql_query_gen_and_exec_chain.invoke({"question": question})
# → "[('Early Bird Discount', 0.2, 'Cardiff Camping')]"
```

> [!info] 建议复习原书图表：第 273 页 - 图 10.3
> RAG with SQL 工作流时序图：LLM 基于 CREATE + 示例生成 SQL → SQL 库执行 → 返回记录 → 记录与原始问题一起送 LLM 合成答案。
> 核心结论：**text-to-SQL 的 RAG 与向量库 RAG 同构，只是「检索器」换成了 SQL 生成 + 执行链**。

> [!tip] 原书 TIP（p272）
> LangChain 的 `SQLDatabaseChain` 封装了「从用户问题直接生成 SQL」的流程，会自动构造类似 Rajkumar 论文推荐的 few-shot prompt；若计划在 RAG 中深度集成关系库，值得一试。

> [!warning] 执行前安全提醒（引申）
> LLM 生成的 SQL 直接 `db.run()` 有注入与破坏性操作风险，生产环境应使用**只读账号 / 白名单校验 / 沙箱执行**。原书示例用本地演示库未展开此话题。

---

#### 10.4 Generating a semantic SQL query（p272）

标准 [[Text-to-SQL]] 生成的是**严格 SQL**：依赖精确匹配（exact string match）与数值比较的传统关系操作（SELECT、JOIN、WHERE、GROUP BY）。如果想检索「与用户意图**意思相近**」的结果，就需要从标准 SQL 升级为**语义 SQL 检索（semantic SQL search / SQL similarity search，本书两者互换使用）**。

##### 10.4.1 Standard SQL query（p273）

标准 SQL 按**精确匹配**过滤：

```sql
SELECT first_name, last_name FROM user WHERE first_name = 'Roberto'
```

只返回名字恰为 Roberto 的记录——Robert、Rob、Robbie、Roby、Robin、Roe、Bobby、Bob、Bert 都不会被召回。

用 `LIKE` 可以做**部分匹配**放宽一点：

```sql
SELECT first_name, last_name FROM user WHERE first_name LIKE 'Rob%'
```

能召回 Roberto、Robert、Rob、Robbie、Roby、Robin（都含前缀 "Rob"），但 **Roe、Bobby、Bob、Bert 仍然漏掉**——它们不含字符串 "Rob"。

> [!note] 本节的核心对照
> | 查询方式 | 能召回 Roberto? | Robert/Rob/Robbie/Roby/Robin? | Roe/Bobby/Bob/Bert? |
> |---|---|---|---|
> | `= 'Roberto'`（精确） | ✅ | ❌ | ❌ |
> | `LIKE 'Rob%'`（前缀） | ✅ | ✅ | ❌ |
> | 语义 SQL（嵌入相似度排序） | ✅ | ✅ | ✅ |
> 这张表就是「为什么需要语义 SQL」的全部理由。

##### 10.4.2 Semantic SQL query（p274）

随着 LLM 兴起，若干关系数据库已支持基于**嵌入**而非精确匹配的语义检索。代表是 **[[pgvector]]**（PostgreSQL 扩展），提供基于欧氏距离或余弦距离的向量相似度检索——按**含义**而非字面返回结果。

##### 10.4.3 Creating the embeddings（p274）

用 pgvector 扩展传统 SQL 的三步：

1. **加向量列**：为每个要语义检索的字段加 `VECTOR` 类型列：
   ```sql
   ALTER TABLE user ADD COLUMN first_name_embedding VECTOR
   ```
2. **计算嵌入**，两种途径：
   - **库内计算**——若 PostgreSQL 内有自定义函数 `calculate_my_embedding()`，可原地更新：
     ```sql
     UPDATE user SET first_name_embedding = calculate_my_embedding(first_name)
     ```
   - **外部计算（LangChain）**——用 `OpenAIEmbeddings` 生成后经 pgvector API 写回（Listing 10.10，p274–275）：

```python
db = SQLDatabase.from_uri(YOUR_DB_CONNECTION_STRING)
embeddings_model = OpenAIEmbeddings()

first_names_resultset_str = db.run('SELECT first_name FROM user')
first_names = [fn[0] for fn in eval(first_names_resultset_str)]  # 从结果字符串提取名字列表
first_names_embeddings = embeddings_model.embed_documents(first_names)
fn_emb = zip(first_names, first_names_embeddings)               # 名字 ↔ 嵌入配对
for fn, emb in fn_emb:
    sql = f'UPDATE user SET first_name_embeddings = ARRAY{emb} WHERE first_name = "{fn}"'
    db.run(sql)
```

> [!warning] 原书代码不一致（p274–275）
> `ALTER TABLE` 添加的列名是 `first_name_embedding`（单数），而 Listing 10.10 的 UPDATE 语句写的是 `first_name_embeddings`（复数）——**同一节内列名前后不一致，复现时需统一**。另外 `eval()` 解析 `db.run()` 的字符串结果、以及 f-string 拼接 SQL，均为演示性写法，生产环境有注入风险。

##### 10.4.4 Performing a semantic SQL search（p275）

嵌入就位（并给相关列建索引以保证大数据集性能）后，用 pgvector 的距离操作符 `<->` 做相似度排序：

```python
embedded_query = embeddings_model.embed_query("Roberto")
query = ('SELECT first_name FROM user WHERE first_name_embeddings IS NOT NULL '
         'ORDER BY first_name_embeddings <-> "{embedded_query}"')
db.run(query)
```

返回 Roberto 的各种变体，**包括 Roe、Bobby、Bob、Bert**——精确匹配和 LIKE 都漏掉的语义近邻。

##### 10.4.5 Automating semantic SQL search（p275）

最后一步与生成传统 SQL 完全同构：设计一个 prompt 自动生成**语义 SQL**（含嵌入相似度排序子句），经设计、实现、测试后集成进 [[LCEL]] 全链——应用即可在 pgvector 或任何支持 ARRAY（或类似）类型的 SQL 库上自动生成语义检索，并把结果交给 LLM 合成。

##### 10.4.6 Benefits of a semantic SQL search（p275）

- **语义过滤 + 精确匹配可组合**；也支持**多个语义过滤器**；
- 在多表 JOIN 查询中尤其强大，可与传统 SQL 过滤叠加，实现高度细腻的检索；
- 后文（10.2/第 12 章）会展示在**向量库**中组合 metadata 与语义过滤达到类似效果，但 **SQL 中使用多个语义过滤器更灵活，尤其面对复杂查询**。

> [!note] 一句话总结 10.4
> 语义 SQL = 在关系库里给字段挂 [[嵌入]] 列 + 用距离排序替代字符串匹配；它是 [[Text-to-SQL]] 与向量检索的杂交技术，兼具 SQL 的组合表达力与语义召回能力。

---

#### 10.5 Generating queries for a graph database（p276）

图数据库以图格式存储、导航和查询数据：**节点=实体，边=关系**，适合构建[[知识图谱]]，面向需要高级推理、推断与可解释性的专业领域。

> [!info] 建议复习原书图表：第 276 页 - 图 10.4
> 数据的图表示：节点 Roberto（Person）、SoftwareDevelopment（Profession）、InterMilan（SoccerTeam）、SerieA（SoccerLeague）；边 hasOccupation、isFanOf、playsIn。
> 核心结论：**图结构能直接表达多元关系网络，这是表格模型难以自然覆盖的表达力**。

**表示与查询语言的分裂（p276）**：图数据库**没有通用标准**。
- **RDF（Resource Description Framework）**：以三元组（subject–predicate–object）表示：

```
(Roberto, hasOccupation, SoftwareDeveloper)
(Roberto, isFanOf, InterMilan)
(InterMilan, playsIn, SerieA)
```

  对应的 RDF 序列化（Turtle 语法，p276）：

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

- **私有表示**：[[Neo4j]] 用 [[Cypher]]，另有 Gremlin 等，不用 RDF/[[SPARQL]]。

**LLM 让图数据库更易用的三个抓手（p277）**：

| LLM 能力 | 说明 | 推荐模型档位（原书） |
|---|---|---|
| 实体与关系抽取 | 从非结构化文本抽取实体、关系甚至整图，直接入图库 | — |
| 自动查询生成 | 从自然语言生成复杂 Cypher/SPARQL；**精心设计的 few-shot prompt（含示例）效果最好** | 高精度模型如 GPT-5 |
| 自然语言答案 | 把查询结果（如 RDF）转回自然语言：喂「原始问题 + 生成的查询 + 结果」给专用 prompt | 低成本模型如 GPT-5-nano 即可 |

> [!info] 建议复习原书图表：第 278 页 - 图 10.5
> Knowledge Graph RAG（KG-RAG）架构：与向量库 RAG 同构，只是把查询生成器换成 **SPARQL generator**——问题 → SPARQL → 图库执行 → 返回相关图分支 → 与原问题一起送 LLM 合成。
> 核心结论：**KG-RAG 是 RAG 模式在图数据源上的平移，架构思维完全复用**。

**LangChain 支持**：Neo4j、Amazon Neptune 等图数据库；本书不深入 KG-RAG，建议查 LangChain 文档与示例。

**Neo4j QA chain 的 Cypher 生成 prompt 模板（p277）**——要点：只准用 schema 提供的关系类型与属性、不解释不道歉、只返回 Cypher 语句、附 few-shot 示例：

```text
CYPHER_GENERATION_TEMPLATE = """Task:Generate Cypher statement to query a graph database.
Instructions:
Use only the provided relationship types and properties in the schema.
Do not use any other relationship types or properties that are not provided.
Schema:
{schema}
Note: Do not include any explanations or apologies in your responses.
Do not respond to any questions that might ask anything else
than for you to construct a Cypher statement.
Do not include any text except the generated Cypher statement.
Examples: Here are a few examples of generated Cypher for particular questions:
# How many people played in Top Gun?
MATCH (m:Movie {title:"Top Gun"})<-[:ACTED_IN]-()
RETURN count(*) AS numberOfActors
The question is:
{question}"""
```

> [!note] 前沿趋势：知识图谱嵌入（p278）
> 图数据库正演化出 **knowledge graph embeddings**：给知识图谱补充文本描述与嵌入，在传统图查询之外支持语义检索——结构化知识 + LLM 弹性结合，是 GraphRAG 的增强方向。延伸阅读：Nature 论文《A Type-Augmented Knowledge Graph Embedding Framework for Knowledge Graph Completion》；系统教程推荐 Bratanič & Hane《Essential GraphRAG》（Manning, 2025）。

---

#### 10.6 Chain routing（p279）

真实应用的内容往往分散在**多种存储**：向量库存非结构化文本、关系库存结构化数据、文档库存半结构化内容、图库存实体关系；甚至要按任务连不同 LLM（有的更准、有的更便宜）。于是 RAG 架构常演化成**树状分支**，每个分支针对特定查询/任务优化。

> [!info] 建议复习原书图表：第 279 页 - 图 10.6
> 带分支的复杂 RAG 架构：question router 在最前端分流——「旅游目的地事实类问题」走向量库分支（self-query generator + vector store retriever），「住宿特惠类问题」走 SQL 分支（SQL generator + SQL DB retriever），两个分支汇合到同一个 prompt → LLM → 答案。
> 核心结论：**路由器是异构 RAG 的总开关，各分支的查询生成器与检索器可以完全不同**。

要把问题送进正确的链，需要一个**路由链（routing chain）**：分析问题、判定哪条链最适合处理它。

##### 10.6.1 Setting up data retrievers（p280）

复用前文的向量库与 SQL 库，定义两条检索链：

```python
from typing import Literal
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field
from langchain_core.runnables import RunnableLambda

# 分支1：向量库检索链（取问题字段 → ChromaDB 检索 top-2）
tourist_info_retriever_chain = RunnableLambda(
    lambda x: x['question']) \
       | uk_with_metadata_collection.as_retriever(
           search_kwargs={'k':2})

# 分支2：SQL 检索链（生成 → 清洗 → 执行，来自 10.3）
uk_accommodation_retriever_chain = full_sql_gen_chain \
    | sql_query_exec_chain | StrOutputParser()
```

> [!note] 设计要点
> 两条链的**输入形状不同**：向量库链期望 dict（`x['question']`），SQL 链期望 `{"question": ...}`；统一封装成 Runnable 后，路由器返回哪条链、上层 RAG 就用哪条链的接口。

##### 10.6.2 Setting up the query router（p280）

**Listing 10.11：用 LLM function call 实现结构化路由器（p280–281）**——核心是 Pydantic 模型 `RouteQuery`，`datasource` 字段是 `Literal["tourist_info_store", "uk_booking_db"]` 二选一：

```python
class RouteQuery(BaseModel):
    """Route a user question to the most relevant datasource."""
    datasource: Literal["tourist_info_store", "uk_booking_db"] = Field(
        ...,
        description="""Given a user question, route it either to a tourist info
        vector store or a UK accommodation booking relational database.""",
    )

llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY, model="gpt-5-nano")
structured_llm_router = llm.with_structured_output(RouteQuery)  # LLM function call

system = """You are an expert at routing a user question
to a tourist info vector store or to an UK accommodation booking relational database.
The vector store contains tourist information about UK destinations.
Use the vector store for general tourist information questions on UK destinations.
For questions about accommodation availability or booking, use the UK Booking database."""
route_prompt = ChatPromptTemplate.from_messages(
    [("system", system), ("human", "{question}")])
question_router = route_prompt | structured_llm_router
```

**测试（p281）**：

```python
question_router.invoke({"question": "Have you got any offers in Brighton?"})
# → datasource='uk_booking_db'   （住宿/优惠 → SQL 库）
question_router.invoke({"question": "Where are the best beaches in Cornwall?"})
# → datasource='tourist_info_store'  （旅游信息 → 向量库）
```

> [!info] 建议复习原书图表：第 280 页 - Listing 10.11（代码清单）
> 路由器 = system prompt（描述每个数据源的职责）+ `with_structured_output` 绑定 Literal 枚举。
> 核心结论：**用 Literal 类型约束 + 字段 description 是实现「LLM 分类器」的最小完备模式**——输出被强制约束在合法枚举内，无需解析自由文本。

**Listing 10.12：retriever chooser（p282）**——把路由结果映射到检索链：

```python
retriever_chains = {
    'tourist_info_store': tourist_info_retriever_chain,
    'uk_booking_db': uk_accommodation_retriever_chain
}
def retriever_chooser(question):
    selected_data_source = question_router.invoke({"question": question})
    return retriever_chains[selected_data_source.datasource]

chosen = retriever_chooser("Tell me about events or festivals in the UK town of Newquay")
# → first=RunnableLambda(...) last=VectorStoreRetriever(tags=['Chroma', ...], search_kwargs={'k': 2})
```

字典 `retriever_chains` 充当「枚举值 → 检索链实例」的分派表；测试输出确认选择的是 Chroma 向量检索链。

##### 10.6.3 Integrating the chain router into a full RAG chain（p282）

**Listing 10.13：完整的路由 + 检索 + 合成 RAG 链（p282–283）**。prompt 中特意告诉 LLM 如何解读 SQL 返回的结构化上下文（元组含义、0.2 = 20% 折扣）：

```python
from langchain_core.runnables import RunnablePassthrough
rag_prompt_template = """
Given a question and some context, answer the question.
If you get a structured context, like a tuple, try to infer the meaning of the components:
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
            "context": {"question": RunnablePassthrough()} | chosen_retriever,
            "question": RunnablePassthrough(),
        }
        | rag_prompt | llm | StrOutputParser()
    )
    return full_rag_chain.invoke(question)
```

**端到端测试（p283–284）**：

| 问题 | 路由结果 | 最终答案（节选） |
|---|---|---|
| "Give me some offers for Cardiff, including the accommodation name" | `uk_booking_db` → SQL 链 | "One offer for Cardiff is the **Early Bird Discount** at Cardiff Camping, which provides a 20% discount." |
| "Tell me about events or festivals in the UK town of Newquay" | `tourist_info_store` → 向量链 | "In Newquay, the **Cornish Film Festival** is held annually each November... the UK's surfing capital... Boardmasters festival..." |

两种情况下链都正确路由、检索并合成了连贯答案。上下文经 `RunnablePassthrough` 分发：`context` 走选中的检索链，`question` 原样进 prompt。

> [!note] 路由模式总结
> 1. 定义 `Literal` 枚举 + description 的 Pydantic 路由模型；
> 2. system prompt 写清**每个数据源的边界**（「一般旅游信息→向量库；住宿/预订→SQL 库」）；
> 3. 字典分派表 + `retriever_chooser` 完成物理路由；
> 4. RAG prompt 里补充**结构化上下文的解读规则**（元组=优惠、数字=折扣百分比）。
> 这套「**静态路由表 + LLM 动态分类**」组合是异构 RAG 的通用骨架。

---

#### 10.7 Retrieval postprocessing（p284）

用前面所有技术提升检索效果后，你手上会有一份来自内容库的 chunk（节点）列表。**在送 LLM 合成答案之前**，还可以做后处理：过滤掉不太相关的内容，保证 LLM 得到简洁、准确的上下文。

> [!info] 建议复习原书图表：第 284 页 - 图 10.7
> 检索后处理在 RAG 流水线中的位置：查询重写 → 多查询检索（Query 1..n 各自返回结果）→ **Retrieval postprocessor** 过滤 → 仅高质量结果进 LLM。
> 核心结论：**后处理位于「检索」与「生成」之间，是上下文质量进入 LLM 前的最后一道闸门**。

> [!note] 检索后处理技术家族（本章 vs 延伸）
> 本章覆盖四种：**相似度阈值过滤、关键词过滤、时间加权、RRF 重排序**。完整的后处理家族还包括**[[上下文压缩]]**（contextual compression，抽取/压缩每个 chunk 中真正相关的部分）与基于交叉编码器的 **[[重排序]]** 模型——**本章正文未展开这两项**（压缩与 reranker 在 RAG 生态中同样常见），复习时注意区分「书里讲的」与「生态里有的」。

##### 10.7.1 Similarity postprocessors（p285）

最直接的做法：对相似度分数设 **cutoff**——低于相似度阈值（或距离超过阈值）的 chunk 直接丢弃。

LangChain 中在执行搜索**之前**设定阈值：`search_type="similarity_score_threshold"`，阈值放在 `search_kwargs`：

```python
score_threshold_similartity_retriever = vector_store.as_retriever(
    search_type="similarity_score_threshold",
    search_kwargs={"score_threshold": 0.6}
)
doc_chunks = score_threshold_similartity_retriever \
    .get_relevant_documents("What are the best beaches in Cornwall?")
```

只返回相似度 **> 0.6** 的文档，确保只有高相关内容进入 LLM。

> [!warning] 两处注意（p285）
> 1. 变量名 `score_threshold_similartity_retriever` 中的 "similartity" 是原书拼写笔误（正确为 similarity）；
> 2. 原书此处用的是 `get_relevant_documents()`——这是 LangChain **已弃用**的旧方法，全书其他地方均用 `.invoke()`，复现时建议统一用 `.invoke()`。

##### 10.7.2 Keyword postprocessors（p285）

按关键词过滤检索结果：**必须包含**某些词、**必须不含**另一些词。

LangChain **没有内置**关键词后处理器，Python 自行实现（演示用途）：

```python
selected_chunks = [c for c in chunks
             if set(c.split()).intersection(required_keywords)
            and not set(c.split()).intersection(excluded_keywords)]
```

- `set(c.split()).intersection(required_keywords)` 非空 → 含必选词；
- `not set(...).intersection(excluded_keywords)` → 不含排除词。

> [!warning] 演示代码缺陷
> 该片段中 `chunks`、`required_keywords`、`excluded_keywords` 均未在本节定义，纯为示意；`c.split()` 按**精确词**匹配，不做词形归一（复数/大小写差异会漏配）。

##### 10.7.3 Time weighting（p285）

按「最近是否被访问过」给 chunk 加权：在每个 chunk 的 metadata 里放 `last_accessed_at` 时间戳，每次访问后更新：

```python
[Document(page_content='this is some content of a chunk',
  metadata={'last_accessed_at': datetime.datetime(2024, 1, 2, 14, 18, 22, 53225),
            'created_at': datetime.datetime(2023, 12, 11, 11, 21, 12, 55466),
            'buffer_idx': 1})]
```

然后使用 `TimeWeightedVectorStoreRetriever`，同时按相似度与新鲜度排序：

```python
retriever = TimeWeightedVectorStoreRetriever(
    vectorstore=vectorstore,
    decay_rate=1e-10, k=3
)
```

调整公式（p286）：

```
adjusted_similarity_score = similarity_score + (1.0 - decay_rate) ** hours_passed
```

新近且相关的内容排名更高，保证回答的时效性。

> [!note] 参数直觉
> `decay_rate` 越小、时间衰减越慢（`1e-10` 表示几乎不衰减，适合以「天」为单位的长周期记忆）；`hours_passed` 为距上次访问的小时数——`(1-decay_rate)^hours` 随时间指数下降，相当于给「刚被访问过的 chunk」一个指数衰减的加分。

##### 10.7.4 RAG fusion（Reciprocal Rank Fusion）（p286）

第 9 章的**多查询生成**（[[MultiQueryRetriever]]）自动从多个查询的合并结果中选相关答案；若想要**对结果排序的更细控制**，用 **RRF（Reciprocal Rank Fusion，倒数排名融合）**。

**出处**：Cormack、Clarke、Buttcher《Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods》。打分公式：

$$\text{rrf\_score} = \frac{1}{\text{rank} + k}$$

- `rank`：文档在当前（单查询）结果列表中的排名；
- `k`：平滑常数，控制已有排名的权重（实现中取 `k=60`）。

每个文档的 RRF 分数**在所有生成的查询上累加**；全部算完后按累计 RRF 分数重排序，把 top 结果送 LLM。

> [!info] 建议复习原书图表：第 287 页 - 图 10.8
> RAG fusion 工作流：初始问题 → multiple query generator 生成 Query 1..n → 每条查询各自检索 → 所有结果用 RRF 统一重排序 → 只把 top-m 送 LLM。
> 核心结论：**RAG fusion = 多查询生成（第 9 章）+ RRF 跨排名融合重排序**，比 MultiQueryRetriever 的黑盒去重选集更可控。

**第一步：生成多个查询（Listing 10.14，p287–288）**——复用第 8 章套路：prompt 要求生成 5 个问题的不同版本以克服距离相似度检索的局限，用自定义 `LineListOutputParser` 按行解析：

```python
multi_query_gen_prompt_template = """
You are an AI language model assistant. Your task is
to generate five different versions of the given user
question to retrieve relevant documents from a vector
database. By generating multiple perspectives on the
user question, your goal is to help the user overcome
some of the limitations of the distance-based similarity search.
Provide these alternative questions separated by newlines.
Original question: {question}
"""
multi_query_gen_prompt = ChatPromptTemplate.from_template(
    multi_query_gen_prompt_template)

class LineListOutputParser(BaseOutputParser[List[str]]):
    """Parse out a question from each output line."""
    def parse(self, text: str) -> List[str]:
        lines = text.strip().split("\n")
        return list(filter(None, lines))      # 去掉空行

questions_parser = LineListOutputParser()
llm = ChatOpenAI(model="gpt-5", openai_api_key=OPENAI_API_KEY)
multi_query_gen_chain = multi_query_gen_prompt | llm | questions_parser
```

> [!note] 原书 NOTE（p288）
> 多查询生成选用 **GPT-5**（而非 mini/nano）——更可能产出高质量查询、最终合成更准确的响应。对比：路由器（10.6.2）用 gpt-5-nano 就够，**查询质量敏感的环节值得用强模型**。

**第二步：RRF 算法（Listing 10.15，p288–289）**（改编自 langchain 官方教程）：

```python
def reciprocal_rank_fusion(results_groups: list[list], k=60):
    """接受多组已排好序的文档与可选参数 k（RRF 公式中的平滑常数）"""
    indexed_results = {}
    for group_id, results_group in enumerate(results_groups):
        for local_rank, doc in enumerate(results_group):
            indexed_results[(group_id, local_rank)] = doc   # 按(组,排名)索引

    fused_scores = {}
    for key, doc in indexed_results.items():
        group_id, local_rank = key
        if key not in fused_scores:
            fused_scores[key] = 0                            # 首次出现初始化为0
        fused_scores[key] += 1 / (local_rank + k)            # RRF 公式累加

    reranked_results = [
        (indexed_results[key], score)
        for key, score in sorted(fused_scores.items(),
                                 key=lambda x: x[1], reverse=True)]  # 按分数降序
    return reranked_results
```

> [!warning] 原书 RRF 代码疑似缺陷（p288–289）
> `fused_scores` 的 key 是 `(group_id, local_rank)` 元组——**同一文档在不同查询组中出现时 key 不同，分数无法跨组累加**。而 RRF 的定义恰恰是「同一文档在多个排名中的分数求和」。严格实现应以**文档本身（或其 id）为 key** 累加 `1/(rank+k)`；原书（及所引教程）代码按组内排名独立打分，实际效果退化为按组内排名的一次性打分。复现/考试时按公式定义理解，代码按此思路修正。

**第三步：组装 RAG fusion 检索链（p289）**——多查询生成 → `retriever.map()`（每条查询并行检索）→ RRF 融合 → 取 top 3：

```python
retriever = uk_with_metadata_collection.as_retriever(search_kwargs={'k':3})
top_three_results = RunnableLambda(lambda x: x[0:3])
rag_fusion_retrieval_chain = multi_query_gen_chain \
    | retriever.map() | reciprocal_rank_fusion \
    | top_three_results

docs = rag_fusion_retrieval_chain.invoke({"question": question})
len(docs)
```

**第四步：融入完整 RAG 链（Listing 10.16，p289–290）**：

```python
rag_prompt_template = """
Given a question and some context, answer the question.
If you do not know the answer, just say I do not know.
Context: {context}
Question: {question}
"""
rag_prompt = ChatPromptTemplate.from_template(rag_prompt_template)

rag_chain = (
    {
        "context": {"question": RunnablePassthrough()} | rag_fusion_retrieval_chain,
        "question": RunnablePassthrough(),
    }
    | rag_prompt | llm | StrOutputParser()
)
```

**端到端测试（p290）**：`user_question = "Can you give me some tips for a trip to Brighton?"`，输出 8 条结构化建议（5 月 Brighton Festival & Fringe、5 英里长的 shingle 海滩、火车交通便利、按预算选择食宿、注意安全、查 Brighton & Hove 市政会网站等）。

---

#### 本章小结（Summary，p291）

- RAG 架构可扩展到**异构数据源**：向量库 + SQL 库 + 图库 + API 组合在同一个系统里；
- **混合检索**（hybrid search）= 稠密检索（嵌入语义）+ 稀疏检索（[[BM25]] 关键词），用 **RRF** 合并结果以平衡语义与词法相关性；
- SQL 库存结构化数据（客户订单、财务记录）；**text-to-SQL** 系统负责「自然语言问题 → SQL → 执行 → 返回结果」；
- 图库用节点/边建模实体关系，「谁向谁汇报」「概念间最短路径」类查询高效；
- **查询路由**用 LLM 分类把问题导向正确的存储后端："What did the CEO say in Q3?" → 向量库；"How many units sold last quarter?" → SQL 库；路由 prompt 应提供 few-shot 示例（Vector store—What did the CEO say about revenue? / SQL—How many units sold? / Graph—Who reports to the VP?）；
- **RRF 合并多次检索**：按文档在每个排名中的位置（1/rank）打分、跨排名求和、按总分重排；
- [[BM25]] 需要倒排索引结构，很多向量库不原生支持；LangChain 的 `BM25Retriever` 只适用于**内存文档列表**，无法扩展到百万级文档；
- **fallback 逻辑**：主数据源返回空时尝试备选源（如向量库 miss 后转 SQL 库查结构化替代信息）；
- 合并 BM25 与向量检索的套路：各自取 top-k → RRF 融合 → 合并集作为 LLM 上下文；
- 图库用 [[Cypher]]，text-to-Cypher 与 text-to-SQL 同理，LangChain 提供 [[Neo4j]] 集成；
- **在带标注的查询上测试路由准确率**（多少百分比路由到了正确数据源），据此调整分类标准或 few-shot 示例。

> [!warning] Summary 与正文的覆盖差异（p291–292）
> 小结中「hybrid search 细节、BM25Retriever 扩展性、fallback 逻辑、路由准确率测试」等要点在**本章正文并未展开演示**（部分属于第 9 章/工程实践延伸），复习时以正文实验为准、小结当检查清单用。

---

#### 复习检查清单：第10章

- [ ] 1. 向量库的稠密检索与稀疏检索在「索引结构、相似度计算、适用场景」上有何差异？稀疏检索的分词与 LLM 的 tokenization 有何不同？
- [ ] 2. LLM 应用中四类内容库（向量/关系/文档/图）各自的数据形态、查询语言与 LLM 能提供的帮助是什么？
- [ ] 3. 什么是 self-querying？它如何把「元数据过滤」与「语义搜索」组合成一次查询？
- [ ] 4. 给 chunk 附加关键词元数据的三种方式分别是什么？
- [ ] 5. 10.2.1 的 ingestion 中，元数据在哪一步挂到 Document 上？chunk_size/chunk_overlap 分别是多少？
- [ ] 6. 显式 metadata filter、SelfQueryRetriever、LLM function call 三种查询方式的优劣与成本差异是什么？
- [ ] 7. SelfQueryRetriever 中 `AttributeInfo` 的作用是什么？为什么说它「引入额外成本与延迟」？
- [ ] 8. function-call 方案里 `DestinationSearch.content_search` 存的是什么？为什么不能直接用原始问题做语义查询？
- [ ] 9. `Comparison` / `Operation` / `ChromaTranslator` 三者在把结构化查询翻译成 Chroma filter 的流程中各扮演什么角色？最终 filter 长什么样（写出 `{'$and': ...}` 结构）？
- [ ] 10. Rajkumar et al. 论文发现 text-to-SQL 的主要幻觉是什么？推荐用什么 prompt 结构缓解？
- [ ] 11. `create_sql_query_chain` 生成的 SQL 为什么不能直接执行？Listing 10.9 的清洗链要求 LLM 遵守哪些规则？
- [ ] 12. 写出「生成→清洗→执行」SQL 全链的 LCEL 表达式，并说明 `QuerySQLDataBaseTool` 的角色。
- [ ] 13. UkBooking 数据库有哪 6 张表？Offer 查 Cardiff 优惠需要 JOIN 哪几张表？
- [ ] 14. 精确匹配 `= 'Roberto'`、`LIKE 'Rob%'`、语义 SQL 三种查询各自能/不能召回哪些名字变体？
- [ ] 15. 用 pgvector 实现语义 SQL 的完整步骤（加列→算嵌入→查询）是什么？`<->` 操作符做什么？
- [ ] 16. 计算嵌入的「库内计算」与「外部计算（LangChain）」两种途径分别怎么做？
- [ ] 17. 语义 SQL 相比向量库中的「metadata + 语义过滤」组合，优势在哪里？
- [ ] 18. RDF 三元组的结构是什么？写出 (Roberto, isFanOf, InterMilan) 的 Turtle 表示。
- [ ] 19. 图数据库的查询语言生态为什么是分裂的？SPARQL 与 Cypher 分别对应哪类系统？
- [ ] 20. LLM 让图数据库更易用的三个抓手是什么？哪些环节原书建议用强模型、哪些用便宜模型？
- [ ] 21. KG-RAG 架构与向量库 RAG 的结构差异是什么（对照图 10.5）？
- [ ] 22. Cypher 生成 prompt 模板（Neo4j QA chain）有哪四条核心约束？为什么 schema + few-shot 缺一不可？
- [ ] 23. 实现查询路由器的四个步骤（Literal 枚举模型 → system prompt → 分派表 → RAG prompt）分别解决什么问题？
- [ ] 24. 路由 RAG 的 prompt 为什么要专门解释「结构化上下文中 0.2 表示 20%」？
- [ ] 25. 相似度阈值后处理器如何配置（search_type、search_kwargs）？被丢弃的 chunk 满足什么条件？
- [ ] 26. 关键词后处理器的 Python 实现逻辑是什么？它有哪些局限（LangChain 是否内置）？
- [ ] 27. 时间加权检索的调整公式是什么？`decay_rate` 与 `hours_passed` 各自如何影响排名？`1e-10` 的 decay_rate 意味着什么？
- [ ] 28. RRF 公式是什么？k 的作用是什么？为什么 RRF 分数要跨查询累加？
- [ ] 29. RAG fusion 检索链的 LCEL 组装顺序是什么？`retriever.map()` 与 `top_three_results` 各做什么？
- [ ] 30. 原书 RRF 实现以 `(group_id, local_rank)` 为 key 累加分数，与 RRF 定义有什么矛盾？应如何修正？
- [ ] 31. 多查询生成环节原书为什么选 GPT-5 而不是 nano？路由器却用 nano，这个模型选型原则是什么？
- [ ] 32. Summary 提到的路由 fallback 逻辑与路由准确率测试方法分别是什么？

## Part 5 AI agents（p293）

> [!abstract] Part 5 主线：从确定性工作流到完整智能体生态
> 本篇把全书内容收拢：从 [[RAG]]/工作流式的静态流程，升级为 [[LangGraph]] 中能**思考、决策、行动**的工具型 [[Agent]]；再扩展到 [[多智能体系统]]（路由 + [[Supervisor]] 协作）；最后通过 [[MCP]]（Model Context Protocol）接入远程工具生态，并补齐 memory、guardrails、observability 三件生产化能力。

**本篇三大跃迁**：

| 跃迁 | 关键词 | 解决的问题 |
|---|---|---|
| 工作流 → Agent | 动态决策、[[工具调用]] | 逻辑无法预先写死，需 LLM 按上下文选工具、定顺序、拼参数 |
| 单 Agent → 多 Agent | [[Supervisor]]、worker、handoff | 单个专职 agent 覆盖不了跨领域的复合请求 |
| 本地工具 → 远程工具 | [[MCP]] server/client/host | 每个团队重复包装同一批 API，集成成本不可扩展 |

生产化三件套（p293）：[[Memory]]（长期上下文）、[[Guardrails]]（安全护栏）、[[Observability]]（可观测/可追溯）——同时保证系统韧性与可调试性。

> [!tip] 复习定位
> Part 5 的统一主题是**实用性**：agent 不只要聪明，还要可靠（reliable）、透明（transparent）、可维护（maintainable）。复习时始终用这三把尺子检验每种架构。

---

### 第 11 章 Building tool-based agents with LangGraph（p295）

> [!abstract] 本章主线
> 从第 5 章的理论区分出发，动手构建一个**多工具旅行信息 agent**：先手写 [[工具调用]] 协议的每个细节（state、tool 执行节点、LLM 节点、[[StateGraph]] 组装、REPL），再用 LangGraph 预构建 [[ReAct]] agent 重构精简，最后用 [[LangSmith]] 补回可观测性。本章的单/多工具 agent 是第 12 章 [[多智能体系统]] 的积木。

**回顾第 5 章的核心区分**（p295-296）：

| | Agentic workflow | Agent |
|---|---|---|
| 决策方式 | 确定性：流程图 + 依赖应用状态的条件分支 | 动态：LLM 基于任务演进上下文做上下文敏感决策 |
| 建模方式 | LangGraph 节点图 + 硬编码条件路由 | LLM 选择用哪些工具、什么顺序 |
| 决策时机 | 预先写死 | 逐步展开——边评估上一步输出边调整下一步 |

本章覆盖：用 [[LangGraph]] 构建 LLM 驱动的 agent、注册工具、调试 agent 执行与工具调用、预构建组件简化开发、用 [[LangSmith]] 观察执行（p295）。

---

#### 11.1 Starting simple: Building a single-tool travel info agent（p296）

首个 agent 只有一个工具：基于 [[Chroma]] 向量库的 retriever，回答 Cornwall 目的地/度假村问题，语料来自 Wikivoyage（www.wikivoyage.org），内容切块后入向量库（p296）。向量库构建手法直接复用第 8 章（8.3/8.4）高级 [[RAG]] 的成果，本章聚焦 **agent 机制**而非检索本身。

##### 11.1.1 Project setup（p296）

**环境搭建步骤**（VS Code，Cursor 同样适用）：

1. 在 ch11 项目文件夹创建并激活虚拟环境：
```powershell
PS C:\Github\building-llm-applications\ch11> python -m venv env_ch11
PS C:\Github\building-llm-applications\ch11> .\env_ch11\Scripts\activate
(env_ch11) PS C:\Github\building-llm-applications\ch11> pip install -r .\requirements.txt
```
2. 项目根目录建 `.env`，写入 `OPENAI_API_KEY=<Your OPENAI_API_KEY>`（p297）。
3. `.vscode/launch.json` 配置调试器（p297）：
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

**文件命名约定**：`main_x_y.py` —— x 是特性编号（`main_01_01.py` 初始旅行 agent，`main_02_01.py` 加天气工具），y 是该特性的迭代版本号。便于版本对比与渐进式学习（p297）。

> [!note] 原书声明（p297）
> 示例代码**刻意简化**以聚焦核心功能，省略了错误处理与防御式编程——这是学习性取舍，不是生产范式。

##### 11.1.2 Loading environment variables（p297）

脚本顶部（import 之后）加载环境变量（清单 11.1）：

```python
load_dotenv()   # 从 .env 文件加载环境变量
```

##### 11.1.3 Preparing the travel information vector store（p297）

**构建流水线**：下载 Wikivoyage 页面 → `RecursiveCharacterTextSplitter(chunk_size=1024, chunk_overlap=128)` 重叠切块 → `OpenAIEmbeddings` 嵌入 → 存入 [[Chroma]] [[向量数据库]] → `as_retriever()` 转成 retriever（清单 11.2，p298）：

```python
UK_DESTINATIONS = [
    "Cornwall",
    "North_Cornwall",
    "South_Cornwall",
    "West_Cornwall",
]

async def build_vectorstore(
    destinations: Sequence[str]) -> Chroma:
    """Download Wikivoyage pages and create a Chroma vector store."""
    urls = [f"https://en.wikivoyage.org/wiki/{slug}"
        for slug in destinations]
    loader = AsyncHtmlLoader(urls)
    print("Downloading destination pages ...")
    docs = await loader.aload()
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=1024, chunk_overlap=128)
    chunks = sum([splitter.split_documents([d])
        for d in docs], [])
    print(f"Embedding {len(chunks)} chunks ...")
    vectordb_client = Chroma.from_documents(
        chunks, embedding=OpenAIEmbeddings())
    print("Vector store ready.\n")
    return vectordb_client

_ti_vectorstore_client: Chroma | None = None

def get_travel_info_vectorstore() -> Chroma:
    global _ti_vectorstore_client
    if _ti_vectorstore_client is None:
        if not os.environ.get("OPENAI_API_KEY"):
            raise RuntimeError(
                """Set the OPENAI_API_KEY env variable and re-run.""")
        _ti_vectorstore_client = asyncio.run(
            build_vectorstore(UK_DESTINATIONS))
    return _ti_vectorstore_client

ti_vectorstore_client = get_travel_info_vectorstore()
ti_retriever = ti_vectorstore_client.as_retriever()
```

> [!info] 建议复习原书图表：第 298 页 - 清单 11.2（向量库准备）
> 核心结论：**单例模式（`_ti_vectorstore_client` 全局缓存）保证向量库只构建一次**，避免每次请求重复下载/嵌入；retriever 是 agent 访问旅行知识的唯一接口。

**关键参数速记**：
- 目的地列表：Cornwall / North_Cornwall / South_Cornwall / West_Cornwall（可扩展）
- 切块：`chunk_size=1024`，`chunk_overlap=128`（重叠保证上下文连贯）
- 缺 `OPENAI_API_KEY` 时抛 `RuntimeError`，这是全脚本仅有的防御代码

---

#### 11.2 Enabling agents to call tools（p299）

向量库 retriever 就绪后，下一步是**把检索能力暴露为 agent 可调用的工具**——这是现代 agent 框架的核心进步：[[工具调用]]。

##### 11.2.1 From function calling to tool calling（p299）

**演化脉络**：OpenAI 最初推出 **function calling**（模型按 prompt 需求请求特定函数并传结构化参数）→ 演化为更通用的 **tool-calling 协议**（现在各大 LLM 供应商广泛支持）→ 模型不仅能调自定义函数，还能调内置/外部"工具"（代码执行、外部 API 查询等）（p299）。

> [!note] Tool 的定义（p299）
> **Tool 是 LLM 可通过 tool-calling 协议调用的任何外部函数、服务或能力**——跑代码、查数据库、调 API——通过传入结构化输入、接收结构化输出，把模型能力扩展到文本生成之外。

**为什么需要 tool calling 而不是直接 REST API？**（p299）
关键答案是**灵活性**：我们选择 agent 而非固定 agentic workflow，正是因为**无法预先知道**：需要哪些工具、以什么顺序调用、用户问题如何映射到工具参数。硬编码 API 调用不够用。Agent 的强项是动态决策：选对工具、定对调用顺序、把输入塑形成工具参数。现代 LLM 被显式训练过这种行为（如 OpenAI Responses API 把 tool calling 内建进响应协议）。

**[[ReAct]] 模式**（p300）：Yao et al. 2022 论文 "ReAct: Synergizing Reasoning and Acting in Language Models"（https://arxiv.org/abs/2210.03629）。LLM 交错执行**推理步（thoughts）**与**工具调用（actions）**：把任务拆小、在合适处用工具、逐步合成答案。

ReAct 循环 6 步（p300）：
1. 用户 Query 进入
2. **Reason**：LLM 分析输入、决定下一步
3. **Act**：调用一个或多个工具（语义搜索 / API）
4. **Evaluate**：工具结果返回
5. **Reason**：把新信息纳入思考——可能再触发工具调用
6. 信息足够 → 输出 **Final Answer** 给用户

> [!info] 建议复习原书图表：第 300 页 - 图 11-1
> 核心结论：ReAct 模式是 **Reason ⇄ Act 的交替循环**——Agent 在"思考"与"执行工具"之间来回切换，直到认为上下文足够才产出最终答案；这一循环是所有现代 agent 实现的心脏。

> [!note] Responses API 加速了迁移（p301）
> OpenAI **Responses API** 专为结构化工具使用设计，在 agentic 应用中已基本取代旧的 Completion API——这是 function calling → tool calling 演化提速的直接推手。

##### 11.2.2 How tool calling works with LLMs（p301）

OpenAI tool calling 支持多种工具类型：用户自定义函数、code interpreter、原生能力（如 web browsing）。**注册工具 = 暴露函数签名（name + parameters）+ 文字描述**；模型在运行时依据用户输入和对话上下文决定何时、如何使用（p301）。

LangGraph 注册工具有**类式**与**装饰器式**两种方式，本书用装饰器式（简洁）。用 `@tool` 把语义搜索封装成工具（清单 11.3，p301）：

```python
@tool
def search_travel_info(query: str) -> str:
    """Search embedded Wikivoyage content for
    information about destinations in England."""
    docs = ti_retriever.invoke(query)
    top = docs[:4] if isinstance(docs, list) else docs
    return "\n---\n".join(
        d.page_content for d in top)
```

`@tool` 装饰器保证函数的**名称、描述、参数 schema** 全部对 LLM 可见。函数取用户 query → 在向量库中做语义搜索 → **最多返回 top 4 结果**，用 `\n---\n` 拼接成单个字符串。

> [!warning] 易错点
> **docstring 不是注释，是工具的"产品说明书"**——LLM 完全靠它判断何时调用这个工具、传什么参数。docstring 含糊 = 工具选错/参数错。

##### 11.2.3 Registering tools with the LLM（p301）

**路径一：OpenAI API 层手工注册**（清单 11.4，p302，仅示意、不在本书源码中）——手工定义 JSON schema：

```python
search_travel_info_tool = {
    "type": "function",
    "function": {
        "name": "search_travel_info",
        "description": "Search embedded Wikivoyage content for information
        about destinations in England.",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "A natural language
                    query about a destination in England."
                }
            },
            "required": ["query"]
        }
    }
}
response = client.chat.completions.create(
    model="gpt-5",
    messages=[
        {"role": "user", "content": "Tell me about surfing in Cornwall."}
    ],
    tools=[search_travel_info_tool],
    tool_choice="auto",
)
```

要点：`tools=[...]` 注册工具列表；`tool_choice="auto"` 让模型自主决定是否/何时调用；模型决定调用时在响应中返回结构化 tool call，**你的应用**负责真正执行 Python 函数、把结果回传给 LLM（p302）。

**路径二：LangChain 自动注册**（清单 11.5，p303）：

```python
TOOLS = [search_travel_info]
llm_model = ChatOpenAI(
    model="gpt-5-mini",
    use_responses_api=True)
llm_with_tools = llm_model.bind_tools(TOOLS)
```

LangChain 自动完成 Python 函数 ↔ OpenAI 工具协议的翻译：**从函数签名和 docstring 自动生成 JSON schema**。此后模型收到用户消息即可自主决定是否/何时调用已注册工具。

> [!info] 建议复习原书图表：第 303 页 - 清单 11.5（LangChain 注册工具）
> 核心结论：三行完成注册——TOOLS 列表、`ChatOpenAI(model="gpt-5-mini", use_responses_api=True)` 启用 [[Responses API]]、`bind_tools` 绑定；`use_responses_api=True` 是让 [[LangChain]] 走新版 [[工具调用]] 协议的开关。

> [!info] 建议复习原书图表：第 302 页 - 清单 11.4（手工工具 schema）
> 核心结论：`bind_tools` 的底层就是这份 JSON schema——name / description / parameters(type, properties, required) 三要素；理解它才能理解 LLM "看见"的工具到底是什么。

> [!note] 非 OpenAI 模型（p303）
> 不用 OpenAI 或不用 Responses API 也能做 tool calling，但响应能力与结构可能不同；旧 Completion API 仍可用，但 agentic 场景推荐 Responses API。

##### 11.2.4 Agent state: Tracking the conversation（p303）

Agent 的状态极简——就是**整个对话的消息序列**：

```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], operator.add]
```

`Annotated[..., operator.add]` 表示状态更新时**消息是追加（add）而非覆盖**——HumanMessage、AIMessage、ToolMessage 依序累积，构成 agent 的全部工作记忆。

> [!note] 消息类型即协议（p303）
> [[AgentState]] 中流动的是三类 [[LangChain]] 消息：`HumanMessage`（用户）、`AIMessage`（LLM，含 `tool_calls`）、`ToolMessage`（工具结果，含 `tool_call_id`）——[[ReAct]] 循环的每一步都表现为这三类消息的追加。

##### 11.2.5 Executing tool calls（p303）

工具执行核心：检查 LLM 最新消息 → 抽出其中的 tool calls → 按名调用函数、传参 → 每个输出包成 ToolMessage 追加回 state。手写实现（清单 11.6，p304）：

```python
class ToolsExecutionNode:
    """Execute tools requested by the LLM in the last AIMessage."""
    def __init__(self, tools: Sequence):
        self._tools_by_name = {t.name: t for t in tools}

    def __call__(self, state: dict):
        messages: Sequence[BaseMessage] = state.get("messages", [])
        last_msg = messages[-1]
        tool_messages: list[ToolMessage] = []
        tool_calls = getattr(last_msg, "tool_calls", [])

        for tool_call in tool_calls:
            tool_name = tool_call["name"]
            tool_args = tool_call["args"]
            tool = self._tools_by_name[tool_name]
            result = tool.invoke(tool_args)
            tool_messages.append(
                ToolMessage(
                    content=json.dumps(result),
                    name=tool_name,
                    tool_call_id=tool_call["id"],
                )
            )
        return {"messages": tool_messages}

tools_execution_node = ToolsExecutionNode(TOOLS)
```

四个关键细节：
- `{t.name: t for t in tools}`：按名建索引，O(1) 查工具
- **一条 AIMessage 可含多个 tool_calls**，节点逐个执行（并行工具调用）
- `content=json.dumps(result)`：结果序列化为 JSON 字符串
- `tool_call_id`：把 ToolMessage 与对应的 tool call **配对**——LLM 靠它知道哪个结果回应哪次请求

> [!tip] 实战中不必手写（p304）
> LangGraph 内置 `ToolNode` 与手写的 `ToolsExecutionNode` 功能等价，生产代码一行即可：
> ```python
> tools_execution_node = ToolNode(TOOLS)
> ```

##### 11.2.6 The LLM node: Coordinating reasoning and action（p305）

LLM 节点把 state 中的消息整体转发给绑定了工具的 LLM（清单 11.7，p305）：

```python
def llm_node(state: AgentState):
    """LLM node that decides whether to call the search tool."""
    current_messages = state["messages"]
    response_message = llm_with_tools.invoke(current_messages)
    return {"messages": [response_message]}
```

**节点的两种输入情形，两种输出**（p305）：
- 最后一条是用户问题 → LLM 可请求一次或多次工具调用来取信息
- 最后是工具结果 → LLM 整合、继续推理 → 产出最终答案**或**再要更多工具调用

返回的 AIMessage：最终答案放 `content` 字段，工具请求放 `tool_calls` 字段。**这个反应式循环（reactive loop）是所有现代 agent 实现的心脏**。

---

#### 11.3 Assembling the agent graph（p305）

在 [[LangGraph]] 中，agent = 有向图：**节点**是组件（LLM、工具执行器），**边**是节点间数据/控制的流动。单工具旅行 agent 的图组装（清单 11.8，p306）：

```python
builder = StateGraph(AgentState)
builder.add_node("llm_node", llm_node)
builder.add_node("tools", tools_execution_node)
builder.add_conditional_edges("llm_node",
    tools_condition)
builder.add_edge("tools", "llm_node")
builder.set_entry_point("llm_node")
travel_info_agent = builder.compile()
```

五行组装逻辑：加 LLM 节点 → 加 tools 节点 → LLM 节点接**条件边**（由 `tools_condition` 裁决去向）→ tools 节点固定回流 LLM 节点 → 设入口为 `llm_node` → `compile()` 编译成可 `invoke()` 的 agent。

---

#### 11.4 Understanding the agent graph structure（p306）

图由**两个节点**构成（图 11-2）：
- **LLM 节点**：负责推理、生成 tool calls
- **tools 节点**：执行被请求的工具、返回结果

对话流在两节点间交替，正是 11.2.1 的 [[ReAct]] 模式的图化。

**条件边的裁决逻辑**——`tools_condition`（LangGraph 预构建工具函数）检查 LLM 最新消息（p306）：

| LLM 最新消息 | 路由去向 | 含义 |
|---|---|---|
| 含 `tool_calls` 属性（请求一个或多个工具调用） | 节点 `"tools"` | 继续行动（Act） |
| 无 `tool_calls` | `END` 节点 | 结束图、产出最终答案 |

这一机制让 agent 在**每一轮**动态决定：继续推理 / 行动 / 结束交互。

**入口点**：显式 `set_entry_point("llm_node")` 保证每个用户问题先经 LLM 处理；等价写法是 `graph_builder.add_edge(START, "llm_node")`（p306）。

> [!info] 建议复习原书图表：第 306 页 - 图 11-2
> 核心结论：条件边 `tools_condition` 是整张图的"方向盘"——有 tool_calls 去 tools 节点、没有就到 `__end__`；tools → llm_node 的回边构成 ReAct 循环。

> [!warning] 原书图 11-2 的笔误
> 原书图 11-2 中 LLM 节点被排印为 "**lim_node**"，应为 `llm_node`。复习时以正文/清单 11.8 的代码为准。

---

#### 11.5 Running the agent chatbot: The Read-Eval-Print Loop（p307）

最后一环是用户界面——经典 **[[REPL]]（Read-Eval-Print Loop）** 循环（清单 11.9，p307）：

```python
def chat_loop():
    print("UK Travel Assistant (type 'exit' to quit)")
    while True:
        user_input = input("You: ").strip()
        if user_input.lower() in {"exit", "quit"}:
            break
        state = {"messages":
            [HumanMessage(content=user_input)]}
        result = travel_info_agent.invoke(state)
        response_msg = result["messages"][-1]
        print(f"Assistant: {response_msg.content}\n")

if __name__ == "__main__":
    chat_loop()
```

流程：监听输入 → 包成 `HumanMessage` 构造初始 state → `travel_info_agent.invoke(state)` 调用 agent 图 → 取 `result["messages"][-1]`（最后一条 AIMessage 即答案）→ 打印。输入 `exit`/`quit` 退出。

---

#### 11.6 Executing a request（p307）

##### 11.6.1 Step-by-step debugging（p308）

**断点设置**（p308）：在三个函数开头各放断点，然后 F5 启动调试：
1. `search_travel_info()`
2. `ToolsExecutionNode.__call__()`
3. `llm_node()`

**完整请求执行时序**（问句：`Suggest three towns with a nice beach in Cornwall`）：

**① 向量库创建**（p308）：脚本启动即构建向量库（首次运行会下载 + 嵌入，见启动输出，图 11-3）。

> [!info] 建议复习原书图表：第 308 页 - 图 11-3
> 核心结论：启动期输出显示"Downloading destination pages → Embedding N chunks → Vector store ready"三段流水线日志，单例缓存后后续请求不再重建。

**② chatbot 循环启动**：等待输入。

**③ LLM 节点激活**（p308）：断点命中 `llm_node()`，检查 `state["messages"]` 只有一条 HumanMessage。单步（F10）越过 `llm_with_tools.invoke(...)` 后检查 `response_message`（p309）：

```python
AIMessage(content=[],
    tool_calls=[
        {'name': 'search_travel_info',
         'args': {'query': 'beach towns in Cornwall'},
         'id': 'call_L4PwmeyLkrkYX2PfC2gY6ri6', 'type': 'tool_call'},
        {'name': 'search_travel_info',
         'args': {'query': 'best beaches in Cornwall'},
         'id': 'call_XPNctNtyIKVetJa3ruM9z7d5', 'type': 'tool_call'},
        {'name': 'search_travel_info',
         'args': {'query': 'top seaside towns Cornwall'},
         'id': 'call_RAWMLwdFVALuIbJxWKfta5yp', 'type': 'tool_call'}],
    ...)
```

> [!note] 关键观察（p309）
> LLM **一次生成了 3 个并行 tool calls**，且对原始问题做了**查询改写（[[查询改写]]）**（三个角度：beach towns / best beaches / top seaside towns）以最大化信息覆盖——这正是第 9 章讲的 query rewriting，但**无需手工实现，LLM 自动完成**。

**④ tools 执行节点**（p309）：条件边的 `tools_condition` 检测到 tool_calls → 路由到 `ToolsExecutionNode.__call__()`。此时 `state["messages"]` 为 [HumanMessage, AIMessage(tool_calls)]：最后一条 AIMessage **content 为空**（还没回答，缺信息），但携带待执行的 tool calls。节点逐个提取 name/args 并 `result = tool.invoke(tool_args)`，每个检索结果包成 ToolMessage。

**⑤ 工具结果回传 LLM**（p309-310）：回到 `llm_node()`，此时消息序列为：

```
[HumanMessage(问题),
 AIMessage(content=[], tool_calls=[×3]),
 ToolMessage(tool_call_id='call_L4Pw...'),
 ToolMessage(tool_call_id='call_XPNc...'),
 ToolMessage(tool_call_id='call_RAWM...')]
```

再次 `invoke` 后，`response_message` 的 `content` 被填充（Newquay / St Ives / Falmouth 及各自海滩），**`tool_calls` 字段消失**——LLM 不再需要外部工具，已合成最终回答（p310）。

**⑥ 完成请求**（p310）：离开 `llm_node()` 后 `tools_condition` 找不到 tool_calls → 流向 END。`travel_info_agent.invoke(state)` 返回的 `result["messages"]` 以含答案的 AIMessage 收尾，chatbot 打印答案并等待下一问。

> [!note] 消息序列范式（p310）
> 一次典型请求的消息链固定为：
> `HumanMessage → AIMessage(tool_calls) → ToolMessage×N → AIMessage(答案)`
> 调试任何 [[Agent]] 时先检查这条链在哪一环断了。

---

#### 11.7 Expanding your agent: Adding a weather forecast tool（p311）

真实旅行建议常依赖**动态实时信息**（天气）。本节给 agent 加第二个工具，让它基于当前条件回答。

##### 11.7.1 Implementing a mock weather service（p311）

先把 `main_01_01.py` 复制为 `main_02_01.py`（版本追踪）。天气 mock 服务（清单 11.10，p311）：

```python
class WeatherForecast(TypedDict):
    town: str
    weather: Literal["sunny", "foggy", "rainy", "windy"]
    temperature: int

class WeatherForecastService:
    _weather_options = ["sunny", "foggy", "rainy", "windy"]
    _temp_min = 18
    _temp_max = 31

    @classmethod
    def get_forecast(cls, town: str) -> Optional[WeatherForecast]:
        weather = random.choice(cls._weather_options)
        temperature = random.randint(cls._temp_min, cls._temp_max)
        return WeatherForecast(town=town,
             weather=weather,
             temperature=temperature)
```

Mock 设计：天气从 4 种状况中随机选，温度取 **18–31°C**（Cornwall 典型夏季区间），返回类型化的 `WeatherForecast`（TypedDict + `Literal` 约束枚举值）。后续可换成真实天气 API。

> [!info] 建议复习原书图表：第 311 页 - 清单 11.10（WeatherForecastService）
> 核心结论：mock 服务用 `Literal["sunny","foggy","rainy","windy"]` + `random.randint(18, 31)` 模拟真实 API 的返回分布；工具层与服务层分离，将来可无缝替换为真实天气源。

##### 11.7.2 Creating the weather forecast tool（p312）

用 `@tool` 包装 mock 服务（p312）：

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

返回值是**结构化 dict**（weather + temperature）；无数据时返回结构化错误 `{"error": ...}` 而非裸字符串——这是 Summary 中强调的最佳实践（p319）。

##### 11.7.3 Updating the agent for multi-tool support（p312）

多工具升级只需改 TOOLS 列表（p312）：

```python
TOOLS = [search_travel_info, weather_forecast]
llm_model = ChatOpenAI(
    model="gpt-5-mini",
    use_responses_api=True
)
llm_with_tools = llm_model.bind_tools(TOOLS)
```

> [!note] 架构级结论（p313）
> **加新工具不需要改 agent 图结构**——所有编排由 LLM 和 tool-calling 协议接管。这种模块化、增量式扩展正是 [[LangGraph]] + [[LangChain]] agentic 系统强大之处。

---

#### 11.8 Executing the multi-tool agent（p312）

##### 11.8.1 Running the multi-tool agent (initial behavior)（p313）

测试问句：`Suggest two Cornwall beach towns with nice weather`。断点设在工具执行节点、LLM 节点及 `weather_forecast()` 开头。

**首次观察到的行为**（p313）：

```python
[{'name': 'weather_forecast', 'args': {'town': 'Newquay'}, ...},
 {'name': 'weather_forecast', 'args': {'town': 'Falmouth'}, ...}]
```

LLM 直接凭"内部知识"挑了两个城镇（Newquay、Falmouth）查天气，**完全没有调用语义搜索工具**。

> [!warning] 反直觉行为：LLM 绕过工具（p313）
> 这不是 bug，而是 LLM 依预训练知识"抄近路"：默认回答它已经"知道"的东西，而非查询你提供的最新数据。对可靠性与准确性而言**必须避免**——否则 agent 输出等于不受控的参数化记忆（幻觉风险）。这正是下节 system guidance 要解决的问题。

##### 11.8.2 Improving LLM tool usage with system guidance（p313）

**两层修正**（复制为 `main_02_02.py`）：

**① 显式工具描述**——`@tool(description=...)` 覆盖 docstring（p313）：

```python
@tool(description="""Search travel information
about destinations in England.""")
def search_travel_info(query: str) -> str:
    ...

@tool(description="Get the weather forecast, given a town name.")
def weather_forecast(town: str) -> dict:
    ...
```

**② 注入引导性 SystemMessage**——修改后的 `llm_node()`（清单 11.11，p314）：

```python
def llm_node(state: AgentState):
    """LLM node that decides whether to call the search tool."""
    current_messages = state["messages"]
    system_message = SystemMessage(content="""You are a helpful assistant
    that can search travel information and get the weather forecast.
    Only use the tools to find the information
    you need (including town names).""")

    current_messages.append(system_message)
    response_message = llm_with_tools.invoke(current_messages)
    return {"messages": [response_message]}
```

关键句是 **"Only use the tools to find the information you need (including town names)"**——强制城镇名也必须来自工具。

**修正后的执行轨迹**（p314-315）：
1. 第一个 tool call 变为 `search_travel_info(query='beach towns in Cornwall')`——先搜候选城镇，不再凭记忆挑
2. ToolMessage 返回向量库中的候选海滩城镇列表
3. LLM 再对其中两个城镇（如 Newquay、St Ives）发起 `weather_forecast` 调用——**城镇一定来自搜索结果**
4. 若天气不理想（如 foggy/windy），LLM 会**主动追加**更多城镇的天气查询（Perranporth、Falmouth……），直到凑齐两个"好天气"城镇
5. 最终合成有据可依的答案：如 "Perranporth - sunny, 31°C；Falmouth - windy but warm, 28°C"

> [!note] 核心方法（p316）
> **工具描述 + system prompt 双管齐下**，引导 LLM 把工具串成多步、事实锚定（fact-grounded）的工作流：先搜索候选 → 再按实时天气过滤。答案因此既动态又可靠。

> [!info] 建议复习原书图表：第 314 页 - 清单 11.11（Guiding tool selection）
> 核心结论：仅两处改动（description + SystemMessage）就让 LLM 从"内部知识抄近路"转变为"先检索后过滤"的工具链行为——提示工程是控制 [[工具调用]] 行为的第一杠杆。

> [!tip] 练习（p316）
> 把 mock 天气工具换成真实 API（如 OpenWeatherMap，用 LangChain 的 OpenWeatherMap 集成），让 agent 真正实时。

---

#### 11.9 Using prebuilt components for rapid development（p316）

前面从零搭建是为了吃透原理；生产场景要**减样板、提速**，同时保留透明性与可观测性。LangGraph 预构建组件（如 [[ReAct]] agent）封装了大部分编排逻辑。

##### 11.9.1 Refactoring to use the LangGraph ReAct agent（p316）

复制 `main_02_02.py` → `main_03_01.py`，四步重构（p316-317）：

**① 导入 RemainingSteps 工具**（p316）：
```python
from langgraph.managed.is_last_step import RemainingSteps
```

**② 删除手工工具绑定**（p316）：
```python
# 删除这行，预构建 agent 内部处理
llm_with_tools = llm_model.bind_tools(TOOLS)
```

**③ 扩展 AgentState**（p317）：
```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], operator.add]
    remaining_steps: RemainingSteps
```
`remaining_steps` 字段让 agent **可控地管理剩余的 tool-calling 轮数**（防死循环）。

**④ 删除自定义节点与图组装代码**，换成一次 `create_react_agent` 调用（p317）：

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

原来约 30 行的 ToolsExecutionNode + llm_node + StateGraph 组装全部蒸发；system prompt 也从节点内拼接改为 `prompt=` 参数。

##### 11.9.2 Running the prebuilt agent（p317）

运行 `main_03_01.py`，同样的测试问题得到正确、有据可依的答案（St Ives sunny 26°C / Newquay sunny 22°C）——**代码量大幅减少，行为不变**（p317）。

##### 11.9.3 Observing and debugging with LangSmith（p317）

切到高层抽象的常见顾虑：**失去可见性**——agent 内部流程不再像手写代码那样可断点。工具函数仍可直接调试，但 agent 流程本身暴露度下降。[[LangSmith]] 补上这块：对 agent 行为做**全量追踪与检查**——工具调用、LLM 推理、中间状态（p317）。

##### 11.9.4 Enabling LangSmith tracing（p317）

在 `.env` 中加四行（p317-318）：

```ini
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
LANGSMITH_API_KEY="<your-langsmith-api-key>"
LANGSMITH_PROJECT="langchain-in-action-react-agent"
```

重启应用并提问后，登录 https://smith.langchain.com 查看 trace 的三步（p318）：
1. 左侧 Observability 菜单选 **Tracing Projects**
2. 右侧面板点开项目（`langchain-in-action-react-agent`）
3. 打开最新 trace

> [!info] 建议复习原书图表：第 318 页 - 图 11-4
> 核心结论：LangSmith 图形化 trace 展示 agent 回答 "Suggest two Cornwall beach towns with nice weather" 的**每一步**——每次 LLM 调用、每次工具调用、消息流转全部可视化；即使使用预构建 agent 仍保留审计、调试、理解每阶段行为的能力。

> [!note] 组合拳结论（p319）
> **预构建 LangGraph 组件（速度） + LangSmith（可观测性）** = 快速构建健壮、生产就绪的 agentic 应用，且不牺牲透明度与控制力——这是当今众多真实 AI agent 系统的基础工作流。

---

#### Summary（p319）

第 11 章要点清单（p319-320）：

- **两种构建方式**：节点式架构（显式图 + 硬编码条件路由）vs [[ReAct]] agent（内建推理-行动循环 + 自动工具选择）
- **工具注册**：带 type hints 和 docstring 的 Python 函数；**docstring 即工具描述**，指引 LLM 选择
- **描述质量决定工具选择质量**：必须写清输入参数、预期输出、何时使用。范例格式：`search_customer(name: str) -> dict: Finds customer records by name. Use when user asks about specific customer details.`；用样例查询测试描述、对选错工具的描述做修订
- **状态检查（state inspection）是调试核心**：LLM 选了哪个工具、传了什么参数、工具返回了什么、agent 如何据此继续或收尾
- **多工具工作流由 LLM 编排**：如 `search_customer → get_orders → calculate_total` 的链式调用按用户请求自动发生，无硬编码逻辑——通过清晰的工具描述 + 测试验证来"信任但验证"
- **ReAct agent 内建**工具调用、错误管理、重试逻辑
- **LangSmith trace** 捕获完整执行流：LLM 推理步、工具选择决策、中间输出、最终响应；每条 trace 含 **token 计数、延迟、错误状态**
- **工具返回结构化数据**（dict/list 而非字符串），让 LLM 直接取字段而非解析自由文本；错误也结构化：`{"error": "Customer not found", "details": "..."}`（工具逻辑包 try-except）
- **工具型 agent 是 [[多智能体系统]] 的地基**：专职 agent（researcher/writer/reviewer）各有工具集，由 supervisor 协调

#### 复习检查清单：第11章

- [ ] 1. Agentic workflow 与 Agent 的本质区别是什么？各自的决策方式与 LangGraph 建模方式有何不同？
- [ ] 2. 什么是 tool？tool calling 与早期 function calling 的关系和演化方向是什么？
- [ ] 3. 为什么不能只用 REST API 硬编码集成，而必须用 tool calling？关键原因是什么？
- [ ] 4. 画出 ReAct 模式的 6 步循环（Query → … → Final Answer），Reason 和 Act 各在什么条件下发生？
- [ ] 5. `@tool` 装饰器把函数的哪三样信息暴露给了 LLM？docstring 在其中扮演什么角色？
- [ ] 6. 手工向 OpenAI API 注册工具时，JSON schema 必须包含哪三要素？`tool_choice="auto"` 的含义是什么？
- [ ] 7. LangChain 的 `bind_tools(TOOLS)` 底层自动完成了什么翻译工作？
- [ ] 8. `AgentState` 中 `Annotated[Sequence[BaseMessage], operator.add]` 的 `operator.add` 起什么作用？
- [ ] 9. 手写 `ToolsExecutionNode` 时，如何处理一条 AIMessage 里的多个 tool_calls？`tool_call_id` 为什么必须回填到 ToolMessage？
- [ ] 10. LangGraph 内置的哪个类可以替代手写的 ToolsExecutionNode？
- [ ] 11. `llm_node` 的输出 AIMessage 中，`content` 与 `tool_calls` 两个字段分别承载什么？何时只剩其一？
- [ ] 12. 组装单工具 agent 图的 5 条关键语句是什么？`tools_condition` 的两分支路由规则是什么？
- [ ] 13. 设置图入口有哪两种等价写法？
- [ ] 14. REPL chat_loop 中，agent 的最终答案从返回值的哪个位置取出？
- [ ] 15. 逐步调试时，一次典型请求的消息序列固定是什么形态？AIMessage(content=[]) 意味着什么？
- [ ] 16. 多工具场景下 LLM"绕过搜索工具直接挑城镇"的问题是什么原因？如何用两层修正（description + SystemMessage）解决？
- [ ] 17. 加入第二个工具（天气）后，agent 的图结构需要改动吗？为什么？
- [ ] 18. 重构到预构建 ReAct agent 时，AgentState 需要新增哪个字段？它解决什么问题？
- [ ] 19. `create_react_agent` 的四个关键参数是什么？相比手写省掉了哪些代码？
- [ ] 20. 启用 LangSmith 追踪需要在 `.env` 里配置哪四个变量？trace 能看到哪些信息（至少 4 项）？
- [ ] 21. 为什么工具函数应返回结构化 dict/list 而不是字符串？错误路径应返回什么样的结构？

---

### 第 12 章 Multi-agent systems（p321）

> [!abstract] 本章主线
> 单个专职 agent 再强也只覆盖一个领域。本章把第 11 章的旅行信息 agent 升级为 [[多智能体系统]]：先造一个**住宿预订 agent**（hotel SQL 工具 + B&B REST 工具），再用 **router 模式**把两个 agent 接成统一入口（每问只路由一次，one-way ticket），最后用 **[[Supervisor]] 模式**让上层 agent 把下层 agent 当工具反复调用（return ticket），处理跨领域的复合请求。

本章覆盖（p321）：工具连接数据源、用 router 与 supervisor 模式组合多智能体系统、多智能体交互的调试/测试/追踪。

场景设定（p322）：多智能体旅行助手既要答旅行问题，又要能订酒店/B&B——计划行程 + 无缝预订住宿。

---

#### 12.1 Building an accommodation booking agent（p322）

目标：不止于信息检索，还要**能行动**。从工具造起：一个基于本地房间库存数据库的 hotel 工具，一个对接外部 REST API 的 B&B 工具，最终组装成能查/订 Cornwall 酒店与 B&B 房间的 [[ReAct]] 式 agent。

##### 12.1.1 Hotel booking tool（p322）

用 LangChain 的 **SQL Database toolkit** 把 SQL 数据库暴露为一组 agent 工具——agent 通过 tool calls 查询酒店详情、检查房态，**无需在 prompt 里写裸 SQL**（p322）。

数据侧：酒店报价与库存存在本地 SQLite 库 `cornwall_hotels.db`（由后端伙伴维护刷新，开发者只需信任数据在那里）。

> [!warning] 环境提示（p322）
> 原书建议用**纯 Command Prompt（cmd）**启动 SQLite shell，PowerShell 可能报错。SQLite 未安装时见第 10 章 10.3.1 节与附录 D（含加入系统 Path 的步骤）。

搭建步骤（p322-323）：
1. 复制 `main_03_01.py` → `main_04_01.py`
2. 建 `hotel_db` 文件夹，放入 SQL schema 文件 `cornwall_hotels_schema.sql`
3. cmd 中建库并验证：
```bat
\ch11>cd hotel_db
\ch11\hotel_db>sqlite3 cornwall_hotels.db < cornwall_hotels_schema.sql
\ch11\hotel_db>sqlite3 cornwall_hotels.db
sqlite> .tables
sqlite> SELECT * FROM hotels;
sqlite> SELECT * FROM hotel_room_offers;
```

Python 侧（p323）：

```python
from langchain_community.utilities.sql_database import SQLDatabase
from langchain_community.agent_toolkits import SQLDatabaseToolkit

hotel_db = SQLDatabase.from_uri("sqlite:///hotel_db/cornwall_hotels.db")
hotel_db_toolkit = SQLDatabaseToolkit(db=hotel_db, llm=llm_model)
hotel_db_toolkit_tools = hotel_db_toolkit.get_tools()
```

三步：`SQLDatabase.from_uri` 实例化数据库 → `SQLDatabaseToolkit(db=..., llm=...)` 建工具包 → `get_tools()` 取出工具列表（内含 `sql_db_query` 等工具，见 12.3.3 的 trace）。

> [!info] 建议复习原书图表：第 323 页 - SQL 工具包接入三行代码
> 核心结论：[[SQLite]] 经 [[SQLDatabaseToolkit]] 变成 agent 工具只需三行——数据库实例化、工具包构造、取工具；LLM 收到的是带 schema 描述的 `sql_db_query` 等工具，而非裸 SQL 通道。

##### 12.1.2 B&B booking tool（p323）

B&B 数据来自 REST 服务，开发/测试期用 mock。先定义 `BnBBookingService`（清单 12.1，p323-324）：

```python
class BnBBookingService:
    @staticmethod
    def get_offers_near_town(town: str, num_rooms: int) \
        -> List[BnBOffer]:

        mock_bnb_offers = [
            {"bnb_id": 1, "bnb_name": "Seaside BnB",
            "town": "Newquay", "available_rooms": 3,
            "price_per_room": 80.0},
            {"bnb_id": 2, "bnb_name": "Surfside Guesthouse",
            "town": "Newquay", "available_rooms": 2,
            "price_per_room": 85.0},
            # ... 覆盖 Falmouth / Port Isaac / Fowey 等城镇，
            # 共 30 条 mock 数据（bnb_id 1-30）
        ]
        offers = [offer for offer in mock_bnb_offers
            if offer["town"].lower() == town.lower()
               and offer["available_rooms"] >= num_rooms]
        return offers
```

过滤逻辑：城镇名**忽略大小写**匹配 + 可用房数 ≥ 需求房数。

再封装为工具（清单 12.2，p324）：

```python
@tool(description="""Check BnB room availability and
price for a destination in Cornwall.""")
def check_bnb_availability(destination: str, num_rooms: int) \
    -> List[Dict]:
    offers = BnBBookingService.get_offers_near_town(
        destination, num_rooms)
    if not offers:
        return [{"error": f"No available BnBs found
        in {destination} for {num_rooms} rooms."}]
    return offers
```

> [!info] 建议复习原书图表：第 324 页 - 清单 12.2（check_bnb_availability 工具）
> 核心结论：工具签名两个参数（`destination: str` + `num_rooms: int`）经 `@tool(description=...)` 暴露给 LLM；空结果时返回结构化错误列表而非异常——延续第 11 章"结构化返回"的规范。

> [!warning] 原书清单 12.1/12.2 的排版笔误（p324）
> 原书 mock 数据中出现 `"price_per_room": 90.0},,`（连续两个逗号），且清单 12.2 末尾出现**重复的 `return offers` 两行**。均为排版/校对错误，语法上后者甚至是不可达代码，复习时以逻辑为准（单次 return）。

##### 12.1.3 ReAct accommodation booking agent（p325）

合并两类工具并创建 agent（清单代码，p325）：

```python
BOOKING_TOOLS = hotel_db_toolkit_tools + [check_bnb_availability]
accommodation_booking_agent = create_react_agent(
    model=llm_model,
    tools=BOOKING_TOOLS,
    state_schema=AgentState,
    prompt="""You are a helpful assistant that can check
    hotel and BnB room availability and price for a
    destination in Cornwall. You can use the tools to
    get the information you need. If the user does
    not specify the accommodation type, you should
    check both hotels and BnBs.""",
)
```

`BOOKING_TOOLS` = SQL 工具包的全部工具 + B&B 工具。prompt 明确规定：**用户未指定住宿类型时，酒店和 B&B 都要查**。chat_loop 中替换一行：`result = accommodation_booking_agent.invoke(state)`。

实测（p325）：问 `Are there any hotel or BnB rooms available in Penzance?` → agent 同时用了两类工具，答出 Penzance Pier BnB（£95/间）、Cornish Charm BnB（3 间，£87/间）、Penzance Palace 酒店（单 £130 / 双 £200）。原书强烈建议配合断点调试与 [[LangSmith]] trace 理解其推理-行动过程。

> [!warning] 原书 prompt 原文笔误（p325）
> 原书 prompt 原文写作 "If the **users** does not specify..."，应为 "user"；同页答案示例中还出现 "I have found Penzance Pier BnB **with available rooms at** £95"（省略房数）的宽松表述。语义不受影响，照抄 prompt 时可修正为 user。

---

#### 12.2 Building a router-based travel assistant（p326）

两个独立 agent（旅行信息 / 住宿预订）仍是割裂的——只能二选一使用。设计问题：**如何合并成单一对话体验**？常见有效解法：引入 **router agent** 作为智能入口——接收用户消息、判定哪个专职 agent（worker）处理、派发任务。

##### 12.2.1 Designing the router agent（p326）

复制 `main_04_01.py` → `main_05_01.py`。先引入图工作流依赖（p326）：

```python
from langgraph.graph import StateGraph, END
from langgraph.types import Command
```

**① 定义可路由的 agent 集合**（枚举）（p326）：

```python
class AgentType(str, Enum):
    travel_info_agent = "travel_info_agent"
    accommodation_booking_agent = "accommodation_booking_agent"
```

**② 定义 LLM 输出的结构化模型**（[[Pydantic]]）（p326）：

```python
class AgentTypeOutput(BaseModel):
    agent: AgentType = Field(...,
    description="Which agent should handle the query?")
```

**③ 结构化输出路由器**（p326）：

```python
llm_router = llm_model.with_structured_output(AgentTypeOutput)
```

用 [[Structured Output]] 强制 LLM 按 `AgentTypeOutput` 格式返回——**彻底消除字符串解析和手工后处理**，路由结果必为 `travel_info_agent` 或 `accommodation_booking_agent` 二者之一。

##### 12.2.2 Routing logic（p326）

路由器的灵魂是 system prompt（p327）：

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

路由节点实现（清单 12.3，p327）：

```python
def router_agent_node(state: AgentState) -> Command[AgentType]:
    """Router node: decides which agent
    should handle the user query."""
    messages = state["messages"]
    last_msg = messages[-1] if messages else None
    if isinstance(last_msg, HumanMessage):
        user_input = last_msg.content
        router_messages = [
            SystemMessage(content=ROUTER_SYSTEM_PROMPT),
            HumanMessage(content=user_input)
        ]
        router_response = llm_router.invoke(
            router_messages)
        agent_name = router_response.agent.value
        return Command(update=state,
            goto=agent_name)

    return Command(update=state,
        goto=AgentType.travel_info_agent)
```

**执行逻辑拆解**：
- 取 state 中最后一条消息；仅当它是 `HumanMessage` 时做路由判定
- 用 [SystemMessage(路由规则), HumanMessage(用户输入)] 调 `llm_router`
- 从结构化响应取 `router_response.agent.value` 得目标 agent 名
- 返回 `Command(update=state, goto=agent_name)`——**handoff 的实现载体**：`goto` 把对话流重定向到图中对应节点，`update` 可顺带更新状态（本例原样传递）。[[Command]] 是 LangGraph 运行时动态改道（而非预连边）的核心原语
- **默认分支**：最后消息不是 HumanMessage 时兜底路由到 `travel_info_agent`

> [!info] 建议复习原书图表：第 327 页 - 清单 12.3（Router agent node）
> 核心结论：`Command(goto=...)` 是 LangGraph 中实现 **agent 间 handoff** 的原语——路由决策由 LLM 结构化输出产生，跳转由 `Command` 在运行时动态执行，图中无需预写路由边。

##### 12.2.3 Building the multi-agent graph（p328）

组装多智能体图（清单 12.4，p328）：

```python
graph = StateGraph(AgentState)
graph.add_node("router_agent", router_agent_node)
graph.add_node("travel_info_agent",
    travel_info_agent)
graph.add_node("accommodation_booking_agent",
    accommodation_booking_agent)
graph.add_edge("travel_info_agent", END)
graph.add_edge("accommodation_booking_agent", END)
graph.set_entry_point("router_agent")
travel_assistant = graph.compile()
```

**结构特点**：唯二显式声明的边是两个专职 agent → `END`；**router → 专职 agent 的连接在运行时由 LLM 响应经 `Command` 动态决定**，图中不画（p328）。

> [!info] 建议复习原书图表：第 328 页 - 图 12-1
> 核心结论：这是**混合架构（hybrid architecture）**——上层是确定性、workflow 驱动的路由逻辑；下层每个专职 agent 各带工具集（旅行 agent：搜索+天气工具；预订 agent：Hotel DB + B&B 工具），走灵活动态的工具决策。两种范式分层共存。

##### 12.2.4 Trying out the router agent（p329）

运行 `main_05_01.py` 调试模式，两类测试问句（p329）：
- `What are the main attractions in St Ives?` → 路由到旅行信息 agent
- `Are there any rooms available in Penzance this weekend?` → 派发给住宿预订 agent

> [!note] One-way ticket 语义（p329）
> 此设计下**每个用户问题只路由一次、交给单个 agent 处理**——router 做干净无歧义的 handoff，被选中的 agent 直接回复用户后工作流结束。跨两个领域的复合问题无法有效作答——这是 12.3 引入 [[Supervisor]] 的动机。

> [!info] 建议复习原书图表：第 329 页 - 图 12-2
> 核心结论：LangSmith trace 清晰呈现"router 评估意图 → handoff 给最合适的专职 agent → 该 agent 应答并结束"的完整链路——多智能体系统的每次路由决策都可审计。

---

#### 12.3 Handling multi-agent requests with a Supervisor component（p330）

router 架构适合单一目的的查询，但用户问出**跨领域**问题就失效了：

> "Can you find a nice seaside Cornwall town with good weather right now and find availability and price for one double hotel room in that town?"（p330）

这需要两个 agent **协作并共享中间结果**。解法：转向更灵活的协作式架构——多个专职 agent 作为**子工具**被一个更高层的管理者协调。LangGraph 为此提供内置组件 **[[Supervisor]]**：编排多个 agent 协作处理复杂请求。

##### 12.3.1 The Supervisor pattern: An agent of agents（p330）

**概念**：Supervisor 是 "**agent of agents**"——一个编排器，管理一组（本身可能带工具的）agent，决定激活哪个、且**单个工作流中可多次激活同一个**。每个 agent 相当于 Supervisor 可按需调用的一个专职工具（worker）。

**搭建步骤**（p330-331）：
1. 复制 `main_04_01.py` → `main_06_01.py`
2. 安装：`pip install langgraph-supervisor`
3. 导入：`from langgraph_supervisor.supervisor import create_supervisor`

**给每个 agent 起唯一名字**（清单 12.5，p331）——被 Supervisor 管理的 agent 必须可按名寻址：

```python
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
accommodation_booking_agent = create_react_agent(
    model=llm_model,
    tools=BOOKING_TOOLS,
    state_schema=AgentState,
    name="accommodation_booking_agent",
    prompt="""You are a helpful assistant that can check
    hotel and BnB room availability and price for a
    destination in Cornwall. You can use the tools to
    get the information you need. If the user
    does not specify the accommodation type, you
    should check both hotels and BnBs.""",
)
```

与第 11 章的区别仅是多了 `name=` 参数。

**创建 Supervisor**（清单 12.6，p331）：

```python
travel_assistant = create_supervisor(
    agents=[travel_info_agent,
        accommodation_booking_agent],
    model= ChatOpenAI(model="gpt-5",
        use_responses_api=True),
    supervisor_name="travel_assistant",
    prompt=(
        """You are a supervisor that manages two agents:
        a travel information agent and an accommodation booking agent. """
        """You can answer user questions that might require
        calling both agents when needed. """
        """Decide which agent(s) to use for each user request
        and coordinate their responses."""
    )
).compile()
```

> [!note] Supervisor 配置三要点（p331-332）
> 1. 配置方式酷似 ReAct agent，但**传的是 agents 列表而非 tools 列表**——每个 agent 被包装成工具（worker as tool）
> 2. Supervisor 需要分析复杂多步请求并协调多个 agent，**宜用更强模型**（书中用 GPT-5 做任务分解，下层 agent 用 gpt-5-mini）以最大化准确率
> 3. `supervisor_name` + `prompt`（系统提示）规定其"管理两个 agent、按需调用、协调响应"的角色

> [!tip] 模型实验建议（p332）
> 给 Supervisor 换不同模型（如 GPT-5），对比处理越来越复杂、多面问题的能力差异。

chat_loop 照旧只改一行：`result = travel_assistant.invoke(state)`（p332）。

##### 12.3.2 From "one-way" to "return ticket" interactions（p332）

**关键升级**：router 架构中每个问题只路由一次（one-way ticket，单程票）；Supervisor 支持更丰富的交互——**按需调用每个 agent、单个会话中可反复重访同一 agent（return ticket，往返票）**，以收集、合并、推理中间结果，从而处理更精巧、开放式、多部件的查询（p332）。

在图 12-3 的架构中，**高层（Supervisor）与低层（Agent/Tool）的编排都走 tool-based 路线**——最大化灵活性与可组合性；Supervisor 成为中央决策者，确保每个复杂旅行请求激活正确的 agent（或 agent 序列）。

> [!info] 建议复习原书图表：第 332 页 - 图 12-3
> 核心结论：与图 12-1 的混合架构不同，Supervisor 架构**上下两层全是 agentic**——Supervisor 把 agent 当工具调、agent 把工具当能力调，形成统一的 tool-based 编排栈。

> [!warning] 原书图 12-3 图注疑似复制错误（p332）
> 原书图 12-3 的英文图注写的是 "The **router agent** dispatches user queries to either the Travel Information Agent or the Accommodation Booking Agent..."——与图 12-1 的图注几乎一字不差，但该图实际画的是 **Supervisor（travel_assistant supervisor）** 架构（图中有 Supervisor 节点、无 router 节点）。以图形内容与正文为准。

##### 12.3.3 Trying out the Supervisor agent（p333）

运行 `main_06_01.py`（调试模式 + LangSmith tracing），输入复合问题（p333）：

> `Can you find a nice seaside Cornwall town with good weather right now and find availability and price for one double hotel room in that town?`

LangSmith trace（图 12-4）中的关键执行轨迹（travel_assistant 即 Supervisor）：

```
travel_assistant            (Supervisor)
  └─ tools: transfer_to_travel_info_agent        ← 把 agent 当工具调用（handoff）
travel_info_agent
  ├─ tools: search_travel_info                   ← 搜海边城镇
  └─ tools: weather_forecast                     ← 查候选城镇天气
travel_assistant            (Supervisor 回来决策)
  └─ tools: transfer_to_accommodation_booking_agent
accommodation_booking_agent
  ├─ tools: check_bnb_availability               ← 查 B&B
  └─ tools: sql_db_query                         ← 查酒店库
```

> [!info] 建议复习原书图表：第 334 页 - 图 12-4
> 核心结论：Supervisor 的 trace 呈现出比 router 复杂得多的 agent 利用轨迹——`transfer_to_xxx_agent` 本身就是工具调用；**技术上 agents 被编排为 tools，Supervisor 动态管理这种协作**，完整回答了跨两个领域的复合问题。

**请求处理流程总结**：Supervisor 分解复合请求 → handoff 到旅行 agent（其内部又跑 ReAct 工具循环）→ 结果回流 → Supervisor 再 handoff 到预订 agent → 双源查询（B&B + SQL）→ 合成最终答案。全程可见、可 trace。

---

#### Summary（p334）

第 12 章要点清单（p334-335）：

- **Agent 工具不止检索，还能行动**：查 SQL 库取客户记录、发邮件、建 Jira 工单、经 broker API 下交易单
- **Router agent** 用 LLM 分类进站查询并委派专职 agent（如客服 router：账单问题 → billing agent，技术问题 → support agent）；应包含边界情况（模糊查询）的显式判据——定义默认路由或在分类置信度低于阈值时请求澄清
- **[[Supervisor]] agent** 把复杂请求分解为子任务协调多 agent 工作流（如研究型 supervisor：web 搜索、数据库查询、综合写作分派给三个 agent）；比 router 更进一步——多个 agent 可**共同**回答复杂多部件问题
- **Supervisor 需要看到专职 agent 的能力清单**：把各 agent 的工具列表与能力描述写进 supervisor 的规划 prompt
- **LangSmith trace 呈决策树**：哪个 agent 接了查询、调了什么工具、中间结果、最终 handoff 给谁——据此定位瓶颈（慢工具调用、agent 为某类查询选错工具）
- **每个 agent 的角色需精心做 prompt 工程**：明确的作用域、工具列表、应处理的查询示例
- **agent 间传数据用结构化格式（[[JSON]]）而非自然语言**——解析非结构化的 agent 间通信会推高错误率
- **用 tool calling 造 router**：把路由定义为工具，由 LLM 按查询分类选择调用哪个专职 agent；**实现 supervisor 模式时，每个专职 agent 被包装成 supervisor 可调用的工具**
- **状态中追踪 handoff**：state 对象加 `current_agent` 与 `agent_history` 字段，监控工作流每步由谁处理
- **测试 router 准确率**：构建带正确 agent 标注的查询数据集，测分类准确率，据错误分析调整路由逻辑

#### 复习检查清单：第12章

- [ ] 1. 住宿预订 agent 的两类工具分别对接什么数据源？各自如何暴露为 agent 工具？
- [ ] 2. `SQLDatabaseToolkit` 的三步接入流程是什么？它让 agent 免去了在 prompt 中做什么？
- [ ] 3. `check_bnb_availability` 工具的两个输入参数是什么？mock 服务的过滤条件有哪两条？
- [ ] 4. 住宿预订 agent 的 prompt 中规定了什么默认行为（当用户未指定住宿类型时）？
- [ ] 5. Router 模式要解决的设计问题是什么？router agent 在图中扮演什么角色？
- [ ] 6. `AgentType` 枚举 + `AgentTypeOutput` Pydantic 模型 + `with_structured_output` 三者如何配合，消除路由结果的字符串解析？
- [ ] 7. `router_agent_node` 中，什么条件下走 LLM 路由判定？非 HumanMessage 时的默认兜底路由到哪里？
- [ ] 8. `Command(update=..., goto=...)` 分别承担什么职责？为什么说它是 handoff 的实现原语？
- [ ] 9. 多智能体图中唯二显式声明的边是什么？router → 专职 agent 的连接是如何建立的？
- [ ] 10. 图 12-1 所示的"混合架构"中，上层与下层分别采用什么决策范式？
- [ ] 11. Router 架构的 "one-way ticket" 语义是什么？哪类问题会暴露它的局限？举出书中原例。
- [ ] 12. Supervisor 为什么被称为 "agent of agents"？它与 router 的本质区别（调用次数、中间结果共享）是什么？
- [ ] 13. 启用 Supervisor 需要安装什么包、导入什么函数？被管理的 agent 定义时必须新增什么参数？
- [ ] 14. `create_supervisor` 的关键参数有哪些？为什么 Supervisor 层建议用更强的模型（GPT-5）而 worker 层用 gpt-5-mini？
- [ ] 15. "Return ticket" 交互指什么？它使系统能处理什么类型的问题？
- [ ] 16. 复合问题（好天气海边城镇 + 订双人房）在 Supervisor 系统中的完整执行轨迹是什么？`transfer_to_xxx_agent` 是什么性质的操作？
- [ ] 17. 根据 Summary：agent 间传递数据应该用什么格式？为什么？状态里应加哪两个字段来追踪 handoff？
- [ ] 18. 如何科学地测试 router 的分类准确率？（数据集、指标、迭代方法）

---

### 第 13 章 Building and consuming MCP servers（p336）

> [!abstract] 本章主线
> 让 AI agent 可靠地访问外部上下文是应用开发者的核心挑战之一：以往每个数据源都要被包装成工具、协议各异、跨团队重复劳动。[[MCP]]（Model Context Protocol，Anthropic 推出）用**统一协议**让服务方自己把能力暴露为 [[MCP]] server 上的工具，agent（[[MCP]] host）经 [[MCP]] client 连接、像用本地工具一样发现并调用远程工具——集成工作回归源头，开发者专注造 agent。

**三个核心角色**（p336）：

| 角色 | 职责 |
|---|---|
| **MCP server** | 服务方（context provider）通过统一协议把数据/服务**暴露为工具** |
| **MCP client** | agent 侧的连接器，负责发现并调用远程工具 |
| **MCP host** | 承载 agent（及其 client）的应用，即工具的消费方 |

**生态现状**（p337）：MCP 于 **2024 年末**发布后迅速成为事实标准（de facto standard）——OpenAI、Google 等主要 LLM 供应商已在 API/SDK 中采纳；公开 MCP 门户上已有**数千个工具**可直接集成进新旧项目。

本章路线图（p337）：核心协议与架构 → 生态概览（官方/社区 server 索引）→ 动手**构建自己的 MCP server**（AccuWeather 天气数据示例）→ 测试并集成进 agent 应用 → 远程 MCP 工具与本地逻辑组合、client 配置与可靠集成最佳实践。

> [!tip] 衔接提示
> 本章开篇即将 [[工具调用]] 的集成负担从"每个 agent 开发者"转移到"每个服务源头"——复习时对照第 11 章 `bind_tools` 的本地注册流程，体会 [[MCP]] 把"发现工具"这一步也协议化后的差别。

---

#### 13.1 Introduction to MCP servers（p337）

现代 AI agent 依赖外部上下文源——数据库、API、专用服务。传统做法是每个源都包装成 agent 可调用的工具，且通常走 LLM 支持的各种 ad hoc 协议——**能用，但有代价**：每个团队都在写并维护相似的包装器，整个生态重复劳动、集成风格不一致（p337）。

MCP 换了一条路：**不再逼每个开发者重复造轮子，而是让 context provider 自己通过公共协议把数据和服务暴露为工具**。Agent 直接消费这些工具，无需自定义胶水代码——统一方式消除了 agent 开发的大量摩擦，孕育更丰富、更可复用的生态（p337）。

##### 13.1.1 The problem: Context integration at scale（p337）

问题重述（p337）：LLM agent 经由注入请求的工具消费外部数据；每个新上下文源——天气 API、文档数据库、搜索服务——都意味着**再造一个包装工具**并集成进 agent，且各处约定/协议略有出入。这个过程不仅重复，还让同样的工作被无数团队重复一遍。

> [!warning] 规模化困境（p337）
> 想象每个 agent 开发者都在花时间包装同一批公共 API，或每个组织都在为标准服务手搓集成——随着可能的工具与上下文源范围增长，**这种模式根本无法扩展（doesn't scale）**。这是 MCP 诞生的直接动因。

> [!info] 建议复习原书图表：第 337 页 - 图 13-1
> 核心结论：该图对比"每个团队各自包装工具（N × M 集成）"与"服务方经统一协议暴露工具（N + M）"两种模式——MCP 把集成点从消费侧移到**源头**，是消除重复劳动的架构级解法。

> [!abstract] 本部分定位
> 本部分覆盖第13章后半（13.1.2 起）与第14章全部。第13章补完 [[MCP]]（Model Context Protocol）的架构、生态与 SDK 体系，然后动手构建 AccuWeather weather MCP server（[[FastMCP]] 2 + Streamable HTTP），用 [[MCP Inspector]] 与测试 host 验证，最后通过 [[MultiServerMCPClient]] 把远程天气工具接入 travel agent。第14章进入 [[生产化]] 主线：[[记忆]]（LangGraph [[checkpointer]] 短期记忆）与 [[Guardrails]]（router 级 + agent 级双层防护），再纵览长期记忆、[[Human-in-the-loop]]、后置防护、评估与部署。


##### 13.1.2 The solution: The Model Context Protocol（p338）

**核心机制**：MCP 为数据/服务提供方提供**标准化暴露工具**的方式——各服务不再需要每个 agent 单独写包装代码，开发者只需"订阅"现成的 MCP servers，用它们暴露的工具，额外工作量极小。

**架构（经典 client/server，见 p338 图 13.1）**：

| 角色 | 职责 |
|---|---|
| MCP host process | 即 agent 或 AI 应用本体（如 travel agent） |
| MCP client（1..n） | 位于 host 进程内，每个 client 连接一个 MCP server |
| MCP server（本地/远程） | 暴露一组工具（Tool1_1、Tool2_1…），背后是本地文档、远程 DB、在线服务等资源 |

> [!info] 建议复习原书图表：第 338 页 - 图 13.1
> 核心结论：一个 MCP host 进程通过多个 MCP client 同时挂接本地与远程 MCP servers，把本地文档、远程数据库、在线服务统一收敛为**标准化工具接口**——agent 只消费工具、不关心资源在哪。

**关键要点**：
- 架构类比 REST API / WebSocket 的 endpoint 消费模式：**方便随时增删/替换上下文来源**（swap out new sources of context as requirements change）。
- 传输二分：远程 server 走 **Streamable HTTP**（生产环境）；本地 server 走 [[stdio]]（standard input/output，典型用于开发或访问本地文件等本地资源）。本章默认远程模式（哪怕 server 跑在本机）。
- **接入后 MCP 工具与本地工具完全同构**：走相同的 [[tool-calling]] 协议；模块化设计良好的 agent 甚至**一行逻辑都不用改**就能支持远程 MCP 工具。

> [!note] MCP 不止 tools
> MCP 还可标准化 prompts、files 及其他 resources 的共享。本书聚焦工具暴露；深入阅读 Anthropic 的 "Introducing the Model Context Protocol" 文章（anthropic.com/news/model-context-protocol）。

##### 13.1.3 The MCP ecosystem（p339）

自 2024 年底推出以来，MCP 生态扩张极快：OpenAI 与 Google 均已在自家 API 与 agent SDK 中原生集成 MCP；服务提供方纷纷把服务/数据包装成 MCP server，使其即刻"AI-ready"。

**Table 13.1 主要 MCP server 目录（p339）**：

| Portal | 特点 |
|---|---|
| github.com/modelcontextprotocol/servers | Anthropic 官方门户，收录官方 + 社区 servers |
| mcp.so | 社区驱动目录，16,000+ servers |
| smithery.ai | 5,000+ tools，多为 MCP 兼容 |
| mcpservers.org | 约 1,500 个 servers 收录 |

> [!tip] 复习建议
> 结论：agent 越来越能依赖一个**共享工具库**（自建 / 大厂官方 / 社区共享三路并存）。动手造 server 前先查这些目录——目标服务很可能已有官方 MCP server（GitHub、Slack、Google Drive 等）。

#### 13.2 How to build MCP servers（p340）

本节解决三个问题：**用什么资源学**（官方文档/规范）、**用什么工具建**（官方 SDK）、**消费方怎么接**（OpenAI 原生 / FastMCP client / LangChain 集成）。

##### 13.2.1 Essential resources for MCP server development（p340）

- 官方枢纽：**modelcontextprotocol.io**——架构、设计原则、教程、完整协议规范，MCP 开发的第一入口。
- 重点读 **协议规范**（modelcontextprotocol.io/specification）：持续更新，覆盖 transport 机制、安全考量、最佳实践；规范本身**技术无关**（technology-agnostic），任何语言/平台都适用。

> [!warning] 不要从零实现协议
> 理解协议很重要，但在自己的应用里**从零实现 MCP 不被推荐**：等于重复大量已被成熟 SDK 解决的工作。正确姿势是用官方语言专用 SDK。

##### 13.2.2 Official language-specific MCP SDKs（p340）

官方 GitHub 仓库聚合各语言官方 SDK：**Python、JavaScript、Java、Kotlin、C#**。本书主线用 Python，原则通用。Python 侧两代框架：

| 框架 | 定位 | 要点 |
|---|---|---|
| FastMCP 1 | 初代 Python SDK | 社区第一个稳健的 MCP 构建/消费框架（mng.bz/dWpX） |
| [[FastMCP]] 2（本书实战用） | 重大升级 | ① 更容易部署与 server 组合（composition）② 增强的安全特性 ③ 更好的 client 连接与高级能力（如 dynamic tool rewriting 动态工具重写）④ 内置测试工具 + 其他库的集成 hooks |

FastMCP 2 由 github.com/jlowin/fastmcp 活跃维护，文档/教程在 gofastmcp.com/getting-started/welcome。

##### 13.2.3 Consuming MCP servers in LLM applications and agents（p341）

消费侧三种途径（按开放程度）：

1. **OpenAI Responses API 原生执行**：OpenAI API 原生支持公共 MCP server 提供的工具——不仅能发现/引用，OpenAI **还会替你执行**，多数场景无需手写 client 代码。需重点设计**授权策略**：自动批准 vs 交互式确认。
2. **FastMCP client**：企业内网场景（MCP server 只在组织边界内可达，OpenAI 无法代为执行远程工具）——用官方 SDK 的 client 设施直接连接、认证、消费工具。
3. **LangChain/LangGraph 集成**：用 LangChain MCP client 库——尤其 [[MultiServerMCPClient]] 类，通过简单配置接口**聚合多个 MCP server 的工具**。

> [!note] 关键区分
> 途径 1 依赖"OpenAI 能访问到该 MCP server"；企业内网 server 只能走 2 或 3。本书后文对 2（13.3.3 测试 host）和 3（13.4.2 agent 接入）各给一次完整实战。

#### 13.3 Building a weather MCP server（p342）

目标：把前面章节 agent 用的 **mockup 天气工具**替换成基于 **AccuWeather REST API** 的真实 MCP server，并接入既有 agent。路线：**build → test（MCP Inspector → 测试 host）→ connect（agent）**。

##### 13.3.1 Implementing the MCP server（p342）

**准备（API key）**：在 developer.accuweather.com/signup 免费注册 → subscriptions 页面找到 Default App 的 API key → 写入项目 `.env`：

```
ACCUWEATHER_API_KEY=<Your API key>
```

在 ch11 下新建 `mcp` 文件夹，创建 `accuweather_mcp.py`（改编自 github.com/adhikasp/mcp-weather）。**清单 13.1 核心实现**：

```python
import os
from typing import Dict
from fastmcp import FastMCP
from dotenv import load_dotenv
from aiohttp import ClientSession

load_dotenv()                                  # 加载环境变量
mcp = FastMCP("mcp-accuweather")               # 初始化 FastMCP

@mcp.tool(description="""Get weather conditions
for a location.""")                            # 定义 MCP 工具
async def get_weather_conditions(location: str) -> Dict:
    """Get weather conditions for a location."""
    api_key = os.getenv("ACCUWEATHER_API_KEY")
    base_url = "http://dataservice.accuweather.com"
    async with ClientSession() as session:
        # 第一步：城市搜索，解析用户输入拿到 location_key
        location_search_url = f"{base_url}/locations/v1/cities/search"
        params = {"apikey": api_key, "q": location}
        async with session.get(location_search_url, params=params) as response:
            locations = await response.json()
            if response.status != 200:
                raise Exception(f"Error fetching location data: {response.status}, {locations}")
            if not locations or len(locations) == 0:
                raise Exception("Location not found")
        location_key = locations[0]["Key"]
        # 第二步：用 location_key 查当前天气
        current_conditions_url = f"{base_url}/currentconditions/v1/{location_key}"
        params = {"apikey": api_key, "details": "true"}
        async with session.get(current_conditions_url, params=params) as response:
            current_conditions = await response.json()
        if current_conditions and len(current_conditions) > 0:
            current = current_conditions[0]
            current_data = {
                "temperature": {
                    "value": current["Temperature"]["Metric"]["Value"],
                    "unit": current["Temperature"]["Metric"]["Unit"]},
                "weather_text": current["WeatherText"],
                "relative_humidity": current.get("RelativeHumidity"),
                "precipitation": current.get("HasPrecipitation", False),
                "observation_time": current["LocalObservationDateTime"]}
        else:
            current_data = "No current conditions available"
        # 结构化返回
        return {
            "location": locations[0]["LocalizedName"],
            "location_key": location_key,
            "country": locations[0]["Country"]["LocalizedName"],
            "current_conditions": current_data}

if __name__ == "__main__":
    mcp.run(transport="streamable-http",       # Streamable HTTP 传输
        host="127.0.0.1", port=8020, path="/accu-mcp-server")
```

> [!info] 建议复习原书代码清单：第 342-343 页 - 清单 13.1
> 核心结论：一个生产可用的 MCP server 就是"`FastMCP(...)` 实例 + `@mcp.tool` 装饰的 async 函数 + `mcp.run()`"三件套——装饰器从类型提示 `location: str -> Dict` **自动生成 inputSchema/outputSchema**，业务逻辑是对 AccuWeather 的**两段式异步 REST 调用**（先 cities/search 拿 `location_key`，再 currentconditions 查天气）。

**运行命令**（新终端、激活虚拟环境）：

```
C:\Github\building-llm-applications\ch11>env_ch11\Scripts\activate
(env_ch11) ...>cd mcp
(env_ch11) ...>python accuweather_mcp.py
```

启动输出（Uvicorn）：

```
INFO:     Started server process [20712]
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8020 (Press CTRL+C to quit)
```

> [!warning] 原书日志小笔误
> 代码绑定的是 `host="127.0.0.1"`，但 p344 的启动日志显示 `http://0.0.0.0:8020`；而 p350 的服务端日志又显示 `http://127.0.0.1:8020`。两处日志不一致，以代码中的 `127.0.0.1` 为准，不影响理解。

依赖：`fastmcp` 包（即 FastMCP 2）已列在 requirements.txt 中。

##### 13.3.2 Trying out the MCP server with MCP Inspector（p344）

[[MCP Inspector]] 是最快的**交互式**测试方式：连接任意 MCP server、浏览工具、跑实时查询，**零 client 代码**。

**安装与启动**（Node.js 应用，需先装 Node.js；建议在 ch11 下建 `mcp-inspector` 目录）：

```
c:\...\ch11\mcp-inspector> npx @modelcontextprotocol/inspector
```

启动输出要点：Proxy server 监听 **localhost:6277**；UI 运行在 **localhost:6274**，URL 携带 session token（`?MCP_PROXY_AUTH_TOKEN=8722a69c...`）用于认证请求（设 `DANGEROUSLY_OMIT_AUTH=true` 可关闭认证），随后自动打开浏览器。

**连接 Weather MCP server 的四项配置**：

| 配置项 | 值 |
|---|---|
| Transport Type | Streamable HTTP |
| URL | http://127.0.0.1:8020/accu-mcp-server |
| Connection Type | Via Proxy |
| Authentication | 面板中把认证开关拨到关闭 |

连接成功后左侧出现绿色 **Connected** 状态。

> [!info] 建议复习原书图表：第 345-346 页 - 图 13.2 / 图 13.3
> 核心结论：MCP Inspector 的连接面板只需 Transport/URL/Connection Type/Authentication 四项即可挂上任意 Streamable HTTP server——它是 MCP 世界的"Postman"，先在这里验证连通性再写代码。

**测试工具**：顶部 **Tools** 标签 → **List Tools** 按钮 → 出现 `get_weather_conditions` → 点击该工具 → 右侧出现专用面板 → 输入 `Penzance, UK` → **Run Tool** → 面板显示当前天气。

> [!info] 建议复习原书图表：第 347-348 页 - 图 13.4 / 图 13.5
> 核心结论：图 13.5 展示 Run Tool 后返回的 Penzance 实时天气 JSON——证明 server 实现正确；Inspector 还有 Prompts、Resources 两个标签页对应 MCP 的另外两类暴露能力。

> [!note] 环境差异
> 部分系统需用 `http://localhost:8020/accu-mcp-server` 替代 `http://127.0.0.1:8020/accu-mcp-server`（原书 NOTE）。

##### 13.3.3 Consuming the MCP server from a test MCP host（p348）

验证完 server，下一步**程序化**消费：写一个轻量 MCP host（client），`mcp` 目录下新建 `test_accuweather_mcp.py`。**清单 13.2**：

```python
from fastmcp import Client
from fastmcp.client.transports import StreamableHttpTransport
import asyncio

transport = StreamableHttpTransport(
    url="http://localhost:8020/accu-mcp-server")  # 绑定 MCP server 端点
client = Client(transport)                        # 创建 MCP client

async def main():
    async with client:
        print(f"Client connected: {client.is_connected()}")
        tools = await client.list_tools()         # 列出工具
        print(f"Available tools: {tools}")
        if any(tool.name == "get_weather_conditions" for tool in tools):
            result = await client.call_tool(      # 调用工具
                "get_weather_conditions",
                {"location": "Penzance, UK"})
            print(f"Call result: {result}")
    print(f"Client connected: {client.is_connected()}")

if __name__ == "__main__":
    asyncio.run(main())
```

> [!info] 建议复习原书代码清单：第 348-349 页 - 清单 13.2
> 核心结论：FastMCP client 的消费闭环就四步——`Client(transport)` → `async with client` → `list_tools()` → `call_tool(name, args)`；这就是"订阅一个 MCP server"的全部代码。

**运行输出关键结构**（p349-350）：

- `tools` 中每个工具是 `Tool(name='get_weather_conditions', inputSchema={'properties': {'location': {'type': 'string'}}, 'required': ['location'], ...}, outputSchema={...})`；
- 调用结果被包装为 **`CallToolResult`**：含 `content=[TextContent(type='text', text='{"location":"Penzance",...,"temperature":{"value":23.0,"unit":"C"},...}')]`、`structured_content`、`data`、`is_error=False`——与前面章节的标准 tool-calling 协议**完全一致**，证明 MCP server 的返回合规；
- 退出 `async with` 后 `client.is_connected()` 变为 `False`。

**Server 端日志**（对照）：`POST /accu-mcp-server` → `307 Temporary Redirect` → `POST /accu-mcp-server/` → `200 OK`（307 是尾斜杠重定向，属正常现象）。

#### 13.4 Integrating the Weather MCP tool into an agent（p350）

把 travel assistant 的 mock 天气工具升级为 MCP 版：远程天气工具 + 本地旅游信息检索**并存**。

> [!info] 建议复习原书图表：第 350 页 - 图 13.6
> 核心结论：升级后的架构中，travel info agent 作为 MCP host process，通过 Weather MCP Client 挂接"远程 weather MCP server（背后是在线天气服务）"，同时保留本地 search_travel_info 工具——**远程与本地工具在同一 agent 内混用，对 LLM 透明**。

##### 13.4.1 Preparing the travel agent for live weather data（p351）

改造两步：
1. **删除** `weather_forecast` 工具实现与 `WeatherForecastService` 类（含其返回类型）；
2. **替换**为连接 AccuWeather MCP server、动态取回远程工具的 client。

操作：复制 `main_03_01.py` 另存为 `main_07_01.py`，先跑一遍 mock 版找回体感（例：问 Penzance 天气 → 返回编造的 "windy, 21°C"）。

##### 13.4.2 Integrating the AccuWeather MCP tool（p351）

用 LangChain 的 [[MultiServerMCPClient]] 动态取回远程工具：

```python
async def get_accuweather_tools():
    mcp_client = MultiServerMCPClient({
        "accuweather": {
            "url": "http://127.0.0.1:8020/accu-mcp-server",
            "transport": "streamable_http"
        }
    })
    return await mcp_client.get_tools()   # 返回 server 暴露的工具
```

> [!note] 配置即聚合
> `MultiServerMCPClient` 的参数是一个 `{服务名: {url, transport}}` 字典——**加一个新 MCP server 就是加一个键**，多个 server 的工具自动聚合进同一列表。

##### 13.4.3 Updating the agent chat loop（p351）

因为要调用远程工具，chat loop 必须改成 **async**：

```python
async def chat_loop(agent):
    print("UK Travel Assistant (type 'exit' to quit)")
    while True:
        user_input = input("You: ").strip()
        if user_input.lower() in {"exit", "quit"}:
            break
        state = {"messages": [HumanMessage(content=user_input)]}
        result = await agent.ainvoke(state)          # 异步调用 agent
        response_msg = result["messages"][-1]
        print(f"Assistant: {response_msg.content}\n")
```

要点：`agent.ainvoke(state)` 替代同步 `invoke`；从 `result["messages"][-1]` 取最终答案。

##### 13.4.4 Combining local and remote tools（p352）

**清单 13.3**：在 async `main()` 中合并本地与远程工具并建 agent：

```python
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], operator.add]
    remaining_steps: RemainingSteps

async def main():
    accuweather_tools = await get_accuweather_tools()      # 取远程 MCP 工具
    tools = [search_travel_info, *accuweather_tools]       # 本地 + 远程合并
    llm_model = ChatOpenAI(model="gpt-5-mini",
        use_responses_api=True)
    travel_info_agent = create_react_agent(
        model=llm_model,
        tools=tools,
        state_schema=AgentState,
        name="travel_info_agent",
        prompt="""You are a helpful assistant that can search travel
        information and get the weather forecast. Only use the tools
        to find the information you need (including town names).""")
    await chat_loop(travel_info_agent)

if __name__ == "__main__":
    asyncio.run(main())
```

> [!info] 建议复习原书代码清单：第 352 页 - 清单 13.3
> 核心结论：`tools = [search_travel_info, *accuweather_tools]` 一行完成混编；`main()` 与 `chat_loop()` 全链路 async 化后，agent 用本地工具和 MCP 工具的代码路径**没有任何区别**。

##### 13.4.5 Testing and verification（p352）

在 `llm_model` 实例化处打断点，检查 `tools` 列表——应看到两类工具共存：

- `StructuredTool(name='search_travel_info', ...)` —— 本地工具（LangChain 原生形态）；
- `Tool(name='get_weather_conditions', inputSchema={...}, outputSchema={...})` —— MCP 工具（由 LangChain MCP 适配层自动转换）。

实测输出："What's the weather in Penzance?" → "light rain with a temperature of 17°C. The humidity is quite high at 94%."（真实 AccuWeather 数据）。可在 MCP server 终端日志与 [[LangSmith]] trace 中进一步确认工具被按预期调用。

##### 13.4.6 Using the agent for complex queries（p353）

组合推理型查询（按季节调整提问）：

```
You: Suggest two beach Cornwall towns with nice weather
Assistant: Two beach towns in Cornwall are Newquay and St Ives. However,
currently, Newquay is experiencing light rain with a temperature of 17°C,
and St Ives has hazy sunshine... If you prefer nicer weather, St Ives
would be the better choice at the moment.
```

进阶实验：`Suggest two beach Cornwall towns with nice weather; keep trying until you find two with nice weather`——agent 会循环调用天气工具直到满足条件。远程 MCP 工具 + 本地检索组合后，agent 具备了**实时、可行动**的信息能力。

#### 本章小结（Summary，p353）

- MCP 用 [[JSON-RPC]] 2.0 协议提供标准化工具接口：server 暴露 DB 访问、文件操作、API 调用等能力，agent 无需定制集成代码即可发现和消费；**先查厂商是否已有官方 MCP server 再自建**。
- 架构：agent（host）发 JSON-RPC 请求 → MCP server 执行实际操作 → 标准化格式返回；单 agent 可同时连多个 server，视为统一工具生态。
- 构建侧：[[FastMCP]] 2（Python）/ TypeScript SDK 支持装饰器定义工具、类型提示自动生成 schema、内置错误处理。
- 测试：[[MCP Inspector]] 提供 web UI，在生产集成前交互式验证 server 实现。
- 消费侧：OpenAI Responses API 原生支持 MCP 工具调用（无需桥接层）；LangChain/LangGraph 自动把 MCP 工具转为框架原生工具，可与框架工具无缝混用（本地计算函数 → MCP 数据库查询 → 本地格式化函数可在同一工作流中串联，LLM 不区分来源）。
- 部署形态：MCP server 是独立进程，经 [[stdio]] 或 HTTP 通信——本地开发 STDIO 更简单；跨网络生产用 HTTP + 合适的认证。
- 生态：Anthropic、GitHub、Slack 等持续发布官方 MCP servers，学会 MCP 即接入这个扩张中的生态。

#### 复习检查清单：第13章

（覆盖全章，含 MCP 动机、架构、server 构建、agent 集成）

- [ ] 1. MCP 解决的核心痛点是什么？标准化接口让"谁"只需"订阅"即可获得工具？
- [ ] 2. 画出 MCP 架构三角色（host process / client / server）的关系；一个 host 能连几个 server？server 背后可以是什么资源？
- [ ] 3. MCP 通信基于什么 RPC 协议（什么版本）？传输有哪两大类，各自适用什么场景（开发 vs 生产）？
- [ ] 4. 列出至少 3 个 MCP server 目录门户及其规模（含官方仓库）。
- [ ] 5. MCP 官方协议规范在哪里？为什么说它 technology-agnostic？为什么不建议从零实现协议？
- [ ] 6. 官方 SDK 覆盖哪些语言？FastMCP 1 与 FastMCP 2 的区别、FastMCP 2 的四大改进是什么？
- [ ] 7. 消费 MCP server 有哪三种途径？"OpenAI 替你执行远程工具"需要什么前提？企业内网 server 只能走哪两条路？
- [ ] 8. `@mcp.tool` 装饰器如何从函数定义生成 schema？weather 工具的两段式 REST 调用流程（cities/search → ? → currentconditions）分别用什么参数？
- [ ] 9. `mcp.run()` 的关键参数有哪些（transport/host/port/path）？weather server 的完整 URL 是什么？
- [ ] 10. MCP Inspector 如何安装启动？连接 server 要配哪四项？它除了 Tools 还能浏览哪两类 MCP 能力？
- [ ] 11. 测试 host（清单 13.2）的消费闭环四步代码是什么？`CallToolResult` 里包含哪些字段，为什么说它证明返回合规？
- [ ] 12. `MultiServerMCPClient` 的配置结构是什么？加第二个 MCP server 要改哪里？
- [ ] 13. 为什么 agent 接入 MCP 工具后 chat loop 必须改成 async？`ainvoke` 与 `invoke` 的区别？
- [ ] 14. 断点检查 tools 列表时，本地工具与 MCP 工具分别是什么类型对象（StructuredTool vs Tool）？这说明了什么？
- [ ] 15. "Suggest two beach Cornwall towns with nice weather" 这类查询体现了 MCP 工具的什么价值？agent 是如何组合两类工具的？
- [ ] 16. MCP 工具接入后，agent 的业务逻辑需要大改吗？为什么（对 tool-calling 协议而言两者是否同构）？
- [ ] 17. 生产环境中 MCP server 的推荐通信方式与安全要求是什么？本地开发为什么 STDIO 更简单？

### 第 14 章 Productionizing AI agents: Memory, guardrails, and beyond（p355）

> [!abstract] 本章主线
> 让 [[Agent]] 在真实环境里可靠运行，光"连上模型和工具"远远不够。本章聚焦两大 [[生产化]] 支柱：**[[记忆]]**（LangGraph [[checkpointer]] 保存图执行状态快照，实现多轮会话、失败恢复与状态回卷）与 **[[Guardrails]]**（router 级 fail-fast 过滤 + agent 级更严格的 Cornwall 范围防护，输入侧拦截在进 LLM 之前）。最后纵览长期记忆、[[Human-in-the-loop]]、后置防护、[[评估]] 与回归测试、[[LangGraph]] Platform / [[OpenAgentPlatform]] 部署。运行示例仍是 travel assistant。
> 本章三件事：① 用 checkpoints 加短期记忆；② 在多个 workflow 阶段实现 guardrails；③ 生产部署的补充考量。

#### 14.1 Memory（p356）

没有记忆时，用户与 LLM 的每次交互都从零开始——简单 Q&A 尚可，但凡涉及追问、细化、引用历史轮次就立刻崩溃。LangGraph 提供的实现机制是 **checkpoints**。

##### 14.1.1 Types of memory（p356）

[[记忆]] 按作用域分三类：

| 类型 | 作用域 | 典型实现 |
|---|---|---|
| Short-term memory（短期） | 单个会话内（用户↔LLM 一次 session） | in-memory 或 session-scoped store，直到用户达成目标 |
| Long-term user memory（长期·用户级） | 同一用户跨多个会话 | 记住偏好、历史活动 |
| Long-term application-level memory（长期·应用级） | 所有用户、所有会话 | 存对所有人都通用的知识（如当前汇率） |

后两类高度依赖具体系统，本节只讲**短期会话记忆**。

##### 14.1.2 Why short-term memory is needed（p356）

使用 [[tool-calling]] 协议的会话应用，一轮交互固定四步：

1. 用户发消息；
2. LLM 发出 tool calls；
3. 应用执行工具并把结果返回 LLM；
4. LLM 综合出最终答案。

若用户紧接着追问（澄清或关联问题），**无状态系统会丢掉全部上文**，被迫重启对话——既低效又不自然。解法：每轮交互后存下**整段对话历史**，下一轮整体喂回 LLM，使系统有状态，模型才能解析 "same town"、"that hotel" 这类指代。

##### 14.1.3 Checkpoints in LangGraph（p357）

可以只存消息列表，但 LangGraph 给了更通用更强的机制：**checkpointer**。checkpoint 是图执行状态在某一时刻的**快照**——实践中从入口（START 节点）到出口（END 节点），**每个节点执行后各存一份**。

> [!note] 为什么比"只存消息"强
> checkpoint 保存的是**图的全部状态**（不止对话文本），因此能支撑三类场景：
> 1. **失败后状态恢复**——执行中途失败可从最后一个成功 checkpoint 续跑，不必重跑昂贵/缓慢的整个流程；
> 2. **[[Human-in-the-loop]]**——在 checkpoint 处暂停等待人工输入/审批，再从原状态精确续跑；
> 3. **多轮会话上下文**——聊天历史跨轮自动保留，无需手工重建。
> 本章只用场景 3，但同一机制三者通吃。

**什么是 checkpoint（原书 WHAT IS A CHECKPOINT 框）**：
- 一个 **super-step** 对应**单个图节点的执行**；同一步内并行处理的节点被归为一组；
- 在每个 super-step 后存 checkpoint，即可：在后续问题中**复用当前执行状态**；**回放**持久化的执行到某个指定点（错误恢复或人工介入后续跑）。

**机制两大概念**：

| 概念 | 职责 |
|---|---|
| Checkpointer | 在每个 super-step（节点完成）后捕获并存储状态快照：对话历史、工具输出、中间变量、执行元数据 |
| Configuration（thread） | LangGraph 中一个会话叫一个 **thread**，由 **thread ID**（唯一值，典型为 UUID）标识；一个用户可同时有/留存多个 threads；configuration 把 checkpoint 绑定到特定 thread |

后续调用时传入同一 thread ID，LangGraph 就从该 thread 的**最后一个 checkpoint** 取回状态并从那里继续；在会话场景下即用它给 LLM 提供正确的历史。

> [!info] 建议复习原书图表：第 358 页 - 图 14.1
> 核心结论：时序图展示 checkpoint 在**每个节点后**保存（START→router、router→agent、agent 执行后、router→END），第 2 轮追问凭同一 `thread_id` 加载最后 checkpoint、带着完整历史续跑——**跨轮状态恢复的全部秘密就是共享 thread_id**。

##### 14.1.4 Adding short-term memory to our travel assistant（p359）

给 12.2 节的 router 版 `travel_assistant` 加短期记忆。复制 `main_05_01.py` 另存 `main_08_01.py`，分四步改造：

**Step 1：回顾无状态 chat loop（清单 14.1，p359）**

```python
def chat_loop():
    print("UK Travel Assistant (type 'exit' to quit)")
    while True:
        user_input = input("You: ").strip()
        if user_input.lower() in {"exit", "quit"}:
            break
        state = {"messages": [HumanMessage(content=user_input)]}
        result = travel_assistant.invoke(state)      # 只传新消息，无会话概念
        response_msg = result["messages"][-1]
        print(f"Assistant: {response_msg.content}\n")
```

**Step 2：引入 thread ID（清单 14.2，p360）**

```python
import uuid
thread_id = uuid.uuid1()                              # 会话开始时生成一次
config = {"configurable": {"thread_id": thread_id}}
```

chat loop 内每次调用都带上 config：

```python
result = travel_assistant.invoke(state, config=config)
```

要点：`invoke(state, config)` 变成两参数；config 确保所有 checkpoint 与状态归属到这个 session（thread_id）。

**Step 3：加 checkpointer（清单 14.3，p361）**

```python
from langgraph.checkpoint.memory import InMemorySaver
checkpointer = InMemorySaver()

travel_assistant = graph.compile(checkpointer=checkpointer)
```

编译时传入，图就能在**每个节点执行后**存快照，下一轮带全上下文续跑。

> [!warning] InMemorySaver 只能用于开发/测试/POC
> 原书 NOTE 明确：生产环境必须换**持久化存储后端**，否则状态活不过进程重启、也无法跨多个应用实例共享。LangGraph 内置选项：
> - [[SqliteSaver]]：`langgraph-checkpoint-sqlite` 包，SQLite 后端；
> - [[PostgresSaver]]：`langgraph-checkpoint-postgres` 包，PostgreSQL 后端；
> - 两者均有 async 版本 `SqliteSaverAsync` / `PostgresSaverAsync`（同包）。
> 生产部署**一般推荐 PostgreSQL 版**（可扩展性、可靠性、并发支持更好）。

**Step 4：配置 LLM 的会话连续性（p361）**

不重发全部历史、只发上一轮响应的 ID，靠 OpenAI Responses API 的 `use_previous_response_id` 标志：

```python
llm_model = ChatOpenAI(
    model="gpt-5",
    use_responses_api=True,
    use_previous_response_id=True)   # 只发上一响应 ID，OpenAI 端内部重建全历史
```

> [!warning] use_previous_response_id 是强制的，不是可选项
> 原书 NOTE：若开了 `use_responses_api=True` 却不开 `use_previous_response_id=True`，LangChain 会**每轮重发完整历史**——Responses API 将其视为重复提交并**报错**。用 LangGraph 记忆 + Responses API 时，此标志**必须开启**。

> [!info] 建议复习原书代码清单：第 359-361 页 - 清单 14.1 / 14.2 / 14.3
> 核心结论：三步改造的完整链路是"state → (state, config) → compile(checkpointer=...)"——`{"configurable": {"thread_id": ...}}` 决定状态归属哪个会话，`InMemorySaver` 决定状态存哪，`use_previous_response_id=True` 决定历史如何喂给 LLM。

##### 14.1.5 Executing the checkpointer-enabled assistant（p362）

实测（注意 `main_08_01.py` 基于 `main_05_01.py`，天气是**随机 mock**）：

```
Thread ID: e683b337-752b-11f0-84a9-34f39a8d3195
You: What's the weather like in Penzance?
Assistant: [{'type': 'text', 'text': 'The weather in Penzance is currently
sunny with a temperature of 19°C.', 'annotations': []}]

You: What's the weather in the same town now?
Assistant: [{'type': 'text', 'text': 'Current weather in Penzance: foggy,
around 28°C.', 'annotations': []}]
```

**"same town" 被正确解析为 Penzance**——因为 checkpointer 给 LLM 的是完整对话历史而非仅最新输入。

> [!warning] 第二次天气不同不是 bug
> mock 天气服务每次返回随机状况（sunny 19°C → foggy 28°C），验证的是**指代解析**而非数据一致性。另注意输出是 Responses API 的结构化文本块 `[{'type': 'text', ...}]`，不是纯字符串。

##### 14.1.6 Rewinding the state to a past checkpoint（p362）

手动模拟 LangGraph 内部的状态恢复，理解底层机制，共四步：① 问一个问题 → ② 从 checkpointer 取最后 checkpoint → ③ 把图状态 rehydrate 到该 checkpoint → ④ 基于恢复的上下文追问。复制 `main_08_01.py` 为 `main_08_02.py`，替换 `chat_loop()`（清单 14.4，p362-363）：

```python
def chat_loop():
    thread_id = uuid.uuid1()
    print(f'Thread ID: {thread_id}')
    config = {"configurable": {"thread_id": thread_id}}
    user_input = input("You: ").strip()
    question = {"messages": [HumanMessage(content=user_input)]}
    result = travel_assistant.invoke(question, config=config)
    response_msg = result["messages"][-1]
    print(f"Assistant: {response_msg.content}\n")

    # 步骤2：取状态历史（checkpoint 列表）
    state_history = travel_assistant.get_state_history(config)
    state_history_list = list(state_history)
    print(f'State history: {state_history_list}')

    # 步骤3：从最新快照提取 thread_id + checkpoint_id，构造新 config
    last_snapshot = list(state_history_list)[0]
    print(f'Last snapshot: {last_snapshot.config}')
    thread_id = last_snapshot.config["configurable"]["thread_id"]
    last_checkpoint_id = last_snapshot.config["configurable"]["checkpoint_id"]
    new_config = {"configurable":
                  {"thread_id": thread_id,
                   "checkpoint_id": last_checkpoint_id}}

    retrieved_snapshot = travel_assistant.get_state(new_config)   # 验证状态
    print(f'Retrieved snapshot: {retrieved_snapshot}')

    # 步骤4：回卷到该 checkpoint 并继续
    travel_assistant.invoke(None, config=new_config)
    new_question = {"messages": [HumanMessage(
        content="What is the weather in the same town?")]}
    result = travel_assistant.invoke(new_question, config=new_config)
    response_msg = result["messages"][-1]
    print(f"Assistant: {response_msg.content}\n")
```

> [!info] 建议复习原书代码清单：第 362-363 页 - 清单 14.4
> 核心结论：状态回卷三部曲是 `get_state_history(config)` → `get_state(new_config)`（含 checkpoint_id 的 config）→ **`invoke(None, config=new_config)`**——传 `None` 作为 state 就是"回卷/重放"信号，这是 LangGraph 恢复执行的低层写法。

关键观察点：
- `get_state_history()` 返回多个 **StateSnapshot**，**从最新到最初 START 节点倒序排列**；每个快照含：已交换的 messages、tool call 信息（如有）、图执行步骤的元数据；
- `get_state(new_config)` 可确认取到的完整历史（用户消息、工具输出、助手回复）；
- 回卷后追问 "same town"，输出 `In Penzance it's currently windy with a temperature around 20°C.`——指代解析成功，证明 rehydrate 的状态确实回到了 LLM 手里。

> [!note] 本章小结：checkpointer 的本质
> 在**每个节点**存下完整执行上下文、之后随时恢复、从对话中断处精确续跑——这就是 LangGraph 短期会话记忆的全部底层机制。

#### 14.2 Guardrails（p365）

[[Guardrails]] 是**应用级机制**，让 [[Agent]] 保持在既定范围、政策框架与设计意图内运行——相当于 agent 行为的"交通规则"，在关键点检查并校验输入和输出，确保系统安全、相关、合规、高效。没有它，agent 可能漂移到无关话题、产生不安全/不合规回复、或在无谓动作上浪费算力（如让 travel assistant 给股票建议、让客服 bot 泄露机密、让畸形请求白白烧掉昂贵的 LLM 调用）。

**三大类别**：

| 类别 | 机制 |
|---|---|
| Rule-based（规则型） | 显式条件或正则，捕获被禁止的模式或话题 |
| Retrieval-based（检索型） | 对照批准的数据源，确认请求相关且在范围内 |
| Model-based（模型型） | 紧凑的分类/审核模型，评估意图、安全性或政策符合度 |

**四个可插入点**：

| 插入点 | 职责 |
|---|---|
| Pre-model checks | LLM 运行前拒绝无效/无关查询 |
| Post-model checks | 对生成结果按政策/安全准则校验 |
| Routing-stage checks | 决定查询是否触发某些工具或分支 |
| Tool-level checks | 阻止不安全或未授权的工具动作 |

功能上 guardrail 就是**校验层**：检查失败时调整正常流程——拒绝请求、请求澄清、或改道更安全的响应路径。本节给 router 节点加自定义 guardrail 拒绝无关请求，再用 LangGraph 的 **pre-model hook** 在任何 LLM 调用前强制执行范围限制（只服务 Cornwall 的目的地）。

##### 14.2.1 Implementing guardrails to reject nontravel-related questions（p366）

第一道也是最明显的 guardrail：**领域相关性检查**——在 agent 推理发生前预筛用户问题，超出职责范围就提前礼貌拒绝（拦截体育比分、金融市场、明星八卦等）。

两大收益：
1. **准确性**：agents 只为 travel/weather 信息配置，硬答无关问题几乎必然不准或幻觉；直接拒绝让对话对齐 agent 真实能力；
2. **成本控制**：没有过滤，有人会把助手当**免费 LLM 网关**绕过订阅费用问无关问题；早拦截就是防资源滥用。

**定义 guardrail 政策（清单 14.5，p366）**——先明确"什么算 in-scope"，让 guardrail 有无歧义的判定标准。复制 `main_08_01.py` 另存 `main_09_01.py`：

```python
class GuardrailDecision(BaseModel):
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

GUARDRAIL_SYSTEM_PROMPT = (
    """You are a strict classifier. Given the user's
    last message, respond with whether it is
    travel-related. Travel-related queries
    include destinations, attractions, lodging (hotels/BnBs),
    room availability, prices, or weather in Cornwall/England."""
)

REFUSAL_INSTRUCTION = (
    """You can only help with travel-related questions
    (destinations, attractions, lodging, prices,
    availability, or weather in Cornwall/England).
    The user's request is not travel-related.
    Politely refuse and briefly explain what
    topics you can help with."""
)

llm_guardrail = llm_model.with_structured_output(GuardrailDecision)
```

组件分工：

| 组件 | 作用 |
|---|---|
| `GuardrailDecision` | [[Pydantic]] 模型结构化分类输出：`is_travel` 标志 + `reason` 简要理由 |
| `GUARDRAIL_SYSTEM_PROMPT` | 指示模型**严格分类**，给出"travel-related"的精确工作定义 |
| `REFUSAL_INSTRUCTION` | 固定的礼貌拒绝话术，向用户解释为什么不能答 |
| `llm_guardrail` | 用 `with_structured_output` 包装基础 LLM，在路由逻辑之前快速、一致地做分类决策 |

**更新 router 图（清单 14.6，p368）**——无关查询要**立即退出 workflow、不碰任何下游 agent**：新增专用 `guardrail_refusal` 节点，直接连 END、不做任何事：

```python
def guardrail_refusal_node(state: AgentState):
    return {}                                   # 故意的 no-op：只负责通向 END

graph = StateGraph(AgentState)
graph.add_node("router_agent", router_agent_node)
graph.add_node("travel_info_agent", travel_info_agent)
graph.add_node("accommodation_booking_agent", accommodation_booking_agent)
graph.add_node("guardrail_refusal", guardrail_refusal_node)
graph.add_edge("travel_info_agent", END)
graph.add_edge("accommodation_booking_agent", END)
graph.add_edge("guardrail_refusal", END)
graph.set_entry_point("router_agent")
checkpointer = InMemorySaver()
travel_assistant = graph.compile(checkpointer=checkpointer)
```

> [!info] 建议复习原书图表：第 368 页 - 图 14.2
> 核心结论：guardrail 引入的是一条**早期退出路径**——out-of-scope 查询经 `guardrail_refusal`（no-op 节点）直达 END，**在触达下游任何 agent 之前终止**，这就是"fail-fast 拦截"的图结构表达。

**更新 router agent（清单 14.7，p369）**——router 现在先跑 guardrail 检查再决定路由：

```python
def router_agent_node(state: AgentState) -> Command[AgentType]:
    """Router node: decides which agent should handle the user query."""
    messages = state["messages"]
    last_msg = messages[-1] if messages else None
    if isinstance(last_msg, HumanMessage):
        user_input = last_msg.content
        # Guardrail classification at routing time（路由时做 guardrail 分类）
        classifier_messages = [
            SystemMessage(content=GUARDRAIL_SYSTEM_PROMPT),
            HumanMessage(content=user_input),
        ]
        decision = llm_guardrail.invoke(classifier_messages)
        if not decision.is_travel:              # 不相关 → 固定拒绝话术
            refusal_text = (
                """Sorry, I can only help with travel-related
                questions (destinations, attractions, lodging,
                prices, availability, or weather in Cornwall/England).
                Please rephrase your request to be travel-related."""
            )
            return Command(
                update={"messages": [AIMessage(content=refusal_text)]},
                goto="guardrail_refusal",       # 绕过一切正常路由
            )
        router_messages = [
            SystemMessage(content=ROUTER_SYSTEM_PROMPT),
            HumanMessage(content=user_input)
        ]
        router_response = llm_router.invoke(router_messages)
        agent_name = router_response.agent.value
        return Command(update=state, goto=agent_name)

    return Command(update=state, goto=AgentType.travel_info_agent)
```

> [!info] 建议复习原书图表：第 369 页 - 图 14.3
> 核心结论：router 逻辑变成两级漏斗——先过"router guardrail（is travel-related?）"相关性过滤器，**No** 则带着拒绝消息直送 `guardrail_refusal` → END；**Yes** 才进入原有的 travel vs. weather 分类。

> [!info] 建议复习原书代码清单：第 366-369 页 - 清单 14.5 / 14.6 / 14.7
> 核心结论：一个最小可用的输入侧 guardrail = "结构化输出分类器（`with_structured_output(GuardrailDecision)`）+ 拒绝话术 + no-op 出口节点 + router 内 `if not decision.is_travel` 分支"——分类失败时用 `Command(update={...}, goto="guardrail_refusal")` 同时写入拒绝消息并改道。

**测试**：debug 模式跑 `main_09_01.py`，在 `llm_guardrail` 调用处打断点，输入 `Can you give me the latest results of Inter Milan?` → 断点处 `decision.is_travel` 为 **False**（足球比分不在旅行域）→ 继续执行输出固定拒绝信息：

```
Assistant: Sorry, I can only help with travel-related questions
(destinations, attractions, lodging, prices, availability, or weather in
Cornwall/England). Please rephrase your request to be travel-related.
```

> [!note] 注意消息类型守卫
> router 先 `isinstance(last_msg, HumanMessage)` 判断——guardrail 只对**用户消息**触发，对工具结果/AI 消息直接走默认路由（travel_info_agent），避免多轮内部循环中重复误判。

##### 14.2.2 Implementing more restrictive guardrails at the agent level（p371）

设计原则源自传统软件开发：**每个类/组件应校验自己的输入，而不是只依赖 UI 层的校验**。同理：即使聊天入口已有系统级检查，**每个 agent 也应自带输入 guardrail**——它们往往比系统级**更严格**，因为能针对单个 agent 的具体能力与数据范围：

- travel info agent 的向量库**只有 Cornwall 数据**，只能答 Cornwall 相关查询；
- accommodation booking agent 同样先限定 Cornwall，保持助手范围一致。

两级防护体系：

| 层级 | 角色 |
|---|---|
| Router-level（路由级） | fail-fast 早期过滤器，任何 agent 逻辑/工具调用之前 |
| Agent-level（agent 级） | "belt-and-suspenders"（双保险）——即使 agent 被**直接调用**或在其他上下文**复用**，也能拦住 out-of-scope 请求 |

**定义 Cornwall 限制政策（清单 14.8，p371）**——复制 `main_09_01.py` 另存 `main_09_02.py`：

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

**实现 agent 级 guardrail 函数（清单 14.9，p372）**——接收图状态，合法则原样放行，否则改造 LLM 输入：

```python
def pre_model_guardrail(state: dict):
    messages = state.get("messages", [])
    last_msg = messages[-1] if messages else None
    if not isinstance(last_msg, HumanMessage):
        return {}                                # 非用户消息：不干预
    user_input = last_msg.content
    classifier_messages = [
        SystemMessage(content=AGENT_GUARDRAIL_SYSTEM_PROMPT),
        HumanMessage(content=user_input),
    ]
    decision = llm_guardrail.invoke(classifier_messages)
    if decision.is_travel:
        # Allow normal flow; do not modify inputs（合法：原样通过）
        return {}
    return {"llm_input_messages":               # 非法：改写 LLM 输入
        [SystemMessage(content=AGENT_REFUSAL_INSTRUCTION),
        *messages]}
```

预处理过滤器三步：① 确认最新消息来自用户；② 把查询连同严格分类的 system prompt 发给 guardrail LLM；③ in-scope（travel 相关**且** Cornwall 特定）则原样通过，否则**前置拒绝指令**让 agent 礼貌拒绝。

> [!warning] 关键机制：`llm_input_messages` 状态键
> 返回 `{}` 表示放行（不修改输入）；返回 `{"llm_input_messages": [...]}` 则**替换实际喂给 LLM 的消息序列**（原 messages 前面插入一条拒绝 SystemMessage）——这是 LangGraph pre-model hook 的特殊状态键，改的不是 `messages` 本身。
> 另注意：这里复用的仍是 `llm_guardrail`（`GuardrailDecision` schema），但换用 `AGENT_GUARDRAIL_SYSTEM_PROMPT`——**同一个 `is_travel` 字段的语义被收紧为"travel 相关且仅限 Cornwall"**，schema 描述文本与实际判定标准不再一一对应，读代码时容易误解。

**注入 agents（清单 14.10 / 14.11，p373）**——[[LangGraph]] 的 ReAct agents 支持 `pre_model_hook` 与 `post_model_hook`（可用于长输入摘要、输出消毒等；此处只做输入侧防护），把 `pre_model_guardrail` 传给两个 agent：

```python
travel_info_agent = create_react_agent(
    model=llm_model,
    tools=TOOLS,
    state_schema=AgentState,
    prompt="""You are a helpful assistant that can search travel
    information and get the weather forecast. Only use the tools
    to find the information you need (including town names).""",
    pre_model_hook=pre_model_guardrail,          # Cornwall 范围防护
)

accommodation_booking_agent = create_react_agent(
    model=llm_model,
    tools=BOOKING_TOOLS,
    state_schema=AgentState,
    prompt="""You are a helpful assistant that can check hotel
    and BnB room availability and price for a destination in
    Cornwall. You can use the tools to get the information you
    need. If the users does not specify the accommodation type,
    you should check both hotels and BnBs.""",
    pre_model_hook=pre_model_guardrail,          # 同一防护函数复用
)
```

> [!info] 建议复习原书代码清单：第 371-373 页 - 清单 14.8 / 14.9 / 14.10 / 14.11
> 核心结论：agent 级防护的全部侵入面就是 `create_react_agent(..., pre_model_hook=pre_model_guardrail)` **一个参数**——防护逻辑（分类 + 拒绝）与业务逻辑（tools + prompt）完全解耦，同一函数可无差别复用到多个 agent。

**测试**：debug 跑 `main_09_02.py`，在 `pre_model_guardrail()` 内 `llm_guardrail` 调用处打断点，输入 `Can you give me some travel tips for Liverpool (UK)?` → `decision.is_travel` 为 **False**（Liverpool 不在 Cornwall）→ 前置拒绝指令后输出：

```
Assistant: [{'type': 'text', 'text': 'Sorry—I can only help with travel
questions focused on Cornwall (England), such as destinations, attractions,
lodging, prices/availability, and local weather. If you'd like tips for places
like St Ives, Newquay, Falmouth, Penzance, Padstow, or Truro, tell me your
interests and dates/budget and I'll tailor suggestions.', 'annotations': []}]
```

至此形成**两层防线**：router 级快速拒绝一切非旅行查询；agent 级强制 Cornwall 范围。工作流对无关查询与超出覆盖范围查询都免疫——更安全、更可靠，且通过阻止滥用节省成本。

#### 14.3 Beyond this chapter（p374）

记忆与 guardrails 只是生产就绪的关键积木。视领域、规模与合规要求，还有若干方向值得深入（原书点到为止，因高度领域相关或值得专书论述）。

##### 14.3.1 Long-term user and application memory（p374）

本章只覆盖了单会话/有限会话历史的短中期记忆；生产 agent 常需**跨周、月甚至年**的持久长期记忆，可能涉及：

- **按用户划分的专用 [[向量存储]]**（dedicated vector stores for each user）；
- **周期性摘要与修剪**（periodic summarization and pruning）控制记忆体量；
- **PII 隐私与合规控制**（personally identifiable information）。

长期记忆能大幅提升个性化，但带来工程、扩展性与监管挑战，需提前规划。

**Table 14.1 AI agents 中的记忆类型（p374）**：

| 记忆类型 | 作用域 | 持久性 | 示例（travel assistant） | 挑战 |
|---|---|---|---|---|
| Short-term | 单用户会话 | 到会话结束 | 一段对话内记住天气追问里的 "same town" | 连续性有限；会话关闭即丢失 |
| Long-term（user） | 单用户跨多会话 | 周/月/年 | 记住用户偏好的 Cornwall 目的地或住宿类型 | 隐私合规；持久数据管理 |
| Long-term（application） | 所有用户与会话 | 持续进行 | 存通用旅行更新（Cornwall 活动日历、景点季节性时刻表） | 保持数据新鲜；避免过时/错误信息 |

> [!info] 建议复习原书图表：第 374 页 - 表 14.1
> 核心结论：三型记忆按"作用域 × 持久性"正交划分，各自对应不同的工程挑战——**短期丢数据、用户级怕合规、应用级怕过期**，生产系统的记忆方案必须三线各自设防。

##### 14.3.2 Human-in-the-loop（p374）

再好的 travel assistant 也会遇到自动处理不够的情形：查询歧义、数据不全、或决策有重大现实影响。[[Human-in-the-loop]] 允许把此类请求**升级给人类旅行专家审核后再回复**。Cornwall 助手的典型场景：

- **非常规组合的个性化行程**请求（安全性/可行性/时机不确定）；
- **实时中断类查询**（恶劣天气、罢工、活动取消——需要最新的人类判断）；
- **特殊住宿或无障碍需求**（需与当地供应商确认细节）。

早期生产部署中 HITL 尤其有价值：保证准确性、防止声誉损失、提供真实反馈。随着时间推移，人工审核的洞见可回流为更好的 guardrails、更好的 prompt、更广的知识库——**逐步减少需要升级的案件数**（与 14.1.3 中"checkpoint 暂停-恢复"机制天然配合）。

##### 14.3.3 Post-model guardrails（p375）

本章的 guardrails 都在**调 LLM 之前**运行；生产系统还应加**后置防护**——在输出展示给用户或发给下游服务（如 booking API）**之前**检查模型输出。Cornwall 助手的例子：

- **过滤过时/错误细节**：删掉已永久关闭的景点、已结束的活动引用；
- **脱敏敏感信息**：小 B&B 的私人联系电话只在确认预订后才可共享；
- **强制品牌语气**：确保所有旅行建议温暖、友好、简洁、与人设一致；
- **校验结构化输出**：预订推荐、报价、行程必须符合下游系统期望的格式。

> [!note] 定位
> 后置防护是**最后一道安全网**，专捕"看起来合理但含事实错误、语气不符或不适合直接交付用户的细节"的回答——与前置防护互补，不能互相替代。

##### 14.3.4 Evaluation of AI agents and applications（p375）

生产前最被忽视但绝对必要的一步是**系统性 [[评估]]**——大到值得专书，此处概览四个维度（以 Cornwall 助手为例）：

| 维度 | 检验什么 | 示例 |
|---|---|---|
| Functional testing | 答案正确、相关、完整；范围内检索准确且最新 | "Best family-friendly beaches in Cornwall"、"Current weather forecast for St Ives" |
| Behavioral testing | 遵守政策与安全规则、不给出无关/不安全建议、语气一致友好 | 旅游客服场景的语气一致性 |
| Performance testing | 真实负载下的延迟与 API 成本 | 夏季旅游高峰的请求激增 |
| Regression testing | prompt 精炼、工具更新、底层 LLM 更换后可靠性不回退 | 持续对照**预定义 ground truths** 测试 |

原书未展开评估框架细节，但强调：把评估当作**上线前检查清单的核心部分 + 上线后的持续过程**——在用户之前发现问题、适应本地事件/服务变化、维持长期可信度。

##### 14.3.5 Deployment on the LangGraph platform and Open Agent Platform（p376）

生产化的最后一步是部署。方式高度依赖组织基础设施策略（本地 vs 云、隐私/安全/合规的 IT 政策），也反映组织选择：有的团队偏好本地 DevOps / SRE 驱动部署，有的依赖 SaaS 托管换取简单与可扩展。

**路线一：LangGraph Platform**（LangChain 的全托管 agentic 应用托管方案）：

- 内置能力：**水平扩展**（horizontal scalability）、**持久状态管理**（persistent state management）、经熟悉的 [[LangSmith]] dashboard 的**端到端监控**；
- 抽象掉大量运维开销，从原型到生产摩擦最小，同时保留可观测性与细粒度调试工具。

**路线二：Open Agent Platform（OAP，[[OpenAgentPlatform]]）**：

- AI agents 的**灵活运行时与编排层**，自带一组**预建 agent 模式**：**multi-tool agent** 与 **supervisor agent**（可定制、可扩展以适配企业用例）；
- 可插入 [[MCP]] servers、本地向量存储或其他企业数据源；
- 定位是**自定义 LangGraph agents 与更广的可组合、可互操作 agent 生态之间的桥梁**——对计划多 agent 协同运行的组织尤其有价值。

**双部署模型**：两者都有全托管 SaaS 形态，**也可部署到客户自有云环境**（满足数据驻留与合规的更紧控制）。可以先用托管快速起步，待监管或运维需要时再迁移到私有部署——从笔记本开发 → 可扩展生产托管 → 企业级 agent 编排，在控制力、便利性与运维复杂度之间自由取舍。

> [!warning] 原书本节无具体部署命令或配置参数
> 14.3.5 只是**方向性概览**：全书未给出 LangGraph Platform / OAP 的部署 CLI、配置文件或账号步骤（不像前几章的 `npx`、`pip install`、`.env` 那样落到命令级）。需要实操细节请查阅 LangChain / OAP 官方文档，不要把本节当作操作手册。

#### 本章小结（Summary，p377）

- **会话记忆跨轮存消息历史**：用户先问 "What's the capital?" 再问 "What about population?"，系统必须记得第一轮的 "capital of France"。
- **LangGraph checkpoints 在每个节点执行后保存完整 agent 状态**，支持可恢复性与分支；存储对话历史、工具输出、中间推理。
- **可暂停长任务、出错后从断点恢复、从任意 checkpoint 分叉会话线程**——支撑 "Show me what would happen if I chose option B instead" 这类场景。
- **输入 guardrails 拦截/改道超出范围的查询**（客服 agent 拒绝写小说或给医疗建议）；实现用分类模型或关键词过滤器，在处理前检测偏题请求——避免浪费 LLM 调用、保持行为聚焦。
- **分层 guardrails 在多阶段施加检查**：路由层拒明显违规（脏话、恶意 prompt）、检索层过滤敏感文档、输出层交付前校验响应。
- **输出 guardrails 交付前校验**：幻觉引用、偏见语言、敏感数据泄露、格式错误。
- **HITL 把特定案件路由给人工审批后再执行**：高价值交易、敏感数据访问、不确定的 agent 决策触发审核；**批准/驳回的案例沉淀为训练数据**，记录全部 HITL 决策以精炼分类模型、减少未来升级量。
- **评估覆盖多维度**：functional（正确性）、behavioral（偏见/不安全输出）、performance（单查询延迟与成本）。
- **带标注对错答案的评估数据集支撑新模型版本的自动评分**：跨评估运行跟踪 accuracy、precision、recall、F1。
- **生产部署所需能力**：持久存储（跨会话保留历史）、实时监控（错误与延迟）、**分阶段灰度**（staged rollout 在部分流量上验证变更）；**canary 测试在全面部署前抓问题**。
- **构建评估数据集**：收集 **100+** 查询-答案对、标注对错、纳入边缘案例与对抗样本（prompt 注入、out-of-scope 请求）。
- **用 LangSmith 跑评估**：上传数据集 → 对全部样本跑 agent → 审查失败项 → 迭代 prompt/工具提分。
- **监控生产指标**：error rate、**P95 latency**、tokens per query、tool success rate；为异常设告警。
- **实现带审批队列的 HITL**：在决策点暂停 → 状态存入 checkpoint → 通知人工审核 → 批准/驳回后恢复。

> [!note] Summary 的例子是通用化的
> p377 起的 Summary 用 "capital of France"、客服 agent 拒绝医疗建议等**通用示例**，与正文贯穿的 UK/Cornwall travel assistant 不一致——这是刻意抽象（讲普适结论），不是正文矛盾。

#### 复习检查清单：第14章

- [ ] 1. agent 记忆按作用域分哪三类？各自的作用域、持久性与典型挑战是什么（表 14.1）？
- [ ] 2. 为什么无状态的 tool-calling 应用无法处理追问？解决方案的核心操作是什么？
- [ ] 3. 什么是 super-step？checkpoint 在图的哪些位置被保存？"只存消息列表"的朴素方案比 checkpointer 缺了什么？
- [ ] 4. checkpointer 的两大概念（Checkpointer / Configuration-thread）各管什么？thread ID 通常用什么生成、一个用户能有几个 thread？
- [ ] 5. checkpoint 机制除多轮会话外还能支撑哪两类场景？各自的收益是什么？
- [ ] 6. 给 travel assistant 加短期记忆的四步改造分别是什么？`config={"configurable": {"thread_id": ...}}` 在哪一步引入、为什么每次 invoke 都要传？
- [ ] 7. `InMemorySaver` 为什么不能用于生产？LangGraph 提供哪些持久化后端（包名、类名、async 版本）？生产一般推荐哪个、为什么？
- [ ] 8. `use_previous_response_id=True` 做什么？开了 `use_responses_api=True` 却不开它会发生什么错误？为什么？
- [ ] 9. `get_state_history()` 返回的 StateSnapshot 列表按什么顺序排列？每个快照包含哪三类信息？
- [ ] 10. 手动状态回卷的代码链路是什么？`travel_assistant.invoke(None, config=new_config)` 中传 `None` 意味着什么？
- [ ] 11. guardrails 的三大类别（rule-based / retrieval-based / model-based）各自机制是什么？可以在 workflow 的哪四个点插入？
- [ ] 12. router 级领域相关性 guardrail 带来哪两大收益？其 `GuardrailDecision` schema 有哪两个字段？
- [ ] 13. `guardrail_refusal` 节点为什么是 no-op？它在图中如何连线实现"早期退出"？
- [ ] 14. 清单 14.7 中 guardrail 检查失败时 `Command` 的 update 和 goto 分别是什么？为什么先做 `isinstance(last_msg, HumanMessage)` 判断？
- [ ] 15. agent 级 guardrail 为什么要比 router 级更严格？"belt-and-suspenders" 防的是什么场景？
- [ ] 16. `pre_model_guardrail()` 放行和拦截时分别返回什么？`llm_input_messages` 键的作用是什么？
- [ ] 17. 把 agent 级防护注入 `create_react_agent` 用哪个参数？同一防护函数如何复用到两个 agent？LangGraph 还提供哪个对应的输出侧 hook？
- [ ] 18. 测试 Cornwall guardrail 用的 Liverpool 查询为什么被拒？拒绝回复里体现了什么引导策略？
- [ ] 19. 长期记忆的三个工程要点是什么？HITL 在早期生产部署中的价值如何随时间演化？
- [ ] 20. 后置 guardrails 的四类检查是什么？它与前置防护为什么不能互相替代？
- [ ] 21. agent 评估的四个维度（functional/behavioral/performance/regression）各自检验什么？回归测试靠什么保证可比性？
- [ ] 22. LangGraph Platform 与 OAP 各自的定位、内置能力是什么？两者的"双部署模型"指什么？本节为何不能当操作手册用？
- [ ] 23. Summary 给出的评估实操要点：数据集要多大规模、包含哪些特殊样本？LangSmith 评估的流程四步是什么？
- [ ] 24. 生产监控应跟踪哪四个指标（含哪个延迟分位数）？带审批队列的 HITL 实现五步是什么？

## 附录（Appendices A–E）

> [!abstract] 附录组主线（p379–438）
> 五个附录构成一条「从试用到本地化」的实践链：
> **A**（在 [[Jupyter]] 里 10 分钟跑通 [[LangChain]]）→ **B**（搭好 Python/venv/Jupyter 环境）→ **C**（[[模型选型]]：主流 LLM 清单 + 9 维度选型法 + 风险清单）→ **D**（Windows 装 [[SQLite]]）→ **E**（[[本地部署]] 开源 LLM：收益、模型、量化、推理引擎、把摘要引擎从 [[OpenAI]] API 切到本地 Mistral）。
> 复习优先级：**附录 C 与 E 是核心（选型 + 本地部署方法论），A/B/D 是操作性速查**。

---

### 附录 A. Trying out LangChain（p379）

#### A.1 Trying out LangChain in a Jupyter Notebook environment（p379）

> [!tip] 本章定位
> 附录 A 的目标：**用一个「句子补全 + 提示工程 + LCEL 链」的最小例子验证环境可用**。选 OpenAI REST API 起步，因为它「可通过公共 REST API 访问、无需本地基础设施」；若偏好开源推理引擎（如 [[Ollama]]），作者把本地部署细节全部推到附录 E。

**前置条件（p379）：**
- 本机安装 **Python 3.11 或更高**；
- 拥有/能生成 OpenAI key；
- 会搭 Jupyter Notebook 环境（不会 → 附录 B）。

**创建 OpenAI key 的 5 步（p379–380）：**

| 步 | 操作 |
|---|---|
| 1 | 登录 `https://platform.openai.com/`，进入 API 区 |
| 2 | 头像 → Your profile → User API Key 标签页 |
| 3 | 点 Create Secret Key，命名（如 `BuildingLLMApps`）确认 |
| 4 | **立即安全保存**（本地加密文件或密码管理器）——之后**无法再查看** |
| 5 | 设消费上限（如 $10）：Settings > Limits |

> [!warning] 易错点
> Secret key **只在创建时显示一次**，忘记保存只能重建。**不设 spending limit 是新手烧钱的第一坑**。

**建立虚拟环境并启动 Notebook（Windows cmd，p380）：**

```bat
C:\>cd Github\building-llm-applications\ch01
C:\Github\building-llm-applications\ch01>python -m venv env_ch01
C:\Github\building-llm-applications\ch01>.\env_ch01\Scripts\activate
(env_ch01) C:\Github\building-llm-applications\ch01>pip install -r requirements.txt
(env_ch01) C:\Github\building-llm-applications\ch01>jupyter notebook
```

- `pip install -r requirements.txt`：用书配 GitHub 仓库（`https://mng.bz/V9DG`）或 Manning 代码 zip 里的依赖清单装 notebook、langchain、（间接）openai，**保证版本正确**。
- 新建：File > New > Notebook，重命名 `01-langchain_examples.ipynb`；直接打开仓库自带 notebook 则 `jupyter notebook 01-langchain_examples.ipynb`。
- Linux 激活用 `./env_ch01/bin/activate`，PowerShell 用 `Activate.ps1`。

##### A.1.1 Sentence completion example（p381）

```python
from langchain_openai import ChatOpenAI
import getpass

OPENAI_API_KEY = getpass.getpass('Enter your OPENAI_API_KEY')

llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                 model_name="gpt-5-nano")
llm.invoke("It's a hot day, I would like to go to the…")
```

- 返回 `AIMessage` 对象，补全内容在 `content` 属性（如 "…beach to cool off and relax…"），另有 `response_metadata={'finish_reason': 'stop', ...}`。
- Jupyter 运行单元格：**Shift-Enter** 或点 Play。

> [!note] 为什么用 gpt-5-nano
> 作者全书默认 **GPT-5-nano**：GPT-5 家族中**最小、最便宜**的模型，压低示例执行成本；需要更高准确率可换 GPT-5-mini / GPT-5。

**设置 key 的第二种方式——环境变量（p381）：**

```bat
set OPENAI_API_KEY=your_openai_api_key
```

```python
import os
api_key = os.getenv("OPENAI_API_KEY")
```

> [!info] 作者取舍
> 因各操作系统设环境变量的方式不一致，本书**不用**此法，统一用 `getpass.getpass()` 交互输入。

##### A.1.2 Prompt engineering examples（p382）

- **prompt** = 给 LLM 下达任务指令的输入；开发 LLM 应用大量时间耗在试错式打磨 prompt 上，由此形成 prompt engineering 学科（第 2 章系统讲）。
- 最简直写 prompt：

```python
prompt_input = """Write a short message to remind users to be
vigilant about phishing attacks."""
response = llm.invoke(prompt_input)
print(response.content)
```

- **PromptTemplate（Listing A.1，p382–383）**：模板 + 参数生成 prompt：

```python
from langchain_core.prompts import PromptTemplate
# segovia_aqueduct_text 为一段塞哥维亚水道桥的维基文本

prompt_template = PromptTemplate.from_template("""You are an
experienced copywriter. Write a {num_words} words summary of
the following text, using a {tone} tone: {text}""")
prompt_input = prompt_template.format(
    text=segovia_aqueduct_text,
    num_words=20,
    tone="knowledgeable and engaging")
response = llm.invoke(prompt_input)
print(response.content)
```

输出示例：`The Aqueduct of Segovia, a Roman marvel in Spain, dates back to the 1st century AD, channeling water for centuries.`

##### A.1.3 Creating chains and executing them with LCEL（p383）

- **chain（链）**：把多个组件拼成一条流水线以达成目标。概念示例（勿执行）：`chain = web_scraping | prompt | llm_model | email_text`。
- 用 [[LCEL]] 重写摘要任务（p384）：

```python
prompt_template = PromptTemplate.from_template("You are an experienced
copywriter. Write a {num_words} words summary of the following text,
using a {tone} tone: {text}")
llm = ChatOpenAI(openai_api_key=OPENAI_API_KEY,
                 model_name="gpt-5-nano")
chain = prompt_template | llm

response = chain.invoke({"text": segovia_aqueduct_text,
              "num_words": 20,
              "tone": "knowledgeable and engaging"})
print(response.content)
```

> [!note] 关键结论：`|` 背后是 Runnable 接口
> 链之所以能拼起来，是因为 `PromptTemplate` 和 `ChatOpenAI` 都实现了共同的 **Runnable 接口**；`|` 只是**语法糖**，后台创建 Chain 对象。声明式写法比命令式 `prompt_template.format(...)` → `llm.invoke(...)` 更简洁、参数化更自然。

---

### 附录 B. Setting up a Jupyter Notebook environment（p385）

> [!tip] 本章定位
> 环境速查：**选 Python 发行版 → venv 建虚拟环境 → 升级 pip → pip 装 Jupyter/LangChain → 启动**。代码不绑定特定 Python 版本，但建议 **3.11+**。Jupyter 是「输入代码→看结果→实时调整」的交互空间。

#### B.1 Installing the Python interpreter or a Python distribution（p385）

三种选择对比（p385–386）：

| 方案 | 来源 | 特点 | 适合 |
|---|---|---|---|
| Standalone 解释器 | python.org | 轻量、不带额外库；OS 指南见 `https://docs.python.org/3/using/index.html` | 想要干净安装、自管依赖 |
| **Anaconda** | www.anaconda.com/download | 自带大量数据科学库（可视化/数据分析/数值统计）、含图形界面 Anaconda Navigator、便于建虚拟环境；**占磁盘** | 数据科学/ML 项目 |
| **Miniconda** | docs.anaconda.com/miniconda | Anaconda 轻量替代，只含**必要**数据科学库 | 想要 conda 生态但省空间 |

> [!note] 本附录默认
> 后续步骤假设你用的是**第一种（python.org 独立解释器）**；选了 Anaconda/Miniconda 的读者视为有能力自行适配。

#### B.2 Creating a virtual environment with venv and upgrading pip（p386）

- venv 建的是**针对单个项目文件夹的自包含 Python 安装**，避免与其他项目的包版本冲突。

```bat
C:\Github\building-llm-applications\ch01>python -m venv env_ch01
C:\Github\building-llm-applications\ch01>.\env_ch01\Scripts\activate
(env_ch01) C:\Github\building-llm-applications\ch01>python -m pip install --upgrade pip
```

- 激活成功标志：提示符前缀出现 `(env_ch01)`。
- 官方 venv/pip 文档：`https://mng.bz/xZPX`。

> [!warning] 易错点
> **升级 pip 这一步别省**——旧 pip 装新包（尤其 LangChain 全家桶）常出问题。

#### B.3 Setting up a Jupyter Notebook（p386）

```bat
(env_ch01) C:\Github\building-llm-applications\ch01>pip install -r requirements.txt
(env_ch01) C:\Github\building-llm-applications\ch01>pip list
(env_ch01) C:\Github\building-llm-applications\ch01>jupyter notebook
```

- `requirements.txt` 来自书配 GitHub 仓库（`https://mng.bz/AG4x`）或 Manning 书页代码 zip，约一分钟装完 notebook + LangChain 包。
- 启动后终端输出（示例）：`Jupyter Server 2.8.0 is running at: http://localhost:8888/tree?token=...`，浏览器自动打开；`Control-C`（两次跳过确认）停服。
- 建 notebook：File > New > Notebook → File > Rename 为 `langchain_examples.ipynb`。

> [!info] 建议复习原书图表：第 387 页 - 图 B.1
> 该图展示 Jupyter 首页新建 Notebook 的界面；核心结论是**入口只有 File > New > Notebook 一条路径，随后必须手动 Rename 保存**，这是新手最常见的丢文件原因（未命名 notebook 不落盘）。

> [!tip] 快捷键
> 单元格执行用 **Ctrl-Enter**。

---

### 附录 C. Choosing an LLM（p388）

> [!tip] 本附录定位
> 附录 C = [[模型选型]] 工具箱：**C.1** 盘点 12 个主流 LLM 家族（OpenAI/Google×2/Anthropic/Cohere/Meta/TII/Mistral/阿里/xAI/Microsoft/DeepSeek）的关键代际与硬参数；**C.2** 给出 9 个选型维度 + 6 大基准测试 + 一个走完决策全流程的实战案例；**C.3** 风险清单（偏见/隐私/幻觉/责任/IP）。
> 复习重点：**表 C.1（模型总表）、表 C.2（基准分）、图 C.1（选型流程图）**。

#### C.1 Popular large language models（p388）

> [!note] 核心考点
> 12 个家族的「发布时间线 + 架构特征 + 参数规模 + 上下文窗口 + LangChain 接入包名」要能对上号；全部数值**以原书为准**（本书写作时点的数据快照）。

##### C.1.1 OpenAI GPT series（p388）

- **GPT-4**（2023 年 3 月发布）：第一个被广泛认可的前沿模型，展示高级推理能力；开创多模态（先文本+图像，后扩展音频/视频）。架构未公开，但**被广泛报道采用 [[MoE]]（Mixture-of-Experts）设计、可能达到万亿级参数**——注意这是「据报道」而非 OpenAI 官方披露。
- 演进线：GPT-4 → GPT-4o → GPT-4.1；同时另一条**推理专用系列**（o1、o3、o4-mini）→ 最终**统一为 GPT-5 家族**（含轻量 mini、nano 变体）。
- GPT-5 的关键变化：**单一模型动态决定**走快速指令跟随还是深度推理——用户不再需要在「指令调优 vs 推理调优」模型之间二选一。
- LangChain 集成：`langchain-openai` 包；也支持经 **OpenAI REST API 兼容推理引擎**接入开源模型（细节在附录 E，见 [[本地部署]]）。

##### C.1.2 Gemini（p389）

- **Gemini 1.5**（2024 年 2 月）：多模态家族（文本/音频/图像/代码），从 **Ultra**（MoE、高级任务）到 **Nano**（移动端轻量）。Ultra 在推理、数学理解、代码生成上超过 PaLM 2。
- Ultra 超大上下文：**1 小时视频、11 小时音频、30,000+ 行代码、70 万+ 单词**；研究测试扩展到 **10M tokens**。
- **Gemini 2.0**（2024 年 12 月）：Trillium TPU 驱动；旗舰 **2.0 Flash** 是 1.5 Pro 的 **2 倍速度**，支持多模态输入/输出（含可 steering 的多语言 TTS）。
- **Gemini 2.5**（2025 年 3 月）：更强推理、更长上下文、更快响应，与 Google 生态深度集成。
- **Gemini 3.0**（2025 年 11 月）：原生多模态、**1M token 上下文**、面向 builder/planner（编码、UI 生成、agent 式工作流）；深度集成 Google Search、Gemini app、AI Studio、Vertex AI。
- LangChain 集成：`langchain-google-genai` 包。

##### C.1.3 Gemma（p389）

- 2024 年 2 月 Google 推出，**Gemini 的开源对应物**；基于同样的研究与技研栈，主打轻量。
- 权重文件提供 **2B 和 7B** 两档，可自由取用；针对 NVIDIA GPU 与 Google Cloud TPU 优化；附带工具包（支持微调与推理）。

##### C.1.4 Claude（p390）

- 2023 年 3 月由 Anthropic（原书表述为 Anthropic 与 Google）推出，强调**诚实与安全**；擅长摘要、编码、写作、聊天问答。
- 架构/训练未公开；首发即支持 **100,000 tokens**（当时最大上下文窗口）；**Claude Instant** 为提速版本。
- 更新代际：Claude 2（2023-07）→ Claude 3（2024-03）→ Claude 3.5（2024-10）→ Claude 3.7（2025-02）。
- **Claude 3.7 双版本**：**Sonnet**（更大更准，与 GPT-4.1、Gemini 2.5 Pro 同档）与 **Haiku**（更小更快，与 GPT-4o-mini 同组）。
- **Claude Opus 4.5**（2025 年末）：推理、编码、多步 agentic 任务大幅增强；长上下文与复杂/杂乱 prompt 表现更强。
- LangChain 集成：`langchain-anthropic` 包。

> [!warning] 原书表述不一致
> p390 段落先称最新模型为 "**Claude Opus 4.5**"，随后一句又写 "**Claude 4.5** evolves from a general-purpose assistant…"——同段两处命名不一致，原书如此，复习时以「Opus 4.5」为准。

##### C.1.5 Cohere（p390）

- 团队出自前 Google Brain 员工，含 **Aidan Gomez**（论文 "Attention Is All You Need" 共同作者，https://arxiv.org/abs/1706.03762）。
- **专注企业需求**，模型规模 **6B–52B**；以精确性与一致性著称，「曾在某时间点达到 LLM 最高准确率」；Jasper、Spotify 等公司在用。
- 缺点：**成本高于 OpenAI** 等更主流模型。LangChain 集成：`langchain-cohere` 包。

##### C.1.6 Llama（p390–391）

- Meta 系列，2023 年首发（最大 **65B** 参数），演进为灵活的开源平台，催生 **Vicuna、Orca** 等衍生模型。
- Llama 2 / Llama 3（含 **405B** 参数模型、引入视觉能力）。
- **Llama 4**（2025 年 4 月）三型号：

| 型号 | 参数 | 特点 |
|---|---|---|
| Scout | 109B | 多模态，**10M token 上下文** |
| Maverick | 400B | 推理优化 |
| Behemoth | 2T | 训练中，目标超越现有基准 |

- 开放权重但**商用有许可限制**；LangChain 可经 GPT4All、[[Ollama]] 等包装器接入。

##### C.1.7 Falcon（p391）

- TII（Technology Innovation Institute）出品，transformer 因果 decoder-only 架构。
- **Falcon 3**（2024 年 12 月）：Falcon 3 10B 在 MUSR、MMLU Pro 上与 Qwen 2.5 7B、Gemma 9B 相当，**在 MATH 基准上超过两者**。

##### C.1.8 Mistral（p391）

- Mistral AI 2023 年成立，开源 LLM 领军者；**Mistral 7B** 起家，随后 **Mixtral 8x7B 与 8x22B**——均采用**稀疏 MoE（SMoE）**：每个 token 只激活部分参数，兼顾成本与性能。
- **Mistral Medium 3**（2025 年 5 月）：中型企业级模型，低成本、支持混合部署。

##### C.1.9 Qwen（p391）

- 阿里云，2023 年 8 月开源到 GitHub；规模 **1.8B–72B**，训练数据 **2.2T–3T tokens**。
- 通用为主，另有专调版本：**Code-Qwen**（编码）、**Math-Qwen**（数学）；**Qwen-Chat** 用 [[RLHF]] 微调（同 ChatGPT 做法）。
- 上下文约 **30,000 tokens**；英文与中文表现尤佳。

##### C.1.10 Grok（p392）

- xAI 出品，2023 年末亮相；与 X 平台集成；MoE 架构，支持 **128,000 tokens**。
- Grok-2 / Grok-2 Mini：加入图像生成，性能与速度提升。
- **Grok 3**（2025 年 2 月）：**10 倍算力**、新推理模式（**Think、Big Brain**）、DeepSearch 实时数据检索、图像编辑。
- **Grok 3.5**（2025 年 5 月，beta）：增强技术推理、重新设计的 [[RAG]] 系统；Microsoft 合作把 Grok 3 / Grok 3 Mini 上架 Azure AI Foundry。

##### C.1.11 Phi（p392）

- Microsoft 的 **SLM（小语言模型）** 家族 Phi-3：在语言/编码/数学基准上**超过同级及大一级模型**。
- **Phi-3-mini（3.8B）** 表现可媲美两倍大小的模型；后续有 Phi-3-small（7B）、Phi-3-medium（14B）。
- 获取渠道：Azure AI Model Catalog、[[HuggingFace]]、Ollama（本地）、NVIDIA NIM。
- **Phi-3.5-MoE**：轻量开源 MoE，面向推理密集任务（代码/数学/逻辑），多语言，**128K token 上下文**；Azure AI Studio 与 GitHub 无服务器 API 可用。

##### C.1.12 DeepSeek（p392–393）

- 中国公司，2023 年由梁文锋创立；开源 LLM 以性能与成本效率对标头部系统。
- **DeepSeek-V3**：MoE，**总参数 671B、每 token 激活 37B**；训练数据 14.8T tokens（SFT + 强化学习）；训练仅用 **2.788M GPU 小时**（NVIDIA H800），**成本低于 $6M**；数学/编程/推理/多语言强，其 AI 助手曾登顶 App Store 免费榜（超 ChatGPT）。
- **DeepSeek-R1**：对标 OpenAI o1，专注复杂推理与编码（[[思维链|chain-of-thought]]）；用 **2,000 块 H800** 训练，成本 **$5.6M**，引发「可持续 AI 训练」讨论。
- 两者虽开源，但**回避政治敏感话题**——原书指出这引发隐私担忧与全球讨论。

> [!info] 建议复习原书图表：第 393 页 - 表 C.1
> 16 个代表模型的「厂商/发布时间/参数量/最大 token 数/是否开源」总表；核心结论是**闭源旗舰（GPT-4.1、Gemini 2.5 Pro、Grok 3.5）已进入 1M token 时代，而开源阵营以 128K 为主、靠 MoE 拉低参数成本**。数值照抄如下：

| 模型 | 厂商 | 发布 | 参数量 | 最大 tokens | 开源 |
|---|---|---|---|---|---|
| GPT-4o | OpenAI | 2024-05 | 200B* | 128K | 否 |
| GPT-4.1 | OpenAI | 2025-04 | N/A | 1M | 否 |
| o1 | OpenAI | 2024-10 | 400B* | 128K | 否 |
| o3 | OpenAI | 2024-12 | 200B* | 128K | 否 |
| Gemini 2.5 Pro | Google | 2025-05 | N/A | 1M | 否 |
| Gemma-3 | Google | 2025-03 | 1B–27B | 128K | 是 |
| Claude Sonnet-3.7 | Anthropic | 2025-02 | N/A | 200K | 否 |
| Command R+ | Cohere | 2024-08 | 100B | 128K | 否 |
| Llama-4 | Meta | 2024-09 | 90B | 128K | 是 |
| Falcon3-10B-Base | TII-UAE | 2024-12 | 10B | 32K | 是 |
| Mixtral-8x22B-Instruct-v0.1 | Mistral AI | 2024-03 | 141B | 64K | 是 |
| Qwen2.5 72B | Alibaba Cloud | 2024-09 | 72B | 128K | 是 |
| Grok 3.5 | xAI | 2025-02 | 314B | 1M | 否 |
| DeepSeek-V3 | DeepSeek AI | 2024-12 | 671B | 128K | 是 |
| DeepSeek-R1 | DeepSeek AI | 2025-01 | 671B | 132K | 是 |
| Phi-4.0 | Microsoft | 2024-12 | 14B | 128K | 是 |

（* 为估计值，原书标注 *Estimated size）

> [!warning] 两处与正文矛盾（原书如此，勿替它圆）
> 1. 表 C.1 中 **Llama-4** 行为「2024-09 / 90B / 128K」，而 C.1.6 正文说 Llama 4 于 **2025 年 4 月**发布、Scout 为 109B / 10M token 上下文——时间、参数、上下文三者均不一致。
> 2. 表 C.1 中 **Grok 3.5** 行发布时间为「2025-02」，而 C.1.10 正文说 Grok 3 在 2025-02、Grok 3.5 在 **2025-05 beta**。
> 3. **原书未给出任何模型的 API 定价**——表 C.1 无价格列，附录 C 全文也无每百万 token 单价数字；硬性数字只有 E.3.1 的硬件成本（A100 ≥ $10,000、云端约 $1.50/小时）。

---

#### C.2 How to choose a model（p393）

> [!note] 九大选型维度（原书顺序）
> ① 模型用途 ② 闭源 vs 开源 ③ 模型大小（参数量）④ 上下文窗口 ⑤ 多语言支持 ⑥ 准确率 vs 速度 ⑦ 成本与硬件 ⑧ 任务适配（基准测试）⑨ 安全与偏见。每个用例需求独特，选型通常**需要实测多个模型**，这九个维度用来缩小范围。

##### C.2.1 Model purpose（p394）

- 通用型（GPT-4、Gemini 1.5 Pro）vs 专用型（Code Llama、Qwen-Coder——名字即用途）。
- **专用模型通常更小**；用例明确时应优先选「为该目的创建并训练」的模型。
- 常见特化方向：文本分类、情感分析 → 摘要、翻译、代码分析、文本生成、问答、逻辑推理；很多基础模型能覆盖其中多项组合。

##### C.2.2 Proprietary vs. open source（p394–395）

| 维度 | 闭源（proprietary） | 开源（open source） |
|---|---|---|
| 架构/参数/训练细节 | 通常不披露 | 完全透明 |
| 交付形态 | 云端订阅 + REST API（OpenAI、Gemini、Cohere、Anthropic、Stability AI） | 自托管权重 |
| 计费 | 按准确率档位 + token 数量 | 无许可费，但自担基础设施 |
| 数据风险 | 数据被留存认提供方，敏感数据有顾虑 | 可全私有部署；可领域微调 |
| 成本 | 便利、按量付费 | 需配 GPU、IT 运维 |
- 折中方案：**托管 LLM 平台**——IBM watsonx、Amazon Bedrock、Azure AI Studio、Google Vertex AI（可同时跑开源与闭源模型，省去自托管运维）。
- LangChain 两边都支持：闭源直接官方包，开源经 [[Ollama]] 等推理引擎包装器。

##### C.2.3 Model size (number of parameters)（p395）

- 参数 = 神经网络中训练时调整的**权重**；参数越多可捕捉的复杂度越高，但**硬件（内存、高性能 GPU）与推理延迟代价越大**。
- 规模跨度：从 GPT-4、Gemini 1.5 Ultra 的**万亿级**，到 Mistral、Gemma 的**几十亿级**。
- 压缩技术可显著缩减模型而基本不掉精度——详见附录 E 的 [[量化]]。

##### C.2.4 Context window size（p395）

- 允许的输入 token 数直接影响可用性：小窗口适合简短 prompt 与直接交互（多为窄任务专用模型）；大窗口（多为通用型）适合细节丰富、上下文长的复杂多步任务。
- 结论：**token 上限必须与项目需求对齐**——短平快任务不必为大窗口买单。

##### C.2.5 Multilingual support（p395–396）

- 有的 LLM 甚至掌握**古拉丁语、希腊语、腓尼基语**，有的基本只覆盖英文。
- 训练数据充足的语言（**英文、中文、西班牙文**）普遍表现最好；小语种需求 → 找专用 LLM 或自己微调。

##### C.2.6 Accuracy vs. speed（p396）

- 大模型：精度高、响应慢、算力大；小模型：快、适合实时应用、牺牲部分精度。
- **压缩技术正在弥合差距**：低参数量的紧凑模型已能达到大模型的准确率——速度/精度的取舍不再是硬限制（呼应附录 E 量化）。

##### C.2.7 Cost and hardware requirements（p396）

- 闭源：按准确率 + token 计费，精度越高越贵，需在精度与预算间权衡。
- 开源：许可费省了，但成本转移到**硬件**（强力 GPU、足够 RAM、可靠虚机）与**IT 人力**（部署/维护/支持）。
- 决策原则：目标是便利与性能 → 闭源；目标是灵活与省钱（且能承担硬件与 IT 投入）→ 开源。

##### C.2.8 Task suitability (standard benchmarks)（p396–398）

- 榜单入口：**Hugging Face Open LLM Leaderboard**、**LMSYS Chatbot Arena Leaderboard**（集中对比，省去自测）。
- 六大基准（描述摘自相应研究论文）：

| 基准 | 考什么 | 关键数字 | 论文 |
|---|---|---|---|
| **IFEval** | 指令遵循能力 | 25 类可验证指令、500 条 prompt；比人工评估（贵、不稳定）和 LLM 评估（有偏）更可复现 | arxiv 2311.07911 |
| **BBH**（BIG-Bench Hard） | 23 个挑战任务（LM 历史上弱于人类平均的任务） | 用 CoT 提示后 PaLM、Codex 分别在 10、17 个任务上超人；few-shot 单独使用会**低估**模型潜力 | arxiv 2210.09261 |
| **MATH（L5）** | 数学问题求解 | 12,500 道难题（每题附分步解答）；模型准确率仍低 → 单纯堆规模不够，需要新算法 | arxiv 2103.03874 |
| **GPQA** | 研究生级「Google 防」问答 | 448 道生物/物理/化多选题；专家 65%（剔除错误后 74%），联网非专家仅 34% | arxiv 2311.12022 |
| **MuSR** | 叙事中的多步推理 | 1,000 词谋杀推理故事（神经符号合成算法生成）；暴露 CoT 等现有推理技术的短板 | arxiv 2310.16049 |
| **MMLU-Pro** | 更难的多任务理解 | 选项从 4 扩到 10、剔除平凡噪声题；比 MMLU 掉 16%–33% 分、对 prompt 变化更稳；CoT 模型表现更好 | arxiv 2406.01574 |

> [!info] 建议复习原书图表：第 398–399 页 - 表 C.2
> 20 个主流模型的六基准得分快照；核心结论是**没有一个模型六项全优——闭源旗舰强在 GPQA/MMLU-Pro，开源阵营里 Qwen2.5-72B-Instruct 的 IFEval 86.38 与 DeepSeek-V3 的 MMLU-Pro 75.90 已能对标 GPT-4o（85.60 / 74.68）**，但开源模型在 MATH-L5 上普遍崩（Qwen2.5-72B 仅 1.21）。

表 C.2 数值照抄（%）：

| 模型 | IFEval | BBH | MATH-L5 | GPQA | MuSR | MMLU-Pro |
|---|---|---|---|---|---|---|
| GPT-4o | 85.60 | 83.10 | 76.60 | 53.60 | N/A | 74.68 |
| Gemini 2.0 Flash | N/A | 86.80 | 89.70 | 62.10 | N/A | 76.40 |
| Claude 3.5 Sonnet | 88.00 | N/A | 71.1 | 59.40 | N/A | 78.00 |
| Command R+ | N/A | N/A | 44.0 | N/A | N/A | N/A |
| Grok-2 | 75.50 | N/A | 76.1 | N/A | N/A | N/A |
| DeepSeek-V3 | 86.10 | N/A | N/A | 59.10 | N/A | 75.90 |
| Qwen2.5-72B-Instruct | 86.38 | 61.87 | 1.21 | 16.67 | 11.74 | 51.40 |
| Qwen2.5-Coder-32B | 43.63 | 48.51 | 30.59 | 12.86 | 15.87 | 47.81 |
| Qwen2.5-Math-7B | 24.60 | 22.01 | 30.51 | 5.82 | 5.00 | 19.09 |
| Llama-3.3-70B-Instruct | 89.98 | 56.56 | 0.23 | 10.51 | 15.57 | 48.13 |
| Mixtral-8x22B-Instruct-v0.1 | 71.84 | 44.11 | 18.73 | 16.44 | 13.49 | 38.70 |
| Mistral-7B-v0.3 | 22.66 | 23.95 | 3.02 | 5.59 | 8.36 | 21.70 |
| Gemma-2-27B-it | 79.78 | 49.27 | 0.76 | 16.67 | 9.11 | 38.35 |
| Falcon 3-10B-Base | 36.48 | 41.38 | 24.77 | 12.75 | 14.17 | 36.00 |
| Phi-3.5-MoE-instruct | 69.25 | 48.77 | 22.66 | 14.09 | 17.33 | 40.64 |

> [!warning] 时效提醒（原书自己强调）
> 表 C.2 只是「出版时点快照」，用前应去榜单查所用模型最新版本的成绩；注意表内 Llama-3.3-70B 的 GPQA 在表 C.2 为 10.51、在表 E.2（p409）为 11.51——两表数值不一致，原书如此。

##### C.2.9 Safety and Bias（p399）

- 目标：避免有害/冒犯/偏见输出（性别歧视、种族主义、仇恨内容）——模型从海量互联网文本学习，其中本就含有害素材，**必须配过滤与监控**。
- 偏见示例：默认「医生=男、护士=女」即固化过时性别偏见。
- 高敏感领域：**医疗、客服、教育**；需持续精炼训练数据 + 微调 + 优先测试修正。

##### C.2.10 A practical example（p399–401）

**场景**：为金融机构开发「Python 交易策略代码助手」聊天机器人——用户是支持交易员的开发者；代码须用到**专有内部交易库**，公司政策严禁把相关代码发给外部系统；要求**快且准**（行情剧烈波动期不能等）；**成本不是限制因素**。

四步决策流（对应图 C.1）：

1. **通用 vs 专用** → 选编码专用（尤其 Python）模型；
2. **隐私与保密** → 专有库代码不能外发 → 必须开源模型、数据留在组织内；
3. **模型大小** → 成本不设限但要平衡准确率与速度 → **中型模型**；候选缩到 7 个（Qwen2.5-Coder-32B、Phind CodeLlama-34B、DeepSeek-Coder-7B、CodeLlama-7B-Python、StarCoder2-3B、CodeLlama-70B-Instruct、CodeLlama-70B-Python）；
4. **准确率评估** → 用 **Python HumanEval** 分（Hugging Face 榜单 https://mng.bz/Z95A）→ 最终选 **Qwen2.5-Coder-32B**（准确率与速度的最佳平衡）。

> [!info] 建议复习原书图表：第 400 页 - 图 C.1
> 选型流程图：需求定义 → 通用/专用分支 → 开源/闭源分支（保密性驱动）→ 大/中/小模型分支 → 候选清单 → HumanEval 评估定选；核心结论是**约束条件（保密性）比偏好（成本）更早、更强地收窄选择空间**。

> [!info] 建议复习原书图表：第 401 页 - 表 C.3
> Python HumanEval 排名（Hugging Face 榜单）；核心结论是 **Qwen2.5-Coder-32B-Instruct 以 83.20 居首，且比第二名 DeepSeek-Coder-7B-Instruct（80.22）只小略贵但快，中型码模型性价比最高**。数值照抄：

| 模型 | Python HumanEval |
|---|---|
| Qwen2.5-Coder-32B-Instruct | 83.20 |
| DeepSeek-Coder-7B-Instruct | 80.22 |
| CodeLlama-70B-Instruct | 75.60 |
| Phind-CodeLlama-34B-v2 | 71.95 |
| CodeLlama-70B-Python | 55.49 |
| CodeLlama-7B-Python | 40.48 |
| StarCoder2-7B | 34.09 |

> [!warning] 原书前后不一致
> 正文与图 C.1 的候选清单写 **StarCoder2-3B**，表 C.3 却列为 **StarCoder2-7B**——原书如此，两处型号不一致。

---

#### C.3 A word of caution（p401–402）

> [!note] 五大风险清单（部署 LLM 前必须逐条过）

| 风险 | 要点 | 对策（原书给出） |
|---|---|---|
| **偏见 Bias** | 继承并复现训练数据偏见 → 有害刻板印象、不公结果 | guardrails：内容过滤、人工监督、提示工程；多模型对比选偏见最小者 |
| **隐私与安全 Privacy** | 闭源 LLM 可能用你的 prompt 训练模型 | 私有环境部署开源模型；或选承诺不用 prompt 训练的企业套餐（如 OpenAI）；最终仍取决于**你是否信任提供商** |
| **幻觉 Hallucination** | 产生错误/编造答案 | 保持透明与可解释；用 LangChain 评估框架提升响应准确率 |
| **责任与 Liability** | LLM 输出致损时责任归属法律尚不清晰 | 提供商条款里普遍有免责声明；部署时定问责标准与使用指南 |
| **知识产权 IP** | 训练数据不受限的模型可能生成侵权内容 | 有模型只用公有领域素材训练；严格 IP 合规场景须验证所选 LLM 不含专有/版权内容 |

---

### 附录 D. Installing SQLite on Windows（p403）

> [!tip] 本附录定位
> [[SQLite]] **不需要安装程序**：解压 + 放入文件夹 + 加入系统 Path 即用。装好后即可创建第 10、12 章示例所用的数据库。

#### D.1 Installing SQLite（p403）

四步（其他操作系统见 SQLite 官方文档）：

1. **下载**：到 `www.sqlite.org/download.html`，下载最新 zipped tools 包，例如 `sqlite-tools-win-x64-3460100.zip`。
2. **解压**：解压到某文件夹（如 `C:\sqlite`），解压后可见含 `sqlite3` 可执行文件的目录 `C:\sqlite\sqlite-tools-win-x64-3460100`。
3. **加入系统 Path**：
   - 开始菜单 → Control Panel → 搜索 "edit system system environment variables"；
   - System Properties → 点 **Environment Variables**；
   - System Variables 区选中 **Path** → **Edit**；
   - 在列表末尾追加 `C:\sqlite\sqlite-tools-win-x64-3460100` → OK 关闭所有对话框。
4. **验证**：打开**新的**命令行窗口输入：

```bat
sqlite3
```

设置正确则进入 SQLite 提示符，即可开始创建与管理数据库（供第 10、12 章示例使用）。

> [!warning] 易错点
> 第 4 步必须开**新**命令窗口——已开着的窗口不会刷新 Path，是最常见的「装了却找不到命令」原因。

---

### 附录 E. Open source LLMs（p405）

> [!abstract] 附录 E 主线
> 为什么离开 [[OpenAI]] 公共 REST API？**成本**（跑摘要示例要几分到几美元）与**隐私**（有的公司整体封禁 OpenAI 防泄密）。本附录给完整 [[本地部署]] 路线：**E.1** 收益（透明/隐私/社区/省钱）→ **E.2** 流行开源模型总表 → **E.3** 本地运行考量（硬件极限、[[量化]]、OpenAI 兼容 API）→ **E.4** 八大本地推理引擎（[[llama.cpp]]→[[Ollama]]→[[vLLM]]→[[llamafile]]→[[LM Studio]]→[[LocalAI]]→[[GPT4All]]→对比与选型）→ **E.5** Hugging Face Transformers 直接推理 → **E.6** 把第 4 章摘要引擎切到本地 Mistral。

#### E.1 Benefits of open source LLMs（p405）

> [!note] 四大收益
> 成本、隐私、灵活性三方面占优：数据可控、免许可费、可定制；社区驱动开发推动创新，使开源模型足以与闭源竞争。

##### E.1.1 Transparency（p406）

- 闭源模型 = 黑盒：难以理解、合规困难（尤其医疗、金融等受监管行业），限制可定制性，审计与问责困难。
- 开源：架构、训练数据、方法**全透明**——组织可检查、验证、修改代码以满足特定需求；来源透明增强对模型完整性的信任（可验证的保证 vs 盲信）。
- 代价：**透明带来责任**——缺陷与经济损失由使用者自担；开放访问若防护不当会有网络安全风险。

##### E.1.2 Privacy（p406）

- 受监管行业（金融、医疗）中 PII 泄露直接损害信任与声誉；使用闭源公有云 LLM 有安全与 IP 风险。
- 开源支持**本地或私有云部署**：数据留在企业网内、降低暴露面；可按隐私需求定制（安全协议、内容过滤、数据匿名化）；支持合规（隐私法规、行业标准）。法规趋严 → 开源对「要掌控数据」的组织吸引力持续上升。

##### E.1.3 Community driven（p406–407）

- 闭源 = 单一组织的固定愿景；开源 = 多元社区（个人到企业）贡献功能、公 fork 与私定制。
- 社区产出多样模型与训练方法 → 快速缩小与闭源的性能差距（架构/数据集/训练方法都在进步）。
- 风险：社区项目可能出现**纠纷或管理不善**拖慢进度。
- 尽管如此，开源让小组织也能与头部竞争，拉平竞技场。
- 选择原则：要控制权/定制/社区参与 → 开源；要严格 SLA/开箱即用 → 闭源。

##### E.1.4 Cost savings（p407）

- 无许可费 → 通常更省钱；但**本地部署有前期资本支出**，云端跑有持续运营费用。即便如此，**中长期 TCO（总拥有成本）通常低于**闭源的循环计费。
- 用量小 → 按量付费的闭源更实际；用量上来后转开源省钱；已有部署管理技能 → 一开始就本地可能更划算——但要计入**隐性成本**（员工花在部署维护上的时间）。
- 场景差异：**大文本量摘要**类任务闭源按 token 计费很贵，开源划算；用 [[RAG]] 等高效策略、文本处理量小的应用，闭源可能更经济。
- 微调红利（也是成本）：开源可微调成专有模型，但需顾问费、人力、算力、周期；当没有任何闭源模型适合你的领域时，「自建 + 微调开源模型」可能是唯一选项。

---

#### E.2 Popular open source LLMs（p407）

原书按 **Model Type** 把模型分四类：

| 类型 | 含义 |
|---|---|
| **Foundation** | 通用基础模型（原始数据训练）——适合研究、实验、微调，**通常不能直接面向终端用户** |
| **Instruct** | 微调过，能遵循指令/做问答 |
| **Code** | 生成、解释、调试代码 |
| **Domain-specific** | 面向特定行业/业务 |

> [!info] 建议复习原书图表：第 408 页 - 表 E.1
> 出版时点最受欢迎的开源 LLM 总表（模型/厂商/Hugging Face 链接/类型/参数量/上下文/许可证）；核心结论是**Apache 2.0 与 MIT 许可（Qwen-Coder、Mixtral、Mistral、DeepSeek、Phi）可无顾虑商用，而 Llama/Qwen 基座/Gemma/Falcon 各有专属许可证需逐条核对**。数值照抄：

| 模型 | 厂商 | 类型 | 参数（B） | 上下文（K token） | 许可证 |
|---|---|---|---|---|---|
| DeepSeek-V3 | DeepSeek AI | Foundation | 671 | 128 | MIT License |
| Qwen2.5-72B-Instruct | Qwen | Instruct | 72 | 128 | Qwen License |
| Qwen2.5-Coder-32B | Qwen | Code | 32 | 32 | Apache 2.0 |
| Qwen2.5-Math-7B | Qwen | Domain-specific (Math) | 7 | 32 | Apache 2.0 |
| Llama-3.3-70B-Instruct | Meta Llama | Instruct | 70 | 128 | Llama 3.3 Community License |
| Mixtral-8x22B-Instruct-v0.1 | Mistral AI | Instruct | 141 | 64 | Apache 2.0 |
| Mistral-7B-v0.3 | Mistral AI | Foundation | 7 | 32 | Apache 2.0 |
| Gemma-2-27b-it | Google | Foundation | 27 | 8 | Gemma License |
| Falcon3-10B-Base | TII-UAE | Foundation | 10 | 32 | Falcon LLM License |
| Phi-3.5-MoE-instruct | Microsoft | Instruct | 41.9 | 128 | MIT License |

> [!info] 建议复习原书图表：第 409 页 - 表 E.2
> 上表模型在六大基准（定义见附录 C.2.8）上的得分（源自 Hugging Face Open LLM Leaderboard 摘录）；核心结论是**同一家族不同型号用途迥异——要指令型聊天机器人看 IFEval（Qwen2.5-72B-Instruct 86.38 最强），要解数学题反而选小模型 Qwen2.5-Math-7B（MATH 30.51 且更省资源）**。数值与表 C.2 相同（DeepSeek-V3 86.10/59.10/75.90 等照抄，此处不重复）。

---

#### E.3 Considerations on running open source LLMs locally（p409）

> [!note] 本节主线
> LLM 两阶段：**训练**（学模式、调权重）与**推理**（用权重对新输入做预测）。开源权重在 [[HuggingFace]]、[[LM Studio]]、[[Ollama]] 上都易得，难点在**推理阶段的硬件**。三大子问题：消费级硬件极限（E.3.1）、量化怎么救（E.3.2）、OpenAI REST API 兼容让切换零成本（E.3.3）。

##### E.3.1 Limitations of consumer hardware（p410）

- 生产级托管大模型的硬件账（原书数值）：

| 项目 | 数值 |
|---|---|
| **Llama-70B**（float16 单精度加载） | 需 **140 GB** RAM + 磁盘 |
| NVIDIA **A100** 高端 GPU | 售价 **$10,000 或更高** |
| A100 云端租用 | 约 **$1.50/小时** |

- 但本地**实验**可 viable：量化 + 专用推理引擎把门槛降到 **16 GB 或 32 GB RAM、无独立 GPU** 的笔记本/台式机。

##### E.3.2 Quantization（p410）

- 原理：降低权重精度来缩模型——典型从 16/32 位浮点（每参数 **2–4 字节**）压到 **4 位整数（0.5 字节/参数）**，用少量精度换更快更省的推理。
- 硬例子：**Llama 2 7B 从 13.5 GB（16 位）→ 3.9 GB（4 位量化）**，可跑在普通笔记本上。

五种常见量化技术：

| 技术 | 要点 |
|---|---|
| **PTQ**（Post-Training Quantization） | 训练后施加；简单但可能损精度 |
| **QAT**（Quantization-Aware Training） | 训练中集成；精度更好但更复杂 |
| **GPTQ**（Generalized Post-Training Quantization） | GPT 与 PTQ 结合 |
| **NF4**（Normal Float 4） | 4 位 normal float，常优于标准 4 位整数量化 |
| **GGML / GGUF** | Georgi Gerganov 的 CPU 运行模型工具；GGUF 是增强版，支持更广的开源模型 |

- 工具：**bitsandbytes**（Tim Dettmers 作）可 `pip install`，Hugging Face 有文档。
- 找量化模型：Hugging Face 搜 "GGML"/"GGUF"，或直接经推理引擎（Ollama / LM Studio）获取。

> [!tip] 深入量化
> 原书推荐文章 "How Is llama.cpp Possible?"（Finbarr Timbers，https://finbarr.ca/how-is-llama-cpp-possible）。
> 现代量化 + 优化引擎已大幅降低本地运行开源 LLM 的门槛，硬件有限的用户也能学习与实验。

##### E.3.3 OpenAI REST API compatibility（p411–414）

- 很多推理引擎内嵌 HTTP 服务器，**暴露 OpenAI REST API 兼容端点**：可直接用标准 OpenAI 库，学一次到处用，还能**无缝换引擎**（同一份客户端代码测多个引擎）。
- 本小节给三套可对任何引擎跑的代码（通常只需改端口号）。

**① 直接 curl 调用（/chat/completions）**——先看 OpenAI 公共服务的样子（Windows 可用命令行窗口或 Git Bash）：

```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR-OPENAI-KEY" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
    { "role": "system", "content": "You are a helpful AI assistant." },
    { "role": "user", "content": "How many Greek temples are in Paestum?" }
    ],
    "temperature": 0.7
  }'
```

响应（截取关键结构）：`choices[0].message.content` 为答案正文，`usage` 含 `prompt_tokens: 28`、`completion_tokens: 163`、`total_tokens: 191`，`finish_reason: "stop"`。

对**本地开源 LLM** 发同样请求：

```bash
curl https://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mistralai/Mistral-7B-v0.3",
    "messages": [
    { "role": "system", "content": "You are a helpful AI assistant." },
    { "role": "user", "content": "How many Greek temples are in Paestum?" }
    ],
    "temperature": 0.7
  }'
```

本地请求**不需要 OpenAI key**（省略 Authorization 头），只需改两处：
- **端口号**：每个引擎默认端口不同（未必是 8000），查引擎文档；
- **模型名**：有的引擎沿用 Hugging Face 命名（`mistralai/Mistral-7B-v0.3`），有的有自己的命名法。

**② Python OpenAI 库（Listing E.1，p413）**——`pip install openai` 后：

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
    { "role": "system", "content": "You are a helpful AI assistant." },
    { "role": "user", "content": "How many Greek temples are there in Paestum?" }
  ],
  temperature=0.7
)
print(completion.choices[0].message.content)
```

指向本地引擎的改法（注意多出的 **base_url** 参数）：

```python
from openai import OpenAI
port_number = '8080'
client = OpenAI(
    base_url=f'http://localhost:{port_number}/v1',
    api_key = "NO_KEY_NEEDED"
)
completion = client.chat.completions.create(
  model="mistral",
  messages=[
    { "role": "system", "content": "You are a helpful AI assistant." },
    { "role": "user", "content": "How many Greek temples are there in Paestum?" }
  ],
  temperature=0.7
)
print(completion.choices[0].message.content)
```

（用 LM Studio 就把端口设为 8080，模型名按引擎命名习惯改。）

**③ LangChain 的 OpenAI 包装器**——改 base URL 即可：

```python
from langchain_openai import ChatOpenAI
port_number = '8080'
llm = ChatOpenAI(openai_api_base=f'http://localhost:{port_number}/v1')
response = llm.invoke("How many Greek temples are there in Paestum?")
print(response.content)
```

> [!note] 关键结论：兼容层是「零改码切换」的基础
> PoC 阶段用 OpenAI、生产切本地开源 LLM，**只要推理引擎支持 OpenAI 兼容 API，切换就不用重写或重测代码**——这是全书「先 API 后本地」路线的技术支点。

---

#### E.4 Local inference engines（p414）

> [!note] 推理引擎是什么
> 在消费级硬件上跑开源 LLM 的**宿主程序**：托管本地模型、处理客户端请求（Python/JS/Java/C++/Go/Rust 等原生绑定），大多还带**本地 HTTP 服务器 + OpenAI 兼容端点**。选择依据：硬件、经验、项目要求。

> [!info] 建议复习原书图表：第 415 页 - 图 E.1
> 本地推理引擎的「血统与功能」图；核心结论是**llama.cpp 与 vLLM 是两大基础后端——Ollama、llamafile、LocalAI、GPT4All、LM Studio 都建在 llama.cpp 之上，而 vLLM 独立成派（目前只有 LocalAI 同时基于它）**，理解这张谱系图就理解了整个 E.4 的组织结构。

##### E.4.1 llama.cpp（p415–417）

- 定位：**最早为消费级硬件高效跑开源模型设计的引擎之一**；最初为 Apple silicon GPU + 4 位整数量化支持 Llama，现已扩展到 Linux、Windows（x86）、甚至 Raspberry Pi。
- 支持模型：Mistral、Gemma、Phi、Falcon 等大量量化模型；**2 到 8 位整数量化**；绑定语言：Python、Java、C#、Go、Scala、Ruby。

**搭建三步（SETUP）：**

1. **构建可执行文件**：从 GitHub 下载源码，用 make / CMake / Zig / gmake 等构建；高级选项含 Metal、MPI、BLAS。
2. **准备模型权重**：从 [[HuggingFace]] 取量化版本（如 `Mistral-7B-Instruct-v0.2-GGUF`）或按 GitHub 指引自制；确认磁盘与 RAM 装得下。
3. **运行推理**：

```bash
./main -m ./models/mistral-7b-instruct-v0.2.Q2_K.gguf \
  -p "How many Greek temples are there in Paestum?" -n 512
```

（官方 GitHub：https://github.com/ggerganov/llama.cpp）

**Python 绑定：**

```bash
pip install llama-cpp-python
```

该命令除下载库外还会**尝试用 CMake 和系统 C 编译器从源码构建 llama.cpp**；GPU 支持需额外配置。用法（改编自官方文档，Listing E.2）：

```python
### Adapted from official documentation at
### https://github.com/abetlen/llama-cpp-python
from llama_cpp import Llama
llm = Llama(
      model_path="./models/mistral-7b-instruct-v0.2.Q2_K.gguf"
)
output = llm(
      """Q: What are the planets
      in the solar system? A: """,
      max_tokens=32,        # 最多生成 32 token；设 None 则生成到上下文窗口末尾
      stop=["Q:", "\n"],    # 在模型将生成新问题前停止
      echo=True             # 把 prompt 回显进输出
)
print(output)
```

输出为 JSON（`object: "text_completion"`，`usage` 含 prompt_tokens 14 / completion_tokens 28 / total_tokens 42）。

**LangChain 集成**（需先装 llama-cpp-python）：

```python
from langchain_community.llms import LlamaCpp
llm = LlamaCpp(model_path="./models/llama-2-7b-chat.ggmlv3.q2_K.bin")
```

**OpenAI 兼容端点**：llama.cpp 自带本地 HTTP 服务器提供 OpenAI 兼容 REST 端点——直接用 E.3.3 的 curl/Python 示例，改好端口与模型名即可。

> [!note] 为什么必须懂 llama.cpp
> 原书未给完整安装细节，但**后面讨论的很多引擎都建在 llama.cpp 之上或受其设计启发**——它是本地推理生态的根。

##### E.4.2 Ollama（p417–421）

- 定位：开源 LLM 的**托管环境**（Windows/macOS/Linux），与 llama.cpp 不同**无需从源码构建**，官网 https://ollama.ai 直接下安装包。

**交互模式**：安装后启动客户端（Windows 从开始菜单），终端里一条命令即可跑模型：

```bash
ollama run mistral
```

命令会从 Ollama 远程库下载所选模型（此处 Mistral）的量化版本，终端显示下载进度（见第 418 页图 E.2），之后可直接对话（响应可能较慢）：

```
>>> How many Greek temples are in Paestum?
 There are three Greek temples in Paestum, which is a town on the coast of
 southern Italy. ...
```

- 原生支持 Llama、Phi、Gemma 等热门模型；可浏览 https://ollama.com/library；跑来自 Hugging Face 等处的 GGUF 模型：复制到本地文件夹后按 Ollama 文档导入。

> [!info] 建议复习原书图表：第 418 页 - 图 E.2
> Ollama 终端下载 Mistral 的进度界面；核心结论是**`ollama run <model>` 一条命令自动完成「下载量化模型 → 加载 → 进入对话」，这是所有引擎里最低的起手门槛**。

**服务器模式**：服务器监听 **端口 11434** 的 REST API。

> [!warning] 原书明确提示（易错点）
> **Ollama 的 REST API 端点是私有的、与 OpenAI 规范不兼容**——E.3.3 的代码示例不能直接用！（同一页又说明 /api/chat 的 payload 格式与 OpenAI 请求结构兼容，原书表述本身存在张力，复习时记牢：端口 11434 + 专有路径 /api/generate、/api/chat。）

curl 示例（/api/generate，默认**流式**——每个词一个独立 JSON 对象）：

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "mistral",
  "prompt":"How many Greek temples are in Paestum?"
}'
```

流式输出片段（每词一个对象，`done: false`）：

```json
{"model":"mistral","created_at":"2024-12-28T11:52:26.1375731Z","response":" There","done":false}
{"model":"mistral","created_at":"2024-12-28T11:52:26.5276658Z","response":" are","done":false}
```

要等完整响应就设 `stream: false`，得到单个对象（含 `done_reason: "stop"`、`total_duration`、`load_duration`、`prompt_eval_count: 16`、`eval_count: 123` 等统计）：

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "mistral",
  "prompt":"How many Greek temples are in Paestum?",
  "stream":false
}'
```

/api/chat 端点（payload 与 OpenAI 对应结构兼容）：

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

**原生 Python 库**：

```bash
pip install ollama
```

```python
import ollama
response = ollama.chat(model='mistral', messages=[
    { "role": "system", "content": "You are a helpful AI assistant" },
    { "role": "user", "content": "How many Greek temples are in Paestum?" }
])
print(response['message']['content'])
```

- /generate 端点版：`ollama.generate(model='mistral', prompt='How many Greek temples are in Paestum?')`
- 流式：chat/generate 调用中设 `stream=True`；自定义主机或超时则建 `Client(host='http://mylocalserver:8000')`；异步用 `AsyncClient` + `asyncio`：

```python
import asyncio
from ollama import AsyncClient
async def chat():
    message = {'role': 'user', 'content': 'How many Greek temples are in Paestum?'}
    response = await AsyncClient().chat(model='mistral', messages=[message])
    print(response['message']['content'])
asyncio.run(chat())
```

**LangChain 集成**（包装 Ollama Python 库、实现 [[Runnable]] 接口）：

```python
from langchain_community.llms import Ollama
ollama = Ollama(model='mistral')
query = 'How many Greek temples are in Paestum?'
response  = llm.invoke(query)
print(response)
```

```python
for chunks in llm.stream(query):
    print(chunks)
```

> [!warning] 原书代码笔误
> 上面 LangChain 示例（p421）变量名为 `ollama`，但调用处写的是 `llm.invoke(query)` / `llm.stream(query)`——**变量名对不上，原书如此**，实际运行需统一为 `ollama.invoke(...)` 或把变量改名 `llm`。

- 生态：Ollama 的 GitHub 文档收录社区集成（Web/桌面 UI、Emacs/Vim 终端插件等）。
- 定位建议：Ollama 适合本地探索开源模型；若要在 Linux 上、用强 GPU（可能云端）跑**非量化** LLM 建生产级方案 → 转 [[vLLM]]。

##### E.4.3 vLLM（p422–423）

- 定位：**高性能 Python LLM 推理库**，C++ 核心 + CUDA 二进制；面向 **Linux 系统 + 高端 GPU**（V100、T4、RTX20xx、A100、L4、H100）；官方文档 https://docs.vllm.ai。

性能特性（官方页面）：

| 特性 | 说明 |
|---|---|
| **高吞吐服务** | 业界领先推理速度 |
| **PagedAttention** | 对 attention 的 key/value 数据做高效内存管理 |
| **连续批处理（continuous batching）** | 动态打包到达的请求提升效率 |
| **CUDA/HIP graph 执行** | 加速模型执行 |
| **量化支持** | GPTQ、AWQ（Activation-aware Weight Quantization）、SqueezeLLM |

灵活性与易用性：

- Hugging Face 集成、高级解码算法（并行采样、beam search 等）、**张量并行**（多 GPU 分布式推理）、流式输出、**OpenAI 兼容 API**、NVIDIA 与 AMD GPU 都支持。
- 支持架构：BLOOM、Falcon、GPT-J、GPT-NeoX、Vicuna、Llama、Mistral；虽能跑量化模型，但**为大模型版本优化**（如 Llama-2-70B-hf、Falcon-180B）。

**安装与服务**（建议 venv 专用虚拟环境）：

```bash
pip install vllm
```

另开终端启动本地 OpenAI 兼容 HTTP 服务器（会从 Hugging Face 下载模型，默认 **端口 8000**）：

```bash
$ python -m vllm.entrypoints.openai.api_server \
  --model mistralai/Mistral-7B-v0.1
```

**OpenAI 兼容端点**：直接用 E.3.3 的 curl / Python / LangChain 示例，端口设 8000、模型名按 vLLM 命名。

**离线批量推理（vLLM 独门能力，Listing E.3，p423）**——一次操作处理多个请求：

```python
from vllm import LLM, SamplingParams

# 定义 prompts
prompts = [
    "How many temples are there in Paestum?",
    "Who built the aqueduct in Segovia?",
    "Is LeBron James better than Michael Jordan?",
    "Summarize the Lord of The Rings in three sentences.",
]
# 配置采样参数
sampling_params = SamplingParams(temperature=0.7, top_p=0.95)
# 初始化 LLM
llm = LLM(model="mistralai/Mistral-7B-v0.1")
# 生成响应
outputs = llm.generate(prompts, sampling_params)
# 打印输出
for output in outputs:
    prompt = output.prompt
    llm_response = output.outputs[0].text
    print(f"Prompt: {prompt!r}, LLM response: {llm_response!r}")
```

---

##### E.4.4 llamafile（p423–425）

- 定位：**「单个文件分发并运行 LLM」**（GitHub 描述）——把 GGUF 量化权重与 llama.cpp 的 C++ 可执行打包成一个文件，用 **Cosmopolitan-Libc**（"让 C 成为 build-once, run-anywhere 语言"）实现 macOS / Linux / Windows（`.exe` 后缀）免安装运行，实验门槛极低。
- GitHub（Mozilla-Ocho/llamafile，https://github.com/Mozilla-Ocho/llamafile）提供多种预构建 LLM（含近期 Llama、Gemma、Phi 版本）。

**运行四步**：

1. 下载预构建文件，如 `mistral-7b-instruct-v0.2.Q5_K_M.llamafile`；
2. 放入系统某目录；
3. 设权限：
   - macOS/Linux：`chmod +x mistral-7b-instruct-v0.2.Q5_K_M.llamafile`
   - Windows：重命名加 `.exe` 后缀 → `mistral-7b-instruct-v0.2.Q5_K_M.llamafile.exe`
4. 运行（Windows 示例）：

```bat
c:\temp>mistral-7b-instruct-v0.2.Q5_K_M.llamafile.exe -ngl 9999
```

- llamafile 启动 **Web 服务器 http://127.0.0.1:8080** 并自动打开浏览器进入聊天界面（图 E.3），即刻可对话；Web 服务器同时提供 **OpenAI 兼容的 /chat/completions 端点**——用 E.3.3 示例、端口 8080。

> [!info] 建议复习原书图表：第 424 页 - 图 E.3
> llamafile 指向本地服务器的聊天 Web UI；核心结论是**一个可执行文件 = 模型 + 引擎 + Web UI + OpenAI 兼容 API，「下载即用」没有任何安装步骤**。
> 延伸：作者 Justine Tunney 与 Mozilla 合作；博客 "Bash One-Liners for LLMs"（https://justine.lol/oneliners/）。

##### E.4.5 LM Studio（p425–428）

- 定位：**面向用户的本地推理引擎**，GPT4All 的直接竞品；macOS/Windows/Linux 安装包在 https://lmstudio.ai；凭 [[HuggingFace]] 集成提供「搜索 → 选择 → 下载 GGUF 模型」的无缝体验。

**模型搜索（图 E.4）**：① 搜索框输入模型名（如 Mistral）→ ② 左侧面板选模型变体 → ③ 右侧面板选具体量化版本（原书选了 **2-bit 量化——保真度很低**）→ 点 Download。下载后可直接聊天，也可启动后端服务器做程序化交互。

> [!info] 建议复习原书图表：第 425 页 - 图 E.4
> GGUF 搜索界面；核心结论是**量化位数在下载时就要选好（2-bit 保真度很低），LM Studio 把「挑模型 + 挑量化」都做成了纯 UI 操作**。

**聊天界面（图 E.5）**：左侧 Chat 菜单 → 顶部下拉选已下载模型 → 底部输入 prompt。响应时间取决于模型、量化等级与硬件，一般会有几秒延迟（图 E.6）。

> [!info] 建议复习原书图表：第 426–427 页 - 图 E.5 / 图 E.6
> 聊天界面与响应速度提示；核心结论是**「模型 × 量化等级 × 硬件」三因子共同决定本地推理延迟，UI 上等待几秒属正常预期**。

**服务器模式（图 E.7）**：① 左侧菜单点 Server 图标 → ② 设端口（如 8080）→ ③ 点 Start Server。日志确认服务器运行并暴露 OpenAI 兼容端点（节选）：

```
[2024-12-30 13:42:41.721] [INFO] [LM STUDIO SERVER] Success! HTTP server listening on port 8080
[2024-12-30 13:42:41.721] [INFO] [LM STUDIO SERVER] ->    GET  http://localhost:8080/v1/models
[2024-12-30 13:42:41.722] [INFO] [LM STUDIO SERVER] ->    POST http://localhost:8080/v1/chat/completions
[2024-12-30 13:42:41.722] [INFO] [LM STUDIO SERVER] ->    POST http://localhost:8080/v1/completions
[2024-12-30 13:42:41.722] [INFO] [LM STUDIO SERVER] ->    POST http://localhost:8080/v1/embeddings     <------------ NEW!
[2024-12-30 13:42:41.723] [INFO] [LM STUDIO SERVER] Model loaded: TheBloke/Mistral-7B-v0.1-GGUF/mistral-7b-v0.1.Q2_K.gguf
```

- 测试：把左侧面板给的示例 curl 复制到终端（Windows 建议 Git Bash 处理转义）或用 Postman；日志面板会实时显示请求处理（含 Context Overflow Policy: Rolling Window、First token generated、Finished streaming response 等条目）。
- 之后即可用 E.3.3 的 curl / Python / LangChain 代码，**端口 8080**、模型名按 LM Studio 命名。

> [!info] 建议复习原书图表：第 427 页 - 图 E.7
> 激活本地 HTTP 服务器的三步操作；核心结论是**LM Studio 的 Server 模式开箱即暴露 /v1/chat/completions、/v1/completions、/v1/embeddings 三类 OpenAI 兼容端点**。

##### E.4.6 LocalAI（p429–430）

- 定位：免费推理引擎，在消费级硬件（纯 CPU 或低端 GPU）上跑 **OpenAI 兼容 REST API**；支持量化开源 LLM 及 audio-to-text / text-to-audio / 多模态模型（本附录只讲文本 LLM）。
- 架构：**Go 编写的高层引擎，把 OpenAI 风格 REST 调用路由到后端引擎（llama.cpp、vLLM 或自定义后端，经 gRPC server 通信）**（图 E.8，改编自 LocalAI 文档）。

> [!info] 建议复习原书图表：第 429 页 - 图 E.8
> LocalAI 架构图（LLM 应用 → OpenAI 兼容 API → LocalAI 引擎 → 多个 gRPC 后端：llama.cpp / vLLM / 自定义）；核心结论是**LocalAI 本身不直接跑模型，它是「OpenAI 兼容外壳 + 可插拔推理后端」的路由层**。

**服务器模式**——主要分发方式是**容器镜像**（Docker / Podman / Kubernetes），启动容器时自动下载热门模型。CPU 跑 Mistral-OpenOrca：

```bash
docker run -ti -p 8080:8080 \
  localai/localai:v2.7.0-ffmpeg-core mistral-openorca
```

CUDA-12 GPU 版（`-gpu` 选项）：

```bash
docker run -ti -p 8080:8080 --gpus all \
  localai/localai:v2.7.0-cublas-cuda12-core mistral-openorca
```

- CPU、CUDA-11、CUDA-12 镜像在 Docker Hub 与 Quay.io；各模型/硬件的 Docker 命令见文档 https://localai.io/docs/overview/。
- 挂载自定义 GGUF 量化模型：

```bash
docker run -p 8080:8080 -v $PWD/local_models:/local_models \
  -ti --rm localai/localai:v2.7.0-ffmpeg-core \
  --models-path /local_models --context-size 700 --threads 4
```

- 容器启动后 LocalAI 在 **端口 8080** 起 HTTP 服务器暴露 OpenAI 兼容端点——用 E.3.3 示例，端口 8080，模型名以 LocalAI 文档为准。

##### E.4.7 GPT4All（p430–432）

- 定位：**建在 llama.cpp 之上**的推理引擎，消费级硬件（CPU 与低端 GPU）跑 GGUF 量化模型；比 llamafile 更友好的图形界面，非技术用户可用。
- 安装包（Windows/macOS/Ubuntu Linux）：https://gpt4all.io；装好后见桌面客户端（图 E.9）——可下载模型、聊天，还能上传文档开箱即用做 RAG 问答。

> [!info] 建议复习原书图表：第 430 页 - 图 E.9
> GPT4All 桌面应用主界面；核心结论是**GPT4All 把「下载模型 + 聊天 + LocalDocs 文档问答」全部封装进一个 GUI，零代码即可本地体验 RAG**。

**五大组件（显性与隐性）**：

| 组件 | 说明 |
|---|---|
| 后端推理引擎 | 基于 llama.cpp，支持 GGUF 量化模型（**通常 8 GB 以下**），架构含 Falcon、Llama、MPT、GPT-J、Mistral |
| 语言绑定 | C++、Python、Go、Node.js 等高层 API |
| 本地 Web 服务器 | OpenAI 兼容 REST 端点的 chat completions |
| 桌面 GUI | 下拉选模型，或从 GPT4All 主页 Model Explorer / [[HuggingFace]] 添加 |
| **LocalDocs 插件（可选）** | 导入数据/非结构化文本文件并与内容对话——用 SBERT + 内嵌向量数据库实现本地 [[RAG]] 架构，**零代码**基础问答 |

**服务器模式**：GPT4All > Settings 启用 web server，**端口 4891**；OpenAI 兼容端点直接用 E.3.3 示例（端口 4891，模型名查 GPT4All 文档）。

**Python 绑定**：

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

- 实例化时若本地无该 GGUF 文件会自动下载；Python API 也支持流式响应。

**LangChain 集成（Listing E.4，p432）**——包装原生 GPT4All Python 绑定、实现 [[Runnable]] 等标准 LangChain 接口，可搭 [[LCEL]] 链。前置：先用 venv 建专用环境、`pip install gpt4all`，并在 GPT4All 应用中 Models > + Add Model 下载 `.gguf` 模型：

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_community.llms import GPT4All

# 定义 prompt 模板
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful AI assistant."),
    ("user", "{input}")
])
# 指定模型路径
model_path = ('./models/mistral-7b-instruct-v0.1.Q4_0.gguf')
llm = GPT4All(model=model_path)
# prompt 与模型串成链
chain = prompt | llm
# 生成响应
response = chain.invoke(
   {"input": "How many Greek temples are there in Paestum?"})
print(response)
```

##### E.4.8 Comparing local inference engines（p432–433）

> [!info] 建议复习原书图表：第 433 页 - 表 E.3
> 各引擎「后端 / 安装器 / 操作系统 / OpenAI REST API 兼容 / 原生绑定 / 桌面 UI」总表；核心结论是**除 Ollama 用专有 API（11434 端口）外其余引擎全部 OpenAI 兼容，且只有 GPT4All 与 LM Studio 同时提供桌面 GUI + Python 绑定**。数值照抄：

| 推理引擎 | 后端 | 安装器 | 支持系统 | OpenAI REST API 兼容 | 原生绑定 | 桌面 UI |
|---|---|---|---|---|---|---|
| llama.cpp | llama.cpp | 否（须源码构建） | macOS、Linux、Windows | 是 | Python、Java、C#、Go、Scala、Rust、JavaScript、Node.js | 否 |
| Ollama | llama.cpp | 是 | macOS、Linux、Windows | 是 | Python、JavaScript | 否 |
| vLLM | vLLM | 是（pip） | Linux | 是 | Python | 否 |
| llamafile | llama.cpp | 是 | macOS、Linux、Windows | 是 | N/A | 否 |
| LocalAI | llama.cpp 和 vLLM | Docker 镜像 | 任何能跑 Docker 的硬件 | 是 | N/A | 否 |
| GPT4All | llama.cpp | 是 | macOS、Linux（Ubuntu）、Windows | 是 | Python | 是 |
| LM Studio | llama.cpp | 是 | macOS、Linux（Ubuntu）、Windows | 是 | Python | 是 |

> [!warning] 原书表格笔误
> 表 E.3 中 llama.cpp 的原生绑定列「Python, Java, C#, Go, **Scala, Rust, Scala**, JavaScript, Node.js」——**Scala 重复出现两次**，原书如此（且该列比 E.4.1 正文的绑定列表更长，两处口径不一）。
> 另注：表 E.3 标 Ollama 为「OpenAI REST API 兼容：是」，与 E.4.2 原文明示的「Ollama REST API 端点是专有的、不兼容 OpenAI 规范」相矛盾——原书两处表述不一致，以正文警告为准。

##### E.4.9 Choosing a local inference engine（p433）

选型路径（原书建议）：

| 你的情况 | 推荐 |
|---|---|
| 新手入门 | **llamafile**（最简单，轻量模型实验） |
| 熟悉后想下载/配置/测试更多模型 | **Ollama** |
| 偏好图形界面 | **LM Studio 或 GPT4All** |
| 生产级方案 | **vLLM** |
| 要对托管 LLM 的每个细节最大控制 | **llama.cpp**（定制最强，但要求对托管过程理解最深） |

> [!note] 收尾结论
> 推理引擎不是本地服务的唯一途径——下一节（E.5）用 Hugging Face Transformers 库直接做推理。

---

#### E.5 Inference via the Hugging Face Transformers library（p434）

- 动机：要**完全控制模型架构并修改它**时，直接用 [[HuggingFace]] Transformers 跑预训练模型；该库不止用于实验与配置，也用于微调并把改进分享回社区。底层基于 [[JAX]] / [[PyTorch]] / [[TensorFlow]] 深度学习框架——可一个框架训练、另一个框架推理。

##### E.5.1 Hugging Face Transformers library（p434）

- 安装前置：先 venv 建虚拟环境，并装好至少一个后端（**Flax（JAX）、PyTorch 或 TensorFlow**——按硬件不同安装方式各异，原书不展开）；然后 PyPI 安装：

```bash
pip install transformers
```

- PyTorch 后端跑量化 4 位模型的推理示例（Listing E.5，改编自 Hugging Face 文档）：

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "mistralai/Mixtral-8x7B-Instruct-v0.1"   # 指定模型 ID
tokenizer = AutoTokenizer.from_pretrained(model_id)  # 加载 tokenizer
model = AutoModelForCausalLM.from_pretrained(model_id, load_in_4bit=True)
text = "Hello my name is"                            # 定义输入并分词
inputs = tokenizer(text, return_tensors="pt").to(0)
outputs = model.generate(**inputs, max_new_tokens=20)  # 生成输出
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

> [!warning] 原书正文与代码不一致
> p434 正文说该示例跑「**Mistral Instruct 的 4 位量化版本**」，但代码 `model_id` 实际是 **Mixtral-8x7B-Instruct-v0.1**（MoE 模型）——正文与代码对不上，原书如此。

- 关键差异：用 Transformers 必须**显式处理 tokenization**（`AutoTokenizer` → `model.generate` → `tokenizer.decode` 三段手工串接）。灵活性大，但要求对 transformer 架构理解更深——适合高级用例、研究与实验。

##### E.5.2 LangChain's Hugging Face pipeline（p434–435）

LangChain 包装了 Transformers 的 pipeline 以便接入 [[LangChain]] 应用（Listing E.6）：

```python
from langchain_community.llms.huggingface_pipeline import HuggingFacePipeline
from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline
from langchain.prompts import PromptTemplate

model_id = "mistralai/Mixtral-8x7B-Instruct-v0.1"   # 定义模型 ID
tokenizer = AutoTokenizer.from_pretrained(model_id)  # 加载 tokenizer 与模型
model = AutoModelForCausalLM.from_pretrained(model_id)
pipe = pipeline("text-generation",                   # 创建 HF pipeline
    model=model,
    tokenizer=tokenizer,
    max_new_tokens=50)
hf_pipeline = HuggingFacePipeline(pipeline=pipe)
prompt_template = """Question: {question}
Answer: Let's think step by step."""                 # 定义 prompt 模板
prompt = PromptTemplate.from_template(prompt_template)
llm_chain = prompt | hf                              # 串成 LangChain 链
question = "How many Greek temples are there in Paestum?"
print(llm_chain.invoke({"question": question}))     # 生成响应
```

> [!warning] 原书代码笔误
> Listing E.6 中变量名为 `hf_pipeline`，但组链一行写的是 `llm_chain = prompt | hf`——**`hf` 未定义，原书如此**，实际应写 `prompt | hf_pipeline`。

---

#### E.6 Building a local summarization engine（p435）

> [!tip] 本节定位
> 把第 4 章的研究摘要引擎从 OpenAI 公共端点**切到本地开源 LLM（如 Mistral）**做对照实验：复制 `ch04` 项目文件夹并改名 `apE`，两版并排跑，评估准确率与性能差异。注意：本地处理会**显著更慢**，但能直观体会硬件对推理速度的影响。

##### E.6.1 Choosing the inference engine（p435）

- 好上手的选择：GPT4All、LM Studio（适合只有基础 LLM 经验的用户）。
- **为最小化代码改动，不要用原生 Python 绑定（如 GPT4All 绑定）重写应用**，而是用两者都提供的 **OpenAI 兼容 REST API 端点**。
- GPT4All 与 LM Studio 都满足「易用 + OpenAI 兼容」两要求，选哪个纯属偏好；原书示例选 **LM Studio**。

##### E.6.2 Starting up the OpenAI-compatible server（p436）

1. 若未装 LM Studio，先按 E.4.5 安装；
2. 打开 Server 菜单，选端口（如 **8080**）；
3. 启动服务器——此后 LM Studio 接受 OpenAI 兼容请求。

##### E.6.3 Modifying the original solution（p436–437）

请求走 OpenAI 兼容端点 → **只需改 `llm_models.py` 里的 `get_llm()`**。

原版（Listing E.7）：

```python
from langchain.llms.openai import OpenAI
openai_api_key = 'YOUR_OPENAI_API_KEY'
def get_llm():
    return OpenAI(openai_api_key=openai_api_key, model="gpt-4o-mini")
```

改为本地版（Listing E.8）：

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

可切换版本（Listing E.9，`is_llm_local` 开关）：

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

> [!warning] 原书代码口径不一致
> Listing E.7 用的是 `from langchain.llms.openai import OpenAI`（LangChain 类），而 Listing E.8/E.9 的 `OpenAI(base_url=..., api_key=..., model=...)` 签名是 **openai 官方库的构造函数**（对照 E.3.3 ②），与 E.7 的导入并不匹配；E.8/E.9 也未再显示 import——原书即如此呈现，照抄时需自行统一 import 与签名。

- 提示：有的引擎端口固定、模型命名各异，可能需要把代码进一步泛化为可配置。

##### E.6.4 Running the summarization engine through the local LLM（p437）

- 执行 `chain_try_5_1.py` 测试；LM Studio 服务器日志面板会显示请求处理的活动。
- 输出生成（可能较久）后，结果应与原 OpenAI 版摘要**基本一致**。

##### E.6.5 Comparison between OpenAI and local LLM（p437）

| 维度 | 结论 |
|---|---|
| **准确率 Accuracy** | 该用例（网页抓取 + 摘要）下**输出相近** |
| **性能 Performance** | 本地推理**更慢**，CPU 上尤甚；无 GPU 时处理时间可能显著更长 |

> [!note] 核心结论（全附录收束）
> **量化本地开源 LLM 足够用于开发阶段，但可能达不到生产要求**。上生产的路径：给 LM Studio 配 NVIDIA GPU 的硬件，或换更强的推理引擎 **[[vLLM]]**——支持非量化模型与高端 GPU，为高要求场景提供更好性能。

## Index（p439）

> [!note] 索引结构说明
> 原书索引（p439–447）为纯「词条 → 页码」对照表，按字母 A–Z 分组，每个词条下再挂子主题（如 `guardrails → rejecting nontravel-related questions 338–342`）。本笔记不逐条展开，仅抽样高频/关键术语。**注意：索引里的页码是纸质书印刷页码，比本笔记使用的 PDF 页码约小 28**（如索引标注 guardrails 337–345，对应本笔记 PDF p365–373）。查原书时请按此偏移换算。

关键术语抽样（词条 → 印刷页码）：

| 词条 | 印刷页码 | 对应主题 |
|---|---|---|
| agentic workflows | 103–107 | 第5章 LangGraph 工作流 |
| agents (building tool-based with LangGraph) | 268–271 | 第11章 工具型智能体 |
| AgentState | 289 | 第11章 状态定义 |
| BM25 | 229 | 检索后处理关键词 |
| ChromaDB | 133–136 | 第6章 向量库 |
| Claude / Cohere / DeepSeek / Falcon / Gemini / Gemma / Grok / Qwen | 361–364 | 附录 C 模型家族 |
| embedding (document summaries / hypothetical questions / child chunks) | 184–197 | 第8章 多向量表示 |
| granular chunk expansion | 197–201 | 第8章 粗细粒度检索 |
| GuardrailDecision / guardrails | 337–345 | 第14章 防护栏 |
| GGUF / GPTQ / bitsandbytes | 382 | 附录 E 量化格式 |
| GPT-5 Thinking / gpt-5-mini | 42, 275 | 模型选型与示例模型 |
| HyDE | 222–224 | 第9章 假设文档嵌入 |
| LangChain | 11–17 | 第1章 架构 |
| LangGraph (agent graph structure / checkpoints / ReAct agent) | 278, 329, 288–289 | 第5/11/14章 |
| LangSmith (enabling tracing / observing and debugging) | 289 | 第7/11章 |
| llama.cpp / llamafile / LM Studio / Ollama / vLLM / GPT4All | 386–404 | 附录 E 本地推理引擎 |
| MAP operation / MapReduce | 59–62 | 第3章 摘要链 |
| MarkdownHeaderTextSplitter | 178 | 第8章 按头切块 |
| MCP (Model Context Protocol) | 11, 309, 349 | 第13章（building 312–322、Inspector 317–318、Weather tool 322–325） |
| memory (short-term / long-term) | 328–337 | 第14章 |
| MultiQueryRetriever | 215, 258 | 第9章 |
| MultiVectorRetriever / ParentDocumentRetriever | 183–203 | 第8章 |
| multi-agent systems (accommodation booking / supervisor) | 293–300 | 第12章 |
| Ollama (interactive / server / LangChain integration) | 389–393 | 附录 E |
| RAG (improving accuracy / dense vs sparse) | 174–177, 129–131 | 第6/8章 |
| Rewrite-Retrieve-Read | 206–213 | 第9章 查询重写 |
| step-back question | 218–221 | 第9章 |
| semantic SQL queries | 244–248 | 第10章 |
| vector stores (creating / querying / vs. vector libraries) | 280, 131–135 | 第6/10/11章 |
| weather forecast tool / Weather MCP servers | 283–284, 314–322 | 第11/13章 |
| web research assistant (turning into AI agent) | 110–117 | 第5章 |

> [!tip] 复习用法
> 索引是全书最快的「术语 → 出处」入口：忘记某个概念在哪章时，先查这张表再跳对应章节，比翻目录快。

## 封底（Back Cover，p450）

> [!abstract] 封底要旨
> Roberto Infante，ISBN-13: 978-1-63343-654-1。封底定位语：本书教你设计**可靠的 LLM 系统**，聚焦在模型与 API 变化中保持稳定的概念、架构与设计模式——结构化提示词、模块化链、RAG 管道（摄取→切块→嵌入→检索→生成）。全篇配大量可运行代码（GitHub 仓库），并在 LangChain/LangGraph 之上层层搭出工具型智能体、多智能体与 MCP 集成。

## 相关笔记

同书异版说明：本笔记基于 **2026 正式出版终版**（450 页）整理；库中另有同书 **MEAP V08** 版笔记（527 页，页码体系不同）：
- [[AI/AI Agents and Applications MEAP V08 With LangChain, LangGraph, and MCP (Roberto Infante) (Z-Library)|AI Agents and Applications（MEAP V08 版笔记）]]——两版可对照复习，终版页码以本笔记为准。

主题关联：
- [[LangChain]] / [[LCEL]] / [[Runnable]]——第1/2/3章核心框架与对象模型
- [[LangGraph]] / [[StateGraph]] / [[条件边]] / [[Agentic工作流]]——第5/11/12章
- [[RAG]] / [[ChromaDB]] / [[文档分块]] / [[语义切块]] / [[多向量表示]] / [[Parent-Child检索]]——第6/8章
- [[查询重写]] / [[MultiQueryRetriever]] / [[Step-back]] / [[HyDE]] / [[Text-to-SQL]] / [[查询路由]] / [[检索后处理]]——第9/10章
- [[MCP]] / [[FastMCP]] / [[工具调用]] / [[ReAct]] / [[多智能体系统]] / [[Supervisor]]——第11/12/13章
- [[记忆]] / [[Guardrails]] / [[生产化]] / [[LangSmith]]——第14章
- [[Ollama]] / [[vLLM]] / [[llama.cpp]] / [[模型选型]] / [[本地部署]] / [[量化]] / [[GGUF]]——附录 C/E
- [[MapReduce]] / [[摘要]] / [[提示工程]] / [[思维链]] / [[少样本学习]]——第2/3章
- [[Agent]] / [[智能体]]——全书主线

## 全书复习检查清单

- [ ] 1. LLM 应用三层递进（应用引擎 → 聊天机器人 → [[Agent]]）各自缺什么、加什么？
- [ ] 2. LangChain 核心对象模型包含哪些组件？语言模型/提示模板/链/检索器/记忆之间如何组合？
- [ ] 3. 适配 LLM 的三条路线（提示工程 / [[RAG]] / [[微调]]）的成本、时效、适用场景对比？
- [ ] 4. 六种提示类型（分类/情感/摘要/创作/问答/推理）各自的 prompt 结构要点？
- [ ] 5. one-shot / two-shot / few-shot / 提供步骤 / [[思维链]] 各解决什么推理问题？回文数案例说明了什么？
- [ ] 6. 提示结构八要素是什么？XML 版本与 Markdown 版本差异？
- [ ] 7. 超上下文窗口文档摘要的 MapReduce 五步（chunk → split → map → reduce → combined chain）如何实现？
- [ ] 8. 跨文档摘要的「渐进式精炼」与 MapReduce 差在哪？何时选谁？
- [ ] 9. 研究摘要引擎的完整数据流（查询重写 → 搜索 → 抓取 → 摘要 → 报告）中每步的输入输出？
- [ ] 10. LangGraph 的 StateGraph/节点/边/条件边/循环如何把线性链升级为 agentic 工作流？
- [ ] 11. RAG 三阶段（indexing / retrieval / generation）各自的产物？向量库 vs 向量数据库的区别？
- [ ] 12. ChromaDB 摄取与查询的最小代码是什么？嵌入模型选择对检索质量的影响？
- [ ] 13. 问答机器人如何加对话记忆与后续问题处理？RunnableLambda 惰性取值解决什么问题？
- [ ] 14. LangSmith 追踪能看到哪些字段（token 用量、reasoning_tokens 等）？如何开启？
- [ ] 15. 四种切块策略（字符/递归字符/token/语义）的参数与适用对比表？
- [ ] 16. 多向量表示的四种形态（子块嵌入 / 文档摘要 / 假设性问题 / Parent-Child）各自机制与代价？
- [ ] 17. Rewrite-Retrieve-Read 与标准 RAG 的差异？自定义与标准 MultiQueryRetriever 的区别？
- [ ] 18. Step-back 问题与 HyDE 的原理与集成方式？
- [ ] 19. 语义 SQL 检索（pgvector）相比精确/LIKE 检索的收益在哪？
- [ ] 20. 查询路由器的实现模式（Literal 枚举 + 分派表）？RAG Fusion 与 RRF（k=60）公式？
- [ ] 21. 检索后处理器四类（相似度/关键词/时间加权/RAG fusion）各自的适用？
- [ ] 22. function calling 到 tool calling 的演进？工具如何注册进 LLM 并被执行？
- [ ] 23. 单工具 agent 到多工具 agent 需要改哪三处？system guidance 如何改善工具选择？
- [ ] 24. 预构建 LangGraph ReAct agent 相比手写省了什么？LangSmith 追踪如何开启？
- [ ] 25. 多智能体三种模式（router / handoff / Supervisor）的结构与选型？
- [ ] 26. MCP 解决 N×M 集成问题的架构原理？host/client/server 三角色分工？
- [ ] 27. 用 FastMCP 构建天气 server 的步骤？MCP Inspector 如何测试？stdio 与远程通信的取舍？
- [ ] 28. MCP 工具接入 agent 后为什么业务逻辑几乎不用改？
- [ ] 29. 短期记忆的 checkpointer/thread 机制？四步改造清单？状态回卷（get_state_history）怎么用？
- [ ] 30. Guardrails 两级（router 级拒答 / agent 级 pre_model_hook）防护的实现差异？
- [ ] 31. 生产化四维评估、HITL、后置防护、LangGraph Platform 部署各自的要点？
- [ ] 32. 附录 C 的模型选型九维度与六基准？开源 vs 闭源的决策因素？
- [ ] 33. 本地推理引擎六选项（Ollama/LM Studio/llama.cpp/llamafile/vLLM/GPT4All）的安装命令与适用场景？
- [ ] 34. 量化（GGUF/GPTQ/bitsandbytes）与显存需求如何估算？Llama-70B 需要多少 GB？
- [ ] 35. 本地摘要引擎 vs OpenAI 版的准确率/性能结论？什么时候必须上 GPU？
