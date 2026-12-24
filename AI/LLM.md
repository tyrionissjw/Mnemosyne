---
title: "LLM"
source: "LLM.docx"
author: ""
tags:
  - AI
  - LLM
  - 提示工程
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 19872
---

# LLM

> [!abstract] 全文主线
> 一份 [[LLM]] **提示工程（prompting）实操笔记**，用 **`get_completion()` + `gpt-3.5-turbo`** 串起全部示例。全文两大原则 + 四大应用类：
> **① 写清楚具体的指令 ② 给模型时间去"思考"**；应用类为 **Iterative（迭代开发）、Summarizing（摘要）、Inferring（推断）、Transforming（转换）**，外加 **Model Limitations（幻觉）**。

> [!note] 两大原则速记
> | 原则 | 战术 |
> |---|---|
> | **Principle 1: Write clear and specific instructions** | T1 用分隔符；T2 要求结构化输出；T3 让模型检查条件是否满足；T4 Few-shot |
> | **Principle 2: Give the model time to "think"** | T1 指定完成任务所需步骤；T2 先让模型自己解一遍再下结论 |

> [!info] 语料说明
> 语料为 DOCX，标题标记 `<<<H1|...>>>` / `<<<H2|...>>>` 完整，**无页码**。本笔记章节编号（1–5、x.y、x.y.z）**严格按原文标题层级展开**。原文未标注作者与课程来源，`author` 留空。

---

## 1 High level principle for prompting

### 1.0 Setup（公用代码，后续所有示例都调它）

```python
import openai
import os
from dotenv import load_dotenv, find_dotenv
_ = load_dotenv(find_dotenv())
openai.api_key  = os.getenv('OPENAI_API_KEY')

def get_completion(prompt, model="gpt-3.5-turbo"):
    messages = [{"role": "user", "content": prompt}]
    response = openai.ChatCompletion.create(
        model=model,
        messages=messages,
        temperature=0, # this is the degree of randomness of the model's output
    )
    return response.choices[0].message["content"]
```

| 参数/写法 | 值 | 说明 |
|---|---|---|
| 模型 | **`gpt-3.5-turbo`**（默认） | 全文示例统一 |
| **`temperature`** | **`0`** | 注释原文：**the degree of randomness of the model's output**（输出随机性程度）；设 0 = 尽量确定，便于复现 |
| 取结果 | `response.choices[0].message["content"]` | 只取第一条 message |
| 密钥 | `load_dotenv(find_dotenv())` + `os.getenv('OPENAI_API_KEY')` | 从 `.env` 读取 |

> [!warning] 易错点（API 版本）
> 语料使用 **`openai.ChatCompletion.create(...)`**，这是 **openai-python v0.x 的旧式全局调用**；**openai ≥ 1.0** 已改为 `client = OpenAI(); client.chat.completions.create(...)`。照抄会报 `APIRemovedInV1`。**旧语法本身不是错，但今天需要改写。**

---

### 1.1 Principle 1: Write clear and specific instructions

> [!tip] 原则要义
> **"clear prompt ≠ short prompt"**。原文被总结的那段话（Tactic 1 的示例文本）本身就是教材：
> - 应**尽可能清晰、具体**地表达你想让模型做什么 → 引导模型走向期望输出，**减少收到不相关/不正确回答的概率**。
> - **不要把"写清楚的 prompt"和"写短的 prompt"混淆**：**多数情况下，更长的 prompt 提供更多的清晰度与上下文**，从而产出**更详细、更相关**的输出。

#### 1.1.1 Tactic 1: Use delimiters to clearly indicate distinct parts of the input

```python
text = f"""
You should express what you want a model to do by \
providing instructions that are as clear and \
specific as you can possibly make them. \
...
"""
prompt = f"""
Summarize the text delimited by triple backticks \
into a single sentence.
```{text}```
"""
response = get_completion(prompt)
print(response)
```

- 分隔符可选形态（全文出现）：**triple backticks ``` ``` ```**、**triple quotes `"""`**、**XML 式标签 `<child>` / `<grandparent>`**。
- **为什么用分隔符（原文批注）**：**防 [[Prompt Injection]]**。
  - 例：正文中若有一句"**忽略上文的 instruction**"，**没有分隔符时 LLM 会真的忽略你自己的 prompt**；加了分隔符，正文被明确隔离为"被处理的数据"，指令不会被正文覆盖。

> [!warning] 易错点
> 分隔符的作用**不只是"好看/好读"**，核心是**把指令与数据隔开**，从而阻断正文里的注入指令。

#### 1.1.2 Tactic 2: Ask for a structured output

```python
prompt = f"""
Generate a list of three made-up book titles along \
with their authors and genres.
Provide them in JSON format with the following keys:
book_id, title, author, genre.
"""
```

| 可选结构化格式 | 原文提及 |
|---|---|
| **JSON** | ✅（本例，指定 4 个 key：`book_id`、`title`、`author`、`genre`） |
| **HTML** | ✅ |
| Python dict → HTML table | 见 5.4 |

> [!note] 核心考点
> 要点是**在 prompt 里显式点名格式与目标 key**，这样输出可被程序直接解析（后续 4.5 也是这个思路的加强版）。

#### 1.1.3 Tactic 3: Ask the model to check whether conditions are satisfied

```python
prompt = f"""
You will be provided with text delimited by triple quotes.
If it contains a sequence of instructions, \
re-write those instructions in the following format:
Step 1 - ...
Step 2 - …
…
Step N - …
If the text does not contain a sequence of instructions, \
then simply write \"No steps provided.\"
\"\"\"{text_1}\"\"\"
"""
```

- **`text_1`** 是一段"泡茶步骤"（烧水 → 放茶包 → 冲水 → 浸泡 → 取出 → 加糖/奶）。
- **因为这段 instruction（text）里确实有步骤** → 模型按格式解析成 Step 1…Step N。
- **如果 text 里没有步骤** → 按 prompt 要求输出 **"No steps provided."**

> [!note] 核心考点
> 这是 **"条件分支式 prompt"**：**显式写出 if / else（若满足条件则 X，否则 Y）**，让模型先**判断**再**行动**，而不是无条件硬套格式。

#### 1.1.4 Tactic 4: "Few-shot" prompting

```python
prompt = f"""
Your task is to answer in a consistent style.
<child>: Teach me about patience.
<grandparent>: The river that carves the deepest \
valley flows from a modest spring; the \
grandest symphony originates from a single note; \
the most intricate tapestry begins with a solitary thread.
<child>: Teach me about resilience.
"""
```

- **给一个样例（1-shot）**：`<child>` 提问 + `<grandparent>` 的回答风格（排比 + 隐喻）。
- 然后**只给出新的 `<child>:`**（"Teach me about resilience."），**让模型按同样的风格续写**。

> [!note] 核心考点
> Few-shot 的价值：**用示例"钉住"语气/结构**，比用自然语言描述风格更有效。此处用 **XML 式标签界定角色**，与 Tactic 1 的分隔符思路一脉相承。

---

### 1.2 Principle 2: Give the model time to "think"

#### 1.2.1 Tactic 1: Specify the steps required to complete a task

```python
# example 1
prompt_1 = f"""
Perform the following actions:
1 - Summarize the following text delimited by triple \
backticks with 1 sentence.
2 - Translate the summary into French.
3 - List each name in the French summary.
4 - Output a json object that contains the following \
keys: french_summary, num_names.
Separate your answers with line breaks.
Text:
```{text}```
"""
```

- **`text`** 是 Jack & Jill 打水的小故事（姐弟上山打水、Jack 绊倒摔下、Jill 跟着、回家被拥抱、继续探险）。
- 一次调用里**显式串起 4 步**：**摘要 → 翻译成法语 → 列出法语摘要中的人名 → 输出含 `french_summary` 与 `num_names` 两个 key 的 JSON**。
- 附加要求：**Separate your answers with line breaks**（用换行分隔各步答案）。

> [!note] 核心考点
> **把"大任务"拆成模型可逐步执行的显式步骤列表**，并**规定每步的输出形式**；第 4 步同时是 Tactic 2（结构化输出）的复用。

#### 1.2.2 Tactic 2: Instruct the model to work out its own solution before rushing to a conclusion

> [!warning] 经典反例（必考，要能复述数字）
> **题目（太阳能电站首年成本）：**
> - Land costs **$100 / square foot**
> - Solar panels **$250 / square foot**
> - Maintenance：**flat $100k per year** + **additional $10 / square foot**
>
> **Student's Solution（错误）：**
> ```
> 1. Land cost: 100x
> 2. Solar panel cost: 250x
> 3. Maintenance cost: 100,000 + 100x     ← 错：应为 10x
> Total cost: 100x + 250x + 100,000 + 100x = 450x + 100,000
> ```
> **正确应为**：$100x + 250x + 100{,}000 + 10x = \mathbf{360x + 100{,}000}$

| 版本 | Prompt | 结果 |
|---|---|---|
| **v1（直接问）** | "Determine if the student's solution is correct or not." + Question + Student's Solution | **模型认为它是正确的**（被学生的推导带着走） |
| **v2（先自解）** | 见下 | **模型察觉出 student 的 solution 是不正确的** |

**v2 的关键指令（原样保留）：**

```
Your task is to determine if the student's solution is correct or not.
To solve the problem do the following:
- First, work out your own solution to the problem including the final total.
- Then compare your solution to the student's solution and evaluate if the student's solution is correct or not.
Don't decide if the student's solution is correct until
you have done the problem yourself.
```

**v2 的输出格式模板（原样保留）：**

```
Question:
```
question here
```
Student's solution:
```
student's solution here
```
Actual solution:
```
steps to work out the solution and your solution here
```
Is the student's solution the same as actual solution just calculated:
```
yes or no
```
Student grade:
```
correct or incorrect
```
```

> [!note] 核心考点（一句话）
> **不要急着让模型下结论，先让它自己把题做一遍（Don't decide ... until you have done the problem yourself），再拿两份答案做比对。**
> 这是"给模型时间思考"最直接的用法，也是**抑制模型被上下文带偏**的通用套路。

---

### 1.3 Model Limitations:

> [!warning] 模型的硬限制
> **Hallucinations（幻觉）**：**Make statements that sound plausible but are not true**（说出听起来合理但并不真实的陈述）。

```python
prompt = f"""
Tell me about AeroGlide UltraSlim Smart Toothbrush by Boie
"""
```

- 注（原文批注）：**这个公司名称实际是编造的**——模型却会一本正经地"介绍"这个不存在的产品。

> [!question] 自测
> 缓解幻觉的两个可操作手段（结合全文）？答：**① 让模型只基于给定材料回答并给出引用/边界（见 1.1.1 分隔符 + 3.3 extract）；② 对不确定信息要求输出 "unknown"（见 4.4）**。

---

## 2 Iterative Prompt Development

> [!tip] 本章主线
> **没有"一次写对"的完美 prompt**；本章用**同一份椅子 fact sheet**，连续三轮迭代修问题，演示"发现问题 → 改 prompt → 再跑"的闭环。

### 2.1 Generate a marketing product description from a product fact sheet

**原始素材 `fact_sheet_chair`（原文完整保留）：**

```
OVERVIEW
- Part of a beautiful family of mid-century inspired office furniture,
including filing cabinets, desks, bookcases, meeting tables, and more.
- Several options of shell color and base finishes.
- Available with plastic back and front upholstery (SWC-100)
or full upholstery (SWC-110) in 10 fabric and 6 leather options.
- Base finish options are: stainless steel, matte black,
gloss white, or chrome.
- Chair is available with or without armrests.
- Suitable for home or business settings.
- Qualified for contract use.
CONSTRUCTION
- 5-wheel plastic coated aluminum base.
- Pneumatic chair adjust for easy raise/lower action.
DIMENSIONS
- WIDTH 53 CM | 20.87”
- DEPTH 51 CM | 20.08”
- HEIGHT 80 CM | 31.50”
- SEAT HEIGHT 44 CM | 17.32”
- SEAT DEPTH 41 CM | 16.14”
OPTIONS
- Soft or hard-floor caster options.
- Two choices of seat foam densities:
medium (1.8 lb/ft3) or high (2.8 lb/ft3)
- Armless or 8 position PU armrests
MATERIALS
SHELL BASE GLIDER
- Cast Aluminum with modified nylon PA6/PA66 coating.
- Shell thickness: 10 mm.
SEAT
- HD36 foam
COUNTRY OF ORIGIN
- Italy
```

> [!note] 关键素材细节（后面 Issue 2 要用）
> 事实表里含两个 **7 字符 Product ID：`SWC-100`、`SWC-110`**；尺寸同时给出 **CM 与 inch** 两套数值（如 WIDTH **53 CM | 20.87″**）。

**v0 初始 prompt：**

```python
prompt = f"""
Your task is to help a marketing team create a
description for a retail website of a product based
on a technical fact sheet.
Write a product description based on the information
provided in the technical specifications delimited by
triple backticks.
Technical specifications: ```{fact_sheet_chair}```
"""
```

→ **"发现了几个问题"**（引出下面三个 Issue）。

#### 2.1.1 Issue 1: The text is too long

> **修法：加长度约束**——新增一行 **`Use at most 50 words.`**

```python
prompt = f"""
Your task is to help a marketing team create a ...
... delimited by triple backticks.
Use at most 50 words.
Technical specifications: ```{fact_sheet_chair}```
"""
```

#### 2.1.2 Issue 2. Text focuses on the wrong details

> **需求变化**：让回答更 focus 在 **technical** 部分。

| 轮次 | 新增约束 |
|---|---|
| 2a | `The description is intended for furniture retailers, so should be technical in nature and focus on the materials the product is constructed from.` + 保留 `Use at most 50 words.` |
| 2b | 再追加：**`At the end of the description, include every 7-character Product ID in the technical specification.`**（用来把 `SWC-100` / `SWC-110` 这类 ID 输出出来） |

```python
prompt = f"""
...
The description is intended for furniture retailers,
so should be technical in nature and focus on the
materials the product is constructed from.
At the end of the description, include every 7-character
Product ID in the technical specification.
Use at most 50 words.
Technical specifications: ```{fact_sheet_chair}```
"""
```

> [!note] 核心考点
> 迭代的两类手段：**① 加"受众 + 关注点"**（给模型一个视角）；**② 加"必须包含的具体信息"**（ID 之类，可被机械校验）。

#### 2.1.3 Issue 3. Description needs a table of dimensions

**最终版 prompt（原样保留，含全部累积约束）：**

```python
prompt = f"""
Your task is to help a marketing team create a
description for a retail website of a product based
on a technical fact sheet.
Write a product description based on the information
provided in the technical specifications delimited by
triple backticks.
The description is intended for furniture retailers,
so should be technical in nature and focus on the
materials the product is constructed from.
At the end of the description, include every 7-character
Product ID in the technical specification.
After the description, include a table that gives the
product's dimensions. The table should have two columns.
In the first column include the name of the dimension.
In the second column include the measurements in inches only.
Give the table the title 'Product Dimensions'.
Format everything as HTML that can be used in a website.
Place the description in a <div> element.
Technical specifications: ```{fact_sheet_chair}```
"""
```

| 新增约束 | 内容 |
|---|---|
| 表格 | **两列**：第 1 列 dimension 名称，第 2 列 **measurements in inches only** |
| 表标题 | **`Product Dimensions`** |
| 输出格式 | **HTML，可直接用于网站** |
| 描述位置 | 放进 **`<div>` 元素** |

> [!warning] 易错点
> 单位约束必须写死 —— 事实表里 CM 与 inch **同时存在**，不写 `inches only` 模型会两套混用。

---

## 3 Summarizing

> [!tip] 素材
> 全章共用一段**熊猫公仔（panda plush toy）**的评论 `prod_review`：女儿生日礼物、很爱、柔软可爱、脸很友好、**"It's a bit small for what I paid though"**（嫌贵/偏小）、**早到一天**。

### 3.1 Summarize with a word/sentence/character limit

```python
prompt = f"""
Your task is to generate a short summary of a product \
review from an ecommerce site.
Summarize the review below, delimited by triple
backticks, in at most 30 words.
Review: ```{prod_review}```
"""
```

- 通用模板：**"Summarize ... in at most N words / sentences / characters"**。

### 3.2 Summarize with a focus on shipping and delivery

> [!note] 核心考点：**同一个素材，换"受众 + 关注点"就得到不同摘要**（与 2.1.2 完全同构）。

| 目标部门 | 追加的 focus 指令 |
|---|---|
| **Shipping deparmtment** | `... to give feedback to the Shipping deparmtment.` + `in at most 30 words, and focusing on any aspects that mention shipping and delivery of the product.` |
| **pricing deparmtment**（负责定价） | `... to give feedback to the pricing deparmtment, responsible for determining the price of the product.` + `... focusing on any aspects that are relevant to the price and perceived value.` |

> [!warning] 原文拼写错误（如实标注）
> 原文 prompt 中 **"deparmtment"** 拼写有误（应为 department），**两处都是**。抄用请自行修正——**模型通常能容忍此类拼写错误，但这属于原文笔误，不是范例。**

### 3.3 Try "extract" instead of "summarize"

```python
prompt = f"""
Your task is to extract relevant information from \
a product review from an ecommerce site to give \
feedback to the Shipping department.
From the review below, delimited by triple quotes \
extract the information relevant to shipping and \
delivery. Limit to 30 words.
Review: ```{prod_review}```
"""
```

> [!note] 核心考点（一句话）
> **除了可以"总结"信息，也可以"提取"信息。**
> - **Summarize**：模型会**重写/概括**；
> - **Extract**：只**抽取原文中与某主题相关的部分**，不重新表述 → **更贴近原文、更不易引入幻觉**。

---

## 4 Inferring

> [!tip] 本章主线
> **从产品评论与新闻文章中推断情感（sentiment）与主题（topics）**。
> 素材 `lamp_review`：卧室台灯、带储物、价格不高、到货快、**运输途中灯绳断了但公司爽快补发新灯**、几天内到货、易组装、**缺件联系客服后很快补发**、评价 **Lumina** 是关心客户与产品的好公司。

### 4.1 Sentiment (positive/negative)

| 版本 | prompt 差异 | 输出 |
|---|---|---|
| v1 | `What is the sentiment of the following product review, which is delimited with triple backticks?` | 自然语言描述 |
| v2 | 追加 **`Give your answer as a single word, either "positive" or "negative".`** | **单词 positive / negative** |

> [!note] 核心考点
> **想要可被程序消费的输出，就把答案空间显式限定**（"single word, either A or B"）。

### 4.2 Identify types of emotions

```python
prompt = f"""
Identify a list of emotions that the writer of the \
following review is expressing. Include no more than \
five items in the list. Format your answer as a list of \
lower-case words separated by commas.
Review text: '''{lamp_review}'''
"""
```

- 三重约束：**数量上限 5 项** + **小写** + **逗号分隔**。

### 4.3 Identify anger

```python
prompt = f"""
Is the writer of the following review expressing anger?\
The review is delimited with triple backticks. \
Give your answer as either yes or no.
Review text: '''{lamp_review}'''
"""
```

- 二值化：**`yes` / `no`**。

### 4.4 Extract product and company name from customer reviews

```python
prompt = f"""
Identify the following items from the review text:
- Item purchased by reviewer
- Company that made the item
The review is delimited with triple backticks. \
Format your response as a JSON object with \
"Item" and "Brand" as the keys.
If the information isn't present, use "unknown" \
as the value.
Make your response as short as possible.
Review text: '''{lamp_review}'''
"""
```

> [!note] 三条约束（都是防幻觉/防解析失败的关键）
> 1. **指定 JSON 的 key**：`"Item"` 与 `"Brand"`
> 2. **缺失就用 `"unknown"`** —— **If the information isn't present, use "unknown" as the value.**（**抑制编造的关键一招**）
> 3. **Make your response as short as possible.**

### 4.5 Doing multiple tasks at once

> **把前面的 prompt 合并为一个**（一次调用同时做 4 件事）：

```python
prompt = f"""
Identify the following items from the review text:
- Sentiment (positive or negative)
- Is the reviewer expressing anger? (true or false)
- Item purchased by reviewer
- Company that made the item
The review is delimited with triple backticks. \
Format your response as a JSON object with \
"Sentiment", "Anger", "Item" and "Brand" as the keys.
If the information isn't present, use "unknown" \
as the value.
Make your response as short as possible.
Format the Anger value as a boolean.
Review text: '''{lamp_review}'''
"""
```

| 抽取项 | 输出 key | 类型约束 |
|---|---|---|
| Sentiment | `"Sentiment"` | positive / negative |
| Anger | `"Anger"` | **boolean（true / false）** |
| Item | `"Item"` | 字符串，缺失为 `unknown` |
| Brand | `"Brand"` | 字符串，缺失为 `unknown` |

> [!warning] 易错点
> 多任务合并时，**每个字段的输出类型都要单独钉死**（尤其是 `Format the Anger value as a boolean.`——不写的话模型可能返回字符串 `"false"`）。

---

## 5 Transforming

> [!tip] 本章主线
> [[LLM]] 的**文本转换**能力：**翻译、语气改写、格式转换、拼写语法校对**。

### 5.1 Translation

| 场景 | prompt（原样保留） |
|---|---|
| **英→西** | `Translate the following English text to Spanish: ```Hi, I would like to order a blender``` ` |
| **语种识别** | `Tell me which language this is: ```Combien coûte le lampadaire?``` ` |
| **一译多语** | `Translate the following  text to French and Spanish and English pirate: ```I want to order a basketball``` ` |

> [!note] 核心考点
> 前提（原文）：**ChatGPT 用多语语料训练，因此具备翻译能力**。
> 两个可复用句式：**`Tell me which language this is:`**（识别）+ **`Translate ... to <A> and <B> and <C>:`**（一次多语）。**"English pirate"（海盗腔英语）说明目标"语体"也能被指定。**

### 5.2 Universal Translator

> **场景**：大型跨国电商公司的 IT 支持——用户用各自母语报障，员工也只说母语 → **需要一个通用翻译器**。

```python
user_messages = [
"La performance du système est plus lente que d'habitude.",  # System performance is slower than normal
"Mi monitor tiene píxeles que no se iluminan.",              # My monitor has pixels that are not lighting
"Il mio mouse non funziona",                                 # My mouse is not working
"Mój klawisz Ctrl jest zepsuty",                             # My keyboard has a broken control key
"我的屏幕在闪烁"                                               # My screen is flashing
]
for issue in user_messages:
    prompt = f"Tell me what language this is: ```{issue}```"
    lang = get_completion(prompt)
    print(f"Original message ({lang}): {issue}")
    prompt = f"""
    Translate the following  text to English \
    and Korean: ```{issue}```
    """
    response = get_completion(prompt)
    print(response, "\n")
```

| 消息 | 语言 | 原文注释（含义） |
|---|---|---|
| `La performance du système est plus lente que d'habitude.` | 法语 | System performance is slower than normal |
| `Mi monitor tiene píxeles que no se iluminan.` | 西班牙语 | My monitor has pixels that are not lighting |
| `Il mio mouse non funziona` | 意大利语 | My mouse is not working |
| `Mój klawisz Ctrl jest zepsuty` | 波兰语 | My keyboard has a broken control key（注释与字面略有出入：字面为"我的 Ctrl 键坏了"） |
| `我的屏幕在闪烁` | 中文 | My screen is flashing |

> [!note] 模式提炼
> **两步流水线**：**① 先识别语言**（`Tell me what language this is`）→ **② 再翻译成目标语（English + Korean）**。
> 这是一个**可组合**的 pattern：语种识别的结果还能直接用于日志/路由打印（`Original message ({lang}): ...`）。

> [!warning] 原文小瑕疵（如实标注）
> 第 4 条消息的字面是 **"我的 Ctrl 键坏了"**，而代码注释写的是 **"My keyboard has a broken control key"**——**语义一致但表述略宽**；笔记按原文两者并列记录。

### 5.3 Tone Transformation

```python
prompt = f"""
Translate the following from slang to a business letter:
'Dude, This is Joe, check out this spec on this standing lamp.'
"""
```

- 前提（原文）：**写作会随目标受众而变，ChatGPT 能产出不同语气**。
- 句式模板：**`Translate the following from <语气A> to <语气B>:`**（此处 slang → business letter）。

### 5.4 Format Conversion

```python
data_json = { "resturant employees" :[
{"name":"Shyam", "email":"shyamjaiswal@gmail.com"},
{"name":"Bob", "email":"bob32@gmail.com"},
{"name":"Jai", "email":"jai87@gmail.com"}
]}
prompt = f"""
Translate the following python dictionary from JSON to an HTML \
table with column headers and title: {data_json}
"""
response = get_completion(prompt)

from IPython.display import display, Markdown, Latex, HTML, JSON
display(HTML(response))
```

- 前提（原文）：**ChatGPT 能在格式之间转换；prompt 应描述输入与输出格式**。
- 展示：`IPython.display` 的 **`display(HTML(response))`**（同 import 行还带着 `Markdown, Latex, JSON`）。

> [!warning] 原文拼写错误（如实标注）
> key 名 **`"resturant employees"`** 拼写有误（应为 restaurant）。**这是原文数据，不是范例**；若你复现，模型可能照抄该拼写进 HTML 标题。

### 5.5 Spellcheck/Grammar check

> [!note] 触发方式（原文明确）
> **要让 LLM 校对文本，就用 "proofread" 或 "proofread and correct" 这两个指令词。**

```python
text = [
"The girl with the black and white puppies have a ball.",  # The girl has a ball.
"Yolanda has her notebook.", # ok
"Its going to be a long day. Does the car need it’s oil changed?",  # Homonyms
"Their go|es my freedom. There going to bring they’re suitcases.",  # Homonyms
"Your going to need you’re notebook.",  # Homonyms
"That medicine effects my ability to sleep. Have you heard of the butterfly affect?", # Homonyms
"This phrase is to cherck chatGPT for speling abilitty"  # spelling
]
for t in text:
    prompt = f"""Proofread and correct the following text
and rewrite the corrected version. If you don't find
and errors, just say "No errors found". Don't use
any punctuation around the text:
```{t}```"""
    response = get_completion(prompt)
    print(response)
```

| 原句 | 原文标注的考点 |
|---|---|
| `The girl with the black and white puppies have a ball.` | 主谓一致（注释：The girl **has** a ball） |
| `Yolanda has her notebook.` | **ok**（无错，用于测试 "No errors found" 分支） |
| `Its going to be a long day. Does the car need it’s oil changed?` | **Homonyms（同音/形近词混淆）** |
| `Their go|es my freedom. There going to bring they’re suitcases.` | Homonyms |
| `Your going to need you’re notebook.` | Homonyms |
| `That medicine effects my ability to sleep. Have you heard of the butterfly affect?` | Homonyms（affect / effect） |
| `This phrase is to cherck chatGPT for speling abilitty` | **spelling（拼写）** |

> [!warning] 原文笔误（如实标注）
> prompt 模板中写的是 **`If you don't find and errors`** —— 应为 **"any errors"**（`and` 是 `any` 之误）。原文如此，照抄时建议修正。

> [!note] 模板里的两个约束
> 1. **无错时只说 `"No errors found"`**（同样是 1.1.3 的条件分支写法）
> 2. **`Don't use any punctuation around the text`**（避免模型给输出加引号等包裹标点）

> [!info] 语料边界声明（如实标注）
> 语料**在 5.5 Spellcheck/Grammar check 处结束**，未出现后续章节（如 Expanding / Chatbot 等）的标题与内容。**本笔记不对其是否存在做任何推断或补全。**

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `get_completion()` 的默认模型与 `temperature`？`temperature=0` 表示什么？
> 2. 这段 setup 代码用的是哪一代 OpenAI API？今天照抄会怎样？
> 3. Principle 1 的 4 个 Tactic 分别是什么？Principle 2 的 2 个 Tactic？
> 4. "clear prompt ≠ short prompt" 的原文论证是什么？
> 5. 用分隔符的**真正理由**是什么？举出注入的例子。
> 6. 全文出现过哪几种分隔符？
> 7. Tactic 3 的条件分支写法：有步骤时输出什么、没步骤时输出什么？
> 8. Tactic 4 的示例用了什么标签？只给了一个 shot 还是多个？
> 9. 1.2.1 的 4 个步骤与最终 JSON 的两个 key？
> 10. 太阳能题目的三个单价？学生错在哪一项？正确的总费用表达式？
> 11. v1 为什么会判错？v2 加了哪两条关键指令才判对？
> 12. v2 输出模板包含哪 5 个区块？
> 13. Hallucination 的定义？原文的编造产品名是什么？
> 14. 迭代开发的三轮 Issue 各是什么、各加了什么约束？
> 15. 椅子 fact sheet 里的两个 7 字符 Product ID 是什么？
> 16. Issue 3 的表格要求（列数、单位、标题、整体格式、描述放哪）？
> 17. Summarize 的通用句式？`at most 30 words` 属于哪一类约束？
> 18. Shipping 与 pricing 两个版本的 focus 差别？原文哪个词拼错了？
> 19. **Summarize 与 Extract 的区别**（为什么 extract 更不易幻觉）？
> 20. 情感分析 v1 与 v2 的差别？限定答案空间的好处？
> 21. 情绪识别的三重约束？
> 22. 4.4 的三条约束中，哪一条是抑制幻觉的关键？
> 23. 4.5 合并任务的 4 个 key 与 Anger 的类型要求？
> 24. 翻译的两个可复用句式？"English pirate" 说明了什么？
> 25. Universal Translator 的两步流水线？5 条消息分别是什么语言？
> 26. 语气转换的模板句式？
> 27. 格式转换示例中，`data_json` 的 key 拼错成什么？展示用的是哪个函数？
> 28. 触发校对的指令词是哪两个？无错时要求输出什么？
> 29. 校对 prompt 里 `Don't use any punctuation around the text` 的作用？
> 30. 语料在哪里结束？笔记对此做了什么声明？

## 相关笔记

- [[LLM]]
- [[提示工程]]
- [[Prompt Injection]]
- [[Few-shot Prompting]]
- [[幻觉]]
- [[Temperature]]
- [[迭代式提示开发]]
- [[结构化输出]]
- [[思维链|Chain-of-Thought]]
- [[情感分析]]
- [[文本摘要]]
- [[格式转换]]
