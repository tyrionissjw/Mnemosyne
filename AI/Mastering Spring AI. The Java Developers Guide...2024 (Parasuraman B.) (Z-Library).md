---
title: "Mastering Spring AI: The Java Developer's Guide for Large Language Models and Generative AI"
source: "Mastering Spring AI. The Java Developers Guide...2024 (Parasuraman B.) (Z-Library).pdf"
author: "Banu Parasuraman"
tags:
  - AI
  - Spring
  - Java
  - Spring AI
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 409
status: 精读完成
rating: 重点复习
source_chars: 518902
---

# Mastering Spring AI: The Java Developer's Guide for Large Language Models and Generative AI

> [!abstract] 全书主线
> 一句话：**用 Java 开发者最熟悉的 Spring 全家桶，去写生成式 AI 应用**。
> 全书四段式推进：
> 1. **认知层**（第 1 章）—— 生成式 AI / [[LLM]] 是什么、怎么演化来的、有什么伦理与未来趋势；
> 2. **底座层**（第 2 章）—— 为什么 Spring.io（[[Spring Boot]] / **Spring Data** / **Spring WebFlux** / **Spring Security** / **Spring Cloud**）是做 GenAI 的天然骨架；
> 3. **能力层**（第 3-6 章）—— **Spring AI** 四大能力：`ChatClient` 基础调用与多模态（第 3 章）→ [[RAG]] 检索增强（第 4 章）→ 对话式 AI 与上下文记忆（第 5 章）→ [[工具调用|Function Calling]] 函数调用（第 6 章）；
> 4. **工程层**（第 7-8 章）—— 生产化：AI 治理、**LLMOps**、Prompt 治理、扩展/安全/性能；最后给 5 类企业用例。
>
> **贯穿全书的两个"隐藏主角"**：
> - **抽象（abstraction）**：Spring AI 的一切设计都是「用统一接口屏蔽模型差异」——`ChatClient`、`ChatModel`、`VectorStore`、`FunctionCallback`，换模型只改配置不改代码。
> - **上下文预算（context budget）**：LLM 有 token 上限，所以才有 RAG、才有对话历史裁剪、才有 function calling 的精简返回。**理解了 token 是稀缺资源，就理解了后面所有设计。**

> [!tip] 复习建议
> 本书是**实战型**书，代码密度极高（每个"Let's Code"小节都有完整可运行的 Spring Boot 工程）。
> 复习时按「**先背抽象层接口签名 → 再看配置项 → 最后背典型代码骨架**」的顺序，不要逐行背代码。
> 版本注意：本书对应 **Spring AI 1.0.0-M 系列**（里程碑版），`ChatClient` 的 Fluent API、`FunctionCallback` 的注册方式在正式 GA 版中有调整，复习时要以**书里的写法为准**，但要知道它属于早期 API。

---

## 目录概览（原书结构一图流）

| 章 | 标题 | 起页 | 核心产出 |
|---|---|---|---|
| 1 | Introduction to Generative AI and Large Language Models (LLMs) | p1 | 概念、演化、主流 LLM、伦理、趋势、Spring AI 定位 |
| 2 | Exploring Spring.io, Spring Components for GenAI | p35 | Spring Data / WebFlux / Security / Cloud 在 AI 场景的用法（含 4 个 Let's Code） |
| 3 | Spring AI and LLMs | p81 | Hello World、图像生成、音频转写、Prompt 模板 |
| 4 | Spring AI and RAG | p115 | Token/上下文窗口、Naive/Advanced/Modular RAG、ETL 管线、向量库 |
| 5 | Conversational AI with Spring AI | p181 | Prompting 类型、对话历史、CoT、[[ReACT]] |
| 6 | Function Calling with Spring AI | p251 | 函数调用机制与 Facilities Management 实战 |
| 7 | Productionizing Spring AI | p291 | AI 治理、LLMOps、Prompt 治理、扩展/安全/性能 |
| 8 | Use Cases | p357 | 统一对话入口、决策支持、内容生成、异常检测、文档处理、客户旅程 |
| 附录 | Appendix | p395 | 补充资料 |

---

## 第 1 章 Introduction to Generative AI and Large Language Models (LLMs)（p1）

> [!abstract] 本章主线
> 第 1 章是**纯概念章，零代码**。它回答六个问题：AI 是什么 → 从 ML 到生成式 AI 怎么走过来 → LLM 为什么是范式转移 → 主流 LLM 有哪些 → 落地在哪些场景 → 有什么伦理风险与未来趋势；最后用 1.8 节把 **Spring AI** 的**存在理由**立住。

> [!tip] 本章定位
> 如果你已经读过《图解大模型》之类的 LLM 原理书，本章可以**速读**，但 **1.4（主流 LLM 全家福）** 和 **1.8（Spring AI 的 6 条贡献）** 建议精读——这两节是后面所有章节的"选型依据"和"设计动机"。

### 1.1 Understanding the Basics of Artificial Intelligence（p2）

#### 1.1.1 Definition and Historical Perspective of AI（p2）

| 要点 | 内容 |
|---|---|
| AI 的定义 | 计算机科学的**多学科交叉领域**，目标是创造能执行**通常需要人类智能**才能完成的任务的系统与机器 |
| 任务范围 | 问题求解、决策、自然语言理解、感知（perception） |
| 起源 | "AI" 作为人类想象存在了好几个世纪（早期神话中的机械人）；但**作为学科直到 20 世纪中叶**才成形 |
| **术语诞生** | **1956 年，John McCarthy 在 Dartmouth Workshop（达特茅斯会议）上提出 "artificial intelligence"**，标志 AI 作为正式学术学科诞生 |
| **AI 冬天** | 数十年间经历了多轮**热情与失望的周期**，叫 **AI winters**——根因是**期望超过了当时技术的实际能力** |
| 今天的形态 | 智能虚拟助手、推荐系统、自动驾驶汽车等 |

> [!note] 考点：AI 定义的两个关键词
> "**multidisciplinary**（多学科）" + "**typically require human intelligence**"。
> 注意 AI 不等于"模仿人脑"——它只要求**任务表现**接近人类智能，不要求实现方式相同。

#### 1.1.2 Key Concepts in AI: Algorithms, Neural Networks, and Data Processing（p3）

三个基石概念（务必能各用一句话说清）：

| 概念 | 定义 | 在 AI 中的角色 |
|---|---|---|
| **算法（Algorithms）** | 为解决特定问题/执行特定任务而设计的**逐步指令集** | AI 系统的**构建块**，指导数据如何被处理、分析、并据此行动；决策与问题求解的核心 |
| **神经网络（Neural Networks）** | 受**人脑结构与功能启发**的计算模型；由**按层组织的互连节点（"神经元"）**构成 | 能通过**训练（training）**从数据中学习模式；是图像识别、NLP、语音识别的中心 |
| **数据处理（Data Processing）** | 数据的**采集、清洗、转换成适合 AI 模型的格式** | **数据是 AI 的血液（lifeblood）**；机器学习算法依赖大规模数据集学习并做预测/决策 |

> [!note] 原书脚注 1（很有价值，容易考）
> 原文脚注：`Algorithms are automated instructions that can vary in complexity based on their depth. Machine learning and artificial intelligence are both based on sets of algorithms, with the key difference being how they handle structured vs. unstructured data.`
> **即：ML 与 AI 都是"算法集合"，关键区别在于如何处理结构化 vs 非结构化数据。**
> 这条正是 LLM 的价值所在——LLM 擅长处理**非结构化**的文本/图像，这是传统 ML 的短板。

- **数量与质量并重**：数据的 **quality（质量）和 quantity（数量）** 都会显著影响 AI 性能。

#### 1.1.3 The Role of AI in Modern Technology and Society（p5）

六大落地领域（**建议背下来，第 8 章的用例章节会一一对应回来**）：

| # | 领域 | AI 做什么 | 典型形态 |
|---|---|---|---|
| 1 | **医疗（Healthcare）** | 更快更准的诊断、药物发现、个性化治疗方案 | ML 模型分析医学影像、检测异常、预测患者结局 |
| 2 | **金融（Finance）** | 欺诈检测、算法交易、风险评估 | AI 驱动的 chatbot / 虚拟助手提升客服 |
| 3 | **教育（Education）** | 个性化学习体验、适配学生个体需求、给教育者洞察 | 提升学习成效 |
| 4 | **自然语言处理（NLP）** | 理解与生成人类语言 | Siri / Alexa 等虚拟助手、语言翻译服务 |
| 5 | **自动驾驶（Autonomous Vehicles）** | 基于传感器数据导航并做**毫秒级决策** | 有潜力重塑交通系统 |
| 6 | **娱乐（Entertainment）** | 内容推荐系统、电子游戏设计、甚至**创作艺术与音乐** | 内容生成 |

> [!warning] 易错点：别把"AI 能做"当成"AI 已做"
> 原书在 6 个领域后立刻补了一句：AI **既带来激动人心的机会，也带来伦理挑战**，必须**在创新与负责任使用之间取得平衡**。
> 这句话是 1.6 节的引子——**讲落地场景时永远要同时考虑伦理约束**，这是本书的一贯立场（第 7 章 AI 治理会展开）。

> [!info] 建议复习原书图表：第 2 页 - 图 1-1
> 一句话概括：**AI 时间线（AI timeline）**，从早期神话/机械人想象 → 1956 达特茅斯会议 → 多次 AI 冬天 → 今天的虚拟助手/推荐系统/自动驾驶。
> 核心结论：**AI 的发展是"期望—失望—再突破"的波浪式前进，不是线性增长**；理解这一点才能理性看待当前的 GenAI 热潮。

### 1.2 The Journey from Traditional Machine Learning to Generative AI（p6）

> [!abstract] 本节主线
> **ML（三大范式）→ 深度学习（多层网络自动学特征）→ 生成式 AI（创造新内容而非判别）**。这是一条"能力递进"而非"互相替代"的路线。

#### 1.2.1 Fundamentals of Machine Learning: Supervised, Unsupervised, and Reinforcement Learning（p6）

- **ML 的定位**：AI 的**子集**，专注开发**能从数据中学习、无需显式编程即可做预测/决策**的算法；是生成式 AI 与 LLM 的**地基**。

| 范式 | 数据 | 目标 | 典型技术 / 用途 |
|---|---|---|---|
| **监督学习（Supervised）** | **有标注**数据集（正确答案已给出） | 学习**输入→输出的映射**，从而准确预测**未见数据** | 分类（classification）、回归（regression） |
| **无监督学习（Unsupervised）** | **无标注**数据 | 发现数据中的**模式、结构、分组** | **聚类（clustering）**、**降维（dimensionality reduction）**；可挖出隐藏洞察与关系 |
| **强化学习（Reinforcement）** | 无标注，靠**环境反馈** | **智能体（agent）**与环境交互，通过**奖励或惩罚**学习决策 | 机器人、游戏、自主系统 |

> [!note] 三范式速记
> 监督 = **有标准答案**；无监督 = **找结构**；强化 = **试错拿奖励**。
> 后面第 7 章讲 LLMOps 时会再遇到：[[RLHF]]（人类反馈强化学习）就是强化学习在 LLM 对齐上的应用（本书未在此处展开）。

#### 1.2.2 Transition to Deep Learning: Importance and Impact（p7）

| 要点 | 内容 |
|---|---|
| 定位 | 深度学习的**机器学习子领域**，是 AI 世界的 **game-changer** |
| 本质 | 使用**多层**神经网络，即**深度神经网络（deep neural networks）** |
| **为什么重要** | 该架构使模型能**自动从数据中学习层次化特征（hierarchical features）**，从而胜任传统 ML 算法此前难以处理的任务 |
| **核心价值** | 能从**原始数据**中提取**高层表示（high-level representations）**——这对图像识别、语音识别、NLP 尤其宝贵 |
| 代表架构 | **CNN（卷积神经网络）** → 革新**计算机视觉**；**RNN（循环神经网络）** → 革新**序列数据处理** |
| 落地例 | 自动驾驶：CNN 分析车载摄像头图像做**实时驾驶决策**；语音识别突破 → 虚拟助手能准确理解并响应语音指令 |

> [!warning] 易错点："深度学习取代了机器学习"是错的
> 深度学习是 **ML 的子集**，不是替代品。三者关系是 **AI ⊃ ML ⊃ 深度学习 ⊃（生成式模型 / LLM）**。
> 本章 1.2.1→1.2.2→1.2.3 就是一个**逐级嵌套**的写法。

#### 1.2.3 Emergence of Generative AI: Characteristics and Capabilities（p8）

| 对比项 | 传统 AI 系统 | **生成式 AI** |
|---|---|---|
| 目标 | 专注**特定任务**（判别/预测） | **创造新内容**——文本、图像或其他形式的数据 |
| 产出 | 标签、评分、分类结果 | **类人（human-like）内容** |
| 地位 | 特定任务的优化器 | **自然语言生成与创意应用的基石（cornerstone）** |

- 生成式 AI 的兴起以 **LLM 的发展为标志**；LLM 为 AI 性能**树立了新标准**。
- LLM = **基于神经网络的模型，拥有海量参数（a vast number of parameters）**，因此能理解和生成人类语言。

### 1.3 Exploring Large Language Models: A Paradigm Shift in AI（p8）

#### 1.3.1 What Are Large Language Models (LLMs)?（p8）

| 要点 | 内容 |
|---|---|
| 定义 | 一种**深度学习模型**，近年获得巨大关注 |
| 规模特征 | **体量巨大**，通常包含**数亿甚至数十亿参数** |
| 设计目标 | 专为**自然语言理解与生成**任务设计 |
| **关键定义特征** | 能**处理和生成人类语言**，并**解释和生成图像** |
| 能力清单 | 理解文本上下文、回答问题、翻译语言、总结文档、创作创意文字内容；**部分模型（如 Dall-E）还能生成图像** |
| 范式转移的体现 | 推动 chatbot、语言翻译、内容生成等领域的进展 |

> [!warning] 易错点：本书对 LLM 的定义比常见定义更宽
> 原书说 LLM "process and generate human language **and interpret and generate images**"——**把多模态图像能力也算进 LLM 的定义特征**。
> 这与其他书（如《图解大模型》，把 LLM 定义为"仅解码器生成模型"）**口径不同**，是本书作者的定义习惯。复习时以本书为准，但要意识到这是**术语口径差异**，不是事实错误。

#### 1.3.2 Understanding the Mechanism: How LLMs Process and Generate Language（p9）

**底层机制四步**（必背）：

1. **架构根基**：LLM 的机制根植于深度学习与神经网络，使用的是神经网络的一种变体 —— **Transformer 架构**。
2. **核心创新**：Transformer 引入了 **自注意力机制（self-attention mechanisms）**，使模型在**做预测时能够权衡句子中不同词的重要性**。
   - 出处论文：**"Attention Is All You Need"**，<https://arxiv.org/abs/1706.03762>
3. **训练过程**：把模型**暴露于海量文本数据**。通过这种暴露，模型学到人类语言的**统计模式、语法（grammar）、语义（semantics）和上下文**。这些知识被**编码进模型参数**，并在训练中被**微调（fine-tuned）**。
4. **生成过程**：LLM 接收**输入文本序列**，用学到的知识**预测下一个词或词序列**；该过程**迭代重复**，最终产出连贯且上下文相关的文本。

> [!note] 考点：自回归的本质
> "**预测下一个词 → 把生成的词接回输入 → 再预测下一个**"，这个迭代循环就是**自回归（autoregressive）**。
> 它直接导致两个工程后果（后文会反复用到）：
> - **延迟**：输出越长越慢（第 2 章要用 WebFlux 流式返回来缓解）；
> - **上下文占用**：**提示词 + 已生成内容共同占用同一个上下文窗口**（第 4 章 RAG 的根本动因）。

#### 1.3.3 Comparing LLMs with Traditional Machine Learning Models（p9）

| 维度 | 传统 NLP 模型 | **LLM** |
|---|---|---|
| 特征来源 | 依赖**手工特征（handcrafted features）**与**语言学规则** | **无需大量特征工程**即可捕捉复杂语言模式 |
| 人力成本 | 特征工程需要**大量人工**，对不同语言/领域**适应性差** | 在**海量文本语料上预训练**，能跨语言、跨领域**泛化** |
| 上下文与生成 | 可能**难以理解上下文、难以生成连贯文本** | 能生成**类人流畅度**的语言 |
| 任务适配 | 通常一个任务一套模型 | **高度通用（versatile）**，可用**相对少量数据**微调到特定任务 |

> [!info] 建议复习原书图表：第 10 页 - 图 1-2
> 一句话概括：**传统机器学习 vs LLM** 的对比图。
> 核心结论：**传统 ML 的瓶颈在"人工特征工程 + 领域不可迁移"，LLM 用"大规模预训练 + 少量数据微调"同时解决了这两个瓶颈**——这就是"范式转移"的实质。

- **可扩展性（Extending LLMs）**：LLM 可以被轻松扩展以执行多种任务——调整其处理**新数据类型**、**与其他系统集成**、或通过**额外训练或定制**增强能力。这种灵活性使 LLM 成为 AI 驱动解决方案中的**强大工具**。

### 1.4 Overview of Prominent LLMs: GPT, BERT, and Beyond（p11）

> [!tip] 本节定位
> 本书点名的 **8 个主流 LLM**。复习目标是**看到名字能立刻说出"谁家的 / 架构取向是什么 / 主打什么能力"**。这是第 3 章选模型（OpenAI / Azure OpenAI）和第 8 章选型的依据。

| # | 模型 | 厂商 | 关键特征 | 主打能力 | 影响 |
|---|---|---|---|---|---|
| 1 | **GPT 系列**（GPT-1 → GPT-3 → GPT-4） | OpenAI | Generative Pretrained Transformer；**GPT-4 于 2023 年发布**；**参数量未公开**，但已知**显著大于 GPT-3** | 在**多样化互联网文本**上预训练；擅长文本生成、对话、翻译、问答，**无需为每个任务单独微调** | 广泛用于内容创作、编码辅助、客户支持 |
| 2 | [[BERT]] | Google | Bidirectional Encoder Representations from Transformers；**双向**——同时从词的**左右两侧**理解上下文，区别于此前单向处理的模型 | 问答、语言推断（language inference）、命名实体识别 | 已集成进 **Google Search**，提升搜索引擎对用户查询细微差别与上下文的理解 |
| 3 | **T5** | Google | Text-to-Text Transfer Transformer；把**所有 NLP 问题统一成 text-to-text 格式**（输入和输出永远是文本串） | 翻译、摘要、问答、分类 | **统一格式简化了 NLP 流水线**，使模型应用更通用 |
| 4 | **ERNIE** | Baidu | Enhanced Representation through Knowledge Integration；在预训练中**融入世界知识与语言上下文** | 语义理解任务：情感分析、NER、问答 | 引入**外部知识**，在需要深层语言与世界知识的任务上表现更好 |
| 5 | **XLNet** | Google / CMU | 用**基于排列（permutation-based）的训练策略**，在多个基准上**超过 BERT** | 复杂句结构理解；文本分类、问答、文本蕴含（textual entailment）创下新纪录 | 推动 LLM 研究边界 |
| 6 | **LLaMA** | Meta | 主打**效率与适应性**：**用更少的参数**完成广泛的语言理解与生成任务 | 文本生成、翻译、复杂推理；**小模型变体**可在**算力受限环境**部署且保持高性能 | 让先进 NLP 模型能部署到**算力更低的设备**上 |
| 7 | **Mistral AI** | Mistral | 目标是**民主化**（democratizing access）强大语言模型的访问；可扩展、适配广泛任务，**无需通常所需的庞大资源** | 通用语言理解与生成：摘要、翻译、复杂推理、内容创作 | 让先进 NLP 能力触达更广的开发者与行业用户 |
| 8 | **IBM Granite** | IBM | 属于 IBM 把 AI 更深集成进**企业解决方案**的整体计划；强调**健壮、可扩展**，面向**大型企业应用**，框架**强调安全与符合行业标准** | 企业级任务：语言翻译、内容生成、复杂数据分析 | 提升企业在**决策、客户交互、复杂任务自动化**上的能力 |

> [!note] 考点：BERT vs GPT 的架构取向（面试高频）
> - **BERT = 编码器-only，双向**，目标是**理解**（表示），做分类/问答/NER；
> - **GPT = 解码器-only，单向自回归**，目标是**生成**。
> 本书没有明说"encoder-only / decoder-only"这两个词，但"**bidirectional ... from both directions**"与"**pretrained ... text generation**"的描述已经是这个意思。

> [!warning] 易错点：GPT-4 参数量
> 原书明确写：**"the exact number of parameters for GPT-4 has not been disclosed"**（未公开），只说"**substantially larger than GPT-3**"。
> **不要在网上抄一个 GPT-4 参数量说成是本书内容**——本书没有给数字。

> [!info] 建议复习原书图表：第 17 页 - 图 1-3
> 一句话概括：**2024 年的主流 LLM 全景图**（Prominent LLMs as of 2024，原书标注"at the time of this publication"）。
> 核心结论：**LLM 生态已经是"闭源巨头（OpenAI/Google/IBM/Baidu）+ 开源力量（Meta LLaMA、Mistral）"双轨并行**，选型时要在性能、成本、合规性之间权衡。

> [!info] 建议复习原书图表：第 18 页 - 图 1-4
> 一句话概括：**LLM 发布时间线图**（来源：<https://arxiv.org/pdf/2307.06435.pdf>）。
> 图例规则（**必背**）：**浅蓝矩形 = 预训练（pretrained）模型；深色矩形 = 指令微调（instruction-tuned）模型；图上半部分 = 开源；图下半部分 = 闭源**。
> 核心结论：**两个明确趋势 —— ① 向指令微调模型倾斜；② 向开源模型倾斜**。这解释了为什么本书以 Spring AI 这种"可换模型"的抽象层为核心价值。

### 1.5 Real-World Applications and Impact of LLMs（p18）

**10 大应用 + 用例 + 影响**（表格化记忆，第 8 章会回来深挖）：

| # | 场景 | 用例（Use Case） | 影响（Impact） |
|---|---|---|---|
| 1 | **内容创作与新闻** | 为博客、新闻摘要、报告**自动生成文章与内容**；LLM 产出草稿，编辑再润色以确保准确性与符合编辑标准 | 提高内容生产速度，满足对新鲜内容的增长需求，为记者提供初稿或研究摘要 |
| 2 | **客户支持与虚拟助手** | 驱动 chatbot 与虚拟助手，在各平台提供**即时客户支持**；理解并回应咨询、提供推荐、**自动化常规任务** | **7×24 支持**、减少等待时间、降低人工客服团队工作量 |
| 3 | **教育与学习** | **个性化学习体验与辅导**；生成定制教学内容、辅助作业、用简化方式解释复杂概念 | 支持**规模化个性教育**，满足多样学习需求，提供课外额外资源 |
| 4 | **编程与代码生成** | 通过 **GitHub Copilot** 等平台自动化编码任务、生成代码清单；开发者描述所需功能，LLM 生成各种语言的代码 | 提升开发者生产力、加速软件开发流程、帮助初学者更高效学编程 |
| 5 | **语言翻译与本地化** | 自然语言的**高质量、上下文感知**翻译，助力全球受众的沟通与内容本地化 | 打破语言壁垒，扩大企业受众，促进跨文化沟通 |
| 6 | **法律与合规文档** | **生成与审阅**法律文档、合同、合规报告；LLM 起草初版，法律专业人士再审阅定稿 | 简化法律文档流程，降低时间与成本，帮助非专业人士理解复杂法律语言 |
| 7 | **医疗信息管理** | **总结病历与文献**，支持医疗专业人员的决策；分析海量医学文本提供简明摘要或回答具体问题 | 辅助临床决策、通过总结最新研究支持科研、快速获取相关信息提升患者照护 |
| 8 | **创意写作与娱乐** | 生成故事、剧本、游戏对话等创意内容 | 激发创意、为娱乐业提供新内容创意、提供吸引受众的新方式 |
| 9 | **电商与营销** | 生成商品描述、营销文案、在电商平台上**个性化客户互动** | 提升在线购物体验、通过个性化内容提高参与度、简化营销物料制作 |
| 10 | **无障碍与辅助技术** | 为残障人士开发工具，如为听障者生成**实时字幕**、为视障者**朗读文本** | 提升信息与服务的可及性，支持残障人士独立生活，促进包容性 |

> [!note] 记忆锚点：10 个场景的分组
> **内容类**（1 新闻、8 创意写作、9 营销）· **交互类**（2 客服、3 教育、10 无障碍）· **专业类**（4 编程、5 翻译、6 法律、7 医疗）。
> 第 8 章的 8.3 决策支持 / 8.4 内容生成与个性化 / 8.5 异常检测 / 8.6 智能文档处理 / 8.7 客户旅程优化，正好是这些场景的**企业级版本**。

### 1.6 Ethical Considerations and Challenges in the Use of LLMs（p22）

#### 1.6.1 九大通用伦理议题（p22）

| # | 议题 | 问题（Issue） | 挑战（Challenge，即应对方向） |
|---|---|---|---|
| 1 | **偏见与公平（Bias and Fairness）** | LLM 会**继承并放大**训练数据中存在的偏见，导致输出可能对特定群体**歧视或偏见** | 需要在**模型训练、数据选择、输出监控**三方面持续投入 |
| 2 | **隐私与数据安全** | 在海量数据集上训练的模型可能**无意中记忆并复现敏感信息**，危及个人隐私 | 实施**健壮的数据处理实践**，开发**防止个人信息泄露**的技术 |
| 3 | **虚假信息与操纵** | LLM 生成** convincing 文本**的能力可被利用来制造虚假信息、假新闻或操纵公众舆论 | 制定并执行**内容生成的伦理准则**，建立**识别与标注 AI 生成内容**的机制 |
| 4 | **知识产权** | LLM 生成的内容可能**侵犯已有版权或知识产权**，引发原创性与归属问题 | 建立明确的**法律框架与伦理准则** |
| 5 | **透明度与问责** | LLM 的**复杂性**使决策过程难以理解，带来透明度与问责难题 | 开发**可解释性标准与方法**，确保人类能理解与审查其运作 |
| 6 | **就业与经济影响** | LLM 驱动的自动化可能**扰乱就业市场**，尤其是依赖语言任务的领域 | 制定支持**劳动力转型、再培训与教育**的政策 |
| 7 | **依赖与技能退化（De-skilling）** | 过度依赖 LLM 完成写作、决策、学习，会导致用户**批判性思维与创造力的技能退化** | 鼓励**平衡使用**、强调**人工监督**、在 AI 工具之外**培养技能** |
| 8 | **可及性与包容性** | LLM 的收益可能**不被所有人平等享有**，加剧数字鸿沟与不平等 | 有针对性的努力，把**代表性不足的社群**纳入开发与部署 |
| 9 | **环境影响** | 训练与运行 LLM 所需的**大量算力**带来环境影响，增加碳排放 | 提升 AI 研究/部署的**能效**、使用**可持续能源** |

#### 1.6.2 分行业的伦理挑战（p25）

原书针对 5 个行业 + 跨行业，逐一给出该行业的**高优先级议题**：

| 行业 | 高优先级伦理议题与具体表现 |
|---|---|
| **医疗（Healthcare）** | ① 偏见与公平：训练数据偏见 → **不同人群的医疗结果不平等**；② 隐私与数据安全：处理敏感健康记录需强隐私保护以符合 **HIPAA**；③ 虚假信息与操纵：**医学信息的准确性至关重要**，错误信息可造成严重健康后果 |
| **零售（Retail）** | ① 偏见与公平：推荐算法可能以**歧视性方式**推荐商品，影响销售多样性与公平；② 隐私：客户数据（购物习惯、个人偏好）必须保护以防滥用；③ 透明度：零售商必须**透明披露 AI 在营销与客户交互中的使用**以维持信任 |
| **法律（Law）** | ① 知识产权：LLM 可能生成**侵犯受版权保护的法律论证/陈述**的文档；② 透明度与问责：LLM 给出的推理必须**能被律师解释**，以确保符合法律标准；③ 虚假信息：**法律建议的准确性至关重要**，错误可导致司法失误或不公裁决 |
| **汽车（Automotive）** | ① 就业影响：客户支持、手工文档等任务的自动化可能**造成岗位流失**；② 依赖与技能退化：过度依赖自动化系统会导致**工程与设计领域技能下降、工艺失传**；③ 环境影响：需考虑用于设计更高效车辆的 LLM 的**碳足迹** |
| **石油与天然气（Oil and Gas）** | ① 环境影响：LLM 的**能源密集**特性与该行业**减排**需求相冲突；② 透明度与问责：受 LLM 影响的决策过程必须清晰，**尤其是影响环境政策时**；③ 偏见与公平：确保 AI 驱动的资源配置决策**不偏向特定地区或群体** |
| **跨行业（Cross-Industry）** | ① 知识产权：所有行业都可能出现**违反知识产权法**的输出，需明确指引；② 可及性与包容性：确保 LLM 收益在不同地区与社会经济群体间可及，避免**扩大数字鸿沟**；③ 隐私与数据安全：每个行业都需建立**严格的数据治理框架**防泄露并维持用户信任 |

> [!note] 关键结论
> 应对这些伦理考量**必须为每个行业量身定制（a tailored approach for each industry）**，确保在部署 LLM 提升价值的同时**不损害伦理标准与社会规范**。
> 这需要**技术专家、伦理学家、行业专家、政策制定者**四方协作来制定与执行行业特定准则。
> ——这一条直接对应第 7 章 **7.2 AI Governance** 的"监管主题"与"企业行动计划"。

> [!question] 自测
> 为什么"医疗"行业最怕的是**偏见与隐私**，而"石油天然气"最怕的是**环境影响**？
> → 因为医疗的**错误代价是人命 + 强监管（HIPAA）**；油气行业本身是排放大户，LLM 的高能耗与其**减排目标直接冲突**。记住：**伦理优先级由行业的"错误代价"决定**。

### 1.7 Future Trends and Potential Developments in LLM Technology（p28）

**11 个趋势**（原书编号 1-11，注意第 11 条是附加的 SLM）：

| # | 趋势 | 要点 |
|---|---|---|
| 1 | **提升模型效率与环境可持续性** | 未来 LLM 更**节能**；手段是**剪枝（pruning）、量化（quantization）**以及更高效的算法 |
| 2 | **多模态内容的理解与生成** | 多模态 LLM 不只理解文本，还能理解与生成**图像、音频、视频**；实现跨媒体的复杂应用 |
| 3 | **更聚焦偏见缓解与伦理 AI** | 更**多样化与包容的数据采集**、**伦理 AI 训练实践**、在模型评估中**纳入公平性指标（fairness metrics）** |
| 4 | **增强个性化与上下文理解** | 根据用户**偏好、历史、情境上下文**定制回复与内容生成；对教育、客服、个性化推荐至关重要 |
| 5 | **AI 安全与鲁棒性进步** | 提升**模型可解释性**、防止**恶意使用**、确保 LLM **遵循伦理准则** |
| 6 | **扩展低资源语言支持** | 不只主流大语言，还包括**土著与少数族群语言**，有助于**保护文化遗产**并提升全球可及性 |
| 7 | **与 IoT 和边缘计算集成** | LLM 与 IoT 设备、边缘计算基础设施结合，实现**更智能、上下文感知**的应用；智能家居、健康监测、自动驾驶可在**边缘**获得实时 NLP 能力 |
| 8 | **领域专用 LLM 的进展** | 面向**法律、医学、工程**等专业领域的专用 LLM，利用**领域知识**提升决策与生产力 |
| 9 | **交互式与对话式 AI 改进** | 更自然、动态、上下文丰富的对话；更好的**记忆（memory）**、对**细微差别（nuance）**的理解、以及**长时间跨度**的复杂交互管理 |
| 10 | **监管与伦理框架的发展** | 更全面的监管与伦理框架，目标是确保**负责任使用**、保护**用户权利**、应对**隐私、安全、就业影响** |
| 11 | **小语言模型（SLM）** | **SLM 用更少参数**（常为**数百万甚至更少**）实现高效；比之**数十亿参数**的 LLM，SLM 更适合**资源受限环境**（边缘设备、移动平台），是**可扩展且可持续**的替代方案，在**能力与效率之间取得平衡** |

> [!note] 考点：SLM 与 LLM 的对比（本书明确给出）
> - LLM：**数十亿（billions）参数**，需要**大量算力**；
> - SLM：**数百万甚至更少（millions or even fewer）参数**，更适合**边缘设备与移动平台**，仍能为**特定任务**提供有效性能。
> 这条是**边缘 AI 选型的直接依据**，也解释了为什么第 8 章会讲"在设备上部署"。

> [!warning] 易错点：趋势 1 和趋势 11 容易记混
> **趋势 1 = 让大模型变省**（剪枝/量化）；**趋势 11 = 直接做小模型**（SLM）。两条是**并行路线**，不是同一件事。

### 1.8 How Can Spring AI Contribute（p32）

> [!abstract] 本节是全书的"立项说明书"
> Spring AI 的核心立场：**AI 不该是 Python 生态的专属**。它的目标是把 AI 能力带出 Python，交给 Java / Spring 开发者。

**Spring AI 的 6 条贡献**（必背，这是全书的纲领）：

| # | 贡献 | 具体内容 |
|---|---|---|
| 1 | **简化 AI 应用开发（Streamlining AI Application Development）** | 提供**抽象（abstractions）**来简化 AI 功能的集成；让**各种编程语言**的开发者都能利用 AI 技术，**无需深入 AI 实现本身的复杂性** |
| 2 | **促进跨语言 AI 开发（Promoting Cross-Language AI Development）** | **从 Python 项目汲取灵感，但不是直接移植（drawing inspiration from Python projects while not being a direct port）**；让**非 Python** 开发者也能做生成式 AI 应用，促进更多样化的开发生态 |
| 3 | **通过抽象增强灵活性** | 引入核心抽象，如 **`ChatClient` 接口**及其 **OpenAI 与 Azure OpenAI 实现**，使开发者**只需极少代码改动即可替换组件**；这种灵活性对**适应不断演进的 AI 技术**、高效集成各种 AI 服务至关重要 |
| 4 | **覆盖常见用例** | 专注提供**更高层功能**来覆盖常见用例，如 **"Q&A over your documentation"（基于你的文档问答）** 或 **"Chat with your documentation"（与你的文档对话）**；让应用交互**更直观、信息更丰富** |
| 5 | **与 Spring 生态集成** | 与 **Spring Integration、[[Spring Batch]]、Spring Data** 等 Spring 生态项目集成，以处理**更复杂用例**；确保应用在引入 AI 能力的同时**复用 Spring 生态健壮、可扩展的基础设施** |
| 6 | **简化搭建与探索** | 提供 **Spring Boot starters** 与**一系列示例应用**，便于**快速搭建与探索** AI 特性；**降低 AI 新手的入门门槛**，鼓励实验与创新 |

> [!note] 最核心的一句话
> **`ChatClient` 接口 + OpenAI / Azure OpenAI 两种实现 = 换模型只改配置。**
> 这就是 Spring AI 的立身之本，也是第 3 章 Hello World 要演示的第一件事。
> 注意原书措辞：Spring AI **借鉴** Python 项目（暗指 LangChain / LlamaIndex），但**不是直接移植**——它有 Spring 自己的抽象哲学（依赖注入、自动配置、starter）。

> [!warning] 易错点：别把 Spring AI 理解成"模型"
> **Spring AI 不提供模型，也不训练模型**。它是**编排层 / 抽象层**，底下接的是 OpenAI、Azure OpenAI、Ollama 等真实模型。
> 本书 1.8 全节讲的都是"抽象、集成、starter"——**没有一处说 Spring AI 自己有模型**。

### 1.9 Conclusion（p34）

- 本章回顾：AI 基础 → 从传统 ML 到生成式 AI 的转变 → LLM 的机制 → GPT-4 与 BERT 等主流模型的影响 → 真实应用、伦理考量、未来趋势 → 以及 Spring AI 能做何贡献。
- 下一章预告：**深入 Spring 工具生态**，看它们如何为 AI 做贡献。

> [!question] 第 1 章自测
> 1. AI 这个术语是**谁在哪一年**的什么会议上提出的？（→ John McCarthy，1956 年，Dartmouth Workshop）
> 2. AI ⊃ ML ⊃ 深度学习的**包含关系**能否画出来？
> 3. Transformer 的核心创新是什么？论文名叫什么？（→ 自注意力机制；"Attention Is All You Need"）
> 4. BERT 与 GPT 的**架构取向**差异是什么？（→ 双向编码器 vs 单向自回归解码器）
> 5. 本书点名的 **8 个主流 LLM** 能否列出？
> 6. 图 1-4 中**浅蓝 / 深色 / 上半 / 下半**分别代表什么？（→ 预训练 / 指令微调 / 开源 / 闭源）
> 7. 九大伦理议题中，哪一条是"**用户自己的技能退化**"？（→ 依赖与 De-skilling）
> 8. 趋势里 **SLM** 的参数量级是多少？相比 LLM 的优势是什么？
> 9. Spring AI 的**立身之本**（第 3 条贡献）具体是什么接口与实现？
> 10. Spring AI **是不是** Python 项目的直接移植？（→ 不是）

---

## 第 2 章 Exploring Spring.io, Spring Components for GenAI: The Developer's Backbone（p35）

> [!abstract] 本章主线
> 第 2 章回答一个问题：**在 Spring AI 出现之前，Java 开发者怎么用 Spring 手写 GenAI 应用？**
> 答案是：**全部靠手写 `RestTemplate` / `WebClient` 直接调 OpenAI 的 HTTP API**——没有抽象、没有 starter、没有 `ChatClient`。
> 本章的四个"Let's Code"（Spring Data / WebFlux / Security / Cloud）就是**四套完整的手写样板**。
> 理解了这一章的"笨重"，才能体会第 3 章 Spring AI 的价值：**它把本章所有样板代码收敛成 `ChatClient` 一行调用。**

> [!warning] 重要提醒：本章所有代码都是"前 Spring AI"时代写法
> 本章**没有使用 Spring AI**，全部是 `RestTemplate` / `WebClient` 裸调 OpenAI HTTP 接口。
> 复习时**不要**把这些当成 Spring AI 的推荐写法；它们是"对照组"。

### 2.1 Introduction to Spring.io（p36）

Spring.io 对生成式 AI 的 7 项贡献（**每项都对应后面的一个小节**）：

| # | 贡献 | 说明 |
|---|---|---|
| 1 | **促进模型服务化（Facilitating Model Serving）** | [[Spring Boot]] 可快速创建**独立的、生产级**应用来**服务 AI 模型**；这对需要**实时或近实时响应**的 GenAI 应用至关重要。例：Spring Boot 应用充当**文本生成模型**，高效处理请求与响应 |
| 2 | **可扩展性（Scalability）** | GPT、图像生成模型需要**大量算力**；**Spring Cloud** 帮助跨多服务器/多服务管理这些应用，使其**能按需求横向扩展（scale out）**。这对处理 GenAI 应用的**可变负载**至关重要 |
| 3 | **与数据存储集成（Integration with Data Stores）** | GenAI 模型训练需要大数据集，也会**生成大量数据**；**Spring Data** 提供**一致、易用的 API** 访问从**关系型数据库到 NoSQL** 的各类存储 |
| 4 | **模块化 AI 系统的微服务** | Spring 对微服务架构的支持，让开发者把 GenAI 系统建成**一组小型、可独立部署的服务**。该模块化方式对复杂 AI 系统尤其有利：**数据处理、模型训练、模型服务**各组件可**独立扩展与更新** |
| 5 | **响应式编程支持（Reactive Programming Support）** | GenAI 应用常需处理**大量并发请求与流式数据**；**Spring WebFlux** 提供响应式编程模型，构建**非阻塞、异步**应用，提升性能与资源利用率 |
| 6 | **安全（Security）** | **Spring Security** 保护敏感数据，确保**只有授权用户能访问特定 AI 能力**；对生成或处理**敏感/专有信息**的应用尤其重要 |
| 7 | **健壮的部署选项（Robust Deployment Options）** | Spring Boot 应用可**容器化**并部署到各种平台，包括提供 GenAI 所需算力的**云环境**；组织可选择**最具成本效益与效率**的环境 |

附加第 8 点（第 38 页）：**社区与资源**——Spring 社区庞大活跃，提供大量文档、教程与支持。

> [!note] 考点：本章的"7+1"结构
> 前 7 点按**能力维度**展开，分别对应 2.2（数据）→ 2.3（响应式）→ 2.4（安全）→ 2.5（微服务）；第 8 点"社区"是软实力。
> **Spring Boot = 服务化 + 部署**，**Spring Data = 数据**，**WebFlux = 流**，**Security = 安全**，**Cloud = 扩展**。这个映射要能默出来。

### 2.2 Data Management for AI with Spring Data（p38）

**Spring Data 支撑 GenAI 数据管理的 8 个方面**：

| # | 方面 | 要点 |
|---|---|---|
| 1 | **统一数据访问 API** | 统一 API 访问 **SQL 数据库、NoSQL 数据库、map-reduce 框架、云数据服务**；该抽象层让开发者用**一致的编程模型**操作不同数据源，对需要**从多元来源聚合数据**做训练与运行的 GenAI 应用尤其有用 |
| 2 | **Repository 抽象** | 简化 **CRUD** 操作；通过**定义 repository 接口**，Spring Data 在**运行时自动提供实现**，减少样板代码、加速开发 |
| 3 | **自定义查询方法** | 支持用**方法名或注解**定义复杂查询；GenAI 应用需要执行复杂查询来**挑选训练数据、过滤生成内容、管理元数据** |
| 4 | **数据存储专属扩展** | **Spring Data JPA**（关系型）、**Spring Data MongoDB**（文档型）、**Spring Data Redis**（键值型）；每个扩展提供针对该存储的**额外特性与优化** |
| 5 | **事务管理** | 支持**声明式事务管理**，简化跨多数据源的事务管理；对涉及**多步数据操作与存储**的复杂 GenAI 应用至关重要（保证数据完整性与一致性） |
| 6 | **流处理（Stream Processing）** | 与流处理库和平台集成，实现**实时数据处理与分析**；可用于**动态调整模型参数**、**过滤用于训练的输入流**、**处理模型生成的数据** |
| 7 | **数据迁移与版本管理** | 支持数据迁移与 **schema 版本管理**；模型演进需要变更数据结构时可集成 **Flyway 或 Liquibase** 无缝管理数据库迁移 |
| 8 | **可扩展性与性能** | 支持**缓存（caching）、批处理（batch processing）、异步查询（asynchronous queries）**；高效的数据访问与管理对**训练与运行** GenAI 模型（大数据集 + 高并发请求）至关重要 |

#### 2.2.1 Let's Code（p41）

**场景**：构建一个**生成并存储自定义新闻文章**的系统。用户输入 seedText → 调 LLM 生成文章 → 存入 DB。
**技术栈**：Spring Boot + Spring Data JPA + **H2 内存数据库**；LLM 用 **GPT-3.5**。

**前置条件（Prerequisites）**：
- **OpenAI API Key**：<https://platform.openai.com/docs/quickstart>
- **一个 Spring 用的 IDE**

**Step 1：项目依赖**（Listing 2-1，`pom.xml`）

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

**Step 2：配置属性**（Listing 2-2，`application.properties`）

```properties
# application.properties
chatgpt.api.url=https://api.example.com/generate
chatgpt.api.key=your_api_key_here
```

**Step 3：实体类**（Listing 2-3，`Article.java`）

```java
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
@Entity
public class Article {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;
    private String title;
    private String content;
    // Constructors, getters and setters
    public Article() {}
    public Article(String title, String content) {
        this.title = title;
        this.content = content;
    }
    // standard getters and setters
}
```

> [!warning] 易错点：`javax.persistence` 还是 `jakarta.persistence`？
> 本书用的是 **`javax.persistence.*`**，对应 **Spring Boot 2.x**。
> **Spring Boot 3.x 起已全面迁移到 `jakarta.persistence.*`**。如果在 Boot 3 上抄这段代码会**编译失败**。

**Step 4：Repository 接口**（Listing 2-4，`ArticleRepository.java`）

```java
import org.springframework.data.jpa.repository.JpaRepository;
public interface ArticleRepository extends JpaRepository<Article, Long> {
    // Custom query methods can be defined here if needed
}
```

**Step 5：`RestTemplate` Bean**（Listing 2-5，`AppConfig.java`）

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

**Step 6：ChatGPT 服务**（Listing 2-6，`ChatGptSerice.java`）

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;
@Service
public class ChatGptService {
    @Autowired
    private RestTemplate restTemplate;
    @Value("${chatgpt.api.url}")
    private String apiUrl;
    @Value("${chatgpt.api.key}")
    private String apiKey;
    public String generateText(String prompt) {
        HttpHeaders headers = new HttpHeaders();
        headers.set("Authorization", "Bearer " + apiKey);
        HttpEntity<String> entity = new HttpEntity<>(prompt, headers);
        ResponseEntity<String> response = restTemplate.
exchange(apiUrl, HttpMethod.POST, entity, String.class);
        return response.getBody();
    }
}
```

> [!warning] 原文笔误（照抄原样，不要照着写）
> Listing 2-6 的文件名原文写作 **`ChatGptSerice.java`** —— **少了字母 `v`**（应为 `ChatGptService.java`），而类名是 `ChatGptService`。**原文存在文件名与类名不一致**，复习时不要被误导。

**Step 7：业务服务层**（Listing 2-7，`ArticleService.java`）

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.List;
@Service
public class ArticleService {
    @Autowired
    private ArticleRepository articleRepository;
    @Autowired
    private ChatGptService chatGptService;
    public Article generateAndSaveArticle(String seedText) {
        String generatedContent = chatGptService.generateText(seedText);
        String generatedTitle = "Generated Title: " + seedText.
substring(0, Math.min(10, seedText.length())) + "...";
        Article article = new Article(generatedTitle, generatedContent);
        return articleRepository.save(article);
    }
    public List<Article> getAllArticles() {
        return articleRepository.findAll();
    }
}
```

> [!note] 关键实现细节
> 标题是**用 Java 代码拼出来的**，不是 LLM 生成的：取 `seedText` 的**前 10 个字符**（`Math.min(10, seedText.length())` 防越界）+ 前缀 `"Generated Title: "` + 后缀 `"..."`。
> 只有 `content` 来自 LLM。**这是一个"LLM 只负责内容、周边逻辑仍由 Java 兜底"的典型范式。**

**Step 8：REST Controller**（Listing 2-8，`ArticleController.java`）

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import java.util.List;
@RestController
public class ArticleController {
    @Autowired
    private ArticleService articleService;
    @PostMapping("/articles")
    public Article generateArticle(@RequestParam String seedText) {
        return articleService.generateAndSaveArticle(seedText);
    }
    @GetMapping("/articles")
    public List<Article> getAllArticles() {
        return articleService.getAllArticles();
    }
}
```

**Step 9：执行与测试**（三步）

1. **POST 注入数据**（图 2-1）
2. **查数据库确认入库**（图 2-2）—— **H2 Console 地址：`localhost:8080/h2`**
3. **GET 取回生成内容**（图 2-3）

> [!info] 建议复习原书图表：第 47/48/49 页 - 图 2-1 / 2-2 / 2-3
> 一句话概括：Postman **POST `/articles?seedText=...`** → H2 Console 看到落库记录 → Postman **GET `/articles`** 取回内容。
> 核心结论：**GenAI 应用的"生成"只是链路中的一环，真正可用的系统是"LLM 生成 + 关系库持久化 + REST 暴露"三件套**——这也是第 4 章 RAG 里"生成结果要入库"的雏形。

### 2.3 Reactive Programming with Spring WebFlux for AI Streams（p49）

> [!tip] 本节定位
> 这是全章**最有价值**的一节：解释为什么 GenAI 必须上响应式。
> 三个理由：**① 大量并发请求；② 流式数据；③ LLM 推理慢，阻塞线程会耗尽容器线程池。**

**4 个核心概念 + 7 个实施步骤**：

| 序号 | 概念 / 步骤 | 要点 |
|---|---|---|
| 1 | **理解响应式编程** | 面向**数据流与变化传播**的编程范式；可创建**非阻塞、异步**应用，高效处理大量并发数据流 |
| 2 | **Spring WebFlux** | **Spring Framework 5** 中的响应式 Web 框架；支持**背压（backpressure）**——一种**控制处理多少数据以防止压垮消费者**的机制 |
| 3 | **处理 AI 流** | GenAI 语境下的"流"有两类：**喂给模型的输入数据流**、**模型生成的输出流**。因数据量可能巨大且需**实时处理**，高效处理这些流至关重要 |
| 4-1 | 定义响应式流 | 用 **Project Reactor**（WebFlux 使用的响应式库）的 **`Flux`** 或 **`Mono`** 类型。例：`Flux<Data>` 表示喂给 AI 模型的输入数据流 |
| 4-2 | 非阻塞数据操作 | 确保数据流上的**所有操作都是非阻塞**的：包括**取数、转换、发送给 GenAI 模型** |
| 4-3 | **背压管理** | 利用 WebFlux 的背压管理控制数据流，**防止消费者（如 GenAI 模型）被一次性涌入的数据压垮** |
| 4-4 | 与 AI 模型集成 | 把响应式流与 GenAI 模型对接：发送数据给模型做生成任务，并**响应式地处理模型输出** |
| 4-5 | 异步与事件驱动 | 让应用**异步、事件驱动**，不阻塞主线程；对**延迟敏感的实时 AI 应用**尤其重要 |
| 4-6 | 错误处理 | 在响应式流中实现错误处理，应对数据处理或与 GenAI 模型交互中出现的问题 |
| 4-7 | 安全 | 使用 **Spring Security 的响应式支持**（可与 WebFlux 集成） |

#### 2.3.1 Let's Code（p52）

**目标**：用 Spring WebFlux + ChatGPT API 构建**响应式、非阻塞**的 AI 服务。

**四步总体流程**：
1. 用 Spring Boot + WebFlux 依赖搭项目；
2. 集成 OpenAI ChatGPT API（发 HTTP 请求、处理响应）；
3. 用 WebFlux 的响应式流**实时处理数据**（可用于**向 ChatGPT API 流式和从其流出**数据）；
4. 安全与配置——**尤其是 OpenAI API key 的处理**。

**前置条件**：OpenAI API Key + Spring IDE。

**Step 1：加 WebFlux 依赖**（Listing 2-9）

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

**Step 2：用 WebClient 写服务**（Listing 2-10，`ChatGptService.java`）

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;
import java.util.Map;
@Service
public class ChatGptService {
    private final WebClient webClient;
    public ChatGptService(WebClient.Builder webClientBuilder,
                          @Value("${chatgpt.api.url}") String chatGptApiUrl,
                          @Value("${chatgpt.api.key}") String apiKey) {
        this.webClient = webClientBuilder.baseUrl(chatGptApiUrl)
                .defaultHeader("Authorization", "Bearer " + apiKey)
                .build();
    }
    // Enrich a single data item
    public Flux<String> enrichData(Flux<String> dataStream) {
        return dataStream.flatMap(this::enrichSingleItem);
    }
    public Mono<String> enrichSingleItem(String data) {
        String prompt = "Provide a summary and sentiment analysis for the following text: \"" + data + "\"";
        return this.webClient.post()
                .bodyValue(Map.of("model", "gpt-3.5-turbo-instruct", "prompt", prompt, "temperature",
0.5, "max_tokens", 100))
                .retrieve()
                .bodyToMono(String.class)
                .map(response -> "Original: " + data + " | Enrichment: " + response);
    }
}
```

> [!note] 考点：这段代码里的关键参数（原样记忆）
> - 模型：**`gpt-3.5-turbo-instruct`**
> - **`temperature` = 0.5**
> - **`max_tokens` = 100**
> - 请求体用 `Map.of(...)` 构造，靠 `WebClient` 自动序列化成 JSON
> - `Flux<String> enrichData(Flux<String>)` 用 **`flatMap`** 把"流中的每个元素"映射到"一次异步调用"，**并发度由 `flatMap` 决定**（默认 256）——这是背压与并发控制的关键点。

**Step 3：Controller 接收流**（Listing 2-11，`ChatGptController.java`）

```java
import org.springframework.web.bind.annotation.*;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;
@RestController
public class ChatGptController {
    private final ChatGptService chatGptService;
    public ChatGptController(ChatGptService chatGptService) {
        this.chatGptService = chatGptService;
    }
    @PostMapping("/enrich-data")
    public Flux<String> enrichData(@RequestBody Flux<String> dataStream) {
        return chatGptService.enrichData(dataStream);
    }
}
```

> [!note] 关键解析：`@RequestBody Flux<String>`
> 这是 WebFlux 特有的写法：**把请求体直接当成流**，而不是先收完整个 body 再处理。
> 真实场景中这个流可能来自 **Kafka / RabbitMQ 等消息代理**、**数据库 change stream**、或**批处理文件**；书中为简化用**一个 list 模拟流**。

**Step 4：执行与测试**

输入样本数据（Listing 2-12，`Data.json`，4 条用户反馈）：

```json
[
    "I absolutely love the new features in your app! They've made my experience so much better.",
    "I had some issues with the latest update. It crashed a few times on my device.",
    "Your customer service is outstanding. I got help within minutes of asking.",
    "I'm disappointed with the product durability. It broke after a week of use."
]
```

curl 命令（Listing 2-13）：

```bash
curl -X POST http://localhost:8080/enrich-data -H "Content-Type: application/json" --data-binary @data.json
```

输出（Listing 2-14，节选，原样保留）：

```json
      Original: ]' | Enrichment: {
  "id": "cmpl-8z7pdz1JpE1DyowBAskaXvOJMJ9nZ",
  "object": "text_completion",
  "created": 1709578805,
  "model": "gpt-3.5-turbo-instruct",
  "choices": [
    {
      "text": "\n\nThe given text is a single character, which does not provide any meaningful information to summarize. Therefore, no sentiment analysis can be performed.",
      "index": 0,
      "logprobs": null,
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 13,
    "completion_tokens": 28,
    "total_tokens": 41
  }
}
```

> [!warning] 原文缺陷（必须知道，别照抄这个 curl）
> Listing 2-14 的**实际输出暴露了示例的 bug**：被 enrich 的"原始数据"是 `']'`、`-H "Content-Type: application/json" \`、`curl -X POST http://localhost:8080/enrich-data \` 这类**curl 命令自身的片段**，而不是 `data.json` 里的 4 条评论。
> 说明**原书这个示例在运行时并没有把 data.json 正确解析成字符串数组**，而是把命令行文本切碎当成了流元素。
> **结论：curl 的换行/转义写法（Listing 2-13 中的 `\` 续行在 PDF 排版下被破坏）导致请求体失真。实际使用时请用 `@data.json` 单行形式，不要用书里那段带反斜杠续行的命令。**
> 书中最后一条（prompt_tokens=82 / completion_tokens=95 / total_tokens=177）才是对 4 条评论的正确聚合分析，模型给出的结论是"**mixed with a slightly positive tone**"。

> [!note] 考点：`usage` 三个 token 数（真实数值，可背）
> | 场景 | prompt_tokens | completion_tokens | total_tokens |
> |---|---|---|---|
> | 单字符 `]` | 13 | 28 | **41** |
> | `-H "Content-Type: application/json" \` | 21 | 33 | **54** |
> | `curl -X POST ...` | 26 | 76 | **102** |
> | 4 条评论聚合 | 82 | 95 | **177** |
> 记住：**`total = prompt + completion`**，且**输入越长 prompt_tokens 越大**——这是第 4 章讲 token 预算时的实证数据。

**收尾建议**（原书 p59）：根据数据量与 enrich 复杂度，还应考虑 **限流（rate limiting）**、**批量请求（batching requests）**、**缓存（caching）** 来优化性能与成本。

### 2.4 Spring Security for GenAI Applications（p60）

> [!tip] 本节定位
> 为什么 GenAI 应用**尤其**需要安全？原书给了两个专属理由：
> ① 要保护**模型学习所依赖的数据**；② 要保证**生成内容的完整性（integrity of the generated content）**。
> 这比普通 Web 应用的威胁面更大——**多了一层"AI 能力本身被滥用"的风险**（呼应第 7 章 7.6 Security in Spring AI）。

#### 2.4.1 Let's Code（p60）

**Step 1：加依赖**（Listing 2-15）

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

**Step 2：配置 Web 安全**（Listing 2-16，`SecurityConfig.java`）

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.reactive.EnableWebFluxSecurity;
import org.springframework.security.config.web.server.ServerHttpSecurity;
import org.springframework.security.core.userdetails.MapReactiveUserDetailsService;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.web.server.SecurityWebFilterChain;
@Configuration
@EnableWebFluxSecurity
public class SecurityConfig {
    @Bean
    public SecurityWebFilterChain securityWebFilterChain(ServerHttpSecurity http) {
        return http
                .authorizeExchange()
                .pathMatchers("/enrich-data").authenticated()  // Secure this endpoint
                .anyExchange().permitAll()  // Allow all other endpoints
                .and().httpBasic()  // Use HTTP Basic authentication
                .and().csrf().disable()  // Disable CSRF for simplicity in this example
                .build();
    }
    @Bean
    public MapReactiveUserDetailsService userDetailsService() {
        // Define a default user for testing purposes
        UserDetails user = User.withDefaultPasswordEncoder()
                .username("user")
                .password("password")
                .roles("USER")
                .build();
        return new MapReactiveUserDetailsService(user);
    }
}
```

> [!warning] 易错点：Servlet 与 Reactive 两套配置不能混
> 原书明确说：普通应用创建配置类要**继承 `WebSecurityConfigurerAdapter`**；但在 **WebFlux 响应式应用中要改用 `SecurityWebFilterChain`**。
> 另外注意：**`WebSecurityConfigurerAdapter` 在 Spring Security 5.7 起已废弃、6.x 移除**，示例代码中的 `authorizeExchange()` 也已在新版被 `authorizeExchange` → `authorizeExchangeSpec` 等 API 取代。**本书示例对应的是旧版 API。**

> [!warning] 易错点：`withDefaultPasswordEncoder()` 只是演示
> `User.withDefaultPasswordEncoder()` 已标记 **@Deprecated**，仅用于**测试/演示**。生产必须用安全的哈希函数（见下）。

**Step 3：测试安全**（Listing 2-17）

```bash
curl -u user:password -X POST http://localhost:8080/enrich-data \
-H "Content-Type: application/json" \
-d @data.json
```

**无认证访问 `/enrich-data` 会返回 `401 Unauthorized`。**

**4 条额外安全考量（Additional Security Considerations）**：

| # | 考量 | 要点 |
|---|---|---|
| 1 | **密码存储** | 使用安全哈希函数如 **BCrypt**，Spring Security **开箱支持** |
| 2 | **SSL/TLS** | 实施 SSL/TLS 保护数据传输，**在使用 Basic 认证时尤其关键**（Basic 是明文 Base64，不加密等于裸奔） |
| 3 | **角色与权限** | 按应用需求定义 **roles 与 permissions** 做细粒度访问控制 |
| 4 | **JWT 认证** | 需要**无状态认证**的场景用 **JSON Web Tokens**，能实现更高级的安全配置 |

### 2.5 Spring Cloud for AI Microservices（p63）

**Spring Cloud 概览**：提供工具让开发者快速构建分布式系统中的常见模式——**配置管理（configuration management）、服务发现（service discovery）、断路器（circuit breakers）、智能路由（intelligent routing）、微代理（micro-proxy）、控制总线（control bus）**；构建在 Spring Boot 之上。

**AI 微服务** = 把 AI 功能拆成**更小、独立的服务**，可独立开发、部署、扩展。典型拆分：**数据预处理、模型训练、推理（inference）、结果的后处理**。

**3 个关键组件**：

| 组件 | 问题 | Spring Cloud 方案 |
|---|---|---|
| **服务发现** | 云环境中服务会**迁移、IP 会变**，服务间要能互相通信 | Spring Cloud 通过 **Netflix Eureka** 或 **HashiCorp Consul** 提供服务发现，服务可**自我注册并动态发现其他服务** |
| **配置管理** | 跨多环境、多服务的配置管理很棘手 | **Spring Cloud Config** 提供分布式系统中**外部化配置的服务器端与客户端支持**；AI 微服务可从**中心位置**拉取配置，**无需重新部署或重启服务**即可变更配置 |
| **负载均衡** | 要把流量分发到多个微服务实例，避免单实例被压垮 | **Spring Cloud LoadBalancer** 提供**客户端负载均衡**；它在服务发现与客户端负载均衡机制之上提供**更高层抽象**，简化服务调用 |

**5 条最佳实践**：

| # | 实践 | 要点 |
|---|---|---|
| 1 | **服务解耦** | AI 微服务要**松耦合**，才能独立开发/部署/扩展；包括**关注点分离**（如把数据处理与推理服务分开） |
| 2 | **无状态服务** | 尽可能设计成**无状态**；这样横向扩展简单得多，**任何实例都能处理请求** |
| 3 | **持续交付** | 实施 **CI/CD** 流水线自动化测试与部署；对**保持高开发速度与可靠性**至关重要 |
| 4 | **监控与日志** | 全面监控与日志来跟踪微服务健康与性能；用 **Spring Cloud Sleuth 与 Zipkin** 做**分布式追踪**，理解行为并识别瓶颈 |
| 5 | **安全** | 用 Spring Security 保护微服务（认证与授权）；对**可能访问敏感数据的 AI 服务**尤其重要 |

#### 2.5.1 Let's Code（p66）

**场景**：构建一个**数据解读与趋势分析**的 Spring Cloud 应用，用 ChatGPT API 做文本化数据解读。

**Step 1**：用 **Spring Initializr（start.spring.io）** 或 IDE 创建 Spring Boot 应用（Maven/Gradle + Java）。

**Step 2：加依赖**（Listing 2-18）

```xml
<dependencies>
    <!-- Spring Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <!-- Eureka Client -->
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
    </dependency>
    <!-- Add other dependencies as needed -->
</dependencies>
```

依赖管理（同 Listing 2-18 下半部）：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version> <!-- Replace with the correct Spring Cloud version -->
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**Step 3：配置 Eureka Client**（Listing 2-19，`application.yml`）

```yaml
spring:
  application:
    name: data-analysis-service
eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/
chatgpt:
  api:
    key: "Your-OpenAI-API-Key"
    endpoint: https://api.openai.com/v4/completions
```

> [!warning] 原文问题：endpoint 与模型都已过时
> 原书写的 endpoint 是 **`https://api.openai.com/v4/completions`**（OpenAI 实际是 `/v1/...`，不存在 v4）；
> Listing 2-21 里用的模型是 **`text-davinci-003`**（旧版补全模型，已下线）。
> **原样记录，但要知道这两个值在今天已不可用。**

**Step 4：`RestTemplate` Bean**（Listing 2-20，`PredictiveChatServiceApplication.java`）

```java
package com.example.predictivechatservice;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.client.RestTemplate;
@SpringBootApplication
public class PredictiveChatServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(PredictiveChatServiceApplication.class, args);
    }
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

**Step 5：调用 ChatGPT 的服务**（Listing 2-21，`ChatGPTService.java`）

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.*;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestTemplate;
import java.util.Collections;
@Service
public class ChatGPTService {
    private final RestTemplate restTemplate;
    @Value("${chatgpt.api.key}")
    private String apiKey;
    @Value("${chatgpt.api.endpoint}")
    private String apiEndpoint;
    public ChatGPTService(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }
    public String interpretData(String prompt) {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.setAccept(Collections.singletonList(MediaType.APPLICATION_JSON));
        headers.set("Authorization", "Bearer " + apiKey);
        String requestBody = "{\"model\": \"text-davinci-003\", \"prompt\": \"" + prompt + "\", \"temperature\": 0.5, \"max_tokens\": 100}";
        HttpEntity<String> entity = new HttpEntity<>(requestBody, headers);
        ResponseEntity<String> response = restTemplate.exchange(apiEndpoint, HttpMethod.POST, entity,
String.class);
        return response.getBody();
    }
}
```

> [!warning] 易错点：手工拼 JSON 字符串
> 上面用 `String requestBody = "{\"model\": ...}"` **手工拼接 JSON**。
> 两个隐患：① **prompt 中的引号会破坏 JSON**（注入风险）；② 可读性差。
> 对比 2.3.1 的 `Map.of(...)` 写法——**用对象/Map 让框架序列化更安全**。这是本书前后两个示例的**质量不一致之处**。

**Step 6：Controller**（Listing 2-22，`DataAnalysisController.java`）

```java
import com.example.dataanalysisservice.service.ChatGPTService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
@RestController
@RequestMapping("/analyze")
public class DataAnalysisController {
    private final ChatGPTService chatGPTService;
    @Autowired
    public DataAnalysisController(ChatGPTService chatGPTService) {
        this.chatGPTService = chatGPTService;
    }
    @GetMapping("/interpret")
    public String interpretData(@RequestParam String prompt) {
        return chatGPTService.interpretData(prompt);
    }
}
```

**Step 7：运行与测试**

1. 启动 **Eureka server**；
2. 运行 Spring Boot 应用；
3. 用 Postman 或 curl 测试（Listing 2-23）：

```bash
curl -X GET "http://localhost:8080/analyze/interpret?prompt=Your prompt here"
```

> [!note] 注意：本节虽挂"Spring Cloud"标题，实际只用了 **Eureka Client 做服务注册**，`RestTemplate` 是**直连 OpenAI**，**没有演示**通过服务名调用其他 AI 微服务，也**没有演示 Spring Cloud Config / LoadBalancer 的实际代码**。语料中这部分缺失，如实标注。

### 2.6 Integrating LLMs with Spring Applications（p71）

本节讲把 **LLAMA 或 BERT** 这类 LLM 集成进 Spring 应用的通用路径。

**Step 1：环境准备**
- **Python 环境**（BERT / LLAMA 这类模型通常**通过 Python 库访问**）
- 依赖管理工具：**Python 用 pip**，**Java 用 Maven 或 Gradle**

**Step 2：选择集成方式**（两条路线，必背对比）

| 路线 | 做法 | 适用 |
|---|---|---|
| **直接 API 调用（Direct API Calls）** | LLM 以服务形式托管（自建如 **TensorFlow Serving**，或用云厂商），Spring 应用直接**发 HTTP 请求** | LLM 已服务化，跨语言最简单 |
| **Python–Java 集成** | 用 **Jython、Py4J 或 GraalVM** 让 Java 直接运行 Python 代码 | 需要把 **Python 模型直接嵌入** Spring 应用 |

**架构组件**

*直接 API 调用*（对应原书图 2-4，p72）：
- **Spring Boot Application**：处理 Web 请求、业务逻辑
- **REST Client**：Spring 应用内的组件（用 **`RestTemplate` 或 `WebClient`**）向 LLM API 发 HTTP 请求
- **LLM Service**：托管的 LLM（如 BERT、LLAMA），通过 HTTP 端点访问

*Python–Java 集成*：
- **Spring Boot Application**：管理整体应用
- **Python Service Interface**：用 **Py4J** 或类似工具与 Python 代码通信的 Java 接口
- **LLM Python Script**：运行在 Python 环境中的真实 LLM 代码，可被 Java 调用

**Step 3：代码**

Listing 2-24 —— 用 `WebClient` 直接 API 调用：

```java
import org.springframework.web.reactive.function.client.WebClient;
public class LlmService {
    private final WebClient webClient;
    public LlmService(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder.baseUrl("http://llm-service-endpoint").build();
    }
    public Mono<String> queryModel(String prompt) {
        return this.webClient.post()
                .uri("/query")
                .bodyValue(new Query(prompt))
                .retrieve()
                .bodyToMono(String.class);
    }
    private static class Query {
        private String prompt;
        public Query(String prompt) {
            this.prompt = prompt;
        }
        // getters and setters
    }
}
```

Listing 2-25 —— Py4J 的 Python 侧（`LLMModel.py`）：

```python
import requests
from py4j.java_gateway import JavaGateway, GatewayServer
class LLMModel:
    def getResponse(self, prompt):
        # Replace 'YOUR_LLM_API_URL' with the actual API URL
        # Replace 'YOUR_API_KEY' with your actual API key
        headers = {
            "Authorization": "Bearer YOUR_API_KEY"
        }
        data = {
            "prompt": prompt,
            "max_tokens": 50
        }
        response = requests.post("YOUR_LLM_API_URL", json=data, headers=headers)
        return response.json()['choices'][0]['text']
if __name__ == '__main__':
    gateway = JavaGateway()  # Default port is 25333
    gateway.entry_point.registerModel(LLMModel())
    gateway.entry_point.run()
```

Listing 2-26 —— Java 侧启动 `GatewayServer`：

```java
import py4j.GatewayServer;
public class Application {
    public static void main(String[] args) {
        LlmModel llmModel = new LlmModel();
        GatewayServer server = new GatewayServer(llmModel);
        server.start();
        System.out.println("Gateway Server Started");
    }
}
```

> [!note] 考点：Py4J 默认端口
> 原书注释明确：**`JavaGateway()` 默认端口是 `25333`**。这是 Py4J 的固定默认端口，值得记。

**Step 4：运行示例**（三步）
1. 启动 Python 脚本（`LLMModel.py`）—— 启动 Py4J gateway server 并等待连接；
2. 运行 Spring Boot 应用 —— **启动时连接到 Python server**；
3. 测试端点 —— 访问 `http://localhost:8080/api/llm/response?prompt=YourPromptHere`。

**Step 5：部署考量**

| 考量 | 要点 |
|---|---|
| **安全** | 确保 Spring 应用与 LLM 之间的通信安全，**特别是通过网络做 API 调用时** |
| **性能** | 测试集成 LLM 对性能的影响，**尤其是实时响应场景** |
| **可扩展性** | LLM 查询可能**资源密集**，要规划扩展性；**适当考虑异步处理** |

> [!warning] 原文矛盾/缺失（如实标注）
> 本节 Java 侧 `Application.java`（Listing 2-26）`new LlmModel()` 与 Python 侧类名 `LLMModel` **命名不一致**；
> 且 **Spring Boot 应用如何"连接到 Python server"的具体代码在语料中缺失**——原书只给了 `GatewayServer` 启动片段，没有给出 Java 侧 `JavaGateway` 客户端的调用代码。
> 另外测试端点 `/api/llm/response` 对应的 Controller **书中未给出**。

### 2.7 Deploying and Scaling AI Services with Spring（p76）

**部署与扩展的整套策略**（原书按"Rationale / Implementation"成对给出，**这是一个很好的答题模板**）：

| 策略 | Rationale（为什么） | Implementation（怎么做） |
|---|---|---|
| **用 Spring Boot 做微服务** | Spring Boot 非常适合构建微服务，与 AI 应用**天然契合**（AI 内在需要可扩展性与模块化灵活性）；该架构风格让**每个 AI 组件可单独微调、部署、扩展**，提升敏捷与韧性 | 把**单个 AI 功能**部署为微服务，实现**独立开发周期**与**细粒度扩展** |
| **用 Spring Cloud 做服务发现** | 微服务间高效通信至关重要，**尤其在分布式 AI 生态中**；Spring Cloud 引入服务发现机制，简化 AI 服务间交互 | 用 Spring Cloud 做**动态服务发现**，确保 AI 服务能无缝互相定位与通信，提升运营一致性 |
| **用 Spring Data 做数据管理** | **数据是 AI 应用的支柱**；Spring Data 提供**简化的数据访问与管理**，对**训练与推理**都至关重要 | 采用 Spring Data 简化与各种数据源的交互，简化 AI 应用中固有的 **CRUD 与数据处理**任务 |
| **用 Docker 做容器化** | 容器化把 AI 服务封装进**一致的环境**，确保**依赖隔离与部署一致性** | 把 Spring Boot AI 服务打包进 Docker 容器，**连同依赖一起打包**，实现开发/测试/生产的环境一致 |
| **用 Docker Compose 做本地开发** | AI 服务常依赖外部服务（**数据库、消息代理**）；Docker Compose 便于编排这些**多容器**环境 | 定义 Docker Compose 文件来管理 AI 服务及其依赖，简化本地开发与测试工作流 |
| **用 Kubernetes 做编排** | Kubernetes 擅长管理容器化应用，提供**自动扩缩、负载均衡、自愈**，对要求高可用与可扩展的 AI 服务至关重要 | 把 AI 服务部署到 Kubernetes，利用其**自动扩缩**能力根据需求动态调整资源 |
| **集成 Spring Cloud Kubernetes** | 要在 Kubernetes 内无缝运行，Spring 应用需与其生态高效交互 | 用 **Spring Cloud Kubernetes** 深度集成，让 Spring Boot 应用能使用 Kubernetes 的 **ConfigMaps 与 Secrets** 做**外部化配置与敏感数据管理** |

**3 条高级部署与扩展策略**：
1. **水平扩展技术**：实施 **Kubernetes HPA（horizontal pod auto-scaling）**，根据实时需求自动调整 AI 服务实例数。
2. **简化的持续部署**：**Kubernetes 滚动更新（rolling updates）** + **Spring Boot 外部化配置**，实现**停机时间最小**的部署周期。
3. **全面监控与管理**：**Spring Boot Actuator** + Kubernetes 原生监控方案 **Prometheus 与 Grafana**，获得深入的应用洞察——对**做出有依据的扩缩决策**与**维持服务健康**至关重要。

> [!info] 建议复习原书图表：第 72 页 - 图 2-4（Direct API call from Spring Boot）
> 一句话概括：Spring Boot 应用通过 REST Client（`RestTemplate`/`WebClient`）**直接 HTTP 调用**托管的 LLM 服务。
> 核心结论：**这是"前 Spring AI"时代最主流的集成形态——耦合点就是那个 HTTP 端点**，一旦换模型厂商，端点、鉴权、请求体、响应解析全要改；这正是 Spring AI 的 `ChatClient` 要消灭的痛点。

### 2.8 Conclusion: Spring—A Solid Foundation for the Future（p80）

- 本章展示了 Spring.io 组件在企业级 Java 应用中的**实用性与适应性**，以及 **[[依赖注入]]** 与 **Spring Boot 框架**这些基础原则如何促成**可维护的代码架构**。
- **关键转折句（必背）**：**"Although employing Spring to interface with Generative AI models necessitates certain improvisations, it has not traditionally been the most streamlined approach"**——
  用 Spring 接生成式 AI **需要一些即兴改造**，传统上**并不是最 streamlined（最流畅）的方式**。
- 由此引出 **Spring AI**：一个旨在把生成式 AI 功能**无缝引入 Java 应用**的创新计划。
- Spring AI 的目标：把 **Spring 的精髓范式**转置到生成式 AI 领域——**开发复杂 chatbot、生成创新文本、甚至创建图像**，全都**在熟悉的 Java 生态内**完成；通过**模块化、直观易用的框架**，消除传统上与 GenAI 开发相伴的复杂性。

> [!note] 承上启下
> 2.8 是第 2 章与第 3 章之间的"桥"。**本章的所有手写样板 = 第 3 章 Spring AI 要解决的问题清单**。

> [!question] 第 2 章自测
> 1. Spring.io 对 GenAI 的 **7 项贡献**能否列出？各自对应 Spring 的哪个项目？
> 2. Spring Data 支撑 AI 数据管理的 **8 个方面**是哪些？
> 3. 2.2.1 示例中，**标题是 LLM 生成的还是 Java 拼的**？（→ Java 拼的，取 seedText 前 10 字符）
> 4. H2 Console 的访问地址？（→ `localhost:8080/h2`）
> 5. WebFlux 示例中 `enrichData` 用的是 **`map` 还是 `flatMap`**？为什么？（→ `flatMap`，每个元素触发一次异步调用）
> 6. 2.3.1 的 OpenAI 请求参数是？（→ `gpt-3.5-turbo-instruct`、`temperature=0.5`、`max_tokens=100`）
> 7. WebFlux 安全配置用的类是什么？与 Servlet 版的区别？（→ `SecurityWebFilterChain` vs `WebSecurityConfigurerAdapter`）
> 8. Py4J 的**默认端口**？（→ 25333）
> 9. Spring Cloud 的 **3 个关键组件**？（→ 服务发现 Eureka/Consul、配置管理 Spring Cloud Config、负载均衡 Spring Cloud LoadBalancer）
> 10. 部署扩展的监控组合是什么？（→ Spring Boot Actuator + Prometheus + Grafana）

---

## 第 3 章 Spring AI and LLMs（p81）

> [!abstract] 本章主线
> 第 3 章是 **Spring AI 的首次上手**。四件事：
> 1. **3.1** 立住 Spring AI 的定位：源自 [[LangChain]] / LlamaIndex 的灵感，但做成 Spring 风格的**抽象 + 自动配置 + starter**；
> 2. **3.2.1 Hello World**：`spring boot new --from ai --name helloai` 一行生成工程，`ChatClient` 注入即用 → **对比第 2 章的手写 `RestTemplate`，代码量塌缩**；
> 3. **3.2.2 / 3.2.3** 证明 Spring AI 不止文本：**图像生成**（`ImageClient`）、**音频转写**（`OpenAiAudioTranscriptionClient`）；
> 4. **3.2.4 / 3.3** 进入 **提示词工程**：`Prompt` / `Message` / `Roles` / `PromptTemplate`（StringTemplate `.st`）/ `BeanOutputParser` 结构化输出。

> [!tip] 本章定位
> 全章的"**啊哈时刻**"在 3.2.1：第 2 章要写 `HttpHeaders` + `RestTemplate.exchange(...)`，第 3 章只需要 **`chatClient.call(message)`**。
> 复习时务必把这个对比记住——**这就是 Spring AI 的卖点**。

### 3.1 Introduction to Spring AI（p82）

**6 个方面认识 Spring AI**：

| # | 方面 | 要点 |
|---|---|---|
| 1 | **起源与灵感（Origins and Inspiration）** | Spring AI 源于一个愿景：**简化 AI 应用开发的复杂性，同时不牺牲功能性**；从著名的 Python 项目 **[[LangChain]] 和 LlamaIndex** 汲取灵感 |
| 2 | **基础抽象（Foundational Abstractions）** | 建立在**抽象基础之上**的健壮框架；这些抽象被精心设计用于**促进敏捷开发与轻松的组件替换（effortless component swapping）**，把开发开销降到最低 |
| 3 | **全面的模型支持** | 支持主流模型提供商：**OpenAI、Microsoft、Amazon、Google、Hugging Face**；覆盖 **Chat** 与 **Text to Image** 等多种模型类型 |
| 4 | **可移植 API 与易集成** | 跨 AI 提供商的**可移植 API**；无论选 **同步（synchronous）还是流（stream）API**，都能无缝集成 |
| 5 | **健壮的向量数据库兼容** | 兼容主流[[向量数据库]]提供商：**Azure Vector Search、Chroma、Milvus、Neo4j、PostgreSQL/pgvector、Pinecone、Redis、Weaviate**；并提供**可移植的 vector store API**，可跨不同平台使用向量存储能力 |
| 6 | **赋能的框架与工具** | **Spring Boot 自动配置**、**AI 模型与向量存储的 Starters**；外加一套 **ETL（Extract, Transform, Load）框架**简化数据工程任务 |
| 7 | **覆盖常见用例** | 从**基于文档问答（Q&A over documentation）**到**对话式界面（conversational interfaces）** |

> [!note] 考点：8 个向量数据库（原书列举，建议记忆）
> **Azure Vector Search · Chroma · Milvus · Neo4j · PostgreSQL/pgvector · Pinecone · Redis · Weaviate**
> 第 4 章 RAG 实战会从中选一个（书里用的是 **PostgreSQL/pgvector** 一类或简单向量库，以实际代码为准）。

> [!note] 关键结论：Spring AI 与 LangChain 的关系
> 原书措辞是 **"drawing inspiration from notable Python projects like LangChain and LlamaIndex"**——**汲取灵感，不是移植**。
> 差异在于 Spring AI 把抽象做成了 **Spring Boot 自动配置 + starter + 依赖注入**的形态，这是 Java 生态的原生方式。

### 3.2 Headfirst into Spring AI（p83）

- 本节开启实战：从**基础概念**逐步推进到**复杂应用**。
- 目标形态：**复杂 chatbot**、应用中实现**自然语言理解**、**动态生成内容**。
- 本章会覆盖：**embeddings、chat、向量数据库、prompts**，并配具体示例。

#### 3.2.1 A Simple "Hello World" Application with Spring AI（p84）

**Step 1**：从 <https://github.com/spring-projects/spring-cli/releases> 下载并配置 **Spring CLI Release**。

**Step 2**：生成工程（Listing 3-1）

```bash
spring boot new --from ai --name helloai
```

> 该命令会生成带样例代码的项目结构（图 3-1）。

**POM.xml 中 Spring AI 专属的 additions**（Listing 3-2）

```xml
<dependencyManagement>
    <dependencies>
       <dependency>
          <groupId>org.springframework.ai</groupId>
          <artifactId>spring-ai-bom</artifactId>
          <version>0.8.1</version>
          <type>pom</type>
          <scope>import</scope>
       </dependency>
    </dependencies>
</dependencyManagement>
```

> [!warning] 原文矛盾（显式标注）
> Listing 3-2 的**标题写的是 "POM.xml with Spring AI 0.8.11"**，但**代码里的 `<version>` 是 `0.8.1`**；
> 同时正文脚注（p85）写：**"At the time of writing, 0.8.1 was the latest stable version"**。
> **标题的 0.8.11 与正文/脚注的 0.8.1 不一致**——以代码与脚注的 **0.8.1** 为准，标题疑为笔误。
> 另注：`spring-ai-bom` 的版本**必须与你下载的 Spring CLI 版本匹配**（原书原话："The spring-ai-bom matches the CLI that you downloaded in Step 1"）。

**Step 3：运行与测试**

生成的 Controller（Listing 3-3，`SimpleAiController.java`）：

```java
import org.springframework.ai.chat.ChatClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import java.util.Map;
@RestController
public class SimpleAiController {
    private final ChatClient chatClient;
    @Autowired
    public SimpleAiController(ChatClient chatClient) {
       this.chatClient = chatClient;
    }
    @GetMapping("/ai/simple")
    public Map<String, String> completion(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
       return Map.of("generation", chatClient.call(message));
    }
}
```

**访问地址：`localhost:8080/ai/simple`**

- 默认参数 `message = "Tell me a joke"` → 图 3-2 展示生成的笑话。
- 把 `message` 改成 **`"give me a Shakespeare quote"`** → 图 3-3。
  **关键观察**：ChatGPT **不仅检索到了所需引语，还识别出它出自莎士比亚的《As You Like It》（皆大欢喜）**——这为回答增加了一层有用性。

> [!info] 建议复习原书图表：第 85 页 - 图 3-1
> 一句话概括：**Spring AI 项目结构**（由 `spring boot new --from ai` 生成）。
> 核心结论：**Spring CLI 的 `--from ai` 模板把"工程骨架 + POM + 样例 Controller"一次性备好**，开发者只需改 Controller——这就是 Spring 生态"约定优于配置"在 AI 领域的延伸。

**深入代码：Spring AI 是怎么做到"极少 Java 代码"的？**

1. **引入 `ChatClient` 库**（Listing 3-4）

```java
import org.springframework.ai.chat.ChatClient;
```

> 该库**简化了与 LLM 建立连接的复杂细节**。查看 **`spring.ai.core-0.8.1.jar`** 中的 `ChatClient` 代码（图 3-4）可见：它**已被预编程好，负责"发送 prompt"和"处理 response"这两件事**。

2. **自动配置 JAR 里的默认值**：在 **`spring-ai-spring-boot-autoconfigure`** 的自动配置 JAR 中，**OpenAI 的 URL、模型及其他配置都已设好默认值**（图 3-5，**`OpenAIConnectionProperties` 类**）。想改默认值，在 `application.properties` 或 `application.yaml` 中指定即可。
3. **OpenAI 默认模型 = `gpt-3.5-turbo`**（图 3-6，**`OpenAiChatProperties` 类**）。

> [!info] 建议复习原书图表：第 88/89 页 - 图 3-4 / 3-5 / 3-6
> 一句话概括：三张图分别是 **`ChatClient` 类源码**（`spring-ai-core-0.8.1.jar`）、**`OpenAIConnectionProperties`**（默认连接属性）、**`OpenAiChatProperties`**（默认模型属性）。
> 核心结论：**Spring AI 把"连接信息 + 模型名"都放进了自动配置类的默认值里**（OpenAI 默认模型 **`gpt-3.5-turbo`**），所以你**一行模型配置都不写也能跑**——这是"零配置起步"的实现机制。

> [!info] 建议复习原书图表：第 90 页 - 表 3-1
> 一句话概括：**Spring AI jar 文件中各 LLM 的预设默认配置**（Default settings in Spring AI jar files）。
> 核心结论：**只有少数提供商预置了默认 URL，预置了默认模型的更少**——大多数提供商需要在 `application.yaml` / `application.properties` 中自定义。
> （**语料缺失说明**：表 3-1 的具体行列内容在纯文本抽取中**未提取出来**，仅保留标题与说明段落，此处如实标注。）

**配置灵活性示例：接 Bedrock llama2**（Listing 3-5，`Application.yaml`）

```yaml
spring:
  ai:
    bedrock:
      aws:
        region: eu-central-1
        access-key: ${AWS_ACCESS_KEY_ID} # You'll need to set this environment variable with your actual AWS access key ID.
        secret-key: ${AWS_SECRET_ACCESS_KEY} # You'll need to set this environment variable with your actual AWS secret access key.
      llama2:
        chat:
          enabled: true
          options:
            temperature: 0.8
```

> [!note] 考点：这段 YAML 的三个关键值
> - region：**`eu-central-1`**
> - 密钥用**环境变量占位符** `${AWS_ACCESS_KEY_ID}` / `${AWS_SECRET_ACCESS_KEY}`（**不要把密钥写死在配置里**）
> - `llama2.chat.enabled: true`，`temperature: 0.8`
> 这正是 3.1 节"可移植 API"的实证：**换到 Amazon Bedrock + llama2，只改 YAML，不改 Java 代码。**

**Section Summary（p91）要点**：下载配置 Spring CLI → `spring boot new` 生成工程 → `POM.xml` 的 Spring AI additions → `SimpleAiController` 实现 AI 端点（用 `ChatClient` 连 LLM）→ 运行并用 Postman 测试 → 查看 `ChatClient` 库与自动配置 JAR → 通过改配置文件切换模型/服务（如 Bedrock llama2）。

#### 3.2.2 Simple Image Generation（p92）

**要点**：Spring AI 不只做文本——**基于文本描述生成图像**。

在前面创建的 `SimpleAIController` 中添加（Listing 3-6）：

```java
@Autowired
public ImageClient openaiImageClient;
@GetMapping("/ai/generateimage")
public Image getImage() {
    ImageResponse response = openaiImageClient.call(
          new ImagePrompt("Orange Tabby cat. The mood is excited. wearing boots",
                OpenAiImageOptions.builder()
                      .withQuality("hd")
                      .withN(1)
                      .withHeight(1024)
                      .withWidth(1024).build())
    );
    return response.getResult().getOutput();
}
```

**执行链路**：GET `/ai/generateimage` → 调用 `getImage()` → 用 `openaiImageClient` 向图像生成 API 发请求，要求生成一张**高质量的"兴奋的穿靴子的橘色虎斑猫"**图像 → 把生成的图像作为响应返回。

**Postman 里会收到一个 URL**（指向生成的图像），查看方式二选一：
1. 复制该 URL 粘到浏览器地址栏（图 3-7）；
2. 用 Postman 的 **"Visualize" 标签页**直接在 Postman 内显示图像（图 3-8）。

> [!note] 考点：`OpenAiImageOptions` 的 4 个参数（原样记忆）
> | 参数 | 值 |
> |---|---|
> | `withQuality` | **`"hd"`**（高清） |
> | `withN` | **`1`**（生成 1 张） |
> | `withHeight` | **`1024`** |
> | `withWidth` | **`1024`** |
> 即 **1024×1024 的 HD 单图**。

> [!warning] 易错点：每次请求都会生成**新**图像
> 原书明确：**"each time you make a request, a new image will be generated"**。
> 图像生成**不是幂等的**——同样 prompt 两次调用得到两张不同的图。**不要指望缓存命中或结果可复现。**

#### 3.2.3 Audio Transcription（p96）

**要点**：音频转写——把** spoken words 转成精确的文本表示**。用途：**可搜索归档、生成字幕、内容分析**。

在 `SimpleAIController` 中添加（Listing 3-7）：

```java
// this file is from https://www.kaggle.com/datasets/pavanelisetty/sample-audio-files-for-speech-recognition
@Value("classpath:/speech/harvard.wav")
private Resource audioFile;
@Autowired
public OpenAiAudioTranscriptionClient openAiTranscriptionClient;
@PostMapping("/ai/transcribe")
public String transcribe(){
    OpenAiAudioApi.TranscriptResponseFormat responseFormat = OpenAiAudioApi.TranscriptResponseFormat.VTT;
    OpenAiAudioTranscriptionOptions transcriptionOptions = OpenAiAudioTranscriptionOptions.builder()
          .withLanguage("en")
          .withPrompt("Ask not this, but ask that")
          .withTemperature(0f)
          .withResponseFormat(responseFormat)
          .build();
    AudioTranscriptionPrompt transcriptionRequest = new AudioTranscriptionPrompt(audioFile, transcriptionOptions);
    AudioTranscriptionResponse response = openAiTranscriptionClient.call(transcriptionRequest);
    return response.getResults().get(0).getOutput().toLowerCase();
}
```

| 要素 | 值 / 说明 |
|---|---|
| 端点 | **POST `/ai/transcribe`** |
| 音频文件 | `classpath:/speech/harvard.wav`，来自 Kaggle 数据集 `sample-audio-files-for-speech-recognition` |
| 响应格式 | **`OpenAiAudioApi.TranscriptResponseFormat.VTT`**（WebVTT 字幕格式） |
| 语言 | **`withLanguage("en")`** |
| Prompt（提示上下文） | **`"Ask not this, but ask that"`** |
| 温度 | **`withTemperature(0f)`**（**0 = 完全确定性**，转写场景要求稳定） |
| 返回 | `response.getResults().get(0).getOutput().toLowerCase()`——取**第一条结果的输出并转小写** |

> [!note] 考点：为什么转写用 `temperature = 0`？
> 转写是**事实还原任务**，不是创作任务，**要可复现、要稳定**。
> 对比 3.2.1 讲笑话（需要创意）与 3.2.4 生成励志语录（需要文采）——那些场景温度可以高。
> **"任务性质决定 temperature"** 是贯穿本书的参数选择原则。

> [!warning] 原文笔误（如实标注）
> 正文 p97 处写 "Please note the audio file **harward.wav**"（少了一个 `v`），而 Listing 3-7 代码里是 **`harvard.wav`**，Section Summary 中也作 **`harvard.wav`**。以 **`harvard.wav`** 为准。

- 用 Postman 执行该端点，响应如图 3-9；**转写准确率相当高（notably high）**。

#### 3.2.4 Prompting with Spring AI（p99）

> [!abstract] 本节主线
> **Prompt 是 AI 模型的"方向盘 / 罗盘"**。原书做了一个精妙类比：
> **在 Spring AI 里做 prompt 管理 ≈ 在 Spring MVC 里管理视图（view），≈ 用带占位符的 SQL 语句。**
> 核心：**模板 + 占位符 + 运行时填充**。

**1. 理解 Prompt 与 Message**
- 与 AI 模型交互的核心是 **prompt 的精细化管理**：创建**带占位符的详细文本**，这些占位符**根据用户请求或应用代码动态适配**。

**2. Prompt 结构的演进**
- 从**简单文本字符串** → 演变为**含特定输入占位符的复杂格式**；
- **OpenAI 进一步把 prompt 内的消息按"角色（roles）"分类**，增强了模型处理输入时的**上下文与清晰度**。

**3. API 概览与关键组件**

| 组件 | 说明 |
|---|---|
| **`Prompt`** | `ChatClient` 的 "generate" 方法接收一个 **`Prompt` 实例**，它是**一系列 `Message` 对象的容器**；prompt 中的每条消息扮演**独特角色**，共同构成与 AI 模型的**细致对话** |
| **`Message`** | 表示**文本消息**的接口；可包含 **attributes（属性）、message type（消息类型）、以及供多模态模型使用的 media objects（媒体对象）**；通过 **`MessageType`** 区分不同类别的消息 |
| **Roles（角色）** | prompt 中引入角色是**重大进步**，具体类别包括 **system、user、assistant、function** 四种角色；这些角色**界定每条消息的目的与上下文**，促成更结构化、更有效的交互 |
| **`PromptTemplate`** | Spring AI 引入的类，**使用 StringTemplate 引擎**来构造 prompt；配合其关联的 actions 接口，支持创建**简单与复杂**的 prompt |

**4. 示例：励志语录生成器**（可通过调 `intensity` 参数改变 GenAI 响应）

Controller 代码（Listing 3-8）：

```java
@Value("classpath:/prompts/motivational-quote-prompt.st")
private Resource motivationalQuoteResource;
@GetMapping("/ai/motivation")
public String generateMotivationalQuote(@RequestParam(value = "theme", defaultValue = "perseverance") String theme,
                                       @RequestParam(value = "intensity", defaultValue = "high") String intensity) {
    PromptTemplate promptTemplate = new PromptTemplate(motivationalQuoteResource);
    Prompt prompt = promptTemplate.create(Map.of("theme", theme, "intensity", intensity));
    return chatClient.call(prompt).getResult().getOutput().getContent();
}
```

模板文件（Listing 3-9，`motivational-quote-prompt.st`，放在 `prompts` 文件夹下，见图 3-10）：

```
The theme of today's motivation is {theme}. In times of challenge, it's essential to remember that {intensity} effort and dedication lead to breakthroughs. Here's a quote to inspire you:
"If you're going through hell, keep going. The virtue of {theme} is not in falling, but in rising every time we fall. With {intensity} determination, nothing is impossible."
```

| 参数 | 默认值 |
|---|---|
| `theme` | **`perseverance`** |
| `intensity` | **`high`** |

- 运行后用 Postman 测试（图 3-11）：会看到**那条语录以及它的归属者——此处是 Winston Churchill（丘吉尔）**。

**"For the Curious"专栏：为什么用 `.st` 文件？**（p103）

`.st` = **StringTemplate** 文件。StringTemplate 是一个 **Java 模板引擎**，用于生成源码、网页、邮件或任何格式化文本输出。
**设计哲学：模板应严格只是"视图（view）"，不应包含应用逻辑** —— 促进**关注点清晰分离**。

| # | 优势 | 说明 |
|---|---|---|
| 1 | **清晰与简单** | StringTemplate **强制 model-view 分离**，模板易理解易维护；模板**只关注输出格式**，从应用接收数据填充占位符，**不嵌入复杂逻辑** |
| 2 | **可复用性** | 模板可在应用不同部分、甚至不同项目间复用，因为它们定义了**把数据渲染成文本的标准方式** |
| 3 | **强大的格式化能力** | 尽管简单，仍提供**条件表达式、循环、包含其他模板**的能力，足以生成复杂文本输出 |
| 4 | **语言中立** | 虽然 StringTemplate 是 Java 库，但 `.st` 文件本身**本质是带占位符的纯文本**，可轻松适配到其他有类似概念的语言 |

**升级为结构化（JSON）输出**（p104）

三步改造：

1. **改 `.st` 文件**，追加格式要求（Listing 3-10）：

```
The theme of today's motivation is {theme}.  In times of challenge, it's essential to remember that {intensity} effort and dedication lead to breakthroughs. Here's a quote to inspire you:
"If you're going through hell, keep going. The virtue of {theme} is not in falling, but in rising every time we fall. With {intensity} determination, nothing is impossible."
the output should be in JSON and include author
{format}
```

2. **增加一个 `Speaker` 类**承载结构（Listing 3-11）：

```java
public class Speaker {
    private String quote;
    private String author;
    // Getters and setters
    public String getQuote() {
        return quote;
    }
    public void setQuote(String quote) {
        this.quote = quote;
    }
    public String getAuthor() {
        return author;
    }
    public void setAuthor(String author) {
        this.author = author;
    }
}
```

3. **改方法，引入 `outputParser`**（Listing 3-12）：

```java
@GetMapping("/ai/motivation")
public Speaker generateMotivationalQuote(@RequestParam(value = "theme", defaultValue = "perseverance") String theme,
                                       @RequestParam(value = "intensity", defaultValue = "high") String intensity) {
    var outputParser = new BeanOutputParser<>(Speaker.class);
    PromptTemplate promptTemplate = new PromptTemplate(motivationalQuoteResource);
    Prompt prompt = promptTemplate.create(Map.of("theme", theme, "intensity", intensity,"format",outputParser.getFormat()));
    String output = chatClient.call(prompt).getResult().getOutput().getContent();
    return outputParser.parse(output);
}
```

> [!note] 考点：结构化输出的三件套（这是 Spring AI 的核心套路，第 6 章 Function Calling 会再强化）
> 1. 模板里**多一个 `{format}` 占位符**，提示词里说明 "the output should be in JSON and include author"；
> 2. `new BeanOutputParser<>(Speaker.class)` —— **用目标 Bean 类构造解析器**；
> 3. `promptTemplate.create(Map.of(..., "format", outputParser.getFormat()))` —— **把"格式说明"由 `getFormat()` 自动生成并注入提示词**；
> 4. `outputParser.parse(output)` —— **把 LLM 的 JSON 文本反序列化成 Java Bean**。
> **关键理解：`outputParser.getFormat()` 是把"JSON Schema 说明"自动写进 prompt 的，不需要人手写格式描述。**

> [!info] 建议复习原书图表：第 107 页 - 图 3-12
> 一句话概括：改造后 Postman 返回的是**结构化 JSON**（含 `quote` 与 `author` 字段），对比图 3-11 的纯文本。
> 核心结论：**用 `BeanOutputParser` 把"提示词工程"和"反序列化"合并成一步**，让 LLM 输出直接进入 Java 类型系统——这是把 LLM 接入企业系统的关键工程技巧。

**Section Summary（p107-109）四条 Core Insights**：
1. **Prompt 的本质** = AI 模型的**方向盘**，其设计与组成是**关键（pivotal）**，需深思熟虑以确保清晰与相关性；
2. **Prompt 结构的演进** = 从简单字符串 → 含动态占位符的复杂结构（体现在 OpenAI 的**消息角色分类**上）；
3. **Spring AI 的方式** = `PromptTemplate` + **StringTemplate 引擎**；
4. **实践** = 从纯文本输出演进到**结构化（JSON）输出**。

### 3.3 Practical Value of Spring AI in Prompt Engineering（p109）

**Spring AI 在提示词工程中的 4 项实用价值**（每项都配了代码示例）：

**① 抽象与简化（Abstraction and Simplification）**

```java
String userQuery = "My internet is slow";
Prompt prompt = new Prompt("You are a helpful assistant. " + "The user has a problem: " + userQuery + ". Provide a step-by-step solution.");
String response = chatClient.call(prompt).getResult().getOutput().getContent();
```

> 价值：Spring AI **抽象掉了与 LLM 交互的复杂性**，让你**专注打磨 prompt**，而不是管理 API 调用或手动处理响应。

**② 可复用的 Prompt 模板（Reusable Prompt Templates）**

```java
@Value("classpath:/prompts/motivational-quote-prompt.st")
private Resource motivationalQuoteResource;
@GetMapping("/ai/motivation")
public String generateMotivationalQuote(@RequestParam(value = "theme", defaultValue = "perseverance") String theme) {
    PromptTemplate promptTemplate = new PromptTemplate(motivationalQuoteResource);
    Prompt prompt = promptTemplate.create(Map.of("theme", theme));
    return chatClient.call(prompt).getResult().getOutput().getContent();
}
```

> 价值：用模板可**基于不同主题快速生成不同励志语录**，应用更通用、更高效。

**③ 增强的 Prompt 结构化（Enhanced Prompt Structuring）**

```java
Prompt prompt = new Prompt(List.of(
    new Message(MessageType.SYSTEM, "You are an assistant that categorizes user requests."),
    new Message(MessageType.USER, "How do I reset my password?")
));
String response = chatClient.call(prompt).getResult().getOutput().getContent();
```

> 价值：**system 与 user 角色帮助模型更好地理解上下文**，从而对用户请求做**更准确的分类**。

**④ Token 管理与成本效率（Token Management and Cost Efficiency）**

```java
Prompt prompt = new Prompt("Summarize the following text: " + longText.substring(0, 2000));
String summary = chatClient.call(prompt).getResult().getOutput().getContent();
```

> 价值：**通过管理输入文本长度（从而管理 token）来优化成本**，同时保证摘要准确。Spring AI 帮你**在不牺牲生成质量的前提下高效管理 token 使用**。

> [!warning] 易错点：`substring(0, 2000)` 是"字符"不是"token"
> 原书用 `longText.substring(0, 2000)` 来"管理 token"，但 **`substring` 截的是字符数，不是 token 数**。
> **2000 个字符 ≠ 2000 个 token**（英文大约 1 token ≈ 4 字符，中文 1 token 可能 ≈ 1-2 字）。
> 这是一个**近似手段，不是精确控制**。真正的 token 计数需要用分词器（Spring AI 后续版本有 `TokenCountEstimator` 之类机制，本书未涉及）。**考题若问"这段代码能不能精确控制 token"——答案是不能。**

### 3.4 Chapter Summary（p111）

> [!warning] 页码不一致（显式标注）
> **原书目录（Table of Contents）把 3.4 Chapter Summary 标在 p111**，但正文抽出的语料中 3.4 标题位于 **p109**（3.3 也在 p109）。
> 以正文位置 **p109** 为准，目录页码可能有偏差。

**Key Takeaways（4 条）**：

| # | 要点 | 说明 |
|---|---|---|
| 1 | **简化的 AI 集成** | Spring AI 的健壮框架与基础抽象展示了 AI 功能如何**轻松织入应用**，在**前沿 AI 能力**与**敏捷开发流程**之间架起无缝桥梁 |
| 2 | **广泛的模型支持** | 覆盖 **OpenAI、Microsoft、Google** 等主流提供商，体现 Spring AI 提供**通用工具包**以服务广泛 AI 应用的承诺 |
| 3 | **高级提示技术** | 深入探讨 prompting，**阐明了有效的 prompt 设计在引导 AI 模型生成特定、上下文相关输出方面的关键作用**；强调**提示词工程**在优化 AI 交互上的**战略重要性** |
| 4 | **实践落地** | 从简单 Hello World 到**复杂图像生成与音频转写**，动手示例提供了可操作的洞察 |

**下一章预告（p113）**：探索 Spring AI 的高级特性——**prompting with roles、tokens、function calling、embeddings、以及 ETL pipelines**，为后续企业用例做准备。

> [!question] 第 3 章自测
> 1. Spring AI 从哪两个 Python 项目汲取灵感？（→ [[LangChain]]、LlamaIndex）
> 2. Spring AI 兼容的[[向量数据库]]能列出几个？（→ Azure Vector Search / Chroma / Milvus / Neo4j / pgvector / Pinecone / Redis / Weaviate）
> 3. 生成 Spring AI 工程的 **CLI 命令**是什么？（→ `spring boot new --from ai --name helloai`）
> 4. Hello World 的端点与默认参数？（→ `GET /ai/simple`，`message` 默认 `"Tell me a joke"`）
> 5. OpenAI 的**默认模型**是什么？默认值定义在哪两个自动配置类里？（→ `gpt-3.5-turbo`；`OpenAIConnectionProperties`、`OpenAiChatProperties`）
> 6. 图像生成的 4 个参数值？（→ `hd` / `n=1` / `1024×1024`）
> 7. 音频转写的响应格式与温度？（→ **VTT**；`0f`）
> 8. prompt 的 **4 种 role** 是什么？（→ system、user、assistant、function）
> 9. `.st` 是什么？为什么用它？（→ StringTemplate 模板文件；强制 model-view 分离、可复用、格式化能力强、语言中立）
> 10. 结构化输出三件套是什么？（→ `.st` 加 `{format}` + `BeanOutputParser<>(Speaker.class)` + `outputParser.getFormat()` 注入 + `parse(output)`）

---

## 第 4 章 Spring AI and RAG (Retrieval-Augmented Generation)（p115）

> [!abstract] 本章主线
> 第 4 章是**全书技术含量最高的一章**，逻辑链极其清晰：
> **LLM 有 token/上下文窗口上限**（4.2）→ **所以私有/企业数据塞不进 prompt**（4.1/4.3 引言）→ **于是需要 RAG：检索 + 生成**（4.3）→ **企业落地 RAG 有红利也有坑**（4.4）→ **RAG 管线分三级复杂度**（4.5）→ **Spring AI 把 RAG 拆成 ETL + Query 两阶段，用 starter 一把梭**（4.6）→ **结构化数据（JSON）也能摄取**（4.7）。
>
> **一句话记住 RAG 的动因**：*Prompt tuning 只能查 LLM 预训练过的公共数据；要查**未预训练的专有数据**，prompt tuning 就失效了——因为 **token 上限和上下文窗口**。*

> [!tip] 本章定位
> 全章有一半篇幅是**可运行的完整工程**（`health-rag`，基于 **Postgres + pgvector** + OpenAI）。
> 复习时优先掌握 **4.6.2 的四个类**：`DataLoadingService`（ETL）→ `DataController`（运维端点）→ `QAController`（问答端点）→ `QAService`（检索增强核心逻辑）。
> `QAService.generate()` 里 **`stuffit` 开关**（开 = 走 RAG，关 = 走普通 prompt）是**理解 RAG 效果差异的最小实验**，务必吃透。

### 4.1 Introduction（p115）

**问题陈述**：
- **GPT-3 / GPT-4** 在**基于公共领域数据**做大规模训练后，能生成类人文本，能力卓越；
- 但在处理**它们未曾预训练过的、专有的、企业特定的（proprietary, enterprise-specific）数据**时**面临局限**。

**RAG 的定义与价值**：

| 要点 | 内容 |
|---|---|
| 是什么 | 一种**先进技术**，通过**把 LLM 与外部知识源集成**来增强 LLM 能力 |
| 缓解什么 | LLM 固有的挑战：**幻觉（hallucinations）**、**知识过时（outdated knowledge）**、**上下文窗口有限（limited context windows）** |
| 怎么做 | 把 **LLM 的内在知识**与**从外部数据库动态检索到的相关信息**结合起来 |
| 效果 | 显著提升生成内容的**准确性与相关性**；对**知识密集型任务**尤其有效 |
| 出处 | RAG 原始论文：*Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*，<https://arxiv.org/abs/2005.11401> |

**本章探索的 5 件事**（原书列出）：
1. **Token Limits and Context Windows in LLMs**
2. **What Is RAG** —— 全面概览，从 Naive RAG 到 Advanced 与 Modular RAG 的演进，及其关键组件
3. **RAG in the Enterprise Context** —— 企业环境部署 RAG 的**收益、挑战、缓解策略**
4. **RAG Pipelines** —— 从基础到高级的管线结构与应用
5. **RAG with Spring AI** —— 用 Spring AI 实战实现 RAG，包括 **ETL 流程**与**结构化/非结构化数据查询**

### 4.2 Token Limits and Context Windows in LLMs（p117）

> [!warning] 原书免责声明
> 原书脚注（p117）：**"The token limits are constantly evolving and are subject to change"** —— token 上限**不断演进、可能变化**。
> 表 4-1 是**编写时的快照**，不要当成当前事实。

#### 4.2.0 表 4-1：主流 LLM 的 token 上限与上下文窗口（p117）

| Language Model | Context Window | 参考链接（原书标注） |
|---|---|---|
| **davinci-002** | **16,000 tokens** | <https://platform.openai.com/docs/models> |
| **Babbage-002 (GPT-3.5)** | **16,000 tokens** | <https://platform.openai.com/docs/models> |
| **GPT-4** | **32,768 tokens** | <https://platform.openai.com/docs/models> |
| **GPT-4o** | **128,000 tokens** | <https://www.anthropic.com/news/claude-2> |
| **Claude (Claude-2)** | **100,000 tokens** | <https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/MODEL_CARD.md> |
| **LLaMA 3.1** | **128,000 tokens** | <https://blog.google/technology/ai/google-gemini-next-generation-model-february-2024/#gemini-15> |
| **Gemini 1.5** | **128,000 tokens** | <https://platform.openai.com/docs/models> |

> [!warning] 原文可疑：表 4-1 的"参考链接"列与模型明显错位（显式标注）
> 抽取出的文本中，**GPT-4o 的链接指向 Anthropic 的 claude-2 新闻页**、**Claude-2 的链接指向 Meta 的 llama3_1 MODEL_CARD**、**LLaMA 3.1 的链接指向 Google 的 Gemini 1.5 博客**。
> **模型与来源链接整体错位了一行**（链接大致指向"下一个模型"的来源）。
> 这可能是**原书排版错误**，也可能是**PDF 文本抽取时的列错位**。**上下文窗口的数值列本身是自洽的**（16K / 16K / 32,768 / 128K / 100K / 128K / 128K），引用数值可以，引用链接请自行核对官方页面。

> [!note] 记忆锚点（数值层面）
> - **16,000**：davinci-002、Babbage-002（GPT-3.5 系）
> - **32,768**（= $2^{15}$）：GPT-4
> - **100,000**：Claude-2
> - **128,000**：GPT-4o、LLaMA 3.1、Gemini 1.5
> 趋势：**一年之内从 16K 涨到 128K，涨了 8 倍**——但**再大也是有限的**，所以 RAG 永远有价值。

#### 4.2.1 Understanding Tokens and Context Windows（p118）

**Token Limits（token 上限）**

| 维度 | 内容 |
|---|---|
| **定义** | 指 NLP 模型在**单次输入**中能处理的**最大 token 数**。token 可以是**词（words）、子词（subwords）或字符（characters）**，取决于模型的**分词策略（tokenization strategy）** |
| **影响** | 定义了模型**一次能处理多少文本**。例：若模型 token 上限为 **2048 tokens**，则**单次无法处理超过该上限的文本** |
| **截断与切分** | 输入超过上限时，必须被 **truncated（截断）或 split（切分）成多段**；这会影响文本喂给模型的方式，并可能影响模型**理解长文档或长对话**的能力 |

**Context Windows（上下文窗口）**

| 维度 | 内容 |
|---|---|
| **定义** | 指模型在**生成回复或做预测时所考虑的那一段具体文本跨度**；它是**正在被处理的总 token 中的一个子集**，在任意时刻聚焦于**文本的相关部分** |
| **重要性** | 对模型的**理解力与连贯性**至关重要；它决定了模型**用多少上下文来生成输出的每一部分** |
| **滑动窗口技术（Sliding Window Technique）** | 某些应用中采用**滑动窗口**：上下文窗口**在文本上移动**，通过**多轮 pass** 覆盖输入的不同部分。这有助于处理长文本，在生成过程中**始终保持相关上下文** |

#### 4.2.2 Key Differences Between Token Limits and Context Windows（p119）

**三个维度的对比（必背）**：

| 维度 | **Token Limits** | **Context Windows** |
|---|---|---|
| **1. Scope（范围）** | 指**模型的整体容量**——一次能处理多少 token | 指**在 token 上限之内、模型在任意给定时刻实际用于生成响应的那部分文本** |
| **2. Function（功能）** | **设定输入大小的边界**，超出就必须截断或切分 | **决定模型运作时的活动上下文**，影响模型理解与生成文本的好坏 |
| **3. Usage（性质）** | 是**模型架构强加的硬约束（hard constraint imposed by the model's architecture）** | 更多是关于**模型在给定 token 上限内的运作策略（operational strategy）**，影响输出的**质量与相关性** |

> [!note] 一句话区分（最容易被问到）
> **Token limit = 天花板（硬件/架构决定的容量）；Context window = 实际用了多少（策略决定的工作集）。**
> 类比：**token limit 是内存总容量，context window 是当前进程占用的那块内存。**

### 4.3 What Is Retrieval-Augmented Generation or RAG?（p120）

#### 4.3.1 Introduction（p120）

**RAG 解决的三大 LLM 固有挑战**：
1. **幻觉（hallucinations）**
2. **知识过时（outdated knowledge）**
3. **缺乏透明、可追溯的推理过程（a lack of transparent, traceable reasoning processes）**

**Key Components of RAG（三个关键组件）**：

| # | 组件 | 说明 |
|---|---|---|
| 1 | **Retrieval（检索）** | 系统使用**语义相似度计算（semantic similarity calculations）**从外部知识库检索相关信息。这一步对**降低模型生成事实错误内容的可能性**至关重要 |
| 2 | **Generation（生成）** | 把**检索到的信息与用户查询结合**，生成更准确、上下文更相关的响应。该过程**同时利用 LLM 与外部知识源的长处** |
| 3 | **Augmentation（增强）** | 涉及**持续更新**与**集成领域特定信息**，确保 LLM **保持时效性**并能处理**广泛的查询** |

**RAG 的演进（Yunfan Gao, 2024）**：

| 阶段 | 特征 |
|---|---|
| **Naive RAG** | 初始阶段，特征是**直接的"检索-阅读"（retrieval-read）方式**；包含**基础索引、检索、生成**过程，但在**检索精度（retrieval precision）与生成相关性（generation relevance）**上存在局限 |
| **Advanced RAG** | 引入了**检索前（preretrieval）与检索后（postretrieval）优化**、**细粒度切分（fine-grained segmentation）**、以及**引入元数据（metadata）**以提升索引与检索质量 |
| **Modular RAG** | **最灵活、适应性最强的阶段**；包含各种**专用模块**来精炼检索与处理能力；支持**迭代式与自适应检索**，从而产生更复杂、更具上下文感知的响应 |

> [!note] 考点：RAG 三阶段演进的记忆法
> **Naive（能做）→ Advanced（做得准）→ Modular（能任意组装）。**
> 论文出处（原书脚注）：*Retrieval-Augmented Generation for Large Language Models: A Survey*，<https://arxiv.org/abs/2312.10997>

#### 4.3.2 Detailed Overview of Naive RAG, Advanced RAG, and Modular RAG（p122）

##### Naive RAG（p122）

**Overview**：最早的 RAG 实现，通过**简单的"检索-阅读"机制**从外部源引入额外知识来增强 LLM。三步：**indexing、retrieval、generation**（图 4-1）。

**Process（三步，每一步都是考点）**：

**1. Indexing（索引）**
- 来自**各种格式（PDF、HTML、Word 等）**的原始数据被**清洗并转换成统一的纯文本格式**；
- 文本被**切分成更小的 chunk**，以**适配 LLM 的上下文限制**；
- chunk 用**嵌入模型（embedding model）编码成向量表示**，并**存入向量数据库**。

**2. Retrieval（检索）**
- 收到用户查询后，系统**把查询转换成向量表示**；
- 系统计算**查询向量与已存储文本 chunk 向量之间的相似度分数**；
- 基于相似度分数**检索 top K 个最相关的 chunk**。

**3. Generation（生成）**
- 把**检索到的文档与用户查询组合成一个 prompt**；
- LLM 基于这个**扩展后的 prompt** 生成响应，**可能还会包含对话历史**以支持多轮对话。

**Challenges（三大挑战）**：

| 挑战 | 表现 |
|---|---|
| **Retrieval Precision（检索精度）** | 系统可能选中**错位（misaligned）或不相关的 chunk**，从而**遗漏关键信息** |
| **Generation Quality（生成质量）** | 模型仍可能产生[[幻觉]]，或生成**不相关、有偏见**的输出 |
| **Augmentation（增强）** | 集成检索到的信息可能导致**冗余（redundancy）、输出断裂（disjointed outputs）、或重复响应（repetitive responses）** |

> [!info] 建议复习原书图表：第 123 页 - 图 4-1
> 一句话概括：**Naive RAG 流程图**（Indexing → Retrieval → Generation 三段式）。
> 核心结论：**RAG 的本质是"把知识从参数里搬到检索里"**——索引阶段就把文档切成块并向量化，检索阶段只取 top K，**因此上下文窗口只需要装下 K 个 chunk，而不是整本知识库**。这就是 RAG 突破 token 上限的机制。

##### Advanced RAG（p124）

**Overview**：针对 Naive RAG 的局限引入**特定优化**；通过**检索前与检索后策略**、**优化索引技术**、**提升整体效率**来增强检索质量（图 4-2）。

**Improvements（改进）**

**1. Preretrieval Optimization（检索前优化）**

| 方向 | 具体手段 |
|---|---|
| **Indexing Enhancements（索引增强）** | **改进数据粒度（data granularity）**、**优化索引结构**、**添加元数据（metadata）**、**对齐优化（alignment optimization）**、**混合检索（mixed retrieval）** |
| **Query Optimization（查询优化）** | **查询重写（query rewriting）**、**查询转换（query transformation）**、**查询扩展（query expansion）**——让用户的查询更清晰、更适合检索任务 |

**2. Postretrieval Optimization（检索后优化）**

| 手段 | 说明 |
|---|---|
| **Re-ranking（重排序）** | 对检索到的信息**重新排序**，把**最相关的内容优先** |
| **Context Compression（上下文压缩）** | **挑选必要信息、突出关键片段**，以**避免信息过载**并聚焦关键细节 |

**Techniques（技术手段）**

| 技术 | 说明 |
|---|---|
| **Sliding Window Approach** | **细粒度切分**以改善索引 |
| **Metadata Utilization** | 添加**时间戳、作者、类别**等元数据，实现更精确的检索 |
| **Context Summarization** | 用**更小的语言模型**先对检索到的上下文做**摘要与压缩**，再喂给 LLM |

> [!note] 考点：Advanced RAG 的"前/后"分界
> **检索前 = 改索引 + 改查询**（让"找得到"）；**检索后 = 重排 + 压缩**（让"喂进去的更精简"）。
> [[上下文压缩]]直接对应第 4.2 节的 token 预算问题——**压缩是为了省 token**，逻辑闭环。

##### Modular RAG（p126）

**Overview**：超越 Naive 与 Advanced，提供**更强的适应性与通用性**；引入**新的专用模块**，并支持**跨组件的端到端训练**。

**Features —— New Modules（6 个新模块）**

| 模块 | 作用 |
|---|---|
| **Search Module** | 适配特定场景，实现**跨多种数据源的直接搜索** |
| **RAG-Fusion** | 使用**多查询（multiquery）策略**扩展用户查询，采用**并行向量搜索**与**智能重排序** |
| **Memory Module** | 创建**无界记忆池（unbounded memory pool）**来指导检索 |
| **Routing** | 为查询选择**最优路径**——无论是摘要、**特定数据库搜索**、还是**合并不同信息流** |
| **Predict Module** | 通过 **LLM 直接生成上下文**来**减少冗余** |
| **Task Adapter Module** | 让 RAG 适配**各种下游任务**：为**零样本输入**自动检索 prompt、通过**少样本查询生成**创建任务专属检索器 |

**Features —— New Patterns（4 种新模式）**

| 模式 | 说明 |
|---|---|
| **Rewrite-Retrieve-Read** | 利用 LLM 的能力，通过**重写模块**与 **LM 反馈机制**来精炼检索查询 |
| **Generate-Read** | 用 **LLM 生成的内容**替代传统检索 |
| **Recite-Read** | 强调**从模型权重中检索**，用于知识密集型任务 |
| **Hybrid Retrieval Strategies** | 集成**关键词、语义、向量**多种搜索，以适配多样查询 |

**Advantages（3 大优势）**

| 优势 | 说明 |
|---|---|
| **Flexibility（灵活性）** | 同时支持**顺序处理**与**集成式端到端训练**，允许**根据具体需求动态调整** |
| **Adaptability（适应性）** | 可与**微调（fine-tuning）或强化学习**等技术集成，提升 RAG 系统整体效能 |
| **Scalability（可扩展性）** | 模块化架构**易于扩展与集成新模块**，便于**持续改进**并适应新挑战 |

> [!question] 自测
> Naive / Advanced / Modular 三者的**核心区别**用一句话怎么答？
> → **Naive 固定三段式；Advanced 在检索前后加优化（重排/压缩/查询重写）；Modular 把每个环节都做成可替换模块并支持端到端训练。**

### 4.4 RAG in the Context of Private Data (Enterprise Context)（p128）

#### 4.4.1 Benefits of RAG in Enterprise Context（p128）

**7 大收益**（原书按"方面 + 子点"组织）：

| # | 收益 | 子点 |
|---|---|---|
| 1 | **增强信息准确性与相关性** | **专有数据接入**：把企业特定的专有数据集成进模型的响应，确保信息**准确且贴合组织独特需求**；**信息时效性**：通过动态检索最新数据，确保响应所用信息是**当前的**，规避预训练数据**过时或不相关**的陷阱 |
| 2 | **改进决策** | **上下文化响应**：把查询上下文与相关文档/数据点结合，给出**更全面、上下文更相关**的答案，让员工获得精确相关信息，从而改善决策流程；**全面分析**：能从多个来源检索并整合数据，形成**更整体的视角**，支持更彻底的分析与更明智的决策 |
| 3 | **可扩展性与效率** | **处理大数据量**：能高效处理大量数据，适合拥有海量数据集的企业；**能快速检索相关信息，且不受模型 token 上限或上下文窗口限制**；**减少人工投入**：自动化检索与生成过程，减少人工数据搜索与分析的需求，节省时间与资源 |
| 4 | **个性化与定制** | **定制响应**：利用特定企业数据生成高度个性化的响应，提升客户服务与内部支持；**适应性**：RAG 系统可**微调与定制**，以满足企业内**不同部门或用例**的独特需求 |
| 5 | **增强知识管理** | **知识留存**：与企业知识库集成，确保有价值的信息**易于检索、不会随时间丢失**；**改进培训与入职**：新员工可**即时获取相关信息与上下文**，改善培训与入职流程 |
| 6 | **成本效率** | **优化资源利用**：自动化数据检索与生成任务，优化人力资源使用，让员工**聚焦更高价值的工作**；**降低运营成本**：高效的信息检索在**收集与分析数据所需的时间与精力**上带来显著成本节约 |
| 7 | **增强协作** | **统一信息访问**：提供跨部门访问信息的统一平台，改善协作并确保所有团队成员访问**同一份最新数据**；**跨部门洞察**：整合多源数据，提供**对多个部门都有益的洞察** |

> [!note] 考点：第 3 条里的这句话是 RAG 的核心价值主张
> 原话：**"It can retrieve relevant information quickly without being limited by the model's token limits or context windows."**
> —— RAG **不受模型 token 上限或上下文窗口限制**。这是 4.2 节问题的直接答案。

#### 4.4.2 Challenges in Deploying RAG（p131）

**三大类挑战**（Accuracy / Relevancy / Privacy）：

| 类别 | 子类 | 具体表现 |
|---|---|---|
| **Issues with Accuracy** | **数据质量** | **数据不一致**：企业数据常来自不同来源与格式，导致不一致性，影响检索与生成的准确性；**信息过时**：内部数据库可能包含过时信息，导致不准确或不相关的响应 |
| | **模型局限** | [[幻觉]]：**即便用了 RAG**，LLM 仍可能生成看似合理但**事实错误**的信息，在关键企业应用中会很麻烦；**上下文误解**：模型可能**误解查询的上下文**，**尤其在专业领域**，导致响应不准确 |
| **Issues with Relevancy** | **查询理解** | **歧义查询**：企业查询常涉及复杂、**领域特定的语言**，可能有歧义，导致检索结果相关性低；**不完整查询**：用户提供的信息不完整，使 RAG 系统难以检索最相关数据 |
| | **文档相关性** | **数据噪声**：大量内部数据可能包含**不相关文档**，充斥搜索结果，降低检索信息的相关性；**冗余**：多个含相似信息的文档被同时检索，导致**冗余与低效** |
| | **上下文敏感性** | **动态上下文**：企业环境是动态的，上下文变化快，在这种流动环境中确保检索信息的相关性很具挑战；**用户特定相关性**：不同用户（角色/任务不同）需要不同信息，需要**个性化检索机制** |
| **Issues with Privacy** | **数据安全** | **机密信息**：企业处理敏感信息（**财务数据、员工个人资料**），必须防止未授权访问；**数据泄露**：把 RAG 与企业数据系统集成，**若未妥善保护会增加泄露风险** |
| | **合规** | **法规要求**：企业必须遵守 **GDPR、HIPAA** 等法规，这些法规强制要求严格的数据处理与隐私实践；**审计轨迹**：需维护**全面的数据访问与使用审计轨迹**以满足合规，但在 RAG 系统中可能很复杂 |
| | **用户隐私** | **匿名化**：确保个人数据在检索过程中被**匿名化**，在保护隐私的同时仍提供相关信息；**访问控制**：实施**健壮的访问控制**，确保只有授权人员能检索敏感信息 |

> [!warning] 易错点（也是反直觉点）
> **"有了 RAG 就没有幻觉"是错误的。** 原书明确：**"Even with RAG, LLMs can generate information that seems plausible but is factually incorrect"**。
> RAG **降低**幻觉概率，**不能消除**。这也是 4.4.3 要引入 **Human-in-the-Loop** 的原因。

#### 4.4.3 Mitigation Strategies（p134）

**4 类缓解策略**：

| # | 策略类别 | 具体手段 |
|---|---|---|
| 1 | **提升数据质量** | **数据清洗**：定期清洗与更新内部数据库，确保高质量、一致的数据；**自动化数据验证**：实施自动化工具，在数据进入 RAG 系统前**验证其完整性与准确性** |
| 2 | **增强模型准确性** | **领域特定训练**：用**领域特定数据微调 LLM**，提升在专业上下文中的理解与准确性；**Human-in-the-Loop**：在生成过程中**引入人工监督**来**验证与纠正模型输出** |
| 3 | **优化相关性** | **高级查询处理**：使用高级 NLP 技术更好地**理解与消歧**复杂查询；**相关性反馈**：实现让用户对检索信息**提供反馈**的机制，用于改进后续检索；**上下文感知检索**：开发能适应**变化的企业上下文与用户特定需求**的上下文感知检索模型 |
| 4 | **确保隐私与安全** | **数据加密**：对**传输中与静态（in transit and at rest）**数据加密；**访问控制与审计**：实施严格访问控制与**定期审计**以监控数据访问并确保合规；**隐私增强技术**：使用**差分隐私（differential privacy）**等技术，确保敏感信息在检索与生成过程中受保护；**合规管理**：建立**合规管理框架**，持续监控并强制执行法规要求 |

**Conclusion（p135）**：RAG 在利用私有企业数据上能力强大，但**解决准确性、相关性、隐私问题对其有效部署至关重要**。通过实施**健壮的数据管理、模型优化与隐私保护策略**，企业可以在保护关键信息资产的同时释放 RAG 的全部潜力。

### 4.5 RAG Pipelines（p136）

#### 4.5.1 What Is a RAG Pipeline?（p136）

**定义**：RAG 管线由**若干顺序阶段**组成，共同构成增强 LLM 性能的健壮框架。核心思想是**通过引入从外部知识源检索到的相关信息来增强 LLM 的生成能力**。

**三个主要步骤**：

| 步骤 | 说明 |
|---|---|
| **1. Retrieval** | 管线从**外部数据库或知识源**检索**相关文档或信息块**；通常用**基于语义相似度的向量搜索**，确保检索到的信息**与查询的上下文和内容高度匹配** |
| **2. Generation** | 检索到相关信息后，把它**与原始查询组合成一个综合 prompt**；该 prompt 被喂给生成模型（如 **GPT-3 或 GPT-4**），产出的响应**同时利用其预训练知识与检索到的上下文** |
| **3. Integration** | 最后一步把**生成的响应与检索到的信息整合**，产出**连贯且上下文准确的答案**；此步骤可能包含额外处理，如**对检索文档重排序、过滤无关信息、或微调生成模型**以对齐任务特定要求 |

**Advantages of RAG Pipelines（4 条）**：

| 优势 | 说明 |
|---|---|
| **Enhanced Accuracy** | 利用外部知识源显著提升生成响应的准确性，**降低幻觉与错误信息的可能性** |
| **Contextual Relevance** | 检索组件确保生成所用信息**与查询高度相关**，产出上下文更贴切的响应 |
| **Up-to-Date Information** | 能访问外部来源的最新信息，适合需要**当前与动态知识**的任务 |
| **Flexibility and Adaptability** | **模块化特性**让 RAG 管线易于集成**不同的检索与生成模型**，可针对各种应用与领域定制 |

**Applications of RAG Pipelines（4 类）**：

| 应用 | 说明 |
|---|---|
| **Question Answering（问答）** | 通过从大型知识库检索相关信息，为复杂查询提供**精确答案** |
| **Document Summarization（文档摘要）** | 通过整合从文本中检索出的**关键要点**，生成长文档的简明摘要 |
| **Interactive Dialogues（交互式对话）** | 为对话代理与 chatbot **提供相关信息**，产出**更引人入胜、信息量更大**的对话 |
| **Research and Content Creation（研究与内容创作）** | 为研究人员与内容创作者**按需提供准确且上下文相关的信息** |

#### 4.5.2 RAG Pipelines: From Simple to Complex（p138）

**三级复杂度对比（本章最重要的对比表之一）**：

| 级别 | Components（组件） | Process（流程） | Example Use Case |
|---|---|---|---|
| **Basic RAG Pipeline**<br>（基础） | **Prompt Creation**：基于用户输入生成简单 prompt<br>**Retrieval System**：**基础关键词搜索**，从**预定义数据集**检索文档<br>**Generation Model**：语言模型（如 **GPT-3**）使用检索到的文档与初始 prompt 生成响应 | 1. 用户输入查询<br>2. **关键词搜索**（在固定数据集上）<br>3. **基于关键词匹配**检索文档<br>4. 生成响应 | **客服 FAQ**：把常见问题与既有答案匹配 |
| **Intermediate RAG Pipeline**<br>（中级） | **Advanced Query Processing**：用 **NER（命名实体识别）**、**词性标注（POS tagging）**等 NLP 技术增强查询<br>**Vector Search**：向量数据库（如 **FAISS**）基于**语义相似度**而非关键词检索文档<br>**Contextual Response Generation**：生成模型**同时考虑**用户查询与检索到的文档，产出更连贯的响应 | 1. 用户输入查询<br>2. **查询增强**：NLP 技术处理查询、**抽取关键实体与上下文**<br>3. **语义搜索**：在向量库中执行<br>4. 检索**语义相似度高**的文档<br>5. 生成响应（用查询 + 文档） | **技术支持**：需要理解用户查询中的**具体细节与上下文**，并与相关文档匹配 |
| **Advanced RAG Pipeline**<br>（高级） | **Complex Query Understanding**：用**深度学习模型**理解查询，能处理**歧义与不完整**查询<br>**Hybrid Retrieval System**：组合**关键词搜索 + 语义搜索 + 领域特定数据库**做全面检索<br>**Context-Aware Generation**：纳入**用户历史、上下文与个性化**<br>**Feedback Loop**：从用户反馈**持续学习**以改进检索与生成 | 1. 用户输入查询<br>2. **高级查询处理**：深度学习模型理解**意图、上下文、实体**<br>3. **混合搜索**：跨多数据库同时做关键词与语义搜索<br>4. **文档检索**：来自**多种来源**的多样化文档被检索并**按相关性排序**<br>5. **上下文整合**：把用户历史与当前上下文整合进生成<br>6. **响应生成**：生成**个性化、上下文感知**的响应<br>7. **反馈纳入**：用户反馈用于精炼未来响应并改进系统 | **企业个性化虚拟助手**：需理解复杂查询、整合多数据源、并基于用户历史与偏好提供定制响应 |

**Summary（p141-142）**：
- **Basic** —— 适合**复杂度有限的直接应用**，依赖关键词搜索与简单 prompt 生成；
- **Intermediate** —— 用**语义搜索与更好的查询处理**增强检索，适合**更细致、上下文敏感**的应用；
- **Advanced** —— 纳入**深度学习、混合检索、个性化**，适合**复杂、动态**且需要高度相关与定制响应的环境。

> [!info] 建议复习原书图表：第 123 / 125 页 - 图 4-1 / 图 4-2
> 一句话概括：图 4-1 是 **Naive RAG**（索引→检索→生成）；图 4-2 是 **Advanced RAG**（多了检索前优化与检索后优化两个环节）。
> 核心结论：**Advanced 相对 Naive 多出来的，正是"检索前改查询/索引"与"检索后重排/压缩"这两块**——所有工程优化都集中在这两处，而不是在生成环节。

### 4.6 RAG with Spring AI（p142）

#### 4.6.1 Introduction（p142）

**Spring AI 把 RAG 明确划分为两个阶段**（这是本章最核心的架构观）：

```
阶段一：ETL（Extract, Transform, Load）—— 离线
阶段二：Query（Chat）—— 在线
```

**ETL Process（三步）**：

| 步骤 | 说明 |
|---|---|
| **Reading Documents** | 从**各种来源**收集并加载文档 |
| **Transforming Documents** | 把文档**切分（splitting）与分块（chunking）**成**可管理的片段** |
| **Writing to the Vector Store** | 把这些 chunk **编码成向量表示**并**存入向量数据库** |

> [!note] 考点：ETL 是**离线**的
> 原话：**"This ETL process is typically performed offline, separate from the query process, ensuring that the data is preprocessed and ready for efficient retrieval."**
> **ETL 与查询过程分离、离线执行**——这意味着**向量库的更新有滞后**，实时性要求高的场景要额外设计（原书未展开）。

**Query Process（三步）**：

| 步骤 | 说明 |
|---|---|
| **User Input** | 通过 prompt 接收用户查询 |
| **Combining with Relevant Embeddings** | 基于查询从向量库中**检索相关文档 chunk** |
| **Generating Response** | 把组合后的 prompt 提交给 LLM，生成**上下文准确且相关**的响应 |

> [!note] 关键结论
> 原书明确：**"This method aligns with the principles of Naive RAG"** —— Spring AI 的这套实现**对齐的是 Naive RAG 的原则**，即"简单但有效"。
> **Spring AI 给的是 Naive RAG 的开箱实现**；要做 Advanced/Modular，需要在其基础上自行加模块（重排、查询重写等）。

> [!info] 建议复习原书图表：第 144 页 - 图 4-3
> 一句话概括：**Spring AI 对 Naive RAG 的实现示意图**。
> 核心结论：**通过清晰分离 ETL 与 Query 两个阶段，Spring AI 让开发者能分别优化每一步**——ETL 侧可调切分策略与元数据，Query 侧可调检索与 prompt 模板。

#### 4.6.2 Let's Code（p144）

**Prerequisites（前置条件，5 项）**：

| # | 项目 | 说明 |
|---|---|---|
| 1 | **Postgres Database with pgvector** | 安装配置见 <https://github.com/pgvector/pgvector> |
| 2 | **OpenAI API Key** | 需要一个有效的 API key |
| 3 | **Spring CLI** | 安装说明见 <https://docs.spring.io/spring-cli/reference/installation.html> |
| 4 | **Latest JDK 17 and Above** | 需安装最新版 JDK（脚注：**Spring Boot 3.x 只支持 Java 17 及以上**，见 Spring Boot 3.0 Release Notes） |
| 5 | **Project Repository** | 克隆 <https://github.com/banup-kubeforce/health-rag.git> |

**Creating a Project（一行生成）**（Listing 4-1）：

```bash
spring boot new  -- from ai-rag  -- name <name of your project>
```

> 执行输出见图 4-4，生成的工程结构见图 4-5。
> **生成后需要自行修改**：**包名（package name）、prompts、data**。

**Customizing the Code（定制 5 步）**：

**1）配置文件**

Postgres 数据源（Listing 4-2）：

```yaml
datasource:
    url: jdbc:postgresql://localhost:5432/vector_store
    username: postgres
    password: postgres
```

Redis 向量库（Listing 4-3）：

```properties
spring.ai.vectorstore.redis.uri=<your redis instance uri>
spring.ai.vectorstore.redis.index=<your index name>
spring.ai.vectorstore.redis.prefix=<your prefix>
```

> [!note] 考点：三个关键值
> - JDBC URL：**`jdbc:postgresql://localhost:5432/vector_store`**（库名 **`vector_store`**，端口 **5432**）
> - 默认账号密码示例：`postgres` / `postgres`
> - Redis 向量库三个配置项：**`uri` / `index` / `prefix`**
> 原书提醒：**"You can change the pgvector store to the vector store of your choice."** —— 换向量库只需改 starter 与配置。

**2）加数据（PDF）**
- 样例代码里有 **`Medicaid-wa-faqs.pdf`**（关于一家叫 **Carina** 的医疗科技公司）；
- **可以用任意 PDF**；作者的例子是下载 **CVS 的年报 PDF** 并对它做查询。

**3）修改 Prompt 模板**
- 默认 prompt 模板文件是 **`system-stuff.st`**（图 4-6）；
- 若想用 CVS 的信息，把 CVS 的资料复制粘贴进 **data 文件夹**。

**4）运行 Spring Boot 应用**
- 启动应用，用 Postman 调用 **`/data/load`** 端点（图 4-7）→ **把数据加载进向量数据库**；
- 到 **Postgres admin console** 验证数据已入库（图 4-8，**pgAdmin 查看 `vector_store` 表内容**）。

**5）运行查询**
- GET **`http://localhost:8080/qa`**（图 4-9）；
- 带参数：`localhost:8080/qa?question="Who is the CEO of CVS"`（图 4-10）。

> [!warning] 重要观察（原书诚实披露，值得记）
> 原话：**"While the model can answer obvious questions, it may not handle more complex queries perfectly (e.g., 'Who is Roger N. Farah?')."**
> **模型能回答明显的问题，但对更复杂的查询处理得并不完美**（例如"Roger N. Farah 是谁？"）。
> **这是 Naive RAG 的典型局限**（检索精度不足）——不要以为上了 RAG 就万事大吉，呼应 4.4.2 的"Retrieval Precision"挑战。

**Deep Dive into the Generated Code**

**1）Dependencies（依赖）**

POM.xml 基础（Listing 4-4）：

```xml
<artifactId>healthrag</artifactId>
      <version>0.0.1-SNAPSHOT</version>
      <name>healthrag</name>
      <description>Simple AI Application using OpenAPI Service for RAG</description>
      <properties>
            <java.version>17</java.version>
      </properties>
...
<dependency>
<groupId>org.springframework.ai</groupId>
<artifactId>spring-ai-bom</artifactId>
<version>0.8.1</version>
<type>pom</type>
<scope>import</scope>
</dependency>
```

额外依赖（Listing 4-5，**OpenAI + pgvector + PDF 文档读取器**）：

```xml
<dependency>
<groupId>org.springframework.ai</groupId>
<artifactId>spring-ai-openai-spring-boot-starter</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.ai</groupId>
<artifactId>spring-ai-pgvector-store-spring-boot-starter</artifactId>
</dependency>
<dependency>
<groupId>org.springframework.ai</groupId>
<artifactId>spring-ai-pdf-document-reader</artifactId>
</dependency>
```

> [!note] 考点：三个 starter 的作用（一一对应 RAG 三件事）
> | starter | 负责 |
> |---|---|
> | `spring-ai-openai-spring-boot-starter` | **LLM**（对话 + 嵌入） |
> | `spring-ai-pgvector-store-spring-boot-starter` | **向量库**（存储与相似度检索） |
> | `spring-ai-pdf-document-reader` | **ETL 的 Extract**（读 PDF） |
> **Java 版本：17**（`<java.version>17</java.version>`），BOM 版本 **0.8.1**。

**2）Relevant Code from GitHub**

> [!note] 原书说明
> Spring CLI 从 GitHub 拉下来的代码里，Spring 团队还加入了一些处理 **prompt templates、`VectorStoreRetriever`** 等高级方法的代码，**本书只讨论最关键的部分**——原书明确说"这些代码位就足以跑起来"。

###### 2.1 Data Handlers（p153）

> 有两个类负责处理数据：**`DataLoadingService`** 与 **`DataController`**。

###### 2.1.1 DataLoadingService（p154）

**职责**：把**指定 PDF 文档**的数据加载进 **`VectorStore`**（Listing 4-6）：

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.reader.ExtractedTextFormatter;
import org.springframework.ai.reader.pdf.PagePdfDocumentReader;
import org.springframework.ai.reader.pdf.config.PdfDocumentReaderConfig;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;
import org.springframework.util.Assert;
@Service
public class DataLoadingService {
      private static final Logger logger = LoggerFactory.getLogger(DataLoadingService.class);
      @Value("classpath:/data/CVS-Health-2023-Annual-Report.pdf")
      private Resource pdfResource;
      private final VectorStore vectorStore;
      @Autowired
      public DataLoadingService(VectorStore vectorStore) {
            Assert.notNull(vectorStore, "VectorStore must not be null.");
            this.vectorStore = vectorStore;
      }
      public void load() {
            PagePdfDocumentReader pdfReader = new PagePdfDocumentReader(this.pdfResource,
                        PdfDocumentReaderConfig.builder()
                              .withPageExtractedTextFormatter(ExtractedTextFormatter.builder()
                                    .withNumberOfBottomTextLinesToDelete(3)
                                    .withNumberOfTopPagesToSkipBeforeDelete(1)
                                    .build())
                              .withPagesPerDocument(1)
                              .build());
            var tokenTextSplitter = new TokenTextSplitter();
            logger.info(
                        "Parsing document, splitting, creating embeddings and storing in vector store...  this will take a while.");
            this.vectorStore.accept(tokenTextSplitter.apply(pdfReader.get()));
            logger.info("Done parsing document, splitting, creating embeddings and storing in vector store");
      }
}
```

**逐段拆解（原书 p156-158 的解释，表格化）**：

| 部分 | 作用 |
|---|---|
| **Imports** | 日志（SLF4J `Logger` / `LoggerFactory`）、PDF 读取（`PagePdfDocumentReader`、`PdfDocumentReaderConfig`）、文本处理（`TokenTextSplitter`）、Spring 组件（`@Autowired`、`@Value`、`Resource`、`@Service`） |
| **`@Service`** | 把 `DataLoadingService` 标记为服务组件，**会被自动检测并注册为 Spring bean** |
| **Logger 声明** | `private static final Logger logger`，用 **SLF4J** 记录与该服务相关的消息 |
| **字段声明** | `pdfResource` 用 **`@Value`** 注入 classpath 资源：**`classpath:/data/CVS-Health-2023-Annual-Report.pdf`** |
| **构造器** | 用**构造器注入（`@Autowired`）**注入 `VectorStore` 实例，并用 **`Assert.notNull(vectorStore, "VectorStore must not be null.")`** 确保依赖非空 |
| **方法 `load()`** | 见下 |

**`load()` 方法内部的 5 步**：

1. 创建 **`PagePdfDocumentReader`**（`pdfReader`）读取 `pdfResource` 指定的 PDF，并**配置文本抽取方式（跳页、删行等）**；
2. 初始化 **`TokenTextSplitter`**（`tokenTextSplitter`），把抽取出的文本**切分成 token**；
3. 打 info 日志，标记解析与嵌入过程开始；
4. **把 `tokenTextSplitter` 应用到 `pdfReader.get()` 抽取的数据上，并存入 `vectorStore`**；
5. 打日志标记加载完成。

> [!note] 核心考点：`PdfDocumentReaderConfig` 的三个参数（原样记忆）
> | 配置 | 值 | 含义 |
> |---|---|---|
> | `withNumberOfBottomTextLinesToDelete` | **3** | 删除每页**底部 3 行**文本（通常是页脚/页码） |
> | `withNumberOfTopPagesToSkipBeforeDelete` | **1** | **跳过前 1 页**之后再执行删除（封面/首页通常格式特殊） |
> | `withPagesPerDocument` | **1** | **每个 Document 对应 1 页** |
>
> **为什么这么做**：PDF 的页眉页脚是**噪声**，会污染嵌入质量（呼应 4.4.2 的"Noise in Data"）。**ETL 阶段去噪是提升 RAG 质量最便宜的手段。**

> [!note] 核心考点：`vectorStore.accept(tokenTextSplitter.apply(pdfReader.get()))`
> 这一行是**整个 ETL 的浓缩**：
> `pdfReader.get()`（Extract：读 PDF → `List<Document>`）→ `tokenTextSplitter.apply(...)`（Transform：切分成 token 级 chunk）→ `vectorStore.accept(...)`（Load：写入向量库，**内部会调用嵌入模型生成向量**）。
> **三个动作一条链式调用完成**——这就是 Spring AI 的 ETL 框架。

###### 2.1.2 DataController（p158）

**职责**：暴露**加载、计数、删除**数据的端点（Listing 4-7）：

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.bind.annotation.*;
@RestController
@RequestMapping("/data")
public class DataController {
      private final DataLoadingService dataLoadingService;
      private final JdbcTemplate jdbcTemplate;
      @Autowired
      public DataController(DataLoadingService dataLoadingService, JdbcTemplate jdbcTemplate) {
            this.dataLoadingService = dataLoadingService;
            this.jdbcTemplate = jdbcTemplate;
      }
      @PostMapping("/load")
      public ResponseEntity<String> load() {
            try {
                  this.dataLoadingService.load();
                  return ResponseEntity.ok("Data loaded successfully!");
            }
            catch (Exception e) {
                  return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                        .body("An error occurred while loading data: " + e.getMessage());
            }
      }
      @GetMapping("/count")
      public int count() {
            String sql = "SELECT COUNT(*) FROM vector_store";
            return jdbcTemplate.queryForObject(sql, Integer.class);
      }
      @PostMapping("/delete")
      public void delete() {
            String sql = "DELETE FROM vector_store";
            jdbcTemplate.update(sql);
      }
      @ExceptionHandler(Exception.class)
      public ResponseEntity<String> handleException(Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                  .body("An error occurred in the controller: " + e.getMessage());
      }
}
```

**三个端点一览**：

| 端点 | 方法 | SQL / 动作 | 返回 |
|---|---|---|---|
| **`/data/load`** | **POST** | 调 `dataLoadingService.load()` | 成功 → **200 OK** + `"Data loaded successfully!"`；异常 → **500** + `"An error occurred while loading data: " + e.getMessage()` |
| **`/data/count`** | **GET** | `SELECT COUNT(*) FROM vector_store`（用 `jdbcTemplate.queryForObject`） | **int** 记录数 |
| **`/data/delete`** | **POST** | `DELETE FROM vector_store`（用 `jdbcTemplate.update`） | void |

> [!note] 考点：为什么这里直接用 `JdbcTemplate` 写裸 SQL？
> 因为 **`VectorStore` 抽象只提供了 `add` / `accept` / `similaritySearch` 这类语义操作**，**没有"清空表""统计行数"这种运维操作**。
> **所以运维端点绕过 `VectorStore`，直接用 `JdbcTemplate` 打底层 `vector_store` 表。**
> 代价：**代码与 pgvector 的表结构耦合**（表名 `vector_store` 写死），换向量库这两个端点就得改。**这是抽象泄漏的典型例子。**

> [!warning] 易错点：`/data/delete` 是**全表删除**且无确认
> `DELETE FROM vector_store` **不带 WHERE 条件**，会**清空整个向量库**。生产环境必须加防护（原书未做）。

###### 2.2 Prompt Handlers（p163）

###### 2.2.1 QAController（p163）

**职责**：暴露**对 LLM 做问答**的端点（Listing 4-8）：

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import java.util.LinkedHashMap;
import java.util.Map;
@RestController
@RequestMapping("/qa")
public class QAController {
      private final QAService qaService;
      @Autowired
      public QAController(QAService qaService) {
            this.qaService = qaService;
      }
      @GetMapping
      public Map completion(
                  @RequestParam(value = "question", defaultValue = "What is the purpose of CVS?") String question,
                  @RequestParam(value = "stuffit", defaultValue = "true") boolean stuffit) {
            String answer = this.qaService.generate(question, stuffit);
            Map map = new LinkedHashMap();
            map.put("question", question);
            map.put("answer", answer);
            return map;
      }
}
```

| 要素 | 值 |
|---|---|
| 端点 | **GET `/qa`** |
| 参数 `question` | 默认值 **`"What is the purpose of CVS?"`** |
| 参数 `stuffit` | **boolean**，默认值 **`true`** |
| 返回 | `LinkedHashMap`，含 **`question`** 与 **`answer`** 两个 key（由 `@RestController` 自动序列化为 JSON） |

> [!note] 考点：`stuffit` 这个参数名
> "stuff it" 直译是"把东西塞进去"——**指的正是把检索到的文档"塞进" system prompt**。
> **`stuffit = true` → 走 RAG（塞上下文）；`stuffit = false` → 走普通 prompt（不塞）。**
> 这是一个**天然的 A/B 开关**：同一个问题用两种模式问一遍，就能直观看到 RAG 带来的差异。**这是本章最有教学价值的设计。**

###### 2.2.2 QAService（p166）

**职责**：**RAG 的核心逻辑**——接收 prompt，从向量库检索，组装 system message，调 LLM 返回（Listing 4-9）：

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.ChatClient;
import org.springframework.ai.chat.ChatResponse;
import org.springframework.ai.chat.prompt.SystemPromptTemplate;
import org.springframework.ai.chat.messages.Message;
import org.springframework.ai.chat.messages.UserMessage;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;
@Service
public class QAService {
    private static final Logger logger = LoggerFactory.getLogger(QAService.class);
    @Value("classpath:/prompts/system-qa.st")
    private Resource qaSystemPromptResource;
    @Value("classpath:/prompts/system-chatbot.st")
    private Resource chatbotSystemPromptResource;
    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    @Autowired
    public QAService(ChatClient chatClient, VectorStore vectorStore) {
        this.chatClient = chatClient;
        this.vectorStore = vectorStore;
    }
    public String generate(String message, boolean stuffit) {
        Message systemMessage = getSystemMessage(message, stuffit);
        UserMessage userMessage = new UserMessage(message);
        Prompt prompt = new Prompt(List.of(systemMessage, userMessage));
        logger.info("Asking AI model to reply to question.");
        ChatResponse chatResponse = chatClient.call(prompt);
        logger.info("AI responded.");
        return chatResponse.getResult().getOutput().getContent();
    }
    private Message getSystemMessage(String query, boolean stuffit) {
        if (stuffit) {
            logger.info("Retrieving relevant documents");
            List<Document> similarDocuments = vectorStore.similaritySearch(query);
            logger.info(String.format("Found %s relevant documents.", similarDocuments.size()));
            String documents = similarDocuments.stream().map(entry -> entry.getContent()).collect(Collectors.joining("\n"));
            SystemPromptTemplate systemPromptTemplate = new SystemPromptTemplate(this.qaSystemPromptResource);
            return systemPromptTemplate.createMessage(Map.of("documents", documents));
        } else {
            logger.info("Not stuffing the prompt, using generic prompt");
            return new SystemPromptTemplate(this.chatbotSystemPromptResource).createMessage();
        }
    }
}
```

**两个 prompt 资源**：

| 字段 | classpath 路径 | 用途 |
|---|---|---|
| `qaSystemPromptResource` | **`classpath:/prompts/system-qa.st`** | **RAG 模式**的 system prompt（含 `{documents}` 占位符） |
| `chatbotSystemPromptResource` | **`classpath:/prompts/system-chatbot.st`** | **普通模式**的通用 system prompt |

**`generate(String message, boolean stuffit)` 六步**：
1. 用 `getSystemMessage(message, stuffit)` 得到 **systemMessage**；
2. 用 `new UserMessage(message)` 构造**用户消息**；
3. 用 **`new Prompt(List.of(systemMessage, userMessage))`** 组装 prompt（**system + user 两条消息**，呼应 3.2.4 的 roles）；
4. 打日志 `"Asking AI model to reply to question."`；
5. **`chatClient.call(prompt)`** 得到 `ChatResponse`；
6. 返回 **`chatResponse.getResult().getOutput().getContent()`**。

**`getSystemMessage(String query, boolean stuffit)` 分支逻辑（本章最关键的 20 行）**：

| `stuffit` | 行为 |
|---|---|
| **true（RAG 模式）** | ① 日志 `"Retrieving relevant documents"`；② **`vectorStore.similaritySearch(query)`** 检索相似文档；③ 日志 `String.format("Found %s relevant documents.", similarDocuments.size())`；④ 用 **`Collectors.joining("\n")`** 把所有文档的 `getContent()` 拼成一个字符串 `documents`；⑤ 用 **`SystemPromptTemplate(qaSystemPromptResource)`** 创建模板，`createMessage(Map.of("documents", documents))` 把文档塞进 `{documents}` 占位符 |
| **false（普通模式）** | ① 日志 `"Not stuffing the prompt, using generic prompt"`；② **`new SystemPromptTemplate(chatbotSystemPromptResource).createMessage()`**——**不传任何参数**，直接用通用模板 |

> [!note] 核心考点：`SystemPromptTemplate` vs `PromptTemplate`
> 第 3 章用的是 **`PromptTemplate`**（普通 prompt）；第 4 章 RAG 用的是 **`SystemPromptTemplate`**——因为**要把检索到的文档放进 system 角色**，而不是 user 角色。
> **设计含义：把"知识/上下文"放进 system message，把"用户问题"放进 user message**——这是 RAG 的标准消息布局。

> [!warning] 易错点：`similaritySearch(query)` 的默认 K 与拼接风险
> 代码中 **`vectorStore.similaritySearch(query)` 没有显式指定 topK**，用的是**默认值**。
> 且所有文档用 **`joining("\n")`** 无脑拼接，**没有任何长度控制**——如果检索到的文档很长，**很容易再次撑爆上下文窗口**（回到 4.2 的问题）。
> **本书示例没有做上下文压缩**（4.3.2 里提到的 Context Compression 在本例中未实现）。**这是 Naive RAG 实现与 Advanced RAG 之间的差距所在。**

### 4.7 Ingesting Structured Data with Spring AI（p172）

#### 4.7.1 Introduction（p172）

- 4.6 处理的是 **PDF（非结构化数据）**；本节处理 **JSON 文件（结构化数据）**。
- **摄取/ETL 流程与 PDF 类似，但嵌入的创建方式略有不同**。
- 示例数据：**`bikes.json`**，地址 <https://github.com/banup-kubeforce/health-rag/blob/main/src/main/resources/data/bikes.json>
- **`bikes.json` 包含的字段**：**`name`、`shortDescription`、`description`、`price`、`tags`**

> [!warning] 原文矛盾（显式标注）
> 4.7.1 开头说 **"In Section 4.5, we explored how to ingest a PDF"**（我们在 4.5 节探讨了如何摄取 PDF）。
> 但 **PDF 摄取的实际代码在 4.6 节（4.6.2 Let's Code）**，4.5 节讲的是 **RAG Pipelines 的概念与分级**，**没有任何摄取代码**。
> **此处应为"Section 4.6"，原书章节引用有误。**

#### 4.7.2 Let's Code（p173）

**在 4.6 代码基础上做两处修改**：

**1）给 `DataLoadingService` 加 `loadJson` 方法**（Listing 4-10）：

```java
public void loadJson() {
    // read json file
    JsonReader jsonReader = new JsonReader(bikesResouce, new ProductMetadataGenerator(),
          "name","shortDescription", "description", "price","tags");
    // create document object
    List<Document> documents = jsonReader.get();
    // add to vectorstore
    vectorStore.add(documents);
}
```

**三步解释（原书 p174）**：

| 步骤 | 说明 |
|---|---|
| **1. 初始化 JSON Reader** | 用**资源（指向 JSON 文件）**、**元数据生成器（`ProductMetadataGenerator`）**、以及**要抽取的 key 列表**来初始化 `JsonReader` |
| **2. 读取并处理 JSON 数据** | 调用 `JsonReader` 的 **`get`** 方法读取并处理 JSON；`ProductMetadataGenerator` 用于**抽取并格式化** JSON 数据中的特定字段（**name、shortDescription、description、price、tags**） |
| **3. 存储处理后的数据** | 处理后的数据（现在是一组 **`Document` 对象**）被 **`vectorStore.add(documents)`** 加入向量库，以便后续高效检索与查询 |

> [!warning] 原文笔误（如实标注）
> Listing 4-10 的**标题写作 "loadJson() menthod"**（`menthod` 应为 **`method`**）；
> 且代码中字段名写作 **`bikesResouce`**（应为 **`bikesResource`**）。**原文存在拼写错误，照抄前请自行修正。**

**2）新增 `ProductMetadataGenerator` 类**（Listing 4-11）：

```java
import org.springframework.ai.reader.JsonMetadataGenerator;
import java.util.Map;
public class ProductMetadataGenerator implements JsonMetadataGenerator {
    @Override
    public Map<String, Object> generate(Map<String, Object> jsonMap) {
        return Map.of("name", jsonMap.get("name"),
                "shortDescription", jsonMap.get("shortDescription"));
    }
}
```

**作用**：从**类 JSON 的 map 结构**中**抽取特定元数据**。当 `generate` 方法被调用时，它创建一个**只含 `name` 与 `shortDescription`** 的新 map。适用于**需要抽取并可能转换 JSON 对象中某些字段**以做进一步处理或存储的场景。

> [!note] 考点：ETL 里 `vectorStore.add()` vs `vectorStore.accept()`
> - **PDF 路径**：`vectorStore.accept(tokenTextSplitter.apply(pdfReader.get()))` —— **先切分再写入**；
> - **JSON 路径**：`vectorStore.add(documents)` —— **直接写入，没有切分**。
> **原因**：JSON 的每条记录本身就是一个**天然的、已经很小的 chunk**（一行 JSON = 一个产品），**不需要 `TokenTextSplitter` 再切**。
> **判断标准：数据是否已经是"适合嵌入的小块"——是则 `add`，否则先切分再 `accept`。**

**验证与查询三步**：
1. 克隆 <https://github.com/banup-kubeforce/health-rag>，运行项目，**用 Postman 调用 `loadJson`**（图 4-11）；
2. 加载成功后，**在 Postgres 中验证向量表**（图 4-12，**pgAdmin 查看 `vector_store` 表内容**）；
3. 数据进向量库后，就可以**开始与 LLM 的 prompt 会话**（图 4-13，Postman 展示提问结果）。

### 4.8 Conclusion（p178）

**本章回顾**（原书自述，六段）：
1. 深入探讨了 **Spring AI 与 RAG** 的复杂性；
2. 从**对 LLM 的 token 上限与上下文窗口的基本理解**出发，看清这些约束如何影响模型的处理与理解能力；
3. 深入 RAG 概念，理解其**从 Naive → Advanced → Modular 的演进**，突出每一阶段的增强与优化；
4. 讨论 RAG 在**私有企业数据**场景的实现，强调**信息准确性提升、决策改进、可扩展性、个性化、成本效率**等收益；同时处理**准确性、相关性、隐私**方面的挑战并给出缓解策略；
5. 概述 RAG 管线**从简单到复杂**的结构与收益，展示其在各种场景中的应用，包含 **basic / intermediate / advanced** 三级管线；
6. 通过 **ETL 与 query 两个过程**演示了用 Spring AI 实战 RAG，涵盖**项目搭建、数据源配置、prompt 模板改造**；用 **PDF（非结构化）** 摄取示例说明查询之便捷；最后一节转向用 **`bikes.json`（结构化 JSON）** 摄取。

> [!question] 第 4 章自测
> 1. RAG 是**为了解决 LLM 的哪三个问题**而提出的？（→ 幻觉、知识过时、缺乏透明可追溯推理）
> 2. **token limit 与 context window 的区别**（三个维度）？
> 3. 表 4-1 中 **GPT-4 / GPT-4o / Claude-2 / LLaMA 3.1 / Gemini 1.5** 的上下文窗口分别是多少？
> 4. RAG 的**三个关键组件**？（→ Retrieval / Generation / Augmentation）
> 5. **Naive RAG 的三步**是什么？每步做什么？
> 6. Advanced RAG 的**检索前 / 检索后**优化各包含什么？
> 7. Modular RAG 的 **6 个新模块**和 **4 种新模式**能列出吗？
> 8. 企业部署 RAG 的**三大类挑战**（Accuracy / Relevancy / Privacy）各含哪些子项？
> 9. Spring AI 把 RAG 分成**哪两个阶段**？ETL 的三步是什么？
> 10. `DataLoadingService` 中 `PdfDocumentReaderConfig` 的**三个参数值**？（→ 删底部 3 行、跳前 1 页、每文档 1 页）
> 11. `/qa` 端点的**两个参数及其默认值**？（→ `question` 默认 "What is the purpose of CVS?"、`stuffit` 默认 true）
> 12. `stuffit=true` 与 `false` 分别走哪个 prompt 资源文件？
> 13. PDF 摄取与 JSON 摄取在 **`VectorStore` 调用上的差异**？（→ `accept(splitter.apply(...))` vs `add(documents)`）
> 14. 三个 Spring AI starter 分别负责什么？

---

## 第 5 章 Conversational AI with Spring AI（p181）

> [!abstract] 本章主线
> 第 5 章把第 4 章的 RAG 引擎**包上一层"对话"外壳**，并逐级加码提示技术：
> **13 种 prompting 类型**（5.2）→ **做一个能跑的聊天界面**（5.3，Node.js 前端 + Spring AI 后端）→ **加对话历史**（5.4）→ **加思维链 CoT**（5.5）→ **加 ReACT**（5.6）。
>
> 本章的**架构特色**：**前端是 Node.js/Express，后端是 Spring Boot + Spring AI**。
> 三个后端端点一一对应三种模式：**`/qahist`（带历史）→ `/qacot`（思维链）→ `/qareact`（ReACT）**。
> **同一个 `ConversationRequest`（question / stuffit / history）贯穿三种模式**——这是理解本章代码的关键。

> [!tip] 本章定位
> 复习优先级：**5.4（对话历史）> 5.5（CoT）> 5.6（ReACT）> 5.2（13 种 prompting，纯记忆）> 5.3（脚手架）**。
> 5.2 的表 5-1 是**极好的速查表**，建议原样背下来（面试/方案设计都能直接用）。

### 5.1 Introduction（p181）

**传统 chatbot 的痛点**（为什么需要 Conversational AI）：

| 痛点 | 表现 |
|---|---|
| 规则驱动 | 许多企业与组织依赖**基础 chatbot** 做客户交互，但这类**简单规则系统常常力有不逮** |
| 理解有限、响应僵硬 | 让用户感到挫败 |
| 三大能力缺失 | 难以**理解上下文**、难以**处理复杂查询**、难以**进行细致（nuanced）对话** |
| 结果 | 客户感觉**没被听见、不满意** |

**Conversational AI 的 5 项关键改进**：

| # | 改进 | 说明 |
|---|---|---|
| 1 | **上下文理解（Contextual Understanding）** | 能**把握语言的细微差别**并**在整段对话中保持上下文**，带来更连贯、更相关的交互 |
| 2 | **自适应学习（Adaptive Learning）** | 能从交互中**学习**，随时间**持续改进其响应与理解** |
| 3 | **情绪智能（Emotional Intelligence）** | 能**检测情绪与语气**，从而给出**更有同理心、更得体**的响应 |
| 4 | **多轮对话（Multiturn Dialogue）** | 能进行**复杂的多步骤对话**，而不像简单 chatbot 那样**在追问面前卡壳** |
| 5 | **个性化（Personalization）** | 通过分析**用户数据与过往交互**，提供**量身定制的体验与推荐** |

- 应用形态：更精密的虚拟助手、AI 驱动的客户服务平台。
- **本章重点**：用 Spring AI 构建对话式 AI，**特别聚焦实现 [[思维链]]（Chain of Thought, CoT）prompting**；同时探索**开发自定义聊天界面**。

### 5.2 Prompting Types in Conversational AI（p183）

#### 5.2.1 Types of Prompting in Conversational AI（p183）

**13 种 prompting 类型**（每种都给了"定义 + 示例 + 效果"）：

| # | 类型 | 定义 | 示例 | 效果 |
|---|---|---|---|---|
| 1 | **Direct Prompting（直接提示）** | **直接提问或给出明确指令**；用于**获取特定信息**或**引导用户走完预定义流程** | "Can you please describe the issue you are facing with our product?" | **保持对对话的掌控**，确保用户提供必要信息 |
| 2 | **Indirect Prompting（间接提示）** | 更**含蓄**，**鼓励**用户分享信息或采取行动而**不显式索要**；常表现为**陈述或建议** | "It sounds like you might be having trouble with your account settings. Let me know if you need any help with that." | 让对话**语气更自然、少些审问感**，用户更愿意分享 |
| 3 | **Open-Ended Prompting（开放式）** | 提**需要详尽回答**的问题，让用户**自由提供详细信息、充分表达** | "How can we improve your experience with our service?" | 鼓励用户分享想法与意见，获得**有价值的洞察** |
| 4 | **Closed-Ended Prompting（封闭式）** | 提**只需"是/否"或有限选项**即可回答的问题 | "Did you receive the confirmation email? Yes or No." | **简化对话**并聚焦于具体任务或决策 |
| 5 | **Contextual Prompting（上下文式）** | **利用此前交互的上下文**生成相关且连贯的提示 | 用户提过登录有问题 → "Earlier, you mentioned having trouble logging in. Have you been able to resolve that issue?" | 增强系统**保持上下文**的能力，提供**贴合用户持续需求**的响应 |
| 6 | **Clarification Prompting（澄清式）** | 用于**消解对话中的歧义或误解**；当系统不确定用户意图或需要更多信息时追问 | "I didn't quite understand that. Are you asking about our return policy or our exchange policy?" | **防止误解**，确保提供准确、相关的响应 |
| 7 | **思维链 Chain of Thought (CoT) Prompting** | 高级技术：把**复杂查询拆解成更小、可管理的步骤**，通过一系列问答引导用户，**模拟人类推理** | 用户问"重置密码的步骤是什么？" → "First, you need to go to the login page. Do you see the 'Forgot Password' link?" | 创造**逻辑化的对话流**，增强处理**复杂查询与多步流程**的能力 |
| 8 | **ReAct Prompting** | 复杂技术，把**推理与面向行动的提示**结合，引导用户完成复杂任务：**先理解查询 → 推理必要步骤 → 再提示用户采取具体行动** | 用户问"怎么设置新邮箱账户？" → "To set up a new email account, first open your email client. Do you see the 'Add Account' option in the settings menu?" | 提升系统处理**既需理解又需行动指导**的任务的能力 |
| 9 | **Few-Shot Prompting（少样本）** | **随输入一起提供少量期望输出的示例**，帮助模型更好理解任务 | "Q: What is your return policy? A: You can return items within 30 days for a full refund." | 用**少量示例**提升 AI 在特定任务上的表现 |
| 10 | **Zero-Shot Prompting（零样本）** | 让 AI **在没有任何先验示例的情况下**处理任务；系统依赖**其通用知识与语言理解**，仅基于输入生成响应 | 用户问全新问题 "Can you explain quantum computing?" → AI 基于内置知识作答 | 让 AI **无需为每类任务单独训练**即可应对广泛查询 |
| 11 | **In-Context Learning Prompting（上下文学习）** | 在 **prompt 自身内部**为 AI 提供上下文，帮助其生成更相关准确的响应；可含**背景信息、具体指令、或先前交互** | "Given that we discussed our new product features in the last meeting, can you summarize the key points?" | 确保 AI **把相关上下文纳入响应**，提升整体交互质量 |
| 12 | **Persona-Based Prompting（角色化）** | 让 AI 的响应**贴合特定人格或风格**，使交互更有吸引力并与期望人设一致 | 客服 bot 设定为友好且有同理心："I'm really sorry to hear about your issue. Let's get that sorted out for you as quickly as possible!" | 通过**一致且可亲近的交互风格**提升用户参与度 |
| 13 | **Constrained Prompting（约束式）** | 把 AI 的响应**限制在预定义的选项或规则集合内**，确保输出**留在期望边界内** | 处理敏感信息时，约束 AI 只给**通用建议**、避免具体推荐："For detailed advice on this matter, please consult with a certified professional." | 确保 AI **在安全可接受的限度内运作**，**在受监管环境中尤其重要** |

> [!warning] 原文矛盾：ReAct / ReACT 的全称在本书中出现了**两种不同说法**（显式标注）
> - **5.2.1（p187）**：**"ReAct (Reason and Act) prompting"** —— 推理与行动；
> - **5.6（p233）**：**"ReACT (Retrieval-Augmented Conversational Transformer)"** —— 检索增强对话式 Transformer。
> **两者是不同的全称展开**。5.2.1 的说法（Reason and Act）与学术界的 ReAct 论文一致；5.6 的展开（Retrieval-Augmented Conversational Transformer）在业界并不常见。
> 更值得注意的是：**5.6 节正文对 ReACT 机制的描述（检索组件 + 生成组件）实际上就是 RAG 的机制**，与 5.2.1 描述的"Reason + Act（Thought/Action/Observation）"**并不相同**。
> **复习建议：以 5.2.1 的 "Reason and Act" + 5.6 的 Thought/Action/Observation 格式为准**，把 5.6 的全称当作作者的个人表述。

> [!warning] 原文缺失（如实标注）
> 5.2.1 的脚注 1（p183）写：**"The reference papers are listed at the end of the chapter"**（参考论文列在本章末尾）。
> 但**第 5 章在 p248 的 5.7 Conclusion 结束，末尾并未出现任何参考文献列表**。语料中也不存在该列表。**原书承诺的参考文献缺失。**

> [!info] 建议复习原书图表：第 190-194 页 - 表 5-1（跨页）
> 一句话概括：**13 种 prompting 类型的速查表**，列为 **Prompting Type / Description / Example / Key Benefit / Business Use Cases**。
> 核心结论：**没有"最好的" prompting 类型，只有"最匹配业务场景"的类型**——选型的判据是"你要的是**控制力**（Direct/Closed/Constrained）、**信息量**（Open-Ended/Few-Shot）、还是**推理深度**（CoT/ReAct）"。

**表 5-1 中"Business Use Cases（业务用例）"列（补全，务必记住——这是落地映射）**：

| 类型 | Key Benefit（原表） | Business Use Cases（原表） |
|---|---|---|
| Direct | 保持对话控制并确保必要信息被提供 | **客服工单、订单处理、预约排期** |
| Indirect | 营造更自然的对话语气 | **客户反馈收集、追加销售（upselling）、客户留存策略** |
| Open-Ended | 收集全面数据与更深层洞察 | **市场调研、产品开发反馈、员工满意度调查** |
| Closed-Ended | 简化对话并聚焦具体任务 | **销售线索资格判定（lead qualification）、客户分群、快速投票或调查** |
| Contextual | 增强上下文保持并使响应贴合用户需求 | **个性化客户支持、定向营销活动、持续客户互动** |
| Clarification | 防止误传并确保响应准确 | **复杂客户咨询、技术支持、法律或合规相关查询** |
| CoT | 创造逻辑化对话流并处理复杂查询 | **排障指南、产品上手引导（onboarding）、复杂财务建议** |
| ReAct | 改善对"需理解 + 需行动指导"任务的处理 | **交互式教程、引导式产品配置、复杂客服场景** |
| Few-Shot | 用极少示例提升特定任务表现 | **内容生成、数据分类、情感分析** |
| Zero-Shot | 利用 AI 广博知识完成多样化任务 | **多语言客户支持、多样化内容创作、即席数据分析** |
| In-Context Learning | 使 AI 无需微调即可快速适配新任务 | **定制化响应、动态规则系统、自适应 chatbot** |
| Persona-Based | 为特定场景创造一致且得体的语气 | **角色专属客服、与品牌调性一致的沟通、专业虚拟助手** |
| Constrained | 确保 AI 响应满足特定标准或格式要求 | **合规响应、特定格式内容生成、受控信息披露** |

> [!note] 记忆锚点：表 5-1 里几个"非直觉"的配对
> - **Indirect → 追加销售/留存**（不硬推，反而更有效）
> - **Clarification → 法律/合规查询**（歧义代价最高）
> - **Constrained → 合规 + 受控信息披露**（与 1.6 伦理、7.2 AI 治理一脉相承）
> - **Persona-Based → 品牌调性**

#### 5.2.2 Benefits of Using Various Prompting Types（p194）

**5 项收益**：

| # | 收益 | 说明 |
|---|---|---|
| 1 | **增强用户参与度** | 使用**多种提示类型**让对话保持动态与吸引力；通过**混用** direct、indirect、open-ended、closed-ended、contextual、clarification、CoT、ReAct，系统能**迎合不同用户偏好与交互风格** |
| 2 | **改进数据采集** | 不同类型让系统能采集**广泛的信息**——**开放式**能引出详尽回答，**封闭式**能快速确认具体细节 |
| 3 | **增强对话连贯性** | **上下文式与澄清式**提示确保对话保持连贯与相关；通过**维持上下文与消解歧义**，系统能给出更准确、更有意义的响应 |
| 4 | **增强问题解决能力** | **CoT 与 ReAct** 帮助系统引导用户走完复杂查询与多步流程，提升问题解决能力，确保用户获得**全面支持** |
| 5 | **个性化用户体验** | 利用各种提示类型，系统能**针对个体用户的需求与偏好**定制响应，创造更个性化、更令人满意的用户体验 |

### 5.3 Implementing a Simple Conversation AI with Spring AI（p195）

> [!tip] 本节定位
> 本节是**脚手架**：搭一个 **Node.js + Express** 的极简前端/BFF，把用户问题转发给 **Spring AI 后端**。
> **注意：本节实现的 chatbot 不支持对话历史**（原书 p202 明确说），历史要到 5.4 才加。

**本节覆盖**：环境搭建 → 项目初始化 → 创建服务器 → 定义路由 → 构建简单前端界面。最终得到一个**本地可运行的 AI chatbot**。

#### 5.3.1 Let's Code（p196）

**Prerequisites**

1. **Code Setup**：下载 **Section 4.7.2** 的代码（即第 4 章的 `health-rag` + `loadJson`），运行并**记下端口与 URL**；
2. **Environment Setup**：确保安装了**最新的 Node.js（20.x 及以上）**。

**Step 1：初始化项目**（Listing 5-1）

```bash
mkdir conversation_ai
cd conversation_ai
npm init -y
```

**Step 2：安装 Express.js**（Listing 5-2）

```bash
npm install express
```

**Step 3：项目结构**（Listing 5-3）

```
Conversation_ai/
├── public/
│   ├── index.html
└── app.js
```

**Step 4：创建服务器与路由**（Listing 5-4，`app.js`）

```javascript
const express = require('express');
const path = require('path');
const axios = require('axios');
const cors = require('cors');
const app = express();
const port = 9090;
app.use(cors());
app.use(express.static('public'));
async function callExternalAPI(question) {
    try {
        const response = await axios.get(`http://localhost:8080/qa?question=${encodeURIComponent(question)}`);
        return response.data.answer;
    } catch (error) {
        console.error('Error calling external API:', error);
        return 'Sorry, I encountered an error while processing your request.';
    }
}
app.get('/ask', async (req, res) => {
    const question = req.query.question;
    if (!question) {
        return res.status(400).json({ error: 'Question is required' });
    }
    const answer = await callExternalAPI(question);
    res.json({ answer });
});
app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'public', 'index.html'));
});
app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});
```

> [!note] 考点：`app.js` 的三个关键点
> 1. **端口 `9090`**（注意：**5.4 之后会改成 3000**，见下方易错点）；
> 2. 转发目标是第 4 章的 **`/qa`** 端点，形如 `http://localhost:8080/qa?question=...`，用 **`encodeURIComponent(question)`** 做 URL 编码；
> 3. 取的是 **`response.data.answer`**（对应 `QAController` 返回的 `LinkedHashMap` 中的 `answer`）。

**Step 5：前端 HTML**（Listing 5-5，`public/index.html`，标题为 **"AI Chatbot"**）

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Chatbot</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; }
        #chatbox { height: 300px; border: 1px solid #ccc;  overflow-y: scroll; margin-bottom: 10px; padding: 10px; }
        #question { width: 70%; padding: 5px; }
        #submit { padding: 5px 10px; }
    </style>
</head>
<body>
<h1>AI Chatbot</h1>
<div id="chatbox"></div>
<input type="text" id="question" placeholder="Ask a question...">
<button id="submit">Send</button>
<script>
    const chatbox = document.getElementById('chatbox');
    const questionInput = document.getElementById('question');
    const submitButton = document.getElementById('submit');
    function addMessage(sender, message) {
        const messageElement = document.createElement('p');
        messageElement.innerHTML = `<strong>${sender}:</strong> ${message}`;
        chatbox.appendChild(messageElement);
        chatbox.scrollTop = chatbox.scrollHeight;
    }
    async function askQuestion() {
        const question = questionInput.value.trim();
        if (!question) return;
        addMessage('You', question);
        questionInput.value = '';
        try {
            const response = await fetch(`/ask?question=${encodeURIComponent(question)}`);
            const data = await response.json();
            addMessage('AI', data.answer);
        } catch (error) {
            console.error('Error:', error);
            addMessage('System', 'An error occurred while fetching the response.');
        }
    }
    submitButton.addEventListener('click', askQuestion);
    questionInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') askQuestion();
    });
</script>
</body>
</html>
```

**Step 6：`package.json`**（Listing 5-6）

```json
   {
  "name": "conversation-ai",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "axios": "^1.7.2",
    "express": "^4.19.2",
    "socket.io": "^4.7.5"
  }
}
```

> [!warning] 原文缺陷：`cors` 依赖缺失（显式标注）
> `app.js` 中 **`require('cors')`**，但 **`package.json` 的 `dependencies` 里只有 `axios`、`express`、`socket.io`，没有 `cors`**。
> 按书里的 `package.json` 执行 `npm install` **不会安装 cors**，运行会报 `Cannot find module 'cors'`。
> **实际使用需要额外执行 `npm install cors`。**
> 另外 **`socket.io` 被声明了但代码中从未使用**——是模板残留。

**Step 7：运行**

```bash
node app.js
```

（原书提到也可以用 **JetBrains 的 PyCharm** 运行；**注：PyCharm 是 Python IDE，此处原书表述可疑，运行 Node.js 通常用 WebStorm / IDEA / 命令行**。）

- 图 5-1：应用在 **端口 9090** 运行；
- 打开 **`http://localhost:9090`** 开始对话（图 5-2）。

> [!warning] 关键结论（原书 p202）
> **"This particular AI chat bot does not support conversational history."**
> 这个 chatbot **不支持对话历史**——因为 `/qa` 是**无状态**的 GET 端点，每次请求都是独立的。
> 要启用对话历史，**Node.js 与 Spring AI 两侧的代码都要改**（→ 5.4）。

### 5.4 Enabling Conversational History（p202）

> [!abstract] 本节主线
> 对话历史的实现 = **前端维护一个 `conversationHistory` 数组 → 每次请求带上它 → 后端把它还原成 `UserMessage` / `AssistantMessage` 序列 → 拼进 `Prompt`**。
> **每次请求都把完整历史回传**——这是**无状态后端的典型做法**（服务端不存会话）。

#### 5.4.1 Let's Code（p202）

**Prerequisites**：同 5.3.1（4.7.2 的代码 + Node.js）。

**① Node.js 侧：`app.js` 增加 `history` 参数**（Listing 5-7）

```javascript
const express = require('express');
const path = require('path');
const axios = require('axios');
const cors = require('cors');
const app = express();
const port = 3000;
app.use(cors());
app.use(express.json());
app.use(express.static('public'));
async function callExternalAPI(question, history, stuffit = true) {
    try {
        const response = await axios.post('http://localhost:8080/qahist', {
            question,
            stuffit,
            history
        });
        return response.data.answer;
    } catch (error) {
        console.error('Error calling external API:', error);
        return 'Sorry, I encountered an error while processing your request.';
    }
}
app.post('/ask', async (req, res) => {
    const { question, history } = req.body;
    if (!question) {
        return res.status(400).json({ error: 'Question is required' });
    }
    const answer = await callExternalAPI(question, history);
    res.json({ answer });
});
app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'public', 'index.html'));
```

> [!warning] 易错点：端口与请求方法都变了
> | | 5.3（无历史） | 5.4（有历史） |
> |---|---|---|
> | Node 端口 | **9090** | **3000** |
> | 前端→Node | **GET `/ask?question=...`** | **POST `/ask`**（body 含 question + history） |
> | Node→Spring | **GET `/qa?question=...`** | **POST `/qahist`**（body 含 question + stuffit + history） |
> | 是否需 `express.json()` | 否 | **是**（要解析 JSON body） |
> **原因**：历史数据量大，放 URL query 不现实，所以整体从 GET 改成 POST。

**② 前端 `index.html` 维护历史**（Listing 5-8，关键差异部分）

```javascript
    let conversationHistory = [];
    ...
    async function askQuestion() {
        const question = questionInput.value.trim();
        if (!question) return;
        addMessage('You', question);
        questionInput.value = '';
        try {
            const response = await fetch('/ask', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                },
                body: JSON.stringify({ question, history: conversationHistory }),
            });
            const data = await response.json();
            addMessage('AI', data.answer);
            // Update conversation history
            conversationHistory.push({ user: question });
            conversationHistory.push({ assistant: data.answer });
        } catch (error) {
            console.error('Error:', error);
            addMessage('System', 'An error occurred while fetching the response.');
        }
    }
```

> [!note] 考点：`conversationHistory` 的数据结构
> 是一个数组，元素交替为 **`{ user: "..." }`** 与 **`{ assistant: "..." }`**。
> **先 push 用户问题，拿到回答后再 push 助手回答**——**顺序即时间顺序**。
> 这个结构直接决定了后端 `QAHistService` 里的 `entry.containsKey("user")` / `entry.containsKey("assistant")` 判断。

**③ Spring AI 侧：新增 `QAHistController.java`**（Listing 5-9）

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
@RestController
@RequestMapping("/qahist")
public class QAHistController {
    private final QAHistService qaHistService;
    @Autowired
    public QAHistController(QAHistService qaHistService) {
        this.qaHistService = qaHistService;
    }
    @PostMapping
    public Map<String, String> completion(@RequestBody ConversationRequest request) {
        try{
        String answer = this.qaHistService.generate(
                request.getQuestion(),
                request.isStuffit(),
                request.getHistory()
        );
        Map<String, String> responseMap = new LinkedHashMap<>();
        responseMap.put("question", request.getQuestion());
        responseMap.put("answer", answer);
        return responseMap;
    } catch (Exception e) {
            throw e;
        }
    }
}
```

> [!note] 考点：`ConversationRequest` 的三个字段
> **`question`（String）+ `stuffit`（boolean）+ `history`（List<Map<String,String>>）**。
> 这个类**在 5.4/5.5/5.6 三个 Controller 中被复用**——是本章的统一请求契约。
> （**语料缺失说明**：`ConversationRequest` 类的完整定义原书未给出，仅从 getter 推断出上述字段。原文此处缺失。）

> [!warning] 易错点：这个 try-catch 是无意义的
> ```java
> try { ... } catch (Exception e) { throw e; }
> ```
> **捕获后原样抛出，等价于不写 try-catch**。这是原书示例代码的冗余写法，**不要模仿**。

**④ Spring AI 侧：`QAHistService.java`**（Listing 5-10）

```java
@Service
public class QAHistService {
    private static final Logger logger = LoggerFactory.getLogger(QAHistService.class);
    @Value("classpath:/prompts/system-stuff.st")
    private Resource qaSystemPromptResource;
    @Value("classpath:/prompts/system-generic.st")
    private Resource chatbotSystemPromptResource;
    private final ChatClient chatClient;
    @Autowired
    VectorStore vectorStore;
    @Autowired
    public QAHistService(ChatClient chatClient, VectorStore vectorStore) {
        this.chatClient = chatClient;
        this.vectorStore = vectorStore;
    }
    public String generate(String message, boolean stuffit, List<Map<String, String>> history) {
        List<Message> messages = new ArrayList<>();
        // Add system message
        messages.add(getSystemMessage(message, stuffit));
        // Add conversation history
        for (Map<String, String> entry : history) {
            if (entry.containsKey("user")) {
                messages.add(new UserMessage(entry.get("user")));
            }
            if (entry.containsKey("assistant")) {
                messages.add(new AssistantMessage(entry.get("assistant")));
            }
        }
        // Add the current user message
        messages.add(new UserMessage(message));
        // Create prompt with all messages
        Prompt prompt = new Prompt(messages);
        logger.info("Asking AI model to reply to question.");
        ChatResponse chatResponse = chatClient.call(prompt);
        logger.info("AI responded.");
        return chatResponse.getResult().getOutput().getContent();
    }
    private Message getSystemMessage(String query, boolean stuffit) {
        if (stuffit) {
            logger.info("Retrieving relevant documents");
            List<Document> similarDocuments = vectorStore.similaritySearch(query);
            logger.info("Found {} relevant documents.", similarDocuments.size());
            String context = similarDocuments.stream()
                    .map(entry -> entry.getContent())
                    .collect(Collectors.joining("\n"));
            SystemPromptTemplate systemPromptTemplate = new SystemPromptTemplate(this.qaSystemPromptResource);
            return systemPromptTemplate.createMessage(Map.of("context", context));
        }
        else {
            logger.info("Not stuffing the prompt, using generic prompt");
            return new SystemPromptTemplate(this.chatbotSystemPromptResource).createMessage();
        }
    }
}
```

> [!note] 核心考点：Prompt 的组装顺序（必背）
> ```
> [0] systemMessage（RAG：含检索到的 context；否则：通用）
> [1..n] 历史消息（按时间顺序，user / assistant 交替）
> [n+1] 当前 UserMessage(message)
> ```
> **顺序不可颠倒**：system 在最前，历史在中间，**当前问题必须在最后**——因为 LLM 是自回归的，**离输出越近的内容影响越大**。

> [!note] 考点：`QAHistService` 与第 4 章 `QAService` 的差异（对比记忆）
> | 对比项 | 第 4 章 `QAService` | 第 5 章 `QAHistService` |
> |---|---|---|
> | prompt 资源（RAG 模式） | **`system-qa.st`** | **`system-stuff.st`** |
> | prompt 资源（通用模式） | **`system-chatbot.st`** | **`system-generic.st`** |
> | 模板占位符 | **`{documents}`** | **`{context}`** |
> | 消息条数 | **2 条**（system + user） | **N 条**（system + 历史 + 当前 user） |
> | 日志写法 | `String.format("Found %s relevant documents.", ...)` | `"Found {} relevant documents."`（SLF4J 占位符） |
> | 构造器 | `ChatClient` + `VectorStore` 均 `final` | `chatClient` 为 `final`，`vectorStore` 用 `@Autowired` 字段注入（**不一致**） |
>
> **注意资源文件名变了**：第 4 章用 `system-qa.st` / `system-chatbot.st`，第 5 章用 `system-stuff.st` / `system-generic.st`。**若直接复用第 4 章工程，需要新建这两个模板文件。**

**⑤ 运行效果与"Sample Conversation"（p211-212，真实对话记录，原样保留）**

| 轮次 | 说话方 | 内容 |
|---|---|---|
| 1 | You | What is Hyperdrive Turbo X1 |
| | AI | Hyperdrive Turbo X1 is a high-performance electric bike... 配 **Hyperdrive Sport drive unit** 与 **500Wh 集成电池**；含**避震座管、宽胎、集成灯** |
| 2 | You | What is it's price |
| | AI | **I'm sorry, but I don't have information on the price of the Hyperdrive Turbo X1.** |
| 3 | You | What is the price of Hyperdrive Turbo X1 |
| | AI | The price of Hyperdrive Turbo X1 is **1999.99** |
| 4 | You | What is Hyperdrive Turbo X1（再次问同一问题） |
| | AI | 同第一轮的描述 |
| 5 | You | What is it's price |
| | AI | The price of the Hyperdrive Turbo X1 is **$1999.99** |

**原书对这段对话的 4 点解释（Explanation of This Chat，p212）**：
1. **初始缺少特定信息**：第一次问 Hyperdrive Turbo X1 时，LLM 只给了产品特性的通用信息，**初始响应中没有具体价格**；
2. **承认信息缺失**：紧接着直接问价格，LLM **正确地承认它没有该具体信息**；
3. **后续提供了价格**：后来再具体问价格，LLM 给出了 **$1999.99**——这看起来与前面的回答不一致；
4. **在后续交互中被保留**：一旦价格信息被引入对话，模型就能**在后续关于该产品的响应中包含它**。

**Why This Behavior Occurs（为什么会这样，p213，必背三条）**：

1. **ChatGPT 这类 AI 模型在对话之间没有持久记忆（persistent memory）**。每个响应都是**基于当前 prompt 和训练数据**生成的，**不是基于同一对话中的先前交互**；
2. 模型**可能对相似问题生成不同回答**，取决于**问题措辞的细微变化**或**所给上下文**；
3. **一旦某条信息（如价格）在对话中被引入**，模型可能**在同一对话上下文中把它纳入后续响应**。

**To Improve Consistency and Accuracy（3 条改进建议）**：

1. 确保**价格等重要细节被包含在你数据中的初始产品描述里**；
2. 在后端**实现一个知识库或数据库**，用于存储与检索**一致的产品信息**；
3. **更有效地使用对话历史功能**，以在多次交互间保持上下文。

> [!warning] 易错点：对话历史 ≠ 记忆
> 历史是**每次请求由客户端回传**的，**服务端不保存**。这带来两个后果：
> ① **刷新页面 = 历史清空**（`conversationHistory` 是前端变量）；
> ② **历史越长 → 每次请求的 token 越多** → 成本上升、最终**撑爆上下文窗口**（回到第 4.2 节的约束）。
> **本书没有实现任何历史裁剪/摘要机制**，这是生产化必须补的（见第 7 章 7.7 性能优化）。

### 5.5 Chain of Thought Prompting（p213）

> [!abstract] 本节主线
> **CoT = 把复杂查询拆成小步骤 + 引导用户走逻辑化的一问一答序列**。
> 本节结构：是什么（5.5.1）→ 有什么好处（5.5.2）→ 哪些场景有用（5.5.3）→ 小结（5.5.4）→ 代码（5.5.5）。

#### 5.5.1 What Is Chain of Thought (CoT) Prompting?（p214）

| 要点 | 内容 |
|---|---|
| **定义** | 对话式 AI 中的一种**高级技术**，通过**模拟类人推理**来提升交互质量 |
| **机制** | 把**复杂的用户查询拆解成更小、更易管理的步骤**，并**引导用户走过逻辑化的问答序列** |
| **效果** | 帮助维持**连贯且有结构的对话**，确保**每次交互都建立在前序上下文之上**，从而得到更准确、更相关的结果 |
| **对比传统对话式 AI** | 传统做法**常常只基于当下的用户输入**生成响应，**很少考虑更广的上下文或对话的逻辑流**；CoT 则引入**多步推理过程**，使 AI 能处理**错综复杂的任务**，给出更有思考、更全面的响应 |

**示例（原书）**：用户问"如何改进网站的 SEO"。
- 简单 AI：给一份**通用的建议列表**；
- 用 CoT 的 AI：**先问网站当前状态、用户的目标、以及遇到的具体问题**，再给建议。
> **方法论价值**：这种有条不紊的方式确保建议**贴合用户独特处境**，让交互价值高得多。

#### 5.5.2 Benefits of CoT Prompting in Conversational AI（p215）

**5 项收益**：

| # | 收益 | 说明 |
|---|---|---|
| 1 | **提升准确性与相关性** | 通过把查询拆成小步骤，确保**每个响应都上下文准确且相关**；AI 能在给出最终答案前**验证假设、澄清歧义、收集必要信息**；**降低误解风险**，提升整体交互质量 |
| 2 | **增强用户参与度** | 通过创造**更具交互性、更动态的对话**来保持用户投入；用户被引导走过**逻辑化的问题与回答序列**，交互感觉**更自然、更类人**；用户感到**被理解与被支持**，从而保持兴趣 |
| 3 | **更好的问题解决能力** | 复杂问题往往需要**分步方法**才能有效解决；CoT 让对话式 AI 具备**把问题拆解成可管理部分**的能力；既提升 AI 的问题解决能力，也确保用户收到**全面且可操作**的方案 |
| 4 | **增强上下文感知** | 保持上下文对有意义的交互至关重要；CoT 让 AI **在对话的多个步骤间保留并利用上下文**，确保 AI **记住相关细节**并用它们给出更连贯、一致的响应 |
| 5 | **可扩展性与灵活性** | CoT **高度可扩展**，可应用于**从客户支持、虚拟助手到教育工具**等广泛场景；其**逻辑化、有条理**的方式使其能适配**不同领域与用户的需求**，提升对话式 AI 系统的通用性 |

#### 5.5.3 Examples and Scenarios Where CoT Prompting Enhances Interactions（p216）

**5 个场景**（每个都给了"场景 + 具体例子"）：

| # | 场景 | 说明 | 具体例子 |
|---|---|---|---|
| 1 | **技术支持** | 用户常提出**需要详细排障的复杂问题**；CoT 能引导用户走**结构化的诊断流程**，询问**系统配置、近期变更、具体错误信息**；通过**有条不紊地收集信息**，AI 能给出**更准确的诊断与有效的方案** | 用户报告"应用频繁崩溃"。AI 不问通用排障建议，而是用 CoT 询问**操作系统、最近的软件更新、导致崩溃的具体操作、可用的错误日志**——从而**精确定位问题根因**并给出**针对性方案** |
| 2 | **客户上手引导（Customer Onboarding）** | 对提供复杂产品/服务的企业，引导新客户是挑战；CoT 能**逐步引导**用户走完每一步，确保他们**理解并完成所有必要任务** | 新用户配置云存储服务。AI **先问存储需求、偏好设备、特殊要求**，然后逐步带用户完成**账户创建、设备同步设置、关键功能了解**——确保上手体验顺畅 |
| 3 | **健康与养生建议** | 用户可能寻求**基于其独特情况的个性化建议**；CoT 能收集**健康状态、生活方式、目标**的详细信息，提供**量身定制**的建议 | 用户询问如何开始健身。AI **先了解当前体能水平、有无健康隐患、健身目标**，然后给出**定制训练计划与饮食建议**并**跟踪进展**，确保建议**安全且有效** |
| 4 | **财务规划** | 涉及**基于多种因素**的复杂决策；CoT 能通过询问**财务目标、当前资产、负债、风险承受能力**来帮助用户决策 | 用户咨询退休储蓄。AI 用 CoT 收集**当前收入、储蓄、投资偏好、退休目标**，然后给出**个性化储蓄计划、投资建议、以及优化财务策略的步骤** |
| 5 | **教育辅助** | 教育工具可用 CoT 提供**更具交互性、更有效**的学习体验；通过把复杂概念**拆成更小的、可理解的步骤**，帮助学生更容易掌握难点 | 学生被一道数学题难住。AI 用 CoT **带学生走完解题过程**，**提问以确保理解每一步**——这种交互式方式帮助学生**更有效地学习与记忆** |

#### 5.5.4 Conclusion（p219）

CoT prompting 代表了对话式 AI 的**重大进步**，使系统能以**更高的准确性、相关性、用户参与度**处理复杂交互。通过**把查询拆解成更小可管的步骤**并引导用户走过**逻辑化的问答序列**，CoT 提升了交互的整体质量，提供**更有意义、更个性化**的体验。随着对话式 AI 技术的发展与完善，CoT 将在创建**精密而有效的对话系统**中扮演越来越重要的角色。

#### 5.5.5 Let's Code（p219）

**Prerequisites**：4.7.2 的代码 + Node.js。

**① 改 `app.js`**（Listing 5-11）—— 关键是**端点换成 `/qacot`**，且**返回两个字段**：

```javascript
const cors = require('cors');
const app = express();
const port = 3000;
app.use(cors());
app.use(express.json());
app.use(express.static('public'));
async function callExternalAPI(question, history, stuffit = true) {
    try {
        const response = await axios.post('http://localhost:8080/qacot', {
            question,
            stuffit,
            history
        });
        return {
            chainOfThought: response.data.chainOfThought,
            answer: response.data.answer
        };
    } catch (error) {
        console.error('Error calling external API:', error);
        return {
            chainOfThought: 'Error occurred',
            answer: 'Sorry, I encountered an error while processing your request.'
        };
    }
}
app.post('/ask', async (req, res) => {
    const { question, history } = req.body;
    if (!question) {
        return res.status(400).json({ error: 'Question is required' });
    }
    const response = await callExternalAPI(question, history);
    res.json(response);
});
app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});
```

**② 改 `index.html`**（Listing 5-12）—— 标题变为 **"AI Bike Assistant"**，新增 **`.chain-of-thought`** 样式（**斜体 + 灰色 `#666`**），`chatbox` 高度从 **300px 改为 400px**：

```html
        .chain-of-thought { font-style: italic; color: #666; margin-top: 5px; }
```

```javascript
   function addMessage(sender, message, chainOfThought = null) {
        const messageElement = document.createElement('div');
        messageElement.innerHTML = `<strong>${sender}:</strong> ${message}`;
        if (chainOfThought) {
            messageElement.innerHTML += `<div class="chain-of-thought">Chain of Thought: ${chainOfThought}</div>`;
        }
        chatbox.appendChild(messageElement);
        chatbox.scrollTop = chatbox.scrollHeight;
    }
```
调用处：`addMessage('AI', data.answer, data.chainOfThought);`

**③ 改 `QACOTController.java`**（Listing 5-13）—— **用正则切分"思维链"与"最终答案"**：

```java
@RestController
@RequestMapping("/qacot")
public class QACOTController {
    private final QACOTService qaCOTService;
    @Autowired
    public QACOTController(QACOTService qaCOTService) {
        this.qaCOTService = qaCOTService;
    }
    @PostMapping
    public Map<String, Object> completion(@RequestBody ConversationRequest request) {
        String fullResponse = this.qaCOTService.generate(
                request.getQuestion(),
                request.isStuffit(),
                request.getHistory()
        );
        // Split the response into chain of thought and final answer
        String[] parts = fullResponse.split("6\\. Final answer:");
        String chainOfThought = parts[0].trim();
        String finalAnswer = parts.length > 1 ? parts[1].trim() : "No final answer provided.";
        Map<String, Object> responseMap = new LinkedHashMap<>();
        responseMap.put("question", request.getQuestion());
        responseMap.put("chainOfThought", chainOfThought);
        responseMap.put("answer", finalAnswer);
        return responseMap;
    }
}
```

> [!warning] 易错点：靠字符串切分解析 LLM 输出是**脆弱**的
> `fullResponse.split("6\\. Final answer:")` 完全依赖 LLM **恰好输出 "6. Final answer:" 这个字面量**。
> 一旦模型写成 `**6. Final answer:**`（加粗）、`6) Final answer:`、或者用了中文，切分就失效 → `parts.length == 1` → 返回 **`"No final answer provided."`**。
> **这是"用提示词约定格式 + 字符串解析"方案的固有风险**。更稳的做法是**让模型输出 JSON + 用 `BeanOutputParser`**（见 3.2.4）。

**④ `QACOTService.java`**（Listing 5-14）—— **新增"抽取车型"与"专用 prompt 模板"**：

```java
@Service
public class QACOTService {
    private static final Logger logger = LoggerFactory.getLogger(QACOTService.class);
    @Value("classpath:/prompts/system-stuff.st")
    private Resource qaSystemPromptResource;
    @Value("classpath:/prompts/system-generic.st")
    private Resource chatbotSystemPromptResource;
    @Value("classpath:/prompts/bike-prompts.st")
    private Resource bikePromptResource;
    private final ChatClient chatClient;
    private final PromptTemplate bikePromptTemplate;
    @Autowired
    VectorStore vectorStore;
    @Autowired
    public QACOTService(ChatClient chatClient, VectorStore vectorStore, @Value("classpath:/prompts/bike-prompts.st") Resource bikePromptResource) {
        this.chatClient = chatClient;
        this.vectorStore = vectorStore;
        this.bikePromptTemplate = new PromptTemplate(bikePromptResource);
    }
    public String generate(String message, boolean stuffit, List<Map<String, String>> history) {
        String bikeModel = extractBikeModel(message);
        List<Message> messages = new ArrayList<>();
        // Add system message
        messages.add(getSystemMessage(message, bikeModel, stuffit));
        // Add conversation history
        for (Map<String, String> entry : history) {
            if (entry.containsKey("user")) {
                messages.add(new UserMessage(entry.get("user")));
            }
            if (entry.containsKey("assistant")) {
                messages.add(new AssistantMessage(entry.get("assistant")));
            }
        }
        // Add the current user message with a request for chain of thought
        messages.add(new UserMessage(message + " Please provide your chain of thought."));
        Prompt prompt = new Prompt(messages);
        logger.info("Asking AI model to reply with chain of thought for bike model: {}", bikeModel);
        ChatResponse chatResponse = chatClient.call(prompt);
        logger.info("AI responded with chain of thought for bike model: {}", bikeModel);
        return chatResponse.getResult().getOutput().getContent();
    }
    private Message getSystemMessage(String query, String bikeModel, boolean stuffit) {
        String context = "";
        if (stuffit) {
            logger.info("Retrieving relevant documents for bike model: {}", bikeModel);
            List<Document> similarDocuments = vectorStore.similaritySearch(bikeModel + " " + query);
            logger.info("Found {} relevant documents.", similarDocuments.size());
            context = similarDocuments.stream()
                    .map(Document::getContent)
                    .collect(Collectors.joining("\n"));
        }
        logger.info("Creating prompt for bike model: {}", bikeModel);
        return bikePromptTemplate.createMessage(Map.of(
                "bikeModel", bikeModel,
                "context", context,
                "question", query
        ));
    }
    private String extractBikeModel(String message) {
        // This pattern looks for words that might be a bike model
        // It assumes the model is 2-3 words, possibly with numbers, before the word "bike" or "e-bike"
        Pattern pattern = Pattern.compile("(\\w+(?:\\s+\\w+){0,2})\\s+(?:bike|e-bike)", Pattern.CASE_INSENSITIVE);
        Matcher matcher = pattern.matcher(message);
        if (matcher.find()) {
            return matcher.group(1).trim();
        } else {
            logger.warn("No bike model found in the message. Using a generic term.");
            return "electric bike";
        }
    }
}
```

> [!note] 核心考点：`QACOTService` 相对 `QAHistService` 的三处关键改动
> 1. **检索查询变成 `bikeModel + " " + query`**（不只是 `query`）——**用抽取出的车型名增强检索**，这是提升 RAG 精度的一个实用技巧；
> 2. **`getSystemMessage` 改用 `bike-prompts.st` 模板**（`PromptTemplate`，不是 `SystemPromptTemplate`），注入 **三个变量：`bikeModel`、`context`、`question`**；
> 3. **当前用户消息被追加了一句 `" Please provide your chain of thought."`**——**用后缀指令触发 CoT**，而不是靠 system prompt（**双重保险**）。
> 另外：`stuffit == false` 时 **`context` 默认为空字符串 `""`**（对比 `QAHistService` 是换模板，`QACOTService` 是**同一个模板 + 空 context**）。

> [!note] 考点：`extractBikeModel` 的正则
> ```java
> Pattern.compile("(\\w+(?:\\s+\\w+){0,2})\\s+(?:bike|e-bike)", Pattern.CASE_INSENSITIVE)
> ```
> - 捕获组 1：`\w+(?:\s+\w+){0,2}` = **1~3 个单词**（第一个 `\w+` + 最多 2 个 `空格+单词`）；
> - 后面必须跟 **`bike` 或 `e-bike`**（非捕获组）；
> - **`CASE_INSENSITIVE`** 忽略大小写；
> - **兜底**：匹配不到就返回 **`"electric bike"`** 并打 `logger.warn`。
> **这是"用正则做轻量实体抽取，再喂给检索器"的典型手法**——比调 LLM 做 NER 便宜得多。

**⑤ `bike-prompts.st` 模板**（Listing 5-15，原样保留）

```
You are an AI assistant specializing in electric bikes. When answering questions about bikes, please provide your chain of thought before giving the final answer. Your response should follow this structure:
1. Identify the key aspects of the question.
2. Recall relevant information about the {bikeModel}.
3. Consider any potential ambiguities or additional context needed.
4. Reason through the answer step by step.
5. Summarize your thoughts.
6. Provide a clear and concise final answer, starting with "Final answer:".
Here's some context about the {bikeModel}:
{context}
Now, please answer the following question about the {bikeModel}, providing your chain of thought before the final answer:
{question}
```

> [!note] 考点：CoT 的"6 步结构"
> **① 识别问题关键点 → ② 回忆相关信息 → ③ 考虑歧义与额外上下文 → ④ 逐步推理 → ⑤ 总结思路 → ⑥ 给出清晰简明的最终答案（以 "Final answer:" 开头）。**
> 第 6 步的 `"Final answer:"` 就是 Controller 里 `split("6\\. Final answer:")` 要切的那个标记——**模板与解析代码是成对设计的**。

**⑥ 输出分析（p231-232，原书对图 5-3 的解读，很有价值）**

原书分析了问"Hyperdrive Turbo X1"时的输出：

- **AI 主要使用了 context 中关于 Hyperdrive Turbo X1 的信息**，聚焦已知事实：
  1. 该车有 **500Wh 电池容量**；
  2. 它**为更长通勤与休闲骑行而设计**；
  3. **电池集成在车架内**。
- **但 AI 没有给出以英里/公里计的具体续航里程**——这是**恰当的**，因为 context 里**没有明确提供该信息**。
- **AI 动用了关于电动自行车的通用知识做推断**：
  1. **500Wh 电池对电动自行车而言算"相当大的容量"**；
  2. **电池容量与电机效率是决定续航的因素**。
- **AI 没有引入任何未被提供的具体数据**（如确切里程），而是用 **"estimated to be substantial"**、**"ample support for extended biking sessions"** 这类措辞来描述续航，**不承诺具体数字**。
- **结论**：这个做法证明 AI ① **stay within the bounds of the provided information（留在所提供信息的边界内）**；② **用通用知识来 contextualize 信息**；③ **谨慎地不陈述未被提供的细节**。
- **若要让 AI 只用精确信息、不做任何推断**，需要**把 prompt 调整得更具限制性**；但**当前做法允许更自然、信息量更大的响应，同时仍保持对给定数据的准确性**。

> [!info] 建议复习原书图表：第 231 页 - 图 5-3
> 一句话概括：**CoT 模式的实际输出**（ChainOfThought output）。
> 核心结论：**CoT 的价值不只是"答案更准"，而是"把推理过程暴露出来供人审查"**——你能看到模型用了哪些 context、做了哪些推断、又在哪些地方**主动拒绝编造**。这是**可解释性（对应 1.6 的 Transparency）**在工程上的直接收益。

### 5.6 ReACT Prompting（p233）

#### 5.6.1 What Is ReACT Prompting?（p233）

- ReACT prompting 是一种 **state-of-the-art 技术**，**融合检索模型与生成模型**，创造出**更动态、上下文更准确**的对话式 AI。
- **对比传统模型**：传统模型**仅依赖预定义响应或通用文本生成**；ReACT 则**利用从海量数据集中检索相关信息的能力**，并**生成连贯、上下文感知的回复**。

#### 5.6.2 The Mechanism Behind ReACT（p233）

ReACT 框架**面向程序员**的**双机制**：

| 组件 | 说明 |
|---|---|
| **1. Retrieval Component（检索组件）** | 该组件利用算法**在数据库或知识库中搜索**，检索出**与用户查询最相关的信息片段**。通过**与 Elasticsearch 或向量数据库等工具集成**，检索过程确保**对话建立在准确且切题的数据之上** |
| **2. Generative Component（生成组件）** | 利用**基于 Transformer 的模型**构建响应，这些响应**不仅事实正确，而且上下文与语言上都得体**。检索与生成的结合确保 AI **既能处理具体查询，也能处理开放式查询** |

> [!warning] 概念冲突（显式标注）
> 5.6.1/5.6.2 把 ReACT 描述为"**检索 + 生成**"，**这与第 4 章 RAG 的机制几乎完全相同**。
> 但 5.2.1 以及 5.6.5 的代码里，ReACT 的核心是 **Thought / Action / Observation 的循环**（即学术界的 ReAct = **Reason + Act**）。
> **本书在这里把两个不同的概念混在了"ReACT"这个名字下**。
> **复习时以代码实现（Thought/Action/Observation + Conclusion）为准**，5.6.2 的"检索+生成"描述当作它与 RAG 的**共性**来理解。

#### 5.6.3 Benefits of ReACT Prompting（p234）

| 收益 | 说明 |
|---|---|
| **Enhanced Accuracy（增强准确性）** | 通过引入检索系统，ReACT **显著降低生成错误或不相关响应的风险** |
| **Contextual Relevance（上下文相关性）** | 检索模型与生成模型的**融合**确保响应**针对对话的具体上下文量身定制**，带来更有意义的交互 |
| **Scalability（可扩展性）** | ReACT 可**跨多个领域与应用扩展**，对**从客户支持到教育平台**的各行业程序员都是通用工具 |
| **Improved User Experience（改进用户体验）** | 用户获得**更准确、更相关、更引人入胜**的对话，提升与 AI 系统交互的整体体验 |

#### 5.6.4 Practical Applications for Programmers（p234）

ReACT 在**准确信息检索至关重要**的场景中尤其有价值，4 个突出应用：

| 应用 | 说明 |
|---|---|
| **Customer Support（客户支持）** | 在客服系统中实施 ReACT，可为客户查询提供**精确且上下文感知**的响应，**提升满意度与效率** |
| **Healthcare（医疗）** | 通过实施良好的 AI 系统，协助医疗专业人员与患者获取**准确的医学信息与指导** |
| **Education（教育）** | 开发教育平台，基于**具体查询与上下文**为学生和教育者提供**量身定制的内容与支持** |
| **Enterprise Solutions（企业解决方案）** | 通过集成 ReACT **按需提供相关信息与洞察**，增强**内部沟通与决策流程** |

#### 5.6.5 Let's code（p235）

**要同时改 Node.js 与 Spring AI 两侧。**

**① `app.js`**（Listing 5-16）—— 端点换成 **`/qareact`**，并**新增 `parseReactResponse` 解析器**：

```javascript
async function callExternalAPI(question, history, stuffit = true) {
    try {
        const response = await axios.post('http://localhost:8080/qareact', {
            question,
            stuffit,
            history
        });
        return parseReactResponse(response.data.answer);
    } catch (error) {
        console.error('Error calling external API:', error);
        return {
            thoughts: ['Error occurred'],
            actions: [],
            observations: [],
            conclusion: 'Sorry, I encountered an error while processing your request.'
        };
    }
}
function parseReactResponse(response) {
    const lines = response.split('\n');
    let result = {
        thoughts: [],
        actions: [],
        observations: [],
        conclusion: ''
    };
    let currentStep = '';
    for (const line of lines) {
        if (line.startsWith('Thought')) {
            currentStep = 'thought';
            result.thoughts.push(line);
        } else if (line.startsWith('Action')) {
            currentStep = 'action';
            result.actions.push(line);
        } else if (line.startsWith('Observation')) {
            currentStep = 'observation';
            result.observations.push(line);
        } else if (line.startsWith('Conclusion:')) {
            result.conclusion = line.replace('Conclusion:', '').trim();
        } else if (line.trim() !== '') {
            // Append to the last item of the current step
            switch (currentStep) {
                case 'thought':
                    result.thoughts[result.thoughts.length - 1] += ' ' + line.trim();
                    break;
                case 'action':
                    result.actions[result.actions.length - 1] += ' ' + line.trim();
                    break;
                case 'observation':
                    result.observations[result.observations.length - 1] += ' ' + line.trim();
                    break;
            }
        }
    }
    return result;
}
```

> [!note] 考点：`parseReactResponse` 的状态机逻辑
> - 按 **`\n`** 切行；
> - 用 **`startsWith`** 判断行首关键字：**`Thought` / `Action` / `Observation` / `Conclusion:`**；
> - 用 **`currentStep`** 变量记录"当前处于哪一段"；
> - **不属于任何关键字的非空行 → 追加到 `currentStep` 对应数组的最后一项**（处理**多行续写**）；
> - `Conclusion:` 用 **`replace('Conclusion:', '').trim()`** 去掉前缀。
> **这是一个"行首关键字状态机"解析器**，是处理 LLM 半结构化输出的经典写法。

**② `index.html`**（Listing 5-17）—— 标题变 **"AI Bike Assistant (ReACT)"**，**四种颜色区分角色**（原样记忆）：

```css
        .thought { color: #0000FF; }
        .action { color: #008000; }
        .observation { color: #800080; }
        .conclusion { font-weight: bold; }
```

| 类名 | 颜色 |
|---|---|
| `.thought` | **`#0000FF`（蓝）** |
| `.action` | **`#008000`（绿）** |
| `.observation` | **`#800080`（紫）** |
| `.conclusion` | **加粗（bold）** |

渲染函数 `addReactResponse` 按 **`response.thoughts.forEach`** 遍历，**每个 thought 后面紧跟同 index 的 action 与 observation**，最后追加 `Conclusion:`。
历史入栈时用的是 **`{ assistant: data.conclusion }`**（**只把最终结论存入历史，不存 Thought/Action/Observation**）。

> [!note] 值得注意的设计：只有 conclusion 进历史
> `conversationHistory.push({ assistant: data.conclusion });`
> **这是有意为之的 token 优化**——如果把整段 Thought/Action/Observation 都塞回历史，几轮对话就会撑爆上下文。
> **对比 5.4 存 `data.answer`、5.5 存 `data.answer`、5.6 存 `data.conclusion`**——**5.6 是三者中唯一做了"历史瘦身"的**。

**③ `react-prompt.st` 模板**（Listing 5-18，原样保留）

```
You are an AI assistant specialized in answering questions about bikes. Follow this format:
Thought: Analyze the question and consider what information is needed.
Action: Decide what to do next. Options are:
- Search: Look up information in the provided context.
- Calculate: Perform a calculation if needed.
- Conclude: If you have enough information to answer the question.
Observation: The result of your action.
Repeat the Thought/Action/Observation steps as necessary.
After your final observation, always provide a separate conclusion:
Conclusion: Summarize your findings and answer the original question directly in a concise manner.
Context:
{context}
Remember, your conclusion must always be separate from your observations and clearly marked with "Conclusion:".
```

> [!note] 考点：Action 的**三个可选动作**
> 1. **`Search`** —— 在提供的 context 中查找信息；
> 2. **`Calculate`** —— 需要时执行计算；
> 3. **`Conclude`** —— 若已有足够信息回答问题。
> **这是"让 LLM 自己决定下一步动作"的最小动作集**。真实 Agent 系统（如 LangChain Agent）的 Action 会包含**调用外部工具/API**，本书只给了这三个**纯文本层面**的动作 —— **注意：本书的 Action 并没有真正执行任何检索或计算，只是让模型按格式输出**。

> [!warning] 重要辨析：本书的 ReACT 是"格式约定"，不是"真正的 Agent 循环"
> 模板说 "Repeat the Thought/Action/Observation steps as necessary"，但**代码只做了 `chatClient.call(prompt)` 一次调用**，
> **没有任何"执行 Action → 拿到真实 Observation → 再喂回模型"的循环**。
> **所有的 Thought / Action / Observation 都是模型在一次生成中"扮演"出来的**。
> 真正的 Agent 需要在解析出 Action 后**真的去调用工具**（对应第 6 章的 [[工具调用|Function Calling]]）。**这是本书 ReACT 实现的本质局限，务必看清。**

**④ `QAReACTController.java`**（Listing 5-19）

```java
@RestController
@RequestMapping("/qareact")
public class QAReACTController {
    private final QAReACTService qaReactService;
    @Autowired
    public QAReACTController(QAReACTService qaReactService) {
        this.qaReactService = qaReactService;
    }
    @PostMapping
    public Map<String, Object> completion(@RequestBody ConversationRequest request) {
        String fullResponse = this.qaReactService.generate(
                request.getQuestion(),
                request.isStuffit(),
                request.getHistory()
        );
        Map<String, Object> responseMap = new LinkedHashMap<>();
        responseMap.put("question", request.getQuestion());
        responseMap.put("answer", fullResponse);
        return responseMap;
    }
}
```

> [!note] 对比：Controller 层的分工不同
> | Controller | 返回字段 | 是否在 Java 侧解析 |
> |---|---|---|
> | `QACOTController`（5.5） | **`question` / `chainOfThought` / `answer`** | **是**（用 `split("6\\. Final answer:")` 切分） |
> | `QAReACTController`（5.6） | **`question` / `answer`**（整段原文） | **否**（**留给 Node.js 的 `parseReactResponse` 解析**） |
> **这是一个架构选择：CoT 在服务端切分，ReACT 在 BFF 层切分。**

**⑤ `QAReACTService.java`**（Listing 5-20）

```java
@Service
public class QAReACTService {
    @Value("classpath:/prompts/react-prompt.st")
    private Resource reactPromptResource;
    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    public QAReACTService(ChatClient chatClient, VectorStore vectorStore) {
        this.chatClient = chatClient;
        this.vectorStore = vectorStore;
    }
    public String generate(String question, boolean stuffit, List<Map<String, String>> history) {
        SystemPromptTemplate systemPromptTemplate = new SystemPromptTemplate(reactPromptResource);
        Message systemMessage = systemPromptTemplate.createMessage(Map.of("context", getContext(question, stuffit)));
        List<Message> messages = new ArrayList<>();
        messages.add(systemMessage);
        // Add conversation history
        for (Map<String, String> entry : history) {
            if (entry.containsKey("user")) {
                messages.add(new UserMessage(entry.get("user")));
            }
            if (entry.containsKey("assistant")) {
                messages.add(new AssistantMessage(entry.get("assistant")));
            }
        }
        messages.add(new UserMessage(question + " Please structure your response as follows:\n" +
                    "Thought 1: [Your thought process]\n" +
                    "Action 1: [Your action]\n" +
                    "Observation 1: [Your observation]\n" +
                    "Thought 2: [Your thought process]\n" +
                    "Action 2: [Your action]\n" +
                    "Observation 2: [Your observation]\n" +
                    "... (continue as needed)\n" +
                    "Conclusion: [Your final conclusion]"));
        Prompt prompt = new Prompt(messages);
        String response = chatClient.call(prompt).getResult().getOutput().getContent();
        // Ensure there's a conclusion
        return ensureConclusion(response);
    }
    private String getContext(String query, boolean stuffit) {
        if (stuffit) {
            List<Document> similarDocuments = vectorStore.similaritySearch(query);
            return similarDocuments.stream()
                    .map(Document::getContent)
                    .collect(Collectors.joining("\n"));
        }
        return "";
    }
    private String ensureConclusion(String response) {
        if (!response.contains("Conclusion:")) {
            String[] parts = response.split("Observation ");
            if (parts.length > 1) {
                String lastObservation = parts[parts.length - 1].trim();
                response += "\nConclusion: Based on the above analysis, " + lastObservation;
            } else {
                response += "\nConclusion: Based on the available information, a specific conclusion couldn't be drawn.";
            }
        }
        return response;
    }
}
```

> [!note] 考点：`ensureConclusion` 的兜底逻辑（防御式编程范例）
> 1. 若响应**已含 `"Conclusion:"`** → 原样返回；
> 2. 否则按 **`"Observation "`** 切分：
>    - **能切出 ≥2 段** → 追加 `"\nConclusion: Based on the above analysis, " + 最后一个 Observation`；
>    - **切不出** → 追加 `"\nConclusion: Based on the available information, a specific conclusion couldn't be drawn."`
> **这是"LLM 不按格式输出时的兜底"**，与 CoT 里直接返回 `"No final answer provided."` 形成对比——**ReACT 的兜底更友好**。

> [!note] 三个 Service 的检索调用对比（一张表记牢）
> | Service | 检索查询 | system 模板 | 占位符 |
> |---|---|---|---|
> | `QAHistService`（5.4） | `similaritySearch(query)` | `system-stuff.st` / `system-generic.st` | `{context}` |
> | `QACOTService`（5.5） | `similaritySearch(bikeModel + " " + query)` | `bike-prompts.st`（`PromptTemplate`） | `{bikeModel}`、`{context}`、`{question}` |
> | `QAReACTService`（5.6） | `similaritySearch(query)` | `react-prompt.st`（`SystemPromptTemplate`） | `{context}` |

**⑥ Output（p247）**：提问 **"Can Hyperdrive Turbo X1 be used in city?"**，输出见图 5-4。

> [!info] 建议复习原书图表：第 248 页 - 图 5-4
> 一句话概括：**ReACT 交互的实际输出**（Thought / Action / Observation / Conclusion 分色展示）。
> 核心结论：**把"思考过程"结构化成 Thought/Action/Observation 后，机器可解析、人可审查**——这是从"聊天机器人"走向"Agent"的关键一步；但也暴露出**本书实现只有格式、没有真实工具调用**的局限（真正的 Action 要到第 6 章 Function Calling 才有）。

### 5.7 Conclusion（p248）

本章回顾：用 Spring AI 实现对话式 AI 系统 → 介绍对话式 AI 中各种 prompting 类型及其收益与应用（**direct、indirect、open-ended、closed-ended、contextual、clarification 等**）→ 深入搭建简单对话式 AI 系统的技术细节（环境搭建、项目初始化、分步指南）。

> [!question] 第 5 章自测
> 1. 传统 chatbot 的**三大能力缺失**是什么？Conversational AI 的**5 项改进**是什么？
> 2. 13 种 prompting 类型中，**哪几种用于"控制"、哪几种用于"推理"**？
> 3. **Constrained Prompting** 的典型业务用例？（→ 合规响应、特定格式内容生成、受控信息披露）
> 4. 5.3 的 Node 端口是多少？5.4 之后变成多少？（→ **9090 → 3000**）
> 5. 对话历史的**数据结构**是什么？（→ `[{user:...}, {assistant:...}, ...]`）
> 6. `Prompt` 里消息的**组装顺序**？（→ system → 历史 → 当前 user）
> 7. `QAHistService` 与第 4 章 `QAService` 使用的 **prompt 资源文件名**分别是什么？
> 8. 为什么"第二次问同样的问题就能答出价格"？（→ 价格**已在历史中被引入**，模型在同一上下文中纳入了它；**模型本身没有持久记忆**）
> 9. CoT 的 **6 步结构**是什么？Controller 用什么字符串切分？
> 10. `extractBikeModel` 的正则捕获**几个单词**？兜底返回什么？（→ 1~3 个；`"electric bike"`）
> 11. ReACT 的 **Thought/Action/Observation** 中，Action 有哪三个可选项？
> 12. 本书的 ReACT **有没有真正执行 Action**？（→ **没有**，只是一次 `chatClient.call()` 生成的格式文本）
> 13. `ensureConclusion` 的两级兜底分别返回什么？

---

## 第 6 章 Function Calling with Spring AI（p251）

> [!abstract] 本章主线
> 第 6 章回答第 5 章留下的那个问题：**ReACT 里的 "Action" 怎么才能真正被执行？**
> 答案就是 [[工具调用|Function Calling]]：**把 Java 方法注册给 LLM，由 LLM 决定调用哪个、并填好参数，Spring AI 负责执行并把结果回传给模型。**
>
> 本章逻辑：概念（6.1/6.2）→ 伪代码算法（6.2.1）→ Spring AI 的机制与 4 步开发法（6.3）→ **设施管理（Facilities Management）完整实战**（6.4）。
> 实战里有**三个真实函数**：`LeasingService`（查本地 Postgres REST API）、`ContactInfoService`（**Jsoup 网页抓取**）、`WeatherService`（**调外部天气 API**）——**一次演示三种"函数"来源**。

> [!tip] 本章定位
> 本章是全书**最能体现"LLM 从聊天走向 Agent"**的一章。
> 复习重点是 **6.3 的 4 步开发法**与 **6.4.1 里 `FunctionCallingService` 的 `FunctionCallbackWrapper` 注册写法**（`withName` / `withDescription` / `withResponseConverter` 三件套）。

### 6.1 Introduction（p251）

- 承上：前面章节探索了 **RAG 与对话式 AI**；本章转向现代 AI 系统的一个强大能力 —— **function calling**。
- **定义**：function calling 让 AI 模型**通过调用预定义函数与外部系统交互并执行特定任务**。
- **价值**：这个能力**架起了自然语言处理与软件系统中具体动作之间的桥梁**。
- 用 Spring AI，开发者可以利用该功能创建**更动态、更有能力**的 AI 驱动应用。

**本章将覆盖 7 项内容**（原书列出）：
1. **The concept of function calling in AI models**
2. **How Spring AI implements and facilitates function calling**
3. **Setting up a Spring AI project for function calling**
4. **Defining and implementing custom functions**
5. **Integrating function calls with AI-generated responses**
6. **Best practices and common use cases for function calling**
7. **Handling errors and edge cases in function calling scenarios**

> [!warning] 原文缺失（如实标注）
> 上述 7 项中，**第 3 项（项目搭建）、第 6 项（最佳实践与常见用例）、第 7 项（错误处理与边界情况）在原书正文中并没有对应的独立章节**——6.4 直接进入 Facilities Management 用例。
> **原书承诺的 7 项里有 3 项未落地。章节编号只到 6.4.1。**

### 6.2 The Concept of Function Calling in AI Models（p252）

**总论**：function calling 是 AI 中一项**新兴能力**，**架起自然语言理解与可执行动作之间的桥梁**。它让 AI 模型**基于用户输入或内部逻辑调用预定义函数或方法来执行特定任务**。
通过把 function calling 集成进 AI 系统，我们让模型**超越被动的信息处理**，能够**与外部系统交互并执行现实世界任务**。

#### 6.2.0 八个方面的展开（p252-257）

**1. Understanding Function Calling in AI（理解）**
- 核心：function calling 允许 AI 模型**在触发器（triggers）响应下执行特定代码块（即函数）**；
- 触发器可以是**用户命令、内部逻辑条件、或外部事件**；
- **这种能力把 AI 从纯粹的分析工具转变为软件生态中的积极参与者**，能执行**数据检索、处理与系统控制**等任务。

> [!note] 关键例子（原书给的，最好记）
> 一个客服 chatbot：
> - **传统做法**：只能从数据库检索信息来回答 FAQ；
> - **有了 function calling**：同一个 chatbot 可以执行函数来**重置用户密码、查询订单状态、或预约服务** —— 从而提供**更具交互性与实用性**的用户体验。

**2. Historical Context and Evolution（历史与演进）**
- 函数调用在编程中**不是新概念**——自**过程式与面向对象编程语言诞生**起就是基础概念；
- 但**把它集成进 AI 模型是一次重大演进**；
- 最初 AI 系统被设计成**模仿人类认知过程（学习、推理、感知）**，**没有直接交互能力**；
- function calling 的集成标志着**向"可操作 AI（operational AI）"的转变**——模型能**基于其理解与推理执行特定动作**。

**3. Technical Overview of Function Calling（技术概览，4 个组件）**

| 组件 | 说明 |
|---|---|
| **Function Definitions（函数定义）** | 为执行特定任务而编写的代码块。可以**简单**（如计算求和）也可以**复杂**（如处理一系列事务） |
| **Triggers（触发器）** | 促使 AI 调用函数的**条件或事件**；可基于**用户输入、时间条件、或模型内定义的其他标准** |
| **Function Execution Environment（函数执行环境）** | 函数执行的**上下文**，包含函数成功运行所需的**资源、权限与依赖** |
| **Response Handling（响应处理）** | 函数被调用并执行后，AI 模型必须**妥善处理响应**——包括**解释结果**并**可能基于结果采取进一步行动** |

**4. Integrating Function Calling into AI Models（集成，4 步）**

1. **Defining Functions**：开发者必须定义 AI 模型将调用的函数。这些函数应当**模块化、可复用、并为高效执行特定任务而设计**；
2. **Mapping Triggers to Functions**：识别**每个函数应在何种条件下被调用**。触发器可基于**自然语言输入、内部逻辑、或外部事件**定义；
3. **Implementing the Execution Logic**：AI 模型必须包含**在触发器满足时调用相应函数**的逻辑，这需要**把函数调用机制集成进模型架构**；
4. **Testing and Validation**：确保**函数被正确触发**且**函数按预期执行**至关重要，需要**严格的测试与验证流程**。

**5. Benefits of Function Calling in AI（4 项收益）**

| 收益 | 说明 |
|---|---|
| **Enhanced Capabilities（增强能力）** | AI 模型能执行**更广泛的任务**，在实际应用中更有用 |
| **Increased Efficiency（提升效率）** | 通过**自动化常规任务**，显著提升 AI 系统效率 |
| **Improved User Experience（改进体验）** | 让 AI 提供**更具交互性、更动态**的响应，提升用户满意度 |
| **Scalability（可扩展性）** | 使 AI 模型能**通过利用外部系统与资源**来扩展自身能力 |

**6. Challenges and Considerations（4 项挑战）**

| 挑战 | 说明 |
|---|---|
| **Security（安全）** | 确保函数调用**安全、不使系统暴露于漏洞**至关重要；需要实现**健壮的认证与授权机制** |
| **Performance（性能）** | 函数调用**可能引入延迟**，**尤其涉及外部系统时**；优化其性能对维持响应式用户体验至关重要 |
| **Complexity（复杂性）** | 集成 function calling **增加了 AI 模型的复杂度**，需要**仔细的设计与实现** |
| **Error Handling（错误处理）** | 妥善处理函数执行中可能出现的**错误与异常**，对确保 AI 系统的**可靠性**至关重要 |

**7. Real-World Applications（4 类真实应用）**

| 应用 | 具体动作 |
|---|---|
| **Customer Support（客户支持）** | AI chatbot 可调用函数执行**重置密码、预约、处理退款**等任务 |
| **Automation（自动化）** | AI 模型可自动化业务流程中的常规任务，如**生成报告、发送通知、更新记录** |
| **IoT Integration（物联网集成）** | AI 模型可与 IoT 设备交互，用于**控制家庭自动化系统、监控环境状况、管理智能家电** |
| **Healthcare（医疗）** | AI 系统可通过调用函数**预约挂号、检索患者信息、处理保险理赔**来辅助医疗 |

**8. Future Directions（4 个未来方向）**

| 方向 | 说明 |
|---|---|
| **Advanced Orchestration（高级编排）** | 开发更精密的编排机制来管理**复杂的函数调用序列** |
| **Contextual Function Calling（上下文函数调用）** | 增强 AI 模型，使其能基于**更深层的上下文理解与多轮对话**来调用函数 |
| **Interoperability（互操作性）** | 改善 AI 模型与**多样化外部系统**之间的互操作性，以扩展可能的函数调用范围 |
| **Machine Learning Integration（机器学习集成）** | 利用机器学习技术来**优化函数调用策略**并改善决策过程 |

#### 6.2.1 Function Calling Illustrated（p257）

**场景**：一个**零售用例**中的算法式处理——**基于用户意图（intent）来决定是否调用函数**。
整套流程被拆成若干**协同工作**的函数：解释用户请求 → 判定所需动作 → 生成恰当响应。

**Listing 6-1：GenAI 中函数调用的算法（伪代码，原样保留）**

```
FUNCTION process_user_query(user_input):
    // Process input and recognize intent
    intent = analyze_intent(user_input)
    IF intent requires_function_call THEN
        function_name, parameters = extract_function_info(intent, user_input)
        result = execute_function(function_name, parameters)
        response = generate_response(intent, result)
    ELSE
        response = generate_direct_response(intent, user_input)
    END IF
    RETURN response
FUNCTION analyze_intent(user_input):
    // NLP processing to determine user's intent
    tokens = tokenize(user_input)
    intent = classify_intent(tokens)
    RETURN intent
FUNCTION extract_function_info(intent, user_input):
    function_name = map_intent_to_function(intent)
    parameters = extract_parameters(user_input, function_name)
    RETURN function_name, parameters
FUNCTION execute_function(function_name, parameters):
    // Call appropriate function based on function_name
    IF function_name == "checkProductAvailability" THEN
        RETURN checkProductAvailability(parameters["product"], parameters["location"])
    ELSE IF function_name == "other_function" THEN
        // Handle other functions
    END IF
FUNCTION checkProductAvailability(product, location):
    // Actual implementation would query a database or inventory system
    // This is a simplified example
    inventory_data = query_inventory_system(product, location)
    RETURN inventory_data
FUNCTION generate_response(intent, result):
    // Use NLG techniques to create a human-readable response
    response = format_response_template(intent, result)
    RETURN response
// Main execution
user_input = "Is the iPhone 14 Pro in stock at the downtown store?"
response = process_user_query(user_input)
output(response)
```

**四个阶段（把伪代码提炼成流程）**：

| 阶段 | 函数 | 做什么 |
|---|---|---|
| ① **意图识别** | `analyze_intent` | `tokenize(user_input)` → `classify_intent(tokens)` → 得到 `intent` |
| ② **函数抽取** | `extract_function_info` | `map_intent_to_function(intent)` 得到函数名；`extract_parameters(...)` 得到参数 |
| ③ **执行** | `execute_function` | 按函数名**分派**到具体实现（如 `checkProductAvailability(product, location)`，真实实现会**查询数据库或库存系统**） |
| ④ **响应生成** | `generate_response` | 用 **NLG 技术**把结果套进 `format_response_template(intent, result)`，产出人类可读响应 |

**关键分支**：`IF intent requires_function_call THEN ... ELSE generate_direct_response(...)` ——
**不是所有查询都要调函数**；只有意图需要时才走函数路径，否则直接生成响应。

> [!note] 记忆锚点：这段伪代码与 Spring AI 实现的对应关系
> | 伪代码 | Spring AI 中的对应物 |
> |---|---|
> | `analyze_intent` + `extract_function_info` | **由 LLM 完成**（模型读 `withName` / `withDescription` + JSON Schema 自行判断） |
> | `execute_function` | **`FunctionCallbackWrapper` + `java.util.Function.apply(...)`** |
> | `generate_response` | **模型收到函数结果后再做一次生成** |
> **关键理解：Spring AI 把①②的"意图识别 + 参数抽取"交给了 LLM，开发者只写③的执行体。这正是 6.3 要讲的。**

### 6.3 How Spring AI Implements and Facilitates Function Calling（p260）

**总览**：Spring AI 让你把**自定义 Java 函数**与 LLM（**Claude-3 系列、GPT 系列、Mistral 等**）集成，使 AI 能**调用你的函数并利用外部数据/服务**。

**What You Can Do（能做什么）**

- **向 Spring AI 注册 Java 函数**；
- 函数可以**接收参数并返回结果**；
- 函数可以**访问外部数据/API**。

**How It Works（怎么运作）**

1. **训练 AI 模型识别"何时需要你的函数"**；
2. **Spring AI 负责模型与你的函数之间的通信**；
3. **模型发送一个带参数的 JSON 请求**给你的函数；
4. **你的函数处理该请求并返回响应**。

**Benefits（收益）**

- **用自定义逻辑扩展 AI 能力**；
- **在 AI 交互中访问外部数据源**；
- **构建更动态、更高级的 AI 应用**。

**How to Develop（4 步开发法，必背）**

| 步骤 | 说明 |
|---|---|
| **1** | **实现**一个 Java 函数，**带有清晰的名称（name）与描述（description）** |
| **2** | **定义函数参数**（**像 JSON schema 一样**） |
| **3** | 用 **`@Bean` 注解**把你的函数**注册为 bean** |
| **4** | 在与模型交互时，在 **prompt options 中引用该 bean 名称** |

> **Spring AI 通过处理通信与样板代码来简化开发**，让你专注于构建强大的自定义函数。

> [!info] 建议复习原书图表：第 262 页 - 图 6-1
> 一句话概括：**Spring AI 的 function calling 流程图**（Function calling with SpringAI）。
> 原书描述的 4 步流：**① chat prompt 进入 Spring AI → ② Function Registry 判定哪些函数与该 prompt 相关（函数可来自 **Spring beans** 或 **`java.util.Function` 实现**）→ ③ AI 模型处理输入，按需使用注册表中的函数 → ④ 模型生成响应并作为 chat output 输出。**
> 核心结论：**注册表（Function Registry）是 Spring AI 的枢纽——它把"Spring bean"和"java.util.Function"两种来源统一成模型可理解的函数描述。**

### 6.4 Implementing a Spring AI Function Call Application（p262）

> 本章将**借助一个用例**来实现 function calling。

#### 6.4.1 Use Case: Facilities Management（p262）

##### Introduction to Facilities Management Use Case（p262）

- **设施管理（Facilities Management）** 对大型组织是关键职能，**尤其是像美国总务管理局（GSA, US General Services Administration）这类政府机构**——它管理着**庞大的联邦建筑组合**。
- 本用例的目标是创建一个**健壮且易用的系统**，用于**管理与查询这些设施的信息**。

**本用例要演示 4 件事**：

1. **用 Postgres 中存储的数据构建一个 API**（本地托管），并在函数调用中使用它 —— **模拟数据中心里可用的数据**；
2. **抓取 GSA 网站获取联系信息** —— 演示**网页抓取（web scraping）作为一种函数调用**；
3. **调用外部天气 API** —— 演示**对外部 API 的函数调用**；
4. **在 Spring 中注册这些函数调用，让 LLM 自己判断需要调用哪个函数**。

##### GSA Facilities API（p262）

**定位**：本项目创建一个 **REST API**，用于访问**美国 GSA 租赁与拥有的建筑信息**，提供详细的设施数据，便于开发者与研究人员**以编程方式访问与分析**。

**Data Source（数据源）**
- 数据集直接来自 **GSA 的 Inventory of Owned and Leased Properties（IOLP，自有与租赁物业清单）**；
- 原始数据地址：<https://inventory.data.gov/dataset/9a9e946e-124e-46f5-a934-e458a6c1c2b2/resource/f42e1db9-50a6-4011-a683-2dbd03263490/download/2024-7-19-iolp-buildings.xlsx>
  （文件名含日期 **2024-7-19**）
- 该数据集**由 GSA 定期更新**，包含**全美联邦建筑**的全面信息。

**Technology Stack（技术栈）**

| 项 | 选型 |
|---|---|
| **API Framework** | **Spring Data REST** |
| **Database** | **PostgreSQL** |
| **Language** | **Java** |

**Data Structure（18 个字段，p264-265）**

| # | 字段 | # | 字段 |
|---|---|---|---|
| 1 | **Location code（位置代码，主键）** | 10 | **Latitude（纬度）** |
| 2 | **Real property asset name（不动产资产名称）** | 11 | **Longitude（经度）** |
| 3 | **Installation name（设施名称）** | 12 | **Building rentable square feet（可租赁平方英尺）** |
| 4 | **Owned or leased（自有或租赁）** | 13 | **Available square feet（可用平方英尺）** |
| 5 | **GSA region（GSA 区域）** | 14 | **Construction date（建造日期）** |
| 6 | **Street address（街道地址）** | 15 | **Congressional district（国会选区）** |
| 7 | **City（城市）** | 16 | **Congressional district representative name（国会选区代表姓名）** |
| 8 | **State（州）** | 17 | **Building status（建筑状态）** |
| 9 | **Zip code（邮编）** | 18 | **Real property asset type（不动产资产类型）** |

**API Usage（用法）**

```
GET http://localhost:8081/buildings/search/byCity?city=anchorage
```

**Listing 6-2：示例输出（JSON，原样保留）**

```json
{
  "_embedded" : {
    "buildings" : [ {
      "realPropertyAssetName" : "3000 C STREET",
      "installationName" : "NA",
      "ownedOrLeased" : "L",
      "gsaRegion" : "10",
      "streetAddress" : "3000 C ST",
      "city" : "ANCHORAGE",
      "state" : "AK",
      "zipcode" : "99503     ",
      "latitude" : 61.1930468,
      "longitude" : -149.88742,
      "buildingRentableSquareFeet" : 14805.0,
      "availableSquareFeet" : 0.0,
      "constructionDate" : 2000,
      "congressionalDistrict" : "0200",
      "congressionalDistrictRepresentativeName" : "Mary Peltola",
      "buildingStatus" : "Active              ",
      "realPropertyAssetType" : "BUILDING  ",
      "_links" : {
        "self" : {
          "href" : "http://localhost:8081/buildings/AK3414"
        },
        "building" : {
          "href" : "http://localhost:8081/buildings/AK3414"
        }
      }
    }
  }
}
```

> [!note] 观察点（真实数据里能看出来的细节）
> - 端口是 **8081**（与 Spring AI 主应用的 **8080** 区分开）；
> - 返回体是 **Spring Data REST 的标准 HAL 格式**（`_embedded` / `_links`）；
> - 主键形如 **`AK3414`**（州代码 + 编号）；
> - **数据未做 trim**：`"zipcode" : "99503     "`、`"buildingStatus" : "Active              "`、`"realPropertyAssetType" : "BUILDING  "` **都带尾部空格**——这是真实政府数据的常见脏数据形态，也正是 4.4.2 "Inconsistent Data" 的实证。

**Getting Started（4 步）**
1. 从 GitHub 克隆仓库：<https://github.com/banup-kubeforce/functioncallinginspringai.git>
2. 确保系统已安装 **Java 与 PostgreSQL**；
3. 在 **application properties** 中配置数据库连接；
4. 用**偏好的 IDE 或命令行**运行应用。

##### Spring AI Code（p266）

**要创建 3 个函数**来演示 Spring AI 的 function calling 能力，主题都是设施管理：**Leasing Service、Contact Service、Weather Service**。
这些服务会在 **`FunctionCallingService`** 中被调用，并通过 **`FunctionCallingController`** 暴露为 API。

**Prerequisites**
1. **GitHub 上的代码**（<https://github.com/banup-kubeforce/functioncallinginspringai.git>）：a. **data service**；b. **本项目代码**；
2. **OpenAI API key**（<https://openai.com/index/openai-api/>）。

###### 1. LeasingService.java（p267）

**Overview**：Leasing Service 用于**按城市查询提供建筑租赁信息**，从而支持设施管理。该服务**与外部 API 交互**以获取并处理**指定城市中可用建筑**的数据。实现为 **Spring Boot service**，利用 **RESTful 通信**完成功能。

**Listing 6-3**

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import java.util.List;
import java.util.function.Function;
@Service
public class LeasingService implements Function<LeasingService.Request, LeasingService.Response> {
    private static final Logger log = LoggerFactory.getLogger(LeasingService.class);
    private final RestClient restClient;
    public LeasingService() {
        this.restClient = RestClient.create("http://localhost:8081/buildings");
    }
    @Override
    public Response apply( LeasingService.Request request) {
        log.info("Building Request: {}",request);
        LeasingService.Response response = restClient.get()
                .uri("/search/byCity?city={question}", request.city)
                .retrieve()
                .body(Response.class);
        log.info("Building API Response: {}", response);
        return response;
    }
}
```

**Key Components**

| 组件 | 说明 |
|---|---|
| **Logging** | `Logger` 用于记录 **incoming 请求与响应**，便于**追溯与调试** |
| **RestClient** | 配置为与外部租赁 API 交互，地址 **`http://localhost:8081/buildings`** |
| **apply 方法** | 处理 incoming 请求 → **发起 REST 调用抓取建筑数据** → 返回响应 |

> [!note] 考点：函数的形态
> **`implements Function<Request, Response>`** —— 标准的 **`java.util.Function`** 接口。
> 对照 6.3 图 6-1：**函数可来自 "Spring beans 或 `java.util.Function` 实现"**，`LeasingService` **两者都是**（`@Service` + `implements Function`）。
> 请求/响应用 **Java `record`** 定义，**字段即 JSON schema**——这就是 6.3 第 2 步"像 JSON schema 一样定义参数"的落地方式。

> [!warning] 易错点：URI 模板变量名是 `{question}`，但传的是 `request.city`
> `.uri("/search/byCity?city={question}", request.city)` —— **占位符名叫 `question`，实参却是城市名**。
> 语法上没错（占位符名任意），但**语义误导**，且与 `WeatherService` 里的 `{q}` 命名不统一。**原书代码风格不一致，照抄时注意。**

###### 2. ContactInfoService.java（p269）

**Overview**：Contact Info Service 用于**抓取并检索**与外部网站上"自有与租赁物业清单"相关的**联系信息**。它抽取**姓名、电话、邮箱、区域**等详情，并以**结构化格式**提供。
实现为 **Spring Service + `implements Function`**，使用 **Jsoup 库**连接指定 URL、从网页抓取所需联系信息、并以结构化响应返回。

**Listing 6-4**

```java
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;
@Service
public class ContactInfoService implements Function<ContactInfoService.Request, ContactInfoService.Response> {
    private static final Logger log = LoggerFactory.getLogger(ContactInfoService.class);
    private static final String URL = "https://www.gsa.gov/about-us/contact-us/contact-information-for-inventory-of-owned-and-lea";
    @Override
    public Response apply(Request request) {
        log.info("Contact Info Request: {}", request);
        try {
            Document doc = Jsoup.connect(URL).get();
            Elements rows = doc.select("table[summary='Contact information for Inventory of Owned and Leased Properties'] tbody tr");
            List<ContactInfo> contacts = new ArrayList<>();
            for (Element row : rows) {
                Elements columns = row.select("td");
                if (columns.size() == 4) {
                    String region = columns.get(0).text();
                    String name = columns.get(1).text();
                    Element contactInfoColumn = columns.get(2);
                    String states = columns.get(3).text();
                    String phone = contactInfoColumn.select("a[href^=tel]").first() != null
                            ? contactInfoColumn.select("a[href^=tel]").first().text()
                            : "";
                    String email = contactInfoColumn.select("a[href^=mailto]").text();
                    ContactInfo contact = new ContactInfo(region, name, phone, email, states);
                    contacts.add(contact);
                }
            }
            Response response = new Response(contacts);
            log.info("Contact Info Response: {}", response);
            return response;
        } catch (IOException e) {
            log.error("Error scraping webpage", e);
            return new Response(new ArrayList<>());
        }
    }
    public record Request(String dummy) {} // You might not need any input for this function
    public record Response(List<ContactInfo> contacts) {}
    public record ContactInfo(String region, String name, String phone, String email, String states) {}
}
```

**Key Components**

| 组件 | 说明 |
|---|---|
| **Logging** | 记录 incoming 请求/响应 **以及抓取过程中遇到的任何错误** |
| **Jsoup** | 用于**连接外部 URL** 并**解析 HTML 内容**以抽取联系信息 |
| **Scraping Logic** | `apply` 方法**连接 URL → 选取相关表格行 → 遍历它们**抽取联系详情并存入 list |
| **Response Structure** | 响应包含 **`ContactInfo` record 列表**，每条含 **region / name / phone / email / states** |

**抓取逻辑的三个关键选择器（原样记忆）**：

| 目标 | Jsoup 选择器 |
|---|---|
| 定位表格行 | **`table[summary='Contact information for Inventory of Owned and Leased Properties'] tbody tr`** |
| 抽取电话 | **`a[href^=tel]`**（取 `first()`，**为 null 时回退为空串 `""`**） |
| 抽取邮箱 | **`a[href^=mailto]`** |

- **行结构**：只处理 **`columns.size() == 4`** 的行，四个 `<td>` 依次是 **region(0) / name(1) / contactInfo(2) / states(3)**。
- **异常处理**：`catch (IOException e)` → **记 error 日志 + 返回空的 `new Response(new ArrayList<>())`**（**不抛异常，保证函数总有返回**）。

> [!note] 考点：`Request(String dummy)` —— 无参函数怎么表达？
> 原书注释：**"You might not need any input for this function"**。
> 因为 `java.util.Function` **必须有一个入参类型**，所以用一个**占位 record `Request(String dummy)`**。
> **这是"LLM 函数签名必须有参数"约束下的变通写法。**

> [!warning] 原文问题：URL 被截断（如实标注）
> `private static final String URL = "https://www.gsa.gov/about-us/contact-us/contact-information-for-inventory-of-owned-and-lea"` ——
> **末尾停在 `...owned-and-lea`，明显被截断**（完整应为 `...owned-and-leased-properties` 之类）。
> **原书排版把长 URL 截断了，实际使用需要补全。**

###### 3. WeatherService.java（p272）

**Overview**：Weather Service 用于**获取并提供指定城市的当前天气信息**。通过**与第三方天气 API 集成**，展示**外部数据源如何在 Spring Boot 应用中被利用**。
实现为 **Spring Service + `implements Function`**，与**外部天气 API** 交互取回数据并以结构化格式返回。

**Listing 6-5**

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import java.util.function.Function;
/*
   Weather API
   https://www.weatherapi.com/api-explorer.aspx
 */
@Service
public class WeatherService implements Function<WeatherService.Request, WeatherService.Response> {
    private static final Logger log = LoggerFactory.getLogger(WeatherService.class);
    private final RestClient restClient;
    private final WeatherConfigProperties weatherProps;
    public WeatherService(WeatherConfigProperties props) {
        this.weatherProps = props;
        log.debug("Weather API URL: {}", weatherProps.apiUrl());
        log.debug("Weather API Key: {}", weatherProps.apiKey());
        this.restClient = RestClient.create(weatherProps.apiUrl());
    }
    @Override
    public Response apply(WeatherService.Request weatherRequest) {
        log.info("Weather Request: {}",weatherRequest);
        Response response = restClient.get()
                .uri("/current.json?key={key}&q={q}", weatherProps.apiKey(), weatherRequest.city())
                .retrieve()
                .body(Response.class);
        log.info("Weather API Response: {}", response);
        return response;
    }
    // mapping the response of the Weather API to records. I only mapped the information I was interested in.
    public record Request(String city) {}
    public record Response(Location location,Current current) {}
    public record Location(String name, String region, String country, Long lat, Long lon){}
    public record Current(String temp_f, Condition condition, String wind_mph, String humidity) {}
    public record Condition(String text){}
}
```

**Key Components**

| 组件 | 说明 |
|---|---|
| **Logging** | 记录 incoming 请求/响应，以及**调试信息如 API URL 与 key** |
| **RestClient** | 使用 **`WeatherConfigProperties` 提供的 base URL 与 API key** 与外部天气 API 交互 |
| **apply 方法** | 处理 incoming 请求 → 发 REST 调用获取当前天气 → 返回响应 |
| **WeatherConfigProperties** | 该配置类**持有 API URL 与 key**，用于**认证并与天气 API 交互** |

**Response Structure（响应结构）**

| record | 字段 |
|---|---|
| **`Location`** | **`name`、`region`、`country`、`lat`、`lon`**（城市、区域、国家、地理坐标） |
| **`Current`** | **`temp_f`、`condition`、`wind_mph`、`humidity`**（温度、风况、湿度、天气的文字描述） |
| **`Condition`** | **`text`** |

- **API 端点**：**`/current.json?key={key}&q={q}`**；天气 API 文档：<https://www.weatherapi.com/api-explorer.aspx>
- 原书注释（值得记）：**"mapping the response of the Weather API to records. I only mapped the information I was interested in."** —— **只映射你感兴趣的字段**，不必全量映射。

> [!warning] 原文可疑：`lat` / `lon` 声明为 `Long`（显式标注）
> ```java
> public record Location(String name, String region, String country, Long lat, Long lon){}
> ```
> WeatherAPI 的 `lat` / `lon` 返回的是**小数**（如 `61.1930468`、`-149.88742`，与 GSA 数据里的同款坐标一致）。
> **`Long` 是整型，反序列化小数会失败**。
> **此处大概率应为 `Double` / `Float`。原书代码存疑，照抄前请核对。**
> 另注：`temp_f` / `wind_mph` / `humidity` 声明为 **`String`** 也是"能解析就行"的宽松写法（WeatherAPI 实际返回数值）。

###### 4. FunctionCallingService.java（p275）

**Overview**：Function Calling Service 是**核心组件**，演示**用 Spring AI 的 function calling 能力集成并编排多个服务**。它协调 **Leasing Service、Contact Info Service、Weather Service** 之间的交互，并通过 **`FunctionCallingController`** 把它们的功能作为 API 暴露。
该类是一个 Spring Service，**利用 `ChatClient` 与 OpenAI 的 chat 模型交互**，使**基于用户消息调用特定函数**成为可能。

**Listing 6-6**

```java
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.messages.UserMessage;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.model.function.FunctionCallbackWrapper;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.ai.openai.OpenAiChatOptions;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import java.util.List;
@Service
public class FunctionCallingService {
    private final ChatClient chatClient;
    private final LeasingService leasingService; ;
    private final WeatherService weatherService;
    private final ContactInfoService contactInfoService;
    private final OpenAiChatModel chatModel;
    public FunctionCallingService(ChatClient chatClient, LeasingService leasingService, WeatherService weatherService, ContactInfoService contactInfoService, OpenAiChatModel chatModel) {
        this.chatClient = chatClient;
        this.leasingService = leasingService;
        this.weatherService = weatherService;
        this.contactInfoService = contactInfoService;
        this.chatModel = chatModel;
    }
    public String generate(String message){
        UserMessage userMessage = new UserMessage(message);
       // ChatResponse response = chatClient.call(new Prompt(List.of(userMessage),OpenAiChatOptions.builder().withFunction("rectangleAreaFunction").build()));
/*
        var promptOptions = OpenAiChatOptions.builder()
                .withFunctionCallbacks(List.of(FunctionCallbackWrapper.builder(new MockWeatherService())
                            .withName("CurrentWeatherService")
                            .withDescription("Get the Weather in location")
                            .withResponseConverter((response) -> "" + response.temp())
                            .build()))
                .build();
*/
        var promptOptions = OpenAiChatOptions.builder()
                .withFunctionCallbacks(List.of(
                            FunctionCallbackWrapper.builder(leasingService)
                                    .withName("LeasingService")
                                    .withDescription("Get the buildings in a city")
                                    .withResponseConverter((response) -> "" + response._embedded().buildings())
                                    .build(),
                            FunctionCallbackWrapper.builder(contactInfoService)
                                    .withName("ContactInfoService")
                                    .withDescription("Get contact information for GSA regions")
                                    .withResponseConverter((response) -> {
                                        StringBuilder result = new StringBuilder();
                                        for (ContactInfoService.ContactInfo contact : response.contacts()) {
                                            result.append(String.format("Region: %s\nName: %s\nPhone: %s\nEmail: %s\nStates: %s\n\n",
                                                    contact.region(), contact.name(), contact.phone(), contact.email(), contact.states()));
                                        }
                                        return result.toString();
                                    })
                                    .build(),
                            FunctionCallbackWrapper.builder(weatherService)
                                    .withName("WeatherService")
                                    .withDescription("Get the weather for a city")
                                    .withResponseConverter((response) -> "" + response.current())
                                    .build()
                ))
                .build();
        ChatResponse response = chatModel.call(new Prompt(List.of(userMessage), promptOptions));
        return response.getResult().getOutput().getContent().toString();
    }
}
```

**Key Components**

| 组件 | 说明 |
|---|---|
| **ChatClient** | 与 **OpenAI chat 模型**交互，发送用户消息并接收响应 |
| **Service Integration** | `LeasingService`、`ContactInfoService`、`WeatherService` **被注入**本服务，使其功能可被访问与协调 |
| **PromptOptions** | 为每个服务配置 **`FunctionCallbackWrapper`**，指定**服务名、描述、以及响应转换逻辑** |
| **generate 方法** | 处理 incoming 用户消息 → **构造 prompt options** → **调用 chat model** 获得相应服务响应 |

**Response Conversion（响应转换，三个服务各自的转换器）**

| 服务 | 转换逻辑 |
|---|---|
| **LeasingService** | 把响应转成**建筑列表的字符串表示**：`(response) -> "" + response._embedded().buildings()` |
| **ContactInfoService** | 转成**每个区域的格式化联系信息字符串**：遍历 `response.contacts()`，用 `String.format("Region: %s\nName: %s\nPhone: %s\nEmail: %s\nStates: %s\n\n", ...)` 拼接 |
| **WeatherService** | 转成**当前天气信息的字符串表示**：`(response) -> "" + response.current()` |

> [!note] 核心考点：`FunctionCallbackWrapper` 的三件套（必背）
> ```java
> FunctionCallbackWrapper.builder(服务实例)
>     .withName("...")            // ① 函数名：LLM 用它来"点名"
>     .withDescription("...")     // ② 描述：LLM 靠它判断"何时该调"
>     .withResponseConverter(...) // ③ 响应转换器：把 Java 对象压成喂回模型的字符串
>     .build()
> ```
> **三个 `withName` 分别是 `LeasingService` / `ContactInfoService` / `WeatherService`；**
> **三个 `withDescription` 分别是：**
> - **`"Get the buildings in a city"`**
> - **`"Get contact information for GSA regions"`**
> - **`"Get the weather for a city"`**
>
> **关键理解：`withDescription` 就是给 LLM 看的"函数说明书"——写得好不好直接决定模型能否选对函数。这是 function calling 里最重要的提示词工程。**

> [!warning] 易错点 / 原文瑕疵（3 处，显式标注）
> 1. **`ChatClient chatClient` 被注入但从未使用**——`generate()` 实际用的是 **`chatModel.call(...)`**（`OpenAiChatModel`）。**该字段是死代码。**
> 2. **`private final LeasingService leasingService; ;`** —— **多了一个分号**（原书排版瑕疵）。
> 3. **`import org.springframework.web.reactive.function.client.WebClient;`** —— **导入了但未使用**。
> 另外注释里保留了两段**被废弃的写法**：`withFunction("rectangleAreaFunction")`（旧 API）与 `MockWeatherService`（`CurrentWeatherService` 示例）。**这两个是 Spring AI 早期 API 的痕迹，不要使用。**

> [!note] 考点：`chatModel.call(...)` vs 前面章节的 `chatClient.call(...)`
> - 第 3-5 章用 **`chatClient.call(prompt)`**（`ChatClient` 抽象）；
> - 第 6 章用 **`chatModel.call(prompt)`**（具体的 **`OpenAiChatModel`**）。
> **原因：function calling 需要传 `OpenAiChatOptions`（含 `withFunctionCallbacks`），这个选项类是 OpenAI 专属的。**
> **代价：一旦用上厂商专属能力，就从"可移植抽象"退回"厂商具体 API"。这是本章最重要的架构取舍。**

###### 5. FunctionCallingController.java（p279）

**Overview**：Function Calling Controller 是** web 层**，把 Leasing / Contact Info / Weather 三个服务的功能通过 **RESTful API** 暴露出来。它作为**客户端与底层服务之间的接口**，**基于用户查询**促进无缝交互与数据检索。

**Listing 6-7**

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import java.util.LinkedHashMap;
import java.util.Map;
@RestController
@RequestMapping("/fc")
public class FunctionCallingController {
    private final FunctionCallingService functionCallingService;
    @Autowired
    public FunctionCallingController(FunctionCallingService functionCallingService) {
        this.functionCallingService = functionCallingService;
    }
    @GetMapping
    public Map completion(
            @RequestParam(value = "question", defaultValue = "What are the buildings available in the city") String question) {
        String answer = this.functionCallingService.generate(question);
        Map map = new LinkedHashMap();
        map.put("question", question);
        map.put("answer", answer);
        return map;
    }
}
```

| 要素 | 值 |
|---|---|
| 类级映射 | **`@RequestMapping("/fc")`** |
| 方法级映射 | **`@GetMapping`（无 path）** → 实际端点 = **`/fc`** |
| 参数 | **`question`**，默认值 **`"What are the buildings available in the city"`** |
| 返回 | `LinkedHashMap`：`question` + `answer` |

> [!warning] 原文矛盾：端点到底是 `/fc` 还是 `/generate`？（显式标注，三处不一致）
> 1. **代码**：`@RequestMapping("/fc")` + `@GetMapping`（无参）→ **实际端点是 `/fc`**；
> 2. **"Key Components" 文字**：却说 **`@GetMapping("/generate")` 暴露 `/generate` 端点**；
> 3. **"Endpoint Description" 文字**：又说 **`/generate` 接受 GET 请求与 `message` 参数**；
> 4. 而 **`app.js` 实际调用的是 `http://localhost:8080/fc?question=...`**，参数名是 **`question`** 而非 `message`。
> **结论：真实可用端点是 `GET /fc?question=...`；书中两段文字描述的 `/generate` 与 `message` 与代码不符，属原书文字错误。**

##### AI Chat UI（p283）

**Introduction**：AI Chat UI 提供**交互式界面**，让用户与设施管理系统中集成的 AI 驱动服务通信。该 UI 由 **HTML 结构 + 客户端 JavaScript（处理交互）+ 一个 app script（管理与后端服务通信）** 组成。

###### 1. index.html（p283）

**Listing 6-8**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Chatbot</title>
    <style>
        #chatbox {
            height: 400px;
            overflow-y: auto;
            border: 1px solid #ccc;
            padding: 10px;
            margin-bottom: 10px;
        }
        table {
            border-collapse: collapse;
            width: 100%;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }
        th {
            background-color: #f2f2f2;
        }
    </style>
</head>
<body>
<div id="chatbox"></div>
<input type="text" id="userInput" placeholder="Type your message...">
<button onclick="sendMessage()">Send</button>
<script src="https://cdnjs.cloudflare.com/ajax/libs/marked/2.0.3/marked.min.js"></script>
<script src="client.js"></script>
</body>
</html>
```

**Key Components**

| 组件 | 说明 |
|---|---|
| **Chatbox** | id 为 `chatbox` 的 `div`，用于显示聊天消息；样式为**固定高度、可滚动、带边框** |
| **User Input** | id 为 `userInput` 的输入框，供用户键入消息 |
| **Send Button** | 触发 **`sendMessage()`** 发送用户消息的按钮 |
| **External Scripts** | 引入 **marked 库（用于 Markdown 解析）** 与 **client.js** |

> [!note] 观察：本章 UI 加了**表格样式**（`table` / `th` / `td` / `th{background:#f2f2f2}`）
> 因为 function calling 返回的**设施列表/联系信息很适合用表格呈现**，LLM 会输出 Markdown 表格，前端用 **marked 2.0.3** 渲染。
> **这是一个很实用的工程细节：让 LLM 输出 Markdown 表格 + 前端渲染，比手写 HTML 省事得多。**

###### 2. client.js（p284）

**Listing 6-9**

```javascript
function sendMessage() {
    const userInput = document.getElementById('userInput');
    const chatbox = document.getElementById('chatbox');
    const question = userInput.value.trim();
    if (question) {
        // Display user message
        chatbox.innerHTML += `<p><strong>You:</strong> ${question}</p>`;
        // Call the API
        fetch(`/ask?question=${encodeURIComponent(question)}`)
            .then(response => response.json())
            .then(data => {
                // Use marked library to render Markdown, including tables
                const renderedAnswer = marked(data.answer);
                chatbox.innerHTML += `<p><strong>AI:</strong> ${renderedAnswer}</p>`;
                chatbox.scrollTop = chatbox.scrollHeight;
            })
            .catch(error => {
                console.error('Error:', error);
                chatbox.innerHTML += '<p><strong>AI:</strong> Sorry, I encountered an error.</p>';
            });
        userInput.value = '';
    }
}
// Add event listener for Enter key
document.getElementById('userInput').addEventListener('keypress', function(event) {
    if (event.key === 'Enter') {
        sendMessage();
    }
});
```

**Key Components**

| 组件 | 说明 |
|---|---|
| **sendMessage Function** | 获取用户输入 → **用用户消息更新 chatbox** → 用 **fetch 请求**把消息发到后端 |
| **Fetch Request** | 把用户消息发到 **`/generate` 端点**（**注：代码里实际是 `/ask`**）并处理响应以在 chatbox 显示 |
| **Chatbox Updates** | **动态**把用户消息与 bot 消息加入 chatbox |

> [!warning] 原文矛盾（如实标注）
> "Key Components" 写 **"Sends the user's message to the `/generate` endpoint"**，但 **Listing 6-9 的代码里是 `fetch('/ask?question=...')`**。
> **代码实际用 `/ask`**（Node BFF 的端点），文字描述与代码不符。

###### 3. App.js（p287）

**Listing 6-10**

```javascript
const express = require('express');
const path = require('path');
const axios = require('axios');
const cors = require('cors');
const app = express();
const port = 9090;
app.use(cors());
app.use(express.static('public'));
async function callExternalAPI(question) {
    try {
        const response = await axios.get(`http://localhost:8080/fc?question=${encodeURIComponent(question)}`);
        return response.data.answer;
    } catch (error) {
        console.error('Error calling external API:', error);
        return 'Sorry, I encountered an error while processing your request.';
    }
}
app.get('/ask', async (req, res) => {
    const question = req.query.question;
    if (!question) {
        return res.status(400).json({ error: 'Question is required' });
    }
    const answer = await callExternalAPI(question);
    res.json({ answer });
});
app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'public', 'index.html'));
});
app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});
```

**Key Components**

| 组件 | 说明 |
|---|---|
| **Express Setup** | 搭建 Express 服务器处理 HTTP 请求 |
| **`/generate` Endpoint**（文字描述） | 处理到 `/generate` 端点的 GET 请求……（**注：代码里实际是 `/ask`**） |
| **Axios** | 用于向后端服务发 HTTP 请求 |

> [!warning] 原文矛盾（同上，显式标注）
> "Key Components" 又写成了 **`/generate` Endpoint**，但 **Listing 6-10 代码里是 `app.get('/ask', ...)`**，且转发目标为 **`http://localhost:8080/fc?question=...`**。
> **第 6 章的端点命名在"代码 vs 文字"之间反复不一致（`/fc` vs `/generate` vs `/ask`）**。复习时以**代码**为准：
> **浏览器 `/` → Node `:9090` → `GET /ask?question=` → Spring `:8080` → `GET /fc?question=` → `FunctionCallingService`。**

###### 4. Integration and Workflow（p288）

**四步工作流**：

1. **User Interaction**：用户在输入框键入消息并点击发送按钮；
2. **Client-Side Processing**：`client.js` 中的 `sendMessage` 函数处理用户输入，并**通过 fetch 请求发到后端**；
3. **Server-Side Handling**：`app.js` 处理该请求，**转发给后端服务**，并返回响应；
4. **Response Display**：客户端脚本用 **bot 的响应更新 chatbox**。

##### Output（p289）

- UI 与示例输出见 **图 6-2**；
- 示例对话输出见 **图 6-3**（p290）。

> [!info] 建议复习原书图表：第 262 / 289 / 290 页 - 图 6-1 / 6-2 / 6-3
> 一句话概括：图 6-1 是 **function calling 的四步流程**（prompt → Function Registry 选函数 → 模型处理 → 输出）；图 6-2/6-3 是**设施管理聊天 UI 的实际输出**。
> 核心结论：**LLM 在这里做的是"路由 + 参数填充"，真正的活儿（查库、抓网页、调天气 API）全由 Java 函数干**——模型不再编造数据，而是**如实转述函数返回的结果**。这正是 function calling 消灭幻觉的根本机制。

> [!question] 第 6 章自测
> 1. function calling 的**四个技术组件**是什么？（→ 函数定义、触发器、执行环境、响应处理）
> 2. 集成 function calling 的 **4 步**是什么？
> 3. function calling 的 **4 项收益**与 **4 项挑战**？
> 4. 6.2.1 伪代码里，**不需要调函数时**走哪个分支？（→ `generate_direct_response`）
> 5. Spring AI 开发函数的 **4 步**是什么？（→ 实现函数带 name/description → 定义参数如 JSON schema → `@Bean` 注册 → prompt options 引用 bean 名）
> 6. 图 6-1 里 **Function Registry 的两种函数来源**？（→ Spring beans / `java.util.Function` 实现）
> 7. GSA 数据集叫什么？**18 个字段**能说出几个关键项？
> 8. GSA Facilities API 的**端口与查询 URL**？（→ `8081`；`/buildings/search/byCity?city=anchorage`）
> 9. `ContactInfoService` 抓取电话/邮箱的 **Jsoup 选择器**？（→ `a[href^=tel]` / `a[href^=mailto]`）
> 10. 三个函数的 **`withName` 与 `withDescription`** 分别是什么？
> 11. `FunctionCallingService` 实际调用的是 **`chatClient` 还是 `chatModel`**？为什么？
> 12. 真实可用的 Spring 端点是 **`/fc` 还是 `/generate`**？（→ **`/fc`**）
> 13. 完整的请求链路（浏览器 → 各层 → Spring）是怎样的？

---

## 第 7 章 Productionizing Spring AI（p291）

> [!tip] 本章定位
> 第 7 章是全书从「demo 跑通」走向「生产上线」的转折点，主线是 **治理 → 运维 → 提示治理 → 扩展 → 安全 → 性能 → 综合代码**。复习时抓三件硬货：① **6 大监管主题**与其对应工具；② **LLMOps vs MLOps 的 11 个对比维度**；③ 7.8 那套注解组合（`@PreAuthorize` / `@Cacheable` / `@Async` / `@Retryable` / `@Transactional(readOnly=true)`）。本章代码量集中在 7.4.2 与 7.8，是唯一把 evaluator 真正跑起来的地方。

### 7.1 Introduction（p291）

AI 模型从开发走向生产，必须解决 **鲁棒性（robustness）、可扩展性（scalability）、合规部署（ethical deployment）** 三件事。原书把 productionizing 拆成四大板块：

| 板块 | 定义 | 关键组成（原书列举） |
|---|---|---|
| **AI Governance** | 监督 AI 系统开发与部署的**策略、流程与控制**框架，确保负责任、合乎伦理、符合法律法规 | ① Ethical Guidelines 伦理准则 ② Regulatory Compliance 法规合规（如 GDPR）③ Risk Management 风险管理（偏见、数据安全、意外后果）④ Transparency and Accountability 可解释与可问责 ⑤ Continuous Monitoring 持续审计 |
| **Prompt Governance**（p292） | 对生成式模型所用 prompt 的**管理与监督**，保证可靠、准确、合乎伦理 | ① Prompt Testing 严格测试 ② Evaluation Metrics（precision / recall / F1）③ Bias and Fairness ④ Version Control（prompt 也要版本化）⑤ User Feedback Integration |
| **Scaling AI Systems**（p293） | 在负载与数据量上升时维持性能与可靠性 | ① Infrastructure Optimization（云、[[Kubernetes]]、容器化）② Model Optimization（pruning 剪枝 / quantization 量化 / distillation 蒸馏）③ Data Management（高效数据管道与存储）④ Load Balancing ⑤ Monitoring and Alerting |
| **Security and Privacy**（p293） | 保护敏感数据、维持用户信任 | ① Data Encryption（静态 + 传输）② Access Controls ③ Data Anonymization（GDPR）④ Threat Detection（AI 驱动安全工具实时检测）⑤ Regular Audits |

> [!note] 考点：Prompt Governance 的 5 个方面（p292）
> Prompt Testing / Evaluation Metrics / Bias and Fairness / **Version Control** / User Feedback Integration。其中「prompt 也要做版本控制」最容易被忽略——原书把它和代码版本控制并列，是 [[提示工程]] 工程化的第一步。

> [!warning] 易错点
> 7.1 的「Prompt Governance 关键组成」与 7.4 开头（p315）**几乎逐字重复**，原文把同一段列了两次。不要把 7.4 当成新内容，它只是把 7.1 的 5 条搬过来再落地到代码。

### 7.2 AI Governance（p294）

原书对 AI 治理的动机给得很直白：确保 GenAI 应用 **工作在受限上下文（bounded context）内、不产生幻觉（hallucinate）**，并且 **满足监管要求**。

> [!note] 定义一句话
> AI Governance = 让模型「只在边界内说话」+「说得清为什么」+「说错了有人负责」。

#### 7.2.1 Common Regulatory Themes（p295）

全球监管文件反复出现的 **6 大主题**（必背）：

| # | 主题 | 核心要求 | 复习抓手 |
|---|---|---|---|
| 1 | **Explainability and Interpretability** 可解释性 | AI 要能用人类可理解的方式给出决策理由 | 对应工具：LIME / SHAP / ELI5 / InterpretML / AI Explainability 360 |
| 2 | **Justifiability and Conceptual Soundness** 合理性与概念健全 | 系统建立在健全原则之上，决策在逻辑与伦理上可被证成；底层概念与方法必须有效、有依据 | 对应工具：Model Cards / Deon / Datasheets for Datasets |
| 3 | **Fairness and No Unjust Bias** 公平无偏 | 不得因 race / gender / age / religion 等受保护特征歧视个人或群体 | 对应工具：Fairlearn / AI Fairness 360 / Aequitas / What-If Tool |
| 4 | **Customer Transparency and Recourse** 客户透明与救济 | 向客户公开 AI 如何参与影响其利益的决策，并提供**质疑与补救**渠道 | 对应工具：GDPR 合规工具（OneTrust、TrustArc）、客户反馈系统、自动决策解释生成器 |
| 5 | **Robustness, Reliability, and Stability** 鲁棒/可靠/稳定 | 在各种条件下、随时间推移保持准确有效，不出现意外失败或输出大幅漂移 | 对应工具：MLflow / Kubeflow / Seldon Core / Prometheus |
| 6 | **Accountability** 可问责 | 明确 AI 决策的责任链条：谁对输出负责、出错如何纠正 | 对应工具：GitLab/GitHub、Jira、Datadog、Splunk |

> [!note] 记忆法
> 6 个主题可以串成「说得清（1）→ 站得住（2）→ 不偏心（3）→ 敢公开（4）→ 不掉线（5）→ 有人扛（6）」。

#### 7.2.2 Action Plan for the Enterprise（p296）

给企业落地的 **10 步行动计划**（step-by-step）：

| 步骤 | 名称 | 具体动作 |
|---|---|---|
| 1 | **Assessment and Gap Analysis** | 按 6 大主题逐条评估现有 AI 系统与实践；识别 gap |
| 2 | **Establish Governance Structure** | 成立 AI 伦理委员会或指定责任团队；定义治理角色与职责 |
| 3 | **Develop Policies and Guidelines** | 针对每个主题起草明确政策；制定开发/部署/使用指南 |
| 4 | **Implementation Strategy** | 对每个主题制定具体动作（见下表 a–f，含工具清单） |
| 5 | **Training and Education**（p300） | 面向员工做主题培训；用 workshop / seminar 建立意识 |
| 6 | **Continuous Monitoring and Improvement** | 为每个主题设定 KPI；定期 review 并更新实践 |
| 7 | **Stakeholder Engagement** | 与客户、监管方、同行互动；参与 AI 伦理论坛 |
| 8 | **Documentation and Reporting** | 维护 AI 系统完整文档；定期产出合规报告 |
| 9 | **Risk Management** | 对 AI 系统做风险评估；为已识别风险准备缓释策略 |
| 10 | **External Validation**（p301） | 考虑第三方审计或认证；请外部专家评审 |

**第 4 步的 6 个子项与工具（p297-299，高频考点）**

| 子项 | 动作 | 推荐工具（原书给出） |
|---|---|---|
| a) Explainability and Interpretability | 部署决策过程可视化工具；培训开发者掌握 XAI 技术 | 1. LIME（`https://www.mdpi.com/2504-4990/3/3/27`）2. SHAP 3. ELI5（`https://arxiv.org/abs/1907.09190`）4. InterpretML（`https://interpret.ml/`）5. IBM AI Explainability 360（`https://aix360.res.ibm.com/`） |
| b) Justifiability and Conceptual Soundness | 建立模型与方法论的评审流程；记录模型选型理由 | 1. Model Cards 文档框架 2. Deon 数据科学伦理清单（`https://deon.drivendata.org/`）3. Datasheets for Datasets（`https://arxiv.org/abs/1803.09010`） |
| c) Fairness and No Unjust Bias | 在 AI 管道中植入偏见检测工具；定期做公平性审计 | 1. Fairlearn（微软）2. AI Fairness 360（IBM）3. Aequitas（`http://aequitas.dssg.io`）4. What-If Tool（Google） |
| d) Customer Transparency and Recourse | 编写清晰的 AI 使用说明材料；建立客户质疑 AI 决策的流程 | 1. GDPR 合规工具（OneTrust、TrustArc）2. 客户反馈管理系统 3. 自动决策解释生成器 |
| e) Robustness, Reliability, and Stability | 实施严格测试规程；建立 AI 性能监控系统 | 1. MLflow（模型生命周期）2. Kubeflow（部署 ML 工作流）3. Seldon Core（部署与监控）4. Prometheus（监控告警） |
| f) Accountability | 建立 AI 系统的责任链；实施日志与审计机制 | 1. GitLab / GitHub（版本控制与协作）2. Jira（项目与 issue 跟踪）3. Datadog（日志监控）4. Splunk（数据监控分析） |

> [!tip] 落地提示
> 原书强调：这份计划是**框架**，具体细节与优先级必须按企业规模、行业、AI 成熟度裁剪——不要照抄 10 步。

#### 7.2.3 Regulations Across the Globe（p301）

> [!info] 建议复习原书图表：第 301 页 - 表 7-1「Global regulations impacting GenAI and LLMs」
> 核心结论：各国对 GenAI / LLM 的监管是**分地区、分年份陆续出台**的，企业做跨境部署时必须逐地区核对。

> [!warning] 语料缺失（如实标注）
> 表 7-1 在提取出的纯文本语料中**只有一个 `-` 字符**，表格正文（国家 / 法规名称 / 年份）未被抽取出来，PDF 该页可能是图片型表格或提取失败。**此处不臆造内容**，复习请回到原书第 301 页看表。

### 7.3 LLM Ops（p301）

LLMOps = 一套**专门针对 LLM** 在生产环境中部署、管理、优化的**实践与技术**，覆盖从开发训练到部署、监控、持续改进的**整个生命周期**。

#### 7.3.1 What Is LLMOps（p302）

- 全称：**Large Language Model Operations**。
- 覆盖全生命周期：development → training → deployment → monitoring → continuous improvement。
- 关注 LLM 特有的挑战：模型是 **complex, data-intensive** 的。

#### 7.3.2 LLMOps vs. MLOps（p302）

两者都是 operations 框架，但服务对象不同。原书给出 **11 个对比维度**（必背表格）：

| # | 维度 | LLMOps | MLOps |
|---|---|---|---|
| 1 | **Scope and Focus** | 聚焦 GPT/BERT 等 LLM 的部署、管理、优化；特定挑战是 fine-tuning、prompt management、大规模推理服务；专项实践含提示工程、上下文窗口处理、模型版本变体、伦理使用 | 面向**通用 ML 模型**；覆盖数据预处理、训练、验证、部署、监控与 CI/CD；实践含数据/模型版本化、自动重训、漂移监控、可复现性 |
| 2 | **Lifecycle Management** | 模型部署（高算力 + 高效推理）、Prompt Management、**Fine-Tuning** 预训练模型、Inference Optimization（蒸馏 / 量化）、Ethical and Responsible AI（偏见与不当内容） | Data Management、Model Training（超参调优与资源管理）、Model Deployment、Monitoring and Maintenance、Automation and CI/CD |
| 3 | **Tools and Technologies** | Transformer 库、分布式训练框架、LLM 专用推理基础设施、Prompt 工程平台 | DVC（数据版本）、TensorFlow / PyTorch（训练）、Kubeflow / MLflow（部署）、Prometheus / Grafana（监控） |
| 4 | **Challenges and Considerations** | Resource Intensive（训练与推理算力高）、Ethical Use（偏见与不当内容）、Scalability（推理扩展不降质） | Data Quality、Reproducibility、Model Drift |
| 5 | **Fine-Tuning** | 从**预训练基础模型**（如 GPT）出发，用少量领域数据微调即可高性能 | 也做微调，但模型种类更广，通常需要更多数据预处理与特征工程 |
| 6 | **Human Feedback** | 用 [[RLHF]]（Reinforcement Learning from Human Feedback）提升开放式、主观性任务表现 | 也有人工反馈，但多为结构化形式（如监督学习的标注数据集） |
| 7 | **Hyperparameter Tuning** | 调 batch size、learning rate、模型架构等**显著影响性能与成本**的超参 | 同样重要，但横跨更多模型与算法，各有超参集合 |
| 8 | **Performance Metrics** | **BLEU**、**ROUGE** 等 NLP 专用指标，需要谨慎解读 | accuracy、precision、recall、F1、ROC-AUC 等更广泛的指标 |
| 9 | **Prompt Engineering** | **高度依赖** prompt 模板设计，用于抑制幻觉与数据泄露 | 基本不涉及；改为特征工程与模型选择 |
| 10 | **LLM Chains or Pipelines** | 把多次 LLM 调用或与外部系统集成为链，常用 **LangChain** | 构建端到端 ML 管道（数据接入→预处理→训练→评估→部署），常用 Kubeflow、MLflow |
| 11 | **Computational Resource Management** | 大量用 GPU 做数据并行；用模型压缩、蒸馏降低推理成本 | 也要管资源，但模型规模跨度更大，需在 CPU / GPU / 内存之间权衡成本与性能 |

> [!note] 一句话区分
> **MLOps 管「训练出来的模型」，LLMOps 管「提示出来的行为」**。LLMOps 新增的独有环节是 Prompt Management 与 RLHF，独有的指标是 BLEU / ROUGE。

> [!warning] 易错点
> 原书第 5 项说 LLMOps「用相对更少的数据与算力达到高性能」——这是相对**从头训练**而言；不要理解成 LLM 微调很便宜，第 4、11 项明确说它是 resource intensive。

#### 7.3.3 Metrics to Consider When Working with LLMs（p308）

原书按 **7 组**给出指标体系（p308-311）：

| 组别 | 指标 | 要点 |
|---|---|---|
| **Core Performance** 核心性能 | 1. Accuracy 2. BLEU（机器翻译质量）3. ROUGE（输出与参考答案的 overlap，常用于摘要）4. Perplexity（**越低越好**）5. F1 Score（适合不平衡数据）6. Precision / Recall | Perplexity 衡量概率模型对样本的预测能力 |
| **Resource Utilization** 资源利用（p309） | 1. Inference Latency 推理延迟 2. Throughput 每秒推理数 3. Memory Usage 4. Compute Utilization（GPU/TPU 利用率） | 这 4 个直接决定推理成本 |
| **Model Training and Tuning** | 1. Training Time 2. Hyperparameters（learning rate、batch size、epochs）3. Loss Function（看收敛）4. Gradient Norms（诊断梯度消失/爆炸） | |
| **Data Quality and Distribution**（p310） | 1. Input Data Quality 2. Distribution Shifts 分布漂移 3. Outliers and Anomalies | |
| **User Interaction and Feedback** | 1. User Feedback 定性反馈 2. Engagement Metrics 参与度与满意度 3. Error Analysis | |
| **Ethical and Bias Considerations** | 1. Fairness Metrics（跨人群）2. Content Safety（不生成有害内容）3. Transparency | |
| **Operational Metrics** | 1. Deployment Stability 2. Scalability 3. Cost Efficiency | |
| **LLM 专属指标**（p311） | 1. Token-Level Accuracy 2. Context Window Utilization（上下文窗口利用率）3. Prompt Effectiveness（prompt 是否 elicit 出期望回答） | 这三个是 LLM 才有、传统 ML 没有的 |

> [!question] 自测
> 1. 为什么 ROUGE 常用于摘要而 BLEU 常用于翻译？
> 2. Perplexity 是越高越好还是越低越好？
> 3. 三个「LLM 专属指标」分别解决什么问题？

#### 7.3.4 Tools for LLMOps（p311）

> [!info] 建议复习原书图表：第 311-315 页 - 表 7-2「Tools that can be leveraged to implement an LLMOps process within an enterprise」
> 核心结论：LLMOps 工具链按 **9 大类**组织，企业选型时按类目各挑一个即可拼出完整流水线。

**表 7-2 全量工具清单（按类目整理）**

| Category 类目 | Tools 工具 | 说明要点 |
|---|---|---|
| **Model Training and Fine-Tuning** 训练与微调 | Hugging Face Transformers | 提供预训练模型与微调/部署工具 |
| | OpenAI API | 通过 API 访问 GPT-3 / GPT-4，用于集成与微调 |
| | Google Cloud AI Platform | 依托健壮基础设施训练部署大模型 |
| | Amazon SageMaker | 训练、部署、管理 ML 模型（含 LLM）的完整套件 |
| | IBM Watsonx | 企业级 AI 平台，含 LLM 工具 |
| | TensorFlow | 开源 ML 框架，用于训练与微调 LLM |
| | PyTorch | 另一个主流开源框架 |
| **Deployment and Inference** 部署与推理 | Microsoft Azure Machine Learning | 部署 LLM，含模型管理与监控 |
| | Ray Serve | 高可扩展、低延迟的模型服务（含 LLM） |
| | TorchServe | 灵活易用的 PyTorch 模型服务工具 |
| | AWS SageMaker Inference | 可扩展且安全的 LLM 部署 |
| | Google Cloud AI Platform Prediction | 支持 LLM 部署与服务 |
| **Prompt Engineering and Management** 提示工程与管理 | LangChain | 创建把多次 LLM 调用串起来的 pipeline |
| | PromptLayer | 管理、优化与**版本化** prompt |
| | Microsoft Prompt Flow | 管理与优化 LLM prompt |
| | LangSmith | 高级 prompt 工程、管理与优化工具 |
| | OpenAI's Prompt Library | 面向不同任务与领域的预置 prompt 集合 |
| **Monitoring and Optimization** 监控与优化 | Weights & Biases | 跟踪实验、可视化性能、协作 |
| | Neptune.ai | 跟踪并可视化 LLM 性能指标与超参 |
| | Fiddler AI | 模型监控与可解释性工具 |
| | Evidently AI | LLM 性能与数据质量的监控分析 |
| | Hugging Face's Model Evaluation | 评估与对比 LLM 性能 |
| **Data Management** 数据管理 | DVC (Data Version Control) | 管理数据、模型与实验，保证可复现 |
| | Pachyderm | 大数据集的数据版本与 lineage 追踪 |
| | Apache Hudi | 管理数据湖，提供数据版本与治理 |
| | Delta Lake | 大数据集的版本、治理与可靠性 |
| **Ethical and Bias Considerations** 伦理与偏见 | IBM Watson OpenScale | 监控 AI 模型的公平性、偏见检测与可解释性 |
| | Aequitas | 开源偏见与公平性审计工具包 |
| | AI Fairness 360 | 开源偏见检测与缓释工具包 |
| | Fairlearn | Python 包，提供公平性指标与偏见缓释 |
| **Resource Management** 资源管理 | KubeFlow | 在 [[Kubernetes]] 上部署、扩展、管理 ML 工作流 |
| | Apache Spark | 分布式计算，用于训练大模型与管理数据集 |
| | Ray | 高性能计算框架，扩展 LLM 训练与部署 |
| | Dask | 并行计算库，扩展数据处理与模型训练 |
| **Collaboration and Experimentation** 协作与实验 | Google Colab | 云端 notebook，协作开发与实验 |
| | Jupyter Notebooks | 开发、分享代码与数据分析、可视化 |
| | GitHub Codespaces | 云端开发环境 |
| | Replit | 云端协作编码、实验与部署平台 |
| **Integration and Automation** 集成与自动化 | Airflow | 编写、调度、监控工作流，自动化 LLM 训练与部署管道 |
| | MLflow | 管理 ML 生命周期（实验、可复现、部署） |
| | Zapier | 通过集成各类工具实现工作流自动化 |
| | MLOps | 自动化 ML 生命周期（含 LLM 训练与部署）的实践与工具集合 |

> [!warning] 原文瑕疵（如实标注）
> 表 7-2 的「Integration and Automation」类目里，原书把 **「MLOps」本身当成一个工具条目**列出（与 Airflow、MLflow、Zapier 并列），语义上是把概念与工具混排。此外表标题英文为 "Tools that **be** leveraged"（缺 can），为原文笔误。

### 7.4 Prompt Governance (Testing and Evaluation)（p315）

对生成式模型所用 prompt 的**管理与监督**，确保其 reliability / accuracy / ethical use。五个关键方面：**Prompt Testing**、**Evaluation Metrics**（precision、recall、F1）、**Bias and Fairness**、**Version Control**、**User Feedback Integration**（与 7.1 重复，见上文易错点）。

#### 7.4.1 Prompt Governance in Spring AI（p316）

**Spring AI** 通过 **`RelevancyEvaluator`** 接口落地提示治理，包路径：`org.springframework.ai.evaluation`。

**1）`Evaluator` 接口（`Evaluator.java`）** —— 函数式接口，只有一个方法：

```java
public interface Evaluator {
    EvaluationResponse evaluate(EvaluationRequest evaluationRequest);
}
```

由 `RelevancyEvaluator` 类实现。

**2）`RelevancyEvaluator`** —— 判断「回答是否与问题相关（基于给定上下文）」：

```java
public RelevancyEvaluator(ChatClient.Builder chatClientBuilder)
```

- **构造函数**：接收 `ChatClient.Builder`，用于创建做评估用的 chat client。注意这里传的是 **Builder 而非 ChatClient**。
- **`evaluate()` 方法**执行顺序（4 步）：
  1. 从 `EvaluationRequest` 中取出 response 与 context；
  2. 用**预定义 prompt 模板**拼出查询；
  3. 发给 chat client 并取回评估回答；
  4. **把回答解释成 yes / no**，构造并返回 `EvaluationResponse`。
- **`doGetSupportingData()`**：protected 方法，从 `EvaluationRequest` 中提取支撑数据（context）。

**3）`EvaluationRequest`** —— 评估输入，三个字段：

| 字段 | 含义 |
|---|---|
| `userText` | 原始提问 |
| `dataList` | `List<Content>`，即检索到的上下文 |
| `responseContent` | 待评估的回答 |

**4）`EvaluationResponse`** —— 评估输出，四个字段：

| 字段 | 类型 | 本实现中的取值 |
|---|---|---|
| `pass` | boolean | 是否通过相关性检查 |
| `score` | float | **0 或 1**（二值，非连续评分） |
| `feedback` | String | **本实现为空** |
| `metadata` | Map | **本实现为空** |

> [!warning] 易错点（高频）
> `RelevancyEvaluator` 的判定**本质上是让 LLM 回答 yes/no**，`score` 只有 0 / 1，`feedback` 与 `metadata` 在本实现里**永远是空**。所以不要指望它给出「相似度 0.73」这类细粒度分数——它只能做**通过/不通过**的二元判定。

#### 7.4.2 Let's Code（p318）

**前置条件（Prerequisites）**

1. OpenAI API key；
2. 从 GitHub 拉代码：`https://github.com/banup-kubeforce/ragwithevaluator.git`；
3. **pgvector + `bikes.json`**（沿用第 4 章的向量库数据）；
4. Postgres 数据库。

**a. pom.xml（Listing 7-1，p318）**

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.3</version>
    <relativePath/>
</parent>
<groupId>com.example</groupId>
<artifactId>spring-ai-rag</artifactId>
<version>0.0.1-SNAPSHOT</version>
<properties>
    <java.version>17</java.version>
</properties>
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>1.0.0-SNAPSHOT</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <!-- spring-boot-starter-web / spring-boot-starter-actuator -->
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-openai-spring-boot-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-pgvector-store-spring-boot-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-pdf-document-reader</artifactId>
    </dependency>
    <!-- spring-boot-starter-test (test scope) -->
</dependencies>
<repositories>
    <repository>
        <id>spring-milestones</id>
        <url>https://repo.spring.io/milestone</url>
        <snapshots><enabled>false</enabled></snapshots>
    </repository>
    <repository>
        <id>spring-snapshots</id>
        <url>https://repo.spring.io/snapshot</url>
        <releases><enabled>false</enabled></releases>
    </repository>
</repositories>
```

> [!note] 考点
> 与第 3、4 章版本对照记忆：这里用的是 **`spring-boot-starter-parent` 3.2.3 + `spring-ai-bom` `1.0.0-SNAPSHOT`**（快照版，必须配 `spring-snapshots` 仓库），Java 17。第 3 章示例用的是 `0.8.1`。**同一本书里存在两套版本**，复习时不要混。

**b. 用 JUnit 做测试与评估：`ChatbotTests.java`（Listing 7-2，p322）**

```java
@SpringBootTest
public class ChatbotTests {
    @Autowired private ChatModel chatModel;
    @Autowired private DataController dataController;
    @Autowired private VectorStore vectorStore;

    @Test
    //@Disabled("Run test manually when you add your API KEY to application.yml")
    void testEvaluation() {
        //dataController.delete();
        //dataController.load();
        String userText = "What is CVS's annual turover?";
        ChatResponse response = ChatClient.builder(chatModel)
                .build().prompt()
                .advisors(new QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults()))
                .user(userText)
                .call()
                .chatResponse();

        var relevancyEvaluator = new RelevancyEvaluator(ChatClient.builder(chatModel));
        EvaluationRequest evaluationRequest = new EvaluationRequest(userText,
                (List<Content>) response.getMetadata()
                        .get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS),
                response.toString());
        EvaluationResponse evaluationResponse = relevancyEvaluator.evaluate(evaluationRequest);

        System.out.println("Response " + evaluationResponse);
        System.out.println("Score: " + evaluationResponse.getScore());
        System.out.println("Feedback:" + evaluationResponse.getFeedback());
        assertTrue(evaluationResponse.isPass(), "Response is not relevant to the question");
    }
}
```

**关键调用链（背下来）**

1. `ChatClient.builder(chatModel).build().prompt()` → `.advisors(new QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults()))` → `.user(userText)` → `.call()` → `.chatResponse()`；
2. 从 `response.getMetadata().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS)` 取出**被检索到的文档**（强转成 `List<Content>`）；
3. `new EvaluationRequest(userText, 检索文档列表, response.toString())`；
4. `new RelevancyEvaluator(ChatClient.builder(chatModel)).evaluate(...)`；
5. `assertTrue(evaluationResponse.isPass(), ...)`。

> [!warning] 原文瑕疵（如实标注）
> ① 测试用例里的 prompt 写作 `"What is CVS's annual turover?"` —— **turover 为 turnover 的拼写错误**；后文 p325 写的是 `"What is CVS's annual turnover"`，同一页内两种写法。
> ② 代码里 `//@Disabled(...)` 被注释掉才能手动跑测试；原书正文要求「确保这一行是注释状态」，与默认注释掉的写法一致，但**加了 API key 后不注释会直接跑失败**，注意 IDE 里手动放开的是注释、不是注解。
> ③ `dataController.delete()` / `dataController.load()` 两行默认注释——**首次运行必须先 load 向量库**，否则评估拿不到 `RETRIEVED_DOCUMENTS`。

**运行方式**：在 IDE（IntelliJ IDEA / Eclipse）中右键 `ChatbotTests` 类或 `testEvaluation` 方法 → Run / Debug → 在测试结果面板查看状态与断言错误。

> [!info] 建议复习原书图表：第 325 页 - 图 7-1「Output of a positive prompt valuation result」
> 核心结论：向量库已灌入 `bikes.json`，正向 prompt **"What is the cheapest bike?"** 的评估结果为 **pass**（相关）。

> [!info] 建议复习原书图表：第 325 页 - 图 7-2「Output of a negative prompt valuation result」
> 核心结论：负向 prompt **"What is CVS's annual turnover"** 与自行车数据无关，评估 **不通过**——这说明 evaluator 能识别「检索不到相关文档却硬答」的场景。

**c. 通过 URL 暴露测试与评估**：需要新增 `QAController` 与 `QAService` 两个类。

**`QAController.java`（Listing 7-3，p326）**

```java
@RestController
@RequestMapping("/qa")
public class QAController {
    private final QAService qaService;
    private final ChatModel chatModel;

    @Autowired
    public QAController(QAService qaService, ChatModel chatModel) { ... }

    @GetMapping
    public Map completion(
            @RequestParam(value = "question", defaultValue = "What is the cheapest bike?") String question,
            @RequestParam(value = "stuffit", defaultValue = "true") boolean stuffit) {
        String answer = this.qaService.generate(question, stuffit);
        Map map = new LinkedHashMap();
        map.put("question", question);
        map.put("answer", answer);
        return map;
    }

    @GetMapping("/test")
    public ChatResponse testResponse(
            @RequestParam(value = "question", defaultValue = "What is the cheapest bike?") String question,
            @RequestParam(value = "stuffit", defaultValue = "true") boolean stuffit) {
        return qaService.generateTestResponse(question, stuffit);
    }

    @GetMapping("/evaluate")
    public Map<String, Object> evaluateResponse(
            @RequestParam(value = "question", defaultValue = "What is the cheapest bike?") String question,
            @RequestParam(value = "stuffit", defaultValue = "true") boolean stuffit) {
        ChatResponse response = qaService.generateTestResponse(question, stuffit);
        var relevancyEvaluator = new RelevancyEvaluator(ChatClient.builder(chatModel));
        EvaluationRequest evaluationRequest = new EvaluationRequest(question,
                (List<Content>) response.getMetadata().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS),
                response.toString());
        EvaluationResponse evaluationResponse = relevancyEvaluator.evaluate(evaluationRequest);
        Map<String, Object> result = new LinkedHashMap<>();
        result.put("question", question);
        result.put("answer", response.getResult().getOutput().getContent());
        result.put("isRelevant", evaluationResponse.isPass());
        result.put("evaluationScore", evaluationResponse.getScore());
        result.put("evaluationFeedback", evaluationResponse.getFeedback());
        return result;
    }
}
```

三个端点对照：

| 端点 | 返回 | 说明 |
|---|---|---|
| `GET /qa` | `Map`（`LinkedHashMap`，question + answer） | 只返回答案文本 |
| `GET /qa/test` | `ChatResponse` 对象 | 返回完整响应对象（含 metadata） |
| `GET /qa/evaluate` | `Map<String,Object>` | 额外给出 `isRelevant` / `evaluationScore` / `evaluationFeedback` |

**`QAService.java`（Listing 7-4，p330）**

```java
@Service
public class QAService {
    private final ChatModel chatModel;
    private final VectorStore vectorStore;

    @Autowired
    public QAService(ChatModel chatModel, VectorStore vectorStore) { ... }

    public String generate(String message, boolean stuffit) {
        ChatResponse response = generateTestResponse(message, stuffit);
        return response.getResult().getOutput().getContent();
    }

    public ChatResponse generateTestResponse(String message, boolean stuffit) {
        ChatClient chatClient = ChatClient.builder(chatModel).build();
        if (stuffit) {
            return chatClient.prompt()
                    .advisors(new QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults()))
                    .user(message)
                    .call()
                    .chatResponse();
        } else {
            return chatClient.prompt()
                    .user(message)
                    .call()
                    .chatResponse();
        }
    }
}
```

> [!note] 考点：`stuffit` 开关
> `stuffit = true` → 挂 `QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults())`，走 [[RAG]]（把检索到的文档「塞进」prompt）；`stuffit = false` → 直接把用户消息发给模型，**不带上下文**。这个开关是**对比实验的关键**：同一个问题分别跑 true / false，就能看出 RAG 带来的相关性差异。

> [!info] 建议复习原书图表：第 333 页 - 图 7-3「Output of a positive valuation of response through an API」
> 核心结论：Postman 调 `/qa/evaluate`，正向问题返回 `isRelevant: true`。

> [!info] 建议复习原书图表：第 334 页 - 图 7-4「Output of a negative prompt valuation of response through an API」
> 核心结论：负向问题（与自行车无关）返回 `isRelevant: false`，验证 API 路径与 JUnit 路径结论一致。

### 7.5 Scaling Spring AI（p334）

**Spring AI** 建立在 [[Spring Boot]] 之上，天然继承其扩展特性；但**还有 5 类组件需要单独规划扩展**：

| # | 组件 | Purpose 作用 | Scaling Considerations 扩展考量 | Examples 举例 |
|---|---|---|---|---|
| 1 | **Vector Databases** [[向量数据库]] | 存储与查询高维向量，支撑语义搜索与相似度匹配 | ① Horizontal Scaling 向量跨节点分布 ② Indexing Strategies（**HNSW、IVF**）③ Caching 内存缓存热点向量 ④ Batch Operations 批量插入/更新优化 | Pinecone、Weaviate、Milvus、Qdrant |
| 2 | **Databases**（function calling 用到时） | 存储在 AI 操作中会被查询/更新的结构化数据 | ① Read Replicas 读写分离 ② Sharding 分库分表 ③ Connection Pooling 连接池抗高并发 ④ Query Optimization 定期调优查询与索引 | PostgreSQL、MySQL、MongoDB |
| 3 | **Document Stores**（RAG / function calling 用到时） | 存放非结构化或半结构化文档，用于上下文增强 | ① Distributed Storage 分布式文件系统 ② Caching 文档缓存降延迟 ③ Indexing 全文搜索引擎 ④ Compression 压缩省存储与传输 | Elasticsearch、Apache Solr、MongoDB |
| 4 | **LLMs** | 自然语言理解与生成的核心模型 | ① Model Parallelism 跨 GPU/TPU 切分 ② Inference Optimization（量化、剪枝）③ Caching 常见查询响应缓存 ④ Load Balancing 多实例分发 | OpenAI GPT、Google PaLM、Anthropic Claude |
| 5 | **APIs** | 供外部系统与 AI 应用交互的接口 | ① Rate Limiting 限流防滥用 ② API Gateways（流量、安全、监控）③ Versioning 版本管理 ④ Caching 响应缓存 ⑤ Asynchronous Processing 用消息队列处理长任务 | Spring Cloud Gateway 等 |

**7 条通用扩展策略（p337-338）**

1. **Microservice Architecture**：拆成可独立扩展的小服务；
2. **Containerization**：用 Docker 保证跨环境一致性；
3. **Orchestration**：用 [[Kubernetes]] 做容器的自动伸缩与管理；
4. **Monitoring and Observability**：对所有组件做全面监控以定位瓶颈；
5. **Global Distribution**：用 CDN 与地理分布式实例降低延迟；
6. **Fault Tolerance**：circuit breakers（熔断）、retries（重试）、fallback（降级）；
7. **CI/CD**：自动化测试与部署，支持频繁可靠更新。

> [!question] 自测
> 1. 向量库的两类索引策略是什么？（→ HNSW、IVF）
> 2. 「文档存储」与「向量数据库」在 RAG 里分别承担什么角色？
> 3. 5 类组件里，哪一类需要 Model Parallelism？（→ LLM 本身）

### 7.6 Security in Spring AI（p338）

原书给出 **20 条安全措施**（p338-343）：

| # | 措施 | 具体做法 |
|---|---|---|
| 1 | **Authentication and Authorization** | Spring Security 做认证；OAuth 2.0 + OpenID Connect 做 token 认证；RBAC 做细粒度授权；可用 JWT 做无状态认证 |
| 2 | **API Security** | 全链路 HTTPS/TLS；API key 或客户端证书；API gateway（如 Spring Cloud Gateway）集中执行安全策略；限流防滥用与 DDoS |
| 3 | **Input Validation and Sanitization** | 校验清洗所有用户输入防注入；用 Spring 的 `@Valid` 自动 bean 校验；为 AI 特有输入写自定义校验器 |
| 4 | **Secure Configuration Management** | Spring Cloud Config 集中加密配置；**禁止硬编码** API key / 密码；用环境变量或 Vault（HashiCorp Vault）存密钥 |
| 5 | **Data Protection** | 静态与传输加密；用 Spring Data 的 auditing 能力追踪数据访问与修改；日志与输出中做**数据脱敏 masking** |
| 6 | **Model Security** | 防止模型被未授权访问或窃取；模型版本化 + 访问控制；高度敏感模型考虑加密 |
| 7 | **Prompt Injection Prevention** | 对发往模型的 prompt 做严格输入校验；用 sandbox 隔离潜在恶意 prompt；内容过滤阻止生成有害内容 |
| 8 | **Audit Logging** | 记录所有安全相关事件；用 Spring AOP 做切面日志；集中日志系统（如 ELK） |
| 9 | **Secure Communication with External Services** | 服务间用 mTLS；用 Spring Cloud Circuit Breaker 安全处理外部服务失败 |
| 10 | **Container Security** | 最小基础镜像减小攻击面；CI/CD 中做容器扫描；使用 Pod Security Policies 等 K8s 安全特性 |
| 11 | **Dependency Management** | 定期升级依赖打补丁；在构建管道中用 OWASP Dependency-Check；提供 SBOM（软件物料清单）保证透明 |
| 12 | **Privacy Compliance** | 适当做数据匿名化；符合 GDPR、CCPA；提供数据主体访问请求与「被遗忘权」机制 |
| 13 | **Secure Development Practices** | 安全编码规范；定期安全代码评审；CI/CD 集成静态代码分析工具 |
| 14 | **AI-Specific Security Considerations** | 防 **model inversion attacks**（模型反演）；训练数据保护考虑**差分隐私**；监控模型异常行为或输出 |
| 15 | **Access Control for AI Capabilities** | 对不同 AI 功能做细粒度访问控制；用 Spring Security **方法级安全**控制具体 AI 操作 |
| 16 | **Secure Model Deployment** | 模型更新与部署走安全通道；用完整性校验确保模型未被篡改 |
| 17 | **Error Handling and Information Disclosure** | 自定义错误处理防止信息泄露；用 `@ControllerAdvice` 做全局异常处理 |
| 18 | **Security Headers** | 配置 Content Security Policy、X-Frame-Options 等；用 Spring Security 的 header 配置 |
| 19 | **Monitoring and Incident Response** | 实时安全监控与告警；制定并定期演练 incident response plan |
| 20 | **Regular Security Assessments** | 定期渗透测试与漏洞评估；定期做安全审计 |

**在 Spring AI 中落地这 20 条的 5 条路径（p343）**

1. 用 **Spring Security 与 Spring Boot 的集成**快速启用安全特性；
2. 用 Spring Security 的 **OAuth2 支持**实现 OAuth 2.0 与 OIDC；
3. 用 **Spring Cloud Security** 实现分布式系统安全模式；
4. 实现自定义 `SecurityConfigurer` 类定义应用专属安全规则；
5. 用 **Spring AOP** 处理审计日志等横切安全关注点。

> [!warning] 记忆与易错
> ① 第 7 条 **Prompt Injection** 与第 3 条 Input Validation 不同：前者针对「用户用自然语言劫持模型指令」，后者针对传统注入（SQL/XSS）。
> ② 第 14 条是 **AI 特有**的三件事：模型反演、**差分隐私**、异常输出监控。
> ③ 原书提醒：安全是**持续过程**，要随威胁演进不断复核。

### 7.7 Performance Optimization in Spring AI（p344）

原书给出 **20 类性能手段**（p344-348）：

| # | 类别 | 具体手段 |
|---|---|---|
| 1 | **AI Model Optimization** | 量化 Quantization（FP32 → INT8 提速）、剪枝 Pruning、蒸馏 Distillation、响应缓存、批处理 Batching |
| 2 | **Database Optimization** | 热点字段建索引；Spring Data JPA 查询优化；配 **HikariCP** 连接池；Hibernate 二级缓存；用 `Pageable` 分页 |
| 3 | **Vector Store Optimization** | 用 ANN 算法（**HNSW、IVF**）；内存缓存热点向量；批量插入/更新；大规模场景用分布式向量库 |
| 4 | **JVM Tuning** | 选配合适 GC（如 **G1GC**）；优化堆大小等内存参数；`-XX:+TieredCompilation` 改善 JIT |
| 5 | **Asynchronous Processing** | `@Async` 非阻塞；`CompletableFuture` 并行处理；高并发用 Spring WebFlux 响应式 |
| 6 | **Caching Strategies** | Spring Cache 抽象 + Redis 分布式缓存；本地高性能缓存用 **Caffeine**；关键数据做 cache warming 预热 |
| 7 | **Load Balancing and Clustering** | Spring Cloud Load Balancer 客户端负载均衡；有状态应用做 session replication / sticky sessions；用 Spring Session 做分布式会话 |
| 8 | **Connection Pooling** | 为外部服务（模型服务器、API）配置连接池；`WebClient` 配连接池提升 HTTP 效率 |
| 9 | **Optimized Data Serialization** | 用 Protocol Buffers / MessagePack 等高效格式；用 JSON views 只序列化必要字段 |
| 10 | **Compression** | HTTP 响应开启 **GZIP**；服务间大数据传输做压缩 |
| 11 | **Lazy Loading** | Spring Data JPA 关联关系懒加载；资源密集型 bean 懒初始化 |
| 12 | **Profiling and Monitoring** | Spring Boot Actuator 取指标；Spring Cloud Sleuth + Zipkin 分布式追踪；YourKit / JProfiler 定位瓶颈 |
| 13 | **API Optimization** | 用 GraphQL 灵活取数；Spring Data projections 只取所需字段；大数据集做 **API pagination** |
| 14 | **In-Memory Data Grids** | Hazelcast 或 Apache Ignite 做分布式缓存与计算 |
| 15 | **Optimized Logging** | 日志用异步 appender；合理设置日志级别降低 I/O |
| 16 | **Thread Pool Optimization** | 按场景配置优化线程池；高并发场景用 **虚拟线程（Project Loom）** |
| 17 | **Resource Management** | try-with-resources 正确关闭资源；资源密集型外部服务用连接池 |
| 18 | **CDNs** | 静态资产走 CDN，API 缓存也可考虑 |
| 19 | **Database Query Optimization** | 数据库特有优化（如 PostgreSQL 的 **JSONB** 存半结构化数据）；大数据集做分区 |
| 20 | **AI-Specific Optimizations** | 高效 tokenization 与预处理管道；用优化过的数值计算库（BLAS、cuDNN） |

**在 Spring AI 中落地的 6 条（p348-349）**

1. 用 Spring Boot 的 **auto-configuration** 拿到开箱即用的性能；
2. 用 **Spring Cloud** 的分布式系统模式提升性能；
3. 用 **Spring Data repositories** 做高效数据库操作；
4. 用 **Spring Cache** 做缓存，并用 Spring Cloud 做分布式扩展；
5. 高并发场景用 **Spring WebFlux** 响应式编程；
6. 用 **Spring Boot Actuator** 做性能监控与指标。

> [!note] 与第 2 章呼应
> 7.7 的第 5 条（WebFlux）、第 6 条（Actuator，注意 7.4.2 的 pom 里就引了 `spring-boot-starter-actuator`）都能在第 2 章 2.3 / 2.7 找到对应实践，复习时可交叉对照。

### 7.8 Let's Code (Scaling, Security, and Performance)（p349）

把 7.5 / 7.6 / 7.7 全部落到 `QAController` 与 `QAService` 两个类上。

**a. `QAController.java`（Listing 7-5，p349）**

```java
@RestController
@RequestMapping("/api/v1/qa")
@Validated
public class QAController {
    private final QAService qaService;

    @Autowired
    public QAController(QAService qaService) { this.qaService = qaService; }

    @GetMapping
    @PreAuthorize("hasRole('USER')")
    @Cacheable(value = "qaResponses", key = "#question + #stuffit")
    public ResponseEntity<Map<String, String>> completion(
            @RequestParam @NotBlank String question,
            @RequestParam(defaultValue = "true") boolean stuffit) {
        String answer = this.qaService.generate(question, stuffit);
        return ResponseEntity.ok(Map.of("question", question, "answer", answer));
    }

    @GetMapping("/test")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<ChatResponse> testResponse(
            @RequestParam @NotBlank String question,
            @RequestParam(defaultValue = "true") boolean stuffit) {
        return ResponseEntity.ok(qaService.generateTestResponse(question, stuffit));
    }

    @GetMapping("/evaluate")
    @PreAuthorize("hasRole('ADMIN')")
    @Async
    public CompletableFuture<ResponseEntity<Map<String, Object>>> evaluateResponse(
            @RequestParam @NotBlank String question,
            @RequestParam(defaultValue = "true") boolean stuffit) {
        return CompletableFuture.supplyAsync(() -> {
            Map<String, Object> result = qaService.evaluateResponse(question, stuffit);
            return ResponseEntity.ok(result);
        });
    }
}
```

**b. `QAService.java`（Listing 7-6，p351）**

```java
@Service
public class QAService {
    private final ChatModel chatModel;
    private final VectorStore vectorStore;

    @Autowired
    public QAService(ChatModel chatModel, VectorStore vectorStore) { ... }

    @Cacheable(value = "qaResponses", key = "#message + #stuffit")
    @Transactional(readOnly = true)
    @Retryable(maxAttempts = 3, backoff = @Backoff(delay = 1000))
    public String generate(String message, boolean stuffit) {
        ChatResponse response = generateTestResponse(message, stuffit);
        return response.getResult().getOutput().getContent();
    }

    @Transactional(readOnly = true)
    @Retryable(maxAttempts = 3, backoff = @Backoff(delay = 1000))
    public ChatResponse generateTestResponse(String message, boolean stuffit) {
        ChatClient chatClient = ChatClient.builder(chatModel)
                .withTimeout(30, TimeUnit.SECONDS)
                .build();
        if (stuffit) {
            return chatClient.prompt()
                    .advisors(new QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults()))
                    .user(message)
                    .call()
                    .chatResponse();
        } else {
            return chatClient.prompt()
                    .user(message)
                    .call()
                    .chatResponse();
        }
    }

    @Transactional(readOnly = true)
    public Map<String, Object> evaluateResponse(String question, boolean stuffit) {
        ChatResponse response = generateTestResponse(question, stuffit);
        var relevancyEvaluator = new RelevancyEvaluator(ChatClient.builder(chatModel));
        EvaluationRequest evaluationRequest = new EvaluationRequest(question,
                (List<Content>) response.getMetadata().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS),
                response.toString());
        EvaluationResponse evaluationResponse = relevancyEvaluator.evaluate(evaluationRequest);
        return Map.of(
                "question", question,
                "answer", response.getResult().getOutput().getContent(),
                "isRelevant", evaluationResponse.isPass(),
                "evaluationScore", evaluationResponse.getScore(),
                "evaluationFeedback", evaluationResponse.getFeedback()
        );
    }
}
```

> [!warning] 原文瑕疵（如实标注，重要）
> ① Listing 7-6 的 import 列表里**没有导入 `@Backoff`**（只 import 了 `org.springframework.retry.annotation.Retryable`），实际代码要编译必须补 `import org.springframework.retry.annotation.Backoff;`。
> ② `evaluateResponse` 用 `Map.of(...)` 组装返回值，若 `evaluationFeedback` 为 **null** 会抛 NPE（`Map.of` 不接受 null 值），而 7.4.1 明确说 feedback 在实现里是空字符串——**取决于实现版本**，生产上建议改用 `HashMap`/`LinkedHashMap`。
> ③ `generate()` 与 `generateTestResponse()` 同时标 `@Transactional(readOnly = true)`，但这里并没有数据库写操作，注解更多是**表达只读语义**；真正生效的性能注解是 `@Cacheable`。

**注解组合一张表（本章最核心的产出）**

| 注解 | 位置 | 解决什么 | 属于 |
|---|---|---|---|
| `@PreAuthorize("hasRole('USER')")` | Controller `GET /api/v1/qa` | 角色级访问控制 | Security |
| `@PreAuthorize("hasRole('ADMIN')")` | Controller `/test`、`/evaluate` | 管理端点收紧到 ADMIN | Security |
| `@Validated` + `@NotBlank` | 类 + 参数 | 输入校验，防空字符串 | Security |
| `@Cacheable(value="qaResponses", key="#question + #stuffit")` | Controller 方法与 Service `generate` | 相同问题直接命中缓存，减少对模型的调用 | Scaling + Performance |
| `@Async` + `CompletableFuture` | Controller `/evaluate` | 评估异步化，非阻塞 | Scaling |
| `@Transactional(readOnly = true)` | Service 两个方法 | 只读事务 | Performance |
| `@Retryable(maxAttempts = 3, backoff = @Backoff(delay = 1000))` | Service 两个方法 | 失败重试 3 次、间隔 1s | Performance / 韧性 |
| `ChatClient.builder(chatModel).withTimeout(30, TimeUnit.SECONDS)` | `generateTestResponse` | **30 秒超时**，防止长请求拖死线程 | Performance |
| `@RequestMapping("/api/v1/qa")` | 类 | **路径带版本号** v1 | 通用治理 |

> [!note] 与 7.4.2 版本的差异（对比记忆）
> - 路径：7.4.2 是 `/qa`，7.8 是 **`/api/v1/qa`**（加了版本）；
> - 注入：7.8 的 Controller **不再注入 `ChatModel`**（原书明确说 "Removed redundant ChatModel injection in the controller"），评估逻辑下沉到 `QAService.evaluateResponse`；
> - 返回：7.4.2 用 `LinkedHashMap`，7.8 改用 `ResponseEntity` + `Map.of()`（不可变 Map）。

**Key Changes and Improvements（原书 p354-356 自评，4 组）**

| 组 | 改动 |
|---|---|
| **1. Scaling** | `@Async` 异步处理 evaluate 端点；`CompletableFuture` 非阻塞；`@Cacheable` 缓存降低模型负载 |
| **2. Security** | `@PreAuthorize` 做 RBAC；`@Validated` + `@NotBlank` 输入校验；API 路径加版本 `/api/v1/qa` |
| **3. Performance** | 响应缓存；`@Transactional(readOnly = true)`；`@Retryable` 重试韧性；给 `ChatClient` 设超时 |
| **4. General** | 用 `ResponseEntity` 精细控制 HTTP 响应；改进错误处理与输入校验；用 `Map.of()` 创建不可变 Map；移除 Controller 中冗余的 `ChatModel` 注入 |

**要跑起来还需补的依赖与配置（p356）**

1. **Spring Security**（`@PreAuthorize`）
2. **Spring Cache**（`@Cacheable`）
3. **Spring Retry**（`@Retryable`）
4. **Spring Async**（`@Async`）

并且必须有：security 配置、caching 配置、async executor 配置。

> [!warning] 易错点
> 只加依赖**不够**：`@EnableCaching`、`@EnableAsync`、`@EnableRetry`、`@EnableMethodSecurity`（启用 `@PreAuthorize`）这类开关在原书代码里**没有出现**，需要自己在配置类上开启，否则注解全部静默失效——这是把 7.8 代码搬到实际项目时最常见的坑。

> [!question] 自测
> 1. `@Cacheable` 的 key 为什么要带上 `stuffit`？（→ 同一问题在 RAG / 非 RAG 两种模式下答案不同，不能共用缓存）
> 2. 哪个端点要求 ADMIN 角色？哪个只要 USER？
> 3. `@Retryable` 的重试次数与退避间隔分别是多少？（→ 3 次、1000ms）
> 4. 7.8 相比 7.4.2，Controller 少注入了哪个 bean？（→ `ChatModel`）

---

## 第 8 章 Use Cases（p357）

> [!tip] 本章定位
> 第 8 章没有新代码，是**场景章**：把前 7 章的能力（[[RAG]]、[[提示工程]] 的对话历史、[[工具调用|Function Calling]]、多模态）组合成 6 类企业用例。复习价值在于「看到需求能反推出该用哪几章的技术」，以及**每类用例的行业例子**（面试/方案宣讲可直接引用）。

### 8.1 Introduction（p357）

前几章讲的是 Spring Boot + Spring AI 如何构建 GenAI 交互（技术侧），本章转向**实际应用**。原书列举的 6 个用例：

1. **Conversational AI as a singular interface** 对话式 AI 作为企业应用的统一入口
2. **Enhanced Decision Support Systems** 增强型决策支持（高级分析与决策支撑，基于实时数据与预测洞察）
3. **Content Generation and Personalization** 内容生成与个性化（营销材料、文档、客户沟通）
4. **AI-Driven Anomaly Detection** AI 驱动的异常检测（网络安全、欺诈检测、系统监控）
5. **Intelligent Document Processing** 智能文档处理（从结构化/非结构化文档中抽取、分类、处理）
6. **Customer Journey Optimization** 客户旅程优化（个性化推荐与洞察）

### 8.2 Conversational AI As a Singular Interface for Your Enterprise Applications（p359）

**问题场景（原书的"痛点叙事"，值得记）**：企业员工一天要在多个系统间切换——Salesforce（市场活动与销售线索）、Tririga（会议室预订）、Outlook（邮件）、Slack / Microsoft Teams（会议与协作）、HR 系统（员工档案与福利）。每个系统界面不同、学习成本不同，销售要自己从 Salesforce 拉客户数据、去 Tririga 查会议室、用 Outlook 排会、在 Slack 上同步、还要对齐季度销售配额，既耗时又易错。

**GenAI 的解法**：用**一个 GenAI 驱动的 chatbot 作为统一界面**，代替人与多个系统的直接交互：

- 查客户状态 / 更新销售记录 → 直接从 Salesforce 取数与回写；
- 安排团队会议 → 自动查 Tririga 会议室 + 对齐 Outlook 日程 + 通过 Slack/Teams 发邀请，**一次搞定**；
- 是否完成季度配额 → 即时拉取数据并给出进度洞察。

收益：**省时间 + 降低认知负担 + 提升数据准确性 + 信息/工具民主化**（不必成为 Salesforce 专家也能干活）。

**用 Spring AI 实现需要 4 件东西（考点）**

1. 一个**多模态 LLM**；
2. **带历史的对话式 AI**（第 5 章）；
3. **通过 function calling 与各系统集成**（第 6 章）；
4. **JavaScript 或其他 UI 生成工具**。

#### 8.2.1 An LLM That Is Multimodal（p361）

- **Objective**：选用能处理并生成多种模态（文本、图像，甚至音频/视频）的 LLM。
- **Implementation**：
  - **Model Selection**：选多模态 LLM（如具备多模态能力的 GPT-4），作为方案的核心引擎；
  - **Spring AI Integration**：用模型平台提供的 API / SDK 接入 Spring AI，配置成把文本、图像等**不同类型输入路由到对应的处理端点/服务**；
  - **Custom Pipelines**：在 Spring AI 内自建多模态处理管道（例如先分析图像内容，再基于分析结果生成文本回复），用 Spring 的灵活框架编排。

#### 8.2.2 Conversational AI with History (As Described in Chapter 5)（p362）

- **Objective**：实现能维护对话历史的会话式 AI，保证上下文连贯。
- **Implementation**：
  - **Session Management**：用第 5 章的技术在 Spring AI 内管理会话数据与历史（存下前文上下文，供后续对话引用）；
  - **Stateful Interactions**：让 AI 记住过去的提问、偏好与决策，可用 **session-scoped beans** 或外部存储（**Redis**、关系型数据库）实现；
  - **Context-Aware Responses**：每次新输入都把相关历史一起喂给 LLM，避免把每轮交互当成孤立事件。

#### 8.2.3 Integrations with Systems Through Function Calling (As Described in Chapter 6)（p363）

- **Objective**：让 AI 通过函数调用与各类企业系统交互，完成取数、执行命令、更新记录。
- **Implementation**：
  - **Function Call Interfaces**：按第 6 章实现，Spring AI 作为 LLM 与企业系统之间的中介；为每个函数定义清晰的接口与端点，让 LLM 能按用户输入触发；
  - **API Gateway**：用 **Spring Cloud Gateway** 等网关管理与路由函数调用到后端服务，保证安全、可扩展、高效；
  - **Function Call Orchestration**：在 Spring AI 内实现编排逻辑处理多函数工作流（例如安排会议 = 查会议室可用 + 查参与者日程 + 发邀请）。

#### 8.2.4 JavaScript or Other UI Generating Tools（p364）

- **Objective**：做出用户能无缝与 AI 交互的界面。
- **Implementation**：
  - **Front-End Framework**：React / Angular / Vue.js，与 Spring Boot 前后端配合良好；
  - **Dynamic UI Components**：按 AI 返回类型动态适配（文本 → 聊天气泡；图像 → 画廊展示）；
  - **API Integration**：前端通过 **RESTful API 或 WebSocket** 连接 Spring AI 后端，保证实时、可交互；
  - **UX Design**：注重无障碍、易用性与清晰的交互反馈。

> [!note] 与第 5、6 章的呼应
> 8.2 的四件套正好对应：多模态（第 3 章图像/音频能力扩展）、历史会话（第 5 章 5.4 `QAHistService`）、function calling（第 6 章 `FunctionCallingService`）、UI（第 6 章的 `index.html` + `client.js` + `app.js`）。

### 8.3 Enhanced Decision Support Systems（p365）

企业被海量数据淹没，决策者很难自行筛选、分析并得出结论；LLM（GPT-4、Llama、IBM Granite）可以在决策支持系统中发挥变革作用。

#### 8.3.1 The Role of LLMs in Decision Support Systems（p365）

LLM 融入决策支持后的 **5 项能力**：

| # | 能力 | 说明 |
|---|---|---|
| 1 | **Analyze Large Datasets** | 快速分析结构化与非结构化大数据，抽取人类分析师不易察觉的洞察（识别模式、发现趋势、基于历史数据做预测） |
| 2 | **Natural Language Querying** | 决策者用**自然语言**提问，LLM 处理查询、检索数据并以易懂格式呈现，**不再需要掌握查询语言或数据库知识** |
| 3 | **Contextual Recommendations** | 结合更广的上下文给建议（如评估市场扩张时，综合当前销售数据 + 市场趋势 + 经济指标 + 竞争分析） |
| 4 | **Scenario Simulation** | 模拟不同决策场景：调整参数、预测不同策略的结果，在真正投入前评估影响 |
| 5 | **Automated Report Generation** | 自动生成报告与摘要（执行摘要、详细分析报告、突出关键洞察的可视化演示） |

#### 8.3.2 Implementing LLMs in Enterprise Decision Support Systems（p366）

落地的 **5 个组成要素**：

1. **Data Integration**：让 LLM 能访问企业内相关数据（数据库、数据仓库、外部数据源），**数据预处理**保证喂进去的信息干净、准确、相关；
2. **Model Customization**：通用 LLM 需要按业务定制——用行业数据、历史决策模式、内部文档做 [[微调|fine-tuning]]；
3. **User Interface**：输出要以友好方式呈现（给决策者用的 dashboard），直观且不需要深厚技术背景；
4. **Security and Compliance**：业务数据敏感，必须做访问控制、加密，并按行业遵守 **GDPR / HIPAA**；
5. **Continuous Learning and Adaptation**：建立反馈闭环，持续评审 LLM 的建议与表现，让它适应新信息与变化的业务环境。

**12 类行业决策支持系统（p368-371，可当方案素材库）**

| # | 系统 | 例子 | 行业 |
|---|---|---|---|
| 1 | Executive Information Systems (EIS) | C-level 用来监控各部门 KPI 的 dashboard，含实时数据、趋势分析与预测分析 | 任何大型企业（金融、零售、制造） |
| 2 | Clinical Decision Support Systems (CDSS) | 辅助医护诊断治疗：药物处方建议、药物相互作用提示、基于症状与病史的可能诊断 | 医疗 |
| 3 | Supply Chain Management Systems | 分析供应商、物流、库存数据，推荐最佳供应商、预测缺货、建议采购与分销调整 | 制造、零售、物流 |
| 4 | Financial Planning and Analysis (FP&A) | 做预算、预测财务表现、评估投资机会，综合财务数据 + 经济指标 + 市场趋势 | 金融、银行、企业 |
| 5 | CRM with Decision Support | 识别潜在客户、排序客户互动、预测客户生命周期价值 | 销售、市场、客服 |
| 6 | Environmental Impact Assessment Systems | 评估新项目（基建、工厂）的环境影响，基于环境数据、法规与科研做情景建模 | 环境管理、城市规划、能源 |
| 7 | HR Decision Support Systems | 人力规划、人才获取、绩效管理；洞察离职率、推荐培训、建议改善满意度 | 企业 HR、人才管理 |
| 8 | Agricultural Decision Support Systems | 用天气、土壤、作物表现数据推荐播种时间、灌溉计划、病虫害防治 | 农业 |
| 9 | Energy Management Systems | 预测能源需求、建议节能措施、优化可再生能源使用 | 能源、公用事业、大型企业 |
| 10 | Risk Management Systems | 评估与管理投资组合风险，分析市场数据、经济指标与金融模型，给出缓释策略 | 金融、保险 |
| 11 | Marketing Decision Support Systems | 设计评估营销活动，建议目标人群、定价策略、预测活动成功率 | 营销、广告 |
| 12 | Transportation and Logistics DSS | 规划路线、优化配送、管理车队：推荐高效路线、预测送达时间、管理维保计划 | 运输、物流 |

**把这些系统接上 LLM 的 3 个组件（p371-372）**

1. **RAG on documents**（第 4 章）
2. **多模态 LLM**
3. **通过 function calling 接入 Salesforce、SAP 等数据源**（第 6 章）

### 8.4 Content Generation and Personalization（p372）

**12 个例子（按行业归类，p372-376）**

| # | 场景 | 例子 | 行业 |
|---|---|---|---|
| 1 | Automated Marketing Campaigns | 分析客户数据（历史购买、浏览行为、人口属性）生成个性化邮件：商品推荐、专属优惠、相关文章 | 电商、零售、B2C 营销 |
| 2 | Dynamic Website Content | 网站按访客画像与行为动态调整内容（回访者看到此前浏览品类的推荐与定向促销），依赖 cookie、浏览历史与客户数据 | 电商、媒体、旅游 |
| 3 | Personalized Learning and Development Programs | 按员工岗位、过往培训、技能与职业目标生成个性化学习路径与培训模块 | 企业培训、教育、HR |
| 4 | Targeted Content for Sales Teams | 分析客户行业、规模、痛点与历史互动，生成个性化 pitches 与提案 | B2B 销售、专业服务 |
| 5 | Customer Support Responses | 结合客户历史与问题性质生成定制化回复 | 客服、电信、电商 |
| 6 | Product Descriptions and Recommendations | 为每位客户生成强调其最可能关注卖点的商品描述与推荐，提升交叉销售与增值销售 | 零售、电商 |
| 7 | Social Media Content Personalization | 按受众兴趣、人口属性与互动历史生成帖子、图片、视频 | 媒体、娱乐、数字营销 |
| 8 | Personalized Newsletters | 按订阅者阅读习惯、偏好主题与历史互动策划并生成专属 newsletter | 媒体、出版 |
| 9 | Personalized Video Content | 流媒体按观看历史生成推荐、**个性化预告片/抢先看** | 媒体、娱乐、流媒体 |
| 10 | Custom Reports and Dashboards | 按客户投资组合、财务目标与市场趋势生成定制报告与看板 | 金融、投资管理、咨询 |
| 11 | Employee Communication and Engagement | 按员工岗位、部门与历史互动生成个性化新闻、公告、表彰 | HR、企业沟通 |
| 12 | AI-Powered Blogging and Content Creation | 分析趋势话题、受众兴趣与 SEO 关键词生成博客文章，并按受众分层个性化 | 内容营销、数字媒体 |

### 8.5 AI-Driven Anomaly Detection（p377）

用 GenAI 识别数据中的异常模式、离群点或偏离常态的行为。**14 个例子（p377-382）**

| # | 场景 | 检测什么 | 行业 |
|---|---|---|---|
| 1 | Financial Fraud Detection | 实时监控百万级账户交易：异常消费行为、拆分成多笔小额规避检测、未授权访问 | 银行、金融服务 |
| 2 | Network Security Monitoring | 网络流量异常：DDoS、数据泄露、流量尖峰、异常数据传输、未授权访问尝试 | 网络安全、IT 基础设施 |
| 3 | Manufacturing and Predictive Maintenance | 设备运行偏离常态：异常振动、温度波动、异响 → 预示设备故障 | 制造、工业自动化 |
| 4 | Healthcare and Patient Monitoring | 可穿戴设备 + EHR 中的生命体征突变（心率、血压、血糖） | 医疗、医疗器械 |
| 5 | Supply Chain Management | 供应链异常：延误、短缺、需求突变、库存骤降、运输成本飙升 | 物流、供应链 |
| 6 | Energy Consumption Monitoring | 智能电网能耗异常：骤增骤降可能意味着设备故障、**窃电**或系统低效 | 能源、公用事业 |
| 7 | Retail and Inventory Management | 销售与库存异常：某商品销量骤降、意外缺货 → 错放、盗窃或偏好变化 | 零售、电商 |
| 8 | Insurance Claim Processing | 理赔数据异常：金额异常高、同一客户重复索赔、损失描述不一致 | 保险、金融服务 |
| 9 | Transportation and Fleet Management | 车队性能异常：油耗、车速、维保需求异常 → 机械故障、驾驶习惯差或被篡改 | 运输、物流 |
| 10 | Quality Control in Manufacturing | 产品尺寸、重量等质量指标异常 → 缺陷或工艺偏差 | 制造、质量保证 |
| 11 | Customer Behavior Analytics | 购买模式异常：购物习惯突变、异常商品组合、退货激增 | 电商、零售 |
| 12 | Financial Market Analysis | 交易模式异常：异常成交量、价格突变、资产间意外相关性 → 市场操纵、内幕交易或新趋势 | 金融、投资管理 |
| 13 | Anomaly Detection in Social Media | 不当/有害内容激增、bot 活动、协同化的 misinformation 运动 | 社交媒体、内容平台 |
| 14 | Telecommunications Network Monitoring | 通话模式、数据使用、信号质量异常：通话质量骤降、数据泄露、服务中断 | 电信 |

### 8.6 Intelligent Document Processing（p382）

**IDP（Intelligent Document Processing）** = 用先进 AI 自动**捕获、抽取、分类、管理**各类文档中的信息；GenAI 让它更准确、更懂上下文、更高效。

#### 8.6.1 Key Capabilities of Intelligent Document Processing with GenAI（p383）

**9 项关键能力（每项含 Description + Example）**

| # | 能力 | Description | Example |
|---|---|---|---|
| 1 | **Automated Document Classification** | 按内容自动归类（发票、合同、采购订单、法律协议），比规则系统更懂上下文，复杂/非结构化数据下更准 | 律所把 incoming 文档自动分为合同、法律通知、客户通信，路由到对应部门 |
| 2 | **Data Extraction and Structuring** | 从段落、表格、手写笔记等非结构化格式中抽取数据并结构化，供下游入库、出报告、触发流程 | 金融机构从贷款申请中抽取申请人姓名、收入、贷款金额，自动写入 CRM 与贷款系统 |
| 3 | **Intelligent OCR** | 传统 OCR 只做图像→文本，GenAI 增强版还能**理解上下文**，在噪声、扭曲、复杂文档下识别更准 | 医疗机构把手写病历、处方、患者笔记数字化，并理解医学术语与上下文 |
| 4 | **Context-Aware Document Summarization** | 自动生成长文档摘要，按上下文与用途聚焦最相关信息 | 法务部门摘要冗长合同与法律简报，突出关键条款、义务与风险 |
| 5 | **Language Translation and Localization** | 多语言翻译并保留原意与上下文，还能适配文化差异 | 跨国公司把政策、培训、营销内容译为多国语言 |
| 6 | **Intelligent Workflow Automation** | 按文档内容触发自动化流程（识别到某类文档或关键词 → 启动审批、发通知、更新相关系统记录） | 保险公司识别到理赔表单 → 抽取信息 → 自动路由给理赔员，并标记缺失项 |
| 7 | **Advanced Document Search and Retrieval** | 支持自然语言与内容语义检索，即使关键词不存在也能返回最相关文档 | 研究机构在海量论文库中用复杂问题检索，AI 返回论文、高亮关键段落并给摘要 |
| 8 | **Sentiment and Intent Analysis** | 分析语气、情感与意图，洞察作者立场或文档目的 | 客服团队分析来信情感（正/负/中）与意图（咨询/投诉/反馈），路由给对应团队并给出建议回复 |
| 9 | **Compliance and Risk Management** | 检查文档是否符合法规或内部政策，标记偏离与潜在风险 | 金融机构审阅合同确保符合 **GDPR / SOX**，标记有合规风险的条款 |

#### 8.6.2 Benefits of Integrating GenAI with Intelligent Document Processing（p387）

1. **Increased Efficiency** 减少人工介入，处理更快、生产力更高；
2. **Improved Accuracy** 懂上下文、能从非结构化数据中抽取，错误率低于规则系统；
3. **Scalability** 能快速处理海量文档（律所、金融机构、医疗）；
4. **Cost Savings** 降低人力成本，减少昂贵错误与合规违约风险；
5. **Enhanced Decision-Making** 决策者更快拿到准确信息，决策质量更高。

### 8.7 Customer Journey Optimization with GenAI Such As ChatGPT or Llama（p388）

优化客户与品牌接触的**每一个触点**（从首次互动到售后跟进），用 GenAI 深入洞察行为、预测需求、交付个性化体验。

#### 8.7.1 Key Capabilities of Customer Journey Optimization with GenAI（p388）

**10 项能力（p388-393）**

| # | 能力 | Description | Example |
|---|---|---|---|
| 1 | Personalized Customer Engagement | 分析历史行为、偏好与实时互动，在各触点交付个性化信息/推荐/优惠 | 电商平台用 ChatGPT 按浏览与购买历史推荐商品，聊天机器人主动搭话提升转化 |
| 2 | Predictive Customer Insights | 基于历史与实时数据预测行为与需求，主动提供方案 | 电信公司用 Llama 预测用户何时可能换机或改套餐（结合用量、合约到期、咨询记录） |
| 3 | Enhanced Customer Support and Interaction | 智能聊天机器人提供 7×24 即时支持，处理复杂查询、引导流程、快速解决，同时保持个性化 | 银行用 ChatGPT 回答余额、交易、贷款申请问题，必要时无缝转人工 |
| 4 | Real-Time Sentiment Analysis and Response | 实时分析情绪并调整回复，客服场景更共情 | 在线零售商用 Llama 监测实时会话，发现客户沮丧就建议客服给折扣或加急配送 |
| 5 | Dynamic Content and Experience Personalization | 动态生成个性化落地页、邮件、App 体验 | 旅游公司用 ChatGPT 按出行历史、偏好与预算生成定制行程套餐 |
| 6 | Customer Journey Mapping and Optimization | 分析跨渠道互动数据，识别痛点、流失点与改进机会 | SaaS 公司用 Llama 分析从 onboarding 到日常使用的数据，定位用户卡点并优化 UI / 提供定向教程 |
| 7 | Proactive Customer Retention Strategies | 预测流失风险（活跃度下降、负面反馈、购买频次降低）并触发挽留策略 | 订阅制流媒体用 ChatGPT 预测退订并生成专属挽留优惠（折扣、独占内容） |
| 8 | Omnichannel Customer Experience Management | 打通社媒、邮件、门店、线上，保证一致体验与偏好延续 | 零售品牌用 Llama 贯通网站 / App / 门店：线上浏览 → 到店时提示店员偏好 → 后续邮件与 App 通知延续个性化 |
| 9 | Automated Customer Feedback and Improvement | 自动收集、分析、回应反馈：生成问卷、分析答复、产出可执行洞察 | 酒店集团用 ChatGPT 发送离店问卷，实时分析并生成报告，还向客人发送个性化感谢与改进告知 |
| 10 | Sales and Marketing Funnel Optimization | 在漏斗各阶段提供个性化内容、优惠与引导，让客户在正确时机收到正确信息 | 汽车公司用 Llama 优化从线上研究到到店成交的漏斗，按进度推送车型对比、金融方案、经销商促销 |

#### 8.7.2 Benefits of Using GenAI for Customer Journey Optimization（p394）

1. **Increased Customer Engagement** 个性化 + 上下文感知 → 满意度与忠诚度提升；
2. **Improved Conversion Rates** 消除旅程中的摩擦点，从认知顺畅走到购买；
3. **Proactive Customer Service** 用预测洞察在问题升级前解决，降低流失；
4. **Scalability** 同时处理多渠道海量客户互动；
5. **Cost Efficiency** 自动化降低人力投入，同时保持服务质量。

> [!question] 自测
> 1. 8.2 的"统一入口"方案需要哪 4 件东西？
> 2. 8.3.1 里 LLM 给决策支持带来的 5 项能力？
> 3. 8.6.1 的 9 项 IDP 能力里，哪几项是**传统规则系统做不好**的？（→ 分类、非结构化抽取、上下文 OCR、语义检索）
> 4. 8.5 与 8.7 都提到"预测"，二者预测对象有何不同？（→ 异常 vs 客户行为）

## 附录 Appendix（p395）

> [!tip] 附录定位
> 附录 A.1 是 **22 篇参考文献**（每篇给出作者、摘要、链接），A.2 是 **7 个 GitHub 代码仓库**。复习时不必逐篇读，但要知道**哪篇论文对应哪个技术点**——这是把书中说法追到一手来源的索引。

### A.1 References（p395）

| # | 论文 / 主题 | 作者 | 核心贡献（记住这一句） | 链接 |
|---|---|---|---|---|
| 1 | Scaling Laws for Neural Language Models | Jared Kaplan, Sam McCandlish 等 | 讨论模型性能随**模型规模、数据规模、算力**提升的规律 | `https://arxiv.org/abs/2001.08361` |
| 2 | Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM | Mohammad Shoeybi, Mostofa Patwary 等 | 在 GPU 集群上高效训练大模型，提出 **Megatron-LM** 框架 | `https://arxiv.org/abs/2104.04473` |
| 3 | Privacy and Security Concerns in Generative AI: A Comprehensive Survey | Kidus Mekonen, Amit Pandey, Anushka Singh 等 | 综述**差分隐私**在生成式 AI 中的应用，防模型泄露敏感信息 | `https://ieeexplore.ieee.org/abstract/document/10478883` |
| 4 | Secure MLaaS with Temper: Trusted and Efficient Model Partitioning and Enclave Reuse | Fabing Li, Xiang Li 等 | MLaaS 场景下的安全模型服务（模型划分 + enclave 复用） | `https://people.iiis.tsinghua.edu.cn/~gaomy/pubs/temper.acsac23.pdf` |
| 5 | Octopus v2: On-Device Language Model for Function Calling of Software APIs | Wei Chen, Zhiyuan Li 等 | 用**端侧小模型**调用软件 API，兼顾隐私与性能 | `https://ar5iv.org/abs/2404.01549` |
| 6 | APIGen: Automated Pipeline for Generating Verifiable and Diverse Function-Calling Datasets | Zuxin Liu, Thai Hoang, Jianguo Zhang 等 | 自动生成高质量 **function calling 数据集**的流水线 | `https://arxiv.org/abs/2406.18518` |
| 7 | NexusRaven: a Commercially-Permissive Language Model for Function Calling | Venkat Krishna Srinivasan, Zhen Dong 等 | 面向商业应用的开源 function calling 模型，平衡性能与许可限制 | `https://openreview.net/pdf?id=5lcPe6DqfI` |
| 8 | An LLM Compiler for Parallel Function Calling | Sehoon Kim, Suhong Moon 等 | **LLMCompiler**：LLM Planner + Task Fetching Unit + Executor，并行执行函数调用；比串行**快 3.7×、省 6.7× 成本、准确率 +9%**，比 OpenAI 并行调用延迟**再优 1.35×**，兼容 LLaMA-2 等开源模型 | `https://huggingface.co/papers/2312.04511` |
| 9 | Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | Jason Wei, Xuezhi Wang 等 | 提出 [[思维链|CoT]]：给出中间推理步骤；540B 模型仅用 **8 个推理示例**即在 GSM8K 上达到 SOTA，超过带 verifier 的微调 GPT-3 | `https://arxiv.org/abs/2201.11903` |
| 10 | Self-Consistency Improves Chain of Thought Reasoning in Language Models | Jason Wei, Xuezhi Wang 等 | **自一致性**（多条推理路径投票）进一步提升 CoT | `https://arxiv.org/abs/2203.11171` |
| 11 | Language Models Are Few-Shot Learners | Tom B. Brown, Benjamin Mann 等 | **GPT-3（175B）**的 few-shot 能力：不做梯度更新、纯文本交互；在翻译、QA、完形填空等表现强；也讨论了社会影响 | `https://arxiv.org/abs/2005.14165` |
| 12 | Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm | Laria Reynolds, Kyle McDonell 等 | zero-shot 常优于 few-shot；few-shot 主要作用是**定位已学到的任务**而非元学习；提出 **metaprompt** 概念 | `https://arxiv.org/abs/2102.07350` |
| 13 | Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer | Colin Raffel, Noam Shazeer 等 | 提出 **T5**：把所有 NLP 问题统一成 text-to-text；发布 C4 语料与模型代码 | `https://arxiv.org/abs/1910.10683` |
| 14 | Zero-shot Learning - A Comprehensive Evaluation of the Good, the Bad and the Ugly | Yongqin Xian, Christoph H. Lampert 等 | 统一 ZSL 评测基准与数据划分，提出 **AWA2** 数据集 | `https://arxiv.org/abs/1707.00600` |
| 15 | What Makes Good In-Context Examples for GPT-3? | Jiachang Liu, Dinghan Shen 等 | 用**检索语义相似示例**做 in-context 示例优于随机采样；ToTTo 提升 **41.9%**、NQ 提升 **45.5%** | `https://arxiv.org/abs/2101.06804` |
| 16 | Rethinking the Role of Demonstrations: What Makes In-Context Learning Work? | Sewon Min, Xinxi Lyu, Ari Holtzman 等 | **标签对错并不关键**（随机替换标签影响很小），真正起作用的是：① label space 曝光 ② 输入文本分布 ③ 序列格式 | `https://arxiv.org/abs/2202.12837` |
| 17 | ReAct: Synergizing Reasoning and Acting in Language Models | Shunyu Yao, Jeffrey Zhao 等 | **ReAct** 交错生成推理轨迹与任务动作；在 HotpotQA / Fever 上减少幻觉与错误传播；ALFWorld 与 WebShop 上分别比 imitation / RL **高 34% 与 10%** 成功率 | `https://arxiv.org/abs/2210.03629` |
| 18 | Recipes for Building an Open-Domain Chatbot | Stephen Roller 等 | 光靠扩大参数与数据不够，还需融合**对话、倾听、知识、共情、一致人设**；发布 90M / 2.7B / 9.4B 模型 | `https://arxiv.org/abs/2004.13637` |
| 19 | Towards a Human-like Open-Domain Chatbot | Daniel Adiwardana 等 | **Meena**（2.6B），以最小化困惑度端到端训练；提出 **SSA**（Sensibleness and Specificity Average）指标；Meena 达 **72% SSA**，完整版 **79% SSA**（人类水平约 86%） | `https://arxiv.org/abs/2001.09977` |
| 20 | Repairing the Cracked Foundation: A Survey of Obstacles in Evaluation Practices for Generated Text | Sebastian Gehrmann, Elizabeth Clark, Thibault Sellam 等 | 综述 20 年 NLG 评测的缺陷，分析 66 篇近期 NLG 论文，给出改进步骤 | `https://arxiv.org/abs/2202.06935` |
| 21 | The Power of Scale for Parameter-Efficient Prompt Tuning | Brian Lester 等 | **Prompt tuning**：学习 soft prompt 条件化冻结模型，随模型规模增长可与全量微调匹敌 | `https://arxiv.org/abs/2104.08691` |
| 22 | Eliciting Knowledge from Language Models Using Automatically Generated Prompts | Taylor Shin 等 | **AutoPrompt**：梯度引导搜索自动生成 prompt；MLM 无需额外参数即可做情感分析、NLI，有时匹敌有监督 SOTA | `https://arxiv.org/abs/2010.15980` |

> [!note] 论文 ↔ 章节对应关系（速查）
> CoT（第 5 章 5.5）→ #9、#10；ReACT（第 5 章 5.6）→ #17；Few-Shot / In-Context Learning（第 5 章 5.2）→ #11、#15、#16；**Function Calling（第 6 章）** → #5、#6、#7、**#8**；Prompt 工程进阶 → #12、#21、#22；隐私与安全（第 7 章 7.6）→ #3、#4；Scaling（第 7 章 7.5）→ #1、#2；T5 / Transformer（第 1 章）→ #13；评测（第 7 章 7.3）→ #20。

> [!warning] 原文瑕疵（如实标注）
> 附录 #15 的 summary 末尾混入了 #14（ZSL）的句子——"…and analysis of state-of-the-art methods in both classic and generalized ZSL settings and discusses limitations…"，属于**排版串文**，与 #15 的主题（in-context 示例选择）无关。

### A.2 Code（p407）

全书代码仓库（7 个）：

| 仓库 | 对应章节（推断） |
|---|---|
| `https://github.com/banup-kubeforce/ragwithevaluator` | 第 7 章 7.4.2（RAG + RelevancyEvaluator） |
| `https://github.com/banup-kubeforce/functioncallinginspringai` | 第 6 章 function calling |
| `https://github.com/banup-kubeforce/health-rag` | RAG 示例 |
| `https://github.com/banup-kubeforce/aibook-webflux` | 第 2 章 WebFlux |
| `https://github.com/banup-kubeforce/aibook-webflux-streams` | 第 2 章 WebFlux 流式 |
| `https://github.com/banup-kubeforce/SimpleAI` | 第 3 章 Hello World |
| `https://github.com/banup-kubeforce/ai-vectordb` | 第 4 章向量库 |

> [!note] 说明
> 原书只在正文中点名了 `ragwithevaluator`（7.4.2）与 `functioncallinginspringai` 等个别仓库的对应关系；上表其余「对应章节」为按仓库命名与正文内容**推断**，原书未逐条标注。

> [!warning] 语料范围说明
> 原书 **Index（索引，第 409-424 页）** 属于检索工具而非知识内容，本笔记不逐条转录。

---

## 复习检查清单

> [!abstract] 用法
> 全书写完后用这 18 条自测：能不看笔记答出 14 条以上说明已内化；答不出的条目直接按章节号回翻。

**第 1 章 · 概念底座**

> 1. 生成式 AI 与传统机器学习的演进路径是什么？（1.2：监督/无监督/强化 → 深度学习 → 生成式 AI）
> 2. LLM 相比传统 ML 模型的差异，以及主流模型（GPT / BERT / T5 等）的定位？（1.3-1.4）
> 3. 第 1 章列出的伦理议题能说出几个？为什么 Spring AI 能在这些议题上起作用？（1.6、1.8）

**第 2 章 · Spring 底座**

> 4. Spring Data / WebFlux / Security / Cloud 各自在 GenAI 应用里承担什么角色？（2.2-2.5）
> 5. `RestTemplate` 与 `WebClient` 的调用写法差异？（2.2.1、2.3.1）
> 6. 容器化到 K8s 的部署路径与 Spring 生态的对应关系？（2.7）

**第 3 章 · Spring AI 上手**

> 7. 用 `spring boot new --from ai --name helloai` 建项目后，最小可跑的 Controller 长什么样？（3.2.1）
> 8. 图像生成的 `OpenAiImageOptions` 关键参数（quality / N / 宽 / 高）？（3.2.2）
> 9. 音频转写的响应格式与温度设置？（3.2.3：VTT、`withTemperature(0f)`）
> 10. `PromptTemplate` + `.st` 模板文件 + `BeanOutputParser` 的组合怎么用？（3.2.4）

**第 4 章 · RAG**

> 11. token 上限与上下文窗口的区别？各模型的数值？（4.2 + 表 4-1）
> 12. Naive RAG / Advanced RAG / Modular RAG 三者的差异？（4.3.2）
> 13. 企业私有数据上 RAG 的收益、挑战与缓释策略各能说出 3 条？（4.4）
> 14. Spring AI 的 ETL 与 Query 两阶段分别对应哪些类？（`PagePdfDocumentReader` / `TokenTextSplitter` / `VectorStore` / `QuestionAnswerAdvisor`）

**第 5 章 · 提示工程与对话**

> 15. 13 种 prompting 类型能说出几种？CoT 的 6 步结构是什么？（5.2.1、5.5）
> 16. 对话历史在服务层是怎么组织的？（`[{user:...},{assistant:...}]` + `QAHistService`）
> 17. ReACT 的 Thought / Action / Observation / Conclusion 循环如何落地？为什么需要 `ensureConclusion`？（5.6）

**第 6 章 · Function Calling**

> 18. `FunctionCallbackWrapper.builder(...).withName/withDescription/withResponseConverter` 的三要素是什么？真正可用的端点是 `/fc` 还是 `/generate`？（6.4.1）

**第 7 章 · 生产化**

> 19. AI 治理 6 大监管主题 + 企业 10 步行动计划？（7.2）
> 20. LLMOps 与 MLOps 的 11 个对比维度中，哪些是 LLM 独有的？（→ Prompt Management、RLHF、BLEU/ROUGE、LLM Chains、上下文窗口管理）
> 21. `RelevancyEvaluator` 的 score 取值范围？`stuffit=true/false` 分别走哪条链路？（7.4）
> 22. 7.8 那套注解：`@PreAuthorize` / `@Cacheable` / `@Async` / `@Retryable(3, 1000ms)` / `@Transactional(readOnly=true)` / 30s 超时，各自解决什么问题？
> 23. 安全 20 条里，哪几条是 **AI 特有**的？（→ prompt injection、模型反演、差分隐私、异常输出监控）

**第 8 章 · 场景**

> 24. 「统一入口」式对话 AI 需要哪 4 件东西？IDP 的 9 项能力能说出 5 项吗？（8.2、8.6.1）
> 25. 附录 22 篇论文里，CoT / ReAct / function calling / prompt tuning 各对应哪几篇？

> [!question] 综合自测（跨章）
> - 如果让你从零搭一个「企业知识库问答 + 可评估 + 可上线」的系统，请口述：第 4 章灌数据 → 第 5 章加历史与 CoT → 第 6 章挂函数 → 第 7 章加评估与注解，每一步用到的核心类名。

## 相关笔记

- [[图解大模型：生成式AI原理与实战]] —— 第 1 章 LLM 原理的补充读物（Transformer、预训练、微调）
- **Spring AI** —— 本笔记主线：ChatClient / ChatModel / Advisor / Evaluator
- [[Spring Boot]] —— 第 2、7 章的底座（自动配置、Actuator、Cache、Async、Retry）
- [[RAG]] —— 第 4 章核心：ETL 管道 + 相似度检索 + QuestionAnswerAdvisor
- [[向量数据库]] —— 第 4 章 pgvector、第 7 章 HNSW/IVF 与水平扩展
- [[提示工程]] —— 第 5 章 13 种 prompting、CoT、ReACT，第 7 章 prompt governance
- [[工具调用|Function Calling]] —— 第 6 章 `FunctionCallbackWrapper`，第 8 章企业系统集成
- **LLMOps** —— 第 7 章：全生命周期管理、工具链（表 7-2）、指标体系
- **MLOps** —— 与 LLMOps 的 11 维度对照（数据版本、漂移、CI/CD）
- **ChatClient** —— 3.2 起贯穿全书：builder / advisors / user / call / chatResponse
- [[Transformer]] —— 第 1 章模型基础，附录 #13（T5）
- [[Kubernetes]] —— 第 2 章部署、第 7 章编排与容器安全
- [[LangChain]] —— 第 7 章 LLM Chains 的代表框架（与 Spring AI 对照）
- **pgvector** —— 第 4、7 章 RAG 的向量存储实现
- **Spring Security** —— 第 2 章 2.4、第 7 章 `@PreAuthorize` 与 RBAC


