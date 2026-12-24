---
title: "Mastering LangChain: A Comprehensive Guide to Building Generative AI Applications"
source: "Mastering LangChain A Comprehensive Guide to Building Generative AI Applications (Sanath Raj B Narayan, Nitin Agarwal) (Z-Library).pdf"
author: "Sanath Raj B Narayan, Nitin Agarwal"
tags:
  - AI
  - LangChain
  - RAG
  - LLM应用开发
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 251
status: 精读完成
rating: 核心必复习
source_chars: 373912
---

# Mastering LangChain：生成式 AI 应用开发综合指南

> [!abstract] 全书主线
> 本书以「**抽象 → 组合 → 编排 → 部署**」四段式推进 LangChain 实战能力：
> 1. **抽象层**（Ch1–Ch3）：把 LLM 应用拆成 **Model / Chat Model**、**Prompt Template**、**Chain**、**Output Parser**、**Memory**、[[嵌入|Embedding]] 与 **Vector Store**、[[Agent]] / **Tool**、**Retriever**、**Callback** 等可替换组件；第 3 章用 **LCEL**（LangChain Expression Language）把这些组件统一成 `Runnable` 协议，用 `|` 管道符组合。
> 2. **组合层**（Ch4）：用 Memory + Chain 搭建具备上下文感知的 **Chatbot**，处理复杂查询与多轮对话。
> 3. **编排层**（Ch5–Ch8）：[[RAG]] 全链路（加载 → 切分 → 嵌入 → 索引 → 检索 → 重排 → 生成 → 评估），再用 **LangGraph** 把线性链升级为**带状态、可循环、可条件路由**的图，支撑 ReAct / Reflexion / Plan-and-Execute / 多智能体架构。
> 4. **部署层**（Ch6、Ch9–Ch11）：**LangServe** 把链变成 REST 服务，**LangSmith** 做 tracing / 评测 / 数据集回归；与 TensorFlow / PyTorch / 外部 API 混合集成；最后是生产化架构、弹性伸缩、监控日志、伦理合规与常见坑。
>
> **一句话定位**：LangChain 不是模型，而是**把模型、数据、工具、记忆编排成可靠应用的胶水层与运行时**。

> [!tip] 复习建议
> - 本书代码以 **Python + OpenAI / Azure OpenAI** 为主，少量使用 `langchain`、`langchain-community`、`langserve`、`langgraph` 等包。复习时按「抽象 → API 签名 → 参数含义 → 组合方式 → 失败模式」五问自检。
> - 第 2 章（核心组件）与第 3 章（高级组件 + LCEL）是全书骨架，第 5 章（RAG）与第 8 章（LangGraph）是实战密度最高的两章，优先复习。
> - 页码说明：本文 `(pNN)` 为 **PDF 物理页码**；原书印刷页码 = PDF 页码 − 12（例如 PDF p13 = 原书第 1 页）。

---

## 目录概览

| 章 | 主题 | PDF 页 | 核心考点 |
|---|---|---|---|
| 1 | Introduction to LangChain | p13 | LangChain 定位、语言模型演进、环境搭建、第一条 Chain |
| 2 | Core Components of LangChain | p22 | Chains（8 种）、Prompt Templates、Tools & Function Calling |
| 3 | Advanced Components and Integrations | p72 | Output Parser、Memory、Embeddings & Vector Stores、Agents、Callbacks、Chat Models、LCEL |
| 4 | Building Chatbots | p125 | 会话流设计、上下文感知、复杂查询与多轮对话 |
| 5 | Building RAG Systems | p141 | 加载/切分/嵌入/索引/检索/重排/生成/伦理 |
| 6 | LangServe, LangSmith, LangGraph | p183 | 部署、可观测、图编排三件套 |
| 7 | LangChain and NLP | p193 | 情感分析、分类、任务微调 |
| 8 | Building AI Agents with LangGraph | p209 | Graph/State/Node/Edge、ReAct、Reflexion、Plan-and-Execute、多智能体 |
| 9 | LangChain Framework Integration | p220 | 外部 API、PyTorch/TensorFlow 混合架构 |
| 10 | Deploying LangChain Applications | p230 | 生产准备、架构、伸缩、测试评估、监控 |
| 11 | Best Practices and Practical Aspects | p237 | 伦理合规、性能调优、常见坑、未来展望 |

---

# 正文

## 第 1 章 Introduction to LangChain（p13）

> [!abstract] 本章主线
> 回答三个问题：**LangChain 是什么**（LLM 之上的抽象层 / 编排框架）→ **为什么需要它**（LLM 自身六大局限）→ **怎么跑起来**（环境、安装、第一条 Chain）。最后给出生态全景图（Prompts / Chains / Memory / Agents / Document Loaders / Retrieval 六大件）。

### 1.1 What Is LangChain?（p13）

| 维度 | 要点 |
|---|---|
| 本质 | **开源 Python 库**，不是模型；是 LLM 之上的**抽象层** |
| 目标 | 让开发者以**模块化、可组合**方式构建 context-aware 的 LLM 应用 |
| 核心手法 | 把多个组件「chain 起来」，形成超越单模型能力的智能系统 |
| 与传统框架区别 | 传统框架是「写代码调 API」；LangChain 提供**组件抽象 + 编排协议**，组件可替换、可复用 |

> [!note] 关键定位
> LangChain 解决的是**独立语言模型的固有局限**（inherent limitations of standalone language models）。它把自己定位为「comprehensive toolkit」：开发者拼接组件，而非手写胶水代码。

### 1.2 Evolution of Language Models（p14）

演进路线：**统计式早期模型**（只能做文本补全、简单翻译，缺乏语境理解与生成能力）→ **Transformer 架构**（GPT 系列、BERT 及其后继者，海量训练数据带来类人文本理解与生成）。

> [!note] 六大局限（LangChain 存在的理由）
> 1. **Limited contextual memory** —— 上下文记忆有限
> 2. **Difficulty in performing complex, multi-step tasks** —— 难做复杂多步任务
> 3. **Lack of external knowledge integration** —— 无法接入外部知识
> 4. **Challenges in maintaining consistent reasoning** —— 推理一致性差
> 5. **Hallucinations and inaccuracy** —— 幻觉与不准确
> 6. **Outdated training data** —— 训练数据过期
>
> 这 6 条正好对应 LangChain 的 6 个能力：Memory ↔ 1；Chain / Agent ↔ 2、4；Retriever / RAG ↔ 3、6；Grounding + Output Parser ↔ 5。

### 1.3 Key Features and Capabilities of LangChain（p15）

| # | 能力 | 具体表现 |
|---|---|---|
| 1 | **Modular Component Architecture** | 可复用组件；可自由组合/重配置；可无缝接入不同 LLM、记忆系统、外部工具 |
| 2 | **Advanced Prompt Management** | 精细的 prompt 模板与管理系统；基于上下文的**动态 prompt 生成**；复杂 prompt 链式与变换 |
| 3 | **Comprehensive Memory Systems** | 会话记忆 / 实体记忆 / 知识型记忆；跨交互的**持久化状态管理**；短期 + 长期两种配置 |
| 4 | **Seamless External Tool Integration** | 连接外部 API、数据库、计算工具；实时数据检索与上下文增强；跨多信息源的复杂推理 |
| 5 | **Retrieval Augmented Generation (RAG)** | 与 **Vector Store**、**Retriever** 集成，产出 grounded 回答；**降低幻觉、提升事实准确性** |
| 6 | **Agentic Functionality** | 自治 / human-in-the-loop 智能体执行多步目标导向任务；工具、记忆、推理步骤的动态编排 |

### 1.4 The Role of LangChain（p16）

LangChain 是**强大语言模型 ↔ 真实可用应用**之间的桥梁。它把「单体式（monolithic）语言模型」转变为具备以下能力的智能上下文系统：

- Perform **complex, multi-step reasoning**
- Integrate **external knowledge sources**
- Maintain **contextual awareness**
- Adapt to **diverse application requirements**

### 1.5 Real-World Use Cases（p16）

| 场景 | 做法 |
|---|---|
| **Intelligent Customer Support** | 理解复杂客户查询 → 从知识库检索 → 给出个性化、上下文准确的回答 |
| **Research and Analysis Tools** | AI 研究助手：综合多源信息 → 生成报告与摘要 |
| **Code Generation and Debugging** | 智能编码伴侣：上下文感知的代码建议、调试与文档辅助 |

### 1.6 A Quick Start Guide to LangChain（p17）

#### 1.6.1 Setting Up Your Environment（p17）

前置条件（原文清单）：

1. **Python 3.11 or higher**
2. 基本 Python 编程能力
3. 熟悉 `pip` 包管理器
4. **OpenAI API key**（可选，但高级功能推荐）
5. Jupyter Notebook 或常用 Python IDE

#### 1.6.2 Installation and Setup（p17）

```bash
# 核心库
pip install langchain

# OpenAI 集成
pip install langchain-openai

# 社区扩展
pip install langchain-community
```

获取 API Key：`https://platform.openai.com/api-keys` → 点 "**+ Create new secret key**" 并命名。

#### 1.6.3 Building Your First Chain（p18）

```python
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate
from langchain_openai import OpenAI

# Initialize the language model
llm = OpenAI(temperature=0.7)

# Create a prompt template
prompt = PromptTemplate(
    input_variables=["topic"],
    template="Write a brief, engaging paragraph about {topic}"
)

# Create the chain
chain = llm | prompt

# Run the chain
result = chain.invoke(["artificial intelligence"])
print(result)
```

输出：

```python
{'topic': ['artificial intelligence'], 'text': '\n\nArtificial intelligence, also known as AI,
 is a rapidly growing field that is revolutionizing the way we live, work, and interact with
 technology. ...'}
```

> [!warning] 原文两处问题（复习时注意，不要照抄）
> 1. **代码顺序疑似颠倒**：原文写 `chain = llm | prompt`。按 **LCEL** 管道语义，数据流应是 `prompt | llm`（prompt 先格式化出字符串，再送入模型）。`llm | prompt` 意味着把模型输出再交给 prompt 模板，与后续"输出含 `text` 键"的结果不一致。**以 `prompt | llm` 为准**。
> 2. **输出结构自相矛盾**：原文紧接着的正文自己承认——"`chain.invoke()` 方法配合 `LLMChain` 与 `PromptTemplate` 使用时返回字典，键为 prompt 模板的输出变量名（此处是 `text`）；**所示输出中还包含了输入变量 `topic`，这不是该基础链的标准输出结构**"。即示例代码与正文描述冲突，属原文笔误。
> 3. `LLMChain` 已被官方标记为 **legacy**（0.1.17 后推荐 `prompt | llm`），本书仍大量使用它。

### 1.7 Exploring the LangChain Ecosystem（p19）

> [!info] 建议复习原书图表：第 19 页 - 图 1-1 LangChain ecosystem
> 该图把生态分成若干层（核心组件 → 集成 → 部署/观测）；核心结论是**LangChain 的能力边界由"组件层 + 集成层 + 运维层"共同决定**，开发者从基础实现起步、按需叠加复杂度，而不是一开始就用全套。

六大关键组件（Key Components）：

| # | 组件 | 职责拆解 |
|---|---|---|
| 1 | **Prompts and Templates** | 定义可复用的 prompt 模式；实现随上下文变化的动态模板；管理 prompt 变体与优化策略 |
| 2 | **Chains** | LangChain 的**工作流引擎**：把多个组件接成逻辑序列；提供组件间的结构化连接模式、复杂任务的顺序处理、prompt/模型/输出之间的集成点 |
| 3 | **Memory** | 保证跨交互的连续性与上下文保留：向量库集成做高效存储、跨会话上下文管理、面向不同信息类型的灵活存储方案 |
| 4 | **Agents** | 生态内的**自治决策者**：独立执行复杂任务、调用各类工具与资源、基于上下文与指令做决策 |
| 5 | **Document Loaders and Utilities** | 处理多数据源的落地问题：多文件格式/数据类型支持、预处理与转换工具、数据流水线管理 |
| 6 | **Retrieval** | 高效访问知识：[[RAG]] 系统实现、高级检索能力、外部知识库集成 |

> [!note] 生态设计哲学
> 每个组件都能与其他组件**无缝协作**；模块化意味着**可以从最简实现起步，随需求演进逐步增加复杂度**。生态本身随 AI 技术持续生长。

### 1.8 Key Takeaways（p21）

- LangChain 是构建端到端 LLM 应用的**专用框架**
- 位于「现代 LLM」与「应用开发」的交叉点，提供 chain / tool / memory 等结构化组件
- 提供**模块化、可扩展**的方式把 LLM 与外部数据、API、工具集成
- 真实用例覆盖客服、代码生成、RAG 等多个领域
- 快速上手 + 生态概览，使读者可立即动手实验

> [!tip] 承上启下
> 第 2 章深入三大核心构建块：**Chains、Prompt Templates、Tools and Function Calling**。

## 第 2 章 Core Components of LangChain（p22）

> [!abstract] 本章主线
> LangChain 在 LLM 之上建立了**健壮的抽象**，把孤立的单次预测（isolated predictions）转化为**有上下文、有目的的应用**。本章三大件：
> - **Chains** —— 把「对 LLM / 工具 / 数据预处理步骤的调用」串成**有定义顺序的端到端包装器**
> - **Prompt Templates** —— 结构化、可参数化、可动态生成的提示
> - **Tools and Function Calling** —— 让 LLM 具备调用外部能力的手与脚

### 2.1 Chains（p22）

> [!note] Chain 的精确定义
> Chain = **a sequence of calls**（对 LLM、tool 或数据预处理步骤的调用序列），是**包裹多个独立组件的端到端包装器**，按既定顺序执行。它让你**不止于单次 API 调用**，而是把多次调用组织成逻辑序列。

#### 2.1.1 Key Components of Chains（p23）

> [!info] 建议复习原书图表：第 23 页 - 图 2-1 Key components of chains
> 该图展示 Chain 内部五类零件的连接关系；核心结论是**Chain 的通用性来自"输入→处理→输出"这一统一契约**——只要组件遵守该契约，文本、结构化数据或任意信息类型都能在同一条链里流动。

| 组件 | 说明 |
|---|---|
| **Models** | 生成文本的语言模型（如 OpenAI、Hugging Face） |
| [[工具调用|Tools]] | 执行特定任务的外部 API 或函数（取数据、处理图像等） |
| **Memory** | 跨交互存储信息，使系统能记住上下文或先前输入 |
| **Inputs and Outputs** | 链中每个组件**接收输入 → 处理 → 把输出传给下一个组件**；数据流可以是文本、结构化数据或任意信息类型 |
| **Callbacks** | 链可利用回调做**日志记录、错误处理**，或基于特定条件触发额外动作 |

#### 2.1.2 Why Do We Need Chains?（p23）

| 诉求 | Chain 带来的收益 |
|---|---|
| **模块化** | 数据处理、模型推理、API 调用各自封装成独立组件 |
| **快速迭代 / 原型** | 可随时增删组件，试验不同方法或算法 |
| **定位问题容易** | 复杂逻辑拆成可管理步骤，**隔离链中某一步**即可识别问题 |
| **易维护** | 改动单个组件无需推倒整个系统 |
| **外部集成** | 轻松接入各类外部工具、API、服务 |
| **状态与上下文** | 可嵌入 memory 组件，记住历史交互 |
| **动态灵活工作流** | 见下三种编排模式 |

> [!note] Chain 支持的三种工作流模式（考点）
> 1. **Sequential Processing** —— 一个组件的输出直接传给下一个，构成线性工作流
> 2. **Conditional Logic** —— 分支逻辑，下一步取决于先前步骤的结果（如按用户输入走不同处理路径）
> 3. **Parallel Execution** —— 多组件**同时**执行，对可并发任务提升效率
>
> 这三种模式就是后来 **LCEL** 中 `RunnableSequence` / `RunnableBranch` / `RunnableParallel` 的雏形。

#### 2.1.3 Initializing Azure OpenAI（p24）

```python
from langchain_azure_openai import AzureOpenAI   # Ensure this package is installed

llm = AzureOpenAI(
    deployment_name="<Azure deployment name>",   # Azure OpenAI 部署名
    model_name="<Model name>",                   # 例如 "gpt-35-turbo"
    api_key="your-azure-api-key",
    api_version="2023-05-15",
    azure_endpoint="https://<your-resource-name>.openai.azure.com/"
)
```

| 参数 | 含义 |
|---|---|
| `deployment_name` | Azure 上实际的部署名（**不是**模型名），必须替换 |
| `model_name` | 底层模型名，如 `gpt-35-turbo` |
| `api_key` | Azure OpenAI 密钥 |
| `api_version` | API 版本，示例为 `2023-05-15` |
| `azure_endpoint` | 形如 `https://<resource-name>.openai.azure.com/` |

> [!warning] 易错点
> - `deployment_name` 与 `model_name` **必须替换成真实值**，否则模型无法正确工作。
> - 包名：**Azure OpenAI 用 `langchain-azure-openai`；标准 OpenAI API 用 `langchain-openai`**。两者不要混。

#### 2.1.4 Types of Chains（p25）

##### Simple Chain: Basic Sequential Processing（p25）

简单链做**直截了当的顺序处理**：链中每一步都把上一步的输出作为自己的输入。

```python
from langchain import PromptTemplate
from langchain.chains import LLMChain

template = '''You are an experience cook.
list the ingredients to cook the following fooditem "{food}" in {language}.'''

prompt_template = PromptTemplate.from_template(template=template)

# Initialize the language model
llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")

chain = LLMChain(
    llm=llm,
    prompt=prompt_template,
    verbose=False
)

output = chain.invoke({'food': 'pizza', 'language': 'English'})
print("output:\n", output)
```

输出：

```python
{'food': 'pizza', 'language': 'English', 'text': '\n\n- Pizza dough\n- Pizza sauce\n- Shredded
 mozzarella cheese\n- Toppings of your choice (e.g. pepperoni, mushrooms, bell peppers)\n-
 Olive oil\n- Garlic powder\n- Italian seasoning\n- Salt\n- Black pepper'}
```

> [!note] 考点：`LLMChain` 的三大构造参数
> `llm=`、`prompt=`、`verbose=`。`invoke()` 传入 **dict**（如 `{'food': ..., 'language': ...}`），返回 dict 中**同时回传输入变量与 `text` 输出键**。
> `PromptTemplate.from_template()` 会**自动从 `{food}` / `{language}` 推断 `input_variables`**，无需手写。

##### LLM Chain: Integrating Language Models（p26）

`LLMChain` 专为**与语言模型集成**设计：基于 prompt 生成文本，并有效处理模型输出。

| Use Case | 说明 |
|---|---|
| **Chatbots** | 构建对话式 agent，基于用户查询生成回复 |
| **Content Creation** | 自动生成文章、摘要、报告 |
| **Question Answering** | 实现问答系统，利用语言模型能力回答用户问题 |

```python
from langchain.chains import LLMChain
from langchain.llms import OpenAI

# Initialize the language model
model = OpenAI(model="Model name")

# Create an LLMChain
llm_chain = LLMChain(model=model)

# Define a prompt
prompt = "What are the benefits of using LangChain for AI applications?"

# Execute the chain
result = llm_chain.run(prompt)
print(result)   # Output: (Generated response from the language model)
```

> [!warning] 原文代码错误（务必记住正确写法）
> 1. 原文写作 `model = OpenAI(modelModel name"")` —— **明显是排版乱码/缺字**，正确应为 `model = OpenAI(model="<model name>")`。
> 2. `LLMChain(model=model)` 应为 **`LLMChain(llm=model)`**；`LLMChain` 的构造参数是 `llm` 而非 `model`。
> 3. 该例未传 `prompt`，实践中 `LLMChain` 需 `prompt=` 才能工作。
> 4. `.run(prompt)` 是 legacy 接口，新版推荐 `.invoke()`；且 `.run()` 传**字符串**时要求模板只有单变量。

##### Sequential Chain: Combining Multiple Chains（p27）

**把多条链串成序列**：每步取上一步输出作为自己的输入。适合「总结文档 → 抽取关键信息 → 基于抽取结果生成洞见」这类多阶段变换。

```python
from langchain.chains import SequentialChain, LLMChain
from langchain.prompts import ChatPromptTemplate
from langchain_openai import AzureOpenAI

# Initialize the LLM (Azure OpenAI in this case)
llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")

# Step 1: Summarize the customer feedback
template1 = "Summarize the following customer feedback:\n{feedback}"
prompt1 = ChatPromptTemplate.from_template(template1)
chain_1 = LLMChain(llm=llm, prompt=prompt1, output_key="feedback_summary")

# Step 2: Identify key issues from the feedback summary
template2 = "Identify the key issues or complaints from this feedback summary:\n{feedback_summary}"
prompt2 = ChatPromptTemplate.from_template(template2)
chain_2 = LLMChain(llm=llm, prompt=prompt2, output_key="key_issues")

# Step 3: Generate improvement suggestions based on the key issues
template3 = "Based on these key issues, suggest improvements to the product:\n{key_issues}"
prompt3 = ChatPromptTemplate.from_template(template3)
chain_3 = LLMChain(llm=llm, prompt=prompt3, output_key="improvement_suggestions")

# Create the Sequential Chain
seq_chain = SequentialChain(
    chains=[chain_1, chain_2, chain_3],
    input_variables=['feedback'],
    output_variables=['feedback_summary', 'key_issues', 'improvement_suggestions'],
    verbose=True
)
```

运行与结果：

```python
results = seq_chain.invoke({'feedback': customer_feedback})
print(results['improvement_suggestions'])
```

```
1. Manufacturers should focus on optimizing battery life and improving energy efficiency
   to meet customer demands.
2. Software integration should be enhanced for better performance and user experience.
3. Further exploration of foldable screens could provide competitive differentiation
   as the technology gains mainstream acceptance.
4. Emphasizing sustainability and environmentally friendly practices can attract
   eco-conscious customers and improve brand reputation.
```

> [!note] `SequentialChain` 关键参数
> | 参数 | 作用 |
> |---|---|
> | `chains` | 子链列表，**按序执行** |
> | `input_variables` | 整条链的入口变量名，如 `['feedback']` |
> | `output_variables` | 声明要保留并返回的中间/最终变量 |
> | `verbose` | `True` 时打印每步执行过程 |
>
> 子链用 **`output_key`** 指定自己产出的变量名，下游子链的模板用 `{该变量名}` 引用——**这是 SequentialChain 串联的契约**。

> [!warning] 原文矛盾：输出键名前后不一致
> 代码里 `output_key` 依次是 `feedback_summary` / `key_issues` / `improvement_suggestions`，但紧随其后的 "Explanation of Each Chain" 正文却说输出存为 **`summary` / `key_topics` / `insights`**，且把三步描述为 "Summarize the Text / Identify Key Topics / Generate Actionable Insights"（与代码的 feedback 场景也不同）。**两处命名不一致，属原文编辑遗留**；以代码为准。

##### RouterChain: Dynamic Routing Based on Input（p29）

**按输入内容或特征**，把输入动态路由到不同的链/工具。适用于「输入多样、需要不同处理流水线」的场景。

| Key Feature | 说明 |
|---|---|
| **Input Analysis** | 检视输入，判定最合适的路由 |
| **Flexible Routing** | 可把输入导向各类 chains、tools 或 agents |
| **Customizable Logic** | 开发者自行定义路由判据 |

| Example Use Case | 做法 |
|---|---|
| **Multilingual Chatbots** | 按语种路由到对应语言的链 |
| **Content Classification** | 按主题把内容导向专门的分析链 |
| **Task-Specific Routing** | 把用户请求发给最合适的 tool 或 agent |

**第一步：创建路由模板（Creating Route Templates, p30）**

```python
# Templates for different user types
beginner_template = '''You are a physics teacher focused on explaining
complex topics in simple terms for beginners.
You assume no prior knowledge. Here is the question:\n{input}'''

expert_template = '''You are an expert physics professor who explains
topics to advanced audiences.
Assume the person has a PhD-level understanding. Here is the question:\n{input}'''
```

**第二步：定义路由用的 prompt 元信息（Defining Prompt Information）**

```python
# Define prompt information for routing
prompt_infos = [
    {'name': 'advanced physics',
     'description': 'Answers advanced physics questions',
     'prompt_template': expert_template},
    {'name': 'beginner physics',
     'description': 'Answers basic beginner physics questions',
     'prompt_template': beginner_template}
]
```

> [!note] `prompt_infos` 三元组
> 每个目标链用 `name`（路由键）+ `description`（**给路由 LLM 看的语义描述**，决定路由质量）+ `prompt_template`（实际模板）描述。**description 写得越有区分度，路由越准。**

**第三步：创建目标链（Creating Destination Chains）**

```python
from langchain.chat_models import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.chains import LLMChain

llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")

destination_chains = {}
for p_info in prompt_infos:
    name = p_info["name"]
    prompt_template = p_info["prompt_template"]
    prompt = ChatPromptTemplate.from_template(template=prompt_template)
    chain = LLMChain(llm=llm, prompt=prompt)
    destination_chains[name] = chain
```

##### Multi-prompt Routing（p31）

`MultiPromptChain` 让系统**基于用户输入动态挑选合适的链**。

```python
from langchain.chains.router.multi_prompt_prompt import MULTI_PROMPT_ROUTER_TEMPLATE

# Join all destinations into a single string
destinations = [f"{p['name']}: {p['description']}" for p in prompt_infos]
destinations_str = "\n".join(destinations)

# Define the router template using the multi-prompt router
from langchain.prompts import PromptTemplate
router_template = MULTI_PROMPT_ROUTER_TEMPLATE.format(destinations=destinations_str)
router_prompt = PromptTemplate(template=router_template, input_variables=["input"])
```

**Routing Chain Implementation（p31）**

```python
from langchain.chains.router.llm_router import LLMRouterChain, RouterOutputParser

# Set up the router chain
router_chain = LLMRouterChain.from_llm(llm, router_prompt)

# Define a default chain for unmatched queries
default_prompt = ChatPromptTemplate.from_template("{input}")
default_chain = LLMChain(llm=llm, prompt=default_prompt)

from langchain.chains.router import MultiPromptChain
chain = MultiPromptChain(
    router_chain=router_chain,
    destination_chains=destination_chains,
    default_chain=default_chain,
    verbose=True
)
```

运行结果：

```python
chain.run("How do magnets work?")
# Beginner physics: {'input': 'How do magnets work?'}
# > Finished chain.
# '\n\nMagnets work by creating a magnetic field around them. ...'

chain.run("How do Feynman Diagrams work?")
# Advanced physics: {'input': 'How do Feynman Diagrams work?'}
# > Finished chain.
# '\n\nFeynman diagrams are graphical representations of mathematical equations
#  that describe the behavior of particles in quantum field theory. ...'
```

> [!note] `MultiPromptChain` 构造四要素
> | 参数 | 作用 |
> |---|---|
> | `router_chain` | 由 `LLMRouterChain.from_llm(llm, router_prompt)` 生成，负责判定走哪条路 |
> | `destination_chains` | **dict**：`{name: chain}`，name 必须与 `prompt_infos` 中的 `name` 对齐 |
> | `default_chain` | 兜底链，处理**未匹配**的查询 |
> | `verbose` | 打印路由决策 |
>
> 路由判定链：`MULTI_PROMPT_ROUTER_TEMPLATE.format(destinations=...)` → `PromptTemplate(input_variables=["input"])` → `LLMRouterChain.from_llm`。

> [!note] `RunnablePassthrough`（原文在 p32 末尾引入）
> 一个简单的「**直通**」工具：接收输入并**原封不动**传给链的下一个组件，不做任何修改。本质上充当序列中的**占位符或连接器**。
> 典型用法（LCEL 中）：`RunnableParallel(context=retriever, question=RunnablePassthrough())` —— 让原始问题在并行分支中原样透传。

> [!note] Multi-prompt 路由的 8 步构建流程（p33 原文总结）
> 1. **Template Definition** —— 定义 `beginner_template` / `expert_template` 两个不同专业层级的模板
> 2. **Prompt Information** —— 构造 `prompt_infos` 列表，每项含 `name` / `description` / `prompt_template`
> 3. **Creating Destination Chains** —— 遍历 `prompt_infos`，为每种 prompt 类型建一条 `LLMChain`，存入 dict
> 4. **Default Chain** —— 用最简单模板（直接透传输入）建兜底链
> 5. **Formatting Destinations** —— 把每个 prompt info 的 name 与 description 拼成格式化字符串
> 6. **Router Setup** —— 用预置的 `MULTI_PROMPT_ROUTER_TEMPLATE` + destinations 生成 router prompt
> 7. **Creating the Router Chain** —— `LLMRouterChain.from_llm(llm, router_prompt)`
> 8. **Multi-prompt Chain** —— 组合 router chain + destination chains + default chain

##### Routing by Semantic Similarity（p34）

当**预定义模板不足以判定路由**时，可以用 [[嵌入|Embedding]] + **余弦相似度**按语义相似度路由。

```python
from langchain.utils.math import cosine_similarity
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import AzureOpenAIEmbeddings

# Example templates for routing by similarity
physics_template = """You are a smart physics professor, great at answering
questions about physics concisely.
When you don't know the answer, admit that you don't know."""

math_template = """You are a mathematician. You are great at breaking down
complex problems and explaining step-by-step."""

# Embed the templates for comparison
embeddings = AzureOpenAIEmbeddings(model="text-embedding-ada-002")
prompt_templates = [physics_template, math_template]
prompt_embeddings = embeddings.embed_documents(prompt_templates)

# Function to route based on similarity
def prompt_router(input):
    query_embedding = embeddings.embed_query(input["query"])
    similarity = cosine_similarity([query_embedding], prompt_embeddings)[0]
    most_similar = prompt_templates[similarity.argmax()]
    print("Using MATH" if most_similar == math_template else "Using PHYSICS")
    return PromptTemplate.from_template(most_similar)

# Creating the chain
from langchain_core.runnables import RunnableLambda, RunnablePassthrough
chain = (
    {"query": RunnablePassthrough()}
    | RunnableLambda(prompt_router)
    | llm
    | StrOutputParser()
)
```

测试：

```python
print(chain.invoke("What's a black hole"))
# Using PHYSICS
# A black hole is a region in space where the gravitational force is so
# strong that not even light can escape from it. This occurs when a massive
# star collapses

print(chain.invoke("What is chain rule in differentiation?"))
# Using MATH
# The chain rule in differentiation is a method used to find the derivative
# of a function that is composed of two or more functions. In other words, if
# f(x) = g(h(x)), then the derivative of f(x) is equal to g'(h(x)) * h'(x).
```

> [!note] 语义路由 vs LLM 路由（核心对比）
> | 维度 | LLM 路由（`LLMRouterChain`） | 语义相似度路由（embedding + cosine） |
> |---|---|---|
> | 判定依据 | 让 LLM 读 destinations 描述后**推理**选择 | 把 query 与各模板**嵌入后算余弦相似度**，取 `argmax` |
> | 额外开销 | 每次路由消耗一次 LLM 调用（token + 延迟） | 每次只需一次 `embed_query`（**更便宜、更快**） |
> | 灵活性 | 高，能理解复杂/隐含意图 | 低，依赖模板文本本身的语义区分度 |
> | 可解释性 | 输出路由名 | 输出相似度分数，可设阈值兜底 |
>
> 语义路由的本质：**把"选哪条链"从生成问题降级为检索问题**。

> [!warning] 原文代码瑕疵
> `AzureOpenAIEmbeddings(model=text-embedding-ada-002")` —— **左引号缺失**，应为 `model="text-embedding-ada-002"`。

##### TransformChain: Data Transformation and Preprocessing（p35）

专用于**数据变换与预处理**，在把输入送往其他链或 LLM 之前把数据整理成最合适的格式。

| Key Feature | 说明 |
|---|---|
| **Flexible Transformations** | 可执行各种数据操作 |
| **Input-Output Mapping** | 明确定义输入如何被转换为输出 |
| **Chainable** | 可轻松嵌入更大的链序列 |

| 常见变换任务 | 内容 |
|---|---|
| 1. **Text Normalization** | 统一文本格式、大小写、编码 |
| 2. **Feature Extraction** | 从原始输入派生相关特征 |
| 3. **Data Cleaning** | 去除噪声或无关信息 |
| 4. **Format Conversion** | 在不同结构/schema 之间转换数据 |

```python
from langchain.chains import TransformChain

def transform_func(inputs):
    text = inputs["text"]
    transformed_text = text.lower()   # Simple lowercase transformation
    word_count = len(text.split())
    return {"lowercase_text": transformed_text, "word_count": word_count}

transform_chain = TransformChain(
    input_variables=["text"],
    output_variables=["lowercase_text", "word_count"],
    transform=transform_func
)

result = transform_chain.invoke("This is an EXAMPLE sentence.")
print(result)
# Output: {'lowercase_text': 'this is an example sentence.', 'word_count': 5}
```

> [!note] `TransformChain` 三参数
> `input_variables`（入口键）、`output_variables`（出口键）、`transform`（**签名为 `f(dict) -> dict` 的纯函数**）。
> 它是 Chain 家族中**唯一不调用 LLM** 的成员，因此零 token 成本、零延迟抖动，适合做确定性预处理。

> [!warning] 原文两处不一致
> 1. 调用写作 `transform_chain.invoke("This is an EXAMPLE sentence.")`，传的是**裸字符串**；而 `input_variables=["text"]` 要求传入 `{"text": "..."}` 形式的 dict。**正确写法：`transform_chain.invoke({"text": "This is an EXAMPLE sentence."})`**。
> 2. 输出标称 `word_count: 5`，但 `"This is an EXAMPLE sentence."` 实际只有 **4 个单词**（`This` / `is` / `an` / `EXAMPLE sentence.` 按 `split()` 计为 4）。**原文数值与输入不符，属笔误**。

##### MapReduceChain: Parallel Processing for Large Datasets（p36）

实现 **MapReduce 编程模型**：把复杂任务拆成可并发处理的小块，适合大数据集。

| Key Feature | 说明 |
|---|---|
| **Scalability** | 通过分发工作负载处理大数据量 |
| **Parallel Processing** | 并发执行提升性能 |
| **Flexible Mapping and Reducing** | map / reduce 函数均可自定义 |
| **Aggregation** | 合并多个并行操作的结果 |

> [!note] MapReduce 三步（考点）
> 1. **Map** —— 对输入数据集的**每一项**应用一个函数
> 2. **Process** —— 对 map 后的数据执行特定操作（**通常用 LLM**）
> 3. **Reduce** —— 聚合处理完的结果

示例：Summarizing a Large Document（使用仓库中的 `large_document.txt`）

```python
from langchain.chains import LLMChain
from langchain.text_splitter import CharacterTextSplitter
from langchain.prompts import PromptTemplate
from langchain.llms import OpenAI
from langchain.chains.combine_documents.map_reduce import MapReduceDocumentsChain
from langchain.chains.combine_documents.stuff import StuffDocumentsChain
from langchain.docstore.document import Document

# Initialize the language model
llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")

# Initialize text splitter
text_splitter = CharacterTextSplitter(
    separator="\n",
    chunk_size=1000,
    chunk_overlap=200
)

# Define map and reduce prompts
map_prompt = PromptTemplate(
    input_variables=["text"],
    template="Summarize this text in one sentence: {text}"
)
reduce_prompt = PromptTemplate(
    input_variables=["text"],
    template="Combine these summaries into a coherent paragraph: {text}"
)

# Create the map and reduce chains
map_chain = LLMChain(llm=llm, prompt=map_prompt)
reduce_chain = LLMChain(llm=llm, prompt=reduce_prompt)

# Create combine documents chain
combine_documents_chain = StuffDocumentsChain(
    llm_chain=reduce_chain,
    document_variable_name="text"
)

# Create the map reduce chain
map_reduce_chain = MapReduceDocumentsChain(
    llm_chain=map_chain,
    # Use reduce_documents_chain instead of combine_documents_chain
    reduce_documents_chain=combine_documents_chain,
    document_variable_name="text",
    return_intermediate_steps=True
)

# Process large document
with open("large_document.txt", "r") as file:
     large_text = file.read()

# Split text into documents
texts = text_splitter.split_text(large_text)
docs = [Document(page_content=t) for t in texts]

# Process the documents
try:
    result = map_reduce_chain.invoke(docs)
    print("\nFinal Summary:")
    print(result['output_text'])
except Exception as e:
    print(f"An error occurred: {str(e)}")
```

> [!note] 关键参数速查
> | 参数 | 值/含义 |
> |---|---|
> | `CharacterTextSplitter(separator="\n", chunk_size=1000, chunk_overlap=200)` | 按换行切，**块 1000 字符、重叠 200 字符** |
> | `MapReduceDocumentsChain(llm_chain=...)` | `llm_chain` 是 **map 阶段**用的链 |
> | `reduce_documents_chain=...` | **reduce 阶段**用的链（此处传 `StuffDocumentsChain`） |
> | `document_variable_name="text"` | 文档内容注入 prompt 的变量名 |
> | `return_intermediate_steps=True` | 保留中间步骤结果，便于调试 |
> | 结果取用 | `result['output_text']` |

> [!warning] 原文注释与代码矛盾
> 注释写 "# Use reduce_documents_chain instead of combine_documents_chain"（提示**应该**改用 `reduce_documents_chain`），但紧接着的代码里 `reduce_documents_chain=combine_documents_chain` —— 实际传入的仍是 `combine_documents_chain` 这个 `StuffDocumentsChain` 实例。**注释与代码自相矛盾**，按代码理解：变量名叫 `combine_documents_chain`，参数名叫 `reduce_documents_chain`。

> [!note] MapReduce 适用场景与局限
> 适用：**长文档摘要、大数据集情感分析、从多源抽取关键信息**。
> 本质：divide-and-conquer —— 切块 → 每块摘要（**map**）→ 合并成连贯结果（**reduce**）。
> 局限：map 阶段每块独立，**跨块全局信息会丢失**；比 `stuff` 慢（N 次 LLM 调用），比 `refine` 并行度高。见 [[RAG]] 与 `load_summarize_chain` 的四种模式对比。

##### Custom Chains: Creating Specialized Chains for Specific Tasks（p40）

通过**组合已有链类型、嵌入自定义逻辑、或实现全新链结构**来满足独特需求。

| 优势 | 说明 |
|---|---|
| **Task-Specific Optimization** | 设计出完全贴合当前问题的链 |
| **Enhanced Control** | 对链行为的每个方面精调 |
| **Improved Efficiency** | 去掉不必要步骤，精简流程 |
| **Innovation** | 实现语言 AI 任务的新做法 |

**创建自定义链的 5 步**：

1. Identify the specific requirements of your task
2. Determine which existing chain types or components can be leveraged
3. Design the structure and flow of your custom chain
4. Implement custom logic or transformations as needed
5. Integrate the custom chain with other LangChain components

**示例：带事实核查的文章生成链（p40）**

```python
from langchain.chains import LLMChain, SequentialChain
from langchain.llms import AzureOpenAI
from langchain.prompts import PromptTemplate

class ArticleGeneratorChain(SequentialChain):
    def __init__(self, llm):
        # Article generation chain
        article_prompt = PromptTemplate(
            input_variables=["topic"],
            template="Write a short article about {topic}."
        )
        article_chain = LLMChain(
            llm=llm,
            prompt=article_prompt,
            output_key="article"
        )

        # Fact-checking chain
        fact_check_prompt = PromptTemplate(
            input_variables=["article"],
            template="Identify any factual claims in this article and rate their accuracy: {article}"
        )
        fact_check_chain = LLMChain(
            llm=llm,
            prompt=fact_check_prompt,
            output_key="fact_check"
        )

        # Revision chain
        revision_prompt = PromptTemplate(
            input_variables=["article", "fact_check"],
            template="Revise this article based on the fact-check results:\n\n Article: {article}\n\nFact-check: {fact_check}\n\nRevised article:"
        )
        revision_chain = LLMChain(
            llm=llm,
            prompt=revision_prompt,
            output_key="revised_article"
        )

        # Initialize the sequential chain
        super().__init__(
            chains=[article_chain, fact_check_chain, revision_chain],
            input_variables=["topic"],
            output_variables=["article", "fact_check", "revised_article"]
        )

# Usage
llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")
article_generator = ArticleGeneratorChain(llm)
result = article_generator.invoke({"topic": "Singularity will be achieved by 2025"})
print("fact_check results", result['fact_check'])
```

输出（fact-check 结果，逐条打分）：

```
1. The concept of Singularity refers to a hypothetical future event in which
   artificial intelligence will surpass human intelligence.
   Rating: Mostly accurate. ...
2. Singularity is also known as the technological singularity.
   Rating: Accurate.
3. Many experts and futurists have predicted that Singularity will be achieved
   by the year 2025.
   Rating: Inaccurate. While some experts have made predictions about when
   Singularity may occur, there is no consensus on a specific timeframe.
```

> [!note] 自定义链范式
> **继承 `SequentialChain` 并在 `__init__` 里组装子链，最后 `super().__init__(chains=..., input_variables=..., output_variables=...)`**。
> 这个例子是「**生成 → 自检 → 修订**」三阶段模式，是后面第 8 章 **LangGraph** 中 **Reflexion 架构**的线性版雏形（图版本可以循环回写，链版本只能单向走一遍）。

#### 2.1.5 Designing Effective Chains（p43）

> [!tip] 本节四块内容
> Best Practices（设计） → Optimizing Performance（性能） → Error Handling & Robustness（健壮性） → Debugging & Testing（调试测试）。

##### Best Practices for Chain Design（p43）

| # | 实践 | 要点 |
|---|---|---|
| 1 | **Modular Design** | 把复杂任务拆成**更小、可复用**的组件，提升可读性、易维护 |
| 2 | **Clear Input and Output Definitions** | 为每个组件**明确定义输入格式与产出**，便于调试并保证组件间数据流畅 |
| 3 | **Thoughtful Sequencing** | 按逻辑顺序排列组件，**最小化无用处理、最大化每步输出的效用** |
| 4 | **Validate Inputs Early** | 在链首做输入校验，**在问题扩散到全系统前拦住** |
| 5 | **Document Extensively** | 为组件与整体结构写清文档，对团队协作与后续维护至关重要 |
| 6 | **Version Control** | 用版本控制跟踪链设计变更，支持回滚与协同开发 |
| 7 | **Consider Parallelization** | 尽可能让独立组件**并行**执行以提升整体性能 |

##### Optimizing Chain Performance（p44）

**1. Caching —— 缓存昂贵结果（如 LLM 调用）**

```python
from langchain.cache import InMemoryCache
from langchain.globals import set_llm_cache

# Set up in-memory cache
set_llm_cache(InMemoryCache())
# Now any calls to LLMs will be cached
```

> [!note] 缓存机制
> 缓存保存**昂贵操作（如 LLM 调用）的结果**；再次请求同一操作时直接返回缓存结果，省时省资源。
> 依赖：`langchain-core` 与 `langchain` 两个包**都必须安装**，否则代码会因缺依赖而失败。
> 生产环境可用 `SQLiteCache` / `RedisCache` 替代 `InMemoryCache`（进程内缓存重启即失效）。

**2. Lazy Evaluation —— 惰性求值**

```python
# Lazy evaluation
class LazyChain:
    def __init__(self, llm, prompt_template):
        self.llm = llm
        self.prompt_template = prompt_template   # Store as prompt_template
        self._result = None

    def get_result(self, input_text: str) -> str:
        if self._result is None:
            # Create PromptTemplate instance here
            prompt = PromptTemplate.from_template(self.prompt_template)
            chain = LLMChain(llm=self.llm, prompt=prompt)
            self._result = chain.run(input_text)
        return self._result

# Example usage
lazy_chain = LazyChain(llm, "Analyze: {text}")
result = lazy_chain.get_result("How is AI shaping the modern world")
print("result:\n", result)
```

输出：

```
Artificial intelligence (AI) is quickly shaping the modern world in a variety of ways.
From revolutionizing industries to changing the way we live and work, AI has become
an integral part of our daily lives. Here are some of the ways in which AI is shaping
the modern world:
1. Automation and efficiency: ...
2. Personalization: ...
3. Improving healthcare: AI is playing a crucial role in improving healthcare by
   accurately diagnosing diseases, assisting in surgeries, and developing personalized
   treatment plans.
```

> [!note] 惰性求值三要点
> ① 构造时**只存模板字符串**，不建链；② `get_result()` 首次调用才真正 `from_template` + `run`；③ `self._result` 缓存，**重复调用不再计算**。
> 注意：该实现把 `_result` 缓存后**忽略新输入**，即后续传不同 `input_text` 仍返回首次结果 —— 实际使用应把缓存键设为输入文本。

**3. Resource Allocation —— 限制 token 与超时（p46）**

```python
from langchain.chat_models import ChatOpenAI

llm = ChatOpenAI(
    max_tokens=1000,      # Limit token usage
    request_timeout=30    # Set timeout for requests
)
```

| 参数 | 作用 |
|---|---|
| `max_tokens=1000` | **限制单次生成的 token 用量**，控成本、防超长输出 |
| `request_timeout=30` | **请求超时 30 秒**，防链被慢请求拖死 |

**4. Data Pipelining** —— 前序步骤尚未处理完整个数据集时，就**开始处理后续步骤**（流水化）。
**5. Batch Processing** —— 尽量**批量处理**数据，利用并行化、降低开销。
**6. Optimize Individual Components** —— 定期 profile 并优化链中单个组件的性能。
**7. Use Appropriate Data Structures** —— 为每个组件的操作选择最合适的数据结构。

##### Error Handling and Robustness in Chains（p46）

| # | 策略 | 说明 |
|---|---|---|
| 1 | **Graceful Degradation** | 某些组件失败时链**仍能继续运行**（哪怕能力降级） |
| 2 | **Comprehensive Error Catching** | 在链的关键区段加 try-catch 或等价错误处理 |
| 3 | **Detailed Error Logging** | 记录**足够详细**的错误信息，便于调试与监控 |
| 4 | **Retry Mechanisms** | 对**瞬时故障**（网络问题、服务临时不可用）实施智能重试 |
| 5 | **Fallback Strategies** | 主组件失败时走**备选路径或默认行为** |
| 6 | **Input Sanitization** | 彻底的输入清洗，防止异常/畸形输入引发错误 |
| 7 | **State Management** | 健壮的状态管理，支持**中断后优雅恢复与续跑** |

> [!note] 对应到 LCEL 的实现
> Graceful Degradation / Fallback → `runnable.with_fallbacks([...])`；Retry → `.with_retry(stop_after_attempt=3)`；Detailed Logging → **Callback** handler / **LangSmith** tracing。

##### Debugging and Testing Chains（p47）

| # | 策略 | 说明 |
|---|---|---|
| 1 | **Unit Testing** | 为链的**单个组件**写全面的单元测试 |
| 2 | **Integration Testing** | 验证链中**不同组件之间**交互是否正确 |
| 3 | **End-to-End Testing** | 跑通**整条链**，确保整体功能 |
| 4 | **Logging and Monitoring** | 全链埋点，跟踪数据流与组件性能 |
| 5 | **Visualization Tools** | 用可视化工具呈现链结构与数据流，帮助理解复杂链 |
| 6 | **Debugging Modes** | 开发期开启调试模式，提供额外信息或单步能力（对应 `verbose=True` / `set_debug(True)`） |
| 7 | **Mocking and Stubbing** | 用 mock 隔离组件，**不依赖外部服务或数据源**即可测试 |
| 8 | **Performance Profiling** | 定期 profile 定位瓶颈 |
| 9 | **Regression Testing** | 维护回归测试集，确保改动/优化**不引入新 bug 或功能退化** |

### 2.2 Prompt Templates（p48）

#### 2.2.1 Understanding the Importance of Prompts in LLMs（p48）

Prompt 是我们提供给 LLM 的**指令或查询**，用以引发期望的回复或行为。

| # | 作用 | 说明 |
|---|---|---|
| 1 | **Guidance** | 引导模型生成**相关且聚焦**的输出 |
| 2 | **Context Setting** | 提供必要上下文，帮助模型理解当前任务 |
| 3 | **Task Specification** | 明确定义具体任务：问答、摘要、创意生成等 |
| 4 | **Output Control** | 精心设计的 prompt 可影响输出的**风格、语气、格式** |
| 5 | **Performance Optimization** | prompt 质量**直接影响** LLM 表现，关乎准确性、相关性与连贯性 |

#### 2.2.2 Creating and Customizing Prompt Templates（p49）

Prompt template = **预设计的结构**，可针对具体用例轻松定制；既提供一致框架，又保留内容灵活性。

**创建与定制 5 步**：

1. **Identify the Use Case** —— 明确为哪个任务/应用创建模板
2. **Design the Basic Structure** —— 搭骨架，包含**可替换内容的占位符**
3. **Include Key Components**（模板应包含的 5 要素）：
   - Task description（任务描述）
   - Context or background information（上下文/背景）
   - Specific instructions or constraints（具体指令或约束）
   - Examples（示例，如需要）
   - Output format specification（输出格式规范）
4. **Add Customization Points** —— 标出用户可输入细节或修改提示的位置
5. **Test and Refine** —— 用多种输入试验并据结果打磨

**问答型模板示例**：

```
Context: {context}
Question: {question}
Please provide a concise answer based on the given context. If the answer
is not in the context, say "I don't have enough information to answer this
question."
Answer:
```

> [!note] 考点：模板里的「拒答护栏」
> 上面模板显式要求「**若答案不在 context 中，就说 'I don't have enough information...'**」。这是 [[RAG]] 中抑制幻觉的标准手法：**用模板把"不知道"变成合法输出**，避免模型凭参数记忆编造。

#### 2.2.3 Dynamic Prompt Generation（p50）

**基于用户输入、系统状态或其他变量即时生成 prompt**，实现更灵活、上下文感知的交互。

| # | 环节 | 说明 |
|---|---|---|
| 1 | **Input Analysis** | 分析用户输入/系统变量，决定合适的 prompt 结构与内容 |
| 2 | **Template Selection** | 依据分析结果挑选最合适的模板 |
| 3 | **Variable Insertion** | 把相关信息动态填入模板 |
| 4 | **Context Management** | 必要时跨多轮交互维护与更新上下文 |
| 5 | **Adaptive Prompting** | 依据**先前回复或用户反馈**调整 prompt |

```python
def generate_dynamic_prompt(user_input, context):
    if "summarize" in user_input.lower():
        template = "Summarize the following text in 3 sentences: {text}"
        return template.format(text=context)
    elif "question" in user_input.lower():
        template = "Context: {context}\nQuestion: {question}\nAnswer:"
        return template.format(context=context, question=user_input)
    else:
        return f"Please respond to the following: {user_input}"
```

> [!note] 这是「关键词驱动的意图识别」
> 通过检测 `"summarize"` / `"question"` 关键字选择模板。**缺点：关键词匹配很脆弱**（用户说 "give me a summary" 也能命中，但 "tl;dr" 命中不了）—— 生产上应换成 2.1.4 节的 **RouterChain** 或语义路由。

#### 2.2.4 Prompt Optimization Techniques（p51）

| # | 技术 | 说明 |
|---|---|---|
| 1 | **Iterative Refinement** | 多轮测试与调整，逐步改进 prompt |
| 2 | **A/B Testing** | 对比不同 prompt 变体，挑最有效的 |
| 3 | **Prompt Chaining** | 把复杂任务拆成**一系列更简单的 prompt**，前一个的输出作下一个的输入 |
| 4 | **Few-Shot Learning** | 在 prompt 中**放入相关示例**，引导模型理解与输出 |
| 5 | **Instruction Tuning** | 在「指令 + 对应输出」数据集上[[微调]]语言模型 |
| 6 | **Prompt Ensembling** | 组合多个 prompt / 变体，提升鲁棒性与准确性 |
| 7 | **Temperature and Top-p Sampling Adjustment** | 试验不同采样参数，**平衡创造性与连贯性** |
| 8 | **Prompt Length Optimization** | 在「充分上下文」与「简洁」之间找平衡 |
| 9 | **Error Analysis** | 系统分析模型输出，找错误模式并据此改 prompt |

**Few-shot 示例（p52）**：

```python
from langchain.prompts import FewShotPromptTemplate, PromptTemplate

# Define the example prompt template
example_prompt = PromptTemplate(
    input_variables=["input", "output"],
    template="Input: {input}\nOutput: {output}"
)

# Define the few-shot prompt template
few_shot_prompt = FewShotPromptTemplate(
    examples=[
        {"input": "This film was a complete waste of time. The plot was confusing and the acting was terrible?", "output": "Negative"},
        {"input": "I was blown away by the stunning visuals and compelling storyline. A must-see!", "output": "Positive"},
    ],
    example_prompt=example_prompt,
    prefix="Answer the following questions:\n",
    suffix="{input}\nOutput:",
    input_variables=["input"],
)

# Use the few-shot prompt in your chain
chain = LLMChain(llm=llm, prompt=few_shot_prompt)
result = chain.invoke({"input": "very bad decision to watch that movie"})
print(result)
```

输出：

```python
{'input': 'very bad decision to watch that movie', 'text': ' Negative'}
```

> [!note] `FewShotPromptTemplate` 五参数（必背）
> | 参数 | 作用 |
> |---|---|
> | `examples` | 示例列表，每项是一个 dict（键名与 `example_prompt` 的 `input_variables` 对应） |
> | `example_prompt` | **单个示例**如何渲染的 `PromptTemplate`（此处 `Input: {input}\nOutput: {output}`） |
> | `prefix` | 所有示例**之前**的固定文本（任务说明） |
> | `suffix` | 所有示例**之后**的文本，通常含 `{input}` 占位符引导模型补全 |
> | `input_variables` | 整模板对外暴露的变量（这里是 `["input"]`） |
>
> 渲染顺序：`prefix` + 每个 example 按 `example_prompt` 渲染 + `suffix`。
> 示例数量多时应改用 `ExampleSelector`（如 `SemanticSimilarityExampleSelector`）动态挑最相关的 k 个，避免 prompt 过长。

#### 2.2.5 Managing Prompt Libraries（p53）

Prompt library = **有组织的 prompt 与模板集合**，可便捷访问、版本控制与维护。

| 管理维度 | 做法 |
|---|---|
| **Categorization** | 按任务类型 / 领域 / 应用分类，便于检索 |
| **Version Control** | 用 Git 等 VCS 跟踪变更、保留 prompt 历史 |
| **Documentation** | 每个 prompt 都要有清晰描述、使用说明与**性能指标** |
| **Standardization** | 建立命名约定与格式标准，保持一致性 |
| **Testing Framework** | 自动化 **testing**，保证跨版本的 prompt 质量与表现 |
| **Collaborative Editing** | 用工具支持团队成员协同开发与打磨 prompt |
| **Access Control** | 适当的权限控制，管理谁可查看/编辑/使用哪些 prompt |
| **Integration with Development Workflow** | 把 prompt 管理纳入整体应用开发流程 |

推荐的目录结构：

```
prompt_library/
├── question_answering/
│   ├── general_qa.txt
│   ├── medical_qa.txt
│   └── legal_qa.txt
├── summarization/
│   ├── news_summary.txt
│   └── academic_paper_summary.txt
├── code_generation/
│   ├── python_function.txt
│   └── sql_query.txt
├── creative_writing/
│   ├── story_outline.txt
│   └── character_description.txt
└── README.md
```

> [!note] 为什么要「库化」而非散落代码里
> prompt 是**一等工程资产**：它会随模型版本退化、需要 A/B 对比、需要权限隔离。库化后才有办法做回归测试 —— 这也是 **LangSmith** 提供 Prompt Hub / 数据集评测的动机。

### 2.3 Tools and Function Calling（p54）

#### 2.3.1 Overview of Tools in LangChain（p54）

> [!note] Tool 的本质定义
> Tool = **被元数据包裹的 Python 函数（Python functions wrapped with metadata）**。元数据包含 **name、description、expected inputs**；LangChain 框架**依据这些元数据智能决定何时、如何使用该工具**。
> 它是 LLM 抽象推理能力与**现实世界 / 软件环境中的具体动作**之间的桥梁。

| # | 目的 | 说明 |
|---|---|---|
| 1 | **Extending LLM Capabilities** | 让 LLM 能做自己单独做不了的事：访问实时数据、做计算、调用 API |
| 2 | **Modularization** | 把特定功能封装成工具，代码更模块化、更易维护 |
| 3 | **Flexibility** | 工具可**轻松替换或组合**，形成复杂操作链 |
| 4 | **Abstraction** | 在 LLM 与底层实现细节之间提供抽象层，便于对接多样系统与数据源 |

#### 2.3.2 Built-in Tools and Their Functionalities（p55）

| 类别 | 工具 | 功能 |
|---|---|---|
| **1. Search Tools** | `SerpAPI` | 用 SerpAPI 服务做网页搜索 |
| | `GoogleSearchRun` | 执行 Google 搜索并返回结果 |
| | `WikipediaQueryRun` | 查询维基百科 |
| **2. Data Manipulation** | `PythonREPL` | 执行 Python 代码并返回输出 |
| | `PythonAstREPLTool` | 类似 `PythonREPL`，但**用 AST 做更安全的执行** |
| | `JsonListKeysTool` | 从 JSON 对象中抽取键 |
| **3. File and System** | `ReadFileTool` | 读取文件内容 |
| | `WriteFileTool` | 把内容写入文件 |
| | `ListDirectoryTool` | 列出给定路径下的文件与目录 |
| **4. Math and Calculation** | `MathTool` | 执行数学计算 |
| | `RequestsWrapper` | 发送 HTTP 请求并返回响应 |
| **5. Language Processing** | `TextRequestsWrapper` | 发送基于文本的 HTTP 请求 |
| | `QuerySQLDataBaseTool` | 在数据库上执行 SQL 查询 |
| **6. API Integration** | `OpenWeatherMapQueryRun` | 从 OpenWeatherMap API 获取天气数据 |
| | `ZapierNLARunAction` | 执行 Zapier Natural Language Actions |
| **7. Vector Store** | `VectorStoreQATool` | 用向量库做问答 |
| | `VectorStoreQAWithSourcesTool` | 同上，但**附带来源信息** |

用法示例：

```python
from langchain_community.tools import DuckDuckGoSearchRun

search = DuckDuckGoSearchRun()
search.invoke("Einstein's first name?")
```

输出：

```
"Albert Einstein, the brilliant physicist and Nobel laureate, revolutionized our
understanding of the universe with his theory of relativity and became a symbol of
genius that continues to inspire minds worldwide. Albert Einstein is one of..."
```

> [!note] 工具的两个去处
> ① **交给 agent**（`initialize_agent(tools, llm, ...)`）；② **在应用中单独使用**（直接 `.invoke()`）。
> 注意 `RequestsWrapper` 被原文归在「Math and Calculation」类下，但它实为 HTTP 客户端 —— **分类略牵强**，复习时按功能记即可。

#### 2.3.3 Creating Custom Tools（p57）

> [!info] 建议复习原书图表：第 57 页 - 图 2-2 Step-by-step process for creating a custom tool in LangChain
> 该图给出自定义工具的流水线；核心结论是**工具质量取决于"函数实现 + 元数据（name/description）+ 类型标注"三者的完备程度**，其中 description 直接决定 LLM 是否会正确选中该工具。

**4 步流程**：

1. **Define the Tool Function** —— 写一个执行目标操作的 Python 函数，**接收输入参数并返回结果**
2. **Add Type Hints** —— 用类型标注指定输入/输出类型，**帮助 LangChain 理解如何使用该工具**
3. **Use the `@tool` Decorator** —— 从 LangChain 导入 `@tool` 并应用到函数上，把函数**变成** LangChain 工具
4. **Provide Metadata** —— 在装饰器中指定 `name` 与 `description`，供框架判断何时/如何使用

**方式一：`@tool` 装饰器（简单工具）**

```python
from langchain.tools import tool
from typing import Union

@tool(name="SquareCalculator", description="Calculates the square of a given number")
def calculate_square(number: Union[int, float]) -> Union[int, float]:
    """
    Calculate the square of a given number.
    Args:
        number (Union[int, float]): The number to be squared.
    Returns:
        Union[int, float]: The square of the input number.
    """
    return number**2
```

输出：`100.0`

**方式二：继承 `BaseTool` + Pydantic `args_schema`（复杂工具，p59）**

```python
from langchain.tools import BaseTool
from pydantic import BaseModel, Field
from typing import Optional, Type

class FactorialInput(BaseModel):
    number: int = Field(..., description="The number to calculate the factorial of")

class FactorialTool(BaseTool):
    name: str = "FactorialCalculator"
    description: str = "Calculates the factorial of a given non-negative integer"
    args_schema: Optional[Type[BaseModel]] = FactorialInput

    def _run(self, number: int) -> int:
        if number < 0:
            raise ValueError("Factorial is only defined for non-negative integers")
        result = 1
        for i in range(1, number + 1):
            result *= i
        return result

    async def _arun(self, number: int) -> int:
        # For async execution
        return self._run(number)

tool = FactorialTool()
tool.run({"number": 5})
```

输出：`120`

> [!note] 两种自定义工具方式对比
> | 维度 | `@tool` 装饰器 | 继承 `BaseTool` |
> |---|---|---|
> | 适用场景 | 简单、单参数函数 | 复杂输入、需**结构化参数校验** |
> | 输入 schema | 由**类型标注**推导 | 显式声明 `args_schema: Type[BaseModel]`（Pydantic） |
> | 字段级描述 | 无（只有工具级 description） | **有**：`Field(..., description="...")`，逐参数说明 |
> | 异步 | 需自行定义 async 函数 | 重写 `_arun` |
> | 必实现方法 | 无 | `_run`（同步）+ 可选 `_arun`（异步） |

**自定义工具 4 条最佳实践（p60）**：

- 提供**清晰简洁**的工具 description
- 用 **type hints** 保证输入校验
- 在工具函数内部**处理潜在错误与边界情况**
- 复杂工具应同时实现同步 `_run` 与异步 `_arun`

#### 2.3.4 Integrating External APIs As Tools（p60）

> [!info] 建议复习原书图表：第 60 页 - 图 2-3 Integrating external APIs as tool in LangChain
> 该图展示「API 客户端 → 包装类 → @tool 暴露 → Agent 调用」的链路；核心结论是**外部 API 必须先封装成"认证 + 请求构造 + 响应解析"三合一的对象，再降级为工具**，否则 LLM 直接面对原始 HTTP 细节会极易出错。

**5 步流程**：

1. **Choose an API Client Library** —— 可用内置 `requests`；但**异步用 `aiohttp`、同步异步兼顾用 `httpx`** 通常更受青睐（功能与性能更好）
2. **Create an API Wrapper Class** —— 封装 API 功能，**处理认证、请求构造、响应解析**
3. **Define Tool Functions** —— 在包装类中创建方法，对应想暴露的具体端点/功能
4. **Use the `@tool` Decorator** —— 给要暴露的方法加装饰器，提供合适的 name / description
5. **Handle Errors and Rate Limiting** —— 错误处理 + **尊重 API 的限流**，保证工具健壮运行

**示例：天气 API 工具（p61）**

```python
import httpx
from langchain.tools import BaseTool
from pydantic import BaseModel

class WeatherTool(BaseTool):
    name: str = "WeatherInfo"
    description: str = "Fetch current weather information for a specified city"

    def _run(self, city: str) -> str:
        """Fetch current weather information for a specified city."""
        try:
            url = "https://api.exampleweather.com/current"   # Hypothetical URL
            params = {"city": city, "apiKey": "your_api_key"}  # Assume API key is required
            response = httpx.get(url, params=params)
            response.raise_for_status()
            data = response.json()
            weather_condition = data["weather"]["condition"]
            temperature = data["weather"]["temperature"]
            return f"Current weather in {city}: {weather_condition}, Temperature: {temperature}°C"
        except httpx.HTTPStatusError as e:
            return f"Error: Unable to fetch weather data. Status code: {e.response.status_code}"
        except KeyError:
            return "Error: Unexpected response format from the weather API"
        except Exception as e:
            return f"An unexpected error occurred: {str(e)}"

    async def _arun(self, city: str) -> str:
        """Asynchronous version of the weather fetching tool."""
        try:
            async with httpx.AsyncClient() as client:
                url = "https://api.exampleweather.com/current"
                params = {"city": city, "apiKey": "your_api_key"}
                response = await client.get(url, params=params)
                response.raise_for_status()
                data = response.json()
                weather_condition = data["weather"]["condition"]
                temperature = data["weather"]["temperature"]
                return f"Current weather in {city}: {weather_condition}, Temperature: {temperature}°C"
        except httpx.HTTPStatusError as e:
            return f"Error: Unable to fetch weather data. Status code: {e.response.status_code}"
        except KeyError:
            return "Error: Unexpected response format from the weather API"
        except Exception as e:
            return f"An unexpected error occurred: {str(e)}"
```

在应用中使用：

```python
weather_tool = WeatherTool(api_key="your_weather_api_key")
tools = [weather_tool]

# Use the tools in your agent or chain
agent = initialize_agent(tools, llm, agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION, verbose=True)
agent.run("What's the weather like in London?")
```

> [!warning] 三处需要警惕
> 1. URL `https://api.exampleweather.com/current` 与 key `"your_api_key"` 均为**占位符**，需换成真实 provider（OpenWeatherMap / WeatherAPI）。
> 2. `WeatherTool(api_key="your_weather_api_key")` —— 但 `WeatherTool` 类**并未声明 `api_key` 字段**（Pydantic 模型会拒绝未声明的字段）。类定义与实例化代码不匹配。
> 3. `_run` 里的 `apiKey` 是硬编码字符串，未使用传入的 `api_key`。
>
> **错误处理兜底策略值得学**：`HTTPStatusError`（HTTP 层）→ `KeyError`（响应格式不符）→ `Exception`（兜底），每层**都返回可读字符串而非抛异常**，这样 agent 能把错误当作观察结果继续推理。

**集成外部 API 的 6 条最佳实践（p63）**：

- 用**环境变量或安全的密钥管理**保存 API key
- 实现正确的错误处理并给出**信息充分的错误消息**
- 对**瞬时故障**实现重试
- 并发场景用异步方法 `_arun` 提升性能
- **尊重 API 限流**，实现合适的节流机制
- 适时**缓存响应**，减少 API 调用、提升性能

#### 2.3.5 Function Calling: Enhancing LLM Capabilities（p64）

Function calling 让 LLM 以**更结构化、更可控**的方式与预定义函数/工具交互，显著提升执行特定任务、访问外部数据、生成更准确且上下文相关回复的能力。

> [!note] Function Calling 三大组成部件
> 1. **Function Definitions** —— LLM 可调用的函数的**规格说明**：名称、描述、预期参数
> 2. **LLM Integration** —— LLM 经过训练/微调，**能识别何时使用**这些函数并**正确格式化输入**
> 3. **Execution Environment** —— 能**解释 LLM 的函数调用并真正执行**对应函数/工具的系统

**方式 1：使用 LangChain 的 Tool System（p64）**

```python
from langchain.agents import initialize_agent, Tool
#  from langchain.llms import OpenAI

def get_weather(location):
  return f"The weather in {location} is Summer."

tools = [
    Tool(
        name="WeatherTool",
        func=get_weather,
        description="Useful for getting weather information for a specific location"
    )
]

llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")
agent = initialize_agent(tools, llm, agent="zero-shot-react-description", verbose=True)
agent.run("What's the weather like in India?")
```

> [!note] `Tool` 命名式构造三要素
> `name=`、`func=`（可调用对象）、`description=`（**"Useful for ..." 句式**，这是 ZERO_SHOT_REACT_DESCRIPTION agent 的约定写法）。
> `initialize_agent(tools, llm, agent=..., verbose=True)` 中的 `agent` 参数接受字符串（如 `"zero-shot-react-description"`）或 `AgentType` 枚举。

**方式 2：Chained Function Calls —— 链式函数调用（p65）**

```python
from langchain.prompts import ChatPromptTemplate
from langchain.chains import LLMChain

llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")

prompt = ChatPromptTemplate.from_template(
    "Given the weather: {weather}, suggest an appropriate outfit."
)
weather_chain = LLMChain(llm=llm, prompt=prompt)
outfit_chain = LLMChain(llm=llm, prompt=ChatPromptTemplate.from_template(
    "Describe the outfit: {outfit}"
))

def get_outfit_recommendation(location):
    weather = get_weather(location)
    outfit = weather_chain.run(weather=weather)
    return outfit_chain.run(outfit=outfit)

result = get_outfit_recommendation("India")
```

输出：`Bright colors and bold patterns are popular in Indian fashion, so don't be afraid to embrace them!`

> [!warning] 原文描述与代码不符
> 正文说 "The first chain (`weather_chain`) **determines an outfit given weather conditions**"，但 `weather_chain` 的模板正是这句（`Given the weather: {weather}, suggest an appropriate outfit.`）—— 所以**两条链做的是同一件事（都在给穿搭建议）**，第二步 `outfit_chain` 只是对上一步结果再做一次描述/细化。正文把它描述成两个不同的职责，容易误导。
> 另外 `get_outfit_recommendation` 调用的是 `get_weather(location)`，而 `get_weather` 定义在**上一页的独立代码块**里，两段代码并不连贯。

**方式 3：Dynamic Function Generation —— 动态生成函数（p66）**

```python
import json
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")

function_generator_prompt = PromptTemplate(
    input_variables=["context"],
    template="Based on the following context, generate a JSON specification for a function that would be useful: {context}\nEnsure the output is a single, valid JSON object."
)
function_generator_chain = LLMChain(llm=llm, prompt=function_generator_prompt)

def generate_dynamic_function(context):
    function_spec = function_generator_chain.run(context=context)
    try:
        # Attempt to parse JSON, handle errors gracefully
        return json.loads(function_spec)
    except json.JSONDecodeError as e:
        print(f"Error decoding JSON: {e}\nRaw output: {function_spec}")
        return None   # Or handle the error differently

context = "The user is asking about financial calculations related to mortgages."
dynamic_function = generate_dynamic_function(context)
```

输出：

```python
{'functionName': 'calculateMortgage',
 'description': 'This function calculates various financial values related to mortgages.',
 'parameters': [{'name': 'principal', ............ principal and interest.'}}}
```

> [!note] 关键技巧
> 模板末尾那句 **`"Ensure the output is a single, valid JSON object."`** 是原文特意追加的指令 —— 没有它，LLM 常会附带解释性文字导致 `json.loads` 失败。
> 稳健做法：解析失败时**打印原始输出**并返回 `None`，而不是让异常冒泡。

**方式 4：Meta-Learning for Function Calling（p67）**

让 LLM 通过 `ConversationChain` + `ConversationBufferMemory` 在会话中**逐步改进函数调用能力**。

```python
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain
from langchain.chat_models import ChatOpenAI

llm = AzureOpenAI(deployment_name="<Azure deployment name>", model_name="<Model name>")
memory = ConversationBufferMemory()
conversation = ConversationChain(llm=llm, memory=memory, verbose=True)

def meta_function_caller(query, available_functions):
    # 1. Provide context and ask for function choice
    conversation.predict(
        input=f"Query: {query}\nAvailable functions: {', '.join(available_functions)}"
    )
    # 2. Get the function choice (extract from response if needed)
    function_choice_response = conversation.predict(input="Which function should be called for this query?")
    function_choice = function_choice_response.strip()
    # You might need more sophisticated logic to extract the function name reliably
    # 3. Validate function choice (optional but recommended)
    if function_choice not in available_functions:
        print(f"Warning: Invalid function choice '{function_choice}'.")
        # Handle invalid choice, e.g., reprompt or choose a default
    return function_choice

query = "What is the stock that I can buy for $1000 over 5 years at 5% annual rate?"
available_functions = ["calculate_compound_interest", "get_stock_price", "convert_currency"]
chosen_function = meta_function_caller(query, available_functions)
```

> [!warning] 可靠性缺陷（原文自己承认）
> 注释写明 "You might need more sophisticated logic to extract the function name reliably" —— 因为 `.strip()` 后拿到的仍是**整句自然语言回复**，很难与 `available_functions` 精确匹配。因此第 3 步的 `if function_choice not in available_functions` **几乎总会触发警告**。
> 正确做法：用 **Output Parser**（第 3 章）或原生 function calling / tool calling 让模型**结构化输出函数名**，而不是靠字符串 strip。

**方式 5：Multi-step Reasoning —— 多步推理（p68）**

```python
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

reasoning_prompt = PromptTemplate(
    input_variables=["query", "available_functions"],
    template="Query: {query}\nAvailable functions: {available_functions}\nBreak down the steps needed to answer this query using the available functions."
)
reasoning_chain = LLMChain(llm=llm, prompt=reasoning_prompt)

def multi_step_function_calling(query, available_functions):
    steps = reasoning_chain.run(query=query, available_functions=available_functions)
    # Implement logic to execute each step and aggregate results
    return steps

query = "What's the price difference between Apple and Microsoft stocks over the last month?"
available_functions = ["get_stock_price", "calculate_percentage_change", "get_date_range"]
execution_plan = multi_step_function_calling(query, available_functions)
```

模型给出的执行计划：

```
Step 1: Use the get_date_range function to get the date range of the last month.
Step 2: Use the get_stock_price function to get the stock prices of Apple and
        Microsoft on the starting and ending dates of the last month.
Step 3: Calculate the percentage change of Apple and Microsoft stocks using the
        calculate_percentage_change function.
Step 4: Subtract the percentage change of Apple from the percentage change of
        Microsoft to find the price difference between the two stocks.
Step 5: Print or display the result to the user.
```

> [!note] 五种 Function Calling 手法对比
> | 手法 | 谁决定调用 | 结构化程度 | 典型场景 |
> |---|---|---|---|
> | ① Tool System + Agent | **LLM 自主**（ReAct 循环） | 中（靠 description） | 通用 agent |
> | ② Chained Function Calls | **开发者硬编码顺序** | 高 | 固定流水线 |
> | ③ Dynamic Function Generation | LLM 生成规格 → `json.loads` | 中（依赖 JSON 合规） | 运行时扩展能力 |
> | ④ Meta-Learning | LLM + 会话记忆迭代选择 | **低**（靠文本抽取） | 实验性 |
> | ⑤ Multi-step Reasoning | LLM **先规划再执行** | 中 | 需要分解的复杂查询 |
>
> ⑤ 的"先出计划再执行"就是第 8 章 **Plan-and-Execute 架构**的雏形。

**Function Calling 最佳实践（p70）**

| 实践 | 说明 |
|---|---|
| **Clear Function Descriptions** | 为每个函数提供**详细且无歧义**的描述，帮 LLM 判断何时/如何用 |
| **Type Checking and Validation** | 对参数做**严格类型检查与输入校验**，防错与意外行为 |
| **Graceful Error Handling** | 函数要优雅处理错误，并返回**LLM 能理解并据此行动**的信息性错误消息 |
| **Versioning** | 给函数做版本管理，应对随时间的变化并保证与不同 LLM 版本兼容 |
| **Monitoring and Logging** | 全面监控与记录函数调用，跟踪使用模式、发现潜在问题、优化性能 |
| **Security Considerations** | 输入清洗 + 访问控制，尤其涉及**敏感操作或数据**时 |
| **Continuous Improvement** | 定期分析 LLM 的函数调用行为，用洞察反哺函数定义 |

### 2.4 Key Takeaways（p71）

- **Chains** 是 LangChain 的**基础构建块**，让 LLM 具备**顺序逻辑**
- **Prompt templates** 使 LLM prompt 可**复用与参数化**，跨应用共享
- **Chains + Prompt templates** 组合 → 构建**模块化、可维护、可扩展**的 LLM 工作流

> [!tip] 承上启下（p71）
> 第 3 章转向更高级的组件：**output parsers**（结构化模型输出）、**memory modules**（跨交互保留上下文）、**embeddings + vector stores**（语义搜索）；然后是 **agents**、**callback system**、**chat models vs LLMs**、**LCEL**。

## 第 3 章 Advanced Components and Integrations（p72）

> [!abstract] 本章主线
> 第 2 章给了「链 + 提示 + 工具」的地基，第 3 章补齐**生产级动态应用**所需的高级件：
> **Output Parser（把非结构化输出变结构化）→ Memory（跨交互保留上下文）→ Embeddings & Vector Stores（语义检索）→ Agents（自主决策）→ Callbacks（可观测钩子）→ Chat Models vs LLMs → LCEL（统一组合语法）**。

### 3.1 Output Parser（p73）

> [!note] 定义
> Output parser 负责**接收 LLM 生成的输出，并把它转换成更适合下游任务的格式**。在用 LLM 生成结构化数据、或规范化 chat model / LLM 输出时尤其有用。

Output parsers 的三大存在理由：

| 用途 | 说明 |
|---|---|
| **Generating Structured Data** | 从 LLM 的非结构化回复中**抽取** JSON / XML / CSV 等结构化输出 |
| **Normalizing Outputs** | 保证**不同 LLM 或 chat model** 输出的一致性 |
| **Error Handling** | **包裹其他 parser**，在解析出错时修复或重试 |

#### 3.1.1 Types of Output Parsing（p73）

> [!note] 8 种 Output Parser 全表（必背）
> | # | Parser | 支持流式 | 有格式指令 | 会调 LLM | 用例 |
> |---|---|---|---|---|---|
> | 1 | **Str Parser** | ✅ Yes | ❌ | ❌ | 从各种消息格式中抽取**原始文本**，如从聊天日志中截取相关片段 |
> | 2 | **JSON Parser** | ✅ Yes | ✅ Yes | ❌ | 生成 **JSON** 结构化数据；常用于对接 API 或存入 NoSQL 数据库 |
> | 3 | **XML Parser** | ✅ Yes | ✅ Yes | ❌ | 需要产出 **XML** 的场景，如遗留系统或特定集成 |
> | 4 | **CSV Parser** | ✅ Yes | ✅ Yes | ❌ | **表格数据**，或准备给电子表格软件用的输出 |
> | 5 | **OutputFixing Parser** | — | — | ✅ **Yes** | 错误处理：包裹另一个 parser，出错时**让 LLM 修正输出** |
> | 6 | **RetryWithError Parser** | — | — | ✅ **Yes** | 类似 OutputFixing，但**额外带上原始输入与错误信息**，改进重试 |
> | 7 | **Pydantic Parser** | — | ✅ Yes | ❌ | 转成 **Pydantic 模型**，适合需要**严格数据校验**的应用 |
> | 8 | **YAML Parser** | — | ✅ Yes | ❌ | 类似 Pydantic 但编码为 **YAML**，适合配置文件偏好 YAML 的场景 |

> [!warning] 易错点：只有 5、6 两种会「调 LLM」
> `OutputFixingParser` 与 `RetryWithErrorParser` 是**包装器（wrapper）**，它们本身不解析，而是包住另一个 parser；解析失败时**再发一次 LLM 请求**。这意味着**成本与延迟都会翻倍**，不要把默认路径建成依赖它们的路径。

#### 3.1.2 Choosing the Right Parser（p75）

> [!info] 建议复习原书图表：第 75 页 - 图 3-1 Selecting the appropriate parser
> 该图是解析器选择决策树；核心结论是**选择依据只有一个——下游消费者需要什么格式**：人读用 Str，程序读用 JSON，表格用 CSV，强校验用 Pydantic/YAML，而"要不要容错"是正交的第二维决策（用 OutputFixing/RetryWithError 包一层）。

| 需求 | 选型 |
|---|---|
| 需要原始文本 | **Str parser** |
| 结构化 JSON 数据 | **JSON parser** |
| XML 输出 | **XML parser** |
| 表格数据 | **CSV parser** |
| 健壮的错误处理 | **OutputFixing** 或 **RetryWithError** parser |
| 严格数据校验 | **Pydantic** 或 **YAML** parser |

#### 3.1.3 Structured Output Parsing（p75）

| 组件 | 说明 |
|---|---|
| **`StructuredOutputParser`** | 按**预定义 schema** 从 LLM 回复中抽取信息。开发者定义 `ResponseSchema`，指定**期望的键及其数据类型**，确保模型输出遵循特定结构。**当输出含多个字段、或内置 parser 无法满足结构要求时尤其有用** |
| **`PydanticOutputParser`** | 借助 **Pydantic 模型**对 LLM 回复施加**类型安全与校验**。保证输出严格符合定义的模型 schema，适合**数据完整性至关重要**的应用 |
| **Schema Definition** | 定义输出该如何组织。每个 schema 由**键值对**组成：key 是字段名，并带**关联描述与期望数据类型**（如 string、integer） |

**Practical Applications（p76）**

| 场景 | 说明 |
|---|---|
| **Data Extraction** | 从 LLM 回复中抽取姓名、日期或其他实体，解析成结构化格式，供数据库或 API 使用 |
| **Custom Formatting** | 通过 `get_format_instructions()` 等方法指导 LLM 如何格式化回复 |
| **Complex Workflows** | 集成到复杂工作流中，构建能处理复杂任务且输出**有序可用**的健壮应用 |
| **Chatbot applications** | 保持一致的输出格式，提升用户体验并便于数据处理 |

**示例代码（p77）**

```python
from langchain.output_parsers import StructuredOutputParser, ResponseSchema
from langchain_openai import AzureOpenAI
from langchain import PromptTemplate, LLMChain

# Define response schemas
response_schemas = [
    ResponseSchema(name="answer", description="Answer to the user's question"),
    ResponseSchema(name="fact", description="An interesting fact about the answer")
]

# Initialize the parser
output_parser = StructuredOutputParser.from_response_schemas(response_schemas)

# Get formatting instructions for prompts
format_instructions = output_parser.get_format_instructions()

# Example usage with an LLM
llm = AzureOpenAI(deployment_name="<LLM Deployment Name>", model_name="<Model Name>")

# Create a prompt template
prompt_template = PromptTemplate(
    template="What is the powerhouse of the cell? {format_instructions}",
    input_variables=["format_instructions"],
)
prompt = prompt_template.format(format_instructions=format_instructions)

# Create an LLMChain to integrate the parser
chain = LLMChain(llm=llm, prompt=prompt_template, output_parser=output_parser)

# Run the chain to get structured output
structured_output = chain.invoke(input=format_instructions)
print(structured_output)
```

输出：

```python
{'answer': 'The powerhouse of the cell is the mitochondria.',
 'fact': 'Mitochondria have their own DNA and can reproduce independently within a cell.'}
```

> [!note] 标准套路（三步）
> ① `ResponseSchema(name=..., description=...)` 列表 → ② `StructuredOutputParser.from_response_schemas(...)` → ③ `parser.get_format_instructions()` 塞进 prompt 的 `{format_instructions}` 占位符。
> **`description` 会原样进入格式指令，等于在给 LLM 讲字段含义，写得好不好直接决定抽取质量。**

#### 3.1.4 Custom Output Parsers for Specific Data Formats（p78）

**何时需要自定义 parser**：

- 模型输出需**符合特定 schema 或数据结构**
- 要处理**复杂或领域专属格式**，如 SQL 查询、JSON payload、结构化 CSV
- 需要**校验与清洗**模型输出，供下游应用或 API 使用

**实现方式**：实现 `BaseOutputParser` 类或**继承现有 parser**，并重写 `parse` 与 `get_format_instructions`。

| 关键方法 | 职责 |
|---|---|
| **`parse`** | 定义**如何把原始输出加工成目标格式** |
| **`get_format_instructions`** | 提供**语言模型应遵循的指令**，使其按预期格式产出 |

> [!warning] 原文笔误
> 方法名在正文里写作 `get_format_instructions()`，但在"Key Methods"列表中换行断成 `get_format_` + `instructions`（PDF 断行）。**正确方法名是 `get_format_instructions`**。

##### Creating a Custom Output Parser（p78）

**Example 1: Parsing JSON data（p79）**

```python
from langchain.schema import BaseOutputParser
import json

class JSONOutputParser(BaseOutputParser):
    def parse(self, text: str):
        try:
            return json.loads(text)
        except json.JSONDecodeError as e:
            raise ValueError(f"Failed to parse JSON: {e}")

    def get_format_instructions(self) -> str:
        return "Provide the output in a valid JSON format."

# Usage
parser = JSONOutputParser()
# Example raw output
model_output = '{"name": "Alice", "age": 30}'
parsed_data = parser.parse(model_output)
print(parsed_data)
```

输出：`{'name': 'Alice', 'age': 30}`

**Example 2: Handling SQL Queries（p79）**

```python
class SQLParser(BaseOutputParser):
    def parse(self, text: str):
        if not text.lower().startswith("select"):
            raise ValueError("Invalid SQL query. Expected a SELECT statement.")
        return text.strip()

    def get_format_instructions(self) -> str:
        return "Generate a valid SQL SELECT query."

# Usage
parser = SQLParser()
model_output = "SELECT * FROM users WHERE age > 25;"   # Example raw output
parsed_sql = parser.parse(model_output)
print(parsed_sql)
```

> [!note] `SQLParser` 的安全含义
> 只放行以 `SELECT` 开头的语句 —— 这是**防止 LLM 生成 `DROP` / `DELETE` 破坏性 SQL** 的最低成本护栏。第 8 章的 Text-to-SQL agent 会再次用到这个思路。

#### 3.1.5 Error Handling in Output Parsing（p80）

**Common Issues in Output Parsing**

| 问题 | 描述 |
|---|---|
| **Invalid Formats** | 模型输出不符合预期 schema（如畸形 JSON、语法错误） |
| **Incomplete Outputs** | 因 **token 上限**或其他原因导致回复被截断 |
| **Ambiguity** | 输出含糊不清，使解析不可靠 |
| **Logical Errors** | **语法正确**但不满足应用的逻辑要求 |

**Structured Output Validation**：用 **Pydantic** 等工具定义 schema 并校验输出，不匹配时**抛出错误**。

**Best Practices（p81）**

- **Precise Prompts** —— 明确指示模型按特定格式输出，降低解析错误概率
- **Extensive Testing** —— 用**多种模型输出（含边界情况）**测试 parser
- **Graceful Degradation** —— 让 parser 与链能处理错误而**不破坏用户体验**
- **Use Validation Libraries** —— 用 Pydantic 做 schema 校验，保证结构化输出
- **Monitor and Iterate** —— 在生产中**持续监控解析错误**并迭代 prompt 与 parser

**用 `OutputParserException` 做规范报错（p81）**

```python
from langchain.schema import BaseOutputParser
from langchain.schema.output_parser import OutputParserException

class MyCustomParser(BaseOutputParser):
    def parse(self, text: str) -> str:
        if not isinstance(text, str):
            raise OutputParserException("Expected string input")
        if not text.startswith("Result:"):
            raise OutputParserException("Output must start with 'Result:'")
        return text.split("Result:", 1)[1].strip()

# Example usage
parser = MyCustomParser()
try:
    parsed_output = parser.parse("Result: This is valid output")
    print(f"Success: {parsed_output}")
except OutputParserException as e:
    print(f"Error: {e}")
```

> [!note] 为什么用 `OutputParserException` 而不是 `ValueError`
> `OutputParserException` 是 LangChain 的**约定异常类型**：框架（尤其 `OutputFixingParser` / `RetryWithErrorParser`）会**专门捕获它**来决定是否触发修复/重试，并能携带 `llm_output` 供重试时参考。抛 `ValueError` 则这些机制无法接住。

#### 3.1.6 Integrating Parsers with Chains and Models（p82）

集成带来的四点收益：

| 收益 | 说明 |
|---|---|
| **Structured Outputs** | 把原始模型输出转成 JSON、dict 或领域专属格式 |
| **Validation** | 确保输出符合要求的 schema/结构 |
| **Automation** | 自动处理输出解析，简化下游处理 |
| **Error Handling** | 构建**带 fallback 机制**的健壮流水线 |

**Steps to Integrate Parsers with Chains**：

1. **Define the parser**
2. **Implement a parser** —— 继承 `BaseOutputParser` 或直接用 `PydanticOutputParser` 等预置 parser
3. **Provide format instructions** —— parser 通常提供 `get_format_instructions` 方法
4. （同上，告诉模型如何组织输出）
5. **Integrate with PromptTemplate** —— 把格式指令放进 prompt
6. （同上，引导模型产出目标格式）
7. **Use the chain**
8. **Pass the parser to the chain** —— 让链自动解析并校验模型输出

> [!warning] 原文编号瑕疵
> p82 的 "Steps to Integrate Parsers with Chains" 列了 **8 条编号**，但其中第 4、6、8 条其实是**对第 3、5、7 条的说明文字**（"Parsers often include a get_format_instructions method..." / "Use the parser's format instructions in the prompt..." / "Pass the parser to the chain..."），被误编成了独立步骤。**实质只有 4 步：定义 parser → 取格式指令 → 注入 PromptTemplate → 交给链。**

**Code Implementation: With LCEL（p83）**

```python
# With LCEL
from langchain.prompts import ChatPromptTemplate
from langchain.chat_models import ChatOpenAI   # Or your preferred LLM
from langchain.schema.runnable import RunnablePassthrough

# Assuming JSONOutputParser is defined as in your previous code
# Define the prompt template
prompt_template = ChatPromptTemplate.from_template(
    "Extract data in the following format: {format_instructions}\n{input}"
)

# Initialize the model
llm = AzureOpenAI(deployment_name="<LLM Deployment Name>", model_name="<Model Name>")

# Build the LCEL chain
chain = (
    RunnablePassthrough()      # Pass the input through
    | prompt_template          # Apply the prompt template
    | llm                      # Invoke the LLM
    | JSONOutputParser()       # Parse the output using your custom parser
)

# Example usage:
input_data = "Extract the name and age of the person from this text: Sachin is 51 years old."
output = chain.invoke(
    {"input": input_data, "format_instructions": '{"name": "string", "age": "integer"}'}
)
print(output)   # Parsed JSON data
```

输出：`{'name': 'Sachin', 'age': 51}`

> [!note] 这里第一次完整展示 LCEL 形态
> `RunnablePassthrough() | prompt_template | llm | JSONOutputParser()` —— **管道符 `|` 把每个 Runnable 串成 `RunnableSequence`**。数据流：dict → prompt → 模型消息 → 解析成 dict。
> 注意 `format_instructions` 在这里是**手写 JSON 字符串**传入的；实践中应改用 `parser.get_format_instructions()` 自动生成。
> 原文提示：不用 LCEL 的实现方式见配套 notebook。

### 3.2 Memory Components（p84）

> [!note] 定位
> Memory 是让** conversational AI 系统跨交互保持上下文与连贯性**的关键组件。LangChain 集成多种记忆管理方式，以提升 chatbot 与虚拟助手的性能与用户体验。

#### 3.2.1 Understanding the Role of Memory in LangChain（p84）

有效的记忆管理包含两件事：

| 环节 | 说明 |
|---|---|
| **Storing Information** | 记忆模块**记录所有聊天交互**，可存为多种格式 —— 从**临时列表到持久化数据库**。这种灵活性让开发者按应用需求选择存储方式 |
| **Retrieving Information** | 不只是存储，还包括**设计算法来解释所存数据**。例如高级系统可能**摘要历史消息**或**识别与当前对话相关的关键实体** |

#### 3.2.2 Types of Memory in LangChain（p84）

| 类型 | 说明 |
|---|---|
| **Conversational Memory** | 记住**进行中对话**的细节，使交互**连续且相关** |
| **Buffer Memory** | **临时存储**聊天消息，可在后续交互中取回使用 |
| **Entity Memory** | 专注于**保留对话中提到的实体信息**，让模型后续能恰当引用它们 |

> [!note] 补充：本书后面实际用到的具体类
> `ConversationBufferMemory`（全量历史）、`ConversationSummaryMemory`（摘要）、`ConversationTokenBufferMemory`（按 token 截断）、`ConversationSummaryBufferMemory`（混合）、`ConversationBufferWindowMemory`（窗口 k 轮，第 4 章用到）。
> 选择口诀：**要完整 → Buffer；要省 token → Summary；要硬上限 → TokenBuffer；既要又要 → SummaryBuffer。**

#### 3.2.3 Implementing Memory in Chains and Agents（p85）

**通用 4 步**：

1. **Select the Appropriate Memory Class** —— 按需求选型：完整历史用 `ConversationBufferMemory`；摘要上下文用 `ConversationSummaryMemory`
2. **Initialize the Memory Component** —— 创建实例并配置参数，如 **memory key、window size、token limit**
3. **Integrate Memory with the Chain** —— 把记忆组件接入链，确保它在交互的**合适阶段读取与写入**记忆
4. **Manage Memory During Interactions** —— 每次交互用新的输入输出**更新记忆**，保持上下文准确且相关

##### Memory in Chains（p85）

```python
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain
from langchain.llms import OpenAI
from langchain.schema.runnable import RunnablePassthrough

# Initialize the OpenAI LLM
llm = AzureOpenAI(deployment_name="<LLM Deployment Name>", model_name="<Model Name>")

# Initialize memory
memory = ConversationBufferMemory()

# Create a conversation chain with memory - use ConversationChain instead
conversation_chain = ConversationChain(
    llm=llm,
    memory=memory,
    verbose=True    # Optional: set to True to see the chain's internal workings
)

# Interact with the chain
print(conversation_chain.predict(input="Hi! What is LangChain?"))
print(conversation_chain.predict(input="Can you explain its memory components?"))
print(conversation_chain.predict(input="What did I just ask you?"))
```

输出：

```
> Finished chain.
 You asked me to explain the memory components of LangChain. Is there
anything else you would like to know about the platform? I have a vast
amount of information about it and I am happy to share.
```

> [!note] `ConversationChain` 三参数
> `llm=`、`memory=`、`verbose=`。交互入口是 **`.predict(input=...)`**。
> `ConversationChain` 是 LangChain 里**最简单的带记忆链**：它内置默认 prompt（含 `{history}` 与 `{input}`），因此**不需要你自己写模板** —— 这是它方便也是它不灵活的地方。

##### Memory in Agents（p87）

```python
from langchain.memory import ConversationSummaryMemory
from langchain.agents import initialize_agent, Tool
from langchain.llms import OpenAI

# Initialize memory
memory = ConversationSummaryMemory(llm=OpenAI())

# Define tools for the agent
tools = [
    Tool(
        name="Search",
        func=lambda query: f"Searching for {query}...",
        description="Simulates a search engine."
    )
]

# Create an agent with memory
llm = OpenAI(temperature=0)
agent = initialize_agent(
    tools=tools,
    llm=llm,
    agent="chat-zero-shot-react",
    memory=memory,
    verbose=True
)

# Interact with the agent
print(agent.run("What is LangChain?"))
print(agent.run("Can you help me search for examples of memory in LangChain?"))
print(agent.run("What did I ask you earlier?"))
```

输出：

```
> Finished chain.
The question you asked before this was "What was the question I asked before this?"
```

> [!warning] 原文输出明显异常（复习时当反面案例）
> 问的是 "What did I ask you earlier?"，模型却回答 "The question you asked before this was **'What was the question I asked before this?'**" —— 这是**自我引用式的错误循环**，说明 `ConversationSummaryMemory` 在**三轮连续 `agent.run()`（每次都是独立 run）**下把上一轮的提问本身当成了历史。
> 根因：`ConversationSummaryMemory` **每次写入都要调用一次 LLM 做摘要**，摘要质量直接决定回忆准确性；且 agent 的 `run()` 与链的 `predict()` 对 memory 的读写时机不同。
> 实践建议：多轮会话应**复用同一个 chain/agent 实例**并在同一次会话中调用，或用外部持久化记忆（见 3.2.4）。

> [!note] 两个 agent 类型字符串
> - `"zero-shot-react-description"`（第 2 章）—— 基于 **tool description** 的 ReAct，**用于 LLM**
> - `"chat-zero-shot-react"`（本节）—— **chat 模型**版的 ReAct，配合 memory 使用

#### 3.2.4 Managing Long-Term Memory and Context（p88）

目标：**在长时间跨度内保留会话上下文，同时不超出 token 或计算上限**。

**策略 1：Memory Summarization —— 记忆摘要（p88）**

- 不存储每一条消息，而是把**较旧的消息摘要成简洁描述**
- 摘要**保留要点**同时**缩减记忆体积**

```python
from langchain.memory import ConversationSummaryMemory
from langchain.llms import OpenAI
from langchain.chains import ConversationChain

llm = AzureOpenAI(deployment_name="<LLM Deployment Name>", model_name="<Model Name>")
memory = ConversationSummaryMemory(llm=llm)
conversation = ConversationChain(llm=llm, memory=memory)

print(conversation.run("Tell me about LangChain."))
print(conversation.run("What did we discuss earlier?"))
```

输出：

```
LangChain is a blockchain platform that focuses on language and communication.
It was founded in 2018 by a team of language experts and blockchain developers…
```

> [!warning] 这个输出是[[幻觉]]（hallucination）
> 模型把 LangChain 说成 "a **blockchain** platform ... founded in 2018 by a team of language experts and blockchain developers" —— **与事实完全不符**（LangChain 是 2022 年 Harrison Chase 发布的 LLM 应用框架，与区块链无关）。
> 说明两点：① `ConversationSummaryMemory` 会**放大并固化**早期错误（错误进了摘要，后续每轮都被引用）；② 摘要是有损压缩，**摘要一旦错就无可挽回**。

**策略 2：Using Token-Limited Memory —— token 上限（p89）**

- `ConversationTokenBufferMemory` **跟踪 token 用量**，达到阈值后**截断旧消息**
- 确保**不超 LLM 的 token 限制**

```python
from langchain.memory import ConversationTokenBufferMemory
from langchain.chains import ConversationChain
from langchain.llms import OpenAI

# Initialize memory with token limit
memory = ConversationTokenBufferMemory(max_token_limit=100)
conversation = ConversationChain(llm=OpenAI(temperature=0), memory=memory)

print(conversation.run("Explain memory components in LangChain."))
print(conversation.run("What are the benefits of token buffer memory?"))
print(conversation.run("What if we do not use token buffer memory?"))
```

输出：

```
The LangChain AI system utilizes various memory components in order to store and
process information. These include a central processing unit (CPU), random access
memory (RAM), and solid-state drives (SSDs). The CPU acts as the brain of the
system, carrying out instructions and calculations...
```

> [!warning] 又一次幻觉 + 概念偷换
> 模型把 LangChain 的 **memory 组件**解释成了**计算机硬件的 CPU / RAM / SSD** —— 它把 "memory" 一词**按字面理解成了内存**。
> 同时注意：`max_token_limit=100` **只有 100 个 token**，上下文极短，这也是回答质量差的重要原因。

**策略 3：Hybrid Approaches —— 混合（p90）**

- **短期 buffer** 存近期交互 + **长期摘要**存较旧内容
- 在"详细上下文保留"与"高效记忆管理"之间取得平衡

```python
from langchain.memory import ConversationSummaryBufferMemory
from langchain.llms import OpenAI
from langchain.chains import ConversationChain

# Initialize hybrid memory
memory = ConversationSummaryBufferMemory(
    llm=OpenAI(temperature=0),
    max_token_limit=150
)
conversation = ConversationChain(llm=OpenAI(temperature=0), memory=memory)

print(conversation.run("Tell me about LangChain."))
print(conversation.run("What did we discuss earlier?"))
```

输出：

```
LangChain is a framework for developing applications powered by language models.
It helps in chaining together components like LLMs, prompt templates, and memory
to create sophisticated AI applications.
Summarised output:
We discussed LangChain, which is a framework for building applications using
language models.
```

> [!note] 三种长期记忆策略对比（必背）
> | 策略 | 类 | 关键参数 | 压缩方式 | 代价 |
> |---|---|---|---|---|
> | 全量 | `ConversationBufferMemory` | — | 不压缩 | 历史越长 token 越贵，最终必超限 |
> | 摘要 | `ConversationSummaryMemory` | `llm=`（**必须传，用于摘要**） | 全部历史 → 一段摘要 | **每轮额外一次 LLM 调用**；摘要出错会污染后续 |
> | Token 截断 | `ConversationTokenBufferMemory` | `max_token_limit=100` | 超阈值就丢最旧的 | 丢信息，但不额外花钱 |
> | 混合 | `ConversationSummaryBufferMemory` | `llm=` + `max_token_limit=150` | 近期保留原文，超出部分转摘要 | 兼顾，但实现最复杂 |
>
> **注意**：`ConversationSummaryMemory` 与 `ConversationSummaryBufferMemory` 都**必须传 `llm`**，因为摘要本身是 LLM 任务。

**策略 4：External Persistent Memory —— 外部持久化（p91）**

- 把会话历史存到**外部系统**：数据库（SQL、NoSQL）或**向量库**
- 使得**应用重启后仍能检索**到相关的历史交互

**Key Considerations（p91）**

| # | 考量 | 说明 |
|---|---|---|
| 1 | **Token Limits** | 始终确保**记忆 + 输入 prompt 的合计 token 数**在模型最大 token 限制内 |
| 2 | **Performance vs. Accuracy** | 摘要会**降低上下文保真度**但提升效率，按应用需求权衡 |
| 3 | **Privacy and Security** | 外部存储记忆时，**敏感数据要加密**并符合数据保护法规 |
| 4 | **Relevance Filtering** | **只检索相关的记忆片段**，避免用无关信息塞满 prompt |

### 3.3 Embeddings and Vector Stores（p91）

> [!abstract] 本节定位
> [[嵌入|Embedding]] 把文本、图像等数据**转成机器可处理的向量表示**；**Vector Store** 高效管理与检索这些表示。两者共同支撑**语义搜索、推荐系统、知识抽取**，是第 5 章 [[RAG]] 的地基。

#### 3.3.1 Embeddings in LangChain（p92）

> [!note] 定义
> Embeddings 把文本转换成**捕捉语义含义的数值表示（向量）**。它驱动 LangChain 中诸多能力：语义搜索、文档检索、上下文感知对话。
> **LangChain 用 embedding 解决的是"含义比字面词更重要"的问题。**

| Key Use Case | 说明 |
|---|---|
| **Semantic Search** | 按与查询的**相关性**检索文档/信息，**即使字面词不匹配** |
| **Conversational Memory** | 跟踪并回忆对话中有意义的上下文 |
| **Recommendation Systems** | 推荐相关内容或回复 |

**LangChain 如何集成 Embeddings**：

| 集成点 | 说明 |
|---|---|
| **Embedding Models** | 支持多种模型（OpenAI、HuggingFace 等）生成 embedding |
| **Vector Stores** | 支持用 **FAISS、Pinecone、Chroma** 等工具存储与查询 embedding |
| **Chains and Agents** | 链与 agent 利用 embedding **检索相关信息**，提升上下文理解 |

#### 3.3.2 Types of Embedding Models Supported（p92）

模型按**来源**（API-based / open source / cloud-hosted）与**功能**分类。

**A. Pre-trained API-Based Embedding Models（p93）**

| 模型 | 提供方 | 特点 / 适用 |
|---|---|---|
| **a. OpenAI Embeddings** | OpenAI，如 **`text-embedding-ada-002`** | 以**高质量、通用**著称；适合语义搜索、推荐、文本理解 |
| **b. Cohere Embeddings** | Cohere | 聚焦**语言理解与个性化**；常用于**文本分类与聚类** |
| **c. Azure Cognitive Services** | Microsoft Azure | 作为 Azure AI 服务的一部分提供；与 Azure 生态**无缝集成**，面向企业级方案 |

**B. Open Source Embedding Models（p93）**

| 模型 | 特点 |
|---|---|
| **a. HuggingFace Models** | 大量预训练 transformer：BERT、RoBERTa、SentenceTransformers；**可针对特定任务微调**；以通用性在开源社区流行 |
| **b. SentenceTransformers** | **专攻句子级 embedding**；如 **`all-MiniLM-L6-v2`**，为**快速且准确的语义相似度任务**优化 |
| **c. TensorFlow Hub Embeddings** | 提供预训练模型，如 **Universal Sentence Encoder (USE)** |

**C. Specialized Models（p94）**

| 模型 | 特点 |
|---|---|
| **a. Instructor Embeddings** | **任务专属 embedding**：由**指令引导嵌入过程**；适合需要领域专属 embedding 的自定义用例 |
| **b. E5 Embeddings** | 为**信息检索与推荐系统**等任务优化；聚焦提升下游应用表现 |

**D. Proprietary or Custom Models（p94）**

- 用 **PyTorch、TensorFlow 或 JAX** 训练/配置的任何 embedding 模型都可集成进 LangChain
- 自定义 embedding 让用户能**针对自己的数据集或用例**定制嵌入过程

**How to Choose the Right Model?（p94）**

| 场景 | 推荐 |
|---|---|
| **General-Purpose Tasks** | OpenAI embeddings 或 HuggingFace SentenceTransformers |
| **Enterprise Solutions** | Azure Cognitive Services 或 Cohere embeddings |
| **Local/Custom Requirements** | HuggingFace 模型、TensorFlow Hub 或自有模型 |
| **Task-Specific Scenarios** | Instructor embeddings、E5 embeddings |

**示例（p95）**

```python
from langchain.embeddings import OpenAIEmbeddings, HuggingFaceEmbeddings

# OpenAI Embedding
openai_embeddings = OpenAIEmbeddings(model="text-embedding-ada-002")

# HuggingFace Embedding
hf_embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")

# Choose based on your use case
text = "LangChain is a framework for building AI applications."
vector = openai_embeddings.embed_query(text)
```

输出：

```
[-0.0070396773517131805, -0.0018518096767365932, -0.026296397671103477,
 -0.029124870896339417, 0.02255777269601822, …]
```

> [!note] 两个核心方法（必背）
> | 方法 | 用途 |
> |---|---|
> | **`embed_query(text)`** | 嵌入**单条查询**（检索时用） |
> | **`embed_documents(texts)`** | 嵌入**一组文档**（建库时用；第 2 章语义路由示例中已用过） |
>
> 有些模型对 query 和 document 会加**不同的前缀指令**（如 E5 的 `"query: "` / `"passage: "`），两类方法正是为此分开设计。

#### 3.3.3 Creating and Managing Vector Stores（p95）

> [!note] 什么是 Vector Store
> 一种**专门存储 embedding 向量及其关联元数据**（文本、ID 等）的数据库。它支持：
> 1. **Efficient storage of large embeddings** —— 高效存储大规模 embedding
> 2. **Similarity search** —— 找出与查询向量相近的向量
> 3. **Metadata filtering** —— 用元数据过滤，精化搜索结果

**可选实现**：FAISS、Pinecone、Weaviate、Chroma、**pgVector**。

| 部署形态 | 代表 |
|---|---|
| **本地（local）** | **FAISS、Chroma** |
| **托管（managed）** | **Pinecone、Weaviate** |

**Steps to Create and Manage Vector Stores（p96）**

**Step 1：安装依赖**

```bash
!pip install -qU faiss-cpu
!pip install -qU langchain-openai langchain-pinecone
```

**Step 2：创建本地向量库（FAISS）**

```python
from langchain_openai import AzureOpenAIEmbeddings
from langchain.vectorstores import FAISS

# Initialize Azure OpenAI Embeddings
embedding_model = AzureOpenAIEmbeddings(
    azure_deployment="<Embedding Deployment Name>",
    openai_api_version="2024-05-01-preview"
)

# Create texts and vector store
texts = ["LangChain is great for AI.", "Vector databases are powerful."]
vector_store = FAISS.from_texts(texts, embedding_model)

# Save the vector store locally
vector_store.save_local("/content/faiss_store/")
```

**Step 3：加载向量库**

```python
loaded_vector_store = FAISS.load_local(
    "/content/faiss_store/",
    embedding_model,
    allow_dangerous_deserialization=True
)
```

> [!warning] 原文重复与安全提示
> 1. p96–p97 的代码**重复了一遍**：`texts` / `from_texts` / `save_local("faiss_store")` / `load_local("faiss_store", embedding_model)` 被写了两次，且第二次的路径**少了 `/content/` 前缀**。
> 2. `FAISS.load_local(..., allow_dangerous_deserialization=True)` —— 该参数名直白地提示：**反序列化会执行 pickle，可能执行任意代码**。只加载你自己生成的索引。
> 3. `load_local` **必须传同一个 embedding_model**，否则维度/语义空间不一致，检索结果全错。

**Managing Vector Stores（p98）**

```python
# a. Adding New Data
new_texts = ["LangChain supports agents.", "FAISS is lightweight."]
loaded_vector_store.add_texts(new_texts)

# b. Searching for Similar Data
query = "What is LangChain?"
results = loaded_vector_store.similarity_search(query, k=2)   # Retrieve top 2 results
for result in results:
    print(result.page_content)
```

**Pinecone（云向量库，p98）4 步**：

1. **Initialize Pinecone** —— 用 API key 与 environment 初始化
2. **Create a Pinecone Index** —— 存放 embedding 的索引，命名为 **`langchain-demo`**
3. **Add Data to the Vector Store** —— 把文本写入 Pinecone
4. **Search for Similar Texts** —— 同样方式查询

```python
import os
import getpass
from pinecone import Pinecone
from langchain_openai import AzureOpenAIEmbeddings
from langchain_pinecone import PineconeVectorStore

pinecone_key = <insert your Pinecone Key>

# Initialize Pinecone client
pc = Pinecone(api_key=pinecone_key)

# Create Azure OpenAI embeddings
embeddings = AzureOpenAIEmbeddings(
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
    azure_deployment="<Embedding Deployment Name>",
    openai_api_version=os.environ["OPENAI_API_VERSION"],
)

# Create Pinecone vector store
vector_store = PineconeVectorStore.from_texts(
    texts=["LangChain simplifies AI workflows.", "Pinecone manages vector stores."],
    embedding=embeddings,
    index_name="langchain-demo"
)

# Perform similarity search
query = "What is LangChain?"
results = vector_store.similarity_search(query, k=1)

# Print results
for result in results:
    print(result.page_content)
```

输出：`LangChain simplifies AI workflows.`

> [!note] 统一 API 形态（跨向量库可迁移）
> | 操作 | 调用 |
> |---|---|
> | 建库 | `XxxVectorStore.from_texts(texts, embedding=..., ...)` |
> | 加数据 | `store.add_texts(new_texts)` |
> | 检索 | `store.similarity_search(query, k=..., filter=...)` |
> | 结果 | `Document` 列表，取 `.page_content` / `.metadata` |
> | 转 retriever | `store.as_retriever()`（第 5 章 RAG 关键一步） |
>
> **这就是为什么换向量库几乎零成本**：`VectorStore` 是统一抽象，FAISS / Pinecone / Chroma 只换构造方式。

**Key Considerations（p99）**

| 考量 | 说明 |
|---|---|
| **Storage Location** | 本地方案用 **FAISS 或 Chroma**；托管云方案用 **Pinecone 或 Weaviate** |
| **Embedding Model** | 确保**向量库与 embedding 的维度兼容** |
| **Scalability** | 大规模应用用 Pinecone 这类**托管服务**，伸缩性与可靠性更好 |
| **Metadata** | **始终附带有意义的元数据**，以增强过滤与搜索能力 |

#### 3.3.4 Semantic Search and Similarity Matching（p100）

> [!note] 定义
> 通过**比较语义含义**找出最相关的信息或数据点，而**不依赖精确匹配或关键字**。

**How It Works（三步）**：

| 阶段 | 说明 |
|---|---|
| **1. Text Representation** | 用 OpenAI embedding 模型或其他预训练模型把文本转成**数值表示（embeddings）**；这些 embedding **捕捉文本的语义含义** |
| **2. Storage in Vector Databases** | embedding 存入向量数据库（FAISS、Pinecone）；**每个向量对应一段文本**，可做高效相似度比较 |
| **3. Search and Matching** | 查询**也被转成 embedding**；系统用**余弦相似度**等指标把查询向量与库中向量比较；**最接近的匹配**即最相关结果 |

**带元数据过滤的语义检索（p101）**

```python
# Filtering Results
texts_with_metadata = [
    {"text": "LangChain simplifies AI workflows.", "category": "AI"},
    {"text": "Semantic search improves search relevance.", "category": "Search"},
]

# Adding metadata to the vector store
vector_store_with_metadata = FAISS.from_texts(
    [item["text"] for item in texts_with_metadata],
    embedding_model,
    metadatas=[{"category": item["category"]} for item in texts_with_metadata]
)

# Search with a filter
query = "How does search work?"
results = vector_store_with_metadata.similarity_search(
    query, k=1, filter={"category": "Search"}
)
for result in results:
    print(result.page_content)
```

输出：`Semantic search improves search relevance.`

> [!note] 元数据过滤的价值
> `filter={"category": "Search"}` 把候选集**先按结构化条件收敛**，再在子集内做语义排序。这比纯向量检索**可控得多**，是企业级 RAG 的标配（按部门、权限、时间、文档类型过滤）。
> 注意：并非所有向量库都原生支持 filter；FAISS 的过滤是**后过滤**（先召回再筛），`k` 是过滤前召回数，过滤后可能不足 k 条。

### 3.4 Agents（p101）

> [!note] 定义
> Agent 是一类**利用 LLM 自主执行任务**的 AI 系统。它**超越简单 chatbot**，因为引入了 **reasoning（推理）、planning（规划）和 memory（记忆）**能力。

**何时需要 Agent**（解决的问题具备以下特征）：

- **Multiple steps of reasoning** —— 需要多步推理
- **Interaction with external APIs or systems** —— 需与外部 API/系统交互（数据库、搜索引擎）
- **Dynamic decision-making based on intermediate results** —— 需**基于中间结果动态决策**

| Use Case | 说明 |
|---|---|
| **Dynamic Question Answering** | 结合搜索引擎、API、数据库等外部工具，给出**最新且上下文感知**的回答 |
| **Data Analysis** | 用 **Pandas / NumPy** 等工具做实时数据计算 |
| **Customer Support** | 通过检索并处理外部信息来协助用户 |
| **Multi-step Workflows** | 把搜索、过滤、摘要等**多个动作串进一次会话流程** |

> [!note] Agent 与 Tool 的关系
> **Tools allow agents to perform specific tasks** —— Agent 提供决策与行动能力，Tool 提供具体能力。LangChain 提供多类 agent，覆盖从**简单决策到复杂工作流**。

#### 3.4.1 Types of Agents（p102）

##### 1. Zero-Shot ReAct Agent（p102）

使用 **ReAct 框架**（Reasoning and Acting）**动态决定用哪个工具、如何回复**，**不需要额外上下文或记忆**。称之 zero-shot 是因为**不需要针对任务做前置训练**。

| 项 | 内容 |
|---|---|
| **Use Case** | 快速决策；执行单一任务或回答事实性问题 |
| **特点** | 无 memory、无前置示例；靠 tool description 现选 |

```python
# zero-shot
from langchain.agents import create_react_agent
from langchain.tools import tool
from langchain.llms import OpenAI

# Define a simple calculator tool
@tool
def calculator(expression: str) -> str:
    try:
        result = eval(expression)
        return f"Result: {result}"
    except Exception:
        return "Invalid expression."

# Define the LLM and tools
llm = OpenAI(model="text-davinci-003", temperature=0)
tools = [calculator]

# Create a Zero-Shot ReAct Agent
agent = create_react_agent(llm=llm, tools=tools, verbose=True)

# Run the agent
query = "What is 12 * 15?"
response = agent.run(query)
print(response)
```

输出：`The result is 180.`

> [!warning] 两个严重问题（复习时务必记住）
> 1. **安全问题**：`calculator` 直接 `eval(expression)` —— 这是**任意代码执行漏洞**。任何用户输入（或 LLM 输出）都会被当 Python 执行。生产上要用 `asteval` / 沙箱 / `MathTool`，**绝不能 `eval` 用户输入**。
> 2. **API 疑问**：`create_react_agent(llm=llm, tools=tools, verbose=True)` —— 该函数在 LangChain 中的签名是 `create_react_agent(llm, tools, prompt, ...)`，**通常需要传 `prompt`**（如 `hub.pull("hwchase17/react")`），且它返回的是 **agent runnable**，需要用 `AgentExecutor` 包装后才能 `.run()`。原文省略了这些。

##### 2. Conversational Agent（p104）

**保留先前交互的记忆**，提供上下文感知的回复。适合**需要上下文保留的持续多轮对话**。

| Use Case | 场景 |
|---|---|
| Customer support chatbots | 客服机器人 |
| Virtual assistants | 虚拟助手 |

```python
from langchain.memory import ConversationBufferMemory

# Configure Memory for Conversation History
memory = ConversationBufferMemory(memory_key="chat_history")

# Initialize the Conversational Agent
agent_chain = initialize_agent(
    tools=[],   # Add tools here if needed (e.g., calculators, search tools)
    llm=llm,
    agent=AgentType.CONVERSATIONAL_REACT_DESCRIPTION,
    memory=memory,
    verbose=True   # Set to True for detailed logs of interactions.
)

# Interact with the Agent
print("Welcome to the Conversational Agent! Type 'exit' to quit.\n")
while True:
    user_input = input("You: ")
    if user_input.lower() == "exit":
        print("Goodbye!")
        break
    response = agent_chain.run(input=user_input)
    print(f"Agent: {response}")
```

交互输出：

```
Welcome to the Conversational Agent! Type 'exit' to quit.
You: how are you?
> Entering new AgentExecutor chain...
Thought: Do I need to use a tool? No
AI: I'm an AI language model, so tools are not necessary for me to function.
I'm doing well, thank you for asking. How about you? Is there anything I can
assist you with?
> Finished chain.
Agent: I'm an AI language model, so tools are not necessary for me to function. ...
```

> [!note] 两个关键细节
> 1. `ConversationBufferMemory(memory_key="chat_history")` —— **`memory_key` 必须与 agent prompt 中的占位符一致**；`CONVERSATIONAL_REACT_DESCRIPTION` 要求就是 `chat_history`。写错会导致记忆不生效且报缺变量。
> 2. 日志里 `Thought: Do I need to use a tool? No` 展现了 ReAct 的**抉择环节**；`> Entering new AgentExecutor chain...` 说明 `initialize_agent` 返回的其实是 **AgentExecutor**。

##### 3. Tools-Enabled Agent（p105）

这类 agent 设计用来配合**多种工具**（web 搜索、计算器、API），**由 agent 决定用哪个工具**完成任务。

| Use Case | 场景 |
|---|---|
| Multi-step workflows | 多步工作流 |
| Interacting with APIs or databases | 与 API 或数据库交互 |

```python
from langchain_community.utilities import SQLDatabase
from langchain_openai import ChatOpenAI
from langchain_community.agent_toolkits import create_sql_agent

# Initialize the database
db = SQLDatabase.from_uri("sqlite:///Langchain.db")

# Initialize the language model
llm = ChatOpenAI(model="gpt-3.5-turbo", temperature=0)

# Create the SQL agent
agent_executor = create_sql_agent(llm, db=db, verbose=True)

# Run a query
resp = agent_executor.run("Show me the first 5 rows of the 'Sample' table.")
print(resp.get("output"))
```

> [!note] `create_sql_agent` 要点
> 它是 **agent_toolkits** 提供的开箱即用 SQL agent：自动拿到 schema、自带 `QuerySQLDataBaseTool` 等工具集。
> 参数：`create_sql_agent(llm, db=db, verbose=True)`。返回值用 **`.get("output")`** 取文本。
> 这是第 8 章「Agentic Text-to-SQL Generator」的前身（后者用 **LangGraph** 重写，可控性更强）。

##### 4. Custom Agents（p106）

**针对特定用例设计，允许自定义逻辑与工具交互**。它们不是用默认创建函数生成的通用 agent，而是让你**自行定义行为、工具交互与决策过程**。

```python
from langchain.agents import initialize_agent, AgentType
from langchain.chat_models import ChatOpenAI
from langchain.tools import StructuredTool
from typing import Optional
from langchain.prompts import PromptTemplate
from langchain.schema import SystemMessage

# Define the currency conversion tool
def currency_conversion_tool(amount: float, from_currency: str, to_currency: str) -> Optional[float]:
    """Convert between USD, EUR and INR currencies"""
    rates = {
        "USD-INR": 83.0,
        "EUR-USD": 1.1,
        "INR-USD": 0.012,
        "USD-EUR": 0.9
    }
    pair = f"{from_currency}-{to_currency}"
    if pair in rates:
        return amount * rates[pair]
    elif f"{to_currency}-{from_currency}" in rates:
        return amount / rates[f"{to_currency}-{from_currency}"]
    return None

# Create a LangChain tool with better description
currency_tool = StructuredTool.from_function(
    func=currency_conversion_tool,
    name="currency_converter",
    description="""Convert amounts between currencies (USD, EUR, INR).
    Args:
        amount (float): The amount to convert
        from_currency (str): Source currency code (USD, EUR, or INR)
        to_currency (str): Target currency code (USD, EUR, or INR)
    Returns:
        float: The converted amount
    """
)

llm = AzureOpenAI(deployment_name="<LLM Deployment Name>", model_name="<Model Name>")

# Create system message for the agent
system_message = """You are a helpful currency conversion assistant.
When given a currency conversion request:
1. Extract the amount, source currency, and target currency
2. Use the currency_converter tool to perform the conversion
3. Always respond with the converted amount in a clear format
4. If there's an error, explain what went wrong
Format your response as:
{amount} {from_currency} = {converted_amount} {to_currency}"""

# Create the agent with custom configuration
agent = initialize_agent(
    tools=[currency_tool],
    llm=llm,
    agent=AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True,
    system_message=system_message,
    handle_parsing_errors=True
)

# Example usage with error handling
def convert_currency(query: str) -> str:
    try:
        result = agent.run(query)
        return result if result else "Sorry, couldn't perform the conversion. Please check the currency codes."
    except Exception as e:
        return f"Error performing conversion: {str(e)}"

# Test the conversion
query = "Convert 100 EUR to USD"
print(convert_currency(query))
```

输出：

```
> Finished chain.
110.00 USD
```

> [!note] `StructuredTool.from_function` 与 `initialize_agent` 关键参数
> | 参数 | 作用 |
> |---|---|
> | `StructuredTool.from_function(func=, name=, description=)` | 从**多参数函数**创建工具，description 里可写 **Args / Returns** 帮助模型填对参数 |
> | `agent=AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION` | **支持多参数结构化工具**的 chat 版 ReAct；普通 `ZERO_SHOT_REACT_DESCRIPTION` 只支持单字符串输入工具 |
> | `system_message=` | 注入系统提示，约束 agent 行为与输出格式 |
> | `handle_parsing_errors=True` | **解析失败时不抛异常**，而是把错误信息回喂给 LLM 让其重试 —— 生产必备 |
>
> **汇率换算校验**：100 EUR → USD，表中 `EUR-USD: 1.1`，故 100 × 1.1 = **110.00 USD** ✅。反向则走 `amount / rates[...]` 分支。

> [!note] 四种 Agent 选型对照
> | 类型 | 记忆 | 工具形态 | AgentType / 函数 |
> |---|---|---|---|
> | Zero-Shot ReAct | ❌ | 单字符串入参 | `create_react_agent` / `ZERO_SHOT_REACT_DESCRIPTION` |
> | Conversational | ✅ `chat_history` | 单字符串入参 | `CONVERSATIONAL_REACT_DESCRIPTION` |
> | Tools-Enabled | 视配置 | 多样（SQL 等） | `create_sql_agent` 等 toolkit |
> | Custom | 自定义 | **多参数结构化** | `STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION` + `StructuredTool` |

#### 3.4.2 Agent Execution and Decision-Making Process in LangChain（p109）

> [!info] 建议复习原书图表：第 109 页 - 图 3-2 Agent execution and decision-making flow in LangChain
> 该图是 Agent 的循环流程图；核心结论是**Agent 的本质是一个"决策—调用—观察—再决策"的循环（ReAct loop），而不是一次性前馈**。是否终止由 LLM 自己判断，因此**必须设置 `max_iterations` 防止死循环**。

**执行流程（7 步）**：

| 步骤 | 说明 |
|---|---|
| **1. User Input** | 流程起点：用户给出输入或查询，如 *"What is the current weather in Paris?"* |
| **2. Agent Decides the Next Action** | agent 判断自己需要：① **调用工具**（天气 API、数据库查询）；② **直接用语言模型回答**；③ **向用户追问澄清** |
| **3. Tool Invocation** | 若需要工具，则用**合适的参数**调用相应工具（天气 → weather API tool；事件 → calendar / search tool） |
| **4. Process Results** | 工具返回响应（如 "The temperature in Paris is 15°C"）；agent 处理该信息并**判断是否还需要进一步动作** |
| **5. Generate Response** | 拿到全部必要信息后，组织完整回复 |
| **6. Iterative Execution (if required)** | 若查询需要多工具/多步骤，**迭代重复上述步骤直到任务完成** |
| **7. Provide Final Output** | 完成所有步骤后返回结果 |

**示例：单工具 vs 多工具（p110）**

```
Query 1:
User: What is the weather in Paris?
Tool Invoked: weather_tool
Response: The weather in Paris is sunny and 25°C.

Query 2:
User: What is the weather in Paris and some restaurants nearby?
Tool Invoked: weather_tool
Output: The weather in Paris is sunny and 25°C.
Tool Invoked: restaurant_tool
Output: In Paris, some popular restaurants are Chez Paris, Bistro Cafe, and Le Gourmet.
Final Response: The weather in Paris is sunny and 25°C. Nearby, you can try
restaurants like Chez Paris, Bistro Cafe, and Le Gourmet.
```

> [!note] 关键观察
> 单个查询触发**多次工具调用**是 Agent 与 Chain 的核心区别：Chain 的调用序列在**写代码时**固定，Agent 的调用序列在**运行时**由 LLM 决定。这就是"自主性"的来源，也是**不可预测性与成本的来源**。

#### 3.4.3 Customization Options and Extending Agent Capabilities（p111）

**Adding Custom Tools** —— 开发者可定义符合自己需求的新工具并集成进 agent：

```python
from langchain.tools import tool

@tool
...
```

**Custom Prompts** —— 修改 prompt 引导 agent 行为；同时**通过定制 memory**，agent 能更好地保留与回忆会话上下文。

#### 3.4.4 Extending Capabilities（p111）

**Integrating APIs** —— agent 可与 API 交互以获取实时数据（天气、股价、新闻）：

```python
import requests   # Required for HTTP requests

def weather_tool(city: str) -> str:
    api_key = "your_api_key"   # Requires a valid OpenWeatherMap API key
    response = requests.get(
        f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}")
    if response.status_code == 200:
        data = response.json()
        return f"The weather in {city} is{data['weather'][0]['description']}."
    else:
        return f"Failed to retrieve weather data for {city}. Status code: {response.status_code}"
```

> [!warning] 两处代码瑕疵
> 1. `f"The weather in {city} is{data[...]}"` —— **`is` 与 `{data` 之间缺空格**，输出会变成 "Paris issunny"。应为 `is {data[...]}`。
> 2. 用的是 **http://**（明文），应改用 **https://**。
> 另外：此处 `weather_tool` 是**普通函数**，要变成 agent 可用的工具还需 `@tool` 装饰或 `Tool(...)` 包裹（原文未做）。

**Support for Advanced Workflows** —— 用 **router chains 或 sequential chains** 处理多步任务：

```python
from langchain.agents import ToolOutputParser

class CustomParser(ToolOutputParser):
    def parse(self, input_text):
        # Custom logic for selecting tools
        if "weather" in input_text:
            return weather_tool
        return None
```

> [!note] 说明
> 这是**自定义工具输出解析器**：当输入文本含 `"weather"` 时返回 `weather_tool`，否则返回 `None`。本质是把 2.1.4 的**语义路由思想**下沉到输出解析层。

**Benefits of Customizing and Extending Agents**

| 收益 | 说明 |
|---|---|
| **Adaptability** | 让 agent 适配特定行业与用例 |
| **Enhanced Performance** | 通过集成领域知识提升准确性与相关性 |
| **Scalability** | 通过**新增工具、记忆或工作流**扩展 agent 能力 |
| **User-Centric** | 定制行为，创造更自然、更有效的交互 |

### 3.5 Callbacks and Logging（p113）

> [!note] 定位
> Callback 与 logging 是**监控与管理 chain / agent / tool 执行**的核心机制，支撑 **debugging（调试）、tracing（链路追踪）、performance monitoring（性能监控）**，让工作流更易理解与优化。

| 机制 | 说明 |
|---|---|
| **Callbacks** | 在执行的**各个阶段提供钩子**，捕获**中间结果、错误或自定义事件** |
| **Logging** | 以系统化方式记录执行期间的**动作、决策与输出** |

> [!note] 实现要点
> - Callback 是**在 chain 或 agent 执行期间被触发的函数/方法**，用于捕获运行时细节：输入输出、错误、中间状态
> - LangChain 提供 **`BaseCallbackHandler`** 基类，**可扩展**以创建自定义 callback handler
> - 整个回调系统**围绕 `BaseCallbackHandler` 构建**；开发者实现它即可定义不同阶段的自定义行为，如 **chain 开始、结束或遇到错误**时做什么

**常用回调钩子（复习要点）**：

| 钩子 | 触发时机 |
|---|---|
| `on_chain_start` / `on_chain_end` / `on_chain_error` | 链开始 / 结束 / 出错 |
| `on_llm_start` / `on_llm_new_token` / `on_llm_end` / `on_llm_error` | 模型开始 / **流式吐 token** / 结束 / 出错 |
| `on_tool_start` / `on_tool_end` / `on_tool_error` | 工具调用开始 / 结束 / 出错 |
| `on_retriever_start` / `on_retriever_end` | 检索开始 / 结束（RAG 调试关键） |

> [!tip] 与 LangSmith 的关系
> `BaseCallbackHandler` 是**手写可观测性**的入口；而第 6 章的 **LangSmith** 本质上是**官方实现的、带 UI 与持久化存储的 callback handler**。生产环境直接用 LangSmith，本地调试才自己写 handler。

### 3.6 Chat Models and LLMs（p113）

#### 3.6.1 Differences Between Chat Models and LLMs（p113）

> [!note] 一句话区别
> 二者**底层架构相似**，但**优化目标与设计用途不同**：Chat Model 为**对话**优化；LLM 为**单串文本补全**优化。

| 对比维度 | 说明 |
|---|---|
| **Chat Models** | 专为**对话任务**优化；能**管理上下文、维护对话历史、遵循会话角色**（assistant / user / system）。例：OpenAI 的 ChatGPT 模型为**多轮交互**而生，可充当虚拟助手 |
| **LLMs** | 面向通用文本生成 |

> [!info] 建议复习原书图表：第 114 页 - 表 3-1 Comparison of LLM and Chat Model Features
> | Feature | LLM | Chat Model |
> |---|---|---|
> | **Input Type** | 单个字符串 prompt（Single string prompt） | **聊天消息列表**（List of chat messages） |
> | **Output Type** | 单个字符串补全（Single string completion） | **上下文感知的 AI 生成消息** |
> | **Use Cases** | 内容创作、摘要 | 客户支持、交互式对话 |
> | **Context Management** | **无状态**，不记得过去的输入 | **跨多轮维持上下文** |
>
> 核心结论：**选 LLM 还是 Chat Model，本质是在选"输入/输出契约"** —— 字符串进字符串出，还是消息列表进消息出。这直接决定后面能否用 `SystemMessage` / `HumanMessage` 做角色控制。

#### 3.6.2 Supported Chat Models in LangChain（p114）

LangChain 支持来自不同 provider 的多种 chat model：

`ChatOpenAI`、`ChatAnthropic`、`ChatFireworks`、`ChatMistralAI`、`ChatGroq`、`ChatCohere`、`ChatGoogleGenerativeAI`、`ChatBedrock`

**Getting Started with an OpenAI Chat Model（p115）**

```bash
# Install LangChain OpenAI integration
%pip install -qU langchain-openai
```

```python
import getpass
import os

# Set API key securely
if not os.environ.get("OPENAI_API_KEY"):
      os.environ["OPENAI_API_KEY"] = getpass.getpass("Enter your OpenAI API key: ")

# Instantiate ChatOpenAI
from langchain_openai import ChatOpenAI
llm = ChatOpenAI( model="gpt-4o", temperature=0, max_tokens=None, timeout=None,
                  max_retries=2 )

# Define messages using standard list-of-dicts format
messages = [
      {"role": "system", "content": "You are a helpful assistant that translates English to Hindi. Translate the user sentence."},
      {"role": "user", "content": "Hello, how are you doing."},
      ]

# Invoke the model
llm.invoke(messages)
```

> [!note] `ChatOpenAI` 五参数（必背）
> | 参数 | 值 | 含义 |
> |---|---|---|
> | `model` | `"gpt-4o"` | 模型名 |
> | `temperature` | `0` | **0 = 确定性输出**，越高越有创造性 |
> | `max_tokens` | `None` | 不限制响应长度 |
> | `timeout` | `None` | 不设超时 |
> | `max_retries` | `2` | **失败自动重试 2 次** |
>
> 消息用**标准 list-of-dicts 格式**：`{"role": "system"/"user"/"assistant", "content": ...}`。
> 安全习惯：用 `getpass.getpass()` 读 key 并写入 `os.environ`，**不硬编码**。

#### 3.6.3 Configuring and Fine-Tuning Chat Models（p116）

**1. Setting System Prompts** —— 定义 system message 来控制模型在对话中的**行为或角色**；system prompt 充当 **assistant 的上下文**。

**2. Adjusting Hyperparameters**（p116）

| 参数 | 作用 |
|---|---|
| **Temperature** | 调节创造性：**越高越有创意，越低越确定** |
| **Max Tokens** | 限制响应长度 |
| **top_p** | 与 temperature 一起控制响应行为与输出质量 |

```python
from langchain_openai import ChatOpenAI
chat_model = ChatOpenAI(temperature=0.5, max_tokens=200)
```

**3. Incorporating Memory for Multi-Turn Conversations**

```python
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory()
conversation = ConversationChain(llm=chat_model, memory=memory)

conversation.predict(input="Hello, can you help me plan my day?")
conversation.predict(input="Where did I go yesterday?")
```

输出：

```
According to your GPS data, you went to work in the morning, then to the gym in the
evening, and finally to a restaurant for dinner. Is there anything else you would like to
know about your activities yesterday?
```

> [!warning] 原文明确标注这是**假设输出**
> 原文 Note：**"The following query assumes access to location history via a GPS tool, which the model does not have natively. Output is hypothetical."**
> 即：问"我昨天去了哪"需要 GPS 工具，而模型**原生没有该能力**，所以这段输出是**假想的**。这正好呼应 1.2 节 LLM 的「缺乏外部知识集成」局限 —— 要真正回答，必须给它一个 GPS/日历 **Tool**。

**4. Output Parsers** —— 用 output parser 把响应结构化成 JSON 或 SQL 等下游可用格式（p117）

```python
from langchain.prompts import ChatPromptTemplate, HumanMessagePromptTemplate
from langchain_core.messages import SystemMessage

# Create a chat template with system and human messages
chat_template = ChatPromptTemplate.from_messages(
    [
        SystemMessage(content='You respond only in the JSON format.'),
        HumanMessagePromptTemplate.from_template('Top {n} countries in {area} by population.')
    ]
)

# Fill in the specific values for n and area
messages = chat_template.format_messages(n='5', area='Asia')
print(messages)

# Outputs the formatted chat messages
output = llm.invoke(messages)
print(output)
```

> [!note] `ChatPromptTemplate.from_messages` 用法
> 接受一个**消息列表**：可以是 `SystemMessage(content=...)`（无变量），也可以是 `HumanMessagePromptTemplate.from_template(...)`（**带变量**）。
> 渲染用 **`.format_messages(n=..., area=...)`**（注意不是 `.format()`），返回消息列表直接喂给 `llm.invoke()`。

**5. Fine-Tuning Chat Models in LangChain（p117）**

> [!note] 重要结论（考点）
> **截至本书写作时，LangChain 本身不直接处理模型微调**（doesn't handle model fine-tuning directly）；它只**支持使用 Hugging Face 或 OpenAI 微调 API 微调出来的模型**的工作流与集成。
> 即：**微调在 LangChain 之外做，LangChain 负责接入微调后的模型。**

### 3.7 LangChain Expression Language (LCEL)（p118）

> [!abstract] LCEL 是什么
> LCEL 是 LangChain 内部的一个**健壮抽象层**，用于构建**模块化、表达力强、可复用**的工作流。它让开发者把 **retriever、prompt、model、output parser** 等组件**无缝且合乎逻辑地串联**起来。

| 收益 | 说明 |
|---|---|
| **简化复杂工作流** | 通过串联模块化组件来构建 |
| **适合高级场景** | 在需要**并行处理、动态输入处理、多数据源集成**的场景中尤其有用 |
| **可伸缩可维护** | 为各类 GenAI 应用构建 scalable & maintainable 的解决方案 |

> [!note] 核心语法
> **`|` 运算符**连接各组件（"pipe"）。被连接的对象都必须实现 **Runnable 协议**（`invoke` / `batch` / `stream` / `ainvoke` ...），因此天然支持**同步、异步、批式、流式**四种调用方式。

#### 3.7.1 Example 1: Basic LCEL Syntax（p118）

```python
from langchain.prompts import ChatPromptTemplate
from langchain.chat_models import ChatOpenAI

prompt = ChatPromptTemplate.from_template("tell me a joke about {topic}")
model = ChatOpenAI()
chain = prompt | model
chain.invoke({"topic": "bears"})
```

输出：

```
AI: Why did the bear go to the doctor?
Because he was feeling grizzly!
```

> [!note] 这就是第 1 章那条链的正确写法
> `prompt | model`（而非第 1 章写的 `llm | prompt`）。**数据流方向 = 管道符方向：左边产出，右边消费。**

#### 3.7.2 Example 2: LCEL Allows for the Creation of More Sophisticated Chains（p119）

```python
from langchain.prompts import ChatPromptTemplate
from langchain.chat_models import ChatOpenAI
from langchain.schema.output_parser import StrOutputParser

prompt = ChatPromptTemplate.from_template("tell me a joke about {topic}")
model = ChatOpenAI()
output_parser = StrOutputParser()
chain = prompt | model | output_parser
chain.invoke({"topic": "bears"})
```

输出：

```
Robot: Why did the bear wear a tuxedo?
Because he wanted to look "bearly" dressed!
```

> [!note] `StrOutputParser` 的作用
> 把模型的 `AIMessage` 对象**剥成纯字符串**。加不加它决定了下游拿到的是**消息对象**还是 **str** —— 这是 Example 1 与 Example 2 的唯一差别，也是组合成更长管道的前提（后续组件通常要求 str 输入）。

#### 3.7.3 Example 3: Using RunnableParallel for Multiple Inputs（p119）

> [!warning] 原文标题与内容不符
> 标题说 "Using **RunnableParallel**"，但代码里 import 并使用的是 **`RunnableMap`** 与 **`RunnablePassthrough`**。**`RunnableMap` 是 `RunnableParallel` 的旧名**，两者等价；且 `{"summary": ..., "language": ...}` 这种 **dict 字面量会自动被强制转换为 RunnableParallel**。所以本例实质上确实是并行，但**标题与代码用的类名不一致**。

```python
from langchain.prompts import ChatPromptTemplate
from langchain.chat_models import ChatOpenAI
from langchain.schema.runnable import RunnablePassthrough
from langchain.schema.runnable import RunnableMap

# Step 1: Summarization prompt
summarize_prompt = ChatPromptTemplate.from_template("Summarize the following text:\n\n{text}")
# Step 2: Translation prompt
translate_prompt = ChatPromptTemplate.from_template("Translate the following summary to {language}:\n\n{summary}")

# LLM
model = ChatOpenAI()

# Step 1: Summarization chain
summarize_chain = summarize_prompt | model

# Step 2: Translation chain, fed with the output from summarization
translate_chain = ({"summary": summarize_chain, "language": RunnablePassthrough()}
                   | translate_prompt | model)

# Run the complete chain
result = translate_chain.invoke({
    "text": "LangChain is a framework for developing applications powered by language models.",
    "language": "French"
})
print(result)
```

输出：`LangChain est un cadre pour le développement d'applications alimentées par des modèles de langage.`

> [!note] 关键模式：dict 字面量 = 并行分支
> `{"summary": summarize_chain, "language": RunnablePassthrough()}` 会**同时**执行两个分支：
> - `summary` 分支：走 `summarize_chain`（摘要）
> - `language` 分支：用 `RunnablePassthrough()` **原样透传**整个输入 dict（下游 `translate_prompt` 需要 `{language}`）
>
> 两分支结果合并成一个 dict，再喂给 `translate_prompt`。**这就是 LCEL 实现"取一部分输入做加工、另一部分原样带走"的标准写法。**

> [!warning] 原文描述不准
> 正文说 "creates a chain that performs summarization and translation **in parallel**" —— 实际上**摘要必须先完成，翻译才能开始**，两步是**串行**的；并行的是 `{"summary": ..., "language": ...}` 这两个**取数分支**。别被误导。

#### 3.7.4 Example 4: Error Handling in LCEL（p120）

```python
from langchain.chat_models import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough, RunnableLambda

# Prompt template
prompt = ChatPromptTemplate.from_template("tell me a joke about {topic}")
# Main model
model = ChatOpenAI()

# Define fallback as a RunnableLambda
fallback_runnable = RunnableLambda(lambda x: "Oops! Something went wrong.")

# Add fallback to model
model_with_fallback = model.with_fallbacks([fallback_runnable])

# Compose full chain
chain = prompt | model_with_fallback

# Run the chain
response = chain.invoke({"topic": "bears"})
print(response)
```

输出：

```
# 正常时：
AI: Why was the bear so good at math? Because he was a natural at polar-izing numbers!

# If model fails:
Oops! Something went wrong.
```

> [!note] `.with_fallbacks([...])`
> 给任意 Runnable 挂**备选链**：主链路抛异常时**依次**尝试 fallback 列表。这是 2.1.5 节 "Fallback Strategies" 在 LCEL 中的落地实现。
> `RunnableLambda(lambda x: ...)` 把普通函数**提升为 Runnable**，是往管道里塞自定义逻辑的标准手法。
> 同理还有 `.with_retry(...)`（重试）与 `.with_config(...)`（配置），三者构成 LCEL 的健壮性三件套。

#### 3.7.5 Example 5: Using LCEL with Retriever（p121）

```python
from langchain.chat_models import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnableParallel, RunnablePassthrough
from langchain.vectorstores import FAISS
from langchain.embeddings import OpenAIEmbeddings
from langchain.schema.output_parser import StrOutputParser

## Load existing Vector DB FAISS, that we created in the section "Create a Vector Store (Local Vector Store)"
embedding_model = AzureOpenAI(deployment_name="dp-text-embedding-ada-002",
                              model_name="text-embedding-ada-002")
vectorstore = FAISS.load_local("/content/faiss_store/", embedding_model,
                               allow_dangerous_deserialization=True)

# Adding New Data
new_texts = ["harrison worked at google", "harrison likes spicy food"]
vectorstore.add_texts(new_texts)
retriever = vectorstore.as_retriever()

template = """Answer the question based only on the
           following context: {context}
           Question: {question}
           """
prompt = ChatPromptTemplate.from_template(template)
model = llm

chain = (
    RunnableParallel(
        {"context": retriever, "question": RunnablePassthrough()}
    )
    | prompt
    | model
    | StrOutputParser()
)

chain.invoke("where did harrison work?")
```

输出：`Google.`

> [!note] **这就是最小可用 RAG 管道的模板（全书最重要的一段代码之一）**
> ```python
> chain = (
>     RunnableParallel({"context": retriever, "question": RunnablePassthrough()})
>     | prompt          # 把 {context} 与 {question} 拼进模板
>     | model           # 生成
>     | StrOutputParser()  # 转字符串
> )
> ```
> 三个要点：
> 1. **`retriever` 直接当 Runnable 用** —— `vectorstore.as_retriever()` 把它转成检索器，输入字符串、输出 `Document` 列表
> 2. **`RunnablePassthrough()` 让原始问题原样流到 `question` 位** —— 否则问题会被 retriever "吃掉"
> 3. **`invoke` 传的是裸字符串**，因为 `RunnableParallel` 的两个分支都会收到它
>
> 第 5 章的 RAG 就是在这个骨架上加切分、重排、多轮与评估。

#### 3.7.6 Example 6: LCEL Advanced Chain（p122）

```python
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough
from langchain.chat_models import ChatOpenAI
from langchain.schema.output_parser import StrOutputParser

# Define the prompt template
prompt_template = ChatPromptTemplate.from_template(
    "Answer the question based on the context: {context_a} {context_b} Question: {question}"
)

# Initialize the model and output parser
model = ChatOpenAI()
output_parser = StrOutputParser()

# Build the chain
chain = (
    {
        "context_a": lambda x: x["retriever_a"],
        "context_b": lambda x: x["retriever_b"],
        "question": RunnablePassthrough()
    }
    | prompt_template
    | model
    | output_parser
)

# Example inputs
inputs = {
    "question": "What are the benefits of using LangChain?",
    "retriever_a": "LangChain enables modular workflows and easy integration with APIs.",
    "retriever_b": "LangChain supports complex applications like question answering and chatbots."
}

# Execute the chain
result = chain.invoke(inputs)
print(result)
```

输出：

```
LangChain offers benefits such as modular workflows, easy API integration, and support
for building complex applications like chatbots and question-answering systems.
```

> [!note] 多上下文合并模式
> dict 里可以直接写 **lambda**（LCEL 会自动包成 `RunnableLambda`）：`lambda x: x["retriever_a"]` 表示**从输入 dict 中取某个键**。
> 本例演示的是**两个"检索源"结果合并进同一个 prompt** —— 真实场景中可以是两个不同向量库（如产品文档 + 工单库）或两种检索器（稠密 + 稀疏，即第 5 章的 hybrid retrieval）。
> 注意：这里的 `retriever_a` / `retriever_b` 是**直接传入的字符串**，不是 retriever 对象 —— 是个简化演示。

### 3.8 Key Takeaways（p124）

- **Structured output parsing** 保证 LLM 响应可靠地转成 JSON 等可用格式
- 解析中的**错误处理**通过管理意外/畸形输出提升健壮性
- **Memory components** 帮助维护会话上下文，实现连贯的多轮交互
- **Embedding 与 vector stores** 支撑语义搜索，并驱动 [[RAG]] 工作流
- **Chat model 集成**让 LLM 可无缝用于构建对话式与生成式应用
- **LCEL** 提供模块化、富有表达力的方式来串联组件、设计可复用的 LangChain 工作流

> [!tip] 承上启下
> 第 4 章把上述概念用于实战：**用 LangChain 构建智能 chatbot**。

## 第 4 章 Building Chatbots（p125）

> [!abstract] 本章主线
> 为什么用 LangChain 做 chatbot（5 大优势）→ 如何建模**会话流**（6 组件 + 设计 4 步 + 5 最佳实践）→ **7 步搭一个 chatbot** → 加**上下文感知** → 处理**复杂查询与多轮对话**。

### 4.1 Why Use LangChain for Chatbots?（p125）

> [!note] 与传统 chatbot 框架的区别
> 传统框架靠**意图 + 话术树**；LangChain **深度集成 LLM**，并原生支持 **memory、context awareness**，以及 **API / 数据库等外部工具的无缝集成**。这使其成为构建**智能、动态、可适应** chatbot 的理想选择。

#### 4.1.1 Key Advantages（p125）

##### 1. Context Management（p125）

LangChain 的 memory 模块让 chatbot **跨多轮维持会话上下文**。例如客服 chatbot 能记住**用户姓名或先前查询**，创造连贯且个性化的交互。

```python
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferMemory
from langchain.chat_models import ChatOpenAI

llm = ChatOpenAI(temperature=0.7, model="gpt-3.5-turbo")
memory = ConversationBufferMemory()
chatbot = ConversationChain(llm=llm, memory=memory)

# Simulate a multi-turn conversation
print(chatbot.run("Hi, my name is Alice."))
print(chatbot.run("Can you help me with my account?"))
```

输出：

```
Bot: Hello Alice! How can I assist you with your account?
```

> [!note] 记忆生效的判据
> 第二轮只说了 "Can you help me with my account?"（**没有再提名字**），但 bot 回答里出现了 "Hello Alice" —— 说明 `ConversationBufferMemory` 确实把第一轮内容带进了 prompt。

##### 2. Tool Integration（p126）

LangChain 能集成 **API、数据库与其他外部工具**，适合处理复杂工作流。例如旅行助手可查询航班、酒店、天气 API。

```python
from langchain.tools import Tool
from langchain.agents import initialize_agent, AgentType
from langchain.chat_models import ChatOpenAI

def get_weather(location):
    return f"The weather in {location} is sunny and 25°C."

weather_tool = Tool(
    name="Weather",
    func=get_weather,
    description="Provides weather updates for a given location."
)

llm = ChatOpenAI(temperature=0.7, model="gpt-3.5-turbo")
agent = initialize_agent([weather_tool], llm,
                         agent_type=AgentType.CONVERSATIONAL_REACT_DESCRIPTION)
print(agent.run("What's the weather in Paris?"))
```

输出：`Bot: The weather in Paris is sunny and 25°C.`

##### 3. Modular Architecture（p127）

模块化设计让开发者可**定制 chain、memory、tools** 等组件，便于为特定用例打造量身方案。

> [!info] 建议复习原书图表：第 127 页 - 图 4-1 Process flow from user input to response generation for chatbot
> 该图描绘「用户输入 → 处理 → 响应生成」的流程；核心结论是**用户输入与响应生成之间是模块化可插拔的处理链**，每个环节都能单独替换而不影响其余部分。

##### 4. Scalability（p128）

Agent 与 chain 高度可伸缩：**从简单 chatbot 起步，逐步叠加**复杂工具集成、高级 memory、微调 LLM，**无需大规模返工**。

| 阶段 | 能力 |
|---|---|
| **Initial Bot** | 用**预定义模板**处理基础 FAQ |
| **Advanced Bot** | 融入 **API、动态 memory、多轮对话** |

##### 5. Support for Multiple LLMs（p128）

支持多种 LLM，可按**性能与成本**切换或组合多个模型。例如：**GPT-4 处理复杂查询，轻量模型处理简单任务**（这正是 2.1.4 RouterChain 的典型落地）。

> [!info] 建议复习原书图表：第 128 页 - 图 4-2 Workflow for user input handling process with contextual response generation
> 该图展示带上下文的响应生成工作流；核心结论是**"上下文检索"是响应生成的前置步骤，而不是可选增强**。

### 4.2 Understanding Conversation Flows（p129）

> [!note] LangChain 如何简化会话流管理
> 靠**模块化架构**：把 memory、chain、language model 作为**可插拔专用组件**。这种模块化**决定了 bot 如何与用户交互、如何处理输入、如何给出响应**。
> 设计良好的会话流能保证 chatbot 提供**有意义、连贯、用户友好**的交互。

#### 4.2.1 Components of a Conversation Flow（p129）

| # | 组件 | 说明 |
|---|---|---|
| 1 | **User Input** | 会话起点：从简单文本查询到**语音命令**，或其他输入形式（**按钮点击、表单**） |
| 2 | **Intent Recognition** | 识别用户输入的**目的**：查询信息、执行任务、解决问题。通常由 **NLP 模型**驱动 |
| 3 | **Entity Extraction** | 从输入中抽取具体信息片段。如 "What's the weather in Paris?" 中的实体是 **"Paris"** |
| 4 | **Context Maintenance** | 存储会话中的相关信息以维持连贯性。如用户先说 "Book a flight"、再说 "to New York"，bot 应**记住 "flight" 是 "to New York" 的上下文** |
| 5 | **Response Generation** | 基于用户输入、抽取的实体与上下文组织回复。可以是**动态的**（LLM 生成）或**静态的**（从预定义模板取） |
| 6 | **Error Handling** | 优雅地处理意外输入或失败：**追问澄清**或**提供替代方案** |

##### Conversation Flow Design（p130）

设计会话流时必不可少的 4 件事：

1. **Define the Use Case** —— 明确 chatbot 目的：客户支持、线索获取、个人助理
2. **Identify Key Intents** —— 列出用户会执行的主要动作：查余额、预约、故障排查
3. **Map Out Possible Interactions** —— 用**流程图**可视化所有潜在的用户-bot 交互
4. **Incorporate Feedback Loops** —— 确保 bot 在需要时能**追问澄清或确认信息**

##### Best Practices for Conversation Flows（p130）

| # | 实践 | 说明 |
|---|---|---|
| 1 | **Keep It Natural** | 使用符合用户期望的**对话式语言** |
| 2 | **Ensure Context Awareness** | 利用 memory 提供**连续性与相关性** |
| 3 | **Anticipate User Needs** | 预判后续问题或动作，简化体验 |
| 4 | **Handle Errors Gracefully** | 提供 **fallback 回复**并在需要时追问澄清 |
| 5 | **Iterate Based on Feedback** | 依据用户反馈与测试**持续打磨**流程 |

### 4.3 Building a Simple Chatbot with LangChain（p130）

#### 4.3.1 Step-by-Step Guide to Build a Simple Chatbot（p131）

##### 1. Define the Chatbot's Purpose（p131）

先确定 chatbot 的主要目标。本例：一个**通用 chatbot**，能以对话方式回答用户查询。

##### 2. Set Up LangChain Environment（p131）

```bash
pip install langchain openai
```

##### 3. Initialize the Language Model（p131）

```python
from langchain.chat_models import ChatOpenAI

# Initialize the model
def create_model():
    llm = ChatOpenAI(temperature=0.7, model="gpt-3.5-turbo")
    return llm

llm = create_model()
```

> [!note] 为什么要包一层 `create_model()`
> **封装模型创建以便复用与模块化**，保证应用不同部分使用一致的模型配置。改模型只改一处。

##### 4. Add Memory for Context Maintenance（p131）

```python
from langchain.memory import ConversationBufferMemory

# Configure memory
memory = ConversationBufferMemory()
```

##### 5. Create the Chatbot Chain（p132）

```python
from langchain.chains import ConversationChain

# Create conversation chain
chatbot = ConversationChain(llm=llm, memory=memory)
```

> [!note] `ConversationChain` 的作用
> **把语言模型与记忆绑在一起**来处理用户交互 —— 它是 chatbot 的**编排器（orchestrator）**。

##### 6. Build the Chat Interface（p132）

```python
# Chat interface
def simple_chat():
    print("Hello! I am your chatbot. Type 'exit' to quit.")
    while True:
        user_input = input("You: ")
        if user_input.lower() == "exit":
            print("Goodbye!")
            break
        response = chatbot.run(user_input)
        print(f"Bot: {response}")

simple_chat()
```

输出：

```
Hello! I am your chatbot. Type 'exit' to quit.
You: What is LangChain?
Bot: LangChain is a framework for building applications with large language models.
     It helps manage components like memory, tools, and chains.
You: Can it remember our conversation?
Bot: Yes, I can maintain context using memory. For example, I know you just asked
     about LangChain.
You: That's impressive!
Bot: Thank you! Let me know if you have more questions.
```

> [!info] 建议复习原书图表：第 133 页 - 图 4-3 Conversation flow in LangChain with conversation chain, memory, LLM, and response generation
> | 部件 | 职责 |
> |---|---|
> | **Conversation Chain** | 充当**编排器**，连接用户输入、memory 与语言模型 |
> | **Memory** | 存储过往交互，为当前会话提供上下文 |
> | **LLM** | 处理输入并生成相关回复 |
>
> 核心结论：**三者是"编排—存储—生成"的三角关系，缺一就不成为 chatbot。**

##### 7. Customizing the Chatbot（p133）

**方式 1：Add Custom Prompts**

```python
chatbot = ConversationChain(
    llm=llm, memory=memory,
    verbose=True
)
chatbot.prompt.template = "You are a helpful assistant specialized in answering tech-related queries."
```

> [!warning] 这个改法有严重问题（易错点）
> 直接把 `chatbot.prompt.template` 覆盖成一句**不含任何变量**的话，会**丢掉 `{history}` 与 `{input}` 两个占位符** —— 结果：① 历史不会被注入，memory 形同虚设；② 用户输入不会被插入；③ 运行时报缺变量或直接生成无关内容。
> **正确做法**：用 `ConversationChain(llm=llm, memory=memory, prompt=自定义 PromptTemplate)`，且模板中**必须保留 `{history}` 与 `{input}`**（或改用 `ChatPromptTemplate` + `MessagesPlaceholder`）。
> `verbose=True` 的价值：开启日志，便于调试与追踪。

**方式 2：Integrate External APIs（p134）**

```python
from langchain.tools import Tool
from langchain.agents import initialize_agent, AgentType
from langchain.chat_models import ChatOpenAI

def get_weather(location):
    return f"The weather in {location} is sunny and 25°C."

weather_tool = Tool(
    name="Weather",
    func=get_weather,
    description="Provides weather updates for a given location."
)

# llm = ChatOpenAI(temperature=0.7, model="gpt-3.5-turbo")
agent = initialize_agent([weather_tool], llm,
                         agent_type=AgentType.CONVERSATIONAL_REACT_DESCRIPTION)
print(agent.invoke("What's the weather in Paris?"))
```

> [!note] `.run()` vs `.invoke()`
> 前文用 `agent.run(query)`（返回**字符串**）；此处用 `agent.invoke(query)`（返回**dict**，通常取 `["output"]`）。两者都在本书出现，复习时注意返回类型差异。

### 4.4 Implementing Context Awareness in Conversations（p135）

> [!note] 定义
> 上下文感知让 chatbot **跨多轮维持信息**，给出更有意义、更个性化的回复。LangChain 提供稳健的工具与 memory 模块来无缝实现它。

> [!info] 建议复习原书图表：第 135 页 - 图 4-4 User interaction flow with memory
> 该图展示 memory 在用户交互流中的位置；核心结论是**memory 是"写—读"双向的：每轮既写入新交互，又读出历史作为 prompt 的一部分**。

#### 4.4.1 Why Context Awareness Matters（p135）

> [!warning] 没有上下文的后果
> 没有上下文，chatbot 会把**每次输入当作孤立查询**，导致**重复或不相干的回复**。原文对照示例：

| 无上下文 | 有上下文 |
|---|---|
| User: "Book a flight to New York." | User: "Book a flight to New York." |
| Bot: "Flight booked." | Bot: "Flight booked. **Do you also need a hotel?**" |
| User: "What about my hotel?" | User: "Yes." |
| Bot: **"I don't understand."** ❌ | Bot: **"Hotel booked in New York."** ✅ |

#### 4.4.2 Best Practices for Context-Aware Chatbots（p136）

- **Limit Memory Scope** —— 避免用不必要的细节塞满记忆，以优化性能
- **Combine Memory Types** —— **混用 buffer 与 summary memory** 处理复杂交互（对应 3.2.4 的 `ConversationSummaryBufferMemory`）
- **Test for Edge Cases** —— 确保 bot 能优雅处理**不完整或含糊**的输入

### 4.5 Handling Complex Queries and Multi-turn Dialogues（p136）

#### 4.5.1 Complex Queries（p136）

复杂查询通常**包含多个子任务、需要额外数据检索，或意图含糊**。要处理好，chatbot 必须：

1. **Break Down Queries** —— 把用户查询**分解成可管理的子任务**
2. **Use External Tools** —— 取数或调用 API 收集所需信息
3. **Generate Coherent Responses** —— **综合**所有结果，生成全面的回复

> [!info] 建议复习原书图表：第 137 页 - 图 4-5 Decision flow for handling simple vs. complex user queries
> 该图是「简单查询 vs 复杂查询」的判定与分流流程；核心结论是**是否需要"分解 + 工具调用"是路由的关键判据**，简单查询直接生成即可，不必付出 agent 的额外成本。

##### Example: Travel Assistant Query（p137）

**User Input**：*"Find me flights to Paris and a hotel near the Eiffel Tower."*

1. **Break Down Intent** —— 识别两个子任务：(a) 搜索飞巴黎的航班；(b) 搜索附近酒店
2. **Data Retrieval** —— 用航班与酒店 API
3. **Response Synthesis** —— 把结果合并成**单一、连贯**的回复

##### Code Implementation（p137）

```python
from langchain.tools import Tool
from langchain.agents import initialize_agent, AgentType
from langchain.chat_models import ChatOpenAI

# Define mock tools for flights and hotels
def find_flights(destination):
    return f"Flights to {destination}: AirFrance, Delta, and Lufthansa."

def find_hotels(location):
    return f"Hotels near {location}: Hotel A, Hotel B, and Hotel C."

flight_tool = Tool(
    name="Flight Finder",
    func=find_flights,
    description="Finds flights to a specified destination."
)
hotel_tool = Tool(
    name="Hotel Finder",
    func=find_hotels,
    description="Finds hotels near a specified location."
)

# Initialize LangChain agent
llm = ChatOpenAI(temperature=0.7, model="gpt-3.5-turbo")
agent = initialize_agent([flight_tool, hotel_tool], llm,
                         agent_type=AgentType.CONVERSATIONAL_REACT_DESCRIPTION)

# Handle the query
query = "Find me flights to Paris and a hotel near the Eiffel Tower."
response = agent.run(query)
print(response)
```

输出：

```
Flights to Paris: AirFrance, Delta, and Lufthansa.
Hotels near the Eiffel Tower: Hotel A, Hotel B, and Hotel C.
```

> [!note] 这里体现了 Agent 的核心价值
> 一句自然语言查询 → LLM **自主拆成两个子任务 → 依次调用两个不同工具 → 合并输出**。如果用 Chain 实现，这两步的顺序与条件必须**写死在代码里**。

#### 4.5.2 Multi-turn Dialogues（p138）

LangChain 的 memory 模块让 chatbot 能够：

1. **Store Context** —— 记住用户输入、意图与实体
2. **Update Context Dynamically** —— 依据新的用户输入**动态修改**上下文
3. **Provide Relevant Follow-ups** —— 用存储的上下文给出有意义的回复

##### Example: Banking Assistant（p139）

```
User: "What's my balance?"
Bot: "Your balance is $1,500."
User: "Transfer $500 to John."
Bot: "Transfer to John confirmed. Your new balance is $1,000."
```

##### Code Implementation（p139）

```python
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferMemory
from langchain.chat_models import ChatOpenAI

# Initialize LLM and memory
llm = ChatOpenAI(temperature=0.7, model="gpt-3.5-turbo")
memory = ConversationBufferMemory()

# Create a conversation chain
banking_bot = ConversationChain(llm=llm, memory=memory)

# Simulate a multi-turn dialogue
print(banking_bot.run("What's my balance?"))
print(banking_bot.run("Transfer $500 to John."))
```

输出：

```
Bot: Your balance is $1,500.
Bot: Transfer to John confirmed. Your new balance is $1,000.
```

> [!warning] 这是一个纯模拟，不具备真实事务能力
> 余额 $1,500 → 转出 $500 → $1,000，**全部由 LLM 凭空生成**，没有任何数据库或工具支撑。原文也说这是 "**simulate** tasks like checking balances and transferring money"。
> 真实金融场景绝不能这样：必须① 用 **Tool** 查真实余额；② 用 **Tool** 执行转账；③ 对金额、收款人做**强校验**；④ 加**幂等与审计**。

#### 4.5.3 Best Practices（p140）

| # | 实践 | 说明 |
|---|---|---|
| 1 | **Define Sub-task Handling Logic** | 规划好如何有效分解复杂查询 |
| 2 | **Ensure Context Accuracy** | 验证存储的上下文**与用户输入一致** |
| 3 | **Graceful Error Handling** | 对不完整/含糊的查询，通过**追问澄清**来处理 |
| 4 | **Optimize External Calls** | 从 API 或数据库取数时**最小化延迟** |

### 4.6 Key Takeaways（p140）

- LangChain 通过**组合 chain、memory、tools** 简化 chatbot 开发
- 可以**建模会话流与多轮逻辑**
- **Memory 与上下文管理**是连贯交互的关键
- 高级用例包括**复杂查询与决策树**
- **LangChain agent 可嵌入 chatbot**以获得更高自主性
- 读者可获得**亲手构建对话式 AI 应用**的实战经验

> [!tip] 承上启下
> 有了 chatbot 基础，下一章深入 **[[RAG]]（检索增强生成）流水线**，构建**知识 grounded** 的应用。

## 第 5 章 Building Retrieval-Augmented Generation (RAG) Systems（p141）

> [!abstract] 本章主线
> 完整走一遍 RAG 流水线：**加载与预处理 → 切分 → 嵌入 → 索引（向量库）→ 检索 → 检索增强 → 生成 → 伦理与最佳实践**。
> 原文 Note：**本章不逐块拆解每段代码，而是用一个综合 case study 贯穿**，以给出对 RAG 各阶段的整体理解。

### 5.1 Overview of the RAG（p141）

> [!note] 定义
> RAG 是 LLM 与信息交互方式的**范式转变（paradigm shift）**。它把**检索系统的能力**与 **LLM 的生成能力**结合，产出**既上下文相关、又有事实依据**的回复。
> **与传统 LLM 只依赖参数化知识（parametric knowledge，训练时编码进权重的信息）不同，RAG 让模型在推理时访问并利用外部知识源** —— 就像人遇到具体问题时去查阅参考资料。

**RAG 的五大收益（p141–p142）**：

| 收益 | 说明 |
|---|---|
| **Enhanced Accuracy and Trustworthiness** | 把回复**锚定在检索到的文档上**，显著减少幻觉（hallucinations）—— 那些"听着合理但事实错误"的输出 |
| **Knowledge Recency** | 可访问**超出模型训练截止点**的最新信息，无需重训即可保持时效性 |
| **Domain Adaptation** | 组织可向通用 LLM **注入领域专属知识**，无需昂贵的微调 |
| **Transparency and Auditability** | 提供清晰的**信息出处（provenance）**，用户可把断言**回溯到源文档** —— 对需要可解释性的应用至关重要 |
| **Reduced Deployment Costs** | 对许多应用而言，比微调或从头训练领域模型**更划算** |

> [!note] 一句话定位
> RAG 是连接「**LLM 的计算效率**」与「**真实应用所要求的事实可靠性**」的桥梁技术。

#### 5.1.1 Components of a RAG System（p142）

四大互联组件：

| 组件 | 职责 |
|---|---|
| **Retriever** | 从外部来源收集相关信息 |
| **Generator** | 用 LLM（GPT-4、Claude 等）合成回复 |
| **Knowledge Source** | 向量库（Pinecone）、文档数据库或 API |
| **Pipeline Orchestrator** | 用 LangChain chains 管理 **retrieval ➤ generation** 工作流 |

##### Retriever（p143）

| 检索技术 | 说明 |
|---|---|
| **Dense Retrieval** | 用 embedding + **向量相似度搜索**找相关数据 |
| **Sparse Retrieval** | 依赖**传统关键词匹配**，如 **BM25** |
| **Hybrid Retrieval** | 稠密 + 稀疏**结合**，提升准确性与效率 |
| **Neural Retrieval** | 用**深度学习模型**（如 transformer）捕捉 query 与 document 间的语义关系 |
| **Contextualized Retrieval** | 引入**上下文**（用户历史、会话数据）提升检索结果相关性 |
| **Query Expansion** | 通过**添加相关词或同义词**来增强原始查询 |
| **Knowledge Graph-Based Retrieval** | 用**互连数据点的图**增强检索，聚焦**实体间关系** |

##### Generator（p143）

| 技术 / 模型 | 说明 |
|---|---|
| **LLMs** | GPT、Claude、LLaMA 等，生成上下文合适且连贯的回复 |
| **Fine-Tuned Models** | 针对领域数据或特定用例**专门适配/训练**过的模型 |
| **Neural Text Generation** | 用深度学习架构基于输入产出流畅、有意义的文本 |
| **Conditional Text Generation** | **以特定输入或上下文为条件**生成文本，确保回复与给定信息/要求对齐 |
| **Transformer-Based Models** | 用 transformer 架构建模**长程依赖**，产出具上下文细微差别的文本 |
| **Zero-Shot or Few-Shot Models** | 能借助既有知识为**未训练过的任务**推断合适答案 |
| [[RLHF]] | 通过整合人类反馈提升生成质量、相关性与安全性 |
| **Encoder-Decoder Models** | 编码器分析输入、解码器据其产出对应输出 |

##### Knowledge Source（p144）

| 类型 | 说明 |
|---|---|
| **Vector Store** | Pinecone、Weaviate 等专用库，**基于向量表示**存储检索数据，做高效相似度搜索 |
| **Document Store** | 非结构化文本文件（PDF、Word）以及结构化来源（关系数据库） |
| **Graph Database** | 用**图结构**存储管理数据，强调实体间关系，特别适合知识图谱 |
| **Knowledge Graph** | 互联实体与关系的网络，提供**语义层**，基于上下文与概念间联系增强检索 |
| **File System** | 传统文件型存储（云存储、本地磁盘），可**被索引**以供检索 |
| **Cloud Data Stores** | AWS / Azure / Google Cloud 等分布式平台，管理大规模数据存储 |
| **CMS** | 内容管理平台，管理、存储与组织大量内容或文档 |

##### Pipeline Orchestrator（p145）

> [!info] 建议复习原书图表：第 145 页 - 图 5-1 Architecture of a Retrieval-Augmented Generation (RAG) system
> 这是全书**最重要的一张架构图**。核心结论：**RAG 是"文档处理流水线"与"查询处理流水线"两条并行链路在同一个向量空间汇合** —— 文档侧与查询侧**必须使用同一个 embedding 模型**，否则两者不在同一向量空间，检索必然失效。

**LangChain 的 5 个核心组件（p146）**：

| # | 组件 | 职责 |
|---|---|---|
| 1 | **Document Loaders** | 从各种来源导入文档 |
| 2 | **Text Splitters** | 把文档切分为可管理的 chunk |
| 3 | **Embedding Models** | 把文本转成向量表示 |
| 4 | **Vector Store Integration** | 连接各种向量数据库 |
| 5 | **Chain Management** | 编排层，协调组件间的流程 |

**Document Processing Pipeline**：Document Loaders → Documents →（Documents + Text Splitters + Embedding Models）→ **"Document to Embeddings"** → 转成向量表示。

**Query Processing Pipeline**：User Queries/Prompts 用**同一批 Embedding Models** 转成向量嵌入 → "**Query to Embeddings**" 把用户输入变换到**与文档相同的向量空间**。

**Vector Storage and Retrieval**：文档与查询的 embedding 都进入 Vector Store/Database → **Similar Vector Search** 把查询连到相关文档向量。

**Response Generation Process（p147）** — 5 个环节：

| # | 环节 | 说明 |
|---|---|---|
| 1 | **Retrieved Context** | 向量搜索得到的相关文档 chunk |
| 2 | **Prompt Engineering** | 把查询与检索到的上下文**组合成有效 prompt** |
| 3 | **Multi-turn Handler** | 管理会话历史与上下文 |
| 4 | **Context Balancer** | **优化上下文窗口使用** |
| 5 | **LLM Integration** | 连接生成最终回复的语言模型 |

> [!note] Chain Management 可以直接影响 Response Generation Process，从而支持**自定义工作流**。
> 最终输出是把**检索到的信息与语言模型能力整合**后的连贯回复。

#### 5.1.2 Approach to RAG Implementation（p147）

> [!note] 5 步实施法（必背）
> | Step | 内容 |
> |---|---|
> | **1. Define the Knowledge Source** | 定义用于检索的知识源：向量数据库中的索引文档，或提供实时数据的外部 API。它是查询处理时检索相关信息的基础 |
> | **2. Select the Retriever** | 选择检索器。**FAISS**（Facebook AI Similarity Search）可存储文档向量并做高效相似度搜索。配置方式：加载 embedding（如 OpenAI embeddings）并设置检索器访问向量库 |
> | **3. Configure the Generator** | 配置生成器（通常是 LLM），基于检索到的信息生成连贯、上下文准确的回复。LangChain 与 OpenAI GPT 等集成，便于搭建 |
> | **4. Orchestrate the Pipeline** | 把检索器与生成器组合成内聚流水线。可用 **`RetrievalQA` chain** 无缝编排：查询先由 retriever 取数，再由 generator 生成回复 |
> | **5. Evaluate and Optimize** | 用 **accuracy、relevance、latency** 等指标评估；用 **LangSmith** 做调试、监控与微调 |

#### 5.1.3 Use Cases and Applications of RAG（p148）

| 领域 | RAG 的作用 |
|---|---|
| **Customer Support Automation** | 检索器从客服文档、产品手册、FAQ 中取知识，生成器产出个性化、上下文感知的回复，**缩短响应时间** |
| **Legal Document Review** | 检索合同、判例、法律文件的相关段落或先例，生成简洁摘要或洞见，**帮律师省时** |
| **Healthcare and Medical Research** | 摘要医学研究、检索临床指南、从病历提取洞见；生成循证回复、诊断或治疗建议，**并引用最新研究与病例** |
| **Personalized Recommendations** | 在电商/娱乐/教育中，检索用户历史交互、评价与偏好，生成定制化推荐 |
| **Content Generation and Curation** | 从文章、论文、数据库取数，生成文章、博客、产品描述 |
| **Finance and Market Analysis** | 检索财报、行情数据、新闻，生成洞见、趋势分析或预测报告，**加速投资决策与风险管理** |
| **Education and Tutoring** | 检索教材、论文、在线资源，生成个性化讲解、测验与互动学习 |
| **News Aggregation and Analysis** | 从多源检索最新新闻/报告，生成简明摘要与分析 |

### 5.2 Data Loading and Preprocessing（p150）

**LangChain 支持的数据源**：

| 类别 | 具体 |
|---|---|
| **File-Based** | 文本文件 `.txt`、PDF `.pdf`、CSV `.csv` |
| **Database and Storage** | SQL（MySQL、PostgreSQL）、NoSQL（MongoDB）、云存储（AWS S3、Azure Blob Storage） |
| **Web and APIs** | 网页抓取（动态内容）、RESTful API（实时数据） |

LangChain 提供 adapter 以**无缝摄取**这些格式。

#### 5.2.1 Techniques for Efficient Data Loading（p151）

| 策略 | 说明 |
|---|---|
| **1. Batch Loading** | 以**更小、可管理的块**加载数据，**防止内存溢出**并提升性能。LangChain 通过**支持文档切分**来实现批量加载 |
| **2. Parallel Processing** | **并行化**让多个加载任务同时处理，显著加速大数据集摄取。LangChain 与 Python 并行处理工具集成，支持**跨多线程/多进程**高效并行加载 |

#### 5.2.2 Data Cleaning and Normalization（p151）

| # | 步骤 | 说明 |
|---|---|---|
| 1 | **Text Cleaning** | 去除多余元素：**特殊字符、HTML 标签、停用词**；并通过**转小写**做归一化，保证数据集统一。LangChain 提供内置的切分与处理工具，可与自定义清洗函数集成 |
| 2 | **Duplicate Removal** | 冗余/重复条目会导致**结果不准确或有偏**。去重保证检索时只考虑唯一且相关的文档。**LangChain 不直接处理去重**，可与 Python 的 `set()` 等方法集成 |
| 3 | **Tokenization** | 把文本拆成与 embedding 兼容的更小单元（token）。LangChain 用 **`CharacterTextSplitter`** 等工具做切分与 token 化 |

> [!warning] 易错点
> 原文第 3 点说 "tokenize and split documents using tools like **`CharacterTextSplitter`**" —— 严格说 `CharacterTextSplitter` 是**按字符切分**，不是真正的 tokenizer。要做 token 级控制应用 **`TokenTextSplitter`** 或 `tiktoken`。

#### 5.2.3 Handling Different Types of Data (Text, PDFs, Web Content)（p152）

| 数据类型 | Loader | 说明 |
|---|---|---|
| **1. Text Files** | **`TextLoader`** | 直接读取并加载文本文件 |
| **2. PDFs** | **`PyPDFLoader`** | 高效解析并抽取 PDF 文本内容 |
| **3. Web Content** | **`WebBaseLoader`** | 动态抓取网页内容，为系统提供**实时信息** |

> [!info] 建议复习原书图表：第 153 页 - 图 5-2 Data loading workflow
> 该图展示从多源数据到统一 Document 的加载流程；核心结论是**不同 Loader 的产出被归一化为同一种 `Document(page_content, metadata)` 结构**，后续流水线才能一视同仁地处理。

### 5.3 Chunking Strategies（p154）

> [!note] 为什么必须切分
> 把大文档切分成**更小、可管理的块（chunks）**，以实现高效检索与相关性打分。**有效的切分确保检索器只取回最相关且最精炼的信息**，从而提升生成器输出质量。

| 价值 | 说明 |
|---|---|
| **Improves Retrieval Accuracy** | 更小的 chunk 更容易与查询匹配到文本的相关部分 |
| **Reduces Computational Overhead** | 处理更小的数据单元，系统更快更高效 |
| **Enhances Contextual Relevance** | 恰当切分保证取回的片段是**自包含且连贯**的 |

#### 5.3.1 Fixed-Length Chunking（p154）

按**等长**切分：每个 chunk 含**预定义数量的字符或 token**。

| 优点 | 缺点 |
|---|---|
| **1. Simplicity** —— 实现简单，不需复杂逻辑 | **1. Semantic Loss** —— 不考虑文本结构，可能把**句子或段落**这种重要上下文切到不同 chunk，导致片段难以理解或正确处理 |
| **2. Uniformity** —— 每块同样大小，适合下游要求**固定输入长度**的场景（如 ML 模型） | **2. No Context Preservation** —— 不维护跨 chunk 的语义关系，而这在某些 NLP 任务（摘要、翻译）中很关键 |

> [!note] 适用判断
> 当**统一性比理解含义更重要**时用它（批量喂给要求定长输入的模型）。语义检索场景则应慎用。

#### 5.3.2 Semantic Chunking Techniques（p155）

**按含义而非仅按长度/结构**切分，目标是让每个 chunk 代表**逻辑连贯、上下文完整**的信息段。适合希望 chunk **保留语义边界**（围绕话题转换、标题、段落结构组织）的场景。

| 维度 | 说明 |
|---|---|
| **Purpose** | 以**维护每段语义完整性**的方式切分。例如在**段落末尾、章节处或特定话题转换之后**切分 |
| **How It Works** | 不用固定长度，而是用**自然文本标记**（段落分隔、标题、标点）来引导切分 |
| **Benefits** | ① **Preserves Meaning** —— 每块含上下文相关内容，更易理解与处理；② **Suitable for Complex Documents** —— 适合有明显话题/章节/段落划分、逻辑流重要的文档 |

#### 5.3.3 Sentence- and Paragraph-Based Chunking（p156）

在**自然语言边界**（句子或段落）处切分，保持每块的语义连贯性。

| 维度 | 说明 |
|---|---|
| **Purpose** | 按句子或段落切分 —— 它们天然构成有意义的单元 |
| **How It Works** | 把**句子或整个段落**视为有意义内容的最小单位，切分时保持其完整性 |
| **Benefits** | ① **Retains Semantic Meaning**；② **Ideal for Narrative or Structured Text** —— 特别适合故事、报告、文章这类**句子与段落结构至关重要**的文档 |

#### 5.3.4 Overlapping Chunks and Sliding Windows（p157）

**相邻块之间共享部分内容**，帮助跨块维持上下文。

| 维度 | 说明 |
|---|---|
| **Purpose** | 让连续 chunk **重叠**，把上一个 chunk 的重要上下文**带入**下一个，降低切分导致上下文丢失的概率 |
| **How It Works** | **滑动窗口**技术创建**按指定量重叠**（如 **100 字符**）的 chunk，使上一块的结尾**重复出现在下一块的开头** |
| **Benefits** | ① **Context Preservation** —— 对问答、文本检索这类任务至关重要；② **Improves Retrieval Accuracy** —— 相邻块共享内容，相关信息**更可能跨多个 chunk 被找到** |

> [!note] 呼应第 2 章
> 2.1.4 的 MapReduce 示例用的正是 `CharacterTextSplitter(separator="\n", chunk_size=1000, chunk_overlap=200)` —— **块 1000 字符、重叠 200**（即 20% 重叠）。这是实践中常见的经验取值。

#### 5.3.5 Optimizing Chunk Size for Different Use Cases（p157）

| 规模 | 适用 | 优点 | 缺点 |
|---|---|---|---|
| **Smaller Chunks**（如 **200 字符**） | **Granular Queries** —— 需要非常具体、精确匹配的查询（找某个事实或短信息） | 检索**更快**、能更准确定位相关信息 | **常丢失重要上下文**，不额外取回更多块就难以理解完整含义；不利于需要更广理解的任务 |
| **Larger Chunks**（如 **1000 字符或更多**） | **Broad Queries** —— 查询需要更宽泛上下文，或文档内容复杂且互相交织 | **保留更多上下文**，适合摘要、问答这类需要理解完整上下文的任务 | 检索**更慢**、内存占用更大 |

**Key Considerations for Chunk Size Selection（p158）**：

| # | 考量 | 说明 |
|---|---|---|
| 1 | **Context vs. Efficiency** | 小块提升查询速度但可能丢上下文；大块保留更多上下文但检索更慢 |
| 2 | **Task Type** | **细粒度任务**（事实检索）用小 chunk；**需要理解大文档的任务**（摘要）用大 chunk |
| 3 | **Overlap Impact** | 重叠量也影响上下文保留；重叠能保证每块不丢重要信息，**对大 chunk 尤其重要** |
| 4 | **Document Length** | 长文档可能需要更大 chunk 以保留有意义上下文；短文档可切成小块而不丢关键细节 |

> [!question] 自测：如何为「企业制度问答」选 chunk？
> 参考答案：制度条目通常成段且自包含 → **段落级语义切分**优先，chunk 约 **500–800 字符**，**overlap 10–20%**；并在 metadata 上带**制度编号/生效日期/部门**，配合 5.7.5 的元数据过滤做权限与时效收敛。

### 5.4 Embedding Data（p159）

#### 5.4.1 Introduction to Text Embeddings（p159）

> [!note] 定义
> Text embedding 是文本数据的**数值表示**，以向量格式捕捉语义含义。这些**稠密、高维**向量使机器能高效处理与比较文本信息。
> Embedding 是 RAG 系统的**基础**，支撑**基于相似度的检索、聚类与语义搜索**。

##### Importance of Embeddings in RAG（p159）

| 价值 | 说明 |
|---|---|
| **Semantic Understanding** | 把文本内容表示为：**语义相近的文本在向量空间中距离更近** |
| **Efficient Retrieval** | 向量化数据可用 **kNN（k-Nearest Neighbors）** 等技术做快速相似度搜索 |
| **Model-Agnostic Integration** | 生成模型可利用 embedding **聚焦到相关上下文数据** |

#### 5.4.2 Embedding Models Supported in LangChain（p159）

| # | 模型 | 示例 | 特点 / Best For | 用例 |
|---|---|---|---|---|
| **1** | **OpenAI Embeddings** | **`text-embedding-ada-002`** | 高度灵活、适合广泛任务，能捕捉**细微语义信息**；① 通用嵌入（文本分类、相似度搜索、聚类）；② **跨领域通用，无需领域调优** | 问答、语义搜索、文档检索、摘要 |
| **2** | **Sentence Transformers** | **`all-MiniLM-L6-v2`** | 生成**高质量句子嵌入**；① **语义搜索**（找语义相似的句子/文本段）；② **聚类任务**（按含义分组） | 信息检索、聚类、文本相似度、语义搜索引擎 |
| **3** | **Cohere Embeddings** | **`embed-english-light-v2.0`** | 高性能，对**多语言文本**尤其有效，快速且准确；① **多语言文本**；② **高吞吐** | 跨语言文档搜索、多语言 NLP、通用文本嵌入 |
| **4** | **Hugging Face Models** | `sentence-transformers` 库 | 丰富生态，高度可定制，支持**领域专属微调**；① 自定义嵌入；② **在自己的数据集上微调** | 领域专属应用、文本分类、相似度比较、定制 NLP |

> [!note] 与第 3 章 3.3.2 的关系
> 第 3 章按**来源**分类（API-based / 开源 / 专用 / 自定义），本章按**具体产品**介绍。选型结论一致：
> **通用 → OpenAI 或 SentenceTransformers；企业 → Azure / Cohere；本地自托管 → HuggingFace；任务专属 → Instructor / E5。**

#### 5.4.3 Generating Embeddings for Chunks（p162）

**Example Workflow（2 步）**：

1. **Split Data into Chunks** —— 用前述切分策略把数据拆成可管理的小块
2. **Generate Embeddings for Each Chunk** —— 对每块应用选定的 embedding 模型，转成向量

**完整链路（3 步）**：

| 步骤 | 说明 |
|---|---|
| **Chunking** | 文本先被分成更小的块（chunks），每块可单独处理 |
| **Embedding Generation** | 切分后对**每块**应用 embedding 模型转成向量表示，捕捉其语义含义 |
| **Vector Store Indexing** | 生成的 embedding 用向量库（如 **FAISS**）**建立索引**，使依赖语义相似度的搜索能快速取回相关块 |

#### 5.4.4 Handling Large-Scale Embedding Tasks（p162）

| 技术 | 说明 | 收益 |
|---|---|---|
| **Batch Processing** | 把数据集拆成**更小的批次**处理，避免内存瓶颈、降低算力负载；数据分成可管理子集，**每批顺序处理** | 可分批处理大数据集，**降低内存消耗与计算开销** |
| **Distributed Computing** | 用 **Dask 或 Apache Spark** 等分布式框架**并行化** embedding 生成，把负载分发到多台机器或多核 | 用满多机/多核算力，**显著提速**，适合极大规模数据集 |
| **Persistent Storage for Embeddings** | 生成后存入 **Pinecone、Weaviate、Qdrant、Milvus** 等持久化系统 | 高效存储 embedding 以便检索时快速访问，**无需每次查询都重新生成** |

### 5.5 Indexing: Vector Stores（p164）

> [!note] 为什么需要向量数据库
> 向量数据库是 RAG 系统的**骨干（backbone）**，支撑向量数据的高效存储、检索与管理。与传统数据库不同，它**专为高维 embedding 设计**，支持 **kNN** 这类基于相似度的查询。

**Key Benefits**：

| # | 收益 | 说明 |
|---|---|---|
| 1 | **Scalability** | 高效处理**数百万级** embedding |
| 2 | **Fast Retrieval** | **实时**执行相似度搜索 |
| 3 | **Integration with ML Workflows** | 与模型生成的 embedding **无缝协作** |

#### 5.5.1 Types of Vector Stores Supported in LangChain（p164）

| # | 向量库 | 定位 |
|---|---|---|
| 1 | **FAISS** | 适合**中小规模数据集**的**本地部署** |
| 2 | **Pinecone** | 最适合需要**托管服务**的**生产系统** |
| 3 | **Weaviate** | 适合需要**混合检索（hybrid search）**的应用 |
| 4 | **Chroma** | **轻量、对开发者友好**，适合**本地实验** |

#### 5.5.2 Creating and Managing Vector Indices（p165）

> [!note] 索引的作用
> 向量索引通过**组织向量表示**使其支持快速相似度搜索，从而高效查询 embedding 数据。在 RAG 中，这些索引帮助从知识库检索相关信息。
> **FAISS**（Facebook AI Similarity Search）是本地实验常用库：存储高维向量并支持**快速近似最近邻（ANN）搜索**。LangChain 与其无缝集成。

#### 5.5.3 Scalability and Performance Considerations（p165）

| # | 策略 | 说明 |
|---|---|---|
| 1 | **Sharding and Partitioning** | 把数据**拆分到多个节点**以分发负载 |
| 2 | **GPU Acceleration** | 用 GPU **加速向量相似度计算** |
| 3 | **Index Compression** | 用 **Product Quantization (PQ，乘积量化)** 等技术**降低内存占用** |

> 对大数据集，Pinecone、Milvus 等**云端向量库**提供伸缩性，保证分布式环境下的快速高效检索。

#### 5.5.4 Choosing the Right Vector Store for Your Application（p165）

| 需求 | 推荐 |
|---|---|
| **High Scalability and Reliability** | **Pinecone、Milvus** |
| **Local Experimentation** | **FAISS、Chroma** |
| **Hybrid Search Capabilities** | **Weaviate、Qdrant** |
| **Cost Efficiency** | **FAISS、Chroma** |

**Decision Framework（3 条）**：

1. **Dataset Size** —— 小数据集用 FAISS 即可；大数据集受益于 Pinecone / Milvus 等分布式存储
2. **Query Latency** —— 需要实时响应的应用可能需要 Pinecone / Milvus 这类优化方案
3. **Ease of Use** —— Weaviate 与 Pinecone 提供**友好 API**，便于快速集成

> [!note] LangChain 的价值
> **LangChain 抽象了向量数据库操作**，提供易用的索引与查询接口。借助其集成，开发者**无需深入了解底层向量库实现**即可在 RAG 流水线中实现向量搜索。

### 5.6 Retrieval Techniques（p166）

#### 5.6.1 Similarity Search Algorithms（p166）

| 算法 | 说明 | 适用 |
|---|---|---|
| **Euclidean Distance（欧氏距离）** | 度量向量间的**直线距离**。在**低维空间**效果好，但在**高维 embedding 中效果较差** | 低维 |
| **Cosine Similarity（余弦相似度）** | 度量两向量的**夹角**，非常适合**文本 embedding**（**方向比模长更重要**） | 文本 ✅ |
| **ANN（近似最近邻）** | 用**近似**而非精确搜索来加速检索。常用算法如 **HNSW（Hierarchical Navigable Small World）** | 大规模 ✅ |

> [!note] 为什么文本用余弦而不是欧氏
> 文本向量的**模长常受文本长度影响**，而**方向**才编码语义。余弦相似度**归一化掉模长**，因此语义匹配更稳。第 2 章的语义路由用的就是 `cosine_similarity`。

#### 5.6.2 Dense Retrieval vs. Sparse Retrieval（p167）

| 维度 | Dense Retrieval | Sparse Retrieval |
|---|---|---|
| **原理** | 把数据编码为**连续向量空间中的高维 embedding** | 用**传统关键词技术**：**TF-IDF**、**BM25**；文档表示为**稀疏向量**（只有少量词非零） |
| **优势** | **擅长捕捉 query 与 document 的语义关系**，检索更准确、上下文感知 | **计算与存储高度高效**，适合大规模搜索 |
| **劣势** | **需要可观算力**，依赖专用向量检索基础设施 | 依赖**精确关键词匹配**，**难以理解深层语义**；遇到同义词或相关概念时结果相关性差 |

> [!info] 建议复习原书图表：第 168 页 - 表 5-1 Comparison of Dense vs. Sparse Retrieval
> | Feature | Dense Retrieval | Sparse Retrieval |
> |---|---|---|
> | **Semantic search** | **Yes** | **Limited** |
> | **Speed** | **slower**（without ANN） | **faster** |
> | **Data Type** | Unstructured | structured |
> | [[工具调用|Tools]] | Embedding Models | TF-IDF、BM25 |
>
> 核心结论：**稠密赢在语义、稀疏赢在速度与结构化精确匹配** —— 二者不是替代关系而是互补关系。

#### 5.6.3 Hybrid Retrieval Approaches（p168）

**典型工作流（2 步）**：

1. 用 **sparse retrieval 过滤掉不相关文档**
2. 用 **dense retrieval 基于语义相似度排序与精化**结果

> [!note] 适用场景
> 特别适合**既要关键词精确性又要语义相关性**的应用，如**法律文档检索**或**客服 chatbot**。LangChain 内置支持混合检索，简化实现。
> 注意顺序：**先稀疏（廉价、高精度）收敛候选集，再稠密（昂贵、高召回）精排** —— 这是成本最优的组合方式。

#### 5.6.4 Implementing Custom Retrieval Methods（p168）

自定义检索可能涉及：

- 集成**外部 API**（如企业搜索引擎）
- 实现**领域专属的排序算法**
- 应用**基于业务规则的额外过滤逻辑**

> [!note] 实现方式
> 自定义 retriever 可通过**定义一个继承自 LangChain 基础 retriever 的类**来实现，保证检索策略的灵活性。（实现 `BaseRetriever` 并实现 `_get_relevant_documents`。）

#### 5.6.5 Metadata Filtering and Faceted Search（p169）

| 技术 | 说明 |
|---|---|
| **Metadata Filtering** | 基于元数据字段（**author、category、date**）**施加约束** |
| **Faceted Search** | 把结果**分组到结构化类别**中以便导航，常用于**电商与文档管理** |

> [!note] 对应 3.3.4 的代码
> `vector_store.similarity_search(query, k=1, filter={"category": "Search"})` 就是 metadata filtering 的落地。

### 5.7 Improving Model Retrieval（p169）

> [!note] 本节定位
> 聚焦**如何优化系统检索与排序文档的方式**。检索增强 → 输出更准确、上下文更相关。

#### 5.7.1 Query Expansion and Reformulation（p169）

**修改用户原始查询以捕捉其完整意图范围**，使系统取回更全面、更相关的文档集。

| 手法 | 说明 | 示例 |
|---|---|---|
| **Synonym Expansion（同义词扩展）** | 加入同义术语，覆盖语言表达的变化 | 用户搜 "fast car"，系统扩展为 "quick automobile"、"speedy vehicle"，从而命中用不同词描述同一概念的文档 |
| **Reweighting Keywords（关键词重加权）** | 某些关键词在特定领域更重要，**调整权重**使其在检索中被更强强调 | 医疗场景中，"treatment" 可能比泛泛的 "health" 被赋予更高权重，确保检索结果聚焦**可操作的医疗信息** |
| **Rephrasing（改写）** | 重新表述查询以**澄清歧义**或**对齐目标文档的语言** | "Apple stock" 有歧义（科技公司 or 水果），改写为 **"stock market performance of Apple Inc."** 使系统聚焦金融信息 |

#### 5.7.2 Re-ranking Retrieved Documents（p170）

> [!note] 定义
> 在**初始检索之后**调整文档顺序，确保**最相关、最高质量的文档排在结果顶部**。

| 手法 | 说明 | 示例 |
|---|---|---|
| **Score Aggregation（分数聚合）** | 多种检索方法（如 dense 与 sparse）对同一文档给出不同相关性分数。**聚合这些分数**（如取平均或加权求和）可得更均衡的最终排序 | 一种方法给高分、另一种给低分，合并后可**中和**排序，得到更准确反映整体相关性的顺序 |
| **Model-Based Re-ranking（模型重排）** | 除相似度分数外，引入**文档时效、作者声誉、用户点击行为**等额外信号 | 两篇文档语义相似度相当，一篇来自**可信来源**、一篇来自低可信站点 → 模型重排会**优先可信来源** |
| **Metadata-Based Re-ranking（元数据重排）** | 利用**发布日期、文档类型、用户评分**等元数据进一步精化排序 | 学术研究系统中，**同行评审期刊**上的文档排名高于非评审来源，即使初始相关性分数相近 |

> [!warning] 术语提示
> 严格来说，**"Re-ranking" 在现代 RAG 中通常特指用 Cross-Encoder / Cohere Rerank 之类的模型对 (query, doc) 成对打分**。本节把它与"分数融合"和"业务规则加权"混在一起讲，复习时要区分：
> - **融合（fusion）**：多路召回结果合并，典型如 RRF（Reciprocal Rank Fusion）
> - **重排（rerank）**：用更强的模型重新精排 top-N
> 原文未提 RRF，只提了 average / weighted summing。

#### 5.7.3 Relevance Feedback Mechanisms（p171）

**通过纳入用户对检索文档的反馈，让系统随时间学习与改进**。分两类：

| 类型 | 说明 | 示例 |
|---|---|---|
| **Explicit Feedback（显式）** | 用户**直接评价**文档有用性 | 读完检索到的文章后，提示用户按 **1–5 分**评价其有用性；系统用这些评分调整未来相似查询的排序 |
| **Implicit Feedback（隐式）** | 系统**观察用户行为**（点击了哪些文档、在页面停留多久）来推断相关性 | 若用户**持续点击**某文档或**花大量时间阅读**，系统学到该文档很可能相关，可在后续查询中**提升其排名** |

#### 5.7.4 Fine-Tuning Retrieval Models（p171）

**让预训练模型适配特定领域或上下文**，对处理**专业词汇与细微概念**至关重要。4 步：

| # | 步骤 | 说明 |
|---|---|---|
| 1 | **Prepare Training Data** | 收集**领域专属查询与相关文档的配对**。例：法律应用中，数据集包含法律案件相关查询与对应的案件摘要 |
| 2 | **Select a Pre-trained Model** | 从**语言理解能力强**的通用模型起步，如 SentenceTransformers 或 OpenAI 的模型 |
| 3 | **Train the Model** | 通过在**领域专属数据集**上训练来适配 transformer 架构，更好捕捉特定领域的**复杂细节、专业术语与上下文细微差别**。例：在法律文档上微调，使模型**掌握法律行话**、理解关键案件细节 |
| 4 | **Integrate into LangChain** | 微调完成后，**用专用模型替换系统中的通用检索模型**，得到更准确、上下文感知的检索。例：客服系统中，用**历史工单与解决方案**微调过的模型，能更有效地把用户查询匹配到正确的排障文章 |

#### 5.7.5 Ensemble Methods for Improved Retrieval（p172）

**组合多种检索方法的优势**，得到更能处理多样查询与数据类型的健壮系统。

| 技术 | 说明 | 示例 |
|---|---|---|
| **Weighted Voting（加权投票）** | 不同检索模型**按分配权重**贡献最终结果，权重反映其在给定上下文中的**可靠性或表现** | 稠密模型权重 **60%**、稀疏模型 **40%**，按此权重合并两模型分数决定最终排序 |
| **Stacked Models（堆叠模型）** | 把多个检索系统的输出作为**二级模型的输入**，由二级模型**学习最优排序** | 二级模型分析若干检索系统的相关性分数以及**额外元数据**（文档长度、时效），产出最终改进排序 |
| **Diverse Retrieval（多样性检索）** | 组合 dense、sparse、hybrid，同时捕捉**语义含义**与**精确关键词匹配** | 复杂查询中，稠密捕捉微妙语义关系，稀疏确保**特定关键词被匹配**，集成后产出均衡结果 |

> [!note] LangChain 的角色
> 它是**模块化框架**，无缝集成这些高级检索技术，提供**查询预处理、检索、重排、反馈纳入、模型微调**的预置组件。这种模块化让开发者**按应用需求自由混搭**不同方法。

**Example in Context（p173）—— 客服系统完整链路**：

1. **预处理查询**：把 "laptop overheating" 扩展/改写为 "thermal issues"、"device cooling" 等相关短语
2. **广召回**：用 **dense + sparse** 两种方法一并检索，得到较宽的相关文档集
3. **重排**：基于**用户反馈 + 元数据（如文档时效）**对结果重排
4. **持续优化**：随时间用**工单数据微调**模型
5. **集成**：用 ensemble 组合多种检索策略，确保最有用的信息**始终排在顶部**

### 5.8 Response Generation Using LLMs（p173）

> [!note] 定位
> 响应生成是 RAG 系统的**最后一步**：语言模型**把用户查询与检索到的上下文整合**后产出答案。最终回复质量取决于**检索信息如何与模型固有知识结合**。

#### 5.8.1 Integrating Retrieved Context with LLM Prompts（p174）

**How It Works（3 步）**：

| # | 步骤 | 说明 |
|---|---|---|
| 1 | **Retrieval** | 查询向量库或搜索系统，基于用户查询收集相关文档或文本段落 |
| 2 | **Preprocessing** | 从检索到的内容中**抽取或摘要**关键信息 |
| 3 | **Prompt Structuring** | 把检索到的上下文与用户查询**组合进一个定义良好的模板**，该模板**指示 LLM 如何使用上下文** |

**示例**：用户问 *"What is the capital of France?"*，系统检索到含 "The capital of France is Paris." 的文档，prompt 显式呈现：

```
• Context: "The capital of France is Paris."
• Question: "What is the capital of France?"
• Instruction: "Use the above context to provide an answer."
```

> [!note] 三段式结构 = Context + Question + Instruction
> **第三段的 Instruction 最容易被忽略，但它决定了模型是否会"只依据上下文回答"**。缺了它，模型就会自由发挥。

#### 5.8.2 Prompt Engineering for RAG Systems（p174）

> [!note] 目标
> 设计 prompt 以引导 LLM **有效利用检索到的上下文**，同时**最小化幻觉**并保证答案 **grounded**。

| 策略 | 说明 | 示例 |
|---|---|---|
| **Instructional Prompts** | **清晰指示**模型如何纳入所给上下文 | "You are an AI assistant. **Use only the context below** to answer the question. **If the answer is not in the context, say 'I don't know.'**" |
| **Few-Shot Examples** | 含若干**相似查询与理想回复**的示例，帮 LLM 理解期望的**格式与深度** | Context: "The capital of Italy is Rome." / Question: "What is the capital of Italy?" / Answer: "Rome." |
| **Constraints** | 为 LLM 设定**明确边界**，使其**优先检索到的上下文**，避免纳入无关信息 | "**Only use the given context** to answer the following query." |

#### 5.8.3 Handling Multi-turn Conversations in RAG（p175）

多轮对话需要**跨多次交互维持上下文**：系统必须**同时整合新查询与过去交互**，保证回复的连续性与连贯性。

| 方法 | 说明 | 示例 |
|---|---|---|
| **History Summarization** | 不纳入每条历史消息，而是**摘要**早期交互的要点，**在保留上下文的同时减少 token 用量** | "Previously, we discussed that the Eiffel Tower is in Paris and was designed by Gustave Eiffel." |
| **Dynamic Context Updating** | **只追加会话历史中最相关的部分**到 prompt，与新查询并列 | "Earlier, you mentioned details about Paris landmarks. Now, you ask about the construction date of the Eiffel Tower." |
| **Context Window Management** | 会话很长时，**截断或摘要**较旧消息，在**不丢失关键上下文**的前提下保持在 token 限制内 |

> [!note] 对应到代码
> 这三条分别对应 3.2 的 `ConversationSummaryMemory`、`ConversationSummaryBufferMemory`、`ConversationTokenBufferMemory`。
> RAG 场景更常见的做法是：**先用 LLM 把"历史 + 新查询"压缩成一个独立查询（query condensation），再用它去检索** —— 否则历史里的代词（"它"、"那个"）会让检索失效。

#### 5.8.4 Balancing Retrieved Information and Model Knowledge（p176）

> [!warning] 核心难点
> 平衡**显式检索到的上下文**与**模型预训练知识**。过度偏向任一方，要么导致答案不完整，要么产生不必要的幻觉。

| 策略 | 说明 | 示例 |
|---|---|---|
| **Weighting Retrieved Context** | 构造 prompt 时**强调检索到的上下文** | "Use the following context to answer the question. **If the context is insufficient, you may use your own knowledge, but indicate the uncertainty.**" |
| **Relevance Filters** | 确保**只有高度相关的信息**被纳入上下文，使模型的通用知识**只作补充，而非覆盖**检索数据 | — |
| **Fallback Mechanisms** | 若检索到的上下文**稀疏或含糊**，prompt 可指示模型**依赖其内部知识** | "If the retrieved information does not cover the answer, provide your best guess based on general knowledge." |

> [!note] 三档策略对照（复习要点）
> | 档位 | prompt 措辞 | 行为 | 风险 |
> |---|---|---|---|
> | **严格** | "Use **only** the context... If not, say I don't know." | 绝不外推 | 召回不好就拒答，体验差 |
> | **折中** | "Use context... if insufficient, may use own knowledge, **but indicate uncertainty**" | 外推但**声明不确定性** | 推荐 ✅ |
> | **宽松** | "If not covered, provide your best guess" | 自由生成 | 幻觉风险高 |

#### 5.8.5 Techniques for Maintaining Coherence and Relevance（p177）

| 技术 | 说明 | 示例 |
|---|---|---|
| **Chunk Prioritization** | 对检索到的 chunk 排序，把**最相关或最权威**的信息放在 prompt **最前面** | 关于历史事件的查询，确保 prompt **以时间上准确且高度相关的段落开头** |
| **Post-Processing** | LLM 生成答案后**再做加工**以润色：语法纠正、**为清晰重排句子**、**核验关键事实** | — |
| **Feedback Loops** | 纳入用户反馈，**持续改进 prompt 与检索流程** | 若用户频繁反馈某些回答跑题，系统可**调整 prompt 模板**以更强调上下文 |

> [!note] Chunk Prioritization 的依据
> **LLM 对 prompt 开头与结尾的内容注意力最高（"lost in the middle" 现象）**，把最关键的 chunk 放最前面能显著提升答案质量 —— 这正是强调"排序"的原因。

**Example in Practice（p178）**：客服场景，用户问 *"How do I reset my router?"* → LangChain 检索排障文档与用户指南 → 整合进结构化 prompt → 用 prompt engineering 保证 LLM 生成**清晰、准确且引用具体排障步骤**的回复，并**连贯地处理后续追问**。

### 5.9 Ethical Considerations and Best Practices（p178）

#### 5.9.1 Handling Sensitive Information in RAG Systems（p178）

> [!warning] 风险
> 敏感信息可能被 RAG 系统**无意中检索到或生成出来**，带来**隐私侵犯或数据滥用**风险。必须实施防止敏感数据暴露的策略。

| 措施 | 说明 |
|---|---|
| **Content Filtering** | **在建立索引之前**应用预处理技术**识别并脱敏**敏感信息。系统可扫描 **"SSN"、"credit card"、"password"** 等词并**替换为占位文本**，确保敏感细节不会被存储或在检索中被使用 |
| **Access Control** | 实施**严格控制**以限制对敏感数据集的访问。**只有授权用户或系统**可查看或修改这些数据，最小化意外暴露风险 |
| **Ethical Guidelines** | 制定并执行明确的伦理准则，规定敏感信息在**检索过程中**与**生成输出中**该如何处理，作为开发者与用户的责任框架 |

**示例**：金融应用中，若查询无意包含信用卡详情，**健壮的系统会在处理或索引之前自动检测并脱敏**这些信息。

#### 5.9.2 Bias Mitigation in Retrieval and Generation（p179）

> [!note] 偏差来源
> 可能来自**训练数据、索引过程，甚至语言模型本身**。不加约束的偏差会导致**不公平或失衡**的回复。

| 技术 | 说明 |
|---|---|
| **Balanced Training Data** | 确保用于**训练与索引**的数据**多样化**并代表**各种视角**，降低回复偏斜的可能 |
| **Bias Detection Tools** | 用专门工具**分析并检测**检索与生成输出中的偏差；检测到后通过**调整模型或训练过程**予以纠正 |
| **Contextual Adjustments** | 微调 prompt 与检索方法以**避免刻板印象或有偏关联**。例：检索"发明家"信息时，**指示系统纳入来自多元背景的创新者** |

**示例**：若系统被要求检索发明家信息，prompt 可**明确鼓励纳入来自不同文化与地区的发明家**，保证结果均衡且包容。

#### 5.9.3 Transparency and Explainability in RAG（p180）

| 方法 | 说明 |
|---|---|
| **Citation of Sources** | **展示用于生成回复的文档或数据 chunk**，帮助用户**核实信息来源**并评估其可信度 |
| **Explainable AI Techniques** | 使用能**洞察决策过程**的模型与方法，如提供**置信度分数**或**详细拆解**各信息片段对最终答案的贡献 |
| **User-Friendly Interfaces** | 开发**清晰展示出处信息**的界面，如所用来源及其**对应相关性分数**，为用户打开一扇观察系统内部推理的窗口 |

**示例**：学术研究工具中，用户查询某个历史事实时，系统**展示关键源文本及置信度评级**，标明哪些来源对生成回复影响最大。

> [!note] 落地方式
> LangChain 里要拿到引用，需让 chain **返回检索到的 `Document` 而不只是字符串**（如 `RetrievalQA` 的 `return_source_documents=True`），再用 `Document.metadata` 渲染出处。这也是 3.3.3 `VectorStoreQAWithSourcesTool` 的用途。

#### 5.9.4 Data Privacy and Compliance Considerations（p180）

> [!note] 合规要求
> 遵守 **GDPR 或 CCPA** 等数据隐私法规，对任何处理个人数据的系统都至关重要。合规既保护用户权利，也**防止法律与声誉风险**。

| 考量 | 说明 |
|---|---|
| **Data Anonymization** | **在索引之前**移除或掩码数据集中的**个人标识符**，最小化暴露个人数据的风险 |
| **Audit Trails** | 维护系统内**数据访问与使用的详细日志**；审计轨迹确保**每次交互都被记录**，便于追责与排查 |
| **Consent Mechanisms** | 实施要求**用户明示同意**数据使用的流程；用户应有**查看、编辑或删除**其个人数据的选项，确保对敏感信息的控制权 |

**示例**：医疗信息系统在把数据用于训练或检索前，**对所有个人标识符（邮箱、电话、患者 ID）做匿名化**；并告知患者数据将如何使用且**必须取得同意**。

### 5.10 Conclusion（p181）

本章覆盖了用 LangChain 构建 RAG 系统的各个构建块，**从基础概念到高级实现与优化**。通过**融合检索与生成**，RAG 系统提供**准确、最新、上下文感知**的回复，解决了独立 LLM 的关键局限。

### 5.11 Key Takeaways（p181）

- RAG 系统把**相关文档的检索**与**基于 LLM 的响应生成**结合起来
- LangChain 支持**加载多样数据类型**与多种**切分策略**
- **Embedding 模型与向量库**支撑相似度搜索
- **高级检索与排序技术**提升性能
- RAG 流水线需要**精心的 prompt 设计、上下文整合与调优**
- **伦理考量（偏差、隐私、可解释性）**对负责任部署至关重要

> [!tip] 承上启下
> 接下来探索如何用 **LangServe、**LangSmith**、LangGraph** 部署、优化与监控语言模型工作流 —— 它们分别支撑**生产级部署、高级调试、复杂模块化 AI 工作流设计**，把应用从原型推向可伸缩、可维护的系统。

## 第 6 章 LangServe, LangSmith, and LangGraph（p183）

> [!abstract] 本章主线
> 生态三件套：**LangServe（部署）→ LangGraph（编排）→ LangSmith（调试与评估）**。
> - **LangServe** —— 把链**部署为可扩展、高效推理的 API**
> - **LangGraph** —— 用**图执行**构建结构化 agentic 工作流
> - **LangSmith** —— **调试、优化、微调**语言模型的框架，提升性能、准确性与可靠性

> [!info] 建议复习原书图表：第 184–185 页 - 图 6-1 LangChain ecosystem in action（含三件套对比大表）
> | Feature | LangServe | LangSmith | LangGraph |
> |---|---|---|---|
> | **Purpose** | 把 LangChain 应用**部署为 API** | LangChain 应用的**调试、监控与评估** | 在 LangChain 中构建**复杂多步工作流** |
> | **Key Functionality** | 把链转为**基于 FastAPI 的服务**，简化部署，提供供其他服务集成的 API 端点 | 提供**详细执行 trace**，记录并可视化中间步骤，助力**模型评估与调试** | 支持基于 **DAG（有向无环图）** 的链式编排，支持复杂**分支与并行**处理，支持**结构化流程控制** |
> | **When to Use** | 需要把 GenAI 应用**暴露为 API** 供外部集成时；在生产中部署 LangChain 模型时 | 排查与优化 LangChain 应用性能时；需要洞察 **token 用量、延迟、错误跟踪**时 | GenAI 工作流**涉及多步骤、条件分支，以及不同模型或数据源间依赖**时 |
> | **Best For** | 把 LangChain 应用**作为 API 提供服务**，无缝部署到云环境 | 需要**深度可见性**（调试、日志、性能调优）的开发者与 ML 工程师 | 需要**带依赖与条件逻辑的结构化 AI 工作流**、要试验不同处理路径的应用 |
> | **Example Use Case** | 把 chatbot 或文档摘要服务**部署为 API** | 分析与调试 **RAG** 流水线，跟踪链执行与**失败点** | 设计一个客服 chatbot：先检索知识库 → 摘要 → **再用另一个 AI 模型校验回复** |
>
> 核心结论：**三者职责正交且互补** —— Serve 管"对外提供能力"，Smith 管"看清内部发生了什么"，Graph 管"内部怎么组织"。

### 6.1 LangServe（p185）

> [!note] 定义
> LangServe 是**部署 LangChain 应用的必备工具**，提供把链作为 API 服务的**精简途径**。**构建在 FastAPI 与 Uvicorn 之上**，使开发者能为 LLM 应用创建**可扩展、生产就绪**的推理端点。

#### 6.1.1 Uses of LangServe（p185）

##### Custom Deployments（p185）

首要用途：**把自定义 LangChain 应用部署为 API**。用 LangServe 可以把链**包装成端点**，供外部应用访问。

**Example: Deploying a Custom Chain with LangServe（p186）**

```python
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate
from langchain.llms import OpenAI
from langserve import add_routes
from fastapi import FastAPI

# Define a simple chain
prompt = PromptTemplate(input_variables=["question"], template="Answer the following question: {question}")
llm = OpenAI()
chain = LLMChain(llm=llm, prompt=prompt)

# Create FastAPI app
app = FastAPI()
add_routes(app, chain, path="/generate")

# Run the server using uvicorn
# uvicorn filename:app --host 0.0.0.0 --port 8000
```

> [!note] 部署三要素
> | 要素 | 说明 |
> |---|---|
> | `add_routes(app, chain, path="/generate")` | 把 chain 挂载到 FastAPI 的 `/generate` 路径 |
> | `FastAPI()` | 应用容器 |
> | `uvicorn filename:app --host 0.0.0.0 --port 8000` | 启动命令（**production 不建议 `--reload`**） |
>
> 挂载后自动获得 `/generate/invoke`、`/generate/stream`、`/generate/batch` 以及 `/generate/playground`（交互式调试页面）等端点。

##### Integration with LangChain and Other Frameworks（p186）

- 与 LangChain **无缝集成**，可轻松服务各种链
- 也能与 **Flask、Django** 等框架，以及 **AWS Lambda** 等云服务**协同工作**
- 允许通过**不同 API 路由服务多条链**，便于管理不同功能

##### LangServe API Configuration with Observability（p186）

LangServe **支持流式响应**，适合需要**实时文本生成**的应用（如 chatbot）。

```python
import langfuse
from langchain_core.runnables.config import RunnableConfig
from langfuse import Langfuse
from langfuse.langchain import CallbackHandler
from fastapi import FastAPI
from langserve import add_routes

# Initialize the main Langfuse client for auth checking
langfuse_client = Langfuse()
# Initialize the callback handler for LangChain integration
langfuse_handler = CallbackHandler()

# Test the connection using the main client
try:
    langfuse_client.auth_check()
    print("Langfuse connection successful!")
except Exception as e:
    print(f" Langfuse connection failed: {e}")

config = RunnableConfig(callbacks=[langfuse_handler])
llm_with_langfuse = llm.with_config(config)

# Setup server
app = FastAPI()
# Add Langserve route
add_routes(
    app,
    llm_with_langfuse,
    path="/test-simple-llm-call",
)
```

> [!note] 可观测性接入范式（重要）
> ```python
> config = RunnableConfig(callbacks=[handler])
> runnable_with_obs = runnable.with_config(config)
> ```
> 这正是第 3 章 3.5 节 `BaseCallbackHandler` 的落地：**把 handler 通过 `RunnableConfig` 注入，再用 `.with_config()` 绑定到 Runnable**。
> 本例用的是 **Langfuse**（第三方开源可观测平台）；换成 LangSmith 只需把 handler 换成 `LangChainTracer` 或设置 `LANGCHAIN_TRACING_V2=true` 环境变量。
> 好习惯：启动时先 `auth_check()`，**连接失败要显式打印**，否则会静默丢失全部 trace。

##### Advantages of Using LangServe（p188）

| 优势 | 说明 |
|---|---|
| **Ease of Deployment** | 把 LLM 链部署为 API **非常直接** |
| **Scalability** | 支持**云部署与容器化** |
| **Streaming Support** | 赋能**实时应用** |
| **Multi-chain Support** | 可用不同路由服务**多条功能不同的链** |
| **Integration** | 与各类**云平台与框架**良好协作 |

### 6.2 LangGraph（p188）

> [!note] 定义
> LangGraph 是**用于在 LangChain 应用中创建结构化、agentic 工作流**的强大库。通过**基于图的执行**，让开发者创建**动态、可适应、模块化**的 AI 工作流，高效处理复杂交互与依赖。

#### 6.2.1 Uses of LangGraph（p188）

LangGraph 通过引入**基于图的执行**来扩展 LangChain 能力：开发者**用节点（nodes）与边（edges）定义工作流**。这对管理复杂 AI 驱动应用尤其有用，能保证**模块化与可伸缩性**。

#### 6.2.2 Application of LangGraph with LangChain Deployments（p188）

> [!note] 与 Chain 的根本区别
> **不再是顺序链（sequential chains）**，开发者可以在应用中定义**分支路径、循环（loops）与决策过程**。

**Example: Creating a Graph-Based AI Workflow（p189）**

```python
from langgraph.graph import StateGraph, START, END
from langchain_openai import OpenAI
from langchain.prompts import PromptTemplate
from typing_extensions import TypedDict

# Define state using TypedDict (recommended approach)
class QueryState(TypedDict):
    query: str

def process_query(state: QueryState) -> QueryState:
    response = llm.invoke(f"Answer this question: {state['query']}")
    return {"query": response}

# Create the graph
workflow = StateGraph(QueryState)
workflow.add_node("process", process_query)
workflow.add_edge(START, "process")
workflow.add_edge("process", END)
app = workflow.compile()

# Run the graph
initial_state = {"query": "What is LangGraph?"}
result = app.invoke(initial_state)
print(result["query"])
```

> [!note] LangGraph 五步骨架（必背）
> | 步骤 | API | 说明 |
> |---|---|---|
> | 1. 定义状态 | `class QueryState(TypedDict)` | **推荐用 TypedDict** 声明状态结构 |
> | 2. 定义节点 | `def process_query(state) -> dict` | 节点是**接收 state、返回 state 增量**的函数 |
> | 3. 建图 | `workflow = StateGraph(QueryState)` | 用状态类型初始化 |
> | 4. 加节点/边 | `add_node` / `add_edge(START, ...)` / `add_edge(..., END)` | `START` 与 `END` 是**特殊哨兵节点** |
> | 5. 编译并运行 | `app = workflow.compile()` → `app.invoke(initial_state)` | 编译后才可执行 |
>
> 节点返回值 `{"query": response}` 会被**合并进 state**（覆盖同名键）—— 这是 LangGraph 的状态更新语义。

> [!warning] 原文代码小问题
> `process_query` 里用的是 `llm.invoke(...)`，但 import 的是 `from langchain_openai import OpenAI`（并赋值给谁并未写出）；前面 6.1 的示例用的是 `llm = OpenAI()`。**`llm` 在本段未定义**，需要自行初始化。

#### 6.2.3 Building Agentic Workflows with LangGraph（p189）

LangGraph **擅长管理 agentic 工作流**：允许设计**多个 agent 动态交互**的系统。特别适合需要**决策、多个 LLM 相互交互、自适应推理**的应用。

#### 6.2.4 Additional Applications of LangGraph（p189）

| 场景 | 说明 |
|---|---|
| **Automated Customer Support** | 设计客服工作流：**多个 agent 分别处理查询的不同方面** —— 检索订单详情、提供排障步骤、**必要时升级（escalating）**问题 |
| **Decision Support Systems** | 与外部数据源和 API 集成，创建**分析数据、生成洞见并动态给出建议**的决策支持系统 |
| **Intelligent Data Pipelines** | 编排数据处理工作流：**不同节点分别负责数据清洗、转换与模型推理**，实现可伸缩、可维护的 AI 驱动流水线 |

### 6.3 LangSmith（p190）

> [!note] 定义
> LangSmith 是**增强 LangChain 应用开发、调试与部署**的强大工具。通过提供**可观测性（observability）、评估（evaluation）与监控（monitoring）**能力，它简化 AI 开发者的工作流，确保 AI 应用**更高效、更健壮、更可靠**。

#### 6.3.1 Application of LangSmith with LangChain Deployments（p190）

与 LangChain 部署**无缝集成**，使开发者能够：

| 能力 | 说明 |
|---|---|
| **Monitor and Debug AI Workflows** | **跟踪执行路径**、理解**推理模式**、调试 LangChain 应用中的问题 |
| **Optimize Prompt Engineering** | 试验不同 prompt、**衡量其有效性**并快速迭代以改进模型回复 |
| **Evaluate Performance Metrics** | 提供评估工具，用 **accuracy、relevance** 等多种指标评估 AI 输出质量 |
| **Enhance Version Control and Experiment Tracking** | **存储并比较** AI 工作流的不同版本，分析随时间发生的改进 |

> [!note] 原文一句："This example demonstrates how LangSmith helps track agent execution and monitor its interactions in real-time" —— 但**本页并未给出示例代码**。复习时记住它的四类能力即可。

#### 6.3.2 Streamlining AI Development with LangSmith（p191）

| 能力 | 说明 |
|---|---|
| **Logging and Observability** | **捕获 LangChain 应用执行的每一步** |
| **Error Handling** | **检测失败点**并记录错误消息 |
| **Automated Testing** | 提供**内置评估指标**，在部署前测试 AI 工作流 |
| **Data Insights and Analytics** | 帮助开发者**分析用户交互**并优化系统性能 |

> [!tip] 与第 5 章呼应
> 5.1.2 的 Step 5 "Evaluate and Optimize" 明确说：**用 LangSmith 做调试、监控与微调**。所以 RAG 系统的评估闭环 = **LangSmith 数据集 + 评估器 + trace 对比**。

#### 6.3.3 Setting Up and Managing Projects with LangSmith（p191）

LangSmith 通过把 AI 工作流组织成**结构化项目**来实现高效项目管理：

| 功能 | 说明 |
|---|---|
| **Creating a New Project** | 把相关的 LangChain 组件**归组到单一项目**下 |
| **Managing API Keys and Access Controls** | **安全管理 API key 与访问权限**，支持团队协作 |
| **Tracking Model Variants** | 在项目内**比较 AI 模型的不同版本** |

### 6.4 Key Takeaways（p192）

- **LangServe** 简化 LangChain 应用的部署，使其成为**可扩展、生产就绪的 API**
- **LangSmith** 为 LangChain 工作流提供**强大的调试、可观测性与实验跟踪**
- **LangGraph** 通过**基于图的执行**支持**结构化、有状态、基于 agent** 的工作流
- 三者共同保障企业级 GenAI 系统的**可伸缩性、可靠性与可维护性**

> [!tip] 承上启下
> 下一章探索**如何为微调准备与格式化数据**，以及 LangChain 如何在其中提供帮助 —— 包括**管理 memory、算力约束，以及把微调后的模型集成进 LangChain 工作流**以实现无缝执行。

## 第 7 章 LangChain and NLP（p193）

> [!abstract] 本章主线
> NLP 是多数语言模型应用的核心。本章用 LangChain 做三类事：**情感分析与分类**（LLM 路线 + 传统 ML 路线 + 混合）、**模型选型与系统评估**、**面向特定任务的微调**（数据准备 → 训练 → 推理 → 集成回 LangChain）。

### 7.1 NLP Techniques in LangChain（p193）

> [!note] LangChain 对 NLP 的价值
> NLP 是 LangChain 功能的**核心**，使应用能理解、处理与生成人类语言。LangChain 通过**简洁而强大的抽象**提供框架，让开发者调用各种 NLP 技术。
> 它提供**标准化的方式来串联不同的语言处理组件**：**无需在不同 NLP 模型与服务之间编写复杂的集成代码**，而是提供一致接口，让开发者**专注解决业务问题**而非技术集成难题。
> **框架的强项在于：在保持灵活性的同时，把使用不同语言模型的复杂性抽象掉。**

#### 7.1.1 Sentiment Analysis and Classification（p193）

> [!note] 为什么用 LLM 做情感分析
> 情感分析对理解**客户反馈、社媒提及、产品评价、工单**至关重要。**传统规则方法常常力有不逮**，因为它**无法理解上下文、讽刺或细微表达**。LLM 方法利用其**上下文理解能力**提供更准确的情感判定，而 LangChain 让这件事变简单。

**Basic Sentiment Analysis Implementation（p194）**

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# Simple sentiment analysis chain
sentiment_prompt = ChatPromptTemplate.from_template(
    "Analyze the sentiment of the following text. Respond with only 'positive', 'negative', or 'neutral'.\n\nText: {text}"
)

llm = AzureOpenAI(deployment_name="dp-gpt-35-turbo-instruct", model_name="gpt-35-turbo-instruct")
sentiment_chain = sentiment_prompt | llm | StrOutputParser()

# Example usage
text = "This is a great product! I love it."
sentiment = sentiment_chain.invoke({"text": text})
print(f"Sentiment: {sentiment}")
```

**Breaking Down the Components（3 点）**：

| # | 组件 | 作用 |
|---|---|---|
| 1 | **ChatPromptTemplate** | 创建**带占位符的可复用 prompt 模板**。`{text}` 使我们可以**动态插入不同文本**去分析，同时保持指令一致 |
| 2 | **LLM Integration** | `AzureOpenAI` 实例连接到 Azure 的 OpenAI 服务。LangChain **支持多个 LLM provider**，可轻松切换服务而**不改应用逻辑** |
| 3 | **Output Parsing** | `StrOutputParser()` 确保 LLM 响应以**干净字符串**返回，**去除格式化痕迹** |

**Building a Text Classifier（p195）—— 多类分类器**

```python
from langchain.chains import LLMChain
from langchain_core.prompts import PromptTemplate

# Multi-class classification template
classification_template = """
Classify the following text into one of these categories:
- Product Question
- Technical Support
- Billing Issue
- Feature Request
- Complaint
Text: {text}
Classification (respond with only the category name):
"""

classification_prompt = PromptTemplate(
    input_variables=["text"],
    template=classification_template
)
classifier_chain = LLMChain(llm=llm, prompt=classification_prompt)
llm = AzureOpenAI(deployment_name="dp-gpt-35-turbo-instruct", model_name="gpt-35-turbo-instruct")

# Example usage
category = classifier_chain.run("My subscription was charged twice this month.")
print(f"Category: {category}")
```

**Key Design Considerations**：

| 考量 | 说明 |
|---|---|
| **Clear Categories** | prompt **显式列出所有可能类别**，帮助 LLM 做出一致的分类 |
| **Specific Instructions** | 要求"**只输出类别名**"，避免出现会拖累下游处理的冗长回复 |
| **Real-World Application** | 该分类器可**自动把客户咨询路由到相应的支持团队** |

> [!warning] 原文代码顺序错误
> `classifier_chain = LLMChain(llm=llm, prompt=classification_prompt)` 出现在 `llm = AzureOpenAI(...)` **之前** —— 此处 `llm` 用的是前一个代码块里定义的实例（p194 的 `dp-gpt-35-turbo-instruct`），所以能跑通；但**按本段顺序看是先用后定义**，属编辑失误。

**Advanced Classification with Structured Output（p196）**

生产应用常不只想要类别标签，还要**置信度分数、备选分类或额外元数据**：

```python
from langchain.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field
from typing import List, Dict

class ClassificationResult(BaseModel):
    primary_category: str = Field(description="The main category of the text")
    confidence: float = Field(description="Confidence score between 0 and 1")
    secondary_categories: List[Dict[str, float]] = Field(
        description="Other possible categories with confidence scores"
    )

classification_parser = PydanticOutputParser(pydantic_object=ClassificationResult)

advanced_classification_prompt = PromptTemplate(
    template="Classify the following text:\n{text}\n{format_instructions}",
    input_variables=["text"],
    partial_variables={"format_instructions": classification_parser.get_format_instructions()}
)

advanced_classifier = advanced_classification_prompt | llm | classification_parser

# Example usage:
user_input = "I'm having trouble logging into my account. I think my password might be incorrect."
result = advanced_classifier.invoke({"text": user_input})
print(result)
print(f"Primary Category: {result.primary_category}")
print(f"Confidence: {result.confidence}")
print(f"Secondary Categories: {result.secondary_categories}")
```

输出：

```
primary_category='Technology' confidence=0.8
secondary_categories=[{'Account Management': 0.6}, {'Information Technology': 0.4}]

Primary Category: Technology
Confidence: 0.8
Secondary Categories: [{'Account Management': 0.6}, {'Information Technology': 0.4}]
```

**Understanding Structured Output Parsing（4 点）**：

| # | 要点 | 说明 |
|---|---|---|
| 1 | **Pydantic Models** | 定义期望输出的**确切结构**，含**数据类型与校验规则** |
| 2 | **Format Instructions** | parser **自动生成指令**，告诉 LLM 如何格式化响应以匹配期望结构 |
| 3 | **Type Safety** | 解析结果是**带类型的 Python 对象**，避免意外响应格式导致的运行时错误 |
| 4 | **Rich Information** | 不只是类别，还得到**置信度分数与备选可能**，支持更精细的决策 |

> [!note] `partial_variables` 的作用（重点）
> `PromptTemplate(..., input_variables=["text"], partial_variables={"format_instructions": ...})` —— **预先把格式指令"部分填充"进模板**，因此调用时**只需传 `{"text": ...}`**，不必每次都手动带 `format_instructions`。这是把 parser 与 prompt 绑定的标准手法。
>
> ⚠️ 注意输出中的 `primary_category='Technology'`：模板里**从未列出 Technology 这个类别**（前例列的是 Product Question / Technical Support 等）。模型**自行编造了类别** —— 说明**不列举候选类别时，输出会失控**。这正是上一条 "Clear Categories" 的意义。

**Integrating Traditional ML Models（p198）**

LLM 虽强，但有时你需要传统 ML 的**速度、成本效益或特定性能特征**。LangChain 让集成 scikit-learn 等库变得容易：

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.pipeline import Pipeline
import numpy as np

# Training data
texts = ["I love this product", "This doesn't work", "How do I install this?"]
labels = ["positive", "negative", "question"]

# Create a scikit-learn pipeline
ml_classifier = Pipeline([
    ('tfidf', TfidfVectorizer()),
    ('clf', MultinomialNB())
])
ml_classifier.fit(texts, labels)

# Wrap in a LangChain tool
from langchain.tools import Tool

def classify_text(text):
    pred = ml_classifier.predict([text])[0]
    proba = ml_classifier.predict_proba([text])[0]
    confidence = np.max(proba)
    return {"classification": pred, "confidence": float(confidence)}

classification_tool = Tool(
    name="TextClassifier",
    func=classify_text,
    description="Classifies text as positive, negative, or question"
)

# example usage
text_to_classify = "This is an awesome product!"
result = classification_tool.run(text_to_classify)
print(result)
```

**Advantages of Hybrid Approaches（混合路线优势）**：

| 优势 | 说明 |
|---|---|
| **Speed** | 传统 ML 模型延迟通常**低于 LLM API 调用** |
| **Cost** | 推理**无按 token 计费** |
| **Privacy** | 模型可**完全在本地（on-premises）运行** |
| **Consistency** | 相同输入**输出确定** |
| **Integration** | LangChain 的 **Tool 接口**使其与 LLM 组件无缝组合 |

> [!note] 混合架构范式（呼应第 9 章）
> **传统 ML 做高频、确定性、低成本的分类；LLM 做复杂、开放、需要推理的少数 case。** 用 Tool 包装传统模型后，agent 可以像调用任何工具一样调用它 —— 这就是第 9 章 **Hybrid AI Architectures** 的雏形。

**Model Selection Strategies（p199）**

> [!note] 作者观点
> **模型选择常被忽视，但对生产成败至关重要**。不同模型擅长不同任务，"最好的"模型取决于你的具体需求。

```python
from langchain.chains import LLMChain
from langchain.evaluation import load_evaluator
import pandas as pd

def evaluate_models_on_task(models, task_examples, evaluation_criteria):
    results = []
    # Create evaluator
    evaluator = load_evaluator("labeled_score", criteria=evaluation_criteria)
    for model_name, model in models.items():
        chain = LLMChain(llm=model, prompt=task_examples["prompt"])
        # Run evaluations
        scores = []
        for example in task_examples["examples"]:
            prediction = chain.run(example["input"])
            score = evaluator.evaluate_strings(
                prediction=prediction,
                reference=example["expected"]
            )
            scores.append(score["score"])
        results.append({
            "model": model_name,
            "avg_score": sum(scores) / len(scores),
            "min_score": min(scores),
            "max_score": max(scores)
        })
    return pd.DataFrame(results)

# Example usage
models = {
    "gpt-3.5-turbo": llm,
    "gpt-4": llm,
    "claude-3-sonnet": ChatAnthropic(model="claude-3-sonnet-20240229")
}

classification_examples = {
    "prompt": PromptTemplate(
        template="Classify the sentiment: {text}",
        input_variables=["text"]
    ),
    "examples": [
        {"input": {"text": "I love this product"}, "expected": "positive"},
        {"input": {"text": "This is terrible"}, "expected": "negative"},
        # Add more examples
    ]
}

results = evaluate_models_on_task(models, classification_examples, "correctness")
print(results)
```

> [!warning] 示例代码的问题
> `models` 字典里 `"gpt-3.5-turbo": llm` 与 `"gpt-4": llm` **指向同一个 `llm` 对象** —— 这样的对比**没有意义**（两个"模型"实际是同一个）。要做真实对比必须分别实例化不同的模型对象。

**Systematic Model Evaluation（4 点收益）**：

| # | 收益 | 说明 |
|---|---|---|
| 1 | **Standardized Testing** | 所有模型用**同样的样例**，保证公平比较 |
| 2 | **Multiple Metrics** | **平均值、最小值、最大值**分数揭示**一致性**（不只看均分） |
| 3 | **Automated Process** | 减少人工投入与**人为偏差** |
| 4 | **Extensible Framework** | 易于**新增模型或评估标准** |

> [!note] `load_evaluator("labeled_score", criteria="correctness")`
> 这是 LangChain 的**字符串评估器**家族：用 LLM 按给定 criteria（如 `correctness`、`helpfulness`、`relevance`）对 `prediction` vs `reference` 打分。
> 家族成员：`load_evaluator("criteria", criteria=...)`（无需参考答案）、`"labeled_criteria"`、`"labeled_score"`（需要 reference）、`"embedding_distance"`、`"exact_match"`、`"qa"` 等。
> 生产上把这些评测搬到 **LangSmith** 的 dataset + evaluator 上跑，才能形成回归基线。

### 7.2 Fine-Tuning for Specific Tasks（p191 / 原文 p201）

> [!note] 何时需要微调
> 当**现成模型不能满足要求**时，微调有时能**显著提升**某些特定 NLP 任务的表现。

#### 7.2.1 Understanding When to Fine-Tune（p201）

> [!info] 建议复习原书图表：第 202 页 - 表「Decision Factor: Fine-Tuning vs Prompting」
> | Decision Factor | Fine-Tuning | Prompting |
> |---|---|---|
> | Task requires consistent formatting | **Yes** | No |
> | High volume of similar queries | **Yes** | No |
> | Need for reduced latency | **Yes** | No |
> | Specialized domain knowledge | **Yes** | No |
> | Confidential data considerations | **Yes** | No |
> | General knowledge tasks | No | **Yes** |
> | Infrequent or varied queries | No | **Yes** |
> | Rapidly changing requirements | No | **Yes** |
>
> 核心结论：**微调换来的是"一致性、速度、领域深度与数据不出域"，代价是"灵活性与迭代速度"**。需求变化快的场景坚决不要微调。

**When Fine-Tuning Makes Sense（5 条）**：

| 场景 | 说明 |
|---|---|
| **Consistency** | 需要**高度一致的输出格式**，而这是单纯靠 prompting 难以做到的 |
| **Domain Expertise** | 面向**医疗诊断、法律分析、技术文档**等专业领域 |
| **Volume** | 处理**成千上万相似请求**，微调成本可被**降低的 per-token 费用**抵消 |
| **Latency** | 响应速度关键，且**更小的微调模型**能胜出更大的通用模型 |
| **Privacy** | 数据敏感性要求**本地部署**模型 |

#### 7.2.2 Preparing Fine-Tuning Data with LangChain（p202）

> [!note] 作者观点
> **数据准备是微调中最耗时的部分**。LangChain 简化了这一过程。（原文注明：**下面是用于演示的 dummy code**。）

```python
from langchain_community.document_loaders import CSVLoader
from langchain.prompts import FewShotPromptTemplate
import json

# Load example data
loader = CSVLoader("customer_support_data.csv")
data = loader.load()

# Format for fine-tuning
def prepare_openai_fine_tuning_data(data, instruction):
    formatted_data = []
    for item in data:
        example = {
            "messages": [
                {"role": "system", "content": instruction},
                {"role": "user", "content": item.page_content},
                {"role": "assistant", "content": item.metadata["response"]}
            ]
        }
        formatted_data.append(example)
    return formatted_data

instruction = "You are a customer support assistant. Provide helpful, accurate, and concise responses."
fine_tuning_data = prepare_openai_fine_tuning_data(data, instruction)

# Save in JSONL format
with open("fine_tuning_data.jsonl", "w") as f:
    for item in fine_tuning_data:
        f.write(json.dumps(item) + "\n")
```

**Data Preparation Best Practices（4 条）**：

| # | 实践 | 说明 |
|---|---|---|
| 1 | **Consistent System Messages** | 所有训练样本**使用相同的 system 指令** |
| 2 | **Quality over Quantity** | **100 条高质量样本常常胜过 1000 条平庸样本** |
| 3 | **Format Matching** | 确保训练数据**与你预期的使用场景格式匹配** |
| 4 | **JSONL Format** | OpenAI 微调**要求的格式**，**每行一个 JSON 对象** |

#### 7.2.3 Fine-Tuning Language Models（p204）

> 需要 HuggingFace API token：请创建 `HUGGINGFACEHUB_API_TOKEN`。

```python
from transformers import GPT2Tokenizer, GPT2LMHeadModel, Trainer,
                          TrainingArguments, DataCollatorForLanguageModeling
from datasets import load_dataset
import json
import torch

# Load tokenizer and model
model_name = "gpt2"
tokenizer = GPT2Tokenizer.from_pretrained(model_name)
model = GPT2LMHeadModel.from_pretrained(model_name)
tokenizer.pad_token = tokenizer.eos_token
model.config.pad_token_id = model.config.eos_token_id

# Load the dataset
data_files = {"train": "/content/fine_tuning_data.jsonl"}
dataset = load_dataset("json", data_files=data_files)

# Prepare prompt-response pairs
def process_messages(example):
    system_prompt = ""
    user_input = ""
    assistant_response = ""
    for message in example["messages"]:
        if message["role"] == "system":
            system_prompt = message["content"]
        elif message["role"] == "user":
            user_input = message["content"]
        elif message["role"] == "assistant":
            assistant_response = message["content"]
    # Combine into a single training sample
    full_prompt = f"System: {system_prompt}\nUser: {user_input}\nAssistant: "
    full_completion = assistant_response
    return {"input_text": full_prompt, "output_text": full_completion}

# Apply processing
processed_dataset = dataset.map(process_messages, remove_columns=["messages"])

# Tokenize
def tokenize_function(examples):
    inputs = [i + o for i, o in zip(examples["input_text"], examples["output_text"])]
    model_inputs = tokenizer(inputs, truncation=True, padding="max_length", max_length=512)
    return model_inputs

tokenized_dataset = processed_dataset.map(tokenize_function, batched=True)

# Data collator
data_collator = DataCollatorForLanguageModeling(tokenizer=tokenizer, mlm=False)

# Training arguments
training_args = TrainingArguments(
    output_dir="./gpt2-finetuned",
    overwrite_output_dir=True,
    num_train_epochs=3,
    per_device_train_batch_size=2,
    save_steps=500,
    save_total_limit=2,
    logging_steps=100,
    # evaluation_strategy="no",
    weight_decay=0.01,
    push_to_hub=False,
    fp16=torch.cuda.is_available(),
)

# Trainer
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_dataset["train"],
    data_collator=data_collator,
)

# Train
trainer.train()

# Save
model.save_pretrained("./gpt2-finetuned")
tokenizer.save_pretrained("./gpt2-finetuned")
```

**Fine-Tuning Process Breakdown（6 步）**：

| # | 步骤 | 说明 |
|---|---|---|
| 1 | **Model Loading** | 从**预训练模型**（本例 GPT-2）起步作为基础 |
| 2 | **Data Processing** | 把**对话格式转换成训练序列** |
| 3 | **Tokenization** | 把文本转成模型可处理的**数值 token** |
| 4 | **Training Configuration** | 设置超参：**学习率、batch size、epoch 数** |
| 5 | **Training Loop** | `Trainer` 类**封装复杂训练过程** |
| 6 | **Model Saving** | **持久化**微调后的模型以便后续使用 |

> [!note] 关键训练参数（本例取值）
> | 参数 | 值 | 含义 |
> |---|---|---|
> | `num_train_epochs` | **3** | 训练 3 轮 |
> | `per_device_train_batch_size` | **2** | 每设备 batch 2 |
> | `save_steps` | **500** | 每 500 步存一次 |
> | `save_total_limit` | **2** | 最多保留 2 个 checkpoint |
> | `logging_steps` | **100** | 每 100 步打日志 |
> | `weight_decay` | **0.01** | L2 正则 |
> | `fp16` | `torch.cuda.is_available()` | **有 GPU 才启用半精度** |
> | `push_to_hub` | **False** | 不推到 HuggingFace Hub |
> | `max_length` | **512** | tokenize 时截断/填充到 512 |
> | `mlm` | **False** | **因果语言建模**（非掩码语言建模），GPT-2 必须用 False |
>
> 另注：原文第 4 步提到"设置 learning rate"，但 `TrainingArguments` 里**并未显式设置 learning_rate**（用默认值 5e-5）。属**正文与代码不完全对应**。

#### 7.2.4 Using the Fine-Tuned Model for Inference（p207）

```python
from transformers import pipeline, GPT2Tokenizer, GPT2LMHeadModel

# 1. Load the fine-tuned GPT-2 model
model_path = "./gpt2-finetuned"   # path where your fine-tuned model is saved
tokenizer = GPT2Tokenizer.from_pretrained(model_path)
model = GPT2LMHeadModel.from_pretrained(model_path)

# Create a pipeline for text generation
generator = pipeline("text-generation", model=model, tokenizer=tokenizer, max_length=512)

# 2. Define the function to handle text generation
def generate_response(input_text):
    # Generate the response using the model pipeline
    result = generator(input_text, return_full_text=False)
    return result[0]['generated_text']

# 3. Example usage
query = "I can't reset my password"
response = generate_response(query)
print("\nResponse from fine-tuned model:\n")
print(response)
```

> [!note] `return_full_text=False` 的意义
> 只返回**新生成的部分**，不把输入 prompt 一并返回 —— 否则下游拿到的文本会包含重复的输入。

**Production Deployment Considerations（5 条，p207）**：

| # | 考量 | 说明 |
|---|---|---|
| 1 | **Model Versioning** | 跟踪不同模型版本及其表现 |
| 2 | **A/B Testing** | 用**真实流量**对比微调模型与基线模型 |
| 3 | **Monitoring** | 在生产中**跟踪模型性能指标** |
| 4 | **Fallback Strategies** | **准备好备用模型**，以防微调模型失效 |
| 5 | **Resource Management** | 微调模型可能有**不同的内存与算力需求** |

#### 7.2.5 Integration with LangChain Workflows（p208）

微调完成后，可通过**创建自定义 LLM wrapper** 或使用 LangChain 与主流**模型服务平台**的既有集成，把模型无缝接入工作流。

> [!note] 关键收益
> 可以在同一个应用内**为不同任务切换不同模型**，或随着用例演进**逐步迁移到专用模型**。
> 呼应 3.6.3 的结论：**LangChain 本身不做微调，只负责接入微调后的模型。**

### 7.3 Key Takeaways（p208）

- LangChain 支持把 **NLP 能力无缝集成**进工作流
- 你可以**构建并定制**针对特定用例的分类器
- **模型选择与调优**提供灵活性，可针对不同任务优化性能

> [!tip] 承上启下
> 下一章从「**理解文本**」转向「**采取智能行动**」：用 **LangGraph** 构建 AI agent，**编排决策、工具使用与多步工作流中的动态推理**。

## 第 8 章 Building AI Agents with LangGraph（p209）

> [!abstract] 本章主线
> 定义 Agent 的**循环模型** → 对比 **LLM vs Agent** → LangGraph 四大核心组件（Graph / State / Node / Edge）→ **Agent 的标准结构**与**自治 Agent** → 四种 **Agent 架构**（ReAct / Reflexion / Plan-and-Execute / Multi-agent）→ 两个案例（反思式内容生成、Text-to-SQL）。

### 8.0 Agent 的定义与循环（p209）

> [!note] AI Agent 定义
> Agent 是**使用 LLM 执行复杂、目标导向任务**的实体，通过**动态决定下一步采取什么行动**来完成任务。

**Agent 的 6 步循环（必背）**：

| # | 步骤 | 说明 |
|---|---|---|
| 1 | **Receive an input or goal** | 接收输入或目标 |
| 2 | **Reason about the next step using an LLM** | 用 LLM 推理下一步 |
| 3 | **Select a tool or action** | 选择工具或动作（搜索、计算器、API 调用） |
| 4 | **Execute the action** | 执行动作 |
| 5 | **Observe the result** | 观察结果 |
| 6 | **Repeat until goal met or stopping condition** | **重复**直到目标达成或触发停止条件 |

> [!note] Agent 依赖的三件事
> **tool usage（工具使用）、planning（规划）、sometimes memory（有时还有记忆）**。
> 例：一个研究型 agent 可能用**网络搜索工具**收集数据、**摘要器**压缩信息、**规划器**决定如何呈现。
> Agent 让 LLM 从 **one-shot prompting 走向 multi-step reasoning**，从而支撑 **AI 助手、任务自动化、决策支持系统**。

#### LLM vs. Agents（p209）

| 维度 | LLM | Agent |
|---|---|---|
| **本质** | **无状态且被动（stateless and reactive）**：仅基于给定输入与学到的参数生成回复 | 在 LLM 之上引入**自主性与推理层** |
| **记忆** | **不记得**过去的交互 | 能**存储与检索记忆** |
| **决策** | 无法随时间做自主决策 | 能**做决策、使用工具**、跨多步追求目标 |
| **能力边界** | 能对**单个问题**给出有用回复 | 能**拆解任务、选对工具、与环境交互、管理自身状态**以达成复杂目标 |

> [!note] 一句话概括区别（原文）
> **LLMs provide raw intelligence, while agents provide structured decision-making capabilities built around that intelligence.**
> （LLM 提供**原始智能**，Agent 提供**围绕该智能构建的结构化决策能力**。）

### 8.1 Core Components of LangGraph（p210）

#### 8.1.1 Graphs（p210）

图是 LangGraph 的**基础构建块**，定义应用的**整体结构与流程**：

```python
from langgraph.graph import StateGraph

# Create a graph with a specific state type
graph = StateGraph(StateType)
```

**Graph 包含三要素**：

| 要素 | 说明 |
|---|---|
| **Nodes** | 执行操作的组件 |
| **Edges** | 节点之间的连接，**指引流向** |
| **State** | **在整个执行过程中持续存在**的信息 |

#### 8.1.2 States and State Management（p210）

状态管理在 LangGraph 中至关重要 —— **State 让信息跨执行步骤持续存在**：

```python
from typing import TypedDict, Annotated

# Define a typed state
class AgentState(TypedDict):
    messages: Annotated[list[BaseMessage], operator.add]
    memory: dict
```

> [!note] `Annotated[list[BaseMessage], operator.add]` 的含义（重点）
> 这是 LangGraph 的 **reducer（归约器）** 机制：`messages` 字段**不是被覆盖，而是被 `operator.add` 追加合并**。
> 因此每个节点只需 `return {"messages": [new_msg]}`，LangGraph 会**自动把它追加到历史列表** —— 这正是**对话历史在多轮循环中不断累积**的实现方式。
> 若不加 reducer，后返回的 dict 会**覆盖**该字段。

**States 可以包含**：

- **Conversation history** —— 会话历史
- **Tool outputs and intermediate calculations** —— 工具输出与中间计算结果
- **Memory systems for long-term context** —— 用于长期上下文的记忆系统
- **Agent-specific knowledge** —— agent 专属知识

#### 8.1.3 Nodes（p211）

节点是**在图中执行操作的功能组件**：

```python
# Add nodes to the graph
graph.add_node("agent", agent_node)
graph.add_node("tool_executor", tool_executor)
```

| 常见节点类型 | 说明 |
|---|---|
| **LLM-powered agents** | 生成文本回复的 LLM 节点 |
| **Tool executors** | 执行特定任务的工具执行器 |
| **Memory components** | 存储与检索信息的记忆组件 |
| **Routers** | **按条件指引流向**的路由器 |

#### 8.1.4 Edges and Conditional Routing（p211）

边定义**信息如何在节点之间流动**：

```python
# Add basic edge
graph.add_edge("agent", "tool_executor")

# Add conditional edge
graph.add_conditional_edges(
    "agent",
    condition_function,
    {
        "use_tool": "tool_executor",
        "respond": "output"
    }
)
```

| 边的类型 | 说明 |
|---|---|
| **Simple** | 总是从一个节点流向另一个节点 |
| **Conditional** | **基于条件函数的输出**路由 |
| **Dynamic** | 基于**状态或其他因素**动态变化 |

> [!note] `add_conditional_edges(源节点, 条件函数, 映射表)`
> 条件函数**返回字符串键**（如 `"use_tool"` / `"respond"`），映射表把它**翻译成目标节点名**。
> 也可以直接返回 `END` 来终止。这是 LangGraph 实现**循环与提前退出**的核心。

### 8.2 Basic Structure of a LangGraph Agent（p212）

**典型模式（4 步）**：

1. Define the state structure（定义状态结构）
2. Create nodes for different components（为不同组件创建节点）
3. Connect nodes with edges to form a graph（用边连接节点构成图）
4. Execute the graph with initial inputs（用初始输入执行图）

```python
# 1. Define state
class ConversationState(TypedDict):
    messages: list
    current_question: str

# 2. Create nodes
def agent_node(state: ConversationState):
    # Agent logic here
    return {"messages": updated_messages}

# 3. Build graph
graph = StateGraph(ConversationState)
graph.add_node("agent", agent_node)
graph.add_edge("agent", "output")
graph.set_entry_point("agent")

# 4. Compile and run
app = graph.compile()
result = app.invoke({"messages": [], "current_question": "Tell me about LangGraph"})
```

> [!note] `set_entry_point("agent")` vs `add_edge(START, "agent")`
> 两种写法等价：第 6 章示例用 `add_edge(START, "process")`，本章用 `set_entry_point("agent")`。**`START` / `END` 是哨兵节点常量**。

### 8.3 Creating Autonomous Agents Using LangGraph（p213）

> [!note] 定义
> 自治 agent 是 LLM 的高级应用形式：AI 系统能通过**推理、规划与行动独立追求目标**。LangGraph 因其**有状态、基于图**的方式，是构建这类 agent 的优秀框架。

**自治 Agent 的 5 个构成要素**：

| # | 要素 | 说明 |
|---|---|---|
| 1 | **Goal-Directed Behavior** | 朝**特定目标**工作 |
| 2 | **Reasoning Capabilities** | 能**规划并调整**其方法 |
| 3 | **Tool Usage** | 能与**外部系统**交互 |
| 4 | **Memory** | **跨步骤维持上下文** |
| 5 | **Action Loop** | 遵循**思考—行动**的循环 |

**最常见的实现模式是 ReAct（Reasoning + Acting）**，包含：

- **Thinking about what to do**（Reasoning）—— 思考该做什么
- **Performing actions**（Acting）—— 执行动作
- **Observing results** —— 观察结果
- **Updating the approach** —— 更新方法

#### 8.3.1 Defining Agent State for Autonomous Agents（p214）

> [!note] State 的定位
> Agent state 是自治 agent 的**记忆与上下文容器**，是 agent 在执行期间**所知与所经历的一切的结构化表示**。**清晰地定义状态结构是构建自治 agent 的关键第一步**。

**Why State Matters?**（p214）

传统对话式 AI 中，**每次交互常被独立处理**；而自治 agent **需要持久化记忆**才能有效运作。状态结构让 agent 能够：

- **Remember previous interactions and their outcomes** —— 记住先前的交互及其结果
- **Track progress toward goals** —— 跟踪目标进展
- **Maintain awareness of available tools and their prior usage** —— 保持对可用工具及其先前使用情况的感知
- **Store intermediate results from multi-step reasoning** —— 存储多步推理的中间结果
- **Build and update mental models of the task environment** —— 建立并更新对任务环境的心智模型

**Components of a Well-Designed Agent State（5 项，p214）**：

| # | 元素 | 说明 |
|---|---|---|
| 1 | **Message History** | 用户与 agent 之间的**对话记录**，为决策提供上下文 |
| 2 | **Goal Tracking** | agent 正在努力完成的**当前目标或任务** |
| 3 | **Tool Usage Records** | **哪些工具被用过、何时用、结果如何**的记录 |
| 4 | **Intermediate Steps** | agent 已采取的一系列**推理步骤与动作** |
| 5 | **Memory Store** | 灵活容器，存放 agent 可能需要记住的**额外信息** |

**LangGraph 的四个构件（p215）**：

| 构件 | 说明 |
|---|---|
| **Agent State** | 系统的**记忆**，跟踪流经 agent 的所有相关数据（输入、中间结果、最终输出） |
| **Agent Components** | 处理具体任务的构建块，通常包括**语言模型、prompt 与其他处理/转换信息的工具** |
| **Agent Nodes** | 每个节点代表工作流中的一个**独立阶段**：某组件**处理当前状态并生成新状态**，构成图的**顶点** |
| **Routing Logic** | 决定**下一个要激活的节点**，或决定**何时结束执行** —— 实质上建立了连接节点的**边** |
| **Graph Construction** | 通过定义**节点、连接、入口点与条件路径**来组装整个结构，形成 agent 的**决策框架** |
| **Execution** | 提供**初始状态值**启动流程，agent 按既定逻辑**遍历图**直至**终止条件** |

**完整示例（p215–p216）**：

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, END

# 1. Define Agent State
class AgentState(dict):
    text: str

# 2. Define Agent Components
llm = ChatOpenAI(model="gpt-3.5-turbo")
prompt = ChatPromptTemplate.from_template("Answer this question: {text}")
chain = prompt | llm

# 3. Create Agent Nodes
def process(state):
    response = chain.invoke({"text": state["text"]})
    state["response"] = response.content
    return state

# 4. Define Routing Logic
def should_continue(state):
    if "response" in state:
        return END
    return "process"

# 5. Build the Graph
graph = StateGraph(AgentState)
graph.add_node("process", process)
graph.set_entry_point("process")
graph.add_conditional_edges("process", should_continue)
agent = graph.compile()

# 6. Run the Agent
result = agent.invoke({"text": "What is the capital of France?"})
print(result["response"])
```

> [!warning] 两处需注意
> 1. `class AgentState(dict): text: str` —— 这是**继承 dict 并加类型注解**的写法，**不是 TypedDict**。与 8.1.2 及 8.2 节的 `TypedDict` 写法**不一致**。LangGraph 官方推荐 **TypedDict**（或 Pydantic BaseModel）。
> 2. `should_continue` 返回 `END` 或 `"process"`（**回自己**）—— 因为 `process` **总会**写入 `response`，所以第一次执行后必然返回 `END`，循环只会走一轮。这是一个**演示"条件边可回环"**的最小骨架，实际自治 agent 会在此处判断"是否需要再调一次工具"。
> 3. `add_conditional_edges("process", should_continue)` **未传映射表** —— 此时条件函数**必须直接返回节点名或 `END`**。

### 8.4 Agent Architectures（p216）

> [!note] 定义
> Agent 架构定义了**结构组织与决策模式**，决定 agent 如何处理信息、做决策、与环境交互。**正确的架构选择会显著影响 agent 的能力、效率以及对特定任务的适配性**。

#### 8.4.1 ReAct Architecture（p216）

**Reasoning and Acting**，是 LangGraph 中**最基础的 agent 架构之一**。它以结构化方式**交替进行推理与行动**：

| 环节 | 说明 |
|---|---|
| **Observation** | agent 从环境中接收信息 |
| **Thought** | agent 就观察与自身当前状态进行推理 |
| **Action** | agent 选择要采取的合适动作 |
| **Result** | agent 观察其动作的结果 |

> [!note] 循环关系
> Observation → Thought → Action → Result →（回到 Observation）。这就是第 3 章 3.4.2 那张"Agent Execution and Decision-Making"图的四环节版本。

#### 8.4.2 Reflexion Architecture（p216）

在 ReAct 之上**增加了关键的自我反思组件**：

- **Execute a ReAct-style reasoning and action loop** —— 执行 ReAct 式推理与行动循环
- **Reflect on the outcome and strategy used** —— **反思结果与所用策略**
- **Refine approach based on reflection** —— **基于反思改进方法**

> [!note] 价值
> 该架构使 agent **能从经验中学习并随时间改进**。

#### 8.4.3 Plan-and-Execute Architecture（p217）

**把规划与执行分离**：

| 角色 | 说明 |
|---|---|
| **Planner** | 生成**详细的、多步骤的计划** |
| **Executor** | 执行计划中的**各个步骤** |
| **Monitor** | 跟踪进展，**判断何时需要重新规划** |

> [!note] 与 ReAct 的差别
> ReAct 是**走一步看一步**（局部贪心）；Plan-and-Execute **先出全局计划再执行**，并可由 Monitor 触发**重新规划**。适合步骤多、依赖强的任务。
> 呼应第 2 章 2.3.5 的 "Multi-step Reasoning"（LLM 先输出 Step 1–5 再执行）。

#### 8.4.4 Multi-agent Architectures（p217）

LangGraph 允许构建**多个协作 agent** 组成的复杂系统：

| 形态 | 说明 |
|---|---|
| **Heterogeneous Teams** | 具有**不同专长能力**的不同 agent |
| **Collaborative Problem-Solving** | **相互协调**以共同解决任务的 agent |
| **Market-Based Systems** | **竞争或竞标**任务的 agent |

### 8.5 Case Study（p217）

#### 8.5.1 Reflection-Based Agents for Content Generation（p217）

> [!note] 案例目标
> 用 agentic 工作流**迭代式地精炼内容生成**。采用**模块化状态机框架**：**每个状态（节点）对应内容开发流水线中的一个独立任务**。基于给定主题生成高质量文字内容，并用**反思机制**在定稿前不断改进草稿。

**三个核心功能节点（p218）**：

| 节点 | 说明 |
|---|---|
| **generate（内容生成）** | 最初**仅基于输入主题**产出初稿；后续迭代中**利用 reflect 节点的反馈**改进草稿 |
| **reflect（反思）** | 通过 prompt 让 LLM **批判性评估上一稿的质量**，维度包括 **clarity（清晰）、relevance（相关）、engagement（吸引力）、completeness（完整）** |
| **finalize（定稿）** | 输出最终润色稿 |

**控制逻辑**：
- 由条件函数 **`should_continue`** 决定**继续精炼还是进入定稿**，判据是**预设的最大迭代次数（maximum number of iterations）**
- 用 LangGraph 的 **`StateGraph`** 实现该 agent 循环，转移通过**显式边与条件逻辑**管理
- 状态是名为 **`AgentState` 的 TypedDict**，维护：**交换的消息、当前草稿、迭代次数、反思内容**
- 这让 agent **跨迭代保留记忆**，模拟一种**有意图的、迭代式的写作过程**

> [!note] 最终产出与价值
> 最终输出是**基于模型自身生成的内部批评、经迭代改进的润色稿**。
> 该反思式 agent 展示了 agentic 模式如何为生成式流水线引入**自我纠错行为**。特别适合**需要精炼与质量把控**的场景：**教育内容创作、专业写作、营销文案**。
> 把生成与反思都封装在基于图的工作流中，带来 **modularity（模块化）、interpretability（可解释）、scalability（可伸缩）** —— 这是真实落地的关键特质。

> [!info] 架构对照
> 这正是第 2 章 "Custom Chains: ArticleGeneratorChain"（生成 → 事实核查 → 修订）的**图版本升级**：链版本**只能单向走一遍**，图版本靠 `should_continue` **可循环迭代 N 次**。

#### 8.5.2 Agentic Text-to-SQL Generator Using LangGraph（p218）

> [!note] 案例目标
> 一个智能 agent，用 LangGraph 工作流把**自然语言查询翻译成可执行的 SQL 命令**。展示 **prompt engineering、数据库访问与 agentic 推理**三者的强大协同。用例围绕一个**托管在 SQLite 中的假想员工数据库**。

**流程分解（p218–p219）**：

1. **定义工具**（LangChain 术语）：用于**校验与执行 SQL 查询**的工具
2. **Interpret user input** —— 解析用户意图
3. **Generate candidate SQL** —— 用 LLM 生成候选 SQL
4. **Validate** —— 校验 SQL
5. **Execute against a live database** —— 对**真实数据库**执行
6. **Optionally retry in case of failure** —— **失败时可选重试**

**技术要点**：

| 要点 | 说明 |
|---|---|
| **每个阶段建模为一个节点** | 转移由**中间结果**决定，如生成的 SQL **在语法与语义上是否有效** |
| **持久化 state 字典** | 存储**用户输入、生成的 SQL、结果、错误消息**。跨步骤的持久状态使**健壮的错误处理与重试机制**成为可能 —— 这是真实应用的关键特性 |
| **`StateGraph` 形式化转移** | 在 generation、validation、execution、output 各阶段之间 |
| **SQL 生成 prompt** | 经过**精心模板化**，以最大化基于用户意图产出准确 SQL 的概率，用 LangChain 的 **`ChatPromptTemplate` 与 `StrOutputParser`** |

> [!note] 价值与呼应
> 该案例是**在数据库之上构建自然语言接口**的实用蓝图 —— 这是企业与分析平台中日益受到关注的领域。
> **通过把关注点隔离到节点中并维护共享状态**，LangGraph 在**保留跨任务边界上下文**的同时实现了**可扩展性与可维护性**。
> 呼应 3.1.4 的 `SQLParser`（只放行 `SELECT`）与 3.4.1 的 `create_sql_agent` —— 本例用图重写后，**校验失败可回环重试**，比单次 agent 更稳。

### 8.6 Key Takeaways（p219）

- **LangGraph 支持基于图的、有状态的 agent 工作流**
- **反思（reflection）与记忆集成**提升 agent 推理能力
- LangGraph 让 agent **更模块化、更透明、更易维护**

> [!tip] 承上启下
> 下一章聚焦**把 LangChain 与外部工具和框架集成**：连接**实时 API**、利用 **TensorFlow 与 PyTorch** 等机器学习库的能力、构建**混合 AI 系统**。

## 第 9 章 LangChain Framework Integration（p220）

> [!abstract] 本章主线
> LangChain 自身强大，但**真正的潜力在于与其他 AI 工具和框架集成**：① 连接**外部 API**；② 与 **TensorFlow / PyTorch / HuggingFace** 等 ML 库结合；③ 构建**混合 AI 架构**。

### 9.1 Working with External APIs（p220）

> [!note] 价值
> 外部 API 让 LangChain 的 **agent 与 chain 能与本地环境之外的世界交互**。API 可以**获取实时数据、执行专门计算，或接入第三方服务**（数据库、客服系统、天气信息）。

#### 9.1.1 API Integration Best Practices（p220）

| 实践 | 说明 |
|---|---|
| **Authentication Handling** | 用**环境变量或 secrets manager** 安全地存储与管理 API key |
| **Error Handling and Retries** | 始终为潜在失败做好准备，配备**恰当的错误处理与重试逻辑** |
| **Rate Limiting Awareness** | **尊重 API 设定的速率限制**，避免服务中断 |
| **Input and Output Validation** | 发送 API 请求**前校验输入**；**校验响应**以防止下游错误 |
| **Asynchronous Execution** | 使用 **async 调用**以获得更好性能，尤其是面对**慢速或限流**的 API 时 |

> [!tip] 原文 Tip
> **LangChain 原生支持基于 API 的工具的同步与异步执行（synchronous and asynchronous executions）** —— 对应 `BaseTool` 的 `_run` 与 `_arun` 两个方法。

#### 9.1.2 Using LangChain with Popular APIs（p221）

##### Step 1: Create a Custom Tool（p221）

```python
from langchain.tools import BaseTool
import requests

class WeatherTool(BaseTool):
    name: str = "weather_tool"
    description: str = "Fetches weather information for a given city."
    # <-- make sure to define your API key properly
    def _run(self, city: str) -> str:
        api_key = openWeatherAPI_key
        url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"
        response = requests.get(url)
        data = response.json()
        if response.status_code == 200:
            return f"The weather in {city} is {data['weather'][0]['description']} with a temperature of {data['main']['temp']} °C."
        else:
            return f"Failed to fetch weather data: {data.get('message', 'Unknown error')}"
    async def _arun(self, city: str) -> str:
        raise NotImplementedError("Async not implemented yet.")

weather_tool = WeatherTool()
city = "London"
result = weather_tool._run(city)
print(result)
```

输出：`The weather in London is overcast clouds with a temperature of 7.75 °C.`

> [!note] 要点
> - URL 里带 **`&units=metric`**，所以温度是**摄氏度**
> - 成功时取 `data['weather'][0]['description']` 与 `data['main']['temp']`
> - 失败时用 `data.get('message', 'Unknown error')` 兜底
>
> ⚠️ 与第 2 章 2.3.4 的 `WeatherTool` 相比，本版**没有 try/except**，也没有 `raise_for_status()`，健壮性更弱；且仍用 **http://** 明文。

##### Step 2: Use the Tool in an Agent（p222）

```python
from langchain.agents import initialize_agent, AgentType
from langchain.llms import OpenAI

weather_tool = WeatherTool()
agent = initialize_agent(
    tools=[weather_tool],
    llm=llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION)
response = agent.run("What's the weather like in Dublin today?")
print(response)
```

输出：

```
I am unable to answer the original question as I am unable to fetch the weather for Dublin.
```

> [!info] 建议复习原书图表：第 223 页 - 图 9-1 LangChain agent fetching weather data
> 该图展示 agent 调用天气工具的数据流；核心结论是**即使工具调用失败，agent 也会把失败当成"观察结果"继续推理并给出兜底答复** —— 这正是 ReAct 循环的优势（不会直接崩），但也带来"**静默失败**"的排查困难。
> 原文对该失败的解释："**either the tool isn't properly connected to an API or an issue occurred in fetching the data**"（工具没接好 API，或取数时出了问题）。

> [!warning] 值得注意的反差
> 同一个 `WeatherTool`，直接 `weather_tool._run("London")` **成功**，但经 agent 调用 `"Dublin"` **失败**。可能原因：API key 无效/额度耗尽、城市名解析问题，或 agent 传参不符合工具签名。**这类"工具单独能跑、接进 agent 就失败"的问题，是 LangChain 项目最常见的排查场景** —— 应先用 `verbose=True` 看 agent 实际传给工具的参数。

### 9.2 Combining LangChain with Other Frameworks（p223）

除 API 之外，LangChain 还能与 **TensorFlow、PyTorch、Hugging Face Transformers** 等机器学习库深度集成。

#### 9.2.1 TensorFlow, PyTorch, and More（p223）

> [!note] 核心思路
> LangChain 可以**利用深度学习模型的预测能力**。做法：**把自定义 PyTorch 模型包装成 LangChain 工具**。

##### Example: Sentiment Analysis with a PyTorch Model（p224）

```python
import torch
from transformers import BertTokenizer, BertForSequenceClassification
from langchain.tools import BaseTool
from typing import Optional
from pydantic import Field, model_validator

class SentimentAnalysisTool(BaseTool):
    name: str = "sentiment_analysis"
    description: str = "Classifies the sentiment of a given text."
    model_name: Optional[str] = Field(default="nlptown/bert-base-multilingual-uncased-sentiment")
    # These are not Pydantic fields, they will be set after initialization
    tokenizer: BertTokenizer = None
    model: BertForSequenceClassification = None

    @model_validator(mode="after")
    def load_model(self) -> "SentimentAnalysisTool":
        self.tokenizer = BertTokenizer.from_pretrained(self.model_name)
        self.model = BertForSequenceClassification.from_pretrained(self.model_name)
        return self

    def _run(self, text: str) -> str:
        inputs = self.tokenizer(text, return_tensors="pt", truncation=True, padding=True)
        outputs = self.model(**inputs)
        probs = torch.nn.functional.softmax(outputs.logits, dim=1)
        sentiment_class = torch.argmax(probs, dim=1).item()
        if sentiment_class <= 1:
            return "Negative"
        elif sentiment_class == 2:
            return "Neutral"
        else:
            return "Positive"

    async def _arun(self, text: str) -> str:
        raise NotImplementedError("Async not implemented yet.")

# Instantiate the tool
tool = SentimentAnalysisTool()

# Run sentiment analysis
text = "I love this product, it's amazing!"
result = tool._run(text)
print(result)
```

输出：`Positive`

> [!note] 技术要点
> | 要素 | 说明 |
> |---|---|
> | 模型 | **`nlptown/bert-base-multilingual-uncased-sentiment`** —— 多语言 BERT，**5 分类**（1–5 星） |
> | 加载时机 | 用 **`@model_validator(mode="after")`** 在**初始化之后**加载 tokenizer 与模型 |
> | 5 类 → 3 类映射 | `class <= 1` → **Negative**；`class == 2` → **Neutral**；`else`（3、4）→ **Positive** |
> | 概率计算 | `softmax(outputs.logits, dim=1)` 后 `argmax` |
> | 注释说明 | 原文注明 `tokenizer` / `model` **不是 Pydantic 字段**，将在初始化后设置 |
>
> **Pro Tip（原文）**：TensorFlow 模型可以**同样地**把预测函数包装进自定义工具来使用。
> 包装完成后，这个自定义工具**可以像任何原生 LangChain 工具一样嵌入 agent、chain 或 workflow**。

#### 9.2.2 Hybrid AI Architectures（p225）

**4 步流程**：

1. **LangChain agent 解析用户查询**
2. **若任务涉及文本分类 → 路由到自定义 PyTorch 模型**
3. **否则 → 用 LLM 做推理**
4. **聚合结果并回复**

> [!info] 建议复习原书图表：第 226 页 - 图 9-2 Hybrid AI Flow
> 该图展示"LLM 推理分支"与"ML 模型预测分支"的路由；核心结论是**混合架构的价值在于按任务性质分流：确定性、高频、低成本的任务走专用模型，开放性、需要推理的任务走 LLM**，从而同时优化成本、延迟与质量。

##### Router Example Code（p226）

```python
# Imports
from langchain.llms import HuggingFaceHub, AzureOpenAI
from langchain.agents import AgentExecutor, create_openai_functions_agent
from langchain.tools import Tool
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.schema import SystemMessage
from langchain.tools import BaseTool
from pydantic import BaseModel, Field
from typing import Optional, Type

# Reuse components from your uploaded file
# llm is already created: (AzureOpenAI or HuggingFaceHub)
# Reuse SentimentAnalysisTool

sentiment_tool = SentimentAnalysisTool()

# Create a lightweight LLM reasoning function
def llm_reasoning_function(query: str) -> str:
    """Handles general reasoning queries via LLM."""
    return llm.invoke(query)

# Router function
def router(query: str) -> str:
    """
    Decide whether to use SentimentAnalysisTool or LLM based on task.
    If query mentions 'sentiment' or 'classify', route to SentimentAnalysisTool.
    Else, route to LLM.
    """
    keywords = ["sentiment", "classify", "classification"]
    if any(keyword in query.lower() for keyword in keywords):
        return "sentiment_analysis"
    else:
        return "llm_reasoning"

# Set up tools
tools = [
    Tool.from_function(
        name="sentiment_analysis",
        description="Classifies text sentiment using a custom PyTorch model.",
        func=sentiment_tool._run,
    ),
    Tool.from_function(
        name="llm_reasoning",
        description="Handles general reasoning queries with an LLM.",
        func=llm_reasoning_function,
    )
]

# Custom agent prompt
prompt = ChatPromptTemplate.from_messages([
    SystemMessage(content="You are a hybrid agent that routes tasks either to a sentiment classifier or an LLM."),
    MessagesPlaceholder(variable_name="chat_history"),
    MessagesPlaceholder(variable_name="agent_scratchpad"),
])

# Create an agent
agent = create_openai_functions_agent(llm=llm, tools=tools, prompt=prompt)
# Create an executor
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# Hybrid Execution function
def hybrid_agent_executor(user_query: str):
    selected_tool_name = router(user_query)
    for tool in tools:
        if tool.name == selected_tool_name:
            response = tool.invoke(user_query)
            break
    return response

# Example Usage
query1 = "Can you classify the sentiment of this text: 'I hate rainy days.'?"
query2 = "What's the capital of France?"
query3 = "What's the weather of France today?"
print("Query 1 Result:", hybrid_agent_executor(query1))
print("Query 2 Result:", hybrid_agent_executor(query2))
```

输出：

```
Query 1 Result: Negative
Query 2 Result: The capital of France is Paris.
```

> [!note] 两个关键 API
> | API | 说明 |
> |---|---|
> | `Tool.from_function(name=, description=, func=)` | 从函数创建工具的**静态工厂方法**（第 2 章用的是 `StructuredTool.from_function`，支持多参数；此处是单字符串参数的 `Tool.from_function`） |
> | `create_openai_functions_agent(llm=, tools=, prompt=)` + `AgentExecutor(agent=, tools=, verbose=)` | **OpenAI functions agent** 的现代写法：先建 agent，再用 `AgentExecutor` 包装执行 |
>
> prompt 中用 **`MessagesPlaceholder(variable_name="chat_history")`** 与 **`"agent_scratchpad"`** —— 后者是 **agent 存放中间推理过程（Thought/Action/Observation）的必需占位符**，漏了会报错。

> [!warning] 原文不一致：query3 没有输出
> 代码里定义了 `query3 = "What's the weather of France today?"`，但**只打印了 Query 1 和 Query 2**，Query 3 **没有输出**。
> 推测原因：`router()` 的关键词是 `["sentiment", "classify", "classification"]`，"weather" **一个都不命中**，所以会走 `llm_reasoning`；而 LLM 没有天气工具，**大概率会编造一个天气答案**。这恰好暴露了关键词路由的脆弱性 —— 见 2.2.3 的点评。

### 9.3 Key Takeaways（p229）

- LangChain 擅长**安全且有效地集成外部 API**
- 可以通过**自定义工具**利用 **TensorFlow、PyTorch 及其他 ML 框架**
- **混合架构**赋予 agent 灵活组合**推理能力与预测智能**的能力
- LangChain 的**模块化**使 LLM、API 与 ML 模型之间的编排**无缝**

> [!tip] 承上启下
> 下一章汇总**生产级考量：部署、测试、优化**。

## 第 10 章 Deploying LangChain Applications（p230）

> [!abstract] 本章主线
> 从 **PoC 走向生产**是开发生命周期中的关键一步。用例的成败取决于**执行良好的部署策略**，确保应用**健壮、可伸缩、可靠**。覆盖五大方面：**架构决策、伸缩策略、性能优化、测试方法、监控实践**。

### 10.1 Preparing for Production（p230）

> [!note] 上线前必须做好的准备（6 项）

| # | 准备项 | 说明 |
|---|---|---|
| 1 | **Environment Isolation** | 为**开发、预发（staging）、生产**维护**相互隔离的环境**。这把因代码变更或错误配置**扰乱线上服务**的风险降到最低 |
| 2 | **Secrets Manager** | 用 **AWS Secrets Manager 或 Azure Key Vault** 等工具**安全处理敏感数据**（API key、访问令牌） |
| 3 | **Configurable Modular Code** | 把设置**分离到环境专属文件**中。这样在管理 **API 端点、密钥及其他部署专属参数**时更灵活 |
| 4 | **Comprehensive End-to-End Tests** | **部署前**通过全面的端到端测试确保应用行为符合预期 |
| 5 | **Input Data Validation** | 始终**清洗并校验用户输入**，防止意外行为、**安全风险**或应用崩溃 |
| 6 | **Logging and Monitoring** | 提供对**性能、异常检测与错误跟踪**的可见性。**可追溯性与日志工具**支撑有效监控 |

> [!info] 建议复习原书图表：第 231 页 - 图 10-1 Typical environment isolation setup
> 该图展示 dev / staging / prod 三环境隔离与晋升关系；核心结论是**环境隔离的本质是"配置与密钥的外部化"** —— 若代码里硬编码端点与密钥，就根本无法实现隔离。

### 10.2 Architecture（p231）

> [!note] 三种部署架构对比（必背）
> | 架构 | 说明 | 适用 / 局限 |
> |---|---|---|
> | **Monolithic Deployment** | 把完整应用**打包并作为单一统一服务**部署 | **直截了当**，适合**小规模应用或初始原型**。但随着应用扩张，**管理与伸缩单体架构会越来越复杂** |
> | **Microservices Deployment** | 把 LangChain 系统**拆成更小的自治服务**，如**为 chain、tool、agent 各自设立独立服务** | 增强**可伸缩性与适应性**。用 **Kubernetes** 等工具实现**部署编排、服务发现**并维持**高可用** |
> | **Serverless Deployment** | 面向**事件驱动或流量波动**的应用，用 **AWS Lambda 或 Azure Functions** 提供**自动伸缩与资源优化** | 适合**负载零星（sporadic workloads）**的应用；但开发者需留意**冷启动（cold starts）带来的延迟** |

> [!info] 建议复习原书图表：第 232 页 - 图 10-2 Microservices-based architecture for LangChain
> 该图把 chain / tool / agent 拆成独立微服务；核心结论是**按"组件类型"而非"业务功能"拆分，能让 LLM 慢调用与工具快调用各自独立伸缩** —— 这是 LangChain 应用拆分的特殊之处（不同组件的资源画像差异巨大）。

### 10.3 Scaling Applications（p232）

| 策略 | 说明 |
|---|---|
| **Horizontal Scaling（水平伸缩）** | 部署**更多服务实例**，并用**负载均衡器**把流量**均匀分发**。在云平台上实施**自动伸缩策略**，依据 **CPU 或内存利用率**等指标自动调整资源分配 |
| **Vertical Scaling（垂直伸缩）** | **提升现有实例的算力（CPU、RAM）**。对**可预测的负载**有效，但相比水平伸缩，**可伸缩性有限** |
| **Load Balancing（负载均衡）** | 配合水平伸缩分发流量 |

> [!info] 建议复习原书图表：第 233 页 - 图 10-3 Horizontal scaling in LangChain applications
> 该图展示多实例 + 负载均衡的横向扩展；核心结论是**LangChain 应用几乎总是 I/O 密集型（等 LLM API），因此水平伸缩的收益远大于垂直伸缩** —— 加实例比加 CPU 更有效。

### 10.4 Optimizing for Production（p233）

| 优化方向 | 说明 |
|---|---|
| **Caching Results** | 用 **Redis** 等工具缓存**高频响应**，减少后端处理与外部 API 调用。**务必实现缓存过期（cache expiration）**，避免提供过期数据 |
| **Optimizing API Calls** | **批量化 API 请求、使用分页、限制 token**，在与外部服务交互时显著改善性能 |
| **Model Optimization** | **选择合适的模型规模**；对**非关键任务使用更小更快的模型**；**精心设计 prompt 以减少 token 消耗**；利用 **few-shot learning** 提升模型表现效率 |

> [!info] 建议复习原书图表：第 234 页 - 图 10-4 Internal flow of an optimized request pipeline
> 该图展示优化后的请求流水线（缓存命中即短路返回）；核心结论是**缓存应放在流水线最前端，命中即短路整条 RAG 链路**，这是降低延迟与成本收益最大的单点优化。

### 10.5 Testing and Evaluating Applications（p234）

> [!note] 原文强调
> **彻底的测试对确保稳定性与质量至关重要**（在把应用部署到生产之前）。

> [!info] 建议复习原书图表：第 235 页 - 图 10-5 Layered approach to testing applications
> 该图给出分层测试策略；核心结论是**LLM 应用的测试必须分层：组件单测（parser/工具）→ 集成测试（链）→ 端到端测试（含 LLM-as-judge 评估）**，因为 LLM 输出不确定，无法用传统断言全覆盖。
> 呼应第 2 章 2.1.5 的 Unit / Integration / End-to-End / Regression 四类测试。

> [!warning] 原文此处内容极少
> 第 10 章 "Testing and Evaluating Applications" 小节**只有一句话加一张图**（p234–p235），没有展开具体方法。测试方法需回看 **2.1.5 Debugging and Testing Chains** 与 **7.1 的 `load_evaluator`**。

### 10.6 Monitoring and Logging（p235）

| 方面 | 说明 |
|---|---|
| **Real-Time Monitoring** | 用 **Prometheus 和 Grafana** 监控关键指标 —— **延迟、错误率、CPU/内存使用率** |
| **Structured Logging** | 用 **ELK stack 或 AWS CloudWatch** 实施结构化日志，实现**集中式日志分析**。日志中应包含**上下文元数据**（如 **request ID**）以便调试 |
| **Error Handling and Alerts** | 用 **Sentry 或 PagerDuty** 等平台对**关键故障设置自动告警**。服务中断时提供**用户友好的兜底选项与错误消息** |

> [!note] 与 LangChain 的结合点
> - **Prometheus/Grafana 看的是基础设施指标**（延迟、错误率、资源）
> - **LangSmith 看的是 LLM 应用内部指标**（trace、token 消耗、每步输入输出、失败点）
> - 两者**必须配合**：前者告诉你"出问题了"，后者告诉你"哪一步、为什么"

### 10.7 Key Takeaways（p236）

- 把 LangChain 应用**从 PoC 推向生产**需要**健壮且可伸缩的部署策略**
- **架构选择、伸缩与性能优化**是真实世界成功的关键
- **严格的测试与持续监控**维持可靠性与长期性能

> [!tip] 承上启下
> 最后一章聚焦**最佳实践、伦理，以及为 LangChain 与 AI agent 不断演进的格局做准备**。

## 第 11 章 Best Practices and Practical Aspects（p237）

> [!abstract] 本章主线（收官章）
> 用 LangChain 构建**合乎伦理且可伸缩**的 AI 系统：① **伦理与合规**（公平、透明、问责 + GDPR/HIPAA/AI Act）；② **优化与伸缩**（性能调优 + 生产就绪）；③ **规避常见坑**；④ **LangChain 与 AI Agent 的未来**；⑤ **如何为下一代 AI 开发做准备**。

### 11.1 Building Ethical and Compliant AI Systems（p237）

#### 11.1.1 Ethical Considerations in AI Development（p237）

> [!note] 前提判断
> 随着 AI 成为应用的组成部分，构建**合乎伦理的系统不再是可选项**。在基于 LangChain 的方案中，**设计 prompt、agent 与决策工作流时，伦理考量至关重要**。

**Key Principles（3 条）**：

| 原则 | 说明 |
|---|---|
| **Fairness（公平）** | 确保模型**不会无意中延续偏见**。在**多样化数据集**上训练，并**仔细校验不同用户群体**上的输出公平性 |
| **Transparency（透明）** | 让 agent 背后的**决策逻辑可理解、可解释**。实现**可解释性功能**，向用户展示某个推荐或决策是如何做出的 |
| **Accountability（问责）** | **留存 agent 行为的日志**，并尽可能提供 **human-in-the-loop（人在回路）**机制。建立**治理结构**，使**关键 agent 动作需要监督或批准** |

> [!note] 原文反面示例（p238）
> 想象一个**法律文档摘要 agent**：它必须**避免引入有偏见的解读，或删掉可能误导用户的关键免责声明**。**保持语气与内容的中立**对维护可信度至关重要。

**Best Practices（3 条）**：

- 为数据集**标注伦理标签**（如 sensitive content、bias flags）
- 使用**反事实数据增强（counterfactual data augmentation）**等技术来平衡训练数据
- **定期用公平性评估指标审计**你的 agent

#### 11.1.2 Navigating Regulatory Compliance（p238）

> [!note] 适用范围
> 构建符合**全球标准（GDPR、HIPAA、AI Act）**的应用，对可持续部署至关重要。

**Steps to Ensure Compliance（3 条）**：

| 步骤 | 说明 |
|---|---|
| **Data Privacy** | 在把数据**送入链之前**对敏感数据做**匿名化**。必要时使用**假名化（pseudonymization）或哈希** |
| **Consent Management** | 若使用个人数据，**保存用户同意记录**。允许用户**轻松撤销同意** |
| **Audit Trails** | **记录 agent 动作与中间输出**以供审计。**对 prompt 与链配置做版本控制** |

> [!note] 原文示例
> 用 LangChain 构建的**医疗 chatbot** 必须确保**患者信息在交由外部模型处理前已被脱敏（redacted）**。遵守 **HIPAA** 还要求**对所有通信加密**并维持**安全存储**。

**Checklist（3 条）**：

- **Data encryption at rest and transit** —— 静态与传输中数据加密
- **Clear privacy policy disclosures** —— 清晰的隐私政策披露
- **Mechanisms for data deletion upon request** —— 应请求删除数据的机制

### 11.2 Optimizing and Scaling LangChain Applications（p239）

#### 11.2.1 Performance Tuning Strategies（p239）

> [!note] 前提
> 对生产级 LangChain 应用，**响应性与可靠性至关重要**。

| 策略 | 说明 |
|---|---|
| **Prompt Optimization** | 使用**简洁的 prompt 与清晰的任务指令**。避免会触发**不必要 agent 步骤**的含糊措辞 |
| **Caching** | 实施**检索缓存与输出缓存**以避免重复计算。考虑为**高流量端点预缓存**结果 |
| **Early Termination** | 让 agent **能识别何时无需继续行动**。通过**嵌入置信度阈值（confidence thresholds）**节省算力 |

**Advanced Techniques（2 条）**：

| 技术 | 说明 |
|---|---|
| **Model distillation** | 蒸馏出**更小更快的 LLM 变体**来处理子任务 |
| **Chain pruning** | **剪除不必要的中间步骤** |

> [!note] 原文示例（知识库助手）
> 把**常见问题**存入缓存，**直接返回**而不必为每个请求触发完整检索流水线。
> **智能缓存失效（smart cache invalidation）**由**内容更新**驱动 —— 既保持回答新鲜度，又保留性能效率。
> 这正是第 2 章 `set_llm_cache(InMemoryCache())` 的生产版：**InMemory → Redis，无过期 → 按内容更新失效**。

#### 11.2.2 Scaling Solutions for Production Readiness（p239）

**Techniques for Scalability（4 条）**：

| 技术 | 说明 |
|---|---|
| **Distributed Agents** | 把 agent **部署到多个实例**上，用**负载均衡器**管理分发 |
| **Asynchronous Processing** | 对 **I/O 密集型任务**（API 调用、数据库查询）使用 **async 链** |
| **Horizontal Scaling** | 与 **Kubernetes** 等容器编排工具集成；使用**基于请求量的自动伸缩规则** |
| **Model Parallelism** | 必要时把**大模型切分到多张 GPU** |

> [!note] 原文示例
> 一个**电商推荐 agent** 可以水平伸缩以应对**黑色星期五的流量高峰**而不影响响应时间。对处理轻量任务的轻量 agent 使用 **serverless 计算**，可进一步优化成本。

> [!tip] 原文 Tip
> **持续监控延迟与吞吐量**。并实现 **circuit breakers（熔断）**以优雅地处理服务降级。

### 11.3 Avoiding Common Pitfalls（p240）

#### 11.3.1 Typical Mistakes in LangChain Projects（p240）

| 常见错误 | 说明 |
|---|---|
| **Over-Engineering** | 增加**不必要的 agent 复杂度**会**引入新的故障点**而没有实质性收益 |
| **Prompt Leakage** | 通过 prompt **无意中暴露敏感的内部逻辑或凭据** |
| **Evaluation Neglect** | **不经常衡量链的质量**，会导致性能**随时间静默衰退（silent performance decay）** |

> [!warning] 原文反面案例（旅行规划 agent）
> 一个旅行规划 agent **因为"推荐附近酒店"这种简单任务就派生出三个子 agent** 而变得令人困惑。**用户更喜欢单一、直接的交互**。
>
> 其他坑还包括：**未能区分 [[RAG]] 与基础 QA 任务**，导致链变得臃肿且混乱。

#### 11.3.2 Proactive Strategies for Risk Mitigation（p241）

| 策略 | 说明 |
|---|---|
| **Regular Evaluations** | 使用**评估数据集定期测试链性能**。借助 **LangSmith** 跟踪 **factual accuracy（事实准确性）、task success rates（任务成功率）**等指标 |
| **Monitoring** | 实施 **tracing** 以诊断复杂链中的失败。捕获**输入、中间步骤、输出与延迟** |
| **Fallback Plans** | 始终为 agent 失败**设计优雅降级路径**。若无法自动解决，用 **fallback intents 路由给人工坐席** |

> [!tip] 原文 Tip
> 使用**异常检测模型**来**主动标记异常的 agent 行为**，在它们升级成大问题之前发现。

### 11.4 The Future of LangChain and AI Agents（p241）

#### 11.4.1 Emerging Technologies Shaping LangChain（p241）

| 趋势 | 说明 |
|---|---|
| **Multi-agent Collaboration** | 成组的 agent **基于上下文动态协商或分担任务** |
| **Autonomous Agents** | 具备**自我反思**能力、能**设定子目标并从失败中学习**的 agent |
| **Integration with Decentralized Systems** | 用**去中心化存储**（如 **IPFS**）与**执行**（如**区块链智能合约**）获得更强的**韧性与透明度** |

> [!note] 原文示例（多智能体研究系统）
> **一个 agent 收集来源，另一个批判性地评估其可信度，第三个综合出均衡的摘要**。这些 agent 能**基于新出现的信息动态重估任务优先级**。
> 这正是 8.4.4 Multi-agent Architectures 的 "Heterogeneous Teams" 落地形态。

**New Frontiers（p242）**：

- **Emotionally aware agents** —— 能**依据用户情绪调整语气**的 agent
- **Self-improving workflows** —— 通过**强化学习与主动微调**实现自我改进的工作流

#### 11.4.2 LangChain Roadmap and Community Vision（p242）

**社区目标（4 条）**：

1. **Enhance agent memory architectures** —— 强化 agent 记忆架构，以支持**长期上下文理解**
2. **Provide native support for emerging LLMs beyond OpenAI and Anthropic** —— 为 OpenAI 与 Anthropic 之外的**新兴 LLM 提供原生支持**
3. **Expand LangSmith evaluation capabilities** —— 扩展 LangSmith 的评估能力，面向**真实的生产级流水线**
4. **Foster domain-specific templates** —— 培育**领域专属模板**以加速行业落地（如**医疗、金融、法律**）

**Community Involvement**：

- 定期的 **contributor meetups 与 hackathons**
- 开放的 **bounty 计划**以开发缺失的关键组件

> [!note] 原文引述（社区愿景）
> **"LangChain envisions a future where intelligent agents are accessible, transparent, and adaptable to a wide range of human needs."**
> （LangChain 展望的未来是：智能 agent **可得、透明，且能适应广泛的人类需求**。）

### 11.5 Preparing for the Next Generation of AI Development（p242）

#### 11.5.1 Embracing Continuous Learning（p242）

> [!note] 前提
> AI 快速演进，**保持更新至关重要**。

**LangChain 开发者的 3 个关键方向**：

| 方向 | 说明 |
|---|---|
| **RAG Techniques** | 深化对**检索、切分与混合检索策略**的理解 |
| **Evaluation Metrics** | **超越基础的 accuracy**，去理解**truthfulness（真实性）、consistency（一致性）、usability（可用性）**等指标 |
| **Tooling** | 熟练掌握新的集成，如用于**多智能体编排的 LangGraph** 与用于**部署的 LangServe** |

> 订阅 LangChain 每周更新、参与开源贡献、参加 LangChain 挑战赛，都能显著加速学习。

**Checklist（3 条）**：

- 关注 **LangChain GitHub 仓库**（`https://github.com/langchain-ai`）获取更新
- 加入 **LangChain Slack 或 Discord** 社区
- 参加聚焦 **agent 开发**的 AI/ML 会议

#### 11.5.2 Staying Competitive in a Rapidly Evolving Landscape（p243）

| 策略 | 说明 |
|---|---|
| **Diversify Skills** | 向邻近领域拓展：[[向量数据库]]（Qdrant、Weaviate）、**图数据库**（Neo4j）、**实时事件流**（Kafka） |
| **Build Community Presence** | 通过**博客、演讲或开源项目**分享 LangChain 学习成果。可见度提升可信度 |
| **Stay Agile** | 随时准备依据**不断演进的最佳实践**调整策略与架构 |
| **LangChain Documentation** | 参考官方文档（`https://python.langchain.com/docs/introduction/`）获取新更新与澄清 |

### 11.6 Key Takeaways（p244）

- **伦理 AI** 需要 **fairness、transparency、compliance**
- **可伸缩性**涉及**周到的设计、监控与测试**
- **prompt drift（提示漂移）、memory overload（记忆过载）、model hallucination（模型幻觉）**等坑可以避免
- **LangChain 生态正快速演进**，新工具与新能力不断涌现
- **保持更新并持续迭代**对长期成功至关重要

> [!warning] 原文小瑕疵
> 本章 Key Takeaways 提到了 **"prompt drift（提示漂移）"与 "memory overload（记忆过载）"** 两个坑，但 **11.3.1「Typical Mistakes」一节只列了 Over-Engineering、Prompt Leakage、Evaluation Neglect 三条**，**并未解释这两个概念**。属**摘要与正文不对齐**。
> 补充理解（结合全书）：
> - **prompt drift** —— prompt 随多次迭代/多人修改逐渐偏离原始意图，表现就是 11.3.1 的 "Evaluation Neglect" 造成的**静默性能衰退**；解法是 2.2.5 的 **prompt 库 + 版本控制 + 回归测试**。
> - **memory overload** —— 记忆无节制增长撑爆上下文窗口；对应 3.2.4 的 **token 限制、摘要、相关性过滤**四条 Key Considerations。

---

## 附录：全书速查表

### A. LangChain 核心抽象一览

| 抽象 | 作用 | 关键类 / 函数 | 首次出现 |
|---|---|---|---|
| **Model / LLM** | 字符串进字符串出 | `OpenAI`、`AzureOpenAI` | p14, p24 |
| **Chat Model** | 消息列表进消息出，支持 system/user/assistant 角色 | `ChatOpenAI`、`ChatAnthropic`、`ChatMistralAI`... | p102–p104 |
| **Prompt Template** | 参数化、可复用提示 | `PromptTemplate`、`ChatPromptTemplate`、`FewShotPromptTemplate` | p38, p49 |
| **Chain** | 把组件串成有序流水线 | `LLMChain`、`SequentialChain`、`RouterChain`/`MultiPromptChain`、`TransformChain`、`MapReduceDocumentsChain`、`ConversationChain`、`RetrievalQA` | p22–p40 |
| **Output Parser** | 把 LLM 输出结构化 | `StrOutputParser`、`PydanticOutputParser`、`StructuredOutputParser`、`OutputFixingParser`、`RetryWithErrorParser` | p62–p71 |
| **Memory** | 跨交互保留上下文 | `ConversationBufferMemory`、`ConversationSummaryMemory`、`ConversationTokenBufferMemory`、`ConversationSummaryBufferMemory` | p73–p80 |
| [[嵌入|Embedding]] | 文本 → 向量 | `OpenAIEmbeddings`、`HuggingFaceEmbeddings`、`AzureOpenAIEmbeddings`；`embed_query` / `embed_documents` | p81–p83 |
| **Vector Store** | 存向量 + 相似度检索 | `FAISS`、`Pinecone`、`Weaviate`、`Chroma`、`pgVector`、`Qdrant`、`Milvus` | p84–p89 |
| **Retriever** | 统一检索接口 | `vectorstore.as_retriever()`、`BaseRetriever` | p110, p156 |
| **Tool** | 给 LLM 的外部能力 | `@tool`、`BaseTool`、`Tool(...)`、`StructuredTool.from_function` | p43–p52 |
| **Agent** | 运行时自主决策与工具调用 | `initialize_agent`、`AgentType`、`create_react_agent`、`create_openai_functions_agent`、`create_sql_agent`、`AgentExecutor` | p90–p101 |
| **Callback** | 可观测钩子 | `BaseCallbackHandler`、`RunnableConfig(callbacks=[...])`、`.with_config()` | p102–p103 |
| **LCEL** | 统一组合语法 | `|`、`RunnablePassthrough`、`RunnableParallel`/`RunnableMap`、`RunnableLambda`、`.with_fallbacks()` | p107–p113 |
| **Graph** | 有状态、可循环、可条件路由的编排 | `StateGraph`、`add_node`、`add_edge`、`add_conditional_edges`、`START`/`END`、`compile()` | p178–p179, p200–p206 |

### B. 部署 / 运维三件套

| 工具 | 职责 | 关键 API |
|---|---|---|
| **LangServe** | 把链变成 REST API | `add_routes(app, chain, path=...)`；`uvicorn file:app --host 0.0.0.0 --port 8000` |
| **LangSmith** | tracing / 评估 / 实验跟踪 | 项目、数据集、evaluator、版本对比 |
| **LangGraph** | 图编排 agent | `StateGraph` + 节点/边/条件边 |

### C. 易错点总表（复习时优先看）

| # | 易错点 | 位置 |
|---|---|---|
| 1 | `chain = llm \| prompt` 顺序颠倒，应为 `prompt \| llm` | p18 |
| 2 | `LLMChain(model=model)` 应为 `LLMChain(llm=model)` | p26 |
| 3 | `eval()` 执行用户输入 = 任意代码执行漏洞 | p103 |
| 4 | `ConversationSummaryMemory` / `ConversationSummaryBufferMemory` **必须传 `llm`** | p88, p90 |
| 5 | 记忆类的 `memory_key` 必须与 prompt 占位符一致（如 `chat_history`） | p104 |
| 6 | `chatbot.prompt.template = "..."` 会**丢掉 `{history}` 与 `{input}`** | p124 |
| 7 | `OutputFixingParser` / `RetryWithErrorParser` **会额外调用一次 LLM** | p63 |
| 8 | `FAISS.load_local(..., allow_dangerous_deserialization=True)` 有代码执行风险 | p97 |
| 9 | 直接改 `WeatherTool(api_key=...)` 但类未声明该字段 | p63 |
| 10 | `CharacterTextSplitter` 是按字符切分，**不是 tokenizer** | p142 |
| 11 | 微调章节正文提到 learning rate，但 `TrainingArguments` 未设置 | p195 |
| 12 | 模型对比示例中 `"gpt-3.5-turbo"` 与 `"gpt-4"` 指向同一个对象 | p200 |
| 13 | `AgentState(dict)` 与 `TypedDict` 两种状态写法混用 | p205 |
| 14 | 第 11 章 Key Takeaways 提到的 prompt drift / memory overload 正文未解释 | p244 |
| 15 | 书中多处 LLM 输出为[[幻觉]]（LangChain 被说成区块链平台、memory 被说成 CPU/RAM/SSD） | p89, p89 |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. LangChain 的**六大核心能力**是什么？它们分别对应 LLM 的哪六大局限？
> 2. Chain 的**五个组成部分**（Models / Tools / Memory / Inputs & Outputs / Callbacks）各自职责是什么？
> 3. Chain 支持哪三种工作流模式？分别对应 LCEL 的哪三个 Runnable？
> 4. `LLMChain` 的三个关键构造参数是什么？`invoke()` 传入与返回的类型各是什么？
> 5. **8 种 Output Parser** 中，哪两种会**额外调用一次 LLM**？为什么？
> 6. `StructuredOutputParser` 与 `PydanticOutputParser` 的区别？`get_format_instructions()` 的作用？
> 7. 自定义 Output Parser 必须重写哪两个方法？为什么应该抛 `OutputParserException` 而不是 `ValueError`？
> 8. `SequentialChain` 靠什么契约串联子链？`output_key` 与 `output_variables` 分别管什么？
> 9. `MultiPromptChain` 的四个构造参数是什么？`prompt_infos` 三元组中哪一项决定路由质量？
> 10. **LLM 路由**与**语义相似度路由**在成本、速度、灵活性上如何对比？
> 11. **四种 Memory** 的压缩方式与代价分别是什么？哪些必须传 `llm`？
> 12. `embed_query` 与 `embed_documents` 应该在什么场景分别使用？
> 13. 向量库的**统一 API 形态**（建库 / 加数据 / 检索 / 转 retriever）是哪四个方法？
> 14. **FAISS / Pinecone / Weaviate / Chroma** 各自的定位与适用场景？
> 15. Agent 的**执行 7 步流程**是什么？它和 Chain 最本质的区别是什么？
> 16. 四种 Agent 类型（Zero-Shot ReAct / Conversational / Tools-Enabled / Custom）的 `AgentType` 与工具形态差异？
> 17. `handle_parsing_errors=True` 与 `system_message=` 各解决什么问题？
> 18. **LCEL 最小 RAG 管道**的四段管道怎么写？`RunnablePassthrough()` 在其中的作用是什么？
> 19. `RunnableParallel` / `RunnableMap` / dict 字面量三者是什么关系？`.with_fallbacks()` 解决什么问题？
> 20. Chat Model 与 LLM 在**输入类型 / 输出类型 / 上下文管理**三方面的区别？
> 21. RAG 的**五大收益**与**四大组件**分别是什么？
> 22. **四种切分策略**的适用场景与优缺点？小块（200 字符）与大块（1000 字符）如何选？
> 23. **稠密检索 vs 稀疏检索**在语义、速度、数据类型、工具四个维度的对比？
> 24. 混合检索的**两步顺序**是什么？为什么是这个顺序？
> 25. RAG prompt 的**三档策略**（严格 / 折中 / 宽松）措辞与风险分别是什么？
> 26. LangGraph 的**五步骨架**是什么？`Annotated[list, operator.add]` 的 reducer 语义是什么？
> 27. 四种 Agent 架构（ReAct / Reflexion / Plan-and-Execute / Multi-agent）各自的核心机制？
> 28. LangServe / LangSmith / LangGraph **三件套的职责边界**如何划分？

## 相关笔记

- [[LangChain]]
- **LCEL**
- [[RAG]]
- [[Agent]]
- **Tool**
- **Chain**
- **Prompt Template**
- **Output Parser**
- **Memory**
- [[嵌入|Embedding]]
- **Vector Store**
- **Retriever**
- **Callback**
- **Chatbot**
- **LangGraph**
- **LangServe**
- **LangSmith**
- [[ReAct]]
- **Reflexion**
- **Plan-and-Execute**
- **HNSW**
- **BM25**
- **TF-IDF**
- **余弦相似度**
- **Pydantic**
- **FastAPI**
- [[微调]]
- [[幻觉]]
- [[提示工程]]

