---
title: "Hands-On Large Language Models（Jay Alammar, Maarten Grootendorst）"
source: "fcf0e662b07725fb.txt"
author: "Jay Alammar, Maarten Grootendorst"
tags:
  - AI
  - 大模型
  - LLM
  - NLP
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 55
status: 精读完成
rating: 核心必复习
source_chars: 310897
---

# Hands-On Large Language Models（Jay Alammar, Maarten Grootendorst）

> [!abstract] 全文主线
> 一本**实战导向**的 LLM 书，不堆数学，而是用可运行代码讲清「如何用预训练大模型做分类、搜索、聚类、生成、多模态、分词、训练嵌入」。核心范式贯穿全书：**把文本变成数值向量（[[嵌入]]）→ 在向量空间做相似度/分类/聚类/生成**。
> 七章可用内容（早期发行版，部分章节标注 unavailable）：① 文本分类（监督 / 零样本 / NLI / GPT 生成式）；② 语义搜索；③ 文本聚类与主题建模（BERTopic）；④ 用 GPT 生成文本（prompt / CoT）；⑤ 多模态大模型（CLIP / BLIP-2）；⑥ 词元与词元嵌入（**分词器**）；⑦ 自建文本嵌入模型（Sentence-Transformers）。
> 反复出现的结论：**预训练 BERT 类擅长微调专精任务（specialization），GPT 类擅长泛化零样本（generalization）**；零样本用嵌入 + 余弦相似度即可达到接近监督的 F1。

---

## 章节目录

> [!info] 本书早期发行版目录（标注 unavailable 的章节语料缺失，未纳入本笔记）
> - Chapter 1. Categorizing Text（p8）— 文本分类
> - Chapter 2. Semantic Search（p1060）— 语义搜索
> - Chapter 3. Text Clustering and Topic Modeling（p1814）— 聚类与主题建模
> - Chapter 4. Text Generation with GPT（p3210）— GPT 文本生成
> - Chapter 5. Multimodal Large Language Models（p4289）— 多模态
> - Chapter 6. Tokens & Token Embeddings（p5189）— 词元与词元嵌入
> - Chapter 7. Creating Text Embedding Models（p6319）— 自建嵌入模型

---

### Chapter 1. Categorizing Text（p8）

> [!abstract] 本章主线
> 文本分类是 NLP 最常见任务。本章按「需要多少标注数据」从易到难铺开四条路线：**全监督（冻结 BERT / SBERT+逻辑回归）→ 零样本（嵌入余弦相似度 / NLI）→ 生成式（GPT prompt 零样本 / 少样本）→ NER（SpaCy+GPT）**。同一 Rotten Tomatoes 影评数据集上，F1 从 0.81 一路到 0.92，说明标注越少、模型越大，差距越小。

#### Supervised Text Classification（p9）

> [!tip] 本章定位
> 全监督是「每个输入都有目标类别」的最常用方法。标准流水线：`文本 → 特征提取（LLM）→ 数值表示 → 分类器（神经网络/逻辑回归/XGBoost）`。

**是否微调 LLM 的两种选择**：
- **冻结（freeze）层**：训练时 LLM 权重不更新，只训分类头，训练快但精度略低。
- **解冻（unfreeze）部分层**：让 LLM 针对该分类任务微调，精度更高（详见 Chapter 10 Fine-Tuning）。

> [!note] 核心考点：BERT-base 与 GPT 的定位差异
> **BERT 类（编码器）擅长被微调到特定任务**；**GPT 类（解码器）擅长广泛零样本泛化**——本质是 *specialization vs generalization*。

**基线模型选型（作者推荐 solid baselines，可替换 `bert-base-cased`）**：

| 模型 | 说明 |
|---|---|
| `bert-base-uncased` / `bert-base-cased` | 原始 BERT，cased 保留大小写 |
| `roberta-base` | 更稳的 BERT 变体 |
| `distilbert-base-uncased` | 蒸馏版，更小更快 |
| `deberta-base` | 性能更强的编码器 |
| `bert-tiny` | 极小模型 |
| `albert-base-v2` | 参数共享的轻量版 |

> [!tip] 数据
> 全章用 HuggingFace `rotten_tomatoes` 数据集：约 **5000 条正面 + 5000 条负面**影评。加载为 pandas 便于操作。

```python
import pandas as pd
from datasets import load_dataset
tomatoes = load_dataset("rotten_tomatoes")

# Pandas for easier control
train_df = pd.DataFrame(tomatoes["train"])
eval_df = pd.DataFrame(tomatoes["test"])
```

##### Classification Head（p15）

> [!note] 两步法（Figure 1-4 / 1-5 / 1-6）
> 1. 用预训练 LLM（如 BERT）把文本转成数值表示，**冻结**权重（训练快、精度略低）。
> 2. 在 LLM 之上接一个**分类头（classification head）**，通常是单层线性层（+ dropout），微调它。
> 二者合起来 = 预训练 LLM + 线性层，特征提取与分类一体。

**simpletransformers 示例（只训分类层，F1 = 0.85）**：

```python
from simpletransformers.classification import ClassificationModel
import numpy as np
from sklearn.metrics import f1_score

# Train only the classifier layers
model_args = ClassificationArgs()
model_args.train_custom_parameters_only = True
model_args.custom_parameter_groups = [
    {"params": ["classifier.weight"], "lr": 1e-3},
    {"params": ["classifier.bias"],   "lr": 1e-3, "weight_decay": 0.0},
]

# Initializing pre-trained BERT model
model = ClassificationModel("bert", "bert-base-cased", args=model_args)

# Train the model
model.train_model(train_df)

# Predict unseen instances
result, model_outputs, wrong_predictions = model.predict(eval_df["text"])
y_pred = np.argmax(model_outputs, axis=1)
```

评估结果（`eval_df.label` vs `y_pred`）：

```
              precision  recall  f1-score  support
           0       0.84    0.86      0.85       xx
           1       0.86    0.83      0.84       xx
    accuracy                           0.85
   macro avg       0.85    0.85      0.85
weighted avg       0.85    0.85      0.85
```

> [!note] 结论
> 冻结 BERT + 线性分类头，无需微调 LLM 即得 **F1 = 0.85**，作为后续所有示例的基线。

##### Pre-Trained Embeddings（p22）

> [!tip] 与 Classification Head 的区别
> 这里把**特征提取与分类彻底分离**：用专门为生成嵌入训练的 **SBERT** 抽特征，再把嵌入喂给**逻辑回归**（或决策树/神经网络）分类。

**SBERT + LogisticRegression 示例（每条样本 768 维，F1 = 0.85）**：

```python
from sentence_transformers import SentenceTransformer
from sklearn.linear_model import LogisticRegression

model = SentenceTransformer('all-mpnet-base-v2')
train_embeddings = model.encode(train_df.text)   # 每条 768 维
eval_embeddings  = model.encode(eval_df.text)

clf = LogisticRegression(random_state=42).fit(train_embeddings, train_df.label)
y_pred = clf.predict(eval_embeddings)
```

> [!note] 结论
> 不微调 LLM，仅用 `all-mpnet-base-v2` + 逻辑回归即得 **F1 = 0.85**，且模型比上例小得多——证明「好的嵌入 + 简单分类器」即可达到监督微调水平。

#### Zero-shot Classification（p26）

> [!abstract] 本段主线
> 没有标注数据时怎么办？两条零样本路线：① 给标签写**描述**并用余弦相似度匹配；② 用 **NLI** 把文档当前提、标签当假设，判蕴含/矛盾。

##### Pre-Trained Embeddings（标签描述 + 余弦相似度）（p27）

原理（Figure 1-11 / 1-12 / 1-13）：
1. 给每个标签写一句自然语言描述（如 `"A negative movie review"`），用 sentence-transformers 嵌入。
2. 文档也嵌入，文档与每个标签做**余弦相似度**，取最高者。

$$\text{cosine}(a,b)=\frac{a \cdot b}{\lVert a\rVert\,\lVert b\rVert}$$

> [!note] 余弦相似度
> 两向量夹角的余弦，值越大越相似。本书后续大量使用，是嵌入空间比对的基础度量。

```python
from sentence_transformers import SentenceTransformer
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity

# Create embeddings for the input documents
model = SentenceTransformer('all-mpnet-base-v2')
eval_embeddings = model.encode(eval_df.text)

# Create embeddings for our labels
label_embeddings = model.encode(["A negative review", "A positive review"])

# Find the best matching label for each document
sim_matrix = cosine_similarity(eval_embeddings, label_embeddings)
y_pred = np.argmax(sim_matrix, axis=1)
```

> [!note] 结果对比（零样本，改标签措辞即涨点）
> | 标签描述 | accuracy | macro-F1 |
> |---|---|---|
> | `"A negative/positive review"` | 0.81 | 0.81 |
> | `"A very negative/positive movie review"` | **0.83** | **0.83** |
> 仅改标签措辞，F1 就明显提升——说明**标签描述越贴合数据分布，嵌入越准**。

> [!tip] 进阶
> 有少量标注样本时，可把标注样本嵌入与标签嵌入平均，或做多种表示投票，把零样本变成**少样本**。

##### Natural Language Inference（p35）

> [!note] NLI 原理
> **自然语言推理**：给定前提（premise）判断假设（hypothesis）是真（entailment）还是假（contradiction）。用于零样本分类：文档当 premise，标签描述当 hypothesis（如 `"This example is a positive movie review"`），entailment → 正类，contradiction → 负类。

```python
from transformers import pipeline

# Pre-trained MNLI model (训练于 40 万+ premise/hypothesis 对)
pipe = pipeline(model="facebook/bart-large-mnli")

# Candidate labels
candidate_labels_dict = {"negative movie review": 0, "positive movie review": 1}
candidate_labels = ["negative movie review", "positive movie review"]

# Create predictions
predictions = pipe(eval_df.text.values.tolist(), candidate_labels=candidate_labels)
y_pred = [candidate_labels_dict[p["label"]] for p in predictions]
```

> [!note] 结果
> `bart-large-mnli` 零样本 **F1 = 0.81**（无需任何训练）。改候选标签为纯 `"negative"/"positive"` 可能波动。

> [!tip] 另一个好模型
> sentence-transformers 的 cross-encoder `cross-encoder/nli-deberta-base` 天然适合 premise/hypothesis 对形式的零样本分类。

#### Classification with Generative Models（p39）

> [!abstract] 本段主线
> 用 GPT 类生成式模型做分类，不微调，而是**引导（prompt engineering）**模型给出目标答案。核心是 **in-context learning（上下文学习）**：不更新参数，仅靠 prompt 里的示例让模型「现学现用」。

##### In-Context Learning（p40）

> [!warning] 易错点
> 所谓「学习」是加引号的——模型参数**并未更新**，每次都要在 prompt 里重复提供示例。模型大、难以在消费级硬件微调，故优化 prompt 成本低、门槛低。

**GPT 预测函数（带 tenacity 指数退避重试，应对限流）**：

```python
from tenacity import retry, stop_after_attempt, wait_random_exponential
import openai

@retry(wait=wait_random_exponential(min=1, max=60), stop=stop_after_attempt(6))
def gpt_prediction(prompt, document, model="gpt-3.5-turbo"):
    messages = [
        {"role": "system",    "content": "You are a helpful assistant."},
        {"role": "user",      "content": prompt.replace("[DOCUMENT]", document)},
    ]
    response = openai.ChatCompletion.create(model=model, messages=messages)
    return response["choices"][0]["message"]["content"]

import openai
openai.api_key = "sk-..."   # 用环境变量更安全
```

> [!warning] 成本控制
> 外部 API（OpenAI/Cohere）调用频繁会快速烧钱，务必关注用量；用 `tenacity` 做**指数退避（exponential backoff）**重试限流错误。

##### Zero-shot Classification with GPT（p44）

```python
# Define a zero-shot prompt as a base
zeroshot_prompt = """Predict whether the following review is positive or negative.
[DOCUMENT]
If it is positive say 1 and if it is negative say 0. Do not say anything else."""
```

> [!note] 关键技巧
> 显式要求「不要说别的，只回 0/1」，否则 GPT 会输出大段解释，不利于程序化评估。注意 **token 上限**——整本书塞不进 prompt，但影评通常很短。

对整个 eval 集跑（需约 300 次 API 请求）：**F1 = 0.91**。

> [!note] 重要结论
> 零样本 GPT 已达 **F1 = 0.91**，全章最高，且完全未微调。但作者提醒：**微调通常优于 in-context learning**，尤其是领域专属数据。

##### Few-shot Classification with GPT（p47）

在 prompt 里加每类 2 个手工示例，引导更准：

```python
# Define a few-shot prompt as a base
fewshot_prompt = """Predict whether the following review is positive or negative.
[DOCUMENT]
Examples of negative reviews are:
- a film really has to be exceptional to justify ...
- the film, like jimmy's routines, could use a ...
Examples of positive reviews are:
- very predictable but still entertaining
- a solid examination of the male midlife crisis ...
If it is positive say 1 and if it is negative say 0. Do not say anything else."""
```

全 eval 集结果：**F1 = 0.92**（较零样本 +0.01，因任务本身不难、零样本已很高）。

> [!tip] 多标签
> 扩展 prompt 让模型返回「一个或多个用逗号分隔的标签」即可做多标签分类。

#### Named Entity Recognition（p50）

> [!note] NER = token 分类
> 不从整篇抽类别，而是识别文本中的实体（token / token 组）。用 **SpaCy** 框架接 OpenAI GPT-3.5-turbo 后端，无需训练即可抽自定义实体。

```python
import os, spacy
os.environ['OPENAI_API_KEY'] = "sk-..."

nlp = spacy.blank("en")

# Create a Named Entity Recognition Task and define labels
task = {"task": {"@llm_tasks": "spacy.NER.v1",
                 "labels": "DATE,AGE,LOCATION,DISEASE,SYMPTOM"}}

# Choose which backend to use
backend = {"backend": {"@llm_backends": "spacy.REST.v1",
                       "api": "OpenAI",
                       "config": {"model": "gpt-3.5-turbo"}}}

# Combine configurations and create SpaCy pipeline
config = task | backend
nlp.add_pipe("llm", config=config)

doc = nlp("On February 11, 2020, a 73-year-old ...")
# Display entities
from spacy import displacy
from IPython.core.display import display, HTML
html = displacy.render(doc, style="ent")
display(HTML(html))
```

> [!info] 建议复习原书图表：Figure 1-18（p53）
> SpaCy 用 GPT-3.5 抽实体的可视化输出；核心结论是**零训练即可正确识别自定义实体 DATE/AGE/LOCATION/DISEASE/SYMPTOM**，证明生成式 LLM 做 NER 开箱即用。

#### Summary（p54）

> [!note] 本章核心结论
> - 分类路线按「标注需求」从多到少：全监督（冻结/分离）→ 零样本（嵌入余弦 / NLI）→ 生成式（GPT 零/少样本）→ NER。
> - 同一数据集 F1：监督 0.85 ≈ SBERT+LR 0.85 < 零样本嵌入 0.81/0.83 < NLI 0.81 < **GPT 零样本 0.91 < GPT 少样本 0.92**。
> - 标签措辞、示例质量对零/少样本影响显著；**微调通常仍优于 in-context learning**。

### Chapter 2. Semantic Search（p56）

> [!abstract] 本章主线
> 搜索是 LLM 最早大规模落地的场景。三大类语义搜索：**Dense Retrieval（稠密检索，嵌入+近邻）**、**Reranking（重排序，cross-encoder 打相关性分）**、**Generative Search（生成式，RAG 引用来源）**。三者可串成同一流水线：检索 → 重排 → 生成。评价用 IR 指标 **MAP / nDCG**。

#### Three Major Categories of Language-Model-based Search Systems（p57）

| 类别 | 机制 | 关键图 |
|---|---|---|
| 1. Dense Retrieval | 把 query 和文档都转嵌入，取**最近邻** | Figure 2-1 |
| 2. Reranking | 流水线后续步，对候选结果打相关性分并**重排** | Figure 2-2 |
| 3. Generative Search | 末端用生成模型**直接生成答案**并引用来源 | Figure 2-3 |

> [!note] 三者可组合
> 真实系统常是「稠密检索（第一阶段）→ 重排（第二阶段）→ 生成」的级联；重排能大幅提升第一阶段结果质量（微软 Bing 即如此）。

#### Dense Retrieval（p61）

> [!tip] 直觉
> 嵌入把文本变成空间中的点，**语义相近的点靠得近**。query 嵌入后投到同一空间，取最近的文档即为结果（Figure 2-4 / 2-5）。是否需要设相似度阈值过滤无关结果，由系统设计者决定。

**Dense Retrieval 示例（Cohere + Annoy，p63）**：对《星际穿越》维基首段做句级检索。

```python
!pip install cohere tqdm Annoy
import cohere, numpy as np, re, pandas as pd
from tqdm import tqdm
from sklearn.metrics.pairwise import cosine_similarity
from annoy import AnnoyIndex

co = cohere.Client(api_key)

# 1. 取文本并按句切块
texts = np.array([t.strip(' \n') for t in text.split('.')])

# 2. 嵌入（Cohere 返回 4096 维）
embeds = np.array(co.embed(texts=texts).embeddings)
print(embeds.shape)          # (15, 4096)  → 15 句，每句 4096 维

# 3. 建索引（Annoy 近似最近邻）
search_index = AnnoyIndex(embeds.shape[1], 'angular')
for index, embed in enumerate(embeds):
    search_index.add_item(index, embed)
search_index.build(10)
search_index.save('test.ann')

# 4. 查询
def search(query):
    query_embed = co.embed(texts=[query]).embeddings[0]
    similar_item_ids = search_index.get_nns_by_vector(query_embed, 3)
    ...
```

> [!note] 实验结果（query → 最近句，distance 越小越近）
> | Query | Top 结果 | distance |
> |---|---|---|
> | "How much did the film make?" | "The film had a worldwide gross over $677 million..." | — |
> | "Which actors are involved?" | "It stars Matthew McConaughey, Anne Hathaway..." | 0.917728 |
> | "How was the movie released?" | "In the United States, it was first released on film stock..." | 0.871881 |
> **关键价值**：纯关键词搜不到——top 结果里没有 "much"/"make" 字样，但稠密检索靠语义命中。

##### Caveats of Dense Retrieval（p69）

> [!warning] 四大陷阱
> 1. **无答案也会返回结果**：可设最大距离阈值过滤；系统常把「最佳可得」结果交给用户自行判断。
> 2. **精确匹配需求**：关键词匹配更合适 → 用 **hybrid search（语义+关键词）**。
> 3. **领域漂移**：在 internet/Wikipedia 上训的检索模型，直接部署到法律文本会掉点（需领域数据）。
> 4. **长文切块**：答案跨多句时，切块策略直接决定召回——见下。

##### Chunking Long Texts（p73）

> [!note] Transformer 上下文有限 → 必须切块再嵌入
> | 策略 | 做法 | 评价 |
> |---|---|---|
> | 每文档 1 向量 | 只嵌标题/开头，或块嵌入后**平均**成一个向量 | 快但信息高度压缩、丢失细节 |
> | 每文档多向量 | 切块各自嵌入，索引变成**块嵌入**集合 | **更优**：全覆盖、向量更能表达独立概念 |

**切块粒度与上下文保留（Figure 2-6 / 2-7 / 2-8）**：
- 每句一块：过细，向量缺上下文。
- 每段一块（或每 4–8 句一块）：通用首选。
- 加上下文：把**文档标题**或**前后相邻文本**并入块（**重叠切块 overlapping segments**）保留语境。

##### Nearest Neighbor Search vs. Vector Databases（p77）

| 方案 | 适用规模 | 特点 |
|---|---|---|
| NumPy 算距离 | 数千~数万向量 | 简单直接 |
| 近似最近邻库（Annoy / FAISS） | 百万级 | 毫秒级返回，可上 GPU/集群 |
| 向量数据库（Weaviate / Pinecone） | 动态增删 | 可增删向量**不必重建索引**，支持过滤等 |

##### Fine-tuning embedding models for dense retrieval（p78）

> [!note] 原理（Figure 2-9 / 2-10）
> 训练数据 = （query, 相关结果）对。微调让**相关 query 的嵌入靠近文档、无关 query 远离**。例：句 "Interstellar premiered on Oct 26, 2014" 的正例 query = "Interstellar release date" / "When did Interstellar premier"，负例 = "Interstellar cast"。微调前三者距离相近，微调后相关者拉近、无关者推远。

#### Reranking（p81）

> [!tip] 定位
> 已建搜索系统的公司，最容易的接法是在流水线末端加**重排步**，按相关性重排候选。Bing 用 BERT 类模型做此步即得显著提升。

**Reranking 示例（Cohere `rerank-english-02`，p82）**：

```python
import cohere
co = cohere.Client(API_KEY)
MODEL_NAME = "rerank-english-02"   # 另有 multilingual 等可选
query = "film gross"
results = co.rerank(query=query, model=MODEL_NAME, documents=documents)
for idx, r in enumerate(results):
    print(f"Rank {idx+1} | idx {r.index} | score {r.relevance_score:.2f} | {r.document['text']}")
```

> [!note] 输出（相关性分 0–1）
> | Rank | 文档 | Relevance Score |
> |---|---|---|
> | 1 | "The film had a worldwide gross over $677 million..." | **0.92** |
> | 2 | "It has also received praise from many astronomers..." | 0.11 |
> | 3 | "Set in a dystopian future where humanity..." | 0.03 |
> 重排器对首结果有高置信度，其余大幅降低——无需训练/调参。

> [!tip] 两阶段流水线
> 第一阶段（dense retriever 或 关键词+稠密混合）先**短列表 100~1000 条**，再送重排器。

##### Open Source Retrieval and Reranking with Sentence Transformers（p84）

本地自建检索+重排用 **Sentence Transformers**（https://www.sbert.net/ 的 Retrieve & Re-Rank 章节）。

##### How Reranking Models Work（p85）

> [!note] cross-encoder / monoBERT
> 重排模型把 **query 与候选结果同时送入模型（cross-encoder）**，模型能同时看到两段全文再打 0–1 相关性分。本质是**分类问题**（同 Chapter 1），输出 0=无关、1=高度相关。论文：*Multi-Stage Document Ranking with BERT*（monoBERT）。

#### Generative Search（p86）

##### What is Generative Search?（p87）

> [!warning] 幻觉问题
> 生成式 LLM 擅长生成连贯文本，但**不可靠的事实检索器**，对不知道的答案也会编出似是而非的内容（**hallucination 幻觉**）。因此生成式搜索被训练成**引用来源并附链接**。仍处早期，依托 **RAG / RETRO / Atlas** 等检索增强生成研究。

##### Other LLM applications in search（p88）

- **合成数据增强嵌入**：GenQ、InPars-v2——对文档生成可能的问题，用来微调检索系统。
- **复杂问题分解**：拆解成多个子查询顺序求解再汇总（Demonstrate-Search-Predict）。

#### Evaluation metrics（p89）

> [!note] 评价三件套
> 文本档案（archive）+ 查询集（queries）+ **相关性判定（relevance judgments）**。

##### Mean Average Precision (MAP)（p92）

> [!note] 计算（Figure 2-17 / 2-18）
> 对单 query：在每个位置 $k$ 算 **Precision@k**（到位置 $k$ 为止正确数 / $k$），仅在命中相关结果的位置计入，求平均得 **Average Precision (AP)**；对全部 query 的 AP 再取**均值**即 **MAP**。
> 例：System 1 在位置 1/2/3 的 precision 为 1、0.5、… 平均得 **AP ≈ 0.61**；System 2 仅 0.1——即使都只命中 1 个相关结果，命中位置靠前者分更高。

$$\text{AP}(q)=\frac{\sum_{k=1}^{n} P(k)\cdot \text{rel}(k)}{\text{#relevant}},\qquad \text{MAP}=\frac{1}{|Q|}\sum_{q\in Q}\text{AP}(q)$$

> [!info] 另一指标
> **nDCG（Normalized Discounted Cumulative Gain）** 同样奖励把相关结果排在前面的系统，对分级相关性更敏感。

#### Summary（p95）

> [!note] 本章核心结论
> - 三大类：Dense Retrieval（嵌入近邻）、Reranking（cross-encoder 重排）、Generative Search（RAG 引用来源）。
> - 长文切块优先「多向量 + 重叠上下文」；百万级用 Annoy/FAISS，动态用向量数据库。
> - 检索可微调（相关 query 拉近、无关推远）；评价指标 MAP/nDCG 奖励相关结果靠前。

### Chapter 3. Text Clustering and Topic Modeling（p97）

> [!abstract] 本章主线
> 无监督路线：**文本聚类**（嵌入→降维→聚类）把相似文档分组；**主题建模**再给每组命名。**BERTopic** 是核心方法——用 sentence-transformers 嵌入 + UMAP 降维 + HDBSCAN 聚类（模块化「乐高」），再用 **c-TF-IDF** 抽取每簇关键词作为主题。表示模型（KeyBERTInspired / POS / MMR / 生成式 LLM）可进一步打磨主题标签。

#### Text Clustering（p100）

> [!tip] 价值
> 聚类是无监督探索性数据分析利器：识别重复工单、发现新内容、检测社媒话题趋势、加速标注。无标签也意味着**缺乏明确优化目标**——需创意与对业务的理解来评估「对不对」。

**Data（p101）**：聚类 `maartengr/arxiv_nlp`（HuggingFace）的 ArXiv 机器学习/NLP 论文摘要。

```python
from datasets import load_dataset
dataset = load_dataset("maartengr/arxiv_nlp")["train"]
abstracts  = dataset["Abstracts"]
years      = dataset["Years"]
categories = dataset["Categories"]
titles     = dataset["Titles"]
```

##### How do we perform Text Clustering?（p102）

标准三步流水线：
1. **Embed documents** — 文本转嵌入
2. **Reduce dimensionality** — 降维（消维度灾难）
3. **Cluster embeddings** — 聚类

##### 1. Embed documents（p103）

```python
from sentence_transformers import SentenceTransformer
embedding_model = SentenceTransformer('all-MiniLM-L6-v2')
embeddings = embedding_model.encode(abstracts)
```

> [!note] 维度
> 嵌入维度取决于模型，**通常每条至少 384 维**（`all-MiniLM-L6-v2` 即 384 维）。语义相似的文档在空间中靠近，聚类才有效。

##### 2. Reduce dimensionality（p104）

> [!warning] 维度灾难（curse of dimensionality）
> 维度越高，点间距离的区分度越差、聚类越弥散。必须先降维。常用 **PCA** 与 **UMAP**；本书选 **UMAP**（更擅长非线性结构）。注意：降维必然**丢失信息**，是信息保留与维度的权衡。

```python
from umap import UMAP
umap_model = UMAP(n_neighbors=15, n_components=5, metric='cosine')
reduced_embeddings = umap_model.fit_transform(embeddings)
```

> [!note] 参数
> `n_components=5` 尽量保留信息又避开维度灾难；`n_neighbors` 控制局部/全局结构平衡，无万能值，需实验。

##### 3. Cluster embeddings（p107）

> [!tip] 选算法
> k-Means（质心）、Agglomerative（层次）等皆可。含噪声数据优选 **HDBSCAN**——基于密度、**无需指定簇数**、能**检测离群点**（不强制所有点入簇）。

```python
from hdbscan import HDBSCAN
import seaborn as sns
hdbscan_model = HDBSCAN(min_cluster_size=15, metric='euclidean')
hdbscan_model.fit(reduced_embeddings)
labels = hdbscan_model.labels_   # -1 表示离群点
```

> [!info] 建议复习原书图表：Figure 3-6（p110）
> 2D 可视化聚类（彩色）与离群点（灰色）；核心结论是 **HDBSCAN 能很好地捕获主要簇且把噪声标为灰色离群点**，但可视化降维有信息损失，人工抽检_cluster 内文档才是关键。

#### Topic Modeling（p112）

> [!note] 传统 LDA
> **LDA（Latent Dirichlet Allocation）** 假设每主题是词表上的概率分布，每文档是主题的混合。例：LLM 文档高频出现 "BERT"/"self-attention"/"transformers"，RL 文档高频 "PPO"/"reward"/"rlhf"。但 LDA 忽略上下文语义。

##### BERTopic（p114）

> [!abstract] 两大步（Figure 3-8 / 3-10）
> 1. **聚类**：同文本聚类流水线（SBERT 嵌入 → UMAP 降维 → HDBSCAN 聚类）。
> 2. **主题表示**：用 **c-TF-IDF** 为每簇抽取最具代表性的关键词。两步相对独立，可「乐高式」替换任一组件（k-Means 替 HDBSCAN、PCA 替 UMAP 等）。

**c-TF-IDF（class-based TF-IDF，p117）**：
- 先把每簇文档拼接成「一个长文档」，统计词 $x$ 在类 $c$ 中的词频 $f_{x,c}$。
- 权重 = 词频 × 跨簇稀有度：

$$\text{c-TF-IDF}(x,c)=f_{x,c}\cdot\log\!\left(\frac{1+A}{1+g_x}\right)$$

其中 $A$ 为**每簇平均词数**，$g_x$ 为词 $x$ 出现在所有簇中的频率；加 1 保证正值。结果生成**主题-词矩阵**，权重越高越代表该主题。

> [!note] 关键特点
> c-TF-IDF **不用 LLM、不考虑上下文**，但作为高效起点；之后可用 GPT 类模型打磨。核心上 BERTopic 是**聚类任务**——每文档只归入单主题（多主题用 `approximate_distribution` 近似，见下）。

**Code Overview（p122）— 显式六步「乐高」：**

```python
from umap import UMAP
from hdbscan import HDBSCAN
from sentence_transformers import SentenceTransformer
from sklearn.feature_extraction.text import CountVectorizer
from bertopic import BERTopic
from bertopic.representation import KeyBERTInspired
from bertopic.vectorizers import ClassTfidfTransformer

# Step 1 - Extract embeddings (blue block)
embedding_model = SentenceTransformer("all-MiniLM-L6-v2")
# Step 2 - Reduce dimensionality (red block)
umap_model = UMAP(n_neighbors=15, n_components=5)
# Step 3 - Cluster reduced embeddings (green block)
hdbscan_model = HDBSCAN(min_cluster_size=15)
# Step 4 - Tokenize topics (yellow block)
vectorizer_model = CountVectorizer(stop_words="english")
# Step 5 - Create topic representation (grey block)
ctfidf_model = ClassTfidfTransformer()
# Step 6 - (Optional) Fine-tune topic representation (purple block)
representation_model = KeyBERTInspired()

topic_model = BERTopic(
  embedding_model=embedding_model, umap_model=umap_model,
  hdbscan_model=hdbscan_model, vectorizer_model=vectorizer_model,
  ctfidf_model=ctfidf_model, representation_model=representation_model)
```

**最简三行（p125）：**

```python
from bertopic import BERTopic
topic_model = BERTopic()
topics, probs = topic_model.fit_transform(abstracts)
```

> [!warning] 可复现性
> UMAP 是随机的，每次跑结果不同。固定 `UMAP(random_state=...)` 才能复现。

**Example（p125）— 探查主题：**

```python
>>> topic_model.get_topic_info()       # Topic / Count / Name(-1开头为离群)
>>> topic_model.get_topic(2)           # 该主题 top10 关键词 + c-TF-IDF 权重
>>> topic_model.find_topics("topic modeling")   # 返回相似主题 id 与相似度
>>> topic_model.approximate_distribution(titles[index])  # 文档级多主题分布(token级)
```

> [!note] 实验结果
> - `get_topic_info()` 生成**数百个主题**，topic `-1` 是 **HDBSCAN 离群点**（未被归入任何簇，可用 `reduce_outliers()` 或换 k-Means 去除）。
> - `get_topic(2)` 返回 `summarization(0.030)/summaries(0.019)/summary(0.018)/abstractive(0.016)/.../rouge(0.009)`——"rouge" 是摘要常用评测指标。
> - `find_topics("topic modeling")` 命中 topic 17（相似度 0.675），关键词含 `topic/lda/latent/dirichlet/clustering`，BERTopic 论文本身也被归入该主题。

##### (Interactive) Visualizations（p133）

```python
topic_model.visualize_topics()            # 主题间距离图(图3-14)，圆越大文档越多
topic_model.visualize_documents(titles, topics=[0,1,2,...])  # 文档级2D(图3-15)
topic_model.visualize_barchart(topics=list(range(8)))        # 关键词柱状图(图3-16)
```

> [!info] 建议复习原书图表：Figure 3-14（p135）
> 交互式主题距离图；核心结论是**悬停可见主题关键词与规模，圈越大含文档越多**，便于发现相似主题簇。

##### Representation Models（p137）

> [!abstract] 本段主线
> c-TF-IDF 给出初始关键词排名（候选词），再用各类表示模型**重排/打磨**主题标签。先在 `original_topics` 留存原版作对照。

**KeyBERTInspired（p139）**：用 KeyBERT 思路——每主题随机抽样 500 文档算 c-TF-IDF 取代表文档，嵌入平均成主题嵌入，再按候选词与主题嵌入的**余弦相似度**重排。结果更易读（如 topic0 变成 `questionanswering | answering | questionanswer | attention | retrieval`）。

```python
from bertopic.representation import KeyBERTInspired
representation_model = KeyBERTInspired()
new_topic_model = topic_model.update_topics(abstracts, representation_model=representation_model)
```

**Part-of-Speech（p143）**：用 SpaCy 只保留**名词**，提升可读性。

```python
from bertopic.representation import PartOfSpeech
representation_model = PartOfSpeech("en_core_web_sm")
topic_model.update_topics(abstracts, representation_model=representation_model)
```

**Maximal Marginal Relevance（p146）**：用 **MMR** 提升关键词多样性（去重 "car"/"cars"）。多样性由参数 $\lambda$ 控制——从 30 个候选里挑 10 个既代表又互异的词。

```python
from bertopic.representation import MaximalMarginalRelevance
representation_model = MaximalMarginalRelevance(diversity=0.3)
topic_model.update_topics(abstracts, representation_model=representation_model)
```

##### Text Generation（p149）

> [!tip] 用生成式 LLM 打标签
> 在**主题级**而非文档级生成标签，API 调用从「百万摘要」降到「数百主题」，省时省钱。Prompt 三组件：`[DOCUMENTS]`（该主题最相似的 4 篇，按 c-TF-IDF 选）、`[KEYWORDS]`、`指令`。

| 后端 | 用法 | 特点 |
|---|---|---|
| HuggingFace **Flan-T5**（`text2text-generation`，指令微调） | `TextGeneration(generator)` | 开源，标签偏短（如 topic2→`mds`） |
| **OpenAI**（`gpt-3.5-turbo`，RLHF） | `OpenAI(model=..., prompt=..., delay_in_seconds=...)` | 需指定返回格式 `topic: <label>` |
| **Cohere** | `Cohere(co)` | API 生成式 |
| **LangChain** | `LangChain(load_qa_chain(...))` | 可接外部数据/串联模型 |

> [!note] 结果
> 各生成式后端把 topic2 都凝成 `mds`、topic6→`gender bias`、topic7→`ner` 等简洁标签；但模型不完美（个别标签如 `docre` 无意义）。

##### Topic Modeling Variations（p162）

BERTopic 还支持：**dynamic（动态）/ (semi-)supervised（半监督）/ online（在线）/ hierarchical（层次）/ guided（引导）** 主题建模。

#### Summary（p163）

> [!note] 本章核心结论
> - 聚类三步：嵌入（≥384维）→ UMAP 降维（消维度灾难）→ HDBSCAN 聚类（免指定簇数、标离群）。
> - BERTopic = 聚类 + **c-TF-IDF**（类内词频 × 跨簇稀有度对数）；模块化可换组件。
> - 表示模型：KeyBERTInspired（语义重排）、POS（只留名词）、MMR（多样性 $\lambda$）、生成式 LLM（主题级打标签省 API）。

### Chapter 4. Text Generation with GPT Models（p165）

> [!abstract] 本章主线
> 用 **GPT 类生成式模型**做文本生成。三块：**选模型与加载**（开源 Zephyr-7B-β）、**控制输出**（temperature / top_p / top_k）、**Prompt Engineering（提示工程）**——从基础「指令+数据+输出指示」到高级的 persona/chain/CoT/ToT，再到**输出验证**（few-shot 示例 + 语法约束采样）。核心结论：**实验迭代是提示工程的命脉**；复杂推理靠 CoT 把「思考」显式化。

#### Using Text Generation Models（p165）

##### Choosing a Text Generation Model（p166）

> [!note] 选型建议
> 专有模型性能通常更强，但本书偏向**开源模型**（灵活、免费）。建议从**小而新的基础模型**起步（如 **Llama 2 / Mistral 7B**），便于快速迭代、省 VRAM；「向上扩展」比「向下缩放」体验好。本章示例用 **Zephyr-7B-β**（在 Mistral 7B 上微调的对话模型）。

##### Loading a Text Generation Model（p168）

```python
import torch
from transformers import pipeline
# Load our model
pipe = pipeline(
    "text-generation",
    model="HuggingFaceH4/zephyr-7b-beta",
    torch_dtype=torch.bfloat16,
    device_map="auto")

def format_prompt(query="", messages=False):
    if not messages:
        messages = [{"role": "system", "content": "You are a helpful assistant."},
                    {"role": "user", "content": query}]
    # 套用模型内部 chat template 区分 system/user/assistant
    prompt = pipe.tokenizer.apply_chat_template(
        messages, tokenize=False, add_generation_prompt=True)
    return prompt

# Generate the output
outputs = pipe(prompt, max_new_tokens=256, do_sample=True,
               temperature=0.1, top_p=0.95)
print(outputs[0]["generated_text"])
```

> [!note] 关键参数
> `max_new_tokens` 控制生成长度；`chat template` 让模型区分系统/用户/助手轮次（Figure 4-2）。示例输出讲了个 chicken 笑话。

##### Controlling the Model Output（p170）

> [!abstract] 采样机制
> 每生成一个 token，模型给所有可能 token 打**似然分**（Figure 4-3： "I am driving a…" 后 "car"/"truck" 概率高于 "elephant"）。`temperature` 与 `top_p` 控制选择随机性。

**Temperature（p172）**：控制随机/创意程度。

| temperature | 行为 |
|---|---|
| 0 | 永远选最可能词 → **确定性**输出 |
| 高（如 0.8） | 低概率词更易被选中 → 更多样/创意 |
| 低（如 0.2） | 更确定性 |

**top_p（nucleus sampling，p174）**：只从累计概率达 `top_p` 的「核」内 token 采样。`top_p=0.1` 仅考虑极少高概率 token；`top_p=1` 考虑全部。`top_k` 则硬性限制只考虑**前 k 个**最可能 token（如 100）。

> [!note] 创意 vs 可预测（Table 5-1）
> **高 temperature + 高 top_p = 创意**；**低 temperature + 低 top_p = 可预测**。

#### Intro to Prompt Engineering（p176）

> [!tip] 本质
> LLM 是「预测机器」——基于 prompt 预测后续词。提示工程不止设计有效 prompt，还可用于**评估输出、设计护栏**。没有完美 prompt，必须迭代实验。

##### The Basic Ingredients of a Prompt（p177）

> [!note] 基础两组件（Figure 4-8 / 4-9）
> 1. **Instruction（指令）**——要模型做什么
> 2. **Data（数据）**——指令作用的对象
> 进阶加 **output indicators（输出指示）**：如前缀 `Text:`、后缀 `Sentiment:`，**防止模型生成整句**而只回 "negative"/"positive"。

##### Instruction-based Prompting（p180）

| 技巧 | 做法 |
|---|---|
| **Specificity（具体）** | 与其说"写产品描述"，不如说"用不到两句话、正式语气写产品描述" |
| **Hallucination（防幻觉）** | 让模型「不知道就答 I don't know」，减少编造 |
| **Order（顺序）** | 指令放开头或结尾——长 prompt 中间易被遗忘（首因/近因效应） |

#### Advanced Prompt Engineering（p183）

##### The Potential Complexity of a Prompt（p184）

> [!note] 可模块化拼装的组件（Figure 4-12 / 4-13）
> **Persona**（角色）/ **Instruction**（任务）/ **Context**（背景）/ **Format**（输出格式，自动化系统必备）/ **Audience**（受众，如 ELI5）/ **Tone**（语气）/ **Data**（数据）。可任意增删、调序来观察对输出的影响——**实验是关键**。

```python
persona     = "You are an expert in Large Language Models."
instruction = "Summarize the key findings of the paper."
context     = "Your summary should extract the most critical points."
data_format = "Create a bullet-point summary that is concise."
audience    = "The summary is designed for busy researchers."
tone        = "The tone should be professional and clear."
data        = "Text to summarize: PUT_THE_DATA_TO_SUMMARIZE"
query = persona + instruction + context + data_format + audience + tone + data
prompt = format_prompt(query)
```

##### In-Context Learning: Providing Examples（p189）

> [!note] zero / one / few-shot（Figure 4-14）
> 不给示例=zero-shot；1 个示例=one-shot；≥2 个=few-shot。「一个例子抵千言」——用编造词 "Gigamuru"/"screeg" 的示例，让模型照着造出正确句子。须区分 user / assistant 轮次，否则像自言自语。

```python
one_shot_prompt = format_prompt(messages=[
    {"role": "user",       "content": "Q: A 'Gigamuru' is ..."},
    {"role": "assistant",  "content": "A: I have a Gigamuru ..."},
    {"role": "user",       "content": "Q: To 'screeg' something is ..."}])
outputs = pipe(one_shot_prompt, max_new_tokens=64)
```

##### Chain Prompting: Breaking up the Problem（p192）

> [!note] 提示链
> 把大问题拆成多个 prompt：**前一个输出当下一个输入**。例：先生成产品名+口号 → 再把「特征+名+口号」喂给下一个 prompt 生成销售文案（Figure 4-15）。好处：每步可设不同 `max_new_tokens`；用途含 **response validation（让 LLM 复核）**、**parallel prompts（并行后合并）**、写故事。

```python
product_prompt = format_prompt("Create a name and slogan for: <features>")
product_description = pipe(product_prompt, max_new_tokens=32)[0]["generated_text"]
sales_prompt = format_prompt(f"What would be a good sales pitch based on: {product_description}")
sales_pitch  = pipe(sales_prompt, max_new_tokens=128)[0]["generated_text"]
```

#### Reasoning with Generative Models（p196）

> [!note] System 1 vs System 2
> 直接生成 token ≈ 系统 1（快、直觉）；给模型**自省/推理**能力 ≈ 系统 2（慢、逻辑），输出更稳妥。

##### Chain-of-Thought: Think Before Answering（p197）

> [!note] CoT 原理（Figure 4-16）
> 在 prompt 里给「带推理过程的示例」，让模型先**想再答**。对数学等复杂任务极有帮助——把计算量分摊到推理过程。
> 实验（Roger 有 5 个网球… / 食堂 23 苹果用 20 做午餐又买 6 个）：
> - **无 CoT**：答 "26"（错）
> - **有 CoT**（示例展示逐步推理）：答 "Initially 23 apples, used 20 → 3, bought 6 → 9"（对）

##### Zero-shot Chain-of-Thought（p200）

只需追加短语 **"Let's think step-by-step"** 即可触发推理，无需示例：

```python
zeroshot_cot = format_prompt("The cafeteria had 23 apples. If they used 20 to make lunch, and bought 6 more, how many do they have? Let's think step-by-step.")
outputs = pipe(zeroshot_cot, max_new_tokens=512)
```

> [!tip] 同源变体
> "Take a deep breath and think step-by-step"、"Let's work through this problem step-by-step" 同样有效。核心是「展示思考过程」。

##### Self-Consistency: Sampling Outputs（p203）

> [!note] 自一致性
> 同一 prompt 跑多次（不同 temperature/top_p 增多样性），取**多数投票**为最终答案；可结合 CoT 只拿答案投票（Figure 4-18）。代价：慢 n 倍（n=采样数）。本质是「运气平均化」。

##### Tree-of-Thought: Exploring Intermediate Steps（p206）

> [!note] ToT
> 在每步让模型探索多个解、投票保留最优、剪掉最差（树结构，Figure 4-19）。慢但适合需要考虑多路径的创意任务。简化版：让模型**模拟三位专家对话**直到达成共识（零样本 ToT prompt），示例里三位 expert 互相纠错算出正确答案。

#### Output Verification（p209）

> [!warning] 为何要验证
> | 原因 | 说明 |
> |---|---|
> | Structured output | 需 JSON 等固定结构 |
> | Valid output | 二选一不能冒出第三选项 |
> | Ethics | 去脏话/PII/偏见/刻板印象 |
> | Accuracy | 核对事实、去幻觉 |

> [!note] 三种控输出方式
> **Examples**（给示例）/ **Grammar**（约束 token 选择）/ [[微调|Fine-tuning]]（Chapter 12 详述）。

##### Providing Examples（p211）

few-shot 不仅能定内容，也能定**结构**。零样本生成的 RPG 角色 JSON 含不想要的 `strength/age`；给一个 one-shot 结构示例后，模型完美遵循（只输出 `description/name/armor/weapon`）。

##### Grammar: Constrained Sampling（p214）

> [!note] 约束采样
> few-shot 无法**硬阻止**某些输出。用 Guidance / Guardrails / LMQL 等，在**token 采样阶段就用语法规则约束**——如情感分类只允许 "positive/negative/neutral" 三 token（Figure 4-22）。示例用 **llama-cpp-python** 加载量化模型 + 官方 JSON grammar，强制输出合法 JSON（RPG warrior）。

```python
import httpx
from llama_cpp.llama import Llama, LlamaGrammar
grammar = httpx.get("https://raw.githubusercontent.com/ggerganov/.../json.gbnf").text
grammar = LlamaGrammar.from_string(grammar)
llm = Llama("zephyr-7b-beta.Q4_K_M.gguf")   # 量化模型(见Chapter13)
response = llm("Create a warrior for an RPG in JSON format.", max_tokens=-1, grammar=grammar)
print(json.dumps(json.loads(response['choices'][0]['text'])))
```

> [!warning] 注意
> `max_tokens=-1` 表示不限长度，模型会一直生成到完成 JSON 或触达上下文上限。约束采样仍受 temperature/top_p 影响。

#### Summary（p219）

> [!note] 本章核心结论
> - 采样随机性由 **temperature（0=确定）/ top_p（核采样）/ top_k（前 k）** 控制。
> - Prompt 组件可模块化拼装；长 prompt 指令放首尾（首因/近因）。
> - 推理靠 **CoT（含示例）/ Zero-shot CoT（"step-by-step"）/ Self-Consistency（多数投票）/ ToT（树/多专家）**。
> - 输出验证用 few-shot 示例定结构 + 语法约束采样（llama-cpp-python + JSON grammar）保格式。

### Chapter 5. Multimodal Large Language Models（p221）

> [!abstract] 本章主线
> 让 LLM 具备视觉能力两条路径：**多模态嵌入模型 CLIP**（图文同向量空间，对比学习）→ 可做零样本分类/检索/生成引导；**BLIP-2**（用可训练的 **Q-Former** 桥接冻结的 ViT 与 LLM）→ 让现成生成式 LLM 能「看图」做描述与视觉问答。前置知识：**ViT** 把图切成 patch 当 token。

#### Transformers for Vision（p222）

##### Vision Transformer（ViT）（p225）

> [!note] 图像「分词」
> 文本靠 tokenizer 变 token，图像没有词，故 **ViT 把图切成 patch**（原论文 **16×16 patch**，即 "An image is worth 16x16 words"）。每个 patch 拉平后**线性投影成嵌入**，当作「图像 token」送入 encoder（Figure 5-3 / 5-4）。进入 encoder 后，图文 token 处理**完全一致**——这正是 ViT 能把任意 LLM 变多模态的原因。

$$\text{image}\xrightarrow{\text{切成 }16\times16\text{ patch}}\text{flatten}\xrightarrow{\text{线性投影}}\text{patch embeddings}\xrightarrow{\text{Transformer encoder}}$$

#### Multimodal Embedding Models（p228）

> [!note] 核心价值
> 多模态嵌入把**图文放进同一向量空间**，可直接跨模态比对（Figure 5-5 / 5-6）：用文本搜图（"pictures of a puppy"）、用图搜文档皆可。最知名的是 **CLIP**。

##### CLIP: Connecting Text and Images（p230）

> [!note] CLIP 能做的任务
> | 任务 | 说明 |
> |---|---|
> | Zero-shot classification | 图像嵌入 vs 各类描述嵌入，取最相似 |
> | Clustering | 图与关键词一起聚类 |
> | Search | 跨十亿图文快速找相关 |
> | Generation | 驱动 Stable Diffusion 等图像生成 |

**训练原理（对比学习，p231 / Figure 5-8~5-10）**：
1. 图文对分别过 **image encoder** 与 **text encoder**，得两嵌入。
2. 用**余弦相似度**比对同对嵌入（Chapter 2 已述）。
3. 训练目标：**最大化匹配图文对的相似度、最小化不匹配对的相似度**（contrastive learning，Chapter 13 详述自建）。

$$\text{优化：}\quad\text{sim}(I,T)\uparrow\ \text{对正样本对，}\ \text{sim}(I,T)\downarrow\ \text{对负样本对}$$

> [!warning] 负样本不可或缺
> 建模相似既要知「何为相似」也要知「何为不同」，训练必须含**不相关的图文负例**。

**OpenCLIP 示例（p235）**：

```python
from transformers import CLIPTokenizerFast, CLIPProcessor, CLIPModel
model_id = "openai/clip-vit-base-patch32"
tokenizer = CLIPTokenizerFast.from_pretrained(model_id)
processor = CLIPProcessor.from_pretrained(model_id)
model = CLIPModel.from_pretrained(model_id)

caption = "a puppy playing in the snow"
inputs = tokenizer(caption, return_tensors="pt")
text_embedding  = model.get_text_features(**inputs)      # torch.Size([1, 512])
processed_image = processor(text=None, images=image)
image_embedding = model.get_image_features(**processed_image)  # torch.Size([1, 512])
```

> [!note] 实验结果
> - 文本嵌入与图像嵌入**同为 `[1, 512]`**——同维度才能比对。
> - 点积 + softmax 得 caption 属于该图的概率 = **1.0**（模型确信）。
> - 归一化后点积得相似度 **0.33**；放进 3 图×3 描述的相似度矩阵（Figure 5-13）对比，0.33 确属偏高，说明该分数量级需对照矩阵理解。
> - Token 含 `<|startoftext|>`/`<|endoftext|>` 分隔；CLIP 用 `[CLS]` 代表图像嵌入。

**sentence-transformers 版更简洁（p244）**：

```python
from sentence_transformers import SentenceTransformer, util
model = SentenceTransformer('clip-ViT-B-32')
image_embeddings = model.encode(images)
text_embeddings  = model.encode(captions)
sim_matrix = util.cos_sim(image_embeddings, text_embeddings)
```

#### Making Text Generation Models Multimodal（p245）

##### BLIP-2: Bridging the Modality Gap（p247）

> [!note] Q-Former 桥（Figure 5-15）
> 从零训多模态 LLM 需海量算力。BLIP-2 不重训，而是用可训练的 **Q-Former（Querying Transformer）** 当桥，连接**冻结的 ViT** 与**冻结的 LLM**——**只训桥**，省算力。

**Q-Former 两模块（共享注意力）**：image transformer（对接冻结 ViT 抽特征）+ text transformer（对接 LLM）。**两阶段训练（Figure 5-16）**：
- Step 1 表征学习：用图文对训 Q-Former，三个联合目标：**ITC（图文对比）/ ITM（图文匹配）/ ITG（图像接地文本生成）**。
- Step 2 转 soft visual prompt：Step 1 得到的可学习嵌入含视觉信息，经**线性投影层**对齐 LLM 维度，作为**软视觉提示**喂给 LLM（Figure 5-18）——等同给 LLM 的上下文。

##### Preprocessing Multimodal Inputs（p252）

```python
from transformers import AutoProcessor, Blip2ForConditionalGeneration
import torch
processor = AutoProcessor.from_pretrained("Salesforce/blip2-flan-t5-xl")
model = Blip2ForConditionalGeneration.from_pretrained("Salesforce/blip2-flan-t5-xl")
device = "cuda" if torch.cuda.is_available() else "cpu"
model.to(device)
```

> [!note] processor = 视觉版 tokenizer
> 把图像/文本转成模型期望表示。`model.vision_model` / `model.language_model` 可查看所用 ViT 与 LLM。

**Preprocessing Images（p253）**：processor 把任意图统一成 **224×224 正方形**（`[1,3,224,224]`）。

> [!warning] 形变风险
> 所有形状都被压成正方形——**很宽/很高的图会被拉伸变形**，输入前需注意。

**Preprocessing Text（p256）**：BLIP-2 用 **GPT2Tokenizer**；token 前的 `Ġ` 其实是**空格**（codepoint 32 被 +256 成 288 以便打印），可替换成 `_` 看词边界。

##### Use Case 1: Image Captioning（p249）

```python
image = Image.open(urlopen("...supercar...")).convert("RGB")
inputs = processor(image, return_tensors="pt").to(device)
generated_ids = model.generate(**inputs, max_new_tokens=64)
generated_text = processor.batch_decode(generated_ids, skip_special_tokens=True)
```

> [!note] 实验结果
> - 超级跑车图 → 标题 **"an orange supercar driving on the road at sunset"**（准确）。
> - 罗夏墨迹图 → **"a black and white ink drawing of a bat"**。
> - 领域特定图（特定卡通/虚构物）可能失败（训练多为公开数据）。

##### Use Case 2: Multimodal Chat-based Prompting（p262）

> [!note] 视觉问答（VQA）
> 同时给图像 + 关于该图的问题，模型需一并处理两者。

```python
prompt = "Question: Write down what you see in this image. Answer:"
inputs = processor(image, text=prompt, return_tensors="pt").to(device)
generated_ids = model.generate(**inputs, max_new_tokens=64)
print(processor.batch_decode(generated_ids, skip_special_tokens=True))
```

> [!note] 实验结果
> - 跑车图问「你看到什么」→ "A sports car driving on the road at sunset"。
> - 追问价值 → **"$1,000,000"**——展现 chat 式多轮行为。可用 ipywidgets 封装成「能看图聊天的机器人」（Figure 5-22）。

#### Summary（p266）

> [!note] 本章核心结论
> - **ViT**：图切 16×16 patch → 线性投影 → 当 token 进 encoder，使图文处理同质。
> - **CLIP**：图文双编码器 + 对比学习，同向量空间（如 `[1,512]`）；用于零样本分类/检索/生成引导。
> - **BLIP-2**：可训练 **Q-Former** 桥接冻结 ViT 与 LLM，两阶段（表征学习 + soft visual prompt）；应用含图像描述、VQA、看图聊天。

### Chapter 6. Tokens & Token Embeddings（p269）

> [!abstract] 本章主旨
> 本书第 8 章（终版编号）。核心是：**分词器（tokenizer）** 把文本变成 token ID 列表，才是 LLM 的真正输入；LLM 内部为每个 token 持有一个**嵌入向量**；静态的 **Word2Vec**/**GloVe** 嵌入在 LLM 之前就已存在，并被用于推荐系统等工业场景。

> [!info] 本章图表索引
> - Figure 6-1 文本嵌入 vs token 嵌入的区别
> - Figure 6-2 LLM 与其输入 prompt 的高层视图
> - Figure 6-3 分词器输出 token id 列表
> - Figure 6-4 分词器也把模型输出 id 还原成文本
> - Figure 6-5 词/子词/字符/字节四种分词粒度
> - Figure 6-6 语言模型为每个词表 token 持有嵌入向量
> - Figure 6-7 上下文词嵌入优于静态嵌入
> - Figure 6-8 模型内部：静态嵌入进，上下文嵌入出
> - Figure 6-9~6-14 Word2Vec 滑动窗口/正负样本/训练
> - Figure 6-15 用播放列表数据集训练歌曲嵌入

#### LLM Tokenization（p270）

> [!note] 关键认知
> 生成式 LLM 的表象是「输入 prompt → 输出文本」，但**模型真正接收的不是文本，而是 `input_ids`**——一串整数，每个整数指向分词器词表里某个 token 的唯一 ID。文本→id 由**分词器**完成，id→文本由 `decode` 完成。

##### 加载模型与分词器（p271）

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
# openchat 是一个 13B 的 LLM
model_name = "openchat/openchat"
# 若环境受限可改用更小的 "gpt2" 或 "openlm-research/open_llama"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)
```

##### 生成流程必含分词步骤（p272）

```python
prompt = "Write an email apologizing to Sarah for the tragic gardening accident"
input_ids = tokenizer(prompt, return_tensors="pt")      # 先分词
generation_output = model.generate(
    input_ids=input_ids,
    max_new_tokens=256
)
print(tokenizer.decode(generation_output[0]))           # 再解码
```

打印 `input_ids` 得到 `tensor([[ 1, 14350, 385, 4876, 27746, 5281, 304, ...]])`——每个数字都是一个 token 的 ID。

##### 用 decode 回看 token（p274）

```python
for id in input_ids[0]:
    print(tokenizer.decode(id))
# <s>  Write  an  email  apolog  izing  to  Sarah  for  the  trag  ic  garden  ing  m  ish  ap  .  Exp  lain  how  it  happened  .
```

> [!warning] 三种 token 形态
> - **完整词**：`Write`、`an`、`email`
> - **词的一部分（subword）**：`apolog` + ` izing`、`trag` + ` ic`（前缀空格用隐藏字符表示，表明它接续前一个 token）
> - **标点单独成 token**：`.`
> - 第一个 token `<s>` 是特殊标记，表示文本开始。

##### 决定分词的三个因素（p275）

1. **分词方法**：设计模型时选定，如 **BPE**（GPT 系列）、**WordPiece**（BERT）、**SentencePiece**（LLaMA）。目标都是优化出高效表示文本的 token 集合。
2. **初始化参数**：词表大小（vocabulary size）、特殊 token 等。
3. **训练数据集**：同一方法+参数，在英文/代码/多语言语料上训练出的分词器也不同。

#### Word vs. Subword vs. Character vs. Byte Tokens（p278）

最常用的是**子词（subword）**分词，但四种粒度各有取舍（Figure 6-5）。

##### Word tokens（p278）

- 早期 **Word2Vec** 常用，如今 NLP 中越来越少；但在**推荐系统**等非 NLP 场景仍有用（见本章末尾）。
- 缺点：遇到训练后新词无法处理；词表膨胀（`apology`/`apologize`/`apologetic`/`apologist` 各占一个 token）。

##### Subword Tokens（p281）

- 包含完整词与词片段，表达力更强（`apolog` + `-y`/`-ize`/`-etic`/`-ist`）。
- 能拆解新词为更小的已知片段。
- 相比字符级，能在有限 context 长度内容纳更多文本：context=1024 时，子词（平均 3 字符/token）约能装下**字符级 3 倍**的文本量。

##### Character Tokens（p280）

- 用原始字母兜底，能处理任意新词；但建模更难——「play」子词只需 1 token，字符级却要建模 `p-l-a-y` 的拼写。

##### Byte Tokens（p280）

- 把 token 拆成表示 unicode 字符的**字节**（tokenization-free，如 CANINE、ByT5）。
- 注意：GPT-2、RoBERTa 等子词分词器**也把字节纳入词表**作为最终兜底，但这不使其变成「无分词字节级」——它们只用字节表示少数无法表达的符号。

#### Comparing Trained LLM Tokenizers（p281）

用同一段含「大写、中文、emoji、Python 代码缩进、数字」的文本，对比各真实分词器：

```python
text = """
English and CAPITALIZATION
🎵 蟠
show_tokens False None elif == >= else: two tabs
12.0*50=600
"""
```

> [!note] 测试文本覆盖的维度：大写处理 / 非英语（中文）/ emoji / 编程代码与缩进空白 / 数字与运算符。

| 分词器 | 方法 | 词表大小 | 特殊 token | 对测试文本的关键表现（p282–p294） |
|---|---|---|---|---|
| `bert-base-uncased` | WordPiece | 30,522 | `[UNK][SEP][PAD][CLS][MASK]` | 全部转小写；换行消失（对聊天日志不利）；`capitalization`→`capital ##ization`；中文/emoji→`[UNK]` |
| `bert-base-cased` | WordPiece | 28,996 | 同上 | 保留大写；`CAPITALIZATION`→8 个 token；首尾包 `[CLS]`/`[SEP]` |
| `gpt2` | BPE | 50,257 | `<|endoftext|>` | 保留换行与大写；emoji 拆成多 token（如 🎵 = id `8582,236,113`，`decode` 可还原）；4 空格=3 token |
| `google/flan-t5-xxl` | SentencePiece | 32,100 | `<unk><pad></s>` | 无换行/空白 token（不适合代码）；中文/emoji→`<unk>` |
| `GPT-4` | BPE | ≈100,000 | `<|endoftext|>`+ FIM 三 token | 4 空格=**单 token**（最多到 83 个空格各有专用 token）；`elif` 有专属 token；用更少 token 表示词（CAPITALIZATION 仅 2 token） |
| `bigcode/starcoder` | — | ≈50,000 | `<\|endoftext\|>`+FIM+`<filename>`/`<reponame>`/`<gh_stars>` 等 | 聚焦代码；4 空格=单 token；**每个数字单独成 token**（600→`6 0 0`，利于数学表示） |
| `facebook/galactica-1.3b` | — | 50,000 | `<s><pad></s><unk>`+`[START_REF][END_REF]`+`<work>` | 聚焦科学文献；含引用/推理/数学/DNA 等特殊 token；**唯一**把两个 tab `'\t\t'` 编成单 token |
| `meta-llama/Llama-2-70b-chat-hf` | — | — | `<s>` | 最新模型；`CAPITALIZATION` 拆成 `C AP IT AL IZ A...` |

> [!tip] 空白字符的意义
> 对「理解/生成代码」的模型很重要：用一个 token 表示连续 4 个空格，意味着模型更偏 Python 代码语料；否则模型需自行跟踪缩进层级，建模更难。这是「分词选择帮助模型在特定任务上变强」的典型例子（p285 NOTE）。

> [!warning] GPT-4 / StarCoder 的 FIM（Fill-in-the-Middle）token
> `<|fim_prefix|>` / `<|fim_middle|>` / `<|fim_suffix|>` 让模型能根据「前文+后文」生成中间内容（Efficient Training of Language Models to Fill in the Middle）。StarCoder 还用 `<filename>`/`<reponame>`/`<gh_stars>` 区分不同代码仓库（p289–p290）。

#### Tokenizer Properties（p295）

决定分词行为的三组设计选择：

- **分词方法**：BPE / WordPiece / SentencePiece 等，各定义「如何选出一组 token 表示数据集」的算法。
- **初始化参数**：
  - *词表大小*：常用 30K、50K，现越来越多 100K。
  - *特殊 token*：文本起始 `<s>`、结束、填充 `pad`、未知 `unk`、分类 `cls`、掩码 `mask`；还可按领域自定义（如 Galactica 的 `<work>`、`[START_REF]`）。
  - *大写处理*：是否全转小写（如 bert-base 的 cased / uncased 双版本）。
- **分词器训练数据集**：即便方法+参数相同，在代码、多语言等不同语料上训练出的行为也不同（代码模型会把缩进空格聚合成单 token，降低建模难度）。

#### A Language Model Holds Embeddings for the Vocabulary of its Tokenizer（p300）

> [!note] 绑定关系
> 预训练语言模型与它的分词器**绑定**：模型为词表中每个 token 持有一个嵌入向量（Figure 6-6）。训练初期这些向量随机初始化，训练后获得有意义的值。因此**不能**给一个预训练模型换用不同的分词器而不重新训练。

#### Creating Contextualized Word Embeddings with Language Models（p301）

静态向量把每个词表示成固定向量；语言模型则生成**上下文词嵌入（contextualized embeddings）**——同一个词在不同语境下向量不同（Figure 6-7）。这类向量支撑 NER、抽取式摘要等任务，也支撑 DALL·E / Midjourney / Stable Diffusion 等图像生成系统。

##### 代码：从语言模型（DeBERTa v3）生成上下文词嵌入（p302）

```python
from transformers import AutoModel, AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("microsoft/deberta-v3-base")
model = AutoModel.from_pretrained("microsoft/deberta-v3-base")
tokens = tokenizer('Hello world', return_tensors="pt")
output = model(**tokens)[0]
print(output.shape)        # torch.Size([1, 4, 384])
```

> [!tip] 输出解读
> `torch.Size([1, 4, 384])` 去掉 batch 维后读成：**4 个 token，每个嵌入为 384 维向量**。用 `decode` 检查这 4 个 token 为 `[CLS] Hello world [SEP]`——该分词器/模型会在句首句尾自动加 `[CLS]`/`[SEP]`。模型原始输出样例（p304）：
> ```
> tensor([[[-3.3060, -0.0507, -0.1098, ..., -0.1704, -0.1618],
>          [ 0.8918,  0.0740, -0.1583, ...,  0.1869,  1.4760],
>          [ 0.0871,  0.6364, -0.3050, ...,  0.4729, -0.1829],
>          [-3.1624, -0.1436, -0.0941, ..., -0.0290, -0.1265]]])
> ```

#### Word Embeddings（p306）

**Word2Vec**、**GloVe**、FastText 等**预 LLM** 嵌入方法至今在 NLP 内外仍有用。本章先看如何用预训练嵌入，再看其训练原理与推荐系统应用。

##### 使用预训练 Word2Vec/GloVe 嵌入（p306）

```python
import gensim.downloader as api
from sklearn.metrics.pairwise import cosine_similarity
# 下载在 Wikipedia 上训练的 glove 50 维嵌入（66MB）
model = api.load("glove-wiki-gigaword-50")
model.most_similar([model['king']], topn=11)
```

> [!note] `king` 的最近邻（余弦相似度，p307）
> `king 1.000` / `prince 0.824` / `queen 0.784` / `ii 0.775` / `emperor 0.774` / `son 0.767` / `uncle 0.763` / `kingdom 0.754` / `throne 0.754` / `brother 0.749` / `ruler 0.743`——语义关系清晰涌现。

##### The Word2Vec Algorithm and Contrastive Training（p307）

Word2Vec（Efficient Estimation of Word Representations in Vector Space）核心是**对比训练（contrastive training）**，为后续「对比训练章」与多模态（图文配对）铺垫。

- **滑动窗口生成样本**：以窗口大小 2 为例，中心词与其左右各 2 个邻居组成正例（Figure 6-9/6-10）。
- **负采样（Negative Sampling）**：若只有 target=1 的正例，模型可恒输出 1 来作弊。需加入**负例**——随机采样的非邻居词，target=0（Figure 6-11）。无需精心挑选负例，随机负例 + 正例即可（受 Noise Contrastive Estimation 启发）。
- **两个核心思想（Figure 6-12）**：**Skipgram**（选邻居词的方法）+ **Negative Sampling**（随机采样加负例）。从海量文本可生成百万乃至十亿级训练样本。
- **训练**：词表 × 嵌入维的矩阵随机初始化（Figure 6-13）；神经网络接收两个嵌入向量，预测它们是否相邻（Figure 6-14），按预测对错更新嵌入，最终得到优质 token 嵌入。

> [!info] 这个想法的威力
> 「输入两个向量，预测它们是否具备某种关系」是机器学习最强大的想法之一，反复在语言模型中奏效；也是**桥接文本与图像**（图文配对预测）多模态生成模型的核心（p314–p315）。

##### Embeddings for Recommendation Systems（p316）

token 嵌入思想可迁移到推荐系统——把「歌曲」当作「词」、把「播放列表」当作「句子」，用 Word2Vec 在播放列表上训练，即可推荐常共现的相似歌曲。

###### Recommending songs by embeddings（p316）

数据集：Cornell 大学 Shuo Chen 收集的、全美数百电台的播放列表。

```python
# 取播放列表数据集，跳过前 2 行元数据
lines = data.read().decode("utf-8").split('\n')[2:]
playlists = [s.rstrip().split() for s in lines if len(s.split()) > 1]
print('Playlist #1:\n ', playlists[0])   # ['0','1','2','3','4','5',...]

# 训练：每首歌=一个 token，每个播放列表=一个「句子」
model = Word2Vec(playlists, vector_size=32, window=5)
```

> [!note] 实测推荐效果
> - 输入 `Billie Jean`（id #3822，Michael Jackson）→ 推荐 `Kiss`(Prince)、`Wanna Be Startin' Somethin'`、`The Way You Make Me Feel`、`Holiday`(Madonna)、`Don't Stop 'Til You Get Enough`——同为 MJ/Pop 邻居。
> - 输入 `California Love`（id #842，2Pac）→ 推荐 `If I Ruled The World`(Nas)、`I'll Be Missing You`(Puff Daddy)、`Hypnotize`(B.I.G.)、`Drop It Like It's Hot`(Snoop Dogg)——Rap 邻居。
> - 输入 `song #2172`（**Fade To Black / Metallica**），`most_similar` 输出相似度高达 **0.9977 / 0.9977 / 0.9976 / 0.9966 / 0.9963**，对应 `Little Guitars`(Van Halen)、`Unchained`(Van Halen)、`The Last In Line`(Dio)、`Mr. Brownstone`(Guns N' Roses)、`Breaking The Law`(Judas Priest)——全是重金属/硬摇滚。

#### Summary（p321）

> [!note] 本章核心结论
> - 分词器是 LLM 处理输入的**第一步**：文本 → token ID 列表。
> - 常见分词粒度：词 / 子词 / 字符 / 字节。
> - 真实分词器对比显示差异：有的保留大写、换行、多语言 token，有的则不同（如 GPT-4/StarCoder 把空白聚合成单 token）。
> - 三大分词设计决策：算法（BPE/WordPiece/SentencePiece）、参数（词表大小/特殊 token/大写/多语言）、训练语料。
> - LLM 也是高质量**上下文词嵌入**的生产者，优于静态嵌入，用于 NER、抽取式摘要、span 分类。
> - 预 LLM 的 Word2Vec/GloVe/FastText 仍有用；Word2Vec 靠 **Skipgram + Negative Sampling** 与对比训练；token 嵌入可构建推荐系统（如歌曲推荐）。

### Chapter 7. Creating Text Embedding Models（p324）

> [!abstract] 本章主旨
> 本书第 13 章（终版编号）。嵌入模型是一切 NLP 应用的基石（分类、聚类、语义搜索、给生成模型记忆）。本章讲如何用**对比学习（contrastive learning）** 从零训练与微调嵌入模型，覆盖 **SBERT**/**sentence-transformers** 架构、损失函数（Softmax/Cosine/Multiple Negatives Ranking Loss）、评测（**STSB**/**MTEB**），以及监督/数据增强/无监督（**TSDAE**、**GPL**）多种路线。

> [!info] 本章图表索引
> - Figure 7-1 嵌入模型把文本转为数值向量
> - Figure 7-2 语义相似 → 向量空间相近
> - Figure 7-3 也可按情感相似度微调
> - Figure 7-4~7-5 对比学习/对比解释原理
> - Figure 7-6 cross-encoder 架构（输出相似度分数）
> - Figure 7-7 sentence-transformers（Siamese / bi-encoder）
> - Figure 7-8 用 NLI 生成正负样本
> - Figure 7-9 Cosine Similarity Loss
> - Figure 7-10 MNR Loss 与 in-batch negatives
> - Figure 7-11 easy / semi-hard / hard negative 对比
> - Figure 7-12 Augmented SBERT 流程
> - Figure 7-13 TSDAE 去噪自编码器
> - Figure 7-14~7-18 领域自适应与 GPL 三步流程

#### Embedding Models（p325）

> [!note] 嵌入模型是什么
> 把文档/句子/短语等非结构化文本转换成可计算、可可视化的数值向量（Figure 7-1）。其核心目标是**语义准确**：语义相近的文档向量应相近，内容迥异的应相远（Figure 7-2，二维示意，实际为高维空间）。也可按其他维度微调，例如情感分类时让「负评（红）聚拢、与正评（绿）分离」（Figure 7-3）。

#### What is Contrastive Learning?（p328）

> [!note] 核心思想
> 对比学习通过给模型喂入**相似/不相似文档对**，让它学会区分「什么使两文档相似或不同」。类比对比解释（contrastive explanation）：理解「为什么是 P 而不是 Q」。例如要学「狗」，仅给特征（尾巴、鼻子、四条腿）不够（猫也有），需对照「为什么是狗不是猫」才能学到区分性特征（Figure 7-5）。

> [!warning] Word2Vec 是对比学习的鼻祖
> NOTE（p330）：**Word2Vec** 用句中邻近词作正例、随机采样词作负例，是最早用神经网络做对比学习的 NLP 突破之一——正例（邻居）与负例（随机非邻居）contrast。

#### SBERT（p331）

> [!warning] 原始 BERT 做句向量的两大问题
> 1. **cross-encoder（交叉编码器）**：把两句用 `[SEP]` 拼接同时送入 Transformer，加分类头输出相似度分数。但它**不产生嵌入向量**，且在 10,000 句集合里找最相似对需 $\frac{n(n-1)}{2}=49\,995\,000$ 次推断，开销爆炸（Figure 7-6）。
> 2. 直接用 BERT 平均输出层或取 `[CLS]` 生成句向量，效果**还不如平均 GloVe 词向量**。

> [!tip] sentence-transformers 的解法（Figure 7-7）
> - 抛弃分类头，对最后一层做 **mean pooling** 得到句向量 → 称为 **bi-encoder / SBERT**。
> - 用 **Siamese（孪生）架构**：两个权重共享的 BERT，分别编码两句，再优化句向量间的相似度。
> - bi-encoder 快且能产出嵌入；cross-encoder 精度通常更高但不产嵌入。两者都靠对比学习优化句对（不）相似度。

#### Creating an Embedding Model（p336）

##### Generating contrastive examples（p337）

> [!note] 用什么数据造正负对
> 预训练常用 **NLI（Natural Language Inference）** 数据集：前提(premise)与假设(hypothesis)的关系分 entailment（蕴含=正例）、contradiction（矛盾=负例）、neutral。例如前提「他在影院看 Coco」vs 假设「他在家看 Frozen」=矛盾（负例）；vs「在电影院看迪士尼电影 Coco」=蕴含（正例）（Figure 7-8）。书中用 **GLUE** 基准中的 **MNLI** 语料（label: 0=entailment, 1=neutral, 2=contradiction）。

```python
from datasets import load_dataset
# 0=entailment, 1=neutral, 2=contradiction
dataset = load_dataset("glue", "mnli", split="train")
# 例：premise='One of our number will carry out you...', label=0 (entailment)
# 转成 sentence-transformers 可用的 InputExample
train_examples = [InputExample(texts=[row["premise"], row["hypothesis"]], label=row["label"]) for row in dataset]
train_dataloader = DataLoader(train_examples, shuffle=True, batch_size=16)
```

##### Train model（p340）

> [!note] 从零训练组件
> 1. 词嵌入模型：`models.Transformer('bert-base-uncased')`（或 `microsoft/mpnet-base` 通常更好）。
> 2. 池化策略：`models.Pooling(...)` 默认 **平均池化（mean pooling）**。
> 3. 损失：先以最早的 **SoftmaxLoss** 示意。
> 
> NOTE：sentence-transformers 默认**所有层可训练**（一般不建议冻结，解冻全层效果更好）。`train_objectives` 支持多任务（可把整个 GLUE 一起训）。

```python
from sentence_transformers import SentenceTransformer, losses
word_embedding_model = models.Transformer('bert-base-uncased')
pooling_model = models.Pooling(word_embedding_model.get_word_embedding_dimension())
model = SentenceTransformer(modules=[word_embedding_model, pooling_model])
train_loss = losses.SoftmaxLoss(model=model, sentence_embedding_dimension=768, num_labels=3)
model.fit(train_objectives=[(train_dataloader, train_loss)], epochs=1)  # V100 上约 1 小时
```

##### In-depth Evaluation（p345）

> [!note] STSB 评测（语义文本相似度，1–5 分 → 归一化到 0–1）

```python
sts = datasets.load_dataset('glue', 'stsb', split='train')
sts = sts.map(lambda x: {'label': x['label'] / 5.0})   # 归一化
evaluator = EmbeddingSimilarityEvaluator.from_input_examples(
    [InputExample(texts=[s['sentence1'], s['sentence2']], label=s['label']) for s in sts])
print("Baseline: ", evaluator(SentenceTransformer('bert-base-uncased')))  # 0.6146
print("Trained model: ", evaluator(model))                                  # 0.7377
```

> [!tip] 实测数字
> 基线（未训练 `bert-base-uncased`）STSB = **0.6146**；经 SoftmaxLoss 训练后 = **0.7377**——从 0.61 提升到 0.74。

> [!info] MTEB：统一评测基准（p345）
> 单一 STSB 不够。**MTEB（Massive Text Embedding Benchmark）** 涵盖 **8 类嵌入任务、58 个数据集、112 种语言**，并有公开排行榜（兼顾精度与延迟）。示例 `Banking77Classification` 结果：`accuracy=0.7825`、`f1=0.7821`。

#### Loss Functions（p347）

> [!warning] SoftmaxLoss 不推荐
> 虽用于演示，但一般不推荐；下文两个损失更常用、性能更好。其他如 MarginMSE 适合训 cross-encoder。

##### Cosine Similarity Loss（p348）

> [!note] 原理
> 对每个句对给定 0–1 的相似度标签（Figure 7-9），计算两个嵌入的**余弦相似度**并与标签对比，让模型学到相似程度。适用于 STS 类任务。

$$\cos(u,v)=\frac{u\cdot v}{\|u\|\,\|v\|}$$

```python
# 用 STSB（自带相似度分数）训 CosineSimilarityLoss
cosine_model = SentenceTransformer(modules=[word_embedding_model, pooling_model])
train_loss = losses.CosineSimilarityLoss(model=cosine_model)
cosine_model.fit(train_objectives=[(train_dataloader, train_loss)], epochs=1)
# 评测：Trained model + Cosine Similarity Loss: 0.848
```

> [!tip] 实测：Cosine Similarity Loss 达 **0.848**，明显优于 SoftmaxLoss（0.74）。（注意两者训/评任务不同，直接横比不完全公平。）

##### Multiple Negatives Ranking Loss（p351）

> [!note] 原理（又称 InfoNCE / NTXentLoss）
> 原则上**只用正例对**（如问答、图文、标题/摘要）。负例靠把不同正例对**混搭**构造，称为 **in-batch negatives**（Figure 7-10）：把一篇论文标题配上另一篇完全不同的摘要即成负对。计算余弦相似度后当作分类任务用交叉熵优化。

```python
dataset = load_dataset("glue", "mnli", split="train").filter(lambda x: x['label']==0)  # 仅保留正例
mnr_model = SentenceTransformer(modules=[word_embedding_model, pooling_model])
train_loss = losses.MultipleNegativesRankingLoss(model=mnr_model)
mnr_model.fit(train_objectives=[(train_dataloader, train_loss)], epochs=1)
# 评测：Trained model + MNR Loss: 0.818
```

> [!tip] 实测与技巧
> MNR Loss = **0.818**，比 SoftmaxLoss（0.74）更准。TIP：**batch 越大越好**——负例更多、任务更难，模型需从更大候选集找最佳匹配。
> 
> > [!warning] easy vs hard negatives
> > in-batch 负例往往与问题完全无关（easy negative），任务太简单。更想要**紧密相关但答非所问**的 hard negative（如问「阿姆斯特丹多少人」→「乌得勒支超百万人，比阿姆斯特丹多」）。hard negative 让模型学更细微的表示，性能提升明显（Figure 7-11）。可用点积替代余弦（利于长文本），但聚类任务上点积通常较差。

#### Fine-tuning an Embedding Model（p357）

> [!note] 直接微调预训练模型
> 从零训练昂贵耗时；sentence-transformers 提供大量预训练模型作底座。最常用 **`all-mpnet-base-v2`**（跨场景表现好，见 MTEB 榜）。微调代码与训练几乎一致，只是把 `bert-base-uncased` 换成预训练模型 + MNR Loss。
> 
> TIP：也可先对预训练 BERT 做 **Masked Language Modeling** 做领域自适应，再作为嵌入模型底座。

##### Supervised（p358）

```python
model = SentenceTransformer('all-mpnet-base-v2')
train_loss = losses.MultipleNegativesRankingLoss(model=model)
model.fit(train_objectives=[(train_dataloader, train_loss)], epochs=1)
```

> [!note] 数据是关键难点
> 需大量**高质量**数据；正例易造，hard negative 显著提升数据制作难度。NOTE：书上示例用 MNLI 微调略冗余（模型已在类似 NLI 上训过），但领域数据微调流程相同。

##### Augmented SBERT（p360）

> [!warning] 痛点
> 训练/微调常需 **10 亿+** 句对；多数场景只有少量标注数据，无法抽取如此大量句对。

> [!note] 解法：用慢而准的 cross-encoder 造「银标」数据（Figure 7-12）
> 1. 用少量**金标（gold）**数据微调一个 cross-encoder（BERT）。
> 2. 造新句对。
> 3. 用该 cross-encoder 给新句对打标 → 得到更大的**银标（silver）**数据集（预测值，非真值）。
> 4. 用 gold + silver 训练 bi-encoder（SBERT）。

```python
cross_encoder = CrossEncoder('bert-base-uncased')
cross_encoder.fit(train_dataloader=gold_dataloader)        # 步骤1
# 步骤2+3：随机/语义检索采样句对，用 cross_encoder.predict 打银标
silver['label'] = cross_encoder.predict(list(zip(silver['sentence1'], silver['sentence2'])))
# 步骤4：gold+silver 合并，CosineSimilarityLoss 训 bi-encoder
data = pd.concat([gold, silver]).drop_duplicates(subset=['sentence1','sentence2'])
loss = losses.CosineSimilarityLoss(model=model)
model.fit(train_objectives=[(dataloader, loss)], epochs=1)
```

> [!tip] 实测数字
> 仅用 gold：性能 **0.804**；加入 silver 后升至 **0.830**。无需人工标注成千上万句对即可扩数据。

#### Unsupervised Learning（p365）

> [!note] 无标签场景
> 现实常无现成标签。无监督方法一般弱于有监督，常见有 SimCSE、Contrastive Tension (CT)、TSDAE、GPL。书中讲 **TSDAE** 与 **GPL**（可组合）。

##### TSDAE（p366）

> [!note] 基于 Transformer 的去噪自编码器
> 完全无标签：对输入句**随机删掉一定比例词**制造噪声 → encoder(+pooling) 映射成句向量 → decoder 从向量重建原句（Figure 7-13）。类似 MLM，但重建整句。训练后只用 encoder 产嵌入（decoder 仅用于判断重建质量）。NOTE：用 **CLS pooling** 而非 mean pooling（作者发现差异小，且 mean pooling 丢失位置信息）。

```python
model = SentenceTransformer(modules=[models.Transformer('bert-base-uncased'),
                                     models.Pooling(768, pooling_mode='cls')])
train_dataset = DenoisingAutoEncoderDataset(list(train_data['sentence1'] + train_data['sentence2']))
train_loss = losses.DenoisingAutoEncoderLoss(model)
model.fit(train_objectives=[(train_dataloader, train_loss)], epochs=1)
```

> [!tip] 实测：无标签训练 TSDAE 得分 **0.74**，相当可观。

##### Domain Adaptation（p372）

> [!note] 领域自适应
> 目标：把现有嵌入模型更新到内容不同的**目标域（out-domain）**（Figure 7-14）。一种方法是 adaptive pre-training：先用 TSDAE/MLM 在目标域无监督预训练，再用有标签数据微调（Figure 7-15）。但需先在大数据上预训再监督微调，算力昂贵。

##### Generative Pseudo-Labeling（p374）

> [!note] GPL：在预训练模型之上跑、无需标签
> 三步造标注数据（Figure 7-16~7-18）：
> 1. **生成查询**：用生成模型（如 T5）为每篇无标签文本生成若干问题（正例）。如文本「Coco 是皮克斯电影」→「谁制作了 Coco？」。
> 2. **挖掘负例**：用预训练嵌入模型检索与查询相关的文本作负例（如「狮子王由迪士尼制作」）。
> 3. **打分过滤**：用预训练 cross-encoder 给 query/passage 对打分，滤除假负例（用打分而非硬正负标签，更细腻）。
> 最终得到 (query, 正例, 负例) 三元组用于训练。

```python
import gpl
gpl.train(
    path_to_generated_data=".", base_ckpt="distilbert-base-uncased",
    generator="BeIR/query-gen-msmarco-t5-base-v1",
    retrievers=["msmarco-distilbert-base-v3"],
    cross_encoder="cross-encoder/ms-marco-MiniLM-L-6-v2",
    gpl_steps=10000, queries_per_passage=1, output_dir="output", use_amp=True)
# 评测：0.8246
```

> [!tip] 实测：GPL 在**完全无标签**数据上拿到 **0.82**（作者原实验需 V100 训约 1 天，建议先用小数据集试水）。

#### Summary（p380）

> [!note] 本章核心结论
> - 嵌入模型是 NLP 应用基石；可用[[对比学习]]从零训练与微调。
> - 原始 BERT 句向量有 cross-encoder 开销大、平均池化不如 GloVe 的问题；**sentence-transformers**/SBERT 用 Siamese bi-encoder + mean pooling 解决。
> - 正/负例可从 NLI（MNLI）构造；评测用 STSB 与 MTEB（8 任务/58 数据集/112 语言）。
> - 损失函数：SoftmaxLoss（演示用）、CosineSimilarityLoss（0.848）、MNR Loss（0.818，batch 越大越好，重视 hard negatives）。
> - 微调：`all-mpnet-base-v2` + 监督；Augmented SBERT 用 cross-encoder 造 silver 数据（0.804→0.830）。
> - 无监督：TSDAE（去噪自编码，0.74）、GPL 生成式伪标注（0.82，全无标签）。

> [!abstract] 全书作者
> **Jay Alammar**（Cohere 工程研究员，知名 AI 可视化博客作者，Deeplearning.ai/Udacity 课程合著者）；**Maarten Grootendorst**（临床数据科学家，BERTopic/PolyFuzz/KeyBERT 作者与维护者）。

## 复习检查清单

- [ ] **文本分类四范式**：全监督（冻结 BERT+分类头 / SBERT+逻辑回归）、零样本（嵌入余弦 / NLI=`bart-large-mnli`）、生成式（GPT 零样本/少样本）、NER（SpaCy+GPT-3.5）各自适用场景？
- [ ] **零样本分类两种路线差异**：嵌入余弦相似度（标签描述 vs 句子）与 NLI 前缀法（premise/hypothesis）的实现与 F1 对比（0.81 vs 0.81，少样本 GPT 0.92）？
- [ ] **语义搜索三阶段**：Dense Retrieval（Cohere+Annoy）→ Reranking（cross-encoder `rerank-english-02`）→ Generative Search（RAG）；MAP/nDCG 指标含义？
- [ ] **稠密检索 vs 稀疏检索**：bi-encoder 与 cross-encoder 在延迟/精度上的取舍（10k 句需 4999.5 万次推断）？
- [ ] **BERTopic 四步**：句嵌入 + UMAP 降维 + HDBSCAN 聚类 + c-TF-IDF 主题表示；表示模型 KeyBERTInspired/POS/MMR/生成式如何选？
- [ ] **GPT 采样参数**：temperature / top_p / top_k 对多样性与确定性的影响，如何组合避免退化？
- [ ] **Prompt Engineering 层次**：基础组件（指令/上下文/输入/输出指示器）与高级模块化组件、chain prompting 的串接逻辑？
- [ ] **推理增强**：CoT / Zero-shot CoT（"Let's think step by step"）/ Self-Consistency（多采样投票）/ ToT 的区别与用法？
- [ ] **输出验证两招**：few-shot 示例约束 + 语法约束采样（llama-cpp-python，如 JSON/日期格式）？
- [ ] **多模态 ViT**：把图切成 16×16 patch 当 token 线性投影进 encoder，为何与文本处理同质？
- [ ] **CLIP 对比学习**：图文双编码器 + 对比损失，使图文落在同一向量空间（如 `[1,512]`），零样本分类/检索/生成引导原理？
- [ ] **BLIP-2 Q-Former**：可训练模块桥接冻结 ViT 与 LLM，两阶段（表征学习 + soft visual prompt）节省算力？
- [ ] **四种分词粒度**：word/subword/character/byte 的优劣；子词为何能表达新词且比字符级省 context（约 3×）？
- [ ] **主流分词器对比**：BPE（GPT-2/4）、WordPiece（BERT）、SentencePiece（LLaMA/T5）；GPT-4/StarCoder 把空白聚合成单 token、FIM 三 token 的用途？
- [ ] **上下文词嵌入**：DeBERTa v3 输出 `[1,4,384]`，静态 vs 上下文（同词不同境不同向量），支撑 NER/抽取式摘要？
- [ ] **Word2Vec 双引擎**：Skipgram（滑窗取邻居）+ Negative Sampling（随机负例），对比训练思想，歌曲推荐相似度达 0.997？
- [ ] **对比学习本质**：喂相似/不相似对学区分性特征；**Word2Vec** 是其鼻祖；可用于图文配对（多模态生成）？
- [ ] **SBERT 架构**：Siamese bi-encoder + mean pooling，解决 cross-encoder 不产嵌入与开销大；SoftmaxLoss 仅演示？
- [ ] **损失函数取舍**：CosineSimilarityLoss（0.848）vs MNR Loss（0.818，大 batch + hard negatives 更佳）vs SoftmaxLoss（0.74）？
- [ ] **评测基准**：STSB（语义相似度）与 MTEB（8 任务/58 数据集/112 语言），`all-mpnet-base-v2` 常用底座？
- [ ] **微调与无监督路线**：Augmented SBERT（gold+silver 0.804→0.830）、TSDAE（去噪自编码 0.74）、GPL（生成式伪标注 0.82，全无标签）？
- [ ] **领域自适应**：adaptive pre-training / adaptive fine-tuning，以及 GPL 直接在预训练模型上跑省算力？

## 相关笔记

- Hands-On-Large-Language-Models-笔记索引 — 本书总索引与章节导航
- **文本分类** — Chapter 1 全/零样本/生成式分类与 NER
- **语义搜索与检索** — Chapter 2 稠密检索、重排、RAG
- **BERTopic-主题建模** — Chapter 3 UMAP+HDBSCAN+c-TF-IDF
- **GPT-文本生成与提示工程** — Chapter 4 采样参数、CoT、输出验证
- **多模态模型-ViT-CLIP-BLIP2** — Chapter 5 图文对齐与桥接
- **分词器与词元嵌入** — Chapter 6 BPE/WordPiece/SentencePiece
- **Word2Vec-与-对比学习** — Chapter 6/7 Skipgram+负采样、对比训练
- **SBERT-与-sentence-transformers** — Chapter 7 bi-encoder 架构与训练
- **嵌入模型损失函数-MNR-Cosine** — Chapter 7 损失函数与评测 MTEB
- **MTEB-嵌入模型排行榜** — 统一评测基准参考
- [[对比学习]] — 贯穿 Chapter 6/7 的核心训练范式
- **领域自适应与无监督嵌入-TSDAE-GPL** — Chapter 7 无标签训练
