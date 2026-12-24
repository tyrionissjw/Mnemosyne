---
title: Build a Large Language Model (From Scratch)
source: "Build a Large Language Model (From Scratch) (Sebastian Raschka) (Z-Library).pdf"
author: "Sebastian Raschka"
tags:
  - AI
  - LLM
  - 从零实现
  - PyTorch
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 337
status: 精读完成
rating: 核心必复习
source_chars: 707432
---

# Build a Large Language Model (From Scratch)

> [!abstract] 全书主线（一张图串起来）
> 这本书只有一句话的目标：**手写一个 GPT，从分词到预训练再到微调，全部自己撸一遍**。
> 全书三阶段（图 1.9，p14）：
> - **Stage 1（第 2-4 章）** —— 数据准备与采样（①）→ **自注意力**机制（②）→ LLM 架构（③）
> - **Stage 2（第 5 章）** —— 训练循环（④）+ 模型评估（⑤）+ 预训练，得到 **foundation model（基座模型）**；再加载 OpenAI 开源权重（⑦）
> - **Stage 3（第 6-7 章）** —— 加载预训练权重（⑦）→ 微调（⑧⑨）：第 6 章做 **垃圾短信分类器**，第 7 章做 **个人助手 / 指令跟随模型**
>
> 技术底座：**PyTorch**（附录 A 是速成教程）。代码仓库 `https://github.com/rasbt/LLMs-from-scratch`。
> 训练语料：Edith Wharton 的短篇小说 *The Verdict*（**20,479 字符**，公共领域），附录/第 5 章用它跑通全流程。
>
> ```mermaid
> flowchart LR
>   A[原始文本] --> B[分词 tokenize]
>   B --> C[token ID]
>   C --> D[token embedding + 位置 embedding]
>   D --> E[多头因果自注意力]
>   E --> F[Transformer Block x N]
>   F --> G[层归一化 + 输出头]
>   G --> H[logits → 下一个词]
> ```

> [!tip] 怎么复习这本书
> 1. **代码优先**：每章的可运行片段才是考点，概念只在解释"为什么这么写"时出现。
> 2. **维度必须背下来**：`[batch, num_tokens, emb_dim]`、`[b, num_heads, num_tokens, head_dim]`。本书几乎所有 bug 都出在维度上。
> 3. **第 3 章是全书心脏**：自注意力 → 因果注意力 → **多头注意力**，第 4-7 章都在调用它。
> 4. **附录 E（[[LoRA]]）别跳过**：它是"微调"这一章的现代答案。

---

## 目录概览

| 章 / 附录 | 主题 | 起始页 | 核心产出 |
|---|---|---|---|
| 第 1 章 | Understanding large language models | p1 | 概念地图、三阶段路线图 |
| 第 2 章 | Working with text data | p17 | 分词、BPE、滑动窗口采样、[[嵌入]] |
| 第 3 章 | Coding attention mechanisms | p50 | **自注意力** / 因果注意力 / **多头注意力** |
| 第 4 章 | Implementing a GPT model from scratch | p92 | `GPTModel`、**层归一化**、GELU、shortcut |
| 第 5 章 | Pretraining on unlabeled data | p128 | 训练循环、loss 评估、解码策略、加载 OpenAI 权重 |
| 第 6 章 | Fine-tuning for classification | p169 | 分类头、垃圾短信分类器 |
| 第 7 章 | Fine-tuning to follow instructions | p204 | **指令微调**、Alpaca 提示模板、评估 |
| 附录 A | Introduction to PyTorch | p251 | `torch` 基础 |
| 附录 B | References and further reading | p289 | 每章参考文献 |
| 附录 C | Exercise solutions | p300 | 习题答案 |
| 附录 D | Adding bells and whistles to the training loop | p313 | warmup、余弦衰减、梯度裁剪 |
| 附录 E | Parameter-efficient fine-tuning with LoRA | p322 | [[LoRA]] |

---

## 第一部分 概念与数据（第 1-2 章）

### 第 1 章 Understanding large language models（p1）

> [!abstract] 本章主线
> 回答三个问题：**LLM 是什么**（1.1-1.2）→ **怎么造出来**（1.3-1.6）→ **本书要怎么造**（1.7）。
> 一句话记忆：**LLM = 用 [[Transformer]] 解码器 + 海量无标注文本 + 下一词预测（自监督）预训练出来的深度神经网络**。

> [!tip] 本章定位
> 概念章，无代码。但 **1.4（encoder/decoder 区别）、1.6（为什么 GPT 只要 decoder）、1.7（三阶段）** 会在后面反复被引用，建议默写图 1.5 与图 1.9。

#### 1.1 What is an LLM？（p2）

| 概念 | 定义 |
|---|---|
| **LLM** | 一种**深度神经网络**，被训练来**理解、生成、回应**类人文本 |
| "大"的两层含义 | ① **参数量大**（数百亿到数千亿的**可调整权重**）② **训练数据集巨大**（有时覆盖互联网公开文本的很大一部分） |
| **训练任务** | **下一词预测（next-word prediction）** —— 利用语言固有的**顺序性**来学习上下文、结构、关系 |
| 为什么这么简单的任务能work | 书中原话：*"it is a very simple task, and so it is surprising to many researchers that it can produce such capable models"* —— **这是全书最反直觉的出发点** |

> [!note] 关键结论
> "理解"这个词要打引号：模型只是**看起来连贯且上下文相关**，**不具备人类式的意识或理解力**（p2 明确澄清）。

#### 1.2 Applications of LLMs（p4）

- LLM 的应用面：机器翻译、新颖文本生成（图 1.2，p5 是 ChatGPT 写诗的截图）、情感分析、文本摘要、内容创作（小说/文章/**代码**）。
- 驱动**高级聊天机器人与虚拟助手**（ChatGPT、Google Gemini 原 Bard），并可**增强传统搜索引擎**（Google Search、Microsoft Bing）。
- **专业领域的知识检索**：医学、法律 —— 筛文档、总结长段落、回答技术问题。
- 一句话总结：**几乎任何"解析文本 + 生成文本"的任务都能自动化**。

> [!note] 本书与"用 LLM"书的区别
> 本书**不从应用切入**，而是**从零把能生成文本的 LLM 写出来**，再逐步加上"回答问题 / 摘要 / 翻译"的能力 —— 也就是"通过造一个来理解 ChatGPT"。

#### 1.3 Stages of building and using LLMs（p5）

**为什么要自己造？**（四条理由）

1. **理解机制与局限** —— 最好的练习方式。
2. **可预训练/微调开源架构**到自己的**领域数据集**。
3. **性能**：定制 LLM 在特定任务/领域**可以超过通用 LLM**。实例：**BloombergGPT**（金融专用）、医疗问答专用 LLM（详见附录 B）。
4. **数据隐私 + 端侧部署 + 自主可控**：敏感数据不传给第三方；小模型可部署到**笔记本 / 手机**（Apple 在探索方向）；降低**延迟**与**服务器成本**。

> [!note] 阶段定义（图 1.3，p6，必背）
> - **预训练（pretraining）**：在**大规模、多样化**数据集上训练 → 得到 **base / foundation model**。"pre"指这是**初始阶段**。数据叫 **raw text**（原始文本，无标注；可能做过过滤，如去除格式字符或未知语言文档）。
> - **微调（fine-tuning）**：在**更窄、更贴近具体任务/领域**的数据集上继续训练。

> [!warning] 易错点：预训练不需要标签
> 传统 ML / 常规监督式深度网络**需要标注**；但 LLM 的**预训练阶段用自监督学习（self-supervised learning）**——**模型从输入数据自己生成标签**（下一个词就是标签）。
> 微调阶段才需要标注。

**两类微调（p7，第 6/7 章各自对应一种）**

| 类型 | 标注数据集形态 | 例子 | 对应章节 |
|---|---|---|---|
| **指令微调**（instruction fine-tuning） | **指令-答案对** | "把这段翻译成德语" + 正确译文 | 第 7 章 |
| **分类微调**（classification fine-tuning） | **文本 + 类别标签** | 邮件 + "spam"/"not spam" | 第 6 章 |

- 预训练产物的能力边界：**文本补全**（text completion）+ **有限的 few-shot 能力**。例：GPT-3 是 ChatGPT 初版模型的**前身**。

#### 1.4 Introducing the transformer architecture（p7）

- 出处：2017 年论文 *Attention Is All You Need*（`https://arxiv.org/abs/1706.03762`），原本为**机器翻译**（英→德/法）设计。
- **两个子模块**（图 1.4，p8）：
  - **Encoder**：处理输入文本，编码成**一系列数值表示/向量**，捕获上下文信息。
  - **Decoder**：拿这些编码向量**生成输出文本**。
- 两者内部都由**很多层**组成，层间由 **self-attention mechanism** 连接。

> [!note] **自注意力**的作用（一句话）
> 让模型**为序列中不同词/词元相互之间权衡重要性**（weigh the importance），从而捕获**长程依赖与上下文关系**，生成连贯输出。第 3 章逐步实现。

**BERT vs GPT（图 1.5，p9，必背对比）**

| | BERT | GPT |
|---|---|---|
| 底座 | 原始 Transformer 的 **encoder 子模块** | 原始 Transformer 的 **decoder 部分** |
| 训练目标 | **掩码词预测**（masked word prediction） | **下一词预测 / 文本补全** |
| 擅长 | **文本分类**（情感预测、文档归类） | **生成**（翻译、摘要、小说、代码） |
| 实例 | X（原 Twitter）用 BERT **检测有毒内容** | GPT-3、ChatGPT |
| 输入形态 | 训练时**随机掩码**的词 | **不完整的文本**，续写 |

> [!info] 建议复习原书图表：第 9 页 - 图 1.5
> 一句话：左半（encoder）是 BERT 式的"填空"，右半（decoder）是 GPT 式的"续写"。
> 核心结论：**同一个 Transformer 的两个半边，因为训练目标不同，演化成了两类完全不同的模型**——这也是本书"只做 decoder"的理论依据。

> [!warning] 术语辨析：Transformer ≠ LLM
> - **不是所有 Transformer 都是 LLM**（Transformer 也可用于计算机视觉）。
> - **不是所有 LLM 都是 Transformer**（存在基于**循环 / 卷积**架构的 LLM，动机是**提升计算效率**）。
> - 本书约定：**"LLM" = 类 GPT 的、基于 Transformer 的 LLM**。

#### 1.5 Utilizing large datasets（p10）

**GPT-3 预训练数据集（表 1.1，p11，必背）**

| 数据集 | 描述 | token 数 | 训练数据占比 |
|---|---|---|---|
| CommonCrawl (filtered) | 网页抓取 | **4100 亿** | **60%** |
| WebText2 | 网页抓取 | **190 亿** | 22% |
| Books1 | 互联网图书语料 | **120 亿** | 8% |
| Books2 | 互联网图书语料 | **550 亿** | 8% |
| Wikipedia | 高质量文本 | **30 亿** | 3% |

> [!warning] 原文矛盾/未解释处（必须标注）
> - 表中 "Number of tokens" 列合计为 **4990 亿**，但正文明确说 **模型只在 3000 亿 token 上训练**。
> - **GPT-3 论文作者没有说明为什么不用全部 4990 亿 token** —— 书中原话：*"The authors of the GPT-3 paper did not specify why the model was not trained on all 499 billion tokens."* 是**未解之谜，不要替它圆**。
> - "Proportion" 列之和为 100%，是**经过四舍五入调整**的采样比例。

- **规模参照**：CommonCrawl 单独就要 **约 570 GB** 存储；LLaMA 额外加了 **Arxiv 论文（92 GB）** 与 **StackExchange 问答（78 GB）**。
- **成本**：GPT-3 预训练按云计算额度估算 **约 460 万美元**。
- **可替代的公开数据集**：**Dolma**（Soldaini et al. 2024，3 万亿 token，`https://arxiv.org/abs/2402.00159`）。注意可能含**受版权保护的作品**。
- **token 定义**：模型读取的**文本单位**；一个数据集的 token 数**大致等于**文本中的单词数 + 标点字符数（第 2 章讲分词）。

> [!note] 好消息
> 许多**开源预训练 LLM** 可直接当通用工具用；且**可以用相对小的数据集微调**，降低算力需求。本书会**实现预训练代码**但只在**小数据集**上跑（消费级硬件可跑），然后教你怎么**把开源权重加载进自己实现的架构**，从而**跳过昂贵的预训练**。

#### 1.6 A closer look at the GPT architecture（p12）

| 事实 | 数值 / 说明 |
|---|---|
| 出处 | *Improving Language Understanding by Generative Pre-Training*（Radford et al., OpenAI） |
| GPT-3 与 GPT 的关系 | **放大版**：更多参数 + 更大数据集 |
| ChatGPT 初版模型 | 用 **InstructGPT** 论文的方法（`https://arxiv.org/abs/2203.02155`）在**大规模指令数据集**上微调 GPT-3 得到 |
| 架构本质 | **只有 decoder，没有 encoder**（图 1.8，p13） |
| 规模对比 | 原始 Transformer **重复 6 次** encoder/decoder 块；**GPT-3 有 96 层 Transformer、1750 亿参数** |
| 自回归 | decoder 式模型**一次一词**生成，把**先前输出作为未来预测的输入** → **自回归模型（autoregressive）** |

> [!note] 自监督 = 自我打标（self-labeling）
> 下一词预测不需要人工收集标签：**用数据自身的结构**——句子/文档里的**下一个词**就是模型要预测的标签。因此可以"**on the fly**"造标签，**海量无标注文本**得以利用。

> [!warning] 反直觉考点：**涌现行为（emergent behavior）**
> GPT **只**在下一词预测上训练，却能做翻译任务 —— 这不是被显式教出来的，而是**接触海量多语言数据后自然涌现**的能力。
> 其他涌现能力：**分类、翻译、摘要**。记忆锚点：*"We can perform diverse tasks without using diverse models for each."*

- **为什么还学 GPT**（2020 年的架构）：Meta 的 **Llama** 等新架构**仍基于同样的底层概念**，只做了** minor modifications**。所以学 GPT **依然完全 relevant**。

#### 1.7 Building a large language model（p14）

**三阶段九步骤（图 1.9，p14，全书骨架，必须默写）**

| 步骤 | 名称 | 阶段 | 做什么 |
|---|---|---|---|
| ① | Data preparation & sampling | Stage 1 | 实现**数据采样** |
| ② | Attention mechanism | Stage 1 | 理解并实现**基本注意力机制** |
| ③ | LLM architecture | Stage 1 | 组装 LLM 架构 |
| ④ | Pretraining | Stage 2 | 在**无标注数据**上预训练 → foundation model |
| ⑤ | Training loop | Stage 2 | 训练循环 |
| ⑥ | Model evaluation | Stage 2 | 模型评估 |
| ⑦ | Load pretrained weights | Stage 2→3 | 加载开源预训练权重（省掉预训练） |
| ⑧ | Fine-tuning（分类） | Stage 3 | 微调成**分类模型** |
| ⑨ | Fine-tuning（指令） | Stage 3 | 微调成**个人助手 / 聊天模型** |

> [!tip] 复习建议
> 把图 1.9 的三条分支画出来：**foundation model** 是分叉点，往下走"class labels 数据集"→ 分类器，走"instruction 数据集"→ 个人助手。**第 6 章和第 7 章就是这两条分支**。

#### Summary（p15-16）

- LLM 把 NLP 从**显式规则系统 + 简单统计方法**，推进到**深度学习驱动**。
- 两步训练：**预训练（下一词当标签，无标注大语料）→ 微调（小的有标注目标数据集，学指令或分类）**。
- 核心架构是 [[Transformer]]，关键思想是[[注意力机制]]：生成输出时**一次一词**，但**对整个输入序列有选择性访问**。
- 原始 Transformer = **encoder（解析）+ decoder（生成）**；**GPT-3/ChatGPT 只实现 decoder**，架构更简单。
- **数十亿词级的大数据集**是预训练的必需品。
- GPT 虽只做下一词预测，却**涌现出分类 / 翻译 / 摘要**能力。
- 预训练后的 foundation model 可**高效微调**到各种下游任务；**定制数据集微调的 LLM 可在特定任务上超过通用 LLM**。

---

### 第 2 章 Working with text data（p17）

> [!abstract] 本章主线
> 把**原始文本**变成**能喂进 LLM 的张量**。五步流水线：
> **分词 → token ID → 加入特殊词元 → BPE（进阶分词）→ 滑动窗口采样 → token embedding + 位置 embedding**。
> 本章对应图 2.1（p18）中 Stage 1 的**第 ① 步「Data preparation & sampling」**。

> [!tip] 本章定位
> 全书**最"工程"的一章**：所有后续章节都依赖这里的 `GPTDatasetV1` + `create_dataloader_v1`。
> 必背的手写数字：**20,479 字符 / 4,690 token / 词表 1,130 → 1,132 / `max_length=4` / `stride=4` / `emb_dim=256` / `context_length=1024`**。

#### 2.1 Understanding word embeddings（p18）

- **为什么不能直接喂文本**：文本是**类别型（categorical）**数据，与神经网络训练所需的**数学运算不兼容** → 必须表示成**连续值向量**。
- **embedding（嵌入）**：把数据转成向量格式的概念。可用**特定神经网络层**或**另一个预训练神经网络模型**实现。
- **不同数据格式需要不同的嵌入模型**（图 2.2，p19）：视频 / 音频 / 文本各有其 embedding model；**文本嵌入模型不能拿去嵌音频**。

> [!note] 本书用哪种嵌入
> **不用 Word2Vec 那种预训练好的静态嵌入**。LLM **自己产生嵌入**，它是**输入层的一部分，并在训练中更新**。
> 好处：**嵌入针对当前任务与数据被优化**（而 Word2Vec 是通用的、静态的）。
> 另：LLM 还能产生**上下文化的输出嵌入**（第 3 章讲）。

| 嵌入粒度 | 说明 | 本书是否用 |
|---|---|---|
| 词嵌入（word embedding） | 最常见 | ✅ 重点 |
| 句子 / 段落嵌入 | **RAG（检索增强生成）** 的常用选择 | ❌ 超出本书范围 |
| 整篇文档嵌入 | — | ❌ |

> [!info] 建议复习原书图表：第 20 页 - 图 2.3
> 一句话：二维词嵌入散点图中，**鸟类（eagle/duck/goose）聚成一团，国家与城市（Germany/Berlin/England/London）聚成一团**。
> 核心结论：**相似概念的词在嵌入空间中距离更近**；但**真实 LLM 的维度远高于 2 维**，可视化只是降维后的示意。

**真实模型的嵌入维度（必背数字）**

| 模型 | 参数量 | 嵌入维度（= 隐藏状态维度） |
|---|---|---|
| 最小 GPT-2 | **117M / 125M** | **768** |
| 最大 GPT-3 | **175B** | **12,288** |

> [!warning] 易错点
> 高维嵌入**无法可视化**——人的感知与图形表示天然**只到三维**。**维度是性能与效率的权衡**：维度越高越能捕捉细微关系，但计算代价越大。

#### 2.2 Tokenizing text（p21）

**语料**：Edith Wharton 短篇小说 *The Verdict*（公共领域，Wikisource：
`https://en.wikisource.org/wiki/The_Verdict`），存为 `the-verdict.txt`，**20,479 字符**。

```python
# Listing 2.1 读入短篇小说
import urllib.request
url = ("https://raw.githubusercontent.com/rasbt/"
       "LLMs-from-scratch/main/ch02/01_main-chapter-code/"
       "the-verdict.txt")
file_path = "the-verdict.txt"
urllib.request.urlretrieve(url, file_path)

with open("the-verdict.txt", "r", encoding="utf-8") as f:
    raw_text = f.read()
print("Total number of character:", len(raw_text))   # 20479
print(raw_text[:99])
# I HAD always thought Jack Gisburn rather a cheap genius--though a good fellow enough--so it was no
```

**手写分词器进化四步（用 `re.split`）**

| 步骤 | 正则 | 输出特点 |
|---|---|---|
| ① 只按空白切 | `r'(\s)'` | `['Hello,', ' ', 'world.', ...]` —— **标点还粘在词上** |
| ② 加逗号句号 | `r'([,.]|\s)'` | 词与标点分开，但**留下空串 `''` 和空白** |
| ③ 去空白 | `[item for item in result if item.strip()]` | `['Hello', ',', 'world', '.', 'This', ',', 'is', 'a', 'test', '.']` |
| ④ 支持更多标点 | `r'([,.:;?_!"()\']\|--\|\s)'` | 能处理 `?`、`"`、`()`、`'` 和**双破折号 `--`** |

> [!warning] 易错点：不要全部转小写
> **保留大小写**是有用的：帮助 LLM **区分专有名词与普通名词**、**理解句子结构**、**学会生成正确大小写**的文本。

> [!note] 空格去留的取舍
> 去掉空白 → **省内存与算力**；保留空白 → 适用于**对精确结构敏感**的场景（如 **Python 代码**，对缩进和空格敏感）。
> 本章**先去掉**（为简洁），后面切到**保留空白**的分词方案（BPE / GPT-2 的 tiktoken）。

**应用到整篇小说**：

```python
preprocessed = re.split(r'([,.:;?_!"()\']|--|\s)', raw_text)
preprocessed = [item.strip() for item in preprocessed if item.strip()]
print(len(preprocessed))      # 4690  ← 全篇 token 数（不含空白）
print(preprocessed[:30])
# ['I', 'HAD', 'always', 'thought', 'Jack', 'Gisburn', 'rather', 'a',
#  'cheap', 'genius', '--', 'though', 'a', 'good', 'fellow', 'enough',
#  '--', 'so', 'it', 'was', 'no', 'great', 'surprise', 'to', 'me', 'to',
#  'hear', 'that', ',', 'in']
```

> [!info] 建议复习原书图表：第 23 页 - 图 2.5
> 一句话：`Hello, world. Is this-- a test?` 被切成 **10 个 token**，标点与 `--` 各自独立。
> 核心结论：**分词粒度 = 单词 + 特殊字符**，这是后面 BPE 出现的动因（BPE 解决的是"词表爆炸 / 未登录词"）。

#### 2.3 Converting tokens into token IDs（p24）

**建词表三步**（图 2.6，p25）：① 全量分词 → ② **字母序排序 + 去重** → ③ 每个唯一 token 映射到**唯一整数（token ID）**。

```python
# Listing 2.2 创建词表
all_words = sorted(set(preprocessed))
vocab_size = len(all_words)
print(vocab_size)                                     # 1130
vocab = {token: integer for integer, token in enumerate(all_words)}
```

打印前 51 项可见：`('!', 0)`、`('"', 1)`、`("'", 2)` … `('Her', 49)`、`('Hermia', 50)`。

```python
# Listing 2.3 简单分词器 V1
class SimpleTokenizerV1:
    def __init__(self, vocab):
        self.str_to_int = vocab
        self.int_to_str = {i: s for s, i in vocab.items()}

    def encode(self, text):
        preprocessed = re.split(r'([,.?_!"()\']|--|\s)', text)
        preprocessed = [
            item.strip() for item in preprocessed if item.strip()
        ]
        ids = [self.str_to_int[s] for s in preprocessed]
        return ids

    def decode(self, ids):
        text = " ".join([self.int_to_str[i] for i in ids])
        text = re.sub(r'\s+([,.?!"()\'])', r'\1', text)   # 去掉标点前的多余空格
        return text
```

**实测**：

```python
tokenizer = SimpleTokenizerV1(vocab)
text = """"It's the last he painted, you know,"
       Mrs. Gisburn said with pardonable pride."""
ids = tokenizer.encode(text)
print(ids)
# [1, 56, 2, 850, 988, 602, 533, 746, 5, 1126, 596, 5, 1, 67, 7, 38, 851,
#  1108, 754, 793, 7]
print(tokenizer.decode(ids))
# '" It\' s the last he painted, you know," Mrs. Gisburn said with pardonable pride.'
```

> [!warning] 致命缺陷：未见词 → `KeyError`
> ```python
> text = "Hello, do you like tea?"
> print(tokenizer.encode(text))   # KeyError: 'Hello'
> ```
> 原因：**"Hello" 没在 *The Verdict* 里出现过**，不在词表中。
> 结论：**必须用大而多样的训练集来扩展词表** —— 这正是下一节 `<|unk|>` 与 **BPE** 要解决的问题。

#### 2.4 Adding special context tokens（p29）

**两个新特殊词元**（图 2.9，p29）：

| 词元 | 作用 |
|---|---|
| `<\|unk\|>` | 代表**不在词表中的新词/未知词** |
| `<\|endoftext\|>` | **分隔两个不相关的文本源**（多文档/多书训练时，插在前一个来源之后） |

```python
all_tokens = sorted(list(set(preprocessed)))
all_tokens.extend(["<|endoftext|>", "<|unk|>"])
vocab = {token: integer for integer, token in enumerate(all_tokens)}
print(len(vocab.items()))    # 1132  ← 原 1130 + 2
```

词表末尾五项：`('younger', 1127)`、`('your', 1128)`、`('yourself', 1129)`、`<|endoftext|>` = **1130**、`<|unk|>` = **1131**。

```python
class SimpleTokenizerV2:
    def __init__(self, vocab):
        self.str_to_int = vocab
        self.int_to_str = {i: s for s, i in vocab.items()}

    def encode(self, text):
        preprocessed = re.split(r'([,.:;?_!"()\']|--|\s)', text)
        preprocessed = [
            item.strip() for item in preprocessed if item.strip()
        ]
        preprocessed = [item if item in self.str_to_int
                        else "<|unk|>" for item in preprocessed]
        ids = [self.str_to_int[s] for s in preprocessed]
        return ids

    def decode(self, ids):
        text = " ".join([self.int_to_str[i] for i in ids])
```

> [!note] 注意 V1 与 V2 的正则不一致（原文小差异）
> V1 的 `encode` 用 `r'([,.?_!"()\']|--|\s)'`（**没有 `:` 和 `;`**），V2 用 `r'([,.:;?_!"()\']|--|\s)'`（**多了 `:` 和 `;`**）。
> 与 2.2 节最终版（含 `:` 和 `;`）相比，**V1 是一处遗漏**。按规范如实标注，不替它圆。

> [!info] 建议复习原书图表：第 30 页 - 图 2.10
> 一句话：四段互不相关的文本（体育新闻 / 童话 / 财经 / 小说）被**拼接**成一股训练流，每段前都插入 `<|endoftext|>`。
> 核心结论：**拼接只是为了训练效率，模型需要靠 `<|endoftext|>` 才知道这些文本其实互不相关**——否则会学到跨文档的虚假关联。

**V2 实测**：

```python
text1 = "Hello, do you like tea?"
text2 = "In the sunlit terraces of the palace."
text = " <|endoftext|> ".join((text1, text2))
tokenizer = SimpleTokenizerV2(vocab)
print(tokenizer.encode(text))
# [1131, 5, 355, 1126, 628, 975, 10, 1130, 55, 988, 956, 984, 722, 988, 1131, 7]
print(tokenizer.decode(tokenizer.encode(text)))
# <|unk|>, do you like tea? <|endoftext|> In the sunlit terraces of the <|unk|>.
```

- `1130` = `<|endoftext|>`，两个 `1131` = `<|unk|>`（对应 **Hello** 与 **palace**，这两个词在 *The Verdict* 中不存在）。

**其他常见特殊词元（本书不用，但要知道）**

| 词元 | 含义 | 用途 |
|---|---|---|
| `[BOS]` | beginning of sequence | 标记文本**开始** |
| `[EOS]` | end of sequence | 标记文本**结束**；拼接多篇维基百科文章/多本书时表示"这篇结束、下篇开始"（类似 `<\|endoftext\|>`） |
| `[PAD]` | padding | batch > 1 时把**短文本补到最长文本的长度** |

> [!note] GPT 分词器为什么"什么都不需要"
> - GPT 分词器**只用 `<\|endoftext\|>`**，它**同时兼任 `[EOS]` 和 `[PAD]`** 的角色。
> - 用 `<\|endoftext\|>` 做 padding 没问题，是因为**训练时会用 mask 屏蔽掉 padding 词元**（后续章节讲）——既然不 attend 它们，**选哪个词元做 padding 就无所谓了**。
> - GPT **不用 `<\|unk\|>`**，因为用 **BPE** 把未登录词拆成子词/字符。

#### 2.5 **BPE**（Byte pair encoding）（p33）

- 用途：**GPT-2、GPT-3、ChatGPT 初版模型**用的分词器。
- 本书**不自己实现 BPE**（相对复杂），改用 OpenAI 的 **`tiktoken`** 库（Rust 实现，非常高效；`https://github.com/openai/tiktoken`）。

```bash
pip install tiktoken
```

```python
from importlib.metadata import version
import tiktoken
print("tiktoken version:", version("tiktoken"))   # 本书基于 0.7.0

tokenizer = tiktoken.get_encoding("gpt2")
text = (
    "Hello, do you like tea? <|endoftext|> In the sunlit terraces"
     "of someunknownPlace."
)
integers = tokenizer.encode(text, allowed_special={"<|endoftext|>"})
print(integers)
# [15496, 11, 466, 345, 588, 8887, 30, 220, 50256, 554, 262, 4252, 18250,
#  8812, 2114, 286, 617, 34680, 27271, 13]
print(tokenizer.decode(integers))
# Hello, do you like tea? <|endoftext|> In the sunlit terraces of someunknownPlace.
```

| 观察 | 结论 |
|---|---|
| `<\|endoftext\|>` 的 ID = **50256** | BPE 词表总大小 **50,257**，`<\|endoftext\|>` 是**最大的那个 ID** |
| `someunknownPlace` 能正确编解码 | **不需要 `<\|unk\|>`** —— 拆成子词/单字符即可 |

> [!note] BPE 算法原理（书中简述）
> **迭代合并**：先把**所有单个字符**加入词表（"a"、"b"…）→ 合并**高频共现的字符组合**成子词（如 `d`+`e` → `de`，常见于 define/depend/made/hidden）→ 再合并高频子词成词。
> **合并由 frequency cutoff（频率阈值）决定**。详细实现超出本书范围。

> [!info] 建议复习原书图表：第 34 页 - 图 2.11
> 一句话：`"Akwirw ier "` 被切成 `Ak`(33901) / `w`(86) / `ir`(343) / `w`(86) / ` `(220) / `ier`(959)。
> 核心结论：**BPE 能"解析任何词"**——最坏情况退化为单个字符，因此**分词器和 LLM 都能处理训练数据里没出现过的词**。

> [!question] 练习 2.1（p34）
> 用 tiktoken 对未登录词 `"Akwirw ier"` 编码，逐个打印 token ID，再对每个 ID 调 `decode` 复现图 2.11 的映射；最后对整个 ID 列表 `decode` 验证能否还原原文。

#### 2.6 Data sampling with a sliding window（p35）

**目标**：生成**输入-目标对（input–target pairs）**，即"下一词预测"训练样本。

- **全篇 BPE 编码后的 token 数**：**5145**
- 为演示取更有趣的片段：`enc_sample = enc_text[50:]`

```python
with open("the-verdict.txt", "r", encoding="utf-8") as f:
    raw_text = f.read()
enc_text = tokenizer.encode(raw_text)
print(len(enc_text))        # 5145
enc_sample = enc_text[50:]  # 去掉前 50 个 token
```

**核心思想：`y = x` 右移一位**

```python
context_size = 4
x = enc_sample[:context_size]        # [290, 4920, 2241, 287]
y = enc_sample[1:context_size + 1]   # [4920, 2241, 287, 257]
```

逐位置展开（箭头左侧是 LLM 看到的输入，右侧是要预测的目标）：

| context（输入） | → | target |
|---|---|---|
| `[290]` | ----> | `4920` |
| `[290, 4920]` | ----> | `2241` |
| `[290, 4920, 2241]` | ----> | `287` |
| `[290, 4920, 2241, 287]` | ----> | `257` |

解码后：` and → established`、` and established → himself`、` and established himself → in`、` and established himself in → a`。

> [!info] 建议复习原书图表：第 36 页 - 图 2.12
> 一句话：训练时**目标词之后的所有词都被 mask 掉**（"The LLM can't access words past the target"）。
> 核心结论：**训练的目标序列构造 = 输入右移 1 位；推理时靠因果掩码保证看不到未来**。这两者是同一件事的两面。

**Listing 2.5 `GPTDatasetV1`**

```python
import torch
from torch.utils.data import Dataset, DataLoader

class GPTDatasetV1(Dataset):
    def __init__(self, txt, tokenizer, max_length, stride):
        self.input_ids = []
        self.target_ids = []
        token_ids = tokenizer.encode(txt)                      # ① 整篇分词
        for i in range(0, len(token_ids) - max_length, stride):# ② 滑动窗口
            input_chunk  = token_ids[i      : i + max_length]
            target_chunk = token_ids[i + 1  : i + max_length + 1]
            self.input_ids.append(torch.tensor(input_chunk))
            self.target_ids.append(torch.tensor(target_chunk))

    def __len__(self):
        return len(self.input_ids)

    def __getitem__(self, idx):
        return self.input_ids[idx], self.target_ids[idx]
```

**Listing 2.6 `create_dataloader_v1`**

```python
def create_dataloader_v1(txt, batch_size=4, max_length=256,
                         stride=128, shuffle=True, drop_last=True,
                         num_workers=0):
    tokenizer = tiktoken.get_encoding("gpt2")
    dataset = GPTDatasetV1(txt, tokenizer, max_length, stride)
    dataloader = DataLoader(
        dataset,
        batch_size=batch_size,
        shuffle=shuffle,
        drop_last=drop_last,     # 丢掉不足 batch_size 的最后一批 → 防止 loss spike
        num_workers=num_workers  # 用于预处理的 CPU 进程数
    )
    return dataloader
```

> [!warning] `drop_last=True` 的真正理由
> 不是"省事"，而是**防止训练时出现 loss spikes（损失尖峰）**——最后一批样本数不足会产生偏差较大的梯度。

**实测：batch_size=1, max_length=4, stride=1**

```python
dataloader = create_dataloader_v1(
    raw_text, batch_size=1, max_length=4, stride=1, shuffle=False)
data_iter = iter(dataloader)
first_batch = next(data_iter)
# [tensor([[  40,  367, 2885, 1464]]), tensor([[ 367, 2885, 1464, 1807]])]
second_batch = next(data_iter)
# [tensor([[ 367, 2885, 1464, 1807]]), tensor([[2885, 1464, 1807, 3619]])]
```

- 第二批相对第一批**整体右移 1 位** —— 这就是 **stride=1** 的滑动窗口效果。

**实测：batch_size=8, max_length=4, stride=4**

```
Inputs:                                Targets:
tensor([[   40,   367,  2885,  1464],   tensor([[  367,  2885,  1464,  1807],
        [ 1807,  3619,   402,   271],           [ 3619,   402,   271, 10899],
        [10899,  2138,   257,  7026],           [ 2138,   257,  7026, 15632],
        [15632,   438,  2016,   257],           [  438,  2016,   257,   922],
        [  922,  5891,  1576,   438],           [ 5891,  1576,   438,   568],
        [  568,   340,   373,   645],           [  340,   373,   645,  1049],
        [ 1049,  5975,   284,   502],           [ 5975,   284,   502,   284],
        [  284,  3285,   326,    11]])          [ 3285,   326,    11,   287]])
```

> [!note] stride 怎么选
> **stride = max_length** → **批次之间无重叠**，充分利用数据集且**降低过拟合风险**（更多重叠 → 更容易过拟合）。
> **stride = 1** → 最大重叠，仅用于演示。
> `max_length=4` 只是演示；**实际训练输入长度通常 ≥ 256**。

> [!warning] 易错点：batch size 的权衡
> 小 batch：训练时**占内存少**，但**模型更新噪声更大（noisy updates）**。batch size 是**需要调的超参**，和常规深度学习一样。

> [!question] 练习 2.2（p39）
> 用 `max_length=2, stride=2` 和 `max_length=8, stride=2` 各跑一遍数据加载器，观察输出差异，建立对窗口/步长的直觉。

#### 2.7 Creating token embeddings（p41）

- **必须先随机初始化**嵌入权重，这个初始化是**LLM 学习的起点**（第 5 章在训练中优化它）。
- 为什么必须连续向量：GPT 类 LLM 是**用反向传播算法训练的深度神经网络**。

```python
input_ids = torch.tensor([2, 3, 5, 1])
vocab_size = 6      # 演示用；BPE 真实词表是 50,257
output_dim = 3      # 演示用；GPT-3 是 12,288

torch.manual_seed(123)
embedding_layer = torch.nn.Embedding(vocab_size, output_dim)
print(embedding_layer.weight)
# tensor([[ 0.3374, -0.1778, -0.1690],
#         [ 0.9178,  1.5810,  1.3010],
#         [ 1.2753, -0.2010, -0.1606],
#         [-0.4015,  0.9666, -1.1481],
#         [-1.1589,  0.3255, -0.6315],
#         [-2.8400, -0.7849, -1.4096]], requires_grad=True)
```

| 事实 | 说明 |
|---|---|
| 权重矩阵形状 | **6 行 × 3 列** = **每个词表 token 一行，每个嵌入维度一列** |
| 初值 | **小的随机值**，随训练优化 |
| 查表本质 | `embedding_layer(torch.tensor([3]))` → `tensor([[-0.4015, 0.9666, -1.1481]])`，**正是权重矩阵第 4 行**（Python 从 0 开始计数） |
| 批量 | `embedding_layer(input_ids)` → **4 × 3** 矩阵 |

> [!note] 嵌入层 = one-hot + 全连接 的高效等价实现
> 熟悉 one-hot 的读者：嵌入层本质上就是"**one-hot 编码后接一个全连接层的矩阵乘法**"的更高效写法（补充代码 `https://mng.bz/ZEB5`）。
> 因此它**可以被看作一个可通过反向传播优化的神经网络层**。

> [!info] 建议复习原书图表：第 44 页 - 图 2.16
> 一句话：token ID `2,3,5,1` → 从 6×3 权重矩阵里**按行取**出对应向量。
> 核心结论：**嵌入层是一次查表（lookup）操作，没有"计算"，只有"取行"**——这也是它能容纳 50,257 词表而不炸的原因。

#### 2.8 Encoding word positions（p43）

> [!warning] 为什么必须加位置信息（本节最核心）
> 嵌入层是**位置无关（position-agnostic）**的：**同一个 token ID 无论出现在序列第几个位置，都映射到同一个向量**（图 2.17）。
> 而 **自注意力** 机制**本身也是位置无关的**。两层都不带位置信息 → **模型完全不知道词序**。
> 所以必须**额外注入位置信息**。

**两类位置嵌入**

| 类型 | 定义 | 优缺点 |
|---|---|---|
| **绝对位置嵌入**（absolute） | 与序列中的**具体位置**绑定：第 1 个位置一个向量，第 2 个位置另一个…… | 直观、直接 |
| **相对位置嵌入**（relative） | 关注词与词之间的**相对距离**（"相隔多远"而非"在第几位"） | **对训练时没见过的序列长度泛化更好** |

- **OpenAI 的 GPT 用绝对位置嵌入**，且是**在训练过程中被优化（可学习）**的 —— **不同于原始 Transformer 里固定/预定义的位置编码**。

**实操：256 维嵌入 + BPE 词表**

```python
vocab_size = 50257
output_dim = 256
token_embedding_layer = torch.nn.Embedding(vocab_size, output_dim)

max_length = 4
dataloader = create_dataloader_v1(
    raw_text, batch_size=8, max_length=max_length,
    stride=max_length, shuffle=False
)
inputs, targets = next(iter(dataloader))
print(inputs.shape)                          # torch.Size([8, 4])

token_embeddings = token_embedding_layer(inputs)
print(token_embeddings.shape)                # torch.Size([8, 4, 256])

context_length = max_length
pos_embedding_layer = torch.nn.Embedding(context_length, output_dim)
pos_embeddings = pos_embedding_layer(torch.arange(context_length))
print(pos_embeddings.shape)                  # torch.Size([4, 256])

input_embeddings = token_embeddings + pos_embeddings   # 广播相加
print(input_embeddings.shape)                # torch.Size([8, 4, 256])
```

> [!note] 三个必须记住的张量形状
> - `inputs`：`[8, 4]` —— 8 个样本 × 4 个 token
> - `token_embeddings`：`[8, 4, 256]`
> - `pos_embeddings`：`[4, 256]` —— **只有位置数 × 维度**，靠 **PyTorch 广播**加到每个样本的 `[4, 256]` 上
>
> 位置嵌入层的输入是占位向量 `torch.arange(context_length)` = `0, 1, ..., context_length-1`。

> [!warning] 上下文长度会被截断
> `context_length` 表示 LLM **支持的输入长度**。实际输入文本**可能长于它**，此时**必须截断文本**。

#### Summary（p48-49）

- LLM 需要把文本转成**数值向量（嵌入）**，因为**无法处理原始文本**。嵌入把**离散数据**变成**连续向量空间**中的点。
- 流程：**原始文本 → token（词或字符）→ token ID（整数）**。
- 特殊词元 `<|unk|>` 与 `<|endoftext|>` 分别处理**未知词**与**不相关文本的边界**。
- **BPE**（GPT-2/GPT-3 用）通过**把未登录词拆成子词或单字符**高效处理未知词。
- 用**滑动窗口**在分词后的数据上生成**输入-目标对**。
- PyTorch 的嵌入层是**查表操作**；得到的连续表示对训练深度学习模型至关重要。
- token 嵌入**缺少位置感**，位置嵌入分**绝对/相对**两类；**OpenAI GPT 用绝对位置嵌入，加到 token 嵌入上，并随训练一起优化**。

> [!info] 建议复习原书图表：第 48 页 - 图 2.19（整章收尾图）
> 一句话：`Input text → Tokenized → Token IDs → Token embeddings + Positional embeddings → Input embeddings → GPT-like decoder-only transformer`。
> 核心结论：**第 2 章的全部产出就是一个 `[batch, num_tokens, emb_dim]` 的张量**；第 3 章开始处理这个张量。

---

## 第二部分 [[注意力机制]]（第 3 章）

### 第 3 章 Coding attention mechanisms（p50）

> [!abstract] 本章主线
> **四个注意力变体，层层递进**（图 3.2，p51）：
> ① **简化自注意力**（无可训练权重）→ ② **自注意力**（带可训练权重）→ ③ **因果注意力**（加掩码，一次生成一个词）→ ④ **多头注意力**（多子空间并行）。
> 本章对应 Stage 1 的**第 ② 步「Attention mechanism」**，是全书**最硬的一章**。

> [!tip] 本章定位
> 作者原话：*"once you grasp its fundamentals, you will have conquered one of the toughest aspects of this book and LLM implementation in general."*
> 复习时**手推一遍** `Your journey starts with one step.` 这 6 个 token 的注意力全流程（3.3.1），后面的代码都是它的向量化版本。

#### 3.1 The problem with modeling long sequences（p52）

- **不能逐词翻译**（图 3.3，p52）：德语 `Kannst du helfen mir diesen Satz zu uebersetzen` 逐词对译英文会**语法错误**。翻译需要**上下文理解与语法对齐** —— 生成某个词时，需要访问原句中**更早或更晚**的词。
- **前 Transformer 时代的主流方案**：**RNN** 编码器-解码器。
  - 编码器**逐步读入**输入文本，**每步更新隐藏状态**，试图**在最后的隐藏状态里装下整句的全部含义**。
  - 解码器**拿这个最终隐藏状态**开始逐词生成译文，同时更新自己的隐藏状态。

> [!warning] 核心缺陷（注意力的直接动因）
> **解码阶段，RNN 无法直接访问编码器的早期隐藏状态**，只能依赖**当前的、压缩了全部信息的隐藏状态**。
> → 在**复杂句子（依赖跨度长）**上会**丢失上下文**。
> 记忆锚点：整个输入被压缩成**一个向量**（可当成一个 embedding vector 看待，呼应第 2 章）。

> [!info] 建议复习原书图表：第 53 页 - 图 3.4
> 一句话：编码器把所有输入 token 压进一个 **memory cell（隐藏状态）**，解码器只拿这一个向量去生成。
> 核心结论：**"一个向量装下整句"是信息瓶颈**，这正是注意力要拆掉的瓶颈。

#### 3.2 Capturing data dependencies with attention mechanisms（p54）

- RNN 翻译短句还行，**长文本不行** —— 因为**不直接访问输入中的前序词**。
- **2014 年 Bahdanau 注意力机制**（以论文第一作者命名；详见附录 B）：修改编码器-解码器 RNN，让**解码器在每个解码步都能选择性地访问输入序列的不同部分**。
- **三年后**：研究者发现 **NLP 深度网络根本不需要 RNN**，提出原始 [[Transformer]] 架构，其中的 **自注意力** **受 Bahdanau 注意力启发**。

> [!info] 建议复习原书图表：第 54 页 - 图 3.5
> 一句话：生成第 2 个输出 token 时，**所有输入 token 都可访问**，虚线粗细 = 该输入 token 对当前输出的重要程度。
> 核心结论：**重要程度由注意力权重（attention weights）决定**，而这个权重是**算出来的、可学习的**，不是固定的。

#### 3.3 Attending to different parts of the input with self-attention（p55）

**定义（p55，必背）**
> **自注意力** 是一种机制：在计算序列表示时，**允许输入序列中的每一个位置去考量（attend to）同一序列中所有其他位置的相关性**。

- "**self**" 指：**在单个输入序列内部**计算注意力权重，评估**输入自身各部分之间的关系与依赖**（句子中的词、图像中的像素）。
- **与传统注意力的区别**：传统注意力关注的是**两个不同序列之间**元素的关系（如 seq2seq 中输入序列 ↔ 输出序列，图 3.5）。

##### 3.3.1 A simple self-attention mechanism without trainable weights（p56）

**目标**：为每个输入元素 $x^{(i)}$ 计算一个**上下文向量（context vector）** $z^{(i)}$ —— 可理解为**被丰富了的（enriched）嵌入向量**，它包含 $x^{(i)}$ 自身与**所有其他输入元素**的信息。

**示例输入**（"Your journey starts with one step."，已嵌入成 3 维）：

```python
import torch
inputs = torch.tensor(
  [[0.43, 0.15, 0.89], # Your     (x^1)
   [0.55, 0.87, 0.66], # journey  (x^2)
   [0.57, 0.85, 0.64], # starts   (x^3)
   [0.22, 0.58, 0.33], # with     (x^4)
   [0.77, 0.25, 0.10], # one      (x^5)
   [0.05, 0.80, 0.55]] # step     (x^6)
)
```

**Step 1：算注意力分数 $\omega$（attention scores）= 查询与每个输入的点积**

```python
query = inputs[1]                             # x^(2) 作为查询
attn_scores_2 = torch.empty(inputs.shape[0])
for i, x_i in enumerate(inputs):
    attn_scores_2[i] = torch.dot(x_i, query)
print(attn_scores_2)
# tensor([0.9544, 1.4950, 1.4754, 0.8434, 0.7070, 1.0865])
```

> [!note] 点积 = 相似度度量
> 点积就是"**逐元素相乘再求和**"（书中用循环验证了 `0.9544` 与 `torch.dot` 一致）。
> 它度量**两个向量的对齐程度**：**点积越大 → 越相似 → 注意力分数越高**。
> 在自注意力中，点积决定了"序列中某元素关注另一元素的程度"。

**Step 2：归一化 → 注意力权重 $\alpha$（和为 1）**

```python
attn_weights_2_tmp = attn_scores_2 / attn_scores_2.sum()
# tensor([0.1455, 0.2278, 0.2249, 0.1285, 0.1077, 0.1656]), sum = 1.0000
```

> [!warning] 为什么实际必须改用 softmax
> 简单除以总和虽然能得到和为 1 的权重，但**实践中更常见也更推荐用 softmax**：
> ① **更擅长处理极端值**；② **训练时梯度性质更好**。
> 归一化为"和为 1"只是**为了可解释性与训练稳定性的约定**。

```python
def softmax_naive(x):
    return torch.exp(x) / torch.exp(x).sum(dim=0)

attn_weights_2_naive = softmax_naive(attn_scores_2)
# tensor([0.1385, 0.2379, 0.2333, 0.1240, 0.1082, 0.1581])  Sum: tensor(1.)

attn_weights_2 = torch.softmax(attn_scores_2, dim=0)   # 结果相同
```

| 归一化方式 | 结果 | 评价 |
|---|---|---|
| `scores / scores.sum()` | `[0.1455, 0.2278, 0.2249, 0.1285, 0.1077, 0.1656]` | 和为 1，但**不保证正值** |
| `softmax` | `[0.1385, 0.2379, 0.2333, 0.1240, 0.1082, 0.1581]` | 和为 1 且**恒为正** → 可解释为**概率 / 相对重要性** |

> [!warning] 别用自己写的 naive softmax
> `softmax_naive` 在输入值**很大或很小时会出现上溢/下溢（overflow / underflow）**的数值不稳定问题。
> 实践必须用 `torch.softmax`（经过充分性能优化）。

**Step 3：算上下文向量 $z^{(2)}$ = 所有输入向量的加权和**

```python
query = inputs[1]
context_vec_2 = torch.zeros(query.shape)
for i, x_i in enumerate(inputs):
    context_vec_2 += attn_weights_2[i] * x_i
print(context_vec_2)
# tensor([0.4419, 0.6515, 0.5683])
```

$$\alpha_{2i}=\text{softmax}\big(\omega_{2i}\big),\qquad z^{(2)}=\sum_{i=1}^{T}\alpha_{2i}\,x^{(i)}$$

> [!info] 建议复习原书图表：第 60 页 - 图 3.10
> 一句话：每个输入向量乘上对应注意力权重后**相加**，得到 $z^{(2)}$。
> 核心结论：**上下文向量 = 对"全部输入向量"按注意力权重做加权和**——它把"关注谁"直接编码进了表示里。

##### 3.3.2 Computing attention weights for all input tokens（p61）

**三步走（图 3.12，p62）**：① 算所有 pair 的注意力分数 → ② 归一化 → ③ 算所有上下文向量。

```python
# ① 双重循环（慢）
attn_scores = torch.empty(6, 6)
for i, x_i in enumerate(inputs):
    for j, x_j in enumerate(inputs):
        attn_scores[i, j] = torch.dot(x_i, x_j)

# ①' 等价的矩阵乘法（快，结果完全一致）
attn_scores = inputs @ inputs.T
```

```
tensor([[0.9995, 0.9544, 0.9422, 0.4753, 0.4576, 0.6310],
        [0.9544, 1.4950, 1.4754, 0.8434, 0.7070, 1.0865],
        [0.9422, 1.4754, 1.4570, 0.8296, 0.7154, 1.0605],
        [0.4753, 0.8434, 0.8296, 0.4937, 0.3474, 0.6565],
        [0.4576, 0.7070, 0.7154, 0.3474, 0.6654, 0.2935],
        [0.6310, 1.0865, 1.0605, 0.6565, 0.2935, 0.9450]])
```

```python
# ② 按行归一化
attn_weights = torch.softmax(attn_scores, dim=-1)
# 每行和 = 1：tensor([1., 1., 1., 1., 1., 1.])

# ③ 一次矩阵乘法得到全部上下文向量
all_context_vecs = attn_weights @ inputs
```

```
tensor([[0.4421, 0.5931, 0.5790],
        [0.4419, 0.6515, 0.5683],   ← 与 3.3.1 手算的 z^(2) 完全一致
        [0.4431, 0.6496, 0.5671],
        [0.4304, 0.6298, 0.5510],
        [0.4671, 0.5910, 0.5266],
        [0.4177, 0.6503, 0.5645]])
```

> [!note] `dim=-1` 的含义
> 在 PyTorch 里 `dim` 指定**沿哪个维度计算**。`attn_scores` 是二维 `[行, 列]`，`dim=-1`（最后一维=列）表示**按列归一化，使每行之和为 1**。

> [!warning] 易错点：Python for 循环 vs 矩阵乘法
> 两者**数值结果完全相同**，但 for 循环**普遍很慢**。LLM 里所有注意力计算都要写成 `inputs @ inputs.T` 的形式。

> [!info] 建议复习原书图表：第 61 页 - 图 3.11
> 一句话：6×6 注意力权重矩阵，高亮行是 $x^{(2)}$ 作为 query 时的权重。
> 核心结论：**无训练权重的自注意力会产生一个近乎"均匀"的注意力矩阵**（每行都在 0.12~0.24 之间）——因为它只会比点积相似度，**学不到"什么才重要"**。这就是下一节必须引入 $W_q/W_k/W_v$ 的原因。

#### 3.4 Implementing self-attention with trainable weights（p64）

- 本节实现的自注意力 = **原始 Transformer、GPT 及大多数流行 LLM** 用的机制，又叫 **scaled dot-product attention（缩放点积注意力）**。
- **与 3.3 的唯一实质差别**：引入**三个可训练权重矩阵 $W_q, W_k, W_v$**，把嵌入输入 $x^{(i)}$ 投影成 **query / key / value** 向量。这些矩阵**在训练中被更新**（第 5 章训练）。

> [!note] 两组"weight"不要混淆（p66 原书特别澄清）
> | 名称 | 是什么 |
> |---|---|
> | **weight parameters（权重参数）** | 神经网络中**被优化的值**，这里指 $W_q/W_k/W_v$ |
> | **attention weights（注意力权重）** | **动态的、上下文相关的**值，决定上下文向量对输入各部分的依赖程度 |
>
> 一句话：**权重参数是学到的固定连接，注意力权重是随输入变化的动态值**。

> [!info] 建议复习原书图表：第 65 页 - 图 3.14
> 一句话：$q^{(2)} = x^{(2)}W_q$，$k$、$v$ 同理，各有独立权重矩阵。
> 核心结论：**"query/key/value"借自信息检索与数据库**：query = 检索词（当前关注项），key = 用于匹配 query 的索引，value = 被检索出来的实际内容。

##### 3.4.1 Computing the attention weights step by step（p65）

```python
x_2 = inputs[1]              # 第二个输入元素
d_in  = inputs.shape[1]      # 输入嵌入维度 = 3
d_out = 2                    # 输出嵌入维度 = 2（GPT 类模型通常 d_in == d_out）

torch.manual_seed(123)
W_query = torch.nn.Parameter(torch.rand(d_in, d_out), requires_grad=False)
W_key   = torch.nn.Parameter(torch.rand(d_in, d_out), requires_grad=False)
W_value = torch.nn.Parameter(torch.rand(d_in, d_out), requires_grad=False)

query_2 = x_2 @ W_query      # tensor([0.4306, 1.4551])
keys    = inputs @ W_key     # torch.Size([6, 2])
values  = inputs @ W_value   # torch.Size([6, 2])

attn_score_22 = query_2.dot(keys[1])            # tensor(1.8524)
attn_scores_2 = query_2 @ keys.T                # tensor([1.2705, 1.8524, 1.8111, 1.0795, 0.5577, 1.5440])

d_k = keys.shape[-1]
attn_weights_2 = torch.softmax(attn_scores_2 / d_k**0.5, dim=-1)
# tensor([0.1500, 0.2264, 0.2199, 0.1311, 0.0906, 0.1820])

context_vec_2 = attn_weights_2 @ values
# tensor([0.3061, 0.8210])
```

> [!warning] 为什么叫 "scaled"（必考）
> 归一化时用 **键向量嵌入维度的平方根**做缩放：$\text{softmax}\!\left(\dfrac{QK^\top}{\sqrt{d_k}}\right)$。
> 原因：**避免小梯度、提升训练性能**。当嵌入维度放大（GPT 类 LLM 通常 **> 1000**）时，**点积会变得很大**，softmax 作用于大值会**表现得像阶跃函数 → 梯度趋近 0 → 学习极慢甚至停滞**。
> 注意：`d_k**0.5` 在数学上等价于"取 0.5 次幂"。

> [!note] `requires_grad=False` 只是演示
> 书上为了**输出干净**设为 False；**真正训练时必须设 `True`**，否则这些矩阵不会在训练中更新。

> [!info] 建议复习原书图表：第 69 页 - 图 3.17
> 一句话：最后一步是**每个 value 向量乘上对应注意力权重再求和**。
> 核心结论：**注意力的输出不是"输入向量的加权和"，而是"value 向量的加权和"**——value 已经被 $W_v$ 投影过。这是 3.3 与 3.4 的关键差别。

##### 3.4.2 Implementing a compact self-attention Python class（p70）

```python
# Listing 3.1  SelfAttention_v1（用 nn.Parameter）
import torch.nn as nn
class SelfAttention_v1(nn.Module):
    def __init__(self, d_in, d_out):
        super().__init__()
        self.W_query = nn.Parameter(torch.rand(d_in, d_out))
        self.W_key   = nn.Parameter(torch.rand(d_in, d_out))
        self.W_value = nn.Parameter(torch.rand(d_in, d_out))

    def forward(self, x):
        keys    = x @ self.W_key
        queries = x @ self.W_query
        values  = x @ self.W_value
        attn_scores  = queries @ keys.T                      # omega
        attn_weights = torch.softmax(
            attn_scores / keys.shape[-1]**0.5, dim=-1
        )
        context_vec = attn_weights @ values
        return context_vec
```

`sa_v1(inputs)` 输出 `[6, 2]`，第二行 `[0.3061, 0.8210]` 与 3.4.1 手算一致。

```python
# Listing 3.2  SelfAttention_v2（改用 nn.Linear）
class SelfAttention_v2(nn.Module):
    def __init__(self, d_in, d_out, qkv_bias=False):
        super().__init__()
        self.W_query = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_key   = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_value = nn.Linear(d_in, d_out, bias=qkv_bias)

    def forward(self, x):
        keys    = self.W_key(x)
        queries = self.W_query(x)
        values  = self.W_value(x)
        attn_scores  = queries @ keys.T
        attn_weights = torch.softmax(
            attn_scores / keys.shape[-1]**0.5, dim=-1
        )
        context_vec = attn_weights @ values
        return context_vec
```

> [!note] 为什么 v2 更好
> `nn.Linear` 在 **bias 禁用时就是矩阵乘法**；更重要的是它有**更优化的权重初始化方案** → **训练更稳定、更有效**。
> 因此 **v1 与 v2 输出不同**（初始权重不同）：v2 在 `manual_seed(789)` 下输出 `[-0.0739, 0.0713]` 等。

> [!question] 练习 3.1（p73）
> 把 `SelfAttention_v2` 的权重矩阵**搬给** `SelfAttention_v1`，验证两者输出变得一致。
> **提示：`nn.Linear` 以转置形式存储权重矩阵** —— 赋值时要 `.T`。
> 注：`nn.Linear` 默认 `bias=True`，而 v1 没有 bias，所以要构造 `qkv_bias=False` 的实例才好对齐。

> [!info] 建议复习原书图表：第 72 页 - 图 3.18
> 一句话：$X \xrightarrow{W_q,W_k,W_v} Q,K,V \to$ 注意力权重矩阵 $\to$ 上下文向量 $Z$。
> 核心结论：图中为了可视化**只画单个输入（二维矩阵）而非一个 batch**；**实际实现里输入是三维张量 `[batch, num_tokens, d_in]`**。

#### 3.5 Hiding future words with causal attention（p74）

**为什么需要**：预测下一个 token 时，模型**只能看到当前位置之前的 token**。
**因果注意力（causal attention）又称掩码注意力（masked attention）**：限制模型**只考虑序列中当前位置及其之前的输入**；而标准自注意力**一次就能访问整个输入序列**。

- 做法：**掩掉对角线以上的注意力权重**（图 3.19，p74），再**对未掩码的权重重新归一化**使每行和为 1。

> [!info] 建议复习原书图表：第 74 页 - 图 3.19
> 一句话：6×6 注意力矩阵中，第 1 行只剩 0.55（自己），第 2 行 0.55/0.44……第 6 行全留。
> 核心结论：**掩码后每行的"有效视野"随行号递增**——这正是"一次生成一个词"在数学上的体现。

##### 3.5.1 Applying a causal attention mask（p75）

**方法 A：先 softmax → 乘下三角掩码 → 再归一化（较慢，3 步）**

```python
queries = sa_v2.W_query(inputs)
keys    = sa_v2.W_key(inputs)
attn_scores  = queries @ keys.T
attn_weights = torch.softmax(attn_scores / keys.shape[-1]**0.5, dim=-1)

context_length = attn_scores.shape[0]
mask_simple = torch.tril(torch.ones(context_length, context_length))   # 下三角全 1
masked_simple = attn_weights * mask_simple                             # 对角线以上置 0
row_sums = masked_simple.sum(dim=-1, keepdim=True)
masked_simple_norm = masked_simple / row_sums                          # 重新归一化
```

```
tensor([[1.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000],
        [0.5517, 0.4483, 0.0000, 0.0000, 0.0000, 0.0000],
        [0.3800, 0.3097, 0.3103, 0.0000, 0.0000, 0.0000],
        [0.2758, 0.2460, 0.2462, 0.2319, 0.0000, 0.0000],
        [0.2175, 0.1983, 0.1984, 0.1888, 0.1971, 0.0000],
        [0.1935, 0.1663, 0.1666, 0.1542, 0.1666, 0.1529]])
```

**方法 B：用 $-\infty$ 掩码后再 softmax（更高效，2 步，推荐）**

```python
mask = torch.triu(torch.ones(context_length, context_length), diagonal=1)
masked = attn_scores.masked_fill(mask.bool(), -torch.inf)
attn_weights = torch.softmax(masked / keys.shape[-1]**0.5, dim=1)
```

掩码后的分数矩阵：

```
tensor([[0.2899,   -inf,   -inf,   -inf,   -inf,   -inf],
        [0.4656, 0.1723,   -inf,   -inf,   -inf,   -inf],
        [0.4594, 0.1703, 0.1731,   -inf,   -inf,   -inf],
        [0.2642, 0.1024, 0.1036, 0.0186,   -inf,   -inf],
        [0.2183, 0.0874, 0.0882, 0.0177, 0.0786,   -inf],
        [0.3408, 0.1270, 0.1290, 0.0198, 0.1290, 0.0078]])
```

> [!note] 为什么 $-\infty$ 有效
> softmax 把 $e^{-\infty}\to 0$，所以 $-\infty$ 位置的概率**直接变成 0**，softmax 后每行**自动和为 1**，**无需再归一化**。

> [!warning] 信息泄露疑云（原书专门澄清，p76-77）
> 疑问：方法 A 里，未来 token 的值**参与了 softmax 分母的计算**，那它们不就影响了当前 token 吗？
> 答案：**不会泄露**。因为掩码后再重新归一化，**等价于在一个更小的子集上重算 softmax**——被掩码位置对 softmax 值**没有任何实质贡献**。
> 最终效果：**注意力权重分布 == 从一开始只在未掩码位置上算出来的分布**。

> [!info] 建议复习原书图表：第 75 页 - 图 3.20 vs 第 77 页 - 图 3.21
> 一句话：图 3.20 是"softmax → 置 0 → 再归一化"；图 3.21 是"置 $-\infty$ → softmax"。
> 核心结论：**两条路径数值结果完全相同，但后者少一步**——这是工程上的标准写法。

##### 3.5.2 Masking additional attention weights with dropout（p78）

- **dropout**：训练时**随机忽略一部分隐藏层单元**，防止模型**过度依赖某几个单元** → **防过拟合**。**只在训练时启用，推理时关闭**。
- **Transformer/GPT 中 dropout 的两个时机**：① **算完注意力权重之后**；② **注意力权重乘到 value 向量之后**。本书用 ①（**实践中更常见的变体**）。

```python
torch.manual_seed(123)
dropout = torch.nn.Dropout(0.5)      # 50% 丢弃率
example = torch.ones(6, 6)
print(dropout(example))
# tensor([[2., 2., 0., 2., 2., 0.], ...])
```

> [!note] dropout 的缩放补偿（必考）
> 以 50% 丢弃率为例：一半元素置 0，**剩下元素被放大 $1/0.5 = 2$ 倍**。
> 目的：**保持注意力机制的平均影响力在训练与推理两个阶段一致**。

```python
torch.manual_seed(123)
print(dropout(attn_weights))
# tensor([[2.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000],
#         [0.0000, 0.0000, 0.0000, 0.0000, 0.0000, 0.0000],
#         [0.7599, 0.6194, 0.6206, 0.0000, 0.0000, 0.0000],
#         ...])
```

> [!warning] 两个注意点
> 1. 本书训练 GPT 时用**更低的丢弃率**，如 **0.1 或 0.2**；这里的 0.5 只是演示。
> 2. **dropout 输出可能因操作系统而不同**（原书明确提示，PyTorch issue `https://github.com/pytorch/pytorch/issues/121595`）。复现数值对不上时不要怀疑自己。

> [!info] 建议复习原书图表：第 79 页 - 图 3.22
> 一句话：在因果掩码（左上）之上，再叠一层随机的 dropout 掩码（右上）。
> 核心结论：**因果掩码是"结构性"的（永远固定），dropout 掩码是"随机性"的（每次不同）**——两者正交，一起防过拟合。

##### 3.5.3 Implementing a compact causal attention class（p80）

为了支持第 2 章数据加载器产出的 **batch 输入**，先把输入复制成 batch：

```python
batch = torch.stack((inputs, inputs), dim=0)
print(batch.shape)      # torch.Size([2, 6, 3])
```

```python
# Listing 3.3  CausalAttention
class CausalAttention(nn.Module):
    def __init__(self, d_in, d_out, context_length,
                 dropout, qkv_bias=False):
        super().__init__()
        self.d_out = d_out
        self.W_query = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_key   = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_value = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.dropout = nn.Dropout(dropout)                 # 新增
        self.register_buffer(                              # 新增
            'mask',
            torch.triu(torch.ones(context_length, context_length),
            diagonal=1)
        )

    def forward(self, x):
        b, num_tokens, d_in = x.shape                      # 新增 batch 维度
        keys    = self.W_key(x)
        queries = self.W_query(x)
        values  = self.W_value(x)
        attn_scores = queries @ keys.transpose(1, 2)       # 转置 dim 1 与 2，保留 batch 维
        attn_scores.masked_fill_(                          # 下划线 = 原地操作
            self.mask.bool()[:num_tokens, :num_tokens], -torch.inf)
        attn_weights = torch.softmax(
            attn_scores / keys.shape[-1]**0.5, dim=-1
        )
        attn_weights = self.dropout(attn_weights)          # 新增
        context_vec = attn_weights @ values
        return context_vec
```

```python
torch.manual_seed(123)
context_length = batch.shape[1]
ca = CausalAttention(d_in, d_out, context_length, 0.0)
context_vecs = ca(batch)
print("context_vecs.shape:", context_vecs.shape)   # torch.Size([2, 6, 2])
```

> [!note] 三个新增点（逐个记住）
> 1. **`keys.transpose(1, 2)`** —— 原来是 `keys.T`（二维）；三维张量下必须**只转置第 1、2 维，把 batch 维（第 0 维）留在最前**。
> 2. **`register_buffer('mask', ...)`** —— 不是必需，但好处是：把 `CausalAttention` 放进 LLM 后，**buffer 会随模型自动搬到 CPU/GPU**，避免 **device mismatch 错误**。
> 3. **`masked_fill_`** —— **带尾下划线的 PyTorch 操作是原地（in-place）执行**，避免不必要的内存拷贝。

> [!warning] 易错点：`keys.shape[-1]**0.5` 在三维下还对吗？
> 对。`keys` 形状是 `[b, num_tokens, d_out]`，`shape[-1]` 仍是 **每个头的键向量维度 $d_k$**，与二维情形语义一致。

#### 3.6 Extending single-head attention to multi-head attention（p82）

- **"multi-head"** = 把注意力机制**切成多个"头"，每个头独立工作**。单个因果注意力模块就是 **single-head attention**（只有一套注意力权重串行处理输入）。
- 3.6.1 用**堆叠多个 CausalAttention** 的直观方式实现；3.6.2 用**更复杂但计算更高效**的方式实现。

##### 3.6.1 Stacking multiple single-head attention layers（p82）

核心思想：**用不同的、学到的线性投影，并行（书中此处是串行）跑多次注意力**。

```python
# Listing 3.4  MultiHeadAttentionWrapper
class MultiHeadAttentionWrapper(nn.Module):
    def __init__(self, d_in, d_out, context_length,
                 dropout, num_heads, qkv_bias=False):
        super().__init__()
        self.heads = nn.ModuleList(
            [CausalAttention(
                 d_in, d_out, context_length, dropout, qkv_bias
             )
             for _ in range(num_heads)]
        )

    def forward(self, x):
        return torch.cat([head(x) for head in self.heads], dim=-1)
```

```python
torch.manual_seed(123)
context_length = batch.shape[1]
d_in, d_out = 3, 2
mha = MultiHeadAttentionWrapper(d_in, d_out, context_length, 0.0, num_heads=2)
context_vecs = mha(batch)
print(context_vecs.shape)   # torch.Size([2, 6, 4])
```

| 维度 | 值 | 含义 |
|---|---|---|
| 第 0 维 | 2 | 两个输入文本（此处是复制的，所以两行上下文向量完全相同） |
| 第 1 维 | 6 | 每条输入的 token 数 |
| 第 2 维 | **4 = `d_out × num_heads` = 2 × 2** | **沿列维拼接**后的嵌入维度 |

> [!warning] 这个 wrapper 的缺陷
> `forward` 里的 `[head(x) for head in self.heads]` 是**串行**处理各个头。改进方向：**通过矩阵乘法一次性算出所有头的输出**（→ 3.6.2）。

> [!question] 练习 3.2（p85）
> 改 `MultiHeadAttentionWrapper(..., num_heads=2)` 的**某个入参**，使输出上下文向量是**二维**而不是四维，**同时保持 `num_heads=2`**。
> 提示：**不用改类实现**，只改另一个入参 → 把 `d_out` 从 2 改成 **1**（输出维度 = `d_out × num_heads` = 1 × 2 = 2）。

> [!info] 建议复习原书图表：第 83 页 - 图 3.24 / 第 84 页 - 图 3.25
> 一句话：两个 single-head 模块堆叠 → 得到 $Q_1,Q_2$ / $W_{v1},W_{v2}$ → 两套上下文向量 $Z_1,Z_2$ → 拼接成 $Z$。
> 核心结论：**多头不是"复制多份"，而是每个头有自己的 $W_q/W_k/W_v$，从不同表示子空间并行捕捉不同方面**——这是它贵但有效的原因。

##### 3.6.2 Implementing multi-head attention with weight splits（p86）

**思路转变（图 3.26，p88）**：
- **Wrapper 方式**：初始化 **两个** 权重矩阵 $W_{q1}, W_{q2}$，做**两次**矩阵乘法得到 $Q_1, Q_2$。
- **MultiHeadAttention 方式**：初始化 **一个更大的** 权重矩阵 $W_q$，**只做一次**矩阵乘法得到 $Q$，再**把 $Q$ 切成 $Q_1, Q_2$**。（keys / values 同理）

```python
# Listing 3.5  MultiHeadAttention
class MultiHeadAttention(nn.Module):
    def __init__(self, d_in, d_out,
                 context_length, dropout, num_heads, qkv_bias=False):
        super().__init__()
        assert (d_out % num_heads == 0), \
            "d_out must be divisible by num_heads"
        self.d_out = d_out
        self.num_heads = num_heads
        self.head_dim = d_out // num_heads          # 每个头的维度
        self.W_query = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_key   = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.W_value = nn.Linear(d_in, d_out, bias=qkv_bias)
        self.out_proj = nn.Linear(d_out, d_out)     # 输出投影层（新增）
        self.dropout = nn.Dropout(dropout)
        self.register_buffer(
            "mask",
            torch.triu(torch.ones(context_length, context_length),
                       diagonal=1)
        )

    def forward(self, x):
        b, num_tokens, d_in = x.shape
        keys    = self.W_key(x)                                  # (b, num_tokens, d_out)
        queries = self.W_query(x)
        values  = self.W_value(x)

        keys    = keys.view(b, num_tokens, self.num_heads, self.head_dim)
        values  = values.view(b, num_tokens, self.num_heads, self.head_dim)
        queries = queries.view(b, num_tokens, self.num_heads, self.head_dim)

        keys    = keys.transpose(1, 2)      # (b, num_heads, num_tokens, head_dim)
        queries = queries.transpose(1, 2)
        values  = values.transpose(1, 2)

        attn_scores = queries @ keys.transpose(2, 3)             # 对每个头算点积
        mask_bool = self.mask.bool()[:num_tokens, :num_tokens]   # 掩码截断到实际 token 数
        attn_scores.masked_fill_(mask_bool, -torch.inf)
        attn_weights = torch.softmax(
            attn_scores / keys.shape[-1]**0.5, dim=-1)
        attn_weights = self.dropout(attn_weights)

        context_vec = (attn_weights @ values).transpose(1, 2)    # 转回 (b, num_tokens, num_heads, head_dim)
        context_vec = context_vec.contiguous().view(b, num_tokens, self.d_out)
        context_vec = self.out_proj(context_vec)                 # 可选的输出投影
        return context_vec
```

**维度变化全流程（必背）**

| 步骤 | 形状 |
|---|---|
| 输入 `x` | `(b, num_tokens, d_in)` |
| 经 `W_key/W_query/W_value` | `(b, num_tokens, d_out)` |
| `.view(...)` 拆头 | `(b, num_tokens, num_heads, head_dim)` |
| `.transpose(1, 2)` | `(b, num_heads, num_tokens, head_dim)` |
| `queries @ keys.transpose(2,3)` | `(b, num_heads, num_tokens, num_tokens)` |
| `@ values` 后 `.transpose(1,2)` | `(b, num_tokens, num_heads, head_dim)` |
| `.contiguous().view(...)` 合并头 | `(b, num_tokens, d_out)` |

> [!warning] 三个易错点
> 1. **`assert d_out % num_heads == 0`** —— 输出维度必须能被头数整除，否则无法均分 `head_dim`。
> 2. **必须先 `.contiguous()` 再 `.view()`** —— `transpose` 后的张量内存不连续，直接 `view` 会报错。
> 3. **`mask.bool()[:num_tokens, :num_tokens]`** —— 掩码是按 `context_length` 建的，实际输入的 token 数可能更少，必须**截断**，否则形状不匹配。

> [!note] 批量矩阵乘法（batched matmul）为什么高效
> PyTorch 对四维张量做矩阵乘法时，**只在最后两个维度上做乘法，并对前面各维（batch、head）重复**。
> 验证：
> ```python
> a = torch.tensor([[[[0.2745, 0.6584, 0.2775, 0.8573],
>                     [0.8993, 0.0390, 0.9268, 0.7388],
>                     [0.7179, 0.7058, 0.9156, 0.4340]],
>                    [[0.0772, 0.3565, 0.1479, 0.5331],
>                     [0.4066, 0.2318, 0.4545, 0.9737],
>                     [0.4606, 0.5159, 0.4220, 0.5786]]]])   # (1, 2, 3, 4)
> print(a @ a.transpose(2, 3))   # 一次性算出两个头各自的 3×3 结果
> ```
> 与手动 `a[0,0,:,:] @ a[0,0,:,:].T`、`a[0,1,:,:] @ a[0,1,:,:].T` **结果完全一致**。

> [!note] `out_proj` 是可选但常见的
> `MultiHeadAttention` 比 `CausalAttention` **多了一个输出投影层 `self.out_proj`**。
> 原书明确说它**并非严格必要**（详见附录 B），但**许多 LLM 架构都用它**，所以作者加上了"for completeness"。

**用法与真实模型规模**

```python
torch.manual_seed(123)
batch_size, context_length, d_in = batch.shape
d_out = 2
mha = MultiHeadAttention(d_in, d_out, context_length, 0.0, num_heads=2)
context_vecs = mha(batch)
print(context_vecs.shape)     # torch.Size([2, 6, 2])
```

> [!warning] 关键差异：Wrapper vs MultiHeadAttention 的输出维度
> - `MultiHeadAttentionWrapper`：输出 **4 维** = `d_out(2) × num_heads(2)`
> - `MultiHeadAttention`：输出 **2 维** = **直接由 `d_out` 控制**
> 这是两者最容易搞混的地方。

**真实 GPT-2 的配置（p90，必背）**

| 模型 | 参数量 | 注意力头数 | 上下文向量嵌入维度 |
|---|---|---|---|
| 最小 GPT-2 | **1.17 亿**（原文注：报告写 117M，后被更正为 **124M**） | **12** | **768** |
| 最大 GPT-2 | **15 亿** | **25** | **1,600** |

- **GPT 模型中 token 输入嵌入维度与上下文嵌入维度相同（$d_{in} = d_{out}$）**。

> [!question] 练习 3.3（p91）
> 用 `MultiHeadAttention` 初始化一个与最小 GPT-2 同规格的模块：**12 个头、768 维**、**context length = 1024**。

#### Summary（p91）

- 注意力机制把输入元素变成**增强的上下文向量表示**，其中**融入了所有输入的信息**。
- 自注意力把上下文向量算成**对输入的加权和**。
- 简化版中，注意力权重通过**点积**计算；点积 = 逐元素相乘再求和。
- **矩阵乘法**（虽非严格必需）能替代嵌套 for 循环，实现更**高效、紧凑**。
- LLM 中用的自注意力 = **scaled-dot product attention**，引入**可训练权重矩阵**产生 query / value / key 三种中间变换。
- 从左到右读写的 LLM 必须加**因果注意力掩码**防止访问未来 token。
- 除了因果掩码，还可加 **dropout 掩码**降低过拟合。
- Transformer 类 LLM 的注意力模块 = **多个因果注意力实例** = **多头注意力**。
- 实现方式有二：**堆叠多个因果注意力**；或**批量矩阵乘法**（更高效）。

> [!info] 建议复习原书图表：第 51 页 - 图 3.2（本章总纲）
> 一句话：①简化自注意力 → ②自注意力 → ③因果注意力 → ④多头注意力。
> 核心结论：**四个变体是"逐层加料"的关系，不是四种并列方案**——理解 ①，后面只是不断加约束与并行。

---

## 第三部分 GPT 架构（第 4 章）

### 第 4 章 Implementing a GPT model from scratch to generate text（p92）

> [!abstract] 本章主线
> 把第 3 章的 **多头注意力** 和其余积木拼成完整 GPT。七个积木的编码顺序（图 4.3，p96）：
> **① GPT 骨架（DummyGPTModel）→ ② **层归一化** → ③ GELU 激活 → ④ 前馈网络 → ⑤ shortcut 连接 → ⑥ Transformer block → ⑦ 最终 GPT 架构**。
> 本章对应 Stage 1 的**第 ③ 步「LLM architecture」**。

> [!tip] 本章定位
> 全书**代码密度最高**的一章。所有组件最终收敛到两个类：`TransformerBlock` 和 `GPTModel`。
> 必背配置：`GPT_CONFIG_124M`（p95）。

#### 4.1 Coding an LLM architecture（p93）

- **目标规模**：**最小 GPT-2，1.24 亿参数**（出处：Radford et al. *Language Models Are Unsupervised Multitask Learners*）。
  > [!warning] 原文矛盾（必须标注）
  > 原报告写的是 **117M**，**后来被更正为 124M**。本书用 **124M**。第 6 章还会加载 **345M / 762M / 1,542M** 三种更大的 GPT-2。
- **"parameters（参数）"** = 模型中**可训练的权重**，训练中被调整以**最小化损失函数**。
  - 例：一个 `2048 × 2048` 的权重矩阵 → **2048 × 2048 = 4,194,304 个参数**。

> [!note] 为什么选 GPT-2 而不是 GPT-3
> | 维度 | GPT-2 | GPT-3 |
> |---|---|---|
> | 权重是否公开 | ✅ **公开可用**（第 6 章会加载） | ❌ 截至写作时**未公开** |
> | 参数量 | 15 亿（最大） | **1750 亿** |
> | 硬件 | **一台笔记本就能跑** | 需要 **GPU 集群** |
> | 架构 | — | **与 GPT-2 本质相同，只是放大 + 更多数据** |
>
> Lambda Labs 估算：**在单张 V100 数据中心 GPU 上训练 GPT-3 需要 355 年**；消费级 RTX 8000 上 **665 年**。

**配置字典（p95，必背）**

```python
GPT_CONFIG_124M = {
    "vocab_size": 50257,     # 词表大小（BPE 分词器，见第 2 章）
    "context_length": 1024,  # 上下文长度（位置嵌入支持的最大输入 token 数）
    "emb_dim": 768,          # 嵌入维度：每个 token → 768 维向量
    "n_heads": 12,           # 多头注意力的头数
    "n_layers": 12,          # Transformer block 的层数
    "drop_rate": 0.1,        # dropout 强度（10% 随机丢弃隐藏单元）
    "qkv_bias": False        # 多头注意力的 Q/K/V Linear 层是否带 bias
}
```

> [!note] `qkv_bias=False` 的理由
> 先**按现代 LLM 的惯例关闭**；第 6 章加载 OpenAI 预训练 GPT-2 权重时**会重新打开**（因为原始 GPT-2 权重里带 bias）。

**Listing 4.1 占位版 GPT 骨架**

```python
import torch
import torch.nn as nn

class DummyGPTModel(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.tok_emb = nn.Embedding(cfg["vocab_size"], cfg["emb_dim"])
        self.pos_emb = nn.Embedding(cfg["context_length"], cfg["emb_dim"])
        self.drop_emb = nn.Dropout(cfg["drop_rate"])
        self.trf_blocks = nn.Sequential(
            *[DummyTransformerBlock(cfg)
              for _ in range(cfg["n_layers"])]
        )
        self.final_norm = DummyLayerNorm(cfg["emb_dim"])
        self.out_head = nn.Linear(
            cfg["emb_dim"], cfg["vocab_size"], bias=False
        )

    def forward(self, in_idx):
        batch_size, seq_len = in_idx.shape
        tok_embeds = self.tok_emb(in_idx)
        pos_embeds = self.pos_emb(
            torch.arange(seq_len, device=in_idx.device)
        )
        x = tok_embeds + pos_embeds
        x = self.drop_emb(x)
        x = self.trf_blocks(x)
        x = self.final_norm(x)
        logits = self.out_head(x)
        return logits

class DummyTransformerBlock(nn.Module):
    def __init__(self, cfg):
        super().__init__()
    def forward(self, x):
        return x                      # 什么都不做，直接返回输入

class DummyLayerNorm(nn.Module):
    def __init__(self, normalized_shape, eps=1e-5):
        super().__init__()
    def forward(self, x):
        return x
```

**数据流实测**

```python
import tiktoken
tokenizer = tiktoken.get_encoding("gpt2")
batch = []
txt1 = "Every effort moves you"
txt2 = "Every day holds a"
batch.append(torch.tensor(tokenizer.encode(txt1)))
batch.append(torch.tensor(tokenizer.encode(txt2)))
batch = torch.stack(batch, dim=0)
# tensor([[6109,  3626,  6100,   345],
#         [6109,  1110,  6622,   257]])

torch.manual_seed(123)
model = DummyGPTModel(GPT_CONFIG_124M)
logits = model(batch)
print("Output shape:", logits.shape)   # torch.Size([2, 4, 50257])
```

| 输出维度 | 含义 |
|---|---|
| `2` | 两个文本样本 |
| `4` | 每个样本 4 个 token |
| `50,257` | **每个 token 一个 50,257 维向量 = 词表大小** |

> [!note] 为什么输出是 50,257 维
> 每个维度对应词表里的**一个唯一 token**。后处理时把这 50,257 维向量**转回 token ID**，再解码成词。
> 术语：模型输出通常叫 **logits**。

> [!info] 建议复习原书图表：第 98 页 - 图 4.4
> 一句话：输入 4 个 token → 输出 4 个 768 维向量 → 经 `out_head` 变成 4 个 50,257 维 logits。
> 核心结论：**输入 token 数 = 输出 token 数**，因此**第一个 token（"Every"）不会出现在输出里**——模型的任务是预测"下一个"词（目标是 `forward`）。

#### 4.2 Normalizing activations with **层归一化**（p99）

**动机**：深层网络训练会遇到**梯度消失 / 梯度爆炸** → 训练动态不稳定 → 难以找到最小化损失的参数。

**核心思想**：把神经网络层的**激活（输出）**调整成**均值 0、方差 1（unit variance）**。这能**加速收敛到有效权重**，保证训练**一致、可靠**。

- **在 GPT-2 与现代 Transformer 中，层归一化通常用在**：
  ① **多头注意力模块之前**；② **多头注意力模块之后**；③ **最终输出层之前**（即 `final_norm`）。

```python
torch.manual_seed(123)
batch_example = torch.randn(2, 5)                    # 2 个样本，每个 5 个特征
layer = nn.Sequential(nn.Linear(5, 6), nn.ReLU())    # 5 输入 6 输出 + ReLU
out = layer(batch_example)
# tensor([[0.2260, 0.3470, 0.0000, 0.2216, 0.0000, 0.0000],
#         [0.2133, 0.2394, 0.0000, 0.5198, 0.3297, 0.0000]])
```

> [!note] ReLU 是什么（本书在此处补的背景）
> **ReLU（rectified linear unit）** 把**负值阈值化为 0**，保证层只输出非负值——这就解释了为什么上面输出里没有负数。
> **GPT 里后面会用更高级的激活函数（GELU）替代它**。

```python
mean = out.mean(dim=-1, keepdim=True)   # [[0.1324], [0.2170]]
var  = out.var(dim=-1, keepdim=True)    # [[0.0231], [0.0398]]
out_norm = (out - mean) / torch.sqrt(var)
# tensor([[ 0.6159,  1.4126, -0.8719,  0.5872, -0.8719, -0.8719],
#         [-0.0189,  0.1121, -1.0876,  1.5173,  0.5647, -1.0876]])
# 新均值 ≈ 0（-5.9605e-08），新方差 = 1
```

> [!note] `dim` 与 `keepdim`（图 4.6，p101）
> | 参数 | 说明 |
> |---|---|
> | `dim=-1` | 对**最后一个维度**计算。二维张量下等价于 `dim=1`（**按列算，每行一个统计量**）；`dim=0` 则是**按行算，每列一个统计量** |
> | `keepdim=True` | 保持输出维度数不变：`[[0.1324], [0.2170]]`（2×1）而不是 `[0.1324, 0.2170]`（一维向量） |
>
> **好处**：GPT 里张量是三维 `[batch_size, num_tokens, embedding_size]`，用 `dim=-1` **就不需要从 `dim=1` 改成 `dim=2`**，代码更通用。

> [!warning] 数值精度提示
> 归一化后均值是 `-5.9605e-08`（= $-5.9605 \times 10^{-8}$）而不是精确 0 —— 这是**计算机有限精度累加的数值误差**。
> 用 `torch.set_printoptions(sci_mode=False)` 可以关掉科学计数法，打印更好读。

**Listing 4.2 层归一化类**

```python
class LayerNorm(nn.Module):
    def __init__(self, emb_dim):
        super().__init__()
        self.eps = 1e-5
        self.scale = nn.Parameter(torch.ones(emb_dim))    # 可训练缩放
        self.shift = nn.Parameter(torch.zeros(emb_dim))   # 可训练平移

    def forward(self, x):
        mean = x.mean(dim=-1, keepdim=True)
        var = x.var(dim=-1, keepdim=True, unbiased=False)
        norm_x = (x - mean) / torch.sqrt(var + self.eps)
        return self.scale * norm_x + self.shift
```

$$\text{LayerNorm}(x)=\gamma\odot\frac{x-\mu}{\sqrt{\sigma^2+\varepsilon}}+\beta$$

其中 $\mu,\sigma^2$ 沿**最后一维（嵌入维）**计算，$\gamma$（scale）与 $\beta$（shift）是**与输入同维的可训练参数**。

| 组件 | 作用 |
|---|---|
| `eps = 1e-5` | 小常数，加到方差上**防止除零** |
| `scale` / `shift` | 可训练参数；若"这样做能提升训练任务表现"，LLM **会自动在训练中调整**它们 |

> [!warning] `unbiased=False`（有偏方差）—— 一个刻意的兼容决策
> 计算方差时**除以 $n$ 而不是 $n-1$**，即**不施加 Bessel 校正**，得到**有偏估计（biased estimate）**。
> 为什么：① LLM 的嵌入维度 $n$ **非常大**，$n$ 与 $n-1$ 的差异**实际上可忽略**；② **与 GPT-2 的归一化层兼容**（原始 GPT-2 用 TensorFlow 实现，这是 TensorFlow 的默认行为）；③ 保证第 6 章**加载预训练权重时能对齐**。

> [!note] **层归一化** vs Batch Normalization
> | | 归一化维度 | 对 batch size 的依赖 |
> |---|---|---|
> | **Batch Normalization** | 跨 **batch 维度** | 强依赖 |
> | **Layer Normalization** | 跨 **特征维度** | **每个输入独立归一化 → 与 batch size 无关** |
>
> 结论：LLM 训练/推理的 batch size 常受硬件或使用场景限制，层归一化**更灵活、更稳定**，尤其利于**分布式训练**与**资源受限环境部署**。

> [!info] 建议复习原书图表：第 100 页 - 图 4.5
> 一句话：6 个层输出（激活）从"均值 0.13 / 方差 0.39"被归一化到"均值 0 / 方差 1"。
> 核心结论：**归一化后激活里出现了负值**——这正是"零中心化"的直接结果，也是后续层能学到更丰富表达的前提。

#### 4.3 Implementing a feed forward network with GELU activations（p105）

**为什么不用 ReLU**：LLM 里常用 **GELU（Gaussian error linear unit）** 和 **SwiGLU（Swish-gated linear unit）**。二者**更复杂、更平滑**，分别引入**高斯**与 **sigmoid 门控线性单元**，**性能优于简单的 ReLU**。

- **GELU 精确定义**：$\text{GELU}(x)=x\cdot\Phi(x)$，$\Phi(x)$ 是**标准高斯分布的累积分布函数**。
- **实践用更便宜的近似**（**原始 GPT-2 就是用这个近似训练的**，通过曲线拟合得到）：

$$\text{GELU}(x)\approx 0.5\,x\left[1+\tanh\!\left(\sqrt{\tfrac{2}{\pi}}\,(x+0.044715\,x^{3})\right)\right]$$

```python
# Listing 4.3
class GELU(nn.Module):
    def __init__(self):
        super().__init__()
    def forward(self, x):
        return 0.5 * x * (1 + torch.tanh(
            torch.sqrt(torch.tensor(2.0 / torch.pi)) *
            (x + 0.044715 * torch.pow(x, 3))
        ))
```

**GELU vs ReLU（图 4.8，p106）**

| | ReLU | GELU |
|---|---|---|
| 形状 | **分段线性**，负输入输出 0 | **平滑非线性**，近似 ReLU |
| 负值梯度 | 恒为 0 | **几乎所有负值都有非零梯度**（约 $x=-0.75$ 除外） |
| $x=0$ 处 | **有尖角（sharp corner）** | 平滑 |
| 优化性质 | 深层/复杂架构下**更难优化** | **更优**，允许对参数做更细微的调整 |
| 负值输出 | 一律 0 | **允许小的非零输出** → 收到负输入的神经元**仍能以较小程度参与学习** |

**Listing 4.4 前馈网络**

```python
class FeedForward(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.layers = nn.Sequential(
            nn.Linear(cfg["emb_dim"], 4 * cfg["emb_dim"]),   # 768 → 3072
            GELU(),
            nn.Linear(4 * cfg["emb_dim"], cfg["emb_dim"]),   # 3072 → 768
        )

    def forward(self, x):
        return self.layers(x)
```

```python
ffn = FeedForward(GPT_CONFIG_124M)
x = torch.rand(2, 3, 768)
out = ffn(x)
print(out.shape)      # torch.Size([2, 3, 768])  ← 与输入同形
```

**维度流转（图 4.9 / 4.10，p107-108）**

| 层 | 输入 → 输出 |
|---|---|
| Linear 1 | `(2, 3, 768)` → `(2, 3, 3072)`（**放大 4 倍**） |
| GELU | `(2, 3, 3072)` → `(2, 3, 3072)` |
| Linear 2 | `(2, 3, 3072)` → `(2, 3, 768)`（**缩小 4 倍**） |

> [!note] 为什么要"先扩 4 倍再缩回来"
> ① **探索更丰富的表示空间**（expansion → nonlinear → contraction）；
> ② **输入输出同维**让**多层堆叠时不需要调整维度**，架构更简单、更可扩展。
> 注意：**batch size 与 token 数可以变，但每个 token 的嵌入大小在初始化权重时就固定了**。

> [!info] 建议复习原书图表：第 106 页 - 图 4.8
> 一句话：左图 GELU 平滑曲线（负值处有小负值输出），右图 ReLU 折线（负值恒为 0、0 处有尖角）。
> 核心结论：**GELU 的平滑性 = 更好的优化性质**；这是 LLM 全线弃用 ReLU 的实证理由。

#### 4.4 Adding shortcut connections（p109）

**别名**：skip connections / residual connections。
**起源**：最早为计算机视觉的**深度网络（残差网络 ResNet）**提出，用于**缓解梯度消失**。
**梯度消失**：梯度（指导权重更新的量）在**反向传播逐层前移时不断变小**，导致**靠前的层难以有效训练**。
**做法**：把**某层的输入加到该层（或更后面的层）的输出上**，为梯度**创造一条更短的替代路径**（图 4.12，p110）。

```python
# Listing 4.5
class ExampleDeepNeuralNetwork(nn.Module):
    def __init__(self, layer_sizes, use_shortcut):
        super().__init__()
        self.use_shortcut = use_shortcut
        self.layers = nn.ModuleList([
            nn.Sequential(nn.Linear(layer_sizes[0], layer_sizes[1]), GELU()),
            nn.Sequential(nn.Linear(layer_sizes[1], layer_sizes[2]), GELU()),
            nn.Sequential(nn.Linear(layer_sizes[2], layer_sizes[3]), GELU()),
            nn.Sequential(nn.Linear(layer_sizes[3], layer_sizes[4]), GELU()),
            nn.Sequential(nn.Linear(layer_sizes[4], layer_sizes[5]), GELU())
        ])

    def forward(self, x):
        for layer in self.layers:
            layer_output = layer(x)
            if self.use_shortcut and x.shape == layer_output.shape:
                x = x + layer_output          # ← shortcut
            else:
                x = layer_output
        return x
```

```python
def print_gradients(model, x):
    output = model(x)
    target = torch.tensor([[0.]])
    loss = nn.MSELoss()
    loss = loss(output, target)
    loss.backward()
    for name, param in model.named_parameters():
        if 'weight' in name:
            print(f"{name} has gradient mean of {param.grad.abs().mean().item()}")
```

```python
layer_sizes = [3, 3, 3, 3, 3, 1]
sample_input = torch.tensor([[1., 0., -1.]])
torch.manual_seed(123)
model_without_shortcut = ExampleDeepNeuralNetwork(layer_sizes, use_shortcut=False)
print_gradients(model_without_shortcut, sample_input)
```

**对比结果（图 4.12，p110，必背）**

| 层 | **无** shortcut 的梯度均值 | **有** shortcut 的梯度均值 |
|---|---|---|
| layers.0（最靠前） | **0.0002017** | **0.2216979** |
| layers.1 | 0.0001201 | 0.2069411 |
| layers.2 | 0.0007152 | 0.3289700 |
| layers.3 | 0.0013989 | 0.2665733 |
| layers.4（最后） | **0.0050496** | **1.3258542** |

> [!warning] 结论（数量级差异）
> **无 shortcut**：从最后层（0.0050）到第一层（0.0002）**梯度一路衰减** → **梯度消失**。
> **有 shortcut**：最后层梯度仍最大（1.33），但**向前传播时梯度值稳定下来，不会衰减到极小**。
> 记忆锚点：**差了约 1000 倍（0.0002 vs 0.22）**。shortcut 是 LLM 这种超深模型能被训练起来的核心前提。

> [!note] `.backward()` 的意义
> PyTorch 的 `.backward()` **自动算出损失对各层的梯度**，不需要自己写梯度数学 —— 这让深度神经网络变得可用。
> 不熟悉梯度/训练的读者：见附录 A 的 **A.4 与 A.7**。

#### 4.5 Connecting attention and linear layers in a transformer block（p113）

**Transformer block** 是 GPT 与其他 LLM 架构的**基本构造块**。在 124M 的 GPT-2 里**重复 12 次**。
它组合了：**多头注意力**（带掩码）、**层归一化**、dropout、前馈层、GELU 激活。

**分工**（重要）：
- **多头注意力**里的自注意力 → **识别并分析输入序列中元素之间的关系**。
- **前馈网络** → **在每个位置上单独修改数据**。
- 两者都不改变向量维度（768 维进、768 维出）。

```python
# Listing 4.6
from chapter03 import MultiHeadAttention

class TransformerBlock(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.att = MultiHeadAttention(
            d_in=cfg["emb_dim"],
            d_out=cfg["emb_dim"],
            context_length=cfg["context_length"],
            num_heads=cfg["n_heads"],
            dropout=cfg["drop_rate"],
            qkv_bias=cfg["qkv_bias"])
        self.ff = FeedForward(cfg)
        self.norm1 = LayerNorm(cfg["emb_dim"])
        self.norm2 = LayerNorm(cfg["emb_dim"])
        self.drop_shortcut = nn.Dropout(cfg["drop_rate"])

    def forward(self, x):
        shortcut = x                    # ① 存下注意力子层的输入
        x = self.norm1(x)               # Pre-LayerNorm
        x = self.att(x)
        x = self.drop_shortcut(x)
        x = x + shortcut                # ② 加回原输入

        shortcut = x                    # ③ 存下前馈子层的输入
        x = self.norm2(x)
        x = self.ff(x)
        x = self.drop_shortcut(x)
        x = x + shortcut                # ④ 加回原输入
        return x
```

```python
torch.manual_seed(123)
x = torch.rand(2, 4, 768)
block = TransformerBlock(GPT_CONFIG_124M)
output = block(x)
# Input shape: torch.Size([2, 4, 768])
# Output shape: torch.Size([2, 4, 768])
```

> [!warning] 重要考点：Pre-LayerNorm vs Post-LayerNorm
> | 方案 | 归一化位置 | 评价 |
> |---|---|---|
> | **Pre-LayerNorm**（本书用） | 在**自注意力 / 前馈网络之前** | 本书采用 |
> | **Post-LayerNorm** | 在**自注意力 / 前馈网络之后**（如原始 Transformer） | **常常导致更差的训练动态** |
>
> 注意：这与《图解大模型》等书里"归一化放在残差之后（post-LN）还是之前（pre-LN）决定训练稳定性"的说法一致，只是本书明确的结论是 **pre-LN 更好**。

> [!note] 形状不变是"设计"而非巧合
> Transformer block **保持输入输出维度一致**，这不是偶然：
> ① 让**每个输出向量直接对应一个输入向量，保持一一对应**，适用于各种 seq2seq 任务；
> ② 虽然**物理维度不变，但内容被重新编码，融入了整个输入序列的上下文信息**（即输出是上下文向量，见第 3 章）。
> 所以才能**无脑堆叠 12 层 / 48 层**。

> [!info] 建议复习原书图表：第 114 页 - 图 4.13
> 一句话：输入 4×768 张量 → 掩码多头注意力（含 LayerNorm 1 + 两处 Dropout）→ 前馈网络（含 LayerNorm 2）→ 输出 4×768。
> 核心结论：**每个子层都是"归一化 → 变换 → dropout → 加回 shortcut"四步**，两个子层结构完全对称。

#### 4.6 Coding the GPT model（p117）

**整体结构（图 4.15，p118）**：token 嵌入 + 位置嵌入 → dropout → **Transformer block × 12** → **Final LayerNorm** → 线性输出层 → 50,257 维。

- **重复次数**：124M GPT-2 = **12 次**；最大 GPT-2（1,542M）= **48 次**。

```python
# Listing 4.7
class GPTModel(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.tok_emb = nn.Embedding(cfg["vocab_size"], cfg["emb_dim"])
        self.pos_emb = nn.Embedding(cfg["context_length"], cfg["emb_dim"])
        self.drop_emb = nn.Dropout(cfg["drop_rate"])
        self.trf_blocks = nn.Sequential(
            *[TransformerBlock(cfg) for _ in range(cfg["n_layers"])])
        self.final_norm = LayerNorm(cfg["emb_dim"])
        self.out_head = nn.Linear(
            cfg["emb_dim"], cfg["vocab_size"], bias=False
        )

    def forward(self, in_idx):
        batch_size, seq_len = in_idx.shape
        tok_embeds = self.tok_emb(in_idx)
        pos_embeds = self.pos_emb(
            torch.arange(seq_len, device=in_idx.device)   # device 设置让 CPU/GPU 都能跑
        )
        x = tok_embeds + pos_embeds
        x = self.drop_emb(x)
        x = self.trf_blocks(x)
        x = self.final_norm(x)
        logits = self.out_head(x)
        return logits
```

```python
torch.manual_seed(123)
model = GPTModel(GPT_CONFIG_124M)
out = model(batch)
print(out.shape)      # torch.Size([2, 4, 50257])
```

**参数量计算（p120-122，必背三个数字）**

```python
total_params = sum(p.numel() for p in model.parameters())
print(f"Total number of parameters: {total_params:,}")
# Total number of parameters: 163,009,536   ← 1.63 亿
```

> [!warning] 为什么是 1.63 亿而不是 1.24 亿？—— **weight tying（权重绑定）**
> **原始 GPT-2 架构在输出层复用 token 嵌入层的权重**。
> ```python
> print("Token embedding layer shape:", model.tok_emb.weight.shape)   # torch.Size([50257, 768])
> print("Output layer shape:", model.out_head.weight.shape)            # torch.Size([50257, 768])
> ```
> 两者形状完全相同。减去输出层参数：
> ```python
> total_params_gpt2 = total_params - sum(p.numel() for p in model.out_head.parameters())
> # Number of trainable parameters considering weight tying: 124,412,160   ← 1.24 亿 ✅
> ```

| 口径 | 参数量 |
|---|---|
| 本书实现（嵌入层与输出层**独立**） | **163,009,536** |
| 考虑 weight tying（**复用**嵌入权重） | **124,412,160** |

> [!note] 作者的选择（重要）
> weight tying **降低内存占用与计算复杂度**；但作者的经验是：**使用独立的 token 嵌入层与输出层，训练和模型表现更好**，**现代 LLM 也是如此**。
> 所以本书 `GPTModel` **用独立层**。第 6 章加载 OpenAI 预训练权重时**会重新实现 weight tying**。

**存储需求**

```python
total_size_bytes = total_params * 4                 # float32 = 4 bytes/参数
total_size_mb = total_size_bytes / (1024 * 1024)
print(f"Total size of the model: {total_size_mb:.2f} MB")
# Total size of the model: 621.83 MB
```

> [!question] 练习 4.1（p121）
> 计算并比较**前馈模块**与**多头注意力模块**各自的参数量。

> [!question] 练习 4.2（p122）：四种 GPT-2 规格（必背）
> | 型号 | 嵌入维度 | Transformer block 数 | 注意力头数 |
> |---|---|---|---|
> | GPT-2 small | 768 | 12 | 12 |
> | **GPT-2 medium** | **1,024** | **24** | **16** |
> | **GPT-2 large** | **1,280** | **36** | **20** |
> | **GPT-2 XL** | **1,600** | **48** | **25** |
>
> 只改配置字典、不动代码即可实现；额外任务是算出每个模型的总参数量。

#### 4.7 Generating text（p122）

**生成流程五步（图 4.17，p124）**

1. 把输入文本**编码成 token ID**（此处 4 个）
2. GPT 模型返回**矩阵**：4 行（每个 token 一个向量）× 50,257 列（词表大小）
3. **取出最后一个向量**（对应"下一个要生成的 token"）
4. 用 **softmax** 把 logits 转成**概率分布**
5. 找**最大值所在索引 = token ID**，解码回文本，**拼回输入**供下一轮使用

```python
# Listing 4.8
def generate_text_simple(model, idx, max_new_tokens, context_size):
    for _ in range(max_new_tokens):
        idx_cond = idx[:, -context_size:]        # ① 裁剪到模型支持的上下文长度
        with torch.no_grad():                    # ② 不追踪梯度
            logits = model(idx_cond)
        logits = logits[:, -1, :]                # ③ 只取最后一个时间步
        probas = torch.softmax(logits, dim=-1)   # ④ (batch, vocab_size)
        idx_next = torch.argmax(probas, dim=-1, keepdim=True)   # ⑤ (batch, 1)
        idx = torch.cat((idx, idx_next), dim=1)  # ⑥ 拼回序列
    return idx
```

> [!note] softmax 其实可以省掉
> softmax 是**单调**的 —— 它**保持输入的顺序**。所以"softmax 输出中最大值的下标"与"logits 中最大值的下标"**是同一个**。
> 直接对 logits 做 `torch.argmax` **结果完全相同**。书里保留 softmax 是为了**展示完整过程、增加直觉**。
> 这种"总选最可能的 token"的策略叫 **greedy decoding（贪心解码）**。

```python
start_context = "Hello, I am"
encoded = tokenizer.encode(start_context)            # [15496, 11, 314, 716]
encoded_tensor = torch.tensor(encoded).unsqueeze(0)  # torch.Size([1, 4])

model.eval()                                         # 关闭 dropout 等随机组件
out = generate_text_simple(
    model=model, idx=encoded_tensor,
    max_new_tokens=6,
    context_size=GPT_CONFIG_124M["context_length"]
)
# Output: tensor([[15496, 11, 314, 716, 27018, 24086, 47843, 30961, 42348, 7267]])
# Output length: 10
print(tokenizer.decode(out.squeeze(0).tolist()))
# Hello, I am Featureiman Byeswickattribute argue
```

> [!warning] 关键认知：未训练的模型输出的是乱码
> 期望是 `Hello, I am a model ready to help.`，实际是 `Hello, I am Featureiman Byeswickattribute argue`。
> 原因：**模型还没训练**——目前只实现了架构并用**随机初始权重**初始化。
> 记忆锚点：**架构正确 ≠ 能生成文本；训练才是第 5 章的主题。**

> [!info] 建议复习原书图表：第 123 页 - 图 4.16 / 第 126 页 - 图 4.18
> 一句话：从 "Hello, I am" 出发，6 次迭代依次生成 a → model → ready → to → help → . ，每轮把新 token 追加进上下文。
> 核心结论：**输入上下文随迭代不断增长**，这就是自回归生成；也解释了为什么上下文窗口会被"吃掉"。

#### Summary（p127）

- **层归一化**通过**保证每层输出均值与方差一致**来**稳定训练**。
- **shortcut 连接**把某层输出**直接馈给更深的层**，**跳过一层或多层**，缓解**梯度消失**。
- **Transformer block** 是 GPT 的核心结构组件，组合了**掩码多头注意力**与**使用 GELU 的全连接前馈网络**。
- GPT 模型 = **大量重复的 transformer block**，参数量百万到十亿级。
- GPT 有 **124 / 345 / 762 / 1,542 百万**参数等规格，**同一个 `GPTModel` 类**就能全部实现。
- 文本生成能力 = **解码输出张量为人类可读文本**，即**基于给定上下文一次预测一个 token**。
- **未经训练的 GPT 生成的是不连贯文本** —— 凸显训练的重要性。

> [!question] 练习 4.3（p127）
> 把全局 `drop_rate` 改成**三处独立的 dropout 值**：① 嵌入层 ② shortcut 层 ③ 多头注意力模块。

---

## 第四部分 预训练（第 5 章）

### 第 5 章 Pretraining on unlabeled data（p128）

> [!abstract] 本章主线
> 七步（图 5.2，p130）：**① 文本生成 → ② 文本评估 → ③ 训练/验证损失 → ④ 训练函数 → ⑤ 解码策略 → ⑥ 权重保存与加载 → ⑦ 从 OpenAI 加载预训练权重**。
> 本章 = Stage 2 的全部（步骤 ④⑤⑥⑦）。

> [!tip] 本章定位
> 术语补充：**weights（权重）= 可训练参数**，也称 **weight parameters** 或 **parameters**。PyTorch 里可通过 `layer.weight` 或 `model.parameters()` 访问。

#### 5.1 Evaluating generative text models（p129）

##### 5.1.1 Using GPT to generate text（p130）

**本章的训练配置（注意与第 4 章的唯一差别）**

```python
import torch
from chapter04 import GPTModel

GPT_CONFIG_124M = {
    "vocab_size": 50257,
    "context_length": 256,     # ← 从 1024 缩短到 256
    "emb_dim": 768,
    "n_heads": 12,
    "n_layers": 12,
    "drop_rate": 0.1,
    "qkv_bias": False
}

torch.manual_seed(123)
model = GPTModel(GPT_CONFIG_124M)
model.eval()
```

> [!note] 为什么要缩短 context_length
> 原始 124M GPT-2 配的是 **1,024 token**。缩短到 **256** 是为了**降低训练的计算需求，使其能在普通笔记本上跑**。
> 训练完成后会**更新 context size 设置**并加载适配 1,024 token 的预训练权重。
> 另外：**把 dropout 设为 0 是可行且常见的**（原书旁注）。

**两个工具函数（Listing 5.1）**

```python
import tiktoken
from chapter04 import generate_text_simple

def text_to_token_ids(text, tokenizer):
    encoded = tokenizer.encode(text, allowed_special={'<|endoftext|>'})
    encoded_tensor = torch.tensor(encoded).unsqueeze(0)   # 加 batch 维度
    return encoded_tensor

def token_ids_to_text(token_ids, tokenizer):
    flat = token_ids.squeeze(0)                           # 去 batch 维度
    return tokenizer.decode(flat.tolist())

start_context = "Every effort moves you"
tokenizer = tiktoken.get_encoding("gpt2")
token_ids = generate_text_simple(
    model=model,
    idx=text_to_token_ids(start_context, tokenizer),
    max_new_tokens=10,
    context_size=GPT_CONFIG_124M["context_length"]
)
print("Output text:\n", token_ids_to_text(token_ids, tokenizer))
# Every effort moves you rentingetic wasn? refres RexMeCHicular stren
```

> [!note] 生成三步闭环（图 5.3，p131）
> **文本 →（tokenizer）token ID →（GPTModel）logits →（argmax）token ID →（tokenizer）文本**。

> [!warning] 关键转折点
> 模型产出的是乱码。要定义什么是"连贯/高质量"文本，**必须实现一种数值化的评估方法**，这样才能**在训练过程中监控并提升模型表现**。

##### 5.1.2 Calculating the text generation loss（p132）

**五步流程（图 5.4，p133）**：① 用词表把输入文本映射为 token ID → ② 用 softmax 为每个输入 token 得到**词表大小的概率行向量** → ③ 用 `argmax` 找每行最大概率的索引 → ④ 得到全部预测 token ID → ⑤ 用反向词表映射回文本。

> [!info] 建议复习原书图表：第 133 页 - 图 5.4
> 一句话：为演示用一个**仅 7 个词的小词表**；真实 `GPTModel` 用 **50,257** 词表，所以 token ID 范围是 **0~50,256** 而非 0~6。
> 核心结论：**每一步"取最大概率"就是 greedy decoding**；而训练时要比较的正是**这个概率分布与真实目标分布的差距**（即交叉熵）。

**输入与目标（再次强调"右移一位"）**

```python
inputs = torch.tensor([[16833, 3626, 6100],   # ["every effort moves",
                       [40,    1107, 588]])   #  "I really like"]

targets = torch.tensor([[3626, 6100, 345  ],  # [" effort moves you",
                        [1107, 588, 11311]])  #  " really like chocolate"]
```

> [!note] 这个"右移一位"与第 2 章的数据加载器是同一个概念 —— **教模型预测序列的下一个 token**。

**前向与解码**

```python
with torch.no_grad():                      # 还没训练，禁用梯度追踪
    logits = model(inputs)
probas = torch.softmax(logits, dim=-1)
print(probas.shape)                        # torch.Size([2, 3, 50257])

token_ids = torch.argmax(probas, dim=-1, keepdim=True)
# tensor([[[16657], [  339], [42826]],
#         [[49906], [29669], [41751]]])

print(f"Targets batch 1: {token_ids_to_text(targets[0], tokenizer)}")
print(f"Outputs batch 1: {token_ids_to_text(token_ids[0].flatten(), tokenizer)}")
# Targets batch 1:  effort moves you
# Outputs batch 1:  Armed heNetflix
```

| `probas` 维度 | 含义 |
|---|---|
| `2` | 两个输入样本（batch size） |
| `3` | 每个输入的 token 数 |
| `50,257` | 词表大小（嵌入维度） |

**为什么需要 loss（图 5.5 / 5.6，p135-136）**

- loss 度量的是**生成的 token 离正确预测（targets）有多远**。训练函数用这个信息**调整模型权重**，让生成文本更接近（理想情况下等于）目标文本。
- **训练目标**：**提高正确目标 token ID 所对应索引位置上的 softmax 概率**（图 5.6）。正确位置的概率越高，越好。

> [!note] 随机初始化的概率水平（重要基准值）
> 图 5.6 用 7 词小词表演示，随机值会**围绕 1/7 ≈ 0.14** 波动。
> 而 GPT-2 用 **50,257** 词表 → **大多数初始概率围绕 0.00002（= 1/50,257）**。
> 记住这个数字：**未训练模型的正确 token 概率 ≈ 1e-5 量级**。

**取出目标 token 对应的概率**

```python
text_idx = 0
target_probas_1 = probas[text_idx, [0, 1, 2], targets[text_idx]]
print("Text 1:", target_probas_1)
# Text 1: tensor([7.4541e-05, 3.1061e-05, 1.1563e-05])
text_idx = 1
target_probas_2 = probas[text_idx, [0, 1, 2], targets[text_idx]]
print("Text 2:", target_probas_2)
# Text 2: tensor([1.0337e-05, 5.6776e-05, 4.7559e-06])
```

**手算 loss 六步（图 5.7，p137）**

```python
# 第 4 步：取对数
log_probas = torch.log(torch.cat((target_probas_1, target_probas_2)))
# tensor([ -9.5042, -10.3796, -11.3677, -11.4798,  -9.7764, -12.2561])

# 第 5 步：求平均
avg_log_probas = torch.mean(log_probas)
# tensor(-10.7940)

# 第 6 步：取负
neg_avg_log_probas = avg_log_probas * -1
# tensor(10.7940)
```

$$\mathcal{L}=-\frac{1}{N}\sum_{i=1}^{N}\log p(\text{target}_i)$$

| 步骤 | 数值（示例） |
|---|---|
| Logits | `[[[0.1113, -0.1057, -0.3666, ...]]]` |
| → Probabilities | `[[[1.8849e-05, 1.5172e-05, 1.1687e-05, ...]]]` |
| → Target probabilities | `[7.4541e-05, 3.1061e-05, 1.1563e-05, ...]` |
| → Log probabilities | `[-9.5042, -10.3796, -11.3677, ...]` |
| → Average log probability | `-10.7940` |
| → **Negative average log probability** | **`10.7940`** |

> [!note] 为什么用对数、为什么取负
> **对数**：在数学优化中，处理概率分数的**对数**比直接处理分数更容易（作者说明这超出本书范围，详见附录 B 的一堂讲座）。
> **取负**：深度学习惯例是**不把平均对数概率推高到 0，而是把负的平均对数概率压低到 0**。
> 这个"负平均对数概率"就叫 **cross entropy loss（交叉熵损失）**。

> [!note] 反向传播与损失函数（图 5.7 旁注）
> 我们怎么最大化目标 token 的 softmax 概率？大体思路是**更新模型权重，让模型对我们想生成的 token ID 输出更高的值**，这个更新过程叫 **backpropagation（反向传播）**（详见附录 A 的 A.3–A.7）。
> 反向传播**需要一个损失函数**来计算"模型预测输出"与"真实期望输出"之间的差距。

**用 PyTorch 的 `cross_entropy`（自动完成六步）**

```python
print("Logits shape:", logits.shape)     # torch.Size([2, 3, 50257])
print("Targets shape:", targets.shape)   # torch.Size([2, 3])

logits_flat  = logits.flatten(0, 1)      # torch.Size([6, 50257])
targets_flat = targets.flatten()         # torch.Size([6])

loss = torch.nn.functional.cross_entropy(logits_flat, targets_flat)
print(loss)                              # tensor(10.7940)  ← 与手算一致
```

> [!warning] 易错点：必须先 flatten
> `cross_entropy` 要求 logits 是 `[N, C]`（N=样本数，C=类别数），targets 是 `[N]`。
> 所以要把 `[2, 3, 50257]` **沿 batch 维合并**成 `[6, 50257]`。

> [!note] Perplexity（困惑度）
> 常与交叉熵损失**并列使用**来评估语言模型。它提供**更可解释**的视角，衡量模型预测下一个 token 的**不确定性**。
> $$\text{perplexity}=\exp(\text{loss})$$
> 对上面 loss=10.7940 → `torch.exp(loss)` = **tensor(48725.8203)**。
> **解释**：模型在每一步**相当于在 48,725 个 token 之间不确定该生成哪个**（即"有效词表大小"）。
> 与 loss 一样，**越低越好**。

##### 5.1.3 Calculating the training and validation set losses（p140）

**数据**：*The Verdict*（公共领域，规避版权问题；小数据集可在普通笔记本上几分钟跑完）。
`Characters: 20479` / `Tokens: 5145`。

> [!info] 可选扩展
> 可用本书补充代码准备**更大规模数据集：Project Gutenberg 的 6 万余本公共领域图书**（详见**附录 D**）。
> 注意：p141 正文此处写"see appendix D for details"，而 p151 的 NOTE 又写"see appendix B for details"（指同一件事）。**原文指引不一致，如实标注。**

**预训练的成本参照（p141）**

| 项目 | 数值 |
|---|---|
| 模型 | Llama 2 **70 亿**参数 |
| GPU 小时 | **184,320** GPU 小时（A100） |
| 处理 token | **2 万亿** |
| AWS 8×A100 云服务器 | **约 $30/小时** |
| **总训练成本估算** | **约 $690,000**（= 184,320 ÷ 8 × $30） |

**数据集划分与加载（图 5.9，p142）**

```python
train_ratio = 0.90
split_idx = int(train_ratio * len(text_data))
train_data = text_data[:split_idx]
val_data = text_data[split_idx:]

from chapter02 import create_dataloader_v1
torch.manual_seed(123)
train_loader = create_dataloader_v1(
    train_data,
    batch_size=2,
    max_length=GPT_CONFIG_124M["context_length"],   # 256
    stride=GPT_CONFIG_124M["context_length"],       # 256
    drop_last=True,
    shuffle=True,
    num_workers=0
)
val_loader = create_dataloader_v1(
    val_data,
    batch_size=2,
    max_length=GPT_CONFIG_124M["context_length"],
    stride=GPT_CONFIG_124M["context_length"],
    drop_last=False,
    shuffle=False,
    num_workers=0
)
```

| 数据集 | 批次数 | 每批形状 |
|---|---|---|
| 训练集 | **9 批** | `torch.Size([2, 256])` × 2（x 与 y 同形） |
| 验证集 | **1 批**（只占 10%） | `torch.Size([2, 256])` |

> [!note] 图 5.9 的 `max_length=6` 只是版面示意
> 书里为了画图用了 6；**实际数据加载器用 `max_length = 256`（= LLM 支持的上下文长度）**，让 LLM 在训练时看到更长的文本。

> [!warning] 变长输入的取舍（原书 NOTE）
> 本书为了**简单与高效**，用**同等大小的 chunk** 训练。
> 但**实践中用变长输入训练 LLM 也有好处**：能让 LLM **在使用时更好地泛化到不同类型的输入**。

```python
# Listing 5.2
def calc_loss_batch(input_batch, target_batch, model, device):
    input_batch = input_batch.to(device)
    target_batch = target_batch.to(device)
    logits = model(input_batch)
    loss = torch.nn.functional.cross_entropy(
        logits.flatten(0, 1), target_batch.flatten()
    )
    return loss

def calc_loss_loader(data_loader, model, device, num_batches=None):
    total_loss = 0.
    if len(data_loader) == 0:
        return float("nan")
    elif num_batches is None:
        num_batches = len(data_loader)
    else:
        num_batches = min(num_batches, len(data_loader))
    for i, (input_batch, target_batch) in enumerate(data_loader):
        if i < num_batches:
            loss = calc_loss_batch(input_batch, target_batch, model, device)
            total_loss += loss.item()
        else:
            break
    return total_loss / num_batches
```

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)
with torch.no_grad():
    train_loss = calc_loss_loader(train_loader, model, device)
    val_loss = calc_loss_loader(val_loader, model, device)
print("Training loss:", train_loss)      # 10.98758347829183
print("Validation loss:", val_loss)      # 10.98110580444336
```

> [!note] 未训练时的基准 loss
> **Training loss ≈ 10.99，Validation loss ≈ 10.98**。
> 对照：如果模型学会了按训练/验证集原样生成 token，loss 会**趋近于 0**。

#### 5.2 Training an LLM（p146）

**典型 PyTorch 训练循环八步（图 5.11，p146）**

1. 遍历每个 epoch（**一个 epoch = 完整过一遍训练集**）
2. 遍历该 epoch 中的每个 batch（**批次数 = 训练集大小 ÷ 批大小**）
3. **重置**上一轮 batch 迭代的梯度
4. 计算当前 batch 的 loss
5. **反向传播**算梯度
6. 用梯度**更新模型权重**
7. 打印训练/验证集 loss（可选，用于跟踪）
8. 生成样本文本供人工检视（可选）

```python
# Listing 5.3
def train_model_simple(model, train_loader, val_loader,
                       optimizer, device, num_epochs,
                       eval_freq, eval_iter, start_context, tokenizer):
    train_losses, val_losses, track_tokens_seen = [], [], []
    tokens_seen, global_step = 0, -1

    for epoch in range(num_epochs):
        model.train()
        for input_batch, target_batch in train_loader:
            optimizer.zero_grad()                                   # ③ 重置梯度
            loss = calc_loss_batch(input_batch, target_batch, model, device)  # ④
            loss.backward()                                         # ⑤ 反向传播
            optimizer.step()                                        # ⑥ 更新权重
            tokens_seen += input_batch.numel()
            global_step += 1

            if global_step % eval_freq == 0:                        # ⑦ 可选评估
                train_loss, val_loss = evaluate_model(
                    model, train_loader, val_loader, device, eval_iter)
                train_losses.append(train_loss)
                val_losses.append(val_loss)
                track_tokens_seen.append(tokens_seen)
                print(f"Ep {epoch+1} (Step {global_step:06d}): "
                      f"Train loss {train_loss:.3f}, "
                      f"Val loss {val_loss:.3f}")
        generate_and_print_sample(                                  # ⑧ 生成样本
            model, tokenizer, device, start_context
        )
    return train_losses, val_losses, track_tokens_seen
```

```python
def evaluate_model(model, train_loader, val_loader, device, eval_iter):
    model.eval()                     # 关闭 dropout，保证评估稳定可复现
    with torch.no_grad():            # 评估不需要梯度，降低计算开销
        train_loss = calc_loss_loader(
            train_loader, model, device, num_batches=eval_iter)
        val_loss = calc_loss_loader(
            val_loader, model, device, num_batches=eval_iter)
    model.train()
    return train_loss, val_loss

def generate_and_print_sample(model, tokenizer, device, start_context):
    model.eval()
    context_size = model.pos_emb.weight.shape[0]
    encoded = text_to_token_ids(start_context, tokenizer).to(device)
    with torch.no_grad():
        token_ids = generate_text_simple(
            model=model, idx=encoded,
            max_new_tokens=50, context_size=context_size
        )
    decoded_text = token_ids_to_text(token_ids, tokenizer)
    print(decoded_text.replace("\n", " "))
    model.train()
```

> [!note] 为什么用 **AdamW** 而不是 Adam
> **AdamW 是 Adam 的变体，改进了 weight decay（权重衰减）方式**。weight decay 通过**惩罚较大的权重**来**最小化模型复杂度、防止过拟合**。
> 这一改进让 AdamW **正则化更有效、泛化更好**，因此**常用于训练 LLM**。

**实际训练（p149）**

```python
torch.manual_seed(123)
model = GPTModel(GPT_CONFIG_124M)
model.to(device)
optimizer = torch.optim.AdamW(
    model.parameters(),
    lr=0.0004, weight_decay=0.1
)
num_epochs = 10
train_losses, val_losses, tokens_seen = train_model_simple(
    model, train_loader, val_loader, optimizer, device,
    num_epochs=num_epochs, eval_freq=5, eval_iter=5,
    start_context="Every effort moves you", tokenizer=tokenizer
)
```

| 超参 | 值 |
|---|---|
| 优化器 | **AdamW** |
| 学习率 `lr` | **0.0004** |
| `weight_decay` | **0.1** |
| `num_epochs` | **10** |
| `eval_freq` / `eval_iter` | **5 / 5** |
| 耗时 | **MacBook Air 或同级笔记本约 5 分钟** |

**训练过程输出（必背变化轨迹）**

| Epoch / Step | Train loss | Val loss | 生成样本 |
|---|---|---|---|
| Ep 1 / Step 000000 | **9.781** | 9.933 | — |
| Ep 1 / Step 000005 | 8.111 | 8.339 | `Every effort moves you,,,,,,,,,,,,.` |
| Ep 2 / Step 000010 | 6.661 | 7.048 | — |
| Ep 2 / Step 000015 | 5.961 | 6.616 | `Every effort moves you, and, and, and, ...` |
| Ep 9 / Step 000080 | **0.541** | 6.393 | `Every effort moves you?" "Yes--quite insensible to the irony. She wanted him vindicated--and by me!" ...` |
| Ep 10 / Step 000085 | **0.391** | **6.452** | `Every effort moves you know," was one of the axioms he laid down across the Sevres and silver of an exquisitely appointed luncheon-table, ...` |

> [!warning] 关键现象：过拟合（图 5.12，p150）
> - 训练 loss 从 **9.781 → 0.391** 大幅改善；验证 loss 从 **9.933 → 6.452** 后**停滞**。
> - **前 1 个 epoch 两者都改善**（说明在学）；**第 2 个 epoch 之后两者开始分道扬镳**。
> - 结论：**训练 loss 继续下降而验证 loss 停滞 = 模型在过拟合训练数据**。
> - **验证方法**：把生成的片段（如 `quite insensible to the irony`）拿去 *The Verdict* 原文里搜 —— **能逐字搜到 = 模型在逐字记忆训练数据**。
> - 原因：数据集**非常非常小**且训练了**多个 epoch**。**通常的做法是在大得多的数据集上只训练 1 个 epoch**。

> [!tip] 复习建议
> 记住这条曲线：train↓ 而 val 平 → [[过拟合]]；这是判断 LLM 训练是否健康的通用第一指标。

#### 5.3 Decoding strategies to control randomness（p151）

- 动机：上面训练出的模型**会逐字复述训练集**；本节用解码策略**生成更原创的文本**。
- 先 `model.to("cpu")`（小模型推理不需要 GPU）并 `model.eval()`（关闭 dropout 等随机组件）。

> [!warning] greedy decoding 的确定性
> `generate_text_simple` 每步都选**概率最大**的 token → **对同一 start context，多次运行输出完全一样**。
> 这是引入 temperature / top-k 的直接动因。

##### 5.3.1 Temperature scaling（p152）

**示例小词表（9 词）与 logits**

```python
vocab = {"closer":0, "every":1, "effort":2, "forward":3, "inches":4,
         "moves":5, "pizza":6, "toward":7, "you":8}
inverse_vocab = {v: k for k, v in vocab.items()}

next_token_logits = torch.tensor(
    [4.51, 0.89, -1.90, 6.75, 1.63, -1.62, -1.89, 6.28, 1.79]
)
probas = torch.softmax(next_token_logits, dim=0)
next_token_id = torch.argmax(probas).item()
print(inverse_vocab[next_token_id])    # forward
```

**用 `multinomial` 做概率采样**

```python
torch.manual_seed(123)
next_token_id = torch.multinomial(probas, num_samples=1).item()
print(inverse_vocab[next_token_id])    # forward（仍是，但只是"多数情况下"）
```

**采样 1000 次的分布（`print_sampled_tokens`）**

```
73 x closer
0 x every
0 x effort
582 x forward      ← 最可能，但只占 58.2%
2 x inches
0 x moves
0 x pizza
343 x toward
```

> [!note] `multinomial` 的语义
> **按概率分数成比例地采样**下一个 token。即 `forward` 仍是**最可能的**，会被**大多数时候**选中，但**不是每次**。
> 换成它之后，模型有时会生成 `every effort moves you toward / inches / closer` 而不是 `forward`。

**温度缩放**

```python
def softmax_with_temperature(logits, temperature):
    scaled_logits = logits / temperature
    return torch.softmax(scaled_logits, dim=0)
```

$$\text{softmax}\!\left(\frac{\text{logits}}{T}\right)$$

| 温度 $T$ | 效果 |
|---|---|
| **$T = 1$** | **除以 1 = 不做任何缩放**，等价于原始 softmax 概率（示例中 forward 约 **60%**） |
| **$T > 1$**（如 5） | **分布更均匀（uniform）**，更多样的输出，但**更容易产生无意义文本**（示例：`every effort moves you pizza` 约 **4%**） |
| **$T < 1$**（如 0.1） | **分布更尖锐/自信（sharper / peaky）**，multinomial **几乎 100% 选最可能的 token**，**趋近 argmax 行为** |

> [!info] 建议复习原书图表：第 154 页 - 图 5.14
> 一句话：三组柱状图对比 T=1（原始）、T=0.1（极度尖锐）、T=5（接近均匀）。
> 核心结论：**温度是"多样性 ↔ 确定性"的旋钮**：调低趋近贪心，调高增加创意但增加胡说。

> [!question] 练习 5.1（p155）
> 用 `print_sampled_tokens` 打印图 5.14 中各温度下的采样频率：**pizza 各被采样多少次**？
> 思考：有没有**更快更准确**的方法来确定 pizza 被采样的频率？（答案方向：直接看 softmax 后的概率值即可，无需实际采样。）

##### 5.3.2 Top-k sampling（p155）

**问题**：单纯提高温度有时会产生**语法错误或完全无意义**的输出（如 `every effort moves you pizza`）。
**解法**：**top-k 采样** —— 把采样范围**限制在最可能的 top-k 个 token**，**屏蔽其余所有 token** 的概率分数。

```python
top_k = 3
top_logits, top_pos = torch.topk(next_token_logits, top_k)
# Top logits:     tensor([6.7500, 6.2800, 4.5100])
# Top positions:  tensor([3, 7, 0])      ← forward / toward / closer

new_logits = torch.where(
    condition=next_token_logits < top_logits[-1],   # 小于 top-3 中最小值的
    input=torch.tensor(float('-inf')),              # 置为 -inf
    other=next_token_logits                         # 其余保留原值
)
# tensor([4.5100, -inf, -inf, 6.7500, -inf, -inf, -inf, 6.2800, -inf])

topk_probas = torch.softmax(new_logits, dim=0)
# tensor([0.0615, 0.0000, 0.0000, 0.5775, 0.0000, 0.0000, 0.0000, 0.3610, 0.0000])
```

> [!note] 与第 3 章的呼应
> top-k 用 $-\infty$ 掩码的把戏，**与 3.5.1 节因果注意力里的掩码技巧是同一个**。
> 效果：非 top-k 位置的概率为 **0**，**剩余概率之和为 1**。

> [!info] 建议复习原书图表：第 156 页 - 图 5.15
> 一句话：9 个 logits → 取 top-3 → 其余置 $-\infty$ → softmax 后只剩 3 个非零概率（0.06 / 0.57 / 0.36）。
> 核心结论：**top-k 保证下一个 token 永远从 top-k 位置中采样**——既保留随机性，又把"离谱选项"（如 pizza）彻底排除。

##### 5.3.3 Modifying the text generation function（p157）

```python
# Listing 5.4
def generate(model, idx, max_new_tokens, context_size,
             temperature=0.0, top_k=None, eos_id=None):
    for _ in range(max_new_tokens):
        idx_cond = idx[:, -context_size:]
        with torch.no_grad():
            logits = model(idx_cond)
        logits = logits[:, -1, :]

        if top_k is not None:                       # ① top-k 过滤
            top_logits, _ = torch.topk(logits, top_k)
            min_val = top_logits[:, -1]
            logits = torch.where(
                logits < min_val,
                torch.tensor(float('-inf')).to(logits.device),
                logits
            )

        if temperature > 0.0:                       # ② 温度缩放 + 概率采样
            logits = logits / temperature
            probs = torch.softmax(logits, dim=-1)
            idx_next = torch.multinomial(probs, num_samples=1)
        else:                                       # ③ 否则贪心
            idx_next = torch.argmax(logits, dim=-1, keepdim=True)

        if idx_next == eos_id:                      # ④ 遇到 EOS 提前停止
            break
        idx = torch.cat((idx, idx_next), dim=1)
    return idx
```

```python
torch.manual_seed(123)
token_ids = generate(
    model=model,
    idx=text_to_token_ids("Every effort moves you", tokenizer),
    max_new_tokens=15,
    context_size=GPT_CONFIG_124M["context_length"],
    top_k=25,
    temperature=1.4
)
print("Output text:\n", token_ids_to_text(token_ids, tokenizer))
# Every effort moves you stand to work on surprise, a one of us had gone with random-
```

> [!note] 效果对比
> 加了 `top_k=25, temperature=1.4` 后，输出**不再是**训练集里被逐字记忆的那段（`"Every effort moves you know," was one of the axioms...`）。

> [!question] 练习 5.2（p158）
> 试不同的 temperature 与 top-k 设置，思考：**哪些应用需要较低的 temperature / top-k？哪些需要较高的？**
> 建议：**在第 5 章末尾加载 OpenAI 预训练权重后，回过头再做一遍这个练习**。

#### 5.4 Loading and saving model weights in PyTorch（p159）

**为什么**：预训练 LLM **时间与算力开销巨大**，必须能**保存模型**，避免每次新会话都重跑训练。

**保存 `state_dict`（推荐方式）**

```python
torch.save(model.state_dict(), "model.pth")   # state_dict = 每层 → 参数的字典
model = GPTModel(GPT_CONFIG_124M)
model.load_state_dict(torch.load("model.pth", map_location=device))
model.eval()
```

- `.pth` 只是 PyTorch 文件的**约定扩展名**，技术上**任何扩展名都行**。

> [!note] `model.eval()` 的作用
> dropout 训练时随机丢弃神经元以防过拟合；**推理时不希望丢弃任何已学到的信息**。
> `model.eval()` 切到评估模式，**禁用 dropout 层**。

**要不要同时保存 optimizer 状态？（重要）**

> [!warning] 如果要"继续预训练"，必须保存 optimizer 状态
> **自适应优化器（如 AdamW）为每个模型权重额外存储参数**，用历史数据**动态调整每个参数的学习率**。
> 不保存的话，**optimizer 会重置 → 模型可能学习不佳甚至无法正确收敛 → 丧失生成连贯文本的能力**。

```python
torch.save({
    "model_state_dict": model.state_dict(),
    "optimizer_state_dict": optimizer.state_dict(),
    },
    "model_and_optimizer.pth"
)

checkpoint = torch.load("model_and_optimizer.pth", map_location=device)
model = GPTModel(GPT_CONFIG_124M)
model.load_state_dict(checkpoint["model_state_dict"])
optimizer = torch.optim.AdamW(model.parameters(), lr=5e-4, weight_decay=0.1)
optimizer.load_state_dict(checkpoint["optimizer_state_dict"])
model.train()
```

> [!question] 练习 5.3（p159）
> `generate` 函数有哪些参数组合可以**强制确定性行为**（禁用随机采样，输出与 `generate_text_simple` 一致）？
> 答案：`temperature=0.0`（走 argmax 分支），`top_k=None` 亦可。

> [!question] 练习 5.4（p160）
> 保存权重后，在**新的 Python 会话 / Jupyter notebook** 里加载模型与优化器，用 `train_model_simple` **继续预训练 1 个 epoch**。

#### 5.5 Loading pretrained weights from OpenAI（p160）

**前提**：OpenAI **公开分享了 GPT-2 的权重**，省掉"花几万到几十万美元在大语料上重训"的麻烦。

```bash
pip install tensorflow>=2.15.0  tqdm>=4.66      # OpenAI 用 TensorFlow 存的权重；tqdm 显示下载进度
```

```python
import urllib.request
url = ("https://raw.githubusercontent.com/rasbt/"
       "LLMs-from-scratch/main/ch05/"
       "01_main-chapter-code/gpt_download.py")
filename = url.split('/')[-1]
urllib.request.urlretrieve(url, filename)

from gpt_download import download_and_load_gpt2
settings, params = download_and_load_gpt2(
    model_size="124M", models_dir="gpt2"
)
```

**下载的 7 个文件（124M 模型）**

| 文件 | 大小 |
|---|---|
| `checkpoint` | 77.0 B |
| `encoder.json` | 1.04 MB |
| `hprams.json` | 90.0 B |
| `model.ckpt.data-00000-of-00001` | **498 MB** |
| `model.ckpt.index` | 5.21 kB |
| `model.ckpt.meta` | 471 kB |
| `vocab.bpe` | 456 kB |

```python
print("Settings:", settings)
# {'n_vocab': 50257, 'n_ctx': 1024, 'n_embd': 768, 'n_head': 12, 'n_layer': 12}
print("Parameter dictionary keys:", params.keys())
# dict_keys(['blocks', 'b', 'g', 'wpe', 'wte'])
print("Token embedding weight tensor dimensions:", params["wte"].shape)
# (50257, 768)
```

**四种模型规模的差异（图 5.17，p163，必背）**

| 模型 | 参数量 | 嵌入维度 | Transformer block 数 | 注意力头数 |
|---|---|---|---|---|
| gpt2-small | **124M** | 768 | **12** | **12** |
| gpt2-medium | **355M** | 1,024 | 24 | 16 |
| gpt2-large | **774M** | 1,280 | 36 | 20 |
| gpt2-xl | **1,558M** | 1,600 | 48 | 25 |

> [!warning] 原文不一致（必须标注）
> 第 4 章（p93）与练习 4.2 把同一批模型写成 **345M / 762M / 1,542M**；**第 5 章（p163）与第 6 章写成 355M / 774M / 1,558M**。
> 两组数字都保留，**不做调和**。

```python
model_configs = {
    "gpt2-small (124M)": {"emb_dim": 768, "n_layers": 12, "n_heads": 12},
    "gpt2-medium (355M)": {"emb_dim": 1024, "n_layers": 24, "n_heads": 16},
    "gpt2-large (774M)": {"emb_dim": 1280, "n_layers": 36, "n_heads": 20},
    "gpt2-xl (1558M)": {"emb_dim": 1600, "n_layers": 48, "n_heads": 25},
}

model_name = "gpt2-small (124M)"
NEW_CONFIG = GPT_CONFIG_124M.copy()
NEW_CONFIG.update(model_configs[model_name])
NEW_CONFIG.update({"context_length": 1024})   # 训练时用的是 256，OpenAI 原版是 1024
NEW_CONFIG.update({"qkv_bias": True})         # OpenAI 用了 bias 向量

gpt = GPTModel(NEW_CONFIG)
gpt.eval()
```

> [!note] 为什么这里必须把 `qkv_bias` 改成 `True`
> OpenAI 在多头注意力的 Q/K/V 线性层里**用了 bias 向量**。现代 LLM 已不常用（**不提升建模性能，因而不必要**），但**加载预训练权重必须匹配设置**，所以打开。

**权重搬运（Listing 5.5）**

```python
def assign(left, right):
    if left.shape != right.shape:
        raise ValueError(f"Shape mismatch. Left: {left.shape}, "
                          "Right: {right.shape}")
    return torch.nn.Parameter(torch.tensor(right))

import numpy as np
def load_weights_into_gpt(gpt, params):
    gpt.pos_emb.weight = assign(gpt.pos_emb.weight, params['wpe'])
    gpt.tok_emb.weight = assign(gpt.tok_emb.weight, params['wte'])

    for b in range(len(params["blocks"])):
        q_w, k_w, v_w = np.split(
            (params["blocks"][b]["attn"]["c_attn"])["w"], 3, axis=-1)
        gpt.trf_blocks[b].att.W_query.weight = assign(
            gpt.trf_blocks[b].att.W_query.weight, q_w.T)
        gpt.trf_blocks[b].att.W_key.weight = assign(
            gpt.trf_blocks[b].att.W_key.weight, k_w.T)
        gpt.trf_blocks[b].att.W_value.weight = assign(
            gpt.trf_blocks[b].att.W_value.weight, v_w.T)
        q_b, k_b, v_b = np.split(
            (params["blocks"][b]["attn"]["c_attn"])["b"], 3, axis=-1)
        gpt.trf_blocks[b].att.W_query.bias = assign(
            gpt.trf_blocks[b].att.W_query.bias, q_b)
        gpt.trf_blocks[b].att.W_key.bias = assign(
            gpt.trf_blocks[b].att.W_key.bias, k_b)
        gpt.trf_blocks[b].att.W_value.bias = assign(
            gpt.trf_blocks[b].att.W_value.bias, v_b)
        gpt.trf_blocks[b].att.out_proj.weight = assign(
            gpt.trf_blocks[b].att.out_proj.weight,
            params["blocks"][b]["attn"]["c_proj"]["w"].T)
        gpt.trf_blocks[b].att.out_proj.bias = assign(
            gpt.trf_blocks[b].att.out_proj.bias,
            params["blocks"][b]["attn"]["c_proj"]["b"])
        gpt.trf_blocks[b].ff.layers[0].weight = assign(
            gpt.trf_blocks[b].ff.layers[0].weight,
            params["blocks"][b]["mlp"]["c_fc"]["w"].T)
        gpt.trf_blocks[b].ff.layers[0].bias = assign(
            gpt.trf_blocks[b].ff.layers[0].bias,
            params["blocks"][b]["mlp"]["c_fc"]["b"])
        gpt.trf_blocks[b].ff.layers[2].weight = assign(
            gpt.trf_blocks[b].ff.layers[2].weight,
            params["blocks"][b]["mlp"]["c_proj"]["w"].T)
        gpt.trf_blocks[b].ff.layers[2].bias = assign(
            gpt.trf_blocks[b].ff.layers[2].bias,
            params["blocks"][b]["mlp"]["c_proj"]["b"])
        gpt.trf_blocks[b].norm1.scale = assign(
            gpt.trf_blocks[b].norm1.scale, params["blocks"][b]["ln_1"]["g"])
        gpt.trf_blocks[b].norm1.shift = assign(
            gpt.trf_blocks[b].norm1.shift, params["blocks"][b]["ln_1"]["b"])
        gpt.trf_blocks[b].norm2.scale = assign(
            gpt.trf_blocks[b].norm2.scale, params["blocks"][b]["ln_2"]["g"])
        gpt.trf_blocks[b].norm2.shift = assign(
            gpt.trf_blocks[b].norm2.shift, params["blocks"][b]["ln_2"]["b"])

    gpt.final_norm.scale = assign(gpt.final_norm.scale, params["g"])
    gpt.final_norm.shift = assign(gpt.final_norm.shift, params["b"])
    gpt.out_head.weight = assign(gpt.out_head.weight, params["wte"])   # weight tying

load_weights_into_gpt(gpt, params)
gpt.to(device)
```

**OpenAI 命名 ↔ 本书命名 对照（必背）**

| OpenAI（TF） | 本书 `GPTModel` |
|---|---|
| `wpe` | `gpt.pos_emb.weight` |
| `wte` | `gpt.tok_emb.weight` |
| `blocks[b].attn.c_attn.w`（需 `np.split(...,3,axis=-1)`） | `W_query/W_key/W_value.weight`（**要 `.T`**） |
| `blocks[b].attn.c_attn.b`（需 split） | `W_query/W_key/W_value.bias` |
| `blocks[b].attn.c_proj.w` | `att.out_proj.weight`（**要 `.T`**） |
| `blocks[b].mlp.c_fc.w` | `ff.layers[0].weight`（**要 `.T`**） |
| `blocks[b].mlp.c_proj.w` | `ff.layers[2].weight`（**要 `.T`**） |
| `blocks[b].ln_1.g / b` | `norm1.scale / shift` |
| `blocks[b].ln_2.g / b` | `norm2.scale / shift` |
| `g / b`（顶层） | `final_norm.scale / shift` |
| `wte`（复用） | `out_head.weight` ← **weight tying** |

> [!warning] 两个坑
> 1. **Q/K/V 被 OpenAI 打包在一个 `c_attn` 里**，必须用 `np.split(..., 3, axis=-1)` 拆成三份。
> 2. **权重矩阵要转置**（`.T`）—— TensorFlow 与 PyTorch 的 Linear 层存储约定不同（呼应练习 3.1 的提示：`nn.Linear` 以转置形式存权重）。
> 3. **验证手段**：`assign` 会在形状不匹配时报错；另外**如果这函数写错了，得到的 GPT 无法生成连贯文本**——这是最直接的检验。

**验证加载成功**

```python
torch.manual_seed(123)
token_ids = generate(
    model=gpt,
    idx=text_to_token_ids("Every effort moves you", tokenizer).to(device),
    max_new_tokens=25,
    context_size=NEW_CONFIG["context_length"],
    top_k=50,
    temperature=1.5
)
print("Output text:\n", token_ids_to_text(token_ids, tokenizer))
# Every effort moves you toward finding an ideal new way to practice something!
# What makes us want to be on top of that?
```

> [!note] 为什么"能生成连贯文本"就说明加载对了
> 原书明确：**这个过程只要有一丁点错误，模型就会失败**。所以连贯输出 = 权重搬运无误的强证据。

#### Summary（p167-168）

- LLM 生成文本时**一次输出一个 token**。
- 默认情况下，下一个 token 是把模型输出转成概率分数后**选概率最高的那个**，即 **greedy decoding（贪心解码）**。
- 用**概率采样 + 温度缩放**可以影响生成文本的**多样性与连贯性**。
- **训练集与验证集 loss** 可用来衡量训练过程中 LLM 生成文本的质量。
- **预训练 LLM = 改变其权重以最小化训练损失**。
- LLM 训练循环是**深度学习的标准流程**：**交叉熵损失 + AdamW 优化器**。
- 在大规模语料上预训练 LLM **耗时耗资源**，所以**可以加载公开可得的权重**来替代自己预训练。

> [!question] 练习 5.5（p167）
> 计算**加载了 OpenAI 预训练权重的 GPTModel** 在 *The Verdict* 数据集上的训练/验证 loss。

> [!question] 练习 5.6（p167）
> 试试**不同规模的 GPT-2**（例如最大的 **1,558M**），把生成文本与 124M 的对比。

---

## 第五部分 微调（第 6-7 章）

### 第 6 章 Fine-tuning for classification（p169）

> [!abstract] 本章主线
> 把预训练 LLM 微调成**垃圾短信分类器**。三阶段十步（图 6.4，p172）：
> **Stage 1 数据集准备（①下载 ②预处理 ③建 data loader）→ Stage 2 模型设置（④初始化 ⑤加载预训练权重 ⑥改模型）→ Stage 3 微调与使用（⑦评估工具 ⑧微调 ⑨评估 ⑩用于新数据）**。
> 本章 = Stage 3 的**第 ⑧ 步**。

#### 6.1 Different categories of fine-tuning（p170）

| 类型 | 训练数据 | 能做什么 | 数据/算力需求 |
|---|---|---|---|
| **指令微调**（instruction fine-tuning） | 一组**带具体指令**的任务 | **处理多种任务**、理解并执行自然语言 prompt 描述的任务 | **更多数据 + 更多算力** |
| **分类微调**（classification fine-tuning） | 文本 + **类别标签**（如 spam / not spam） | **只能预测训练时见过的类别** | **更少数据 + 更少算力** |

**分类微调的其他例子**（不止 LLM 与邮件过滤）：从图像中**识别植物物种**、把新闻**归类到体育/政治/科技**、在医学影像中**区分良性与恶性肿瘤**。

> [!note] 核心权衡（图 6.3，p171）
> 分类微调后的模型**被限制在它训练时见过的类别上**：能判断 spam/not spam，**但不能对输入文本说别的**。
> 相反，**指令微调模型通常能承担更广泛的任务**。
> 一句话：**分类微调模型 = 高度专门化（specialized）；造一个专才通常比造一个通才容易**。

> [!info] 建议复习原书图表：第 170 页 - 图 6.2 / 第 171 页 - 图 6.3
> 一句话：图 6.2 上方"判断是否 spam"+下方"翻译成德语"，都是**指令 + 输入 → 输出**；图 6.3 则是**不带指令的输入 → 只能输出 spam / not spam**。
> 核心结论：**分类微调的模型"不需要在输入里再写指令"**——因为它只会被问这一个问题。

#### 6.2 Preparing the dataset（p172）

**数据集**：UCI 的 **SMS Spam Collection**（短信；同样的步骤也适用于邮件分类，附录 B 有邮件数据集链接）。
`https://archive.ics.uci.edu/static/public/228/sms+spam+collection.zip`

```python
# Listing 6.1
import urllib.request
import zipfile
import os
from pathlib import Path

url = "https://archive.ics.uci.edu/static/public/228/sms+spam+collection.zip"
zip_path = "sms_spam_collection.zip"
extracted_path = "sms_spam_collection"
data_file_path = Path(extracted_path) / "SMSSpamCollection.tsv"

def download_and_unzip_spam_data(url, zip_path, extracted_path, data_file_path):
    if data_file_path.exists():
        print(f"{data_file_path} already exists. Skipping download and extraction.")
        return
    with urllib.request.urlopen(url) as response:
        with open(zip_path, "wb") as out_file:
            out_file.write(response.read())
    with zipfile.ZipFile(zip_path, "r") as zip_ref:
        zip_ref.extractall(extracted_path)
    original_file_path = Path(extracted_path) / "SMSSpamCollection"
    os.rename(original_file_path, data_file_path)
    print(f"File downloaded and saved as {data_file_path}")

download_and_unzip_spam_data(url, zip_path, extracted_path, data_file_path)

import pandas as pd
df = pd.read_csv(data_file_path, sep="\t", header=None, names=["Label", "Text"])
print(df["Label"].value_counts())
# ham     4825
# spam     747
```

**类别不平衡处理：欠采样（undersampling）**

```python
# Listing 6.2
def create_balanced_dataset(df):
    num_spam = df[df["Label"] == "spam"].shape[0]
    ham_subset = df[df["Label"] == "ham"].sample(num_spam, random_state=123)
    balanced_df = pd.concat([ham_subset, df[df["Label"] == "spam"]])
    return balanced_df

balanced_df = create_balanced_dataset(df)
print(balanced_df["Label"].value_counts())
# ham     747
# spam    747

balanced_df["Label"] = balanced_df["Label"].map({"ham": 0, "spam": 1})
```

| 阶段 | ham | spam |
|---|---|---|
| 原始 | **4,825** | **747** |
| 欠采样后 | 747 | 747 |

> [!note] 为什么要欠采样
> 为了**简单**，且**偏好小数据集**（能让 LLM 微调更快）。处理类别不平衡还有其他方法，**超出本书范围**，详见附录 B。

> [!note] 标签转整数
> `"ham" → 0`，`"spam" → 1`。过程类似"文本转 token ID"，但**只有 2 个 ID**，而不是 GPT 的 5 万多个词表。

**数据集划分（Listing 6.3）**

```python
def random_split(df, train_frac, validation_frac):
    df = df.sample(frac=1, random_state=123).reset_index(drop=True)
    train_end = int(len(df) * train_frac)
    validation_end = train_end + int(len(df) * validation_frac)
    train_df = df[:train_end]
    validation_df = df[train_end:validation_end]
    test_df = df[validation_end:]
    return train_df, validation_df, test_df

train_df, validation_df, test_df = random_split(balanced_df, 0.7, 0.1)
train_df.to_csv("train.csv", index=None)
validation_df.to_csv("validation.csv", index=None)
test_df.to_csv("test.csv", index=None)
```

| 子集 | 比例 |
|---|---|
| 训练 | **70%** |
| 验证 | **10%** |
| 测试 | **20%**（余数隐含） |

#### 6.3 Creating data loaders（p175）

**与第 2 章的区别**：短信长度**各不相同**，无法像文本 chunk 那样等长切分。两个选项：

| 选项 | 做法 | 优劣 |
|---|---|---|
| ① 截断 | 所有消息**截到最短消息的长度** | **计算更省**，但**信息损失大**（若短消息远小于平均/最长），**可能降低性能** |
| ② 填充（**本书选**） | 所有消息**补到最长消息的长度** | **保留全部内容** |

- **padding token 用 `<|endoftext|>`，其 token ID = 50256**。

```python
import tiktoken
tokenizer = tiktoken.get_encoding("gpt2")
print(tokenizer.encode("<|endoftext|>", allowed_special={"<|endoftext|>"}))
# [50256]  ✅
```

```python
# Listing 6.4
import torch
from torch.utils.data import Dataset

class SpamDataset(Dataset):
    def __init__(self, csv_file, tokenizer, max_length=None,
                 pad_token_id=50256):
        self.data = pd.read_csv(csv_file)
        self.encoded_texts = [
            tokenizer.encode(text) for text in self.data["Text"]
        ]
        if max_length is None:
            self.max_length = self._longest_encoded_length()
        else:
            self.max_length = max_length
            self.encoded_texts = [
                encoded_text[:self.max_length]
                for encoded_text in self.encoded_texts
            ]
        self.encoded_texts = [
            encoded_text + [pad_token_id] *
            (self.max_length - len(encoded_text))
            for encoded_text in self.encoded_texts
        ]

    def __getitem__(self, index):
        encoded = self.encoded_texts[index]
        label = self.data.iloc[index]["Label"]
        return (
            torch.tensor(encoded, dtype=torch.long),
            torch.tensor(label, dtype=torch.long)
        )

    def __len__(self):
        return len(self.data)

    def _longest_encoded_length(self):
        max_length = 0
        for encoded_text in self.encoded_texts:
            encoded_length = len(encoded_text)
            if encoded_length > max_length:
                max_length = encoded_length
        return max_length
```

```python
train_dataset = SpamDataset(csv_file="train.csv", max_length=None, tokenizer=tokenizer)
print(train_dataset.max_length)     # 120  ← 最长序列的 token 数
val_dataset  = SpamDataset(csv_file="validation.csv", max_length=train_dataset.max_length, tokenizer=tokenizer)
test_dataset = SpamDataset(csv_file="test.csv",      max_length=train_dataset.max_length, tokenizer=tokenizer)
```

> [!warning] 关键点：验证集/测试集必须**用训练集的最长长度**
> 超过最长训练样本的验证/测试样本会被 `encoded_text[:self.max_length]` **截断**。
> 这个截断是**可选的**：只要验证/测试集里**没有超过 1,024 token 的序列**，你也可以对它们设 `max_length=None`。

```python
# Listing 6.5
from torch.utils.data import DataLoader
num_workers = 0
batch_size = 8
torch.manual_seed(123)

train_loader = DataLoader(dataset=train_dataset, batch_size=batch_size,
                          shuffle=True, num_workers=num_workers, drop_last=True)
val_loader   = DataLoader(dataset=val_dataset,   batch_size=batch_size,
                          num_workers=num_workers, drop_last=False)
test_loader  = DataLoader(dataset=test_dataset,  batch_size=batch_size,
                          num_workers=num_workers, drop_last=False)

for input_batch, target_batch in train_loader:
    pass
print("Input batch dimensions:", input_batch.shape)   # torch.Size([8, 120])
print("Label batch dimensions", target_batch.shape)   # torch.Size([8])

print(f"{len(train_loader)} training batches")        # 130
print(f"{len(val_loader)} validation batches")        # 19
print(f"{len(test_loader)} test batches")             # 38
```

| 项 | 值 |
|---|---|
| 每批 | 8 条样本 × **120 token** |
| 标签张量 | `[8]`（每条一个类别标签，**不是下一个 token**） |
| 批次数量 | 训练 **130** / 验证 **19** / 测试 **38** |

> [!info] 建议复习原书图表：第 177 页 - 图 6.6 / 第 179 页 - 图 6.7
> 一句话：图 6.6 展示"分词 → 用 50256 补到最长"；图 6.7 展示一个 batch = 8 条 × 120 token + 长度 8 的标签数组（1=spam，0=ham）。
> 核心结论：**padding 是为了凑齐等长张量以便 batching，不是给模型的信息**——模型靠注意力掩码/padding 词元本身忽略它们（呼应 2.4 节）。

> [!question] 练习 6.1（p179）
> 把输入**填充到模型支持的最大 token 数（1,024）**，观察它对预测性能的影响。

#### 6.4 Initializing a model with pretrained weights（p181）

```python
# Listing 6.6
CHOOSE_MODEL = "gpt2-small (124M)"
INPUT_PROMPT = "Every effort moves"

BASE_CONFIG = {
    "vocab_size": 50257,
    "context_length": 1024,
    "drop_rate": 0.0,          # ← 微调时关掉 dropout
    "qkv_bias": True
}
model_configs = {
    "gpt2-small (124M)": {"emb_dim": 768, "n_layers": 12, "n_heads": 12},
    "gpt2-medium (355M)": {"emb_dim": 1024, "n_layers": 24, "n_heads": 16},
    "gpt2-large (774M)": {"emb_dim": 1280, "n_layers": 36, "n_heads": 20},
    "gpt2-xl (1558M)": {"emb_dim": 1600, "n_layers": 48, "n_heads": 25},
}
BASE_CONFIG.update(model_configs[CHOOSE_MODEL])

from gpt_download import download_and_load_gpt2
from chapter05 import GPTModel, load_weights_into_gpt

model_size = CHOOSE_MODEL.split(" ")[-1].lstrip("(").rstrip(")")
settings, params = download_and_load_gpt2(model_size=model_size, models_dir="gpt2")

model = GPTModel(BASE_CONFIG)
load_weights_into_gpt(model, params)
model.eval()
```

** sanity check：先确认能生成连贯文本**

```python
from chapter04 import generate_text_simple
from chapter05 import text_to_token_ids, token_ids_to_text

text_1 = "Every effort moves you"
token_ids = generate_text_simple(
    model=model, idx=text_to_token_ids(text_1, tokenizer),
    max_new_tokens=15, context_size=BASE_CONFIG["context_length"])
print(token_ids_to_text(token_ids, tokenizer))
# Every effort moves you forward.
# The first step is to understand the importance of your work
```

**再试：直接给指令让它判 spam**

```python
text_2 = (
    "Is the following text 'spam'? Answer with 'yes' or 'no':"
    " 'You are a winner you have been specially"
    " selected to receive $1000 cash or a $2000 award.'"
)
# 输出：
# Is the following text 'spam'? Answer with 'yes' or 'no': 'You are a winner
# you have been specially selected to receive $1000 cash or a $2000 award.'
# The following text 'spam'? Answer with 'yes' or 'no': 'You are a winner
```

> [!warning] 关键结论
> 模型**明显跟不上指令**。这是**预期内的**——它**只做了预训练，没有做指令微调**。
> 这正是本章和第 7 章存在的理由（第 7 章才做 **指令微调**）。

#### 6.5 Adding a classification head（p183）

**做法**：把原来的输出层（把隐藏表示映射到 **50,257**）**换成更小的输出层**，映射到 **2 个类别**：0（not spam）与 1（spam）。**其余模型结构不变**。

> [!note] 为什么用 2 个输出节点而不是 1 个
> 二分类技术上**可以用 1 个输出节点**，但那**需要改损失函数**（见作者文章 *Losses Learned—Optimizing Negative Log-Likelihood and Cross-Entropy in PyTorch*，`https://mng.bz/NRZ2`）。
> 所以选**更通用的做法：输出节点数 = 类别数**。三分类（科技/体育/政治）就用 3 个节点，以此类推。

```python
# 先冻结整个模型
for param in model.parameters():
    param.requires_grad = False

# 再替换输出层
torch.manual_seed(123)
num_classes = 2
model.out_head = torch.nn.Linear(
    in_features=BASE_CONFIG["emb_dim"],     # = 768（gpt2-small 124M）
    out_features=num_classes                # = 2
)
```

> [!note] 只训练哪些层？（重要设计决策）
> 新加的 `model.out_head` **默认 `requires_grad=True`**，所以**它是模型里唯一会被更新的层**。
> 但作者的实验发现：**微调更多层能显著（noticeably）提升预测性能**（详见附录 B）。
> 因此本书让**输出层 + 最后的 Transformer block + final LayerNorm** 都可训练：
> ```python
> for param in model.trf_blocks[-1].parameters():
>     param.requires_grad = True
> for param in model.final_norm.parameters():
>     param.requires_grad = True
> ```
> **其余 11 个 Transformer block 与嵌入层保持冻结**（图 6.10，p187）。

> [!note] 为什么可以只微调最后几层
> 在基于神经网络的语言模型中，**较低层通常捕捉的是跨任务、跨数据集通用的基础语言结构与语义**；
> **靠近输出的层**才更贴合**细微的语言模式与任务特定特征**。
> 副作用：**只微调少量层在计算上更高效**。

> [!question] 练习 6.2（p186）
> 不只微调最后一个 Transformer block，而是**微调整个模型**，评估对预测性能的影响。

**前向验证**

```python
inputs = tokenizer.encode("Do you have time")
inputs = torch.tensor(inputs).unsqueeze(0)
# Inputs: tensor([[5211,  345,  423,  640]])     shape: torch.Size([1, 4])

with torch.no_grad():
    outputs = model(inputs)
print(outputs)
# tensor([[[-1.5854,  0.9904],
#          [-3.7235,  7.4548],
#          [-2.2661,  6.6049],
#          [-3.5983,  3.9902]]])
print(outputs.shape)                    # torch.Size([1, 4, 2])
print("Last output token:", outputs[:, -1, :])   # tensor([[-3.5983,  3.9902]])
```

| 对比 | 之前（预训练） | 现在（分类头） |
|---|---|---|
| 输出形状 | `[1, 4, 50257]` | **`[1, 4, 2]`** |
| 列数含义 | 词表大小 | **类别数** |

> [!warning] 关键设计：为什么只看**最后一个**输出 token
> 因为**因果注意力掩码**限制每个 token **只能关注自己与之前的 token**（图 6.12，p190）。
> → **序列中的最后一个 token 是唯一能访问所有前序 token 信息的 token**，它**累积的信息最多**。
> 所以分类任务只需微调/取用**最后一行**，不需要用全部 4 行。

> [!info] 建议复习原书图表：第 190 页 - 图 6.12
> 一句话：`Do / you / have / time` 的注意力矩阵中，被掩码的格子是空的；**只有最后一个 token `time` 对所有前序 token 都有注意力分数**。
> 核心结论：**因果掩码决定了"最后一个 token 是信息汇聚点"**——这是所有"取最后 hidden state 做分类"做法的根本依据。

> [!question] 练习 6.3（p190）
> 试着**微调第一个输出 token**，对比与微调最后一个 token 的预测性能差异。

#### 6.6 Calculating the classification loss and accuracy（p190）

**从输出到类别标签**（图 6.14，p191）：与预训练时一样用 **softmax + argmax**，唯一区别是**从 50,257 维变成 2 维**。

```python
probas = torch.softmax(outputs[:, -1, :], dim=-1)
label = torch.argmax(probas)
print("Class label:", label.item())     # 1 → "spam"

# softmax 可省略（最大的输出直接对应最高概率）
logits = outputs[:, -1, :]
label = torch.argmax(logits)
print("Class label:", label.item())
```

```python
# Listing 6.8
def calc_accuracy_loader(data_loader, model, device, num_batches=None):
    model.eval()
    correct_predictions, num_examples = 0, 0
    if num_batches is None:
        num_batches = len(data_loader)
    else:
        num_batches = min(num_batches, len(data_loader))
    for i, (input_batch, target_batch) in enumerate(data_loader):
        if i < num_batches:
            input_batch = input_batch.to(device)
            target_batch = target_batch.to(device)
            with torch.no_grad():
                logits = model(input_batch)[:, -1, :]      # 只取最后一个输出 token
            predicted_labels = torch.argmax(logits, dim=-1)
            num_examples += predicted_labels.shape[0]
            correct_predictions += (
                (predicted_labels == target_batch).sum().item()
            )
        else:
            break
    return correct_predictions / num_examples
```

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)
torch.manual_seed(123)
train_accuracy = calc_accuracy_loader(train_loader, model, device, num_batches=10)
val_accuracy   = calc_accuracy_loader(val_loader,   model, device, num_batches=10)
test_accuracy  = calc_accuracy_loader(test_loader,  model, device, num_batches=10)
# Training accuracy: 46.25%
# Validation accuracy: 45.00%
# Test accuracy: 48.75%
```

> [!note] 未微调时的基准
> 三个准确率都在 **46%~49%**，**接近随机猜测（本例二分类随机 = 50%）**。要提升必须微调。

**损失函数（Listing 6.9）**

```python
def calc_loss_batch(input_batch, target_batch, model, device):
    input_batch = input_batch.to(device)
    target_batch = target_batch.to(device)
    logits = model(input_batch)[:, -1, :]        # ← 与预训练的唯一差别：只取最后一个 token
    loss = torch.nn.functional.cross_entropy(logits, target_batch)
    return loss

def calc_loss_loader(data_loader, model, device, num_batches=None):
    total_loss = 0.
    if len(data_loader) == 0:
        return float("nan")
    elif num_batches is None:
        num_batches = len(data_loader)
    else:
        num_batches = min(num_batches, len(data_loader))
    for i, (input_batch, target_batch) in enumerate(data_loader):
        if i < num_batches:
            loss = calc_loss_batch(input_batch, target_batch, model, device)
            total_loss += loss.item()
        else:
            break
    return total_loss / num_batches
```

```python
with torch.no_grad():
    train_loss = calc_loss_loader(train_loader, model, device, num_batches=5)
    val_loss   = calc_loss_loader(val_loader,   model, device, num_batches=5)
    test_loss  = calc_loss_loader(test_loader,  model, device, num_batches=5)
# Training loss: 2.453
# Validation loss: 2.583
# Test loss: 2.322
```

> [!warning] 为什么用交叉熵而不是直接优化准确率
> **分类准确率不是可微函数**，无法直接作为优化目标。
> 所以用**交叉熵损失作为代理（proxy）来最大化准确率**。
> 本章 `calc_loss_batch` 与第 5 章几乎相同，**唯一调整**就是把 `model(input_batch)` 换成 `model(input_batch)[:, -1, :]`。

#### 6.7 Fine-tuning the model on supervised data（p195）

**与预训练训练循环的差别（图 6.15，p195）**

| | 预训练（5.2） | 分类微调（6.7） |
|---|---|---|
| 跟踪量 | **tokens seen** | **examples seen** |
| 每轮结束的评估 | **生成样本文本** | **计算分类准确率** |
| 其余（8 步） | 相同 | 相同 |

```python
# Listing 6.10
def train_classifier_simple(
        model, train_loader, val_loader, optimizer, device,
        num_epochs, eval_freq, eval_iter):
    train_losses, val_losses, train_accs, val_accs = [], [], [], []
    examples_seen, global_step = 0, -1
    for epoch in range(num_epochs):
        model.train()
        for input_batch, target_batch in train_loader:
            optimizer.zero_grad()
            loss = calc_loss_batch(input_batch, target_batch, model, device)
            loss.backward()
            optimizer.step()
            examples_seen += input_batch.shape[0]     # 新增：按样本计数
            global_step += 1

            if global_step % eval_freq == 0:
                train_loss, val_loss = evaluate_model(
                    model, train_loader, val_loader, device, eval_iter)
                train_losses.append(train_loss)
                val_losses.append(val_loss)
                print(f"Ep {epoch+1} (Step {global_step:06d}): "
                      f"Train loss {train_loss:.3f}, "
                      f"Val loss {val_loss:.3f}")

        train_accuracy = calc_accuracy_loader(
            train_loader, model, device, num_batches=eval_iter)
        val_accuracy = calc_accuracy_loader(
            val_loader, model, device, num_batches=eval_iter)
        print(f"Training accuracy: {train_accuracy*100:.2f}% | ", end="")
        print(f"Validation accuracy: {val_accuracy*100:.2f}%")
        train_accs.append(train_accuracy)
        val_accs.append(val_accuracy)
    return train_losses, val_losses, train_accs, val_accs, examples_seen
```

（`evaluate_model` 与第 5 章**完全相同**。）

```python
import time
start_time = time.time()
torch.manual_seed(123)
optimizer = torch.optim.AdamW(model.parameters(), lr=5e-5, weight_decay=0.1)
num_epochs = 5
train_losses, val_losses, train_accs, val_accs, examples_seen = \
    train_classifier_simple(
        model, train_loader, val_loader, optimizer, device,
        num_epochs=num_epochs, eval_freq=50, eval_iter=5
    )
end_time = time.time()
print(f"Training completed in {(end_time - start_time)/60:.2f} minutes.")
```

| 超参 | 值 |
|---|---|
| 优化器 | **AdamW** |
| 学习率 `lr` | **5e-5**（注意：预训练是 4e-4，**微调小 8 倍**） |
| `weight_decay` | 0.1 |
| `num_epochs` | **5** |
| `eval_freq` / `eval_iter` | 50 / 5 |
| 耗时 | **M3 MacBook Air 约 6 分钟；V100/A100 GPU 不到半分钟**（实测 5.65 分钟） |

**训练过程（必背轨迹）**

| Epoch / Step | Train loss | Val loss | 准确率 |
|---|---|---|---|
| Ep 1 / Step 000000 | 2.153 | 2.392 | — |
| Ep 1 / Step 000050 | 0.617 | 0.637 | — |
| Ep 1 / Step 000100 | 0.523 | 0.557 | **Train 70.00% / Val 72.50%** |
| Ep 2 / Step 000250 | 0.409 | 0.353 | **Train 82.50% / Val 85.00%** |
| Ep 3 / Step 000350 | 0.340 | 0.306 | **Train 90.00% / Val 90.00%** |
| Ep 4 / Step 000500 | 0.222 | 0.137 | **Train 100.00% / Val 97.50%** |
| Ep 5 / Step 000600 | **0.083** | **0.074** | **Train 100.00% / Val 97.50%** |

**全数据集最终评估**

```python
train_accuracy = calc_accuracy_loader(train_loader, model, device)
val_accuracy   = calc_accuracy_loader(val_loader, model, device)
test_accuracy  = calc_accuracy_loader(test_loader, model, device)
# Training accuracy: 97.21%
# Validation accuracy: 97.32%
# Test accuracy: 95.67%
```

> [!note] 结果解读（图 6.16 / 6.17，p198-199）
> - loss 曲线：**训练与验证 loss 在第一个 epoch 急剧下降，到第 5 个 epoch 逐渐稳定**；**两者之间没有明显 gap = 几乎没有过拟合**。
> - 准确率曲线：**前几个 epoch 大幅上升后趋于平台**，第 4-5 epoch 接近 **1.0**；两条线**始终贴近**。
> - 最终三者 97.21% / 97.32% / 95.67% —— **训练与测试表现几乎一致，轻微差异说明过拟合极小**。

> [!note] 为什么验证准确率通常略高于测试准确率
> 原书解释：**模型开发过程中往往会把超参调到"在验证集上表现好"**，这种调参**不一定同样有效地泛化到测试集**。
> 缩小这个 gap 的手段：**提高 `drop_rate`** 或**提高优化器的 `weight_decay`**。

> [!warning] 关于 epoch 数的建议
> **没有通用解或推荐值**；**5 通常是个不错的起点**。
> - 若**前几个 epoch 就过拟合**（看 loss 图）→ **减少 epoch**。
> - 若趋势线显示**验证 loss 还能继续改善** → **增加 epoch**。
> 本例 5 个 epoch 合理：**没有早期过拟合迹象，且验证 loss 已接近 0**。

> [!warning] 注意 `eval_iter=5` 的评估偏差
> 训练中打印的准确率**只基于 5 个 batch**（为效率），**不等于全数据集结果**。最终指标要在**不设 `eval_iter`** 的情况下重算。

#### 6.8 Using the LLM as a spam classifier（p200）

```python
# Listing 6.12
def classify_review(
        text, model, tokenizer, device, max_length=None,
        pad_token_id=50256):
    model.eval()
    input_ids = tokenizer.encode(text)
    supported_context_length = model.pos_emb.weight.shape[1]
    input_ids = input_ids[:min(max_length, supported_context_length)]  # 截断
    input_ids += [pad_token_id] * (max_length - len(input_ids))        # 填充

    input_tensor = torch.tensor(input_ids, device=device).unsqueeze(0) # 加 batch 维
    with torch.no_grad():
        logits = model(input_tensor)[:, -1, :]                         # 最后一个 token
    predicted_label = torch.argmax(logits, dim=-1).item()
    return "spam" if predicted_label == 1 else "not spam"
```

```python
text_1 = ("You are a winner you have been specially"
          " selected to receive $1000 cash or a $2000 award.")
print(classify_review(text_1, model, tokenizer, device,
                      max_length=train_dataset.max_length))   # spam ✅

text_2 = ("Hey, just wanted to check if we're still on"
          " for dinner tonight? Let me know!")
print(classify_review(text_2, model, tokenizer, device,
                      max_length=train_dataset.max_length))   # not spam ✅
```

```python
torch.save(model.state_dict(), "review_classifier.pth")
model_state_dict = torch.load("review_classifier.pth, map_location=device")
model.load_state_dict(model_state_dict)
```

> [!warning] 原文笔误（如实标注）
> 加载那行写作 `torch.load("review_classifier.pth, map_location=device")` —— **右引号位置错误**，`map_location` 被包进了文件名字符串里。
> 正确写法应为 `torch.load("review_classifier.pth", map_location=device)`。

#### Summary（p202-203）

- 微调 LLM 的不同策略：**分类微调**与**指令微调**。
- 分类微调的做法：**用小的分类层替换 LLM 的输出层**。
- spam/not spam 场景：新分类层**只有 2 个输出节点**（之前是**等于词表唯一 token 数的 50,256**）。

> [!warning] 原文数字不一致（如实标注）
> Summary 里写 **50,256**，而正文（p183、p207）一直用 **50,257**（词表大小，索引 0~50,256）。**两处并存，不做调和。**

- 与预训练"预测下一个 token"不同，**分类微调训练模型输出正确的类别标签**。
- 微调时的模型输入仍是**转成 token ID 的文本**，与预训练相同。
- **微调前要先加载预训练模型作为 base model**。
- 评估分类模型 = **计算分类准确率**（正确预测的比例/百分比）。
- **分类微调用的损失函数与预训练相同：交叉熵**。

---

### 第 7 章 Fine-tuning to follow instructions（p204）

> [!abstract] 本章主线
> 把预训练 LLM 微调成**能跟随人类指令的个人助手**。三阶段九步（图 7.3，p206）：
> **Stage 1 准备数据集（①下载与格式化 ②组 batch ③建 data loader）→ Stage 2 微调（④加载预训练 LLM ⑤指令微调 ⑥检查 loss）→ Stage 3 评估（⑦抽取响应 ⑧定性评估 ⑨打分）**。
> 本章 = Stage 3 的**第 ⑨ 步**，是**聊天机器人 / 个人助手 / 对话任务背后的主要技术**。

#### 7.1 Introduction to instruction fine-tuning（p205）

- **预训练的产物**：能**一次一词生成**，具备**文本补全**能力（给一个片段，补完句子或写段落）。
- **预训练的短板**：**在具体指令上表现挣扎**，例如 *"Fix the grammar in this text"* 或 *"Convert this text into passive voice"*。
- **本章目标**：提升 LLM **遵循此类指令并生成期望响应**的能力（图 7.2，p206）。
- 术语：本章的微调也叫 **supervised instruction fine-tuning（有监督指令微调）**。

| 指令示例（图 7.2） | 期望响应 |
|---|---|
| Convert 45 kilometers to meters. | 45 kilometers is 45000 meters. |
| Edit the following sentence to remove all passive voice: "The song was composed by the artist." | The artist composed the song. |
| Provide a synonym for "bright." | A synonym for "bright" is "radiant." |

> [!tip] 复习要点
> 第 6 章做了 **step 8（分类微调）**，本章做 **step 9（指令微调）**。两条分支同源于同一个 foundation model。

#### 7.2 Preparing a dataset for supervised instruction fine-tuning（p207）

**数据集**：**1,100 条指令-响应对**，本书专门制作；**JSON 格式，仅 204 KB**。附录 B 有其他公开指令数据集。

```python
# Listing 7.1
import json
import os
import urllib

def download_and_load_file(file_path, url):
    if not os.path.exists(file_path):
        with urllib.request.urlopen(url) as response:
            text_data = response.read().decode("utf-8")
        with open(file_path, "w", encoding="utf-8") as file:
            file.write(text_data)
    else:
        with open(file_path, "r", encoding="utf-8") as file:
            text_data = file.read()
    with open(file_path, "r") as file:
        data = json.load(file)
    return data

file_path = "instruction-data.json"
url = ("https://raw.githubusercontent.com/rasbt/LLMs-from-scratch"
       "/main/ch07/01_main-chapter-code/instruction-data.json")
data = download_and_load_file(file_path, url)
print("Number of entries:", len(data))       # 1100
```

**条目结构**

```python
print("Example entry:\n", data[50])
# {'instruction': 'Identify the correct spelling of the following word.',
#  'input': 'Ocassion',
#  'output': "The correct spelling is 'Occasion.'"}

print("Another example entry:\n", data[999])
# {'instruction': "What is an antonym of 'complicated'?",
#  'input': '',                                            ← input 字段可能为空
#  'output': "An antonym of 'complicated' is 'simple'."}
```

**两种 prompt 风格（图 7.4，p208，必背）**

| 风格 | 格式 |
|---|---|
| **Alpaca 风格**（**本书用**） | `Below is an instruction that describes a task. Write a response that appropriately completes the request.` + `### Instruction:` + `### Input:` + `### Response:` |
| **Phi-3 风格**（Microsoft） | `<\|user\|>` … `<\|assistant\|>` … |

> [!note] 为什么选 Alpaca
> **Alpaca 是最早公开详述其指令微调过程的 LLM 之一**；Alpaca 风格**最流行之一**，因为它**定义了最初的微调方法**。Phi-3 只是用来展示 prompt 风格的多样性。

```python
# Listing 7.2
def format_input(entry):
    instruction_text = (
        f"Below is an instruction that describes a task. "
        f"Write a response that appropriately completes the request."
        f"\n\n### Instruction:\n{entry['instruction']}"
    )
    input_text = (
        f"\n\n### Input:\n{entry['input']}" if entry["input"] else ""
    )
    return instruction_text + input_text
```

**实测（带 input 的 `data[50]`）**

```
Below is an instruction that describes a task. Write a response that
appropriately completes the request.
### Instruction:
Identify the correct spelling of the following word.
### Input:
Ocassion
### Response:
The correct spelling is 'Occasion.'
```

**实测（input 为空的 `data[999]`）**

```
Below is an instruction that describes a task. Write a response that
appropriately completes the request.
### Instruction:
What is an antonym of 'complicated'?
### Response:
An antonym of 'complicated' is 'simple'.
```

> [!warning] 易错点：`### Input:` 段是**可选**的
> `format_input` 在 `'input'` 字段为空时会**跳过 `### Input:` 段**。这个条件判断不能漏。

> [!question] 练习 7.1（p209）
> 用 Alpaca 风格微调后，改试 **Phi-3 风格**（图 7.4），观察**是否影响模型的响应质量**。

**数据集划分（Listing 7.3）**

```python
train_portion = int(len(data) * 0.85)                          # 85%
test_portion  = int(len(data) * 0.1)                           # 10%
val_portion   = len(data) - train_portion - test_portion        # 余下 5%
train_data = data[:train_portion]
test_data  = data[train_portion:train_portion + test_portion]
val_data   = data[train_portion + test_portion:]
```

| 子集 | 比例 | 条数 |
|---|---|---|
| 训练 | 85% | **935** |
| 测试 | 10% | **110** |
| 验证 | 5%（余数） | **55** |

> [!note] 与第 6 章划分比例不同
> 第 6 章是 **70/10/20**；第 7 章是 **85/5/10**（`val_portion` 由余数算出）。**两章比例不一致，如实并存。**

#### 7.3 Organizing data into training batches（p211）

**为什么需要自定义 collate 函数**

- 第 6 章时 batch 是 **PyTorch `DataLoader` 用默认 collate 函数**自动组起来的。
- **collate 函数**的职责：把**一组单条数据样本合并成一个 batch**，让模型能高效处理。
- **指令微调的 batching 更复杂**，必须**自己写 collate 函数**再插进 `DataLoader`。

**五步子流程（图 7.6，p212）**

| 子步 | 内容 |
|---|---|
| **2.1** | 用 **prompt 模板**格式化数据 |
| **2.2** | 用前面章节的**分词**方法 tokenize |
| **2.3** | 加 **padding token** 使样本等长 |
| **2.4** | 创建**目标 token ID** |
| **2.5** | 把 padding token **替换成 `-100` 占位符**，在损失函数中**屏蔽**它们 |

> [!warning] `-100` 占位符（本章最难的点，必背）
> 目标序列里的 **padding token 要替换成 `-100`**，这样它们**在交叉熵损失计算中被忽略**。
> 示例（图 7.6）：
> ```
> 输入 : [21106, 318, 281, 12064, 326, 8477, 257, 4876, 13, ..., 50256, 50256, 50256]
> 目标 : [318, 281, 12064, 326, 8477, 257, 4876, 13, ..., 50256, -100, -100, -100]
> ```
> 目标 = 输入**右移一位**；末尾的 padding 位置在目标里变成 **`-100`**。

**第一步：`InstructionDataset`（子步 2.1 + 2.2）**

`InstructionDataset` 类**应用 `format_input` 并预分词所有输入**，类似第 6 章的 `SpamDataset`。这两个子步在 `__init__` 构造函数里完成（图 7.7）。

```python
# Listing 7.4
import torch
from torch.utils.data import Dataset

class InstructionDataset(Dataset):
    def __init__(self, data, tokenizer):
        self.data = data
        self.encoded_texts = []
        for entry in data:
            instruction_plus_input = format_input(entry)                      # 2.1 模板
            response_text = f"\n\n### Response:\n{entry['output']}"
            full_text = instruction_plus_input + response_text
            self.encoded_texts.append(tokenizer.encode(full_text))            # 2.2 分词

    def __getitem__(self, index):
        return self.encoded_texts[index]

    def __len__(self):
        return len(self.data)
```

> [!note] 关键：把"指令 + 响应"**拼成一整段**再分词
> `full_text = 指令部分 + "\n\n### Response:\n" + output`。这样模型学到的就是"看到 `### Response:` 之后该输出什么"。

**第二步：`custom_collate_draft_1`（子步 2.3，只做 padding）**

- padding token 同样用 `<|endoftext|>`，**ID = 50256**。
- **不把 `<|endoftext|>` 字符串拼到文本上，而是直接把 50256 追加到已分词的输入后面**。
- **按 batch 内最长样本补齐**（而非全数据集最长），**不同 batch 可以有不同长度**（图 7.8，p214）→ **最小化无用 padding**。

```python
def custom_collate_draft_1(batch, pad_token_id=50256, device="cpu"):
    batch_max_length = max(len(item)+1 for item in batch)     # 最长 + 1
    inputs_lst = []
    for item in batch:
        new_item = item.copy()
        new_item += [pad_token_id]
        padded = new_item + [pad_token_id] * (batch_max_length - len(new_item))
        inputs = torch.tensor(padded[:-1])                    # 去掉最后多加的那个
        inputs_lst.append(inputs)
    inputs_tensor = torch.stack(inputs_lst).to(device)
    return inputs_tensor
```

```python
inputs_1 = [0, 1, 2, 3, 4]
inputs_2 = [5, 6]
inputs_3 = [7, 8, 9]
batch = (inputs_1, inputs_2, inputs_3)
print(custom_collate_draft_1(batch))
# tensor([[    0,     1,     2,     3,     4],
#         [    5,     6, 50256, 50256, 50256],
#         [    7,     8,     9, 50256, 50256]])
```

**第三步：`custom_collate_draft_2`（子步 2.4，加目标 token ID）**

目标 = 输入**右移一位**（图 7.10，p217），与预训练完全一致的构造。

```python
def custom_collate_draft_2(batch, pad_token_id=50256, device="cpu"):
    batch_max_length = max(len(item)+1 for item in batch)
    inputs_lst, targets_lst = [], []
    for item in batch:
        new_item = item.copy()
        new_item += [pad_token_id]
        padded = new_item + [pad_token_id] * (batch_max_length - len(new_item))
        inputs  = torch.tensor(padded[:-1])      # 截断最后一个
        targets = torch.tensor(padded[1:])       # 右移一位
        inputs_lst.append(inputs)
        targets_lst.append(targets)
    inputs_tensor  = torch.stack(inputs_lst).to(device)
    targets_tensor = torch.stack(targets_lst).to(device)
    return inputs_tensor, targets_tensor
```

```
inputs : [[    0,     1,     2,     3,     4],
          [    5,     6, 50256, 50256, 50256],
          [    7,     8,     9, 50256, 50256]]
targets: [[    1,     2,     3,     4, 50256],
          [    6, 50256, 50256, 50256, 50256],
          [    8,     9, 50256, 50256, 50256]]
```

**第四步：`custom_collate_fn`（子步 2.5，把 padding 换成 `-100`）**

```python
# Listing 7.5
def custom_collate_fn(
    batch,
    pad_token_id=50256,
    ignore_index=-100,
    allowed_max_length=None,
    device="cpu"
):
    batch_max_length = max(len(item)+1 for item in batch)
    inputs_lst, targets_lst = [], []
    for item in batch:
        new_item = item.copy()
        new_item += [pad_token_id]
        padded = (
            new_item + [pad_token_id] *
            (batch_max_length - len(new_item))
        )
        inputs  = torch.tensor(padded[:-1])
        targets = torch.tensor(padded[1:])
        mask = targets == pad_token_id
        indices = torch.nonzero(mask).squeeze()
        if indices.numel() > 1:
            targets[indices[1:]] = ignore_index      # 只保留"第一个"50256，其余换 -100
        if allowed_max_length is not None:
            inputs  = inputs[:allowed_max_length]
            targets = targets[:allowed_max_length]
        inputs_lst.append(inputs)
        targets_lst.append(targets)
    inputs_tensor  = torch.stack(inputs_lst).to(device)
    targets_tensor = torch.stack(targets_lst).to(device)
    return inputs_tensor, targets_tensor
```

```
inputs : [[    0,     1,     2,     3,     4],
          [    5,     6, 50256, 50256, 50256],
          [    7,     8,     9, 50256, 50256]]
targets: [[    1,     2,     3,     4, 50256],
          [    6, 50256,  -100,  -100,  -100],
          [    8,     9, 50256,  -100,  -100]]
```

> [!note] `-100` 为什么能被忽略？—— PyTorch 的默认行为
> `torch.nn.functional.cross_entropy(..., ignore_index=-100)` 是**默认设置**。
> 验证：
> ```python
> logits_1 = torch.tensor([[-1.0, 1.0], [-0.5, 1.5]])
> targets_1 = torch.tensor([0, 1])
> loss_1 = torch.nn.functional.cross_entropy(logits_1, targets_1)   # tensor(1.1269)
>
> logits_2 = torch.tensor([[-1.0, 1.0], [-0.5, 1.5], [-0.5, 1.5]])
> targets_2 = torch.tensor([0, 1, 1])
> loss_2 = torch.nn.functional.cross_entropy(logits_2, targets_2)   # tensor(0.7936)
>
> targets_3 = torch.tensor([0, 1, -100])
> loss_3 = torch.nn.functional.cross_entropy(logits_2, targets_3)   # tensor(1.1269)
> print("loss_1 == loss_3:", loss_1 == loss_3)                      # tensor(True) ✅
> ```
> **第三个目标被彻底忽略**，loss 与只有两个样本时**完全相同**。

> [!warning] 三个必须记住的细节
> 1. **只替换"除第一个以外的" 50256**（`targets[indices[1:]] = ignore_index`）—— **保留第一个 `<|endoftext|>`**，让 LLM **学会何时生成结束标记**，我们用它作为"响应已完成"的指示。
> 2. **`allowed_max_length`** 用于**超过 GPT-2 的 1,024 token 上下文时截断**。
> 3. **分类微调时不用操心这个** —— 因为那时**只基于最后一个输出 token** 训练。

> [!info] 建议复习原书图表：第 219 页 - 图 7.12
> 一句话：Target 1 = `[1,2,3,4,50256]` 不变；Target 2 = `[6,50256,-100,-100,-100]`；Target 3 = `[8,9,50256,-100,-100]`。
> 核心结论：**"保留第一个 EOS、屏蔽其余 padding"**——既不让 padding 污染 loss，又保留"学会停止"的信号。

**进阶：指令掩码（instruction masking，图 7.13，p222）**

- 除了屏蔽 padding，**也可以把"指令部分"对应的目标 token ID 一并屏蔽** → **交叉熵只在"生成的响应"上计算**。
- 好处：模型被训练去**专注生成准确响应，而不是背诵指令**，**有助于减少过拟合**。

> [!warning] 研究界尚无定论（原书明确说明）
> 是否掩码指令**并非普遍有益**。例如 Shi 等 2024 年的论文 *Instruction Tuning With Loss Over Instructions*（`https://arxiv.org/abs/2405.14394`）**证明了不掩码指令对 LLM 性能更有利**（详见附录 B）。
> **本书不采用掩码**，留作可选练习。

> [!question] 练习 7.2（p223）
> 完成本章、用 `InstructionDataset` 微调后，把**指令与 input token 替换成 `-100`**（即图 7.13 的指令掩码），再评估**是否对模型性能有正面影响**。

#### 7.4 Creating data loaders for an instruction dataset（p223）

**device 设置为什么放进 collate 函数**

- `custom_collate_fn` 里有 `torch.stack(inputs_lst).to(device)`，device 可以是 **`"cpu"` / `"cuda"`**，或 Mac Apple Silicon 的 **`"mps"`**。
- 以前是**在主训练循环里**把数据搬到目标 device；**把它放进 collate 函数的好处**：这个搬运**作为训练循环之外的后台进程执行**，**不会在模型训练时阻塞 GPU**。

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
# if torch.backends.mps.is_available():
#     device = torch.device("mps")
print("Device:", device)

from functools import partial
customized_collate_fn = partial(
    custom_collate_fn,
    device=device,
    allowed_max_length=1024          # 截断到 GPT-2 支持的最大上下文长度
)
```

> [!warning] 用 `mps` 会有数值差异
> 原书 NOTE：**Apple Silicon 在 PyTorch 中的支持仍是实验性的**，用 `"mps"` 可能**与本章内容产生数值差异**。

```python
# Listing 7.6
from torch.utils.data import DataLoader
num_workers = 0
batch_size = 8
torch.manual_seed(123)

train_dataset = InstructionDataset(train_data, tokenizer)
train_loader = DataLoader(
    train_dataset, batch_size=batch_size,
    collate_fn=customized_collate_fn,
    shuffle=True, drop_last=True, num_workers=num_workers)

val_dataset = InstructionDataset(val_data, tokenizer)
val_loader = DataLoader(
    val_dataset, batch_size=batch_size,
    collate_fn=customized_collate_fn,
    shuffle=False, drop_last=False, num_workers=num_workers)

test_dataset = InstructionDataset(test_data, tokenizer)
test_loader = DataLoader(
    test_dataset, batch_size=batch_size,
    collate_fn=customized_collate_fn,
    shuffle=False, drop_last=False, num_workers=num_workers)
```

```python
print("Train loader:")
for inputs, targets in train_loader:
    print(inputs.shape, targets.shape)
# torch.Size([8, 61]) torch.Size([8, 61])
# torch.Size([8, 76]) torch.Size([8, 76])
# torch.Size([8, 73]) torch.Size([8, 73])
# ...
# torch.Size([8, 74]) torch.Size([8, 74])
# torch.Size([8, 69]) torch.Size([8, 69])
```

> [!note] 关键观察
> **不同 batch 的 token 数不同**（61 / 76 / 73 / 74 / 69）—— 这正是自定义 collate 函数**按 batch 内最长补齐**的效果，也是它相对"全数据集统一补齐"的优势。

#### 7.5 Loading a pretrained LLM（p226）

**本章改用 `gpt2-medium (355M)`，不再用 `gpt2-small (124M)`**。

> [!note] 为什么换更大的模型
> **124M 模型的容量太有限，无法通过指令微调取得令人满意的结果**。
> 具体说：**更小的模型缺乏学习与保留"高质量指令跟随"所需的复杂模式与细微行为的能力**。

```python
# Listing 7.7
from gpt_download import download_and_load_gpt2
from chapter04 import GPTModel
from chapter05 import load_weights_into_gpt

BASE_CONFIG = {
    "vocab_size": 50257,
    "context_length": 1024,
    "drop_rate": 0.0,
    "qkv_bias": True
}
model_configs = {
    "gpt2-small (124M)": {"emb_dim": 768, "n_layers": 12, "n_heads": 12},
    "gpt2-medium (355M)": {"emb_dim": 1024, "n_layers": 24, "n_heads": 16},
    "gpt2-large (774M)": {"emb_dim": 1280, "n_layers": 36, "n_heads": 20},
    "gpt2-xl (1558M)": {"emb_dim": 1600, "n_layers": 48, "n_heads": 25},
}
CHOOSE_MODEL = "gpt2-medium (355M)"
BASE_CONFIG.update(model_configs[CHOOSE_MODEL])

model_size = CHOOSE_MODEL.split(" ")[-1].lstrip("(").rstrip(")")
settings, params = download_and_load_gpt2(model_size=model_size, models_dir="gpt2")

model = GPTModel(BASE_CONFIG)
load_weights_into_gpt(model, params)
model.eval()
```

**下载体量**：355M 模型约 **1.42 GB**，**大约是 small 模型所需存储空间的 3 倍**（`model.ckpt.data-00000-of-00001: 1.42G`）。

**微调前的基线测试（用 `val_data[0]`）**

```python
torch.manual_seed(123)
input_text = format_input(val_data[0])
# Below is an instruction that describes a task. Write a response that
# appropriately completes the request.
# ### Instruction:
# Convert the active sentence to passive: 'The chef cooks the meal every day.'

from chapter05 import generate, text_to_token_ids, token_ids_to_text
token_ids = generate(
    model=model,
    idx=text_to_token_ids(input_text, tokenizer),
    max_new_tokens=35,
    context_size=BASE_CONFIG["context_length"],
    eos_id=50256,
)
generated_text = token_ids_to_text(token_ids, tokenizer)

response_text = generated_text[len(input_text):].strip()     # 剥掉输入部分
print(response_text)
# ### Response:
# The chef cooks the meal every day.
# ### Instruction:
# Convert the active sentence to passive: 'The chef cooks the
```

> [!warning] 基线结论
> 预训练模型**还不能正确遵循指令**：它**确实创建了 `### Response:` 段**，但只是**重复原输入句子和部分指令**，**没有按要求把主动语态转成被动语态**。

> [!note] 为什么要 `generated_text[len(input_text):].strip()`
> `generate` 返回的是**输入 + 输出拼在一起**的文本（这对**文本补全模型**很方便，输入输出拼接成连贯可读文本）。
> 但评估具体任务时**只想要模型生成的响应** → **按输入长度切片**，再 `strip()` 去掉首尾空白。

#### 7.6 Fine-tuning the LLM on instruction data（p229）

- **损失计算与训练函数直接复用第 5 章的** `calc_loss_loader` 与 `train_model_simple`。
- 硬件受限时：把 `CHOOSE_MODEL` 从 `"gpt2-medium (355M)"` 改回 `"gpt2-small (124M)"`（见 7.5），或用云 GPU（`https://mng.bz/EOEq`）。

```python
model.to(device)
torch.manual_seed(123)
with torch.no_grad():
    train_loss = calc_loss_loader(train_loader, model, device, num_batches=5)
    val_loss   = calc_loss_loader(val_loader,   model, device, num_batches=5)
# Training loss: 3.825908660888672
# Validation loss: 3.7619335651397705
```

```python
# Listing 7.8
import time
start_time = time.time()
torch.manual_seed(123)
optimizer = torch.optim.AdamW(model.parameters(), lr=0.00005, weight_decay=0.1)
num_epochs = 2
train_losses, val_losses, tokens_seen = train_model_simple(
    model, train_loader, val_loader, optimizer, device,
    num_epochs=num_epochs, eval_freq=5, eval_iter=5,
    start_context=format_input(val_data[0]), tokenizer=tokenizer
)
end_time = time.time()
print(f"Training completed in {(end_time - start_time)/60:.2f} minutes.")
```

| 超参 | 值 |
|---|---|
| 优化器 | **AdamW** |
| 学习率 | **0.00005（= 5e-5）** |
| `weight_decay` | 0.1 |
| `num_epochs` | **2** |
| `eval_freq` / `eval_iter` | 5 / 5 |

**训练耗时参照表（p231，必背）**

| 模型 | 设备 | 2 个 epoch 的运行时间 |
|---|---|---|
| gpt2-medium (355M) | CPU（M3 MacBook Air） | **15.78 分钟** |
| gpt2-medium (355M) | GPU（NVIDIA L4） | **1.83 分钟** |
| gpt2-medium (355M) | GPU（NVIDIA A100） | **0.86 分钟** |
| gpt2-small (124M) | CPU（M3 MacBook Air） | 5.74 分钟 |
| gpt2-small (124M) | GPU（NVIDIA L4） | 0.69 分钟 |
| gpt2-small (124M) | GPU（NVIDIA A100） | 0.39 分钟 |

（本章结果 = gpt2-medium 在 **A100** 上训练；实测 `Training completed in 0.87 minutes`。）

**训练轨迹**

| Epoch / Step | Train loss | Val loss |
|---|---|---|
| 初始 | **3.826** | **3.762** |
| Ep 1 / Step 000000 | 2.637 | 2.626 |
| Ep 1 / Step 000005 | 1.174 | 1.103 |
| Ep 1 / Step 000115 | 0.520 | 0.665 |
| Ep 2 / Step 000230 | **0.300** | **0.657** |

**每个 epoch 末的生成样本**

- Ep 1 末：`### Response: The meal is prepared every day by the chef.<|endoftext|>`
- Ep 2 末：`### Response: The meal is cooked every day by the chef.<|endoftext|>`

> [!note] 结果解读（图 7.17，p233）
> - 训练与验证 loss 在**初期快速下降**（模型迅速学到有意义的模式与表示）；**进入第 2 个 epoch 后继续下降但速度变慢**（在微调已学到的表示，趋于稳定解）。
> - 模型成功把 `The chef cooks the meal every day.` 转成了被动语态。
> - **为什么只训练 2 个 epoch**：模型在这 2 个 epoch 内已表现出有效学习，**再训第 3 个 epoch 不必要，甚至可能适得其反（增加过拟合）**。

#### 7.7 Extracting and saving responses（p233）

**在留出测试集上抽取响应**

```python
torch.manual_seed(123)
for entry in test_data[:3]:
    input_text = format_input(entry)
    token_ids = generate(
        model=model,
        idx=text_to_token_ids(input_text, tokenizer).to(device),
        max_new_tokens=256,
        context_size=BASE_CONFIG["context_length"],
        eos_id=50256
    )
    generated_text = token_ids_to_text(token_ids, tokenizer)
    response_text = (
        generated_text[len(input_text):]
        .replace("### Response:", "")
        .strip()
    )
    print(input_text)
    print(f"\nCorrect response:\n>> {entry['output']}")
    print(f"\nModel response:\n>> {response_text.strip()}")
    print("-------------------------------------")
```

**前三条测试集结果**

| # | 指令 | 正确响应 | 模型响应 | 评价 |
|---|---|---|---|---|
| 1 | Rewrite the sentence using a simile. / The car is very fast. | The car is as fast as lightning. | **The car is as fast as a bullet.** | ✅ 正确 |
| 2 | What type of cloud is typically associated with thunderstorms? | The type of cloud typically associated with thunderstorms is **cumulonimbus**. | The type of cloud associated with thunderstorms is a **cumulus** cloud. | ⚠️ 接近但不完全准确 |
| 3 | Name the author of 'Pride and Prejudice.' | Jane Austen. | **The author of 'Pride and Prejudice' is Jane Austen.** | ✅ 正确 |

> [!note] 第 2 条的评判
> 模型答了 **cumulus** 而非 **cumulonimbus**。不过值得注意：**cumulus（积云）可以发展成 cumulonimbus（积雨云）**，而积雨云才会产生雷暴。所以是"接近但不准确"。

> [!warning] 关键认识：指令微调的评估**不像分类微调那样直白**
> 分类微调只需算 **spam/not spam 的正确百分比**即可。
> 而**指令微调的 LLM（如聊天机器人）在实践中通过多种方式评估**（三类，p236，必背）：

| 评估方式 | 代表 | 测什么 |
|---|---|---|
| **简答题与多选题基准** | **MMLU**（Measuring Massive Multitask Language Understanding，`https://arxiv.org/abs/2009.03300`） | 模型的**通用知识** |
| **与其他 LLM 的人类偏好对比** | **LMSYS chatbot arena**（`https://arena.lmsys.org`） | 人类主观偏好 |
| **自动化对话基准**（用另一个 LLM 如 GPT-4 来评） | **AlpacaEval**（`https://tatsu-lab.github.io/alpaca_eval/`） | 对话表现 |

> [!note] 本书的选择
> 三类都考虑是有用的；但既然我们主要关心**对话表现**而非"答多选题的能力"，**人类评估与自动化指标更相关**。
> 人类评估**耗力耗时**（例如给 1,100 条响应打分），所以本书采用**类似 AlpacaEval 的做法：用另一个 LLM 自动评估**。
> 差别：不用公开基准数据集，而**用我们自己的定制测试集** → 在本书指令数据集所代表的**预期使用场景**下做更有针对性的评估。

> [!question] 练习 7.3（p233）
> 改用斯坦福的**原始 Alpaca 数据集**（**52,002 条**，`https://mng.bz/NBnE`）微调。
> 提示：数据量约 **50 倍**，且大多数条目更长 → **强烈建议用 GPU**；**OOM 时把 `batch_size` 从 8 降到 4/2/1**，或**把 `allowed_max_length` 从 1,024 降到 512 或 256**。

**遍历整个测试集并抽取响应**

```python
from tqdm import tqdm

for i, entry in tqdm(enumerate(test_data), total=len(test_data)):
    input_text = format_input(entry)
    token_ids = generate(
        model=model,
        idx=text_to_token_ids(input_text, tokenizer).to(device),
        max_new_tokens=256,
        context_size=BASE_CONFIG["context_length"],
        eos_id=50256
    )
    generated_text = token_ids_to_text(token_ids, tokenizer)
    response_text = (
        generated_text[len(input_text):]
        .replace("### Response:", "")
        .strip()
    )
    test_data[i]["model_response"] = response_text

with open("instruction-data-with-response.json", "w") as file:
    json.dump(test_data, file, indent=4)
```

> [!note] 抽取响应的三步套路
> 1. **`format_input(entry)`** 造 Alpaca 风格 prompt（只含 `### Instruction:` / `### Input:` / `### Response:` 前两部分）
> 2. **`generate(..., eos_id=50256)`**：让模型在遇到 `<|endoftext|>` 时停，避免它"接着编下一条指令"
> 3. **切片 + 去头**：`generated_text[len(input_text):]` 砍掉 prompt，再 `.replace("### Response:", "").strip()` 去掉响应头

```python
print(test_data[0])
# {'instruction': 'Rewrite the sentence using a simile.',
#  'input': 'The car is very fast.',
#  'output': 'The car is as fast as lightning.',
#  'model_response': 'The car is as fast as a bullet.'}
```

**耗时参考**（作者实测，110 条测试样本、`max_new_tokens=256`）

| 硬件 | 耗时 | 进度条 |
|---|---|---|
| **A100 GPU** | ~1 分钟 | `100%|██████████| 110/110 [01:05<00:00, 1.68it/s]` |
| **M3 MacBook Air** | ~6 分钟 | — |

> [!tip] 为什么要先落盘再评估？
> 生成响应很贵（尤其 CPU/Mac），而**评估阶段要反复读这些响应**。写成 `instruction-data-with-response.json` 后，后续改评估逻辑（换打分 prompt、换模型）**不用重跑生成**。

**保存微调后的模型**

```python
import re

file_name = f"{re.sub(r'[ ()]', '', CHOOSE_MODEL) }-sft.pth"
torch.save(model.state_dict(), file_name)
# 载入：
# model.load_state_dict(torch.load("gpt2-medium355M-sft.pth", map_location=device))
```

> [!warning] `re.sub(r'[ ()]', '', ...)` 的作用
> `CHOOSE_MODEL = "gpt2-medium (355M)"` 里含空格和括号，直接当文件名不便 → 正则删掉 ` `、`(`、`)` → `gpt2-medium355M` → 最终文件名 **`gpt2-medium355M-sft.pth`**（`sft` = supervised fine-tuning）。
> 注意 `f"{...} }"` 里花括号与引号之间有个**多余空格**（`CHOOSE_MODEL) }-sft.pth`），这是原文写法，**不影响结果**（因为在字符串内、不在替换字段内）。

#### 7.8 Evaluating the fine-tuned LLM（p238）

> [!abstract] 本节目标
> 前面只看 3 条样本**无法规模化**。本节实现**用另一个更大的 LLM 自动打分**：Meta AI 的 **80 亿参数 Llama 3**，通过开源应用 **Ollama**（`https://ollama.com`）在本地跑。这是图 7.19 的第 9 步（Scoring the responses）。

**Ollama 是什么**

| 事实 | 说明 |
|---|---|
| 本质 | **llama.cpp**（纯 C/C++ 实现，`https://github.com/ggerganov/llama.cpp`）的**封装** |
| 能做什么 | 只在本地**跑推理（生成文本）** |
| 不能做什么 | **不支持训练 / 微调** |
| 用途 | 在笔记本上高效跑 LLM |

> [!info] 建议复习原书图表：第 239 页 - 图 7.19
> 指令微调三阶段流水线（9 步）：Stage 3 的第 8 步"抽取响应"和第 9 步"用另一个 LLM 打分"。
> **核心结论**：评估环节被拆成"先生成、后打分"两步，打分交给一个**独立的、更强的裁判模型**。

**安装与启动**

```bash
ollama serve      # 在单独终端启动服务（或在 macOS 后台运行 Ollama 应用）
ollama run llama3 # 首次运行会自动下载 4.7 GB 的 8B Llama 3
```

> [!note] 显存/内存替代方案（p241）
> `llama3`（8B 指令微调版）需 **约 16 GB RAM**。
> - 内存不足 → 换 **`phi3`**（3.8B，约 8 GB RAM）
> - 机器更强 → **`llama3:70b`**（700 亿参数）
> - 想用更强的闭源模型 → 书附了用 **OpenAI API（GPT-4）** 评估的可选 notebook：`https://mng.bz/BgEv`

> [!warning] 原文笔误
> p241 侧栏写"you can try using a smaller model, such as the 3.8-billion-parameter **phi3** model via **`ollama run llama3`**" —— 命令应是 `ollama run phi3`，写成 `llama3` 是笔误。

**Step 1：用 psutil 检查 Ollama 是否在运行**

```python
import psutil

def check_if_running(process_name):
    running = False
    for proc in psutil.process_iter(["name"]):
        if process_name in proc.info["name"]:
            running = True
            break
    return running

ollama_running = check_if_running("ollama")
if not ollama_running:
    raise RuntimeError("Ollama not running. Launch ollama before proceeding.")
print("Ollama running:", check_if_running("ollama"))
# Ollama running: True
```

**Step 2：通过 REST API 查询（Listing 7.10）**

```python
import urllib.request
import json

def query_model(prompt, model="llama3", url="http://localhost:11434/api/chat"):
    data = {
        "model": model,
        "messages": [
            {"role": "user", "content": prompt}
        ],
        "options": {          # 让输出尽量确定
            "seed": 123,
            "temperature": 0,
            "num_ctx": 2048   # 上下文窗口
        }
    }
    payload = json.dumps(data).encode("utf-8")
    request = urllib.request.Request(url, data=payload, method="POST")
    request.add_header("Content-Type", "application/json")

    response_data = ""
    with urllib.request.urlopen(request) as response:
        while True:
            line = response.readline().decode("utf-8")
            if not line:
                break
            response_json = json.loads(line)
            response_data += response_json["message"]["content"]
    return response_data
```

> [!tip] 三个"确定性"设置
> `"seed": 123` + `"temperature": 0` 是让打分可复现的关键；`"num_ctx": 2048` 决定上下文窗口大小。
> 但作者明确提示：**截至写作时 Ollama 跨操作系统并不完全确定**，同一份数据重跑分数会略有浮动 → **可靠做法是重复评估多次取平均**。

**Step 3：新会话中恢复上下文**（如果 Python 会话已关）

```python
import json
from tqdm import tqdm

file_path = "instruction-data-with-response.json"
with open(file_path, "r") as file:
    test_data = json.load(file)

def format_input(entry):
    instruction_text = (
        f"Below is an instruction that describes a task. "
        f"Write a response that appropriately completes the request."
        f"\n\n### Instruction:\n{entry['instruction']}"
    )
    input_text = (
        f"\n\n### Input:\n{entry['input']}" if entry["input"] else ""
    )
    return instruction_text + input_text
```

**Step 4：先对前 3 条试打分（会返回详细评语）**

```python
for entry in test_data[:3]:
    prompt = (
        f"Given the input `{format_input(entry)}` "
        f"and correct output `{entry['output']}`, "
        f"score the model response `{entry['model_response']}`"
        f" on a scale from 0 to 100, where 100 is the best score. "
    )
    print("\nDataset response:")
    print(">>", entry['output'])
    print("\nModel response:")
    print(">>", entry["model_response"])
    print("\nScore:")
    print(">>", query_model(prompt))
    print("\n-------------------------")
```

| # | 数据集标准答案 | 微调模型响应 | Llama 3 打分 | 判分理由摘要 |
|---|---|---|---|---|
| 1 | The car is as fast as **lightning**. | The car is as fast as a **bullet**. | **85 / 100** | 明喻用法正确、类比合理；只是"不如 lightning 那么生动" |
| 2 | ...**cumulonimbus**. | ...a **cumulus** cloud. | **40 / 100** | 现象类别对，但**具体云的类型错了**（积云 ≠ 积雨云） |
| 3 | **Jane Austen.** | The author of 'Pride and Prejudice' is **Jane Austen**. | **95 / 100** | 准确、简洁；只因"重写了问题、略显冗余"扣分 |

> [!note] 关键结论：Llama 3 会给**部分分**
> 上面第 2 条说明裁判模型**不是非黑即白**，它能承认"部分正确"再扣分 —— 这正是用 LLM 做评估相对人工二值判定的优势。

**Step 5：改成只要整数分，算全测试集均值（Listing 7.11）**

```python
def generate_model_scores(json_data, json_key, model="llama3"):
    scores = []
    for entry in tqdm(json_data, desc="Scoring entries"):
        prompt = (
            f"Given the input `{format_input(entry)}` "
            f"and correct output `{entry['output']}`, "
            f"score the model response `{entry[json_key]}`"
            f" on a scale from 0 to 100, where 100 is the best score. "
            f"Respond with the integer number only."   # 只返回整数
        )
        score = query_model(prompt, model)
        try:
            scores.append(int(score))
        except ValueError:
            print(f"Could not convert score: {score}")
            continue
    return scores

scores = generate_model_scores(test_data, "model_response")
print(f"Number of scores: {len(scores)} of {len(test_data)}")
print(f"Average score: {sum(scores)/len(scores):.2f}\n")
```

```
Scoring entries: 100%|████████████████████████| 110/110 [01:10<00:00,  1.56it/s]
Number of scores: 110 of 110
Average score: 50.32
```

> [!warning] 必须加 `try/except ValueError`
> `"Respond with the integer number only."` 只是**指令**，LLM 仍可能夹带解释文字（如 `85 out of 100`）→ `int()` 抛 `ValueError`。
> 作者的处理是**打印并跳过该条**（`continue`），所以 `len(scores)` 可能 `< len(test_data)`，要**同时打印两者**才知道覆盖率。本例恰好 110/110 全覆盖。

**参考基准（p247，必背数字）**

| 模型 | 是否微调 | 平均分 |
|---|---|---|
| **Llama 3 8B base** | ❌ 无任何微调 | **58.51** |
| **Llama 3 8B instruct** | ✅ 通用指令微调 | **82.6** |
| **本书 GPT-2 medium (355M) 指令微调后** | ✅ 本书第 7 章 | **50.32** |

> [!note] 怎么读这三个数
> 1. 我们 355M 的小模型 **50.32**，而**未经微调的 8B base 就有 58.51** —— 说明**模型容量/预训练质量的差距远大于"有没有做指令微调"**。
> 2. 同样是 8B，**instruct 比 base 高出 24 分**（58.51 → 82.6）→ **指令微调的巨大收益**在此体现。
> 3. 平均分 > 50 只是"及格线"，主要价值是**作为后续对比的 baseline**。

**继续提升模型表现的 4 条路（p247）**

1. 调**超参**：learning rate / batch size / epochs
2. **扩大并多样化**训练数据（覆盖更多主题与风格）
3. 换**不同的 prompt / 指令格式**
4. 换**更大的预训练模型**作为起点

#### 7.9 Conclusions（p247）

> [!abstract] 全书收尾
> 本章走完了 LLM 开发周期的最后一环：**实现架构 → 预训练 → 微调**（图 7.21 的三阶段九步骤总览）。

##### 7.9.1 What's next?（p247）

> [!tip] 指令微调之后还有一步（可选）：**偏好微调（preference fine-tuning）**
> 用于让模型**更好地对齐特定用户偏好**（典型方法：[[DPO]] / [[RLHF]]）。
> 书的补充仓库：`04_preference-tuning-with-dpo`（`https://mng.bz/dZwD`）。
> 其余大量 bonus 资料见仓库 README 的 **Bonus Material** 一节：`https://mng.bz/r12g`。

> [!question] 练习 7.4（p247）：用 [[LoRA]] 做参数高效指令微调
> 改本章代码，用**附录 E 的 LoRA**（低秩适配）来指令微调；**对比改动前后的训练耗时与模型表现**。

##### 7.9.2 Staying up to date in a fast-moving field（p248）

| 渠道 | 地址 |
|---|---|
| 最新论文（arXiv） | `https://arxiv.org/list/cs.LG/recent` |
| 社区 | X（原 Twitter）、Reddit，尤其 **r/LocalLLaMA** |
| 作者博客 | `https://magazine.sebastianraschka.com`、`https://sebastianraschka.com/blog/` |

##### 7.9.3 Final words（p248）

> [!note] 作者的方法论主张
> **从零亲手实现 LLM 是理解 LLM 原理最有效的方式**。
> 若要用于真实生产，推荐更成熟的工具：**Axolotl**（`https://github.com/OpenAccess-AI-Collective/axolotl`）或 **LitGPT**（`https://github.com/Lightning-AI/litgpt`，作者本人参与开发）。

**Summary（第 7 章，p249）**

> - 指令微调让**预训练 LLM 学会遵循人类指令**并产出期望回答
> - 数据准备三步：**下载指令-响应数据集 → 格式化条目 → 划分 train/val/test**
> - 训练批次由**自定义 collate 函数**构造：padding、构造 target token IDs、**屏蔽 padding token**
> - 起点模型：**预训练的 GPT-2 medium（3.55 亿参数）**
> - 训练循环与预训练**基本相同**
> - 评估 = **抽取测试集响应 + 打分**（例如用另一个 LLM）
> - 可用 **Ollama + 80 亿参数 Llama** 自动打分，得到**平均分**来量化表现

> [!info] 建议复习原书图表：第 248 页 - 图 7.21
> 全书三阶段九步骤总图：Stage 1（数据准备与采样①、注意力②、LLM 架构③）→ Stage 2 基础模型（预训练④、训练循环⑤、模型评估⑥、加载预训练权重⑦）→ Stage 3（分类微调⑧ → 分类器；指令微调⑨ → 个人助理）。
> **核心结论**：第 6 章与第 7 章是**同一基础模型上的两条下游分支**（Classifier vs Personal assistant）。

## 附录部分（Appendix A-E）

> [!tip] 附录定位
> - **附录 A**：PyTorch 入门（ tensors / autograd / Dataset+DataLoader / 训练循环 / GPU / DDP）
> - **附录 B**：参考文献与延伸阅读
> - **附录 C**：练习答案
> - **附录 D**：给训练循环加"锦上添花"（warmup、余弦衰减、梯度裁剪）
> - **附录 E**：**LoRA 参数高效微调**

### 附录 A Introduction to PyTorch（p251）

> [!abstract] 本附录目标
> 给没用过 PyTorch 的读者补齐**实现 LLM 所需的 PyTorch 基本功**。作者明确：**这不是 PyTorch 的详尽手册**，只覆盖本书会用到的部分；已熟悉深度学习的可直接跳到第 2 章。

#### A.1 What is PyTorch?（p251）

- 2019 年起就是**研究界使用最广的深度学习库**（据 Papers With Code，且领先幅度很大）
- Kaggle 2022 调查：约 **40%** 受访者使用，且逐年增长
- 流行的原因：**易用性与效率兼顾，同时不牺牲灵活性**（高级用户可改底层）

##### A.1.1 The three core components of PyTorch（p251）

| 组件 | 是什么 | 作用 |
|---|---|---|
| **① Tensor library** | NumPy 式数组库 + **GPU 加速** | 提供高效计算的基础数据结构，CPU/GPU 无缝切换 |
| **② Automatic differentiation engine（autograd）** | 自动求梯度引擎 | 简化反向传播与模型优化 |
| **③ Deep learning library** | 模块化、灵活的构建块（预训练模型、损失函数、优化器） | 设计与训练各类深度模型 |

> [!info] 建议复习原书图表：第 252 页 - 图 A.1
> 三个组件的关系：③ 深度学习工具**建立在 ① 张量库和 ② 自动微分引擎之上**。
> **核心结论**：记住"三件套 + 层级依赖"，这是理解 PyTorch 设计的总纲。

##### A.1.2 Defining deep learning（p252）

> [!note] 概念层级（必背）
> **AI ⊃ 机器学习（ML）⊃ 深度学习（DL）⊃ 深度神经网络**
> - **AI**：让机器做通常需要人类智能的任务（自然语言理解、模式识别、决策）
> - **ML**：从数据中学习、无需显式编程； powering 推荐系统、垃圾邮件过滤、语音识别、自动驾驶
> - **DL**：ML 的子集，**用有很多隐藏层的神经网络**；擅长图像/音频/文本等**非结构化数据** → 特别适合 LLM

> [!info] 建议复习原书图表：第 253 页 - 图 A.3（监督学习工作流）
> **训练阶段**：训练数据集（examples + labels）→ 模型与学习算法 → 训练好的模型；**推理阶段**：新观测 → 预测标签。
> **核心结论**：**LLM 预训练也套用这个图** —— 标签来自文本自身（下一词预测任务），只是推理时"预测"的是**新文本**而不是类别标签。

##### A.1.3 Installing PyTorch（p254）

```bash
pip install torch          # 默认命令（会自动装对应 CUDA 版本）
pip install torch==2.4.0   # 本书示例所用版本，建议锁版本
```

> [!warning] 两个安装注意事项
> 1. **Python 版本**：科学计算库往往不第一时间支持最新 Python；若最新是 3.13，**建议用 3.11 或 3.12**（落后一两个版本）。
> 2. **两个 PyTorch 版本**：精简版（仅 CPU）与完整版（CPU+GPU）。有 CUDA 显卡（建议 **NVIDIA T4 / RTX 2080 Ti 或更新**）就装 GPU 版。
> 3. 另有 **AMD GPU 的 ROCm 实验性支持**（`https://pytorch.org`）。

```python
import torch
torch.__version__          # '2.4.0'
torch.cuda.is_available()  # True  → 装好了 GPU 版且被识别
```

> [!tip] 三种加速环境选择
> - **无 GPU**：云 GPU（按时计费）或 **Google Colab**（`Runtime → Change runtime type → 选 GPU`；TPU/CPU 别选错）
> - **Apple Silicon（M1/M2/M3 或更新）**：`print(torch.backends.mps.is_available())` 返回 `True` 即可用 **MPS** 加速

> [!note] PyTorch 名字由来
> 是 **Torch** 库的 Python 版延续。Torch 最初用 **Lua** 语言编写的科学计算框架。

> [!question] 练习 A.1（p257）在自己电脑上安装配置 PyTorch。
> [!question] 练习 A.2（p257）跑补充代码 `https://mng.bz/o05v` 检查环境是否配置正确。

#### A.2 Understanding tensors（p258）

> [!abstract] 一句话
> **张量 = 把标量/向量/矩阵推广到更高维的数学对象**，由**阶（rank / order）**刻画维度数。计算视角下它就是**数据容器**。
> PyTorch 张量 ≈ NumPy 数组 **+ 自动微分 + GPU 计算**。

##### A.2.1 Scalars, vectors, matrices, and tensors（p258）

| 名称 | 阶（rank） | 例子 | 代码 |
|---|---|---|---|
| **标量 scalar** | 0 | 一个数字 `2` | `torch.tensor(1)` |
| **向量 vector** | 1 | `[1,2,3]`（3 维向量仍是 rank 1） | `torch.tensor([1, 2, 3])` |
| **矩阵 matrix** | 2 | 3×4 矩阵 | `torch.tensor([[1, 2], [3, 4]])` |
| **3D 张量** | 3 | 嵌套两层列表 | `torch.tensor([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])` |

> [!info] 建议复习原书图表：第 258 页 - 图 A.6
> 0D/1D/2D 张量示意，并特别标注"**三维向量仍然是 rank 1 张量**"。
> **核心结论**：**阶 = 维度数**，与"向量有几个元素"无关 —— 这是初学最常见的混淆点。

##### A.2.2 Tensor data types（p259）

```python
tensor1d = torch.tensor([1, 2, 3])
print(tensor1d.dtype)      # torch.int64   ← 整型默认 64 位（沿用 Python）

floatvec = torch.tensor([1.0, 2.0, 3.0])
print(floatvec.dtype)      # torch.float32 ← 浮点默认 32 位

floatvec = tensor1d.to(torch.float32)
print(floatvec.dtype)      # torch.float32 ← .to() 改精度
```

> [!note] 为什么浮点默认是 **32 位**而不是 64 位？
> **精度与效率的权衡**：32 位对绝大多数深度学习任务精度足够，且**更省内存、算力**；更重要的是 **GPU 架构针对 32 位计算做了优化**，训练/推理显著更快。

##### A.2.3 Common PyTorch tensor operations（p260）

```python
tensor2d = torch.tensor([[1, 2, 3],
                         [4, 5, 6]])
print(tensor2d.shape)          # torch.Size([2, 3])
print(tensor2d.reshape(3, 2))  # 3×2
print(tensor2d.view(3, 2))     # 同上，更常用
print(tensor2d.T)              # 转置 → [[1,4],[2,5],[3,6]]
print(tensor2d.matmul(tensor2d.T))   # [[14, 32], [32, 77]]
print(tensor2d @ tensor2d.T)         # 同上，@ 运算符更简洁
```

> [!warning] `.view()` vs `.reshape()`（本书第 3 章 **多头注意力** 会踩到）
> 两者区别在于**内存布局处理**：
> - **`.view()`** 要求原数据**是连续的（contiguous）**，否则**直接报错**
> - **`.reshape()`** 无论如何都能工作，**必要时会自动拷贝数据**
>
> 这解释了为什么第 3 章 `MultiHeadAttention` 里 `transpose(1, 2)` 之后必须跟 **`.contiguous()`** 才能 `.view()`。

> [!note] 为什么 PyTorch 常有多种等价写法？
> PyTorch 最初沿用 **Lua 版 Torch** 的语法，后来应社区要求又加了**类 NumPy 的语法** → 同一计算常有两套 API。

#### A.3 Seeing models as computation graphs（p261）

> [!abstract] autograd 的心智模型
> PyTorch 的 **autograd 在动态计算图上自动求梯度**。
> **计算图 = 有向图**，表达数学表达式的计算顺序；深度学习里它铺开了"算出网络输出所需的全部计算"，而**反向传播需要它来求梯度**。

**逻辑回归前向（Listing A.2）—— 单层神经网络的最小例子**

```python
import torch.nn.functional as F
y  = torch.tensor([1.0])          # 真实标签
x1 = torch.tensor([1.1])          # 输入特征
w1 = torch.tensor([2.2])          # 权重参数
b  = torch.tensor([0.0])          # 偏置
z  = x1 * w1 + b                  # 净输入
a  = torch.sigmoid(z)             # 激活 → 0~1 之间的分数
loss = F.binary_cross_entropy(a, y)
```

> [!info] 建议复习原书图表：第 262 页 - 图 A.7
> 逻辑回归前向的计算图：输入 `x1` × 权重 `w1` → 加偏置 `b` → 激活 σ → 输出 `a` → 与标签 `y` 比算 loss。
> **核心结论**：把"一串计算"看成图后，**每条边都可求导**，这就是 autograd 能自动反传的前提。

#### A.4 Automatic differentiation made easy（p263）

> [!abstract] 触发条件
> 只要**终端节点里有 `requires_grad=True`**，PyTorch 就会**在后台自动构建计算图**。
> 反向传播 = **链式法则（chain rule）在神经网络上的实现**。

> [!info] 建议复习原书图表：第 263 页 - 图 A.8
> 沿计算图**从右到左（从 loss 往输入层）**逐级求偏导，也叫**反向模式自动微分 / 反向传播**。
> **核心结论**：先求 loss 对中间结果 z 的偏导，再链式乘下去，得到 **loss 对每个参数（权重、偏置）的梯度** → 用于更新参数。

> [!note] 偏导数与梯度（术语）
> **偏导数** = 函数对**某一个变量**的变化率；**梯度** = 包含**所有偏导数**的向量。
> 作者安抚：不记得微积分也没关系，**只要知道链式法则能算出"loss 对模型参数的梯度"** 就够用。

**Listing A.3：手动 `grad` vs `.backward()`**

```python
import torch.nn.functional as F
from torch.autograd import grad

y  = torch.tensor([1.0])
x1 = torch.tensor([1.1])
w1 = torch.tensor([2.2], requires_grad=True)
b  = torch.tensor([0.0], requires_grad=True)

z    = x1 * w1 + b
a    = torch.sigmoid(z)
loss = F.binary_cross_entropy(a, y)

grad_L_w1 = grad(loss, w1, retain_graph=True)   # (tensor([-0.0898]),)
grad_L_b  = grad(loss, b,  retain_graph=True)   # (tensor([-0.0817]),)

loss.backward()
print(w1.grad)   # tensor([-0.0898])
print(b.grad)    # tensor([-0.0817])
```

> [!warning] `retain_graph=True` 是干嘛的
> **默认 PyTorch 算完梯度就销毁计算图以释放内存**。
> 上面要**连续两次对同一图求梯度**（先对 `w1` 再对 `b`），所以第一次必须 `retain_graph=True` 把图留住。
> 实践中 `.backward()` 一次算出**所有叶子节点的梯度**（存在各张量的 `.grad` 里），**不需要** `retain_graph`。手动 `grad` 主要用于**实验、调试、演示概念**。

#### A.5 Implementing multilayer neural networks（p265）

```python
class NeuralNetwork(torch.nn.Module):
    def __init__(self, num_inputs, num_outputs):
        super().__init__()
        self.layers = torch.nn.Sequential(
            torch.nn.Linear(num_inputs, 30),   # 1st hidden layer
            torch.nn.ReLU(),
            torch.nn.Linear(30, 20),           # 2nd hidden layer
            torch.nn.ReLU(),
            torch.nn.Linear(20, num_outputs),  # output layer
        )
    def forward(self, x):
        logits = self.layers(x)
        return logits

model = NeuralNetwork(50, 3)
print(model)
# NeuralNetwork(
#   (layers): Sequential(
#     (0): Linear(in_features=50, out_features=30, bias=True)
#     (1): ReLU()
#     (2): Linear(in_features=30, out_features=20, bias=True)
#     (3): ReLU()
#     (4): Linear(in_features=20, out_features=3, bias=True)
#   )
# )
```

> [!tip] `nn.Module` 三要素
> 1. **继承 `torch.nn.Module`** → 免费获得"封装层、追踪参数"等能力
> 2. **`__init__` 里定义层**，`forward` 里定义**层如何连接**（= 数据在计算图里怎么流）
> 3. **`backward` 通常不用自己写** —— PyTorch 自动搞定
>
> `nn.Sequential` **不是必需的**，但层要按顺序执行时用它最省事：`self.layers(x)` 一行搞定。

**参数统计与权重形状**

```python
num_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print("Total number of trainable model parameters:", num_params)
# Total number of trainable model parameters: 2213

print(model.layers[0].weight.shape)   # torch.Size([30, 50])
```

> [!note] 为什么是 `[30, 50]` 而不是 `[50, 30]`？
> `nn.Linear(in=50, out=30)` 的权重矩阵存成 **`(out_features, in_features)`** —— 即**转置形式**存储。
> 这是本书第 5 章"从 OpenAI 加载 GPT-2 权重"时必须小心的地方（OpenAI 的权重布局与 PyTorch 的 `nn.Linear` 约定不同，某些层需要转置）。

> [!warning] 为什么要随机初始化 + 设种子
> - **小随机数初始化**是为了**打破对称性**：否则同一层各节点前向做同样运算、反传做同样更新，**网络学不到复杂映射**。
> - 每次实例化权重都不同 → 用 **`torch.manual_seed(123)`** 让结果**可复现**。

**前向传播与推理**

```python
torch.manual_seed(123)
X = torch.rand((1, 50))
out = model(X)
print(out)
# tensor([[-0.1262, 0.1080, -0.1792]], grad_fn=<AddmmBackward0>)
```

- **`grad_fn=<AddmmBackward0>`**：记录"这个张量是**由哪个操作**产生的"（`Addmm` = 矩阵乘 `mm` 后再 `Add` 加偏置）。反传时 PyTorch 据此求导。
- **`torch.no_grad()`**：推理（只做预测，不训练）时**必须开**，避免无谓地建图 → **显著省内存和计算**。

```python
with torch.no_grad():
    out = model(X)
    out = torch.softmax(model(X), dim=1)
print(out)   # tensor([[0.3113, 0.3934, 0.2952]]) → 三个类别概率，和为 1
```

> [!note] 为什么 PyTorch 模型通常**返回 logits 而不做 softmax**？
> 因为 PyTorch 常用损失函数**把 softmax（二分类是 sigmoid）与负对数似然合并到一个类里**（如 `F.cross_entropy`），这样**数值上更高效、更稳定**。
> 所以要概率时得**自己显式调 `torch.softmax(..., dim=1)`**。
> 随机未训练的模型输出概率接近均匀（0.31/0.39/0.30），这是**预期行为**。

#### A.6 Setting up efficient data loaders（p270）

> [!info] 建议复习原书图表：第 271 页 - 图 A.10
> `Dataset`（定义**单条记录怎么加载**）→ 实例化出 train/test 两个 Dataset → 各自喂给 `DataLoader`（负责**打乱、组 batch、并行**等）。
> **核心结论**：**Dataset 管"取一条"，DataLoader 管"怎么批处理"** —— 职责分离。

```python
X_train = torch.tensor([[-1.2, 3.1], [-0.9, 2.9], [-0.5, 2.6], [2.3, -1.1], [2.7, -1.5]])
y_train = torch.tensor([0, 0, 0, 1, 1])
X_test  = torch.tensor([[-0.8, 2.8], [2.6, -1.6]])
y_test  = torch.tensor([0, 1])
```

> [!warning] PyTorch 的硬约束：标签从 0 开始
> 类别标签**必须从 0 开始**，且**最大值 ≤ 输出节点数 - 1**。
> 有标签 0,1,2,3,4 → 输出层必须 **5 个节点**。

**自定义 Dataset：三个必须实现的方法**

```python
from torch.utils.data import Dataset

class ToyDataset(Dataset):
    def __init__(self, X, y):
        self.features = X
        self.labels = y
    def __getitem__(self, index):     # 返回"一条"样本(特征 + 标签)
        one_x = self.features[index]
        one_y = self.labels[index]
        return one_x, one_y
    def __len__(self):                # 数据集总长度
        return self.labels.shape[0]

train_ds = ToyDataset(X_train, y_train)
test_ds  = ToyDataset(X_test, y_test)
print(len(train_ds))   # 5
```

| 方法 | 职责 | 备注 |
|---|---|---|
| `__init__` | 设好后面能访问的属性 | 可以是**文件路径、文件对象、数据库连接器**等 —— **不必把数据全读进内存** |
| `__getitem__` | 按 index 返回**恰好一条**记录 | index 由 DataLoader 提供 |
| `__len__` | 返回数据集长度 | 这里用 `.shape[0]` 取行数 |

**DataLoader 与 `drop_last`**

```python
from torch.utils.data import DataLoader
torch.manual_seed(123)

train_loader = DataLoader(dataset=train_ds, batch_size=2, shuffle=True, num_workers=0)
test_loader  = DataLoader(dataset=test_ds,  batch_size=2, shuffle=False, num_workers=0)

for idx, (x, y) in enumerate(train_loader):
    print(f"Batch {idx+1}:", x, y)
# Batch 1: [[-1.2, 3.1], [-0.5, 2.6]] → [0, 0]
# Batch 2: [[ 2.3,-1.1], [-0.9, 2.9]] → [1, 0]
# Batch 3: [[ 2.7,-1.5]]              → [1]   ← 只有 1 条
```

> [!warning] 最后一个 batch 太小 → `drop_last=True`
> 5 条样本、`batch_size=2` → 最后一个 batch 只有 1 条。**实践中过小的尾 batch 会干扰训练收敛** → 设 **`drop_last=True`** 丢掉它。
> 注意：设了 `drop_last=True` 后 **shuffle 顺序也会变**（示例中 Batch 1 变成了 `[-0.9,2.9]` 和 `[2.3,-1.1]`）。

> [!note] 为什么要 shuffle？
> **每轮 epoch 的打乱顺序都会变**（即使 seed 固定，第二次迭代顺序也不同），目的是**防止深度网络陷入重复的更新循环**。
> **测试集不必 shuffle**（`shuffle=False`）。

**`num_workers` 的取舍**

| `num_workers` | 行为 | 适用 |
|---|---|---|
| **0**（默认） | 在**主进程**加载数据 | 小数据集 / Jupyter |
| **> 0** | 启动**多个 worker 进程并行预取** | 大数据集 + GPU 训练 |

> [!warning] `num_workers>0` 在 Jupyter 里可能出问题
> - **小数据集**：启动多进程的**开销可能比加载数据本身还大**，反而更慢
> - **Jupyter**：多进程共享资源可能导致**报错或 kernel 崩溃**
> - 作者经验值：**`num_workers=4`** 在很多真实数据集上表现最优，但**取决于硬件和 Dataset 里加载单条样本的代码**

> [!info] 建议复习原书图表：第 274 页 - 图 A.11
> 左（`num_workers=0`）：模型**空等**下一批数据 → **数据加载瓶颈**，GPU 闲置。
> 右（多 worker）：数据加载器**在后台排队准备好下一批**，模型直接取。
> **核心结论**：`num_workers` 解决的是 **CPU 加载 vs GPU 计算的流水线重叠**问题。

#### A.7 A typical training loop（p274）

```python
import torch.nn.functional as F
torch.manual_seed(123)
model = NeuralNetwork(num_inputs=2, num_outputs=2)
optimizer = torch.optim.SGD(model.parameters(), lr=0.5)
num_epochs = 3

for epoch in range(num_epochs):
    model.train()
    for batch_idx, (features, labels) in enumerate(train_loader):
        logits = model(features)
        loss = F.cross_entropy(logits, labels)   # logits 直接进，内部做 softmax
        optimizer.zero_grad()                    # ① 清零上轮梯度
        loss.backward()                          # ② 反传求梯度
        optimizer.step()                         # ③ 用梯度更新参数
        ### LOGGING
        print(f"Epoch: {epoch+1:03d}/{num_epochs:03d}"
              f" | Batch {batch_idx:03d}/{len(train_loader):03d}"
              f" | Train Loss: {loss:.2f}")
    model.eval()
    # Insert optional model evaluation code
```

```
Epoch: 001/003 | Batch 000/002 | Train Loss: 0.75
Epoch: 001/003 | Batch 001/002 | Train Loss: 0.65
Epoch: 002/003 | Batch 000/002 | Train Loss: 0.44
Epoch: 002/003 | Batch 001/002 | Train Loss: 0.13
Epoch: 003/003 | Batch 000/002 | Train Loss: 0.03
Epoch: 003/003 | Batch 001/002 | Train Loss: 0.00
```

> [!warning] 三步缺一不可：`zero_grad()` / `backward()` / `step()`
> **忘记 `optimizer.zero_grad()` 会导致梯度累积**（跨 batch 累加），这是最常见的训练 bug 之一。
> SGD 的更新本质：**参数 += 学习率 × (负梯度)**。

> [!note] `model.train()` / `model.eval()` 为什么还要写？
> 本例的 `NeuralNetwork` **没有 dropout、没有 batch norm**，所以这两个调用**在本例中是冗余的**。
> 但作者强调：**仍应作为最佳实践写上** —— 因为一旦改架构或复用代码训练别的模型，**漏写会导致意外行为**（dropout/BN 在训练与推理行为不同）。

> [!note] 超参与验证集
> **学习率（lr）** 和 **epoch 数**都是**超参**，要**观察 loss 来调**；理想是让 loss 在一定 epoch 后收敛。
> 实践中常用**第三个数据集 = 验证集**来找最佳超参：**测试集只能用一次**（避免评估偏置），**验证集可以反复用**。

**预测与准确率**

```python
model.eval()
with torch.no_grad():
    outputs = model(X_train)
print(outputs)
# tensor([[ 2.8569, -4.1618],
#         [ 2.5382, -3.7548],
#         [ 2.0944, -3.1820],
#         [-1.4814,  1.4816],
#         [-1.7176,  1.7342]])

torch.set_printoptions(sci_mode=False)     # 关科学计数法，更易读
probas = torch.softmax(outputs, dim=1)
print(probas)
# tensor([[    0.9991,     0.0009], ... ])

predictions = torch.argmax(probas, dim=1)   # tensor([0, 0, 0, 1, 1])
predictions = torch.argmax(outputs, dim=1)  # 直接对 logits 取 argmax，结果相同
print(predictions == y_train)               # tensor([True, True, True, True, True])
print(torch.sum(predictions == y_train))    # 5 → 5/5 × 100% = 100%
```

> [!tip] **取类别标签不必先算 softmax**
> `argmax` 对 **logits** 和对 **概率** 的结果**完全一致**（softmax 是单调变换）→ 直接 `torch.argmax(logits, dim=1)`，省一次计算。
> `dim=1` = 按**行**取最大值下标；`dim=0` 是按列。

```python
def compute_accuracy(model, dataloader):
    model = model.eval()
    correct = 0.0
    total_examples = 0
    for idx, (features, labels) in enumerate(dataloader):
        with torch.no_grad():
            logits = model(features)
        predictions = torch.argmax(logits, dim=1)
        compare = labels == predictions
        correct += torch.sum(compare)
        total_examples += len(compare)
    return (correct / total_examples).item()

print(compute_accuracy(model, train_loader))   # 1.0
print(compute_accuracy(model, test_loader))    # 1.0
```

> [!note] 为什么要按 dataloader 分批算准确率
> 大数据集**受显存限制一次放不进模型**；分批后**每次喂给模型的 chunk 大小 = 训练时的 batch size**，因此**可伸缩到任意规模的数据集**。
> `.item()` 把单元素张量转成 Python float。

> [!question] 练习 A.3（p275）Listing A.9 引入的神经网络有多少参数？
> （`NeuralNetwork(num_inputs=2, num_outputs=2)`，隐藏层 30 → 20）

#### A.8 Saving and loading models（p278）

```python
torch.save(model.state_dict(), "model.pth")

model = NeuralNetwork(2, 2)                                  # 必须有同构的实例
model.load_state_dict(torch.load("model.pth"))
```

- **`state_dict`** = Python 字典，**每层 → 其可训练参数（权重、偏置）**
- 文件名任意，约定俗成用 **`.pth`** 或 **`.pt`**
- **必须先有一个架构完全一致的模型实例**再把参数灌进去（同 session 里已有 model 时那行可不写，但跨 session 必须写）

#### A.9 Optimizing training performance with GPUs（p279）

##### A.9.1 PyTorch computations on GPU devices（p279）

```python
print(torch.cuda.is_available())   # True

tensor_1 = torch.tensor([1., 2., 3.])
tensor_2 = torch.tensor([4., 5., 6.])
print(tensor_1 + tensor_2)         # tensor([5., 7., 9.])       ← 默认 CPU

tensor_1 = tensor_1.to("cuda")
tensor_2 = tensor_2.to("cuda")
print(tensor_1 + tensor_2)         # tensor([5., 7., 9.], device='cuda:0')
```

> [!warning] 所有参与运算的张量必须在**同一个 device**
> 否则报：`RuntimeError: Expected all tensors to be on the same device, but found at least two devices, cuda:0 and cpu!`
> 多卡时用 **`.to("cuda:0")` / `.to("cuda:1")`** 指定。

##### A.9.2 Single-GPU training（p281）

> [!tip] 训练循环上 GPU 只需改 **3 行**

```python
torch.manual_seed(123)
model = NeuralNetwork(num_inputs=2, num_outputs=2)
device = torch.device("cuda")           # ① 定义 device
model = model.to(device)                # ② 模型搬到 GPU
optimizer = torch.optim.SGD(model.parameters(), lr=0.5)
num_epochs = 3
for epoch in range(num_epochs):
    model.train()
    for batch_idx, (features, labels) in enumerate(train_loader):
        features, labels = features.to(device), labels.to(device)   # ③ 数据搬到 GPU
        logits = model(features)
        loss = F.cross_entropy(logits, labels)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

```python
# 分享代码时的最佳实践：没有 GPU 也能跑
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
# Apple Silicon：
device = torch.device("mps" if torch.backends.mps.is_available() else "cpu")
```

> [!note] 本例在 GPU 上可能**反而更慢**
> 因为**CPU↔GPU 的内存传输开销**盖过了计算收益。但**训练深层神经网络（尤其 LLM）时会有显著加速**。

##### A.9.3 Training with multiple GPUs（p282）

> [!abstract] DDP（DistributedDataParallel）思路
> **每个 GPU 启动一个独立进程，各持一份模型副本**；每个副本拿到**互不重叠的 minibatch**，各自前向/反传；**梯度跨 GPU 平均并同步** → 各副本权重保持一致，不会跑偏。

```python
import torch.multiprocessing as mp
from torch.utils.data.distributed import DistributedSampler
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.distributed import init_process_group, destroy_process_group

def ddp_setup(rank, world_size):
    os.environ["MASTER_ADDR"] = "localhost"      # 主节点地址
    os.environ["MASTER_PORT"] = "12345"          # 任意空闲端口
    init_process_group(backend="nccl",           # NVIDIA 集合通信库，GPU↔GPU
                       rank=rank,                # 本进程要用的 GPU 序号
                       world_size=world_size)    # GPU 总数
    torch.cuda.set_device(rank)

def prepare_dataset():
    train_loader = DataLoader(
        dataset=train_ds, batch_size=2,
        shuffle=False,                       # ← 打乱交给 DistributedSampler
        pin_memory=True,                     # GPU 训练时更快的数据传输
        drop_last=True,
        sampler=DistributedSampler(train_ds) # 保证各 GPU 拿到不重叠子集
    )
    return train_loader, test_loader

def main(rank, world_size, num_epochs):
    ddp_setup(rank, world_size)
    train_loader, test_loader = prepare_dataset()
    model = NeuralNetwork(num_inputs=2, num_outputs=2)
    model.to(rank)
    optimizer = torch.optim.SGD(model.parameters(), lr=0.5)
    model = DDP(model, device_ids=[rank])
    for epoch in range(num_epochs):
        for features, labels in train_loader:
            features, labels = features.to(rank), labels.to(rank)
            # ... 预测与反传 ...
    model.eval()
    train_acc = compute_accuracy(model, train_loader, device=rank)
    test_acc  = compute_accuracy(model, test_loader,  device=rank)
    destroy_process_group()                  # 清理资源

if __name__ == "__main__":
    print("Number of GPUs available:", torch.cuda.device_count())
    torch.manual_seed(123)
    num_epochs = 3
    world_size = torch.cuda.device_count()
    mp.spawn(main, args=(world_size, num_epochs), nprocs=world_size)
```

| 关键概念 | 含义 |
|---|---|
| **`rank`** | 进程 ID，**在本书里直接当 GPU ID 用**；由 `mp.spawn` **自动传入**，所以不写在 `args` 里 |
| **`world_size`** | 参与的进程/GPU 总数；`nprocs=world_size` = 一个 GPU 一个进程 |
| **`DistributedSampler`** | 把数据集切成**互不重叠**的子集分给各进程，并**接管 shuffling** |
| **`nccl`** | NVIDIA Collective Communication Library，**专为 GPU↔GPU 通信**设计 |
| **`pin_memory=True`** | 锁页内存，**加快 CPU→GPU 传输** |
| **`torch.cuda.set_device(rank)`** | 指定当前进程在哪张卡上分配张量/执行运算 |

> [!info] 建议复习原书图表：第 283 页 - 图 A.12 / 图 A.13
> 图 A.12：模型在 CPU 初始化 → **每张 GPU 各复制一份** → 数据切成**互不重叠的 minibatch** 分发。
> 图 A.13：各 GPU **独立算 logits 与梯度** → **梯度跨 GPU 同步** → 每张卡用**同样的更新**更新权重。
> **核心结论**：DDP = **数据并行 + 梯度同步**；代价只有极小的设备间通信开销，**理想情况下 2 卡快一倍、8 卡快八倍**。

> [!warning] DDP 的三个坑
> 1. **不能在 Jupyter 里跑** —— 必须**作为独立 `.py` 脚本**执行（DDP 需要 spawn 多进程，每个进程要有自己的 Python 解释器实例）
> 2. **输出会重复打印** —— 每个进程都会执行 print。解决：**只在 rank 0 打印**
>    ```python
>    if rank == 0:
>        print("Test accuracy: ", accuracy)
>    ```
> 3. **只想用部分 GPU** → 用环境变量，**不改代码**：
>    ```bash
>    CUDA_VISIBLE_DEVICES=0 python some_script.py       # 只用第 0 张
>    CUDA_VISIBLE_DEVICES=0,2 python some_script.py     # 用第 0 和第 2 张
>    ```

**双卡运行输出示例（可观察到 GPU0/GPU1 交替、accuracy 打印两遍）**

```
Number of GPUs available: 2
[GPU1] Epoch: 001/003 | Batchsize 002 | Train/Val Loss: 0.60
[GPU0] Epoch: 001/003 | Batchsize 002 | Train/Val Loss: 0.59
...
[GPU1] Training accuracy 1.0
[GPU0] Training accuracy 1.0
```

> [!question] 练习 A.4（p282）对比矩阵乘法在 CPU 与 GPU 上的运行时间，**从多大矩阵开始 GPU 更快**？
> 提示：Jupyter 里用 `%timeit a @ b`。

> [!note] 其他多 GPU 训练 API
> 作者在 p288 末尾提到还有**其他可用的多 GPU 训练 API**（DDP 是 PyTorch 里**最简单**的一种）。

**Summary（附录 A，p288）**

> - PyTorch 三大核心组件：**张量库 / 自动微分 / 深度学习工具**
> - 张量库类似 NumPy 数组库；张量 = 标量、向量、矩阵及更高维数组的**类数组数据结构**
> - 张量可在 CPU 上跑，但**最大优势是 GPU 支持**以加速计算
> - **autograd** 让我们**无需手推梯度**就能用反向传播训练网络
> - 深度学习工具提供构建自定义网络的积木
> - **`Dataset` + `DataLoader`** 搭建高效数据加载流水线
> - **CPU 或单 GPU 训练最简单**；多卡时用 **DDP** 是最省事的加速方式

### 附录 B References and further reading（p289）

> [!abstract] 怎么用这份参考文献
> 作者按**章节**列出延伸阅读。下面整理成"主题 → 关键论文/资源 → 一句话价值"表，**重点记那些能纠正或深化正文结论的条目**。

#### B.1 第 1 章相关（p289）

| 主题 | 文献 | 一句话 |
|---|---|---|
| 领域定制 LLM 能超通用 LLM | **BloombergGPT**（Wu et al. 2023，`arXiv:2303.17564`） | 从零在金融语料上预训练的 GPT，**金融任务超过 ChatGPT**，通用基准不掉点 |
| 微调也能超通用 LLM | **Med-PaLM 系列**（Singhal et al. 2023，`arXiv:2305.09617`） | Google 团队证明在**医疗**场景适配后的 LLM 可达专家级问答 |
| 原始 Transformer | **Attention Is All You Need**（Vaswani et al. 2017，`arXiv:1706.03762`） | 一切的源头 |
| 仅编码器 BERT | [[BERT]]（Devlin et al. 2018，`arXiv:1810.04805`） | 掩码词预训练 |
| 仅解码器 GPT-3 | **Language Models are Few-Shot Learners**（Brown et al. 2020，`arXiv:2005.14165`） | **本书从零实现 LLM 的模板** |
| Transformer 不只用于文本 | **ViT**（Dosovitskiy et al. 2020，`arXiv:2010.11929`） | "An Image is Worth 16x16 Words" |
| 非 Transformer 架构 | **RWKV**（`2305.13048`）、**Hyena**（`2302.10866`）、**Mamba**（`2312.00752`） | 证明 **LLM 不必基于 Transformer** |
| 开源 GPT 类模型 | **Llama 2**（Touvron et al. 2023，`arXiv:2307.09288`） | 与 GPT-3/ChatGPT 不同，**权重开放** |
| 大规模预训练数据集 | **The Pile**（Gao et al. 2020，`arXiv:2101.00027`） | EleutherAI 的 800GB 多样化文本 |
| [[RLHF]] / InstructGPT | Ouyang et al. 2022，`arXiv:2203.02155` | 第 7 章 **指令微调** 的前身 |

#### B.2 第 2 章相关（p290）

- 嵌入空间 / 潜空间 / 向量表示 → 作者另一本 **Machine Learning Q and AI**（2023）第 1 章
- **BPE 原始论文**：Sennrich et al. 2015，`arXiv:1508.07909`（"Neural Machine Translation of Rare Words with Subword Units"）

#### B.3 第 3 章相关（p291）

> [!note] 分词器资源
> - GPT-2 BPE 分词器源码：`https://github.com/openai/gpt-2/blob/master/src/encoder.py`
> - OpenAI **交互式分词可视化**：`https://platform.openai.com/tokenizer`
> - **minbpe**（Andrej Karpathy）：从零实现 BPE 的最小可读版本 `https://github.com/karpathy/minbpe`
> - 其他分词方案：**SentencePiece**（Kudo & Richardson 2018）、**WordPiece**（Song et al. 2020，`arXiv:2012.15524`）

> [!note] 注意力机制资源
> - **Bahdanau 注意力**（2014，`arXiv:1409.0473`）：**RNN** 时代用于机器翻译的注意力（本书第 3 章对比的"原始注意力"）
> - **缩放点积自注意力**：出自原 Transformer 论文
> - **FlashAttention**（Dao et al. 2022，`arXiv:2205.14135`）与 **FlashAttention-2**（2023，`arXiv:2307.08691`）：**数学上与标准自注意力完全相同**，只是**优化内存访问模式**来提速

> [!tip] PyTorch 内置实现
> - `scaled_dot_product_attention`（支持 FlashAttention，**beta 阶段可能变动**）：`https://mng.bz/NRJd`
> - 基于它的 `nn.MultiHeadAttention`：`https://mng.bz/DdJV`

> [!warning] 反直觉的发现（p292）
> **"Simplifying Transformer Blocks"**（He & Hofmann 2023，`arXiv:2311.01906`）：研究发现**去掉 value 权重矩阵和投影层也能取得不错的效果**。
> 说明"多头缩放点积注意力"虽是主流，**并非不可简化**。

- **Dropout 原始论文**：Srivastava et al. 2014（`jmlr.org/papers/v15/srivastava14a.html`）

#### B.4 第 4 章相关（p292）

| 主题 | 文献 | 一句话 |
|---|---|---|
| **层归一化** | Ba, Kiros, Hinton 2016，`arXiv:1607.06450` | 稳定隐藏状态动态，**显著减少训练时间** |
| **Post-LN vs Pre-LN** | Xiong et al. 2020，`arXiv:2002.04745`；ResiDual（Tie et al. 2023，`arXiv:2304.14802`） | 原 Transformer 用 **Post-LN**（注意力/FFN **之后**归一化）；**GPT-2 及更新的 LLM 用 Pre-LN**（**之前**归一化），训练更稳定 |
| **RMSNorm** | Zhang & Sennrich 2019，`arXiv:1910.07467` | 现代 LLM 常用变体：**只用均方根归一化，不减均值（不做中心化）**，计算更高效 |

#### B.5 第 5 章相关（p293-294）

- **GELU 原始论文**：Hendricks & Gimpel 2016，`arXiv:1606.08415` —— 融合 ReLU 与**正态分布累积分布函数**的性质
- **GPT-2 论文**（Radford et al. 2019，`https://mng.bz/lMgo`）：四档规模 **124M / 355M / 774M / 1.5B**
- **GPT-3**（Brown et al. 2020）：架构与 GPT-2 基本相同，最大版 **1750 亿**参数 = 最大 GPT-2 的 **100 倍**；Lambda Labs 测算**单张 RTX 8000 训练 GPT-3 要 665 年**
- **nanoGPT**（Karpathy）：本书把大 GPT 父类**重构成小 submodule** 的灵感来源

> [!tip] 一个重要的算力分布结论（p293）
> Harm de Vries 的博客 **"In the Long (Context) Run"**：当**上下文长度小于 32,000 token** 时，LLM 的**大部分计算花在前馈层而不是注意力层**。
> 这与"注意力是瓶颈"的直觉相反 —— **注意力只在长上下文时才主导**。

- 交叉熵底层的 PyTorch 讲解：作者视频 L8.7.1（`youtube.com/watch?v=4n71-tZ94yk`）
- 预训练数据集与超参细节：**Pythia**（`arXiv:2304.01373`）、**OLMo**（`arXiv:2402.00838`）
- **Project Gutenberg** 6 万本公版书做预训练语料：`https://mng.bz/Bdw2`
- 持续预训练技巧：Ibrahim et al. 2024，`arXiv:2403.08763`
- **GaLore**（Zhao et al. 2024，`arXiv:2403.03507`）：梯度低秩投影，省显存；**代码上只需把 AdamW 换成 `GaLoreAdamW`**
- 大规模开源预训练数据集：**Dolma（3 万亿 token）**、The Pile、**RefinedWeb**、**RedPajama**、**FineWeb（15 万亿 token，清洗去重的 CommonCrawl 英文数据）**

#### B.6 第 6 章相关（p295-296）

> [!note] 解码策略补充（第 5 章未讲）
> - **top-p（nucleus）采样**：选**累积概率刚超过阈值 p 的最小 token 集合**；而 **top-k** 是固定取概率最大的 k 个 → top-p 是**自适应**的
> - **beam search**：每步保留得分最高的若干**部分序列**，在效率与质量间权衡（Vijayakumar et al. 2016，`arXiv:1610.02424`）
> - **top-k 原始论文**：Fan et al. 2018，`arXiv:1805.04833`（Hierarchical Neural Story Generation）

- 二分类可以**只用 1 个输出节点**而非 2 个（作者文章 `https://mng.bz/ZEJA`）
- 微调**不同层**的实验：额外实验显示**连最后一个 transformer block 一起微调**能**大幅提升**预测性能（`https://mng.bz/RZJv`）
- 类别不平衡：`imbalanced-learn` 文档
- 分类任务也可以用**编码器模型**（**BERT / RoBERTa**）
- 分类微调时**去掉因果掩码**可进一步提升：Li et al. 2023（`arXiv:2310.01208`）、**LLM2Vec**（`arXiv:2404.05961`）

#### B.7 第 7 章相关（p296-298）

| 数据集 / 模型 | 规模 | 备注 |
|---|---|---|
| **Stanford Alpaca** | 52,000 条指令-响应对 | 最早也最流行的开源指令微调数据集之一 |
| **LIMA** | — | "Less Is More for Alignment"（`arXiv:2305.11206`），**少而精**路线 |
| **UltraChat** | 805,000 条 | Ding et al. 2023，`arXiv:2305.14233` |
| **Alpaca GPT4** | 52,000 条 | 用 **GPT-4** 而非 GPT-3.5 生成的 Alpaca 式数据 |
| **Phi-3** | 3.8B | 指令微调版据称可比 GPT-3.5（`arXiv:2404.14219`） |
| **Magpie** | 300,000 条 | 从已对齐的 Llama-3 **自举合成**指令数据，效果可比原 instruct 版（`arXiv:2406.08464`） |

> [!warning] 与正文做法相反的一派观点（p297）
> **"Instruction Tuning with Loss Over Instructions"**（Shi 2024，`arXiv:2405.14394`）：研究表明**不屏蔽指令与输入**（即让 loss 也作用在指令部分）在多个 NLP 任务和开放式生成基准上**效果更好**，尤其当指令长、输出短，或训练样本少时。
> 而本书第 7 章**屏蔽指令的变体**（附录 C 练习 7.2）打分**低约 4 分**。**这是一处值得自己实测对比的观点分歧。**

- 评估专用开源模型：**Prometheus**（`arXiv:2310.08491`）、**Prometheus 2**（`arXiv:2405.01535`）、**PHUDGE**（`arXiv:2405.08029`）—— 能与 GPT-4 匹敌的长文本评估，但**写作时 Ollama 不支持**，故本书没用
- **"Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?"**（Gekhman et al. 2024，`arXiv:2405.05904`）：LLM 的**事实知识主要在预训练时获得**；微调主要提升**使用知识的效率**；**在微调中注入新知识学得慢，且会增加幻觉倾向**

> [!tip] 偏好微调延伸阅读（作者文章）
> - "LLM Training: [[RLHF]] and Its Alternatives"：`https://mng.bz/ZVPm`
> - "Tips for LLM Pretraining and Evaluating Reward Models"：`https://mng.bz/RNXj`

#### B.8 附录 A 相关（p298-299）

- 更全面的深度学习入门书：**Machine Learning with PyTorch and Scikit-Learn**（Raschka 等，ISBN 978-1801819312）、**Deep Learning with PyTorch**（Stevens 等，ISBN 978-1617295263）
- 张量 15 分钟视频：作者 "Lecture 4.1: Tensors in Deep Learning"
- 模型评估与选择：`arXiv:1811.12808`
- 微积分 refresher：作者免费章节 `https://mng.bz/WEyW`

> [!question] 为什么 PyTorch 不自动调用 `optimizer.zero_grad()`？
> 因为**有些场景确实需要累积梯度**（gradient accumulation，用梯度累积在单 GPU 上模拟大 batch）。PyTorch 把这个选择留给用户。参见作者文章：`https://mng.bz/8wPD`

- 单卡装不下整个模型时的进阶方案 → **FSDP（Fully Sharded Data Parallel）**：`https://mng.bz/EZJR`

### 附录 C Exercise solutions（p300）

> [!abstract] 说明
> 完整代码见 `https://github.com/rasbt/LLMs-from-scratch`。下面只摘**可验证的数值结论与关键代码片段**。

#### C.1 第 2 章（p300-301）

**练习 2.1**：逐个字符串取 token ID，再拼回原文
```python
print(tokenizer.encode("Ak"))   # [33901]
print(tokenizer.encode("w"))    # [86]
print(tokenizer.decode([33901, 86, 343, 86, 220, 959]))   # 'Akwirw ier'
```

**练习 2.2**：`max_length` 与 `stride` 的效果对比

| 配置 | 一个 batch 的样子 |
|---|---|
| `max_length=2, stride=2`（无重叠） | `[[40, 367], [2885, 1464], [1807, 3619], [402, 271]]` |
| `max_length=8, stride=2`（重叠） | 每行是前一行**右移 2 位**的 8 token 窗口：`[[40,367,2885,1464,1807,3619,402,271], [2885,1464,1807,3619,402,271,10899,2138], ...]` |

> [!note] 记牢这条
> **`stride == max_length`** → 窗口**不重叠**；**`stride < max_length`** → 窗口**重叠**，行数变多、数据被更充分利用（但也会有重复）。

#### C.2 第 3 章（p301）

**练习 3.1**：`nn.Parameter` 版与 `nn.Linear` 版权重互转 —— **必须转置**
```python
sa_v1.W_query = torch.nn.Parameter(sa_v2.W_query.weight.T)
sa_v1.W_key   = torch.nn.Parameter(sa_v2.W_key.weight.T)
sa_v1.W_value = torch.nn.Parameter(sa_v2.W_value.weight.T)
```
> [!warning] 为什么是 `.T`？因为 `nn.Linear` 权重存成 `(out_features, in_features)`，而手写版 `W_query` 是 `(d_in, d_out)`。

**练习 3.2**：想让 2 头注意力的**总输出维度 = 2**（与单头一致）→ 把 **`d_out` 设为 1**（`num_heads=2` × `head_dim` = 1×2 = 2）
```python
d_out = 1
mha = MultiHeadAttentionWrapper(d_in, d_out, block_size, 0.0, num_heads=2)
```

**练习 3.3**：最小 GPT-2 的注意力配置
```python
block_size = 1024
d_in, d_out = 768, 768
num_heads = 12        # → head_dim = 768 / 12 = 64
mha = MultiHeadAttention(d_in, d_out, block_size, 0.0, num_heads)
```

#### C.3 第 4 章（p301-304）

**练习 4.1**：一个 TransformerBlock 里 FF 与注意力的参数量
```python
block = TransformerBlock(GPT_CONFIG_124M)
total_params = sum(p.numel() for p in block.ff.parameters())
total_params = sum(p.numel() for p in block.att.parameters())
```

| 模块 | 参数量 | 占比 |
|---|---|---|
| **FeedForward** | **4,722,432** | ≈ 2× |
| **MultiHeadAttention** | **2,360,064** | 1× |

> [!note] 关键结论：**前馈层的参数量约是注意力模块的 2 倍**。
> 推导：FF 有 2 个 Linear（768→3072、3072→768），各 `768×3072 + bias` → `2×(768×3072) + 3072 + 768 = 4,722,432`；
> 注意力有 `W_q/W_k/W_v`（各 `768×768`，无 bias） + `out_proj`（`768×768 + 768`）→ `4×768×768 + 768 = 2,360,064`。

**练习 4.2**：GPT-2 XL（1558M）配置与资源

```python
GPT_CONFIG = GPT_CONFIG_124M.copy()
GPT_CONFIG["emb_dim"] = 1600
GPT_CONFIG["n_layers"] = 48
GPT_CONFIG["n_heads"] = 25
model = GPTModel(GPT_CONFIG)
```

| 指标 | GPT-2 XL |
|---|---|
| 总参数 | **1,637,792,000** |
| 考虑 **weight tying** 后可训练参数 | **1,557,380,800** |
| 模型体积 | **6247.68 MB** |

> [!warning] 原文数字打架（第 3 处）
> 附录 C 这里写 **1,557,380,800 / 1,637,792,000**（对应 1558M），而**第 4 章练习 4.2 正文**给出的是 **1,542M / 1,612M**（书里对 XL 的规模前后用了 1542M 与 1558M 两套数字，见前文已标注的矛盾）。
> 另外 `n_heads=25` 配 `emb_dim=1600` → `head_dim = 64`，**能整除**（`1600/25 = 64`），配置自洽。

**练习 4.3**：把三处 dropout 拆成独立超参

```python
GPT_CONFIG_124M = {
    "vocab_size": 50257, "context_length": 1024, "emb_dim": 768,
    "n_heads": 12, "n_layers": 12,
    "drop_rate_attn": 0.1,       # 多头注意力内部
    "drop_rate_shortcut": 0.1,   # shortcut 连接后
    "drop_rate_emb": 0.1,        # 嵌入层之后
    "qkv_bias": False
}
```

> [!note] 第 4 章用了 **3 处 dropout**：① 嵌入层后 ② shortcut 层 ③ 多头注意力模块内部。拆开后**可以分别调节**。
> 注意 `TransformerBlock.forward` 里 **`self.drop_shortcut` 被复用了两次**（注意力后一次、FFN 后一次）—— 原文代码如此，两个子层共享同一个 dropout 实例。

> [!warning] 原文笔误（附录 C，p304）
> `GPTModel.forward` 最后一行写成 **`return logitss`**（多了一个 s）。正文中应为 `return logits`。这是附录代码里的拼写错误。

#### C.4 第 5 章（p304-306）

**练习 5.1**：temperature 对采样的影响（"pizza" token）

| temperature | "pizza" 被采样次数（1000 次采样中） |
|---|---|
| **0 或 0.1** | **0 次** |
| **5** | **32 次** → 估计概率 **3.2%** |

> [!note] 实际概率是 **4.3%**（存在 `scaled_probas[2][6]` 里）。32/1000 = 3.2% 是**经验估计**，与真实 4.3% 的差距来自采样次数有限。
> 结论：**temperature 越大，低概率 token 越容易被采到**（分布更平）。

**练习 5.2**：top-k 与 temperature 的取舍（**必背的实用准则**）

| 场景 | 设置 | 效果 |
|---|---|---|
| 正式文档/报告、技术分析、**代码生成**、问答与教学内容 | **top-k < 10**，**temperature < 1** | 输出**更可预测、连贯、贴近最可能结果**，精度优先 |
| **头脑风暴、创意写作、小说** | **top-k 20~40**，**temperature > 1** | 更多样、更随机 |

**练习 5.3**：让 `generate` 完全确定的两种方法
1. **`top_k=None` 且不做 temperature scaling**（等价于贪心解码）
2. **`top_k=1`**

**练习 5.4**：从 checkpoint 恢复模型**和优化器**继续训练
```python
checkpoint = torch.load("model_and_optimizer.pth")
model = GPTModel(GPT_CONFIG_124M)
model.load_state_dict(checkpoint["model_state_dict"])
optimizer = torch.optim.AdamW(model.parameters(), lr=5e-4, weight_decay=0.1)
optimizer.load_state_dict(checkpoint["optimizer_state_dict"])
# 然后 train_simple_function(..., num_epochs=1)
```

**练习 5.5**：124M 模型在 "The Verdict" 上的 loss

| 集合 | loss |
|---|---|
| 训练 | **3.7547** |
| 验证 | **3.5596** |

> [!warning] 原文点出的两种解释（必背的"如何判断是否过拟合"）
> 1. **"The Verdict" 不在 GPT-2 预训练数据里** → 模型没有对训练集显式过拟合，train/val 表现**在同一水平**。
>    （val loss 略**低于** train loss 在深度学习中不常见，作者判断是**随机噪声**，因为数据集很小。）
> 2. **"The Verdict" 在 GPT-2 预训练数据里** → 那我们就**无法判断是否过拟合**（因为验证集也被训练过了）。要评估过拟合程度，需要**用 OpenAI 训完 GPT-2 之后才产生的新数据**。
>
> **方法论结论**：用**预训练语料内的文本**做验证集，无法可靠判断过拟合。

**练习 5.6**：换更大的模型只需改两行
```python
hparams, params = download_and_load_gpt2(model_size="1558M", models_dir="gpt2")
model_name = "gpt2-xl (1558M)"
```

#### C.5 第 6 章（p306-307）

| 练习 | 改动 | 测试准确率 |
|---|---|---|
| 正文基线 | 按最长样本 padding | **95.67%** |
| **6.1** | `max_length=1024`（padding 到模型最大长度） | **78.33%** ⬇️ **大幅下降** |
| **6.2** | 删掉冻结代码 → **微调整个模型** | **96.67%** ⬆️ **+1%** |
| **6.3** | `model(input_batch)[:, -1, :]` → `[:, 0, :]`（用**第一个** token） | **75.00%** ⬇️ **暴跌** |

> [!warning] 三个必须记住的实验结论
> 1. **padding 到 1024 会让准确率掉 17 个点**（95.67 → 78.33）→ **别无脑 pad 到 context_length**，应按 batch 内实际最长样本 pad（或用 `allowed_max_length` 截断）。
> 2. **全量微调比只微调最后一块 + 分类头还高 1%**（96.67 vs 95.67）→ 冻结是为了省算力，**不是**为了提性能。
> 3. **用第一个 token 而非最后一个，准确率掉 20 个点**（75.00 vs 95.67）→ **因果（从左到右）模型里，最后一个 token 聚合了全部上下文信息**，这是分类微调必须取最后一个 token 的根本原因。

#### C.6 第 7 章（p307-310）

**练习 7.1**：换成 **Phi-3 prompt 模板**

```python
def format_input(entry):
    instruction_text = (
        f"<|user|>\n{entry['instruction']}"
    )
    input_text = f"\n{entry['input']}" if entry["input"] else ""
    return instruction_text + input_text
```
抽取响应时把 `### Response:` 换成 `<|assistant|>`：
```python
response_text = (
    generated_text[len(input_text):]
    .replace("<|assistant|>:", "")
    .strip()
)
```

> [!note] 结果：**训练约快 17%**（因为模型输入更短），**得分接近 50**，与 Alpaca 风格 prompt **同一水平**。
> 说明：**prompt 模板本身对最终得分影响不大，但对训练速度有影响**（模板越短越省算力）。
> （原文 p307 的模板示意写的是 `<user>` / `<assistant>`，而代码里用的是 `<|user|>` / `<|assistant|>`，两处写法不一致，如实标注。）

**练习 7.2**：**屏蔽指令 token**（让 loss 只作用于响应部分）

```python
class InstructionDataset(Dataset):
    def __init__(self, data, tokenizer):
        self.data = data
        self.instruction_lengths = []     # 新增：记录指令长度
        self.encoded_texts = []
        for entry in data:
            instruction_plus_input = format_input(entry)
            response_text = f"\n\n### Response:\n{entry['output']}"
            full_text = instruction_plus_input + response_text
            self.encoded_texts.append(tokenizer.encode(full_text))
            instruction_length = len(tokenizer.encode(instruction_plus_input))
            self.instruction_lengths.append(instruction_length)

    def __getitem__(self, index):
        return self.instruction_lengths[index], self.encoded_texts[index]

    def __len__(self):
        return len(self.data)
```
collate 函数里加一行关键代码（`batch` 现在是 `(instruction_length, item)` 的 tuple）：
```python
    for instruction_length, item in batch:
        ...
        indices = torch.nonzero(mask).squeeze()
        if indices.numel() > 1:
            targets[indices[1:]] = ignore_index
        targets[:instruction_length-1] = -100   # ← 屏蔽所有指令 token
```

> [!warning] 结果：**屏蔽指令后得分低约 4 分**（用 Ollama Llama 3 评估）。
> 作者说这与 **"Instruction Tuning With Loss Over Instructions"**（`arXiv:2405.14394`）的观察一致 —— 但该论文主张的是**不屏蔽更好**（见附录 B 的标注）。
> **注意**：本书正文默认的 `custom_collate_fn` **只屏蔽 padding、不屏蔽指令**；练习 7.2 是**额外**加屏蔽。

**练习 7.3**：换用**原始 Stanford Alpaca 数据集**
```python
url = "https://raw.githubusercontent.com/tatsu-lab/stanford_alpaca/main/alpaca_data.json"
```
- 52,000 条（**50 倍**于第 7 章的 1,100 条），条目更长 → **强烈建议 GPU**
- OOM 时：`batch_size` 8 → 4 / 2 / 1；`allowed_max_length` 1024 → 512 / 256

**练习 7.4**：用 [[LoRA]] 做指令微调
```python
from appendix_E import LoRALayer, LinearWithLoRA, replace_linear_with_lora

total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Total trainable parameters before: {total_params:,}")
for param in model.parameters():
    param.requires_grad = False
total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Total trainable parameters after: {total_params:,}")     # → 0

replace_linear_with_lora(model, rank=16, alpha=16)
total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Total trainable LoRA parameters: {total_params:,}")
model.to(device)
```

> [!note] LoRA 实测（Nvidia L4 GPU）
> | 配置 | 耗时 | 得分 |
> |---|---|---|
> | 原始全量微调 | **1.80 min** | ~50 |
> | **LoRA（rank=16, alpha=16）** | **1.30 min** | ~50 |
>
> **LoRA 快约 28%，得分基本持平** —— 这就是参数高效微调的价值。

#### C.7 附录 A（p310-312）

**练习 A.1 / A.3**：`NeuralNetwork(2, 2)` 的参数量 = **752**
```python
model = NeuralNetwork(2, 2)
num_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
# 752
```
手算：**2×30 + 30 + 30×20 + 20 + 20×2 + 2 = 752**

| 层 | 计算 | 参数 |
|---|---|---|
| 第 1 隐藏层 | 2 输入 × 30 单元 + 30 偏置 | 90 |
| 第 2 隐藏层 | 30 × 20 + 20 偏置 | 620 |
| 输出层 | 20 × 2 + 2 偏置 | 42 |
| **合计** | | **752** |

**练习 A.2 / A.4**：CPU vs GPU 矩阵乘（V100，`torch.rand(100,200) @ torch.rand(200,300)`）

| 设备 | 耗时 |
|---|---|
| **CPU** | **63.8 μs ± 8.7 μs** |
| **GPU（V100）** | **13.8 μs ± 425 ns** |

> [!warning] 原文重复与编号错乱（附录 C 最后两页）
> 附录 C 里 **Exercise A.1 与 Exercise A.3 内容完全相同**（都是算 752），**Exercise A.2 与 Exercise A.4 内容也完全相同**（都是 CPU vs GPU 计时）。
> 而正文里 **A.3** 是"Listing A.9 的网络有多少参数"、**A.4** 是"对比矩阵乘耗时" —— **附录 C 把两组答案各重复印了两遍**。此处如实标注，不代为统一。

> [!note] 另外注意：正文里 **A.1 / A.2 是安装与环境**练习（p257），并没有"算参数量"和"计时"的含义；附录 C 却把它们答成了 752 与计时。**这是正文练习编号与附录答案编号之间的错位。**

### 附录 D Adding bells and whistles to the training loop（p313）

> [!abstract] 本附录给训练循环加三样东西
> 增强第 5-7 章的预训练与微调训练函数：**① 学习率 warmup ② 余弦衰减 ③ 梯度裁剪**。
> 目的只有一个：**稳定 LLM 训练**。

**初始化（注意 context_length 被缩短）**

```python
import torch
from chapter04 import GPTModel

GPT_CONFIG_124M = {
    "vocab_size": 50257,
    "context_length": 256,     # ← 缩短版（原 1024），为了跑得快
    "emb_dim": 768,
    "n_heads": 12,
    "n_layers": 12,
    "drop_rate": 0.1,
    "qkv_bias": False
}
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
torch.manual_seed(123)
model = GPTModel(GPT_CONFIG_124M)
model.to(device)
model.eval()
```

**数据加载器（90/10 划分）**

```python
from previous_chapters import create_dataloader_v1
train_ratio = 0.90
split_idx = int(train_ratio * len(text_data))
torch.manual_seed(123)

train_loader = create_dataloader_v1(
    text_data[:split_idx],
    batch_size=2,
    max_length=GPT_CONFIG_124M["context_length"],
    stride=GPT_CONFIG_124M["context_length"],   # stride == max_length → 窗口不重叠
    drop_last=True, shuffle=True, num_workers=0
)
val_loader = create_dataloader_v1(
    text_data[split_idx:],
    batch_size=2,
    max_length=GPT_CONFIG_124M["context_length"],
    stride=GPT_CONFIG_124M["context_length"],
    drop_last=False, shuffle=False, num_workers=0
)
```

> [!note] 与第 5 章的差别
> 这里 `stride == max_length` 意味着**切出的窗口完全不重叠**（不会重复看同样的 token）。
> 训练集 `drop_last=True`（丢掉尾 batch 以稳定收敛），验证集 `drop_last=False`、`shuffle=False`（评估要看全、且顺序不影响）。

#### D.1 Learning rate warmup（p314）

> [!abstract] 为什么需要 warmup
> 把学习率从**很低的初始值 `initial_lr`** 逐步提升到**用户设定的峰值 `peak_lr`**。
> **用更小的权重更新起步 → 降低模型在训练早期遭遇"大而不稳定的更新"的风险**。

```python
n_epochs = 15
initial_lr = 0.0001
peak_lr = 0.01
warmup_steps = 20

total_steps = len(train_loader) * n_epochs
warmup_steps = int(0.2 * total_steps)   # 打印 27
```

> [!warning] 原文前后不一致（p315）
> 先写 `warmup_steps = 20`，接着用 `int(0.2 * total_steps)` 算出 **27**，但下一句却写 "This prints 27, meaning that we have **20 warmup steps**..." —— **27 与 20 混用**；图 D.1 的说明也仍按 "20 steps" 描述。此处如实标注。

> [!note] warmup 步数的经验取值
> **总步数的 0.1% ~ 20%**。这里的 `0.2` 是取上限（20%）。

```python
optimizer = torch.optim.AdamW(model.parameters(), weight_decay=0.1)
lr_increment = (peak_lr - initial_lr) / warmup_steps
global_step = -1
track_lrs = []

for epoch in range(n_epochs):
    for input_batch, target_batch in train_loader:
        optimizer.zero_grad()
        global_step += 1
        if global_step < warmup_steps:
            lr = initial_lr + global_step * lr_increment   # 线性上升
        else:
            lr = peak_lr
        for param_group in optimizer.param_groups:
            param_group["lr"] = lr                          # 应用到优化器
        track_lrs.append(optimizer.param_groups[0]["lr"])
```

> [!tip] 改学习率的正确姿势
> 不是重建 optimizer，而是**遍历 `optimizer.param_groups` 并改 `param_group["lr"]`**。
> `global_step` 从 **-1** 开始并在循环开头 `+1`，所以第一次迭代 step = 0。

> [!info] 建议复习原书图表：第 316 页 - 图 D.1
> 学习率**前 20 步线性上升到峰值 0.01**，之后**保持恒定**。
> **核心结论**：纯 warmup 只解决"开头别太猛"，**后面仍要衰减**（见 D.2）。

#### D.2 Cosine decay（p316）

> [!abstract] 为什么需要余弦衰减
> warmup 之后让学习率**沿余弦曲线衰减到接近 0**（半个余弦周期）。
> **逐步放慢权重更新的节奏**，降低**冲过（overshoot）loss 极小值**的风险 → **训练后期的稳定性**。

```python
import math
min_lr = 0.1 * initial_lr
track_lrs = []
lr_increment = (peak_lr - initial_lr) / warmup_steps
global_step = -1

for epoch in range(n_epochs):
    for input_batch, target_batch in train_loader:
        optimizer.zero_grad()
        global_step += 1

        if global_step < warmup_steps:                       # ① 线性 warmup
            lr = initial_lr + global_step * lr_increment
        else:                                                # ② 余弦退火
            progress = ((global_step - warmup_steps) /
                        (total_training_steps - warmup_steps))
            lr = min_lr + (peak_lr - min_lr) * 0.5 * (
                1 + math.cos(math.pi * progress)
            )

        for param_group in optimizer.param_groups:
            param_group["lr"] = lr
        track_lrs.append(optimizer.param_groups[0]["lr"])
```

> [!note] 余弦公式怎么读
> $$\text{lr} = \text{min\_lr} + (\text{peak\_lr} - \text{min\_lr}) \times 0.5 \times \bigl(1 + \cos(\pi \cdot \text{progress})\bigr)$$
> - `progress` ∈ [0, 1]，从 warmup 结束算到训练结束
> - `progress = 0` → $\cos 0 = 1$ → lr = **peak_lr**（峰值）
> - `progress = 1` → $\cos \pi = -1$ → lr = **min_lr**（谷值）
> - 中间是**半周期余弦**的平滑下降
> - 本例 `min_lr = 0.1 * initial_lr`

> [!info] 建议复习原书图表：第 317 页 - 图 D.2
> **先 20 步线性 warmup 冲到峰值 → 再余弦衰减到训练结束时的最小值**。
> **核心结论**：现代 LLM 训练的标准 lr schedule = **linear warmup + cosine decay**。

#### D.3 Gradient clipping（p317）

> [!abstract] 思路
> 设一个**阈值**，梯度模长超过它就被**按比例缩小**到该最大值 → 保证反传时**参数更新始终在可控范围内**。

- PyTorch：`torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)`
- 这里的 **norm 指 L2 范数（欧几里得范数）**：对向量 $v=[v_1,\dots,v_n]$，$|v|_2 = \sqrt{\sum_i v_i^2}$
- **矩阵同理**（把所有元素一起算 L2 范数）
- 缩放因子 = $\dfrac{\text{max\_norm}}{|G|_2}$；例：$|G|_2 = 5$、`max_norm=1` → 因子 $1/5$ → 缩放后 $|G'|_2 = 1$

```python
from chapter05 import calc_loss_batch
torch.manual_seed(123)
model = GPTModel(GPT_CONFIG_124M)
model.to(device)
loss = calc_loss_batch(input_batch, target_batch, model, device)
loss.backward()

def find_highest_gradient(model):
    max_grad = None
    for param in model.parameters():
        if param.grad is not None:
            grad_values = param.grad.data.flatten()
            max_grad_param = grad_values.max()
            if max_grad is None or max_grad_param > max_grad:
                max_grad = max_grad_param
    return max_grad

print(find_highest_gradient(model))                                   # tensor(0.0411)
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
print(find_highest_gradient(model))                                   # tensor(0.0185)
```

| 时刻 | 最大梯度值 |
|---|---|
| 裁剪前 | **0.0411** |
| 裁剪后（`max_norm=1.0`） | **0.0185** |

> [!note] 两个易错点
> 1. `clip_grad_norm_` 是**就地（in-place）修改** `.grad`（函数名末尾的下划线是 PyTorch 的就地约定）。
> 2. 它裁剪的是**所有参数梯度拼起来的整体 L2 范数**，**不是逐元素裁剪** —— 所以单个元素的最大值从 0.0411 降到 0.0185（缩了约 2.2 倍），而非变成 1.0。

#### D.4 The modified training function（p319）

> [!abstract] 三合一：warmup + cosine decay + gradient clipping

```python
from chapter05 import evaluate_model, generate_and_print_sample

def train_model(model, train_loader, val_loader, optimizer, device,
                n_epochs, eval_freq, eval_iter, start_context, tokenizer,
                warmup_steps, initial_lr=3e-05, min_lr=1e-6):
    train_losses, val_losses, track_tokens_seen, track_lrs = [], [], [], []
    tokens_seen, global_step = 0, -1

    peak_lr = optimizer.param_groups[0]["lr"]          # ① 从 optimizer 取峰值 lr
    total_training_steps = len(train_loader) * n_epochs
    lr_increment = (peak_lr - initial_lr) / warmup_steps

    for epoch in range(n_epochs):
        model.train()
        for input_batch, target_batch in train_loader:
            optimizer.zero_grad()
            global_step += 1

            if global_step < warmup_steps:             # ② warmup
                lr = initial_lr + global_step * lr_increment
            else:                                      # ③ cosine decay
                progress = ((global_step - warmup_steps) /
                            (total_training_steps - warmup_steps))
                lr = min_lr + (peak_lr - min_lr) * 0.5 * (
                    1 + math.cos(math.pi * progress))

            for param_group in optimizer.param_groups:
                param_group["lr"] = lr
            track_lrs.append(lr)

            loss = calc_loss_batch(input_batch, target_batch, model, device)
            loss.backward()

            if global_step > warmup_steps:             # ④ 梯度裁剪（warmup 之后才开）
                torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)

            optimizer.step()
            tokens_seen += input_batch.numel()

            if global_step % eval_freq == 0:
                train_loss, val_loss = evaluate_model(
                    model, train_loader, val_loader, device, eval_iter)
                train_losses.append(train_loss)
                val_losses.append(val_loss)
                track_tokens_seen.append(tokens_seen)
                print(f"Ep {epoch+1} (Iter {global_step:06d}): "
                      f"Train loss {train_loss:.3f}, Val loss {val_loss:.3f}")

        generate_and_print_sample(model, tokenizer, device, start_context)

    return train_losses, val_losses, track_tokens_seen, track_lrs
```

> [!warning] 为什么梯度裁剪要 `global_step > warmup_steps` 才开？
> 原文注释写的是 "after the warmup phase **to avoid exploding gradients**"。
> 意图：**warmup 阶段学习率极低，梯度爆炸风险本来就小**，裁剪反而可能干扰起步。
> 注意边界：warmup 分支用的是 `<`，裁剪用的是 `>` → **`global_step == warmup_steps` 这一步既不在 warmup 分支也不裁剪**，是个边界上的小空隙（该步 `lr` 走余弦分支、`progress=0` → lr = peak_lr）。

**实际调用与训练输出**

```python
import tiktoken
torch.manual_seed(123)
model = GPTModel(GPT_CONFIG_124M)
model.to(device)
peak_lr = 5e-4
optimizer = torch.optim.AdamW(model.parameters(), weight_decay=0.1)
tokenizer = tiktoken.get_encoding("gpt2")
n_epochs = 15

train_losses, val_losses, tokens_seen, lrs = train_model(
    model, train_loader, val_loader, optimizer, device, n_epochs=n_epochs,
    eval_freq=5, eval_iter=1, start_context="Every effort moves you",
    tokenizer=tokenizer, warmup_steps=warmup_steps,
    initial_lr=1e-5, min_lr=1e-5
)
```

```
Ep 1 (Iter 000000): Train loss 10.934, Val loss 10.939
Ep 1 (Iter 000005): Train loss 9.151,  Val loss 9.461
Every effort moves you,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,
Ep 2 (Iter 000010): Train loss 7.949,  Val loss 8.184
Ep 2 (Iter 000015): Train loss 6.362,  Val loss 6.876
Every effort moves you,,,,,,,,,,,,,,,,,,, the,,,,,,,,, the,,,,,,,,,,, the,,,,,,,,
...
Ep 15 (Iter 000130): Train loss 0.041, Val loss 6.915
Every effort moves you?"  "Yes--quite insensible to the irony. She wanted him
vindicated--and by me!"  He laughed again, and threw back his head to look up
at the sketch of the donkey. "There were days when I
```

> [!note] 怎么读这个结果（必背的过拟合判据）
> - **Train loss 一路降到 0.041**，但 **Val loss 卡在 6.915** → **典型过拟合**（数据集太小 + 反复迭代 15 个 epoch）
> - **文本质量变化**：第 1 个 epoch 全是逗号 `,,,,,,` → 第 2 个 epoch 出现 `the` → 第 15 个 epoch 已能输出**语法通顺、带引号和人物对话的英文**
> - 说明**训练函数在工作**（它在最小化训练集 loss），但**泛化要靠更大的数据集**
>
> 作者建议：**在更大的文本数据集上训练**，并把这个"高级版训练函数"与第 5 章的 `train_model_simple` 对比。

> [!note] 耗时参考：MacBook Air 或同类笔记本上**约 5 分钟**。
> 另外注意调用时 `initial_lr=1e-5, min_lr=1e-5` —— **两者被设成相同值**，这会让余弦衰减的"谷值"与"初始值"重合（与函数签名默认 `initial_lr=3e-05, min_lr=1e-6` 不同），是作者此处的实际取值，如实记录。

### 附录 E Parameter-efficient fine-tuning with [[LoRA]]（p322）

> [!abstract] LoRA 是什么
> **Low-Rank Adaptation（低秩适配）** 是最广泛使用的**参数高效微调**技术之一：
> **只调整模型权重参数的一小部分**，就能让预训练模型适配特定（通常更小的）数据集。
> "低秩"= 把模型调整**限制在总权重参数空间的一个更低维子空间**中，从而**捕捉权重变化最有影响力的方向**。
> 论文：**Hu et al.**，`https://arxiv.org/abs/2106.09685`
>
> 本附录以**第 6 章的垃圾短信分类**为例；但 **LoRA 同样适用于第 7 章的有监督 指令微调**。

#### E.1 Introduction to LoRA（p322）

**核心公式对比**

| | 常规（全量）微调 | [[LoRA]] |
|---|---|---|
| 权重更新 | $W_{\text{new}} = W + \Delta W$ | $W_{\text{new}} = W + AB \approx W + \Delta W$ |
| 要学的 | **整个 $\Delta W$**（与 $W$ 同尺寸） | 两个**小得多**的矩阵 $A$、$B$ |
| 参数量 | $d \times d$（级别） | $r \times (d + d)$，其中 **$r \ll d$** |

> [!tip] 用分配律理解"为什么等价"
> 设输入为 $x$：
> - 常规微调：$x(W + \Delta W) = xW + x\Delta W$
> - [[LoRA]]：$xW + x(AB)$
>
> 两者形式一致 —— **LoRA 只是把 $x\Delta W$ 这一项换成了低秩近似 $xAB$**。这就是为什么图 E.1 的画法与公式略有不同（作者指出这是**矩阵乘法的分配律**把原始权重与更新量**分开**画了）。

> [!info] 建议复习原书图表：第 323 页 - 图 E.1
> 左：直接用 $\Delta W$ 更新预训练权重 $W$。右：用两个更小的矩阵 $A$、$B$ 近似 $\Delta W$，$AB$ 加到 $W$ 上，**$r$ 是内部维度、可调超参**。
> **核心结论**：**$r$（rank）是控制"多花多少参数换多少适应能力"的旋钮**。

> [!note] LoRA 的第二个好处：**权重可分离**
> LoRA 矩阵可以**与原模型权重分开存放** → **预训练权重完全不变**，LoRA 矩阵**在训练后动态叠加**。
> 实践价值：**为不同客户/应用定制模型时，只需保存很小的 LoRA 矩阵**，不用存多份完整 LLM 副本 → **大幅降低存储、提升可扩展性**。

#### E.2 Preparing the dataset（p324）

```python
from pathlib import Path
import pandas as pd
from ch06 import (
    download_and_unzip_spam_data,
    create_balanced_dataset,
    random_split
)

url = "https://archive.ics.uci.edu/static/public/228/sms+spam+collection.zip"
zip_path = "sms_spam_collection.zip"
extracted_path = "sms_spam_collection"
data_file_path = Path(extracted_path) / "SMSSpamCollection.tsv"

download_and_unzip_spam_data(url, zip_path, extracted_path, data_file_path)
df = pd.read_csv(data_file_path, sep="\t", header=None, names=["Label", "Text"])
balanced_df = create_balanced_dataset(df)
balanced_df["Label"] = balanced_df["Label"].map({"ham": 0, "spam": 1})
train_df, validation_df, test_df = random_split(balanced_df, 0.7, 0.1)
train_df.to_csv("train.csv", index=None)
validation_df.to_csv("validation.csv", index=None)
test_df.to_csv("test.csv", index=None)
```

```python
import torch
from torch.utils.data import Dataset
import tiktoken
from chapter06 import SpamDataset

tokenizer = tiktoken.get_encoding("gpt2")
train_dataset = SpamDataset("train.csv", max_length=None, tokenizer=tokenizer)
val_dataset   = SpamDataset("validation.csv",
                            max_length=train_dataset.max_length, tokenizer=tokenizer)
test_dataset  = SpamDataset("test.csv",
                            max_length=train_dataset.max_length, tokenizer=tokenizer)
```

```python
from torch.utils.data import DataLoader
num_workers = 0
batch_size = 8
torch.manual_seed(123)

train_loader = DataLoader(dataset=train_dataset, batch_size=batch_size,
                          shuffle=True,  num_workers=num_workers, drop_last=True)
val_loader   = DataLoader(dataset=val_dataset,   batch_size=batch_size,
                          num_workers=num_workers, drop_last=False)
test_loader  = DataLoader(dataset=test_dataset,  batch_size=batch_size,
                          num_workers=num_workers, drop_last=False)
```

> [!note] 与第 6 章完全一致的验证数字
> | 项目 | 值 |
> |---|---|
> | batch 形状 | `torch.Size([8, 120])`（8 条 × 120 token） |
> | label 形状 | `torch.Size([8])` |
> | 训练 / 验证 / 测试 batch 数 | **130 / 19 / 38** |
>
> 说明附录 E 复用了第 6 章同一份数据与同一套划分（70/10/20）。

#### E.3 Initializing the model（p326）

```python
from gpt_download import download_and_load_gpt2
from chapter04 import GPTModel
from chapter05 import load_weights_into_gpt

CHOOSE_MODEL = "gpt2-small (124M)"
INPUT_PROMPT = "Every effort moves"
BASE_CONFIG = {
    "vocab_size": 50257,
    "context_length": 1024,
    "drop_rate": 0.0,        # ← 分类微调时用 0
    "qkv_bias": True         # ← 加载 OpenAI 权重必须 True
}

model_configs = {
    "gpt2-small (124M)":   {"emb_dim": 768,  "n_layers": 12, "n_heads": 12},
    "gpt2-medium (355M)":  {"emb_dim": 1024, "n_layers": 24, "n_heads": 16},
    "gpt2-large (774M)":   {"emb_dim": 1280, "n_layers": 36, "n_heads": 20},
    "gpt2-xl (1558M)":     {"emb_dim": 1600, "n_layers": 48, "n_heads": 25},
}
BASE_CONFIG.update(model_configs[CHOOSE_MODEL])

model_size = CHOOSE_MODEL.split(" ")[-1].lstrip("(").rstrip(")")
settings, params = download_and_load_gpt2(model_size=model_size, models_dir="gpt2")
model = GPTModel(BASE_CONFIG)
load_weights_into_gpt(model, params)
model.eval()
```

> [!note] 权重加载是否正确的"冒烟测试"
> ```python
> text_1 = "Every effort moves you"
> token_ids = generate_text_simple(
>     model=model, idx=text_to_token_ids(text_1, tokenizer),
>     max_new_tokens=15, context_size=BASE_CONFIG["context_length"])
> print(token_ids_to_text(token_ids, tokenizer))
> # Every effort moves you forward.
> # The first step is to understand the importance of your work
> ```
> **能生成连贯英文 = 权重加载正确**。这是加载 OpenAI 权重后**必做**的检查。

```python
torch.manual_seed(123)
num_classes = 2
model.out_head = torch.nn.Linear(in_features=768, out_features=num_classes)
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)
```

| 数据集 | 未微调的初始准确率 |
|---|---|
| 训练 | **46.25%** |
| 验证 | **45.00%** |
| 测试 | **48.75%** |

> [!note] 为什么初始准确率在 50% 附近？
> 因为**分类头是随机初始化的**，模型此时**还不能区分 spam / not spam**。这与第 6 章完全一致。

#### E.4 Parameter-efficient fine-tuning with LoRA（p328）

**Step 1：`LoRALayer`（Listing E.5）**

```python
import math

class LoRALayer(torch.nn.Module):
    def __init__(self, in_dim, out_dim, rank, alpha):
        super().__init__()
        self.A = torch.nn.Parameter(torch.empty(in_dim, rank))
        torch.nn.init.kaiming_uniform_(self.A, a=math.sqrt(5))  # 与 Linear 相同的初始化
        self.B = torch.nn.Parameter(torch.zeros(rank, out_dim)) # ← 关键：B 全零
        self.alpha = alpha

    def forward(self, x):
        x = self.alpha * (x @ self.A @ self.B)
        return x
```

| 设定 | 含义 |
|---|---|
| **`rank`（$r$）** | 决定 $A$、$B$ 的**内部维度** → 决定 LoRA 引入的**额外参数量**，在"**适应性** ↔ **效率**"之间权衡 |
| **`alpha`** | 低秩适配输出的**缩放因子** → 决定适配层输出能**在多大程度上影响原层输出**（调节 LoRA 的作用强度） |

> [!warning] 为什么 **`B` 必须初始化为全零**？（必背）
> $B = 0 \Rightarrow AB = 0 \Rightarrow$ **训练开始时 LoRA 分支输出为零**，加零不改变原权重。
> 这保证了**刚插入 LoRA 时模型行为与原模型完全一致**（下文会验证：准确率与第 6 章一模一样）。
> 而 `A` 用 `kaiming_uniform_(a=sqrt(5))`（**PyTorch Linear 层的同款初始化**），保证训练开始时梯度尺度合理。

**Step 2：`LinearWithLoRA`（Listing E.6）**

```python
class LinearWithLoRA(torch.nn.Module):
    def __init__(self, linear, rank, alpha):
        super().__init__()
        self.linear = linear                 # 原 Linear（将被冻结）
        self.lora = LoRALayer(
            linear.in_features, linear.out_features, rank, alpha
        )
    def forward(self, x):
        return self.linear(x) + self.lora(x)     # 原输出 + LoRA 增量
```

**Step 3：递归替换所有 `Linear`（Listing E.6）**

```python
def replace_linear_with_lora(model, rank, alpha):
    for name, module in model.named_children():
        if isinstance(module, torch.nn.Linear):
            setattr(model, name, LinearWithLoRA(module, rank, alpha))
        else:
            replace_linear_with_lora(module, rank, alpha)   # 递归进子模块
```

**Step 4：先冻结，再替换**

```python
total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Total trainable parameters before: {total_params:,}")
for param in model.parameters():
    param.requires_grad = False
total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Total trainable parameters after: {total_params:,}")

replace_linear_with_lora(model, rank=16, alpha=16)
total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"Total trainable LoRA parameters: {total_params:,}")
```

| 阶段 | 可训练参数 |
|---|---|
| 替换前 | **124,441,346** |
| 全部冻结后 | **0** |
| 插入 LoRA（rank=16, alpha=16）后 | **2,666,528** |

> [!note] **参数量减少约 50 倍**（124M → 2.67M）。
> **默认选择：`rank=16, alpha=16`** 是不错的起点；常见做法是**增大 rank**（同时也增加可训练参数）。
> **`alpha` 通常取 rank 的一半、两倍或相等**。

> [!tip] 顺序很重要：**先冻结再替换**
> 因为 `replace_linear_with_lora` 是**递归**的：先冻结全模型 → 替换时新建的 `LoRALayer` 参数默认 `requires_grad=True` → **只有 LoRA 参数可训练**。
> 若先替换再整体冻结，就会把 LoRA 参数也冻住（除非再单独解冻）。
> 注意第 7 章练习 7.4 用的也是这个顺序。

**Step 5：确认替换生效**

```
GPTModel(
  (tok_emb): Embedding(50257, 768)
  (pos_emb): Embedding(1024, 768)
  (drop_emb): Dropout(p=0.0, inplace=False)
  (trf_blocks): Sequential(
    ...
    (11): TransformerBlock(
      (att): MultiHeadAttention(
        (W_query): LinearWithLoRA(
          (linear): Linear(in_features=768, out_features=768, bias=True)
          (lora): LoRALayer()
        )
        (W_key): LinearWithLoRA(...)
        (W_value): LinearWithLoRA(...)
        (out_proj): LinearWithLoRA(...)
        (dropout): Dropout(p=0.0, inplace=False)
      )
      (ff): FeedForward(
        (layers): Sequential(
          (0): LinearWithLoRA( (linear): Linear(in_features=768, out_features=3072, bias=True) (lora): LoRALayer() )
          (1): GELU()
          (2): LinearWithLoRA( (linear): Linear(in_features=3072, out_features=768, bias=True) (lora): LoRALayer() )
        )
      )
      (norm1): LayerNorm()
      (norm2): LayerNorm()
      (drop_resid): Dropout(p=0.0, inplace=False)
    )
  )
  (final_norm): LayerNorm()
  (out_head): LinearWithLoRA(
    (linear): Linear(in_features=768, out_features=2, bias=True)
    (lora): LoRALayer()
  )
)
```

> [!info] 建议复习原书图表：第 331 页 - 图 E.4
> GPT 架构中被替换成 `LinearWithLoRA` 的位置：**多头注意力（`W_query`/`W_key`/`W_value`/`out_proj`）、前馈模块（两个 Linear）、以及输出层 `out_head`**。
> **核心结论**：LoRA 覆盖**所有 Linear 层**（嵌入层是 `nn.Embedding`，不替换）。

> [!note] 插入 LoRA 后、微调前的准确率 = **46.25% / 45.00% / 48.75%**，**与第 6 章完全相同**。
> 这正是 **`B` 全零初始化**带来的保证 —— **加零不改变原权重**。

**Step 6：训练（Listing E.7）**

```python
import time
from chapter06 import train_classifier_simple

start_time = time.time()
torch.manual_seed(123)
optimizer = torch.optim.AdamW(model.parameters(), lr=5e-5, weight_decay=0.1)
num_epochs = 5

train_losses, val_losses, train_accs, val_accs, examples_seen = \
    train_classifier_simple(
        model, train_loader, val_loader, optimizer, device,
        num_epochs=num_epochs, eval_freq=50, eval_iter=5,
        tokenizer=tokenizer
    )

end_time = time.time()
execution_time_minutes = (end_time - start_time) / 60
print(f"Training completed in {execution_time_minutes:.2f} minutes.")
```

```
Ep 1 (Step 000000): Train loss 3.820, Val loss 3.462
Ep 1 (Step 000050): Train loss 0.396, Val loss 0.364
Ep 1 (Step 000100): Train loss 0.111, Val loss 0.229
Training accuracy: 97.50% | Validation accuracy: 95.00%
Ep 2 (Step 000150): Train loss 0.135, Val loss 0.073
Ep 2 (Step 000200): Train loss 0.008, Val loss 0.052
Ep 2 (Step 000250): Train loss 0.021, Val loss 0.179
Training accuracy: 97.50% | Validation accuracy: 97.50%
Ep 3 (Step 000300): Train loss 0.096, Val loss 0.080
Ep 3 (Step 000350): Train loss 0.010, Val loss 0.116
Training accuracy: 97.50% | Validation accuracy: 95.00%
Ep 4 (Step 000400): Train loss 0.003, Val loss 0.151
Ep 4 (Step 000450): Train loss 0.008, Val loss 0.077
Ep 4 (Step 000500): Train loss 0.001, Val loss 0.147
Training accuracy: 100.00% | Validation accuracy: 97.50%
Ep 5 (Step 000550): Train loss 0.007, Val loss 0.094
Ep 5 (Step 000600): Train loss 0.000, Val loss 0.056
Training accuracy: 100.00% | Validation accuracy: 97.50%
Training completed in 12.10 minutes.
```

**最终全量评估结果**

| 数据集 | 准确率 |
|---|---|
| 训练 | **100.00%** |
| 验证 | **96.64%** |
| 测试 | **98.00%** |

> [!warning] 原文自相矛盾（p336）
> 打印出来的测试准确率是 **98.00%**，但紧随其后的散文却写 "the slightly lower validation and test accuracies (**96.64% and 97.33%**, respectively)"。
> **98.00 与 97.33 对不上**。此处如实标注两个数字，**不代为统一**。
> （另外图 E.5 的图注写 "over **six epochs**"，而代码里 `num_epochs = 5`，也是一处不一致。）

> [!note] LoRA 训练**更慢**还是更快？（重要且反直觉）
> 作者原话：**"Training the model with LoRA took longer than training it without LoRA (see chapter 6) because the LoRA layers introduce an additional computation during the forward pass."**
> - **小模型（124M）**：LoRA **更慢**（本例 **12.10 分钟**，M3 MacBook Air；V100/A100 上 **不到半分钟**），因为前向多了一次 `x @ A @ B`
> - **大模型**：LoRA **通常更快**，因为**反传（backpropagation）才是主要开销**，而 LoRA 大幅减少了需要反传的参数
>
> 这与第 7 章练习 7.4 的实测（**L4 GPU 上 LoRA 1.30 min vs 原始 1.80 min，快约 28%**）**方向一致** —— 那里用的是 355M 模型。

> [!tip] LoRA 的核心收益总结
> 用 **2.7M** 个 LoRA 权重（而非 124M 个原模型权重）微调，就达到了 **训练 100% / 验证 96.64% / 测试 98.00%** —— **效果几乎无损，参数量降 50 倍**。
> 再加上 **LoRA 权重可分离存储**，这就是它成为最流行 PEFT 方法的原因。

---

> [!info] 书末索引（p337 起）
> 原书 p337 之后是 **Index**（按主题/符号/数字的页码索引），属于检索工具而非知识点，**本笔记不逐条展开**。
> 快速定位示例：`<|endoftext|>` token → p34；`<|unk|>` tokens → p29-31, 34；**BPE** → p32-35；causal attention → p74-82；multi-head attention → p82-91；AdamW → p148, 294；alpha scaling factor → p328。

## 复习检查清单

> [!question] 1. LLM 开发的三阶段九步骤是什么？每步在哪一章？
> Stage 1（①数据准备与采样 ch2、②[[注意力机制]] ch3、③LLM 架构 ch4）→ Stage 2 基础模型（④预训练 ch5、⑤训练循环 ch5、⑥模型评估 ch5、⑦加载预训练权重 ch5）→ Stage 3（⑧分类微调 ch6 → 分类器；⑨**指令微调** ch7 → 个人助理）。

> [!question] 2. 为什么现代 LLM 几乎都是**仅解码器**的 GPT 架构，而不是编码器-解码器？
> 原始 Transformer 是为**机器翻译**设计的编码器-解码器结构；而 **BERT（仅编码器）靠掩码词预测**，难以直接做文本生成；**GPT（仅解码器）的下一词预测天然适合生成**，且被证明**能涌现**出翻译等任务能力，无需专门架构。

> [!question] 3. `SimpleTokenizerV1` 的正则是什么？V2 修了什么？未知词怎么兜底？
> `re.split(r'([,.:;?_!"()\']|--|\s)')`。V2 补上了 V1 缺的标点。**未知词用 `<|unk|>` 兜底**（否则 `vocab[token]` 会 KeyError）；训练时**必须过滤或替换**掉未登录词。

> [!question] 4. `GPTDatasetV1` 的 `max_length` 与 `stride` 分别管什么？`stride == max_length` 意味着什么？
> `max_length` = 每个输入序列的 token 数（= 上下文窗口）；`stride` = 滑动窗口的步长。
> **`stride == max_length` → 窗口完全不重叠**；`stride < max_length` → 重叠、样本更多但有重复。
> 输入-目标是**右移一位**：`inputs = chunk[:-1]`、`targets = chunk[1:]`。

> [!question] 5. 输入嵌入张量的最终形状是什么？token embedding 与 position embedding 怎么结合？
> 最终 **`[batch_size, num_tokens, emb_dim]`**（如 `[8, 256, 768]`）。
> token embedding（`nn.Embedding(vocab_size, emb_dim)` 查表）+ position embedding（`nn.Embedding(context_length, emb_dim)`，**GPT 用可学习的绝对位置嵌入**）→ **逐元素相加**。

> [!question] 6. 从"简化自注意力"到"**多头注意力**"，四种变体依次加了什么？
> ① 简化自注意力（**无可训练权重**，只算 $\omega = x \cdot x^\top$ 再 softmax）
> ② **自注意力**：引入 $W_q/W_k/W_v$，**缩放点积** $\text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$
> ③ **因果注意力**：上三角掩码（`torch.triu(diagonal=1)` + `masked_fill_` 置 `-inf`）+ dropout
> ④ **多头注意力**：把 $d_{out}$ 切成 `num_heads` 份并行算，再拼回 + `out_proj`

> [!question] 7. 为什么注意力分数要除以 $\sqrt{d_k}$？
> 防止 $d_k$ 大时点积方差过大 → softmax 饱和、梯度消失。

> [!question] 8. **多头注意力** 里为什么要 `.contiguous()` 才能 `.view()`？
> `transpose(1, 2)` 后张量在内存中**不再连续**，而 **`.view()` 要求连续**（否则报错）；`.reshape()` 会自动拷贝所以不会报错。

> [!question] 9. **层归一化** 的公式是什么？为什么 `unbiased=False`？GPT-2 用 Pre-LN 还是 Post-LN？
> $\text{LayerNorm}(x) = \gamma \odot \dfrac{x - \mu}{\sqrt{\sigma^2 + \varepsilon}} + \beta$
> `unbiased=False` 是为了**与 GPT-2 原始实现一致**（PyTorch 默认方差用无偏估计，OpenAI 用的是有偏）。
> **GPT-2 及更新的 LLM 用 Pre-LN**（注意力/FFN **之前**归一化），原 Transformer 用 Post-LN。

> [!question] 10. 124M GPT 模型的配置是什么？为什么前馈层要扩维 4 倍？
> `vocab_size=50257, context_length=1024, emb_dim=768, n_heads=12, n_layers=12, drop_rate=0.1, qkv_bias=False`。
> FFN 扩到 `4 × emb_dim`（768→3072）是 GPT 的惯例；代价是 **FF 模块参数量约为注意力模块的 2 倍**（4,722,432 vs 2,360,064）。

> [!question] 11. 怎么判断模型在过拟合？第 5 章与附录 D 各举一个证据。
> **train loss 持续下降、val loss 走平或回升**。
> - 第 5 章：小数据集上 train↓ 而 val 平
> - 附录 D：15 个 epoch 后 **train loss 0.041 vs val loss 6.915**
> 注意附录 C 练习 5.5 的提醒：**如果验证文本出现在预训练语料里，就根本无法判断是否过拟合**。

> [!question] 12. temperature 与 top-k 各自怎么影响生成？想要"确定"的输出该怎么做？
> **$T<1$** → 分布更尖锐（更保守）；**$T>1$** → 更均匀（更多样）。
> **top-k** → 只保留概率最大的 k 个，其余置 `-inf`。
> 要完全确定：**`top_k=None` 且不做 temperature scaling**，或 **`top_k=1`**。
> 代码生成/问答用 **top-k<10、T<1**；头脑风暴用 **top-k 20-40、T>1**。

> [!question] 13. 分类微调为什么必须取**最后一个 token** 的输出？
> 因为 GPT 是**因果（从左到右）模型**，最后一个 token 聚合了**全部上下文信息**。
> 附录 C 练习 6.3 实测：改用 `[:, 0, :]` 后准确率从 **95.67% 暴跌到 75.00%**。

> [!question] 14. 分类微调里"冻结"到底冻的是什么？全量微调效果如何？
> 只训练 **`out_head` + 最后一个 `trf_blocks` + `final_norm`**，其余 `requires_grad=False`。
> 附录 C 练习 6.2：**全量微调反而高 1%**（96.67% vs 95.67%）→ **冻结是为了省算力，不是为了提性能**。

> [!question] 15. **指令微调** 的 `custom_collate_fn` 里 `-100` 是干嘛的？为什么"只保留第一个 EOS"？
> `-100` 是 PyTorch 交叉熵的 **`ignore_index`**，用来**屏蔽 padding token 对 loss 的贡献**。
> "只保留第一个 50256"（`targets[indices[1:]] = ignore_index`）是为了**让模型学会生成一次 EOS 就停**，而不是被"继续生成一堆 EOS"的梯度反复强化。

> [!question] 16. 为什么指令微调的评估不像分类那样直白？本书怎么解决的？
> 分类只需算正确率；而**指令跟随/对话质量无法用单一指标衡量**。三大类基准：**MMLU**（知识，多选题）、**LMSYS chatbot arena**（人类偏好）、**AlpacaEval**（用另一个 LLM 自动评）。
> 本书做法：**用 Ollama 本地跑 Llama 3 8B 当裁判**，让它在 0-100 之间打分 → 全书微调模型 **平均 50.32 分**（对照：Llama 3 8B base **58.51**、instruct **82.6**）。

> [!question] 17. [[LoRA]] 的三个关键设计是什么？为什么 `B` 要全零初始化？
> ① $W_{\text{new}} = W + AB$，用**低秩**近似 $\Delta W$；
> ② **rank $r$** 控制参数量，**alpha** 控制适配强度（默认 `rank=16, alpha=16`）；
> ③ **先冻结全模型，再递归替换所有 `nn.Linear`**。
> **`B` 全零 → 训练开始时 $AB = 0$**，加零不改变原权重 → **插入 LoRA 后模型行为与原模型完全一致**（本例验证：准确率仍是 46.25/45.00/48.75）。

> [!question] 18. LoRA 让训练变快还是变慢？
> **小模型变慢**（前向多了一次 `x @ A @ B`；124M 在 M3 上 12.10 分钟），**大模型变快**（反传才是主要开销，LoRA 大幅减少需反传的参数；第 7 章 355M 在 L4 上 **1.30 min vs 1.80 min，快约 28%**）。

> [!question] 19. 学习率 warmup + cosine decay 的公式与理由？
> warmup：$\text{lr} = \text{initial\_lr} + \text{step} \times \frac{\text{peak\_lr} - \text{initial\_lr}}{\text{warmup\_steps}}$（**避免训练早期的大幅不稳定更新**）
> cosine：$\text{lr} = \text{min\_lr} + (\text{peak\_lr} - \text{min\_lr}) \times 0.5 \times (1 + \cos(\pi \cdot \text{progress}))$（**放慢更新节奏、避免冲过 loss 极小值**）
> warmup 步数经验值 = **总步数的 0.1% ~ 20%**。

> [!question] 20. 梯度裁剪 `clip_grad_norm_(max_norm=1.0)` 裁的是什么？本例数值变化？
> 裁的是**所有参数梯度拼起来的整体 L2 范数**（**不是逐元素裁剪**），超过阈值就按 $\frac{\text{max\_norm}}{|G|_2}$ 整体缩放。
> 本例最大单元素梯度 **0.0411 → 0.0185**。注意它是 **in-place** 修改 `.grad`（下划线命名约定）。

## 相关笔记

> [!note] 本笔记涉及的核心概念（建议在 Vault 中建立/互链）
> - **自注意力** — scaled dot-product attention，第 3 章核心
> - **多头注意力** — `MultiHeadAttention`，第 3 章 3.5
> - [[注意力机制]] — 从 Bahdanau 到 [[Transformer]] 的演进
> - **层归一化** — Pre-LN vs Post-LN、RMSNorm
> - [[Transformer]] — 编码器/解码器、BERT vs GPT
> - **BPE** — 字节对编码分词，第 2 章 2.5
> - [[嵌入]] — token embedding + 绝对位置嵌入
> - [[LoRA]] — 参数高效微调，附录 E
> - **指令微调** — Alpaca 模板、`-100` 掩码、Ollama 自动评估
> - [[RLHF]] / [[DPO]] — 指令微调之后的**偏好微调**（7.9.1）
> - **RNN** — 被注意力机制取代的序列建模路线
> - **PyTorch** — 张量、autograd、Dataset/DataLoader、DDP（附录 A）
> - [[过拟合]] — train/val loss 判据、dropout、weight decay
> - **梯度消失** — shortcut 连接、LayerNorm 的动机








