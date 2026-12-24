---
title: "LLM Engineer's Handbook"
source: "LLM Engineer’s Handbook (Paul Iusztin, Maxime Labonne) (Z-Library).pdf"
author: "Paul Iusztin, Maxime Labonne"
tags:
  - AI
  - LLM
  - RAG
  - 微调
  - MLOps
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 681
status: 精读完成
rating: 核心必复习
source_chars: 854616
---

# LLM Engineer's Handbook

> [!abstract] 全书主线
> 一本「**把 LLM 系统做成产品**」的工程书，不是算法书。核心方法论是 **FTI（Feature / Training / Inference）管道架构**，用一个贯穿全书的 **LLM Twin** 项目（模仿你本人写作风格与人格的 AI 分身）把整条链路跑通：
> **数据采集 → 特征管道（清洗/分块/嵌入）→ 训练管道（SFT + DPO 对齐）→ 评估 → 推理优化 → RAG 推理管道 → 部署 → LLMOps（CI/CD/CT + 提示监控）**。
> 技术栈：**Hugging Face + ZenML（编排）+ Comet ML / Opik（实验跟踪与提示监控）+ MongoDB（数据仓）+ Qdrant（向量库）+ Unsloth / TRL（微调）+ AWS SageMaker（部署）+ Docker**。
> 一句话总结：**以数据为中心（data-centric）+ 模型无关（model-agnostic）+ 三条管道解耦**。

---

## 目录概览（全书骨架）

| 章 | 标题 | 起始页 | 主线问题 |
|---|---|---|---|
| 1 | Understanding the LLM Twin Concept and Architecture | p26 | 我们要造什么？为什么？用 **FTI 架构** 怎么组织？ |
| 2 | Tooling and Installation | p65 | 用什么工具链？怎么本地装好跑通？ |
| 3 | Data Engineering | p108 | 怎么从 Medium/Substack/LinkedIn/GitHub 抓数据进仓库？ |
| 4 | RAG Feature Pipeline | p164 | [[嵌入]]/[[向量数据库]]/vanilla [[RAG]] 原理 + 特征管道实现 |
| 5 | Supervised Fine-Tuning | p268 | 指令数据集怎么造？全参 / [[LoRA]] / [[QLoRA]] 怎么训？ |
| 6 | Fine-Tuning with Preference Alignment | p310 | 用 [[DPO]] 把模型对齐到人类偏好 |
| 7 | Evaluating LLMs | p353 | 通用/领域基准怎么选？**LLM 评估**怎么做？ |
| 8 | Inference Optimization | p395 | 推测解码 / 模型并行 / 量化，推理引擎对比 |
| 9 | RAG Inference Pipeline | p435 | 高级 RAG：self-query、reranking、过滤向量检索 |
| 10 | Inference Pipeline Deployment | p485 | 在线/异步/批量推理；SageMaker + FastAPI 微服务 |
| 11 | MLOps and LLMOps | p553 | Docker 容器化、CI/CD/CT、提示监控 |
| 附录 | MLOps Principles | p~640 | 六条 **MLOps** 原则 |

> [!tip] 复习策略
> 本书的「骨架」是第 1 章的 FTI 架构（p45 图 1.5 + p54 图 1.6）。**先把这两张图默写下来**，后面 10 章都是往这个骨架里填肉：
> 第 3-4 章填「数据 + 特征管道」，第 5-7 章填「训练管道 + 评估」，第 8-10 章填「推理管道」，第 11 章填「Ops 层」。

---

## 第一部分 概念与架构（第 1-2 章）

### 第 1 章 Understanding the LLM Twin Concept and Architecture（p26）

> [!abstract] 本章主线
> 三步规划法：**Why（为什么造 **LLM Twin**）→ What（MVP 做什么）→ How（用 **FTI 架构** 怎么做）**。
> 本章**没有代码**，但它是全书的"地图"。读完应该能回答：LLM Twin 是什么、和 copilot 有什么区别、为什么不能直接用 ChatGPT、FTI 三条管道各自的输入输出接口是什么、LLM Twin 的四条管道（数据/特征/训练/推理）分别负责什么、各用什么算力。

#### Understanding the LLM Twin concept（p27）

- 本书的学习立场：**学 LLM 和生产级 ML 最好的方式是亲手把系统造出来**（get your hands dirty）。
- 造新产品前工程上要走三个规划步骤：

| 步骤 | 回答的问题 | 性质 | 本章对应小节 |
|---|---|---|---|
| ① 理解要解决的问题 | **Why** —— 为什么要造它 | 产品向（dream） | Understanding the LLM Twin concept |
| ② 设计第一版最小功能 | **What** —— 要造什么 | 产品向（realistic） | Planning the MVP |
| ③ 系统设计 | **How** —— 怎么造 | 技术向 | FTI pipelines + System architecture |

##### What is an LLM Twin?（p28）

**定义**：LLM Twin 是一个 **AI character**，把你的**写作风格（writing style）、声音（voice）、人格（personality）**注入一个 LLM，是「你自己在 LLM 里的数字投影（digital version projected into an LLM）」。

> [!note] 核心机制：style transfer（风格迁移）
> LLM 反映的是它训练所用的数据。**喂莎士比亚 → 写得像莎士比亚；喂 Billie Eilish → 写出她的风格歌曲**。
> 本书不挑一个"名人人格"，而是**在我们自己的 persona 上做风格迁移**。
> 除了微调，还会用**高级 [[RAG]] 技术**——用"我们自己的历史嵌入"去**条件化（condition）自回归生成过程**。细节在第 5 章（微调）与第 4、9 章（RAG）。

- 作者特意用了 **"projected"（投影）** 这个词：**任何投影都会丢信息**，所以这个 LLM **不是你**，它只是复制了训练数据所反映出的那一面。
- 可以微调成 twin 的素材场景：

| 素材 |  specialize 方向 |
|---|---|
| LinkedIn 帖子 + X 长推 | 写社交媒体内容 |
| 与亲友的聊天消息 | 未加滤镜版的你 |
| 学术论文与文章 | 正式、有教育意义的内容 |
| 代码 | 按你的写法实现代码 |

> [!warning] 易错点：核心策略只有一条
> 上面所有场景都能归约为：**收集你的数字数据（的一部分）→ 用不同算法喂给 LLM**。最终 LLM 反映的就是所收集数据的 voice 与 style。
> 但这引出一串问题（技术面：如何拿到数据？数据够不够？什么数据有价值？道德面：做这件事本身 OK 吗？会不会变成复读机？）——**本节只负责回答 Why**。

##### Why building an LLM Twin matters（p30）

- 对工程师（及任何职业）而言，**建立个人品牌（personal brand）比一份标准简历更值钱**；而写 LinkedIn / X / Medium 内容极耗时间，最终会灵感枯竭或没时间。
- 定位（明确限定范围）：**在 LinkedIn、X、Instagram、Substack、Medium（或其他博客）上用我们自己的风格和声音写个性化内容**。只做**写作副驾驶（writing co-pilot）**，不用于任何不道德场景。
- 用法：不用从零写，而是**把主意的骨架（skeleton of our main idea）喂给 LLM Twin**，让它干苦力；最后人来审校和排版。

> [!note] 三个价值点（背下来）
> 1. **Create your brand** —— 建立个人品牌
> 2. **Automate the writing process** —— 自动化写作流程
> 3. **Brainstorm new creative ideas** —— 头脑风暴新创意

> [!warning] 泛化边界
> 因为这个 LLM 是通过**微调 + 提示工程 + RAG** 在「写内容」这个 niche 上专门化的，**拿去干别的事大概率会失败**。
> 道德边界：只在我们**自己的**个人数字数据上微调，不收集他人数据去冒充他人身份；每个人有自己的 LLM Twin，访问权限受限。

##### What's the difference between a co-pilot and an LLM Twin?（p31）

| 概念 | 定义 |
|---|---|
| **Co-pilot（副驾驶）** | 在编程、写作、内容创作等任务中**增强人类用户**的 AI 助手/工具 |
| **Twin（数字孪生）** | 真实世界实体的 **1:1 数字表示**，常用 AI 弥合物理世界与数字世界的鸿沟。**LLM Twin = 学会模仿你的声音、人格与写作风格的 LLM** |

> [!note] 二者关系
> 两个不同概念，但可以**组合成一个强大方案**：一个"用你的口吻写作的内容创作 AI 助手" = **你的 LLM Twin co-pilot**。

##### Why not use ChatGPT (or another similar chatbot)?（p32）

> [!warning] 限定语境
> 本节只讨论「**用 ChatGPT 之类聊天机器人生成个性化内容**」这一场景，不是全面否定 OpenAI 的 GPT API。

**根本原因**：ChatGPT **没有针对你的写作风格与声音做个性化**，输出**非常通用（generic）、没有主次（unarticulated）、啰嗦（wordy）**。而长期做品牌，**保持原创声音（original voice）是生死线**。

直接用 ChatGPT 的两个坑：

1. **幻觉导致错误信息** —— 人工逐条检查幻觉、或用第三方工具评估结果，是"乏味且低效的体验"。
2. **繁琐的手工提示** —— 必须手工拼提示词、注入外部信息；由于你对提示词和注入数据没有完全控制权，**多次会话之间生成的答案很难复现**。用 API + LangChain 能解决一部分，但需要编程能力。

**LLM Twin 的关键不在模型本身，而在五件事**：

| # | 关键环节 |
|---|---|
| 1 | 我们**收集什么数据** |
| 2 | 我们怎么**预处理数据** |
| 3 | 我们怎么**把数据喂进 LLM** |
| 4 | 我们怎么**串联多个提示**得到想要的结果 |
| 5 | 我们怎么**评估生成内容** |

> [!note] 结论：要造的是"系统"，不是"提示词"
> 手工管理/注入多个数据源、评估输出，在 ChatGPT 网页界面里极其繁琐。**解法是建一个 LLM 系统把下面 6 步封装并自动化**：
> 数据采集 → 数据预处理 → 数据存储/版本化/检索 → LLM 微调 → [[RAG]] → 生成内容评估。
> 全书框架是 **LLM-agnostic** 的：只要某个模型能被编程操控且暴露微调接口，就能接进来。

> [!tip] 一句最重要的话
> **大多数成功 ML 产品的关键是「以数据为中心」（data-centric）+「架构模型无关」（model-agnostic）**——这样你就能在自己的数据上快速实验多个模型。

#### Planning the MVP of the LLM Twin product（p34）

##### What is an MVP?（p34）

**定义**：MVP（minimum viable product）是**只包含刚好够用的功能**的产品版本，用来吸引早期用户并在开发初期验证产品概念的可行性；目的通常是**以最小投入获取市场洞察**。

| MVP 的好处 | 说明 |
|---|---|
| Accelerated time-to-market | 快速上市，获得早期牵引 |
| Idea validation | 在投入完整开发前用真实用户验证想法 |
| Market research | 洞察目标受众喜欢什么 |
| Risk minimization | 减少投在一个可能失败的产品上的时间与资源 |

> [!warning] 易错点：不要丢掉 V
> **必须守住 MVP 里的 V（viable）**：产品必须提供**端到端的用户旅程**，不能有"做了一半的功能"，哪怕是最小版本。
> 它必须是一个**能跑、体验好、用户愿意一直用并期待它进化**的产品。

##### Defining the LLM Twin MVP（p35）

**资源约束（思想实验，贴近真实初创）**：

- 3 人团队（2 名 ML 工程师 + 1 名 ML 研究员）
- 自己的笔记本
- 个人出资的算力（如训练 LLM）
- 热情

**目标函数**：**最大化「产品价值 / 投入的努力与资源」**。

**敲定的 MVP 功能清单**：

| # | 功能 |
|---|---|
| 1 | 从 **LinkedIn、Medium、Substack、GitHub** 个人主页采集数据 |
| 2 | 用采集到的数据**微调一个开源 LLM** |
| 3 | 用我们的数字数据**填充向量数据库**供 [[RAG]] 使用 |
| 4 | 生成 LinkedIn 帖子，综合利用：用户提示 / [[RAG]]（复用引用旧内容）/ 新帖子、文章、论文作为额外知识 |
| 5 | 一个简单的 Web 界面：配置社交媒体链接 & 触发采集；发送提示或外部资源链接 |

> [!tip] 定位提示
> 功能看起来不多，但要求系统**成本有效（cost effective）、可扩展（scalable）、模块化（modular）**——这三个词是后面所有架构选择的判据。

#### Building ML systems with feature/training/inference pipelines（p37）

##### The problem with building ML systems（p37）

> [!note] 核心论断
> **训练模型在大多数用例里是最直接的一步**；真正复杂的是选架构与超参——那不是工程问题，是**研究问题**。
> 工程上必须额外考虑：

| 工程议题 |
|---|
| 摄取、清洗、验证**新鲜数据** |
| 训练 vs 推理的**环境差异** |
| 在**正确的环境**里计算与服务特征 |
| **成本有效**地服务模型 |
| 数据集与模型的**版本、跟踪、共享** |
| 监控基础设施与模型 |
| 部署到**可扩展的基础设施** |
| **自动化**部署与训练 |

**分工**：这些是 ML / MLOps 工程师要考虑的；研究或数据科学团队通常负责训练模型。

> [!info] 建议复习原书图表：第 39 页 - 图 1.1 Common elements from an ML system
> 核心结论：**真实 ML 系统里 ML 代码只占极小一角**，周围还有配置、自动化、数据采集、数据验证、测试调试、资源管理、模型分析、流程与元数据管理、服务基础设施、监控等一大堆组件——这正是需要一套"样板架构"的原因。

**关键提问**：怎么把这些组件连成一个**同质（homogenous）系统**？
类比经典软件：**DB + 业务逻辑 + UI** 三层——每层可以很复杂，但高层架构就这三块。**ML 应用是否也有类似的东西？**

##### The issue with previous solutions（p40）

**方案一：单体批式架构（monolithic batch architecture）**（图 1.2，p41）

- 把**特征创建、模型训练、推理耦合在同一个组件**里，按计划批式运行，预测结果被第三方应用（如 dashboard）消费。
- **唯一优点**：用同一份代码生成特征，**默认解决了 training-serving skew**（特征在训练时和推理时计算方式不一致的问题）。
- 数据量小时能跑通。

> [!warning] 单体批式的 5 个致命问题
> 1. 特征**不可复用**（本系统或其他系统都用不了）
> 2. 数据一变大，就得**重构整个代码库**去支持 PySpark 或 Ray
> 3. 很难把预测模块**用更高效的语言（C++ / Java / Rust）重写**
> 4. 很难在特征 / 训练 / 预测模块之间**多团队分工**
> 5. **无法切换到流式技术**做实时训练

**方案二：无状态实时架构（stateless real-time architecture）**（图 1.3，p43）

- 额外问题：**做预测时必须通过客户端请求把整个 state 传过来**，才能计算特征再喂模型。
- 例子 1（电影推荐）：不能只传 user ID，必须传**整个用户状态**（姓名、年龄、性别、观影历史……）。易错，且客户端与模型服务**紧耦合**。
- 例子 2（带 [[RAG]] 的 LLM）：作为上下文附在 query 上的文档就是我们的**外部状态**。如果不把记录存在[[向量数据库]]里，就必须随用户 query 一起传过去 —— **客户端得知道怎么查询检索文档，这是不可行的**。

> [!warning] 反模式（antipattern）
> **让客户端应用知道如何访问或计算特征，是反模式。**
> 本章的核心问题就此成型：**如何在不把特征塞进客户端请求的前提下访问特征做预测？**（例如：只给 user ID 怎么出推荐？）

**方案三：Google Cloud 的生产级架构**（图 1.4，p44）

- 可行，但**非常复杂、不直观**，没有丰富的生产运维经验很难看懂；而且**不知道如何从小做起、随时间演进**。
- 来源：https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning （CC BY 4.0）

##### The solution – ML pipelines for ML systems（p45）

> [!note] FTI 管道定义
> 任何 ML 系统都可归约为三条管道：**Feature（特征）/ Training（训练）/ Inference（推理）**——对应经典软件的 DB / 业务逻辑 / UI。
> 有了它，每条管道的**职责范围（scope）与接口（interface）**都能被清晰定义，组件间如何交互一目了然：**从图 1.4 的 20 个活动部件降到 3 个**。

> [!info] 建议复习原书图表：第 46 页 - 图 1.5 FTI pipelines architecture
> 核心结论：**特征管道 → **特征平台**（feature store）→ 训练管道 → 模型注册表（model registry）→ 推理管道**，三者通过"特征平台 + 模型注册表"这两个**共享存储**解耦；
> 关键是**接口固定**，而不是实现固定——每条管道可以跑在不同进程/硬件上，用不同技术栈、由不同团队写、按不同方式伸缩。

##### The feature pipeline（p46）

- **输入**：原始数据；**输出**：模型训练或推理所需的 **features 和 labels**。
- 特征与标签**不直接传给模型**，而是**存进 特征平台**（feature store）——负责 **存储、版本化、跟踪、共享**特征。
- 因为特征有状态（始终有一份最新特征），可以轻松发给训练与推理管道；因为数据被版本化，**可以保证训练时与推理时的特征一致 → 避免 training-serving skew**。

##### The training pipeline（p47）

- **输入**：**特征平台**里的 features + labels；**输出**：训练好的模型 → 存进 **model registry**。
- 模型注册表角色类似特征平台，但这次**模型是一等公民**：存储、版本化、跟踪、共享给推理管道。
- 现代模型注册表大多支持 **metadata store**，可记录模型是怎么训的——最重要的是**用了哪个版本的 features / labels**，因此**永远知道模型是在什么数据上训的**。

##### The inference pipeline（p47）

- **输入**：**特征平台**的 features + labels、model registry 的训练好的模型；**输出**：预测（batch 或 real-time 模式）。
- 预测去向由你决定：批式系统存进 DB；实时系统回给发起请求的客户端。
- 因为特征、标签、模型都被版本化，**升级 / 回滚部署非常容易**：永远知道 model v1 用 F1/F2/F3，model v2 用 F2/F3/F4，所以能快速切换模型与特征之间的连接。

##### Benefits of the FTI architecture（p48）

> [!note] 必须背下来的三条接口
> 1. **特征管道**：摄入数据 → 输出 features 与 labels → 存进 feature store
> 2. **训练管道**：查询 feature store 的 features 与 labels → 输出模型 → 存进 model registry
> 3. **推理管道**：用 feature store 的特征 + model registry 的模型 → 做预测
>
> **不管系统多复杂，这三个接口不变。**

| 好处 | 说明 |
|---|---|
| 直观易用 | 只有 3 个组件，容易理解 |
| 技术栈自由 | 每个组件可用自己的技术栈写，能适配大数据/流式数据等特定需求，**为工作选最好的工具** |
| 团队可拆分 | 三个组件之间接口透明，可由不同团队开发，开发与扩展更可控 |
| 独立伸缩运维 | 每个组件可独立**部署、伸缩、监控** |

> [!warning] 常见误解：FTI 只有 3 条管道？
> **不是**。实际系统通常会有更多管道。例如特征管道可由"计算特征的服务 + 校验数据的服务"组成；训练管道可由"训练 + 评估"组成。
> **FTI 管道是逻辑层（logical layers）**——每条内部可以很复杂、包含多个服务；**必须遵守的是它们之间通过 feature store 与 model registry 交互的接口**。这样每个 FTI 组件才能独立演进、互不感知细节、不会因为改动而破坏系统。

> [!info] 延伸阅读
> Jim Dowling（Hopsworks CEO / 联合创始人）的两篇文章是本节灵感来源：
> - From MLOps to ML Systems with Feature/Training/Inference Pipelines：https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines
> - Modularity and Composability for AI Systems with AI Pipelines and Shared Storage

#### Designing the system architecture of the LLM Twin（p50）

> [!tip] 本节立场
> **先不管工具与技术栈**。只定义**高层架构**，做到 **language / framework / platform / infrastructure 全无关**；只关注每个组件的 scope、interface、interconnectivity。实现细节留到后续章节。

##### Listing the technical details of the LLM Twin architecture（p51）

| 层面 | 技术需求 |
|---|---|
| **数据侧** | 从 LinkedIn / Medium / Substack / GitHub **全自动、按计划**采集数据；**标准化**爬取数据并存入数据仓；**清洗**原始数据；构造**指令数据集（instruct datasets）**用于微调；**分块 + 嵌入**清洗后的数据，把向量化数据存入[[向量数据库]]供 [[RAG]] 用 |
| **训练侧** | 微调各种规模的 LLM（**7B / 14B / 30B / 70B**）；在各种规模的指令数据集上微调；**切换 LLM 类型**（如 Mistral ↔ Llama ↔ GPT）；跟踪对比实验；部署前**测试**潜在的生产 LLM 候选；新指令数据集就绪时**自动启动训练** |
| **推理侧** | 提供 **REST API** 给客户端；为 [[RAG]] **实时访问向量数据库**；支持不同规模 LLM 的推理；基于用户请求**自动伸缩**；**自动部署**通过评估步骤的 LLM |
| **LLMOps 侧** | 指令数据集的**版本化、血缘（lineage）、可复用**；模型的版本化、血缘、可复用；**实验跟踪**；**CT / CI / CD**（持续训练 / 持续集成 / 持续交付）；**提示与系统监控** |

> [!question] 自测
> 上面 4 组需求里，哪几条是直接由「**数据版本化 + 模型注册表**」支撑的？哪几条必须靠「**编排器（orchestrator）**」？
> （答案：数据集/模型版本化、血缘、复用靠 feature store + model registry；按计划采集、新数据触发训练、自动部署靠编排器实现的 CT/CI/CD。）

##### How to design the LLM Twin architecture using the FTI pipeline design（p53）

**拆成四个核心组件**（而不是三个）——多出来的是 **数据管道（data pipeline）**：

| 组件 | 归属（最佳实践） |
|---|---|
| **Data collection pipeline** | 数据工程团队 |
| Feature / Training / Inference pipelines | ML 工程团队 |

> [!warning] 为什么要 4 条而不是 3 条？
> 因为 FTI 三条管道**消费的是已标准化的数据**，而"从社交平台抓取原始数据"这一步不属于 FTI 任何一条——它是独立的 **data pipeline**。
> 书中明确：**数据工程团队拥有数据管道，ML 工程团队拥有 FTI 管道**。
> 但本书是 3 人小团队做 MVP，**必须端到端全做**（初创公司常态，工程师要"一人多帽"）。

> [!info] 建议复习原书图表：第 54 页 - 图 1.6 LLM Twin high-level architecture
> 核心结论：LLM Twin = **数据收集管道（ETL → NoSQL 数据仓）→ 特征管道（清洗/分块/嵌入 → 逻辑特征平台 = 向量 DB + artifacts）→ 训练管道（微调 → 模型注册表）→ 推理管道（REST API + RAG + 提示监控）**；
> 关键是**每条管道的算力与伸缩方式都不同**（见下表），FTI 设计允许你按组件分别选型。

##### Data collection pipeline（p54）

- 用 **ETL（extract, load, transform）** 模式：从社交平台**抽取**数据 → **标准化** → **加载到数据仓**。
- **输出**：一个 **NoSQL DB 充当数据仓（data warehouse）**。文本天然非结构化，**NoSQL 正合适**。
  - 虽然 MongoDB 之类 NoSQL 不被叫作数据仓，但**在我们系统里它就是数据仓**——因为它存储着由各种 ETL 管道汇聚来的、标准化的、随时可被 ML 系统摄入的原始数据。

> [!warning] 道德边界（原文明确声明）
> 数据收集管道**只抓取你自己的社交平台数据，不会访问他人**。
> 本书作为示例，已**征得同意**后才把采集数据公开用于学习；**未经同意使用他人数据是不道德的**。

**数据分三类**（按**类别**而非**来源**分组）：

| 类别 | 来源 |
|---|---|
| **Articles** | Medium、Substack |
| **Posts** | LinkedIn |
| **Code** | GitHub |

- **为什么要抽象掉来源**：给 LLM 喂一篇文章时，它来自 Medium 还是 Substack **不重要**（保留 source URL 作为 metadata 以便引用即可）；
  但从**处理、微调、RAG** 的角度，**必须知道数据类型**，因为**每类的处理方式不同**（例如 post / article / code 的**分块策略完全不同**）。
- **按类别而非来源分组的收益**：可以快速插入新平台（X → posts，GitLab → code），**只需挂一个新的 ETL，其余代码无需改动**。

##### Feature pipeline（p56）

- 职责：从数据仓取原始 **articles / posts / code**，处理后载入 **特征平台**。
- LLM Twin 特征管道的 4 个自定义特性：

| # | 特性 |
|---|---|
| 1 | 对三类数据（articles / posts / code）**分别用不同方式处理** |
| 2 | 包含微调与 RAG 都必需的三个处理步骤：**cleaning（清洗）、chunking（分块）、embedding（嵌入）** |
| 3 | 生成数字数据的**两份快照**：清洗后（用于微调）+ 嵌入后（用于 RAG） |
| 4 | 使用 **logical feature store（逻辑特征平台）**，而不是专门的特征平台产品 |

> [!note] 逻辑特征平台怎么实现的（重要设计决策）
> 任何 [[RAG]] 系统都已有[[向量数据库]]。**与其再引入一个专用 feature store，不如用「向量 DB + 一些额外逻辑」来满足我们需要的 feature store 属性**。
> - 向量 DB **没有 "training dataset" 概念**，但**可以当 NoSQL DB 用**：用 ID + collection name 就能取数据点 → 可以**不做向量检索**就查询新数据点。
> - 取回的数据被包成**版本化、可跟踪、可共享的 artifact**（MLOps 概念，见第 2 章）。
> - **训练管道**用 instruct datasets 作为 artifacts（离线场景完美）；**推理管道**用向量检索查询向量 DB 取上下文（在线场景，向量 DB 天生适合）。

##### Training pipeline（p58）

1. 消费**特征平台**里的 **instruct datasets**，微调 LLM，把微调后的权重存入 **model registry**。
2. 逻辑特征平台里出现新 instruct dataset → **触发训练管道** → 消费 artifact → 微调。
3. **初期由数据科学团队主导**：跑多组实验找最佳模型与超参（自动超参搜索或手工）。
4. 用**实验跟踪器（experiment tracker）**记录一切有价值的东西并在实验间对比 → 挑出最佳超参与模型 → 作为**生产候选 LLM** 存入模型注册表。
5. 实验阶段结束后，**固化并复用找到的最佳超参**，消除流程里的人工环节 → 完全自动化训练，即 **CT（continuous training）**。

**Testing pipeline（测试管道）**——比微调期的分析更严格：

- 上生产前必须用**更严格的一组测试**评估，确认新候选优于当前在产模型。
- 通过后模型被标记为 **accepted** 并部署到生产的推理管道。

> [!warning] 强烈建议保留人工环节
> **即使在全自动化 ML 系统里，接受新生产模型前仍建议有一个人工步骤**——就像重大动作前的"红色按钮"。
> 由专家查看测试组件生成的**报告**，确认没问题后批准，自动化流程才继续。

**本组件需要回答的 LLM 特有问题**（全书后面回答）：

| # | 问题 |
|---|---|
| 1 | 怎么实现 **LLM 无关（LLM-agnostic）**的管道？ |
| 2 | 该用哪种微调技术？ |
| 3 | 怎么把微调算法**扩展**到不同规模的 LLM 与数据集？ |
| 4 | 怎么从多组实验中**挑选生产候选 LLM**？ |
| 5 | 怎么**测试** LLM 决定是否上生产？ |

**CT 落到编排器**：模块化设计让我们能用 ML 编排器调度与触发不同部分——例如**每周调度**数据收集管道爬取；数据仓有新数据时**触发**特征管道；有新指令数据集时**触发**训练管道。

##### Inference pipeline（p60）

- 连接 **model registry**（加载微调后的 LLM）与 **logical feature store**（访问向量 DB 做 RAG）。
- 通过 **REST API** 接收客户端 query → 用微调 LLM + 向量 DB 执行 [[RAG]] → 返回答案。
- **所有客户端 query、RAG 富化后的提示、生成的答案** → 全部送入**提示监控系统（prompt monitoring system）**用于分析、调试、理解系统；监控系统可按需求**触发告警**（人工或自动处理）。
- 接口层面完全遵循 FTI，但放大看有 LLM/RAG 特有组件：

| 组件 | 作用 |
|---|---|
| **Retrieval client** | 为 RAG 做向量检索 |
| **Prompt templates** | 把用户 query 与外部信息映射为 LLM 输入 |
| **Prompt monitoring 工具** | LLM 特有的可观测性 |

##### Final thoughts on the FTI design and the LLM Twin architecture（p60）

> [!note] 不要教条
> **不必对 FTI 模式过于死板**。它是用来澄清如何设计 ML 系统的工具。
> 例如本书**没有因为"标准做法"就去用专用 feature store**，而是用「向量 DB + artifacts」实现**逻辑特征平台**——**重要的是关注 feature store 提供的属性**（版本化、可复用的训练数据集），而不是它叫什么、是不是一个独立产品。

**算力与伸缩策略（必背表格）**：

| 管道 | 算力类型 | 伸缩方式 |
|---|---|---|
| 数据收集 + 特征管道 | 主要 **CPU**，不需要强机器 | **水平伸缩**（按 CPU / RAM 负载） |
| 训练管道 | 需要**能加载并微调 LLM 的强力 GPU 机器** | **垂直伸缩**（加 GPU） |
| 推理管道 | 介于两者之间：仍需强机器，但算力密集度低于训练 | **水平伸缩**（按客户端请求数）；**必须仔细测延迟**（直接面向用户，影响体验） |

- 结论：该架构满足了本节开头列出的全部技术需求——数据处理符合预期；训练模块化，可快速适配不同 LLM、数据集或微调技术；推理管道支持 RAG 并暴露为 REST API；LLMOps 侧支持数据集与模型的版本化、血缘、复用，有监控服务，整体按 **CT/CI/CD** 设计。

#### Summary（p62）

- 本章目标：理解全书目标 → 理解 **LLM Twin** 概念 → 理解 MVP 与如何在有限资源下规划 → 把概念翻译成带具体需求的技术方案 → 引入 **FTI 设计模式**并展示其在"模块化 + 可扩展"系统设计中的实际应用 → 最终用 FTI 设计出满足全部技术需求的 LLM Twin 架构。
- **造系统时"看清大局（big picture）"至关重要**：理解单个组件如何被集成进整个应用，在做这个组件时非常有价值。
- 后续章节：实现并部署每个组件；MLOps 侧会用计算平台、编排器、模型注册表、artifacts 等工具与概念来支撑全部 MLOps 最佳实践。

#### References（p63）

| 文献 | 链接 |
|---|---|
| Dowling, J. (2024-07-11). From MLOps to ML Systems with FTI Pipelines. Hopsworks | https://www.hopsworks.ai/post/mlops-to-ml-systems-with-fti-pipelines |
| Dowling, J. (2024-08-05). Modularity and Composability for AI Systems with AI Pipelines and Shared Storage. Hopsworks | https://www.hopsworks.ai/post/modularity-and-composability-for-ai-systems-with-ai-pipelines-and-shared-storage |
| Joseph, M. (2024-08-23). The Taxonomy for Data Transformations in AI Systems. Hopsworks | https://www.hopsworks.ai/post/a-taxonomy-for-data-transformations-in-ai-systems |
| Google Cloud. MLOps: Continuous delivery and automation pipelines in ML | https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning |
| Qwak. (2024-06-02). CI/CD for Machine Learning in 2024 | https://medium.com/infer-qwak/ci-cd-for-machine-learning-in-2024-best-practices-to-build-test-and-deploy-c4ad869824d2 |
| Qwak. (2024-07-23). 5 Best Open Source Tools to build End-to-End MLOps Pipeline in 2024 | https://medium.com/infer-qwak/building-an-end-to-end-mlops-pipeline-with-open-source-tools-d8bacbf4184f |
| Salama, K., Kazmierczak, J., & Schut, D. (2021). Practitioners guide to MLOps (1st ed.) [PDF]. Google Cloud | https://services.google.com/fh/files/misc/practitioners_guide_to_mlops_whitepaper.pdf |

---

### 第 2 章 Tooling and Installation（p65）

> [!abstract] 本章主线
> 本章是**工具清单 + 安装章，不含深度 LLM/RAG/MLOps 理论**（理论留到第 11 章，作者认为先跑通用例再讲 Ops 理论更容易懂）。
> 四条主线：**Python 生态与项目安装** → **MLOps/LLMOps 工具链** → **非结构化与向量数据库** → **AWS 准备**。
> 熟悉这些工具可以跳过；仓库 README 里有更精简的安装说明。

| 类别 | 选型 | 作用 |
|---|---|---|
| Python 版本管理 | **pyenv**（Python **3.11.8**） | 多版本隔离 |
| 依赖 + 虚拟环境 | **Poetry 1.8.3** | `pyproject.toml` + `poetry.lock` 锁定依赖树 |
| 任务执行 | **Poe the Poet**（Poetry 插件） | 把 CLI 命令写进 `pyproject.toml`，用别名跑 |
| 模型注册表 | **Hugging Face** | 版本化/共享微调模型 |
| 编排器 | **ZenML** | pipeline/step、artifacts、metadata、stack |
| 实验跟踪 | **Comet ML** | loss、grad norm、GPU/CPU/内存系统指标 |
| 提示监控 | **Opik**（Comet 出品，开源） | LLM trace 级监控 |
| NoSQL | **MongoDB** | 存采集来的原始非结构化数据 |
| 向量库 | **Qdrant** | 存处理后的向量 |
| 云 | **AWS**（S3 / ECR / SageMaker） | 训练与推理算力 |

#### Python ecosystem and project installation（p67）

> [!note] 任何 Python 项目的三件套
> 1. **Python 解释器** —— 全书代码用 **Python 3.11.8** 测试通过（https://www.python.org/downloads/）
> 2. **依赖管理** —— Poetry
> 3. **任务执行** —— Poe the Poet

##### Poetry: dependency and virtual environment management（p69）

**pyenv 用法**：

```bash
pyenv install 3.11.8        # 安装
pyenv versions              # 列出已装版本（* system / 3.11.8）
pyenv global 3.11.8         # 设为系统默认
pyenv local 3.11.8          # 只在当前仓库目录生效（会生成 .python-version）
```

- 仓库里已有 `.python-version` 文件 → 进入目录时 pyenv 自动切到 3.11.8；用 `python --version` 校验应输出 `Python 3.11.8`。
- pyenv 安装：https://github.com/pyenv/pyenv#installation

**Poetry 最小示例**：

```toml
[tool.poetry.dependencies]
python = "^3.11"
requests = "^2.25.1"
numpy = "^1.19.5"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

| 要点 | 说明 |
|---|---|
| 依赖管理器是什么 | 声明、安装、更新、管理项目依赖的外部库 |
| 为什么必须锁版本 | 保证装到的就是项目能跑的版本 |
| 虚拟环境的价值 | 隔离项目依赖与全局依赖，避免版本冲突（例：Project A 要 `numpy==1.19.5`，Project B 要 `numpy==1.26.0`，放全局必然互相破坏） |
| 配置存放 | `pyproject.toml` 在仓库根目录 |

**LLM Twin 仓库安装命令**：

```bash
poetry install --without aws     # 从 pyproject.toml + poetry.lock 装依赖
poetry shell                     # 激活虚拟环境
poetry run <your command>        # 或每次命令前加前缀
```

> [!warning] `pyproject.toml` vs `poetry.lock`（必考）
> - `pyproject.toml` 写的是**版本范围**（如 `requests = "^2.25.1"`）
> - `poetry.lock` 记录的是**实际安装的确切版本**（如 `requests = "2.25.1"`），**并且锁定子依赖（dependencies of dependencies）——这些可能根本没写进 `pyproject.toml`**
> - 结果：所有安装都用同一套版本 → 行为可预测 → 消除 "works on my machine" 问题

**同类工具对比**：

| 工具 | 特点 |
|---|---|
| Venv / Conda | 能建虚拟环境，但**没有依赖管理能力**，只能靠 `requirements.txt`（弱于 lock 文件） |
| Pipenv | 功能接近 Poetry，但**更慢** |
| **uv** | Rust 写的 Poetry 替代品，**极快**，有潜力取代 Poetry：https://github.com/astral-sh/uv |

##### Poe the Poet: task execution tool（p71）

- 定位：**Poetry 之上的插件**，管理和执行项目所需的所有 CLI 命令；把任务定义直接写进 `pyproject.toml`，**不需要额外的 shell 脚本或 Makefile**，复用 Poetry 已有的配置文件。
- 同类：Makefile、Invoke、shell scripts。

```toml
[tool.poe.tasks]
test = "pytest"
format = "black ."
start = "python main.py"
```

```bash
poetry poe test
poetry poe format
poetry poe start
```

```bash
poetry self add 'poethepoet[poetry_plugin]'   # 安装插件
```

**完整安装三步**（假设 pyenv + Poetry 已就绪）：

```bash
git clone https://github.com/PacktPublishing/LLM-Engineers-Handbook
poetry install --without aws
poetry self add 'poethepoet[poetry_plugin]'
```

> [!tip] 为什么要用任务执行工具
> **给所有 CLI 命令套一层 façade（门面）**，显著降低应用复杂度、增强协作——它本身就是**开箱即用的文档**（命令不再散落在 README 里）。
> 后续还需填 `.env`（OpenAI、Hugging Face token 等），细节在仓库 README。

> [!warning] 原文笔误标注
> p71 原文写 "based on the definitions added to the **project.toml** file"，应为 **`pyproject.toml`**（同页前面一直写的是 `pyproject.toml`）。

#### MLOps and LLMOps tooling（p73）

> [!tip] 本章定位
> 本节**不是安装教程**，只讲每个工具是干什么的、用到哪些核心特性。
> MLOps/LLMOps 理论留到第 11 章——作者判断**先跑完 LLM Twin 用例再讲理论更容易懂**。

**本地一键起基础设施**（3 步）：

1. 安装 **Docker 27.1.1** 或更高
2. 按仓库 README 填好 `.env` 里的凭证
3. 运行 `poetry poe local-infrastructure-up` → 本地拉起 **ZenML（http://127.0.0.1:8237/）+ MongoDB + Qdrant**

##### Hugging Face: model registry（p75）

**模型注册表定义**：集中式仓库，管理模型的全生命周期——存储模型连同 **metadata、版本历史、性能指标**，作为 **single source of truth**；对跟踪/共享/文档化模型版本、团队协作至关重要，并且是部署流程的基础组件（与 CI/CD 集成）。

**为什么选 Hugging Face**（而不是 ZenML / Comet / SageMaker 自带注册表）：**看中其生态**——能把微调好的 LLM Twin 模型轻松分享给读者，且遵循 HF 的注册表接口后可与 Unsloth（微调）、SageMaker（推理）等整个 LLM 生态无缝集成。
→ **通常选与项目工具链和需求集成度最高的那个注册表。**

| 模型 | 链接 |
|---|---|
| TwinLlama 3.1 8B（微调后） | https://huggingface.co/mlabonne/TwinLlama-3.1-8B |
| TwinLlama 3.1 8B DPO（偏好对齐后） | https://huggingface.co/mlabonne/TwinLlama-3.1-8B-DPO |
| Demo Space（8B） | https://huggingface.co/spaces/mlabonne/TwinLlama-3.1-8B |
| Demo Space（8B DPO） | https://huggingface.co/spaces/mlabonne/TwinLlama-3.1-8B-DPO |

> [!info] 建议复习原书图表：第 76 页 - 图 2.1 Hugging Face model registry example
> 核心结论：HF 模型页把**模型卡 + 版本历史 + 文件 + 指标**集中展示，直观体现"模型注册表 = 模型的一等公民存储 + 单一事实来源"。

##### ZenML: orchestrator, artifacts, and metadata（p76）

**ZenML 定位**：**ML 与 MLOps 之间的桥梁**。核心价值是让 ML 管道的**可追溯（traceability）、可复现（reproducibility）、可部署、可维护**变得容易；解决从 Jupyter 探索式研究过渡到生产环境的难题。

三大主特性：**① 编排 ML 管道 ② 把管道输出存储并版本化为 artifacts ③ 给 artifact 附加 metadata 提升可观测性**。

**Stack 概念（ZenML 的杀手锏）**：ZenML 不做成另一个 ML 平台，而是引入 **stack**，让你把 ZenML 接到不同的基础设施上：

| Stack 组件 | LLM Twin 用的 AWS 实现 |
|---|---|
| Orchestrator + 计算引擎 | **SageMaker**（也可以是 Vertex AI） |
| 远程存储 | **S3**（也可以是 GCS bucket） |
| 容器注册表 | **ECR**（也可以是 Docker Registry） |

> [!note] 反云厂商锁定
> **Python 代码里没有任何 S3 / ECR 的痕迹**——ZenML 把这些抽象掉了，所以可以轻松切到 GCP / Azure。
> 作者明确：**其他编排器都不提供 ZenML 的 stack 特性**。
> 本地版 ZenML server 作为 Python 包随 `poetry install` 装上（调试用）；第 11 章讲用云端 serverless 选项把管道部署到 AWS。

###### Orchestrator（p78）

**编排器定义**：自动化、调度、协调所有 ML 管道的系统——确保数据摄取、预处理、模型训练、部署等管道**按正确顺序执行并高效处理依赖**；优化资源利用、优雅处理失败、增强可扩展性。

**ZenML 的两个核心抽象**：

| 抽象 | 装饰器 | 说明 |
|---|---|---|
| **pipeline** | `@pipeline` | 高层对象，包含多个 step |
| **step** | `@step` | 单个执行单元（标准编排器模式：一个高层 pipeline 函数调用多个 step/task） |

```python
from zenml import pipeline
from steps.etl import crawl_links, get_or_create_user

@pipeline
def digital_data_etl(user_full_name: str, links: list[str]) -> None:
    user = get_or_create_user(user_full_name)
    crawl_links(user=user, links=links)
```

```python
from loguru import logger
from typing_extensions import Annotated
from zenml import get_step_context, step
from llm_engineering.application import utils
from llm_engineering.domain.documents import UserDocument

@step
def get_or_create_user(user_full_name: str) -> Annotated[UserDocument, "user"]:
    logger.info(f"Getting or creating user: {user_full_name}")
    first_name, last_name = utils.split_user_full_name(user_full_name)
    user = UserDocument.get_or_create(first_name=first_name, last_name=last_name)
    return user
```

**ZenML Dashboard 操作路径**（http://127.0.0.1:8237/）：左侧 **Pipelines** tab → 点 `digital_data_etl` → 看所有历史 run（成功/失败/运行中 + 使用的 stack，default stack 用于本地）→ 点某个 run 看 **steps、outputs、insights**（这个结构叫 **DAG**，详见第 11 章）→ 点某个 step 看**代码、配置、聚合日志**（不用切工具）。

> [!info] 建议复习原书图表：第 80-82 页 - 图 2.2 / 2.3 / 2.4 / 2.5
> 核心结论：ZenML dashboard 的价值在于**把 pipeline → run → step → artifact 四层逐级下钻**，并且在 step 层**直接聚合该 step 的日志**，避免在多工具间来回切换。

> [!warning] 两个重要的工程决策
> 1. **必须写模块化代码**：每个函数只做一件事，才能用 `@step` 装饰并用 `@pipeline` 粘合。**step 的粒度是一个会影响应用的设计选择**——部署到云时**每个 step 会作为独立单元跑在不同的机器上**。
> 2. **与 ZenML 解耦**：把所有 application 与 domain 逻辑封装进 `llm_engineering` Python 模块，`pipelines/` 与 `steps/` 只写 ZenML 逻辑（像用第三方包一样调用 `llm_engineering`）。这样**换编排器只需替换 ZenML 代码，业务逻辑一行不动**，也能把业务逻辑复用到 REST API 等其他场景。
> 3. **step 返回值必须可序列化**。ZenML 能序列化大多数可归约到基本类型的对象，但有例外——全书代码用 **UUID 作 ID，ZenML 原生不支持**，因此需要**扩展 ZenML 的 materializer** 支持 UUID（作者已向 ZenML 提 issue）。

##### Artifacts and metadata（p84）

**Artifact 定义**：ML 生命周期中产出的任何文件——数据集、训练好的模型、checkpoint、日志。**对复现实验与部署模型至关重要**。任何东西都能变成 artifact（**模型注册表只是 artifact 的一个特例**）。

**Artifact 的三个属性**：**版本化（versioned）、可共享（sharable）、带 metadata（能不下载就快速了解里面是什么）**。
例：把数据集包成 artifact，可在 metadata 里加**数据集大小、train-test 切分比例、标签类型与数量**等。

```python
# ... More imports
from zenml import ArtifactConfig, get_step_context, step

@step
def generate_intruction_dataset(
    prompts: Annotated[dict[DataCategory, list[GenerateDatasetSamples]], "prompts"],
) -> Annotated[
    InstructTrainTestSplit,
    ArtifactConfig(
        name="instruct_datasets",
        tags=["dataset", "instruct", "cleaned"],
    ),
]:
    datasets = ...  # Generate datasets
    step_context = get_step_context()
    step_context.add_output_metadata(
        output_name="instruct_datasets",
        metadata=_get_metadata_instruct_dataset(datasets),
    )
    return datasets

def _get_metadata_instruct_dataset(datasets: InstructTrainTestSplit) -> dict:
    instruct_dataset_categories = list(datasets.train.keys())
    train_num_samples = {
        category: instruct_dataset.num_samples
        for category, instruct_dataset in datasets.train.items()
    }
    test_num_samples = {category: instruct_dataset.num_samples for ...}
    return {
        "data_categories": instruct_dataset_categories,
        "test_split_size": datasets.test_split_size,
        "train_num_samples_per_category": train_num_samples,
        "test_num_samples_per_category": test_num_samples,
    }
```

```python
from zenml.client import Client
artifact = Client().get_artifact_version('8bba35c4-8ff9-4d8f-a...')
loaded_artifact = artifact.load()
```

> [!warning] 原文笔误标注
> 上面这段代码里函数名写作 **`generate_intruction_dataset`**（缺一个 `s`，正确应为 `generate_instruction_dataset`）——原书 p88 代码即为此拼写，照原样保留。

> [!info] 建议复习原书图表：第 86-88 页 - 图 2.7 / 2.8 / 2.9
> 核心结论：图 2.8 展示 `crawled_links` artifact 的 metadata 里有**按 domain 统计的爬取链接数 / 成功数**；图 2.9 展示 `instruct_datasets` artifact 的 metadata 里预计算了**数据类别、存储大小、train/test 每个 split 的样本数**。
> **实践要点：metadata 是手工附加的，你可以预计算并附任何对"跨业务、跨项目发现数据集"有用的信息。**

##### How to run and configure a ZenML pipeline（p89）

- 所有 ZenML 管道从 `tools/run.py` 调用，实现了一个简单 CLI 指定跑哪个管道：

```bash
python -m tools.run --run-etl --no-cache --etl-config-filename <config_maxime.yaml>
```

- 再用 Poe 封装成统一别名：

```bash
poetry poe run-digital-data-etl-maxime
poetry poe run-digital-data-etl-paul
```

**运行时注入配置**（不同人只换 ETL config 文件名）：

```python
config_path = root_dir / "configs" / etl_config_filename
assert config_path.exists(), f"Config file not found: {config_path}"
run_args_etl = {
    "config_path": config_path,
    "run_name": f"digital_data_etl_run_{dt.now().strftime('%Y_%m_%d_%H_%M_%S')}",
}
digital_data_etl.with_options()(**run_args_etl)
```

```yaml
# configs/digital_data_etl_maxime_labonne.yaml
parameters:
  user_full_name: Maxime Labonne # [First Name(s)] [Last Name]
  links:
    # Personal Blog
    - https://mlabonne.github.io/blog/posts/2024-07-29_Finetune...
    - https://mlabonne.github.io/blog/posts/2024-07-15_The_Ris...
    # Substack
    - https://maximelabonne.substack.com/p/uncensor-any-llm-wi...
```

> [!note] 为什么要配置外置
> **不改代码就能在运行时配置每条管道**；同时**所有管道的输入可被清晰跟踪 → 保证可复现性**。每个管道对应一个或多个 config（图 2.10，p93）。

**同类编排器对比**：Airflow、Prefect、Metaflow、Dagster；K8s 重度用户可选 **Argo Workflows** 或 **Kubeflow**（后者只能在 K8s 上跑）。作者认为 **ZenML 在易用性、功能、成本之间是最好的折中**，且只有它提供 stack 特性避免云锁定。

> [!warning] 原文笔误标注
> p93 原文写 "**Agro** Workflows"，应为 **Argo Workflows**。

##### Comet ML: experiment tracker（p93）

- 为什么需要：**训练 ML 模型完全是迭代与实验性的过程**——和传统软件开发不同，要**并行跑多组实验、按预定义指标比较、决定谁进生产**。
- 记录内容：训练/评估 loss、**梯度范数（gradient norm）**（图 2.11）、**训练超参数**（跨实验比较配置）、**开箱即用的系统指标（GPU / CPU / 内存利用率）**（图 2.12，用于搞清楚训练需要什么资源、瓶颈在哪）。
- **Comet 不需要本地搭建**：全书用其免费在线版；本书微调 LLM Twin 的实验已公开：https://www.comet.com/mlabonne/llm-twin-training/view/new/panels
- 同类：W&B、MLflow、Neptune（功能大体相同，Comet 靠**易用性与直观界面**差异化）。

> [!info] 建议复习原书图表：第 94-95 页 - 图 2.11 / 2.12
> 核心结论：图 2.11 说明实验跟踪器要能**同时对比多组实验的 loss 曲线与 grad norm**（grad norm 是诊断训练不稳定的关键指标）；图 2.12 说明**系统指标（GPU/CPU/内存）是判断"资源够不够、瓶颈在哪"的依据**，而不仅仅是看 loss。

##### Opik: prompt monitoring（p95）

> [!note] 为什么标准日志工具不够用
> **提示词是复杂且非结构化的链（chain），不能用标准日志工具来记录与监控。**
> 与 LLM 应用交互时，你会把**多个输入提示与生成的输出串成一条 trace**，其中**一个提示依赖前面的提示**。
> 因此**不能用纯文本日志**，而需要一种直观方式把这些 **trace 归组到专门的 dashboard** 里，便于调试与监控。

- 选型：**Opik**（Comet 出品的开源工具）——延续 Comet 的"简单易用"哲学，这在 LLM 领域相对稀缺。
- 同类对比：**Langfuse**（开源，https://langfuse.com）、**Galileo**（闭源，rungalileo.io）、**LangSmith**（闭源，https://www.langchain.com/langsmith）——作者认为它们**实现与上手更笨重**。
- Opik 除 serverless 选项外**提供完全自主可控的免费开源版**：https://github.com/comet-ml/opik

#### Databases for storing unstructured and vector data（p96）

- 本地已通过 Docker 集成：`poetry poe local-infrastructure-up` 会拉取并运行两个 DB 的本地镜像；部署时改用各自的 **serverless 选项**。

##### MongoDB: NoSQL database（p96）

- 定位：当今最流行、健壮、快速、功能丰富的 NoSQL 数据库之一；与 AWS / GCP / Azure / Databricks 等云生态集成良好。
- 写作时的客户：Novo Nordisk、Delivery Hero、Okta、Volvo。
- **在 LLM Twin 里的角色**：**存储从互联网采集的原始数据在"处理并推入向量库之前"的落脚点**。因为处理的是**非结构化文本**，NoSQL 的灵活性正合适。

##### Qdrant: vector database（p97）

- 定位：最流行、健壮、功能丰富的[[向量数据库]]之一（https://qdrant.tech/）。选型理由：MVP 规模用谁都行，但要挑**轻量且未来多年仍会在工业界使用**的。
- **角色**：存储**从 MongoDB 出来、已被处理和转换成 GenAI 可用形态**的数据。
- 客户：X（原 Twitter）、Disney、Microsoft、Discord、Johnson & Johnson。
- 写作时其他流行选项：**Milvus、Redis、Weaviate、Pinecone、Chroma、pgvector**（PostgreSQL 向量索引插件）。
- 选择理由：**Qdrant 在 RPS、延迟、索引时间之间是最佳折中**。
- 详细对比资源：Superlinked 的 Vector DB Comparison https://superlinked.com/vector-db-comparison（从许可证、发布年份到数据库特性、嵌入模型、支持的框架全都比）。

#### Preparing for AWS（p98）

- 选 AWS 的原因：**最流行的云** + 作者经验最多。现实里 GCP / Azure 提供类似服务，**总要在"开发时间（你最熟的）vs 功能 vs 成本"之间权衡**。
- MVP 选 AWS：需要的功能它都有且健壮——**S3**（对象存储）、**ECR**（容器注册表）、**SageMaker**（训练与推理算力）。

##### Setting up an AWS account, an access key, and the CLI（p99）

1. 创建 AWS 账号（UI 会变，直接看官方教程）：https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html
2. 登录 console：http://console.aws.amazon.com → **Sign in using root user email**
3. **创建带管理员权限的 IAM user**：https://docs.aws.amazon.com/streams/latest/dev/setting-up.html
4. 为该 IAM user 创建 access key：https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html
5. 安装 AWS CLI 并 `aws configure`

```ini
[default]
aws_access_key_id = *************
aws_secret_access_key = ************
region = eu-central-1
output = json
```

```bash
# .env 里需要填
AWS_REGION="eu-central-1" # Change it with your AWS region
AWS_ACCESS_KEY="<your_aws_access_key>"
AWS_SECRET_KEY="<your_aws_secret_key>"
```

> [!warning] 安全与成本（原文明确警告）
> - **生产账号应遵循最小权限原则（policy of least privilege）**；本书为简化测试账号，用了 `AdministratorAccess` 托管策略（图 2.13，p100）。
> - **access key 创建后无法再次查看**，必须安全保存；不要随意分享（拿到即可操作你的 AWS 资源）。
> - **除 AWS 外，全书其他云服务都走 freemium**。用个人 AWS 账号**你会为费用负责**；部分服务可能在 Free Tier 内，部分不在 → **必须定期查看账单控制台**。
> - **成本大头来自测试 SageMaker 的训练与推理**。按作者的实测，**按本书与仓库给的规格跑，AWS 费用在 $50 ~ $100 之间**。
> - 建议配账单告警：https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html

##### SageMaker: training and inference compute（p102）

**官方定义**：AWS SageMaker 是 AWS 的全托管机器学习服务，让开发者和数据科学家能够**大规模构建、训练、部署 ML 模型**；它**处理底层基础设施**，让用户专注于高效开发高质量模型。

**在 LLM Twin 里的用途**：① 在 **GPU 集群**上微调并运营训练管道；② 把自定义 LLM Twin 模型**部署为 REST API**，可被全球实时访问。

##### Why AWS SageMaker?（p102）

| 维度 | **Amazon Bedrock** | **AWS SageMaker** |
|---|---|---|
| 形态 | **Serverless**（无服务器/基础设施要管），预训练模型通过 **API 调用**直接访问 | 综合平台：构建、训练、部署全流程 |
| 可选模型 | 写作时**仅支持 Mistral、Flan、Llama 2、Llama 3**（选项相当有限） | 任意，可完全自定义 |
| 定制能力 | **受限**——只能用 Bedrock 提供的预训练模型与 API | **完全可定制** ML 流程，甚至可用于研究 |
| 目标用户 | ML expertise 有限的开发者 | 会编程、懂 ML、熟悉云平台的数据科学家 / ML 专家 |
| 计费 | **按 API 调用次数**，简单，易估算与控制 | **pay-as-you-go**：为计算资源、存储等服务付费 |
| 闲置成本 | 无 | **即使 endpoint 没被使用，部署的资源（如在线 EC2 实例）仍然计费** → 必须设计**自动伸缩/删除闲置资源**的机制 |
| 定位 | **开箱即用**的快速部署 | **多功能平台**，完全掌控 ML 逻辑 |

> [!note] 为什么本书选 SageMaker 而不是 Bedrock
> Bedrock 很适合**快速原型**，但这是一本 **LLM 工程书**，目标恰恰是**挖出 Bedrock 试图屏蔽掉的那些工程细节**。所以选 SageMaker —— **因为它的高度可定制性，能把部署一个模型所需的全部工程展示出来**。

> [!info] 定制化的三个层次（必背）
> 1. **Bedrock**：最省事，定制最少
> 2. **SageMaker**：在「完全掌控与定制」和「全托管屏蔽复杂度」之间**取得平衡**
> 3. **EKS**（AWS 自管 K8s）/ **ECS**（AWS 版 K8s）：**完全掌控**——直接访问虚拟机，自定义管道如何构建、交互、管理资源；**成本也显著更低**
>
> （原文称 ECS 为 "AWS's version of Kubernetes"，严格说 ECS 是 AWS 自有的容器编排服务、EKS 才是托管 K8s——此处按原书表述记录并标注。）

#### Summary（p105）

- 依次回顾：装对 Python 版本（pyenv）→ Poetry 建虚拟环境装依赖 → Poe the Poet 聚合命令 → MLOps 工具（模型注册表共享模型、实验跟踪器管理实验、编排器管理管道与 artifacts、metadata 管理文件与数据集）→ 数据库选型 → AWS 账号 / access key / CLI → SageMaker 及其选型理由。
- 下一章开始实现 LLM Twin：**数据收集 ETL**，从互联网抓取 posts / articles / repositories 存入数据仓。

#### References（p106）

| 主题 | 参考 |
|---|---|
| Poetry 依赖管理 | Acsany, P. (2024-02-19). Dependency Management With Python Poetry. https://realpython.com/dependency-management-python-poetry/ |
| Opik | Comet.ml. comet-ml/opik. https://github.com/comet-ml/opik |
| 实验跟踪 | Czakon, J. (2024-09-25). ML Experiment Tracking. https://neptune.ai/blog/ml-experiment-tracking |
| ML Artifacts | Hopsworks. ML Artifacts (ML Assets)? https://www.hopsworks.ai/dictionary/ml-artifacts |
| Poetry 文档 | https://python-poetry.org/docs |
| pyenv | Jones, L. (2024-03-21). Managing Multiple Python Versions With pyenv. https://realpython.com/intro-to-pyenv/ |
| 编排工具 | Kaewsanmua, K. (2024-01-03). Best ML Workflow and Pipeline Orchestration Tools. https://neptune.ai/blog/best-workflow-and-pipeline-orchestration-tools |
| NoSQL | MongoDB. What is NoSQL? https://www.mongodb.com/resources/basics/databases/nosql-explained |
| Poe the Poet | https://github.com/nat-n/poethepoet |
| 模型注册表 | Oladele, S. (2024-08-29). ML Model Registry: The Ultimate Guide. https://neptune.ai/blog/ml-model-registry |
| 向量库入门 | Schwaber-Cohen, R. What is a Vector Database & How Does it Work? https://www.pinecone.io/learn/vector-database/ |
| ZenML 文档 | https://docs.zenml.io/user-guide/starter-guide |
| 向量库对比 | https://superlinked.com/vector-db-comparison |

---

## 第二部分 数据工程与 RAG 特征管道（第 3-4 章）

### 第 3 章 Data Engineering（p108）

> [!abstract] 本章主线
> 从"玩具项目的静态数据集"转向**真实世界的自己采数据**。实现一个 **ETL 管道**：从 Medium / Substack / LinkedIn / GitHub 爬取 → 标准化 → 载入 **MongoDB 数据仓**。
> 三个代码块骨架：**ZenML pipeline/step → CrawlerDispatcher（dispatcher 层 + 四个爬虫）→ 自研轻量 ODM（NoSQLBaseDocument + 三个文档类）**。
> 关键设计哲学：**把一切采集数据归约到 3 个数据类别（article / repository(code) / post），而不是给每个数据源建一个新类别** —— 这是可扩展性之源。

> [!tip] 为什么不用静态数据集
> 真实世界的 ML 项目必须自己**收集并策展（curate）**数据。实现自己的数据管道，才能把端到端 ML 项目的脉络打通。
> 本书不是数据工程书，所以本章**只讲采集原始数据所必需的部分**；从第 4 章开始聚焦 LLM 与 GenAI。

#### Designing the LLM Twin's data collection pipeline（p109）

**ETL 三步**（映射到本项目）：

| 步骤 | 本项目实现 |
|---|---|
| **Extract** | 从 Medium、Substack、GitHub 等平台爬取原始数据 |
| **Transform** | **清洗 + 标准化（standardize）**成一致格式，适合存储与分析 |
| **Load** | 载入数据仓 / 数据库 → **MongoDB（NoSQL 充当数据仓）** |

**管道签名**：

- **输入**：一个 user（作者）+ 一个 links 列表
- **处理**：逐个爬每个 link → 标准化内容 → 以该作者为键存入 MongoDB
- **输出**：一批 raw documents 存在 NoSQL 数据仓里
- 术语约定：**user 与 author 可互换**（多数场景里 user 就是被抽取内容的作者）；但**数据仓里只有 user 这一个 collection**。

> [!info] 建议复习原书图表：第 111 页 - 图 3.1 LLM Twin's data collection ETL pipeline architecture
> 核心结论：**输入 = user + links → 按 domain 分派到专用 crawler → 统一清洗/归一化 → 写入 MongoDB 的对应 collection**；
> 关键是**所有 crawler 输出都走同一个接口**，因此下游完全不需要知道数据来自哪个平台。

##### 三类数据类别 + 四个爬虫（p112）

> [!note] 最重要的一条设计原则
> **所有采集到的文档都归约为三种：article（文章）、repository / code（仓库/代码）、post（帖子）。**
> 不关心数据来自哪儿，**只关心文档的格式**；大多数场景必须**按类别分别处理**。
> 每个类别**一个 domain entity = 一个类 = MongoDB 里的一个 collection**。
> **source URL 存在文档 metadata 里**，所以仍然知道来源，可以在 GenAI 用例里做引用。

| 爬虫 | 输出类别 | 工作方式 |
|---|---|---|
| **MediumCrawler** | article | **登录 Medium** → 爬文章 HTML → 提取/清洗/归一化文本 → 入库 |
| **CustomArticleCrawler** | article | **通用实现，不登录**，直接抓取某个 link 的全部 HTML；用于网上免费可见的文章（Substack、个人博客）。**作为兜底（safety net）**——当 link 的 domain 没匹配到任何专用爬虫时使用 |
| **GithubCrawler** | repository | **clone 仓库** → 解析文件树 → 清洗/归一化文件 → 入库 |
| **LinkedInCrawler** | post（多条） | **登录 LinkedIn** → 进入用户 feed → 爬最新帖子 → 逐帖提取 HTML、清洗、入库 |

> [!info] 建议复习原书图表：第 113 页 - 图 3.2 The relationship between the crawlers and the data categories
> 核心结论：**4 个 crawler → 3 个 data category**（Medium 与 Custom Article 都产出 article）。
> 这是"多对一"映射，**加新数据源时只需加一个 crawler 输出已有类别**。

**为什么按类别而不是按来源建模**（可扩展性论证）：

- 想加 X（推特）？**只需实现一个输出 post document 的新 crawler，其余代码一行不动**。
- 反之，如果把 **source 维度**引入类与文档结构，就**必须在所有下游层加代码**：每个新来源一个新 document class，还要改特征管道去支持它。

**数据规模现实检查**：

| 场景 | 需要的数据量 |
|---|---|
| 本书 PoC | **爬几百篇文档就够** |
| 真实产品 / 理想效果 | **LLM 是数据饥渴的**，需要**几千篇**而非几百篇 |

> [!tip] 迭代策略
> 很多项目里，**先做一版端到端但不那么精确的系统，之后再迭代**，是极好的策略。
> 用本章的架构，未来迭代时**可以轻松加更多数据源**来扩大数据集。

**ETL 与特征管道如何衔接**：

- 特征管道**从 MongoDB 数据仓摄取原始数据** → 进一步清洗 → 加工成特征 → 存入 **Qdrant 向量库**，供训练与推理管道访问（详见第 4 章）。
- **ETL 与特征管道完全独立，只通过 MongoDB 数据仓通信** → 二者可以**按不同调度各自独立读写**。

##### 为什么用 MongoDB 当数据仓？（p116）

> [!warning] 反直觉但合理
> **用事务型数据库（MongoDB）当数据仓并不常见**。本书这么做是因为：

| 理由 | 说明 |
|---|---|
| 数据量小 | 我们的场景数据量小，MongoDB 扛得住；即使要在 collection 上算统计，在**几百篇文档**的规模下也完全 OK |
| **数据性质** | 主要处理**从互联网爬来的非结构化文本** → **不强制 schema 的 NoSQL 让开发更快更简单** |
| 稳定性 / 易用性 | MongoDB 稳定、Python SDK 直观、Docker 镜像开箱即用、有 **cloud freemium 层**（非常适合 LLM Twin 这种 PoC） |

> [!note] 边界条件
> **当数据量到百万级文档以上时，应该用专门的数据仓（如 Snowflake 或 BigQuery）。**

#### Implementing the LLM Twin's data collection pipeline（p116）

##### ZenML pipeline and steps（p116）

```python
# pipelines/digital_data_etl.py
from zenml import pipeline
from steps.etl import crawl_links, get_or_create_user

@pipeline
def digital_data_etl(user_full_name: str, links: list[str]) -> str:
    user = get_or_create_user(user_full_name)
    last_step = crawl_links(user=user, links=links)
    return last_step.invocation_id
```

- 第一个 step 按 full name 查用户；然后**循环所有 links 逐个独立爬取**。

```python
# steps/etl — get_or_create_user
from loguru import logger
from typing_extensions import Annotated
from zenml import get_step_context, step
from llm_engineering.application import utils
from llm_engineering.domain.documents import UserDocument

@step
def get_or_create_user(user_full_name: str) -> Annotated[UserDocument, "user"]:
    logger.info(f"Getting or creating user: {user_full_name}")
    first_name, last_name = utils.split_user_full_name(user_full_name)
    user = UserDocument.get_or_create(first_name=first_name, last_name=last_name)
    step_context = get_step_context()
    step_context.add_output_metadata(output_name="user", metadata=_get_metadata(user_full_name, user))
    return user

def _get_metadata(user_full_name: str, user: UserDocument) -> dict:
    return {
        "query": {"user_full_name": user_full_name},
        "retrieved": {
            "user_id": str(user.id),
            "first_name": user.first_name,
            "last_name": user.last_name,
        },
    }
```

```python
# steps/etl — crawl_links
from urllib.parse import urlparse
from loguru import logger
from tqdm import tqdm
from typing_extensions import Annotated
from zenml import get_step_context, step
from llm_engineering.application.crawlers.dispatcher import CrawlerDispatcher
from llm_engineering.domain.documents import UserDocument

@step
def crawl_links(user: UserDocument, links: list[str]) -> Annotated[list[str], "crawled_links"]:
    dispatcher = CrawlerDispatcher.build().register_linkedin().register_medium().register_github()
    logger.info(f"Starting to crawl {len(links)} link(s).")
    metadata = {}
    successfull_crawls = 0
    for link in tqdm(links):
        successfull_crawl, crawled_domain = _crawl_link(dispatcher, link, user)
        successfull_crawls += successfull_crawl
        metadata = _add_to_metadata(metadata, crawled_domain, successfull_crawl)
    step_context = get_step_context()
    step_context.add_output_metadata(output_name="crawled_links", metadata=metadata)
    logger.info(f"Successfully crawled {successfull_crawls} / {len(links)} links.")
    return links

def _crawl_link(dispatcher: CrawlerDispatcher, link: str, user: UserDocument) -> tuple[bool, str]:
    crawler = dispatcher.get_crawler(link)
    crawler_domain = urlparse(link).netloc
    try:
        crawler.extract(link=link, user=user)
        return (True, crawler_domain)
    except Exception as e:
        logger.error(f"An error occurred while crawling: {e!s}")
        return (False, crawler_domain)

def _add_to_metadata(metadata: dict, domain: str, successfull_crawl: bool) -> dict:
    if domain not in metadata:
        metadata[domain] = {}
    metadata[domain]["successful"] = metadata.get(domain, {}).get("successful", 0) + successfull_crawl
    metadata[domain]["total"] = metadata.get(domain, {}).get("total", 0) + 1
    return metadata
```

> [!info] 建议复习原书图表：第 118 页 - 图 3.3 Example of a digital_data_etl pipeline run from ZenML's dashboard
> 核心结论：DAG 只有两个节点（`get_or_create_user` → `crawl_links`），每个节点的输出都是**带 metadata 的 artifact**；
> **单个链接失败不会中断整个管道**（`_crawl_link` 用 try/except 捕获并记 `(False, domain)`），最终 metadata 里能看清**每个 domain 的 成功数/总数**。

##### The dispatcher: How do you instantiate the right crawler?（p122）

**Dispatcher 定位**：**providers links 与 crawlers 之间的中间层**；知道每个 URL 该关联哪个 crawler（例如识别到 `https://medium.com` 就实例化 `MediumCrawler`）。

```python
# llm_engineering/application/crawlers/dispatcher.py
import re
from urllib.parse import urlparse
from loguru import logger
from .base import BaseCrawler
from .custom_article import CustomArticleCrawler
from .github import GithubCrawler
from .linkedin import LinkedInCrawler
from .medium import MediumCrawler

class CrawlerDispatcher:
    def __init__(self) -> None:
        self._crawlers = {}

    @classmethod
    def build(cls) -> "CrawlerDispatcher":
        dispatcher = cls()
        return dispatcher

    def register_medium(self) -> "CrawlerDispatcher":
        self.register("https://medium.com", MediumCrawler)
        return self
    def register_linkedin(self) -> "CrawlerDispatcher":
        self.register("https://linkedin.com", LinkedInCrawler)
        return self
    def register_github(self) -> "CrawlerDispatcher":
        self.register("https://github.com", GithubCrawler)
        return self

    def register(self, domain: str, crawler: type[BaseCrawler]) -> None:
        parsed_domain = urlparse(domain)
        domain = parsed_domain.netloc
        self._crawlers[r"https://(www\.)?{}/*".format(re.escape(domain))] = crawler

    def get_crawler(self, url: str) -> BaseCrawler:
        for pattern, crawler in self._crawlers.items():
            if re.match(pattern, url):
                return crawler()
        else:
            logger.warning(f"No crawler found for {url}. Defaulting to CustomArticleCrawler.")
            return CustomArticleCrawler()
```

> [!note] 两个设计模式（必背）
> 1. **Builder（建造者）创建型模式** —— `build()` 类方法 + 每个 `register_*()` 返回 `self`，于是可以链式调用：
>    `CrawlerDispatcher.build().register_linkedin().register_medium().register_github()`
>    参考：https://refactoring.guru/design-patterns/builder
> 2. **Polymorphism（多态）** —— 所有 crawler 实现同一个 `extract()` 签名，于是 `_crawl_link()` 里可以
>    `crawler = dispatcher.get_crawler(link); crawler.extract(link=link, user=user)`，
>    **完全不用关心具体实例化了哪个子类**。→ **面向抽象接口编程 = 核心可复用性 + 易扩展**。

> [!warning] 关键实现细节
> `register()` 里先把 domain **归一化**（`urlparse(domain).netloc`），再用 `re.escape(domain)` 拼成正则 `https://(www\.)?{domain}/*` 作为 registry 的 key。
> **这个归一化是必须的一步**——因为后续要用这个 key 作为 domain pattern 去匹配未来进来的链接。

> [!info] 建议复习原书图表：第 123 页 - 图 3.4 The relationship between the provided links, the CrawlerDispatcher, and the crawlers
> 核心结论：dispatcher 把 "URL → 爬虫" 的映射**集中在一处**，新增平台只需 `register()` 一个新 domain，**`crawl_links` step 与所有下游代码零改动**。

##### The crawlers（p126）

###### Base classes（p127）

```python
# llm_engineering/application/crawlers/base.py
from abc import ABC, abstractmethod

class BaseCrawler(ABC):
    model: type[NoSQLBaseDocument]

    @abstractmethod
    def extract(self, link: str, **kwargs) -> None: ...
```

- `model` 是**类级别属性**，代表"用于把抽取数据存进 MongoDB 的**数据类别 document 类型**"——这样**每个子类可以定制不同的数据类别，同时在类级别保留同样的属性名**。

**BaseSeleniumCrawler**（Selenium = 浏览器自动化工具，可编程地操作网页，如登录 LinkedIn、浏览 profile）：

> [!warning] 前提
> Selenium 系爬虫要能跑，**本机必须装 Chrome（或 Brave 等 Chromium 系浏览器）**。

```python
import time
from tempfile import mkdtemp
import chromedriver_autoinstaller
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from llm_engineering.domain.documents import NoSQLBaseDocument

# 检查当前 chromedriver 是否存在，不存在就自动下载，并加入 path
chromedriver_autoinstaller.install()

class BaseSeleniumCrawler(BaseCrawler, ABC):
    def __init__(self, scroll_limit: int = 5) -> None:
        options = webdriver.ChromeOptions()
        options.add_argument("--no-sandbox")
        options.add_argument("--headless=new")
        options.add_argument("--disable-dev-shm-usage")
        options.add_argument("--log-level=3")
        options.add_argument("--disable-popup-blocking")
        options.add_argument("--disable-notifications")
        options.add_argument("--disable-extensions")
        options.add_argument("--disable-background-networking")
        options.add_argument("--ignore-certificate-errors")
        options.add_argument(f"--user-data-dir={mkdtemp()}")
        options.add_argument(f"--data-path={mkdtemp()}")
        options.add_argument(f"--disk-cache-dir={mkdtemp()}")
        options.add_argument("--remote-debugging-port=9226")
        self.set_extra_driver_options(options)
        self.scroll_limit = scroll_limit
        self.driver = webdriver.Chrome(options=options)

    def set_extra_driver_options(self, options: Options) -> None:
        pass

    def login(self) -> None:
        pass

    def scroll_page(self) -> None:
        """Scroll through the LinkedIn page based on the scroll limit."""
        current_scroll = 0
        last_height = self.driver.execute_script("return document.body.scrollHeight")
        while True:
            self.driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")
            time.sleep(5)
            new_height = self.driver.execute_script("return document.body.scrollHeight")
            if new_height == last_height or (self.scroll_limit and current_scroll >= self.scroll_limit):
                break
            last_height = new_height
            current_scroll += 1
```

| 要点 | 说明 |
|---|---|
| `chromedriver_autoinstaller.install()` | **自动下载并加入 PATH 与你本机 Chrome 版本匹配的 ChromeDriver** —— 避免版本不兼容 |
| headless 选项集 | 关掉 GPU 渲染、扩展、通知、弹窗、后台网络等，避免干扰自动化浏览；**这是 headless 爬取的标准配置** |
| `set_extra_driver_options()` / `login()` | **占位方法，供子类 override** —— 保证模块化（**每个平台的登录页 HTML 结构都不同**） |
| `scroll_page()` | 滚到页面底部 → 等 5 秒 → 再取高度；**高度不再变化 或 达到 `scroll_limit`（默认 5）就停**。对"边滚边加载"的 feed 是必需的 |

> [!note] 何时用 Selenium、何时不用
> - **必须用**：Medium / LinkedIn —— 需要**先登录**，且要**滚动文章/feed 才能加载完整 HTML**。
> - **不需要**：能直接加载整页、或不需要登录的站点 —— 用比 Selenium 更直接的方法取 HTML 即可。

###### GitHubCrawler class（p132）

- 特点：**不需要浏览器登录**，直接用 **Git 的 clone**；因此**不用任何 Selenium 功能**。

```python
class GithubCrawler(BaseCrawler):
    model = RepositoryDocument

    def __init__(self, ignore=(".git", ".toml", ".lock", ".png")):
        super().__init__()
        self._ignore = ignore

    def extract(self, link: str, **kwargs) -> None:
        old_model = self.model.find(link=link)          # 1. 去重检查
        if old_model is not None:
            logger.info(f"Repository already exists in the database: {link}")
            return

        logger.info(f"Starting scrapping GitHub repository: {link}")
        repo_name = link.rstrip("/").split("/")[-1]
        local_temp = tempfile.mkdtemp()                 # 2. 临时目录
        try:
            os.chdir(local_temp)
            subprocess.run(["git", "clone", link])      # 3. 子进程 clone
            repo_path = os.path.join(local_temp, os.listdir(local_temp)[0])
            tree = {}                                   # 4. 走文件树
            for root, _, files in os.walk(repo_path):
                dir = root.replace(repo_path, "").lstrip("/")
                if dir.startswith(self._ignore):
                    continue
                for file in files:
                    if file.endswith(self._ignore):
                        continue
                    file_path = os.path.join(dir, file)
                    with open(os.path.join(root, file), "r", errors="ignore") as f:
                        tree[file_path] = f.read().replace(" ", "")
            user = kwargs["user"]
            instance = self.model(
                content=tree, name=repo_name, link=link, platform="github",
                author_id=user.id, author_full_name=user.full_name,
            )
            instance.save()
        except Exception:
            raise
        finally:
            shutil.rmtree(local_temp)                   # 5. 清理临时目录
        logger.info(f"Finished scrapping GitHub repository: {link}")
```

| 设计点 | 说明 |
|---|---|
| 忽略模式 | 默认 `(".git", ".toml", ".lock", ".png")` —— 排除仓库里的标准无关文件与目录 |
| 去重 | 先 `self.model.find(link=link)`，已存在就直接 return，防止重复入库 |
| 临时目录 | `tempfile.mkdtemp()` + **`finally: shutil.rmtree(local_temp)`** —— 保证 clone 下来的仓库从本地磁盘清理掉（**成功或异常都清理**） |
| 多进程 | 用 `subprocess.run(["git", "clone", link])` **在另一个进程里执行 git** |
| 内容聚合 | `tree[file_path] = 文件内容`（**去掉所有空格**），以文件路径为 key |

> [!warning] 注意 `tree[file_path] = f.read().replace(" ", "")`
> 原书代码把文件内容里的**所有空格都删除了**（`.replace(" ", "")`）。这会破坏代码缩进与可读性——作为复习笔记如实记录，实现时若追求保真应去掉该 replace。

###### CustomArticleCrawler class（p135）

- 用 **LangChain 社区包**的两个类：`AsyncHtmlLoader`（读整个 HTML）+ `Html2TextTransformer`（从 HTML 提取文本）。

```python
from urllib.parse import urlparse
from langchain_community.document_loaders import AsyncHtmlLoader
from langchain_community.document_transformers.html2text import Html2TextTransformer
from loguru import logger
from llm_engineering.domain.documents import ArticleDocument
from .base import BaseCrawler

class CustomArticleCrawler(BaseCrawler):
    model = ArticleDocument

    def extract(self, link: str, **kwargs) -> None:
        old_model = self.model.find(link=link)
        if old_model is not None:
            logger.info(f"Article already exists in the database: {link}")
            return

        logger.info(f"Starting scrapping article: {link}")
        loader = AsyncHtmlLoader([link])
        docs = loader.load()
        html2text = Html2TextTransformer()
        docs_transformed = html2text.transform_documents(docs)
        doc_transformed = docs_transformed[0]     # 只关心第一个 document

        content = {
            "Title": doc_transformed.metadata.get("title"),
            "Subtitle": doc_transformed.metadata.get("description"),
            "Content": doc_transformed.page_content,
            "language": doc_transformed.metadata.get("language"),
        }
        parsed_url = urlparse(link)
        platform = parsed_url.netloc
        user = kwargs["user"]
        instance = self.model(
            content=content, link=link, platform=platform,
            author_id=user.id, author_full_name=user.full_name,
        )
        instance.save()
        logger.info(f"Finished scrapping custom article: {link}")
```

> [!warning] 作者对 LangChain 的明确评价（必背）
> 因为**把全部逻辑委托给这两个类，我们无法控制内容是怎么被抽取和解析的**，所以才把这个类**当作兜底系统（fallback）**用于没有定制实现的 domain。
> 这两个类遵循 **LangChain 范式**：提供**高级功能、多数场景下工作得还行、实现快，但难以定制**。
> **这正是许多开发者在生产用例中避免使用 LangChain 的原因之一。**

###### MediumCrawler class（p138）

```python
from bs4 import BeautifulSoup
from loguru import logger
from llm_engineering.domain.documents import ArticleDocument
from .base import BaseSeleniumCrawler

class MediumCrawler(BaseSeleniumCrawler):
    model = ArticleDocument

    def set_extra_driver_options(self, options) -> None:
        options.add_argument(r"--profile-directory=Profile 2")

    def extract(self, link: str, **kwargs) -> None:
        old_model = self.model.find(link=link)
        if old_model is not None:
            logger.info(f"Article already exists in the database: {link}")
            return

        logger.info(f"Starting scrapping Medium article: {link}")
        self.driver.get(link)
        self.scroll_page()

        soup = BeautifulSoup(self.driver.page_source, "html.parser")
        title = soup.find_all("h1", class_="pw-post-title")
        subtitle = soup.find_all("h2", class_="pw-subtitle-paragraph")
        data = {
            "Title": title[0].string if title else None,
            "Subtitle": subtitle[0].string if subtitle else None,
            "Content": soup.get_text(),
        }
        self.driver.close()          # 释放资源
        user = kwargs["user"]
        instance = self.model(
            platform="medium", content=data, link=link,
            author_id=user.id, author_full_name=user.full_name,
        )
        instance.save()
        logger.info(f"Successfully scraped and saved article: {link}")
```

- **技术组合**：Selenium 拿 `page_source`（**因为要先登录 + 滚动加载完整 HTML**）+ **BeautifulSoup 解析 HTML/XML** 提取 title / subtitle / 正文。
- HTML 选择器：`h1.pw-post-title`（标题）、`h2.pw-subtitle-paragraph`（副标题）、`soup.get_text()`（正文）。

> [!tip] LinkedIn crawler
> 与 Medium 同模式：Selenium **登录 → 访问用户最新帖子 feed → 滚动加载下一页直到 limit → 逐帖抽取**。
> 完整实现：https://github.com/PacktPublishing/LLM-Engineers-Handbook/blob/main/llm_engineering/application/crawlers/linkedin.py

**更高层的现成工具**（随 LLM 兴起而出现）：

| 工具 | 说明 |
|---|---|
| **Scrapy** https://github.com/scrapy/scrapy | 爬取网站并从页面抽取结构化数据 |
| **Crawl4AI** https://github.com/unclecode/crawl4ai | **专门为 LLM / AI 应用爬取数据**而高度定制 |

**三种爬虫范式总结**：

| 范式 | 代表 | 适用场景 |
|---|---|---|
| **子进程调 CLI** | `GithubCrawler`（`git clone`） | 无需登录、有命令行工具可用 |
| **现成库取 HTML** | `CustomArticleCrawler`（LangChain `AsyncHtmlLoader` + `Html2TextTransformer`） | 页面可直接加载，兜底方案，实现快 |
| **Selenium 操控浏览器** | `MediumCrawler` / `LinkedInCrawler` | 必须登录、必须滚动才能加载完整 HTML 的复杂场景 |

##### The NoSQL data warehouse documents（p141）

**为什么用类而不是字典**（最佳实践）：

- 把数据项**包成类**，可以**保证每个属性符合预期**；而访问 Python 字典的值时，**永远不能确定它存在、也不能确定类型正确** → 类的写法**减少运行时错误**。
- 借助 **Pydantic**，得到**开箱即用的类型校验**，保证数据集一致性。

三个文档类：**`ArticleDocument`、`PostDocument`、`RepositoryDocument`**。
它们**不是**简单的 dataclass 或 Pydantic model——**支持对 MongoDB 数据仓的读写操作**。

###### The ORM and ODM software patterns（p142）

| 模式 | 定义 | 面向 |
|---|---|---|
| **ORM**（Object-Relational Mapping） | 用**面向对象范式**查询和操纵数据库数据；不用写 SQL 或 API 特定查询，**把复杂度封装进一个 ORM 类**，它知道怎么处理所有数据库操作（最常见是 **CRUD**） | **SQL 数据库**（PostgreSQL / MySQL），以**表 + 行**为中心 |
| **ODM**（Object-Document Mapping） | 与 ORM 极其相似，但面向 **NoSQL 数据库（如 MongoDB）**与**非结构化 collection**；数据结构以 **collection** 为中心，存 **JSON-like 文档**而不是表中的行 | **NoSQL**，映射到 JSON-like 文档 |

- ORM 的价值：**不必手工处理数据库操作，减少样板代码**。现代 Python 应用几乎都用 ORM，**Python 后端组件里很少见到裸 SQL 查询**。
- 流行选择：**SQLAlchemy**（最流行）、**SQLModel**（SQLAlchemy 的封装，与 FastAPI 集成更容易）。

```python
from sqlalchemy import Column, Integer, String, create_engine
from sqlalchemy.orm import declarative_base, sessionmaker

Base = declarative_base()

# 定义一个映射到 users 表的类
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    name = Column(String)

engine = create_engine("sqlite:///:memory:")
Base.metadata.create_all(engine)
Session = sessionmaker(bind=engine)
session = Session()

new_user = User(name="Alice")
session.add(new_user)
session.commit()

user = session.query(User).first()
if user:
    print(f"User ID: {user.id}")
    print(f"User name: {user.name}")
```

> [!note] 为什么要自己实现 ODM
> Python 生态里已有 MongoDB 的 ODM 实现 **mongoengine**（GitHub 上有，跟我们的模式类似但更全面）。
> 本书**自己实现**是为了**练习编写模块化、泛型且遵循最佳 OOP 原则的代码**——这对写生产级代码至关重要。

###### Implementing the ODM class（p145）

```python
# llm_engineering/domain/base/nosql.py
import uuid
from abc import ABC
from typing import Generic, Type, TypeVar
from loguru import logger
from pydantic import UUID4, BaseModel, Field
from pymongo import errors
from llm_engineering.domain.exceptions import ImproperlyConfigured
from llm_engineering.infrastructure.db.mongo import connection
from llm_engineering.settings import settings

_database = connection.get_database(settings.DATABASE_NAME)   # 默认库名 twin

T = TypeVar("T", bound="NoSQLBaseDocument")

class NoSQLBaseDocument(BaseModel, Generic[T], ABC):
    id: UUID4 = Field(default_factory=uuid.uuid4)

    def __eq__(self, value: object) -> bool:
        if not isinstance(value, self.__class__):
            return False
        return self.id == value.id

    def __hash__(self) -> int:
        return hash(self.id)

    @classmethod
    def from_mongo(cls: Type[T], data: dict) -> T:
        if not data:
            raise ValueError("Data is empty.")
        id = data.pop("_id")
        return cls(**dict(data, id=id))

    def to_mongo(self: T, **kwargs) -> dict:
        exclude_unset = kwargs.pop("exclude_unset", False)
        by_alias = kwargs.pop("by_alias", True)
        parsed = self.model_dump(exclude_unset=exclude_unset, by_alias=by_alias)
        if "_id" not in parsed and "id" in parsed:
            parsed["_id"] = str(parsed.pop("id"))
        for key, value in parsed.items():
            if isinstance(value, uuid.UUID):
                parsed[key] = str(value)
        return parsed

    def save(self: T, **kwargs) -> T | None:
        collection = _database[self.get_collection_name()]
        try:
            collection.insert_one(self.to_mongo(**kwargs))
            return self
        except errors.WriteError:
            logger.exception("Failed to insert document.")
            return None

    @classmethod
    def get_or_create(cls: Type[T], **filter_options) -> T:
        collection = _database[cls.get_collection_name()]
        try:
            instance = collection.find_one(filter_options)
            if instance:
                return cls.from_mongo(instance)
            new_instance = cls(**filter_options)
            new_instance = new_instance.save()
            return new_instance
        except errors.OperationFailure:
            logger.exception(f"Failed to retrieve document with filter options: {filter_options}")
            raise

    @classmethod
    def bulk_insert(cls: Type[T], documents: list[T], **kwargs) -> bool:
        collection = _database[cls.get_collection_name()]
        try:
            collection.insert_many([doc.to_mongo(**kwargs) for doc in documents])
            return True
        except (errors.WriteError, errors.BulkWriteError):
            logger.error(f"Failed to insert documents of type {cls.__name__}")
            return False

    @classmethod
    def find(cls: Type[T], **filter_options) -> T | None:
        collection = _database[cls.get_collection_name()]
        try:
            instance = collection.find_one(filter_options)
            if instance:
                return cls.from_mongo(instance)
            return None
        except errors.OperationFailure:
            logger.error("Failed to retrieve document.")
            return None

    @classmethod
    def bulk_find(cls: Type[T], **filter_options) -> list[T]:
        collection = _database[cls.get_collection_name()]
        try:
            instances = collection.find(filter_options)
            return [document for instance in instances if (document := cls.from_mongo(instance))]
        except errors.OperationFailure:
            logger.error("Failed to retrieve document.")
            return []

    @classmethod
    def get_collection_name(cls: Type[T]) -> str:
        if not hasattr(cls, "Settings") or not hasattr(cls.Settings, "name"):
            raise ImproperlyConfigured(
                "Document should define an Settings configuration class with the name of the collection."
            )
        return cls.Settings.name
```

> [!note] 关键机制速记
> | 机制 | 要点 |
> |---|---|
> | **泛型** `T = TypeVar("T", bound="NoSQLBaseDocument")` + `Generic[T]` | 继承后所有 `T` 在分析函数签名时被替换成具体子类类型（如 `ArticleDocument`），**类型提示自动跟随子类** |
> | **id 用 UUID4** | `Field(default_factory=uuid.uuid4)`；并实现 `__eq__` / `__hash__` 使实例**可比较、可作为 set 元素或 dict key** |
> | **`from_mongo()`** | 把 Mongo 返回的 dict 变实例：**`data.pop("_id")` 后当 `id` 传进去** |
> | **`to_mongo()`** | 反向：`model_dump(exclude_unset, by_alias=True)`，把 `id` 改名成 `_id`，并把所有 `uuid.UUID` 值转成 `str` |
> | **`get_collection_name()`** | 要求子类有**嵌套 `Settings` 类且带 `name` 属性**；否则抛 `ImproperlyConfigured` |

###### Data categories and user document classes（p151）

```python
# llm_engineering/domain/types.py
from enum import StrEnum

class DataCategory(StrEnum):
    PROMPT = "prompt"
    QUERIES = "queries"
    INSTRUCT_DATASET_SAMPLES = "instruct_dataset_samples"
    INSTRUCT_DATASET = "instruct_dataset"
    PREFERENCE_DATASET_SAMPLES = "preference_dataset_samples"
    PREFERENCE_DATASET = "preference_dataset"
    POSTS = "posts"
    ARTICLES = "articles"
    REPOSITORIES = "repositories"
```

```python
# llm_engineering/domain/documents.py
from abc import ABC
from typing import Optional
from pydantic import UUID4, Field
from .base import NoSQLBaseDocument
from .types import DataCategory

class Document(NoSQLBaseDocument, ABC):
    content: dict
    platform: str
    author_id: UUID4 = Field(alias="author_id")
    author_full_name: str = Field(alias="author_full_name")

class RepositoryDocument(Document):
    name: str
    link: str
    class Settings:
        name = DataCategory.REPOSITORIES

class PostDocument(Document):
    image: Optional[str] = None
    link: str | None = None
    class Settings:
        name = DataCategory.POSTS

class ArticleDocument(Document):
    link: str
    class Settings:
        name = DataCategory.ARTICLES

class UserDocument(NoSQLBaseDocument):
    first_name: str
    last_name: str
    class Settings:
        name = "users"

    @property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"
```

> [!note] 层次关系
> `NoSQLBaseDocument`（ODM 基类，含全部 CRUD）→ **`Document`**（抽象中间层，加 `content` / `platform` / `author_id` / `author_full_name` 公共字段）→ 三个具体类别类。
> `UserDocument` **直接继承 `NoSQLBaseDocument`**（不属于三类数据），collection 名 `"users"`，用 `@property` 提供 `full_name`。
> 收益：**具体类只需关心自己的字段与特有功能，全部 CRUD 委托给父类**；Pydantic 保证类型校验（如 `ArticleDocument.link` 传 `None` 或非 str 会直接报错）。

#### Gathering raw data into the data warehouse（p154）

- ZenML 编排 → 管道可以**手动运行、定时调度、或由特定事件触发**（后两种见第 11 章）。

```bash
poetry poe run-digital-data-etl-maxime    # 采 Maxime 的数据
poetry poe run-digital-data-etl-paul      # 采 Paul 的数据
poetry poe run-digital-data-etl           # 采所有支持的作者
```

```bash
# 底层实际调用
poetry run python -m tools.run --run-etl --no-cache --etl-config-filename <paul_config.yaml>
```

**Paul 的配置示例**（configs 目录）：

```yaml
parameters:
  user_full_name: Paul Iusztin # [First Name(s)] [Last Name]
  links:
    # Medium
    - https://medium.com/decodingml/an-end-to-end-framework-fo...
    - https://medium.com/decodingml/a-real-time-retrieval-syst...
    - https://medium.com/decodingml/sota-python-streaming-pipe...
    … # More Medium links
    # Substack
    - https://decodingml.substack.com/p/real-time-feature-pipe...
    - https://decodingml.substack.com/p/building-ml-systems-th...
    - https://decodingml.substack.com/p/reduce-your-pytorchs-c...
    … # More Substack links
```

**用 ODM 查询数据仓**（两行代码）：

```python
from llm_engineering.domain.documents import ArticleDocument, UserDocument

user = UserDocument.get_or_create(first_name="Paul", last_name="Iusztin")
articles = ArticleDocument.bulk_find(author_id=str(user.id))
print(f"User ID: {user.id}")
print(f"User name: {user.first_name} {user.last_name}")
print(f"Number of articles: {len(articles)}")
print("First article link:", articles[0].link)
```

输出：

```
User ID: 900fec95-d621-4315-84c6-52e5229e0b96
User name: Paul Iusztin
Number of articles: 50
First article link: https://medium.com/decodingml/an-end-to-end
```

```python
from zenml.client import Client
artifact = Client().get_artifact_version('8349ce09-0693-4e28-8...')
loaded_artifact = artifact.load()
```

> [!info] 建议复习原书图表：第 155-156 页 - 图 3.5 / 图 3.6
> 核心结论：图 3.5 的 `user` artifact 记录了**查询用的 `user_full_name` 与从 MongoDB 检索到的 user**；图 3.6 的 `crawled_links` artifact 列出了**每个 domain 的爬取链接总数与成功数**。
> **artifact 的价值：追踪每次管道运行的结果与 metadata，让监控与调试每次运行变得极其容易。**

**本地查看 MongoDB**（用 IDE 插件或 NoSQL 可视化工具）：

```
mongodb://llm_engineering:llm_engineering@127.0.0.1:27017
```

（云端 MongoDB cluster 需换 URI，见第 11 章。VSCode 插件：https://www.mongodb.com/products/tools/vs-code）

##### Troubleshooting（p159）

**Selenium 问题**：

- 众所周知 Selenium 会因**浏览器驱动（如 ChromeDriver）**出问题。
- 解法：去 `configs/` 目录找到所有 `digital_data_etl_*` 开头的 YAML，**把所有 Medium 相关 URL 注释掉**。
- **Substack 或个人博客 URL 可以保留**——它们走 `CustomArticleCrawler`，**不依赖 Selenium**。

**兜底：导入备份数据**：

```bash
poetry poe run-import-data-warehouse-from-json
```

- 数据来自仓库里的 `data/data_warehouse_raw_data` 目录；导入后可**跳过 ETL 代码直接进入微调与推理部分**。
- **校验标准：导入成功后 MongoDB 里应有 88 篇 articles 和 3 个 users。**

#### Summary（p161）

- 不为 LLM Twin 用例依赖静态数据集，而是**自己采集定制数据以模拟真实场景**。
- 依次：① 设计 ETL 架构 → ② ZenML 编排 → ③ 三种爬取实现（**子进程 CLI / LangChain 工具函数 / Selenium 编程操纵浏览器**）→ ④ 自建 ODM 类与文档类层次（articles / posts / repositories）→ ⑤ 用不同 YAML 配置运行 ZenML 管道并在 dashboard 看结果 → ⑥ 用 ODM 类与 MongoDB 数据仓交互。
- 下一章：**[[RAG]] 特征管道**——分块与嵌入文档、灌入向量库、应用 **pre-retrieval 优化**提升性能；并用 **Pulumi** 以代码方式搭建基础设施，最后把 RAG 摄取管道部署到 AWS。

#### References（p162）

| 主题 | 参考 |
|---|---|
| BeautifulSoup | Breuss, M. (2023-07-26). Beautiful Soup: Build a Web Scraper With Python. https://realpython.com/beautiful-soup-web-scraper-python/ |
| Selenium | David, D. (2024-07-08). Guide to Web Scraping with Selenium in 2024. Bright Data. https://brightdata.com/blog/how-tos/using-selenium-for-web-scraping |
| Python 泛型/静态类型 | Hjelle, G. A. (2023-10-21). Python 3.12 Preview: Static Typing Improvements. https://realpython.com/python312-typing/ |
| SQLAlchemy ORM | https://docs.sqlalchemy.org/en/20/orm/quickstart.html |
| Python + MongoDB | Ramos, L. P. (2023-08-04). Python and MongoDB: Connecting to NoSQL Databases. https://realpython.com/introduction-to-mongodb-and-python/ |
| Builder 模式 | Refactoring.Guru. (2024-01-01). Builder. https://refactoring.guru/design-patterns/builder |
| ETL | What is ETL? A complete guide. Qlik. https://www.qlik.com/us/etl |

---

### 第 4 章 RAG Feature Pipeline（p164）

> [!abstract] 本章主线
> 理论 → 架构 → 实现三部曲。
> **理论**：[[RAG]] 三件套（**ingestion / retrieval / generation**）、[[嵌入]]（embedding）、[[向量数据库]]（ANN 索引、HNSW/PQ/LSH/随机投影）、**高级 RAG 三段优化（pre-retrieval / retrieval / post-retrieval）**。
> **架构**：LLM Twin 的 RAG 特征管道用**批式（batch）**设计（而非流式），逻辑特征平台 = **Qdrant 向量库（在线）+ ZenML artifacts（离线）**，数据存**两份快照**（清洗后 / 分块嵌入后）。
> **实现**：ZenML 管道 → Pydantic 领域实体（3 状态 × 3 类别 = 9 个类）→ 自研 **OVM**（Object-Vector Mapping）→ **Dispatcher + Factory + Strategy** 三件套（abstract factory + strategy + singleton）。

> [!note] RAG 的定位（一句话）
> **RAG 的核心职责是把自定义数据注入 LLM**，让它执行给定动作（总结、改写、抽取）。
> 你常想在**模型没训练过的数据**（私有数据或新数据）上使用 LLM，而**微调 LLM 极其昂贵**，所以 **RAG 是一种绕过"持续微调才能访问新数据"的诱人策略**。

#### Understanding RAG（p164）

**RAG 三个词分别是什么**（必背）：

| 词 | 含义 |
|---|---|
| **Retrieval** | 检索相关数据 |
| **Augmented** | 把这些数据作为上下文**加入提示词** |
| **Generation** | 用"富化后的提示词 + LLM"生成答案 |

- 任何 LLM 只能理解它训练时使用的数据，即 **parameterized knowledge（参数化知识）**。
- 例子（2024 年夏）：OpenAI 最强模型 **GPT-4o 训练数据截止 2023 年 10 月** → 能完美回答 2020 疫情（在参数化知识内），但**不知道 2024 欧洲杯结果**，甚至可能**自信地幻觉**出错误答案。
- **RAG 克服了 LLM 的这两个局限**：① 提供对**外部/最新数据**的访问；② **防止幻觉**，提升准确性与可靠性。

##### Why use RAG?（p165）

直觉：**用 RAG 时，我们把回答用户问题所需的信息注入提示词，再把富化后的提示词交给 LLM 出最终答案。**

**RAG 解决的两个根本问题**：

###### Hallucinations（p166）

- 不带 RAG 的聊天机器人被问到没训练过的东西时，**很可能就一个不真实的事情给出自信的答案**；即使不是每次都幻觉，也**引发对其答案可信度的担忧**。
- 于是必须问自己：**"什么时候我们能信任 LLM 的答案？"** 以及 **"怎么评估答案是否正确？"**

> [!note] RAG 抑制幻觉的机制
> 引入 RAG 后，我们**强制 LLM 只基于被注入的上下文来回答**。
> **LLM 充当推理引擎（reasoning engine），而通过 RAG 加进去的额外信息充当答案的 single source of truth。**
> 这样我们就能快速评估 LLM 的答案是否基于外部数据。

###### Old information（p167）

任何 LLM 只在世界知识总集的一个子集上训练/微调，原因有三：

| 原因 | 说明 |
|---|---|
| **Private data** | 你不能在**你不拥有、或无权使用**的数据上训练模型 |
| **New data** | 新数据每秒都在产生 → 你得**不停地训练**才能跟上 |
| **Costs** | 训练/微调 LLM **极其昂贵** → **按小时或按天做根本不可行** |

> [!note] RAG 的解法
> **你不再需要不断在新数据（甚至私有数据）上微调 LLM**——直接把回答用户问题所需的数据注入喂给 LLM 的提示词就够了。

> [!question] 自测
> RAG 与"持续微调"相比，在什么场景下仍然不够？（提示：需要**改变模型的风格/行为/格式**时，RAG 无能为力，必须微调——这正是第 5、6 章的动机。）

##### The vanilla RAG framework（p168）

**RAG 系统的三个相互独立的模块**（术语约定：**vanilla 与 naive 可互换使用**）：

| 模块 | 职责 |
|---|---|
| **Ingestion pipeline** | 批式或流式管道，用于**填充向量库** |
| **Retrieval pipeline** | 查询向量库，检索**与用户输入相关的条目** |
| **Generation pipeline** | 用检索到的数据**富化提示词**，并用一个 LLM 生成答案 |

**端到端流程（6 步）**：

1. **后端侧**：ingestion 管道按计划或持续运行，用外部数据填充向量库。
2. **客户端侧**：用户提问。
3. 问题传给 retrieval 模块 → **预处理用户输入** → 查询向量库。
4. Generation 管道用**提示模板 + 用户输入 + 检索到的上下文**构造提示词。
5. 提示词交给 LLM 生成答案。
6. 答案呈现给用户。

> [!info] 建议复习原书图表：第 170 页 - 图 4.1 Vanilla RAG architecture
> 核心结论：三个模块**彼此独立、各自是一等公民**，通过"向量库"这一共享存储解耦；
> **ingestion 在后端离线跑，retrieval+generation 在请求时在线跑**——这是 RAG 系统最基本的切分。

> [!tip] 什么时候需要 RAG
> **当你需要访问任何类型的外部信息时**。例如：金融助手需要最新新闻/报告/价格；旅行推荐器要检索并解析景点、餐厅、活动列表。
> **训练时 LLM 拿不到你的特定数据**，所以在 GenAI 项目里你经常必须实现 RAG 策略。

###### Ingestion pipeline（p170）

**输入**：从各种数据源（数据仓、数据湖、网页等）抽取原始文档 → **清洗 → 分块（chunk）→ 嵌入 → 载入向量库**。

| 子模块 | 说明 |
|---|---|
| **Data extraction** | 从 DB、API、网页等收集所有必要数据。**高度依赖你的数据**：简单到查询数据仓，复杂到爬取维基百科 |
| **Cleaning layer** | **标准化 + 移除不想要的字符**。例如移除**非 ASCII 字符**、**粗体/斜体字符**；另一个流行策略是**把 URL 替换成占位符**。**清洗策略随数据源与嵌入模型而变** |
| **Chunking module** | 把清洗后的文档切成更小的块。两个目的：① **确保不超过嵌入模型的最大输入长度**；② **分离语义上相关的特定区域**（例如把书的章节里相似的段落归到同一个 chunk，检索时就只把必要数据加进提示词） |
| **Embedding component** | 用嵌入模型把 chunk 内容（文本/图像/音频…）投影成**蕴含语义的稠密向量** |
| **Loading module** | 把嵌入后的 chunk **连同 metadata 文档**一起载入。metadata 含**被嵌入的内容、chunk 来源 URL、发布时间**等。**嵌入用作查询相似 chunk 的索引；metadata 用于访问真正要用来富化提示词的信息** |

###### Retrieval pipeline（p172）

- retrieval 组件接收用户输入（文本/图像/音频…），**把它嵌入**，然后**在向量库里查询与用户输入相似的向量**。
- 首要功能：**把用户输入投影到与向量库索引所用嵌入相同的向量空间**，从而**找出 top-K 最相似的条目**。

**距离度量**（必背）：

$$\text{cosine distance}(A, B) = 1 - \cos(\theta) = 1 - \frac{A \cdot B}{\|A\| \|B\|}$$

| 取值 | 含义 |
|---|---|
| **-1** | A、B 方向相反 |
| **0** | A、B 正交 |
| **1** | A、B 同向 |

- 可选度量：**Euclidean（欧氏）距离、Manhattan（曼哈顿）距离**，但**最流行的是 cosine distance**。
- **cosine distance 在非线性复杂向量空间里大多数时候表现良好**，但**选哪种距离取决于你的数据和嵌入模型**。

> [!warning] 最关键的一条（类比 training-serving skew）
> **用户输入与索引嵌入必须在同一个向量空间**，否则无法计算距离。
> 因此**必须用与 ingestion 时完全相同的函数、模型、超参**，对用户输入做**同样的清洗、（必要时）分块、嵌入**。
> 这和"训练与推理必须同样预处理，否则推理不准"是同一个现象——**也叫 training-serving skew**。

###### Generation pipeline（p173）

- 最终提示词 = **system 模板 + prompt 模板**，用**用户 query 与检索到的上下文**填充。可以有单个或多个提示模板（取决于应用）；**所有提示工程都在提示模板层做**。

```python
system_template = """
You are a helpful assistant who answers all the user's questions.
"""
prompt_template = """
Answer the user's question using only the provided context. If
Context: {context}
User question: {user_question}
"""
user_question = "<your_question>"
retrieved_context = retrieve(user_question)
prompt = f"{system_template}\n"
prompt += prompt_template.format(context=retrieved_context, user_question=user_question)
answer  = llm(prompt)
```

> [!note] 提示模板必须版本化
> **随着提示模板演进，每次变更都应被跟踪与版本化（MLOps 最佳实践）**——这样在训练或推理时，你永远知道某个答案是由**哪个版本的 LLM + 哪版提示模板**生成的。
> 实现方式：Git、把提示模板存进 DB、或用专门的提示管理工具（如 **LangFuse**）。

##### What are embeddings?（p174）

**直觉版**：嵌入像一个"翻译器"，把东西转成数值编码；**这个编码不是随机的——相似的词/项最终得到彼此接近的编码**，像一张"语义相近的词聚在一起"的地图。

**理论版**：嵌入是**对象（词、图像、推荐系统里的 item…）的稠密数值表示**，编码为**连续向量空间中的向量**；这种转换能捕捉对象间的**语义含义与关系**。在 NLP 中，语义相近的词在向量空间里位置相邻。

> [!info] 建议复习原书图表：第 175 页 - 图 4.2 What are embeddings?
> 核心结论：嵌入 = 把离散对象映射到**连续向量空间**，**语义相似 ⇒ 空间相邻**；这是所有语义检索的数学基础。

**可视化**：嵌入通常有 **64 ~ 2048 维**，必须再投影到 2D/3D 才能看。

| 降维方法 | 特点 |
|---|---|
| **UMAP** | 以**投影到 2D/3D 时保留点间的几何性质**著称（推荐） |
| **t-SNE** | 流行，但**比 UMAP 更随机（stochastic），且不保留点间的拓扑关系** |
| PCA | 经典降维 |

> [!note] 降维算法是什么（原文定义）
> 一种数学技术，**在保留数据本质模式、结构与关系的前提下减少输入变量/特征的数量**，把高维数据转成低维形式，便于可视化、解释与处理，同时**最小化重要信息的损失**。
> 作用：**缓解"维度灾难"、提升计算效率、常能提升 ML 算法性能**。

###### Why embeddings are so powerful（p177）

**理由一：ML 模型只吃数值。**

- 表格数据通常已是数值或容易转成数值，不成问题；但**词、图像、音频**要喂给模型就靠嵌入。
- Transformer 的例子：**所有文本输入先 tokenize，每个 token 关联一个嵌入**；**Transformer 的输入就是一串嵌入**，能被神经网络的稠密层轻松可靠地解释。
- **为什么不用 one-hot / hashing**：

| 方法 | 定义 | 优点 | 缺点 |
|---|---|---|---|
| **One-hot encoding** | 把类别变量转成**二值矩阵**：每个类别一个长度 = 唯一类别数的二值向量，只有对应下标为 1，其余为 0 | 保留类别的全部信息；简单、可解释 | **类别多时导致极高维特征空间 → 不实用**（维度灾难） |
| **Feature hashing**（hashing trick / hash trick） | 对类别值**施加哈希函数**转成数值特征 | **不受唯一类别数约束**；把类别映射到固定数量的 bin/bucket，**降低特征空间维度**；内存与计算高效 | **有碰撞风险**（不同类别映射到同一 bin → 信息丢失）；**不可解释**，难以理解原始类别与哈希特征的关系 |
| [[嵌入|Embedding]] | 学习得到的稠密低维向量 | **能控制输出向量维度**，并用更巧妙的方式把信息**压缩到比朴素哈希更低维的空间** | — |

> [!note] one-hot 的维度灾难算例（必背）
> 词表 10,000 个 token → 一个 token one-hot 后长度就是 **10,000**；若输入序列有 N 个 token，就是 **N × 10,000** 个输入参数。**当 N ≥ 100（输入文本时很常见）时，输入大到无法使用。**

**理由二：嵌入降低维度并把全部语义压缩进稠密向量。**

- 图像领域极流行：**CNN encoder 把高维含义映射成嵌入**，再由 **CNN decoder 做分类或回归**。
- CNN 布局直觉（图 4.4，p180）：每层里的小方块是**感受野（receptive fields）**；随网络深入发生两件事：① **subsampling（下采样）使层变小，聚焦关键细节**；② **convolution（卷积）实际增大层的规模**，因为网络学到了更复杂的特征。最后**全连接层**把处理过的信息转成最终的向量嵌入。

（图 4.4 来自 Wikimedia Commons，CC BY-SA 4.0：https://creativecommons.org/licenses/by-sa/4.0/deed.en）

###### How are embeddings created?（p181）

- 嵌入由**深度学习模型**创建：模型理解输入的上下文与语义，并把它投影到连续向量空间。**用什么模型取决于输入数据类型**，所以**选嵌入模型前必须理解你的数据**。

| 数据类型 | 方法 |
|---|---|
| 文本（早期） | **Word2Vec**、**GloVe**（至今在简单应用中仍流行） |
| 文本（现代） | **encoder-only transformer**，如 [[BERT]]、**RoBERTa**——利用 Transformer 的编码器把输入聪明地投影成稠密向量 |
| 文本（工程实践） | **Sentence Transformers** Python 包（Hugging Face transformers 里也有），接口友好 |
| 图像 | **CNN**（流行的 CNN 网络基于 **ResNet** 架构） |
| 音频 | **不能直接套图像嵌入**。先把音频做成**视觉表示（如声谱图 spectrogram）**，再对图用图像嵌入模型 |
| 文本 ↔ 图像跨模态 | **CLIP** —— 把一段文本和一张图像**嵌入到同一个向量空间**，于是**用一句话就能找相似图像，反之亦然** |

```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer("all-MiniLM-L6-v2")
sentences = [
    "The dog sits outside waiting for a treat.",
    "I am going swimming.",
    "The dog is swimming."
]
embeddings = model.encode(sentences)
print(embeddings.shape)
# Output: [3, 384]
similarities = model.similarity(embeddings, embeddings)
print(similarities)
# Output:
# tensor([[ 1.0000, -0.0389, 0.2692],
#         [-0.0389,  1.0000, 0.3837],
#         [ 0.2692,  0.3837, 1.0000]])
#
# similarities[0, 0] = 第一句与第一句的相似度（对自己永远是 1）
# similarities[0, 1] = 第一句与第二句（≈0，毫无共同点）
# similarities[2, 1] = 第三句与第二句
```

```python
from io import BytesIO
import requests
from PIL import Image
from sentence_transformers import SentenceTransformer

response = requests.get("https://github.com/PacktPublishing/LLM-Engineering/blob/main/...")
image = Image.open(BytesIO(response.content))
model = SentenceTransformer("clip-ViT-B-32")
img_emb = model.encode(image)
text_emb = model.encode(
    ["A crazy cat smiling.",
     "A white and brown cat with a yellow bandana.",
     "A man eating in the garden."]
)
print(text_emb.shape) # noqa
# Output: (3, 512)
similarity_scores = model.similarity(img_emb, text_emb)
print(similarity_scores) # noqa
# Output: tensor([[0.3068, 0.3300, 0.1719]])
```

> [!note] 选型与跨模态的关键结论
> - **最佳嵌入模型会随时间与你的具体用例而变化**。去 Hugging Face 上的 **MTEB（Massive Text Embedding Benchmark）** 排行榜找：https://huggingface.co/spaces/mteb/leaderboard
> - 可按需选**效果最好 / 精度最高 / 内存占用最小**的。**这完全取决于你的需求（精度、硬件）**。
> - **HF 与 SentenceTransformer 让切换模型非常直接** → 你总能实验多个选项。
> - **必须记住**：**当你需要计算两种不同数据类别（如一个句子和一个图像）之间的距离时，必须用专门的模型**，这类模型被设计成**把两种数据类型投影到同一个向量空间**（如 CLIP），才能保证距离计算准确。
> - 嵌入几乎可为所有数字数据类别计算：词、句子、文档、图像、视频、图（graph）。

###### Applications of embeddings（p185）

**生成式 AI 革命（用 RAG）之后**，嵌入在信息检索任务里极其流行：文本/代码/图像/音频的**语义搜索**、**智能体的长期记忆**。

**在生成式 AI 之前**，嵌入已被大量用于：

| 用途 |
|---|
| 表示**类别变量**（如词表 token）喂给 ML 模型 |
| **推荐系统**：编码 user 与 item，找出它们的关系 |
| **聚类与异常检测** |
| **数据可视化**（用 UMAP 之类算法） |
| **分类**：把嵌入当特征用 |
| **零样本分类**：比较每个类别的嵌入，挑最相似的 |

##### More on vector DBs（p186）

**定义**：向量数据库是**专门设计用于高效存储、索引、检索向量嵌入**的数据库。传统基于标量的数据库难以应对向量数据的复杂性，因此向量库对**实时语义搜索**这类任务至关重要。

> [!note] 向量库 vs 独立向量索引（FAISS）
> **FAISS 这类独立向量索引在相似度搜索上很有效，但缺乏向量库全面的数据管理能力。**
> 向量库支持：**CRUD 操作、metadata 过滤、可扩展性、实时更新、备份、生态集成、健壮的数据安全** → **比独立索引更适合生产环境**。

###### How does a vector DB work?（p186）

- 传统数据库：输入特定内容 → 返回**精确匹配**。
- 向量数据库：**不找完美匹配，而是找查询向量的最近邻（closest neighbors）**；底层用 **ANN（approximate nearest neighbor，近似最近邻）算法**。

> [!warning] 为什么必须用 ANN 而不是精确 NN
> **ANN 不返回给定搜索的真正 top 匹配**；但**标准最近邻算法在实践中太慢**；而且**经验表明只用近似 top 匹配就足够好**。
> **准确性与延迟的权衡最终倒向 ANN。**

**典型工作流（3 步）**：

1. **Indexing vectors** —— 用**面向高维数据优化的数据结构**建立索引。常见技术：**HNSW、随机投影、乘积量化（PQ）、局部敏感哈希（LSH）**。
2. **Querying for similarity** —— 检索索引向量，按**余弦相似度、欧氏距离或点积**等度量比较。**每种度量各有优势，适用于不同用例**。
3. **Post-processing results** —— 对候选结果做后处理以**提升准确度**，确保返回最相关的向量。

| 要点 | 说明 |
|---|---|
| metadata 过滤时机 | **可以在向量搜索之前或之后**过滤；**两种方式在性能与准确性上各有权衡** |
| metadata 索引 | 查询**同时依赖 metadata（以及向量索引）**，所以向量库还包含一个 **metadata index** 用于过滤操作 |

###### Algorithms for creating the vector index（p188）

| 算法 | 机制 |
|---|---|
| **Random projection** | 用**随机矩阵**把向量投影到更低维空间来降维；**保留向量间的相对距离**，从而加速搜索 |
| **PQ（乘积量化）** | 把向量**切成更小的子向量**，再把子向量**量化成代表性 codes**；**减少内存占用并加速相似度搜索** |
| **LSH（局部敏感哈希）** | 把**相似向量映射到同一个 bucket**；只需关注数据的一个子集，**降低计算复杂度**，实现快速 ANN 搜索 |
| **HNSW（分层可导航小世界）** | 构造**多层图**，每个节点代表一组向量；**相似节点相连**，算法可在图上导航高效找到最近邻 |

###### DB operations（p188）

向量库还具备标准数据库的共同特性，以保证生产环境中的高性能、容错与易管理：

| 操作 | 说明 |
|---|---|
| **Sharding and replication** | 数据在多个节点间**分片**以保证可扩展性与高可用；**副本**在节点故障时维持数据完整性与可用性 |
| **Monitoring** | 持续监控数据库性能，包括**查询延迟与资源使用（RAM、CPU、磁盘）**，在问题影响系统前发现它们 |
| **Access control** | 健壮的访问控制，确保**只有授权用户能访问与修改数据**（RBAC 等安全协议） |
| **Backups** | 定期备份对灾难恢复至关重要；**自动化备份**确保数据能在损坏或丢失时恢复到先前状态 |

#### An overview of advanced RAG（p189）

> [!warning] Vanilla RAG 没解决的五个问题（本章的动机）
> 1. 检索到的文档**与用户问题相关吗**？
> 2. 检索到的上下文**够不够**回答用户问题？
> 3. 有没有**冗余信息**只给富化提示词增加噪声？
> 4. 检索步骤的**延迟**是否满足要求？
> 5. 如果用检索到的信息**无法生成有效答案**怎么办？

由此得出两个结论：

1. **需要一个健壮的评估模块**，能**量化并度量**检索数据与生成答案相对于用户问题的质量（**详见第 9 章**）。
2. **需要直接在算法层面改进 RAG 框架**来解决检索的局限 —— 这些改进就是 **advanced RAG**。

**三个可优化阶段**：

| 阶段 | 关注点 |
|---|---|
| **Pre-retrieval** | 如何**结构化与预处理数据**以做**数据索引优化**，以及**查询优化** |
| **Retrieval** | 改进**嵌入模型**与 **metadata 过滤**，改进向量搜索步骤 |
| **Post-retrieval** | 用各种方式**过滤掉检索文档中的噪声**，并在喂给 LLM 前**压缩提示词** |

> [!info] 建议复习原书图表：第 191 页 - 图 4.5 The three stages of advanced RAG
> 核心结论：**RAG 的优化要在"索引前 / 检索中 / 检索后"三段分别做**，而不是只调一个旋钮；
> 本章**不追求穷举所有高级 RAG 方法**，目标是**建立"哪些东西可以优化"的直觉**。

> [!note] 原文声明
> 示例全部基于**文本数据**，但**高级 RAG 的原理与数据类别无关**。

##### Pre-retrieval（p191）

**两条路径**：

| 路径 | 说明 |
|---|---|
| **Data indexing** | 属于 **RAG ingestion 管道**的一部分；主要实现在**清洗或分块模块**里，为更好的索引而预处理数据 |
| **Query optimization** | **直接作用在用户 query 上**，在嵌入它并从向量库检索 chunk 之前执行 |

**Data indexing 侧的四种技术**：

| 技术 | 机制 / 价值 |
|---|---|
| **Sliding window（滑动窗口）** | 在文本 chunk 之间**引入重叠**，确保**chunk 边界附近的重要上下文被保留**，提升检索准确性。对**法律文档、科学论文、客服日志、医疗记录**特别有益（**关键信息常跨多个 section**）。**嵌入是在"chunk + 重叠部分"上计算的** → 通过**跨边界保持上下文**，提升检索到相关且连贯信息的能力 |
| **Enhancing data granularity（提升数据粒度）** | 数据清洗技术：移除无关细节、核实事实准确性、更新过时信息。**干净准确的数据集让检索更锐利** |
| **Metadata（元数据）** | 添加 **date、URL、external ID、章节标记**等标签，**在检索时高效过滤结果** |
| **Optimizing index structures** | 基于不同的数据索引方法，例如**不同的 chunk size** 与 **multi-indexing 策略** |
| **Small-to-big** | **把"用于检索的 chunk"与"用于最终答案生成的上下文"解耦**：用**一小段文本**算嵌入，同时在 metadata 里**保留这段文本本身以及围绕它的更宽窗口**。→ **小 chunk 提升检索准确度，大上下文给 LLM 更多信息** |

> [!note] Small-to-big 的直觉
> 如果**用整段文本去算嵌入**，可能**引入过多噪声**，或者**文本包含多个主题** → 导致**嵌入的整体语义表示很差**。

**Query optimization 侧的四种技术**：

| 技术 | 机制 |
|---|---|
| **Query routing** | 根据用户输入，可能需要**与不同类别的数据交互并以不同方式查询**。用于**决定采取什么动作**——类似 **if/else**，但**决策完全用自然语言而非逻辑语句**做出 |
| **Query rewriting** | 用户初始 query 可能与数据结构不完美对齐。通过**改写问题**使其更好匹配已索引的信息 |
| **Query expansion** | **给问题补充额外术语或概念**，形成同一问题的不同视角。例如搜 "disease" 时，利用同义词与相关词，也把 "illnesses"、"ailments" 纳入 |
| **Self-query** | 核心思想：**把非结构化 query 映射成结构化的**。用 **LLM 识别输入文本中的关键实体、事件与关系**，把这些识别结果**当作过滤参数以缩小向量搜索空间**（例如识别出 query 里的城市 "Paris"，把它加进过滤器） |

**Query routing 的三种出口**（图 4.6，p194）：

1. 从**向量库**用向量搜索检索额外上下文
2. 从**标准 SQL 数据库**（把用户 query 翻译成 SQL 命令）
3. 从**互联网**（通过 REST API 调用）

- 附加价值：**query router 还能检测"是否需要上下文"**，从而**避免对外部数据存储做冗余调用**；**也能用来挑选最佳提示模板**（LLM Twin 用例里，用户要的是**文章段落 / 帖子 / 代码片段**，需要**不同的提示模板**来优化创作过程）。
- 实现方式：**通常用 LLM 决定走哪条路，或用嵌入挑"向量最相似的那条路"**。
- 一句话总结：**query routing 与 if/else 语句等价，但因为直接处理自然语言而灵活得多。**

**Query rewriting 的三种手段**：

| 手段 | 例子 |
|---|---|
| **Paraphrasing（改写）** | "What are the causes of climate change?" → "Factors contributing to global warming" |
| **Synonym substitution（同义替换）** | "joyful" → "happy"（用更常见的同义词**扩大搜索范围**） |
| **Sub-queries（子查询）** | 对长 query，**拆成多个更短更聚焦的子查询**，帮助检索阶段更精确地定位相关文档 |
| **HyDE**（Hypothetical document embeddings） | **让 LLM 先针对 query 生成一个假设性回答**，然后**把原始 query 和 LLM 的回答一起送进检索阶段** |

> [!warning] 原文笔误标注
> p194 原文出现 "**Query rooting** is used to decide what action to take…"，结合上下文（图 4.6 Query routing）应为 **Query routing**。

> [!note] 最重要的方法论忠告
> **data indexing 与 query optimization 这两类 pre-retrieval 优化技术，都高度依赖你的数据类型、结构与来源。**
> 如同任何数据处理管道，**没有任何方法永远有效**——每个用例都有自己的特殊性与坑。
> **优化 pre-retrieval 层是实验性的**：**重要的是多试几种方法（本节列举的这些），反复迭代，观察哪个最好。**

##### Retrieval（p197）

**两条优化路径**：

1. **改进 RAG ingestion 管道里用于编码 chunk 文档、以及推理时转换用户输入的嵌入模型。**
2. **利用数据库自身的过滤与搜索特性**（这一步只在推理时用到）。

**改进嵌入模型**：通常需要**微调预训练嵌入模型**，使其适配你领域的**特定行话与细微差别**，尤其是**术语不断演进或罕见术语多**的领域。

**不想微调？用 instructor models**（https://huggingface.co/hkunlp/instructor-xl）：

```python
from InstructorEmbedding import INSTRUCTOR
model = INSTRUCTOR("hkunlp/instructor-base")
sentence = "RAG Fundamentals First"
instruction = "Represent the title of an article about AI:"
embeddings = model.encode([[instruction, sentence]])
print(embeddings.shape) # noqa
# Output: (1, 768)
```

- **用一条面向你领域的 instruction/prompt 来引导嵌入生成过程**。
- **动机**：**微调一个模型要消耗更多算力与人力资源**，所以用 instructor 模型把嵌入网络适配到你的数据是个好选择。

```bash
# 跑 instructor 代码需要另建虚拟环境
python3 -m venv instructor_venv && source instructor_venv/bin/activate
pip install sentence-transformers==2.2.2 InstructorEmbedding==1...
```

**利用数据库过滤与搜索特性**：

| 技术 | 说明 |
|---|---|
| **Hybrid search（混合搜索）** | **向量搜索 + 关键词搜索**的融合。**关键词搜索擅长定位含特定关键词的文档**；当任务**要求精确匹配必须包含某个关键词**时，混合搜索大放异彩。**向量搜索有时难以做精确匹配，但擅长更通用的语义相似**。二者结合即得鱼与熊掌。有一个通常叫 **alpha** 的参数**控制两种方法的权重**；算法先做**两次独立搜索**，之后**归一化并合并** |
| **Filtered vector search（过滤向量搜索）** | 利用 **metadata index** 过滤 metadata 内的特定关键词。与混合搜索的区别：**只用向量索引检索一次数据，然后在向量搜索之前或之后执行过滤步骤以缩小搜索空间** |

> [!tip] 实践顺序
> 在 retrieval 侧，**通常从 filtered vector search 或 hybrid search 起步**，因为它们**实现起来相当快**。
> 这给你根据性能调整策略的灵活性；**如果结果不如预期，再回头微调嵌入模型。**

##### Post-retrieval（p199）

**动机**：post-retrieval 优化**只作用在已检索到的数据上**，确保 LLM 的表现不被**上下文窗口有限**或**噪声数据**拖累——因为**检索到的上下文有时太大或含无关信息，两者都会分散 LLM 的注意力**。

| 技术 | 说明 |
|---|---|
| **Prompt compression（提示压缩）** | **去掉不必要的细节，同时保留数据的精髓** |
| **Re-ranking（重排序）** | 用 **cross-encoder ML 模型**给出**用户输入与每个被检索 chunk 之间的匹配分数**；按分数排序，**只保留 top N** |

> [!info] 建议复习原书图表：第 201 页 - 图 4.7 Bi-encoder versus cross-encoder
> 核心结论：**bi-encoder（标准嵌入模型）分别编码 query 与文档，cross-encoder 把二者一起输入做联合打分**；
> cross-encoder **能发现比简单相似度搜索更复杂的 query–内容关系**，因此排序更准。

> [!warning] 为什么重排序不能放在初始检索步骤
> **它太贵（costly）**。所以流行策略是：**先用嵌入间的相似距离检索数据，再用重排序模型精炼检索到的信息**（图 4.8，p202）。

> [!note] 边界提醒
> 上述技术**远非所有可能解的穷举**。而且**技术随数据类型差异巨大**——例如**多模态（文本+图像）场景下，前面大多数为文本设计的技术都不适用**。

**三段优化的总目标**：**pre-retrieval 预处理数据以改进向量索引、调整用户 query 使搜索更准；retrieval 增强嵌入模型并利用经典过滤型 DB 操作；post-retrieval 去除噪声数据。**

#### Exploring the LLM Twin's RAG feature pipeline architecture（p203）

- 任何 RAG 系统都拆成两个独立组件：**ingestion 管道**（原始 → 清洗/分块/嵌入 → 载入向量库）与 **inference 管道**（查向量库取上下文 → 用 LLM 生成答案）。
- **本章实现 ingestion 管道；第 9 章实现 inference 管道。**

##### The problem we are solving（p203）

- 目标：设计一个 **RAG 特征管道**，从 **MongoDB 数据仓**取原始社交数据（articles / code repositories / posts），**清洗、分块、嵌入、最终载入特征平台**。
- **逻辑特征平台**用 **ZenML artifacts + Qdrant 向量库**实现（见第 1 章）。

> [!note] 两条关键约束（为什么"同步"是核心议题）
> 1. **推理时用于生成答案的上下文是从向量库检索的** → **数据仓与特征平台之间的同步速度直接决定 RAG 算法的准确性**。
> 2. 必须**最小化两个数据存储之间的任何不同步**，否则**可能危及系统完整性**。
>
> 结论：**必须设计一个持续同步数据仓与逻辑特征平台、同时按需要处理数据的特征管道。**

##### The feature store（p204）

- 特征平台是**训练与推理管道所用全部特征的中心访问点**：**训练管道**用特征平台里的**清洗后数据（以 artifacts 存储）**去微调 LLM；**推理管道**查询向量库取 chunk 文档做 RAG。
- **这就是为什么我们设计的是"特征管道"而不仅仅是"RAG ingestion 管道"**——**RAG 逻辑只是特征管道的其中一个子组件**。

> [!note] 特征管道是"思维导图"，不是单个管道
> 直觉：**数据仓与特征平台之间的所有逻辑都归入特征管道命名空间，由一个或多个子管道组成**。
> 本书里还会有另一个管道：**取清洗后数据 → 加工成 instruct datasets → 存为 artifacts**（第 5 章），它也属于特征管道伞下，因为 artifacts 是逻辑特征平台的一部分。
> 再如：**在原始数据或计算出的特征之上实现数据校验管道**，也属于这一层。

> [!warning] 一个重要的"不严谨"之处（作者对 FTI 的态度）
> 严格按标准约定，**以字符串存储的文本数据不算 feature**——**feature 是直接喂进模型的东西**（要先把 instruct datasets 或 chunk 文档 **tokenize** 才算），因为**喂给模型的是 token 而不是字符串句子**。
> 但**这样做会让系统更复杂、更不灵活**，所以本书**在运行时才做 tokenization**。
> **这个观察很重要，它清楚地说明：你不必对 **FTI 架构** 过于死板，必须把它拿来适配自己的用例。**

##### Where does the raw data come from?（p206）

- 所有原始文档存在 **MongoDB 数据仓**里；由第 3 章的 **data collection ETL 管道**填充（爬取 Medium、Substack 等 → 标准化 → 载入 MongoDB）。

##### Designing the architecture of the RAG feature pipeline（p206）

**设计决定**：采用**批式（batch）设计**，**按计划从 MongoDB 数据仓轮询数据 → 处理 → 载入 Qdrant 向量库**。

###### Batch pipelines（p207）

**定义**：批处理是**按预定义间隔、以较大体量（"批"）收集、处理并存储数据**的方法；区别于**数据到达即持续处理**的实时/流式处理。

**三步**：

1. **Data collection** —— 从各来源收集数据并**存储直到累积到足够处理的量**（DB、日志、文件等）。
2. **Scheduled processing** —— **按固定间隔调度**（如每小时、每天），在此期间**批量处理**收集到的数据：清洗、转换、聚合等。
3. **Data loading** —— 处理后载入目标系统（DB、数据仓、数据湖、特征平台），供分析、查询或进一步处理。

**优势**：

| 优势 | 说明 |
|---|---|
| **Efficiency** | 比实时处理**更高效地处理大批量数据**，允许优化资源分配与并行处理 |
| **Complex processing** | 能执行**复杂的数据转换与聚合**（实时处理可能算力吃不消） |
| **Simplicity** | 架构**通常比实时系统简单**，更易实现与维护 |

###### Batch versus streaming pipelines（p208）

**流式应用的核心组件**：一个**分布式事件流平台**（**Apache Kafka** 或 **Redpanda**）存储来自多个 client 的事件 + 一个**流处理引擎**（**Apache Flink** 或 **Bytewax**）处理事件。
**想简化架构？可以用队列（如 RabbitMQ）替代事件流平台**，暂存事件直到被处理。

> [!info] 建议复习原书图表：第 209-211 页 - 表 4.1 Batch versus streaming pipelines
> 核心结论：**批式 = 定间隔 + 大体量 + 系统简单**，**流式 = 持续 + 极低延迟 + 系统复杂度翻倍（且工具更高级复杂）**；
> 选型判据是**"数据是否需要被立即处理"**与**"能承受多少系统复杂度"**。

| 维度 | Batch pipeline | Streaming pipeline |
|---|---|---|
| **Processing schedule** | 按**固定间隔**处理（每分钟/每小时/每天） | **持续**处理，**延迟最小** |
| **Efficiency** | 处理**大批量数据更高效**，优化资源分配与并行处理 | 处理**单个数据点**，提供**即时洞察与更新**，能**快速响应变化** |
| **Processing complexity** | 能做**复杂的数据转换与聚合** | 为**高吞吐 + 低延迟**的数据流而设计 |
| **Use cases** | **不需要立即处理**的场景：数据仓、报表、**ETL**、**特征管道** | **实时分析、实时特征、监控、事件驱动架构** |
| **System complexity** | 相对流式**更易实现与维护** | **实现与维护更复杂**（低延迟处理、容错、可扩展性），**工具更高级复杂** |

**流式的典型场景（必须用）**：

| 场景 | 为什么批次不行 |
|---|---|
| **TikTok 这类社交媒体推荐** | 用户行为变化频繁（先想看小狗视频放松，15 分钟后想看严肃内容）。**兴趣转换是周期性且不可预测的**，用每 30 分钟/1 小时跑一次的批管道抓不住；**改成每分钟跑又会带来不必要的成本，因为大多数预测不会被消费** |
| **实时反欺诈（Stripe / PayPal）** | **必须在欺诈交易发生的当时就识别**，不能等几分钟或几小时 |
| **高频交易平台** | 基于持续涌入的市场数据做股票预测，交易员要在**毫秒级**决策 |

**批式的典型场景（够用）**：

| 场景 | 为什么批式更好 |
|---|---|
| **离线推荐系统**（电商/流媒体） | 用户行为很少变化**不需要那么强的实时性**；**每晚基于历史行为数据更新一次**更易实现且更便宜 |
| **ETL 设计** | 把数据从一个 DB 搬到另一个；如**为分析聚合数据**（从多源抽取 → 聚合 → 载入接了 dashboard 的数据仓），领域从电商、营销到金融、科研 |
| **LLM Twin 的数据收集管道** | 从互联网抽取数据、结构化、载入数据仓待后续处理 |

> [!warning] 批式的另一个劣势：冗余预测
> 除了**预测/特征新鲜度（freshness）**问题，批式还会**产生大量冗余预测**。
> 例：Netflix 式推荐**每晚为所有用户做预测**，但**很大一部分用户当天根本不会登录**；而且**用户通常不会浏览全部推荐，只看前几个** → **只有一部分预测被用上，其余浪费了算力**。
>
> **因此流行策略是：先用批式起步（更快、更易实现），产品就位后再逐步转向流式设计以降低成本、改善用户体验。**

**LLM Twin 选批式的两个理由**：

| 理由 | 说明 |
|---|---|
| **不需要立即处理数据** | 虽然同步数据仓与特征平台对 RAG 准确性很关键，但**几分钟的延迟可以接受** → 可以**把批管道调度成每分钟跑一次**，持续同步两个存储。**这招成立是因为数据量小**——整个数据仓**只有几千条记录，不是几百万几十亿**，所以能快速遍历并同步两个 DB |
| **简单性** | 如前所述，**实现流式管道的复杂度是两倍**。现实里**你希望系统尽可能简单**，更易理解、调试与维护；**简单通常也意味着更低的基础设施与开发成本** |

> [!info] 建议复习原书图表：第 214 页 - 图 4.10 Tools on the streaming versus batch and smaller versus bigger data spectrum
> 核心结论：**按"流式 vs 批式" × "小数据 vs 大数据"两个轴选工具**；
> LLM Twin 落在**小数据 + 批式**象限 → 选了 **vanilla Python + 生成式 AI 工具（LangChain、Sentence Transformers、Unstructured）**的组合。
> （原书 p213 正文中写作 "In **Figure 8.10**"，但同页图注为 "Figure 4.10"——**正文图号笔误**，此处应按图注为 4.10。）

##### Core steps（p214）

**大多数 RAG 特征管道由 5 个核心步骤组成**（可直接套用到其他 RAG 应用）：

| 步骤 | 说明 |
|---|---|
| **1. Data extraction** | 从 MongoDB 数据仓抽取最新的 articles、code repositories、posts。**在抽取步骤通常把需要处理的全部数据聚合起来** |
| **2. Cleaning** | 数据仓里的数据**已标准化且部分清洗过**，但仍要确保：文本**只含有用信息、不重复、能被嵌入模型解释**。例如**必须清洗并归一化所有非 ASCII 字符**；为保持信息语义稠密，**把所有 URL 替换成占位符、移除所有 emoji**。**清洗更像艺术而非科学**——有了第一版 + 评估机制后，你大概会反复迭代改进 |
| **3. Chunking** | 必须**按数据类别和嵌入模型采用不同的分块策略**。例如**代码仓库希望 chunk 更宽，文章希望 chunk 更窄/以段落为界**。要决定**按章、节、段、句还是固定窗口大小**切分；**并保证 chunk 大小不超过嵌入模型的最大输入长度** |
| **4. Embedding** | 把每个 chunk 单独送进选定的嵌入模型。**实现上通常最简单**（SentenceTransformer / Hugging Face 提供高层接口）。**最关键的两个决策：用什么模型、是否微调它**。本书用 SentenceTransformer 的 **`all-mpnet-base-v2`**（**相当小，大多数机器都能跑**），但**提供配置文件可快速换成更强的 SOTA 模型**（去 MTEB 找） |
| **5. Data loading** | 把**一个 chunk 文档的嵌入 + 它的 metadata（author、document ID、content、URL、platform、创建日期）**组合起来，包成 **Qdrant 兼容的结构**并推入向量库 |

> [!note] 第 5 步的一个巧妙设计
> 因为想让 **Qdrant 成为特征的 single source of truth**，我们**也把清洗后的文档（分块之前）推到 Qdrant**。
> **可以推不带向量的数据**——因为 **Qdrant 的 metadata index 行为就像一个 NoSQL DB**，推不带向量的 metadata 就相当于用一个标准 NoSQL 引擎。

##### Change data capture: syncing the data warehouse and feature store（p217）

**CDC 定义**：一种**让两个或更多数据存储保持同步**的策略，且**不带来计算与 I/O 开销**；它**捕获源 DB 上的任何 CRUD 操作并在目标 DB 上重放**，可选地在复制之间加入预处理步骤。

**LLM Twin 的朴素做法**：**批式管道，周期性或手动触发**；**读取数据仓里的全部原始数据 → 批量处理 → 向 Qdrant 插入新记录或更新旧记录**。
**在几千到几万条记录的规模下工作良好。**

> [!question] 朴素做法暴露的三个问题（CDC 要解决的）
> 1. 数据突然增长到**几百万条或更多**怎么办？
> 2. 如果**一条记录从数据仓里被删除**，这如何反映到特征平台？
> 3. 如果只想处理数据仓里**新增或更新的条目**而不是全部，怎么办？

**两种同步策略**：

| 策略 | 机制 | 优缺点 |
|---|---|---|
| **Push** | **源 DB 是主要驱动者**：主动识别数据变更并**传送给目标系统**处理 | **目标端近乎即时更新**；但**目标系统不可达时可能丢数据** → 通常用**消息系统做缓冲**来缓解 |
| **Pull** | **源 DB 角色更被动**，只**记录数据变更**；目标系统**周期性地请求这些变更**并据此更新 | **减轻源端负担**；但**引入数据传播延迟**；同样**需要消息系统**防止目标不可用期间丢数据 |

> [!note] 取舍
> **Push 适合要求即时数据访问的应用；Pull 更适合实时性不关键的大规模数据传输。**

**三种变更检测模式（工业界主流）**：

| 模式 | 机制 | 优点 | 缺点 |
|---|---|---|---|
| **Timestamp-based** | 给表加一个修改时间列（通常叫 **`LAST_MODIFIED` / `LAST_UPDATED`**），下游系统查这个列找出自上次检查以来被更新的记录 | **实现简单** | **只能跟踪变更，不能跟踪删除**；且**需要扫描整表，带来性能开销** |
| **Trigger-based** | 用 **DB trigger** 在 INSERT/UPDATE/DELETE 时自动把变更记录到一张单独的表（常称 **event table**） | **变更跟踪全面** | **每次事件都要额外写操作，会影响 DB 性能** |
| **Log-based** | DB 维护**事务日志（transaction log）**记录所有数据修改（含时间戳），本用于恢复，也可用来**向目标系统实时传播变更** | **对源 DB 性能影响最小；无额外处理开销；捕获所有数据变更；不需要改 schema** | **日志格式缺乏标准化** → 各厂商各自实现 |

- 延伸阅读：Confluent 的 What is Change Data Capture? https://www.confluent.io/en-gb/learn/change-data-capture/

> [!note] 本书的取舍（如实记录）
> 用这些 CDC 技术，我们本可以**快速实现一个 pull + timestamp-based 策略**来在数据增长时更优地同步数据仓与特征平台。
> **但我们的实现虽然仍是 pull-based，却不检查源 DB 里的任何 last updated 字段——它就是把数据仓里的东西全拉过来。**
> **工业界最流行也最优的是 log-based**：不给源 DB 加 I/O 开销、低延迟、支持全部 CRUD 操作；**最大缺点是开发复杂度**——需要一个队列捕获所有 CRUD 事件 + 一条流式管道处理它们。
> 因为这是 LLM 书而非数据工程书，**我们想保持简单**；但重要的是知道这些技术存在，**当实现不再满足需求时你随时可以升级**。

##### Why is the data stored in two snapshots?（p220）

**逻辑特征平台里存了两份数据快照**：

| 快照 | 用途 |
|---|---|
| **清洗之后**（after the data is cleaned） | **用于微调 LLM** |
| **分块并嵌入之后**（after the documents are chunked and embedded） | **用于 RAG** |

**为什么这么设计？**

- 原则：**特征只能从特征平台访问**（无论训练还是推理）→ **给设计带来一致性，更干净**。
- 反模式警告：**把专门为微调/嵌入用例清洗过的数据存回 MongoDB 数据仓是反模式**——**数据仓的数据是全公司共享的，为某个特定用例去处理它并非好实践**。

> [!note] "意大利面数据仓"论证（必背）
> 想象另一个**摘要用例**，它必须用**不同的方式**清洗和预处理数据 → 你就得新建一张**以用例名作前缀的 "Cleaned Data" 表**；**每个新用例都要重复一遍**。
> 因此，为避免**意大利面式的数据仓**：**数据仓里的数据是通用的，只在下游组件里才针对特定应用建模——在我们的用例里，这个下游组件就是特征平台。**

- 落地：**把清洗后的数据连同分块+嵌入版本一起放在 Qdrant**（利用向量库 metadata index 当 NoSQL 用）。
- 串联第 5 章：**create instruct dataset 管道会从 Qdrant 读取清洗后文档 → 处理 → 存成带版本的 ZenML artifact**（**训练管道要的是 dataset，不是 plain documents**）。
- 一句话总结逻辑特征平台的构成：**Qdrant 向量库负责在线服务（online serving），ZenML artifacts 负责离线训练（offline training）。**

##### Orchestration（p221）

- **ZenML 编排批式 RAG 特征管道**：可以**按计划调度**（如每小时）或**快速手动触发**；也可以**在 ETL 数据收集管道结束后触发它**。
- 通过把特征管道编排进 ZenML（或任何其他编排工具），我们**可以运营化（operationalize）特征管道，最终目标是 CT（continuous training）**。
- 编排、调度与 CT 的全部细节见**第 11 章**。

#### Implementing the LLM Twin's RAG feature pipeline（p222）

**自顶向下**：Settings → ZenML 管道与步骤 → Pydantic 领域对象 → 自定义 **OVM** → 清洗/分块/嵌入逻辑。

##### Settings（p222）

- 用 **Pydantic Settings**（https://docs.pydantic.dev/latest/concepts/pydantic_settings/）定义一个全局 `Settings` 类，从 `.env` 文件加载敏感/非敏感变量。
- 收益：**获得 Pydantic 的类型校验**。例如**给 `QDRANT_DATABASE_PORT` 传字符串而不是整数，程序会崩溃** → **让整个应用更确定、更可靠**。

```python
from pydantic import BaseSettings

class Settings(BaseSettings):
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
    … # Some other settings…
    # RAG
    TEXT_EMBEDDING_MODEL_ID: str = "sentence-transformers/all-mpnet-base-v2"
    RERANKING_CROSS_ENCODER_MODEL_ID: str = "cross-encoder/ms-marco-MiniLM-L-4-v2"
    RAG_MODEL_DEVICE: str = "cpu"
    # QdrantDB Vector DB
    USE_QDRANT_CLOUD: bool = False
    QDRANT_DATABASE_HOST: str = "localhost"
    QDRANT_DATABASE_PORT: int = 6333
    QDRANT_CLOUD_URL: str = "str"
    QDRANT_APIKEY: str | None = None
    … # More settings…

settings = Settings()
```

- **所有变量都有默认值，或可用 `.env` 覆盖**。

##### ZenML pipeline and steps（p223）

```python
# pipelines/feature_engineering.py
from zenml import pipeline
from llm_engineering.interfaces.orchestrator.steps import feature_engineering as fe_steps

@pipeline
def feature_engineering(author_full_names: list[str]) -> None:
    raw_documents = fe_steps.query_data_warehouse(author_full_names)
    cleaned_documents = fe_steps.clean_documents(raw_documents)
    last_step_1 = fe_steps.load_to_vector_db(cleaned_documents)
    embedded_documents = fe_steps.chunk_and_embed(cleaned_documents)
    last_step_2 = fe_steps.load_to_vector_db(embedded_documents)
    return [last_step_1.invocation_id, last_step_2.invocation_id]
```

> [!note] DAG 结构（对应 5 个核心阶段）
> `query_data_warehouse` → `clean_documents` → 分叉出两条：
> ① `load_to_vector_db(cleaned_documents)`（**清洗后快照，给微调用**）
> ② `chunk_and_embed` → `load_to_vector_db(embedded_documents)`（**分块嵌入后快照，给 RAG 用**）
> **这正是"两份快照"设计在代码里的体现。**

> [!info] 建议复习原书图表：第 224-225 页 - 图 4.11 / 图 4.12
> 核心结论：图 4.11 展示多次特征管道运行的历史；图 4.12 展示 DAG 及其输出 artifact。
> **从 ZenML step 返回的任何东西都会自动被保存为 artifact**，存进 ZenML artifact registry，**可版本化、可跨应用共享**。
> （原书 p224 正文写作 "**Figure 8.12** shows the DAG"，同页图注为 "Figure 4.12"——**正文图号笔误**。）

**运行时配置**：

```yaml
# configs/feature_engineering.yaml
parameters:
  author_full_names:
    - Alex Vesa
    - Maxime Labonne
    - Paul Iusztin
```

```python
feature_engineering.with_options(config_path="…/feature_engineering.yaml")
```

```bash
python -m tools.run --no-cache --run-feature-engineering
poetry poe run-feature-engineering-pipeline
```

> [!tip] 配置外置的收益
> **不必改代码就能用不同输入值配置特征管道**，只需在运行时提供不同的配置文件。
> 本书为简单起见**硬编码了配置文件路径**；你也可以再加一个 CLI 参数传 `config_path`，从而在多次运行之间改配置。

##### Querying the data warehouse（p227）

```python
# … other imports
from zenml import get_step_context, step

@step
def query_data_warehouse(
    author_full_names: list[str],
) -> Annotated[list, "raw_documents"]:
    documents = []
    authors = []
    for author_full_name in author_full_names:
        logger.info(f"Querying data warehouse for user: {author_full_name}")
        first_name, last_name = utils.split_user_full_name(author_full_name)
        logger.info(f"First name: {first_name}, Last name: {last_name}")
        user = UserDocument.get_or_create(first_name=first_name, last_name=last_name)
        authors.append(user)
        results = fetch_all_data(user)
        user_documents = [doc for query_result in results.values() for doc in query_result]
        documents.extend(user_documents)
    step_context = get_step_context()
    step_context.add_output_metadata(output_name="raw_documents", metadata=_get_metadata(documents))
    return documents
```

| 逻辑 | 说明 |
|---|---|
| ① 用 first/last name `get_or_create` 一个 `UserDocument` 并加入 authors 列表 | **如果用户不存在会抛错** |
| ② 从数据仓抓取该用户的全部原始数据，extend 进 documents 列表 | — |
| ③ 计算一个描述性 metadata 字典，记录并跟踪到 ZenML | — |

**用线程池并行化 I/O 查询**（重要工程点）：

```python
def fetch_all_data(user: UserDocument) -> dict[str, list[NoSQLBaseDocument]]:
    user_id = str(user.id)
    with ThreadPoolExecutor() as executor:
        future_to_query = {
            executor.submit(__fetch_articles, user_id): "articles",
            executor.submit(__fetch_posts, user_id): "posts",
            executor.submit(__fetch_repositories, user_id): "repositories",
        }
        results = {}
        for future in as_completed(future_to_query):
            query_name = future_to_query[future]
            try:
                results[query_name] = future.result()
            except Exception:
                logger.exception(f"'{query_name}' request failed.")
                results[query_name] = []
    return results
```

- 因为有多个数据类别，**articles / posts / repositories 存在不同的 collection 里**，必须**分别查询**。
- 每次查询都调用数据仓，**瓶颈是网络 I/O 与数据仓延迟，而不是机器的 CPU** → **把每次查询放到不同线程就能并行化**；**最终耗时不再是各次查询延迟之和，而是取最大值**。

> [!warning] Python 并发选型规则（必背）
> - **用线程并行化 I/O 密集型调用是好实践**，因为**它们不受 Python GIL（Global Interpreter Lock）限制**。
> - **不要为此用多进程**——**进程的启动开销比线程大得多**，得不偿失。
> - **只有当操作是 CPU 或内存密集型时，才在 Python 里用进程并行**——因为 GIL 会影响它们，而**每个进程有各自的 GIL**。所以**并行化"处理一批已加载进内存的文档或图像"这类计算逻辑，就不受 GIL 限制**。

```python
def _get_metadata(documents: list[Document]) -> dict:
    metadata = {
        "num_documents": len(documents),
    }
    for document in documents:
        collection = document.get_collection_name()
        if collection not in metadata:
            metadata[collection] = {}
        if "authors" not in metadata[collection]:
            metadata[collection]["authors"] = list()
        metadata[collection]["num_documents"] = metadata[collection].get("num_documents", 0) + 1
        metadata[collection]["authors"].append(document.author_full_name)
    for value in metadata.values():
        if isinstance(value, dict) and "authors" in value:
            value["authors"] = list(set(value["authors"]))
    return metadata
```

> [!info] 建议复习原书图表：第 231 页 - 图 4.13 Metadata of the "query the data warehouse" ZenML step
> 核心结论：该次特征管道运行**加载了 76 个文档、来自 3 位作者**；
> **把这类统计暴露到 ZenML dashboard 上，对监控和调试批式管道极其有力**——你可以随时按自己的用例扩展它。

##### Cleaning the documents（p231）

```python
@step
def clean_documents(
    documents: Annotated[list, "raw_documents"],
) -> Annotated[list, "cleaned_documents"]:
    cleaned_documents = []
    for document in documents:
        cleaned_document = CleaningDispatcher.dispatch(document)
        cleaned_documents.append(cleaned_document)
    step_context = get_step_context()
    step_context.add_output_metadata(output_name="cleaned_documents", metadata=_get_metadata(cleaned_documents))
    return cleaned_documents
```

- 逻辑全部**委托给 `CleaningDispatcher`**，它知道**按数据类别该应用哪种清洗逻辑**（我们希望**现在或将来**能对 articles / posts / repositories 应用不同的清洗技术）。

##### Chunk and embed the cleaned documents（p232）

```python
@step
def chunk_and_embed(
    cleaned_documents: Annotated[list, "cleaned_documents"],
) -> Annotated[list, "embedded_documents"]:
    metadata = {"chunking": {}, "embedding": {}, "num_documents": len(cleaned_documents)}
    embedded_chunks = []
    for document in cleaned_documents:
        chunks = ChunkingDispatcher.dispatch(document)
        metadata["chunking"] = _add_chunks_metadata(chunks, metadata["chunking"])
        for batched_chunks in utils.misc.batch(chunks, 10):
            batched_embedded_chunks = EmbeddingDispatcher.dispatch(batched_chunks)
            embedded_chunks.extend(batched_embedded_chunks)
    metadata["embedding"] = _add_embeddings_metadata(embedded_chunks, metadata["embedding"])
    metadata["num_chunks"] = len(embedded_chunks)
    metadata["num_embedded_chunks"] = len(embedded_chunks)
    step_context = get_step_context()
    step_context.add_output_metadata(output_name="embedded_documents", metadata=metadata)
    return embedded_chunks
```

- **注意**：**chunking dispatcher 返回一个 list 而不是单个对象**（因为文档被切成了多个 chunk）。
- **批大小 = 10**：`utils.misc.batch(chunks, 10)` 把 chunk 每 10 个一批送给 `EmbeddingDispatcher`。

> [!info] 建议复习原书图表：第 234-236 页 - 图 4.14 / 图 4.15
> 核心结论：**76 个文档 → 2,373 个 chunk**；
> 分块参数可见为 **chunk_size = 500、chunk_overlap = 50**（articles 用 **min_length / max_length = 1000**）；
> embedding 下拉里能看到**所用嵌入模型及其属性**。
> **因为 ML 系统在生产中随时可能因 drift 或未处理的用例而崩坏，利用 metadata 区监控摄入的数据，是能省下数天调试时间、相当于为企业省下数万美元的强大工具。**

##### Loading the documents to the vector DB（p236）

```python
@step
def load_to_vector_db(
    documents: Annotated[list, "documents"],
) -> None:
    logger.info(f"Loading {len(documents)} documents into the vector database.")
    grouped_documents = VectorBaseDocument.group_by_class(documents)
    for document_class, documents in grouped_documents.items():
        logger.info(f"Loading documents into {document_class.get_collection_name()}.")
        for documents_batch in utils.misc.batch(documents, size=settings.LOADING_BATCH_SIZE):
            try:
                document_class.bulk_insert(documents_batch)
            except Exception:
                return False
    return True
```

- **每个 article / post / repository 在向量库里位于不同的 collection** → 必须**先按数据类别分组**，再**分批批量载入 Qdrant**。

##### Pydantic domain entities（p237）

- 在一定程度上我们在践行 **DDD（domain-driven design）原则**：**领域实体是应用的核心**。
- 用 **Pydantic** 建模所有领域实体。理由：**写书时选 Pydantic 是 no-brainer**——它是写带**开箱即用类型校验**的数据结构的首选 Python 包。**Python 是动态类型语言，用 Pydantic 在运行时做类型校验能让系统的健壮性提升几个数量级**，因为你**始终能确定自己在用正确类型的数据**。

**领域的两个维度**：

| 维度 | 取值 |
|---|---|
| **Data category（数据类别）** | Post、Article、Repository |
| **State of the data（数据状态）** | **Cleaned、Chunked、Embedded** |

**三个状态级抽象基类**（都继承 `VectorBaseDocument`，即我们的自定义 OVM；也都继承 `ABC` 使其抽象）：

```python
class CleanedDocument(VectorBaseDocument, ABC)
class Chunk(VectorBaseDocument, ABC)
class EmbeddedChunk(VectorBaseDocument, ABC)
```

**每个状态基类再派生出数据类别维度的子类**（以 Cleaned 为例）：

```python
class CleanedPostDocument(CleanedDocument)
class CleanedArticleDocument(CleanedDocument)
class CleanedRepositoryDocument(CleanedDocument)
```

→ **3 种状态 × 3 种类别 = 9 个领域实体类型**。

**数据流转示例**：摄取一个原始文档时 → 清洗步骤产出 `CleanedArticleDocument` → 分块步骤返回 `ArticleChunk` 列表 → 嵌入步骤返回 `EmbeddedArticleChunk`（封装嵌入 + 灌入向量库所需的全部 metadata）。

> [!note] 为什么按"状态"而不是按"类别"分层
> **状态的列表很少变化，而我们想扩展的是数据类别的列表。**
> **按状态来组织类，就可以通过继承这些抽象基类来插入新的数据类别。**

```python
class CleanedDocument(VectorBaseDocument, ABC):
    content: str
    platform: str
    author_id: UUID4
    author_full_name: str

class CleanedPostDocument(CleanedDocument):
    image: Optional[str] = None
    class Config:
        name = "cleaned_posts"
        category = DataCategory.POSTS
        use_vector_index = False

class CleanedArticleDocument(CleanedDocument):
    link: str
    class Config:
        name = "cleaned_articles"
        category = DataCategory.ARTICLES
        use_vector_index = False

class CleanedRepositoryDocument(CleanedDocument):
    name: str
    link: str
    class Config:
        name = "cleaned_repositories"
        category = DataCategory.REPOSITORIES
        use_vector_index = False
```

- **清洗后文档的全部属性都会存进向量库的 metadata**（例如一篇 cleaned article 的 metadata 总含 content、platform、author ID、author full name、link）。
- **内部 `Config` 类**定义三件事：**向量库里的 collection 名、实体的 data category、创建 collection 时是否使用向量索引**。
  → 注意：**清洗后文档 `use_vector_index = False`**（它们不带向量，纯当 NoSQL 用）。

```python
class Chunk(VectorBaseDocument, ABC):
    content: str
    platform: str
    document_id: UUID4
    author_id: UUID4
    author_full_name: str
    metadata: dict = Field(default_factory=dict)
… # PostChunk, ArticleChunk, RepositoryChunk

class EmbeddedChunk(VectorBaseDocument, ABC):
    content: str
    embedding: list[float] | None
    platform: str
    document_id: UUID4
    author_id: UUID4
    author_full_name: str
    metadata: dict = Field(default_factory=dict)
… # EmbeddedPostChunk, EmbeddedArticleChunk, EmbeddedRepositoryChunk
```

```python
class DataCategory(StrEnum):
    POSTS = "posts"
    ARTICLES = "articles"
    REPOSITORIES = "repositories"
```

> [!info] 建议复习原书图表：第 239 页 - 图 4.16 Domain entities class hierarchy and their interaction
> 核心结论：9 个实体类型 = **3 个状态基类 × 3 个类别子类**；**"状态"维度是骨架，"类别"维度可插拔**。
> （原书 p238 正文写作 "As we can see in **Figure 8.16**"，同页图注为 "Figure 4.16"——**正文图号笔误**。）

##### OVM（p241）

- 术语来源：**OVM 的叫法受到第 3 章讨论的 ORM 模式启发**。叫 OVM 是因为**我们处理的是嵌入与向量库，而不是结构化数据与 SQL 表**；**除此之外它遵循与 ORM 相同的原则**。
- 与第 3 章一样**自己实现**（即使我们的例子很简单，它也是**如何借助 OOP 最佳实践写出模块化、可扩展类的有力范例**）。
- **`VectorBaseDocument` 支持在 Qdrant 之上的 CRUD**；**按应用需求只实现了 create 与 read**，但可轻松扩展到 update 和 delete。

```python
from pydantic import UUID4, BaseModel
from typing import Generic
from llm_engineering.infrastructure.db.qdrant import connection

T = TypeVar("T", bound="VectorBaseDocument")

class VectorBaseDocument(BaseModel, Generic[T], ABC):
    id: UUID4 = Field(default_factory=uuid.uuid4)

    @classmethod
    def from_record(cls: Type[T], point: Record) -> T:
        _id = UUID(point.id, version=4)
        payload = point.payload or {}
        attributes = {
            "id": _id,
            **payload,
        }
        if cls._has_class_attribute("embedding"):
            payload["embedding"] = point.vector or None
        return cls(**attributes)

    def to_point(self: T, **kwargs) -> PointStruct:
        exclude_unset = kwargs.pop("exclude_unset", False)
        by_alias = kwargs.pop("by_alias", True)
        payload = self.dict(exclude_unset=exclude_unset, by_alias=by_alias)
        _id = str(payload.pop("id"))
        vector = payload.pop("embedding", {})
        if vector and isinstance(vector, np.ndarray):
            vector = vector.tolist()
        return PointStruct(id=_id, vector=vector, payload=payload)
```

| 要点 | 说明 |
|---|---|
| 继承 | Pydantic `BaseModel` + `Generic[T]` + `ABC` |
| 默认 ID | **UUID4**（`Field(default_factory=uuid.uuid4)`） |
| **泛型的作用** | 通过继承 `Generic[T]`，**所有子类的签名都会适配到那个具体类**。例如 `Chunk.from_record()` 会返回 `Chunk` 类型，**极大地帮助静态分析器与类型检查器（如 mypy）** |
| `from_record()` | 把 **Qdrant 格式的 data point 适配成我们基于 Pydantic 的内部结构** |
| `to_point()` | 反向：把当前实例属性适配成 **Qdrant 的 `PointStruct()` 格式** |
| 连接 | **所有对 Qdrant 的操作都通过 `connection` 实例完成**，该实例在应用的 infrastructure 层实例化 |

```python
class VectorBaseDocument(BaseModel, Generic[T], ABC):
    … # Rest of the class
    @classmethod
    def bulk_insert(cls: Type[T], documents: list["VectorBaseDocument"]) -> bool:
        try:
            cls._bulk_insert(documents)
        except exceptions.UnexpectedResponse:
            logger.info(f"Collection '{cls.get_collection_name()}' does not exist.")
            cls.create_collection()
            try:
                cls._bulk_insert(documents)
            except exceptions.UnexpectedResponse:
                logger.error(f"Failed to insert documents in '{cls.get_collection_name()}'.")
                return False
        return True

    @classmethod
    def _bulk_insert(cls: Type[T], documents: list["VectorBaseDocument"]) -> bool:
        points = [doc.to_point() for doc in documents]
        connection.upsert(collection_name=cls.get_collection_name(), points=points)
```

> [!tip] 公私方法拆分的最佳实践
> **通常把逻辑拆成两个函数是个好实践**：一个**私有函数承载逻辑**（这里是 `_bulk_insert()`），一个**公开函数处理所有错误与失败场景**（这里是 `bulk_insert()`）。
> 这里 `bulk_insert()` 的容错逻辑是：**插入失败一次 → 尝试创建 collection → 再插一次**；再失败才返回 `False`。

```python
class VectorBaseDocument(BaseModel, Generic[T], ABC):
    … # Rest of the class
    @classmethod
    def get_collection_name(cls: Type[T]) -> str:
        if not hasattr(cls, "Config") or not hasattr(cls.Config, "name"):
            raise ImproperlyConfigured(
                "The class should define a Config class with the name of the collection."
            )
        return cls.Config.name

    @classmethod
    def bulk_find(cls: Type[T], limit: int = 10, **kwargs) -> tuple[list[T], UUID4 | None]:
        try:
            documents, next_offset = cls._bulk_find(limit=limit, **kwargs)
        except exceptions.UnexpectedResponse:
            logger.error(f"Failed to search documents in '{cls.get_collection_name()}'.")
            documents, next_offset = [], None
        return documents, next_offset

    @classmethod
    def _bulk_find(cls: Type[T], limit: int = 10, **kwargs) -> tuple[list[T], UUID4 | None]:
        collection_name = cls.get_collection_name()
        offset = kwargs.pop("offset", None)
        offset = str(offset) if offset else None
        records, next_offset = connection.scroll(
            collection_name=collection_name,
            limit=limit,
            with_payload=kwargs.pop("with_payload", True),
            with_vectors=kwargs.pop("with_vectors", False),
            offset=offset,
            **kwargs,
        )
        documents = [cls.from_record(record) for record in records]
        if next_offset is not None:
            next_offset = UUID(next_offset, version=4)
        return documents, next_offset

    @classmethod
    def search(cls: Type[T], query_vector: list, limit: int = 10, **kwargs) -> list[T]:
        try:
            documents = cls._search(query_vector=query_vector, limit=limit, **kwargs)
        except exceptions.UnexpectedResponse:
            logger.error(f"Failed to search documents in '{cls.get_collection_name()}'.")
            documents = []
        return documents

    @classmethod
    def _search(cls: Type[T], query_vector: list, limit: int = 10, **kwargs) -> list[T]:
        collection_name = cls.get_collection_name()
        records = connection.search(
            collection_name=collection_name,
            query_vector=query_vector,
            limit=limit,
            with_payload=kwargs.pop("with_payload", True),
            with_vectors=kwargs.pop("with_vectors", False),
            **kwargs,
        )
        documents = [cls.from_record(record) for record in records]
        return documents
```

| 方法 | 说明 |
|---|---|
| `bulk_find()` / `_bulk_find()` | **读取全部记录（不使用向量相似度搜索逻辑）**——用 Qdrant 的 **scroll**（列举）。**`limit` 控制一次返回多少条；`offset` 表示 Qdrant 从哪个 point ID 开始返回** |
| `search()` / `_search()` | 对给定的 query embedding 做**向量相似度搜索**，调用 `connection.search()` |

##### The dispatcher layer（p247）

**Dispatcher 定义**：输入一个文档，**根据其数据类别（article / post / repository）应用专门的 handler**；一个 handler 可以**清洗、分块或嵌入**一个文档。

```python
class CleaningDispatcher:
    cleaning_factory = CleaningHandlerFactory()

    @classmethod
    def dispatch(cls, data_model: NoSQLBaseDocument) -> VectorBaseDocument:
        data_category = DataCategory(data_model.get_collection_name())
        handler = cls.cleaning_factory.create_handler(data_category)
        clean_model = handler.clean(data_model)
        logger.info(
            "Data cleaned successfully.",
            data_category=data_category,
            cleaned_content_len=len(clean_model.content),
        )
        return clean_model

class CleaningHandlerFactory:
    @staticmethod
    def create_handler(data_category: DataCategory) -> CleaningDataHandler:
        if data_category == DataCategory.POSTS:
            return PostCleaningHandler()
        elif data_category == DataCategory.ARTICLES:
            return ArticleCleaningHandler()
        elif data_category == DataCategory.REPOSITORIES:
            return RepositoryCleaningHandler()
        else:
            raise ValueError("Unsupported data type")
```

- `ChunkingDispatcher` 与 `EmbeddingDispatcher` **遵循同样的模式**（分别用 `ChunkingHandlerFactory` 和 `EmbeddingHandlerFactory`）。

> [!note] 为什么要有 Dispatcher / Factory（软件工程论证）
> Dispatcher 与 Factory 类**没什么花哨**，但提供了一个**直观且简单的接口**来对文档应用各种操作。
> **操作文档时，你不必操心它的数据类别、也不必用 if-else 污染业务逻辑，而是有一个专门的类来处理这件事。**
> 你有一个**能清洗任何文档的单一类**，这符合软件工程的 **DRY（don't repeat yourself）原则**。
> 遵循 DRY → **单一故障点**，且**代码易于扩展**（例如**新增一种类型时，只需扩展 Factory 类，而不是改代码里多处出现的地方**）。

**两个设计模式**（必背）：

| 模式 | 类型 | 在本层的角色 |
|---|---|---|
| **Abstract factory（抽象工厂）** | 创建型 | https://refactoring.guru/design-patterns/abstract-factory —— **实例化一组实现同一接口的类族**；本例中**所有 handler 都实现 `clean()` 方法** |
| **Strategy（策略）** | 行为型 | https://refactoring.guru/design-patterns/strategy —— **当你想在对象内使用算法的不同变体、并能在运行时切换**时使用 |

**二者组合的工作方式（4 步）**：

1. 一开始我们就知道要清洗数据，但**只有到运行时才知道数据类别**，所以**无法事先决定应用哪种策略**。
2. 我们可以**围绕清洗代码写完整个代码，并把逻辑抽象到一个 `Handler()` 接口之下** —— 这个接口就代表我们的**策略**。
3. 拿到一个数据点时，**应用抽象工厂模式**，为它的数据类型**创建正确的 cleaning handler**。
4. 最终，**dispatcher 层使用这个 handler 并执行正确的策略**。

**收益**：① **隔离某个数据类别的逻辑**；② **利用多态避免代码里塞满上百个 if-else**；③ **代码模块化、可扩展**——**新数据类别到来时，只需实现一个新 handler 并修改 Factory 类，不碰其他任何代码**。

##### The handlers（p251）

- Handler 与领域是**一对一结构**：**每个实体都有自己的 handler**（图 4.17，p252），**总共 9 个 Handler 类**，遵循三个基础接口：

```python
class CleaningDataHandler()
class ChunkingDataHandler()
class EmbeddingDataHandler()
```

> [!note] 作者的重要提醒（区分 demo 与生产）
> **到目前为止我们只建模了实体与数据流，还没写一行清洗/分块/嵌入代码。**
> **这正是"快速 demo"与"生产就绪应用"的一大区别**：demo 里你不在乎软件工程最佳实践、也不为未来做代码结构化；
> 但**构建真实世界应用时，写干净、模块化、可扩展的代码对其寿命至关重要**。

###### The cleaning handlers（p252）

```python
… # Other imports.
from typing import Generic, TypeVar
DocumentT = TypeVar("DocumentT", bound=Document)
CleanedDocumentT = TypeVar("CleanedDocumentT", bound=CleanedDocument)

class CleaningDataHandler(ABC, Generic[DocumentT, CleanedDocumentT]):
    @abstractmethod
    def clean(self, data_model: DocumentT) -> CleanedDocumentT:
        pass

class PostCleaningHandler(CleaningDataHandler):
    def clean(self, data_model: PostDocument) -> CleanedPostDocument:
        return CleanedPostDocument(
            id=data_model.id,
            content=clean_text(" #### ".join(data_model.content.values())),
            … # Copy the rest of the parameters from the data_model.
        )

class ArticleCleaningHandler(CleaningDataHandler):
    def clean(self, data_model: ArticleDocument) -> CleanedArticleDocument:
        valid_content = [content for content in data_model.content.values() if content]
        return CleanedArticleDocument(
            id=data_model.id,
            content=clean_text(" #### ".join(valid_content)),
            platform=data_model.platform,
            link=data_model.link,
            author_id=data_model.author_id,
            author_full_name=data_model.author_full_name,
        )

class RepositoryCleaningHandler(CleaningDataHandler):
    def clean(self, data_model: RepositoryDocument) -> CleanedRepositoryDocument:
        return CleanedRepositoryDocument(
            id=data_model.id,
            content=clean_text(" #### ".join(data_model.content.values())),
            … # Copy the rest of the parameters from the data_model.
        )
```

| 要点 | 说明 |
|---|---|
| 内容拼接 | 用 **`" #### "`** 把 `content` 字典的各段值 join 起来 |
| Article 的特殊处理 | **`valid_content = [content for content in data_model.content.values() if content]`** —— 先过滤掉空内容 |
| 清洗函数 | 所有 handler 都用 `clean_text()`。**为简单起见，本书对所有数据类别用了同一种清洗技术** |
| 生产建议 | **真实场景下应进一步优化，为每个数据类别创建不同的清洗函数**。**策略模式让这件事轻而易举**——**只需在 handler 里换掉清洗函数，就完事了** |

> [!note] `clean_text()` 的清洗步骤
> 与**第 5 章 "Creating an instruction dataset" 一节**讨论的清洗步骤相同（原文为避免重复不在此展开）。
> 关键动机：**运营化 ML 系统之后，所有用于微调的清洗后数据都将从逻辑特征平台访问，使其成为访问数据的 single source of truth**。

###### The chunking handlers（p254）

```python
… # Other imports.
from typing import Generic, TypeVar
CleanedDocumentT = TypeVar("CleanedDocumentT", bound=CleanedDocument)
ChunkT = TypeVar("ChunkT", bound=Chunk)

class ChunkingDataHandler(ABC, Generic[CleanedDocumentT, ChunkT]):
    @property
    def metadata(self) -> dict:
        return {
            "chunk_size": 500,
            "chunk_overlap": 50,
        }

    @abstractmethod
    def chunk(self, data_model: CleanedDocumentT) -> list[ChunkT]:
        pass
```

- **把 metadata 字典暴露成一个 property**，把分块所需的全部属性聚合到单一结构里 → **可以轻松把一切记录到 ZenML 以跟踪和调试分块逻辑**。
- handler **输入清洗后文档，返回 chunk 实体**。

```python
class ArticleChunkingHandler(ChunkingDataHandler):
    @property
    def metadata(self) -> dict:
        return {
            "min_length": 1000,
            "max_length": 1000,
        }

    def chunk(self, data_model: CleanedArticleDocument) -> list[ArticleChunk]:
        data_models_list = []
        cleaned_content = data_model.content
        chunks = chunk_article(
            cleaned_content, min_length=self.metadata["min_length"], max_length=self.metadata["max_length"]
        )
        for chunk in chunks:
            chunk_id = hashlib.md5(chunk.encode()).hexdigest()
            model = ArticleChunk(
                id=UUID(chunk_id, version=4),
                content=chunk,
                platform=data_model.platform,
                link=data_model.link,
                document_id=data_model.id,
                author_id=data_model.author_id,
                author_full_name=data_model.author_full_name,
                metadata=self.metadata,
            )
            data_models_list.append(model)
        return data_models_list
```

> [!note] chunk_id 的巧思（去重）
> **`chunk_id` 计算为 chunk 内容的 MD5 哈希** → **如果两个 chunk 内容完全相同，它们就有相同的 ID，于是可以轻松去重**。
> （注意：MD5 摘要是 128 bit，正好可以构造成 UUID v4 形式传入 `UUID(chunk_id, version=4)`。）

```python
def chunk_article(text: str, min_length: int, max_length: int) -> list[str]:
    sentences = re.split(r"(?<!\w\.\w.)(?<![A-Z][a-z]\.)(?<=[.?!])\s", text)
    extracts = []
    current_chunk = ""
    for sentence in sentences:
        sentence = sentence.strip()
        if not sentence:
            continue
        if len(current_chunk) + len(sentence) <= max_length:
            current_chunk += sentence + " "
        else:
            if len(current_chunk) >= min_length:
                extracts.append(current_chunk.strip())
            current_chunk = sentence + " "
    if len(current_chunk) >= min_length:
        extracts.append(current_chunk.strip())
    return extracts
```

**`chunk_article()` 做的两件事**：

1. **用正则找出文本里所有的句子**：查找**句点、问号或感叹号后面跟一个空格**的位置；但**避免在这些标点是缩写或首字母缩写的一部分时切分**（如 `"e.g."`、`"Dr."`）。
2. **把句子归组到一个 chunk 里，直到达到 `max_length` 上限**；当达到最大尺寸**且 chunk 大小大于允许的最小值**时，把它加入最终返回的列表。

**Post 与 Repository 的通用分块函数 `chunk_text()`（两步）**：

```python
… # Other imports.
from langchain.text_splitter import RecursiveCharacterTextSplitter
from llm_engineering.application.networks import EmbeddingModelSingleton

def chunk_text(text: str, chunk_size: int = 500, chunk_overlap: int = 50) -> list[str]:
    character_splitter = RecursiveCharacterTextSplitter(separators=["\n\n"], chunk_size=chunk_size, chunk_overlap=0)
    text_split_by_characters = character_splitter.split_text(text)
    token_splitter = SentenceTransformersTokenTextSplitter(
        chunk_overlap=chunk_overlap,
        tokens_per_chunk=embedding_model.max_input_length,
        model_name=embedding_model.model_id,
    )
    chunks_by_tokens = []
    for section in text_split_by_characters:
        chunks_by_tokens.extend(token_splitter.split_text(section))
    return chunks_by_tokens
```

| 步骤 | 说明 |
|---|---|
| **① `RecursiveCharacterTextSplitter`（LangChain）** | 按给定分隔符或 chunk size 切分。**用分隔符先尝试找文本里的段落；如果没有段落或段落太长，就按给定的 chunk size 切** |
| **② `SentenceTransformersTokenTextSplitter`** | 确保 **chunk 不超过嵌入模型的最大输入长度**，所以把上面产生的 chunk 再过一遍这个 splitter，它**会考虑模型的最大输入长度**。**`chunk_overlap` 逻辑只在确认 chunk 足够小之后才应用** |

> [!warning] 原文笔误标注
> 原书 p258 代码与正文写作 **`SenteceTransformersTokenTextSplitter`**（缺一个 `n`），正确拼写应为 **`SentenceTransformersTokenTextSplitter`**。此处按原文记录并标注。

###### The embedding handlers（p259）

- **与前面两个 handler 家族略有不同**：**`EmbeddingDataHandler()` 接口里包含了大部分逻辑**。
- 原因：**调用嵌入模型时，我们希望尽可能把多的样本 batch 起来以优化推理过程**。**在 GPU 上跑模型时，batch 内的样本是独立且并行处理的** → **通过 batch 化 chunk，可以把推理过程优化 10 倍甚至更多**（取决于 batch size 与硬件）。

```python
… # Other imports.
from typing import Generic, TypeVar, cast
from llm_engineering.application.networks import EmbeddingModelSingleton

ChunkT = TypeVar("ChunkT", bound=Chunk)
EmbeddedChunkT = TypeVar("EmbeddedChunkT", bound=EmbeddedChunk)
embedding_model = EmbeddingModelSingleton()

class EmbeddingDataHandler(ABC, Generic[ChunkT, EmbeddedChunkT]):
    """
    Abstract class for all embedding data handlers.
    All data transformations logic for the embedding step is done here.
    """
    def embed(self, data_model: ChunkT) -> EmbeddedChunkT:
        return self.embed_batch([data_model])[0]

    def embed_batch(self, data_model: list[ChunkT]) -> list[EmbeddedChunkT]:
        embedding_model_input = [data_model.content for data_model in data_model]
        embeddings = embedding_model(embedding_model_input, to_list=True)
        embedded_chunk = [
            self.map_model(data_model, cast(list[float], embedding))
            for data_model, embedding in zip(data_model, embeddings)
        ]
        return embedded_chunk

    @abstractmethod
    def map_model(self, data_model: ChunkT, embedding: list[float]) -> EmbeddedChunkT:
        pass
```

- 提供了 `embed()`（**在单个数据点上跑推理**）与 `embed_batch()`（**批量**）。**`embed_batch()` 把 chunk 文档的 content 收集成 list → 交给嵌入模型 → 把结果映射成 embedded chunk 领域实体**。
- **映射通过 `map_model()` 抽象方法完成，必须为每个数据类别定制。**

```python
class ArticleEmbeddingHandler(EmbeddingDataHandler):
    def map_model(self, data_model: ArticleChunk, embedding: list[float]) -> EmbeddedArticleChunk:
        return EmbeddedArticleChunk(
            id=data_model.id,
            content=data_model.content,
            embedding=embedding,
            platform=data_model.platform,
            link=data_model.link,
            document_id=data_model.document_id,
            author_id=data_model.author_id,
            author_full_name=data_model.author_full_name,
            metadata={
                "embedding_model_id": embedding_model.model_id,
                "embedding_size": embedding_model.embedding_size,
                "max_input_length": embedding_model.max_input_length,
            },
        )
```

**`EmbeddingModelSingleton()`（包装器 + 单例）**：

```python
from sentence_transformers.SentenceTransformer import SentenceTransformer
from llm_engineering.settings import settings
from .base import SingletonMeta

class EmbeddingModelSingleton(metaclass=SingletonMeta):
    def __init__(
        self,
        model_id: str = settings.TEXT_EMBEDDING_MODEL_ID,
        device: str = settings.RAG_MODEL_DEVICE,
        cache_dir: Optional[Path] = None,
    ) -> None:
        self._model_id = model_id
        self._device = device
        self._model = SentenceTransformer(
            self._model_id,
            device=self._device,
            cache_folder=str(cache_dir) if cache_dir else None,
        )
        self._model.eval()

    @property
    def model_id(self) -> str:
        return self._model_id

    @cached_property
    def embedding_size(self) -> int:
        dummy_embedding = self._model.encode("")
        return dummy_embedding.shape[0]

    @property
    def max_input_length(self) -> int:
        return self._model.max_seq_length

    @property
    def tokenizer(self) -> AutoTokenizer:
        return self._model.tokenizer

    def __call__(
        self, input_text: str | list[str], to_list: bool = True
    ) -> NDArray[np.float32] | list[float] | list[list[float]]:
        try:
            embeddings = self._model.encode(input_text)
        except Exception:
            logger.error(f"Error generating embeddings for {self._model_id}: {input_text}")
            return [] if to_list else np.array([])
        if to_list:
            embeddings = embeddings.tolist()
        return embeddings
```

> [!note] 两个设计点（必背）
> 1. **包装第三方包是好实践**：它是 **`SentenceTransformer` 之上的 wrapper**。**当你想换第三方工具时，只需改 wrapper 的内部逻辑，不用动整个代码库**。
>    **`SentenceTransformer` 用 `Settings` 里定义的 `model_id` 初始化** → **只改配置文件就能快速测试多个嵌入模型，不用改代码**。
>    → 所以作者**根本不坚持推荐某个具体嵌入模型**——**这随你的用例、数据、硬件、延迟不断变化**；**写一个可快速配置的通用类，你就能实验多个模型直到找到最合适的**。
> 2. **Singleton（单例）模式**（https://refactoring.guru/design-patterns/singleton）：创建型模式，确保**一个类只有一个实例**并提供**全局访问点**。
>    **对 ML 模型特别合适**：**通过单例把模型只加载进内存一次，之后可以在代码库任何地方使用**；否则你**可能每次用都加载一次、或加载多次，导致内存问题**。
>    **另一个便利**：像 `embedding_size` 这种**需要对嵌入模型做一次 dummy forward pass 才能知道输出尺寸**的属性——**作为单例，这个 forward pass 只做一次，之后程序运行期间都可直接访问**。

#### Summary（p263）

- 从 RAG 的软性介绍与"为什么/何时用"开始 → 理解**嵌入与向量库**（任何 RAG 系统的基石）→ **高级 RAG**（为什么需要、RAG 的哪些部分可优化、面向文本数据的流行技术）→ 应用到 **LLM Twin RAG 特征管道的架构设计**（批式 vs 流式、**CDC** 模式简介）→ 逐步实现（**ZenML 编排、领域实体设计、OVM 模块、abstract factory + strategy 模式实现的模块化可扩展层**）。
- **本章只实现了 ingestion 管道**——标准 RAG 应用的一个组件。**第 9 章将完成 RAG 系统：实现检索与生成组件并集成进推理管道。**
- **下一章（第 5 章）：用我们收集到的数据生成自定义数据集，并用它微调 LLM。**

#### References（p264）

| 主题 | 参考 |
|---|---|
| BERT | Kenton, J.D.M.W.C. & Toutanova, L.K. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. NAACL-HLT |
| RoBERTa | Liu, Y. (2019). RoBERTa: A Robustly Optimized BERT Pretraining Approach. arXiv:1907.11692 |
| Word2Vec | Mikolov, T. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781 |
| GloVe | Pennington, J., Socher, R., & Manning, C. (2014). GloVe: Global Vectors for Word Representation. EMNLP, pp. 1532-1543 |
| ResNet | He, K., Zhang, X., Ren, S. & Sun, J. (2016). Deep Residual Learning for Image Recognition. CVPR, pp. 770-778 |
| CLIP | Radford, A. et al. (2021). Learning Transferable Visual Models From Natural Language Supervision. ICML, pp. 8748-8763. PMLR |
| CDC | Confluent. What is Change Data Capture (CDC)? https://www.confluent.io/en-gb/learn/change-data-capture/ |
| Singleton | Refactoring.Guru. https://refactoring.guru/design-patterns/singleton |
| Strategy | Refactoring.Guru. https://refactoring.guru/design-patterns/strategy |
| Abstract Factory | Refactoring.Guru. https://refactoring.guru/design-patterns/abstract-factory |
| 向量库入门 | Schwaber-Cohen, R. What is a Vector Database & How Does it Work? https://www.pinecone.io/learn/vector-database/ |
| 高级 RAG | Monigatti, L. (2024-02-19). Advanced RAG: From Theory to LlamaIndex Implementation. https://towardsdatascience.com/advanced-retrieval-augmented-generation-from-theory-to-llamaindex-implementation-4de1464a9930 |
| RAG 调优 12 策 | Monigatti, L. (2023-12-06). A Guide on 12 Tuning Strategies for Production-Ready RAG Applications. https://towardsdatascience.com/a-guide-on-12-tuning-strategies-for-production-ready-rag-applications-7ca646833439 |
| RAG 路由 | Maameri, S. (2024-05-10). Routing in RAG-Driven Applications. https://towardsdatascience.com/routing-in-rag-driven-applications-a685460a7220 |

---

## 第三部分 微调与对齐（第 5-7 章）

### 第 5 章 Supervised Fine-Tuning（p268）

> [!abstract] 本章主线
> **SFT = 在"指令-答案对"构成的小数据集上重训预训练模型**，把只会做 next-token prediction 的 **base model** 变成**能回答问题、能遵循指令的助手**。
> 全章两块：**① 指令数据集怎么造**（通用框架 + 数据量 + 策展 + 规则过滤 + 去重 + 去污染 + 质量评估 + 探查 + 生成 + 增强 + 实战用 GPT-4o-mini 造 3,335 对）；**② SFT 技术怎么选**（full / [[LoRA]] / [[QLoRA]] + 训练超参 + Unsloth 实战微调 Llama 3.1 8B）。

**SFT 的两个主要目的**：

1. **教会模型理解并遵循特定的 chat 格式**，有效地把它变成一个**对话式智能体**；
2. 让模型**把广博的知识库适配到目标任务或专业领域**上表现卓越。

**SFT 的重要性**：**弥合"模型的通用语言理解"与"它的实际效用"之间的鸿沟**。通过让模型接触期望的输入-输出模式样例，SFT **塑造 LLM 的行为使其对齐特定目标**——无论是任务完成（摘要、翻译）还是领域专长（医疗、法律）。这种量身定制的方式**不仅提升模型在目标领域的表现，还提升其遵循指令、生成更相关更连贯回答的能力**。

#### Creating an instruction dataset（p268）

> [!warning] 关键认知
> **在大多数用例中，创建指令数据集是微调过程中最难的部分。**
> 原因：① 大多数用例能关联到原始文本，但**天然的"指令-答案对"很罕见**，必须把原始文本转换成同时含指令和答案的格式；② **数据质量至关重要**，因此**大量时间被投入在人工逐条检查与验证上**。

> [!info] 建议复习原书图表：第 269 页 - 图 5.1 Overview of the post-training data pipeline
> 核心结论：后训练数据管道是一条**多阶段流水线**（策展 → 过滤 → 去重 → 去污染 → 质量评估 → 探查 → 生成 → 增强）；
> **每个阶段都是可选的优化机会，可以按用例挑选最相关的阶段与技术**。

##### General framework（p268）

**定义**：指令数据集 = **成对的 instructions 与 answers**。**instruction 是模型的输入**（微调时用作上下文），**answer 是模型的期望输出**。
**微调时你可以选择"在指令+答案上训练"或"只在答案上训练"**。

- 指令-答案对**遵循某种模板**。有些模板（如 **Alpaca**）引入额外字段 **input** 和 **system**，**二者都可视为 instruction 字段的子字段**：
  - **input**：模型完成该指令所需的数据
  - **system**：**引导模型总体行为的 meta-prompt**

**SlimOrca 数据集样例**（表 5.1，p269）：

| 字段 | 内容 |
|---|---|
| **System** | You are a helpful assistant, who always provide explanation. Think like you are answering to a five year old. |
| **Instruction** | Concepts: building, shop, town / Write a sentence that includes all these words. |
| **Output** | In our little town, there is a shop inside a big building where people go to buy their favorite toys and candies. |

- 解读：**system 字段用来定义模型的特定行为**（乐于助人、总是给解释、像对五岁小孩说话那样作答）；**instruction 字段提供必要数据（概念）+ 任务（造句）**；**output 字段是期望答案**——**它不一定是唯一正确答案，但代表一个高质量回答**。

**高质量数据的三个维度**（必背）：

| 维度 | 定义 |
|---|---|
| **Accuracy（准确性）** | 样本的**事实正确性与相关性**。在指令数据集语境下 = **确保回答不仅事实准确，而且与对应指令相关**。高准确性对训练出能提供可靠可信信息的模型至关重要 |
| **Diversity（多样性）** | 数据集应**覆盖广泛的用例**，涵盖部署后的 LLM 可能遇到的查询与任务。多样性应**跨越主题、上下文、文本长度与写作风格**。→ **以有代表性的方式采样数据，模型才能发展出稳健的指令遵循能力** |
| **Complexity（复杂性）** | **琐碎或过度简单的样本对提升 LLM 能力几乎没用**。数据集应包含**复杂的、多步推理的问题和有挑战性的任务**，去推模型预期能处理的边界 |

##### Data quantity（p270）

- **Hugging Face Hub 上有大量指令数据集**（通用型或面向特定任务/领域）。**做新用例时，去找相关的开源数据集来用是有益的**——尤其当**你的样本数太少（例如少于 1,000）**需要补充高质量数据时。

| 模型类型 | 样本量参考 |
|---|---|
| **大模型**（约 700 亿参数） | 低至 **1,000 条高质量样本**即可（见 **LIMA 论文**） |
| **小模型**（约 70 亿参数） | **不适用**——小模型**需要更多样本，光是学会正确的 chat 模板就需要更多数据** |

> [!warning] 质量永远是关键
> **无论规模如何，数据质量都是关键因素，而且样本越多总是越好。**
> 计算"理想的样本数"很难，因为**数据质量与模型规模都会有巨大影响**。

**工业界与开源社区的实际数字**：

| 类别 | 代表 | 样本量 |
|---|---|---|
| **通用型**（企业） | 01-ai 的 **Yi** | **< 10,000** |
| **通用型**（企业） | Meta 的 **Llama 3**（整个微调流程含偏好对齐） | **10,000,000（1,000 万）** |
| **通用型**（开源社区） | **OpenHermes**、**Dolphin** | 约 **1,000,000（100 万）** |
| **推荐值**（通用型 instruct 模型） | — | **至少 100 万条样本** |

**Task-specific vs Domain-specific**（两类专用微调）：

| 维度 | **Task-specific（任务特定）** | **Domain-specific（领域特定）** |
|---|---|---|
| 目标 | 在**某个特定功能**上表现出色：翻译、摘要、情感分析 | 给 LLM **注入专业知识**，熟悉特定领域的**词汇与语言模式** |
| 典型领域 | 单任务 | 医疗、法律、金融、电商、工程、酒店服务 |
| 所需数据量 | **100 ~ 100,000 条**（更易管理） | **差异极大**——医疗、法律这类**技术语料极其庞大**的领域可能需要**和通用微调一样多**的数据；电商、酒店服务这类可能**更接近任务特定的量级** |
| 模型规模 | **可用更小模型**（典型 < 80 亿参数），因为聚焦单任务 | — |
| 优势 | **资源有限时很有吸引力**；即使模型小也能高效表现 | — |

> [!note] 领域数据量的两个决定因素
> 1. **领域的"大小"** —— 即其**专业知识与词汇的广度**；
> 2. **该领域在模型预训练数据中的代表性** —— **在原始训练数据里被充分表示的领域需要更少的微调；越专业或越欠表示的领域需要越庞大的数据集**。
>
> 难点：**即使是开源 LLM，许多预训练数据集也是闭源的**，因此**必须靠有根据的猜测来判断其构成**（例如 30% 代码、20% 数学）。

##### Data curation（p271）

| 类型 | 策展方式 |
|---|---|
| **Task-specific** | 从现有数据集收集期望任务的样例，或新建。例如为摘要模型收集**原文-摘要对**，为翻译模型收集**不同语言的句子** |
| **Domain-specific** | 更有挑战。**通常需要与主题专家（SME）合作**来收集并验证相关文本、研究论文、技术文档等领域内容；有时需要**与拥有大量专业信息库的机构合作**。**此类数据的质量与相关性至关重要**，因为它直接影响模型理解与生成目标领域内容的能力 |

> [!tip] few-shot prompting 是微调的替代方案
> **少样本提示已成为微调的替代策略，尤其对任务特定应用**。它**利用大型强模型的能力，在输入提示里给出几个期望任务的示例**。
> **虽然它在所有场景下都不能替代微调**（例如**你想学习一个新领域时**），但**它是把模型适配到新任务的高效方式，无需大量额外训练**。

> [!note] 边界模糊
> 实践中**任务特定与领域特定的界限有时会模糊**。例如一个为**医疗诊断**微调的模型，既可以说是任务特定（聚焦诊断），也可以说是领域特定（专精医学知识）。
> **关键是理解微调过程的主要目标，并据此调整方法。**

到此应有一批适配用例的数据集；**下一步是通过以下四件事提升样本质量**：**rule-based filtering（规则过滤）、data deduplication（去重）、data decontamination（去污染）、data quality evaluation（质量评估）**。

##### Rule-based filtering（p272）

**定义**：一种**依赖显式、预定义规则**来评估与过滤数据样本的系统化数据质量控制方法；规则通常针对常见质量问题设计，从简单检查到复杂逻辑操作不等。**主要目标是通过移除不符合特定标准的样本来维持高数据质量**。

| 技术 | 机制 | 要点 |
|---|---|---|
| **Length filtering（长度过滤）** | 为数据集中回答的**可接受长度设定阈值** | **极短的回答往往缺乏足够信息而没意义，过长的可能含无关或冗余内容**。**合适的长度阈值随具体任务与领域差异显著**（生成简洁摘要的数据集最大阈值更低，详细解释的更高） |
| **Keyword exclusion（关键词排除）** | 建一份与低质量/不当内容关联的**关键词或短语列表**，过滤掉含这些词的样本 | 列表可含**明显低质指标**（脏话、垃圾信息相关词），也含**领域特定词**（可能表示无关/跑题内容）。例：专业写作助手数据集里**排除含俚语或非正式表达的样本**（与预期语调风格不符） |
| **Format checking（格式检查）** | 确保**所有样本都符合预期格式**，保持一致性并便于下游处理 | 对**含结构化数据或遵循特定格式要求**的数据集推荐。对**代码样本、JSON 结构或其他格式化文本**尤其重要。例：编程指令与解答数据集里，**验证代码样本语法正确、遵循指定风格指南** |

**优点**：① **速度快、效率高，可快速应用于海量数据，高度可扩展**；② **规则应用一致，统一对待数据，减少人为错误与偏见**；③ **过滤标准显式定义 → 透明、可解释，便于理解、审计与调整**；④ **可自动化 → 减少人工干预，支持持续的数据质量监控**。

> [!warning] 规则过滤的四个局限
> 1. **预定义规则可能缺乏捕捉语言与上下文全部复杂性所需的细微度** → 可能**移除有效但不寻常的样本**；
> 2. 规则的**二元性（pass/fail）**未必契合语言与指令质量的细微性质；
> 3. **随着数据模式与质量标准演进，规则需要定期评审与更新**；
> 4. **设计不良的规则可能无意中引入或放大数据集中的偏见**。

##### Data deduplication（p273）

**为什么要去重**：**数据集多样性对训练出能泛化到新的未见数据的模型至关重要**。含重复或近似重复会导致：

| 问题 | 说明 |
|---|---|
| **Overfitting** | 模型**记住具体样本**而不是学通用模式 |
| **Biased performance** | 过度表示的数据点**把模型表现带偏**向某些类型的输入 |
| **Inefficient training** | 冗余数据**增加训练时间却不带来额外有价值信息** |
| **Inflated evaluation metrics** | 测试集里的重复数据**导致过于乐观的性能估计** |

**两类去重**：

| 类型 | 机制 | 局限 |
|---|---|---|
| **Exact deduplication（精确去重）** | 三步：**data normalization**（标准化格式，如转小写）→ **hash generation**（用 **MD5 或 SHA-256** 为每个条目生成唯一哈希）→ **duplicate removal**（比较哈希找匹配并移除，每种只留一个） | **对完全相同条目有效，但检测不出近似重复或语义相似内容** |
| **Fuzzy deduplication（模糊去重）** —— **MinHash** 最流行 | **为每个数据项生成紧凑的表示（签名）**，作为捕捉数据本质同时**大幅降维的指纹**。实践中：**把数据项（如文本文档）转成 shingle 集合 → 对集合施加多个哈希函数 → 选取最小哈希值构成签名向量**；再用 **Jaccard 相似度**等度量比较签名，高效识别近似重复。**相比其他模糊技术，它在保持高准确度的同时显著降低计算复杂度** | — |
| **Semantic similarity（语义相似）** | 用 NLP 技术把词或整个样本转成向量表示。**词嵌入模型 Word2Vec / GloVe / FastText** 把单词转成稠密向量；**需要上下文感知表示时用 BERT、sentence transformers 或 cross-encoders** 为整个句子/文档生成嵌入。再用**余弦相似度或欧氏距离**比较，**相似度高于预设阈值的样本视为重复** | 大数据集可配合**聚类**（**K-means、DBSCAN、层次聚类**）组织向量空间，识别出代表语义相似内容的簇；**每个簇内保留一个代表样本，其余标记为重复** |

##### Data decontamination（p274）

**定义**：**确保训练数据集不含与评估/测试集完全相同或高度相似的样本**的过程。对**保证模型评估质量、防止过拟合或记忆测试数据**很重要。

- 复用去重技术：**① 精确匹配**（哈希函数或直接字符串比较）移除与评估集相同的训练样本；**② 近似重复检测**（**MinHash**，或**基于 n-gram / 嵌入计算相似度分数**）移除非常相似但非完全相同的样本。

> [!tip] 简易做法（原文推荐）
> **在去重阶段把你的评估集加进指令数据集**。此时**要确保只从指令数据集中移除样本**（实现方式有多种：只过滤掉首个重复项、记录评估样本的索引等）。
> **理想情况下可以把评估集自动加进去重阶段，从而完全自动化这个过程**——**如果你要迭代多个版本的自定义基准，这尤其高效**。

- 另一层面：**过滤掉可能源自与评估数据相同来源的样本**——检查**重叠短语、相似句子结构或共同 metadata**；实践者也会用 **provenance tracking（溯源）**来识别并排除已知被用在评估集里的特定来源数据。

##### Data quality evaluation（p275）

- 传统方法：**人工标注**——**准确度高但资源密集**。
- 为可扩展性问题发展出的 ML 方法：**LLM-as-a-judge、reward models、为质量预测训练的分类器**。

**① LLM-as-a-judge**：**提示 LLM 评估每个样本的质量**。因**灵活、易用**而流行，但也有挑战：

| 要点 | 说明 |
|---|---|
| 模型选择 | **不同 LLM 在不同任务上表现水平不同**，且**它们的评估往往与非专家的评估更接近**。→ **领域特定数据集上，你可能想用领域特定模型，而不是更强的通用 LLM** |
| 比较式 vs 绝对式 | **比较式评估（"答案 A 是否比答案 B 好？"）通常优于绝对打分（"给答案 A 打 1~4 分"）**，但**二者在充分的提示工程下都能规模化使用** |
| 实践建议 | **在一个有代表性的子集上迭代不同提示，人工验证回答质量** |

**表 5.2 的 LLM-as-a-judge 提示词模板**（p275-276）：

```
Instruction
You are a data quality evaluator. Your goal is to assess an instruction and its corresponding answer,
determining how effectively the answer addresses the given task.
In your evaluation, you will provide feedback detailing the strengths and weaknesses of the answer,
followed by a score on a scale of 1 to 4.
A score of 1 means that the answer is terrible and irrelevant to the instruction.
A score of 2 means that the answer is not helpful and misses important aspects of the instruction.
A score of 3 means that the answer is helpful but could be improved in terms of relevance, accuracy,
and depth.
A score of 4 means that the answer is excellent and fully addresses the task.
Provide your evaluation as follows:

Feedback: (strengths and weaknesses you find relevant)
Score: (number between 1 and 4)
```

> [!warning] LLM-as-a-judge 的三种已知偏见 + 缓解手段（必背）
> 1. **Position bias（位置偏见）** —— 在**比较式打分中，LLM judge 偏爱第一个答案**。→ **随机化 A/B 答案的顺序**。
> 2. **偏爱长答案**（和人类一样）。→ **对绝对打分应用长度归一化（length normalization）技术**。
> 3. **Intra-model favoritism（模型内偏爱）** —— **judge 偏爱同一家族的模型**（例如 GPT-4o 偏爱 GPT-4 和 GPT-4o mini）。→ **使用多个模型而不是单个**。
>
> **提升可靠性的通用策略**：**用多个 LLM 组成 jury（陪审团）以减偏并提升一致性**；**用一组较小的 LLM 组成 jury 还能降低成本、提升准确度并缓解模型内偏爱**。
> 对聊天机器人这类特定应用，**建议追求 LLM judge 与人工评估者之间约 80% 的一致率**；同时**推荐简单的评分量表（配 few-shot prompting）与任务特定基准**，以保证评估的相关性与可解释性。

**② Reward models**：**复用 LLM 做数据质量评估的另一种方式**。"reward model" 一词来自 [[RLHF]]（见第 6 章）。

- 广义定义：**接收一个（指令, 答案）对并输出一个分数的模型**。
- 构造：**在 decoder-only 架构（如 Gemma 或 Llama）之上加一个 linear head**，然后**用强化学习或传统微调**为此目的训练。
- 例子（图 5.3，p276）：**`RLHFlow/ArmoRM-Llama3-8B-v0.1`** —— 在 **Llama 3 8B** 之上加 **regression 与 gating 层**，**输出多个分数以针对特定维度**：**helpfulness、correctness、coherence、complexity、verbosity** → **实现更细粒度的数据质量评估**。
- 选型资源：**AI2 的 RewardBench 排行榜**（Hugging Face 上 `allenai/reward-bench`）——**聚合了各类 reward model（generative、classifiers、DPO 等）**，在**一组精选的 chosen/rejected 答案**上评估。虽然该任务与指令数据质量不直接相关，但**是寻找"能区分好答案与坏答案的模型"的好资源**。

**③ Classifiers / encoder-only models**：

- 例子：**`HuggingFaceFW/fineweb-edu-classifier`** —— 判断**网页教育价值**的分类器。本为**预训练数据的质量过滤器**设计，但**类似方法可用来规模化评估指令样本**。
- 具体做法：**在嵌入模型（`Snowflake/snowflake-arctic-embed-m`）上加一个 classification head**，**在 450,000 条由 Llama 3 70B Instruct 标注的样本上训练 20 个 epoch**。

> [!note] encoder-only 分类器的取舍
> **优点**：**模型更小、更适合分类任务**；**参数少 → 跑得更快，可扩展到数百万样本**。
> **缺点**：**不如更大的模型准确，尤其在需要捕捉细微差别的复杂推理任务上**。
> **在小规模场景下，encoder-only 模型仍很有价值**——用于**过滤离群点**，或作为**需要更快处理的自动化数据管道**的一环。

##### Data exploration（p277）

**定义**：一个**持续的过程**，要求实践者**熟悉训练数据**。包含**人工检查**与**自动分析**两方面，各自对理解数据集的特征、优势与潜在短板起关键作用。

**① Manual dataset exploration（人工探查）**：

- **虽耗时但是重要的一步**；能**揭示自动化流程可能漏掉的错误与不一致**：格式问题、数据录入错误、推理不连贯、事实不准确。提供**对数据集内容与风格的定性洞察**。
- 提效手段：**stratified sampling（分层采样，选多样样本）、systematic review（用标准清单系统评审）、collaborative review（多人评审）**。
- 工具例子（图 5.4，p278）：**Argilla** —— 用于**人工数据质量评估与探查的协作平台**。

**② Statistical analysis（统计分析）**：

- **揭示词汇多样性、潜在偏见与概念表示**。
- 工具：**NLTK 或 spaCy** 做分词与大文本量分析；**Matplotlib 或 Seaborn** 画直方图与词云。
- 收益：**洞察数据集构成、语言广度、以及可能影响模型输出的文化或上下文偏好**。

**③ Topic clustering（主题聚类）**：

- **自动把相似文档或文本片段归组，揭示数据中的潜在主题与模式**。对**理解大文本语料的内容、识别趋势、有意义地组织信息**尤其重要；**常与数据可视化结合**。
- 例子：构建一个关于各种编程语言的指令数据集（语料来自在线论坛、文档、教程）。**① 主题聚类帮你识别数据集中有哪些不同的编程语言（Python、JavaScript 等）；② 在每个语言簇内进一步识别子主题（错误处理、数据结构、Web 框架）** → **保证每种语言与子主题都有均衡的表示**。

| 工具 | 特点 |
|---|---|
| **Hugging Face 的 text-clustering** | 简单管道：**sentence transformers 嵌入 → UMAP 降维 → DBSCAN 聚类**；还能**用 LLM 自动给簇打标签**并输出可视化 |
| **Nomic Atlas**（图 5.5，p279） | 类似方法的替代方案 |
| **BunkaTopics**、**Lilac** | 类似方法 + 附加功能 |

##### Data generation（p279）

**何时需要**：**当可用的指令数据集不够时**，创建自定义数据成为必要——**对公开数据稀缺的专业应用尤其重要**；也可**用来增补数据集中欠表示的领域**。

- **人工生成或众包**：**成本高、耗时长**。
- **用 LLM 做合成数据生成**：**更高效、更可扩展**；**配合精心设计的提示工程，能以更大规模产出高质量数据**。

**流程**：通常**从准备一组精心设计的提示（有时称 taxonomy）**开始，作为生成新的多样化样例的基础。

**表 5.3 —— 原始 Alpaca 数据集的 5 条 seed prompts（p280）**：

| # | Seed instruction |
|---|---|
| 1 | Is there anything I can eat for breakfast that doesn't include eggs, yet includes protein, and has roughly 700-1000 calories? |
| 2 | What is the relation between the given pairs? Input: Night : Day :: Right : Left |
| 3 | Generate a one-sentence description for each of the following people. Input: -Barack Obama\n-Elon Musk\n- Taylor Swift |
| 4 | Describe a situation in which the given stereotype can harm you. Input: All Asians are smart! |
| 5 | Generate an appropriate subjective title for the following email: Input: "Hi [person name],\n\nI'm writing to ask you if you are happy to be a panelist in our workshop on multimodality at CVPR. The workshop will be held on June 20, 2023. \n\nBest,\n[my name]" |

> [!note] 合成数据生成的关键点
> - **生成数据的质量很大程度上取决于生成过程中使用的提示与技术**。精心制作的提示能引导 LLM 产出**多样、相关、高质量**的指令-回答对；这些提示常**包含具体指令、示例与约束**以确保生成数据符合期望格式与内容。
> - 许多管道**包含多个步骤以保证质量**：先生成一组问题/指令 → 再生成对应答案/回应；有些还**实现验证步骤**，由另一个模型或一组规则检查生成的对是否准确、相关、符合指定标准。
> - **可控属性**：**指令复杂度、回答长度、语言语调/风格、涵盖的具体主题或领域**。
> - **结构化生成**：用 **Outlines** 之类的库**遵循特定格式**也有帮助。
> - **可用来纠正偏见与填补空白**：精心设计生成过程 → 创造**更均衡、更具包容性**的数据集，代表更广泛的视角、主题与语言风格。

> [!warning] 合成数据的两大挑战
> 1. **生成的数据可能继承所用底层语言模型的偏见或错误**。→ 缓解：**人工监督、多样化提示、额外的过滤机制**。
> 2. **生成的数据必须足够多样且有挑战性**。**太简单或太重复 → 达不到训练稳健 LLM 所需的复杂度**。

##### Data augmentation（p281）

**定义**（本节语境）：**同时增加数据样本的数量与质量**的过程。与 data generation 的区别：**这一阶段我们用已有的指令样本作为输入**。
虽然可以对指令-答案对做上采样，但**数据增强主要用来提升已有样本的质量**，**聚焦于 diversity 与 complexity 两方面**。

**① Evol-Instruct（开创性方法）**：**用 LLM 把简单指令"进化"成更高质量的指令**，然后用强 LLM 为进化后的指令生成答案。两种策略：

**In-depth evolving（深度进化）—— 增强已有指令的复杂度**：

| 技术 | 说明 |
|---|---|
| **Constraints** | 给原指令**引入额外的要求或限制**，使其更难满足 |
| **Deepening** | 不用浅层问题，而是**寻找更深的问题**，要求更全面的回答 |
| **Concretizing** | 把**泛化概念替换为更具体的概念**，给指令增加细节与精确度 |
| **Increasing reasoning steps** | 修改指令以**明确要求多步推理**，促进更复杂的问题求解 |
| **Complicating input** | 给指令**加入更复杂的数据格式或结构**，如 XML、JSON 或代码片段 |

**In-breadth evolving（广度进化）**：**扩展指令数据集的多样性**——**生成受已有指令启发但全新的指令**，聚焦**创造同一领域内更稀有、更长尾的样例**。

**表 5.4 —— AutoEvol 论文（Zeng et al., 2024）的 Evol LLM 提示词**（p281-282）：

```
You are an Instruction Rewriter that rewrites the given #Instruction# into a more complex version.
Please follow the steps below to rewrite the given "#Instruction#" into a more complex version.
Step 1: Please read the "#Instruction#" carefully and list all the possible methods to make this
instruction more complex (to make it a bit harder for well-known AI assistants such as ChatGPT
and GPT4 to handle). Please do not provide methods to change the language of the instruction!
Step 2: Please create a comprehensive plan based on the #Methods List# generated in Step 1 to
make the #Instruction# more complex. The plan should include several methods from the
#Methods List#.
Step 3: Please execute the plan step by step and provide the #Rewritten Instruction#. #Rewritten
Instruction# can only add 10 to 20 words into the "#Instruction#".
Step 4: Please carefully review the #Rewritten Instruction# and identify any unreasonable parts.
Ensure that the #Rewritten Instruction# is only a more complex version of the #Instruction#. Just
provide the #Finally Rewritten Instruction# without any explanation.
Please reply strictly in the following format:
Step 1 #Methods List#:
Step 2 #Plan#:
Step 3 #Rewritten Instruction#:
Step 4 #Finally Rewritten Instruction#:
#Instruction#:
{Instruction}
```

**② UltraFeedback**：**聚焦答案质量（而非指令质量）**的创新方法。**用 AI 反馈提升模型回应的质量与多样性**。

- 与 Evol-Instruct 的区别：**UltraFeedback 用一个大规模的多样化指令池 + 多个模型**来生成广泛的回应，而 Evol-Instruct 是进化指令。
- 然后**用 GPT-4 这类先进 LLM 提供详细的批评与数值分数**，维度包括 **instruction-following、truthfulness、honesty、helpfulness**。

> [!tip] 结论
> 基于这些思路，**你可以创造自己的增强技术**来构建**更有挑战性、更多样**的指令数据集。
> **通过精炼与进化已有的指令和答案，最终的数据集能更好地训练模型处理复杂的多步任务，并提升其在更广泛应用上的表现。**

##### Creating our own instruction dataset（p282）

**两个要解决的问题**：

| 问题 | 解法 |
|---|---|
| **数据的非结构化特性** —— 我们手上是原始文本（文章），而不是指令-答案对 | **用一个 LLM 做转换**，具体是 **backtranslation + rephrasing 的组合** |
| **样本数量有限** —— 能抓到的文章数量有限，限制了指令数据集规模 | **把文章切分成 chunk，并为每个 chunk 生成 3 组指令-答案对** → **成倍增加样本数，同时保持最终数据集的多样性** |

**Backtranslation + Rephrasing 解释**：

- **Backtranslation（反向翻译）**：**把期望的答案作为输出，反过来生成它对应的指令**。
- **为什么还要 rephrasing**：**直接用一段文本（如一个段落）当答案未必合适**，所以**要把原始文本改写一下，确保输出的是格式规范、高质量的答案**；此外**可以要求模型遵循作者的写作风格**，从而贴近原段落。
- **这一过程涉及大量提示工程，但可以被自动化并规模化使用**。

**结构化生成**：

> [!warning] LLM 产出结构化输出并不可靠
> **即使给了特定的模板或指令，也无法保证模型始终遵守**。这种不一致**通常需要额外的字符串解析**来确保输出符合期望格式。
> **解法：结构化生成（structured generation）**——一种**强制 LLM 遵循预定义模板（如 JSON、pydantic 类或正则表达式）**的有效方法。
> 本章用 **OpenAI 的 JSON mode**，它**提供更稳健的方式返回合法 JSON 对象，减少大量后处理的需求**。

> [!info] 建议复习原书图表：第 283 页 - 图 5.6 Synthetic data generation pipeline from raw text to instruction dataset
> 核心结论：**原始文章 → 清洗 → 切成 1000-2000 字符的 chunk → 每个 chunk 交给 LLM（GPT-4o-mini，JSON mode）生成 5 组指令-答案对 → 汇总成 Hugging Face 数据集**；
> 关键设计是**"反向翻译 + 改写 + 模仿作者风格"**三步合一的提示工程。

**实现（可作为 LLMOps 管道的一部分，也可作为独立脚本）**：

```bash
openai==1.37.1
datasets==2.20.0
tqdm==4.66.4
```

```python
import concurrent.futures
import json
import random
import re
from concurrent.futures import ThreadPoolExecutor
from typing import List, Tuple
from datasets import Dataset
from openai import OpenAI
from pydantic import BaseModel, Field
from tqdm.auto import tqdm
```

```python
def load_articles_from_json(file_path: str) -> Dataset:
    with open(file_path, "r") as file:
        data = json.load(file)
    return Dataset.from_dict(
        {
            "id": [item["id"] for item in data["artifact_data"]],
            "content": [item["content"] for item in data["artifact_data"]],
            "platform": [item["platform"] for item in data["artifact_data"]],
            "author_id": [item["author_id"] for item in data["artifact_data"]],
            "author_full_name": [item["author_full_name"] for item in data["artifact_data"]],
            "link": [item["link"] for item in data["artifact_data"]],
        }
    )
```

（加载后的 DataFrame 列：`id / content / platform / author_id / author_full_name / link`；示例数据作者有 **Alex Vesa（medium）** 与 **Paul Iusztin（decodingml.substack.com）**）

```python
def clean_text(text):
    text = re.sub(r"[^\w\s.,!?']", " ", text)
    text = re.sub(r"\s+", " ", text)
    return text.strip()
```

| 清洗正则 | 作用 |
|---|---|
| `[^\w\s.,!?']` → `" "` | **移除非字母数字字符，但保留撇号、句点、逗号、感叹号、问号** |
| `\s+` → `" "` | **把多个连续空白字符替换成单个空格** |
| `strip()` | **去掉首尾空白** |

```python
def extract_substrings(dataset: Dataset, min_length: int = 1000, max_length: int = 2000) -> List[str]:
    extracts = []
    sentence_pattern = r"(?<!\w\.\w.)(?<![A-Z][a-z]\.)(?<=\.|\?|\!)\s"
    for article in dataset["content"]:
        cleaned_article = clean_text(article)
        sentences = re.split(sentence_pattern, cleaned_article)
        current_chunk = ""
        for sentence in sentences:
            sentence = sentence.strip()
            if not sentence:
                continue
            if len(current_chunk) + len(sentence) <= max_length:
                current_chunk += sentence + " "
            else:
                if len(current_chunk) >= min_length:
                    extracts.append(current_chunk.strip())
                current_chunk = sentence + " "
        if len(current_chunk) >= min_length:
            extracts.append(current_chunk.strip())
    return extracts
```

> [!note] 分块策略的现实妥协
> **理想情况下你会想用标题或段落来做语义上有意义的分块**。
> 但**在我们的例子里（正如现实世界），原始数据往往很乱** —— **由于格式不规范，我们无法对每篇文章都抽取出段落或标题**。
> 于是退而求其次：**用正则抽取句子，得到 1,000 ~ 2,000 字符之间的 chunk**。**这个数值可以根据文本的信息密度来优化。**

```python
class InstructionAnswerSet:
    def __init__(self, pairs: List[Tuple[str, str]]):
        self.pairs = pairs

    @classmethod
    def from_json(cls, json_str: str) -> 'InstructionAnswerSet':
        data = json.loads(json_str)
        pairs = [(pair['instruction'], pair['answer'])
                 for pair in data['instruction_answer_pairs']]
        return cls(pairs)

    def __iter__(self):
        return iter(self.pairs)
```

```python
def generate_instruction_answer_pairs(
    extract: str, client: OpenAI
) -> List[Tuple[str, str]]:
    prompt = f"""Based on the following extract, generate five instruction-answer pairs. Each instruction \
must ask to write about a specific topic contained in the context. each answer \
must provide a relevant paragraph based on the information found in the \
context. Only use concepts from the context to generate the instructions. \
Instructions must never explicitly mention a context, a system, a course, or an extract. \
Instructions must be self-contained and general. \
Answers must imitate the writing style of the context. \
Example instruction: Explain the concept of an LLM Twin. \
Example answer: An LLM Twin is essentially an AI character that mimics your writing style, personality, and voice. \
It's designed to write just like you by incorporating these elements into a language model. \
The idea is to create a digital replica of your writing habits using advanced AI techniques. \
Provide your response in JSON format with the following structure:
{{
    "instruction_answer_pairs": [
        {{"instruction": "...", "answer": "..."}},
        ...
    ]
}}
Extract:
{extract}
"""
```

```python
    completion = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {
                "role": "system", "content": "You are a helpful assistant who \
            generates instruction-answer pairs based on the given context. \
            Provide your response in JSON format.",
            },
            {"role": "user", "content": prompt},
        ],
        response_format={"type": "json_object"},
        max_tokens=1200,
        temperature=0.7,
    )
    # Parse the structured output
    result = InstructionAnswerSet.from_json(completion.choices[0].message.content)
    # Convert to list of tuples
    return result.pairs
```

| 关键参数 | 值 / 说明 |
|---|---|
| 模型 | **gpt-4o-mini**（理由是**成本低 + 性能好**；这一步**输出被我们提供的上下文所"接地"，不需要复杂推理或高性能模型**） |
| `response_format` | `{"type": "json_object"}` —— **OpenAI JSON mode** |
| `max_tokens` | **1,200** |
| `temperature` | **0.7**（标准值，**鼓励多样化的回应**） |
| 每 chunk 生成对数 | **5** |

```python
def create_instruction_dataset(
    dataset: Dataset, client: OpenAI, num_workers: int = 4
) -> Dataset:
    extracts = extract_substrings(dataset)
    instruction_answer_pairs = []
    with concurrent.futures.ThreadPoolExecutor(max_workers=num_workers) as executor:
        futures = [executor.submit(generate_instruction_answer_pairs, extract, client)
            for extract in extracts
        ]
        for future in tqdm(concurrent.futures.as_completed(futures), total=len(futures)):
            instruction_answer_pairs.extend(future.result())
    instructions, answers = zip(*instruction_answer_pairs)
    return Dataset.from_dict(
        {"instruction": list(instructions), "output": list(answers)}
    )
```

> [!note] `num_workers = 4` 的原因
> **更高的值往往会超出 OpenAI 的速率限制，可能导致 API 请求失败或被限流。**

```python
def main(dataset_id: str) -> Dataset:
    client = OpenAI()
    # 1. Load the raw data
    raw_dataset = load_articles_from_json("cleaned_documents.json")
    print("Raw dataset:")
    print(raw_dataset.to_pandas())
    # 2. Create instruction dataset
    instruction_dataset = create_instruction_dataset(raw_dataset, client)
    print("Instruction dataset:")
    print(instruction_dataset.to_pandas())
    # 3. Train/test split and export
    filtered_dataset = instruction_dataset.train_test_split(test_size=0.1)
    filtered_dataset.push_to_hub("mlabonne/llmtwin")
    return filtered_dataset
```

**结果**：

```
Dataset({
    features: ['instruction', 'output'],
    num_rows: 3335
})
```

- **用 GPT-4o mini 跑这份原始数据的成本不到 0.5 美元。**
- 得到 **3,335 对**；数据集发布在 https://huggingface.co/datasets/mlabonne/llmtwin
- **Hugging Face Hub 提供便捷的数据集查看器**（图 5.7，p291），可用来浏览指令与答案、确认没有明显错误。**由于数据集很小，无需做全面的探查与主题聚类。**

> [!note] 本章的取舍（如实记录）
> 我们可以进一步提升这个数据集：**增加样本的多样性与复杂度**；**更高级的提示工程**（如提供期望结果的示例）可以提升生成数据质量；**质量评估**可以逐条复核并过滤低质样本。
> **但为了简洁，本章保持直截了当的做法**，更高级的方法留到第 6 章创建 preference dataset 时探索。

#### Exploring SFT and its techniques（p291）

- **SFT = 在一个由指令-答案对组成的较小数据集上重训预训练模型**。
- 目标：**把只能做 next-token prediction 的 base model 变成能回答问题、遵循指令的有用助手**。
- 也可用于：**提升 base model 的通用性能（general-purpose SFT）、灌输新知识（新语言、新领域等）、聚焦特定任务、采用特定声音（voice）**等。

##### When to fine-tune（p291）

> [!tip] 推荐路径（图 5.8，p292）
> **大多数场景建议从提示工程开始，而不是直接微调模型。**
> 1. 提示工程（**开放权重或闭源模型都可用**）——用 **few-shot prompting 或 [[RAG]]**，**大量问题都能被高效解决，无需 SFT**。
> 2. 提示工程还能让你**建立一个稳健的评估管道**，度量 **accuracy，也包括 cost 和 latency**。
> 3. **如果这些结果不满足要求**，再去探索创建指令数据集的可能性。
> 4. **如果有足够的数据，微调才成为一个选项。**

**技术之外的动机**：SFT 满足了**控制（"know your data"）与可定制性（微调出来的模型是独一无二的）**的常见需求。
**微调让开发者能创造更多样化的 LLM 交互**（如工具分析、内容审核、额外上下文），而不是只在聊天机器人外面包一层应用。

> [!note] 托管微调服务
> 本书聚焦开放权重模型，但**多家 LLM 提供商提供自动化微调服务**。虽然**它们不如自己管理微调管道那样可控、可定制**，但在特定场景下（例如 **ML 工程资源有限**）**是可以考虑的权衡**。

> [!warning] SFT 的三大局限（必背）
> 1. **一般认为 SFT 是在"利用 base model 权重里已有的知识"并"为特定目的重新聚焦参数"** → **与预训练集所学相距太远的知识（如未知或稀有语言）难以有效学会**。
> 2. **更糟的是，一项研究表明：在新知识上微调模型会导致更频繁的幻觉。**
> 3. **根据所用 SFT 技术的不同，还有擦除 base model 已有知识的风险** —— 这个常见问题叫 **catastrophic forgetting（灾难性遗忘）**。

##### Instruction dataset formats（p292）

**存储方式**：每个样本表示为一个 Python dict，**key 是 prompt 类型（system / instruction / output），value 是实际文本**。三种最标准的格式：**Alpaca、ShareGPT、OpenAI**。

> [!info] 建议复习原书图表：第 293 页 - 表 5.5 Examples of instruction data storage format
> 核心结论：**Alpaca 适合单轮（一条指令 + 一个答案）；ShareGPT / OpenAI 用"消息字典列表"能表示任意长的多轮对话**；
> **单轮 vs 多轮的选择直接决定存储类型，取决于最终用例。**

| 名称 | JSONL 格式 |
|---|---|
| **Alpaca** | `{"instruction": "...", "input": "...", "output": "..."}` 或 `{"instruction": "...", "output": "..."}` |
| **ShareGPT** | `{"conversations": [{"from": "...", "value": "..."}, …]}` |
| **OpenAI** | `{"conversations": [{"role": "...", "content": "..."}, …]}` |
| **OASST** | `{"INSTRUCTION": "...", "RESPONSE": "..."}` |
| **Raw text** | `{"text": "..."}` |

- **Alpaca 的 `input` key 是可选的**；**只有当它存在时，它的内容才会被追加到 `instruction` 的内容后面**。
- **为什么表里还有 "raw text"**：**为了说明 SFT 与预训练并无本质区别**。**如果你选择在原始文本上重训模型，这种微调通常叫 "continual pre-training（持续预训练）"。**
- **我们在上一节创建的数据集有两列（`instruction` 与 `output`），对应 Alpaca 格式。**
  **Alpaca 对单轮指令与答案足够，但因此也局限于一条指令一个答案。**
  **要处理对话（多条指令与答案），ShareGPT 或 OpenAI 这类格式更合适**——**把每条消息作为字典存在列表里，就能在每个样本里表示任意长的对话**。

##### Chat templates（p293）

**定义**：从数据集格式解析出指令-答案对之后，我们要**用 chat template 把它们结构化**。chat template **提供统一的方式把指令与答案呈现给模型**，通常还**包含特殊词元来标识消息的开始/结束，或标识消息的作者**。

> [!warning] 关键规则
> **由于 base model 并非为遵循指令而设计，它们没有 chat template。这意味着微调 base model 时你可以任选模板。**
> **但如果你想微调一个 instruct 模型（不推荐），你必须使用同一个模板，否则可能降低性能。**

**ChatML 模板**（开源社区流行，源自 OpenAI）：只加两个特殊词元 **`<|im_start|>` 与 `<|im_end|>`** 来标识谁在说话。

```
<|im_start|>system
You are a helpful assistant, who always provide explanation. Think like you are answering to a five year old.
<|im_start|>user
Concepts: building, shop, town
Write a sentence that includes all these words.<|im_end|>
<|im_start|>assistant
In our little town, there is a shop inside a big building where people go to buy their favorite toys and candies.
```

- 仍是三个不同部分：**system、user、assistant**。**每部分以 `<|im_start|>` 开始、以 `<|im_end|>` 结束**；**当前说话者用一个字符串（如 "system"）标识，而不是特殊词元**。
- **这个确切的字符串才会被分词，并在微调时用作模型输入。**

> [!note] 训练时 vs 推理时
> **推理时我们无法提供期望答案**。此时只提供 system 与 user 部分，并通过**追加 `<|im_start|>assistant\n`** 来提示模型作答。
> **因为模型是用这个模板微调的，它理解接下来的词元应该是一个与用户指令相关、并被 system 提示引导的答案。**
> **这正是微调模型获得指令遵循能力的方式。**

> [!warning] chat template 最常见的坑
> **每一个空格与换行都极其重要**。**增加或删除任何字符都会导致错误的分词，从而负面影响模型性能。**
> 因此**推荐使用可靠的模板实现，如 Transformers 库里实现的 Jinja 模板**。**Jinja 支持循环与条件，使得同一个模板可以同时用于训练与推理（`add_generation_prompt`）**。

**表 5.7 —— 常见 chat template 示例**（p294-295）：

| 名称 | Jinja 模板（示例） |
|---|---|
| **Alpaca** | `### Instruction: What is the capital of France?`<br>`### Response: The capital of France is Paris.<EOS>` |
| **ChatML** | `<\|im_start\|>user`<br>`What is the capital of France?<\|im_end\|>`<br>`<\|im_start\|>assistant`<br>`The capital of France is Paris.<\|im_end\|>` |
| **Llama 3** | `<\|begin_of_text\|><\|start_header_id\|>user<\|end_header_id\|>`<br>`What is the capital of France?<\|eot_id\|><\|start_header_id\|>assistant<\|end_header_id\|>`<br>`The capital of France is Paris.<\|eot_id\|>` |
| **Phi-3** | `<\|user\|>`<br>`What is the capital of France?<\|end\|>`<br>`<\|assistant\|>`<br>`The capital of France is Paris.<\|end\|>` |
| **Gemma** | `<bos><start_of_turn>user`<br>`What is the capital of France?<end_of_turn>`<br>`<start_of_turn>model`<br>`The capital of France is Paris.<end_of_turn>` |

> [!note] 注意：**Alpaca 既是"指令数据集格式"的名字，也是"chat template"的名字**（表 5.7 里的 Alpaca 是模板）。

##### Parameter-efficient fine-tuning techniques（p295）

**SFT 已收敛到三种主要技术**：**full fine-tuning、[[LoRA]]、QLoRA**。

> [!info] 建议复习原书图表：第 295 页 - 图 5.9 Architectural differences of the three main SFT techniques at the module level
> 核心结论：三者的差别在**模块层级**——full FT 训练全部参数；LoRA 冻结主干、旁路插入低秩矩阵；QLoRA 进一步把主干量化到 4-bit NF4。

###### Full fine-tuning（p295）

- **定义**：最直接的 SFT 技术，**重训 base model 中的每一个参数**。
- **训练目标与预训练一样是 next-token prediction** → **所以前面讨论的数据集结构可被视为"持续预训练"与"全量微调"的主要区别**。
- **通常给出最好的结果，但需要大量算力。**

**显存估算（单 GPU 最简情形）**：

> [!note] 原文此处给出的内存估算公式在文本抽取中丢失（应为"参数 + 梯度 + 优化器状态 + 激活"的求和式），以下按正文分项数据还原：

| 组成 | 定义 | 每参数开销 |
|---|---|---|
| **Parameters（参数）** | 神经网络内可学习的权重与偏置。在 LLM 中主要是**注意力机制、前馈层、嵌入层的权重** | **4 字节/参数（FP32）** 或 **2 字节/参数（FP16/BF16）** |
| **Gradients（梯度）** | 损失函数对每个模型参数的偏导数，指示每个参数应调整多少以最小化损失。训练时通过反向传播为每个参数计算，用于更新参数 | **4 字节/参数** |
| **Optimizer states（优化器状态）** | Adam / AdamW 等算法维护的额外值，通常包括**每个参数的历史梯度与其平方梯度的运行平均**，用于为每个参数自适应学习率、更有效地在损失地形中导航。例：**Adam 每参数维护两个额外值（momentum 与 variance）** | **8 字节/参数（Adam 优化器）** |
| **Activations（激活）** | 前向传播中每层神经网络的中间输出。对 Transformer 类模型包括**注意力、前馈层、归一化层的输出**。**必须保留在内存中以便在反向传播中计算梯度**（除非使用激活检查点） | **可变，但在小 batch size 下通常可忽略** |

> [!note] 基线结论（必背）
> **基线 = 每参数 16 字节**（4 + 4 + 8）。
> - **7B 模型 → 112 GB VRAM**
> - **70B 模型 → 1,120 GB VRAM**
>
> **但这常常是低估的**，因为**没有计入激活、临时缓冲区以及各种训练技术带来的额外开销**。

**降低显存的技术**：

| 技术 | 作用 |
|---|---|
| **Model parallelism（模型并行）** | 把负载分散到多张 GPU（**会带来一些开销**） |
| **Gradient accumulation（梯度累积）** | **在不按比例增加显存的前提下获得更大的有效 batch size** |
| **Memory-efficient optimizers（如 8-bit Adam）** | **减小优化器状态的占用** |
| **Activation checkpointing（激活检查点）** | **用计算换显存：重新计算某些激活** |

- **组合使用可显著降显存。例如混合精度 + 模型并行可能把成本降到约每参数 14-15 字节（相比 16 字节基线）。但即便如此，大模型的需求依然可观。**

> [!warning] 全量微调的破坏性
> **全量微调直接修改预训练权重，这使它天然具有破坏性。如果训练表现不符合预期，它可能擦除先前的知识与技能 —— 这一现象被称为 catastrophic forgetting（灾难性遗忘）。**
> **持续预训练也会发生同样现象**，这使得这类技术整体更难使用。
> **由于这种额外复杂度与高算力需求，创建任务与领域特定模型时通常更偏好参数高效技术。**

###### LoRA（p296）

**定义**：[[LoRA]]（Low-Rank Adaptation）是一种**参数高效**的 LLM 微调技术，为解决适配巨型神经网络的算力挑战而开发，**迅速成为 LLM 微调的基石技术**。

**主要目的**：**让 LLM 微调所需的算力大幅降低**。实现方式是**引入可训练的低秩矩阵**来修改模型行为，**而不改变其原始参数**。

| 优势 |
|---|
| **训练时显存占用大幅降低** |
| **微调过程更快** |
| **保留预训练模型权重（非破坏性）** |
| **通过换 LoRA 权重就能高效切换任务** |

**核心机制 —— 低秩分解**：**不直接修改原始权重矩阵 $W$，而是引入两个更小的矩阵 $A$ 和 $B$，由它们共同构成对 $W$ 的一个低秩更新。**

> [!info] 建议复习原书图表：第 297 页 - 图 5.10 LoRA adds the two trainable matrices A and B and keeps the pre-trained weights W frozen
> 核心结论：**预训练权重 $W$ 冻结不动，旁路只训练 $A$（降维）与 $B$（升维）**；$A$、$B$ 的维度被选成**其乘积与 $W$ 同形但秩低得多**。
>
> 数学表示（**原文公式在文本抽取中丢失**，按正文"Here, $W$ is the original weight matrix, $A$ and $B$ are the LoRA matrices, and $W'$ is the effective weight matrix used during inference"还原）：
> $$W' = W + BA$$
> 其中 $W \in \mathbb{R}^{d \times k}$，$B \in \mathbb{R}^{d \times r}$，$A \in \mathbb{R}^{r \times k}$，$r \ll \min(d,k)$。

- **训练期间原始权重 $W$ 保持冻结，只有 $A$ 与 $B$ 被更新** → **极大减少可训练参数数量 → 显著节省显存并加快训练**。

**两个超参数**：

| 超参 | 说明 |
|---|---|
| **Rank $r$** | **决定 LoRA 矩阵的大小**。**常见的起点是 16**，但**某些场景下 256 也表现良好**。**更大的 rank 可能捕捉更多样的任务，但可能导致过拟合** |
| **Alpha $\alpha$** | **应用于 LoRA 更新的缩放因子**。实践中**按 $\frac{\alpha}{r}$ 的因子更新冻结权重** → **所以常见启发式是把 $\alpha$ 设为 $r$ 的两倍，等价于对 LoRA 更新施加 2 倍的缩放**。**出现过拟合或欠拟合时可实验不同比例** |

- **可选**：**加一个 dropout 层防止过拟合**。**dropout 率通常设在 0 ~ 0.1 之间，作为可选的正则化因子，会略微降低训练速度。**

**目标模块（target modules）**：

| 类别 | 具体模块 |
|---|---|
| **最初聚焦**（注意力机制） | **Query（Q）** 与 **Value（V）** 矩阵 |
| **实验证明有益的扩展** | **Key（K）矩阵**、注意力里的 **Output projection（O）层**、注意力层之间的 **Feed-forward / MLP 块**、**Linear 输出层** |

> [!warning] 权衡
> **增加被 LoRA 适配的模块数量，也会增加可训练参数数量，进而增加显存需求。**

**实测数字（必背）**：

| 指标 | 数值 |
|---|---|
| **7B 模型单 GPU 微调显存** | **低至 14 ~ 18 GB VRAM**（取决于具体配置） |
| **对比全量微调** | 全量微调通常需要**多张高端 GPU** |
| **Llama 3 8B，所有模块都作为 target、rank = 16** | **可训练 LoRA 参数仅 4,200 万 / 80 亿 = 0.5196%** |

> [!note] 质量与部署
> - **在质量上，LoRA 能达到与全量微调相当、有时甚至更好的结果。**
> - **多组 LoRA 权重可以针对不同任务或领域组合**，实现**无需重训的灵活部署与任务切换**。
> - 专门做多 LoRA 服务的项目：**LoRAX**；**Hugging Face 的 TGI（Text Generation Inference）与 Nvidia NIM（Inference Microservices）也支持这一特性。**

###### QLoRA（p298）

**定义**（Dettmers 等提出）：[[QLoRA]] 是一种**把量化技术与 LoRA 结合**的 LLM 微调方法，**让开发者能在相对较小、广泛可得的 GPU 上微调模型**。

| 机制 | 说明 |
|---|---|
| **4-bit NormalFloat（NF4）量化** | **把 base model 参数量化到自定义的 NF4 数据类型**，显著减少显存 |
| **低秩 adapter** | 与 LoRA 一样，**只引入小的可训练低秩矩阵（adapters）到特定层；训练时只更新这些 adapter，原始权重不变** |
| **Double quantization（双重量化）** | **对量化常数本身再做量化**，进一步降低显存 |
| **Paged optimizers（分页优化器）** | **利用 Nvidia 的统一内存（unified memory）特性来管理训练期间的内存峰值** |

**量化收益（必背数字）**：

| 指标 | LoRA | QLoRA | 变化 |
|---|---|---|---|
| **7B 模型初始化时峰值显存** | 14 GB | **9.1 GB** | **降低 35%** |
| **7B 模型微调时峰值显存** | 15.6 GB | **9.3 GB** | **降低 40%** |
| **总体峰值 GPU 显存** | — | — | **相比 LoRA 最多降低 75%** |
| **训练时间** | 基准 | **慢约 30%** | 代价 |
| **模型性能** | 基准 | **仅有微小差异** | 代价 |

> [!tip] 选型结论
> **QLoRA 在"显存受限是首要顾虑"时特别有益** —— 例如处理非常大的模型、或在 GPU 显存有限的硬件上。
> **但如果训练速度至关重要且显存充足，LoRA 可能是更优选择。**
> **QLoRA 与 LoRA 的抉择应基于项目的具体需求、可用硬件，以及在显存占用、训练速度、模型性能之间的平衡。**

##### Training parameters（p299）

###### Learning rate and scheduler（p299）

- **学习率是最重要的超参数**，控制训练期间模型参数被更新的幅度。
- **典型范围：从非常小的 1e-6 到较大的 1e-3。Transformer 模型常见的起点约为 1e-5。**

| 取值 | 后果 |
|---|---|
| **太低** | **训练进展缓慢，可能卡在次优解** |
| **太高** | **训练可能不稳定或发散，导致表现不佳** |

- **学习率调度器**在训练过程中调整学习率：**通常以较高学习率开始以实现快速初期进展，然后在后期逐渐降低以更精细地调整模型**。

| 调度器 | 行为 |
|---|---|
| **Linear** | 随时间**稳定地**降低学习率 |
| **Cosine** | 遵循**余弦曲线**——**起初下降较慢，接近训练末尾下降更快** |

- 例子：**从 3e-4 开始，在训练过程中降到 1e-7**。
- **常见做法：warmup 期（例如总步数的 5%）学习率从 0 升到初始值，随后剩下 95% 的步数做衰减。** → **帮助稳定早期训练，并在模型收敛时允许更精细的更新。**
- **一般而言，linear 与 cosine 调度器提供同等水平的性能。**

###### Batch size（p299）

- **batch size 决定模型权重更新前处理的样本数。LLM 微调的典型范围是 1 ~ 32，常见值为 1、2、4、8、16。**

| 方向 | 影响 |
|---|---|
| **更大** | **梯度估计更稳定**，且**能提升训练速度**（因为它是对整个数据集真实梯度的更好近似）；但**需要更多显存**（在 VRAM 较小的 GPU 上是限制因素）。例：**batch size 16 在 24GB 显存的高端 GPU 上表现良好，而 8GB 的小 GPU 可能只能承受 2 或 4** |
| **更小** | 显存友好 |

**Gradient accumulation（梯度累积）**：**用较小的 mini-batch 执行多次前向+反向传播，在这些步上累积梯度，然后才对模型参数应用一次更新。**

> [!note] 有效 batch size 公式
> $$\text{effective batch size} = \text{batch size per device} \times \text{number of devices} \times \text{gradient accumulation steps}$$
> 例：**2 张 GPU、每张处理 4 个样本、4 个梯度累积步 → 有效 batch size = 4 × 2 × 4 = 32。**

- **梯度累积步数典型范围：1（不累积）到 8 或 16**，取决于期望的有效 batch size 与可用算力。
- **权衡：更多的累积步数允许更大的有效 batch size，但增加每次更新所需的时间。**

###### Maximum length and packing（p300）

- **最大序列长度决定模型能处理的最长输入。典型设在 512 ~ 4,096 词元之间，但可高达 128,000 或更多**（取决于任务与可用 GPU 显存）。
  - 例：**2,048 词元对许多语言生成任务很常见；[[RAG]] 应用可能用到 8,192 或更多。**
- **超过该限制的输入序列会被截断**：**截断可发生在序列开头（left truncation）或结尾（right truncation）**。
  - 例：**最大长度 1,024 时，一个 1,500 词元的输入会被去掉 476 个词元。**
- **该参数直接影响 batch size 与显存**：**batch size 12 + max length 1,024 = 12,288 词元；同样的 batch size 配 max length 512 则只有 6,144 词元。**

**Packing（打包）**：**最大化每个训练 batch 的利用率**——**不把一个样本分配到一个 batch，而是把多个较小样本合并进同一个 batch**，有效增加每次迭代处理的数据量。

- 例：**最大序列长度 1,024，但很多样本只有 200-300 词元 → packing 可能让你在每个 batch 槽位里塞进 3-4 个样本。**
- **对含大量短序列的数据集，能显著提升训练效率。**

> [!warning] packing 的实现要点
> **packing 需要谨慎实现，以确保模型的注意力不会跨样本。这通常通过注意力掩码实现——阻止模型关注同一打包序列中来自不同样本的词元。**

###### Number of epochs（p301）

- **LLM 微调的典型范围是 1 ~ 10 个 epoch，许多成功实验用 2 ~ 5 个。**
- 最优值取决于**任务复杂度、数据集大小、模型架构**。

| 方向 | 后果 |
|---|---|
| **太少** | **欠拟合** |
| **太多** | [[过拟合]] |

- 例子：**在大数据集上微调小模型可能 1-3 个 epoch 就够；在小数据集上微调大模型可能 5-10 个 epoch 有益。**
- **建议：训练期间监控验证集表现，并在模型性能停滞或下降时实施 early stopping（早停）** → **动态决定最优 epoch 数并防止过拟合**。

###### Optimizers（p301）

| 优化器 | 说明 |
|---|---|
| **AdamW（强烈推荐，尤其 8-bit 版本）** | **8-bit AdamW 的表现与 32-bit 版本相当，但占用更少 GPU 显存（但不会提升训练速度）**。AdamW **把自适应学习率与权重衰减正则化结合**，通常带来更好的训练稳定性与模型性能 |
| **AdaFactor** | 为显存效率设计，**无需显式调学习率就能工作**，在资源受限环境中有用；**但在所有情况下未必能匹配 AdamW 的表现** |
| **Paged optimizers（如 paged AdamW 8-bit）** | 面向**极大模型或有限 GPU 显存**，**通过卸载到 CPU RAM 进一步降低显存占用** |
| **adamw_torch**（非量化） | **如果显存允许且追求极致性能，可能是最佳选择** |

###### Weight decay（p301）

- **机制：给损失函数加上"大权重的惩罚"，鼓励模型学习更简单、更具泛化性的特征** → **帮助模型避免过度依赖任何单一输入特征，从而提升在未见数据上的表现**。
- **典型取值 0.01 ~ 0.1，0.01 是常见起点**（例如用 AdamW 时可设 0.01）。

| 取值 | 后果 |
|---|---|
| **太高** | **阻碍学习，使模型难以捕捉数据中的重要模式** |
| **太低** | **正则化不足** |

###### Gradient checkpointing（p302）

- **机制：只存储前向传播中生成的中间激活的一个子集，从而降低训练期间的显存消耗。**
- 背景：标准训练流程**保留所有中间激活以便在反向传播时计算梯度**；但**对 LLM 这类极深网络，这种方法很快因硬件限制（尤其显存小的 GPU）而变得不切实际**。
- 解法：**在网络的特定层有选择地保存激活；未保存激活的层，在反向传播需要计算梯度时重新计算（recompute）。**
- **权衡：显著降低显存需求，但因需要重算部分激活而可能增加总体计算时间。**

#### Fine-tuning in practice（p302）

**基座模型选型的三个主要参数**：

| 参数 | 说明 |
|---|---|
| **License** | **有些模型许可证只允许非商业用途**，如果为公司做微调就是个问题。**自定义许可证在该领域很常见**，例如**针对"达到一定用户数的公司"** |
| **Budget** | **参数量更小（< 10B）的模型微调与推理部署都便宜得多**——因为**它们能跑在更便宜的 GPU 上，且每秒能处理更多词元** |
| **Performance** | **在通用基准、或更好的是在与最终用例相关的领域/任务特定基准上评估 base model**，这至关重要——**确保模型具备微调后能胜任目标任务所需的能力** |

**本书选择**：**Llama 3.1 8B**（Meta 发布的开放权重模型）

| 理由 | 说明 |
|---|---|
| 许可证 | **"Llama 3.1 Community License Agreement"，允许商业使用** |
| 规模 | **8B 参数，小到能装进大多数 GPU** |
| 性能 | **相比竞品达到很高水平**（可用 **Open LLM Leaderboard** 与 model card 里的其他基准验证） |

**推荐工具库**：

| 库 | 说明 |
|---|---|
| **TRL** | Hugging Face 创建并维护，用 SFT 与偏好对齐训练 LLM。**流行、可靠，算法上往往最与时俱进**。**支持单 GPU 与多 GPU（FSDP 与 DeepSpeed）** |
| **Axolotl** | Wing Lian 创建，**用可复用的 YAML 配置文件简化 LLM 微调**。**基于 TRL，但含许多附加功能**（如**自动合并各种格式存储的数据集**）。**支持单/多 GPU（FSDP 与 DeepSpeed）** |
| **Unsloth** | Daniel 与 Michael Han 创建，**用自定义 kernel 加速训练（2-5 倍）并降低显存（最多 80%）**。**基于 TRL**，提供许多实用工具（如**自动把模型转成 GGUF 量化格式**）。**写作时仅支持单 GPU 设置** |

> [!note] 本书用 **Unsloth**（为最大化效率）。代码**既可作 LLMOps 管道的一部分，也可作为独立脚本**；可在 **SageMaker、云 GPU（Lambda Labs、RunPod）、Google Colab** 等多种环境执行。**作者在不同 GPU 上测试过：A40、A100、L4。**
> 安装建议：**直接从本书 GitHub 仓库（https://github.com/PacktPublishing/LLM-Engineering）或 Unsloth 仓库（https://github.com/unslothai/unsloth）安装**，因为**安装步骤会定期更新以解决潜在的依赖冲突**。

```bash
# .env
HF_TOKEN = YOUR_API_KEY      # Hugging Face：访问 gated model + 上传微调模型
COMET_API_KEY = YOUR_API_KEY # Comet ML：实验跟踪
```

```python
import os
import torch
from trl import SFTTrainer
from datasets import load_dataset, concatenate_datasets
from transformers import TrainingArguments, TextStreamer
from unsloth import FastLanguageModel
```

```python
max_seq_length = 2048
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="meta-llama/Meta-Llama-3.1-8B",
    max_seq_length=max_seq_length,
    load_in_4bit=False,   # False = LoRA；True = QLoRA（量化预训练权重）
)
```

> [!note] LoRA vs QLoRA 的开关
> **`load_in_4bit` 参数表明我们要用 QLoRA（量化的预训练权重）还是 LoRA。**
> **本例用 LoRA（因为训练更快、质量更高），但如果不满足 VRAM 要求，可以轻松切换到 QLoRA。**

```python
model = FastLanguageModel.get_peft_model(
    model,
    r=32,
    lora_alpha=32,
    lora_dropout=0,
    target_modules=["q_proj", "k_proj", "v_proj", "up_proj", "down_proj", "o_proj", "gate_proj"],
)
```

| 超参 | 取值与理由 |
|---|---|
| `r=32` | **rank 32 足够大到能模仿写作风格并从指令样本中复制知识**；**如果结果不理想可提高到 64 或 128** |
| `lora_alpha=32` | — |
| `lora_dropout=0` | **无 dropout**（配合 bias=False）**以加快训练** |
| `target_modules` | **target 所有线性层以最大化微调质量** |

```python
dataset1 = load_dataset("mlabonne/llmtwin")
dataset2 = load_dataset("mlabonne/FineTome-Alpaca-100k", split="train[:10000]")
dataset = concatenate_datasets([dataset1, dataset2])
```

> [!warning] 为什么要上采样（upsample）
> **`llmtwin` 数据集样本不多（3,000 条），这会让模型可能无法正确学会 chat template。**
> 解法：**用一个高质量的通用数据集 FineTome 上采样它**——**FineTome 是用 fineweb-edu-classifier 过滤 arcee-ai/The-Tome 得到的版本**。
> **本书不用它的 100,000 条，而是只取 train split 的前 10,000 条**，然后**把两个数据集合并成最终集**。

```python
alpaca_template = """Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:
{}

### Response:
{}"""

EOS_TOKEN = tokenizer.eos_token
dataset = dataset.map(format_samples, batched=True, remove_columns=dataset.column_names)
```

> [!note] 为什么用 Alpaca 模板 + 必须手动加 EOS
> **为方便起见用 Alpaca 模板——它不需要额外的词元，因此更不容易出错（但相比 ChatML 可能略微影响性能）。**
> **必须手动在每条消息末尾加上句尾（EOS）词元以确保模型学会输出它。否则模型会一直生成答案、永不停下。**

```python
dataset = dataset.train_test_split(test_size=0.05)   # 训练 95% / 测试 5%
```

```python
trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset["train"],
    eval_dataset=dataset["test"],
    dataset_text_field="text",
    max_seq_length=max_seq_length,
    dataset_num_proc=2,
    packing=True,
    args=TrainingArguments(
        learning_rate=3e-4,
        lr_scheduler_type="linear",
        per_device_train_batch_size=2,
        gradient_accumulation_steps=8,
        num_train_epochs=3,
        fp16=not is_bfloat16_supported(),
        bf16=is_bfloat16_supported(),
        logging_steps=1,
        optim="adamw_8bit",
        weight_decay=0.01,
        warmup_steps=10,
        output_dir="output",
        report_to="comet_ml",
        seed=0,
    ),
)
trainer.train()
```

| 超参 | 值 | 备注 |
|---|---|---|
| `learning_rate` | **3e-4** | 配 **linear** 调度器 |
| `max_seq_length` | **2,048** | — |
| `num_train_epochs` | **3** | — |
| `per_device_train_batch_size` | **2** | — |
| `gradient_accumulation_steps` | **8** | → **有效 batch size = 16** |
| `optim` | **adamw_8bit** | — |
| `weight_decay` | **0.01** | — |
| `warmup_steps` | **10** | — |
| `packing` | **True** | — |
| `fp16 / bf16` | 按 GPU 是否支持 bfloat16 自动选择 | — |
| `report_to` | **"comet_ml"** | 实验跟踪 |

- **训练耗时：在合并后的数据集上训练可能要几小时。例如在 A100 GPU 上需要 50 分钟。**

```python
FastLanguageModel.for_inference(model)
message = alpaca_prompt.format("Write a paragraph to introduce supervised fine-tuning.", "")
inputs = tokenizer([message], return_tensors="pt").to("cuda")
text_streamer = TextStreamer(tokenizer)
_ = model.generate(**inputs, streamer=text_streamer, max_new_tokens=256, use_cache=True)
```

- **快速测试的目的不是正式评估微调模型，而是确保没有与分词器或 chat template 相关的明显错误。**
- **注意传入一个空答案，以在用户指令末尾追加 assistant 头（`### Response:`）——这迫使模型去"回答"指令而不是"续写"它。**
- 输出示例：`Supervised fine-tuning is a method used to enhance a language model by providing it with a curated set of examples that align its responses with human expectations, thereby improving its accuracy and relevance. The goal is...` —— **正确且符合 Alpaca chat template 的格式。**

```python
model.save_pretrained_merged("model", tokenizer, save_method="merged_16bit")
model.push_to_hub_merged("mlabonne/TwinLlama-3.1-8B", tokenizer, save_method="merged_16bit")
```

> [!info] 建议复习原书图表：第 307 页 - 图 5.11 Four monitored metrics during fine-tuning in Comet ML
> 核心结论：训练期间要监控的四个指标中，**training loss / eval loss / gradient norm** 三个最关键；
> 图 5.11 的 loss 曲线里**能看到三个明显的阶段，对应我们的 3 个 epoch**。

**三个必须监控的指标**：

| 指标 | 说明与判读 |
|---|---|
| **Training loss** | 衡量模型在它被训练的任务上的表现。**loss 应平均持续下降，表明性能在改善**。**我们期望训练初期快速下降，随后是长平台期**。**loss 出现尖峰或持续上升是训练失败的迹象** → 此时应**检查数据质量、分词器问题，并调整学习率与 batch size 等参数** |
| **Validation loss** | 用验证集而非训练集衡量 loss。**拟合良好的模型通常表现为训练与验证 loss 都下降并最终稳定，两者之间有小间隙** —— **这个间隙应尽可能小，但必然存在**（模型在训练数据上总会略好）。**如果训练 loss 持续下降而验证 loss 开始上升 → 过拟合的迹象**；**若两条曲线都在相对高的 loss 值上保持平坦 → 欠拟合**。**loss 值没有通用的"推荐范围"**（取决于具体问题与损失函数），**应关注的是两条曲线的收敛与稳定**。图 5.11 的 eval_loss **在第 340 步有轻微上升，尚可接受，但可能表明模型开始过拟合** |
| **Gradient norm** | 表示训练期间梯度向量的量级。**梯度范数过大可能指示训练不稳定（如过拟合），尤其当伴随训练与验证 loss 发散时**；**稳定或下降的梯度范数通常意味着模型正在收敛到局部最优**。缓解手段：**gradient clipping（梯度裁剪）——为梯度范数设定一个最大阈值，有效限制参数更新的幅度** |

> [!tip] 实践建议
> **尝试不同学习率并基于最小 loss 选最佳模型很有意思。但注意这只是真实评估的代理指标**——真实评估见下一章（第 7 章）。

> [!warning] 原文笔误标注
> p307 原文写 "In Figure **4.11** (eval_loss), we see a slight increase at step 340"，本章对应的应为 **图 5.11**。

#### Summary（p308）

- 理论与实践两方面覆盖了 LLM 微调的核心。
- **考察了指令数据管道，以及如何创建高质量数据集——从策展到增强。管道的每一阶段都提供优化机会，尤其在质量评估、数据生成与增强方面。这一灵活管道可通过挑选最相关的阶段与技术来适配你的用例。**
- **把该框架应用到第 3 章的真实数据上，用 LLM 把原始文本转成指令-答案对。**
- 然后探索 SFT 技术：**SFT 的优劣分析、用 chat template 存储与解析指令数据集的方法、三种主要 SFT 技术（full / LoRA / QLoRA）概述**，并**基于显存占用、训练效率与输出质量对三者做了比较**。
- 最后实战：**在自定义指令数据集上微调 Llama 3.1 8B**，突出成功微调的关键步骤与实现细节。
- **下一章：用偏好对齐技术创建 TwinLlama-3.1-8B 的新版本 —— 生成一个含 chosen 与 rejected 答案的新数据集，用来校准我们期望模型给出的答案类型。**

#### References（p308）

| 主题 | 参考 |
|---|---|
| Alpaca | Tahori, Gulrajani, Zhang, Dubois, et al. "Alpaca: A Strong, Replicable Instruction-Following Model". https://crfm.stanford.edu/2023/03/13/alpaca.html |
| Orca | Subhabrata Mukherjee et al. "Orca: Progressive Learning from Complex Explanation Traces of GPT-4." arXiv:2306.02707 |
| OpenOrca | Wing Lian, Bleys Goodson, Eugene Pentland, Austin Cook, Chanvichet Vong and "Teknium". "Open-Orca/OpenOrca". https://huggingface.co/datasets/Open-Orca/OpenOrca |
| AutoEvol | Weihao Zeng et al. "Automatic Instruction Evolving for Large Language Models." arXiv:2406.00770 |
| **LIMA** | Chunting Zhou et al. "LIMA: Less Is More for Alignment." arXiv:2305.11206 |
| Yi | 01.AI. "Yi: Open Foundation Models by 01.AI." arXiv:2403.04652 |
| 微调显存 | Alex Birch. "LLM finetuning memory requirements." https://blog.scottlogic.com/2023/11/24/llm-mem.html |
| Transformer 数学 | Quentin Anthony et al. "Transformer Math 101." https://blog.eleuther.ai/transformer-math/ |
| LoRA | Edward J. Hu et al. "LoRA: Low-Rank Adaptation of Large Language Models." arXiv:2106.09685 |
| QLoRA | Tim Dettmers et al. "QLoRA: Efficient Finetuning of Quantized LLMs." arXiv:2305.14314 |

---

### 第 6 章 Fine-Tuning with Preference Alignment（p310）

> [!abstract] 本章主线
> **SFT 的短板：难以捕捉人类偏好的细微之处，以及模型可能遇到的长尾交互。** → 发展出 **preference alignment（偏好对齐）**。
> 本章聚焦 **DPO（Direct Preference Optimization）**：**先造 preference dataset（instruction + chosen + rejected 三元组），再用 DPO 把第 5 章的 TwinLlama-3.1-8B 对齐**。
> 全书最有意思的工程洞察：**本项目要模仿的写作风格（非正式、博客腔）与 DPO "天然倾向正式语言"的倾向相冲突** —— 所以必须**"外科手术式"地用 DPO**：**极低学习率（2e-6）、1 个 epoch、更大的 beta（0.5）**。

> [!note] 动机（原文表述）
> **SFT 一直是让 LLM 适配特定任务的关键，但 SFT 难以捕捉人类偏好的细微差别，以及模型可能遇到的交互长尾。**
> **偏好对齐通过把直接的人类或 AI 反馈纳入训练过程来弥补 SFT 的不足**，使模型**对人类偏好有更细致的理解**，尤其在**简单监督学习力有不逮的复杂场景**。

> [!info] 建议复习原书图表：第 312 页 - 图 6.1 Overview of the post-training data pipeline
> 核心结论：**preference 数据管道与 instruction 数据管道共用同一套阶段**（数据策展 → 去重 → 去污染 → 质量评估 → 探查 → 生成 → 增强）；
> **本章只讲两个差异最大的阶段：data generation 与 evaluation。**

#### Understanding preference datasets（p311）

**原则与第 5 章的指令数据集相同**：**最大化样本的 accuracy、diversity、complexity**，并**遵循同样的阶段**（图 6.1）。

##### Preference data（p312）

**为什么 preference dataset 缺乏标准化**：**不同训练算法的数据需求各不相同**。
**preference data = 针对给定指令的一组回答，由人类或语言模型排序**。

**DPO 数据集的结构**（表 6.1，p312）——**很直接：每条指令配一个 preferred answer（chosen）和一个 rejected answer**。目标是**训练模型生成 preferred 回答而不是 rejected 回答**。

| 字段 | 内容（来自 `mlabonne/orpo-dpo-mix-40k`） |
|---|---|
| **Instruction** | Tell me a joke about octopuses. |
| **Chosen answer** | Why don't octopuses play cards in casinos? Because they can't count past eight. |
| **Rejected answer** | How many tickles does it take to make an octopus laugh? Ten tickles. |

> [!note] 核心洞察：rejected 回答与 chosen 同等重要
> **没有 rejected 回答，这个数据集就只是一个简单的 instruction set。**
> **rejected 回答代表我们想要从模型中消除的行为。** 这提供了**极大的灵活性**，让 preference 数据集能用在很多场景。

**相比只用 SFT，preference 数据集更有益的六类场景**（必背）：

| 场景 | 为什么 preference 更好 |
|---|---|
| **Chatbots（聊天机器人）** | 回答质量常取决于**自然度、吸引力、上下文恰当性**等主观因素。preference 数据集让模型**通过比较"更好的"与"更差的"回答来学习这些细微之处**；**简单 SFT 可能无法捕捉"在给定上下文中是什么让一个回答优于另一个"的微妙差别** |
| **Content moderation（内容审核）** | 判断内容是否得当/违规常涉及**微妙的判断**。preference 数据集**通过比较"可接受"与"不可接受"的内容样例帮助模型区分边界情形**；**比通过 SFT 做二分类更有效**，因为它**帮助模型理解审核决策背后的推理** |
| **Summarization（摘要）** | 摘要质量取决于**简洁性、相关性、连贯性**。用 preference 数据集，模型能学会生成**人类觉得更有用、更有信息量**的摘要；**简单 SFT 可能产生技术上正确但人类读者不那么偏好的摘要** |
| **Code generation（代码生成）** | **常有多个正确解，但有些更高效/更易读/遵循更好的实践**。preference 数据集能帮助模型学习**代码质量的质性方面**——**这些是简单基于正确性的 SFT 捕捉不到的** |
| **Creative writing（创意写作）** | 输出质量**高度主观且多面**。preference 数据集能**比指令数据集更好地捕捉人类对风格、创造力、情感冲击的判断**（后者可能更聚焦技术正确性或对提示的遵循） |
| **Translation（翻译）** | **BLEU 等传统指标能测准确性，但不总能捕捉流畅度与自然度**。preference 数据集能帮助模型产出**母语者更偏好的翻译**，即使多个翻译在技术上都是正确的 |

> [!warning] 存储格式差异
> **与指令数据集不同，preference 数据集没有 Alpaca 或 ShareGPT 这样的标准化存储格式。**
> 大多数遵循类似表 6.1 的结构：**instruction 一列、preferred answer 一列、rejected answer 一列**。
> **多轮对话在偏好对齐中不常见** —— **写作时，主流微调库都不支持多轮对话，通常只抽取对话中的第一条或最后一条消息。**

##### Data quantity（p315）

**DPO 数据集通常比指令数据集需要更少的样本就能显著影响模型行为。**

- 与指令数据集一样，**所需样本数取决于模型规模与任务复杂度**：**更大的模型样本效率更高，因此需要更少数据；复杂任务需要更多样例**。**数据质量依然关键，且大量的 preference 对比对通常是有益的**。

| 规模 | 用途 | 样本量 |
|---|---|---|
| **通用对齐**（LLM 提供商用来提升微调模型的整体表现） | 通用 | **数百万样本**。Nvidia、Meta 等大厂**正收敛到相似的后训练管道：多轮偏好对齐 + 大量使用合成数据** |
| **开源社区**（较小规模） | 增强模型表现 | **10,000 ~ 100,000 样本**。已被证明**不仅能提升基准分数，还能在合并（merging）、剪枝（pruning）及其他修改之后"治愈网络（healing networks）"** |
| **任务特定对齐**（修改写作风格、拒绝某些指令等） | 单一功能 | **100 ~ 10,000 个 preference 对**（取决于任务复杂度） |

> [!note] 一个只需极少样本的例子
> **让模型声明"它不是由 OpenAI、Meta 或其他 LLM 提供商训练的"**：**rejected 答案是那些声称其他来源的回答，chosen 答案是模型正确说明"它是由你训练的"的回答。**
> **这个任务用一个 200 ~ 500 对的相对小数据集就足够了。**

> [!tip] DPO 相对 SFT 的一个特性
> **一般而言，DPO 比 SFT 破坏性更小，对最终模型的影响更温和。**

##### Data generation and evaluation（p316）

**在创建 preference 数据集时，数据生成与评估是紧密相连的**：**我们先创建回答，再给它们打分，从而做出最终的数据集**。本节把两步作为一个过程来讲。

###### Generating preferences（p316）

**先看开源数据集**：数量比指令数据集少，但 Hugging Face Hub 上有高质量的 preference 数据集，可用于特定任务或补充你自己的数据集。

| 知名数据集 | 说明 |
|---|---|
| **Anthropic HH-RLHF** | 人类对**有用（helpful）与无害（harmless）** AI 回答的偏好 |
| **OpenAI Summarize from Human Feedback** | 聚焦**文章摘要** |

**四种创建方法（按"谁生成 × 谁评估"划分）**：

| 方法 | 说明 | 取舍 |
|---|---|---|
| **Human-generated, human-evaluated** | **雇人既为 prompts 创作回答，又评估这些回答的质量** | **能捕捉细微的人类偏好，对复杂任务是理想选择**；但**极其耗费资源、难以规模化** → **主要由资源雄厚的大型 AI 公司使用** |
| **Human-generated, LLM-evaluated** | **如果你已有大量人工生成的内容，这个方法会有用** | **实践中很少用，因为效率低** —— 仍需大量人工投入来生成回答，同时在 LLM 评估阶段可能丢失细微偏好 |
| **LLM-generated, human-evaluated** | **LLM 为 prompts 生成多个回答，人类对这些回答排序** | **在质量与效率之间取得良好平衡，常是首选** —— **因为人类通常更擅长评判回答，而不是从零写出回答**。能快速生成多样回答，同时有效捕捉人类偏好。**缺点：可能得不到人类可能生成的创造性或出人意料的回答** |
| **LLM-generated, LLM-evaluated** | **生成与评估都由 LLM 完成的全合成数据集** | 因**可扩展性与成本效益**而越来越常见，能**快速产出海量数据集，并随 LLM 能力提升而改善**。但**需要仔细的提示工程来保证质量与多样性，并可能延续生成 LLM 的偏见或局限** |

> [!note] 实践结论
> **人工生成的数据集昂贵、难以规模化，而且不一定质量最高。**
> **另一方面，人工评估相当有价值但难以规模化 —— 这正是大数据集受益于 LLM 评估的原因。**
> 额外考虑：**用户量大的应用可以内嵌反馈机制来提供偏好** —— **简单到点赞/点踩，也可以是有文本的深度反馈**。

> [!tip] 评估并非总是必需的：偏好可以从生成过程中自然涌现
> **有可能用一个高质量模型生成 preferred 输出，用一个较低质量或故意有缺陷的模型产出较不 preferred 的替代答案** —— 这就在 preference 数据集里创造出清晰的区分，让 AI 系统更有效地训练去识别并效仿高质量输出。
> **Hugging Face Hub 上的 `Intel/orca_dpo_pairs` 就是这个过程创建的。**
> 另一种做法：**把模型生成的输出与人类撰写的回答进行比较** —— 这能提供**模型与真实人类偏好对齐程度的洞察，并突显模型可能不足的领域**；**可用来复制某种特定风格，给模型更真实的语调**。

###### Tips for data generation（p319）

**数据生成在指令数据集与 preference 数据集之间是一致的**：**提示应被设计成鼓励模型回答的多样性与复杂性**。**通过明确要求不同的方法或风格，我们能确保输出涵盖人类偏好的多样性。**

- 例子（生成摘要）：**可以要求"简洁摘要、详细摘要、聚焦关键点的摘要"等变体** —— 这不仅产出多样化数据集，还帮助理解**不同的风格与方法如何与人类偏好对齐**。

**引入输出的可变性**：**通过调节 temperature 设置或使用其他采样方法**。

| Temperature | 效果 |
|---|---|
| **更高** | **更有创造性、更多样的回答** |
| **更低** | **更聚焦、更确定性的输出** |

> [!note] 取舍与例子
> **这创造了"多样性 vs 连贯性"的权衡，取决于你想生成什么类型的数据。**
> **生成代码需要低创造性 → 低 temperature；写文章可以高 temperature。**

**用多个 LLM 生成样本可能比只用一个更好**：**某些 LLM 在特定任务上更强，而且这种做法也增加更多变化**。流行的开源数据集 **`argilla/Capybara-Preferences`** 就用了这个方法——**把 GPT-4 与开放权重模型组合**，然后**由评估过程选出 chosen 与 rejected 答案**。

###### Evaluating preferences（p320）

- 数据评估**可由人类评分员执行，也可用 LLM 自动化**。
- **LLM 评估 = 制定详细标准 → 创建一个把这些准则清楚传达给 LLM 的提示 → 用模型选出 preferred 与 rejected 回答。**
- **比人工评分更可扩展，且能一致地应用标准**；但**质量直接取决于模型性能与所提供的准则**，**可能遗漏细微的人类偏好或文化差异**。**随着 LLM 持续改进，它们做细微判断的能力也在提升**。

**两种评估方式**：

| 方式 | 机制 | 优劣 |
|---|---|---|
| **Absolute scoring（绝对打分）** | LLM 根据预定义标准**给每个回答一个数值分数或类别评级**（如 1-5 或 poor/fair/good/excellent） | **直接，但可能在不同提示或不同评估会话之间不一致** |
| **Pairwise ranking（成对排序）** | 把两个回答呈现给 LLM，让它选更好的或排序 | **更贴近人类评估的形式，能得到更一致的结果** |

示例提示：

- 绝对打分：`"Rate the following response on a scale of 1-5 based on relevance, coherence, and helpfulness: [INSERT RESPONSE]."`
- 成对排序：`"Compare the following two responses. Which one is better in terms of relevance, coherence, and helpfulness? Response A: [INSERT RESPONSE A] Response B: [INSERT RESPONSE B]."`

> [!note] 为什么 preference 数据集更适合 pairwise ranking
> **preference 数据集的比较性质使成对排序成为理想的评估方式。**
> **这种方法通常更准确，且与人类判断的相关性高于绝对打分** —— **成对排序模仿了人类比较选项的自然方式，使人类评分员与 LLM 都更容易给出一致且有意义的评估。**

**进一步提升 pairwise ranking 准确度的两个手段**：

1. **提供一个 ground-truth 答案并使用 chain-of-thought 推理** —— **促使评估 LLM 考虑回答的多个方面并阐明其决策过程，从而得出更彻底、更有依据的评估**。
2. **当没有 ground-truth 答案时，提示 LLM 先创建一条 grading note（评分说明，即对期望答案的描述）** —— **这个技术在 LLM 对某主题知识不多的场景特别有效**，因为**它迫使模型在评估回答之前先建立清晰的评估标准**。（参考 Databricks 的 Enhancing LLM-as-a-Judge with Grading Notes）

**表 6.2 —— 用于成对排序的 LLM-as-a-judge 提示词具体示例**（p322）：

```
Instruction
You are an answer judge. Your goal is to compare answer A and
answer B. I want to know which answer does a better job of
answering the instruction in terms of relevance, accuracy,
completeness, clarity, structure, and conciseness.
Instruction: {instruction}
Answer A: {answer_a}
Answer B: {answer_b}
Explain your reasoning step by step and output the letter of the
best answer using the following structure:
Reasoning: (compare the two answers)
Best answer: (A or B)
```

**三种已知偏见 + 缓解手段**（必背）：

| 偏见 | 说明 | 缓解 |
|---|---|---|
| **Position bias** | **在相对打分中，LLM judge 倾向于偏爱先呈现的那个答案** | **在每次比较中随机化答案 A 与 B 的顺序** |
| **Length bias** | **与人类类似，LLM judge 常表现出对更长回答的偏好**，可能忽视更短、更简洁回答的质量 | **提供小样本示例，展示均衡分布的分数**（既能校准 judge 的内部打分机制，又能通过展示"短回答/来自不同模型家族的回答同样可以高质量"来同时缓解长度偏见与家族偏见） |
| **Family bias** | **LLM judge 可能偏爱由它自己或同家族模型生成的回答**——可能源于语言模式或知识库的相似性 | 同上 + **用多个模型组成 jury（陪审团）而不是依赖单个 LLM judge** |

> [!note] Jury 的价值
> **多模型方法有助于抵消任何单一模型中可能存在的个体偏见，从而得到更全面、更准确的回答评估。**

#### Creating our own preference dataset（p324）

**动机**：我们的模型**目前能写机器学习相关主题的段落，但不具备与原作者相同的写作风格**。这是偏好对齐的典型用例——**我们想改变模型的"声音（voice）"，使其紧密模仿源数据**。

> [!warning] 一个关键的经验性观察（必背）
> **实验上，DPO 往往会让模型变得更冗长（verbose），并推动它们使用非常正式的语言。**
> 因此**训练必须"外科手术式地（surgically）"使用 DPO 以避开这个陷阱，转而采用这些博客文章那种不那么正式的风格。**

**设计**：**chosen 答案是从文本中抽取的片段（extracts），rejected 答案由模型生成**。实现方式是**修改第 5 章生成指令数据集的代码**。

> [!info] 建议复习原书图表：第 325 页 - 图 6.2 Synthetic data generation pipeline from raw text to preference dataset
> 核心结论：**原始文章 → 清洗 → 1000-2000 字符 chunk → GPT-4o-mini（JSON mode）生成三元组（instruction / generated_answer / extracted_answer）→ 长度过滤 + 格式过滤 → preference 数据集**；
> **巧妙点：因为文本 chunk 里就有 ground-truth 答案，所以不需要 LLM judge 这类复杂评估流程。**

- 与指令数据集的区别：**不是（instruction, answer）对，而是（instruction, answer 1, answer 2）三元组**。
- **有趣之处：我们在文本 chunk 里有 ground-truth 答案，这意味着不需要 LLM judge 之类的复杂评估流程。**
- **为保证这些抽取片段是高质量的，我们额外实现两个基于长度与标点的质量过滤器。**

```python
import concurrent.futures
import json
import re
from typing import List, Tuple
from datasets import Dataset
from openai import OpenAI
from tqdm.auto import tqdm
```

```python
class PreferenceSet:
    def __init__(self, triples: List[Tuple[str, str, str]]):
        self.triples = triples

    @classmethod
    def from_json(cls, json_str: str) -> 'PreferenceSet':
        data = json.loads(json_str)
        triples = [(triple['instruction'], triple['generated_answer'], triple['extracted_answer'])
                   for triple in data['preference_triples']]
        return cls(triples)

    def __iter__(self):
        return iter(self.triples)
```

- **`load_articles_from_json`、`clean_text`、`extract_substrings` 三个函数与第 5 章原代码保持不变。**

```python
def generate_preference_triples(extract: str, client: OpenAI) -> List[Tuple[str, str, str]]:
    prompt = f"""Based on the following extract, generate:
1. An instruction asking about a specific topic in the context.
2. A generated answer that attempts to answer the instruction.
3. An extracted answer that is a relevant excerpt directly from the context.
Instructions must be self-contained and general, without explicitly mentioning a context.
Important:
- Ensure that the extracted answer is a verbatim copy from the context.
- Do not add any ellipsis (...) or [...]  to indicate skipped text.
- If the relevant text is not continuous, use two separate triples instead.
Provide your response in JSON format with the following structure:
{{
    "preference_triples": [
        {{
            "instruction": "...",
            "generated_answer": "...",
            "extracted_answer": "..."
        }},
        ...
    ]
}}
Extract:
{extract}
"""
```

```python
    completion = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {
                "role": "system",
                "content": "You are a helpful assistant who generates preference triples based on the given context.",
            },
            {"role": "user", "content": prompt},
        ],
        response_format={"type": "json_object"},
        max_tokens=2000,       # 第 5 章是 1200，这里提高到 2000
        temperature=0.7,
    )
    result = PreferenceSet.from_json(completion.choices[0].message.content)
    return result.triples
```

**两个新增过滤函数**：

```python
def filter_short_answers(dataset: Dataset, min_length: int) -> Dataset:
    def is_long_enough(example):
        return len(example['chosen']) >= min_length
    return dataset.filter(is_long_enough)

def filter_answer_format(dataset: Dataset) -> Dataset:
    def is_valid_format(example):
        chosen = example['chosen']
        return (len(chosen) > 0 and
                chosen[0].isupper() and
                chosen[-1] in ('.', '!', '?'))
    return dataset.filter(is_valid_format)
```

| 过滤器 | 规则 | 用途 |
|---|---|---|
| `filter_short_answers` | **`len(example['chosen']) >= min_length`** | 过滤掉过短的回答 |
| `filter_answer_format` | **答案非空 + 首字母大写 + 末字符是 `.` / `!` / `?`** | 确保回答格式规范 |

> [!note] 这两个函数被用作**启发式规则过滤低质量样本**。

```python
def create_preference_dataset(dataset: Dataset, client: OpenAI) -> Dataset:
    extracts = extract_substrings(dataset)
    preference_triples = []
    with concurrent.futures.ThreadPoolExecutor(max_workers=num_workers) as executor:
        futures = [
            executor.submit(generate_preference_triples, extract, client)
            for extract in extracts
        ]
        for future in tqdm(concurrent.futures.as_completed(futures), total=len(futures)):
            preference_triples.extend(future.result())
    instructions, generated_answers, extracted_answers = zip(*preference_triples)
    return Dataset.from_dict(
        {
            "prompt": list(instructions),
            "rejected": list(generated_answers),
            "chosen": list(extracted_answers)
        }
    )
```

```python
def main(dataset_id: str) -> Dataset:
    client = OpenAI()
    # 1. Load the raw data
    raw_dataset = load_articles_from_json("cleaned_documents.json")
    print("Raw dataset:")
    print(raw_dataset.to_pandas())
    # 2. Create preference dataset
    dataset = create_preference_dataset(raw_dataset, client)
    print("Preference dataset:")
    print(dataset.to_pandas())
    # 3. Filter out samples with short answers
    dataset = filter_short_answers(dataset)
    # 4. Filter answers based on format
    dataset = filter_answer_format(dataset)
    # 5. Export
    dataset.push_to_hub(dataset_id)
    return dataset
```

**结果数字（必背）**：

| 阶段 | 样本数 |
|---|---|
| `create_preference_dataset()` 生成 | **2,970** |
| 经过滤后保留 | **1,467** |

- 最终数据集：https://huggingface.co/datasets/mlabonne/llmtwin-dpo

> [!warning] 原文表述存疑（如实标注）
> p332 原文说过滤掉的是 "answers that are too short or not properly formatted (**for example**, answers that start with an uppercase letter or end with a period, exclamation mark, or question mark)"。
> 结合上面 `filter_answer_format` 的代码（**保留**首字母大写且末字符为 `.`/`!`/`?` 的样本），这里的 "for example" 应为 **"answers that do NOT start with an uppercase letter or do NOT end with a period..."** 之误。此处按代码行为为准记录。

> [!info] 建议复习原书图表：第 332-333 页 - 图 6.3 Screenshot of the mlabonne/llmtwin-dpo preference dataset
> 核心结论：一个**捕捉了写作风格微妙差异**的例子——**两个回答都正确，但 chosen（抽取的）答案听起来稍微更随意（casual）**；
> 这正是本项目想让 DPO 学到的东西。

> [!tip] 作者的经验之谈
> **为了产出这个数据集，我们在生成数据的提示上迭代了很多次。这需要一些人工评估和实验，直到得到满意的结果。**
> **提示的质量在这个过程中是根本性的**，这就是为什么**建议你遵循类似的过程来生成自己的 preference 数据集**。

#### Preference alignment（p332）

**定义**：**preference alignment 泛指"在 preference 数据上微调模型"的各种技术**。

##### Reinforcement Learning from Human Feedback（p333）

**定义**：[[RLHF]] **把强化学习（RL）与人类输入结合，使模型对齐人类偏好与价值观**。
**RLHF 的出现是对传统 RL 方法挑战的回应**——特别是**为复杂任务指定奖励函数的困难**，以及**工程化奖励与预期目标之间可能存在的错配（misalignment）**。

**起源与发展时间线**：

| 时间 | 事件 |
|---|---|
| **2011** | **preference-based reinforcement learning（PbRL，基于偏好的强化学习）** 由 **Akrour 等**与 **Cheng 等**独立提出。**目标是从定性反馈（如行为之间的成对偏好）推断目标，而不是依赖定量奖励信号** —— 解决了传统 RL 中"定义合适的奖励函数很困难、易受 reward hacking 或意外行为影响"的一些局限 |
| **2017** | **Christiano 等的开创性论文**证明**从人类偏好学习奖励模型并用其训练 RL 智能体**的有效性 —— **表明 RLHF 能达到或超过用手工程化奖励训练的 agent 的性能，但所需人力显著更少** |
| **2021-2022** | **"RLHF"一词被提出**，随着该方法在训练 LLM 语境中受到重视而走红（**但核心思想在此之前已发展多年**） |

**RLHF 的核心机制 —— 迭代改进奖励模型与策略**：

1. **Reward model learning**：**不使用预定义奖励函数，而是从人类反馈中学习一个奖励模型**。典型做法：**向人类展示不同的回答，请他们指出更偏好哪一个**；这些偏好被用来训练奖励模型，**常使用 Bradley-Terry 模型或类似方法，把偏好映射到潜在的效用函数**。
2. **Policy optimization**：**有了学到的奖励模型，就可以用标准 RL 算法优化一个策略**。该策略**生成新的行为，旨在最大化来自所学模型的预测奖励**。
3. **Iterative improvement**：**随着策略改进，它生成的新行为可被人类评估，进而改进奖励模型。这个循环持续进行，理想情况下产出一个与人类偏好高度对齐的策略。**

> [!note] RLHF 的关键创新：应对人类反馈的高昂成本
> **RLHF 不要求持续的人类监督，而是允许异步且稀疏的反馈。**
> **学到的奖励模型充当人类偏好的代理，使 RL 算法能够持续训练，而不需要每个动作都有直接人类输入。**

> [!info] 建议复习原书图表：第 336 页 - 图 6.4 High-level view of the PPO algorithm for preference alignment
> 核心结论：**奖励模型给"被训练模型生成的文本"打分；这个奖励再由一个额外的 KL 散度因子做正则化，确保词元分布与训练前（冻结的）模型保持相似**；
> PPO 是最流行的 RLHF 算法之一。

**RLHF 的问题**：**虽然已被证明有效，但由于其迭代性质与对独立奖励模型的依赖，面临挑战 —— 计算可能昂贵且可能不稳定。**
**而且，尽管 RLHF 在理论上更优，实验上 RLHF 算法的表现反而不如更简单的方法。** 其中一个受到大量关注的方法就是 [[DPO]]。

##### Direct Preference Optimization（p336）

**出处**：Rafailov 等 2023 年的论文 *Direct Preference Optimization: Your Language Model is Secretly a Reward Model*。

**核心创新**：**对偏好学习问题的重新表述（reformulation）**。

| | RLHF | DPO |
|---|---|---|
| 流程 | **训练一个独立的奖励模型 → 用 PPO 等 RL 算法微调语言模型** | **更直接** |
| 数学 | — | **推导出"在标准 RLHF 目标（最大化期望奖励 + 与参考策略的 KL 散度约束）下最优策略"的闭式解（closed-form expression）** |
| 结果 | — | **这个数学洞察让 DPO 能直接用策略来表达偏好学习问题，从而不需要独立的奖励模型或复杂的 RL 算法** |

**实践形态**：**DPO 可实现为一个简单的二值交叉熵损失函数，直接作用于语言模型的输出概率**。
**该损失函数鼓励模型给 preferred 回答分配更高的概率、给 non-preferred 回答分配更低的概率，同时保持与参考（冻结）模型的接近。**

> [!note] beta 参数（必背）
> **参考模型的重要性由一个 0 到 1 之间的 beta 参数直接控制。**
> - **beta = 0 时忽略参考模型** → **训练出的模型可以与 SFT 模型非常不同**。
> - **实践中最流行的是 0.1**，但这可以调整（下一节我们就会调整它）。
>
> **这种简单性使得可以用标准梯度下降技术优化，训练期间不需要从模型采样，也不需要实现复杂的 RL 算法。**

> [!info] 建议复习原书图表：第 338 页 - 图 6.5 High-level view of the DPO algorithm for preference alignment
> 核心结论：**与图 6.4 的 PPO 相比，DPO 极大地简化了训练流程**——去掉了"奖励模型"和"RL 采样循环"两个部件。

**DPO 相对传统 RLHF 的优势**：

| 优势 | 说明 |
|---|---|
| **大幅简化偏好学习管道** | **降低了 RLHF 方法相关的工程复杂度** |
| **更省算力** | **不需要独立奖励模型与 RL 算法** |
| **用 adapter 训练时特别省显存** | **当用 adapters（[[LoRA]] / [[QLoRA]]）训练时，冻结模型与训练中的模型不必分开** —— **因为我们只训练 adapters，被训练的模型本身没被修改，所以只需加载一个模型而不是两个，节省额外 VRAM** |
| **性能可匹敌** | **尽管简单，DPO 常能匹配更复杂 RLHF 方法的性能** |
| **更稳定、对超参更不敏感** | **训练期间往往更稳定** |
| **更易实现与扩展** | **对没有丰富 RL 知识的小团队尤其友好** |

> [!warning] DPO 的取舍与局限
> - **RLHF 允许通过多轮训练迭代改进，并能动态适应新偏好；DPO 提供的是一条更直接的达到相似结果的路径。**
> - **DPO 与基于 PPO 的 RLHF 之间的选择，往往归结为"易实现性"与"潜在峰值性能"之间的权衡。**
> - **对于有数百万 preference 样本的大规模训练，PPO 系方法仍有更高的性能上限。**
> - **但对大多数应用，DPO 以更低的计算与工程成本提供了大部分性能收益。**
> - **DPO 仍然需要成对的 preference 数据，收集起来可能昂贵耗时。**
> - **DPO 缺乏一些与强化学习方法相关的理论保证。**
> - **在复杂任务或环境中，RLHF 的额外灵活性可能有益。**

> [!note] 合成数据的良性循环
> **RLHF 与 DPO 都从合成数据的整合中显著受益。随着 LLM 能力增强，它们能生成在质量与多样性上超越人类创作内容的数据。**
> **这形成了一个良性循环：更好的模型产出更好的训练数据，进而带来进一步的模型改进。**
> **两种方法的迭代性质允许多轮模型精炼，每轮聚焦模型性能的不同方面，逐步增强各领域的能力。**

#### Implementing DPO（p340）

**目标**：**对第 5 章创建的 TwinLlama-3.1-8B 做 DPO 微调**。为易用与最大化性能，**再次使用 Unsloth**。
**根据可用 VRAM，可在 LoRA（质量、速度、显存占用都更高）与 QLoRA（质量、速度、显存占用都更低）之间选择。**
**该技术与其它偏好对齐算法在 TRL 和 Axolotl 中同样可用。**

> [!warning] 这是一个"高级" DPO 应用（必背的动机）
> **我们"模仿写作风格"的目标与 DPO 鼓励正式语言的自然倾向相冲突。** 这部分是因为 **chosen 答案往往比 rejected 答案更正式**。
> **实践中，这迫使我们做"轻量级（light）微调"——低学习率、少 epoch。**
> **为找到最佳超参，我们训练了 20 多个模型，并在一组问题上比较它们的输出**（包括 "Write a paragraph to introduce supervised fine-tuning."），**从而选出对这个任务效果最好的模型与参数。**

```bash
# .env
HF_TOKEN = YOUR_API_KEY
COMET_API_KEY = YOUR_API_KEY   # 缺失会导致训练开始时崩溃报错
```

```python
from unsloth import PatchDPOTrainer
PatchDPOTrainer()   # 为 TRL 的 DPOTrainer 打补丁，修复 notebook 环境下的 DPO 日志
```

```python
import os
import torch
from datasets import load_dataset
from transformers import TrainingArguments, TextStreamer
from unsloth import FastLanguageModel, is_bfloat16_supported
```

```python
max_seq_length = 2048
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="mlabonne/TwinLlama-3.1-8B",
    max_seq_length=max_seq_length,
    load_in_4bit=False,   # 本例用 LoRA DPO，为提速与提质
)
```

```python
model = FastLanguageModel.get_peft_model(
    model,
    r=32,
    lora_alpha=32,
    lora_dropout=0,
    target_modules=["q_proj", "k_proj", "v_proj", "up_proj", "down_proj", "o_proj", "gate_proj"],
)
```

> [!warning] **原文矛盾（显式标注，勿自行圆场）**
> 第 342 页正文明确写道：**"We increase the rank (r) and lora_alpha from 32 (as it was in Chapter 5) to 64. This will allow more expressive fine-tuning."**
> 但**同一页给出的代码里写的仍是 `r=32, lora_alpha=32`**（与第 5 章完全相同）。
> **正文与代码不一致**，笔记按原样保留两侧，不做推断。

```python
dataset = load_dataset("mlabonne/llmtwin-dpo", split="train")
```

```python
alpaca_template = """Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:
{}

### Response:
"""
EOS_TOKEN = tokenizer.eos_token

def format_samples(example):
    example["prompt"] = alpaca_template.format(example["prompt"])
    example["chosen"] = example['chosen'] + EOS_TOKEN
    example["rejected"] = example['rejected'] + EOS_TOKEN
    return {"prompt": example["prompt"], "chosen": example["chosen"], "rejected": example["rejected"]}

dataset = dataset.map(format_samples)
dataset = dataset.train_test_split(test_size=0.05)
```

> [!note] 数据准备与 SFT 的显著差异
> 这里是**三元组（prompt / chosen / rejected）**。
> 在 `format_samples` 里我们**对每条单独的消息应用 Alpaca chat template**；
> **注意：只有 instruction 需要 chat 格式 —— chosen 与 rejected 答案只需要与 EOS 词元拼接。**

```python
trainer = DPOTrainer(
    model=model,
    ref_model=None,
    tokenizer=tokenizer,
    beta=0.5,
    train_dataset=dataset["train"],
    eval_dataset=dataset["test"],
    max_length=max_seq_length//2,
    max_prompt_length=max_seq_length//2,
    args=DPOConfig(
        learning_rate=2e-6,
        lr_scheduler_type="linear",
        per_device_train_batch_size=2,
        per_device_eval_batch_size=2,
        gradient_accumulation_steps=8,
        num_train_epochs=1,
        fp16=not is_bfloat16_supported(),
        bf16=is_bfloat16_supported(),
        optim="adamw_8bit",
        weight_decay=0.01,
        warmup_steps=10,
        output_dir="output",
        eval_strategy="steps",
        eval_steps=0.2,
        logging_steps=1,
        report_to="comet_ml",
        seed=0,
    ),
)
trainer.train()
```

**与 SFT 相比的新参数与变化**（必背对比表）：

| 参数 | SFT（第 5 章） | **DPO（本章）** | 说明 |
|---|---|---|---|
| `ref_model` | 无 | **`None`** | **因为用 LoRA/QLoRA 时我们训练的其实是 adapters，所以可以把"不带 adapter 的原始模型"当作参考，省下大量 VRAM** |
| `beta` | 无 | **0.5** | **控制参考模型的重要性。标准值 0.1 在多数场景表现良好，但我们根据实验提高到 0.5** —— **原因：较低的 beta 值下，训练出的模型使用了正式语言；让它更贴近参考模型有助于修复这个问题** |
| `learning_rate` | **3e-4** | **2e-6** | **大幅降低**（轻量微调，避免破坏 SFT 成果） |
| `num_train_epochs` | **3** | **1** | **只训 1 个 epoch** |
| `max_seq_length` | 单一参数 2048 | 拆成 **`max_length`（prompt+answer）** 与 **`max_prompt_length`（仅 prompt）**，各取 `2048//2 = 1024` | 新拆分 |
| `TrainingArguments` | 用 | 换成 **`DPOConfig`** | DPO 专用 |
| `per_device_eval_batch_size` | 无 | **2** | 新增 |
| `eval_strategy` / `eval_steps` | 无 | **`"steps"` / `0.2`** | 新增 |

```python
FastLanguageModel.for_inference(model)
message = alpaca_template.format("Write a paragraph to introduce supervised fine-tuning.", "")
inputs = tokenizer([message], return_tensors="pt").to("cuda")
text_streamer = TextStreamer(tokenizer)
_ = model.generate(**inputs, streamer=text_streamer, max_new_tokens=256, use_cache=True)
```

**效果对比**（p345-346）：

| 模型 | 回答开头 |
|---|---|
| **SFT 模型** | `Supervised fine-tuning is a method used to enhance a language model by providing it with a curated set of examples that align its responses with human expectations...` |
| **DPO 模型** | `Supervised fine-tuning is a method used to enhance the performance of ...`（正文指出它**正确地把"预训练语言模型"识别为 SFT 的源模型**） |

> [!note] DPO 模型为什么更好
> **DPO 模型给出的回答既更准确，也更接近期望的写作风格。**
> 1. **它正确地识别出 pre-trained language models 是 SFT 的源模型**；
> 2. **它提到了 domain or task-specific finetunes，而不是"与人类期望对齐"**（后者更接近偏好对齐阶段的说法，属于张冠李戴）；
> 3. **回答更不正式，更像我们会在博客文章里用的语气。**

```python
model.save_pretrained_merged("model", tokenizer, save_method="merged_16bit")
# 已发布：https://huggingface.co/mlabonne/TwinLlama-3.1-8B-DPO
```

**DPO 相比 SFT 多出的训练指标**（图 6.6，p347；公开的 Comet ML dashboard：https://www.comet.com/mlabonne/llm-twin-training/）：

| 指标 | 判读 |
|---|---|
| **Training loss** | **仍希望 loss 平均持续下降。注意它可能迅速跌到零，意味着模型不再学到任何东西。这种行为未必导致过拟合或坏模型，但需要密切监控** |
| **Validation loss** | 同理；**期望与训练 loss 之间有小间隙** |
| **Gradient norm** | **期望梯度范数小、尖峰少** |
| **Rewards（chosen / rejected）** | **两个不同的 reward，分别对应"训练中模型与参考模型输出的对数概率之差的均值"。随时间推移，我们期望模型选择 chosen 答案、拒绝 rejected 答案 → 二者之间的差距应当增大** |
| **Margins** | **定义为 chosen 与 rejected reward 之差**。这条差距被 margins 指标直接跟踪。**训练良好的模型其 margin 会快速上升然后进入平台期** |
| **Accuracies** | **表示模型正确识别 chosen 答案的百分比**。我们希望**准确率在训练中逐步上升，但不一定要到 100%**。**100% 的准确率——尤其是很快就达到——表明 preference 数据集对模型来说可能太简单了**。虽然 LLM 仍能从中学习，但**加入更有挑战性的样例可能是有益的** |

> [!info] 建议复习原书图表：第 347 页 - 图 6.6 Experiment tracking in Comet ML with DPO metrics
> 核心结论：**DPO 的核心监控信号是 reward margins 与 accuracies**——margins 应"快速上升后平台化"，accuracies 应"逐步上升但不追求 100%"。

> [!warning] DPO 的调试难度
> **一般而言，DPO 比 SFT 更难监控与调试，因为它涉及一个参考模型，是更复杂的过程。**
> **但它也比 PPO 及其它 RLHF 算法显著易用得多。**
> **只要你有高质量的 preference 数据集和一个强的微调模型，你就可以实验不同的 rank、beta 参数、学习率和 epoch 数，看哪个实验最能捕捉你的偏好。**

> [!tip] 自动化评估"写作风格模仿"的一种可能方案（原文提及但非本章重点）
> **比较不同模型（SFT 与 DPO）生成文本的词分布与我们的 ground-truth 数据集的词分布。**
> 在本例中，**我们预期 SFT 模型会输出很多在 GPT-4o-mini 中被过度表示的词（比如 "delve into"）**；**而我们的 DPO 模型输出的分布应该与 chosen 答案接近得多。**

#### Summary（p349）

- **探索了用于改进 LLM 的偏好对齐技术**：介绍 preference 数据集的概念、**解释其结构与在捕捉细微人类偏好上的重要性**；**通过比较真实文章的原文与 AI 生成文本，实现了我们自己的 preference 数据生成管道**（**该管道可被复用并按你的用例定制**）。
- **概述了 [[RLHF]] 的演进**，引出 **DPO 作为更简单、更高效的替代方案**。
- **用 Unsloth 实现 DPO，对第 5 章的 TwinLlama-3.1-8B 做微调**；逐步教程给出了训练模型的实践指导，并**突出了与 SFT 的关键差异**。最终模型已发布在 Hugging Face Hub。
- **下一章：LLM 评估** —— 评估 LLM 性能的挑战与当前方法；**创建领域特定评估集**、**为什么评估仍是该领域的顽疾**、**用更大的模型评估更小的模型（LLM-as-a-judge）**；最后给出一个**综合评估管道**。

#### References（p350）

| 主题 | 参考 |
|---|---|
| [[DPO]] | Rafael Rafailov et al. "Direct Preference Optimization: Your Language Model is Secretly a Reward Model." arXiv:2305.18290 |
| RLHF 综述 | Timo Kaufmann et al. "A Survey of Reinforcement Learning from Human Feedback." arXiv:2312.14925 |
| HH-RLHF | Anthropic. https://github.com/anthropics/hh-rlhf |
| Summarize from Human Feedback | Nisan Stiennon et al. "Learning to summarize from human feedback." arXiv:2009.01325 |
| Intel Gaudi2 上的 SFT+DPO | Intel(R) Neural Compressor. https://medium.com/intel-analytics-software/the-practice-of-supervised-finetuning-and-direct-preference-optimization-on-habana-gaudi2-a1197d8a3cd3 |
| distilabel | Argilla. https://github.com/argilla-io/distilabel |
| Grading Notes | Databricks. "Enhancing LLM-as-a-Judge with Grading Notes." https://www.databricks.com/blog/enhancing-llm-as-a-judge-with-grading-notes |
| PbRL（2011） | Akrour, Riad & Schoenauer, Marc & Sebag, Michèle. "Preference-Based Policy Learning." / Cheng, Weiwei et al. "Preference-Based Policy Iteration." |
| RLHF 开创论文（2017） | Paul Christiano et al. "Deep reinforcement learning from human preferences." arXiv:1706.03741 |
| InstructGPT（2022） | Long Ouyang et al. "Training language models to follow instructions with human feedback." arXiv:2203.02155 |
| **PPO** | John Schulman et al. "Proximal Policy Optimization Algorithms." arXiv:1707.06347 |
| Unsloth | https://github.com/unslothai/unsloth |

---

### 第 7 章 Evaluating LLMs：LLM 评估（p353）

> [!tip] 本章定位
> 第 5-6 章把模型训出来了，本章回答"它到底好不好、好在哪、还能怎么改"。评估是**闭环的起点**：评估结果直接回流到数据生成、过滤与增强。
> 本章三大主题：`Model evaluation`（评估模型本身）/ `RAG evaluation`（评估带检索的系统）/ `Evaluating TwinLlama-3.1-8B`（自建任务专属评估框架）。

> [!abstract] 本章主线
> LLM 评估没有单一 ground truth → 分层处理：**通用评估**选基座（MMLU 等）→ **领域评估**选垂类（医疗/代码/幻觉/企业）→ **任务评估**测自己的用例 → **LLM-as-a-judge** 承担开放式打分 → RAG 系统再用 [[RAG]] 专属指标（Ragas / ARES）。
> 落到 LLM Twin：用 GPT-4o-mini 做裁判，按 **Accuracy + Style** 两个 1-3 量表给 3 个模型的 334 条测试集回答打分。

#### 7.1 Model evaluation（p354）

##### 7.1.1 传统机器学习评估 vs LLM 评估（p354）

| 维度 | 传统 ML 评估 | LLM 评估 |
| --- | --- | --- |
| 指标性质 | 数值化、确定性（accuracy / F1 / RMSE） | 开放式，常无唯一正确答案 |
| 特征工程 | 需要人工构造特征，评估特征有效性 | 输入是原始文本，无显式特征表 |
| 可解释性 | 模型相对可解释，能追溯决策路径 | 黑盒，难以解释为什么生成这句话 |
| Ground truth | 标注标签明确 | 同一问题可有多种"好答案" |
| 代价 | 低、可批量 | 高（常需 LLM-as-a-judge 或人工） |

> [!note] 原文对比要点（p354）
> "Unlike the evaluation of LLMs, which often focuses on how well a model **generates** text, traditional ML evaluation focuses on **numerical metrics, feature engineering, interpretability**."
> 关键差异是：LLM 的输出空间是**组合爆炸的自然语言**，不能用单一数值指标覆盖。

##### 7.1.2 General-purpose evaluations（p356）

通用评估 = 面向 base 与 instruct 模型的公开基准，按**训练阶段**分三层：

| 阶段 | 关注点 | 典型指标 |
| --- | --- | --- |
| **预训练中** (during pre-training) | 训练过程是否健康 | training loss、validation loss、**perplexity**、gradient norm |
| **预训练后** (after pre-training) | 基座模型的知识与常识 | MMLU（57 个学科）、HellaSwag、ARC-Challenge、Winogrande、PIQA |
| **微调后** (after fine-tuning) | 指令跟随与对话质量 | IFEval、Chatbot Arena、AlpacaEval、MT-Bench、GAIA |

> [!note] Perplexity 定义（p356）
> **Perplexity = cross-entropy loss 的指数**：$PPL = \exp(\text{CE})$。
> 直观理解：模型"平均在多少个 token 之间犹豫"。越低越好，但它衡量的是**建模能力**而非**可用性**，所以预训练后必须换用下游基准。

> [!warning] 污染（contamination）警示（p358）
> 如果一个模型在 MMLU 上比同类**突然高出 10 分以上**，先怀疑**数据污染**——基准题目进了训练集。
> 排查思路：做 n-gram 重叠检测、看模型是否在"背答案"（改选项顺序后性能暴跌）。
> 这也是本书反复强调"看到异常好的分数先别庆祝"的原因。

> [!question] 公开基准的三大固有缺陷（p358-359）
> 1. **Gaming（刷榜）**：模型可能针对基准格式过拟合，而非真正变强。
> 2. **人类评审偏倚**：人类标注者偏好**更长、更自信、带 Markdown 排版**的答案，而非更正确的答案。
> 3. **私有测试集**：不少榜单不公开测试集，无法复现与审计。
> → 所以基准分数只能用于**粗筛候选模型**，不能替代自己用例的评估。

##### 7.1.3 Domain-specific LLM evaluations（p359）

> [!tip] 构建领域基准的三条设计原则（p359-360）
> 1. **Complex（复杂）**：任务要有足够难度，能区分模型强弱，避免天花板效应。
> 2. **Diverse（多样）**：覆盖领域内不同子任务，避免单一指标被针对性优化。
> 3. **Practical（实用）**：任务要贴近真实业务场景，而非学术玩具。

Hugging Face Hub 上的代表性领域榜（p360-363）：

| 榜单 | 评估内容 | 规模与指标 |
| --- | --- | --- |
| **Open Medical-LLM Leaderboard** | 医疗问答能力 | 9 项指标：MedQA 1,273 题 / PubMedQA 500 题 / MedMCQA 4,183 题 / MMLU 医疗子类 1,089 题 |
| **BigCodeBench Leaderboard** | 代码生成 | 两个 split：`Complete`（补全）与 `Instruct`（指令）；指标 Pass@1、Elo |
| **Hallucinations Leaderboard** | 幻觉倾向 | 16 个任务 / 5 个类别，外加 IFEval 测指令跟随 |
| **Enterprise Scenarios Leaderboard** | 企业场景 | 6 个用例，含 FinanceBench（100 个问题）、LegalBench（100 个 prompt） |
| **OpenKo-LLM Leaderboard** | 韩语能力 | 9 项指标 |
| **Open Portuguese LLM Leaderboard** | 葡语能力 | 多任务套件 |
| **Open Arabic LLM Leaderboard** | 阿语能力 | 原生 AlGhafa 基准 + 12 个翻译数据集；含两个原生阿语任务 |

> [!note] 榜单设计有两种取向（p362）
> - **全覆盖型**（如 Open Medical-LLM）：多个子 benchmark 拼起来覆盖整个领域。
> - **聚焦型**（如 Hallucinations Leaderboard）：只针对一个失效模式深挖。
> 另外，**Enterprise Scenarios 刻意不公开数据来源**以防刷榜（p361）。

> [!tip] 推荐工具库
> - `lm-evaluation-harness`（EleutherAI）：跑通用基准的事实标准。
> - `lighteval`（Hugging Face）：更轻量、易扩展自定义任务。
> 自建领域/任务评估时优先复用它们，避免重复造轮子。

##### 7.1.4 Task-specific LLM evaluations（p363）

当你的用例不在任何公开榜里，就自己造。常用指标：

| 指标 | 适用任务 | 说明 |
| --- | --- | --- |
| **ROUGE** | 摘要、翻译 | 与参考答案的 n-gram 重叠率；对开放式生成区分度有限 |
| **Accuracy** | 分类、抽取 | 严格匹配比例 |
| **Precision / Recall / F1** | 信息抽取、检索 | 权衡漏报与误报 |

##### 7.1.5 多选题（MCQ）评估：两种方案（p364）

> [!info] 建议复习原书图表：第 365 页 - 表 7.1
> 表 7.1 给出 MMLU `abstract_algebra` 的一道样例题（含 A/B/C/D 四个选项与正确答案）。
> **核心结论**：MMLU 是标准的四选一 MCQ 格式，评估的是"学科知识 + 从选项中辨认正确答案"的能力。

同样一道 MCQ，有两种喂给模型的方式：

| 方案 | 做法 | 优缺点 |
| --- | --- | --- |
| **Log-likelihood（对数似然）** | 对每个选项计算生成该选项 token 的对数似然，选最高的 | 与预训练目标一致、稳定；但**不测指令跟随能力**，且对选项顺序敏感 |
| **Text generation（文本生成）**（**推荐**） | 直接让模型输出答案字母/内容，再解析 | 更贴近真实使用场景（用户就是让它"回答"），能同时测指令跟随；但依赖解析正则 |

> [!warning] 易错点
> 本书明确**推荐 text-generation 方案**。理由是：你部署时用户拿到的是生成结果，不是似然分数；用似然评估会与线上行为产生偏差（又一种训练-服务偏差）。

##### 7.1.6 LLM-as-a-judge（p366）

开放式任务没有标准答案 → 让一个强 LLM 当裁判。

> [!info] 建议复习原书图表：第 368 页 - 表 7.2
> 表 7.2 给出通用型 LLM-as-a-judge prompt，采用 **1-4 分量表** + `##Evaluation##` 结构化输出区（先给分析再给分）。
> **核心结论**：裁判 prompt 必须显式给出**每一档分数对应的定义**，并要求"先分析后打分"，否则分数不可复现。

通用裁判 prompt 的关键结构：

1. 设定角色（"You are an expert judge..."）
2. 列出评分维度（如 helpfulness / correctness / coherence）
3. **给出每一档分数的精确定义**（1 = Poor … 4 = Excellent）
4. 给出 1-2 个正反例（few-shot），锚定尺度
5. 要求结构化输出（JSON 或 `##Evaluation##` 段），保证可解析

> [!warning] 裁判 LLM 的三类系统性偏差（p368）
> 1. **偏好自信/冗长的答案**（assertive or verbose），而非更准确的。
> 2. **缺乏领域专业知识**，遇到专业内容容易误判。
> 3. **不一致性**（inconsistency）：同一输入多次调用可能给不同分。
> 缓解手段：**多个裁判投票**、**精心设计 prompt**、**打乱答案顺序**（mitigate position bias）、**长度控制**（参考 Length-Controlled AlpacaEval）。

#### 7.2 RAG evaluation（p368）

> [!abstract] RAG 为什么不能只评估模型
> RAG 是"检索器 + 生成器"的耦合系统。生成器再好，检索错了也是错的。
> 所以要拆成三个层面评估：
> 1. **Retrieval accuracy（检索准确率）**：召回的上下文里有没有正确答案所需的信息。
> 2. **Integration quality（融合质量）**：模型是否真的**用了**上下文，还是无视它自由发挥。
> 3. **Factuality and relevance（事实性与相关性）**：最终回答是否忠实于上下文、是否切题。

> [!info] 建议复习原书图表：第 370 页 - 表 7.3
> 表 7.3 给出一个**电商退货政策** RAG 客服的样例输出（问题 / 检索到的政策片段 / 生成的回答）。
> **核心结论**：RAG 评估的最小单元是 **(question, contexts, answer) 三元组**，三者缺一不可——单看 answer 无法判断是模型错还是检索错。

##### 7.2.1 Ragas（p370）

Ragas = 用 **MDD（Metric-Driven Development，指标驱动开发）** 思路评估 RAG 的开源框架。

核心机制与指标：

| 组件 / 指标 | 定义与做法 |
| --- | --- |
| **Synthetic test generation** | 从文档自动生成测试集（question / contexts / answer / ground_truth），解决"没标注"的冷启动问题 |
| **Faithfulness（忠实度）** | 回答中**可被上下文支撑的声明数 / 总声明数**。直接量化幻觉 |
| **Answer relevancy** | 让 LLM **根据回答反生成若干问题**，再与原始问题做余弦相似度；越低说明答非所问 |
| **Context precision** | 检索到的上下文中，真正有用的排得靠前吗（排序质量） |
| **Context recall** | ground truth 中的关键信息，有多少被检索上下文覆盖 |

> [!info] 建议复习原书图表：第 372 页 - 图 7.1
> 图 7.1 是 Ragas 框架总览：文档 → 合成测试集 → LLM 辅助指标计算 → 分数。
> **核心结论**：Ragas 的特色是**全程 LLM 辅助**，无需人工标注即可产出 faithfulness / relevancy / precision / recall 四个信号。

##### 7.2.2 ARES（p373）

ARES（Automated Evaluation Framework for Retrieval-Augmented Generation Systems）= 用**训练分类器**替代 LLM 打分的路线，共三阶段：

| 阶段 | 输入 | 默认配置与要点 |
| --- | --- | --- |
| **1. Synthetic data generation** | 文档语料 | 默认生成模型 `google/flan-t5-xxl`；产出带 label 的合成 query-answer-context |
| **2. Classifier training** | 上一阶段的合成数据 + 标签列 | 默认判别模型 `microsoft/deberta-v3-large`（支持换其他 HF 模型）；可调 epochs、early stopping patience、learning rate |
| **3. RAG evaluation** | 评估数据集 + few-shot 示例 + 分类器 checkpoint + gold label 路径 | 支持多指标、**置信区间**、云端或本地（vLLM 集成）执行；支持代码片段/文档/HTML/图片等多种 artifact |

> [!info] 建议复习原书图表：第 374 页 - 图 7.2
> 图 7.2 是 ARES 框架总览：合成数据 → 分类器训练 → RAG 评估的三段式流水线。
> **核心结论**：ARES 用"一次性训练分类器"换取后续**低成本、可复现、可给置信区间**的评估。

| 对比项 | Ragas | ARES |
| --- | --- | --- |
| 打分引擎 | LLM（每次评估都要调用） | 训练好的分类器（一次训练，多次复用） |
| 合成数据 | 支持 | 支持（核心第一步） |
| 评估粒度 | 基于上下文的细粒度指标 | 基于分类器的判定 + 置信区间 |
| 优势 | 更细致、贴合 LLM 能力，适合**生产监控** | 一致性强、分类器训完后**更快更便宜** |
| 组合建议 | 日常快速迭代用 Ragas；关键里程碑用 ARES 做深度定制评估 | |

#### 7.3 Evaluating TwinLlama-3.1-8B（p375）

> [!question] 为什么必须自建评估框架
> 我们要测的是"**写得准 + 写得像本人**"，这是**任务专属**目标，MMLU / MT-Bench 都测不了。
> 通用 instruct 模型的问题：知识准确，但**过于正式、冗长（overly formal and verbose）**。
> 我们微调的目标是：保留内容，改成**更自然的博客/社媒写作风格**。

评估设计：

| 元素 | 设定 |
| --- | --- |
| 被测模型 | `TwinLlama-3.1-8B`（SFT）、`TwinLlama-3.1-8B-DPO`、`meta-llama/Meta-Llama-3.1-8B-Instruct`（基线参考点） |
| 测试集 | 自有指令数据集的 **test split**，共 **334 条 prompt** |
| 裁判 | **GPT-4o-mini** |
| 量表 | **1-3 Likert**，两个维度 |

两个维度的定义（p376）：

- **Accuracy（准确性）**：回答中信息的**事实正确性与完备性**。
- **Style（风格）**：语气与写作风格是否适合**博客文章或社媒内容**（不得使用正式/学术表达）。

Likert 三档定义：

| 分数 | Accuracy | Style |
| --- | --- | --- |
| 1（Poor） | 含事实错误或误导性信息 | 太正式，使用过于复杂的词 |
| 2（Good） | 大体准确，有轻微错误或遗漏 | 技术内容与可读性的良好平衡 |
| 3（Excellent） | 高度准确且全面 | 完全适合博客/社媒的通俗语言 |

##### 7.3.1 Generating answers（p376）

第一步：用 **vLLM** 批量生成答案（比 transformers 快得多）。

```python
from vllm import LLM, SamplingParams
from datasets import load_dataset
from tqdm.auto import tqdm
import gc

def generate_answers(model_id, dataset_name):
    dataset = load_dataset(dataset_name, split="test")

    def format(sample):
        return "Below is an instruction that describes a t  # 原文 PDF 抽取时该行被截断（Alpaca 风格模板开头）
    dataset = dataset.map(lambda sample: {"prompt": format

    # 最大长度 4096；高 temperature 鼓励多样性，top_p/min_p 去掉极不可能的 token
    llm = LLM(model=model_id, max_model_len=4096)
    sampling_params = SamplingParams(temperature=0.8, top_
    outputs = llm.generate(dataset["prompt"], sampling_par

    answers = [output.outputs[0].text for output in output
    dataset = dataset.add_column("answers", answers)

    print(f"Uploading results for {model_id}")
    dataset.push_to_hub(f"mlabonne/{model_id.split('/')[-1
    gc.collect()          # 关键：清 GPU 显存，否则下一个模型会 OOM
    return dataset

model_ids = [
    'mlabonne/TwinLlama-3.1-8B',
    'mlabonne/TwinLlama-3.1-8B-DPO',
    'meta-llama/Meta-Llama-3.1-8B-Instruct'
]
for model_id in model_ids:
    generate_answers(model_id, "mlabonne/llmtwin")
```

> [!warning] 原文截断说明
> 上例中 `format()` 的返回字符串、`SamplingParams(...)`、`llm.generate(...)`、`output.outputs[0].text`、`push_to_hub(...)` 这几行在 PDF 抽取时被截断（可见 `return "Below is an instruction that describes a t`、`SamplingParams(temperature=0.8, top_` 等残行）。此处**按原文照录未做补全**，实际复现时需自行补齐 Alpaca 模板与采样参数。

> [!tip] 为什么用 vLLM + 为什么 `gc.collect()`
> - vLLM 的 **continuous batching / PagedAttention** 让批量生成远快于 transformers（见第 8 章）。
> - 三个模型串行跑，**每个跑完必须 `gc.collect()` 释放显存**，否则第二个模型加载时 OOM。

##### 7.3.2 Evaluating answers（p379）

```python
import json
from typing import List
from datasets import Dataset, load_dataset
from openai import OpenAI
from tqdm.auto import tqdm
import concurrent.futures

def evaluate_answer(instruction: str, answer: str, client: OpenAI) -> dict:
    prompt = f"""You are an expert judge. Please evaluate ...
1. Accuracy: How factually correct is the information pres
2. Style: Is the tone and writing style appropriate for a 
Accuracy scale:
1 (Poor): Contains factual errors or misleading informatio
2 (Good): Mostly accurate with minor errors or omissions
3 (Excellent): Highly accurate and comprehensive
Style scale:
1 (Poor): Too formal, uses some overly complex words
2 (Good): Good balance of technical content and accessibil
3 (Excellent): Perfectly accessible language for blog/soci
Example of bad style: The Llama2 7B model constitutes a no
Example of excellent style: Llama2 7B outperforms the orig
Instruction: {instruction}
Answer: {answer}
Provide your evaluation in JSON format with the following 
{{
    "accuracy": {{ "analysis": "...", "score": 0 }},
    "style":    {{ "analysis": "...", "score": 0 }}
}}
"""
    completion = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "You are a helpful assistant wh"},  # 原文截断
            {"role": "user", "content": prompt},
        ],
        response_format={"type": "json_object"},   # 强制 JSON，保证可解析
        max_tokens=1000,
        temperature=0.8,
    )
```

批处理 + 并发编排（p382-385）：

```python
def evaluate_batch(batch, start_index):
    client = OpenAI(api_key=OPENAI_KEY)
    return [
        (i, evaluate_answer(instr, ans, client))
        for i, (instr, ans) in enumerate(batch, start=star  # 原文截断
    ]

def evaluate_answers(model_id: str, num_threads: int = 10, ...):
    dataset = load_dataset(f"mlabonne/{model_id.split('/')
    batches = [
        (i, list(zip(dataset["instruction"][i:i+batch_size
        for i in range(0, len(dataset), batch_size)
    ]

    evaluations = [None] * len(dataset)
    with concurrent.futures.ThreadPoolExecutor(max_workers
        futures = [executor.submit(evaluate_batch, batch, 
        for future in tqdm(concurrent.futures.as_completed
            for index, evaluation in future.result():
                evaluations[index] = evaluation   # 用 index 保证顺序不乱

    if 'evaluation' in dataset.column_names:
        dataset = dataset.remove_columns(['evaluation'])
    dataset = dataset.add_column("evaluation", evaluations)

    # best-effort 解析：失败填 None，绝不让一条坏样本中断整批
    accuracy_scores, style_scores = [], []
    for evaluation in dataset['evaluation']:
        try:
            eval_dict = json.loads(evaluation) if isinstan
            accuracy_scores.append(eval_dict['accuracy']['score'
            style_scores.append(eval_dict['style']['score'])
        except (json.JSONDecodeError, KeyError, TypeError)
            accuracy_scores.append(None)
            style_scores.append(None)
    ...
    dataset.push_to_hub(f"mlabonne/{model_id.split('/')[-1
    return dataset
```

> [!tip] 工程要点
> - **`response_format={"type": "json_object"}`**：让 OpenAI 强制返回合法 JSON，是评分可解析的前提。
> - **`(i, evaluation)` 带回索引**：`ThreadPoolExecutor` 返回顺序不确定，索引是**结果不错位**的唯一保障。
> - **容错解析**：`try/except` 兜住 `JSONDecodeError / KeyError / TypeError`，失败填 `None`，不中断。
> - **中间结果落盘（push_to_hub）**：原文强调这让框架"更 robust to failures"，也便于扩展到别的模型/数据集/标准。

##### 7.3.3 Analyzing results（p385）

三层可复查内容：**模型答案 / 裁判解释 / 分数**。原文强调"人工看答案不可扩展，但是**能发现大量共性错误**（比如 chat template 写错、模型选错）的关键一步"。

> [!info] 建议复习原书图表：第 388 页 - 表 7.4
> 表 7.4 给出同一条指令（*Discuss the concept of algorithm bias and its implications.*）下三个模型的回答全文。
> **核心结论**：两个 TwinLlama 的回答彼此非常接近且简短；`Llama-3.1-8B-Instruct` 的回答**极其冗长、罗列大量例子**（正确但读起来人工感强）；DPO 版本比 SFT 版本**语言更简单、更不学术**——正是我们想要的"改风格不改内容"。

> [!info] 建议复习原书图表：第 390 页 - 表 7.5
> 表 7.5 给出 GPT-4o-mini 对三个回答的 accuracy / style 评分与分析。
> **核心结论**：三个模型 accuracy 全部满分 3；style 上 SFT 版与官方 Instruct 版只得 2（仍偏正式），**DPO 版得 3**——裁判原文称赞它"communicating the technical concept of algorithm bias without becoming overly formal"。

三个模型在 334 条测试集上的**平均分**（p390-391）：

| 模型 | Accuracy | Style |
| --- | --- | --- |
| TwinLlama-3.1-8B（SFT） | 2.45 | 2.04 |
| TwinLlama-3.1-8B-DPO | **2.46** | **2.12** |
| Llama-3.1-8B-Instruct | **2.62** | 1.86 |

结论解读：

1. **准确性**：两个微调模型几乎持平（2.45 / 2.46），官方 Instruct 最高（2.62）。原因：它经历了**超过 1000 万条样本**的后训练，而我们只有 **13,000 条**。
2. **风格**：DPO 版 2.12 > SFT 版 2.04 > 官方 1.86。**DPO 成功在不牺牲内容质量的前提下让语言更通俗**。
3. 这正体现了 [[DPO]] 的定位：SFT 学到"说什么"，DPO 微调"怎么说"。

> [!note] 评估如何反哺训练
> 根据分数与人工复查发现的问题，可以回头做两件事：
> 1. **增加过滤规则**，剔除引起扣分的数据模式；
> 2. **补充缺失信息的数据增强**。
> 第一版已经 promising，但**迭代数据集与模型**才能显著超越基线。

#### 7.4 Summary（p391）

- 解释了如何用 MMLU 等经典基准**筛选强候选模型**。
- 领域评估与任务评估的构建方式，以及**复用公开样例**自建框架的方法。
- 两种自建框架的骨干技术：**多选题问答（MCQ）** 与 **LLM-as-a-judge**。
- 模型常嵌在更大的系统里，因此引入 [[RAG]] 评估框架 **Ragas** 与 **ARES**：相同点是都用合成数据，不同点是**基于上下文的指标 vs 训练分类器**。
- 最后用裁判 LLM 评估 TwinLlama-3.1-8B，得到可指导改进的具体洞察。

> [!warning] 原文矛盾（需留意）
> Summary（p391-392）说"we evaluated TwinLlama-3.1-8B with a judge LLM according to **three criteria: relevance, coherence, and conciseness**"。
> 但本章正文（p376、p380-381、表 7.5）实际使用的始终是 **两个** 标准：**Accuracy** 与 **Style**。
> **两说并存，未作调和**——按正文实现为准，Summary 的措辞疑似沿用了通用裁判 prompt 的维度模板。
> 下章预告：第 8 章讲**推理优化**（提升速度、降低显存，且不明显损失性能），涵盖优化方法、模型并行与量化路线。

#### 7.5 References（p392）

| 主题 | 文献 |
| --- | --- |
| LLM-as-a-Judge / MT-Bench | Lianmin Zheng et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." arXiv:2306.05685（2023-06） |
| 裁判实践教程 | Aymeric Roucher. "Using LLM-as-a-judge for an automated and versatile evaluation." HF Open-Source AI Cookbook |
| 裁判与人类偏好对齐 | LangChain. "Aligning LLM-as-a-Judge with Human Preferences."（2024-06-26） |
| **MMLU** | Dan Hendrycks et al. "Measuring Massive Multitask Language Understanding." arXiv:2009.03300（2020-09） |
| **IFEval** | Jeffrey Zhou et al. "Instruction-Following Evaluation for Large Language Models." arXiv:2311.07911（2023-11） |
| **长度去偏 AlpacaEval** | Yann Dubois et al. "Length-Controlled AlpacaEval: A Simple Way to Debias Automatic Evaluators." arXiv:2404.04475（2024-04） |
| **GAIA** | Grégoire Mialon et al. "GAIA: a benchmark for General AI Assistants." arXiv:2311.12983（2023-11） |
| **Hallucinations Leaderboard** | Giwon Hong et al. arXiv:2404.05904（2024-04） |
| **Ragas** | Shahul Es et al. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217（2023-09） |
| **ARES** | Jon Saad-Falcon et al. "ARES: An Automated Evaluation Framework for RAG Systems." arXiv:2311.09476（2023-11） |

---

## 第四部分 推理优化与服务化（第 8-10 章）

### 第 8 章 Inference Optimization：推理优化（p395）

> [!tip] 本章定位
> 第 5-7 章解决"训得出、评得准"，本章解决"跑得起、跑得快"。
> 三大主题：**Model optimization strategies**（生成过程优化）/ **Model parallelism**（多卡切分）/ **Model quantization**（权重量化）。
> 本章目标数字：**2-4X 甚至更高的加速比，且质量无损**。

> [!abstract] 为什么推理必须优化
> - 场景差异巨大：**文档生成**可以夜间批处理；**代码补全**必须低延迟。
> - 三个优化目标：**降低首 token 延迟（latency）** / **提高每秒生成 token 数（throughput）** / **降低显存占用（memory footprint）**。
> - 朴素部署 → 硬件利用率低、吞吐和延迟都难看。
> - 本章三大推理引擎：**TGI**（Hugging Face）、**vLLM**、**TensorRT-LLM**（NVIDIA）。

> [!note] 本章只讨论 decoder-only 架构（p396-397）
> | 架构 | 代表 | 擅长 |
> | --- | --- | --- |
> | **Decoder-only** | GPT、Llama | 文本生成（按前文预测下一个词）——**本书唯一关注对象** |
> | Encoder-only | BERT | 理解与表示（分类、NER） |
> | Encoder-decoder | T5 | 序列到序列（翻译、摘要） |

#### 8.1 Model optimization strategies（p396）

> [!info] 建议复习原书图表：第 397 页 - 图 8.1
> 图 8.1 演示 decoder-only 的推理流程：输入 "I have a dream" → 输出 "of"。
> **核心结论**：推理分三步——① 分词 + embedding + 位置编码；② 多头注意力为每个输入 token 计算 K/V；③ **逐个**生成输出 token。

关键瓶颈（p397-398）：

- 步骤 ①②是大规模矩阵乘法，**高度可并行**，GPU/TPU 利用率高。
- 步骤 ③**本质串行**——生成第 N 个 token 必须先有前 N-1 个 token。这种迭代式生长**无法利用硬件并行能力**，是推理优化的核心靶点。

##### 8.1.1 KV cache（p398）

> [!question] 没有 KV cache 会怎样
> 预测第 100 个 token 需要 token 1-99 的上下文；预测第 101 个又要重新算一遍 1-99 + 100。**重复计算极其低效**。

KV cache 的做法：**缓存 self-attention 层产出的 K/V 对**，新 token 生成时只计算该 token 的 K/V 并追加进缓存。

> [!info] 建议复习原书图表：第 399 页 - 图 8.2
> 图 8.2 演示 KV cache：新 token 只算自己的 K/V 并 append。
> **核心结论**：这是"立竿见影"的优化，所有主流工具都已内置；部分实现为**每层维护独立 KV cache**。

**KV cache 显存公式**（p399）：

$$\text{KV cache size} = 2 \times n_{tokens} \times n_{layers} \times n_{heads} \times d_{head} \times p_{bytes}$$

> [!warning] 原文缺失说明（p399）
> 该公式的**数学符号在 PDF 抽取中全部丢失**（只留下 `The size of the KV cache scales with the number of tokens ( ) and several model dimensions...` 与空括号）。
> 上式是依据原文列举的因子（token 数、层数 $n_{layers}$、注意力头数 $n_{heads}$、头维度 $d_{head}$、参数字节精度 $p_{bytes}$）**按标准定义补全**的，其中前导系数 2 表示 K 与 V 两份缓存。请以原书印刷版为准。

**量级感受**：典型 7B 模型、16-bit 精度、序列长度超过 2,048 token 时，KV cache **超过 2 GB**；层数更多、embedding 维度更大的模型只会更夸张。

> [!warning] 动态 KV cache 与 torch.compile 冲突（p400）
> KV cache 随生成步数**动态增长** → 无法使用 `torch.compile`（需要静态形状才能融合出优化 kernel）。
> **解法 = static KV cache**：预分配到最大值，从而可与 `torch.compile` 结合，**前向传播最高 4x 加速**。

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

model_id = "google/gemma-2b-it"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, device_map=...)   # 原文抽取截断

# 关键一步：把 cache 实现改为 static
model.generation_config.cache_implementation = "static"

# static 之后才能编译
compiled_model = torch.compile(model, mode="reduce-overhead")            # 原文抽取截断

device = "cuda" if torch.cuda.is_available() else "cpu"
inputs = tokenizer("What is 2+2?", return_tensors="pt").to(device)

outputs = model.generate(**inputs, do_sample=True, temperature=...)      # 原文抽取截断
print(tokenizer.batch_decode(outputs, skip_special_tokens=True))
# ['What is 2+2?\n\nThe answer is 4. 2+2 = 4.']
```

> [!warning] 易错点（p401）
> **static cache 并非所有架构都支持**，务必查 transformers 官方文档确认。
> 另外，KV cache 会**迅速吃光显存并限制 batch size**——这正是后面 PagedAttention / FlashAttention 要解决的问题。

##### 8.1.2 Continuous batching（p401）

> [!question] 传统 batching 的问题
> decoder-only 的输入长度与期望输出长度**差异极大**：有的只要一个词，有的要几段话。
> 传统 batching 必须等**批内最慢的那条**跑完才能开下一批 → 加速器在等 straggler，**利用率很低**。

**Continuous batching（= in-flight batching）**：一条请求生成结束立刻被踢出批次，**新请求马上补位**，使加速器始终处理满批。

| 要点 | 说明 |
| --- | --- |
| 启动 | 与常规相同：先用初始请求填满批次 |
| 置换 | 请求完成 → evict → 新请求占位 |
| **prefill 调度** | 需要周期性暂停生成，去为等待中的请求跑 prefill（embedding + 编码） |
| **调参项** | **waiting-served ratio** 超参：平衡"生成"与"prefill"的时间配比，需要 tuning |
| 原生支持 | TGI、vLLM、TensorRT-LLM 均已内置 |

##### 8.1.3 Speculative decoding（p403）

> [!abstract] 核心洞察
> 即使有了 continuous batching，**逐 token 生成仍无法填满加速器的并行算力**。
> 于是拿**更小的代理模型（proxy / draft model）**去并行"猜"多个 token，再让大模型**一次性验证**。

三步流程（p403）：

1. 小模型（蒸馏或剪枝版）**并行预测多个 token**（一次可猜 **5-10 个**）。
2. 把猜出的候选序列喂给大模型，**验证**哪些与大模型本会生成的一致。
3. **保留最长匹配前缀**，丢弃出错部分。

> [!info] 建议复习原书图表：第 403 页 - 图 8.3
> 图 8.3 左右对比：传统解码（逐 token）vs 推测解码（小模型并行 draft + 大模型验证）。
> **核心结论**：加速比取决于小模型的预测质量——**90% 匹配率可带来 3-4X 加速**。

> [!warning] 硬约束：两个模型必须共用同一个 tokenizer
> 否则 draft 模型产出的 token 与大模型对不上，直接不兼容。
> 另外，**assistant 模型应远小于主模型**才有收益；本书示例受 Colab T4 显存限制用了 Qwen1.5-1.8B（主）+ 0.5B（draft），显存够时主模型可用 14B / 32B / 72B / 110B。

```python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

model_id = "Qwen/Qwen1.5-1.8B-Chat"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, device_map=...)          # 原文截断
draft_model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen1.5-0.5B-Chat", ...)  # 原文截断

device = "cuda" if torch.cuda.is_available() else "cpu"
inputs = tokenizer("What is 2+2?", return_tensors="pt").to(device)

# 关键：assistant_model 参数即启用推测解码
outputs = model.generate(**inputs, do_sample=True, assistant_model=draft_model)  # 原文截断
print(tokenizer.batch_decode(outputs, skip_special_tokens=True))
# ['What is 2+2? 2 + 2 equals 4!']
```

> [!note] Prompt lookup decoding（p405）
> 推测解码的**变体**，专为**输入接地型任务**（如摘要——prompt 与 output 常有重叠）设计。
> 不使用小模型，而是直接把 prompt 与输出之间的**共享 n-gram** 当作候选 token。
> 启用方式：`model.generate(**inputs, prompt_lookup_num_tokens=4)`。

> [!note] Medusa：不靠独立小模型的另一条路（p405-406）
> 思路：在主模型上**插入专用的 speculation heads**（多个解码头），而非外挂一个 draft 模型。
> - **Medusa-1**：冻结大模型，只微调 speculation heads。
> - **Medusa-2**：speculation heads 与大模型**联合微调**。
> 效果：**70M 参数模型可逼近 7B 模型**在一批任务上的表现。TGI 原生支持推测解码。

**组合收益**（p405）：static KV cache + torch.compile + continuous batching + speculative decoding → **2-4x 甚至更高加速，且无质量损失**。

##### 8.1.4 Optimized attention mechanisms（p406）

> [!question] 为什么要优化注意力
> 注意力对输入 token 数（序列长度）**呈二次方增长**，长序列下 KV cache 会直接爆掉。

**PagedAttention**（Kwon, Li et al., 2023）：

| 要点 | 说明 |
| --- | --- |
| 灵感来源 | 操作系统的**虚拟内存与分页** |
| 做法 | 把 KV cache **切分成 block**，无需连续内存分配；每个 block 装固定数量 token 的 K/V |
| 收益 1 | 近乎最优的显存利用率 → 能 batch 更多序列 → 吞吐与 GPU 利用率上升 |
| 收益 2 | **block 天然支持跨序列共享**（同一 prompt 的并行采样、beam search 直接复用） |
| 官方数据 | 显存开销**最多降低 55%**，吞吐**最高提升 2.2x** |
| 实现 | **vLLM 首个实现**，后被 TGI、TensorRT-LLM 跟进 |

**FlashAttention-2**（Tri Dao, 2023）：

| 创新 | 机制 |
| --- | --- |
| **分块计算（tiling）** | 把输入输出矩阵切成小块，使其能放进 GPU 片上 **SRAM**（远快于 HBM），大幅减少主存与计算单元间的数据搬运 |
| **Online softmax** | 对注意力分数矩阵**逐块**独立计算 softmax，维护 running max 与 running sum of exponentials，无需存储大型中间矩阵 |
| **训练收益** | 反向传播时**重算**中间值而非存储 → 显存占用从**二次方降为线性**（相对序列长度） |

> [!tip] 与 PagedAttention 的使用差异（p408）
> FlashAttention-2 **可以直接配合 transformers** 使用（PagedAttention 不行），只需安装并指定参数：

```bash
pip install flash-attn --no-build-isolation     # 不加 --no-build-isolation 会重复装依赖
```

```python
from transformers import AutoModelForCausalLM
model = AutoModelForCausalLM.from_pretrained(
    "mistralai/Mistral-7B-Instruct-v0.3",
    attn_implementation="flash_attention_2",
)
```

#### 8.2 Model parallelism（p408）

> [!abstract] 为什么需要模型并行
> 单卡装不下 → 把**显存与计算**分摊到多 GPU，从而在**吞吐（tokens/s）**上也受益。
> 三种方式：**数据并行 / 流水线并行 / 张量并行**。它们本为训练设计，推理时**只保留前向传播**即可复用。

##### 8.2.1 Data parallelism（p409）

> [!info] 建议复习原书图表：第 410 页 - 图 8.4
> 图 8.4 演示 4 卡数据并行：每张卡放一份完整模型副本，各处理一部分数据。
> **核心结论**：DP 不省模型显存，只靠"多副本并发"提吞吐，因此**只在模型能塞进单卡时可用**。

| 优点 | 局限 |
| --- | --- |
| 最简单 | 每张卡都要复制完整参数 → **不省显存** |
| 推理时可并发处理请求，**降延迟、提吞吐** | 剩余显存被模型占满 → **batch size 被挤压** |
| 训练时可平均各卡梯度同步副本 | GPU 间**通信开销** |

> [!warning] 选型结论（p410）
> **DP 主要用于训练；推理优先选流水线并行与张量并行。**

##### 8.2.2 Pipeline parallelism（p411）

源自 **GPipe**（Huang et al., 2019）：不复制模型，而是**按层把模型切分成段**，每段放一张卡。

> [!info] 建议复习原书图表：第 411 页 - 图 8.5
> 图 8.5 演示四路流水线切分：前 25% 层在 GPU1，接下来 25% 在 GPU2……
> **核心结论**：前向时 activation 逐段往下传；训练时反向按逆序传播梯度。GPU 数量即 **degree of parallelism**。

| 优点 | 问题 |
| --- | --- |
| **每卡显存显著下降**（最大优势） | **Pipeline bubbles（气泡）**：部分 GPU 空等前驱层的 activation |

> [!info] 建议复习原书图表：第 412 页 - 图 8.6
> 图 8.6 演示 **micro-batching** 缓解气泡：4 个 stage（F0-F3）× 4 个 micro-batch；GPU0 顺序跑 F0,0 → F0,3，F0,0 一完成 GPU1 立刻开 F1,0。
> **核心结论**：把 batch 切成更小的子批，让**下一子批在前一批未结束时就开始**，从而填满气泡。

| 实现情况（p412-413） | |
| --- | --- |
| 训练框架 | Megatron-LM、DeepSpeed（ZeRO）、PyTorch **PiPPy** |
| 推理框架 | **截至写作时只有 TensorRT-LLM 等少数支持** |

##### 8.2.3 Tensor parallelism（p413）

源自 **Megatron-LM**（Shoeybi, Patwary, Puri et al., 2019/2020）：**切分单个层内部的权重矩阵**（而非按层切）。

> [!info] 建议复习原书图表：第 414 页 - 图 8.7
> 图 8.7 演示 MLP 层的**列切分**（权重矩阵 W 按列分到多卡）。
> **核心结论**：输入广播到所有卡 → 各卡独立算自己的分片 → **all-reduce 聚合**成最终输出。

| 场景 | 并行方式 |
| --- | --- |
| MLP 层 | 权重矩阵按列切分，各卡算子集 |
| Self-attention 层 | **注意力头天然可并行**——各卡算一部分 head |

> [!note] TP 为什么比 PP 更高效
> TP 不需要等前驱层完成（PP 必须等），因此**延迟更低**。

> [!warning] TP 的适用边界（p415）
> - **LayerNorm / Dropout** 这类依赖整个输入的操作**无法有效切分** → 通常**复制**到各设备。
> - 替代方案：**sequence parallelism**——这些层改为在**输入序列维度**上切分，避免权重复制；只适用于少数层，但对超长序列能省额外显存。
> - TP **要求高速互联**（NVLink 级），节点间带宽不足时**不可行**。
> - 实现：Megatron-LM、DeepSpeed（ZeRO）、PyTorch **FSDP**；推理侧 **TGI / vLLM / TensorRT-LLM 均支持**。

##### 8.2.4 Combining approaches（p415）

> [!info] 建议复习原书图表：第 416 页 - 图 8.8
> 图 8.8 并列展示三种并行如何切分同一个模型。
> **核心结论**：三者**正交，可组合**——实践中常见"**深度方向切成几个 pipeline stage，stage 内部用 tensor parallelism**"。

| 约束 | 优先策略 |
| --- | --- |
| **首要约束是把模型塞进显存** | 优先 **流水线并行**（省显存最多），接受气泡带来的效率损失 |
| **首要约束是低延迟** | 优先 **张量并行**，接受更大的显存占用 |

#### 8.3 Model quantization（p416）

**定义**：用更低精度的数据类型表示权重与激活。默认权重是 **FP16 / FP32**，量化是降低显存占用、加速推理的解法。

> [!tip] 一个反直觉的结论（p417）
> **超过 30B 参数的模型，量化到 2-bit 或 3-bit 后，质量可以超过 7B-13B 的全精度模型**，同时显存占用相当。
> → "大模型 + 激进量化"往往优于"小模型 + 高精度"。

本节覆盖：**GGUF / llama.cpp、GPTQ、EXL2**，概述 **AWQ、QuIP#、HQQ**。另推荐 **AutoQuant**（`bit.ly/autoquant`）Colab notebook 一键量化。

##### 8.3.1 Introduction to quantization（p417）

| 路线 | 做法 | 优劣 |
| --- | --- | --- |
| **PTQ（Post-Training Quantization）** | 训练后直接把权重转成低精度，**不需重训** | 实现简单，但可能有性能退化 |
| **QAT（Quantization-Aware Training）** | 在训练/微调阶段就引入量化，让模型适应低精度 | 性能更好，但需要额外算力与**有代表性的训练数据** |

**浮点格式位分配**（p417-418）：符号位（0 正 / 1 负）+ **指数（控制范围大小）** + **尾数/有效数字（控制精度）**。

> [!info] 建议复习原书图表：第 418 页 - 图 8.9
> 图 8.9 对比 **FP32 / FP16 / BF16** 三种格式的位分配。
> **核心结论**：神经网络**更看重范围而非精度** → 硬件支持时 **BF16 是最受欢迎的数据类型**。

> [!warning] 原文笔误（p418）
> 正文中写 "The data types shown in **Figure 7.7** display different tradeoffs..." ——此处应为 **Figure 8.9**（本章图），按上下文与图注判断为章节号笔误。

| 格式 | 位数 | 硬件支持 |
| --- | --- | --- |
| FP32 | 32 | 通用，高精度但显存大 |
| FP16 | 16 | 通用 |
| **BF16** | 16 | **NVIDIA Ampere（A100 / A30）起支持；Turing（T4 / T40）不支持** |

**朴素量化：absmax 与 zero-point**（p419）

> [!info] 建议复习原书图表：第 419 页 - 图 8.10
> 图 8.10 演示在 `[-3.0, 3.2]` 范围内对权重 `0.1` 做 absmax 与 zero-point 量化。
> **核心结论**：两种朴素方法都靠"缩放 + 取整"把 FP 权重压到 INT8，必然引入**舍入误差**；zero-point 额外引入偏移量以处理**非对称分布**。

**Absmax 量化**：把权重按绝对值最大值缩放到 `[-127, 127]`。

$$\text{scale} = \frac{127}{\max(|X|)}, \quad X_{quant} = \text{round}(\text{scale} \cdot X)$$

```python
import torch
def absmax_quantize(X):
    # Calculate scale
    scale = 127 / torch.max(torch.abs(X))
    # Quantize
    X_quant = (scale * X).round()
    return X_quant.to(torch.int8)
```

**Zero-point 量化**：考虑非对称分布，映射到 `[-128, 127]` 并引入 zero-point 偏移。

$$\text{scale} = \frac{255}{x_{range}}, \quad x_{range} = \max(X) - \min(X), \quad zp = \text{round}(-\text{scale} \cdot \min(X) - 128)$$

```python
def zeropoint_quantize(X):
    # Calculate value range (denominator)
    x_range = torch.max(X) - torch.min(X)
    x_range = 1 if x_range == 0 else x_range
    # Calculate scale
    scale = 255 / x_range
    # Shift by zero-point
    zeropoint = (-scale * torch.min(X) - 128).round()
    # Scale and round the inputs
    X_quant = torch.clip((X * scale + zeropoint).round(), -128, 127)   # 原文抽取截断
    return X_quant.to(torch.int8)
```

> [!note] 原文数值缺失，此处按公式自行演算（p420-421）
> 原书的具体数字（`scale`、`zero-point`、量化后的整数值、反量化结果与舍入误差）在 PDF 抽取中**全部丢失**（只留下空公式位）。
> 按书中断言的范围 `[-3.0, 3.2]` 与权重 `0.1` 复算：
> - **absmax**：scale = 127/3.2 = 39.6875 → 0.1 × 39.6875 = 3.96875 → round = **4**；反量化 4/39.6875 = **0.10079**，误差约 **0.0008**。
> - **zero-point**：x_range = 3.2 − (−3.0) = 6.2 → scale = 255/6.2 ≈ 41.129 → zp = round(41.129×3.0 − 128) = **−5**；量化 round(0.1×41.129 − 5) = **−1**（与 absmax 的 4 不同）。
> 以上为**推算值**，请以原书印刷版核对。

> [!warning] Outlier features：朴素量化的致命伤（p421）
> LLM 中存在**极端权重值**（约占总量 **0.1%**），会显著干扰量化、拉低其他值的精度。
> **不能丢弃**这些离群点，否则模型性能直接退化（见图 8.11）。

**LLM.int8()**（Dettmers et al., 2022）——混合精度量化方案：

1. 用自定义阈值**提取**含离群特征的列；
2. 离群部分用 **FP16**、非离群部分用 **INT8**（vector-wise quantization）**分别做矩阵乘**；
3. 反量化非离群结果，与离群结果合并，得到 **FP16** 最终输出。

| 效果 | 代价 |
| --- | --- |
| 显存**近乎减半** | 大模型上推理**约慢 20%** |
| 相对 FP32 **性能退化 < 1%** | |

> [!info] 建议复习原书图表：第 422 页 - 图 8.11
> 图 8.11 展示权重矩阵中的离群值分布。
> **核心结论**：离群值虽只占 0.1%，却是量化误差的主要来源，必须"特殊照顾"而非截断。

```python
from transformers import AutoModelForCausalLM
model_name = "meta-llama/Meta-Llama-3-8B-Instruct"
model = AutoModelForCausalLM.from_pretrained(model_name, device_map=..., load_in_8bit=True)  # 原文截断
```

**NF4**（Dettmers et al., 2023）：**4-bit** 精度格式，为第 5 章的 [[QLoRA]] 设计，已集成进 transformers，但**依赖 bitsandbytes**：

```python
from transformers import AutoModelForCausalLM
model_name = "meta-llama/Meta-Llama-3-8B-Instruct"
model = AutoModelForCausalLM.from_pretrained(model_name, device_map=..., load_in_4bit=True)  # 原文截断
```

##### 8.3.2 Quantization with GGUF and llama.cpp（p423）

| 特性 | 说明 |
| --- | --- |
| 项目 | **llama.cpp**，Georgi Gerganov 的开源 **C++** 推理库 |
| 地位 | **最流行的量化方案**，HF Hub 上量化模型最多 |
| 硬件覆盖 | 不依赖 CUDA 等闭源硬件库 → **可跑 CPU 与 Android**；也可**把层卸载到 GPU** 加速 |
| 兼容优化 | FlashAttention-2、speculative decoding |
| 格式 | **GGUF**：存储 tensor 与 metadata，加速模型加载；支持 **1-bit 到 8-bit** |
| 生态 | 后端 `llama-cpp-python`、框架 LangChain；前端 llama.cpp server、**LM Studio**、**Text Generation Web UI** |

**GGUF 命名与质量档位**（p424）：

| 变体 | 位宽 | 质量评价 |
| --- | --- | --- |
| IQ1_S / IQ1_M | 1-bit | 非常低 |
| IQ2_XXS/XS/S/M、**Q2_K** | 2-bit | 普遍偏低，但 IQ2 **对大模型可用** |
| IQ3_XXS/XS/S/M、Q3_K_S/M/L | 3-bit | 偏低，但**对大模型可用** |
| **IQ4_XS/NL、Q4_K_S/M、Q4_0/1** | 4-bit | **质量好，大多数模型可用**（最常用档） |
| Q5_K_S/M、Q5_0/1 | 5-bit | 高 |
| Q6_K | 6-bit | 很高 |
| Q8_0 | 8-bit | 最高 |

**GGUF 的块量化原理**（p424）：把值**分组为 block** 后降到低精度。

- **Q4_0**（legacy）：每 block **32 个值**，按块内最大权重缩放量化。
- **Q4_1**：额外加入块内最小值。
- **Q4_K**：分成 **super-block**（8 个 block × 32 值），block 的 scale 与 min **再用 6 bit 更高精度量化**。
- **IQ4_XS**（i-quant）：受 **QuIP#** 启发，保证每 8 个一组中**正负量化符号数量各为偶数**，并用特定 lattice 存储幅值。

**实操：在 Colab 免费 T4 上量化为 GGUF**（p424-426）：

```bash
# 1. 安装 llama.cpp
!git clone https://github.com/ggerganov/llama.cpp
!cd llama.cpp && git pull && make clean && LLAMA_CUBLAS=1 make   # 原文抽取截断
!pip install -r llama.cpp/requirements.txt

# 2. 下载待转换模型
MODEL_ID = "mlabonne/EvolCodeLlama-7b"
MODEL_NAME = MODEL_ID.split('/')[-1]
!git lfs install
!git clone https://huggingface.co/{MODEL_ID}

# 3. 先转 FP16（所有 GGUF 量化类型的中间产物；llama.cpp 有多个转换脚本，适配不同模型）
fp16 = f"{MODEL_NAME}/{MODEL_NAME.lower()}.fp16.bin"
!python llama.cpp/convert.py {MODEL_NAME} --outtype f16 --outfile {fp16}   # 原文抽取截断

# 4. 选格式并量化（T4 上可能耗时一小时）
METHOD = "q4_k_m"
qtype = f"{MODEL_NAME}/{MODEL_NAME.lower()}.{method.upper()}"   # 原文此处大小写疑似笔误：METHOD vs method
!./llama.cpp/quantize {fp16} {qtype} {METHOD}
```

```python
# 5. 上传到 Hugging Face Hub
from huggingface_hub import create_repo, HfApi
hf_token = ""   # Specify your token
username = ""   # Specify your username
api = HfApi()
create_repo(repo_id=f"{username}/{MODEL_NAME}-GGUF", repo_type="model",
            exist_ok=True, token=hf_token)
api.upload_folder(folder_path=MODEL_NAME,
                  repo_id=f"{username}/{MODEL_NAME}-GGUF",
                  allow_patterns=f"*.gguf", token=hf_token)
```

> [!warning] 原文不一致（p425）
> 步骤 4 中变量定义为大写 `METHOD = "q4_k_m"`，但下一行 f-string 里用的是小写 `method.upper()`，且 `METHOD` 又被传给 `quantize`。
> **按原文照录未作修正**；实际运行时需统一为同一变量名。

##### 8.3.3 Quantization with GPTQ and EXL2（p427）

| 对比 | GGUF / llama.cpp | GPTQ / EXL2 |
| --- | --- | --- |
| 目标硬件 | CPU 为主 + GPU offload | **专用 GPU**，推理速度更快 |
| 吞吐 | 一般 | **EXL2 + ExLlamaV2 吞吐最高** |

两者都基于 **GPTQ 算法**（Frantar et al., 2023），它改进 **OBQ（Optimal Brain Quantization）** 以高效处理大矩阵：

1. 对 **Hessian 逆做 Cholesky 分解**，保证数值稳定；
2. **不严格按序量化**，而是**批量处理**权重，迭代更新列与关联 block；
3. 使用 **lazy batch updates**，降低计算冗余与显存瓶颈。

**EXL2 的独特优势**（p427）：

- GPTQ **只能 4-bit**；EXL2 **高度可定制**，支持 **2-8 bit 之间的任意比特率**（如 2.3、3.5、6.0）。
- 可对**每个线性层应用多个量化级别**——重要权重给更高 bit。
- 参数自动选择：对同一矩阵量化多次，挑**在目标比特率下量化误差最小**的组合。
- 实战效果：**70B 模型以 2.55-bit 精度跑在单张 24 GB GPU 上**。

```bash
# 1. 源码安装 ExLlamaV2
!git clone https://github.com/turboderp/exllamav2
!pip install -e exllamav2

# 2. 下载模型
MODEL_ID = "meta-llama/Llama-2-7b-chat-hf"
MODEL_NAME = MODEL_ID.split('/')[-1]
!git lfs install
!git clone https://huggingface.co/{MODEL_ID}

# 3. 下载校准数据集（WikiText-103，Wikipedia 高质量文章，衡量量化误差的标准选择）
!wget https://huggingface.co/datasets/wikitext/resolve/...   # 原文抽取截断

# 4. 按给定精度（例：4.5）量化
!mkdir quant
!python exllamav2/convert.py \
    -i {MODEL_NAME} \
    -o quant \
    -c wikitext-test.parquet \
    -b 4.5
```

> [!note] 生态支持度（p429）
> GPTQ / EXL2 **不如 GGUF 普及**：例如 **LM Studio 目前不集成**它们。
> 可用替代：oobabooga 的 **Text Generation Web UI**；同时**已直接集成进 transformers**，**TGI** 支持，**TensorRT-LLM** 支持 GPTQ。

##### 8.3.4 Other quantization techniques（p429）

| 技术 | 要点 |
| --- | --- |
| **AWQ**（Lin et al., 2023/2024） | **Activation-aware Weight Quantization**：按**激活幅值**（而非权重幅值）识别并保护重要权重，对其施加最优 **per-channel scaling**；**不依赖反向传播或重建**，因此不会对校准集过拟合。与 GPTQ/EXL2 思路不同但效果接近，**略慢**。TGI / vLLM / TensorRT-LLM 均集成 |
| **QuIP#**（Quantization with Incoherence Processing） | 面向 **1-2 bit 极端量化**，更好地保持原模型性能 |
| **HQQ**（Half-Quadratic Quantization） | 同上，针对极端量化区间 |

> [!tip] 极端量化的价值区间（p430）
> **30B 以上**的模型量化到 1-2 bit 后，可以**比 7B / 13B 模型占用更少空间，同时输出质量更高**。这是个值得押注的趋势。

##### 8.3.5 三大推理引擎特性对比（p430）

> [!info] 建议复习原书图表：第 430 页 - 表 8.1
> 表 8.1 汇总 TGI / vLLM / TensorRT-LLM 的特性支持矩阵。
> **核心结论**：**Continuous batching、FlashAttention-2、PagedAttention、Tensor parallelism、AWQ** 三家全支持；**Speculative decoding 只有 TGI 打勾**；**Pipeline parallelism 只有 TensorRT-LLM**；**EXL2 只有 TGI**；GPTQ 为 vLLM + TensorRT-LLM。

| Technique | TGI | vLLM | TensorRT-LLM |
| --- | --- | :-: | :-: |
| Continuous batching | ✓ | ✓ | ✓ |
| Speculative decoding | ✓ | — | — |
| FlashAttention-2 | ✓ | ✓ | ✓ |
| PagedAttention | ✓ | ✓ | ✓ |
| Pipeline parallelism | — | — | ✓ |
| Tensor parallelism | ✓ | ✓ | ✓ |
| GPTQ | — | ✓ | ✓ |
| EXL2 | ✓ | — | — |
| AWQ | ✓ | ✓ | ✓ |

#### 8.4 Summary（p431）

- 推理优化 = 部署 LLM 的关键环节，目标是**降延迟、提吞吐、省显存**。
- **生成过程优化**：speculative decoding（并行猜多 token）、FlashAttention-2（优化注意力）。
- **模型并行**：data / pipeline / tensor 三种，把计算分摊到多 GPU。
- **权重量化**：GGUF、EXL2 等格式进一步省显存、提速度，代价是**输出质量上可权衡的取舍**。
- 技术选型取决于：**可用硬件、期望延迟、期望吞吐**；组合使用（continuous batching + speculative decoding + 高级注意力 + 模型并行）才能最大化效率。

> [!note] 下章衔接（p431-432）
> 第 4 章只实现了 **ingestion pipeline**（RAG 的一部分）。第 9 章将补完 **retrieval 与 generation** 组件，并集成进推理流水线。

#### 8.5 References（p432）

| 主题 | 文献 / 链接 |
| --- | --- |
| TGI | Hugging Face, Text Generation Inference（2022） |
| **PagedAttention / vLLM** | W. Kwon, Z. Li, S. Zhuang, Y. Sheng, L. Zheng, C.H. Yu, J.E. Gonzalez, H. Zhang, I. Stoica（2023）— *原文重复列出两次* |
| TensorRT-LLM | NVIDIA（2023） |
| **Speculative Decoding** | Y. Leviathan, M. Kalman, Y. Matias, Fast Inference from Transformers via Speculative Decoding（2023） |
| **Medusa** | T. Cai, Y. Li, Z. Geng, H. Peng, J.D. Lee, D. Chen, T. Dao（2024） |
| DeepSpeed Inference | R.Y. Aminabadi et al.（2022） |
| **GPipe（流水线并行）** | Y. Huang et al.（2019） |
| PiPPy | K. James Reed, PyTorch Pipeline Parallelism（2022） |
| **Megatron-LM（张量并行）** | M. Shoeybi, M. Patwary, R. Puri et al.（2020）— *正文写作 2019* |
| NVIDIA 推理优化博客 | Verma and Vaidya, Mastering LLM Techniques: Inference Optimization（2023） |
| **LLM.int8()** | T. Dettmers, M. Lewis, Y. Belkada, L. Zettlemoyer（2022） |
| **llama.cpp** | G. Gerganov（2023） |
| **GPTQ** | E. Frantar, S. Ashkboos, T. Hoefler, D. Alistarh（2023） |
| exllamav2 | turboderp（2023）— *原文写作 "Tuboderp"* |
| **AWQ** | J. Lin, J. Tang, H. Tang, S. Yang, W.-M. Chen, W.-C. Wang, G. Xiao, X. Dang, C. Gan, S. Han（2024） |

---

### 第 9 章 RAG Inference Pipeline：RAG 推理流水线（p435）

> [!tip] 本章定位
> 第 4 章做了 RAG 的 **feature pipeline**（灌库）；本章做 **inference pipeline**（用库）。
> 三大主题：理解 RAG 推理架构 / 探索 advanced RAG 技术 / 实现 RAG 推理流水线。
> 关键判断：**"魔法发生在 retrieval 这一步，而不是调 LLM 那一步"**——绝大多数 RAG 推理代码与高级逻辑都在检索模块里。

> [!abstract] 模块划分（p435-436）
> RAG 方法论上可拆三个模块：**retrieval** / **augment the prompt** / **generate the answer**。
> 本书只实现**两个核心 Python 模块**（检索 + 调 LLM），**不给 prompt 增强单独开模块**——原文明确说那会是 **overengineering**，要避免。
> 第 10 章再把微调好的 LLM Twin 部署到 **AWS SageMaker inference endpoint**。

#### 9.1 Understanding the LLM Twin's RAG inference pipeline（p436）

> [!info] 建议复习原书图表：第 437 页 - 图 9.1
> 图 9.1 是 RAG 推理流水线架构总览：输入 query → retrieval module 取上下文 → 调 SageMaker 上的 LLM 生成答案。
> **核心结论**：**feature pipeline 与 retrieval module 是两个独立进程**——前者在另一台机器上按计划跑着灌库，后者在推理流水线里**按请求按需调用**。

**关注点分离带来的收益**（p438）：向量库始终被最新数据填充（**feature freshness**），而检索模块在每次请求时都能拿到最新特征。

**端到端 8 步流程**（p438-439）：

| 步骤 | 说明 |
| --- | --- |
| 1. **User query** | 用户输入，如 "Write an article about..." |
| 2. **Query expansion** | 把原始 query 扩展成 **xN 个** query，覆盖不同方面/解读；当原始 query **太窄或太模糊**时尤其关键 |
| 3. **Self-querying** | 从 query 抽取元数据（如作者名），作为**向量检索的过滤器**，剔除无关点，**更准更快** |
| 4. **Filtered vector search** | 嵌入每个 query 并做相似度搜索，取每个搜索的 top K；共执行 **xN 次搜索** |
| 5. **Collecting results** | 聚合 xN 次搜索结果 → 得到 **N × K** 个 chunk（articles / posts / repositories 混合） |
| 6. **Reranking** | 用 **neural cross-encoder** 给每个 chunk 打 0-1 分（1 = 完全相关），排序后取 **top K** |
| 7. **Build prompt & call LLM** | 把 K 个 chunk 拼成字符串 + prompt 模板 + 用户 query → 发给 SageMaker endpoint |
| 8. **Answer** | 等待生成，把结果返回给用户 |

#### 9.2 Exploring the LLM Twin's advanced RAG techniques（p440）

> [!note] 三段式映射（p440）
> - **Pre-retrieval**：Query expansion + Self-querying
> - **Retrieval**：Filtered vector search
> - **Post-retrieval**：Reranking

##### 9.2.1 基础接口与领域实体（p440）

```python
from abc import ABC, abstractmethod
from langchain.prompts import PromptTemplate
from pydantic import BaseModel

class PromptTemplateFactory(ABC, BaseModel):
    @abstractmethod
    def create_template(self) -> PromptTemplate:
        pass
```

> [!note] 为什么还用 LangChain（p440）
> 本书刻意**不重度依赖 LangChain**（要自己实现以理解背后的工程），但 `PromptTemplate` 这类对象"**有用且不隐藏太多功能**"，可以加速开发。

```python
from typing import Any
from llm_engineering.domain.queries import Query

class RAGStep(ABC):
    def __init__(self, mock: bool = False) -> None:
        self._mock = mock          # mock 模式：跳过调 LLM，省成本、便于调试

    @abstractmethod
    def generate(self, query: Query, *args, **kwargs) -> Any:
        pass
```

**Query 领域实体**（p441-443）——继承第 4 章的 `VectorBaseDocument`（OVM），因此 query 可方便地存取到向量库：

```python
from pydantic import UUID4, Field
from llm_engineering.domain.base import VectorBaseDocument
from llm_engineering.domain.types import DataCategory

class Query(VectorBaseDocument):
    content: str
    author_id: UUID4 | None = None
    author_full_name: str | None = None
    metadata: dict = Field(default_factory=dict)
    class Config:
        category = DataCategory.QUERIES

    @classmethod
    def from_str(cls, query: str) -> "Query":
        return Query(content=query.strip("\n "))   # 统一清洗：去掉首尾空白与换行

    def replace_content(self, new_content: str) -> "Query":
        return Query(
            id=self.id,                            # 保留原 id
            content=new_content,
            author_id=self.author_id,              # 保留元数据
            author_full_name=self.author_full_name,
            metadata=self.metadata,
        )

class EmbeddedQuery(Query):
    embedding: list[float]
    class Config:
        category = DataCategory.QUERIES
```

| 字段 | 用途 |
| --- | --- |
| `content` | 用户输入 query 字符串 |
| `author_id` | 可选的 UUID4，从 query 抽取，**用作向量检索的过滤器**（只取该作者的 chunk） |
| `author_full_name` | 可选字符串，用于查询 `author_id` |
| `metadata` | 额外元数据字典，默认空 dict |
| `EmbeddedQuery.embedding` | 在 Query 之上加 embedding 字段，封装向量搜索所需的全部数据 |

##### 9.2.2 Query expansion（p444）

> [!question] 问题（p445）
> 典型检索只用**原始问题的一个向量**去查，**只覆盖嵌入空间的一小块区域**。若 embedding 没包含 query 的全部信息或细微差别，检索到的上下文就不相关——**语义相关但不邻近 query 向量的重要文档会被漏掉**。

**解法**：用 LLM 基于原问题生成**多个 query**，形成不同视角，嵌入后**命中嵌入空间中其他仍然相关的区域**，从而提高召回。

> [!warning] 代价与调优（p445）
> 从 1 次搜索变成 **xN 次**搜索 → **直接影响延迟**。
> 必须**实验不同的扩展数量**以满足应用要求；同时**并行化搜索**可大幅降延迟（本章末的 `ContextRetriever` 就是这么做的）。

> [!note] 术语
> Query expansion 也叫 **multi-query**；LangChain 的实现叫 `MultiQueryRetriever`。

```python
from langchain_openai import ChatOpenAI
from llm_engineering.domain.queries import Query
from llm_engineering.settings import settings
from .base import RAGStep
from .prompt_templates import QueryExpansionTemplate

class QueryExpansion(RAGStep):
    def generate(self, query: Query, expand_to_n: int) -> list[Query]:
        assert expand_to_n > 0, f"'expand_to_n' should be greater than 0"   # 原文抽取截断
        if self._mock:
            return [query for _ in range(expand_to_n)]   # mock：直接复制原 query

        query_expansion_template = QueryExpansionTemplate()
        prompt = query_expansion_template.create_template(expand_to_n=expand_to_n)  # 原文截断
        model = ChatOpenAI(model=settings.OPENAI_MODEL_ID, api_key=..., temperature=0)  # temperature=0 保证确定性

        chain = prompt | model                       # LangChain LCEL 管道
        response = chain.invoke({"question": query})
        result = response.content

        queries_content = result.strip().split(query_expansion_template.separator)  # 原文截断
        queries = [query]                            # 第一个永远是原始 query
        queries += [
            query.replace_content(stripped_content)
            for content in queries_content
            if (stripped_content := content.strip())
        ]
        return queries
```

```python
from langchain.prompts import PromptTemplate
from .base import PromptTemplateFactory

class QueryExpansionTemplate(PromptTemplateFactory):
    prompt: str = """You are an AI language model assistant. Your task is to generate
    {expand_to_n} different versions of the given user question to retrieve
    relevant documents from a vector database. By generating multiple perspectives
    on the user question, your goal is to help the user overcome some of the
    limitations of the distance-based similarity search.
    Provide these alternative questions separated by '{separator}'.
    Original question: {question}"""

    @property
    def separator(self) -> str:
        return "#next-question#"

    def create_template(self, expand_to_n: int) -> PromptTemplate:   # 原文截断
        return PromptTemplate(
            template=self.prompt,
            input_variables=["question"],
            partial_variables={                      # 运行时不可变
                "separator": self.separator,
                "expand_to_n": expand_to_n,
            },
        )
```

> [!tip] 关键设计点
> - 生成的是 `expand_to_n - 1` 个**新** query（不含原始那个）。
> - `separator = "#next-question#"` 是**唯一分隔串**，用于切分 LLM 输出。
> - `expand_to_n` 与 `separator` 走 **partial_variables**（运行时不可变），只有 `{question}` 每次调用变化。
> - **temperature=0** → 确定性输出。

**运行示例**（p449-450）：`python -m llm_engineering.application.rag.query_expansion`

```
Write an article about the best types of advanced RAG       # 原始 query
What are the most effective advanced RAG methods?           # 扩展 1
Can you provide an overview of advanced RAG methods?        # 扩展 2
```

> [!note] 模型可替换
> 全书示例用 **GPT-4o-mini**；由于 OpenAI 模型迭代快可能下线，**改 `.env` 里的 `OPENAI_MODEL_ID`** 即可切换。

##### 9.2.3 Self-querying（p450）

> [!question] 问题（p450-451）
> 把 query 嵌入向量空间后，你**无法保证用例所需的所有方面都有足够信号**。例如你想 100% 确保检索依赖用户输入里的 **tags**——但 embedding 里留给 tag 的信号不可控。
> 同理适用于 **IDs、names、categories** 等任何想参与检索的元数据。

**解法**：用 LLM **把关键元数据显式抽取出来**，与向量搜索**一起作为过滤器**使用。LLM Twin 用例中抽取的是**作者名**。

```python
class SelfQuery(RAGStep):
    def generate(self, query: Query) -> Query:
        if self._mock:
            return query

        prompt = SelfQueryTemplate().create_template()
        model = ChatOpenAI(model=settings.OPENAI_MODEL_ID, api_key=..., temperature=0)  # 原文截断

        chain = prompt | model
        response = chain.invoke({"question": query})
        user_full_name = response.content.strip("\n ")

        if user_full_name == "none":      # 没抽到用户名 → 原样返回
            return query

        first_name, last_name = utils.split_user_full_name(user_full_name)   # 原文截断
        user = UserDocument.get_or_create(first_name=first_name, last_name=last_name)  # 原文截断

        query.author_id = user.id
        query.author_full_name = user.full_name
        return query
```

**SelfQueryTemplate**（p453-454）——用 **few-shot** 引导模型在多种情形下如何作答：

```
You are an AI language model assistant. Your task is to extract information from a
user question. The required information that needs to be extracted is the user name or id.
Your response should consist of only the extracted user name or id, nothing else.
If the user question does not contain any user name or id, respond with "none".

For example:
QUESTION 1:  My name is Paul Iusztin and I want a post about...
RESPONSE 1:  Paul Iusztin
QUESTION 2:  I want to write a post about...
RESPONSE 2:  none
QUESTION 3:  My user id is 1345256 and I want to write a post about...
RESPONSE 3:  1345256

User question: {question}
```

> [!warning] 原文抽取不完整
> `SelfQueryTemplate` 的 prompt 原文在 PDF 抽取中**被截断成多行残片**（如 `The required information that needs to be extracted is the` 后直接断行）。上面是依据可见残片与 `QUESTION/RESPONSE` 示例**还原的语义版本**，请以 GitHub 源码 `prompt_templates.py` 为准。

**运行示例**（p455）：`python -m llm_engineering.application.rag.self_query`

```
Extracted author_id: 900fec95-...
Extracted author_full_name: Paul Iusztin
```

##### 9.2.4 Filtered vector search（p455）

> [!question] 朴素向量搜索的两大问题
> 1. **准确性**：搜 "Java" 可能召回编程语言，也可能召回**印尼的爪哇岛**——只看向量数值邻近度，不考虑上下文/类别细微差别，导致歧义或误导。
> 2. **可扩展性**：没有过滤就要在**整个向量空间**上算相似度，数据集变大后**延迟显著上升**，实时/大规模场景不可接受。

**解法**：先用**元数据标签或类别**过滤，**缩小搜索空间**再做向量相似度计算 → 同时**提升准确性（剔除语义相似但上下文无关的文档）与延迟（比较次数变少）**。

> [!note] 为什么 self-query 属于 pre-retrieval 而 filtered search 属于 retrieval（p457）
> 元数据往往来自用户输入，必须先抽取（self-query，发生在**查询之前**）；而 filtered vector search 是对**查询过程本身**的优化。

**Qdrant 过滤写法**（p457-458）：

```python
from qdrant_client.models import FieldCondition, Filter, MatchValue

records = qdrant_connection.search(
    collection_name="articles",
    query_vector=query_embedding,
    limit=3,
    with_payload=True,
    query_filter=Filter(
        must=[
            FieldCondition(
                key="author_id",
                match=MatchValue(value=str("1234")),
            )
        ]
    ),
)
```

##### 9.2.5 Reranking（p458）

> [!question] 检索到的上下文里混着不相关 chunk 的三大危害（p458-459）
> 1. **Add noise**：干扰信息使 LLM 困惑。
> 2. **Make the prompt bigger**：token 成本上升；而且 **LLM 通常对上下文的首尾部分有偏倚**，塞太多反而**抓不住要点**。
> 3. **Become unaligned with your question**：chunk 是按"query 与 chunk 的 embedding 相似度"召回的，但 embedding 模型**未必针对你的问题调优** → 不相关的 chunk 也能拿高分。

> [!warning] 原文笔误（p459）
> 第三条小标题原文写作 "**Be come** unaligned with your question"，应为 "**Become**"。按原文照录并在此标注。

**解法**：用 **reranking**（常用 **neural cross-encoder**）把 **N × K** 个 chunk 按与原始问题的相关度重排，取 **top K**。
cross-encoder 比"embedding + cosine 距离"的初筛**更准确**（详见第 4 章 advanced RAG 概述）。

| 无 query expansion | 有 query expansion |
| --- | --- |
| 1. 检索 **> K** 个 chunk | 1. 检索 **N × K** 个 chunk |
| 2. rerank 重排 | 2. rerank 重排 |
| 3. 取 top K | 3. 取 top K |

> [!tip] 两者结合的威力（p460）
> 单独用 reranking 只是"**在同一个位置多捞一些**"；配合 query expansion 则是"**从空间中的多个位置各捞一些**"，候选池质量更高。

```python
from llm_engineering.application.networks import CrossEncoderModelSingleton
from llm_engineering.domain.embedded_chunks import EmbeddedChunk
from llm_engineering.domain.queries import Query
from .base import RAGStep

class Reranker(RAGStep):
    def __init__(self, mock: bool = False) -> None:
        super().__init__(mock=mock)
        self._model = CrossEncoderModelSingleton()

    def generate(self, query: Query, chunks: list[EmbeddedChunk], keep_top_k: int) -> list[EmbeddedChunk]:  # 原文截断
        if self._mock:
            return chunks
        query_doc_tuples = [(query.content, chunk.content) for chunk in chunks]   # 原文截断
        scores = self._model(query_doc_tuples)
        scored_query_doc_tuples = list(zip(scores, chunks, strict=True))          # 原文截断
        scored_query_doc_tuples.sort(key=lambda x: x[0], reverse=True)            # 原文截断
        reranked_documents = scored_query_doc_tuples[:keep_top_k]
        reranked_documents = [doc for _, doc in reranked_documents]               # 原文截断
        return reranked_documents
```

```python
from sentence_transformers.cross_encoder import CrossEncoder
from .base import SingletonMeta

class CrossEncoderModelSingleton(metaclass=SingletonMeta):
    def __init__(
        self,
        model_id: str = settings.RERANKING_CROSS_ENCODER_MODEL_ID,
        device: str = settings.RAG_MODEL_DEVICE,
    ) -> None:
        """A singleton class that provides a pre-trained cross-encoder model."""  # 原文截断
        self._model_id = model_id
        self._device = device
        self._model = CrossEncoder(model_name=self._model_id, device=self._device)
        self._model.model.eval()      # 切到 eval 模式

    def __call__(self, pairs: list[tuple[str, str]], to_list: bool = True) -> list[float]:  # 原文截断
        scores = self._model.predict(pairs)
        if to_list:
            scores = scores.tolist()
        return scores
```

> [!tip] 为什么要自己包一层 Singleton 而不直接用 CrossEncoder（p464）
> 1. **单例**：全局只加载一次模型，避免每次用都重复加载。
> 2. **自定义接口**：定义了自己的 cross-encoder（或任何 reranking 模型）接口 → **future-proof**。将来换成 API 版 reranker，只需**写一个遵循同一接口的新 wrapper 并替换**，其余代码不动。

#### 9.3 Implementing the LLM Twin's RAG inference pipeline（p464）

> [!warning] 本章的测试限制（p464-465）
> 本章**无法真正测通 LLM**——微调模型要到**第 10 章**才部署到 SageMaker。本章实现的检索模块可以独立跑通，端到端联调需等第 10 章。

##### 9.3.1 Implementing the retrieval module（p465）

> [!info] 建议复习原书图表：第 466 页 - 图 9.2
> 图 9.2 展示检索模块的搜索逻辑：`search()` 如何串联各步，self-query 抽出的作者信息如何进入 filtered vector search。
> **核心结论**：**每个 query 会对向量库发 3 次搜索**（articles / posts / repositories 各一次），每类取 **K/3** 条 → 合计 **≤ K** 条。

> [!info] 建议复习原书图表：第 468 页 - 图 9.3
> 图 9.3 展示结果处理流：xN 次搜索各返回 ≤ K 条 → 聚合为 **≤ N × K** → **去重** → 送 rerank → 按分排序 → 取 **top K**。
> **核心结论**：**去重是必需步骤**——不同扩展 query 之间结果会重叠；去重后结果数 ≤ K 而非恰好 K（某类别/作者过滤后不足 K/3 条时）。

```python
class ContextRetriever:
    def __init__(self, mock: bool = False) -> None:
        self._query_expander = QueryExpansion(mock=mock)
        self._metadata_extractor = SelfQuery(mock=mock)
        self._reranker = Reranker(mock=mock)

    def search(
        self,
        query: str,
        k: int = 3,
        expand_to_n_queries: int = 3,
    ) -> list:
        query_model = Query.from_str(query)
        query_model = self._metadata_extractor.generate(query_model)     # 1) self-query
        logger.info("Successfully extracted the author_id from the query.",  # 原文截断
                    author_id=query_model.author_id)

        n_generated_queries = self._query_expander.generate(query_model, expand_to_n=expand_to_n_queries)  # 2) 扩展
        logger.info("Successfully generated queries for search.",
                    num_queries=len(n_generated_queries))

        # 3) 并发执行所有扩展 query 的检索
        with concurrent.futures.ThreadPoolExecutor() as executor:
            search_tasks = [executor.submit(self._search, _query, k) for _query in n_generated_queries]  # 原文截断
            n_k_documents = [task.result() for task in concurrent.futures.as_completed(search_tasks)]    # 原文截断
            n_k_documents = utils.misc.flatten(n_k_documents)
            n_k_documents = list(set(n_k_documents))    # 去重（依赖 EmbeddedChunk 的 __hash__）

        # 4) rerank 并取 top k
        if len(n_k_documents) > 0:
            k_documents = self.rerank(query, chunks=n_k_documents, keep_top_k=k)   # 原文截断
        else:
            k_documents = []
        return k_documents
```

```python
    def _search(self, query: Query, k: int = 3) -> list[EmbeddedChunk]:
        assert k >= 3, "k should be >= 3"     # 因为要按 3 个类别均分

        def _search_data_category(
            data_category_odm: type[EmbeddedChunk], embedded_query: EmbeddedQuery
        ) -> list[EmbeddedChunk]:
            if embedded_query.author_id:
                query_filter = Filter(
                    must=[FieldCondition(key="author_id",
                                         match=MatchValue(value=str(embedded_query.author_id)))]
                )
            else:
                query_filter = None
            return data_category_odm.search(
                query_vector=embedded_query.embedding,
                limit=k // 3,                 # 三类均分
                query_filter=query_filter,
            )

        embedded_query: EmbeddedQuery = EmbeddingDispatcher.dispatch(query)   # 原文截断

        post_chunks = _search_data_category(EmbeddedPostChunk, embedded_query)          # 原文截断
        articles_chunks = _search_data_category(EmbeddedArticleChunk, embedded_query)   # 原文截断
        repositories_chunks = _search_data_category(EmbeddedRepositoryChunk, embedded_query)  # 原文截断
        retrieved_chunks = post_chunks + articles_chunks + repositories_chunks
        return retrieved_chunks

    def rerank(self, query: str | Query, chunks: list[EmbeddedChunk], keep_top_k: int) -> list[EmbeddedChunk]:  # 原文截断
        if isinstance(query, str):
            query = Query.from_str(query)
        reranked_documents = self._reranker.generate(query=query, chunks=chunks, keep_top_k=keep_top_k)  # 原文截断
        logger.info("Documents reranked successfully.", num_documents=len(reranked_documents))            # 原文截断
        return reranked_documents
```

> [!tip] 为什么复用 `EmbeddingDispatcher`（p470）
> 灌库（第 4 章 feature pipeline）和查询**必须用同一个 embedding 模型**，否则向量空间不一致，检索直接失效。复用同一个 `EmbeddingDispatcher` 类是最省心的保证方式。

**调用示例**（p471-472）：`poetry poe call-rag-retrieval-module`

```python
from loguru import logger
from llm_engineering.application.rag.retriever import ContextRetriever

query = """
        My name is Paul Iusztin.
        Could you draft a LinkedIn post discussing RAG systems?
        I'm particularly interested in:
            - how RAG works
            - how it is integrated with vector DBs and large language models
        """
retriever = ContextRetriever(mock=False)
documents = retriever.search(query, k=3)
logger.info("Retrieved documents:")
for rank, document in enumerate(documents):
    logger.info(f"{rank + 1}: {document}")
```

输出（p472-473）：返回 3 条 chunk，id 分别为 `541d6c22-...`、`5ce78438-...`、`0405a5da-...`。

> [!note] 元数据的额外价值（p473）
> 检索结果里带着**所用 embedding 模型、chunk 来源链接**等元数据 → 生成答案时可**直接作为引用列表**输出，**提升用户对结果的可信度**。

##### 9.3.2 Bringing everything together into the RAG inference pipeline（p473）

```python
def call_llm_service(query: str, context: str | None) -> str:
    llm = LLMInferenceSagemakerEndpoint(
        endpoint_name=settings.SAGEMAKER_ENDPOINT_INFERENCE, inference_component_name=...  # 原文截断
    )
    answer = InferenceExecutor(llm, query, context).execute()
    return answer

prompt = f"""
You are a content creator. Write what the user asked you to write.
User query: {query}
Context: {context}
          """

def rag(query: str) -> str:
    retriever = ContextRetriever(mock=False)
    documents = retriever.search(query, k=3)
    context = EmbeddedChunk.to_context(documents)
    answer = call_llm_service(query, context)
    return answer
```

> [!tip] 模块化带来的"五行为"（p475）
> 因为把每个 RAG 步骤都拆成了独立类，高层 `rag()` 被压缩到**五行代码**，就像 LangChain / LlamaIndex / Haystack 的高层 API 一样好用——但我们是**从零搭出来的**。
> 职责清晰还带来"**乐高式**"复用：可以只调 LLM 不带上下文，也可以把检索模块当作向量库之上的 query engine 单独使用。

##### 9.3.3 可选的进一步优化（p475）

> [!info] 建议复习原书图表：第 477 页 - 图 9.4
> 图 9.4 展示 **routing（路由）与 memory（记忆）**两种改进方案。
> **核心结论**：给聊天机器人加会话记忆、给检索加路由分类器，是本章实现之外最直接的两个增益点。

**① Conversation memory（会话记忆）**（p475-476）

- 存下所有用户 prompt 与生成的答案 → 聊天时能感知**完整对话**而非只看到最新一句。
- 历史会变长，为避免**超出上下文窗口**或**成本飙升**，必须做压缩：
  - **最简单**：只保留最近 K 条 → 缺点是 LLM **永远无法感知完整对话**。
  - **更好**：保留**对话摘要 + 最近 K 条回复**；摘要在每次用户 prompt / 生成答案后更新。

**② Router（路由）**（p477-478）

- 现状：每次搜索都向向量库发 **3 次**请求（每个数据类别一次）。
- 改进：在 query 与 search 之间加一个**多类别分类器**，预测这次要检索哪些类别 → 通常可**降到 1-2 次**。
  - 例：用户要写关于 RAG 的理论段落 → 只需查 articles。
  - 例：要写一段 RAG pipeline 的代码 → 需同时查 articles + repositories。
- 通常 router 用来**选模型**（GPT-4 vs 自托管 Llama 3.1），本书**改造它去优化检索步骤**。

**③ Hybrid search（混合检索）**（p478-479）

把**向量检索（embedding）**与**关键词检索（如 BM25）**合并。三步机制：

1. **Parallel processing**：query 同时走向量检索与 BM25，各自按自身标准召回一批文档。
2. **Score normalization**：两路分数**必须归一化**才能比较——因为向量检索与 BM25 的**打分尺度完全不同**。
3. **Result merging**：归一化后的分数通常通过**加权求和**合并成最终排序；调权重即可微调"偏语义"还是"偏关键词"。

> [!tip] 为什么混合检索有效
> 向量检索能识别**同义词与相关概念**（避免因用词差异漏掉相关信息）；关键词检索能**强调包含关键术语的文档**（技术领域的专有名词尤其重要）。

**④ Multi-index vector structures（多索引）**（p479）

- 现状：只用 **content** 一个字段的 embedding 建索引。
- 改进：把**多个字段**组合起来建索引，例如 content + **platform（发布平台）** + **published time（发布时间）**。
- 理由：不同平台内容类型不同；越新的内容通常越相关。
- 工具：**Superlinked**（向量计算框架，支持 RAG / 推荐 / 语义搜索，可直接把服务部署成 RESTful API）。

```python
from superlinked.framework.common.schema.id_schema_object import IdField
from superlinked.framework.common.schema.schema import schema
from superlinked.framework.common.schema.schema_object import String
… # Other Superlinked imports.

@schema
class ArticleSchema:
    id: IdField
    platform: String
    content: String

article = ArticleSchema()

articles_space_content = TextSimilaritySpace(
    text=chunk(article.content, chunk_size=500, chunk_overlap=100),   # 原文抽取截断
    model=settings.EMBEDDING_MODEL_ID,
)
articles_space_plaform = CategoricalSimilaritySpace(   # 原文拼写：plaform（应为 platform）
    category_input=article.platform,
    categories=["medium", "substack", "wordpress"],
    negative_filter=-5.0,
)
article_index = Index(
    [articles_space_content, articles_space_plaform],
    fields=[article.author_id],
)
```

> [!warning] 原文笔误（p480）
> 变量名写作 `articles_space_plaform`，漏了字母 `t`（应为 `platform`）。按原文照录并标注。

#### 9.4 Summary（p481）

- 从 RAG 系统软件架构入手，聚焦检索模块内的 advanced RAG 方法：**query expansion、self-querying、filtered vector search、reranking**。
- 写出模块化的 `ContextRetriever` 类，把各组件统一在单一接口之下。
- 最后用单个 `rag()` 函数串起**检索 → prompt 增强 → 调 LLM**。
- 本章**无法测通 LLM**（尚未部署），第 10 章将完成 SageMaker 部署、推理接口与 **FastAPI** 业务层。

> [!note] 工程方法论（p481）
> LLM 与 RAG 领域是**实验性的**。正确做法是：**快速搭出一个能跑通、但未必最优的端到端方案**，再基于用户反馈不断迭代实验——这是行业标准实践，能在产品生命周期早期就交付业务价值。

#### 9.5 References（p482）

| 主题 | 链接 |
| --- | --- |
| Superlinked：社交媒体数据实时检索系统 | https://superlinked.com/vectorhub/articles/real-time-retrieval-system-social-media-data |
| 从零构建 Router（LlamaIndex） | https://docs.llamaindex.ai/en/stable/examples/low_level/router/ |
| 给 chatbot 加 memory（LangChain） | https://python.langchain.com/docs/how_to/chatbots_memory/#summary-memory |
| Self-querying 检索（LangChain） | https://python.langchain.com/docs/how_to/self_query/ |
| 子链间路由（LangChain） | https://python.langchain.com/docs/how_to/routing/#routing-by-semantic-similarity |
| MultiQueryRetriever（LangChain） | https://python.langchain.com/docs/how_to/MultiQueryRetriever/ |
| Hybrid Search 详解（Weaviate, 2023-01-03） | https://weaviate.io/blog/hybrid-search-explained |
| Paul Iusztin：4 Advanced RAG Algorithms You Must Know（Decoding ML, 2024-08-20） | https://medium.com/decodingml/the-4-advanced-rag-algorithms-you-must-know-to-implement-5d0c7f1199d2 |
| Leonie Monigatti：Advanced RAG 理论与实现（2024-02-19） | https://towardsdatascience.com/advanced-retrieval-augmented-generation-from-theory-to-llamaindex-implementation-4de1464a9930 |
| 多属性向量搜索（Superlinked） | https://superlinked.com/vectorhub/articles/multi-attribute-semantic-search |
| 用 Hybrid Search & Reranking 优化 RAG（Superlinked） | https://superlinked.com/vectorhub/articles/optimizing-rag-with-hybrid-search-reranking |
| 单例模式（Refactoring.Guru） | https://refactoring.guru/design-patterns/singleton |
| 用 Ragas 可视化与评估 RAG（M. Stoll, 2024-09-07） | https://towardsdatascience.com/visualize-your-rag-data-evaluate-your-retrieval-augmented-generation-system-with-ragas-fc2486308557 |
| 用 LLM 做检索与重排（LlamaIndex） | https://www.llamaindex.ai/blog/using-llms-for-retrieval-and-reranking-23cf2d3a14b6 |

---

### 第 10 章 Inference Pipeline Deployment：推理流水线部署（p485）

> [!tip] 本章定位
> 部署是 ML 应用生命周期里**创造最多业务价值**的阶段——模型到这一步才真正触达用户。
> 六大主题：部署类型选择标准 / 三种推理部署类型 / 单体 vs 微服务 / LLM Twin 部署策略 / 实际部署（SageMaker + FastAPI）/ 自动扩缩容。

> [!abstract] 部署的两大前提（p485）
> 1. 模型需要**昂贵算力** + **访问最新特征** → 必须精心设计部署策略，满足 **latency / throughput / cost** 要求。
> 2. 用 LLM 就必须考虑第 8 章的推理优化（如[[量化]]）；要自动化部署流程就必须用 **MLOps** 最佳实践（如 **model registry** 做版本管理与跨设施共享）。

#### 10.1 Criteria for choosing deployment types（p486）

每个 ML 应用都有**四大需求**：**throughput（吞吐）/ latency（延迟）/ data（数据）/ infrastructure（基础设施）**。
它们之间**永远存在权衡**，且直接影响用户体验。

##### 10.1.1 Throughput and latency（p487）

| 概念 | 定义 | 说明 |
| --- | --- | --- |
| **Throughput** | 系统在给定时间内能处理的推理请求数，通常 **RPS（requests per second）** | 高吞吐需要可扩展、健壮的基础设施（多高端 GPU 的机器/集群） |
| **Latency** | 从收到单个请求到返回结果的时间 | = **网络 I/O + 序列化/反序列化 + LLM 推理时间** |

> [!warning] 反直觉：低延迟 ≠ 高吞吐（p488）
> 一般直觉：延迟越低吞吐越高（100 ms/请求 → 10 RPS；10 ms/请求 → 100 RPS）。
> **但一旦引入 batching，关系会反转**：
> - 20 个批处理请求在 100 ms 内完成 → 延迟 100 ms，吞吐 **200 RPS**。
> - 60 个请求在 200 ms 内完成 → 延迟 200 ms，吞吐 **300 RPS**。
> 即**延迟升高反而吞吐更高**。所以批处理时必须同时守住"**可接受的最低延迟**"这条线。

低延迟系统需要更贵的基础设施：更快的处理器、更低的网络延迟、甚至 **edge computing**。

##### 10.1.2 Data（p488）

模型服务关注的是**模型的输入与输出**——格式、体量、复杂度。

> [!note] 数据决定系统如何配置
> 输入**结构化数据输出一个概率**的模型，与输入文本（甚至图像）**输出一串字符**的 LLM，设计完全不同。
> 数据的**类型与大小**直接决定延迟与吞吐。

##### 10.1.3 Infrastructure（p489）

底层硬件、软件、网络与系统架构。

| 目标 | 要求 |
| --- | --- |
| 高吞吐 | 可扩展基础设施：并行处理、分布式系统、高端 GPU |
| 低延迟 | 更快的 CPU/GPU 或专用硬件 |

> [!warning] 成本陷阱（p489）
> 在**批处理**的前提下追求低延迟，往往要**牺牲吞吐** → 硬件**无法满载** → 每秒处理请求数减少 → **空闲算力** → **单请求成本上升**。
> 因此**选对机型是成本优化的关键**。
> 另：**离线训练主要优化吞吐，在线推理主要优化延迟**（p490）。

**选型前必答的问题清单**（p490）：

1. 吞吐要求？（需给出 **minimum / average / maximum** 三档统计）
2. 系统需同时处理多少请求？（1 / 10 / 1,000 / 1,000,000…）
3. 延迟要求？（1 ms / 10 ms / 1 s…）
4. 系统如何扩缩容？（依据 CPU 负载、请求数、**队列长度**、数据量，或组合）
5. 成本要求？
6. 处理什么类型数据？（图像 / 文本 / 表格）
7. 数据多大？（100 MB / 1 GB / 10 GB）

> [!warning] 用户体验红线（p490-491）
> 模型再惊艳，**用户等太久或经常崩，就会换到"不那么准但稳定"的竞品**。
> 引用数据：Google 2016 年研究发现 **53% 的移动访问会在页面加载超过 3 秒时被放弃**。

#### 10.2 Understanding inference deployment types（p491）

> [!info] 建议复习原书图表：第 493 页 - 图 10.1
> 图 10.1 展示推理部署的三种基本架构：**online real-time / asynchronous / offline batch transform**。
> **核心结论**：三者之间是在 **latency、throughput、cost** 上做权衡。

选型还需考虑（p491-492）：用户如何与模型交互（直接像 chatbot 用，还是藏在系统里做安全分类器）、**预测新鲜度**要求、流量形态（持续平稳还是有尖峰）。

##### 10.2.1 Online real-time inference（p493）

| 协议 | 特点 |
| --- | --- |
| **REST API** | 更易用但更慢，用 **JSON** 传数据；对外公开服务的首选（**OpenAI API 就是 REST**） |
| **gRPC** | 更快，但灵活性与通用性下降：客户端要实现 **protobuf schema**（比 JSON 繁琐）；好处是 protobuf 可编译成字节，**网络传输快得多** → 常用于**同一 ML 系统内部的内部服务** |

- 交互是**同步**的：客户端发 HTTP 请求 → 服务立即处理 → **同一响应里返回结果**，客户端阻塞等待。
- 基础设施要求：**低延迟、高响应**；**负载均衡**（均匀分发流量）+ **自动扩缩容** + **高可用**。
- LLM 场景：**ChatGPT / Claude 常用 WebSocket 逐 token 流式推送**，让交互更跟手。其他例子：embedding / reranking 服务、TikTok 这类在线推荐引擎。

> [!warning] 缺点（p494）
> **难以扩展**，且**低流量期资源闲置**。

##### 10.2.2 Asynchronous inference（p494）

客户端发请求 → 服务**确认并放入队列** → 客户端**不等待** → 服务异步处理。

| 环节 | 做法 |
| --- | --- |
| 结果投递 | 按结果大小放入**另一个队列**或**专用对象存储** |
| 客户端取结果 | **轮询（polling）** 或 **推送通知（notification）** |
| 资源效率 | 请求存在队列里，**可以限定并行机器数的上限** |

> [!tip] 核心收益：抗尖峰（p495）
> 例：电商平时 10 RPS 由 2 台机器处理；促销时飙到 **100 RPS**。
> 不需要把 VM 扩 10 倍（成本爆炸），而是**排队**，同样 2 台 VM 按自己节奏处理，**不会失败**。
> 另一个收益：任务耗时长（如**超过 5 分钟**）时，不必让客户端阻塞等待。

> [!warning] 代价（p495-496）
> **延迟更高**（不适合时延敏感场景）、**实现与基础设施更复杂**。
> 定位：介于 online 与 offline 之间，**"不太在意延迟、但极度想优化成本"**时的稳健选择。
> 典型用例：**文档关键词抽取、用 LLM 做摘要、在视频上跑 deep-fake 模型**；如果把自动扩缩容设计好，也可用于电商在线推荐。
> 本质：**你愿意花多少算力去满足应用的期待**。

##### 10.2.3 Offline batch transform（p496）

ML 服务**从存储拉数据 → 一次性处理 → 结果写回存储**（对象存储如 **AWS S3**，或数仓如 **GCP BigQuery**）。

| 特点 | 说明 |
| --- | --- |
| 优化目标 | **高吞吐 + 宽松延迟**（与异步架构不同） |
| 成本 | 大批量处理**最经济** |
| 复杂度 | **最简单的服务方式**，开发快 |
| 客户端交互 | **直接从存储拉结果**，与服务解耦（存储相当于一个大 cache）；可加"处理完成"通知提升响应性 |

> [!warning] 固有延迟（p497）
> 预测**计算**与**消费**之间永远存在延迟，不是所有应用都能接受。
> - 视频流媒体的推荐系统：延迟**一天**可能可以（消费频率低）。
> - 社交媒体推荐：延迟**一天甚至一小时**都不可接受（要持续提供新鲜内容）。
> 适合场景：**数据分析、周期性报表**。因此它被归类为 **offline serving**。

#### 10.3 Monolithic versus microservices architecture in model serving（p498）

> [!info] 建议复习原书图表：第 499 页 - 图 10.2
> 图 10.2 对比模型服务的单体架构与微服务架构。
> **核心结论**：区别在于 ML 服务**自身**的结构（而非客户端与服务之间的交互方式），直接影响实现、维护与扩展方式。

##### 10.3.1 Monolithic architecture（p499）

LLM 与业务逻辑（preprocessing / post-processing）**打包成单个服务**。

| 优点 | 缺点 |
| --- | --- |
| 起步简单，代码集中在一处 | **无法独立扩缩容** |
| 中小项目维护容易 | **资源错配**：LLM 要 GPU，业务逻辑是 CPU/IO 密集 → 跑业务逻辑时 GPU 闲着，反之亦然 → **成本浪费** |
| | **技术栈被锁死**：想用 Rust/C++ 跑 LLM 或用 ONNX/TensorRT 编译，而业务逻辑留在 Python——全在一起就很难区分 |
| | **跨团队协作困难**，容易成为瓶颈 |

##### 10.3.2 Microservices architecture（p500）

拆成**独立服务**（典型是 LLM 服务 + 业务逻辑服务），通过 **REST 或 gRPC** 通信。

> [!info] 建议复习原书图表：第 501 页 - 图 10.3
> 图 10.3 展示按算力需求**独立扩缩**微服务。
> **核心结论**：GPU VM 很贵，**只把真正需要 GPU 的部分放在 GPU 机器上**，其余计算放到便宜机器上，避免占用 GPU VM。

| 优点 | 缺点 |
| --- | --- |
| **按组件独立扩缩容**，资源利用最优、成本最低 | 部署与维护更复杂（每个服务都要单独部署、监控、维护） |
| 每个微服务可选**最合适的技术栈**，团队可独立创新与优化 | **网络通信增加延迟与故障点**，需要健壮的监控与弹性机制 |

> [!note] 拆分可继续细化（p502）
> 不只是"模型 + 业务逻辑"两个服务，还可以是 **preprocessing / model / post-processing** 三个。依据**四大支柱**自由设计。

##### 10.3.3 Choosing between the two（p502）

| 场景 | 推荐 |
| --- | --- |
| 小团队、简单应用、优先易开发易维护、无频繁扩缩需求 | **单体** |
| 模型小、不需要 GPU（或只需便宜的小 GPU） | **单体**（省下的成本不值得换来基础设施复杂度） |
| 大型复杂系统、各组件扩缩需求不同、技术栈不同 | **微服务** |
| LLM 需要 **Nvidia A100 / V100 / A10g** 这类极贵 GPU | **微服务**（可让 GPU 一直忙碌，空闲时快速缩容） |

> [!tip] 渐进式演进策略（p502-503）
> 常见做法：**先单体，随项目增长再拆微服务**。
> 关键前提：**写单体时就要为拆分做设计**——即使所有代码跑在一台机器上，也要在**软件层面彻底解耦模块**。
> Python 中的两种做法：
> 1. 把 ML 与业务逻辑放进**两个互不交互的 Python 模块**，在更高层（如一个 service class，或直接是 FastAPI 这类框架）**粘合**。
> 2. 写成**两个独立的 Python 包**再粘合——**强制隔离更强，但开发期复杂度更高**。
> **否则逻辑混在一起，拆分时几乎要重写**，浪费大量开发时间。

#### 10.4 Exploring the LLM Twin's inference pipeline deployment strategy（p504）

**决策**：

| 维度 | 选择 | 理由 |
| --- | --- | --- |
| 部署类型 | **Online real-time inference** | 目标是内容创作 chatbot，**顺序处理请求、强强调低延迟** |
| 架构 | **微服务** | LLM 需要强机且可用多种引擎优化延迟与显存；**升级 LLM 时只动 LLM 微服务，REST API 不用动** |

> [!note] 硬件弹性示例（p505）
> - 8B 参数模型：量化后可跑在单台 **Nvidia A10G** GPU 机器上。
> - 30B 参数模型：升级到 **Nvidia A100** GPU。
> 只需升级 LLM 微服务。

> [!info] 建议复习原书图表：第 506 页 - 图 10.4
> 图 10.4 是 LLM Twin 推理流水线的微服务部署架构。
> **核心结论**：**业务逻辑微服务里跑 RAG 的 retrieval 与 augmentation**（含上一章全部 advanced RAG 技术），**LLM 微服务专职做 generation**；最后业务层把 **prompt trace（用户 query、prompt、answer 及中间步骤）** 送给 prompt monitoring 流水线（第 11 章详述）。

**FTI 视角下推理流水线的两个输入**（p506）：

1. RAG 用的**实时特征** —— 由 feature pipeline 生成，从在线特征存储（即 **Qdrant 向量库**）查询。
2. **微调好的 LLM** —— 由 training pipeline 产出，从 **model registry** 拉取。

**7 步请求流**（p507）：

1. 用户通过 HTTP 请求发送 query。
2. 用第 9 章（正文写作 Chapter 4，见下方注释）实现的 advanced RAG 检索模块取回上下文。
3. 用专用 prompt 模板把用户输入 + 上下文打包成最终 prompt。
4. 通过 HTTP 请求把 prompt 发给 LLM 微服务。
5. 业务微服务等待生成的答案。
6. 答案生成后，连同用户输入等关键信息送往 **prompt monitoring 流水线**做监控。
7. 最终把答案返回给用户。

> [!warning] 原文笔误（p507）
> 正文第 2 步写 "the advanced RAG retrieval module implemented in **Chapter 4**"，但实现检索模块的实际上是**第 9 章**（第 4 章是 ingestion/feature pipeline）。按上下文判断为章节号笔误。

**技术栈**（p507-508）：

| 组件 | 选型 | 理由 |
| --- | --- | --- |
| 向量库 | **Qdrant** | 见第 2、4 章 |
| Model registry | **Hugging Face** | 可**公开共享**模型——读者不想跑训练流水线（**可能花费高达 100 美元**）时可直接用本书提供的模型。**可共享性与可访问性是 model registry 最美妙的地方** |
| 业务微服务 | **FastAPI** | 流行、易用、快 |
| LLM 微服务 | **AWS SageMaker** + HF **DLCs** | DLC 是服务时优化 LLM 的推理引擎 |
| Prompt monitoring | **Comet** | 第 11 章才讲 |

**SageMaker 部署的四个组件**（p508-509）：

| 组件 | 作用 |
| --- | --- |
| **SageMaker endpoint** | SageMaker 托管的可扩展、安全的 API，用于实时预测；应用通过 HTTP 请求访问 |
| **SageMaker model** | 训练产出的 artifact，含**权重与计算逻辑**；可创建多个模型用于不同配置 |
| **SageMaker configuration** | 指定托管模型的硬件与软件：ML 计算实例的**类型与数量**；用于创建/更新 endpoint |
| **SageMaker Inference component** | 把 model 与 configuration 接到 endpoint 的最后一块拼图；**一个 endpoint 可部署多个模型**，各自有资源配置；通过 **InvokeEndpoint API** 调用 |

> [!note] 云厂商对照（p509）
> Azure 上：**Azure OpenAI** 对应 Bedrock，**Azure ML** 对应 SageMaker。
> 其他工具：Hopsworks、Modal、Vertex AI、Seldon、BentoML……
> **工具清单会不断变化**，重要的是**理解自己的用例需求，再找匹配的工具**。

##### 10.4.1 The training versus the inference pipeline（p509）

| 维度 | Training pipeline | Inference pipeline |
| --- | --- | --- |
| 数据访问 | **离线存储 + 批处理**，为吞吐优化，保证 **data lineage** | **在线 DB**，为低延迟优化 |
| 具体做法 | LLM Twin 用 **ZenML artifacts** 批量访问/版本化/追踪喂给训练循环的数据 | 用 **Qdrant 向量库** 抓 RAG 上下文；重心从 lineage/版本化转向**快速数据访问** |
| 产出 | 训练好的模型权重 → 存进 model registry | 预测 → 直接服务用户 |
| 基础设施 | 更强机器、**尽可能多的 GPU**（要 batching 数据并把所有梯度放内存做优化步，算力密集） | 算力需求更低（通常单样本或小批量，**无优化步**） |

> [!warning] 训练-服务偏差（training-serving skew）（p510-511）
> 两者的**重叠点在 preprocessing 与 post-processing**。
> **训练与推理必须使用相同的预处理/后处理函数与超参**；任何不一致都会导致 **training-serving skew**——模型推理时的表现偏离训练时的表现。
> （呼应第 1 章 FTI 架构的核心论点。）

#### 10.5 Deploying the LLM Twin service（p511）

> [!abstract] 为什么服务环节如此关键（p511）
> 服务架构设计不对或基础设施不工作，**模型再强也接近零业务价值**。
> 例：你有市面上最好的代码助手，但**延迟太高或 API 一直崩**，用户就会换到"性能差一些但更快更稳"的产品。

本节目标：① 部署微调 LLM Twin 到 SageMaker；② 写推理客户端；③ 用 FastAPI 写业务服务；④ 把 RAG 逻辑与微调 LLM 集成；⑤ 实现自动扩缩容规则。

##### 10.5.1 Implementing the LLM microservice using AWS SageMaker（p512）

**什么是 Hugging Face DLC**（p512-513）：

- **DLC = Deep Learning Container**，预装深度学习框架与库（transformers、datasets、tokenizers）的**专用 Docker 镜像**。
- 省去复杂的环境搭建与优化；**HF Inference DLC** 内含完整 serving stack。
- 底层推理引擎是 **TGI（Text Generation Inference）**。

**TGI 提供的六大能力**（p513）：

| 能力 | 说明 |
| --- | --- |
| **Tensor parallelism** | 提升模型推理的计算效率 |
| **Optimized transformers code** | 用 **flash-attention** 在主流架构（Mistral / Llama / Falcon）上最大化性能 |
| **Quantization with bitsandbytes** | 缩小模型体积同时保持性能 |
| **Continuous batching** | 动态批处理到达的请求，**提升吞吐** |
| **Accelerated weight loading** | 用 **safetensors** 加速模型初始化，**缩短启动时间** |
| **Token streaming** | 通过 **SSE（Server-Sent Events）** 支持实时交互 |

整体形态：LLM Twin 跑在 DLC Docker 镜像里，监听请求、优化推理、实时返回结果；镜像托管在 SageMaker 的 inference endpoint 上，通过 HTTP 访问。

##### 10.5.2 Configuring SageMaker roles（p514）

前置：确保 `.env` 里配好 `AWS_ACCESS_KEY`、`AWS_SECRET_KEY`、`AWS_REGION`（先用 admin 凭据，随后创建更窄的角色）。

| 步骤 | 命令 | 产物 |
| --- | --- | --- |
| 1. 创建**受限 IAM user**（只能创建/删除 SageMaker、ECR、S3 相关资源） | `poetry poe create-sagemaker-role` | `sagemaker_user_credentials.json`（新的 access / secret key）→ **用它更新 `.env` 的 AWS_ACCESS_KEY / AWS_SECRET_KEY** |
| 2. 创建 **IAM execution role**（附加到 SageMaker 部署上，让它代我们访问 S3、CloudWatch、ECR） | `poetry poe create-sagemaker-execution-role` | `sagemaker_execution_role.json`（含新角色的 **ARN**）→ 更新 `.env` 的 `AWS_ARN_ROLE` |

> [!tip] 最小权限原则（p514-515）
> 用 admin 账号可能**误改其他 AWS 资源** → 产生额外成本或影响既有项目。
> **为用例创建窄角色是良好实践**。
> 标准云部署做法：不给每台机器配你的凭据，而是**附加一个只允许访问必要资源的角色**。

> [!note] 排障提示（p516）
> 若出错，用**与 `.env` 相同的凭据**配置 AWS CLI 后重试。AWS CLI 安装文档：https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html

##### 10.5.3 Deploying the LLM Twin model to AWS SageMaker（p516）

一条命令完成全部部署：**`poe deploy-inference-endpoint`**（会执行图 10.5 中除创建 IAM 之外的所有步骤）。

> [!info] 建议复习原书图表：第 518 页 - 图 10.5
> 图 10.5 展示 AWS SageMaker 部署步骤。
> **核心结论**：部署被封装成 `create_endpoint()` → `SagemakerHuggingfaceStrategy` → `DeploymentService` → `ResourceManager` 的调用链，全自动化。

```python
def create_endpoint(endpoint_type=EndpointType.INFERENCE_COMPONENT):
    llm_image = get_huggingface_llm_image_uri("huggingface", version=...)   # 原文截断
    resource_manager = ResourceManager()
    deployment_service = DeploymentService(resource_manager=resource_manager)  # 原文截断
    SagemakerHuggingfaceStrategy(deployment_service).deploy(
        role_arn=settings.ARN_ROLE,
        llm_image=llm_image,
        config=hugging_face_deploy_config,
        endpoint_name=settings.SAGEMAKER_ENDPOINT_INFERENCE,
        endpoint_config_name=settings.SAGEMAKER_ENDPOINT_CONFIG_INFERENCE,   # 原文截断
        gpu_instance_type=settings.GPU_INSTANCE_TYPE,
        resources=model_resource_config,
        endpoint_type=endpoint_type,
    )
```

```python
class ResourceManager:
    def __init__(self) -> None:
        self.sagemaker_client = boto3.client(          # boto3 = AWS SDK for Python
            "sagemaker",
            region_name=settings.AWS_REGION,
            aws_access_key_id=settings.AWS_ACCESS_KEY,
            aws_secret_access_key=settings.AWS_SECRET_KEY,
        )

    def endpoint_config_exists(self, endpoint_config_name: str) -> bool:
        try:
            self.sagemaker_client.describe_endpoint_config(EndpointConfigName=endpoint_config_name)  # 原文截断
            logger.info(f"Endpoint configuration '{endpoint_config_name}' exists.")
            return True
        except ClientError:
            logger.info(f"Endpoint configuration '{endpoint_config_name}' does not exist.")  # 原文截断
            return False

    def endpoint_exists(self, endpoint_name: str) -> bool:
        try:
            self.sagemaker_client.describe_endpoint(EndpointName=endpoint_name)   # 原文截断
            logger.info(f"Endpoint '{endpoint_name}' exists.")
            return True
        except self.sagemaker_client.exceptions.ResourceNotFound:                 # 原文截断
            logger.info(f"Endpoint '{endpoint_name}' does not exist.")
            return False
```

> [!tip] 为什么先检查存在性（p522）
> `deploy()` 一开始就检查 endpoint configuration 是否已存在 → **避免不必要的重复部署**。
> 注意两处异常处理方式不同：`endpoint_config_exists` 捕获 **`ClientError`**，`endpoint_exists` 捕获 **`ResourceNotFound`**。

```python
@staticmethod
def prepare_and_deploy_model(
    role_arn: str, llm_image: str, config: dict, endpoint_name: str,
    update_endpoint: bool, gpu_instance_type: str,
    resources: Optional[dict] = None,
    endpoint_type: enum.Enum = EndpointType.MODEL_BASED,
) -> None:
    huggingface_model = HuggingFaceModel(
        role=role_arn,
        image_uri=llm_image,
        env=config,
        transformers_version="4.6",
        pytorch_version="1.13",
        py_version="py310",
    )
    huggingface_model.deploy(
        instance_type=gpu_instance_type,
        initial_instance_count=1,
        endpoint_name=endpoint_name,
        update_endpoint=update_endpoint,
        resources=resources,
        tags=[{"Key": "task", "Value": "model_task"}],
        endpoint_type=endpoint_type,
    )
```

`SagemakerHuggingfaceStrategy` 的 `deploy()` 参数含义（p525）：

| 参数 | 含义 |
| --- | --- |
| `role_arn` | 授予 SageMaker 部署权限的 AWS IAM 角色 |
| `llm_image` | DLC Docker 镜像 URI |
| `config` | 模型环境的配置字典 |
| `endpoint_name` / `endpoint_config_name` | endpoint 与其配置的名称 |
| `gpu_instance_type` | 部署用的 GPU EC2 实例类型 |
| `resources` | 多模型 endpoint 部署用的可选资源字典 |
| `endpoint_type` | **`MODEL_BASED`** 或 **`INFERENCE_COMPONENT`**，决定是否包含 inference component |

> [!note] 策略模式（strategy pattern）（p525）
> `SagemakerHuggingfaceStrategy` 把实际部署**委派**给 `deployment_service`。
> 原文明确指出：这种委派是**策略模式的关键**——可以在**不改高层部署逻辑**的前提下灵活替换部署方式。

**资源需求配置**（p526-527）：

```python
from sagemaker.compute_resource_requirements.resource_requirements import ResourceRequirements   # 原文截断

model_resource_config = ResourceRequirements(
    requests={
        "copies": settings.COPIES,           # 副本/实例数：降延迟、提吞吐
        "num_accelerators": settings.GPUS,   # GPU 数量（原文此处缺逗号）
        "num_cpus": settings.CPUS,           # CPU 核数：预处理/后处理等非 GPU 任务
        "memory": 5 * 1024,                  # 最小内存（MB）
    },
)
```

> [!warning] 原文语法问题（p526）
> `"num_accelerators": settings.GPUS` 后面**缺少逗号**，紧接下一行 `"num_cpus"`。上面按语义补上了逗号并标注。
> 调优建议（p527）：部署后**改这些值观察 LLM 微服务性能变化**，具体取值取决于模型大小、任务复杂度与预期负载。

**LLM 引擎配置**（p528）：

```python
hugging_face_deploy_config = {
    "HF_MODEL_ID": settings.HF_MODEL_ID,                                  # 例：mlabonne/TwinLlama-3.1-8B-13
    "SM_NUM_GPUS": json.dumps(settings.SM_NUM_GPUS),                      # 每个模型副本分配的 GPU 数（关系到能否塞进 VRAM）
    "MAX_INPUT_LENGTH": json.dumps(settings.MAX_INPUT_LENGTH),
    "MAX_TOTAL_TOKENS": json.dumps(settings.MAX_TOTAL_TOKENS),
    "MAX_BATCH_TOTAL_TOKENS": json.dumps(settings.MAX_BATCH_TOTAL_TOKENS), # 原文截断
    "HUGGING_FACE_HUB_TOKEN": settings.HUGGINGFACE_ACCESS_TOKEN,           # 原文截断
    "MAX_BATCH_PREFILL_TOKENS": "10000",
    "HF_MODEL_QUANTIZE": "bitsandbytes",                                  # 量化方式
}
```

启动方式：`create_endpoint(endpoint_type=EndpointType.MODEL_BASED)`，或 `poetry poe deploy-inference-endpoint`。

> [!note] 部署耗时与调参（p529）
> AWS 上部署需 **15-30 分钟**。
> **任何值都可以直接在 `.env` 里改，无需动代码**：默认用单 GPU 实例 **`ml.g5.xlarge`**；想要更多副本就调 `GPUS` 与 `SM_NUM_GPUS`，换机型就改 `GPU_INSTANCE_TYPE`。
> 原文强调：**最难的是找到既满足需求又压低成本的正确配置**。

> [!warning] 部署前检查清单（p529）
> 必须先跑 `poetry poe create-sagemaker-role` 与 `poetry poe create-sagemaker-execution-role`，并把生成的凭据更新到 `.env` 的 `AWS_*` 变量。

> [!info] 建议复习原书图表：第 530 页 - 图 10.6 / 图 10.7
> 图 10.6 展示 AWS 控制台入口（左侧 SageMaker dashboard → Inference 列 → **Endpoints** 按钮）；图 10.7 展示 twin endpoint 处于 Creating / Created 状态。
> **核心结论**：点进 endpoint 可在 **CloudWatch** 看日志，监控 **CPU / 内存 / 磁盘 / GPU 利用率**，并集中查看 **4XX / 5XX 等 HTTP 错误**。

##### 10.5.4 Calling the AWS SageMaker Inference endpoint（p530）

```python
text = "Write me a post about AWS SageMaker inference endpoints."
llm = LLMInferenceSagemakerEndpoint(
    endpoint_name=settings.SAGEMAKER_ENDPOINT_INFERENCE
)
Answer = InferenceExecutor(llm, text).execute()
```

```python
class LLMInferenceSagemakerEndpoint(Inference):
    def __init__(
        self,
        endpoint_name: str,
        default_payload: Optional[Dict[str, Any]] = None,
        inference_component_name: Optional[str] = None,
    ) -> None:
        super().__init__()
        self.client = boto3.client(
            "sagemaker-runtime",                       # 注意：不是 "sagemaker"
            region_name=settings.AWS_REGION,
            aws_access_key_id=settings.AWS_ACCESS_KEY,
            aws_secret_access_key=settings.AWS_SECRET_KEY,
        )
        self.endpoint_name = endpoint_name
        self.payload = default_payload if default_payload else self._default_payload()  # 原文截断
        self.inference_component_name = inference_component_name

    def _default_payload(self) -> Dict[str, Any]:
        return {
            "inputs": "",
            "parameters": {
                "max_new_tokens": settings.MAX_NEW_TOKENS_INFERENCE,   # 原文截断
                "top_p": settings.TOP_P_INFERENCE,
                "temperature": settings.TEMPERATURE_INFERENCE,
                "return_full_text": False,                             # 只返回新生成部分
            },
        }

    def set_payload(self, inputs: str, parameters: Optional[Dict[str, Any]] = None) -> None:  # 原文截断
        self.payload["inputs"] = inputs
        if parameters:
            self.payload["parameters"].update(parameters)

    def inference(self) -> Dict[str, Any]:
        try:
            logger.info("Inference request sent.")
            invoke_args = {
                "EndpointName": self.endpoint_name,
                "ContentType": "application/json",
                "Body": json.dumps(self.payload),
            }
            if self.inference_component_name not in ["None", None]:    # 原文截断
                invoke_args["InferenceComponentName"] = self.inference_component_name   # 原文截断
            response = self.client.invoke_endpoint(**invoke_args)
            response_body = response["Body"].read().decode("utf8")
            return json.loads(response_body)
        except Exception:
            logger.exception("SageMaker inference failed.")
            raise
```

```python
class InferenceExecutor:
    def __init__(
        self,
        llm: Inference,                  # 任何实现 Inference 接口的实例 → 可注入替换
        query: str,
        context: str | None = None,
        prompt: str | None = None,
    ) -> None:
        self.llm = llm
        self.query = query
        self.context = context if context else ""
        if prompt is None:
            self.prompt = """
    You are a content creator. Write what the user asked you to write.   # 原文截断
User query: {query}
Context: {context}
            """
        else:
            self.prompt = prompt

    def execute(self) -> str:
        self.llm.set_payload(
            inputs=self.prompt.format(query=self.query, context=self.context),   # 原文截断
            parameters={
                "max_new_tokens": settings.MAX_NEW_TOKENS_INFERENCE,             # 原文截断
                "repetition_penalty": 1.1,      # 抑制重复文本
                "temperature": settings.TEMPERATURE_INFERENCE,
            },
        )
        answer = self.llm.inference()[0]["generated_text"]
        return answer
```

> [!tip] 依赖倒置带来的可替换性（p536）
> `InferenceExecutor` 依赖的是 **`Inference` 接口**而非具体实现 → 可以**轻松注入其他 Inference 策略**（换个 endpoint 实现、换云厂商、换本地推理）而**不改其他代码**。

测试命令：

```bash
poetry run python -m llm_engineering.model.inference.test
poetry poe test-sagemaker-endpoint
```

##### 10.5.5 Building the business microservice using FastAPI（p537）

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class QueryRequest(BaseModel):
    query: str

class QueryResponse(BaseModel):
    answer: str

def call_llm_service(query: str, context: str | None) -> str:
    llm = LLMInferenceSagemakerEndpoint(
        endpoint_name=settings.SAGEMAKER_ENDPOINT_INFERENCE, inference_component_name=...  # 原文截断
    )
    answer = InferenceExecutor(llm, query, context).execute()
    return answer

def rag(query: str) -> str:
    retriever = ContextRetriever(mock=False)
    documents = retriever.search(query, k=3 * 3)      # 注意：这里是 3*3=9，比第 9 章的 k=3 更多
    context = EmbeddedChunk.to_context(documents)
    answer = call_llm_service(query, context)
    return answer

@app.post("/rag", response_model=QueryResponse)
async def rag_endpoint(request: QueryRequest):
    try:
        answer = rag(query=request.query)
        return {"answer": answer}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e)) from e   # 原文截断
```

> [!warning] 与第 9 章的参数差异（未解释）
> 第 9 章 `rag()` 用的是 `retriever.search(query, k=3)`，本章用的是 **`k=3 * 3`**（即 9）。
> 原文**未说明**为何在此处放大 K，两处并存，未作调和。推测是为 rerank 提供更充裕的候选池，但**书中无明文依据**。

> [!abstract] 为什么业务微服务能跑在便宜机器上（p538）
> `rag()` 只做 **CPU 与 I/O 密集**的事：
> - `ContextRetriever` → 调 **OpenAI API**（网络 I/O）、调 **Qdrant**（网络 I/O）、跑 **embedding 模型（CPU）**。
> - `call_llm_service()` → **纯网络 I/O**（LLM 推理已搬到另一个微服务）。
> 因此**重计算都在别的服务上**，FastAPI 服务可以**托管在轻量、便宜、无 GPU 的机器上，同时保持低延迟**——这正是微服务拆分的收益兑现。

启动与调用：

```bash
uvicorn tools.ml_service:app --host 0.0.0.0 --port 8000 --reload   # 原文截断
poetry poe run-inference-ml-service
curl -X POST 'http://127.0.0.1:8000/rag' -H 'Content-Type: application/json' -d ...   # 原文截断
poetry poe call-inference-ml-service
```

> [!note] 生产化下一步（p540）
> 这个 FastAPI 服务**只在本地跑**。上生产可选 **AWS EKS**（AWS 自托管 Kubernetes）或 **AWS ECS**（不用 Kubernetes，用 AWS 自己的实现）。
> 步骤：创建 EKS/ECS 集群（控制台或 **Terraform** 等 IaC 工具）→ **Dockerize** FastAPI 代码 → 推镜像到 **ECR** → 用 ECR 上的镜像创建 ECS/EKS 部署。
> 本书不展开（不属于 LLM/LLMOps 特有），但**第 11 章会走一遍类似的流程**（把 ZenML 流水线部署到 AWS）。

> [!warning] 成本铁律（p541）
> 测试完**务必删除所有 SageMaker 资源**：
> ```bash
> poetry poe delete-inference-endpoint
> ```
> AWS 几乎全是 **pay-as-you-go**；用几小时不贵，但**忘了关，几天后成本会指数级增长**。
> 好习惯：**测试完立刻删掉**，并**去 SageMaker dashboard 亲自确认**。

#### 10.6 Autoscaling capabilities to handle spikes in usage（p541）

> [!question] 静态副本数的两个问题（p541-542）
> 1. ** downtime 时浪费钱**：GPU 机器很贵，空闲副本一直在烧钱。
> 2. **尖峰时体验差**：服务扛不住请求量 → 而**尖峰恰恰带来大部分新用户**，第一印象差会显著降低留存。

> [!info] 建议复习原书图表：第 544 页 - 图 10.8
> 图 10.8 展示自动扩缩容的典型用例。
> **核心结论（书中给的示例数字，明确说明是虚构、需按自身用例调整）**：无流量时保持 **1 个**副本（延迟不敏感时甚至可缩到 0）；约 **10 RPS** 时保持 **2 个**副本；飙到 **100 RPS** 时应扩到 **20 个**副本。

> [!note] 负载均衡（p544）
> 多副本系统中，客户端与副本之间是 **ALB（Application Load Balancer）**。
> 所有请求先到 ALB 再路由到某个副本；**最简单的策略是 round robin**（依次轮询）。
> 好处：**无论在线副本多少，客户端调用的 endpoint 始终是负载均衡器**，增删副本**不影响客户端与服务端的通信协议**。

##### 10.6.1 Registering a scalable target（p544）

AWS **Application Auto Scaling** 的两步：**注册 scalable target** + **创建 scaling policy**。

| 字段 | 含义 |
| --- | --- |
| **Resource ID** | 要扩缩资源的唯一标识（通常含 SageMaker Inference component 名称） |
| **Service namespace** | 所属 AWS 服务（此处为 SageMaker） |
| **Scalable dimension** | 要扩缩的资源维度（如 desired number of copies） |
| **MinCapacity / MaxCapacity** | 扩缩的**边界**（副本数的最小/最大值） |

> [!warning] 这一步只定义"边界"，**不定义"何时/如何"扩缩**（p545）。

##### 10.6.2 Creating a scalable policy（p545）

| 要素 | 说明 |
| --- | --- |
| **Policy type** | 如 **`TargetTrackingScaling`**：调整容量以使某个指标**维持在目标值** |
| **Target tracking configuration** | 选监控指标（如 **`SageMakerInferenceComponentInvocationsPerCopy`**）、设目标值、设 **cooldown period**（控制上次扩缩后多久能再动作） |

> [!tip] TargetTrackingScaling 的工作原理（p546）
> 选定一个代表"理想平均利用率/吞吐水平"的指标并设目标值 → Application Auto Scaling **自动创建并管理所需的 CloudWatch alarms** → 指标偏离目标就触发扩缩。
> 原文比喻：**像恒温器维持室温一样**。
> 示例（p547）：设 **GPU 利用率目标 70%** → 既留足**应对突发尖峰的余量**，又避免空闲资源浪费；超过目标就 scale out，低于目标就 scale in。
> 优势：**无需手动配置 CloudWatch 告警与扩缩步长**。

##### 10.6.3 Minimum and maximum scaling limits（p547）

- **最小值**：模型能运行的最少资源，**至少为 1**（保证始终有容量）。
- **最大值**：能扩到的资源上限，**必须 ≥ 最小值**；本身**不设上限**，可在 AWS 能提供的范围内尽量扩。

##### 10.6.4 Cooldown period（p548）

在**响应性**与**稳定性**之间取平衡：

- 防止系统对扩缩事件**过度反应**。
- **scale-in 时延迟移除实例**；**scale-out 时限制创建新副本**。
- 避免实例数**快速抖动**。

> [!note] 通用性（p548）
> 这些实践适用于**几乎所有 web server**，包括在线实时 ML 服务。学会给 SageMaker 配扩缩策略后，可**直接迁移到 Kubernetes 或 AWS ECS**。
> 官方教程：https://docs.aws.amazon.com/sagemaker/latest/dg/endpoint-auto-scaling-prerequisites.html

##### 10.6.5 Autoscaling 的两个陷阱（p549）

| 陷阱 | 后果 |
| --- | --- |
| **Over-scaling（过度扩容）** | 策略或 cooldown **过于敏感** → 无谓地开新机器，它们**空闲或资源利用不足** → **成本直接上升** |
| **Under-scaling（扩容不足）** | 系统扛不住 → **终端用户体验差** |

> [!tip] 调优方法（p549）
> 先搞清系统的需求规格（例如：平均支撑 **100 用户/分钟**，异常事件如节假日要能扩到 **10,000 用户/分钟**），然后在 **dev/test 环境**做**压力测试 + 资源监控**，像**调超参一样**去寻找 cost / latency / throughput 的 sweet spot。

#### 10.7 Summary（p549）

- 服务 ML 模型前的三类设计决策：**online real-time / asynchronous / offline batch transform** 三种部署类型。
- 单体 vs 微服务的权衡，LLM Twin 选了**微服务**（LLM 微服务 + 业务微服务）。
- 实操：把微调 LLM Twin 部署到 **AWS SageMaker Inference endpoint**；用 **FastAPI** 实现业务微服务（内含第 9 章的 RAG 检索模块 + SageMaker 上的 LLM 微服务）。
- 最后：为什么需要自动扩缩容，以及如何在 SageMaker 上实现基于指标的 scale-in / scale-out。
- 下章：**MLOps** 与 LLMOps 基础 → 把 ZenML 流水线部署到 AWS → 实现 **CT/CI/CD** 与监控流水线。

#### 10.8 References（p550）

| 主题 | 文献 / 链接 |
| --- | --- |
| SageMaker 高性能低成本推理（视频） | AWS Developers, "Machine Learning in 15"（2023-09-22）YouTube: `watch?v=FRbcb7CtIOw` |
| bitsandbytes（k-bit 量化） | https://github.com/bitsandbytes-foundation/bitsandbytes |
| IAM role vs IAM user | Stack Overflow: https://stackoverflow.com/questions/46199680/ |
| safetensors | https://github.com/huggingface/safetensors |
| **TGI** | https://github.com/huggingface/text-generation-inference |
| Chip Huyen《Designing Machine Learning Systems》 | O'Reilly |
| Paul Iusztin：Architect LLM & RAG inference pipelines（Decoding ML, 2024-08-20） | https://medium.com/decodingml/architect-scalable-and-cost-effective-llm-rag-inference-pipelines-73b94ef82a99 |
| 《Machine Learning Design Patterns》（Lakshmanan, Robinson, Munn） | O'Reilly |
| ML 模型服务最佳工具（neptune.ai, 2024-08-21） | https://neptune.ai/blog/ml-model-serving-best-tools |

---

## 第五部分 LLMOps 与工程化（第 11 章 + 附录）

### 第 11 章 MLOps and LLMOps（p553）

> [!tip] 本章定位
> 全书已经在用 **MLOps** 组件（model registry、逻辑特征平台、编排器），本章把它们**体系化 + 自动化**。
> 三大主题：**DevOps → MLOps → LLMOps 的理论脉络** / **把 ZenML 流水线部署上云** / **给 LLM Twin 加上 LLMOps（CI/CD + CT + 监控告警）**。

> [!abstract] MLOps 的终极目标（p553）
> 自动化**数据采集、训练、测试、部署**，让使用者只聚焦最关键决策——例如**检测到分布变化时，判断是否需要重训**。
> **LLMOps 建立在 MLOps 之上，MLOps 建立在 DevOps 之上**。LLMOps 聚焦 LLM 特有问题：**prompt 监控与版本化、输入输出 guardrails、收集微调数据的反馈闭环**，以及规模化问题（万亿 token 语料、大规模 GPU 集群训练、降低基础设施成本）。
> 幸运的是，这些规模化问题主要由**少数几家做基础模型的公司**（如 Meta 提供 Llama 系列）解决；**大多数公司只需采用预训练基础模型**，专注 prompt 监控与版本化这类 LLMOps 问题。

#### 11.1 The path to LLMOps: Understanding its roots in DevOps and MLOps（p554）

##### 11.1.1 DevOps（p554）

手动发版**耗时、易错、有安全风险、不可扩展** → DevOps 为**大规模自动化发版**而生：完全自动化 **building / testing / deploying / monitoring**。

四大收益：

| 收益 | 说明 |
| --- | --- |
| **Improved collaboration** | 消除开发与运维团队之间的壁垒 |
| **Boosted efficiency** | 自动化生命周期，减少手工任务、错误与交付时间 |
| **Ongoing improvement** | 持续反馈文化，快速适应并增强流程 |
| **Superior quality and security** | 通过 CI/CD 与主动安全措施，在快速交付的同时保持高质量与安全 |

> [!info] 建议复习原书图表：第 556 页 - 图 11.1
> 图 11.1 展示 DevOps 生命周期 8 阶段：**Plan → Code → Build → Test → Release → Deploy → Operate → Monitor**。
> **核心结论**：DevOps 覆盖从构想到交付、运维与安全的**完整旅程**，其中 **Test 是关键阶段**（理想情况下自动化测试）。

| 阶段 | 要点 |
| --- | --- |
| Plan | 组织与排优先级，每项任务跟踪到完成 |
| Code | 协作编写、设计、开发并安全管理代码与项目数据 |
| Build | 把应用与依赖打包成可执行格式 |
| **Test** | **关键**：确认代码功能正确且达质量标准，理想是自动化测试 |
| Release | 测试通过后把构建标记为新 release |
| Deploy | 把最新 release 部署给终端用户 |
| Operate | 上线后管理与维护基础设施：扩缩容、安全、数据管理、备份恢复 |
| Monitor | 跟踪性能指标与错误，降低事故严重度与频率 |

**核心概念**（p556-557）：

| 概念 | 说明 |
| --- | --- |
| **Deployment environments** | 必须定义多个**模拟生产**的预发环境：**dev**（开发测新功能）→ **staging**（QA 与干系人试用以找 bug、体验新功能）→ **production**（暴露给终端用户） |
| **Version control** | 追踪、管理、版本化源码的每次变更。没有版本化，就无法跟踪 dev/staging/production 之间的差异，也**无法知道哪个版本是稳定的** |
| **Continuous integration (CI)** | 在推入 dev/staging/production 主分支前，**自动构建 + 跑自动化测试**；全部通过后才允许 feature 分支合入 |
| **Continuous delivery (CD)** | 与 CI 配合，**自动化基础设施供给与应用部署**；代码合入 staging 后自动部署到 staging 基础设施，再由 QA/干系人手工验证 |

> [!note] 工具选型（p557-558）
> DevOps 建议的原则是**平台/工具无关的**。LLM Twin 用例中：
> - 版本控制：**GitHub**（另一个流行选择是 **GitLab**）。
> - CI/CD：**GitHub Actions**（**开源项目免费**）；其他选择：**GitLab CI/CD、CircleCI、Jenkins**。
> 通常按**开发环境、定制化与隐私需求**选型：Jenkins 开源可自托管、完全可控，但**要自己托管维护**，增加复杂度层；因此很多公司直接选与版本控制生态配合最好的（GitHub Actions / GitLab CI/CD）。

##### 11.1.2 MLOps（p558）

> [!abstract] 核心问题
> ML 应用比标准软件应用**多了很多活动部件**：**data、model、code**。MLOps 要把这三者都**追踪、运营化、监控**起来，以获得更好的**可复现性、健壮性、可控性**。
> 官方定义：**MLOps = DevOps 的扩展，把 data 与 model 提升为一等公民，同时保留 DevOps 方法论**。

> [!info] 建议复习原书图表：第 559 页 - 图 11.2
> 图 11.2 展示 data / model / code 三者变更的关系。
> **核心结论**：**DevOps 中一切围绕 code**；而 **MLOps 中 code 可以完全不变，只有 data 变了**——此时你必须训练（或微调）一个新模型，产出新的 dataset 与 model 版本。**任一组件变化都会影响其他一个或多个组件**。

**四类触发"数据变化→间接导致模型变化"的情形**（p559-560）：

1. 模型部署后，性能随时间衰减 → 需要新数据重训。
2. 真正开始在现实中采集数据后，发现获取目标数据很难 → 需要重新定义问题以适配现实。
3. 实验与训练阶段经常要**补数据或重新标注** → 产生一批新模型。
4. 在生产环境服务并收集终端用户反馈后，发现**训练时的假设是错的** → 必须改模型。

**MLOps 四大核心组件**（p560）：

| 组件 | 作用 | 工具 |
| --- | --- | --- |
| **Model registry** | 存储训练好模型的集中仓库 | Comet ML、W&B、MLflow、ZenML |
| **Feature store** | 预处理并存储输入特征，供训练与推理共用 | Hopsworks、Tecton、Featureform |
| **ML metadata store** | 追踪训练相关信息（配置、训练/测试数据、性能指标），用于**比较模型**与查看 **model lineage** | Comet ML、W&B、MLflow |
| **ML pipeline orchestrator** | 自动化 ML 项目的步骤序列 | ZenML、Airflow、Prefect、Dagster |

> [!note] 组件与工具的重叠（p561）
> 大多数 MLOps 工具提供**统一解决方案**，常被称为 **MLOps 平台**——所以组件名与工具名会重叠。

**MLOps 六大原则**（p561-562）：

| 原则 | 要点 |
| --- | --- |
| **1. Automation / Operationalization** | 从手工流程转向 **CT + CI/CD** 自动化流水线；触发条件包括**新数据、性能下降、未处理的边缘案例** |
| **2. Versioning** | **code / model / data 三者分别追踪**：code 用 Git，model 用 model registry，data 可用 **DVC** 或 artifact 管理系统 |
| **3. Experiment tracking** | 训练是迭代实验过程，需按预定义指标比较多次实验以选最优模型；工具：Comet ML、W&B、MLflow、Neptune |
| **4. Testing** | 除测 code 外，还要测 **data 与 model**：单元、集成、验收、回归、压力测试 |
| **5. Monitoring** | 检测已服务模型的性能退化（因生产数据变化），以便及时重训、做 prompt/特征工程或数据校验；追踪 logs、system metrics、model metrics 与 **drifts** |
| **6. Reproducibility** | 相同输入必须产出相同结果；需追踪 code 版本、data 版本、超参与其他配置；**由于 ML 训练与推理非确定性，必须设置已知 seed** |

##### 11.1.3 ML vs. MLOps engineering（p562）

> [!info] 建议复习原书图表：第 563 页 - 图 11.3
> 图 11.3 展示 **DS vs. MLE vs. MLOps** 三种角色的职责划分。
> **核心结论**：**中间层**（ML 工程师搭的模块化、可扩展、接 DB、暴露 API 的那一层）**就是 PoC 与真正产品之间的分界线**。

| 角色 | 职责 |
| --- | --- |
| **Data Scientist / ML researcher** | 实现解决具体问题的模型 |
| **ML engineer** | 接过 DS 的功能模型，在其上构建**模块化、可扩展**的一层：接数据库、通过 API 暴露到互联网 |
| **MLOps engineer** | 把中间层的代码放到**更通用的基础设施层**——这一步标志应用进入生产，此后才是自动化、监控、版本化 |

> [!note] 现实中的角色边界（p562）
> 大公司区分两个角色有意义；**中小团队里你会一人分饰多角**，同时做 MLE 与 MLOps。
> 一个好策略：**ML 工程师负责把这些机制集成进代码，MLOps 工程师负责让它们在自家基础设施上跑起来**。
> 另外，MLOps 常与平台/云工程师归为一类——因为 MLOps 有大量基础设施侧工作，但同时也要实现实验追踪、model registry、版本化等。

##### 11.1.4 LLMOps（p564）

**定义**：管理并运行 LLM 所需的实践与流程，是 **MLOps** 的**专门分支**，聚焦 LLM 的独特挑战：**体量巨大、训练要求高度复杂、prompt 管理、生成答案的非确定性**。
**核心继承 MLOps 的全部基础**，本节只讲它**额外加了什么**。

**从零训练 LLM 时的三大关注点**（p564-565）：

| 关注点 | 数据 |
| --- | --- |
| **Data collection and preparation** | 需要大数据技术处理/存储/共享训练语料。**GPT-4 训练用了约 13 万亿 token（≈ 10 万亿词）** |
| **参数量管理** | 需要海量算力，通常是**支持 CUDA 的 Nvidia GPU 集群** |
| **训练方式** | 单 GPU 装不下（模型太大或 batch size 需求太高）→ 必须**多 GPU 训练**，需要 data / model / tensor parallelism |
| **成本** | **GPT-4 训练成本估计约 1 亿美元**（Sam Altman 说法，见 Wikipedia GPT-4#Training）。原文注明**来源并非 100% 可靠，但成本量级可信** → **只有行业巨头才负担得起从零训练** |

> [!abstract] 核心判断（p565）
> **LLMOps 本质上是"规模化版的 MLOps"**——同样的原则，但应用于大数据与大模型的场景。
> 最重要的趋势：**从零训练神经网络正在过时**；随着 **foundation models**（如 GPT）兴起，主流做法变成：
> 1. **选择一个基础模型**；
> 2. 用 **prompt engineering / 微调 / [[RAG]]** 优化它；
> 3. （可选）把数据或模型**蒸馏**成更小的专用推理网络。
> 因此**这三步的运维层面才是你最该理解的**。

**LLMOps 的三个特色组件**：

###### Human feedback（p565）

把 LLM 与受众偏好对齐 → 在应用里引入**反馈闭环**，收集人类反馈数据集，再用 [[RLHF]] 或 [[DPO]] 类技术微调。
最常见的反馈闭环：**聊天界面里的 👍/👎 按钮**（详见第 6 章 preference alignment）。

###### Guardrails（p565）

> [!warning] 为什么必须有 guardrails
> - LLM 系统**不可靠，经常幻觉**；可以优化，但幻觉**难以检测且形式多样**。
> - 用户能接受幻觉，**不能接受泄露敏感信息**——例如 **GitHub Copilot 输出 AWS secret keys**、聊天机器人**说出别人的密码**，或手机号、住址、邮箱等。
> - 理想做法是**从训练数据里剔除所有敏感数据**，但**并不总能做到**。
> - LLM 还会产出**有毒有害输出**（性别歧视、种族歧视）。原文举例：2023 年 4 月对 ChatGPT 的实验发现可以**通过强制它扮演负面人格**（"a bad person"、"a horrible person"，甚至历史上的独裁者、罪犯）来劫持系统。

| 类型 | 防护对象 |
| --- | --- |
| **Input guardrails** | 三大风险：① **把私有信息暴露给外部 API**（凭据、涉密信息出了组织边界）；② **model jailbreaking**，主要是 **prompt injection**（如执行可访问/删除/破坏数据的恶意 SQL）；③ **暴力或违反伦理的 prompt**（如问 LLM 怎么做炸弹） |
| **Output guardrails** | 捕获不符合应用标准的失败输出：**空响应**（不符合预期格式如 JSON/YAML）、**有毒响应**、[[幻觉]]、一般性**错误响应**；还要检查**从 LLM 内部知识或 RAG 系统泄露的敏感信息** |

> [!note] 工具与代价（p567-568）
> 工具：**Galileo Protect**（检测 prompt injection、有毒语言、数据隐私泄露、幻觉）；**OpenAI Moderation API**（检测有害输入/输出并处置）。
> **代价**：guardrails 会**增加额外延迟**，可能影响用户体验 → **安全性与延迟之间的权衡**。
> 针对无效输出：由于 LLM 非确定性，可实现**重试机制**再生成一个候选；但**串行重试会让响应时间翻倍** → 常见策略是**并行生成多个候选取最优**，用冗余换延迟可控。

###### Prompt monitoring（p567）

> [!question] 新实体：prompt
> 监控对 LLMOps 不新鲜，但 LLM 世界多了**一个新实体要管理：prompt**。
> 主流 ML 平台（Comet 的 **Opik**、**W&B**）与专用工具（**Langfuse**）都实现了 prompt 的日志与监控。

**生产环境应追踪的字段**（p567-568）：用户输入、**prompt 模板**、**输入变量**、生成的响应、**token 数**、**延迟**。

**延迟的五个视角**（p568）：

| 指标 | 含义 |
| --- | --- |
| **TTFT**（Time to First Token） | 生成第一个 token 所需时间 |
| **TBT**（Time between Tokens） | 每个 token 生成之间的间隔 |
| **TPS**（Tokens per Second） | token 生成速率 |
| **TPOT**（Time per Output Token） | 生成每个输出 token 的时间 |
| **Total Latency** | 完成整个响应所需总时间 |

> [!tip] 为什么流式输出改变了延迟观测方式（p568）
> 生成答案时我们**不等整段答案生成完，而是逐 token 流式输出** → 过程更跟手。
> 因此终端用户体验必须从上面**多个视角**去看，而不能只看总延迟。
> 另外，**追踪输入与输出的 token 总量对理解托管成本至关重要**。

**可计算的指标**（p568）：针对每个 (input, prompt, output) 三元组计算 **accuracy、toxicity、hallucination rate**；RAG 系统还可计算**检索上下文的 relevance 与 precision**。

> [!info] 建议复习原书图表：第 569 页 - 图 11.4
> 图 11.4 是 Langfuse UI 中的 trace 示例。
> **核心结论**：最终目标是**追踪从用户输入到生成答案的每一步**——一旦出问题或行为异常，可以**精确定位到出故障的那一步**（答案错误 / 上下文无效 / 数据处理错误）。

**Full trace 的价值**（p568）：从用户 query 到最终答案之间可能有多个中间步骤（例如**改写 query 以提升 RAG 检索准确率**就涉及一个或多个中间步骤）。记录完整 trace 能揭示：系统采取的动作、检索到的文档、**最终送给模型的 prompt**，并且可以**在每一步记录延迟、token 与成本**，得到更细粒度的视图。

#### 11.2 Deploying the LLM Twin's pipelines to the cloud（p570）

四步：

1. 起一个 **MongoDB serverless** 实例
2. 起一个 **Qdrant serverless** 实例
3. 把 **ZenML 流水线、容器注册表、artifact registry** 部署到 AWS
4. **容器化**代码并把 Docker 镜像推到容器注册表

> [!note] 成本（p570）
> MongoDB / Qdrant / ZenML 都用**免费版**；AWS 主要用 **free tier** 跑 ZenML 流水线；**SageMaker 的训练与推理组件较贵，本节不会运行**。
> 因此本节内容产生的 AWS 成本**最多几美元**。

> [!info] 建议复习原书图表：第 572 页 - 图 11.5
> 图 11.5 是基础设施流程图。
> **核心结论**：借助 **ZenML cloud** 可以在几次点击内拉起 AWS 组件——**ECR**（存 Docker 镜像）、**S3**（存 artifacts 与模型）、**SageMaker Orchestrator**（编排、运行、扩缩所有 ML 流水线）。

**云上跑一次流水线的 6 步流程**（p572）：

1. 构建含**系统依赖 + 项目依赖 + LLM Twin 应用**的 Docker 镜像。
2. 把镜像推到 **ECR**（SageMaker 可访问）。
3. 从本地 CLI 或 **ZenML dashboard** 触发本书实现的任意流水线。
4. ZenML 流水线的**每个 step 映射为一个 SageMaker job**，跑在 **AWS EC2 VM** 上；依据 **DAG** 的依赖关系，部分并行、部分串行。
5. 运行 step 时，SageMaker 从 ECR 拉取第 2 步的镜像，据此创建 Docker 容器执行该 step。
6. job 执行时可访问 **S3 artifact storage、MongoDB、Qdrant**；**ZenML dashboard** 提供实时进度更新。

> [!tip] 区域一致性（p572）
> 本教程所有服务都部署在 AWS **Frankfurt（`eu-central-1`）**。可以选别的区域，但**所有服务必须保持一致**，以保证组件间响应更快、减少潜在错误。

> [!note] UI 可能变化（p572-573）
> MongoDB、Qdrant 等服务**可能改 UI 或命名**。原文致歉并声明**无法随书更新**，请以官方文档为准。

##### 11.2.1 Setting up MongoDB（p573）

1. 到 https://www.mongodb.com 注册。
2. 左侧 **Deployment | Database** → **Build a Cluster**。
3. 表单中选：**M0 Free** / 集群名 **twin** / provider **AWS** / region **Frankfurt (eu-central-1)** / 其余默认 → 点 **Create Deployment**。
4. 从 **Choose a connection method** 里选 **MongoDB for VS Code**（也可用其他工具）验证连接。
5. 粘贴 DB 连接 URL，形如 `mongodb+srv://<username>:<password>@twin.vhxy1.mongodb.net`，**务必保存好**。
6. 改密码：**Security → Quickstart**；**凭据要存好，之后无法再取回**。
7. **Security → Network Access** → **ADD IP ADDRESS** → **ALLOW ACCESS FROM ANYWHERE** → Confirm。
8. 回到项目 `.env`，把 `DATABASE_HOST` 设为该连接串。

> [!warning] 安全提示（p574）
> 允许**任意 IP** 访问是为简化（避免复杂网络配置），**不是生产环境最安全的选项**，但对本书示例完全够用。

##### 11.2.2 Setting up Qdrant（p574）

1. 到 https://cloud.qdrant.io/ 注册。
2. 左侧 **Clusters** → **Create**。
3. 表单：**Free** 版 / provider **GCP**（写作时免费集群**只允许 GCP**）/ region **Frankfurt**（与 MongoDB 保持一致）/ 名称 **twin** / 其余默认 → Create。
4. 左侧 **Data Access Control**。
5. **Create** 并选择 twin 集群生成 **access token**，**立刻复制保存**（之后无法再取回）。
6. 用 **Usage Examples** 里的例子测试连接。
7. 回到 **Clusters** 打开 twin 集群，拿到 **endpoint**（代码配置 Qdrant 需要）。
8. 点 **Open Dashboard**，用 **API Key 作为密码**登录，可可视化 collection 与文档（初始为空，跑完流水线后可见）。

```bash
USE_QDRANT_CLOUD=true
QDRANT_CLOUD_URL=<the endpoint URL found at step 7>
QDRANT_APIKEY=<the access token created at step 5>
```

> [!info] 建议复习原书图表：第 575 页 - 图 11.6
> 图 11.6 展示 Qdrant 集群面板被灌入两个 collection 后的样子。
> **核心结论**：跑完流水线后即可在云端面板直接看到所有 collection，是验证上云是否成功的最快方式。

> [!warning] 原文笔误（p576）
> 验证命令写作 **`peotry poe run-end-to-end-data-pipeline`**（`peotry` → 应为 `poetry`）。按原文照录并标注。

##### 11.2.3 Setting up the ZenML cloud（p576）

1. 到 https://cloud.zenml.io 注册（**7 天免费试用**，足够跑本书示例）。
2. 填 onboarding 表单，创建**组织名唯一**的组织与名为 **twin** 的 **tenant**（tenant = 一个完全隔离环境中的 ZenML 部署）；**等几分钟**直到 tenant server 起来。
3. （可选）过一遍 **Quickstart Guide**。
4. 用 dashboard 提供的 `zenml connect` 命令把项目连到该 tenant，形如 `zenml connect --url https://0c37a553-zenml.cloudinfra.zenml.io`。
5. 跑一个流水线验证（此时**仍在本地运行**，但结果**记录到云端**）：`poetry poe run-digital-data-etl`。
6. 在 **Pipelines** 面板确认能看到第 5 步的流水线。

> [!warning] 版本一致性（p577）
> **ZenML server 版本必须与本地 ZenML 版本一致**（写作时均为 **0.64.0**）。不一致会出现奇怪行为或无法工作。
> 修法：在 `pyproject.toml` 里找到 zenml 依赖改成 server 的版本，然后 `poetry lock --no-update && poetry install`。

**创建 AWS stack（10 步）**（p577-578）：

1. 左侧 **Stacks** → **New Stack**。
2. 选 **Create New Infrastructure → In-browser Experience**（最简单，不需额外准备；不够灵活但够用）。
3. 云厂商选 **AWS**。
4. 位置选 **Europe (Frankfurt)—eu-central-1**（或与 MongoDB/Qdrant 相同的区域）。
5. **必须命名为 `aws-stack`**（后续命令依赖此名称）。
6. ZenML 会创建一组 **IAM roles**、**S3 bucket**（artifact storage）、**ECR repository**（container registry）、**SageMaker**（orchestrator）。
7. 点 **Next**。
8. 点 **Deploy to AWS** → 打开 AWS **CloudFormation** 页面。
9. 勾选所有" acknowledge AWS CloudFormation 将代你创建资源"的复选框 → **Create stack** → 等几分钟。
10. 回到 ZenML 页面点 **Finish**。

> [!note] 需要 admin 权限（p577）
> 开始本节前，确保你有一个**带 admin 权限的 AWS 账号**。

> [!tip] 想要更多控制权怎么办（p578）
> 若需要完全控制 AWS 资源，ZenML 提供 **Terraform** 选项，或直接把 ZenML 接到你现有的基础设施上。

**AWS 资源速查**（p578-579）：

| 资源 | 说明 |
| --- | --- |
| **IAM role** | 带权限策略的 AWS 身份，定义允许/拒绝的动作；**无需共享安全凭据**即可授予服务访问权限 |
| **S3** | 可扩展、安全的对象存储，可从任意位置存取文件；常用于数据备份、内容存储、数据湖。**比 Google Drive 更可扩展、更灵活** |
| **ECR** | 全托管的 Docker 容器注册表 |
| **SageMaker** | 全托管服务，用于快速构建、训练、部署 ML 模型 |
| **SageMaker Orchestrator** | 自动化 ML workflow 执行、管理 step 间依赖、保证训练与部署流水线的**可复现性与可扩展性**；同类工具：Prefect、Dagster、Metaflow、Airflow |
| **CloudFormation** | 用模板**建模与配置 AWS 资源**的 IaC 服务，减少管理时间 |

##### 11.2.4 Containerize the code using Docker（p579）

```dockerfile
FROM python:3.11-slim-bullseye AS release
ENV WORKSPACE_ROOT=/app/
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV POETRY_VERSION=1.8.3
ENV DEBIAN_FRONTEND=noninteractive
ENV POETRY_NO_INTERACTION=1

# 安装 Google Chrome（爬虫需要）：加签名 key → 配仓库 → 装 stable 版 → 删包列表以缩小镜像
RUN apt-get update -y && \
    apt-get install -y gnupg wget curl --no-install-recommends && \
    wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | gpg ...  # 原文抽取截断
    echo "deb [signed-by=/usr/share/keyrings/google-linux-signing-key.gpg] ..."    # 原文抽取截断
    apt-get update -y && \
    apt-get install -y google-chrome-stable && \
    rm -rf /var/lib/apt/lists/*

# 其他系统依赖
RUN apt-get update -y \
    && apt-get install -y --no-install-recommends build-essential \
    gcc \
    python3-dev \
    build-essential \
    libglib2.0-dev \
    libnss3-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir "poetry==$POETRY_VERSION"
RUN poetry config installer.max-workers 20      # 并行安装加速

WORKDIR $WORKSPACE_ROOT
COPY pyproject.toml poetry.lock $WORKSPACE_ROOT

RUN poetry config virtualenvs.create false && \          # 依赖直接装进容器 Python 环境
    poetry install --no-root --no-interaction --no-cache --without dev && \
    poetry self add 'poethepoet[poetry_plugin]' && \
    rm -rf ~/.cache/pypoetry/cache/ && \
    rm -rf ~/.cache/pypoetry/artifacts/

COPY . $WORKSPACE_ROOT
```

> [!tip] Dockerfile 分层缓存技巧（p582）
> **把安装步骤与复制其余文件解耦**。每条 Docker 命令都是一层并会被缓存；**改动某一层，其下所有层都会重新执行**。
> 由于**系统/项目依赖很少变，而代码经常变**，把 `COPY . ` 放在最后一步 → 重建镜像时**能充分利用缓存，构建飞快**。

```bash
docker buildx build --platform linux/amd64 -t llmtwin -f Dockerfile .
poetry poe build-docker-image
```

> [!warning] 必须指定 Linux 平台（p582）
> 镜像里的 **Google Chrome 安装器只在 Linux 上工作**，所以要 `--platform linux/amd64`。
> 即使你用 macOS / Windows，Docker 也能**模拟一个虚拟 Linux 容器**。

**推送到 ECR**（p583-584）：

```bash
AWS_REGION=<your_region>       # e.g. eu-central-1
AWS_ECR_URL=<your_account_id>
aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${AWS_ECR_URL}  # 原文抽取截断
docker tag llmtwin ${AWS_ECR_URL}:latest
docker push ${AWS_ECR_URL}:latest
```

> [!info] 建议复习原书图表：第 583-584 页 - 图 11.7 / 图 11.8 / 图 11.9
> 图 11.7 展示 AWS ECR 中前缀为 `zenml-*` 的仓库；图 11.8 展示 AWS region 与账号信息所在位置；图 11.9 展示镜像推送成功后的 ECR 仓库。
> **核心结论**：ZenML 创建的 ECR 仓库**以 `zenml-` 前缀命名**；登录成功后 CLI 会显示 **Login Succeeded**。

> [!note] 为什么先手动做一遍（p585）
> 每次改代码都要走完整套流程，**繁琐且易错**——下一节会用 **GitHub Actions 在 CD 流水线里自动化**。
> 但**先手动走一遍是为了理解幕后过程、不把它当黑盒**。原文强调：**理解这些细节对调试 CI/CD 流水线至关重要**（你要能读懂报错并知道怎么修）。

##### 11.2.5 Run the pipelines on AWS（p586）

```bash
zenml stack set aws-stack                            # 从默认 stack 切到 AWS stack
```

在 `configs/end_to_end_data.yaml` 里更新：

```yaml
settings:
  docker:
    parent_image: <YOUR ECR URL>   # e.g., 992382797823.dkr.ecr.eu-central-1.amazonaws.com/zenml-xxx
    skip_build: True
```

> [!note] 为什么用 latest（p585）
> 这样流水线**始终使用 ECR 中可用的最新 Docker 镜像**——每次推送新镜像，流水线就自动采用最新代码改动。

```bash
poetry poe export-settings-to-zenml                  # 把 .env 里的凭据导出为 ZenML secrets
zenml orchestrator update aws-stack --synchronous=False   # 异步运行，避免等待导致超时
poetry poe run-end-to-end-data-pipeline
```

> [!info] 建议复习原书图表：第 586-588 页 - 图 11.10 / 图 11.11 / 图 11.12
> 图 11.10 是 ZenML 中 `end_to_end_data` 流水线运行状态；图 11.11 是某个 step 的元数据（代码与日志）；图 11.12 是 SageMaker dashboard 的 **Processing** 列。
> **核心结论**：ZenML dashboard 可看到流水线最新状态与**每个 step 的代码与日志**；AWS SageMaker 的 Processing 作业列表则展示真正执行 ZenML 流水线的处理任务。

```bash
poetry poe set-local-stack   # 想回到本地跑
zenml disconnect             # 想断开 ZenML cloud，回到本地版
```

> [!warning] 其他流水线需各自改配置（p587）
> 跑其他流水线时，要把 `configs/` 下对应配置文件的 `settings.docker.parent_image` 也改掉。

##### 11.2.6 Troubleshooting: ResourceLimitExceeded（p588）

ZenML 默认使用 **`ml.t3.medium` EC2** 机器（属于 AWS freemium tier），但**部分 AWS 账号默认无法访问这些 VM**。

排查与解决：

1. AWS 控制台搜索 **Service Quotas**。
2. 左侧 **AWS services** → 搜 **Amazon SageMaker** → 搜 **`ml.t3.medium`**。
3. 若你的配额为 **0**，需在 **Applied account-level quota value** 列申请提升到与示例相近的数值。
4. **整个过程免费，只需几次点击**；但可能要**等几小时到一天** AWS 才批准。
5. 官方指南：https://repost.aws/knowledge-center/sagemaker-resource-limit-exceeded-error

> [!info] 建议复习原书图表：第 589 页 - 图 11.13
> 图 11.13 展示 SageMaker `ml.t3.medium` 的期望配额值。
> **核心结论**：配额为 0 时需主动申请提升，这是 ZenML + SageMaker 上手最常见的阻塞点之一。

```bash
poetry poe delete-settings-zenml      # 改了 .env 后先删旧 secrets
poetry poe export-settings-to-zenml   # 再重新导出
```

#### 11.3 Adding LLMOps to the LLM Twin（p590）

> [!abstract] 为什么要 CI/CD/CT
> 保证推到主分支的每个 feature **一致且经过测试**；自动化部署与训练能**支持协作、节省时间、减少人为错误**。
> 最后再加 **prompt monitoring（Opik / Comet ML）** 与 **alerting（ZenML）**：**由于 LLM 系统非确定性，捕获并存储 prompt trace 对监控 ML 逻辑至关重要**。

##### 11.3.1 LLM Twin's CI/CD pipeline flow（p590）

**分支模型**：两个环境 **staging** 与 **production**。开发新 feature 时**从 staging 切分支**，开发完**向 staging 开 PR**，合入后再走 staging → production。

> [!info] 建议复习原书图表：第 592 页 - 图 11.14
> 图 11.14 展示 CI/CD 流水线流程。
> **核心结论**：**CI 在 PR 打开时触发**；**CD 在分支合并后运行**（把代码构建成新 Docker 镜像推到 ECR）。

**CI 步骤的推荐顺序**（p590-591）：

1. **gitleaks checks**（扫描误提交的凭据与敏感信息）
2. **Linting checks**
3. **Formatting checks**
4. **Automated testing**（单元与集成测试）

> [!tip] 顺序为什么重要（p590）
> **静态分析（前 3 步）比自动化测试跑得快**，所以**放在 CI 流水线开头是好实践**——快速失败，节省时间与算力。
> 任一检查失败 → CI 失败 → **PR 无法合入 staging**，直到修复。
> staging → production 时**重复同样流程**（开 PR → 自动跑 CI → 才能合入）。

> [!note] 仓库实际做法（p592-593）
> 本书仓库**只有 main 分支（即 production）+ feature 分支**，为简化。要扩展这套流程，只需**创建一个 staging 分支并把它加进 CD 流水线**。

**Formatting vs Linting 的区别**（p593）：

| | Formatting | Linting |
| --- | --- | --- |
| 关注 | 代码的**风格与结构**（视觉一致性）：空格位置、缩进、行长度等 | 代码中**潜在问题**（可能导致 bug、低效或不符合编码规范） |
| 目的 | **可读性与可维护性**——团队里无论谁写的，代码看起来都一样 | **尽早发现错误或坏实践**，提升代码质量、降低 bug 概率 |
| 例子 | 缩进错误（混用空格与 Tab）；行过长（超过 79 或 88 字符）；运算符/逗号前后缺空格或多空格 | 未使用的 import 或变量；使用了未定义的变量/函数；危险代码（如判断 None 时用 `==` 而非 `is`） |

> [!note] 工具（p594）
> 使用 **Ruff**：同时覆盖**格式化**（常见格式问题 + PEP 8 合规）与**更深层的 linting**（潜在错误与代码质量）。
> **Ruff 用 Rust 编写，对大代码库非常快**。

##### 11.3.2 Quick overview of GitHub Actions（p594）

| 概念 | 说明 |
| --- | --- |
| **Workflows** | 定义在 `.github/workflows` 目录下的 YAML 文件，说明做什么（build/test/deploy）与何时做（on push / on PR） |
| **Jobs** | workflow 由 job 组成，job 是**在同一 runner 上执行的一组步骤**；每个 job 在自己的虚拟环境里跑 |
| **Steps** | job 由多个独立 step 组成，可以是 action 或 shell 命令 |
| **Actions** | 可复用的命令或脚本，可用 Marketplace 上的预制 action 或自己写；**可理解为 Python 函数** |
| **Runners** | 运行 job 的服务器；GitHub 提供托管 runner（Linux / Windows / macOS），也可自托管 |

```yaml
name: Example
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
         - name: Checkout
           uses: actions/checkout@v3
         - name: Setup Python
           uses: actions/setup-python@v3
           with:
               python-version: "3.11"
```

触发事件：`push`、`pull_request`、`schedule` 等。

##### 11.3.3 The CI pipeline（p595）

两个 job：**QA job**（Ruff 格式化 + linting，外加 **gitleaks** 扫描泄露的 secrets）与 **test job**（**Pytest** 跑全部自动测试；本书只实现了 dummy test 作示范，可按本书结构扩展真实测试）。

`.github/workflows/ci.yaml`：

```yaml
name: CI
on:
  pull_request:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true      # 同一 ref 只跑一个实例；新 run 触发时取消上一个

jobs:
  qa:
    name: QA
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Setup Python
        uses: actions/setup-python@v3
        with:
          python-version: "3.11"
      - name: Install poetry
        uses: abatilo/actions-poetry@v2
        with:
          poetry-version: 1.8.3
      - name: Install packages
        run: |
          poetry install --only dev
          poetry self add 'poethepoet[poetry_plugin]'
      - name: gitleaks check
        run: poetry poe gitleaks-check
      - name: Lint check [Python]
        run: poetry poe lint-check
      - name: Format check [Python]
        run: poetry poe format-check

  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      …                          # 同样安装 Python 3.11 + Poetry 1.8.3
      - name: Install packages
        run: |
          poetry install –-without aws     # 注意：需装全量依赖才能跑测试
          poetry self add 'poethepoet[poetry_plugin]'
      - name: Run tests
        run: |
          echo "Running tests..."
          poetry poe test
```

> [!note] 两处细节（p597-598）
> - `concurrency` 用 **cancel-in-progress: true** 防止同一 workflow 的冗余执行。
> - QA job 只装 **dev 依赖**（`--only dev`），test job 要装**全量依赖**（`--without aws`）才能跑测试。

> [!info] 建议复习原书图表：第 599 页 - 图 11.15
> 图 11.15 展示 GitHub 仓库 Actions 标签页中的 CI 流水线运行结果（commit 信息为 `feat: Add Docker image and CD pipeline`，跑了 **QA** 与 **Test** 两个 job）。
> **核心结论**：QA 与 test 任一失败 → workflow 失败 → **PR 无法合并**，从而保证新 feature 符合仓库标准且不破坏既有功能。

##### 11.3.4 The CD pipeline（p599）

自动化 4 步：**设置 Docker → 登录 AWS → 构建镜像 → 推送到 ECR**。

`.github/workflows/cd.yaml`：

```yaml
name: CD
on:
  push:
    branches:
      - main

jobs:
  build:
    name: Build & Push Docker Image
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      - name: Build images & push to ECR
        id: build-image
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          tags: |
            ${{ steps.login-ecr.outputs.registry }}/${{ secrets.AWS_ECR_NAME }}:${GITHUB_SHA}}   # 原文抽取截断
            ${{ steps.login-ecr.outputs.registry }}/${{ secrets.AWS_ECR_NAME }}:latest           # 原文抽取截断
          push: true
```

> [!tip] 双 tag 的意义（p602）
> 镜像同时打 **`latest`** 与 **commit SHA** 两个 tag → 既能**始终用最新镜像**，又能**回溯到生成该镜像的那次 commit**。
> 要扩展 staging/dev 环境，只需在 YAML 开头的 `on.push.branches` 里**加上分支名**。

> [!info] 建议复习原书图表：第 602 页 - 图 11.16
> 图 11.16 展示 PR 合入 production 分支后 CD 流水线的样子（只有 **Build & Push Docker Image** 一个 job）。
> **核心结论**：CD 的职责边界很清晰——**只做鉴权、构建、推送**，不做测试。

##### 11.3.5 Test out the CI/CD pipeline（p602）

1. **Fork** LLM-Engineering 仓库以获得完整写权限（官方教程：https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo）。
2. 到 **Settings → Security → Secrets and Variables → Actions → Secrets**，创建**四个 repository secret**：
   - `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`（全书用的 AWS 凭据，第 2 章讲过如何创建）
   - `AWS_REGION`（如 `eu-central-1`）
   - `AWS_ECR_NAME`
3. 触发 **CI**：建 feature 分支 → 改代码或文档 → 向 main 开 PR。
4. 触发 **CD**：把该 PR 合入 main。
5. CD 完成后去 **ECR** 确认镜像推送成功。

> [!warning] AWS_ECR_NAME 的坑（p603）
> `AWS_ECR_NAME` **只填仓库名**（如 `zenml-vrsopg`），**不要填完整 URI**（如 `992382797823.dkr.ecr.eu-central-1.amazonaws.com/zenml-vrsopg`）。

##### 11.3.6 The CT pipeline（p604）

> [!question] CI/CD 与 CT 的核心区别（p604）
> **CI/CD** 负责**测试、构建、部署你的代码**——这是**任何软件程序**都有的维度。
> **CT（Continuous Training）** 利用 CI/CD 管理的代码，去**自动化 data、training、model-serving 流程**——**data 与 model 这两个维度只存在于 AI 世界**。

**两个让 CT 变简单的设计选择**（p604-605）：

1. **FTI 架构**：模块化系统 + 清晰的接口与组件，使流水线之间的关系易于捕获与自动化。
2. **从 day 0 就用编排器**：一开始就上 ZenML（早期只用本地版）。它作为流水线的入口与执行监控手段，**迫使我们解耦每条流水线，并只通过各类数据存储（数据仓库、特征平台、artifact store）传递通信**。
   额外收益：**省掉了写一个繁琐 CLI 来配置应用**——直接用 **YAML 配置文件**开箱即用。

> [!info] 建议复习原书图表：第 606 页 - 图 11.19
> 图 11.19 展示 CT 流水线：为完全自动化训练与部署而需要串联起来的所有流水线。
> **核心结论**：这些流水线并不新，它们**聚合了全书覆盖的所有内容**；到这一步可以把它们当作**相互作用的黑盒**来对待。

**Initial triggers 的三种类型**（p606-607）：

| 类型 | 说明 |
| --- | --- |
| **Manual triggers** | 通过 CLI 或编排器 dashboard（此处为 ZenML dashboard）触发。**仍然极其强大**——**一个动作就能启动从数据采集到部署的整个 ML 系统**，不用摆弄几十个可能配错或顺序跑错的脚本 |
| **REST API triggers** | 通过 HTTP 请求调用流水线。**非常适合把 ML 流水线与其他组件集成**：例如一个 watcher 持续监听新文章，发现后用 REST API 触发 ML 逻辑 |
| **Scheduled triggers** | 按固定间隔调度（每日/每小时/每分钟）。多数编排器（含 ZenML）提供 **cron 表达式**接口，如 `Schedule(cron_expression="* * 1 * *")` |

> [!warning] 原文笔误（p606）
> "As illustrated in **Figure 11.18**, we initially want to trigger the data collection pipeline."
> 图 11.18 实为 GitHub Actions secrets 图；此处应为 **图 11.19（CT pipeline）**。另外 cron 示例 `"* * 1 * *"` 的注释写的是 "every hour"，但该表达式实际表示**每月 1 号每分钟**，也是一处不一致。两处均按原文照录并标注。

**LLM Twin 为什么选手动触发**（p607）：没有其他组件可利用 REST API 触发；且数据集来自 **ZenML configs 里定义的静态链接列表**，**定时跑没有意义**（每次结果都一样）。

> [!note] 可能的下一步（p607）
> 实现一个 **watcher** 监听新文章：发现后生成新 config 并通过 **REST API** 触发流水线；
> 或把 watcher 实现为**一条额外流水线**，用 **schedule trigger** 每天找新数据，找到就执行整个 ML 系统，没找到就停止。
> **结论**：一旦你能**用一条命令手动触发所有 ML 流水线**，就能快速适配到更复杂高级的场景。

**Trigger downstream pipelines**（p607-608）：

为简化，本书**把所有流水线顺序串联**：数据采集完成 → 触发 feature 流水线 → 完成后触发 dataset generation 流水线 → 依此类推。

```python
@pipeline
def end_to_end_data(
    author_links: list[dict[str, str | list[str]]], … # Other parameters…
) -> None:
    wait_for_ids = []
    for author_data in author_links:
        last_step_invocation_id = digital_data_etl(
            user_full_name=author_data["user_full_name"], links=author_data["links"]  # 原文截断
        )
        wait_for_ids.append(last_step_invocation_id)
    author_full_names = [author_data["user_full_name"] for author_data in author_links]  # 原文截断
    wait_for_ids = feature_engineering(author_full_names=author_full_names, after=wait_for_ids)  # 原文截断
    # generate_instruct_datasets(…)
    # training(…)
    # deploy(…)
```

> [!warning] 这不是最佳做法（p609）
> 原文明确承认：**把所有步骤压缩进一条单体流水线是要避免的**（见图 11.20）。
> 通常应该**让每条流水线保持隔离，用 trigger 去启动下游流水线**——这样系统**更易理解、调试与监控**。
> **妥协的原因**：ZenML cloud 免费试用**最多只允许 3 条流水线**，而我们有更多，所以压缩成一条来规避限制。

> [!info] 建议复习原书图表：第 609 页 - 图 11.20
> 图 11.20 展示 ZenML dashboard 中的端到端流水线（单体形态）。
> **核心结论**：这是**为绕开免费版限制**而做的妥协，不是推荐架构。

**正确做法**：自托管 ZenML 或购买 license 后，可以**让一条流水线独立触发另一条**：

```python
from zenml import pipeline, step

@pipeline
def digital_data_etl(user_full_name: str, links: list[str]) -> str:
    user = get_or_create_user(user_full_name)
    crawl_links(user=user, links=links)
    trigger_feature_engineering_pipeline(user)

@step
def trigger_feature_engineering_pipeline(user):
    run_config = PipelineRunConfiguration(…)
    Client().trigger_pipeline("feature_engineering", run_configuration=run_config)  # 原文截断

@pipeline
def feature_engineering(author_full_names: list[str]) -> list[str]:
    … # ZenML steps
```

> [!note] 通用性（p610）
> 每条流水线都有自己的独立 run，**一条按序触发下一条**。
> 这个能力**不是 ZenML 独有，而是编排器工具的共性**——学到的原则通用，**变的只是与工具交互的方式**。

##### 11.3.7 Prompt monitoring（p609）

**基础示例**：

```python
from opik import track
import openai
from opik.integrations.openai import track_openai

openai_client = track_openai(openai.OpenAI())

@track
def preprocess_input(text: str) -> str:
    return text.strip().lower()

@track
def generate_response(prompt: str) -> str:
    response = openai_client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content

@track
def postprocess_output(response: str) -> str:
    return response.capitalize()

@track(name="llm_chain")
def llm_chain(input_text: str) -> str:
    preprocessed = preprocess_input(input_text)
    generated = generate_response(preprocessed)
    postprocessed = postprocess_output(generated)
    return postprocessed

result = llm_chain("Hello, do you enjoy reading the book?")
```

> [!tip] `@track` 的作用（p610-611）
> 用 `@track()` 装饰每个函数 → 记录其**输入与输出** → 最终**聚合为一条 trace**。
> 于是你能拿到：初始输入文本、生成的答案、以及**调试所需的全部中间步骤**。

**附加元数据与反馈分数**（p611-612）：

```python
from opik import track, opik_context

@track
def llm_chain(input_text):
    # LLM chain code
    # ...
    opik_context.update_current_trace(
        tags=["inference_pipeline"],
        metadata={"num_tokens": compute_num_tokens(…)},
        feedback_scores=[
            {
                "name": "user_feedback",
                "value": 1.0,
                "reason": "The response was valuable and correct."
            },
            {
                "name": "llm_judge_score",
                "value": compute_llm_judge_score(…),
                "reason": "Computing runtime metrics using an LLM Judge."
            }
        ]
    )
```

> [!info] 建议复习原书图表：第 613 页 - 图 11.21
> 图 11.21 是推理流水线服务架构（两个微服务）。
> **核心结论**：**LLM 微服务职责很窄**（只接收已含用户输入与上下文的 prompt，返回答案），所以**监控流水线应该放在业务微服务里**——它协调整个端到端流程。具体到实现：**Opik 代码写在第 10 章开发的 FastAPI server 中**。

```python
from opik import track

@track
def call_llm_service(query: str, context: str | None) -> str:
    llm = LLMInferenceSagemakerEndpoint(…)
    answer = InferenceExecutor(llm, query, context).execute()
    return answer

@track
def rag(query: str) -> str:
    retriever = ContextRetriever()
    documents = retriever.search(query, k=3 * 3)
    context = EmbeddedChunk.to_context(documents)
    answer = call_llm_service(query, context)
    return answer
```

**可以继续加细粒度**：装饰 `ContextRetriever.search()`、`SelfQuery.generate()` 等，直到检索优化方法层。

> [!warning] 粒度的平衡（p614-615）
> 详细监控是健康的，但**监控一切是危险的**——会带来太多噪音，**让人工理解 trace 变困难**。
> **经验法则**：先追踪最关键的几个函数（`rag()`、`call_llm_service()`），**按需逐步增加粒度**。
> 决定加多少粒度是**开发者的责任**。

**完整版：附加 tags 与 metadata**（p615）：

```python
@track
def rag(query: str) -> str:
    retriever = ContextRetriever()
    documents = retriever.search(query, k=3 * 3)
    context = EmbeddedChunk.to_context(documents)
    answer, prompt = call_llm_service(query, context)
    trace = get_current_trace()
    trace.update(
        tags=["rag"],
        metadata={
            "model_id": settings.HF_MODEL_ID,
            "embedding_model_id": settings.TEXT_EMBEDDING_MODEL_ID,
            "temperature": settings.TEMPERATURE_INFERENCE,
            "prompt_tokens": compute_num_tokens(prompt),
            "total_tokens": compute_num_tokens(answer),
        }
    )
    return answer
```

**三个必须持续监控的方面**（p615-616）：

| 方面 | 说明 |
| --- | --- |
| **Model configuration** | 既包括 LLM，也包括 RAG 层里的其他模型。最关键的是**model IDs**，还应记录**temperature** 等显著影响生成的参数 |
| **Total number of tokens** | 持续分析**输入 prompt token 数与总 token 数**的统计——**直接影响服务成本**。若**总 token 数均值突然上升，是系统有 bug 的强信号** |
| **The duration of each step** | 追踪 trace 内每一步耗时，用于**定位瓶颈**；某请求延迟异常时能快速找到问题源头 |

##### 11.3.8 Alerting（p616）

用 ZenML 可以在**任意平台**（email、Discord、Slack）快速实现告警。例如在训练流水线上加 callback，在**流水线失败或训练成功完成**时发通知：

```python
from zenml import get_pipeline_context, pipeline

@pipeline(on_failure=notify_on_failure)
def training_pipeline(…):
    …
    notify_on_success()
```

```python
from zenml.client import Client
alerter = Client().active_stack.alerter

def notify_on_failure() -> None:
        alerter.post(message=build_message(status="failed"))

@step(enable_cache=False)
def notify_on_success() -> None:
        alerter.post(message=build_message(status="succeeded"))
```

> [!note] 实现套路（p616）
> 三步：① 从当前 stack 拿 **alerter** 实例；② 按需构造消息；③ 发到你选择的通知渠道。
> **alerter 是 MLOps/LLMOps 基础设施的关键组件**，ZenML 与多数编排器都把它做得很简单。

#### 11.4 Summary（p616）

- 理论：DevOps → MLOps（核心组件与原则）→ LLMOps 的差异（**prompt 监控、guardrails、human-in-the-loop 反馈**）。
- 为什么**大多数公司不该从零训练 LLM**，而应通过 **prompt engineering 或微调**做优化。
- CI/CD/CT 是什么；ML 应用的**三个核心维度（code、data、model）**；以及**部署之后，监控与告警层比以往任何时候都更关键**（因为模型会退化）。
- 实操：把 LLM Twin 流水线上云——MongoDB、Qdrant、ZenML cloud，以及支撑应用的全部 AWS 资源；**Dockerize 并推送到 ECR**，供 AWS SageMaker 执行。
- 最后：用 **GitHub Actions** 实现 CI/CD，用 **ZenML** 实现 CT，用 **Opik（Comet ML）** 实现监控流水线，用 **ZenML** 实现告警系统——这些是给任何 LLM 应用加 MLOps/LLMOps 的**基础支柱**。

> [!tip] 全书收尾（p617）
> 本书的框架**可以快速外推到其他 LLM 应用**。虽然以 LLM Twin 为例，但**大多数策略都可适配其他项目**——**换掉数据、对代码做少量改动，就能得到一个全新的应用**。
> 原文金句：**Data is the new oil, remember?**

#### 11.5 References（p618）

| 主题 | 文献 / 链接 |
| --- | --- |
| What is DevOps? | GitLab（2023-01-25）https://about.gitlab.com/topics/devops/ |
| Building a generative AI platform | Chip Huyen（2024-07-25）https://huyenchip.com/2024/07/25/genai-platform.html |
| Lightricks 推荐引擎案例 | https://www.qwak.com/academy/lightricks-customer-story-building-a-recommendation-engine-from-scratch |
| What is LLMOps? | Google Cloud https://cloud.google.com/discover/what-is-llmops |
| MLOps：ML 的持续交付与自动化流水线 | Google Cloud https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning |
| MLOps Principles / Motivation | ml-ops.org（2024-07-05） |
| Monitoring ML Systems | Goku Mohandas（2022）https://madewithml.com/courses/mlops/monitoring/ |
| Testing ML Systems: Code, Data and Models | Goku Mohandas（2022）https://madewithml.com/courses/mlops/testing/ |
| **Semantic Versioning 2.0.0** | Tom Preston-Werner https://semver.org/ |
| **CheckList: Beyond Accuracy**（行为测试） | Ribeiro, Wu, Guestrin, Singh（2020-05-08）arXiv:2005.04118 |
| Understanding LLMOps | W&B（2023-11-30）https://wandb.ai/site/articles/understanding-llmops-large-language-model-operations/ |
| zenml-huggingface-sagemaker 示例 | https://github.com/zenml-io/zenml-huggingface-sagemaker |

---

## 附录 MLOps Principles（p620）

> [!abstract] 附录定位
> 构建健壮可扩展的 ML 系统**不只靠强大的模型**，还需要**运营化整个 ML 生命周期**的整体方法。
> 附录展开**六大 MLOps 原则**——**与任何工具无关**，是设计生产级应用的指南，保证各阶段的**一致性、可靠性与可扩展性**。

### A.1 Automation or operationalization（p620）

三个逐级演进的层次：

| 层次 | 说明 |
| --- | --- |
| **1. Manual process** | 早期实验迭代阶段，数据科学家**手工执行**每一步（数据准备与验证、模型训练、测试），**常用 Jupyter notebooks**。产出是"用于准备数据与训练模型的代码" |
| **2. Continuous training (CT)** | 自动化**模型训练**——需要时触发重训；通常同时自动化**数据与模型验证**。由 **ZenML** 这类编排工具在所有代码之上做粘合并按触发器运行 |
| **3. CI/CD** | 实现 CI/CD 流水线以**快速可靠地把 ML 代码部署到生产**。关键进步是**自动构建、测试与部署 data、ML 模型与训练流水线组件**，快速推到 staging / production |

> [!tip] 常见 CT 触发器（p621）
> **按计划**（如每天），或**特定事件**（如**新数据上传**、**监控系统检测到性能下降**）——给你适配各种触发器的灵活性。

> [!info] 建议复习原书图表：第 622 页 - 图 A.1
> 图 A.1 展示 **FTI 架构之上的 CI/CD/CT**。图分两部分：**上半是自动化流程**，**下半是数据科学团队手工做实验**的部分。
> **核心结论**：**CT 自动化 FTI 流水线；CI/CD 则构建、测试并把新版 FTI 流水线代码推到生产**。
> 一旦 DS 团队通过改进数据处理方式或模型架构提升了模型，就把代码推到代码仓库 → **触发 CI/CD 去 build、test、package、deploy 这些变更到 FTI 流水线**。
> 由于本书的系统用 **FTI（feature / training / inference）架构**构建，可以**快速从手工流程演进到 CI/CD/CT**。

### A.2 Versioning（p623）

**code / model / data 三者必须分别追踪与版本化。**

| 对象 | 做法 |
| --- | --- |
| **Code** | 用 **Git**：每次变更生成一个 **commit**（代码快照）。Git 系工具通常还能做 **release**（打包多个 feature 与 bugfix）。commit 的标识符**不具人类可读性**，而 release 遵循更通用的约定：**major.minor.patch**（如 `v1.2.3`：1 = major，2 = minor，3 = patch）。工具：GitHub、GitLab |
| **Model** | 用 **model registry** 存储、共享、版本化。版本约定与代码 release 相同，即 **Semantic Versioning**——除 major/minor/patch 外，还支持 **alpha / beta** 标记。此时还可借助 **ML metadata store** 给模型附加信息（训练数据、架构、性能、延迟等），形成**团队与公司内可轻松检索的模型目录** |
| **Data** | **最不直接**，取决于数据类型（结构化/非结构化）与规模（大/小）。结构化数据可用**带 version 列的 SQL 数据库**；其他流行方案是类 Git 系统，如 **DVC**（Data Version Control）；还有基于 **artifact** 的方案（类似 model registry）——在数据之上加一个虚拟层，每次变更都创建新版本 |

> [!note] 存储要求（p624）
> 无论哪种方案，**数据都必须存在本地（on-premises）或云对象存储（如 AWS S3）**。
> **Comet.ml、W&B、ZenML** 都提供强大的 artifact 功能。

### A.3 Experiment tracking（p624）

训练 ML 模型是**完全迭代、实验性的过程**：需要**并行跑多个实验**，按**一组预定义指标**比较，决定哪个进入生产。
实验追踪工具让你记录**指标与模型预测的可视化**等全部必要信息，从而**轻松比较所有实验、选出最佳模型**。
工具：**Comet ML、W&B、MLflow、Neptune**。

### A.4 Testing（p625）

必须**跨三个维度测试**：**data、model、code**。同时还要确保 **feature / training / inference 三条流水线与外部服务（如特征平台）良好集成、作为系统协同工作**。
Python 下最常用的测试工具是 **pytest**（也是本书推荐的）。

**六类测试**（p625-626）：

| 类型 | 说明 |
| --- | --- |
| **Unit tests** | 聚焦**单一职责**的独立组件，如"两个张量相加"或"在列表里找元素"的函数 |
| **Integration tests** | 评估系统内**已集成组件/单元之间的交互**，如数据评估流水线或特征工程流水线如何与数据仓库、特征平台集成 |
| **System tests** | 检验**整个系统**（完整且集成的应用），严格评估端到端功能，含**性能、安全性与整体用户体验** |
| **Acceptance tests**（UAT） | 确认系统满足既定需求，可以部署 |
| **Regression tests** | 检查**先前已发现的错误**，确保新变更不会重新引入它们 |
| **Stress tests** | 在**极端条件**（高负载或资源受限）下评估性能与稳定性，找到**崩溃点**，确保系统能应对意外尖峰 |

> [!info] 建议复习原书图表：第 626 页 - 图 A.2
> 图 A.2 展示测试类型。
> **核心结论**：**回归测试被刻意排除在图外**——它**不是一个独立的测试阶段**，而是**贯穿单元、集成、系统、验收、压力各层的持续过程**。

**测什么**（p627）：

把组件当**黑盒**，你能控制的只有**输入与输出**——验证"给定输入得到预期输出"。通常要测：

- **Inputs**：数据类型、格式、长度、边界情况（min/max、small/large 等）
- **Outputs**：数据类型、格式、异常，以及**中间输出与最终输出**

**测试示例**（p627）：

- **代码测试**：沿用经典软件工程标准。例如验证**一个句子被清洗成预期的样子**；或用**不同的句子与 chunk size** 断言 **chunking 算法**工作正常。
- **数据测试**：主要是**数据有效性（data validity）**。有效性代码通常在**原始数据从数据仓库摄入后**或**特征计算完成后**运行，**属于 feature pipeline 的一部分**。
  - 表格数据：检查**非 null 值**、分类变量**只含预期值**、浮点值**恒为正**。
  - 非结构化文本：检查**长度、字符编码、语言、特殊字符、语法错误**。
- **模型测试**：**最棘手**，因为模型训练是 ML 系统里**最非确定性**的过程。

> [!warning] ML 系统的隐蔽失败模式（p628）
> 与传统软件不同，**ML 系统可以成功跑完且不抛任何错误，却产出错误结果**——这只有在**评估或测试时**才能观察到。

**标准模型测试技术**（p628）：

1. 输入与模型输出**张量的形状**
2. 训练**一个（或多个）batch 后 loss 下降**
3. **在小 batch 上过拟合，loss 趋近 0**
4. 训练流水线在**所有受支持设备**（CPU 与 GPU）上都能跑
5. **early stopping 与 checkpoint 逻辑**正常工作

> [!tip] 成本权衡（p628）
> 所有测试都在 **CI 流水线**里触发。若某些测试（如模型测试）**成本较高**，可以**只在特定条件下执行**——例如**只在修改了模型代码时**才跑。

**行为测试（behavioral testing）**（p628-630）：

把**代码测试的策略搬到模型上**——**把模型当黑盒，只看输入数据与预期输出**，因此**方法与模型无关（model agnostic）**。
奠基论文：**Beyond Accuracy: Behavioral Testing of NLP Models with CheckList**（强烈推荐深入阅读）。论文提出三类测试（以"从句子中抽取主体"的模型为例）：

| 类型 | 定义 | 示例 |
| --- | --- | --- |
| **Invariance** | 输入的改变**不应**影响输出（如同义词替换） | `The advancements in AI are changing the world rapidly` → `ai`；`The progress in AI is changing the world rapidly` → `ai` |
| **Directional** | 输入的改变**应该**影响输出 | `Deep learning used for sentiment analysis.` → `deep-learning`；`RNNs for sentiment analysis.` → `rnn` |
| **Minimum functionality** | 最简单的一组输入与预期输出组合 | `NLP is the next big wave in machine learning.` → `nlp`；`MLOps is ...` → `mlops`；`This is about graph neural networks.` → `gnn` |

> [!note] 延伸阅读
> **Testing Machine Learning Systems: Code, Data, and Models** by Goku Mohandas：https://madewithml.com/courses/mlops/testing/

### A.5 Monitoring（p630）

> [!abstract] 为什么 ML 系统必须监控（p630-631）
> 传统软件系统是**基于规则、确定性**的——一旦建好就始终按定义工作。
> **ML 系统不是**：我们**没有显式描述它该如何工作**，而是**用数据编译出一个概率性解**，这意味着**模型会持续暴露在某种程度的退化中**——因为**生产数据与训练数据可能不同**，发货的模型自然不知道如何处理这些场景。
> 正确姿态：**不要试图避免，而是建立"及时发现并修复"的策略**。监控检测到性能退化 → 触发告警 → 提示模型需要**手动、自动或两者结合**地重训。
> **为什么要重训**：训练数据与生产输入之间发生 drift 导致性能退化时，**唯一解法是用捕获了全部新场景的新数据集去适配或重训模型**。

**Logs**（p631）：做法直白——**捕获一切**：

- 记录**系统配置**
- 记录 **query、结果以及任何中间输出**
- 记录组件**开始、结束、崩溃**等时刻
- **每条日志都要打标签与标识**，以明确其出处

> [!note] 日志量问题（p631）
> 捕获所有活动会让日志量迅速膨胀，但你可以利用**大量自动化日志分析与异常检测工具**（用 AI 高效扫描全部日志）来有效管理。

**Metrics**（p631）：

| 类别 | 说明 |
| --- | --- |
| **System metrics** | 服务级别指标（**latency、throughput、error rates**）与**基础设施健康**（CPU/GPU、内存）。传统软件与 ML 都用，是判断基础设施是否正常工作、能否提供良好用户体验的关键 |
| **Model metrics** | 量化评估指标（**accuracy、precision、F1**），以及受模型影响的**业务指标**（**ROI、click rate**） |

> [!tip] 滑动窗口 metrics（p632）
> 分析**整个部署周期的累计性能指标往往是无效的**；应该**按与应用相关的时间间隔（如每小时）评估**。
> 做法：**对输入开窗，在窗口级别计算并聚合指标**。这类**滑动指标**能更清晰地反映系统健康，让我们**更早发现问题，而不被历史数据掩盖**。

> [!note] Proxy metric（p633）
> 生产数据往往**拿不到 ground-truth 结果**（延迟大或需人工标注）。
> 解法：构造一个**近似信号**来估计模型性能，或**给一小部分实时数据打标**来评估。
> 在 ML 监控语境中，**近似信号又叫 proxy metric**，通常由 **drift detection 方法**实现。

**Drifts（漂移）**（p633）：漂移是 **proxy metrics**，帮我们**无需 ground truth / labels** 就能及时发现生产模型的潜在问题。

> [!info] 建议复习原书图表：第 633 页 - 表 A.1
> 表 A.1 列出漂移类型及其对 **inputs (features)** 与 **outputs (ground truths/labels)** 的影响。
> **核心结论**：三类漂移（data / target / concept）在"输入分布是否变、输出分布是否变、二者关系是否变"上各不相同，是选择检测手段的依据。

| 漂移类型 | 定义与示例 |
| --- | --- |
| **Data drift**（也叫 feature drift / covariate shift，图 A.3） | **生产数据分布偏离训练数据分布** → 模型无法处理特征空间的变化 → 预测可能不可靠。成因可能是**现实自然变化**，也可能是**系统性问题**（缺数据、流水线错误、schema 变更）。**漂移刚开始时性能退化可能并不明显**（尤其模型插值能力强时）——**这正是考虑重训的理想时机** |
| **Target drift** | **输出分布**发生变化：分布形状改变，或分类任务中**类别的增删**。重训可缓解，但往往可以通过**调整 head 处理步骤与模型 head 以支持新的输出类别 schema**来避免。例：一个判断图片含动物还是人的分类器，来了建筑图片 → 可以让模型支持 unknown 类，或调整 head 加入新类 |
| **Concept drift**（图 A.4） | **输入与输出之间的关系本身发生了变化** → 模型此前学到的"输入→输出"关联模式过时 → 模型失效。表现形式：**随时间渐变** / **因外部事件突变** / **因周期性事件而周期出现**。例：预测某人是否会买某款车，原为美国市场而建，放到欧洲市场（人们倾向买更小的车）→ "车的尺寸"特征与"购买概率"输出之间产生漂移 |

> [!warning] 三类漂移可能同时发生（p636）
> 原文明确提示：**All these types of drift can happen simultaneously, complicating pinpointing the exact sources of drift.**
> （同时发生时，定位漂移的确切来源会变得复杂。）

> [!info] 建议复习原书图表：第 634 页 - 图 A.3 / 第 636 页 - 图 A.4
> 图 A.3 展示 data drift 示例（训练分布 vs 生产分布偏移）；图 A.4 展示 concept drift 的三种时间形态。
> **核心结论**：data drift 看**输入分布**是否偏移；concept drift 看**输入-输出映射关系**是否过时，且可渐变、突变或周期性出现。

**How to detect and measure drifts**（p636）：

需要两类窗口：

| 窗口 | 说明 |
| --- | --- |
| **Reference window** | 用作**基线**的数据点集合，用于与生产数据分布比较以识别漂移；**通常取自训练数据集** |
| **Test window** | ML 系统**在生产中采集**的数据点集合；与 reference window 比较以判断是否发生漂移 |

检测方法 = **假设检验**，验证两个窗口之间分布是否变化：

```python
# 连续单特征 → KS 检验（univariate / 1D test），需对每个要监控的特征各跑一次
from alibi_detect.cd import KSDrift
cd = KSDrift(X_ref, p_val=.05, preprocess_fn=preprocess_fn, input_shape=…)  # 原文抽取截断

# 分类变量 → chi-squared univariate 检验，判断生产中的事件频率是否与 reference 分布一致
```

> [!note] 文本/嵌入场景（p637）
> 处理**文本数据的嵌入表示**时，要对**多元分布**建模（LLM 就是这么处理文本的）。
> 流行做法：分别取 test 与 reference 窗口的[[嵌入]] → 做**降维** → 再套用 **MMD（maximum mean discrepancy）**。
> MMD 是**核方法**，通过**计算两个窗口嵌入均值之间的距离**来度量两个分布的距离。

```python
from alibi_detect.cd import MMDDrift
cd = MMDDrift(x_ref, backend='pytorch', p_val=.05)
preds = cd.predict(x)
```

**Monitoring vs. observability**（p637）：

| 概念 | 说明 |
| --- | --- |
| **Monitoring** | **数据的收集与可视化**——例如跟踪某个指标以发现潜在问题 |
| **Observability** | 通过**审视系统的输入与输出**来洞察系统健康；一个系统被认为是**可观测**的，是指它能**产出关于内部状态的有意义数据**，这对**诊断根因**至关重要 |

**Alerts**（p637）：

最常见的两类告警触发：

1. **某个指标越过静态阈值**——如分类器 **accuracy 低于 0.8** 就告警。
2. **调整漂移检验的 p-value**——**p 值越低，越有把握认为生产分布与 reference 不同**。

> [!warning] 阈值调优与告警疲劳（p638）
> 阈值与 p 值取决于具体应用，**必须找到正确的值**——否则告警系统会被**误报淹没** → **不可信** → 你要么**反应过度**，要么**干脆不反应**。
> 常见告警渠道：**Slack、Discord、email、PagerDuty**。干系人可以是核心工程师、经理或任何关心该系统的人。
> **行动前必须先能检视并理解成因**：是哪个指标触发的、值是多少、何时发生，以及任何对你的应用有意义的信息。

> [!tip] 性能退化时的处置顺序（p639）
> 第一反应往往是重训，但**重训很贵**。正确顺序：
> 1. 先检查**数据是否有效**；
> 2. 检查 **schema 是否变更**；
> 3. 检查该数据点**是否只是孤立的离群点**；
> 4. 三者都不是 → 才**触发训练流水线**，在**新偏移的数据集**上重训以解决漂移。

### A.6 Reproducibility（p639）

**可复现性 = 相同输入必须产出相同结果**，包含两个方面：

1. **始终知道输入是什么**：训练模型时可用超参数极多，因此**必须有一种方式始终追踪"生成新资产所用到的资产"**（例如用哪个 dataset 版本与 config 训练出了这个模型）。
2. **应对 ML 过程的非确定性**：从零训练模型时**所有权重都是随机初始化的**，即使数据集与超参完全相同，**最终模型性能也可能不同**。
   → 解法：**在生成随机数之前始终设置 seed**。因为**数字世界无法真正创造随机，只有伪随机数**；给定 seed 就能保证**始终产生同一串伪随机数**。
   → 特征工程阶段同理（**用随机值填补缺失值**、**随机删除数据或标签**时）。

> [!tip] 通则（p639-640）
> **Always try to make your processes as deterministic as possible**（尽最大努力让流程确定性）；
> **如果不得不引入随机性，务必提供一个你能掌控的 seed**。

---

## 复习检查清单

> [!question] 自测题（共 20 题，覆盖第 1-11 章 + 附录）
> 1. **FTI 架构**的三条流水线分别是什么？为什么它能消除 **training-serving skew**？它与"单体批处理"和"无状态实时"两种反模式的根本区别是什么？
> 2. LLM Twin 的 MVP 规划走的是哪三步（Why → What → How）？在 "How" 这一步，为什么选择 **SFT + RAG** 而不是从零预训练？
> 3. 第 2 章的工具链里，**pyenv / Poetry / Poe the Poet** 各解决什么问题？版本号分别是多少？**ZenML 的 stack / pipeline / step / artifact / metadata** 五要素如何对应？
> 4. **ETL 数据采集流水线**覆盖哪 3 类数据、哪 4 个爬虫？`CrawlerDispatcher` 用的是什么设计模式？`BaseSeleniumCrawler` 与 `GithubCrawler` 的分工差异是什么？
> 5. **ORM 与 ODM 的区别**是什么？`NoSQLBaseDocument` 提供了哪些 CRUD 与序列化方法？为什么用 **UUID4** 做主键？
> 6. 什么是 **OVM（Object-Vector Mapping）**？`VectorBaseDocument` 的 `from_record / to_point / bulk_insert / bulk_find / search` 各做什么？9 个领域实体类是怎么由"3 状态 × 3 类别"组合出来的？
> 7. **vanilla RAG** 的三步是什么？**advanced RAG** 的 pre-retrieval / retrieval / post-retrieval 各包含哪些具体技术（至少各举 2 个）？
> 8. **batch 与 streaming 流水线**的取舍？**CDC 的三种模式**（timestamp / trigger / log-based）各自的代价是什么？
> 9. 指令数据集有哪几种主流格式（Alpaca / ShareGPT / OpenAI）与 chat template（ChatML / Llama3 / Phi-3 / Gemma）？数据量的经验数字（LIMA / Llama3 / OpenHermes）分别是多少？
> 10. 数据策管的完整链路是什么：**过滤 → 去重（exact / MinHash / semantic）→ 去污染 → 质量评估（LLM-as-a-judge / reward model / 分类器）**？各自解决什么问题？
> 11. **全量微调的显存**为什么是"每参数 16 字节"（请说出四个组成部分）？7B 模型约需多少？
> 12. [[LoRA]] 的公式 $W' = W + BA$ 中，r 与 alpha 分别控制什么？Llama3-8B 在 r=16 时可训练参数占比是多少？[[QLoRA]] 的 NF4 + 双重量化 + paged optimizers 把显存从多少降到多少、代价是什么？
> 13. **DPO 与 RLHF/PPO 的核心区别**？DPO 的损失函数为何能绕过显式 reward model？beta 的标准值与本书实际取值分别是多少？偏好数据有哪些偏差（position / length / family）？
> 14. LLM 评估的三层（通用 / 领域 / 任务）各自代表什么？预训练中、预训练后、微调后分别看哪些指标？**看到 MMLU 突然高出 10 分应该先怀疑什么**？
> 15. **Ragas** 的四个指标（faithfulness / answer relevancy / context precision / context recall）分别怎么算？**ARES** 三阶段与默认模型分别是什么？两者如何互补？
> 16. 推理优化的四大手段：**static KV cache + torch.compile**、**continuous batching**、**speculative decoding**、**PagedAttention / FlashAttention-2**，各自解决什么瓶颈、量级收益是多少？
> 17. **数据并行 / 流水线并行 / 张量并行**的切分对象各是什么？各自的致命缺点（显存复制 / 气泡 / 互联带宽要求）是什么？实际部署通常怎么组合？
> 18. **PTQ 与 QAT** 的区别？**GGUF / GPTQ / EXL2 / AWQ** 各自的定位与档位？为什么"30B 量化到 2-3 bit 可能优于 7B 全精度"？
> 19. 三种部署类型（**online real-time / asynchronous / offline batch**）的 latency-throughput-cost 权衡？**单体 vs 微服务**在 LLM 服务场景下的决定性因素是什么？**SageMaker 自动扩缩容**的两步（scalable target / scaling policy）与两个陷阱是什么？
> 20. **DevOps → MLOps → LLMOps** 各自新增了什么维度？**MLOps 六大原则**是什么？**CI 与 CT 的分工边界**在哪里？三种 drift（data / target / concept）如何区分与检测（KS / chi-squared / MMD）？

## 相关笔记

- **FTI 架构**：feature / training / inference 三条流水线，全书骨架
- **LLM Twin**：本书贯穿用例——模仿特定作者写作风格与人格的 AI 角色
- [[RAG]]：检索增强生成；ingestion / retrieval / generation 三段，advanced RAG 三阶段优化
- [[向量数据库]]：Qdrant；ANN、HNSW、PQ、LSH、随机投影
- [[嵌入]]：Word2Vec、GloVe、BERT、SentenceTransformers、CLIP；余弦距离
- **特征平台**：本书的"逻辑特征平台" = Qdrant 向量库 + ZenML artifacts
- **ETL**：Extract / Transform / Load；dispatcher + builder 模式，Selenium 爬取
- [[LoRA]]：低秩适配，$W' = W + BA$，r / alpha / target modules
- [[QLoRA]]：NF4 + 双重量化 + paged optimizers，14GB → 9.1GB
- [[DPO]]：直接偏好优化，chosen / rejected 闭式解，beta 超参
- [[RLHF]]：PPO + KL 约束，先训 reward model 再强化学习
- **MLOps**：model registry / feature store / metadata store / orchestrator；六大原则
- **LLMOps**：prompt 监控与版本化、输入输出 guardrails、人类反馈闭环
- **LLM 评估**：MMLU / HellaSwag / IFEval / MT-Bench；Ragas 与 ARES
- **推理优化**：KV cache、continuous batching、speculative decoding、量化、模型并行
- **ZenML**：编排器；stack / pipeline / step / artifact；CT 与 alerting
