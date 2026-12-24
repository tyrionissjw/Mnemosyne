---
title: "Hands-On Large Language Models"
source: "Hands-On Large Language Models (for True Epub) (Jay Alammar, Maarten Grootendorst) (Z-Library).pdf"
author: "Jay Alammar, Maarten Grootendorst"
tags:
  - AI
  - LLM
  - 大语言模型
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 383
status: 精读完成
rating: 核心必复习
source_chars: 301401
---

# Hands-On Large Language Models

> [!abstract] 全文主线
> 本书（Jay Alammar & Maarten Grootendorst，O'Reilly 2024/2025 Early Release）以**实战**为主线，从「用」和「造」两条路径讲透大语言模型：
> - **Part 1 应用侧**：文本分类、语义检索（Neural Search）、文本聚类与主题建模、GPT 文本生成、多模态 LLM——全部基于现成 API（OpenAI / Cohere / Hugging Face）给出可运行代码与实验数字。
> - **Part 2 原理侧**：Token 与 Token Embedding、从零构建文本嵌入模型——深入到模型内部张量与训练机制。
> 核心学习方法论：**先跑通 API 调用 → 看 embedding 向量与相似度数字 → 再下钻到模型内部张量**，把「黑盒直觉」变成「可验证的数值结论」。

## 目录概览

| 章 | 标题 | 起点页码 |
|---|---|---|
| 1 | Categorizing Text（文本分类） | p8 |
| 2 | Semantic Search（语义检索） | p106 |
| 3 | Text Clustering and Topic Modeling（聚类与主题） | p181 |
| 4 | Text Generation with GPT Models（GPT 生成） | p321 |
| 5 | Multimodal Large Language Models（多模态） | p429 |
| 6 | Tokens and Token Embeddings（Token 与嵌入） | p519 |
| 7 | Creating Text Embedding Models（构建嵌入模型） | p632 |

> [!tip] 复习建议
> 本书是「原理 + 代码 + 数字」三位一体的实战书。复习时优先重做每章的相似度/分类数值实验，再回头对照 `## 复习检查清单` 自测。所有代码均基于 `transformers` / `openai` / `cohere` / `scikit-learn` / `PyTorch`。

---

### Chapter 1. Categorizing Text（文本分类）（p8）

> [!abstract] 本章主线
> 文本分类是 NLP 最基础任务。本章给出**四种递进方案**，按「是否需要标注数据 / 是否需要微调」两个维度展开：
> 1. 全监督 + 冻结 BERT 只训练分类头（F1≈0.85）
> 2. 预训练嵌入（SBERT）+ 逻辑回归（F1≈0.85，不微调 LLM）
> 3. 零样本（zero-shot）：把标签描述成句子，用余弦相似度归类（F1≈0.81→0.83）
> 4. 生成式模型（GPT）prompt 工程：zero-shot F1≈0.91，few-shot F1≈0.92
> 贯穿全书的度量：**余弦相似度**；贯穿全书的结论：**标注越少、模型越大，效果反而越好**。

#### 1.1 Supervised Text Classification（全监督文本分类）（p9）

标准流程（图 1-1 / 图 1-2）：
1. **特征提取**：用 LLM（而非传统词袋 BoW）把文本转成数值表示（embedding）。
2. **训练分类器**：在数值表示上训练分类器——逻辑回归、XGBoost、或神经网络。
3. **冻结 vs 解冻**：若不更新 LLM 权重称为 **freezing（冻结）**，训练快但精度低；解冻至少部分层可做 [[微调]]，精度更高。

> [!note] 关键结论
> 冻结（freeze）LLM 层能让训练显著加速，但一般精度不如微调——因为微调让 LLM 把文本表示得更贴合当前领域。

#### 1.2 Model Selection（模型选型）（p12）

| 架构 | 定位 | 特点 |
|---|---|---|
| [[BERT]] 类（BERT/RoBERTa/DistilBERT/ALBERT/DeBERTa） | 专精（specialization） | 易微调、单任务精度高 |
| **GPT** 类（ChatGPT 等） | 泛化（generalization） | 零/少样本强、任务面广 |

> [!tip] 推荐基线模型（可直接替换 `bert-base-cased` 试性能/速度权衡）
> `bert-base-uncased`、`roberta-base`、`distilbert-base-uncased`、`deberta-base`、`bert-tiny`、`albert-base-v2`。本书示例使用 `bert-base-cased`。

#### 1.3 Data（数据集）（p14）

使用 Hugging Face `rotten_tomatoes` 数据集：约 **5000 条正面 + 5000 条负面**影评。

```python
import pandas as pd
from datasets import load_dataset
tomatoes = load_dataset("rotten_tomatoes")
# Pandas 便于控制
train_df = pd.DataFrame(tomatoes["train"])
eval_df  = pd.DataFrame(tomatoes["test"])
```

> [!tip] 经典基线对照
> 即使聚焦 LLM，也建议用 **TF-IDF + LogisticRegression** 作为强基线对照，避免高估 LLM 收益。

#### 1.4 Classification Head（分类头）（p15）

训练两步法（图 1-4 / 1-5 / 1-6）：
1. 取现成 transformer（如 BERT）把文本转数值表示；训练时**冻结**模型以加速。
2. 在预训练模型之上加 **classification head**（通常是单层线性层，可能前置 dropout）。

> [!note] 本质
> 分类器 = 预训练 LLM + 一个线性层，特征提取与分类合一。第 10 章会改为**同时微调 LLM + 分类头**，精度更高。

#### 1.5 示例：冻结 BERT + simpletransformers 微调分类头（p19）

```python
from simpletransformers.classification import ClassificationModel
# 只训练分类器层
model_args = ClassificationArgs()
model_args.train_custom_parameters_only = True
model_args.custom_parameter_groups = [
    {"params": ["classifier.weight"], "lr": 1e-3},
    {"params": ["classifier.bias"],   "lr": 1e-3, "weight_decay": 0.0},
]
# 初始化预训练 BERT
model = ClassificationModel("bert", "bert-base-cased", args=model_args)
model.train_model(train_df)
result, model_outputs, wrong_predictions = model.eval_model(eval_df)
y_pred = np.argmax(model_outputs, axis=1)
```

实验结果（`classification_report`，p21）：

| 类别 | precision | recall | f1 | 说明 |
|---|---|---|---|---|
| 0（负面） | 0.84 | 0.86 | 0.85 | — |
| 1（正面） | 0.86 | 0.83 | 0.84 | — |
| **accuracy / macro avg** | 0.85 | 0.85 | 0.85 | 冻结 BERT 基线 |

> [!note] 关键数字
> 冻结 BERT + 分类头 → **F1 = 0.85**，作为本章后续方法的对照基线。

#### 1.6 Pre-Trained Embeddings + Logistic Regression（p22）

把特征提取与分类**彻底分离**（图 1-7 / 1-8 / 1-9）：
1. 用专训嵌入的 **SBERT** 生成 embedding（比通用 BERT 表示更准）。
2. 把 embedding 喂给逻辑回归等任意分类器。

```python
from sentence_transformers import SentenceTransformer
from sklearn.linear_model import LogisticRegression
model = SentenceTransformer('all-mpnet-base-v2')
train_embeddings = model.encode(train_df.text)   # 每条 768 维
eval_embeddings  = model.encode(eval_df.text)
clf = LogisticRegression(random_state=42).fit(train_embeddings, train_df.label)
y_pred = clf.predict(eval_embeddings)
```

> [!note] 关键数字
> 不微调 LLM，仅 SBERT(768 维) + 逻辑回归 → **F1 = 0.85**，与冻结 BERT 持平，但模型更小。

#### 1.7 Zero-shot Classification（零样本分类）（p26）

无标注数据时，用**标签描述** trick（图 1-11 / 1-12 / 1-13）：把标签写成句子（如 "A negative movie review"）并嵌入，再对每篇文档算余弦相似度，取最高者。

$$\text{cosine}(A,B)=\frac{A\cdot B}{\|A\|\|B\|}=\frac{\sum_i A_iB_i}{\sqrt{\sum_i A_i^2}\;\sqrt{\sum_i B_i^2}}$$

```python
model = SentenceTransformer('all-mpnet-base-v2')
eval_embeddings  = model.encode(eval_df.text)
label_embeddings = model.encode(["A negative review", "A positive review"])
from sklearn.metrics.pairwise import cosine_similarity
sim_matrix = cosine_similarity(eval_embeddings, label_embeddings)
y_pred = np.argmax(sim_matrix, axis=1)
```

| 标签措辞 | F1（macro） | 说明 |
|---|---|---|
| "A negative/positive review" | 0.81 | 零样本即不错 |
| "A **very** negative/positive **movie** review" | **0.83** | 措辞更具体 → 提升 |

> [!note] 关键结论
> 仅靠**改写标签措辞**（加入 "very" 与 "movie"）就把 F1 从 0.81 拉到 0.83——说明标签嵌入的质量直接决定零样本上限。
> [!tip] 少样本升级
> 若有少量标注样本，可将其嵌入与标签嵌入**平均**后加入比较，即把零样本变少样本（few-shot）。

#### 1.8 Natural Language Inference（NLI 零样本）（p34）

NLI 判断 premise（前提）下 hypothesis（假设）是**蕴含（entailment）**还是**矛盾（contradiction）**。用于零样本：文档作 premise，假设如 "This example is a positive movie review"，entailment 则判正面。

```python
from transformers import pipeline
pipe = pipeline(model="facebook/bart-large-mnli")        # 在 400k+ premise/hypothesis 对上训练
candidate_labels = ["negative movie review", "positive movie review"]
predictions = pipe(eval_df.text.values.tolist(), candidate_labels)
```

| 方法 | F1（macro） | 备注 |
|---|---|---|
| BART-large-mnli（NLI） | 0.81 | 无需微调 |

> [!tip] 替代模型
> `sentence-transformers` 的 cross-encoder `cross-encoder/nli-deberta-base` 天然适合 premise/hypothesis 配对任务。

#### 1.9 Classification with Generative Models（生成式模型分类）（p39）

生成式模型（GPT）不微调，而是用 **提示工程** 引导回答。核心是 **上下文学习**：仅靠 prompt 中的少量示例就让模型做新任务，内部权重不变。

##### 1.9.1 In-Context Learning（上下文学习）（p40）

> [!note] 易错点
> "learning" 加了引号——模型并非真正学习，权重未更新；每次调用都需重新提供示例。对超大模型（如 GPT-3）这是重大优势：免微调、低成本提示即可。

```python
from tenacity import retry, wait_random_exponential, stop_after_attempt
@retry(wait=wait_random_exponential(min=1, max=60), stop=stop_after_attempt(6))
def gpt_prediction(prompt, document, model="gpt-3.5-turbo"):
    messages=[{"role":"system","content":"You are a helpful assistant."},
              {"role":"user","content":prompt.replace("[DOCUMENT]", document)}]
    response = openai.ChatCompletion.create(model=model, messages=messages)
    return response["choices"][0]["message"]["content"]
```

> [!warning] 速率限制与费用
> 用 `tenacity` 做**指数退避（exponential backoff）**重试应对 API 限流；外部 API（OpenAI/Cohere）频繁调用会快速产生费用，需盯紧用量。

##### 1.9.2 Zero-shot with GPT（p44）

```python
zeroshot_prompt = """Predict whether the following document is positive or negative.
[DOCUMENT]
If it is positive say 1 and if it is negative say 0."""
document = "unpretentious , charming , quirky , original"
gpt_prediction(zeroshot_prompt, document)
```

> [!note] 关键数字
> GPT zero-shot → **F1 = 0.91**（0类 0.91 / 1类 0.91），全书目前最高，且完全未微调。
> [!warning] 反直觉结论
> 注：zero-shot GPT 虽高，但**微调通常优于 in-context learning**，尤其涉及领域数据——参数不更新则难捕捉任务细节。

##### 1.9.3 Few-shot with GPT（p47）

在 prompt 中加每类 2 个手写示例：

```python
fewshot_prompt = """Predict whether the following document is positive or negative.
[DOCUMENT]
Examples of negative reviews are:
- a film really has to be exceptional to justify ...
- the film , like jimmy's routines , could use a ...
Examples of positive reviews are:
- very predictable but still entertaining
- a solid examination of the male midlife crisis ...
If it is positive say 1 and if it is negative say 0."""
```

| 方案 | F1（macro） | 对比 |
|---|---|---|
| GPT zero-shot | 0.91 | 基线 |
| GPT few-shot | **0.92** | 略升（任务简单，提升有限） |

> [!note] 关键结论
> 任务越难/越复杂，few-shot 示例（尤其高质量示例）提升越大。多标签可通过 prompt 让模型返回逗号分隔的多个标签实现。

#### 1.10 Named Entity Recognition（命名实体识别 NER）（p50）

NER 是 **token 级分类**（图 1-17）。用 SpaCy + GPT-3.5-turbo 后端，无需训练即可抽自定义实体。

```python
import os, spacy
os.environ['OPENAI_API_KEY'] = "sk-..."
nlp = spacy.blank("en")
task = {"task": {"@llm_tasks": "spacy.NER.v1",
        "labels": "DATE,AGE,LOCATION,DISEASE,SYMPOM"}}
backend = {"backend": {"@llm_backends": "spacy.REST.v1",
          "api": "OpenAI", "config": {"model": "gpt-3.5-turbo"}}}
config = task | backend
nlp.add_pipe("llm", config=config)
doc = nlp("On February 11, 2020, a 73-year-old ...")
print([(ent.text, ent.label_) for ent in doc.ents])
# → [('February 11','DATE'),('2020','DATE'),('73','AGE'),...]
```

> [!info] 建议复习原书图表：图 1-18（SpaCy + GPT-3.5 实体可视化）
> 一句话概括：无需任何微调/训练，GPT 后端即可正确识别 DATE/AGE/LOCATION 等自定义实体；核心结论是**生成式 LLM 作为 NER 后端，把"抽什么实体"变成纯配置问题**。

#### 1.11 Summary（小结）（p54）

> [!abstract] 本章结论
> 从"全微调"到"零训练"四类方案在 Rotten Tomatoes 上 F1 递进：冻结 BERT 0.85 → SBERT+LR 0.85 → 零样本 0.81(→0.83) → GPT zero-shot 0.91 → GPT few-shot 0.92。下一章转向**无标签数据的非监督分类**——聚类与主题建模。

---

### Chapter 2. Semantic Search（语义检索）（p56）

> [!abstract] 本章主线
> 语义检索 = 按**含义**而非关键词匹配。三类系统可串联成流水线：
> 1. **Dense Retrieval（稠密检索）**：query 与文档都嵌入，取最近邻（图 2-1）。
> 2. **Reranking（重排序）**：对初筛结果用 cross-encoder 打相关性分重排（图 2-11，Bing 用此法）。
> 3. **Generative Search（生成式检索）**：末端用生成模型总结并引用来源（RAG/RETRO/Atlas）。
> 评估用 IR 指标 **MAP / nDCG**。

#### 2.1 Three Major Categories（三大类检索系统）（p57）

| 类型 | 输入 | 机制 | 代表 |
|---|---|---|---|
| Dense Retrieval | query | 嵌入后取最近邻 | 各类 embedding 模型 |
| Reranking | query + 候选结果集 | cross-encoder 打分重排 | monoBERT |
| Generative Search | query + 检索文档 | 生成答案并引用来源 | RAG / Bing AI / Bard |

> [!note] 关键定位
> 三类可组合进同一流水线：**dense retrieval（第一阶段初筛）→ rerank（第二阶段重排）→ generative（末端总结）**。

#### 2.2 Dense Retrieval（稠密检索）（p61）

##### 2.2.1 工作原理（p61）

embedding 把文本投到向量空间，语义相近的文本点靠近（图 2-4/2-5）。query 嵌入后取最近文档即为结果。

> [!warning] 两个设计决策
> 1. 不相关文档是否返回？可设**相似度阈值**过滤（语料无相关项时尤其必要）。
> 2. query 与最佳结果未必语义相似——检索模型需在 **question-answer 对**上训练（见第 13 章）。

##### 2.2.2 Dense Retrieval Example（Cohere + Annoy）（p63）

```python
!pip install cohere tqdm Annoy
import cohere, numpy as np, re, pandas as pd
from sklearn.metrics.pairwise import cosine_similarity
from annoy import AnnoyIndex
co = cohere.Client(api_key)
texts = text.split('.')                       # 拆句
texts = np.array([t.strip(' \n') for t in texts])
# 2. 嵌入
embeds = np.array(co.embed(texts=texts).embeddings)
print(embeds.shape)                          # (15, 4096) → 15句, 每句4096维
# 3. 建索引
search_index = AnnoyIndex(embeds.shape[1], 'angular')
for i, e in enumerate(embeds): search_index.add_item(i, e)
search_index.build(10)
search_index.save('test.ann')
# 4. 检索
def search(query):
    q = co.embed(texts=[query]).embeddings[0]
    ids = search_index.get_nns_by_vector(q, 3)
    return pd.DataFrame({'texts': texts[ids], 'distance': [...]})
```

> [!note] 关键数字（Interstellar 维基，Cohere 4096 维）
> | Query | Top 结果 | Distance |
> |---|---|---|
> | "How much did the film make?" | "worldwide gross over $677 million" | 最小 |
> | "Tell me about the $$$?" | "worldwide gross over $677 million" | 1.244 |
> | "Which actors are involved?" | "It stars Matthew McConaughey, Anne Hathaway..." | 0.918 |
> | "How was the movie released?" | "first released on film stock..." | 0.872 |
> 关键词 "much"/"make" 未出现在答案中，纯关键词检索做不到——这正是语义检索优势。

##### 2.2.3 Caveats（局限）（p69）

> [!warning] 三大坑
> 1. **无答案也返回**：语料无相关项时仍给最近结果；启发式——设最大距离阈值。可借用户点击满意度反馈迭代。
> 2. **精确匹配需求**：适合关键词检索 → 用 **hybrid search（语义+关键词）**。
> 3. **领域漂移**：在互联网/Wiki 训练的检索模型直接部署到法律等域会掉点。

##### 2.2.4 Chunking Long Texts（长文本分块）（p73）

Transformer 有上下文上限，长文必须分块（图 2-6/2-7/2-8）。两种策略：

| 策略 | 做法 | 评价 |
|---|---|---|
| 每文档 1 向量 | 只嵌标题/开头，或块嵌入后**平均**成单向量 | 信息高度压缩丢失细节，demo 可用、真系统不佳 |
| 每文档多向量（推荐） | 文档切块各自嵌入，索引=块向量 | 覆盖全、捕获独立概念，表达力强 |

> [!tip] 分块粒度
> 句级（过细、缺上下文）/ 段落级（短段落佳）/ 每 4–8 句一块；可用**重叠块**（含前后文）或**把标题拼进块**保留上下文（图 2-8）。未来或用 LLM 动态切分。

##### 2.2.5 Nearest Neighbor vs Vector Databases（p77）

| 规模 | 方案 |
|---|---|
| 千~万级向量 | NumPy 直接算距离即可 |
| 百万级以上 | **近似最近邻（ANN）**库：Annoy / FAISS（毫秒级，可上 GPU/集群） |
| 需增删/过滤 | [[向量数据库]]：Weaviate / Pinecone（免重建索引、支持过滤） |

##### 2.2.6 Fine-tuning embedding models（微调嵌入模型）（p77）

与分类章同理：用 `(query, 相关结果)` 对训练，使相关 query 嵌入靠近结果、无关 query 远离（图 2-9/2-10）。

> [!note] 训练数据构造
> 正例：`"Interstellar release date"` / `"When did Interstellar premier"` 都相关于 `"Interstellar premiered on October 26, 2014..."`；负例：`"Interstellar cast"` 不相关。微调让正例距离↓、负例距离↑。

#### 2.3 Reranking（重排序）（p80）

在已有检索系统末端加一步，按相关性重排候选（图 2-11）。Bing 用 BERT 类模型做此步大幅提升。

##### 2.3.1 Reranking Example（Cohere rerank）（p81）

```python
import cohere
co = cohere.Client(API_KEY)
MODEL_NAME = "rerank-english-02"
query = "film gross"
results = co.rerank(query=query, model=MODEL_NAME, documents=texts, top_n=3)
for idx, r in enumerate(results):
    print(f"Rank {idx+1} | idx {r.index} | score {r.relevance_score:.2f} | {r.document['text']}")
```

> [!note] 关键数字
> | Rank | Doc | Relevance |
> |---|---|---|
> | 1 | "worldwide gross over $677 million" (idx10) | **0.92** |
> | 2 | "praise from many astronomers" (idx12) | 0.11 |
> | 3 | "dystopian future" (idx2) | 0.03 |
> reranker 对首条极自信（0.92），其余骤降——对比明显。

##### 2.3.2 Open Source：Sentence Transformers（p84）

本地搭建检索+重排用 `sentence_transformers`（sbert.net 的 Retrieve & Re-Rank 章节）。

##### 2.3.3 How Reranking Models Work（cross-encoder / monoBERT）（p84）

> [!note] 机制
> reranker 以 **cross-encoder** 形式把 query 与候选**同时**喂入模型，能看全文后再打 0–1 相关性分。本质是**分类问题**（输出 0 无关 / 1 高度相关），即 monoBERT（Multi-Stage Document Ranking with BERT）。

#### 2.4 Generative Search（生成式检索）（p85）

末端生成步骤总结并引用来源（图 2-12）。当前生成式 LLM **不可靠的事实检索者**，会产出连贯但错误的文本——即 **hallucination**。故生成式检索被训练**引用来源并附链接**。

> [!note] 现状
> 仍处早期，源自 **[[RAG|检索增强生成]]**（RAG / RETRO / Atlas）。Bing AI、Google Bard 为典型。

#### 2.5 Other LLM applications（其他检索应用）（p87）

- **合成数据提升嵌入**：GenQ、InPars-v2——看文档生成可能 query，再微调检索系统。
- **拆解复杂查询**：用生成模型推理把问题拆成子查询顺序求解（DSP: Demonstrate-Search-Predict）。

#### 2.6 Evaluation metrics（评估指标）（p89）

需三件套：文本档案 + query 集 + 相关性判定（图 2-13/2-14/2-15）。

> [!question] 为何不能只看"召回数"？
> 两系统都只召回 1/3 相关结果，但一个排在第 1 位、一个排第 3 位——显然前者更好。需奖励**高位命中**。

##### 2.6.1 Mean Average Precision（MAP）（p92）

Precision@k 在第 k 位只看前 k 个结果的正确率：

$$\text{Precision@}k=\frac{\text{前 }k\text{ 个中相关数}}{k}$$

Average Precision（AP）= 在每个**相关结果出现的位置**上 Precision@k 的均值；MAP = 跨所有 query 的 AP 均值。

> [!note] 关键数字（书例，早期版本数值为示意）
> 同一 query 下 System 1 的 AP ≈ **0.6**，System 2 的 AP ≈ **0.1**——System 1 把相关结果放在更重要（靠前）的位置，得分显著更高。
> [!warning] 原文矛盾标注
> 早期 Release 正文称 AP(System1)=0.6、System2=0.1，但图 2-18 文字又说"average them to arrive at an Average Precision score of 0.61"，且未完整展示逐位算术。该示例为示意性质，实际 AP 应严格按"相关位置上的 Precision@k 取平均"计算，复习时以公式为准。

> [!abstract] 本章结论
> 稠密检索靠 embedding 相似度（Cohere 4096 维，最近邻用 Annoy/FAISS/向量库）；rerank 用 cross-encoder 把相关性 0.92 压到首条；生成式检索需引用来源以防幻觉；评估用 MAP/nDCG 奖励高位命中。

---

### Chapter 3. Text Clustering and Topic Modeling（文本聚类与主题建模）（p97）

> [!abstract] 本章主线
> 无监督技术：先把文档**聚类**发现结构，再给聚类**命名**即主题建模。核心方法 **BERTopic** = 聚类（嵌入→降维→HDBSCAN）+ 主题表示（c-TF-IDF）→ 可选 LLM 微调标签。整条流水线高度模块化（"乐高式"）。

#### 3.1 Text Clustering（文本聚类）（p100）

> [!tip] 价值
> 聚类是无监督探索性数据分析利器：发现重复支持问题、驱动 SEO、检测社媒话题趋势、找重复内容、甚至可视化发现错误标签、加速标注。无标签约束 → 自由度高，但评估难（无 ground truth）。

##### 3.1.1 数据集（p101）

Hugging Face `maartengr/arxiv_nlp`：ArXiv 上 ML/NLP 领域论文摘要。

```python
from datasets import load_dataset
dataset = load_dataset("maartengr/arxiv_nlp")["train"]
abstracts  = dataset["Abstracts"]
years      = dataset["Years"]
categories = dataset["Categories"]
titles     = dataset["Titles"]
```

##### 3.1.2 聚类流水线三步（p102）

| 步骤 | 作用 | 默认工具 |
|---|---|---|
| 1. Embed | 文本→embedding（语义相似则靠近） | `sentence-transformers` |
| 2. Reduce | 降维，规避维度灾难 | **UMAP** |
| 3. Cluster | 对降维后向量聚类 | **HDBSCAN** |

**1. Embed documents（p103）**

```python
from sentence_transformers import SentenceTransformer
embedding_model = SentenceTransformer('all-MiniLM-L6-v2')
embeddings = embedding_model.encode(abstracts)   # 每篇 ≥384 维
```

**2. Reduce dimensionality（p105）**

> [!warning] 维度灾难
> 维度↑ → 每维可能值指数增长、距离概念变模糊、簇更弥散难分。降维必有信息损失，是"降维 vs 保信息"的权衡。UMAP 比 PCA 更擅长非线性结构。

```python
from umap import UMAP
umap_model = UMAP(n_neighbors=15, n_components=5, metric='cosine')
reduced_embeddings = umap_model.fit_transform(embeddings)
```

**3. Cluster embeddings（p107）**

```python
from hdbscan import HDBSCAN
hdbscan_model = HDBSCAN(min_cluster_size=15, metric='euclidean')
hdbscan_model.fit(reduced_embeddings)
labels = hdbscan_model.labels_
```

> [!note] 为何 HDBSCAN
> 密度聚类变体，无需指定簇数，能**检测离群点**（不属于任何簇的点标为 -1），避免强行聚合噪声。

#### 3.2 Topic Modeling（主题建模）（p112）

传统主题建模：发现语料中潜在主题，每主题用一组关键词/短语表示。

##### 3.2.1 LDA（p113）

**LDA** 假设每主题是词表上的概率分布，每文档是主题的混合。如 LLM 文档高概率含 "BERT/self-attention/transformers"，RL 文档含 "PPO/reward/rlhf"。

##### 3.2.2 BERTopic 概览（p114）

**BERTopic** 利用聚类哲学：语义相似文档的簇即一个主题。模块化架构，新模型可随时接入。

#### 3.3 BERTopic 核心算法（p115）

##### 3.3.1 Step 1 — 聚类（同 3.1.2）（p116）

sentence-transformers 嵌入 → UMAP 降维 → HDBSCAN 聚类（图 3-8）。

##### 3.3.2 Step 2 — c-TF-IDF 表示主题（p117）

不用簇质心（需长期保存嵌入，百万级不可行），而用**词袋**；并用 **c-TF-IDF（class-based TF-IDF）** 给词加权——衡量"词在簇间"的重要性：

$$\text{c-TF-IDF}(x,c)=\text{tf}_{x,c}\cdot\log\!\left(1+\frac{A}{f_x}\right)$$

- $\text{tf}_{x,c}$：词 $x$ 在簇 $c$（合并该簇所有文档后的长文档）中的词频
- $A$：每簇平均词数
- $f_x$：词 $x$ 跨所有簇的总频次
- $+1$ 保证对数内为正（同经典 TF-IDF）

> [!note] 关键结论
> c-TF-IDF 不用 LLM、不考虑语义上下文——但它计算极轻，作为起点后再用 GPT 类重算力模型精炼。聚类与表示两步相对独立：生成主题无需追踪每文档嵌入，模块可任意替换（k-Means 替 HDBSCAN、PCA 替 UMAP）。

##### 3.3.3 模块化（lego blocks）（p120）

> [!tip] 乐高式
> 嵌入/降维/聚类/主题生成每块都可替换。核心仍是**单簇单文档**的聚类任务（多主题文档可后处理近似）。

#### 3.4 Code Overview（代码）（p122）

##### 3.4.1 默认三行（p122）

```python
from bertopic import BERTopic
topic_model = BERTopic()
topic_model.fit(documents)
```

##### 3.4.2 显式六步（p123）

```python
embedding_model = SentenceTransformer("all-MiniLM-L6-v2")        # 1 嵌入
umap_model      = UMAP(n_neighbors=15, n_components=5)            # 2 降维
hdbscan_model   = HDBSCAN(min_cluster_size=15)                    # 3 聚类
vectorizer_model = CountVectorizer(stop_words="english")          # 4 分词
ctfidf_model     = ClassTfidfTransformer()                        # 5 c-TF-IDF
representation_model = KeyBERTInspired()                          # 6 (可选) LLM 微调
topic_model = BERTopic(embedding_model=embedding_model, umap_model=umap_model,
                       hdbscan_model=hdbscan_model, vectorizer_model=vectorizer_model,
                       ctfidf_model=ctfidf_model, representation_model=representation_model)
```

##### 3.4.3 示例与探索（p125）

```python
topics, probs = topic_model.fit_transform(abstracts)
topic_model.get_topic_info()      # 概览
topic_model.get_topic(2)          # 某主题 top 词 + c-TF-IDF 权重
topic_model.find_topics("topic modeling")   # 语义搜主题
```

> [!note] 关键数字（ArXiv NLP 实验）
> | 输出 | 值 |
> |---|---|
> | 主题总数 | 321（含 -1 离群簇） |
> | 离群簇 topic -1 | 11648 篇（HDBSCAN 不强制归入） |
> | topic 0 | `question_answer_questions_qa`，1554 篇 |
> | topic 2 | `summarization_summaries_summary`，关键词权重 summarization 0.030 / summaries 0.019 / summary 0.018 / abstractive 0.016 / **rouge 0.009**（摘要评估指标） |
> | find_topics("topic modeling") | 命中 topic 17，相似度 **0.675**；其关键词含 topic/topics/**lda**/latent/**dirichlet**/allocation/clustering |
> [!warning] 复现性
> UMAP 是随机的，每次跑结果不同——需给 UMAP 传 `random_state` 固定结果。

#### 3.5 (Interactive) Visualizations（可视化）（p131）

基于 Plotly 交互可视化：

```python
topic_model.visualize_topics()            # 主题间距离图（图 3-14，圆越大文档越多）
topic_model.visualize_documents(titles, topics=[...])   # 文档级 2D（图 3-15）
topic_model.visualize_barchart(topics=list(range(8)))   # 关键词条形图（图 3-16）
```

> [!warning] 可视化必有信息损失
> 降维可视化只是近似，可能把簇拉近/推远；**人工抽检簇内文档**是聚类分析关键一环。

#### 3.6 Representation Models（表示模型 / 标签精炼）（p137）

c-TF-IDF 给出的初排词作候选，用多种 LLM 微调重排。

##### 3.6.1 KeyBERTInspired（p139）

受 KeyBERT 启发：每主题随机采样 500 文档→算 c-TF-IDF 找代表文档→嵌入平均得主题向量→用余弦相似度对候选词重排。

```python
from bertopic.representation import KeyBERTInspired
representation_model = KeyBERTInspired()
topic_model.update_topics(abstracts, representation_model=representation_model)
```

> [!note] 效果示例
> topic 2 从 `summarization|summaries|summary|abstractive|extractive` → 更可读的 `summarizers|summarizer|summarization|summarisation|summaries`。

##### 3.6.2 Part-of-Speech（p143）

用 SpaCy 只保留名词，得到直观标签。

```python
from bertopic.representation import PartOfSpeech
representation_model = PartOfSpeech("en_core_web_sm")
topic_model.update_topics(abstracts, representation_model=representation_model)
```

##### 3.6.3 Maximal Marginal Relevance（MMR，多样性）（p146）

c-TF-IDF 不辨 "car"/"cars" 同义 → 冗余。**MMR** 用多样性参数 λ，从 30 候选挑 10 个既代表又互异的关键词。

```python
from bertopic.representation import MaximalMarginalRelevance
representation_model = MaximalMarginalRelevance(diversity=0.3)
```

> [!note] 效果
> topic 2 去重后只留一个 "summarization"，并补入 `multidocument|documents|evaluation` 等多样词。

##### 3.6.4 Text Generation（用生成式 LLM 打标签）（p150）

在**主题级**（非文档级）生成标签，把 API 调用从百万级降到百级，省时省钱。Prompt 三要素：`[DOCUMENTS]`（c-TF-IDF 最相似的 4 篇）+ `[KEYWORDS]` + 具体指令。

| 后端 | 模型 | 说明 |
|---|---|---|
| HuggingFace | **Flan-T5**（instruction tuning） | 开源，`text2text-generation` |
| OpenAI | `gpt-3.5-turbo` | RLHF 训练，prompt 体验好；用 `delay_in_seconds` 控频 |
| Cohere | Cohere API | 同流水线叠加 |
| LangChain | 任意 LLM + 外部数据 | 链式/接向量库 |

```python
from transformers import pipeline
from bertopic.representation import TextGeneration
generator = pipeline('text2text-generation', model="google/flan-t5-base")
topic_model.update_topics(abstracts, representation_model=TextGeneration(generator))
```

> [!note] 各后端输出示例（topic 2 摘要主题）
> Flan-T5/OpenAI/Cohere/LangChain 多把摘要主题标成 `mds`（多文档摘要缩写）；topic 6 性别偏差标 `gender bias`；topic 7 NER 标 `ner`——但模型并非完美。

#### 3.7 Topic Modeling Variations（变体）（p162）

BERTopic 支持 dynamic / (semi-)supervised / online / hierarchical / guided 等多种变体。

> [!abstract] 本章结论
> BERTopic = 嵌入(all-MiniLM,≥384维) → UMAP(n_neighbors=15,n_components=5) → HDBSCAN(min_cluster_size=15) 聚类 → c-TF-IDF(词频×log(1+A/f_x)) 命名；再用 KeyBERTInspired/MMR/Flan-T5/ChatGPT 精炼标签。ArXiv 实验得 321 主题，-1 簇 11648 离群。

---

### Chapter 4. Text Generation with GPT Models（GPT 文本生成）（p165）

> [!abstract] 本章主线
> 生成式模型（GPT 类）靠**提示工程**引导输出。本章覆盖：模型选型与加载 → 解码参数（temperature/top_p/top_k）控制随机性 → prompt 组件（指令/数据/角色/格式…）→ 进阶（in-context / chain prompting）→ **推理技术**（CoT / zero-shot CoT / self-consistency / ToT）→ **输出验证**（结构化/约束采样）。

#### 4.1 Choosing a Text Generation Model（模型选型）（p166）

| 类型 | 取舍 | 本书选择 |
|---|---|---|
| 专有模型 | 性能更强 | — |
| 开源模型 | 灵活、免费 | 重点采用 |

> [!tip] 起步建议
> 从小而新的基础模型起步（Llama 2 / Mistral 7B），快速迭代、省 VRAM；**先放大再缩小体验更差**。本书示例用 **Zephyr 7B-beta**（在 Mistral 7B 上微调）。

#### 4.2 Loading a Text Generation Model（加载模型）（p168）

```python
import torch
from transformers import pipeline
pipe = pipeline("text-generation", model="HuggingFaceH4/zephyr-7b-beta",
               torch_dtype=torch.bfloat16, device_map="auto")
# 用模型内部 chat template 构造 prompt
def format_prompt(query="", messages=False):
    if not messages:
        messages = [{"role":"system","content":"You are a helpful assistant."},
                    {"role":"user","content": query}]
    return pipe.tokenizer.apply_chat_template(messages, tokenize=False,
                                              add_generation_prompt=True)
```

> [!note] 关键
> LLM 需特定 chat template 区分 system/user/assistant 轮次（图 4-2）。生成参数：`max_new_tokens=256, do_sample=True, temperature=0.1, top_p=0.95`。示例输出鸡肉笑话："Why did the chicken cross the Mobilo? Because the Eggspressway was closed for pavement"。

#### 4.3 Controlling the Model Output（控制输出随机性）（p172）

每个 token 生成时模型给所有可能 token 打分（似然）。解码参数控制采样的随机度（图 4-3）。

##### 4.3.1 Temperature（温度）（p173）

| temperature | 行为 |
|---|---|
| 0 | 总是选最可能词 → **确定性**输出 |
| 高（如 0.8） | 低概率词更易出现 → 更多样/有创意 |
| 低（如 0.2） | 更确定/保守 |

##### 4.3.2 top_p / top_k（p174）

- **top_p（nucleus sampling）**：累计概率达阈值前的 token 子集才参与采样。top_p=0.1 只看少数、=1 看全部。
- **top_k**：只看概率最高的 k 个 token（如 top_k=100）。

> [!note] 创意↔可预测滑动条
> 高 temperature + 高 top_p → 创意；低 temperature + 低 top_p → 可预测（表 5-1）。

#### 4.4 Intro to Prompt Engineering（提示工程入门）（p176）

##### 4.4.1 The Basic Ingredients of a Prompt（p177）

最基本 prompt = 任意文本（模型续写）。有效 prompt 至少两组件：**instruction（指令）** + **data（数据）**；再加 **output indicator（输出指示）**如前缀 `Text:` / `Sentiment:` 防止模型写整句（图 4-9）。

##### 4.4.2 Instruction-based Prompting（指令式提示）（p181）

让模型完成特定任务（分类/摘要/翻译…）。任务不同需不同指令。

##### 4.4.3 提升质量的三技巧（p182）

| 技巧 | 做法 |
|---|---|
| **Specificity（具体）** | "写产品描述" → "用不到两句、正式语气写产品描述" |
| **Hallucination（防幻觉）** | 要求"不知道就答 I don't know" |
| **Order（位置）** | 指令放开头（首因）或结尾（近因）；长 prompt 中间信息常被遗忘 |

> [!warning] 没有完美 prompt
> 提示工程是迭代实验过程，不存在"终极模板"。

#### 4.5 Advanced Prompt Engineering（进阶）（p183）

##### 4.5.1 复杂 Prompt 组件（p184）

| 组件 | 作用 |
|---|---|
| Persona | 角色（"你是天体物理专家"） |
| Instruction | 任务本身，尽量具体 |
| Context | 背景/原因 |
| Format | 输出格式（自动化系统必备） |
| Audience | 受众与水平（ELI5 = 给五岁讲） |
| Tone | 语气 |
| Data | 任务相关数据 |

> [!note] 关键结论
> prompt 是模块化拼图，可自由增删组件并观察效果（图 4-13）。组件顺序也影响质量（首因/近因）。

##### 4.5.2 In-Context Learning: Providing Examples（上下文学习）（p189）

| 类型 | 示例数 |
|---|---|
| zero-shot | 0 |
| one-shot | 1 |
| few-shot | ≥2 |

> [!note] 示例（编造词）
> 给 'Gigamuru'（日本乐器）示例后，模型正确造句用 'screeg'："I screeged the dragon's tail with my sword"。注意区分 user/assistant 轮次。

##### 4.5.3 Chain Prompting（链式提示）（p192）

把大问题拆成多 prompt，上一步输出作下一步输入。例：产品特性 → 名称+口号 → 销售文案（图 4-15）。

> [!note] 好处
> 每步可设不同参数（名称用少 token、文案用多 token）；用途含响应验证、并行 prompt 合并、写故事（先摘要→角色→情节→对话）。

#### 4.6 Reasoning with Generative Models（推理）（p196）

##### 4.6.1 System 1 vs System 2 thinking（p196）

| 系统 | 特征 | 类比 |
|---|---|---|
| System 1 | 自动、直觉、瞬时 | 模型直接出 token，无自省 |
| System 2 | 自觉、慢、逻辑 | 自我反思/brainstorming |

给模型自反思能力即模拟 System 2，产出更周全。

##### 4.6.2 Chain-of-Thought（CoT，思维链）（p198）

在 few-shot 示例里展示**推理过程（thoughts）**，让模型先想再答——对数学等复杂任务极有效。

> [!note] 关键数字（苹果题）
> 题："cafeteria had 23 apples, used 20 to make salad, bought 6 more." 答案 = 23−20+6 = **9**。
> - 标准 prompt（无推理）：错误答 **"26"**。
> - CoT prompt（展示推理）：正确，逐步得出 **9**。

##### 4.6.3 Zero-shot Chain-of-Thought（p200）

无示例时加短语 **"Let's think step-by-step"** 即触发推理（图 4-17）。变体："Take a deep breath and think step-by-step"。

> [!note] 输出
> 零样本 CoT 给出 6 步推理，正确得 9；印证"算题要展示过程"。

##### 4.6.4 Self-Consistency（自一致性）（p203）

同一 prompt 多次采样（不同 temperature/top_p 增多样性），**多数投票**取最终答案（图 4-18）。可叠加 CoT。代价：慢 n 倍（n=样本数）。

##### 4.6.5 Tree-of-Thought（ToT，思维树）（p206）

每步探索多个解法 → 投票选最佳 → 进入下一步，剪枝最差（图 4-19）。慢但适合多路径创作。**简化版**：让模型模拟"三位专家对话达成共识"：

```
"Imagine three different experts are answering... until they reach a consensus."
```

> [!note] 输出
> 三位"专家"交叉纠错，最终正确得出 9（其中 Expert 1 自认算错并纠正）。

#### 4.7 Output Verification（输出验证）（p209）

##### 4.7.1 为何验证（p210）

| 原因 | 说明 |
|---|---|
| Structured output | 需 JSON 等结构 |
| Valid output | 二选一不能冒出第三选项 |
| Ethics | 无护栏模型可能产出 PII/偏见/脏话 |
| Accuracy | 需事实准确、无幻觉 |

##### 4.7.2 三种控制输出方式（p211）

1. **Examples**：few-shot 示范期望结构（如 RPG 角色 JSON）。
2. **Grammar**：约束 token 采样（Guidance / Guardrails / LMQL）。
3. [[微调|Fine-tuning]]：第 12 章详述。

##### 4.7.3 Providing Examples（p211）

zero-shot 出的 JSON 含多余字段（strength/age）；给一个 one-shot 模板后模型严格遵循 `description/name/armor/weapon` 结构。

> [!warning] 模型仍可能不守格式
> 是否遵循指令因模型而异，示例非绝对保证。

##### 4.7.4 Grammar: Constrained Sampling（约束采样）（p214）

在 token 采样阶段就用文法限制（图 4-22，情感分类只能输出 positive/neutral/negative）。用 `llama-cpp-python` 加载量化模型 + JSON 文法：

```python
import httpx
from llama_cpp.llama import Llama, LlamaGrammar
grammar = LlamaGrammar.from_string(httpx.get("<json.gbnf>").text)
llm = Llama("zephyr-7b-beta.Q4_K_M.gguf")     # 量化模型（见第13章）
response = llm("Create a warrior for an RPG in JSON format.", max_tokens=-1, grammar=grammar)
```

> [!note] 关键结论
> 量化（quantization）模型 + 文法约束 → 产出合规 JSON（如 `{"name":"Swordmaster","level":10,...}`）。`max_tokens=-1` 表示生成到 JSON 完成或触上下文上限。

> [!abstract] 本章结论
> 解码：temperature 控确定性、top_p/top_k 控候选集。Prompt 七组件可拼装；CoT 把苹果题从错答 26 纠正为 9，zero-shot CoT 用"step-by-step"，self-consistency 投票，ToT 探索多路径。输出验证用 few-shot 示例 + 文法约束采样（Guidance/Guardrails/LMQL/llama-cpp）。

---

### Chapter 5. Multimodal Large Language Models（多模态大语言模型）（p221）

> [!abstract] 本章主线
> 让 LLM 理解图像两条路径：① **表示层**——**ViT** 把图切成 patch 当 token，**CLIP** 用对比学习把图文嵌入同一向量空间；② **生成层**——**BLIP-2** 用 **Q-Former** 桥接冻结的视觉编码器与 LLM，把图像变成"软视觉提示"喂给语言模型做看图问答。

#### 5.1 Transformers for Vision（视觉 Transformer）（p222）

##### 5.1.1 ViT 图像分块（p224）

**ViT** 把图像当作"视觉词"：将图切成若干 patch（原论文 **16×16**，论文名"An image is worth 16x16 words"；示例用 3×3），每个 patch 展平后**线性投影**成 embedding，当作文本 token 送进 encoder（图 5-3/5-4）。

> [!note] 关键区别
> patch 不像词有固定词表 ID，而是**线性嵌入**成数值向量；进入 encoder 后与文本 token 处理完全一致——这正是 ViT 常用于给语言模型加视觉能力的原因。

#### 5.2 Multimodal Embedding Models（多模态嵌入模型）（p228）

单模态嵌入只处理文本；多模态嵌入（如图文）把不同模态映射到**同一向量空间**，可直接跨模态比较（图 5-5/5-6）：用文本搜图、用图搜文。

##### 5.2.1 CLIP: Connecting Text and Images（p230）

**CLIP**（Contrastive Language-Image Pre-Training）是最知名的多模态嵌入模型，图文嵌入同空间。用途：

| 任务 | 说明 |
|---|---|
| Zero-shot 分类 | 图像嵌入 vs 各类描述嵌入，取最相似 |
| 聚类 | 图与关键词一起聚类 |
| 检索 | 跨十亿级图文快速找相关项 |
| 生成 | 驱动 Stable Diffusion 等图像生成 |

**训练（对比学习，p232）**：图像编码器 + 文本编码器各出嵌入，用余弦相似度比较；训练目标——匹配图文对相似度**最大化**、不匹配对**最小化**（图 5-8/5-9/5-10）。

$$\text{sim}(I,T)=\frac{I\cdot T}{\|I\|\|T\|}$$

> [!note] 关键结论
> 对比学习既要学"相似"也要学"不相似"——需引入不相关的负样本（第 13 章自建嵌入模型详解）。理想下"猫的照片"嵌入 ≈ "a picture of a cat"嵌入。

**OpenCLIP 示例（p235）**：

```python
from transformers import CLIPTokenizerFast, CLIPProcessor, CLIPModel
model_id = "openai/clip-vit-base-patch32"
tokenizer = CLIPTokenizerFast.from_pretrained(model_id)
processor = CLIPProcessor.from_pretrained(model_id)
model = CLIPModel.from_pretrained(model_id)
# 文本 → input_ids（含 <|startoftext|>/<|endoftext|>，[CLS] 用于图像嵌入）
inputs = tokenizer("a puppy playing in the snow", return_tensors="pt")
text_embedding  = model.get_text_features(**inputs)   # torch.Size([1, 512])
# 图像预处理到模型期望尺寸
processed_image = processor(text=None, images=image)
image_embedding = model.get_image_features(processed_image)   # torch.Size([1, 512])
# 点积 + softmax → 该 caption 属于此图的概率
text_probs = 100.0 * image_embedding @ text_embedding.T   # tensor([[1.]]) 完全确定
```

> [!note] 关键数字
> | 量 | 值 |
> |---|---|
> | 文本嵌入维度 | **512** |
> | 图像预处理尺寸 | 512×512 → **224×224** |
> | 单图归一化相似度 | **0.33** |
> | 3 图 3 描述相似度矩阵 | 0.33 相对最高（其余更低）|
> 图文嵌入**形状相同**（均 [1,512]）才能比较。SBERT 版更简：`SentenceTransformer('clip-ViT-B-32')` + `util.cos_sim`。

#### 5.3 Making Text Generation Models Multimodal（让生成模型多模态）（p245）

##### 5.3.1 BLIP-2: Bridging the Modality Gap（p247）

从零训练多模态 LLM 需海量算力/数据。**BLIP-2** 用 **Q-Former（Querying Transformer）** 作桥，连接**冻结的**图像编码器（ViT）与**冻结的** LLM，仅训练这座桥（图 5-15）。

> [!note] Q-Former 两阶段训练（p248）
> 含两个共享注意力的模块（图像 transformer 交互视觉编码器、文本 transformer 交互 LLM）：
> - **阶段 1 表示学习**：用图文对训 Q-Former，三目标联合优化——图文对比 / 图文匹配 / 图像接地文本生成。
> - **阶段 2 软提示**：阶段 1 学到的可学习嵌入（含视觉信息）经一个**全连接投影层**对齐 LLM 维度，作为**软视觉提示（soft visual prompt）**喂给 LLM（图 5-16/5-17/5-18）。

#### 5.4 Preprocessing Multimodal Inputs（预处理多模态输入）（p252）

##### 5.4.1 加载 BLIP-2（p252）

```python
from transformers import AutoProcessor, Blip2ForConditionalGeneration
processor = AutoProcessor.from_pretrained("Salesforce/blip2-...")
model = Blip2ForConditionalGeneration.from_pretrained("Salesforce/blip2-...").to("cuda")
# model.vision_model / model.language_model 可查用了哪个 ViT 与 LLM
```

> [!note] processor 类比 tokenizer，把图像+文本转成模型期望表示。

##### 5.4.2 Preprocessing Images（p253）

```python
np.array(image).shape            # (520, 492, 3)  3=RGB
inputs = processor(image, return_tensors="pt")
inputs["pixel_values"].shape     # torch.Size([1, 3, 224, 224])
```

> [!warning] 失真风险
> 所有图都被处理成 **224×224 正方形**；输入极宽/极高的图会被拉伸变形。

##### 5.4.3 Preprocessing Text（p256）

BLIP-2 用 **GPT2Tokenizer**。符号 `Ġ` 实为空格（码点 +256 便于打印），词首以下划线标识：

```python
tokens = processor.tokenizer.convert_ids_to_tokens(token_ids)
# ['</s>', 'Her', '_vocal', 'ization', '_was', '_remarkably', ...]
```

#### 5.5 Use Case 1: Image Captioning（图像描述）（p258）

图→pixel values→BLIP-2 生成软视觉提示→LLM 出描述。

```python
inputs = processor(image, return_tensors="pt").to("cuda")
generated_ids = model.generate(**inputs, max_new_tokens=20)
generated_text = processor.batch_decode(generated_ids, skip_special_tokens=True)
```

> [!note] 关键输出
> | 输入图 | 生成描述 |
> |---|---|
> | AI 生成的橙色超跑 | **"an orange supercar driving on the road at sunset"** |
> | Rorschach 墨迹图 | **"a black and white ink drawing of a bat"** |
> [!warning] 领域局限
> 特定卡通角色/虚构物可能失败（模型主要在公开数据上训练）。

#### 5.6 Use Case 2: Multimodal Chat-based Prompting（视觉问答 VQA）（p262）

同时给图像 + 问题（VQA），可多轮对话。

```python
prompt = "Question: Write down what you see in this image. Answer:"
inputs = processor(image, text=prompt, return_tensors="pt").to("cuda")
generated_ids = model.generate(**inputs, max_new_tokens=20)
```

> [!note] 关键输出（超跑图）
> | 问题 | 回答 |
> |---|---|
> | 描述图像 | "A sports car driving on the road at sunset" |
> | 追问价格 | **"$1,000,000"** |
> 用 `ipywidgets` + `memory` 列表维护对话历史，即可构建"能看图推理的聊天机器人"。

> [!abstract] 本章结论
> ViT 把图切 16×16 patch 当 token；CLIP 对比学习让图文嵌入同空间（512 维，相似度 0.33 起）；BLIP-2 用 Q-Former（唯一可训练组件）桥接冻结 ViT 与 LLM，把视觉变软提示。BLIP-2 图像统一预处理为 224×224，超跑图生成"orange supercar...at sunset"，追问价 "$1,000,000"。

---

### Chapter 6. Tokens & Token Embeddings（Token 与 Token 嵌入）（p269）

> [!abstract] 本章主线
> 文本嵌入（一句/段一个向量）vs **token 嵌入**（每个 token 一个向量）。本章讲：① 分词器如何把文本变 `input_ids`（BPE/WordPiece/SentencePiece 横向对比）；② 语言模型为每个词表 token 持有一个嵌入，并产生**上下文相关**嵌入；③ 前 LLM 时代的 **Word2Vec**（Skipgram + 负采样）及其在推荐系统的应用。

#### 6.1 LLM Tokenization（分词）（p270）

##### 6.1.1 分词流程（p271）

模型接收的不是文本，而是 `input_ids` 整数序列。

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("openchat/openchat")   # 13B
model = AutoModelForCausalLM.from_pretrained("openchat/openchat")
input_ids = tokenizer("Write an email apologizing to Sarah...", return_tensors="pt")
generation_output = model.generate(input_ids=input_ids, max_new_tokens=256)
print(tokenizer.decode(generation_output[0]))
```

> [!note] 关键输出（openchat 解码）
> `input_ids = [1, 14350, 385, 4876, 27746, 5281, 304, ...]`
> 解码：`<|s|> Write an email apolog izing to Sarah for the trag ic garden ing m ish ap. Expl ain how it happened.`
> - 首 token `<s>`（ID#1）表示文本开始
> - 完整词（Write/an/email）与词片段（apolog/izing/trag/ic）并存
> - 标点独立成 token；空格用片段前的隐藏字符表示前后连接

##### 6.1.2 词 vs 子词 vs 字符 vs 字节（p278）

| 方案 | 代表 | 优缺点 |
|---|---|---|
| **Word** | Word2Vec（早期） | 难处理新词；词表膨胀（apology/apologize/apologetic） |
| **Subword** | BPE/WordPiece/SentencePiece | 表达力强（`apolog`+`-y/-ize/-etic`）；可拼新词；子词约 3 字符/token，上下文 1024 时比字符方案多装约 3 倍文本 |
| **Character** | — | 能 fallback 新词，但建模难（"play"要拼 p-l-a-y） |
| **Byte** | CANINE / ByT5 | 无分词（tokenization-free）；GPT2/RoBERTa 把字节作兜底 token，但非全字节方案 |

> [!note] 三要素决定分词行为
> ① 分词方法；② 参数与特殊 token（词表大小、大小写）；③ 训练数据集（同方法同参数，英文集与代码集训练出的分词器也不同）。

#### 6.2 Comparing Trained LLM Tokenizers（真实分词器横评）（p281）

测试文本含：英文+大写、中文、emoji、Python 代码缩进、数字 `12.0*50=600`。

| 分词器 | 方法 | 词表大小 | 特殊 token | 关键行为 |
|---|---|---|---|---|
| bert-base-uncased | WordPiece | 30,522 | [UNK][SEP][PAD][CLS][MASK] | 全小写、丢换行；中文/emoji→[UNK]；"capitalization"→`capital ##ization` |
| bert-base-cased | WordPiece | 28,996 | 同上 | 保留大写；"CAPITALIZATION"→8 token `CA ##PI ##TA ##L ##I ##Z ##AT ##ION` |
| gpt2 | BPE | 50,257 | `<|endoftext|>` | 保留换行/大写；"CAPITALIZATION"→4 token；🎵→ids 8582,236,113；tab=token197，4空格=3 token |
| google/flan-t5-xxl | SentencePiece | 32,100 | `<unk><pad>` | **无换行/空白 token**（不利于代码）；中文/emoji→`<unk>` |
| GPT-4 | BPE | ~100,000 | `<|endoftext|>` + FIM(`<|fim_prefix|><|fim_middle|><|fim_suffix|>`) | 4 空格=单 token（最多 83 空白）；`elif` 有专属 token；"CAPITALIZATION"=2 token |
| bigcode/starcoder | — | ~50,000 | FIM + `<filename><reponame><gh_stars><issue_start><jupyter_start>` | 代码向；**每位数字独立 token**（600→6 0 0）；GPT-2 中 870=1 token、871=2 token(8,71) |
| facebook/galactica-1.3b | — | 50,000 | `<s><pad></s><unk>` + `[START_REF][END_REF]` + `<work>`(CoT) | 科学向；空白/制表符均单 token（唯一对 `\t\t` 单 token） |
| meta-llama/Llama-2-70b | SentencePiece | — | `<s>` | "C AP IT AL IZ A..." |

> [!warning] 空白字符的意义
> 用单 token 表示连续空白（尤其 4 空格缩进）的模型更适配 Python 代码数据集，否则模型需自行追踪缩进层级，建模更难。

#### 6.3 Tokenizer Properties（分词器属性）（p296）

##### 6.3.1 Tokenization methods（p296）

BPE（GPT）/ WordPiece（BERT）/ SentencePiece（LLaMA）等，各定义"如何选最优 token 集"的算法。

##### 6.3.2 Tokenizer Parameters（p297）

- **Vocabulary size**：30K/50K 常见，渐多 100K
- **Special tokens**：`<s>`（文本起）、`</s>`（文本止）、`<pad>`、`<unk>`、`[CLS]`、`[MASK]`；领域专用如 Galactica 的 `<work>`/`[START_REF]`
- **Capitalization**：cased 还是 uncased（如 Bert-base-cased vs uncased）

##### 6.3.3 The Tokenizer Training Dataset（p298）

同方法同参数，训练集不同则行为不同。代码分词器会把缩进做成整体 token，文本分词器会把 `def add_numbers...` 的缩进逐字符切——后者对代码模型次优。

#### 6.4 A Language Model Holds Embeddings for the Vocabulary（模型持有词表嵌入）（p300）

预训练 LM 与分词器绑定（不能换分词器）。模型为词表每个 token 持有一个嵌入向量（图 6-6），初始随机，训练中赋有意义（图 6-8：token ID→静态嵌入是 LLM 内部第一步）。

#### 6.5 Creating Contextualized Word Embeddings（上下文相关嵌入）（p301）

> [!note] 静态 vs 上下文
> 静态嵌入（Word2Vec）每词固定向量；LLM 产出**上下文相关**嵌入——同一词随语境不同向量不同（图 6-7）。这是 NER、抽取式摘要、乃至 DALL-E/Midjourney/Stable Diffusion 的底层表示。

##### 6.5.1 Code Example: BERT/DeBERTa（p302）

```python
from transformers import AutoModel, AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("microsoft/deberta-v3-base")
model = AutoModel.from_pretrained("microsoft/deberta-v3-base")
tokens = tokenizer('Hello world', return_tensors="pt")
output = model(**tokens)[0]
```

> [!note] 关键数字
> `output.shape = torch.Size([1, 4, 384])` → 4 个 token（`[CLS] Hello world [SEP]`），每个 **384 维**。DeBERTa v3 是当时 token 嵌入任务最强且高效的小模型之一。

#### 6.6 Word Embeddings（前 LLM 词嵌入）（p306）

##### 6.6.1 Using Pre-trained Word Embeddings（p307）

```python
import gensim.downloader as api
model = api.load("glove-wiki-gigaword-50")   # 66MB, 50维
model.most_similar([model['king']], topn=11)
```

> [!note] 关键数字（king 的近邻）
> | 词 | 相似度 |
> |---|---|
> | prince | 0.824 |
> | queen | 0.784 |
> | ii | 0.775 |
> | emperor | 0.774 |
> | son | 0.767 |
> | uncle | 0.763 |
> | kingdom | 0.754 |
> | throne | 0.754 |
> | brother | 0.749 |
> | ruler | 0.743 |

##### 6.6.2 The Word2vec Algorithm（p313）

两个核心思想（图 6-9~6-14）：
1. **Skipgram**：滑动窗口（window size=2，中心词两侧各 2 邻居）生成"两词是否相邻"的训练对。
2. **Negative Sampling**：若只有正例（=1）模型会永远输出 1；需加入**负例**（随机采词，标 0）。源于 Noise Contrastive Estimation。

> [!note] 训练机制
> 输入两个嵌入向量，NN 预测是否相邻（1/0）；按预测对错更新嵌入（嵌入矩阵 `vocab_size × embedding_dim`）。这正是第 13 章对比训练的雏形，也是图文跨模态（图+caption 是否匹配）的同一思想。

#### 6.7 Embeddings for Recommendation Systems（嵌入用于推荐）（p315）

##### 6.7.1 Recommending songs（p316）

把**歌曲当 token、播放列表当句子**，用 Word2Vec 训练歌嵌入做相似推荐。

```python
# 播放列表数据集（每行为歌曲 id 列表），去掉单曲列表
playlists = [s.rstrip().split() for s in lines if len(s.split())>1]
model = Word2Vec(playlists, vector_size=32, window=...)   # 训练约 1-2 分钟
model.wv.most_similar(positive=str(song_id))
```

> [!note] 关键数字（推荐结果）
> | 输入歌 | 近邻推荐 |
> |---|---|
> | Billie Jean (Michael Jackson #3822) | Kiss(Prince)、Wanna Be Startin'、The Way You Make Me Feel、Holiday(Madonna)、Don't Stop |
> | California Love (2Pac #842) | Nas、Puff Daddy、The Game、Notorious B.I.G.、Snoop Dogg |
> | Fade To Black (Metallica #2172) | Little Guitars/Unchained(Van Halen)、The Last In Line(Dio)、Mr. Brownstone(Guns N' Roses)、Breaking The Law(Judas Priest) |
> 相似度高达 0.997（同流派重金属/硬摇滚聚在一起）。

> [!abstract] 本章结论
> 分词器三要素：方法(BPE/WordPiece/SentencePiece)+参数(词表/特殊token/大小写)+训练集。GPT-4 词表~100K、空白单 token 适配代码；LM 为每个词表 token 持嵌入并产出上下文相关嵌入（DeBERTa "Hello world"→[1,4,384]）。Word2Vec=Skipgram+负采样，king 近邻 prince(0.824)/queen(0.784)，可迁移到歌曲推荐（相似度 0.997）。

---

### Chapter 7. Creating Text Embedding Models（构建文本嵌入模型）（p324）

> [!abstract] 本章主线
> 嵌入模型是 NLP 应用基石（分类/检索/给生成模型加记忆）。本章聚焦**对比学习（contrastive learning）**这一核心训练范式：
> 1. **SBERT** 用孪生/bi-encoder + mean pooling 解决 BERT cross-encoder 计算爆炸；
> 2. 用 **NLI（MNLI）** 数据造正负对，配 **Softmax/Cosine/Multiple Negatives Ranking** 损失从零训练；
> 3. [[微调]]（监督/Augmented SBERT）与**无监督**（TSDAE/GPL）两条路线。STSB 分数从基线 0.61 一路升到 GPL 0.82。

#### 7.1 Embedding Models（嵌入模型）（p325）

嵌入模型把文本→数值向量，"准确"=捕捉语义：相似文档向量靠近、不同文档远离（图 7-2）。可引导模型关注**情感相似**而非语义相似（图 7-3：负面评论红簇聚、与正面绿簇分离）。

#### 7.2 What is Contrastive Learning?（对比学习）（p328）

> [!note] 核心思想
> 同时喂**相似对**与**不相似对**，让相似文档向量靠近、不相似远离。类比"对比解释"：理解"为什么 P 而非 Q"。最早知名的 NLP 对比学习即 **Word2Vec**（相邻词为正对、随机词为负对）。

#### 7.3 SBERT（p332）

##### 7.3.1 Cross-encoder vs Bi-encoder（p332）

| 架构 | 机制 | 产出 | 代价 |
|---|---|---|---|
| **Cross-encoder** | 两句用 `[SEP]` 拼接同时入模型，加分类头 | 相似度分数（不产嵌入） | 10000 句需 $n(n-1)/2 = \mathbf{49,995,000}$ 次推理，爆炸 |
| **Bi-encoder (SBERT)** | 去掉分类头，**mean pooling** 出各自嵌入 | 可比较的句嵌入 | 快、可检索 |

> [!warning] 历史坑
> 早期用 BERT 的 `[CLS]`/平均层输出做句嵌入，效果**不如直接平均 GloVe 词向量**——SBERT 才真正解决。

##### 7.3.2 Siamese / bi-encoder 架构（p335）

孪生网络：两个**权重绑定**的 BERT，分别出句嵌入（图 7-7）。损失函数拼接嵌入与其差，过 softmax 分类器优化。cross-encoder 精度通常更高但不产嵌入；bi-encoder 靠对比学习（优化句对相似度）学到表示。

#### 7.4 Creating an Embedding Model（从零创建）（p337）

##### 7.4.1 Generating contrastive examples（NLI / MNLI）（p338）

用 **NLI** 数据集造对：entailment（蕴含）=正例，contradiction（矛盾）=负例（图 7-8）。数据取自 GLUE 的 **MNLI**（标签 0=entailment, 1=neutral, 2=contradiction）。

```python
from datasets import load_dataset
dataset = load_dataset("glue", "mnli", split="train")   # 0=entail,1=neutral,2=contradict
dataset[2]   # premise:"One of our number will carry out your..." hypothesis:"A member of my team will execute..." label=0
```

##### 7.4.2 Train model（SoftmaxLoss）（p340）

```python
word_embedding_model = models.Transformer('bert-base-uncased')
pooling_model = models.Pooling(word_embedding_model)   # 默认 mean pooling
model = SentenceTransformer(modules=[word_embedding_model, pooling_model])
train_loss = losses.SoftmaxLoss(model=model, ...)      # 早期 SBERT 用的损失
model.fit(train_objectives=[(train_dataloader, train_loss)])   # 1 epoch ≈ 1 小时 (V100)
```

> [!note] 关键
> sentence-transformers 默认**全部层可训练**（解冻通常优于冻结）；`train_objectives` 接受多元组 → 多任务学习（可喂整个 GLUE）。

##### 7.4.3 Evaluate（STSB / MTEB）（p344）

```python
sts = datasets.load_dataset('glue', 'stsb', split='train').map(lambda x: {'label': x['label']/5})  # 1-5 → 0-1
evaluator = EmbeddingSimilarityEvaluator.from_input_examples(samples)
print("Baseline: ", evaluator(SentenceTransformer('bert-base-uncased')))  # 0.6146
print("Trained: ", evaluator(model))                                       # 0.7377
```

> [!note] 关键数字
> | 模型 | STSB 分数 |
> |---|---|
> | 未训练基线 bert-base-uncased | **0.6146** |
> | 对比学习训练后 | **0.7377** |
> **MTEB**（Massive Text Embedding Benchmark）：8 类任务、58 数据集、112 语言。例 Banking77Classification：accuracy **0.7825**、f1 0.7821。

#### 7.5 Loss Functions（损失函数）（p347）

SoftmaxLoss 仅作演示，**不推荐**；常用且高效的两个：

##### 7.5.1 Cosine Similarity Loss（p348）

直接用连续相似度标签（0-1），最小化相似句对的余弦距离、最大化不相似句对距离（图 7-9）。配 STSB 数据集。

```python
train_loss = losses.CosineSimilarityLoss(model=cosine_model)
cosine_model.fit(train_objectives=[(train_dataloader, train_loss)])
```

> [!note] 关键数字
> Cosine Similarity Loss → **0.848**，比 SoftmaxLoss 大幅提升（但训练/评估同任务，与 Softmax 例不完全公平对比）。

##### 7.5.2 Multiple Negatives Ranking Loss（MNR，p352）

MNR（=InfoNCE/NTXentLoss）**只用正对**；负例由**批内负样本（in-batch negatives）**——把一个正对与另一个正对混搭而成（图 7-10），再用交叉熵优化。

```python
dataset = load_dataset("glue","mnli",split="train").filter(lambda x: x['label']==0)  # 仅留正对(entail)
train_loss = losses.MultipleNegativesRankingLoss(model=mnr_model)
mnr_model.fit(train_objectives=[(train_dataloader, train_loss)])
```

> [!note] 关键数字
> | 损失 | STSB 分数 |
> |---|---|
> | SoftmaxLoss | 0.74 |
> | **MNR Loss** | **0.8183** |
> [!tip] batch 越大越好（难样本更多）；可用点积替代余弦（长文本更优，但聚类任务略差）。
> [!warning] 难负样本（hard negatives）
> 批内负样本太"easy"（完全无关）→ 任务太易。应造**相似但错**的硬负样本，如问"阿姆斯特丹多少人"时，负例"乌得勒支有超百万人，比阿姆斯特丹多"——与问题极像却答非所问（图 7-11）。模型需学更细腻表示，性能显著提升。InputExample 改为传 3 段（两段相关 + 一段硬负）。

#### 7.6 Fine-tuning an Embedding Model（微调）（p357）

##### 7.6.1 Supervised（监督微调）（p358）

直接把 `bert-base-uncased` 换成预训练 SBERT（如 **`all-mpnet-base-v2`**），配 MNR 损失即可。

```python
model = SentenceTransformer('all-mpnet-base-v2')
train_loss = losses.MultipleNegativesRankingLoss(model=model)
model.fit(train_objectives=[(train_dataloader, train_loss)])
```

> [!tip] 领域适配
> 可先对预训练 BERT 做 **Masked Language Modeling** 适配你的领域，再作嵌入模型底座。

##### 7.6.2 Augmented SBERT（增强 SBERT，p360）

数据少时：用慢但准的 **cross-encoder** 给无标注数据打银标（silver），再训练快而轻的 bi-encoder（图 7-12）。
1. 小标注金集（gold）微调 cross-encoder
2. 随机采样造新句对
3. cross-encoder 打标 → silver 集
4. 用 gold + silver 训练 bi-encoder

```python
cross_encoder = CrossEncoder('bert-base-uncased'); cross_encoder.fit(train_dataloader=gold_dataloader)  # step1
# step2: 每句随机采 10 句造候选  step3: silver['label'] = cross_encoder.predict(pairs)
data = pd.concat([gold, silver]); model.fit(...)   # step4, CosineSimilarityLoss
```

> [!note] 关键数字
> | 数据 | STSB 分数 |
> |---|---|
> | 仅 gold | **0.804** |
> | + silver | **0.830** |
> gold=真值标注；silver=cross-encoder 预测标注（非必真值）。

##### 7.6.3 Unsupervised Learning（无监督，p365）

无标签时方法：SimCSE、Contrastive Tension (CT)、TSDAE、GPL。

###### TSDAE（p366）

无标签优雅方案：随机删部分词（加噪）→ encoder+pooling 出句嵌入 → decoder 重建原句（类 MLM 但重建整句）。用 **CLS pooling**（非 mean，免丢位置信息）。

```python
train_dataset = DenoisingAutoEncoderDataset(list(train_data["sentence1"] + train_data["sentence2"]))
train_loss = losses.DenoisingAutoEncoderLoss(model=model)
model.fit(train_objectives=[(train_dataloader, train_loss)]); evaluator(model)
```

> [!note] 关键数字
> 仅用**无标签** STSB 数据，TSDAE 训练后得 **0.74**——相当可观。

###### Domain Adaptation（p372）

 adaptive pre-training：先 TSDAE/MLM 无监督调域，再监督微调；adaptive fine-tuning：直接拿预训练嵌入模型用无标签领域数据微调。计算贵（需百万级标注对）。

###### Generative Pseudo-Labeling (GPL)（p374）

在预训练嵌入模型上跑、无需标签，三步产三元组（图 7-16/7-17/7-18）：
1. **生成查询**：T5 为每篇无标签文本生成问题（正例）。如 "Coco is a movie produced by Pixar" → "Who produced the movie Coco?"
2. **挖掘负例**：预训练嵌入模型检索相关但非答案的文本。如负例 "The Lion King was produced by Disney"
3. **打分过滤**：cross-encoder 给 query/passage 对打分，滤掉假负例

```python
gpl.train(path_to_generated_data=".", batch_size_gpl=8, gpl_steps=10000,
          base_ckpt="distilbert-base-uncased",
          generator="BeIR/query-gen-msmarco-t5-base-v1",
          retrievers=["msmarco-distilbert-base-v3", ...],
          cross_encoder="cross-encoder/ms-marco-MiniLM...")
```

> [!note] 关键数字
> GPL 作者约在 **V100 上训练 1 天**；小数据集试水即可。最终 `evaluator(model)` = **0.8246**——**完全无标注数据**拿下 0.82！

> [!abstract] 本章结论
> 对比学习是对嵌入模型训练的核心。SBERT 用孪生 bi-encoder+mean pooling 解决 cross-encoder 推理爆炸（万句需 5 千万次）。MNLI 造正负对，SoftmaxLoss(0.74)→Cosine(0.848)→MNR(0.82)；Augmented SBERT(gold 0.804→+silver 0.830)；无监督 TSDAE 0.74、GPL 0.82（零标签）。MTEB 统一评测 8 任务/58 数据集/112 语言。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 文本分类四种方案在 Rotten Tomatoes 上的 F1 递进是多少？（冻结 BERT 0.85 → SBERT+LR 0.85 → 零样本 0.81 → GPT zero-shot 0.91 → few-shot 0.92）
> 2. 零样本分类如何只靠"改写标签描述"提升效果？（"A negative review"→"A very negative movie review"，F1 0.81→0.83）
> 3. 余弦相似度公式是什么？为什么值落在 [-1,1]？
> 4. 语义检索三大类是什么？各自在流水线中处于第几阶段？
> 5. dense retrieval 中 Cohere 嵌入维度是多少？Annoy 索引 `build(n)` 的 n 是什么含义？
> 6. reranker（cross-encoder / monoBERT）输出什么、范围多少？与 bi-encoder 检索的本质区别？
> 7. MAP 如何奖励"高位命中"？Average Precision 在哪些位置上取平均？
> 8. BERTopic 流水线三步 + 表示一步各用什么（UMAP / HDBSCAN / c-TF-IDF）？
> 9. c-TF-IDF 公式 $\text{c-TF-IDF}(x,c)=\text{tf}_{x,c}\log(1+A/f_x)$ 中每个符号含义？为何不用 LLM？
> 10. HDBSCAN 的 -1 簇代表什么？BERTopic 为何默认单簇单文档？
> 11. 解码参数 temperature / top_p / top_k 各控制什么？temperature=0 意味着什么？
> 12. Chain-of-Thought 把苹果题（23−20+6）从错答 26 纠正为几？zero-shot CoT 的关键短语？
> 13. self-consistency 与 tree-of-thought 的机制与代价分别是什么？
> 14. 输出验证三种方式（Examples / Grammar / Fine-tuning）中，约束采样用哪些库？
> 15. ViT 把图像切成多大 patch？CLIP 训练用的是什么学习范式？图文嵌入维度多少？
> 16. BLIP-2 的 Q-Former 作用是什么？整条流水线中唯一可训练的组件是哪个？
> 17. 常见分词方法 BPE / WordPiece / SentencePiece 分别被哪些模型使用？GPT-4 词表约多大？
> 18. 上下文相关嵌入（contextualized）与静态嵌入（Word2Vec）的根本区别？DeBERTa "Hello world" 输出形状？
> 19. Word2Vec 两个核心思想（Skipgram + Negative Sampling）？king 的近邻前三是谁？
> 20. 对比学习中 cross-encoder 与 bi-encoder 推理量差多少（万句场景）？
> 21. 从零训练嵌入模型，SoftmaxLoss / Cosine / MNR 在 STSB 上分数各多少？
> 22. 什么是 hard negative？为何比 easy negative 更能提升嵌入质量？
> 23. Augmented SBERT 的 gold 与 silver 数据集分别怎么来？加 silver 后分数变化？
> 24. TSDAE 与 GPL 都是无监督，最终 STSB 分数各多少？GPL 三步分别用什么模型？
> 25. MTEB 评测覆盖多少任务/数据集/语言？

## 相关笔记

- [[BERT]]
- **GPT**
- **SBERT**
- **CLIP**
- **BLIP-2**
- **BERTopic**
- **Word2Vec**
- [[微调|fine-tuning]]
- **prompt engineering**
- **in-context learning**
- [[RAG]]
- [[幻觉]]
- [[注意力机制]]
- **UMAP**
- **HDBSCAN**
- [[对比学习]]
- **余弦相似度**
- **分词器**
- [[Transformer]]
- [[嵌入]]
