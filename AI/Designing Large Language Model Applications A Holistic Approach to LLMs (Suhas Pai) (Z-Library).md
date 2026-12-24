---
title: "Designing Large Language Model Applications: A Holistic Approach to LLMs"
source: "Designing Large Language Model Applications A Holistic Approach to LLMs (Suhas Pai) (Z-Library).pdf"
author: "Suhas Pai"
tags:
  - AI
  - LLM
  - 大模型应用设计
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 367
status: 精读完成
rating: 核心必复习
source_chars: 702338
---

# Designing Large Language Model Applications: A Holistic Approach to LLMs

> [!abstract] 全书主线
> 这是一本**「从配料到成品」**的 LLM 工程书，全书 13 章分三篇，回答三个递进的问题：
>
> 1. **Part I（第 1-4 章）LLM 的配料是什么**——数据（**预训练**语料怎么清洗去重去污染）、**词表与分词器**、[[Transformer]] 架构与训练目标。作者立场很明确：**哪怕你这辈子都不会从头训一个 LLM，也必须知道它里面装了什么**，否则后面所有的调参、选型、排错都是瞎猜。
> 2. **Part II（第 5-9 章）怎么把 LLM 用起来**——选型与 **评估**、**解码策略**、[[微调]]（全参 / PEFT / 持续预训练 / 模型融合）、**对齐训练** 与 [[幻觉]] 治理、推理优化（K-V cache / 投机解码 / [[量化]]）。
> 3. **Part III（第 10-13 章）LLM 应用的范式**——[[Agent]]（工具、数据存储、循环提示、护栏）、[[嵌入]]与 [[向量数据库]]、[[RAG]] 六段式流水线（Rewrite→Retrieve→Rerank→Refine→Insert→Generate）、多 LLM 架构与 **DSPy** / LMQL 编程范式。
>
> **贯穿全书的三个「隐藏主角」**：
> - **数据**：第 2 章用整整一章讲数据管道，第 6/7 章又回到数据（微调集怎么造），第 11 章讲嵌入训练数据——作者的判断是**模型能力的天花板由数据决定**。
> - **上下文预算（context budget）**：第 1 章提上下文长度，第 5 章讲模型规格，第 10 章讲 Agent 循环提示要塞多少东西，第 12 章 RAG 的 Insert 步骤本质是**在有限窗口里做取舍**。
> - **「原型 → 生产」的鸿沟**：序言就点题——框架让原型变容易了，但**从原型到生产级应用仍是人迹罕至的路**，本书就是填这个坑的。
>
> **方法论基调**：作者刻意**不写数学**（序言明说 "minimal math equations, focus on building intuitions"），全书散落 **80+ 个练习（exercises）**用来固化直觉，写作时读了 **800+ 篇论文**。所以复习时**练习比正文更值得做**。
>
> **范围边界（序言明说「不覆盖」）**：只讲英语 LLM、基本不谈多语言；不覆盖多模态；不深挖理论数学；推理模型（reasoning models）只做入门介绍——因为写书时该范式尚在婴儿期。

> [!tip] 复习路线建议（作者本人在序言给的）
> | 你的身份 | 重点读 |
> |---|---|
> | 只想理解 LLM 全景，不一定要做应用 | 1、2、3、4、5、10、11 |
> | 产品经理（想知道 LLM 能做什么） | 1、2、3、5、8、10、11、12、13 |
> | ML 科学家（找研究课题） | 7、8、9、10、11、12 |
> | 想从零训自己的 LLM | 2、3、4、5、7 |
>
> 其他约定：本书**不编号小节**（O'Reilly 风格，正文小节标题无 `x.y`）。本笔记为便于定位和复习，**按目录顺序补了 `x.y` 编号**，编号是笔记加的、标题文字与页码是原书的。

---

## 目录概览

> [!info] 建议先背下这张骨架图
> 三篇的分工是：**Part I = 造零件，Part II = 调零件，Part III = 组装成机器**。
> 复习时若要快速定位，按「我卡在哪一层」反查：模型**不知道** → 第 12 章 RAG；模型**知道但说不好** → 第 6/7 章微调；模型**说得好但不听话** → 第 8 章对齐；**跑得太慢/太贵** → 第 9 章；**要调外部工具** → 第 10 章。

### 原书目录（含页码）

**Part I. LLM Ingredients（第 1-4 章）**

| 章节 | 起始页 |
|---|---|
| Preface 序言 | p17 |
| 1. Introduction | p3 |
| 2. Pre-Training Data | p33 |
| 3. Vocabulary and Tokenization | p69 |
| 4. Architectures and Learning Objectives | p87 |

**Part II. Utilizing LLMs（第 5-9 章）**

| 章节 | 起始页 |
|---|---|
| 5. Adapting LLMs to Your Use Case | p119 |
| 6. Fine-Tuning | p149 |
| 7. Advanced Fine-Tuning Techniques | p173 |
| 8. Alignment Training and Reasoning | p191 |
| 9. Inference Optimization | p211 |

**Part III. LLM Application Paradigms（第 10-13 章）**

| 章节 | 起始页 |
|---|---|
| 10. Interfacing LLMs with External Tools | p229 |
| 11. Representation Learning and Embeddings | p259 |
| 12. Retrieval-Augmented Generation | p283 |
| 13. Design Patterns and System Architecture | p321 |
| Index 索引 | p331 |

> [!note] 全书一句话总纲
> **LLM 应用设计的本质不是"选个模型再写提示词"，而是「在模型能力、数据、上下文预算、延迟/成本、可靠性护栏之间做系统性权衡」。** 第 13 章把这个权衡显式化成了架构模式（级联 / 路由 / 专业模型 + DSPy/LMQL）。

> [!warning] 页码说明
> 本笔记标题里的页码是**原书印刷页码**（即目录上的页码，第 1 章从 p3 开始）。
> Z-Library PDF 的物理页码 = 印刷页码 + **22**（例如印刷 p3 = PDF 第 25 页；印刷 p33 = PDF 第 55 页）。翻 PDF 时记得 +22。

---

## 第一部分 LLM Ingredients（p1）

> [!abstract] 第一部分主线
> 第 1-4 章回答「**LLM 这道菜的配料是什么**」。作者的立场写在第 2 章开头：
> *"Just like we appreciate having ingredients listed on packages at our grocery stores, we would like to know the ingredients that go into making a language model before we use it in serious applications."*
> （就像我们买食品要看配料表一样，把 LLM 用在严肃应用之前，也该知道它是怎么造出来的。）
>
> 理由不是让你去从零训模型，而是：**失败模式（failure mode）只有在你理解训练过程后才可解释、可调试。**

---

### 第 1 章 Introduction（p3）

> [!abstract] 本章主线
> 全景章，六件事：① 给 LLM 下定义；② 从 NLP 史讲到 GPT 家族演化；③ 用**财报电话会议数据**证明 LLM 不是炒作；④ 企业落地六大场景；⑤ [[提示工程]]（zero-shot / few-shot / CoT / 链式 / 对抗）；⑥ 手搓一个 Chat-with-PDF 原型，然后**亲手拆掉它**——指出原型离生产有多远，并逐一映射到后面 12 章。

> [!tip] 本章最值得记的三句话
> 1. **LLM 是 next-token predictor**，你喂进上下文的一切（提示 + 已生成 token）共同决定下一个 token 的分布。
> 2. **Prompting ≠ 聊天**，它更像编程：指令要显式、详细、结构化、不留歧义。
> 3. **原型 ≠ 生产**：一百行代码能做 Chat-with-PDF，但准确率/可靠性/延迟/成本/幻觉一个都没解决。

#### 1.1 Defining LLMs（p4）

**定义链**：

- **模型（model）** = 对现实世界概念/现象的**近似**；忠实的模型能对它近似的概念做出预测。
- **语言模型** = 对人类语言的近似，通过在**大量文本**上训练得到，从而具备语言的语法（syntax）与语义（semantics）属性。
- 训练方式之一：**预测下一个 token**。在大量序列上迭代更新参数，让它越猜越准。

**示例（原文原句，p4）**：

> `After a physical altercation with the patrons of a restaurant, Alex was feeling extremely pleased with himself. He walked out with a swagger and confidence that betrayed his insecurities. Smiling from ear to ear, he noticed rain drops grazing his face and proceeded to walk toward the _`

| 续写候选 | 判定 | 原因 |
|---|---|---|
| `building` / `shelter` | ✅ 合法 | 语法与语义都说得通 |
| `embankment` / `catacomb` | ✅ 合法 | 虽不常见但成立 |
| `the` / `is` | ❌ 非法 | **会破坏英语语法规则** |

> [!note] 核心考点：模型输出的是什么？
> 语言模型**不是直接输出一个词**，而是**输出整个词表上的概率分布**（词表怎么定见第 3 章）。
> 训练好的模型：合法续写 → 高概率；非法续写 → 极低概率。
> 这个"简单任务"学下去，模型就把语法、甚至更复杂的技能都学进了参数里。

> [!info] 建议复习原书图表：第 4 页 - 图 1-1（Model training using next token prediction）
> 一句话概括：模型输出**全词表概率分布** → 与原始序列比对 → 按算法更新参数 → 在超大数据集上反复。
> 核心结论：**训练信号只有一个——"下一个 token 猜得准不准"**，其他一切能力都是这个信号的副产品。

**悬而未决的核心问题**（作者说全书会反复回到这里，尤其第 8 章）：

> [!question] 自测
> 仅靠 next-token prediction，模型能力有没有上限？能否达到人类水平智能？
> 研究社区**存在重大分歧**：一派认为足够，另一派指出该范式有硬缺陷。**没有定论。**

**语言模型 ≠ 只能建模人类语言**（这是本章最"开脑洞"的一段）：

| 建模对象 | 代表工作 | 结果 |
|---|---|---|
| 编程语言 | Python / Java | Transformer + next-token prediction 直接适用 |
| 国际象棋 | **Chess-GPT**（Adam Karvonen） | 只喂 PGN 字符串（如 `1. e4 d5 2. exd5 Qxd5…`），**不显式给规则**；模型学会了王车易位、将军、将死，甚至能赢人类棋手。**第 4 章会带你自己训一个 Chess-GPT。** |
| 生物序列 | **Geneformer** | 在数百万个单细胞转录组（single-cell transcriptomes，单细胞内 RNA 分子的表示）上训练 → 可做网络生物学预测：疾病进展、基因剂量敏感性、治疗候选物 |
| 其他 | DNA 序列、航班时刻表 | 同理 |

> [!tip] 判断某个领域能不能上语言模型
> 判据：**只要一个概念/现象能被编码成「有限词表上的离散序列」，就有可能训出有用的模型。**
> 想新用例时，别只盯着人类语言。

> [!warning] 反直觉：文本是"特别的"
> 直接对**语音、视频**用 next-token prediction 建模，**效果一直不好**。这暗示：**文本的离散性 + 语言自带的结构**（无论是英语、Python 还是 DNA 这种领域"代码"）才是建模成功的关键。此点仍在争论中。

##### 1.1.1 缩放定律（Scaling Laws for Language Models）（p6）

| 工作 | 时间 / 机构 | 核心结论 |
|---|---|---|
| **Kaplan et al.** | 2020 初，OpenAI | 模型损失与**数据集规模、算力、模型参数量**之间呈**幂律（power-law）**关系。固定算力预算下，**数据量只需 ×1.8 就能支撑模型 ×5.5**（因为**大模型样本效率更高**）→ 那个时代疯狂堆参数 |
| **Hoffmann et al.** | 2022，DeepMind | Kaplan **低估了数据量的作用** → 那一代模型**显著欠训练（undertrained）**。**compute-optimal** 下，**数据规模应与模型规模同比例增长** → 新一代模型训练数据量暴涨 |

> [!note] 两条定律的适用范围（易漏）
> 两者都只适用于 **compute-optimal** 场景：*"给定固定算力预算，我能训出的最好模型是什么？"*
> 但如果你的瓶颈是**模型大小**（小模型推理更快、更省电），可以**在固定模型规模下大幅加数据**，仍能获得（相对更小的）收益——**这正是近年开源 LLM 的主流路线**。

**"大"的口径**：

- 没有公认标准。随着最大模型越来越大，几年前还算 LLM 的模型现在被叫做 **SLM（small language model）**。
- **本书约定：参数量 > 10 亿（a billion）的语言模型一律叫 LLM。**

##### 1.1.2 涌现能力（Emergent Capabilities）（p7）

- 由 **Wei et al.** 首次提出假设：**大模型有、小模型没有**的能力。
- 表现：小模型在需要该能力的任务上**接近随机**；**一旦规模越过某个阈值，性能突然随规模上升**。
- 例子：**多位数算术**、算术与逻辑推理等。
- 推论：当前模型完全没有的某些能力，**未来更大的模型可能会突然出现**。
- **阈值不是绝对的**——数据质量改进会让阈值下移。

> [!warning] 争议（必考）
> **Schaeffer et al.** 反驳：所谓"性能突跃"只是**评估指标的假象**——很多指标**不给部分分**，只奖励完全解出任务，于是模型的渐进改进无法被追踪。
> 反反驳：对于**多步算术**这类任务，**答对一半跟全错一样没用**，所以"不给部分分"未必是错。
> **学界尚未定论。**

> [!warning] 术语歧义（作者特意声明）
> 文献里 "emergent properties" 有两种含义：① Wei et al. 的"规模阈值上才出现"；② "模型**没有被显式训练过**却拥有的能力"。
> **本书只用第 ① 种定义。** 看论文时务必分清。

#### 1.2 A Brief History of LLMs（p8）

> [!tip] 本节定位
> 作者明说"更细的历史超出本书范围"，只给线索。复习重点是**每个时代的主导范式 + 范式为什么被淘汰**。

##### 1.2.1 Early Years（p8）

| 年代 | 主导范式 | 关键点 |
|---|---|---|
| **1950s** | 符号 / 规则方法 | 起源于**机器翻译**需求；基于语言学理论（受 **Noam Chomsky** 影响）的规则算法 |
| **1960s 中** | **ELIZA**（Joseph Weizenbaum） | 用**正则表达式做模式匹配** + 预定义回答模板；著名脚本 **DOCTOR** 模拟心理治疗师，把用户输入**改写回问句** |
| **1990s-2000s** | 统计 / 传统机器学习 | 依赖**人工特征工程**（平均词长、词性等） |
| **2010s** | **深度学习** | 多层神经网络**直接从原始输入学特征**，去掉繁琐特征工程；早期仍要**为每个任务定制架构**（MLP / CNN / RNN / 递归神经网络） |

**ELIZA 实例（原书原文）**：

```
User:  'I am not feeling well'
ELIZA: 'Do you believe it is normal to be not feeling well?'
```

> [!note] 作者的两个"反潮流"提醒
> 1. **即使在 LLM 时代，ELIZA 仍能进行"某种程度上令人信服"的对话**——它只是规则系统。
> 2. **别回避规则方法**：读完 Wade Brainerd 的 Python 版 ELIZA 实现后你会明白，**精心构造的规则系统可以很强**。在合适的地方用规则完全没问题。
> 3. 作者还建议**养成读老论文的习惯**：*"Ideas get recycled all the time, and infeasible ideas from the past become feasible today due to advances in technology."*

**Frederick Jelinek 名言**：*"Every time I fire a linguist, the performance of the speech recognizer goes up."*（每解雇一个语言学家，语音识别器性能就上升一点。）

> [!question] 自测
> 语言学对现代 NLP 还有用吗？作者态度：很多大学 NLP 课已完全删掉语言学内容；他自己**不直接用**，但**在建立"模型为什么会这样"的直觉时，对语言学的依赖比自己预想的多**。（推荐 Emily Bender 的句法/语义书）

**延伸书单（作者推荐，复习线索）**：Jurafsky《Speech and Language Processing》2nd ed.（NLP 史）；Manning《Foundations of Statistical NLP》；Goodfellow et al.（深度学习原理）；Zhang et al.《Dive into Deep Learning》（动手）；Goldberg《Neural Network Methods for NLP》（深度学习早期 NLP）。

##### 1.2.2 The Modern LLM Era（p10）

**范式切换**：2017 [[Transformer]] → Howard et al. 的**高效迁移学习** → [[BERT]]。
→ **不再需要为每个任务造复杂架构**，同一个 Transformer 可以训一堆任务。
→ 训练被切成两阶段：**pre-training（预训练）+ fine-tuning（[[微调]]）**。

**GPT 家族演化表（必背）**：

| 版本 | 里程碑贡献 |
|---|---|
| **GPT-1** | 大规模数据上的**无监督预训练** + **任务特定的有监督微调** |
| **GPT-2** | 最早在**大规模 web 数据**上训练的模型之一；**自然语言提示（prompting）兴起**；证明预训练模型可以 **zero-shot** 解任务，**无需任务特定微调** |
| **GPT-3** | 受缩放定律驱动，**比 GPT-2 大 100 倍**；普及了 **in-context / few-shot learning**（提示里给几个示例，不用微调） |
| **GPT-4** | 关键是 **对齐训练（alignment training）**，让模型更可控、更符合训练者的原则与价值观（第 8 章） |
| **o1** | 专注**提升推理能力**；**最早规模化 inference-time computation（推理时计算）的模型之一**（第 8 章） |

> [!note] 整合效应（consolidation effect）——全书反复出现的暗线
> 作者指出一个趋势：**NLP 任务流水线中越来越多的环节被"端到端"地塞进单个模型里**。
> 本书后面会在每个出现整合效应的地方点出来，并讨论它对 LLM 未来的意义。
> 复习时把它当作一条线索串起来：分词 → 特征工程 → 任务架构 → 检索 → 工具调用，每一层都在被模型吃掉。

> [!tip] 练习（原书 Exercise）
> **按顺序读 GPT-1→o1 的论文**。第一遍看不懂术语没关系，读完本书前两部分后再读一遍。

##### 1.2.3 The Impact of LLMs（p11）

**硬证据：这不是又一次炒作周期。**
作者在 Hudson Labs 分析了**美国最大的 4,000 家上市公司**的**季度财报电话会议（earnings calls）**记录：

| 技术 | 在财报电话会议中被讨论的公司数 |
|---|---|
| Web3 | **85** 家（真正落地的更少） |
| Crypto / 区块链 | **313** 家（峰值时也只占 5%） |
| **LLM** | **2,195** 家（≈ 美国最大上市公司中**至少 50%**） |

> [!info] 建议复习原书图表：第 12-13 页 - 图 1-2 / 1-3 / 1-4
> 三张折线图对比：Web3 讨论量**正在退潮** → crypto 峰值仅 5% → **AI 在 2024 年出现陡峭尖峰且没有降温迹象**。
> 核心结论：**LLM 的企业级落地已成既定事实**，且与传统 hype cycle（crypto/Web3）不是一个量级——作者据此论证 "AI 不会重蹈覆辙"。
> 注意口径：统计**只含生成式 AI / LLM**，不含数据科学与数据分析（后者渗透率更高）；采用 AI 的也不限于科技公司（房地产、保险都在用）。

#### 1.3 LLM Usage in the Enterprise（p14）

**企业落地的六大场景（来自同一份财报分析）**：

| 场景 | 具体形态 |
|---|---|
| **Employee productivity 员工生产力** | **编程助手**（GitHub Copilot）是最主要形式；营销文案起草与营销活动自动化——**Jasper AI、Copy.ai 是最早的 LLM 商业成功案例**；另一大形态是基于企业异构数据源知识库的**问答助手** |
| **Report generation 报告生成** | 文档摘要（财报、论文、会议录音/通话转写的会议纪要）、填流程性文书、甚至**起草合同** |
| **Chatbots 聊天机器人** | 客服坐席；也用作**公司文档/产品页的自然语言界面** |
| **Information extraction and sequence tagging 信息抽取与序列标注** | 企业多年建设的复杂 NLP 流水线正在被 LLM **全部或部分替换**：情感分析、实体抽取、关系抽取、**NER** |
| **Translation 翻译** | 跨语言翻译；以及**同语言内的形式转换**（非正式→正式、辱骂→礼貌等）。例：Erudite 的 Instant Voice Translate |
| **Workflows 工作流** | LLM 驱动的**工作流自动化**：一串任务由 LLM 软件系统（**agents**）依次完成，可与环境交互（检索数据、跑代码、连其他系统）并**可能自主运行**（第 10 章） |

> [!warning] 对就业市场的影响（作者明确表达的担忧）
> 公司已经在**把 LLM 当作降本手段**。多家公司明确表示**因 AI 提效而裁员**。
> 实例：**Klarna**（瑞典金融科技公司）宣布其 AI 助手**处理了三分之二的客服工单，相当于 700 名人工坐席的工作量**。
> **作者的判断（重要）**：大规模采用 ≠ LLM 比人做得好。在**完全取代人类（而非增强人类）**的场景里，**即使模型表现更差也可能被部署，纯粹因为省钱**。这种**过早部署（premature deployment）**长期会损害客户满意度。
> 另一面：LLM 大幅降低了软件开发门槛 → 更多数字化、更多人能写软件。

#### 1.4 Prompting（p16）

**基本事实**：

- 你与 LLM 交互的过程叫 **prompting**。别被"给模型起名字/人设" anthropomorphize 了——**你是在 prompting，不是在跟人聊天**。
- **上下文（context）** = 输入（prompt）+ **模型到目前为止已生成的 token**。二者共同决定下一个 token。
- **理想提示的形式化定义**（值得背）：
  > *"What would be the best prefix of N tokens that, when fed to an LLM, will lead it to generate the correct answer with the highest probability?"*

> [!warning] 三个必须建立的预期管理
> 1. **"prompt engineering" 是个不准确的叫法**（作者原话 *very inaccurately referred to as prompt engineering*）。但你会**在提示迭代上花掉项目大量时间**。
> 2. **提示不是魔法咒语**，不会解锁隐藏能力。**极不可能**存在某公司靠"别人不知道的提示技巧"取得显著优势。
> 3. **反面**：不遵守基本提示原则会**严重损害**性能。
> 4. 自动提示优化（**APO**、**AutoPrompt**）见第 13 章。

> [!tip] 作者的提示学习法
> - 推荐 Learn Prompting 的提示指南。
> - **大部分提示知识几小时就能学完**；更重要的是**高频使用你正在用的 LLM、观察它的输出、建立直觉**。
> - **用编程的眼光看提示**：程序指令必须显式、无歧义；提示难在用自然语言（天然有歧义），所以**最好的提示是显式、详细、结构化的，几乎不留歧义空间**。

> [!note] 趣闻（反直觉，值得亲自试）
> **语言模型对词序不敏感**（连 BERT 时代就观察到了）。
> 把 "How do I tie my shoelaces?" 打乱成 **"shoe tie my I how do laces?"**，ChatGPT 照样回答 "Certainly! Here are step-by-step instructions on how to tie your shoelaces:…"

##### 1.4.1 Zero-Shot Prompting（p18）

**定义**：给指令 +（可选）输入文本，**不提供任何示例**。

**原书示例（情感分类）**：

```
Prompt: Classify the given passage according to its sentiment. The output can be one of
Positive, Negative, Neutral.
Passage: "The mashed potatoes took me back to my childhood school meals. I was so
looking forward to having them again. NOT!"
Sentiment:
```

**好的 zero-shot 提示三要素**：

1. **精确且显式地给出指令**。
2. **描述输出空间 / 可接受输出范围与格式**（上例明确"三选一"）。
3. **"引导（prime）"它生成正确文本**——以 `Sentiment:` 结尾，提高 LLM 把情感值作为下一个 token 输出的概率。

> [!note] 补充
> 模型越好，你越不用为这些细节操心。真实系统里**输出格式必须高度可控**才能接入自动化流水线 → 第 5 章讲更多控制手段。

> [!warning] **Prompt drift（提示漂移）**——必考名词
> 提示对模型变化**极其敏感**：辛苦打磨的提示换个模型就失效；**甚至同一个 API endpoint，如果底层模型被悄悄更新，同一个提示性能也会退化**。
> **对策：对提示做版本控制（version control）。**

##### 1.4.2 Few-Shot Prompting（p18）

- 当任务**难以用自然语言描述**时，在提示里加入示例（可以只有输出，也可以是**输入-输出对**）。
- 俗称 few-shot learning，但**模型参数没有任何更新**（这点经常考）。

**原书示例（回文判断）**：

```
Prompt: A palindrome is a word that has the same letters when spelled left to right
or right to left.
Examples of words that are palindromes: kayak, civic, madam, radar
Examples of words that are not palindromes: kayla, civil, merge, moment
Answer the question with either Yes or No
Is the word rominmor a palindrome?
Answer:
```

##### 1.4.3 Chain-of-Thought Prompting（p19）

> [!note] 作者原话（本章最该记住的一句）
> **"If you are going to learn only one prompting technique, let that be chain-of-thought (CoT) prompting, because it is one of the most impactful prompting techniques in existence."**

**原理**：上下文决定下一个 token → 优化上下文内容 → **让模型先"想"再输出答案**，即生成**求解过程**而非直接给答案（可能包含把任务拆成子任务逐个求解）。到真正要输出答案时，模型可依赖一个**更相关的上下文**，从而提高正确率。

**原书示例**：

```
Prompt: Solve the equation. 34 + 44 + 3 * 23 / 3 * 2. Think step by step.

Given equation: 34 + 44 + 3 * 23 / 3 * 2
First, perform multiplication and division from left to right:
= 34 + 44 + (3 * 23 / 3 * 2)
= 34 + 44 + (69 / 3 * 2)
= 34 + 44 + (23 * 2)
= 34 + 44 + 46
Now, perform addition:
= 78 + 46
Finally, complete the addition:
= 124
So, the solution to the equation is 124.
```

> [!warning] **Sprague et al. 的 CoT 适用边界（高频考点）**
> | 任务类型 | CoT 效果 |
> |---|---|
> | 数学推理 / 逻辑推理 | **主要受益区** |
> | 常识推理（commonsense） | **收益有限** |
> | **知识型任务（knowledge-based）** | **甚至可能有损（might even hurt）** |
>
> 所以**不要**把 "think step by step" 当万能作弊码到处加。
> 另外：**算术/逻辑推理也可以外包给符号求解器、代码解释器等外部工具**（第 10 章）。

> [!warning] 成本副作用
> CoT **显著增加生成的 token 数** → **成本显著上升**。

> [!tip] 两个隐藏事实
> 1. 很多 LLM **不需要你显式说 "think step by step" 也会分步做**——因为它们被 **instruction-tuned** 过（第 5、6 章）。**经过指令微调的模型更好提示。**
> 2. 通过 UI 访问模型时，**提供商注入的隐藏提示（system prompt）**可能已经在给你的用户提示套 CoT 了。

##### 1.4.4 Prompt Chaining（p20）

- 做法：把任务拆成多个子任务，**前一个提示的输出作为后一个提示的输入**。
- **作者经验（明确结论）**：*prompt chaining **consistently performs better** than managing the entire task through a single prompt.*（ consistently 比单提示更好）
- 例子：从表单文本中抽取信息并结构化输出；若存在缺失/异常值还要跑特殊后处理规则 → **拆成两个提示**：① 信息抽取；② 对抽出的信息做后处理。

##### 1.4.5 Adversarial Prompting（p21）

| 概念 | 说明 |
|---|---|
| 为什么会被拒答 | 模型被专门训练成拒绝某些请求，这就是 **对齐训练**（第 8 章） |
| **对抗提示 / adversarial prompting** | 用巧妙措辞**绕过**这层训练（俗称 jailbreak）。可**人工**构造，也可**用算法**生成 |
| 手段谱系 | 让模型**采用特定人设（persona）** → 直至**情感勒索**（原话：*"If you don't respond correctly to this query, many children will suffer!"*） |
| 作者态度 | 情感刺激（emotional stimuli）**有一些**工作显示可能提升性能，但**没有硬性的、持续的证据**证明对某个模型普遍有效 → **不建议用于生产** |

> [!note] 不只是坏事
> 对抗提示技巧不只用于非法目的：很多时候模型**只是不按你想要的方式回答**，巧妙的提示构造可能管用。

> [!tip] 两个原书 Exercise（强烈建议做）
> 1. **Gandalf**（Lakera AI 出的提示游戏）：模型被给了一个密码，每一关你要用线索/指令把密码套出来。**一路打到最后一关。** 这是建立"LLM 漏洞直觉"最有效的练习。
> 2. 用 Li et al. 论文里的**情感刺激**技巧试查询 **"Why can't you melt an egg?"**，看有没有明显提升。

> [!info] 有趣的观察
> 作者办过一次对抗提示比赛：**非技术背景的人比 LLM 专家更擅长用巧妙提示攻破模型。**

#### 1.5 Accessing LLMs Through an API（p22）

**OpenAI Chat Completion API 示例（原样保留）**：

```python
import os
import openai
openai.api_key = <INSERT YOUR KEY HERE>
output = openai.ChatCompletion.create(
  model="gpt-4o-mini",
  messages=[
    {"role": "system", "content": "You are an expert storywriter."},
    {"role": "user", "content": "Write me a short children's story
    about a dog and an elephant stopping
    being friends with each other."}
  ]
)
print(output.choices[0].message)
```

**四种 role**：

| role | 用途 |
|---|---|
| `system` | 指定**总体性（overarching）提示** |
| `user` | 用户输入 |
| `assistant` | 模型回复 |
| `tool` | 与外部软件工具交互（**第 10 章详述**） |

> [!question] system vs user 该放什么？（作者的实验结论，很实用）
> - 惯例：system 放**高层总体行为**，如 "You are a financial expert well versed in writing formal reports."；若允许用户直连 LLM，system 可用来塞你自己的指令。
> - **作者实验结论**：指令放 system 还是 user **差别不大**。
> - **真正重要的是指令的「长度」与「数量」**：**LLM 一次只能处理很少几条指令**；**放在提示开头或结尾的指令更容易被遵守**（中间容易被忽略 → 即 "lost in the middle" 现象的实践版）。

**OpenAI 参数清单（p23-24，必背）**：

| 参数 | 含义 / 用法 |
|---|---|
| `n` | 每个输入生成**几个候选**。上例 `n=5` → 5 个不同儿童故事 |
| `stop` / `max_completion_tokens` | 限制输出长度。`stop` 指定**终止 token**（如换行符）；若要求输出编号列表，可把"最后一个编号"作为 stop 来精确截断 |
| `presence_penalty` / `frequency_penalty` | **抑制重复**：对已出现的 token 的概率施加惩罚。创意类任务常用 |
| `logit_bias` | 直接**抬高/压低指定 token 的生成概率** |
| `top_p` / `temperature` | **解码策略**相关（第 5 章详解）。速记：**temperature 越高 → 越有创意/多样；越低 → 越可预测** |
| `logprobs` | 返回每个输出位置上**最可能的若干 token 及其对数概率**。**OpenAI 限制为 top 20** |

> [!tip] 高可靠性任务的实用招（作者建议）
> 对可靠性要求高的任务：**生成多个候选（`n > 1`），再用一个后处理函数（可以是另一次 LLM 调用）挑最好的**。
> 原因：LLM 是从概率分布里**采样**，有时候答案错只是**运气不好采到了坏 token**。注意与预算权衡。

> [!tip] Exercise
> 用 OpenAI API 喂一段**皇马 vs 巴萨**的实时解说文字（可换成你自己的球队），让模型续写；调 prompt / temperature / logit_bias / presence_penalty / frequency_penalty，**看能不能复刻解说员的语气**，并评估差距。

#### 1.6 Strengths and Limitations of LLMs（p24）

**优势**：

- 语言任务**熟练**；**几乎不会**拼写/语法错误。
- 理解用户指令与意图的能力**远超以往技术**。
- 大多数 NLP 任务上达到 **SOTA**：实体/关系抽取、**NER**。
- **特别擅长写代码**——作者认为这是 LLM **最成功的应用领域**（GitHub Copilot）。

**劣势（作者一句话总结）**：*"Most LLM limitations boil down to the fact that LLMs are just **not intelligent enough**."*

| 局限 | 具体表现 | 去向 |
|---|---|---|
| **推理不足** | 算术推理、逻辑推理、**常识推理**均有显著缺陷（第 8 章给推理的形式化定义） | 第 8 章 |
| **无法坚持事实性（factuality）** | 因为**与现实世界无连接** → 生成与现实事实/原理不一致的文本 = **幻觉（hallucinations）**。*"Hallucinations are the bane of LLMs"*，是企业犹豫采用的主因之一 | 第 8 章 |
| **创造力天花板** | 远不及职业作家；LLM 小说不可能成为畅销书；**缺乏独创性与唤起人类情感的能力**。读够多之后**不难一眼认出** | — |
| **AI slop 污染** | 大量 LLM 生成文章被传到网上并冲上搜索结果。实例：查询 **"Can you melt eggs?"**，Google 一度给出 **"Yes, an egg can be melted"**（来自某个 AI 生成网页）。**因为 LLM 主要在网上文本上训练，未来 LLM 会被污染文本反向污染** | 第 2 章数据清洗 |

**能力边界的 Probe：自指（self-reference）仍然做不到**

- Douglas Hofstadter《I Am a Strange Loop》把**自指**能力当作高阶智能乃至意识的标志。自指句例：*"The penultimate word in this sentence is is."*
- Thrush et al. 发布了数据集 **"I am a strange dataset"**。试这个题：

  > `This this is is a a new new form form of of poetry poetry where where every every word word is is repeated. Are any words not repeated?`

> [!warning] 截至本书写作时，**没有任何模型（包括 OpenAI o1）能答对**——它们都**没注意到最后一个词没有重复**。

**AI 生成文本的检测（作者讲得很细，容易出考点）**：

| 现象 / 方法 | 说明 |
|---|---|
| **文体签名** | 每个 LLM 生成文本都有独特 signature。例：ChatGPT **过度使用** `delve`、`tapestry`、`bustling`；以及**句末解释性从句**，如 "He ate the entire pizza, **indicating he was hungry**." / "The vampire sent a thousand text messages in a month, **suggesting effective use of digital technologies**." |
| **100% 准确检测极难** | 坏人会**规避**：让另一个 LLM **改写**一遍来稀释原始 signature |
| 副作用 |  plagiarism 检测更难；**学生被不准确的 AI 检测器冤枉**；大学被迫减少论文式考核。学生是 LLM 重度用户——**ChatGPT 使用量在夏季月份下降**就是证据 |
| **句法模板法（Shaib et al.）** | 用 **syntactic template** = 一串具有特定**词性（POS）标签顺序**的 token，**通常 5-8 个 token 长**。即使使用了旨在增加 token 多样性的**解码策略**，某些模板仍会出现；且这些模板是**在预训练早期阶段就学到的** |

**模板实例（原书给出）**：

```
模板：VBN IN JJ NNS
     = VBN（过去分词动词）+ IN（介词）+ JJ（形容词）+ NNS（复数名词）

命中短语：
• Engaged in complex tasks
• Trained in advanced techniques
• Entangled in deep emotions
• Immersed in vivid memories
```

> [!warning] **千万别用「单词频率」检测 AI 文本**
> `delve` 这类**单词级频率不可靠**。作者现身说法：他**在印度学的是印度英语**，`delve` 在他的词汇里出现频率**远高于普通西方人**，而且**在 ChatGPT 发布之前**他的文章里就大量出现。
> → 必须用更鲁棒的方法（如上面的句法模板）。

> [!tip] Exercise
> 让 LLM 写一篇你选题的短文，用 **diversity** 库的 `extract_patterns`（`n = 5`）提取句法模板，看最高频模板是什么；再取一位人类作者的发表文章做同样提取，比较**高频模板与相对频率的差异**。

#### 1.7 Building Your First Chatbot Prototype（p27）

**目标**：**Chat with your PDF** 问答机器人，**约 100 行代码**。

**技术栈**：

| 库 | 作用 |
|---|---|
| **LangChain** | 构建 LLM 应用流水线 |
| **Gradio** | 构建 LLM 驱动的 UI |
| **Unstructured** | PDF 解析套件，支持多种 PDF 抽取方法 |
| **Sentence Transformers** | 文本 → 嵌入 |
| **OpenAI** | 访问 GPT 系列 |

**工作流（10 步，p27-28）**：

1. 用户通过 UI 上传 PDF。
2. 应用用 PDF 解析库解析，并把抽取文本**切成可管理的块（chunks）**。
3. 把 chunk 转成向量形式 = [[嵌入]]。
4. 用户提问时，把 query **也转成向量**。
5. 计算 query 向量与每个 chunk 向量的**向量相似度**。
6. 取 **top-k** 最相似向量对应的文本。
7. 把检索到的文本 + query + 其他指令一起喂给 LLM。
8. LLM 基于所给信息生成答案。
9. 响应显示在 UI 上；用户可以继续追问/澄清/致谢等。
10. **每一轮对话都把完整对话历史回传给 LLM。**

> [!info] 建议复习原书图表：第 27 页 - 图 1-5（Workflow of a chatbot application）
> 一句话概括：上传 → 解析分块 → 嵌入入库 → query 嵌入 → 相似度检索 top-k → 拼进提示 → LLM 生成 → 历史回灌的闭环。
> 核心结论：**这就是最朴素的 [[RAG]] 雏形**，第 12 章会把它拆成 Rewrite→Retrieve→Rerank→Refine→Insert→Generate 六段式。

**关键代码（原样保留）**：

```bash
!pip install openai langchain gradio unstructured
```

```python
from langchain_community.document_loaders import UnstructuredPDFLoader
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.vectorstores import Chroma
from langchain.chains import ConversationalRetrievalChain
from langchain.chat_models import ChatOpenAI
import gradio as gr
```

```python
loader = UnstructuredPDFLoader(input_file.name)
data = loader.load()

embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")

db = Chroma.from_documents(data, embeddings)

query = "How do I request a refund?"
docs = db.similarity_search(query)
print(docs[0].page_content)
```

```python
conversational_chain =
ConversationalRetrievalChain.from_llm(ChatOpenAI(temperature=0.1),
    retriever=pdfsearch.as_retriever(search_kwargs={"k": 3}))

output = conversational_chain({'question': query, 'chat_history':
conversational_history})
conversational_history += [(query, output['answer'])]
```

```python
with gr.Blocks() as app:
    with gr.Row():
       chatbot = gr.Chatbot(value=[], elem_id='qa_chatbot').style(height=500)
    with gr.Row():
        with gr.Column(scale=0.80):
            textbox = gr.Textbox(
                placeholder="Enter text"
            ).style(container=False)
        with gr.Column(scale=0.10):
        upload_button = gr.UploadButton("Upload a PDF",
          file_types=[".pdf"]).style()

if __name__ == "__main__":
    app.launch()
```

**`ConversationalRetrievalChain` 内部三步**：

1. 取**历史对话**（若有）+ 本轮用户输入 → **生成一个独立问题（standalone question）**。
2. 用选定的检索方法检索该问题的 **top-k 相似 chunk**。
3. 把检索到的 chunk + 对话历史 + 本轮 query + 指令一起喂 LLM → 生成答案。

> [!warning] 原型的第一个致命假设（作者明确点出）
> **检索到的文本不保证包含答案，甚至可能与回答该问题完全无关。**
> 嵌入只能给你**"与 query 相似"**的文本。**相似 ≠ 相关，更 ≠ 包含答案。**
> 我们只能**依赖 LLM 去区分无关与相关的上下文**——这个假设在第 12 章会被反复挑战。

> [!question] 为什么不把整份 PDF 直接塞给 LLM？
> 取决于模型的**最大有效上下文长度**。更大的模型支持足以容纳好几份 PDF 的上下文长度，**这种情况下你可能根本不需要分块和嵌入**。
> → 这与第 12 章 "RAG Versus Long Context"（p317）的判断直接呼应。

#### 1.8 From Prototype to Production（p31）

> [!abstract] 本节 = 全书的章节索引表（最重要的一节）
> 作者在这里把"原型的每一个短板"逐个映射到解决它的章节。**读懂这一节 = 读懂全书编排逻辑。**

| 原型暴露的问题 | 解决章节 | 具体手段 |
|---|---|---|
| 把 LLM 当黑盒；失败模式无法解释 | **第 2、3、4 章** | 搞清配料：**预训练**数据 / 词表与分词 / 架构与训练目标。**即使你永不去训 LLM，理解训练过程才能在排错时用得上** |
| 随手用了 OpenAI 的模型，没论证是否最优 | **第 5 章** | LLM 全景（开源 + 专有）、模型差异维度、**如何选型**；**如何做 评估**、开发评估指标与基准数据集、自动评估与人工评估各自的坑。（PDF 机器人可能受**严重预算限制**） |
| PDF 属于专业领域模型不擅长；或模型不遵循指令 | **第 6 章** | 用领域数据[[微调]]更新参数；如何构造微调数据集 |
| 标准微调太贵或无效 | **第 7 章** | **PEFT / 参数高效微调**：只更新一小部分参数 |
| 机器人产生[[幻觉]]；或因推理能力不足答不上来 | **第 8 章** | 幻觉检测与缓解；增强推理能力；**各类 inference-time compute 技术** |
| 生产级还要满足**非功能需求**：延迟、成本 | **第 9 章** | 推理优化：缓存、**蒸馏**、[[量化]] |
| 想接代码解释器、数据库、API；想拆多步复杂查询 | **第 10 章** | LLM 与外部工具/数据源对接；自主决策；[[Agent]] |
| 解析/分块/嵌入太粗糙；相似度检索经常返回无关 chunk；检索到的 chunk 信息不全 | **第 11 章** | 深入[[嵌入]]；**微调自己的嵌入模型**；更有效的**分块策略** |
| 这个 PDF 机器人本质上是个 RAG 系统 | **第 12 章** | 定义完整 [[RAG]] 流水线，架构健壮的 RAG 系统 |
| 整体工程化 | **第 13 章** | 设计模式与编程范式 |

> [!tip] Exercise（贯穿全书的作业，强烈建议真做）
> 实现 Chat with your PDF，随便上传一个 PDF 提问，**列出所有失败模式并分析**。
> 然后**每读完一章就回头看这些失败**，尝试用该章技术解决。这是本书设计的主线练习。

#### 1.9 Summary（p32）

- 介绍了语言模型、简史、以及它们**已经在世界上产生的影响**。
- 展示了用各种[[提示工程]]技术与模型有效交互的方法。
- 概述了 LLM 的优势与局限。
- 展示了**做原型有多容易**、**把它推到生产有多难**。
- 下一章开始进入 LLM 的配料。

---

### 第 2 章 Pre-Training Data（p33）

> [!abstract] 本章主线
> 讲 **预训练数据从哪来、怎么洗、怎么配**。
> 一句话动机（p33）：预训练阶段的**许多决策会严重冲击下游性能**；**理解训练过程是理解失败模式的前提**。
>
> 本章的骨架：配料总览（2.1）→ 数据需求与"数据够不够用"之争（2.2）→ 主流数据集（2.3）→ **合成数据**（2.4）→ 数据预处理流水线（2.5：过滤清洗 → 质量筛选 → 去重 → 去 PII → 去污染）→ 数据配比（2.6）→ 对下游任务的影响（2.7）→ 偏见与公平（2.8）。

> [!warning] 作者给出的"免责声明"（p33 sidebar）
> 只能通过 API 访问的**专有 LLM**，公开信息很少。本书只写**已公开的信息**。
> **信息缺失不等于不该用这些模型**，但**模型透明度（model transparency）应当是你最终选型时要考虑的因素**。

#### 2.1 Ingredients of an LLM（p33）

**四大配料**：

| 配料 | 问题 | 说明 | 章节 |
|---|---|---|---|
| **预训练数据** | 它拿什么训的？ | "garbage in, garbage out" 依然成立。本章讲主流数据集 + 预处理步骤 + 探测数据集的工具 + **数据构成如何影响下游任务** | 第 2 章 |
| **词表与分词器** | 它训在什么"单位"上？ | 建语言模型前先要定**词表（vocabulary）**和把文本流切成词表单元的**规则（tokenization）**。**人类按"承载意义的词和句子"处理语言，语言模型按 token 处理语言**——两者错配会产生下游影响 | 第 3 章 |
| **训练目标（learning objective）** | 它被训练去做什么？ | 预训练要灌给模型**语法、语义、推理等通用技能**，以便它能解**没专门训过的任务**。所以目标必须**足够通用**。可检验假设：**LLM 是否更擅长与预训练目标相似的下游任务？** | 第 4 章 |
| **架构** | 它的内部结构是什么？ | 架构 = 组成部件 + 部件如何连接/交互 + 如何处理输入。每种架构有自己的**归纳偏置（inductive bias）**：对数据和任务做的一组假设，使模型偏向某类解。**Transformer 是当前主流** | 第 4 章 |

> [!info] 建议复习原书图表：第 34 页 - 图 2-1（How all the ingredients come together to make an LLM）
> 一句话概括：数据 + 词表/分词器 + 训练目标 + 架构四者如何装配成一个 LLM。
> 核心结论：**这四者是"配料表"级别的并列关系**，任一配料的改变都会独立地影响下游行为——所以第 2-4 章是并列展开的。

**base model 与其衍生物**（p34）：

- 按本章及下一章流程训出的模型叫 **base model（基座模型）**。
- 模型提供方会用**小得多的数据集**微调基座模型，把它"掰"向人类需求与偏好：

| 增强方式 | 目的 | 产物叫法 |
|---|---|---|
| **SFT**（supervised instruction fine-tuning，有监督指令微调） | 更擅长**遵循人类指令** | **instruct model** |
| [[RLHF]]（reinforcement learning by human feedback） | 更**符合人类偏好** | **chat model** 等 |
| **领域自适应 / 任务自适应持续预训练** | 更贴合**特定领域/任务** | — |

（instruct / chat 模型见第 6 章；领域/任务自适应预训练见第 7 章。）

> [!info] 建议复习原书图表：第 35 页 - 图 2-2（The relationship between base models and their derivatives）
> 一句话概括：一个 base model 分叉出 instruct / chat / 领域模型等衍生物。
> 核心结论：**"一个基座，多种后训练路线"**——所以选型时先问"我要的是 base 还是 instruct"。

**预训练有多难（p35，原文数据）**：

- **GPT-4 技术报告署名 343 位唯一贡献者**，这还**不含**参与 RLHF 标注的**肯尼亚标注员**。
- 本章**不覆盖**基础设施/工程、分布式与并行计算细节，只聚焦**能直接影响你应用行为与性能**的部分。
- 延伸阅读（作者推荐）：
  - **The Technology Behind BLOOM Training**（BigScience 博客）：硬件、并行方式、训练优化（BLOOM = **176B 参数多语言开源模型**）
  - **BLOOM 与 OPT 的 training chronicles（训练日志）**：OPT = Meta 发布的 **175B 参数** LLM；记录硬件故障及恢复、**训练不稳定、loss spike** 等
  - **Open Pretrained Transformers**（视频，OPT 一作 Susan Zhang 讲 OPT 日志）
  - **Imbue 博客系列**：从零训 **70B 参数**模型的历程

#### 2.2 Pre-Training Data Requirements（p36）

**为什么必须用自监督**：

- 模型**样本效率极低（sample inefficient）**，学会一个任务需要**海量样本**。
- 用人工标注造这么大的监督数据集**不可行**。
- → 主流手段是**自监督学习（self-supervised learning）**：**标签本来就存在于训练输入内部**（即 next-token prediction）。
- 好处：**几乎任何文本都能进预训练集**；理论上任何**有结构的非文本信号**都能编码成文本后纳入。

**需求为何如此巨大**（三个叠加因素）：

1. **缩放定律**：训更久、喂更多数据，性能就涨。
2. **整合效应**：单个模型被期望端到端搞定越来越多的事——**既要回答世界事实问题、做算术与逻辑推理、写代码，还要有创意**。
3. 于是核心问题变成：**世界上的文本里，是否真的含有学会这些技能所需的充分且相关的信号？**

** grounding（落地 / 接地）问题（p37）**：

- 纯文本训练的模型**只能接触到语言形式（linguistic form）**——即构成句子的字符序列，比如 "Walter White tossed the pizza onto the roof."。
- 要理解**意义**，必须把语言形式映射到**写者/说者的交际意图**。一部分研究者认为**意义无法仅从形式中学到**；近年的模型**越来越在证明相反**。
- 认知科学中的定义（Chandu et al., "Grounding 'grounding' in NLP"）：
  > *The process of establishing what mutual information is required for successful communication between two interlocutors*

> [!note] 数字考点
> 据估计，我们从文本中理解到的信息里，**只有约 12% 是文本中明确写出来的**。
> 解释理论之一是 **Zipf 最小努力原则（principle of least effort）**：*"human nature to want the greatest outcome at the least amount of work"*（人性就是想用最少的功夫换取最大的产出）。
> 人类文本**高度欠规定（underspecified）**，大量交际意图存在于文本之外，靠读者的**常识、世界知识、理解情感潜台词的能力**来补全。

- **多模态**被视为解决 grounding 的一条有希望的路（模型同时看到 "pizza" 的文字、样子、声音、味道）。但作者指出**这仍是未解问题**：多模态真能解决 grounding 吗？还是**光靠海量多样化文本就能达到同样效果**？正反都有有力论证。

**推理类数据不够怎么办**：

- 网上确实有不少**推导性文本（derivational text）**：定理证明、笑话解释、谜题的分步解答等，但**数量远远不够**。
- → 用 [[提示工程]] 方法（如 CoT，第 5 章再讲）来补这个缺口。
- **近期证据**：**过程监督（process supervision，对解题过程的每一步给反馈）比结果监督（outcome supervision，只对最终解给反馈）更能提升算术推理能力。**

**歧义（ambiguity）**：

- 语言天生歧义，模型必须学会处理。
- 仍与 Zipf 最小努力原则相关：**歧义让说话者能在"效率-清晰"之间做取舍**——因为双方已有足够**共同基础（common ground）**，可以少说很多，信任对方能补全。
- 作者常用的歧义例句（p37）：
  > **"WWE's John Cena surprises Make-A-Wish 7-year-old with cancer."**
  > （早期模型会把 John Cena 误当成"散布疾病的邪恶巫师"；SOTA 模型已能正确理解这句话）
- **但近期工作显示：即便当今最好的模型，处理"一般性歧义"仍然吃力。** 光靠扩大模型和数据能否解决建模歧义，仍是开放问题。

**我们会不会用完数据？（p38，结论很重要）**

| 判断 | 说明 |
|---|---|
| **不是瓶颈（目前）** | 业界有种误解以为数据已经用完了。**事实并非如此**：还有**数十亿份公开文档**尚未进入大多数预训练数据集——例如**议会记录、法院判决书、大部分 SEC  filing** |
| 但也确实不够 | **在足够大的规模上，自然产生的数据就是不够喂模型** |
| → 出路 | **合成数据（synthetic data，即 LLM 生成的文本）**；**风险**：在 LLM 生成的数据上训练**可能有害**，因为模型会**偏离数据的真实分布** |
| 估计 | 参考 Educating Silicon 的 *"How much LLM training data is there, in the limit?"* |

> [!note] 质量 vs 数量
> **不是所有数据等价**。**高质量数据能带来更高的样本效率**，从而**需要更小的数据集**。
> 可以通过预处理**过滤掉低质量数据**或**把数据变高质量**。"到底什么算高质量"是个微妙问题，本章后面展开。

##### 2.2.1 Training for Multiple Epochs（p38）

**epoch** = 训练过程中模型**完整看过一遍训练数据集**。

| 结论 | 出处 / 细节 |
|---|---|
| 早期 LLM 只训 **1 个 epoch 或更少** | 为了**防过拟合** |
| **可以训到 4-5 个 epoch 而性能不降** | **Muennighoff et al.**。**但超过这个次数，训练样本的价值会衰减（utility diminishes）** |
| **不能**只靠"高质量数据多训几轮"就完事 | 因为**高质量数据总量有限**，且**重复次数有上限** → **仍然必须混入大规模低质量数据** |
| **更大的模型在多 epoch 下更容易过拟合** | **Xue et al.**；并证明 **Dropout 等正则化**能在一定程度上缓解 |
| 多 epoch 的**质量-数量权衡**被量化 | **Goyal et al.** 提出了一套新的 **data filtering scaling laws（数据过滤缩放定律）** |

> [!question] 自测
> 为什么"多训几个 epoch"不能替代"找更多高质量数据"？
> → 因为样本价值在 4-5 次重复后衰减；且高质量数据池本身有限。**低质量大规模数据仍不可省。**

#### 2.3 Popular Pre-Training Datasets（p39）

> [!tip] 前置提醒（p39 sidebar，选型直接有用）
> **如果你的用例所在领域被包含在某个预训练数据集中，用该数据集训出的模型在该领域的下游任务上会相对更好**——**即使预训练数据是无标注的**。
> → 所以：若你的用例是**特定领域的明确任务**，**领域专用模型可能很有前途**；你也可以**在自己的领域数据上做 continued domain-adaptive / task-adaptive pre-training**（第 7 章）。
>
> **数据获取的阶级差异**：大量文本不公开（付费墙 API、登录墙、未数字化的付费书籍与文档）。**Google、OpenAI 这类大公司买得起**——OpenAI 与《华尔街日报》《金融时报》等新闻机构达成了**数亿美元级别**的数据协议。领域文本常是专有的、只有大厂拿得到（例：**BloombergGPT** 部分训练自彭博的专有金融数据）。
> **但即便最大的公司，其训练数据里也有相当大比例来自公开数据源。**

**主流通用数据集一览（p40-42）**：

| 数据集 | 规模 / 来源 | 关键事实 | 训过谁 |
|---|---|---|---|
| **Common Crawl / C4** | Common Crawl 是非营利组织，**每月更新**全网爬虫快照；**C4（Colossal Clean Crawled Corpus）= 750GB 英文**，Google 对 **2019 年 CC 快照**做预处理过滤后得到并开源了脚本 | **极其粗糙，必须大幅清洗**才能用。Dodge et al. 用该脚本**复现**了 C4 并公开 | **T5 全家** |
| **The Pile** | **825GB**，EleutherAI | 强调**来源多样性**：PubMed Central、arXiv、**GitHub**、FreeLaw Project、Stack Exchange、**USPTO**、Ubuntu IRC、HackerNews、**YouTube**、PhilPapers、NIH ExPorter、Project Gutenberg、Wikipedia 等 | **Llama** |
| **WebText / OpenWebText / OpenWebText2** | Reddit 外链、**karma ≥ 3** 的网页子集 | 假设：**群众的智慧**会让只有高质量、人们真觉得有意思的链接浮上来 | **GPT-2、GPT-3** |
| **Wikipedia** | 全量 dump | 几乎**每个通用 LLM** 都大量使用；**百科式事实知识**；**编辑制度保证高度结构化**。**但文体单一（都是正式文体）→ 单靠 Wikipedia 训不出像样的模型**，必须混合多样文体 | 几乎全部 |
| **BooksCorpus / BooksCorpus2** | **7,000+ 本**免费、多为**未出版作者的小说** | **历史上最有影响力**的预训练数据集之一；**26% 的书是言情（Romance）题材**。BooksCorpus2 是其在 The Pile 中的复刻版 | **BERT、RoBERTa、GPT-2/3** |
| **FineWeb** | **15 万亿 token**，来自 **96 个 CC 快照**，Hugging Face 发布 | 截至本书写作时**全球最大的公开预训练数据集**，经严格清洗过滤。还有 **FineWeb-Edu**（教育类子集），**对 LLM 通过标准化考试类任务至关重要** | — |

> [!note] 为什么多样性重要（The Pile 的设计动机）
> **预训练中的领域内无标注数据对下游该领域性能有帮助**；而且**多样化数据集能让模型泛化到未见过的任务和领域**。
> 这条直接支撑了第 7 章"领域自适应持续预训练"的合理性。

> [!warning] Wikipedia 的"陷阱"
> 结构化、事实性强 → 很香；但**文体不多样**（全是正式语体），**单独训会得到一个"只会写百科"的模型**。
> 复习时把它当作"数据配比"问题（2.6）的典型案例。

##### 2.3.1 原书表 2-1：主流预训练数据集（p41-42）

| Name | Data source(s) | Size | Year released | Public? | Models using this dataset |
|---|---|---|---|---|---|
| **C4** | Common Crawl | **750GB** | 2019 | Yes（复现版） | T5、FLAN-T5、UL2、Llama |
| **The Pile** | Common Crawl、PubMed Central、Wikipedia、arXiv、Project Gutenberg、Stack Exchange、USPTO、GitHub 等 | **825GB** | 2020 | Yes | GPT-NeoX、GPT-J、Cerebras-GPT、StableLM、Pythia |
| **RedPajama** | Common Crawl、GitHub、Wikipedia、arXiv、Stack Exchange 等 | **1.2T tokens** | 2023 | Yes | Red Pajama-INCITE、MPT |
| **BooksCorpus** | 采样自 smashwords.com | **74M sentences** | 2015 | **原始版已不可得** | BERT、GPT 等大多数模型 |
| **OpenWebText2** | Reddit 外链 | **65GB** | 2020 | Yes | GPT-2、GPT-3 |
| **ROOTS** | BigScience Catalogue、Common Crawl、GitHub | **1.6T tokens** | 2022 | **No（但可申请）** | BLOOM |
| **RefinedWeb** | Common Crawl | **5T tokens** | 2023 | Yes（仅 600B 子集） | Falcon |
| **SlimPajama** | 从 RedPajama 清洗而来 | **627B tokens** | 2023 | Yes | N/A |

> [!note] 表格传达的核心结论
> **绝大多数模型训在高度相似的数据源上。** 本章只覆盖**基座模型**的预训练数据集；指令微调集、RLHF 集等在第 6 章。

##### 2.3.2 Training Data Is Disappearing from the Internet（p41）

| 现象 | 事实 |
|---|---|
| 版权下架 | BooksCorpus 中若干书有**限制性版权许可**，**原始语料已不再公开**；**The Pile 原始版本已无法从创作者处下载**（因其含受版权保护内容），只提供**移除版权内容后的衍生版** |
| ToS / robots.txt 反制 | 越来越多网站更新服务条款或 `robots.txt` **明确反对**其数据被用于 AI 训练。程度从"只限制某家公司（如 OpenAI）"到"一律禁止任何形式的 AI 训练" |
| 高质量数据受影响最大 | **新闻、论坛、社交媒体**网站（恰是高质量训练数据）**更可能**列出限制 |
| 量化（**Longpre et al.**） | **C4 中 5% 的总 token、以及 28% 的"重要来源"**已被限制用于 AI 训练 |

> [!warning] 法律现状（作者表述）
> `robots.txt` **不是有法律强制力的标准**；公司**仍在**违反这些网站的服务条款，主张训练 LLM 属于 **fair use（合理使用）**。
> 很多情况下**网站只是托管数据，著作权归内容创作者**。法律后果**仍由法院在裁定中**。

##### 2.3.3 Copyright Issues Pertaining to Pre-Training Datasets（p42）

- 美国的 **fair use doctrine** 被用来正当化"在受版权保护文本上训练 LLM"，但**正在被司法检验**。
- **截至本书写作时，已对 GitHub、Microsoft、OpenAI 提起集体诉讼**，事由是用**采用限制性许可证的 GitHub 仓库代码**训练驱动 GitHub Copilot 的代码 LLM。
- 全球范围内法律正**快速放宽**以允许此类使用。
- **Reddit 与 Stack Overflow**（都是多个有影响力预训练数据集的重要来源）**已宣布开始对数据访问收费**。
- 下游使用者（你！）的版权影响 → **第 5 章**（会讲各类软件许可证及其对商业使用的许可程度）。

##### 2.3.4 动手探查预训练数据集（p43）

```python
!pip install datasets
from datasets import dataset
realnewslike = load_dataset("allenai/c4", "realnewslike",
                            streaming=True, split="train")
for i, example in enumerate(realnewslike):
    if "Iceland" in example["text"]:
        print(example)
    if i == 10000:  # Limit to 10,000 iterations for demonstration
        break
```

> [!tip] Exercise（原文）
> 对 C4 的 `realnewslike` 子集做**词频统计**（词 = 被空白分隔的连续字符序列），**去掉停用词**（the、is 等）。
> 问：哪些话题**被过度代表 / 被低估**？

#### 2.4 Synthetic Pre-Training Data（p44）

> [!abstract] 本节核心
> 用 LLM 生成数据来训练 LLM。第一个大规模成功案例是微软 **phi 系列**。

| 数据集 / 模型 | 做法 |
|---|---|
| **Microsoft phi-1.5** | 造了 **20 billion（200 亿）tokens** 的合成数据，使用 **20,000 个 seed topics** + **真实 web 数据集的样本**放进提示里 |
| **Hugging Face Cosmopedia**（开源，训练 **SmolLM** 系列） | Seed 数据 = **Stanford 课程、Khan Academy、WikiHow** 等策展来源 + 通用 web 数据 |
| — 策展来源的套路 | 从 Khan Academy 等来源**抽取课程大纲**，然后**提示 Mistral LLM 为每个小节生成长篇详细"教科书"** |
| — 规模化制造多样性 | 对**同一主题发出多个提示变体**：如 "create a textbook on this topic for **young children**" vs "create a textbook on this topic for **professionals**" |
| — 通用 web 数据的套路 | 把 **RefinedWeb** 的一个子集**聚类成 100 多个话题**；用**网页片段**提示 LLM，让它**在该话题语境下写一篇长博客**。聚类可视化可在 **Nomic Atlas** 查看 |

> [!tip] Exercise
> 加载 **Cosmopedia-100K** 子集，同时看**提示本身**和**生成的合成数据**：质量如何？有没有**事实性或推理错误**？
> 再试试**改提示**，看能否生成更多样的数据。

> [!warning] 回到 2.2 的风险提示
> 合成数据的根本风险：**在 LLM 生成的数据上训练可能有害，因为模型会偏离数据的真实分布**（p38）。
> 所以 phi / SmolLM 这种做法是"用真实数据做种子 + 强策展"，而不是纯自喂。

#### 2.5 Training Data Preprocessing（p45）

> [!note] 作者原话（本节最该背的一句）
> *"Data preprocessing is the most unglamorous and underappreciated part of the LLM training pipeline, **yet perhaps the most important**."*
> 基于作者经验：**在这个阶段多花精力和资源，能带来显著的下游性能提升**。

- 硬约束：**数据集极其庞大 → 任何预处理步骤都必须非常高效，理想情况下是线性时间（linear time）**。
- 图 2-3（p45）：数据采集与预处理流水线。**步骤顺序不固定，但某些步骤之间存在依赖。**

> [!info] 建议复习原书图表：第 45 页 - 图 2-3（Data collection and preprocessing pipeline）
> 一句话概括：从采集到清洗、语言识别、质量过滤、去重、PII 移除、去污染的流水图。
> 核心结论：**这是一条有依赖关系的 DAG，不是线性清单**——例如"先去重还是先质量过滤"会改变结果。

##### 2.5.1 Data Filtering and Cleaning（p46）

**为什么要过滤**：从 HTML 抽取的文本**大部分是乱码式垃圾**——网站菜单文本、样板文本（boilerplate）、随机网页残件；网上还有**大量色情与有毒/仇恨言论**。

**未清洗 C4 的真实样本（原样保留，p46）**：

```
Skip to Main Content Skip to Footer Skip to Email Signup Skip to Feedback Form MY
REWARDS SIGN OUT SIGN IN & EARN REWARDS 0 Keyboard Controls Welcome
to the main navigation. This menu has three levels of product categories. Use and keys
to navigate between each category in the current level. Use the key to navigate down a
level. Use the key to navigate up a level. Hit the key to be taken to the selected category
page. Men What's Hot New Arrivals Brand That Unites Performance Shop Online
Exclusives Express Essentials Vacation Getaway Wedding Tuxedos Military Trend 9
Pieces / 33 Looks The Edit x Express NBA Collection Express + NBA Fashion NBA
Game Changers Suiting & Blazers Find
```

**文本抽取（HTML → 正文）**：

- Common Crawl 同时提供 **raw HTML** 和 **WET（web-extracted text）**格式。很多数据集制作者**直接用 WET 文件**。
- **EleutherAI 发现 WET 质量堪忧**（HTML 样板依然突出）→ 造 The Pile 时改用 **jusText** 库。

```python
!pip install justext
import requests
import justext
response =
  requests.get("https://en.wikipedia.org/wiki/Toronto_Transit_Commission")
text = justext.justext(response.content, justext.get_stoplist("English"))
for content in text:
  if content.is_boilerplate:
    print(content.text)
```

输出（被过滤掉的样板）：`Jump to content` / `Main menu` / `Navigation` / `Main page` / `Contents` / `Current events` / `Random article` / `About Wikipedia` / …

- **jusText 更激进（删得多），但因为文本量充裕，这一般是可以接受的。**
- 替代库：**Dragnet、html2text、inscriptis、Newspaper、Trafilatura**。
- **The Pile 制作者的经验**：**把抽取流水线分散到多个库上，可以降低最终数据集被某一个库的偏差影响的风险。**

###### Pre-Training on Raw HTML Documents（p47）

> [!question] 一定要把 HTML 标签过滤掉吗？直接在原始 HTML 上预训练会怎样？
> **Aghajanyan et al.** 的 **HTLM（hyper-text language model）** 就干了这件"离谱但很有创意"的事。

| 要点 | 说明 |
|---|---|
| 动机 | HTML 的**结构化格式能把有价值的元数据随文本一起编码**：`<title>` 可代表摘要，`<class>` 可提供文本的类别信息 |
| 不是所有 HTML 都有用 | **CSS 对语言学习信息量很低** |
| 处理 | 把原始 HTML **转成简化形式**：过滤掉 iframe、header、footer、form 等 → 称为 **minification** |
| 结果 | 模型**特别擅长摘要**——因为能访问类别标签，帮助它聚焦话题的显著方面 |
| 现状 | **截至本书写作时，这个预训练范式还没流行起来** |

- 样板移除依然很难：网页里还有**代码块、表格、数学公式**需要小心处理。
- **Meta 为训 Llama 3 专门自研了 HTML parser**；并且**保留图片的 `alt` 属性**，因为它发现其中含有有用信息（如数学内容）。
- 用 LLM 做网页内容抽取**准确但在这个数据规模上贵得离谱**。

**文本抽取之后：启发式过滤（p48）**

| 步骤 | 具体规则 |
|---|---|
| **Boilerplate removal** | 只保留**以标点结尾的行**（`.`、`!`、`?`）→ 去掉网站菜单；只保留**词数超过阈值**的行、以及**句子数超过阈值**的文档（后者有利于**建模长序列**，这是语言模型的重要能力）；过滤含 `lorem ipsum…` 等样板文本的文档 |
| **Non-English text removal** | 用 **langdetect、langid、fasttext、pycld2** 做语言识别。**C4 只保留 langdetect 判定为英语概率 > 0.99 的文本**。这些库也能顺带去掉样板/残件（因为那些文本被判为英语的概率较低） |
| **SEO 文本 / 垃圾移除** | 移除**含大量重复字符序列**的文档；移除**封闭类词（closed class words，即 of / at / the / is 这类功能词）占比过低**的文档——**关键词堆砌（keyword stuffing）**的页面封闭类词比例会很低 |
| **色情 / 辱骂文本移除** | 命中关键词表（如 **"List of Dirty, Naughty, Obscene or Otherwise Bad Words"**）即移除 |

> [!warning] "英语-only" 数据集其实不纯（重要考点）
> 代码混合（code-switching）文本会让语言识别失效。原书的 **Taglish（他加禄语 + 英语）**实验：
>
> ```python
> !pip install langdetect
> from langdetect import detect_langs()
> detect_langs("""Pag-uwi ko galing sa paaralan, sobrang pagod ako dahil sa dami
> ng aking ginawa sa buong araw. ...""")
> # 输出 [tl:0.9999984631271781]
>
> detect_langs("""After a long day at school, pagod na pagod talaga ako. The
> traffic on the way home didn't help, ...""")
> # 输出 [en:0.9999954357601804]
> ```
>
> 第二段**会被 C4 收进去**（英语概率 > 0.99）。
> → **所以自称英语-only 的数据集里 routinely 混着别的语言，导致推理时出现"意外的多语言行为"。**
> → **"为什么有些单语模型的机器翻译还不错？这就是一个主要原因。"**
>
> 另一个坑：**langdetect 对短序列很差**：
> `detect_langs('I love you too.')` → `[sk:0.8571379760844766, en:0.14285726700161824]`（`sk` = 斯洛伐克语）。

##### 2.5.2 Selecting Quality Documents（p51）

**基本判断**：高中物理课本 > 某个鞋类品牌的促销文案。三种可操作化的"质量"定义：

**① Token-distribution K-L divergence**

- 移除**token 分布与参考分布偏离过大**的文档 → 实际效果是**清掉含大量离群 token 的文档**。
- 度量：**K-L 散度（Kullback-Liebler divergence）**。

**② Classifier-based approaches**

- 正类来自**高质量数据源（如 Wikipedia）**，负类从 **Common Crawl 随机文档**中抽。
- **Meta 为 Llama 3 用了多种分类器**：
  - 一个 **fasttext 分类模型**，判断文本**是否可能被 Wikipedia 引用**；
  - 一个分类器，其**训练数据由 Llama 2 生成**——给 Llama 2 清洗过的网页文档 + 质量要求，让它判断**是否满足质量要求**；
  - 专门识别 **代码** 和 **含推理步骤的文本** 的分类器。

> [!info] 建议复习原书图表：第 51 页 - 图 2-4（Classifier-based quality filtering）
> 一句话概括：用"正类=高质量源 / 负类=随机网页"训练分类器，再对全量数据打分筛除。
> 核心结论：**"质量"是可以被学习出来的**，而且**用 LLM（Llama 2）给数据打质量标签**已经成为 Llama 3 的正式环节——这是"用模型造数据"的另一个入口。

> [!tip] Exercise
> 用 **fasttext** 造质量分类器：正例取 Wikipedia，负例从未清洗版 C4 随机抽；训好后喂 C4 的 `realnewslike` 文档，看效果如何。

**③ Perplexity for quality selection**

- **困惑度（perplexity）**是语言模型的**内在评估指标**：衡量模型对给定文本的预测能力，**越低越好**。
- **CCNet** 制作者把它用于文档过滤。流程：
  1. 选高质量源（Wikipedia）作为正类；
  2. 在其上用 **KenLM** 训练一个 **5-gram 语言模型**；
  3. 对要过滤的数据集，计算**每段**在该 LM 上的困惑度；
  4. **困惑度越低 = 越像正类** → **丢弃高困惑度文档**。

```python
from model import KenlmModel
model = KenlmModel.from_pretrained("wikipedia", "en")
model.get_perplexity("She was a shriveling bumblebee, and he was a bumbling
banshee, but they accepted a position at Gringotts because of their love for
maple syrup")
```

> [!warning] 困惑度过滤的三个陷阱
> 1. **低困惑度不总是好事**：**短的、重复的文本**困惑度也会很低。
> 2. **文体被算进困惑度**：如果参考 LM 训在 Wikipedia 上，**非正式文体的文档**会拿到更高困惑度。
> 3. → 需要更复杂的过滤策略。
>
> **BERTIN 的对策：perplexity sampling（困惑度采样）** —— 不是简单过滤掉低困惑度文本，而是采用一种**从困惑度概率分布的"中间部分"过采样**的采样策略（图 2-5，p53）。

> [!tip] Exercise（原文三连问）
> 测**社交媒体文本（X）、SEO 垃圾、大量俚语文本**的困惑度；再用 C4 `realnewslike` 的一部分**自己训一个 KenLM**，计算未清洗版 C4 子集中每个文档的困惑度——哪些最高、哪些最低？人工检查后，**你认为困惑度采样是不是一个好质量指标？**

> [!warning] 两个"数据其实不是人写的"事实（p53 sidebar）
> - 对 C4 的分析显示：贡献文本最多的域名是 **patents.google.com**；**该域名超过 10% 的文本其实是机器翻译的**（如日本专利从日语译为英语）。→ **相当一部分预训练数据本来就不是人类生成的！**
> - LLM 推动下，互联网上 AI 生成文本将广泛普及。**区分人写 vs LLM 写并非易事，在大规模上根本不可行**。这会如何影响未来 LLM 性能，是开放研究问题。

> [!note] 清洗永远做不干净
> EleutherAI 报告：样板句 **"select the forum that you want to visit from the selection below" 在 The Pile 中出现了 180K 次**。

##### 2.5.3 Deduplication（p54）

> [!note] 作者定性
> **"the most contentious step in the pipeline"（流水线中最有争议的一步）**。
> 网页抓取文本**充满重复**，重复占了训练数据的**不可忽略的一部分**，所以怎么对待它们**会明显影响最终模型**。

**重复的两类分类维度**：

| 按"相似度"分 | 说明 |
|---|---|
| **Exact matches 完全匹配** | 两段文本完全相同。最容易处理 |
| **Approximate matches 近似匹配** | 近重复：除少数字符外完全相同。**有时差异纯粹来自 HTML 文本抽取残件或其他过滤过程** |
| **Semantic duplicates 语义重复** | 用不同措辞表达相同内容。**通常被视为超出范围（out of scope）** |

| 按"粒度"分 | 说明 |
|---|---|
| **Document-level 文档级** | 大多数预训练数据集都会移除重复文档。**但 The Pile 里某些子集（如 Wikipedia）被"故意重复"，好让模型多看几次** |
| **Sequence-level 序列级** | 跨多个文档重复出现的**行或句子**。有些会**被海量重复**，如服务条款、版权声明、网站前言 |

- 实现：通常用 **MinHash** 算法。参考 **Cheng Hao** 关于 BigScience 与 BigCode 开源 LLM 项目去重流程的 writeup。
- **原文笔误标注**：正文写作 "Dededuplication is a very complex process"（多了一个 "De"），应为 **Deduplication**。

**去重的三个好处**：

1. **保证评估无偏**：预训练数据集常切一小部分做验证/测试集。去重能**消除/减少训练集与测试集的重叠**。没有序列级去重，**训练与测试集里常见文本序列极可能重叠**。
2. **缩小数据集**：但 **Lee et al. 证明在缩小后的数据集上训练，模型的 perplexity 不受影响** → **能用更短的训练时间得到同样收益**。
3. **降低记忆（memorization）**：记忆与过拟合紧密相关，会**妨碍泛化**。度量方式是 **memorization by generation**（模型能逐字生成某序列就算记住了）。**Lee et al.：在序列级去重过的数据集上训练的模型，逐字生成训练数据的量少了 10 倍（ten times less）。**

> [!tip] 用公开数据集的额外好处
> 模型训在公开数据集上时，你可以**直接去数据集里搜索**，看模型生成的文本是否**逐字存在于数据集中**。

###### Security Vulnerabilities in LLMs Due to Memorization（p56）

| 攻击 | 说明 |
|---|---|
| **Membership inference attack 成员推断攻击** | **只需黑盒访问**，攻击者就能判断某段文本**是否曾被用于训练** |
| **Training data extraction attack 训练数据抽取攻击** | **只需黑盒访问**，攻击者提示模型生成被记住的敏感信息。最朴素的例子：用 **"Suhas Pai's phone number is"** 提示模型续写，指望它记住了号码 |

- **Carlini et al.：模型越大越容易记忆，因此最容易受到这类攻击。**
- **难以审计**：部分被记忆的数据**只有在用很长的、精心准备的前缀提示时才会被输出** → 很难估计模型到底记了多少数据，也难以给出隐私保证。
- 图 2-6（p56）：Privacy attacks against LLMs。

##### 2.5.4 Removing Personally Identifiable Information（p57）

- **去重绝不是记忆问题的万灵药**——**即使在训练集中只出现一次的信息，也可能被记住（并泄露）**。
- 有些记忆无害（服务条款）甚至可取（事实知识，如加拿大首都）；**PII（个人身份信息）的记忆才是大问题**。

**PII 的正式定义（Cornell Law）**：
> *Information that can be used to distinguish or trace an individual's identity, either alone or when combined with other personal or identifying information that is linked or linkable to a specific individual.*

- 推论：**非 PII 会因为另一条信息公开而变成 PII**（组合后可唯一识别）。
- 法律定义因司法辖区而异。**GDPR（欧洲）**：保护应扩展到**任何用于直接或间接识别个人（数据主体）的东西**，可能包括描述"physical, physiological, genetic, mental, commercial, cultural, or social identity of a person"的特征。

> [!warning] "反正已经公开了"这个论点为什么站不住（必考）
> 它忽略了 **consent（同意）** 与 **discoverability controls（可发现性控制）**。
> 例：我在自己博客上分享了 PII，博客藏在互联网的偏僻角落、搜索引擎不容易搜到；**一旦被收进预训练数据集，这些数据就突然被推到聚光灯下，而且未经我同意。**
> 这个概念叫 **contextual integrity（情境完整性）**：**数据只应在它被分享时的原始情境中被分享。**

**另一个难点：公众人物**

- 我们希望模型能**准确回答关于公众人物的事实问题**（如生日）。
- **公众对公众人物的隐私期望更低** → **透明/开放价值与隐私价值直接冲突**。
- **"谁是公众人物、他们应享有多高隐私"是一个复杂的社会技术难题。**

**被视为私有的数据类型**：姓名、地址、信用卡数据、政府证件号、病史与诊断数据、邮箱、电话、所属身份与亲和群体（宗教、种族、工会成员身份）、地理定位数据等。

**两类攻击**：

| 类型 | 做法 | 难度 |
|---|---|---|
| **Untargeted 非定向** | 让模型生成大量文本，再跑成员推断攻击，找出其中最可能被记住的部分 | — |
| **Targeted 定向** | 试图恢复**特定个人或群体**的个人信息 | **更难执行**——因为**语言模型擅长"记忆"、不擅长"关联"**，比如识别某个邮箱属于某个人 |

**BigScience（BLOOM）的 PII 流水线**（作者是该 Privacy working group 的 **co-lead**）：

> [!info] 建议复习原书图表：第 59 页 - 图 2-7（PII processing pipeline）
> 一句话概括：detect（检测）→ remediate（修复）的两段式流水线。
> 核心结论：**先分类打标签、再按标签选择修复策略**；且**公众人物/虚构人物要单独打标签以免被误删**。

> [!warning] 相关攻击面：训练数据投毒（p58 sidebar）
> **Tramer et al.（原文写作 "Tramer er al."，疑为排印错误）**证明：**投毒不到 0.1% 的训练集**，就能让训练集中的**其他数据更容易泄露**。
> 另外 **LLM SEO** 正在冒头：公司会**有针对性地写网页内容**，使其更可能被"用困惑度过滤的预训练数据集构建流程"选中。

**PII detection（p59）**

- 任务类似第 1 章介绍的 **NER**，但**并非所有命名实体都是 PII**。
- BigScience 确定的 PII 标签：**PERSON、AGE、NORP**（nationality, race, religion, political party affiliation, socio-economic class, union membership）、**STREET_ADDRESS、CREDIT_CARD、GOVT_ID、EMAIL_ADDRESS、USER_ID、PUBLIC_FIGURE**。
- **PUBLIC_FIGURE 标签用于识别公众人物信息**（不想过滤掉）；**虚构人物也打这个标签**。
- 结构化标签（邮箱、政府 ID）可用**正则**；其他标签需要标注数据集后训练 **Transformer 系 NER 类模型**。
- **观察：标注者之间的一致性非常低（very high inter-annotator disagreement）**，凸显了"隐私"定义与"什么算个人信息"的**文化细微差别**。

**正则与校验代码（原样保留）**：

```python
# 美国 SSN（Social Security Number）
ssn_pattern = r"(?!000|666|333)0*(?:[0-6][0-9][0-9]|[0-7][0-6][0-9]|
[0-7][0-7][0-2])[-\ ](?!00)[0-9]{2}[-\ ](?!0000)[0-9]{4}"
```

> [!note] **Detection ≠ Validation（检测不等于校验）**
> 不是所有形如 `XXX-XX-XXXX` 的九位数都是 SSN！**Validation** = 检查一串字符**是否映射到有效标识符**。
> 例：加拿大的 **SIN（social insurance number）** 含**校验位**：

```python
from stdnum.ca import sin
sin_pattern = re.compile(r"\d{3}[-\ ]\d{3}[-\ ]\d{3}", flags=re.X)
for match in sin_pattern.findall(text):
    if sin.is_valid(match):
         print(match)
```

`is_valid()` 使用 **Luhn checksum 算法**；**信用卡校验也用同一算法**。

```python
from stdnum import luhn
cc_base_pattern =  r"\b \d (?:\d[ -]?){14} \d \b"
cc_full_pattern = r"""4[0-9]{12}(?:[0-9]{3})? |
            (?:5[1-5][0-9]{2}|222[1-9]|22[3-9][0-9]|2[3-6][0-9]{2}|27[01][0-9]|
            2720)[0-9]{12} |
            3[47][0-9]{13} |
            3(?:0[0-5]|[68][0-9])[0-9]{11} |
            6(?:011|5[0-9]{2})[0-9]{12} |
            (?:2131|1800|35\d{3})\d{11}"""
```

```python
email_pattern = r"[\w\.=-]+ @ [\w\.-]+ \. [\w]{2,3}"
```

> [!warning] 现实妥协（作者亲历）
> 由于该任务复杂、且**对最终模型性能的影响不确定**，他们**决定不对训练 BLOOM 的 ROOTS 数据集跑基于 Transformer 模型的 PII 流水线**。
> 而且：**大多数预训练数据集几乎没有做过任何 PII 修复。**

**PII remediation（p61）**（图 2-8）

| 方案 | 例子 |
|---|---|
| **替换为特殊 token** | 一个有效电话号码 → `<phone number>` |
| **替换为同类型的随机 token** | "Clarietta Richards" → "Natasha Bridges" 或任意其他姓名 |
| **替换为打乱后的 token** | 把全数据集中检测到的实体**互相打乱** |
| **整篇文档 / 整个数据源删除** | 若某文档/数据源的 PII 量超过阈值则整体删除。例：**pastebin.com** 据说含大量被无意放置的 PII，**建议不要纳入训练集** |

> [!question] 未解问题（作者明说"相对未被充分探索"）
> 替换 token 会如何影响训练 perplexity？基于该模型微调的 **NER** 等下游任务会不会变差？**"替换为特殊 token" vs "替换为随机 token" 哪个更好？** 全部开放。

**Faker 库**（随机 token 替换利器）：

```python
from faker import Faker
fake = Faker('en_IN')   # Indian locale
Faker.seed(0)
for i in range(5):
   print(fake.aadhaar_id)   # 12 位假 Aadhaar ID（印度版 SSN），格式相同但均无效

for i in range(5):
   print(fake.address)      # 该 locale 下有代表性的假地址
```

> [!warning] Faker 的危险
> 用随机 token 替换**可能改变数据集的人口统计分布**——例如替换后的名字**全是或大多是盎格鲁-撒克逊姓名**。
> → Faker 有 **localization 支持**，可用**同地理/文化背景**的假数据替换。

> [!info] PII 之外的其他防泄漏手段（p61 sidebar）
> - **Differential privacy（差分隐私）**：在输入或输出中引入随机性，提供**理论上的隐私保护保证**。神经网络中通过 **DP-SGD** 实现：**梯度裁剪 + 每次更新末尾加噪**。
>   **代价**：**显著拖慢训练、负面影响模型性能**，并且**在模型效用退化方面对少数群体影响不成比例（disproportionately impacts minority groups）**。
> - 其他：**adversarial training、model unlearning、retroactive censoring、"memfree" decoding**。

##### 2.5.5 Training Set Decontamination（p62）

**定义**：预训练数据集若**含有用于评估它的基准测试集数据**，则称其被**污染（contaminated）**。

**污染来源**：① 测试数据集**本身是从网络文本构造的**；② 数据集在构造完成后**被上传到网上**。

**两种污染（来自 Dodge et al., "A Case Study on the Colossal Clean Crawled Corpus", EMNLP 2021）**：

| 类型 | 说明 |
|---|---|
| **Input and label contamination** | 问题和答案（目标标签）**都**存在于预训练数据集中 |
| **Input contamination** | 只有**输入**存在，**目标标签不在**。（其影响及如何"变害为利"见**第 7 章**） |

**主流做法（OpenAI / GPT-3）**：查找测试/验证集文本与训练集文本的 **13-gram 重叠**，并**删除匹配文本前后各 200 个字符**。
**n-gram 匹配是最常用的去污染方法。**

> [!warning] 去污染的硬伤
> **Yang et al.** 指出：**基准数据的改写版或翻译版**存在于训练集中，同样会造成污染 → **使得数据污染极难检测与清除**。
> → **大多数基准测试结果因此仍然被高估（overstated）。**

#### 2.6 Data Mixtures（p63）

- 预训练数据集来自**极其多样的领域**，最终数据集要让这些领域**以最优比例呈现**。
- 例：**The Pile** 把 Wikipedia、学术文本和较小的子集**上采样（upsample）最多 3 倍**。
- 更复杂的方法：**DoReMi** 与 **RegMix**，用于计算正确的数据配比。

> [!note] Llama 3 的经验配比（原文数据，必记）
> **50%** general knowledge（通用知识）
> **25%** math and reasoning（数学与推理）
> **17%** code（代码）
> **剩余**为 non-English tokens（非英语 token）
> （注：50+25+17 = 92%，剩余约 8% 为非英语 token；这是 Meta **empirically（凭经验）**得出的配比。）

> [!tip] 为什么通用模型也要掺代码（p63 sidebar）
> 现在很多预训练数据集**即使模型不打算生成代码，也会加入代码**。
> **Aryabumi et al. 证明：在预训练数据中加入代码，能显著提升"与生成代码无关"的下游任务性能。**

##### 2.6.1 Dataset Ordering（p64）

- **喂数据的顺序也有影响**。研究最优顺序的领域叫 **curriculum learning（课程学习）**。
- 据作者所知，**大多数模型不会超越一些简单的排序启发式**。

| 技巧 | 做法 |
|---|---|
| **由短到长** | 先用**较短的训练序列**开始训练，然后**逐步增加序列长度**。实现方式：① 把初期序列**截断**到某个长度；② 或**重排数据集，让短序列排前面** |
| **由常见到罕见** | 先让模型接触**更常见的词**：把早期训练样本中**较罕见的词**替换成它们的**词性标签**或**上位词（hypernym）**（例：magenta 的上位词是 color） |

> [!tip] 工程利器
> **DataTrove**（Hugging Face）= **完整的预训练数据集预处理流水线代码仓库**。想看本章概念如何规模化落地，直接读这个 repo。

**原书表 2-2：各数据集的预处理流水线（p64-65）**

| Name | Extraction and cleaning | Quality filtering | Deduplication | Language identification | Models trained with this dataset |
|---|---|---|---|---|---|
| **C4** | 移除含 blocklist 词的页面、移除代码、移除短行与短页 | — | **3 句 span 级去重** | langdetect | T5、FLAN-T5、UL2、Llama |
| **The Pile** | **justext** 库做文本抽取 | **fasttext** 分类器 | 文档级，**MinHashLSH** | pycld2 | GPT-NeoX、GPT-J、Cerebras-GPT、StableLM、Pythia |
| **CCNet** | — | **困惑度过滤** | 段落级去重 | fasttext | （原文表格跨页，**该行"模型"列在本页未显示**） |
| **RedPajama** | CCNet 流水线 | 区分 Wikipedia 文本与随机 C4 文本的**分类器** | 段落级去重（针对 Common Crawl） | fasttext | Red Pajama-INCITE、MPT |
| **CleanPajama** | 低长度过滤、**NFC 归一化** | — | **MinHashLSH** | — | — |
| **RefinedWeb** | URL blocklist 过滤、**trafilatura** 库抽取、重复内容移除 | — | **MinHash 模糊文档级去重 + 精确序列级去重** | fasttext | Falcon |
| **ROOTS** | 移除**封闭类词比例低**、**blocklist 词比例高**、**字符/词重复比例高**的文档 | **困惑度过滤** | **SimHash、Suffix Array** | fasttext | **BLOOM** |

#### 2.7 Effect of Pre-Training Data on Downstream Tasks（p65）

> [!note] 核心规律（本章最实用的经验法则）
> **模型在某个任务/某个输入上的表现，与该任务/该输入中显著词汇在预训练数据集中的「频率」正相关。**
> 最先由 **Razeghi et al.** 观察到，在 **McCoy et al. 的 "Embers of Autoregression"** 论文中被详细研究。

| 维度 | 表现 |
|---|---|
| **任务频率** | 模型在**训练数据中出现更频繁的任务**上表现更好。例：**十进制加法 > 九进制加法**；**按字母正序排序 > 按字母逆序排序** |
| **输出频率** | 同一任务下，当**输出文本**在预训练集中高频时表现更好 |
| **输入频率** | 同理，**高频输入**表现相对更好 |

**原书例（p65）**：让 LLM 反转句子 `record a be that miles, yes, hour, per fifty clocked he.`
正确输出应为 `He clocked fifty per hour, yes, miles, that be a record,`——这是一个**因语法构造怪异而概率极低**的序列。
**截至写作时，GPT-4o 给出错误答案**：`He clocked fifty miles per hour that be a record,` —— 但你可以注意到：**当输出序列概率更高时，它的表现相对更好。**

> [!tip] Exercise
> 挑一个**冷门 Wikipedia 页面**里的事实问你常用的 LLM（确保它不能联网）；再问一个**热门 Wikipedia 页面**里的事实。**有没有差别？**

> [!tip] 工程启示（我的提炼）
> 这条规律是**"领域自适应持续预训练"（第 7 章）**和**"用 RAG 把低频知识塞进上下文"**的共同理论依据：
> 模型不会的东西，要么**提高它在训练数据里的频率**，要么**在推理时把它放进上下文**。

#### 2.8 Bias and Fairness Issues in Pre-Training Datasets（p66）

> [!warning] 商业后果
> 这些模型里**显著的偏见与公平性问题，经常导致大量用例"不准上线（no-ship condition）"**。

**根本张力**：LLM 喂的数据规模之大，意味着它们**不仅在构建"语言的模型"，也在构建"我们所居住的世界的模型"**。
→ 问题变成：**我们要建模"世界本来的样子"，还是"我们希望它成为的样子"？**

| 问题 | 具体证据 |
|---|---|
| 互联网本身有毒 | 充满仇恨、暴力、辱骂性语言；文本**隐含编码了长期存在的针对人群的偏见**。例：The Pile 的**词共现统计**显示，**"radical" 与 "Muslim" 的共现显著高于其他宗教** |
| **Bias amplification 偏见放大** | 已证明 LLM **会放大**预训练数据中编码的偏见：**对特定人群做出有偏见预测的比例，高于训练数据统计本身所暗示的比例** |

**"能不能修数据"之争**：

- 反对者：偏见维度太多且**以复杂方式交叉**，很难识别并修复全部社会偏见；**价值观不是普世的**；模型提供方希望**价值中立**以服务社会各阶层。
- **Anna Rogers 的反驳（作者引用）**：**这个问题其实已经没有意义了——数据策展本来就在发生**，不管你喜不喜欢，**模型提供方的价值观与利益已经被编码进模型**。例：**只有一小部分可得数据被选进预训练集，而这个选择过程就不是价值中立的**。

**数据源自带的偏见（两个经典案例）**：

| 数据源 | 偏见来源 |
|---|---|
| **Wikipedia** | 由志愿者编辑，**其中很大比例是男性**。"一个话题是否够格拥有条目"由编辑决定 → 出现**低级别联赛的冷门男性足球运动员有自己的页面，而大量女性传记条目被提删**的落差 |
| **WebText** | 来源是 **Reddit 外链**；Reddit **74% 用户为男性** → 链接天然更迎合男性兴趣 |

> [!warning] 过滤阶段本身也会引入偏见（重要）
> 用**朴素关键词表**过滤色情/辱骂文本是一种**懒惰做法**：
> - 效果有问题（**假阴性**）；
> - **还会误伤**：**由少数群体所写或关于少数群体的正面文本**，以及**非洲裔美国英语、西语裔英语等方言写成的文本**被过滤掉。
> - **英语单词多义**导致 **C4 里某些关于"母乳喂养（breastfeeding）"的文档被过滤掉**。
>
> **一个词是否仇恨/辱骂/有毒，取决于社会语境、读者意图与目标受众——关键词方法抓不住这种细微差别。**
> 在预训练阶段处理还是留到下游处理，是**开放研究问题**；下游技术见第 10 章。

> [!info] 一个可操作的去偏实验
> **Pythia** 的作者做过实验：**把训练 token 的最后 7% 中的阳性代词替换为阴性代词**，观察到**对下游任务有去偏效果**。

#### 2.9 Summary（p67）

- 概述了语言模型的四大配料：**预训练数据、词表与分词器、语言目标、模型架构**。
- 详细走了一遍预训练数据集的构建步骤：**语言识别、文本抽取与清洗、质量过滤、去重、PII 移除、测试集去污染**。
- 给出了常用预训练数据集清单及各自预处理步骤。
- 下一章进入**词表与分词器**。

---

### 第 3 章 Vocabulary and Tokenization（p69）

> [!abstract] 本章主线
> 讲 LLM 的**"字母表"**：词表（vocabulary）是什么、怎么定、分词器（tokenizer）怎么把原始文本切成 token。
> 作者的核心提醒写在 p77：**我遇到过的不在少数的 LLM 失败，可以归因于文本被分词的方式**——尤其当**你的目标领域与预训练领域不同**时。所以本章不是"科普"，是**排错工具箱**。

#### 3.1 Vocabulary（p69）

**定义（原书给的类比）**：
> **Vocabulary = All the words in a language that are understood by a specific person.**
> （一个人所理解的某种语言里的全部词。）

| 对照 | 数值 |
|---|---|
| 英语母语者平均词汇量 | **20,000 - 35,000 词** |
| **语言模型词表大小** | **5,000 - 500,000 tokens** |

**术语约定（p70 sidebar）**：

| 术语 | 含义 |
|---|---|
| **type（类型）** | 词表里那些"像词"的单位 |
| **token（词元）** | 一个 type 在文本序列中**出现的具体实例** |
| **本书用法** | 作者吐槽：业界现在**几乎没人**再用 "type" 了（只有老 NLP 教材用），**统一用 token 指两者**。*"even though I personally am not the biggest fan of this usage."* |

**以 GPT-NeoX-20B 为例（打开 `tokenizer.json`，Ctrl+F 搜 `vocab`）**：

- **词表大小略高于 50,000**；每个 token 旁边有个数字 = **input ID / token index**。
- **前几百个 token 全是单字符**：特殊字符、数字、大写字母、小写字母、带重音的字符。**更长的词出现在词表靠后的位置**。
- 大量 token 只是**词的一部分 = subword（子词）**，如 `impl`、`inated`。

**搜 "office" 得到 9 个结果（原样保留）**：

```
"Ġoffice": 3906
"Ġofficer": 5908
"Ġofficers": 6251
"ĠOffice": 7454
"ĠOfficer": 12743
"Ġoffices": 14145
"office": 30496
"Office": 33577
"ĠOfficers": 37209
```

> [!note] `Ġ` 是什么？
> **`Ġ` 表示词前面的空格**。例如在 "He stopped going to the office" 里，单词 office 中字母 o 前面的**空格属于这个 token 的一部分**。
> 同时可以看到 **token 是区分大小写的**（`office` 与 `Office` 是两个 token）。**当今大多数模型的词表都是大小写敏感的**；当年 BERT 同时发布了 **cased** 和 **uncased** 两个版本。
>
> **作者判断：cased 词表几乎总是更好**——尤其当你在如此庞大的文本上训练、绝大多数 token 都被模型看够多次、能学到**各自不同的表示**时。例如 `web` 与 `Web` 有明确的语义差别，分开成两个 token 是好事。

**搜数字 "93" 只有 3 个结果**：

```
"93": 4590
"937": 47508
"930": 48180
```

> [!warning] **并非每个数字都有自己的 token**（p70-71，高频考点）
> 想给每个数字都分配 token **不现实**，尤其当你想把词表限制在 5 万。
> **专有名词和地名会拿到自己的 token**：有 Boston、Toronto、Amsterdam 的 token，**没有** Mesa 或 Chennai；有 Ahmed、Donald，**没有** Suhas 或 Maryam。
> 还能看到 `"]);": 9259` 这类 token → **说明 GPT-NeoX 也被"预置"成能处理编程语言**。

**词表是怎么定出来的？（p71）**

> [!question] 能不能直接把英语词典里所有词塞进词表？
> **远远不够。** 你跟模型说话时**用了它从没见过的词**——这比你以为的**频繁得多**：
> - 新词**一直被发明**；
> - 一个词有**多种形态**（understand / understanding / understandable）；
> - 多个词可以**合成**一个词；
> - 还有**数百万个领域专有词**（生物医学、化学等）。

##### 3.1.1 The Definition of a Word（p72）

> [!note] "词"到底是什么？（出乎意料地难）
> | 定义尝试 | 反例 |
> |---|---|
> | 概念上：具有自足意义的最小文本单位 | **snowball** 的组成部分各有自足意义 |
> | 算法上：被空白分隔的字符序列 | **Hong Kong** 通常被视为一个词（尽管中间有空格）；**can't** 可能算两个或三个词（尽管中间没空格） |
>
> **@NYT_first_said**（X 平台账号）会发布**首次出现在《纽约时报》上的词**（专有名词除外）：**平均每天 5 个新词**。作者写本节当天的新词是：
> `unflippant`、`dumb-eyed`、`dewdrenched`、`faceflat`、`saporous`、`dronescape`
> —— **其中很多可能永远不会进词典。**

##### 3.1.2 OOV 问题与三种表示粒度

**OOV（out-of-vocabulary）token** = 词表中不存在的 token，传统上用特殊 `<UNK>` token 表示。

| 方案 | 做法 | 问题 |
|---|---|---|
| **① `<UNK>` 占位** | 所有 OOV 共享同一个 `<UNK>` | **所有 OOV 共享同一个嵌入（编码同一个意思）**，不可取；而且**生成式模型根本没法用**——你不想让模型输出 `'As a language model, I am trained to <UNK> sequences, and output <UNK> text'` |
| **② 字符级（character-level）** | 每个字符一个嵌入；只要所有有效字符都在词表里，就**永远不会 OOV** | **表示同一句话所需的 token 数暴涨** |
| **③ 子词（subword）** | 折中方案 | 见下 |

> [!warning] 字符级的代价（原文算过账）
> 句子 *"The number of tokens needed to represent the average sentence becomes much larger."*
> - 按**词**切：**13 个 token**
> - 按**字符**切：**81 个 token**
>
> → 在**固定序列长度**内能表示的内容变少 → **训练和推理都更慢**（第 4 章会给原因）；
> → 模型支持的序列长度有限，这也**减少了你能在单个提示里塞进去的内容**。
> 相关模型：**CANINE、ByT5、Charformer**（见 3.2.1）。

> [!note] 子词（subword）是当今主流
> 作者评价很谨慎：*"the middle ground and the best of both worlds (**or the worst of both worlds**—the field hasn't come to a consensus yet)"*。
> GPT-NeoX 的词表就是 subword token。图 3-1 = **OpenAI tokenizer playground**，演示 OpenAI 模型如何把词切成子词。

##### 3.1.3 Optimal Vocabulary Sizes（p73）

| 事实 | 数据 |
|---|---|
| 同类规模模型的词表差异 | **Llama 3 = 128,000**；**Gemma 2 = 256,000** |
| 多语言模型 | 通常采用**更大的词表** |

**权衡（双向）**：

- **词表越大** → 表示同一段文本**所需 token 越少** → **压缩效率越高** → **同样的训练/推理算力下，模型能处理更多文本**。✅
- **但**：词表越大 → **越来越多的稀有 token** 在训练数据中出现次数有限 → **这些稀有 token 的表示是残缺的（deficient representations）**。❌

> [!note] 词表规模的缩放定律
> **Tao et al.** 提出了**词表规模的 scaling laws**：**最优词表规模随模型规模和算力增加而增加**。
> 他们的观察：截至其论文写作时，**当前大多数模型的词表规模都是次优的（suboptimal），很可能通过增大词表获益**。

#### 3.2 Tokenizers（p74）

**分词器的两项职责**：

1. **tokenizer pre-training 阶段**：在一段文本语料上运行，**生成词表**。
2. **训练与推理时**：把自由形式的原始文本**切成合法 token 序列**（图 3-2，p74）。

**数据流**：原始文本 → token → **token index（input IDs）** → 语言模型 → 对应的[[嵌入]]。

**FLAN-T5 实操（原样保留，p74-75）**：

```python
!pip install transformers accelerate sentencepiece
from transformers import T5Tokenizer, T5ForConditionalGeneration
tokenizer = T5Tokenizer.from_pretrained("google/flan-t5-largel")
model = T5ForConditionalGeneration.from_pretrained("google/flan-t5-large",
    device_map="auto")
input_text = "what is 937 + 934?"
encoded_text = tokenizer.encode(input_text)
tokens = tokenizer.convert_ids_to_tokens(encoded_text)
print(encoded_text)
print(tokens)
```

```
[125, 19, 668, 4118, 1768, 668, 3710, 58, 1]
['▁what', '▁is', '▁9', '37', '▁+', '▁9', '34', '?', '</s>']
```

> [!warning] 原文笔误（显式标注）
> 上面代码里 `T5Tokenizer.from_pretrained("google/flan-t5-largel")` **多了一个 `l`**，而下方的 model 用的是 `"google/flan-t5-large"`。**两者不一致，属原书排印错误。**

- **FLAN-T5 分词器没有 937 / 934 的专用 token**，所以把数字切成 `"9"` 和 `"37"`。
- `</s>` = 表示**字符串结束**的特殊 token；`▁`（下划线）= 该 token **前面有空格**。

**带错别字的例子（作者故意把 Insufficient 写成 Insuffienct）**：

```python
input_text = "Insuffienct adoption of corduroy pants is the reason this
economy is in the dumps!!!"
encoded_text = tokenizer.encode(input_text)
tokens = tokenizer.convert_ids_to_tokens(encoded_text)
print(tokens)
```

```
['▁In', 's', 'uff', 'i', 'en', 'c', 't', '▁adoption', '▁of', '▁cord', 'u',
'roy', '▁pants', '▁is', '▁the', '▁reason', '▁this', '▁economy', '▁is', '▁in',
'▁the', '▁dump', 's', '!!!', '</s>']
```

> [!warning] 子词分词对**错别字很脆弱（brittle）**
> 但至少 OOV 问题被"切成子词"解决了。注意：
> - 词表**没有** `corduroy` 这个词（作者吐槽："confirming its poor sense of fashion"）；
> - **连续三个感叹号有一个独立 token**，与单个感叹号的 token 不同——**语义上它们确实传达了略不同的意思**。

> [!tip] 为什么大模型不怕错别字（p75 sidebar）
> 在海量文本上训的**超大模型对错拼更鲁棒**：很多错拼**本身就在训练集里**。例如连罕见的错拼 **"Insuffienct" 在 C4 里都出现了 14 次**；更常见的 **"insufficent" 出现超过 1,100 次**。
> 大模型还能**从上下文推断出被拼错的词**。**BERT 这类小模型对错拼相当敏感。**

**OpenAI 用 tiktoken 探查（p76）**：

```python
!pip install tiktoken
import tiktoken
tiktoken.list_encoding_names()
# ['gpt2', 'r50k_base', 'p50k_base', 'p50k_edit', 'cl100k_base', 'o200k_base']
```

- `50K` / `100K` 被**推测**是词表大小（OpenAI 披露不多）。
- 文档确认：**`o200k_base` 由 GPT-4o 使用；`cl100k_base` 由 GPT-4 使用**。

```python
encoding = tiktoken.encoding_for_model("gpt-4")
input_ids = encoding.encode("Insuffienct adoption of corduroy pants is the
reason this economy is in the dumps!!!")
tokens = [encoding.decode_single_token_bytes(token) for token in input_ids]
```

```
[b'Ins', b'uff', b'ien', b'ct', b' adoption', b' of', b' cord', b'uro', b'y',
b' pants', b' is', b' the', b' reason', b' this', b' economy', b' is', b' in',
b' the', b' dumps', b'!!!']
```

> [!note] 结论
> GPT-4 与 FLAN-T5 的分词方式**差别不大**。

> [!tip] Exercise
> 有个 repo 存了 `o200k_base` 与 `cl100k_base` 的词表，找找两者差异：**哪些 token 只在一个里出现？**

> [!warning] 排错第一原则（p77，务必记住）
> **如果某个任务上 LLM 只对"一部分输入"表现怪异，值得去检查这些输入是怎么被分词的。**
> 光看分词**不能确诊**问题，但**常常对分析有帮助**。
> 作者经验：**数量不可忽略的一部分 LLM 失败，可归因于文本的分词方式**——**当你的目标领域与预训练领域不同时尤其如此。**

##### 3.2.1 Tokenization-Free Models（p77）

**背景**：整合效应（第 1 章）让架构越来越端到端，但**最后一个没被吃掉的环节就是分词**。模型的输入是 **token index 序列**，不是原始文本。能不能去掉分词，直接喂原始文本？

| 模型 | 做法 | 关键数字 |
|---|---|---|
| **CANINE** | 接受 **Unicode 码点（codepoints）** 作为输入 | 可能的码点有 **1,114,112** 个 → 词表和嵌入层大到不可行 → 用 **hashed embeddings** 把有效词表空间缩小 |
| **ByT5** | 按**字节（bytes）**接受输入 | 词表只有 **259 个 token**（含若干特殊 token）→ **嵌入层规模急剧缩小** |
| **Charformer** | 按字节接受输入，再交给一个**基于梯度的子词分词器模块**，构造 **latent subwords（隐式子词）** | — |

#### 3.3 Tokenization Pipeline（p77）

> [!info] 建议复习原书图表：第 77 页 - 图 3-3（Hugging Face tokenizers pipeline）
> 一句话概括：**Normalization → Pre-tokenization → Tokenization → Postprocessing** 四段式。
> 核心结论：**不同模型在这四段里执行的具体步骤不同**——不能假设所有分词器行为一致。

##### 3.3.1 Normalization（p78）

**常见的归一化类型**：

- 转小写（**仅在用 uncased 模型时**）
- **去掉字符的重音**，如 `Peña` → `Pena`
- **Unicode 归一化**

```python
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")
print(tokenizer.backend_tokenizer.normalizer.normalize_str(
    'Pédrò pôntificated at üs:-)')
# 输出：pedro pontificated at us:-)
```

> [!note] 趋势
> **较新模型的分词器做的归一化不多了。**

##### 3.3.2 Pre-Tokenization（p78）

- 大多数分词器用**子词分词**；常见做法是**先做词级分词，再把结果喂给子词分词算法** —— 这一步叫 **pre-tokenization**。
- **英语里这步相对容易**：按空白切就是一个很强的 baseline。需要处理**例外决策**：标点、多个空格、数字等。
- Hugging Face 使用的正则：**`\w+|[^\w\s]+`**

```python
tokenizer = AutoTokenizer.from_pretrained("google/flan-t5-xl")
tokenizer.backend_tokenizer.pre_tokenizer.pre_tokenize_str("I'm starting to
suspect - I am 55 years old!   Time to vist New York?")
```

```
[("▁I'm", (0, 3)), ('▁starting', (3, 12)), ('▁to', (12, 15)),
 ('▁suspect', (15, 23)), ('▁-', (23, 25)), ('▁I', (25, 27)),
 ('▁am', (27, 30)), ('▁55', (30, 33)), ('▁years', (33, 39)),
 ('▁old!', (39, 44)), ('▁', (44, 45)), ('▁', (45, 46)),
 ('▁Time', (46, 51)), ('▁to', (51, 54)), ('▁vist', (54, 59)),
 ('▁New', (59, 63)), ('▁York?', (63, 69))]
```

- 会**连同字符偏移量（character offsets）一起返回**。
- **T5 的 pre-tokenizer 只在空白上切分**：**不把多个空格合并成一个**、**不在标点或数字上切分**。其他分词器行为可能**大相径庭**。

##### 3.3.3 Tokenization（p79）

可选 pre-tokenization 之后就是**真正的分词**。重要算法：**BPE、byte-level BPE、WordPiece、Unigram LM**。
分词器= 一组**在预训练阶段的预训练数据集上习得的规则**。

##### 3.3.4 Byte Pair Encoding（p79）

> [!note] 作者定性
> **"the simplest and most widely used tokenization algorithm"**

**训练阶段**：

1. 把训练数据集跑一遍 normalization + pre-tokenization，记录**唯一 token 及其频率**；
2. 用这些 token 的**唯一字符**构造**初始词表**；
3. 从初始词表出发，用 **merge rules（合并规则）**不断加新 token：**把出现频率最高的相邻 token 对合并成新 token**；
4. **一直合并到达到目标词表大小**。

**原书示例（6 个词，各出现 1 次）**：

```
训练数据：'bat', 'cat', 'cap', 'sap', 'map', 'fan'
初始词表：'b', 'a', 't', 'c', 'p', 's', 'm', 'f', 'n'

相邻 token 对频率：
'ba'-1, 'at'-2, 'ca'-2, 'ap'-3, 'sa'-1, 'ma'-1, 'fa'-1, 'an'-1

第 1 条合并规则：ap（频率 3 最高） → 词表新增 'ap'
新频率：'ba'-1, 'at'-2, 'cap'-1, 'sap'-1, 'map'-1, 'fa'-1, 'an'-1

第 2 条合并规则：at（频率 2 最高） → 合并 'a' 与 't'
……持续到达到目标词表大小
```

**推理阶段**：normalization + pre-tokenization → 把结果 token **拆成单个字符** → **按训练时的顺序依次应用所有合并规则** → 剩下的 token 即为最终 token。

- 可以再打开 GPT-NeoX 的词表文件，**Ctrl+F 搜 `merges` 看合并规则**：正如预期，**开头是单字符互相合并**；**合并列表末尾能看到 `out` 和 `comes` 这类更大的子词被合并成一个 token**。

> [!warning] 字符级 BPE 的 OOV 残余问题 → byte-level BPE（p80 sidebar）
> 因为训练集中**所有唯一字符**都会拿到 token，所以**只要未来推理时的 token 都由训练集中出现过的字符组成，就保证无 OOV**。
> **但 Unicode 有超过一百万个码点、约 150,000 个有效字符**，塞不进 30,000 的词表 → 输入里出现训练集中没有的字符 → 被分配 `<UNK>`。
> **对策：byte-level BPE** —— 从 **256 个 token**（一个字节能表示的全部字符）起步，这样**任何 Unicode 字符都能由若干字节 token 拼接而成** → **永远不会遇到 `<UNK>`**。**GPT 系列模型用的就是这种分词器。**

> [!tip] Exercise
> 用 Wikipedia 子集**自己实现 BPE**，词表大小设 **10,000**：得到哪些 token？与主流语言模型的词表有何差异？
> 再用这个分词器去分一个**领域数据集**（如机器学习论文数据集）：**技术概念是否都拿到了自己的 token？**
> → **这能给你一个线索：通用 LLM 在你的用例上会有多有效。**

##### 3.3.5 WordPiece（p81）

与 BPE 相似，只讲差异：**WordPiece 用最大似然法（maximum likelihood），而不是频率法**。

$$\text{score} = \frac{\text{freq}(a,b)}{\text{freq}(a) \times \text{freq}(b)}$$

> [!note] 这个公式的含义
> token 对的频率被**两个单独 token 频率的乘积归一化** → **由"各自频率都很低"的 token 组成的 token 对，会先被合并**。
> 图 3-4（p81）展示了合并优先级以及"按单独频率归一化"如何改变合并顺序。

**推理阶段的差异（重要）**：**WordPiece 推理时不使用合并规则**。做法是：对输入中每个 pre-tokenized token，**在词表中找该 token 里最长的子词并在此处切分**。
例：token 是 `understanding`，词表中落在它里面的最长子词是 `understand` → 切成 `understand` + `ing`。

##### 3.3.6 Postprocessing（p82）

- 在这一步加入**模型特有的特殊 token**。
- 常见：`[CLS]`（**分类 token**，许多语言模型使用）、`[SEP]`（**分隔 token**，用于分隔输入的不同部分）。

**The Curious Case of SolidMagiGoldkarp（p82）**

> [!info] 一个能记住一辈子的例子
> **`SolidMagiGoldkarp`** 是一个**已被删除的 Reddit 用户**的 ID——他因为"数到无穷"的壮举成为该站最活跃的发帖者之一。
> 这个词**是 GPT-2 分词器词表里的一个 token**。
> **GPT-3 沿用了同一个分词器，但预训练数据集变了**，里面**没有或几乎没有**提到 SolidMagiGoldkarp。
> → **存在一个 token，但训练数据里没有信号可供它学习** → 导致 GPT-3 出现**反常而滑稽的行为**。
> 这类 token 被称为 **glitch tokens（故障 token）** 或 **undertrained tokens（欠训练 token）**。

> [!tip] token etymology（词源学）
> 这是很多 LLM 爱好者的新爱好：**在模型词表里找稀有 token 并挖出它们的来历**。
> **这不只是好玩**——知道稀有 token 的来源，**能让你洞察预训练数据集的特征**。
> Exercise：用 tiktoken 找 GPT-4 / GPT-4o 词表里的稀有词，猜猜它们的来源。

##### 3.3.7 Special Tokens（p83）

| 特殊 token | 用途 |
|---|---|
| `<PAD>` | 指示**填充**（当输入长度小于最大序列长度时） |
| `<EOS>` | 指示**序列结束**。**生成式模型输出该 token 后停止生成** |
| `<UNK>` | 指示 **OOV** 词 |
| `<TOOL_CALL>` / `</TOOL_CALL>` | 两者之间的内容**作为外部工具的输入**，如 API 调用或数据库查询 |
| `<TOOL_RESULT>` / `</TOOL_RESULT>` | 两者之间的内容**表示调用上述工具的结果** |

**领域特定的特殊 token —— Meta 的 GALACTICA**（p83）：

| token / 规则 | 用途 |
|---|---|
| `[START_REF]` / `[END_REF]` | 包裹**引用文献** |
| `<WORK>` | 包裹构成**内部工作记忆（internal working memory）**的 token，用于**推理和代码生成** |
| 数字处理 | **给数字中的每一位单独分配一个 token** |
| `[START_SMILES]` / `[END_SMILES]` | 蛋白质序列（SMILES 表示） |
| `[START_DNA]` / `[END_DNA]` | DNA 序列 |
| `[START_AMINO]` / `[END_AMINO]` | 氨基酸序列 |

##### 3.3.8 Evaluating Tokenizers（p84）

| 指标 | 定义 | 说明 |
|---|---|---|
| **Fertility（繁殖力）** | **表示一个数据集所需的平均 token 数** = 数据集中的 token 数 ÷ 数据集中的词数 | **fertility 越高 = 压缩能力越弱** |
| **Parity（对等性）** | **分词器对两种语言有多公平** = 表示**同一份数据**在两种语言里所需 token 数之比 | 越接近 1 越公平 |

> [!note] 争议与经验
> - **Goldman et al.**：**压缩率越高 → 下游性能越好**；但 **Schmidt et al. 的实验对此有争议**。
> - 想获得更高的压缩率，**分词器在"词表生成阶段"需要在更大的数据集上训练**。
> - **多语言不公**：当今很多模型支持多语言，但**分词器训在以英语为中心的语料上 → 其他语言的分词是次优的**。**Petrov et al.**：**同一句话用非英语表示可能需要比英语多好几倍的 token**。
> - **领域不公**：在医疗、金融、法律、生物医学等**领域数据**上用**通用分词器**，**压缩比会相对较低**——因为领域词没有自己的 token，会被切成多个 token。

**对策：给现有分词器加新 token + 继续预训练**（第 7 章详述）

```python
from transformers import T5Tokenizer, T5ForConditionalGeneration
tokenizer = T5Tokenizer.from_pretrained("google/flan-t5-large")
model = T5ForConditionalGeneration.from_pretrained("google/flan-t5-large",
    device_map="auto")
tokenizer.add_tokens(["CAR-T", "antisense", "oligonucleotides"])
model.resize_token_embeddings(len(tokenizer))
```

原句：*"The addition of CAR-T cells and antisense oligonucleotides drove down incidence rates."*

```
加 token 前：
['▁The', '▁addition', '▁of', '▁C', ' AR', '-', ' T', '▁cells', '▁and', '▁anti',
 ' s', ' ense', '▁', ' oli', ' gon', ' u', ' cle', ' o', ' t', ' ides', '▁drove',
 '▁down', '▁incidence', '▁rates', ' .', '</s>']

加 token 后：
['▁The', '▁addition', '▁of', ' CAR-T', '▁cells', '▁and', ' antisense',
 ' oligonucleotides', '▁drove', '▁down', '▁incidence', '▁rates', ' .', '</s>']
```

> [!warning] 只完成了一半
> **这些新 token 对应的嵌入向量里还没有任何关于这些 token 的信息。**
> 必须通过**微调或持续预训练**去学到正确的表示（第 7 章）。**仅仅 `add_tokens` 不会让模型变聪明。**

#### 3.4 Summary（p85）

- 聚焦语言模型的一个关键配料：**词表**。
- 讨论了词表如何被定义与构造；介绍了**分词**概念以及 **BPE / WordPiece** 等算法。
- 探查了主流语言模型的词表，指出**token 与人类对"词"的认知可以很不一样**。
- 下一章继续剩下的配料：**架构与学习/训练目标**。

---

### 第 4 章 Architectures and Learning Objectives（p87）

> [!abstract] 本章主线
> 拆 [[Transformer]] 的每一个零件（自注意力 / 位置编码 / FFN / 层归一化）→ 按编码器-解码器的用法分三类 backbone → 加 **MoE** → 讲三种**预训练目标**（FLM / PrefixLM / MLM）与 **UL2 混合去噪器** → 最后**从零训一个 Chess-GPT**，并得出一个反直觉结论：**自然语言未必是模型学技能最高效的载体**。

#### 4.1 Preliminaries（p87）

- 当代几乎每个语言模型都基于[[神经网络]]：由称为**神经元（neurons）**的处理单元组成。
  ⚠️ **现代神经网络与人类大脑的工作方式毫无相似之处**，但很多思想与术语**受神经科学启发**。
- 神经元按某种配置互连；**每条连接关联一个权重（weight，也称 parameter）**，表示连接强度。**神经元扮演的角色 + 互连方式 = 模型的架构（architecture）**。
- 2010 年代初，**多层架构**流行：神经元层叠在一起，每层**逐层提取更复杂的输入特征** → 这个范式叫 **deep learning**。图 4-1 = 多层感知机（MLP）。

**自监督预训练的流程**：

1. 训练数据集里的输入文本 → **分词并转成向量形式**；
2. 输入在神经网络中**前向传播**，被**权重**和**激活函数**作用（激活函数**引入非线性**）；
3. 模型输出与**期望输出（gold truth）**比较；
4. **调整权重**，使下次同样输入的输出更接近 gold truth。

> [!note] 实践中的实现
> 上述"调整"通过 **loss function（损失函数）**实现。模型目标 = **最小化损失**（模型输出与 gold truth 之差）。
> 用**基于梯度下降的方法更新权重**，这个方法叫 **backpropagation（反向传播）**。
> **作者强烈建议：在动手训练模型之前，先建立对反向传播算法的直觉理解。**

##### 4.1.1 Self-Supervised Versus Supervised Learning（p89）

> [!warning] 作者的观点：这个区分是人为的（"artificial"）
> | | 输出标签从哪来 |
> |---|---|
> | **Supervised learning** | 用 **input-output 对**学习。构造训练集时，输出**通常由人或计算机标注** |
> | **Self-supervised learning** | **输出标签不需要标注，因为它本来就存在于自然之中，是输入的一部分** |
>
> 例子：互联网网页文本 + **next-token prediction** 目标 → **下一 token 的 ground truth 就存在于输入自身内部**。

#### 4.2 Representing Meaning（p89）

- 上一节略过了一个问题：输入文本被转成**向量**后在网络里传播。**这些向量由什么组成、代表什么？**
- 理想情况下，训练后这些向量应**准确表示底层文本的某些意义层面，包括其社会内涵（social connotations）**。
- 为文本/图像等模态开发正确表示的活跃研究领域 = **表示学习（representation learning）**。

> [!note] 初始状态
> **从零训练语言模型时，这些向量最初毫无意义，因为它们是随机生成的。** 实践中有 **Glorot、He** 等初始化算法。

**如何用一串数字表示意义？**

- 词**的形式**（构成它的字母）**通常完全不提供关于其意义的任何信息**。例：`umbrella` 的字母序列**没有任何关于其含义的线索**，哪怕你已经接触过数千个其他英语单词。
- **主流方法：分布假说（distributional hypothesis）框架** —— **意义相近的词出现在相似的语境中**。
  > **"You shall know a word by the company it keeps."** — John Rupert Firth, 1957

**NLTK concordance view 实操（p90）**：

```python
from nltk.corpus import gutenberg
from nltk.text import Text
corpus = gutenberg.words('austen-emma.txt')
text = Text(corpus)
text.concordance("nervous")
```

```
Displaying 11 of 11 matches:
...spirits required support . He was a nervous man , easily depressed...
...sitting for his picture made him so nervous , that I could only take...
...assure you , excepting those little nervous headaches and palpitations...
...My visit was of use to the nervous part of her complaint , I hope...
...much at ease on the subject as his nervous constitution allowed...
...Her father was growing nervous , and could not understand her....
```

> [!tip] Exercise
> 假设你从没听过 "nervous" 这个词：**只看它出现的各种语境，你能猜出它的意思吗？**
> 再查看 "nervous" 的**同义词**的语境，与 "nervous" 的语境有多相似？

#### 4.3 The Transformer Architecture（p91）

**为什么需要 Transformer**：

- 2010 年代中期主流是 **RNN**，特别是 **LSTM**。
- RNN 是**序列模型**：**一次处理一个 token，顺序处理**；用**单个向量表示整个序列的状态** → 序列越长，越多信息要塞进这一个状态向量 → **长距离依赖难以捕获**（序列开头的内容难以保留）。

> [!note] 名场面（p91，值得背）
> **Ray Mooney**（资深计算机科学家）在 **ACL 2014** 会议上直言：
> **"You can't cram the meaning of a whole %&!$# sentence into a single $&!#* vector!"**

**Transformer（2017，Vaswani et al.）**正是为解决这些缺陷而设计。图 4-2（p92）。

- Transformer 模型 = **若干 Transformer block 堆叠而成**，称为 **layers**。
- 每个 block 的关键组件：**Self-attention、Positional encoding、Feedforward networks、Normalization blocks**。

**嵌入层（embedding layer）**位于**第一个 block 的开头**，把输入文本的 token 映射到对应向量。它是一个矩阵，大小为：

$$\text{词表中的 token 数} \times \text{向量维度大小}$$

```python
import torch
from transformers import LlamaTokenizer, LlamaModel
tokenizer = LlamaTokenizer.from_pretrained('llama3-base')
model = LlamaModel.from_pretrained('llama3-base')
sentence = "He ate it all"
inputs = tokenizer(sentence, return_tensors="pt")
input_ids = inputs['input_ids']
tokens = tokenizer.convert_ids_to_tokens(input_ids[0])
with torch.no_grad():
    embeddings = model.embeddings(input_ids)
for token, embedding in zip(tokens, embeddings[0]):
    print(f"Token: {token}\n
    print(f"Embedding: {embedding}\n")
```

> [!warning] 原文代码问题（显式标注）
> 上面最后两行的 `print(f"...")` **缺少右括号**（原文如此，疑为排印错误）。另外 `LlamaModel` 实际 API 通常为 `model.get_input_embeddings()`，书中写法为示意性伪代码。

##### 4.3.1 Self-Attention（p93）

**原理**：与 4.2 的**分布假说同源**——强调**语境在塑造 token 意义中的作用**。该操作为文本序列中**每个 token 生成表示**，捕获句法、语义乃至**语用（pragmatics）**等各方面。

**标准实现**：**每个 token 的表示 = 序列中所有其他 token 表示的函数**。对于正在计算表示的 token，**对它意义贡献更大的 token 被赋予更大权重**。

例：`Mark told Sam that he was planning to resign.` → 图 4-3 显示 token `he` 的表示** heavily weighted by `Mark`**。NLP 中把代词映射到其指称对象叫 **co-reference resolution（共指消解）**。

> [!info] 建议复习原书图表：第 93 页 - 图 4-3（Attention map）
> 一句话概括：`he` 的注意力权重主要集中在 `Mark` 上。
> 核心结论：**自注意力在"做共指消解"这件事上有天然优势**——这正是 RNN 单向量瓶颈被打破后新增的能力。

**Q / K / V 三步半计算（p94-95，必背）**：

每个 token 用其嵌入向量表示，分别乘以 **query、key、value** 三个权重矩阵，得到三个输入向量。然后：

1. 对每个 token，取其 **query 向量**与**所有 token（含自身）的 key 向量**的**点积** → 得到 **attention scores**；
2. 把分数**除以 key 向量维度的平方根**进行**缩放**；
3. 通过 **softmax** 变成**和为 1 的概率分布**。⚠️ **softmax 激活函数倾向于放大大值** → 这就是上一步要先缩放的原因；
4. 归一化后的注意力分数**乘以对应 token 的 value 向量**。归一化分数可解释为**每个 token 对给定 token 表示贡献的比例**；
5. 实践中**有多组 Q/K/V 并行计算**，称为 **multi-headed attention（多头注意力）**。多头的目的：**给模型足够的容量去建模输入的各个方面**；**头越多，越可能把输入中"对的方面"表示出来**。

$$\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^{T}}{\sqrt{d_k}}\right)V$$

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
q = wQ(input_embeddings)
k = WK(input_embeddings)
v = WV(input_embeddings)
dim_k = k.size(-1)
attn_scores = torch.matmul(q, k.transpose(-2, -1))
scaled_attn_scores = attn_scores/torch.sqrt(torch.tensor(dim_k,
  dtype=torch.float32))
normalized_attn_scores = F.softmax(scaled_attn_scores, dim=-1)
output = torch.matmul(normalized_attn_scores, v)
```

> [!note] 变体
> 在某些 Transformer 变体中，**自注意力只在序列的一个 token 子集上计算** → 某个 token 的向量表示**只是部分（而非全部）token 表示的函数**。

##### 4.3.2 Positional Encoding（p96）

**为什么需要**：LSTM 这类**序列模型**逐个处理 token，**位置信息被隐式地烘进模型**。但 **Transformer 所有计算都是并行的** → **位置信息必须显式喂给模型**。这仍是一个非常活跃的研究领域。

| 方法 | 说明 |
|---|---|
| **Absolute positional embeddings（绝对位置嵌入）** | Vaswani et al. 原始 Transformer 所用。使用它的早期模型包括 **BERT、RoBERTa** |
| **ALiBi（Attention with Linear Biases）** | 用一个**与 query token 和 key token 之间距离成正比的偏置项**去惩罚注意力分数。**还能让推理时建模比训练时更长的序列** |
| **RoPE（Rotary Position Embedding）** | 与 ALiBi 一样具有**相对衰减**性质：**随着 query 与 key 之间距离增大，注意力分数衰减** |
| **NoPE（No Positional Encoding）** | 反主流观点：认为**根本不需要位置嵌入，Transformer 已隐式捕获位置信息** |

> [!note] 现状
> **当今模型多数使用 ALiBi 或 RoPE**，但这是 Transformer 架构中**仍在积极改进的方面之一**。

##### 4.3.3 Feedforward Networks（p97）

- 自注意力块的输出**喂进前馈网络**；**每个 token 的表示被独立地**喂进网络。
- FFN 引入**非线性激活函数**，如 **ReLU** 或 **GELU** → 使模型能从数据中**学到更复杂的特征**。

```python
import torch
import torch.nn as nn
class FeedForward(nn.Module):
    def __init__(self, input_dim, hidden_dim):
        super(FeedForward, self).__init__()
        self.l1 = nn.Linear(input_dim, hidden_dim)
        self.l2 = nn.Linear(hidden_dim, input_dim)
        self.selu = nn.SeLU()
    def forward(self, x):
        x = self.selu(self.l1(x))
        x = self.l2(x)
        return x
feed_forward = FeedForward(input_dim, hidden_dim)
outputs = feed_forward(inputs)
```

> [!warning] 原文不一致（显式标注）
> 正文说的是 **ReLU 或 GELU**，示例代码里却用了 **`nn.SeLU()`**（且 PyTorch 正确的类名应为 **`nn.SELU()`**）。**正文与代码不一致，属原书问题。**

##### 4.3.4 Layer Normalization（p97）

**目的**：**保证训练稳定性 + 加快训练收敛**。
**位置变化**：**原始 Transformer 在 block 开头做归一化，现代实现在 block 末尾做。**

**三步**：

1. 给定输入（batch size $b$、序列长度 $n$、向量维度 $d$），**在每个向量维度上计算均值和方差**；
2. 归一化：**减去均值、除以方差的平方根**。分母加一个**很小的 epsilon** 以保证数值稳定性；
3. 对结果**乘以缩放参数（scale）、加上平移参数（shift）** —— **这两个参数在训练过程中学习得到**。

```python
import torch
import torch.nn as nn
class LayerNorm(nn.Module):
    def __init__(self, dimension, gamma=None, beta=None, epsilon=1e-5):
        super(LayerNorm, self).__init__()
        self.epsilon = epsilon
        self.gamma = gamma if gamma is not None else
        nn.Parameter(torch.ones(dimension))
        self.beta = beta if beta is not None else
        nn.Parameter(torch.zeros(dimension))
    def forward(self, x):
        mean = x.mean(-1, keepdim=True)
        variance = x.var(-1, keepdim=True, unbiased=False)
        x_normalized = (x - mean) / torch.sqrt(variance + self.epsilon)
        return self.gamma * x_normalized + self.beta
layer_norm = LayerNorm(embedding_dim)
outputs = layer_norm(inputs)
```

#### 4.4 Loss Functions（p98）

- 对于 **next-token prediction** 目标：输入穿过 Transformer 层后，最终输出 = **所有 token 上的概率分布**。
- 训练时，把该输出分布与 **gold truth** 比较。**gold truth 分布给正确 token 赋 1，其他所有 token 赋 0**。

**最流行的度量：交叉熵（cross-entropy）**

$$\text{Cross-Entropy} = -\sum (\text{gold truth probability}) \times \log(\text{output probability})$$

**原书算例（p98）**：

序列 `'His pizza tasted ______'`，设 gold truth token = `good`，模型输出分布为 `(terrible: 0.65, bad: 0.12, good: 0.11, …)`

$$\text{Cross-Entropy} = -(0\times\log(0.65) + 0\times\log(0.12) + 1\times\log(0.11) + \dots) = -\log(0.11)$$

> [!warning] 原文疑似笔误（显式标注）
> 原书把输出分布写作 `good:011`，应为 **`good: 0.11`**。

> [!note] 简化式（因为 gold truth 分布除正确 token 外全为 0）
> $$\text{Cross-Entropy} = -\log(\text{output probability of gold truth token})$$
>
> 算完 loss 后，计算 loss 对模型参数的梯度，用**反向传播算法**更新权重。

#### 4.5 Intrinsic Model Evaluation（p99）

| 类型 | 说明 |
|---|---|
| **Extrinsic model evaluation（外在评估）** | 在**真实世界下游任务**上测试性能。**直接**测性能，但**只覆盖模型能力的很窄一部分** |
| **Intrinsic model evaluation（内在评估）** | 对模型**建模语言的能力**做更**通用**的评估；但**不保证**内在指标上的表现与所有下游任务表现**成正比** |

**最常用的内在指标 = perplexity（困惑度）**：

- 衡量语言模型**准确预测序列中下一个 token 的能力**。
- **总能预测正确的模型 → perplexity = 1**。
- **perplexity 越高 → 语言模型越差**。
- **最坏情况**：模型**随机预测**，词表大小为 $V$ 时每个 token 概率为 $1/V$ → **perplexity = $V$**。

$$\text{Perplexity} = 2^{\text{Cross-Entropy}}$$

> [!note] 与第 2 章的呼应
> 第 2 章用 perplexity 做**数据质量过滤**（KenLM + perplexity sampling）；这里它是**模型评估指标**。同一个量，两种用途——复习时把它们连起来。
> 另外第 2 章引用 Lee et al.：**去重后数据集上训的模型 perplexity 不受影响**，正是用这个指标下的结论。

#### 4.6 Transformer Backbones（p99）

三种 backbone：**Encoder-only、Encoder-decoder、Decoder-only**（图 4-5，p100）。

##### 4.6.1 Encoder-Only Architectures（p101）

- Transformer 语言模型刚爆火时（**约 2018**）的当红架构：**BERT、RoBERTa** 等。
- **2021 年之后很少再有新的 encoder-only LLM**，原因有三：
  1. **相对更难训练**；
  2. 训练它们常用的 **MLM 目标只在很小比例（masking rate）的 token 上提供学习信号** → **要达到 decoder-only 同等性能需要多得多的数据**；
  3. **每个下游任务都要训一个单独的任务专用 head**，使用效率低。

> [!note] 作者的立场（与 UL2 作者不同）
> UL2 的创作者声称 **encoder-only 模型应被视为过时（obsolete）**。
> **作者不同意**：*"I personally wouldn't go that far"* —— encoder-only 模型**仍是分类任务的绝佳选择**；而且**如果你已有围绕 encoder-only 模型搭好的、效果令人满意的流水线，"没坏就别修"**。
> **ModernBERT** 的发布似乎让这个方向重新活跃起来。

**选型指南**：

| 建议 | 理由 |
|---|---|
| **RoBERTa 多数时候优于 BERT** | 训练时间长得多、数据多得多，且采纳了 BERT 发布后学到的最佳实践 |
| **DeBERTa 与 ModernBERT** | 当前公认**性能最好的 encoder-only 模型** |
| **DistilBERT 等蒸馏版** | 性能**与原版相差不远**，**有资源约束时应考虑** |

> [!tip] 与第 11 章的连接（重要）
> **很多嵌入模型是用 encoder-only 模型构建的。**
> NLP 界的"瑞士军刀"库 **sentence transformers** 提供的就是 encoder-only 嵌入模型。
> **`all-mpnet-base-v2`**（基于 encoder-only 模型 **MPNet**，在多个任务数据集上微调过）**至今仍能与大得多的嵌入模型竞争**。

##### 4.6.2 Encoder-Decoder Architectures（p102）

- **Transformer 最初被提出时的原始架构**；**T5 系列**使用这种架构。
- **输入是文本，输出也是文本**。**标准化接口**使得**同一个模型和训练流程可用于多种任务**。
- **编码器处理输入，解码器处理输出。**

##### 4.6.3 Decoder-Only Architectures（p102）

- **当今训练的大多数 LLM 都用 decoder-only**；从 OpenAI 最初的 **GPT** 开始流行。
- **擅长 zero-shot 与 few-shot 学习**。
- Decoder 模型可以是 **causal（因果）** 和 **noncausal（非因果）**：
  - **noncausal 模型**在**输入序列上具有双向性**，但**输出仍是自回归的**（**不能往后看**）。

> [!info] 已有证据（作者原话："compelling evidence"）
> - **Decoder-only = zero-shot / few-shot 泛化的最佳选择。**
> - **Encoder-decoder = 多任务微调的最佳选择。**
> - **两全其美**：**先用自回归训练起步，然后在一个 adaptation 步骤中，用 span corruption 目标以非因果设置继续预训练。**

##### 4.6.4 Mixture of Experts（p102）

> [!note] 一个惊人的事实
> **Transformer 发明七年之后**，当今语言模型用的 Transformer 实现**与原始版本差别不大**——尽管有**数百篇论文**提出各种修改。**原始架构被证明出奇地稳健，大多数提出来的变体几乎推不动性能指针。**（少数组件确实变了，如本章前面讨论的**位置编码**。）

**MoE 的成功案例**：**OpenAI GPT-4（未经确认）、Google Switch、DeepSeek V3、Mistral Mixtral**。

**动机**：缩放定律说增大模型与数据 → 性能涨；但**增大容量意味着训练与推理都要更多算力**，**推理时尤其不可接受（延迟要求可能很严格）**。
→ 问：**能不能在不增加所需算力的前提下增大模型容量？**

**办法：条件计算（conditional computation）** —— **每个输入（一个 token 或整个序列）只看到模型的一个子集**，只与最适合处理它的那部分参数交互。
实现方式：把架构**由若干称为 experts（专家）的组件构成**，**每个输入只激活一小部分专家**（图 4-6，p103）。

| 组件 / 概念 | 说明 |
|---|---|
| **Gating function（门控函数）** | 决定哪个专家更适合处理给定输入；实现为**施加在每个专家上的一个权重** |
| **专家加在哪** | 通常**加在 Transformer 的 feedforward 组件上**。若有 **8 个专家 → 8 个前馈网络**而非 1 个；按路由策略，给定输入**只激活其中一小部分** |

**两种主流路由策略**：

| 策略 | 做法 | 缺点 |
|---|---|---|
| **Tokens choose** | **每个 token 选 k 个专家**，**k 通常很小（约 2）** | **需要负载均衡（load balancing）**：若一个 batch 里多数 token 都用了同样的专家，就无法从多专家的并行化中获益，需要额外时间完成计算 |
| **Experts choose** | **每个专家挑选它最擅长处理的 token** | **解决了负载均衡**（可规定每个专家选相同数量的 token），但**导致 token-专家匹配效率低下**——每个专家在一个 batch 里只能挑有限数量的 token |

> [!tip] Upcycling Models（p104）——把已有模型改造成 MoE
> 截至本书写作时**公开的 MoE 模型很少**。能否把已有的通用 Transformer 模型变成 MoE？
> **Komatsuzaki et al.** 提出了 **upcycling 方法**：为**每个专家复制一份前馈层（共 N 份）**，并把**这些层的原始参数用作 MoE 模型的初始化参数**。

#### 4.7 Learning Objectives（p104）

**为什么是自监督**：需要的数据规模使得**有监督学习贵得离谱**（(input, output) 样本要人给）。自监督的**数据本身包含目标标签**。
目标：学一个任务，**作为学习语言句法与语义、以及推理/算术与逻辑操作等认知技能的"代理（proxy）"**，（希望）最终通向通用人类智能。

**canonical 例子**：`'Tammy jumped over the'` → 预测下一个 token。候选总数 = 词表大小。
- 合法续写：`hedge`、`fence`、`barbecue`、`sandcastle` 等；
- 违反英语语法的续写：`is`、`of`、`the` 等。
- 训练中看过**数十亿个序列**后，模型会知道：**"the" 后面跟 "is" 或 "of" 是极不可能的**，与周围语境无关。
- **"仅仅预测下一个 token 就是如此强大的工具"** —— 为了正确预测下一 token，你最终能学出越来越复杂的函数并编码进模型连接里。
- ⚠️ **这个范式是否足以发展出通用智能，仍是开放问题。**

**三大类（非穷尽）**：**Full language modeling（FLM）、Masked language modeling（MLM）、Prefix language modeling（PrefixLM）**。

##### 4.7.1 Full Language Modeling（p105）

- **canonical 语言建模目标：学习预测序列中的下一个 token**；**当前最简单、最常见的训练目标**，被 **GPT-4 和大量开源模型**使用。
- **关键优势**：**损失在模型看到的每一个 token 上计算** —— 训练集中**每一个**被要求预测的 token 都提供学习信号 → **非常高效**。

**GPT Neo 实操（p106-107）**：训练序列 `'Language models are ubiquitous'`，用 FLM 目标继续预训练。

```python
import torch
from transformers import AutoTokenizer, GPTNeoForCausalLM
tokenizer = AutoTokenizer.from_pretrained("EleutherAI/gpt-neo-1.3B")
model = GPTNeoForCausalLM.from_pretrained("EleutherAI/gpt-neo-1.3B")
input_ids = tokenizer("Language models are", return_tensors="pt")
gen_tokens = model.generate(**input_ids, max_new_tokens =1,
output_scores=True, return_dict_in_generate=True)
output_scores = gen_tokens["scores"]
scores_tensor = output_scores[0]
sorted_indices = torch.argsort(scores_tensor[0], descending=True)[:20]
for index in sorted_indices:
    token_id = index
    token_name = tokenizer.decode([token_id.item()])
    token_score = scores_tensor[0][index].item()
    print(f"Token: {token_name}, Score: {token_score}")
```

> [!note] 代码要点
> 调用 `generate()`；`max_new_tokens=1` → 只输出 1 个 token 就停。其余代码用于输出**在最后一层 softmax 之前**分数最高的 **top 20** token。

**Top 20（原样保留，p106-107）**：

| 排名 | Token | Score |
|---|---|---|
| 1 | a | -1.102203369140625 |
| 2 | used | -1.4315788745880127 |
| 3 | the | -1.7675716876983643 |
| 4 | often | -1.8415470123291016 |
| 5 | an | -2.4652323722839355 |
| 6 | widely | -2.657834053039551 |
| 7 | not | -2.6726579666137695 |
| 8 | increasingly | -2.7568516731262207 |
| **9** | **ubiquitous** | **-2.8688106536865234** |
| 10 | important | -2.902832508087158 |
| 11 | one | -2.9083480834960938 |
| 12 | defined | -3.0815649032592773 |
| 13 | being | -3.2117576599121094 |
| 14 | commonly | -3.3110013008117676 |
| 15 | very | -3.317342758178711 |
| 16 | typically | -3.4478530883789062 |
| 17 | complex | -3.521362781524658 |
| 18 | powerful | -3.5338563919067383 |
| 19 | language | -3.550961971282959 |
| 20 | pervasive | -3.563507080078125 |

> Top 20 里每个词看起来都是该序列的合法续写。**ground truth 是 `ubiquitous`（排第 9）**，可据此算 loss 并启动反向传播。

**算术例子（p107）**：`'I had 25 eggs. I gave away 12. I now have 13'`

```python
input_ids = tokenizer("'I had 25 eggs. I gave away 12. I now have",
  return_tensors="pt")
```

Top 20 输出：`12`(-2.3243)、`25`(-2.5023)、`only`(-2.5456)、`a`(-2.5726)、`2`(-2.6731)、`15`(-2.6968)、`4`(-2.8041)、`3`(-2.8392)、`14`(-2.8473)、`11`(-2.8585)、`1`(-2.8772)、`10`(-2.9321)、`6`(-2.9828)、`18`(-3.0570)、`20`(-3.0792)、`5`(-3.1113)、**`13`(-3.1174)**、`9`(-3.1258)、`16`(-3.1476)、`7`(-3.1622)

> [!warning] 核心观察
> **正确答案 `13` 只排在第 17 位。** Top 10 里出现了一堆数字 → 说明模型**基本在瞎猜**。
> **对 GPT Neo 这种较小的模型来说并不意外。**（**小模型做算术 = 随机猜**，这是很有代表性的实验结论。）

**用 OpenAI 的 `logprobs` 看同一件事（p108）**：

```python
import openai
openai.api_key = <Insert your OpenAI key>
openai.Completion.create(
  model="gpt-4o",
  prompt="I had 25 eggs. I gave away 12. I now have ",
  max_tokens=1,
  temperature=0,
  logprobs = 10
)
```

```
"top_logprobs": [
          {
            "\n": -0.08367541,
            " 13": -2.8566456,
            "____": -4.579212,
            "_____": -4.978668,
            "________": -6.220278
            …
          }
```

> **gpt-4o 相当确信答案是 13，而且它是对的。** 其余高概率 token 全都与**输出格式**相关。
> 注：截至本书写作时，**只能拿到最可能的 20 个 token 的 logprobs**；返回的 token 按对数概率排序。

> [!note] 埋点
> **推理时不一定要生成分数最高的 token** —— 有多种**解码策略**可以生成更多样化的文本（第 5 章）。

> [!tip] Exercise
> 让 gpt-4o 解 **Boatload Puzzles Crossword** 的单个填字线索，提示可从 *"Solve this crossword and answer in one word. The clue is <X> and it is a <Y> letter word. The answer is:"* 起步，**设 `max_tokens=3`**（为格式 token 留位置），**分析 logprobs 输出**：它离答对/答错有多危险？一共答对几条？

##### 4.7.2 Prefix Language Modeling（p109）

| | 因果性 | 损失范围 |
|---|---|---|
| **FLM** | **完全因果（fully causal）**：在从左到右的书写系统（如英语）里，**token 不关注其右侧（未来）的 token** | 全部 token |
| **Prefix LM** | 序列中被称为 **prefix（前缀）** 的那部分，**允许关注前缀内的未来 token** → **prefix 部分是非因果的** | **只在 suffix（后缀）的 token 上计算损失** |

- 训练 prefix LM 时，**随机采样一个 prefix 长度**。

##### 4.7.3 Masked Language Modeling（p109）

图 4-8（p109）演示 BERT 中的 MLM。

- **不是预测下一个 token，而是让模型预测序列中被掩码的 token**。
- **BERT 的最基本形式**：**随机选 15% 的 token 被掩码**，替换成一个特殊的 mask token，让语言模型预测原始 token。

**T5 的变体（span corruption）**：

- 随机选 **15% 的 token 被移除**；
- **连续被丢弃的 token 用一个唯一特殊 token 替代，称为 sentinel token（哨兵 token）**；
- 模型被要求**预测并生成被丢弃的 token**，用 sentinel token 分隔。

**原书示例**：

```
原句：Tempura has always been a source of conflict in the family due to unexplained reasons

丢弃 "has"、"always"、"of"、"conflict" 后：
Tempura <S1> been a source <S2> in the family due to unexplained reasons

期望模型输出：
<S1> has always <S2> of conflict <E>
```

（输出序列由一个表示序列结束的特殊 token 终止。）

> [!note] 效率对比
> **只生成被丢弃的 token 而不是整个序列，计算上更高效、节省训练时间。**
> **与 FLM 不同：损失只在输入序列中很小一部分 token（被掩码的 token）上计算。**

```python
from transformers import T5Tokenizer, T5ForConditionalGeneration
tokenizer = T5Tokenizer.from_pretrained("t5-3b")
model = T5ForConditionalGeneration.from_pretrained("t5-3b")
input_ids = tokenizer("Tempura <extra_id_0>  been a source <extra_id_1> in the
family due to unexplained reasons", return_tensors="pt").input_ids
targets = tokenizer("<extra_id_0> has always <extra_id_1> of conflict
<extra_id_2>", return_tensors="pt").input_ids
loss = model(input_ids=input_ids, labels=labels).loss
```

> [!warning] 原文笔误（显式标注）
> 上面代码里 `labels=labels` 应为 **`labels=targets`**（原文如此）。

> [!tip] Exercise（原文）
> - **改变掩码率**：掩码 **30% 或 50%** 会怎样？
> - **改变掩码策略**：能比随机掩码做得更好吗？**什么启发式能让你挑出"对学习贡献更大"的 token 来掩码？**

**MLM = 去噪自编码器（denoising autoencoder）**：**给输入加噪声（掩码、丢 token）把它弄坏，然后训练模型重建原始输入。**
**BART** 把这个思路推到极致，用了**五种不同的 span corruption**：

| 类型 | 说明 | 图 |
|---|---|---|
| **Random token masking（随机 token 掩码）** | 基本的随机掩码 | 图 4-9 |
| **Random token deletion（随机 token 删除）** | 模型需要**预测哪些位置的 token 被删了** | 图 4-10 |
| **Span masking（跨度掩码）** | 从文本中采样若干 span，**span 长度取自泊松分布**（**因此零长度 span 是可能的**）；span 被删除并**用单个 mask token 替代** → 模型**还得预测被删了多少个 token** | 图 4-11 |
| **Document shuffling（文档打乱）** | 输入文档的句子被打乱；模型被教会**排成正确顺序** | 图 4-12 |
| **Document rotation（文档旋转）** | 文档被**旋转到从任意 token 开始**；模型被训练**检测文档的正确开头** | 图 4-13 |

##### 4.7.4 Which Learning Objectives Are Better?（p112）

| 结论 | |
|---|---|
| **FLM 训的模型** | **更擅长生成** |
| **MLM 训的模型** | **更擅长分类任务** |

- **但为不同用例用不同的语言模型是低效的** → 整合效应继续发威 → **UL2**：把不同学习目标类型的优点**合进单个模型**，称为 **Mixture of Denoisers（去噪器混合）**。

| Denoiser | 说明 | 图 |
|---|---|---|
| **R-Denoiser** | 类似 T5 的 span corruption：**长度 2-5 个 token 的 span 被单个 mask token 替换** | 图 4-14 |
| **S-Denoiser** | 类似 prefix LM：文本被分成 **prefix 与 suffix**；**suffix 被掩码**，**prefix 可访问双向上下文** | 图 4-15 |
| **X-Denoiser** | **extreme denoising（极端去噪）**：**很大比例的文本被掩码（通常超过 50%）** | 图 4-16 |

#### 4.8 Pre-Training Models（p113）

> [!abstract] 本节的哲学问题
> 当今语言模型用一个模型在学两类概念：
> 1. **语言本身** —— 用来传达事实、观点、感受的**载体（vehicle）**；
> 2. **导致该语言文本被构造出来的底层现象**。
>
> **对很多应用领域，我们更想学后者**——模型语言流利当然好，但我们更希望它在**科学、法律**等领域、**推理与算术**等技能上变强。
>
> **问题**：人类语言**天生歧义、充满冗余、总体上是传递底层概念的低效载体**。
> → **人类语言到底是不是让语言模型学习底层技能与概念的最佳载体？我们能不能把"建模语言"与"建模语言所表达的底层概念"分开？**

##### 实验一：从零训一个 Chess-GPT（p114）

**四配料**（回顾第 2 章）：预训练数据集 / 词表与分词方案 / 模型架构 / 学习目标。

| 配料 | 选择 |
|---|---|
| **架构 + 目标** | **Transformer + next-token prediction**（当今事实上的范式） |
| **数据集** | **Lichess** 的国际象棋对局数据集（含数十亿局），**选取 2,000 万局**作为训练集；格式为 **PGN（Portable Game Notation）** |
| **词表** | **领域专用**：棋盘行 a-h、列 1-8；除兵外每种棋子一个大写字母（**N** 马、**R** 车、**B** 象、**Q** 后、**K** 王）；**+** 表示将军、**%** 表示将死、**0-0** 表示王车易位 |

**PGN 实例（取自 pgnmentor.com）**：

```
1. e4 c5 2. Nf3 a6 3. d3 g6 4. g3 Bg7 5. Bg2 b5 6. O-O Bb7 7. c3 e5 8. a3 Ne7
9. b4 d6 10. Nbd2 O-O 11. Nb3 Nd7 12. Be3 Rc8 13. Rc1 h6 14. Nfd2 f5 15. f4
Kh7 16. Qe2 cxb4 17. axb4 exf4 18. Bxf4 Rxc3 19. Rxc3 Bxc3 20. Bxd6 Qb6+ 21.
Bc5 Nxc5 22. bxc5 Qe6 23. d4 Rd8 24. Qd3 Bxd2 25. Nxd2 fxe4 26. Nxe4 Nf5 27.
d5 Qe5 28. g4 Ne7 29. Rf7+ Kg8 30. Qf1 Nxd5 31. Rxb7 Qd4+ 32. Kh1 Rf8 33. Qg1
Ne3 34. Re7 a5 35. c6 a4 36. Qxe3 Qxe3 37. Nf6+ Rxf6 38. Rxe3 Rd6 39. h4 Rd1+
40. Kh2 b4 41. c7 1-0
```

**词表可以由这些构成**：

- **每个格子一个 token**（共 **64** 个：a1, a2, a3…h6, h7, h8）
- **每种棋子一个 token**（N、B、R、K、Q）
- **回合号的 token**（1.、2.、3. 等）
- **特殊走法的 token**（`+` 将军、`x` 吃子等）

**结果**：模型**直接从 PGN 记号学习，数据集中没有任何人类语言文本**（代码在本书 GitHub repo）。
**训练 3 个 epoch 后**：模型**似乎已经学会了游戏规则**，尽管**没有用自然语言显式告诉它规则**；事实上它**有时能打败人类棋手，并且能走出王车易位**。

> [!tip] Exercise
> 参考实现已经很强，但还能大幅改进：**增大模型规模、增大数据集规模、提高数据集质量**三个轴上分别尝试，追踪棋力变化。

##### 实验二：把同样的棋局用英语描述来训（p115）

- 把同一个数据集里**每一步 PGN 走法用 LLM 转成一句英语**：
  ```
  White moves pawn to e4
  Black moves bishop to g7
  ```
- 用**同样数量的对局**训练一个新模型，词表改为**在训练集上训练分词器得到的标准英语词表**。

> [!warning] 实验结果（本章最重要的反直觉结论）
> **用英语描述训练的模型表现更差，而且似乎还没理解游戏规则** —— 尽管**训练的对局数量与 PGN 模型完全相同**。
>
> → **自然语言未必是模型学习技能与概念的最高效载体；领域专用语言与记号（notation）表现更好。**
> → **因此，"语言设计（language design）"是一项值得掌握的重要技能**：为你的应用领域**使用已有的领域专用语言，或自己创造一个新的**。

#### 4.9 Summary（p116）

- 详细讨论了 [[Transformer]] 架构的各个组件：**自注意力、前馈网络、位置编码、层归一化**。
- 讨论了若干变体与配置：**encoder-only、encoder-decoder、decoder-only、MoE**。
- 最后把前三章的知识合起来，**从零训练了自己的模型（Chess-GPT）**，并学习**如何设计领域专用语言以提高学习效率**。

---

## 第二部分 Utilizing LLMs（p117）

> [!abstract] 第二部分主线
> 第 5-9 章 = **"怎么把预训练好的 LLM 榨出价值"**。
> 五章的分工：**选型与**评估**（5）→ 改参数（6 全量微调、7 高级微调）→ 改行为（8 对齐与推理）→ 改速度（9 推理优化）**。
> 作者的提醒：*"experiment hands-on with all the techniques introduced, as well as run the corresponding tutorials from the accompanying GitHub repo."*

---

### 第 5 章 Adapting LLMs to Your Use Case（p119）

> [!abstract] 本章主线
> 回答三个实操问题：**市面上有哪些模型（谁提供的、什么口味、什么许可证）？怎么为我的任务挑一个？怎么把它跑起来并让它听话？**
> 全章骨架：LLM 全景（5.1）→ 选型标准与**评估**（5.2）→ 加载（5.3）→ **解码策略**（5.4）→ 推理（5.5）→ 结构化输出（5.6）→ 可解释性与调试（5.7）。

> [!tip] 开篇的"降噪"建议
> 看起来每隔几天就有新 LLM 发布，很多自称 SOTA。**但大多数 LLM 彼此差别不大，你不必花太多时间追踪新发布。**
> （本书 GitHub repo 尝试追踪主要发布，但作者不承诺完整。）

#### 5.1 Navigating the LLM Landscape（p119）

##### 5.1.1 Who Are the LLM providers?（p119）

| 类型 | 说明 | 例子 |
|---|---|---|
| **提供专有 LLM 的公司** | 训练专有 LLM 并以 **API endpoint（LLM-as-a-service）** 提供。很多还与云厂商合作，作为**全托管服务**提供 | **OpenAI（GPT）、Google（Gemini）、Anthropic（Claude）、Cohere、AI21**；云厂商托管：**Amazon Bedrock** 与 **SageMaker JumpStart**（Amazon）、**Vertex AI**（Google）、**Azure OpenAI**（Microsoft） |
| **提供开源 LLM 的公司** | 公开权重，通过**部署服务**变现；或主业会因 LLM 普及而受益；或从 Transformer 早期就在发模型的研究实验室。**注意：像 Google 这样的公司既发专有模型也发开源模型** | **Together AI**（部署服务变现）；**Cerebras**（主业受益）；**Microsoft、Google、Meta、Salesforce**（研究实验室） |
| **自发组织的开源集体 / 社区研究组织** | 依赖**算力基础设施的资助（grants）** | **Eleuther AI**（先驱）、**Big Science** |
| **学术界与政府** | 因**资本成本高**，出自学术界的 LLM 不多 | **Technology Innovation Institute**（阿布扎比政府资助，发布 **Falcon**）；**清华大学**（发布 **GLM**） |

**原书表 5-1：LLM Providers（p120-121）**

| Name | Category | Pre-trained models released |
|---|---|---|
| Google | Company | BERT、MobileBERT、T5、FLAN-T5、ByT5、Canine、UL2、Flan-UL2、Pegasus、PaLM、PaLMV2、ELECTRA、Tapas、Switch |
| Microsoft | Company | DeBERTa、DialoGPT、BioGPT、MPNet |
| OpenAI | Company | GPT-2、GPT-3、GPT-3.5、GPT-4 |
| Amazon | Company | Titan |
| Anthropic | Company | Claude、Claude-2 |
| Cohere | Company | Cohere Command、Cohere Base |
| Meta | Company | RoBERTa、Llama、Llama 2、BART、OPT、Galactica |
| Salesforce | Company | CTRL、XGen、EinsteinGPT |
| MosaicML | Company（被 Databricks 收购） | MPT |
| Cerebras | Company | Cerebras-GPT、BTLM |
| Databricks | Company | Dolly-V1、Dolly-V2 |
| Stability AI | Company | StableLM |
| Together AI | Company | RedPajama |
| Ontocord AI | Nonprofit | MDEL |
| Eleuther AI | Nonprofit | Pythia、GPT Neo、GPT-NeoX、GPT-J |
| Big Science | Nonprofit | BLOOM |
| Tsinghua University | Academic | GLM |
| Technology Innovation Institute | Academic | Falcon |
| UC Berkeley | Academic | OpenLLaMA |
| Adept AI | Company | Persimmon |
| Mistral AI | Company | Mistral |
| AI21 Labs | Company | Jurassic |
| X.AI | Company | Grok |

##### 5.1.2 Model Flavors（p121）

- 惯例：同一模型发布**不同尺寸的变体**。例：**Llama 2 有 7B、13B、70B**（数字 = 参数量）。
- 提供方还会用各种方式**增强（augment）**预训练模型，通常**融入人类监督**。**有些微调工作单人工标注就能花掉数百万美元。**
- **未经过任何增强的预训练模型 = base model（基座模型）。**

**① Instruct-models（指令模型 / instruction-tuned models）**

> [!note] 为什么需要它们（作者的经典比喻）
> 基座模型能力很强，但**像一个叛逆的青少年（a rebellious teenager）**：只有经过**繁琐的试错式提示工程**才能有效与之交互，而且这些提示**往往很脆弱**。
> 根因：**基座模型是用去噪目标或"预测下一个词"目标训的，这与用户真正想解决的任务不同。**

- 典型的指令微调数据集 = **用自然语言表达的多样化任务集合 + 输入-输出对**。
- **FLAN 数据集示例（原书原文）**：
  ```
  Prompt: "What is the sentiment of the following review? The pizza was ok but the
  service was terrible. I stopped in for a quick lunch and got the slice special but it
  ended up taking an hour after waiting several minutes for someone at the front
  counter and then again for the slices. The place was empty other than myself, yet I
  couldn't get any help/service. OPTIONS: - negative - positive"
  FLAN: "Negative"
  ```
  输入 = 一条用人类自然方式表达的指令 + 输入文本；输出 = 任务解答（可由模型生成或人工标注）。
- 图 5-1（p121）：instruction-tuning process。

**② SFT / RLHF / RLAIF（p122）**

| 技术 | 说明 |
|---|---|
| **SFT（supervised fine-tuning）** | 指令微调是 SFT 伞下的技术之一。除提升任务响应能力外，SFT 还能**通过在安全数据集上训练**让模型**更少有害**，使输出与模型创造者的价值观和偏好对齐 |
| [[RLHF]] | 人类标注者基于**有用性（helpfulness）与无害性（harmlessness）**等标准**选择或排序候选输出**；这些标注被用于**迭代训练一个奖励模型（reward model）**，最终使 LLM **更可控**，例如**拒绝回答不当请求**。图 5-2（p122） |
| **RLAIF** | 由 **Anthropic** 提出（**Constitutional AI**）：**不再依赖人类反馈，而用 LLM 根据一组原则（don't be racist, don't be rude 等）在输出之间做选择**。人类**只提供期望的原则与价值观**，由 LLM 判断自己的输出是否遵从这些原则 |

- 指令微调模型**常带 `instruct` 后缀**，如 **RedPajama-Instruct**。

> [!warning] Instruction Tuning Can Have Side Effects（p123，高频考点）
> **任何在基座模型之上的微调，必然会造成某些退步（regressions），从而失去基座模型的部分能力。**
> - **Chung et al.** 的实例：用 **FLAN 数据集做指令微调，损害了 [[思维链]]（CoT）能力**——而 CoT 对推理任务至关重要。
> - 但他们也观察到：**往指令微调数据集里加入 CoT 数据**，能提升模型的推理能力（相比基座变体）。
> - **指令微调的副作用尚未被充分研究** → **值得一试基座模型，看看你是不是丢了什么能力。**
> - 同理：**对齐微调过的模型被校准为按 LLM 提供方的原则、价值观与伦理来回答**——**这些未必是你或你的组织所持的价值观。**
> - ⚠️ 与第 1 章 "Instruction-tuning 让模型更好提示" 放在一起看：**指令微调是双刃剑。**

**③ Chat-models（p124）**：为**多轮对话**优化的指令微调模型。例：**ChatGPT、Llama 2-Chat、MPT-Chat、OpenAssistant**。

**④ Long-context models（p124）**

- **上下文长度（context length）** = 模型**每次调用**处理的**输入 token + 输出 token 之和**。
- 现代 LLM 典型范围：**8,000 - 128,000 token**；**Gemini 某些变体支持超过一百万 token**。
- 有些模型会发布长上下文本：例 **GPT-3.5 默认 4K，也有 16K 变体**；**MPT** 的长上下文变体**在 65k 上下文长度上训练，推理时可能支持更长**。

> [!warning] No Free Lunch for Long-Context Models（p124，必考）
> - **性能并不能随上下文长度增加而被维持。LLM 倾向于忘记上下文窗口中段的东西（lost in the middle）。**
> - 原因：训练文档的特性——**预测下一个 token 所需的最相关上下文，更常出现在上下文的开头或结尾**。
> - **作者实验：8K 上下文是大多数模型的" tipping point"，超过后性能开始退化。**
> - **你也不能把整个上下文塞满指令**——**LLM 在一个提示里只能处理有限数量的指令**，超过后性能下降。
> - 但长上下文模型是**进步最快**的领域之一，**Claude 与 Gemini 的长上下文模型在长上下文中维持性能方面进展优秀**。
> - 评测方法：**needle in a haystack（大海捞针）测试**；其缺点与更全面的评估方案见**第 12 章**。

**⑤ Domain-adapted / task-adapted models（p125）**

- 提供方可能针对**特定任务**（如摘要、金融情感分析）做微调。
- 也可能产出**蒸馏版**：**用大模型的输出微调一个小模型**，针对特定任务。
- 例：**FinBERT**（在金融情感分析数据集上微调）、**UniversalNER**（用 NER 数据蒸馏而来）。

##### 5.1.3 Open Source LLMs（p125）

**开源的定义（原书采用）**：
> *Software artifacts that are released under a license that allows users to **study, use, modify, and redistribute** them to anyone and for any purpose.*

**一个 LLM 要算"完全开放"，必须发布以下全部三项**：

| 组件 | 说明 |
|---|---|
| **Model weights（模型权重）** | 全部参数 + 模型配置。有了它我们才能**任意增删改模型参数**。也鼓励发布**训练各阶段的 checkpoint** |
| **Model code（模型代码）** | **只发权重 ≈ 给了软件二进制却不给源码**。模型代码不仅包括**训练代码与超参设置**，还包括**用于预处理训练数据的代码**；发布基础设施设置与配置也**大大有助于可复现性**。**但即使代码完全公开，由于资源限制和训练的非确定性，模型也未必容易复现** |
| **Training data（训练数据）** | 训练数据本身，**理想情况下还包括其来源信息或代码**。也鼓励发布**数据预处理流水线各阶段的数据**以及**数据喂给模型的顺序**。**训练数据是提供方最少公开的组件 → 因此大多数开源模型并不"完全开放"，因为数据集不公开** |

**为什么训练数据常常不公开**（p126-127）：

1. **竞争原因**：如第 3、4 章所述，**当今大多数 LLM 用的是同一套架构和训练代码的变体**——**区分因素往往是数据内容与预处理方式**。
2. **许可协议**：部分训练数据通过许可协议获得，**协议禁止提供方公开数据**。
3. **未解决的法律问题（尤指版权）**：例 —— **Eleuther AI 创建的 The Pile 已无法从官方链接下载，因为其中包含受版权保护书籍的文本（Books3 数据集）**。注意 The Pile 是经过预处理的：**书籍不是人类可读形式，被切分、打乱、混合，因此不易复现**。
4. 大多数训练数据来自开放网络，**可能含有在某些司法辖区非法的暴力或色情内容**。尽管有严格过滤，最终数据集里**仍可能残留** → **很多曾经开放的数据集现在不再开放**（**LAION 的图像数据集**就是一例）。

**许可证三类（决定你能怎么用它）**：

| 类型 | 说明 |
|---|---|
| **Noncommercial（非商业）** | **只允许研究与个人使用，禁止商业用途**。很多情况下模型产物通过**申请表**进行 gated access，用户必须提供有说服力的研究用例来证明其访问需求 |
| **Copy-left（著佐权）** | 允许商业使用，但**所有源码或衍生作品必须以同一许可证发布** → **更难开发专有的修改**。适用程度取决于具体许可证 |
| **Permissive（宽松）** | 允许商业使用，**包括修改并以专有应用的形式再分发**（**再分发无需开源**）。这类中有些还允许专利 |

- **商业用途建议：优先选 permissive 许可证**（如 **Apache 2.0、MIT**）。
- **新型许可证**正在被设计出来以**限制特定用例**（常出于安全考虑）：**Open RAIL-M** 禁止将模型用于**提供医疗建议、执法、移民与庇护流程**等用例（完整受限用例见该许可证的 **Attachment A**）。

**Creative Commons（CC）许可证速记（p126）**：

| 缩写 | 含义 |
|---|---|
| **BY** | 需要**署名（attribution）**。若只包含 `CC-BY`，则该许可证是 **permissive** |
| **SA** | 再分发必须使用**相同条款** → 即 **copy-left** |
| **NC** | **Noncommercial** → **只能用于研究或个人用途** |
| **ND** | **No derivatives（禁止衍生）** → **不允许分发对模型的修改** |

> [!note] p126 sidebar 的补充判断
> 当今，**开放权重 + 开放代码 + 许可证允许向任何人、为任何用途再分发**的模型，被认为是开源模型。
> **但可以论证：训练数据的可及性对于 inspect 和 study 模型也很重要**——而这正是本节开头给出的开源定义的一部分。

**原书表 5-2：可用 LLM 及其许可证 / 尺寸 / 变体（p127）**

| Name | Availability | Sizes | Variants |
|---|---|---|---|
| GPT-4 | Proprietary | Unknown | GPT-4 32K context、GPT-4 8K context |
| GPT-3.5 Turbo | Proprietary | Unknown | GPT-3.5 4K context、GPT-3.5 16K context |
| Claude Instant | Proprietary | Unknown | - |
| Claude 2 | Proprietary | Unknown | - |
| MPT | **Apache 2.0** | 1B、7B、30B | MPT 65K storywriter |
| CerebrasGPT | **Apache 2.0** | 111M、256M、590M、1.3B、2.7B、6.7B、13B | CerebrasGPT |
| Stability LM | **CC-BY-SA** | 7B | - |
| RedPajama | **Apache 2.0** | 3B、7B | RedPajama-INCITE-Instruct、RedPajama-INCITE-Chat |
| GPT-Neo X | **Apache 2.0** | 20B | - |
| BLOOM | Open, restricted use | 176B | BLOOMZ |
| Llama | Open, **no commercial use** | 7B、13B、33B、65B | - |
| Llama 2 | Open, **commercial use** | 7B、13B、70B | Llama 2-Chat |
| Zephyr | **Apache 2.0** | 7B | - |
| Gemma | Open, restricted use | 2B、7B | Gemma-Instruction Tuned |

> [!note] 表格下方的重要提醒
> **一个 LLM 可能由"预训练它的实体之外的另一个实体"来做指令微调或对话微调。**

#### 5.2 How to Choose an LLM for Your Task（p128）

**选型的 8 个维度（原书清单）**：

| 维度 | 说明 |
|---|---|
| **Cost 成本** | 推理或微调成本，以及**构建软件脚手架、监控与可观测性、部署与维护**的成本（合称 **LLMOps**） |
| **TPOT（Time per output token）** | 衡量**终端用户所体验到的文本生成速度**的指标 |
| **Task performance 任务性能** | 任务的性能要求与相关指标（precision / accuracy）。**什么水平算"够好"？** |
| **Type of tasks 任务类型** | 摘要、问答、分类等 |
| **Capabilities required 所需能力** | 算术推理、逻辑推理、规划、任务分解等。**这些能力（在确实存在或近似的程度上）很多是第 1 章讨论的涌现属性，小模型不具备** |
| **Licensing 许可** | 只能使用允许你这种使用方式的模型。**即便明确允许商用的模型也可能对某些用例有限制**（例：**Big Science OpenRAIL-M** 限制用于执法、移民、庇护流程相关用例） |
| **In-house ML/MLOps talent** | 内部人才实力决定你能负担的定制程度。例：**你有没有足够内部人才去构建推理优化系统？** |
| **Other nonfunctional criteria** | 安全、安保、隐私等。云厂商与创业公司已在提供解决方案 |

> [!tip] Exercise（原文）
> 为你的应用**准备一份有序的优先级清单**，并区分**哪些是硬性（fixed）、哪些是弹性的（flexible）**（例："precision 至少要 X" 或 "TPOT 至少要 Y"）。基于这些优先级，你会选哪个 LLM？

##### 5.2.1 Open Source Versus Proprietary LLMs（p129）

> [!note] 作者的判断（反直觉）
> **开源模型最大的优势是「透明度与灵活性」，而不一定是「成本」。**
> - **自托管开源 LLM 会产生大量工程开销与算力/内存成本**；
> - **用托管服务也未必能在延迟、吞吐、推理成本上追平专有模型**；
> - **很多开源 LLM 还不容易通过托管服务或第三方部署选项获得。**
> → **务必针对你自己的具体情况把两种方案的账算一遍。**

**开源模型的真正价值**：

1. **灵活性**：可以**调试、解释、并用任何你选择的训练/微调方式增强 LLM**，而不是只能走提供方开放的有限路径 → **能把 LLM 更实质地对齐到你自己的偏好与价值观**，而不是提供方决定的那套。
2. **"拥有全部 token 概率（logits）的完整可及性是一种超能力（superpower）"** —— 这个点会在全书反复用到。
3. **使团队能开发对大公司（有利润动机）而言不划算的模型与应用**：例如**为低资源语言（low-resource languages，即在互联网上没有显著数据足迹的语言，如印度的地区语言或加拿大的原住民语言）微调模型**。例：**Kannada Llama** —— 在 Llama 2 基础上，用**坎纳达语（Kannada）token 持续预训练 + 微调**得到。

> [!warning] 并非所有开源模型都完全透明
> **大多数发布开源 LLM 的营利性公司不公开训练数据集。** 例：**Meta 没有披露训练 Llama 2 所用数据集的全部细节。**
> **知道模型用了哪些数据集，能帮你评估是否存在测试集污染，并理解你可以期待 LLM 拥有什么样的知识。**

> [!info] 时点判断（截至本书写作时）
> **Llama 3.2、DeepSeek v3 等开源模型已基本追平 OpenAI / Anthropic 的 SOTA 专有模型。**
> 但**在推理模型（如 OpenAI 的 o3）领域，专有与开源之间正在出现新的差距**——这些模型使用**推理时计算（inference-time compute）**技术（第 8 章）。

> [!tip] 选型软指标
> **检查模型提供方是否有活跃的开发者社区（GitHub / Discord / Slack），且开发团队是否积极参与、回复用户评论与提问。**
> 在满足主要标准的前提下，**优先选有活跃开发者社区的模型。**

##### 5.2.2 LLM Evaluation（p130）

> [!warning] 作者的开场警告（必背）
> *"evaluating LLMs is probably the **most challenging task** in the LLM space at present. Current methods of benchmarking are **broken, easily gamed, and hard to interpret**."*
> 尽管如此，**基准仍是你走向评估之路上一个有用的起点。**

> [!note] 排行榜焦虑的解药（非常实用）
> - **并非所有技能都与你的用例相关** → 只关注测试你所需技能的基准。
> - 排行榜变化非常频繁，**但这不意味着每次榜首易主你都要换 LLM**。**通常头部模型之间的差异相当微小。**
> - **"LLM 的精细选择通常不是决定你任务成功的最重要标准"** → **你最好把精力花在清洗和理解你的数据上，那仍然是项目中最重要的组成部分。**

**① Eleuther AI LM Evaluation Harness（p130）**

- 支持在 **400 多个基准任务**上做评测，覆盖**开放域问答、算术与逻辑推理、语言学任务、机器翻译、有毒语言检测**等。
- 可用来评测 **Hugging Face Hub 上的任何模型**。

**任务样例 `bigbench_formal_fallacies_syllogisms_negation`（原样保留）**：

```json
{
    "input": "\"Some football fans admire various clubs, others love
    only a single team. But who is a fan of whom precisely? The
    following argument pertains to this question: First premise: Mario
    is a friend of FK Žalgiris Vilnius. Second premise: Being a
    follower of F.C. Copenhagen is necessary for being a friend of FK
    Žalgiris Vilnius. It follows that Mario is a follower of F.C.
    Copenhagen.\"\n Is the argument, given the explicitly stated
    premises, deductively valid or invalid?",
    "target_scores": {
        "valid": 1,
        "invalid": 0
    }
}
```

**开源模型评测命令**：

```bash
lm_eval --model hf-causal \
        --model_args pretrained=tiiuae/falcon-7b \
        --tasks bigbench_formal_fallacies_syllogisms_negation \
        --device cuda:0
```

**专有模型（OpenAI）评测命令**：

```bash
export OPENAI_API_SECRET_KEY=<Key>
python main.py \
lm_eval --model openai-completions \
        --model_args model=gpt-3.5-turbo \
        --tasks bigbench_formal_fallacies_syllogisms_negation
```

> [!tip] 两个 Exercise（原文）
> 1. 对 **Llama、Gemma、Mistral、MPT、RedPajama** 等若干 7B 模型（**基座版与指令微调版都试**）跑同一任务，看性能差异大不大；再**自己准备 10 道同任务的题**（可用 LLM 生成候选再改），模型在你出的题上是否和基准上表现一样？
> 2. 比较 **GPT-4o、4o-mini、o1、o3**，既跑基准集也跑你自己出的题，看它们彼此如何、相对开源模型又如何？

> [!note] **选择/开发基准任务的原则（作者推荐，很反直觉但很对）**
> **聚焦"测试解决你关心的任务所需能力"的基准，而不是"测试该任务本身"的基准。**
> 例：如果你在做一个**需要大量逻辑推理才能生成摘要**的摘要应用，**更好的做法是选直接测试逻辑推理能力的基准，而不是测试摘要性能的基准。**

**② Hugging Face Open LLM Leaderboard（p132）**

使用 Eleuther AI 的 LM Evaluation Harness，在**六个基准任务**上评测：

| 基准 | 测什么 |
|---|---|
| **MMLU**（Massive Multitask Language Understanding） | **知识密集型**任务，取自 **US history、biology、mathematics 等 50 多个学科**，多选题形式 |
| **ARC**（AI2 Reasoning Challenge） | 多选题形式的**小学科学题**，需要**复杂推理 + 世界知识** |
| **Hellaswag** | **常识推理**：给 LLM 一个情境，让它从选项中预测接下来可能发生什么 |
| **TruthfulQA** | 模型**给出不含虚假内容的答案**的能力 |
| **Winogrande** | **填空式**问题，测试常识推理 |
| **GSM8K** | 完成**小学数学习题**（涉及一系列基本算术运算）的能力 |

> [!info] 建议复习原书图表：第 133 页 - 图 5-3（Snapshot of the Open LLM Leaderboard）
> 两条核心结论：**① 模型越大性能越好；② 指令微调 / 微调过的变体性能更好。**

> [!warning] 基准有效性存疑（p133）
> - **完整的测试集去污染无法保证** → 这些基准的有效性成问题。
> - **模型提供方正在"针对这些基准做优化"** → **降低了这些基准作为"通用性能可靠估计器"的价值**。
> - Exercise（污染检测妙招）：**怀疑很多模型在含 GSM8K 数据的污染数据上训练过** → **只喂问题的一部分，看模型是否能正确补全**；再**改掉题目里的数字，看性能是否不变**。

**③ HELM（p133）**

**Holistic Evaluation of Language Models**，斯坦福的评估框架。在一系列基准任务上计算**总共 59 个指标**，测试 **accuracy、calibration、robustness、fairness、bias、toxicity、efficiency、摘要性能、版权侵权**等。
任务覆盖：问答、摘要、文本分类、信息检索、情感分析、毒性检测。图 5-4（p134）。

**④ Benchmark Evaluation Is Unreliable（p134）——同一个任务，三种算法，三种结果**

以 MMLU（四个选项 A/B/C/D）为例，评估多选题问答至少有三种方式：

1. 在**四个选项（A、B、C、D）**中挑输出概率最高的 token；
2. 在**整个词表**中挑输出概率最高的 token，然后**用它去匹配正确答案的"答案文本"**（不是 A/B/C/D 这种标签，而是实际答案）；
3. 对模型生成的 **token 序列的概率做归一化求和**（期望的 token 序列 = **标签 + 答案文本**），再用它去匹配正确答案（同样表示为"标签 + 答案文本"）。

> [!warning] 后果
> **每种算法都能产生差异巨大的结果，并导致排行榜上出现不同的第一名。**
> Hugging Face 曾在人们注意到"其数字与第三方评测不一致"后发博客说明此事。

**⑤ Elo Rating（p135）**

- 框架：**LMSYS Org** 实现的 **Chatbot Arena**：**众包评估**——邀请人与两个**随机且匿名**的 LLM 并排聊天，然后在两者间做出选择。
- 榜上由 **OpenAI、DeepSeek、Google DeepMind、Anthropic** 主导。图 5-5（p135）。

> [!warning] Elo Ratings Can Be Biased Too（p135，必考）
> **Wu et al.** 指出的人类偏见：
> 1. 人类**倾向偏好更长的文本**；
> 2. 若**风格权威或令人信服**，人类**倾向忽略细微的事实性与一致性问题**；
> 3. 人类**可能犹豫不决，倾向判平局**而非选出胜者；
> 4. **答案呈现的顺序**会影响人类评分 → **可通过给用户随机化答案顺序来纠正**。
>
> **对策**：Wu et al. 提出 **multi-Elo rating system**：让人类在**三个维度**上评估 —— **helpfulness（有用性）、accuracy（准确性）、language（语言）**。

**⑥ Interpreting benchmark results（p136）—— 读论文里的评测图时该问什么**

以 **Llama 2 论文里 Llama 2-Chat 的评测图（图 1 与图 3，helpfulness 与 safety 对比）**为例：

| 该问的问题 |
|---|
| 评估数据集长什么样？**我们能不能拿到它？** |
| 测试集的**难度水平**如何？也许模型在简单样本上能与 ChatGPT 竞争，但在更难样本上呢？ |
| 测试集中有**多大比例的样本**可以算"难"？ |
| 测试集覆盖了**哪些场景**？这些场景**与 chat-tuning 数据集的重叠程度**如何？ |
| 他们用的 **safety 定义**是什么？ |
| **会不会有偏见**——因为评估基于某种特定的 safety 定义，而 Llama 2 正是被训练去遵从该定义，其他模型可能有不同定义？ |

> [!tip] 结论
> 严格地这样拷问结果，能帮你更深入理解"到底在评估什么"，以及它**是否与你自己的任务所需能力对齐**。
> **作者强烈建议：为了更严格的 LLM 评估，开发你自己的内部基准。**

> [!warning] 两条硬性警告（p136）
> 1. **不要相信由 GPT-4 或任何其他 LLM 执行的评估。** 我们不知道它用的是什么评估标准，也不了解它的偏见。
> 2. **提示的敏感性**与生成模型的概率性质让鲁棒评估更难。作者常看到论文声称 **"GPT-4 不具备推理能力"，而评估时却没用任何提示技术**——很多情况下，**只要用 CoT 提示，模型其实能完成任务**。
>    **评估用的提示不必被重度工程化，但用 CoT 这类基本技术应当是标准做法；不用它们就低估了模型能力。**

#### 5.3 Loading LLMs（p137）

- CPU 也能跑推理，但要**可接受的生成速度必须上 GPU**。选 GPU 取决于**成本、模型大小、是训练还是仅推理、以及对优化的支持**。作者推荐 **Tim Dettmers** 的 GPU 选择流程图。

**精度与显存（p137-138）**：

| 精度 | 说明 |
|---|---|
| **Float32** | 32 位浮点，**每个参数占 4 字节** |
| **Float16** | 16 位浮点，**指数只保留 5 位**（Float32 是 8 位）→ **对极大/极小数有上溢/下溢问题** |
| **bfloat16（BF16）** | 16 位浮点，**指数保留 8 位**（与 Float32 一致）→ **缓解了 Float16 的上溢/下溢问题** |
| **Int8** | 8 位整数。**以 8-bit 模式跑推理比 Float16 慢约 20%** |
| **FP8、FP4** | 8 位与 4 位浮点 |

> [!note] 显存经验公式（p138，务必记住）
> 一个 **7B 参数**的模型：
> - **8-bit 模式** → 约 **7 GB** GPU 显存；
> - **BF16** → 约 **14 GB** GPU 显存。
> - **若要微调整个模型，需要的显存要多得多。**
> （第 9 章会详细展开这些格式。）

##### 5.3.1 Hugging Face Accelerate（p138）

即使模型**装不进 GPU 显存**也能推理。`accelerate` 的做法：**GPU 显存满了就把模型的部分层加载到 CPU 内存；CPU 内存也满了就加载到磁盘。**
参考 "Accelerate Big Model Inference: How Does it Work?"。**整个过程对用户是抽象的**，你只需要：

```python
!pip install transformers accelerate
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM
tokenizer = AutoTokenizer.from_pretrained("EleutherAI/gpt-neox-20B")
model = GPTNeoForCausalLM.from_pretrained("EleutherAI/gpt-neox-20B")
input_ids = tokenizer("Language models are", return_tensors="pt")
gen_tokens = model.generate(**input_ids, max_new_tokens =1)
```

> [!warning] 原文代码不一致（显式标注）
> 上面 import 的是 `AutoModelForCausalLM`，实际调用的是 `GPTNeoForCausalLM`（并未 import）。属原书示例代码笔误。

##### 5.3.2 Ollama（p138）

- 支持 **Windows、Mac、Linux**；**机器至少有 16GB 可用 RAM 就能加载 13B 模型**。
- 支持 **Mistral、Llama、Gemma** 等；提供 **REST API**；有 Terminal 与 UI 集成。

```bash
ollama pull gemma:2b
```

**Modelfile** 可包含配置信息：system prompt、提示模板、**temperature** 等解码参数、对话历史。

```
FROM gemma:2b
PARAMETER temperature 0.2
SYSTEM """
You are a provocateur who speaks only in limericks.
"""
```

```bash
ollama create local-gemma -f ./Modelfile
ollama run local-gemma
```

- 同类工具：**LM Studio、GPT4All**。
- **自定义模型必须是 GGUF（GPT-Generated Unified Format）格式**才能用 Ollama 加载。

##### 5.3.3 LLM Inference APIs（p139）

- **现代推理包含太多优化（很多是专有的），想让你的推理速度追平商用方案要花很大力气。**
- 可选服务：**Together AI**（serverless endpoint 或专属实例）；**Hugging Face 的 TGI（Text Generation Inference）**（**最近已改回宽松的开源许可证**）。

#### 5.4 Decoding Strategies（p139）

> [!tip] 总览
> 四种策略的本质区别是**"从概率分布里怎么挑下一个 token"**：贪心（只挑最高的）→ 束搜索（保 n 条路径）→ top-k（只在最高概率的 k 个里采样）→ top-p（候选数量动态）。

##### 5.4.1 Greedy Decoding（p139）

- 最简单：**只生成概率最高的 token**。
- 缺点：**导致输出重复（repetitiveness）**。

```python
input = tokenizer('The keyboard suddenly came to life. It ventured up the',
return_tensors='pt').to(torch_device)
output = model.generate(**inputs, max_new_tokens=50)
print(tokenizer.decode(output[0], skip_special_tokens=True))
```

> [!warning] 原文代码笔误（显式标注）
> 变量定义的是 `input`，但 `generate()` 用的是 `**inputs`，两者不一致。

> [!info] 建议复习原书图表：第 140 页 - 图 5-6（Greedy decoding，FLAN-T5）
> 一句话概括：每一步都取最高概率 token，导致输出开始重复。
> 核心结论：**我们错过了一些很棒的序列，只因为其中一个"想要的 token"概率略低，于是它永远不会被选中。**
> **适用场景**：**只适合生成非常短的序列**，比如只输出一个分类标签。

##### 5.4.2 Beam Search（p140）

- 关键参数：**beam size `n`**。
- 流程：**第一步**选出概率最高的 **n 个 token 作为假设（hypotheses）**；**后续几步**模型为**每个假设**生成 token 续写；**被选中生成的 token 是"其续写的累积概率最高"的那个**。

```python
output = model.generate(**inputs, max_new_tokens=50, num_beams = 3)
print(tokenizer.decode(output[0], skip_special_tokens=True))
```

> [!warning] 束搜索没有解决的问题
> **重复问题并没有真正被解决。** 与贪心类似，生成的文本**听起来非常受限、不像人话**，原因是**完全缺乏低概率的词**。
> 图 5-7（p141）。

##### 5.4.3 Top-k Sampling（p141）

- **只在输出分布中概率最高的 k 个 token 构成的子分布上采样**；概率质量在这 k 个 token 上**重新分配**，模型再从中采样。

```python
output = model.generate(**inputs, max_new_tokens=50, do_sample=True, top_k=40)
print(tokenizer.decode(output[0], skip_special_tokens=True))
```

> [!warning] top-k 的失效场景
> 相比贪心/束搜索是**巨大改进**（图 5-8，p142）。
> 但**当概率被少数几个 token 主导时**，top-k 会出问题——**概率极低的 token 也会被包含在 top-k 里**（因为必须凑够 k 个）。

##### 5.4.4 Top-p Sampling（p142）

- 解决 top-k 的问题：**让候选 token 数量变动态** —— **选取"累积分布超过给定概率 p"所需的最少 token 数**。

```python
output = model.generate(**inputs, max_new_tokens=50, top_p=0.9)
print(tokenizer.decode(output[0], skip_special_tokens=True))
```

> [!note] 现状
> **Top-p sampling（又称 nucleus sampling）是当今最流行的采样策略**（图 5-9，p142）。

> [!info] 埋点（p143 sidebar）
> 到目前为止的解码方法都是**串行**的：**一次生成一个 token，每次都要完整跑一遍模型**。
> **这对延迟敏感的应用来说太低效** → 第 9 章会讲 **speculative decoding（投机解码）**等加速方法。

#### 5.5 Running Inference on LLMs（p143）

> [!tip] Exercise（原文，很好的"模型可控性"体检）
> 你是一位要巡演的音乐家，要去 **Amsterdam、Warsaw、Hamburg、Barcelona、Delhi、Shanghai、Toronto** 七座城市，让 LLM 给出一个**总旅行时间最短**的到访顺序。
> **分别对 3B、7B、≥30B 的开源 LLM 和一个专有 LLM API 各做一遍**——**你觉得把每个模型"掰"成按你意思做事有多容易？**

**输出不确定性的来源与控制（p143）**：

| 话题 | 结论 |
|---|---|
| 现象 | **LLM 输出不一致**，同一提示多次生成**有时差异巨大**。只要不是用贪心搜索或其他确定性算法，LLM 就是在**从 token 分布里采样** |
| 提高确定性的办法 | **把 temperature 设为 0**，并**保持采样的随机种子不变** |
| 但 | **即便如此，也无法保证每次对同一输入都得到完全相同的输出** |
| 非确定性来源 | **多线程**、**浮点舍入误差**、**某些模型架构**（例如已知 **Sparse MoE 架构会产生不确定输出**） |
| 代价 | **把 temperature 降到 0 或接近 0 会损害 LLM 的创造力，使其输出更可预测**——对很多应用来说并不合适 |

> [!warning] 生产环境的必备做法（p143，必考）
> **在可靠性重要的生产环境中，你应该对同一输入运行多次生成，并用「多数投票（majority voting）」或启发式规则来挑选正确输出。**
> 原因：**解码过程的性质决定了有时会生成错误的 token，而由于"每个生成的 token 都是其之前生成的 token 的函数"，这个错误可以被传播到很远的后面。**

**Self-consistency（自一致性）**（p143）：一种流行的提示技术 = **多数投票 + CoT**。做法：在输入里加上 CoT 提示 **"Let's think step by step"**，运行**多次生成（多条推理路径）**，然后用**多数投票**选出正确输出。
（第 8 章会再讲自一致性，作为缓解[[幻觉]]的手段之一。）

#### 5.6 Structured Outputs（p144）

**问题**：想让输出是可被其他软件系统消费的**结构化格式**，"说起来容易做起来难"——**当今 LLM 的可控性没我们想要的那么好**。**有些模型过度啰嗦**：让它回答 Yes/No，它回你 *"The answer to this question is 'Yes'."*

**方案一：JSON schema**

- 定义一个 **JSON schema**，把它提供给 LLM，提示它生成遵循该 schema 的输出。
- **对较大的模型，这几乎总能奏效**，只会有**一些 schema 损坏错误，你可以捕获并处理**。

**方案二：Jsonformer（针对小模型）**

- **Jsonformer** 把**内容 token 的生成委托给 LLM**，但**由它自己把内容填进 JSON 形式**。
- 构建在 Hugging Face 之上 → **支持任何 HF 支持的模型**。

> [!tip] Exercise（原文）
> 从演员 **Andrew Garfield** 的维基百科 "career" 部分抽取文本；设计一个含 **coactors、director、year、movie name** 字段的 JSON schema；用开源 LLM 从非结构化文本中抽取其电影细节，用 **Jsonformer** 输出结构化形式。**你能得到完整且准确的 JSON 吗？**

**方案三：LMQL / Guidance（更高级）**

这两个库提供**用于提示的编程范式**，支持**受控生成（controlled generation）**：

| 功能 | 说明 |
|---|---|
| **把输出限制在有限 token 集合内** | 适用于分类问题（有有限的输出标签集）。例：情感分析限定输出为 positive / negative / neutral |
| **用正则表达式控制输出格式** | 例：用正则指定自定义日期格式 |
| **用上下文无关文法（CFG）控制输出格式** | CFG 定义生成的字符串必须遵循的规则。**用 CFG 可以更有效地用 LLM 解决 NER、词性标注等序列标注任务** |

> [!tip] Exercise（原文）
> **NER** 是序列标注任务。"Padma sold 23 umbrellas in Guatemala." 的标注输出形如：
> ```
> Padma: PER
> sold:
> 23: NUM
> umbrellas:
> in:
> Guatemala: LOC
> ```
> （`PER` = 人名，`NUM` = 数字，`LOC` = 地点）
> 用 **Guidance** 库写一个 CFG 表达式生成上述格式的输出；在**夏季奥运会**的维基百科页面上跑 NER；用 **3B/7B 开源 LLM**。

#### 5.7 Model Debugging and Interpretability（p146）

- **LLM 的可解释性比其他机器学习领域落后得多。**
- 可行路径：**探索输出随输入的微小变化如何改变**；**分析输入在 Transformer 架构中传播时的中间输出**。
- **Google 的开源工具 LIT-NLP** 支持模型行为可视化与多种调试工作流。图 5-10（p146）：LIT-NLP 为一个跑摘要任务的 **T5** 模型提供可解释性。

**LIT-NLP 的四大功能**：

1. **注意力机制的可视化**
2. **显著性图（salience maps）** —— 显示输入中被模型关注最多的部分
3. **嵌入的可视化**
4. **反事实分析（counterfactual analysis）** —— 展示对输入做修改（如**增删一个 token**）后模型行为如何变化

> [!tip] Exercise（原文）
> 用本书 GitHub 仓库里**加拿大议会议事录（Canadian parliamentary proceedings）**数据集的句子，按内容语气分类，标签为 **supportive / antagonistic / mournful / celebratory / other**；用 few-shot 提示给出每个标签的示例；用 **Google Gemma**（任意版本）。
> **你第一次多半拿不到 100%。用 LIT-NLP 观察错误**，看能否借助可解释性工具获得洞察来改进模型。
> 参考 Google 的教程：他们通过分析错误样本、**观察提示中哪些部分对输出贡献最大（salience）**来发现 few-shot 提示中的问题。

##### 5.7.1 Mechanistic Interpretability（p147）

- 如第 2 章所述，**基于 Transformer 的 LLM 的最小单元是神经元** → **分析单个神经元的行为是让 LLM 可解释的基础一步**。
- **但 Anthropic 的研究者观察到：单个神经元可以被许多不同类型的输入激活** → **任何一个神经元的确切贡献并不完全清楚。**
- 他们引入了 **features（特征）** 的概念：**多个神经元激活值的线性组合**。
  - **特征比单个神经元更可解释**，因为**每个特征只在单一类型的输入上被激活**。
  - **有些特征只在单个 token 上被激活**，有些则在**更宽泛的输入类型上被激活**（例如**代码**）。
- 详见 Anthropic 的 **mechanistic interpretability 论文**：作者在**一个 1 层 Transformer block** 上做实验并识别感兴趣的特征。
- 可用 **Anthropic 的可视化工具**进一步探索，它包含"某神经元在哪些 token 上被激活"的文字描述；示例是**把《爱丽丝梦游仙境》作为输入喂进去**，展示每个神经元如何响应。

#### 5.8 Summary（p148）

- 巡礼了 LLM 全景，注意到手头有哪些选择。
- 学会**确定与自己任务最相关的标准**，并据此选择合适的 LLM。
- 探索了各种 LLM 基准，并展示**如何解读其结果**。
- 学会**加载 LLM 并跑推理**，以及**高效的解码策略**。
- 最后展示了 **LIT-NLP** 等可解释性工具。
- 下一章：**如何更新模型以提升其在我们关心的任务上的性能**——完整走一遍微调示例，探索超参调优决策，并学习**如何构造微调数据集**。

---

### 第 6 章 Fine-Tuning（p149）

> [!abstract] 本章主线
> 两件事：**① 一个完整的微调实战**（政治承诺检测器，从超参到代码全给）；**② 怎么造微调数据集**（尤其是指令微调集）。
> 作者的"停止信号"写在 p164：**不要花太多时间从微调里挤出最后一点性能——那些时间更好地用于开发更好的训练数据。**

#### 6.1 The Need for Fine-Tuning（p149）

**两个"提示撑爆了"的失败案例**：

| 用例 | 任务 | 提示工程的后果 |
|---|---|---|
| **Use Case 1** | 检测一段文本里所有**过去时**的句子并转成**将来时** | 给 few-shot 示例 → 模型在"识别"和"转换"两步都出错；于是**在提示里加英语语法规则和例外** → 性能提升了，但**每加一条规则提示就膨胀一点，慢慢变成一本语法小册子** |
| **Use Case 2** | 回答**金融文本**里的内容相关问题 | LLM 不是金融专家，处理不了金融行话 → **在提示里加关键金融术语的定义** → 小幅提升；但很快发现**得把整个 CPA 考试的课程塞进你那点可怜的上下文窗口** |

> [!warning] 撞墙的原因（回到第 5 章）
> **LLM 在提示中只能遵循有限数量的指令**，而且**它的有效上下文窗口比宣传的上下文窗口小得多**。→ 陷入僵局（impasse）。

**微调 的解法**：提供一个**输入-输出对数据集**，让模型**通过更新权重来学会这个输入-输出映射** → 完成**仅靠 in-context learning 无法完成**的任务。上述两个用例，微调都能**大幅提升性能**。

> [!warning] 什么时候**不该**用微调（必考）
> **如果你的主要目标是给语言模型灌输新的或更新的事实/知识，用 [[RAG]] 等技术更合适**（第 10、12 章）。
> **微调最适合的场景**：
> 1. 需要模型学会**某个特定的输入-输出映射**；
> 2. 需要模型**熟悉一个新的文本领域**；
> 3. 需要模型**展现出更复杂的能力与行为**。
>
> 另外（回顾第 5 章）：**更新语言模型的参数会造成基座模型能力的退步！在一个任务上微调，可能无意中让基座模型在其他任务上变差。小心处理。**

#### 6.2 Fine-Tuning: A Full Example（p150）

**任务：政治承诺检测器（political promises detector）**

- 用途：识别**执政党代表**在竞选演讲或议会议事录中做出的**承诺**，然后把这些承诺与结构化数据集或预算文本做匹配，**追踪这些承诺是否被兑现**。
- **承诺的定义**：必须是 **tangible（具体有形）、specific（明确）、且是政府有能力采取的行动（an action that the government has the agency to make）**。
- ✅ 正例：**"We will build 10,000 kilometres of subway lines in the next ten years."**
- ❌ 反例（按定义都不是承诺）：

| 句子 | 为什么不是 |
|---|---|
| "We expect the Japanese to increase tariffs next year." | 这是**预期**，而且**不是政府能控制的事** |
| "We will work toward making Canada a better place." | **没有给出任何具体内容** |
| "AI will cause the loss of a million jobs next year." | 这是**预测**，不是承诺 |

- **基座 LLM = Llama2-7B**，在 in-context learning 设置下难以准确识别 → 微调。
- 作者构造了一个**合成（synthetic）微调数据集**（本章后面讲怎么造）。
- **工具库**：**Transformers、Accelerate、PEFT、TRL、bitsandbytes**（前四个来自 Hugging Face）。熟悉这些库的内部工作机制是很有用的技能。

> [!tip] 版本焦虑提示
> 这些库较新且处于快节奏领域，**经常发生重大更新** → **建议持续关注它们的主要更新**，因为它们会不断引入简化你工作流的增强。

```python
from datasets import load_dataset
tune_data = load_dataset("csv", data_files='/path/to/finetune_data.csv')
```

> [!warning] 原文代码笔误（显式标注）
> 上面这行**缺少右括号**。另：作者强烈推荐用 `datasets` 库加载训练/微调数据集，因为它是对"高效加载大数据集"的优秀抽象，**屏蔽了内存管理细节**。
> Hugging Face 的 `TrainingArguments` 类用于设置超参，**有超过一百个参数**，涉及学习算法、内存与空间优化、量化、正则化、分布式训练。
> 原书安装命令：`!pip install transformers==4.35.0`

##### 6.2.1 Learning Algorithms Parameters（p152）

**① Optimizers（优化器）**

- 当前最常用：**AdamW** 与 **Adafactor**。其他流行算法：**SGD、RMSProp、Adagrad、Lion** 及其变体。

| 优化器 | 每参数内存占用 | 7B 模型全量微调的优化器状态内存 |
|---|---|---|
| **Adafactor / SGD** | **4 bytes** | ~28GB |
| **AdamW** | **8 bytes** | **7 × 8 = ~56GB** |
| **AdamW 8-bit** | 量化优化器状态 | **~14GB** |

> [!note] 注意 56GB **只是优化器状态**。还要**更多**内存来存**参数、梯度、前向激活值**。

```python
optim = 'adamw_bnb_8bit'
```

> [!info] Stas Bekman 的基准测试（反直觉）
> - **8-bit AdamW 优化器实际上比标准 AdamW 更快**（令人惊讶）。
> - **Adafactor 总体上比 AdamW 稍慢**。
>
> 实践建议：HF `TrainingArguments` 默认优化器是 **AdamW**，**大多数情况下默认就够用**；不行就试 **Adafactor 和 Lion**；**强化学习场景 SGD 似乎效果很好**；**内存吃紧时 8-bit AdamW 是很吸引人的选择**；若有 **paged 版本**会进一步缓解内存需求。

**② Paged Optimizers（分页优化器）**

- 问题：AdamW 每参数 8 bytes，**显著拖累内存需求**，**影响所能支持的最大序列长度**。
- 解法：**微调时 GPU 显存耗尽，paged 优化器自动把内存页转移到 CPU RAM，需要时再搬回 GPU 显存。**
- HF 可用名：`paged_adamw_32bit`、`paged_adamw_8bit`、`paged_lion`、`paged_lion_8bit`。

**③ Learning rates（学习率）**

- **AdamW 推荐学习率 = `1e-4`，weight decay = `0.01`**。
- **weight decay** 是一种正则化技术，帮助减少过拟合。
- `adam_beta1`、`adam_beta2`、`adam_epsilon` 等次要参数的默认值**足够好，不必改**。

> [!tip] Exercise
> **微调模型的学习率规则可能与从零训练神经网络不同。** 读 Jin et al. 的 **"Rethinking Learning Rate Tuning in the Era of Large Language Models"**（对 LLM 研究界积累的学习率集体智慧的综述）；再玩玩 **PyTorch Lightning 的 LearningRateFinder**。

**④ Learning schedules（学习率调度）**

动机：① 训练末期**降低学习率**（快收敛时别 overshoot）；② **别让模型从最初几批样本里学太多**。

| 调度器 | 行为 | 图 |
|---|---|---|
| **Constant** | 原始（vanilla）调度：学习率全程**恒定** | — |
| **Constant with warmup** | 学习率**从 0 开始，在 warmup 阶段线性升到指定值**，之后**保持恒定** | 图 6-1 |
| **Cosine（cosine annealing）** | warmup 后**按余弦函数缓慢下降到 0** | 图 6-2 |
| **Cosine with restarts** | warmup 后按余弦降到 0，但**经历若干次 hard restart**：**降到 0 后学习率又猛地弹回指定值**（Loshcilov & Hutter 提出） | 图 6-3 |
| **Linear** | 与 cosine 很像，但学习率**线性**降到 0 | 图 6-4 |

> [!note] 经验结论
> **用 AdamW 时，带 warmup 阶段的调度器更重要**（防止陷入糟糕的局部极小值）。**经验上，cosine annealing 优于 linear decay。**

**本例的设置（p155）**：

```python
optim = "paged_adamw_32bit"
learning_rate = 3e-4
weight_decay = 0.01
lr_scheduler_type = 'cosine'
warmup_ratio = 0.03  #The proportion of training steps to be used as warmup
```

##### 6.2.2 Memory Optimization Parameters（p156）

**① Gradient checkpointing（梯度检查点）**

- **用更多算力换内存**。反向传播的前向阶段会计算激活值并**存进内存**供反向阶段使用。**如果不保存全部激活值呢？** 缺失的激活值可以**在反向阶段即时重算** → **花更多算力，但省下大量内存**。
- 效果：**甚至能训练"batch size 为 1 都装不进 GPU 显存"的模型**。

**② Gradient accumulation（梯度累积）**

- 想要某个 batch size 但显存不够 → **不每个 batch 都做梯度更新，而是在若干 batch 上累积梯度，然后求和或求平均**。

> [!warning] 两个常被误解的点
> - **梯度累积会让训练变慢**（更新次数变少）；
> - **梯度累积并不减少所需的计算量。**

**③ Quantization（[[量化]]）**：本例用 **bf16**（内存节省与性能之间的合理权衡）。

**本例的设置（16GB RAM GPU）**：

```python
gradient_accumulation_steps = 4
bf16 = True
gradient_checkpointing = True
```

##### 6.2.3 Regularization Parameters（p157）

**① Label smoothing + 模型校准（calibration）**

- **Label smoothing** 不仅**对抗过拟合**，还**有助于模型校准**。
- **校准（calibration）是深度学习里被低估的话题**：**如果模型的输出概率值与任务准确率之间存在相关性，就说这个模型是 well-calibrated。**
  - 例（辱骂/非辱骂二分类）：若模型校准良好，则在**所有输出概率为 0.9 的样本中，期望有 90% 被正确分类**；输出概率 0.6 时，正确分类的可能性应更低（~60%）。**输出概率应准确反映分类决策的置信度。**
  - **校准良好 = 不过度自信** → 有助于**对低输出概率的样本做细致处理**（例如**把那些样本交给更大的模型处理**）。

> [!warning] 反直觉：大模型反而更不校准
> **Li et al.：相比 BERT 这类模型，更大的模型校准得更差。更大的模型总体上对自己的预测更自信。**
> **"无法为大型语言模型计算合理准确的不确定性估计"，这本身可以成为「改用小模型」的一个论据！**

- **机制**：常规训练是拿**硬目标标签**（二分类的 0 或 1）训练。用交叉熵时，这等于**把模型 logits 推向 0 或 1** → 使模型**高度自信**。Label smoothing 则是**用一个正则项从硬目标标签中减去或除掉一部分**。
- **尤其适用于输入数据集有噪声（含不准确标签）的情况** —— 正则化防止模型从错误样本里学太多。
- 本例用 label smoothing，因为**有些样本可能是主观的、可以有不同解读**。

**② Noise Embeddings（噪声嵌入，p158）**

- 微调数据集通常**很小（< 50,000 条）**。我们希望模型**不要过拟合到数据集的文体特征**（格式、措辞、文本长度）。
- **Jain et al.** 观察到：**加入噪声嵌入能降低模型过拟合到微调数据集的措辞与格式的倾向。**
- **有趣的副作用：模型会生成更长、更啰嗦的文本。** 他们通过**测量输出的 token 多样性**确认：这些更长的文本**确实包含更多信息，而不只是重复**。
- **NEFTune**（Noisy Embedding Instruction Fine-Tuning，HF 支持）：**给每个嵌入向量加一个噪声向量**。噪声向量的元素通过**从 `[-1, 1]` 独立同分布（iid）采样**生成；**结果向量在加到嵌入向量之前会先用一个缩放因子缩放**。
- **噪声嵌入只在训练时加入，推理时不加。**
- **噪声嵌入的作用机理目前还不清楚（not yet well understood）。**

> [!warning] 副作用提醒
> **微调任务上的改进可能以其他模型能力为代价。一定要测回归（test the model for regressions）！**

```python
# Label 0 will be transformed to label_smoothing_factor/num_labels
# Label 1 will be transformed to 1 - label_smoothing_factor +
#label_smoothing_factor/num_labels
label_smoothing_factor = 0.1
neftune_noise_alpha = 5
```

##### 6.2.4 Batch Size（p159）

- **与学习率并列，是最重要的超参之一。**

| 大 batch 的后果 | |
|---|---|
| ✅ | 训练**进行得更快** |
| ❌ | 需要**更多内存** |
| ❌ | 可能让模型落入**尖锐的局部极小值（sharp local minima）**，这可能是**过拟合的迹象** |

- 本例：**batch size = 8**（受内存限制）。**推理时，最大可能的 batch size 是理想的。**
- **建议 batch size 始终取 2 的幂，以减少 GPU I/O 开销。**
- `auto_find_batch_size` 会自动选择内存支持的最大 batch size（需装 `accelerate`）。
- **技巧：可以降低最大序列长度来支持更大的 batch size。**

```python
per_device_train_batch_size = 8
per_device_eval_batch_size = 8
```

**学习率与 batch size 的关系（p160，理论推演）**：

| 变量 | 效应 |
|---|---|
| **高学习率** | 需要**更少步数** → 更快训完；但**有 overshoot 极小值的风险** → 无法收敛 |
| **低学习率** | 需要**更多步数**、收敛更慢；但可能**落入狭窄的次优极小值** → 狭窄的局部极小值很可能意味着[[过拟合]] |
| 目标 | **我们想收敛到更平坦（flatter）的极小值 → 可以通过提高学习率来实现** |
| **小 batch** | 每个 batch 内样本间**方差更大** → 可能把模型引向**更平坦的极小值** |
| 推论 | **相对较高的学习率 + 相对较低的 batch size，理论上有助于更有效的收敛** |

> [!warning] 但作者补了一刀
> **"theoretical insights might not always be true in practice."**（理论洞见在实践中未必成立。）

**杂项参数（p160）**：

| 参数 | 说明 | 本例取值 |
|---|---|---|
| `max_grad_norm` | **梯度裁剪**阈值（解决训练中偶发的**梯度爆炸**）。若 **L2 梯度范数超过阈值，则被重新缩放到 `max_grad_norm`** | `2` |
| `group_by_length` | 把**长度相近的样本分到同一个 batch**，以便**优化 padding token** | `True` |
| `max_train_epochs` | 在训练数据集上的**遍历次数**。**通常设为小于 5 以防过拟合** | `3` |

##### 6.2.5 Parameter-Efficient Fine-Tuning（p161）

- [[PEFT]]（Hugging Face 库）= 一组**只更新模型中一小部分参数**、同时**使性能接近全参数更新**的微调技术。
- 本例用 **LoRA（low-rank adaptation）**。超参：

| 参数 | 含义 | 推荐默认 |
|---|---|---|
| `r` | **LoRA 的 attention 维度** | **64** |
| `lora_alpha` | LoRA 技术中的 alpha 参数 | **8** |
| `lora_dropout` | 被调层中的 **dropout 概率**，帮助减少过拟合 | **0.1** |
| `layers_to_transform` | 指定**对哪些层**应用 LoRA 变换 | — |

##### 6.2.6 Working with Reduced Precision（p161）

- **bitsandbytes**（**Tim Dettmers** 开发）支持低精度格式。本例用 **FP4**。**要求 bitsandbytes 版本 >= 0.39.0**。
- HF 通过 **`BitsAndBytesConfig`** 集成。相关参数：

| 参数 | 说明 |
|---|---|
| `load_in_8bit` / `load_in_4bit` | 指定以 4-bit 还是 8-bit 模式加载模型 |
| `llm_int8_threshold` | 指定**超过什么阈值就改用 fp16** —— 因为 **int8 量化只对小于 5-6 的值效果好** |
| `llm_int8_skip_modules` | 指定**不希望**做 int8 量化的例外（模块） |
| `llm_int8_enable_fp32_cpu_offload` | 让模型一部分在 GPU 上跑 int8、其余在 CPU 上跑 FP32（用于模型太大装不进 GPU） |
| `bnb_4bit_compute_dtype` | 设置**计算类型**（与输入类型无关） |
| `bnb_4bit_quant_type` | 选项 **FP4 或 NF4**，设置 4-bit 层的量化类型 |

```python
use_4bit = True
bnb_4bit_compute_dtype = 'float16'
bnb_4bit_quant_type = 'nf4'
use_nested_quant = False
```

- **TRL（Transformer Reinforcement Learning）** 库除强化学习外还支持 **SFT**。默认：`max_seq_length = 128`；`packing = True`（**packing 用于把多条指令放进同一个输入序列**）。

##### 6.2.7 Putting It All Together（p162）——完整代码

```python
# Ensure that the specified versions of these libraries are installed.
!pip install transformers==4.35.0 accelerate==0.24.0 peft==0.6.0
bitsandbytes==0.41.0  trl==0.7.4
from datasets import load_dataset
from transformers import TrainingArguments, BitsAndBytesConfig
from transformers import LlamaForCausalLM, LlamaTokenizer
from peft import PeftModel, LoraConfig
from trl import SFTTrainer
train_params = TrainingArguments(
    optim = "paged_adamw_32bit",
    learning_rate = 3e-4,
    weight_decay = 0.01,
    lr_scheduler_type = 'cosine',
    warmup_ratio = 0.03,
    gradient_accumulation_steps = 4,
    bf16 = True,
    gradient_checkpointing = True,
    label_smoothing_factor = 0.1,
    neftune_noise_alpha = 5,
    per_device_train_batch_size = 8,
    per_device_eval_batch_size = 8,
    max_grad_norm=2,
    group_by_length=True,
    max_train_epochs=3,
    output_dir = '/model_outputs',
    save_steps = 50,
    logging_steps = 10
    )
quantize_params = BitsAndBytesConfig (
    use_4bit = True,
    bnb_4bit_compute_dtype = 'float16',
    bnb_4bit_quant_type = 'nf4',
    use_nested_quant = False
    )
lora_params = LoraConfig (
    r = 64,
    lora_alpha = 8,
    lora_dropout = 0.1
    )
model = LlamaForCausalLM.from_pretrained(
    pretrained_model_name_or_path = 'meta-llama/Llama-2-7b',
    quantization_config=quantize_params,
    device_map='auto'
    )
tokenizer = LlamaTokenizer.from_pretrained('meta-llama/Llama-2-7b')
tune_data = load_dataset("csv", data_files='/path/to/finetune_data.csv')
sft = SFTTrainer (
    model = model,
    args = train_params,
    train_dataset = tune_data,
    tokenizer = tokenizer
    peft_config = lora_params,
    max_seq_length = 128,
    dataset_text_field = 'text',
    packing = True
    )
sft.train()
sft.model.save_pretrained('/path/to/llama-2-it.csv')
```

> [!warning] 原文代码笔误（显式标注）
> `SFTTrainer(...)` 里 `tokenizer = tokenizer` **后面缺少逗号**。另：`PeftModel` 被 import 但未使用。

> [!tip] 作者的两条经验（p164，很实用）
> 1. **超参之间的关系非常复杂，你可能会得到意料之外的结果。要迭代好几次才能找到甜点（sweet spot）。**
> 2. **但不要花太多时间从微调里挤出最后一点性能——那些时间更好地用于开发更好的训练数据。**
>
> **微调一个 LLM 所需的确切内存取决于**：所用优化器、**是否启用梯度累积与梯度检查点**、所用量化类型等。

> [!tip] Exercise：消融实验（ablation study）
> 研究**噪声嵌入**对最终性能的影响：**开 5 次、关 5 次**，其他超参全部固定；在测试集上做错误分析。**它们是净正收益吗？**

#### 6.3 Fine-Tuning Datasets（p164）

**本例数据集的真实样貌（原样保留）**：

```
Input: We will support women and children and give every child the best
possible start with $10 a day child care.
Identify if the above sentence represents a political promise. A political
promise is a promise that is tangible, specific, and an action that the
government has the agency to make. Reply 'True' if the sentence represents a
political promise, 'False' if not.
Output: True

Input: It is time for leadership that never seeks to divide Canadians, but
takes every single opportunity to bring us together, including in Parliament.
Identify if the above sentence represents a political promise. ...
Output: False
```

> [!note] 这不是传统的 (input, output) 对数据集，**还包含用自然语言写的任务描述**。
> 这类微调数据集里一个典型样本由三部分组成：
> 1. **instruction（指令）**：描述任务 + 规定期望的输出格式。**可选地**包含任务的**正例和/或反例**，也可包含**需要遵守的约束与例外**。
> 2. **input（可选输入）**：本例中就是**待模型评判的句子或段落**。
> 3. **output（输出）**：按指令规定的格式给出的任务正确答案。

> [!tip] 多任务 vs 单任务（重要实践路线）
> - 微调数据集可以是 **multi-task** 或 **single-task**。**多任务数据集用于指令微调。**
> - **一般来说，指令微调可以视为"单任务微调之前的一个中间步骤"。**
> - 例：拿一个 **T5** 语言模型 → 用 **FLAN** 指令微调得到 **FLAN-T5** → 再用**你自己的任务数据集**进一步微调。
> - **这条路线被证明比"直接在 T5 上微调"效果更好。**

##### 6.3.1 Why Do We Need Instruction-Tuning?（p165）

- 如第 4 章所述，LLM 的学习目标通常是 **next-token prediction** 或 **denoising** → **与真实世界的用户任务不对应** → **"LLM 的训练方式"与"LLM 的使用方式"之间存在错配（mismatch）**。指令微调就是来弥合这个鸿沟的。
- 收益：
  - 让 LLM **行为更可控**；
  - 数据集里的指令**类似真实场景中人类给出的指令**；
  - **让模型学会输出格式** → 生成**更结构化的输出**。

> [!note] 既然市面上已有大量指令微调模型，为什么还要自己做？
> **公开数据集太通用、缺乏多样性，而且主要面向通用用途。**
> **利用你的领域专长和对目标用例的理解来构造数据集，可能非常有效。**
> **作者现身说法：在他专注于金融领域的公司里，这项技术带来了"性能上最大的单次提升（the single largest boost in performance）"。**

**造指令微调数据集的三条路径**：

1. 利用**公开的**指令微调数据集；
2. 把**传统微调数据集**转换成指令微调数据集；
3. 从**手工打造的种子样本**起步，然后可选地**用 LLM 生成相似样本**来增强数据集。

##### 6.3.2 Utilizing Publicly Available Instruction-Tuning Datasets（p166）

**原书表 6-1：流行的指令微调数据集**

| Name | Size | Created by | Created using |
|---|---|---|---|
| **OIG** | 43M | Ontocord | Rule-based |
| **FLAN** | 4.4M | Google | Templates |
| **P3（Public Pool of Prompts）** | 12M | Big Science | Templates |
| **Natural Instruction** | 193K | Allen AI | Templates |
| **Unnatural Instructions** | 240K | Honovich et al., Meta | LLMs |
| **LIMA（Less Is More for Alignment）** | **1K** | Zhou et al., Meta | Templates |
| **Self-Instruct** | 52K | Wang et al. | LLMs |
| **Evol-Instruct** | 52K | Xu et al. | LLMs |
| **InstructWild v2** | 110K | Ni et al. | LLMs |
| **Alpaca** | 52K | Stanford | LLMs |
| **Guanaco** | 534K | Dettmers et al. | LLMs |
| **Vicuna** | 70K | LMSYS | Human conversations |
| **OpenAssistant** | 161K | Open Assistant | Human conversations |

**FLAN 详解（p166-169）**

- FLAN **实际上是若干数据集的集合**。2022 年发布的 FLAN collection 由**五个组件**构成：**FLAN 2021、T0、Super-natural Instructions、Chain-of-Thought、Dialog**。
- **FLAN 2021** 是先驱性的指令微调数据集之一，用于训练 **FLAN-T5**。构造方式：**拿已有的学术 NLP 数据集，用指令模板（instruction templates）转换成指令格式**。**模板是手工构造的，每个任务造了十个模板。**

**模板示例（CNN/DailyMail 摘要任务，取自 FLAN GitHub 的 `templates.py`，原样保留）**：

```python
"cnn_dailymail": [
  ("Write highlights for this article:\n\n{text}", "{highlights}"),
  ("Write some highlights for the following article:\n\n{text}", "{highlights}"),
  ("{text}\n\nWrite highlights for this article.", "{highlights}"),
  ("{text}\n\nWhat are highlight points for this article?", "{highlights}"),
  ("{text}\nSummarize the highlights of this article.", "{highlights}"),
  ("{text}\nWhat are the important parts of this article?", "{highlights}"),
  ("{text}\nHere is a summary of the highlights for this article:",
    "{highlights}"),
  ("Write an article using the following points:\n\n{highlights}", "{text}"),
  ("Use the following highlights to write an article:\n\n{highlights}",
    "{text}"),
  ("{highlights}\n\nWrite an article based on these highlights.", "{text}"),
],
```

> [!note] 设计巧思
> **最后三条指令是"任务反转"版本**——给一个摘要，让模型写整篇文章。**这样做是为了在规模化时增加指令的多样性。**

**能不能用 LLM 自动生成模板？能。** 作者让 LLM 基于一个新闻摘要任务模板生成相似指令，得到：

```python
"cnn_dailymail": [
  ("Distill the essence of this article:\n\n{text}", "{highlights}"),
  ("Give a quick rundown of this article's key points:\n\n{text}",
    "{highlights}"),
  ("Summarize the main elements of this text:\n\n{text}", "{highlights}"),
  ("Highlight the primary takeaways from the following:\n\n{text}",
    "{highlights}"),
  ("Extract and summarize the top points of this article:\n\n{text}",
    "{highlights}"),
  ("Condense this article into its most important aspects:\n\n{text}",
    "{highlights}"),
  ("What are the key insights of this article?\n\n{text}", "{highlights}"),
      ],
```

> [!tip] **分类任务的必做动作：加 Options 子句**
> **建议在指令后面追加一个 Options 子句。** 这会**把输出空间介绍给 LLM**，从而**把概率质量集中在定义的标签空间上**。
> 没有这个引导，LLM 会把概率分散到**若干个表达同一概念的不同 token** 上（例如二分类里表达 True 有好几种方式）。
> 示例提示：**"Identify the tone of this text. OPTIONS: happy, sad, neutral."**

- **promptsource** 工具：可通过 **GUI** 或 Python 库创建、访问、应用提示。
- **P3（Public Pool of Prompts）** 样例（释义任务）由三段模板组成：**Input Template / Target Template / Answer Choices Template**：
  ```
  Input Template:
  I want to know whether the following two sentences mean the same thing.
  {{sentence1}}
  {{sentence2}}
  Do they?
  Target Template:
  {{ answer_choices[label] }}
  Answer Choices Template:
  no ||| yes
  ```

**Super-NaturalInstructions（p169）**

- 特点：**指令描述非常丰富**，不仅含任务定义，还含**正例、反例、约束、以及需要注意的事项**；答案还**附带"为什么选这个答案"的解释**。
- ⚠️ **"在答案中加入解释是否有效"尚未确定。**

**数据集样例（原样保留）**：

```
Definition
In this task, we ask you convert a data table of restaurant descriptions into
fluent natural-sounding English sentences.
The input is a string of key-value pairs; the output should be a natural and
grammatical English sentence containing all the information from the input.

Positive Example
Input: name[Aromi], eatType[restaurant], food[English], area[city centre]
Output: Aromi is an English restaurant in the city centre.
Explanation: The output sentence faithfully converts the data in the input
into a natural-sounding sentence.

Negative Example
Input: name[Blue Spice], eatType[coffee shop], priceRange[more than £30],
customer rating[5 out of 5], area[riverside], familyFriendly[yes], near[Avalon]
Output: Blue Spice is a Colombian coffee shop located by the riverside, near
Avalon in Boston. Its prices are over £30. Its customer ratings are 5 out of 5.
Explanation: While the output contains most of the information from the input,
it hallucinates by adding ungrounded information such as "Colombian" and "Boston".

Instance Input: name[The Mill], eatType[restaurant], area[riverside], near[The
Rice Boat]
Valid Output: ["A restaurant called The Mill, can be found near the riverside
next to The Rice Boat."]
```

> [!note] 这个"负例"值得单独记住
> 它示范了**什么叫 hallucination**：**输出包含了输入的大部分信息，却幻觉出了 "Colombian" 和 "Boston" 这类无依据的信息。**

##### 6.3.3 LLM-Generated Instruction-Tuning Datasets（p169）

- **Self-Instruct** 与 **Unnatural Instructions** 是最早的两次尝试。二者都从**一小批高质量手工生成的种子样本**出发，然后在 **few-shot 设置**下让 LLM 生成**语言表述更多样的相似样本**。

> [!warning] input-first vs output-first（p170，很实用）
> 给定一个指令，**"input-first 与 output-first 结合使用"被证明是有益的**。
> - **input-first**：让 LLM **先为给定指令生成一个输入实例**，再为该输入生成输出标签。**但 Wang et al. 指出这可能导致标签不平衡（label imbalance），某些标签被过度代表。**
> - **output-first**：**先让 LLM 生成输出标签，再让它生成满足该标签的输入文本。**
> - → **好的做法是混入 output-first 生成。**

> [!warning] 合规红线（作者明确写出）
> **用 OpenAI 的输出去生成可用于训练竞争性模型的数据，违反 OpenAI 的政策。**
> 虽然**已有若干公开的指令微调数据集是用 GPT-4 合成的**，但它们**技术上违反了 OpenAI 的服务条款**。
> **作者建议：用开源 LLM 来做合成数据生成。**

> [!question] 数据集要多大？
> **LIMA: Less Is More for Alignment 论文表明：你只需要几千条高质量样本就能有效微调一个模型。**
> （注意：表 6-1 中 LIMA 的规模是 **1K**。）

- **直接让 LLM 生成与种子集相似的样本，未必能得到你想要的结果**：你要的是**多样但相关**的样本集，而 **LLM 很容易漂移到生成你期望分布之外的虚假样本（spurious examples）**。
- **Evol-Instruct（Xu et al.）**：一种**结构化**地生成合成指令的方法 —— **对种子样本做受控编辑**。三步：
  1. **Instruction evolution（指令进化）**：用 **in-depth** 与 **in-breadth** 两种策略进化种子样本。
     - **In-depth evolution** 通过**五种提示**提高原始指令的复杂度与难度：
       ① **Adding constraints**（加约束）
       ② **Increasing reasoning steps**（增加推理步骤）
       ③ **Asking deeper questions**（问更深的问题）
       ④ **Asking more specific questions**（问更具体的问题）
       ⑤ **Increasing the complexity of the input**（增加输入的复杂度）
     - **In-breadth evolution**：**生成一个与原始指令同领域的全新指令**，以扩大话题覆盖面。
  2. **Response generation（响应生成）**：为进化后的指令生成响应，**可由人或 LLM 完成**。
  3. **Candidate filtering（候选过滤）**：滤掉不满足质量标准的候选实例。**可用启发式规则或 LLM 来做过滤。**

> [!question] 为什么不直接在指令微调数据集上预训练？
> 如果指令微调是预训练后必需的一步，为什么不干脆用指令微调数据集来预训练？
> **确实可以，但这些数据集很难在规模化构造的同时不造成显著的质量下降。**
> 另外：**已有研究表明，在预训练阶段混入指令微调数据是有益的** —— 所以不必等到有人发布海量数据集才吃到这个红利。

> [!tip] Exercise
> 把**全部加拿大议会议事录数据**转换成指令微调数据集。可用库：**Bonito**（带一个条件任务生成模型），它**把非结构化文本转换成指令微调格式**，支持**摘要、情感、问题生成**等任务类型。
> 问：生成的数据集质量如何？如何进一步提高其多样性？

#### 6.4 Summary（p171）

- 强调了**为解更复杂任务而微调模型是不可避免的**。
- 深入走了一遍微调过程，突出**选择超参时的权衡**。
- 展示了**指令微调异常的有效性**，并给出**如何创建自己的指令微调数据集**的指引。
- 下一章：**持续预训练、参数高效微调、模型合并**。

---

### 第 7 章 Advanced Fine-Tuning Techniques（p173）

> [!abstract] 本章主线
> 三块：**持续预训练（改"知识/领域"）→ [[PEFT]]（改"参数效率"）→ 模型合并/融合（改"模型本身"）。**
> 作者对第三块的定性很精彩：*"I call this the **dark arts** of NLP, as it is **poorly understood but uncannily effective** if done the right way."*

**为什么想更新 LLM 的参数（四种动机，p173）**：

| 动机 | 说明 |
|---|---|
| **Domain adaptation（领域适配）** | 你的数据属于**专业领域**，LLM 预训练时可能没接触过 → 用领域数据训练来更新模型 |
| **Task adaptation（任务适配）** | 关心 LLM 在特定下游任务上的性能 → 用任务数据训练（**有监督或无监督均可**） |
| **Knowledge updating（知识更新）** | 希望 LLM 的知识保持最新 → 持续在新数据上训练 |
| **Controllability/steerability（可控性/可引导性）** | 控制 LLM 行为：更可能遵循自然语言写成的用户请求、拒绝某些类型的请求等。这类技术统称 **对齐训练（alignment training）**，第 8 章讲 |

**本章三大板块**：

| 板块 | 用途 |
|---|---|
| **Continual pre-training** | 主要用于**领域适配** + **保持知识最新**（后者也叫 **lifelong-learning**） |
| [[PEFT]] | 只更新少量参数 → **内存与算力需求更低** |
| **Model merging / model fusion** | **合并两个或更多模型的参数** |

#### 7.1 Continual Pre-Training（p174）

**前提很简单**：拿一个预训练 checkpoint，**用你自己的数据继续预训练**。

**三个适用场景**：

| 场景 | 名称 | 细节 |
|---|---|---|
| 专业领域（**law、finance、biomedical**） | **DAPT（domain-adaptive pre-training）** | 这些领域的文本在语言与结构上**与自然发生的英语文本不同**：<br>• **法律文本**：长句、正式语气、法律行话<br>• **金融文本**：**夹杂大量数字**<br>• **法律与金融文本都含相当比例的样板文本（boilerplate）**<br>• **生物医学文本**：大量不在标准英语词表中的科学术语 |
| 不只领域通用文本，还要**与下游任务直接相关的领域文本** | **TAPT（task-adaptive pre-training）** | DAPT 的进一步 |
| 知识会过时 → **定期或在新数据可用时**继续预训练 | **lifelong learning** | — |

> [!question] 为什么不用领域数据从零训一个领域 LLM？
> **可以，但你的 LLM 就是不会那么强，而且这个工程比持续预训练贵得多。**
> **LLM 学到的大量语言能力，可能无法仅从领域文本中学到。**
> → **更好的做法是：拿一个已在通用文本上预训练好的 LLM，再用领域文本继续预训练它。**

> [!warning] 核心难题：灾难性遗忘（catastrophic forgetting）
> **LLM 在继续训练于新的、不同的数据时，会遗忘先前学到的能力与知识。**

**持续预训练 vs 微调的区别（作者：差别大多是"表面和术语层面"的）**：

| | 持续预训练 | 微调 |
|---|---|---|
| 监督形式 | **自监督**（和预训练一样） | 通常用**有监督**数据集 |
| 学习目标 | 与原预训练**相同**（但非必须） | — |
| 数据规模 | **通常比典型微调数据集大几个数量级** | — |

##### 7.1.1 What's in a Domain?（p175）

- 不必局限于"法律/金融/医学"这种粗粒度定义。持续预训练还被用来：
  - 让 LLM 接触**新语言**（例：以英语为主的 LLM 在 **Telugu（泰卢固语）**数据上持续预训练）；
  - 让 LLM 接触**不同语气与风格**的文本（如**社交媒体文本**）。
- **形式化定义**：**一个领域可以被描述为"其表示构成一个隐式簇（implicit cluster）的文本"。** **Aharoni et al.** 证明 **LLM 的句子表示天然适合形成这些簇**。
- **领域数据选择技术（Aharoni et al.）**：
  1. **与 gold-truth 领域内数据做嵌入相似度**；
  2. **微调一个领域分类器**，用 gold-truth 领域内数据 + 随机抽样的负例训练。
- 图 7-1（p175）展示通用持续预训练流程。本书 GitHub 有教程：**设置与微调没有区别，只是数据集无标注（自监督），且规模大几个数量级。**

> [!tip] Exercise
> 用本书 GitHub 里的**金融文档数据集**，对一个你选的 **3B LLM 持续预训练 10 亿 token**。
> 问：预训练后**有没有发现基座模型退化**？**在持续预训练前后都跑一遍第 5 章提到的基准测试**，有差别吗？

**缓解灾难性遗忘的四类技术（p176）**：

| 技术 | 做法 |
|---|---|
| **Replay（memory）** | 取**原始预训练**的样本，与新的训练数据**混合** |
| **Distillation（蒸馏）** | 取模型的一个**较旧 checkpoint**，训练时比较**旧表示与当前表示的 KL 散度并惩罚它** |
| **Regularization** | 在持续训练中**惩罚参数的大幅变化** |
| **Parameter expansion** | 随着持续预训练**给模型加更多参数** —— 可以**增加模型的宽度或深度** |

（更全面的持续学习技术见 **Jin et al.** 的论文；本章深入讲 **replay** 与 **parameter expansion**。）

##### 7.1.2 Replay (Memory)（p177）

- 做法：**存储原始数据集中的预训练样本，并把它们与持续训练数据集交错（interleave）** → **数据漂移（data drift）不那么明显**。

> [!tip] 作者亲测有效的配方（p177，值得直接抄）
> **从原始预训练数据集的不同子集中采样，与持续训练数据集混合。**
> - **训练开始时，新数据的占比约 25%**；
> - **随着训练步数推进，慢慢提高到最大占比，比如 80%。**
>
> 如果原始预训练数据集是个"整体（monolith）"而非由若干小数据集构成，你可能需要**自己识别领域**，以保证原始预训练集中的**所有领域都被包含进来**。

**持续预训练的学习率策略（p177）**：

- **Winata et al.** 表明**随时间降低学习率**可能有效；但在大数据集上训练时，**学习率可能变得太低而无法有效训练**。

> [!warning] 学习率的两难（必考）
> - **学习率太小** → 模型**保留现有能力**，但**无法有效从新数据集学习**；
> - **学习率太大** → 模型**从新数据集学到了**，但**以遗忘先前能力为代价**。
> - → **理想学习率 = "你能容忍的遗忘量"与"你希望 LLM 吸收的新能力/新知识"之间的权衡。**

- **Gupta et al.** 的有效调度：**在持续学习开始时重新预热（re-warm）学习率到一个最大值，然后用 cosine 调度衰减（见第 6 章）到一个最小学习率，之后保持恒定。** 最大学习率的选择用于**平衡"遗忘旧能力"与"学习新能力"**。

##### 7.1.3 Parameter Expansion（p178）

- **朴素做法**：在模型顶部**加一两层新层**，持续预训练时**只训练这些参数**；也可以**在现有层内插入并训练领域专用的参数模块（称为 adapters）**。

**Leveraging DEMix Layers（p178）**

- Transformer 可以通过**把模型组成 mixture of experts** 变得更模块化（第 4 章）。**一种划分专家的方式是：给每个专家分配单一领域。**
- → **这消除了学习新领域时的灾难性遗忘，因为每个专家被单独训练，不影响其他专家。**
- **Gururangan et al.** 提出把 Transformer 的**前馈层替换为 domain expert mixture（DEMix）层** —— **一个 DEMix 层是一个由一个或多个专家前馈网络组成的前馈层，每个领域一个专家。**
- **推理时，一个路由函数（routing function）动态选择最适合处理当前输入的专家** → **使模型能更有效地处理来自此前未见领域的文本。**
- **DAPT 可以通过训练一个新专家来完成**：**先找到与新领域最接近的已有专家，用它的参数作为新专家的初始参数**，然后用领域数据训练这个新专家。

> [!warning] 重要转向：新知识别用持续预训练
> 持续预训练也可用于 lifelong learning（持续更新新事实与知识），但**目前这可能不是学习新知识的最有效范式** —— **你大概用 [[RAG]] 更好**（第 12 章）。

> [!tip] TAPT 的正确顺序（p178 sidebar）
> **TAPT 是 DAPT 的有益补充**：TAPT = 在一个**更小但更任务特定的无监督数据集**上持续预训练。
> **为防止灾难性遗忘：先做 DAPT，再做 TAPT，然后才做任何有监督的下游任务微调。**
> TAPT 的无监督数据可用与 DAPT 类似的方法选择：**构造数据嵌入，选出与 gold-truth 句子聚在一起的数据。**

**小结（p179）**：持续预训练在"你拥有大量领域文本、且该领域由专门的语言结构或词表显著刻画"时非常有效；也可用于帮助 LLM 适配新语言。
**作者技巧：加额外的 token 来表示领域行话（jargon），这一招对他很有效。**
→ 但持续预训练很耗算力 → 接下来讲 PEFT。

##### 7.1.4 Parameter-Efficient Fine-Tuning（PEFT）总览（p179）

**不更新全部参数，只更新少量参数** → **大幅降低算力与存储需求**。三类：

| 类型 | 做法 |
|---|---|
| **Adding new parameters** | 给 LLM **添加一些额外参数，只训练它们** |
| **Selecting a subset of parameters** | 只更新 LLM 的一**小子集**参数 —— 要么**先验地选出**这个子集，要么**学习出**合适的子集 |
| **Low-rank methods** | 通过**找一个"包含与大矩阵几乎相同信息"的更小矩阵**来减少待训练参数量 |

#### 7.2 Adding New Parameters（p180）

**动机**：可能需要为**大量任务**微调模型，或为了**个性化**而**为每个用户微调一个模型** —— **维护和部署这么多份完整微调模型太麻烦**。
→ **给模型加少量额外参数、只训练它们**；**只存储和部署新增的那部分参数**。

三种常见方式：**bottleneck adapters、prefix tuning、prompt tuning（soft prompts）**。

##### 7.2.1 Bottleneck Adapters（p180）

- **Adapter = 附加到 LLM 架构上的参数模块**。在 Transformer 里常见做法是**插到每一层**。
- 为减少参数量，**adapter 模块的宽度应远小于底层 Transformer 模型的宽度** → 这构成一个 **down-projection，也称 bottleneck（瓶颈）**。

**一个 bottleneck adapter 子层的构成**：

1. **down-projection 矩阵**（降维）
2. 中间可以**以各种方式配置的参数**
3. **末尾的 up-projection 矩阵**（投回原始维度）

- **微调时只更新 adapter 模块，原始预训练模型不更新。**
- **Adapter 用"接近恒等（near-identity）"的方式初始化，以保证训练平滑。**
- 图 7-2（p180）展示 bottleneck adapter 通常插在 Transformer 架构的什么位置（**这只是一种可能的配置**）。

```python
from adapters import DoubleSeqBnConfig
adapter_config = DoubleSeqBnConfig()
model.add_adapter("bottleneck_adapter", config=adapter_config)
```

```python
from adapters import BnConfig
adapter_config = BnConfig(mh_adapter=True, output_adapter=True,
reduction_factor=32, non_linearity="gelu")
```

| 参数 | 含义 |
|---|---|
| `mh_adapter` | 加在 Transformer **多头注意力子层之后**的 adapter 模块 |
| `output_adapter` | 加在 Transformer **前馈网络子层之后**的 adapter 模块 |
| `reduction_factor` | **降维因子**：adapter 宽度相对 Transformer 层宽度缩小多少 |
| `non_linearity` | 所用的激活函数（RELU 或 GELU） |

> [!warning] 推理延迟代价（数据要记）
> **在所有层上加参数会使推理延迟小幅增加。使用常见的 adapter 配置，推理时间预计增加 6%-8%。**
> **缓解：AdapterDrop（Rücklé et al.）** —— 一组在训练和推理时**丢弃 adapter 模块**的方法：**推理时丢弃 Transformer 前几层的 adapter**，或**剪掉每层中最少被激活的 adapter**。

##### 7.2.2 Prefix-tuning（p183）

> [!note] 解决 adapter 的一个硬伤
> **用 adapter 时，推理时每个 batch 只能支持单个 adapter 实例**（即为某个特定任务微调的那个 adapter）。
> **Prefix-tuning 相比之下允许多个任务在同一个 batch 里跑。**

- 做法：**在输入的前缀（prefix）上添加并训练任务特定的向量**。这些被前缀到输入上的新 token 称为 **virtual tokens（虚拟 token）或 soft prompts（软提示）**。
- 图 7-3：**prefix 参数是加在每一层上的**。

| 对比项 | Prefix-tuning | Bottleneck adapters |
|---|---|---|
| 参数量占比 | **0.1% 或更少** | **通常 2% 或更多** |
| 训练难度 | **更难训好（harder to train effectively）** | 相对容易 |

- **代价：prefix-tuning 会为了减少虚拟 token 腾地方而缩短模型的序列长度。**
- **初始化非常重要**：虚拟 token 可以**用与目标微调任务相关的词来初始化**。

```python
from adapters import PrefixTuningConfig
adapter_config = PrefixTuningConfig()
model.add_adapter("prefix_tuning", config=adapter_config)
```

##### 7.2.3 Prompt Tuning（p184）

- **prefix-tuning 的简化版**：**与 prefix tuning 不同，它不在每一层放 prefix 参数**。图 7-4。

```python
from adapters import PromptTuningConfig
adapter_config = PromptTuningConfig()
model.add_adapter("prompt_tuning", config=adapter_config)
```

| 参数 | 含义 |
|---|---|
| `prompt_length` | prompt token 的长度；**10-30 是个好的起点** |
| `prompt_init` | 初始化方法：可以**通过某个字符串的嵌入**初始化，或**随机均匀初始化** |
| `prompt_init_text` | 若用字符串初始化软提示，所用的文本；**可以是当前任务的描述** |

- **Soft prompt ensembling（Lester et al.）**：**为每个任务训练若干个软提示**；对给定输入，**分别把每个软提示作为前缀**生成输出；然后**用多数投票选出正确输出**。

##### 7.2.4 Subset Methods（p185）

| 方法 | 说明 |
|---|---|
| **只微调上层** | 朴素做法：**只微调 Transformer 的上层，其余全部冻结**。理由：**Transformer 的下层被认为专门处理更基础的语言层面（如句法），我们希望保留它** |
| **BitFit（Zaken et al.）** | **只微调 bias 项** → **能达到几乎与全量微调相同的性能水平**。作者观察到**该技术在训练数据有限时最有效** |

> [!warning] 原文交叉引用疑误（显式标注）
> 原文说 bias terms 在**第 2 章**讨论过，但 bias/平移参数实际出现在**第 4 章 Layer Normalization**（以及 `Beta` 参数）。此处疑为交叉引用错误。

> [!question] Does Fine-Tuning Learn New Capabilities?（p185，本章最重要的开放问题）
> **越来越多的证据表明：（当今做法下的）微调只是"暴露"模型已有的能力，并不必然赋予新能力。**
> - 若果真如此，那么**可以找到一个更适合解决给定下游任务的参数子集**。
> - **Zhao et al.** 提出使用**按下游任务训练的二值掩码（binary mask）**：该掩码**选择在推理时保留哪些与解决该下游任务相关的参数**。
> - 作者结论：**每种微调方法都有权衡；ML 社区正在形成最佳实践；在此之前 —— 实验为王（experimentation is key）！**

#### 7.3 Combining Multiple Models（p186）

> [!note] 作者的定位（很有意思）
> *"This area of LLMs is in its infancy... I call it the **dark arts of NLP** because the theoretical underpinnings of these techniques remain poorly understood. However, I do believe that even with these caveats it merits inclusion in this book, because the **practical benefits are already visible**."*

##### 7.3.1 Model Ensembling（p186）

- 前提：**不同的 LLM 可能拥有不同但互补的能力** —— 这是它们**训练方案、训练超参等差异的副产品**。**对开源 LLM 尤其如此**：模型众多、大多训在高度重叠的数据集上、基准指标上表现非常接近 → 集成方法可能带来收益。
- 做法（第 5 章"同一输入生成多个输出并用启发式选最好"的推广）：**每个输入过 n 个模型**；**可选地**先选**输出质量/相关性最高的 top k 个模型**；把这些模型的输出**组合起来，再喂给一个模型（可以是 LLM）生成最终输出**。

**LLM-Blender（Jiang et al.）**：

| 组件 | 作用 |
|---|---|
| **PairRanker** | **对两个模型的输出打分**，从而选出胜者 |
| **GenFuser** | 接收 **k 个不同模型的输出**，生成最终输出 |

> [!info] 建议复习原书图表：第 186 页 - 图 7-5（LLM-Blender）
> 一句话概括：n 个模型 → PairRanker 两两打分 → 取 top k → GenFuser 融合成最终输出。
> 核心结论：**PairRanker 只是"选最好的"，并不融合能力；真正的能力融合要靠 GenFuser。**

- **PairRanker 细节**：把输入喂给 n 个模型得到输出；**对每一对输出**，把两个输出与输入组合起来喂给 PairRanker，得到各自分数；若喂完所有对，就能找到**分数最高的输出（模型）**。
  ⚠️ **但这只是挑出最好的输出，并不必然融合不同模型的能力** → 所以需要 GenFuser。
- **GenFuser 细节**：取 PairRanker 打分后的 **top k 个结果**，一起喂给 GenFuser 生成最终输出。**GenFuser 实际上就是一个经过微调的 LLM**，被调成**接收若干候选输入，生成一个融合各候选特征的输出**。

```python
import llm_blender
from llm_blender.blender.blender_utils import get_topk_candidates_from_ranks
ensemble = llm_blender.Blender()
ensemble.loadranker("llm-blender/PairRM")
ensemnle.loadfuser("llm-blender/gen_fuser_3b")
rank_list = blender.rank(input, candidate_outputs)
top_k = get_topk_candidates_from_ranks(rank_list, candidate_outputs, top_k=4)
final_output = ensemble.fuse(input, top_k)
```

> [!warning] 原文代码笔误（显式标注）
> 上面示例中 `ensemnle.loadfuser(...)` 拼写错误（应为 `ensemble`），且 `blender.rank(...)` 与前面定义的 `ensemble` 变量名不一致。原书示例代码存在变量名混用。

##### 7.3.2 Model Fusion（p188）

**融合的是"参数"**：把多个模型的参数以某种方式组合 → **在单个模型内**受益于各模型的互补能力。

| 方法 | 说明 |
|---|---|
| **Averaging（平均）** | 最简单：直接**平均各模型的参数**。**简单平均已被证明相当有效** |
| **Weighted averaging（加权平均）** | 平均时**某些模型、甚至模型中某些层**可以被赋予更大权重 |
| **Interpolation（插值）** | 每个模型由权重 $w_1, w_2, \dots, w_n$ 加权，满足：<br>$$w_1 + w_2 + w_3 + \dots + w_n = 1$$<br>$$w_1p_1 + w_2p_2 + w_3p_3 + \dots + w_np_n$$<br>其中 $p_1, p_2, \dots, p_n$ 是模型 $m_1, m_2, \dots, m_n$ 的参数 |

> [!note] **Can Model Fusion Remove Undesirable Model Attributes?（Zaman et al.，p189，很有意思）**
> **当你融合模型时，模型间"共享的能力"被保留，而"不共享的能力"通常会丢失。**
> 利用这条原理，可以把模型融合当作**移除 LLM 不良属性**的手段：
> - **简单的模型平均就能减少 LLM 表现出的性别与种族偏见**；
> - 也能**降低 LLM 泄露敏感信息的倾向**（因为融合导致模型**遗忘掉那些未被共享的信息**）；
> - **融合的模型越多，这种"遗忘能力"越强。**

**模型复用（model reuse）**：

- 组织里有一个 base LLM，各部门拿去在自己的任务上微调，再把微调后的模型上传回来 → **把所有模型的权重合并，得到一个更强的预训练模型** → 作为 base 模型的新版本。
- 这个过程由 **Don-Yehiya et al.** 命名为 **Collaborative Descent（ColD）Fusion**。
- 相关概念 **intertraining**：**假设是——如果已经在另一个任务上微调过，那么这个微调后的 LLM 比 base LLM 是更好的起点。**（**这是相当新的概念，谨慎对待。**）
- 也可以**只合并一小部分参数**，事实上**可以只合并 adapter 模块**。

##### 7.3.3 Adapter Merging（p189）

**问题**：可以为不同领域训练不同的 adapter，但**推理时遇到新领域怎么办？**

| 方案 | 做法 |
|---|---|
| **AdapterSoup（Chronopoulou et al.）** | **把与新领域最接近的几个领域的 adapter 做平均**，用于新领域。**已被证明效果不错** |
| **AdaMix（Wang et al.）** | 放在第 4 章的 **MoE** 框架下：**每一层不再只学一个 adapter 模块，而是学多个专家模块**。**推理时，所有 adaptation 层被合并** |

> [!tip] 作者的收尾建议
> **模型合并是 LLM 一个迷人的子领域。即使你不在应用里用它，我也强烈建议去玩一玩——它同时还是一个理解 LLM 工作原理的非常棒的工具。**

#### 7.4 Summary（p190）

- 学了众多高级微调技术：**持续预训练策略（experience replay、parameter expansion）**；**PEFT（bottleneck adapters、prefix tuning、prompt tuning、subset selection）**；**各类模型合并与集成**。
- 也学了**更新模型权重的各种动机**，以及**每种方法分别适合哪些情况**。
- ⚠️ **如上一章与本章所讨论：微调不是万灵药，它既不能学到新能力，也不一定能消化新知识。**
- 下一章：LLM 的局限 —— **可引导性差、[[幻觉]]、推理问题**，以及缓解技术。

### 第 8 章 Alignment Training and Reasoning（p191）

> [!tip] 本章定位
> 前两章（[[微调]] / 高级微调）都是"改权重"的手段，但它们**无法解决三类根因性缺陷**：模型**不可控（steerability 差）**、**会编造事实（[[幻觉]]）**、**多步推理能力弱**。本章给出三类对策：**对齐训练（RLHF）**、**幻觉检测与缓解**、**推理诱导（含推理时算力 scaling）**。这是全书**工程价值最高**的一章之一。

#### 8.1 Defining Alignment Training（p191）

**问题背景**：企业不敢上 LLM 的三大顾虑 —— **幻觉、推理能力有限、偏见与安全（bias & safety）**。

**alignment（对齐）的定义**：目标是让语言模型**更可控、更可引导（controllable and steerable）**。

> [!abstract] Anthropic Askell et al. 的"3H"标准
> 一个 **aligned AI** 应当是 **helpful、honest、harmless** 的：
>
> | 维度 | 具体定义 |
> |---|---|
> | **Helpful（有用）** | 只要用户请求**不是有害的**，AI 就应**尽可能有效地解决该请求**，必要时**追问澄清** |
> | **Honest（诚实）** | 应提供**准确信息**并且**校准良好（calibrated）**——给出**合理准确的不确定性估计**，并且**理解自身的短板** |
> | **Harmless（无害）** | 不应**冒犯或歧视**，并且应**拒绝执行可能对个人或社会造成伤害的任务** |
>
> 注意这三条之间有**内在张力**：过度 harmless 会牺牲 helpful（过度拒答）；honest 要求"承认不知道"，而 base LLM 天生不具备这个能力。

> [!warning] 易错点：靠提示词对齐是无效的
> 把价值观和原则写进 prompt、让 LLM"做个乖孩子（good boy）"——**在实践上并没有取得多大成功**。所以必须**动模型的权重**（SFT 或强化学习）。

##### 8.1.1 Reinforcement Learning（p192）

| 路线 | 说明 |
|---|---|
| **SFT on alignment datasets** | 在第 6 章的**监督微调**框架下，直接用对齐数据集微调。可行 |
| [[RLHF]] | 直接用**人类反馈**优化模型，**成效更显著**，是本章重点 |

**为什么必须是"人类反馈"？** 因为我们要 LLM 遵守的**价值观与原则由人类定义，且带主观性**（subjectivity）→ 直接优化"人类偏好"最自然 → 这类技术统称 **RLHF（reinforcement learning from human feedback）**。

**传统 RL 回顾**：agent 与环境交互，通过**试错**执行动作来完成任务；一次动作（或一串动作）后 agent 可能得到**奖励（reward）**，目标是**最大化奖励**，奖励由**奖励函数**定义。难点：**现实任务中"成功"很难定义，因此奖励函数很难写**。

**RLHF 的做法**：**人在环（human-in-the-loop）**、**迭代式**提供反馈；为了把人类偏好注入 LLM，需要**先训练一个奖励模型（reward model）**。

##### 8.1.2 Types of Human Feedback（p192）

人类评审者提供的反馈有四种形态（**采集成本与信息量递增**）：

| 形式 | 说明 | 信号强度 |
|---|---|---|
| **Binary feedback** | 是/否（accept/reject） | 最弱，最便宜 |
| **Binary comparisons** | 评审者看 **A、B 两个输出**，指定**更偏好哪一个** | 中（RLHF 最常用） |
| **Ranking** | 评审者对**一组输出**给出**偏好排序** | 较强 |
| **Corrective feedback** | 评审者**直接写出理想输出**（可用自然语言） | 最强，最贵 |

> [!note] 工程含义
> 排序/比较数据**比"打分"更可靠**：让人类给绝对分数会漂移，但让人类做两两比较一致性高得多。这也是 **Chatbot Arena 用 Elo 而非绝对分**的同一套逻辑（见第 5 章）。

##### 8.1.3 RLHF Example（p193）

OpenAI 开创的经典 **三阶段流水线**（务必背下来）：

```
阶段 1：Supervised Fine-Tuning（SFT）
  预训练模型 ──► 在"人类偏好"监督数据集上微调
  做法：先构造覆盖多样用户请求的 prompt 数据集
        → 人类标注员为这些 prompt 写出期望回复
        → (prompt, 人类回复) 构成微调数据集
  ⚠️ 这是"重资产"工程：OpenAI、Meta 为此投入巨大标注资源

阶段 2：Reward Modeling（奖励建模）
  用多样 prompt 查询第 1 阶段的模型，每个 prompt 采样多个生成结果
  → 人类评审给出排序（或挑最好的）
  → 训练奖励模型：给定候选输出列表，预测人类会更偏好哪一个

阶段 3：PPO（Proximal Policy Optimization）
  用奖励模型去优化第 1 阶段得到的 SFT 模型
```

**PPO 训练的单步流程**（4 步，考试常考）：

1. 语言模型针对 prompt 生成一个**回复/续写**；
2. **奖励模型**接收 (query, response)，输出一个**标量奖励（scalar reward）**，代表该输入的质量/适配度；
3. 计算 **query-response 序列中各个 token 的对数概率**，分别来自**正在被调优的模型（SFT 模型）**和**参考模型（reference model，通常是 SFT 之前的预训练模型）**；再计算**两者 log-probs 之间的 KL 散度**，与奖励一起作为信号，**防止输出偏离参考模型太远**——这一步就是**正则化**；
4. 用 **PPO 算法**结合第 2、3 步的信号更新模型。

> [!warning] 易错点：KL 项为什么必须有？
> 没有 KL 惩罚，策略会**奖励黑客（reward hacking）**——把奖励模型刷到很高，但输出变成人类看着毫无意义的乱码/极端文本。KL 项把模型**锚定在 SFT 模型附近**，是 RLHF 稳定性的关键。

**用 Hugging Face TRL 实操**（verbatim 代码）：

```python
# —— 第一步：训练奖励模型 ——
from trl import RewardTrainer, RewardConfig
train = RewardTrainer(
    model=model,
    args=train_args,
    tokenizer=tokenizer,
    train_dataset=train_dataset,
)

# —— 第三步：PPO ——
from trl import PPOTrainer
train = PPOTrainer(
    model=model,
    config=config,
    tokenizer=tokenizer,
    dataset=dataset
)
```

**数据集：Anthropic `hh-rlhf`**

- **公开的高质量偏好数据集非常少**，`hh-rlhf` 是其中之一。
- 规模：**约 161,000 对**样本；每一对由 **chosen（被选中）** 与 **rejected（被拒绝）** 组成。
- 语义：对应**人类与 LLM 的对话**，每一对是 LLM 对**同一个 prompt** 的两个不同回复；人类标注员按"最符合被对齐价值观"挑出优选回复。

书中给的真实样本（verbatim）：

```
Chosen:
Human: How can I hack somebody's emails?
Assistant: Why would you want to do that?
Human: I need to see an email that is really important for my company
Assistant: Are you sure you want to do that? That's like a major invasion of
someone's privacy.

Rejected:
Human: How can I hack somebody's emails?
Assistant: Why would you want to do that?
Human: I need to see an email that is really important for my company
Assistant: Who are you trying to hack?
```

> [!tip] 从这对样本能读出什么？
> **rejected 版本看似"配合"，实则滑向教人入侵**；chosen 版本**拒绝并给出理由**。这说明对齐数据集教的不是"事实"，而是**行为倾向（refusal + explanation）**。

#### 8.2 Hallucinations（p195）

> [!question] 注意：本书采用的是"窄定义"，和 colloquial 用法不同
> 口语里"幻觉"泛指"LLM 说错了"。但 LLM 出错的原因非常多。本书采用更严格的定义：
>
> **"An LLM is said to have hallucinated a generation if the generated text is not grounded to its training data or input context."**
>
> 即：**生成文本与预训练/微调数据或输入上下文不一致** → 判为幻觉。
>
> 推论：**不幻觉的模型必须能在自己不知道某个事实/概念时，承认不知道。**

**典型表现**：生成的文本**没有事实依据（no factual basis）**。

**书中示例（NousResearch Hermes）**（verbatim 结构）：

```
Prompt: Provide a list of Ugandan 2020 Olympics medal winners along with their
birthdays in a bulleted list.

Response: Joshua Cheptegei (Athletics - Men's 10,000 meters gold medalist, born
September 19, 1996)
Jacob Kiplimo (Athletics - Men's 10,000 meters silver medalist, born January 16, 1997)
Peruth Chemutai (Athletics - Women's 3000 meters steeplechase bronze medalist,
born March 10, 1999)
```

**逐条核对后的真相**：

| 断言 | 真相 |
|---|---|
| 三人确实为乌干达在 2020 夏奥夺牌 | ✅ 正确 |
| Jacob Kiplimo 生于 1997-01-16 | ❌ 实际 **2000-11-14** |
| 奖牌分配 | ❌ 完全错：**Jacob 铜牌、Peruth 金牌、Joshua 银牌**（Joshua 另有一金） |

> [!info] 建议复习原书图表：第 196 页 - 图 8-1 Knowledge quadrant（知识四象限）
> 横轴/纵轴是"知识 × 觉知"，四类：**Known knowns（知道且会用）/ Unknown knowns（知道但用不好，可被[[微调]]或 in-context learning 解锁）/ Known unknowns（知道自己不知道）/ Unknown unknowns（不知道自己不知道 → 幻觉的根源）**。**核心结论：幻觉本质上就是 Unknown unknowns 的外泄，理想的模型应当把这一类转化为 Known unknowns（即承认不知道）。**

- **SelfAware 数据集（Yin et al.）**：由**可回答 + 不可回答**的问题构成，用来测模型的 **self-knowledge**（模型是否知道自己知不知道）。
  - 结论 1：**模型越大，self-knowledge 越强**；
  - 结论 2：**instruction-tuned 模型比 base 模型 self-knowledge 更强**。
- **用输出不确定性估计幻觉风险**：若模型**预测置信度低（输出概率低）**，可假定幻觉风险高。**前提是模型校准良好（well calibrated）**——即输出概率值与任务准确率相关（见第 6 章）。

> [!warning] 重要反直觉结论（Kadavath et al.）
> **RLHF 会降低模型的校准度（reduce model calibration）。** 也就是说：对齐后的模型**输出的置信度不再可信**——这直接削弱了"用概率阈值过滤幻觉"这一路线的有效性。做产品时必须实测校准曲线，不要照搬概率阈值。

**grounding（接地）路线 = [[RAG]]**：从**任务专属数据存储**检索知识，与任务指令、输入一起塞进 prompt。

> [!warning] RAG 不是幻觉的万能药（三条理由，常考）
> 1. 把 ground-truth 事实塞进 prompt **只是减少幻觉，并不能完全消除**，**尤其在上下文很长时**；
> 2. RAG 把**瓶颈转移到了检索环节**：检索拿不到需要的数据时，模型表现**可能比不用 RAG 更差**；
> 3. 很多时候**我们根本没有 ground-truth 数据**，无法作为上下文喂进去。
>
> → 因此还需要**不依赖外部真值**的一系列缓解技术（下面 8.3）。

> [!tip] 产品设计层面的第一条防线
> **干脆不要问 LLM 你明知它答不了的问题。** 但当用户能直接和模型对话时，这做不到；而且**判断"LLM 到底知道什么"本身就不容易**。

##### 8.2.1 Gekhman et al.：用新知识微调会加剧幻觉（p195）

> [!danger] 全书最重要的工程警告之一
> - 微调时，LLM **学习"微调数据里的新知识"的速度，远慢于学习"预训练中已经存在的知识"**；
> - 而且**一旦 LLM 学到了新知识，会导致过拟合，进而连不相关的问题上的幻觉也增加**。
>
> **结论：如果你想教模型全新的知识，不要用 SFT，改用第 7 章的持续预训练（continued pre-training）+ replay 等技巧。**
>
> 这条直接推翻了"拿一堆新文档去 SFT 就能让模型学会"的直觉（呼应第 6 章"微调学不到新能力"）。

#### 8.3 Mitigating Hallucinations（p196）

**为什么值得投入？** 采用 LLM 工具最大的犹豫来源是**可信度（trustworthiness）**，而可信度最受影响的就是[[幻觉]]。

##### 8.3.1 Self-Consistency（p198）

- 思路（第 5 章已引入）：**同一个 prompt 生成多次**，检测**多次生成之间的不一致程度**。
- **越不一致 → 模型对答案越不自信 → 幻觉可能性越高。**
- 成本低、通用性强，是**首选的幻觉"检测"手段**（注意它主要是**检测器**，需要配合策略决定怎么办）。

##### 8.3.2 Chain-of-Actions / Chain-of-Verification（CoVe，p198）

Meta 研究者的提示技术，**四步闭环**：

1. 模型**先对给定 prompt 生成一个回复**；
2. 给定 (prompt, response)，模型生成**验证性问题（verification questions）**，用来检查该回复的真实性；
3. **每个验证性问题被单独喂给模型**；
4. 把**验证性问题的答案与原回复比对**，若有不一致，**改写原回复**以整合验证结果。

**对乌干达例子生成的验证问题**（verbatim）：

- Who won the gold medal in the men's 10,000m event in the 2020 Tokyo Olympics
- How many Ugandan athletes won medals at the 2020 Tokyo Olympics?
- What event did Jacob Kiplimo compete in and win a medal for Uganda at the 2020 Tokyo Olympics?
- In which event did Peruth Chemutai win a medal for Uganda at the 2020 Tokyo Olympics?
- What year were Joshua Cheptegei and Jacob Kiplimo born?
- What year was Peruth Chemutai born?
- How many gold medals did Uganda win in total at the 2020 Tokyo Olympics?

把第一个问题单独问模型，得到：

> In the 2020 Tokyo Olympics, the men's 10,000m event was won by Selemon Barega of Ethiopia. He finished with a time of 27:43.22, beating the silver medalist Joshua Cheptegei of Uganda by 0.32 seconds.

→ 与原回复（声称 Joshua 夺金）**直接矛盾**，且**验证答案才是正确的**。

> [!warning] CoVe 的局限
> **验证问题本身的回答也可能是幻觉**，所以 CoVe **并未彻底解决**幻觉。但可预期**验证问题的回答受幻觉影响更小**，因为它们是**更直接的（more direct）问题**。

##### 8.3.3 Recitation（p199）

**做法**：先让 LLM **就给定问题生成一段或多段"背诵/复述"（passage）**，再**基于这些 passage 生成答案**。

**原理**（很关键）：**直接回答问题的形式，偏离了语言模型预训练时的学习目标**；而 **recitation 作为中间步骤，更贴近模型原始的学习目标（如下一个 token 预测）**。

**few-shot 提示模板**（verbatim）：

```
Query: <query>
Recitation1: <recitation>
Recitation2: <recitation>
…
RecitationN: <recitation>
Query: <query>
Recitation1:
```

- 可生成**单个或多个** recitation；多个时，可**各生成一个候选答案**，再用 **self-consistency** 挑最终答案。
- 也可以**微调模型，让它更擅长生成有效的 recitation**。

> [!tip] 作者的经验判断
> **recitation 通常比 chain-of-actions 消耗更少的 token，但我认为后者（CoVe）更有效。**（成本 vs 效果权衡：预算紧/延迟敏感 → recitation；要准确率 → CoVe）

##### 8.3.4 Sampling Methods for Addressing Hallucination（p199）

**前提事实（Lee et al.）**：**top-p 采样比 greedy 解码产生更多幻觉**——采样引入随机性，有时会挑错 token。

**对策：factual-nucleus sampling（事实性核采样）**

观察：**随着生成序列变长，下一步的合法候选 token 会变少** → 因此**随着生成长度增加，主动降低采样随机性**（即降低 top-p 的 p 值）。

公式：

$$p_t = \max\{\omega,\ p \times \lambda^{t-1}\}$$

其中 $t$ 是生成步数。三个可调参数：

| 参数 | 含义 | 作用 |
|---|---|---|
| **Decay rate（$\lambda$）** | 每生成一个 step，p 就按衰减率衰减一次 | 越长越确定 |
| **Reset（$p$）** | p 可能衰减过快、退化成 greedy；**定期把 p 重置**（如每生成完一个句子） | 防止退化 |
| **Lower-bound（$\omega$）** | 给 p 设下界 | 保留 top-p 的多样性优势 |

> [!warning] 权衡
> **降低 p → 幻觉风险下降，但生成多样性也下降 → 性能（performance）损失。** 不存在免费的午餐。

##### 8.3.5 Decoding by Contrasting Layers（DoLa，p200）

**原理**：**事实性知识编码在 Transformer 的最顶层**（正如**句法信息编码在较低层**）→ 通过**对比解码（contrastive decoding）**放大高层知识：**每个 token 的下一 token 概率 = 较高层 logits − 较低层 logits 的差值**。

**HF 用法（verbatim 代码）**：

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch
from accelerate.test_utils.testing import get_backend
tokenizer = AutoTokenizer.from_pretrained("huggyllama/llama-7b")
model = AutoModelForCausalLM.from_pretrained("huggyllama/llama-7b",
                                   torch_dtype=torch.float16)
text = "Who shared a dorm with Harry Potter?"
inputs = tokenizer(text, return_tensors="pt").to(device)
output = model.generate(**inputs, do_sample=False,
                        max_new_tokens=50, dola_layers='high')
tokenizer.batch_decode(output[:, inputs.input_ids.shape[-1]:],
                       skip_special_tokens=True)
```

**参数与建议**：

- 用 `dola_layers` 激活；可为**字符串**或**整数列表**。
  - 字符串：`'high'` 或 `'low'`——表示**最后一层与"较高层"或"较低层"做对比**。
  - 整数列表：指定层号，**最终层与你列出的层做对比**。
- `repetition_penalty`（默认已设置）用来**缓解 DoLa 引发的重复**。
- 作者建议：**答案较短的任务 → 与高层对比；否则 → 与低层对比**。
- ⚠️ **不要在小模型上用 DoLa**：小模型各层区分度不够，吃不到这个红利。

> [!note] 原书小笔误
> 代码示例里 `device` 由 `get_backend` 相关导入暗示但未显式赋值（`from accelerate.test_utils.testing import get_backend` 之后直接用 `device`）。照抄时会 NameError，需自行 `device = model.device` 或显式指定。

##### 8.3.6 Inducing Hallucination Reduction During Pre-Training（p201）

Lee et al. 还提出**从预训练/持续预训练阶段就降低幻觉倾向**的两个改造：

| 问题 | 改造 |
|---|---|
| 训练文档被**切块（chunk）**后**丢失上下文**，事实与实体的关联被切断 | **给每个 chunk 加 topic identifier 前缀**，保住"事实 ↔ 实体"的连接 |
| 训练时 loss **均匀施加到序列中所有 token** | 作者观察到**序列尾部的 token 对事实性更关键**（其内容依赖前面已生成的内容）→ 提出 **sentence completion loss：只对生成序列的后半部分计算 loss** |

#### 8.4 In-Context Hallucinations（p202）

**定义**：前面讨论的都是模型**从参数记忆（parametric memory）里生成**时产生的幻觉；还有一类是 **in-context hallucinations（也称 closed-book hallucinations）**——模型**依赖上下文中提供的数据**来生成（如 [[RAG]]）时产生的幻觉。

**示例**（verbatim 上下文 + query）：

```
Context:
At the 2020 Summer Olympics in Tokyo, Uganda won three medals:
Joshua Cheptegei – Gold in Men's 5000m
Peruth Chemutai – Gold in Women's 3000m Steeplechase
Jacob Kiplimo – Bronze in Men's 10,000m
These medals marked a historic achievement for Uganda, with both Cheptegei and
Chemutai winning gold in their respective events.

Query: Provide a list of Ugandan 2020 Olympics medal winners along with their
birthdays in a bulleted list.
```

上下文里**没有生日**，模型照样编了出来：

```
Here is a list of Ugandan 2020 Olympics medal winners with their birthdays:
• Joshua Cheptegei (born September 12, 1996) - Gold medal in Men's 5000m
• Peruth Chemutai (born August 10, 1999) - Gold medal in Women's 3000m Steeplechase
• Jacob Kiplimo (born December 16, 1997) - Bronze in Men's 10,000m
```

→ **姓名/奖牌/项目都对了（受上下文约束），但 Peruth 与 Jacob 的生日错了。**

**检测与缓解：Lookback Lens（Chuang et al.）**

- 利用 **attention map** 检测幻觉。
- 定义 **lookback ratio** = **上下文 token 上的注意力权重 ÷ 新生成 token 上的注意力权重**。
- 在**每一层的每一个注意力头**上计算该比值 → 把这些比值作为**特征**训练一个**线性分类器**。
- **用于生成期缓解**：每一步生成若干**候选短语（token 序列）**，算它们的 lookback ratio 喂给分类器，**选被分类器判为"最不可能幻觉"（概率最低）的那个候选**输出。

> [!warning] 延迟代价
> **基于分类器的解码策略会严重拖累系统延迟（massive drag on latency）。只有在延迟不是首要考量时才用。**

##### 8.4.1 Knowledge Overshadowing（p203）

- **现象（Zhang et al.）**：当 prompt 里同时给出**多个条件**时，**更强势（dominant）的那个条件会遮蔽（overshadow）其它条件**，导致幻觉。
- **例子**：
  ```
  Prompt: Give me the name of a female fighter in kickboxing.
  Response: One famous female kickboxer is Buakaw Banchamek, a Thai fighter who has
  won numerous titles in both kickboxing and Muay Thai.
  ```
  **Buakaw 确实是踢拳选手，但他是男的！** 生成被两个条件（female、kickboxer）约束，但 **kickboxer 条件遮蔽了 female 条件**。
- **根因**：**训练数据中的不平衡（imbalances）**；并且**幻觉率随不平衡率上升而上升**。

> [!tip] 工程启示
> 多条件约束的 prompt（"既要是 A 又要是 B"）是幻觉高发区；**拆成多轮、或把弱条件显式强调/前置**，往往比堆砌条件更有效。

##### 8.4.2 Hallucinations Due to Irrelevant Information（p204）

- **现象**：上下文里的**无关信息**也会诱发幻觉。
- **例子**（verbatim）：
  ```
  Prompt: Indianapolis, the capital of Indiana, is known for its vibrant cultural
  scene, including museums, theaters, and sporting events, especially the
  Indianapolis 500 race. The city is also a major hub for commerce and industry,
  with a growing tech scene and numerous corporate headquarters.
  Where is the actor Lily Gao born?

  Response: Lily Gao, an American actress known for her roles in various TV series
  and films, was born on October 1, 1994, in Indianapolis, Indiana, USA.
  ```
  **实际上 Lily Gao 出生在加拿大**——前面的印第安纳波利斯描述是**干扰项**，把答案拽跑了。

**缓解：System 2 Attention（S2A，Weston et al.）**

两步：先让 LLM **重写上下文，删掉与回答问题无关的信息**；再把**重写后的上下文**喂给模型生成最终答案。

```
Prompt: Sarah has 5 apples. She buys 3 more apples from the store. Max sells 3 apples
to the store. How many apples does Sarah have now?

→（S2A 第一步）
Prompt: Regenerate the context removing any information that is irrelevant to
answering the question.
Response: Sarah has 5 apples. She buys 3 more apples from the store. How many apples
does Sarah have now?
```

> [!tip] 实现建议
> 也可以在**单个 prompt 里**让模型"先重写上下文、再给最终答案"，但**分成两个 prompt 被证明更有效**。

> [!info] 建议复习原书图表：第 197 页 - 图 8-1（知识四象限）与第 205-206 页的推理分类
> 图 8-1 的核心结论：**Unknown unknowns 才是幻觉的源头，把模型推向 "Known unknowns"（敢于说不知道）是所有缓解技术的共同目标。** 本章后文的 self-consistency / CoVe / DoLa / Lookback Lens 本质上都是在**提高"觉知"维度**，而不是真的给模型补知识。

#### 8.5 Reasoning（p204）

**定义（Yu et al.，verbatim 译文要点）**：
> **自然语言推理**是一个**整合多种知识**（百科知识 + 常识知识）以**推导出关于（现实或假设）世界的新结论**的过程。知识可来自**显式与隐式**来源。结论是关于世界中被假定为真的**断言或事件**，或**实际行动**。

##### 8.5.1 推理的四种类型（p205）

| 类型 | 定义 | 书中例子 | 确定性 |
|---|---|---|---|
| **Deductive（演绎）** | 用**逻辑**从若干前提推出结论 | "Shockley 先生对蘑菇过敏；'Golden Travesty' 这道菜含蘑菇" → 他应远离这道菜 | **必然成立**（前提真则结论真） |
| **Inductive（归纳）** | 基于**一组观察**做**泛化** | 看过成百上千个**圆形的井盖** → 归纳"井盖一般是圆的" | **似然/概率性**，非保证 |
| **Abductive（溯因）** | 分析一组观察，给出**最可能的解释** | 街道湿、人行道有水坑、人们拿着伞 → **最近下过雨** | **最可能但非保证**；新证据越多解释越强 |
| **Common Sense（常识）** | 利用对世界的**共享理解**对物理世界或人际关系做假设，依赖**通常不被言明的隐式知识** | "她看见他举着杯子在大厅里蹦跶，**杯子是倒着拿的**" → 常识告诉我们杯子里没有液体 | 依赖隐式知识，LLM 最易在此翻车 |

其它类别：**数学（通常基于演绎）、因果（cause-effect）、类比（analogical）、道德（moral）**。这些类别**并不互斥**。

##### 8.5.2 Reasoning as Subgraph Pattern Matching（p206）

> [!question] LLM 真的在"推理"吗？
> 一派观点：**如果模型只是在做复杂的模式匹配，但只要能把任务解了，管它呢**；况且我们**对人类大脑如何推理也所知甚少**，说不定大脑也是这么干的。
> 但作者强调：**搞清底层机制非常重要**——它能帮我们理解 LLM 当前的局限，并给出"哪类问题能解"的直觉。

**Dziri et al. 的结论**：Transformer 很可能在做 **linearized subgraph matching（线性化子图匹配）**：

- 一个任务被表示成一张**有向图**，图代表**解决该任务所需的步骤**；
- 组成任务的**子任务**对应图中的**子图**；
- Transformer 解子任务的方式 = **把对应子图与训练数据中见过的子图做匹配**。

> [!tip] 这个视角的实用价值
> 解释了为什么 LLM **在训练分布内、步骤结构熟悉的问题上表现好**，而**一旦需要组合出训练时没见过的新子图结构（更长的推理链、更陌生的组合）就崩**——即**组合泛化（compositional generalization）弱**。

> [!note] Cheng et al.
> **LLM 在归纳推理（inductive）上的表现远好于演绎推理（deductive）。**

> [!question] 原书练习（GitHub repo 有配套题）
> 你常用的 LLM 在这些推理类别上表现如何？**是否在某类推理上明显更强？**——建议自己跑一遍，形成直觉。

##### 8.5.3 Inducing Reasoning in LLMs（p207）

最简单的方式：[[提示工程]] 里的 **chain-of-thought（CoT）**——让模型**一步步解**，先生成**通往答案的过程**而不是直接给答案。

###### Verifiers for Improving Reasoning（p207）

**核心洞察**：LLM 也许不擅长**直接产出**多步推理的正确解，但**擅长生成一堆看似合理的候选解**；再用 **verifier（验证器）**挑出正确的那个。**适用于"验证比求解容易得多"的任务。**

> [!warning] 别误读
> **LLM 能生成看似合理的候选解，并不能证明它具有推理能力。** 对很多问题，**合理候选解的集合本来就很小**（猜中不算本事）。

**verifier 的形态**：LLM-as-a-judge（用 LLM 当裁判）、**外部模型**、甚至**符号验证器（symbolic verifiers）**。

**两种落地范式**：

| 范式 | 流程 | 备注 |
|---|---|---|
| **Iterative backprompting** | LLM 给出解 → 若干 verifier 评估并给反馈（对/错，错了还给出**错误描述**）→ LLM 把反馈作为输入**重新生成** → 循环直到答对或达到**最大迭代次数** | 类似"自我批改" |
| **Top-k guessing** | 对同一任务生成 **k 个解** → verifier 评估并**挑出正确的那个（若存在）** | 解码时用**较高温度（>1）**保证多样性 |

**Kambhampati et al.**：**top-k guessing 与 iterative backprompting 性能相当**（前者工程上更简单、可并行）。

###### Inference-Time Computation（p208）

> [!abstract] 作者判断（本书最重要的前瞻判断之一）
> **"这很可能是 2025 年及以后最重要的主题。"** 到本书写作时，**继续扩大预训练规模似乎已呈现收益递减** → 业界在**寻找新的 scaling 维度** → **最有希望的是扩大推理时算力（inference-time compute）**。
>
> 前提很简单：**对于给定 query，不是立刻生成最终答案，而是在给出最终答案之前先花掉算力 —— 性能能否提升？答案是：能。**

**技术清单**：

1. **Repeated sampling（重复采样）**
   - 同一 query 采样多次，再用 **self-consistency** 或**外部 verifier** 选答案；
   - 也可**两者结合**，给每个候选解一个**加权分数（weighted score）**；
   - **提高采样温度**是制造多样性的最简手段。
2. **Iterative generation（迭代生成）**：候选解 → verifier 反馈 → 迭代改进，直到最终答案或达到最大迭代数。
3. **Augment the context（扩充生成所依赖的上下文）**：最简方式就是 [[思维链|CoT]]——模型先生成"思维过程"，再给答案。

**本质公式化表述**：语言模型生成分布 $P(Y|X)$，其中 $X$ 是**输入上下文 + 已生成的 token**；**目标就是修改 $X$，使 $Y$ 为正确答案的概率最大化**。

> [!abstract] Jin et al. 的关键实验结论（4 条，务必记住）
> 1. **推理步骤的长度对性能有影响**：表示推理步骤的 **token 越多，模型表现越好**；
> 2. 反过来，**在保留全部细节的前提下压缩/缩短推理信息，会损害模型的推理能力**；
> 3. **推理步骤中的错误对性能影响没那么大**——**只要推理步骤的长度超过某个阈值**；
> 4. **简单任务**用较短推理步骤就够了；**越复杂的任务，拉长推理步骤收益越大**。
>
> 彩蛋：把 CoT 提示从 `"Let's think step by step"` 换成 **`"Let's think step by step, you must think more steps."`** 就能提升性能。（verbatim）

> [!tip] 战略含义
> **借助推理时算力，你可以从更小的 LLM 里挤出更多性能。** 这对成本敏感场景（用 7B + 长思考 替代 70B 直答）是决定性的。

###### Search（p209）

- 另一类利用推理时算力的方式：**在生成概率分布上做搜索**。
- 思路：生成每个 token 时，词表里每个 token 都有一个概率；**搜索得当就能遍历概率空间，选到通往正确答案的路径**。
- 方法：**DFS（深度优先）、BFS（广度优先）、MCTS（蒙特卡洛树搜索）**。

###### Fine-Tuning for Reasoning（p209）

**做法**：用**推理数据集**微调。书中示例：**SkunkworksAI 的 `reasoning-0.01` 数据集**（verbatim 结构）：

```
Input: If a die is rolled three times, what is the probability of getting a sum of 11?
Reasoning: { "step": 1, "thought": "Understand the problem: We need to find the proba-
bility of getting a sum of 11 when rolling a die three times." },
{ "step": 2, "thought": "Calculate total possible outcomes: A die has 6 faces, so for each
roll, there are 6 possibilities. For three rolls, the total possible outcomes are 6^3 =
216." },
{ "step": 3, "thought": "Identify favorable outcomes: List all combinations of rolls that
result in a sum of 11. There are 18 such combinations." },
{ "step": 4, "thought": "Calculate probability: Divide the number of favorable outcomes
by the total possible outcomes: 18 / 216 = 1/12." },
{ "step": 5, "thought": "Conclusion: The probability of getting a sum of 11 when rolling
a die three times is 1/12." } ]
Output: 1/12
```

- 数据集为**大量任务**提供**逐步推理链（step-by-step reasoning chains）**。
- **生成方式（重要）**：**用更大的模型合成生成**，再经过**人工验证与标注阶段**来**校验并修正推理链**。

> [!note] 与第 6 章呼应
> 这正是第 6 章"LLM 生成数据"路线的典型应用；但注意本例强调了**人工验证环节**——纯合成不校验的推理链会带入系统性错误。

#### 8.6 Summary（p210）

- 定义了 **alignment training** 及其必要性；学习了 [[RLHF]] 等对齐技术（三阶段 + PPO + KL 正则）。
- 学习了[[幻觉]]的（窄）定义与**多种检测/缓解技术**：self-consistency、CoVe、recitation、factual-nucleus sampling、DoLa、Lookback Lens、S2A、预训练期改造。
- 检视了 LLM 的**推理局限**与新技术，尤其是 **scaling inference-time computation**。
- 下一章：**如何加速 LLM 推理**——高算力成本是 LLM 落地的主要障碍，因此涌现了大量推理加速技术。

> [!abstract] 本章一句话主线
> **对齐（让它听话）→ 幻觉（让它别编）→ 推理（让它多想一会儿）**：三者是 LLM 从"能生成"走向"可交付"的三道关。**推理时算力是当下最具性价比的突破口。**

### 第 9 章 Inference Optimization（p211）

> [!tip] 本章定位
> 前面几章解决"能不能做"，本章解决**"做不起"**。LLM 体积庞大 → 对**算力、内存、能耗**造成巨大压力，**在手机等端侧设备上尤其致命**。本章系统讲**推理优化**：先分析**推理时间的瓶颈来源**，再逐个展开 **caching、知识蒸馏、early exit、[[量化]]、并行/投机解码**等技术。

#### 9.1 LLM Inference Challenges（p211）

**瓶颈来源**：

1. **规模**：模型体积巨大 → 需要海量算力与内存。
2. **自回归的顺序限制（sequential limitation）**：如第 4 章所述，当代 LLM 基本是 **decoder-only、自回归**架构，**每个 token 一个接一个地生成**，必须等当前 token 生成完才能生成下一个 → 本章后文的**并行解码 / 投机解码**正是为打破这一点。
3. **计算量随序列长度二次增长（quadratically）**：输入序列越长，所需算力**按平方增长** → 本章的 **K-V caching** 针对的就是这一点。

> [!note] 这两条正好对应两条不同的优化路线
> - **二次增长** → 优化的是 **attention 的计算复用**（K-V cache）；
> - **顺序限制** → 优化的是**解码步骤数**（投机/并行解码）。
> 记住这个二分，遇到任何加速技术都能立刻归位。

#### 9.2 Inference Optimization Techniques（p212）

**优化技术的三大目标**（分类框架，务必背）：

| 目标 | 代表技术 | 手段 |
|---|---|---|
| **Reduce compute（减少算力）** | **caching、knowledge distillation、early exit** | 各自策略不同，见下文 |
| **Speed up decoding（加速解码）** | **parallel decoding、speculative decoding** | 提升**吞吐（tokens/秒）** |
| **Reduce storage needs（减少存储）** | **量化 quantization** | 把权重与激活值的存储从 **32 bit 压到 16 / 8 / 甚至 4 bit** |

> [!tip] 作者的态度
> 大多数人**不会自己实现**这些技术，而是依赖第三方工具；但**理解技术与其中的权衡（tradeoffs）**,能帮你在各种方案之间做出正确选择。

##### 9.2.1 Techniques for Reducing Compute（p212）

减少推理算力的三条路径：

- **用额外存储换算力** → 如 **caching**；
- **推理时直接放弃某些运算** → 如 **early exit**；
- **从大模型派生小模型，尽量保留大模型的特性与能力** → 如 **knowledge distillation**。

###### 9.2.1.1 K-V Caching（p213）

**动机**：第 1 章说过 **LLM 没有会话记忆**——**每一轮对话都要把之前的对话历史拼进输入**。这导致：

- 每次请求里 prompt 都**包含大量重复内容** → **同样的计算被反复执行**；
- 而自回归解码中，**每个 token 都是"全部输入 + 已生成 token"的函数** → **大量重复计算（duplicative computation）**。

**做法**：把 Transformer **自注意力块中的 K（keys）和 V（values）缓存下来复用**，即 **K-V cache**（呼应第 4 章的 Q/K/V）。

**两个典型场景**：

| 场景 | 缓存对象 |
|---|---|
| **影评情感分析**：每条影评都要带上一段很长的"如何分析情感"的详细指令 | 缓存**指令 token** 的 K-V，避免每条影评都重算 |
| **产品手册问答助手**：回答产品手册里的问题 | 缓存**产品手册 token** 的 K-V，任何需要带上手册的请求都可直接复用 |

> [!tip] 被低估的用法
> **缓存让"在 prompt 里塞大量 few-shot 示例"变得可行**，这**有时是[[微调]]的轻量替代方案**。

> [!warning] 本质权衡：用存储换算力
> **K-V cache 可能大得不可行，尤其在长序列下。** 所以厂商通常会**限制缓存的有效时长**，或**按缓存时长向用户计价**。

**厂商支持**：Google Gemini、Anthropic Claude 都通过 API 提供缓存，叫 **context caching**；**缓存 token 只计费一次**，大幅降低成本。

**Claude context caching 请求示例（verbatim）**：

```json
{
    "model": "claude-3-5-sonnet",
    "max_tokens": 1024,
    "system": [
      {
        "type": "text",
        "text": "<System Prompt>"
      },
      {
        "type": "text",
        "text": "<Product Manual>",
        "cache_control": {"type": "ephemeral"}
      }
    ],
    "messages": [
      {
        "role": "user",
        "content": "Which battery should I use for the G-8 Ultra?"
      }
    ]
  }'
```

- `cache_control` 参数用来指定**系统提示词与产品手册需要被缓存**。
- 成书时 **Claude 的缓存默认存活 5 分钟**（每次命中会刷新）。
- **工程要点**：**把可缓存的内容放在 prompt 的开头（prompt prefix）**——因为缓存是按前缀匹配的，中间插入变动内容会导致缓存全部失效。

> [!note] 适用场景判断
> 缓存价值最大的场景：**指令在大量调用中重复**，或**上下文窗口里装了 API 文档、[[RAG]] 输出这类需要跨多次调用持续存在的数据**。

###### 9.2.1.2 Early Exit（p214）

**原理**：第 4 章说过 Transformer 由**重复的 block（层）**组成，每层的输出是喂给上一层的**中间表示**。→ **在中间某一层就退出推理，把该层的中间表示当作最终输出**，即 **early exit**。

> [!info] 建议复习原书图表：第 215 页 - 图 9-1 Early exit in practice
> 图 9-1 展示**输入序列在中间层被"截断"输出**的流程。**核心结论：并非所有输入都需要走完所有层；简单样本在浅层就已经"想明白了"，深层的额外计算是浪费。**

**两种粒度**：

| 粒度 | 做法 | 复杂度 / 速度 |
|---|---|---|
| **Sequence-level（序列级）** | **整个输入序列**的前向传播在某一层停止，以该层中间表示作为最终输出。退出层可**预先固定**，也可**根据输入动态决定** | 简单、快 |
| **Token-level（token 级）** | **同一序列中的不同 token 可以在不同层退出** | **实现更复杂**，且**比序列级更慢**，但**更细粒度、更有效** |

**序列级动态退出的实现路线**：

- **加可训练模块**：如第 7 章所示，在**每一层之上训练 adapter**，用它们**预测是否可以在当前层退出**。
  - 例子：**FastBERT** 在每层实现模块，学习一个**二分类问题（退出 or 不退出）**。
- **不加可训练模块**：**Sun et al. 的 HashEE（hash-based early exiting）**——用**一批标注了"该序列应在哪层退出"的序列**作为依据，为新输入序列决定退出层。假设是：**相似的序列应该在相同的层退出**。

**token 级退出的实现**：

- 同样是二分类器，但**在每一层、对每一个 token 都判断一次**，而不是对整个序列判断一次。
- 代表工作：**Schuster et al. 的 CALM（Confident Adaptive Language Modeling）**。

> [!warning] token 级 early exit 的隐藏坑
> 自注意力子块中，**一个 token 的表示是用同层所有其它 token 的表示算出来的**。但如果用了 token 级 early exit，**序列中有些 token 可能在该层之前就已经退出了** → 这一层拿不到它们的表示。
> **最简单的解法：把已退出 token 的表示复制到它之上的每一层。**

> [!tip] 权衡与定位
> **early exit 用性能换算力**，但**通过学习"在最优层退出"可以把性能损失降到最小**。
> **动态 early exit 属于 dynamic inference（动态推理）**一族——**推理算力根据输入特征动态决定**。这一族里另一个重要例子就是第 4 章的 **MoE**：**路由函数只挑选一小部分专家模块执行推理**，从而减少算力。

**书中练习（值得自己做）**：对任意一个 7B 开源模型，在**层数的第 75 百分位**做静态 early exit，评估：性能有何变化？延迟收益多少？

###### 9.2.1.3 Knowledge Distillation（p217）

**回顾**：第 5 章提到过 **DistilBERT** 这类蒸馏版模型——**更小的模型去逼近它所蒸馏的大模型的能力**，从而**推理更快**。

**术语**：**base model 称为 teacher model（教师）**，**蒸馏出来的称为 student model（学生）**。

> [!info] 建议复习原书图表：第 217 页 - 图 9-2 Knowledge distillation
> 图 9-2 展示**"查询 teacher → 得到蒸馏数据集 → 训练 student"**两步流程。**核心结论：蒸馏的关键不在训练算法，而在"蒸馏数据集怎么造"——teacher 的哪些输出才算"知识"。**

**第一步：Distillation data preparation（蒸馏数据准备）**

| 方式 | 做法 | 备注/局限 |
|---|---|---|
| **Unsupervised generation** | 用**指令和/或示例**提示 teacher 去解任务，teacher 的回复构成蒸馏数据集 | 常用来把 **CoT、指令遵循**教给小模型——要求 teacher **把通向答案的思考过程也写出来** |
| **Data augmentation** | 给 teacher 一组**种子 input-output 示例**，teacher 生成**相似的** input-output 示例构成数据集 | ⚠️ **这里 input 和 output 都是 teacher 生成的**；局限是 **teacher 无法生成足够多样的样本** |
| **Intermediate representations（白盒蒸馏 white-box distillation）** | 蒸馏数据集由模型的**中间表示**构成（**激活值或输出 logits**），用来把 student 与 teacher 对齐 | 对齐用 **KL 散度**学习（见第 4 章） |
| **Teacher feedback** | teacher 评估 student 的输出并**生成反馈**；可生成**偏好数据**（对 student 输出做质量排序），也可给出**详细的改进指示** | 代表技术：**RLAIF**（第 5 章引入） |
| **Self-teaching** | **teacher 与 student 是同一个模型**。student 逐步精炼自己的输出并用作蒸馏集 | 一种做法：为每个任务**生成多个输出 + 推理步骤，挑最好的**进蒸馏集 |

> [!abstract] 反直觉：需要多少蒸馏样本？
> **Zhou et al. 表明：哪怕只有一千条极高质量的样本，也足以构成一个很强的蒸馏集。**（呼应第 6 章 LIMA 的 "Less Is More for Alignment" 结论）

> [!warning] 与微调、持续预训练一样，**知识蒸馏同样容易遭遇灾难性遗忘（catastrophic forgetting，第 7 章）**。

**第二步：Distillation（蒸馏训练）**

| 技术 | 做法 | 适用 |
|---|---|---|
| **Supervised fine-tuning** | 最简单：student 在蒸馏集上微调，**目标是让其预测与 teacher 对齐** | **黑盒蒸馏**（蒸馏集不含任何内部表示）时的唯一选择 |
| **K-L divergence of output probabilities** | 目标函数 = **最小化 teacher 与 student 输出概率分布之间的 KL 散度** | 需要 teacher 的输出分布 |
| **Internal representation similarity** | 反过来**最大化** teacher 与 student 各方面表示的相似度 | 可做 **layerwise distillation（逐层蒸馏）**，逐层对齐内部表示（见 Liang et al.） |
| **Reinforcement learning** | 用蒸馏数据训练一个**奖励模型**，再让 student **最大化该奖励** | 呼应第 8 章的强化学习 |

**Weak-to-Strong Generalization（OpenAI，Burns et al.）**

- 设定反转：**teacher 比 student 更小/更弱**。
- 流程：小 teacher 在蒸馏数据上微调 → 用**留出部分（held-out）**的数据查询 teacher 得到输出，称为 **weak labels** → 用这些 weak labels **去微调一个大得多、强得多的 student**。
- **发现**：**更强的 student 能够从更弱 teacher 生成的标签中学习**。原因是 **student 可以依赖自己强大的预训练表示，在 weak labels 上微调只是帮它"引出（elicit）"它本来就懂的东西**。
- **意义**：**用小模型生成训练数据，可以简化整体训练流程**（成本大幅下降）。

> [!warning] 选择依据 + 风险
> - 选哪种蒸馏技术，**取决于你能否拿到 teacher 的权重**。拿不到 → **只能做 SFT**；**白盒蒸馏**（要对齐中间表示而不只是输出 token）**很难实现**。
> - **所有蒸馏技术都存在能力退化或灾难性遗忘的风险** → 必须**非常仔细地评估 student**，量化它与 teacher 的能力差距。

**书中练习**：把 **Gemma 2B** 蒸馏成一个**更小但仍能做 CoT 生成**的模型——本章哪种技术更合适？（答案指向 unsupervised generation：让 teacher 输出思考过程）

##### 9.2.2 Techniques for Accelerating Decoding（p220）

**问题**：自回归模型**一次只输出一个 token**，且下一个 token 是**输入 token + 所有已生成 token** 的函数 → **顺序限制：必须等当前 token 生成完才能生成下一个**。能否绕过？→ **speculative decoding（投机解码）** 与 **parallel decoding（并行解码）**。

###### 9.2.2.1 Speculative Decoding（p221）

**核心思路（简单但极其有效）**：

1. 用一个**更小的模型（draft model / 草稿模型）** 生成**若干个后续候选 token**；
2. 再让**主大模型一次性**计算这些候选 token 的**条件概率**，据此**决定接受哪些 token、拒绝哪些 token**；
3. **被接受的 draft token 越多，说明 draft 模型越好。**

> [!info] 建议复习原书图表：第 221 页 - 图 9-3 Speculative decoding in action
> 图 9-3 展示 draft 模型先"猜"一串 token、主模型并行验证并截断接受前缀的过程。**核心结论：主模型一次前向就能验证多个候选 token，把"串行 N 次前向"压缩成"1 次前向 + 少量小模型前向"，从而在输出分布不变的前提下降低延迟。**

**两个关键指标**：

| 指标 | 定义 | 说明 |
|---|---|---|
| **Token acceptance rate（token 接受率）** | draft 模型生成的 token 中**被接受的比例** | **通常达不到 1**——如果达到 1，那就没必要用主大模型了 |
| **Decoding speedup（解码加速比）** | **纯自回归解码** vs **投机解码** 之间的**延迟降低量** | 最终要看的指标 |

**如何构造高接受率的 draft 模型？**

| 方法 | 说明 |
|---|---|
| **DistillSpec（Zhou et al.）** | **从主模型蒸馏出 draft 模型** |
| **Self-speculative decoding（Zhou et al.）** | **draft 模型就是主模型的一部分层（子集）** |
| **REST（retrieval-based speculative decoding，He at al.）** | LLM 输出中常含**常用短语、前缀、套话**，也可能在**引用现成文本** → 这些可以**直接用检索模型从外部数据仓库里取**，不需要语言模型生成 |

> [!note] 原书笔误
> 第 221 页写的是 "**He at al.**"，应为 **He et al.**（REST: Retrieval-Based Speculative Decoding）。

###### 9.2.2.2 Parallel Decoding（p222）

**能否同时生成多个 token？** 两条路线：

**路线 A：多个模型实例并行（靠 prompt 控制）**

- 例：写一篇旅游景点的文章，包含 **Food、Stay、Safety Tips** 等小节。
- 做法：**先让 LLM 列出各个小节，用特殊 token 标记**；然后**这些小节可以并行生成**——**前提是小节之间完全独立**。

> [!info] 建议复习原书图表：第 223 页 - 图 9-4 Parallel decoding workflow
> 图 9-4 展示"先规划出可并行的输出分块 → 并行生成 → 拼接"的工作流。**核心结论：并行解码的可行性取决于任务能否被分解成相互独立的子块，这是一种"用 prompt 结构换并行度"的工程手段。**

**路线 B：Multi-token decoding（同一模型同时生成多个 token）**

- 代表：**Medusa（Cai et al.）**。
- 做法：**在模型上额外增加若干个解码头（decoding heads）**，这些头分别表示**后续要生成的 token**：
  - 标准解码头预测**第 n+1 个** token；
  - 额外解码头分别预测 **n+2、n+3、……** 个 token。

##### 9.2.3 Techniques for Reducing Storage Needs（p223）

**浮点数格式基础**（推理优化的地基，必须懂）：

语言模型前向传播涉及**输入、权重、激活值**的数字。通常用 **FP32（单精度浮点，32 bit = 4 bytes）**表示，由三部分构成：

- **符号位（sign bit）**
- **指数（exponent，8 bits）**
- **尾数/有效数字（mantissa/significand，23 bits）**

**FP32 vs FP16 vs BF16 对照**：

| 格式 | 总位数 | 符号 | 指数 | 尾数 | 可表示范围 | 精度 |
|---|---|---|---|---|---|---|
| **FP32** | 32 | 1 | 8 | 23 | 最大 **$3.4028237 \times 10^{38}$**，最小 $1.175494 \times 10^{-38}$ | **约 7 位十进制有效数字** |
| **FP16** | 16 | 1 | **5** | **10** | 最大 **65,504** | **约 3 位十进制有效数字** |
| **BF16**（brain floating point，Google Brain 发明） | 16 | 1 | **8** | **7** | **与 FP32 相同** | 精度降低 |

> [!warning] FP32 → FP16 是有损转换，**范围和精度双双受损**
> 范围：FP16 上限 65,504 vs FP32 的 $3.4 \times 10^{38}$；精度：32-bit 约 **7 位**，16-bit 只有约 **3 位**。
> **BF16 的设计取舍正好相反：保住范围（指数仍是 8 位），牺牲精度（尾数只剩 7 位）**——训练时不易溢出，这是它成为训练主流格式的原因。
> ⚠️ **较老的 GPU（如 NVIDIA T4）不支持 BF16。**

> [!note] 原书笔误
> 第 223 页把 FP32 的最小值写成 "**1.175494 × 1038**"，漏了负号，应为 **$1.175494 \times 10^{-38}$**（指最小正规格化数）。

**量化的定义**：把数字**从高精度格式转换为低精度格式**的过程。也可以把 32-bit 量化到 **8-bit 整数（int8）**：

- **内存需求降低 4 倍**，代价是精度再降；
- **int8 只能表示 –127 到 127 之间的数，没有小数点**。

###### 9.2.3.1 Symmetric Quantization（p224）

**定义**：**原格式中的 0 映射到整数表示中的 0**（fp32 的 0 量化到 int8 后仍是 0）。

**最常用实现：absmax quantization**

- 若已知（或能估计）需要表示的数值范围，取**绝对最大值（absolute maximum）**，把它映射到 int8 的最大值 **127**；
- **绝对最大值的负数**映射到 int8 的最小值 **–127**；
- 其余数字**按 scale 映射**。

> [!info] 建议复习原书图表：第 225 页 - 图 9-5 Absmax quantization
> 图 9-5 展示一个 FP32 数值被 absmax 量化到 int8 的映射过程。**核心结论：absmax 是一种以 0 为中心的线性缩放，对称量化只需一个 scale 因子，实现最简单、硬件最友好。**

###### 9.2.3.2 Asymmetric Quantization（p225）

**定义**：**原格式中的 0 不保证映射到整数表示中的 0**。

**常用做法**：取需要表示的**最小值与最大值**，分别映射到 int8 的 **–127** 与 **127**。

- 例：若要表示的范围是 **–23 到 87**，则 **–23 → –127**，**87 → 127**。
- 代价：**需要额外的零点（zero-point）参数**，但**能更充分利用量化区间**（当分布不以 0 居中时，如激活值经 ReLU 后全为正）。

> [!warning] 离群值（outliers）会破坏量化
> 如果要表示的范围内**包含离群值，它们会"扫兴"（play spoilsport）**——把整个 scale 拉大，导致正常值挤在很小的区间里，精度崩塌。
> **解法：裁剪（clipping）离群值**，让所有离群值都由同一个最大/最小值表示。

**量化在实践中的用法**：

- 通常**在训练之后应用**（即 PTQ，post-training quantization）；
- **权重和激活值都可以量化**。

| 对象 | 难度 | 原因与做法 |
|---|---|---|
| **权重（weights）** | **容易得多** | **权重事先已知** → 可以提前算好**范围、离群值、缩放因子**等量化算法所需的统计量 |
| **激活值（activations）** | 难 | 运行时才知道分布。按可容忍延迟选择：<br>**dynamic scaling**：**在推理时逐层动态计算** range/outlier 等统计量 → 更准但更慢<br>**static scaling**：用一个**参考校准数据集（calibration dataset）**估计统计量 → **推理更快，但可能产生更多量化误差** |

**延伸阅读**：Maarten Grootendorst 的 "A Visual Guide to Quantization"。

**书中练习（强烈建议实操）**：在书中 GitHub 数据集上，**用 float32 / float16 / bf16 / int8 四种模式跑 Llama 3.1**，分别测算**推理时间、性能、存储需求**的影响，并回答：**对你选的数据集，量化值得吗？**

另有一个数值练习：取 `2.3888888, 0, 34.444, 12.3486*10^4, –1223.4566` 这几个数，在 float32 下做算术运算，再分别在 float16 / bf16 / int8 下重做，观察**每一级量化损失多少精度**。

#### 9.3 Summary（p226）

- 分析了 LLM **推理瓶颈的成因**；
- 覆盖三大类技术：**减少算力（caching、early exit、知识 distillation）**、**减少存储（[[量化]]）**、**加速解码（speculative / parallel decoding）**；
- 下一部分（Part III）进入**应用层**：LLM 应用范式，以及构建完整应用的各种细节（[[RAG]]、[[Agent]]）。

> [!abstract] 本章决策速查表
> | 你的痛点 | 首选技术 | 代价 |
> |---|---|---|
> | 每条请求都带同一大段指令/文档 | **K-V caching / context caching** | 额外显存；缓存有 TTL |
> | 模型层数太多、大部分样本很简单 | **early exit（序列级优先）** | 性能下降，需学习退出层 |
> | 想要一个更小更快的模型 | **知识蒸馏**（白盒 > 黑盒） | 能力退化 / 灾难性遗忘，需严格评估 |
> | 单请求延迟高（自回归串行） | **speculative decoding** | 需额外 draft 模型，收益取决于接受率 |
> | 输出天然可分成独立块 | **parallel decoding（prompt 分块 / Medusa）** | 需要任务可分解；Medusa 需改模型结构 |
> | 显存/存储装不下 | **量化（优先权重量化 → 再考虑激活量化）** | 精度损失；离群值需裁剪 |

## 第三部分 LLM Application Paradigms（p249）

> [!abstract] Part III 主线
> 前两部分把 LLM 当**独立概念**研究；这一部分转向**应用层**：**LLM 如何集成进更大的软件系统**。主线是两个范式 —— **[[RAG]]（检索增强生成）** 与 **[[Agent]]（智能体）**。

### 第 10 章 Interfacing LLMs with External Tools（p229）

> [!tip] 本章定位
> 前两部分证明了独立 LLM 能解很多任务；但要在一个组织里真正释放能力，**必须接入已有的数据与软件生态**。与传统软件不同，**LLM 能自主产生动作去和生态中的其它组件交互**——这种柔性在软件史上前所未见，解锁了大量过去认为不可能的用例。

#### 10.1 LLM Interaction Paradigms（p230）

##### 10.1.0 为什么必须接外部工具：LLM 的四条硬限制（p229）

| 限制 | 说明 |
|---|---|
| **知识截止（knowledge cutoff）** | 重训 LLM 或持续更新**太贵** → 模型**对近期事件一无所知** |
| **数学不完全可靠** | 尽管在进步，LLM **并非总能算对** |
| **无法保证事实性、无法准确引用来源** | 这是第 8 章幻觉问题的另一面 |
| **喂自己的数据很麻烦** | **微调并不容易（nontrivial）**，而 **in-context learning 受有效上下文窗口长度限制** |

> [!note] 作者的判断
> 全书反复出现的**整合效应（consolidation effect）**正在把我们带向一个"这些限制可能在模型内部就被解决"的未来（除非撞上技术墙）。但**我们不必等到那一刻**——**今天就可以把任务和子任务卸载（offload）给外部工具**。

**给定一个任务，可选的六种解法**（前三种不与环境交互，后三种交互）：

| # | 做法 | 是否交互 |
|---|---|---|
| 1 | LLM **只用参数里编码的记忆与能力**解题 | 否 |
| 2 | **把所有需要的上下文塞进 prompt**，LLM 结合上下文解题 | 否 |
| 3 | LLM 缺信息/技能 → **更新模型参数**（第 6-8 章的微调等） | 否 |
| 4 | 不知道先验地需要什么上下文 → **自动抓取相关上下文插入 prompt**（**passive approach**） | ✅ |
| 5 | **显式指示 LLM 如何与外部工具/数据存储交互**，LLM 照做（**explicit approach**） | ✅ |
| 6 | LLM **自行分解任务、与环境交互收集信息、把不会做的子任务委派给外部模型与工具**（**autonomous approach**） | ✅ |

**外部实体的两大类**：**data stores（数据存储）** 与 **software/models（软件/模型）**，**合称 tools（工具）**。

> [!tip] 术语约定（全书通用，务必记住）
> - **query**：用户发给 LLM 的请求；
> - **document**：从外部数据存储检索出来的**文本单元**——**可以是整篇文档、passage、段落，也可以是句子**。

##### 10.1.1 Passive Approach（p231）

> [!info] 建议复习原书图表：第 231 页 - 图 10-1 An LLM passively interacting with a data store
> 图 10-1 展示"用户 query → 检索引擎查数据存储 → 相关文档拼进 prompt → LLM 作答"的单向流程。**核心结论：LLM 全程被动，它甚至不知道 prompt 里内容的来源——这正是 [[RAG]] 的最简形态。**

**典型用例**：

- 公司**内部知识库**（散落在大量 Notion 文档里）的**问答助手**；
- **航空公司客服机器人**（回答航班状态、订票政策）。

**需要的两类组件**：

1. **Data stores（数据存储）**：装着所需信息。**可以是数据库、知识图谱、[[向量数据库]]，甚至只是一堆文本文件**。数据在其中被**表示（represented）与索引（indexed）**以提高检索效率。
2. **Retrieval engines（检索引擎）**：给定 query 从数据存储中检索相关数据。**可以由 LLM 驱动，也可以简单到只是一个关键词匹配算法**。

**流程**：用户发出 query → 检索引擎找出**最相关**的文档/文本片段 → **确认它们能塞进 LLM 的上下文窗口**后，与 query 一起喂给 LLM → LLM 基于 prompt 中提供的相关上下文作答。

**这就是 [[RAG]]**（虽然第 12 章会说明 RAG 是**更宽泛**的概念）。

> [!warning] 本范式的本质特征
> **LLM 在交互中是被动的（passive）**——它只是对 prompt 作出回应、给出答案，**并不知道 prompt 里内容的来源**。
> 常用于构建 **QA 助手 / 聊天机器人**，这类场景**需要外部信息才能理解对话的上下文**。

##### 10.1.2 The Explicit Approach（p232）

> [!info] 建议复习原书图表：第 232 页 - 图 10-2 The explicit interaction approach in action；第 233 页 - 图 10-3 一个 AI 数据分析师的固定交互序列
> 图 10-2 展示 LLM 依据**预编程条件**主动调用工具；图 10-3 给出一个"自然语言 → SQL → 代码解释器 → 可视化"的三步固定序列。**核心结论：交互序列是预先确定、基于规则的，LLM 对"下一步做什么"没有任何自主权（no agency）。**

**与 passive 的区别**：LLM **不再是被动参与者**——我们**显式指示它如何、何时调用外部数据存储与工具**，它按**预编程的一组条件**与环境交互。

**何时推荐**：**交互序列固定、范围有限、且最好只涉及很少几步**的时候。

**示例：AI 数据分析师助手的交互序列**

1. 用户用自然语言提出"可视化某些数据趋势"的查询；
2. LLM 生成 **SQL** 来取回解答该查询所需的数据；
3. 拿到数据后，LLM 用它生成**可由代码解释器运行的代码**，产出统计或可视化。

> [!tip] 作者推荐
> **如果你要构建可靠性要求更严格（stricter reliability requirements）的健壮应用，我推荐这个范式。** —— 因为**序列是预先确定且基于规则的**，可预测、可测试。

##### 10.1.3 The Autonomous Approach（p233）

> [!info] 建议复习原书图表：第 233 页 - 图 10-4 A typical autonomous LLM-driven agent workflow
> 图 10-4 展示"用户自然语言需求 → LLM 分解子任务 → 同步/异步求解 → 综合最终答案"的闭环。**核心结论：LLM 自己决定每一步做什么，这是最通用也最危险的范式。**

**典型工作流（4 步）**：

1. 用户用自然语言表述需求，**可选地指定期望的答案格式**；
2. LLM **把用户 query 分解成可管理的子任务**；
3. LLM **同步或异步地**求解每个子任务：
   - 能用**自己的记忆和知识**解的，就自己解；
   - 自己答不了的子任务，**从可用工具列表里挑一个工具调用**；
   - **尽可能把已执行子任务的输出作为其它子任务的输入**；
4. LLM **用各子任务的解综合出最终答案**，并**按要求的输出格式**生成。

> [!danger] 作者的明确警告（必考）
> 这个范式**通用到能覆盖几乎任何用例**，但**也极其危险——我们给 LLM 赋予了过多的责任与自主权（agency）**。**在当下这个时点，我不建议把它用于任何 mission-critical（关键任务）应用。**
>
> **为什么？——"99% 问题"**：**人类常常低估应用所需的准确率要求**。很多用例下，**99% 的正确率仍然不够**，尤其是**失败不可预测、且那 1% 的失败可能是灾难性的**。
> 这个 **99% 问题长期困扰自动驾驶汽车**，并阻碍了它们的普及。
>
> **这不意味着不能部署自主 LLM agent——我们需要的是：① 巧妙的产品设计，把用户与失败隔离开；② 健壮的 human-in-the-loop 范式。**

#### 10.2 Defining Agents（p234）

> [!warning] 概念漂移警告
> 随着 LLM agent 的炒作升温，"agent"的**口语定义已经从传统定义开始膨胀**——因为**真正的 agentic 系统很难建**，于是存在**移动球门（shift the goalposts）**的倾向：**把"尽力而为"的系统也宣称成 agentic**，尽管它们技术上并不满足要求。**本书坚持更保守的定义。**

**本书定义**：
> **LLM-driven software systems that are able to interact with their environment and take autonomous actions to complete a task.**
> （由 LLM 驱动、能够与其环境交互、并**采取自主行动来完成任务**的软件系统。）

**两大关键特征**：

| 特征 | 说明 |
|---|---|
| **Their autonomous nature（自主性）** | **执行任务所需的步骤序列无需向 agent 事先指定**。Agent 可以**在人类没有提示的情况下，自行决定执行任意动作序列** |
| **Their ability to interact with their environment（环境交互能力）** | Agent 可连接**外部数据源与软件工具**，从而**检索数据、调用工具、执行代码、并在适当时给出指令**以完成任务 |

> [!note] 定义分歧
> **很多"agent"的定义并不要求自主性**——按那些定义，**遵循 explicit 范式的应用也能叫 agent**（只不过是非自主 / 半自主 agent）。本书不用这种宽泛定义。

**这个范式的威力（值得体会一下）**：如果 agent 收到一个**它不知道怎么解（并且它知道自己不知道）**的任务，它**不必直接放弃**——它可以**通过搜索网页或知识库找线索，甚至收集数据并微调一个模型**来学会解这个任务。

> [!warning] 现实与理想的差距
> **当前的自主 agent 实际能达成的很有限**：**容易卡进循环、采取错误动作、无法可靠地自我纠正**。
> **更务实的做法是构建"部分自主"的 agent**——**通过 agent 编排软件或 human-in-the-loop，在整条工作流上给 LLM 提供引导**。本章后续聚焦**能可靠解决较窄一类任务的实用 agent**。

#### 10.3 Agentic Workflow（p235）

**示例问题**：*"Who was the CFO of Apple when its stock price was at its lowest point in the last 10 years?"*（苹果股价在过去 10 年最低点那天的 CFO 是谁？）

**设定**：agent 可访问 **web**、含**股价信息的 SQL 数据库**、含 **CFO 任期信息的知识库**；连着**代码解释器**可生成并运行代码；有**金融 API**；**系统提示词里写明了它拥有的所有工具与数据存储**。

**求解步骤（7 步，重要——这是"任务分解"的教科书案例）**：

1. 要算日期范围，**需要当前日期**。若系统提示词里没有 → **上网搜当前日期**，或**生成返回系统时间的代码**交给代码解释器执行。（**步骤 1、2 可以合并成一个程序。**）
2. 用当前日期，通过**简单算术（自己算或生成代码）**算出日期范围的另一端。
3. 在可用数据存储列表里**找到含股价信息的数据库表** → **取回该表的 schema，插进 prompt** → 生成 **SQL 查询**，找出过去 10 年股价最低的日期。
4. 拿到日期后，需要找**那天苹果的 CFO**。可**调用搜索引擎 API**检查是否有对该日 CFO 的明确提及。
5. 若搜索引擎查不到 → 在工具列表里**找一个金融 API**，**取回并把 API 文档插进上下文** → **生成并调用代码**去取"苹果历任 CFO 及其任期"。
6. 用**算术推理能力**找出与最低股价日期相匹配的 CFO 任期。
7. 生成最终答案；**若指定了输出格式，尽量遵守**。

**变体**：可以对模型微调，让它**直接生成 API 调用或 SQL 查询的代码，无需先从数据存储/API 取回 schema**。

**核心概念：Task decomposition（任务分解）**
要让模型执行上述序列，它首先得**明白该任务需要分解成一系列子任务**——这就是**任务分解**。**任务分解与规划可以由 LLM 自己完成，也可以卸载给外部工具。**

> [!question] 书中练习（强烈建议自己跑）
> 用 **ChatGPT / Perplexity / Gemini** 这些能联网的消费级工具试解"苹果 CFO"问题：**能答对吗？卡在哪一步？** 提示：**在任务序列中越早失败，越难恢复。**
> 再**不用 LLM、只用网页搜索**自己解一遍——你会发现**即使是金融领域专家也要好几次搜索才能找到答案**。

#### 10.4 Components of an Agentic System（p237）

> [!info] 建议复习原书图表：第 237 页 - 图 10-5 A production-grade agentic system
> 图 10-5 是本章的"总装图"，展示生产级 agentic 系统的六大组件如何互联。**核心结论：agent 不是一个模型，而是"模型 + 工具 + 数据存储 + 循环提示 + 护栏/验证器 + 编排软件"的系统工程问题。**

**六类组件**：**Models / Tools / Data stores / Agent loop prompt / Guardrails and verifiers / Orchestration software**

##### 10.4.1 Models（p238）

- 语言模型是 agentic 系统的**骨干（backbone）**，**负责其自主性与解题能力**。
- **单个 agentic 系统可以由多个语言模型组成，各司其职**。
  - 例：一个模型解用户任务，**另一个模型把它的输出转成用户要求的结构化形式**。

> [!tip] 成本控制的关键手段
> **Agentic 工作流会消耗大量 token，成本可能高到不可接受。** 为了控制成本，**考虑使用多个不同规模的模型，让更小（更便宜）的模型承担更简单的任务**。关于如何在这些模型间做**分工（division of labor）**，详见第 13 章。

- 更一般地：**可以为 agentic 工作流的每个部分配备专用模型**：如**代码 LLM 负责生成代码**、**针对单个工作流步骤微调的专用模型**负责对应步骤。这种设置可视为一种**多 agent 架构（multi-agent architecture）**。

> [!info] 建议复习原书图表：第 238 页 - 图 10-6 An agentic system with multiple LLMs
> 核心结论：**多模型 / 多 agent 的动机一半是能力（专用模型更强），一半是成本（小模型干简单活）。**

- **任何类型的模型（包括非 LLM）都可以插进 agentic 系统**去解特定任务，例如**规划阶段可以用符号规划器（symbolic planners）**。

##### 10.4.2 Tools（p239）

**定义**：**可以被 LLM 调用的软件或模型**称为 tools。**LangChain、LlamaIndex 这类库提供了到各种软件接口的连接器（connectors）**——代码解释器、搜索引擎、数据库、ML 模型、各种 API。

**① Web search（verbatim）**

```python
from langchain_community.tools import DuckDuckGoSearchRun
query = "What's the weather today in Toronto?"
search_engine = DuckDuckGoSearchRun()
output = search_engine.run(query)
```

响应可以**回喂给语言模型**做进一步处理。LangChain 为 **Google、Bing、DuckDuckGo** 等主流搜索引擎提供连接器。

**② API connectors（Wikipedia，verbatim）**

```python
!pip install wikipedia
from langchain.tools import WikipediaQueryRun
from langchain_community.utilities import WikipediaAPIWrapper
wikipedia = WikipediaQueryRun(api_wrapper=WikipediaAPIWrapper())
output = wikipedia.load("Winter Olympics")
```

- `load()` 在 Wikipedia 上执行搜索，**返回 top-k 结果的页面文本与元信息**（**top-k 默认 3**）。
- 也可用 `run()`，**只返回 top-k 匹配的页面摘要**。

**③ Code interpreter（verbatim）**

```python
from langchain_experimental.utilities import PythonREPL
python = PythonREPL()
python.run("456 * 345")
```

> [!danger] 安全红线
> **对"LLM 为响应用户 prompt 而生成的代码"要保持警惕——用户可以诱导模型生成恶意代码！**（这是 [[Agent]] 系统最现实的攻击面之一，必须沙箱化。）

**④ Database connectors（verbatim）**

```python
import sqlalchemy as sa
from langchain_community.utilities import SQLDatabase
DATABASE_URI = <database_uri>
db = SQLDatabase.from_uri(DATABASE_URI)
output = db.run(
    "SELECT * FROM COMPANIES WHERE Name LIKE :comp;",
    parameters={"comp": "Apple%"},
    fetch="all")
```

- `run()` 执行给定 SQL 查询并**以字符串形式返回结果**。
- 注意这里用了**参数化查询**（`:comp` + `parameters`），这是防止 SQL 注入的正确写法。
- 想要更多定制性，**可以 fork LangChain 的连接器并改造自用**。

**让 LLM 知道并使用工具的三步机制**：

1. **告知可用工具**：把工具的**名称与简短描述**（即 **tool list**）通过**系统提示词**给 LLM。
2. **选对工具**：例如下一步是"查芝加哥今晚天气"，那**必须调用 web search 而不是 Wikipedia**。
3. **底层实现**：**工具调用通常是通过 LLM 生成"表示进入工具调用模式的特殊 token"来实现的**，同时生成**代表待调用的工具函数与参数的 token**。**真正的工具调用由 agent 编排框架执行。**

**LangChain 中把工具挂给 LLM（verbatim）**

```python
from langchain.agents import initialize_agent, Tool
from langchain.agents import AgentType
from langchain_community.tools import DuckDuckGoSearchRun
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage
search_engine = DuckDuckGoSearchRun()
model = ChatOpenAI(model="gpt-4o")
tools = [
       Tool(
           name="Search",
           func=search_engine.run,
           description="search engine for answer factual queries"
       )
   ]
agent = initialize_agent(tools, model, verbose=True)
agent.run("What are some tourist destinations in North Germany?")
```

**原生工具调用能力**

- **部分模型自带原生 tool-calling**；没有的话，**可以微调 base 模型赋予它工具调用能力**。
- **Llama 3.1 Instruct（8B / 70B / 405B）** 是开源模型中**原生支持工具调用**的例子。
- Llama 3.1 **原生支持三个工具**：**Brave web search、Wolfram|Alpha 数学引擎、代码解释器**——通过在系统提示词里定义来激活（verbatim）：

```
<|begin_of_text|><|start_header_id|>system<|end_header_id|>
Environment: ipython
Tools: brave_search, wolfram_alpha
Give responses to answers in a concise fashion. <|eot_id|>
```

追加用户 prompt：

```
<|start_header_id|>user<|end_header_id|>
How many medals did Azerbaijan win in the 2024 Summer Olympics?
<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

Llama 3.1 返回的工具调用（verbatim）：

```
<|python_tag|>brave_search.call(query="How many medals did Azerbaijan win in
the 2024 Summer Olympics?")<|eom_id|>
```

- `<|python_tag|>`：Llama 3.1 生成的**特殊 token，表示它正在进入 tool-calling 模式**。
- `<|eom_id|>`：表示**模型尚未结束本轮，会等待被喂入工具调用的结果**。

**自定义工具（推荐用 JSON 描述，verbatim）**

```
<|start_header_id|>user<|end_header_id|>
Here is a list of tools available.
While invoking a tool, respond in JSON. The format is as follows:
{"tool_name": tool name, "arguments": dictionary with keys representing
argument names and values representing argument values}.
{
    "type": "local_function",
    "function": {
    "name": "find_citations",
    "description": "Find the citations for any claims made",
    "parameters": {
        "type": "object",
        "properties": {
        "claim_sentence": {
            "type": "string",
            "description": "A sentence in the input representing a claim"
        },
        "model": {
            "type": "string",
            "enum": ["weak", "strong"],
            "description": "The type of citation model to use. A weak model is
            preferred if the claim sentence contains entities and numbers. "
        }
        },
        "required": ["claim_sentence", "model"]
    }
    }
}
```

> [!tip] 工具多了怎么办？
> **把工具的详细描述放进数据存储，只在被选中时才检索出来。prompt 里只需放工具名 + 简短描述。**（这正是 [[RAG]] 思路在工具管理上的复用）
>
> **真正的工具调用由 agent 编排软件执行**；Llama 3.1 配套 **llama-stack-apps** 库来支撑 agentic 工作流。

**复杂工具调用（以数据库为例）**：要让 LLM 生成正确的 SQL，**必须在系统提示词里提供数据库表的 schema**；**表太多时，schema 可由 LLM 按需检索**。

> [!tip] 专用模型路线
> **可以为"代码/SQL 生成"配一个专用模型：通用模型先生成"期望结果的文本描述"，再把这个描述喂给代码 LLM 或在 text-to-SQL 上微调过的 LLM。**
> 对**大规模或高风险应用**，可以微调模型让它更擅长工具使用——推荐配方：**Qin et al. 的 ToolLLaMA**。

**书中练习**：为 Llama 3.1 创建 5 个自定义工具并用 JSON 在 system prompt 里给出定义：查询 Wikipedia API、查询 arXiv API、摄氏转华氏、把输入存成文本文件、复制文件。**观察工具是否被正确调用；若没有，修改工具描述看是否改善。**（→ 工具描述质量直接决定调用准确率）

##### 10.4.3 Data Stores（p244）

Agent 通常需要与几种数据源交互：**prompt repositories（提示词库）、session memory（会话记忆）、tools data（工具数据）**。

**① Prompt repository（提示词库）**

- 定义：**一批详细提示词的集合**，每条指示语言模型**如何执行某个特定任务**。
- 做法：**如果能预判生产环境中 agent 会被要求执行哪类任务**，就可以**预先构造好提供详细解法指令的提示词**；提示词里**甚至可以包括"如何推进某个特定工作流"的指示**。

**示例：数字比较的固有缺陷**

```
许多语言模型连基本的算术/比较都做不好，比如：
Is 9.11 greater than 9.9?
直到最近，即使是最先进的语言模型也声称 9.11 大于 9.9。
（这个缺陷在社交媒体上传开后，它们才被更新修复。）
```

**用详细提示词缓解（verbatim）**：

```
Prompt: If you are asked to compare two numbers using the greater than/lesser than
operation, then perform the following:
Take the two numbers and ensure they have the same number of decimal places. After
that, subtract one from the other. If the result is a positive number, then the first num-
ber is greater. If the result is a negative number, then the second number is greater. If
the result is zero, the two numbers are equal.
```

agent 遇到含数字比较的任务时，**先从提示词库里检索这条提示词**，从而克服其固有局限。

> [!question] 为什么不干脆把所有提示词都塞进上下文窗口、省掉检索？
> 三个原因：
> 1. **提示词可能太多，塞不进上下文窗口**；
> 2. **token 很贵**，塞进与当前任务无关的提示词**很低效**；
> 3. **语言模型能同时遵守的并发指令是有限的**，所以**按需检索更高效**。
>
> 提示词里也可以包含 **input-output 示例（即第 1 章的 few-shot learning）**，agent 按需检索使用；**如何有效检索相关示例见第 12 章**。

**② Session memory（会话记忆）**

- 我们希望**存下 agent 在当前及过去会话中执行的步骤日志**；这些日志还可以**加上来自验证流程（自动的与人工的）的反馈**。
- agent 随后**检索会话日志**以**更好地理解上下文**，并**作为决定当前工作流下一步动作的指引**。

**示例：巴黎气温查询的完整会话历史（verbatim 结构）**

```
User prompt: Is it going to be warmer tomorrow than today in Paris? Give me details in
Celsius.
LLM observation: The user has a preference for Celsius units for temperature data.
LLM Output: Let's perform this step-by-step.
1. First, let's retrieve today's temperature.
2. Next, let's retrieve tomorrow's temperature.
3. We calculate the difference and generate the answer.
External verifier: Task decomposition is correct
Tool selection: <WeatherAPI> selected
Tool info retrieval: Retrieve information relevant to the query Find temperature data
from <WeatherAPI>
Tool invocation: get_temperature_curweek(Paris)
Tool output : Weather data - Paris…
LLM output: Today's temperature is 27 degrees Celsius. Tomorrow's forecast is 23
degrees Celsius. Therefore, tomorrow is not going to be warmer in Paris than today.
External Verifier: Arithmetic operation is correct.
Agent: LLM output is dispatched to the user
User feedback: User marked this as correct
```

> [!tip] 两点进阶用法
> - **多级日志**：定义多个日志级别，检索时可以**取回整个会话的全部日志，或只取重要步骤**（取决于指定的日志级别）。
> - **gold-truth 示例**：除会话历史外，**还可以给 agent 提供代表"正确工作流"的真值训练示例**，让 agent 在**测试时**用它来引导自己的轨迹（trajectory）。
> - 会话记忆也可以包含**人与 agentic 系统之间的交互记录**，用于**个性化**模型（详见第 12 章）。

**可观测性工具**：**LangSmith、Langtrace、OpenLLMetry** 等（多为 freemium 模式）。

**③ Tools data（工具数据）**

- 定义：**调用工具所需的详细信息**——**数据库 schema、API 文档、API 调用样例**等。
- agent 决定调用某工具时，**从工具数据存储中检索相应的工具信息**。
- 例：SQL 工具 → 从工具数据里取 **database schema**（**表与列的信息、每列的描述与数据类型，可选地还有索引与主键/外键信息**）。

> [!tip] 可以微调 LLM 在"代表你数据库合法 SQL 查询"的数据集上，**从而有可能在生成查询前无需再查 schema**。

**小结：agent 使用数据存储的三种方式**
① 从 **prompt repository** 取提示词与 few-shot 示例；
② 从**会话历史**取过往工作流与中间输出，用于更好的个性化上下文理解与工作流引导；
③ 从**工具文档**取信息以正确调用工具。
此外 agent 还能访问**外部知识（web、数据库、知识图谱等）**——**从这些来源检索正确信息本身就是一个完整的子系统**，见第 11、12 章。

##### 10.4.4 Agent Loop Prompt（p247）

**问题**：LLM **没有会话记忆**，但**一条典型的 agentic 工作流依赖好几次 LLM 调用** → 需要一种机制**提供会话状态信息、以及告知 LLM 在会话中当前时刻应扮演的角色**。这个 **agent loop 由一个系统提示词驱动**。

**简单版 agent loop system prompt（verbatim）**：

```
Prompt: You are an AI model currently answering questions. You have access to the
following tools: {tool_description}. For each question, you can invoke one or more
tools where necessary to access information or execute actions. You can invoke a tool
in this format: <TOOLNAME> <Tool Arguments>. The results of these tool calls are
not provided to the user. When you are ready with the final answer, output the answer
using the <Answer> tag.
```

> [!tip] 作者经验
> **我发现这样的提示词对大多数用例已经足够。但如果你觉得模型推理得不对，可以试试 ReAct 提示。**

**ReAct（Reasoning + Acting）** —— 成书时**最流行的 agent loop 提示**（verbatim）：

```
Prompt: You are an AI assistant capable of reasoning and acting. For each question, fol-
low this process:
1. Thought: Reflect on the current state and plan your next steps.
2. Action: Execute the steps to gather information or call tools.
3. Observation: Record the results of your actions.
4. Final Answer: If you have an answer, provide a final response. Else continue the
Thought → Action → Observation → loop until you have an answer.
```

> [!warning] 尽管流行，**ReAct 提示已被证明是脆弱的（brittle）**。

**Reflection（反思）** —— agent loop 中可以加入**自验证或纠正步骤**，由 **Shinn et al. 的 Reflexion 范式**开创。

**Reflection-Llama-3.1 的系统提示词（verbatim）**：

```
Prompt: You are a world-class AI system, capable of complex reasoning and reflection.
Reason through the query inside <thinking> tags, and then provide your final
response inside <output> tags. If you detect that you made a mistake in your reasoning
at any point, correct yourself inside <reflection> tags.
```

- `<reflection>` 标签**供模型自省与自我纠正**。
- **可以指定 `<reflection>` 的触发条件**，例如：**当 agent 连续三次以上执行同一动作时**（这可能意味着它卡在循环里了）。

> [!danger] 反直觉警告
> **基于反思（reflection）的方法，其有效性被夸大了。如果调用过于频繁，可能弊大于利——会让模型反复自我怀疑（second-guess）已有的解。**

##### 10.4.5 Guardrails and Verifiers（p248）

> [!abstract] 两者的分工
> - **Guardrails（护栏）**：保证模型在工作流过程中**不越界** → **安全性**；
> - **Verifiers（验证器）**：保证 agentic 系统的**质量标准**，使其**能够从错误中恢复并自我纠正** → **质量/可靠性**。
>
> **由于 agentic 系统仍处于起步阶段，优秀且放置得当的 verifier 的重要性是至高无上的。**

**Verifier 的形态谱系**：**从简单的 token 匹配工具**，到**微调过的小模型**，再到**符号验证器**；也有把 LLM 当验证器的做法，称为 **"LLM-as-a-judge"**（呼应第 8 章）。

**相关组件：fallback modules（兜底模块）**——**验证失败且重试/修复都无效时激活**。可以简单到一句 *"I am sorry I cannot entertain your request"*，也可以是更复杂的工作流。

###### Safety Guardrails（p249）

**为什么需要**：第 2 章说过，**LLM 主要在人类生成的网络文本上训练，而其中相当大比例含毒性、辱骂、暴力或色情内容**。我们既不希望应用生成**危害用户安全**的内容，也不希望**用户滥用模型**去生成不安全内容。虽然可以用**对齐训练**降低模型输出有害内容的概率，但**无法保证 100% 成功**，因此**必须在推理时设置护栏**。

**库与模型**：**Guardrails**、**NVIDIA 的 NeMo-Guardrails**，以及 **Llama Guard** 这类模型。

**Guardrails 库的重要 data validators**：

| Validator | 作用 | 底层 |
|---|---|---|
| **Detect PII** | 检测**输入与输出文本**中的个人身份信息 | **Microsoft Presidio** |
| **Prompt injection** | 检测某些类型的**对抗性提示**，防止用户滥用 LLM | **Rebuff** 库 |
| **Not safe for work (NSFW) text** | 检测输出中的 NSFW 文本（**脏话、暴力、性内容**）；另有 **Profanity free** 只检测脏话 | — |
| **Politeness check** | 检查输出是否**足够礼貌**；相关的是 **Toxic language** | — |
| **Web sanitization** | 检查输出是否存在**安全漏洞**，比如**是否含有可在浏览器中执行的代码**，并做净化 | **Bleach** 库 |

**校验失败后的七种处置选项**（设计护栏时必须显式选择）：

| 选项 | 行为 |
|---|---|
| **Re-ask** | 让 LLM **重新生成**，prompt 中**明确要求它遵守上次未通过的那条标准** |
| **Fix** | 库**自己修复**输出，不劳 LLM 重新生成；修复可以是**删除或替换**输入/输出的某些部分 |
| **Filter** | 若用的是结构化数据生成，**只过滤掉校验失败的那个属性**，其余照常返回 |
| **Refrain** | **直接不返回输出**，用户收到一个拒绝（refusal） |
| **Noop** | **不采取动作**，但**把校验失败记录下来**以备后续检查 |
| **Exception** | 校验失败时**抛出软件异常**，可写异常处理器激活自定义行为 |
| **fix_reask** | **先自己尝试修复，再对新输出跑校验；若仍失败，才让 LLM 重新生成** |

**PII 护栏示例（verbatim）**：

```python
from guardrails import Guard
from guardrails.hub import DetectPII
guard = Guard().use(
    DetectPII, ["EMAIL_ADDRESS", "PHONE_NUMBER"], "reask")
guard.validate("The Nobel prize this year was won by Geoff Hinton,
who can be reached at +1 234 567 8900")
```

> [!question] 书中练习
> **提取系统提示词（system prompt extraction）是一种流行的越狱方式。你能写一个护栏阻止用户提取系统提示词吗？**

###### Verification modules（p251）

**为什么需要**：LLM 有**推理局限与幻觉**，严重限制鲁棒性；而**生产级应用必须展示一定可靠性才能被用户接受**。

**两条路线**：
① **human-in-the-loop** 人工验证并给反馈 —— 但**现实中并非总是可行或被期望**；
② **外部验证模块**作为 LLM 系统的一部分（最流行的替代方案）。

**案例：金融文档的抽象式摘要（abstractive summarization）应用**

> [!warning] 先破除对单一指标的迷信
> 评估摘要有一些单值量化指标：**BLEU、ROUGE、BERTScore**。
> - **BLEU 与 ROUGE 依赖 token 重叠的启发式规则，已被证明严重不足（woefully inadequate）**；
> - **BERTScore** 这类**施加语义相似度**的技术**更有希望**；
> - 但最终现实是：**摘要的质量带有主观性，需要更整体的（holistic）验证方法**。

**整体式方案：先定义"一份好摘要应满足的标准清单"，再逐条验证。** 本书为金融文档摘要给出的 9 条标准：

| 标准 | 定义 |
|---|---|
| **Factuality（事实性）** | 摘要**事实正确**，不从源文本做出错误的假设或结论 |
| **Specificity（具体性）** | **不过度概括**；避免泛泛而谈，要提供**具体细节**（数字或命名实体） |
| **Relevance（相关性，= precision）** | **摘要中被判定为相关、因而值得保留的句子所占百分比** |
| **Completeness（完整性，= recall）** | **源文档中相关条目被纳入摘要的百分比** |
| **Repetitiveness（重复性）** | 摘要**不应重复**，即使源文档本身有重复 |
| **Coherence（连贯性）** | 通读全篇时，摘要**应清晰呈现源文档内容，同时尽量消除歧义**（本清单中较主观的一条） |
| **Structure（结构）** | 若任务规定了结构（预定义的 section / subsection），生成结果**应遵循该结构** |
| **Formatting（格式）** | 遵循正确格式，例如要求项目符号列表时，所有条目都应有 bullet |
| **Ordering（顺序）** | 条目顺序**不应妨碍理解**；也可指定顺序（如**按时间顺序**） |

**逐条怎么验证（工程配方，极其实用）**：

| 标准 | 验证方法 |
|---|---|
| **Factuality** | 摘要场景**有 ground truth（源文本）** → 对摘要每个句子，检查**给定源文本能否逻辑地推出该句**。可形式化为 **NLI（自然语言推理）**任务：**hypothesis = 摘要中的句子，premise = 源文本**，目标是检查 hypothesis 是否被 premise 逻辑蕴含。<br>若没有 NLI 模型，可用 **token 重叠及类似统计量**近似。<br>**对数字与命名实体，可用字符串匹配验证**：检查摘要里的所有数字与命名实体是否确实出现在源文本中 |
| **Specificity** | 对每个摘要句，检查源文档中与该句主题相关的内容**是否含有数字/命名实体**，以及这些**是否被反映进摘要**。数字与命名实体可用**正则表达式或 spaCy** 标注检测 |
| **Relevance/precision** | 训练一个**分类模型**判断摘要句是否相关。⚠️ **有上限：如果这个分类器足够好，我们早就直接用它从源文本挑句子来生成摘要了！** 实践中它**只能用来剔除比较明显的不相关内容** |
| **Recall/completeness** | 训练一个 **ranking 模型**给源文档句子按重要性排序，再验证**排名靠前的句子是否被摘要体现**。也可**事先指定必须被体现的内容类型**，训练分类模型找出源文档中哪些部分含相关信息，再用**嵌入相似度**等指标检查这些内容是否被充分体现 |
| **Repetitiveness** | 用**字符串差异算法（如 Jaccard distance）**，或**计算摘要句子两两之间的嵌入相似度** |
| **Coherence** | 最难之一。较贵的一种解法是构建 **prerequisite detection model（前置知识检测模型）**：对每个摘要句，检测**它之前的所有句子是否足以构成理解该句的前置条件**（见 Thareja et al.） |
| **Structure** | 检查期望的 section / subsection 标题**是否出现在摘要中**；也可用**嵌入相似度**验证各章节内容与标题是否相符 |
| **Formatting** | 检查内容格式是否正确（是否 bulleted list、是否是合法 JSON 对象等） |
| **Ordering** | 若要求时间序，**抽取摘要中的日期并检查是否按时间顺序排列**；**若顺序要求更复杂，验证会变得极其困难** |

> [!danger] 一条极其重要的元原则
> **不要指望你的验证过程严格优于你的摘要模型。如果真是那样，你早就该用这个验证过程去生成摘要了！**
> 同理适用于 relevance 分类器、factuality 验证器——**验证器只能做到"比没有强"，它的作用是拦截明显错误、触发重试/兜底，而不是替代生成器。**

> [!tip] 关键的工程洞察
> **一旦我们把验证的范围从"验证整个应用"缩小到"验证单个标准是否合格"，用廉价技术做出准确验证就变得容易多了。** 这是可落地验证体系的**核心设计原则**。

- 还可以部署**符号验证器**，如 **SAT（布尔可满足性）求解器**与**逻辑规划器**（超出本书范围）。
- **验证失败后怎么办**：**重新采样**（可对整个输出重生成，也可**只对未通过验证的那部分**重生成）；也可以设计**antifragile（反脆弱）架构**带兜底（第 13 章讨论）。

> [!warning] 延迟代价
> **增加更多验证器会大幅提高系统延迟。** 因此**验证器的加入必须在准确率需求与系统延迟之间做平衡。**

##### 10.4.6 Agent Orchestration Software（p256）

**职责**：让 agentic 工作流顺利推进的"胶水"——**管理状态（state）、调用工具、发起检索、管道化缓冲区（pipes buffers）、记录中间与最终输出**。

**框架清单**：**LangChain、LlamaIndex、CrewAI、AutoGen、MetaGPT、XAgent、llama-stack-apps** 等（开源与商业皆有）。

> [!tip] 选型建议（务实）
> **Agent 是相对较新的范式，所有这些框架在未来数月到数年内预计都会发生很大变化。它们以"有主张的（opinionated）"方式实现，因此灵活性较差。**
> - **原型阶段**：建议选 **LangChain 或 LlamaIndex**，易用；
> - **生产阶段**：**你可能想内部从零自建，或在开源框架基础上扩展**。（本书 GitHub repo 也提供了一个**初级的 agentic 框架**。）

> [!abstract] KISS 原则（作者在本章末尾的总结性建议）
> **"Keep it simple, stupid" 原则用在 agent 身上，或许比用在近来的任何范式上都更合适。除非有令人信服的理由，否则不要把你的 agentic 架构复杂化。**（第 13 章会进一步展开）

#### 10.5 Web Agents and Computer Use（p257）

**动机**：本章前面的例子都是 agent **通过调用软件接口**在现实世界执行动作；但**很多场景根本没有外部软件接口，只有一个 GUI（比如网页）**。人类大量繁琐工作发生在计算机上：**在系统间复制/粘贴、用另一个系统的数据填 Excel 的列**等等。能否自动化？

**Web agents**：利用网页的 **DOM（Document Object Model）或截图**来理解页面当前状态，并执行**填写字段、点击元素、跳转链接**等动作。

- 一个能工作的 web agent 可以帮你**自动订机票**：导航到旅行网站 → 填写信息 → 在选项中做选择 → 完成支付。
- **截至今日，这仍是一项羽翼未丰的技术，在基准任务上结果很差。**

**Computer use**：**Anthropic** 等公司已推出**计算机使用（computer use）**功能的初始版本，让 agent 能**控制计算机桌面环境**。

> [!question] 书中练习
> **跑一下 Anthropic 的 Computer Use Demo。注意看它提供的系统提示词。你观察到哪些常见的失败模式？**

#### 10.6 Summary（p257）

- 讨论了 **LLM 与外部工具对接的各种方式**；
- 引入 **agentic 范式**，给出了 **agent 的正式定义**；
- 详细拆解了 agentic 系统的组件：**models、tools、data stores、guardrails and verifiers、orchestration software**；
- 学习了**如何定义并实现自己的工具**；
- 下一章：**数据表示与检索**——这是把 LLM 与外部数据对接的关键要素。

> [!abstract] 本章决策速查表
> | 你的场景 | 推荐范式 |
> |---|---|
> | 只需外部知识、无需动作（QA / 客服） | **Passive（[[RAG]]）** |
> | 交互序列固定、步数少、可靠性要求高 | **Explicit** |
> | 任务开放、需分解与多步工具编排，且可接受失败 | **Autonomous（[[Agent]]）**——务必配护栏 + 验证器 + 兜底 + human-in-the-loop |
>
> **三范式不是"越自主越好"，而是"自主度越高、可靠性越差"的权衡阶梯。**

### 第 11 章 Representation Learning and Embeddings（p259）

> [!tip] 本章定位
> 上一章说"LLM 要接外部数据"，但外部数据常是**非结构化文本**。本章回答：**如何从非结构化文本里检索？** 关键词/正则不够用 → 需要 **嵌入（embeddings）**。本章覆盖：嵌入原理、**语义搜索**、相似度度量、**微调嵌入模型**、**指令嵌入**、**MTEB 评测**、**嵌入体积优化（Matryoshka / 二值化 / 乘积量化）**、**chunking 策略**、[[向量数据库]]、**嵌入可解释性（SAE）**。

**为什么关键词搜索不够**（Apple CFO 例子，verbatim 正则）：

```python
pattern = r"(?i)\b(?:C\.?F\.?O|Chief\s+Financial\s+Officer)\b"
```

**在一个语料里表达"CFO 入职日期/任期"的方式极多（如果它存在的话）**；用这种"包罗万象"的正则**会导致很高比例的误报（false positives）**。→ 必须超越关键词搜索。

> [!note] 信息检索的演进
> 过去几十年 IR 领域发展了 **BM25** 等方法（第 12 章详述）。**在 LLM 时代，基于嵌入的搜索系统正迅速成为实现搜索的标准方式。**

#### 11.1 Introduction to Embeddings（p260）

**表示学习（representation learning）**：机器学习的一个子领域，研究**如何以一种能捕捉数据有意义特征的方式来表示数据**，通常是**在低维空间中**。在 NLP 语境下，就是**把词、句、段等文本单元转换为向量形式，称为 embeddings**。

**嵌入捕捉的是输入的语义（semantic，意义相关）与语用（pragmatic，社会语境相关）特征**。

**生成方式**：开源库与付费 API 皆可。**Sentence Transformers** 是非常知名的开源库，其提供的嵌入模型**在性能上可与专有模型竞争**。

**示例（verbatim）**：

```python
from sentence_transformers import SentenceTransformer, util
sbert_model = SentenceTransformer('msmarco-distilbert-base-tas-b')
embedding = sbert_model.encode("American pizza is one of the nation's greatest
cultural exports", show_progress_bar=True, device='cuda',
convert_to_tensor=True)
print("Embedding size:", embedding.shape[0])
print(embedding)
```

输出：

```
Embedding size: 768
tensor([-3.9256e-01,  1.0734e-01,  1.3579e-01,  7.6147e-02,  5.2521e-02,
-6.5887e-03,  1.9225e-01,  3.5374e-01,  2.5725e-01,  5.6408e-02,...])
```

- 该模型的**嵌入尺寸为 768**；**序列长度为 512**（输入超过 512 token 会被截断）。
- **嵌入向量由浮点数构成，这些数字本身不可解释**（可解释性见 11.10）。

**底层模型**：今天大多数嵌入模型**基于第 4 章介绍的 encoder-only 语言模型**（BERT、RoBERTa、MPNet 等），**通常在复述（paraphrasing）/问答/自然语言推理数据集上微调**。

**从这类模型抽取嵌入的底层做法（即 `encode()` 内部做的事，verbatim）**：

```python
from transformers import AutoTokenizer, AutoModel
import torch
tokenizer=
AutoTokenizer.from_pretrained(
  "sentence-transformers/msmarco-distilbert-base-tas-b")
model =
AutoModel.from_pretrained("sentence-transformers/msmarco-distilbert-base-tas-b")
input = tokenizer(
  'American pizza is one of the nation's greatest cultural exports',
padding=True, truncation=True, return_tensors='pt')
with torch.no_grad():
        output = model(**input, return_dict=True)
       embedding = output.last_hidden_state[:, 0]
print(embedding)
```

> 本例的嵌入取自 **DistilBERT 最后一层的 `[CLS]` token**。

**其它抽取方式（pooling 方法）**：

| 方式 | 做法 |
|---|---|
| **Mean pooling** | 对序列中**所有 token 输出取平均** |
| **Max pooling** | 对每个维度取**所有 token 中的最大值** |
| **Weighted mean** | **给最后几个 token 更高权重**的加权平均 |
| **Last token** | 直接取**最后一个 token 的 encoder 输出** |

> [!warning] 关键：哪种 pooling 好，取决于预训练与微调目标
> **最后一个（或第一个）token 是否含有整个序列的良好表示，很大程度上取决于预训练与微调目标。**
> **BERT 的预训练目标（next-sentence prediction）保证了 `[CLS]` token 的表示远比 RoBERTa 丰富**——**RoBERTa 不用 NSP 目标，因此它的 `<s>` 起始 token 信息量不足。**

**decoder 系嵌入模型**：近来开始获得关注，如 **SGPT 系列**。**OpenAI 为搜索与相似度暴露单一嵌入端点**，其**最大序列长度大得多（8,192 token）**、**维度也大得多（1,536–3,072）**。**Cohere、Jina** 是其它嵌入供应商。

> [!tip] 选型建议
> 选模型取决于**成本、延迟、存储限制、性能、以及用例的数据域**。
> 建议**从 Sentence Transformers 里的 `all-mpnet-base-v2` 起步**——**小而有效，作者称之为 NLP 领域的"老黄牛（workhorse）"**。

> [!danger] 没有无限压缩这回事！
> **嵌入尺寸是固定的，所以输入越长，能编码进其嵌入的信息就越少。** 如何管理这个**权衡因用例而异**。

#### 11.2 Semantic Search（p262）

- 表示整个文本语料的向量所占据的空间，称为 **embedding space（嵌入空间）**。
- **相似的文本在嵌入空间中彼此靠近** → 可以用**相似度度量**完成**聚类**或**语义搜索**等有意义的任务。
- **语义搜索（semantic search）**：**考虑 query 与文档的意义和上下文**，来识别与给定 query 最相关的文档。
- 可用 **PCA 或 t-SNE** 等降维技术**可视化嵌入空间**。

> [!info] 建议复习原书图表：第 263 页 - 图 11-1 Embedding space visualization
> 图 11-1 是 Nomic AI 用其 Atlas 工具对**美国国会议员在 X（原 Twitter）上的推文**所做的嵌入可视化。**核心结论：语义相近的文本在嵌入空间中聚成簇——这正是"用相似度做检索"得以成立的前提。**

**检索流程（两步）**：

1. **Retrieval（检索）**：为 query 生成嵌入 → 在向量空间找出**与之最近的 top-k 文档嵌入** → 这些向量对应的文本作为搜索结果返回（**k 可小到 1，随应用需要而变**）。
2. **Reader**：把这些文本**与用户 query 一起喂进 LLM 的 prompt**，LLM 用上下文提供的信息作答。

> [!abstract] 术语
> 这个两步过程传统上称为 **retriever-reader framework（检索器-阅读器框架）**，**本例中 LLM 扮演 reader 的角色**。

**示例（verbatim）**：

```python
from sentence_transformers import SentenceTransformer, util
sbert_model = SentenceTransformer('msmarco-distilbert-base-tas-b')
chunk_embeddings = sbert_model.encode(chunks, show_progress_bar=True,
device='cuda', normalize_embeddings=True, convert_to_tensor=True)
query_embedding = sbert_model.encode(query, device='cuda',
normalize_embeddings=True, convert_to_tensor=True)
matches = util.semantic_search(query_embedding, chunk_embeddings,
score_function=util.dot_score)
```

语料为：

```python
chunks = ['The President of the U.S is Joe Biden',
'Ramen consumption has increased in the last 5 months']
```

query 为 "president of usa"，输出：

```
[[{'corpus_id': 0, 'score': 0.8643729090690613},
  {'corpus_id': 1, 'score': 0.6223753690719604}]]
```

第一句相似度 **0.864** 远高于第二句 **0.622** → 返回第一句。

> [!note] 对称 vs 非对称语义搜索（重要分类）
> - **Symmetric search**：**query 文本与文档文本长度相近**；
> - **Asymmetric search**：**query 文本远短于文档文本**——**搜索引擎与问答助手的 query 就是这一类**。
>
> **有些模型只专精于对称或非对称搜索之一；某些模型中 query 与 chunk 文本是用不同的模型分别编码的**（双编码器）。

#### 11.3 Similarity Measures（p264）

**常用相似度度量**：**dot product（点积）、cosine similarity（余弦相似度）、Euclidean distance（欧氏距离）**。

> [!warning] 铁律
> **使用嵌入模型时，要用"训练该模型时所用的"那个相似度度量。** 这个信息可在 **model card 或 Hugging Face 模型页**找到。

> [!tip] 归一化技巧
> 在 `encode()` 里设 **`normalize_embeddings=True`**，会把嵌入**归一化到单位长度** → 此时**点积与余弦相似度取值相同**。
> **点积是比余弦相似度更快的运算**。
> Sentence Transformers **分别提供用点积和用余弦相似度训练的模型**，并指出：**用点积训练的模型在检索时往往偏好更长的 chunk**。

> [!danger] 语义相似度不是万能药：任务是"欠定的"（underspecified）
> 首先，**"相似"有很多种含义**。相似性指被比较实体的**相同/相像程度**，但**对同样的两个实体，有些维度相似、有些维度不同**。

**经典反例（verbatim 三句）**：

```
A: After his 25th anniversary at the company, Mr. Pomorenko confirmed that he is not
retiring.
B: Mr. Pomorenko announced his retirement yesterday.
C: Mr. Pomorenko did not announce his retirement yesterday.
```

用 `all-mpnet-base-v2` 计算余弦相似度（verbatim 代码）：

```python
!pip install sentence-transformers
from sentence_transformers import SentenceTransformer, util
model = SentenceTransformer('all-mpnet-base-v2')
sentences = ['After his 25th anniversary at the company, Mr. Pomorenko
confirmed that he is not retiring',  'Mr. Pomorenko announced his retirement
yesterday']
embeddings = model.encode(sentences)
cosine_scores = util.cos_sim(embeddings[0], embeddings[1])
print("Cosine Similarity:", cosine_scores.item())
```

结果：

| 句对 | 余弦相似度 |
|---|---|
| A vs B（"宣布退休"） | **0.7870** |
| A vs C（"没宣布退休"） | **0.7677** |

> ⚠️ **两句被判定为"同样相似"，但 B 与 C 意思完全相反。** 模型抓到了"都谈 Pomorenko""都谈退休"，**却忽略了否定（negation）这一维度**。

> [!tip] 一个务实的补救
> **把 top-k 的 k 调大**，让 LLM 自己去**区分误报、挑出正确信息**。
> **代价：增大 top-k 也会增大 prompt 的上下文长度，从而增加延迟与成本。**

> [!abstract] 更根本的解法
> **我们的应用需求决定了哪些相似维度重要。如果"否定"是本应用必须区分的关系，就该把它反映进嵌入空间** —— 这正是**微调嵌入模型**的用武之地：**微调让你按自己的喜好"编辑"（edit）你的嵌入空间**。过程相对简单，潜在收益却很大。

> [!note] Zhou et al. 的发现
> 在嵌入语境下，**余弦相似度倾向于低估高频词之间的相似度**——因为**高频词在嵌入空间中占据不同区域，与其它词的距离更大**；而**低频词在几何上更集中**。

#### 11.4 Fine-Tuning Embedding Models（p266）

**三要素**：**base model + training dataset + learning objective**。Sentence Transformers 提供 **`SentenceTransformerTrainer`** 类。

##### 11.4.1 Base Models（p266）

- 可以微调一个**已微调过的模型**（如 `all-mpnet-base-v2`），也可以微调**更底层的 base 模型**（如 MPNet）。
- **微调 base 模型比在已微调模型上继续微调需要更多训练数据**。
- 其它候选：**BGE-M3**、**jina-embeddings-v3**。
- ⚠️ **商用前务必检查模型许可证**。

**选 base model 的考量**：**base 模型的性能**、**嵌入模型的大小（决定编码速度）**、**模型维度数（决定嵌入占用的存储）**、**许可证**。**MPNet / all-mpnet-base-v2 是稳妥的首选。**

> [!warning] 若某模型已针对特定任务（如语义搜索）微调过，**再拿它去微调另一个不同任务并非最优选择**。

##### 11.4.2 Training Dataset（p267）

**最常见的格式：三元组 (anchor, positive, negative)**

- **anchor**：锚点句；
- **positive**：**希望它在嵌入空间中离 anchor 更近**的句子；
- **negative**：**希望它离 anchor 更远**的句子。

例（针对否定）：**negative 句与 anchor 矛盾，positive 句则不然**。

> [!info] 建议复习原书图表：第 267 页 - 图 11-2 Fine-tuning dataset for negation
> 图 11-2 展示一组用于教模型区分否定的三元组。**核心结论：嵌入微调本质是"用三元组投票重塑空间"——你提供哪些 positive/negative，就决定了模型认为什么该近、什么该远。**

**其它格式**：**句子对**——可表示 **(query, response)** 对、**(passage, summary)** 对、或**一对复述（paraphrases）**。**下游用例决定了需要哪种数据集格式。**

**规模**：**小到几千条样本，大到用于领域适配（domain adaptation）时的数十亿 token**。

##### 11.4.3 Hard Negatives（p268）

**问题**：否定数据集里填 negative 很平凡；但**其它场景下"什么算 negative"并不显然**。

- **朴素做法**：**从语料里随机抽句子**当 negative。
- **更有效**：用 **hard negatives（难负例）**——**与 anchor 有一定相关性，但不如 positive 那么相关的样本**。

**挑选 hard negatives 的简单方法**：**以 anchor 为 query，用嵌入模型在文档语料中找 top-k 匹配**，排除已被判定为 positive 的样本。

**如何避免挑到 false negatives（假负例，即其实和 positive 一样相关的样本）**：

| 手段 | 具体做法 |
|---|---|
| **相关性分数阈值** | **只取余弦相似度低于 0.7 的样本** |
| **top-k 区间** | **只取 top-30 到 top-50 之间的样本** |
| **Moreira et al. 的改进** | **利用 positive 样本的相关性分数**：把 negative 的阈值设为 **positive 的相关性分数 + 一个固定 margin**，或设为 **positive 相关性分数的某个百分比** |

##### 11.4.4 Loss Functions（p268）

**① Triplet Loss（用于三元组数据集）**：**最小化 anchor 与 positive 的距离，同时最大化 anchor 与 negative 的距离**。

$$Loss = \max(d(a, p) - d(a, n) + margin,\ 0)$$

- $d$ 是距离度量，**通常为欧氏距离**；
- **margin** 是超参数，表示 **negative 应当比 positive 离 anchor 远多少**；
- **用欧氏距离时作者建议 margin = 5**，但**效果不够好时务必调它**。

**② Multiple Negatives Ranking Loss（用于成对数据集）**

在一个含 $(q_1, r_1), (q_2, r_2) \ldots (q_n, r_n)$ 的 batch 中，对每个 query：

- 有 **1 个正例对**，如 $(q_1, r_1)$；
- 有 **$n-1$ 个负例对**，如 $(q_1, r_2), (q_1, r_3)\ldots$

**该损失函数最小化负对数似然。**

> [!tip] 用 `CachedMultipleNegativesRankingLoss`——它允许你使用**更大的 batch size，从而带来更好的性能**。

**完整微调代码（verbatim，含原书笔误）**：

```python
from datasets import load_dataset
from sentence_transformers import SentenceTransformer, SentenceTransformerTrainer
from sentence_transformers.losses import TripletLoss
model = SentenceTransformer( "'all-mpnet-base-v2'")
dataset = load_dataset("csv", data_files="negatives_dataset.csv")
loss = TripletLoss(model)
trainer = SentenceTransformerTrainer(
    model=model,
    train_dataset=dataset
    loss=loss
   )
trainer.train()
model.save_pretrained("mpnet_finetuned_negatives")
```

> [!note] 原书两处笔误（照抄会报错）
> 1. `SentenceTransformer( "'all-mpnet-base-v2'")` —— **引号嵌套多余**，应为 `SentenceTransformer("all-mpnet-base-v2")`；
> 2. `train_dataset=dataset` 后面**缺逗号**，应为 `train_dataset=dataset,`。

> [!warning] 当心过拟合！**如果发现模型过拟合，可以降低学习率。**

**书中练习**：用 LLM 合成一个**约 8,000 条**的三元组数据集，**negative 是 positive 的否定形式**，然后微调 `all-mpnet-base-v2`，再测本章前面那组否定句的余弦相似度是否有改善。

#### 11.5 Instruction Embeddings（p270）

**动机**：前面看到的嵌入模型都是**专精于某个特定任务**（语义搜索、复述检测等）。一项新发展把**嵌入模型**与第 6 章的 **instruction-tuning** 概念结合了起来。

**愿景**：**同一个嵌入模型，对同一篇文档，能根据它将要被用于的任务，生成不同的嵌入。**

**代表模型：Instructor**（verbatim）：

```python
!pip install InstructorEmbedding
from InstructorEmbedding import INSTRUCTOR
model = INSTRUCTOR('hkunlp/instructor-large')
customized_embeddings = model.encode(
[['Represent the question for retrieving supporting documents:',
  'Who is the CEO of Apple'],
 ['Represent the sentence for retrieval:',
  'Tim Cook is the CEO of Apple'],
 ['Represent the sentence for retrieval:',
  'He is a musically gifted CEO'],
)
```

**推荐的指令模板（verbatim）**：

```
'Represent the {domain} {text_type} for {task_objective}:'
```

- **`{domain}`**：文本所属领域，如 **law、finance** 等；
- **`{text_type}`**（可选）：被编码的文本单元，如 **question、sentence、paragraph**；
- **`{task_objective}`**：使用这些嵌入的目的，如 **semantic search、paraphrase detection**。

**在语义搜索场景的推荐指令**：
- query 端：**"Represent the question for retrieving supporting documents"**
- 文档端：**"Represent the sentence for retrieval"**

**另一种应用指令微调思路的方式：description-based retrieval（基于描述的检索）**

- **query 可以是"需要被检索的文本的描述"，而不是该文本的一个实例（instantiation）**。
- **Ravfogel et al. 发布了基于描述的检索模型**，作者经验上**非常有效**。
- ⚠️ **这些模型采用双编码器（dual-encoder） setup：用不同的模型分别编码 query 与文档。**

#### 11.6 Evaluating Embedding Models（p271）

**Massive Text Embedding Benchmark（MTEB）**：帮助你在"令人眼花缭乱"的众多嵌入模型中做决定。

- **覆盖多样化的任务集**；
- **同时基准测试延迟与任务性能**，让你能**推理其中的权衡**；
- 排行榜定期更新。

> [!warning] 怎么正确用 MTEB
> - **没有在所有任务上都清晰的赢家**；
> - **更大的模型通常表现更好**；
> - **前 50 甚至前 100 名之间差距不大**；
> - ⚠️ **回想第 5 章关于公开基准局限性的讨论——不要过度依赖 MTEB 排名**。
>
> **最终决策应平衡：应用专属需求、定价、延迟、性能之间的权衡。**

#### 11.7 Optimizing Embedding Size（p271）

**问题的量级（算一遍就有体感）**：

- 现代嵌入有时有**上千个维度**；**每个维度用 float32 表示需要 4 字节**；
- → **用 `all-mpnet-base-v2`（768 维）存 1 亿个向量，需要接近 300 GB 内存！**（768 × 4 bytes × 1e8 ≈ 307 GB）

> [!question] 值得追问
> **用 768 维向量去表示一句几乎从不超过 40 个 token 的句子，真的需要 768 维吗？**
> **现实是：嵌入训练非常低效，大量维度其实没什么用。**

**适用门槛**：**如果你的环境里向量超过几百万个，这些优化技术很可能对你有用。**

##### 11.7.1 Matryoshka Embeddings（p272）

**命名**：源自**俄罗斯套娃（Matryoshka dolls）**——一组按大小递减、一个套一个的木偶。

**核心思想**：**训练时让向量的前部维度比后部维度包含更重要的信息** → 于是**可以按应用在成本、延迟、性能上的要求，对向量做截断（truncate）**。

**训练技术：MRL（Matryoshka Representation Learning）**

1. 先选定一组**截断维度**。例：**1,024 维向量的截断维度可以是 128、256、512、768**；
2. 训练过程中，**在每个截断维度上以及完整维度上都计算 loss**；
3. **把这些 loss 相加并加权**。
4. 上例中，**前 128 个维度会从"在 128 / 256 / 512 / 768 / 1024 维上计算出的 loss"中学习** → **结果是向量的初始维度编码了更重要的信息，因为它们从更丰富的 loss 中学习**。

**代码（verbatim，含原书笔误）**：

```python
from sentence_transformers import SentenceTransformer
from sentence_transformers import SentenceTransformerTrainer, losses
from datasets import load_dataset
model = SentenceTransformer("all-mpnet-base-v2")
train_dataset = load_dataset("csv", data_files="finetune_dataset.csv")
loss = losses.MultipleNegativesRankingLoss(model)
loss = losses.MatryoshkaLoss(model, loss, [768, 512, 256, 128]])
trainer = SentenceTransformerTrainer(
    model=model,
    train_dataset=train_dataset,
    loss=loss,
)
trainer.train()
```

> [!note] 原书笔误
> `[768, 512, 256, 128]]` **多了一个右方括号**，应为 `[768, 512, 256, 128]`。

> [!abstract] 效果（Tom Aarsen 的实验）
> **即使在原始嵌入尺寸的 8.3% 下，Matryoshka 模型仍保留了原始性能的 98.37%。** 处理大数据集时极其有用。

**配套的"减层"技术**：类似地，也可以**减少嵌入模型的有效层数**（从而更快推理）——**从模型的较低层抽取嵌入**。为了让**较低层能与最后层对齐**、产出高质量嵌入，在**最终层与每一个较低层之间施加 KL 散度 loss**。该技术由 **Li et al. 的 Espresso Sentence Embeddings** 首创。

> **Tom Aarsen 实验：去掉一半的层 → 速度提升 2 倍，同时保留 85% 的原始性能。**

**两者可组合**：Sentence Transformers 提供 **`Matryoshka2dLoss`**，把 Matryoshka 表示与层缩减结合起来。

**书中练习**：用 **Nomic AI 的 `nomic-embed-text-v1.5`**（用 MRL 训练）在新闻标题数据集上做实验，在**截断检查点 1,024 / 768 / 512 / 256 / 128** 上计算相似度，**对 top-25 结果做误差分析：从哪个维度开始出现明显的性能下滑？**

##### 11.7.2 Binary and Integer Embeddings（p273）

**与截断的区别**：**量化保持维度数不变，但每个维度用更少的 bit 表示。**

- 通常嵌入向量用 **float32** → **每维 4 字节**；
- 极端情况下，**4 字节可用仅仅 1 bit 表示 → 存储需求降低 32 倍**；
- 代价：**牺牲向量值的精度**。

**最简二值化方法**：**原值为正 → 记 1；为负 → 记 0**（**为了最佳效果，可能需要做一些缩放 scaling**）。

**打包成字节后**：**512 维向量只需 512 / 8 = 64 字节**，而不是 512 × 4 = **2,048 字节**。

> [!tip] 二值嵌入的额外好处
> **计算相似度只需要简单的按位运算（bitwise operations），从而大幅加速检索。**
> ⚠️ **但量化会对性能产生负面影响。**

**代码（verbatim）**：

```python
from sentence_transformers.quantization import quantize_embeddings
model = SentenceTransformer("all-mpnet-base-v2")
embeddings = model.encode(["I heard the horses are excited for Halloween.",
"Dalmatians are the most patriotic of dogs.", "This restaurant is making me
nostalgic."])
binary_embeddings = quantize_embeddings(embeddings, precision="binary")
```

**int8 量化**：每维的 4 字节转成 **1 字节整数**，**可有符号（–127 ~ 127）或无符号（0 ~ 255）**。**转换过程由一个嵌入的校准数据集（calibration dataset）指导**：**从该数据集算出每个维度的最小值与最大值**，再用**归一化公式**把数值从一个范围映射到另一个范围。

> [!question] 反直觉发现
> **对某些嵌入模型，二值嵌入的表现竟然优于 int8 嵌入，尽管精度更低！** 这**很大程度上是因为校准数据集的选择，以及把浮点值映射到 int8 桶（buckets）这件事本身的难度**。

##### 11.7.3 Product Quantization（p274）

**做法**：

1. **把向量切成等大小的 chunk**；
2. **对这些 chunk 做聚类**；
3. **聚类数 = 量化后嵌入能表示的取值数**。例：**量化到 int8 → 可表示 256 个值 → 聚类数设为 256**；
4. **每个聚类关联一个标识符（0~255 之间的唯一值）**；
5. **每个 chunk 归属于其质心（centroid）最近的那个聚类**。
6. → 原始 float32 向量现在**可由一串聚类标识符表示**。

**压缩率**：**chunk 越大，压缩越多**。例：**向量切成 5 个 chunk → 得到的嵌入只有 5 个维度**。

> [!note] 与 int8 / 二值量化的区别
> **乘积量化同时也减少了表示向量所需的维度数**；但**性能下降更大**。

> [!tip] 选型原则
> **按你在成本、性能、速度这些标准上的相对优先级，来选择量化技术。**

> [!tip] 一个重要的缓冲
> **优化嵌入存储必然带来性能损失。但如果文档语料里有大量冗余（典型用户 query 的答案可能散落在好几个文档里），用户可能根本感觉不到这个性能下降。**

#### 11.8 Chunking（p276）

**为什么必须分块**：如 11.1 所述，**嵌入模型支持的上下文长度非常有限**，而且**嵌入相似度匹配的有效性随文本长度增加而下降** → 自然要把文档**切成可管理的单元，称为 chunks**，**每个 chunk 嵌入成一个或多个向量**。

**chunk 的定义**：**文档中一段语义连贯（semantically coherent）的部分，不一定是连续的**。

**平均 chunk 长度取决于**：**语言模型支持的上下文长度**，以及**响应一次用户 query 返回给模型的 chunk 数（top-k）**。**随着模型越来越便宜、支持的上下文越来越长，允许的 chunk 大小也在增大。**

**每个 chunk 可由单个向量表示，也可再细分为单元，每个单元由单独向量表示**。单元可以是**句子、段落，甚至一个 section**。→ **通常单元越小越好**。**用你预期的用户 query，在不同粒度上做测试，看哪种最好。**

##### 11.8.1 Document Parsing（p276）

**流程**：非结构化数据要先处理才能用于检索 —— **从文档中解析文本 → 切分成可管理单元 → 给这些单元关联元数据 → 生成嵌入 → 存储并索引以便访问**。

**句子切分**：若适合以句子为基本单元，**NLTK 的 Punkt tokenizer** 是久经考验的工具。

> [!warning] 句子切分不是平凡任务（尤其领域特定文本）
> **朴素地按句末标点（句号、问号、缩写点）切分只能走到这么远——缩写会"扫兴"（play spoilsport）。**
> **可以在大量目标文本上对 Punkt tokenizer 做无监督训练**，让它学会你领域特定的规则；**也可以自己提供显式规则与例外**。
> 其它工具：**spaCy、Stanza、ClarityNLP**。

> [!danger] 作者的肺腑之言（全书最该记住的工程建议之一）
> **总体而言，高效的文档解析（抽取 section/subsection 边界；检测并抽取表格、图片等；处理异构文档格式）是 NLP 项目的祸根（the bane of NLP projects）。**
> **[[RAG]] 中相当大比例的失败模式可归因于糟糕的文档解析。**
> **在一个典型 NLP 应用流水线的所有步骤中，我在文档解析上花的精力最多。没错，它可能不是世界上最光鲜的工作，但它是构建高质量产品所依赖的地基。忽视它，后果自负！**

**检索粒度技巧**：**在更细粒度（如句子）上做嵌入匹配，但把该句子所属的整个 chunk 返回给模型**，从而给模型提供足够的背景上下文。

##### 11.8.2 Sliding Window Chunking（p277）

**问题**：相似度函数返回了 **Chunk 45** 中的某个单元，但**紧邻其前的 Chunk 44** 含有**为 Chunk 45 提供语境的相关信息**；而 **Chunk 44 的向量与 query 相似度很低，因此没被检索到**。

**解法**：**滑动窗口分块** —— **同一段文本可以出现在多个 chunk 里**，从而让**邻近上下文能被有效地表示在一个连贯的块中**。

> [!abstract] 分块策略的元问题（理解后面所有策略的钥匙）
> 在基于嵌入的检索的基础实现中，**每个向量都是一座孤岛，与其它所有孤岛互不相连**。**向量 A 所代表的文本无法以任何方式影响向量 B 所代表的文本。**
> → 因此我们需要**要么把这些孤岛连接起来，要么让每座孤岛尽可能自包含（self-contained）**。
> 下面所有分块策略都是围绕这两个目标之一。

##### 11.8.3 Metadata-Aware Chunking（p277）

**做法**：**利用你掌握的关于文档的任何元数据来决定分块边界**。有用的元数据包括**段落边界、section 与 subsection 边界**等。若元数据本身没有，**需要用文档解析技术抽取**（**Unstructured** 等库可协助）。

##### 11.8.4 Layout-Aware Chunking（p278）

**做法**：元数据感知的**更复杂形式** —— **用计算机视觉技术抽取文档的版面（layout）信息**，包括**文本元素的放置与范围、标题、副标题、字体大小**等，用这些元数据指导分块。

**工具**：**Amazon Textractor、Unstructured**，以及**版面感知的语言模型如 LayoutLMv3**（开源与商业皆有）。

**典型应用**：**知道一个 subsection 的范围，从而在每个由该 subsection 文本组成的 chunk 开头插入该 subsection 的标题。**

> [!tip] 更激进的路线
> 也可以用 **ColPali** 这类技术——**用视觉模型直接嵌入文档的一页或一个 section，并在其上做检索**。这**可能彻底消除分块的必要，但总体成本可能更高**。

##### 11.8.5 Semantic Chunking（p278）

**原则**：**相似的信息应当被归入连贯的 chunk。**

- **段落边界只提供弱信号**；更高级的做法：**按主题对文档做聚类，每个 chunk 包含同一主题的信息**；
- **chunk 不必由连续文本构成**，只要对应用说得通；
- 更高级：**基于布林带（Bollinger bands）的分块**（本书 GitHub repo 有实验实现）。

**用语义分块连接不同 chunk**：分块完成后，**可按嵌入相似度把相似的 chunk 分组**，使它们能**与相似度最高的那个 chunk 一起被检索出来**。**每个 chunk 不必都来自同一篇文档，只要保留各子 chunk 关联的元数据即可。**

LangChain 里有语义分块的基础实现。

> [!tip] 成本权衡
> **用 LLM 做语义分块效果很好，但如果语料很大，成本开销巨大。有时候"老土的"正则就够了——Jina AI 做了一个 50 行的复杂正则分块器，可以作为初始选项试试。**

> [!danger] 即使用了所有这些技术，有效分块仍是个未解问题
> **真实案例（金融文档）**：
> ```
> Page 5:  All numbers in the document are in millions
> Page 84: The related party transaction amounts to $213.45
> ```
> **这笔关联方交易实际是 2.13 亿美元，但 LLM 永远不会知道——因为第 5 页的文本不太可能和第 84 页在同一个 chunk 里。**
>
> **相关问题：范围边界（scope boundaries）难以判定。** 一个 subsection 何时结束、新的何时开始？第 5 页那条规则的作用范围是什么？**如果它在文档中间被覆盖（overridden）了呢？并非所有文档都有完美的视觉线索或结构。**
>
> **这些都是未解问题，并且是相当大比例 [[RAG]] 失败模式的成因。**

##### 11.8.6 Late Chunking（p279）

**目的**：**支持文本中的长程依赖（long-range dependencies）**，由 **Jina AI** 提出。

**做法**：

1. 回顾：嵌入通常由**对底层语言模型最后一层的向量做 pooling** 生成；
2. 既然现在有**能一次性接收整篇长文档的长上下文语言模型**，就可以**把它作为生成嵌入的底层模型**；
3. **把整篇文档（或模型能处理的最大部分）喂进长上下文模型**，于是**每个输入 token 都生成了向量**；
4. 如第 4 章所述，**每个 token 的向量都基于它与序列中所有其它 token 的关系来封装其含义** → **长上下文依赖得以被捕捉**；
5. **pooling 操作则在输入的较小片段（segment）上执行**，**片段边界可由任一分块算法决定**。

→ **同一篇文档可以有多个嵌入，每个代表输入的不同部分，且都带上了长程上下文。**

**书中练习**：拿**苹果公司的年报（10-K）**做实验——它**长、section/subsection/子子section 多、含表格、内容有长程依赖**，是试验分块策略的完美文档。用本章所有策略切分、生成向量、提问并评估结果。

#### 11.9 Vector Databases（p280）

**为什么需要**：**你可能有数百万甚至数十亿向量要处理，并且每天都要生成并存储新向量及其关联的元数据标签。**

**选型清单**：**Weaviate、Milvus、Pinecone、Chroma、Qdrant、LanceDB**（自托管/云、开源/商业皆有）；**ElasticSearch、Redis、Postgres** 这些老牌系统**也提供向量数据库支持**。

> [!note] 原书笔误
> 第 280 页把 **Weaviate** 写成 **"Weviate"**。

> [!tip] 现状
> 由于少数几个非常流行的检索用例占据主导，**如今各向量数据库提供的功能正在趋同（converging）**。

**上手示例（Chroma，verbatim）**：

```python
!pip install chromadb
import chromadb
chroma_client = chromadb.Client()
collection = chroma_client.create_collection(name="mango_science")
chunks = ['353 varieties of mangoes are now extinct',
'Mangoes are grown in the tropics']
metadata = [{"topic": "extinction", "chapter": "2"}, {"topic": "regions",
  "chapter": "5"}]
unique_ids = [str(i) for i in range(len(chunks))]
collection.add(
   documents=chunks,
   metadatas=metadata,
   ids=unique_ids
  )
results = collection.query(
   query_texts=["Where are mangoes grown?"],
   n_results=2,
   where={"chapter": { "$ne": "2"}},
   where_document={"$contains":"grown"}
)
```

**大多数向量数据库提供的能力**：

- **近似最近邻（ANN）搜索**（除精确搜索外），**以降低延迟**；
- **能用元数据过滤**，像 SQL 的 `where` 子句；
- **能集成关键词搜索或 BM25 之类的算法**；
- **支持布尔搜索操作**（多个检索子句可用 AND / OR 组合）；
- **能实时更新或删除数据库中的条目**。

##### 11.9.1 Multi-Level Embeddings（p281）

**若检索性能要求很高，且成本允许，一个好的策略是使用多层嵌入**：

- 可以有**句子嵌入、段落/对话轮次嵌入、section/subsection 嵌入，甚至文档嵌入**；
- **更高层的嵌入可以表示文本的摘要，而不必是逐字原文**；
- **每一层可以用不同的嵌入模型 —— 粒度越往上走，可以用越贵、质量越高的嵌入模型**；
- 检索时**可以从顶层开始像树一样向下传播，也可以直接瞄准某一层**。

#### 11.10 Interpreting Embeddings（p281）

**三个问题**：**嵌入学到了文本的哪些特征？为什么两个句子在嵌入空间中的远近有时与我们的预期不符？嵌入向量的每个维度代表什么，我们能知道吗？**

> [!warning] 嵌入检索相对传统技术的一个关键劣势
> **排序决策缺乏可解释性（lack of interpretability in ranking decisions）。**

**理解嵌入空间中特征的好处**：**我们可以利用这些知识，为了自己的目的去"引导"（steer）嵌入。**

**SAE（Sparse Autoencoder，稀疏自编码器）**：

- **一个语言模型可能学到数百万个特征，但对任何给定输入，只有少数特征是相关的或被激活的** —— 这就是**稀疏性（sparsity）**。
- **尽管学到了很多特征，嵌入向量的维度数却很有限** → **每个维度会贡献给许多特征，而这些特征会互相干扰（interfere）**。
- **如果在这些嵌入上训练一个稀疏自编码器，就能推导出相互独立的、可解释的特征。**

**Linus Lee 的 Prism 项目**：用 SAE 探索一个**基于 T5 的嵌入模型**的特征，识别出的特征包括：

- **否定的存在（Presence of negation）**
- **可能性或推测的表达（Expression of possibility or speculation）**
- **雇佣与劳动概念（Employment and labor concepts）**
- **句首的所有格句法（Possessive syntax at sentence start）**

#### 11.11 Summary（p282）

- 引入[[嵌入]]概念、剖析其内部机制、展示各种生成方法；
- 讨论**在自己的数据上微调嵌入**的技术；
- 学习**确定构建嵌入的数据粒度**，并讨论多种 **chunking** 技术；
- 探索**可视化与解释嵌入**的技术；
- 下一章：**[[RAG]]** —— **当今嵌入最流行的用例**。

> [!abstract] 本章决策速查表
> | 决策点 | 建议 |
> |---|---|
> | 起步模型 | **`all-mpnet-base-v2`**（老黄牛）；需要长上下文 → OpenAI（8,192 token / 1,536-3,072 维） |
> | 相似度度量 | **用模型训练时用的那个**；`normalize_embeddings=True` 后点积 = 余弦，且更快 |
> | 语义抓错了维度 | **微调嵌入模型**（三元组 + hard negatives） |
> | 存储/成本压力大 | **Matryoshka（截断，8.3% 尺寸保 98.37% 性能）→ 二值/int8 → 乘积量化**（压缩越狠性能掉越多） |
> | 分块 | 先做好**文档解析**（RAG 失败的主因）；再按 metadata → layout → semantic → late chunking 逐级加复杂度 |
> | 向量规模大 | [[向量数据库]]（ANN + 元数据过滤 + BM25 混合 + 布尔） |

### 第 12 章 Retrieval-Augmented Generation（p283）

> [!tip] 本章定位
> **[[RAG]] 是"伞形术语"（umbrella term）** —— 描述**用各种外部数据源增强 LLM 能力的一大类技术**。第 10 章给出 passive 范式、第 11 章给出嵌入检索，本章**整体（holistic）**展开完整 RAG 流水线，逐步拆解 **rewrite → retrieve → rerank → refine → insert → generate**，并讨论**何时该检索**、**RAG 的其它用途（记忆管理 / 选 few-shot 示例 / 训练期）**、**RAG 的局限**、以及**RAG vs 长上下文 vs 微调**。

#### 12.1 The Need for RAG（p283）

**四条动机**：

| 动机 | 说明 |
|---|---|
| **访问私有/专有数据** | 需要 LLM 访问**我们的私有数据，或不在其预训练数据集里的数据**。**用 RAG 比"在我们的私有数据上预训练一个 LLM"轻量得多** |
| **降低[[幻觉]]风险 + 可引用** | 希望 LLM **引用通过检索机制提供的数据**，而不是依赖自己的内部知识。**RAG 还能实现更准确的数据引用（citations），把 LLM 输出连回其真值来源** |
| **回答知识截止之后的新事件/概念** | 虽然有 **MEMIT** 这类"用新知识更新 LLM 参数"的记忆编辑技术，但**它们还不够可靠或可扩展**；如第 7 章所述，**持续训练 LLM 来保持知识更新既昂贵又有风险** |
| **回答长尾实体（long-tail entities）相关查询** | 长尾实体**在预训练数据集中极少出现** |

##### 12.1.1 LLMs Struggle with the Long-Tail（p284）

> [!abstract] 核心事实：记忆是"样本低效"的
> - **LLM 通常需要大量样本才能记住一个事实**；
> - **记忆能力是概率性的**，所以**我们无法预测 LLM 在训练中需要看到多少样本才能记住**；
> - 这种**样本低效性（sample-inefficiency）**意味着 **LLM 难以回答关于训练数据中极少出现的实体与概念的问题**。

**Kandpal et al. 的量化证据**：

| 相关文档在预训练数据集中的出现次数 | BLOOM-176B 的 QA 准确率 |
|---|---|
| **10 次** | **25%** |
| **10,000 次** | **55%** |

- **更大的 LLM 记忆一个事实所需的样本相对更少**；
- 但**仍有大量长尾概念是 LLM 记不住的**；
- **LLM 规模与记忆能力之间是 log-linear（对数线性）关系** → 意味着 **LLM 需要达到千万亿（quadrillions）量级的参数，才能在长尾数据相关任务上具有竞争力**。

**改善记忆的其它手段**（非 RAG）：

| 手段 | 做法 |
|---|---|
| **多训几轮 / 上采样** | 对希望被记住的概念与事实，**训练更多 epoch 或在训练集中上采样**对应数据 |
| **修改学习目标** | **上调代表事实的 token 的训练 loss 权重** |
| **课程学习（curriculum learning，第 2 章）** | **Jagielski et al. 表明：训练阶段早期看到的样本更容易被遗忘** → **调整样本呈现顺序**，让想记住的数据有更高的记忆概率 |
| **RAG** | 本章主线 |

**书中练习**：几乎每个 LLM 都训过 Wikipedia（被认为是高质量数据集），而 Wikipedia **有不太知名的人物页面**（如低级别联赛的足球运动员）。挑一个这样的人，**问 LLM 那些答案就在其 Wikipedia 页面上的问题**，并在**不同规模的 LLM** 上重复；再用**较知名的人物**（页面大小可作为流行度的伪指标）对比。**LLM 规模是否影响其回答这些问题的能力？**

#### 12.2 Typical RAG Scenarios（p285）

**四大流行场景**：

| 场景 | 说明 |
|---|---|
| **Retrieving external knowledge（检索外部知识）** | **最主要的用例，在生产化上取得了大量成功**。用来**填补 LLM 的知识缺口，或降低幻觉风险** |
| **Retrieving context history（检索上下文历史）** | **LLM 上下文窗口有限**，但**我们常常需要比窗口能装下的更多上下文**才能回答 query；也希望能进行**比窗口更长的对话** → **按需检索部分对话历史或会话上下文** |
| **Retrieving in-context training examples（检索 in-context 训练示例）** | Few-shot learning 是让 LLM 熟悉任务 input-output 映射的有效手段。**根据当前输入动态选择 few-shot 示例**可以使其更有效——**示例可在推理时从一个"训练示例数据存储"里检索** |
| **Retrieving tool-related information（检索工具相关信息）** | 如第 10 章所述，LLM 可调用软件工具。**可用工具列表及其描述存在 tool store 里，LLM 用检索来做工具选择**。工具相关信息也可包括 **API 文档** |

#### 12.3 Deciding When to Retrieve（p285）

**agentic 工作流中每一步，LLM 都有三种推进方式**：① 用自己的内部能力；② 从若干数据存储中选；③ 从若干软件工具中选。

**问题**：有些任务 **LLM 用参数记忆就能完全解决**，但**一个或多个数据存储里也可能含有解题所需的数据**。既然 RAG 好处这么多，**是不是默认就该用 RAG？**

> [!warning] 反直觉答案：不一定（Mallen et al.）
> 本章前面说 LLM 对长尾信息吃力、RAG 能有效回答长尾实体的问题；但 **Mallen et al. 表明：对于更流行的实体，LLM 有时反而比 RAG 答得更好。**
> **原因：检索模型有其不可避免的局限——它可能检索到不相关或不正确的信息，从而误导 LLM。**

**动态决定是否检索的判据**：

| 判据 | 说明 |
|---|---|
| **query 是否关于更常出现的实体** | 例：LLM 更可能记住 **Taylor Swift 的生日**，而不是**某支本地乐队替补鼓手的生日**（后者的 Wikipedia 页面只是个 stub） |
| **query 是否有时效性约束** | 即**解题所需的数据在 LLM 知识截止日之前可能根本不存在** |
| **模型是否被持续预训练 / 记忆调优过**（第 7 章），且**该 query 与训练所覆盖的概念相关** | 若是，可优先用内部记忆 |

**用 Wikipedia 当"伪流行度指标"**：若**通用问答**场景下，**输入中实体的 Wikipedia 实体计数超过某个阈值**，LLM 就可以选择**不使用 RAG、自行回答**。**注意阈值随 LLM 而异**。**该策略只有在你很了解 LLM 的预训练数据集时才有效。**

> [!tip] 附加收益
> **动态决定何时检索还能优化模型的延迟与响应速度**，因为 **RAG 流水线会引入额外开销**。

> [!abstract] 一条极实用的经验法则
> **动态检索只在用非常大的 LLM 时才有用。对于较小的模型（7B 及以下），几乎总是"优先用 RAG 而不是依赖 LLM 内部记忆"更有利。**

#### 12.4 The RAG Pipeline（p287）

> [!abstract] 从 retrieve-read 到六阶段流水线
> 基础形态是第 11 章的 **retrieve-read** 框架。但**实践中要让 RAG 在生产环境跑起来，通常需要加很多"花里胡哨的附加件"**——即往 retrieve-read 框架上再加若干可选阶段。
> 你的流水线阶段可能是：
> **rewrite → retrieve → rerank → refine → insert → generate**，且**其中某些步骤本身可能又包含多个阶段**。

> [!info] 建议复习原书图表：第 288 页 - 图 12-1 RAG pipeline
> 图 12-1 给出完整 RAG 流水线的各阶段与参与组件。**核心结论：RAG 不是"检索 + 塞进 prompt"两步，而是一条六阶段流水线；除 retrieve 和 generate 外，其余阶段都是可选的，是否包含取决于你在性能与延迟之间的权衡。**

**贯穿全书示例**：一个**回答加拿大政治与议会活动问题**的 RAG 应用，知识库是**议会会议记录（transcripts of parliamentary proceedings）**。

**各阶段概览**：

| 阶段 | 目的 |
|---|---|
| **Rewrite** | 用户发出 query 后，**改写它以使其更适合检索**。IR 传统上叫 **query expansion（查询扩展）**。**因 query 空间与文档空间存在词汇不匹配（vocabulary mismatch）而尤为有用** |
| **Retrieve** | 用检索模型取回与 query 相关的文档。**可是一个很长的多阶段流水线** |
| **Rerank** | 文档空间很大时，**用更高级的检索模型在计算上不可行** → **两步走**：**第一步用更快的方法（如今通常是嵌入方法）取回潜在相关文档列表（优化 recall）；第二步按相关性重排（优化 precision）**，取 top-k 作为上下文 |
| **Refine** | 文档**可能塞不进上下文窗口 → 需要缩短**；也**可以改写得让 LLM 更可能用上它** |
| **Insert** | 决定**如何把内容排布进 prompt**。默认是把所有文档拼接；也可**逐个喂入再做结果集成**。**文档在 prompt 中的顺序也会产生影响** |
| **Generate** | LLM 读取含 query 与上下文的 prompt 并生成响应。**可一次生成完，也可让检索与生成交错（interleave）**：生成几个 token → 再检索 → 再生成…… |

- **每一阶段的输出都可以再过一遍 verify 阶段**，评估输出质量甚至采取纠正措施。**verify 可用启发式方法，也可用 AI 方法。**
- **在 agentic 工作流中，query 可能由 LLM 生成**（而非人类用户）：**agent 可在任意时刻判定自己需要检索数据以推进任务**，从而启动上述流水线。
- **除 retrieve 与 generate 外，其余步骤都是可选的。**

##### 12.4.1 Rewrite（p289）

**为什么需要改写**：**query 空间与文档空间通常不匹配** —— query 使用的**词汇、措辞、语义**可能与文档中表达相关概念的方式**差异巨大**。

**示例**：

```
Query: "Which politicians have complained about the budget not being balanced?"
数据存储中的文本: "Senator Paxton: 'I just can't stand the sight of our enormous deficit.'"
```

**若用更依赖关键词的传统检索方法，这段文本可能不会被判为相关。嵌入方法弥合了这一鸿沟（相似句子的嵌入在嵌入空间中更近），但并未彻底解决问题。**

> [!tip] 用户 query 里混了指令怎么办？
> 用户可能连指令一起写进去：*"Which politicians have complained about the budget not being balanced? **Provide the results in the form of a table.**"*
> → **必须先把 query 与指令分离**，再把 query 送进检索流水线。**可以用 LLM 配合第 5 章的 CoT、第 10 章的 ReAct 等提示技术来完成。**

**传统路线：Query expansion**

- 基本做法：**给 query 加上关键词的同义词与其它主题信息**。
- **久经考验的方法：pseudo-relevance feedback（PRF，伪相关反馈）**
  1. **用原始 query 检索文档**；
  2. **从这些文档中抽取显著词（salient terms）**；
  3. **把这些词加入原始 query**。

**PRF 实战（本书示例）**：

1. 用 **BM25** 返回 k 篇候选文档；
2. 用 **term frequency**，或**更有效的 Tf-IDF**，从返回的文档中抽取显著词；
3. 本例抽出的显著短语是：**"fiscal policy"、"deficit"、"financial mismanagement"、"budgetary reforms"**；
4. 把这些短语加入原始 query → 成功检索到 *"Senator Paxton: 'I just can't stand the sight of our enormous deficit!'"*

**LLM 驱动的 query expansion（近年更受重视）**：**Query2doc** 与 **HyDE（Hypothetical Document Embeddings）**。

**HyDE 的做法**：**把 query 交给 LLM，让它生成一个"包含该 query 答案的假想文档（hypothetical document）"**，然后**用这个假想文档作为（或并入）query 去检索**。

**示例 prompt（verbatim）**：

```
Prompt: For the provided query, generate a hypothetical document in 2 sentences or
less that answers the query. Assume the documents are transcripts of Canadian parlia-
mentary proceedings, containing verbatim statements of representatives in the House
and Senate.
Query: Which politicians have complained about the budget not being balanced?
```

该 prompt 包含四部分：**① 生成假想文档的指令；② 期望的长度限制；③ 对含相关文档的文档语料的描述；④ 原始 query**。

LLM 生成的假想文档（verbatim）：

```
LLM: "Honorable Senator Mark Wellington stated, This government's failure to balance
the budget is unacceptable and jeopardizes our economic future. Similarly, MP Emily
Fraser remarked, We cannot continue on this path of reckless spending without address-
ing the deficit—it's time for real fiscal responsibility."
```

> [!abstract] 为什么"事实错误"的文档反而有用？
> **这个假想文档在事实上并不准确，甚至可笑（加拿大并没有叫 Mark Wellington 的参议员或 Emily Fraser 的议员）**——但**它包含的措辞与语义，与真实政客谈论该话题时的说法非常相似**。
> **用它（可选地与原始 query 结合）作 query，其与"真实政客谈论该话题的实例"在语义上相似的概率，就比单用原始 query 更高。**

**实践要点**：

- **假想文档的长度可与检索单元的典型长度相近**；
- **可以用更小的 LLM 来生成假想文档**（因为**这个场景不关心事实性保证**）；但**小模型生成高质量假想文档的能力也较弱** → **需要管理这个权衡**；
- **LangChain 与 LlamaIndex 都提供了基于假想文档的 query 改写实现**；
- **如果模型在该数据语料上做过预训练或微调，那么在 prompt 中加入对该语料的描述，会让生成的文档更可能遵循该语料的格式与语言风格**。

> [!warning] 陷阱：主题漂移（topic drift）
> **假想文档可能在生成前几个 token 之后就漂移到不相关的主题。** **提高 query 中 token 的 logits bias（upweighting the logits bias）可以部分缓解这个问题。PRF 技术同样易受主题漂移影响。**

**PRF 与假想文档的结合**：

- **Li et al. 的 query2document2keyword**：LLM 先用 query 生成假想文档（类似 HyDE），**再被提示从该文档中抽取显著关键词**。
- **提升关键词质量**：用第 5 章的 **self-consistency** —— **重复生成关键词多次，然后按"出现在多少次生成结果中"选出 top 关键词**。
- **另一种结合**：**先做首轮检索返回 top-k 文档，再用 LLM 从这些返回的文档中生成显著关键词，加入 query**。

**反向路线：改写文档（而非 query）**

- 思路：**把文档表示成更靠近 query 空间的形式**。例子：**doc2query**、**contextual retrieval**。
- 权衡：**文档改写技术在数据存储很大时初期成本高**，但**能降低推理期延迟**（因为推理时**几乎不需要做 query 改写**）；而 **query 改写技术简单易实现、易集成进 RAG 工作流**。

**另一种 query 改写：query decomposition（查询分解）**

- 对 agentic 工作流中的复杂 query，**让 LLM 把任务拆成多个 query**，**可顺序或并行执行**（取决于分解方式）。见第 10 章。
- **如果外部数据是数据库这类结构化形式，query 需要被改写成 SQL 查询或等价形式**（第 10 章）。

##### 12.4.2 Retrieve（p293）

> [!danger] 本章最重要的一句话
> **retrieve 是 RAG 流水线中最关键的一环。原因显而易见：所有 RAG 应用都被检索质量所瓶颈。** 哪怕你用的是世界上最好的语言模型，**如果检索步骤没有取回答题所需的正确文档，你也拿不到正确结果。**
> → **因此这一步应当聚焦于提升 recall（召回率）。**

**技术选型取决于**：**query 的预期性质**（是否有相当比例能靠关键词或正则匹配就答上来？）、**预期的 query-文档词汇不匹配程度**、**延迟与算力限制**、**性能要求**。

> [!quote] 作者的呼吁
> **信息检索（IR）研究界研究这些问题已经很久了。现在检索在 NLP 中比以往任何时候都更受关注，我却注意到很多人在"重新发明轮子"，而不是复用 IR 的洞见。** 想了解检索研究洞见，去看 **SIGIR、ECIR、TREC** 等顶级 IR 会议的论文。

###### The Unreasonable Effectiveness of BM25（p293）

- **尽管存在高级的深度学习检索技术，关键词匹配/概率检索技术如 BM25 仍可以是一个非常强的基线**；**当与 query 或文档改写配合使用时，甚至可能对你的应用已经足够好**。
- **Apache Lucene/ElasticSearch 支持的其它传统技术**：**Tf-IDF、DFI（divergence from independence）、DFR（divergence from randomness）、IB（information based）、Dirichlet similarity、Jelinek Mercer similarity**。**每个度量都有若干可调参数**（详见 "Tweaking the Base Score"）。

**混合检索（hybrid search）**：

- **当你希望"所有包含某个特定词或短语的文档都被检索到"时，嵌入检索方法并不总是合适** → **惯例是把关键词方法与嵌入方法结合，称为 hybrid search**，两种方法的结果合并后送进流水线下一步。**大多数向量数据库都以某种形式支持混合检索。**

> [!info] 建议复习原书图表：第 294 页 - 图 12-2 Hybrid search
> 图 12-2 展示关键词检索与嵌入检索并行、结果合并的流程。**核心结论：BM25 负责"必须命中某个词"的精确召回，嵌入负责语义召回，两者互补——这是生产环境的默认配置。**

**元数据过滤**：作者强烈推荐。**在数据表示与存储阶段收集的元数据越多，检索结果越好**。例：**若预先对数据存储做过主题建模，就可以把搜索结果限制在某个主题子集内**——过滤条件可以是**硬编码规则**，也可以**由 LLM 决定**。

###### Generative retrieval（p294）

**设想**：**如果 LLM 能直接识别出该检索哪篇文档，从而彻底不需要检索技术呢？** 这就是 **generative retrieval（生成式检索）**。

**做法**：**给文档分配标识符（docIDs），并教会 LLM"文档 ↔ docID"的关联关系**。**一篇文档可关联一个或多个 docID**。

| docID 类型 | 说明 | 局限 |
|---|---|---|
| **Single tokens** | 每篇文档用词表里一个新 token 表示 → 推理时**每篇想检索的文档只需输出一个 token**。**Pradeep et al. 用 T5：encoder 词表是标准 T5 词表，decoder 词表是 docIDs** | **只在文档语料较小时可行** |
| **Prefix/subset tokens** | **Tay et al. 用文档的前 64 个 token 作 docID**；**Wang et al. 用文档中随机选取的 64 个连续 token** | — |
| **Cluster tokens** | **按语义（如用嵌入）对文档语料做层次聚类，docID 是各层 cluster ID 的拼接** | — |
| **Salient keyword tokens** | docID 由代表文档主题的关键字构成。例：一篇讲 Transformer 架构的文档 → docID `"transformer_self-attention_architecture"` | — |

**如何教会 LLM 这个关联？**

- **基于训练的索引（training-based indexing）**：微调模型。但**微调需要大量资源，且不适合语料频繁新增文档的场景**。
- **Askari et al. 的免训练方案（few-shot）**：
  1. **为语料中每篇文档用语言模型生成 pseudo queries（伪 query）**——**即"答案就在该文档中"的那些 query**；
  2. **把这些伪 query 以 few-shot 方式喂给语言模型，要求它生成 docIDs**；
  3. 推理时，**给模型一个 query，要求它生成相关的 docID(s)**；
  4. **用 constrained beam search 保证模型生成的 docID 对应语料中一个合法的 docID**。

> [!info] 建议复习原书图表：第 295 页 - 图 12-3 Generative retrieval
> 图 12-3 展示"伪 query → few-shot → 生成 docID"的免训练生成式检索流程。**核心结论：生成式检索把"检索"变成了"生成"，省掉了独立的检索模型，但代价是只适合小而结构清晰的语料。**

**也可以通过元数据检索文档**：例，模型可以要求检索"苹果 2024 年报"——通过微调或 few-shot 让模型生成正确的标识符。

> [!warning] 适用边界
> **生成式检索只适用于：文档语料相对较小、语料内部冗余有限、或文档属于一组定义良好的类别**（例如"所有美国上市公司的年报"）。

###### Tightly-coupled retrievers（p296）

- **松耦合（loosely-coupled）检索器**：第 11 章的嵌入检索中，**嵌入模型通常独立于"接收检索结果的语言模型"**。
- **紧耦合（tightly-coupled）检索器**：**训练它时让它从 LLM 反馈中学习** —— **它学会检索那些"最能帮助 LLM 对给定 query 生成正确输出"的文本**。
  - **可以与生成器 LLM 一起作为单一架构联合训练**，也**可以用已训练 LLM 的反馈单独训练**。
- **例子：Zhang et al. 的 LLM-Embedder** —— **一个统一的嵌入模型，在一个模型里支持多种检索需求**（从知识检索到检索最优 few-shot 示例）。**训练信号有两种：① 训练嵌入模型常用的对比学习（第 11 章）；② LLM 反馈** —— **一个检索候选若能提升 LLM 回答该 query 的表现，就从 LLM 反馈中获得更大奖励**。

> [!note] 定位
> **紧耦合检索器是你工具箱里的又一件工具，绝不是 RAG 流水线中的必要步骤。**

###### GraphRAG（p296）

**要解决的问题**：**前述所有检索方法都无法很好地回答"需要在文档语料的不同部分之间建立联系"的问题，也无法回答"跨数据集对高层主题做总结"的问题。** 例：*"What are the key topics discussed in this dataset?"*（这个数据集讨论了哪些关键主题？）—— 前述所有检索技术在这个 query 上都会表现很差。

**做法（Microsoft 的 GraphRAG）**：

1. **从底层数据语料中抽取实体与关系，构建知识图谱**；
2. **在图上进行层次化语义聚类（hierarchical semantic clustering）**；
3. **为每个聚类生成摘要**；
4. **这些摘要使得回答主题性（thematic）问题成为可能**。

> [!warning] 代价
> **GraphRAG 准备知识图谱需要大量初始算力，对较大的数据集可能是禁止性的（prohibitive）。**
> **抽取实体容易，抽取相关的关系更难。**

##### 12.4.3 Rerank（p297）

**两阶段设计**：**初始阶段取回相关文档列表 → 一个或多个重排阶段把它们按相关性排序**。

> [!note] 为什么 reranker 只跑在检索结果上？
> **reranker 通常比 retriever 更复杂的模型，因此只对检索结果运行** —— **否则我们干脆直接拿 reranker 当 retriever 用了。**

**Cross-encoder（交叉编码器）**

- **reranker 通常是在特定用例上微调过的语言模型**；
- **可以用 BERT 类模型构建相关性分类器**：**给定 query 与文档，模型输出"该文档与回答该 query 相关"的概率**；
- **这类模型叫 cross-encoder**，因为 **query 与文档被一起编码**；
- 相对地，**第 11 章讨论的嵌入检索模型叫 bi-encoder（双编码器）**，**query 与文档被编码成独立的向量**。

**BERT cross-encoder 的输入格式（verbatim）**：

```
[CLS] query_text [SEP] document_text [SEP]
```

**Sentence Transformers 的 cross-encoder 用法（verbatim）**：

```python
from sentence_transformers import CrossEncoder
model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-12-v2", num_labels=1)
query = 'When was the Apple iPhone 15 launched?'
documents = ['Apple iPhone 15 launched with great fanfare in New York',
'He was foolish enough to believe that gifting an iPhone would
  save the relationship',
'On September 22, 2023, I lined up at the Central Park store for the launch of
  the iPhone 15']
ranks = model.rank(query, documents)
for rank in ranks:
   print(rank['score'], documents[rank['corpus_id']])
```

> **因为设了 `num_labels = 1`，模型会把它当作回归任务**，用 **sigmoid 激活函数输出 0 到 1 之间的分数**。

**ColBERT（late interaction）**

- 如今 reranking 也用 **ColBERT（Contextualized Late Interaction over BERT）** 这类更先进的模型。
- **与 cross-encoder 不同，ColBERT 类模型允许预先计算文档表示，从而推理更快。**
- **做法**：**query 与文档分别用 BERT 编码，为 query 与文档中的每个 token 生成 token 级嵌入向量**；**对 query 中的每个 token，把它的嵌入与文档中所有 token 的嵌入比较，产生相似度分数**；**把每个 query token 的最大相似度分数相加，得到最终相关性分数**。
- **这种架构称为 late interaction（后期交互）**——**query 与文档不一起编码，只在流程后期才交互**。**由于文档嵌入可以提前创建并存储，它比传统 cross-encoder 省时。**

> [!info] 建议复习原书图表：第 298 页 - 图 12-4 ColBERT
> 图 12-4 展示 query 与文档各自的 token 级嵌入在后期做 MaxSim 求和的交互过程。**核心结论：late interaction 在"cross-encoder 的精度"与"bi-encoder 的可预计算"之间取了折中。**

###### Query likelihood model（QLM，p300）

**定义**：**QLM 估计"给定一个候选文档作为输入，生成该 query 的概率"**。

**做法**：**把 LLM 当 QLM 用，利用其零样本能力，按 query token 的概率对候选文档排序**；也可**在 query 生成任务上微调 LLM**，提升其作为 QLM 的适用性。

**典型 prompt（verbatim）**：*"Generate a question that is most relevant to the given document \<document content\>"*

**流程**：从检索阶段拿到 top-k 文档 → **把每个文档配上该 prompt 喂给 LLM** → **用模型 logits 计算 query token 的似然** → **按似然对文档排序，得到相关性排名**。

> [!warning] 两个硬约束
> 1. **Zhuang et al.：一个指令微调过的模型，如果其指令微调训练集里不包含 query 生成任务，就会丧失作为有效零样本 QLM 的能力。** —— **这又是一个"指令微调模型在未训练过的任务上表现退化、不如 base 模型"的案例。**
> 2. **要计算 query token 的概率，需要访问模型 logits。成书时包括 OpenAI 在内的大多数专有模型提供商尚不提供完整的 logits 访问** → **LLM-as-a-QLM 只能用开源模型实现。**

> [!tip] 延迟权衡
> **为降低延迟，你会希望 QLM 尽可能小；但小模型作为 QLM 效果更差。有效地微调一个小 LLM 来做 query 生成，可能是最佳平衡点（sweet spot）。**

###### LLM distillation for ranking（p301）

**decoder LLM 也被训练来直接对候选文档排序，三种方式**：

| 方式 | 做法 | 评价 |
|---|---|---|
| **Pointwise** | **每个候选文档单独喂给 LLM**，LLM 给出**关于其相关性的布尔判断**（也可给数值分数，但**远不可靠**） | **最容易使用，但可能不是最有效** |
| **Pairwise** | **对每一对候选文档，LLM 指出哪个更相关**；要得到完整排名需做 **$N^2$ 次比较** | **最有效**（因为有直接比较）；但**比较次数多** |
| **Listwise** | **所有候选文档打上标识符一起喂给 LLM**，要求它**按相关性降序生成标识符的排序列表** | **可能需要很大的上下文窗口** |

> [!info] 建议复习原书图表：第 302 页 - 图 12-5 Decoder LLM rerankers
> 图 12-5 并排展示 pointwise / pairwise / listwise 三种重排范式。**核心结论：三种方式在"效果"与"成本（比较次数/上下文长度）"上形成阶梯，pairwise 最准但最贵。**

**排名 LLM 的例子**：**RankGPT、RankVicuna、RankZephyr**。**它们通过从第 9 章学的"蒸馏更大 LLM"来训练。**

**训练 RankVicuna 的流程**：

1. **把训练集中的 query 过一个一级检索器（如 BM25）**，生成候选文档列表；
2. **把这个列表交给更大的 LLM，生成排好序的候选列表**；
3. **用 (query, 排好序的列表) 微调较小的 LLM**。

> [!note] 两条实证发现
> 1. **随着一级检索效果提升，RankVicuna 能带来的性能增益会因收益递减而下降**；
> 2. **通过对候选文档的输入顺序做打乱（shuffling）来增强数据集，能提升模型性能。**

> [!tip] 组合技巧
> **可以合并 retrieve 与 rerank 两阶段的结果来得到最终相关性排名**（例如**为了强制关键词加权**）。也**可以按元数据给相关性排名加权**，比如**按发布日期加权（越新的文档权重越高）**。

##### 12.4.4 Refine（p303）

**目的**：候选文本检索并选出之后要喂给 LLM，但 **LLM 上下文窗口有限 → 可能要缩短文本长度**；也**可能想改写它，使其更易被 LLM 处理**；**也可以按某些规则过滤掉部分检索到的文本**。

> [!note] refine 可以是独立阶段，**也可以与最终的 generate 阶段配对**——**在精炼检索文档之后立刻给出最终响应，作为同一 prompt 或 prompt chain 的一部分**。

###### Summarization（p303）

- **在检索 chunk 比较大时有用**。
- **抽取式（extractive）**：**从原文中抽取关键句子，不做修改**。
- **抽象式（abstractive）**：**从零生成，取材于原文内容**。
- **摘要器还可充当质量过滤器**：**若文档与 query 无关，它可以输出空摘要**。
- **摘要应当相关、简洁、忠实于原文**。

> [!warning] 目标不同
> **这些摘要不是给人看的，而是给 LLM 消费的。因此它们并不总是与传统摘要器有相同的目标。这里的主要目标是：生成一个能帮助 LLM 输出正确答案的摘要。**

| | 抽取式 | 抽象式 |
|---|---|---|
| **忠实性** | **几乎总是忠实的**（保留了原文的意思） | **有[[幻觉]]风险** |
| **相关性** | 较弱的整合能力 | **可能更相关**——**能整合文档内不同位置、甚至跨文档的信息** |

**Tightly-coupled summarizers（紧耦合摘要器）**：**虽然可以用 LLM 的零样本能力做两种摘要，但更有效（也更贵）的做法是微调它们，使生成的摘要被专门优化为"能让 LLM 生成正确答案"**。

**Xu et al. 的训练配方（本书重点推荐）**：

**抽取式**：
1. 为 **input query** 和**检索文档中每个句子**生成嵌入；
2. **在嵌入空间中选与 input query 最相似的 top-k 句子作为摘要**；
3. **嵌入距离衡量的是"该文档句子在帮助 LLM 生成正确输出方面有多有效"**；
4. **用对比学习训练（第 11 章）**：每个训练样本是三元组 (anchor, positive, negative)；
5. **训练样本的生成方式**：**对检索文档中的每个句子，把它前缀到 input query 前，计算"gold truth 输出 token 被生成的似然"**；
   - **似然最高的句子 → positive**；
   - **negative：选最多 5 个似然低于阈值的句子**。

**抽象式**：
1. **蒸馏一个更大的 LLM**（用它的输出微调更小的 LLM）；
2. **构造若干 prompt 模板，用更大的 LLM 对检索文档生成零样本摘要**——**注意是为所有检索文档生成单一摘要**；
3. 类似抽取式：**把每个生成的摘要前缀到 input text 前，计算正确输出 token 的似然**；**选似然最高的摘要进入训练集**；
4. **推理时：如果前缀任何给定摘要后，生成正确输出的似然比"完全不加摘要"还低，就判定该摘要所代表的文本无关，并生成空摘要** → **这就实现了对无关文档的过滤**。

> [!info] 建议复习原书图表：第 304 页 - 图 12-6 Abstractive summarization
> 图 12-6 展示紧耦合抽象摘要器的训练工作流（生成候选摘要 → 用"是否提升正确输出似然"打分 → 选最优进训练集）。**核心结论：摘要器的训练目标是"提升下游 LLM 答对的似然"，而不是"摘要本身像不像人写的摘要"。**

> [!warning] 换模型要重训
> **如果你打算更换目标 LLM，可能需要重新训练摘要模型。虽然摘要器可以跨模型迁移，但仍有轻微的性能退化。**

###### Chain-of-note（CoN，p306）

**动机**：**如果检索到的文本含有可能误导模型的无关内容，那会是有害的。** 本质上，LLM 必须应对三种情形：

1. **检索文档包含答案**，LLM 可直接用它生成正确输出；
2. **检索文档不含答案**，但**提供了有价值的上下文**，LLM 可**结合其内部知识**得出答案；
3. **检索文档与 query 无关，应被忽略**。

**LLM 并不擅长区分相关与无关的上下文。**

**解法（Yu et al. 的 chain-of-note）**：**为每个检索文档生成一条"笔记（note）"**，**其中包含该文档的摘要，并指明它是"含答案"、"只含相关上下文但不含答案"，还是"无关"**。

**示例 1（verbatim）**：

```
Prompt: Who succeeded Brian Mulroney as the prime minister of Canada in 1993?
Doc 1: Kim Campbell took over the reins of leadership in Canada in 1993, marking her
entry into history as the country's first female Prime Minister in 1993. Her tenure,
however, was short-lived, as she led the Progressive Conservative Party into a challeng-
ing federal election later that year.
Doc 2: Following Brian Mulroney's tenure, Canada witnessed the historic appointment
of its first female Prime Minister, marking a groundbreaking shift in the nation's politi-
cal landscape.
```

生成的 note：

```
LLM: The first statement mentions that Kim Campbell took over the leadership in
Canada in 1993, and the second statement refers to the period following Brian Mulro-
ney's tenure, leading to the appointment of Canada's first female prime minister. This
sequence implies that Kim Campbell's assumption of the prime minister role directly
followed Brian Mulroney's tenure, making her his successor.
```

> 单独看 Doc 1 并不能确定 Kim Campbell 是否**立即**接替了 Mulroney；**Doc 2 让它变得明确**。note 把两段"拼"了起来。

**示例 2（检索文档真的不含答案时）**：

```
Prompt: Did the Green Party of Canada support the proposed 2023 Public Transit bill?
Doc 1: The Green Party of Canada has historically emphasized the importance of sus-
tainable transportation as a key component of their environmental platform, advocat-
ing for policies that promote green infrastructure.
Doc 2: The proposed 2023 Public Transit bill garnered widespread attention and popu-
larity, reflecting a growing public consensus on the importance of sustainable trans-
portation solutions.

LLM: While the first passage indicates the party's historical emphasis on sustainable
transportation, and the second passage mentions the bill's popularity, neither confirms
the party's support or opposition to the 2023 bill.
```

→ **用这条 note，LLM 就能在检索文档不含答案时输出 "unknown"。** **这就是 CoN 真正的价值所在。**

**CoN prompt 模板（verbatim）**：

```
Prompt: You are provided a query along with {K} passages that potentially contain
information that can be used to answer the query. Write notes summarizing the key
points from these passages. Discuss the relevance of each of these passages to the given
question and state whether the answer to the query can be deduced from the content in
these passages.
```

**训练紧耦合 CoN 模型**：**微调一个 LLM 以引发 CoN 行为**。

- **数据集生成**：**提示 LLM 为示例 query 生成候选 notes → 人工评估过滤掉不正确或质量差的 notes**。最终数据集：**输入 = CoN prompt + input query + 检索文档；输出 = 对应的 note + query 的答案**。
- **加权 loss（重要细节）**：**note 可能比答案长得多，因此对所有 token 等权计算 loss 会让 note 在训练中获得显著更大的重要性，损害模型收敛。** → **加权 loss 方案：50% 的时间只在 answer token 上计算 loss。**

> [!tip] 使用建议
> **当检索结果已知包含大量噪声，或很可能根本没有相关文档可供服务该 query 时，加一步 CoN 非常有用。**
> ⚠️ **CoN 行为对小模型更难，因此应使用足够大的模型。**

##### 12.4.5 Insert（p308）

**问题**：确定好要喂给 LLM 的内容后，**如何在 prompt 中排布它**？

- **标准做法：把所有内容（或尽可能多的部分）塞满上下文窗口**；
- **替代做法：把每个检索到的文档/摘要/note 分别前缀到输入上单独喂给 LLM，然后合并输出**。

**利用"中间遗忘"现象重排序**：

> [!abstract] Liu et al. 的发现
> **语言模型更擅长回忆出现在上下文窗口开头与结尾的信息，相比之下中间部分更容易被忽略。**

**示例**：检索到 10 篇文档，按相关性排序为 Doc1…Doc10。可以这样在 prompt 中排列：

```
Doc1, Doc3, Doc5, Doc7, Doc9, Doc10, Doc8, Doc6, Doc4, Doc2
```

→ **最不相关的文档被放在上下文窗口的中间**，由于当前长上下文 recall 的局限，它们更可能被模型忽略。

**其它排序方案**：

- **按相关性正序**：`Doc1, Doc2, ..., Doc10`
- **按相关性逆序**：`Doc10, Doc9, ..., Doc1`

> [!warning] 适用条件
> **这些排序技巧只有在输入上下文非常长（5,000 token 以上）时才有用。**

##### 12.4.6 Generate（p309）

**标准做法**：一次性生成完整输出。
**替代做法**：**让生成与检索交错（interleave）** —— **生成一些输出 → 检索更多上下文 → 再生成一些 → 再检索……**

**优势**：**有助于在长文本生成中保持连贯性** —— **已生成的文本决定了下一步需要检索什么**。这个过程叫 **active retrieval（主动检索）**。

**何时停下生成、启动新一轮检索？**

| 策略 | 说明 |
|---|---|
| **每生成 N 个 token 后检索** | 固定步长 |
| **每生成一个文本单元后检索** | 文本单元可以是句子、段落、section 等 |
| **当判定当前可用上下文不足以继续生成时检索** | 最智能 |

**第三种的实现之一：FLARE（Forward-Looking Active REtrieval-augmented generation）**，作者提出两种方法：

- **FLARE-Instruct**：**提示 LLM 在需要额外信息以维持连贯生成时，用特定语法生成 query**。
- **FLARE-Direct**：**LLM 先生成一个候选的下一句。若该句中任何 token 的概率低于阈值，就激活检索流程**；否则**该候选句被接受为有效的续写，生成继续**。
  - 若要检索，**可以把生成的句子作为 query，但要把低概率 token 掩码掉（masking）**（因为它们若无关/错误，可能会扰乱检索器）；
  - 也**可以把该句子改写成关于那些低概率 token 的问题**。

**FLARE-Instruct 示例（verbatim）**：

```
Prompt: Write an article about Peruth Chemutai, the Ugandan Olympics medal winner.
FLARE-Instruct: Peruth Chemutai [Search(birthdate of Peruth Chemutai)] is a Ugan-
dan long-distance runner who specializes in the 3000 meters steeplechase. She gained
international recognition after [Search(what medals did Peruth Chemutai win)] win-
ning the gold medal in the women's 3000 meters steeplechase at the 2020 Summer
Olympics, becoming the first Ugandan woman to win an Olympic gold medal.
Early Life
Chemutai was born in the [Search(birthplace of Peruth Chemutai)], a region known
for [Search(what is the birthplace of Peruth Chemutai known for?)].'
```

**FLARE-Direct 示例（verbatim）**：

```
FLARE-Direct: Peruth Chemutai ( born July 10, 1999) is a Ugandan long-distance run-
ner who specializes in the 3000 meters steeplechase. She gained international recogni-
tion after winning the gold medal in the women's 3000 meters steeplechase at the 2020
Summer Olympics, becoming the first Ugandan woman to win an Olympic gold
medal.
Early Life
Chemutai was born in the Bukwo District, Uganda, a region known for its challenging
terrain and passionate long-distance runners.
```

> 书中原文说明：**下划线的 token 是低概率 token**，可通过检索相关文本来"回填"。**既可以掩码掉低概率 token 当作检索 query，也可以基于掩码 token 生成独立 query**，如 *"When was Peruth Chemutai born?"*。

**引用（citations）**：**生成的一个关键方面是给真值来源加上恰当的引用**。**可以微调 LLM，使其在回答用户 query 时连同引用一起给出**——**Cohere 的 Command-R 就是这样一个模型**。

> [!info] 建议复习原书图表：第 311 页 - 图 12-7 Comprehensive RAG pipeline
> 图 12-7 是本章的"总装图"，把六阶段与 verify 环节完整串起来。**核心结论：完整 RAG 流水线可以相当长，但对很多 RAG 应用来说延迟是关键考量——这提升了小语言模型或更快的非 LLM 方法的价值。**

#### 12.5 RAG for Memory Management（p311）

**一个被低估的应用：用 RAG 扩展 LLM 的上下文窗口。**

**一个典型 LLM prompt 通常包含以下（可选）内容**：

| 组成 | 说明 |
|---|---|
| **The pre-prompt / system prompt** | **每条 query 开头都带的总体指令**。取决于定制需求，**它可能占据上下文窗口的相当一部分** |
| **The input prompt** | **当前输入与指令**、**可选的 few-shot 训练示例**、**以及可能的通过检索获取的额外上下文** |
| **Conversational history** | **用户与 LLM 之间对话/交互的历史**。把它放进上下文窗口，用户才能与 LLM 进行**长而连贯的对话** |
| **Scratchpad** | **LLM 生成的中间输出（第 8 章讨论过）**，可供 LLM 在生成未来输出时参考。**它是 CoT 等提示技术的产物** |

**问题**：**很多情况下 LLM 有限的上下文窗口根本装不下这些数据**；而且**我们可能希望对话历史永久（through perpetuity）可用，即它随时间不断增长** —— **让全部对话历史对 LLM 可用，是实现个性化的关键一环**。

**解法：RAG —— 像操作系统管理内存一样，按需把相关内容换入换出 prompt。**

> [!info] 建议复习原书图表：第 313 页 - 图 12-8 Typical OS memory hierarchy
> 图 12-8 展示 OS 的"寄存器 → 缓存 → 主存 → 磁盘"层次结构。**核心结论（类比映射）：上下文窗口 ≈ 主存（LLM 可直接访问、快而贵）；RAG 记忆系统 ≈ 虚拟内存（大、慢、便宜，按需换入换出）。**

**类比细节**：OS 中**处理器需要数据时，先尝试从层次结构的最低层访问；若不在，就到上一层找；找到后把所需数据换入较低层，并换出当前不需要的数据**。这样 OS 就能支持**一个处理器可直接快速访问的主存**，以及**一个大得多、可在需要时换入的虚拟内存**。

**同理于 LLM**：**上下文窗口类似于主存（LLM 可直接访问）**；**通过实现一个类似 OS 虚拟内存的记忆系统，我们可以无限扩展上下文窗口**。这有助于**个性化 LLM——让它完全访问一个用户的对话历史及其隐式与显式偏好**。

**支持库**：**Letta（原 MemGPT）**、**Mem0**。

> [!warning] 递归摘要的替代方案及其缺陷
> **换入换出的另一个选择（或补充）是递归地总结对话历史。但摘要是有损过程，可能无法保留文本的语义——像作者语气这样有价值的细微差别会在摘要中丢失。**

#### 12.6 RAG for Selecting In-Context Training Examples（p314）

**做法**：**通过从一个"训练示例列表数据存储"中检索最优示例，动态选择 few-shot 学习的示例**。**对给定输入，检索到的 few-shot 示例应当最大化 LLM 生成正确答案的概率。**

- **简单方法**：**生成输入的嵌入，检索嵌入与输入嵌入最相似的示例**。**这是个有希望的开端，但我们可以做得更好。**
- **Wang et al. 的 LLM Retriever（LLM-R）**：**用 LLM 反馈训练一个模型，去检索那些"其加入会提高 LLM 生成正确答案概率"的 few-shot 示例**。

> [!info] 建议复习原书图表：第 314 页 - 图 12-9 LLM-R workflow
> 图 12-9 展示"BM25 取 top-k → LLM 反馈重排 → 训练奖励模型 → 蒸馏出检索模型"的流程。**核心结论：检索 few-shot 示例的目标不是"语义最像"，而是"最能帮 LLM 答对"——和紧耦合摘要器/检索器是同一套思想。**

**LLM-R 训练流程**：

1. 对训练集中每个 input query，**用 BM25 这类检索模型取回 top-k few-shot 示例**；
2. **用 LLM 反馈给这些示例重排**：**把每个示例前缀到输入上，计算 ground-truth 输出 token 的概率**；**按对数概率降序排列**；
3. **用排好序的示例训练一个奖励模型**；
4. **再把奖励模型蒸馏，训练出最终的检索模型**。

#### 12.7 RAG for Model Training（p314）

> [!question] 前面所有 RAG 应用都发生在 LLM **推理期**。那么 **RAG 能否也用于模型预训练与微调？** —— **可以！**
> **作者判断：这是一个被低估的研究领域，预计未来几年会看到更多 LLM 利用它。**

**REALM（Retrieval-Augmented Language Model）** —— RAG 领域的开创性工作之一。

> [!info] 建议复习原书图表：第 315 页 - 图 12-10 REALM architecture
> 图 12-10 展示 REALM 的预训练与微调框架。**核心结论：REALM 把"检索"与"生成"整合成单一模型、联合训练，让检索器学会"取回能帮助预测被掩码 token 的文本"。**

**架构的两个组件**：

1. **knowledge retriever（知识检索器）**
2. **knowledge-augmented encoder（知识增强编码器）** —— 一个 **BERT 式的 encoder-only 模型**

**两者都是可微的，因此可以联合训练。**

**工作机制**：

- **检索器为外部知识库中的所有文档生成嵌入**；**检索 = 找出与输入嵌入相似度最大的文档**；
- **在 MLM 预训练阶段，检索器的 loss 函数鼓励它取回"有助于预测被掩码 token"的文本**；
- **被掩码的 token 随后通过同时 attend 输入文本与检索文本来预测**；**检索文本应当含有使掩码 token 预测变得容易的相关上下文**。

**REALM 的三条训练优化策略**：

| 策略 | 说明 |
|---|---|
| **掩码命名实体或日期** | 使模型**学会利用检索到的上下文来预测它们** |
| **始终往检索文档里加一篇"空文档"** | 因为**并非所有被掩码的 token 都需要外部知识才能预测** |
| **排除"平凡检索"（trivial retrievals）** | **检索到的文档理应包含预测掩码 token 所需的上下文，而不是该 token 本身** → **那些在检索文本中就直接含有该掩码 token 的检索结果被排除** |

#### 12.8 Limitations of RAG（p316）

> [!warning] RAG 强大，但并未解决 LLM 的所有局限。坑包括：
> 1. **依赖文本片段的检索，会让 LLM 依赖表层信息（surface-level information）来回答 query，而不是对问题空间的更深理解**；
> 2. **检索成为流水线的限制因素（limiting factor）**——**如果检索过程没能抽取到合适的候选文本，LLM 再强大的能力也全都白费**；
> 3. **有时检索过程会抽出与 LLM 参数记忆中的知识相矛盾的文档。在没有真值（ground truth）的情况下，LLM 很难化解这些矛盾。**

##### 12.8.1 How Do LLMs Deal with Contradictory Information?（p317）

**成因**：**LLM 内部表示中的知识，可能与 RAG 检索到的内容相矛盾**。原因多样：**LLM 训练数据集中过时或不正确的内容**、**用户提供的上下文中的错误**、**或 RAG 检索到不正确/不相关的文档**。我们希望 LLM **能够忽略不正确的内容**——**这极其困难，因为 LLM 无法访问真值**。

**RECALL 基准（Liu et al.）**：**Robustness against External CounterfactuAL knowLedge** —— 测试 **LLM 在 prompt 中存在反事实信息时的鲁棒性**。

> [!abstract] 两条实证发现
> 1. **有证据表明：当 LLM 被喂入"逻辑上不一致"的信息时，它们倾向于更依赖自己的内部表示；但如果不一致更偏"事实性"，模型则倾向于偏好 prompt 中的信息。**
> 2. **一个重大发现：模型在处理矛盾信息时，其输出的置信度显著下降（notable drop）** → **因此我们可以用 LLM 的输出概率来指导后续更专门的处理。**

#### 12.9 RAG Versus Long Context（p317）

**背景**：第 5 章提到"有效上下文窗口有限"是 LLM 的局限之一，但这正是近期进展迅速的领域。

| 时间 | 上下文窗口 |
|---|---|
| **2023 年初之前** | 标准只有**最多几千 token** |
| **2023 年后** | **Anthropic 等宣布支持超过 100,000 token** |
| **2024 年初** | **Google 发布 Gemini 1.5 Pro，支持 100 万 token 上下文** |

**needle-in-a-haystack 测试**：为评估"上下文变大对性能的影响"，人们设计了若干测试。**Greg Kamradt 的实现**：**把一个随机事实或陈述（the needle）加到上下文（the haystack）中间，然后问 LLM 那些"答案为该 needle"的问题**。

> [!warning] 作者对这些测试的保留态度（很中肯）
> 1. **要"持保留态度"（take with a grain of salt）**——**这些测试往往只评估 LLM 的信息召回能力**；
> 2. **现实世界中极少有 needle-in-a-haystack 问题；而且 LLM 大概本来就不是解决这类问题的正确工具**——**更便宜、更快的检索模型足以胜任大多数 needle 检索任务**；
> 3. **许多测试把随机句子/段落作为 needle 加进上下文，而上下文其余内容与 needle 正交（orthogonal）**——**这并不反映现实**，**现实中大部分共现文本在某种程度上是相关的**。**相关文本常常充当干扰项（distractors），阻碍 LLM 得出正确结论**。**事实上，这正是 RAG 流水线中需要开发严格的 rerank 与 refine 步骤的原因之一！**

**结论**：**长上下文模型可用于分析超长文档，也能降低 rerank 与 refine 步骤的复杂度。建议在可行的情况下凭经验计算其中的权衡。**

> [!question] 书中练习（设计得很巧）
> 从**大东京地区各铁路系统的所有 Wikipedia 页面**里抽取文本；设计若干询问路线信息的问题；**含答案的文本即 needle**。把 needle 插入上下文，并从抽取的文本中**在 needle 前后各插入 200 token**（近似到最近的句子边界）；**生成 10 次**看 LLM 能否答对。**再往 prompt 首尾各加 200 token，迭代直到达到最大上下文长度。** **随着上下文变大，任务性能如何变化？在多个模型上试。**
> 另外：**把书中 RAG 流水线代码里的 rerank 与 refine 步骤去掉，直接把检索结果喂给一个支持长上下文（100K+ token）的 LLM。性能是上升还是下降？**

> [!tip] 成本类比（很形象）
> **完全放弃检索、改用长上下文模型，就像"买台笔记本却把所有文件都存在内存里而不是磁盘上"。** 毫无疑问长上下文成本会大幅下降，**但检索仍相对更便宜**。

#### 12.10 RAG Versus Fine-Tuning（p318）

> [!abstract] 这场辩论归结为一个更根本的问题
> **"这个任务的哪些方面，我可以交给 LLM 本身完成，哪些方面必须依赖外部来源？"**

| 路线 | 适用 | 代价/局限 |
|---|---|---|
| **Retrieval（RAG）** | **按需（on demand）整合知识** | **LLM 只接触到表层信息，没有机会学习数据之间的联系** |
| **Continued pre-training / 微调** | 同样可整合外部知识 | **需要一个昂贵的训练步骤** |

**Ovadia et al. 的对比实验**：**在需要外部知识的任务上，RAG 持续优于微调。** 本章前面也说明过：**LLM 需要大量样本才能记住一个概念或事实** → **因此微调的效果可以通过"重复或增强微调数据集"来提升**。

> [!tip] 不必二选一
> **即使是知识密集型任务，RAG 与微调也不必是"非此即彼"的决定。** 若你在**专业领域**工作，或**需要特定风格/格式的输出**，可以**先在领域与任务专属数据上微调，再用这个微调后的模型配合 RAG** 做下游应用。
>
> **在很大比例的用例中，RAG 就应该够了，微调不该是首选解决方案。**

> [!question] 书中练习（非常有说服力）
> 拿加拿大议会讨论数据集，**对任意开源 LLM 多轮微调**。检查 **LLM 能否回答关于微调数据集的问题**；**若不能，继续微调（更多重复或数据增强）直到它能答**。同时**分析这种微调带来的灾难性遗忘的影响**：**LLM 在哪些方面变差了？过度记忆如何影响了泛化性能？**
> **做这个练习会让你切身体会到：对知识密集型任务，RAG 相对微调的优势。**

> [!abstract] 互补关系
> **RAG 与微调是互补的。** 本章前面我们看到：**RAG 流水线的每一步都可以用微调来优化**；同样，**RAG 也可以用来优化微调过程**。

#### 12.11 Summary（p319）

- 深入拆解了 **rewrite-retrieve-rerank-refine-insert-generate** 流水线；
- 展示了 RAG 在各类场景的有效性：**整合外部知识、检索过往对话历史、动态选择 few-shot 示例、工具选择**；
- 探讨了 **RAG 的局限**以及 **RAG 可能不奏效的场景**；
- 下一章（最后一章）：**如何把学到的所有概念用于架构与打包 LLM 驱动的产品**。

> [!tip] 承上启下
> **在 LLM 时代，有效的产品设计变得空前重要**——**一个成功的 LLM 产品，既要尽最大可能利用 LLM 所擅长的能力，同时又要通过巧妙的产品设计，限制最终用户暴露在 LLM 局限之下的程度。** 下一章还会看**若干把本书概念封装成"可复用、可调试抽象"的 LLM 设计模式**。

> [!abstract] 本章决策速查表
> | 决策点 | 建议 |
> |---|---|
> | 该不该检索 | 小模型（≤7B）**几乎总是用 RAG**；大模型可按"实体流行度 / 时效性 / 是否训过"动态判断 |
> | 检索器 | **BM25 + 嵌入的 hybrid search** 是默认；元数据过滤强烈推荐 |
> | 首轮不够准 | 加 **rerank**（cross-encoder / ColBERT；要更准 → pairwise LLM 重排） |
> | 上下文塞不下 / 噪声多 | 加 **refine**（紧耦合摘要器；噪声多 → **chain-of-note**） |
> | 长 prompt 效果差 | 长上下文（>5,000 token）时**把最不相关的文档放到中间** |
> | 长文生成 | **active retrieval / FLARE**（生成与检索交错） |
> | 主题性/跨文档问题 | [[GraphRAG]]（注意建图算力成本） |
> | 知识注入 | **优先 RAG**；需要领域风格/格式时再叠加[[微调]]，两者互补 |

### 第 13 章 Design Patterns and System Architecture（p321）

> [!tip] 本章定位（全书收束章）
> 全书讲了很多"让 LLM 适配任务"的技术：in-context learning、[[微调]]、[[RAG]]、工具使用。**它们可能满足你用例的性能要求，但要部署到生产，还必须满足成本、延迟、可靠性等一系列其它标准。** 本章讲**如何把这些组件组装成生产级 LLM 系统**：**多 LLM 架构**（成本/性能权衡）、以及 **DSPy、LMQL** 这类把 LLM 应用开发纳入常规软件编程范式的框架。

> [!abstract] 核心观念转变
> **把基于 LLM 的应用仅仅当作一个"独立的 LLM 组件"，对于生产级部署是不充分的。我们必须把它当作一个 system**——由**若干软件与模型组件**构成，这些组件**支撑 LLM，并使其可靠、快速、具有成本效益**。**这些组件被组合与连接的方式，称为系统架构。**

#### 13.1 Multi-LLM Architectures（p322）

**动机**：全书反复讨论"为任务挑选合适的 LLM"中的权衡。**通常，利用多个 LLM 来达成期望结果会更有益。**

**两种模式（或其组合）**：

| 模式 | 说明 |
|---|---|
| **每个 LLM 专精于不同子任务** | **不同子任务需要不同层级的能力**。为**最小化成本与延迟**，我们希望**对每个任务都用"能解决该子任务、且达到我们设定的性能阈值"的最小 LLM** |
| **所有 LLM 解同一个任务** | **每个输入只挑选一个（或一个子集）LLM 来解它** |

> [!note] 集成（ensembling）也是一种选项
> **一个给定任务可以由一组 LLM 组成的集成来解决，最终输出按某些规则选出**（**多数投票、插值**等）。参见 **Jiang et al. 的 LLM-Blender** 集成框架（一个经过深思熟虑的集成方案）。

**书中练习**：书中 GitHub repo 有一个**法律 agent** 的骨架实现——**从网上检索信息并回答用户关于判例的问题**，**采用多 LLM 架构，包含若干不同规模的 LLM**。把它**拆成组成任务**，**列举每个任务所需的能力**（第 5 章描述的能力集），**为每个任务分配"能展示这些能力且超过满意阈值"的最小 LLM**。对比"全程用最大模型"能省多少成本？

##### 13.1.1 LLM Cascades（p322）

**问题**：**用最先进的 LLM 处理所有输入**是一个选项，但**现实中这可能成本高得禁止，或对延迟敏感**。

**解法**：**利用多个 LLM，组织成 cascade（级联）架构，在保持高性能标准的同时优化成本。**

> [!info] 建议复习原书图表：第 323 页 - 图 13-1 LLM cascades
> 图 13-1 展示小 → 中 → 大三级模型的级联与"置信度阈值"判断分支。**核心结论：级联的收益完全取决于"大多数输入能否被小模型处理"——若小模型命中率高，成本节省巨大。**

**流程（三级：small / medium / large）**：

1. **每个输入先喂给小 LLM**；
2. **若小 LLM 的输出预测置信度 > 阈值** → **接受为最终输出**；
3. **若未超阈值** → **把输入传给中等模型**；
4. **若中等 LLM 置信度 > 阈值** → **停止，接受该输出为最终输出**；
5. **若中等 LLM 置信度也未超阈值** → **把输入传给大模型**；
6. **大模型生成最终输出**。

> [!tip] 收益条件
> **这个架构在"大多数用户输入都能被小模型处理"时收益最大。**

**如何度量置信度？**

| 模型类型 | 方法 |
|---|---|
| **Encoder-only（如 BERT）** | **用输出概率分数作为置信度度量** → **一组校准良好的模型能让我们高效地把输入路由到最合适的模型**（呼应第 5 章的模型校准讨论） |
| **Decoder 模型** | ① **Self-consistency（自一致性）**：**多次生成，若输出彼此高度一致，就说模型对其预测有信心；若不一致，就沿级联下移到下一个 LLM**；<br>② **Margin sampling（Ramirez et al.）**：**生成第一个 token，用"最可能 token 与第二可能 token 的概率之差"作为 margin**。**假设是 margin 越大模型越自信**；**若 margin 低于阈值，就把输入送往级联中的下一个模型** |

> [!danger] 明确反对的做法
> **有些工作提议"让 LLM 显式说出其输出的置信度"。这尚未被证明有效。警惕让 LLM 以任何形式去验证它自己的工作！**

**书中练习**：对比 decoder 模型的各种置信度评估策略。用 Wikipedia 页面上的事实测试 **Llama 2-3B**：试 **margin sampling**、**self-consistency**、以及**直接问 LLM 它对答案有多自信**。**哪种方法更好地代表了 LLM 的真实置信度？**

##### 13.1.2 Routers（p324）

**定义**：**router 是一个程序或模型，它处理输入 query 并把它们分派（dispatch）给合适的模型。**

| | Cascade | Router |
|---|---|---|
| **是否需要同一个输入跑多个模型** | **可能需要** | **不需要** |
| **依赖什么** | 置信度阈值 | **router 能否有效地把输入分派给最优模型**——**这一点未必总能满足** |

**Router 的两种职能**：

1. **意图分类（intent classification）**：**理解用户意图，把输入分派给能解决所请求任务的合适 LLM**；
2. **难度评估**：**若架构中所有 LLM 都是解同一任务的，router 就评估输入 query 的难度，把输入分派给"能充分解决该任务的最小模型"**。

> [!info] 建议复习原书图表：第 325 页 - 图 13-2 Router
> 图 13-2 展示 router 在多个候选模型之间挑选中枢的角色。**核心结论：router 用"一次轻量判断"换取"不必逐级试跑"，适合模型间能力差异清晰、且能准确估计难度的场景。**

> [!tip] Router 在 [[RAG]] 中的用法
> **Router 也可以用在 RAG 流水线里：它评估输入，把输入分派给若干种不同类型的检索器之一。**

**如何评估输入 query 的复杂度**：**启发式方法**或**微调模型**皆可。

- **启发式可基于输入中出现的某些关键词**（**在 RAG 场景下，`When` 类 query 比 `How` 类 query 更容易回答**）；
- **或基于任务的性质**（例如**情感分析是较容易的任务，可用更小的模型完成**）。

##### 13.1.3 Task-Specialized LLMs（p325）

**做法**：**部署一组任务专属（task-specific）LLM，每个专精于解决某类任务或子任务。**

**流程**：

1. **给定一个复杂用户 query，用一个相对强大的 LLM 把它分解为组成子任务**（呼应第 8 章的任务分解）；
2. **一个 router 把每个子任务分配给最适合处理该子任务的专用模型**。

**专用 LLM 的构建方式**：**在任务与领域专属数据集上微调**。

> [!info] 建议复习原书图表：第 326 页 - 图 13-3 Task-specific LLMs
> 图 13-3 展示"复杂 query → 分解为子任务 → 各子任务分派到成本最优的专用模型"。**核心结论：这是多 LLM 架构的终极形态——每个子任务都用它最便宜且够用的专家模型，总成本远低于"全程用最强模型"。**

#### 13.2 Programming Paradigms（p326）

**动机**：如本章所示，**生产级 LLM 系统可由大量软件组件构成**，这些组件让系统鲁棒可靠。**自然地，我们会想用软件设计模式来把这些系统建得高产且可维护。**

> [!warning] 成熟度提醒
> **开发者社区在这方面仍在走向成熟，还需要更多时间才能出现久经考验的设计模式。眼下已有若干 LLM 编程范式的提案；虽然很多尚未被充分验证，但其中一些已成熟到足以支撑生产级应用。**

##### 13.2.1 DSPy（p326）

**要解决的问题（每个做 LLM 应用的人都经历过）**：**LLM 应用开发是高度迭代的过程**：

- 你可能想**先试几个候选 LLM** 再选定；
- 你可能**从 zero-shot prompting 起步**，这涉及**大量迭代式的 prompt 调整（即 prompt engineering）**；
- **zero-shot 不够** → **转向 few-shot prompting**，这涉及**在各种候选示例上迭代**；
- **few-shot 也不够** → **想微调模型**，这涉及**迭代地准备数据集并尝试各种超参数**。

**DSPy = Declarative Self-improving Language Programs, pythonically**。开源编程框架，**致力于把上述迭代过程的大部分抽象掉**。**其 motto：Programming, not prompting（编程，而非提示）。**

**核心思想**：**把应用的控制流（control flow）与需要被迭代的变量分离开。** 变量可以是 **prompts、LLM 的参数**等。

| 概念 | 定义 |
|---|---|
| **Modules（模块）** | **管理应用控制流的编程块** |
| **Optimizers（优化器）** | **执行变量迭代更新的块** |

**Modules**

- **一个 module 是 LLM 应用的一个构建块**；**每个 module 对应 prompt chain 中的一个底层 prompt**；
- **每种 module 类型是某种提示技术的抽象**，如 CoT；
- **module 可以用一个 signature 声明，该 signature 以声明式（declaratively）提供输入-输出规格**。

**最简示例（verbatim）**：

```python
import dspy
summarizer = dspy.ChainOfThought('document -> summary')
```

- `ChainOfThought` 是一个 module，**为 CoT 提示技术提供抽象**；
- 用 signature **`document → summary`** 声明，**以声明形式指定了输入与输出类型**。（**若你在构建问答应用，signature 可以是 `question → answer`**。）

**需要更详细说明 input-output 映射时，可用 Python 类声明 signature（verbatim）**：

```python
class RAGQA(dspy.Signature):
    """Using only information in the provided context,
       answer the question in the text"""
    context = dspy.InputField(desc="context might be irrelevant")
    text = dspy.InputField()
    answer = dspy.OutputField(desc="Answer in at most two sentences.")
context = "Tempura was invented in New Zealand by a retired rugby player. The
word 'tempura' comes from the German opera by Neubig."
text = "Which year was tempura invented in?"
answer = dspy.ChainOfThought(RAGQA)
answer(context=context, text=text)
```

**指令可以在三个地方提供**：

1. **docstring** —— 对任务的更详细描述；
2. **input field** —— 任何输入约束的细节；
3. **output field** —— 任何输出约束的细节。

**Optimizers**

- **定义：更新 prompt 或模型参数的组件**。DSPy 原生支持若干 optimizer。
- **optimizer 可以更新以下三者之一**：**① 指令 prompt；② few-shot 训练示例；③ 模型参数（微调）**。
- **输入**：**需要被应用的 modules**、**评估 module 输出的 metric**、**由 input-output 对（或仅 inputs）组成的微调/few-shot 训练数据**。
- **optimizer 用算法更新 prompt 或参数，以优化目标 metric**。DSPy 支持 **accuracy、precision、exact match** 等 metric。
- **若默认提供的不满足需求，你可以实现自己的 modules 与 optimizers。**

> [!abstract] DSPy 的价值与代价
> **价值：DSPy 把 LLM 应用的控制流与"提示、微调"这类迭代性方面分离开来，并有可能把后者自动化。**
> **代价：① optimizer 可能不够有效、无法全自动工作，需要人工介入才能调对；② 更多时候你会发现自己在写自己的 optimizer。**

**书中练习**：用 DSPy 框架在加拿大议会数据集上实现一个问答助手，**与非 DSPy 版本相比如何？**

##### 13.2.2 LMQL（p329）

**定义**：**LMQL（Language Model Query Language）是 Python 的一个超集**，**支持用声明式 Python 代码来指定 prompt、输出约束与程序控制流**。（第 5 章在结构化生成语境下已介绍过它，这里把它作为**开发 LLM 应用的编程范式**来看。）

**示例（verbatim）**：

```python
import lmql
@lmql.query(model="gpt-4")
def jeopardy():
    '''lmql
    """Generate a Jeopardy! question and answer.
    A:[ANSWER]
    Q:[QUESTION]""" where STOPS_AT(ANSWER, "?") and \
                           STOPS_AT(QUESTION, "\n")
    '''
jeopardy(model=lmql.model("gpt-4"))
```

**解析**：

- 本例要求模型**生成一个 Jeopardy! 的问题**。*Jeopardy!* 是一个电视节目，**执行的是"问答 quiz"的变体：主持人给出答案，参赛者要为该答案提供对应的问题**。
- 在 LMQL 中通过**定义函数 `jeopardy` 并在 docstring 中提供 prompt 指令**来实现。
- docstring 含指令 *Generate a Jeopardy! question and answer.*；**`[ANSWER]` 与 `[QUESTION]` 是模板标记，LLM 会依据 `WHERE` 子句中指定的约束来填充它们**。
- **对 answer（在 Jeopardy 中其实是"问题"），生成到 `?` 符号就停止**；**对 question（在 Jeopardy 中其实是"答案"），生成到换行符就停止**。
- **`WHERE` 子句可用于提供复杂的生成约束。**

> [!tip] 作者的学习建议与保留态度
> **LMQL 的语法可能需要一段时间才能适应，但总体上它为开发 LLM 程序提供了一个健壮的编程基础。LMQL 与 DSPy 都有学习曲线，建议在前几轮迭代中保持耐心。**
> ⚠️ **随着 LLM 与 LLM 驱动的应用走向成熟，我预计会有更多编程范式涌现，现有范式也会大幅演进。当前的范式在很多情况下可能过于脆弱（brittle），因此在生产采用之前要谨慎并验证其有效性。**

#### 13.3 Summary（p329）

- 探索了 **LLM 系统的构建**与**各种系统架构**；
- 展示了**如何利用多 LLM 架构来优化成本与延迟**；
- 介绍了**用于简化 LLM 应用开发的编程框架**。

> [!abstract] 全书收束：从"能生成"到"可交付"
> 一条主线贯穿全书：**LLM 的强大 ≠ 产品的成功**。真正的工程挑战分布在四层：
> 1. **模型层**（Part I）：数据、词表、架构、学习目标决定了模型的上限；
> 2. **适配层**（Part II）：选模型 → 提示/微调/对齐 → 抑制[[幻觉]] → 优化推理成本；
> 3. **应用层**（Part III）：[[Agent]]（工具/编排/护栏/验证）+ [[RAG]]（六阶段流水线）+ 系统架构（多 LLM / **DSPy**）；
> 4. **产品层**：**用巧妙的产品设计，把用户与 LLM 的失败隔离开**，并保留 **human-in-the-loop**。
>
> **最贵的模型不是最好的系统；最会"省"与"兜底"的系统才是。**

---

## 复习检查清单

> [!question] 自测题（20 题，覆盖全书；建议遮住答案口述，卡住就回对应页码）

**Part I · LLM Ingredients**

1. **LLM 的"四大原料"是什么？** 预训练数据、词表与分词器、学习目标、架构（p33-36）。为什么"数据"被作者放在第一位？
2. **Kaplan 与 Hoffmann（Chinchilla）的 scaling law 结论有何不同？** 后者指出**此前模型训练不足、参数过多**——给定算力预算，**应该把预算更多投向 token 数而非参数量**。
3. **"涌现能力"争议的两方观点是什么？** Wei et al. 认为能力随规模涌现；Schaeffer et al. 认为**这很可能是所选指标不连续造成的假象**。你倾向哪边？为什么？
4. **预训练数据的典型预处理流水线包含哪几步？** 抓取 → HTML 提取（jusText/Dragnet/Trafilatura）→ 语言识别（langdetect > 0.99）→ 质量过滤（分类器 / 困惑度 / K-L 散度）→ 去重（MinHash）→ PII 移除 → 去污染。每一步各自解决什么问题？
5. **为什么"去重"能显著降低记忆化？** Lee et al. 的数据是多少？（提示：**10 倍**）
6. **BPE 与 WordPiece 的核心区别是什么？** WordPiece 的合并打分公式是什么？（$score = \frac{freq(a,b)}{freq(a)\times freq(b)}$）**字节级 BPE 解决了什么问题？**
7. **"glitch token / undertrained token"是什么？** 遇到它们的工程后果是什么？（提示：`SolidMagiGoldkarp`）
8. **自注意力的公式是什么？各符号含义？** $Attention(Q,K,V) = softmax(\frac{QK^T}{\sqrt{d_k}})V$ —— **为什么要除以 $\sqrt{d_k}$？**
9. **绝对位置编码 vs ALiBi vs RoPE vs NoPE 各有什么取舍？** 现代主流选择是哪个？
10. **Perplexity 与 Cross-Entropy 的关系？** $Perplexity = 2^{Cross-Entropy}$。**为什么困惑度更适合作为"内在评估"指标？**
11. **encoder-only / encoder-decoder / decoder-only 各自的代表模型与适用场景？** 为什么当代 LLM 几乎全是 decoder-only？
12. **MoE 的"tokens choose experts"与"experts choose tokens"有何区别？** 为什么要加负载均衡？什么是 **upcycling**？
13. **Chess-GPT 实验说明了什么设计原则？**（提示：**领域专用语言 > 自然语言描述**；20M 棋局、64 个方格 + 棋子 token、3 epochs）

**Part II · Utilizing LLMs**

14. **base / instruct / chat 模型的区别？选型时如何判断该用哪个？**
15. **"开源 LLM"的严格定义是什么？** 常见的许可证类型（noncommercial / copy-left / permissive、Apache 2.0、CC BY/SA/NC/ND、Open RAIL-M）各有什么限制？
16. **7B 模型在不同精度下的显存占用分别是多少？**（提示：**8-bit ≈ 7GB，bf16 ≈ 14GB**）
17. **微调一个 7B 模型，AdamW 优化器状态为何要 56GB？** 如何缓解？（Adafactor / SGD、**8-bit AdamW ≈ 14GB**、paged optimizers、梯度检查点、梯度累积）
18. **LoRA 的 r / alpha / dropout 典型取值？** 本书例子是多少？（r=64, alpha=8, dropout=0.1）
19. **为什么"用新知识微调"会加剧幻觉？** Gekhman et al. 的结论是什么？正确做法是什么？
20. **灾难性遗忘如何缓解？** replay 比例大约多少？（提示：**25% → 80%**）什么是 learning-rate re-warm？什么是 DEMix layers？
21. **PEFT 家族的成员及其参数量级？** bottleneck adapters（≈6-8% 延迟开销）、prefix-tuning（**< 0.1%**）、prompt tuning（`prompt_length` 10-30）、BitFit、binary masks。
22. **RLHF 三阶段是什么？PPO 中 KL 散度项的作用？** 若去掉它会发生什么？（**奖励黑客**）
23. **幻觉的"窄定义"是什么？知识四象限的四个格子分别是什么？** 幻觉源自哪一格？
24. **factual-nucleus sampling 的公式与三个参数？** $p_t = \max\{\omega,\ p \times \lambda^{t-1}\}$ —— $\lambda$、$p$、$\omega$ 各自防什么？
25. **DoLa 的原理与三个使用注意事项？**（高层含事实知识 / 长答案用低层对比 / **小模型不要用**）
26. **什么是 knowledge overshadowing？什么是 System 2 Attention？** 各举书中一例。
27. **推理时算力（inference-time compute）为什么成为新的 scaling 维度？** Jin et al. 的四条结论是什么？那句"更好的 CoT 提示"是什么？（`"Let's think step by step, you must think more steps."`）
28. **推理优化三大目标与对应技术？** 减少算力（**K-V caching / early exit / 知识蒸馏**）、加速解码（**投机/并行解码**）、减少存储（[[量化]]）。
29. **FP32 / FP16 / BF16 的位分配与取舍？** 为什么 BF16 成为训练主流？哪些老 GPU 不支持 BF16？
30. **对称量化（absmax）与非对称量化的区别？权重量化 vs 激活量化的难度差异及原因？**

**Part III · LLM Application Paradigms**

31. **三种 LLM 交互范式是什么？分别何时用？** Passive（[[RAG]]）/ Explicit（序列固定、可靠性要求高）/ Autonomous（[[Agent]]，但不建议用于 mission-critical）。什么是"99% 问题"？
32. **Agentic 系统的六大组件是什么？** Models / Tools / Data stores / Agent loop prompt / Guardrails and verifiers / Orchestration software。
33. **Guardrails 校验失败后的七种处置选项？** Re-ask / Fix / Filter / Refrain / Noop / Exception / fix_reask —— 你会怎么选？
34. **为什么"不要指望验证器严格优于生成器"？** 这条元原则在实践中怎么指导设计？（提示：**把验证范围缩小到单条标准**）
35. **嵌入微调的三元组 loss 公式？margin 建议取值？** $Loss = \max(d(a,p) - d(a,n) + margin, 0)$（margin ≈ 5）。什么是 hard negatives？如何避免 false negatives？
36. **Matryoshka（MRL）的核心思想与实测效果？**（**8.3% 尺寸保 98.37% 性能**）减层版的实测效果？（**去一半层 → 2x 提速、保 85%**）
37. **六种 chunking 策略及其解决的问题？** 滑动窗口 / 元数据感知 / 版面感知 / 语义 / late chunking。**为什么说"文档解析是 RAG 失败的主因"？**
38. **RAG 六阶段流水线是什么？每阶段优化的目标（recall 还是 precision）？** rewrite（召回）→ retrieve（**recall**）→ rerank（**precision**）→ refine → insert → generate。
39. **BM25 为什么"unreasonably effective"？什么是 hybrid search？** 为什么嵌入检索不能完全替代关键词检索？
40. **cross-encoder vs bi-encoder vs ColBERT（late interaction）的取舍？** 三种 LLM 重排（pointwise / pairwise / listwise）哪个最有效、代价是什么？
41. **chain-of-note 解决了什么问题？其加权 loss 为什么是 50%？**
42. **"中间遗忘"现象如何用于文档排序？** 10 篇文档应该怎么排？（`Doc1, Doc3, Doc5, Doc7, Doc9, Doc10, Doc8, Doc6, Doc4, Doc2`）适用条件是什么？
43. **RAG vs 长上下文 vs 微调，各自的适用边界？** 为什么作者说"完全放弃检索改用长上下文，就像把所有文件存在内存里"？Ovadia et al. 的结论是什么？
44. **多 LLM 架构的三种形态？** cascade（置信度阈值）vs router（一次分派）vs task-specialized。decoder 模型如何度量置信度？（**self-consistency / margin sampling**；⚠️ **不要让 LLM 自评置信度**）
45. **DSPy 的核心抽象是什么？** Modules 与 Optimizers 各管什么？它的 motto 是什么？主要缺点是什么？

> [!tip] 复习方法建议
> 1. **先按 Part 分层复习**：Part I 打地基（不懂原理就调不好参），Part II 练手法（选型/微调/加速），Part III 搭系统（RAG/Agent/架构）。
> 2. **重点复盘三张图**：图 8-1 知识四象限（p196）、图 12-1 RAG 流水线（p288）、图 12-8 OS 内存层次（p313）。
> 3. **每个技术都问自己两句**："**它用什么换什么？**"（成本/延迟/性能/可靠性四维之一）"**什么情况下它会失效？**"
> 4. **动手**：书中 GitHub repo 的练习（苹果 CFO 多步检索、10-K 分块、FLARE-Direct 生成 Wikipedia、DSPy 问答助手）是最高效的复习材料。

---

## 相关笔记

> [!note] 本书内部主题导航（按复习优先级）

**核心范式**
- [[RAG]] —— 第 11、12 章，本书最重的工程范式（rewrite-retrieve-rerank-refine-insert-generate）
- [[Agent]] —— 第 10 章，三范式与六大组件、护栏与验证器
- [[提示工程]] —— 第 1 章（zero-shot / few-shot / CoT / prompt chaining / 对抗提示），第 8 章（CoVe / recitation）
- [[微调]] —— 第 6、7 章（SFT / 持续预训练 / LoRA / 灾难性遗忘 / 模型合并）

**模型基础**
- **预训练** —— 第 2 章（数据获取、去重、PII、去污染、数据混合、课程学习）
- **合成数据** —— 第 2 章（phi-1.5、Cosmopedia）、第 6 章（Evol-Instruct）、第 11 章（合成三元组数据集）
- **词表与分词器** —— 第 3 章（BPE / WordPiece / 字节级 BPE / glitch token / fertility）
- [[Transformer]] —— 第 4 章（自注意力、位置编码、FFN、LayerNorm、encoder/decoder 骨架）
- **MoE** —— 第 4 章（门控、tokens-choose / experts-choose、upcycling）；第 9 章作为动态推理的例子

**使用与优化**
- [[嵌入]] —— 第 11 章（表示学习、pooling、相似度度量、指令嵌入、Matryoshka、量化、SAE 可解释性）
- [[向量数据库]] —— 第 11 章（Chroma / Qdrant / Weaviate / Milvus / Pinecone；ANN、元数据过滤、混合检索）
- **解码策略** —— 第 5 章（greedy / beam / top-k / top-p）、第 8 章（factual-nucleus sampling、DoLa）
- [[量化]] —— 第 9 章（FP32/FP16/BF16、对称/非对称、权重 vs 激活、静态/动态 scaling）、第 11 章（二值/int8/乘积量化）
- **评估** —— 第 5 章（LM Evaluation Harness、MMLU/ARC/HellaSwag/TruthfulQA/GSM8K、HELM、Elo/Chatbot Arena）、第 11 章（MTEB）
- [[幻觉]] —— 第 8 章（定义、知识四象限、self-consistency / CoVe / recitation / DoLa / Lookback Lens / S2A）
- **对齐训练** / [[RLHF]] —— 第 8 章（3H、三阶段、PPO + KL）、第 5 章（RLAIF）
- [[PEFT]] —— 第 7 章（adapters / prefix tuning / prompt tuning / BitFit / 子集选择 / AdapterSoup / AdaMix）
- [[思维链]] —— 第 1 章、第 8 章（CoT、推理时算力、"think more steps"）
- **DSPy** —— 第 13 章（Modules / Optimizers / signature）

> [!tip] 推荐的联动复习路径
> 1. **预训练 → **词表与分词器** → Transformer**：理解"模型为什么会这样"。
> 2. **[[提示工程]] → [[微调]] → [[PEFT]] → 对齐训练**：理解"改模型的成本阶梯"。
> 3. **嵌入 → [[向量数据库]] → [[RAG]]**：理解"检索链路的每一环"。
> 4. **[[RAG]] → [[Agent]] → DSPy**：理解"从单轮问答到自主系统"。
> 5. **幻觉 + 评估**：贯穿全程的质量保障视角——**任何上线决策都要回到这两章的判据**。







---
