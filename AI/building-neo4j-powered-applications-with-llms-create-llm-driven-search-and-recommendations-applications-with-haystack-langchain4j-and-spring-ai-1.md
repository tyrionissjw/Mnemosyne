---
title: "Building Neo4j-Powered Applications with LLMs: Create LLM-driven search and recommendations applications with Haystack, LangChain4j, and Spring AI"
source: "building-neo4j-powered-applications-with-llms-create-llm-driven-search-and-recommendations-applications-with-haystack-langchain4j-and-spring-ai-1.pdf"
author: "Ravindranatha Anthapu, Siddhant Agarwal"
tags:
  - AI
  - Neo4j
  - GraphRAG
  - 知识图谱
  - 复习笔记
date: 2026-10-14
type: review-note
pages: 417
status: 精读完成
rating: 核心必复习
source_chars: 454964
---

# Building Neo4j-Powered Applications with LLMs

> [!abstract] 全书主线
> 一本书回答一个核心问题：**怎么让 LLM 的回答"站得住脚"（grounded）**——答案是**把 Neo4j 知识图谱塞进 RAG 链路**，这就是 [[GraphRAG]]。
> 全书三段式推进：
> 1. **为什么要图**（第 1-3 章）：LLM 的幻觉与知识陈旧 → [[RAG]] 缓解 → 但纯向量 RAG 缺"结构"与"关系" → [[知识图谱]]（Neo4j 属性图）补齐多跳与可解释性。
> 2. **怎么建图 + 怎么搜**（第 4-6 章）：用 **Movies 数据集**从零建图（Cypher / 建模 / 索引 / APOC）→ 用 **[[Haystack]]** 接 OpenAI 嵌入做向量+关键字混合搜索 → 进阶图谱能力（多跳推理、上下文感知、性能与监控）。
> 3. **怎么推荐 + 怎么上云**（第 7-12 章）：**[[LangChain4j]] / [[Spring AI]]**（Java 双框架）构建推荐系统 → **H&M 数据集**建模 → **GDS 图算法**（[[PageRank]]、KNN、[[社区检测]]）→ 云平台选型 → **Google Cloud Run** 部署。
> 隐藏主线其实是 **[[嵌入|Embedding]]**：从 Ch5 的 OpenAI 嵌入，到 Ch9 的文章描述嵌入，再到 Ch10 的图嵌入与 KNN，嵌入始终是"让图可计算"的桥梁。

> [!tip] 复习建议
> 本书价值最高的三块：**Ch3 图建模方法论**（实体/关系/属性的取舍）、**Ch5+Ch6 Haystack × Neo4j 混合检索**、**Ch9+Ch10 Java 双框架的 GraphRAG 与 GDS 推荐**。
> 代码密集章节（Ch4/Ch5/Ch9/Ch10）务必把 Cypher 与依赖坐标抄一遍；理论章节（Ch3/Ch11）重点记取舍理由与对比表。

---

## 目录概览

| 章 | 标题（原书页码） | 一句话要点 |
|---|---|---|
| 1 | Introducing LLMs, RAGs, and Neo4j Knowledge Graphs（p26） | LLM 的坑（幻觉/无事实）→ RAG 与知识图谱是解药 |
| 2 | Demystifying RAG（p37） | RAG 全链路拆解 + 端到端 Python 实现（FAISS + T5） |
| 3 | Building a Foundational Understanding of Knowledge Graph（p74） | 图建模方法论：RDBMS → 图，实体/关系/属性取舍，GraphRAG |
| 4 | Building Your Neo4j Graph with Movies Dataset（p117） | Cypher 建模、LOAD CSV/批量导入、索引约束、高级 Cypher |
| 5 | Implementing Powerful Search with Neo4j and Haystack（p151） | 嵌入生成 → Neo4j 向量索引 → Haystack 混合检索 → Gradio 部署 |
| 6 | Exploring Advanced Knowledge Graph Capabilities（p180） | 多跳推理、上下文感知检索、规模化与监控 |
| 7 | Introducing the Neo4j Spring AI and LangChain4j Frameworks（p206） | 推荐系统演进 + Java 双框架定位 |
| 8 | Constructing a Recommendation Graph with the H&M Dataset（p220） | 时间维度建模、H&M 数据建模最佳实践 |
| 9 | Integrating LangChain4j and Spring AI with Neo4j（p238） | Java GraphRAG：嵌入生成、聊天 API、向量写入图 |
| 10 | Creating an Intelligent Recommendation System（p297） | GDS：PageRank / KNN / 社群检测 / 协同+内容混合 |
| 11 | Choosing the Right Cloud Platform for GenAI Application（p333） | GCP vs AWS vs Azure 能力对比、成本、安全合规 |
| 12 | Deploying Your Application on Google Cloud（p360） | Docker 化 + Cloud Run + Vertex AI/Firebase 部署 |
| 13 | Epilogue（p390） | 全书回顾与展望 |

---

## 卷前内容（Front Matter）

> [!info] 本节定位
> 原书 PDF 内嵌目录的卷前条目（Forewords → Stay tuned）此前在笔记中整块缺失，这里逐条补齐。
> 页码统一用**语料 `<<<PAGE n>>>` 的 PDF 页码**，与正文各章标题口径一致。
> 卷前部分的核心价值：**它交代了全书为什么只用 Movies 与 H&M 两个数据集、代码与数据库 dump 在哪、以及作者假定的读者基础是什么。**

### Forewords（p5–7）

两篇序不是客套话，它们分别代表 **Neo4j** 与 **deepset（Haystack）** 两方的视角，等于给全书做了双向背书。

| 序 | 作者 | 核心论点 |
|---|---|---|
| 一 | **Dr. Jim Webber**（Chief Scientist, Neo4j） | AI 长期处于"核冬天（nuclear winter）"，直到 ChatGPT 改变一切；眼下真正的问题不是"能不能做"，而是**可信赖性（dependability）**——除可用性与可靠性外，在 AI 世界里还必须包含**安全性、保密性与可信度（safety, security, trustworthiness）**。作者的价值正在于**帮开发者做出"可信赖"的 AI**。路线是：从**经典 RAG** 出发 → 进入 [[GraphRAG]]（Neo4j 知识图谱让基础模型产出可信结果）→ 用 **Haystack / LangChain4j / Spring AI** 等中间件快速构建并上云。最突出的优点是 **developer-first**：不空谈、不营销，只有务实建议与干脆的技术示例。 |
| 二 | **Dr. Julian Risch**（Team Lead, Open Source Engineering, deepset） | 他 2016 年做硕士论文时用 Neo4j 遍历论文—专利引用图，被图遍历的清晰与 Cypher 的优雅打动；2018 年 deepset 成立、Haystack 奠基。作为 Haystack 维护者，他强调本书**不是纸上谈兵**，而是把 **Neo4j 的图模型**与 **Haystack 的 pipeline 架构**结合起来的动手指南。引用 Sergey Bondarenco 的一句话：**"Haystack pipelines are also graphs."**——组件是节点、连接是边，可以有分支和循环。接上 Neo4j 后就能：**用 Cypher 过滤元数据**、**在一条查询里同时做向量检索与结构化检索**、**用结构化信息增强 LLM 的上下文窗口**。 |

### Contributors（p8–9）

**About the authors（p8）**

- **Ravindranatha Anthapu**：25 年以上经验，横跨 W3C 标准、操作系统设备驱动、C 语言编译器、移动端语音集成、现代 Web；现任 **Neo4j 首席顾问（principal consultant）**，帮大型企业在各领域用好图技术。
- **Siddhant Agarwal**：十年以上 DevRel 经验，现任 **Neo4j APAC 开发者关系负责人**，Google Developer Expert（GenAI），以 **"Local to Global"** 方法论著称；此前在 Google 管理旗舰开发者项目。个人站点 `https://meetsid.dev/`。

**About the reviewers（p9）**

| 审稿人 | 背景 |
|---|---|
| **Fernando Aguilar Islas** | Enterprise Knowledge 高级解决方案顾问，主导面向全球组织的 AI 与图方案落地；专长语义方案、LLM、图数据科学、知识图谱、ML；Penn State 应用统计硕士，Neo4j Professional + AWS SA Associate 认证 |
| **Manisha Mittal** | 近十年 ML 工程师（SAP、Visa），专注 GenAI RAG（embeddings / GraphRAG）、agentic 工作流与评测框架；栈含 Java、Python、SQL、Hive、Neo4j、React、Node.js、Airflow、Hadoop |
| **Mihir Arya** | UCLA 数学学士，Visa 高级软件工程师；团队做 agentic 用户应用与 GenAI 评测框架，并在内部推动"用知识图谱替代传统向量 RAG" |

### Acknowledgement（p10）

致谢内容只有一件事：**两个数据集的来源**——这也解释了全书为什么只用了 Movies 与 H&M 两个数据集。

- **grouplens 团队 + Kaggle 团队**：Movies 数据集（MovieLens 数据集的衍生品）。
  引文：F. Maxwell Harper and Joseph A. Konstan. 2015. *The MovieLens Datasets: History and Context*. ACM TiiS 5, 4: 19:1–19:19. `https://doi.org/10.1145/2827872`
- **H&M Group + Kaggle 团队**：H&M Personalized Fashion Recommendations 数据集。
  引文：Carlos García Ling, ElizabethHMGroup, FridaRim, inversion, Jaime Ferrando, Maggie, neuraloverflow, xlsrln. *H&M Personalized Fashion Recommendations*. 2022. Kaggle. `https://kaggle.com/competitions/h-and-m-personalized-fashion-recommendations`

### Join our communities on Discord and Reddit（p10）

Packt 为本书开的读者社区，用于提问和讨论 Generative AI / LLM：

- Discord：`https://packt.link/4Bbd9`
- Reddit：`https://packt.link/wcYOQ`

### Preface（p12–13）

前言给出全书的**写作动机与核心信念**：

- 我们正处在 GenAI 革命中——AI 不再只是后端组件，而是**副驾驶、内容创作者与决策者**；但大量 GenAI 应用仍受困于**幻觉（hallucinations）**、**缺乏上下文理解**与**推理过程不透明**。这正是本书的切入点。
- 核心信念：**知识图谱是连接 GenAI 能力与真实世界智能的那块缺失拼图**。把 LLM 的能力 + Neo4j 的结构化关联数据 + RAG 工作流结合起来，才能造出**不仅有智能，而且有依据（grounded）、有上下文、可解释**的系统。
- 写作缘起：作者过去几年一直在构建和展示**远超基础聊天机器人**的智能应用（AI 推荐引擎、Haystack / LangChain4j / Spring AI 与 Neo4j 的集成），深感缺少一本把 GenAI 概念与**生产级知识图谱架构**打通的实操指南。
- 目标读者群：**开发者、架构师与 AI 爱好者**；目标是设计**可解释、准确、可扩展**的搜索与推荐系统——不是孤立地学 LLM 或图，而是**端到端**地把二者合起来，横跨云平台、向量搜索、图推理。
- 学习路径：从基础概念 → **嵌入驱动的检索（embedding-powered retrieval）**、**图推理（graph reasoning）**、**云原生 GenAI 部署**（Google Cloud、AuraDB、开源工具）。

### Who this book is for（p14）

- 目标读者：**数据库开发者与数据科学家**——想学习并运用 **Neo4j 的知识图谱与向量检索能力**去构建智能搜索与推荐系统的人。
- 必备基础：**Python 与 Java 的实操能力（working knowledge）是必需的**。
- 加分项（come in handy）：熟悉 **Neo4j**、**Cypher 查询语言**以及**数据库基本概念**。

### What this book covers（p15–16）

原书逐章速览（共 13 章）：

| 章 | 标题 | 原书说明 |
|---|---|---|
| 1 | Introducing LLMs, RAGs, and Neo4j Knowledge Graphs | 介绍 LLM、RAG 的核心概念，以及 Neo4j 知识图谱如何通过**补充结构与上下文**提升 LLM 表现 |
| 2 | Demystifying RAG | 拆解 RAG 架构，讲它如何用外部知识增强 LLM；覆盖 **retriever、index、generator** 等关键组件并配真实示例 |
| 3 | Building a Foundational Understanding of Knowledge Graph for Intelligent Applications | 知识图谱基础、如何建模真实世界关系；突出 **Neo4j 属性图模型**及其在情境感知应用中的作用 |
| 4 | Building Your Neo4j Graph with the Movies Dataset | 用真实电影数据集构建 Neo4j 知识图谱：数据建模、Cypher、结构化数据导入，服务于基于图的搜索与推理 |
| 5 | Implementing Powerful Search Functionalities with Neo4j and Haystack | Neo4j × Haystack 实现**语义 + 关键词**搜索：嵌入生成、索引、向量检索取回结果 |
| 6 | Exploring Advanced Knowledge Graph Capabilities | **多跳推理**、**上下文感知搜索**、利用图结构挖更深的洞察；说明 Neo4j 如何超越基础关键词/向量检索 |
| 7 | Introducing the Neo4j Spring AI and LangChain4j Frameworks for Building Recommendation Systems | 介绍用 **Spring AI** 与 **LangChain4j** 配合 Neo4j 构建 LLM 应用 |
| 8 | Constructing a Recommendation Graph with the H&M Personalization Dataset | 承接前面的数据建模方法，把 **H&M 个性化数据集**载入图，构建更好的推荐系统 |
| 9 | Integrating LangChain4j and Spring AI with Neo4j | 分步构建 Spring AI / LangChain4j 应用，借助 **LLM chat API 与 GraphRAG** 增强图；含嵌入生成与把嵌入写回图用于机器学习 |
| 10 | Creating an Intelligent Recommendation System | 用 **Graph Data Science 算法**进一步增强知识图谱以改善推荐；讨论**为什么单靠向量检索不够**，以及 **KNN 相似度 + 社区检测**如何带来更好结果 |
| 11 | Choosing the Right Cloud Platform for GenAI Application | 对比主流云平台的**可扩展性、成本、AI/ML 能力**，指导选型 |
| 12 | Deploying Your Application on Google Cloud | 在 Google Cloud 上部署 GenAI 应用的分步指南：**Vertex AI、Cloud Functions、Firebase** |
| 13 | Epilogue | 回顾用 GenAI 与 Neo4j 构建智能应用的旅程，总结要点并展望 AI 生态的未来机会 |

### To get the most out of this book（p17）

- 知识准备：数据库基础认知、熟悉 **Neo4j 与 Cypher**、具备 **LLM 与 GenAI** 概念的实践理解；有 **Python 与 Java** 经验会更顺（Haystack 走 Python，LangChain4j / Spring AI 走 Java）。
- 账号准备：需要在 **Neo4j AuraDB**、**Google Cloud Platform（GCP）**、**OpenAI（或等价嵌入供应商）**上注册免费账号。
- 硬件：无特殊要求；建议**至少 8 GB 内存 + 联网**，以保证开发测试顺畅。

### Download the example code files and database dump（p17）

- 代码仓库：`https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs`
- Packt 全部代码包：`https://github.com/PacktPublishing`
- 数据库 dump（zip）：`https://packt-neo4j-powered-applications.s3.us-east-1.amazonaws.com/Building+Neo4j+Powered+Applications+with+LLMs+Database+Dump+files.zip`

> [!note] URL 断行说明
> 原书排版把上面第 1、第 3 条 URL 折行了，此处按原样拼接还原，未做任何改写。

### Download the color images（p18）

书中截图/示意图的彩色版 PDF：`https://packt.link/gbp/9781836206231`

### Conventions used（p18–19）

| 约定 | 含义 |
|---|---|
| `CodeInText` | 正文中的代码词、数据库表名、文件夹名、文件名、文件扩展名、路径名、dummy URL、用户输入、X（Twitter）句柄 |
| 代码块 | 独立成块排版；需要你注意的**特定行**会设为**粗体** |
| 命令行输入/输出 | 单独排版，如 `pip install numpy==1.26.4 neo4j transformers torch faiss-cpu datasets` |
| **Bold** | 新术语、重要词，或屏幕上看到的文字（菜单、对话框等） |
| 提示框 | "Warnings or important notes" 与 "Tips and tricks" 各自有专门的框样式 |

### Declaration（p19）

作者声明：使用了 **ChatGPT 等前沿 AI**，**唯一目的是提升本书的语言与清晰度**、保证阅读体验；**内容本身由作者撰写**，并由专业出版团队编辑。

### Get in touch（p19–20）

- 订阅 Packt 的 GenAI / LLM 周刊 **AI_Distilled**：`https://packt.link/Q5UyU`
- 一般反馈：`feedback@packtpub.com`（主题里带上书名）；提问：`questions@packtpub.com`
- 勘误：`http://www.packtpub.com/submit-errata` → 点 **Submit Errata** 填表
- 盗版举报：`copyright@packtpub.com`（附链接或站点名）
- 想成为作者：`http://authors.packtpub.com/`

### Share your thoughts（p21）

读完 *Building Neo4j-Powered Applications with LLMs* 后，Packt 邀请读者去该书的 **Amazon 评论页**留下评价。原书此处只给了一个跳转链接，**未印出 URL 文本**。

### Download a free PDF copy of this book（p22–23）

凭购买凭证可免费换取**无 DRM 的 PDF 版**（可搜索、可直接复制代码）：

1. 扫二维码或访问 `https://packt.link/free-ebook/9781836206231`
2. 提交购买凭证
3. PDF 与订阅福利直接发到邮箱

### Stay tuned（p24）

与 "Get in touch" 同款的订阅提示：订阅 **AI_Distilled** 周刊 `https://packt.link/Q5UyU`，跟进 Generative AI 与 LLM 的最新进展。

> [!note] 为什么目录里 "Stay tuned" 出现多次
> 原书内嵌目录中 "Stay tuned" 在 **Part 1–Part 4 与 Epilogue** 之后各出现一次（p24 等），内容都是同一条订阅提示，因此本笔记只在此处展开一次，其余位置不重复。

---

## Part 1：Introducing RAG and Knowledge Graphs for LLM Grounding（p24）

> [!abstract] Part 1 主线
> 前三章只做一件事：**论证"图 + RAG"为什么是 LLM 落地的最优解**。
> Ch1 提出问题（LLM 不可靠）→ Ch2 给出通用方案（[[RAG]]）→ Ch3 给出增强方案（[[知识图谱]] / GraphRAG）。

### 第 1 章 Introducing LLMs, RAGs, and Neo4j Knowledge Graphs（p26）

> [!tip] 本章定位
> 概念奠基章，无代码。必背两件事：**① LLM 的 4 个固有缺陷；② 知识图谱为 GenAI 提供的 4 项能力**。
> 图 1.1（p28）是 LLM 基本架构四层流；图 1.2（p35）是全书的"题眼"——Neo4j 知识图谱驱动的医疗 GenAI，后面所有章节都是它的工程展开。

本章主题（p27）：

1. Outlining the evolution of GenAI through the lens of LLMs
2. Understanding the importance of RAGs and knowledge graphs in LLMs
3. Introducing Neo4j knowledge graphs

#### 1.1 Outlining the evolution of GenAI through the lens of LLMs（p27）

**演进时间线**（原书叙述）：

| 阶段 | 特征 |
|---|---|
| 早期 | **规则系统**（rules-based systems） |
| 1990s | 演进为**机器学习算法** |
| 深度学习 + LLM 崛起 | **GenAI** 概念流行：系统能用已有内容训练后**生成新内容** |
| **2022 年末** | OpenAI 发布 **ChatGPT**，可以用人类方式理解语言并以自然语言交互——这是长久以来 GenAI 最好的代表 |
| 引爆大众关注的模型 | **GPT-3**（首批之一） |

**GenAI 的能力清单**（原书列举）：

- 以"像人一样交互"的方式**回答问题**
- 给文本描述 → **生成图像**
- 把图像**描述为文本**
- 用文本内容**生成视频**
- 增强创造力、加速研发、让复杂概念易于理解、提升个性化

> [!note] 核心判断
> 原书的立场是：**GenAI 爆发的根源是 LLM 的演进**，而不是应用层的花活。所以本书全程只聚焦 **LLM 及其在商业/工业场景的应用**，不发散到多模态工程。

#### 1.2 Introducing LLMs（p28）

**定义**：LLM 是一种为自然语言处理构建的机器学习模型，能**理解语言结构**并**基于训练生成该语言的内容**。

**GPT 系列参数量（原书表格数据，p28-29）**：

| 模型 | 参数量 | 备注 |
|---|---|---|
| GPT-1 | **1.17 亿**（117 million） | 第一个模型 |
| GPT-2 | **15 亿**（1.5 billion） | |
| GPT-3 | **1750 亿**（175 billion） | 首个发布的**通用目的**模型 |
| GPT-4 series | **170 万亿**（170 trillion） | OpenAI 发布的最新模型 |

> [!warning] 原文存疑点（必须记住，别当事实背）
> 1. **架构表述**：原书 p28 写 "At their core, LLMs are a type of **Recurrent Neural Network (RNN)** architecture"。这与现代 LLM 事实不符——**当代 LLM 的核心是 Transformer（自注意力），并非 RNN**。原书紧接着自己也说 "LLMs often leverage architectures such as **LSTM** or **transformers**"，两句并列存在术语混用。**复习时以 Transformer 为准，把 RNN/LSTM 理解为前 Transformer 时代的历史架构。**
> 2. **GPT-4 参数量**：原书称 170 万亿参数。OpenAI **从未公开 GPT-4 参数量**，业界普遍认为该数字属于传闻/推测（可能指 MoE 总参数或误传）。**笔记照录原书数值，但不要拿它去和别人争论。**

**LLM 基本架构（Figure 1.1，p28 — Flowchart explaining a basic LLM architecture）**，四层：

| 层 | 职责 |
|---|---|
| **Input layer** | 接收初始文本 prompt 或序列 |
| **Embedding layer** | 把输入序列中的词转成**数值向量**，捕获语义 |
| **Encoder** | 多层 RNN（如 LSTM）或 Transformer，处理嵌入词序列，**捕获上下文信息** |
| **Decoder** | 利用编码表示，**一次一个词**地生成输出序列 |

> [!info] 建议复习原书图表：第 28 页 - 图 1.1
> 一句话概括：**输入 → 嵌入 → 编码（理解）→ 解码（逐词生成）** 这一条单向流水线；
> 核心结论是 **Embedding 层是 LLM 与外部检索系统对接的接口**——正因为文本被表示成向量，第 5 章才能把 OpenAI 嵌入写进 Neo4j 做向量检索。

- 原书给出的 LLM 延伸阅读论文：https://arxiv.org/pdf/2307.06435
- BERT：https://github.com/google-research/bert

#### 1.3 Understanding GenAI's pitfalls and ethical concerns（p29）

**LLM 的四个"不懂"**（原书原话要点）：

| 缺陷 | 说明 |
|---|---|
| **不懂语言本身** | 它只是**基于训练文本识别模式**来生成新文本 |
| **不懂事实** | 不理解事实 |
| **不懂情绪** | 不理解 emotions |
| **不懂伦理** | 不理解 ethics |
| 本质 | **只是在预测下一个 token 并生成文本** |

**真实后果案例**：

- 有人用 LLM **生成法律简报**，模型**编造了不存在的判例**并据其撰写简报——技术上"答了所问"，但**法律上错误**。
- 用 LLM 生成**攻击性图片/视频**并传播到互联网；由于**AI 生成内容难以识别**，很容易骗到人。
- 相当多的例子表明 **LLM 会凭空捏造事实**（幻觉）。

**应对思路（原书给出两条）**：

1. **重新训练模型**（retraining）
2. **增加独立的 checks and balances**，确保这类内容不被用作输出

> [!note] 关键考点
> 先要能**识别出**有害/不准确的内容，才能去治理。这正是 [[RAG]] 与知识图谱的立论基础：**把答案锚定到可验证的外部来源上**，而不是让模型自由发挥。
> 微软负责任 AI 教程（原书引用）：https://learn.microsoft.com/en-us/training/modules/responsible-ai-studio/

#### 1.4 Understanding the importance of RAGs and knowledge graphs in LLMs（p30）

**两条路线的取舍**：

| 路线 | 做法 | 评价 |
|---|---|---|
| **微调（fine-tuning）** | 用额外信息训练已有模型 | 能得到高质量响应，但**复杂且耗时** |
| **[[RAG]]** | **在向 LLM 提问时，额外提供信息** | 把知识库集成进生成过程，LLM 利用检索到的额外信息**调整响应以匹配** → **grounding（接地）** |

**RAG 可用的知识源分类**（原书三类，默写级）：

| 类别 | 例子 |
|---|---|
| **公开结构化数据集** | PubMed 等科学数据库、Wikipedia 等百科资源 |
| **企业知识库** | 公司内部文档、产品目录、合规内容（**严格的隐私与安全要求**） |
| **领域特定来源** | 法律判例记录、医疗指南、面向特定行业的技术手册 |

**RAG 相对"静态训练知识"的四个收益**：

- **事实准确性**（factually accurate）
- **上下文对齐**（contextually aligned with the task）
- **数据新鲜度**（data freshness）——可实时检索最新信息
- **特异性与专业性**（specificity）

> [!question] 自测
> 为什么"微调"不能替代 RAG 来解决知识陈旧问题？
> → 微调把知识**烧进权重**，更新需要重新训练；RAG 的知识在**外部库**，更新只需改库。**二者正交，可叠加。**

#### 1.5 The role of knowledge graphs in LLMs（p32）

**知识图谱的定性**：为 LLM 生成**有创造性且上下文丰富**的内容提供**结构化、互连的基础**，通过把 AI 结果 grounding 在**复杂、多层次的数据理解**上，使信息检索更 relevant 和 insightful。

> [!warning] 易错点：知识图谱不能是静态的
> 原书强调：**知识图谱不能是只在一个固定维度上表示数据的静态实体**。真正的威力在于**动态与多维**——能通过实时数据馈送捕获**时间（temporal）、空间（spatial）或上下文（contextual）**信息。
> 这句话是第 8 章"把时间作为维度建模"H&M 数据的理论伏笔。

**知识图谱对 GenAI 必不可少的四个理由**（必背）：

| 理由 | 要点 | 例子 |
|---|---|---|
| **增强的上下文理解** | 让 GenAI **基于关系**而非孤立事实检索信息 | 医疗：把**症状-疾病-治疗**链接起来，给出更准确的诊断洞察 |
| **高效的数据检索** | 支持**多跳推理（multi-hop reasoning）**，跨越多个分离度抽取洞察 | 金融：揭示**客户-交易-市场趋势**之间隐藏的关系 |
| **向量嵌入的集成** | 向量嵌入捕获**语义相似性**，知识图谱提供**上下文** | 二者结合 = **准确性 + 相关性的强力混合** |
| **现实世界影响力** | 大厂已在用 | 电商：综合**评论、购买历史、产品特征**提供上下文丰富的商品推荐 |

> [!note] 记忆锚点：图 vs 向量的分工
> **向量 = 语义相似（"像不像"）**；**图 = 结构关系（"有没有关联、怎么关联"）**。
> GraphRAG 的全部价值 = 把这两种信号**同时**喂给 LLM。这一句贯穿 Ch5–Ch10。

#### 1.6 Introducing Neo4j knowledge graphs（p33）

- 知识图谱是**动态的**，随数据与关系随时间的演进而持续演进。
- **Neo4j** 是擅长以图存储数据的数据库。

**原书的商店类比（理解 Neo4j 灵活性的关键比喻）**：

> 商店里大多数商品按固定分组摆放并留在那些组里。但**促销商品会被放到店门口**——这种**灵活的思维方式**应当被知识图谱实现所采纳。
> **当数据的语义演进时，知识图谱应当能捕获这种变化。**

**Neo4j 支撑这种灵活性的两个机制**：

| 机制 | 作用 |
|---|---|
| **多标签（multiple labels for nodes）** | 可以在节点上**加一个额外标签**来持久化我们对数据的新理解 |
| **可选 schema（optional schema approach）** | 不强求先定义完整模式，演进成本低 |
| （补充）**特定关系** | 用一条**更具体的关系**在两节点间提供更多相关上下文 |

> [!tip] 复习建议
> "多标签 + 可选 schema" 是 Neo4j 相对 RDBMS 的核心工程优势，也是第 3 章"图建模演化"和第 8 章"H&M 建模"反复用到的抓手。记住：**想加语义，加标签或加关系，而不是改表结构。**

#### 1.7 Using Neo4j knowledge graphs with LLMs（p34）

**场景**：一个集成了 Neo4j 知识图谱的 LLM 聊天机器人，用于回答**医疗查询**。

**数据流水线**（Figure 1.2 的文字化描述）：

1. **非结构化文本**（医学研究论文、临床试验）→ 用 **Ollama / OpenAI / Hugging Face** 的模型做**基于嵌入的处理**
2. → **命名实体识别（NER）**，抽取关键实体如**症状（symptoms）**、**治疗（treatments）**
3. → 集成进 **Neo4j 知识图谱**：
   - **文档** `MENTIONS` **症状** 与 **治疗**
   - **患者** `SHOWS_SYMPTOM` **症状**
   - **症状** 链接到**潜在治疗**
4. → 支撑**多跳推理**

> [!info] 建议复习原书图表：第 35 页 - 图 1.2（Neo4j knowledge graph driven Gen-AI for healthcare）
> 一句话概括：**文档、患者、症状、治疗**四类节点通过 mention / shows / treats 关系连成一张图，非结构化文本经嵌入 + NER 汇入；
> 核心结论是 **"多跳"才是图检索的杀手锏**——一次查询要跨越"文档→症状→患者→历史症状"四条边，这是纯向量检索做不到的。

**范例复杂查询**：

> Which patients are showing symptoms similar to flu and also showed symptoms of COVID-19 in the past?
> （哪些患者表现出类似流感的症状，且过去曾出现过 COVID-19 症状？）

**该查询在图上走的多跳路径**（原书列出的 4 步顺序，必背）：

1. 从研究文档中**检索与流感相关的症状**
2. **识别当前表现出这些症状的患者**
3. **交叉比对**患者过去的 **COVID-19 症状记录**
4. **返回同时满足两个条件的患者**，并附上**支撑文档来源**

> [!note] 核心考点
> 第 4 步"**附上支撑文档来源**"是 [[GraphRAG]] 可解释性的来源——**图上每一条路径都能回溯到原始文档**，所以答案可审计。这是本书反复强调的 "trustworthy" 落地方式。

#### 1.8 Summary（p36）

- 本章讨论了 **GenAI 在 LLM 语境下的演进**，以及 **RAG 与知识图谱如何作为这一转型的关键使能者**，通过提供**结构与上下文**来提升 LLM 的**准确性与推理能力**。
- 下一章深入 [[RAG]]：一种通过把响应 grounding 在**检索到的、已验证的信息**上来显著提升 GenAI 准确性的技术。

### 第 2 章 Demystifying RAG（p37）

> [!abstract] 本章主线
> 把 [[RAG]] 从概念拆成**可运行的 Python 代码**：幻觉成因 → 缓解手段 → RAG 论文本源 → 六步 RAG 流 → 三类检索技术（向量 / BM25 / 段落）→ 端到端实战（GitHub issues 数据集）。
> 本章**不用 Neo4j**，是纯"朴素 RAG"基线；第 5-6 章用 [[Haystack]] + Neo4j 替换这里的 FAISS 检索器。

**Technical requirements（p37）**：

- Python **3.6+**，深度学习基础概念
- Hugging Face **Transformers** 库（https://huggingface.co/docs/transformers/en/index）
- Git（可选，用于 clone 随书仓库）
- 本章代码仓库：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/tree/main/ch2

**依赖安装命令（原样保留，p38-39）**：

| 库 | 用途 | 安装命令 |
|---|---|---|
| **Transformers** | 模型相关功能 | `pip install transformers` |
| **PyTorch** | 计算后端 | 见 https://pytorch.org/get-started/locally/ |
| **scikit-learn** | 相似度计算 | `pip install scikit-learn` |
| **NumPy** | 数值运算 | `pip install numpy` |
| **SentencePiece** | 某些模型的文本分词 | `pip install sentencepiece` |
| **rank_bm25** | 实现 **BM25** 关键词检索算法 | `pip install rank_bm25` |
| **datasets** | HF 数据集加载/处理/变换，支持大规模数据集且**内存占用极小** | `pip install datasets` |
| **pandas** | 表格数据操作，把数据集转成 DataFrame 预处理 | `pip install pandas` |
| **faiss-cpu** | **稠密向量的高效相似度搜索与聚类**，本例用于构建 inference 时抓取相关段落的 retriever | `pip install faiss-cpu` |
| **Accelerate** | HF 的库，简化分布式训练/推理，跨 CPU/GPU/多节点优化硬件利用 | `pip install accelerate` |

> [!note] 原书前置说明（p39）
> 本章所有小节只给**相关代码片段**，完整代码在 GitHub 仓库 `.../tree/main/ch2`。

#### 2.1 Understanding the power of RAG（p40）

**RAG 的起源**：由 **Meta 研究者于 2020 年**提出（https://arxiv.org/abs/2005.11401v4），作为一个让 GenAI 模型**利用不属于模型训练数据的外部数据**来增强输出的框架。

> [!note] 术语出处（p44，必背）
> **retrieval-augmented generation（RAG）**一词由 **Facebook AI Research（FAIR）** 研究者在论文
> *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*（https://arxiv.org/abs/2005.11401，**2020 年 5 月提交**）中首次提出。
> 论文把 RAG 提出为一种**混合架构**：**神经检索器（neural retriever） + seq2seq 生成器**。

##### 2.1.1 幻觉的真实案例：Levidow, Levidow & Oberman（p40）

纽约律所 **Levidow, Levidow & Oberman** 在对哥伦比亚航空 **Avianca** 的诉讼中，提交了一份包含 **ChatGPT 生成的虚假引注**的法律简报，**被罚款数千美元**，声誉损失可能更大。
原文出处：https://news.sky.com/story/lawyers-fined-after-citing-bogus-cases-from-chatgpt-research-12908318

##### 2.1.2 LLM 幻觉的五个成因（p40-41）

| 成因 | 说明 |
|---|---|
| **对训练数据过拟合** | 训练中 LLM 可能过拟合到训练数据的**统计模式**，导致模型**优先复现模式**而非生成事实准确的内容 |
| **缺乏因果推理** | LLM 擅长识别词之间的**统计关系**，但难理解**因果关系** → 输出语法正确但事实不合理 |
| **温度配置** | **temperature** 是 **0 到 1 之间**的数字，控制文本生成的随机性。**温度越高，创造力越强，但偏离预期响应、产生幻觉的可能性也越高** |
| **信息缺失** | 生成准确响应所需信息不在训练数据中 → 模型生成**听起来合理但错误**的答案 |
| **训练数据有缺陷/有偏见** | 训练数据含偏见或不准确 → 模型延续这些问题 |

> [!warning] 易错点：temperature 的取值范围
> 原书写的是 "a number between **0 and 1**"。实践中很多推理框架允许 temperature > 1（如 0-2），**但原书的 0-1 表述要照记**。考点是**单调关系：温度↑ → 随机性↑ → 幻觉↑**。

##### 2.1.3 三种缓解手段及其局限（p41-43）

| 手段 | 做法 | 原书例子 |
|---|---|---|
| **提示工程（prompt engineering）** | 精心构造并迭代优化给 LLM 的指令/查询 | 宽泛提问 `Tell me about Neo4j` → 可能冗长跑题；改成 `List five key benefits of Neo4j for knowledge graphs` → **指定了期望输出**，模型聚焦在简洁相关的列表上 |
| **上下文学习 / few-shot prompting** | 在 prompt 中**放入示例**引导 LLM 产出准确、任务特定的响应 | 要求做产品对比时，在 prompt 里给几个结构良好的对比示例，模型**模仿该模式** |
| **微调（fine-tuning）** | 在预训练 LLM 上用**特定数据集**继续训练 | 流行的微调方法 **RLHF（基于人类反馈的强化学习）**：人类评估者给输出打分，用这些分数调整模型行为 |

**RLHF 的完整例子（原书 p42-43，逐句保留）**：

```
初始提问：
What are the benefits of using XYZ software?

初始响应（过于笼统）：
XYZ software improves productivity, enhances collaboration, and reduces costs.

人类反馈：
Too generic; lacks specifics about XYZ software.

经人类反馈微调后的响应：
XYZ software offers real-time data synchronization, customizable workflows,
and advanced security features, making it ideal for enterprise resource planning.
```

- **RLHF 为什么对减少幻觉特别有价值**：它强调**从人类精心整理的反馈中学习**。
- 参考：https://cloud.google.com/discover/what-is-prompt-engineering

> [!note] 核心考点：三种手段共同的短板（p43）
> 原书明确指出：这些方法在**一个关键领域仍然不足**——**让组织能够用自己的领域知识，快速构建准确、有上下文、可解释的 GenAI 应用**。
> 解决方案是 **grounding（接地）**：把模型的响应**绑定到现实世界的事实或数据**上。这正是 [[RAG]] 的定义。

##### 2.1.4 RAG 的额外收益：降低模型规模（p44-45）

> RAG 流水线有潜力**在保持准确性的同时减小模型规模**。与其把所有知识嵌入模型参数（需要大量资源），RAG 让模型**动态检索信息**，保持**轻量与可扩展**。

> [!info] 建议复习原书图表：第 44 页 - 图 2.1（RAG architecture，FAIR 原论文）
> 一句话概括：**neural retriever 从外部知识库抓取相关文档 → 这些文档作为 context 交给 seq2seq generator → 产出 grounding 在事实数据上的输出**；
> 核心结论是 RAG 通过**减少对模型内部知识的依赖**，显著提升 **open-domain QA 与对话系统**这类知识密集型任务的**事实准确性**。

#### 2.2 Deconstructing the RAG flow（p45）

##### 2.2.1 无 RAG 的普通 LLM 应用流（p45，图 2.2）

**Figure 2.2 — The basic flow of information in a chat application with an LLM**

| 步骤 | 说明 |
|---|---|
| 1 | **User sends a prompt**：用户向 LLM chat API 发送 prompt（问题、指令或任何信息/内容生成请求） |
| 2 | **LLM API processes the prompt**：chat API 接收并转发给 LLM。LLM 是在海量文本上训练的 AI 模型，能就广泛的 prompt 生成类人文本 |
| 3 | **LLM generates a response**：LLM 处理 prompt 并形成响应，回传给 chat API，再发给用户 |

> [!note] 关键观察
> 从该流可以看出：**LLM 独自负责提供答案，中间没有任何其他过程**。这是**不带 RAG** 时最常见的请求-响应流。

##### 2.2.2 带 RAG 的流（p47，图 2.3，六步，必背）

**Figure 2.3 — The flow of information in a chat application with the RAG model**

关键差异：**在实际 LLM 服务调用之前，有一个中间数据源**为 LLM 请求提供上下文。

| 步骤 | 组件 | 说明 |
|---|---|---|
| 1 | **User sends prompt** | 用户通过聊天界面发送 prompt/问题 |
| 2 | **RAG model processes prompt** | chat API 收到后转给 RAG 模型。RAG 模型有两个主组件协同：**retriever**（步骤 3）+ **encoder-decoder**（步骤 4） |
| 3 | **Retriever** | 在知识库中搜索——可以是**非结构化文档、段落**，或**结构化数据如表或知识图谱**。职责是定位回答用户 prompt 所需的**最相关信息** |
| 4 | **Encoder-decoder / augmented generation** | encoder 部分处理 prompt **连同检索到的信息**（结构化或非结构化），形成**综合表示**；decoder 用该表示生成**准确、上下文丰富、贴合用户 prompt** 的响应 |
| 5 | **Chat API delivers response** | 返回响应 |
| 6 | **Integration and fine-tuning** | 把 retriever 与 LLM 调用组合成完整 RAG 流 |

##### 2.2.3 Retriever 代码实现（p48-50）

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch2/dpr.py

```python
# 1. 定义要存入 document store 的文档（演示用的预定义句子）
documents = [
    "The IPL 2024 was a thrilling season with unexpected results.",
    .....
    "Dense Passage Retrieval (') is a state-of-the-art technique for information retrieval."
]

# 2. 为每个文档生成嵌入并存入 content store
def encode_documents(documents):
    inputs = tokenizer(
        documents, return_tensors='pt',
        padding=True, truncation=True)
    with torch.no_grad():
        outputs = model(**inputs)
    return outputs.pooler_output.numpy()

document_embeddings = encode_documents(documents)

# 3. 基于查询检索内容：生成查询嵌入 → 用向量搜索取相关结果
def retrieve_documents(query, num_results=3):
    inputs = tokenizer(query, return_tensors='pt',
        padding=True, truncation=True)
    with torch.no_grad():
        query_embedding = model(**inputs).pooler_output.numpy()
    similarity_scores = cosine_similarity(
        query_embedding, document_embeddings).flatten()
    top_indices = similarity_scores.argsort()[-num_results:][::-1]
    top_docs = [
        (documents[i], similarity_scores[i])
        for i in top_indices]
    return top_docs
```

**样例输入/输出（p50）**：

```
Query: What is Dense Passage Retrieval?

Top Results:
Score: 0.7777, Document: Dense Passage Retrieval (') is a state-of-the-art
technique for information retrieval.
...
```

> [!note] 原书 Note（p50）
> Retriever 实现可能相当复杂，可能涉及 **BM25、TF-IDF** 等高效搜索算法，或 **Dense Passage Retrieval** 这类神经检索器。详见 https://github.com/facebookresearch/。
> **注意原文档字符串里出现了 `(')` 这样的奇怪字符，是 PDF 抽取造成的 `DPR` 缩写被误抽，原文如此。**

##### 2.2.4 Augmented generation 代码实现（p51-54）

```python
# 1. 定义 LLM：使用 Hugging Face 的 T5
tokenizer = T5Tokenizer.from_pretrained('t5-small', legacy=False)
model = T5ForConditionalGeneration.from_pretrained('t5-small')

# 2. 定义查询与文档（演示用硬编码值）
query = "What are the benefits of solar energy?"
retrieved_passages = """
Solar energy is a renewable resource and reduces electricity bills.
......
"""

# 3. 用 LLM API 演示 RAG
def generate_response(query, retrieved_passages):
    input_text = f"Answer this question based on the provided context: {query} Context: {retrieved_passages}"
    inputs = tokenizer(input_text, return_tensors='pt',
        padding=True,
        truncation=True, max_length=512
    ).to(device)
    with torch.no_grad():
        outputs = model.generate(
            **inputs,
            max_length=300,   # Allow longer responses
            num_beams=3,      # Use beam search for better results
            early_stopping=True
        )
    return tokenizer.decode(outputs[0], skip_special_tokens=True)
```

**样例输出（p54）**：

```
Query: What are the benefits of solar energy?
Generated Response: it is environmentally friendly and helps combat climate change
```

> [!tip] Beam search 是什么（原书 Note，p52-53，必背）
> **Beam search decoding** 是一种在文本生成时寻找**最可能 token 序列**的搜索算法。
> 与 **greedy decoding（每步选最可能的 token）** 不同，beam search **同时维护多条候选序列（称为 beams）并一起探索**。
> 这提高了找到高质量结果的概率，因为**避免过早锁定次优选择**。
> 参考：https://huggingface.co/blog/constrained-beam-search
> 本章用的参数：`num_beams=3`、`early_stopping=True`、`max_length=300`。

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch2/augmented_generation.py

##### 2.2.5 完整 RAG 流串联（p54-55）

```python
def rag_pipeline(query):
    retrieved_docs = retrieve_documents(query)
    response = generate_response(query, retrieved_docs)
    return response

query = "How does climate change affect biodiversity?"
generated_text = rag_pipeline(query)
print("Final Generated Text:", generated_text)
```

> [!note] 核心结论
> 整个流程极其简单：**用 retriever 检索文档 → 把「输入查询 + 检索到的文档」一起传给 LLM API 调用**。后面所有章节（Haystack / LangChain4j / Spring AI）做的只是把这个 `rag_pipeline` **工业化**。

#### 2.3 Retrieving external information for your RAG（p55）

**三类检索技术总览**（p55，原书分类）：

| 类别 | 代表 | 核心思想 |
|---|---|---|
| **Vector similarity search** | DPR（Dense Passage Retrieval） | 文本/查询转成[[嵌入]]，比较向量嵌入取最接近的匹配；**相关相似的文本会有相似的嵌入** |
| **Keyword matching** | **BM25** | 识别**包含用户 prompt 中关键词**的文档；简单高效，但**易受噪声影响、会漏掉含同义词的相关文档** |
| **Passage retrieval** | retriever + **reader** | 不检索整篇文档，而是聚焦文档中**直接回答用户查询的具体段落**，抽取更精确 |

##### Understanding retrieval techniques and strategies（p55）

**原书定调（p55，必背）**：RAG 模型的成功**取决于它能否从庞大的外部知识库中检索到相关信息**（"hinges on its ability to retrieve relevant information from a vast external knowledge base"）；这些检索方法是**从大数据集中获取相关信息的必需手段**。原书把它们**粗略分成三类：向量相似度搜索、关键词匹配、段落检索**。

**一句话总纲**：三类技术不是三个平行开关，而是**三种把"用户 query"和"语料"放进同一个可比较空间的不同策略**。差别只在三件事：**怎么表示、怎么打分、返回多细的粒度**。

| 维度 | Vector similarity search | Keyword matching | Passage retrieval |
|---|---|---|---|
| 代表实现 | **DPR**（双塔：`question_encoder` / `context_encoder`） | **BM25**（`BM25Okapi`） | retriever + **reader** |
| 表示 | 高维稠密向量（`pooler_output`） | 离散的词（`[doc.split() for doc in corpus]`） | **先复用向量表示召回，再上 reader 精排** |
| 打分 | **点积** `torch.matmul(query_embeddings, doc_embeddings.T)` | 概率打分函数（**词频 + 文档长度**） | 两阶段：retriever 相似度 + reader 的 **relevance logits** |
| 返回粒度 | 整篇文档 | 整篇文档 | **文档内的一段 passage** |
| 样例脚本 | `ch2/vector_similarity_search.py` | `ch2/keyword_matching.py` | `ch2/passage_retrieval.py` |

> [!note] 三者并不完全并列：passage retrieval 是"向量检索的下游"
> 原书白纸黑字写着其**初始流程与向量搜索非常相似**（"The initial flow of this approach is very similar to the vector search approach. We get the ranked documents using the approach shown in vector search and then extract relevant passages"）。正确心智模型是：
> **向量召回候选文档 → reader 在词级 / span 级重新打分 → 抽出唯一一段最能回答 query 的 passage**

**为什么需要 reader 这个第二段（p62，易考点）**：即便某段 passage 的 retriever 分数偏低，reader 仍可能把它排到第一，因为 reader 看的是**词级与 span 级的交互**，比点积精细得多。

- retriever：`score = q · d`（点积），只衡量语义距离
- reader：把原始 **`logits`** 经 `softmax` 转成概率，衡量的是**"这段 passage 真的包含答案"的可能性**

```python
# reader 侧关键点（原书 p61 代码片段）
with torch.no_grad():
    outputs = reader(**inputs)
max_score_index = torch.argmax(outputs.relevance_logits)
most_relevant_passage = passages[max_score_index]
```

> [!warning] 易错点：三种技术的**分数量纲互不相容**，绝不能跨技术比较
> 对同一个 query（`What are the benefits of solar energy?`）跑出来的样子：
>
> | 技术 | 样例分数 | 量纲 |
> |---|---|---|
> | DPR **点积** | `80.8264` / `57.9905` | **未归一化，无上界**，量级能到上百 |
> | **BM25** | `0.6049` / `0.0000` | 概率型打分，无关文档直接掉到 0 |
> | 余弦相似度（第 5 章 Neo4j 向量索引） | `0.98` / `0.96` / `0.94` | **已归一化**，值域固定 |
>
> 所以**不能用同一个绝对阈值同时过滤三条路线的结果**；要做 [[混合搜索]] 就必须**先统一归一化再融合**。

> [!tip] 记忆锚点
> 背下 `ch2/` 下这三个脚本名就等于记住了三分法：`vector_similarity_search.py` / `keyword_matching.py` / `passage_retrieval.py`。

**原书收束句（p65-66）**：通过探索各种检索技术**以及它们与生成模型的集成方式**，我们就看清了 RAG 架构是怎么**借助外部知识产生准确且有信息量的回答**的；下一步（2.4）不再用本节这些硬编码句子，而是走**端到端的真实数据源**。

##### 2.3.1 Vector similarity search（p55）

**四步流程 + 代码**：

```python
# 1. 构建输入查询的嵌入
query_inputs = question_tokenizer(query, return_tensors="pt")
with torch.no_grad():
    query_embeddings = question_encoder(
        **query_inputs
    ).pooler_output

# 2. 构建文档的嵌入
for doc in documents:
    doc_inputs = context_tokenizer(doc, return_tensors="pt")
    with torch.no_grad():
        doc_embeddings.append(
            context_encoder(**doc_inputs).pooler_output)
doc_embeddings = torch.cat(doc_embeddings)

# 3. 用点积计算找相似文档
scores = torch.matmul(query_embeddings, doc_embeddings.T).squeeze()

# 4. 按相关性分数排序并返回
ranked_docs = sorted(
    zip(documents, scores), key=lambda x: x[1], reverse=True)
```

**样例输出（p57）**（注意这里的分数是**点积**，量级在几十，不是余弦相似度）：

```
Query: What are the benefits of solar energy?

Document: Solar energy is a renewable source of power., Score: 80.8264
....
Document: Graph databases like Neo4j are used to model complex relationships., Score: 52.8945
```

完整代码：`.../ch2/vector_similarity_search.py`

> [!warning] 易错点：相似度指标的混用
> 本章同时出现了**两种**打分：
> - `retrieve_documents()` 用 **cosine_similarity**（余弦，值域 [-1,1]，样例 0.7777）
> - 本例用 **dot product**（点积，样例 80.8264 / 52.8945）
> **点积分数没有归一化上界**，不能直接当"置信度"比较。这正是第 5-6 章引入**归一化 + 混合检索重排**的动因之一。

##### 2.3.2 Keyword matching（BM25，p58）

**BM25 定义**：一种**基于关键词的概率检索函数**，根据**查询词在每篇文档中的出现情况**给文档打分，**同时考虑词频（term frequency）和文档长度（document length）**。

```python
# 1. 用文档构建 BM25 语料
tokenized_corpus = [doc.split() for doc in corpus]
# Initialize BM25 with the tokenized corpus
bm25 = BM25Okapi(tokenized_corpus, k1=1.5, b=0.75)

# 2. 分词查询
tokenized_query = query.split()

# 3. 查询 BM25 语料，得到匹配文档分数
scores = bm25.get_scores(tokenized_query)

# 4. 排序返回
ranked_docs = sorted(zip(corpus, scores), key=lambda x: x[1],
    reverse=True)
```

**关键超参数（原书给出，必须记住）**：

- `k1 = 1.5` —— 词频饱和参数
- `b = 0.75` —— 文档长度归一化参数

**样例输出（p59）**：

```
Query: quick fox

Ranked Documents:
Document: The quick brown fox jumps over the lazy dog., Score: 0.6049
.....
Document: Artificial intelligence is transforming the world., Score: 0.0000
```

> [!info] BM25 vs 向量检索（原书 p59-60 的对比结论，必背）
> | 维度 | BM25 | 向量相似度搜索（如 DPR） |
> |---|---|---|
> | 表示 | 直接作用于**离散的词匹配** | 把查询与文档都表示为**高维稠密数值向量** |
> | 相似度度量 | 概率打分函数（词频 + 文档长度） | **点积**等数学函数 |
> | 优点 | **高效、可解释（interpretable）** | 能识别**概念相似性**，即使关键词完全不同 |
> | 缺点 | **无法识别同义词或上下文含义**，难处理语义关系 | 可解释性弱 |
> | 适用场景 | **效率与可解释性至关重要**的直接关键词匹配任务 | 需要**深度语义理解**的任务 |
>
> 核心结论：**两者互补**，这正是第 5 章 [[混合搜索]]（vector + fulltext）的理论依据。

完整代码：`.../ch2/keyword_matching.py`

##### 2.3.3 Passage retrieval（p60）

**思路**：先按向量搜索的方式得到 ranked documents，再用 **reader 模型**抽取最相关段落。

```python
# Extract passages for the reader
passages = [doc for doc, score in ranked_docs]

# Prepare inputs for the reader
inputs = reader_tokenizer(
    questions=query,
    titles=["Passage"] * len(passages),
    texts=passages,
    return_tensors="pt",
    padding=True,
    truncation=True
)
# Use the reader to extract the most relevant passage
with torch.no_grad():
    outputs = reader(**inputs)
# Extract the passage with the highest score
max_score_index = torch.argmax(outputs.relevance_logits)
most_relevant_passage = passages[max_score_index]
```

**样例输出（p61）**：

```
Query: What are the benefits of solar energy?

Ranked Documents:
Document: Solar energy is a renewable source of power., Score: 80.8264
.....
Document: It has low maintenance costs., Score: 57.9905

Most Relevant Passage: Solar panels help combat climate change and reduce carbon footprint.
```

**两阶段分工（原书核心论述，p61-63）**：

| 阶段 | 打分方式 | 粒度 |
|---|---|---|
| **Retriever** | 用**查询与段落嵌入的点积**算相似度分数 | 段落级嵌入 |
| **Reader** | 分析每个段落的**文本内容**，依据"该段落包含答案的似然"给出 **relevance score / logit（又称 confidence score）**；这个分数取自 reader 模型**原始输出（logits）**，考虑了查询与段落之间**词级与跨度级（span-level）**的交互 | **词级与跨度级** |

- Reader 的相关性分数可表达为对 passage 的 raw scores（logits）做 **softmax** 转成概率，强调最可能相关的段落。
  - softmax 文档：https://pytorch.org/docs/stable/generated/torch.nn.Softmax.html

> [!note] 核心考点：为什么 reader 能"翻盘"
> 原书 p62：**即使某个段落的 retriever 分数略低，reader 仍可能优先选择它**，因为 reader 在**词级和跨度级**评估相关性更精确，考虑了上下文细微差别。
> 两阶段合起来 → 系统能找出**既语义相似（retriever）又与查询意图上下文对齐（reader）**的段落。

> [!warning] 原文缺失（PDF 抽取公式丢失）
> 原书 p62-63 给出了 retriever 点积公式与 reader 的 softmax 公式，但**PDF 抽取时公式符号全部丢失**，语料中只剩 "Here,   is the query embedding,   is the passage embedding for the   passage, and   is the dimensionality of the embeddings." 这样的占位残句。
> **公式本体无法还原，此处标注原文缺失，不臆造。** 需要看公式请查原书第 62-63 页。

完整代码：`.../ch2/passage_retrieval.py`

##### 2.3.4 Integrating the retrieved information（p63）

与前面例子的**关键区别**：本方法**显式地把多个检索到的段落与查询整合**成**生成模型的单一输入**，让模型**综合（synthesize）**出一个统一、丰富的响应，而**不只是选择或排序段落**。

```python
def integrate_and_generate(query, retrieved_docs):
    # Combine query and retrieved documents into a single input
    input_text = f"Answer this question based on the following context: {query} Context: {' '.join(retrieved_docs)}"

    # Tokenize input for T5
    inputs = t5_tokenizer(input_text, return_tensors="pt",
        padding=True, truncation=True, max_length=512)

    # Generate a response
    with torch.no_grad():
        outputs = t5_model.generate(**inputs, max_length=100)

    # Decode and return the generated response
    return t5_tokenizer.decode(outputs[0], skip_special_tokens=True)
```

**生成机制（原书描述）**：`generate()` 函数把合并后的输入（查询 + 段落）通过 encoder 产出**上下文嵌入 ℎ**；decoder 基于概率**逐 token 生成**。beam search 通过**最大化跨 token 的整体概率**确保选出最可能的序列。

> [!note] 关键差异
> 前面的例子是**挑选/排序单个段落**；本例**显式把多个检索文档与查询合并成单一输入**，让 T5 **整体性地处理合并后的上下文**，产出融合多源信息的连贯响应。
> **对需要跨多个段落做综合或摘要的查询特别有效。**

完整代码：`.../ch2/integrate_and_generate.py`

#### 2.4 Building an end-to-end RAG flow（p66）

**数据集**：GitHub issues dataset（https://huggingface.co/datasets/lewtun/github-issues）。
目标：加载 **GitHub comments**，回答诸如 "how we can load data offline" 的问题。

**九步完整流程（p66-71，逐步保留）**：

```python
# 1. Preparing the data
# Load the GitHub issues dataset
issues_dataset = load_dataset("lewtun/github-issues", split="train")

# Filter out pull requests and keep only issues with comments
issues_dataset = issues_dataset.filter(
    lambda x: not x["is_pull_request"] and len(x["comments"]) > 0)

# 2. Select the relevant columns
# Define columns to keep
columns_to_keep = ["title", "body", "html_url", "comments"]
columns_to_remove = set(issues_dataset.column_names) - \
                    set(columns_to_keep)
# Remove unnecessary columns
issues_dataset = issues_dataset.remove_columns(columns_to_remove)

# 3. Convert the dataset into a pandas DataFrame
# Set format to pandas and convert the dataset
issues_dataset.set_format("pandas")
df = issues_dataset[:]

# 4. Explode comments, convert them back into a dataset, and process
# Explode comments into separate rows
comments_df = df.explode("comments", ignore_index=True)
# Convert the DataFrame back to a Dataset
comments_dataset = Dataset.from_pandas(comments_df)

# Compute the length of each comment
comments_dataset = comments_dataset.map(
    lambda x: {"comment_length": len(x["comments"].split())},
    num_proc=1)
# Filter out short comments
comments_dataset = comments_dataset.filter(
    lambda x: x["comment_length"] > 15)

# 5. Concatenate text for embeddings
# Function to concatenate text fields
def concatenate_text(examples):
    return {
       "text": examples["title"] + " \n " +
               examples["body"] + " \n " +
               examples["comments"]
    }
# Apply the function to create a text field
comments_dataset = comments_dataset.map(concatenate_text,
    num_proc=1)

# 6. Load model and tokenizer
# Load pre-trained model and tokenizer
model_ckpt = "sentence-transformers/all-MiniLM-L6-v2"
tokenizer = AutoTokenizer.from_pretrained(model_ckpt)
model = AutoModel.from_pretrained(model_ckpt).to("cpu")

# 7. Define the embedding function
# Function to get embeddings for a list of texts
def get_embeddings(text_list):
    encoded_input = tokenizer(text_list, padding=True,
        truncation=True, return_tensors="pt").to("cpu")
    with torch.no_grad():
        model_output = model(**encoded_input)
    return cls_pooling(model_output).numpy()

# 8. Compute embeddings
# Compute embeddings for the dataset
comments_dataset = comments_dataset.map(
    lambda batch: {"embeddings": [get_embeddings([text])[0]
        for text in batch["text"]]},
    batched=True,
    batch_size=100,
    num_proc=1
)

# 9. Perform semantic search
# Define a query
question = "How can I load a dataset offline?"
# Compute the embedding for the query
query_embedding = get_embeddings([question]).reshape(1, -1)
# Find the nearest examples
embeddings = np.vstack(comments_dataset["embeddings"])
similarities = cosine_similarity(
    query_embedding, embeddings
).flatten()
# Display the results
top_indices = np.argsort(similarities)[::-1][:5]
for idx in top_indices:
    result = comments_dataset[int(idx)]  # Convert NumPy integer to native Python integer
    print(f"COMMENT: {result['comments']}")
    print(f"SCORE: {similarities[idx]}")
    print(f"TITLE: {result['title']}")
    print(f"URL: {result['html_url']}")
    print("=" * 50)
```

**关键参数与实现细节（默写级）**：

| 项 | 取值 / 说明 |
|---|---|
| 嵌入模型 | **`sentence-transformers/all-MiniLM-L6-v2`** |
| 池化方式 | **`cls_pooling`**（取 `[CLS]` 位置的输出，而非 mean pooling） |
| 设备 | `.to("cpu")` |
| 嵌入计算批次 | `batched=True, batch_size=100, num_proc=1` |
| 短评论过滤阈值 | `comment_length > 15`（按空格分词后的词数） |
| 保留列 | `title`, `body`, `html_url`, `comments` |
| 文档文本拼接 | `title + " \n " + body + " \n " + comments` |
| Top-K | `5` |
| 相似度 | `cosine_similarity`，`np.argsort(...)[::-1][:5]` 降序取前 5 |

**样例输出（p71-72）**（硬编码问题为 `How can I load a dataset offline?.`）：

```
COMMENT: Yes currently you need an internet connection because the lib tries to
check for the etag of the dataset script ...
SCORE: 0.9054292969045314
TITLE: Downloaded datasets are not usable offline
URL: https://github.com/huggingface/datasets/issues/761
==================================================
COMMENT: Requiring online connection is a deal breaker in some cases ...
SCORE: 0.9052456782359709
TITLE: Discussion using datasets in offline mode
URL: https://github.com/huggingface/datasets/issues/824
==================================================
```

> [!note] 可解释性的雏形
> 注意输出里带了 **`URL`（html_url）**——这就是最简单的 **出处溯源**。第 1 章说的"附上支撑文档来源"，在工程上就是**把源 URL 一起塞进检索结果**。

- 本例代码改编自 Hugging Face NLP 课程：https://huggingface.co/learn/nlp-course/chapter5/6?fw=tf
- 完整文件与运行说明：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch2/full_rag_pipeline.py

> [!question] 自测
> 1. 为什么第 4 步要 `explode("comments")` 并过滤 `comment_length > 15`？
>    → 检索单元粒度：**一条评论一个向量**；过滤太短的评论避免嵌入无意义噪声。
> 2. 本章的向量检索用 `np.argsort` 全排序取 Top-5，而 faiss-cpu 被列进依赖却没在代码里出现——为什么？
>    → 原书把 faiss-cpu 描述为"用于构建 retriever"，但**本章给出的示例代码实际用的是 numpy 暴力余弦**。这是原书的一处**未尽其用**（依赖装了没用上），大规模场景应改用 FAISS 的 ANN 索引。

#### 2.5 Summary（p72）

- 本章深入 RAG 模型的世界：先理解 RAG 的**核心原理**及其与传统生成式 AI 模型的区别。
- 接着拆解 RAG 架构，通过详细代码示例解构其组件：**encoder、retriever、decoder**。
- 然后探索 RAG 如何利用信息检索的力量，借助外部知识源提升生成文本质量。
- 用 Transformers 和 Hugging Face 等流行库构建了一个简单的 RAG 模型。
- **下一章（Ch3）**：图数据建模，以及如何用 [[Neo4j]] 创建[[知识图谱]]。

### 第 3 章 Building a Foundational Understanding of Knowledge Graph for Intelligent Applications（p74）

> [!abstract] 本章主线（全书最有价值的一章）
> 回答三个问题：**① 为什么要图，而不是 RDBMS？② 同一个数据可以有几种图模型，怎么选？③ 图怎么接进 RAG（[[GraphRAG]]）？**
> 方法论的核心一句话：**图模型由"你怎么消费数据"决定，而不是由"数据长什么样"决定。**
> 全章用同一个"人-租住地址"的小例子，做了 **RDBMS / 基础图模型 / 进阶（消费驱动）图模型** 三套建模，并用 **PROFILE 的 db hits 与内存** 实测对比。

本章主题（p74-75）：

1. Understanding the importance of graph data modeling
2. Combining the power of RAG and Neo4j knowledge graphs with [[GraphRAG]]
3. Enhancing knowledge graph

#### 3.0 Technical requirements（p75）

| 工具 | 说明 / 链接 |
|---|---|
| **Neo4j database** | **Neo4j Desktop**（本地）https://neo4j.com/download/ 或 **Neo4j Aura**（云）https://neo4j.com/product/neo4j-graph-database/ |
| **AuraDB** | 全托管的图数据库服务，面向构建智能应用的开发者；**支持灵活 schema、关系的原生存储、高效的 [[Cypher]] 查询**；**提供免费层（free tier）** https://neo4j.com/product/auradb/ |
| **AuraDS** | 全托管的 **Neo4j Graph Data Science** 实例，用于构建数据科学应用 https://neo4j.com/docs/aura/graph-analytics/ |
| **DB Browser for SQLite** | 便于查询 SQLite 数据库 https://sqlitebrowser.org/ |
| **Cypher** | Neo4j 查询语言。学习资源 **GraphAcademy** https://graphacademy.neo4j.com/ ；推荐书 *Graph Data Processing with Cypher* |
| **Python** | **3.8 或更高** https://www.python.org/downloads/ |
| **Neo4j Python Driver** | `pip install neo4j-driver` |
| **代码仓库** | https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs （**ch3** 目录） |

创建 Neo4j 数据库的两个官方教程（原书 Note，p86-87）：

- Desktop：https://neo4j.com/docs/desktop-manual/current/operations/create-dbms/
- 云端 Aura（有免费选项）：https://neo4j.com/docs/aura/auradb/getting-started/create-database/

#### 3.1 Understanding the importance of graph data modeling（p76）

##### 3.1.1 为什么要"忘掉 ER 图"（p76-78）

- 长期以来我们被教导用 **ER 图（Entity-Relationship diagrams）** 思考 RDBMS 存储。这种方式在**技术受限、存储成本很高**的年代是好的。
- 随着技术演进、硬件变便宜，**新的建模方式成为可能**；图非常适合利用这一点。
- **图迫使我们从不同视角看数据**，取决于我们要解决什么问题。

> [!info] 建议复习原书图表：第 78 页 - 图 3.1（Neural plasticity prism goggles experiment）
> 一句话概括：**神经可塑性棱镜护目镜实验**——戴上棱镜护目镜做简单任务，大脑需要一段时间适应视觉偏移才能做对；摘下后又要一段时间才能恢复原状；
> 核心结论（原书的类比意图）：**数据建模的学习与"忘却"同样需要时间**——必须先"unlearn"ER 图的习惯，才能建出好的图模型。
> 实验资料：https://sfa.cems.umn.edu/neural-plasticity-prism-goggle-experiment

##### 3.1.2 图书馆/书店类比：消费方式驱动布局（p79）

> 图书馆里书**按类别和作者姓氏**摆放——这类似于我们**用索引找数据**。
> 但图书馆入口处可能有**新书区、热门书区**——这是为了让人**快速找到**这些书。
> **想在 RDBMS 里建模这些方面很困难**，但 Neo4j 的图数据库方法**通过利用多标签（multiple labels）可以很容易做到**。

**原书的关键工程结论（p79-80，必背）**：

| 对比项 | RDBMS / 其他技术 | Neo4j |
|---|---|---|
| 数据模型刚性 | **rigid（刚性）** | **optional flexible schema（可选灵活 schema）** |
| 初期模型不最优的后果 | **影响巨大**，改模型很耗时 | 可以**增量调优，无需从头再来** |
| 拆表/合表的代价 | **数据迁移可能相当繁重** | 用加标签/加关系规避 |

> [!note] 核心考点
> 我们的**初始建模方法可能不完全正确，但要持续调整数据模型**直到得到一个可接受的模型。这是 Neo4j 的核心工程优势——**允许"先跑起来再优化"**。

##### 3.1.3 示例数据与待答问题（p79-80）

**待建模数据**：

- 一个 **Person**，含：`firstName`、`lastName`
- 该人住过的 **5 处租住地址（rentals）**，每处含：`Address line 1`、`City`、`State`、`zipCode`、`fromTime`、`tillTime`

**要用这份数据回答的三个问题**（整个 3.1 节的主线）：

1. **What is the latest address the person named John Doe is living at?**（最新地址）
2. **What is the first address the person named John Doe lived at?**（第一个地址）
3. **What is the third address the person named John Doe lived at?**（第三个地址）

#### 3.2 RDBMS data modeling（p80）

**ER 图（Figure 3.2，p80）**：**三张表**。

| 表 | 内容 |
|---|---|
| `Person` | 人的详细信息 |
| `Address` | 地址详细信息 |
| `Person_Address` | **租赁详情 + 指向 Person 与 Address 的外键引用**（join table） |

> [!note] 为什么需要 join table
> 原书明确：用 `Person_Address` 这张连接表来表示租赁详情，是为了**避免重复 Person 或 Address 实体**的数据。

**建表 SQL（原样保留，p81-82）**：

```sql
-- Person Table definition
CREATE TABLE IF NOT EXISTS person (
    id INTEGER PRIMARY KEY,
    name varchar(100) NOT NULL,
    gender varchar(20) ,
    UNIQUE(id)
) ;
-- Address table definition
CREATE TABLE IF NOT EXISTS address (
    id INTEGER PRIMARY KEY,
   line1 varchar(100) NOT NULL,
    city varchar(20) NOT NULL,
    state varchar(20) NOT NULL,
    zip varchar(20) NOT NULL,
    UNIQUE(id)
) ;
-- Person Address table definition
CREATE TABLE IF NOT EXISTS person_address (
    person_id INTEGER NOT NULL,
    address_id INTEGER NOT NULL,
    start varchar(20) NOT NULL,
    end varchar(20) ,
    FOREIGN KEY (person_id) REFERENCES person (id)
        ON DELETE CASCADE ON UPDATE NO ACTION,
    FOREIGN KEY (address_id) REFERENCES address (id)
        ON DELETE CASCADE ON UPDATE NO ACTION
) ;
```

**插入数据 SQL（原样保留，p82-83）**：

```sql
-- Insert Person Record
INSERT INTO person (id, name, gender) values (1, 'John Doe', 'Male') ;
-- Insert Address Records
INSERT INTO address (id, line1, city, state, zip) values (1, '1 first ln', 'Edison', 'NJ', '11111') ;
INSERT INTO address (id, line1, city, state, zip) values (2, '13 second ln', 'Edison', 'NJ', '11111') ;
INSERT INTO address (id, line1, city, state, zip) values (3, '13 third ln', 'Edison', 'NJ', '11111') ;
INSERT INTO address (id, line1, city, state, zip) values (4, '1 fourth ln', 'Edison', 'NJ', '11111') ;
INSERT INTO address (id, line1, city, state, zip) values (5, '5 other ln', 'Edison', 'NJ', '11111') ;
-- Insert Person Address (Rental) Records
INSERT INTO person_address (person_id, address_id, start, end) values (1,1,'2001-01-01', '2003-12-31') ;
INSERT INTO person_address (person_id, address_id, start, end) values (1,2,'2004-01-01', '2008-12-31') ;
INSERT INTO person_address (person_id, address_id, start, end) values (1,3,'2009-01-01', '2015-12-31') ;
INSERT INTO person_address (person_id, address_id, start, end) values (1,4,'2016-01-01', '2020-12-31') ;
INSERT INTO person_address (person_id, address_id, start, end) values (1,5,'2021-01-01', null) ;
```

SQLite 建库教程：https://datacarpentry.org/sql-socialsci/02-db-browser.html

> [!info] 建议复习原书图表：第 84 页 - 图 3.3（Data stored in an RDBMS）
> 一句话概括：三张表加载后的行数据快照；
> 核心结论：**"当前地址"在 RDBMS 中只能靠 `end is null` 这一个约定来表达**——业务语义被藏在列值里，没有结构承载。

##### 3.2.1 Query 1 – Get the latest address（p84）

```sql
SELECT line1, city, state, zip from
person p, person_address pa, address a
WHERE p.name = 'John Doe'
    and pa.person_id = p.id
    and pa.address_id = a.id
    and pa.end is null
```

> [!warning] 易错点
> 我们从查询可见：**判定"最新地址"完全依赖 `end` 列的值为 null**。
> **"什么是最后一个地址"的业务逻辑是写在 SQL 查询里的**，不是写在数据模型里的。这是与后面进阶图模型的根本差别。

##### 3.2.2 Query 2 – Get the first address（p85）

```sql
SELECT line1, city, state, zip from
person p, person_address pa, address a
WHERE p.name = ' John Doe'
    and pa.person_id = p.id
    and pa.address_id = a.id
ORDER BY pa.start ASC
LIMIT 1
```

> [!warning] 原文笔误
> 上句中 `p.name = ' John Doe'` 在 `' John` 处多了一个**前导空格**（对比 Query 1 的 `'John Doe'`）。**PDF 原文如此**，照录不改动；实际运行时该空格会导致匹配失败（取决于数据库对 char 比较的处理）。

##### 3.2.3 Query 3 – Get the third address（p85）

```sql
SELECT line1, city, state, zip from
person p, person_address pa, address a
WHERE p.name = 'John Doe'
    and pa.person_id = p.id
    and pa.address_id = a.id
ORDER BY pa.start ASC
LIMIT 2, 1
```

> [!note] 核心考点：RDBMS 的通用模式
> Query 2 和 Query 3 都依赖 **Search-Sort-Filter（搜索-排序-过滤）** 模式。原书重复强调这一点，为的是和后面的图模型做对照：**图模型可以完全摆脱这个模式**。

#### 3.3 Graph data modeling: basic approach（p86）

**Figure 3.4 — Basic graph data model（p86）**

**建模口诀（原书原话，必背）**：

> 这符合我们平时用英语表达信息的方式：**Person lives at Address**
> 在这句话里，**名词表示为节点（nodes），动词表示为关系（relationship）**。

**与 ER 图的唯一差别**：RDBMS 里表示租赁的 **join table 被建模成了关系（relationship）**。

**性能收益（原书论述，p86，必背）**：

- 这种数据持久化方式的优势是**降低了索引查找成本（index lookup cost）**。
- **在 RDBMS 中，数据检索最大的成本就是 join table 的索引查找成本**。随着数据量增大，这个查找成本**持续上升**。
- 用关系替代 join table 可以**降低这个成本**。

**Schema（索引/约束）Cypher（原样保留，p87）**：

```cypher
CREATE CONSTRAINT person_id_idx FOR (n:Person) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT address_id_idx FOR (n:Address) REQUIRE n.id IS UNIQUE ;
CREATE INDEX person_name_idx FOR (n:Person) ON n.name ;
```

- 两个**唯一约束**确保不会有重复的 Person 和 Address 节点。
- 一个**索引**加速按 name 查找 person。

**加载数据 Cypher（原样保留，p87-88）**：

```cypher
CREATE (p:Person {id:1, name:'John Doe', gender:'Male'})
CREATE (a1:Address {id:1, line1:'1 first ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a2:Address {id:2, line1:'13 second ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a3:Address {id:3, line1:'13 third ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a4:Address {id:4, line1:'1 fourth ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a5:Address {id:5, line1:'5 other ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (p)-[:HAS_ADDRESS {start:'2001-01-01', end:'2003-12-31'}]->(a1)
CREATE (p)-[:HAS_ADDRESS {start:'2004-01-01', end:'2008-12-31'}]->(a2)
CREATE (p)-[:HAS_ADDRESS {start:'2009-01-01', end:'2015-12-31'}]->(a3)
CREATE (p)-[:HAS_ADDRESS {start:'2016-01-01', end:'2020-12-31'}]->(a4)
CREATE (p)-[:HAS_ADDRESS {start:'2021-01-01'}]->(a5)
```

> [!info] 建议复习原书图表：第 89 页 - 图 3.5（Person Rentals，basic approach）
> 一句话概括：一个 Person 节点扇出 **5 条 `HAS_ADDRESS` 关系**到 5 个 Address 节点，时间属性挂在关系上；
> 核心结论：**时间被建模成关系属性，因此"第几个/最新"这类语义必须靠查询时的排序与 null 判断来还原**。

##### 3.3.1 Query 1 – Get the latest address（p89）

```cypher
MATCH (p:Person {name:'John Doe'})-[r:HAS_ADDRESS]->(a)
WHERE r.end is null
RETURN a
```

- 比 SQL 简单得多。
- **但结果仍依赖我们如何"标记"最后一个地址——关系上没有 `end` 属性**。所以**判定"最后一个地址"的逻辑仍然是查询的一部分**，和 SQL 一样。
- 收益点：不再需要在 join table 上做 `pa.person_id = p.id` 和 `pa.address_id = a.id` 的索引查找。**仅仅避免这些索引就能带来更好的性能。**

##### 3.3.2 Query 2 – Get the first address（p90）

```cypher
MATCH (p:Person {name:'John Doe'})-[r:HAS_ADDRESS]->(a)
WITH r, a
ORDER BY r.start ASC
WITH r,a
RETURN a
LIMIT 1
```

##### 3.3.3 Query 3 – Get the third address（p90-91）

```cypher
MATCH (p:Person {name:'John Doe'})-[r:HAS_ADDRESS]->(a)
WITH r, a
ORDER BY r.start ASC
WITH r,a
RETURN a
SKIP 2
LIMIT 1
```

> [!note] 基础图模型的结论
> Query 2 / Query 3 **仍然依赖 search-sort-filter** 模式，"第几个地址"的逻辑**仍然编码在 Cypher 查询里**。
> 想要彻底摆脱它 → 需要**进阶（消费驱动）建模**。

#### 3.4 Graph data modeling: advanced approach（p91）

**Figure 3.6 — Representation of Person Rentals using graph data modeling, consumption approach**

**模型结构（原书描述，p91-92）**：

| 元素 | 说明 |
|---|---|
| 节点 | `Person`、`Address`、以及**（新增）`Rental`** |
| `(:Person)-[:FIRST]->(:Rental)` | Person 连到**第一个**租赁 |
| `(:Person)-[:LATEST]->(:Rental)` | Person 连到**最后一个**租赁 |
| `(:Rental)-[:NEXT]->(:Rental)` | 租赁之间串成**链表** |
| `(:Rental)-[:HAS_ADDRESS]->(:Address)` | 租赁指向地址 |

> [!warning] 别被"看起来像 ER 图"骗了
> 原书原话：**第一眼看上去它更接近 RDBMS 的 ER 图**（都有 Person、Address、Rental），**但相似之处到此为止**。
> 差别在于：`Rental` 在 ER 图里是 join table 的**行**，在图里是**一等公民节点**，并且被 `NEXT` 串成序列——**"顺序"这个语义被固化进了图结构**。

**Schema Cypher（p92）**：与基础模型**完全相同**（两个唯一约束 + 一个 name 索引）。

> [!note] 原书特意指出（p92）
> **我们没有给 Rental 节点添加任何索引或约束。** 这点很关键——进阶模型的性能提升**不靠加索引**，而是**靠结构**。

**加载数据 Cypher（原样保留，p92-93）**：

```cypher
CREATE (p:Person {id:1, name:'John Doe', gender:'Male'})
CREATE (a1:Address {id:1, line1:'1 first ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a2:Address {id:2, line1:'13 second ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a3:Address {id:3, line1:'13 third ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a4:Address {id:4, line1:'1 fourth ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (a5:Address {id:5, line1:'5 other ln', city:'Edison', state:'NJ', zip:'11111'})
CREATE (p)-[:FIRST]->(r1:Rental {start:'2001-01-01', end:'2003-12-31'})-[:HAS_ADDRESS]->(a1)
CREATE (r1)-[:NEXT]->(r2:Rental {start:'2004-01-01', end:'2008-12-31'})-[:HAS_ADDRESS]->(a2)
CREATE (r2)-[:NEXT]->(r3:Rental {start:'2009-01-01', end:'2015-12-31'})-[:HAS_ADDRESS]->(a3)
CREATE (r3)-[:NEXT]->(r4:Rental {start:'2016-01-01', end:'2020-12-31'})-[:HAS_ADDRESS]->(a4)
CREATE (r4)-[:NEXT]->(r5:Rental {start:'2021-01-01'})-[:HAS_ADDRESS]->(a5)
CREATE (p)-[:LATEST]->(r5)
```

> [!info] 建议复习原书图表：第 94 页 - 图 3.7（Person Rentals with a Rental sequence graph）
> 一句话概括：**Person 只连到第一个和最后一个 Rental**，中间的 Rental 用 `NEXT` 串成一条链，每个 Rental 再 `HAS_ADDRESS` 到地址；
> 核心结论：**"顺序"从"查询时的排序"变成了"图里的边"**——这是本图模型全部性能收益的来源。

##### 3.4.1 Query 1 – Get the latest address（p94-95）

```cypher
MATCH (p:Person {name:'John Doe'})-[:LATEST]->()-[:HAS_ADDRESS]->(a)
RETURN a
```

> [!note] 核心考点（原书原话，p95）
> 这个查询**与之前的图查询和 SQL 查询都非常不同**。之前的图模型里，Cypher 查询在"确定什么是最后一个地址"这一点上**和 SQL 查询类似**；
> 而这里，**查询看起来就像一句英语（Person's latest address）**。
> 代价：**我们用更多的存储**来以更精致的方式表示数据。值不值？→ 用 PROFILE 实测。

##### 3.4.2 Query 2 – Get the first address（p97）

```cypher
MATCH (p:Person {name:'John Doe'})-[:FIRST]->()-[:HAS_ADDRESS]->(a)
RETURN a
```

> [!note] 核心考点（原书原话，p97，必背）
> - 这个查询与上一个**几乎一模一样**，只是**遍历的关系不同**。
> - **我们不再使用 search-sort-filter 模式了**——这是该数据模型最大的优势。
> - 这也让我们**容易地把图当作一种结构来检索数据**。
> - 意味着：**"我们在找什么数据"的逻辑不再以"某些属性比较"的形式被编码进查询里**。

##### 3.4.3 Query 3 – Get the third address（p99）

```cypher
MATCH (p:Person {name:'John Doe'})-[:FIRST]->()-[:NEXT*2..2]->()-[:HAS_ADDRESS]->(a)
RETURN a
```

**可变长路径语法要点**：`[:NEXT*2..2]` 表示**恰好跳 2 跳**（从第 1 个 Rental 跳到第 3 个 Rental）。

> [!note] 原书解读（p99）
> 查询的写法是**遍历到第一个租赁，然后跳过下一个租赁，到达第三个租赁**。
> 这就是我们**通常看待数据的方式**，这样表达查询来检索数据**感觉很自然**。同样**没有依赖 search-sort-filter**。

##### 3.4.4 三种模型 PROFILE 实测对比（p97-101，必背表格）

| 查询 | 基础图模型 | 进阶（消费驱动）图模型 | 结论 |
|---|---|---|---|
| **Q1 latest address** | **18 db hits**，**312 bytes** 内存 | **12 db hits**，**312 bytes** 内存 | 新模型更优；**db hits 减少 6** |
| **Q2 first address** | **19 db hits**，**1,020 bytes** 内存 | **12 db hits**，**312 bytes** 内存 | 新模型大幅更优；**内存降到约 1/3** |
| **Q3 third address** | **19 db hits**，**1,028 bytes** 内存 | **16 db hits**，**336 bytes** 内存 | 新模型仍更优；**内存降到约 1/3** |

**原书对 Q1 的扩展性分析（p97，必背）**：

> 随着数据增长，**之前的图模型会花更多时间**执行操作，**db hits 会随着这个人拥有的关系数量线性增长**。
> **而当前数据模型下，它会保持相对恒定（relatively constant）。**

**原书对 Q2 的分析（p98-99）**：

> 初始图模型的查询执行计划**比当前模型更大、更复杂**。
> **排序（ordering）导致我们使用更多内存，并消耗更多 CPU 周期。**
> 随着 Person 连接到更多地址，**初始模型会占用更多内存和 db hits，性能会慢慢退化**；**当前模型性能保持相对恒定**。

**原书对 Q3 的分析（p101）**：当前模型的查询 profile **比前两个查询稍复杂一些**（因为要遍历可变长路径），但**仍然优于基础模型**。

> [!info] 建议复习原书图表：第 97 页 - 图 3.8 / 第 99 页 - 图 3.9 / 第 101 页 - 图 3.10
> 一句话概括：三张图分别是 Q1/Q2/Q3 在**基础图模型 vs 进阶图模型**下的 `PROFILE` 执行计划并排对比；
> 核心结论：**把"顺序"从属性排序改成 `FIRST`/`LATEST`/`NEXT` 边之后，查询的 db hits 与内存都下降，且复杂度从 O(关系数) 变成 O(1) 量级**。

> [!note] 原书 Note（p101，重要方法论）
> **Query profiling 是理解查询如何工作的最好方式。**
> 如果对查询性能不满意，**profiling 能帮我们理解想要改进或改变查询执行的哪些区域**以获得更好的性能。
> 文档：https://neo4j.com/docs/cypher-manual/current/planning-and-tuning/

##### 3.4.5 进阶模型的第二个优势：多视角（p102）

> 当前数据模型的另一个优势：如果我们想从**地址视角**追踪租赁如何运作，我们可以**再添加一条关系**，比如在同一地址的租赁之间加 `NEXT_RENTAL`。
> **这会给我们同一份数据的另一个视角。**
> **想在 RDBMS 或其他数据持久层里这样表示数据会很困难。**

> [!note] 全章结论（p101-102，必背）
> 1. **以更新的眼光审视数据模型的定义方式，会在执行相同操作的性能和成本上产生巨大影响。**
> 2. **Neo4j 凭借"持久化关系以避免 join 索引成本"的灵活性 + 可选 schema，更适合构建知识图谱。**
> 3. **一个好的图数据模型让 RAG 流中的 retriever 更有效——它让检索相关数据更快、更容易。**

#### 3.5 Combining the power of RAG and Neo4j knowledge graphs with GraphRAG（p102）

**立论（p102）**：

- 上一章我们看到 **retriever 是 RAG 流的心脏**。
- Retriever 利用各种 data stores 检索相关信息提供给 LLM。
- **data store 的能力极大决定了检索到的信息有多有用、多快、多有效**——**这正是图大显身手的地方**，GraphRAG 由此诞生。

**GraphRAG 延伸阅读（原书 Note，p102，全部保留）**：

| 资源 | 链接 |
|---|---|
| Microsoft Research 博客 | https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/ |
| GraphRAG 文档站 | https://microsoft.github.io/graphrag/ |
| 论文 *From Local to Global: A Graph RAG Approach to Query-Focused Summarization* | https://arxiv.org/abs/2404.16130 |
| Microsoft GraphRAG GitHub 项目 | https://github.com/microsoft/graphrag |

> [!note] Neo4j 为什么适合 GraphRAG（p103）
> **Neo4j 图数据库擅长把数据持久化为带节点和关系的属性图（property graph）**。
> 这使得**以直观的方式存储和检索数据**变得容易，并**很好地服务于 RAG retriever 的 data store 需求**。
> 该方案带来**更准确、具备上下文感知、更可靠的 AI 驱动应用**。

##### 3.5.1 GraphRAG: enhancing RAG models with Neo4j（p103）

**Figure 3.11 — Workflow of GraphRAG（p104）**：

> 用户的 prompt 经 **LLM API** 处理，**从 Neo4j 检索相关信息**，然后**与 prompt 组合**，再发送给 LLM API。
> LLM API **同时使用 prompt 和来自 Neo4j 知识图谱的相关信息**生成响应，为用户提供**准确且上下文丰富**的结果。

> [!info] 建议复习原书图表：第 104 页 - 图 3.11（Workflow of GraphRAG）
> 一句话概括：**User Prompt → LLM API（查询理解/Cypher 生成）→ Neo4j 检索 → 与 prompt 合并 → 再调 LLM API → 响应**；
> 核心结论：**图检索插在"用户提问"和"最终生成"之间**，Neo4j 提供 domain context，从而**提升相关性（relevance with more domain context）**。

> [!warning] 原文编号错误（必须标注）
> 原书 p103 写道：*"In the previous chapter, we discussed the flow of information in a chat application with a RAG model (**refer to Figure 3.5**)."*
> 但 **图 3.5 是本章的 "Person Rentals 基础图模型"**（p89），**与 RAG 流无关**；上一章（Ch2）讲 RAG 流的图是 **Figure 2.3（p47）**。
> **原书此处引用编号有误，应为 Figure 2.3。** 笔记照录原文并标注，不做圆场。

##### 3.5.2 Building a knowledge graph for RAG integration（p104）

**示例数据**：为演示使用**有限数据**，聚焦 **movies 及其 plots（电影与剧情）**。

**Python 代码：在 Neo4j 中搭建知识图谱（p105-108，逐步保留）**

```python
# 1. Import the GraphDatabase library and define Neo4j connectivity and credentials
from neo4j import GraphDatabase
uri = "bolt://localhost:7687"  # Replace with your Neo4j URI
username = "neo4j"             # Replace with your Neo4j username
password = "password"          # Replace with your Neo4j password

# 2. Let us create a few nodes
def create_graph(tx):
    tx.run("CREATE (m:Movie {title: 'The Matrix', year: 1999})")
    ....
    # Create plot nodes
    tx.run("CREATE (p:Plot {description: 'A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers.'})")

    # 3. The next step is to create relationships
    tx.run("""
    MATCH (m:Movie {title: 'The Matrix'}),
          (p:Plot {description: 'A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers.'})
    CREATE (m)-[:HAS_PLOT]->(p)
    """)

# 5. We will now retrieve the data using a Cypher query
def query_graph(tx):
    # Query to retrieve movies and their plots
    result = tx.run("""
    MATCH (m:Movie)-[:HAS_PLOT]->(p:Plot)
    RETURN m.title AS movie, m.year AS year, p.description AS plot
    """)
    # Print the results
    for record in result:
        print(f"Movie: {record['movie']} ({record['year']}) - Plot: {record['plot']}")
```

**可视化查询（p107）**：

```cypher
MATCH p=(:Movie)-[:HAS_PLOT]->()
RETURN p
LIMIT 5
```

**样例输出（p108-109）**：

```
Movie: The Matrix (1999) - Plot: A computer hacker learns from mysterious rebels
about the true nature of his reality and his role in the war against its controllers.
```

- 依赖安装：`pip install neo4j pandas`
- 完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch3/imdb_kg.py

> [!note] 原书 Note（p106）
> 本例**不使用任何外部数据集**，而是用**硬编码数据集**来展示图模型和 GraphRAG 流。
> **完整的数据加载与 GraphRAG 流将在第 4 章和第 5 章探索**。本例仅为展示 GraphRAG 流本身。

> [!info] 建议复习原书图表：第 108 页 - 图 3.12（Sample graph showing movies and plots）
> 一句话概括：`(:Movie)-[:HAS_PLOT]->(:Plot)` 的极简二节点图；
> 核心结论：**把"剧情"从 Movie 的一个属性提升为独立的 `Plot` 节点**，这样剧情文本就能独立挂嵌入、独立被检索——这是 Ch5 向量检索的建模前提。

##### Python code example: Setting up a knowledge graph in Neo4j（p105）

**本节目标（原书原文意图，p105）**：跟着示例代码走一遍，你会学到 **① 搭起 Neo4j 数据库 → ② 定义节点与关系 → ③ 用 Cypher 做基本查询**。

**跑代码前的四步准备（原书编号，p105）**：

| 步骤 | 做什么 | 具体选项 / 要点 |
|---|---|---|
| 1 | **准备一个 Neo4j 数据库**（二选一） | **Neo4j Desktop**：本地安装并运行（https://neo4j.com/download/）；**Neo4j AuraDB**：云托管方案（https://neo4j.com/product/auradb/） |
| 2 | **启动数据库实例，记下连接凭据** | **URI、username、password** 三项 |
| 3 | **安装必需的 Python 库** | `pip install neo4j pandas` |
| 4 | **连库并建立知识图谱** | 本例是 **IMDb 电影与其剧情**：**节点**表示 movie 和 plot，**关系**表示"哪个剧情属于哪部电影" |

**两个依赖各自的角色（原书 p105 说明）**：

- `neo4j`（**Neo4j Python Driver**）—— **与数据库交互**
- `pandas` —— **处理数据结构与做分析**

> [!note] 别被 `pandas` 骗了
> 本小节真正和图打交道的是 **neo4j driver**；`pandas` 是顺手一起装的（要到第 4 章读 CSV 才真正上场）。**出现在依赖列表里 ≠ 这段代码用到了它**。

**连接参数（原书代码，p106，原样保留）**：

```python
from neo4j import GraphDatabase
uri = "bolt://localhost:7687"  # Replace with your Neo4j URI
username = "neo4j"             # Replace with your Neo4j username
password = "password"          # Replace with your Neo4j password
```

| 参数 | 原书默认值 | 换成 AuraDB 时 |
|---|---|---|
| `uri` | `bolt://localhost:7687` | 换成你自己实例的 Neo4j URI（原书只提示 "Replace with your Neo4j URI"，**未给出具体写法**） |
| `username` | `neo4j` | 实例的用户名 |
| `password` | `password` | 你自己设的密码 |

**本节要建的微型模型**：

```text
(:Movie {title, year}) -[:HAS_PLOT]-> (:Plot {description})
```

> [!warning] 语料缺口（必须标注）
> **PDF 原文在这里只给了上面的凭据赋值，以及 `create_graph(tx)` / `query_graph(tx)` 两个函数体**，**没有**给出 `GraphDatabase.driver(...)` 实例化、也没有给出调用这两个事务函数的那一行。
> 下方骨架中**标着「原书省略，按 Neo4j 官方 Python Driver 5.x 标准写法补齐」的行不是 PDF 原文**，复习请以仓库 `ch3/imdb_kg.py` 为准。

**最小可运行骨架（正文部分为原书原文 p106-108，补齐行已标注）**：

```python
from neo4j import GraphDatabase

uri = "bolt://localhost:7687"  # Replace with your Neo4j URI
username = "neo4j"             # Replace with your Neo4j username
password = "password"          # Replace with your Neo4j password

def create_graph(tx):
    tx.run("CREATE (m:Movie {title: 'The Matrix', year: 1999})")
    ....
    # Create plot nodes
    tx.run("CREATE (p:Plot {description: 'A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers.'})")

    # The next step is to create relationships
    tx.run("""
    MATCH (m:Movie {title: 'The Matrix'}),
          (p:Plot {description: 'A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers.'})
    CREATE (m)-[:HAS_PLOT]->(p)
    """)

def query_graph(tx):
    # Query to retrieve movies and their plots
    result = tx.run("""
    MATCH (m:Movie)-[:HAS_PLOT]->(p:Plot)
    RETURN m.title AS movie, m.year AS year, p.description AS plot
    """)
    # Print the results
    for record in result:
        print(f"Movie: {record['movie']} ({record['year']}) - Plot: {record['plot']}")

# ↓↓ 以下为原书省略、按官方 Driver 5.x 写法补齐（非 PDF 原文）↓↓
driver = GraphDatabase.driver(uri, auth=(username, password))
driver.verify_connectivity()
with driver.session() as session:
    session.execute_write(create_graph)   # 写：事务函数接收 tx
    session.execute_read(query_graph)     # 读：事务函数接收 tx
driver.close()
```

> [!tip] 同一种场景下本书用的两种写法，别混
> 本节用的是**事务函数**（函数签名是 `def create_graph(tx)`、`def query_graph(tx)`，由 session 分发）；
> 而紧邻的 3.5.3 与第 5 章的索引/嵌入代码，用的都是更直白的 `with driver.session() as session: session.run(query)`。
> 二者都能跑，**差别在于是否由 driver 负责重试与事务边界**。

**为什么建关系要分"先 CREATE、再 MATCH、最后 CREATE"三步**：关系是**连接两个已存在节点**的，所以必须先有两端；而第二步的 `MATCH` 完全靠**属性值**（`title` / `description`）把刚建的节点找回来，没有用变量传递 —— 这是原书为了"照着抄就能跑"做的取舍，代价见下方易错点。

**可视化查询（p107，图 3.12）与读取查询（p108）**：

```cypher
MATCH p=(:Movie)-[:HAS_PLOT]->()
RETURN p
LIMIT 5
```

```cypher
MATCH (m:Movie)-[:HAS_PLOT]->(p:Plot)
RETURN m.title AS movie, m.year AS year, p.description AS plot
```

**样例输出（p108-109）**：

```text
Movie: The Matrix (1999) - Plot: A computer hacker learns from mysterious rebels
about the true nature of his reality and his role in the war against its controllers.
```

> [!warning] 三个易错点（由原书代码本身可推出，非原书明示）
> 1. **`CREATE` 不是 `MERGE`，且本例没建任何约束** —— 脚本跑两遍就会得到**两部 The Matrix 与两个 Plot 节点**及重复关系。要幂等，应改用 `MERGE` 并配 `CREATE CONSTRAINT ... IS UNIQUE`（做法见 4.1.2）。
> 2. **拿整段剧情文本当匹配键**：`MATCH (p:Plot {description: '一整句话…'})` 极脆，标点/空格/大小写稍有出入就匹配不上。**正确姿势是用 `title` 定位 Movie，再沿 `HAS_PLOT` 走关系去取 Plot**，而不是反过来用长文本配 Plot。
> 3. **凭据硬编码进源码**（`password = "password"`）。上库之前必须挪到环境变量（第 12 章 `.env` 就是这么做的）。

> [!tip] 本节模型 ≠ 第 5 章实际落地的模型（重要，别记混）
> 这里是**教学用的双节点模型** `(:Movie)-[:HAS_PLOT]->(:Plot)`，剧情被提升为独立节点；
> 第 5 章真正跑向量检索时，索引建在**单节点 `(:Movie)` 的 embedding 属性**上：`CREATE VECTOR INDEX overview_embeddings ... FOR (m:Movie) ON (m.embedding)`。
> 二者服务的是同一个目的：**让剧情文本能被独立处理与检索**；区别只是 Ch5 落地时把它收敛成了 Movie 上的一个 `overview` / `embedding` 属性（此归因为复习归纳，原书未显式对比）。

##### 3.5.3 Integrating RAG with your Neo4j knowledge graph（p109）

**集成工作流五步（原书编号，p109-112）**：

```python
# 1. User input: 用户在脚本中预定义 prompt（可改成别的电影或 prompt）
prompt = "The Matrix"

# 2. Query generation: 处理 prompt 并生成 Cypher 查询，从 Neo4j 检索相关信息
"""
    Fetch relevant data (plots) for movies that match the user's prompt.
    """
query = f"""
    MATCH (m:Movie)-[:HAS_PLOT]->(p:Plot)
    WHERE m.title CONTAINS '{prompt}'
    RETURN m.title AS title, m.year AS year, p.description AS plot
    """

# 3. Data retrieval: 执行 Cypher 查询，从知识图谱取出相关数据
with driver.session() as session:
    result = session.run(query)
    records = [
        {
            "title": record["title"],
            "year": record["year"],
            "plot": record["plot"],
        }
        for record in result if record["plot"] is not None
    ]
    print(f"Retrieved Records: {records}")  # Debugging line
    return records
```

```python
# 4. RAG model processing: 把检索到的数据与原始 prompt 组合，交给 RAG 模型
"""
    Combine the user's prompt with relevant data from the graph
    and generate a focused, non-repetitive response using the RAG model.
    """
relevant_data = get_relevant_data(prompt)
if not relevant_data:
    return "No relevant data found for the given prompt."
# Combine dictionaries in relevant_data into a single string
combined_input = (
  f"Provide detailed information about: {prompt}. " +
  " ".join([
      f"{data['title']} ({data['year']}): {data['plot']}"
      for data in relevant_data
])
print(f"Combined Input: {combined_input}")
if not combined_input.strip():
    return "No relevant data to process for this prompt."
# Tokenize the combined input with truncation
max_input_length = 512 - 50  # Leave space for output
tokenized_input = tokenizer(combined_input, truncation=True,
    max_length=max_input_length, return_tensors="pt")

# 5. Response generation
# Generate response with tuned parameters
outputs = model.generate(
    **tokenized_input,
    max_length=150,
    temperature=0.7,
    top_k=50,
    top_p=0.9,
    num_beams=5,
    no_repeat_ngram_size=3,
    early_stopping=True
)
# Decode the response with improved formatting
response = tokenizer.decode(outputs[0],
    skip_special_tokens=True,
    clean_up_tokenization_spaces=True)
return response
```

**生成参数（默写级，p112）**：

| 参数 | 值 | 作用 |
|---|---|---|
| `max_length` | `150` | 生成最大长度 |
| **`temperature`** | **`0.7`** | 控制随机性（见 Ch2：越高越有创造力，幻觉风险越高） |
| `top_k` | `50` | 每步只从概率最高的 50 个 token 中采样 |
| `top_p` | `0.9` | 核采样（nucleus sampling）阈值 |
| `num_beams` | `5` | beam search 宽度 |
| `no_repeat_ngram_size` | `3` | **禁止 3-gram 重复**，避免输出重复啰嗦 |
| `early_stopping` | `True` | beam search 早停 |
| 输入截断 | `max_input_length = 512 - 50`（**为输出留 50 的空间**） | 上下文预算管理 |
| 解码 | `skip_special_tokens=True`, `clean_up_tokenization_spaces=True` | 输出清洗 |

**样例输出（p112-113）**：

```
Prompt: The Matrix
Response: : the matrix ( 1999 ) : a computer hacker learns from mysterious rebels
about the true nature of his reality and his role in the war against its controllers.
```

> [!warning] 工程坑：numpy 版本（原书明确给出，p113，必记）
> **这段代码只在 numpy 版本 < 2 时可用。**
> 如果你运行 **numpy > 2**，请在终端用以下命令创建一个**干净的虚拟环境**来隔离问题：
> ```bash
> python3 -m venv my_env
> source my_env/bin/activate
> pip install numpy==1.26.4 neo4j transformers torch faiss-cpu datasets
> ```
> （注意：这里固定了 **`numpy==1.26.4`**。）

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch3/neo4j_rag.py

#### 3.6 Enhancing knowledge graphs（p113）

原书在此**只做引入**，细节留待后续章节展开。两种增强手段：

| 手段 | 说明 | 本书出处 |
|---|---|---|
| **Ontology development（本体开发）** | **本体可以定义图的结构与内容**。把本体持久化在图中，可以**更直观地解释数据及其连通性**；确保图遵循最佳实践并**与领域特定需求对齐**；本体还能帮助**在不同数据集之间保持一致性**，并**随时间扩展图** | **第 5 章**将增强本章创建的简单电影知识图谱 |
| **[[Graph Data Science]]（GDS）** | 虽然数据以图加载后本身就能当知识图谱用，但还有些方法能让图**更有效**。例如做 **link prediction（链接预测）** 或 **[[社区检测]]（community detection）**，**基于图中现有数据推断出新的关系**添加到节点之间。这能**增强图中存储的智能**，让查询时给出更好的答案 | **第 10 章**将用 **KNN similarity** 与 **community detection** 算法增强图 |

- Ontology 延伸阅读：https://neo4j.com/blog/ontologies-in-neo4j-semantics-and-knowledge-graphs/

> [!warning] 原文表述与目录不一致
> 原书 p113 写 "In **Chapter 5**, we would be enhancing the simple movie knowledge graph we created in this chapter"。
> 但完整的电影知识图谱（含真实数据加载）是在 **第 4 章**建立的，第 5 章做的是 **Haystack 嵌入与检索**。**原书此处章节引用存疑**，照录并标注。

#### 3.7 Summary（p114）

- 本章探索了用 Neo4j 为 RAG 集成构建知识图谱的基础方面。
- 理解了 **Neo4j 知识图谱的重要性**及其在 [[GraphRAG]] 中的角色。
- 搭建了 Neo4j 数据库、创建了节点与关系、执行了查询来检索相关信息。
- 覆盖了 **RAG 模型与 Neo4j 的集成工作流**。
- → 接下来进入 **Part 2：Integrating Haystack with Neo4j**。

---

## Part 2：Integrating Haystack with Neo4j — A Practical Guide to Building AI-Powered Search（p116）

> [!abstract] Part 2 主线
> 从概念走向动手：Ch4 **把 Movies 数据集建模成 Neo4j 知识图谱** → Ch5 **接 [[Haystack]] 实现语义 + 关键词混合搜索** → Ch6 **多跳推理与上下文感知检索等进阶能力**。
> 包含章节：**Chapter 4 / Chapter 5 / Chapter 6**。

### 第 4 章 Building Your Neo4j Graph with Movies Dataset（p118）

> [!abstract] 本章主线
> 全流程实操：**设计图模型 → 清洗归一化 TMDb CSV → 用 Python + Cypher 批量建图 → 高级 Cypher 技巧**。
> 本章是全书**唯一系统讲 [[Cypher]] 建模与导入**的章节，代码必须能默写。
> 终态规模：**90K+ 节点、320K+ 关系**（图 4.1，p144）。

本章主题（p118-119）：

1. Design considerations for a Neo4j graph for an efficient search
2. Utilizing a movies dataset
3. Building your movie knowledge graph with code examples
4. **Beyond the basics: advanced Cypher techniques for complex graph structures**

#### 4.0 Technical requirements（p119）

| 项 | 说明 |
|---|---|
| **Neo4j AuraDB** | 云版 Neo4j，https://neo4j.com/aura |
| **Cypher** | 必须熟悉，https://neo4j.com/docs/cypher/ |
| **Python** | **3.x** |
| Python 库 | `pip install neo4j`、`pip install pandas` |
| **IDE** | PyCharm / VS Code / Jupyter Notebook |
| **Git & GitHub** | 需要 GitHub 账号访问本章代码仓库 |
| **Movies dataset** | **TMDb**（The Movie Database），Kaggle：https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset/ |
| 代码仓库 | https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/tree/main/ch4 |

**数据集出处（原书致谢，p119）**：该数据集是 **MovieLens Datasets** 的衍生品。
F. Maxwell Harper and Joseph A. Konstan. 2015. *The MovieLens Datasets: History and Context*. ACM TiiS 5, 4: 19:1–19:19. https://doi.org/10.1145/2827872

> [!warning] 数据文件可得性
> 原书说明：部分数据文件（如 **`credits.csv` 和 `ratings.csv`）由于存储限制可能不在 GitHub 上**。
> 但**所有原始数据文件可以从一个 GCS bucket 访问**，GitHub 仓库里包含指向该 GCS 的路径。

#### 4.1 Design considerations for a Neo4j graph for an efficient search（p121）

**核心原则（p121）**：设计良好的 Neo4j 图确保你的搜索功能**不仅准确而且高效**。数据在图中的组织方式**直接影响搜索结果的性能与相关性**。

##### 4.1.1 Considerations while defining node and relationship types（p121）

**传统建模 vs 本书推荐的建模**：

| 方案 | 节点类型 | 关系 |
|---|---|---|
| **传统做法** | `Movies`、`Actors`、`Directors`、`Genres` 各自独立节点 | `ACTED_IN`、`DIRECTED`、`BELONGS_TO` |
| **本书推荐（更高效的替代方案）** | 把相似实体**合并到单一节点类型**：用**一个 `Person` 节点**表示演员与导演 | 由**关系类型**来定义该 Person 的特征 |

**判定规则（必背）**：

- `(:Person)-[:ACTED_IN]->(:Movie)` ⟹ 这个人是**演员**
- `(:Person)-[:DIRECTED]->(:Movie)` ⟹ 这个人是**导演**

**统一 Person 节点的五个收益（原书列举，p121-122，必背）**：

| 收益 | 说明 |
|---|---|
| **简化数据模型（Simplified data model）** | 用单一 Person 节点表示演员与导演，模型更精简，**降低图的复杂度**，更易理解与管理 |
| **增强查询性能（Enhanced query performance）** | 节点类型更少 → 数据库在查询时能**更高效地遍历关系**；因为**数据库引擎需要区分的不同实体更少**，查询执行更快 |
| **减少冗余（Reduced redundancy）** | 一个人**既是演员又是导演**时，**避免创建两个数据重叠的独立节点**，最小化冗余并**节省存储空间** |
| **灵活的关系定义（Flexible relationship definitions）** | 允许更灵活、更细粒度的关系定义。一个人在不同电影中有多个角色（在一部里演戏、在另一部里导演）时，**关系能清晰区分这些角色，无需创建多个节点** |
| **更易维护与扩展（Easier maintenance and scalability）** | 数据集增长时，维护更简单的节点结构变得更重要；**在统一节点类型下，添加新角色或新关系更直接** |

> [!note] 核心考点
> 这正是第 3 章"消费驱动建模"的延续：**角色不由节点标签表达，而由关系类型表达**。
> 一句话口诀：**"是演员还是导演"是"他跟电影之间那条边的类型"，不是"他这个点的类型"。**

##### 4.1.2 Applying indexing and constraints on search performance（p123）

**索引与约束的分工**：

| 机制 | 作用 |
|---|---|
| **Indexes（索引）** | 让 Neo4j **快速定位查询的起始点**，大幅提升搜索性能，尤其在大数据集上 |
| **Constraints（约束）** | **确保数据完整性**，防止创建重复节点或无效关系 |

> [!warning] 原书提醒（p123）
> **约束应当根据你的数据集性质与应用需求精心设计——它们不是放之四海皆准（not a one-size-fits-all solution）的方案。**

**完整 Cypher 清单（原样保留，p123-125）**：

```cypher
-- Unique constraint on person_name（简化用例：假设每人名字唯一）
CREATE CONSTRAINT unique_person_name IF NOT EXISTS
FOR (p:Person)
REQUIRE p.person_name IS UNIQUE;

-- Unique constraint on a more reliable ID（真实场景：用 person_id）
CREATE CONSTRAINT unique_person_id IF NOT EXISTS
FOR (p:Person)
REQUIRE p.person_id IS UNIQUE;

-- Index on person_name（不强制唯一但仍常按名字搜索时）
CREATE INDEX person_name_index IF NOT EXISTS
FOR (p:Person)
ON (p.person_name);

-- Index on Movie.title（电影常按标题查询，推荐系统/搜索功能尤其如此）
CREATE INDEX movie_title_index IF NOT EXISTS
FOR (m:Movie)
ON (m.title);

-- Index on the role property in the ACTED_IN relationship
CREATE INDEX acted_in_role_index IF NOT EXISTS
FOR ()-[r:ACTED_IN]-()
ON (r.role);
```

**设计要点（逐条对应原书说明）**：

| 语句 | 原书理由 |
|---|---|
| `unique_person_name` | 假设每人名字唯一时，**确保每个人只由一个节点表示**，即使他/她在不同电影中担任多个角色（演员和导演）。**防止意外创建重复节点**，保持图干净高效 |
| `unique_person_id` | 前面的唯一性约束**基于对数据的假设**。真实场景中**常遇到同名不同的人**，此时应使用**更可靠的标识符**，如来自外部源（**IMDb 或 TMDb**）的 `person_id` |
| `person_name_index` | 不强制唯一但仍**频繁按名字搜索人**时，显著提升查询性能，让 Neo4j **基于名字快速定位 Person 节点** |
| `movie_title_index` | 电影**经常按标题查询**——尤其在**推荐系统或搜索功能**中，索引 title 确保用户搜索特定电影时快速查找 |
| `acted_in_role_index` | 应用需要**按演员在电影中的具体角色筛选**（如 lead 或 cameo）时，索引 `ACTED_IN` 关系的 `role` 属性，**避免对全部关系做全扫描** |

> [!warning] 版本限制（原书 Note，p125，必背）
> **Neo4j 只在 5.x 及以上版本支持关系属性索引（relationship property indexes）。**
> 所以上面那条 `acted_in_role_index` 在 Neo4j 4.x 上会报错。

#### 4.2 Utilizing a movies dataset（p125）

**TMDb 数据集概况（p125-126）**：

- 来源：Kaggle https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset/
- 内容：**标题、类型（genres）、演员表（cast）、剧组（crew）、发行日期、评分**
- 规模：**超过 45,000 部电影** + 参与创作人员的详细信息

##### 4.2.1 Why normalize and clean data？（p126-127）

**四个理由（必背）**：

| 理由 | 说明 |
|---|---|
| **Consistency（一致性）** | 原始数据对相似信息的记录方式可能有变体（例如电影类型可能以**不同格式**列出或**含重复项**）。归一化确保相似数据点**以一致的格式记录**，更易查询与分析 |
| **Efficiency（效率）** | 归一化**减少冗余**，降低存储需求并**优化查询性能** |
| **Accuracy（准确性）** | 清洗涉及**移除或纠正不准确的记录**，确保从图得出的洞察基于准确可靠的数据 |
| **Scalability（可扩展性）** | 干净且归一化的数据集**更易扩展**；数据集增长时，标准化结构确保图**在增长的负载下仍可管理且表现良好** |

> [!note] 核心考点：Neo4j 提供的三个"实体消歧/去重"武器（p127）
> 原书列举 Neo4j 用来解决现实数据集中的 **entity linkage（实体链接）** 与 **deduplication（去重）** 问题的手段：
> 1. **[[Cypher]] 模式匹配（pattern matching）**
> 2. **[[APOC]] procedures** —— 用于**合并节点、清理重复项**
> 3. **[[Graph Data Science]]（GDS）库** —— 内含 **node similarity（节点相似度）算法**，用于**识别并合并相关实体**
>
> 这三者让你能构建**反映数据真实结构的干净可靠图**。

##### 4.2.2 Cleaning and normalizing the CSV files（p128）

**数据集中各 CSV 文件与处理方式总览（必背表格）**：

| CSV 文件 | 内容 | 本章处理 |
|---|---|---|
| **`credits.csv`** | 每部电影的 cast 与 crew，以 **stringified JSON object** 形式呈现 | **处理**：抽取 **characters、actors、directors、producers** |
| **`keywords.csv`** | 每部电影的**剧情关键词** | **处理**：抽 `name`，按 `tmdbId` 聚合成一行 |
| **`links.csv`** | 把 MovieLens 数据集中的电影链接到 **TMDb 与 IMDB** 对应条目的元数据 | **跳过**（`load_links()` 仍存在于脚本中，但此处不作为重点）—— 与当前分析目标无关，未来做外部数据库集成时有用 |
| **`links_small.csv`** | **9,000 部电影**子集的 TMDb/IMDb ID | **不使用**（我们用 Kaggle 上的完整数据集） |
| **`movies_metadata.csv`** | **45,000 部电影**的详细信息：posters、backdrops、budgets、revenue、release dates、languages、production countries、companies 等 | **处理**：拆成多个归一化 CSV（genres / production companies / production countries / spoken languages） |
| **`ratings.csv`** | 完整 MovieLens：**2,600 万条评分 + 750,000 次标签应用**，来自 **270,000 用户**对全部 **45,000 部电影** | **跳过**（无需归一化，但与当前分析目标无关） |
| **`ratings_small.csv`** | `ratings.csv` 的更小子集：**700 个用户对 9,000 部电影的 100,000 条评分** | **使用**（替代完整的 `ratings.csv`） |

> [!warning] 原书自相矛盾（必须标注）
> 原书 p139-140 的导入清单里写了 "Person-related data is added using `load_person_actors()` and `load_person_crew()`" 以及 "Additional properties are added via **`load_links()`**, `load_keywords()`, and `load_ratings()`"——说明 **`links.csv` 实际是被加载的**；
> 但 p131 明确说 "for this use case, **we skipped processing the `links.csv` file**"。
> **两处表述不一致，照录不调和。** 实际以 `graph_build.py` 为准（脚本中有 `load_links()`）。

**credits.csv 清洗代码（原样保留，p128-130）**：

```python
# Load the CSV file
df = pd.read_csv('./raw_data/credits.csv')

# Function to extract relevant cast information
def extract_cast(cast_str):
    cast_list = ast.literal_eval(cast_str)
    return [
        {
            'actor_id': c['id'],
            'name': c['name'],
            'character': c['character'],
            'cast_id': c['cast_id']
        }
        for c in cast_list
    ]

# Function to extract relevant crew information
def extract_crew(crew_str):
    crew_list = ast.literal_eval(crew_str)
    relevant_jobs = ['Director', 'Producer']
    return [
        {
            'crew_id': c['id'],
            'name': c['name'],
            'job': c['job']
        }
        for c in crew_list if c['job'] in relevant_jobs
    ]

# Apply the extraction functions to each row
df['cast'] = df['cast'].apply(extract_cast)
df['crew'] = df['crew'].apply(extract_crew)

# Explode the lists into separate rows
df_cast = df.explode('cast').dropna(subset=['cast'])
df_crew = df.explode('crew').dropna(subset=['crew'])

# Normalize the exploded data
df_cast_normalized = pd.json_normalize(df_cast['cast'])
df_crew_normalized = pd.json_normalize(df_crew['crew'])

# Reset index to avoid duplicate indices
df_cast_normalized = df_cast_normalized.reset_index(drop=True)
df_crew_normalized = df_crew_normalized.reset_index(drop=True)

# Drop duplicate rows if any
df_cast_normalized = df_cast_normalized.drop_duplicates()
df_crew_normalized = df_crew_normalized.drop_duplicates()

# Add the movie ID back to the normalized DataFrames
df_cast_normalized['tmdbId'] = df_cast.reset_index(drop=True)['id']
df_crew_normalized['tmdbId'] = df_crew.reset_index(drop=True)['id']

# Save the normalized data with the updated column names
df_cast_normalized.to_csv(
    os.path.join(output_dir, 'normalized_cast.csv'),
    index=False
)
df_crew_normalized.to_csv(
    os.path.join(output_dir, 'normalized_crew.csv'),
    index=False
)

# Display a sample of the output for verification
print("Sample of normalized cast data:")
print(df_cast_normalized.head())
print("Sample of normalized crew data:")
print(df_crew_normalized.head())
```

**关键实现细节**：

- 用 **`ast.literal_eval`** 解析 stringified JSON
- crew 只保留 **`['Director', 'Producer']`** 两种 job
- 输出文件：**`normalized_cast.csv`**、**`normalized_crew.csv`**
- 输出目录变量：`output_dir`

**keywords.csv 清洗代码（原样保留，p130-132）**：

```python
# Load the CSV file
df = pd.read_csv('./raw_data/keywords.csv')  # Update the path as necessary

# Function to extract and normalize keywords
def normalize_keywords(keyword_str):
    if pd.isna(keyword_str) or not isinstance(keyword_str, str):
        # Check if the value is NaN or not a string
        return []
    # Convert the stringified JSON object into a list of dictionaries
    keyword_list = ast.literal_eval(keyword_str)
    # Extract the 'name' of each keyword and return them as a list
    return [kw['name'] for kw in keyword_list]

# Apply the normalization function to the 'keywords' column
df['keywords'] = df['keywords'].apply(normalize_keywords)

# Combine all keywords for each tmdbId into a single row
df_keywords_aggregated = df.groupby('id', as_index=False).agg({
    'keywords': lambda x: ', '.join(sum(x, []))
})

# Rename the 'id' column to 'tmdbId'
df_keywords_aggregated.rename(
    columns={'id': 'tmdbId'}, inplace=True
)

# Save the aggregated DataFrame to a new CSV file
df_keywords_aggregated.to_csv(
    os.path.join(output_dir, 'normalized_keywords.csv'),
    index=False
)

# Display the first few rows of the aggregated DataFrame for verification
print(df_keywords_aggregated.head())
```

> [!note] keywords 的作用（原书 p130）
> 关键词对于**对电影进行分类和识别主题元素**至关重要，可用于**搜索、推荐、内容分析**等多种目的。

**movies_metadata.csv 归一化：genres 与 production companies（原样保留，p133-136）**：

```python
import pandas as pd
import ast

# Load the CSV file
df = pd.read_csv('./raw_data/movies_metadata.csv')  # Update the path as necessary

# Function to extract and normalize genres
def extract_genres(genres_str):
    if pd.isna(genres_str) or not isinstance(
        genres_str, str
    ):
        return []
    genres_list = ast.literal_eval(genres_str)
    return [
        {'genre_id': int(g['id']), 'genre_name': g['name']}
        for g in genres_list
    ]

# Function to extract and normalize production companies
def extract_production_companies(companies_str):
    if pd.isna(companies_str) or not isinstance(
        companies_str, str
    ):
        return []
    companies_list = ast.literal_eval(companies_str)
    if isinstance(companies_list, list):
        return [
            {'company_id': int(c['id']),
                'company_name': c['name']
            }
            for c in companies_list
        ]
    return []

# 3. Apply the extraction functions
df['genres'] = df['genres'].apply(extract_genres)
df['production_companies'] = \
    df['production_companies'].apply(
        extract_production_companies
    )
df['production_countries'] = \
    df['production_countries'].apply(
        extract_production_countries
    )
df['spoken_languages'] = df['spoken_languages'].apply(
    extract_spoken_languages
)

# Explode lists into rows
df_genres = df.explode('genres').dropna(subset=['genres'])
df_companies = df.explode('production_companies').dropna(
    subset=['production_companies']
)
df_countries = df.explode('production_countries').dropna(
    subset=['production_countries']
)
df_languages = df.explode('spoken_languages').dropna(
    subset=['spoken_languages']
)

# 4. Normalize the exploded data. Let's do this for genres.
df_genres_normalized = pd.json_normalize(df_genres['genres'])
# Reset index to avoid duplicate indices
df_genres_normalized = \
    df_genres_normalized.reset_index(drop=True)
# Add the movie ID back to the normalized DataFrames as 'tmdbId'
df_genres_normalized['tmdbId'] = df_genres.reset_index(
    drop=True
)['id']
# Ensure that 'company_id' and similar fields are treated as integers
df_genres_normalized['genre_id'] = \
    df_genres_normalized['genre_id'].astype(int)
# Save the normalized data with the updated column names
df_genres_normalized.to_csv(
    os.path.join(output_dir, 'normalized_genres.csv'),
    index=False
)
```

**抽取 collection name + 生成 normalized_movies.csv（原样保留，p136-138）**：

```python
# For the movies, including "Belongs to Collection" within the same CSV
# Extract only the "name" from "belongs_to_collection" and include additional fields
def extract_collection_name(collection_str):
    if isinstance(collection_str, str):
        try:
            collection_dict = \
                ast.literal_eval(collection_str)
            if isinstance(collection_dict, dict):
                return collection_dict.get('name', "None")
        except (ValueError, SyntaxError):
            # Handle cases where string parsing fails
            return "None"
    return "None"

df_movies = df[
    [
        'id', 'original_title', 'adult', 'budget', 'imdb_id',
        'original_language', 'revenue', 'tagline', 'title',
        'release_date', 'runtime', 'overview',
        'belongs_to_collection'
    ]
].copy()
df_movies['belongs_to_collection'] = \
    df_movies['belongs_to_collection'].apply(
        extract_collection_name
    )
df_movies['adult'] = df_movies['adult'].apply(
    lambda x: 1 if x == 'TRUE' else 0
)  # Convert 'adult' to integer
# Rename 'id' to 'tmdbId'
df_movies.rename(columns={'id': 'tmdbId'}, inplace=True)

# Save the movies to a separate CSV, including the extracted fields
df_movies.to_csv(
    './normalized_data/normalized_movies.csv', index=False
)
```

**Movie 节点保留的 13 个字段（原样列出）**：

`id`、`original_title`、`adult`、`budget`、`imdb_id`、`original_language`、`revenue`、`tagline`、`title`、`release_date`、`runtime`、`overview`、`belongs_to_collection`

> [!note] 关键数据转换
> - `adult` 字段：**`1 if x == 'TRUE' else 0`** —— 字符串 `'TRUE'` 转成整数 1/0
> - `id` 重命名为 **`tmdbId`**（贯穿所有归一化 CSV 的关联键）
> - `belongs_to_collection`：只取 JSON 里的 **`name`**，解析失败返回字符串 `"None"`

#### 4.3 Building your movie knowledge graph with code examples（p138）

##### 4.3.1 Setting up your AuraDB free instance（p139）

**创建步骤（原书编号）**：

1. 访问 https://console.neo4j.io
2. 用 **Google 账号或邮箱**登录
3. 点击 **Create Free Instance**
4. 实例供应（provisioning）过程中会弹出窗口显示连接凭证

**必须保存的连接凭证（原样保留）**：

```
NEO4J_URI=neo4j+s://<your-instance-id>.databases.neo4j.io
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=<your-generated-password>
AURA_INSTANCEID=<your-instance-id>
AURA_INSTANCENAME=<your-instance-name>
```

##### 4.3.2 Importing your data into AuraDB（p140）

**CSV 托管位置（原书说明，p140）**：`graph_build.py` 脚本从**公共云存储**拉取文件，例如
https://storage.googleapis.com/movies-packt/normalized_movies.csv
**所以你不需要手动上传任何文件。**

**索引与约束的完整清单（原样保留，p140-141）**：

```cypher
"CREATE CONSTRAINT unique_tmdb_id IF NOT EXISTS FOR (m:Movie) REQUIRE m.tmdbId IS UNIQUE;",
"CREATE CONSTRAINT unique_movie_id IF NOT EXISTS FOR (m:Movie) REQUIRE m.movieId IS UNIQUE;",
"CREATE CONSTRAINT unique_prod_id IF NOT EXISTS FOR (p:ProductionCompany) REQUIRE p.company_id IS UNIQUE;",
"CREATE CONSTRAINT unique_genre_id IF NOT EXISTS FOR (g:Genre) REQUIRE g.genre_id IS UNIQUE;",
"CREATE CONSTRAINT unique_lang_id IF NOT EXISTS FOR (l:SpokenLanguage) REQUIRE l.language_code IS UNIQUE;",
"CREATE CONSTRAINT unique_country_id IF NOT EXISTS FOR (c:Country) REQUIRE c.country_code IS UNIQUE;",
"CREATE INDEX actor_id IF NOT EXISTS FOR (p:Person) ON (p.actor_id);",
"CREATE INDEX crew_id IF NOT EXISTS FOR (p:Person) ON (p.crew_id);",
"CREATE INDEX movieId IF NOT EXISTS FOR (m:Movie) ON (m.movieId);",
"CREATE INDEX user_id IF NOT EXISTS FOR (p:Person) ON (p.user_id);"
```

**约束 vs 索引分工（原书明确，p140-141）**：

| 类型 | 对象 | 属性 |
|---|---|---|
| **唯一约束** | `Movie` | `tmdbId`、`movieId` |
| | `ProductionCompany` | `company_id` |
| | `Genre` | `genre_id` |
| | `SpokenLanguage` | `language_code` |
| | `Country` | `country_code` |
| **索引** | `Person` | `actor_id`、`crew_id`、`user_id` |
| | `Movie` | `movieId` |

> [!note] 考点：为什么 `Person` 只建索引不建约束？
> 因为 **`Person` 用统一节点表示演员/导演/用户**，一个人可能只有 `actor_id` 而没有 `crew_id`（反之亦然）。对这三个属性建**唯一约束**会因为大量 NULL 值而失败（Neo4j 唯一约束要求属性存在）。所以只对它们建**普通索引**。

**加载函数清单（p142）**：

| 函数 | 职责 |
|---|---|
| `load_movies()` | 添加全部电影元数据 |
| `load_genres()` / `load_production_companies()` / `load_countries()` 等 | 创建 `Genre`、`ProductionCompany`、`Country`、`SpokenLanguage` 等相关节点 |
| `load_person_actors()` / `load_person_crew()` | 添加 Person 相关数据 |
| `load_links()` / `load_keywords()` / `load_ratings()` | 添加额外属性 |

**调用示例（原样保留，p142）**：

```python
graph.load_movies('https://storage.googleapis.com/movies-packt/normalized_movies.csv', movie_limit)
```

**创建的关系类型（p142，必背）**：

| 关系 | 两端 |
|---|---|
| `HAS_GENRE` | `(:Movie) → (:Genre)` |
| `PRODUCED_BY` | `(:Movie) → (:ProductionCompany)` |
| `HAS_LANGUAGE` | `(:Movie) → (:SpokenLanguage)` |
| `PRODUCED_IN` | `(:Movie) → (:Country)` |
| `ACTED_IN` / `DIRECTED` / `PRODUCED` | `(:Movie) ↔ (:Person)` |
| `RATED` | `(:Movie) ↔ (:User)` |

**运行脚本（p142-143）**：

```bash
pip install neo4j
python graph_build.py
```

脚本**按顺序**执行三件事：

1. 使用 `.env` 文件中的凭证**连接到 AuraDB 实例**
2. **清理数据库**（cleans up the database）
3. **添加索引与约束**
4. **使用托管的 CSV 批量加载所有节点数据与关系**

完整脚本：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch4/graph_build.py

**导入后在 Neo4j Browser 验证（原样保留，p143）**：

```cypher
MATCH (m:Movie)-[:HAS_GENRE]->(g:Genre)
RETURN m.title, g.genre_name
LIMIT 10;
```

> [!info] 建议复习原书图表：第 144 页 - 图 4.1（Neo4j graph of movies dataset）
> 一句话概括：一张互联的电影图，**90K+ 节点、320K+ 关系**；`Movie`、`Genre`、`Person`、`ProductionCompany` 用不同颜色表示，`ACTED_IN`、`HAS_GENRE`、`PRODUCED_BY` 等关系织成互联的元数据网；
> 核心结论：**45,000 部电影的原始 CSV 经过归一化后，能长成一张十万级节点、三十万级边的稠密图**——这也是第 5 章必须引入向量索引和第 6 章必须做性能优化的直接原因。

#### 4.4 Beyond the basics: advanced Cypher techniques for complex graph structures（p145）

本节覆盖四类高级技术（原书列举）：**variable-length relationships、path patterns（pattern matching）、subqueries、graph algorithms**。

##### 4.4.1 Variable-length relationships（p145）

**定义**：Cypher 中的可变长关系允许你**匹配节点之间长度可变的路径**。在探索**层次结构**或**具有多个分离度（degrees of separation）的网络**时特别有用。

```cypher
MATCH (a:Actor {name: 'Tom Hanks'})-[:ACTED_IN *1..3]-(m:Movie)
RETURN DISTINCT m.title;
```

> [!note] 语法要点
> **`*1..3`** 指定关系路径长度在 **1 到 3 步**之间。
> 注意这里用的是**无向**匹配（`-[:ACTED_IN *1..3]-`，两端都是短横线）。

**适用场景（原书列举）**：

- **社交网络分析**：找出某个连接度内的所有人
- **层次化数据集**：跨多个层级探索父子关系

> [!warning] 与第 3 章的关系类型不一致
> 第 3 章与 4.1 节用的是 **统一 `Person` 节点 + `ACTED_IN` 关系**；但本节示例又回到了 **`:Actor` / `:Director` 独立标签**（如 `(a:Actor {name: 'Tom Hanks'})`、`<-[:DIRECTED_BY]-(d:Director)`），且关系名写作 **`DIRECTED_BY`** 而非 4.1 节的 **`DIRECTED`**。
> **原书此处示例与本章自己的建模规范不一致，PDF 原文如此。复习时以 4.1 节的统一 Person 模型为准，本节示例只当 Cypher 语法示范。**

##### 4.4.2 Pattern matching with path patterns（p146）

**① 定义命名路径模式（Defining path patterns）**：

```cypher
MATCH path = (a:Actor)-[:ACTED_IN]->(m:Movie)
RETURN path;
```

- `path` 是一个**命名路径模式**，可以在后续操作或子查询中**复用**。
- 这让查询**更具可读性**，并允许你**把复杂关系封装在单个模式中**。

**② 链式路径模式（Chaining path patterns）**：

> 场景：找出某个演员与某位导演**此前合作过**、且**可能通过另一部电影**再次合作的电影。
> 这需要把路径从演员链到电影、再到导演，然后看是否有**另一部电影**连接同一对演员-导演。

```cypher
MATCH (a:Actor {name: "Tom Hanks"})-[:ACTED_IN]->(m1:Movie)<-[:DIRECTED_BY]-(d:Director) MATCH (a)-[:ACTED_IN]->(m2:Movie)<-[:DIRECTED_BY]-(d)
WHERE m1 <> m2
RETURN a.name AS actor, d.name AS director, collect(DISTINCT m1.title) + collect(DISTINCT m2.title) AS movies
```

**关键语法点**：

| 元素 | 说明 |
|---|---|
| 两个连续的 `MATCH` | **链式**路径模式，做复杂遍历 |
| `WHERE m1 <> m2` | **排除同一部电影**，确保是两次不同合作 |
| `collect(DISTINCT m1.title) + collect(DISTINCT m2.title)` | 用 `+` **拼接两个列表** |

> [!note] 用途（原书 p147）
> 这种模式链在**识别职业关系、反复出现的合作，或分析网络中的间接影响力**方面极其有用。

##### 4.4.3 Subqueries and procedural logic（p147）

**① 用子查询做模块化查询（Using subqueries for modular queries）**：

```cypher
CALL {
  MATCH (m:Movie)-[:HAS_GENRE]->(g:Genre {name: 'Action'})
  RETURN m
}
MATCH (m)-[:DIRECTED_BY]->(d:Director)
RETURN d.name, COUNT(m) AS action_movies_directed;
```

- 子查询（inner）**检索所有动作片**；外层查询把这些电影**匹配到它们的导演**。
- 子查询让你把复杂查询**拆成模块化、可复用的组件**——在处理大图或需要对同一数据集执行多个操作时特别有用。

**② 用 CALL 做程序化逻辑（Procedural logic with CALL）**：

> `CALL` 子句允许你**调用 procedures 并在后续查询中使用其结果**。这对于**运行图算法或调用自定义过程**这类高级数据处理至关重要。

**本章自己的 `graph_build.py` 里的实战用法 —— `load_ratings()` 函数（原样保留，p147-148，必背）**：

```cypher
LOAD CSV WITH HEADERS FROM $csvFile AS row
CALL (row) {
  MATCH (m:Movie {movieId: toInteger(row.movieId)})
  WITH m, row
  MERGE (p:Person {user_id: toInteger(row.userId)})
  ON CREATE SET p.role = 'user'
  MERGE (p)-[r:RATED]->(m)
  ON CREATE SET r.rating = toFloat(row.rating), r.timestamp = toInteger(row.timestamp)
} IN TRANSACTIONS OF 50000 ROWS;
```

**要点拆解**：

| 元素 | 说明 |
|---|---|
| `CALL (row) { ... } IN TRANSACTIONS OF 50000 ROWS` | **每 50,000 行一个事务**提交，避免单事务过大 |
| `MERGE ... ON CREATE SET` | 只在**新建**时设置属性：新建 Person 时设 `role = 'user'`；新建 `RATED` 关系时设 `rating` 与 `timestamp` |
| `toInteger` / `toFloat` | CSV 全字符串，必须**显式类型转换** |
| `p.role = 'user'` | **用属性区分"这个 Person 其实是用户"** —— 与 4.1 节"用关系类型区分角色"互为补充 |

> [!note] 核心考点（原书 p148）
> 这种方法让我们能**处理海量 CSV 导入，同时保持性能与事务完整性**——这只是 `CALL` 在真实图应用中众多强大用例之一。

##### 4.4.4 Working with nested queries（p148）

```cypher
MATCH (m:Movie)
WHERE m.revenue > 100000000
CALL {
  WITH m
  MATCH (m)-[:HAS_GENRE]->(g:Genre)
  RETURN g.name AS genre
}
RETURN m.title, genre;
```

- 用途：在复杂图结构中，**组合多个查询的结果**；Cypher 允许**嵌套查询**，把一个查询的结果传给另一个，用于**基于多个条件过滤或精化结果**。
- 本例：先按 `revenue > 100000000`（**1 亿美元**）过滤电影，再找它们的类型。

> [!note] 与 4.4.3① 的区别
> 4.4.3 的 `CALL {}` **不带 `WITH m` 导入外部变量**；4.4.4 的 `CALL { WITH m ... }` **显式导入外部变量 `m`**——这是 Cypher 子查询的关键语法（`WITH` 作为导入子句）。

**延伸阅读**：https://neo4j.com/docs/cypher-manual/current/appendix/tutorials/advanced-query-tuning/

#### 4.5 Summary（p149）

- 本章把**原始、半结构化数据**转换成**干净、归一化的数据集**，可供集成进知识图谱。
- 探索了**图建模最佳实践**，重点是**如何组织节点与关系以提升搜索效率**，并确保图**保持可扩展与高性能**。
- 掌握了 Cypher 高级技术：**可变长关系、模式匹配、子查询、图算法**。
- → 下一章：把 **[[Haystack]]** 集成进 Neo4j，构建强大的搜索功能。

### 第 5 章 Implementing Powerful Search Functionalities with Neo4j and Haystack（p151）

> [!abstract] 本章主线
> **把 [[嵌入|Embedding]] 写进图，再用 [[Haystack]] 查回来**：
> `OpenAI 嵌入 → 存进 Movie 节点 → 建 Neo4j 向量索引 → Haystack Pipeline（embedder → Neo4jDynamicDocumentRetriever）→ Gradio 聊天界面 → Hugging Face Spaces 部署`。
> 本章是全书**第一个完整可跑的 GraphRAG 应用**，务必能独立复现。

**[[Haystack]] 的定位（p151）**：
> Haystack 是一个**开源框架**，让开发者能够利用现代 NLP 技术、机器学习模型和基于图的数据来创建 AI 驱动的应用。
> 对我们的智能搜索而言，Haystack 充当一个**内聚平台（cohesive platform）**，用于**编排（orchestrating）LLM、搜索引擎和数据库**，交付**高度上下文化且相关**的搜索结果。

**Haystack 在本章的桥梁角色（p151）**：连接 **OpenAI 的模型** 与 **Neo4j 图数据库**，让我们结合两者优势。

本章主题（p152）：

1. Generating embeddings with Haystack to enhance your Neo4j graph
2. Connecting Haystack to Neo4j for advanced vector search
3. Building powerful search experiences
4. Fine-tuning your Haystack integration

#### 5.0 Technical requirements（p152）

| 项 | 说明 |
|---|---|
| **Python** | **3.11** |
| **Neo4j** | **AuraDB 或本地实例**。可**继续沿用上一章 `graph_build.py` 建好并导入数据的同一个实例**，保证连续性 |
| **Cypher** | 必须熟悉，https://neo4j.com/docs/cypher/ |
| **Neo4j Python driver** | `pip install neo4j` |
| **Haystack** | **v2.5.0**，安装：`pip install haystack-ai` |
| **OpenAI API key** | https://platform.openai.com/signup → https://platform.openai.com/api-keys 生成；再 `pip install openai` |
| **Gradio** | `pip install gradio`（用于聊天界面） |
| **Hugging Face 账号** | 用于把 chatbot 托管到 **Hugging Face Spaces**，https://huggingface.co/ |
| **Google Cloud Storage**（可选） | CSV 存在 GCS 时要正确配置文件路径 |
| **python-dotenv** | `pip install python-dotenv` |

> [!warning] 费用坑（原书 Note，p153，必记）
> **免费层（free-tier）的 API key 在本项目的大多数用例下无法工作。**
> 你需要一个**有效的付费 OpenAI 订阅（active paid OpenAI subscription）**才能访问必要的端点和用量限额。

**完整依赖安装命令（p155）**：

```bash
pip install haystack haystack-ai openai neo4j-haystack
```

> [!warning] 原书目录编号错误（必须标注）
> 原书 p154 写道：*"Inside this repository, navigate to the folder named **ch6** to access the code examples and resources related to this chapter."*
> **本章明明是 Chapter 5，代码应在 `ch5` 文件夹**——这一点可由后文给出的链接 `.../blob/main/ch5/generate_embeddings.py`、`.../ch5/vector_search.py`、`.../ch5/search_chatbot.py` 反证。
> **原书此处笔误（ch6 应为 ch5），PDF 原文如此。**

#### 5.1 Generating embeddings with Haystack to enhance your Neo4j graph（p155）

**为什么需要嵌入（p155）**：嵌入是现代搜索系统的关键部分，它把文本转成**高维向量**，从而支持**相似度搜索**。这让搜索引擎能**理解词与短语之间的上下文关系**，提升搜索结果的准确性与相关性。

##### 5.1.1 Initializing Haystack and OpenAI for embeddings（p155）

**三步（原书编号）**：

```bash
# 1. 安装所需库
pip install haystack haystack-ai openai neo4j-haystack
```

```makefile
# 2. 在 .env 文件中配置 OpenAI API key
OPENAI_API_KEY=your_openai_api_key_here
```

```python
# 3. Initialize Haystack with OpenAI for text embeddings
def initialize_haystack():
    # Initialize document store (In-memory for now, but you can configure other stores)
    document_store = InMemoryDocumentStore()
    # Initialize OpenAITextEmbedder to generate text embeddings
    embedder = OpenAITextEmbedder(
        api_key=Secret.from_env_var("OPENAI_API_KEY"),
        model="text-embedding-ada-002"
    )
    return embedder
```

**关键组件与参数（默写级）**：

| 组件 / 参数 | 值 | 说明 |
|---|---|---|
| `InMemoryDocumentStore()` | — | 内存文档存储（可换成其他 store） |
| `OpenAITextEmbedder` | — | Haystack 的 OpenAI 文本嵌入器 |
| `api_key` | `Secret.from_env_var("OPENAI_API_KEY")` | **从环境变量读密钥**，不硬编码 |
| `model` | **`text-embedding-ada-002`** | 本章默认的 OpenAI 嵌入模型 |

##### 5.1.2 Generating embeddings for movie plots（p156）

**四步流程（原书编号）**：

**① 从 Neo4j 查询电影剧情**：

```python
# Retrieve movie plots and titles from Neo4j
def retrieve_movie_plots():
    # The query retrieves the "title", "overview", and "tmdbId" properties of each Movie node
    query = """
    MATCH (m:Movie)
    WHERE m.embedding IS NULL
    RETURN m.tmdbId AS tmdbId, m.title AS title, m.overview AS overview
    """
    with driver.session() as session:
        results = session.run(query)
        # Each movie's title, plot (overview), and ID are retrieved and stored in the movies list
        movies = [
            {
                "tmdbId": row["tmdbId"],
                "title": row["title"],
                "overview": row["overview"]
            }
            for row in results
        ]
    return movies
```

> [!note] 关键设计：幂等性
> `WHERE m.embedding IS NULL` —— **只处理还没嵌入的电影**。脚本可以反复运行，中断后继续，不会重复烧 OpenAI 的钱。**这是生产级数据管道的标准做法。**

**② 用 OpenAI + Haystack 生成嵌入（并行）**：

```python
#Parallel embedding generation with ThreadPoolExecutor
def generate_and_store_embeddings(embedder, movies, max_workers=10):
    results_to_store = []
    def process_movie(movie):
        title = movie.get("title", "Unknown Title")
        overview = str(movie.get("overview", "")).strip()
        tmdbId = movie.get("tmdbId")
        if not overview:
            print(f"Skipping {title} — No overview available.")
            return None
        try:
            print(f"Generating embedding for: {title}")
            embedding_result = embedder.run(overview)
            embedding = embedding_result.get("embedding")
            if embedding:
                return (tmdbId, embedding)
            else:
                print(f"No embedding generated for: {title}")
        except Exception as e:
            print(f"Error processing {title}: {e}")
        return None
```

- 并行度：**`max_workers=10`**（线程池）
- 被嵌入的文本是 **`overview`**（即剧情简介），不是 title
- **空 overview 直接跳过**并打印

**③ 把嵌入存回 Neo4j**：

```python
# Store the embeddings back in Neo4j
def store_embedding_in_neo4j(tmdbId, embedding):
    query = """
    MATCH (m:Movie {tmdbId: $tmdbId})
    SET m.embedding = $embedding
    """
    with driver.session() as session:
        session.run(query, tmdbId=tmdbId, embedding=embedding)
    print(f"Stored embedding for TMDB ID: {tmdbId}")
```

**④ 验证嵌入已存储**：

```python
# Verify embeddings stored in Neo4j
def verify_embeddings():
    query = """
    MATCH (m:Movie)
    WHERE exists(m.embedding)
    RETURN m.title, m.embedding
    LIMIT 10
    """
    with driver.session() as session:
        results = session.run(query)
        for record in results:
            title = record["title"]
            embedding = np.array(record["embedding"])[:5]
            print(f" {title}: {embedding}...")
```

> [!warning] Cypher 函数已废弃
> `WHERE exists(m.embedding)` 使用的是 **函数形式** 的 `exists()`。该函数在 **Neo4j 5.x 中已被废弃（deprecated）**，应改写为 **`WHERE m.embedding IS NOT NULL`**。原书代码照录，但实际迁移到 Neo4j 5 时需要改。

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch5/generate_embeddings.py

> [!note] 核心结论（p160）
> 我们用嵌入**丰富了图**，从而**加入了相似度搜索**，使我们能执行**更上下文感知、更智能的查询**。
> 这一步对提升搜索体验至关重要，它让我们能够**基于文本的含义**做高级检索操作，**而不是简单的关键词匹配**。

#### 5.2 Connecting Haystack to Neo4j for advanced vector search（p160）

##### 5.2.1 Creating a vector search index in Neo4j（p161）

**思路**：先删掉已有的向量索引（如有），再新建一个。

```python
def create_or_reset_vector_index():
    with driver.session() as session:
        try:
            # Drop the existing vector index if it exists
            session.run("DROP INDEX overview_embeddings IF EXISTS ")
            print("Old index dropped")
        except:
            print("No index to drop")
        # Create a new vector index on the embedding property
        print("Creating new vector index")
        query_index = """
        CREATE VECTOR INDEX overview_embeddings IF NOT EXISTS
        FOR (m:Movie) ON (m.embedding)
        OPTIONS {indexConfig: {
            `vector.dimensions`: 1536,
            `vector.similarity_function`: 'cosine'}}
        """
        session.run(query_index)
        print("Vector index created successfully")
```

**向量索引参数（必背）**：

| 参数 | 值 | 说明 |
|---|---|---|
| 索引名 | **`overview_embeddings`** | 全章复用 |
| 目标 | `FOR (m:Movie) ON (m.embedding)` | Movie 节点的 embedding 属性 |
| **`vector.dimensions`** | **`1536`** | **必须与 `text-embedding-ada-002` 的输出维度一致** |
| **`vector.similarity_function`** | **`'cosine'`** | 余弦相似度 |

> [!warning] 易错点：维度必须匹配
> `1536` 是 **OpenAI `text-embedding-ada-002`** 的固定输出维度。**换嵌入模型就必须同步改这个数字**，否则索引创建失败或查询结果错误。
> 书后文（5.4.1）建议换 `text-embedding-3-small/large`，那时**必须重新评估维度**。

##### 5.2.2 Performing similarity search with Haystack and a Neo4j vector index（p162）

**查询嵌入生成**：

```python
    text_embedder = OpenAITextEmbedder(
        api_key=Secret.from_env_var("OPENAI_API_KEY"),
        model="text-embedding-ada-002"
    )
    # Step 1: Create embedding for the query
    query_embedding = text_embedder.run(query).get("embedding")

    if query_embedding is None:
        print("Query embedding not created successfully.")
        return

    print("Query embedding created successfully.")
```

**不用 Cypher 的纯 Haystack 检索（p164）**：

```python
# Step 2: Search for similar documents using the query embedding
    similar_documents = document_store.query_by_embedding(
        query_embedding, top_k=3
    )
    if not similar_documents:
        print("No similar documents found.")
        return
    print(f"Found {len(similar_documents)} similar documents.")
    print("\n\n")
    # Step 3: Displaying results
    for doc in similar_documents:
        title = doc.meta.get("title", "N/A")
        overview = doc.meta.get("overview", "N/A")
        score = doc.score
        print(
             f"Title: {title}\nOverview: {overview}\n"
             f"Score: {score:.2f}\n{'-'*40}"
        )
    print("\n\n")
```

##### Running a vector search query with Haystack and Neo4j（p163）

**一句话定位**：这是 5.2 里的**第二条路径** —— **不用自己写 Cypher**，把查询嵌入直接交给 **Haystack 的 document store**（`query_by_embedding`）去查。

**触发条件（原书原文，p163）**：一旦**向量索引已创建、embeddings 已存进 Neo4j**，你就可以传一个 query 或一段示例电影剧情，系统会

1. **为这个 query 生成嵌入**
2. 与 Neo4j 里存储的嵌入**做比较**
3. 返回**最相近（most related）**的结果

> [!note] 它与 5.2.2 的关系
> 5.2.2 负责把 query 变成 `query_embedding`（Step 1）；**本节接手 Step 2 / Step 3**：拿这个嵌入去查、并把结果打出来。所以它们是**同一段代码的上下半段**。

**代码（原书原文，p164，原样保留）**：

```python
# Step 2: Search for similar documents using the query embedding
    similar_documents = document_store.query_by_embedding(
        query_embedding, top_k=3
    )
    if not similar_documents:
        print("No similar documents found.")
        return
    print(f"Found {len(similar_documents)} similar documents.")
    print("\n\n")
    # Step 3: Displaying results
    for doc in similar_documents:
        title = doc.meta.get("title", "N/A")
        overview = doc.meta.get("overview", "N/A")
        score = doc.score
        print(
             f"Title: {title}\nOverview: {overview}\n"
             f"Score: {score:.2f}\n{'-'*40}"
        )
    print("\n\n")
```

**参数与返回值对照表**：

| 对象 | 说明 |
|---|---|
| `query_embedding` | 上一步 `OpenAITextEmbedder.run(query).get("embedding")` 的结果；维度必须等于索引里写死的 `vector.dimensions`（**1536**） |
| `top_k=3` | 只取**最相似的 3 条**；这是**演示取值**，与 5.2.3 Cypher 版的 `"top_k": 3` 用的是同一个数 |
| 返回值 | Haystack `Document` 列表，**可能为空列表** |
| `doc.meta.get("title", "N/A")` | 标题取自 document 的 **metadata**，取不到就兜底 `"N/A"` |
| `doc.meta.get("overview", "N/A")` | 剧情摘要，同上 |
| `doc.score` | 相似度分数；`f"{score:.2f}"` 只是**显示时保留两位**，不改变底层值 |

**两个防御式早退（抄代码最容易漏）**：

- Step 1：`if query_embedding is None: return` —— 防 OpenAI 侧没产出嵌入
- Step 2：`if not similar_documents: return` —— 防索引还是空的（没跑过嵌入写入）

**两条路径怎么选（本节 vs 下一节 5.2.3）**：

| | 本节：`query_by_embedding`（p163-164） | 下节：Cypher + `Neo4jDynamicDocumentRetriever`（p164-168） |
|---|---|---|
| 谁执行查询 | **document store** | **Cypher**（`CALL db.index.vector.queryNodes`）+ Haystack `Pipeline` |
| 能返回什么 | 只有当初写进 meta 的 `title` / `overview` | **可随 Cypher 返回 title、overview、cast、genres、score** |
| 能否加过滤 | 基本只能调 `top_k` | 可在 Cypher 里加 `WHERE`（上映年份、类型等） |
| 代码量 | 最少 | 要搭 `Pipeline` + `add_component` + `connect` |

> [!warning] 四个易错点
> 1. **"without Cypher" 指的是你不用亲手写 Cypher，不是不用 Neo4j**。原书用的措辞是 "vector search **without Cypher**"，查的仍是 5.2.1 建的 `overview_embeddings` 索引（**"底层是否仍走该索引"属笔者的理解，PDF 原文只写了 without Cypher**）。
> 2. **纯 Haystack 路径拿不到图上的关联数据**：能拿到的只有当初写入 document store 的 `title` / `overview`；**cast、genres 这类图数据必须回头走 Cypher**，见 5.2.3。
> 3. **维度不匹配会直接报错**：`text-embedding-ada-002` 产出 1536 维，索引的 `vector.dimensions: 1536` 必须与之对齐。
> 4. **分数量纲别跨章比较**：这里的 `doc.score` 是**向量索引算出的相似度**（第 5 章样例 0.98 / 0.96 / 0.94），与 2.3.1 里 **DPR 点积的 80.8264** 完全不是一回事。

##### 5.2.3 Running a vector search query using Cypher and Haystack（p164）

**为什么要用 Cypher 版本（原书对比，p165）**：
> 与"直接用 Haystack 查询向量索引"不同，这种做法**结合了 Cypher 的灵活性**，可以返回更复杂的数据，例如**电影元数据（如演员表和类型）与嵌入一起**返回，同时**仍保持向量相似度搜索的效率**。

**三步流程（原书编号，p165）**：

1. **Embed the query using `OpenAITextEmbedder`**：把用户的文本查询（如一段电影剧情）转成高维向量嵌入
2. **Search using Neo4j and Cypher**：用 Cypher 把查询嵌入与 Neo4j 向量索引中存储的电影剧情嵌入做比较，检索相似电影
3. **Return enriched data**：为每条结果取的额外信息——**title、overview、cast、genres、score（相似度）**

**完整实现（原样保留，p165-168）**：

```python
# 1. Define the Cypher query
cypher_query = """
    CALL db.index.vector.queryNodes("overview_embeddings", $top_k, $query_embedding)
    YIELD node AS movie, score
    MATCH (movie:Movie)
    RETURN movie.title AS title, movie.overview AS overview, score
"""

# 2. Generate the query embedding
text_embedder = OpenAITextEmbedder(
    api_key= Secret.from_env_var("OPENAI_API_KEY"),
    model="text-embedding-ada-002"
)

# 3. Run the vector search using the Haystack pipeline
#    query_embedder generates embeddings from the user query
#    retriever runs the Cypher query on Neo4j using the query embedding
#    and returns the most similar movies
retriever = Neo4jDynamicDocumentRetriever(
    client_config=client_config,
    runtime_parameters=["query_embedding"],
    compose_doc_from_result=True,
    verify_connectivity=True,
)
pipeline = Pipeline()
pipeline.add_component("query_embedder", text_embedder)
pipeline.add_component("retriever", retriever)
pipeline.connect(
    "query_embedder.embedding", "retriever.query_embedding"
)
result = pipeline.run(
    {
        "query_embedder": {"text": query},
        "retriever": {
            "query": cypher_query,
            "parameters": {
                "index": "overview_embeddings", "top_k": 3
            },
        },
    }
)

# 4. Display the results
# Extracting documents from the retriever results
documents = result["retriever"]["documents"]
for doc in documents:
    # Extract title and overview from document metadata
    title = doc.meta.get("title", "N/A")
    overview = doc.meta.get("overview", "N/A")
    # Extract score from the document
    score = getattr(doc, "score", None)
    score_display = f"{score:.2f}" if score is not None else "N/A"
    # Print the title, overview, and score (or N/A for missing score)
    print(
         f"Title: {title}\nOverview: {overview}\n"
         f"Score: {score_display}\n{'-'*40}\n"
    )
```

**Haystack 组件与连线（默写级）**：

| 组件名 | 类型 | 角色 |
|---|---|---|
| `query_embedder` | `OpenAITextEmbedder` | 把用户 query 转成 embedding |
| `retriever` | **`Neo4jDynamicDocumentRetriever`** | 用查询嵌入在 Neo4j 上跑 Cypher，返回最相似的电影 |
| 连线 | `pipeline.connect("query_embedder.embedding", "retriever.query_embedding")` | **把嵌入器的输出接到检索器的输入** |

**`Neo4jDynamicDocumentRetriever` 的四个构造参数**：

| 参数 | 值 | 说明 |
|---|---|---|
| `client_config` | `client_config` | Neo4j 连接配置 |
| `runtime_parameters` | **`["query_embedding"]`** | 声明运行时注入的参数名 |
| `compose_doc_from_result` | **`True`** | 从查询结果自动组装 Haystack Document |
| `verify_connectivity` | **`True`** | 启动时校验连通性 |

**运行参数**：`{"index": "overview_embeddings", "top_k": 3}`

**"Cypher + Haystack"的三个好处（原书列举，p167-168，必背）**：

| 好处 | 说明 |
|---|---|
| **Cypher 的灵活性** | 不仅能查询嵌入，还能**检索额外的基于图的信息**，例如 **cast、genres，以及实体之间的关系** |
| **结果更丰富（Enriched results）** | 除了最相似的电影，还能**轻松扩展查询**去取相关元数据（**演员、类型、评分**），或用**额外过滤条件**（**发行年份、类型**）精化搜索 |
| **为大图优化** | **Neo4j 的向量索引**允许对具有复杂关系的大数据集做高效查询；**Haystack 的嵌入模型**提供对电影剧情的准确理解 |

##### 5.2.4 Example use case（p168）

**查询**：`A hero must save the world from destruction`

**返回结果（原样保留，含分数）**：

```
Title: The Matrix
Overview: A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers.
Score: 0.98
----------------------------------------
Title: Inception
Overview: A thief who steals corporate secrets through dream-sharing technology is given the inverse task of planting an idea into the mind of a CEO.
Score: 0.96
----------------------------------------
Title: The Dark Knight
Overview: Batman raises the stakes in his war on crime, with the help of Lieutenant Jim Gordon and District Attorney Harvey Dent.
Score: 0.94
----------------------------------------
```

> [!note] 核心结论（原书 p168）
> 这个 pipeline **结合了两者的最佳部分**——**通过向量嵌入做相似度搜索** + **用 Cypher 做图查询的丰富数据能力**——从而支持对电影这类大型数据集做强大而灵活的搜索。
> 注意分数是**余弦相似度 0.94~0.98**，量级与第 2 章的余弦示例（0.7777 / 0.9054）一致，而**与第 2 章的点积示例（80.8264）不可比**。

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch5/vector_search.py

#### 5.3 Building powerful search experiences（p170）

##### 5.3.1 Building a search-driven chatbot with Gradio and Haystack（p170）

- 集成 **Gradio** 构建由 Haystack 和 Neo4j 驱动的**交互式聊天界面**。
- 聊天机器人允许用户输入查询 → **触发对存储在 Neo4j 中的电影嵌入做向量搜索** → 返回详细响应，包括**电影标题、剧情简介和相似度分数**。

##### 5.3.2 Setting up a Gradio interface（p170）

```bash
pip install gradio
```

> [!note] 版本（原书 Note，p171）
> 本章的脚本在 **Gradio v 5.23.1** 下工作正常。

```python
import gradio as gr

# Define the Gradio chatbot interface
def chatbot(user_input):
    return perform_vector_search_cypher(user_input)

# Create Gradio interface
chat_interface = gr.Interface(
    fn=chatbot,
    inputs=gr.Textbox(
        placeholder="What kind of movie would you like to watch?",
        lines=3,
        label="Your movie preference"
    ),
    outputs=gr.Textbox(
        label="Recommendations",
        lines=12
    ),
    title="AI Movie Recommendation System",
    description="Ask me about movies! I can recommend movies based on your preferences.",
    examples=[
        ["I want to watch a sci-fi movie with time travel"],
        ["Recommend me a romantic comedy with a happy ending"],
        ["I'm in the mood for something with superheroes but not too serious"],
        ["I want a thriller that keeps me on the edge of my seat"],
        ["Show me movies about artificial intelligence taking over the world"]
    ],
    flagging_mode="never"
```

**Gradio 界面配置清单**：

| 项 | 值 |
|---|---|
| `fn` | `chatbot` → 调用 `perform_vector_search_cypher(user_input)` |
| 输入 | `gr.Textbox`，placeholder = `What kind of movie would you like to watch?`，`lines=3`，label = `Your movie preference` |
| 输出 | `gr.Textbox`，label = `Recommendations`，`lines=12` |
| `title` | **`AI Movie Recommendation System`** |
| `description` | `Ask me about movies! I can recommend movies based on your preferences.` |
| `examples` | 5 条（见代码） |
| `flagging_mode` | **`"never"`**（禁用标记功能） |

##### 5.3.3 Integrating with Haystack and Neo4j（p172）

```python
# Conversational chatbot handler using Cypher-powered search and Haystack
def perform_vector_search(query):
    print("MESSAGES RECEIVED:", user_input)
    cypher_query = """
        CALL db.index.vector.queryNodes("overview_embeddings", $top_k, $query_embedding)
        YIELD node AS movie, score
        MATCH (movie:Movie)
        RETURN movie.title AS title, movie.overview AS overview, score
    """
    # Embedder
    embedder = OpenAITextEmbedder(
        api_key=Secret.from_env_var("OPENAI_API_KEY"),
        model="text-embedding-ada-002"
    )
    # Retriever
    retriever = Neo4jDynamicDocumentRetriever(
        client_config=client_config,
        runtime_parameters=["query_embedding"],
        compose_doc_from_result=True,
        verify_connectivity=True,
    )
    # Pipeline
    pipeline = Pipeline()
    pipeline.add_component("query_embedder", embedder)
    pipeline.add_component("retriever", retriever)
    pipeline.connect(
        "query_embedder.embedding", "retriever.query_embedding"
    )
```

> [!warning] 原书代码缺陷（必须标注）
> 上面的函数定义是 `def perform_vector_search(query):`，但函数体第一行却是 `print("MESSAGES RECEIVED:", user_input)` —— **引用了未定义的变量 `user_input`**，且函数**缺少 `return`**。
> 而 5.3.2 里 Gradio 调用的又是 **`perform_vector_search_cypher(user_input)`** —— **另一个名字的函数**。
> 同时，该代码块**建好了 pipeline 却没有 `pipeline.run(...)`**。
> **原书此处代码片段不完整且函数名/变量名前后不一致，PDF 原文如此。** 完整可运行版请参照仓库 `ch5/search_chatbot.py`。

##### 5.3.4 Connecting Gradio to the full pipeline（p174）

```python
# Main function to orchestrate the entire process
def main():
    # Step 1: Create or reset vector index in Neo4j AuraDB
    create_or_reset_vector_index()
    # Step 2: Launch Gradio chatbot interface
    chat_interface.launch()
if __name__ == "__main__":
    main()
```

**运行**：

```bash
python search_chatbot.py
```

Gradio 界面会在浏览器中启动，可实时交互。示例查询（p174-175）：

> `"Tell me about a hero who saves the world."`

聊天机器人会**基于向量搜索**返回与该查询相似的电影剧情。

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch5/search_chatbot.py

> [!note] 阶段成果（p177）
> 我们已用 Gradio + Haystack + Neo4j 构建了一个**功能完整的搜索驱动聊天机器人**。
> 它利用存储在 Neo4j 中的嵌入执行**高级向量搜索**，以**从 Neo4j 检索有意义的电影标题和演员**的形式，向用户返回上下文相关的结果。

##### Running the chatbot（p174）

**怎么跑（原书原文，p174）**：

```bash
python search_chatbot.py
```

Gradio 界面会在浏览器中启动，**实时**交互。示例查询（p174-175）：

> `"Tell me about a hero who saves the world."`

聊天机器人会**基于向量搜索**，返回与这句查询相似的电影剧情。

**一次 `python search_chatbot.py` 到底发生了什么（把 5.3.1–5.3.4 串起来）**：

| 顺序 | 环节 | 出处 |
|---|---|---|
| 1 | `main()` 先执行 `create_or_reset_vector_index()` —— **DROP 旧索引 → CREATE 新索引** | 5.2.1（p161-162）+ 5.3.4（p174） |
| 2 | 再执行 `chat_interface.launch()` —— 拉起 Gradio 界面 | 5.3.4（p174） |
| 3 | 用户在界面输入 → `perform_vector_search_cypher()` → `Neo4jDynamicDocumentRetriever` 做相似检索 | 5.3.4（p174） |
| 4 | 结果回填到聊天界面 | 5.3.2 – 5.3.4 |

```python
# Main function to orchestrate the entire process（原书 p174 代码块）
def main():
    # Step 1: Create or reset vector index in Neo4j AuraDB
    create_or_reset_vector_index()
    # Step 2: Launch Gradio chatbot interface
    chat_interface.launch()
if __name__ == "__main__":
    main()
```

> [!warning] 四个易错点
> 1. **每次启动都重建一遍向量索引**。`main()` 第一步就是 `create_or_reset_vector_index()`，而它内部是 `DROP INDEX overview_embeddings IF EXISTS` + `CREATE VECTOR INDEX overview_embeddings IF NOT EXISTS`。这意味着**启动是有等待成本的**（索引要重建并达到 online 状态），**生产环境不该让进程每次启动都重建索引**。（此结论由 5.2.1 的代码本身推出，原书未明示该风险。）
> 2. **跑起来之前必须先跑过 5.1 的嵌入写入**。没有 `m.embedding`，索引就是空的 —— 界面照常起来，但查不出任何东西。
> 3. **缺 `OPENAI_API_KEY` 直接失败**：`OpenAITextEmbedder` 用 `Secret.from_env_var("OPENAI_API_KEY")` 取 key，环境变量没设就不是"查不到"，而是报错。
> 4. **端口**：本地开发跑 Gradio 默认端口（7860）；第 12 章容器化时 `EXPOSE 8080` **只是声明**，应用必须真的监听 8080（配合 `gcloud run deploy --port=8080`）。

> [!note] 原书 Note（p175）
> 以上都是**代码片段**。完整版本见
> https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch5/search_chatbot.py

> [!tip] 到这里攒出来的成果 + 下一步
> 成果：用 **Gradio + Haystack + Neo4j** 拼出了一个**功能完整的搜索驱动聊天机器人** —— 它用 Neo4j 中存储的嵌入做**高级向量搜索**，以**从 Neo4j 检素有意义的电影片名与演员**的形式给用户返回上下文相关的结果。
> 下一步（5.4）就是调优三件事：**换嵌入模型、优化 Neo4j 查询、改进响应展示**。

#### 5.4 Fine-tuning your Haystack integration（p175）

本节三类优化：**① 换嵌入模型；② 优化 Neo4j 查询；③ 改进响应展示**。

##### 5.4.1 Experimenting with different embedding models（p176）

**模型演进与成本对比（原书给出，必背）**：

| 模型 | 状态 | 评价 |
|---|---|---|
| **`text-embedding-ada-002`** | **本章使用** | 自发布以来在广泛任务上**可靠且高性能** |
| **`text-embedding-3-small`** | OpenAI 新推出 | **在多语言与英语任务上结果更好**，同时**比 ada-002 便宜最多 5 倍（up to five times more cost-effective）** |
| **`text-embedding-3-large`** | OpenAI 新推出 | 同上（性能与成本效率均有显著提升） |

> [!note] 原书的明确建议（p176）
> 本书**为了保持一致性没有换模型**，但实现类似流水线的读者**可以考虑使用 `text-embedding-3-small`**，以**在不牺牲性能的前提下提升效率**——**尤其当嵌入生成是频繁或大规模操作的时候**。

**切换模型的代码**：

```python
embedder = OpenAITextEmbedder(
    api_key=Secret.from_env_var("OPENAI_API_KEY"),
    model="text-embedding-babbage-001"  # Experiment with different models
)
```

> [!warning] 换模型的连锁反应（必记）
> 换成 `text-embedding-3-small` / `3-large` 后，**向量索引的 `vector.dimensions` 必须同步修改**（ada-002 是 1536；3-small 是 1536、3-large 是 3072），并且**必须重新生成全部嵌入、重建索引**。原书在此处**没有提醒这一点**，是其疏漏。

##### 5.4.2 Optimizing Neo4j for faster queries（p177）

**① Indexing additional properties**：

```python
def create_additional_indexes():
    with driver.session() as session:
        session.run("CREATE INDEX IF NOT EXISTS movie_title_index FOR (m:Movie) ON (m.title)")
        session.run("CREATE INDEX IF NOT EXISTS movie_tmdbId_index FOR (m:Movie) ON (m.tmdbId)")
        print("Additional indexes created successfully")
```

> [!note] 为什么还要额外索引
> 当搜索**不只是基于嵌入**时（例如**按标题过滤**或**按 tmdbId 取某部特定电影**），这些索引能优化查找。
> 注意：`tmdbId` 在第 4 章已经建了**唯一约束**（`unique_tmdb_id`），这里再建普通索引——**约束本身已自带索引，此索引有冗余之嫌**，原书未说明。

**② Logging and analyzing queries**：

```python
import logging
logging.basicConfig(filename='chatbot_queries.log', level=logging.INFO)
def log_query(query):
    logging.info(f"User query: {query}")
```

**作用（原书 p178）**：
> 日志帮助你**追踪最常见的搜索模式**。基于用户查询日志及其分析，你可以**调整索引策略、优化 retriever，或微调嵌入模型**以获得更好的准确性。
> 每次用户输入查询都会被记录下来供将来分析。你可以分析这些日志，**做出有依据的系统调整，确保系统随时间变得更灵敏、更准确**。

#### 5.5 Summary（p179）

- 本章成功构建了一个**功能完整的搜索驱动聊天机器人**，集成了 **Gradio、Haystack 和 Neo4j**。
- 先用 **OpenAI 模型生成的电影嵌入**丰富 Neo4j 图，启用高级向量搜索功能。
- 然后把 **Haystack 连接到 Neo4j**，对存储在图中的嵌入执行相似度搜索。
- 最后用 **Gradio** 包装出用户友好的聊天界面，能**基于用户查询动态检索电影详情（如标题和演员）**。
- → 下一章：**高级搜索能力与搜索优化**，以及**大图的查询优化**。

### 第 6 章 Exploring Advanced Knowledge Graph Capabilities with Neo4j（p180）

> [!abstract] 本章主线
> 从"能搜"到"搜得好、撑得住"：**上下文感知搜索（多跳）→ 动态过滤 → 图推理（多关系类型 + 路径查询）→ 规模化（查询优化/缓存/向量索引/水平扩展）→ 监控与运维**。
> 本章是 Part 2 的收尾，也是全书**工程化程度最高**的一章（含 Kubernetes Deployment YAML）。

本章主题（p180）：

1. Exploring advanced Haystack functionalities for knowledge exploration
2. Graph reasoning with Haystack
3. Scaling your Haystack and Neo4j integration
4. Best practices for maintaining and monitoring your AI-powered search system

#### 6.0 Technical requirements（p181）

| 项 | 要求 |
|---|---|
| **Neo4j** | **v5.x 或更高**，https://neo4j.com/download/ |
| **Haystack** | 原书声明 **v1.x**，安装见 https://docs.haystack.deepset.ai/docs/installation |
| **Python** | **v3.8 或更高** |
| **OpenAI API key** | https://platform.openai.com/signup → https://platform.openai.com/api-keys |
| 前置数据 | **Neo4j 实例必须已加载 Ch4 的数据 + Ch5 的嵌入** |

> [!warning] 版本矛盾（必须标注，重要）
> 本章 p181 声明使用 **Haystack (v1.x)**，但：
> ① 上一章（Ch5）明确声明 **Haystack v2.5.0** 并安装的是 **`haystack-ai`**（v2 的包名）；
> ② 本章代码用的 **`Pipeline()` + `add_component()` + `connect()` + `runtime_parameters`** 全部是 **Haystack 2.x 的 API**（v1 的写法是 `Pipeline()` 加 `add_node`，且没有 `Neo4jDynamicDocumentRetriever` 这类组件）；
> ③ 本章代码目录是 `ch6`，但 Ch5 前述笔误曾让读者去 `ch6`。
> **结论：本章标注的 "v1.x" 应为笔误，实际代码属于 Haystack 2.x。照录原文并标注。**

> [!warning] 同样的费用提醒（p181）
> **免费层 API key 在大多数用例下无法工作**，需要**有效的付费 OpenAI 订阅**。
> 若已按前面章节完成配置，可跳过这些要求。

代码仓库：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/tree/main/ch6

#### 6.1 Exploring advanced Haystack functionalities for knowledge exploration（p182）

**目标（p182）**：从第 5 章的**基础相似度匹配**升级为**对图中知识做更细致、多层次的探索**——从简单的基于检索的嵌入，走向**基于上下文的推理**和**针对特定用例优化的搜索**。

##### 6.1.1 Context-aware search（p182）

**做法（p183）**：在上一章"连接 Haystack 到 Neo4j 做高级向量搜索"的嵌入方法基础上，**把跨越 Neo4j 图的多跳推理与 Haystack 的相似度搜索能力集成起来**。

> 这让搜索引擎**在遍历节点间多个关系的同时利用先进的基于 AI 的检索方法**。
> 不是简单地基于直接匹配检索节点或文档，而是**利用 Haystack 探索相关节点之间的路径**，**增加上下文层次并揭示更深层的洞察**。
> **基于图的推理 + 相似度理解**的结合，带来更智能、更相关的搜索结果。

**多跳检索实现（原样保留，p183-185）**：

```python
def fetch_multi_hop_related_movies(title):
    query = """
    MATCH (m:Movie {title: $title})<-[:DIRECTED]-(d:Director)-[:DIRECTED]->(related:Movie)
    RETURN related.title AS related_movie, related.overview AS overview
    """
    with driver.session() as session:
        result = session.run(query, title=title)
        documents = [
            {
                "content": record["overview"],
                "meta": {"title": record["related_movie"]}
            }
            for record in result
        ]
    return documents

def perform_similarity_search_with_multi_hop(query, movie_title):
    # Fetch multi-hop related movies from Neo4j
    multi_hop_docs = fetch_multi_hop_related_movies(movie_title)
    if not multi_hop_docs:
        print(f"No related movies found for {movie_title}")
        return
    # Write these documents to the document store
    document_store.write_documents(multi_hop_docs)
    # Generate embedding for the search query (e.g., "time travel")
    query_embedding = text_embedder.run(query).get("embedding")
    if query_embedding is None:
        print("Query embedding not created successfully.")
        return
    # Perform vector search only on the multi-hop related movies
    similar_docs = document_store.query_by_embedding(
        query_embedding, top_k=3
    )
    if not similar_docs:
        print("No similar documents found.")
        return
    for doc in similar_docs:
        title = doc.meta.get("title", "N/A")
        overview = doc.meta.get("overview", "N/A")
        score = doc.score
        print(
            f"Title: {title}\nOverview: {overview}\n"
            f"Score: {score:.2f}\n{'-'*40}"
        )
    print("\n\n")
```

**这个模式的本质（默写级）**：

| 步骤 | 动作 |
|---|---|
| 1 | **图多跳**：`(:Movie{title})<-[:DIRECTED]-(:Director)-[:DIRECTED]->(:Movie)` —— 找出**同一导演**的其他电影 |
| 2 | 把这些电影的 `overview` 写成 Haystack Document 并**写入 document_store** |
| 3 | **只在这个"多跳候选集"内**做向量相似度搜索（`top_k=3`） |

> [!note] 核心考点：这就是"图过滤 + 向量排序"的两阶段检索
> **图负责缩小候选集（结构化约束），向量负责在候选集内排序（语义相关性）。**
> 这与第 2 章的 "retriever → reader" 两阶段异曲同工，但第一阶段换成了**图遍历**而非向量召回。

> [!warning] 原书自曝的限制（p185，必记）
> 由于我们**只导入了原始数据集的一小部分**，数据里**没有一对多关系**。当某导演执导了多部电影时，搜索**很可能输出 `No related movies found for Inception`**。
> 原书建议：**升级到 AuraDB Professional 或 AuraDB Business Critical（或用 Neo4j Desktop 版本）后导入完整数据集**，再看多跳推理的效果。
> **这是一个重要的实操提示：AuraDB Free 的容量限制会让多跳示例"跑不出结果"。**

> [!note] 原书 Note（p183）
> title 是作为 `title` 变量的值在主程序中传入的。

##### 6.1.2 Dynamic search queries with flexible search filters（p185）

**知识图谱的一大优势**：**能够在搜索查询期间动态应用过滤器**。

```python
def perform_filtered_search(query):
    pipeline = Pipeline()
    pipeline.add_component("query_embedder", text_embedder)
    # pipeline.add_component("retriever", retriever)
    pipeline.add_component(
        "retriever",
        Neo4jEmbeddingRetriever(document_store=document_store)
    )
    pipeline.connect(
        "query_embedder.embedding", "retriever.query_embedding"
    )
    result = pipeline.run(
        data={
            "query_embedder": {"text": query},
            "retriever": {
                "top_k": 5,
                "filters": {
                    "field": "release_date", "operator": ">=",
                    "value": "1995-11-17"
                },
            },
        }
    )
    # Extracting documents from the retriever results
    documents = result["retriever"]["documents"]
    for doc in documents:
        # Extract title and overview from document metadata
        title = doc.meta.get("title", "N/A")
        overview = doc.meta.get("overview", "N/A")
        # Extract score from the document (not from meta)
        score = getattr(doc, "score", None)
        # Format score if it exists, else show "N/A"
        score_display = f"{score:.2f}" if score is not None else "N/A"
        # Print the title, overview, and score (or N/A for missing score)
        print(
            f"Title: {title}\nOverview: {overview}\n"
            f"Score: {score_display}\n{'-'*40}\n"
        )
```

**关键参数**：

| 项 | 值 |
|---|---|
| retriever | **`Neo4jEmbeddingRetriever(document_store=document_store)`**（注意：与 Ch5 的 `Neo4jDynamicDocumentRetriever` 不同） |
| `top_k` | **`5`** |
| filters | `{"field": "release_date", "operator": ">=", "value": "1995-11-17"}` |

> [!note] 过滤器的价值（原书 p187-188）
> 通过加入这些过滤器，你可以**对特定字段施加约束**——例如**只显示某个日期之后的文档**，或**按 category 或 rating 这类特定属性过滤**。
> 这让搜索结果**收窄到对用户最相关的内容**，有效增强搜索功能。用这种方法，你可以**轻松扩展或修改过滤器以适应不同需求**。

##### 6.1.3 Search optimization: tailoring search for specific use cases（p188）

```python
def perform_optimized_search(query, top_k):
       optimized_results = document_store.query_by_embedding(
            query_embedding=text_embedder.run(query).get("embedding"),
            top_k=top_k
        )
    for doc in optimized_results:
        title = doc.meta["title"]
        overview = doc.meta.get("overview", "N/A")
        print(f"Title: {title}\nOverview: {overview}\n{'-'*40}")
```

> [!note] 原书的明确说明（p188-189，必记）
> 这段代码展示的是**调整 `top_k` 这类参数来微调搜索查询返回的 top 结果数量——而不是微调模型本身**。
> **`top_k` 参数决定基于向量相似度检索多少条 top 结果。**（"not the model itself"——别把参数调优和模型微调搞混。）

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch6/beyond_basic_search.py

#### 6.2 Graph reasoning with Haystack（p189）

**动机（p189）**：传统搜索方法基于**文本相似性**检索结果；**图推理**允许你**利用知识图谱中实体之间丰富的关系**来揭示更深层的洞察。

> 通过把 **Haystack 的相似度理解**与 **Neo4j 中的结构化数据**结合，你可以执行**更复杂的查询**——**遍历多个连接、揭示隐藏模式、解锁上下文丰富的洞察**。

##### 6.2.1 Traversing multiple relationships to reveal hidden insights（p190）

**用途（p190）**：
> 图遍历帮助发现实体间的连接，而**跨多种关系、多种关系类型的遍历**能揭示知识图谱中的**隐藏模式**。
> 通过在 Neo4j 中跨各种路径移动——无论是在**电影、演员、导演还是类型**之间——你可以生成**超越直接关系的更深洞察**。
> 这种**多步遍历**让你以基础搜索做不到的方式探索数据，揭示**否则可能被忽略的连接**。

**示例目标**：找出与 **Jurassic Park** **既有相同演员又有相同导演**的电影，从而不仅发现直接合作，也发现**间接连接**。

**完整实现（原样保留，p190-192）**：

```python
def fetch_multi_hop_related_movies(title):
    query = """
    MATCH (m:Movie {title: $title})<-[:ACTED_IN|DIRECTED]-(p)-
        [:ACTED_IN|DIRECTED]->(related:Movie)
    WITH related.title AS related_movie, p.name AS person,
         CASE
            WHEN (p)-[:ACTED_IN]->(m) AND (p)-[:ACTED_IN]->(related) THEN 'Actor'
            WHEN (p)-[:DIRECTED]->(m) AND (p)-[:DIRECTED]->(related) THEN 'Director'
            ELSE 'Unknown Role'
         END AS role,
         related.overview AS overview, related.embedding AS embedding
     RETURN related_movie, person, role, overview, embedding
    """
    with driver.session() as session:
        result = session.run(query, title=title)
        documents = []
        for record in result:
            documents.append(
                Document(
                    content=record.get("overview", "No overview available"),  # Store overview in content
                    meta={
                        "title": record.get("related_movie", "Unknown Movie"),  # Movie title
                        "person": record.get("person", "Unknown Person"),       # Actor/Director's name
                        "role": record.get("role", "Unknown Role"),              # Actor or Director
                        "embedding": record.get("embedding", "No embedding available")  # Retrieve the precomputed embedding
                    },
                )
            )
    return documents
```

**Cypher 语法要点（必背）**：

| 语法 | 说明 |
|---|---|
| **`[:ACTED_IN\|DIRECTED]`** | **关系类型的"或"匹配**（管道符分隔） |
| `WITH ... CASE ... END AS role` | 用 **CASE 表达式**在遍历时**判定这个人是演员还是导演** |
| `WHEN (p)-[:ACTED_IN]->(m) AND (p)-[:ACTED_IN]->(related) THEN 'Actor'` | **两端都是 ACTED_IN** ⟹ 演员 |
| `WHEN (p)-[:DIRECTED]->(m) AND (p)-[:DIRECTED]->(related) THEN 'Director'` | **两端都是 DIRECTED** ⟹ 导演 |
| `ELSE 'Unknown Role'` | 兜底 |
| `related.embedding AS embedding` | **直接取出预计算的嵌入**，避免回查 |

> [!note] 关键设计：把 embedding 放进 meta
> 查询结果里**直接把 `related.embedding` 取出来存进 Document 的 meta**，标注为 "Retrieve the precomputed embedding"。
> 这样后续做相似度重排时就**不必再回 Neo4j 或再调 OpenAI**。

> [!warning] 与 Ch4 建模的不一致
> Ch4 用的是**统一 `Person` 节点**；本节 Cypher 里 `p` **没有标签**（`(p)`），但取的是 **`p.name`**，而 Ch4 的 cast 归一化字段名是 `name`（`normalized_cast.csv` 里有 `name`）。**基本一致，可用。**
> 但 Ch4 的关系方向是 `(:Person)-[:ACTED_IN]->(:Movie)`，本节写的是 `(m:Movie)<-[:ACTED_IN|DIRECTED]-(p)` —— **方向一致**（Person 指向 Movie）。✓

##### 6.2.2 Unlocking insights through path queries（p192）

**路径查询示例（原样保留，p192）**：

```cypher
MATCH path = (m1:Movie {title: "Inception"})-[:ACTED_IN*3]-(m2:Movie)
RETURN m1.title, m2.title, path
```

**原书解读（p192）**：这个查询找出 **Inception 与另一部电影如何通过共同演员连接，跨越三层关系**。

> [!info] 建议复习原书图表：第 193 页 - 图 6.1（Illustration of a three-hop path traversal in a movie graph）
> 一句话概括：从 **Inception** 出发，经 **Actor A** 连到 **Movie B**，再经 **Actor B** 连到 **Movie C**，每一跳都实现"电影→演员"或"演员→电影"的转换，构成**三跳无向遍历**；
> 核心结论：**多跳推理能揭示更深、更间接的关系**，对**内容发现、[[推荐系统]]、协作网络分析**这类应用极有价值。

**语法要点**：

- `-[:ACTED_IN*3]-`：**可变长 3 跳**，且**无方向**（ undirected traversal）
- `MATCH path = ...` + `RETURN path`：**把整条路径作为结果返回**

完整代码：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/blob/main/ch6/graph_reasoning.py

> [!note] 阶段成果（p194）
> 通过结合 **Neo4j 的图推理**与 **Haystack 的相似度理解**，我们已经能够捕获数据中**有意义的连接**，例如**电影与演员之间的关系、理解多跳导演合作、揭示实体之间的复杂路径**。

#### 6.3 Scaling your Haystack and Neo4j integration（p194）

四类手段：**查询优化、缓存策略、索引改进、基础设施扩展**。

##### 6.3.1 Optimizing Neo4j queries for large graphs（p194）

**三条技巧（原书列举）**：

**① 使用索引与约束（p194-195）**：

```cypher
CREATE INDEX FOR (m:Movie) ON (m.title);
CREATE INDEX FOR (p:Person) ON (p.name);
```

> 确保常被查询的属性（如 `title` 和 `name`）**被索引**。索引**加速节点查找并使遍历更高效**。

**② 用 PROFILE / EXPLAIN 分析并优化查询（p195）**：

```cypher
PROFILE MATCH (m:Movie {title: "Inception"}) RETURN m;
```

> 使用 Neo4j 的 **PROFILE 或 EXPLAIN** 关键字分析查询性能。这帮助你**理解查询的哪些部分在拖慢速度，以及在哪里可以优化**。
> （呼应第 3 章 p101 的 Note：profiling 是理解查询如何工作的最好方式。）

**③ 尽早限制结果（Limit Results Early，p195）**：

```cypher
MATCH (m:Movie)-[:ACTED_IN]->(a:Actor) RETURN m.title LIMIT 10;
```

> 如果处理大结果集，**在查询早期就限制返回的节点数量**，**避免过度取数据（over-fetching）**。

##### 6.3.2 Caching embeddings and query results（p195）

**两类缓存**：

| 缓存对象 | 做法 | 收益 |
|---|---|---|
| **Cache embeddings** | 把 Haystack 生成的嵌入存在 **Neo4j** 或独立缓存层（如 **Redis**） | **避免为高频查询重新计算嵌入**（省 OpenAI 调用费） |
| **Cache query results** | 对频繁执行的 Neo4j 查询，把结果缓存在**内存**、**Redis** 或 **Memcached** | **降低 Neo4j 负载**，热门查询直接返回缓存 |

**嵌入缓存代码（原样保留，p196）**：

```python
# Example of caching embeddings
embedding_cache = {}  # Simple in-memory cache, replace with Redis for larger setups
def get_cached_embedding(query):
    if query in embedding_cache:
        return embedding_cache[query]
    else:
        embedding = text_embedder.run(query).get("embedding")
        embedding_cache[query] = embedding
        return embedding
```

**查询结果缓存代码（原样保留，p196）**：

```python
# Example using a Redis cache for Neo4j query results
import redis
cache = redis.Redis()
def get_cached_query_result(query):
    cached_result = cache.get(query)
    if cached_result:
        return cached_result
    else:
        # Run the query against Neo4j
        result = run_neo4j_query(query)
        cache.set(query, result)
        return result
```

##### 6.3.3 Efficient use of vector indexing（p197）

**① 为高性能配置向量索引（再次给出完整语句，p197）**：

```cypher
CREATE VECTOR INDEX overview_embeddings IF NOT EXISTS
FOR (m:Movie) ON (m.embedding)
OPTIONS {
    indexConfig: {
        `vector.dimensions`: 1536,
        `vector.similarity_function`: 'cosine'
    }
}
```

**② 批量写操作（p197）**：

```python
document_store.write_documents(embeddings_list, batch_size=100)
# Batch size optimized for performance
```

> 写入大量嵌入到 Neo4j 时，**使用批量操作以减少单次写入的开销**。批次大小 **`batch_size=100`**。

##### 6.3.4 Load balancing and horizontal scaling（p197-199）

| 手段 | 说明 |
|---|---|
| **Scale Neo4j** | 利用 **Neo4j AuraDB 或 Neo4j 集群**，把数据库负载**分布到多个实例**，增强**读写能力**。对需要**快速数据检索与处理**的应用尤其有益 |
| **Load balance Haystack** | 用**负载均衡器**把 incoming 搜索查询分发到**多个 Haystack 实例**，**防止单个实例被压垮**，保持一致性能与**高可用** |
| **Use Kubernetes** | 在 **Kubernetes** 上以**容器化实例**部署 Haystack，通过**调整副本数**轻松扩展。K8s **动态编排这些副本**，确保资源与需求对齐，系统能高效应对**使用峰值** |

**Kubernetes Deployment 示例（原样保留，p198-199）**：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: haystack-deployment
spec:
  replicas: 3  # Number of replicas to scale based on traffic
  selector:
    matchLabels:
      app: haystack
  template:
    metadata:
      labels:
        app: haystack
    spec:
      containers:
      - name: haystack
        image: haystack:latest
```

> [!note] 参考博客（原书 Note，p198）
> *Achieve Unrivaled Speed and Scalability with Neo4j*：
> https://neo4j.com/blog/machine-learning/achieve-unrivaled-speed-and-scalability-neo4j/

#### 6.4 Best practices for maintaining and monitoring your AI-powered search system（p200）

**核心观点（p200）**：构建一个强大的 AI 驱动搜索系统只是开始。**定期的性能检查、主动监控和可靠的日志策略**对于**识别瓶颈、预防系统故障、优化资源使用**至关重要。

> [!note] 原书金句（p200）
> **Performance optimization is not a one-time activity.**
> **性能优化不是一次性活动。** 我们需要**持续监控并收集指标**，以识别瓶颈和改进空间。

##### 6.4.1 Monitoring Neo4j and Haystack performance（p200）

| 监控对象 | 手段 |
|---|---|
| **Neo4j monitoring** | 利用 **Neo4j 内置 metrics** 以及与 **Prometheus 和 Grafana** 的集成，来**可视化查询性能并监控系统负载** |
| **Haystack monitoring** | 用 **Grafana 和 Prometheus** 监控 Haystack 的**查询吞吐量、延迟和响应时间** |

**响应时间监控代码（原样保留，p201）**：

```python
# Example: Monitor response time of a query in Haystack
import time
start_time = time.time()
result = retriever.retrieve(query)
end_time = time.time()
response_time = end_time - start_time
print(f"Query response time: {response_time} seconds")
```

##### 6.4.2 Setting up alerts for critical issues（p201）

- **设置自动告警**，确保在**性能问题或系统故障发生时收到通知**。
- 使用 **Prometheus + Alertmanager** 或 **Grafana**，可以为**慢查询、失败的搜索、或负载升高**设置**基于阈值的告警**。
- 示例：**当 Neo4j 查询响应时间超过某个阈值**，或**Haystack 的搜索延迟增长超出可接受范围**时触发告警。
- 文档：https://neo4j.com/docs/operations-manual/current/monitoring/

##### 6.4.3 Implementing a logging strategy（p201）

- **详细的日志**有助于排查问题和理解故障或性能退化的**根本原因**。
- 在 **Haystack 和 Neo4j 两侧都实施日志**，包括记录**查询执行时间、失败、系统资源使用**。
- Neo4j 日志：https://neo4j.com/docs/operations-manual/current/logging/
- Haystack 日志与调试：https://docs.haystack.deepset.ai/docs/debug

##### 6.4.4 Establishing a regular maintenance routine（p202）

| 组件 | 维护内容 | 文档 |
|---|---|---|
| **Neo4j** | **定期重建索引、数据一致性检查、磁盘空间监控** | https://neo4j.com/docs/operations-manual/current/backup-restore/maintenance/ |
| **Haystack** | **监控嵌入质量、按需更新模型、管理 document store 的增长以避免性能退化** | https://docs.haystack.deepset.ai/docs/pipelineoptimization |

> [!note] 收尾结论（p202-203）
> 通过实施这些最佳实践，你确保 AI 搜索系统**保持健壮、可靠，并能适应变化的需求**。
> **主动监控、有效的日志记录和定期维护**让你能**在问题影响性能之前就发现它们**。

#### 6.5 Summary（p203）

- 本章探索了**如何优化 Haystack 与 Neo4j 集成的性能**，并确立了**维护和监控 AI 搜索系统的最佳实践**。
- 学到了**缓存、高效索引、查询优化、扩展基础设施**以处理增长的数据与查询负载的关键策略。
- 强调了**监控系统性能、设置告警、实施可靠日志策略**的重要性。
- → **Haystack 部分到此结束**，下一部分转向 **Spring AI 与 [[LangChain4j]] 与 Neo4j 的集成**，构建复杂的[[推荐系统]]。

---

## Part 3：Building an Intelligent Recommendation System with Neo4j, Spring AI, and LangChain4j（p204）

> [!abstract] Part 3 主线
> 从 **Python/Haystack** 切到 **Java 世界**：用 **[[Spring AI]]** 与 **[[LangChain4j]]** 构建推荐应用。
> 路线：**用 LLM 与 GraphRAG 增强图** → **再用 GDS 算法（[[KNN]] 相似度、[[社区检测]]）进一步增强图** → 交付更好的推荐。
> 原书明确立场：**这些图算法比基础向量搜索是更好的方案**。
> 包含章节：**Chapter 7 / 8 / 9 / 10**。

### 第 7 章 Introducing the Neo4j Spring AI and LangChain4j Frameworks for Building Recommendation Systems（p206）

> [!abstract] 本章主线
> **从 Python 转向 Java**：为什么要用 Java 框架 → Neo4j 的五大扩展能力 → [[推荐系统]]与个性化 → 传统规则引擎的局限 → **[[LangChain4j]] vs [[Spring AI]] 特性对比** → Neo4j GenAI 生态中的推荐架构（图 7.1）。
> 本章**无代码**，是 Part 3 的概念奠基章。**三框架对比表是全书必背。**

**为什么要从 Python 转到 Java（原书 p206 的理由）**：

| 理由 | 原书表述 |
|---|---|
| Python 的定位 | **Python 是数据科学家偏爱的语言框架**，但有些场景需要其他框架 |
| Java 更快 | **Java is faster than Python** |
| 集成能力 | Java **以无缝方式提供到各种数据源的集成** |
| Web 生态 | 与 **Spring Framework** 一起，Java 是**构建基于 Web 的应用最常用的语言** |

**搜索之外的另一面（p206-207）**：
> 我们此前一直在集中利用 LLM 能力构建**智能搜索**应用。但这只是一个方面；**LLM 也可以是构建和使用知识图谱、驱动更好推荐系统的绝佳工具**。

本章主题（p207）：

1. Understanding extended Neo4j capabilities to build intelligent applications
2. Personalizing recommendations
3. Introducing Neo4j's LangChain4j and Spring AI frameworks
4. Overview of an intelligent recommendation system in Neo4j GenAI ecosystem

#### 7.0 Technical requirements（p207）

- **本章没有特定的技术要求**（无代码）。
- Spring 新手：https://spring.io/guides/gs/spring-boot
- 后续章节将使用**带内置 web 框架的 Spring Boot 应用**。
- **Java 17 或 19**（推荐版本）。

#### 7.1 Understanding extended Neo4j capabilities to build intelligent applications（p207）

**立论（p207-208）**：
> 知识图谱为构建**智能搜索应用**提供了很好的上下文，但它们**也可以成为构建个性化推荐应用的绝佳基础**。
> 要从数据中抽取智能、构建**超越基础流程式分析（basic flow-based analytics）**的更好更智能的应用，我们**需要的不仅是图数据库能力**。这正是 Neo4j 作为数据库的能力能帮上忙的地方。

**Neo4j 的五大扩展能力（必背表格）**：

| 能力 | 说明 | 文档 |
|---|---|---|
| **Scalability（可扩展性）** | Neo4j 让我们能构建**大图**，用 **sharding（分片）构建联邦图（federated graphs）**来处理大数据集。它能**随数据增长与业务需求扩展，同时最小化成本** | https://neo4j.com/docs/operations-manual/current/database-administration/composite-databases/concepts/ |
| **Security（安全性）** | Neo4j **通过利用 roles（角色）实现数据安全**。既有**高层级角色**（谁能读写数据库），也提供**更细粒度的安全控制**，定义**基于角色能读哪些数据**。用这种方法，**一个用户可能看到图的一部分，另一个用户基于其被分配的角色看到不同的部分** | https://neo4j.com/docs/operations-manual/current/authentication-authorization/ |
| **Flexible deployment architecture（灵活部署架构）** | Neo4j 的**集群架构**提供多种选项，可**水平扩展**以处理**更高的读量**，并把读**本地化到不同服务器**，从而**即使数据增长也最小化拥有成本** | https://neo4j.com/docs/operations-manual/current/clustering/introduction/ |
| **[[Graph Data Science]] algorithms（图数据科学算法）** | Neo4j GDS 算法**从互联数据中解锁隐藏的洞察**。算法范围从 **pathfinding（寻路）、node similarity（节点相似度）、centrality（中心性）、community detection（社区检测）**，到**机器学习方面**的 **link prediction（链接预测）** 与 **node classification（节点分类）** | https://neo4j.com/docs/graph-data-science/current/ |
| **Vector indexes（向量索引）** | Neo4j 提供**向量索引能力**，**把嵌入建索引以便查找相似节点**，然后**利用图遍历提供更准确的结果** | https://neo4j.com/docs/cypher-manual/current/indexes/semantic-indexes/vector-indexes/ |

> [!note] 核心结论（p209）
> Neo4j 作为图数据库让处理互联数据变得容易，而上述能力**超越了"互联数据"本身**，帮助我们构建**可扩展且复杂的智能应用**。

**延伸阅读：搜索 vs 推荐的区别（原书 Note，p209）**：

- *What's the difference between search and recommendation*：
  https://medium.com/understanding-recommenders/whats-the-difference-between-search-and-recommendation-c32937506a29
- *How are search and recommendations the same, and how are they different?*：
  https://gist.github.com/veekaybee/2cf54ebcbd72aa73bfe482f20866c6ef

#### 7.2 Personalizing recommendations（p210）

**推荐系统的定义（p210）**：
> 推荐系统是一种**基于用户的购买和搜索偏好**向用户推荐产品的应用。
> 这一方面**不仅限于商品摆放**，也用于**医疗诊断与治疗**。例如，推荐可以帮助理解**患者对药物的反应**，以及**什么样的治疗顺序更有效**。

**为什么越来越重要（p210）**：随着数据增长、可供选择的产品增多，**理解用户行为并提供最个性化推荐**的能力变得越来越重要。

##### 7.2.1 构建个性化体验的四个策略（p210-211，必背）

| 策略 | 说明 |
|---|---|
| **Building user profiles（构建用户画像）** | 通过**理解用户行为**来构建自定义用户画像。行为模式可以包括**用户在给定时间周期内进行的交易顺序**、**发生的事件的结果**，以及其他属性如**年龄、种族、性别**。我们可以用这些方面**把用户分到不同的组（segment）**，并**为每个组创建画像** |
| **Provide contextual support（提供上下文支持）** | 一旦有了用户画像，我们应该能为用户提供**更有意义、更具上下文的支持**。这可以是**基于上次购买的产品推荐购买某产品**，或**基于当前治疗阶段和当前症状推荐下一种药物**。这些推荐**不仅考虑最后发生的事件**，还可以**考虑其他用户属性**以提供更直接的支持 |
| **Provide self-service experiences（提供自助体验）** | 除了按需的上下文支持，还可以用推荐提供**更令人满意的自助体验**。**用户应该能够改变推荐要考虑的特征**，从而提供一个**能调整其如何响应用户事件的系统** |
| **Incorporating feedback（纳入反馈）** | 使用前面所有策略，可以纳入**正面和负面反馈**，使系统能**按需适应个体用户的要求** |

##### 7.2.2 个性化推荐的收益清单（p211）

> 个性化推荐提供众多优势，包括：**基于当前浏览推荐下一个产品、基于用户行为提供激励、提升品牌声誉、为患者优化治疗方案、更高效地进行新药营销、改进供应链流程、确定最优配送路线**。
> 这些量身定制的建议使企业能为客户交付**更相关、更有影响力**的体验。

**其他有趣的推荐系统用例（原书给出链接）**：

| 用例 | 链接 |
|---|---|
| 提升销售（boost sales） | https://neo4j.com/developer-blog/graphs-acceleration-frameworks-recommendations/ |
| 管理供应链（manage the supply chain） | https://neo4j.com/developer-blog/supply-chain-neo4j-gds-bloom/ |
| 患者旅程映射（patient journey mapping） | https://www.graphable.ai/blog/patient-journey-mapping/ |

#### 7.3 Limitations of traditional approaches（p212）

##### 7.3.1 什么是规则系统（p212）

**定义**：规则系统是这样一种系统——**决策通过基于所提供的数据输入执行一组规则来做出**。逻辑可以简单，也可以根据需要非常复杂。

**两个例子（原书给出）**：

| 例子 | 规则 |
|---|---|
| 简单规则 | **在某些地区，任何超过 $1,000 的信用卡交易将自动被拒绝** |
| 稍复杂的规则 | 当**一笔小额交易成功完成，随后又尝试一笔更大的交易**时，拒绝该交易 |

**两类规则**：

| 类型 | 说明 |
|---|---|
| **Static rules（静态规则）** | **规则手动配置**。一旦就位，它们**工作非常高效，系统能忠实执行**。适合**需要最快响应、消耗最少资源**的场景。**可以简单到就是根据输入返回值的 case 语句** |
| **Dynamic rules（动态规则）** | **更复杂的规则引擎**。在这些场景中，**下一个决策可能取决于当前决策树处于哪个状态以及下一个数据输入** |

##### 7.3.2 规则系统的四个好处（p212）

| 好处 | 说明 |
|---|---|
| **Consistency（一致性）** | 行为一致，**保证对于给定输入或输入集，输出是相同的** |
| **Scaling（可扩展）** | 这些系统**能很好地扩展**，轻松处理数据与复杂性 |
| **Efficient（高效）** | 在**消耗的资源和系统成本**方面非常高效 |
| **Maintenance and management（易维护管理）** | **更易构建和维护**，这反过来使管理这些系统变得容易 |

**典型用例（p213）**：**欺诈预防（fraud prevention）** 与 **网络安全（cybersecurity）**。

##### 7.3.3 规则系统的三个局限（p213，必背）

| 局限 | 说明 |
|---|---|
| **Complexity（复杂性）** | 如果处理不当，**随着业务需求增加，它们会变得相当复杂**。随着复杂性增加，**大部分好处会慢慢开始消失** |
| **Rigidness（僵化）** | 系统**过于僵化，无法适应新型数据和场景**。即使我们识别出新的场景，**编码和配置它们可能耗时太久，以至于无法及时生效** |
| **Business needs adaptability（业务适应性）** | 让这些系统**适应不断增长的业务需求和要求**可能**需要付出过多努力** |

> [!note] 核心结论（p213）
> 随着业务需求演进，**依赖规则系统时我们的选择会很有限**。
> 更重要的是构建**能够适应新数据点以及数据复杂性**的智能应用，以提供更好的上下文来给出好的推荐。
> 这些系统应当**能快速适应变化的环境、数据以及新需求**。
> **这正是 Neo4j 作为图数据库及其周边技术栈帮助我们构建智能推荐系统的地方。**

#### 7.4 Introducing Neo4j's LangChain4j and Spring AI frameworks（p213）

##### 7.4.1 LangChain4j（p214）

**定义与渊源（p214）**：
> **LangChain4j**（https://github.com/langchain4j/）是一个**受流行的 Python LangChain 框架启发**的 Java 框架，用于在 Java 中构建 LLM 应用。
> 它的目标是**简化把 LLM API 集成到 Java 应用中**。为此，它构建了一个**融合了 LangChain、Haystack、LlamaIndex 及其他概念的 API，并加入了自己的特色**来构建复杂应用。

**它如何达成目标（原书两点）**：

| 机制 | 说明 |
|---|---|
| **Unified APIs（统一 API）** | 所有 LLM 提供商（如 **OpenAI、Google Gemini**）都有自己的专有 API；向量存储（如 **Neo4j、Pinecone、Milvus**）也各自提供 API 来存取嵌入。**LangChain4j 提供统一 API 来隐藏所有这些 API 的复杂性**，使开发更容易 |
| **Comprehensive toolbox（全面工具箱）** | LangChain 社区已识别出各种**模式、抽象和技术**，并做成**开箱即用的包**来加速开发。工具箱包含**底层 prompt 模板、聊天记忆管理、AI services、RAG** 的示例。大多可轻松集成进其他应用 |

**LangChain4j 的四大特性（必背）**：

| 特性 | 说明 | 文档 |
|---|---|---|
| **More than 15 LLM providers** | 提供**简单 API**把 LLM 提供商集成进应用 | https://docs.langchain4j.dev/category/language-models |
| **More than 20 vector stores** | **向量存储 API** 允许**存储生成的嵌入并查询它们** | https://docs.langchain4j.dev/tutorials/embedding-stores |
| **AI services** | LangChain4j 有底层 API（直接与 LLM 提供商和向量存储交互），但对某些场景**太底层**了。为简化，它还提供了**更高层的 API 流程**，把 **LLM、向量存储、嵌入模型和 RAG 集成为一条流水线**。这些称为 **AI services**。**本书后续章节将使用 AI Services** | https://docs.langchain4j.dev/tutorials/ai-services |
| **RAG** | 支持 **RAG 的 indexing（索引）阶段与 retrieval（检索）阶段**。它有一个简单的 **Easy RAG** 特性，让上手 RAG 很容易 | https://docs.langchain4j.dev/tutorials/rag |

##### 7.4.2 Spring AI（p215）

**与 LangChain4j 的关系与区别（p215）**：

| 维度 | LangChain4j | Spring AI |
|---|---|---|
| 灵感来源 | 受 **Python LangChain** 启发 | 受 **LangChain4j 和 LlamaIndex** 启发 |
| 适用范围 | **既支持简单 Java 应用，也支持 Spring 应用** | **针对 Spring Framework 优化** |
| 目标人群 | 通用 Java 开发者 | **精通 Spring Framework 的人可以更快更容易地开发 LLM 应用** |

> [!note] 原书对 Spring AI 优势的解释（p215）
> 由于 **Spring Framework 提供多个模块来连接各种数据库**，并且有**定义良好、被大量开发者使用的编码模式**，这个新特性让开发者**很容易采用并快速构建 AI 应用**。

**Spring AI 的四大能力（必背）**：

| 能力 | 说明 |
|---|---|
| **LLM prompt templates** | 提供**简单 API** 轻松集成 LLM |
| **Embedding models** | 能通过**配置**集成各种嵌入模型引擎来生成向量嵌入 |
| **Vector stores** | 提供**简单 API** 存取向量存储；提供**基于配置的简易集成**，可连接 **Neo4j、Pinecone、Milvus** 等各种向量存储 |
| **RAG** | 可以把 **LLM prompt 模板、嵌入模型、向量存储串联起来**，用 Spring AI 构建有效的 RAG 应用 |

##### 7.4.3 【必背】LangChain4j vs Spring AI 对比总表

| 对比维度 | LangChain4j | Spring AI |
|---|---|---|
| 语言/生态 | Java（通用，兼容简单 Java 应用与 Spring 应用） | Java + **Spring Framework 专属优化** |
| 灵感来源 | Python **LangChain** | **LangChain4j + LlamaIndex** |
| 核心抽象 | **AiServices**（高层 API 流水线） | **ChatClient / VectorStore / ETL Pipeline** |
| LLM 提供商数量 | **15+** | 通过配置集成多家 |
| 向量存储数量 | **20+**（含 Neo4j / Pinecone / Milvus） | 含 Neo4j / Pinecone / Milvus |
| RAG 支持 | **indexing + retrieval 两阶段**，含 **Easy RAG** | 通过**串联 prompt 模板 + 嵌入模型 + 向量存储**构建 RAG |
| 高阶能力 | prompt 模板、**聊天记忆管理**、AI services、RAG | prompt 模板、嵌入模型、向量存储、RAG |
| 本书使用 | Ch9、Ch10 构建推荐引擎 | Ch9、Ch10 构建推荐引擎 |

> [!note] 原书共同点总结（p216）
> **LangChain4j 和 Spring AI 两个框架都提供核心 API 来集成 LLM 聊天模型、prompt 模板、嵌入模型和向量存储。**
> 除了提供与那些系统对话的**底层 API** 外，它们还通过**更高层的 API（如 RAG 框架 API）**让构建更复杂的应用变得容易。

##### 7.4.4 Why Java-based frameworks?（p216）

**理由（p216）**：

- 有很多 Python 框架可以和 Neo4j 配合，但**有大量应用使用 Java 框架**。这些框架提供了**连接各种数据源的手段**，可利用各种可用的包来构建复杂应用。
- 这些框架支持**各种向量存储**（如 **Neo4j**）和**多个 LLM 提供商**（如 **Amazon Bedrock、Azure OpenAI、Google Gemini、Hugging Face、OpenAI**）。
- 它们提供**高层 AI 能力**，从**格式化输入、解析输出**这类简单任务，到**聊天记忆、工具（tools）、RAG**这类更复杂的特性。

**关键愿景（p216-217，必背）**：
> 通过把这些能力与 Neo4j 结合，这些框架让构建更复杂的应用变得更容易，例如**用 LLM 为图特征（路径等）生成嵌入**——这可以构成**用相似度和社区检测算法增强图、把节点分组到不同 segment**的基础。
> **这种 segmentation 可以为下一层级的推荐及其他方面提供基础。**

Neo4j GenAI 生态：https://neo4j.com/labs/genai-ecosystem/

#### 7.5 Overview of an intelligent recommendation system in Neo4j GenAI ecosystem（p217）

> [!info] 建议复习原书图表：第 218 页 - 图 7.1（Neo4j RAG recommendation architecture）
> 一句话概括：**Spring AI 应用用来"增强图"（augment the graph）**，从而提供更个性化的推荐；RAG 侧**同时利用向量索引与图遍历**来增强响应；
> 核心结论：**把两种检索信号合起来"取两者之长"以获得更准确的响应，这个概念就叫 Graph RAG**。
> 原书定性：**知识图谱能为 AI 模型交互带来更准确的响应、丰富的上下文，以及可解释性（explainability）**。
> **Neo4j 可以集成进 LangChain4j 和 Spring AI，既充当向量存储，又充当图数据库，从而增强 LLM 的响应。**

#### 7.6 Summary（p218）

- 本章审视了 **Neo4j 帮助我们构建智能应用的能力**、这些应用能提供的**个性化的价值**，以及它们与现有**基于规则的应用**有何不同。
- 了解了 **Spring AI 与 LangChain4j 是什么**，以及它们构建智能应用的能力。
- → **第 8 章**：用 **H&M 数据集**构建支持智能个性化推荐的**图数据模型**。
- → **第 9 章**：把这个智能推荐系统与 **Spring AI 和 LangChain4j** 框架集成。

### 第 8 章 Constructing a Recommendation Graph with H&M Personalization Dataset（p220）

> [!abstract] 本章主线
> 第 3 章建模方法论的**实战落地**：用 **H&M 个性化时尚推荐数据集**，把**时间作为维度**建模 —— 交易不是孤立的行，而是**用 `START_TRANSACTION` / `LATEST` / `NEXT` 串成"交易列车"（transaction train）**。
> 然后再用 [[APOC]] **动态创建季节关系**（`SUMMER_2019` 等），把"我们对数据的理解"持久化进图。
> 一句话：**按你怎么消费数据来建模，别按数据长什么样来建模。**

**承上启下（p221）**：
> 记住第 3 章的内容：**一个好的图数据模型让 RAG 流的检索部分更有效**，让检索相关数据**更快更容易**。
> **本章我们"把时间作为一个维度"来建模数据。带有时间维度的交易链使数据检索非常高效和高性能。**

本章主题（p220）：

1. Modeling a recommendation graph with the H&M Personalization dataset
2. Optimizing for recommendations: Best practices in graph modeling

#### 8.0 Technical requirements（p220）

- 需要熟悉 **SQL 和 Cypher**；本章会同时使用 **SQLite** 和 **Neo4j**
- **Neo4j Desktop**（https://neo4j.com/docs/desktop-manual/current/）或 **Neo4j Aura**（https://neo4j.com/docs/aura/）
- **H&M 数据集**：https://www.kaggle.com/c/h-and-m-personalized-fashion-recommendations/overview
  （Carlos García Ling, ElizabethHMGroup, FridaRim, inversion, Jaime Ferrando, Maggie, neuraloverflow, and xlsrln. *H&M Personalized Fashion Recommendations*. 2022. Kaggle）

#### 8.1 Modeling the recommendation graph with the H&M personalization dataset（p221）

**数据集背景（p221-222）**：
> **2022 年，H&M 发布了一段时间的客户交易数据**以及与客户、产品等相关的其他元数据，作为构建推荐引擎的竞赛的一部分。
> 该数据集包含**来自以往交易的数据**以及**客户与产品元数据**。
> 可用元数据跨度从**简单数据（如服装类型、客户年龄）**，到**产品描述中的文本数据**，再到**服装图片中的图像数据**。

##### 8.1.1 数据集文件构成（p222，必背）

| 文件 / 目录 | 内容 | 本章是否使用 |
|---|---|---|
| **`images/`** | 给定 `article_id` 的图片。**并非数据集中的所有商品都有图片** | **不使用**。原书理由：**把图片存进图里不仅低效，而且对我们正在构建的图流程没有必要** |
| **`articles.csv`** | 每个可供购买商品的元数据。每行代表一个唯一商品，含**产品族（product family）、颜色、风格、所属 section、department** | **使用** |
| **`customers.csv`** | 每个客户的元数据：**客户 ID、年龄、时尚新闻频率（fashion news frequency）、活跃标志、H&M 俱乐部会员状态、邮政编码** | **使用** |
| **`transactions_train.csv`** | 客户进行的交易。**如果客户多次购买同一件商品，可能表现为多行——每件购买的商品一行**，含**交易日期、商品 ID、客户 ID、价格、销售渠道** | **使用** |

##### 8.1.2 核心建模决策：交易作为序列（p222-223）

> 当我们为 H&M 个性化数据集推荐构建知识图谱时，我们会有一份**客户进行的交易的列表**，**把这些交易表示为"以时间为维度的一条交易链"可能对我们非常有效**。
> **把我们对数据的理解加入图数据模型，可以让我们的推荐更有价值。**
> 例如，**交易是一个事件序列；因此把它们建模为一个序列更有意义**。
> **与传统数据库不同，Neo4j 使把这些交易存储为一个"通过关系顺序连接的图"成为可能。**

> [!note] 全章金句（p223，必背）
> **可以说，我们是在把"我们对数据的知识"持久化进图中，从而创建了一个知识图谱。**
> We can say, we are persisting our knowledge of data into the graph, thus creating a knowledge graph.

#### 8.2 Building your recommendation graph（p223）

**加载数据前的准备（原书步骤）**：

1. **创建一个本地数据库**：https://neo4j.com/docs/desktop-manual/current/operations/create-dbms/
2. **把 H&M 推荐数据集的 CSV 文件复制到该数据库的 `import` 目录**。参考：https://community.neo4j.com/t/where-is-neo4j-home/6488/5

##### 8.2.1 Loading the customer data（p223）

**Customer 数据元素**：客户 ID、年龄、时尚新闻频率、活跃标志、H&M 俱乐部会员状态、邮政编码。

**建模决策（p223-224）**：
- 客户 ID 是唯一 ID → 需要 **UNIQUE constraint**
- **把邮政编码也做成节点**（`PostalCode`），因为**我们可能想按邮编轻松地对客户分群**

**约束（原样保留，p224）**：

```cypher
CREATE CONSTRAINT customer_id_idx FOR (n:Customer) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT postal_code_idx FOR (n:PostalCode) REQUIRE n.code IS UNIQUE ;
```

**加载 Cypher（原样保留，p224-225）**：

```cypher
LOAD CSV WITH HEADERS FROM "file:///customers.csv" as row
WITH row
CALL {
    WITH row
    MERGE (c:Customer {id:row.customer_id})
    SET c.age = row.age
    FOREACH( ignoreME in CASE WHEN row.fashion_news_frequency = 'Regularly'  THEN [1] ELSE [] END |
        SET c:FN_REGULAR
    )
    FOREACH( ignoreME in CASE WHEN row.club_member_status = 'ACTIVE'  THEN [1] ELSE [] END |
        SET c:CLUB_ACTIVE
    )
    FOREACH( ignoreME in CASE WHEN row.club_member_status = 'PRE-CREATE'  THEN [1] ELSE [] END |
        SET c:CLUB_PRE_CREATE
    )
    FOREACH( ignoreME in CASE WHEN row.Active <> 'ACTIVE'  THEN [1] ELSE [] END |
        SET c:INACTIVE
    )
    MERGE(p:PostalCode {code:row.postal_code})
    MERGE(c)-[:LIVES_IN]->(p)
} IN TRANSACTIONS OF 1000 ROWS
```

> [!note] 原书 Note（p224）
> 对于 `LOAD CSV` 查询，在 Neo4j Browser 中运行时**需要加 `auto` 前缀**（即 `:auto LOAD CSV ...`）。

**这段脚本的两个关键观察（原书列举，p225）**：

| 观察 | 说明 |
|---|---|
| ① 属性极少 | 除了唯一 ID `customer_id` 外，**Customer 节点上只有一个属性 `age`** |
| ② 用标签承载属性 | **我们把客户数据的其他属性映射为 Customer 节点上的标签（labels）** |

**为什么用标签而不是属性（p225-226，本章最重要的方法论，必背）**：

> 这个方法遵循我们之前讨论过的**基于消费（consumption-based）**的数据建模方法。
> 假设我们想了解**定期订阅时尚新闻的客户**如何行为——这给了我们一种**轻松检索该信息的方式**。
> **Neo4j 使用基于标签的方法来优化这类检索。**
> 我们**也可以**把这个客户行为做成**属性并创建索引**来检索，但那**需要更多存储，还会有索引查找成本**。
> 假设我们想用**既是活跃俱乐部会员、又是定期时尚新闻消费者**的客户——**与存为属性相比，这种基于标签的方法给我们带来优势，能更有效地检索该信息**。
> 此外，**当我们把这些信息展示为图时，用户可以从标签中直接看到信息**，而不用去找某个属性。
> **以这种方式消费数据感觉更自然，查询看起来也更自然。**

**生成的四个客户标签**：

| 标签 | 触发条件 |
|---|---|
| **`FN_REGULAR`** | `row.fashion_news_frequency = 'Regularly'` |
| **`CLUB_ACTIVE`** | `row.club_member_status = 'ACTIVE'` |
| **`CLUB_PRE_CREATE`** | `row.club_member_status = 'PRE-CREATE'` |
| **`INACTIVE`** | `row.Active <> 'ACTIVE'` |

> [!tip] Cypher 惯用法（必记）
> **`FOREACH(ignoreME IN CASE WHEN <cond> THEN [1] ELSE [] END | SET c:LABEL)`**
> 这是 Cypher 中**没有 IF 语句**时做**条件性 SET 标签**的标准技巧：用 `CASE` 返回单元素列表或空列表，`FOREACH` 遍历列表（0 或 1 次）来执行 `SET`。

> [!warning] 原书字段名可疑
> 脚本里写的是 `row.Active <> 'ACTIVE'`（**首字母大写的 `Active`**），而 H&M 官方 `customers.csv` 的列名是 **`active`**（小写）。**Cypher 的 `row.Active` 对 CSV 列名大小写敏感**，此处很可能是原书笔误，PDF 原文如此，照录不改动。

##### 8.2.2 Loading the article data（p226）

**建模决策（p226）**：**除了唯一的商品 ID 和描述外，商品数据还包含描述该商品的其他类别。我们将这些描述商品的其他属性本身做成节点。**

**12 个唯一约束（原样保留，p226-227）**：

```cypher
CREATE CONSTRAINT product_code_idx FOR (n:Product) REQUIRE n.code IS UNIQUE ;
CREATE CONSTRAINT article_id_idx FOR (n:Article) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT product_type_id_idx FOR (n:ProductType) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT colour_group_idx FOR (n:ColorGroup) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT product_group_name_idx FOR (n:ProductGroup) REQUIRE n.name IS UNIQUE ;
CREATE CONSTRAINT graphical_appearance_id_idx FOR (n:GraphicalAppearance) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT perceived_colour_id_idx FOR (n:PerceivedColor) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT department_id_idx FOR (n:Department) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT section_id_idx FOR (n:Section) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT garment_group_id_idx FOR (n:GarmentGroup) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT article_index_id_idx FOR (n:Index) REQUIRE n.id IS UNIQUE ;
CREATE CONSTRAINT article_index_group_id_idx FOR (n:IndexGroup) REQUIRE n.id IS UNIQUE ;
```

**生成的节点标签（12 类）**：`Product`、`Article`、`ProductType`、`ColorGroup`、`ProductGroup`、`GraphicalAppearance`、`PerceivedColor`、`Department`、`Section`、`GarmentGroup`、`Index`、`IndexGroup`

> [!note] 核心观察（原书 p227）
> **可以看到，我们把商品的大部分属性都转换成了节点。这在某种程度上"归一化"了图中表示的数据。**

**加载 Cypher（原样保留，p227-229）**：

```cypher
LOAD CSV WITH HEADERS FROM "file:///articles.csv" as row
WITH row
CALL {
    WITH row
    -- For each row, create an article, product, and product group and associate them:
    MERGE(a:Article {id:row.article_id})
    SET a.desc = row.detail_desc
    MERGE(p:Product {code:row.product_code})
    SET p.name = row.prod_name
    MERGE(a)-[:OF_PRODUCT]->(p)
    MERGE(pt:ProductType {id:row.product_type_no})
    SET pt.name = row.product_type_name
    MERGE(p)-[:HAS_TYPE]->(pt)
    WITH row, a, p
    MERGE(pg:ProductGroup {name:row.product_group_name})
    MERGE(p)-[:HAS_GROUP]->(pg)
    -- Now add the graphical appearance and colors associated with the article:
    WITH row, a
    MERGE(g:GraphicalAppearance {id:row.graphical_appearance_no})
    SET g.name = row.graphical_appearance_name
    MERGE (a)-[:HAS_GRAPHICAL_APPEARANCE]->(g)
    WITH row, a
    MERGE (c:ColorGroup {id: row.colour_group_code})
    SET c.name = row.colour_group_name
    MERGE (a)-[:HAS_COLOR]->(c)
    WITH row, a
    MERGE (pc:PerceivedColor {id: row.perceived_colour_value_id})
    SET pc.name = row.perceived_colour_value_name
    MERGE (a)-[:HAS_PERCEIVED_COLOR]->(pc)
    MERGE (pcm:PerceivedColor {id: row.perceived_colour_master_id})
    SET pcm.name = row.perceived_colour_master_name
    MERGE (pc)-[:HAS_MASTER]->(pcm)
    -- Now let us connect the department associated with it:
    WITH row, a
    MERGE (d:Department {id:row.department_no})
    SET d.name = row.department_name
    MERGE (a)-[:HAS_DEPARTMENT]->(d)
    WITH row, a
    MERGE (i:Index {id: row.index_code})
    SET i.name = row.index_name
    MERGE (a)-[:HAS_INDEX]->(i)
    MERGE (ig:IndexGroup {id: row.index_group_no})
    SET ig.name = row.index_group_name
    MERGE (i)-[:HAS_GROUP]->(ig)
    -- Finally, let us connect the section the article belongs to and the garment group:
    WITH row, a
    MERGE (s:Section {id: row.section_no})
    SET s.name = row.section_name
    MERGE (a)-[:HAS_SECTION]->(s)
    WITH row, a
    MERGE (gg:GarmentGroup {id: row.garment_group_no})
    SET gg.name = row.garment_group_name
    MERGE (a)-[:HAS_GARMENT_GROUP]->(gg)
} IN TRANSACTIONS OF 1000 ROWS
```

> [!note] 核心结论（原书 p229）
> 从这条 Cypher 查询可以看到，在图中我们**持久化的是归一化后的数据，没有为描述商品的各个方面重复取值**。

##### 8.2.3 Loading the transaction data（p229）

**两个关键前提（p229-230）**：

| 前提 | 说明 |
|---|---|
| 数据已排序 | **`transaction_train.csv` 中的数据是按交易发生的顺序排列的**。这使得**加载数据并在图中保留该序列**变得容易 |
| 每行字段 | **交易日期、商品 ID、客户 ID、价格、销售渠道** |

> [!note] 原书 Note（p230）
> **我们没有一个用于每笔交易的唯一 ID。**（所以不能对 Transaction 做 MERGE，只能 CREATE。）

**加载 Cypher（原样保留，p230-231）**：

```cypher
LOAD CSV WITH HEADERS FROM "file:///transactions_train.csv" as row WITH row
CALL {
    WITH row
    MATCH (c:Customer {id:row.customer_id})
    MATCH (a:Article {id:row.article_id})
    WITH a, c, row
    CREATE (t:Transaction {date: row.t_dat, price: row.price, salesChannel: row.sales_channel_id})
    CREATE (t)-[:HAS_ARTICLE]->(a)
    WITH c, t
    CALL {
        WITH c, t
        WITH c, t
        WHERE exists((c)-[:START_TRANSACTION]->()) OR exists((c)-[:LATEST]->())
        MATCH (c)-[r:LATEST]->(lt)
        DELETE r
        CREATE (lt)-[:NEXT]->(t)
        CREATE (c)-[:LATEST]->(t)
        UNION
        WITH c, t
        WITH c,t
        WHERE NOT ( exists((c)-[:START_TRANSACTION]->()) OR exists((c)-[:LATEST]->()) )
        CREATE (c)-[:START_TRANSACTION]->(t)
        CREATE (c)-[:LATEST]->(t)
    }
} IN TRANSACTIONS OF 1000 ROWS
```

**"交易列车"算法的完整机制（原书描述，p230-231，必背）**：

| 步骤 | 动作 |
|---|---|
| 1 | 找到某客户的**第一笔交易**，用 **`START_TRANSACTION`** 关系把它连到客户 |
| 2 | 用 **`LATEST`** 关系**追踪客户做的最后一笔交易** |
| 3 | 随着不断获得该客户更多交易，我们**不断把 `LATEST` 关系移动到最新的交易上** |
| 4 | 把**之前用 `LATEST` 连接的较早交易**与**新交易**用 **`NEXT`** 关系连起来 |

> [!note] 原书的点睛之笔（p231）
> **所以在这张图里，我们把客户进行的交易表示为一列"交易列车（transaction train）"，名副其实地呼应了数据文件名 `transaction_train.csv`。**

**Cypher 技巧拆解**：

| 技巧 | 说明 |
|---|---|
| **`UNION` 的两个分支** | 分支 1（已有 `START_TRANSACTION` 或 `LATEST`）：**删掉旧的 `LATEST` 关系**（`DELETE r`）→ 建 `(lt)-[:NEXT]->(t)` → 建新的 `(c)-[:LATEST]->(t)`；分支 2（首次）：建 `START_TRANSACTION` 与 `LATEST` |
| `WHERE exists((c)-[:START_TRANSACTION]->())` | **存在性子查询**判断该客户是否已有交易链 |
| `WITH c, t` 重复两次 | 在 `CALL { }` 子查询内导入变量的标准写法 |
| `IN TRANSACTIONS OF 1000 ROWS` | **每 1000 行一个事务** |

##### 8.2.4 Final graph（p231）

> [!info] 建议复习原书图表：第 232 页 - 图 8.1（Graph data model after loading the H&M data）
> 一句话概括：**商品的属性被"扇出"（fanned out）成各种独立节点**；Customer 连到**邮编**以及**第一笔和最后一笔交易**；Transaction 关联 Article；Transaction 之间还连到该客户可用的**下一笔交易**；
> 核心结论：**属性节点化 + 交易链表化**这两招一起，把一张"宽表"变成了一张"可按消费路径直接遍历"的图。

#### 8.3 Optimizing for recommendations: best practices in graph modeling（p232）

**动机（p232-233）**：
> 我们现在有了一张图，数据**以我们想要消费的方式**加载，并**表示了数据的上下文**。
> 但这张图**仍然只表示所提供的原始上下文**。假设我们想**按季节和年份来消费数据**——我们**仍然需要构建查询来检索它**。
> **由于 Neo4j 是 schema optional，也许我们可以做一些后处理，添加额外的关系来以那种方式消费数据。**

##### 8.3.1 创建季节关系的五步 Cypher（p233-235，原样保留）

```cypher
-- 1. For each customer, iterate through the transactions and assign a season
--    value based on month and year:
MATCH (c:Customer)
WITH c
CALL {
    WITH c
    MATCH (c)-[:START_TRANSACTION]->(s)
    MATCH (c)-[:LATEST]->(e)
    WITH c,s,e
    MATCH p=(s)-[:NEXT*]->(e)
    WITH c, nodes(p) as nodes
    UNWIND nodes as node
    -- 2. For example, if the month is 1 and the year is 2020, we assign
    --    WINTER_2019 as the season name for that transaction as the context:
    WITH c, node, node.date as d
    WITH c, node, toInteger(substring(d, 0,4)) as year, substring(d, 5,2) as month
    WITH c, node,
        CASE WHEN month="12" THEN year
             WHEN month="01" OR month="02" THEN year-1
            ELSE
                year
        END as year,
    -- 3. Collect transactions for each season value:
        CASE WHEN month="12" OR month="01" OR month="02" THEN "WINTER"
             WHEN month="03" OR month="04" OR month="05" THEN "SPRING"
             WHEN month="06" OR month="07" OR month="08" THEN "SUMMER"
             WHEN month="09" OR month="10" OR month="11" THEN "FALL"
        END as season
    WITH c, node, season+'_'+year as relName
    -- 4. Get the first record of the collection for each season value:
    WITH c, relName, head(collect(node)) as start
    WHERE relName is not null
    -- 5. Create a relationship between the customer and that transaction with the
    --    season value as the relationship name. We are using the apoc method to
    --    create the relationship as the relationship name is dynamic:
    CALL apoc.create.relationship(c, relName, {}, start) YIELD rel
    WITH 1 as out
    return DISTINCT out
} IN TRANSACTIONS OF 1000 ROWS
WITH 1 as r
RETURN DISTINCT r
```

**季节划分规则（必背）**：

| 月份 | 季节 | 归属年份 |
|---|---|---|
| `12` | **WINTER** | **当年**（`year`） |
| `01` / `02` | **WINTER** | **前一年**（`year-1`） |
| `03` / `04` / `05` | **SPRING** | 当年 |
| `06` / `07` / `08` | **SUMMER** | 当年 |
| `09` / `10` / `11` | **FALL** | 当年 |

> [!note] 关键考点：为什么 1 月/2 月要归到前一年？
> 原书例子明确：**"if the month is 1 and the year is 2020, we assign `WINTER_2019`"**。
> 因为**冬季跨越年界**（12 月 + 次年 1、2 月属于同一个冬天），把它们归到同一个关系名 `WINTER_2019` 下。**这是把"领域理解"编码进图结构的典型例子。**

**实现要点**：

| 要点 | 说明 |
|---|---|
| 遍历整条交易链 | `MATCH p=(s)-[:NEXT*]->(e)` 从 `START_TRANSACTION` 走到 `LATEST` |
| `UNWIND nodes as node` | 把路径上的节点展开成行 |
| 日期解析 | `toInteger(substring(d, 0,4))` 取年，`substring(d, 5,2)` 取月（**字符串切片，不是日期函数**） |
| 关系名拼接 | `season+'_'+year as relName`（如 `SUMMER_2019`） |
| **动态关系类型** | **`CALL apoc.create.relationship(c, relName, {}, start)`** —— **关系名是动态的，必须用 [[APOC]]** |
| `head(collect(node))` | 取每个季节的**第一笔交易**作为该季节的入口 |
| 批次 | `IN TRANSACTIONS OF 1000 ROWS` |

> [!note] 原书的自我定位（p235，必背）
> 请注意，**这是一个非常基础的做法**。
> 它表明：**我们可以基于自己对数据的理解，在图中创建额外的上下文。**
> **这些方法使 Neo4j 非常适合构建知识图谱。**
> 当我们**以这种方式让数据易于访问**时，它可以开启更多关于**如何以不同视角看待同一份数据**的想法，从而**以简单的方式抽取更多智能——同时这些智能是可追溯、可理解的**。

##### 8.3.2 数据库快照（p235）

如果不想手动加载数据，可以从以下 URL 下载数据库快照：
https://packt-neo4j-powered-applications.s3.us-east-1.amazonaws.com/Building+Neo4j-Powered+Applications+with+LLMs+Database+Dump+files.zip

> [!info] 建议复习原书图表：第 236 页 - 图 8.2（H&M graph data model after enhancing with seasonal relationships）
> 一句话概括：在图 8.1 基础上，Customer 节点额外扇出 **`SUMMER_2019`、`FALL_2019` 等以"季节_年份"命名的关系**直连该季节的首笔交易；
> 核心结论：**季节不再是查询时的日期过滤条件，而成了图里的一条边**——再次印证第 3 章"把语义固化进结构"的建模哲学。

##### 8.3.3 用季节关系查询：2019 年夏天某客户买了什么（p235-236）

```cypher
MATCH (c:Customer)-[:SUMMER_2019]->(start), (c)-[:FALL_2019]->()<-[:NEXT]-(end)
WITH c, start, end SKIP 100 LIMIT 1
MATCH p=(start)-[:NEXT*]->(end)
WITH nodes(p) as nodes, relationships(p) as rels
UNWIND nodes as node
MATCH p=(node)-[:HAS_ARTICLE]->(a)
RETURN a.desc as article
```

**查询逻辑拆解（原书说明，p236-237）**：

1. 找出**在 2019 年夏天和秋天都买过东西**的客户
2. 从那个列表中**挑一个客户**（`SKIP 100 LIMIT 1`）
3. **检索那个客户那些交易的商品描述**

> 具体做法：**用 `SUMMER_2019` 作为起点**，**用 `FALL_2019` 关系之前的一笔交易作为终点**，**从起点遍历到终点**，**检索那些交易的商品**。
> 注意 `(c)-[:FALL_2019]->()<-[:NEXT]-(end)`：先定位秋天的首笔交易，再**反向走一条 `NEXT`** 找到**夏天最后一笔交易**作为 `end`。

> [!note] 本章最重要的性能结论（p237，必背）
> **可以看到，我们完全依赖图遍历，而不是基于属性的过滤器，这使得执行该查询非常高效。Neo4j 就是为高效执行这类查询而构建的。**
> 原书还强调：**通过看这条查询，很容易理解它在做什么**——查询**更易读、也更容易向他人解释**。

> [!info] 建议复习原书图表：第 237 页 - 图 8.3（Cypher query to retrieve SUMMER_2019 purchases for a customer）
> 一句话概括：Neo4j Browser 中执行上述季节遍历查询后返回的商品描述结果集；
> 核心结论：**一次"按季节取购买历史"的查询，全程只走 `SUMMER_2019` / `NEXT` / `HAS_ARTICLE` 三类关系，零属性过滤、零排序。**

#### 8.4 Summary（p237）

- 本章我们看了**如何看待一个图数据模型**，以及**基于"我们如何消费数据"来构建模型**如何让**更高效地检索数据**变得更容易。
- 我们看了 **H&M 推荐数据集**，**用那些原则加载了它**，并且**利用数据的属性以及我们对数据的理解对其进行了增强（augmented）**。
- 这为图**添加了更多上下文**，也**让查询数据变得简单**——**查询更易读、也更容易以更简单的方式向他人解释**。
- → 下一章：在这个数据基础上，**用 LLM 进一步增强它**，看 LLM 如何为我们提供**能力更强的知识图谱**。

### 第 9 章 Integrating LangChain4j and Spring AI with Neo4j（p238）

> [!abstract] 本章主线
> 全书**代码量最大、工程价值最高**的一章：**用 Java 双框架把 LLM 生成的摘要与嵌入写回图**（GraphRAG 的"图增强"阶段）。
> 核心链路：**按季节取交易链 → 取商品描述序列 → LLM 生成购买摘要 → LLM 生成摘要嵌入 → 把嵌入写回季节关系 / 商品节点 → 建向量索引 → 相似检索 → 推荐**。
> 同一个应用**用 LangChain4j 和 Spring AI 各实现一遍**，是全书最好的框架对比材料。

**本章目标（p238）**：
> 现在我们已经把数据加载进图了。本章我们将看如何使用 **LangChain4j 或 Spring AI 来增强（augment）图**，提升其能力并构建知识图谱。
> 我们会**把图与 LLM 集成，生成客户购买的摘要，并为该摘要创建嵌入来表示客户的购买历史**。
> **这些嵌入对于让机器学习和图算法能够理解和处理图数据至关重要。**
> 这些嵌入能帮我们构建知识图谱，**通过理解购买行为**为客户提供更个性化的推荐。
> 我们还会看如何为**数据集中每件商品的详细描述**创建嵌入。

本章主题（p238）：

1. Setting up LangChain4j and Spring AI
2. Building your recommendation engine with LangChain4j
3. Building your recommendation engine with Spring AI
4. Fine-tuning your recommendation system

#### 9.0 Technical requirements（p238）

| 工具 | 说明 |
|---|---|
| **Maven** | 构建项目与管理依赖。**如果用 IntelliJ IDEA，Maven 会随 IDE 一起安装，无需单独安装**。https://maven.apache.org/ |
| **Java** | **17** |
| **IntelliJ** | 本书示例用 IntelliJ 构建与测试（**Community Edition 即可**）。https://www.jetbrains.com/idea/ ；Spring 开发指南 https://www.jetbrains.com/idea/spring/ |
| **Spring Boot** | https://spring.io/projects/spring-boot |
| **Neo4j Desktop** | https://neo4j.com/download/ 。**从第 8 章建好的图数据库出发**。**代码在数据库版本 5.21.2 上测试通过** |
| **插件（必装）** | **APOC plugin – 5.21.2**、**Graph Data Science library – 2.9.0** |

> [!info] 建议复习原书图表：第 240 页 - 图 9.1（Install plugins on Neo4j Desktop）
> 一句话概括：在 Neo4j Desktop 中选中 DBMS → 右侧详情面板 → 点 **Plugins** 选项卡 → 勾选所需插件 → 点 **Install and Restart**；
> 核心结论：**[[APOC]] 与 [[Graph Data Science]] 是两个必须单独安装的插件**，本章的动态关系创建（Ch8）与图算法（Ch10）都依赖它们。

代码仓库（原书 Note，p240）：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/tree/main/ch9
（**这些是完整项目，可直接在 IDE 中运行**；本章只展示代码片段。）

#### 9.1 Setting up LangChain4j and Spring AI（p241）

**框架定位（p241，重要）**：
> **LangChain4j 和 Spring AI 都是执行相同任务的选项。我们只需要其中一个来构建 GenAI 项目。**
> **LangChain4j 出现的时间比 Spring AI 稍长一些。二者在 API 和集成方面工作得相当相似。**
> **我们将用两个框架构建同一个应用，看看它们有多相似，也会指出差异。**

**创建 starter 项目的两种方式（均用 https://start.spring.io/）**：

| 步骤 | 值 |
|---|---|
| Project | **Maven** |
| Language | **Java** |
| Packaging | **Jar** |
| Java | **17** |
| Dependencies（LangChain4j 项目） | **Spring Web**（initializer 里没有 LangChain4j 依赖，**需手动加**） |
| Dependencies（Spring AI 项目） | **Spring Web**、**OpenAI**、**Neo4j Vector Database** |

> [!warning] 原书严重笔误：两个项目的元数据写反了（必须标注）
> 原书 p241 的编号为 **"1. Setting up the LangChain4j project"**，但下面给的 Project Metadata 是：
> `Group: com.packt.genai.hnm.springai` / `Artifact: springai_graphaugment` / `Name: springai_graphaugment` / `Description: **Graph Augmenting with Spring AI**` / `Package Name: com.packt.genai.hnm.springai.graphaugment`
> 而编号 **"2. Setting up the Spring AI project"** 下面给的却是：
> `Group: com.packt.genai.hnm.langchain` / `Artifact: langchain_graphaugment` / `Name: langchain_graphaugment` / `Description: **Graph Augmenting with Langchain4J**` / `Package Name: com.packt.genai.hnm.langchain.graphaugment`
> **两个项目的 Group/Artifact/Description 与标题完全对调了。** PDF 原文如此，照录不调和。
> 正确对应应为：**LangChain4j → `langchain_graphaugment`**；**Spring AI → `springai_graphaugment`**（后文仓库链接 `ch9/langchain_graphaugment` 与 `ch9/springai_graphaugment` 可佐证）。

##### 9.1.1 应用要做什么：四步增强流程（p243，必背）

> 我们在第 8 章把 H&M 交易数据加载进了图数据库。目前它包含**客户、商品、交易**，以及一些**标记给定季节和年份首笔交易的辅助关系**。
> 由于我们想构建**个性化推荐系统**，我们希望**增强图以理解客户行为并提供推荐**。为此我们采取以下方法：

| 步骤 | 说明 |
|---|---|
| **1. 选择一个季节**来理解购买行为 | 例如：找出**在 2019 年夏天和 2019 年秋天都有购买**的客户，用这两个季节之间的交易来理解客户行为。**注意：可能有些客户在 2019 年秋天没有任何交易，即使他们在 2019 年夏天有过交易。为了让事情简单些，本练习忽略这些客户。** |
| **2. 检索这些交易期间购买的商品** | 商品**必须匹配上述条件（2019 夏 + 秋的购买），且按购买顺序排列**。然后用 **LLM 对这些购买做摘要**。**这个摘要保留商品购买的顺序。** |
| **3. 用 LLM 为该摘要文本生成嵌入** | 这部分**使用 OpenAI LLM** |
| **4. 存储这些嵌入** | **把这些嵌入存储在为其生成嵌入的那个季节关系上**。例如：如果我们为 2019 年夏天生成摘要，**就把得到的嵌入存储在 `SUMMER_2019` 关系上**。同样用 OpenAI LLM 生成嵌入 |

#### 9.2 Building your recommendation engine with LangChain4j（p244）

**导入项目到 IntelliJ 的六步（p244-246）**：

1. 启动 IntelliJ IDE
2. 点击 **File | New | Project from Existing Sources…**（图 9.2）
3. 从解压目录中选择 **`pom.xml`**（图 9.3）
4. 点击 **Trust Project** 加载项目（图 9.4）
5. 提示时选择 **New Window**（图 9.5）
6. 项目加载完成，继续下一节

##### 9.2.1 LangChain4j: updating the project dependencies（p246）

**四个 Maven 依赖（原样保留，坐标必须能默写）**：

```xml
<!-- Langchain Springboot integration -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot-starter</artifactId>
    <version>0.36.0</version>
</dependency>

<!-- Open AI integration -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai-spring-boot-starter</artifactId>
    <version>0.36.0</version>
</dependency>

<!-- Neo4j Vector Store integration -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-neo4j</artifactId>
    <version>0.35.0</version>
</dependency>

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-embeddings-all-minilm-l6-v2</artifactId>
    <version>0.35.0</version>
</dependency>
```

| 依赖 | 作用 | 版本 |
|---|---|---|
| `langchain4j-spring-boot-starter` | **LangChain4j 的 Spring Boot 集成** | **0.36.0** |
| `langchain4j-open-ai-spring-boot-starter` | **OpenAI 集成** | **0.36.0** |
| `langchain4j-neo4j` | **Neo4j 集成（Neo4j 向量存储）** | **0.35.0** |
| `langchain4j-embeddings-all-minilm-l6-v2` | **LLM 嵌入 API** | **0.35.0** |

最新集成选项：https://docs.langchain4j.dev/category/integrations

> [!note] 原书 Note（p248）
> 修改 `pom.xml` 后，**可能需要重新加载项目（reload）**，IDE 才会正确更新所有依赖。
> 参考：https://www.jetbrains.com/help/idea/delegate-build-and-run-actions-to-maven.html#maven_reimport

##### 9.2.2 LangChain4j: updating the application properties（p248）

```properties
# Open AI LLM Integration for Generating Summary using Chat Model.
langchain4j.open-ai.chat-model.api-key=<OPEN_AI_KEY>
langchain4j.open-ai.chat-model.model-name=gpt-4o-mini
langchain4j.open-ai.chat-model.log-requests=true
langchain4j.open-ai.chat-model.log-responses=true

# Open AI LLM Integration for Generating Embeddings
langchain4j.open-ai.embedding-model.api-key=<OPEN_AI_KEY>
langchain4j.open-ai.embedding-model.model-name=text-embedding-3-large

# Neo4j Integration
neo4j.uri=bolt://localhost:7687
neo4j.user=neo4j
neo4j.password=test1234
neo4j.database=hmreco
config.batchSize=5
```

**配置参数表（默写级）**：

| 配置项 | 值 |
|---|---|
| `langchain4j.open-ai.chat-model.api-key` | `<OPEN_AI_KEY>` |
| **`langchain4j.open-ai.chat-model.model-name`** | **`gpt-4o-mini`** |
| `langchain4j.open-ai.chat-model.log-requests` | `true` |
| `langchain4j.open-ai.chat-model.log-responses` | `true` |
| `langchain4j.open-ai.embedding-model.api-key` | `<OPEN_AI_KEY>` |
| **`langchain4j.open-ai.embedding-model.model-name`** | **`text-embedding-3-large`** |
| `neo4j.uri` | `bolt://localhost:7687` |
| `neo4j.user` / `neo4j.password` | `neo4j` / `test1234` |
| `neo4j.database` | **`hmreco`** |
| **`config.batchSize`** | **`5`** |

OpenAI API key 获取：https://platform.openai.com/docs/overview

> [!note] 原书说明（p249）
> **Neo4j 集成这里只加"基础 Neo4j 集成"，不加 Neo4j 向量数据库相关的集成。**

##### 9.2.3 LangChain4j: Neo4j integration（p250）

**三件事**：① 建立连接以执行读写事务；② 读取指定季节发生的交易的商品；③ 嵌入生成后持久化保存。

**① 配置 Bean（原样保留，p250）**：

```java
@ConfigurationProperties(prefix = "neo4j")
public class Neo4jConfiguration {
    private String uri;
    private String user ;
    private String password ;
    private String database ;
   /** Getter/Setters **/
}
```

> `@ConfigurationProperties` 注解**会读取 application.properties 并初始化 bean 中的属性**。
> **`prefix` 选项告诉它只读取以该前缀开头的属性**。例如要让 `uri` 字段被填充，就需要在配置里加 `neo4j.uri` 属性。

**② Service 类骨架 + 建连（原样保留，p251）**：

```java
@Service
@Configuration
@EnableConfigurationProperties(Neo4jConfiguration.class)
public class Neo4jService {
    @Autowired
    private Neo4jConfiguration configuration ;
    private Driver driver ;

    public synchronized void setup() {
        if( driver == null ) {
            driver = GraphDatabase.driver(
                    configuration.getUri(),
                    AuthTokens.basic(
                            configuration.getUser(),
                            configuration.getPassword()));
            driver.verifyConnectivity();
        }
    }
```

**③ 按季节取交易数据（原样保留，p252-253）**：

```java
public List<EncodeRequest> getDataFromDB(String startSeason, String endSeason) {
    setup();
    String cypherTemplate = """
        --- Cypher query to get the transactions
    """;
    String cypher = String.format(cypherTemplate, startSeason, endSeason);
    SessionConfig config = SessionConfig.builder()
        .withDatabase(configuration.getDatabase())
        .build();
    try (Session session = driver.session(config)) {
        List<EncodeRequest> data = session.executeRead(tx -> {
            List<EncodeRequest> out = new ArrayList<>();
            var records = tx.run(cypher);
            while (records.hasNext()) {
                var record = records.next();
                String id = record.get("elementId").asString();
                String articles = record.get("articles").asString();
                out.add(new EncodeRequest(articles, id));
            }
            return out;
        });
        return data;
    } catch (Exception e) {
        e.printStackTrace();
    }
    return null;
}
```

> [!note] 关键设计点（p252）
> 基于传入的**起止季节值**，它检索**起始季节值的 `elementId`** 以及**按购买顺序排列的商品描述**。
> **我们需要这个 `elementId` 值以便稍后保存嵌入。**
> 可以看到，**我们试图从商品属性中获取更多相关数据，而不仅仅是描述**。这样我们可以**把更多属性（如颜色）包含进摘要**，从而**更准确地把它们表示为嵌入**。

**④ 取商品数据（p253-254）**：方法 `getArticlesFromDB()`，结构同上，取 `elementId` 与 `article`。

**⑤ 保存季节嵌入（原样保留，p254-255，核心 Cypher）**：

```java
public void saveEmbeddings(List<Map<String, Object>> embeddings) {
    setup();
    String cypher = """
        UNWIND $data as row
        WITH row
        MATCH ()-[r]->()
        WHERE elementId(r) = row.id
        SET r.summary = row.summary
        WITH row, r
        CALL db.create.setRelationshipVectorProperty(r, 'embedding', row.embedding)
    """;
    SessionConfig config = SessionConfig.builder()
        .withDatabase(configuration.getDatabase())
        .build();
    try (Session session = driver.session(config)) {
        session.executeWriteWithoutResult(tx -> {
            tx.run(cypher, Map.of("data", embeddings));
        });
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

> [!note] 两个必背 Cypher 过程（p255）
> - **`CALL db.create.setRelationshipVectorProperty(r, 'embedding', row.embedding)`** —— 在**关系**上设置**向量类型属性**
> - **`CALL db.create.setNodeVectorProperty(a, 'embedding', row.embedding)`** —— 在**节点**上设置**向量类型属性**
>
> 为什么必须用这两个过程而不是普通 `SET`？因为**普通 `SET` 存的是 `float[]`/list，不会被 Neo4j 识别为向量**，后续建向量索引会失败。**必须用 `db.create.set*VectorProperty` 才能写入真正的 vector 类型。**
>
> 另外注意：**摘要（summary）也被存进了图**（`SET r.summary = row.summary`）。原书说明：**我们把摘要保留在图中以便理解这个嵌入代表什么；一旦我们理解了这一点，就不需要再把摘要存进数据库了。**

**⑥ 保存商品嵌入（原样保留，p255-256）**：

```java
public void saveArticleEmbeddings(List<Map<String, Object>> embeddings) {
    setup();
    String cypher = """
        UNWIND $data as row
        WITH row
        MATCH (a:Article)
        WHERE elementId(a) = row.id
        CALL db.create.setNodeVectorProperty(a, 'embedding', row.embedding)
    """;
    ...
}
```

##### 9.2.4 LangChain4j: OpenAI chat integration（p257）

**核心机制（p257）**：定义 **AiService**——这是 **LangChain4j 暴露出来用于构建 Java 应用的 API**。

```java
@AiService
public interface ChatAssistant {
    @SystemMessage("""
             ---Role---

             You are an helpful assistant with expertise in fashion for a clothing company.

             ---Goal---

            Your goal is to generate a summary of the products purchased by the customers and descriptions of each of the products.\s
            Your summary should contain two sections -\s
            Section 1 - Overall summary outlining the fashion preferences of the customer based on the purchases. Limit the summary to 3 sentences
            Section 2 - highlight 3-5 individual purchases.

            You should use the data provided in the section below as the primary context for generating the response.\s
            If you don't know the answer or if the input data tables do not contain sufficient information to provide an answer, just say so.\s
            Do not make anything up.

            Data Description:
            - Each Customer has an ID. Customer ID is a numeric value.
            - Each Customer has purchased more than one clothing articles (products). Products have descriptions.
            - The order of the purchases is very important. You should take into account the order when generating the summary.

            Response:
            ---
            # Overall Fashion Summary:

            \\n\\n

            # Individual Purchase Details:

            --

            Data:
            {text}
    """)
    String chat(String text);
}
```

**Prompt 五段结构（原书编号，p257-259，必背）**：

| 段 | 内容 | 作用 |
|---|---|---|
| **Role** | `You are an helpful assistant with expertise in fashion for a clothing company.` | **为 LLM 聊天引擎设定角色**，设定处理数据时**应遵循什么准则**的上下文 |
| **Goal** | 生成**客户所购商品及每件商品描述的摘要**；摘要含两节：**Section 1 = 基于购买概括客户时尚偏好的总体摘要，限制在 3 句话**；**Section 2 = 突出 3-5 件单独购买** | 描述**输入数据是什么、如何组织** |
| **数据使用约束** | `You should use the data provided in the section below as the primary context...` / `If you don't know the answer or if the input data tables do not contain sufficient information..., just say so.` / **`Do not make anything up.`** | **防幻觉护栏** |
| **Data Description** | 客户 ID 是数字；每个客户购买多于一件服装（商品），商品有描述；**购买顺序非常重要，生成摘要时必须考虑顺序** | 让 LLM 理解数据结构 |
| **Response 格式** | `# Overall Fashion Summary:` + `\n\n` + `# Individual Purchase Details:` | **规定响应结构** |
| **Data** | `{text}` —— **方法接收的输入会替换这个变量** | 数据注入点 |

> [!note] 核心考点（p259）
> 这里**我们使用带 System Message 选项的简单 AI chat service**。
> 我们**让 LLM 扮演时尚专家**，**给出客户时尚偏好的摘要并突出 top 购买，同时牢记购买顺序**。
> 来自 text 的输入参数被用作 chat assistant 的输入数据。
> AiServices 文档：https://docs.langchain4j.dev/tutorials/ai-services/

**调用侧（原样保留，p260）**：

```java
@Service
public class OpenAIChatService
    private ChatAssistant assistant ;
    public OpenAIChatService(ChatAssistant assistant) {
        this.assistant = assistant;
    }
    public String getSummaryText(String input) {
        String out = assistant.chat(input) ;
        return out ;
    }
}
```

> [!warning] 原书代码语法错误
> 上面的 `public class OpenAIChatService` **缺少类体的左花括号 `{`**（直接跟着字段声明）。**PDF 原文如此**，编译不过，实际代码请以仓库 `ch9/langchain_graphaugment` 为准。

##### 9.2.5 LangChain4j: OpenAI embedding model integration（p260）

```java
@Service
public class OpenAIEmbeddingModelService {
    EmbeddingModel embeddingModel ;
    public OpenAIEmbeddingModelService(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }
    Embedding generateEmbedding(String text) {
        Response<Embedding> response = embeddingModel.embed(text) ;
        return  response.content() ;
    }
}
```

> 只需**把 `EmbeddingModel` 加到类中并用构造函数初始化**。Spring Boot 应用启动时，**基于属性实例化相应的嵌入模型实现**并赋给该变量。

##### 9.2.6 LangChain4j: final application（p261）

**为什么要拆成两步（p261）**：由于过程本身可能耗时，它被拆成：
1. **发出请求启动增强过程** → 返回一个 **request ID**
2. **用第 1 步返回的 request ID 查询进度**

**REST Controller（原样保留，p262-264）**：

```java
@Configuration
@EnableConfigurationProperties(RunConfiguration.class)
@RestController
public class LangchainGraphAugmentController {
    @Autowired
    private OpenAIEmbeddingModelService embeddingModelService ;
    @Autowired
    private Neo4jService neo4jService ;
    @Autowired
    private OpenAIChatService chatService ;
    @Autowired
    private RunConfiguration configuration ;

    private HashMap<String, IRequest> currentRequests = new HashMap<>() ;

    @GetMapping("/augment/{startSeason}/{endSeason}")
    public String processAugment(
            @PathVariable (value="startSeason") String startSeason,
            @PathVariable (value="endSeason") String endSeason
    ) {
        String uuid = UUID.randomUUID().toString() ;
        ProcessRequest request = new ProcessRequest(
                chatService,
                embeddingModelService,
                neo4jService,
                configuration,
                startSeason,
                endSeason
        ) ;
        currentRequests.put(uuid, request) ;
        Thread t = new Thread(request) ;
        t.start();
        return uuid ;
    }

    @GetMapping("/augmentArticles")
    public String processAugmentArticles() {
        String uuid = UUID.randomUUID().toString() ;
        ProcessArticles request = new ProcessArticles(
                embeddingModelService,
                neo4jService,
                configuration
        ) ;
        currentRequests.put(uuid, request) ;
        Thread t = new Thread(request) ;
        t.start();
        return uuid ;
    }

    @GetMapping("/augment/status/{requestId}")
    public String getStatus(
            @PathVariable (value="requestId") String requestId) {
        IRequest request = currentRequests.get(requestId) ;
        if( request != null ) {
            if( request.isComplete() ) {
                currentRequests.remove(requestId) ;
            }
            return request.getCurStatus() ;
        } else {
            return "Request Not Found." ;
        }
    }
}
```

**三个 REST 端点**：

| 端点 | 作用 |
|---|---|
| **`GET /augment/{startSeason}/{endSeason}`** | 启动**客户交易增强**过程，返回 UUID |
| **`GET /augmentArticles`** | 启动**商品文本增强**过程，返回 UUID |
| **`GET /augment/status/{requestId}`** | 查询进度；**完成后自动从 map 中移除**；找不到返回 `"Request Not Found."` |

> [!note] 原书 Note（p265，重要的工程现实）
> **图增强过程可能耗时很久。特别是用 LLM chat API 生成摘要这部分很耗时**，为**所有符合条件的客户**（比如 2019 年夏天的购买）做增强**可能要花相当多的时间**。
> **为此，包含完整增强的数据库 dump 只覆盖了大约 10,000 个客户。**

**ProcessRequest（Runnable）的核心 run() 流程（p266-269，六步）**：

```java
public class ProcessRequest implements Runnable, IRequest {
    private OpenAIChatService chatService ;
    private OpenAIEmbeddingModelService embeddingModelService ;
    private Neo4jService neo4jService ;
    private RunConfiguration configuration ;
    private String startSeson ;
    private String endSeason ;
    private String curStatus = "0 %" ;
    private boolean isComplete = false ;
    ...
    @Override
    public void run() {
        try {
            System.out.println("Retrieving Data from Graph");
            List<EncodeRequest> dbData = neo4jService.getDataFromDB(startSeson, endSeason);
            System.out.println("Retrieved Data from Graph");
            int i = 0;
            int processingSize = dbData.size();
            List<Map<String, Object>> embeddings = new ArrayList<>();
            for( EncodeRequest request: dbData ) {
                if (i > 0 && i % configuration.getBatchSize() == 0) {
                    System.out.println("Saving Embeddings to Graph : " + i);
                    neo4jService.saveEmbeddings(embeddings);
                    embeddings.clear();
                    curStatus = ( ( i * 100.0 ) / processingSize ) + " %";
                }
                i++;
                Map<String, Object> embedMap = new HashMap<>();
                String id = request.getId();
                System.out.println("Retrieving Summary");
                String summary = chatService.getSummaryText(request.getText());
                System.out.println("Retrieving embedding");
                Embedding embedding = embeddingModelService.generateEmbedding(summary);
                embedMap.put("id", id);
                embedMap.put("embedding", embedding.vector());
                embedMap.put("summary", summary);
                embeddings.add(embedMap);
            }
            if( embeddings.size() > 0 ) {
                System.out.println("Saving Embeddings to Graph");
                neo4jService.saveEmbeddings(embeddings);
                embeddings.clear();
            }
            curStatus = "100 %";
        }catch (Exception e) {
            e.printStackTrace();
        }
        isComplete = true;
    }
}
```

**批处理逻辑要点**：

- 批次大小来自 **`configuration.getBatchSize()`**（配置里是 **5**）
- **`if (i > 0 && i % batchSize == 0)`** → 攒够一批就 `saveEmbeddings()` 并 `embeddings.clear()`
- 循环结束后**把剩余不足一批的也保存**
- `curStatus` 形如 `"xx.x %"`，最终 `"100 %"`

**ProcessArticles（商品嵌入）—— 与 ProcessRequest 的关键差异（p269-271）**：

```java
public class ProcessArticles implements Runnable, IRequest {
    @Override
    public void run() {
        List<EncodeRequest> dbData = neo4jService.getArticlesFromDB();
        for( EncodeRequest request: dbData ) {
            if (i > 0 && i % batchSize == 0) {
                List<Embedding> embedList = embeddingModelService.generateEmbeddingBatch(inputData);
                neo4jService.saveArticleEmbeddings(embeddings);
            }
            i++;
        }
        if( inputData.size() > 0 ) {
            List<Embedding> embedList = embeddingModelService.generateEmbeddingBatch(inputData);
             neo4jService.saveArticleEmbeddings(embeddings);
        }
        curStatus = "100 %";
        ...
    }
}
```

> [!note] 核心考点：单条 vs 批量（p271，必背）
> **流程与 ProcessRequest 类相似。区别在于：季节购买嵌入我们用的是单请求模式，而商品嵌入我们用的是批量模式。**
> **用单请求模式（调用 API），我们一次只能生成一个摘要。而用批量模式，生成嵌入要快得多。**
> （原因：**季节购买需要先经 LLM 生成摘要，摘要只能一条条来；而商品描述是现成文本，可以直接批量嵌入。**）

**运行**：右键 `LangchainGraphaugmentApplication.java` → Run。
项目地址：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/tree/main/ch9/langchain_graphaugment

#### 9.3 Building your recommendation engine with Spring AI（p271）

##### 9.3.1 Spring AI: updating the project dependencies（p272）

> [!note] 与 LangChain4j 的关键差异（原书明确）
> **与 LangChain4j 项目不同，我们不需要更新任何依赖。我们能够从 Spring starter 项目中添加所有必需的依赖。**
> （因为 start.spring.io 已经直接提供了 **OpenAI** 与 **Neo4j Vector Database** 依赖。）

##### 9.3.2 Spring AI: updating the application properties（p272）

```properties
# Open AI LLM Integration for Generating Summary using Chat Model.
spring.ai.openai.api-key=<OPEN_AI_KEY>

# Open AI LLM Integration for Generating Embeddings
spring.ai.openai.embedding.options.model=text-embedding-3-large

# Neo4j Integration
neo4j.uri=bolt://localhost:7687
neo4j.user=neo4j
neo4j.password=test1234
neo4j.database=hmreco
config.batchSize=5
```

| 配置项 | 值 | 说明 |
|---|---|---|
| `spring.ai.openai.api-key` | `<OPEN_AI_KEY>` | **只需加 OpenAI API key** |
| `spring.ai.openai.embedding.options.model` | **`text-embedding-3-large`** | **不需要再重复加 API key**，因为它**与 LLM chat 配置共用同一份配置** |
| `neo4j.*` / `config.batchSize` | 与 LangChain4j 版完全相同 | **同样是"基础 Neo4j 集成"** |

##### 9.3.3 Spring AI: Neo4j integration（p274）

> [!note] 原书明确
> **这里的实现与上一节 LangChain4j 项目的 Neo4j 集成部分完全一样（exactly the same）。**
> 同样做三件事：① 建立连接做读写事务；② 查看指定期间发生交易的商品；③ 嵌入生成后持久化。

##### 9.3.4 Spring AI: OpenAI chat integration（p274）

> [!warning] 与 LangChain4j 的关键差异（原书明确，p274，必背）
> **集成 chat 的方式与 LangChain4j 有些不同。我们需要定义 Service 并初始化 `ChatClient`。我们需要利用这个 client 并使用 chat API 来发起请求。它不像 LangChain4j 那样被抽象（It is not abstracted as it is with LangChain4j）。**

```java
@Service
public class OpenAIChatService {
    private final ChatClient chatClient;

    private final String SYSTEM_PROMPT_TEMPLATE = """
             ---Role---

             You are an helpful assistant with expertise in fashion for a clothing company.

             ---Goal---

            Your goal is to generate a summary of the products purchased by the customers and descriptions of each of the products.\s
            Your summary should contain two sections -\s
            Section 1 - Overall summary outlining the fashion preferences of the customer based on the purchases. Limit the summary to 3 sentences
            Section 2 - highlight 3-5 individual purchases.

            You should use the data provided in the section below as the primary context for generating the response.\s
            If you don't know the answer or if the input data tables do not contain sufficient information to provide an answer, just say so.\s
            Do not make anything up.

             Data Description:
            - Each Customer has an ID. Customer ID is a numeric value.
            - Each Customer has purchased more than one clothing articles (products). Products have descriptions.
            - The order of the purchases is very important. You should take into account the order when generating the summary.

            Response:
            ---
            # Overall Fashion Summary:
      
            \\n\\n
      
            # Individual Purchase Details:
    --
    """ ;

    private final String userMessage = """
            Data:
            {text}
            """ ;

    public OpenAIChatService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    public String getSummaryText(String input) {
        ChatResponse response = chatClient
                .prompt()
                .system(SYSTEM_PROMPT_TEMPLATE)
                .user(p -> p.text(userMessage).param("data", input))
                .call()
                .chatResponse() ;
        return response.getResult().getOutput().getContent() ;
    }
}
```

**【必背】Prompt 组织方式的框架差异**：

| 维度 | LangChain4j | Spring AI |
|---|---|---|
| 抽象层级 | **`@AiService` 接口 + `@SystemMessage`**，Spring 在底层提供实现 | **手写 `@Service` + `ChatClient`** |
| Prompt 组织 | **单条 system message** 里同时定义 **role + goal + 数据参数** | **拆成两段**：`SYSTEM_PROMPT_TEMPLATE`（role + goal）+ `userMessage`（数据） |
| 数据注入 | `{text}` 直接在 system message 里 | `{text}` 在**用户消息**里，通过 `.user(p -> p.text(userMessage).param("data", input))` |
| 调用方式 | `assistant.chat(input)`（**一行**） | `chatClient.prompt().system(...).user(...).call().chatResponse()`（**链式**） |
| 结果 | **两种情况下结果相同**（原书原话：The outcome is the same in both cases） | 同左 |

> [!warning] 原书代码疑点
> Spring AI 版里，`userMessage` 模板用的是 **`{text}`** 占位符，但调用时传的参数名是 **`"data"`**（`.param("data", input)`）。**占位符名与参数名不一致**——在 Spring AI 的模板渲染下 `{text}` 会找不到名为 `text` 的参数而渲染失败。
> **PDF 原文如此，照录并标注。** 实际应改为 `.param("text", input)` 或把模板改成 `{data}`。

##### 9.3.5 Spring AI: OpenAI embedding model integration（p278）

```java
@Service
public class OpenAIEmbeddingModelService {
    private EmbeddingModel embeddingModel ;
    @Autowired
    public OpenAIEmbeddingModelService(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }
    float[] generateEmbedding(String text) {
        float[] response = embeddingModel.embed(text) ;
        return  response ;
    }
    List<float[]> generateEmbeddingBatch(List<String> textList) {
        List<float[]> responses = embeddingModel.embed(textList) ;
        return responses ;
    }
}
```

**返回类型差异（必背）**：

| 框架 | 单条返回 | 批量返回 |
|---|---|---|
| **LangChain4j** | `Response<Embedding>` → `response.content()` → `Embedding`（取向量用 `.vector()`） | — |
| **Spring AI** | **`float[]`** | **`List<float[]>`** |

##### 9.3.6 Spring AI: final application（p279）

> [!note] 原书说明
> **应用流程与 LangChain4j 应用基本相同，代码相似，这里不再贴出代码。唯一的区别是 Java 包名。**
> REST 端点同样拆成两步（启动 + 查进度）。

**请求处理流程（原书编号，p279-280）**：

1. 检索**起始季节的关系 ID 作为上下文**，以及**按购买顺序排列的商品描述**，返回记录列表
2. 对从 Neo4j 检索到的每条记录：
   1. 执行 **chat 请求生成摘要**
   2. 对 chat 请求返回的摘要，**用 LLM 嵌入 API 生成嵌入**
   3. 把**关系 ID、摘要、嵌入**保存到 map 以构建批次
   4. **一旦批次达到配置中指定的大小**，就把摘要与嵌入**写入由关系 ID 标识的那条关系**

项目地址：https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/tree/main/ch9/springai_graphaugment
运行：右键 `SpringaiGraphAugmentApplication.java` → Run

#### 9.4 Fine-tuning your recommendation system（p281）

##### 9.4.1 运行与触发（p281-284）

**启动日志示例（原样保留，p282-283）**：

```
2024-12-12T14:52:30.075+05:30  INFO 5296 --- [langchain_graphaugment] [main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 1271 ms
2024-12-12T14:52:31.347+05:30  INFO 5296 --- [langchain_graphaugment] [main] o.neo4j.driver.internal.DriverFactory    : Direct driver instance 1567253519 created for server address localhost:7687
2024-12-12T14:52:31.388+05:30  INFO 5296 --- [langchain_graphaugment] [main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
2024-12-12T14:52:31.398+05:30  INFO 5296 --- [langchain_graphaugment] [main] g.h.l.g.LangchainGraphaugmentApplication : Started LangchainGraphaugmentApplication in 3.146 seconds (process running for 3.746)
```

**触发 URL（原样保留）**：

| 目的 | URL |
|---|---|
| 启动 **SUMMER_2019** 客户购买增强 | http://localhost:8080/augment/SUMMER_2019/FALL_2019 |
| 查询进度（示例 UUID） | http://localhost:8080/augment/status/aff867bd-08fb-42fb-8a27-3917e0ce83d1 |
| 启动**商品嵌入**生成 | http://localhost:8080/augmentArticles |

> [!note] 原书 Note（p283-284）
> UUID `aff867bd-08fb-42fb-8a27-3917e0ce83d1` 是**动态生成的**，**不保证**你会得到相同的 UUID；它**特定于本示例的这次运行**。你需要用你自己那次请求返回的 UUID 去查状态。

- 数据库 dump（不想等的话直接下载）：https://packt-neo4j-powered-applications.s3.us-east-1.amazonaws.com/Building+Neo4j-Powered+Applications+with+LLMs+Database+Dump+files.zip

##### 9.4.2 创建向量索引（p284-285）

**① Article 节点上的向量索引（原样保留）**：

```cypher
CREATE VECTOR INDEX `article-embeddings` IF NOT EXISTS
FOR (a:Article)
ON a.embedding
OPTIONS { indexConfig: {
 `vector.dimensions`: 3072,
 `vector.similarity_function`: 'cosine'
}}
```

**② SUMMER_2019 关系上的向量索引（原样保留）**：

```cypher
CREATE VECTOR INDEX `summer-2019-embeddings` IF NOT EXISTS
FOR ()-[r:SUMMER_2019]->() ON (r.embedding)
OPTIONS { indexConfig: {
 `vector.dimensions`: 3072,
 `vector.similarity_function`: 'cosine'
}}
```

> [!warning] 维度变化（必记）
> 这里维度是 **3072**，而不是第 5 章的 **1536**。因为嵌入模型换成了 **`text-embedding-3-large`**（3072 维）。
> **这是 Neo4j 5 的"关系向量索引"能力**——`FOR ()-[r:SUMMER_2019]->() ON (r.embedding)`，索引建在**关系**上。

##### 9.4.3 相似商品检索（p285-288）

**查询：找与商品 `0748579001` 最相似的 5 件（原样保留）**：

```cypher
MATCH (a:Article {id:'0748579001'})
WITH a
CALL db.index.vector.queryNodes('article-embeddings', 5, a.embedding)
YIELD node, score
RETURN score, node.id as id, node.desc as desc
```

**结果（原书表格，p286，PDF 抽取表格列错位风险已核对）**：

| Score | Id | Desc |
|---|---|---|
| **1.0** | `0748579001` | Ankle-length, A-line beach dress in an airy, patterned weave with a deep V-neck with gold-coloured studs, and long dolman sleeves with elastication and a decorative drawstring at the cuffs. Unlined. |
| **0.882** | `0748033001` | Long beach dress in airy, crinkled chiffon with narrow, tie-top shoulder straps and an opening at the back of the neck. Unlined. |
| **0.873** | `0748582008` | Short beach dress in an airy cotton weave with broderie anglaise. V-neck front and back with a crocheted lace trim, horizontal, tasselled straps at the back of the neck, dropped shoulders and short sleeves. Seam at the waist and a gently flared skirt. Unlined. |
| **0.866** | `0748025004` | Kaftan in an airy weave with buttons down the front and high slits in the sides. |
| **0.866** | `0747737004` | Sarong in an airy weave. Size 130x150 cm. |

> [!note] 结论（p286）
> 第一个匹配是**最佳匹配**，正是我们要找的那个 Article 节点（score = 1.0，自己跟自己比）。
> **彼此不太相似的商品 score 值更低。**

**换一个商品 `0748582008` 再查，结果（p287-288）**：

| Score | Id | 说明 |
|---|---|---|
| **1.0** | `0748582008` | Short beach dress（自身） |
| **0.969** | `0748582008` 的同款不同色 `0748582001` | **描述文本完全相同** → 分数极高 |
| **0.893** | `0848082001` | Short beach kaftan in an airy weave with lace trims... |
| **0.884** | `0854784001` | Short beach dress in an airy cotton weave containing glittery threads... |
| **0.884** | `0850893001` | Calf-length lace kaftan with a crocheted trim... |

> [!note] 核心结论（p288，必背）
> **从结果可以看到，当 score 接近 0.9 时，商品相当相似。**
> **我们可以利用这个信息，基于客户已购买的商品，把相似商品作为推荐提供出去。**

##### 9.4.4 相似客户（购买行为）检索（p288-292）

**查询：找与客户 A（ID 以 `92f0` 结尾）购买行为最相似的 5 个客户（原样保留）**：

```cypher
MATCH (c:Customer)-[r:SUMMER_2019]->() WHERE c.id ='0002b7a7ab270a638fcb2eb5899c58696db24d9d954ddb43683dd6b0ffa292f0'
WITH r
CALL db.index.vector.queryRelationships('summer-2019-embeddings', 5, r.embedding)
YIELD relationship, score
MATCH (oc)-[relationship]->()
WITH oc, score, relationship
WITH oc, score, split(relationship.summary, '\n') as s
WITH oc, score, CASE when s[2] <> '' THEN s[2] ELSE s[3] end as desc
WITH score, oc.id as id, desc
RETURN round(score,3) as score, substring(id,0,4)+".."+substring(id,size(id)-4) as id, desc
```

**关键语法点（必背）**：

| 元素 | 说明 |
|---|---|
| **`db.index.vector.queryRelationships(...)`** | **查询"关系"上的向量索引**（区别于 `queryNodes`） |
| `split(relationship.summary, '\n') as s` | 把存下来的摘要按换行切成数组 |
| `CASE when s[2] <> '' THEN s[2] ELSE s[3] end` | **取出摘要的 Section 1 正文**（跳过空行） |
| `substring(id,0,4)+".."+substring(id,size(id)-4)` | 把长客户 ID **截断成 `0002..92f0`** 形式便于展示 |
| `round(score,3)` | 分数保留 3 位小数 |

**客户 A 的结果（p289-290）**：

| Score | Id | 摘要要点 |
|---|---|---|
| **1.0** | `0002..92f0` | 强烈偏好**鲜艳颜色与舒适休闲风格**，尤其**泳装和牛仔**；混搭泳装、短裤、休闲上衣 |
| **0.968** | `044d..d47e` | 强烈偏好**泳装**，尤其**浅橙、深红**等鲜艳色；倾向**高腰设计与支撑型上衣** |
| **0.967** | `07fe..a87f` | 强烈偏好**泳装**（橙、黑）；也爱**基础款**（背心、短裤） |
| **0.966** | `0247..74b3` | 偏好**鲜艳颜色与多场合百搭单品**，含休闲装与泳装；重复购买泳装 |
| **0.965** | `0686..5220` | 偏好**鲜艳颜色**（橙、白）；泳装 + 日常服装混搭 |

**再查客户 B（ID 以 `74b3` 结尾，p290-292）**：

| Score | Id | 摘要要点 |
|---|---|---|
| **1.0** | `0247..74b3` | 偏好鲜艳色与百搭单品，重复购买泳装 |
| **0.968** | `05de..29df` | 偏好泳装与连衣裙（粉、橙、蓝）；重复购买高腰比基尼裤 |
| **0.967** | `0322..3e92` | 强烈偏好泳装（比基尼上下装）；也选连衣裙与衬衫 |
| **0.966** | **`0002..92f0`**（即客户 A） | 鲜艳颜色 + 舒适休闲，泳装与牛仔 |
| **0.965** | `0863..c454` | 强烈偏好泳装（深红、橙）；日常选透气连衣裙与牛仔裙 |

> [!warning] 必须记住的反直觉发现（原书明确，p292）
> **可以看到，客户 B 的前五个匹配与客户 A 的前五个匹配非常不同，尽管客户 B 的购买摘要曾在客户 A 的前五个相似客户购买中。**
> **这个信息很重要：向量相似度不是对称的"聚类"关系**——A 的最近邻是 B，不代表 B 的最近邻就是 A。
> 原书紧接着给出的解释：**"我们捕获了购买的顺序，但摘要如何被嵌入捕获，决定了谁会被视为相似客户。"**

##### 9.4.5 完整推荐查询（p292-294，本章压轴，必背）

```cypher
MATCH (c:Customer)-[r:SUMMER_2019]->() WHERE c.id ='0247b7b564909181b2e552fe3d5cec01056ebc1b3d61d38f1ff0658db69174b3'
WITH c, r
-- We want to find other customers similar to this customer based on purchases.
-- We will use the vector index to get the top five similar customers:
CALL db.index.vector.queryRelationships('summer-2019-embeddings', 5, r.embedding)
YIELD relationship, score
MATCH (oc)-[relationship]->()
WITH c, collect(oc) as others
CALL {
-- Collect the articles purchased by the customer:
    WITH c
    MATCH (c)-[:SUMMER_2019]->(start)
    MATCH (c)-[:FALL_2019]->(end)
    WITH start, end
    MATCH p=(start)-[:NEXT*]->(end)
    WITH p
    WITH nodes(p) as txns
    UNWIND txns as tx
    MATCH (tx)-[:HAS_ARTICLE]->(a)
    RETURN collect(a) as customerPurchases
}
WITH others, customerPurchases
CALL {
-- Collect the articles purchased by the other customers who are similar to the first customer:
    WITH others
    UNWIND others as a
    MATCH (a:Customer)-[:SUMMER_2019]->(start)
    MATCH (a)-[:FALL_2019]->(end)
    WITH start, end
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns
    UNWIND txns as tx
    MATCH (tx)-[:HAS_ARTICLE]->(a)
    WITH DISTINCT a
    RETURN collect(a) as otherPurchases
}
WITH customerPurchases, otherPurchases
-- Remove the articles purchased by the original customer from the articles
-- purchased by similar customers:
WITH apoc.coll.subtract(otherPurchases, customerPurchases) as others
UNWIND others as other
RETURN other.id as id, other.desc as desc
LIMIT 10
```

**五步逻辑（原书描述，p294）**：

1. **收集该客户的购买**
2. **找出购买行为相似的其他客户**
3. **检索那些客户的购买**
4. **向原客户推荐 10 件他们此前未购买过的商品**
5. 用 **`apoc.coll.subtract(otherPurchases, customerPurchases)`** **从相似客户的购买中减去原客户已买的**

**推荐结果示例（p294-295，10 条）**：

| Id | Desc |
|---|---|
| `0471714036` | Knee-length shorts in a cotton weave with a button fly, side pockets and a welt back pocket with a button. |
| `0699923078` | T-shirt in soft, printed cotton jersey. |
| `0786663001` | Short, off-the-shoulder dress in an airy, plumeti weave with elastication and a small frill trim at the top... |
| `0728473001` | Triangle bikini top with laser-cut scalloped edges and lightly padded cups with removable inserts... |
| `0689040001` | Fully lined bikini bottoms with a mid waist, wide sides, a wide tie at one side and medium coverage at the back. |
| `0736046001` | Metal hoop earrings in different sizes, three with charms in various designs. Diameter 1-2 cm. |
| `0713200006` | Fully lined, waist-high bikini bottoms with wide sides and medium coverage at the back. |
| `0674606026` | Short, A-line skirt with a high waist and buttons down the front. |
| `0562245064` | 5-pocket jeans in washed, superstretch denim with a regular waist, zip fly and button, and skinny legs. |
| `0557247005` | Oversized top in sturdy sweatshirt fabric with dropped shoulders and ribbing around the neckline, cuffs and hem. Soft brushed inside. |

> [!info] 建议复习原书图表：第 286 页 图 9.7 / 第 288 页 图 9.8 / 第 290 页 图 9.9 / 第 292 页 图 9.10 / 第 296 页 图 9.11
> 概括：四张结果表 + 一张推荐结果表；
> 核心结论：**score ≥ 0.9 时商品语义高度相似；客户购买摘要的 Top-5 邻居不稳定（非对称）；最终用 `apoc.coll.subtract` 做"相似客户买过 − 我买过"的差集，就得到可推荐的候选集。**

#### 9.5 Summary（p296）

- 本章我们看了**如何利用 LangChain4j 和 Spring AI 构建智能应用**。
- 用这些应用，**借助 LLM 聊天与嵌入能力**，增强了上一章加载的 **H&M 交易图**。
- 图被增强后，我们**进一步利用向量索引增强图**，看到这些索引如何帮我们**基于购买找到相似的商品或客户**。
- **这个方案简单且效果不错。但"谁是相似客户"是我们自己决定的**——我们可能想用 **[[Graph Data Science]] 算法或机器学习来更好地对客户分组**，从而提供更好的推荐。
- → **下一章：进入 GDS 算法。**

### 第 10 章 Creating an Intelligent Recommendation System（p297）

> [!abstract] 本章主线
> 回答第 9 章末尾的问题：**为什么 GDS 图算法比朴素向量检索更好？**
> 两步走：**① KNN 相似度**（基于嵌入写 `SUMMER_2019_SIMILAR` 关系）→ **② Louvain 社区检测**（把客户分组，写 `summer_2019_community` 属性）。
> 然后用 **社区 + 内容属性（Section）** 做推荐，比第 9 章的"Top-5 相似客户"更宽、更稳。
> 核心洞察：**向量相似度只能给你"最近的几个人"，社区能给你"一类人"**；且**向量相似是非对称的、易受关键词噪声影响**。

**立论（p297）**：
> 现在我们已经把数据加载进图，并看过如何用 LangChain4j 和 Spring AI 增强图并生成推荐。
> 我们将看如何**更进一步，通过利用 [[Graph Data Science]]（GDS）算法和机器学习来改进推荐**。
> 我们将审视 Neo4j 提供的 GDS 算法，**超越上一章创建的推荐系统**。
> 我们还会学习**如何用 GDS 算法构建协同过滤（collaborative filtering）以及基于内容（content-based）的方法**来提供推荐。
> 我们还会在运行算法后**查看结果**，审视我们的方法是否在正确的路径上。
> **我们会尝试理解为什么这些算法比我们在上一章实现的方法更好。**

本章主题（p297）：

1. Improving recommendations with GDS algorithms
2. Understanding the power of communities
3. Combining collaborative filtering and content-based approaches

#### 10.0 Technical requirements / Setting up the environment（p297-298）

- Java IDE 环境（LangChain4j / Spring AI 项目）
- **Neo4j Desktop**，需装插件：**APOC plugin – 5.21.2**、**Graph Data Science library – 2.9.0**
- **代码在 Neo4j 5.21.2 上测试通过**
- 从上一章建好的图数据库出发

> [!info] 建议复习原书图表：第 299 页 - 图 10.1（Install plugins in Neo4j Desktop）
> 一句话概括：选中 DBMS → 右侧详情 → **Plugins** 选项卡 → 勾选插件 → **Install and Restart**；
> 核心结论：**GDS 算法不是数据库内置功能，必须作为插件单独安装并重启 DBMS**。

**Getting the database ready（p299）**：

> 开始前你需要创建社区。**相似度与社区检测算法需要一些时间才能完成**。
> 因此**建议下载数据库 dump** 并用它在 Neo4j Desktop 中创建数据库：
> https://packt-neo4j-powered-applications.s3.us-east-1.amazonaws.com/hmreco_post_augment_with_summary_communities.dump
> 导入教程：https://neo4j.com/docs/desktop-manual/current/operations/create-from-dump/
> **这个 dump 已经创建好了全部 `SUMMER_2019_SIMILAR` 关系，社区也已识别。**

（上一章的 dump：https://packt-neo4j-powered-applications.s3.us-east-1.amazonaws.com/Building+Neo4j-Powered+Applications+with+LLMs+Database+Dump+files.zip ）

#### 10.1 Improving recommendations with GDS algorithms（p299）

**两步流程（p299-300）**：

| 步骤 | 做法 | 算法 |
|---|---|---|
| **1. 基于嵌入计算客户相似度，并创建相似关系** | 用 **K-Nearest Neighbors（[[KNN]]）** 算法 | https://neo4j.com/docs/graph-data-science/current/algorithms/knn/ |
| **2. 运行社区检测算法，基于相似关系把客户分组** | 用 **Louvain 社区检测**算法 | https://neo4j.com/docs/graph-data-science/current/algorithms/louvain/ |

GDS 文档：https://neo4j.com/docs/graph-data-science/current/

##### 10.1.1 Computing similarity with the KNN algorithm（p300）

**算法定义（p300）**：
> **[[KNN]]（K 近邻）算法收集节点对，计算一个节点与其邻居之间的距离值，并在该节点与其 top K 个邻居之间创建关系。**
> **距离基于节点属性计算。我们需要为这个算法提供一个同构图（homogeneous graph）。**

| 概念 | 说明 |
|---|---|
| **Homogeneous graph（同构图）** | **当所有节点和关系都相同时**（same），称为同构图 |
| KNN 的输入要求 | **我们提供给 KNN 算法的节点对不需要任何节点标签或关系类型**。**KNN 只需要相互连接的节点对，以及一个可选的、可用作它们之间关系上下文的属性** |

**GDS 算法的通用三步流程（原书反复强调，必背）**：

1. **Project graph of interest to apply the algorithm**（投影出感兴趣的子图）
2. **Invoke the algorithm with the appropriate configuration**，有**三种模式**：

| 模式 | 行为 | 何时用 |
|---|---|---|
| **Stream** | 对内存图应用算法并**流式返回结果** | **用于检查结果，看是否是我们想要的** |
| **Mutate** | 对内存图应用算法并**把数据写回内存图**。**实际数据库不变** | **当我们想更新内存图、之后为不同目的再处理它** |
| **Write** | 对内存图应用算法并**把关系写回实际数据库** | **当我们确定流程无误、想立即把结果写回图** |

**① 图投影（原样保留，p301-302）**：

```cypher
MATCH (c:Customer)-[sr:SUMMER_2019]->()
WHERE sr.embedding is not null
RETURN gds.graph.project(
    'myGraph',
    c,
    null,
    {
      sourceNodeProperties: sr { .embedding },
      targetNodeProperties: {}
    }
  )
```

> [!note] 为什么嵌入写在"关系"上而不是"节点"上（p302，本章最重要的建模理由，必背）
> 通常我们会**用节点上的属性**来构建投影。但这里，**我们把嵌入值写在了一个关系上**，因为这个嵌入是**为表示"2019 年夏季购买"而创建的**。
> **如果我们把那个嵌入写在 Customer 节点上，那么当我们想理解客户在各种场景下的购买行为时，就需要用一些巧妙的命名才能把它们只写到 Customer 节点上。**
> **通过把嵌入写在关系上，我们在图中保留了这个嵌入的上下文。**
> 从上面的 Cypher 可见：**我们从关系中取出嵌入，并把它作为投影中的 source node property 添加进去。**

**② 调用 KNN（write 模式，原样保留，p302）**：

```cypher
CALL gds.knn.write('myGraph', {
    writeRelationshipType: 'SUMMER_2019_SIMILAR',
    writeProperty: 'score',
    topK: 5,
    nodeProperties: ['embedding'],
    similarityCutoff: 0.9
})
YIELD nodesCompared, relationshipsWritten
```

**参数表（默写级）**：

| 参数 | 值 | 说明 |
|---|---|---|
| 图名 | `myGraph` | 上一步投影的内存图 |
| **`writeRelationshipType`** | **`SUMMER_2019_SIMILAR`** | 写回的关系类型名 |
| **`writeProperty`** | **`score`** | 相似度分数写在该关系的 `score` 属性上 |
| **`topK`** | **`5`** | **每个节点取最相似的 5 个邻居** |
| `nodeProperties` | `['embedding']` | 用嵌入属性算相似度 |
| **`similarityCutoff`** | **`0.9`** | **相似度低于 0.9 的不写关系** |

**原书的行为描述（p303）**：
> 算法**用嵌入上的余弦相似度**计算 Customer 之间的相似度，**截断分数为 0.9**，**按相似度分数顺序挑 top 5 邻居**，并在这些客户之间**写入名为 `SUMMER_2019_SIMILAR` 的关系**。

**余弦相似度（原书 Note，p303）**：

> [!note] 余弦相似度速记
> **余弦相似度计算两个向量之间的夹角。所以，如果向量相距更远，相似度值会接近 0；如果彼此更接近，相似度值会接近 1。**
> 参考：https://en.wikipedia.org/wiki/Cosine_similarity
> **相似分数在 0 到 1 之间。两个实体之间分数接近 0 ⟹ 彼此不相似；接近 1 ⟹ 更相似。**

**为什么 cutoff 用 0.9（p303，必背）**：
> **我们使用 0.9 作为相似度截断，因为我们是基于生成的摘要文本来生成嵌入的——客户可能有更高的相似度分数。**
> **我们不希望因为"有一些关键词相似"就在客户之间建立相似关系。**
> **我们会在后面的步骤验证这个假设。**
> **我们把自己限制在 top 五（k = 5）个相似客户行为，以获得更接近的推荐。**

> [!warning] KNN 的非确定性（原书 Note，p303-304，必背）
> **请注意，[[KNN]] 算法默认是非确定性（non-deterministic）算法。这意味着不同运行可能给出不同结果。**
> 文档：https://neo4j.com/docs/graph-data-science/2.14/algorithms/knn/
> **如果你想要确定性结果，必须确保 `concurrency` 参数设为 1，并且显式设置 `randomSeed` 参数。**

**③ 删除图投影（原样保留，p304）**：

```cypher
CALL gds.graph.drop('myGraph')
```

> [!warning] 必须记得删（原书明确）
> **算法调用完成后，我们需要删除图投影。否则它会一直占用数据库服务器的内存。**

##### 10.1.2 Detecting communities with the Louvain algorithm（p304）

**算法原理（p304-305）**：
> **Louvain 算法依赖实体之间的相似度分数并把它们分组为社区。**
> 它**接收大型的网络化数据，通过查看邻居及其关系，把它们分组成更小、联系更紧密的社区**。
> **这个层次化聚类算法递归地把社区合并为单个节点，并在压缩后的图上执行模块度（modularity）聚类。**
> **它为每个社区最大化一个模块度分数**，评估**社区内节点的连接密度**比**在随机网络中它们的连接密度**高多少。
> **我们希望以更自动化的方式把客户分到更紧密的群组里，以提供更广泛的推荐。**

文档：https://neo4j.com/docs/graph-data-science/current/algorithms/louvain/

**① 图投影（原样保留，p305-306）**：

```cypher
MATCH (source:Customer)-[r:SUMMER_2019_SIMILAR]->(target)
RETURN gds.graph.project(
  'communityGraph',
  source,
  target,
  {
    relationshipProperties: r { .score }
  },
  { undirectedRelationshipTypes: ['*'] }
)
```

| 元素 | 说明 |
|---|---|
| 投影名 | **`communityGraph`** |
| 源/目标 | `source`、`target`（都是 Customer） |
| 关系属性 | **`r { .score }`** —— 取 KNN 写的相似度分数 |
| 配置 | **`{ undirectedRelationshipTypes: ['*'] }`** —— **把所有关系当无向处理**（社区检测需要无向图） |

**② 调用 Louvain（write 模式，原样保留，p307）**：

```cypher
CALL gds.louvain.write('communityGraph', { writeProperty: 'summer_2019_community' })
YIELD communityCount, modularity, modularities
```

- **把社区 ID 作为名为 `summer_2019_community` 的属性写回 Customer 节点**
- 产出字段：`communityCount`（社区数）、`modularity`（模块度）、`modularities`

**③ 删除投影**：

```cypher
CALL gds.graph.drop('communityGraph')
```

**④ 检查社区规模（原样保留，p307）**：

```cypher
MATCH (c:Customer) WHERE c.summer_2019_community IS NOT NULL
RETURN c.summer_2019_community, COUNT(c) as count
ORDER BY count DESC
```

> [!warning] Louvain 的非确定性（原书 Note，p307）
> **Louvain 社区检测算法默认也是非确定性算法。这意味着不同运行可能给出不同结果。**
> 文档：https://neo4j.com/docs/graph-data-science/2.14/algorithms/louvain/

> [!info] 建议复习原书图表：第 308 页 - 图 10.2（Communities with customer counts）
> 一句话概括：按"社区 ID + 客户数"降序排列的结果表；
> 核心结论：**社区规模分布高度不均**——最大的社区有上千客户，长尾社区很小。

#### 10.2 Understanding the power of communities（p308）

**承上启下（p308）**：
> 此前在第 9 章，我们看了**用向量相似度找相似客户**以及如何为客户提供推荐。让我们回顾**图 9.10 和图 9.11**。
> 图 9.10 展示**与某客户相似的客户的购买历史**，图 9.11 展示**基于相似客户购买给某客户的推荐**。
> 这些购买历史和客户推荐，是我们在"Fine-tuning your recommendations"一节中为了理解向量相似度用法所写的 Cypher 查询的结果。
> **本节我们将更深入地看社区，并了解为什么它们可能比利用简单向量相似度来找相似客户更好。**

> [!note] 原书 Note（p308）
> 后面的 Cypher 与 Technical requirements 一节中分享的数据库相关。

##### 10.2.1 检查社区 133（约 1,242 个客户）（p308）

**查询：显示前五位客户的购买摘要（不含商品细节）（原样保留，p309）**：

```cypher
MATCH (c:Customer)-[r:SUMMER_2019]->()
WHERE c.summer_2019_community=133
WITH split(r.summary, '\n') AS s
WITH CASE WHEN s[2] <> '' THEN s[2] ELSE s[3] END AS d
return d LIMIT 5
```

> [!warning] 社区 ID 每次运行都不同（原书明确，p309）
> **当我们运行社区检测时，生成的社区 ID 每次运行都可能不同。**
> **所以，如果你运行了自己的 Cypher 脚本来创建客户社区，你需要查看你得到的那些社区，并用那些 ID 来验证数据。**

**输出的五条摘要要点（p309-311）**：

| # | 摘要要点 |
|---|---|
| 1 | 偏好**时髦现代**单品，尤其**连衣裙与内衣**，兼顾舒适与优雅； consistently 选择 **midi 与 short dresses** 搭配**各种无钢圈文胸**；也有**剪裁衬衫与时髦外套** |
| 2 | 偏好**舒适但时髦**的服装，喜欢**浅粉、浅蓝**等轻柔色；**休闲装与内衣**混搭；有**高腰牛仔**与**蕾丝细节** |
| 3 | 强烈偏好**百搭时髦**单品，喜欢**粉、橙**等大胆色，也用**jersey 和棉**等舒适面料；混合**休闲装、运动装、内衣**；频繁选择**短裤与连衣裙** |
| 4 | 偏好**舒适时髦的内衣**，喜欢**柔软面料 + 独特设计细节**（蕾丝边、激光切割边缘）；日常装偏**轻盈透气面料**；色板是**浅粉、米色、白色**等柔和中性 |
| 5 | 偏好**舒适且功能性**的服装，尤其**休闲与内衣**；明显倾向**黑白等中性基础款**，用**橙、粉**做俏皮点缀；注重**百搭** |

> **从这些摘要描述可以看出：这个社区里的客户倾向于把休闲装和内衣一起买。**

**查询：这些客户购买的商品（原样保留，p311-312）**：

```cypher
MATCH (c:Customer)
WHERE c.summer_2019_community=133
WITH c LIMIT 10
MATCH (c)-[:SUMMER_2019]->(start)
MATCH (c)-[:FALL_2019]->(end)
WITH c, start, end
CALL {
    WITH start, end
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as nodes
    UNWIND nodes as n
    MATCH (n)-[:HAS_ARTICLE]->(a)
    WITH a LIMIT 3
    RETURN collect(a.desc) as articles
}
WITH c, articles
RETURN articles
```

**输出示例（前 3 条，p311-313）**：

| # | 购买的商品（限前 3 件） |
|---|---|
| 1 | Calf-length dress in a crinkled weave... / Calf-length dress in a crinkled weave... / **Soft, non-wired bras** in cotton jersey... |
| 2 | **High-waisted jeans** in washed superstretch denim... / **Lace push-up bra**... / **Lace push-up bra**... |
| 3 | Vest top in cotton jersey with a print motif. / **Soft, non-wired bras** in microfibre... / Chino shorts in washed cotton poplin... |
| 4 | Microfibre Brazilian briefs with laser-cut edges... / Hipster briefs in microfibre with lace trims... / Blouse in an airy weave... |
| 5 | Round-necked T-shirt in soft cotton jersey. / Round-necked T-shirt in soft cotton jersey. / Thong briefs in cotton jersey and lace... |

> [!note] 结论（p313）
> **我们把范围限制在前三件商品，以免在这里看太多数据。**
> **从购买的商品可以看出，摘要很好地概括了客户的购买行为。**

##### 10.2.2 社区与年龄组的关联（p313）

**查询：每个社区中出现频率最高的年龄组及其占比（原样保留，p313-314）**：

```cypher
MATCH (c:Customer) where c.summer_2019_community is not null
WITH  c.summer_2019_community as community, toInteger(c.age) as age,  c
WITH community,
    CASE WHEN age < 10 THEN "Young"
         WHEN 10 < age < 20 THEN "Teen"
         WHEN 20 < age < 30 THEN "Youth"
         WHEN 30 < age < 50 THEN "Adult"
         ELSE "Old"
    END as ageGroup,
    C
WITH community, ageGroup, count(*) as count
CALL {
    WITH community
    MATCH (c:Customer) where c.summer_2019_community=community
    RETURN count(*) as totalCommunity
}
WITH community, ageGroup,count, totalCommunity
WITH community, ageGroup, round(count*100.0/totalCommunity, 2) as ratio
WITH community, collect({ageGroup: ageGroup, ratio:ratio}) as data
CALL {
    WITH community, data
    UNWIND data as d
    WITH community, d
    ORDER BY d.ratio DESC
    RETURN community as c, d.ageGroup as a, d.ratio as r
    LIMIT 1
}
RETURN c as community, a as ageGroup, r as ratio
ORDER BY r DESC
```

**年龄组分档规则（必背）**：

| 条件 | 年龄组 |
|---|---|
| `age < 10` | **Young** |
| `10 < age < 20` | **Teen** |
| `20 < age < 30` | **Youth** |
| `30 < age < 50` | **Adult** |
| 其他 | **Old** |

> [!warning] 原书代码的两处问题（必须标注）
> 1. **`10 < age < 20` 这类连写比较在 Cypher 中不合法**——Cypher 不支持 Python 式链式比较，必须写成 `age > 10 AND age < 20`。**PDF 原文如此。**
> 2. 第 8 行的 `C` 是孤立的变量引用（应该是 `c`，大小写笔误），且该行 `WITH` 之后 `C` 未被使用。
> 3. 边界问题：`age` 恰好等于 10 / 20 / 30 / 50 时**不满足任何 WHEN**，会落到 `ELSE "Old"`——**10 岁的婴儿会被归为 "Old"**。这是 `CASE` 边界写法的疏漏。

**结果（原书表格，p314-315，PDF 抽取表格列错位风险已核对）**：

| Community | Age Group | Ratio |
|---|---|---|
| 1899 | Youth | **60.87** |
| 5823 | **Adult** | **56.68** |
| 770 | Youth | 47.9 |
| 1729 | Youth | 46.92 |
| 4602 | Youth | 45.71 |
| **133** | **Youth** | **44.61** |
| 921 | Youth | 44.17 |
| 3444 | Youth | 41.73 |
| 649 | Youth | 41.62 |
| 1881 | Youth | 41.26 |
| 1696 | **Old** | 41.06 |
| 2381 | Old | 40.94 |
| 6010 | Old | 37.67 |
| 713 | Youth | 37.64 |
| 760 | Youth | 36.09 |
| 1875 | Old | 35.09 |
| 2778 | Youth | 34.47 |

> [!info] 建议复习原书图表：第 315 页 - 图 10.3（Most frequently occurring age group and its ratio in every community）
> 一句话概括：每个社区的主导年龄组及其占比（降序）；
> 核心结论：**大多数社区由 20-30 岁的 Youth 主导**（最高 60.87%）；但**也存在 Adult/Old 主导的社区**（如 5823 是 Adult 56.68%）——**说明社区并非只是"年龄分组"，它是购买行为的涌现结构**。

##### 10.2.3 反例：社区 5823（Youth 不占主导）（p315）

**查询（原样保留，p315-316）**：

```cypher
MATCH (c:Customer)-[r:SUMMER_2019]->()
WHERE c.summer_2019_community=5823
WITH c, split(r.summary, '\n') AS s
WITH c, CASE WHEN s[2] <> '' THEN s[2] ELSE s[3] END AS d
RETURN d LIMIT 5
```

**五条摘要要点（p316-317）**：

| # | 摘要要点 |
|---|---|
| 1 | 强烈偏好**百搭时髦**单品，明显倾向**泳装和休闲半身裙**；色板偏**柔和色调与大地色** |
| 2 | 偏好**时髦但舒适的鞋类和泳装**；泳装上一致使用**白色和橙色**；为**儿童基础款（kids' basics）**选择**柔软有机棉** |
| 3 | 强烈偏好** relaxed 舒适风格**，尤其**儿童牛仔装（children's denim wear）**；跨多次购买一致选择**蓝色调** |
| 4 | 偏好百搭舒适服装，倾向**针织衫和柔软面料**；色为**黑、深橙、灰**，点缀粉色；**包含哺乳文胸（nursing bras）** |
| 5 | 偏好百搭时髦、融合舒适与当代设计的单品；**既选童装连衣裙又选女装**；中性色调 + 亮色点缀 |

> [!note] 全章最重要的结论（p317，必背）
> **这些摘要显示，这个社区倾向于"有孩子的人"。**
> **在观察了社区以及其中若干客户摘要之后，我们能够比"仅凭向量相似度"更好地理解购买行为。**

**原书对纯向量检索局限的明确论述（p316，必背）**：
> **当你使用某客户的向量嵌入为其做相似度搜索时，结果主要是那些"向量表示接近目标客户向量"的其他个体客户。你可能会观察到一定程度的异质性（heterogeneity）。**
> **一个重要的告诫是：当我们仅仅依赖"基于向量距离找与目标客户相似的客户"时，我们可能会错失潜在相关的推荐。**

#### 10.3 Combining collaborative filtering and content-based approaches（p318）

**两种方法的定义（p318）**：

| 方法 | 定义 |
|---|---|
| **协同过滤（Collaborative filtering）** | **基于客户相似度（基于他们的购买）来提供推荐**——我们用它构建了客户社区；**或基于商品相似度（基于它们的特征）** |
| **基于内容的过滤（Content-based filtering）** | **基于商品属性或特征来提供推荐** |

**两个场景（p318）**：

- **Scenario 1**：Filtering articles that belong to other communities（过滤掉属于其他社区的商品）
- **Scenario 2**：Filtering articles by characteristics and belonging to other communities（按特征 + 社区双重过滤）

##### 10.3.1 Scenario 1: 过滤掉属于其他社区的商品（p318）

**客户**：community **1696**，客户 ID `000ae8a03447710b4de81d85698dfc0559258c93136650efc2429fcca80d699a`

**① 查看该客户的购买摘要（原样保留，p319）**：

```cypher
MATCH (c:Customer)-[r:SUMMER_2019]->()
WHERE c.id='000ae8a03447710b4de81d85698dfc0559258c93136650efc2429fcca80d699a'
WITH c, split(r.summary, '\n') AS s
WITH c, CASE WHEN s[2] <> '' THEN s[2] ELSE s[3] END AS d
RETURN d
```

**输出（p319）**：
> "The customer's fashion preferences indicate a strong inclination towards comfortable yet stylish pieces, often favoring soft fabrics and relaxed fits. The choices reflect a taste for versatile items that can be dressed up or down, particularly in a palette that leans towards darker shades with hints of pink. Overall, there is a notable emphasis on casual wear that combines simplicity with a touch of elegance."

**② 完整推荐查询（原样保留，p319-322）**：

```cypher
MATCH (c:Customer {id:'000ae8a03447710b4de81d85698dfc0559258c93136650efc2429fcca80d699a'})
WITH c
CALL {
-- 3. Get the articles purchased by this customer:
    WITH c
    MATCH (c)-[:SUMMER_2019]->(start)
    MATCH (c)-[:FALL_2019]->(end)
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns
    UNWIND txns as txn
    MATCH (txn)-[:HAS_ARTICLE]->(a)
    WITH DISTINCT a
    RETURN collect(a) as articles
}
WITH c, articles, c.summer_2019_community as community
CALL {
-- 4. Get the articles purchased by customers in the same community as the original customer:
    WITH community
    MATCH (inc:Customer) WHERE inc.summer_2019_community = community
    MATCH (inc)-[:SUMMER_2019]->(start)
    MATCH (inc)-[:FALL_2019]->(end)
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns
    UNWIND txns as txn
    MATCH (txn)-[:HAS_ARTICLE]->(a)
    WITH DISTINCT a
    RETURN collect(a) as inCommunityArticles
}
WITH c, articles, community, inCommunityArticles
CALL {
-- 5. Get the articles purchased by customers that are not in the same community as the original customer:
    WITH community
    MATCH (outc:Customer) WHERE outc.summer_2019_community is not null and outc.summer_2019_community <> community
    MATCH (outc)-[:SUMMER_2019]->(start)
    MATCH (outc)-[:FALL_2019]->(end)
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns
    UNWIND txns as txn
    MATCH (txn)-[:HAS_ARTICLE]->(a)
    WITH DISTINCT a
    RETURN collect(a) as outCommunityArticles
}
WITH c, articles, community, inCommunityArticles, outCommunityArticles
-- 6. Remove the articles purchased by customers outside the community the original customer belongs to:
WITH c, articles, apoc.coll.subtract(inCommunityArticles, outCommunityArticles) as onlyInCommunity
-- 7. Remove the articles purchased by the original customer from the onlyInCommunityArticles:
WITH c, apoc.coll.subtract(onlyInCommunity, articles) as notPurchasedButInCommunity
-- 8. Provide 10 recommended articles from the remaining list:
UNWIND notPurchasedButInCommunity as article
RETURN article.id as id, article.desc as desc
LIMIT 10
```

**八步逻辑（原书描述，p322）**：

1. 先拿到**该客户购买的商品**
2. 取出**该客户所属社区的所有商品**
3. 取出**属于其他社区的客户购买的所有商品**
4. 得到**仅被本社区客户购买的商品子集**（`inCommunity − outCommunity`）
5. **从这个集合中移除该客户已购买的商品**
6. 剩下的作为推荐提供
7. **限制为 10 件**（为简单与演示；原书提示：**可以看全部商品，也许按其他方面分组，提供不同的推荐**）
8. 返回 `id` 与 `desc`

**推荐结果（p322-323）**：

| Id | Desc |
|---|---|
| `0708679001` | Slim-fit, ankle-length jeans in washed, superstretch denim with a high waist, zip fly, fake front pockets and real back pockets. |
| `0834749001` | Oversized jumper in a soft rib knit containing some wool with a polo neck, low dropped shoulders, long, voluminous sleeves, and wide ribbing at the cuffs and hem. The polyester content of the jumper is recycled. |
| `0513701002` | V-neck T-shirts in organic cotton jersey. |
| `0522374003` | Jumper in a soft, fine knit with dropped shoulders, long sleeves and gently rounded hem. |
| `0522374001` | Jumper in a soft, fine knit with dropped shoulders, long sleeves and gently rounded hem. |
| `0687041002` | Long-sleeved, fitted top in soft, organic cotton jersey with a deep neckline, buttons at the top and a rounded hem. |
| `0724567004` | Pyjamas with a strappy top and shorts in soft satin with lace details... |
| `0785086001` | Short satin nightslip with a V-neck, lace trims at the top and hem, and adjustable spaghetti shoulder straps. |
| `0725353002` | Bell-shaped, knee-length skirt in woven fabric with a high waist and a concealed zip and hook-and-eye fastening in one side. Lined. |
| `0604655007` | Pyjamas in printed cotton jersey. Short-sleeved top with a round neck... |

> [!note] 结论（p323）
> **这些推荐看起来确实符合该客户的购买摘要。**
> （该客户偏好"舒适但时髦、柔软面料、宽松版型、偏深色带粉调、休闲" → 推荐的是针织衫、T 恤、睡衣、半身裙、修身牛仔，高度吻合。）

> [!info] 建议复习原书图表：第 323 页 - 图 10.4（Recommendations by filtering out the articles purchased by a customer and by customers outside the community）
> 一句话概括：Scenario 1 的 10 条推荐结果；
> 核心结论：**"本社区买过 − 其他社区也买过 − 我买过" 这个双重差集，能得到与购买摘要高度一致的推荐品**。

##### 10.3.2 Scenario 2: 按特征 + 社区双重过滤（p324）

**思路（p324）**：
> 在这个场景中，我们想**把商品特征加入查询**。这意味着，对一个客户，我们**首先找到该社区购买的、具有特定特征的所有商品**。
> 然后**找出这些商品所属的社区**，并**移除属于其他社区的商品**。

**客户**：community **5823**，客户 ID `00281c683a8eb0942e22d88275ad756309895813e0648d4b97c7bc8178502b33`

**① 查看该客户购买的商品及其 Section（原样保留，p324-325）**：

```cypher
MATCH (c:Customer) where c.id='00281c683a8eb0942e22d88275ad756309895813e0648d4b97c7bc8178502b33'
WITH c
CALL {
    WITH c
    MATCH (c)-[:SUMMER_2019]->(start)
    MATCH (c)-[:FALL_2019]->(end)
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns
    UNWIND txns as txn
    MATCH (txn)-[:HAS_ARTICLE]->(a)-[:HAS_SECTION]->(s)
    WITH DISTINCT a,s
    RETURN collect({section:s.name, article:a.desc}) as articles
}
return articles
```

**输出（p325-326）**：4 条，其中 **3 条 section 为 `Kids Boy`**，1 条为 `Divided Collection`：

| Article | Section |
|---|---|
| 5-pocket jeans in washed stretch denim in a relaxed fit with an adjustable elasticated waist... | **Kids Boy** |
| 5-pocket jeans in washed stretch denim with hard-worn details in a relaxed fit... | **Kids Boy** |
| Short dress in woven fabric with a collar, buttons down the front and a yoke at the back... | Divided Collection |
| Dungarees in washed stretch denim with a three-part chest pocket, adjustable straps... | **Kids Boy** |

> [!note] 关键观察（p326）
> **由于这个客户在从 "Kids Boy" section 购买服装，让我们检索属于这个 section 的推荐。**
> （这与 10.2.3 的结论一致：社区 5823 是"有孩子的人"社区。）

**② 带 Section 过滤的完整推荐查询（原样保留，p326-329）**：

```cypher
MATCH (c:Customer {id:'00281c683a8eb0942e22d88275ad756309895813e0648d4b97c7bc8178502b33'})
MATCH (s:Section) WHERE s.name='Kids Boy'
WITH c,s
CALL {
-- 3. Get the articles purchased by this customer that belong to the section of importance:
    WITH c,s
    MATCH (c)-[:SUMMER_2019]->(start)
    MATCH (c)-[:FALL_2019]->(end)
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns
    UNWIND txns as txn
    MATCH (txn)-[:HAS_ARTICLE]->(a)-[:HAS_SECTION]->(s)
    WITH DISTINCT a
    RETURN collect(a) as articles
}
WITH c, articles, s, c.summer_2019_community as community
CALL {
-- 4. Get the articles that belong to the section of importance purchased by customers in the same community:
    WITH community, s
    MATCH (inc:Customer) WHERE inc.summer_2019_community = community
    MATCH (inc)-[:SUMMER_2019]->(start)
    MATCH (inc)-[:FALL_2019]->(end)
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns, s
    UNWIND txns as txn
    MATCH (txn)-[:HAS_ARTICLE]->(a)-[:HAS_SECTION]->(s)
    WITH DISTINCT a
    RETURN collect(a) as inCommunityArticles
}
WITH c, articles, community, inCommunityArticles, s
CALL {
-- 5. Get the articles that belong to the section of importance purchased by customers in the communities outside:
    WITH community, s
    MATCH (outc:Customer) WHERE outc.summer_2019_community is not null and outc.summer_2019_community <> community
    MATCH (outc)-[:SUMMER_2019]->(start)
    MATCH (outc)-[:FALL_2019]->(end)
    MATCH p=(start)-[:NEXT*]->(end)
    WITH nodes(p) as txns, s
    UNWIND txns as txn
    MATCH (txn)-[:HAS_ARTICLE]->(a)-[:HAS_SECTION]->(s)
    WITH DISTINCT a
    RETURN collect(a) as outCommunityArticles
}
WITH c, articles, community, inCommunityArticles, outCommunityArticles
-- 6. Remove the articles purchased by customers outside the community from the articles purchased by customers in the community:
WITH c, articles, apoc.coll.subtract(inCommunityArticles, outCommunityArticles) as onlyInCommunity
-- 7. Remove the articles purchased by the original customer:
WITH c, apoc.coll.subtract(onlyInCommunity, articles) as notPurchasedButInCommunity
-- 8. Provide 10 of these articles as recommendations:
UNWIND notPurchasedButInCommunity as article
RETURN article.id as id, article.desc as desc
LIMIT 10
```

**与 Scenario 1 的差异（必背）**：

| 维度 | Scenario 1 | Scenario 2 |
|---|---|---|
| 额外约束 | 无 | **加 `MATCH (s:Section) WHERE s.name='Kids Boy'`，且每个子查询都加 `-[:HAS_SECTION]->(s)`** |
| 语义 | **纯协同过滤**（社区内/外差集） | **协同过滤 + 基于内容**（社区差集 ∧ 指定 Section） |
| 注意点 | — | 子查询里 `WITH nodes(p) as txns, s` —— **必须把 `s` 一起带下去**，否则子查询内无法引用外部变量 |

**推荐结果（p329-330）**：

| Id | Desc |
|---|---|
| `0505507003` | 5-pocket slim-fit jeans in washed stretch denim with an adjustable elasticated waist and zip fly. |
| `0704150011` | Long-sleeved top in sweatshirt fabric with a motif on the front and ribbing around the neckline, cuffs and hem. |
| `0701969005` | Shorts in soft, patterned cotton twill with an elasticated drawstring waist, fake fly and side pockets. |
| `0595548001` | Shorts in soft, washed denim with an elasticated drawstring waist and a back pocket. |
| `0704150006` | Long-sleeved top in sweatshirt fabric with a motif on the front and ribbing around the neckline, cuffs and hem. |
| `0626380001` | Top in soft, patterned cotton jersey with long sleeves, an open chest pocket and slits at the hem. Slightly longer at the back. |
| `0701972005` | Shorts in woven fabric with an adjustable elasticated waist and decorative drawstring. Zip fly and button, diagonal side pockets and welt back pockets. |
| `0771489001` | T-shirts in airy cotton jersey with a chest pocket and short slits in the sides. Longer at the back. |
| `0705911001` | Vest top in cotton jersey with a print motif and a ribbed trim around the neckline and armholes. |
| `0666327011` | T-shirt in soft cotton jersey with a motif on the front. |

> [!info] 建议复习原书图表：第 330 页 - 图 10.5（Recommendations that consider purchases and article attributes by filtering out the articles purchased by the customer and by customers outside the community）
> 一句话概括：Scenario 2 的 10 条推荐结果；
> 核心结论：**加了 Section = "Kids Boy" 的内容过滤后，推荐全部落在童装范畴**（童装牛仔、童装卫衣、童装短裤、童装 T 恤），**精准度显著提升**——这就是协同过滤与内容过滤结合的价值。

#### 10.4 Summary（p330）

- 本章我们看了**如何超越基础推荐应用**，**利用图算法增强图**并提供**更合适的推荐**。
- 我们探索了如何用 **[[KNN]] 相似度算法**与**[[社区检测]]**来获得数据中**隐藏的洞察**。
- **本章的演示展示了：通过使用这些方法，我们可以基于其他客户的相似购买，提供不同类型的推荐。**
- → **接下来的章节：如何在云上部署这些应用，以及可以遵循哪些部署最佳实践。**

---

## Part 4：Deploying Your GenAI Application in the Cloud（p331）

> [!abstract] Part 4 主线
> 最后一部分聚焦**从开发走向生产**：Ch11 **如何选云平台**（可扩展性、成本、服务集成）→ Ch12 **在 Google Cloud 上实操部署** → Ch13 **全书回顾（Epilogue）**。
> 包含章节：**Chapter 11 / 12 / 13**。

### 第 11 章 Choosing the Right Cloud Platform for GenAI Applications（p333）

> [!abstract] 本章主线
> 无代码的**选型章**。三个板块：**① 云为什么是 GenAI 的必需品 + 各家的专属 AI 服务** → **② 四大关键考量（可扩展性/性能、成本、安全合规）** → **③ 六步决策框架**。
> 全章的价值在**五张三云对比表**（图 11.1 / 11.2 / 11.5 / 11.6 / 11.7），建议全部记下来。

本章主题（p334）：

1. Understanding cloud computing options for GenAI
2. Picking a cloud platform for GenAI applications: key considerations
3. Making the right choice: a decision-making framework for selecting your cloud platform

#### 11.1 Understanding cloud computing options for GenAI applications（p334）

> [!note] 本章的定位（p334，重要）
> 关于云的讨论**传统上聚焦在服务模型（IaaS、PaaS、SaaS）和部署类型（public、private、hybrid）**；
> **本节把焦点转移到"云提供商在支持专属 AI 服务方面扮演的独特角色"，以及"为什么云对 GenAI 不可或缺"。**

##### 11.1.1 The cloud: an indispensable foundation of GenAI（p334）

**五个优势（必背）**：

| 优势 | 说明 |
|---|---|
| **Scalability for growing workloads** | **GenAI 模型训练和部署可能需要数千个 GPU 或 TPU**。云平台允许你**动态扩展资源**来满足这些需求，**无需前期基础设施投入** |
| **Cost efficiency** | **按使用付费（pay-as-you-go）**，你只为使用的资源付费，相比维护本地基础设施是**高性价比**选择 |
| **Global accessibility** | 云平台提供**地理分布的数据中心**，确保**低延迟访问 AI 服务**以及跨区域的部署灵活性 |
| **Reliability and security** | 提供**企业级安全与高可用性**，确保你的 GenAI 应用**既安全又有韧性** |
| **Collaboration and integration** | GenAI 工作流常涉及**跨职能团队**。云提供**协作环境**与**与流行开发工具的集成**，简化流程 |

> **有了云，企业可以克服高基础设施成本与复杂性的障碍，转而专注于构建创新的 AI 驱动解决方案，交付真实世界的影响。**

##### 11.1.2 Specialized AI services by different cloud providers（p335）

**四类专属 AI 服务（p335-336）**：

| 类别 | 说明 |
|---|---|
| **Pre-trained models and APIs** | 获得**开箱即用的 AI 能力**，如文本生成、语音识别、图像分析，**省去从零训练模型** |
| **Custom AI training services** | 在**自定义数据集**上训练与微调模型的工具，更易构建**领域特定**的 AI 应用 |
| **Managed AI workflows** | 自动化工具，覆盖**数据预处理、模型训练、评估、部署**，**降低开发流程复杂度** |
| **Integration with data services** | 与存储和数据库方案的**无缝连接**，用于管理 GenAI 所需的海量数据集 |

**【表 1】三家 AI 能力对比（图 11.1，p336-337，必背）**：

| Capability | **Google Cloud（Vertex AI）** | **AWS（SageMaker）** | **Microsoft Azure（Azure AI and ML）** |
|---|---|---|---|
| **Pre-trained models and APIs** | **Gemini models 和 Model Garden**（开源与专有的基础模型）；面向 **NLP、语音、视觉、结构化数据**任务的 AI APIs | **AWS Bedrock**（支持多种基础模型，如 **Anthropic Claude、Meta Llama、AI21**）；面向**文本、图像、视频、语音**的 AI APIs | **Azure AI Model Catalog**，含多样开源与专有模型（如 **OpenAI GPT-4、Meta Llama**）；面向 **NLP、视觉、语音**的 **Cognitive Services APIs** |
| **Custom AI training services** | **Vertex AI 自定义模型训练**，含 **AutoML 与微调**；支持 **PyTorch、TensorFlow、JAX** | **SageMaker AI**，既有预训练模型也支持**自定义训练 Docker 镜像** | **Azure ML**，含 **AutoML、微调能力、内置 ML 流水线** |
| **Managed AI workflows** | **Vertex AI pipelines**，用于 **MLOps 自动化** | **SageMaker pipelines** 覆盖完整 ML 生命周期自动化；**Amazon Step Functions** 用于工作流编排 | **Azure ML pipelines** 用于自动化 AI 工作流，并与数据工程工具集成 |
| **Integration with data services** | **BigQuery ML**（库内 ML）、**Cloud Storage**、**Dataflow**（可扩展 AI 数据流水线） | **AWS S3、Redshift ML、Glue**，用于 ETL 与 AI 驱动的 analytics | **Azure Synapse、Data Lake、Databricks**，用于 AI 驱动的数据分析与处理 |

> [!info] 建议复习原书图表：第 337 页 - 图 11.1（Comparison of AI capabilities of various cloud providers）
> 一句话概括：四行（预训练模型 / 定制训练 / 托管工作流 / 数据集成） × 三列（GCP / AWS / Azure）的能力矩阵；
> 核心结论：**三家能力高度重叠，差异主要在"模型来源"和"数据服务生态"**——GCP 押 Gemini + BigQuery，AWS 押 Bedrock 多模型 + S3/Redshift，Azure 押 OpenAI 合作 + Synapse/Databricks。

#### 11.2 Picking a cloud platform for GenAI applications: key considerations（p337）

**核心观点（p337）**：为 GenAI 应用选择合适的云平台**不仅仅是比较功能和定价**。每个平台都有**独特的优势与权衡（trade-offs）**，理解它们对确保平台**与项目目标、预算和运维需求对齐**至关重要。

##### 11.2.1 Scalability and performance（p338）

**四个考量（p338-339）**：

| 考量 | 说明 |
|---|---|
| **Elastic scaling（弹性伸缩）** | 寻找**支持 autoscaling** 的平台，能**基于工作负载强度自动调整资源**。这确保你在低活跃期**不为未使用资源付费**，同时仍能**满足峰值需求** |
| **High-performance hardware（高性能硬件）** | 评估 **GPU、TPU 或 FPGA** 的可得性，它们能**显著加速训练与推理任务**。Google Cloud、AWS、Azure 都为此类硬件提供广泛支持 |
| **Regional availability and latency** | 对服务全球用户的应用，确保平台有**广泛的数据中心网络**，以**最小化延迟**并在各区域提供一致性能 |
| **Batch and real-time processing** | 考虑平台能否高效处理**批处理任务**（如批量训练作业）和**实时需求**（如生成聊天机器人响应） |

**【表 2】GenAI 工作负载处理能力对比（图 11.2，p339-340，必背）**：

| Factor | **Google Cloud（Vertex AI）** | **AWS（SageMaker）** | **Microsoft Azure（Azure AI and ML）** |
|---|---|---|---|
| **Elastic scaling** | **AutoML 和 AI Platform 基于工作负载自动伸缩**，并与 **Kubernetes（GKE）** 集成以实现容器化伸缩 | **AutoScaling Groups 与 SageMaker** 为训练和推理工作负载自动化伸缩 | **Virtual Machine Scale Sets 与 Azure Machine Learning Autoscale** 用于 AI/ML 工作负载 |
| **High-performance hardware** | **TPU、NVIDIA GPU（A100、H100）、自研 AI 芯片（Axion）** | **AWS Inferentia、NVIDIA GPU、Trainium**（用于深度学习加速） | **NVIDIA GPU、FPGA、基于 AMD 的虚拟机** |
| **Latency and regional availability** | 数据中心遍布 **35+ 区域**；在**北美、欧洲、亚太**有强劲存在 | **全球覆盖最广（32+ 区域）**；高速跨区域网络 | 数据中心遍布 **60+ 区域**；**混合云选项强** |
| **Batch processing** | 通过 **Vertex AI pipelines 和 AI platform jobs** 支持批量推理 | **Managed batch transform jobs**，用于大规模 ML 推理 | **Azure ML pipelines** 支持批量预测与大数据集处理 |
| **Real-time processing** | 通过 **Vertex AI Endpoints** 提供低延迟预测 | **SageMaker Real-Time Inference**，带自动伸缩 | **Azure ML Endpoints**，用于低延迟模型服务 |

> [!note] 原书结论（p340）
> **选择云提供商时，你应当把可扩展性和性能纳入考量，但也要确保兼顾效率、成本效益，以及对用户需求的响应能力。**

> [!info] 建议复习原书图表：第 340 页 - 图 11.2（GenAI workload processing capabilities of various cloud platforms）
> 一句话概括：弹性伸缩 / 硬件 / 延迟与区域 / 批处理 / 实时 五行的三云对比；
> 核心结论：**GCP 有 TPU 独家优势，AWS 区域数最多，Azure 区域最广（60+）且混合云最强**——这是三者最可辨识的差异点。

##### 11.2.2 Cost and pricing models（p340）

**成本维度（p340-341）**：GenAI 应用在**算力、存储、数据传输、以及专属 AI 服务的额外费用**多个维度上产生成本。

**五项定价考量（p341-343，必背）**：

| 考量 | 说明 | 关键数字 |
|---|---|---|
| **Pay-as-you-go pricing** | 按使用计费，只为消耗的资源付费。**适合资源需求波动的动态工作负载**，**消除前期基础设施投入** | 例：电商公司在**黑色星期五**等高峰期扩容、淡季缩容 |
| **Reserved instances and discounts** | 若承诺**长期使用计划（如 1 或 3 年）**，许多平台提供**显著折扣（最高 75%）**。适合**可预测的工作负载**（如流量稳定的推理模型托管） | **最高 75% 折扣** |
| **Spot instances** | 以**显著更低价格**提供未使用的算力，但**若平台需要资源给更高优先级任务，可能被中断**。适合**非关键或批处理**（如可容忍中断的模型训练） | **AWS Spot Instances / Google Preemptible VMs，相比按需定价最高省 90%** |
| **Data storage costs** | 理解 **hot（频繁访问）、warm、cold（归档）** 分层存储选项 | Amazon S3 与 Google Cloud Storage 提供**分层定价** |
| **Data transfer costs** | **跨区域、跨服务、跨平台移动数据**会产生显著费用。特别注意 **egress costs（数据出云）** | 例：欧洲与美国之间频繁的跨区域数据传输会很贵 |

**【表 3】按需定价对比（图 11.3，p341）**：

| Provider | Pricing Details | Pricing Link |
|---|---|---|
| **Google Cloud** | Compute Engine 与 AI 服务**按秒/分/小时计费**。支持 autoscaling | https://cloud.google.com/pricing/ |
| **AWS** | **EC2 On-Demand Instances 按秒/分计费**。支持动态伸缩 | https://aws.amazon.com/pricing/ |
| **Azure** | Virtual Machines 与 AI 服务**按秒使用计费** | https://azure.microsoft.com/en-in/pricing |

**【表 4】数据传输成本对比（图 11.4，p343）**：

| Provider | Pricing Details | Pricing Link |
|---|---|---|
| **Google Cloud** | 费用**按区域而异**，**区域内传输免费** | https://cloud.google.com/storage-transfer/pricing |
| **AWS** | 对**跨区域与互联网数据传输**收费 | https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer |
| **Azure** | **超出免费额度后收取 egress 费用** | https://azure.microsoft.com/en-us/pricing/details/bandwidth/ |

**成本管理与监控工具（p343-344）**：

| 平台 | 工具 |
|---|---|
| **AWS** | **Cost Explorer** —— 追踪使用模式并识别省钱机会 |
| **Google Cloud** | **Billing Reports** —— 提供跨项目支出的实时洞察 |
| **Azure** | **Cost Management** —— 支持预测与预算分配 |

**Free tiers and trial credits**：许多平台提供**免费层服务或试用额度**，让你在不产生即时成本的情况下试验功能（如 **Google Cloud Free Tier** 与 **AWS Free Tier**）。

**三项成本优化策略（p344-345）**：

| 策略 | 做法 |
|---|---|
| **Right-sizing resources** | **持续监控使用情况并适当伸缩资源**，避免为空闲容量付费。可用 **Google Cloud Recommender、AWS Compute Optimizer、Azure Advisor** 分析使用模式并给出优化建议；实施**自动伸缩策略**（AWS Auto Scaling、Google Managed Instance Groups、Azure Scale Sets）；**按性能需求选对实例类型**；用**无服务器**（AWS Lambda、Google Cloud Functions、Azure Functions）与**容器化**（Kubernetes）进一步优化 |
| **Data lifecycle management** | **使用合适的存储分层**，为不常访问的数据优化成本 |
| **Centralized billing** | **把多个账号或项目合并到一个计费系统**，简化追踪并优化批量定价 |

##### 11.2.3 Security and compliance（p345）

> [!warning] 责任边界（原书明确，p345，必背）
> **虽然 Google Cloud、AWS 和 Azure 这些领先云提供商提供健壮的安全特性，但基于用例正确配置其中许多特性是"用户"的责任。**
> 有些安全特性（如**基本的静态加密**和**身份管理**）**默认启用**；
> 其他（如**自定义 RBAC** 和**合规配置**）**需要手动设置**。

**官方最佳实践文档**：

- Google Cloud security best practices：https://cloud.google.com/security/best-practices?hl=en
- AWS security best practices：https://aws.amazon.com/security/
- Azure security best practices：https://learn.microsoft.com/en-us/security/

**四项关键安全配置（p346-349）**：

**① Data encryption（数据加密）**：

| 场景 | 要求 |
|---|---|
| **In transit（传输中）** | 在系统或服务间移动的数据应使用 **TLS/SSL** 等安全协议。**某些情况下需要手动设置**，例如强制服务间数据移动使用 TLS/SSL 连接 |
| **At rest（静态）** | 存储在数据库、文件系统或对象存储中的数据应使用 **AES-256** 等健壮算法加密，**大多数云存储服务默认启用**；但用户可**配置自定义加密密钥**以增强安全 |

**【表 5】加密配置对比（图 11.5，p346-348，必背）**：

| Cloud Provider | Encryption at Rest | Encryption in Transit | Documentation |
|---|---|---|---|
| **Google Cloud** | 使用 **Google 管理的密钥**默认加密；用户可通过 **Cloud KMS** 配置 **Customer-Managed Encryption Keys（CMEKs）** | **默认使用 TLS/SSL**；为 APIs 与数据库提供额外加密选项 | https://cloud.google.com/docs/security/overview/whitepaper |
| **AWS** | **AWS S3、RDS、EBS 加密默认启用**；**AWS KMS** 允许客户管理的密钥加密 | 使用 **AWS Certificate Manager 与 TLS 设置**强制实施 | https://docs.aws.amazon.com/whitepapers/latest/logical-separation/encrypting-data-at-rest-and--in-transit.html |
| **Azure** | **Blob Storage、SQL、Disks 默认启用静态加密**；可通过 **Azure Key Vault** 使用 **Customer-Managed Keys（CMKs）** | 使用 **TLS/SSL** 做传输中加密；提供额外网络加密设置 | https://learn.microsoft.com/en-us/azure/security/fundamentals/encryption-overview |

**② Identity and access management（IAM）**：

| 机制 | 说明 |
|---|---|
| **RBAC（基于角色的访问控制）** | IAM 通过**给用户和服务分配角色**（如 Admin、Developer、Viewer）实现**细粒度权限**，确保**仅授予所需的最小访问** |
| **MFA（多因素认证）** | 要求用户**通过密码之外的额外认证因素**（如 SMS 或认证器 App）验证身份 |
| **与企业身份提供商集成** | 使用 **Azure Active Directory（AAD）、AWS IAM Identity Center、Google Cloud IAM** 实现 **SSO（单点登录）与联合认证** |

**③ Network security（网络安全）**：

| 工具 | 说明 |
|---|---|
| **VPCs（虚拟私有云）** | 允许用户在云基础设施内创建**隔离的网络环境**，确保对敏感资源的受控访问 |
| **Firewalls and private endpoints** | 云原生防火墙与私有连接选项（**AWS PrivateLink、Azure Private Link、Google Private Service Connect**）保护内部流量，同时**限制暴露到公共网络** |
| **Logging and monitoring** | **Google Cloud VPC Service Controls、AWS VPC Flow Logs、Azure Network Watcher** 实时检测并响应可疑活动 |

**④ Threat detection and incident response（威胁检测与事件响应）**：

| 能力 | 说明 |
|---|---|
| **Anomaly detection and intrusion prevention** | 内置安全工具**用机器学习**识别可疑活动、未授权访问与潜在威胁 |
| **Automated incident response** | 云提供商提供**自动化修复服务**来控制安全威胁，**减少人工干预需求** |
| **Security event logging** | 威胁情报服务收集、分析并响应安全事件，与 **SIEM** 平台集成做高级监控 |

**合规与监管要求（p349-351）**：

| 要求 | 说明 |
|---|---|
| **Regulatory standards** | 云提供商符合多种行业标准，但**需要手动设置**以确保业务特定的遵从。**HIPAA**（医疗应用处理 **PHI**）、**GDPR**（欧盟公民个人数据，要求**明确的用户同意机制**）、**SOC 2**（云服务遵循严格的数据安全与隐私控制）。例：**Azure Compliance Manager** 提供预配置模板 |
| **Data residency and sovereignty** | 数据主权法要求企业在**特定地理区域内存储和处理数据**。**这不是预配置的**——云提供商提供区域数据存储选项，但**企业必须手动选择数据驻留设置** |
| **Auditability（可审计性）** | **审计日志部分默认启用**，但**自定义合规需求需要手动配置**。例：**AWS CloudTrail** 与 **Azure Monitor Logs** 提供全面审计能力 |
| **Certifications and trust programs** | 云提供商参与外部认证与信任计划。三大云**都符合全球认证**，但**组织必须确保其云配置与自身用例的合规需求对齐** |

**【表 6】合规认证对比（图 11.6，p351-352，必背）**：

| Certification | Google Cloud | AWS | Azure |
|---|---|---|---|
| **ISO 27001**（信息安全管理） | Compliant | Compliant | Compliant |
| **PCI DSS**（支付卡行业数据安全标准） | Compliant | Compliant | Compliant |
| **FedRAMP**（美国政府安全合规） | Compliant（**FedRAMP High，仅限部分服务**） | Compliant（**FedRAMP High，面向 GovCloud**） | Compliant（**FedRAMP High，面向政府服务**） |
| **SOC 2**（客户数据安全处理） | Compliant | Compliant | Compliant |
| **HIPAA**（医疗数据保护） | Compliant（**需手动设置**） | Compliant（**需手动设置**） | Compliant（**需手动设置**） |
| **GDPR**（欧盟数据） | Compliant | Compliant | Compliant |

> [!note] 关键区分
> **HIPAA 需要"手动设置"，而 ISO 27001 / PCI DSS / SOC 2 是"certified"（已认证）。**
> 这个区分很重要：**认证 ≠ 你的应用自动合规**，HIPAA 尤其要求用户在配置层面自己动手。

##### 11.2.4 Best practices for security and compliance in GenAI deployments（p352）

**四条最佳实践（p352-353，必背）**：

| 实践 | 说明 |
|---|---|
| **Regular security audits** | **定期审查并更新安全配置**，以应对新威胁 |
| **Automated compliance checks** | **使用云原生工具持续监控并强制执行合规要求** |
| **Shared responsibility model（共担责任模型）** | **理解你与云提供商之间的责任划分——提供商负责保护基础设施，你负责保护应用与数据** |
| **Data minimization（数据最小化）** | **只存储应用必需的数据**，以降低安全风险暴露面 |

**【表 7】安全能力对比（图 11.7，p353，必背）**：

| Best Practice | **Google Cloud** | **AWS** | **Azure** |
|---|---|---|---|
| **Security Audits** | **Security Command Center、Cloud Audit Logs** | **AWS Security Hub、AWS Inspector** | **Microsoft Defender for Cloud、Azure Security Center** |
| **Automated Compliance Checks** | **Assured Workloads、Policy Intelligence** | **AWS Config、Audit Manager、AWS Artifact** | **Azure Policy、Compliance Manager** |
| **Shared Responsibility Model** | 关于共享安全最佳实践的文档 | 清晰的 AWS 共享安全模型 | Azure 的共享安全责任指南 |
| **Data Minimization** | **Data Loss Prevention（DLP）API、云存储生命周期策略** | **Amazon Macie（面向 S3 的 DLP）、IAM 数据访问策略** | **Azure Purview（数据治理）、DLP** |
| **Compliance Frameworks** | HIPAA、GDPR、FedRAMP、ISO 27001、PCI DSS（**已认证**） | 同左（**已认证**） | 同左（**已认证**） |

**延伸资源（p354）**：

- Google Cloud security and compliance：https://cloud.google.com/compliance?hl=en
- AWS security and compliance：https://aws.amazon.com/compliance/
- Azure security and compliance：https://learn.microsoft.com/en-us/compliance/
- **Cloud Security Alliance（CSA）STAR 数据库**（公开可访问的安全评估库）：https://cloudsecurityalliance.org/star

##### 11.2.5 Key takeaways（p355）

> [!note] 三云定位一句话（原书总结，必背）
> - **Google Cloud 擅长 AI 分析与端到端机器学习工作流**，具有**强大的数据集成能力**。
> - **AWS 提供无与伦比的可扩展性与省钱选项**，非常适合**高容量与灵活的工作负载**。
> - **Microsoft Azure 以混合云支持和企业级 AI 服务见长**，服务于**基础设施需求多样的企业**。

#### 11.3 Making the right choice: a decision-making framework for selecting your cloud platform（p355）

**框架定位（p355-356）**：为 GenAI 应用选择合适的云平台是一个**多面决策**，取决于项目的**独特需求、优先级与约束**。**结构化框架通过提供清晰的方法来简化这一过程**，基于**可扩展性、成本、专属特性、合规性**等因素评估平台。

**六步决策流程（p356-358，必背）**：

**① Define your requirements and priorities（定义需求与优先级）**：

| 维度 | 要回答的问题 |
|---|---|
| **Performance needs** | 评估算力与存储需求。**你需要 GPU、TPU 还是高性能存储？** |
| **Scalability requirements** | 你的工作负载**是稳定的还是波动显著**？这会影响你对动态伸缩的需求 |
| **AI-specific features** | 识别必需的 AI 工具或服务，如**预训练模型、APIs、自定义模型训练能力** |
| **Budget constraints** | 设定明确预算，并确定**应对意外成本的灵活度** |
| **Compliance and security** | 确保所选平台**遵循行业法规**（如 HIPAA、GDPR）并提供健壮的安全措施 |

**② Shortlist potential providers（初筛候选）**，四条标准：

| 标准 | 说明 |
|---|---|
| **AI services and tools** | 评估 **Google Cloud（Vertex AI）、AWS（SageMaker）、Azure（Cognitive Services）** 的 GenAI 产品 |
| **Cost models** | 比较定价结构，包括**按需、预留实例、spot 实例** |
| **Integration and ecosystem** | 考虑与**现有工具、框架、工作流**的兼容性（如 **TensorFlow、PyTorch** 或数据服务） |
| **Regional availability** | 确保提供商在**对应用性能与合规关键的地区**有数据中心 |

**③ Evaluate trade-offs（评估权衡）**：

| 权衡 | 要回答的问题 |
|---|---|
| **Performance versus cost** | 提供商能否**在你预算内的价位**提供你需要的性能？ |
| **Flexibility versus specialization** | 你是在优先**跨多种任务的灵活性**，还是需要**高度专用的 GenAI 工具**？ |
| **Support and reliability** | 评估提供商的支持产品与可靠性记录，**对关键工作负载尤其重要** |

**④ Leverage decision-making tools（借助决策工具）**：

| 工具类型 | 例子 |
|---|---|
| **Cost calculators** | **AWS Pricing Calculator、Google Cloud Pricing Estimator、Azure Cost Management** |
| **Trials and free tiers** | 利用免费层或试用额度**在承诺前测试服务** |
| **Performance benchmarks** | 查阅公开基准，或**自己跑测试**（模型训练、推理、数据传输任务） |

**⑤ Future-proof your decision（面向未来）**：

| 考量 | 说明 |
|---|---|
| **Long-term cost efficiency** | 评估**预留实例或混合模型**等选项以控制长期成本 |
| **Evolving AI needs** | 考虑平台能否支持**新兴 AI 技术**或随项目增长的伸缩需求 |
| **Vendor lock-in risks** | 评估**应用的可移植性**，以及**未来切换提供商是否可行** |

**⑥ Make a data-driven decision（数据驱动决策）**：

> **把你的发现整合进一个对比矩阵（comparison matrix），按关键标准（成本、性能、可扩展性、合规性、特性支持）给每个提供商打分。**
> **根据每个标准对项目的重要性分配权重，然后用这些分数识别出最合适的平台。**

#### 11.4 Summary（p358）

- 本章探索了**在云中部署 GenAI 应用的关键考量**。
- 先强调了**专属 AI 服务的重要性**以及**云在支持 GenAI 可扩展性与性能需求方面的角色**。
- 然后讨论了评估云平台的关键因素：**成本、安全、合规、特性产品**。
- 对 **Google Cloud、AWS、Microsoft Azure** 的详细分析突出了它们**独特的优势、定价模型，以及对不同用例的适配性**。
- 最后引入了**结构化决策框架**帮助选择最合适的平台。
- → 下一章：**动手部署**——在 **Google Cloud** 上实施实用的部署工作流。

### 第 12 章 Deploying Your Application on the Google Cloud（p360）

> [!abstract] 本章主线
> 把第 5 章已经跑通的 Haystack 电影搜索聊天机器人，从本机搬到 **Google Cloud Run**（Serverless 容器）上跑起来。
> 完整链路：**整理代码目录 → 写 requirements.txt / .env → 写 Dockerfile → 开 GCP 项目并启用 API → Cloud Shell 上传/克隆代码
> → Artifact Registry 建仓库 → Cloud Build 构建并推送镜像 → `gcloud run deploy` 部署 → 打开 URL 验证**。
> 最后再拔高一层：讨论"生产级部署"真正要考虑的东西——Neo4j **Primary（读写）/ Secondary（只读 + GDS）** 架构、
> 初始数据导入（`neo4j-admin import` vs 事务式 `LOAD CSV` / `pyingest`）、增量数据导入（Kafka / 托管事务）、图增强自动化。

#### Technical requirements（p361）

部署前置条件清单：

| # | 条件 | 说明 / 命令 |
| --- | --- | --- |
| 1 | **已启用计费的 Google Cloud 账号** | 新用户到 `https://console.cloud.google.com/` 开户，可享免费额度与赠金。**必须先开 Billing**，否则 Cloud Run / Build 全部不可用 |
| 2 | **可访问的 Neo4j 数据库** | 两种选择（见下表） |

| Neo4j 形态 | 做法 |
| --- | --- |
| **本地 Neo4j 实例** | 必须公网暴露，否则云上的容器连不上。用 **ngrok** 暴露 bolt 端口：`ngrok tcp 7687`；然后把 `.env` 改成 `NEO4J_URI=bolt://0.tcp.ngrok.io:XXXXX` |
| **AuraDB Free** | 本身就是公网可达，**可以跳过 ngrok 这一步** |

> [!warning] 易错点：本地 Neo4j + ngrok 只是"能跑通"的演示方案
> ngrok 免费版的 TCP 地址**每次重启都会变**，且把数据库暴露到公网风险很高（应配合防火墙 / IP 白名单）。
> 真正生产环境应使用 **Neo4j AuraDB** 或云上自托管 Neo4j + 私有网络（VPC）/ Private Service Connect，而不是 ngrok。

#### Preparing your Haystack chatbot for deployment（p362）

- **为什么选 Google Cloud**：作者明确说——**选 GCP 是图方便，并非它有什么技术优势**。这些部署步骤在所有主流云上大同小异；
  本书只演示一遍 GCP，然后把其他云的官方文档链接贴出来让读者自己照做。
- **复用第 5 章成果**：把 `search_chatbot.py` **复制一份并改名为 `app.py`**。
  原因：**`app.py` 是很多云服务托管 Python Web 应用时期望的默认入口文件名**。
- 由于聊天机器人逻辑已经验证可用，本书**跳过本地测试，直接进入打包与部署**。

> [!note] 原书提示
> 这些容器化 + 部署步骤也写在本书 GitHub 仓库的 `README.md` 里：
> `https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs/tree/main/ch12`

##### 依赖清单 requirements.txt（p363）

```txt
haystack-ai==2.5.0
openai==1.67.0
gradio==4.44.1
python-dotenv>=1.0.0
neo4j==5.25.0
neo4j-haystack==2.0.3
```

> [!note] 考点：六个依赖各自的角色
> | 依赖 | 作用 |
> | --- | --- |
> | `haystack-ai==2.5.0` | Haystack 2.x 框架本体（Pipeline / Component） |
> | `openai==1.67.0` | OpenAI Python SDK（LLM 与 Embedding 调用） |
> | `gradio==4.44.1` | Web UI（聊天界面） |
> | `python-dotenv>=1.0.0` | 运行时从 `.env` 加载环境变量 |
> | `neo4j==5.25.0` | Neo4j 官方 Python 驱动 |
> | `neo4j-haystack==2.0.3` | **Neo4j ↔ Haystack 集成包**（`Neo4jDynamicDocumentRetriever` / `Neo4jEmbeddingRetriever` / DocumentStore） |
>
> 注意版本对齐：`neo4j-haystack==2.0.3` 是为 **Haystack 2.x** 设计的；Haystack 1.x 用的是完全不同的包名与 API。

##### 环境变量 .env（p363）

仓库 `ch12` 目录里有模板 `example.env`，**复制一份改名为 `.env`** 并填入真实值：

```env
OPENAI_API_KEY=<insert-your-openai-api-key>
NEO4J_URI=<insert-your-neo4j-uri>
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=<insert-your-neo4j-password>
```

应用通过 `python-dotenv` 在运行时读取这些变量——**密钥不进代码库**。

> [!warning] 易错点：`.env` 千万别提交进 Git / 别打进镜像
> 本书 Dockerfile 用了 `COPY . ./`，会把 `.env` 一并打进镜像层。
> 正确做法：加 `.dockerignore`（含 `.env`）、把 `example.env` 入库、真实 `.env` 只在本地保留，
> 部署时用 `--set-env-vars` 或 **Secret Manager** 注入。本书这种写法只是为了教学上"跑通最快"。

##### 目录结构（p364）

```text
haystack-cloud-app/
├── app.py                  # Renamed chatbot server file (originally search_chatbot.py)
├── requirements.txt        # Python dependencies
├── Dockerfile              # Will be created in the next step
├── .env                    # For storing configuration variables
├── example.env             # Template file for environment variables
```

> [!question] 自检
> Q：为什么一定要把 `search_chatbot.py` 改名成 `app.py`？
> A：不是硬性技术约束，而是**约定**——Cloud Run / 各类 PaaS 在识别 Python Web 应用入口时默认找 `app.py`；
> 同时容器 `CMD ["python", "app.py"]` 也依赖这个名字。改名可以让后续平台默认配置直接命中。

#### Containerizing the application with Docker（p364）

**为什么必须容器化**：把代码、依赖、环境打包成一个**可移植单元**，从而在不同系统（含云端）上一致地运行。
Cloud Run 本身就是"跑容器"的 Serverless 平台。

##### Dockerfile（原样保留，p365）

```dockerfile
FROM python:3.11
EXPOSE 8080
WORKDIR /app
COPY . ./
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

逐行解析：

| 指令 | 作用 |
| --- | --- |
| `FROM python:3.11` | 基础镜像用 Python 3.11，包含运行 Python 应用所需的一切 |
| `EXPOSE 8080` | **Cloud Run 期望应用监听 8080 端口**；此行声明容器运行时暴露的端口 |
| `WORKDIR /app` | 把容器内工作目录设为 `/app`，后续所有命令都在此目录执行 |
| `COPY . ./` | 把本地项目目录的全部内容拷进容器的 `/app` |
| `RUN pip install -r requirements.txt` | 安装 `requirements.txt` 里列出的所有 Python 依赖 |
| `CMD ["python", "app.py"]` | 容器启动时执行的命令——运行 `app.py` 聊天机器人 |

> [!warning] 易错点 1：`EXPOSE 8080` 只是"声明"，真正生效靠两件事
> 1. 应用**自己必须监听 8080**（Gradio 默认 7860！）——所以要么改应用监听端口，要么部署时用 `--port` 对齐；
> 2. Cloud Run 会注入 `$PORT` 环境变量，生产级应用应读 `os.environ.get("PORT", 8080)` 而不是写死。
> 本书直接 `EXPOSE 8080` + `--port=8080`，前提是应用确实监听 8080。
>
> [!warning] 易错点 2：`COPY . ./` 会把 `.env` 一起拷进去（见上节警告）
>
> [!warning] 原书措辞不一致（p362 与本节）
> p362 说"we will be looking at building a **docker compose**"，但本章实际只写了**单个 `Dockerfile`**，
> 并没有任何 `docker-compose.yml`；后面 p374 讲"部署到其他云"时又说"once you have **docker compose** prepared"。
> 全书并未给出 compose 文件内容——这是原文措辞与实现不一致，复习时以**实际给出的 Dockerfile** 为准。

#### Setting up a Google Cloud project and services（p366）

**GCP 在本方案中的角色**（很重要，容易误解）：

- 聊天机器人的**语言处理用的是 OpenAI**（不是 Vertex AI）；
- Google Cloud 负责的是：**托管应用（Cloud Run）**、**管理容器构建（Cloud Build）**、**安全存放 Docker 镜像（Artifact Registry）**。
- 本节目标：配置项目、**只启用必要的服务**、为部署做好准备。

##### Creating a project（p367）

1. 打开 `https://console.cloud.google.com/`，在项目选择器页面**新建或选择**一个 GCP 项目
   （文档：`https://cloud.google.com/resource-manager/docs/creating-managing-projects`）。
2. **确认该项目已启用计费（Billing）**（检查方法：`https://cloud.google.com/billing/docs/how-to/verify-billing-enabled`）。

##### Launching Google Cloud Shell（p367）

为了避免在本地装工具，直接用 **Google Cloud Shell**——它**预装了 Docker、gcloud CLI 和 Git**。

1. 打开 Google Cloud console；
2. 点击导航栏右上角的 **Cloud Shell 图标（终端图标）**；
3. 屏幕底部会弹出一个终端窗口，它拥有对你 GCP 项目与服务的完整访问权限。

> [!note] Cloud Shell 规格
> 它会分配一台**带 5 GB 持久存储的临时 VM**——对本章演练完全够用。

##### Setting your active project（p368）

```bash
gcloud config set project YOUR_PROJECT_ID
```

验证当前生效的项目：

```bash
gcloud config list project
```

##### Enabling the required services（p368）

```bash
gcloud services enable cloudresourcemanager.googleapis.com \
                       servicenetworking.googleapis.com \
                       run.googleapis.com \
                       cloudbuild.googleapis.com \
                       cloudfunctions.googleapis.com
```

执行成功后输出类似：

```text
Operation "operations/..." finished successfully.
```

- 替代做法：在 console 里逐个搜索产品并启用。**漏启用某个 API 也没关系，可以在实施过程中再补**。
- gcloud 命令参考文档：`https://cloud.google.com/sdk/gcloud/reference/config/list`

> [!note] 五个 API 分别是干什么的
> | API | 用途 |
> | --- | --- |
> | `cloudresourcemanager.googleapis.com` | 项目 / 资源管理（其他服务的地基） |
> | `servicenetworking.googleapis.com` | 服务网络（VPC 对等连接等，Serverless VPC 访问需要） |
> | `run.googleapis.com` | **Cloud Run** —— 最终跑容器的地方 |
> | `cloudbuild.googleapis.com` | **Cloud Build** —— 构建镜像并推送 |
> | `cloudfunctions.googleapis.com` | Cloud Functions（本章实际未用到，属"顺手启用"） |
>
> [!tip] 记忆锚点：真正**必需**的只有 `run` + `cloudbuild`（+ `cloudresourcemanager` 地基）。`cloudfunctions` 本章用不到。

##### Adding your project files to Cloud Shell（p369）

两种方式二选一：

| 方式 | 操作步骤 |
| --- | --- |
| **1. 上传本地文件** | 在 Cloud Shell 里点 **Open Editor（铅笔图标）** → `File \| Upload Files`，或直接把文件夹**拖进编辑器** |
| **2. 从 GitHub 克隆（推荐，干净）** | 见下方命令 |

```bash
git clone https://github.com/PacktPublishing/Building-Neo4j-Powered-Applications-with-LLMs.git
cd Building-Neo4j-Powered-Applications-with-LLMs/ch12
```

进入 `ch12` 后可见全部必需文件：`app.py`、`requirements.txt`、`Dockerfile`、`example.env`。

> [!warning] 易错点：克隆仓库后**别忘了生成 `.env`**
> 仓库里只有 `example.env`（模板），必须复制成 `.env` 并填入 `OPENAI_API_KEY` / `NEO4J_URI` / `NEO4J_PASSWORD`，
> 否则容器起来了也会因为缺少凭证而报错。

#### Deploying to Google Cloud Run（p370）

完整部署工作流，逐步拆解：

**第 1 步：设置环境变量**

```bash
# Set your Google Cloud project ID
export GCP_PROJECT='your-project-id'  # Replace with your actual project ID

# Set your preferred deployment region
export GCP_REGION='us-central1'       # You can choose a different supported region
```

**第 2 步：创建 Artifact Registry 仓库并构建容器**

```bash
# Set Artifact Registry repo name and Cloud Run service name
export AR_REPO='your-repo-name'       # Choose a name like 'genai-chatbot'
export SERVICE_NAME='movies-chatbot'  # Or any descriptive name
```

① 创建 Docker 仓库：

```bash
gcloud artifacts repositories create "$AR_REPO" \
  --location="$GCP_REGION" \
  --repository-format=Docker
```

② 让 Docker 与 Artifact Registry 认证：

```bash
gcloud auth configure-docker "$GCP_REGION-docker.pkg.dev"
```

③ 构建并推送容器镜像：

```bash
gcloud builds submit \
  --tag "$GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$AR_REPO/$SERVICE_NAME"
```

> 该命令依据你的 `Dockerfile` 打包应用，并把生成的镜像推到 Artifact Registry。

**第 3 步：部署到 Cloud Run**

先把 `.env` 转成 `--set-env-vars` 能接受的格式：

```bash
ENV_VARS=$(grep -v '^#' .env | sed 's/ *= */=/g' | xargs -I{} echo -n "{},")
ENV_VARS=${ENV_VARS%,}
```

再部署：

```bash
gcloud run deploy "$SERVICE_NAME" \
  --port=8080 \
  --image="$GCP_REGION-docker.pkg.dev/$GCP_PROJECT/$AR_REPO/$SERVICE_NAME" \
  --allow-unauthenticated \
  --region=$GCP_REGION \
  --platform=managed \
  --project=$GCP_PROJECT \
  --set-env-vars="GCP_PROJECT=$GCP_PROJECT,GCP_REGION=$GCP_REGION,$ENV_VARS"
```

完成后 Cloud Run 会返回一个 URL，聊天机器人即可通过 Web 访问。

> [!note] `ENV_VARS` 那两行 shell 在干什么（必考细节）
> - `grep -v '^#' .env`：剔除注释行；
> - `sed 's/ *= */=/g'`：把 `KEY = value` 里的**等号两侧空白去掉**，变成 `KEY=value`；
> - `xargs -I{} echo -n "{},"`：把每行拼成 `KEY=value,` 的形式（**不换行**）；
> - `ENV_VARS=${ENV_VARS%,}`：用参数展开**去掉末尾多余的逗号**。
>
> [!warning] 易错点：`--allow-unauthenticated` 意味着**任何人都能访问**
> 这会让你的服务（以及它背后的 OpenAI 额度、Neo4j 数据）对外裸奔。
> 生产环境应改为**要求身份认证**（去掉该参数，或配置 IAM / IAP），并给 Cloud Run 配置 **最小权限服务账号**。
> 本书这么写只是为了"打开浏览器就能看到效果"。
>
> [!warning] 易错点：`--set-env-vars` 会把密钥明文写进服务配置
> 更安全的替代是 **Secret Manager + `--set-secrets`**，或至少把 `OPENAI_API_KEY` 单独走 secret。

#### Testing and verifying the deployment on Google Cloud（p372）

Cloud Run 返回的公网 URL 典型格式：

```text
https://movies-chatbot-[UNIQUE_ID].${GCP_REGION}.run.app
```

在浏览器打开即可看到 **Gradio 聊天界面**，功能与本地版完全一致，但这次是**完全跑在云上**。

**排障清单（troubleshooting checklist）**：

| 检查项 | 要点 |
| --- | --- |
| **Dependency check** | 确认 Dockerfile 里确实执行了 `pip install -r requirements.txt`。**缺依赖会导致 Cloud Run 构建或运行时报错** |
| **Cloud Shell versus local environment** | 若不用 Cloud Shell，本地环境必须通过**服务账号**完成 GCP 认证，且该账号需具备 Cloud Run、Artifact Registry（如适用还包括 Vertex AI）的权限 |
| **Monitor logs and metrics** | 在 GCP console 的 **Cloud Run** 页直接看日志、请求历史、性能指标——排查错误与性能调优都靠它 |
| **Cloud Run service management** | console 的 Cloud Run 里列出所有已部署服务（如 `movies-chatbot`），点进服务名可看到：**公网 URL / 部署历史 / 容器配置 / 环境变量 / 日志与错误报告** |

> [!tip] 复习要点
> 这套"云端可视化面板 + 日志 + 部署历史 + 环境变量"就是 Serverless 最直观的运维收益：
> 无需自己搭 Prometheus/Grafana 就能看到请求量、延迟与错误堆栈。

#### Deploying the chatbot to other clouds（p374）

只要容器准备好了，同样的方式可以部署到其他云：

| 目标云 | 官方指引链接 |
| --- | --- |
| **Azure** | Azure Container Apps：`https://techcommunity.microsoft.com/blog/appsonazureblog/how-to-deploy-a-local-docker-container-to-azure-container-apps/3583888` |
| **AWS** | Docker 官方博客（compose → Amazon ECS）：`https://www.docker.com/blog/docker-compose-from-local-to-amazon-ecs/` |

作者强调：**照着这些链接做一遍，会发现与我们选择容器化时的部署思路高度相似**——这就是容器化的价值。

**Spring Boot 应用（第 9、10 章成果）上云**:

| 云 | 链接 | 说明 |
| --- | --- | --- |
| **Google Cloud** | `https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-java-service` | Cloud Run 部署 Java 服务的详细步骤 |
| **Azure** | `https://learn.microsoft.com/en-us/azure/spring-apps/basic-standard/how-to-maven-deploy-apps` | 用 Maven 把 Spring Boot 应用部署到 Azure |
| **AWS EC2** | `https://community.aws/content/2qk6oFuOPiA4G0N83ocU0REbtdN/step-by-step-guide-to-deploying-a-spring-boot-application-on-aws-ec2-with-best-practices` | 在 EC2 上部署 Spring Boot（最佳实践） |
| **AWS Elastic Beanstalk** | `https://www.geeksforgeeks.org/deploy-a-spring-boot-application-with-aws/` | 用 Elastic Beanstalk 部署 Spring Boot |

> [!note] 为什么这些通用教程"够用"
> 第 9、10 章那个 Spring 应用的本质是**批处理式的图增强程序**——它只做 augmentation，而且是**批量**执行，
> **并不需要弹性伸缩**。所以按普通 Spring Boot 应用部署即可。
>
> [!warning] 原书笔误（p374）：`AWS: For Azure here are some articles for your reference.`
> 该小节标题是 **AWS**，但正文写成了 "For **Azure**"，后文给的却全都是 AWS（EC2 / Elastic Beanstalk）的链接。
> 明显是原文笔误，复习时按"AWS"理解。

#### Preparing for deployment in production: key considerations（p375）

本章最后一节从"能跑"升级到"生产级"。以第 9、10 章的图增强应用为例，回顾我们做过的事：

1. 把数据**加载进图**；
2. 用**季节关系**增强图；再用增强应用从**商品（articles）** 与**客户行为（customer behavior）** 两个维度增强图；
3. 用 **KNN 相似度**与**社区检测**算法进一步增强图，并验证这种做法带来更好的结果。

> 在生产部署中，**上述每一项都可能需要被自动化，并作为独立应用部署**。

生产级智能应用必须照顾到四件事：**数据摄取（data ingestion）**、**数据消费（data consumption）**、
**用于增强图的 LLM/ML 流水线**、**图数据库的规模化部署架构**。

> [!info] 建议复习原书图表：第 376-377 页 - 图 12.1 Deployment architecture of Neo4j intelligent applications
> **核心结论**：图里有**两类 Neo4j 数据库**——
> - **Primary**：具备 **READ + WRITE** 能力，承载日常交互（**数据摄取 + 数据消费**都走它）；
> - **Secondary**：**只提供 READ**，承载分析型负载（**GDS**、以及"增强图"的分析工作）。
>
> 可以部署**多个 Primary** 提供高可用，**多个 Secondary** 提供水平扩展。
> 这种拆分同样让系统**更易维护与监控**。

**配套组件**：

- **Neo4j Ops Manager**（`https://neo4j.com/docs/ops-manager/current/`）：部署与监控 Neo4j 服务器，
  提供**健康仪表盘**并支持**配置告警**。
- 对其他应用（尤其是**数据摄取**与**图增强**应用）也需要类似的监控；
  **当它们在中间失败时，必须能从失败处重启**——本书的增强应用就是按这种思路写的。

##### Initial data load（p378）

构建摄取流水线前必须先回答三个问题：

| 问题 | 含义 |
| --- | --- |
| **初始数据有多大？** | 决定用事务式加载还是离线导入 |
| **日常增量变化有多大？** | 决定增量链路的吞吐设计 |
| **增量数据怎么来？** | 近实时流、定期间隔的批、日终大批量批、还是**终端用户通过 UI 产生的交互式变更**？ |

两种初始导入路线：

| 路线 | 适用 | 优劣 |
| --- | --- | --- |
| **事务式加载（Ch9 用的就是它）** | 记录数在"几百万到约 1 亿"以内时，可以在合理时间内完成 | **优点**：更灵活、**代码可复用于增量加载**；若加载进集群，Neo4j 服务端会保证变更在集群内复制，数据天然可用。<br>**代价**：数据库要**更新索引**、**保留事务日志**并提交数据，开销很大 |
| **离线导入 `neo4j-admin import`** | 数据规模更大时最优 | 需按**特定格式**准备节点与关系的 CSV 文件，再用 `neo4j-admin` 工具**直接生成数据库**，绕过事务开销 |

- `LOAD CSV` 文档：`https://neo4j.com/docs/cypher-manual/current/clauses/load-csv/`
- `neo4j-admin import` 的 CSV 格式与示例：`https://neo4j.com/docs/operations-manual/current/tools/neo4j-admin/neo4j-admin-import/`

> [!warning] 易错点：生产系统**不该**用 `LOAD CSV` 做主链路
> 原书明确说：`LOAD CSV` 方案**适合 PoC 和临时性数据加载**，但**生产系统的数据摄取应该用客户端通过 Neo4j 协议连接数据库来完成**。
> 原因是 `LOAD CSV` **会占用数据库堆内存**来完成摄取，通常不希望这样。
>
> 参考客户端实现：`https://github.com/neo4j-field/pyingest`（**注意：这只是示例客户端，生产需要自己定制**）。
>
> [!warning] 原书表述前后不一致（p378）
> 原文："If the amount of data we are loading is **under a few million records, say 100 million**, we can load this data in a reasonable amount of time."
> "under a few million"（几百万以下）与 "say 100 million"（比如 1 亿）**数量级互相矛盾**。
> 这是原文措辞不严谨，复习时记"**事务式加载适用于中等规模（百万级到千万/上亿级可评估）数据**"这个定性结论即可，**别把 1 亿当硬阈值**。

##### Incremental data load（p379）

- 若**流式数据量大**：优先考虑 **Apache Kafka** 这类框架。
- 也可以用 **Java / JavaScript / .NET / Python** 等语言框架直接写应用与数据库交互完成摄取
  （客户端开发文档：`https://neo4j.com/docs/create-applications/`）。
- **关键实践**：使用 **managed transactional functions（托管事务函数）**——
  当**集群拓扑因网络故障或服务器故障而变化时，驱动可以按需自动重试事务**。
  文档：`https://neo4j.com/docs/java-manual/current/transactions/`（链接指向 Java，**所有受支持的语言框架都有同样的能力**）。

> [!tip] 记忆锚点
> 增量链路三件套：**Kafka 承接流** → **官方驱动写图** → **托管事务函数保证可重试**。

##### Graph augmentation（p380）

- 我们把"商品增强"和"客户增强"做成了 **Spring Boot 应用**，但还有若干环节**没有自动化**：
  为客户在指定季节生成 embedding 之后，**KNN 相似度**与**社区检测**是以**单独命令**的方式手工跑的。
- 生产上应当自动化：
  1. **新数据入图 → 触发增强应用**生成/更新 embedding 以适应新数据；
  2. embedding 完成后 → **触发 GDS 算法**（KNN → 社区检测）。
- 本书的 ML 流水线只是 **KNN 相似度 + 社区检测 的简单串联**，实际需求下可以复杂得多
  （参考：`https://neo4j.com/docs/graph-data-science/current/machine-learning/machine-learning/`）。
- 前面把推荐写成 **Cypher 查询**是**分析与验证**阶段；验证满意后，应**单独做一个应用按需提供推荐**。
- Spring 生态的生产化支持：
  - 打包：`https://docs.spring.io/spring-boot/reference/packaging/index.html`
  - 生产级监控特性（**Actuator**）：`https://docs.spring.io/spring-boot/reference/actuator/index.html`

> [!note] 生产部署总纲（p381 原话归纳）
> 生产部署要同时考虑**部署架构**与**应用开发**；还要部署**监控与性能评估流程**，
> 确保应用随着**数据量和流量增长**而扩展。本书只讲原则，完整生产部署**超出本书范围**。

#### Summary（p381）

- 本章把 Haystack GenAI 聊天机器人从本机带到了 **Cloud Run 上的完整部署**。
- 走过：**整理项目结构 → Docker 容器化 → 配置 GCP 服务 → 部署到可扩展的 Serverless 环境 → 验证部署、监控性能、排查常见问题**。
- 全书闭环：**理解知识图谱与向量检索 → 用 Haystack + Neo4j 集成 GenAI 工作流 → 部署上云**，
  形成了构建**智能、可扩展、生产就绪** GenAI 应用的**端到端蓝图**。

### 第 13 章 Epilogue（p383）

> [!abstract] 本章主线（终章回顾）
> 全书收束三件事：① **GenAI + Neo4j 的组合威力**（LLM 的幻觉问题 → RAG → GraphRAG）；
> ② **两条应用主线回顾**：Ch4–6 的 **GraphRAG 搜索**、Ch7–10 的 **GraphRAG 推荐**；
> ③ **选云与部署**（Ch11–12）。最后给出"超越本书"的学习资源与**冷静的收尾忠告**。

#### The combined power of GenAI and Neo4j（p383）

- Ch1–3 回顾：GenAI / LLM 的演进如何**让自然语言交互与易用性成为默认能力**；
  但也正因为 LLM 的工作方式，它会给出**"看似可信但实际错误"**的信息，以及**并不存在的信息——即幻觉（hallucinations）**。
- **RAG** 可以帮助**减少**这类幻觉。
- 接着研究[[知识图谱]]以及如何**有效建模**让它们参与 RAG 流程，这就是 [[GraphRAG]] 方法。

> [!note] 核心结论（p384）
> **GraphRAG 通过集成"不断演进的知识图谱"，可以比传统 RAG 更有效、更准确，并且能更轻松地为 LLM 提供落地依据（grounding）。**

#### GraphRAG for search applications（p384）

Ch4–6 的动手旅程：**用电影知识图谱构建强大而智能的搜索体验**。

1. 从**结构化数据**出发，用 Python **建模并构建图**；
2. 通过 **Haystack** 框架生成**向量 embedding** 来丰富图；
3. 这些 embedding **直接存放在图里**，为 GraphRAG 流水线提供**相似度检索**；
4. 把**向量检索**与[[知识图谱]]的能力结合 → 构建**混合检索（hybrid retrieval）系统**：
   不仅能回答简单关键词查询，还能回答**需要多跳遍历（multi-hop traversal）**的复杂问题；
5. 通过 **LLM + GraphRAG** 的集成，进一步走向**智能搜索**——同时具备**文档检索**与**上下文感知理解**能力。

> 这三章展示了：**来自图的结构化知识** + **LLM 的表达能力**结合后的真实落地潜力。

#### GraphRAG for recommendations（p384）

Ch7–10 回顾：用 **GraphRAG 构建推荐应用**，技术栈换成 **LangChain4j 与 Spring AI**（Java / Spring 生态）。

完整链条（**务必按序记忆**）：

1. **建图**：加载 **H&M 客户交易数据**；
2. **增强图**：加入**季节关系（seasonal relationships）**，让数据可以被**更细粒度地消费**；
3. 把季节关系纳入 GraphRAG 流程 → 为**指定季节**生成**客户购买摘要**，并生成 **embedding** 以丰富图的上下文；
4. **KNN 相似度算法**：基于这些 embedding 与 GDS 算法，捕获**相似客户之间的关系**；
5. **社区检测算法**：在相似度关系之上把客户**分组为社区**，从而提供更好的推荐；
6. 并解释了：**为什么这条流水线比单纯依赖向量检索给出更好的推荐**。

> [!tip] 本章最值得记住的一句话（p385）
> 在这个应用里，我们用 GraphRAG **并不是为了让 LLM 生成给最终用户看的文本**，
> 而是**为了丰富知识图谱本身**，从而提供更好的推荐。
> 这说明 **LLM 不只是聊天机器人**——它还能**参与数据增强，让我们以全新的视角理解数据**。

#### Choosing your cloud platform（p385）

Ch11–12 聚焦各类云服务：**做了详细对比帮助你为 GenAI 应用选云**，并在最后一章**演示了如何把应用部署到 Google Cloud**。

#### Beyond the book: exploring resources for continued learning（p385）

本书只讲了两个具体的图数据模型示例；要真正理解 **Neo4j 如何帮助构建更好的图**、
以及它的架构如何**以可扩展的方式支撑知识图谱**，应继续看这些官方资源：

| 资源 | 链接 | 说明 |
| --- | --- | --- |
| **Neo4j Graph Academy** | `https://graphacademy.neo4j.com/` | 学习 Neo4j 概念与知识图谱建模的大量资源。推荐课程：`https://graphacademy.neo4j.com/courses/genai-workshop-graphrag/`（易懂的 GraphRAG 原理 workshop） |
| **Neo4j GraphRAG Python package** | `https://neo4j.com/docs/neo4j-graphrag-python/current/index.html` | Neo4j 官方提供的**易用 GraphRAG Python 包** |
| **Neo4j GenAI ecosystem** | `https://neo4j.com/labs/genai-ecosystem/` | GenAI 生态集成文档，含与 **Haystack、LangChain、Spring AI** 等框架的集成 |

#### Closing remarks（p386）

- 我们看了各种新兴 LLM 框架，以及如何用它们构建更好的方案。但这项技术**仍处于萌芽阶段（nascent stages）**：
  - 需要**大量算力**；
  - 可能**达不到我们期望的 SLA 响应时间**。
- **冷静的取舍判断**：不要因为兴奋就用 LLM 解决所有问题——先评估**这个具体问题是否真的需要**这些技术，
  是否**有更合理、更高效的解法**。

> [!note] 全书画龙点睛的比喻（p387）
> 例：很多人热衷于"用自然语言描述问题，让 LLM 生成数据模型（图模型、SQL 或其他）"。这是**双刃剑**：
>
> | 你对数据的熟悉程度 | 后果 |
> | --- | --- |
> | **不熟悉数据** | 你可能**根本无法验证**它生成的模型是否正确 |
> | **非常熟悉数据** | 你掌握的细节与微妙之处（nuances）**恰恰是 LLM 缺失的**，反而收益有限 |
>
> 结论：**这是一把手术刀（surgical knife），不是一把斧头（axe）——要精准地使用。**

- 结语：本书到此结束，但你的旅程不必止步。带着**基础认知、工具与可运行示例**，
  去实验、扩展、提升你自己的 GenAI 方案——无论是**智能助手、上下文感知的搜索引擎，还是个性化推荐系统**。
  **"Keep building. Keep exploring. And most importantly, keep connecting ideas, data, and people through the power of knowledge graphs and generative AI."**
- 订阅 Packt 周刊 **AI_Distilled**：`https://packt.link/Q5UyU`；
  Discord：`https://packt.link/4Bbd9`；Reddit：`https://packt.link/wcYOQ`。

### 附录：原书索引（未展开）

> 原书第 397 页起为 **Index（索引）**，其后为 Packt 版权页、"Other Books You May Enjoy"、"Share your thoughts" 等广告性内容，无实质技术信息，不展开。

## 复习检查清单

#### 自检 20 条（能答出要点即算掌握）

#### 图数据库与 Cypher

- [ ] 1. 属性图模型的四要素是什么？`MATCH` / `MERGE` / `CREATE` 三者的语义差别（尤其 **`MERGE` 会先匹配再创建**，且会锁）？
- [ ] 2. 写出带**变长路径**的查询（`*1..3` 与 `*2..2` 的区别）、**关系类型或**（`[:ACTED_IN|DIRECTED]`）、**命名路径**（`MATCH path = ...`）。
- [ ] 3. `WITH` 的作用是什么？为什么聚合之后必须用 `WITH` 才能继续过滤？`UNWIND` 与 `CALL` 各用于什么场景？
- [ ] 4. **关系属性索引**要求哪个 Neo4j 版本？向量索引的 `vector.dimensions` 与 `vector.similarity_function` 怎么配？
- [ ] 5. `EXPLAIN` 与 `PROFILE` 的区别？本书第 3 章两个模型的 **db hits 对比数字（18 vs 12）**说明什么？

#### 图建模

- [ ] 6. **实体 / 关系 / 属性** 三者如何取舍？什么时候该把"属性"提升为"关系"？什么时候该用**标签当属性**，什么时候用**属性 + 索引**？
- [ ] 7. 什么是**超边（hyperedge）/ 中间节点**？举例说明为何二元关系表达不了三元事实时必须引入中间节点。
- [ ] 8. 时间建模的 **"事务列车"（transaction train）**：`START_TRANSACTION` / `LATEST` / `NEXT` 三种关系各自的职责？
- [ ] 9. 为什么"从消费方式出发建模（consumption-driven modeling）"？请说出至少一个反例（按存储习惯建模导致查询爆炸）。

#### GraphRAG

- [ ] 10. 完整复述 GraphRAG 链路：**文档 → 实体抽取 → 关系抽取 → 建图 → 图检索 → 上下文注入 LLM**。
- [ ] 11. 相比朴素向量 RAG，**图检索更优的三类场景**（多跳、结构化关系、可解释性）；反过来，什么时候朴素向量 RAG 就够用？
- [ ] 12. 什么是**两阶段检索**（图过滤 → 向量排序）？Neo4j **向量索引 + 全文索引 + 图遍历**的**混合检索**怎么组合？
- [ ] 13. 换 embedding 模型时必须同步改什么？（答：**向量索引的 `vector.dimensions`** —— 本书此处有遗漏，务必记住）
- [ ] 14. `text-embedding-ada-002` / `text-embedding-3-small` / `text-embedding-3-large` 的维度分别是多少？余弦相似度与点积在评分上的差异？

#### 三大框架集成

- [ ] 15. 说出 **Haystack（Python）** 的 `Pipeline()` / `add_component()` / `connect()` 三步套路，以及 `Neo4jDynamicDocumentRetriever` 与 `Neo4jEmbeddingRetriever` 的适用场景差别。
- [ ] 16. **LangChain4j** 的 `@AiService` + `@SystemMessage` 是如何把接口方法变成 LLM 调用的？Maven 坐标与 `application.properties` 关键项能默出来吗？
- [ ] 17. **Spring AI** 的 `ChatClient.Builder` 链式调用与 `EmbeddingModel.embed()` 返回类型分别是什么？与 LangChain4j 在**抽象层次**上的最大区别？
- [ ] 18. 三框架对比表能默出来吗：**语言 / 核心抽象 / 向量存储 / Neo4j 集成方式 / 适用范围**？

#### 搜索与推荐

- [ ] 19. 语义搜索 vs 混合搜索；**BM25（k1=1.5, b=0.75）** 在混合检索里的角色；reranking 放在链路的哪一步？
- [ ] 20. 协同过滤 vs 基于内容 vs **图算法**（`gds.knn.write` / `gds.louvain.write`）。为什么 KNN **非确定性**（需 `concurrency=1` + `randomSeed`）？
    社区检测结果的 **modularity** 意味着什么？`apoc.coll.subtract` 在推荐查询里用来干什么？

#### 工程与部署

- [ ] 21. 生产架构里 **Primary（读写）与 Secondary（只读 + GDS）** 如何分工？各自如何扩容？
- [ ] 22. 初始导入：**事务式（`LOAD CSV` / `pyingest`）vs `neo4j-admin import`** 的取舍；为什么生产不建议用 `LOAD CSV`？
- [ ] 23. 增量导入：Kafka 承接流 + **托管事务函数保证可重试**；图增强自动化（新数据 → embedding → GDS）的触发顺序。
- [ ] 24. Cloud Run 部署七步：目录整理 → `requirements.txt` → `.env` → `Dockerfile` → 建项目/开 API → Artifact Registry + Cloud Build → `gcloud run deploy`。
    `ENV_VARS=$(grep -v '^#' .env | sed 's/ *= */=/g' | xargs -I{} echo -n "{},")` 这一行每个管道段在做什么？

#### 第 1 章：LLM 的局限与知识图谱的立论

- [ ] 25. LLM 的四个"不懂"是什么？为什么"本质上只是在预测下一个 token"会同时导致**看似可信但实际错误**与**答案无法审计**？
- [ ] 26. 微调 vs RAG：为什么微调解决不了"知识陈旧"问题？二者是替代关系还是正交关系？
- [ ] 27. RAG 相对"静态训练知识"的四个收益是什么？知识图谱对 GenAI 必不可少的四个理由又是什么（各举一个原书例子）？
- [ ] 28. 为什么原书强调"知识图谱不能是只在一个固定维度上表示数据的静态实体"？这句话如何伏笔第 8 章把**时间**当成维度建模 H&M 数据？
- [ ] 29. 图 1.2 的医疗多跳查询要走哪四步？为什么最后一步"返回患者并附上支撑文档来源"是 GraphRAG 可解释性的来源？
- [ ] 30. Neo4j 靠哪两个机制支撑"数据语义演进"？"商店把促销商品挪到店门口"这个比喻在说明什么？

#### 第 2 章：RAG 流与三类检索

- [ ] 31. 带 RAG 的**六步流**（图 2.3）能按顺序复述吗？相比无 RAG 的普通流，多出来的那个**中间数据源**插在哪一步之前？
- [ ] 32. Retriever 的职责是什么？它可以检索的三类知识源分别是什么？为什么原书说 **retriever 是 RAG 流的心脏**？
- [ ] 33. 第 2 章的 retriever 用**点积/余弦相似度**打分，`similarity_scores.argsort()[-num_results:][::-1]` 这两步在做什么？
- [ ] 34. augmented generation 里的 `num_beams=3` / `early_stopping=True` / `max_length=300` 各是什么？**beam search 与 greedy decoding** 的差别？
- [ ] 35. 三类检索技术各自补对方的什么短板：**向量相似度搜索**、**BM25 关键词匹配**、**passage retrieval（reader 抽取段落）**？
- [ ] 36. 完整 RAG 流为何"极其简单"？为什么说后面 Haystack / LangChain4j / Spring AI 做的只是把这个 `rag_pipeline` **工业化**？

#### 第 3 章：图建模方法论与 PROFILE 实测

- [ ] 37. 为什么要"忘掉 ER 图"？图书馆/书店类比里的"消费方式驱动布局"指什么？举一个按存储习惯建模导致查询爆炸的反例。
- [ ] 38. Q1 / Q2 / Q3 在**基础图模型 vs 进阶（消费驱动）模型**下的 db hits 与内存分别是多少（18/19/19 与 12/12/16；312/1020/1028 与 312/312/336）？
- [ ] 39. 为什么基础模型的 db hits 会**随 Person 拥有的关系数线性增长**，而进阶模型**保持相对恒定**？Q2 里"排序（ordering）"付出了什么代价？
- [ ] 40. 用 `FIRST` / `LATEST` / `NEXT` 三种关系分别回答 **latest / first / third address** —— 写出思路，并说明为什么第三种仍要遍历变长路径。
- [ ] 41. 进阶模型的"多视角"优势是什么（原书举的 `NEXT_RENTAL` 例子）？为什么同样的多视角在 RDBMS 里很难表达？
- [ ] 42. 图 3.11 的 GraphRAG 工作流 **User Prompt → LLM API → Neo4j 检索 → 与 prompt 合并 → 再调 LLM API**，图检索插在哪两个环节之间？

#### 第 4 章：建模规范、索引约束与高级 Cypher

- [ ] 43. 索引与约束的分工是什么？为什么原书强调约束**不是放之四海皆准（not a one-size-fits-all）**的方案？
- [ ] 44. 4.1.2 的五条 Cypher 各解决什么问题？为什么 `unique_person_id`（来自 IMDb / TMDb）比 `unique_person_name` 更可靠？
- [ ] 45. `CREATE INDEX acted_in_role_index FOR ()-[r:ACTED_IN]-() ON (r.role)` 为什么在 Neo4j 4.x 上会报错？
- [ ] 46. 写出带变长路径 `*1..3` 与 `*2..2` 的查询，并说明两者语义差别；`*1..3` 写成**无向**时两端怎么落笔？
- [ ] 47. 链式路径模式：用两个连续 `MATCH` + `WHERE m1 <> m2` 找"演员与导演的多次合作"，`collect(DISTINCT a) + collect(DISTINCT b)` 里的 `+` 在做什么？
- [ ] 48. `CALL {}` **不带 WITH** 与 `CALL { WITH m ... }` **显式导入外部变量** 的差别是什么？分别对应 4.4.3 与 4.4.4 的哪个例子？
- [ ] 49. `CALL (row) { ... } IN TRANSACTIONS OF 50000 ROWS` 每一段在做什么？`MERGE ... ON CREATE SET` 与普通 `SET` 的语义差别？
- [ ] 50. 4.4 节示例又回到 `:Actor` / `:Director` / `DIRECTED_BY`，与 4.1 节的统一 `Person` + `DIRECTED` 不一致 —— 复习时以哪个为准？

#### 第 5 章：Haystack 嵌入、向量索引与搜索体验

- [ ] 51. 默写出创建 `overview_embeddings` 向量索引的完整 Cypher，并说明 `vector.dimensions: 1536` 为什么必须匹配 `text-embedding-ada-002`。
- [ ] 52. 为什么要走 **Cypher 版**向量检索（`db.index.vector.queryNodes`）而不是纯 `document_store.query_by_embedding`？它能多返回什么？
- [ ] 53. Haystack `Pipeline()` 的三步套路是什么？`connect("query_embedder.embedding", "retriever.query_embedding")` 这条连线在表达什么？
- [ ] 54. `Neo4jDynamicDocumentRetriever` 与 `Neo4jEmbeddingRetriever` 分别出现在第几章？两者的适用场景差别是什么？
- [ ] 55. 5.3 的 Gradio 聊天机器人由哪几块拼起来？为什么第 12 章部署时要把它从 `search_chatbot.py` 改名成 `app.py`？
- [ ] 56. 5.4 调优两件事：换 embedding 模型必须同步改什么？优化 Neo4j 查询性能的手段有哪些？

#### 第 6 章：上下文感知搜索、图推理与规模化

- [ ] 57. 上下文感知搜索的三步是什么？为什么说它是**"图过滤 + 向量排序"的两阶段检索**，与第 2 章 retriever→reader 的差别在哪？
- [ ] 58. 写出"找同一导演的其他电影"的多跳 Cypher；为什么在 AuraDB Free 上这个例子很可能输出 `No related movies found`？
- [ ] 59. 动态过滤检索怎么写：`Neo4jEmbeddingRetriever` + `filters: {"field": "release_date", "operator": ">=", "value": "1995-11-17"}` + `top_k`？
- [ ] 60. 大图优化三条：建索引、用 `PROFILE` / `EXPLAIN` 分析、**尽早 LIMIT 避免过度取数据**，各自解决什么问题？
- [ ] 61. 两类缓存各自缓存什么、收益是什么：**缓存 embedding（省 OpenAI 调用费）** 与 **缓存查询结果（Redis / Memcached，降 Neo4j 负载）**。
- [ ] 62. 向量索引的高效用法：为什么批量写入要用 `batch_size=100`？
- [ ] 63. 水平扩展三手段：**AuraDB / 集群**、**负载均衡器分发到多个 Haystack 实例**、**Kubernetes 调副本数**，各解决什么瓶颈？
- [ ] 64. "**性能优化不是一次性活动**"这句话怎么落地？Neo4j 与 Haystack 分别用什么监控（内置 metrics + Prometheus / Grafana）？

#### 第 7 章：Java 框架选型与推荐系统概念

- [ ] 65. 为什么本书 Part 3 从 Python 转到 Java？原书给的四条理由（含"Java is faster than Python"）？
- [ ] 66. Neo4j 的**五大扩展能力**是什么？各自解决什么问题（含 sharding 联邦图、基于角色的细粒度安全）？
- [ ] 67. 构建个性化体验的**四个策略**是什么？"提供自助体验（self-service）"具体指什么？
- [ ] 68. 规则系统的四个好处与三个局限？**静态规则 vs 动态规则**的差别？
- [ ] 69. 默出 **LangChain4j vs Spring AI** 对比表：灵感来源 / 适用范围 / 核心抽象 / LLM 提供商数 / 向量存储数 / RAG 支持。
- [ ] 70. LangChain4j 达成目标的两大机制（Unified APIs / Comprehensive toolbox）与四大特性？图 7.1 里 Neo4j 同时充当哪两个角色？

#### 第 8 章：H&M 图建模与 APOC 动态关系

- [ ] 71. H&M 三个 CSV 各含什么字段？`images/` 目录为什么被明确排除在图之外？
- [ ] 72. Customer 建模的两个关键观察是什么（属性极少 / 用标签承载属性）？为什么用**标签**比"属性 + 索引"更优（存储、索引查找成本、可读性）？
- [ ] 73. `FOREACH(ignoreME IN CASE WHEN <cond> THEN [1] ELSE [] END | SET c:LABEL)` 为什么存在？四个标签 `FN_REGULAR` / `CLUB_ACTIVE` / `CLUB_PRE_CREATE` / `INACTIVE` 的触发条件？
- [ ] 74. 为什么把 `PostalCode` 做成独立节点而不是 Customer 的属性？Article 侧为什么把大部分属性"扇出"成 12 类节点（这本质上是什么操作）？
- [ ] 75. 季节关系五步 Cypher：为什么 1 月 / 2 月要归到 `year-1`？`head(collect(node))` 取的是什么？为什么关系名是动态的就必须用 `apoc.create.relationship`？
- [ ] 76. 日期为什么用 `toInteger(substring(d, 0, 4))` 与 `substring(d, 5, 2)` 解析，而不是用日期函数？
- [ ] 77. 季节查询 `(c)-[:FALL_2019]->()<-[:NEXT]-(end)` 为什么要**反向**走一条 `NEXT`？本章最重要的性能结论是什么（完全依赖图遍历而非属性过滤）？

#### 第 9 章：LangChain4j / Spring AI 图增强

- [ ] 78. 图增强的**四步流程**是什么？为什么 LLM 生成的摘要要**保留购买顺序**？
- [ ] 79. 为什么必须用 `db.create.setRelationshipVectorProperty` / `db.create.setNodeVectorProperty`？用普通 `SET` 会出什么问题？
- [ ] 80. LangChain4j 的四个 Maven 依赖与各自版本（0.36.0 / 0.36.0 / 0.35.0 / 0.35.0）分别是什么？
- [ ] 81. `application.properties` 关键项：chat model 与 embedding model 各用什么模型？`neo4j.database` 与 `config.batchSize` 的值？
- [ ] 82. `@AiService` 里的 Prompt 五段结构是什么？`Do not make anything up` 属于哪一段、起什么作用？
- [ ] 83. **Haystack 的 Pipeline 与 LangChain4j 的 AiServices 在组装 RAG 链时的写法差异是什么**？Spring AI 的 `ChatClient` 链式调用又有什么不同（为什么原书说它"没有被那样抽象"）？
- [ ] 84. `EmbeddingModel.embed()` 在两个 Java 框架的返回类型差异？（`Response<Embedding>` vs `float[]` / `List<float[]>`）
- [ ] 85. `db.index.vector.queryNodes` 与 `db.index.vector.queryRelationships` 分别用在什么场景？各举一个本书用到的索引名。
- [ ] 86. 为什么**向量相似度不是对称的**（A 的 Top-5 里有 B，B 的 Top-5 未必有 A）？`apoc.coll.subtract` 在完整推荐查询里做什么？

#### 第 10 章：GDS 图算法与社区推荐

- [ ] 87. GDS 算法的**通用三步流程**是什么？`stream` / `mutate` / `write` 三种模式各自的取舍？
- [ ] 88. KNN 投影为什么用 `sourceNodeProperties: sr { .embedding }` 从**关系**上取嵌入，而不是从 Customer 节点取？
- [ ] 89. 默出 `gds.knn.write` 的参数（`writeRelationshipType` / `writeProperty` / `topK` / `similarityCutoff`）？为什么 cutoff 定 **0.9**？
- [ ] 90. KNN 与 Louvain 默认都是**非确定性**的 —— 怎么拿到确定性结果？为什么社区 ID 每次运行都可能不同？
- [ ] 91. Louvain 投影为什么必须加 `{ undirectedRelationshipTypes: ['*'] }`？`modularity` 衡量的是什么？算法跑完为什么必须 `gds.graph.drop`？
- [ ] 92. 为什么**社区比朴素向量相似度**给出的推荐更好？（向量只给"最近的几个人"、存在异质性与非对称性；社区给"一类人"）
- [ ] 93. 协同过滤 vs 基于内容过滤的定义？八步推荐查询里 `inCommunity − outCommunity` 再减掉客户已购商品的逻辑是什么？
- [ ] 94. 原书"社区 × 年龄组"查询里 `10 < age < 20` 这种写法有什么问题？边界值（age 恰为 10 / 20 / 30 / 50）会落到哪一组？

#### 第 11 章：云平台选型

- [ ] 95. 云对 GenAI 不可或缺的**五个优势**？四类**专属 AI 服务**分别是什么？
- [ ] 96. 三云在 AI 能力上的代表产品：Vertex AI / SageMaker / Azure AI 各自的预训练模型来源与数据服务？
- [ ] 97. 可扩展性与性能的四个考量？三云在**高性能硬件**（TPU / Inferentia + Trainium / FPGA）与**区域数**上的差异？
- [ ] 98. 五项定价考量？**预留实例最高 75% 折扣** 与 **Spot / Preemptible 最高省 90%** 分别适合什么负载？**egress costs** 指什么？
- [ ] 99. 安全的责任边界：哪些默认启用、哪些必须手动配置？**数据驻留（data residency）** 为什么不是预配置的？HIPAA / GDPR / SOC 2 各管什么？

#### 第 12 章：容器化部署与生产化

- [ ] 100. Dockerfile 六行各自的作用？`EXPOSE 8080` 为什么"只是声明"（Gradio 默认端口是多少）？
- [ ] 101. `requirements.txt` 六个依赖各自的角色？为什么 `neo4j-haystack==2.0.3` 是给 **Haystack 2.x** 用的？
- [ ] 102. `gcloud run deploy` 的关键参数：`--port=8080` / `--allow-unauthenticated` / `--set-env-vars` / `--region` / `--platform=managed` 各做什么？前两个各有什么风险？
- [ ] 103. 为什么本地 Neo4j 上云要用 `ngrok tcp 7687`？生产环境为什么绝不能这么干（应改用哪些方案）？
- [ ] 104. 生产架构里 **Primary（READ + WRITE）与 Secondary（只读 + GDS）** 如何分工与扩容？配套用什么做监控告警？
- [ ] 105. 初始导入前必须先回答哪三个问题？**事务式加载 vs `neo4j-admin import`** 的取舍？为什么生产主链路不该用 `LOAD CSV`？

#### 第 13 章：全书收束

- [ ] 106. 按序复述 GraphRAG 推荐链路六步：建图 → 季节关系 → 摘要 + embedding → KNN → 社区检测 → 推荐。
- [ ] 107. 为什么说本书的推荐应用"用 GraphRAG **并不是为了让 LLM 生成给最终用户看的文本**"？
- [ ] 108. "**这是一把手术刀，不是一把斧头**"的比喻：对数据不熟悉 vs 非常熟悉时，让 LLM 生成数据模型各有什么后果？

#### 补录小节：四个遗漏小节（第 2 / 3 / 5 章）

- [ ] 109. 第 2 章三类检索技术的**分数量纲**为什么互不相容？DPR 点积、BM25、第 5 章 Neo4j 余弦三者各自的样例取值范围是多少，为什么不能用同一个阈值三路通吃？
- [ ] 110. 为什么说 passage retrieval **不是并列的"第四类"**而是向量检索的下游？retriever 的点积分与 reader 的 `relevance_logits`（经 softmax）分别在衡量什么？为何低 retriever 分也会被 reader 顶到第一？
- [ ] 111. `ch3/imdb_kg.py` 用 `CREATE` 建节点/关系且未加任何约束，重复执行会发生什么？为什么拿整段剧情文本做 `MATCH` 匹配键很脆弱？本节的 `(:Movie)-[:HAS_PLOT]->(:Plot)` 与第 5 章 `FOR (m:Movie) ON (m.embedding)` 的模型差别在哪？
- [ ] 112. 不用 Cypher 的 `document_store.query_by_embedding(top_k=3)` 相比 Cypher 版**丢了什么能力**？为什么运行 `search_chatbot.py` 的启动成本里包含一次**索引 DROP + CREATE**？启动前必须先完成哪一步（否则界面正常但查不出结果）？

[!warning] 全书高频易错点速记
- 换 embedding 模型 → **必须重建向量索引**（维度变了）；
- `exists()` 在 Neo4j 5.x 已废弃，用 `IS NOT NULL`；
- 关系属性索引 **仅 5.x+** 支持；
- Cypher **不支持** `10 < age < 20` 链式比较；
- 本地 Neo4j 上云要用 ngrok，但**生产绝不能这么干**；
- `EXPOSE 8080` 只是声明，应用必须真的监听 8080；
- `--allow-unauthenticated` 会把服务与密钥额度暴露给公网。

## 相关笔记

- `[[Neo4j]]` — 属性图数据库，本书的数据底座
- `[[Cypher]]` — 图查询语言，全书的检索与建模载体
- `[[GraphRAG]]` — 图 + RAG 的核心范式，本书主线
- `[[RAG]]` — 检索增强生成，GraphRAG 的前身与对照
- `[[知识图谱]]` — 建模方法论的落点
- `[[向量检索]]` — 与图检索互补的召回手段
- `[[Embedding]]` — 连接文本与图结构的桥梁
- `[[混合搜索]]` — 向量 + 关键词 + 图遍历的三路融合
- `[[Haystack]]` — Python 侧 Pipeline 编排框架（Ch4–6、Ch12）
- `[[LangChain4j]]` — Java 侧 AiServices 框架（Ch9）
- `[[Spring AI]]` — Spring 生态的 ChatClient / VectorStore（Ch9–10）
- `[[Graph Data Science]]` — GDS 图算法库（KNN / Louvain / 中心性）
- `[[KNN]]` — 相似客户关系的构建算法
- `[[PageRank]]` — 图中心性/重要性度量的代表算法
- `[[社区检测]]` — Louvain，把客户分组以提升推荐质量
- `[[APOC]]` — 动态关系创建、集合运算等实用过程库
- `[[推荐系统]]` — 协同过滤 / 内容过滤 / 图算法的第三条路
