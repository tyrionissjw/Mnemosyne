---
title: LangChain
source: "LangChain.pdf"
author: 黄佳（咖哥）
tags:
  - AI
  - LangChain
  - 大模型应用开发
  - RAG
  - Agent
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 未标注（源文件未提供页码）
status: 精读完成
rating: 核心必复习
source_chars: 69817
---

# LangChain

> [!abstract] 全书主线
> 这是一本**以"易速鲜花"花店业务为贯穿场景的 LangChain 实战教程**：从 `pip install langchain` 起步，先用一个完整的本地知识库问答系统（Doc-QA）建立整体直觉，再逐层拆开 LangChain 的六大构件——**Model I/O（提示模板 / 语言模型 / 输出解析）、提示工程（FewShot / CoT / ToT）、链（Chain / Router）、记忆（Memory）、代理（Agent / Tools）、索引检索（RAG）**，最后用 CAMEL、BabyAGI 两个自主 Agent 案例收尾。
>
> 复习时的核心抓手：**任何 LangChain 程序都能还原成同一条流水线**——`Format（提示模板）→ Predict（调用模型）→ Parse（输出解析）`；再复杂的 Chain / Agent，都是这条流水线在**多轮、带分支、带记忆**条件下的组合。

> [!tip] 复习建议
> 1. 先背熟 **Model I/O** 三段式与 **Chain** 的四种调用方式（`直接调用 / run / predict / apply / generate`），它们是所有代码骨架的公因式。
> 2. 再把四种 **Memory** 按"存多少历史 / 花多少 Token"排成一张表，这是面试与选型题的高频考点。
> 3. 最后把 [[RAG]] 五步（Loading → Splitting → Storage → Retrieval → Output）与 [[Agent]] 的 ReAct 循环对照记忆：一个是**检索决定上下文**，一个是**工具决定动作**。

## 正文

## 第一篇：框架认知与端到端热身

### 第 1 章 LangChain 系统安装和快速入门

> [!note] 本章考点
> LangChain 的两大特性（数据感知 + 代理性）、六大组件、安装方式、OpenAI 的 Chat Model 与 Text Model 差异、以及"用 LangChain 再包一层"的调用写法。

#### 1.1 何谓 LangChain？释放大语言模型潜能的利器

**LangChain 的定位**：专为开发基于语言模型的应用而设计的框架。它不仅可以 API 调用 ChatGPT / GPT-4 / Llama 2，还能实现两个更高级的能力：

| 特性 | 含义 | 落地价值 |
| --- | --- | --- |
| **数据感知** | 把语言模型与其他数据源连接 | 让模型理解并利用更丰富、更多样的数据 |
| **代理性（Agentic）** | 让语言模型与环境交互 | 模型深入理解环境并做出有效响应 |

**六大核心组件**（必须能默出来）：

| 组件 | 作用 |
| --- | --- |
| **模型（Models）** | 各大语言模型的 LangChain 接口、调用细节、输出解析机制 |
| **提示模板（Prompts）** | 使提示工程流线化，进一步激发大模型潜力 |
| **数据检索（Indexes）** | 构建并操作文档，接受查询返回最相关文档，轻松搭建本地知识库 |
| **记忆（Memory）** | 短时 + 长时记忆，在对话中存取数据，让 ChatBot 记住你是谁 |
| **链（Chains）** | LangChain **核心机制**，封装各种功能并组合，自动灵活完成常见用例 |
| **代理（Agents）** | 另一个**核心机制**，让大模型自主调用外部/内部工具，使"智能化"自主 Agent 成为可能 |

> [!warning] 易错点
> 六大组件里 **Chains 和 Agents 是两个"核心机制"**，不是并列的普通模块。很多人把 Agent 理解成"Chain 的一种"，实际上在 LangChain 的设计里它们是并列的双核心：Chain 是**人编排好的固定流程**，Agent 是**模型自己决定下一步**。

#### 1.2 什么是大语言模型

- 大语言模型是**用深度学习（神经网络）理解和生成人类语言**的模型；"大"在于参数量可达数十亿甚至更多。
- 训练过程本质是**"猜词"**：给定一段文本开头，预测下一个词是什么；通过海量数据（互联网爬取文本）不断调整参数提高预测准确率。
- 因为它本质是**概率模型**，所以会犯错误、生成不合理甚至偏离主题的内容（幻觉的来源）。
- LangChain 支持 **Python 和 JavaScript** 两个开发版本。

> [!question] 自测
> 为什么说大模型的 hallucination 是"结构性"的、无法靠提示完全消除？（答案：模型目标是最大化下一个 token 的概率，而不是最大化事实准确性。）

#### 1.3 安装 LangChain

```bash
pip install langchain
# 默认不会安装集成依赖，按需补充
pip install openai      # OpenAI API
pip install chroma      # 向量数据库 Chroma
pip install qdrant-client
pip install PyPDF Docx2txt   # 文档加载
pip install flask pandas
```

- `pip install langchain` 是**最低要求**；要与模型、数据存储库（OpenAI API、HuggingFaceHub、各类向量数据库）集成，默认**不会**同时安装所需依赖。
- 书中给出两种"一次性引入大多数依赖项"的安装方法（原文未展开具体命令，属语料缺失，见文末标注）。

> [!warning] 易错点
> 报 `ModuleNotFoundError` 时不要去猜，按"用到的集成 = 需要额外装的包"原则补齐：向量库 → `qdrant-client` / `chromadb`；PDF/Word → `pypdf` / `docx2txt`；网页 → `flask`。

#### 1.4 OpenAI API

> [!note] 核心判断
> **LangChain 本质上就是对各种大模型 API 的"套壳"**——把各家 API 封装成统一的框架、模块和接口。理解这点，就能理解为什么换模型只需改一个字符串。

**两类模型对比**：

| 维度 | Chat Model | Text Model |
| --- | --- | --- |
| 代表模型 | `gpt-3.5-turbo`（ChatGPT）、`GPT-4` | `text-davinci-003`（基于 GPT-3） |
| 输入 | **消息列表** `messages=[{role, content}]` | 单个字符串 prompt |
| 输出 | `choices[i].message.content` | `choices[i].text` |
| 适用场景 | 对话、多轮交互 | 简单单轮文本生成 |
| 其它成员 | `gpt-3.5-turbo-0613`（2023-06-13 快照）、`gpt-3.5-turbo-16k`（16K token 上下文） | `text-embedding-ada-002`（嵌入）、`text-similarity-curie-001`（相似度） |

- 默认 `gpt-3.5-turbo` 上下文是 **4K token**，`-16k` 版本是 16K；**传输字节越多，花钱越多**。

> [!warning] 易错点
> 原文提到 `gpt-3.5-turbo-16k` **当时并未对国内开放使用**。这是 2023 年的状态，复习时不要当作今天的可用性结论。

#### 1.4.1 调用 Text 模型

六步流程：

1. 注册并拿到 API Key。
2. `pip install openai`。
3. 导入 API Key（三种方式）。

```python
import os
os.environ["OPENAI_API_KEY"] = "你的Key"   # 方式①：设环境变量

import openai
openai.api_key = "你的Key"                 # 方式②：代码内指定（不推荐）

# 方式③（推荐）：命令行/系统环境变量
# export OPENAI_API_KEY='你的Key'
# 或用 python-dotenv 从 .env 读取
```

4. 导入 OpenAI 库。
5. 调用 Text 模型：

```python
response = openai.Completion.create(
    model="text-davinci-003",
    prompt="请给我的花店起个名",
    max_tokens=...,        # 控制最大长度
    temperature=...,       # 控制随机性
    n=...,                 # 生成几条候选
)
```

6. 打印输出：`response.choices[0].text.strip()`。

**响应对象字段速记**：

| 字段 | 含义 |
| --- | --- |
| `choices` | 列表，每个元素是一个候选输出（未指定 `n` 时只有 1 个） |
| `choices[i].text` | 模型生成的文本 |
| `choices[i].finish_reason` | 停止原因：`stop`（遇到停止标记）/ `length`（达到最大长度）/ `temperature` |
| `usage` | token 消耗统计（配合 **Callbacks** 计费） |

> [!warning] 易错点
> `response.choices[0].text.strip()` 里的 `.strip()` 不能省——Text 模型常带前导空格/换行；而 **Chat 模型用的是 `.message.content`，不是 `.text`**，这是最常见的 API 迁移错误。

#### 1.4.2 调用 Chat 模型

```python
response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system",    "content": "你是一个很棒的智能助手"},
        {"role": "user",      "content": "请给我的花店起个名"},
    ],
    temperature=0.8,
    max_tokens=600,
)
print(response.choices[0].message.content)
```

**两种新概念**：

- **消息（messages）**：传入模型的提示，是一个**列表**，每条消息含 `role` + `content`。
- **角色（role）**：

| role | 作用 | 注意 |
| --- | --- | --- |
| `system` | 设定对话背景/上下文，让模型知道自己在扮演谁 | 通常**在对话开始时给出** |
| `user` | 用户发出的请求 | 问题、一段话、任何希望模型响应的内容 |
| `assistant` | 模型的回复；多轮对话时用于提供先前对话上下文 | **最后一条消息必须始终是 user**，因为模型总是回应最后这条 |

> [!warning] 易错点
> 多轮对话拼接历史时，**最后一条必须是 user 消息**。如果以 `assistant` 结尾，模型会去"回应自己"，输出错乱。

#### 1.4.3 Chat 模型 vs Text 模型

Chat 模型的优势来自"**输入是消息列表而不是字符串**"：

1. **对话历史的管理**：可以把过去的用户输入和模型回复都放进 `messages`，生成新回复时自动考虑历史。
2. **角色模拟**：`system` 角色提供额外指导，更好地控制输出。（Text 模型也能在 prompt 里写角色，但那是"输入的一部分"，约束更弱。）

反之，**简单单轮生成任务用 Text 模型更直接**。

> [!note] 原文给出的经验观察
> 同一任务下，**Chat 模型输出的是一句完整的话**，Text 模型只输出几个名字。原因是 ChatGPT 经过了**对齐（基于人类反馈的强化学习 RLHF）**，答案更像真实聊天场景。

#### 1.5 通过 LangChain 调用 Text 和 Chat 模型

```python
# —— Text 模型 ——
from langchain.llms import OpenAI
llm = OpenAI(model_name="text-davinci-003", temperature=0.8, max_tokens=600)
response = llm("请给我的花店起个名")     # 即 __call__
print(response)

# —— Chat 模型 ——
from langchain.chat_models import ChatOpenAI
from langchain.schema import SystemMessage, HumanMessage
chat = ChatOpenAI(model_name="gpt-3.5-turbo", temperature=0.8, max_tokens=600)
messages = [
    SystemMessage(content="你是一个很棒的智能助手"),
    HumanMessage(content="请给我的花店起个名"),
]
response = chat(messages)
print(response)
```

> [!warning] 易错点
> LangChain 的 `OpenAI` 类（LLM）接收**字符串**，返回**字符串**；`ChatOpenAI` 接收**消息对象列表**（`SystemMessage` / `HumanMessage` / `AIMessage`），返回 **BaseMessage**。两者 `__call__` 签名不同，不能互换传参。

### 第 2 章 用 LangChain 快速构建基于"易速鲜花"本地知识库的智能问答系统

> [!abstract] 本章地位
> 全书**第一个端到端项目**，也是理解 [[RAG]] 的最小可运行原型。后面第 15 章讲 RAG 时，会回到这套五步管道做深化。

#### 2.1 项目及实现框架

- **项目名称**："易速鲜花"内部员工知识库问答系统（Doc-QA）。
- **痛点**：业务流程/SOP 手册分散在内部网和 HR 目录；文档冗长找不到内容；**政策已更新但员工手头还是旧版**。
- **整体框架三大部分**：

| 部分 | 内容 |
| --- | --- |
| **数据源 Data Sources** | 非结构化数据（PDF 等）、结构化数据（SQL）、代码（Python/Java）。本例聚焦非结构化 |
| **大模型应用 LLM App** | 以大模型为逻辑引擎生成回答 |
| **用例 Use-Cases** | QA 系统 / 聊天机器人等 |

**核心实现机制 = 五步数据处理管道**（背下来）：

| 步骤 | 动作 | LangChain 工具 |
| --- | --- | --- |
| ① **Loading** | 文档加载器把 Documents 加载为 LangChain 可读形式 | `document_loaders` |
| ② **Splitting** | 文本分割器切分为"文档块/文档片" | `RecursiveCharacterTextSplitter` |
| ③ **Storage** | 以嵌入（Embedding）形式存入向量数据库，形成"嵌入片" | `OpenAIEmbeddings` + Qdrant |
| ④ **Retrieval** | 比较**余弦相似度**，找出与输入问题最类似的嵌入片 | `vectorstore.as_retriever()` |
| ⑤ **Output** | 问题 + 相似嵌入片一起传给 LLM，生成答案 | `RetrievalQA` |

> [!info] 建议复习原书图表：第 2 章"整体框架图"与"数据处理管道图"
> 核心结论：大模型是**逻辑引擎**，本地知识库是**外部事实来源**，二者通过"检索到的嵌入片"这个接口拼接；企业私有知识（如"易速鲜花"的内部规范）不可能存在于互联网训练语料中，因此必须靠 Retrieval 环节注入。

#### 2.2 数据的准备和载入

- 内部资料包含 **pdf、word、txt** 三种格式文件。
- 用 `document_loaders` 加载，文本统一存进一个列表；**注意安装 `PyPDF`、`Docx2txt`**。
- 导入 OpenAI API Key 是为了做两件事：
  1. 用 OpenAI **Embedding 模型**为文档做嵌入；
  2. 调用 OpenAI **GPT 模型**生成回答。

#### 2.3 文本的分割

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
text_splitter = RecursiveCharacterTextSplitter(chunk_size=200, chunk_overlap=0)
documents = text_splitter.split_documents(documents)
```

- 本例把文档切成**约 200 字符**的文档块，为写入向量数据库做准备。

> [!warning] 易错点
> `chunk_size` 决定"每段塞进上下文的知识颗粒度"：**太小**丢失上下文语义，**太大**挤占 prompt 且检索噪声大。本例 200 是 demo 值，生产环境常取 500~1000 并配 `chunk_overlap`。

#### 2.4 向量数据库存储

```python
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import Qdrant        # 需 pip install qdrant-client
vectorstore = Qdrant.from_documents(
    documents,
    OpenAIEmbeddings(),
    location=":memory:",       # 或 ":memory:" / 本地路径 / 远程 URL
    collection_name="my_documents",
)
```

**什么是嵌入（Embedding）**：把文字/词语转换成一个**数字向量**。这些数字不是随机的，而是捕获了词的**含义与上下文**；语义相似或相关的词，在这个数字空间中会比较接近。

> [!info] 建议复习原书图表：第 2 章"国王 / 皇帝 / 苹果的词向量对比图"
> 核心结论：`国王` 与 `皇帝` 的向量在某种度量下相近，而它们与 `苹果` 的向量相差很大——**语义关系被编码成了向量空间中的距离关系**。

**为什么需要向量数据库**：

| 问题 | 说明 |
| --- | --- |
| 数据形态 | 非结构化数据（文本/图像）被转成**数百甚至数千维**的向量 |
| 传统数据库困境 | 关系型库存储和查询如此高维复杂的向量时，**效率与性能不足** |
| 向量数据库价值 | 专为高效存储、检索高维向量设计 |

常见向量库：**Pinecone（收费）、Chroma（开源）、Qdrant（开源）**。本例选 Qdrant。

#### 2.5 相关信息的获取

**两种相似度/距离度量对比**（高频考点）：

| 度量 | 定义 | 值域 | 适用 |
| --- | --- | --- | --- |
| **欧氏距离** | 各对应维度差的平方和的平方根（高维空间的直线距离） | $[0, +\infty)$ | 关心**绝对大小/数量差异**；如推荐系统中"购买量反映偏好强度" |
| **余弦相似度** | 度量向量**方向**（夹角）的相似性 | $[-1, 1]$，越接近 1 越相似 | 关心**语义差异**；文本/高维稀疏数据、信息检索、文本分类 |

$$\text{cosine}(A,B)=\frac{A\cdot B}{\|A\|\|B\|}$$

> [!warning] 易错点（原文的金句记忆法）
> **"关心数量等大小差异时用欧氏距离，关心文本等语义差异时用余弦相似度。"** 文本向量会因为文本长度而在"大小"上差距很大，但**方向**才反映语义，所以 RAG 场景一律推荐余弦相似度。

**RetrievalQA 链的两大组成部分**：

| 组成 | 职责 |
| --- | --- |
| **LLM** | 大模型，负责回答问题 |
| **retriever**（`vectorstore.as_retriever()`） | 根据问题检索相关文档，找到具体"嵌入片"；其对应的"文档块"作为知识信息，与问题一起传入大模型 |

```python
from langchain.chains import RetrievalQA
qa_chain = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(temperature=0),
    chain_type="stuff",           # stuff / map_reduce / refine / map_rerank
    retriever=vectorstore.as_retriever(),
)
```

> [!note] 关键认知
> 本地文档检索到的知识**至关重要**——从互联网语料训练而来的大模型，不可能拥有"易速鲜花"作为私营企业的内部知识。这正是 [[RAG]] 存在的根本理由。

#### 2.6 生成回答并展示

- 创建 **Flask 应用**（`pip install flask`）接收用户问题、生成答案，通过 `index.html` 渲染呈现。
- 运行后访问 `http://127.0.0.1:5000/`。

#### 2.7 总结时刻

一句话概括全链路：**先把本地知识切片后做 Embedding，存进向量数据库；再把用户输入与检索到的本地知识一起传给大模型，最终生成回答。**

## 第二篇：Model I/O 与提示工程

### 第 3 章 模型 I/O：输入提示、调用模型、解析输出

> [!abstract] 本章是全书的结构基石
> 对模型的使用拆解成三块：**输入提示（Format）、调用模型（Predict）、输出解析（Parse）**，合称 **Model I/O**。后面所有 Chain、Agent 都是这三块的排列组合。

#### 3.1 Model I/O

| 环节 | 图中对应 | LangChain 提供的东西 |
| --- | --- | --- |
| **提示模板** | Format | 创建模板，按实际需求动态选择输入，针对特定任务调整输入 |
| **语言模型** | Predict | **通用接口**调用语言模型——无论哪种模型，调用方式一致 |
| **输出解析** | Parse | 从输出中精确提取信息；更重要的是**把非结构化文本转成程序可处理的结构化数据** |

> [!warning] 易错点
> "输出解析"的价值常被低估：它不是"美化输出"，而是**让 LLM 的输出成为下游程序的数据结构**（dict / Pydantic 对象 / JSON），这是"LLM 能接进业务系统"的前提。

#### 3.2 提示模板

**好的提示（Prompt Engineering）两条基本原则**：
1. 给予模型**清晰明确的指示**；
2. 让模型**慢慢地思考**。

```python
from langchain import PromptTemplate
template = """您是一位专业的鲜花店文案撰写员。
对于售价为 {price} 元的 {flower_name} ，您能提供一个吸引人的简短描述吗？"""
prompt = PromptTemplate.from_template(template)
# 打印 prompt 可见：input_variables=['flower_name','price']、
# output_parser=None、template_format='f-string'、validate_template=True
input = prompt.format(flower_name="玫瑰", price="50")
```

- `from_template` 是**类方法**，直接从字符串创建 `PromptTemplate` 对象，并**自动提取变量名**（无需手工指定 `input_variables`）。
- 模板本质是 **f-string**，`{flower_name}`、`{price}` 是占位符。

**使用模板的五大好处**：代码可读性 / 可复用性 / 易维护（改模板即可）/ 变量自动处理（不用手工拼串）/ 参数化（不同参数生成不同提示）。

#### 3.3 语言模型

**LangChain 支持的三大类模型**：

| 类别 | 输入 → 输出 | 代表 |
| --- | --- | --- |
| **大语言模型 LLM**（Text Model） | 文本字符串 → 文本字符串 | OpenAI `text-davinci-003`、Meta `LLaMA`、Anthropic `Claude` |
| **聊天模型 Chat Model** | **聊天消息列表** → 聊天消息 | OpenAI ChatGPT 系列（API 更结构化） |
| **文本嵌入模型 Embedding Model** | 文本 → **浮点数列表**（Embedding） | OpenAI `text-embedding-ada-002`（负责把文档存入向量库） |

> [!warning] 易错点
> 嵌入模型和"提示工程"**关系不大**——它服务的是 Storage/Retrieval 环节，不要混进生成链路里讨论。

#### 3.4 输出解析

**问题**：模型输出的是一段自然语言（形态 A），但程序需要的是字典（形态 B）。

```text
A（自然语言）: "文案是：让你心动！50 元就可以拥有这支充满浪漫气息的玫瑰花束…为什么这样说呢？因为爱情是无价的…"
B（结构化）  : {description: "让你心动！…", reason: "因为爱情是无价的…"}
```

**解法（`StructuredOutputParser`）**：

```python
from langchain.output_parsers import StructuredOutputParser, ResponseSchema
response_schemas = [
    ResponseSchema(name="description", description="鲜花的说明文本"),
    ResponseSchema(name="reason",      description="解释一下为何要这样写上面的文案"),
]
output_parser = StructuredOutputParser.from_response_schemas(response_schemas)
format_instructions = output_parser.get_format_instructions()

prompt = PromptTemplate(
    template="...{format_instructions}...",
    input_variables=["flower_name", "price"],
    partial_variables={"format_instructions": format_instructions},
)
output = llm(prompt.format(flower_name="玫瑰", price="50"))
parsed = output_parser.parse(output)      # → Python dict
```

> [!note] 原理揭秘（本章最重要的"啊哈时刻"）
> 为什么加了 `format_instructions` 模型就会输出结构化内容？因为 **LangChain 的输出解析器偷偷在提示里加了一段话**：指示模型按照一个 schema 格式化输出文本，该 schema 以 ```json 开始、以 ``` 结束。**结构化不是模型变强了，是提示被改写了。**

- 解析结果汇总进 `pandas.DataFrame`（`flower` / `price` / `description` / `reason` 四列），可直接 `to_csv()`——**数据从此不再是模糊无结构的文本**。

#### 3.5 总结时刻

使用 LangChain 的四大优势：**模板管理**（大型项目很多模板，保持清晰整洁）/ **变量提取和检查**（自动提取变量并确保没漏填）/ **模型切换**（只改模型名，不改代码）/ **输出解析**（提示模板可内嵌输出格式定义）。

### 第 4 章 提示工程（上）：用少样本 FewShotTemplate 和 ExampleSelector 创建应景文案

> [!note] 开篇补充：GPT 最佳实践 6 条
> 1. 写清晰的指示；2. 给模型提供参考（示例）；3. 将复杂任务拆分成子任务；4. 给 GPT 时间思考；5. 使用外部工具；6. 反复迭代问题。

#### 4.1 提示的结构

一个实用的提示框架由四部分构成：

| 组件 | 作用 | 常见用法 |
| --- | --- | --- |
| **指令（Instruction）** | 告诉模型任务大概做什么、怎么做 | "你是一个有用的 XX 助手"，让他更认真对待角色 |
| **上下文（Context）** | 充当模型的额外知识来源 | 手工插入 / **向量数据库检索** / 调用 API、计算器 |
| **提示输入（Prompt Input）** | 具体的问题或具体要做的事 | 常作为**变量**在调用前传入，便于模板复用 |
| **输出指示器（Output Indicator）** | 标记要生成文本的**开始** | 像数学卷先写"解"；生成 Python 用 `import` 开头；LangChain Agent 常用 **`Thought:`** 引导推理 |

> [!warning] 易错点
> "输出指示器"不是"输出格式说明"。前者是**触发词**（`import`、`Thought:`），后者是上一章的 `format_instructions`。两者作用层次不同。

#### 4.2 LangChain 提示模板的类型

LangChain 提供两种基本类型，并基于它们派生出多种模板：

| 基本类型 | 类 | 派生 |
| --- | --- | --- |
| **String** | `StringPromptTemplate` | `PromptTemplate` 等 |
| **Chat** | `BaseChatPromptTemplate` | `ChatPromptTemplate`、`SystemMessagePromptTemplate`、`HumanMessagePromptTemplate` 等 |

导入方式（两种都可用）：

```python
from langchain.prompts import PromptTemplate            # 或
from langchain.prompts.string import PromptTemplate
from langchain.prompts import ChatPromptTemplate
from langchain.prompts.chat import SystemMessagePromptTemplate, HumanMessagePromptTemplate
```

> [!info] 原文经验（非规范）
> 作者提到"有时候不指定 `.prompts`，直接从 `langchain` 包也能导入模板"。这是 0.0.x 版本的导入路径兼容现象，**新版 LangChain 请用 `langchain.prompts` / `langchain_core.prompts`**，不要把这种偶然成功当成稳定 API。

#### 4.3 使用 PromptTemplate

```python
template = "你是业务咨询顾问。你给一个销售{product}的电商公司，起一个好的名字？"
prompt = PromptTemplate.from_template(template)   # 自动识别 input_variables=['product']
print(prompt.format(product="鲜花"))
# 也可构造函数手工指定：
prompt = PromptTemplate(input_variables=["product"], template=template)
```

#### 4.4 使用 ChatPromptTemplate

- Chat 系列模板的区别在于**它们有对应的角色**。
- OpenAI 对 `gpt-3.5-turbo` / `GPT-4` 的 message 格式规定：
  1. 消息必须是**消息对象的数组**，每个对象有 role（system / user / assistant）和 content；对话可以短至 1 条消息，也可来回多次。
  2. 通常以 system 消息开始，然后**交替**的 user / assistant 消息。
  3. system 消息用于设置助手行为（是**可选的**；没有 system 时模型行为类似使用"你是一个有用的助手"）。
  4. user 消息提供请求或评论。
  5. assistant 消息存储以前的回复，也**可由你编写以给出所需行为的示例**（few-shot 的注入点）。

#### 4.5 FewShot 的思想起源

| 概念 | 含义 | 出处 |
| --- | --- | --- |
| **Zero-Shot** | 没有任何示例，仅凭知识积累和当前语境推知新含义（作者戏称"顿悟"） | 机器学习 |
| **One-Shot** | 给 1 个示例 | 机器学习 |
| **Few-Shot** | 给少量示例 | 机器学习 |

- 起源动机：现实问题往往**拿不到大量标签化数据**，因此让模型在极少/无示例下学习新概念很有价值。
- **Few-Shot**：给几个示例帮助模型理解任务并生成正确响应；**Zero-Shot**：只给任务描述，不给示例。
- 论文依据：OpenAI 的 GPT-3 论文《**Language models are Few-Shot learners**》指出，GPT-3 作为大型自监督模型，**通过提升模型规模**实现了出色的 Few-Shot 性能。

#### 4.6 使用 FewShotPromptTemplate

##### 4.6.1 创建示例样本

```python
samples = [
    {"flower_type": "雏菊", "occasion": "友情",  "ad_copy": "雏菊象征着快乐和友谊…"},
    {"flower_type": "玫瑰", "occasion": "爱情",  "ad_copy": "玫瑰是爱情的象征…"},
    {"flower_type": "康乃馨", "occasion": "母爱", "ad_copy": "康乃馨代表着母爱的纯洁…"},
    {"flower_type": "百合", "occasion": "祝福",  "ad_copy": "百合代表着百年好合…"},
]
```

- 每个示例都是一个**字典**：键是输入变量，值是该变量的值。这些样本就是构建 FewShot Prompt 时传给模型的参考。

##### 4.6.2 创建提示模板

用一个 `PromptTemplate` 对象把一个示例格式化成字符串：

```python
template = "鲜花类型: {flower_type}\n场合: {occasion}\n文案: {ad_copy}"
prompt_sample = PromptTemplate(
    input_variables=["flower_type", "occasion", "ad_copy"], template=template)
print(prompt_sample.format(**samples[0]))
```

##### 4.6.3 创建 FewShotPromptTemplate 对象

```python
from langchain.prompts.few_shot import FewShotPromptTemplate
prompt = FewShotPromptTemplate(
    examples=samples,
    example_prompt=prompt_sample,
    suffix="鲜花类型: {flower_type}\n场合: {occasion}",
    input_variables=["flower_type", "occasion"],
)
print(prompt.format(flower_type="野玫瑰", occasion="爱情"))
```

- `FewShotPromptTemplate` 是**更复杂的提示模板**：包含多个示例 + 一个提示。

##### 4.6.4 调用大模型创建新文案

把上一步对象输出给大模型即可得到文案。

##### 4.6.5 使用示例选择器

**为什么需要**：示例很多时，一次全发不现实且低效；每次包含太多 Token 也**浪费钱**（OpenAI 按 Token 收费）。

```python
from langchain.prompts.example_selector import SemanticSimilarityExampleSelector
from langchain.vectorstores import Chroma
from langchain.embeddings import OpenAIEmbeddings

example_selector = SemanticSimilarityExampleSelector.from_examples(
    samples, OpenAIEmbeddings(), Chroma, k=1)

prompt = FewShotPromptTemplate(
    example_selector=example_selector,
    example_prompt=prompt_sample,
    suffix="鲜花类型: {flower_type}\n场合: {occasion}",
    input_variables=["flower_type", "occasion"],
)
print(prompt.format(flower_type="红玫瑰", occasion="爱情"))
# → 选择器按余弦相似度找到最相似的示例"玫瑰"，只用它构建 FewShot 模板
```

> [!warning] 易错点
> 示例选择器依赖**向量相似度**，必须先装向量数据库（Chroma / Qdrant）并配 Embeddings；`k=1` 表示只选 1 个最相似示例，这是控 Token 成本的关键旋钮。

#### 4.7 总结时刻

- 提供示例对某些任务**至关重要**，FewShot 通常能显著提高回答质量。
- **当少样本提示效果不佳时，说明模型在该任务上"学习不足"**——此时应转向[[微调]]或更高级的提示技术（如 CoT）。这是一条重要的技术选型判据。

### 第 5 章 提示工程（下）：用思维链和思维树提升模型思考质量

#### 5.1 什么是 Chain of Thought

核心论断：**如果生成一系列的中间推理步骤，就能显著提高大型语言模型进行复杂推理的能力。**

#### 5.2 Few-Shot CoT

- 做法：在提示中提供**一些链式思考示例**（写出推导过程），足够大的模型的推理能力就会被增强。
- 以 AI 花店助手为例的四步 CoT：

| 步骤 | 内容 | CoT 示例写法 |
| --- | --- | --- |
| ① 问题理解 | 理解用户需求 | "遇到 XX 问题，我先看自己有没有相关知识，有的话就提供答案；没有，就调用工具搜索，有了知识后再试图解决。" |
| ② 信息搜索 | 搜索相关信息 | 查找哪些花最适合生日派对 |
| ③ 决策制定 | 基于信息制定决策 | "我先考虑用户需求，然后查看鲜花库存，最后决定推荐玫瑰和百合…" |
| ④ 生成销售列表 | 输出结果 | 用 **OutputParser** 生成含花名+价格的销售列表 |

#### 5.3 Zero-Shot CoT

只需告诉模型"**让我们一步步的思考（Let's think step by step）**"，模型就能给出更好的答案。

> [!warning] 易错点
> Few-Shot CoT 与 Zero-Shot CoT 的区别**不是"有没有推理"，而是"推理是怎么被激发的"**：前者靠示例示范推理格式，后者靠一句咒语触发模型内生的逐步推理。

#### 5.4 Chain of Thought 实战

##### 5.4.1 CoT 的模板设计

模板结构 = **角色阐述 + 若干先前对话示例（Few-Shot）+ 明确的推理链条**：

```text
作为一个为花店电商公司工作的 AI 助手，我的目标是帮助客户根据他们的喜好做出明智的决定。
我会按部就班的思考，先理解客户的需求，然后考虑各种鲜花的涵义，最后根据这个需求，给出我的推荐。
同时，我也会向客户解释我这样推荐的原因。
示例 1：
人类：我想找一种象征爱情的花。
AI：首先，我理解你正在寻找一种可以象征爱情的花。在许多文化中，红玫瑰被视为爱情的象征…
示例 2：
人类：我想要一些独特和奇特的花。
AI：从你的需求中，我理解你想要的是独一无二和引人注目的花朵。兰花是一种非常独特并且颜色鲜艳的花…
```

##### 5.4.2 程序的完整框架

```python
llm = ChatOpenAI(temperature=0)   # temperature=0 → 更确定性的输出
# 1. 定义 AI 角色与目标
# 2. 定义 CoT 模板（角色目标 + 思考链条 + 示例）
# 3. from_template 生成 SystemMessagePromptTemplate / HumanMessagePromptTemplate
# 4. ChatPromptTemplate.from_messages([...]) 整合
# 5. 输入模型，打印回答
```

> [!note] 参数含义
> `temperature=0`：让模型生成**更确定性的回答**，输出更倾向于最可能的结果。做推理/抽取类任务时固定用 0；做创意文案时调高。

##### 5.4.3 Tree of Thought

- **动机**：对于需要**探索或预判战略**的复杂任务，传统/简单提示技巧不够。
- **定义**：ToT 引导语言模型搜索一棵由**连贯的语言序列（解决问题的中间步骤）**组成的**思维树**，而不是简单生成一个答案。
- **核心思想**：让模型**生成并评估自己的思维**，并与搜索算法（**BFS / DFS**）结合，系统性探索和验证。
- **具体做法**：为每个任务定义**思维步骤数**和**每步的候选项数量**。例：数学推理任务先分解为 **3 个思维步骤**，每步提出多个方案，**保留最优的 5 个候选方案**，然后在多条思维路径中搜寻最优解。
- **优势**：模型通过观察和评估自身思维过程来解决问题，而不仅是基于输入生成输出；引入**强化学习、集束搜索（beam search）**可进一步提高搜索策略性能。

**通用 ToT 提示语模板（可直接复用）**：

```text
请你模拟三位出色、逻辑性强的专家合作回答一个问题。每个人都详细地解释他们的思考过程，
考虑到其他人之前的解释，并公开承认错误。在每一步，只要可能，每位专家都会在其他人的
思考基础上进行完善和建设，并承认他们的贡献。他们继续，直到对问题有一个明确的答案。
为了清晰起见，您的整个回应应该是一个 Markdown 表格。
问题是…
```

> [!question] 自测
> CoT 与 ToT 的本质区别是什么？（答：CoT 是**单条**推理链，ToT 是**多条**推理路径 + 评估 + 搜索算法。）

#### 5.5 总结时刻

- **CoT 核心**：生成一系列中间推理步骤增强推理能力；两种用法 = Few-Shot CoT（给链示例）/ Zero-Shot CoT（让模型按部就班推理）。
- **ToT 扩展**：把 CoT 的单链扩展为由连贯语言序列组成的**思维树**，结合搜索算法解决复杂问题。

### 第 6 章 调用模型：使用 OpenAI API 还是微调开源 Llama2 / ChatGLM？

> [!abstract] 本章主线
> 从"调 API"走向"自己跑模型"：理解 **预训练 → 微调 → 量化** 三个阶段，以及 HuggingFace / 自定义 LLM 两条接入 LangChain 的路径。

#### 6.1 大语言模型发展史

| 时间/模型 | 意义 |
| --- | --- |
| 2018 Google《**Attention is all you need**》 | 提出 [[Transformer]] 架构，是这一轮 AI 腾飞的导火索；也是几乎所有预训练模型的**核心底层架构** |
| 基础模型（Foundation / Base Model） | 基于 Transformer 预训练所得的大规模语言模型 |
| [[BERT]]（早期代表） | 通过**同时学习前向和后向上下文**深入理解句子结构；早期最具代表性、影响力最大 |
| BERT 之后 | 各种大型预训练模型涌现，推动翻译、文本总结、聊天对话等任务 |

- 预训练让模型学到**词汇、语法、句子结构、上下文信息**，为下游任务（情感分析、文本分类、NER、问答系统）提供通用语言表示基础。

#### 6.2 预训练 + 微调的模式

- **微调（Fine-tuning）**：在预训练模型头部或部分参数上，用**相对较小的有标注数据集**做有监督学习，使其适应特定任务。
- 相比从头训练：**快得多、数据量少得多**。
- 图中"具体任务"也可替换为"**具体领域**"——即领域适配。

> [!info] 作者的选型建议（值得记住的判断力）
> 模型总在变（"前天百川，昨天千问，今天流行 Llama，明天不就流行别的了嘛"），但 **HuggingFace 一直在那里**。所以不要从各家官网下模型，直接从 **HuggingFace** 下载导入。

#### 6.3 用 HuggingFace 跑开源模型

##### 6.3.1 注册并安装 HuggingFace

```bash
# 1. 登录 HuggingFace 网站，拿到专属 Token
pip install transformers          # 2. 安装库
huggingface-cli login             # 3. 命令行设置 API Token（比写进代码安全）
```

##### 6.3.2 申请使用 Meta 的 Llama2 模型

- 在 HuggingFace Model 中找到 **`meta-llama/Llama-2-7b`**（本例用最小的 **7B** 版；另有 13b / 70b / chat 版以及大量非 Meta 官方版）。
- 首次使用需申请 Access，页面显示 "**You have been granted access to this model**"；从申请到批准**大概几分钟**。

```python
from transformers import AutoTokenizer, AutoModelForCausalLM
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-2-7b-hf")
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-2-7b-hf", device_map="auto")   # 自动分配到可用设备（GPU）
inputs = tokenizer("请给我讲个玫瑰的爱情故事?", return_tensors="pt").to("cuda")
outputs = model.generate(**inputs, max_new_tokens=2000)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

| 代码要素 | 作用 |
| --- | --- |
| `AutoTokenizer` | 自动加载预训练模型对应分词器，把文本转成模型可理解的数字 |
| `AutoModelForCausalLM` | 加载**因果语言模型**（用于文本生成） |
| `device_map="auto"` | 自动把模型加载到可用设备（如 GPU） |
| `return_tensors="pt"` | 返回 **PyTorch 张量** |
| `.to("cuda")` | GPU 设备格式转换（CPU 上跑可删掉） |
| `max_new_tokens=2000` | 限制生成文本长度 |
| `skip_special_tokens=True` | decode 时跳过特殊标记 |

> [!warning] 实践观察（重要）
> 1. 本地推理耗时久：作者机器上**约 30s～2min** 才出结果。
> 2. 结果质量问题：把"玫瑰"理解成了**一个女孩的名字**——说明 **7B 小模型与 ChatGPT 有明显差距**。

##### 6.4 LangChain 和 HuggingFace 的接口

###### 6.4.1 通过 HuggingFace Hub

```python
from langchain import HuggingFaceHub
llm = HuggingFaceHub(repo_id="google/flan-t5-xl",
                     model_kwargs={"temperature": 0, "max_length": 64})
print(llm("请给我讲个玫瑰的爱情故事?"))
```

- HuggingFace Hub 是**开源模型中心化存储库**（分享/协作/存储预训练模型、数据集与组件）。
- 只需在 `repo_id` 指定模型名即可，**模型自动下载到 HuggingFace 的 Cache 目录**，无需手工下载。

###### 6.4.2 通过 HuggingFace Pipeline

- Pipeline 是**高级工具**，简化多种常见 NLP 任务流程，用户不必深入了解模型细节。

```python
from transformers import pipeline
from langchain import HuggingFacePipeline
hf_pipeline = pipeline("text-generation", model="meta-llama/Llama-2-7b-hf",
                       tokenizer=tokenizer, max_new_tokens=...)
llm = HuggingFacePipeline(pipeline=hf_pipeline)
```

> [!note] 诚实标注
> 原文对 pipeline 各配置参数只说"这里简单介绍一下代码中使用的参数"，**未给出参数清单表格**（语料中缺失具体参数名）。复习时以 `transformers.pipeline` 官方文档为准。
> 作者对 7B 结果的评价是"不敢恭维"，归因于 **7B 模型太小**：有形成中文的能力但不够强。

###### 6.4.3 用 LangChain 调用自定义语言模型

**场景**：自己训练/微调的模型，出于商业秘密不开源、不上传 HuggingFace，只在**本机运行**。

```python
from langchain.llms.base import LLM
class CustomLLM(LLM):
    @property
    def _llm_type(self): return "custom"
    def _call(self, prompt: str, stop=None, run_manager=None) -> str:
        # 内部用 Llama 类做推理
        return response
    @property
    def _identifying_params(self): return {}   # 可选，帮助打印类属性
```

| 必须/可选 | 方法 | 作用 |
| --- | --- | --- |
| **必须实现** | `_call` | 接收输入字符串并返回响应字符串 |
| **可选** | `_identifying_params` | 帮助打印此类的属性 |

**量化（Quantization）知识点**：

| 概念 | 说明 |
| --- | --- |
| 定义 | 把模型**权重的位数减少**，以减小模型大小与计算需求，让大模型甚至能在 **CPU** 上跑 |
| **GGML / GGMLv3** | 专为 **CPU 和 Apple M 系列**设计，也可加速 GPU 上某些层；配套包 `llama-cpp-python` |
| **GPTQ** | **仅适用于 GPU** 的特定格式 |
| `q4_K_S` | 4-bit 量化档位之一 |

```bash
pip install llama-cpp-python
# 下载示例模型：llama-2-7b-chat.ggmlv3.q4_K_S.bin（TheBloke 量化版）
```

> [!warning] 易错点
> 作者澄清了一个容易误读的点：示例用的 `llama-2-7b-chat.ggmlv3.q4_K_S.bin` 并不是原始 Llama，而是 **TheBloke 量化过的模型**。这里只是"假设它是你自己微调的模型"，用来演示加载路径——将来你微调了 Llama2 / ChatGLM / 百川 / 千问，甚至自己训了一个 mini-ChatGPT，都可保存成 `you_own_model.bin` 按同样方式加载。

> [!info] 实测结论（原文）
> 量化后的 Llama2：**读得懂中文，但不会讲中文**；英文表现非常完美，与 GPT-3.5 差距不大。三个前提值得记住：① 开源且**允许商用**的免费模型；② **本机 CPU 环境**下推理速度可接受；③ 这只是 **7B 的最小量化版**。

#### 6.5 总结时刻

- 三阶段：**训练**（大量数据 + 深度学习，耗算力时间）→ [[微调]]（特定数据集继续训练以适配任务）→ [[量化]]（高精度参数降为低精度，缩小部署体积、加快推理）。
- 深入学习的三个必备工具：**PyTorch**（训练与微调）、**HuggingFace**（预训练模型与微调工具，尤其 NLP）、**LangChain**（利用大模型推理能力开发工具与应用）。

### 第 7 章 输出解析：用 OutputParser 生成鲜花推荐列表

> [!abstract] 本章定位
> 第 3 章用 `StructuredOutputParser` 做了引子，本章系统展开**七类输出解析器**与三个实战：**Pydantic 解析器 / 自动修复解析器 / 重试解析器**。

#### 7.1 LangChain 中的输出解析器

**输出解析器**是一种专用于处理和构建语言模型响应的类。一个基本解析器需要实现 **两个核心方法**：

| 方法 | 必须/可选 | 作用 |
| --- | --- | --- |
| `get_format_instructions()` | 必须 | 返回一个字符串，**指导如何格式化模型输出**，告诉它该如何组织回答 |
| `parse(text)` | 必须 | 接收模型输出字符串，解析为特定数据结构/格式 |
| `parse_with_prompt(text, prompt)` | **可选** | 同时接收输出与**生成该输出的提示**，可依据原始提示**修正或重新解析**，使信息更准确贴合要求 |

**七类解析器一览**：

| 解析器 | 适用场景 | 举例 |
| --- | --- | --- |
| **列表解析器** List Parser | 输出应是一个列表 | "列出所有鲜花的库存" |
| **日期时间解析器** Datetime Parser | 日期时间相关输出，确保格式正确 | 提取 `2023-08-15 14:00` |
| **枚举解析器** Enum Parser | 输出必须是**预定义值之一** | 答案只能是"是"/"否" |
| **结构化输出解析器** Structured Output Parser | 复杂结构化输出（报告、文章等） | 多字段文本 |
| **Pydantic（JSON）解析器** | 输出应为**符合特定格式的 JSON 对象** | 本章主角 |
| **自动修复解析器** Auto-Fixing Parser | 自动修复常见输出错误（语法/拼写/引号） | `OutputFixingParser` |
| **重试解析器** Retry Parser | 初次输出不符预期时**修复或重新生成** | `RetryWithErrorOutputParser` |

> [!warning] 易错点
> `parse_with_prompt` 是"可选方法"，但**重试解析器正是靠它实现"根据原始提示找回信息"**——这解释了为什么 Retry 比 Auto-Fixing 强：后者只拿到"坏掉的输出 + 格式说明"，前者还拿到**原始 prompt**，因而能推断缺失的内容。

#### 7.2 Pydantic（JSON）解析器实战

> [!note] 为什么 Pydantic 最重要
> Pydantic 是 Python **数据验证和设置管理库**，基于类型提示工作。它不是专为 JSON 设计，但 JSON 是现代 Web/API 的常见数据格式，所以 Pydantic 在处理和验证 JSON 时特别有用。Pydantic 解析器是**最常用也最重要**的解析器。

**Pydantic 四大特点**：

| 特点 | 说明 |
| --- | --- |
| **数据验证** | 赋值时自动验证；字段要求 int 却赋 str → 引发异常 |
| **数据转换** | 不仅验证还会转换：字段要 int，给 `"42"` → 自动转成 `42` |
| **易于使用** | 像定义普通 Python 类一样，只需类型注解 |
| **JSON 支持** | 易从 JSON 创建，也易转回 JSON |

**五步流程**：

##### 7.2.1 第一步：创建模型实例

```python
import os
os.environ["OPENAI_API_KEY"] = "..."     # 先设环境变量
from langchain.llms import OpenAI
llm = OpenAI(model_name="text-davinci-003")
```

##### 7.2.2 第二步：定义输出数据的格式

```python
from pydantic import BaseModel, Field
class FlowerDescription(BaseModel):
    flower_type: str  = Field(description="鲜花的种类")
    price:       int  = Field(description="鲜花的价格")
    description: str  = Field(description="鲜花的描述文案")
    reason:      str  = Field(description="撰写这段文案的原因")
df = pd.DataFrame(columns=["flower_type", "price", "description", "reason"])
```

##### 7.2.3 第三步：创建输出解析器

```python
from langchain.output_parsers import PydanticOutputParser
output_parser = PydanticOutputParser(pydantic_object=FlowerDescription)
format_instructions = output_parser.get_format_instructions()
print(format_instructions)   # JSON Schema 形式的格式说明（中文会转成 UTF-8 编码）
```

> [!note] 核心价值
> `get_format_instructions()` 生成的这段内容**本身就是一份很清晰的提示模板**，它描述了模型输出应符合的格式。把它传进提示，就能让"输入模型的提示"与"输出解析器的要求"**前后呼应**。

##### 7.2.4 第四步：创建提示模板

```python
from langchain import PromptTemplate
prompt = PromptTemplate(
    template="您是一位专业的鲜花店文案撰写员。对于售价为 {price} 元的 {flower}，您能提供一个吸引人的简短描述吗？\n{format_instructions}",
    input_variables=["flower", "price"],
    partial_variables={"format_instructions": format_instructions},
)
```

打印该提示模板可见的六个属性（Debug 时必看）：

| 属性 | 值/含义 |
| --- | --- |
| `input_variables` | `['flower', 'price']`，模板中要替换的变量 |
| `output_parser` | 本例为 `None`——**在模型外部做解析**，而不是在模板里挂解析器 |
| `partial_variables` | 含 `format_instructions`：模板要用但创建时无法立即提供的变量 |
| `template` | 模板字符串本身 |
| `template_format` | `'f-string'` |
| `validate_template` | `True`，创建模板时检查有效性 |

##### 7.2.5 第五步：生成提示，传入模型并解析输出

```python
for flower, price in zip(flowers, prices):
    input_prompt = prompt.format(flower=flower, price=price)
    output = llm(input_prompt)
    parsed = output_parser.parse(output)      # → FlowerDescription 实例
    df.loc[len(df)] = parsed.dict()           # 转成字典追加进 DataFrame
print(df.to_dict(orient="records"))
df.to_csv("flowers_with_descriptions.csv")
```

> [!warning] 易错点
> `output_parser=None` 与"用 PydanticOutputParser 解析"并不矛盾：前者是说**提示模板本身不内嵌解析器**，后者是在拿到输出后**在模型外部**解析。两条路都可以，本例选后者。

> [!note] 为什么解析成字典列表很爽
> 每个字典是一条记录，键（`flower_type` / `price` / `description` / `reason`）是字段，**每个字段一列、每个字典一行**，天然适合 DataFrame 形式的数据分析、处理和存储。

#### 7.3 自动修复解析器（OutputFixingParser）实战

**先造一个错误**：

```python
misformatted = "{'name': '康乃馨', 'colors': ['粉红色','白色']}"   # 用了单引号！
output_parser.parse(misformatted)
# → json.decoder.JSONDecodeError → 进而抛出 OutputParserException
```

- 根因：**Python 内置的 JSON 解析器要求属性名被双引号包围**，而 given 字符串用了单引号。
- `OutputParserException` 是 LangChain 的自定义异常，提供更多错误上下文（在解析 `flower` 对象时出错）。

**用 OutputFixingParser 修复**：

```python
from langchain.output_parsers import OutputFixingParser
new_parser = OutputFixingParser.from_llm(parser=output_parser, llm=ChatOpenAI())
result = new_parser.parse(misformatted)   # 不再报错
```

> [!note] 内部机制（必背）
> `OutputFixingParser` 内部**先调用原有的 `PydanticOutputParser`**：成功则返回；**失败则把"格式错误的输出 + 格式化指令"一起传给大模型**，要求 LLM 修复。

#### 7.4 重试解析器（RetryWithErrorOutputParser）实战

**局限**：`OutputFixingParser` 只能做**简单的格式修复**。如果出错的不只是格式——比如**输出根本不完整、有缺失内容**——仅凭"输出 + 格式"是修不回来的。

**造一个内容缺失的错误**：

```python
bad_response = '{"action": "search"}'      # 缺 action_input 字段（Action 格式要求两个字段）
```

用 `OutputFixingParser` 修复的结果（**半成功**）：

| 已解决 | 未解决 |
| --- | --- |
| **不完整的数据**：为缺失的 `action_input` 补了值 `'query'` | **具体性**：补的值 `'query'` 没有描述性，真实查询应是 "Orchid（兰花）的颜色是什么？" |
| | **可能的误导**：`'query'` 可能被误解为"要求进一步查询"的指令，而非实际查询输入 |

**换 RetryWithErrorOutputParser**：

```python
from langchain.output_parsers import RetryWithErrorOutputParser
retry_parser = RetryWithErrorOutputParser.from_llm(
    parser=output_parser, llm=OpenAI(temperature=0))
result = retry_parser.parse_with_prompt(bad_response, prompt_value)
# → action='search'  action_input='colors of Orchid'
```

> [!note] 它为何更强
> 重试解析器实现了 `parse_with_prompt`，能**利用大模型的推理能力，根据原始提示找回缺失信息**——所以不仅还原了格式，还还原了 `action_input` 的**内容**。

#### 7.5 总结时刻

| 对比项 | 结构化解析器 | Pydantic 解析器 |
| --- | --- | --- |
| 目标 | 从 LLM 获取格式化输出 | 同 |
| 适用 | 更简单的文本响应 | **复杂数据结构和类型** |
| 选型 | 取决于应用需求与输出复杂度 | 同 |

| 对比项 | OutputFixingParser | RetryWithErrorOutputParser |
| --- | --- | --- |
| 定位 | **被动**：仅在原始输出出问题时修复 | **主动**：重新与模型交互 |
| 能处理 | 小的**格式错误** | 格式错误 **+ 内容缺失/不完整** |
| 成本 | 低（一次修复调用） | 较高（可能重新生成） |
| 选型 | 仅面临格式问题 → 够用 | 输出**完整性和准确性至关重要** → 用这个 |

## 第三篇：链、记忆与代理

### 第 8 章 链（上）：写一篇完美鲜花推文？用 SequentialChain 链接不同的组件

#### 8.1 什么是 Chain

- 开发更复杂的应用程序，需要通过 **"Chain" 链接 LangChain 的各个组件和功能**——模型之间彼此链接，或模型与其他组件链接。
- 这种"多组件相互链接组成链"的想法**简单但强大**：简化复杂应用实现、使之更模块化，使**调试、维护和改进**变容易。

> [!note] 链的两面性（核心认知）
> - **链的内部**：把一系列功能**封装**起来（如 LLMChain 封装了整个 Model I/O 流程）；
> - **链的外部**：又可以与其他链/组件**组合串联**。
>
> 因此**链可以被视为 LangChain 中的一种基本功能单元**。

#### 8.2 LLMChain：最简单的链

`LLMChain` 整合了 **PromptTemplate + 语言模型（LLM 或聊天模型）+ Output Parser**，相当于**把 Model I/O 放在一个链中整体操作**：用提示模板格式化输入 → 把格式化字符串传给 LLM → 返回 LLM 输出。

| 写法 | 特点 |
| --- | --- |
| **不用链** | 提示模板构建与模型调用**分两步独立处理** |
| **用 LLMChain** | 二者**封装在一起**，代码更简洁 |

```python
from langchain import PromptTemplate, OpenAI, LLMChain
prompt = PromptTemplate(template="请介绍一下{flower}的花语", input_variables=["flower"])
llm_chain = LLMChain(llm=OpenAI(temperature=0.7), prompt=prompt)
print(llm_chain("玫瑰"))
```

#### 8.3 链的调用方式

**五种调用方式对比**（高频考点）：

| 方式 | 写法 | 说明 |
| --- | --- | --- |
| **直接调用** | `llm_chain("玫瑰")` / `llm_chain({"flower":"玫瑰","price":"50"})` | 像函数一样调用对象 → 实际调用 `__call__`；**多变量时用字典一次性输入** |
| **`run`** | `llm_chain.run("玫瑰")` | 等价于直接调用 `__call__` |
| **`predict`** | `llm_chain.predict(flower="玫瑰")` | 类似 `run`，但输入键用**关键字参数**而不是 Python 字典 |
| **`apply`** | `llm_chain.apply([{"flower":"玫瑰"},{"flower":"百合"}])` | 针对**输入列表**运行链，一次处理多个输入 |
| **`generate`** | `llm_chain.generate([...])` | 类似 `apply`，但返回 **`LLMResult` 对象**而非字符串 |

> [!warning] 易错点
> `generate` 返回的 `LLMResult` 里包含**令牌数量、模型名称**等生成过程元信息。想统计 token/cost 就要用 `generate`（或 **Callbacks**），只用 `run`/`predict` 拿字符串是拿不到这些的。

#### 8.4 Sequential Chain：顺序链

`SequentialChain` 把几个 `LLMChain` 串起来。本例三步：

| 步骤 | 模型角色 | 输入 | 输出 |
| --- | --- | --- | --- |
| ① | **植物学家** | 花的种类 | 知识性说明 |
| ② | **鲜花评论者** | ① 的输出 | 评论 |
| ③ | **易速鲜花社交媒体运营经理** | ① + ② 的输出 | 自媒体文案 |

```python
from langchain.chains import LLMChain, SequentialChain
chain1 = LLMChain(llm=llm, prompt=prompt1, output_key="introduction")
chain2 = LLMChain(llm=llm, prompt=prompt2, output_key="review")
chain3 = LLMChain(llm=llm, prompt=prompt3, output_key="social_post")
overall_chain = SequentialChain(
    chains=[chain1, chain2, chain3],
    input_variables=["flower"],
    output_variables=["introduction", "review", "social_post"],
    verbose=True)
print(overall_chain({"flower": "玫瑰"}))
```

> [!warning] 易错点（SequentialChain 最容易踩的坑）
> 前后链依靠 **`output_key` / `output_variables` 对齐变量名**。上游链的 `output_key` 必须与下游链提示模板里的变量名、以及最终 `output_variables` 完全一致，否则报 `ValueError: Missing some input keys`.

#### 8.5 总结时刻

除 `LLMChain` 和 `SequentialChain` 外，LangChain 还自带**大量其他类型的链**，封装了各种功能——建议阅读它们的实现细节并尝试使用。

### 第 9 章 链（下）：想学"育花"还是"插花"？用 RouterChain 确定客户意图

> [!abstract] 本章要点
> 用 **RouterChain（路由链）** 做意图分流：先判定问题类型，再路由到对应的目标链；都不匹配则走默认链。

#### 9.1 任务设定

鲜花运营智能客服接到两大类问题：

| 类别 | 内容 | 路由目标 |
| --- | --- | --- |
| **鲜花养护** | 保持花的健康、如何浇水、施肥等 | ChatBot A |
| **鲜花装饰** | 如何搭配花、如何装饰场地等 | ChatBot B |

根据这两个场景构建两个**不同的目标链**，由 RouterChain 自动引导大模型选择不同模板。

#### 9.2 整体框架

**RouterChain（路由链）** 能**动态选择用于给定输入的下一个链**：先用路由器链确定问题更适合哪个处理模板 → 发送到该模板回答；**若问题不适合任何已定义模板，则发往默认链**。

##### 9.2.1 具体步骤如下

1. **构建处理模板**：为鲜花护理和鲜花装饰分别定义两个字符串模板。
2. **提示信息**：用列表 `prompt_infos` 组织两个模板的**键、描述、实际内容**。
3. **初始化语言模型**：导入并实例化 LLM。
4. **构建目标链**：遍历 `prompt_infos`，为每个模板构建 `LLMChain`，存进字典 `destination_chains`。
5. **构建 LLM 路由链**（决策核心）：先根据提示信息构建路由模板，再用它创建 `LLMRouterChain`。
6. **构建默认链**：输入不适合任何已定义模板时触发。
7. **构建多提示链**：用 `MultiPromptChain` 把路由链、目标链、默认链组合成完整决策系统。

##### 9.2.2 具体实现

###### 9.2.2.1 构建提示信息的模板

```python
flower_care_template = """你是一个植物学家。给定一种花的名字，你需要写出这种花的护理指南。花名: {input}"""
flower_decoration_template = """你是一名花卉插花艺术家。给出一种花的名字，你需要给出这种花的插花建议。花名: {input}"""
prompt_infos = [
    {"key": "flower_care",       "description": "适合回答关于鲜花护理的问题",       "template": flower_care_template},
    {"key": "flower_decoration", "description": "适合回答关于鲜花装饰的问题",       "template": flower_decoration_template},
]
```

###### 9.2.2.2 初始化语言模型

```python
from langchain.llms import OpenAI
llm = OpenAI()
```

###### 9.2.2.3 构建目标链

```python
destination_chains = {}
for p_info in prompt_infos:
    prompt = PromptTemplate(template=p_info["template"], input_variables=["input"])
    chain = LLMChain(llm=llm, prompt=prompt, verbose=True)
    destination_chains[p_info["key"]] = chain
```

###### 9.2.2.4 构建路由链

```python
from langchain.chains.router.llm_router import LLMRouterChain, RouterOutputParser
from langchain.chains.router.multi_prompt_prompt import MULTI_PROMPT_ROUTER_TEMPLATE
destinations = [f"{p['key']}: {p['description']}" for p in prompt_infos]
router_template = MULTI_PROMPT_ROUTER_TEMPLATE.format(destinations="\n".join(destinations))
router_prompt = PromptTemplate(
    template=router_template, input_variables=["input"],
    output_parser=RouterOutputParser())
router_chain = LLMRouterChain.from_llm(llm, router_prompt, verbose=True)
```

####### 9.2.2.4.1 路由模板的解释

路由模板是路由功能的**核心**，逐段拆解：

| 段落 | 原文要点 | 作用 |
| --- | --- | --- |
| **引言** | "Given a raw text input to a language model select the model prompt best suited for the input. You will be given the names of the available prompts and a description of what the prompt is best suited for. You may also revise the original input if you think that revising it will ultimately lead to a better response from the language model." | 告诉模型要根据输入选最合适的提示；并允许它**改写原始输入**以获得更好回答（可选步骤） |
| **格式说明 `<< FORMATTING >>`** | "Return a markdown code snippet with a JSON object formatted to look like: ```json {{\"destination\": string, \"next_inputs\": string}} ```" | 要求输出 **Markdown 代码块中的 JSON**：`destination` = 选中的提示名（或 `"DEFAULT"`），`next_inputs` = 可能被修订的原始输入 |
| **额外说明与要求** | `REMEMBER: "destination" MUST be one of the candidate prompt names specified below OR it can be "DEFAULT"…`；`REMEMBER: "next_inputs" can just be the original input if you don't think any modifications are needed` | 约束 `destination` 取值域（防止幻觉出新名字）；强调非必要不改输入 |
| **候选提示 `<< CANDIDATE PROMPTS >>`** | `flower_care: 适合回答关于鲜花护理的问题` / `flower_decoration: 适合回答关于鲜花装饰的问题` | 提供"名字 + 描述"的候选清单 |
| **输入/输出框架** | `<< INPUT >>\n{input}\n\n<< OUTPUT >>\n` | 给出 {input} 占位与输出位置 |

####### 9.2.2.4.2 路由提示的解释

`router_prompt` 就是根据路由模板生成的具体提示对象，其属性：

| 属性 | 含义 |
| --- | --- |
| `input_variables` | 模板接收的输入变量名，这里只有 `"input"` |
| `output_parser` | 用于解析模型输出的对象（`RouterOutputParser`），有**默认目的地**和**指向下一输入的键** |
| `template` | 实际路由模板内容 |
| `template_format` | `"f-string"` |
| `validate_template` | 为 `True` 时在使用模板前验证有效性 |

###### 9.2.2.5 构建默认链

```python
default_chain = ConversationChain(llm=llm, output_key="text", verbose=True)
```

> [!warning] 易错点
> 默认链不是"可选项"而是**兜底保险**：路由失败（模型输出 `DEFAULT` 或解析不出 destination）时必须有链接住，否则抛异常。

###### 9.2.2.6 构建多提示链

`MultiPromptChain` 是**多路选择链**，使用一个 LLM 路由器链在多个提示之间选择。

####### 9.2.2.6.1 MultiPromptChain 中有三个关键元素

| 元素 | 类型 | 作用 |
| --- | --- | --- |
| **`router_chain`** | `RouterChain` | 决策者：给定输入，决定**选中哪个 `destination_chain`**，以及**传给它的具体输入是什么** |
| **`destination_chains`** | `Mapping[str, LLMChain]` | 名称 → 候选链的映射。例：`{'weather': weather_chain, 'news': news_chain}` |
| **`default_chain`** | `LLMChain` | 当 router 无法映射到任何 destination 时使用的**备选方案** |

```python
from langchain.chains.router import MultiPromptChain
chain = MultiPromptChain(
    router_chain=router_chain,
    destination_chains=destination_chains,
    default_chain=default_chain,
    verbose=True)
```

####### 9.2.2.6.2 运行路由链

| 测试 | 输入 | 期望走向 |
| --- | --- | --- |
| A | `chain.run("如何为玫瑰浇水？")` | → `flower_care`（植物学家） |
| B | `chain.run("如何为婚礼场地装饰花朵？")` | → `flower_decoration`（插花艺术家） |
| C | `chain.run("如何考入哈佛大学？")` | → `default_chain`（都不匹配） |

> [!question] 自测
> 测试 C 为什么不会报错而是给出回答？（答：`destination` 被模型判为 `DEFAULT`，落到 `default_chain`。这也说明路由器的兜底设计对开放域问题至关重要。）

#### 9.3 总结时刻

- 继承关系：**`LLMRouterChain` 继承自 `RouterChain`；`MultiPromptChain` 继承自 `MultiRouteChain`**。整体由 `MultiPromptChain` 把其他链组织起来完成路由。
- 源码位置提示：`langchain/chains/router/base.py` 中可以看到 `RouterChain` 的定义。

### 第 10 章 记忆：通过 Memory 记住客户上次买花时的对话细节

> [!abstract] 本章出发点
> 默认情况下，**无论是 LLM 还是代理都是无状态的**，每次模型调用都独立于其他交互。ChatGPT 之所以记得你说过的话，正是因为它用了 **Memory 机制**：记录之前对话上下文，并**把上下文作为提示的一部分**传给模型。

#### 10.1 使用 ConversationChain

`ConversationChain` 的特点是提供**包含 AI 前缀和人类前缀**的对话摘要格式，与记忆机制结合紧密。

```text
The following is a friendly conversation between a human and an AI.
The AI is talkative and provides lots of specific details from its context.
If the AI does not know the answer to a question, it truthfully says it does not know.

Current conversation:
{history}
Human: {input}
AI:
```

| 提示设计 | 作用 |
| --- | --- |
| 友好对话框架 | 设定人类与 AI 之间的基本对话基调 |
| **"如果 AI 不知道答案，就如实说不知道"** | **减少幻觉**（减少模型编造信息） |
| **`{history}`** | 存储会话记忆的地方（人类与 AI 的对话历史） |
| **`{input}`** | 新输入（相当于 ChatGPT 的文本框输入） |

> [!note] 记忆机制的原理（一句话）
> 有了 `{history}` 参数以及 **Human / AI 两个前缀**，就能把历史对话存进提示模板，并作为新的提示内容在新一轮对话中传给模型——**这就是记忆机制的全部秘密：把历史拼进 prompt**。

#### 10.2 使用 ConversationBufferMemory

- **思路**：**简单直接地存储所有内容**，为 LLM 提供**最大量的信息**。
- **代价**：
  - 新输入包含更多 Token（全部聊天历史）→ **响应时间变慢、成本更高**；
  - 达到 LLM 的[[上下文窗口]]限制时，太长的对话无法被记住——对于 **`text-davinci-003` 和 `gpt-3.5-turbo`，每次最大输入限制是 4096 个 Token**。

```python
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferMemory
conversation = ConversationChain(llm=llm, memory=ConversationBufferMemory(), verbose=True)
```

#### 10.3 使用 ConversationBufferWindowMemory

- **思路**：**只保存最新最近的几次**人类与 AI 互动；在缓冲记忆基础上增加窗口值 **k**。
- 本例 **k=1**：只保留**上一次**的人类回应和 AI 回应。

> [!warning] 实验结论（原文）
> 第三回合问"还记得我昨天为什么要来买花吗？"——由于只保留最近一次互动（k=1），模型**已经忘了正确答案**：它说"记得"，但只能模糊地说"喜欢的人"，而**没有说出关键字"姐姐"**。
>
> 这是 BufferWindow 的**硬伤**：不适合记住遥远的互动，但**非常擅长限制 Token 数量**。

#### 10.4 使用 ConversationSummaryMemory

- **思路**：**将对话历史进行汇总**后再传给 `{history}`，以此避免过度使用 Token。
- **三大核心特点**：
  1. **汇总对话**：不是保存整个历史，而是**每次新互动时对其汇总**，再添加到之前所有互动的"**运行汇总**"中；
  2. **使用 LLM 进行汇总**：汇总由**另一个 LLM** 驱动（对话的汇总实际上是 AI 自己做的）；
  3. **适合长对话**：初期 Token 较多，但随对话进展**增长速度会减慢**；而常规缓冲内存**继续线性增长**。

```python
from langchain.memory import ConversationSummaryMemory
memory = ConversationSummaryMemory(llm=llm)
conversation = ConversationChain(llm=llm, memory=memory, verbose=True)
```

| 优点 | 缺点 |
| --- | --- |
| 长对话下**减少 Token**，可记录更多轮对话；使用直观易懂 | 短对话下可能导致**更高**的 Token 使用 |
| | 记忆质量**完全依赖中间汇总 LLM 的能力** |
| | 为汇总 LLM 使用 Token，**增加了成本** |
| | **并不限制对话长度**——最终仍会超过上下文窗口 |
| | 汇总过程**不区分近期与长期对话**（通常近期更重要） |

> [!note] 关键点
> 帮我们总结对话的 LLM 与用来回答问题的 LLM，**可以是同一个，也可以是不同的大模型**（可用便宜模型做汇总来省钱）。

#### 10.5 使用 ConversationSummaryBufferMemory

- **定位**：**混合记忆模型**，结合了 `ConversationSummaryMemory` 与 `ConversationBufferWindowMemory` 的特点——**总结早期互动，同时尽量保留最近互动的原始内容**。
- **控制旋钮**：`max_token_limit`。本例设为 **300**：最新对话长度在 **300 字之内时记忆原始内容**；超出后，**把超过预设长度的内容进行总结**以节省 Token。

```python
from langchain.memory import ConversationSummaryBufferMemory
memory = ConversationSummaryBufferMemory(llm=llm, max_token_limit=300)
```

> [!info] 原文观察
> 第二回合：完整记录了第一回合的对话；第三回合：察觉前两轮已超出 300 字节，**把早期对话加以总结**以节省 Token。

#### 10.6 总结时刻

**四种记忆对比总表**（本章最重要的表）：

| 记忆类型 | 保存内容 | Token 增长 | 记忆保真度 | 适用 |
| --- | --- | --- | --- | --- |
| `ConversationBufferMemory` | **全部**原始历史 | **线性、最快** | 最高 | 短对话 |
| `ConversationBufferWindowMemory` | 最近 **k** 轮原始内容 | 恒定（有上限） | **k 轮之前完全遗忘** | 只关心近期互动 |
| `ConversationSummaryMemory` | **全部历史 → 汇总** | 增长逐渐放缓 | 依赖汇总 LLM | 长对话 |
| `ConversationSummaryBufferMemory` | 近期原始 + 早期汇总（按 `max_token_limit`） | 可控 | 兼顾远期与近期 | 通用推荐 |

> [!warning] 易错点
> 总结类和混合类记忆在**对话轮次较少时可能浪费 Token**（多了汇总调用），多轮之后节省才显现；而 `ConversationBufferWindowMemory` 省 Token 最直接，但**会彻底遗忘 K 轮之前的内容**。选型就是"**省 Token** vs **记住远期**"的权衡。

### 第 11 章 代理（上）：ReAct 框架，推理与行动的协同

#### 11.1 为什么需要 Agent：CoT 解决不了幻觉

- [[思维链|CoT]] 展示了 LLM 执行**推理轨迹**的能力（尤其结合少样本提示），能完成复杂推理。
- **但 CoT 不能解决大模型的固有问题：无法主动更新自己的知识，导致事实幻觉**。因为缺乏与外部世界的接触，大模型只拥有：① 训练时见过的知识；② 提示中作为上下文提供的附加知识。
- 超出知识范围时，要么坦白"我的训练时间截至 XXXX 年 XX 月 XX 日"，要么**开始一本正经地胡说**。

**解决思路**：先在本地知识库搜索，检查提示信息真实性 → 真实则输出，不真实则修正 → 本地找不到就**调用工具做外部搜索**。

> [!note] 核心概念
> 本地知识库、搜索引擎，都不是封装在大模型内部的知识，我们把它们称为"**外部工具**"。

#### 11.2 代理的作用

**出场时机**：每当你需要模型**自主判断、自行调用工具、自行决定下一步行动**时，Agent 就出场了。

- 代理像一个**多功能接口**，能接触并使用一套工具；根据用户输入决定调用哪些工具；**不仅可同时使用多种工具，还能把一个工具的输出作为另一个工具的输入**。

**使用代理只需理解三个元素**：

| 元素 | 作用 |
| --- | --- |
| **大模型** | 提供逻辑的引擎，负责生成预测和处理输入 |
| **与之交互的外部工具** | 数据清洗工具、搜索引擎、应用程序等 |
| **控制交互的代理** | 调用适当的外部工具，并管理整个交互流程 |

**需要模型自主判断的六个难点**（说明了为什么"不加引导模型本身不具备这个能力"）：

1. 什么时候开始在本地知识库中搜索？（较简单，可预设）
2. 怎么确定本地知识库检索已完成，可以开始下一步？
3. 调用哪一种外部搜索工具（如 Google 引擎）？
4. 如何确定外部搜索工具返回了想要找的内容？
5. 如何确定信息真实性检索已全部完成，可以开始下一步？

#### 11.3 ReAct 框架

**生活化类比（原文经典例子）**：鲜花定价——去 Google 查今天鲜花成本价（**行动**）→ 根据价格高低（**观察**）→ 确定加价多少（**思考**）→ 算出售价（**行动**）。**观察和思考统称为推理（Reasoning），推理指导着行动（Acting）**。

| 概念 | 定义 |
| --- | --- |
| **Reasoning（推理）** | 包括对**当前环境和状态的观察**，并生成推理轨迹；使模型能诱导、跟踪和更新**操作计划**，甚至**处理异常情况** |
| **Acting（行动）** | 指导模型采取下一步行动：与外部源（知识库/环境）交互收集信息，或**给出最终答案** |

- **框架来源**：灵感来自"行动"与"推理"之间的**协同作用**——这种协同使人类能学习新任务并做出决策。
- **轨迹形式**：观察（Observation）- 思考（Thought）- 行动（Action），简化即 **Reasoning-Acting**。
- **价值**：**每一个推理过程都会被详细记录在案**，改善大模型解决问题时的**可解释性和可信度**；在多种语言和决策任务上效果好。
- **对照实验（虚拟环境找胡椒瓶放进抽屉）**：没有推理能力的模型无法在房间各处寻找，或找到后无法判断下一步；**ReAct 能把这一系列子目标具体捕获在每个思考过程中**。
- **与 CoT 的关系**：单纯 CoT 只能执行推理轨迹（算术、常识推理），**因缺乏与外部世界接触/无法更新知识会导致幻觉**；**ReAct + CoT 结合**能让模型**同时使用内部知识和获取到的外部信息**，给出更可靠实际的回应，并提高可解释性与可信度。

> [!note] LangChain 的封装价值
> LangChain 通过 **Agent 类**把 ReAct 框架完美封装实现，赋予大模型极大的**自主性（Autonomy）**：大模型从"仅能用内部知识聊天的 Bot"，飞升为"**有手有脚能使用工具的智能代理**"。ReAct 会提示 LLM 为任务生成推理轨迹和操作，使代理能**系统地执行动态推理来创建、维护、调整操作计划**，同时支持与外部环境（Google 搜索、Wikipedia）交互。

#### 11.4 通过代理实现 ReAct 框架

- 最常用代理类型：**`ZERO_SHOT_REACT_DESCRIPTION`**。
- 示例任务：找到玫瑰的当前市场价格，然后计算**加价 15%** 后的新价格。
- 前置准备：在 **serpapi.com** 注册账号并拿到 `SERPAPI_API_KEY`，这就是提供给大模型的 **Google 搜索工具**。

```python
from langchain.agents import load_tools, initialize_agent, AgentType
llm = OpenAI(temperature=0)
tools = load_tools(["serpapi", "llm-math"], llm=llm)
agent = initialize_agent(tools, llm, agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION, verbose=True)
agent.run("目前市场上玫瑰花的平均价格是多少？如果我在此基础上加价15%卖出，应该如何定价？")
```

**ReAct 链路环节表**（对照日志巩固）：

| 环节 | 输出形式 | 说明 |
| --- | --- | --- |
| **Thought** | 模型的思考 | 判断"我需不需要工具、用哪个" |
| **Action** | 工具名 | 如 `Search`、`Calculator` |
| **Action Input** | 工具入参 | 如 `"rose market price"`、`80.16*1.15` |
| **Observation** | 工具返回结果 | 来自外部世界的事实 |
| …循环… | | 直到模型判断问题已解决 |
| **Final Answer** | 最终答案 | 结束循环 |

#### 11.5 总结时刻

- 推理阶段：模型**观察当前环境和状态**并生成推理轨迹 → 能诱导、跟踪、更新操作计划，甚至处理异常。
- 行动阶段：模型采取下一步行动——**与外部源（知识库/环境）交互收集信息**，或**给出最终答案**。

### 第 12 章 代理（中）：AgentExecutor 究竟是怎样驱动模型和工具完成任务的？

> [!abstract] 本章是全书的"深挖源码"章
> 用 Debug 一步步跟到 `AgentExecutor._take_next_step`，看清 Thought → Action → Observation 的循环如何被驱动。

#### 12.1 代理与链的根本差异

| | 链（Chain） | 代理（Agent） |
| --- | --- | --- |
| 操作序列 | **硬编码在代码中** | 由**语言模型作为推理引擎**决定要采取哪些操作及顺序 |
| 灵活性 | 固定 | 自主 |

> [!note] LangChain 的核心理念
> **操作的序列并非硬编码在代码中，而是使用语言模型（如 GPT-3 / GPT-4）来选择执行的操作序列。**

#### 12.2 Agent 的关键组件

| 组件 | 说明 |
| --- | --- |
| **代理 Agent** | **决定下一步执行什么操作**。由**语言模型 + 提示**驱动。提示可能包含：① 代理的**性格**（分配角色）；② 任务的**背景**；③ 激发更好推理能力的**提示策略**（如 ReAct）。LangChain 中有多种类型 |
| **工具 Tools** | 代理调用的函数。两个关键考虑：① 让代理**能访问到正确的工具**；② **以最有帮助的方式描述这些工具**。没给正确工具 → 无法完成任务；描述不当 → 代理不知道怎么用 |
| **工具包 Toolkits** | 一组**为完成特定目标而彼此相关**的工具，每个工具包含多个工具。例：Office365 工具包含连接 Outlook、读取邮件列表、发送邮件等 |
| **代理执行器 AgentExecutor** | 代理的**运行环境**：调用代理并执行其选择的操作。负责处理多种复杂情况：① 代理选了不存在的工具；② 工具出错；③ 代理产生了无法解析成工具调用的输出；④ 代理决策与工具调用的**观察和日志记录** |

#### 12.3 深挖 AgentExecutor 的运行机制

两个待解问题：
1. 代理每次给大模型的**具体提示**长什么样——让模型能给出下一步行动指南的**秘密**何在？
2. AgentExecutor 如何按 ReAct 框架调用模型、接收输出、据此调用工具，再根据工具返回结果**生成新的提示**？

#### 12.4 开始 Debug

- 在 `agent.run` 语句打断点，用 **"Step Into"** 深入几层 LangChain 内部代码，直到进入 `agent.py` 中 `AgentExecutor` 类的内部方法 **`_take_next_step`**。
- 该方法掌控下一步计划，内部调用 **`self.agent.plan`**——这是计划开始之处。

> [!warning] 环境坑（原文明确提示）
> 使用 **VS Code** 时，必须把 `launch.json` 的 **`justMyCode` 设为 `false`**，否则无法 debug LangChain 包中的代码。

##### 12.4.1 第一轮思考：模型决定搜索

1. 深入 `self.agent.plan` → 来到行为链条第一步 **Plan**：输入问题被传给 **`llm_chain`**，接收 `llm_chain` 调用大模型的返回结果。
2. **秘密在 `LLMChain.generate` 方法中**——那里可以看到提示的具体内容（即 ReAct 提示词：角色、可用工具列表与描述、格式要求 `Thought/Action/Action Input/Observation`、以及 `Thought:` 这个**输出指示器**）。

> [!note] 提示词的作用
> 这段提示词就是 Agent 能驱动大模型进行"思考 → 行动 → 观察结果 → 再思考 → 再行动 → 再观察"循环的**核心秘密**。有了它，模型就不停思考、行动，**直到判断问题已解决、给出最终答案、跳出循环**。

3. 模型返回：知道自己现有知识解决不了，**下一步行动是选择工具箱中的搜索工具**（命令行输出第一步计划：调用搜索工具）。
4. Plan 部分结束 → 进入 `_take_next_step` 的**工具调用部分**：模型返回 `Action: Search`，**OutputParse 解析**该结果后 LangChain 明确知道要调用 `Search` 工具 → 调用完成得到本次工具调用的 **Observation**。
5. 下一步：**再次调用大模型**，形成新的 Thought，看任务是否完成或仍需调用工具（新工具或再次调用同一工具）。

##### 12.4.2 第二轮思考：模型决定计算

1. 任务未完成 → 重新进入 Plan 环节。
2. LangChain 的 LLM Chain **根据目前的 input（即历史对话记录）生成新的提示**——提示逐轮变长，是把历史拼进 prompt 的实例。
3. 模型输出：**"我需要计算新的 Price，在搜索结果的基础上加价 15%"**，确定 `Action` 为**计算器**，输入指令为 **`80.16*1.15`**。
4. AgentExecutor 调用第二个工具 **`LLMMath`** 开始计算。
5. 该数学工具**也是调用 LLM**（内部用 LLMChain，按 Python 代码进行计算），`final_answer` 已算好 → `BaseTool` 返回 Observation。

##### 12.4.3 第三轮思考：模型完成任务

1. Executor 的 Plan 把新结果再传给大模型；**每一轮提示都跟随模型的思维链条逐步递进、环环相扣**。
2. 模型输出中出现 **"I now know the final answer."** → 说明模型意识到任务已完成。
3. `AgentExecutor.plan` 返回 **`AgentFinish` 实例**（而非 `AgentAction`），表示内部逻辑判断任务完成，思考与行动的循环结束。

> [!warning] 易错点
> 循环终止条件是 **plan 返回 `AgentFinish`**（而不是"工具调用次数用尽"）。当然 AgentExecutor 也有 `max_iterations` / `max_execution_time` 之类的兜底，超限时抛异常——不要把"模型说完成了"当成唯一出口。

#### 12.5 总结时刻

- **AgentExecutor 这个类本身就是作为链（Chain）而存在**，同时为代理执行各种工具、完成任务：接收代理的计划，执行代理思考链路中每一步的行动。
- **最重要的方法：`_take_next_step`**，用于在"思考-行动-观察"循环中采取**单步行动**：

```text
_take_next_step:
  ├─ 1. 调用 agent.plan（LLMChain → 大模型）          → AgentAction 或 AgentFinish
  ├─ 2. 查找 agent 选择的工具
  ├─ 3. 用选定的工具执行该计划（把输入传给工具）        → Observation
  └─ 4. 回到 1，直到输出是 AgentFinish 类型，循环结束
```

### 第 13 章 代理（下）：结构化工具对话、Self-Ask with Search 以及 Plan and execute 代理

#### 13.1 什么是结构化工具

**演进脉络**（理解"为什么会有结构化工具"）：

| 时间 | 阶段 | 工具使用限制 |
| --- | --- | --- |
| **2022 年 11 月** | LangChain 第一个版本，基于 **ReAct 论文**构建 | 代理每轮只能生成两部分：① 工具名称；② 输入工具的内容。**每轮只允许使用一个工具，输入内容只能是一个简单字符串**（刻意简化以保证稳定） |
| **2023 年初** | 引入"**多操作**"代理框架 | 允许代理计划执行**多个操作** |
| 在此基础上 | 推出**结构化工具对话代理** | 允许**更复杂、多方位**的交互：可调用"结构化工具箱"中的**一系列复杂工具**，组合调用多个工具，完成**批次相关的任务集合** |

- **驱动因素**：gpt-3.5-turbo / GPT-4 等模型推理能力增强，为代理提供更高**稳定性和可行性**，LangChain 因此放宽工具使用限制。
- **启用方式**：指定 `AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION`。

**结构化工具示例**：

| 工具集 | 能力 |
| --- | --- |
| **文件管理工具集** | 支持所有文件系统操作：写入、搜索、移动、复制、列目录、查找 |
| **Web 浏览器工具集** | 官方 **PlayWright 浏览器工具包**：访问网站、点击、提交表单、查询数据 |

#### 13.2 什么是 Playwright

- **定义**：开源的**自动化框架**，可模拟真实用户操作网页，帮助开发者和测试者自动化网页交互和测试。

```bash
pip install playwright        # 只装包还不够！
playwright install            # 还必须安装浏览器（三种常用浏览器）
```

> [!warning] 易错点
> 只 `pip install playwright` 就使用会报错——**必须再执行 `playwright install`** 安装浏览器二进制。这是最常见的安装坑。

```python
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto("https://example.com")
    print(page.title())
    browser.close()
```

#### 13.3 使用结构化工具对话代理

```python
from langchain.agents.agent_toolkits import PlayWrightBrowserToolkit
from langchain.tools.playwright.utils import create_async_playwright_browser
async_browser = create_async_playwright_browser()
toolkit = PlayWrightBrowserToolkit.from_browser(async_browser=async_browser)
tools = toolkit.get_tools()
agent = initialize_agent(tools, llm,
    agent=AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION, verbose=True)
```

- `PlayWrightBrowserToolkit` 是 LangChain 基于 `PlayWrightBrowser` 包封装的**工具箱**，**继承自 `BaseToolkit` 类**，为 PlayWright 浏览器提供一系列交互工具，可在**同步或异步**模式下操作。
- **任务**：询问"网页 `python.langchain.com` 中有哪些标题目录？"

> [!note] 为什么这个任务必须用工具
> **ChatGPT 完成训练的那一年（2021 年 9 月），LangChain 还不存在**——大模型不可能包含该网页的内部信息，因此不可避免地需要通过 PlayWrightBrowser 工具来解决问题。

**三轮思考**：

| 轮次 | 使用的工具 | 说明 |
| --- | --- | --- |
| 第一轮 | `navigate_browser` | 先导航到目标网页 |
| 第二轮 | `get_elements` | 再取出页面元素（标题目录） |
| 第三轮 | — | 组合调用两种不同工具后，自主完成任务 |

#### 13.4 使用 Self-Ask with Search 代理

- 代理类型：**`SELF_ASK_WITH_SEARCH`**。
- **技巧**：利用 **"Follow-up Question（追问）" + "Intermediate Answer（中间答案）"** 辅助大模型寻找事实性问题的**过渡性答案**，从而引出最终答案。
- 工具：`SerpAPIWrapper`；模型：OpenAI。

**多跳问题（Multi-hop question）**：

| 要点 | 说明 |
| --- | --- |
| 定义 | 为得到最终答案，需要**多步推理或多次查询**；不能通过单一查询或信息源得到答案 |
| 结构 | 问题的答案**依赖于另一个子问题的答案**，而该子问题的答案可能又依赖另一个问题——像一连串的问题跳跃 |
| 例子 | "使用玫瑰作为国花的国家的首都是哪里?" → 先查"哪个国家以玫瑰为国花" → 再查"该国首都是哪里" → 伦敦 |

**为什么 Self-Ask 适合多跳问题**：通过大模型的**两次 follow-up 追问**，搜索工具给出**两个中间答案**，最后给出最终答案——伦敦。

#### 13.5 使用 Plan and execute 代理

- **思路**：先**计划**要做什么，然后**执行子任务**——受 **Plan-and-Solve 论文**启发。该提示由两部分组成：① 制定计划，把整个任务**划分为更小的子任务**；② **按计划执行**子任务。
- **独特之处**：计划与执行**不再由同一个代理完成**：

| 角色 | 承担者 | 职责 |
| --- | --- | --- |
| **Planner** | 一个大语言模型代理 | 负责**推理**，制定计划 |
| **Executor** | **另一个**大语言模型代理 | 负责**调用工具**，执行子任务 |

```bash
pip install langchain_experimental     # 该代理较新，隶属实验包
```

```python
from langchain_experimental.plan_and_execute import PlanAndExecute, load_agent_executor, load_chat_planner
planner = load_chat_planner(llm)          # 计划模型
executor = load_agent_executor(llm, tools, verbose=True)   # 执行模型（可以是不同模型）
agent = PlanAndExecute(planner=planner, executor=executor, verbose=True)
```

> [!warning] 易错点
> Plan-and-execute 属于 **`langchain_experimental`** 实验包（与第 16 章的 SQL 功能一样），**必须单独安装**，不在主包里。

#### 13.6 总结时刻

本章收尾给出两张表（**语料中仅保留表标题、未保留表内容**，如实标注）：① LangChain 中**常见的代理类型及介绍**；② 作者对 **LangChain 各组件的简明总结**。复习时建议对照源码 `langchain/agents/` 目录自行补全这两张表。

### 第 14 章 工具和工具箱：LangChain 中的 Tool 和 Toolkits 一览

#### 14.1 工具是代理的武器

> [!note] LangChain 强大的两个来源
> 第一是**大模型的推理能力**，第二是**工具的执行能力**。

**统一框架的工作方式**：

1. 每个功能都被**封装成一个工具**，每个工具有自己的输入、输出及处理方法；
2. 代理接到任务后，**根据任务类型和需求，通过大模型推理来选择合适的工具**（选择可基于工具性能、或处理特定任务的能力）；
3. 选定后把任务输入传给工具，工具处理并生成输出；
4. 该输出**又经过大模型推理**，可作为**其他工具的输入**，或作为**最终结果**返回给用户。

**价值**：延展大模型功能 → 提高系统**灵活性和可扩展性** → 简化开发者工作。

#### 14.2 如何加载工具

```python
from langchain.agents import load_tools
tools = load_tools(["arxiv", "serpapi", "llm-math"], llm=llm)
```

> [!warning] 易错点
> **某些工具（例如链、代理）需要 LLM 来初始化它们**——所以 `load_tools` 常要传 `llm=llm` 参数（如 `llm-math`），否则报初始化错误。

#### 14.3 LangChain 支持的工具一览

> [!info] 语料缺失标注
> 原文此处是一张**工具总表**（含工具名与描述），语料中只保留了标题、未保留表体。复习时请以 `langchain.agents.load_tools` 的官方工具清单为准。

#### 14.4 使用 arXiv 工具开发科研助理

**arXiv 背景**：提供免费访问的**预印本库**，供研究者在正式出版前上传和分享研究工作。成立于 **1991 年**，最初是物理学预印本数据库，后扩展到**数学、计算机科学、生物学、经济学**等多个领域。

- **预印本**：研究者完成但**尚未经过同行评议或正式出版**的论文。arXiv 允许上传预印本，使其他研究者在正式出版前即可查看、评论和使用 → **研究发现更快传播**。

**运行观察**：用 `ZERO_SHOT_REACT_DESCRIPTION` 代理调用 arXiv 工具时，即使指明了**论文 ID**，因为提示中告诉大模型"**对于 Arxiv 工具的输入总是以搜索的形式出现**"，Arxiv 仍根据关键词**搜索到 3 篇相关论文**的信息；模型对信息总结后认为已完善，给出最终答案。

> [!warning] 易错点
> 工具描述（description）直接决定模型怎么用它：**把 arXiv 描述成"搜索工具"，模型就永远用搜索方式调用它**。这正是第 12 章所说"以最有帮助的方式描述工具"的反面教材。

#### 14.5 LangChain 中的工具箱一览

三种典型工具箱的能力：

| 工具箱 | 能做 |
| --- | --- |
| **Gmail 工具箱** | 检查邮件、删除垃圾邮件、撰写邮件草稿 |
| **Office365 工具箱** | 读写文档、总结文档、甚至做 PPT |
| **GitHub 工具箱** | 检查最新代码、Commit Changes、Merge Branches、自动回答 Issues 中的问题 |

#### 14.6 使用 Gmail 工具箱开发个人助理

**目标**：让 AI 应用访问 Gmail 邮箱，每天早晨检查一次"易速鲜花"客服有没有发信息。

##### 14.6.1 第一步：在 Google Cloud 中设置你的应用程序接口

按 Gmail API 官方配置链接完成（语料中未保留具体链接与步骤细节，如实标注）。

##### 14.6.2 第二步：根据密钥生成开发 Token

1. 安装相关包；
2. 下载密钥保存为 **`credentials.json`**，运行 Google 官方示例代码生成 **`token.json`**；
3. 示例代码给的是**读取权限 `gmail.readonly`**——若要编写或发送邮件，**需按需求调整权限**；
4. `token.json` 是有相关权限的**开发令牌**，在 LangChain 应用中需与密钥**一起使用**。

> [!warning] 易错点
> 权限是**最小够用**原则：`gmail.readonly` 只能读。要发邮件必须改 scope，且**改 scope 后要重新生成 token.json**（删除旧的再跑一次授权流程）。

##### 14.6.3 第三步：用 LangChain 框架开发 Gmail App

- 核心目的：连接 Gmail API 查询邮件，并通过 LangChain **Agent 框架智能化地调用 API**——**用语言而不是具体 API**与邮件互动。
- 首次运行会进行确认并要求登录 Gmail。

> [!info] 运行效果（原文）
> 助手回答："主人，看起来你没有收到'易速鲜花'的邮件耶，还需要我帮你做些什么吗？"；继续追问"那么谁给我发来了新邮件呢？"也能作答。

#### 14.7 总结时刻

| 价值 | 说明 |
| --- | --- |
| **集成多模型和多策略** | 多个模型/策略在统一框架下工作（arXiv 工具可与 NLP 查询工具、数据库查询工具组成集成系统），**不必为每个任务单独写代码** |
| **更易于交互和维护** | Agent/Tool 抽象让关注点**从底层实现细节转向高层应用逻辑**；LangChain 封装了模型加载、输入输出处理、工具调度等底层任务 |
| **适应性** | 架构允许轻松**添加或替换**工具/模型，易适应新需求 |
| **可解释性** | 对话历史与**工具选择记录**可帮助理解系统为何做出某些决策 |

### 第 15 章 检索增强生成：通过 RAG 助力鲜花运营

> [!abstract] 本章定位
> 第 2 章的 Doc-QA 是"最小可用 RAG"，本章是**RAG 工程化的完整展开**：文档加载 → 文本转换 → 嵌入 → 存储 → 检索 → 索引管理。

#### 15.1 什么是 RAG

**RAG = Retrieval-Augmented Generation（检索增强生成）**：结合检索和生成的能力，为文本序列生成任务**引入外部知识**；把传统语言生成模型与大规模外部知识库结合，使模型生成响应时可以**动态地从知识库中检索相关信息**。

**工作原理三步**：

| 步骤 | 内容 |
| --- | --- |
| ① **检索** | 对给定输入（问题），用检索系统从大型文档集合中查找相关文档/段落；通常基于**密集向量搜索**（如 ChromaDB、Faiss） |
| ② **上下文编码** | 把找到的相关文档/段落与原始输入**一起编码** |
| ③ **生成** | 用编码后的上下文信息生成输出（由大模型完成） |

> [!note] 关键特点
> RAG **不仅仅依赖训练数据中的信息**，还能从大型外部知识库检索信息 → **特别适合处理训练数据中未出现的问题**。

#### 15.2 文档加载

- RAG 第一步。LangChain 提供**多种文档加载器**加载各类文档（**HTML、PDF、代码**），并与该领域主要提供商 **Airbyte** 和 **Unstructured.IO** 集成。

#### 15.3 文本转换

- 最常见的文本转换：把**长文档分割成更小的块**（片/节点），以**适合模型的上下文窗口**。
- LangChain 有许多内置文档转换器，可**拆分、组合、过滤**等。

#### 15.4 文本分割器

> [!warning] 易错点（常被忽略）
> 文本分割**质量会影响检索结果质量**。理想情况下，我们希望**把语义相关的文本片段保留在一起**。

**工作原理三步**：

1. 将文本分成小的、**具有语义意义**的块（通常是句子）；
2. 开始把这些小块**组合成更大的块**，直到达到一定大小；
3. 一旦达到该大小，一个块形成，开始创建新块——**新块与刚生成的块要有一些重叠，以保持块之间的上下文**（即 `chunk_overlap`）。

**可调的三个维度**：① 文本如何分割；② **块的大小**；③ **块之间重叠文本的长度**。

**实践中的考量因素**：

| 因素 | 结论 |
| --- | --- |
| **LLM 的上下文窗口限制** | `GPT-3.5-turbo` 上下文窗口 **4096 tokens**（输入 + 输出总和不能超 4096）。可预留 **约 2000 tokens 作为输入提示**，留 **约 2000 tokens 作为返回消息**。若提取 **5 个相关信息块**，则**每片不应超过 400 tokens** |
| **任务类型——细致查看** | 用**较小**分块：拼写检查、语法检查、文本分析；垃圾邮件识别、查剽窃、情感分析；SEO/主题建模的关键字提取 |
| **任务类型——全面了解** | 用**较大**分块：机器翻译、文本摘要、问答；自然语言推理；创意写作 |
| **文本性质** | 结构强（代码、HTML）→ 较大块；结构弱（小说、新闻）→ 较小块 |

> [!tip] 调参建议
> 反复试验**不同块大小**与**重叠窗口大小**，找到最适合特定问题的方案——没有普适最优值。

#### 15.5 其他形式的文本转换

| 转换 | 工具 | 作用 |
| --- | --- | --- |
| **过滤冗余文档** | `EmbeddingsRedundantFilter` | 识别相似文档并过滤掉冗余信息（多份高度相似/几乎相同的文档 → 删除多余副本），**节省存储并提高检索效率** |
| **翻译文档** | `doctran` | 把文档从一种语言翻译成另一种 |
| **提取元数据** | `doctran` | 从文档内容提取关键信息（日期、作者、关键字等）存为**元数据**，便于管理、分类、检索 |
| **转换对话格式** | `doctran` | 把对话式内容转化为 **Q/A 格式**，便于提取查询（适合访谈、对话等交互式内容） |

#### 15.6 文本嵌入

- 文本块形成后，通过 LLM 做**嵌入（Embeddings）**，把文本转换为数值表示，使计算机更易处理和比较文本。可选：**OpenAI、Cohere、Hugging Face** 都有嵌入模型。
- Embeddings 创建一段文本的**向量表示**，让我们能在**向量空间中思考文本**，执行**语义搜索**——在向量空间中查找最相似的文本片段。

**`Embeddings` 类的两个方法**（为什么分成两个？）：

| 方法 | 输入 | 用途 |
| --- | --- | --- |
| `embed_documents` | **多个文本** | 为**文档**创建嵌入（一次性把多个文档转成向量） |
| `embed_query` | **一个文本** | 为**查询**创建嵌入（通常是用户的搜索查询） |

> [!warning] 易错点
> **为什么要分两个方法？** 因为**一些嵌入提供者对文档和查询使用的是不同的嵌入方法**。文档是"被搜索的内容"，查询是"实际的搜索请求"，两者性质与目的不同，需要不同处理或优化（典型如不对称语义检索模型）。**不要图省事用 `embed_documents` 去嵌查询**。

#### 15.7 存储嵌入

**动机**：计算嵌入**耗时**，可以把计算出的嵌入**存储或临时缓存**，下次直接读取。

##### 15.7.1 缓存存储

- **`CacheBackedEmbeddings`** 是支持缓存的嵌入**包装器**，把嵌入缓存在**键值存储**中：对文本做**哈希处理**，用该哈希值作为缓存的键。
- 初始化主要用 **`from_bytes_store`**，参数：

| 参数 | 说明 |
| --- | --- |
| `underlying_embedder` | 实际计算嵌入的嵌入器 |
| `document_embedding_cache` | 用于存储文档嵌入的缓存 |
| `namespace`（可选） | 文档缓存的命名空间，**避免与其他缓存冲突** |

**三种缓存策略对比**：

| 策略 | 说明 | 适用 |
| --- | --- | --- |
| **`InMemoryStore`** | 内存中缓存 | **单元测试或原型设计**；若需长期存储请勿使用 |
| **`LocalFileStore`** | 本地文件系统存储 | 不想依赖外部数据库/存储方案 |
| **`RedisStore`** | Redis 中缓存 | 需要**高速且可扩展**的缓存方案 |

```python
from langchain.embeddings import CacheBackedEmbeddings
from langchain.storage import InMemoryStore        # 或 LocalFileStore / RedisStore
store = InMemoryStore()
cached_embedder = CacheBackedEmbeddings.from_bytes_store(
    underlying_embedder, store, namespace=underlying_embedder.model)
```

##### 15.7.2 向量数据库（向量存储）

更常见的方式是用**向量数据库（Vector Store）**保存。LangChain 支持很多种，开源与商用皆有：**Elasticsearch、Faiss、Chroma、Qdrant** 等。

#### 15.8 数据检索

**Retriever（检索器）**是数据检索模块的**核心入口**：通过**非结构化查询**返回相关文档。

##### 15.8.1 向量存储检索器

- 最常见，主要支持**向量检索**（LangChain 也有支持其他存储格式的检索器）。

```python
from langchain.indexes import VectorstoreIndexCreator
index = VectorstoreIndexCreator().from_loaders([loader])
result = index.query("玫瑰花的价格是多少？")
```

- **为什么这么简单**：`VectorstoreIndexCreator` 内部**封装了 `vectorstore`、`embedding`、`text_splitter`，甚至 `document loader`**（用 `from_documents` 时）——相当于第 2 课一系列工具的整合。也可以**显式指定**这三者，换成别的向量数据库或 Embedding 模型。
- **`index.query()` 的秘密**：源码中 `VectorStoreIndexWrapper.query` 方法被调用时，**`RetrievalQA` 链被启动**以完成检索。
- 向量存储检索器是向量存储类的**轻量级包装器**，使其符合检索器接口；它使用向量存储中的搜索方法（如**相似性搜索**和 **MMR**）来查询文本。

##### 15.8.2 各种类型的检索器

> [!info] 语料缺失标注
> 原文在此列出 LangChain 提供的**其他种类检索工具清单**，语料只保留标题未保留表体。除向量存储检索器外，实际还包括 MMR、相似度阈值、SVM、TF-IDF、BM25、多查询、上下文压缩等检索器——请以官方文档为准。

#### 15.9 索引

- **索引**是一种高效管理和定位文档信息的方法，确保**每个文档具有唯一标识**并便于检索。
- **索引 API 的四大优势**：

| 优势 | 说明 |
| --- | --- |
| **避免重复内容** | 确保向量存储中没有冗余数据 |
| **只更新更改的内容** | 检测哪些内容已更新，避免不必要的重写 |
| **省时省钱** | 不对未更改内容重新计算嵌入，减少计算资源消耗 |
| **优化搜索结果** | 减少重复和不相关数据，提高搜索准确性 |

- **记录管理器 `RecordManager`**：跟踪哪些文档已被写入向量存储。
- 索引时对每个文档做**哈希**处理，确保唯一标识；**该哈希不仅基于文档内容，还考虑文档的元数据**。
- **记录管理器保存的三类信息**：

| 信息 | 说明 |
| --- | --- |
| **文档哈希** | 基于文档内容和元数据计算的唯一标识 |
| **写入时间** | 文档何时被添加到向量存储 |
| **源 ID** | 元数据字段，表示文档的**原始来源** |

> [!note] 设计价值
> 即使文档经历**多次转换或处理**，也能精确跟踪其状态和来源，确保文档数据被正确管理和索引。

#### 15.10 总结时刻

通过 RAG 存储和搜索非结构化数据的最常见方法：**给非结构化数据做嵌入并存储嵌入向量 → 查询时给查询文本也做嵌入 → 检索与嵌入查询"最相似"的嵌入向量**。[[向量数据库]]负责存储嵌入数据并为你执行向量搜索。

### 第 16 章 连接数据库：通过链和代理查询鲜花信息

#### 16.1 新的数据库查询范式

- 范式：**以 LLM 为驱动引擎**，从**自然语言的（模糊）询问**，到**自然语言的查询结果输出**。
- 价值：用户**不需要知道数据库结构，也不需要会写 SQL**，只需用自然语言提问即可得到答案。

#### 16.2 实战案例背景信息

所有业务数据存在数据库里，目标是通过自然语言为销售的每种鲜花数据创建各种查询。

#### 16.3 创建数据库表

- 使用 **Python 内置的 `sqlite3`** 库（安装 Python 时已包含，无需额外安装）创建存储"易速鲜花"业务数据的表。

#### 16.4 用 Chain 查询数据库

```bash
pip install langchain-experimental     # 数据库查询功能较新，处于实验阶段
```

```python
from langchain_experimental.sql import SQLDatabaseChain
db = SQLDatabase.from_uri("sqlite:///FlowerShop.db")
llm = OpenAI(temperature=0, verbose=True)
db_chain = SQLDatabaseChain.from_llm(llm, db, verbose=True)
print(db_chain.run("有多少种不同的鲜花？"))
```

- `SQLDatabaseChain` 调用大模型，**完美完成从自然语言（输入）到自然语言（输出）的新型 SQL 查询**。

#### 16.5 用 Agent 查询数据库

相比 `SQLDatabaseChain`，**SQL 代理的两个优点**：

1. 可以根据**数据库的架构以及数据库的内容**回答问题（例如它会**检索特定表的描述**）；
2. **具有纠错能力**——执行生成的查询遇到错误时，能捕获该错误，然后**正确地重新生成并执行新的查询**。

```python
from langchain.agents import create_sql_agent
from langchain.agents.agent_toolkits import SQLDatabaseToolkit
from langchain.agents import AgentType
agent_executor = create_sql_agent(
    llm=OpenAI(temperature=0), toolkit=SQLDatabaseToolkit(db=db, llm=OpenAI(temperature=0)),
    verbose=True, agent_type=AgentType.ZERO_SHOT_REACT_DESCRIPTION)
```

**`SQLDatabaseToolkit` 包含的工具**：

| 工具 | 作用 |
| --- | --- |
| 创建并执行查询 | 生成 SQL 并执行 |
| 检查查询语法 | 语法校验 |
| 检索数据表的描述 | 读取 schema |

> [!note] 行为差异（Chain vs Agent）
> 与 Chain 直接生成 SQL 不同，**代理会使用 ReAct 风格的提示**：先思考 → 确定第一个 action 是 `sql_db_list_tables` → 观察返回的表 → 再思考 → 下一个 action 是 `sql_db_schema` → 逐层前进，直到得到答案。

### 第 17 章 回调函数：在 AI 应用中引入异步通信机制

#### 17.1 LangChain 中的 Callback 处理器

- **Callback 机制**允许在应用程序的**不同阶段**进行自定义操作（**日志记录、监控、数据流处理**），通过 **`CallbackHandler`** 实现。
- 回调处理器是实现 `CallbackHandler` 接口的对象，**为每类可监控事件提供一个方法**；事件触发时，**`CallbackManager`** 在这些处理器上调用适当方法。
- **`BaseCallbackHandler`** 是最基本的回调处理器，可继承它创建自己的处理器，包含如 **`on_llm_start` / `on_chat`（LLM 开始运行时调用）**、**`on_llm_error`（LLM 出错时调用）** 等方法。
- **内置处理器**：`StdOutCallbackHandler`（所有事件记录到**标准输出**）、`FileCallbackHandler`（所有日志写入**指定文件**）。

#### 17.2 在组件中使用回调处理器

各个组件（**Chains、Models、Tools、Agents**）都提供**两种回调设置方式**：

| 类型 | 时机 | 适用 |
| --- | --- | --- |
| **构造函数回调** | 初始化时传入 | 希望**整个链的所有请求**都记录日志 |
| **请求回调** | 单独请求时传入 | 只在**某个特定请求**中使用回调 |

```python
from langchain.callbacks import FileCallbackHandler
from loguru import logger
logfile = "output.log"
logger.add(logfile, colorize=True, enqueue=True)
handler = FileCallbackHandler(logfile)
llm = ChatOpenAI(temperature=0)
chain = LLMChain(llm=llm, prompt=prompt, callbacks=[handler], verbose=True)
```

> [!note] 重要等价关系
> 初始化 `LLMChain` 时指定的 **`verbose` 参数，就等同于把一个输出到控制台的回调处理器添加到你的对象中**——调试时非常有用。

#### 17.3 自定义回调函数

- **`MyFlowerShopSyncHandler`（同步）**：每当新的 Token 生成时，简单地打印正在获取的鲜花数据。
- **`MyFlowerShopAsyncHandler`（异步）**：客服开始提供鲜花建议时**模拟数据的异步获取**；建议完成后**模拟结束操作**（如向客户致谢）。

**异步的三个关键点**：

| 概念 | 说明 |
| --- | --- |
| **模拟延时** | 用 `await asyncio.sleep(0.5)` 模拟其他请求异步获取花卉信息；执行到 `await` 时当前 `on_llm_start` **"暂停"，释放控制权回到事件循环**，其他异步任务（其他客户请求）得以在 sleep 期间被处理 |
| **回调机制** | `ChatOpenAI` 处理每个新 Token 时调用 **`on_llm_new_token`**——这是同步回调，立即输出；而开始和结束的异步回调 `on_llm_start` / `on_llm_end` 各有一个 `await asyncio.sleep(0.5)` 的延时 |
| **事件循环** | Python `asyncio` 提供事件循环，允许多个异步任务**并发**运行；虽然看起来操作顺序发生，但在 `await` 暂停期间其他并发任务可以运行 |

#### 17.4 用 get_openai_callback 构造令牌计数器

- 用途：**监控大模型的会话消耗以及成本控制**（此前章节给出的"各种记忆机制对 Token 的消耗数量估算"即由此而来）。

```python
from langchain.callbacks import get_openai_callback
with get_openai_callback() as cb:
    response = llm("我姐姐喜欢什么颜色的花？")
    print(f"Total Tokens: {cb.total_tokens}")
    print(f"Prompt Tokens: {cb.prompt_tokens}")
    print(f"Completion Tokens: {cb.completion_tokens}")
    print(f"Total Cost (USD): ${cb.total_cost}")
```

> [!note] 上下文管理器机制
> **进入**上下文时，它通过监听器**跟踪 Token 使用**；**退出**时**清理监听器并提供 Token 总数**。它充当回调机制，允许在特定事件发生时执行特定操作或收集特定信息。

**并发场景下的计数**：

```python
async def additional_interactions():
    async with get_openai_callback() as cb:
        await asyncio.gather(
            *[llm.agenerate(["我姐姐喜欢什么颜色的花？"]) for _ in range(3)]
        )
    print(cb)

asyncio.run(additional_interactions())
```

| 语法 | 含义 |
| --- | --- |
| `async def` | 定义异步函数，内部可用 `await` 挂起执行，让其他异步任务继续 |
| `await asyncio.gather(...)` | **并发**运行多个异步任务，等待全部完成后继续 |
| `*[... for _ in range(3)]` | 列表解析生成 **3 个 `llm.agenerate(...)` 异步调用**，再解包传给 gather |

> [!warning] 易错点
> 并发 ≠ 并行。这 3 个 `agenerate` **几乎同时启动**并在各自完成时返回；**即使其中一个耗时更长，其他也不会被阻塞**。这是异步 I/O 的价值所在（I/O 密集的 LLM 调用场景收益最大）。

### 第 18 章 CAMEL：通过角色扮演脑暴一个鲜花营销方案

#### 18.1 出发点

大模型的成功在很大程度上依赖**用户输入来引导对话生成**。问题：**能否让 ChatGPT 自己生成这些引导文本？** CAMEL 采用基于**"角色扮演"**方式的大模型交互策略。

#### 18.2 CAMEL 交流式代理框架

- 论文：《**CAMEL: Communicative Agents for "Mind" Exploration of Large Scale Language Model Society**》。
- 名字来自五个英文词首字母：**沟通/交流（Communicative）、代理（Agents）、心智（Mind）、探索（Exploration）、LLM**。

| 概念 | 说明 |
| --- | --- |
| **交流式代理 Communicative Agents** | 可以与人类或其他代理交流的计算机程序（聊天机器人、智能助手等） |
| **角色扮演 role-playing** | 论文主要思路：允许交流代理**扮演不同角色**，模仿人类行为、**理解人类意图**并据此反应 |
| **启示式提示 inception prompting** | 通过给代理一系列提示或指示，使其理解应如何行动，从而更好地与人类交流并完成合作任务 |

- **核心创新点**：通过**角色扮演 + 启示式提示**的框架来引导代理的交流过程；旨在**促进交流代理之间的自主合作**，并为其"**认知**"过程提供洞察，同时保持与**人类意图的一致性**。

#### 18.3 股票交易场景设计

##### 18.3.1 场景和角色设置

| 角色 | 职责 |
| --- | --- |
| **人类用户角色** | 提供要实现的**想法**（如"为股票市场开发一个交易机器人"）。人类可能不知道如何实现，但**可以指定可能实现该想法的角色**（Python 程序员、股票交易员） |
| **任务指定代理 Task Specifier Agent** | 根据输入的想法为 AI 助手和 AI 用户**确定一个具体的任务**；因为人类想法可能模糊，由它提供**详细描述**使想法**具体化** |

- **描述示例**：开发一个具有**情感分析能力**的交易机器人，可监控社交媒体平台上特定股票的正面/负面评论，并根据情感分析结果执行交易。
- **为什么要引入任务指定代理**：对话代理通常需要**具体任务提示**才能完成任务，而**对非领域专家来说创建这样的提示是具有挑战性或耗时的**。
- **AI 角色**：① 以 **Python 程序员**为身份的 **AI 助手代理**；② 以 **股票交易员**为身份的 **AI 用户代理**。
- **分工**：**AI 用户 = 任务规划者**（发出以完成任务为导向的指令）；**AI 助手 = 任务执行者**（遵循指令并提供具体解决方案，此处给出设计股票交易系统的具体 Python 代码）。
- 收到初步想法和角色分配后，二者通过**指令跟随**方式互相聊天，**多轮对话合作完成任务，直到 AI 用户确定任务已完成**。

##### 18.3.2 提示模板设计

- CAMEL 的 Prompt Engineering **只在角色扮演的初始阶段进行**，主要用于**明确任务和分配角色**；会话开始后 AI 助手与 AI 用户会**自动地相互给出提示，直到对话结束**——这就是 **Inception Prompting**。
- **三种提示类型**：任务明确提示、AI 助手提示、AI 用户提示。

| 模板 | 关注点 |
| --- | --- |
| **AI Society** | AI 助手在**多种不同角色**中的表现：会计师、演员、设计师、医生、工程师等；用户角色也有博主、厨师、游戏玩家、音乐家等。用于研究 AI 助手如何**与不同角色用户合作**完成各种任务 |
| **AI Code** | 与**编程相关**的任务：涉及 Java、Python、JavaScript 等语言，以及会计、农业、生物学等领域。研究 AI 助手如何在特定语言和领域中帮助用户 |

##### 18.3.3 易速鲜花营销方案

###### 18.3.3.1 准备工作

导入 API 密钥和所需库。

###### 18.3.3.2 定义 CAMELAgent 类

核心类，用于**管理与语言模型的交互**：包含**初始化消息、更新消息、与模型交互**的方法。

###### 18.3.3.3 预设角色和任务提示

| 变量 | 值 | 职责 |
| --- | --- | --- |
| `assistant_role_name` | **"花店营销专员"** | 为花店老板（用户）提供关于营销活动的**建议和策略** |
| `user_role_name` | **"花店老板"** | 向营销专员提出**花店推广活动的需求或询问**，由营销专员答复 |

（还包括 `word_limit` 等每次讨论的**字数限制**设定。）

> [!note] 为什么这么设计
> 为每个聊天代理设定特定角色，使聊天**更有目的性和效率**，同时提供更真实的人类对话体验。

###### 18.3.3.4 任务指定代理

| 阶段 | 内容 |
| --- | --- |
| **Original task prompt** | 整理出一个夏季玫瑰之夜营销活动的策略。 |
| **Specified task prompt** | 为夏季玫瑰之夜**策划主题装饰，策划特价活动，制定广告推广方案，组织娱乐活动，联系合作伙伴提供赞助** |

→ 任务被**细化、明确化**。

###### 18.3.3.5 系统消息模板

定义系统消息模板，为 AI 助手和 AI 用户提供**初始提示**，确保它们在对话中的行为**有序且一致**；之后根据预设角色和任务提示生成系统消息。

###### 18.3.3.6 创建 Agent 实例

| 提示 | 目标与规则 |
| --- | --- |
| **`assistant_inception_prompt`** | 引导助手（营销专员）如何响应用户指示：明确角色与职责；**针对用户的每一个指示提供一个明确的解决方案**，且方案必须**具体、易于理解**；**只有在遇到物理、道德、法律的限制或自身能力限制时，才能拒绝**用户指示 |
| **`user_inception_prompt`** | 引导用户（花店老板）如何下达指示：**一次只给出一个指示**；必须清楚提供相关输入（如果有的话）；**给出指示的同时不能向助手提问** |

###### 18.3.3.7 头脑风暴开始

模拟助手与用户之间的**多轮对话**，直到达到**对话轮次上限**或**任务完成**。

#### 18.4 总结时刻

| 特点 | 说明 |
| --- | --- |
| **角色扮演** | 每个代理被赋予一个角色，且有**清晰的责任和行为准则** |
| **任务的具体化** | 增加把抽象任务**具体化**的步骤，帮助 AI 更清晰理解需求、更准确给出方案 |
| **初始提示的设定** | 初始化时提供**两条初始提示**（助手角色提示 + 用户角色提示），分别描述各自的行为准则与任务细节，为整个对话提供框架和指引 |
| **交互规范** | 明确的规则：一次只能给出一个指令、解决方案必须有详细解释、用 **"Solution: "** 开始输出解决方案等，以保持对话清晰高效 |

### 第 19 章 BabyAGI：自主代理的三驾马车

#### 19.1 代理的两大类

| 类型 | 说明 | 例子 |
| --- | --- | --- |
| **Simulation Agents（模拟代理）** | LangChain 把基于 **CAMEL 框架**的代理定义为模拟代理：在**模拟环境**中角色扮演，试图模拟特定场景或行为，**而不是在真实世界完成具体任务** | CAMEL |
| **Autonomous Agents（自治/自主代理）** | 设计初衷是**能独立执行任务并持续追求长期目标**；在 LangChain 的**代理、工具、记忆**组件支持下，**无需外部干预自主运行** | **AutoGPT、BabyAGI、HuggingGPT** |

#### 19.2 AutoGPT

- 由 **Toran Bruce Richards** 创建的开源自主 AI 代理，基于 OpenAI **GPT-4**。
- 功能：**自动链接多个任务**以实现用户设定的大目标；用户只需提供一个提示或一组自然语言指令，Auto-GPT 就通过**自动化多步提示过程**将目标分解为子任务。

**为什么吸引眼球**：

| 优点 | 说明 |
| --- | --- |
| 与互联网集成 | 提供**实时数据访问** |
| 自我提示 | **自我提示**（而非像 ChatGPT 那样需用户多次提示才能完善复杂任务），把活动分解为子任务并重复该过程直到达成目标 |
| 多模态 | 可处理**文本和图像**作为输入 |
| 技术细节 | 使用**短期记忆**管理保存上下文 |

> [!warning] 明确缺陷
> **Auto-GPT 没有长期记忆**。但作为开源项目，它展示了 **AI 的边界和自主行动能力**，凸显自主代理潜力，也验证了人类正朝向 **AGI（人工通用智能）**迈进；更成熟的版本理论上可启动与其他自主代理的交互，实现 AI 代理之间的对话。

#### 19.3 Baby AGI

- 可根据设定目标**生成、组织、确定优先级以及执行任务**。
- 技术栈：用 **OpenAI GPT-4** 理解和创建任务；**Pinecone 向量搜索**存储和检索任务结果、提供执行上下文；**LangChain 框架**进行决策。
- **与 ChatGPT 的本质区别**：不只是解释查询和提供响应，而是**根据目标生成任务列表 → 连续执行 → 根据先前任务的输出适应性地创建更多任务**。被誉为"**完全自主人工智能的起点**"。

**运行循环**：提出目标 → 形成任务列表 → **拉出优先级最高的第一个任务** → 用 OpenAI API 根据上下文把任务发给执行代理完成 → 完成后**存入内存（或 Pinecone 等向量数据库）** → **根据目标和上一个任务的结果创建新任务并确定优先级**。

**驱动任务的三个代理**：

| 代理 | 参数 | 职责 |
| --- | --- | --- |
| **执行代理 `execution_agent`** | 2 个：**目标、任务** | **系统的核心**，利用 OpenAI API 处理任务；向 API 发送提示，**以字符串形式返回任务结果** |
| **任务创建代理 `task_creation_agent`** | 4 个：**目标、上一个任务的结果、任务描述、当前任务列表** | 根据当前对象和先前任务结果**创建新任务**；API 以字符串返回新任务列表，函数再以**字典列表**返回（每个字典含任务名称） |
| **优先级设置代理 `prioritization_agent`** | 1 个：**当前任务的 ID** | 负责**任务列表的排序和优先级**；调用 API 重新确定优先级，返回**已重新优先排序为编号列表**的新任务列表 |

#### 19.4 HuggingGPT

**四阶段工作流**：

| 阶段 | 内容 |
| --- | --- |
| ① **任务规划** | LLM（如 ChatGPT）解析用户请求，**生成任务列表**，确定任务之间的**执行顺序和资源依赖关系** |
| ② **模型选择** | LLM 根据 **Hugging Face 上的专家模型描述**，为任务分配适当的模型 |
| ③ **任务执行** | 整合各个任务端点上的专家模型，**执行分配的任务** |
| ④ **响应生成** | LLM **整合专家的推断结果**，生成工作流摘要，给用户最终响应 |

- 价值：能根据用户请求**自动生成计划并使用外部模型**，整合**多模态感知能力**，处理多个复杂 AI 任务；且能**持续从任务特定的专家模型中吸收能力**，实现**可增长和可扩展**的 AI 能力。

> [!note] 三者共同点（本章结论）
> 尽管实现各有特点，自主类 AI 代理的**基本思想和流程非常类似**：关键是**利用 LLM 的推理能力生成任务 → 确定任务优先级 → 执行任务 → 实现目标**。

### 第 20 章 根据气候变化自动制定鲜花存储策略

> [!abstract] 本章是 BabyAGI 的 LangChain 简化实现
> 目标定义为"**分析北京市今天的气候情况，并提出鲜花储存策略**"。

#### 20.1 实现步骤

| 步骤 | 内容 |
| --- | --- |
| 1 | 初始化 **`OpenAIEmbeddings`** 作为嵌入模型，用 **Faiss** 作为向量数据库存储任务信息 |
| 2 | 定义**任务生成链**：基于给定条件创建新任务（可根据最后一个完成任务的结果生成新任务） |
| 3 | 定义**任务优先级链**：给定任务列表，返回**新的按优先级排序**的任务列表 |
| 4 | 定义**任务执行链**：执行具体任务并返回结果 |
| 5 | 定义功能函数：**`get_next_task`、`prioritize_tasks`、`_get_top_tasks`、`execute_task`** |
| 6 | 定义主类 **`BabyAGI`**：控制整个系统运行流程（添加任务、输出任务列表、执行任务等） |
| 7 | 主执行部分：定义目标 → 初始化并运行 BabyAGI |

#### 20.2 运行时结构

- 内容以**循环方式**组织：**TASK LIST（任务列表）→ NEXT TASK（下一个任务）→ TASK RESULT（任务结果）**。
- **每个任务结果都基于前一个任务的输出**。
- 随自主代理思考逐步深入，**子任务重点从"获取当前的天气数据"→"确定最佳的花朵储存策略"→"对策略的实际执行和调整"**。
- **6 轮循环**之后，在最终结果部分给出具体步骤和策略，确保花朵在最佳条件下储存。

> [!info] 作者的原话（保留其谨慎态度）
> "至于这个策略有多大用途，就仁者见仁智者见智了吧。"——复习时应把 BabyAGI 视为**架构演示**，而非可直接上生产的方案：它缺少成本约束、缺少终止条件保证、结果质量不稳定。

## 复习检查清单

1. LangChain 的两大特性与六大组件分别是什么？其中哪两个是"核心机制"？
2. 为什么默认 `pip install langchain` 之后还要单独装 `openai`、`chroma`、`qdrant-client`？
3. Text Model（如 `text-davinci-003`）与 Chat Model（如 `gpt-3.5-turbo`）在输入/输出格式上的**三处关键差异**是什么？
4. Chat 模型的三种 role 各自作用是什么？**最后一条消息必须是什么角色**，为什么？
5. `response.choices[0].text` 与 `response.choices[0].message.content` 分别对应哪类模型？
6. Doc-QA 五步管道（Loading → Splitting → Storage → Retrieval → Output）每一步用什么 LangChain 工具？
7. 欧氏距离与余弦相似度的区别？RAG 场景为什么推荐余弦相似度？
8. `RetrievalQA` 的两大组成部分是什么？为什么说"本地知识"对私有企业问答不可替代？
9. Model I/O 的 Format / Predict / Parse 三段分别对应 LangChain 的哪类组件？
10. 输出解析器为什么能让模型输出结构化内容？`{format_instructions}` 到底做了什么？
11. LangChain 三大类模型（LLM / Chat Model / Embedding Model）的输入输出各是什么？
12. 提示的四部分结构（指令 / 上下文 / 提示输入 / 输出指示器）中，"输出指示器"与"输出格式说明"有何不同？
13. Few-Shot / One-Shot / Zero-Shot 的起源与区别？GPT-3 那篇论文的题目是什么？
14. `FewShotPromptTemplate` 的四个构造要素是什么？为什么要用 `ExampleSelector`？
15. CoT 的两种用法（Few-Shot CoT / Zero-Shot CoT）如何激发推理？`temperature=0` 的作用是什么？
16. ToT 相比 CoT 增加了什么？它如何定义"思维步骤数"与"每步候选项数"？
17. 预训练 → 微调 → 量化三阶段各自解决什么问题？GGML 与 GPTQ 分别面向什么硬件？
18. 自定义 LLM 类**必须**实现哪个方法？哪个方法是可选的？
19. 输出解析器的两个必须方法是什么？可选的 `parse_with_prompt` 为什么是 Retry 解析器的关键？
20. 七类输出解析器各自的适用场景是什么？
21. `OutputFixingParser` 与 `RetryWithErrorOutputParser` 的定位、能力边界与选型依据是什么？
22. Pydantic 的四大特点是什么？`get_format_instructions()` 生成的内容本质是什么？
23. 链的五种调用方式（直接调用 / run / predict / apply / generate）有何区别？哪个返回 `LLMResult`？
24. `SequentialChain` 前后链靠什么对齐变量名？最容易报的错是什么？
25. `MultiPromptChain` 的三个关键元素是什么？默认链的作用是什么？
26. 路由模板中 `destination` 与 `next_inputs` 的含义？为什么必须允许 `DEFAULT`？
27. 四种 Memory 在"保存内容 / Token 增长 / 记忆保真度"上的对比？`max_token_limit=300` 与 `k=1` 分别属于哪种？
28. 为什么 `ConversationSummaryMemory` 在**短对话**下反而更费 Token？
29. `text-davinci-003` 与 `gpt-3.5-turbo` 的上下文窗口是多少 Token？
30. ReAct 框架中 Reasoning 与 Acting 各自包含什么？它如何改善可解释性？
31. Chain 与 Agent 的根本差异是什么（用"操作序列是否硬编码"来答）？
32. Agent 的四个关键组件是什么？`AgentExecutor` 负责处理哪四类复杂情况？
33. `_take_next_step` 的单步流程是什么？循环终止条件是什么（返回什么实例）？
34. Debug LangChain 包内代码时，VS Code 的 `launch.json` 要改哪个配置项？
35. 结构化工具对话代理对应的 `AgentType` 是什么？它相比早期工具使用放宽了什么？
36. Playwright 安装时的常见坑是什么？
37. 什么是多跳问题？`SELF_ASK_WITH_SEARCH` 用什么技巧解决它？
38. Plan-and-execute 代理的计划者与执行者是否可以是不同模型？它属于哪个包？
39. `load_tools` 为什么常常要传 `llm=llm`？
40. RAG 三步工作原理是什么？为什么它特别适合"训练数据中未出现的问题"？
41. 文本分割器如何保证块之间的上下文？块大小选择的两个考量因素是什么？
42. 已知 `GPT-3.5-turbo` 上下文 4096 tokens，预留 2000 输入 + 2000 输出，若提取 5 个块，每片上限是多少 token？
43. `embed_documents` 与 `embed_query` 为什么要分成两个方法？
44. `CacheBackedEmbeddings.from_bytes_store` 的三个参数是什么？三种缓存策略各自适用什么场景？
45. `RecordManager` 保存的三种信息是什么？哈希基于什么计算？
46. SQL 代理相比 `SQLDatabaseChain` 的两个优点是什么？`SQLDatabaseToolkit` 含哪些工具？
47. 回调的两种设置方式（构造函数回调 / 请求回调）分别适用什么场景？`verbose=True` 等价于什么？
48. `get_openai_callback` 作为上下文管理器，进入和退出时各做什么？
49. `asyncio.gather` 的作用是什么？异步回调在 `await` 时发生了什么？
50. CAMEL 的五个字母分别代表什么？三个核心概念（交流式代理 / 角色扮演 / 启示式提示）各是什么？
51. CAMEL 的 Task Specifier Agent 解决什么问题？AI 用户与 AI 助手谁是规划者、谁是执行者？
52. Simulation Agents 与 Autonomous Agents 的区别？AutoGPT 的明确缺陷是什么？
53. BabyAGI 的三个代理及其参数个数是什么？结果存在哪里？
54. HuggingGPT 的四个阶段是什么？
55. 为什么作者提醒"BabyAGI 生成的鲜花存储策略用途见仁见智"？

## 相关笔记

- [[LangChain]]
- **Model I/O**
- **Prompt Engineering**
- **Chain**
- **Memory**
- [[Agent]]
- [[ReAct]]
- [[RAG]]
- [[嵌入|Embedding]]
- **Vector Store**
- **OutputParser**
- **HuggingFace**
- **Callbacks**
- **Multi-Agent**
- [[微调|Fine-tuning]]
- [[量化|Quantization]]
- **Tokenizer**
- **SQLite**

> [!info] 语料缺失与诚实标注清单
> 1. 原文"安装 LangChain"提到两种引入大多数依赖的安装方法，但**未给出具体命令**（语料缺失）。
> 2. HuggingFace Pipeline 章节说"简单介绍一下代码中使用到的 transformers pipeline 配置参数"，但**参数清单未保留**在语料中。
> 3. 第 13 章（代理下）总结时刻的两张表（常见代理类型、LangChain 各组件总结）、第 14 章"LangChain 支持的工具一览"、第 15 章"各种类型的检索器"——**语料仅保留标题，未保留表体**，复习时请以官方文档/源码为准。
> 4. 原文的**大量代码清单、模型输出示例、以及各章节的配图**（框架图、管道图、词向量对比图、GPT-3 论文 FewShot 翻译示例图等）**未在语料中保留**，本笔记已用结构化文字还原其结论，但具体代码细节需回看原书。
> 5. 源文件未提供页码信息，`pages` 字段为估算/未标注；`source_chars` 来自任务清单（69817）。
> 6. 版本相关提示：本书基于 **LangChain 0.0.x（2023 年）**，如 `langchain.llms.OpenAI`、`langchain.chat_models.ChatOpenAI` 等导入路径在后续版本中已迁移至 `langchain_openai` / `langchain_core`，复习代码时需注意版本差异。


