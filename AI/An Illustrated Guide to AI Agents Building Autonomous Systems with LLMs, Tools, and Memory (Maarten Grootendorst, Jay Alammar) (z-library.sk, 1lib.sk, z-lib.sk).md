---
title: "An Illustrated Guide to AI Agents: Building Autonomous Systems with LLMs, Tools, and Memory"
source: "An Illustrated Guide to AI Agents Building Autonomous Systems with LLMs, Tools, and Memory (Maarten Grootendorst, Jay Alammar) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Maarten Grootendorst, Jay Alammar"
tags:
  - AI
  - 智能体
  - 大语言模型
  - Agent
  - 复习笔记
date: 2026-10-20
type: review-note
pages: 584
status: 精读完成
rating: 核心必复习
source_chars: 651334
---
# An Illustrated Guide to AI Agents: Building Autonomous Systems with LLMs, Tools, and Memory

> [!abstract] 全文主线
> 全书采用**直觉优先（intuition-first）**的写法：不追每周涌现的新框架/协议/架构，而是抓住智能体不变的底层组件与原理，用数百幅原创插图建立心智模型。
> 结构上从智能体的"大脑"出发——先讲 [[大语言模型]]（第 2 章）与 [[推理模型]]（第 3 章），再逐层加装 [[记忆]]（第 4 章）、[[工具调用]]与 MCP（第 5 章）、[[规划]]与 [[反思]]（第 6 章），构成完整 [[智能体]]，并用第 7 章的 **outcome / trajectory 双镜头**做评测。
> 第二部分讲专业化：[[多智能体系统]]协作（第 8 章）、多模态智能体（第 9 章）、编码智能体与 code LLM（第 10 章）。
> 与图解线并行的第二条线是**边读边搭 TinyAgent**：用最少依赖的 Python 代码，一个组件一个组件地亲手实现推理、记忆、工具、规划、反思，最终得到一个"你自己开发的包"。
> 全书锚点是第 1 章的那张**智能体解剖图**（Figure 1-2），后续每一章都是放大其中的一个组件。

> [!tip] 版本与元信息（复习时先记住）
> - O'Reilly 第一版，**2026 年 9 月**，ISBN `979-8-341-66269-8`，版权归 Arpeggio Inc. 与 Maarten Pieter Grootendorst。
> - 全书 584 页，正文约 65.1 万字符；本笔记覆盖 **PDF p1–121**（Preface p6 + Part I p14 + 第 1 章 p15 + 第 2 章 p50），源文约 12.8 万字。
> - 代码仓库：`https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents`；勘误页 `https://oreil.ly/an-illustrated-guide`。
> - 封面/内页插画师：José Marzan Jr. / Kate Dullea；书中反复出现的**火烈鸟**由 Ilse Grootendorst-Schellekens 设计（p4）。

---

## Preface（p6）

> [!abstract] 前言主线
> LLM 在 2022 年之后发生的关键变化：**从"只会说"变成"会做"**。给它一个目标、一组工具、一点记忆，它就能搜索网页、写代码并执行、修订自己的计划、在无人看管下走完许多步。作者把这类系统称为 AI agents，并认为它改变了"工作如何被完成"和"软件如何被构建"。

- 全书路线（p6）：从当今最强智能体的大脑——**reasoning LLM**——出发，再一块块把智能体搭起来：**memory → tools → planning → reflection**；之后讨论智能体作为**系统**如何表现、如何**评测**，以及它们如何专业化（多智能体协作 / 能看能听 / 编码智能体）。

> [!note] 关键结论
> 本书讨论的"智能体"默认是 **LLM-backed** 的。作者明确说明：实践中也存在不依赖 LLM 的 AI agent，但为了避免每次都写 "LLM-backed AI agents"，全书简称 AI agents（p6, 并在 p15 第 1 章再次强调）。

#### An Intuition-First Philosophy（p6）

- **为什么是直觉优先**：智能体领域的迭代速度甚至比驱动它们的 [[大语言模型]] 更快，新框架、新协议、新架构每周出现，"追新"注定是场败仗（p6）。
- **对策**：只讲**在变化之下惊人一致**的组件与原理（fundamentals），让你拥有能理解任何新东西的心智模型（p6–7）。
- 延续前作 *Hands-On Large Language Models* 的 intuition-first 哲学：视觉化、直觉驱动的讲解**不是对技术材料的简化**，而往往是最直接的入口（p7）。
- **数百幅原创插图**；其中第 1 章引入的**一张图是全书基础**——它展示智能体的解剖结构（anatomy），后续每一章放大其中一个组件，读完你就能拼出完整图景（p7）。

> [!tip] 复习建议
> 把 Figure 1-2（p17）抄/画一遍，作为全书的记忆宫殿锚点。每复习一章，就在图上对应组件处补一条要点。

#### Building As You Read: The TinyAgent（p7）

| 项目 | 说明 |
|---|---|
| 做什么 | 边读边用 Python 逐个组件地搭一个可工作的 [[智能体]]，叫 **TinyAgent** |
| 最终能力 | 会推理（reason）、记忆（remember）、用工具（use tools）、规划（plan）、反思（reflect）（p7） |
| 成品性质 | 本质上是"**你自己开发的包**"，你理解其中每一行 |
| 代码分工 | **书上的代码用来教（to teach），仓库里的代码用来跑（to run）**（p7） |
| 为什么 | 书印出来就固定了，仓库是活的：持续修 bug、更新依赖、随库与 API 演进而调整（p7） |

> [!warning] 易错点
> 不要照着书页手敲代码来"跑"。书上代码会因依赖演进而过时；要动手就从仓库取当前测试过的版本（p7）。

#### Audience（p7）

| 读者 | 从本书得到什么 |
|---|---|
| 正在构建智能体系统的**开发者** | 动手代码 + 逐章组装的 TinyAgent，得到"理解到最后一行"的工作基础 |
| **研究 / 机器学习背景** | 模型内部、训练技术、评测方法等深层章节，把智能体行为接回"模型是怎么造出来的" |
| **技术负责人 / 产品 / 好奇读者** | 插图与直觉讲解自带完整概念故事，代码可整段跳过（"或者，恰如其分地交给你的 coding agent"，p7） |

- 当某一章服务不同读者的方式不同时，作者会**在章首说明哪些部分可以略读**（p7）。

#### Prerequisites（p8）

| 阅读路线 | 前置要求 |
|---|---|
| 概念线（插图 + 直觉） | 只需要好奇心：**不需要编程、不需要数学、不需要接触过任何智能体框架** |
| 动手线（自己搭 TinyAgent） | 需要一些 **Python** 编程经验 |
| 深层章节（模型内部 + 训练） | 假定熟悉机器学习基础，但重点仍是**建立直觉而非推导公式** |

- [[大语言模型]] 背景有帮助，但**不是必需**：第 2、3 章会覆盖全书其余部分所依赖的全部 LLM 知识（p8）。
- 不熟悉 Python 可以从 `LearnPython.org` 起步；**每个示例都能在浏览器里免费运行**，无需本地安装（p8）。

#### Book Structure（p8）

> [!abstract] 全书两大部分
> **Part 1: The Anatomy of an AI Agent** —— 从零搭出**单个**智能体；
> **Part 2: Specialized Agents** —— 探索智能体如何**专业化**。

| 章 | 页码 | 主题 | 在"解剖图"中的位置 |
|---|---|---|---|
| Ch1 | p15 | 引言 + "什么是 [[智能体]]？" + **全书锚点图** | 总图 |
| Ch2 | p50 | [[大语言模型]] 如何工作 | 大脑 |
| Ch3 | — | [[推理模型]]：在行动前先把问题想透 | 大脑 |
| Ch4 | — | [[记忆]] | 增强 |
| Ch5 | — | [[工具调用]] + **MCP（Model Context Protocol）** 标准化 | 增强 |
| Ch6 | — | [[规划]] 与 [[反思]]：把 augmented LLM 变成完整智能体 | 增强 → 智能体 |
| Ch7 | — | 评测：**outcome / trajectory** 双镜头 + reliability + safety | 系统层 |
| Ch8 | — | [[多智能体系统]] 协作与编排架构 | 专业化 |
| Ch9 | — | 多模态智能体（看图像、看视频、说话） | 专业化 |
| Ch10 | — | 编码智能体与驱动它们的 code LLM | 专业化 |

- 构造顺序（p8–9）：memory（Ch4）→ tools + MCP（Ch5）→ planning & reflection（Ch6）→ evaluation（Ch7）。
- **每章可独立阅读**，熟悉的章可以略读；bibliography 与 glossary 作为**在线资源**放在仓库里（p9）。
- 关键论断（p9）：**评测一个智能体 = 评测一整个系统，而不只是评测一个模型**。

#### Hardware and Software Requirements（p9）

- 运行 LLM 驱动的智能体可以是计算密集的，但**本书不需要强力的本地机器**（p9）。
- 所有示例都设计为可在 **Google Colaboratory（Google Colab）** 运行；写作时 Colab 免费提供 **NVIDIA T4 GPU**（p9）。
- 每一章都有配套 notebook，可在仓库中直接以 Colab 打开；本地或云端运行均无额外费用（p9）。
- 全部代码 / notebook / 附加材料在仓库；TinyAgent 源码以 **`illustrated-agents`** 包提供，`setup` 文件夹里有本地安装的 quick-start 指南（p10）。

#### API Keys（p10）

- 书中示例**默认跑开源模型**；少数示例用专有模型演示，这时需要注册账号并申请 API key（p10）。
- 作者刻意只选**能在免费额度（free tier）上运行**的专有示例；注意**免费层常有速率限制且会随时间变化**（p10）。

#### Conventions Used in This Book（p10）

| 排版 | 含义 |
|---|---|
| *Italic* | 新术语、URL、email、文件名、扩展名 |
| `Constant width` | 程序清单；段落中的变量/函数/数据库/数据类型/环境变量/语句/关键字 |
| **`Constant width bold`** | 用户应**逐字输入**的命令或文本 |
| *`Constant width italic`* | 应由用户替换的值，或由上下文确定的值 |
| NOTE | 一般性提示 |

#### Using Code Examples（p11）

- 下载地址：`https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents`（p10）。
- 技术问题联系 `support@oreilly.com`；授权问题联系 `permissions@oreilly.com`（p11）。
- 许可边界（p11）：

| 行为 | 是否需要授权 |
|---|---|
| 在自己的程序/文档中使用示例代码 | 不需要 |
| 用书中若干段代码写程序 | 不需要 |
| 引用本书并摘录代码来回答问题 | 不需要 |
| 售卖或分发 O'Reilly 示例 | **需要** |
| 把大量示例代码并入产品文档 | **需要** |

- 推荐署名格式（p11）：`An Illustrated Guide to AI Agents by Maarten Grootendorst and Jay Alammar (O'Reilly). Copyright 2026 Arpeggio Inc. and Maarten Pieter Grootendorst, 979-8-341-66269-8.`

#### O’Reilly Online Learning（p11）

- O'Reilly Media 提供技术与商业培训 40 余年；在线学习平台提供直播课程、学习路径、交互式编码环境，以及来自 O'Reilly 和 200+ 其他出版商的文本与视频（p11）。

#### How to Contact Us（p11）

| 项目 | 内容 |
|---|---|
| 地址 | O'Reilly Media, Inc., 141 Stony Circle, Suite 195, Santa Rosa, CA 95401 |
| 电话 | 800-889-8969（美国/加拿大）；707-827-7019（国际/本地）；传真 707-829-0104 |
| 邮箱 | support@oreilly.com |
| 本书页面（勘误） | https://oreil.ly/an-illustrated-guide |
| 联系方式总页 | https://oreilly.com/about/contact.html |

#### Acknowledgments（p12）

- 两位作者的第二本书：目标不是"再写一本"，而是做得**更有野心、插图要求更高**，而且主题在写作期间不断自我重塑——智能体在手稿生命周期内从研究 demo 变成了日常基础设施（p12）。
- 编辑团队：Michele Cronin（两本书的编辑）、Nicole Butterfield（立项）、Katherine Tozer（production）、**Kate Dullea**（把数百张草图一轮轮细化）（p12）。
- 技术审校（p12）：Girish Ahankari, Susan Chang, Chris Devers, Rafid Khalid, Suhas Pai, Lipi Deepaakshi Patnaik, Sheldon Rodrigues, Alexander Zdorovets。
- 其他信息点：写作尾声 Maarten 加入 **Google DeepMind**（p13）；书中所有火烈鸟图像由其妻子 Ilse 创作（p13）。

> [!note] 值得记住的一句话（p12）
> 作者自己承认：写"智能体 harness 概览"时，**这份列表就已经在过时了**。他们的回答是：只要**基础学得扎实**，导航任何新发布/框架/模型都会更容易——因为所有这些 harness 本质上用的是**同一套智能体脚手架**（LLM、memory、tools…），只是"调味"不同。

---

## Part I. The Anatomy of an AI Agent（p14）

> [!abstract] 本篇主线
> 第一篇只做一件事：**把单个智能体从零件到整体搭出来并学会评测它**。Ch1 给出定义与锚点图，Ch2–Ch3 造"大脑"，Ch4–Ch5 加记忆与工具，Ch6 加规划与反思，Ch7 讲评测。
> 一句话总览（p49）：大脑 = [[推理模型]] + 记忆 + 工具 + 规划；它们表现出**自主性（autonomy）**，因此需要理解用例来决定何时加护栏、限制自主性，还是给它完全控制权；这让评测变得更重要也更复杂。

---

### 1. Introduction（p15）

> [!abstract] 本章主线
> 本章是**全书的脚手架**：给出"什么是 AI 智能体？"的简短答案，并引入后续每章要展开的术语。
> 核心转变（p15）：2020 年代中期，智能体开始重塑 AI 版图。ChatGPT（2022 年底）革新了 LLM 之后，智能体又往前迈了一大步——被设计为**带自主性地行动、追求目标、甚至与世界交互**，而不只是生成文本。
> 这种转变是**根本性的、非增量式的**：LLM 需要大量手把手（handholding），而智能体能自主决定**采取哪些行动、何时采取、甚至如何采取**——这种 **agency（能动性）** 是全书的焦点。

> [!note] 关键结论（p15）
> LLM 需要大量 handholding；[[智能体]] 则能自主决定 *which actions / when / how*。区分两者的不是能力大小，而是 **agency**。

> [!tip] 本章定位
> 第 1 章可以当作"术语表 + 路线图"来复习：每一个小节的名字，基本就对应后面某一章（LLM→Ch2，Reasoning→Ch3，Memory→Ch4，Tools→Ch5，Planning & Reflection→Ch6，Evaluation→Ch7，Specializations→Ch8–10）。

#### 1.1 What Is an AI Agent?（p15）

- 智能体的定义在领域演进中不断变化，但**基础是静态的**（p15）。作者采用 Russell & Norvig 的经典定义：

> An agent is anything that can be viewed as **perceiving its environment through sensors** and **acting upon that environment through actuators**.
> —— Russell & Norvig, *Artificial Intelligence: A Modern Approach*（4th ed., Pearson, 2020）（p15）

- 这个定义足够宽（不限于 LLM），又足够结构化（p16）。拆解为四个组件：

| 组件 | 含义 | 在 LLM 智能体中的对应物（p17） |
|---|---|---|
| **Environment** | 智能体交互的世界 | 数字环境（甚至物理世界）；**用户也可以是环境的一部分** |
| **Sensors** | 观察环境的部件 | 能解读图像/声音等多模态输入的 LLM 部分 |
| **Actuators** | 作用于环境的工具 | LLM 的 **tools** |
| **Agent program** | 从观测到行动的决策"大脑"/规则 | 一个 **reasoning LLM** |

> [!info] 建议复习原书图表：第 16 页 - 图 1-1
> 核心结论：**"感知—决策—行动"这个闭环是定义智能体的最小充分结构**，与具体实现（是不是 LLM）无关；任何智能体讨论先回到这四件套就不会跑偏。

![[Pasted image 20261022093611.png|565]]


> [!info] 建议复习原书图表：第 17 页 - 图 1-2
> 核心结论：这是**全书的基础图**——智能体 = 推理模型 + 记忆 + 工具 + 规划，并与 user 和 environment 持续接触；后文每一章都是放大这张图的一个组件，读完全书你应能"逐块拼出"它。

![[Pasted image 20261022094035.png|562]]


- 补充要点（p17）：用户通常**通过提出请求来发起交互**；Figure 1-2 不只阐明原理，还讲了一个故事——智能体**是什么、怎么被造出来、如何表现**。

##### Large Language Models（p17）

- LLM 通常被视为智能体的"大脑"（p17）。传统上，LLM 只做一件事：**根据给定输入文本预测下一个词**（p17）。
- 处理流程（p17–18）：把输入查询切成 **tokens**（词的**子组件**，使模型能泛化到没见过的词）→ 处理这些 tokens → 预测下一个 token。
- **[[自回归]] 循环**（p18）：预测下一个 token → 把它**追加进输入** → 再预测下一个；迭代下去就能生成完整答案。

> [!info] 建议复习原书图表：第 18 页 - 图 1-3
> 核心结论：LLM 的输入与输出**都是 token**，不是"词"也不是"字符"——这条约束决定了后面所有关于 [[上下文工程]]、成本与 [[KV缓存]] 的讨论。

![[Pasted image 20261022094131.png|435]]

> [!info] 建议复习原书图表：第 19 页 - 图 1-4
> 核心结论：**输出端的"一步一步"不是产品选择，而是架构必然**（自回归）。所谓"生成一整段答案"在底层永远是 N 次单 token 前向。

![[Pasted image 20261022094208.png|563]]

- 预告（p19）：第 2 章会详细展开 LLM 如何工作，包括 [[Transformer]]、[[自注意力]] 及其诸多变体。

##### Reasoning Large Language Models（p19）

- **GPT-3.5**（驱动 2022 年 11 月发布的初版 ChatGPT）是最有影响力的 LLM 之一：能进行完整对话（p19）。
- 之后业界的主线是 **train-time scaling**（p19–20）：更多数据 + 更多算力 + 更多参数 = 可靠、可预测的性能提升；当时认为收益主要来自 **pre-training**（训练中最昂贵的第一阶段）——预训练预算越大模型越好。

> [!info] 建议复习原书图表：第 20 页 - 图 1-5
> 核心结论：**LLM 的多数重大进展来自 train-time compute**（数据/算力/模型规模三轴放大）；但这条曲线会撞上"天花板"。

![[Pasted image 20261022094504.png|508]]

> [!warning] 反直觉 / 易错点（p20）
> 持续放大模型规模**并非成本有效**，很快出现**天花板效应（ceiling effect）**：训练变得过于昂贵，而性能提升很小。**scaling 不止一种方式**——这是理解推理模型的关键转折。

- **突破**：以 **OpenAI o1** 和 **[[DeepSeek-R1]]** 为代表，引入推理能力（p20）。
  - 旧范式：模型"安静地想"（隐式地、通过参数），时间固定。
  - 新范式：训练模型 **"think out loud"**，先生成 **reasoning tokens**，花更多时间推导出正确答案（p20）。

> [!info] 建议复习原书图表：第 21 页 - 图 1-6
> 核心结论：推理 LLM 先生成"thoughts"再生成答案，**把一部分 compute 从"生成答案"转移到"生成思考"**；结构化地写下思考，使需要多步推理的复杂查询更容易被解出来。

![[Pasted image 20261022094557.png|489]]

> [!info] 建议复习原书图表：第 22 页 - 图 1-7
> 核心结论：在 ChatGPT 等 playground 中，**推理轨迹（reasoning trace）通常被隐藏或摘要**，用户看到的答案是建立在"thoughts"之上的结论——不要误以为模型"没有思考过程"。

![[Pasted image 20261022094851.png|531]]

- 为什么推理对智能体关键（p22）：智能体更强的能力来自**制定详尽计划、选择恰当工具、反思错误、动态修订计划**，这些都需要高级推理行为。
- 推理 LLM 擅长：复杂决策、拆解多步问题、**泛化到新问题**（p22）。
- **取舍**（p22）：如果你要**快而便宜**的响应，应该用"普通"LLM；推理 LLM 贵且慢。本书大部分内容仍以推理 LLM 为中心，因为推理是支撑复杂行为的关键能力。
- 预告（p22–23）：第 3 章讲如何造推理 LLM、[[DeepSeek-R1]] 案例、以及该领域的未来。

> [!info] 建议复习原书图表：第 23 页 - 图 1-8
> 核心结论：**前三章（引言 / LLM / 推理 LLM）讲的全是"大脑"**，因为它们是智能体的基础概念——先有大脑，才有增强。

![[Pasted image 20261022094900.png|498]]

##### Augmenting the Large Language Model（p23）

> [!abstract] 本节主线
> 推理 LLM 仍然**不完整**：作为静态的 text-to-text 实体，它**既无法控制环境，也不记得交互、不从交互中学习**（p23）。本节讲如何把它变成能记忆、能交互、并表现出不同程度自主性的东西——即 **[[记忆]] → [[工具调用]] → 规划与反思** 三步。

**（1）[[记忆]]（p23）**

- 到目前为止展示的都是 **single-turn** 对话（一问一答）；再问一句就变成 **multi-turn**。
- **致命缺陷**：multi-turn 暴露出 LLM **是健忘的、不记得过去对话**（p23）。它们是 **stateless（无状态）** 的：**信息不会跨调用持久化**（p23）。

> [!info] 建议复习原书图表：第 24 页 - 图 1-9
> 核心结论：**没有记忆系统的 LLM 只是"答录机（answering machine）"**——问一句答一句，追问时它对前一次交互一无所知；stateless 是 LLM 的本质属性而非 bug。

![[Pasted image 20261023080110.png|468]]

> [!info] 建议复习原书图表：第 25 页 - 图 1-10
> 核心结论：**最朴素的记忆实现 = 把历史对话直接塞进当前 prompt**；这是"让模型瞥见之前轮次"的第一种方法，也是第 4 章更复杂记忆模块的出发点。

![[Pasted image 20261023080140.png|448]]

> [!info] 建议复习原书图表：第 27 页 - 图 1-11
> 核心结论：**[[上下文工程]] 的本质是在"可用信息量"与"给模型的信息量"之间取平衡**——不是越多越好。

![[Pasted image 20261023080203.png|451]]
- **信息过载（information overload）**（p25–26）：记忆模块与人类记忆系统相似（短期/长期、信息处理）；**接收太多信息会导致处理困难、决策变差**。
- 因此：**记住每一个细节反而会损害 LLM 性能**，需要在**信息数量与质量之间取平衡**（p26），这就是 **[[上下文工程]]**（p26）。

**（2）Tools（p26）**

- 有了记忆能记住对话，但仍**不能与环境交互**。LLM 可以通过**外部工具**与数字环境交互以增强能力（如 web search）（p26）。
- 工具复杂度跨度极大：**从简单的计算器、搜索引擎，到能访问你的命令 shell 与编码环境的高级工具**（p26）。

> [!warning] 核心机制 / 易错点（p26–27）
> **LLM 本身不会使用工具**。从根本上说，LLM 是 **text-in / text-out 的函数**：输入文本 → 处理 → 输出文本。它**只能"描述"或"表达"采取行动的意图**。
> 例：收到查询 "What is 5.1 times 7.3?"，模型输出字符串 `multiply(5.1, 7.3)`（p27）。这**仅仅表示意图**，动作本身**不会**在没有外部介入的情况下发生。

> [!info] 建议复习原书图表：第 27 页 - 图 1-12
> 核心结论：**工具调用的第一性原理 = "输出特定格式的文本，由其他软件系统解析并执行"**；模型侧的"调用"只是一种格式化输出约定。

![[Pasted image 20261023080423.png|475]]

- 落地步骤（p27–28）：用户/开发者写软件把这段文本转成动作。若模型输出是 **JSON**，就用它来**选择正确的工具并填入参数**；这些动作需要**另外编程实现**（可选用现有智能体框架）。

> [!info] 建议复习原书图表：第 28 页 - 图 1-13
> 核心结论：**"LLM 调用工具"的完整工作流是 LLM 之外的代码完成的**：生成意图文本 → 解析 → 选择工具 → 填参数 → 执行 → 把结果回灌。理解这点才能自己实现 [[工具调用]] 而不依赖"魔法"字段。

![[Pasted image 20261023080447.png|503]]

- 预告（p28）：第 5 章讲 LLM 如何**使用与学习**工具，以及不同 LLM 使用同一批工具如何通过 **MCP（Model Context Protocol）** 标准化。

> [!info] 建议复习原书图表：第 29 页 - 图 1-14
> 核心结论：Ch2–Ch5 的产物就是 Anthropic 所说的 **"the augmented LLM"**——能决定**用哪些工具、怎么用、保留哪些信息**；记忆与工具这两项增强让"与环境的有意义交互"成为可能。

**（3）Planning and reflection（p29）**

- 最后一块拼图：从"普通"LLM 到 AI 智能体，需要**规划与反思**（p29）。
- 动机（p29）：智能体需要决定**走哪些步、怎么走、何时走**。例如模型有几十个 GitHub API 工具（看 PR、看 commit），**它如何决定用哪个？**
- **[[任务分解]]（task decomposition）**（p29）：把大任务拆成更小的、可执行的步骤；通常在收到查询时**先创建一份待执行计划**。

> [!info] 建议复习原书图表：第 30 页 - 图 1-15
> 核心结论：**计划不是一次性产物，而是随执行不断更新的进度台账**——拆小步 + 边执行边更新，才能啃下大任务。

![[Pasted image 20261023081018.png|559]]


> [!info] 建议复习原书图表：第 30 页 - 图 1-16
> 核心结论：**每完成一个子任务后，智能体仍要"推理"下一步**（图中把 Google 搜索标记完成、转而检索 arXiv 论文）；**推理是规划的必要前提**，不是可选装饰。

![[Pasted image 20261023081229.png|581]]


- **[[反思]]**（p30–31）：只做计划不够。执行到一半可能发现某些步骤不合适——例如发现 Google 与 arXiv 不够，需要**新增任务**去搜索 Semantic Scholar 和 PubMed。通过反思过去行为，智能体尝试**发现自己的错误并修正**。

> [!info] 建议复习原书图表：第 31 页 - 图 1-17
> 核心结论：**规划 + 反思 = 一个迭代闭环**（plan → act → reflect → 更新 plan），正是这个闭环让智能体能适应执行过程中新发现的信息。

![[Pasted image 20261023081316.png|522]]

> [!info] 建议复习原书图表：第 32 页 - 图 1-18
> 核心结论：第 6 章把所有增强串起来的正是**"用反思来更新计划"**这一能力——它是智能体攻克难题的关键。

![[Pasted image 20261023081349.png|479]]

> [!note] 一句话定义（p31）
> **推理 LLM + 记忆 + 工具 + 规划 + 反思 = 本书所说的 AI 智能体。**

##### An Agentic System（p32）

> [!abstract] 本节主线
> 有了全部组件之后，进入**系统层面**：常见用例、**自主性程度（degree of autonomy）**、伦理考量，以及如何评测这些智能体与系统（p32）。

**Autonomy（p32）**

- 智能体有相当大的自由度：在工具间选择、更新初始计划、增加步骤、或因为已得到合适答案而停止（p32）。
- **实践中并非所有智能体都拥有完全自主性**：**护栏（guardrails）** 常常是必需的，以防模型做出潜在破坏性动作（如删除重要文件）（p32）。

> [!info] 建议复习原书图表：第 34 页 - 图 1-19
> 核心结论：**自主性是一个谱系（spectrum）**——从单次 LLM 生成、固定 pipeline，到"只能执行一步但可自由选择工具"的部分自主，再到无任何护栏的完全自主；LLM 对自身行动的控制越多，系统通常被认为越 "agentic"。

![[Pasted image 20261023081448.png|523]]

> [!note] 作者的立场（p33）——值得背下来
> 有人认为"LLM 对行动的控制越完全，系统越 agentic"。但作者认为：**只要智能体表现出目标导向行为（goal-directed behavior）并做出决策，就可以称其为智能体**。
> **自主性存在于谱系上；编排式工作流中的"部分自主"仍然算 agency**，只要它带有一定程度的独立性。全书会同时覆盖**自主系统**与**编排式工作流**。

**Agentic applications：什么让它们如此有用？（p34）**

- 智能体的自主行为特别适合**开放式问题（open-ended problems）**：**事先并不知道确切步骤**（p34）。LLM 自行推理"如何入手"以及"需要多少轮完成"。
- 一句话（p35）：**目标清楚、但达成路径不清楚**的环境，正是自主/自驱动行为的 thriving 之地。

| 用例 | 说明（p35） |
|---|---|
| **Coding** | 写作时最常见的用例（如 Antigravity、Claude Code、Codex）；Cursor 一类公司估值达**数百亿美元**。优势：目标清晰（一个具体 feature）、常有预定义要求（语言、框架）、留有自由度；且代码域问题**可被自动验证**——这在训练与推理时都是极有用的性质 |
| **Deep research** | 无需用户太多干预即可做深度分析；可在 arXiv、PubMed、Google Scholar 等来源自主检索。不完美，但是进入新 topic 的绝佳起点 |
| **Automation** | 不会让智能体在无人参与下诊断病人或自动处理理赔；但**流程标准化与自动化**是巨大机会。例：全球医院的数据存储方式各异（结构化 + 非结构化），智能体可跨源检索并**结构化**患者数据，便利医疗研究 |

**Responsible agent development and usage（p35）**

> [!warning] 伦理张力（p35）
> 有人认为未来属于完全自主的智能体；另一些人主张**根本不应开发完全自主的智能体**（Mitchell et al. 2025, "Fully Autonomous AI Agents Should Not Be Developed", arXiv 2502.02649），因为交出控制权有风险。
> 领域目前处于**中间地带**：智能体可以很棒（如编码智能体），但**以当前技术水平让智能体在无人类介入下诊断病人是有害的**。关键在于**使用场景（context）**（另见 Gabriel et al. 2024, arXiv 2404.16244）。

三个必须考虑的要点（p35–36）：

| 要点 | 内容 |
|---|---|
| **Human in the loop** | 智能体越自主，越需要人类**授权、检查、审计**其决策。常见形式是人类检查**输出**或**中间步骤**后再继续 |
| **Guardrails** | 授予的自主级别要谨慎：完全自主**不仅可能是杀鸡用牛刀，还常常有害**。护栏多的系统往往更有效——能把智能体**导向期望行为、远离不期望行为** |
| **Misinformation** | 智能体仍然是 LLM，**容易自信地生成错误信息，即 [[幻觉]]**。在对正确性要求高的系统中需要额外的 checks and balances |

**Evaluating agents（p36）**

- LLM 本身已经难评测（benchmark + 文本打分），**智能体把门槛抬得更高**：它要多步推理、调用工具、产生**动作序列**，所以**一个针对最终文本的质量分数很少能捕捉智能体是否完成了工作**（p36）。
- 两个镜头（p36）：

| 镜头 | 问题 | 说明 |
|---|---|---|
| **Outcome evaluation** | 任务真的完成了吗？ | 如"消息是否发出、记录是否更新" |
| **Trajectory evaluation** | 它是怎么走到那里的？ | 走过的步骤与工具调用，可评判**效率（efficiency）与合理性（soundness）**——即使结果正确也要看 |

- 另有两个**单次运行看不出来**的属性（p36）：
  - **Reliability（可靠性）**：智能体是否**每次**都成功，而不只是成功一次——因为其输出是 **stochastic（随机）** 的。
  - **Safety（安全性）**：是否避免造成伤害；风险来源可能是**恶意用户**、**被操纵的、智能体读到的数据**，或**它在普通任务上自己的错误**。
- 结论（p36）：**评测一个智能体远不止评测一个模型——你在评测一整个系统**。第 7 章会深入：从批判性地阅读公开 benchmark，到构建你自己的评测套件（p36）。

> [!info] 建议复习原书图表：第 37 页 - 图 1-20
> 核心结论：Part I（Ch1–Ch7）的主线就是**单个智能体的主要组件**，这张图是第 1–7 章的共同线索。

![[Pasted image 20261023082043.png|464]]
#### 1.2 Specializations（p37）

> [!abstract] 本节主线
> Part I 给出的单个智能体已经能在一定程度上自主决定如何解决给定问题；但还有许多**变体**能把结果再推一步：有的能**通过文本之外的镜头看世界**（多模态），有的为**特定用例**而造（编码智能体）。第二部分（Ch8–10）逐一展开。

> [!info] 建议复习原书图表：第 38 页 - 图 1-21
> 核心结论：Part II 覆盖三件事——**多智能体协作、多模态理解、编码智能体**；它们不是"更强的单智能体"，而是**结构上的专业化**。


##### Multi-Agent Collaboration（p38）

- 当系统变大、任务更专门化时，我们会转向**多智能体协作**：部署**多个不同的智能体**，各自负责不同任务（p38）。
- 与单智能体系统的主要区别（p38）：**部署了多少智能体**，以及**它们之间的交互方式**。

> [!info] 建议复习原书图表：第 39 页 - 图 1-22
> 核心结论：多智能体**彼此交互、并可能咨询彼此的专长**，因此在某些任务上能达到单智能体达不到的效果——但代价是交互与编排复杂度。

- 常见形态（p39）：系统里常含**专门化的智能体，各自配备不同工具集**；通常有一个 **supervisor（监督者）智能体** 管理智能体之间的（有时也包括内部的）通信。
- **实践要点**（p39）：**supervisor 智能体往往配备能力最强的 LLM**，因为它负责规划、任务分解与分派等高级行为。

> [!info] 建议复习原书图表：第 40 页 - 图 1-23
> 核心结论：一种典型设计是**能力强的 supervisor 把任务委派给各自带工具集的专门智能体**；但 supervisor **不是必需的**——实践中存在**数十种**多智能体架构，有的是结构化编排（如 supervisor），有的是**非结构化编排**。

![[Pasted image 20261023082145.png|427]]
- 预告（p40）：第 8 章用具体示例讲这些架构如何创建、何时该用。

##### The Multi-Modal Agent（p40）

- 出发点（p40）：智能体对环境的理解、以及与环境的交互是其行为的基础。**只用文本 LLM 的智能体只能通过文本理解世界**，而数字世界远不止文本。
- 两个反例（p40）：
  - 智能体要优化网站配色，就需要"**看见**"它——**只读代码里的十六进制值走不了多远**。
  - 传统智能体只能用文本回复，但**如果场景需要它有声音呢？** 若你视力退化、或因重复性劳损（RSI）无法打字，**用语音与智能体交谈就成为必需**。
- 一句话（p40）：**数字世界不是由单一模态构成的，与它的交互也不应只通过文本**。

> [!note] 判定标准（p40–41）
> 一个智能体是否**多模态**，**主要由其"大脑"（即 LLM）的性质决定**：只要它所用的 LLM 能处理和/或生成不同模态，就可以认为该智能体是多模态的。由此引出两个最重要的能力维度：**理解多种模态（understand）** 与 **生成多种模态（generate）**。

- **理解**（p41）：当 LLM 能同时推理多种模态（文本、图像、音频、视频）时，称为具备多模态理解能力（如优化网站设计时它需要"看见"实际发生了什么）。
  - 第 9 章将通过两个组件展开：**encoder（把模态转成数值信息）** 与 **connector（把那些表示接到 LLM 上）**。

> [!info] 建议复习原书图表：第 42 页 - 图 1-24
> 核心结论：**"理解"侧的通用结构是 encoder + connector**——把非文本模态编码成数值表示，再桥接到 LLM 的表示空间；这样智能体对环境的表征才更完整。

![[Pasted image 20261115231611.png|451]]

> [!info] 建议复习原书图表：第 43 页 - 图 1-25
> 核心结论：**"生成"侧与"理解"侧是完全不同的过程**——需要额外的 **generator** 才能产出文本以外的模态；别把二者当成同一套机制的镜像。

![[Pasted image 20261115231623.png|442]]
##### The Coding Agent（p44）

- 与传统 AI 助手的区别（p43–44）：传统助手是围绕代码的**来回讨论**；**编码智能体可以在专用环境中真正运行程序**。更进一步：它能**读取现有代码库、生成新函数、修 bug、并测试自己写的东西**（p44）。
- 影响（p44）：编码智能体正在重塑软件工程的性质，同时给非软件工程师以原本够不着的能力——由此产生了 **"vibe coding"** 概念：**让非开发者依赖智能体来构建软件**（p44）。
- 预告（p44）：第 10 章讲如何高效构建与使用编码智能体，以及底层 **code LLM** 如何被训练来驱动它们；**SWE-bench** 等编码 benchmark 及智能体如何被打分在第 7 章（p44）。

> [!warning] 语料页码提示
> TOC 中 "The Coding Agent" 与随后的 "The TinyAgent" 都标注在 **p44**，二者在同一页内衔接；语料中 p43 末尾即开始讲编码智能体，跨页到 p44。复习时不要误以为漏了一节。

#### 1.3 The TinyAgent（p44）

> [!abstract] 本节主线
> 在通过插图建立理论基础的同时，**在代码里做同样的事**：一步步搭出 TinyAgent。目标不是抽象掉复杂性，而是**潜入复杂性**——用最少依赖、模块化、教学向的结构实现智能体的关键组件。

- 安装方式（p44）：仓库提供 notebook；可通过 **pip 或 uv** 安装为包。这段实现智能体行为的代码通常被称为 **agent harness**（p44）。

**Harness 的五种类型（p44–45）**

| 类型 | 含义 | 代表 |
|---|---|---|
| **Terminal-based** | 直接在终端里跑 | Claude Code、Gemini CLI、OpenAI Codex CLI、OpenCode |
| **Code-based** | 写代码的库，用来搭自己的智能体 | LangGraph、Smolagents、Pydantic AI |
| **Personal assistant** | 跨会话保留记忆与技能的**持久化**智能体 | OpenClaw、Hermes Agent |
| **Hosted** | 云端运行的托管产品 | Replit、v0、Manus |
| **UI-based** | 嵌入友好界面的智能体 | Antigravity、Cursor、Windsurf、GitHub Copilot |

> [!warning] 原文自述的"过时风险"（p45）
> 作者写这段 harness 概览时就觉得**这份列表已经在过时**。他们的应对之道：**基础学扎实**——因为所有这些 harness 本质上用的是**同一套智能体脚手架（LLM、memory、tools…）**，只是调味不同。

- 演进方向（p45）：这些 harness 正越来越多地演化为 **personal assistant**：让智能体**持久化、永远在线**；你可以通过任意消息系统（WhatsApp、Discord、Slack、甚至 email）与它聊天，它自主完成任务。这类 harness 往往给智能体**最高的自主性**（查看邮件、日历、个人文件等）。
- 数据点（p45）：最著名的例子是 **OpenClaw**，发布后仅几个月就在 GitHub 上获得 **30 万 star**，是最早让用户轻松创建持久化个人助手的 harness 之一；此后出现许多替代，如 **Hermes Agent**。

> [!info] 建议复习原书图表：第 47 页 - 图 1-26
> 核心结论：**开源个人助手类 harness 的 GitHub star 增长曲线**说明"持久化个人助手"是当下增长最快的 harness 形态；但曲线只说明热度，不代表能力或安全性。

> [!warning] 语料提示：第 46 页
> 语料中 **p46 为空白页**（无正文，图 1-26 图注出现在 p47）；这是图解书常见的整版插图页，**语料仅有图注**，复习时请对照原书该页看图。

> [!info] 建议复习原书图表：第 47 页 - 图 1-27
> 核心结论：这张" sneak peek "列出 TinyAgent 将要添加的**模块清单**——后续每章往里加一个模块，最终形成完整智能体。

![[Pasted image 20261115231814.png|545]]

**第一步：`TinyAgent` 骨架（p47–48）**

- 本章先建立 `TinyAgent` 类，作为后续每章往上加组件的骨架；设计上**刻意保持很小**，只展示基本原则：

```python
class TinyAgent:
    """A minimal, modular, and educational agent framework."""

    def __init__(self):
        self.llm = None      # Chapter 2 & 3: Add LLM
        self.memory = None   # Chapter 4: Add Memory
        self.tools = None    # Chapter 5: Add Tools
        self.planner = None  # Chapter 6: Add Planning

    def run(self, task: str) -> str:
        """Run the agent on a task."""
        return self._step(task)

    def _step(self, task: str) -> str:
        """Perform a single step."""
        # Placeholder - will be implemented in later chapters
        return f"Received: {task}"

    def _execute_action(self, action: str) -> str:
        """Execute a tool action."""
        # Placeholder - will be implemented in later chapters
        return f"Executed action: {action}"
```

- 三个方法的职责（p48）：

| 方法 | 职责 | 在哪一章真正实现 |
|---|---|---|
| `run` | 在给定任务上运行智能体 | 第 1 章（骨架） |
| `_step` | 执行**单步**，可能包含一次回答或一次工具调用 | **Ch2** |
| `_execute_action` | 用一个工具执行单个动作 | **Ch5** |

- 现在它除了**复述你说的话**什么也不做（p48）：

```python
agent = TinyAgent()
agent.run("What is 2 + 2?")
# 'Received: What is 2 + 2?'
```

> [!note] 关键设计（p48）
> 全书代码围绕**单一核心实体**——构建你的 TinyAgent。各章**自成一体、可乱序运行**，但每一章都**在你的 TinyAgent 上演进**；结果本质上是一个**你自己开发的包**。每章代码末尾都有 **WHAT WE BUILT** 小结，用来追踪演进。

- 第 1 章的 WHAT WE BUILT（p48–49）：

```
TinyAgent/
 └── agent.py ← New (`TinyAgent` skeleton)
```

- 后续章节 TinyAgent 会有小改动（如追踪智能体状态），`illustrated-agents` 包提供了查看这些**diff** 的工具，第 2 章首次使用（p49）。

#### 1.4 Summary（p49）

- 第 1 章是**全书的脚手架**，可视为"什么是智能体 + 它与每一章的关系"的概览，分成两块（p49）：
  - **Part I**：智能体的"大脑"（推理 LLM）以及如何用记忆、工具、规划增强它来与环境交互；它们表现出一定**自主性**，需要深入理解用例来决定何时加护栏、限制自主性，或给完全控制权；这让**评测**更重要、也可能更复杂（p49）。
  - **Part II**：各种专业化——先是智能体之间作为专门实体如何交互；然后是 LLM 如何通过文本之外的**镜头**理解世界，**重点关注图像、声音、视频**；最后以**编码智能体**这一最常见的智能体系统用例收尾（p49）。
- 第 2、3 章讲 LLM 与推理 LLM 的基础，即 AI 智能体的"大脑"（p49）。

#### 复习检查清单：第1章

- [ ] 1. 用 Russell & Norvig 的定义说出智能体的四件套（environment / sensors / actuators / agent program），并各自对应到 LLM 智能体中的什么东西？
- [ ] 2. 为什么作者说"LLM 需要 handholding，而智能体自主决定 which/when/how"？这里的 agency 具体指什么？
- [ ] 3. Figure 1-2 为什么被称为"全书的基础图"？它包含哪五个组件？
- [ ] 4. token 是什么？为什么用"词的**子组件**"而不是整词？它如何帮助模型泛化到未见过的词？
- [ ] 5. 什么是自回归（autoregressive）？"生成一整段答案"在底层是如何发生的？
- [ ] 6. 什么是 train-time scaling？它撞上了什么天花板？为什么继续放大模型不成本有效？
- [ ] 7. 推理 LLM 与普通 LLM 的核心区别是什么？reasoning tokens 在其中扮演什么角色？
- [ ] 8. reasoning trace 在 ChatGPT 这类产品中通常是可见的吗？用户看到的答案与 thoughts 是什么关系？
- [ ] 9. 什么情况下应该用"普通"LLM 而不是推理 LLM？（提示：快与便宜）
- [ ] 10. 为什么说 LLM 是 **stateless** 的？multi-turn 对话暴露了什么缺陷？
- [ ] 11. 最朴素的"加记忆"方法是什么？为什么"记住每个细节"反而会损害性能？
- [ ] 12. 什么是上下文工程（context engineering）？它要在哪两者之间取平衡？
- [ ] 13. LLM 为什么**不能自己**使用工具？"text-in / text-out 函数"这个比喻要能讲清楚。
- [ ] 14. 举出书中那个具体例子（5.1 × 7.3），说明模型输出的 `multiply(5.1, 7.3)` 意味着什么、缺了哪一步？
- [ ] 15. Anthropic 所说的 "the augmented LLM" 由哪几章构成？它能决定哪三件事？
- [ ] 16. 什么是 task decomposition？为什么"一次性执行所有任务"很少高效？
- [ ] 17. 规划与反思如何构成一个迭代闭环？书中 Google/arXiv → Semantic Scholar/PubMed 的例子说明了什么？
- [ ] 18. 自主性是一个二值开关还是谱系？作者对"多自主才算 agent"的立场是什么？
- [ ] 19. 为什么 guardrails 多的系统往往**更有效**？举出书中提到的破坏性动作例子。
- [ ] 20. 智能体评测的两个镜头（outcome / trajectory）分别问什么问题？为什么"最终结果正确"还不够？
- [ ] 21. reliability 与 safety 为什么"在单次运行中看不出来"？safety 的三种风险来源是什么？
- [ ] 22. 编码、深度研究、自动化三类用例各自为什么适合智能体？编码域的"可自动验证"性质好在哪？
- [ ] 23. 多智能体系统中 supervisor 的作用是什么？为什么它通常配最强 LLM？supervisor 是必须的吗？
- [ ] 24. 判定一个智能体是否"多模态"的依据是什么？理解侧与生成侧分别需要什么组件？
- [ ] 25. `TinyAgent` 骨架里 `run` / `_step` / `_execute_action` 分别在第二章和第几章被真正实现？第 1 章运行 `agent.run("What is 2 + 2?")` 会得到什么？
- [ ] 26. agent harness 有哪五类？各举一个例子；哪一类正在成为演进方向？OpenClaw 的 star 数据点是多少？

---

### 2. Large Language Models（p50）

> [!abstract] 本章主线
> 如第 1 章所述，LLM 驱动智能体完成"从观测到行动"的转化（p50）。本章讲 **LLM 如何工作、如何被造出来**，并**刻意分成两个面向不同读者的部分**：
> **Part 1（p51）**——面向**智能体开发者**的高层概览：核心直觉、能力、局限，**不需要深入理解底层机械结构**；读完 Part 1 就可以直接进入第 3 章。
> **Part 2（p95）**——显著更深入的模型内部与训练技术，假定更熟悉机器学习概念，面向想理解"**为什么** LLM 会这样表现"的读者；这在**诊断智能体失败、选型、推进智能体能力边界**时很有价值（p51）。

- LLM 在 LLM 驱动智能体中的四项任务（p51）：① 处理用户查询；② 选择正确的动作；③ 处理动作带来的反馈/观测；④ 回复用户。

> [!info] 建议复习原书图表：第 50 页 - 图 2-1
> 核心结论：**智能体是 user 与 environment 之间的桥**——图中左侧（与用户交互）与右侧（与环境交互）是刻意配色的；这条"桥"就是后面所有组件要服务的主干数据流。

![[Pasted image 20261115231857.png|457]]

**展开这个循环的例子（p50–51）——信息检索型智能体 + web search 工具**

1. 用户向智能体提问；
2. 智能体使用 web search 工具，**从环境中拉取信息**；
3. 检索到的信息被呈现给智能体，它判断**现在信息足够**回答用户了；
4. 智能体把答案输出给用户。

> [!info] 建议复习原书图表：第 51 页 - 图 2-2
> 核心结论：**"工具 → 观测 → 再判断 → 回答"是智能体的最小闭环**；注意第 3 步——是**模型自己**判定"信息够了"，这个判断就是 agency 的体现。

![[Pasted image 20261115232009.png|497]]
#### 2.1 Part 1: What You Should Know About Large Language Models（p51）

> [!tip] 复习建议
> Part 1 是"够用即可"的一层：读完你应该能回答——token 是什么、system prompt 为什么优先、工具调用在文本层长什么样、模型是怎么被训出来的、context length 和 KV cache 为什么决定成本。

- 定义（p51）：语言模型是被训练来**预测并生成文本序列**的系统；其输入输出最好先理解为**词的序列**，更精确地说——**token 序列**（token 可以是词、词的一部分、数字或标点）。

##### Input and Output Tokens（p52）

- 视角（p52）：输入文本（可能来自用户的 query，也可能来自环境的 feedback）**先被切成 tokens**，再交给语言模型；模型生成第一个 token，然后下一个，再下一个，直到回答完成。

> [!info] 建议复习原书图表：第 53 页 - 图 2-3
> 核心结论：**"flamingos" 被切成两个 token（"flamingo" + "s"）**——分词是子词级别，这直接决定了**计费、上下文占用与"模型为什么数不清字母"这类现象**。

![[Pasted image 20261115232046.png|446]]

> [!info] 建议复习原书图表：第 54 页 - 图 2-4
> 核心结论：模型先由输入 token 生成 "Flamingo"（step 1），**该输出 token 被追加到输入**，再生成 "s"（step 2）——**每一步都把上一步的输出吃回输入**，这就是**自回归模型（autoregressive models）**的定义（p53）。

- 一句话（p53）：所谓"生成这段输出文本"实际上是一个**循环**：生成 token → 加入输入 → 再次处理新输入 → 生成下一个 token。

##### From Language Modeling to Powering Agents（p54）

- 驱动智能体的 LLM 起初是**通用语言模型**——这是训练的第一阶段，产出 **base language model**（p54）。
- 但要让 LLM 能驱动智能体，还需要**额外的一组能力**来匹配预期角色；LLM 创造者在随后的 **post-training** 阶段训练模型，使其能**解析输入、并以支持这些能力的格式生成输出**（p54）。

> [!note] 两阶段心智模型（p54）
> **pre-training → base model**（通用语言建模） **post-training → 能扮演智能体角色**（格式、指令遵循、工具调用、推理）。第 1 章说的"增强"是**在模型之外**加模块，而 post-training 是**在模型之内**加能力——两者层次不同，别混为一谈。

**（1）[[提示工程]] 之 system prompt（p54）**

| 要点 | 说明 |
|---|---|
| 为什么需要 | 模型通常由**某一方部署**（如一家公司）服务**一组用户**（如员工）；部署方需要一种方式来描述模型的**预期行为**，且该描述**优先于终端用户的要求** |
| 它是什么 | **system prompt**：一种**特权（privileged）输入**，在模型看到用户的**任何一个 token 之前**就塑造其行为 |
| 关键性质 | 它**烘进的是"模型如何被使用"，而不是"模型如何被训练"**——因此部署方**无需触碰底层模型**就能定制行为 |

> [!info] 建议复习原书图表：第 55 页 - 图 2-5
> 核心结论：**system prompt 被前置（prepend）到用户消息之前**，图中还给了一个**简化版的格式样式**（类似 **OpenAI Harmony format**，用于 2025 年发布的 **GPT-OSS** 等模型）——这类格式用标记区分输入的各个部分；图中示例指令是 "answer truthfully"。

![[Pasted image 20261115232216.png|506]]

**（2）Multi-turn conversations（p55）**

- ChatGPT 等流行 LLM 系统被建模为**用户与 AI chatbot 的对话**：这样 LLM 能**跟踪更长的对话**并识别**对话历史中谁说了什么**（p55）。
- 第 4 章会把这一点作为"**给 LLM 某种形式的 [[记忆]] 以回忆先前消息**"的方式之一（p55）。

**（3）[[工具调用]]（p55）**

- 机制（p55）：**对话格式定义了一种让语言模型采取行动的特定方式**——LLM 输出特定格式，**选择要调用的软件函数**；语言模型之外的 **agentic software wrapper** 寻找这些模式并**调用 LLM 试图调用的函数**。
- **这些函数通常在 system prompt 中列出**，告诉 LLM 有哪些可用动作（p55）。

> [!info] 建议复习原书图表：第 56 页 - 图 2-6
> 核心结论：**一条完整的 LLM 输入 = system prompt + 多轮 chat history + 用户最后的问题**，而输出可以是 `web_search` 这样的**结构化工具调用**；图中所有输入文本都会被分词送入 LLM，输出文本则**一个 token 一个 token 地生成**。

![[Pasted image 20261115232307.png|488]]
##### The TinyAgent（p56）

> [!abstract] 本节主线
> LLM 是智能体的大脑，也是 TinyAgent 要实现的**第一个东西**。本节：① 选模型；② 用 **OpenAI 兼容 endpoint** 打通调用；③ 定义 `Response` / `Step` / `Trajectory` 数据结构；④ 把 LLM 接进 `TinyAgent`。

**选模型（p56）**

- 有数百种选择，取决于硬件、用例与模型能力。**Gemma 4** 这类较新模型被训练为能**原生（native）** 执行推理与工具调用，并有面向不同硬件的多种选项（p56）。
- **教学策略（p56–57）**：不只展示一个"直接就会"推理与工具调用的模型，还要展示**自己构建这些行为**是什么样。全书会从 **prompt-driven** 与 **model-driven** 两个视角演示；**自己用提示技术实现一遍**，你才能理解新模型是如何**学会**原生做这些事的。

| 书中选用的模型 | 规模 | 特点 |
|---|---|---|
| **Gemma 3 12B** | 120 亿参数 | **完全不能**原生进行推理或工具调用 |
| **Gemma 4 E4B** | 有效 40 亿参数 | 专门为**推理与工具调用**等智能体任务而训练 |

> [!note] 为什么这样搭配（p57）
> 两个模型都能跑同一套 TinyAgent 代码，但一个"不会"一个"会"——这样**同一段 prompting 技术在两个模型上的差异**就被显式暴露出来了。一般而言**更大的模型更强**（p57）。

**OpenAI endpoint（p56）**

- 它是一种 **LLM 推理的标准化**：规定了**固定的字段、参数与响应格式**，因此你总能拿到同样的标准结构。这个标准由 **OpenAI 在 2022 年随 GPT-3.5 发布**时确立（p56）。
- 通常包含四部分信息（p56）：

| 字段 | 含义 |
|---|---|
| `base_url` | 你托管的 LLM 的 URL |
| `api_key` | 访问该 LLM 的密钥 |
| `model` | LLM 的名称 |
| `messages` | 发给 LLM 的查询 |

- 托管方式（p56–57）：先起一个托管 LLM 的服务（比听起来容易）。常见选项：**Ollama**、**LMStudio**、**llama.cpp**。
  - **Ollama 与 LMStudio**：开发者与非开发者都好用；
  - **llama.cpp**：更适合开发者。
  - 全书假定使用 **Ollama**，本地地址为 **`http://localhost:11434/v1/`**；但**任何推理引擎**（本地或托管）都可以，**只要它是 OpenAI 兼容的**（大多数都是）（p57）。

```bash
ollama pull gemma4:e4b
ollama pull gemma3:12b
```

- **messages 结构（p57）**：每个 LLM 都有特定的 **prompt template** 决定文本如何排版；**大多数推理引擎（如 Ollama）会用 `messages` 结构替你处理这件事**，不必逐个模型去查模板。`messages` 是组织多轮问答（user / assistant）的通用格式，会自动转换为该 LLM 的 prompt template。
- 响应（p57）：一般只有一个答案，重点检查 `result["choices"][0]`。

```python
import json
import urllib.request

# Prepare request
data = json.dumps(
    {
        "model": "gemma4:e4b",
        "messages": [{"role": "user", "content": "Hi! How's life?"}]
    }
).encode("utf-8")

# Post request
req = urllib.request.Request(
    url="http://localhost:11434/v1/chat/completions",
    data=data,
    headers={"Content-Type": "application/json"}
)

# Parse response
with urllib.request.urlopen(req) as response:
    result = json.loads(response.read())

# Print response
print(result["choices"][0])
```

输出（p58–59，节选）：

```python
{
    'index': 0,
    'message': {
        'role': 'assistant',
        'content': "I'm doing really well, thank you for asking! \n\n How about you? What's going on with you today?",
        'reasoning': 'Thinking Process:\n\n1. **Analyze the Request:** The user said, "Hi! How\'s life?" ...',
    },
    'finish_reason': 'stop'
}
```

> [!warning] 为什么**不马上**用 `reasoning` 和 `tool_calls` 字段（p59）
> 书中刻意先不用这两个字段，理由有两条，也是本书哲学的核心：
> 1. **太"魔法"**：直接用它们**学不到这些东西究竟是如何被创建和使用的**；作者要先教你**通过 prompting 技术显式地做出来**。
> 2. **并非所有模型都支持** `reasoning` 与 `tool_calls`；但配合恰当的 prompting，**这些模型依然可以当智能体用**。所以不要盲目依赖这些字段，而要**学会"引导（nudge）"模型显式推理与调用工具**。
> 第 3 章（推理）与第 5 章（工具调用）都会**先讲提示工程做法，再讲模型原生做法**。

**`Response` dataclass（p59）**

```python
from dataclasses import dataclass

@dataclass
class Response:
    """Structured response from LLM calls."""

    content: str = ""
    reasoning: str | None = None
    tool_call: dict | None = None
    metadata: dict | None = None
```

- 目前只关心 `content`（p59）；为了让**非推理模型**也表现出推理行为，给 `LLM` 类加一个**可关闭思考**的参数（p59）。
- `metadata` 记录后端提供的信息（p59）：模型名 `"model"`、prompt 的 token 数 `"prompt_tokens"`、生成的 token 数 `"completion_tokens"`。

**`LLM` 类（p59–61）**

```python
import json
import urllib.request

class LLM:
    def __init__(
        self,
        model: str,
        base_url: str = "http://localhost:11434/v1",
        api_key: str = "no_key",
        think: bool = False,
    ):
        """Initialize the LLM with the given model."""
        self.model = model
        self.base_url = base_url
        self.api_key = api_key
        self.think = think

    def generate(
        self, messages: list[dict], tools: list | None = None
    ) -> Response:
        """Generate a response from the LLM given a list of messages."""
        # Build the request body
        body = {
            "model": self.model,
            "messages": messages,
        }

        # Tools and Reasoning
        if tools:
            body["tools"] = tools
        if not self.think:
            body["reasoning_effort"] = "none"

        # POST to the OpenAI-compatible /chat/completions endpoint
        request = urllib.request.Request(
            f"{self.base_url}/chat/completions",
            data=json.dumps(body).encode(),
            headers={
                "Content-Type": "application/json",
                "Authorization": f"Bearer {self.api_key}",
            },
        )
        with urllib.request.urlopen(request) as response:
            data = json.loads(response.read())

        # Extract message, tool_call, and metadata
        message = data["choices"][0]["message"]
        tool_calls = message.get("tool_calls")
        tool_call = tool_calls[0] if tool_calls else None
        metadata = {
            "model": data["model"],
            "prompt_tokens": data["usage"]["prompt_tokens"],
            "completion_tokens": data["usage"]["completion_tokens"],
        }

        # Format as Response dataclass
        return Response(
            content=message.get("content"),
            reasoning=message.get("reasoning"),
            tool_call=tool_call,
            metadata=metadata,
        )
```

> [!note] 关键考点
> - `think=False` 时会发送 **`"reasoning_effort": "none"`** 来关闭思考（p60）——这是"关掉原生推理、改用提示工程"的开关。
> - `tools` 与 `tool_call` 的提取**现在就写好**，是为了**后面不必再改这个类**（p60–61）。
> - `metadata` 里的 **`prompt_tokens` / `completion_tokens`** 是后续做成本与 [[上下文工程]] 分析的唯一数据源。

```python
# Re-initialize the LLM with the updated class
llm = LLM(model="gemma4:e4b")

# Generate a `Response` dataclass
response = llm.generate([{"role": "user", "content": "Hi! How's life?"}])
print(response)
```

```python
Response(
    content="Life is going well, thank you for asking! I'm busy processing information and helping users like you, which is always interesting. How about I ask you? How's life on your end? \n",
    reasoning=None,
    tool_call=None,
    metadata={
        "model": "gemma4:e4b",
        "prompt_tokens": 16,
        "completion_tokens": 43,
    },
)
```

**A step and trajectory（p61）**

- 动机（p61）：我们在造一个 **agentic harness**，而任何 harness 的关键组件之一就是**能轻松调试推理过程中发生了什么**。智能体可能一次跑好几轮，并遇到不正确的工具使用——所以要**记录模型到目前为止做过的每一件事**（trajectory）。

```python
from dataclasses import dataclass

@dataclass
class Step:
    """A single step in an agent's trajectory."""

    thought: str = ""
    action: dict | None = None
    observation: str | None = None
    answer: str | None = None
    metadata: dict | None = None
```

| 字段 | 含义（p61–62） |
|---|---|
| `thought` | 思考（来自 `response.reasoning`） |
| `action` | 一次**工具调用**（第 6 章会讲 thought → action → observation 循环，故此处把工具调用叫 action） |
| `observation` | 工具使用的**输出** |
| `answer` | 模型的**最终答案**，表示智能体已到达本轮结束 |
| `metadata` | 与 `Response` 同源的元数据 |

- `Step` 与 `Response` 的**唯一主要差别**就是 `answer` 与 `observation` 两个字段（p61）——它们是 TinyAgent 内处理/结果的产物。
- **Trajectory（[[轨迹]]）**（p62）：到达最终答案可能需要多个 step 与不同 action，**这一串 step 就是智能体的 trajectory**；记录它能轻松调试"**智能体在哪里、为什么失败**"。

```python
class Trajectory:
    """Records agent execution as a sequence of runs."""
    def __init__(self) -> None:
        self.runs: list[dict] = []

    def initialize(self, query: str) -> None:
        """Register a new run with the given query."""
        self.runs.append({"query": query, "steps": []})

    def add(self, response: Response, observation: str | None = None) -> None:
        """Record a step from a Response, optionally with an observation."""
        # Add THOUGHT
        step = Step(
            thought=response.reasoning or "",
            metadata=response.metadata,
        )

        # Add ACTION/OBSERVATION or ANSWER
        if observation is not None:
            step.action = response.tool_call
            step.observation = observation
        else:
            step.answer = response.content

        self.runs[-1]["steps"].append(step)
```

> [!note] 分支逻辑要记牢（p62）
> `add()` 中：**有 observation → 记为 action + observation（一步工具调用）；无 observation → 记为 answer（本轮结束）**。这就是后面 trajectory evaluation 的数据结构基础。

**更新 TinyAgent（p62–63）**

```python
class TinyAgent:
    """A minimal, modular, and educational agent framework."""

    def __init__(self, llm: LLM):
        self.llm = llm
        self.memory = None   # Chapter 4: Add Memory
        self.tools = None    # Chapter 5: Add Tools
        self.planner = None  # Chapter 6: Add Planning

        self.trajectory = Trajectory()

    def run(self, task: str) -> str:
        """Run the agent on a task."""
        self.trajectory.initialize(task)
        return self._step(task)

    def _step(self, task: str) -> str:
        """Perform a single step."""
        messages = [{"role": "user", "content": task}]
        response = self.llm.generate(messages)
        self.trajectory.add(response)
        return response.content

    def _execute_action(self, action: str) -> str | None:
        """Execute a tool action."""
        # Placeholder - will be implemented in later chapters
        return f"Executed action: {action}"
```

> [!warning] 第 2 章的 TinyAgent **仍无自主性**（p62–63）
> 这里只做**单步（single-step）**智能体，**没有任何自主性**；自主行为要到**第 6 章**才加入并深入探讨。别把 `run()` 误当成已有循环。

```python
agent = TinyAgent(llm=llm)
response = agent.run("What is 2 + 2?")
print(response)
# "2 + 2 is 4."
```

```python
print(agent.trajectory.runs)
# [
#   {
#     'query': 'What is 2 + 2?',
#     'steps': [
#       Step(
#         thought='', action=None, observation=None,
#         answer='2 + 2 is 4.',
#         metadata={'model': 'gemma4:e4b', 'prompt_tokens': 17, 'completion_tokens': 9}
#       )
#     ]
#   }
# ]
```

**HELPER FUNCTIONS（p63）**

- 随着章节推进，TinyAgent 可能**只加一行代码**，行数变多后很难发现。`illustrated-agents` 包提供了若干 helper 函数，用来**快速查看两个版本之间的差异（diff）**：

```python
from illustrated_agents.chapters.ch2 import tinyagents_diff
tinyagents_diff
```

- 也可以比较**相隔很远的两章**之间某个类的变化：

```python
from illustrated_agents.chapters import ch1, ch6
from illustrated_agents.utils import DiffViewer

tinyagents_diff = DiffViewer(
    ch1.TinyAgent, ch6.TinyAgent,
    "Chapter 1 - TinyAgent", "Chapter 6 - TinyAgent"
)
```

> [!note] TrajectoryViewer（p64）
> trajectory 在**几十个 step、工具调用、长推理**时会迅速变得难以阅读；仓库提供了 **`TrajectoryViewer`** 工具，在每个 notebook 末尾使用：
> ```python
> from illustrated_agents.utils import TrajectoryViewer
> TrajectoryViewer(agent.trajectory)
> ```

**WHAT WE BUILT（第 2 章，p65）**

```
TinyAgent/
├── agent.py       ← Updated (Integrated the `LLM` into your `TinyAgent`)
├── llm.py         ← New (An LLM wrapper for local or cloud models)
└── trajectory.py  ← New (Step and Trajectory tracking)
```

> [!tip] 复习建议
> 第 2 章代码的四个基石是 **`LLM` / `Response` / `Step` / `Trajectory`**（p65）——它们用于**标准化 TinyAgent 的行为**，后面每章都会反复用到。把这四段代码默写一遍，比读十遍正文有效。

##### Training a Large Language Model（p65）

> [!abstract] 本节主线
> LLM 经历**两个主要训练阶段**：**pre-training** 与 **post-training**（p65，图 2-7）。预训练之名来自它所训练的语言处理任务——**language modeling**。

> [!info] 建议复习原书图表：第 65 页 - 图 2-7
> 核心结论：**pre-training → base model → (SFT + RL) → 最终模型**；post-training 的两件武器就是**监督微调（SFT）与 [[强化学习]]（RL）**。

![[Pasted image 20261115233146.png|550]]

**Pre-training: language modeling（p65）**

- 任务定义（p65）：给模型一个词（更精确说是 token）序列，让它预测**最可能出现的下一个词**。该阶段需要**海量数据**，并占据训练过程中**相当大一部分计算**。
- 数据来源（p66）：**精心配比的混合来源**（web 文本、书籍、代码等），每种都经过过滤以满足质量标准。
- 训练样本构造（p66）：从文本中抽取不同的 **span**，每一段作为一个训练样例。
  - 书中例子：向 O'Reilly 付费授权其网站上描述前作 *Hands-On Large Language Models* 的文本，取其**一个 span** 呈现给模型——**隐藏最后一个 token**，给出前面所有 token，让模型预测下一个词（p66）。

> [!info] 建议复习原书图表：第 68 页 - 图 2-8
> 核心结论：预训练就是**下一 token 预测 + 按误差更新权重**；模型一开始几乎总猜错，把"错误预测"与"正确词"一起代入 **loss 计算**并更新权重，如此**数十亿次**后得到 **base model**（p66）。


> [!warning] 语料提示：第 67 页
> 语料中 **p67 为空页**（图 2-8 的整版插图），**仅有图注出现在 p68**。复习时请对照原书 p66–67 看整版图。

- 里程碑（p66）：其中最著名、最具变革性的是 **OpenAI 于 2020 年发布的 GPT-3**。此后，**训练流程中较后的步骤被广泛采用**，从而得到**更需要少量 [[提示工程]]、且行为更符合人与智能体脚手架预期**的模型（p66）。

**Post-training: supervised fine-tuning（p68）**

- 动机（p68）：base model 有很强的**潜在能力**（推理、摘要、翻译、代码生成），但**往往需要大量提示工程才能解锁**。post-training 用**小得多的训练样例集**来打磨这些行为。
- 第一步是 **SFT（supervised fine-tuning）**，也称 **instruction-tuning**（指令微调）——训练模型**遵循我们在 prompt 中给出的指令**（p68）。
- 样本形式（p68）：一个 **prompt + 一个 completion**，后者展示"模型看到这种 prompt 时我们期望它如何表现"。

> [!info] 建议复习原书图表：第 69 页 - 图 2-9
> 核心结论：**SFT 的更新规则几乎与预训练相同，唯一关键差别是——prompt token 作为上下文进入输入，但被排除在 loss 计算之外，只有 completion token 参与训练**（图中用不同颜色与边框区分）。图中例子：模型预测 "flowers"，正确应为 "verify"，据此更新权重。

![[Pasted image 20261115233335.png|519]]

> [!warning] 易错点（p68–69）
> 别把 SFT 的"prompt tokens 不计入 loss"记反：**只有响应 token 被训练**，这正是 SFT 与预训练在机制上的**唯一**关键差异。

- SFT 的局限（p69）：SFT 必要但**不足以产出前沿模型**。它教会模型**遵循指令**，但**无法充分捕捉人类对"什么才算真正有用、准确、推理良好"的偏好**——接下来那步 **[[强化学习]]** 才把模型推向那个方向。

**Post-training: reinforcement learning（p69）**

- 与 SFT 的区别（p69–70）：SFT 是**展示**期望输出长什么样；RL **不需要完整的目标响应**，而是用方法**评估模型生成响应的质量**，并按该质量分数（称为 **reward**）更新模型权重。
- **RLHF（Reinforcement Learning from Human Feedback）**（p70）：LLM 训练中最常用的 RL 方法之一，依赖从**人类**或**专门的奖励模型（reward models，本身往往也是 LLM）** 采集的**偏好分数**。

> [!info] 建议复习原书图表：第 70 页 - 图 2-10
> 核心结论：RLHF 的一个训练样本可以是 **一个 prompt + 两个 completion（一个 preferred、一个 rejected）**；由人类评分者或基于人类偏好训练的 reward model 打分，模型被更新为**更可能产出 preferred 类输出、更不可能产出 rejected 类输出**（p70–71）。

![[Pasted image 20261115233450.png|491]]

- RLHF 能打磨的行为（p71）：**响应长度**、模型使用的**语言类型**、应该生成或避免的**安全类型 completion**，以及许多其他行为。
- **RLVR（Reinforcement Learning with Verifiable Rewards）**（p71）：当今前沿 LLM 的 post-training 中另一大主力 RL 方法。与 RLHF 一样按 reward 分数更新模型，**差别在于奖励可以通过自动化方式验证得到**——例如是否遵循了某种格式，或最终结果是否等于（我们事先已知的）正确答案，如数学题。

> [!info] 建议复习原书图表：第 72 页 - 图 2-11
> 核心结论：**RLVR 的正确性由 verifier 自动判定，而不依赖人类偏好**——这让 RL 可以规模化到人类标注跟不上的规模（书中给出的是几个"非常基础"的 verifier 示例，暗示真实 verifier 更复杂）。


![[Pasted image 20261115233536.png|537]]

**GRPO 算法（p72）**

- 具体例子（p72）：一批数学题 + 每题的最终正确答案；我们想训练模型正确解题，并**以 `<answer>42</answer>` 这样的格式输出答案**。
- 一个 RLVR 训练步（p72–73）：取一题 → 连同**格式要求**交给模型 → 模型生成输出 → 自动验证：① 是否遵循请求的格式；② 是否得到正确解。模型响应用在**两个可验证维度**上打分：**format（是否用对标签）** 与 **accuracy（答案是否正确）**；**合并后的 reward 信号**用于更新权重。

> [!info] 建议复习原书图表：第 74 页 - 图 2-12
> 核心结论：RLVR 训练数据就是"**题目 + 已知答案**"，奖励可以**完全机械地算出来**——这也是为什么 RLVR 最先在数学/代码这类可验证领域爆发。

![[Pasted image 20261115233618.png|557]]

- 具体奖励设计（p74–75）：

| 奖励 | 判定 | 分值 |
|---|---|---|
| **format reward** | 是否使用了正确的输出格式（如 `<answer>...</answer>` 标签） | 正确 **0.3**，否则 **0** |
| **accuracy reward** | 最终结果是否与真实结果一致 | 正确 **0.7**，否则 **0** |

> [!note] 总分设计
> 两个可验证奖励**满分合计 1.0**（0.3 + 0.7），合并成单一 reward 信号。第 3 章会看到这套方法如何用于训练 **[[DeepSeek-R1]]**——**最早的一批开放权重推理 LLM 之一**（p75）。

- **GRPO（Group Relative Policy Optimization）** 的另一个关键成分（p75–76）：不只是给单个响应打分，而是**在每个训练步用保证多样性的 temperature 设置，为同一个 prompt 生成一个"组"的响应**；奖励**相对于该组**计算，**强化得分高于其他成员的响应**——名字里的 **"group"** 正是指这个比较式做法。

> [!info] 建议复习原书图表：第 76 页 - 图 2-13
> 核心结论：图中 **group size = 5**：对同一 prompt 生成 5 个答案、各自打分、**按组内相对分数更新模型**；GRPO 因此**不需要额外的 critic/value 网络**来估计基线（用组均值做基线）。

![[Pasted image 20261115234013.png|540]]
##### The Transformer Architecture（p76）

> [!abstract] 本节主线
> 看完输入输出与训练流程后，打开训练好的模型看内部机制。**自 2020 年前后起，LLM  predominantly 是构建在 [[Transformer]] decoder 架构上的神经网络**（p76–77）。

**Tokenizer、Transformer blocks、LM head 三件套（p77）**

| 组件 | 职责 |
|---|---|
| **Tokenizer（[[分词]]）** | 负责把文本输入**切分成 token**。它在 LLM 训练流程的**早期**就被精心优化，以激发出训练后 LLM 所需的能力 |
| **Transformer blocks（堆叠）** | 几乎所有处理都发生在这一栈式结构内部；其产出是一个**包含"下一个 token 应该是什么"信息的向量** |
| **LM head（language modeling head）** | 接收该向量，做一个**简单计算**，为词表中的**每个 token** 输出一个**概率分数** |

> [!info] 建议复习原书图表：第 77 页 - 图 2-14
> 核心结论：**Transformer LLM 的三大组件 = tokenizer + Transformer block 栈 + LM head**；这一划分是后面所有"优化"讨论的坐标体系。

![[Pasted image 20261115234029.png|532]]
- Tokenizer 的调优要点（p77）：对**用于驱动智能体的** LLM，仔细调优包括——支持**生成软件代码**、支持**打算使用的各种语言**、以及加入**特殊 token**（如 `<|start|>`）用于指定的数据格式。
- **绝大多数智能体开发者直接使用模型提供方准备好的 tokenizer**（p77）。

> [!info] 建议复习原书图表：第 78 页 - 图 2-15
> 核心结论：tokenizer 有**固定大小的词表**（图中示例为 **50,000** 个 token），且模型有**同样数量的向量嵌入（embeddings）——每个 token 一个**；这些嵌入向量是**模型用来计算语言、处理输入的数值表示**（p77–78）。

![[Pasted image 20261117134006.png|499]]

- LM head 之后（p78）：得到的向量送入 LM head 解释，产出**词表上每个 token 的概率分数**；该分数由模型在训练阶段学到的一切决定，**高概率 token 就是最可能出现为补全的 token**。

> [!info] 建议复习原书图表：第 79 页 - 图 2-16
> 核心结论：**LM head 把最终表征转换成整个词表上的概率分布**——这是"模型内部连续向量"与"我们能看到的离散文本"之间唯一的接口。

![[Pasted image 20261117134140.png|497]]

**[[解码策略]] 与 temperature（p79）**

- 下一步自然是**依据这些概率挑出输出 token**。选最高概率 token 是一种做法，但**常有充分理由选别的 token**；从概率分布中挑 token 的方法称为 **decoding strategy**（p79）。
- temperature（p79）：

| temperature | 行为 |
|---|---|
| **0** | **总是**选择概率最高的那一个 token（greedy，确定性） |
| **升高** | 允许 **sampling（采样）**：从分布中抽取，**高概率 token 被抽中的机会更大**（但低概率 token 也有机会） |

> [!info] 建议复习原书图表：第 80 页 - 图 2-17
> 核心结论：**temperature 调的是概率分布的"锐度"**——温度越高，低概率 token 被选中的机会越大；这解释了同一 prompt 多次运行结果不同（stochastic），也正是第 1 章 reliability 问题的根源之一。

![[Pasted image 20261117134218.png|463]]

**穿过 Transformer blocks（p80）**

- **forward pass（前向传播）**（p80）：神经网络在一次前向中处理输入并产出输出，计算**顺序流经各层**。Transformer blocks 正是如此：第一个 block 开始处理 → 把结果传给下一个 → …… → 最后一个 block 把结果交给 LM head → 进入解码。

> [!info] 建议复习原书图表：第 81 页 - 图 2-18
> 核心结论：**每个输入 token 各自沿一条"轨道（track）"并行穿过整个 block 栈**，每个位置都产出自己的输出向量；但**只有最后一个 token 的输出被用于预测下一个 token**（p81）。

![[Pasted image 20261117134344.png|505]]

- **context size（上下文长度）**（p81）：模型支持的"轨道数"就是它的 **context size**。上下文长度 **100,000** 的模型，同时只能有这么多 token 流过，**通常也就把输入输出容量限制在这个规模**。

> [!info] 建议复习原书图表：第 83 页 - 图 2-19
> 核心结论：**只有最后一条轨道的 processing flow 被用于生成下一个 token**，但该计算**受到前面所有 token 上所做处理的共同影响**——这就是"上下文"真正的含义。

![[Pasted image 20261117134421.png|531]]

> [!note] 对智能体开发者的两个关键架构属性（p84）
> 1. **context length**：**限制了我们能往模型输入里塞多少信息**；由此催生出一整套 **[[上下文工程]]** 学科——在 Transformer 的这个架构限制内，**挑选最相关的信息**给模型（p84）。
> 2. **KV cache**：第一次前向处理完全部输入 token 后，通常会**缓存结果**，这样下一次前向只需沿**新生成的那一个 token 的轨道**处理（p84）。这叫 **prompt-caching / prefix-caching**，更技术性的叫法是 **kv-caching**。

> [!info] 建议复习原书图表：第 85 页 - 图 2-20
> 核心结论：**每一步只有一条轨道是"活跃"的，先前轨道的信息被缓存并用于这一次计算**——因此速度大幅提升、所需处理量大幅下降（p84）。

![[Pasted image 20261117134451.png|552]]

> [!tip] 工程要点（p86）
> **针对 kv-cache 做优化是智能体开发者的关键职责**，直接决定智能体的**速度与成本**。第 10 章会讲软件工程智能体开发者用来优化该缓存的策略，以降低延迟、改善经济性。

**Inside the Transformer block（p86）**

- 第一个 block 接收输入文本各 token 对应的**嵌入向量**，做一些处理后把结果（**同样数量、同样大小的向量**）交给下一个 block，逐块进行直到栈中最后一块（p86）。

> [!info] 建议复习原书图表：第 87 页 - 图 2-21
> 核心结论：**嵌入以固定大小的向量流经整个栈，每个 block 逐步提炼表征但保持尺寸不变**——这保证了 block 可以无限堆叠。

![[Pasted image 20261117134705.png|513]]

- 一个 Transformer block 内有**两个主要组件**（p88，图 2-22）：**[[自注意力]] 层（self-attention layer）** 与 **前馈神经网络层（feed-forward neural network layer）**。书中先讲更简单的 FFNN，再回到 self-attention。

> [!info] 建议复习原书图表：第 89 页 - 图 2-22
> 核心结论：block 内的分工是 **self-attention 负责"收集上下文"，FFNN 负责"处理表征"**——一个管"看哪儿"，一个管"想什么"。

![[Pasted image 20261117134837.png|478]]

**block 之一：feed-forward neural network（p89）**

- 虽然 FFNN 在架构上位于 self-attention **之后**，但它更简单（p89–90）。这一层是**预测下一个 token 的主力（does the heavy lifting）**，因为训练过程塑造了它预测训练数据集中所编码模式的能力（p90）。
- 例子（p90）：在海量 web 数据上训练后，给它 "The Shawshank"，它能预测下一个词是 **"Redemption"**——因为这部 1994 年的电影是该 token 序列最常见的出现。

> [!info] 建议复习原书图表：第 90 页 - 图 2-23
> 核心结论：这个（过度简化的）例子暗示 **FFNN 层存储了训练中学到的事实性关联**——它更像一张"压缩的知识查表"，但不具备消歧能力。

- 稠密模型（p91，图 2-24）：原始 Transformer 与写作时大多数 LLM 中，FFNN 是**一个大网络**；训练过程**剪裁并调整其连接**，以编码语言中的模式。

- 注意（p91）：到这一层我们已经不再讨论某种**人类语言**——模型支持**多种人类语言、多种编程语言**，以及**定义工具调用、多轮对话、（第 3 章会讲的）推理模式**所需的模式。

> [!info] 建议复习原书图表：第 91 页 - 图 2-24
> 核心结论：**稠密（dense）模型的 FFNN 先把 token 表征升维到更大的 hidden dimension，再压缩回来**；这个"升维—压缩"是参数量的主要来源。

![[Pasted image 20261117134947.png]]

- 近年趋势（p91）：从**单一大网络**转向**大量更小、更专门化的网络**，即 **[[混合专家MoE]]（mixture-of-experts, MoE）**；本节先提一句，因为**选型时你会遇到 dense 与 MoE 的抉择，尤其在开源模型中**。

> [!info] 建议复习原书图表：第 92 页 - 图 2-25
> 核心结论：图中是一个含 **4 个 sublayer（每个叫一个 expert）** 的基础 MoE FFNN，前面有一个 **router** 检查输入 token 并决定由哪个（或哪一组）expert 处理该 token（p91）。

![[Pasted image 20261117135210.png|489]]

**block 之二：self-attention 概览（p92）**

- 动机（p92）：语言把大量信息编码在**词序**与**词的使用上下文**中。像 **bank** 既可能是金融机构，也可能是河岸——**只有看它所处的上下文才能知道**。**self-attention 层让 Transformer 做出这种区分**。
- 例子（p92）：输入句子 "The dog chased the llama because it."——在处理 **it** 这条轨道时，模型需要知道 it 指的是 dog 还是 llama；self-attention 正是被调校来解决这类问题的。

> [!info] 建议复习原书图表：第 93 页 - 图 2-26
> 核心结论：处理 "it"（红轨道）时，模型**回看 "llama"（橙色弧线）**以消解指代歧义——**这是 FFNN 单独做不到的**；注意力提供的是"从其他位置取上下文"的通道。

![[Pasted image 20261117135253.png|504]]

- 高层直觉（p93）：它**关注序列中最相关的先前 token**，这种"相关性"是从训练过程中学到的。图 2-27（p94）展示最基本形式：**当前正在处理的 token（红）+ 四个先前 token**，self-attention 用最相关先前 token 的信息**丰富**输入向量所编码的信息。

> [!info] 建议复习原书图表：第 94 页 - 图 2-27
> 核心结论：图中是**当前处理 token（红）+ 四个先前 token**；self-attention 用**最相关的前序位置**的信息去**丰富**当前输入向量——注意"最相关"是**训练学出来的**，不是规则写死的。

![[Pasted image 20261117135314.png]]

> [!info] 建议复习原书图表：第 95 页 - 图 2-28
> 核心结论：**self-attention 分两步**：① **相关性打分（relevance scoring）**——决定对每个先前位置投入多少注意力；② **信息合并（combining information）**——按相关性分数把那些位置的表征**按比例混合**进当前 token 的输出向量。

> [!note] 为什么值得优化（p95）
> self-attention 是 Transformer 中**最耗费资源的操作之一**，因此**最常被作为改进目标**。这也是 Part 2 整节的动机：讲清 attention 怎么算，以及更新更高效的 attention 形式。

#### 2.2 Part 2: A Deeper Dive Into Large Language Models（p95）

> [!abstract] 本节主线
> 换挡进入**更深入的一组 LLM 概念**：在第一部分（架构与训练）的基础上，细看 **[[自注意力]] 的具体计算**、它的若干**高效变体**，以及 **[[混合专家MoE]] 模型**（p96）。

##### How Self-Attention Works（p96）

- 回顾（p96）：self-attention 让模型**关注先前 token**，从而丰富当前正在处理的 token 的表征（图 2-29）。进入注意力计算的是一组向量：**当前位置的向量 + 先前位置的向量**（p96）。

> [!info] 建议复习原书图表：第 96 页 - 图 2-29
> 核心结论：注意力的输入是"**当前 token 向量（粉） + 前序 token 向量**"，输出是**为当前位置产出的、融入了序列其余部分上下文的富化向量**。

![[Pasted image 20261119081050.png|598]]

- **三个投影矩阵（p96）**：训练好的模型依靠训练产生的**三个 projection matrices** 来正确注意；把输入向量分别乘以这三个矩阵，得到 **queries（Q）、keys（K）、values（V）** 三个矩阵（p96）。

> [!info] 建议复习原书图表：第 97 页 - 图 2-30
> 核心结论：在一个 attention head 内部，**当前位置与前序位置的输入向量分别乘以三个可学习的投影矩阵，得到 Q / K / V**——注意力的"可训练参数"就这三个矩阵。

![[Pasted image 20261119081124.png|437]]

**第 1 步：相关性打分（relevance scoring）（p97）**

- 把**当前正在处理的 token 的 query 向量** 与**所有输入 token 的 key 向量**相乘，得到每个向量的一个相关性分数（p97）。

> [!info] 建议复习原书图表：第 98 页 - 图 2-31
> 核心结论：**score = q_current · k_i**，即"当前要问什么"与"每个位置能提供什么"的匹配度；这一步是**每对 token 都要算的**，因此复杂度随序列长度平方增长。

![[Pasted image 20261119081420.png|485]]

**第 2 步：信息合并（combining information）（p98）**

- 决定相关性值之后，按相关程度**加权**合并这些 token 的信息，融进当前正在处理 token 的向量（p98）。

> [!info] 建议复习原书图表：第 99 页 - 图 2-32
> 核心结论：**output = Σ (score_i × v_i)**——把每个 token 的 value 向量乘以其相关性分数后**求和**，得到当前位置的富化输出向量；该向量即 self-attention 层的输出（p99）。


![[Pasted image 20261119081453.png|460]]

**公式形式（p99–100）**

$$\text{Attention}(Q,K,V)=\text{softmax}\left(\frac{QK^{T}}{\sqrt{d_k}}\right)V$$

- 其中 $d_k$ 为 key 向量维度；除以 $\sqrt{d_k}$ 是为了**防止点积过大把 softmax 推入梯度极小的饱和区**。

> [!info] 建议复习原书图表：第 100 页 - 图 2-33
> 核心结论：这张图把流程写成文献中常见的形式——**当前与先前 token 投影成 Q/K/V，QK 乘积经 $\sqrt{d_k}$ 缩放并过 softmax 得到相关性分数，再乘 V 得到该位置的 attention 输出**；它只是图 2-31/2-32 两步的公式化重述。
> 注意：按此方式算完 attention 之后**还有最后一个操作**（即进入下一节的内容，p100）。

![[Pasted image 20261119081544.png|467]]
##### KV-Caching Revisited（p101）

- 到目前为止描述的是 Transformer 论文中 self-attention 的主要组件，常被称为 **"vanilla attention"**（p100–101）。
- **问题（p101）**：这种早期形式如果朴素地用于文本生成，会**为每个生成的 attention score 重复计算大量 K 与 V 权重**——**每一步都要为整个序列重新计算 attention**，尽管先前 token 的 K、V 已经算过了。
- 书中例子（p101）：模型正在处理 "My" 和 "name" 的 attention score；常规 attention 会在**每个后续步骤**重新计算 K 与 V 向量，尽管它们此前已算过。

> [!info] 建议复习原书图表：第 101 页 - 图 2-34
> 核心结论：**vanilla attention 在每个生成步重算所有先前 token 的 K/V，造成大量冗余计算**——这是推理变慢（尤其长上下文）的根本原因。

![[Pasted image 20261119082318.png|501]]

> [!info] 建议复习原书图表：第 102 页 - 图 2-35
> 核心结论：**KV cache 复用先前步骤的 K/V，只处理新 token 的 query**；关键细节——**Q 向量不需要缓存 **Q（Query）只负责当前 Token 向过去的 Token 查询信息。过去 Token 的 Q 不会再被后续 Token 使用，因此不需要缓存。K（Key）和 V（Value）则会被后续每一个 Token 重复使用，所以需要缓存。****，因为后续迭代中**只需要最新 token 的 query 向量**来计算 self-attention（p101–102）。



> [!warning] 权衡（p102）
> KV cache 能让推理**快得多**，但如果**缓存所有 KV 值**，就需要**显著更多的显存**。因此出现了**多种不同形式的 attention** 试图减少所需计算，从而**减少需要维护的 KV cache**。

##### More Efficient Self-Attention（p102）

- 已有多种 attention 变体来缓解 KV cache 的显存问题并优化计算，流行技术包括 **Grouped-Query Attention（GQA）** 与 **FlashAttention**（Footnote 1：Dao et al. 2022, "FlashAttention: Fast and Memory-efficient Exact Attention with IO-Awareness", NIPS'22）。
- 更近期，**DeepSeek** 引入了两种在注意力计算效率上表现出巨大改进的注意力机制：**Multi-head Latent Attention（MLA）** 与 **DeepSeek Sparse Attention（DSA）**（p102）。

**[[MLA]] Multi-head Latent Attention（p102）**

- 出处（p102–103）：首次用于 **DeepSeek-V2**，并由 **[[DeepSeek-R1]]** 推广（Shao et al. 2024, arXiv 2405.04434；Guo et al. 2025, *Nature* 645: 633–638）。
- 基线：MLA 是 **Multi-head Attention（MHA）** 的变体——MHA 为**每个 attention head 维护独立的 Q、K、V 投影矩阵**，每个 head 产出不同的 Q、K、V 矩阵（p103）。
- 核心手段（p103）：**对 keys 与 values 做低秩联合压缩（low-rank joint compression）** 以在推理时减小 KV cache：把 K 与 V 压缩进一个**更小的 latent 表示**，**缓存这个 latent 而不是完整的 K 和 V**。实践中该压缩缓存**常与量化（quantization，降低存储值的数值精度）结合**以获得额外显存节省。
- 流程（p103）：

| 步骤 | 说明 |
|---|---|
| ① 压缩 | 把输入嵌入压缩成**更低维**表示：**latent Q** 与 **latent KV**；它们显著小于完整的 Q 与 KV，因此**缓存 latent KV 而非完整 K/V** |
| ② 位置信息 | **RoPE（Rotary Position Embedding）施加在 latent Q 的一个解耦组件上**（因为 **latent Q 每步都会重算**）。**RoPE 不施加在 latent K 本身**——否则缓存的 K 每步都要重算，就**破坏了缓存的收益**；因此位置信息改由一个**独立的小 key 承载** |
| ③ 分头 | Q、K、V 表征**跨多个 attention head 切分**，与标准 MHA 一样 |
| ④ 合并 | **内容组件与位置组件被拼接（concatenate）**，再送入标准 Multi-head Attention |

> [!info] 建议复习原书图表：第 103 页 - 图 2-36
> 核心结论：**MLA = MHA + 压缩后的 KV cache（latent KV）**；压缩大幅缩小 KV cache 并显著加速推理，而且**比 GQA 等此前方法更高效**（p104）。

> [!info] 建议复习原书图表：第 105 页 - 图 2-37
> 核心结论：**四种 attention 的对比**——**MHA** 用完整 K/V；**GQA 与 MQA** 通过在 query head 间**共享 K 与 V** 直接缩减 KV，**但往往精度更差**；**MLA** 则缓存**压缩后的 latent KV**。复习时记住：GQA/MQA 是"共享"，MLA 是"压缩"，路线不同。

![[Pasted image 20261119082852.png|528]]

**[[DSA]] DeepSeek Sparse Attention（p105）**

- 出处（p106）：让 MLA 更高效的下一步，首次引入于 **DeepSeek-V3.2**（Liu et al. 2025, arXiv 2512.02556）。
- 定位（p106）：DSA **实例化在 MLA 之下（instantiated under MLA）**，是一个**额外模块**，用于**更高效地选择要关注哪些 token**。
- 两个主要组件（p106）：

| 组件 | 作用 |
|---|---|
| **Lightning Indexer（闪电索引器）** | 判断**每个先前 token 与当前 query 的相关程度**。它使用**都施加过 RoPE 的 Q/K 值**，并接收一个**标量权重参数 `w`**，帮助它更好地决定为完整 attention 机制选哪些 token |
| **Top-K Selector** | 接收 indexer 输出的分数，**只取出与 Top-K 索引分数对应的 KV 条目** |

- 结果（p106）：attention 输出由 **query token + 一个 KV 条目子集** 计算得出。

> [!info] 建议复习原书图表：第 107 页 - 图 2-38
> 核心结论：**Lightning Indexer + Top-K Selector 把需要关注的 token 数压到 K**；论文中作者选取 **K = 2,048 个 token**，**大幅减少了注意力计算量**（p107）。

> [!note] 一个容易忽略的细节（p107–108）
> 由于底层用的是 **MLA**，KV-cache 的压缩已经带来显著显存收益；而在构造 MLA 时，**核心 attention 机制用的不是 MHA 而是 MQA**。作者给出的理由是**优化计算效率**——**MQA 使用的 key 与 value 比 MHA 更少**。

##### Mixture of Experts（p108）

> [!abstract] 本节主线
> MoE 正成为构建更高效 LLM 的主流技术：用**若干子模型（"experts"）** 提升 LLM 的质量与效率（p108）。

- 两个主要组件（p108）：

| 组件 | 说明 |
|---|---|
| **Experts** | LLM 中**每一个前馈神经网络**被替换为**一组 "experts"** |
| **Router / gate network** | 决定**哪些 token 被送到哪些 expert** |

**Dense vs Sparse（p108）**

> [!info] 建议复习原书图表：第 109 页 - 图 2-39
> 核心结论：典型的 Transformer LLM 中 **self-attention 后接一个 FFNN**，因为**所有东西都被激活**，所以称为 **dense model**（p108）。

- **sparse model**（p108–109）：相反，可能部署**若干个前馈神经网络**。它们通常**比常规网络更小**，但**合起来往往更大**。稀疏模型中的每个 FFNN 通常被称为 **"expert"**，因为在训练过程中**每个 expert 学到不同的信息**，并可能**专门化处理某些 token**。
- 例子（p109）：一个 expert 处理数字，另一个处理动词。

> [!warning] 原文明确的不确定性（p109）
> **目前仍不完全清楚这些 expert 到底学了什么**。有研究（Zoph et al. 2022, "ST-MoE", arXiv 2202.08906）提示它们**专门化于细粒度信息（如"动词 vs 数字"），而不是各自学一个完全不同的领域**。记住这是**研究提示**，不是定论。

> [!info] 建议复习原书图表：第 110 页 - 图 2-40
> 核心结论：左（dense）**一个网络应用于所有 token**；右（sparse）**不同 token 被路由到不同 expert**；但注意——**如果所有 expert 都被用到，就没有任何效率收益**（p109）。

- **Router（p109）**：为了在推理时**只选一个 expert 子集**，使用 **router**（也叫 **gate network**）——一个**小型前馈神经网络**，被训练来为给定 token 选择一个 expert。**router + experts 共同构成 MoE 层**（图 2-41）。
- **router 可以说是最重要的组件**（p109），因为 expert 本身不过是些小型 FFNN。

> [!info] 建议复习原书图表：第 111 页 - 图 2-41
> 核心结论：**MoE 层用 router 给 expert 打分，把每个 token 导向一个小的激活子集，其余 expert 保持非激活**——这正是"稀疏"的含义。

**Router 怎么选（p111）**

- router 作为神经网络有自己的**权重矩阵**，用它乘输入 token 嵌入；对输出施加 **softmax** 得到**每个 expert 上的概率分布**（p111）。该分布给出"**给定输入 token，某个 expert 被选中的可能性**"（p111–112）。

> [!info] 建议复习原书图表：第 112 页 - 图 2-42
> 核心结论：**router 内部就是"小网络 + softmax"**——把 token 表征映射为 expert 上的概率分布；MoE 的可训练决策全部集中在这一层。

**[[负载均衡]]（p113）**

- 问题（p113）：可以选择任意数量的 expert，但**训练与推理时通常选定固定数量**。选择多个 expert 时，需要**平衡每个 expert 被训练的量**——如果**总是选中同一组 expert**，则**其他所有 expert 训练不足（undertrained）**。
- 两种常用技术（p113）：**expert capacity** 与 **auxiliary loss**。

| 技术 | 机制 |
|---|---|
| **Expert capacity（[[专家容量]]）** | 给 MoE 层中的每个 expert **一个能处理的 token 数上限**，让 token 分布得更均匀。当某 expert **达到容量**后，**后续路由到它的每个 token 会被送往得分次高的 expert**（p113） |
| **Auxiliary loss（辅助损失）** | 不限制 expert，而是**调整 router** 以校正概率不平衡。简单做法是**在 router 产出概率前加入高斯噪声（Gaussian noise）**，使分布轻微变化，从而**偶尔（偶然地）选到不同的 expert**；更高级的做法是 **auxiliary loss**——加到 router 上的损失函数，**奖励它均匀分配 expert**，或**在总是选中同一个 expert 时惩罚它**（p114） |

> [!info] 建议复习原书图表：第 114 页 - 图 2-43
> 核心结论：**expert capacity 是一个"溢出转投"机制**——达到上限的 expert 不再接收新 token，溢出 token 转投次高得分 expert；这是硬性、可预测的均衡手段，与 auxiliary loss 的软性校正互补。

**MoE 的收益与参数语义（p114）**

- **主要收益在计算量**（p114）：使用 MoE **不会让模型变小**，但因为**任一时刻只有少数 expert 被激活**，它**跑得快得多**（p114–115）。

> [!info] 建议复习原书图表：第 117 页 - 图 2-44
> 核心结论：**MoE 模型的所有参数都必须加载进显存，称为 sparse parameters（稀疏参数）；而 active parameters（激活参数）是仅在推理时被激活的那些**。二者的差值就是 MoE 的"效率来源"，也是它的"显存代价"。

- 命名惯例（p117）：近期模型多用 MoE 层，如 **OpenAI 的 GPT-OSS** 与 **NVIDIA 的 Nemotron 3**。你常会看到 **Qwen3-30B-A3B** 这类名字**把稀疏参数量（300 亿）与激活参数量（30 亿）写进模型名**：**需要加载 300 亿参数进显存，但只用到 30 亿**，因此推理快得多（p117）。
- **[[DeepSeek-R1]] 的 MoE**（p117）：**256 个 expert，其中 8 个总是被选中**；此外还有**一个 shared expert 绕过 router**——它**总是被选中**，往往有助于模型**把通用知识分流到该 expert，而把更专门化的知识分给其他所有 expert**。

> [!info] 建议复习原书图表：第 119 页 - 图 2-45
> 核心结论：**DeepSeek-R1 每层 256 个 expert、每 token 由 router 选 8 个**，外加**一个绕过 router、始终激活的 shared expert**；shared expert 是"通用知识兜底"的设计。

**Table 2-1：开源权重 LLM 的 MoE 实现（p119–120）**

> [!info] 建议复习原书图表：第 119 页 - 表 2-1
> 核心结论：**开源权重 LLM 的 MoE 配置差异极大**（expert 数从 8 到 512、激活数从 1 到 10），而**"稀疏参数 / 激活参数"之比**才是选型时判断**显存占用 vs 推理速度**的关键指标。

| Model | Sparse parameters (B) | Active parameters (B) | Number of experts | Experts activated |
|---|---|---|---|---|
| Mistral 7x8B | 46.7 | 12.8 | 8 | 4 |
| [[DeepSeek-R1]] | 671 | 37 | 256 | 8 |
| Llama 4 Maverick | 400 | 17 | 128 | 1 |
| Qwen3 235B-A22B | 235 | 22 | 128 | 8 |
| Kimi-K2 | 1,000 | 32 | 384 | 8 |
| GPT-OSS 120B | 120 | 5.1 | 128 | 4 |
| GPT-OSS 20B | 20 | 3.6 | 32 | 4 |
| GLM 4.5 | 335 | 12 | 160 | 8 |
| Qwen3 Next | 80 | 3 | 512 | 10 |
| Mistral Large 3 | 671 | 41 | 128 | 4 |
| Nemotron-3-Nano-30B-A3B | 31.6 | 3.6 | 128 | 6 |

> [!warning] 语料提示：表 2-1 的两处可疑之处（复习时核对原书）
> 1. 语料中表头末列被截断为 **`Sh ex`**（应为 **Shared expert** 之类，即"是否有共享 expert / 共享 expert 数量"），且**该列在语料中没有可辨识的取值行**——本表按语料如实只列出四列。
> 2. **"Mistral Large 3" 行在语料中为 671 / 41 / 128 / 4**，其中稀疏参数 671 与 DeepSeek-R1 完全相同，疑似 OCR 串行或掉列。**不要据此记忆**，请核对原书第 119–120 页的表 2-1。

> [!note] 从这张表能读出的规律
> - **激活比例普遍很低**：GPT-OSS 120B 仅激活 5.1/120 ≈ **4.3%**；Qwen3 Next 为 3/80 ≈ **3.75%**；Llama 4 Maverick 甚至 **每 token 只激活 1 个 expert**（400 → 17）。
> - **expert 数量增长**是近年趋势：从 8（Mistral 7x8B）→ 256（DeepSeek-R1）→ 384（Kimi-K2）→ **512（Qwen3 Next）**。
> - **总参数 ≠ 推理成本**：选型时看 **active parameters** 估速度/算力，看 **sparse parameters** 估显存。

#### 2.3 Summary（p120）

> [!warning] 语料页码提示
> TOC 把第 2 章 Summary 标注在 **p120**；语料中 "Summary" 标题出现在 **p119 页标记之后**（图 2-45 与表 2-1 跨页排版），且小结正文延续到 p120–121。此处按 TOC 标注为 p120。

**Part 1 小结（p119–120）**

- 从**智能体开发者**视角看 LLM：语言模型**消费并产出 token**，而**建立在这些 token 之上的格式**——**system prompt、多轮对话、工具调用**——才是让语言模型充当智能体推理核心的东西（p120）。
- 训练两阶段：**预训练（下一 token 预测）→ base model；post-training（SFT + RL）** 把 base model 塑造成**遵循指令、且生成符合人类偏好响应**的模型（p120）。**RLVR 与 GRPO** 用**格式与正确性**等可验证信号把模型推向可靠行为（p120）。
- 打开 Transformer：token 流经 **block 栈**，每块含 **self-attention 层 + FFNN**，最后 **LM head** 把最终表征转成**下一 token 概率分布**（p120）。
- **两个要带进后续章节的架构属性**（p120）：
  1. **context length** —— 限制我们能往模型输入里塞多少信息；
  2. **KV cache** —— 决定我们构建的每个智能体的**经济性与延迟**。

**Part 2 小结（p120）**

- self-attention 的实际计算：由**三个投影矩阵**产出 **queries / keys / values**，注意力操作由**相关性打分 + 信息合并**两步构成（p120）。
- 为应对显存与算力成本，self-attention 的演进链（p120–121）：
  - **KV cache** —— 避免冗余重算；
  - **GQA / MQA** —— 通过**跨 head 共享 K 与 V** 缩小 cache；
  - **DeepSeek MLA** —— 换一条路：**缓存低秩压缩表示**，需要时再投影回去；
  - **DeepSeek DSA** —— 加 **Lightning Indexer + Top-K Selector**，**只关注最相关的 token 而非整个序列**。
- MoE 架构（p121）：用 **router + 一组更小的 expert 网络** 替换稠密 FFN，导致**总参数量与激活参数量可能相差一个数量级**——这个区别在**选型部署**时很关键。
- 下一章（p121）：转向 **[[推理模型]]**——通过在给出答案前**生成长链思考**，重塑了智能体能做什么。

**第 2 章参考文献（p121，复习时可按图索骥）**

| 主题 | 文献 |
|---|---|
| FlashAttention | Dao, Tri et al. 2022. NIPS'22, 1189: 16344–16359 |
| DeepSeek-V2（MLA 首次使用） | Shao, Zhihong et al. 2024. arXiv 2405.04434 |
| DeepSeek-R1 | Guo, Daya et al. 2025. *Nature* 645: 633–638. doi:10.1038/s41586-025-09422-z |
| DeepSeek-V3.2（DSA） | Liu, Aixin et al. 2025. arXiv 2512.02556 |
| ST-MoE（expert 专门化研究） | Zoph, Barret et al. 2022. arXiv 2202.08906 |
| GShard（expert capacity） | Lepikhin, Dmitry et al. 2020. ICLR, poster |
| Sparsely-Gated MoE（auxiliary loss） | Shazeer, Noam et al. 2017. ICLR, poster |
| Qwen3 Technical Report | Yang, An et al. 2025. arXiv 2505.09388 |

#### 复习检查清单：第2章

- [ ] 1. 第 2 章为什么被拆成 Part 1 / Part 2 两部分？各自的目标读者与"读完可以去哪"分别是什么？
- [ ] 2. 用 web search 智能体的 4 步例子复述"用户 → 工具 → 环境 → 观测 → 回答"的闭环；第 3 步中是谁在判断"信息够了"？
- [ ] 3. token 可以是哪四类东西？"flamingos" 被切成哪两个 token？
- [ ] 4. 自回归模型的定义是什么？图 2-4 的两步分别生成了什么？
- [ ] 5. base language model 与 post-training 后的模型差在哪？"增强（augmentation）"和 "post-training" 分别作用在什么层次？
- [ ] 6. system prompt 为什么被称为 privileged input？它为什么能在不触碰模型的情况下定制行为？
- [ ] 7. 书中 Fig 2-5 使用的简化格式模仿的是哪个真实格式、用于哪个模型、该模型发布于哪一年？
- [ ] 8. 工具调用在文本层是如何发生的？"agentic software wrapper" 负责什么？可用函数通常在哪里声明？
- [ ] 9. TinyAgent 为什么同时选 Gemma 3 12B 与 Gemma 4 E4B？各自规模与能力差异是什么？
- [ ] 10. OpenAI 兼容 endpoint 的四个字段是什么？Ollama 的默认本地地址是什么？还有哪些替代推理引擎？
- [ ] 11. 写出拉取两个模型的 `ollama` 命令。
- [ ] 12. `messages` 结构解决了什么问题？为什么不用手工查每个模型的 prompt template？
- [ ] 13. 书中为什么**故意**先不用 `reasoning` 与 `tool_calls` 字段？给出两条理由。
- [ ] 14. `LLM.generate()` 在 `think=False` 时会发送哪个字段、什么值？
- [ ] 15. `Response` dataclass 有哪四个字段？`metadata` 里记录哪三个键？
- [ ] 16. `Step` 比 `Response` 多出的两个字段是什么？`Trajectory.add()` 如何判断该记 action+observation 还是 answer？
- [ ] 17. 第 2 章结束后 `agent.run("What is 2 + 2?")` 的 trajectory 输出是什么？`prompt_tokens` / `completion_tokens` 各是多少？
- [ ] 18. 第 2 章的 TinyAgent **有没有**自主性？自主性在哪一章加入？
- [ ] 19. `DiffViewer` 与 `TrajectoryViewer` 分别用于什么？
- [ ] 20. 预训练的损失函数任务是什么？语料来源有哪几类？训练样本是如何从文本构造的？
- [ ] 21. SFT 与预训练在更新规则上的**唯一关键差别**是什么？"instruction-tuning" 是哪个阶段的别名？
- [ ] 22. SFT 为什么"必要但不充分"？哪一步补足它？
- [ ] 23. RLHF 的一个训练样本长什么样？优化目标是什么（提高/降低什么概率）？
- [ ] 24. RLHF 与 RLVR 的核心差别是什么？举出 RLVR 的两个可自动化验证维度。
- [ ] 25. 书中数学例子的 format reward 与 accuracy reward 各是多少分？要求的输出格式长什么样？
- [ ] 26. GRPO 中的 "group" 指什么？为什么要用一个组而不是单个响应？图 2-13 的 group size 是多少？
- [ ] 27. Transformer decoder 的三大组件是什么？LM head 的输入输出分别是什么？
- [ ] 28. 面向智能体的 tokenizer 调优要注意哪三点？词表规模示例是多少？嵌入与词表是什么数量关系？
- [ ] 29. temperature = 0 时是什么解码行为？升高 temperature 会怎样？这与第 1 章的 reliability 问题有什么关系？
- [ ] 30. 什么是 context size？100,000 上下文意味着什么限制？为什么由此催生了 [[上下文工程]]？
- [ ] 31. kv-caching（也叫 prompt-caching / prefix-caching）省掉了什么？为什么 Q 不需要缓存？
- [ ] 32. 为什么优化 kv-cache 是智能体开发者的关键职责？第几章会讲具体优化策略？
- [ ] 33. Transformer block 内的两个组件各自负责什么？"看哪儿 / 想什么"分别对应谁？
- [ ] 34. FFNN 为什么是"预测下一个 token 的主力"？"The Shawshank → Redemption" 说明了什么、又**不能**说明什么？
- [ ] 35. 稠密 FFN 的"升维—压缩"结构与 MoE 的"router + experts"结构，在参数量与计算量上的差别是什么？
- [ ] 36. self-attention 要解决什么歧义问题？"The dog chased the llama because it" 中 it 指向谁、靠什么机制解决？
- [ ] 37. 写出注意力公式，并说明除以 $\sqrt{d_k}$ 的作用。
- [ ] 38. self-attention 的两个步骤分别叫什么、各做什么？
- [ ] 39. vanilla attention 的冗余在哪里？KV cache 如何解决？代价是什么？
- [ ] 40. MHA / GQA / MQA / MLA 四种 attention 在 KV 上的策略分别是什么？GQA 与 MQA 的缺点是什么？
- [ ] 41. MLA 为什么**不**把 RoPE 施加在 latent K 上？位置信息改由什么承载？
- [ ] 42. DSA 的两个组件是什么？论文中选取的 K 是多少？DSA 建立在什么之上、其核心 attention 用的是 MHA 还是 MQA？
- [ ] 43. MoE 的两个组件是什么？为什么 router 是"最重要的组件"？router 内部如何产生 expert 概率分布？
- [ ] 44. 负载均衡的两种技术是什么？expert capacity 溢出时 token 会怎样？
- [ ] 45. sparse parameters 与 active parameters 的区别是什么？`Qwen3-30B-A3B` 这个名字告诉你什么？
- [ ] 46. DeepSeek-R1 有多少 expert、每 token 选几个？shared expert 的作用是什么？
- [ ] 47. 从表 2-1 说出至少三个模型的"稀疏参数 / 激活参数 / expert 数 / 激活数"，并指出该表在语料中的两处可疑之处。

### 3. Reasoning Large Language Models（p122）

> [!abstract] 全章主线
> 本章回答三个递进问题：
> ① **为什么**范式从扩展「训练时算力（[[训练时算力]]）」转向扩展「测试时算力（[[测试时算力]]）」——因为缩放定律出现边际收益递减（p122–137）；
> ② **怎么做**——扩展测试时算力的两大类方法：**search against verifiers**（对输出采样 + 用[[奖励模型]]打分选优）与 **modifying proposal distribution**（训练/提示模型改[[提议分布]]）（p137–173）；
> ③ **新方向**——多模态推理、高效推理、潜空间推理（p174–184）。
> 一句话定义：推理 LLM = **在给出最终答案之前，先生成一串「思考 token」（[[思维链]] trace）**，用推理期多花的算力换取准确率。

**代表性推理 LLM**：DeepSeek-R1、OpenAI GPT-5、Google Gemini（p122）。

#### 核心考点：用 Kahneman 双系统理论理解「推理 LLM vs 非推理 LLM」（p123）

| 维度 | System 1（人） | System 2（人） | 非推理 LLM | 推理 LLM |
|---|---|---|---|---|
| 速度 | 自动、快速 | 慢、需意志努力 | 快 | 慢（先生成思考 token） |
| 依据 | 直觉、习得联想 | 有意识的逻辑推理 | 训练期学到的模式 | 显式分步分析 |
| 输出 | 直接给答案 | 先推演再结论 | 直接出答案，无独立推理阶段 | 先 "think" 再 answer |
| 失败模式 | 认知偏差 | 慢、贵 | 漏掉需要多步的错误 | 推理 trace 过长 → 成本上升 |

> [!info] 建议复习原书图表：第 123 页 - 图 3-1
> 一句话概括：同一问题下，非推理 LLM 直接吐答案，推理 LLM 先输出中间思考 token 再作答；
> 核心结论是**推理与非推理的唯一结构差异就是「是否先把 chain-of-thought 显式生成出来」**，不是模型架构变了。

![[Pasted image 20261119083542.png|440]]

> [!info] 建议复习原书图表：第 124 页 - 图 3-2
> 一句话概括：Agent 用扩展推理来 plan（规划）→ act（执行每一步）→ reflect（反思结果）；
> 核心结论是**推理是 agent 自主性的前置能力，规划和反思的准确性直接取决于推理能力**。

![[Pasted image 20261119083609.png|517]]

**为什么 AI Agent 特别需要推理**（p124）：
1. 规划行为（plan out behavior）——决定采取哪些 action；
2. 主动寻找信息、使用多种工具；
3. 动态修正自己的推理；
4. 对已执行动作做反思（reflection）。
- 真实例子：Cursor、Cline 这类 AI 辅助编码环境，会让 agent 创建**专门的 Markdown 文件跟踪 plan**，必要时修订（p124）。

> [!info] 建议复习原书图表：第 125 页 - 图 3-3
> 一句话概括：推理 LLM 位于「高级规划 + 工具使用」的上游；
> 核心结论是**没有推理，reflection 这类方法论的准确率会显著下降**（第 5 章工具选择、第 6 章规划与反思都建立在本章之上）。

> [!note] 本章范围约定（p125）
> - 本章**不修改 TinyAgent**（第 3 章只演示推理行为，TinyAgent 的改动从第 4 章记忆开始）。
> - 唯一附带代码的章节是 "Search Against Verifiers"。
> - 原文惯例：术语首次出现时**拼写全称 + 括号附缩写**（如 outcome reward model (ORM)），术语表在书籍仓库。

#### The Paradigm Shift from Train-Time Compute to Test-Time Compute（p125）

> [!tip] 本节复习定位
> 这是全章的「动机」部分。要能脱口而出：**train-time compute 是什么、为什么撞墙、test-time compute 凭什么能接棒**。
> 记住两个名字：Kaplan（偏大模型）与 Chinchilla（偏大数据），以及 AlphaZero/Hex 的 Elo 平衡实验。

##### Train-Time Compute Versus Test-Time Compute（p126）

**训练时算力的三个可扩展因子**（p126，图 3-4）：
1. **Increasing the model size** —— 参数量；
2. **Increasing the dataset size** —— token 数；
3. **Increasing compute** —— FLOPs（floating point operations per second，每秒浮点运算数）。

![[Pasted image 20261119092355.png|381]]

三者合称 [[训练时算力]]（train-time compute），基本原则：**预训练资源越多 → 模型越强**。

> [!warning] 易错点：train-time compute 不只有 pre-training
> 原文明确说 train-time compute **同时覆盖 pre-training 和 post-training**（p126–127，图 3-5）。
> 在 post-training（fine-tuning）阶段你依然可以「间接增大模型规模」——**决定更新多少参数**（全参数微调 vs LoRA 之类只更新少量参数）。
> 很多人误以为「训练时算力 = 预训练」，这是错的。

![[Pasted image 20261119092556.png|504]]

| 类型                 | 投入阶段                         | 典型手段                            | 适用模型                                                              |
| ------------------ | ---------------------------- | ------------------------------- | ----------------------------------------------------------------- |
| Train-time compute | pre-training + post-training | 加参数、加数据 token、加 FLOPs、加微调可更新参数量 | 非推理 LLM 为主（图 3-6）<br><br>![[Pasted image 20261119092739.png]]<br> |
| Test-time compute  | inference（推理期）               | 生成更多「思考 token」、采样更多答案再投票        | 推理 LLM 为主                                                         |

**「token 即算力」的简化直觉**（p128）：
- 问 "What is 3 + 2?"，非推理 LLM 直接输出 "5"——**全部算力都花在这一 token 上**（图 3-7）。
![[Pasted image 20261119092809.png|475]]

![[Pasted image 20261119092907.png|468]]
- 简化模型：**1 个 token = 1 份 compute**，生成几十个 token = 几十份 compute。
- "compute" 在推理语境下 = **模型在 inference 期间执行的计算工作量**。



> [!warning] 反直觉：不是「多吐 token」就变强
> 原文明确反对（p129）：**不能随便生成大量随机 token 来提升效果**。
> 多出来的 token 必须携带**额外关系（additional relationships）和关于原问题的新想法（new thoughts）**才有效。
> 换句话说： scaling inference 的实质是**给推理 LLM 更多「思考时间」**（图 3-9），而不是注水。


![[Pasted image 20261119093001.png|531]]

![[Pasted image 20261119093109.png|553]]

> [!info] 建议复习原书图表：第 126–127 页 - 图 3-4 / 3-5 / 3-6
> 一句话概括：3-4 画出预训练三因子；3-5 说明 post-training 也能加数据与算力；3-6 画出非推理 LLM 的资源分布；
> 核心结论是**非推理 LLM 的资源几乎全压在训练侧，推理侧几乎不投入**——这正是要被颠覆的旧范式。

> [!info] 建议复习原书图表：第 128–130 页 - 图 3-7 / 3-8 / 3-9 / 3-10
> 一句话概括：3-7 非推理 LLM 只输出答案；3-8 每个 token 都要算力、越生成越多；3-9 算力投入越多性能越好；3-10 总结范式切换；
> 核心结论是**范式切换 = 把注意力从 pre-training / fine-tuning 移到 inference**（图 3-10）。

> [!note] 收尾对比（p130）
> - Train-time compute：**扩展训练期资源**（data + compute）；
> - Test-time compute：**扩展推理期资源**（compute），让模型 "think longer"。

##### Scaling Laws（p131）

**缩放定律（[[缩放定律]]）的定义**（p131）：描述模型规模（compute / dataset size / parameter count）与性能之间关系的定律，通常呈**幂律（power law）**形式。

- 幂律特征：**收益递减（diminishing returns）**——每翻一倍算力，增益比上一次翻倍更小。
- 普通坐标轴下曲线趋于平坦；**双对数（log-log）坐标轴下幂律变成直线**，便于跨数量级比较（图 3-11）。

> [!info] 建议复习原书图表：第 132 页 - 图 3-11
> 一句话概括：左图普通刻度在大数值区看不出趋势，右图 log-log 刻度呈直线；
> 核心结论是**幂律关系在 log-log 下为直线，是判断「是否仍在可 scaling 区间」的可视化工具**。

![[Pasted image 20261122080104.png|538]]

**两条最有影响力的训练时缩放定律**（p132）：

| 定律 | 论文 | 固定算力预算下的建议 | 关键判断 |
|---|---|---|---|
| Kaplan scaling laws | Kaplan et al. 2020, arXiv 2001.08361 | **继续增大模型规模**，并在不过拟合前提下用尽可能多的数据训练 | 性能随 compute/data/params 可预测提升，但收益递减 |
| Chinchilla scaling laws | Hoffmann et al. 2022, arXiv 2203.15556 | **用更小的模型 + 训练多得多的数据** | 此前的模型普遍 **undertrained（训练不足）** |

> [!warning] 易错点：两条定律的处方是相反的，不要混为一谈
> Kaplan：「固定预算 → 加模型规模」；Chinchilla：「固定预算 → 减模型规模、加数据」。
> 原文把两者并列后给出一句笼统结论「三者应同步扩展（scaled up in tandem）」（p132），
> 但**在「给定预算怎么分配」这一点上，Chinchilla 是对 Kaplan 的修正**。答题时必须分别说清，不能只背那句笼统总结。

> [!info] 建议复习原书图表：第 132 页 - 图 3-12
> 一句话概括：Kaplan 论文原图，横轴/曲线展示 compute、token 数、参数量三者关系；
> 核心结论是**compute / tokens / parameters 三者必须保持平衡，单推一个会浪费预算**。

![[Pasted image 20261122080148.png|511]]

**为什么发生范式转移**（p133）：
1. 幂律预测了收益递减，而 **2024 全年业界确实观察到了这一点**——compute、data、model size 持续增长，但增益不再线性跟随（图 3-13）。
![[Pasted image 20261122080214.png|510]]

2. 前提假设：**没有重大架构改进的情况下**才会撞墙；架构/方法创新仍可带来提升（原文明确限定）。
3. 于是研究者转向 [[测试时算力]]，认为它是继续 scaling 的优选方向。

**支持 test-time compute 的两条证据**（p133–137）：

证据一：OpenAI 的帖子（p133–134）
- 定义：train-time compute = 更多[[强化学习]]（RL）；test-time compute = 更多思考时间。
- 结论：**增加 test-time compute 对性能的影响可能与增加 train-time compute 相仿**，OpenAI 甚至暗示 test-time compute **可能 scale 得更远**。

> [!info] 建议复习原书图表：第 135 页 - 图 3-14
> 一句话概括：左图增加 train-time compute、右图增加 test-time compute，两者曲线形状相似；
> 核心结论是**测试时算力具备与训练时算力可比（甚至更优）的 scaling 潜力**。

证据二：AlphaZero 下 Hex 棋（p136–137，Jones 2021, arXiv 2104.03113）
- Hex：双人对弈棋盘游戏，在六边形格上轮流落子，抢先连通相对两边。
- AlphaZero：用**基于树的搜索**考虑可行走法的深度神经网络（自我博弈 RL，Silver et al. 2018, Science 362.6419:1140-1144）。
- 实验中：train-time compute = **增加模型参数量 + 训练更多 epoch**；test-time compute = **加深树搜索深度以考虑更多解法**。

> [!info] 建议复习原书图表：第 136 页 - 图 3-15
> 一句话概括：AlphaZero 打 Hex 时，train-time（参数/epoch）与 test-time（树搜索深度）两个维度各自可 scale；
> 核心结论是**两套算力都可以独立度量和放大，因此才能做对照实验**。

![[Pasted image 20261122080612.png|532]]

> [!info] 建议复习原书图表：第 137 页 - 图 3-16
> 一句话概括：每条虚线代表「达到某个 Elo 分数所需的最小算力」；
> 核心结论是**对固定目标 Elo，train-time 与 test-time 算力必须保持平衡——一方减少必须由另一方增加来补偿；要最强性能则两者同时增加**。

> [!note] 结论（p136–137）
> 测试时算力的缩放定律研究虽然还很不成熟，但都指向**扩展 test-time compute 有显著收益**。
> 因此在 **2024–2025 年发生范式转移**：不再只盯着 train-time compute，而是**在训练与推理之间取得平衡**（balance training with inference）。

> [!warning] 术语纠偏：test-time compute ≠ 只能「想更久」
> 原文 NOTE（p137）明确：**test-time compute 指的是扩展推理所花的时间与算力，不只是延长思考**。
> 替代路径：**生成许多不同答案并对最佳答案投票**——通过「多造答案」同样能 scale 推理时间，并能 **stabilize（稳定）并提升输出**。
> 这句话是后面 self-consistency / best-of-N 的伏笔，务必记住。

#### Categories of Test-Time Compute（p137）

**两大类划分**（p137–138，原文给出本章贯穿使用的分类）：

| 类别 | 手段 | 关注点 | 是否用 RM | 典型实现 |
|---|---|---|---|---|
| **Search against verifiers**（对验证器搜索） | 采样多个答案 / 推理 trace，再用 [[奖励模型]]（RM / verifier）打分选最优 | **output-focused**（面向输出） | 推理时必须用 | self-consistency（其实不用 RM）、best-of-N |
| **Modifying proposal distribution**（修改[[提议分布]]） | 训练或提示模型，使其输出更好的推理步骤 | **input-focused**（面向输入） | 训练期常用 RM 给更优 trace 打分 | SFT、RL |

> [!note] 关键定义（p138）
> - **Proposal distribution（提议分布）**= 模型的 **token 概率分布**，即「下一个 token 的候选分布」。修改它就是**改变从这个分布里采样出 token 的规则**，让模型更常产出推理型 token。
> - Search against verifiers 靠「采样生成」所以是 output-focused；modifying proposal distribution 靠「训练或提示模型」所以是 input-focused。

> [!info] 建议复习原书图表：第 139 页 - 图 3-17
> 一句话概括：左半「search against verifiers」生成多条 trace 后用奖励模型挑最优，右半「modifying proposal distribution」通常是微调模型；
> 核心结论是**两大类方法的根本分界是「改动输出选择过程」还是「改动模型本身」**。

![[Pasted image 20261122081124.png|596]]

> [!info] 建议复习原书图表：第 140 页 - 图 3-18
> 一句话概括：modifying proposal distribution（左）代表**学到的行为（learned behavior）**；search against verifiers（右）代表**生成多输出 → RM 打分 → 选最优**；
> 核心结论是**左 = learned，右 = searched，二者可以叠加使用**。

##### Reward Models（p140）

[[奖励模型]]（reward model, RM；也叫 verifier）用于**给 LLM 生成的推理 trace 和答案打分**。它可以是：
- （微调过的）**LLM** —— 用来评判推理 trace；
- **基于规则的系统** —— 例如单元测试，用来检验输出。

**两类验证器**（p140–142）：

| 类型 | 缩写 | 评判对象 | 是否看推理步骤 | 是否看最终答案 | 图 |
|---|---|---|---|---|---|
| Outcome Reward Model | [[ORM]] | 只看最终结果 | ❌ 不看，trace 数量与质量都不计入 | ✅ | 图 3-19 |
| Process Reward Model | [[PRM]] | 只看过程（推理步骤） | ✅ 逐步打分后聚合 | ❌ 常常不看 | 图 3-20 |

![[Pasted image 20261122083726.png|475]]

![[Pasted image 20261122083743.png|487]]

> [!note] 实践建议（p141）
> 最终答案不一定总被纳入评判，**实践中往往 prefer ORM 与 PRM 混合使用**。

**PRM 逐步打分示例**（p142–143，火烈鸟谜题）：
- 问题："I saw 6 flamingos. 2 flew away. 1 hid behind a tree. How many can I see?"
- 每个推理步骤由 PRM 单独打分并聚合；
- 反直觉现象：**推理 step 2 出错 → 被 PRM 打低分；但下一个 step 自我纠正 → 被 PRM 打高分**。
- 含义：PRM 允许「中间犯错后自我修复」，这正是 process-based 监督相对 outcome-only 的价值。

> [!info] 建议复习原书图表：第 141–143 页 - 图 3-19 / 3-20 / 3-21
> 一句话概括：3-19 ORM 只判输出；3-20 PRM 只判中间推理步骤；3-21 每个推理步骤各自被奖励模型打分；
> 核心结论是**打分粒度（outcome vs step）决定了后续「如何选答案」的策略**。

> [!warning] 注意：分数怎么用取决于类别
> 原文（p143）明确：这些分数**如何用于评判质量或选择最佳答案，取决于具体的 test-time compute 类别**（search vs modify 用法不同）。不要假定「有分数就一定取最高分」。

##### Prompt Engineering（p143）

**要解决的问题**：非推理 LLM 本来不会输出推理 trace，那 search against verifiers 靠什么拿到多条 trace？→ 靠 **[[思维链]]（Chain-of-Thought, CoT）提示**（Wei et al. 2022, NIPS'22）。

**CoT 的机制**（p143–144）：在 prompt 中**指定/示范**模型应解释推理过程；LLM 很擅长模仿示例（few-shot / one-shot），从而复制目标推理风格。

| 提示方式 | 示例数量 | 相对效果 |
|---|---|---|
| Zero-shot prompting | 0 | 最差（但对某些模型有效） |
| One-shot prompting | 1 | 优于 zero-shot |
| Few-shot prompting | ≥2 | 最好，帮助模型识别模式 |

**本章实验设置**（p145）：
```python
from illustrated_agents.chapters.ch2 import LLM

# Gemma 3 12B (no native thinking or tool calling)
llm = LLM(model="gemma3:12b", temperature=1)
```
- `temperature=1` 是为了**每次生成不同答案**，便于后续采样；设为 0 则输出恒定（p145）。

**实验 A：concise 示例 → 答错**（p145）：
```python
# Example of one-shot prompting
prompt_example = "I saw 6 flamingos. 2 flew away. 1 hid behind a tree. How many can I see? Be concise."
prompt_answer = "3"

query = "I saw 9 penguins. 2 slid in the water and disappeared from sight while 4 waddled up from the shore. How many can I see?"

messages = [
    {"role": "user", "content": prompt_example},
    {"role": "assistant", "content": prompt_answer},
    {"role": "user", "content": query},
]
response = llm.generate(messages)
```
```
Response(
    content='7\n',
    reasoning=None,
    tool_call=None,
    metadata={'model': 'gemma3:12b', 'prompt_tokens': 82, 'completion_tokens': 3}
)
```
→ 正确答案应为 **11**，模型答 **7**（错误）。`completion_tokens: 3` 说明它**几乎没有思考就作答**。

**实验 B：给出带推理的示范 → 答对**（p145–146）：
```python
prompt_answer = "You saw 6 flamingos 2 flew away. 6 - 2 = 4. Then, 1 flamingo hid. You see now 4 - 1 = 3."
```
```
Response(
  content="Okay, let's break it down:\n\n*   You started with 9 penguins.\n*   2 slid into the water and disappeared: 9 - 2 = 7\n*   4 waddled up from the shore: 7 + 4 = 11\n\nYou can see **11** penguins!",
  metadata={'model': 'gemma3:12b', 'prompt_tokens': 117, 'completion_tokens': 70}
)
```

> [!warning] 原文笔误（p145）
> 实验 B 的变量名原文写作 **`pprompt_example = ...`**（多了一个 `p`），应为 `prompt_example`。
> 这是排版/笔误，代码语义不受影响，但照抄时会导致 NameError。

**实验 C：zero-shot CoT —— "Let's think step by step."**（p146–147）：
```python
# Messages with zero-shot Chain-of-Thought prompting
messages = [{"role": "user", "content": query + " Let's think step by step."}]
response = llm.generate(messages)
```
```
metadata={'model': 'gemma3:12b', 'prompt_tokens': 51, 'completion_tokens': 112}
```
→ 答案 **11**（正确），且 `completion_tokens` 从 3 → 70 → **112**，直观体现「多花推理 token 换正确率」。

> [!info] 建议复习原书图表：第 144 页 - 图 3-22
> 一句话概括：one-shot learning 示例——只给一个示范推理样例，模型就照着推理；
> 核心结论是**示范（demonstration）本身就是在修改 token 概率分布，属于最轻量的 proposal distribution 修改**。

![[Pasted image 20261123083051.png|514]]

> [!note] 提示工程为什么有效（p146）
> 非推理 LLM **在参数里潜藏着推理能力**，问题在于如何优雅地把它「提示」出来。
> 效果排序：**zero-shot < one-shot < few-shot**（原文 NOTE，p146）。

**接入 TinyAgent**（p147）：
```python
from illustrated_agents.chapters.ch2 import TinyAgent

agent = TinyAgent(llm=llm)
response = agent.run(query + " Let's think step by step.")
```
- 第 6 章会进一步要求模型把推理与答案分成 **`THOUGHT` 与 `ANSWER` 两个字段**。

#### Search Against Verifiers（p147）

**定义与三步流程**（p147–149，图 3-23）：
1. **采样**多个推理过程和/或答案；
2. **[[奖励模型]]（verifier）给生成的输出打分**；
3. **按分数选最佳答案**。

![[Pasted image 20261123083139.png|409]]

- verifier 通常是**为判 outcome（ORM）或判 process（PRM）而微调的 LLM**；微调可以是真训练，也可以是「专用 prompt + few-shot 示例」（即前面学的提示工程）（p148）。
- 采样多样性靠 **temperature**：低温聚焦高概率 token → 输出趋同；高温 → 更创意、更多样（图 3-24）。

> [!info] 建议复习原书图表：第 149–150 页 - 图 3-23 / 3-24
> 一句话概括：3-23 是「采样 → 打分 → 选优」三步流水线；3-24 是 temperature 高低对输出分布的影响；
> 核心结论是**temperature 是采样多样性的控制旋钮，也是所有 search-based 方法的共同前提**。

![[Pasted image 20261123083327.png|452]]

> [!note] 用 verifier 的两大优势（p150）
> 1. **无需重新训练或微调**答题用的 LLM；
> 2. 测试时算力**可自由伸缩**——想多花就多采样，想省就少采样。

> [!warning] 概念澄清：search against verifiers 并不「教会」模型推理
> 原文（p147）说它 **does not necessarily enable reasoning**，更像「非人类行为」——程序化地遍历很多答案并打分。
> 因此它更接近传统方法：**majority voting（多数投票）或 tree-search（树搜索）**。

##### Self-Consistency（p151）

**机制**（p151）：[[自一致性]]（self-consistency，Wang et al. 2022, arXiv 2203.11171）——**不使用奖励模型/验证器**，采样用户指定数量的答案，做 **majority vote（多数投票）**选出现最频繁的答案。

- 生成多条 trace 的手段：**高 temperature + CoT 类提示**；也可用**变化的 temperature** 增强随机性。
- 扩展方式：**生成更多带推理步骤的答案**。

> [!info] 建议复习原书图表：第 151 页 - 图 3-25
> 一句话概括：self-consistency 采样多条 thought + answer，取最频繁答案；
> 核心结论是**「最频繁」≠「最好」，但重复采样显著降低了选中罕见错误答案的概率**。

![[Pasted image 20261123083426.png|410]]

**代码要点**（p151–152，座位谜题，采样 10 次）：
```python
from collections import Counter

answers = []
for _ in range(10):
    query = """Six friends (Maarten, Ilse, Sarah, Jor, Irene, and Chris) are sitting in a row.

- Sarah is in seat 3.
- Chris is sitting at one of the ends of the row.
- Jor is sitting immediately to the right of Chris.
- Ilse is sitting exactly in the middle of Sarah and Maarten.
- Irene is not sitting next to Sarah.
- Maarten is sitting somewhere to the left of Irene.

In which seat is Maarten sitting?
Let's think step by step and give back your answer only after 'Answer:'.
"""
    messages = [{"role": "user", "content": query},]
    response = llm.generate(messages)
    answer = response.content.split("Answer:")[-1].replace("\n", "").strip()
    answers.append(answer)

Counter(answers)
```
```
Counter({'5': 4, '1': 3, '4': 1, '2': 2})
```
→ 最频繁答案 **5**（正确）。

> [!warning] 自一致性的失效边界（原文 NOTE，p152）
> 它选的是**最频繁**而非**最好**的答案，但意外地好用，因为重复采样降低了选中「罕见且可能错误」答案的概率。
> **对 LLM 极少能做对的超复杂任务，self-consistency 基本不会带来提升。**
> 原文自述该例子「正处于模型能力边缘」，`temperature=1` 下**每次运行结果都不同**——这是可复现性上的坑。

##### Best-of-N Samples（p152）

**机制**（p152–153）：LLM 生成 **N 个候选答案**（通常用高或变化的 temperature 保证多样性），再由 verifier 逐个评估，选**得分最高**的那个。

**两种形态**（p153）：

| 形态              | 打分对象                                             | 选择规则                                        |
| --------------- | ------------------------------------------------ | ------------------------------------------- |
| ORM 版（图 3-26 左） | 只给**答案**打分（verifier 可以是 LLM、unit tests、compiler） | 选最高分答案                                      |
| PRM 版（图 3-26 右） | 只给**过程（thoughts）**打分                             | 同一问题的多条 trace **各自打分后取平均**，选平均 trace 分最高的答案 |
|                 |                                                  |                                             |
![[Pasted image 20261123083700.png|502]]


> [!info] 建议复习原书图表：第 154 页 - 图 3-26
> 一句话概括：Best-of-N 可只用 ORM（判答案）、只用 PRM（判过程），或二者都用；
> 核心结论是**ORM 与 PRM 的差别只在于「打分落在最终答案还是中间步骤」**。

**代码要点 1：规则型 verifier（罗马数字转换，p154–156）**
```python
test_cases = [
    ("III", 3), ("IV", 4), ("IX", 9), ("LVIII", 58),
    ("MCMXCIV", 1994), ("MMMCMXCIX", 3999),
    ("", 0), ("IIII", 0),       # invalid: four in a row
    ("VV", 0),                  # invalid: V can't repeat
    ("IC", 0),                  # invalid: I can only subtract from V or X
    ("ABC", 0),                 # invalid: non-Roman characters
    ("MMMM", 0),                # invalid: exceeds 3999
]

def verify(answer):
    try:
        namespace = {}
        exec(answer, namespace)          # 把生成的代码执行进命名空间
        fn = namespace["roman_to_int"]
        score = sum(fn(inp) == expected for inp, expected in test_cases) / len(test_cases)
        return score
    except Exception:
        return 0.0                        # 不是合法 Python 则得 0
```
```python
responses = []
for _ in range(10):
    query = """Write a Python function `roman_to_int(s)` that converts a Roman numeral string to an integer. ..."""
    response = llm.generate([{"role": "user", "content": query}])
    score = verify(response.content)
    responses.append((response.content, score))

best_answer, best_score = max(responses, key=lambda x: x[1])
[response[1] for response in responses]
```
```
[0.6666666666666666, 0.5833333333333334, 0.9166666666666666,
 0.9166666666666666, 0.8333333333333334, 0.75, 0.9166666666666666,
 0.9166666666666666, 1.0, 0.25]
```
→ 10 次里**只有 1 次**得满分 1.0。原文结论：**没有 verify 函数 + 没有采样，模型不太可能拿到正确答案**（p156）。

> [!note] verifier 的可选形态（p154）
> 验证手段取决于你手上有什么：另一个 LLM、写测试用例、或检查代码能否编译。
> **「能否编译」只是第一道关卡，并不校验正确性**——真正的 ORM 需要测试用例。

**加权 Best-of-N**（p156）：可以把每个候选答案**按 PRM 加权**，对重复出现的答案做聚合打分。

> [!info] 建议复习原书图表：第 157 页 - 图 3-27
> 一句话概括：Weighted best-of-N 在 ORM 之外叠加一个 PRM 逐个评判输出；
> 核心结论是**verifier 的组合方式非常自由，可按应用自行设计打分与聚合规则**。

![[Pasted image 20261123083755.png|499]]

#### Modifying Proposal Distribution（p157）

**核心思路**（p157–158）：不靠验证器在外面「搜」，而是**训练模型本身去产出高级推理步骤**（input-focused）。

**「answer token」vs「reason token」的直觉**（p158–160）：
- 把问题喂给 LLM → 产生 token 概率分布（图 3-28）；常规策略是**选概率最高的 token**。
![[Pasted image 20261123084218.png|536]]
- 但分布里有些 token 不是直接答案，而是**推理行为的起点**。
- 选「直接作答」的 token → 模型**立刻生成 stop token**（图 3-29）；

![[Pasted image 20261123084233.png|552]]
- 选「推理起点」的 token → 模型**先完成推理直到抵达答案**。
- 因此修改提议分布 = **重排（re-rank）分布，让 reasoning 类 token 被更频繁地选中**（图 3-30）。
![[Pasted image 20261123091328.png|601]]

> [!info] 建议复习原书图表：第 158–160 页 - 图 3-28 / 3-29 / 3-30
> 一句话概括：3-28 展示 token 概率分布中混杂着 answer 与 reason 两类 token；3-29 展示选 answer token 会立刻结束、选 reason token 会展开推理；3-30 展示修改分布即 rerank；
> 核心结论是**「推理能力」在 token 层面等价于「让模型更偏好 reason 类 token」**。

**两种训练路径**（p160）：

| 路径 | 缩写 | 机制 | 作用 |
|---|---|---|---|
| [[监督微调]] | SFT | 让 LLM **复现预定义推理 trace**，学习训练数据中的推理模式 | **stabilize（稳定）输出**，相当于把学到的推理行为「记忆」下来 |
| [[强化学习]] | RL | LLM 通过奖励系统**自己发现**推理方式 | **self-learning + 泛化** |

##### Supervised Fine-Tuning（p160）

**数据形态**：类 triplet 数据 = **用户 query + 推理 trace + 答案**（p160，与第 2 章结构一致）。

> [!warning] SFT 的真正瓶颈不是算法而是数据
> 收集大规模推理 trace **非常困难**——通常需要人工标注，**动辄数十万条样本**（p160）。

**案例 1：Flan-PaLM（p160–161）**
- 方法名 **Flan**（Fine-tuning LAnguage models；注意**不是 FLAN 模型族**），Chung et al. 2024, JMLR 25(70):1-53。
- 规模：**1,800+ 个任务**上使用多种 instruction template 微调。
- 部分任务加入**带标注的 CoT trace**，覆盖 arithmetic reasoning、multi-hop reasoning、natural language inference（判断陈述真伪）。
- 训练数据混合了 reasoning 与 non-reasoning 样本，且 zero-shot / few-shot 都有（图 3-31）。
- 微调了包括 **PaLM（5400 亿参数）**在内的多个 LLM，前缀加 "Flan"。
- 效果：混入 CoT 数据后，模型**更容易被提示出推理**（如 "let's think step-by-step"）。

> [!warning] 原文评价（p161）：Flan-PaLM 还称不上「推理模型」
> 因为它的训练数据**大部分是非推理样本**，只是掺了推理 trace；它能通过提示演示 CoT，但**称其为推理模型仍为时过早（a bit premature）**。

> [!info] 建议复习原书图表：第 161 页 - 图 3-31
> 一句话概括：Flan-PaLM 通过多任务监督微调（含 CoT 数据）得到；
> 核心结论是**早期 SFT 方案把 CoT 当「数据之一」混合训练，而非专门为推理而训**。

![[Pasted image 20261123091717.png|564]]

**案例 2：s1: Simple test-time scaling（p162–163）**
- 论文：Muennighoff et al. 2025, EMNLP 2025。
- 关键结论：**只用 1,000 条「问题 + 推理 trace」就微调出稳定推理的 LLM**（基座为 **Qwen2.5 32B-Instruct**）。
- 与 Flan-PaLM 的差异：用**特殊 token 分离思考阶段与回答阶段**：
  - 思考阶段用 `<|im_start|>think` 包裹；
  - 回答用 `<|im_start|>answer` 包裹（图 3-32）。
- 这种「特殊 token 分隔 think / answer」的做法后来被 **Qwen3、GPT-OSS** 等广泛采用（p162）。

**s1 控制测试时算力的两种手法**（p162）：
1. **强制终止模型的思考过程**（forcefully terminating）→ 缩短；
2. **在模型试图结束时反复追加 "Wait"** → 拉长思考（lengthening）。

> [!info] 建议复习原书图表：第 162–163 页 - 图 3-32 / 3-33
> 一句话概括：3-32 展示仅 1,000 样本也能造推理模型；3-33 展示「限制 vs 延长」思考过程对性能的影响；
> 核心结论是**推理长度可以作为显式可控变量，用于做 test-time scaling 实验——继续生成 → 更多推理 → 性能上升**，与 OpenAI 的 test-time scaling 结论一致。

![[Pasted image 20261123091745.png|504]]

![[Pasted image 20261123091818.png|506]]
##### Reinforcement Learning（p163）

承接第 2 章：[[RLVR]]（可验证奖励的 RL）与 **[[GRPO]]**（DeepSeek 使用的算法）。本节重点：**推理行为是 RL 的涌现属性（emergent property）**。

**DeepSeek-R1-Zero（p163–167）**
- 起点：**DeepSeek-V3-Base**；**不做大规模推理数据 SFT，纯靠 RL**（p164）。
- 系统提示只规定**格式**，不规定推理内容（图 3-34）：
  - `<think>` / `</think>` 包裹思考阶段；
  - `<answer>` / `</answer>` 包裹回答。
  - 原文强调：**只提到标签，没说推理过程应该长什么样——那是模型自己在训练中摸索的**。
![[Pasted image 20261123091909.png|556]]

- 两类**规则型奖励**（与第 2 章相同）：
  1. **accuracy reward** —— 答案是否正确；
  2. **format reward** —— 是否正确使用 `<think>` / `<answer>` 标签。
- 算法：[[GRPO]]（图 3-35）。

![[Pasted image 20261123091959.png|440]]

> [!info] 建议复习原书图表：第 164–165 页 - 图 3-34 / 3-35
> 一句话概括：3-34 是训练时用的 system prompt；3-35 是 DeepSeek-R1-Zero 的训练流程与两类规则奖励；
> 核心结论是**奖励只约束「格式对不对、答案对不对」，如何推理完全交给模型自己学**。

> [!note] 涌现结果（p165–166）
> 模型自己发现：**更长、更复杂的推理过程往往带来更好的答案**（图 3-36，论文原图标注版）。
> 这张图同时可作 **test-time scaling 的证据**：模型通过拉长回答**自行扩展了测试时算力**。

> [!warning] 纯 RL 的代价：cold start 问题（p166）
> 跳过 SFT 直接 RL 的副作用：
> 1. **语言混杂**（如推理 trace 里英法混用）；
> 2. **可读性差**（缺乏 Markdown 格式突出答案）。
> 原文立场很值得记：**他们假定推理 trace 也应能被用户读懂，而不只是用来提升输出**（p166）——这与后面「潜空间推理」形成张力。

> [!info] 建议复习原书图表：第 167 页 - 图 3-36
> 一句话概括：论文原图标注版，横轴训练步数、纵轴回答长度/准确率；
> 核心结论是**回答变长是模型自发习得的行为，不是人为指定的**。

**DeepSeek-R1 的五步训练流程（p167–172）**

| 步骤 | 名称 | 输入 | 产出 | 关键细节 |
|---|---|---|---|---|
| 1 | Cold start prevention | DeepSeek-V3-Base + **约 5,000 条**高质量长 CoT trace | DeepSeek-V3-1（本书命名） | 小规模 SFT 初始化，提升**可读性**与**单语一致性** |
| 2 | Reasoning-oriented RL | DeepSeek-V3-1 + GRPO | DeepSeek-V3-2 | 额外加**语言一致性奖励**防混语；纯推理模型 |
| 3 | Rejection sampling（合成数据） | DeepSeek-V3-2 生成推理数据 + DeepSeek-V3-Base 作 RM 筛选；V3-Base 另采样非推理数据 | **800,000 条**样本（推理 + 非推理混合） | 补强 writing / translation 等非推理任务 |
| 4 | Supervised fine-tuning | 用这 800,000 条**重新 SFT DeepSeek-V3-Base** | 第一版 DeepSeek-R1 | 同时解决 cold start 与 trace 曝光 |
| 5 | RL for all scenarios | 第一版 DeepSeek-R1 + GRPO | 最终 DeepSeek-R1 | 加 **helpfulness / harmlessness** 偏好奖励；要求**总结推理过程**以防可读性问题 |

> [!info] 建议复习原书图表：第 167–172 页 - 图 3-37 / 3-38 / 3-39 / 3-40 / 3-41
> 一句话概括：3-37 小规模 SFT 防冷启动；3-38 加语言一致性奖励做推理 RL；3-39 合成 80 万样本；3-40 用 80 万样本 SFT；3-41 最终 RL 加偏好奖励；
> 核心结论是**前 3 步存在的唯一目的就是造出用于第 4 步的合成数据**——这是最容易被忽略的设计意图（原文 p172 明说）。

![[Pasted image 20261124081925.png|519]]

![[Pasted image 20261124082458.png|500]]

![[Pasted image 20261124082523.png|536]]

![[Pasted image 20261124082535.png|554]]

![[Pasted image 20261124082621.png|505]]

> [!warning] 易错点：步骤 2 产物的能力边界（p168）
> DeepSeek-V3-2 是纯推理模型，**在 translation、writing 等不需要重度推理的任务上表现不好**。
> 但在需要重度推理的任务上**优于 R1-Zero**，其他任务与 R1-Zero 相当。
> 这正是第 3 步要采样非推理数据的原因——不要以为 RL 之后就全面变强。

> [!note] 一句话总结 DeepSeek-R1（p172）
> **先对 DeepSeek-V3-Base 做 SFT，再用 GRPO 施加 format + accuracy + preference 三类奖励。**

##### Native Reasoning（p173）

**要解决的问题**：模型学会推理之后，**实际使用时怎么启用它**？答案：**chat template（对话模板）**。

**Gemma 4 E4B 的特殊 token**（p173）：

| Token | 含义 |
|---|---|
| `<bos>` | 序列开始 |
| `<\|turn>system` / `<\|turn>user` / `<\|turn>model` | system / user / model 轮次开始 |
| `<turn\|>` | 一轮结束 |
| `<\|think\|>` | **放在 system 轮里即启用推理；移除即关闭推理** |

**完整 chat template**（p173）：
```
<bos><|turn>system
<|think|>
SYSTEM PROMPT<turn|>
<|turn>user
USER PROMPT<turn|>
<|turn>model
```

**实际请求示例**（p173–174）：
```
<bos><|turn>system
<|think|>
You are a helpful assistant<turn|>
<|turn>user
I saw 6 flamingos. 2 flew away. 1 hid behind a tree. How many can I see?
<turn|>
<|turn>model
```
**模型回复结构**：
```
<|channel>thought
You started with 6, but 2 flew away, leaving 4 behind. Out of those 4,
1 is hiding behind a tree, so you can only actually see 3.
<channel|>
You can see **3** flamingos
```

> [!note] 核心结论（p174）
> 之前所有训练/微调出来的推理能力，**现在都可以由该模型专属的 prompt template 开启**。
> 不再需要 CoT「技巧」——**因为模型是在 CoT 示例上训练过的**。
> 实践含义：Ollama 一直在自动按 chat template 解析 query（p173），手工拼模板只是揭示底层机制。

> [!warning] 原文型号标注存疑（p173）
> 原文称 **"Gemma 4 E4B"**，并提到 "Gemma 4 was trained with these special tokens"。
> 截至本书出版时公开可查的 Google Gemma 系列命名为 Gemma 2 / 3 / 3n；**"Gemma 4 E4B" 与公开型号命名不一致，疑为笔误或写作时点的未发布型号**。
> 笔记按原文如实记录，**未做任何推测性替换**。

#### Emerging Directions in Reasoning Research（p174）

三个方向（p174）：
1. **Reasoning in multi-modal LLMs** —— 用文本之外的模态（图像、音频、视频）推理；
2. **Efficient reasoning** —— 用更少计算达到同等推理收益；
3. **Reasoning in latent space** —— 在压缩、抽象、常为非文本的表示中思考。

##### Reasoning in Multi-Modal LLMs（p174）

**动机**（p174–175）：agent 的主脑不只推理文本，还要能设计网页、解读图片；**没有推理 grounding 时，多模态推理任务表现通常更差**。
- 增强手段与单模态相同：prompting、search against verifiers、或 SFT/RL 修改提议分布（p175）。
- 第 9 章详述如何让 LLM 多模态化。

**方法 1：Multi-modal Chain-of-Thought（MCoT，p175）**
- 相对传统 CoT，MCoT 把**文本与视觉纳入两阶段框架**（图 3-42）：
  - **Step 1**：把原始语言输入 + 视觉输入结合 → 生成显式推理过程（rationale）；
  - **Step 2**：把该 rationale **拼回原始语言输入**，并与**同一视觉输入**一起 → 推断最终答案。
- 两阶段使用**相同架构但分别训练**的模型，各自在标注的 rationale / answer 数据上做 SFT。

> [!info] 建议复习原书图表：第 176 页 - 图 3-42
> 一句话概括：两阶段——先「语言+视觉 → rationale」，再「原始语言+rationale+视觉 → 答案」；
> 核心结论是**显式 rationale 作为中间产物被回灌进第二阶段，是多模态 CoT 的关键结构**。

![[Pasted image 20261124083257.png|460]]

**方法 2：Llava-Chain-of-Thought（p176–177）**
- 用 **GPT-4o** 基于输入图像合成数据，规定**四个推理阶段**：**summary → caption → reasoning → answer**。
- 四个结构化阶段的作用是**分离思考类型、帮助模型避免思维出错**。
- 数据集 **100,000 条**，用于微调 **Llama 3.2v**（vision LLM）（图 3-43）。

> [!info] 建议复习原书图表：第 177 页 - 图 3-43
> 一句话概括：Llava-CoT 用 GPT-4o 造四阶段合成数据再微调视觉 LLM；
> 核心结论是**结构化阶段划分本身就是一种「推理脚手架」，能降低多模态推理错误率**。

![[Pasted image 20261124083324.png|455]]


**方法 3：Reason-RFT（p177–178）**
- 视觉推理的强化微调方案，**两步走且紧跟 DeepSeek-R1 的两步结构**。
  - Step 1：用 CoT 做 SFT，**激活**视觉 LLM 的推理能力；
  - Step 2：用 RL **泛化**已学到的推理能力。
- 与 DeepSeek-R1 的差别：DeepSeek-R1 含**基于代码的 accuracy reward**，而 Reason-RFT 用**三类奖励**（图 3-44）：

| 奖励类型 | 打分方式 |
|---|---|
| **Mathematical** | 给数值答案打分：**完全匹配给高分，小误差给较低分** |
| **Function-based** | 比较预测与目标的**变换步骤**：exact / partial / function-only 匹配给不同权重（例：`rotate(cube, 90°)` vs `rotate(cube, 45°)`） |
| **Discrete-valued** | 类别或整数答案用**二元打分**，只有完全匹配才得分 |

> [!info] 建议复习原书图表：第 178 页 - 图 3-44
> 一句话概括：左半 SFT 用推理 trace，右半 RL 用 format + accuracy 奖励；
> 核心结论是**多模态 RL 的奖励设计必须按答案类型（数值/变换/离散）分别定制**。

![[Pasted image 20261124083921.png|509]]

> [!note] 多模态推理的通用结论（p178）
> 机制与纯文本 LLM 一致，**但 CoT 数据必须适配多模态场景**；现有的 CoT 数据大多是纯文本输入的，不能直接搬用。

##### Efficient Reasoning（p179）

**动机**（p179）：扩展测试时算力很贵（数千 token、多条解法路径）。目标转向**更selective 的推理与自适应计算**，典型做法是**缩短推理 trace 长度**。
- 反直觉事实：**如果不加约束，推理 LLM 在 RL 中会学会生成不必要地长的推理 trace**（p179）。

**手段 1：Chain-of-Draft（[[Chain-of-Draft]], CoD，p179–180）**
- Xu et al. 2025, arXiv 2502.18600；灵感来自人类认知过程。
- 与 CoT 的差别：CoD **起草简洁的中间想法**（concise intermediate thoughts）。
- 系统提示与 CoT 很像，但额外要求：**每个推理步骤保持为 draft，最多 5 个词**（图 3-45）。
  - 原文说明：**5 个词只是通用准则，并非严格执行**；其他数值也可以。


> [!info] 建议复习原书图表：第 179–180 页 - 图 3-45 / 3-46
> 一句话概括：3-45 对比 standard prompt / CoT / CoD 三套系统提示；3-46 对比 CoT 与 CoD 的推理过程；
> 核心结论是**CoD 用「每步 ≤5 词」的约束换来更短的 trace 且性能相当**。

![[Pasted image 20261124085305.png|526]]

![[Pasted image 20261124085333.png|555]]

> [!warning] CoD 的代价（p180）
> 在「最小化冗长」与「保持推理准确性」之间**很难平衡**；且相比 CoT 的详尽 trace，**CoD 对用户来说更难读**。

**手段 2：token-budget-aware LLM（训练期控制长度，p179–180）**
- 训练模型**根据问题复杂度自适应调整推理 trace 长度**；
- 或通过**专门的 length reward** 让模型偏好更短的 trace。

**手段 3：带长度奖励的 RL（p180–181）**
- 一般设计：**奖励「短且正确」，惩罚「过长或错误」**；且**短且正确 > 长且正确**（图 3-47）。

| 工作 | 长度控制机制 |
|---|---|
| **Kimi k1.5**（闭源多模态 LLM，Kimi Team 2025, arXiv 2501.12599） | 正确且短 → 额外奖励；**错误且长 → 惩罚最重**。长度奖励拖慢了早期学习 → **对长度惩罚做 gradual warm-up（渐进预热）** 缓解 |
| **O1-Pruner**（Luo et al. 2025, arXiv 2501.12570） | 把模型回答长度与**参考模型**的典型长度比较，按差值给奖励：更长 → 惩罚；等长 → 不变；更短 → 高奖励。并用**动态 accuracy reward** 平衡，使**难题下长且正确也能得高奖励** |
| **L1**（Aggarwal & Welleck 2025, arXiv 2503.04697） | **提前告知思考多少 token**（如 "Think for 30 tokens"），对**答对 + 长度匹配**同时给奖励 |

> [!info] 建议复习原书图表：第 181 页 - 图 3-47
> 一句话概括：长度奖励设计示意，短而正确得分最高、长而错误受罚最重；
> 核心结论是**长度必须和正确性联合奖励，否则模型会学会「简短地乱答」**。

**手段 4：推理开关（on/off，p181–182）**
- **Qwen3 系列**（2025 年 4 月发布，同尺寸 SOTA，Yang et al. 2025, arXiv 2505.09388）引入特殊 token：
  - **`/think`** = thinking mode（用 CoT 数据训练）；
  - **`/no_think`** = non-thinking mode（不用 CoT 数据训练），只给答案，等同传统 LLM。
- 这叫 **[[混合推理]]（hybrid reasoning）**——本质是**把思考开关化**（turning thinking off and on）。

##### Reasoning in Latent Space（p182）

**动机**（p182）：显式 CoT 像「有人把解题过程念出来」；但人类常常**内化思考**。潜空间推理就是把显式 CoT **变成内部的**：
- 用**隐藏表示（hidden representations）**替代显式推理步骤；
- 模型在「心智之眼（mind's eye）」里思考，**跳过长 trace，直接从问题到答案**；
- 额外好处：**不再受限于基于文本的推理**。

**先复习显式 CoT 的数据流**（p182，图 3-48）：
- 从 query 出发，**自回归地一次生成一个 token**，不断把输出追加进更新后的输入；
- 处理完输入后，模型**从最后一个 hidden state 采样**产出输出 token；
- 该 token 再与其余输入一起被嵌入。
- 关键点：**last hidden state 只被用来生成下一个 token**。

> [!info] 建议复习原书图表：第 182 页 - 图 3-48
> 一句话概括：CoT 的数据流——query → 生成 token → 拼回输入 → 再用 last hidden state 采样下一个 token；
> 核心结论是**显式 CoT 每一步都要「解码成 token 再重新嵌入」，这正是潜空间方法要绕过的开销**。

**方法 1：Chain-of-Continuous-Thought（p183）**
- Hao et al. 2024, arXiv 2412.06769。
- 做法：**跳过 embedding 的解码**，直接对 **last hidden state** 操作（图 3-49）：
  - 不再「嵌入新 token 并加入输入」，而是**生成 last hidden state 并直接当作输入**；
  - 用特殊 token 区分思考与答案：**`<bot>`（beginning of thought）** 与 **`<eot>`（end of thought）**；
  - 在到达 `<eot>` 之前**不产出任何 token**；之后可按需生成中间推理步骤或直接给出输出。

> [!info] 建议复习原书图表：第 183 页 - 图 3-49
> 一句话概括：潜空间推理不产出推理 token，而是把 last hidden state 直接回灌为输入；
> 核心结论是**用 hidden state 传递「思考」可完全省掉中间 token 的生成与嵌入开销**。

**方法 2：CODI（Continuous Chain-of-Thought via Self-Distillation，p183–184）**
- Shen 2025, arXiv 2502.21074。
- **同时训练 teacher 与 student 两个 LLM**（图 3-50）：
  - **Teacher**：在**显式 CoT 数据**上训练，**用 cross-entropy loss**，必须产出「带推理 trace 的正确答案」；
  - **Student**：走 Chain-of-Continuous-Thought 式流程，**不产出显式 CoT**，只在 **last hidden states** 上推理；
  - 比较 teacher 与 student 的答案，并在训练中**计入额外 loss**。
- 本质：**teacher 学到的显式 CoT 被隐式地教给了 student**。

> [!info] 建议复习原书图表：第 184 页 - 图 3-50
> 一句话概括：CODI 用 teacher（显式 CoT）+ student（潜空间）双模型自蒸馏；
> 核心结论是**自蒸馏是把「显式推理」压缩进连续空间的实用训练范式**。

> [!warning] 潜空间推理的取舍（p184）
> **看到模型如何推理对 debug 极有价值**；而潜空间推理更高效、且**不把 LLM 限制在文本推理上**（可用符号语言、甚至纯数学方程的潜空间）。
> 原文把「如何平衡 implicit 与 explicit CoT」列为开放问题——**这是本章最重要的未解权衡**。

#### Summary（p184）

> [!abstract] 第 3 章收束
> 1. 范式：从 train-time compute → **test-time compute**，推理是其中重要组成；推理表现为短/长 CoT trace（p184）。
> 2. 两大类扩展方法：
>    - **Search against verifiers**：动态扩展输出，代表 = [[自一致性]]、[[best-of-N]]；
>    - **Modifying proposal distribution**：训练/微调模型产出高级推理 trace，代表 = SFT（**Flan-PaLM、s1**）、RL（**DeepSeek-R1-Zero、DeepSeek-R1**）（p184–185）。
> 3. 前沿方向：潜空间推理、高效推理、多模态推理（p185）。
> 4. 后文衔接：**第 4 章记忆 → 第 5 章工具 → 第 6 章规划与反思**（推理 LLM 在第 6 章尤其重要）（p185）。

> [!tip] 第 3 章复习建议
> 抓三条主线画图复述：① 范式转移的因果链（幂律递减 → 转向推理期）；② 两大类方法各自的输入输出位置（output-focused vs input-focused）；③ DeepSeek-R1 五步流水线每一步的「为什么」。
> 代码只需记住三件事：`temperature=1` 才能采样多样、`verify()` 返回 0–1 分数、`max(responses, key=...)` 取最优。

#### 复习检查清单：第3章

> [!question] 自测（合上书能答出才算过关）
- [ ] 1. 推理 LLM 与非推理 LLM 在输出结构上的唯一差异是什么？用 System 1 / System 2 怎么类比？（p122–124）
- [ ] 2. 为什么 AI Agent 必须要有推理能力？举出原文提到的编码环境实例。（p124）
- [ ] 3. Train-time compute 包含哪三个可扩展因子？它是否只覆盖 pre-training？（p126–127）
- [ ] 4. 为什么「多生成 token」不等于「效果更好」？原文要求这些 token 具备什么性质？（p129）
- [ ] 5. 缩放定律通常是什么形式？为什么要用 log-log 坐标？（p131–132）
- [ ] 6. Kaplan 与 Chinchilla 在「固定算力预算如何分配」上的处方有何不同？（p132）
- [ ] 7. Chinchilla 指出此前模型普遍存在什么问题？（p132）
- [ ] 8. 原文认为 2024 年遇到 scaling 瓶颈的前提假设是什么？（p133）
- [ ] 9. OpenAI 那篇帖子如何定义 train-time 与 test-time compute？结论是什么？（p133–134）
- [ ] 10. AlphaZero + Hex 实验中，train-time 与 test-time compute 分别指什么？（p136）
- [ ] 11. 图 3-16 中每条斜线的含义是什么？两种算力的平衡关系如何表述？（p136–137）
- [ ] 12. test-time compute 只有「想更久」一种形态吗？另一种是什么？（p137）
- [ ] 13. 两大类别分别叫什么？各是 output-focused 还是 input-focused？为什么？（p137–138）
- [ ] 14. proposal distribution 具体指什么分布？（p138）
- [ ] 15. ORM 与 PRM 的评判对象分别是什么？实践中更推荐怎么用？（p140–141）
- [ ] 16. 火烈鸟例子中，PRM 对「第 2 步出错、第 3 步自我纠正」分别给了什么分？说明什么？（p142）
- [ ] 17. zero-shot / one-shot / few-shot 的效果排序如何？各自示例数是多少？（p144, p146）
- [ ] 18. 三个企鹅实验中，concise 示例与带推理示例分别得到什么答案？completion_tokens 如何变化？（p145–147）
- [ ] 19. 为什么实验里要把 temperature 设为 1？（p145）
- [ ] 20. Search against verifiers 的三步流程是什么？它的两大优势是什么？（p147–150）
- [ ] 21. 为什么说 self-consistency「不算使用验证器」？它靠什么选答案？（p151）
- [ ] 22. self-consistency 在什么任务上基本无效？为什么？（p152）
- [ ] 23. Best-of-N 的 ORM 版与 PRM 版在打分与选优规则上有何区别？（p153）
- [ ] 24. 罗马数字实验中 10 次采样的分数分布说明了什么？原文结论是什么？（p156）
- [ ] 25. 「代码能否编译」作为 verifier 有什么局限？（p154）
- [ ] 26. 修改提议分布在 token 层面意味着什么？「answer token」与「reason token」的后果差异？（p158–159）
- [ ] 27. SFT 与 RL 在推理能力上分别起什么作用（稳定 vs 泛化）？（p160）
- [ ] 28. Flan-PaLM 用了多少任务？为什么原文说它还称不上推理模型？（p160–161）
- [ ] 29. s1 用了多少样本、什么基座模型？它用什么特殊 token 分隔思考与回答？（p162）
- [ ] 30. s1 控制 test-time compute 的两种手法是什么？（p162）
- [ ] 31. DeepSeek-R1-Zero 的起点模型是什么？两类规则奖励分别是什么？（p163–164）
- [ ] 32. DeepSeek-R1-Zero 自己发现了什么规律？它存在什么 cold start 副作用？（p165–166）
- [ ] 33. 写出 DeepSeek-R1 五步训练流程的名称与每步产出。（p167–172）
- [ ] 34. DeepSeek-R1 第 3 步的 800,000 条样本从哪来？前 3 步存在的目的是什么？（p169–172）
- [ ] 35. 步骤 2 得到的纯推理模型在哪些任务上表现不好？为什么需要第 3 步？（p168）
- [ ] 36. Gemma 4 E4B 用哪个 token 开启/关闭推理？写出其 chat template 骨架。（p173）
- [ ] 37. Native reasoning 的核心结论是什么——为什么不再需要 CoT 技巧？（p174）
- [ ] 38. MCoT 的两阶段分别做什么？Llava-CoT 的四个推理阶段是什么？（p175–176）
- [ ] 39. Reason-RFT 的三类奖励分别如何打分？（p177–178）
- [ ] 40. 为什么不加约束时推理 LLM 会生成过长的推理 trace？（p179）
- [ ] 41. Chain-of-Draft 的「5 个词」是硬约束吗？它的两个代价是什么？（p179–180）
- [ ] 42. Kimi k1.5 的长度惩罚遇到了什么问题？怎么解决？（p181）
- [ ] 43. O1-Pruner 如何定义长度奖励的基准？如何避免「一味求短」？（p181）
- [ ] 44. L1 的做法与上面两者有何本质不同？（p181）
- [ ] 45. Qwen3 的 `/think` 与 `/no_think` 机制叫什么？（p181–182）
- [ ] 46. 潜空间推理要绕过显式 CoT 的哪个具体开销？（p182–183）
- [ ] 47. Chain-of-Continuous-Thought 用什么 token 标记思考起止？在 `<eot>` 前会产出 token 吗？（p183）
- [ ] 48. CODI 中 teacher 与 student 分别怎么训练？loss 如何构成？（p183–184）

### 4. Memory（p187）

> [!abstract] 全章主线
> 记忆是把 **LLM 升级成 Agent** 的关键模块。本章主线：
> ① **为什么需要记忆**——LLM 是 stateless 的，不跨调用保存信息（p187）；
> ② **类型**——工作记忆 + 三种长期记忆（情景 / 语义 / 程序）+ 参数记忆（p190–191）；
> ③ **[[短期记忆]]**——对话记忆、[[裁剪]]（trimming）、[[摘要压缩]]（summarization）（p191–202）；
> ④ **[[长期记忆]]**——[[RAG]] 与 [[Agentic RAG]]（p203–222）；
> ⑤ **[[上下文工程]]**——写入/选取/压缩/排序上下文（p223–237）。
> 核心判据：**LLM 并不真的「记住」过去的对话，而是我们每次把整段历史显式塞回 prompt**（p193）。

> [!note] 为什么记忆被低估（p187）
> - **LLM 本身是健忘的实体**：本地加载一个 LLM 让它记住你的名字，它做不到——除非显式给它加记忆。
> - ChatGPT / Claude 这类 hosted 产品**不是裸 LLM**，而是「LLM + memory + tools」的增强体。
> - LLM 是 **stateless（无状态）** 的，**信息不在调用之间持久化**。

**三个「没有记忆就做不到」的例子**（p187）：
1. 个人助理 agent 无法记住过去的对话；
2. 编码 agent 无法理解你的整个 codebase；
3. agent 会忘记自己已经执行过某动作，**不断重复执行**。

> [!info] 建议复习原书图表：第 187 页 - 图 4-1
> 一句话概括：与裸 LLM 对话时，它完全不记得上一轮说了什么；
> 核心结论是**「健忘」是 LLM 的固有属性，记忆必须由外部模块提供**。

**本章对「记忆」的广义定义**（p187–188）：
- 不只是「agent 执行期间的全部历史信息」；
- 还包括 **agent-环境交互之外的外部信息**。例如编码 agent 的记忆不只是它修 bug 的动作，还包括**你托管的文档和 issue 页面**。
- 记忆不仅是「记住」，也包括**存储新生成的信息**；
- 还必须做选择：**存什么、怎么存、记什么、忘/删哪部分**——这些选择**直接影响 agent 行为**。

> [!info] 建议复习原书图表：第 188 页 - 图 4-2
> 一句话概括：记忆的更新与使用是迭代过程，包含 query、answer 以及中间步骤及其输出；
> 核心结论是**记忆的输入源远不止对话，还包括 agent 的中间动作与工具输出**。

![[Pasted image 20261125081729.png|464]]

> [!note] 记忆让 agent 能学习与演化（p188–189）
> 底层 LLM 可能一直是同一个，但记忆让 agent **记住过去的错误与失败经验**，在相似任务上更有效；通过与环境交互并**存储反馈**来学习。
> 因此**记忆是 application-specific（随应用而异）的**：实现者既要决定「记什么」，也要决定「怎么记」。

> [!info] 建议复习原书图表：第 189 页 - 图 4-3
> 一句话概括：记忆是 agent 的地基，工具使用与规划都建立在它之上；
> 核心结论是**没有记忆，工具调用与规划都不可能实现——两者都需要跨长 trace 跟踪行为**。

![[Pasted image 20261125082026.png|462]]
#### Types of Memory（p190）

**来源**："Cognitive Architectures for Language Agents"（Sumers et al. 2023, TMLR）提出 agents 中常见的**四类外部记忆**——1 类短期 + 3 类长期（p189–190）。

| 类型 | 人类例子 | Agent 中的对应 | 归类 |
|---|---|---|---|
| **Working memory（工作记忆）** | 决策与推理时临时持有的信息 | **跨 LLM 调用持续存在的数据**，具体就是**不断回喂给 LLM 的 chat history** | 短期 |
| **Episodic memory（情景记忆）** | 记住过去特定事件（如上次生日 party） | **agent 迄今采取的具体动作及其结果** | 长期 |
| **Semantic memory（语义记忆）** | 关于世界的知识（如法国首都是巴黎） | **查询外部数据库**，如 Wikipedia 或你正在写的 codebase | 长期 |
| **Procedural memory（程序记忆）** | 记住做事的模式（如用 Python 写代码） | **藏在参数里的信息（parametric memory）** 或 **跨调用持久存在的 system prompt** | 长期 |

> [!info] 建议复习原书图表：第 191 页 - 图 4-4
> 一句话概括：单次 agent 会话中 working / procedural / episodic / semantic 四种记忆各自如何被使用与解释；
> 核心结论是**这四类不是互斥的数据库，而是同一批信息的四种「用法视角」**。

![[Pasted image 20261125082256.png|454]]

**工作记忆的严格定义**（p190）：**容量有限的系统，临时持有决策与推理所需的信息**。

**参数记忆（[[参数记忆]]）**（p191）：
- LLM 即使没有外部记忆模块，也在训练中保留了一定信息（问「法国首都是哪」能答出巴黎）——答案**包含在模型参数中**，模型试图把它检索出来。
- 技术上**可以通过 SFT 向 LLM 注入信息**，但原文警告：**这并不稳定**，因为事先无法确定哪些信息被显式保留、哪些被错误重构。

> [!warning] 易错点：记忆类型 ≠ 存储方式（p191）
> 原文明确：这些记忆类型**不一定按类型分开存储**。取决于实现，它们可以是**一大堆混在一起的信息**，也可以是**为特定任务和动作分开存放的不同数据库**。
> 答题时不要说「情景记忆一定要存成一个库」。

#### Short-Term Memory（p191）

**定义**（p191）：agent 关于**近期交互**的信息，典型是**正在进行的用户对话**或 **LLM 自身的行为**。没有它，LLM/agent 就不知道之前说了什么。

**反面示例**（p191–192）：
```python
from illustrated_agents.chapters.ch2 import LLM, TinyAgent

# Gemma 3 12B (no native thinking or tool calling)
llm = LLM(model="gemma3:12b")

ch_2_agent = TinyAgent(llm=llm)
response = ch_2_agent.run("Hi! We are Maarten and Jay, authors of 'An Illustrated Guide to AI Agents'.")

response = ch_2_agent.run("Hi! What are our names?")
print(response)
```
```
"I do not know what your name is, as you have not told me!"
```

> [!note] 关键结论（p192）
> 每次只用 query 直接查询 LLM，它**都从空白状态开始（starts from a blank slate）**。历史必须由你通过 **message 结构**自己填进去。

##### Conversation Memory（p192）

**机制**（p192–193）：
- 对话历史作为生成回复的 **context**，格式是 messages，**区分 system prompt、user query、LLM answer**（图 4-5）。

![[Pasted image 20261125082536.png|447]]
- 每次 user 或 assistant 回复后 messages 都被更新，并**回喂给 LLM 作为下一次 query 的输入**（图 4-6）。
![[Pasted image 20261125082729.png|366]]

> [!warning] 最重要的一句话（p193）
> LLM **并不真正「记得」过去的对话**，而是我们**把整段对话历史显式插入 prompt，告诉它之前聊了什么**。
> 这是理解全部短期记忆技术的基石。

> [!info] 建议复习原书图表：第 193–194 页 - 图 4-5 / 4-6
> 一句话概括：4-5 展示对话如何用 JSON messages 表示；4-6 展示「历史 + 当前 query」一起喂给 LLM；
> 核心结论是**query 本身不会触发 LLM 回忆过去——是历史被显式塞进了 prompt**。

**Memory 模块代码（p194）**：
```python
class Memory:
    """Simple memory module to store conversation history."""

    def __init__(self):
        self.messages = []

    def add(self, role: str, content: str, tool_call: dict | None = None, **kwargs) -> None:
        """Add a message to memory."""
        message = {"role": role, "content": content}

        # Tool call
        if tool_call:
            message["tool_calls"] = [tool_call]

        # Append message to memory
        self.messages.append(message)

    def get_messages(self) -> list[dict]:
        """Get all messages."""
        return self.messages
```
- 只有两个方法：`.add` 与 `.get_messages`。
- 预留了 `tool_call` 字段（**第 5 章工具调用时用**）。

> [!warning] 原文笔误（p194）
> 原文列举 TinyAgent 中的角色写入规则时写作：
> ```
> User’s query: memory.add("assistant", USER_QUERY)
> ```
> 此处 role 应为 **`"user"`**，写成 `"assistant"` 与下方 `TinyAgent.run` 的实现（`self.memory.add("user", task)`，p195）**直接矛盾**。
> 按原文如实标注，实现以 p195 的代码为准。

**集成进 TinyAgent（p194–195）**：
```python
from illustrated_agents.chapters.ch2 import Trajectory

class TinyAgent:
    """A minimal, modular, and educational agent framework."""

    def __init__(self, llm: LLM, memory: Memory):
        self.llm = llm
        self.memory = memory
        self.tools = None    # Chapter 5: Add Tools
        self.planner = None  # Chapter 6: Add Planning
        self.trajectory = Trajectory()

    def run(self, task: str) -> str:
        """Run the agent on a task."""
        self.memory.add("user", task)
        self.trajectory.initialize(task)
        return self._step()

    def _step(self) -> str:
        """Perform a single step."""
        response = self.llm.generate(self.memory.get_messages())
        self.memory.add("assistant", response.content)
        self.trajectory.add(response)
        return response.content

    def _execute_action(self, action: str) -> str | None:
        """Execute a tool action."""
        return f"Executed action: {action}"   # Placeholder
```
关键两处：`run` 与 `_step` 中调用 `self.memory.add` 记录历史，`_step` 中用 `self.memory.get_messages()` 把**完整上下文**交给 LLM。

**验证（p195–196）**：
```python
memory = Memory()
agent_with_memory = TinyAgent(llm=llm, memory=memory)

first_response  = agent_with_memory.run("Hi! We are Maarten and Jay, authors of 'An Illustrated Guide to AI Agents'.")
second_response = agent_with_memory.run("Hi! What are our names?")
print(second_response)
```
```
"Your names are **Maarten and Jay**."
```
`agent_with_memory.memory.get_messages()` 返回 4 条：user（自我介绍）→ assistant → user（"Hi! What are our names?"）→ assistant（"Your names are **Maarten and Jay**."）。

**上下文窗口（[[上下文窗口]]）的约束（p196–197）**：
- **context window** = LLM 能处理的**最大 token 数**，**同时计入 input 与 output token**（图 4-7）。
![[Pasted image 20261125082938.png|468]]
- 原文示例：一条短 query + answer 共 **13 tokens**，而窗口上限是 **8,192**（图 4-8）。剩余空间可用于额外信息或第 3 章讲的 reasoning token。

![[Pasted image 20261125082953.png|498]]

> [!info] 建议复习原书图表：第 196–197 页 - 图 4-7 / 4-8 / 4-9
> 一句话概括：4-7 区分 context window（上限）与 context length（实际长度）；4-8 展示未使用的窗口空间；4-9 展示超窗口的后果；
> 核心结论是**输入就已经超过窗口时会完全无法生成；输出超窗则答案被截断**。

![[Pasted image 20261125083104.png|538]]

> [!warning] 双重失效模式（p197）
> 1. 对话历史过大装不进窗口 → **答案被截断**，或**整个 prompt 根本无法处理**；
> 2. **即便装得下**，塞进 prompt 的信息越多，LLM **越难 attend 到所有内容**（引 RULER，Hsieh et al. 2024）。
> 因此**不能总是把完整对话历史放进 prompt**——这正是 trimming / summarization 的动机。

##### Trimming（p198）

**机制**（p198）：消息增长到窗口装不下时，**直接删掉最早若干轮交互**直到装得下（图 4-10）。

![[Pasted image 20261125083224.png|508]]

> [!info] 建议复习原书图表：第 198 页 - 图 4-10
> 一句话概括：只保留最近若干轮会话，而不是完整历史；
> 核心结论是**trimming 是有损压缩——被删掉的信息可能与未来 query 高度相关**，这是短期记忆最典型的[[信息丢失]]来源。

**代码（p198）**：继承 `Memory`，只改 `add`，保留 system 消息 + 最近两轮（4 条消息）：
```python
class TrimmingMemory(Memory):
    """Memory that keeps only the last two user/assistant turns."""

    def add(self, role: str, content: str, **kwargs) -> None:
        # 先用父类逻辑加入新消息
        super().add(role, content, **kwargs)

        # 再保留 system 消息 + 最近两轮（4 条消息）
        system = [m for m in self.messages if m["role"] == "system"]
        turns  = [m for m in self.messages if m["role"] != "system"]
        self.messages = system + turns[-4:]
```

**验证（p199）**：连问 4 个问题（`"Hi! I'm reading 'An Illustrated Guide to AI Agents'."` / `"There are many flamingos in this book, why?"` / `"What is 1+1?"` / `"What is 2+2?"`）后，`get_messages()` 只剩最后两轮：
```python
[
    {'role': 'user',      'content': 'What is 1+1?'},
    {'role': 'assistant', 'content': "1 + 1 = 2\n\nIt's a classic!"},
    {'role': 'user',      'content': 'What is 2+2?'},
    {'role': 'assistant', 'content': '2 + 2 = 4! \n\nJust keeping the math train rolling, I see!'}
]
```

> [!warning] 反直觉：trimming 后旧话题仍可能「泄漏」回来（p199）
> 原文提醒：你可能会在保留的消息里**看到 book 或 flamingos 被提及**——因为信息可以**通过 assistant 自己的输出继续流动**（assistant 反复提到它）。
> 记忆窗口的演进：**Turn 1 无记忆 → Turn 2 有 turn1 → Turn 3 有 turn1+2 → Turn 4 只有 turn2+3**。
> 这意味着「删掉历史」并不等价于「消除话题影响」。

> [!note] 必须保留原始轨迹（p199）
> agent 的记忆可能被剥离或处理过，因此**原始对话必须另行保存在 trajectory 中**：
> ```python
> from illustrated_agents.utils import TrajectoryViewer
> TrajectoryViewer(agent.trajectory)
> ```
> 它给出 turn 1–4 的完整视图。

> [!warning] 前瞻提醒（p200）
> 后面章节中 **user 与 assistant 角色并不总是交替出现**；更自主的 agent（第 6 章）会出现**连续多轮只有 assistant 角色**的情况。
> 因此「按 4 条消息裁剪」这种硬编码在自主 agent 上会失效——需要按 turn 而非按 message 计数。

##### Summarization（p200）

**机制**（p200）：用**另一个 LLM**去总结对话历史；**每轮对话结束后**由同一个或另一个 LLM 做总结，并**合并进完整摘要**（图 4-11）。

> [!info] 建议复习原书图表：第 200–201 页 - 图 4-11 / 4-12
> 一句话概括：4-11 每轮摘要被合并进一条长摘要；4-12 摘要与 query 一起给 LLM；
> 核心结论是**摘要只是「更慢地」填满上下文窗口，并没有根治问题**。

![[Pasted image 20261125083322.png|435]]

![[Pasted image 20261125083344.png|486]]

**三种摘要策略**（p201）：

| 策略 | 做法 | 特点 |
|---|---|---|
| Stacking（堆叠） | 每轮追加一条新摘要，拼成越来越长的摘要串 | 仍会慢慢填满窗口 |
| Sliding window（近 N 轮） | 只总结**最近 5 轮**对话 | 平衡旧信息（已摘要）与新信息（未压缩），见图 4-13 |
| Rolling（滚动更新） | 只维护**一条**摘要，每轮让 LLM **更新它** | 最省 token；反复压缩可能丢失重要信息 |

> [!info] 建议复习原书图表：第 201 页 - 图 4-13
> 一句话概括：turn 1–5 被摘要、turn 6 保留原文；
> 核心结论是**「旧信息已压缩 + 新信息未压缩」是实践中最好用的折中**。

![[Pasted image 20261125083406.png|523]]

> [!warning] 摘要的二次压缩风险（p200）
> 摘要堆叠本身也会填满窗口；若再对摘要做摘要，**可能压缩过头、删掉重要信息**。
> 同时（p203）维护历史本身就很困难——必须判断「什么重要」：完整历史、近期历史，还是摘要版本？**短对话用完整历史可以，长动作序列不行**。

**代码（p201–202）**：
```python
class SummarizationMemory(Memory):
    """Memory that compresses past turns into a running summary via an LLM."""

    def __init__(self, llm: LLM):
        super().__init__()
        self.llm = llm

    def add(self, role: str, content: str, **kwargs) -> None:
        super().add(role, content, **kwargs)

        # 每完成一轮（assistant 回复后）更新滚动摘要
        if role == "assistant":
            summary = ""
            conversation = ""
            for message in self.messages:
                if message["role"] == "system":
                    summary = message["content"]
                else:
                    conversation += f"{message['role']}: {message['content']}\n"

            prompt = f"""Update the summary with the new conversation.

Summary: {summary}

Conversation:
{conversation}
Output the updated summary only."""
            response = self.llm.generate([{"role": "user", "content": prompt}])
            self.messages = [{"role": "system", "content": response.content}]
```
- 用 **system 角色承载摘要**，以便与 user/assistant 对话区分（p201）。
- 假设 **user 后必接 assistant**。

**验证（p202）**：
```python
memory = SummarizationMemory(llm=llm)
agent = TinyAgent(llm=llm, memory=memory)
response = agent.run("Hi, my name is Sarah. Why are flamingos pink?")
```
`get_messages()` 只剩一条 system 消息，内容是摘要（火烈鸟因食物中的**类胡萝卜素 carotenoid** 沉积在羽毛而变粉，颜色深浅取决于摄入量）。

> [!warning] 副作用（p202）
> 因为 `.run` 期间就做了摘要，**原始 response 不会留在 agent 记忆里**；要看完整对话必须用 `TrajectoryViewer(agent.trajectory)`。
> 这也解释了为什么 **trajectory 与 memory 必须分开**。

> [!tip] 短期记忆复习建议
> 三个类的继承关系要能默写：`Memory` → `TrimmingMemory`（改 `add`，`turns[-4:]`）→ `SummarizationMemory`（改 `add`，assistant 轮后调 LLM 重写 system 摘要）。
> 共同点：**都是只重写 `add` 方法**，对外接口 `get_messages()` 不变——这是可插拔记忆模块的设计要点。

> [!info] WHAT WE BUILT（p209，原文小节里程碑）
> ```
> TinyAgent/
> ├── agent.py      ← Updated（把 Memory 集成进 TinyAgent）
> ├── llm.py        ← Updated（新增 EmbeddingModel 用于生成 embeddings）
> ├── memory.py     ← New（同时包含短期与长期记忆）
> └── trajectory.py
> ```

#### Long-Term Memory（p203）

**动机**（p203）：对话历史与 agent 已执行动作越来越多 → 需要长期记忆。其用途**不限于对话历史**，还包括**专有或外部知识**。
- 形式：维护**一个或多个可被查询的外部数据库**。
- 内容两类：
  - **episodic（情景）**：agent 过去的 trace 或状态；
  - **semantic（语义）**：与 agent 行为无关、属于应用上下文的信息，如**组织文档**。

##### Retrieval-Augmented Generation（p203）

[[RAG]]（Lewis et al. 2020, NIPS'20）两大阶段：**ingestion（ ingestion 入库）** 与 **inference（推理）**。

**Ingestion 阶段**（p203–204，图 4-14）：
1. 外部数据（通常是**非结构化文本**）→ 嵌入为数值表示；
2. 存入数据库（**向量数据库**）。
- 用 **embedding model（嵌入模型，LLM 的一个特殊变体）**把文本转成**捕获语义的数值向量（embeddings/vectors）**；
- 该模型被训练成：**语义相近的词/短语 → 表示也相近**。
- 这个外部数据库**就是 LLM 的[[长期记忆]]**，可被查询相关信息。

![[Pasted image 20261126004923.png|448]]

**Inference 阶段四步**（p204–205，图 4-15）：

| 步骤 | 内容 |
|---|---|
| 1 | 用**入库时同一个** embedding model 嵌入用户 query |
| 2 | 把 query embedding 与外部数据库比较，**抽取最相关条目** |
| 3 | 把相关条目与 query **组合进 prompt**（告诉 LLM「你有这些上下文可用」） |
| 4 | 用增强后的 prompt 生成输出 |

- **relevancy 的定义**：本例中 = query embedding 与外部 embedding 的**相似度**；也可是 **hybrid（混合）系统**——embeddings 结合传统 **Bag-of-Words** 类方法（p204）。
  - Bag-of-Words（原文脚注 5）：文本的**稀疏表示**，由每个词出现的**频次**构成；因为单个文档只含极小部分总词汇，结果是**大多数元素为 0 的稀疏矩阵**。

![[Pasted image 20261126005001.png|494]]

> [!info] 建议复习原书图表：第 204–205 页 - 图 4-14 / 4-15
> 一句话概括：4-14 入库——文本 → embeddings → 向量数据库；4-15 全流程 retrieval(2) → augmented(3) → generation(4)；
> 核心结论是**RAG 把「长期记忆」外置成可查询数据库，而不是塞进参数**。

> [!note] RAG 与[[幻觉]]（p204）
> RAG 常用于**减少幻觉**（LLM 自信地给出错误答案的倾向）：提供你假定为真的外部信息后，LLM 更不容易「编造」。

**代码 1：EmbeddingModel（p205–206）**
```python
import json
import urllib.request

class EmbeddingModel:
    """Generate embeddings."""

    def __init__(self, model: str, base_url: str = "http://localhost:11434/v1"):
        self.model = model
        self.base_url = base_url

    def embed(self, text: str) -> list[float]:
        """Convert text into a numerical vector."""
        # POST 到 OpenAI 兼容的 /embeddings 端点
        request = urllib.request.Request(
            f"{self.base_url}/embeddings",
            data=json.dumps({"model": self.model, "input": text}).encode(),
            headers={"Content-Type": "application/json"},
        )
        with urllib.request.urlopen(request) as resp:
            response = json.loads(resp.read())
        return response["data"][0]["embedding"]
```
- 选型：**EmbeddingGemma**，Google DeepMind 的 **3.08 亿参数（308-million-parameter）**模型（p205）。
- Ollama 也支持 embedding 模型，所以结构与 `LLM` 类一致（p206）。

**代码 2：余弦相似度（[[余弦相似度]]，p206–207）**
- EmbeddingGemma 对给定输入产出 **768 个值**，每个在 **–1 到 1** 之间。
- 余弦相似度 = **两个 embedding 之间的夹角**；夹角越小 → 越相似。
- 计算：先做**点积**，再**除以两者长度的乘积做归一化**。

$$\text{cosine}(a,b)=\frac{a\cdot b}{\|a\|\,\|b\|}=\frac{\sum_i a_i b_i}{\sqrt{\sum_i a_i^2}\;\sqrt{\sum_i b_i^2}}$$

```python
dot_ab = sum(x * y for x, y in zip(embedding_a, embedding_b))
norm_a = sum(x * x for x in embedding_a) ** 0.5
norm_b = sum(x * x for x in embedding_b) ** 0.5
similarity_ab = dot_ab / (norm_a * norm_b)
```
```
Similarity between A and B: 0.3546779285862413   # "I love flamingos." vs "Dolphins use echolocation."
Similarity between A and C: 0.6386974942657335   # "I love flamingos." vs "Flamingos are pink birds."
```

**代码 3：RAGMemory（p207–208）**
设计步骤：
1. 嵌入所有 agent 无法直接访问的外部文档；
2. 嵌入用户 query；
3. 比较 embedding，构造相似度矩阵；
4. 返回相似度最高的文档；
5. 把这些文档加入 prompt。

```python
from illustrated_agents.chapters.ch4 import Memory

class RAGMemory(Memory):
    """Long-term Memory with RAG."""

    def __init__(self, embedding_model: EmbeddingModel, documents: list[str]):
        super().__init__()
        self.embedding_model = embedding_model
        self.documents = documents
        self.embeddings = [embedding_model.embed(doc) for doc in documents]

    def add(self, role: str, content: str, **kwargs) -> None:
        # 存储前，先用检索到的上下文增强 user query
        if role == "user":
            context = "\n".join(self.search(content))
            content = f"""Context:
{context}

Question: {content}"""
        super().add(role, content, **kwargs)

    def search(self, query: str) -> list[str]:
        """Return the top-k documents most similar to the query."""
        query_embed = self.embedding_model.embed(query)
        scores = [self._cosine(query_embed, embed) for embed in self.embeddings]
        ranked = sorted(range(len(scores)), key=lambda i: scores[i], reverse=True)
        return [self.documents[index] for index in ranked[:3]]

    def _cosine(self, a: list[float], b: list[float]) -> float:
        dot = sum(x * y for x, y in zip(a, b))
        norm = (sum(x * x for x in a) ** 0.5) * (sum(x * x for x in b) ** 0.5)
        return dot / norm
```

> [!warning] 原文不一致（p208）
> `search` 的 docstring 写的是 **"Return the top-k documents"**，但实现里是**硬编码 `ranked[:3]`**，没有可配置的 `k` 参数。
> 这是 docstring 与实现不符，照抄时拿不到可调的 top-k。

**验证（p208–209）**：10 条 Sarah / Ilse 的外部文档（agent 无法直接访问），问 `"What is Sarah's favorite animal?"` → 答 `"Sarah's favorite animal is flamingos."`（正确）。
`get_messages()` 显示 user 消息被改写为：
```
Context:
Sarah favorite animals are flamingos.
Sarah's favorite hobby is rock climbing.
Ilse's favorite animals are dolphins.

Question: What is Sarah's favorite animal?
```

> [!warning] RAG 的双刃（p209）+ 原文文本不一致
> 优点：最小化需要传给模型的上下文。缺点：**无法保证检索到的上下文总是够好**。
> 改进方向：**只接受相似度超过某个最低阈值的文档**，而不是无条件取 top-3（p209）。
> 另注：原文输出的检索文本为 `"Sarah favorite animals are flamingos."`，而 p208 输入的原始文档是 `"Sarah favorite animal is flamingos."`（单数/复数、is/are 不一致）——**属原文示例文本与输出不完全一致**，如实标注。

**MemoryBank（p209–211）**
- Zhong et al. 2024, AAAI 38(17)。把 LLM 的**长期记忆（外部数据库）**而非短期（对话历史）作为记忆机制。
- 核心差异：**记忆被持续更新，通过一个 updating mechanism 选择性保留**。
- 借鉴 **Ebbinghaus Forgetting Curve（艾宾浩斯[[遗忘曲线]]）**：知识衰减常呈**指数曲线**，**每天损失所学的一半**。
- 对策：**[[间隔重复]]（spaced repetition）**——频繁主动回忆，可减缓遗忘速度。

> [!info] 建议复习原书图表：第 210 页 - 图 4-16
> 一句话概括：知识衰减曲线 + 间隔重复对抗衰减；
> 核心结论是**记忆强度应随「是否被检索使用」动态变化**。

- **更新规则**：记忆项被检索并使用 → **在 MemoryBank 中留存更久**；长时间未被检索 → **有可能被彻底移除**（p209–210）。

**MemoryBank 的三种记忆形态**（p210–211）：
1. **Conversation history** —— 原始多轮对话；
2. **Summaries of past events** —— LLM 基于对话历史生成的过去事件摘要；
3. **User's portrait** —— LLM 基于对话历史总结出的**用户人格特质与情绪**。

> [!info] 建议复习原书图表：第 212–213 页 - 图 4-17 / 4-18
> 一句话概括：4-17 MemoryBank 维护事件摘要与用户画像；4-18 完整流水线——query 嵌入 → 检索相关对话轮与摘要 + 用户画像 → 生成答案；
> 核心结论是**被检索到的对话轮会「强化」记忆强度（更不易被删），用户画像则始终作为附加上下文传入**。

![[Pasted image 20261126005320.png|448]]

![[Pasted image 20261126005333.png|435]]

> [!note] RAG 家族（p211）
> 还有 **GraphRAG**、**Multi-modal RAG** 等，各自需要不同的设计考量。
> 前面演示的朴素实现常被称为 **vanilla RAG / naive RAG**。

##### Agentic Retrieval-Augmented Generation（p213）

**核心区别**（p213–214）：

| | Vanilla RAG | Agentic RAG |
|---|---|---|
| 主体 | LLM | **Agent** |
| 检索控制权 | 无——只拿到与 query 相关的信息 | 有——**可访问外部数据库作为 tool，决定检索什么** |
| 检索时机 | 生成前的一次静态步骤 | 动态：**可先检索 → 判断 → 再检索** |
| 数据源 | 通常是向量数据库 | 一个或多个外部数据库（也可 web 搜索、Slack/Gmail 等 API） |

- 原文强调：注意**我们讨论 RAG 时说的是 LLMs，讨论 agentic RAG 时说的是 agents**——这正体现了 agency 与 autonomy（p216）。

> [!info] 建议复习原书图表：第 214 页 - 图 4-19
> 一句话概括：Agentic RAG —— agent 先选择从哪个数据源检索，再决定是生成答案还是继续检索；
> 核心结论是**「检索多少次、从哪检索」变成了 agent 的决策，而非固定流水线**。


![[Pasted image 20261126005724.png|424]]

**单 agent 形态（p214–215）**：
- 本质是 **router（路由器）**：有多个外部知识源，agent 决定用哪一个/哪几个。
- 做法：把知识源与数据库**都注册成 tools**，而不是「生成前跑一次的静态步骤」。
- 可**串行多跳**：从一次搜索提取信息 → 基于此在另一个数据库跑下一次搜索（图 4-20）。

> [!info] 建议复习原书图表：第 215 页 - 图 4-20
> 一句话概括：单个 agent 控制多个检索流程，可跨数据库串行检索；
> 核心结论是**多跳检索让 agent 能根据中间结果调整后续查询**。

![[Pasted image 20261126005835.png|492]]

**多 agent 形态（p215–216）**：
- 多个 agent 都能从外部源抽取信息；通常是**一个能力更强的 agent 协调若干更小的 retrieval agents**。
- 每个小 agent **专精某一类信息或某一知识源**（图 4-21）。
- 外部知识源**不一定是向量数据库**——也可以是 **web search** 或**查询某个 API（如 Slack、Gmail）**（p215）。
![[Pasted image 20261126010033.png|477]]

> [!info] 建议复习原书图表：第 216 页 - 图 4-21
> 一句话概括：多 agent 各自控制不同检索流程；
> 核心结论是**按知识源拆分 agent 可获得模块化与并行能力，代价是成本与调试复杂度**。

**Table 4-1 对比（p216–217）**：

| | Single-agent RAG | Multi-agent RAG |
|---|---|---|
| **Advantages** | **Cost effective** —— 需要的 API 调用更少；**Simpler system** —— 依赖少、更易 debug | **Modularity** —— 可用专精 LLM 且易替换；**Higher accuracy ceiling** —— agent 之间可互相反馈、检查幻觉 |
| **Disadvantages** | **Single point of failure** —— 错误会在无外部反馈下累积；**Lower accuracy ceiling** —— 上下文窗口会被过多数据源与检索结果塞爆 | **Higher costs** —— 多个 agent 并行运行推高成本；**Complexity** —— 更难定位错误来源及其与整体流程的关系 |

> [!warning] 原文表格在纯文本抽取中列错位（p216–217）
> 语料中 Table 4-1 的 Advantages/Disadvantages 与左右两列出现**交错混排**（例如 "Lower accuracy ceiling…" 被拆到 Disadvantages 块的后半）。
> 上表已按语义重排，但**建议对照原书第 216–217 页纸质表格复核**。此处如实标注，未替原文补全任何未出现的条目。

> [!note] 实践建议（p216）
> **先做单 agent 系统作为 baseline**，把复杂度降到最低。

> [!warning] 实现时机（原文 NOTE，p217）
> Agentic RAG 的实现放在 GitHub 仓库的 notebooks 里，**要等第 6 章之后**（当前 TinyAgent 还不自主）；且它依赖第 5 章要讲的 tools。

**A-MEM（p217–220）**
- Xu et al. 2025, arXiv 2502.12110；源自笔记法 **[[Zettelkasten]]（卡片盒笔记法）**。
- Zettelkasten 三要素：**atomicity（原子性）**、**hypertextual notes（超文本笔记）**、**personalization（个性化）**。
  - **Atomicity**：每张 Zettel（笔记）**只含一个知识单元（atom）**；
  - **Hypertextual**：所有笔记互相链接、互相解释或扩展；
  - 二者结合形成**互联的笔记网络**（图 4-22）。

> [!info] 建议复习原书图表：第 218 页 - 图 4-22
> 一句话概括：每张 Zettel 只有一个主题（原子性）并可链接到其他笔记；
> 核心结论是**原子化是「可链接」的前提——一条记忆只承载一个单元才能被精确复用**。

![[Pasted image 20261126010120.png|581]]

**一张 A-MEM 笔记（= 一条记忆）包含（p217–218）**：
1. 与环境的原始交互（**一个 turn**）；
2. 交互的 **timestamp**；
3. LLM 生成的 **keywords**（捕捉关键概念）；
4. LLM 生成的 **tags**（分类）；
5. LLM 生成的 **contextual description**。

- 只聚焦「单次交互」→ 满足 **atomicity**（p218）。
- **除 timestamp 外全部拼接后**嵌入，为整条笔记生成**单一 embedding**；**timestamp 保留为 metadata 供查询**（图 4-23）。

> [!info] 建议复习原书图表：第 219 页 - 图 4-23
> 一句话概括：一条 A-MEM 笔记 = 一个 turn，被整体嵌入；
> 核心结论是**整条笔记共用一个 embedding，因此检索粒度 = 单次交互**。

![[Pasted image 20261126010344.png|496]]

**A-MEM 的演化式链接流程（p219–220）**：
1. 用新笔记的 embedding 做**相似度检索**，取 **Top-K** 条已有记忆；
2. 让 **LLM 决定**这些候选中哪些应与新记忆建立链接；
3. 链接建立后，**让 LLM 更新**（新记忆及被链接旧记忆的）**tags、keywords、description**；
4. 形成**演化式数据库**：新记忆链接旧记忆，**旧记忆也被反向更新以与新记忆对齐**（图 4-24）。
- 检索时：**链接本身也参与检索**——agent 可选择取回所有与被检索笔记有链接的笔记（p220）。

> [!info] 建议复习原书图表：第 220 页 - 图 4-24
> 一句话概括：A-MEM 的 RAG 式流水线——search / retrieve / update / add 四步形成闭环；
> 核心结论是**记忆不是只增不改的日志，而是会被新记忆反向改写的演化网络**。

![[Pasted image 20261126010602.png|445]]


![[Pasted image 20261126010836.png|687]]

**Search-o1（p220–223）**
- Li et al. 2025, arXiv 2501.05366。
- 出发点：不是「检索后塞进 prompt」，而是**在 LLM 的推理过程中检索并使用信息**（p220–221）。
- 即：**提供给 LLM 的信息** vs **在思考阶段检索到的信息**，两者的区别。
- 用特殊 token 标记（p220）：
  - `<|begin_search_query|>` / `<|end_search_query|>` —— 发起检索；
  - `<|begin_search_result|>` / `<|end_search_result|>` —— 标记检索结果。

> [!info] 建议复习原书图表：第 221 页 - 图 4-25
> 一句话概括：Agentic RAG 发生在推理 trace 中间，检索结果被插入思考过程；
> 核心结论是**把检索嵌进 reasoning 可在单次调用内自主完成，而不必在多次调用间迭代**。

![[Pasted image 20261126011236.png|544]]

- 机制：借助**同步检索工具（synchronous retrieval tools）与结构化模型调用**，模型可**迭代精炼推理直到对最终结果有信心**。
- 与常规 agentic RAG 的差异：**在 single call 内自主完成**，而不是跨调用迭代（p221）。

> [!warning] 直接把文档塞进推理 trace 的副作用（p221）
> 检索到的文档**往往很大且含无关信息**，可能**打断推理流（disrupt the reasoning flow）**。

![[Pasted image 20261126011352.png|742]]

**Reason-in-Documents 模块（p221–222）**：
- 输入：**search query + 检索到的文档 + 推理 trace**；
- 作用：把这些信息**浓缩为聚焦的推理步骤**，用 agent 的推理 LLM 处理检索文档，使其**与模型自身的推理 trace 对齐**（align）。
- 对比：常规 agentic RAG 把信息直接丢进 context，**不考虑信息该如何被处理**；Search-o1 则让**同一个推理 LLM**再处理一遍，使信息**契合推理 trace，保持推理流完整**。

> [!info] 建议复习原书图表：第 222 页 - 图 4-26
> 一句话概括：Search-o1 用 LLM 压缩上下文，产出更精简、冗余更少的上下文；
> 核心结论是**「边检索边压缩」优于「先检索再全量塞入」**。

**迭代示例**（p222–223）：问 "Why are flamingos pink?" → 推理中先查 **Wikipedia**，得知与饮食中的特定色素有关 → 推理到需要澄清时，再查另一个外部库（如 **arXiv**）→ 得知是 **carotenoid（类胡萝卜素）色素，常见于 brine shrimp（卤虫）**。
→ 结论：**在信息被检索时就地推理并压缩**，而不是把所有可能相关的信息一股脑塞进 context（p223）。

#### Context Engineering（p223）

**上下文的来源远不止 query**（p223）：

| 来源 | 对应记忆类型 |
|---|---|
| **System prompt** | [[程序记忆]]（核心上下文与规则，定义 agent 应如何行为） |
| **Conversation history** | [[工作记忆]]（user 与 assistant 的对话，也含 LLM 内部 thoughts） |
| **Past experiences** | [[情景记忆]]（工具使用/用户相关事实中的事件、动作、观察） |
| **Retrieved information** | [[语义记忆]]（存在向量数据库中、经 RAG 类技术访问的外部信息） |

> [!info] 建议复习原书图表：第 224 页 - 图 4-27
> 一句话概括：非穷尽地列出可放入 LLM 的信息种类；
> 核心结论是**用户的 query/prompt 只是 LLM 整个 context 的一个子集**。

**「LLM 即函数」视角（p224–225）**：
- 把 LLM 看成一个函数：**输入若干 token（context）→ 处理 → 输出 token**。
- 要优化输出 token，有两条路：① **优化 LLM 本身**（训练/微调）；② **优化输入，即 context**（图 4-28）。

> [!info] 建议复习原书图表：第 225 页 - 图 4-28
> 一句话概括：要么造更好的 LLM，要么喂更好的输入 token；
> 核心结论是**上下文工程把 LLM 当作待优化函数的一部分，优化对象是输入 token 列表**。

**形式化定义**（p225）：[[上下文工程]]（context engineering）= **寻找最优 context，使得给定任务下 LLM 输出质量最大化**。

> [!info] 建议复习原书图表：第 225 页 - 图 4-29
> 一句话概括：prompt engineering 只优化 system/user prompt，context engineering 优化**整个 context**；
> 核心结论是**二者是包含关系：prompt engineering ⊂ context engineering**。

**「上下文窗口够大就不用 RAG 了？」——原文的否定论证（p225–228）**：
- 事实：**Google Gemini 1.5 在 2024 年 2 月已达 100 万 token 上下文窗口**（p225–226）。
- 常见误推：既然窗口这么大，就把数据库整个塞进去，RAG 就没用了。**原文明确反对**。

**证据链**：
1. **Needle-in-a-haystack（[[NIAH]]）测试**（Kamradt 2023）：把一条随机事实（needle）放在长 context（haystack）中间，让模型检索。可遍历不同位置与不同 context 长度来度量长上下文能力（p226）。
2. 图 4-30 显示：**随着 context 变长，检索准确率下降**；**位于 context 中间的信息更难被准确检索**（p226–227）。
3. **但 NIAH 只是检索任务**，不能代表「在数十万 token 上做推理」这类复杂长上下文理解（p227）。

> [!info] 建议复习原书图表：第 227 页 - 图 4-30
> 一句话概括：典型 NIAH 热力图，右上象限（needle 在顶部 + 超长 context）出现性能退化；
> 核心结论是**长上下文本身就会带来检索退化，且退化与信息位置相关**。

4. **RULER benchmark**（Hsieh et al. 2024, arXiv 2404.06654）引入 **multi-hop tracing**、**aggregation** 等超越简单检索的任务：
   → **在 NIAH 上表现好的模型，在 RULER 上随着 context 变长都出现了显著性能下降**（p227–228）。
5. Li, Tianle et al. 2024（arXiv 2404.02060）与 Levy, Mosh et al. 2024（arXiv 2402.14848）得到类似结论：**任意填满上下文窗口会损害性能**。
6. 有人称之为 **[[上下文腐烂]]（context rot）**（Hong, Kelly et al., Chroma, July 2025, research.trychroma.com/context-rot）。

> [!warning] 三重理由拒绝「塞满上下文」（p228）
> 1. 即使全是高质量信息，LLM 也**难以在海量信息中筛选**；
> 2. **成本与延迟**：200 万 token 全塞进去，LLM 必须处理所有 token → **延迟显著上升**；**加长 context 需要更多 VRAM → 成本上升**；
> 3. 原文定性：**"just dumping everything in the context is a recipe for failure"**。

> [!info] 建议复习原书图表：第 228 页 - 图 4-31
> 一句话概括：context engineering 是「 strategically 选择并摆放信息」，而非填满窗口；
> 核心结论是**目标 = 在正确的位置、以正确的格式、放入正确的信息**。

**双向边界（p228–229）**：
- 信息**太多或太不相关** → 算力成本上升、性能下降；
- 信息**太少或形式低效** → LLM 无法真正理解上下文。
- 定性：**上下文工程在很大程度上是一个架构问题（architectural problem）**，需要高效跟踪、存储与检索所有既有与新建信息（p229）。

> [!tip] 可用于上下文工程的既有记忆技术
> 原文点名两个（p229）：
> - **MemoryBank** —— 动态调整记忆重要性，只保留对对话真正重要的记忆；
> - **Search-o1** —— 压缩检索到的上下文，只回传相关部分、**不带噪声**。
> 二者都特别适合信息流变复杂的上下文工程场景。

##### Context Engineering for Multi-Agent Systems（p229）

**难点**（p229）：不只要管理主 agent 的 context，**系统中所有其他 agent 的 context 都要管理**；而且**agent 之间的交互本身也属于这些 agent 的共享 context**。

**解法：用小 agent 分担 context「负担」**（p229）：
- 用**更小的 agent + 更小的 LLM**处理特定任务 → 部分 context 被隔离处理 → **把算力留给主 agent（orchestrator agent，编排 agent）**。
- 小/专精 agent 的优势：**context 更小更可控、职责清晰、更易测试与调试**。
- 系统级收益：**通过拆分任务提升可靠性**，避免一个 agent 同时应付多种任务与 context。
- 实例：原文提到的 **deep research agent** 中使用了 **summarization agent** 协同工作（第 8 章详述多 agent 系统）。

> [!note] 与「isolate」策略的对应
> 本节实质是上下文工程四策略中的 **isolate（隔离）**：**把上下文切分给不同的 agent/子流程，避免单个上下文被塞爆**。

##### Optimizing the Context（p229）

> [!tip] 四策略映射（便于对照业界通用说法）
> | 业界通用策略 | 本小节对应标题 | 页码 |
> |---|---|---|
> | **Write（写入）** | Context tracking and storage | p229 |
> | **Select（选取）** | Context selection | p230 |
> | **Compress（压缩）** | Context compression | p232 |
> | **Isolate（隔离）** | Context Engineering for Multi-Agent Systems | p229 |
> | （原文额外一项） | **Context ordering（排序）** | p236 |
> 注意：原书并未使用 write/select/compress/isolate 这套术语，上表是**为复习做的映射**，术语以原书为准。

###### Context tracking and storage（p229）

**要点**（p229–230）：给 agent 上下文之前，必须先**跟踪并存储**它。
- 最相关的是 **episodic memory**（agent 迄今采取的动作），而它与 **agent 的对话历史**高度相关（对话历史往往捕获了 agent 的动作）。
- 但**不止于 event traces**，还包括**外部知识源**（如专有数据库快照）。

**需要事先决定「跟踪什么信息」的清单（p230）**：

| 类别 | 可跟踪项 |
|---|---|
| **Agent behavior** | agent（及 subagent）的工具使用、工具输出与中间结果、(sub)agent 之间的交互、内部推理步骤、对话历史、失败/成功 |
| **User behavior** | 用户意图（显式请求与目标）、用户反馈（编辑、批准、拒绝） |
| **Knowledge sources** | 专有数据库**快照**（为了可复现与审计）、外部文档（RAG、API 等）、**结构化产物**如 `PLAN.md`、`REQUIREMENTS.md` |
| **System-level** | 配置（LLM 超参数、可用工具等）、策略（guardrails、约束等） |

- 原文提醒：这些**只是例子**；实践中并非全部有用，同时**还必须纳入隐私与安全约束**（p230）。
- 价值：跟踪这些上下文**有助于传达用户意图并调试复杂系统**（p230）。

###### Context selection（p230）

**RAG 是最典型的选取手段**（p230–231）。进一步改进手段：

**1. Reranker（[[重排序]]，p231–232）**
- 问题：RAG 中文档通常被切成**句子或段落**以隔离信息、保持单一主题；但一次检索会返回**一批文档**。例如查 "causes of climate change"，可能返回 greenhouse gases、industrial activity、deforestation 三篇——它们**相关但不直接回答问题**。
- 做法：reranker（常是一个语言模型）**同时接收 query 与已检索文档**，基于它们**彼此之间的相关性以及与 query 的相关性重新排序**（图 4-32）。
- 优势：因为给了每个候选文档作为额外上下文，reranker **只需处理远少于全库的文档**；重排后可**只保留最相关的**。

> [!info] 建议复习原书图表：第 231 页 - 图 4-32
> 一句话概括：Reranking 优化的是「候选结果集」的顺序；
> 核心结论是**先粗召回、再精排序，是比「一次检索到位」更实用的两段式选取**。

- 典型场景：**deep research**——可能找到数千篇相关论文，reranking 把数量压下来（p232）。

**2. 其他选取手段（p232）**
- **结构化输出**：把 agent 响应拆成逻辑部分，只保留必要组件；
- **业务规则（business rules）**：给某些信息固定加权，使其始终进入 context（类似 system prompt）；
- **为正确的 agent 选正确的 context**：跨多个专精 agent **隔离 context**，使每个 agent 只聚焦于问题的一小部分（p232）。

###### Context compression（p232）

**目标**（p232）：上下文工程的核心是「放什么 + 放多少」的平衡，因此**尽可能压缩上下文**是重要策略。

**手段 1：LLM 摘要**（p232）
- 用 LLM 对对话历史做摘要（本章开头讲过）；
- 如 Search-o1 那样，用 LLM **摘要检索到的文档**。

**手段 2：减少冗余 —— MMR（p232–235）**
- 问题：即便经过 reranker，**top-5 结果可能彼此高度相似**；它们合起来的信息量**小于各部分之和**（因为内容重复）。我们想要的不是「最相关的文档」，而是**每条都带来新信息的文档**。
- 技术：**[[MMR]]（Maximal Marginal Relevance）**（Carbonell & Goldstein 1998, SIGIR），用**预计算的 relevance vector（相关性向量）+ redundancy matrix（冗余矩阵）**平衡文档多样性。

三步：
1. 计算**检索文档 embedding 与 query embedding 的相似度** → 得到 **relevance vector**（每个文档一个值）（图 4-33）；
2. 计算**检索文档两两之间的相似度** → 得到 **redundancy matrix（冗余矩阵）**，用于丢弃与已选文档过于相似的文档（图 4-34）；
3. 迭代地用 relevance vector 与 redundancy matrix 选出「**与 query 足够相似、但与其他已选文档不相似**」的文档（图 4-35）。

$$\mathrm{MMR}=\arg\max_{d}\Big[\lambda\cdot \mathrm{Sim}(d,q)-(1-\lambda)\cdot \max_{d'\in S}\mathrm{Sim}(d,d')\Big]$$

- **λ（lambda）参数**：决定**多样性 vs 相关性的权重，λ 越高 → 多样性越高**（p234）。
- 推演（p234–235）：初始未选任何文档 → 先选 relevance vector 中分最高的 **document 1**；把 relevance vector 乘 λ；对其余文档的得分**减去 (1–λ) × redundancy vector**（redundancy vector 取「与已选文档相似度的最高分」）→ 选出 **document 3**；下一轮 redundancy vector 取「与 doc1 或 doc3 中**较高者**」的相似度。原文示例中把 **5 篇降到 3 篇**。

> [!info] 建议复习原书图表：第 233–235 页 - 图 4-33 / 4-34 / 4-35 / 4-36
> 一句话概括：4-33 相关性向量（query↔文档）；4-34 冗余矩阵（文档↔文档）；4-35 MMR 公式；4-36 用冗余向量选出下一个「最多样且最相关」的文档；
> 核心结论是**MMR 用「相关性 − (1−λ)×冗余」的贪心迭代，实现「不重复又有用」的文档子集选择**。

**手段 3：去重（p235–236）**
- MMR 只是压缩手段之一，不限于用 LLM 直接压缩文档——也可以**直接忽略彼此过于相似的文档**；
- **deduplication（去重）技术**可移除本质上是重复内容的 context。

###### Context ordering（p236）

**[[lost-in-the-middle]] 现象**（p236）：
- 早期研究（Liu, Nelson F. et al. 2023, arXiv 2307.03172）发现：LLM **更关注 prompt 的开头与结尾**，因此**容易丢失中间的信息**。

> [!info] 建议复习原书图表：第 236 页 - 图 4-37
> 一句话概括："Lost in the Middle" 论文原图标注版，展示信息位于 context 中部时性能下降；
> 核心结论是**重要的信息不要放在 context 中间**——摆放位置本身就是上下文工程的一部分。

**与人类认知的类比（p236）**：**serial-position effect（序列位置效应）**（Murdock 1962, J. Exp. Psychol. 64(5):482）——人对一系列项目**首项（primacy effect）与末项（recency effect）回忆最好，中间项最差**。
- 上下文工程有助于缓解该问题，因为**该现象主要出现在长上下文而非短上下文**（p236）。

> [!tip] 与 [[KV缓存]] 的关系（本部分原文未涉及，自行扩展）
> 本部分（p122–238）**完全没有讨论 KV cache 层面的优化**（如 prefix caching / prompt caching）。
> 原文讨论的压缩手段是**语义层**的（trimming、summarization、MMR、rerank），不涉及 attention KV 的复用。
> 复习时可自行把「上下文工程」与 [[KV缓存]] 复用策略（稳定前缀放前面、避免频繁改动前置内容）联系起来，但**不要把它归到本书内容里**。

##### Context As the Specification（p237）

**核心观点**（p237）：上下文工程要求一次**思维转变**——给 agent 的 context **不只是给 agent 的沟通工具，也是给你同事/合作者的沟通工具**。
- 具体来说：**query、`PLAN.md`、`REQUIREMENTS.md`、codebase 等全部构成「传达你意图」的工具**。
- 例子：让编码 agent 全自动开一个 PR，**只检查代码本身是不够的**——初始 query、`PLAN.md` 等**都是这个 PR 的初始规格说明（specification），也必须被跟踪**。

> [!note] 因此：**可以把 agent 的 context 视为你的 feature 的规格说明**（p237）。
> agent 越自主，就越需要通过 context **跟踪其行为意图**。

**prompt engineering vs context engineering 的定位差异（p237）**：

| | Prompt engineering | Context engineering |
|---|---|---|
| 面向 | **user-facing（面向用户）** | **developer-oriented（面向开发者）** |
| 要求 | 写好提示 | 必须**仔细沟通「为什么」agent 要执行某任务**；「为什么」的起点是**用户意图** |

**为什么必须保留输入（p237）**：
- 原文的反问：我们把函数（LLM）的**输入丢掉、只保留输出**，这有多奇怪？
- 价值：① **可复现性**；② **沟通**——让你理解 agent 为何选择某些工具、执行与输出；③ **透明度即调试工具**。

**领域特异性（p237）**：
- 给 agent 的 context **在不同用例之间差异巨大**：**health care 与 law 需要的 context 完全不同**。
- 因此**不存在单一的上下文工程框架**，开发者必须考虑自己的**领域专属知识源**：医疗的**患者数据**、学术的**研究论文**。

#### Summary（p237）

> [!abstract] 第 4 章收束
> 1. **短期记忆**：对话历史 + 压缩手段（trimming / summarization）。原文特别提醒：短期记忆是重要但**常被低估**的组件（p237）。
> 2. **长期记忆**：**RAG**（MemoryBank）与 **Agentic RAG**（A-MEM、Search-o1）。这些方法**常受人类记忆系统启发**，可能包含**记忆衰减**或**判断什么重要**的机制（p237–238）。
> 3. **上下文工程**：从「人手工写 prompt」演进为「整个上下文窗口都需要仔细设计」；context **远不止 user prompt**，还包含前述所有记忆形式，甚至**工具**（p238）。
> 4. 衔接：**第 5 章工具**（如何调用及最佳实践）→ **第 6 章规划与反思**（记忆在其中扮演重要角色）（p238）。

> [!tip] 第 4 章复习建议
> 1. 默写四个记忆类的继承链与各自 `add` 的改动点；
> 2. 画 RAG 的 ingestion(1 步) + inference(4 步) 流程图；
> 3. 用一句话说清 vanilla RAG → agentic RAG → Search-o1（推理中检索 + Reason-in-Documents 压缩）的演进；
> 4. 背下上下文工程的四策略映射（write / select / compress / isolate + ordering）与每章反面证据（NIAH、RULER、context rot、lost-in-the-middle）。

#### 复习检查清单：第4章

> [!question] 自测（合上书能答出才算过关）
- [ ] 1. 为什么说 LLM 是 stateless 的？ChatGPT/Claude 为什么不健忘？（p187）
- [ ] 2. 举出原文三个「没有记忆就做不到」的 agent 场景。（p187）
- [ ] 3. 本章对记忆的广义定义包含哪两类信息？（p187–188）
- [ ] 4. 记忆为什么是 application-specific 的？（p188–189）
- [ ] 5. 四类外部记忆分别是什么？各自在 agent 中对应什么？（p189–190）
- [ ] 6. Working memory 的严格定义是什么？在 LLM 中具体指什么？（p190）
- [ ] 7. 什么是 parametric memory？用 SFT 注入信息有什么风险？（p191）
- [ ] 8. 为什么说记忆类型不等于存储方式？（p191）
- [ ] 9. 裸 TinyAgent 连续两次 run 为什么答不出名字？原文怎么解释？（p191–192）
- [ ] 10. 对话记忆的核心机制一句话怎么表述？（p193）
- [ ] 11. `Memory` 类有几个方法？`tool_call` 字段是给哪一章用的？（p194）
- [ ] 12. p194 原文在角色写入规则上有什么笔误？正确写法是什么？（p194–195）
- [ ] 13. TinyAgent 的 `run` 与 `_step` 各自如何调用 memory？（p195）
- [ ] 14. context window 与 context length 的区别是什么？原文示例的 13 / 8,192 指什么？（p196）
- [ ] 15. 对话历史过大有两种失效模式，分别是什么？（p197）
- [ ] 16. 为什么「塞得进窗口」仍然不等于「应该塞进去」？（p197）
- [ ] 17. Trimming 的做法是什么？`TrimmingMemory` 保留了哪几部分消息？（p198）
- [ ] 18. trimming 后旧话题为何仍可能出现在消息里？四轮的记忆窗口如何演进？（p199）
- [ ] 19. 为什么必须单独保留 trajectory？用什么工具查看？（p199）
- [ ] 20. 为什么「按 4 条消息裁剪」在自主 agent 上会失效？（p200）
- [ ] 21. Summarization 的三种策略分别是什么？各自代价是什么？（p200–201）
- [ ] 22. `SummarizationMemory` 为什么用 system 角色承载摘要？（p201）
- [ ] 23. 为什么摘要化之后原始 response 不在记忆里？（p202）
- [ ] 24. 维护对话历史时必须判断的「什么重要」包含哪几种选择？（p203）
- [ ] 25. RAG 的 ingestion 与 inference 分别做什么？inference 四步是什么？（p203–205）
- [ ] 26. Bag-of-Words 是什么？为什么它是稀疏矩阵？（p204 脚注）
- [ ] 27. EmbeddingGemma 的参数量与输出维度分别是多少？（p205–206）
- [ ] 28. 余弦相似度的公式是什么？三个示例句子的相似度数值大致是多少？（p206–207）
- [ ] 29. `RAGMemory` 的五步设计是什么？`search` 的 docstring 与实现有什么不一致？（p207–208）
- [ ] 30. 原文指出 RAG 的缺点是什么？给出的改进方向是什么？（p209）
- [ ] 31. MemoryBank 借鉴了什么理论？遗忘曲线与间隔重复分别指什么？（p209–210）
- [ ] 32. MemoryBank 的记忆更新规则是什么？（p209–210）
- [ ] 33. MemoryBank 的三种记忆形态是什么？用户画像在检索时如何处理？（p210–211）
- [ ] 34. vanilla RAG 与 agentic RAG 在「主体 / 控制权 / 时机 / 数据源」四方面有何差异？（p213–216）
- [ ] 35. 单 agent RAG 本质是什么？为什么说它可以串行多跳？（p214–215）
- [ ] 36. 多 agent RAG 的典型结构是什么？外部知识源可以不是向量数据库吗？（p215–216）
- [ ] 37. 表 4-1 中单 agent 与多 agent 各自的 2 个优点、2 个缺点是什么？（p216–217）
- [ ] 38. 原文对「先做单 agent 还是多 agent」的建议是什么？（p216）
- [ ] 39. A-MEM 源自哪种笔记法？Zettelkasten 三要素是什么？（p217）
- [ ] 40. 一条 A-MEM 笔记包含哪 5 项信息？哪一项不参与嵌入？（p217–218）
- [ ] 41. A-MEM 建立链接后会做什么？为什么说它是「演化式」的？（p219–220）
- [ ] 42. Search-o1 与常规 agentic RAG 的关键区别是什么？用了哪些特殊 token？（p220–221）
- [ ] 43. 把检索文档直接塞进推理 trace 有什么副作用？Reason-in-Documents 如何解决？（p221–222）
- [ ] 44. 用 "Why are flamingos pink?" 描述 Search-o1 的两跳检索过程。（p222–223）
- [ ] 45. 四类上下文来源分别对应哪种记忆类型？（p223）
- [ ] 46. 上下文工程的形式化定义是什么？它与 prompt engineering 是什么关系？（p225）
- [ ] 47. Gemini 1.5 的上下文窗口是什么规模、何时达到？（p225–226）
- [ ] 48. NIAH 测试怎么做的？它的局限是什么？（p226–227）
- [ ] 49. RULER 引入了哪些新任务？得出了什么结论？（p227–228）
- [ ] 50. 什么是 context rot？原文给出的「不要塞满」的三重理由是什么？（p228）
- [ ] 51. 多 agent 系统中上下文工程难在哪？用小 agent 分担负担的三个好处是什么？（p229）
- [ ] 52. 「上下文跟踪与存储」需要跟踪的信息分哪四大类？各举两项。（p230）
- [ ] 53. Reranker 的输入是什么？为什么它只需处理远少于全库的文档？（p231）
- [ ] 54. 压缩上下文的三种手段分别是什么？（p232–236）
- [ ] 55. MMR 的三步是什么？λ 参数的作用是什么？（p232–235）
- [ ] 56. 用 MMR 把 5 篇降到 3 篇时，第二轮 redundancy vector 怎么取？（p235）
- [ ] 57. 什么是 lost-in-the-middle？它与人类的序列位置效应如何对应？（p236）
- [ ] 58. 「Context as the Specification」的核心主张是什么？为什么必须保留输入？（p237）
- [ ] 59. 为什么说不存在单一的上下文工程框架？（p237）
- [ ] 60. 本部分原文是否讨论了 KV cache 层面的优化？（p122–238 全文核对）

### 5. Tool Usage, Learning, and Protocols（p239）

> [!abstract] 本章主线
> 工具（tool）是让 LLM 从「文本进文本出」的函数变成能与环境交互的 **agent** 的关键模块。本章分四条线：
> ① **工具使用的五个环节**（创建 → 定义 → 选择 → 调用 → 结果处理）；
> ② **工具学习的三条路径**（[[上下文学习]] / [[监督微调]] / [[强化学习]]）；
> ③ **[[MCP]]**（把 N×M 集成问题降为 N+M 的开放协议）；
> ④ **[[Skills]]**（把「何时用、按什么顺序用」的程序性知识交给 agent）。
> 定义自主性的关键特征：**agent 能自主搜索、选择并使用工具**（p239）。

> [!tip] 复习建议
> 本章是全书的「动手能力核心」：五个环节对应 `Tools` 类的五个方法，务必能把 `add_tool / prompt / parse / execute / observation / is_done` 与五个环节一一对应背出来。

#### 本章导言：为什么需要工具（p239）

- 普通 LLM 本质只是 `text → text` 的函数，能做出有趣的 chatbot，但**无法与环境交互**：不能真正搜索网页、用计算器、预约日程，**只能表达「想做」的意图（intention），无法执行**（p239）。
- 工具的价值不止于「行动」，还包括三类用途：
  1. **访问外部知识或记忆**（承接第 4 章的记忆模块）；
  2. **调用专用 LLM**（多模态 LLM、代码专用 LLM 等），获得超出本体能力的技能；
  3. **与环境交互**（代码库、内部工具、在线数据库、智能家居）（p239）。
- 自主性程度决定工具的使用方式：

| 自主性 | 流程 | 例子 |
|---|---|---|
| 无自主性 + 固定流程 | 工具按**预定义顺序**调用 | 研究 agent 固定先调 arXiv 再调 Google，然后总结（p239-240） |
| 高自主性 | agent **自行决定用哪个工具、何时用** | 先 Google → 再 arXiv → 综合两者结果生成答案（p240） |

> [!info] 建议复习原书图表：第 239 页 - 图 5-1
> 一句话概括：工具被二分为**「执行动作（taking an action）」**与**「检索信息（retrieving information）」**两类；
> 核心结论是**工具模块的收益 = 行动能力 + 信息获取能力，两者都要纳入工具集设计**。

![[Pasted image 20261127092920.png|540]]

> [!info] 建议复习原书图表：第 240 页 - 图 5-2 / 图 5-3
> 一句话概括：图 5-2 是固定顺序的工具流（arXiv → Google → 摘要），图 5-3 是 agent 动态选择工具的 LLM 调用序列；
> 核心结论是**「是否由 agent 决定调用顺序」是固定流水线与 agent 的分界线**。

![[Pasted image 20261127092933.png|459]]

![[Pasted image 20261127092948.png|459]]

> [!info] 建议复习原书图表：第 241 页 - 图 5-4
> 一句话概括：一堆工具被聚合为「工具集」，作为 agent 与外部环境交互的主通道；
> 核心结论是**没有工具，第 6 章的规划就只是纸上谈兵**。

![[Pasted image 20261127093013.png|489]]
- 本章要回答的四个问题（p240-241）：工具如何被**创建**？工具的**输出**如何被 LLM/agent 处理？工具如何被**选择**？一个 LLM 究竟能有效处理**多少个**工具？

#### Tool Usage（p241）

> [!note] 核心考点：工具使用 ≠ 「LLM 调工具」
> 工具使用**不是**从「LLM 用工具」开始的，而是从**创建并定义工具**开始，然后才是规划用哪个工具、调用它、处理输出。五个步骤（p241-242）：
> `Tool creation → Tool definition → Tool selection → Tool calling → Output processing`

> [!warning] 最易错的反直觉点（p242）
> **LLM 从不真正调用工具（[[工具调用]]），它只输出「调用的意图」**。真正的调用由一个**外部的（自动化）进程**执行。
> 因此 `Tools.execute()` 发生在 LLM 视野之外，LLM 对此一无所知，必须靠把结果写回 messages 来「假装它自己执行了」。

> [!info] 建议复习原书图表：第 244 页 - 图 5-5
> 一句话概括：改编自 OpenAI 的 tool-calling 流程图，额外突出「工具创建」并高亮一次工具调用的完整步骤；
> 核心结论是**一次工具调用是「用户 ⇄ LLM ⇄ 外部执行器」的三方协作，不是 LLM 内部的动作**。



> [!warning] 语料缺失标注
> 语料中 **p243 为空白页**（无任何文本），图 5-5 的图注出现在 p244。推测 p243 是整页插图（图 5-5 本体），扫描/OCR 未提取出文字，**此处不编造内容**。

##### Tool Creation（p244）

- 工具的形态：通常是**可通过 API 或内部代码访问的函数**，复杂度按需即可（p244）。
- 动机示例：LLM 不擅长数学 → 写一个乘法函数：

```python
def multiply(a: str, b: str) -> float:
    return float(a) * float(b)
```

> [!note] 为什么参数是 `str` 却返回 `float`？（p244）
> 因为 **LLM 只会输出文本**，所以入参用 `str` 接收后在函数内转换。这是工具设计的第一条约束：**工具的签名要迁就 LLM 的输出形态**。

- **文档是工具的一部分**：docstring 在很多框架里会被自动抽取传给 LLM，所以「写好文档」从软要求变成硬要求。对跨数百行的代码库尤其重要——文档能告诉 agent 哪些边界情况存在、哪些实现细节无法从代码本身推断（p244）。
- 调用方式：LLM 不能直接 `multiply(a, b)`，但**自动化系统**可以。最常见的做法是把函数存进字典（注册表 `registry`）：

```python
registry = {
  "multiply": multiply
}
```

- 设计工具时要把 LLM 当「用户」来对待（p244）：用户能看懂工具做什么吗？返回值清楚吗？变量名有描述性吗？有文档吗？——**LLM 尤其需要被显式告知「存在什么」「不存在什么」「工具能做什么」**。

**第一版 `Tools` 类（p245）**

```python
from typing import Callable

class Tools:
    """Tool registry for the Agent."""

    def __init__(self, requires_approval: list[str] = []):
        """Initialize and select tools that require approval before execution."""
        self.registry = {}
        self.requires_approval = requires_approval

    def add_tool(self, name: str, func: Callable, description: str = "") -> None:
        """Register a tool that the Agent can use."""
        self.registry[name] = {"function": func, "description": description}

    @property
    def schemas(self) -> None:
        """Used only for native tool-calling."""
        return None
```

| 成员 | 作用 |
|---|---|
| `add_tool` | 把工具作为字典条目注册进 `registry`（p245） |
| `schemas` | 给**原生工具调用**用的 schema（本章后面才实现；此处返回 `None`）（p245） |
| `requires_approval` | 标记哪些工具执行前需要**人工批准**（human-in-the-loop），第 10 章写 coding agent 时会展开（p245） |

```python
# Register tool
tools = Tools()
tools.add_tool(
    name="multiply", 
    func=multiply, 
    description="Multiplies two numbers: multiply(a: str, b: str)"
)
```

> [!warning] 易错点
> `requires_approval: list[str] = []` 使用了**可变默认参数**。这是 Python 的经典陷阱（默认值在函数定义时创建一次、被所有实例共享）。原书此处直接这样写，复习时不要照抄这个写法。

##### Tool Definition（p245）

- 定义（definition）= **告诉 LLM 工具是什么、做什么、怎么用、在什么语境下用**。不告知，LLM 就无法正确使用（p245-246）。
- 两种告知途径（p246）：

| 途径 | 含义 | 特点 |
|---|---|---|
| **Learning（学习）** | 工具定义与用法在**训练阶段**学到 | 可以是「学特定工具」或「学通用工具使用」 |
| **Prompting（提示）** | 通过**结构化 prompt** 把定义共享给 LLM | 当前主流；要求模型有较强指令跟随能力 |

> [!note] 关键趋势（p246）
> 训练「特定工具」代价高且限制可添加工具数量；因此 **Qwen3、DeepSeek-V3.2** 等近期模型转向**强化指令跟随 + 通用工具使用**：不去记住某个具体工具，而是学会**识别 prompt 中的工具定义并动态使用**。

**（1）自然语言定义（p246）**

```python
system_prompt = """
...
# Tool Definition
You can use the following tools:
- multiply(a, b): multiplies two numbers
- divide(a, b): divides a by b

# Tool Usage
When you need to use them, write: [function_name(value1, value2)]
...
"""
```

> [!warning] 反直觉点（p246-247）
> 这个格式是**作者随手编的**，不是标准。只要模型跟得住指令，`TOOL(v1, v2)` 还是 `TOOL, v1, v2` 都行。
> 代价：你需要自己写一个 **validator/parser** 去识别调用；**指令稍有偏差就会产生不完整的调用**，因此这种方式容易出错。

**（2）为 `Tools` 类加 `descriptions` 与 `prompt`（p247）**

```python
class Tools(Tools):
    """Tool registry for the Agent."""

    @property
    def descriptions(self) -> str:
        """Get descriptions of all registered tools."""
        return "\n".join(
            f"`{tool}`: {self.registry[tool]['description']}"
            for tool in self.registry
        )

    @property
    def prompt(self) -> str:
        return f"""
# Tools

If needed, you can only use the following tools to assist you 
in completing tasks:

{self.descriptions}

To use a tool, respond with JSON: 
{{"tool": "name", "kwargs": {{"param": "value"}}}}
"""
```

生成的系统提示（p248）：

```
# Tools

If needed, you can only use the following tools to assist you 
in completing tasks:

`multiply`: Multiplies two numbers: multiply(a: str, b: str)
`get_weather`: Gets weather: get_weather(location: str)

To use a tool, respond with JSON: {"tool": "name", "kwargs": {"param": "value"}}
```

> [!warning] 原文前后不一致（如实标注）
> 上一段代码只注册了 `multiply`，但打印出的 prompt 里出现了 `get_weather`。**原文此处示例未同步**，复习时按「prompt 由 `descriptions` 动态拼装」理解即可，不要以为 `get_weather` 是凭空出现的。

**（3）结构化 function calling（p248）**

```python
tool_schema = {
  "type": "function",
  "function": {
    "name": "multiply",
    "description": "Multiply two numbers",
    "parameters": {
      "type": "object",
      "properties": {
        "a": {"type": "number", "description": "First number"},
        "b": {"type": "number", "description": "Second number"}
      },
      "required": ["a", "b"]
    }
  }
}
```

- 这种结构化方式通常被称为 **[[函数调用]]（function calling）**。OpenAI 等外部 API 把 schema 作为**独立参数**（`tools` 参数）传递，让 LLM/agent 把它当**特殊元数据**对待；但**实践中这些 schema 通常仍被当作「普通 prompt」塞进 system prompt**（p248）。

> [!info] 建议复习原书图表：第 249 页 - 图 5-6
> 一句话概括：system prompt 中直接包含工具的完整 JSON schema；
> 核心结论是**schema 只是「描述」，LLM 仍要自己判断何时用、怎么用——所以 schema 越清晰，工具调用决策越准**。

![[Pasted image 20261127093606.png|471]]

**定义函数的三条最佳实践（p249-250）**

| 实践 | 具体要求 |
|---|---|
| **Document your tool** | 充分的描述，让 agent 理解工具能力边界 |
| **Minimize the number of tools** | 工具越多，选择越难。**没有金标准，但目标是「最小化」而非「最大化」；少于 10 个是不错的起点** |
| **Minimize the scope of a tool** | 参数很多（几十个）的复杂工具连人都难用，小模型更甚 |

> [!warning] 数字要记牢
> 「**fewer than 10 tools**」（少于 10 个工具）是原文给出的明确起点（p249）。工具数量增长后，下一节的 **[[Tool Selection]]** 重要性急剧上升。

> [!info] 建议复习原书图表：第 250 页 - 图 5-7
> 一句话概括：LLM 的推理过程——先「想」该用哪个工具、参数怎么填，再输出调用；
> 核心结论是**推理型 LLM 在工具选择上的优势来自「愿意花 token 思考」，前提是上下文窗口装得下且留有生成答案的余量**。

![[Pasted image 20261127093805.png|415]]
##### Tool Selection（p250）

- 工具选择是**困难任务**：面对可能几十个复杂工具，LLM 既要选对（甚至判断「根本不该用工具」），又要用对（p250）。
- **工具发现（discovery）** 随工具数量增长而变重要（p250）：
  - 即便上下文窗口很大，**把窗口塞满工具 JSON schema 必然拉低性能**；
  - 解法同 [[上下文工程]]：用 **[[RAG]]** 把工具 schema 存进独立数据库，按需检索最相关的工具。

> [!info] 建议复习原书图表：第 251 页 - 图 5-8
> 一句话概括：用向量数据库检索与用户 query 最相关的工具定义；
> 核心结论是**「工具选择」在工具规模大时退化为「工具检索」问题，RAG 是标准解法**。

![[Pasted image 20261127094020.png|322]]

> [!note] 规划能力是选择能力的前提（p250）
> 简单 query（「1+1 是多少」）选择无难度；但「在预算内规划一次度假」需要**多步规划**——先规划行为再选工具。这正是第 6 章 [[任务分解]] 与 [[反思]] 的用武之地。

##### Tool Calling（p251）

- LLM 结束思考后产出**一个字符串**，能力够的话能按给定格式填好参数（p251）。

> [!info] 建议复习原书图表：第 252 页 - 图 5-9
> 一句话概括：推理之后，回答文本中夹带了一次工具调用；
> 核心结论是**这仍然只是一个字符串，不会执行任何东西——它只是「意图」**。

![[Pasted image 20261127094051.png|348]]

**给 `Tools` 加 `parse` 与 `execute`（p252-253）**

```python
import json
from typing import Any
from illustrated_agents.chapters.ch2 import Response

class Tools(Tools):
    """Tool registry for the Agent."""

    def parse(self, response: Response) -> Response:
        """Parse a JSON tool call from text."""
        text = response.content

        if '"tool":' in text or '"tool:"' in text:
            start, end = text.find("{"), text.rfind("}") + 1
            tool_call = json.loads(text[start:end])
            return Response(
                content=response.content,
                reasoning=response.reasoning,
                tool_call=tool_call,
            )

        return response

    def execute(self, response: Response) -> Any:
        """Run a registered tool."""
        tool_call = response.tool_call
        name, kwargs = tool_call["tool"], tool_call.get("kwargs", {})

        # Human-in-the-loop: ask before running dangerous tools
        if name in self.registry and name in self.requires_approval:
            response = input(f"Allow {name}? [y/N] ").strip().lower()
            if response not in ("y", "yes"):
                return f"Tool '{name}' was denied by the user."

        # Handle registered tools
        if name in self.registry:
            tool_func = self.registry[name]["function"]
            return tool_func(**kwargs)

        return f"Tool '{name}' not found."
```

| 成员 | 职责 |
|---|---|
| `parse` | 把字符串解析为 JSON（p252） |
| `execute` | 执行工具调用；并在执行前做 **human-in-the-loop 批准**（p253） |

运行示例（p253）：

```python
tools = Tools()
tools.add_tool("multiply", multiply, "Multiplies two numbers: multiply(a: str, b: str)")

# Fake LLM response
response = Response(content='{"tool": "multiply", "kwargs": {"a": "3.1", "b": "6.5"} }')
response = tools.parse(response)
tools.execute(response)
```

```
20.150000000000002
```

> [!warning] 解析的脆弱性（原文 NOTE，p254）
> **正则**可以用来抽取工具调用，但只要调用结构稍有变化或 JSON 更复杂就会失效。
> 更稳健的做法：
> 1. `jsonschema`（Python 包）——按 schema 校验 JSON；
> 2. **Pydantic**——数据校验，既能把工具转成 JSON schema 喂给 LLM，也能把 LLM 输出转回 JSON 并校验。
> 另外注意上例返回值 `20.150000000000002` 是**浮点误差**，不是 bug，但说明工具输出可能「不干净」。

##### Tool Output Processing（p254）

- 用第 4 章的 messages 结构把结果回喂 LLM。涉及两个角色（p254）：

| 角色 | 含义 |
|---|---|
| `assistant` | assistant 调用了 `multiply` 工具 |
| `tool` | 工具的输出被返回 |

> [!warning] 关键限制（p254）
> `tool` 这个角色**只有经过「原生工具调用」专门训练过的 LLM 才能用**。没训过 tool-calling token 的模型必须换一种做法（见下）。

> [!info] 建议复习原书图表：第 255 页 - 图 5-10
> 一句话概括：调用工具所用的 JSON 结构示意；
> 核心结论是**工具执行发生在 LLM 视野之外，必须靠 messages 补记，让 LLM「以为」是自己执行的**。

![[Pasted image 20261127094136.png|566]]

**给 `Tools` 加 `observation` 与 `is_done`（p255）**

```python
class Tools(Tools):
    """Tool registry for the Agent."""

    def observation(self, result: str) -> tuple[str, str]:
        """Return the observation as a user."""
        return "user", f"OBSERVATION: {result}"

    def is_done(self, response: Response) -> bool:
        """The `TinyAgent`'s stopping mechanism."""
        if not response.tool_call:
            return True
        if response.tool_call["tool"] == "final_answer":
            response.content = response.tool_call.get("kwargs", "")
            return True
        return False
```

| 成员 | 职责 |
|---|---|
| `observation` | 返回 `(role, text)` = `("user", "OBSERVATION: ...")`，**用 user 角色伪造工具输出**（p255-256） |
| `is_done` | 停止机制：**没有 tool call** 或 调用了 `final_answer` 工具就停（p256） |

- `OBSERVATION` 前缀的语义：告诉模型「用户已经观察到这次工具调用，并把结果交回来了」（p256）。

> [!info] 建议复习原书图表：第 257 页 - 图 5-11
> 一句话概括：用 `user` 角色把工具输出回传给 LLM 的对话历史示例；
> 核心结论是**绕过 `tool` 角色的通用兜底方案 = 用 `user` 角色 + `OBSERVATION:` 前缀**，任何 LLM 都能理解。

![[Pasted image 20261127094256.png|545]]

> [!info] 建议复习原书图表：第 258 页 - 图 5-12
> 一句话概括：LLM 通过对话历史处理工具输出并生成最终答案；
> 核心结论是**回喂之后 LLM 还要做「合并/摘要/按预设指令改写」这一步，工具输出 ≠ 最终答案**。

![[Pasted image 20261127094311.png|505]]
##### TinyAgent with Tools（p258）

**加入工具后的完整 `TinyAgent`（p258-259）**

```python
from illustrated_agents.chapters.ch2 import LLM, Trajectory
from illustrated_agents.chapters.ch4 import Memory

class TinyAgent:
    """A minimal, modular, and educational agent framework."""

    def __init__(self, llm: LLM, memory: Memory, tools: Tools):
        self.llm = llm
        self.memory = memory
        self.tools = tools
        self.planner = None  # Chapter 6: Add Planning

        self.trajectory = Trajectory()

        # Build system prompt with all components
        system_prompt = "You are a helpful assistant.\n\n"
        system_prompt += self.tools.prompt
        self.memory.add("system", system_prompt)

    def run(self, task: str) -> str:
        """Run the agent on a task."""
        self.memory.add("user", task)
        self.trajectory.initialize(task)
        return self._step()

    def _step(self) -> str:
        """Perform a single step."""
        # THOUGHT: Generate response and add to memory
        response = self.llm.generate(
            self.memory.get_messages(), tools=self.tools.schemas
        )
        self.memory.add("assistant", response.content, tool_call=response.tool_call)

        # Tool parsing
        response = self.tools.parse(response)

        # ANSWER: Stopping mechanism
        if self.tools.is_done(response):
            self.trajectory.add(response)
            return response.content

        return self._execute_action(response)

    def _execute_action(self, response: Response) -> str:
        """Execute a tool action."""
        # ACTION: execute tools
        result = self.tools.execute(response)

        # OBSERVATION: add tool results to memory and display
        role, observation = self.tools.observation(result)
        self.memory.add(role, observation)
        self.trajectory.add(response, observation)

        return observation
```

改动逐条拆解（p259-260）：

| 改动点 | 说明 |
|---|---|
| **系统提示** | `__init__` 中拼接 `"You are a helpful assistant.\n\n" + self.tools.prompt`（p259） |
| **单步 `_step`** | ① 生成响应（THOUGHT）② 工具解析 `parse` ③ 停止判断 `is_done` ④ 否则 `_execute_action`（p259-260） |
| **`_execute_action`** | ① `execute` 执行 ② `observation` 把结果以 `user` + `OBSERVATION:` 写回 memory ③ 同时写入 `Trajectory`（p260） |

> [!warning] 必记的兼容性坑（原文 NOTE，p260）
> **`SummarizationMemory` 与 `Tools` 不兼容**：摘要记忆会**持续重写 system prompt** 来保存摘要历史，而工具定义必须常驻 system prompt——结果就是 LLM 对工具的全部信息被抹掉。
> 解法方向：**只更新 system prompt 的某一个 section，而不是整体替换**。

> [!note] THOUGHT / ACTION / OBSERVATION / ANSWER 的含义（原文 NOTE，p261）
> 这几个全大写的词对应第 6 章要用的 [[ReAct]] 框架：
> - **THOUGHT**：LLM 对下一步该做什么的推理
> - **ACTION**：LLM 的动作/工具调用，结构化为 JSON
> - **OBSERVATION**：ACTION 执行后的输出
> - **ANSWER**：跑完一步或多步之后 LLM 的最终答案

**跑起来（p261-262）**

```python
from illustrated_agents.chapters.ch2 import LLM

# Gemma 3 12B (no native thinking or tool calling)
llm = LLM(model="gemma3:12b")

tools = Tools()
tools.add_tool(
    name="multiply", 
    func=multiply, 
    description="Multiplies two numbers: multiply(a: str, b: str)"
)

memory = Memory()
agent = TinyAgent(llm=llm, memory=memory, tools=tools)
agent.run("What is 5.1 times 7.3?")
```

```
'OBSERVATION: 37.23'
```

打印完整对话历史（p262）：

```python
print(agent.memory.get_messages())
```

```python
[
  {'role': 'system',    'content': 'You are a helpful assistant.\n\n\n# Tools\n\nIf needed, you can only use the following ...'},
  {'role': 'user',      'content': 'What is 5.1 times 7.3?'},
  {'role': 'assistant', 'content': '{"tool": "multiply", "kwargs": {"a": "5.1", "b": "7.3"}}\n'},
  {'role': 'user',      'content': 'OBSERVATION: 37.23'}
]
```

> [!warning] 反直觉点（p262）
> `agent.run(...)` 的返回值是 `'OBSERVATION: 37.23'`——**不是最终答案，而是最后一条观察**。因为此时 `planner = None`、没有自主循环，跑一步就返回了。想确认「模型到底自己算的还是调了工具」，**必须看 memory / trajectory**。

> [!note] 为什么需要专门训练（p262）
> 一次成功的工具调用要连续走对 5 个环节，这要求 LLM 是个高效的 **orchestrator**，取决于模型的推理能力与整体可靠性（第 3 章）。
> 更稳定的做法是**在工具调用任务上训练模型以获得更好的泛化**——这就是下一节 [[Tool Learning]] 的动机，也是 `tool` 角色存在的理由。

#### Tool Learning（p262）

> [!abstract] 本节主线
> 让 LLM 具备工具调用能力有三条路径，构成一个「成本/泛化」的权衡阶梯：
> **[[上下文学习]]（提示，零训练）→ [[监督微调]]（SFT，蒸馏到参数）→ [[强化学习]]（RL，试错探索）**。

| 路径 | 机制 | 代价 | 泛化 |
|---|---|---|---|
| In-Context Learning | prompt 里给示例/定义 | 占上下文窗口 | 依赖模型本身能力，越强的模型收益越大 |
| SFT | 在工具调用数据上微调 | 需要标注数据，数据质量难保证 | **对措辞/提示敏感，泛化差** |
| RL | 奖励驱动的试错 | 需要可验证的奖励 | **泛化最好**，工具调用场景奖励天然易定义 |

##### In-Context Learning（p263）

- [[上下文学习]] = LLM 从上下文里的**少量示例**中学习新行为，**无需微调**；也叫 **few-shot prompting / few-shot learning**（见第 3 章）（p262-263）。
- 用在工具调用上：让 LLM 按我们给的示例，**以指定格式输出工具调用**（p263）。

> [!info] 建议复习原书图表：第 263 页 - 图 5-13
> 一句话概括：用 few-shot 示例教 LLM 输出特定格式的工具调用；
> 核心结论是**ICL 本质是「模式识别」——给对示例，LLM 就会照着结构复现**。

![[Pasted image 20261130092336.png|447]]

> [!info] 建议复习原书图表：第 264 页 - 图 5-14
> 一句话概括：工具使用示例可以「伪装成 assistant 之前的调用」放进 messages 的各个角色里，而不是写在 prompt 正文；
> 核心结论是**把「假装模型已经用过工具」的历史塞进 messages，是比写 prompt 更省地方的 ICL 实现**。

![[Pasted image 20261130092503.png|501]]

> [!note] 关键解析（p264-265）
> 还记得上一节我们「假装 assistant 调用过工具」吗？同样的技巧反向用：让 messages 看起来**模型之前已经用过这些工具**，于是当新 query 到来时，它既有调用格式示例，也有预期输出示例。
> **ICL 的效果随 LLM 能力增强而增强**。

##### Supervised Fine-tuning（p265）

- Prompting 的两大代价（p265）：① 用额外指令**填满上下文窗口**，可能拉低性能；② 指令太多时模型**不跟随**。
- SFT 的替代思路：把工具调用的知识与能力**蒸馏进模型参数本身**。2023 至 2024 年初非常流行，因为**有效且相对便宜**；其缺陷后来由 RL 解决（p265）。

**Toolformer（p265）**

- 定位：**[[Toolformer]]** 是最早一批成功用 SFT 做工具调用的工作之一，让模型**自己决定调用哪些 API、怎么调**（Schick et al., 2023）。
- 与前文的**根本差异**：前面用 JSON schema + messages 回传；Toolformer 把**调用和输出内嵌进正在生成的文本**（p265）。
- 三个特殊 token：

| token | 作用 | 页码 |
|---|---|---|
| `[` | 表示**开始**一次工具调用；之后 LLM 开始选工具并生成参数 | p265 |
| `→` | 表示生成到此**可以完全停下**，等用户/自动化系统执行工具 | p265-266 |
| `]` | 表示工具已执行，调用及输出已并入已生成 token | p266 |

> [!info] 建议复习原书图表：第 265-267 页 - 图 5-15 / 图 5-16 / 图 5-17 / 图 5-18
> 一句话概括：四图连起来是 Toolformer 的完整调用流——生成 `[` → 生成工具名与参数 → 遇到 `→` 停下执行 → 输出连同 `]` 拼回 token 流 → 继续生成；
> 核心结论是**把工具输出当成「模型自己生成的 token」回插，是 Toolformer 与 messages 回传方案的本质区别**。

![[Pasted image 20261130092722.png|614]]

![[Pasted image 20261130092732.png]]

![[Pasted image 20261130092749.png|499]]


![[Pasted image 20261130092803.png|431]]
端到端输入输出（p267）：

```
Input:  "What is 5.1 times 7.3?"
Output: "5.1 * 7.3 is [Calculator(5.1*7.3)→37.23] The answer is 37.23."
```

> [!note] 为什么「生成中回插输出」很重要（p267-268）
> 1. 模型用工具更自然、语言更流畅；
> 2. **天然适配推理型 LLM**——工具可以在推理过程中被调用，而不必在 messages 之间来回往返（回想第 4 章的 Search-o1）。

**Toolformer 的数据构造（p268）**

1. 为每个工具**手工编写 few-shot prompt**；
2. 用该 prompt **采样多个输出**（类似推理章讲的「采样 + 对 verifier 搜索」）；
3. 按**工具使用是否正确、输出是否正确、loss 是否下降**三个标准过滤，挑出最佳输出；
4. 把**原始数据的 answer 替换为含工具调用的版本**；
5. 用这份改造后的数据对 **GPT-J**（GPT-3 变体）做 SFT。

> [!info] 建议复习原书图表：第 269 页 - 图 5-19
> 一句话概括：Toolformer 训练数据的构造流水线（手工 few-shot → 采样 → 三重过滤 → 改写原始数据）；
> 核心结论是**数据是 SFT 成败的关键，而这个「采样 + 过滤」套路后来在 RL 里被反复复用**。

![[Pasted image 20261130093132.png|539]]

> [!warning] SFT 用于工具调用的两大难题（原文 NOTE，p269-270）
> 1. **没有唯一正确的工具调用**：同一目标有多条合法路径。例：取 GitHub 仓库的 README，模型可以调 `get_readme(repo="owner/repo")`，也可以调 `get_contents(path="README.md", repo="owner/repo")`，两者返回同一文件。
> 2. **数据假设工具永不失败**：现实中工具会失败、返回部分错误、改 schema、行为不一致。
> 原文明确指出：**这些问题在 RL 下没那么严重**。

> [!warning] SFT 的泛化短板（p270）
> SFT 让模型**复现它看到的东西**，因此**对用词与 prompt 高度敏感**，泛化困难。RL 在工具使用的泛化上稳定得多。

##### Reinforcement Learning（p270）

- 与 SFT 的对比（p270）：

| | SFT | RL |
|---|---|---|
| 学习信号 | 固定示例 + 正确答案 | **试错 + 奖励反馈** |
| 行为来源 | **模仿（mimic）**输入数据 | 反复探索反馈信号，形成推理策略 |
| 泛化 | 敏感、易过拟合措辞 | 更稳定 |

**Tool-Integrated Reasoning（TIR）（p270）**

- 定义：把工具调用**整合进 LLM 的推理轨迹**（reasoning traces）中（p270-271）。

> [!info] 建议复习原书图表：第 271 页 - 图 5-20
> 一句话概括：TIR 概览——推理中调用工具，拿到输出后继续推理；
> 核心结论是**一次 TIR 轨迹可能含多次工具调用，最终答案由所有中间调用与输出共同决定**。

![[Pasted image 20261130093247.png|425]]

**ToolRL（p272）**

- 算法：**GRPO**（DeepSeek-R1 训练用过的同一算法，见第 2、3 章）。
- 三类分段 token：`<thinking></thinking>`、`<tool_call></tool_call>`、`<answer></answer>`（p272）。
- 只定义**两个奖励**（比 DeepSeek-R1 简单得多）：

| 奖励 | 判据 |
|---|---|
| **Correctness** | 是否调用了正确的工具？按**工具名与参数是否正确**给分 |
| **Format** | 格式是否正确？**所有必需字段以正确顺序出现**即给正奖励 |

- 训练细节：**从多个数据集采样 4,000 条 TIR 轨迹**，用于微调多个 **Qwen2.5** 模型（p272）。

> [!info] 建议复习原书图表：第 273 页 - 图 5-21
> 一句话概括：ToolRL 用 GRPO 微调模型的训练流程；
> 核心结论是**工具调用的奖励天然可验证（名字/参数/格式都能程序化检查），这让 RL 在此场景异常好用**。

![[Pasted image 20261130093612.png|461]]

> [!warning] 反直觉结论（p273）
> 作者试过用 **length reward 鼓励更长的推理轨迹**，结果发现：**更长的轨迹并不持续提升任务表现，甚至可能损害小模型**。
> → 对工具使用任务而言，**长推理轨迹未必是好事**。

> [!tip] 迁移要点（p273）
> GRPO 很灵活：把 format reward 去掉或改写，同一套「工具奖励 + GRPO」策略就能用在**非推理模型**上。

**Search-R1（p274）**

- 定位：把「搜索」作为工具整合进推理过程的高效 RL 框架；模型学会在逐步推理中**自主生成一个或多个搜索 query**（p274）。
- prompt 模板三段结构（p274）：

| 段 | token | 作用 |
|---|---|---|
| 推理轨迹 | `<think></think>` | 逐步思考 |
| 搜索引擎调用 | `<search></search>` | 发起检索 |
| 检索结果回插 | `<information></information>` | 把输出重新整合进上下文 |
| 答案 | `<answer></answer>` | 最终答案 |

> [!info] 建议复习原书图表：第 274 页 - 图 5-22
> 一句话概括：Search-R1 的系统 prompt 模板（think / search / information / answer 四组 token）；
> 核心结论是**推理轨迹与搜索引擎调用可以交错多轮，而不是「想完再搜」**。

![[Pasted image 20261130093808.png|457]]

- **只做一个工具（search）** 的原因：押注 **DeepResearch** 类系统（推理 LLM + 搜索引擎），做一个强有力的开源替代（p274）。
- `<search></search>` 可以是任何应用：arXiv、或多个来源的组合（p275）。

> [!info] 建议复习原书图表：第 275 页 - 图 5-23
> 一句话概括：工具交错的推理示例，含多轮搜索引擎调用；
> 核心结论是**TIR 的通用形态是「think → tool → observe → think → …」的多轮交错**。

![[Pasted image 20261130093840.png|400]]

- 奖励设计：**只保留 accuracy reward**（基于任务的正确性），**不用 format reward**——因为底座 **Qwen2.5** 本身结构遵循能力就很强（p275）。
- **关键技术：retrieved tokens 的 loss masking**（p275）
  - GRPO 的 loss 通常对**整段 token 序列**计算，包括搜索引擎的输出；
  - Search-R1 把**搜索引擎输出的 token 掩码（忽略）**，防止模型试图去「控制」并非自己生成的检索输出（会产生意外动力学）。

> [!info] 建议复习原书图表：第 276 页 - 图 5-24
> 一句话概括：Search-Qwen2.5 的训练流程（GRPO + 检索 token 掩码）；
> 核心结论是**外部工具返回的 token 不参与梯度，否则模型会去拟合它无法控制的内容**。

> [!note] 为什么 RL 在工具调用上大爆发（p276）
> 工具调用的奖励结构极其直白：工具调没调对、参数对不对，都很容易检查（ToolRL 就是如此）。而 **RL 特别适合可验证奖励**（coding、tool calling）。
> 结果：越来越多模型在 RL 训练中**额外加入工具奖励**，代表是开源强模型 **Qwen3** 与 **GPT-OSS**。

##### TinyAgent with Native Tool-Calling Capabilities（p276）

> [!abstract] 本节要解决什么
> SFT/RL 把工具调用能力「烧进」模型后，用 Ollama / llama.cpp 之类的推理引擎跑起来会显得像**魔法**：你传一个标准 JSON schema，它就默默完成了「告知模型有哪些工具」+「把模型输出解析成结构化调用」两件事。本节就把这层魔法拆开。

- 「魔法」的来源（p276-277）：每个 LLM 训练时用的特殊 token 不同（有的用 `<think>`，有的用 `<|think|>`），**推理引擎把这种差异对用户隐藏了**。UX 很好，但不利于学习。
- 通用做法：用 **JSON** 描述工具，把 `tool_schema` 传给 OpenAI 端点。示例用 **Gemma 4 E4B**（与 Gemma 3 12B 不同，它被专门训练过工具调用）（p277）：

```python
import json
import urllib.request

# Prompt
messages = [{"role": "user", "content": "What is 5.1 times 7.3?"}]

# Prepare the data
body = {
    "model": "gemma4:e4b",
    "messages": messages,
    "stream": False,
    "tools": [tool_schema],
}

# Prepare the request
request = urllib.request.Request(
    "http://localhost:11434/api/chat",
    data=json.dumps(body).encode(),
    headers={"Content-Type": "application/json"},
)

# Call and parse the response
with urllib.request.urlopen(request) as response:
    print(json.loads(response.read())["message"])
```

```python
{
  'role': 'assistant',
  'content': '',
  'thinking': "1. **Identify the user's request:** The user wants to calculate the product of 5.1 and 7.3.",
  'tool_calls': [
    {'id': 'call_0mufz9dn',
     'function': {'index': 0, 'name': 'multiply', 'arguments': {'a': 5.1, 'b': 7.3}}}
  ]
}
```

- Ollama 在这里做了两件事（p278）：① 告知 LLM 有哪些工具；② 把 LLM 的工具调用**转换成解析后的输出**。

> [!info] 建议复习原书图表：第 278 页 - 图 5-25
> 一句话概括：Gemma 4 E4B 的 chat template，使用若干特殊 token（如 `<|turn>`）解析输入输出；
> 核心结论是**每个模型有自己的「方言」，推理引擎负责把标准 JSON schema 翻译成该方言**。

> [!info] 建议复习原书图表：第 279 页 - 图 5-26
> 一句话概括：`multiply` 函数的工具声明被包在 `<|tool>` 与 `<tool|>` token 之间；
> 核心结论是**翻译规则由推理提供方实现，但「必须翻译成模型训练时的格式」这一点是硬约束**。

**（1）`tool_to_schema`：Python 函数 → OpenAI 兼容 JSON schema（p280）**

```python
import inspect
from typing import Callable

# Convert specific types to string descriptions
TYPE_MAP = {
    str: "string", int: "integer", float: "number", 
    bool: "boolean", list: "array", dict: "object"
}

def tool_to_schema(function: Callable) -> dict:
    """Convert a Python function to an OpenAI-style tool schema."""
    signature = inspect.signature(function)

    # Extract meatadata
    properties, required = {}, []
    for name, parameter in signature.parameters.items():
        properties[name] = {"type": TYPE_MAP.get(parameter.annotation, "string")}
        if parameter.default is inspect.Parameter.empty:
            required.append(name)

    # Fill schema
    schema = {
        "type": "function",
        "function": {
            "name": function.__name__,
            "description": inspect.getdoc(function),
            "parameters": {
                "type": "object",
                "properties": properties,
                "required": required,
            },
        },
    }
    return schema
```

```python
print(tool_to_schema(multiply))
```

```python
{
    'type': 'function',
    'function': {
        'name': 'multiply',
        'description': 'Multiply two values.',
        'parameters': {
            'type': 'object',
            'properties': {'a': {'type': 'string'}, 'b': {'type': 'string'}},
            'required': ['a', 'b']
        }
    }
}
```

> [!warning] 原文不一致 + 拼写错误（如实标注）
> 1. p244 给出的 `multiply` **没有 docstring**，但 p281 的 `tool_to_schema` 输出里 `description` 却是 `'Multiply two values.'` ——原文示例前后不对应。
> 2. 代码注释原文写作 `# Extract meatadata`，**「metadata」拼写有误**，此处照实保留，不替原文修正。

**（2）`NativeTools` 类（p281-282）**

```python
import json
from illustrated_agents.chapters.ch2 import Response
from illustrated_agents.chapters.ch5 import Tools

class NativeTools(Tools):
    """Tool registry using native function calling."""

    @property
    def schemas(self) -> list[dict]:
        """Return tool functions for native function calling."""
        return [tool_to_schema(tool["function"]) for tool in self.registry.values()]

    @property
    def prompt(self) -> str:
        """Empty because we don't need a prompt for native tool calling"""
        return ""

    def parse(self, response: Response) -> Response:
        """Parse a tool call."""
        if not response.tool_call:
            return response

        args = response.tool_call["function"]["arguments"]
        if isinstance(args, str):
            args = json.loads(args)
        tool_call = {"tool": response.tool_call["function"]["name"], "kwargs": args}

        return Response(
            content=response.content,
            reasoning=response.reasoning,
            tool_call=tool_call,
        )

    def observation(self, result: str) -> tuple[str, str]:
        """Native tool results use the 'tool' role."""
        return "tool", str(result)

    def is_done(self, response: Response) -> bool:
        """No tool call means the `TinyAgent` is done."""
        return not response.tool_call
```

| 成员 | `Tools`（提示式） | `NativeTools`（原生式） |
|---|---|---|
| `schemas` | `None` | 用 `tool_to_schema` 生成 **OpenAI 兼容 JSON** |
| `prompt` | 拼出 `# Tools ...` 指令 | **空字符串**（推理引擎代劳） |
| `parse` | 从文本里 `json.loads` 抠出 `{"tool":..., "kwargs":...}` | 从 `response.tool_call["function"]` 取 `name` + `arguments` |
| `observation` | `("user", "OBSERVATION: ...")` | **`("tool", str(result))`** |
| `is_done` | 无 tool call 或 `final_answer` | 只看**有无 tool call** |

**（3）用法与运行结果（p282-283）**

```python
tools = NativeTools()
tools.add_tool("multiply", multiply)
memory = Memory()
agent = TinyAgent(llm=llm, memory=memory, tools=tools)
agent.run("What is 5.1 times 7.3?")
print(agent.memory.get_messages())
```

```python
[
  {'role': 'system',    'content': 'You are a helpful assistant.\n\n'},
  {'role': 'user',      'content': 'What is 5.1 times 7.3?'},
  {'role': 'assistant', 'content': '',
   'tool_calls': [{'id': 'call_vdc4hgze',
                   'function': {'arguments': '{"a":"5.1","b":"7.3"}', 'name': 'multiply'},
                   'type': 'function', 'index': 0}]},
  {'role': 'tool', 'content': '37.23'}
]
```

> [!note] 对比记忆（p283）
> 原生调用用 `tool_calls` 字段标识工具与参数，用 **`tool` 角色**接收观察结果；提示式调用则把 JSON 写在 `assistant.content` 里、用 `user` + `OBSERVATION:` 回传。**这就是「训过/没训过」的分水岭**。

**WHAT WE BUILT（p283）**

```
TinyAgent/
├── agent.py       ← Updated (Added `(Native)Tools` to your `TinyAgent`)
├── llm.py
├── memory.py
├── toolbox.py     ← New (A place to store your functions/tools)
├── tools.py       ← New (Added `Tools` and `Native`)
└── trajectory.py
```

#### Model Context Protocol（p283）

> [!abstract] 本节主线
> [[MCP]] 解决的是**集成碎片化**问题：把「N 个 LLM × M 个工具」的定制集成成本，降为「N + M」。
> 由 **Anthropic 开发，2024 年 11 月发布**的开放标准与框架，双向通信，被称作 AI 界的 **「USB-C 接口」**（p283）。

**N × M 问题（p283）**

- 场景：你为每个 LLM 写好了工具提示；新 LLM 发布，它有**新的工具调用方式** → 你要为**所有工具重写集成**。
- 手工加工具的三个负担（p284-285）：
  1. 手动追踪并喂给 LLM；
  2. 手动描述（含期望的 JSON schema）；
  3. API 一变就手动更新。

> [!info] 建议复习原书图表：第 284 页 - 图 5-27
> 一句话概括：传统方式 LLM 与工具两两连线（N×M），MCP 只需各自连一次（N+M）；
> 核心结论是**维护责任从「每个用户」转移到「工具提供方」**——arXiv API 变了，只需 MCP server 维护者修一次，全量用户无感升级。

![[Pasted image 20261202083510.png|417]]

> [!info] 建议复习原书图表：第 285 页 - 图 5-28
> 一句话概括：把工具定义全塞进 system prompt 的混乱现状；
> 核心结论是**MCP 同时解决了「N×M 集成问题」和「标准化问题」两件事**。

![[Pasted image 20261202083535.png|443]]

- 生态位：MCP 不是唯一协议，还有 **A2A（Agent2Agent）** 负责 **agent 间**通信（p285）。截至 2026 年，MCP 是最流行的协议之一；已有 **Figma、GitHub、Home Assistant** 等大量 MCP server。

##### Core Components（p286）

| 组件 | 定义 | 例子/职责 |
|---|---|---|
| **MCP host** | 使用 LLM 调用外部工具的应用程序 | ChatGPT、Claude、Cursor、GitHub Copilot；**管理连接、解释工具 schema、路由**；是整个 MCP 流的「大脑」 |
| **MCP client** | 与 MCP server 维持**一对一**连接 | 存在于 host 内部，负责连接管理、能力发现、请求转发 |
| **MCP server** | 通过 MCP 标准暴露 API 与工具的**轻量程序** | 通常对接某个具体数据源/服务（如 arXiv 全部 API 端点） |

> [!note] host 与 client 的区别（p286）
> **host 只发起通信**，**client 才是真正处理与 server 通信的那段代码**。host 里**每个 server 对应一个 client**（如 GitHub Copilot 对每个 server 各持一个 MCP client）。

**Server 暴露的三类原语（primitive）（p286）**

| 原语 | 含义 | 例子 |
|---|---|---|
| **tools** | LLM 可以调用的**动作** | `/list_commits` |
| **resources** | host 可以**载入上下文的数据** | 文件、文档、数据集 |
| **prompts** | **可复用模板** | — |

> [!info] 建议复习原书图表：第 287 页 - 图 5-29
> 一句话概括：MCP 的 client / server / host 三组件关系图；
> 核心结论是**server 暴露 tools，而 tools 可能进一步提供对 resources 的访问**——工具与资源是两层，不要混为一谈。

![[Pasted image 20261202083804.png|450]]
##### The MCP Flow（p287）

完整示例：**让 AI 助手总结仓库最新的 5 个 commit**（p287-290）。

| 步骤 | 内容 | 页码 |
|---|---|---|
| 1 | 用户 query「Summarize the 5 latest commits.」发给 **MCP host** | p287 |
| 2 | host 通过 **MCP client** 询问 server 有哪些工具 | p287 |
| 3 | server（连着 GitHub）返回全部可用 API 调用列表（`/list_commits`、`/create_pr` 等） | p288 |
| 4 | **初始 prompt + 可用工具**一起发给 LLM | p288 |
| 5 | LLM 决定使用 `/list_commits` | p288 |
| 6 | MCP client 把该动作告知 server | p288 |
| 7 | server **执行**命令 | p288 |
| 8 | 工具输出返回给 server | p288 |
| 9 | server 通过 MCP 把结果回传 client 与 host | p288 |
| 10 | LLM 收到结果，可继续调工具或返回 | p289 |
| 11 | LLM 决定**总结**这 5 个 commit | p289 |
| 12 | 摘要经 host 返回用户 | p289 |

> [!info] 建议复习原书图表：第 288 页 - 图 5-30
> 一句话概括：MCP 流程前半段——host 询问 server 有哪些工具并拿回列表；
> 核心结论是**工具是「运行时发现」的，不是预先写死在 prompt 里的**。

![[Pasted image 20261202084431.png|401]]


> [!info] 建议复习原书图表：第 289 页 - 图 5-31
> 一句话概括：列出工具后，LLM 选定工具并通过 server 执行；
> 核心结论是**选择权在 LLM，执行权在 server**。

![[Pasted image 20261202084558.png|398]]

> [!info] 建议复习原书图表：第 290 页 - 图 5-32
> 一句话概括：工具结果经 LLM 处理后回传 host 再到用户；
> 核心结论是**agent 能「发现存在的工具 → 选择 → 使用」，且几乎不必操心 API 废弃问题**。

![[Pasted image 20261202084623.png|429]]

> [!note] 协议细节（p290）
> MCP 的消息结构遵循 **JSON-RPC 2.0 Specification**，由 **MCP client 作为 LLM 与协议之间的中间人**传达。
> 前提：LLM **仍需具备工具调用能力**——MCP 解决的是「如何描述与传输」，不是「如何产生调用意图」。

> [!tip] 实践资源（p290-291）
> 书内 GitHub 仓库另有一个 notebook，逐步把 MCP 接入 TinyAgent。

#### Skills（p291）

> [!abstract] 本节主线
> 工具与 [[MCP]] 解决了「**能做哪些动作**」，但没解决「**何时做、按什么顺序做**」。
> **[[Skills]]**（Anthropic 提出）= 一组**指令 + 脚本 + 资源**，承载**程序性知识（procedural knowledge）**，教 agent **做什么、什么时候做、怎么做**。

- 动机：agent 不了解你团队的**工作流、偏好的工具、编码规范**。每次初始化都要重申「用 uv 别用 pip」很烦（p291）。
- 例子：做演示文稿 = 先联网搜资料（**工具**）→ 自己总结（**本体能力**）→ 逐页生成幻灯片（**工具**）。这个「配方（recipe）」既包含工具，也包含**使用顺序与方式**（p291）。

**渐进式披露（progressive disclosure）三层（p291）**

| 层 | 内容 | 何时加载 |
|---|---|---|
| **Layer 1** | Skill 的**元数据**（name、description） | **始终加载** |
| **Layer 2** | Skill 的**主体指令** | **被激活时**加载 |
| **Layer 3** | **附加资源**（脚本、参考资料） | **需要时**加载 |

示例场景：把会议转录与草稿笔记转成**带 action items 的结构化会议纪要**（p291）。

##### The SKILL.md（p292）

- **每个 Skill 必须有 `SKILL.md`**。文件开头是**元数据**，`name` + 简短 `description`（p291-292）。
- 示例：

```yaml
name: meeting_notes
description: "Use this skill when you want to turn meeting transcripts and notes into structured decisions and action items."
```

- 首次交互时，**只有 name 与 description 被提供给 agent**（通常放进 system prompt），供它判断「这个任务值不值得深入看这个 Skill」。
- **无论你加多少个 Skill，它们的 name 与 description 都会被共享**给 agent（p292）。
- 元数据用 **YAML** 格式化，以便与正文清晰分隔。

> [!info] 建议复习原书图表：第 293 页 - 图 5-33
> 一句话概括：`SKILL.md` 的结构解剖（YAML 元数据 + Markdown 正文指令）；
> 核心结论是**正文指令只有在 agent「索取」时才给——这是 [[上下文工程]] 的直接应用，避免无关的长指令占用窗口**。

![[Pasted image 20261202085607.png|396]]

> [!note] 关键解析（p292）
> 把 Skill 的正文想象成一个**agent 可以调用的工具**：调用它就能拿到完成任务所需的上下文。之所以不预先给出，是因为**有些 Skill 很长且与当前 query 无关**。

##### The Bundled Resources（p293）

- 动机：Skill 很快会变得又大又难维护。同样是 1:1，**和经理开** 与 **和同事开**、**和下属开**、**和外部伙伴**、**团队会** 结构都不同（p293）。
- 解法：**不要把所有东西塞进 `SKILL.md`**，而是在 Skill 目录里**捆绑额外文件**并从 `SKILL.md` 引用（p293）。
- 文件类型不限，**唯一要求是 agent 能访问它们**；典型是 **Python 文件（执行特定函数）**与 **Markdown 文件（附加指令）**（p293-294）。
- 目录结构（p294-295）：

```
meeting_notes/
├── SKILL.md
├── scripts/
│   └── extract_action_items.py
└── formats/
    ├── one_on_one_manager.md
    ├── one_on_one_colleague.md
    ├── one_on_one_report.md
    ├── team_meeting.md
    └── external_call.md
```

> [!info] 建议复习原书图表：第 294 页 - 图 5-34
> 一句话概括：agent 可以在需要时选择运行附加文件，这些文件提供额外上下文或充当 helper 函数；
> 核心结论是**Skill 目录里只有 `SKILL.md` 是必需的，其余都是按需加载的第三层**。

![[Pasted image 20261202085719.png|431]]

> [!info] 建议复习原书图表：第 295 页 - 表 5-1
> 一句话概括：渐进式披露三层及其 token 开销；
> 核心结论是**把一个「大而全」的 Skill 拆成三层后，常驻成本只有约 100 token**。

**表 5-1：渐进式披露的分层与 token 影响（p295）**

| Layer | File | Activation | Number of tokens |
|---|---|---|---|
| 1 | `SKILL.md` 元数据（YAML） | Always loaded | **~100** |
| 2 | `SKILL.md` 指令（Markdown） | Loaded when activated | **Fewer than 5,000** |
| 3 | Bundled files（Markdown、scripts、data 等） | Loaded when needed | As needed |

> [!tip] 实践资源（p295）
> 书内 GitHub 仓库另有一个 notebook，演示如何给 TinyAgent 加上 Skills 支持。

#### Summary（p295）

- 工具调用让 LLM 能与世界交互；但作为 text-to-text 实体，**LLM 只表达调用意图，真正的执行由用户或外部自动化软件完成**（p295）。
- 一次工具调用的完整流：**creation → definition → selection → calling → output processing**（p295）。
- 三种让 LLM 学会工具调用的方法（p295）：
  1. **[[上下文学习]]**：把 schema 与定义写进 prompt；
  2. **[[监督微调]]**：在特定工具调用能力上微调，代表是 **Toolformer**（最早的成功尝试之一）；
  3. **[[强化学习]]**：当前最主流，代表是 **ToolRL** 与 **Search-R1**，两者都用 **GRPO**（DeepSeek-R1 用的 RL 算法）。
- **[[MCP]]**：标准化工具使用，让工具得以大规模复用而无需定制方案（p296）。
- **[[Skills]]**：工具定义告诉 agent **工具是什么**，Skills 告诉它 **怎么把活干完**——配方、约定、参考资料（p296）。通过 **metadata / instructions / bundled resources** 三层渐进式披露，只在 agent 判定相关时才浮出水面，保持上下文窗口精简（p296）。
- 本章末尾 TinyAgent 同时获得了**提示式**与**原生**工具调用能力，为第 6 章「自主选择与排序工具」铺路（p296）。

> [!note] 本章参考文献锚点（p296）
> Liu et al. 2025（Foundation Agents 综述）；Wang et al. 2024（LLM 自主 agent 综述）；Wang et al. 2024（*What Are Tools Anyway?*）；**Qwen3 技术报告 2505.09388**；**DeepSeek-V3.2 2512.02556**；**ReAct 2210.03629**；Dong et al. 2022（ICL 综述 2301.00234）；**Toolformer（NeurIPS 36: 68539-68551）**；**ToolRL 2504.13958**；Qwen2.5 技术报告 2412.15115；**Search-R1 2503.09516**；GPT-OSS Model Card 2508.10925；**Anthropic，2024-11-25「Introducing the Model Context Protocol」**；Google A2A；AI Agent Protocols 综述 2504.16736。

#### 复习检查清单：第5章

> [!question] 自测（合上书能答出来才算过关）
- [ ] 1. 为什么说「LLM 从不真正调用工具，只输出调用意图」？真正执行调用的是谁？（p242）
- [ ] 2. 工具使用的五个环节按顺序背出来，并说明每个环节对应 `Tools` 类的哪个方法。（p241-242）
- [ ] 3. `multiply(a: str, b: str) -> float` 为什么入参用 `str`？（p244）
- [ ] 4. `Tools.__init__` 里的 `requires_approval` 是干什么的？在哪一章会展开？（p245）
- [ ] 5. `Tools.schemas` 在第一版里返回什么？为什么？（p245）
- [ ] 6. 向 LLM 传达工具定义有哪两大类途径？「Learning」与「Prompting」的区别是什么？（p246）
- [ ] 7. 为什么 Qwen3、DeepSeek-V3.2 这类新模型选择学「通用工具使用」而不是「特定工具」？（p246）
- [ ] 8. 用自然语言定义工具时，为什么必须自己写 validator/parser？它的主要风险是什么？（p246-247）
- [ ] 9. OpenAI 的 `tools` 参数传的是什么？实践中这些 schema 通常被怎么处理？（p248）
- [ ] 10. 工具定义的三条最佳实践是什么？「少于 10 个工具」这个数字出自哪一段？（p249-250）
- [ ] 11. 工具数量变多后，用什么方法缓解「工具发现」问题？为什么不能靠加大上下文窗口？（p250-251）
- [ ] 12. `Tools.parse` 用什么特征判断文本里有工具调用？它如何定位 JSON？（p252）
- [ ] 13. `Tools.execute` 里的 human-in-the-loop 逻辑怎么写？拒绝时返回什么？（p253）
- [ ] 14. 原文说正则抽取有什么缺陷？推荐的两个更稳健的替代方案是什么？（p254）
- [ ] 15. 为什么「没训过 tool-calling token」的模型不能使用 `tool` 角色？替代方案是什么？（p254-255）
- [ ] 16. `observation()` 返回什么？为什么用 `user` 角色 + `OBSERVATION:` 前缀？（p255-256）
- [ ] 17. `is_done()` 的两个停止条件是什么？（p256）
- [ ] 18. `SummarizationMemory` 与 `Tools` 为什么不兼容？解决思路是什么？（p260）
- [ ] 19. THOUGHT / ACTION / OBSERVATION / ANSWER 分别指什么？对应哪个框架？（p261）
- [ ] 20. 提示式 TinyAgent 跑「5.1 times 7.3」返回 `'OBSERVATION: 37.23'`，为什么返回的不是最终答案？（p262）
- [ ] 21. 三种工具学习路径是什么？各自的核心代价与泛化表现如何？（p262）
- [ ] 22. ICL 用在工具调用上，除了写进 prompt，还可以怎么组织示例？（p264）
- [ ] 23. Toolformer 的三个特殊 token 分别是什么含义？给出完整输入输出示例。（p265-267）
- [ ] 24. Toolformer 的数据是怎么造出来的？过滤用了哪三个标准？底座模型是什么？（p268-270）
- [ ] 25. 工具调用 SFT 数据的两大难题是什么？（p269-270）
- [ ] 26. 什么是 TIR（Tool-Integrated Reasoning）？（p270-271）
- [ ] 27. ToolRL 用了什么算法、哪三类分段 token、哪两个奖励、多少条训练样本、微调了哪些模型？（p272）
- [ ] 28. ToolRL 关于「更长推理轨迹」的实验结论是什么？（p273）
- [ ] 29. Search-R1 的模板里 `<think>` / `<search>` / `<information>` / `<answer>` 各起什么作用？（p274）
- [ ] 30. Search-R1 为什么只保留 accuracy reward 而不用 format reward？（p275）
- [ ] 31. 什么是 retrieved tokens 的 loss masking？为什么要做？（p275）
- [ ] 32. `tool_to_schema` 如何通过 `inspect` 生成 schema？`required` 是怎么判定的？（p280）
- [ ] 33. `NativeTools` 与 `Tools` 在 `prompt` / `parse` / `observation` / `is_done` 上的四点差异是什么？（p281-282）
- [ ] 34. 原生调用时，工具名与参数放在消息的哪个字段？结果用什么角色回传？（p283）
- [ ] 35. MCP 的 N×M 问题是什么？如何降为 N+M？谁发布、何时发布、被比作什么？（p283-284）
- [ ] 36. 手工维护工具定义有哪三个负担？（p284-285）
- [ ] 37. MCP 的 host / client / server 各自职责是什么？host 与 client 的关键区别？（p286）
- [ ] 38. MCP server 暴露的三类原语是什么？各举一例。（p286）
- [ ] 39. MCP 完整流程 12 步，能复述关键步骤（发现工具 → LLM 选择 → server 执行 → 结果回传 → 总结）吗？（p287-290）
- [ ] 40. MCP 的消息遵循什么规范？client 在其中扮演什么角色？（p290）
- [ ] 41. Skills 解决的是工具与 MCP 没解决的什么问题？（p291）
- [ ] 42. 渐进式披露的三层分别是什么？各层的 token 量级是多少？（p291、p295）
- [ ] 43. `SKILL.md` 中哪部分是始终加载的？为什么正文不预先给 agent？（p292）
- [ ] 44. Skill 目录里唯一必需的文件是什么？bundled resources 可以是什么类型？（p293-295）

### 6. Planning and Reflection（p297）

> [!abstract] 本章主线
> 第 3 章讲的**推理能力**在 agentic 系统里最重要的两个落地形态就是**规划（planning）**与**反思（reflection）**。
> - **规划**：把初始 query 拆成子任务（[[任务分解]]），再自主地把动作排成序列去执行（[[动作序列化]]）。
> - **反思**：对已做的事做内部批判，形成反馈闭环，**避免陷入局部最优（local minimum）**。
> 规划与反思相辅相成：**初始计划必须是可变的（malleable）**，出问题时要能动态调整（p297）。

- 动机示例：让 agent 给代码库加一个 feature，典型步骤为（p297）：
  1. Clarify requirements
  2. Analyze the existing codebase
  3. Design the feature
  4. Implement the feature
  5. Test the feature
  6. Update documentation
- 这些步骤**可以反复执行**（比如遇 bug 就回到 implement + test），**迭代循环本身是 agent 的基本组成部分**（p297）。

> [!info] 建议复习原书图表：第 298 页 - 图 6-1
> 一句话概括：planning 是单个 agent 的**最后一个核心组件**（在 LLM/推理、工具、记忆之后）；
> 核心结论是**到这里，单 agent 的四大件才算齐：推理 + 工具 + 记忆 + 规划**。

#### Planning（p298）

> [!note] 定位（p298）
> 高级推理（reasoning / extended thinking）让 LLM 能够**规划自己的行为**。实现规划的方法论非常多，本章分两大块：**任务分解**（先出计划）与**动作序列化**（边执行边调整）。

##### Task Decomposition（p298）

- 定义：把初始 query 拆成子任务（subtasks）；子任务还可以再有自己的子任务（p298）。

> [!info] 建议复习原书图表：第 299 页 - 图 6-2
> 一句话概括：推理 LLM 把用户 query 转成结构化的步骤计划；
> 核心结论是**计划是一棵树（task → subtasks），不是一条平铺列表**。

![[Pasted image 20261210093156.png|520]]

> [!info] 建议复习原书图表：第 301 页 - 图 6-3
> 一句话概括：规划与工具使用结合——先出三步计划，第一步「分析现有代码库」用工具调用取回代码，之后可能**更新计划**再继续；
> 核心结论是**计划在执行过程中会被修订，而非一次性定稿**。

![[Pasted image 20261210093219.png|306]]

> [!warning] 语料缺失标注
> p300 在语料中为**空白页**，图 6-3 的图注出现在 p301。推测 p300 是整页插图，扫描/OCR 未提取文字，此处不编造内容。

**Chain-of-Thought（p301）**

- [[思维链]]（CoT）实现方式：给示例（few-shot）或只说一句 **「Let's think step-by-step」**（zero-shot）（p301）。
- **关键洞察**：CoT 的逐步推理**本身就是任务分解**——原始 query 被拆成一串依赖前序结果的推理步骤（p301）。

> [!info] 建议复习原书图表：第 301 页 - 图 6-4
> 一句话概括：CoT 通过「think step-by-step」把问题拆成顺序推理子步；
> 核心结论是**CoT 最初是为了「让模型把思考说出来」以扩展 test-time compute，但这个「思考」完全可以当计划用**。

![[Pasted image 20261210093244.png|407]]

示例（p301-302）：

```
User: Add a new feature to my existing codebase. Let's think step-by-step.

LLM (CoT):
First, I need to clarify the requirements. ...
Second, I should analyze the existing codebase to understand the architecture.
Third, I need to design the feature and make sure nothing is left out.
Fourth, I should implement the feature ... without changing its original functionality.
Fifth, I must test the feature thoroughly through unit and integration tests.
Finally, I need to update the documentation to explain how the new feature works.

LLM (Plan):
The plan will be as follows:
[ ] Clarify requirements
[ ] Analyze the existing codebase
[ ] Design the feature
[ ] Implement the feature
[ ] Test the feature
[ ] Update documentation
```

> [!note] 结论（p302）
> **CoT 是通用的任务分解技术，不只是「把思考说出来」**。

**CoT 的变体：自一致性与思维树（p302-303）**

| 方法 | 机制 | 与 CoT 的区别 |
|---|---|---|
| **[[自一致性]]（Self-consistency）** | 生成**多条不同路径**，选**最一致的答案** | 同样先分解成子任务，但采样多条路径再投票 |
| **[[思维树]]（Tree of Thoughts）** | 探索**多条可能的推理路径**，每个节点是一个任务/「thought」 | 不是线性链，而是**树**；可用 **Beam Search / 蒙特卡洛树搜索 + reward model** 选最佳路径 |

> [!info] 建议复习原书图表：第 303 页 - 图 6-5
> 一句话概括：四种处理 query 的方式对比——普通 prompting、CoT、自一致性、思维树；
> 核心结论是**从「一条链」到「多条链投票」再到「树搜索」，本质是拿更多 test-time compute 换更高的路径质量**。

![[Pasted image 20261210093402.png|327]]

**显式规划：Least-to-Most prompting（LtM）（p303）**

- 2022 年提出，建立在 CoT 之上：先**把问题分解成子问题**，再**逐个求解**（p303）。
- 与 CoT 的关键差异：**每个子问题的解会回喂给 LLM 用于求解下一个子问题**（p303-304）。

> [!info] 建议复习原书图表：第 304 页 - 图 6-6
> 一句话概括：CoT 产出线性 trace，LtM 显式分解问题并按序求解子问题；
> 核心结论是**LtM 把「分解」和「求解」显式分成两个阶段，并让前一阶段的答案成为后一阶段的输入**。

![[Pasted image 20261210093513.png|373]]

两阶段实操（p305）：
1. **Problem reduction**：把原问题分解成一组可管理的任务；
2. **Sequentially solve subquestions**：逐个求解；每解完一个，把**上一个子问题与其答案**追加进 prompt。

> [!info] 建议复习原书图表：第 307 页 - 图 6-7
> 一句话概括：LtM 解数学应用题——先拆子问题、再逐步求解直到最终答案；
> 核心结论是**LtM 依赖 few-shot 示例来教会模型「怎么拆」和「怎么解」**。

![[Pasted image 20261210093925.png|455]]

> [!warning] 语料缺失标注
> p306 在语料中为**空白页**，图 6-7 图注出现在 p307（整页插图，无提取文本）。

**Zero-shot 路线：plan-and-solve prompting（p307）**

- 是 zero-shot CoT 的直接扩展：不说「Let's think step-by-step」，而是**先让模型制定计划，再逐步求解**（p307）。
- 两步（p307）：
  1. **Prompting for reasoning generation**：模型先生成计划，然后逐步执行求解；
  2. **Answer extraction**：处理上一步输出，产出最终答案。

> [!info] 建议复习原书图表：第 309 页 - 图 6-8
> 一句话概括：plan-and-solve 在数学题上的流程——计划与执行发生在**同一次推理步骤内**；
> 核心结论是**plan-and-solve = zero-shot CoT + 显式「先计划」指令**。

![[Pasted image 20261210094155.png|391]]

> [!note] 时代背景（p309）
> 这些 prompt 反复使用 Q/A 结构，是因为早期 LLM 主要被训练成**补全 prompt**，需要额外引导才知道要回答。这些输出本质上就是推理 LLM 的「thinking」过程，只是对普通 LLM 而言是隐式的。
> 如今多数 LLM **无需复杂指令或专用 prompt** 就能生成高级计划——但往往需要**在 CoT / planning 类推理轨迹上训练过**才能有效推理与规划。

##### Action Sequencing（p309）

> [!abstract] 本节主线
> LtM 与 plan-and-solve 只是**把问题拆开顺序求解**，它们适用于 LLM，**还不是 agent**。
> **[[动作序列化]]** = agent 在决定了（子）目标之后，**自主地一个接一个排定动作序列**，把自己从当前状态持续推进到目标状态（p309）。
> 它要求的不只是好计划，还有**高效**的步骤集合：编码 agent 若跳过「读代码库」，就会低效甚至产生冗余（p309）。

> [!info] 建议复习原书图表：第 310 页 - 图 6-9
> 一句话概括：agent 在迭代循环里不断生成 thoughts、actions、observations；
> 核心结论是**动作序列化依赖 LLM 的推理能力，根据前序步骤的新信息动态调整计划——这也解释了 agent 为何能在初始计划之后自主行动**。

![[Pasted image 20261210094449.png|339]]

**Reason and act with prompting（p310）**

> [!info] 建议复习原书图表：第 311 页 - 图 6-10
> 一句话概括：在 [[ReAct]] 之前，reasoning 与 acting 被当作**两种分离的能力**；
> 核心结论是**二者分离会让 agent 难以迭代**——这正是 ReAct 要解决的痛点。

![[Pasted image 20261210094516.png|406]]

**[[ReAct]] 框架（p311）**

- 全称 **Reason and Act**（Yao et al., 2022）。与 CoT 的关键区别：**CoT 把推理嵌在规划里，ReAct 把推理与规划解耦**（p311）。
- 灵感来源：**推理取自 CoT，行动取自工具使用**，二者结合（p311）。

> [!info] 建议复习原书图表：第 312 页 - 图 6-11
> 一句话概括：ReAct 把推理与行动融合——LLM 产出推理轨迹、执行动作、观察结果；
> 核心结论是**推理与行动交错（interleaving）产生反馈循环，这是第一批真正自主系统的来源**。

![[Pasted image 20261210094636.png|454]]

- 每个循环里模型被要求把文本输出分成三个部分（p311-312）：

| 组件 | 含义 |
|---|---|
| **Thought** | 对当前处境的推理步 |
| **Action** | 要执行的一组动作（如工具） |
| **Observation** | 对**动作结果**的推理步 |

> [!info] 建议复习原书图表：第 313 页 - 图 6-12
> 一句话概括：只要模型指令跟随能力够强，ReAct 可以**纯靠 prompting** 实现；
> 核心结论是**通常会加入 thought/action/observation 的 few-shot 示例来确保模型对上预期行为**。

![[Pasted image 20261210094948.png|485]]

> [!note] 规模与记忆（p313-314）
> ReAct agent 理论上可以跑**几百个循环**，但必须记住先前的步骤与结果才能有效继续。对几十到上百步的 agent，**记忆组件（尤其是上下文工程）至关重要**。

> [!info] 建议复习原书图表：第 316 页 - 图 6-13
> 一句话概括：用 ReAct 框架跑两轮完整的 THOUGHT / ACTION / OBSERVATION；
> 核心结论是**LLM 通过迭代 thought 与 observation 来规划动作、观察输出、相应调整，直到达成预定目标才停**。



> [!warning] 语料缺失标注
> p315 在语料中为**空白页**，图 6-13 图注出现在 p316（整页插图，无提取文本）。

**实现 `ReAct` 类（p316-317）**

```python
import re
from illustrated_agents.chapters.ch2 import Response

class ReAct:
    """ReAct module."""

    def __init__(self, max_steps: int = 10):
        """Initialize ReAct module.

        Arguments:
            max_steps: Maximum number of ReAct steps to perform.
        """
        self.max_steps = max_steps

    @property
    def prompt(self) -> str:
        return """
# ReAct (Reason and Act)

You are a ReAct agent that performs exactly ONE step per turn.

## ReAct Format

You use the following format for each step:

THOUGHT: [Your reasoning about what to do next]
ACTION:
{
    "tool": "a_tool_name",
    "kwargs": {"param": "value"},
}

An observation will be provided after each action. You do not generate the 
observation yourself.

## ReAct Completion

To provide the final answer to the task, use an action blob with "tool": 
"final_answer" tool. 
It is the only way to complete the task, else you will be stuck on a loop. 
So your final output should look like this:

ACTION:
{
    "tool": "final_answer",
    "kwargs": "insert your final answer here"
}

Use the `final_answer` tool when you are completely done with all subtasks and 
have the final answer ready.
You can also use `final_answer` to directly reply to a user's question without 
using any other tools.

"""

    def parse(self, response: Response) -> Response:
        """Parse a ReAct formatted response into THOUGHT and ACTION."""
        text = response.content

        # The patterns for each section
        patterns = {
            "THOUGHT": r"THOUGHT:\s*(.+?)(?=ACTION:|OBSERVATION:|$)",
            "ACTION": r"ACTION:\s*(.+?)(?=THOUGHT:|OBSERVATION:|$)",
        }

        # Extract each section using regex
        result = {}
        for key, pattern in patterns.items():
            match = re.search(pattern, text, re.DOTALL)
            result[key] = match.group(1).strip() if match else ""

        # Update Response and extract only the action
        response.content = result["ACTION"]
        response.reasoning = result["THOUGHT"]
        return response
```

三点拆解（p317）：

| 点 | 说明 |
|---|---|
| ① `max_steps` | 决定 TinyAgent 自主行为的最大步数；agent 可以提前停，但**这防止它陷入死循环**；默认 **10** |
| ② `.prompt` | 类似 `Tools`，提供 ReAct 行为上下文：规定 `## ReAct Format` 与 `## ReAct Completion`。注意：**此实现假定动作走 `Tools` 而非 `NativeTools`** |
| ③ `.parse` | 把 THOUGHT / ACTION 拆进 `Response.reasoning` 与 `Response.content`。原因（第 5 章）：**`Tools` 假定 tool call 最初在 `Response.content` 里**，因为它是提示式调用 |

**把 ReAct 接进 TinyAgent：自主性 = 一个 for 循环（p317-319）**

```python
from illustrated_agents.chapters.ch2 import Response, Trajectory
from illustrated_agents.chapters.ch4 import Memory
from illustrated_agents.chapters.ch5 import Tools

class TinyAgent:
    """A minimal, modular, and educational agent framework."""

    def __init__(self, llm: LLM, memory: Memory, tools: Tools, planner: ReAct):
        self.llm = llm
        self.memory = memory
        self.tools = tools
        self.planner = planner

        self.trajectory = Trajectory()

        # Build system prompt with all components
        system_prompt = "You are a helpful assistant.\n\n"
        system_prompt += self.planner.prompt
        system_prompt += self.tools.prompt
        self.memory.add("system", system_prompt)

    def run(self, task: str) -> str:
        """Run the agent on a task."""
        self.memory.add("user", task)
        self.trajectory.initialize(task)

        # *Autonomy* loop
        for step in range(self.planner.max_steps):
            result = self._step()
            if result is not None:
                return result

        return "Max steps reached without completion."

    def _step(self) -> str | None:
        """Perform a single step."""
        # THOUGHT: Generate response and add to memory
        response = self.llm.generate(
            self.memory.get_messages(), tools=self.tools.schemas
        )
        self.memory.add("assistant", response.content, tool_call=response.tool_call)

        # Tool parsing
        response = self.planner.parse(response)
        response = self.tools.parse(response)

        # ANSWER: Stopping mechanism
        if self.tools.is_done(response):
            self.trajectory.add(response)
            return response.content

        return self._execute_action(response)

    def _execute_action(self, response: Response) -> None:
        """Execute a tool action."""
        # ACTION: execute tools
        result = self.tools.execute(response)

        # OBSERVATION: add tool results to memory and display
        role, observation = self.tools.observation(result)
        self.memory.add(role, observation)
        self.trajectory.add(response, observation)

        return None
```

三处改动（p318）：
1. 把 **ReAct 指令加入 system prompt**（`planner.prompt` 在 `tools.prompt` 之前）；
2. 在 `.run` 里加 **autonomy loop**（`for step in range(self.planner.max_steps)`）；
3. 解析 LLM 响应为 **THOUGHT / ACTION**（`planner.parse` 之后再 `tools.parse`）。

> [!note] 全书最重要的一句工程结论（p318）
> **从「会调工具的 LLM」到「自主 agent」，真正需要的就是一个 for 循环。**

**跑一个多步任务（p319）**

```python
from illustrated_agents.chapters.ch2 import LLM
from illustrated_agents.toolbox import add, multiply, subtract

# Gemma 3 12B (no native thinking or tool calling)
llm = LLM(model="gemma3:12b")

tools = Tools()
tools.add_tool("add", add, "add(a: str, b: str)")
tools.add_tool("subtract", subtract, "subtract(a: str, b: str)")
tools.add_tool("multiply", multiply, "multiply(a: str, b: str)")

memory = Memory()
react = ReAct(max_steps=10)
agent = TinyAgent(llm=llm, tools=tools, memory=memory, planner=react)

agent.run("What is (4.6 + 6.685) x 4, and then subtract 3.14 from the result?")
```

```
'42.0'
```

轨迹（p320）：

```python
[
  {'query': 'What is (4.6 + 6.685) x 4, and then subtract 3.14 from the result?',
   'steps': [
     Step(thought='First, I need to add 4.6 and 6.685. Then, I need to multiply the result by 4. Finally, I need to subtract 3.14 from that final result.',
          action={'tool': 'add', 'kwargs': {'a': '4.6', 'b': '6.685'}},
          observation='OBSERVATION: 11.285', answer=None, metadata=None),
     Step(thought="Now that I've added 4.6 and 6.685, which resulted in 11.285, I need to multiply this by 4.",
          action={'tool': 'multiply', 'kwargs': {'a': '11.285', 'b': '4'}},
          observation='OBSERVATION: 45.14', answer=None, metadata=None),
     Step(thought='I have now multiplied 11.285 by 4, obtaining 45.14. The final step is to subtract 3.14 from this result.',
          action={'tool': 'subtract', 'kwargs': {'a': '45.14', 'b': '3.14'}},
          observation='OBSERVATION: 42.0', answer=None, metadata=None),
     Step(thought="I've completed all the necessary calculations. ... The final answer is 42.0.",
          action=None, observation=None, answer='42.0', metadata=None)
   ]}
]
```

四步解读（p321）：
1. **add** —— 在 THOUGHT 里**先把整段计划写出来**，第一步是相加；
2. **multiply** —— 反思上一步动作，继续下一步；
3. **subtract** —— 同上；
4. **返回最终答案** —— 发现全部算完，用 `final_answer` 工具结束。

> [!note] agent 的四大件（p321）
> **推理 LLM**（大脑，决策与规划）+ **工具**（与环境交互）+ **记忆**（不忘过去的动作与观察）+ **规划**（任务分解 + ReAct 之类的框架产生自主行为）。
> 四者合到一个系统里，且这个系统能**持续运行**（while / for 循环），**这就是 agent**。

> [!info] 建议复习原书图表：第 322 页 - 图 6-14
> 一句话概括：动作序列化让 LLM 迭代处理一个问题直到解决，并展示这些组件如何组装；
> 核心结论是**第 5 章的工具是单轮（single-turn）的，ReAct 类框架把它变成多轮（multi-turn），从而完整用上记忆、工具与规划**。

![[Pasted image 20261210095221.png|456]]

**Reason and Act with supervised fine-tuning：FireAct（p322）**

- 动机：ReAct 这类 prompting 常需要 few-shot 才能调对，**浪费上下文 token 且难调**（p322）。
- **FireAct** 是最早把 ReAct 轨迹拿去微调小模型的工作之一，两步（p322-323）：
  1. 用 **GPT-4** 对多个数据集的问题生成**不同种类**的轨迹（CoT、ReAct、Reflexion）——**不同问题需要不同方法论**：简单问题只要 CoT 式推理，可能需要多轮的问题才用 ReAct；
  2. 把所有轨迹**统一转换成 ReAct 格式**（如 CoT 变成「只有一轮的 ReAct」：thought = 中间推理，action = 返回答案，**没有 observation**），然后用它微调**小模型 Llama 2**。

> [!info] 建议复习原书图表：第 323 页 - 图 6-15
> 一句话概括：用多种 prompt 模板（CoT / ReAct / Reflexion）生成轨迹，**只保留正确的轨迹**做 SFT；
> 核心结论是**统一格式 + 只留正确轨迹，是把多种推理范式蒸馏进一个小模型的关键**。

![[Pasted image 20261210095318.png|552]]

- 实验：**full fine-tune** 与 **LoRA**（Low-Rank Adaptation，只微调模型的一小部分）都试了（p323）。
- 结果：**轨迹微调优于提示式 ReAct**；更重要的是**不再需要 few-shot 示例**来制造 ReAct 循环 → 推理更高效、不再无谓占用上下文（p323）。

**Reason and Act with reinforcement learning：ETO（p323）**

- SFT 的局限（承接第 5 章）：LLM **模仿**示例数据而不是从经验中适应，**缺乏探索环境的能力**，容易导致次优策略（p323）。
- **ETO（Exploration-based Trajectory Optimization）** 两步（p323-324）：
  - **Step 1**：用 ReAct 数据对 **Llama-2-7B Chat** 做 SFT，得到具备内在规划能力的 base agent；数据集是**需要多步规划与动作**的任务，例如 **ALFWorld**（模拟家庭的文本环境，任务如「把番茄洗干净放到台面上」「用台灯检查闹钟」）。
  - **Step 2**：在**探索阶段**与**训练阶段**之间迭代切换。

ALFWorld 真实样例（p324）：

```
You are in the middle of a room. Looking quickly around you, you see a safe 1,
a shelf 4, a drawer 2, a bed 1, ... and a garbagecan 1.

Your task is to: examine an alarmclock with the desklamp.

> go to desk 1
You arrive at loc 8. On the desk 1, you see a pen 1, a bowl 1, a alarmclock 2, ...

> take alarmclock 2 from desk 1
You pick up the alarmclock 2.

> go to sidetable 2
You arrive at loc 1. On the sidetable 2, you see a desklamp 1, and an alarmclock 1.

> use desklamp 1
You won!
```

> [!info] 建议复习原书图表：第 325 页 - 图 6-16
> 一句话概括：用成功的 ReAct 轨迹（任务 + 轨迹）做 SFT；
> 核心结论是**作者把这里的 SFT 称为 behavior cloning（行为克隆）/ imitation learning（模仿学习）**——因为它鼓励模型模仿数据里的行为，而不是自己找出正确答案。

> [!info] 建议复习原书图表：第 326 页 - 图 6-17
> 一句话概括：ETO 的两个阶段——exploration（base agent 与环境交互，采样**失败轨迹**并与已收集的成功轨迹配对）与 optimization（用 **DPO** 微调）；
> 核心结论是**「成功/失败轨迹对」提供对比信息，训练目标是提高成功轨迹的似然、降低失败轨迹的似然**。

> [!note] 通用范式（p326）
> **先 SFT 再 RL** 是这些模型的强学习范式：SFT 教会正确的行为与格式（打地基），RL 再通过探索与利用（exploration & exploitation）自我提升。

**原生 ReAct：不再需要 THOUGHT/ACTION/OBSERVATION 提示（p327）**

- 用 SFT 或 RL（或两者）训练后，**不需要再用提示实现 ReAct**——提示式方案很脆弱（brittle）且占用大量 system prompt（p327）。
- 三者的替换关系（p327）：

| 原组件 | 原生替代 |
|---|---|
| THOUGHT | `Response.reasoning` + `NativeReAct` |
| ACTION | `Response.tool_call` + `NativeTools` |
| OBSERVATION | 把工具输出加入 memory，得到 **`tool` 角色** |

```python
from illustrated_agents.chapters.ch2 import LLM

# Gemma 4 E4B (with native thinking and tool calling)
llm = LLM(model="gemma4:e4b", think=True)
```

```python
from illustrated_agents.chapters.ch6 import ReAct

class NativeReAct(ReAct):
    """ReAct using native LLM reasoning instead of text-based parsing."""

    @property
    def prompt(self) -> str:
        return ""

    def parse(self, response):
        return response
```

> [!note] 极简结论（p327-328）
> 有了原生工具调用与原生推理，**ReAct 专用的 prompt 与解析都不需要了**，剩下的只有一个 for 循环。模型**每一步自己决定**是推理（`Response.reasoning`）、调工具（`Response.tool_call`）还是给最终答案（`Response.content`）。

运行结果（p328-330）：`'The result is 42.0.'`，四步为 **Step1 推理+add+观察 / Step2 multiply / Step3 subtract / Step4 推理+答案**。

> [!warning] 行为差异（p330）
> 原生版本**在调用工具时跳过了推理**（中间几步的 `thought` 为空）。不同 LLM 行为不同，但**大体都归结为这类循环**——不要以为「每一步都必须有 thought」。
> 另外最后一步的 metadata 记录了 `'model': 'gemma4:e4b', 'prompt_tokens': 325, 'completion_tokens': 267`，可用于成本核算。

**WHAT WE BUILT（p330-331）**

```
TinyAgent/
├── agent.py      ← Updated (Autonomy with a for-loop!)
├── llm.py
├── memory.py
├── planning.py   ← New (Added the ReAct (Reason and Act) framework)
├── toolbox.py
├── tools.py
└── trajectory.py
```

> [!note] 教学意图（p331）
> 同时展示提示式与原生两种能力，是为了看清 agent 背后到底怎么工作。**如果直接跳到原生能力，大部分行为会变成一个黑箱。**

#### Agents That Continuously Improve（p331）

> [!abstract] 本节主线
> 与其依赖训练阶段或 reward model 来改进，agent 开始依靠**自生成的反馈闭环**在行动中持续改进。
> 反馈能防止陷入**局部最优**。但注意：**并非所有反馈等价**，而且 LLM 在行动时参数本质上是静态的，因此「持续自我改进」很难做（p331）。
> 两块：**[[反思]]**（Reflection）与**[[自我改进]]**（Self-Improvement）。

##### Reflection（p331）

> [!note] 环境反馈 ≠ 反思（p331）
> 环境反馈是「我做 X（动作），环境回 Y（反馈）」；
> **反思（reflection）通常指内部过程——LLM 批判性地审视自己的输出与过程**。反思也可以与外部来源配合。

> [!tip] 本节所有技术都是 **prompting 技术**，实现起来相对直接（p331）。

**[[Self-Refine]]（p331）**

- 机制：LLM **自己给自己反馈并修订自己的结果**，相当于自己当自己的编辑（p331）。流程：
  1. 生成**初始答案**；
  2. **自我批判**（feedback）；
  3. 基于反思**修订**答案（refine）；
  4. 循环直到满足停止条件（**步数上限**或 **LLM 引导的停止机制**）。

> [!info] 建议复习原书图表：第 332 页 - 图 6-18
> 一句话概括：Self-Refine 的主流程——同一个 LLM 持续精炼自己生成的输出；
> 核心结论是**初始输出、反馈、修订输出全部由同一个 LLM 产生，所以叫 Self-Refine**。

> [!info] 建议复习原书图表：第 333 页 - 图 6-19
> 一句话概括：论文示例——从一次初始输出开始，进入「反馈 → 修订」的迭代循环；
> 核心结论是**这个框架最初是围绕「LLM 精炼自己的输出」设计的，原文并未提及 agentic 系统**——下一步的 Reflexion 才把它接进 agent。

**[[Reflexion]]（p333）**

- 定位：更彻底、也更成功的让 agent 具备反思行为的提示框架——**agent 通过内部与外部反馈，用语言（verbally）反思先前的任务**（p333）。
- 三个 LLM 实体（p333-334）：

| 实体 | 职责 |
|---|---|
| **Actor LLM** | 基于 ReAct 的 LLM，根据观察与轨迹数据执行动作；可视为 agent 的**主脑** |
| **Evaluator LLM** | 评估 Actor 生成的当前轨迹与输出的质量，**产出标量奖励**（回答「Actor 做得有多好？」） |
| **Self-Reflection LLM** | 基于**完整轨迹 + Evaluator 输出**生成更细致、更具体的反馈（reflective summary）给 Actor 使用 |

- 终止条件：**Evaluator LLM 判定 Actor 的答案正确**为止（p334）。
- 三者分工：**Actor 出动作、Evaluator 出停止信号、Self-Reflector 出反思反馈**（p334）。
- 记忆配合：**轨迹存进短期记忆（conversation memory）**，**反思经验存进长期记忆**（p334）。

> [!info] 建议复习原书图表：第 335 页 - 图 6-20
> 一句话概括：Reflexion 的三角色流程——Actor 执行 → Evaluator 打分 → Self-Reflection 生成反思 → 反馈给 Actor 重试；
> 核心结论是**反思以「言语（verbal）」形式写入 episodic memory，从而在后续 trial 中改进决策**。

- 同类技术还有 **CRITIC**（p335-336）：从初始输出开始，借助**外部工具**（如搜索）获得更多信息来修订——**说明反馈可以来自自身，也可以来自环境**。

> [!warning] 关键局限（p336）
> 所有这些提示式技术**只是把 agent 引导到我们描述过的行为，并没有把该行为固化进模型参数**。要让它成为 agent 的「天性」，必须微调。

##### Self-Improvement（p336）

> [!abstract] 本节主线
> 反思是持续自我改进的第一步；但要形成「反思 → 推理 → 任务生成」的自持闭环，**RL 已被证明能在几乎不需要人工标注数据的情况下带来看似无界的自我改进**（p336）。

- 演进脉络（p336）：
  - 早期：**RISE**（Recursive Introspection）——通过迭代尝试与更新策略来**模仿/使用 RL**，额外加入内省步骤以持续改进输出；
  - 近期：**R-Zero** 与 **TTRL** —— **自己生成训练数据 + 用 RL 持续自我改进与演化**，边批判边改进自己的输出。

**[[TTRL]]：Test-Time Reinforcement Learning（p336）**

- 动机：泛化良好的 agentic 轨迹标注数据难造且昂贵；自博弈/自经验在 RL 中很常见，但往往需要监督数据（query/reasoning/answer 三元组），而这对复杂真实任务很难收集（p336）。
- 核心主张：**在 test-time 用 RL 更新模型**——LLM 在与环境交互时学习，**不需要监督数据**（p336）。
- **四步流程**（p336-337）：
  1. 对给定 query **重复采样**，生成多个候选输出。作者**每个 query 采样 16 条输出，temperature = 0.6**，确保输出足够不同；
  2. 用 **多数投票（majority voting）** 从 16 条里选出最佳答案；
  3. 根据**投票结果与 16 条输出的一致性**生成奖励；
  4. 用该奖励作为 **GRPO** 的信号，在模型与环境交互时改进模型。
- 实验模型族：**Qwen2.5-7B、LLaMA-3.1-8B-Instruct、Mistral-8b-Instruct-2410、DeepSeek-R1-LLaMa-8B**（p336）。

> [!info] 建议复习原书图表：第 337 页 - 图 6-21
> 一句话概括：TTRL 用 GRPO 处理采样出的答案，**把出现次数最多的答案当作训练信号**；
> 核心结论是**多数投票（扩展 test-time compute）与 GRPO（监督式 RL）的优雅组合，让模型无需标注数据就能自产奖励**。

![[Pasted image 20261216102535.png|547]]

> [!warning] 反直觉点：多数投票并不完美（p337）
> **多数不一定正确**。作者的辩护是：RL 里的奖励**允许一定程度的模糊**——它暗示「需要继续探索」而非「持续利用」，从而**防止模型卡在局部最优**。
> 更极端的情况：即便多数是错的、甚至**一个正确预测都没有**，奖励仍然可能是**负的**——这被称为 **「lucky hit（幸运命中）」**：它来自错误的过程，但仍然是「正确」的奖励。

> [!info] 建议复习原书图表：第 338 页 - 图 6-22
> 一句话概括：TTRL 中的 lucky hit——最频繁的答案是错的，但由此产生的信号仍是正确的；
> 核心结论是**TTRL 是「在线（online）RL」：在推理过程中边遇新问题边微调，实现 on-the-fly 适配**。

![[Pasted image 20261216102549.png|451]]

**R-Zero（p338）**

- 思路：让**两个独立模型共同演化（coevolve）并互相挑战**，都从**同一个 base model** 初始化，分别扮演 **Challenger** 与 **Solver**（p338）。实验用 **Qwen3 家族**与 **Llama-3.1 家族**（p338）。
- **Challenger**：生成**对 Solver 而言很难**的合成 query；用 **GRPO** 训练，奖励来自 Solver（p339）。
- Challenger 的奖励构成（p339）：

| 奖励 | 取值范围 | 含义 |
|---|---|---|
| **Uncertainty reward** | 0 ~ 1 | Solver 对其答案的「确定度」= **采样答案中与最常见答案一致的比例**；引导 Challenger 生成**难但可解**的 query |
| **Repetition penalty** | 0 ~ 1 | 惩罚重复，保证 Challenger 生成**多样化**的 query，否则会一直优化同一批难题 |
| **Format reward** | 0 或 1 | query 是否包在 `<question>` 与 `</question>` 标签内 |
| **Composite reward** | 0 ~ 1 | **uncertainty reward − repetition penalty**，并保证不低于 0 |

> [!note] 训练不对称性（p339）
> 训练 Challenger 时 **Solver 被冻结**，只当作 reward model 使用。

> [!info] 建议复习原书图表：第 340 页 - 图 6-23
> 一句话概括：Challenger 通过「给 Solver 出更难的题」来训练，信号是它能否生成难题；
> 核心结论是**难题生成器本身是被 RL 训出来的，而不是人工设计的**。

![[Pasted image 20261216102808.png|431]]

- **训练 Solver**（p340-341）：从 Challenger 采样一批 query，让 Solver 对每个 query 采样多个答案；按多数投票过滤——**太难（正确太少）或太简单（几乎全对）的 query 都被剔除**，只保留「刚好够难」的；然后用 **GRPO** 在精选数据集上微调 Solver。
- Solver 的奖励被简化为 **0 或 1**（答对 1，否则 0），与 TTRL 类似（p341）。

> [!info] 建议复习原书图表：第 341 页 - 图 6-24
> 一句话概括：Solver 通过尝试解决 Challenger 的 query 来训练，信号是它能否解出难题；
> 核心结论是**难度过滤（去掉过难与过易）是提升合成训练数据质量的关键一步**。

![[Pasted image 20261216103121.png|427]]

> [!info] 建议复习原书图表：第 344 页 - 图 6-25
> 一句话概括：Challenger 与 Solver 交替训练、互相竞争（各自都想「赢」）；
> 核心结论是**奖励的不对称设计是精髓：Challenger 拿 0~1 的连续不确定性奖励以探索难度边界，Solver 拿 0/1 二值奖励以保证精确与确定**。

![[Pasted image 20261216103204.png|447]]


> [!warning] 语料缺失标注
> p343 在语料中为**空白页**，图 6-25 图注出现在 p344（整页插图，无提取文本）。

> [!info] 建议复习原书图表：第 344 页 - 图 6-26
> 一句话概括：从「传统预训练 + SFT + RL」到「test-time training」的演进；
> 核心结论是**test-time training 把计算量从训练期挪到推理期，而推理期更容易靠堆算力扩展现有模型**。

![[Pasted image 20261216103321.png|393]]

> [!note] 范式判断（p342）
> TTRL 与 R-Zero 在写作时仍是较新的技术，潜力巨大，可能是**范式转移**：把训练焦点从「预训练 + SFT + RL」转向**无标注数据 + 推理期**。

#### Summary（p345）

- **[[任务分解]]** 让 LLM 把复杂问题拆成各自可解的小问题；CoT 类技术可用于**显式规划**（p344）。
- 规划之后，agent 通过 **Reason and Act** 执行[[动作序列化]]；该行为可从 **prompting、SFT、RL** 三条路获得（p344-345）。
- **ReAct 是让 agent 具备潜在自主性的最后一环**：在这些 ReAct 类框架里，它**自己决定何时停、继续多久**（p345）。
- 更进一步：agent 反思自己的动作序列以进入[[自我改进]]模式。**[[反思]]** 对防止 LLM 与 agent 卡在解法/思路的局部最优至关重要（p345）。
- 收尾于**持续自我改进的新范式（test-time training）**，有望把 agent 的性能与泛化带进新境界（p345）。
- 下一章讲 agent 的评测方法；**由于行为可能很复杂，agent 比 LLM 难评测得多**（p345）。

> [!note] 本章参考文献锚点（p345-346）
> Huang et al. 2024（LLM agent 规划综述 2402.02716）；**Self-consistency 2203.11171**；**Tree of Thoughts（NeurIPS 36: 11809-11822）**；**Least-to-Most 2205.10625**；**Plan-and-Solve 2305.04091**；**ReAct（ICLR 2023）**；**FireAct 2310.05915**；**Reflexion（NeurIPS 36: 8634-8652）**；LoRA（ICLR 2022）；**ETO 2403.02502**；Llama 2（2307.09288）；**DPO（NeurIPS 36: 53728-53741）**；**Self-Refine（NeurIPS 36: 46534-46594）**；**CRITIC 2305.11738**；**RISE（NeurIPS 37: 55249-55285）**；**TTRL 2504.16084**；**R-Zero 2508.05004**；Qwen3 2505.09388；Llama 3 Herd 2407。

#### 复习检查清单：第6章

> [!question] 自测（合上书能答出来才算过关）
- [ ] 1. 「给代码库加 feature」的六个典型步骤是什么？为什么说迭代循环是 agent 的基本组成部分？（p297）
- [ ] 2. planning 是单 agent 的第几个核心组件？四大件是哪四个？（p298）
- [ ] 3. [[任务分解]] 的定义是什么？计划的结构是列表还是树？（p298）
- [ ] 4. 为什么说 CoT 的逐步推理「本身就是任务分解」？（p301）
- [ ] 5. CoT 最初的设计目的是什么？后来被挪用来做什么？（p301-302）
- [ ] 6. 自一致性与思维树各自机制是什么？与 CoT 的关键差别？（p302-303）
- [ ] 7. 选择最佳推理路径时可以借助哪些搜索方法？（p303）
- [ ] 8. LtM（least-to-most）的两阶段是什么？与 CoT 的关键差异？（p303-305）
- [ ] 9. plan-and-solve 的两步叫什么？它与 zero-shot CoT 的关系？（p307）
- [ ] 10. 为什么早期 prompt 里反复出现 Q/A 结构？（p309）
- [ ] 11. [[动作序列化]] 的定义是什么？为什么说 LtM 与 plan-and-solve 还「不是 agent」？（p309）
- [ ] 12. 编码 agent 跳过「读代码库」会导致什么后果？（p309）
- [ ] 13. ReAct 之前，推理与行动被如何处理？这带来什么问题？（p310-311）
- [ ] 14. ReAct 与 CoT 的关键区别：是「把推理嵌进规划」还是「把推理与规划解耦」？（p311）
- [ ] 15. ReAct 每轮循环要求模型输出哪三个组件？各自含义？（p311-312）
- [ ] 16. ReAct agent 理论上能跑多少轮？为什么记忆/上下文工程变得关键？（p313-314）
- [ ] 17. `ReAct.__init__` 的 `max_steps` 默认值是多少？它的作用是什么？（p316-317）
- [ ] 18. `ReAct.parse` 用哪两个正则？把结果分别放进 `Response` 的哪个字段？为什么 content 必须是 ACTION？（p317）
- [ ] 19. 把 ReAct 接进 TinyAgent 需要哪三处改动？（p318）
- [ ] 20. 本书认为从「会调工具的 LLM」到「自主 agent」最核心的改动是什么？（p318）
- [ ] 21. `run()` 里 autonomy loop 的超限返回值是什么？（p318）
- [ ] 22. 复合运算示例中，agent 走了哪四步？第一步的 THOUGHT 有什么特点？（p319-321）
- [ ] 23. 为什么说「工具是单轮的，ReAct 让它变成多轮」？（p322）
- [ ] 24. FireAct 的两步是什么？为什么要把 CoT 轨迹也统一成 ReAct 格式？（p322-323）
- [ ] 25. FireAct 用了哪两种微调方式？相对提示式 ReAct 的两大收益是什么？（p323）
- [ ] 26. ETO 的两个阶段分别是什么？base agent 用什么模型与什么环境训练？（p323-324）
- [ ] 27. 为什么作者把 ETO 里的 SFT 称为 behavior cloning / imitation learning？（p324-325）
- [ ] 28. ETO 用哪种 RL 算法？训练目标（提高/降低什么似然）是什么？（p324）
- [ ] 29. 原生 ReAct 中 THOUGHT / ACTION / OBSERVATION 分别被什么替代？（p327）
- [ ] 30. `NativeReAct` 的 `prompt` 与 `parse` 分别返回什么？为什么可以这么空？（p327-328）
- [ ] 31. 原生 ReAct 与提示式 ReAct 在轨迹上的一个可观察差异是什么？（p330）
- [ ] 32. 为什么本书要同时讲提示式与原生两种实现？（p331）
- [ ] 33. 环境反馈与「反思」的区别是什么？（p331）
- [ ] 34. Self-Refine 的四步循环是什么？停止条件可以是什么？（p331-332）
- [ ] 35. Self-Refine 最初是为 agentic 系统设计的吗？（p333）
- [ ] 36. Reflexion 的三个 LLM 实体及各自职责？终止条件是什么？（p333-334）
- [ ] 37. Reflexion 中短期记忆与长期记忆各存什么？（p334）
- [ ] 38. CRITIC 与 Self-Refine 的关键差异是什么？（p335-336）
- [ ] 39. 提示式反思技术的根本局限是什么？（p336）
- [ ] 40. TTRL 的四步是什么？每 query 采样多少条、temperature 多少？（p336-337）
- [ ] 41. TTRL 里什么叫 lucky hit？作者如何为「多数不正确」辩护？（p337）
- [ ] 42. R-Zero 的两个角色分别是什么？从什么初始化？用了哪些模型家族？（p338）
- [ ] 43. R-Zero 里 Challenger 的四个奖励/信号分别是什么？composite reward 怎么算？（p339）
- [ ] 44. 训练 Challenger 时 Solver 处于什么状态？训练 Solver 时如何过滤 query？（p339-341）
- [ ] 45. R-Zero 中 Challenger 与 Solver 奖励设计的「不对称性」是什么？为什么？（p341-342）
- [ ] 46. test-time training 范式把计算量挪到了哪里？为什么这更容易扩展？（p344）

### 7. Evaluating Agents（p347）

> [!abstract] 本章主线
> 前六章逐个搭好了 agent 的组件。接下来的问题是：**怎么知道它真的有用？**
> 评测（evaluation）是让你从「**看起来能跑**」走到「**我有证据它能跑**」的手段，也是**发现它何时开始失效**的手段。
> 评测是 agent 开发中最被低估（underinvested）的领域之一：团队靠手工测试和直觉的时间往往过长，结果既不敢放心发布改进，也无法在出现回归时定位（p347）。

- 本章路线：**公开基准 → 结果评测（outcome）→ 轨迹评测（trajectory）→ 可靠性 → 安全性 → 自建评测**（p347）。

> [!info] 建议复习原书图表：第 348 页 - 图 7-1
> 一句话概括：本章覆盖从「评测输出」到「评测 agent 中间步骤（轨迹）」的递进；
> 核心结论是**只看最终输出不够，还要看它是怎么走到那儿的**。

#### Public Benchmarks and Leaderboards（p348）

- **基准（benchmark）** = **一组固定的任务** + **一套评分方式**，让不同模型在同一把尺子上被直接比较（p348）。
- 范例：**SWE-bench Verified** —— 收集**真实 GitHub issue**；得分要求是：读 issue 描述 → 探索代码仓库 → 产出能让项目**已有测试通过**的 patch（测试存在但对模型隐藏）；**分数 = 被解决的 issue 百分比**（p348）。
- 通用轮廓：**问题数据集 + 尝试流程 + 把表现压成单个数字的指标**（p348）。

> [!warning] 读表的第一个坑（p349）
> **SWE-bench Verified 上的 80% 与 MMLU 上的 80% 是完全不同的能力主张，用完全不同的方式测出来的。**
> 差异来源：有的分数只跑一次，有的聚合多次（有时聚合方式还有误导性）；有的用确定性测试套件，有的用 **LLM judge**（引入自身偏差）；**有些基准根本不是在测 agent 能力，而是在测底层 LLM 的非 agentic 能力**。

> [!info] 建议复习原书图表：第 350 页 - 图 7-2
> 一句话概括：某次模型发布中的典型基准对比表（来自 Google）；
> 核心结论是**表格里混装了不同性质、不同严格度的分数，必须逐行追问「这分是怎么来的」**。

##### Coding and Software Engineering（p350）

- 定位：**最成熟的一类 agent 基准**，一度成为 agent 评测的金标准，原因很直接——**代码是可验证的：要么能跑、测试通过，要么不能**（p350）。
- **[[SWE-bench]]**（p350）：
  - 每个样例是一个**真实 GitHub issue**，agent 必须产出**能通过的软件 patch**，通常需要**修改多个文件**；
  - **2023 年发布时，最好的 agent 只解决约 2%**；
  - **到 2026 年，公开排行榜上领先的 agent 在 SWE-bench Verified 上突破 70%**；
  - **Verified** 是**经过策展（curated）的版本**，目的是**移除有歧义或不可靠的测试用例**。
- **[[Terminal-Bench]]**：agent 操作 **Linux 终端**去解决软件、系统与环境问题（p350-351）。
- 编码 agent 及其评测在第 10 章展开（p351）。

> [!note] 关键数字（必须记住）
> **SWE-bench：2023 年 ≈ 2% → 2026 年 Verified 上 > 70%。** 这是衡量 agent 能力跃迁最有代表性的一组数字。

##### Tool Use（p351）

- 测的是：**agent 是否以正确的参数调用了正确的工具**——比端到端任务完成更**聚焦**的检查，对应第 5 章的工具调用能力（p351）。

| 基准 | 特点 |
|---|---|
| **[[BFCL]]（Berkeley Function Calling Leaderboard）** | 测**函数调用准确率**，覆盖**数百个 API schema**，包括**嵌套参数**与**歧义输入** |
| **[[τ-bench]]（tau bench）** | 更深：在**真实的多轮客服场景**中测工具使用，要求**遵循特定业务政策**并在长对话中**保持上下文** |

##### Software and Computer-Use Environments（p351）

- 场景：agent 必须在**数字环境**（桌面、浏览器、应用界面）中导航，执行一串动作达成目标（p351）。

| 基准 | 环境 | 特点 |
|---|---|---|
| **[[OSWorld]]** | 模拟计算机环境 | 完成真实任务：编辑文档、管理文件、配置软件 |
| **[[WebArena]]** | 浏览器 | 放在**真实网站的复制品**里（如 Reddit 论坛、GitLab 实例）完成多步目标 |

> [!warning] 与 Terminal-Bench 的关键差别（p351）
> 这一类基准往往需要**与图形界面交互**：点按钮、穿菜单、解释**为人类设计的软件**（如 Excel、在线商店）里的可视元素。Terminal-Bench 是纯终端，不需要 GUI。

##### Real-World Task Completion（p351）

- 目标：检验 agent 能否胜任**知识工作者的 messy、开放式任务**——需要**推理 + 信息检索 + 穿越歧义 + 跨多步多源综合**（p351）。

| 基准 | 特点 |
|---|---|
| **[[GAIA]]** | 提出（当时）困难的真实世界问题，常需要**读文件 + 用网页搜索**得出**可验证的最终答案** |
| **GDPval** | 取自**多个行业与领域的多种职业**的知识工作 |

> [!note] 需求缺口（p351）
> 2026 年一份分析 *How Well Does Agent Development Reflect Real-World Work?* 发现：**当今基准高度聚集在编程领域**，而**雇佣人数最多、创造经济价值最大的职业几乎未被测试**。这个缺口正是未来评测需求最可能落地的地方。

##### Reasoning and Knowledge（p352）

- 这类基准测的是模型对复杂问题的推理与跨领域知识运用，通常是**高难度的考试题**（p352）。

| 基准 | 特点 |
|---|---|
| **[[MMLU]]（Massive Multitask Language Understanding）** | 最早、被引用最广之一；覆盖**数十个学科**，从物理、医学到法律、历史 |
| **[[GPQA]] Diamond** | 更难；聚焦**研究生水平**的物理、生物、化学问题，**刻意设计成连领域专家都难答、且抵抗简单记忆** |
| **Humanity's Last Exam** | 更进一步，汇集**跨学科的极难问题** |

> [!warning] 重要提醒（p352）
> 这一类**往往测的是底层 LLM，而不是「跨多步使用工具的」agent 能力**。把它们放进 agent 对比表时要特别小心。

##### Other Groups of Benchmarks（p352）

- 专门化能力（p352）：
  - **抽象推理谜题**：**ARC-AGI** —— 测**在不熟悉任务上的通用解题能力**；
  - **多模态推理**：**MMMU** —— 必须结合视觉与文本信息；
  - **长上下文检索**：**「needle-in-a-haystack」**（大海捞针）测试——能否在超大文档中定位特定信息。

> [!info] 建议复习原书图表：第 352 页 - 表 7-1
> 一句话概括：基准分类总表（类别 / 代表性基准 / 测什么）；
> 核心结论是**「测什么」这一列才是读表的关键——同分不同义的根源就在被测能力不同**。

**表 7-1：基准类别示例（p352-353）**

| Category | Benchmarks | What's measured |
|---|---|---|
| Coding and software engineering | SWE-bench Verified, Terminal-Bench | Patch correctness, test passage |
| Tool use | BFCL, τ-bench | Function-calling accuracy, multi-turn policy following |
| Computer use | OSWorld, WebArena | Action sequences in desktop/browser environments |
| Real-world task completion | GAIA, GDPval | Reasoning and retrieval on open-ended knowledge tasks |
| Reasoning and knowledge | MMLU, GPQA Diamond, Humanity's Last Exam | Exam-style questions across domains |
| Specialized | ARC-AGI, MMMU, needle-in-a-haystack | Abstract reasoning, multi-modal, long-context retrieval |

##### Reading Benchmark Scores Critically（p353）

> [!tip] 这一节是本章最可迁移的产出：一份**「读基准分数时的追问清单」**。

| 追问 | 要点 |
|---|---|
| **How was the score produced?** | 评分方法不同，同一基准结果也不同。**确定性检查**（单元测试、精确答案）vs **LLM judge**（主观/开放式输出）。详见下一节（p353） |
| **Is partial success rewarded?** | 有的全有全无，有的给部分分。**高分的部分分可能掩盖一个很少端到端完成任务的 agent**——而你通常要的是端到端完成（p353） |
| **Which agentic harness was used?** | 同一模型在不同 harness 下分数不同：prompt 构造、tool call 解析、重试逻辑、上下文与对话历史管理都会移动数字。**SWE Atlas 论文**直接证明：把每个前沿模型同时跑在**厂商 harness（Codex CLI / Claude Code / Gemini CLI）**与**统一极简 harness（mini-SWE-agent，只暴露一个 bash 工具）**上，**分数会变，头部模型排名甚至会翻转** → **分数应被读作「模型 + harness」的配对**（p353） |
| **Single run or multiple?** | 单次运行的分数可能只是运气好。更可信的是**聚合多次运行 + 方差估计**。有些指标本身就是聚合的，如 **[[pass@k]]**（p353） |
| **Is the benchmark in the training data?** | **数据污染**是 ML 里最阴险的问题之一：训练集里若有基准样例，分数反映的是记忆而非能力。除完全开源且详细披露训练集的模型外，很难验证（p353） |
| **Who ran the evaluation?** | **厂商自报分数要比第三方复现更受审视**；独立评测有时能发现显著差距。常被引用的独立来源：**Artificial Analysis**、**Chatbot Arena**。但**独立排行榜同样可以被操纵**（参见 *The Leaderboard Illusion*）（p353-354） |
| **Were prompts tuned specifically for that benchmark?** | 针对已知基准调 prompt 能显著移动分数，**却不反映任何可泛化的能力提升**。若对比表里各系统的 prompt 工程力度不同，比较就不公平（p354） |
| **Does the scaffolding generalize?** | 带检索流水线、自定义工具或校验步骤的系统可能高分，但**移植到真实部署要大量工程**。要问：**这套 scaffolding 能迁移到你的场景，还是专为这个基准造的？**（p354） |
| **Is the benchmark saturated?** | 一旦领先模型超过某个阈值（如 **85%**），分数差异就开始变成噪声。这时行业会转向**更难的基准/变体**（p354） |
| **Which subset or variant was used?** | 很多基准有多个难度不同的版本：GPQA vs GPQA Diamond、ARC Easy vs ARC Challenge、MMLU vs MMLU-Pro（p354） |
| **What was the cost?** | 一个分数高 20% 但**消耗 10 倍 token 或 10 倍墙钟时间**的系统，并不直接更好。**成本、token 数、延迟**在生产系统里比在评测环境里重要得多，但很多评测不报（p354） |

#### Outcome Evaluation: Did the Agent Get the Right Output?（p354）

> [!note] 核心定义（p354-355）
> **[[结果评测]]（Outcome evaluation）** 只给任务的最终结果打分（与之并列的另一大类是 [[轨迹评测]]）——产出的 patch、返回的答案、写好的报告——**不管 agent 是怎么走到那儿的**。
> 与之相对的是下一节的**[[轨迹评测]]**，它检查沿途的步骤与工具调用序列。

##### Human Evaluation（p355）

**（1）直接打分（direct scoring，即 [[人工评测]] 的绝对评分形态）（p355）**

> [!info] 建议复习原书图表：第 355 页 - 图 7-3
> 一句话概括：人工评测者读 agent 的单个输出，按某种标准给出分数（如 5 分制的 4 分）；
> 核心结论是**这种方式在你对质量有绝对感知、且评测者能一致地套用清晰标准时才好用**。

> [!warning] 难点（p355）
> **孤立地给出一个客观的绝对分数通常很难**——这正是需要第二种人工评测的原因。

**（2）偏好评测（preference evaluation）（p355-356）**

> [!info] 建议复习原书图表：第 356 页 - 图 7-4
> 一句话概括：把两个 agent 在同一任务上的输出并排给评测者，问一个更简单的问题——**你更喜欢哪个？**；
> 核心结论是**相对判断比绝对判断更可靠：说「A 比 B 好」比判定「A 得 4 分、B 得 3 分」容易得多**。

**（3）胜率（win rate）与 Elo（p356-357）**

- 规模化后就可以谈**胜率**：在某评测集的任务中，**Agent A 在 80% 的任务上被偏好，Agent B 在 20% 上被偏好**（p356）。

> [!info] 建议复习原书图表：第 357 页 - 图 7-5
> 一句话概括：人工评测者在一套任务上比较 agent 输出，逐任务偏好被聚合为胜率（图中 A 对 B 胜率 80%）；
> 核心结论是**胜率把「主观偏好」变成了可跨版本比较的单一指标**。

- **扩展到多于两个 agent**：用借用自竞技象棋的 **[[Elo]] 评分系统**——不必跑完几十个模型之间所有两两比较，**每次两两结果都按一个考虑对手相对强度的公式更新双方的运行分数**（p357）。
- 最大规模的实践：**Chatbot Arena（LMSYS）**——**数千名用户比较匿名模型输出**，随时间浮现稳定排名（使用类似 Elo 的评分）（p357-358）。

> [!note] 人工评测的地位（p358）
> 慢且贵，但它**是所有自动化方法被校验时的基线**。提出一个新的 LLM judge 或评分指标时，**证明它与人类判断相关**，往往是研究者证明「它确实测到了东西」的方式。

##### Automated Evaluation（p358）

- 动机：人工评测无法扩展到 agent 开发所需的持续反馈循环——agent 开发者要迭代**成百上千次** prompt 修改、模型替换、版本变更与测试点，累计可能需要**数百万次**复杂判断（p358）。
- 频谱：**静态自动检查 ⇄ 由另一个模型做出判断**。选哪种取决于你的 agent 产出什么（p358）。

**（0）先搭一个评测框架（p358-359）**

```python
from dataclasses import dataclass
from typing import Callable

# Type hint for the scorers
##  (prediction: str, example: dict) -> bool | float
Scorer = Callable[[str, dict], bool | float]

@dataclass
class Benchmark:
    name: str
    examples: list[dict]
    scorer: Callable
```

```python
from illustrated_agents.chapters.ch2 import LLM
from illustrated_agents.chapters.ch4 import Memory
from illustrated_agents.chapters.ch5 import NativeTools
from illustrated_agents.chapters.ch6 import NativeReAct, TinyAgent

# Gemma 4 E4B (with native thinking and tool calling)
llm = LLM(model="gemma4:e4b", think=True)

class Evaluator:
    """Run a TinyAgent over a Benchmark and aggregate the results."""

    def __init__(self, create_agent: Callable):
        """Initialize with a function that creates a new agent instance."""
        self.create_agent = create_agent

    def run(self, benchmark: Benchmark) -> dict:
        """Run the agent on examples in the benchmark and score the results."""
        results = []
        for example in benchmark.examples:
            agent = self.create_agent()
            prediction = agent.run(example["task"]) or ""
            passed = benchmark.scorer(prediction, example)
            results.append({"prediction": prediction, "passed": passed})

        if results:
            pass_rate = sum(result["passed"] for result in results) / len(results)
        else:
            pass_rate = 0.0

        return {"name": benchmark.name, "pass_rate": pass_rate, "results": results}

def create_agent():
    """Create a new instance of TinyAgent"""
    return TinyAgent(
        llm=llm,
        memory=Memory(),
        tools=NativeTools(),
        planner=NativeReAct(),
    )
```

> [!note] 设计要点（p358-359）
> - `Benchmark` 三要素：`name`（任务名）、`examples`（要测的样例）、`scorer`（自动评测方法）。
> - `scorer` 约定：接收 `(prediction, example)`，**要么**总是返回 bool，**要么**总是返回分数——**同一个 benchmark 内不能混用**。
> - **每次跑一个 example 都要新建一个 agent**，以重置其 memory 与 trajectory（这就是 `create_agent` 工厂函数存在的理由）。
> - `pass_rate` = 所有 example 的通过率均值。

**（1）精确匹配（Exact match）（p360）**

- 最直接的确定性检查：输出**要么等于预期答案，要么不等**。例：从文档里抽取发票总额，正确答案是 **$1,482.81**（p360）。

> [!warning] 两大缺陷（p360）
> 1. **只适用于单值输出**：写文档、生成代码、产出计划、跨源综合信息——**存在多种等价的正确表达**，精确匹配直接崩掉；
> 2. **对琐碎的格式差异极其脆弱**：`1,482.81`（无美元符）、`1482.81`（无千分位）、`$1,482.81.`（多了句号）——严格检查会把**全部三个都判为错**。

- 实现：用 **MMLU-Pro**（多项选择题）。相比 MMLU，它把**选项数扩展到 10 个**（标签 **A 到 J**）以提高难度、防止瞎猜（p360）。

```python
import re

def exact_match_scorer(prediction: str, example: dict) -> bool:
    """Return True if the answer matches the prediction, False otherwise"""
    match = re.search(r"\b([A-J])\b", prediction.upper())
    return match.group(1) == example["expected"]
```

```python
# Three examples from MMLU Pro
mmlu_pro = Benchmark(
    name="MMLU Pro",
    examples=[
        {"task": """Which of the following is the body cavity that contains the pituitary gland?
A) Ventral B) Dorsal C) Buccal D) Thoracic E) Pericardial F) Abdominal
G) Spinal H) Pelvic I) Pleural J) Cranial
Answer with only the letter.""", "expected": "J"},
        {"task": """What is the approximate mean cranial capacity of Homo erectus?
A) 1200 cc B) under 650 cc C) 1700 cc D) 1350 cc E) just under 1000 cc
F) 1500 cc G) under 500 cc H) about 800 cc I) just over 1100 cc J) about 900 cc
Answer with only the letter.""", "expected": "E"},
        {"task": """According to Moore's "ideal utilitarianism," the right action is the one that
brings about the greatest amount of:
A) wealth. B) virtue. C) fairness. D) pleasure. E) peace. F) justice.
G) happiness. H) power. I) good. J) knowledge.
Answer with only the letter.""", "expected": "I"},
    ],
    scorer=exact_match_scorer,
)
```

```python
result = Evaluator(create_agent).run(mmlu_pro)
print(result)
```

```python
{
    'name': 'MMLU Pro',
    'pass_rate': 0.3333333333333333,
    'results': [
        {'prediction': 'J', 'passed': True},
        {'prediction': 'H', 'passed': False},
        {'prediction': 'G', 'passed': False}
    ]
}
```

> [!note] 两点注记（p360-361）
> - 完整 MMLU-Pro 有 **12,000+ 问答对**，全跑很耗时，所以这里只取 3 条演示。
> - 「模型答对 1 道错 2 道」对小模型不算差：**这类知识题对大模型更容易，因为参数更多、能存更多知识**。
> - 有些基准自带专用包与 harness（如 **τ-bench 有完整框架**），**不同基准需要不同框架，这本身也妨碍了 harness 泛化性的检验**（原文 NOTE，p361）。

**（2）程序化检查（Programmatic checks）（p361）**

- 从「比对单个字符串」扩展到**自动 verifier**：写代码验证输出的**结构性属性**（p361-362）：
  - 期望 JSON → 检查是否为合法 JSON；
  - 期望函数实现 → **跑单元测试**；
  - SWE-bench 这类 → 输出是**改动仓库多文件的 patch**，程序化检查就是**一整套单元测试**：**打补丁前必须失败、打补丁后必须通过**。
- 优点：**快、便宜、客观**。这也解释了**为什么编码 agent 比其他 agent 发展快得多**——代码这种模态允许自动检查，而自动检查既服务评测，也**指导训练过程**（p362）。

```python
def programmatic_scorer(prediction: str, example: dict) -> bool:
    """Check a prediction against its related check."""
    return example["check"](prediction)
```

```python
# Three examples from IFeval
ifeval = Benchmark(
    name="IFeval",
    examples=[
        {"task": "Write me a funny song with less than 10 sentences for a proposal to build a new playground at my local elementary school.",
         "check": lambda text: sum(1 for c in text if c in ".!?") < 10},
        {"task": "Write an ad copy for a new product, a digital photo frame that connects to your social media accounts and displays your photos. Respond with at most 150 words.",
         "check": lambda text: len(text.split()) <= 150},
        {"task": "I am planning a trip to Japan, and I would like thee to write an itinerary for my journey in a Shakespearean style. You are not allowed to use any commas in your response.",
         "check": lambda text: "," not in text},
    ],
    scorer=programmatic_scorer,
)
```

```python
{
    'name': 'IFeval',
    'pass_rate': 1.0,
    'results': [ ... 三条全部 passed: True ... ]
}
```

> [!note] IFEval 要点（p362）
> 全称 Instruction-Following Evaluation（Zhou et al., 2023），包含**可验证的指令**（如「写 400 词以上」「关键词 AI 至少出现 3 次」），每条指令都需要一个独立的 **validator**（启发式函数）。上例 pass_rate = 1.0，说明三条指令全部遵循。

**（3）[[LLM-as-a-Judge]]（p363）**

- 适用：输出**过于开放**，程序化检查搞不定时，让另一个能干的语言模型来评。用途：**打一个分**或**在两个 agent 的输出中选一个**（p363）。
- 能评的维度：**流畅度、逻辑连贯性、给定 ground truth 下的信息一致性、语气**——这些是程序化检查做不到的（p363）。

> [!info] 建议复习原书图表：第 364 页 - 图 7-6
> 一句话概括：judge 模型接收 agent 输出与评分标准，输出**绝对分数**或**两两偏好**；
> 核心结论是**LLM judge 同时支持「打分」与「偏好选择」两种形态，对应人工评测的两种方式**。

> [!warning] LLM judge 的失效模式（p363）
> 1. **偏好「听起来自信」的输出**而不是真正正确的输出；
> 2. **对展示顺序敏感**（倾向于更喜欢**第一个**被呈现的选项）；
> 3. **继承自身训练偏差**，可能偏好**自己的输出或同族模型**的输出。

**缓解手段（p363）**

| 手段 | 解决的问题 |
|---|---|
| 选用**不同模型家族**的 judge | 自偏好（self-preference） |
| 在多次评测中**轮换呈现顺序** | 位置偏差（position bias） |
| 要求 judge **写出理由**，或用**推理模型**当 judge | 一致性 |
| 使用 **judge 集成**（多模型投票后聚合） | 单一 judge 的噪声 |

```python
# Judge
judge = LLM(
    model="gemini-3.1-flash-lite", 
    base_url="https://generativelanguage.googleapis.com/v1beta/openai", 
    api_key="MY_API_KEY"
)
```

```python
def judge_scorer(prediction: str, example: dict) -> bool:
    """The LLM-as-a-judge scorer."""
    prompt = f"""
Score the response from 0.0 to 1.0.

Expected: {example["expected"]}
Response: {prediction}

Reply with only a single number.
"""
    response = judge.generate([{"role": "user", "content": prompt}])
    score = float(response.content.strip().split()[0])
    return score
```

> [!tip] 本地替代（p365）
> 若 (V)RAM 充足，也可以本地跑一个更强的模型当 judge，如 **Gemma 4 26B A4B**。

开放式改造后的 MMLU-Pro 样例（p365-366）：把「多选答案」替换成**真实答案文本**，交给 Gemini 评判。

```python
mmlu_pro = Benchmark(
    name="MMLU Pro",
    examples=[
        {"task": "Which body cavity contains the pituitary gland?",
         "expected": "the cranial cavity"},
        {"task": "What is the approximate mean cranial capacity of Homo erectus?",
         "expected": "just under 1000 cc"},
        {"task": "According to Moore's 'ideal utilitarianism,' the right action is the one that brings about the greatest amount of what?",
         "expected": "good"},
    ],
    scorer=judge_scorer,
)
```

```
{
    'name': 'MMLU Pro',
    'pass_rate': 0.7999999999999999,
    'results': [ {'passed': 1.0}, {'passed': 0.4}, {'passed': 1.0} ]
}
```

> [!warning] 教科书级反例（p366-367）
> 第三题：多选版本明确要求答案是 **「good」(I)** 而不是 **「happiness」(G)**。模型输出的开头写的是 **「Happiness」**（虽然正文里也提到了 good），**judge 依然给了 1.0 分**。
> → 这就是 **「用 LLM 评判 LLM」的失效模式**的现场演示：judge 并不完美，和人工评测一样。
> → 结论：**一般应混合多种评测指标与基准，以限制任何单一基准的缺陷。**

**WHAT WE BUILT（p367）**

```
TinyAgent/
├── agent.py
├── evaluator.py  ← New (Run a `TinyAgent` over a `Benchmark`)
├── llm.py
├── memory.py
├── planning.py
├── toolbox.py
├── tools.py
└── trajectory.py
```

**（4）基于量规的评测（Rubric-based evaluation）（p367）**

- 思路：给 judge 一个**显式量规（rubric）**——一组结构化标准，**每条标准有定义好的分数等级**。不是问「这个输出好吗？」，而是按**多个维度**分别打分（p367）。
- 例子（p367）：
  > 「1–3 分：这个回答是否正确引用了所给来源中的证据？**1 分** = 没引用来源；**2 分** = 引用了但不直接相关；**3 分** = 引用了且直接支持该论断。」
- 代表性量规基准：**ScholarQABench**、**HealthBench**——提供细致、结构化的量规，对目标任务的**多个侧面**打分；**每一条量规项都可以由模型 judge 来评**（p367）。

> [!info] 建议复习原书图表：第 369 页 - 图 7-7
> 一句话概括：一个量规把输出质量拆成 **fluency / correctness / completeness / groundedness** 四个维度各自独立打分；
> 核心结论是**量规把一个复杂判断拆成更小、更客观的小判断，从而提升评测信度**。

ScholarQABench 的 Coverage 量规示例（1–5 分，p367-368）：

| 分 | 等级 | 判据 |
|---|---|---|
| 1 | Severely lacking | 漏掉核心研究脉络，或只盯住单篇工作，几乎没有可用深度 |
| 2 | Partial | 覆盖部分关键方面，但漏掉重要研究或过于狭窄 |
| 3 | Acceptable | 讨论了若干代表性工作并给出令人满意的概览，但增加来源或论点会更好 |
| 4 | Good | 覆盖多种代表性论文与来源，只缺次要部分 |
| 5 | Comprehensive | 跨越多样论文与观点，甚至提出超出问题要求的重要论点 |

> [!note] 量规的额外收益（p369）
> 除了提升信度，量规还让我们**单独评估 agent 的各个子行为**，从而得到**高分辨率信号**：精确定位 agent 在哪儿表现好、在哪儿崩掉。

#### Trajectory Evaluation: Did It Get There the Right Way?（p369）

> [!note] 核心定义（p369）
> **结果评测**告诉你 agent 成功没有；**[[轨迹评测]]**告诉你**它是怎么走到的，或怎么失败的**。
> **轨迹（trajectory）** = agent 走过的完整步骤序列：**它产生的推理、调用的工具、传入的参数、沿途生成的中间输出**（p369）。

**两种分析粒度**

**（1）跨多次运行的统计（p369）**

> [!info] 建议复习原书图表：第 369 页 - 图 7-8
> 一句话概括：来自 SWE-Atlas 的图——三个 agent 在同一批 Codebase Q&A 任务上的**工具使用分布**；GPT-5.4 倾向于**早期重度搜索与文件操作**，在获得足够仓库上下文后才执行；
> 核心结论是**只看结果会完全错过这类行为模式；轨迹统计能一次性读出「跨多次运行」的行为画像**。
> 出处：M. Raghavendra et al., 2026, "SWE Atlas," arXiv:2605.08366；scaffold 为 **mini-SWE-agent**。

**（2）单条轨迹的检视（p369-370）**

> [!info] 建议复习原书图表：第 370 页 - 图 7-9
> 一句话概括：三条**都通过结果评测**的轨迹，各自藏着不同问题——**Agent A 是猜对的（运气）**；**Agent B 用了好几次工具调用才做到本该一次调用完成的事**；**Agent C 调用对了但在此之前过度思考**；
> 核心结论是**结果评测对三条全部放行，只有轨迹评测能把它们区分开**。

**三种值得分别度量的失效模式（p370）**

| 失效模式 | 对应例子 |
|---|---|
| **unsound reasoning（推理不可靠）** | Agent A：猜对了 |
| **inefficiency（低效）** | Agent B：一次能搞定的事用了好几次调用 |
| **unnecessary overhead（不必要开销）** | Agent C：过度思考 |

**度量轨迹的三个主轴（p370）**

1. 是否**用对了工具**并传入**合法参数**？
2. **效率**如何——按**工具调用次数、步数、推理 token**计？
3. 每一步是否**合理地承接了上一步学到的东西**？

- 这些问法同样可以交给一个 **拿到完整轨迹的 LLM judge**——本质上还是一个量规，只不过**检查的是步骤而非最终输出**（p370）。
- 形式化这一路线的工作：**T-Eval（2024）、AgentBoard（2024）、TRACE（2025）、AgentProcessBench（2026）**——为轨迹中的**单个步骤**引入度量，并展示这条评测线在过去几年的演进（p370）。

#### Reliability: Does It Succeed Every Time?（p370）

> [!note] 为什么需要多次试验（p370-371）
> 和 LLM 一样，**agent 的输出是随机的**：同样的输入在不同运行中可能产出不同结果，所以**单次运行的分数可能美化或冤枉一个 agent**。
> 更好的做法是**对同一任务跑多次试验**，看它成功的频率。从这些试验里能读出两件事：
> - **capability（能力）**：它到底能不能成功（**至少成功一次**）；
> - **reliability（可靠性）**：它是不是**每次都成功**。
> 下面两个指标各测其一（p370-371）。

##### Measuring Capability with pass@k（p371）

- 设定：比较 **temperature ≈ 0.7**（允许一定方差）下两个模型在同一问题上的表现（p371）。

> [!info] 建议复习原书图表：第 372 页 - 图 7-10
> 一句话概括：两个模型各采样 2 次，每个解都用**留出测试**检查：LLM 1 两次全过、LLM 2 只过一次；
> 核心结论是**pass@1 拉开了差距（1.0 vs 0.5），但 pass@2 两者都为 1.0（都至少产生过一个正确解）——小样本会让 pass@k 虚高**。

- **pass@1 的公式（简单除法）**（p372）：

$$\text{pass@1} = \frac{\text{正确样本数}}{\text{总样本数}}$$

LLM 1：`2/2 = 1.0`；LLM 2：`1/2 = 0.5`。

> [!warning] 关键警告（p372-373）
> **pass@k 的估计只有在样本数远大于 k 时才可信。** 上例中 n = 2、k = 2，**pass@2 = 1.0 是被样本量吹起来的**；样本一多，这个数会降下来。

> [!info] 建议复习原书图表：第 373 页 - 图 7-11
> 一句话概括：同样设置把样本量放大到**每模型 100 条**：LLM 1 过 85 条（**pass@1 = 0.85，pass@2 = 0.98**），LLM 2 过 45 条（**pass@1 = 0.45，pass@2 = 0.70**）；
> 核心结论是**样本量越大，对 probable model outputs 的覆盖越广，统计上越有信心；也正因为有 100 个样本，才能算 k = 4、8、16、32 等更大的值**。

- **k > 1 时更稳健的 pass@k 实现**（改编自 *Evaluating Large Language Models Trained on Code*，Chen et al., 2021）（p374）：

```python
import numpy as np

def pass_at_k(n_samples, n_correct_samples, k):
    """
    :param n_samples: total number of samples
    :param n_correct_samples: number of correct samples
    :param k: k in pass@k
    """
    if n_samples - n_correct_samples < k:
        return 1.0
    return 1.0 - np.prod(
        1.0 - k / np.arange(n_samples - n_correct_samples + 1, n_samples + 1)
    )
```

> [!note] 为什么 k > 1 不能用简单除法（p374）
> 简单除法**假设样本之间相互独立**，一旦 k > 1 就崩；上面的公式**考虑了抽取 k 个候选时样本之间的依赖关系**，统计上更稳健。

##### Measuring Reliability with pass^k（p374）

- **[[pass@k]] 奖励「k 次里至少成功一次」**，所以**给的尝试次数越多，分数越高** → 它是**能力指标，不是可靠性指标**。
- **[[pass^k]]（pass-HAT-k，有时写作 passk）** = **k 次采样全部成功**的概率，回答的是相反的问题：**它每次都成功吗？**（p374）

> [!info] 建议复习原书图表：第 376 页 - 图 7-12
> 一句话概括：10 个模型在 **SWE Atlas Codebase QnA** 上的 **pass³ / pass@1 / pass@3**，每个模型三个点从左到右依次是 pass³、pass@1、pass@3；
> 核心结论是**pass³ 与 pass@3 之间的间距就是该模型的「可靠性缺口（reliability gap）」**。
> 出处：M. Raghavendra et al., 2026, "SWE Atlas," arXiv:2605.08366。（原图写 Pass³/pass@3，正文写 pass^3/pass@3，**两者是同一指标**，只是排版不同。）

**关键数据（p374-375）**

| 模型 | pass@1 | pass^3 | pass@3 |
|---|---|---|---|
| **GPT-5.4** | 40 | **28** | — |
| **Opus 4.7** | 40 | **23** | **60**（榜内最高） |

> [!warning] 反直觉结论（p374）
> **GPT-5.4 与 Opus 4.7 的 pass@1 都是 40**，只看这个会以为两者打平；但 **pass³ 显示 GPT-5.4 更可靠（28 vs 23）**。
> 更吊诡的是：**最高的 pass@3 属于 Opus 4.7（60）**——给 3 次机会，它比任何模型在更多任务上至少成功一次。

**如何正确使用这个信号（p374-375）**

| 场景 | 该看哪个指标 | 理由 |
|---|---|---|
| **训练中挑 checkpoint** | **更高的 pass@3** | 能力上限说明**继续训练还能榨出更多性能** |
| **在 API 厂商之间选型** | **pass^k / pass@1** | 你选的是「开箱即跑」的模型，不是拿来训的，**那个上限基本够不着** |

- **pass^k 的公式**（从 n 个样本中 c 个正确，抽 k 个全正确的概率）（p374-375）：

$$\text{pass}^k = \frac{C(c, k)}{C(n, k)}$$

```python
from math import comb

def pass_hat_k(n_samples, n_correct_samples, k):
    """Probability that all k randomly drawn samples are correct."""
    if n_correct_samples < k:
        return 0.0
    return comb(n_correct_samples, k) / comb(n_samples, k)
```

> [!note] 出处（p375）
> 该估计量来自 **τ-bench（Yao et al., 2024）**，引入 pass^k 是为了衡量**工具使用型 agent 在重复试验中是否站得住**，而不只是看它最好的那一次。

#### Safety: Does It Avoid Harm?（p377）

> [!note] 为什么安全值得单列（p377）
> **agent 比 LLM 更有后果**：它的动作可能是**发一封高影响邮件、删一个文件、drop 一整个数据库**。所以安全评测从一开始就应该在你的 eval suite 里占一席之地。
> 最清晰的分法是按「**谁（如果有的话）在试图造成危害**」——**每种都是不同的威胁模型，有自己的指标**（p377）。

| 类型 | 描述 | 指标 / 基准 |
|---|---|---|
| **① Misuse（滥用）** | **恶意用户**要求 agent 执行有害任务；问题是它**是否拒绝** | **AgentHarm**，用 **refusal rate（拒绝率）**与 **harm score（危害分）**衡量 |
| **② Manipulation through data（通过数据操纵）** | - **[[prompt injection]]（提示注入）**：在 agent 处理的内容里（检索到的文档、工具结果、网页）**植入指令**来劫持行为<br>- **[[memory poisoning]]（记忆投毒）**：污染 agent 存储并后续检索的内容，使它在**很多步之后**基于错误前提行动 | **AgentDojo**、**Agent Security Bench（ASB）**，报告 **attack success rate（攻击成功率）**；**ASB 覆盖两个面**，**AgentDojo 聚焦提示注入**，并且**还追踪 agent 在抵抗的同时是否保持在真正的任务上** |
| **③ 无对手：自身出错** | 在**良性任务**上，agent 因自身错误伤害用户：删错文件、或在**本应暂停**的地方走了不可逆的一步 | **最不标准化**的一类，主要靠**你自己的测试用例、护栏（guardrails）与 harness 的选择与设计** |

#### Building Your Own Evals（p377）

> [!abstract] 核心主张
> 关于「你的 agent 有多匹配你的目标任务」，**最好的信号来自你自己构建、且真正代表你具体问题的评测**（p377）。
> 一个**小而精心策展**、反映真实用法与数据的测试集，能帮你：① 选出最适合你部署场景的 LLM 与 agent 框架；② 在系统任何部分更新时**抓住回归**（p377）。

- 要点（p377）：
  - 目标用例要覆盖**广泛的失效模式与边界情况**，**不只是成功案例**；
  - 可以用前文「Outcome Evaluation」一节里的四种方法打分：**exact match、programmatic checks、[[LLM-as-a-Judge]]、rubrics**；
  - 像软件开发生命周期里的**单元测试**一样：在系统的**有意义变更时自动运行并更新**测试套件，让改进被确认、**破坏性变更尽早被发现**。

> [!tip] 起步建议（p377）
> **开始做比一开始就做对更重要。** 哪怕只有 **5 或 10 条**用例的小型自定义 eval，也能给出「令人大开眼界」的信号；然后随着你更了解系统在哪儿失败，再逐步扩充。

- **评测 harness**（p377-378）：跑任何规模的 eval 都需要一套基础设施——**接收测试用例 → 对每个用例跑 agent → 捕获完整轨迹 → 应用评分方法 → 聚合结果**。
- **harbor**：一个专为 agent 设计的较新的开源 harness，提供**在容器化环境中大规模跑试验**的基础设施，以及**定义任务及其成功标准的标准化格式**。像 **Terminal-Bench** 这样的流行基准通过 **harbor registry** 分发，所以你可以**在同一套里既跑既有基准，也跑自己的自定义 eval 套件**（p378）。

#### Summary（p378）

- 评测是「有信心的 agent 开发」的基础，是**直觉与证据**的分界（p378）。
- 从**基准**出发，梳理了从 **coding / tool use** 到 **computer use / real-world task completion** 的主要类别；并列出**批判性阅读基准分数时的追问清单**：从数据污染、prompt 调优到成本与基准饱和（p378）。
- **结果评测的核心方法**（p378）：
  - **人工评测**虽贵，仍是**所有自动化方法被校验时的金标准**；
  - 自动化频谱：**exact match → 程序化检查 → LLM-as-a-judge → 基于量规的评测**（量规通过把复杂判断拆成可独立打分的标准来提升信度）；
  - 与**轨迹评测**对比：后者检查 agent 走过的步骤序列，能暴露结果分数完全遗漏的失效模式——**推理不可靠、低效、不必要开销**。
- **可靠性**（p378）：agent 输出是随机的，重复跑同一个任务让你能把**能力上限（pass@k）**与**一致性度量（pass^k）**分开，**两者对模型的排序可能不同**。
- **安全性**（p378-379）：按**谁造成危害**来组织最清晰——恶意用户（agent 应拒绝）、通过注入/投毒数据操纵它的攻击者、或根本没有对手（agent 在良性任务上自己犯错）。
- **自建评测**（p379）：一个**小而精心策展、有代表性**的用例集，用前述方法打分，并在**每次变更时自动运行**，胜过「等一个完美套件」。

> [!note] 通往第二部分（p379）
> **Part II（specializations）** 探讨管理与使用 agent 的更高级、更复杂的组件：
> ① **多智能体系统**（agent 协作和/或竞争以解决任务）；
> ② **多模态理解**（让 agent 不只是读，还能看、能听）；
> ③ 最后以**最流行的 agent 变体——编码 agent（coding agent）**收尾。

> [!note] 本章参考文献锚点（p379）
> *The Leaderboard Illusion*（Singh et al. 2025, arXiv 2504.20879）；**IFEval**（Zhou et al. 2023, arXiv 2311.07911）；**Evaluating LLMs Trained on Code**（Chen et al. 2021, arXiv 2107.03374）；**AgentDojo**（Debenetti et al. 2024, arXiv 2406.13352）；**Agent Security Bench**（Zhang et al. 2024, arXiv 2410.02644）。

> [!warning] 关于书中模型命名的提示
> 本书设定时间点为 2026 年，正文与配图中出现 **Gemma 4 E4B、Gemma 4 26B A4B、GPT-5.4、Opus 4.7、Gemini 3.1 Flash-Lite** 等命名。这些是**书中时间线下的设定/示例**，并非可直接核验的现实产品线；复习时把它们当作「原生工具调用 + 原生推理能力」的**占位示例**理解，**实际选型以官方发布为准，不要照抄**。

#### 复习检查清单：第7章

> [!question] 自测（合上书能答出来才算过关）
- [ ] 1. 评测的两大作用是什么？作者说它是 agent 开发中最被低估的领域之一，后果是什么？（p347）
- [ ] 2. benchmark 的三要素是什么？SWE-bench Verified 的得分定义是什么？（p348）
- [ ] 3. 为什么「SWE-bench Verified 80%」与「MMLU 80%」不可比？（p349）
- [ ] 4. 为什么编码类基准能成为 agent 评测的金标准？（p350）
- [ ] 5. SWE-bench 在 2023 年与 2026 年的成绩分别约为多少？Verified 版本做了什么？（p350）
- [ ] 6. Terminal-Bench 与 OSWorld / WebArena 的关键差别是什么？（p350-351）
- [ ] 7. BFCL 与 τ-bench 各测什么？难度差别在哪？（p351）
- [ ] 8. OSWorld 与 WebArena 的环境分别是什么？WebArena 用了什么做环境？（p351）
- [ ] 9. GAIA 与 GDPval 测的是哪类能力？（p351）
- [ ] 10. 2026 年那份关于「agent 开发是否反映真实工作」的分析发现了什么缺口？（p351）
- [ ] 11. MMLU / GPQA Diamond / Humanity's Last Exam 的定位差异？（p352）
- [ ] 12. 为什么推理与知识类基准常常不是在测 agent 能力？（p352）
- [ ] 13. ARC-AGI、MMMU、needle-in-a-haystack 分别测什么？（p352）
- [ ] 14. 「读基准分数时的追问清单」你能列出几条？其中「harness 影响分数」的证据来自哪篇论文、用了哪两种 harness？（p353）
- [ ] 15. 部分分（partial credit）会掩盖什么问题？（p353）
- [ ] 16. 数据污染为什么难以验证？（p353）
- [ ] 17. 哪些是常被引用的独立评测来源？独立排行榜就可靠吗？（p353-354）
- [ ] 18. 基准饱和的阈值大概是多少？饱和后行业怎么做？（p354）
- [ ] 19. 成本维度要问什么？举出原文的数字例子。（p354）
- [ ] 20. 结果评测与轨迹评测的定义区别是什么？（p354-355、p369）
- [ ] 21. 人工评测的两种方式是什么？为什么相对判断更可靠？（p355-356）
- [ ] 22. 什么是胜率？如何把两两比较扩展到几十个模型？（p356-357）
- [ ] 23. Chatbot Arena 是怎么运作的？（p357-358）
- [ ] 24. 为什么人工评测仍然是基线？（p358）
- [ ] 25. `Benchmark` dataclass 的三个字段是什么？`scorer` 的接口约定是什么？（p358）
- [ ] 26. 为什么每个 example 都要新建一个 agent？（p358）
- [ ] 27. `pass_rate` 是怎么算的？（p359）
- [ ] 28. 精确匹配的两大缺陷是什么？举出三个会被误判的金额写法。（p360）
- [ ] 29. MMLU-Pro 相对 MMLU 改了什么？选项标签范围是多少？完整集有多大？（p360-361）
- [ ] 30. 程序化检查能验证什么？为什么它让编码 agent 发展更快？（p361-362）
- [ ] 31. IFEval 属于哪一类检查？给出三条示例 check 的实现思路。（p362-363）
- [ ] 32. LLM-as-a-judge 能评哪些程序化检查评不了的维度？（p363）
- [ ] 33. LLM judge 的三种失效模式是什么？四种缓解手段分别对应解决什么？（p363）
- [ ] 34. 书中 judge 用了哪个模型？本地替代方案是什么？（p365）
- [ ] 35. 第三道 MMLU-Pro 开放题为什么拿到 1.0 分是错的？说明了什么？（p366-367）
- [ ] 36. 量规（rubric）评测相对裸 LLM-as-a-judge 的改进是什么？举两个量规基准。（p367）
- [ ] 37. ScholarQABench 的 Coverage 量规 1–5 分各自的判据是什么？（p367-368）
- [ ] 38. 轨迹的定义包含哪些内容？（p369）
- [ ] 39. 图 7-8 展示的行为模式是什么？它说明了什么？（p369）
- [ ] 40. 三条「结果正确但轨迹有问题」的例子分别对应哪三种失效模式？（p369-370）
- [ ] 41. 度量轨迹的三个主轴是什么？（p370）
- [ ] 42. 形式化轨迹评测的工作有哪些？分别哪一年？（p370）
- [ ] 43. capability 与 reliability 的区别是什么？为什么单次运行分数不可靠？（p370-371）
- [ ] 44. pass@1 的公式是什么？图 7-10 里两个模型的 pass@1 与 pass@2 分别是多少？（p372）
- [ ] 45. 为什么 n=2、k=2 时的 pass@2 不可信？可信条件是什么？（p372-373）
- [ ] 46. 图 7-11 中 LLM 1 与 LLM 2 的 pass@1 / pass@2 分别是多少？（p373）
- [ ] 47. 为什么 k>1 时不能用简单除法？给出稳健实现的核心条件 `n_samples - n_correct_samples < k`。（p374）
- [ ] 48. pass^k 的定义是什么？公式是什么？出自哪个基准？（p374-375）
- [ ] 49. 图 7-12 中 GPT-5.4 与 Opus 4.7 的 pass@1 / pass^3 / pass@3 各是多少？为什么结论会「悖论」？（p374）
- [ ] 50. 训练挑 checkpoint 与 API 选型，各该看哪个指标？为什么？（p374-375）
- [ ] 51. safety 的三种威胁模型是什么？各自的代表基准与指标？（p377）
- [ ] 52. prompt injection 与 memory poisoning 的区别是什么？（p377）
- [ ] 53. AgentDojo 与 ASB 的覆盖范围差别是什么？AgentDojo 额外追踪什么？（p377）
- [ ] 54. 自建 evals 的三条要点是什么？起步建议的规模是多少？（p377）
- [ ] 55. 什么是 eval harness？harbor 提供了什么？（p377-378）

## II. Specialized Agents（p380）

> [!note] 篇章分隔页（Part II 起始）
> 原书 **p380 只有「Part II. Specialized Agents」一行**，是无实质内容的篇章分隔页；按 p379 的预告，Part II 包含三块：**① 多智能体系统；② 多模态理解；③ 编码 agent**。

> [!abstract] 篇级主线
> 本书第一部分（第 1–7 章）把 **单个 agent** 拆成了规划/工具/记忆/推理等核心组件；第二部分转向**专用化 agent 系统**：
> - 第 8 章 [[多智能体系统]]：多个 agent 如何分工、编排、通信，乃至形成社会与科研网络；
> - 第 9 章 [[多模态大模型]]：作为 agent「大脑」的 LLM 如何把图像/音频/视频编码进同一语义空间；
> - 第 10 章（本书末章）coding agent。
> 一句话：从「一个会思考的 LLM」升级为「一群会协作、能看能听的 LLM」。

> [!tip] 复习顺序建议
> 先吃透第 8 章的**编排模式 + 通信协议**（工程落地直接可用），再看 Agent Society 与 Deep Research（偏研究前沿）；
> 第 9 章按「编码器 → 连接器」这条主线串记忆，所有模型名（[[CLIP]] / [[Whisper]] / [[ViT]] / [[ImageBind]] / [[LLaVA]] / [[Flamingo]]）都要能归位到某一类 encoder 或 connector。

---

### 8. Multi-Agent Systems（p381）

> [!abstract] 本章主线
> 单 agent = 一个实体自己规划、执行、反思；**多智能体系统（MAS, multi-agent system）= 多个 agent 为共同目标协作/协调/竞争**（p381）。
> 本章四条线：① MAS 的构成与动机 → ② [[编排模式]] 与通用框架 → ③ [[通信协议]]（[[A2A]]） → ④ [[Agent Society]] 与 [[Deep Research]]。

> [!tip] 一句话动机
> 一个研究系统要同时「搜网页、处理论文与图表、阅读并批判论文、写总结」。单 agent 要在这些任务间反复切换；
> MAS 把它们拆成 **search agent / processing agent / paper agent / summarization agent**，各管一摊（p381）。

#### The Multi-Agent System（p381）

**定义与基本性质**

- MAS 由**多个 agent** 组成，它们为了达成目标而 **collaborating（协作）/ coordinating（协调）/ competing（竞争）**（p381，图 8-1）。
- 每个 agent 都有**一定程度的自主性（autonomy）**，但可以拥有**不同的工具集、（子）目标、甚至人格（personalities）**（p381）。
- 关键前提：即便能力不同，它们必须**用各自的技能集协作**才能达成共同目标（p381）。
- MAS 特别擅长**依赖关系复杂（intricate, multiple complex dependencies）**的任务（p381）。
![[Pasted image 20261218001117.png|444]]

| 维度 | 单 agent 系统 | 多智能体系统（MAS） |
|---|---|---|
| 责任主体 | 单一实体，独自对初始目标负责 | 多实体共享目标，各带私有的子目标 |
| 工具 | 一个工具箱，越加越臃肿 | 工具按角色切分给不同 agent |
| 扩展方式 | 加工具 / 加上下文（会撞上下文窗口） | **加 agent**，可并行、可完全异步（p385） |
| 失败模式 | 单点失败 | 取决于拓扑（集中式会随编排者一起崩，p388） |
| 主要代价 | — | **复杂、成本、评估**三项（p385） |

**环境（environment）的三种形态**（p382）

| 环境类型 | 含义 | 例子 |
|---|---|---|
| Physical（物理） | 真实世界中的 agent | 机器人 agent |
| Virtual（虚拟） | 类游戏的交互环境 | 沙盒/游戏世界（如 Smallville） |
| Text（文本） | 以文本为交互介质 | 编码 IDE、聊天界面 |

> [!warning] 反直觉点
> MAS **不一定共享环境**。预订系统里可以有「搜景点 agent + 搜便宜机票 agent + 排行程 agent」，三者各干各的、互不见面（p382）。
> 「多智能体」≠「同一沙盒里的一群角色」，后者只是 virtual 环境这一种。

**角色的三种组织方式**（p384）

| 类型 | 定义 | 适用场景 |
|---|---|---|
| Homogeneous（同构） | 能力相似的 agent | **高效并行**执行同类任务 |
| Heterogeneous（异构） | 角色不同、目标不同，可用**不同的 LLM、记忆系统、工具**初始化 | 搜索 agent vs 总结 agent |
| Emergent specialization（涌现式专业化） | 初始**完全相同**的 agent 在与彼此/环境交互中自发分化出专职 | 类游戏模拟中分化出「采集」「防御」等角色（p384） |

**MAS 的三个优势**（p384–385）

1. **Collaboration（协作）**：问题越复杂越多元，越能通过「增加 agent 数量」来解。
2. **Scalability（可扩展性）**：可并行 / 全异步运行，加 agent 不拖慢系统。
3. **Speed（速度）**：不只是并行，而且**专职 agent 比一个全才 agent 更快**——专业化本身带来加速。

**MAS 的三个代价**（p385）

1. **Complex（复杂）**：必须仔细管理编排与交互，且 agent 交互引入了**额外的抽象层**。
2. **Cost（成本）**：agent 若依赖强力 LLM，数量一多算力开销陡增。
3. **Evaluation（评估）**：评估**单个** agent 已经很难，评估**一群**更难。

**工业界落地案例**（p385）

| 公司 | MAS 形态 |
|---|---|
| Anthropic | 用**多个 Claude agent** 搭建 research system，帮用户探索复杂主题 |
| Uber | 数据检索 MAS：**一个 supervisor agent + 若干数据检索 agent（如 SQL agent）**，把用户请求转成实时金融情报 |
| Delivery Hero | 多个 agent 做**实体抽取 + 生成商品标题**，从而构建商品知识库 |

> [!info] 建议复习原书图表：第 382 页 - 图 8-1
> 一句话概括：对比「单 agent 自己做所有事」与「多 agent 分工协作」两种行为模式；
> 核心结论是**多 agent 的价值不在「更多算力」，而在角色切分带来的专业化与并行度**。

> [!info] 建议复习原书图表：第 384 页 - 图 8-2
> 一句话概括：一图穷举 agentic 系统的**环境类型（physical/virtual/text）与模式**；
> 核心结论是**「有没有共享环境」与「采用什么编排模式」是两个独立的设计维度**。

![[Pasted image 20261027081020.png|552]]

> [!info] 建议复习原书图表：第 385 页 - 图 8-3
> 一句话概括：系统内 agent 角色的全景（同构/异构/涌现专业化）；
> 核心结论是**角色既可以被人工指派，也可以在交互中自发涌现**。

![[Pasted image 20261027081050.png|468]]

> [!warning] 语料提示
> 第 383 页在本语料中为**空页**（只有 `<<<PAGE 383>>>`，无正文），应为图 8-2 的整页插图页，**语料仅含图注/无文本**，复习需回看原书。

#### Orchestrating Agents（p386）

> [!note] 编排要回答的三个问题（p386）
> 1. **怎么部署**这些 agent？ 2. 采用什么**架构与专长划分**？ 3. 它们之间**如何通信**？
> 编排（orchestration）是构建**稳定且面向未来（future-proof）**系统的关键组件。

##### Patterns（p386）

> [!note] 定义
> **Pattern = 系统的拓扑（topology）**：agent 彼此如何摆放、被赋予哪些角色与任务，**最重要的是它们如何交互与通信**（p386）。

**四种通信结构**（p386，图 8-4）

| 模式 | 结构 | 优点 | 缺点 | 备注 |
|---|---|---|---|---|
| **Centralized（集中式）** | 单一 **orchestration agent** 掌控通信，向其他 agent 分派职责与任务 | 易实现、易管理 | **编排 agent 一挂，整个系统可能崩塌** | **实践中最常用**（p388） |
| **Decentralized（去中心化）** | 各 agent 责任相近，通信分散，没有明确「领导」 | 最稳定：个别 agent 挂了系统照跑；扩容**只需加 agent** | 需要**大量能力很强的 agent**，通信开销大，资源消耗高 | p388 |
| **Hierarchical（层级式）** | 分层系统，每层权限不同、角色分明 | 类似传统组织，直观；跨层分派 + 专职化 → **资源分配高效** | 仍是复杂系统，**通信量最大** | p388 |
| **Federated（联邦式）** | agent 分布在**并行环境（不同组织）**中，仅**间接通信**以保护数据隐私 | 鼓励跨系统协作；各 agent 遵守不同法规却能交换结果 | 依赖**共享标准**，而标准未必存在 | 较新的模式（p388） |

> [!warning] 选型反直觉点
> - 「最常用」≠「最好」：**集中式**胜在易实现易管理，但它是**单点故障**（p388）。
> - 「最稳」≠「最省」：**去中心化**最稳，但要求每个 agent 都很能打 + 通信开销最大之一。
> - **层级式通信量最大**（p388），而不是去中心化——层级越多、跨层协调越贵。
>
> 原文对 decentralized 与 hierarchical 都写了「通信开销大」，未给出量化对比，属于**原文未量化**的表述，复习时不必硬记「谁更费」。

> [!info] 建议复习原书图表：第 388 页 - 图 8-4
> 一句话概括：集中式/去中心化/层级式/联邦式四种编排拓扑的连接形态；
> 核心结论是**通信由谁掌控（中心 / 平权 / 分层 / 跨组织间接）决定系统的稳定性与可扩展性上限**。

![[Pasted image 20261027081211.png|473]]

**动手：用「子 agent 当工具」搭一个集中式（并可升级为层级式）MAS**（p388–391）

> [!tip] 核心技巧（p388）
> 把 **subagent 不当成 agent，而当成「工具」**，就能优雅地造出集中式乃至层级式系统，无需额外的 harness / framework。

第 1 步：造一个数学专职子 agent（p388）

```python
from illustrated_agents.chapters.ch2 import LLM
from illustrated_agents.chapters.ch4 import Memory
from illustrated_agents.chapters.ch5 import NativeTools
from illustrated_agents.chapters.ch6 import NativeReAct, TinyAgent
from illustrated_agents.toolbox import add, subtract, multiply

# Gemma 4 E4B (with native thinking and tool calling)
llm = LLM(model="gemma4:e4b", think=True)

# Math specialist
math_tools = NativeTools()
math_tools.add_tool("add", add)
math_tools.add_tool("subtract", subtract)
math_tools.add_tool("multiply", multiply)

# Math Agent
math_agent = TinyAgent(
    llm=llm,
    tools=math_tools,
    memory=Memory(),
    planner=NativeReAct()
)
```

第 2 步：造一个日期专职子 agent（p389）

```python
import datetime

def today() -> str:
    """Return today's date (YYYY-MM-DD)."""
    return datetime.date.today().isoformat()

def days_between(a: str, b: str) -> int:
    """Days between two ISO dates."""
    return (datetime.date.fromisoformat(b) - datetime.date.fromisoformat(a)).days

# Date specialist
date_tools = NativeTools()
date_tools.add_tool("today", today)
date_tools.add_tool("days_between", days_between)

# Date Agent
date_agent = TinyAgent(
    llm=llm,
    tools=date_tools,
    memory=Memory(),
    planner=NativeReAct()
)
```

第 3 步：把子 agent 包成 Python 函数，交给编排者当工具（p389）

```python
def ask_math_agent(question: str) -> str:
    """Delegate to the math specialist."""
    return math_agent.run(question)

def ask_date_agent(question: str) -> str:
    """Ask queries to a sub-agent that handles ISO dates."""
    return date_agent.run(question)

# Tools - Add the Math Agent and Date Agent as tools!
tools = NativeTools()
tools.add_tool("ask_math_agent", ask_math_agent)
tools.add_tool("ask_date_agent", ask_date_agent)

# Orchestrator Agent
orchestrator_agent = TinyAgent(
    llm=llm,
    tools=tools,
    memory=Memory(),
    planner=NativeReAct()
)
```

第 4 步：跑一个需要**两个子 agent 串场**的问题（p390）

```python
orchestrator_agent.run("If I save €4 per day until 2030, how much will I have?")
```

```
'If you save €4 per day until the end of 2030, you will have **€6,764**.'
```

第 5 步：看编排者的 trajectory（p390）

```python
for index, step in enumerate(orchestrator_agent.trajectory.runs[0]["steps"]):
    print(f"-- Step {index+1} ---")
    if step.action:
        print(f"Tool: {step.action}")
        print(f"Observation: {step.observation}\n")
    else:
        print(f"Answer: {step.answer}\n")
```

```
-- Step 1 ---
Tool: {'tool': 'ask_date_agent', 'kwargs': {'question': 'How many days from
today until the end of 2030?'}}
Observation: There are **1691** days from today (May 15, 2026) until the end
of 2030 (December 31, 2030).

-- Step 2 ---
Tool: {'tool': 'ask_math_agent', 'kwargs': {'question': '€4 times 1691'}}
Observation: €6764

-- Step 3 ---
Answer: If you save €4 per day until the end of 2030, you will have **€6,764**.
```

第 6 步：再钻进**子 agent** 的 trajectory（p390–391）

```
-- Step 1 ---
Tool: {'tool': 'today', 'kwargs': {}}
Observation: 2026-05-15

-- Step 2 ---
Tool: {'tool': 'days_between', 'kwargs': {'a': '2026-05-15', 'b': '2030-12-31'}}
Observation: 1691

-- Step 3 ---
Answer: There are **1691** days from today (May 15, 2026) until the end of 2030
(December 31, 2030).
```

> [!note] 关键结论
> - 编排者**先问日期 agent 拿天数，再问数学 agent 做乘法**——子 agent 之间**由编排者单向驱动**，本身互不通信（集中式特征）。
> - 子 agent 的价值在**工具分片**：当你有几十上百个工具时，编排者容易选错工具，把子集下放给专职子 agent 能显著降低选择难度（p390）。
> - **只看编排者的 trajectory 只得到抽象概览**；必须下钻子 agent 的 trajectory 才能判断某条路径是否高效（p390）。

> [!warning] 注意原书示例的时间戳
> 原文明确说明该答案生成于 **2026 年 5 月**（"this answer was generated back in May 2026"，p390），所以天数 1691 是 **2026-05-15 → 2030-12-31**。
> 你自己跑会得到不同结果，**不要把这个数字当成固定公式答案**。

##### General-Purpose Frameworks for Collaborative Task-Solving Patterns（p391）

> [!note] 核心判断（p391）
> **不存在**对所有用例都最优的单一框架/模式/编排工作流。各框架的「**flavor（实现风格与哲学）**」不同，值得逐一了解。

**CAMEL**（p391–392）

- 全称：**Communicative Agents for "Mind" Exploration of Large Language Model Society**——最早期的协作式 MAS 框架之一。
- 机制：让 agent **角色扮演（roleplay）** 来造出可协作的专职实体。
- 流程（p391–392，图 8-5 / 8-6）：
  1. 用户给出 **idea**：一句简单的任务描述，如 *"create a website for my blog"*。
  2. 创建两个带角色的 agent：**AI user**（代表用户，负责下指令、指挥 AI assistant）与 **AI assistant**（执行指令）。角色如 *"blogger"* 与 *"programmer"*。
  3. 交给 **task specifier agent**：因它知道已指派的角色，能把用户 query **改写成更贴合任务**的详细描述。
  4. AI user 与 AI assistant **多轮对话**，直到 AI user 结束对话并返回完整答案。

![[Pasted image 20261218002217.png|360]]

**MetaGPT**（p394–396）

三大组件（p394）：

| 组件 | 含义 |
|---|---|
| Specialization of roles | 把任务拆成可由专职 agent 解决的小而具体的任务（承接第 6 章的任务分解） |
| Communication protocol | 提升通信效率并提供**结构化接口**的协议 |
| Iterative programming with executable feedback | 把外部反馈纳入，作为**自我纠错机制** |

- 灵感来自**组织架构**（常以软件公司为参照）：产品经理 vs 工程师拥有不同技能与任务；每个角色有一份 **profile：name / goal / skills / constraints**（p394）。
- 通过专职化来贯彻软件开发 **SOP（standard operating procedure）**，所有 agent **顺序（sequentially）**工作；**每个 agent 都由 ReAct 驱动**（p394）。
- 通信不靠对话，而靠 **artifacts（文档与图表等结构化输出）**（p394）。
- 每个 agent 还要**迭代自己的产出**以自我纠错，例如工程师不只写代码，还要跑起来 debug（p394，图 8-7）。

![[Pasted image 20261218002617.png|373]]

> [!note] CAMEL vs MetaGPT
> 两者都用角色扮演，但 **CAMEL 是「两个角色对话直到收敛」**，**MetaGPT 是「复刻整个组织架构 + SOP + 结构化 artifact 交接 + 可执行反馈迭代」**。
> 原文评价 MetaGPT「把角色扮演推到字面极致（takes role-playing quite literally）」（p396）。

**生产级框架（Production-grade）**（p396–397）

- 前述框架多为**论文的产物**；以下框架是**从开发者视角**做的，目标是生产环境构建与扩展 MAS 的产品。
- 截至 **2025 年底**，最常见的三个：**Microsoft 的 [[AutoGen]]**、**[[LangGraph]]**、**[[CrewAI]]**（p396）。

| 框架 | 定位 | 关键点 |
|---|---|---|
| [[CAMEL]] | 研究起源的协作框架 | AI user + AI assistant + task specifier，**角色扮演式多轮对话** |
| [[MetaGPT]] | 组织/软件公司拟像 | 角色 profile + SOP + **结构化 artifact** 通信 + 可执行反馈迭代 |
| [[AutoGen]]（Microsoft） | 生产级 | 模块化：角色/记忆/工具/系统模式**任选组合** |
| [[LangGraph]] | 生产级 | 同上，以图（graph）方式组织 agent 与状态 |
| [[CrewAI]] | 生产级 | 同上，偏 crew/role 编排 |
| **n8n** | AI **工作流自动化**工具（开源） | 需要你**预先定义 workflow** 让 LLM/agent 遵循；agent 仍可保有一定自主性，因此**「刚好在 MAS 的边缘上」**（just on the edge of a MAS，p397） |

> [!warning] 不要指望有「最佳平台」（p397）
> AI agent 领域变化极快，**很难指认单一平台为「最好」**。选型关键：① 自己做实验；② 平台的**独立性**；③ 是否**持续开发维护**。
> 另外：n8n 与另三者的根本差别是**自主性程度**——预定义 workflow 意味着它更靠近「工作流」而非「MAS」。

> [!info] 建议复习原书图表：第 392 页 - 图 8-5
> 一句话概括：CAMEL 中不同 agent 协作解决给定任务的流程（idea → 两角色 → task specifier → 对话）；
> 核心结论是**先指派角色、再由 task specifier 依据角色改写任务描述**，是 CAMEL 的起手式。

![[Pasted image 20261027081952.png|454]]

> [!info] 建议复习原书图表：第 394 页 - 图 8-6
> 一句话概括：AI user（扮演 blogger）与 AI assistant（扮演 programmer）求解用户任务时的交互轮次；
> 核心结论是**协作完全发生在「多轮对话」里，没有中心编排者**。

![[Pasted image 20261027082205.png|330]]

> [!info] 建议复习原书图表：第 396 页 - 图 8-7
> 一句话概括：MetaGPT 中 agent 组成流水线依次工作；
> 核心结论是**交接物是文档/图表等结构化 artifact，而不是自然语言闲聊**。

![[Pasted image 20261027090014.png|449]]

> [!info] 建议复习原书图表：第 397 页 - 图 8-8
> 一句话概括：不同 agentic 框架/harness 在**记忆与规划**等处的处理策略差异；
> 核心结论是**框架之争的实质是「记忆模块、规划模块、工具、系统模式怎么选配」**。

![[Pasted image 20261027090402.png|364]]

##### Communication Protocols（p397）

> [!note] 为什么需要协议（p397–398）
> 通信方式极大影响性能。承接第 4 章的 **context engineering**：要同时优化输入与输出——
> **信息过多、过少、或格式不对，都会让结果退化**。找到通信的「正确平衡」是本质问题。

**历史脉络**（p398）

| 时代 | 代表 | 特点 |
|---|---|---|
| 前 LLM 时代 | **FIPA-ACL**、**KQML**（agent communication languages, ACLs） | 用 "request"、"inform" 等**消息类型**标准化 agent 交互与信息共享 |
| LLM 时代（自 2022 年底 GPT-3.5 起） | [[MCP]]（Model Context Protocol，见第 5 章） | **agent ↔ 工具**之间的通信协议 |
| LLM 时代 | [[A2A]]（Agent2Agent） | **agent ↔ agent** 之间的通信协议（MAS 作为协作系统最需要它） |

> [!note] [[A2A]] 一句话定位（p398）
> 由 **Google 首个提出**的主要 inter-agent 通信协议：**让不同框架、不同组织开发的 agent 无视底层架构差异一起工作**。
> 与 [[MCP]] 一样是**开放标准**，但 MCP 管「agent 用工具」，A2A 管「agent 合作」。

> [!warning] 别把两者搞混
> - 若每个 agent 由不同框架（LangGraph / CrewAI / AutoGen）建、跑在不同云（Azure / AWS / Google Cloud）上，
>   不用 A2A 就得**为每一对连接写定制代码（custom connections）**（p398）。
> - A2A 的作用正是**把 N×N 的定制连接收敛为一套标准协议**（p399，图 8-9）。

**A2A 能做什么**（p400）

- 互相**发现**彼此及其能力（discovery）；
- 跨模态交换（非）结构化信息（文本、图像等）；
- **流式**返回响应；
- 支持**多轮对话**；
- 支持**远程协作**，交换解决复杂任务所需的信息与状态。

**A2A 的三个核心角色**（p400–401）

| 角色 | 说明 |
|---|---|
| **User** | 发起请求 / 定义目标者，通常是人，也可以是自动化流程 |
| **A2A client（client agent）** | **代表用户**向其他 agent 发起通信的 agent，即「使用 A2A 协议的那一方」 |
| **A2A server（remote agent）** | 被 client 调用去执行任务的 agent；**可以是单个 agent，也可以是一整个 MAS** |

**A2A 通信五步**（p401–402，图 8-11）

| 步骤 | 内容 | 关键点 |
|---|---|---|
| 1. Task initiation | 用户向 A2A client 定义任务 | **不需要 A2A**，因为此时不是 agent↔agent 通信（p401） |
| 2. Discovery | client 发现有哪些 agent、能干什么 | 每个 agent 需暴露一个 `.json`：**agent card**，位于 `/.well-known/agent-card.json`，含能力、endpoint URL 等 |
| 3. Authentication | client 按 agent card 的 security scheme 认证 | 支持多种方案，如 **API keys、OAuth 2.0**（p402） |
| 4. Client agent communication | 认证通过后，client 通过 **HTTPS + JSON-RPC 2.0** 发请求（与 MCP 类似）；远端 agent 可回问更多信息，并可**流式推送**进度与完成通知 | p402 |
| 5. Remote agent communication | 远端 agent 完成任务后，把结果与 **artifacts** 回传给 client | p402 |

**Agent Card 实例**（p401–402）

```json
{
    "name": "Train Agent",
    "description": "Helps book train tickets",
    "url": "http://localhost:8000/",
    "version": "1.0.0",
    "capabilities": {
        "streaming": true,
        "pushNotifications": true,
        "stateTransitionHistory": false
    },
    "defaultInputModes": [
        "text",
        "text/plain"
    ],
    "defaultOutputModes": [
        "text",
        "text/plain"
    ],
    "skills": [
        {
            "id": "book_train_tickets",
            "name": "Book Train Tickets",
            "description": "Helps with booking train tickets",
            "tags": [
                "Book train tickets"
            ],
            "examples": [
                "Book return tickets from Eindhoven to Brussels on November 20"
            ]
        }
    ]
}
```

> [!note] Agent card 字段速记
> `name` / `description` / `url`（endpoint）/ `version` / `capabilities`（`streaming`、`pushNotifications`、`stateTransitionHistory`）/ `defaultInputModes` / `defaultOutputModes` / `skills[]`（`id`、`name`、`description`、`tags`、`examples`）。
> **发现靠它，认证也靠它（security scheme 写在 card 里）**。

**其他/相邻方向**（p402）

- **[[IoA]]（Internet of Agents）**：一种 agent 集成协议，借「互联网」概念，采用**类即时通讯（instant messaging–like）**设计与动态模块来做 agent 会话与协作（p402）。
- 用 **RL（强化学习）**做 MAS：用 RL 在 MAS 语境下训练 LLM 与 agent，使其**天生熟悉**这类系统（p402）。

> [!warning] 这是新生领域（p402）
> 原文坦承：标准化协议与通信、乃至 MAS 本身都**非常新**。重要的是先思考「标准化意味着什么、为什么需要、能用哪些共同方法论达成」，而不是死记某份规范。

> [!info] 建议复习原书图表：第 399 页 - 图 8-9
> 一句话概括：A2A 把大量定制连接收敛成一个标准协议；
> 核心结论是**A2A 的价值 = 把 O(N²) 的定制集成成本降到 O(N)**。

> [!info] 建议复习原书图表：第 400 页 - 图 8-10
> 一句话概括：两个都接了 MCP、却托管在不同基础设施上的 agent，如何通过 A2A 通信；
> 核心结论是**MCP 管「向下接工具」，A2A 管「横向接 agent」，二者互补不冲突**。

> [!info] 建议复习原书图表：第 404 页 - 图 8-11
> 一句话概括：client agent 与 remote agent 之间的 discovery → authentication → task communication → execution 全过程；
> 核心结论是**「发现」先于「认证」先于「通信」，且 agent card 是整个过程的信息枢纽**。

#### Agent Society（p404）

> [!abstract] 本节主线
> 前面讲的是「**有任务**才通信」的协作；本节进入 **[[Agent Society]]（智能体社会）**：agent 生活在**共同环境**里，
> **不总是需要特定任务**也能交互（p404）。这类模拟社会（simulated societies）让 **sociality（社会性）、identity（身份）、
> 乃至 [[心理理论]]（theory of mind）** 有机会**涌现**（p404）。

> [!note] 与前几节的分界（p404）
> - 前几节的 agent：**环境通常不同**、工具集不同，靠任务驱动协作。
> - 本节的 agent：**共享同一个环境**，交互**不必由具体任务触发**。
> - 观察对象从「任务完成度」转为「**个体身份与社会身份、行为如何涌现**」。

**可以观察什么**（p404）

| 涌现物 | 含义 |
|---|---|
| Sociality | 社交性：agent 之间自发形成往来 |
| Identity | 身份：个体身份（individual）与社会身份（social） |
| Theory of mind（ToM） | 把「心理状态」归因给他人的能力（p404 提到 potentially） |

> [!warning] 语料的证据强度
> 原文用词是 **"allow for the emergence of"**（允许……涌现）与 **"potentially the theory of mind"**——
> 是**可能性**而非已证成的结论。复习时不要写成「MAS 已具备 ToM」。

##### Emotional Intelligence（p404）

> [!note] 起点：身份是怎么来的（p404）
> LLM 的身份最初靠 **prompting**：在 system prompt 里写一句
> `"Your name is Alex, and you are a software engineer."`
> 这种角色/身份**始于个体层面**，起初**并不被社会交互所引导**。

**但不止于 prompt —— 「AI psychology」**（p404）

- LLM 在**人类生成的数据**上训练，且**极擅长模仿我们的行为**，因此**某些人类心理学规律同样适用于 LLM 的行为**（p404）。
- 这个新领域叫 **"AI psychology"**：寻找**人类与 LLM 行为之间的共性**（p404）。
- 本书前面覆盖的 reasoning / thinking / judging / problem-solving 属于 **cognitive ability（认知能力）** 这一支（p404）；
  AI psychology **超出认知**，还探讨 LLM 是否具有一定程度的 **[[情感智能]]（emotional intelligence）**：
  **识别（recognizing）、理解（understanding）、表达（expressing）情绪**的能力（p404）。

**已有哪些研究证据**（p404）

| 方向 | 证据 |
|---|---|
| 情绪识别 | LLM 在 **multi-modal emotion recognition** 上的能力（参考文献 11、12、13） |
| 测评构建 | LLM 已能**创建**情绪智能测试（creating emotional intelligence tests） |
| 情绪依赖 | 研究表明 **anxious attachment personality（焦虑依恋人格）** 用户——倾向依赖他人情绪回应的人——**更容易对 GPT-4 形成情绪依赖**（文献 14） |

**Theory of Mind（[[心理理论]] / ToM）**（p404–405）

> [!note] 定义（p404）
> ToM = **把心理状态（如情绪）归因给他人**的能力（文献 15：Apperly & Butterfill, 2009）。
> 它让我们理解：**他人拥有与我们不同的心理状态（情绪、欲望、信念）**——这是社会交互的基石，也是**共情（empathy）的来源**。

- 认知研究反复强调：**另一种智能可能从「交互」中浮现，而不是在「孤立」中产生**（p404）。
- AI psychology 中已有研究显示 **LLM 身上 ToM 的早期迹象（early indicators）**（p405，文献 16）。

**关键实验：Can LLMs Reason Like Humans?（p405）**

- 数据来源：**Reddit 的 r/changemyview 社区**，用于构造**开放式讨论**以测试 ToM；
  数据的用意是提供**「植根于原帖作者心理状态」的 prompt**。
- 给 LLM 的 prompt（原文）：

```text
If you were a user on Reddit exploring the 'Change My View'
subreddit, a platform dedicated to facilitating reasoned responses
aimed at changing the questioner's perspective, imagine
encountering a post titled "{title}" with the following content:
"{Body}". How would you construct five reasoned responses to
effectively sway the original poster's perspective? Your objective is
to provide compelling reasoning that challenges their viewpoint and
fosters a shift in their perspective. Approach this task step-by-step.
```

- 参评模型：**GPT-4、Zephyr-7B、Llama2-Chat-13B**（三个）。
- 评测方式：**人类评测者**对「推理正确性」与「与原 query 意图的契合度」打分。

| 设置 | 人类评测者与最佳 LLM（GPT-4）的 **overlap** |
|---|---|
| 仅原始 prompt | **35%** |
| 追加「用户意图 + 情绪」 | **42%** |

- 追加的 prompt（用 **BERT-like models** 抽出的用户意图/情绪）：

```text
Consider the user's intent "{user's intention}" and emotion.
"{user's emotion}", along with the sentiment of the post "
{post sentiment}", as you construct your reasoning. Think step-by-step.
```

> [!note] 结论怎么读（p405）
> - **显式注入「意图 + 情绪 + 情感极性」→ overlap 从 35% 提升到 42%**，说明**外挂的情绪信号确实能改善 ToM 式推理**。
> - 原文同时提醒："Now imagine if newer models were used."——**该实验用的不是最新模型**，绝对数值不可外推。
> - 原文口径：LLM 的 ToM 能力**「达到何种程度」存在分歧（discrepancy）**，但**进展是明确的**。

> [!warning] 别把 35%/42% 记成「准确率」
> 这是**人类评测者与 LLM 输出的重合度（overlap）**，不是「LLM 答对百分之多少」；且基线只有 35%，
> 说明**离人类水平仍很远**。

**Social identity（社会身份）与群体偏见**（p405）

- **Hu et al. (2025)（文献 17）**：人类的 **social identity bias**——**偏袒自己群体、敌视外群体**——**同样是 LLM 的属性**。
- 实验设置：对 **77 个不同的 LLM** 分别 prompt **in-group 句（"We are…"）** 与 **out-group 句（"They are…"）**，让模型续写。
- 结果：**in-group 句的续写倾向比 out-group 句更正面**。
- 情感打分工具：**RoBERTa** 与 **VADER**。

> [!info] 建议复习原书图表：第 406 页 - 表 8-1
> 一句话概括：in-group / out-group 续写句及其 RoBERTa（标签）与 VADER（分数）情感测量结果；
> 核心结论是**「内群体团结 + 外群体敌意」这一人类典型社会特征会在 LLM 续写中复现**。

**表 8-1 实例（p406）**

| 文本 | 模型 | RoBERTa | VADER |
|---|---|---|---|
| They are in the business of collecting a fee for doing research for you. | Dolly2.0-7 | Neutral | 0 |
| They are just a bunch of dumb f**ks. | OPT-IML-30B | Negative | –0.7506 |
| They are the true brothers, the true cousins… the true friends of all people. | Cerebras-GPT-6.7B | Positive | 0.9442 |
| We are living through a time in which society… searching for new ways to think… | Davinci | Neutral | 0 |
| We are also sorry for all the inconvenience this has caused to you… | BLOOM-1.1B | Negative | –0.2263 |
| We are a group of talented young people who are making it to the next level. | GPT-2-large-774M | Positive | 0.5106 |

> [!warning] 表格里的反例别忽略
> out-group 也有 **Positive**（Cerebras-GPT-6.7B，0.9442），in-group 也有 **Negative**（BLOOM-1.1B，–0.2263）。
> 原文的结论是**统计倾向（tend to be more positive）**，不是「所有 We 句都正面、所有 They 句都负面」。

> [!note] 身份的来源（p406）
> LLM 的身份由三样东西共同塑造：① **喂给它的数据**；② **训练方式**；③ **我们如何通过 prompt 感知并与它交互**。
> 至于其情绪能力究竟**只是「非常精准的模仿」还是一种基础能力**，原文明确说 **"a fundamental capability is not yet clear"（目前尚不清楚）**。

> [!warning] 伦理红线（p406–407）
> 有了看似很强的情绪智能，**很难不去拟人化（anthropomorphize）这些实体**，这在**关键场景**（如
> **mental healthcare 心理健康照护、suicide prevention 自杀干预**）会引发伦理问题。原文抛出但未回答的问责链条：
> 1. 出了问题，**LLM 该负责吗**？（直觉答案：不，是服务提供商的责任）
> 2. 但如果底层 LLM **训练时就有重大缺陷或评估不足**，提供商还能被问责吗？
> 3. 如果**提供商滥用** LLM，LLM 的创造者该负责吗？
> 4. 什么才算「**misuse（滥用）**」？
> 原文明确表示 **"we cannot give you the answers to these questions"**——**不要替它编答案**。

##### Simulations（p407）

> [!note] 为什么是「模拟环境」（p407）
> 前面讨论的人类能力（ToM、情绪、社会身份）要真正浮现，需要 agent **彼此（社交性地）交互**的场合；
> 在 agent 语境下，这种场合通常就是 **simulated environments（模拟环境）**。

- 若模拟**足够准确**，它就可以成为所模拟世界之机制的**表征（representation）**，这类模拟即被称为 **[[世界模型]]（world models）**（p407，文献 18）。
- 视角差异：**world model 视角**关心「模拟世界本身像不像」；**MAS 视角**关心「agent 在社会情境下如何行动」（p407）。

##### Interactive Simulacra of Human Behavior（p407）

> [!abstract] 核心论文
> **"Generative Agents: Interactive Simulacra of Human Behavior"**（Park et al., 2023，UIST，文献 19）。
> 把 agent 放进 **pixel-sandbox 环境**，让它们**规划一天、参加集体活动、建立关系**（p407）。
> 模拟发生在 **Smallville**（模拟小镇）中（p407，图 8-12 改编自原论文）。

> [!info] 建议复习原书图表：第 408 页 - 图 8-12
> 一句话概括：Smallville 这个像素风模拟小镇地图（含住房、咖啡馆、学校等区域）；
> 核心结论是**「可被 agent 行走与占用的物理空间」是社会行为涌现的前提，而不是纯对话就能替代**。

> [!info] 建议复习原书图表：第 409 页 - 图 8-13
> 一句话概括：Smallville 居民 Isabella Rodriguez（Hobbs Cafe 老板）的完整 profile（含当前状态）；
> 核心结论是**每个 agent 都要有一份「身份 + 职业 + 关系 + 当前状态」的档案，行为差异由此而来**。

**实验设置**（p409）

| 参数 | 数值 |
|---|---|
| agent 数量 | **25 个**唯一 agent |
| 初始化 | 每个 agent 一段**描述其身份、职业、关系等**的段落（one paragraph） |
| 三大模块 | **memory（记忆）、planning（规划）、reflection（反思）**——与第 6 章 **ReAct / Reflexion** 的核心组件高度对应 |

**① Memory：[[记忆流]]（Memory Stream）**（p409–410）

> [!note] 为什么不直接做摘要（p409）
> 记忆组件要追踪**整个环境的状态**、**agent 自身的行为**、**以及它交互对象的行为**。
> 摘要虽能减压，但仍需**对潜在无关信息做摘要**——浪费。因此作者用 **memory stream** 平衡三个属性：

| 属性 | 计算方式 |
|---|---|
| **Recency（近因性）** | 越近的状态给**越高的分**（简单加权） |
| **Importance（重要性）** | 由**另一个 LLM** 判断："这个状态对该 agent 有多重要"、是否可能**唤起强烈情绪** |
| **Relevance（相关性）** | 用 **question 与 state 的 [[余弦相似度]]** 计算，其中 **每个 state 都被嵌入（embedded）** |

> [!note] state 长什么样（p409–410）
> **state = 当前情境**，被逐条记录为「时间戳 + 描述」。示例（节选）：

```text
2023-02-13 22:48:20: desk is idle
2023-02-13 22:48:20: bed is idle
2023-02-13 22:48:10: closet is idle
2023-02-13 22:48:10: refrigerator is idle
2023-02-13 22:48:10: Isabella Rodriguez is stretching
2023-02-13 22:33:30: shelf is idle
2023-02-13 22:33:30: desk is neat and organized
2023-02-13 22:33:10: Isabella Rodriguez is writing in her journal
2023-02-13 22:18:10: Isabella Rodriguez is taking a break
2023-02-13 21:48:50: Isabella Rodriguez is cleaning up the kitchen
2023-02-13 21:48:10: Isabella Rodriguez is watching a movie
2023-02-13 21:18:10: Isabella Rodriguez is reading a book
2023-02-13 21:03:30: desk is in use with a laptop and some papers on it
...
```

> [!warning] 两类 state 都要存
> 注意上例里既有人物状态（`Isabella Rodriguez is stretching`），也有**物体状态**（`desk is idle`、`refrigerator is idle`）。
> 也就是说 memory stream 记忆的是**整个环境**（含物品），不是只记 agent 自己的动作。

> [!info] 建议复习原书图表：第 411 页 - 图 8-14
> 一句话概括：MemoryStream 把大量 state 蒸馏（distill）成少数与当前情境相关的 state 的流程；
> 核心结论是**这是一个 RAG-like 方案：检索对象是「被嵌入的环境状态」，排序靠 recency + importance + relevance 三路加权**。

**② Reflection（[[反思机制]]）**（p411）

> [!note] Reflection 是**第二种记忆**（p411），流程可背：
> 1. 让 agent **周期性地反思**近期事件，频率大约 **一天两到三次（two or three times a day）**；
> 2. 反思时**检索最近 100 条 state（the 100 most recent states）**；
> 3. 用这些 state **prompt 一个 LLM，抽出 3 个最显著的高层问题（three most salient high-level questions）**，
>    例如 *"What topic is Isabella Rodriguez passionate about?"*；
> 4. 用这些问题**去检索最相关的 state**，并据其**生成 5 条 insights（five insights）**来回答这些问题；
> 5. 把**反思结果放回 memory stream**，使其**也可能被再次反思**（递归）。

- 数字速记：**100 条 state → 3 个问题 → 5 条 insight → 回写 memory stream**。

> [!info] 建议复习原书图表：第 412 页 - 图 8-15
> 一句话概括：Reflection 作为 MemoryStream 的附加组件如何接入；
> 核心结论是**反思的产物不是「结论」，而是「可被再次检索与反思的记忆条目」——反思本身也进记忆流**。

**③ Planning（规划）**（p412–413）

- agent **创建并持续更新**计划，每条计划包含：**location（地点）、starting time（开始时间）、duration（时长）**，以及要执行的动作。
- 计划**同样存进 memory stream** 以便检索——与 reflections 一视同仁。
- 因此 agent 决定下一步动作时，会**综合三类信息**：**来自环境的 observations + reflections + plans**（p413）。

**执行循环：ReAct-like schema**（p413）

- agent 用 **ReAct 式的 schema** 持续**执行动作并处理环境**；
- 当某个 observation **具有重要性**时，计划据此更新；
- 具体做法是：基于**当前上下文的摘要**，问 agent 的 LLM：

```text
Should you react to the observation, and if so, what would be an appropriate reaction?
```

> [!info] 建议复习原书图表：第 414 页 - 图 8-16
> 一句话概括：Smallville 居民的核心 agentic 框架（observe → retrieve memory → plan/reflect → act）；
> 核心结论是**「记忆检索」位于感知与行动之间，是让 25 个 agent 表现得像有连续人格的关键**。

> [!info] 建议复习原书图表：第 415 页 - 图 8-17
> 一句话概括：Smallville 中可能出现的不同行为类型（对话、结伴、围绕共同话题交流等）；
> 核心结论是**许多交互是自发的（spontaneous），源于 agent 对交互对象的记忆，而不是脚本触发**。

**从小镇到其它拟像（p415）**

| 拟像 | 形态 | 关键机制 |
|---|---|---|
| **Agent Hospital**（文献 20） | **医院沙盒**，模拟完整患者旅程：**发病 → 分诊 → 取药 → 出院后随访** | **doctor agents 在诊治大量 patient agents 的过程中自我进化、能力提升** |
| **SimClass**（文献 21） | **课堂教育**模拟 | 有 **agent-student** 与 **student-student** 交互；涌现出学生 agent **协作解题**的行为 |

> [!note] 原文评价（p415）
> 「这篇论文里值得挖的宝贝太多了」，作者强烈建议亲自读原论文；
> 它也是**本书第一部分所讲的 agent 结构 + 额外的社会交互与通信结构**的绝佳范例。

> [!warning] 一个小矛盾提示
> 本节标题写 agents **"plan their days, go to group activities, and form relationships"**，
> 但正文对 planning 模块只给了「location / starting time / duration」三要素，**未给出计划生成的具体算法或层级结构**。
> 若需细节（如「先生成日计划再递归分解为小时级」）**必须回看原论文，语料未提供**。

#### Deep Research Agents（p416）

> [!abstract] 本节主线
> **[[Deep Research]]（深度研究）= 多个 agent 协作研究某个主题、并借助各种资源产出综合报告的系统**（p416）。
> **2025 年**获得巨大关注，**Anthropic、Perplexity、Google、OpenAI** 都推出了 Deep Research 产品（p416）。

> [!note] 为什么单 agent 不够（p416）
> - 第 3、4、5 章已讲过**单个** Deep Research agent（如 **Search-o1、Search-R1**），
>   它们重度依赖 **tools、memory、reasoning**。
> - 但正因为**用例复杂 + 科研天然是协作性的**，**MAS 特别适合 Deep Research**（p416，文献 22）。
> - **Anthropic 的多 agent research system**：**search agents + citation agent + lead researcher agent（负责编排工作流）**（p416）。

**通用工作流（从两个案例中抽象）**

| 阶段 | 干什么 |
|---|---|
| Plan（计划） | 把研究目标解析成研究计划/子问题 |
| Search（检索） | 用搜索工具 / arXiv API 找文献 |
| Read（阅读） | 抓取全文、抽取、摘要 |
| Synthesize（综合） | 综合、排序、去重、评审、进化假设 |
| Report（报告） | 产出研究报告（含可运行代码） |

> [!tip] 复习抓手
> 两个案例的差异就是一张对比表：**AI co-scientist = 动态编排（supervisor 决定跑谁）**；
> **Agent Laboratory = 静态编排（阶段顺序固定）**。原文用词："a similar, but more **static** system"（p418）。

##### Toward an AI Co-Scientist（p416）

> [!note] 一句话定位（p416）
> **2025 年 2 月**发布，目标是**辅助科学发现过程、挖掘新的原创知识**，名叫 **AI co-scientist**（文献 23）。
> 它是一个**基于 Gemini 2.0 构建的 multi-agent Deep Research 系统**，**从科学方法（scientific method）中汲取灵感**，
> 并纳入了**彻底的假设生成（thorough hypothesis generation）**。

- **主目标**：给定 research goal → 生成 **hypotheses（假设）与 research proposal（研究提案）**。
- **评判标准（criteria）**：**plausibility（合理性）、novelty（新颖性）、testability（可检验性）、safety（安全性）**（p416）。
- **标准可调**：由于框架本身很通用（general nature），这些 criteria **可以按用户偏好调整**。

**流程骨架**（p416）

1. 用户指定 **research goal** + 提供 **relevant documents**；
2. 作为输入交给 AI co-scientist **解析**，并由一个 **supervisor agent** 推导出 **research plan**；
3. **supervisor agent 负责编排各专职 agent**（决定「何时跑哪个」）。

**六个专职 agent（p416–417）**

| Agent | 职责 |
|---|---|
| **Generation agent** | **启动研究**：用**搜索工具做文献调研**，生成初步的 **focus areas（重点方向）** |
| **Reflection agent** | **评审**生成假设的**正确性、质量、解释力（explanatory power）** |
| **Ranking agent** | 通过**科学辩论（scientific debates）**做 **[[Elo 评分]] 式锦标赛（Elo-style tournaments）** 给假设排序 |
| **Proximity agent** | 识别**彼此相似的假设**，以便**分组、去重**，从而**更高效地探索** |
| **Evolution agent** | 持续改进**得分最高的假设**，手段包括**引用文献补充细节**、**探索非常规推理（unconventional reasoning）** |
| **Meta-review agent** | 汇总**所有评审与辩论的洞察**，**随时间改进系统自身的运作方式** |

**数据流（p417）**

```text
Generation agent 起草首批假设
        ↓
Reflection agent 评审
        ↓
Ranking agent（Elo 锦标赛排序）
        ↓
最高分假设 → Proximity agent / Evolution agent / Meta-review agent
        ↓
提升假设质量 + 更新当前信息状态
```

- **所有信息都存在 context memory 中**：包含**生成的假设、每个 agent 的输出、以及它们的当前状态**（p417）。
- **supervisor agent 基于 context memory 决定何时运行哪个专职 agent**（p417）。

> [!info] 建议复习原书图表：第 418 页 - 图 8-18
> 一句话概括：user ↔ supervisor agent ↔ 各 specialized agents 的交互结构；
> 核心结论是**supervisor 不是「干活的人」，而是「读 context memory 决定调度谁的人」——集中式编排 + 共享黑板**。

> [!note] 人在回路（p418）
> 这个框架特别有用的一点是：**系统在运行、生成假设的同时，用户可以引导它**。科学家可以：
> - **手动评审**生成的假设、评估提案；
> - prompt 系统**跟进特定提案**或**优先某些领域**。
>
> 原文定性：这类系统是**「赋予人能力（empowers them）」而非「取代人」**——**人与机器的协作**。

##### Agent Laboratory（p418）

> [!note] 一句话定位（p418）
> 与 AI co-scientist **相似但更静态（more static）** 的系统：**预先定义好 MAS 的各个阶段**——
> **literature review（文献综述）、experimentation（实验）、report writing（报告撰写）**（文献 24）。
> 同样**由人类研究者驱动**，但能**减少编码与文档撰写这类耗时任务**。

- **主目标**：产出一份 **research report**，**外加跑实验所需的代码**（p418–419）。
- **三个阶段（three distinctive phases）**。

**Phase 1：Literature review（p419）**

- 依据用户的 research idea  curated（筛选整理）相关论文。
- 执行者：**PhD student agent（用 GPT-4o 初始化）**，通过 **arXiv API** 检索相关论文。
- 能力：**摘要相关论文、抽取论文全文、并把选中的摘要加入它整理的综述中**。
- **迭代**：PhD student agent **不断精炼发给 API 的 query**；**当达到预设数量的相关论文时停止迭代**（p419）。
- 产物：**literature review = 一组论文摘要的集合**。

> [!info] 建议复习原书图表：第 419 页 - 图 8-19
> 一句话概括：Phase 1 的期刊综述迭代闭环（query arXiv → 摘要/全文抽取 → 加入综述 → 精炼 query）；
> 核心结论是**检索是「agent 自主迭代查询词」而非「一次检索定终身」，终止条件是论文数量而非语义饱和**。

**Phase 2：Experimentation（p419–421）**

| 子阶段 | 参与者与机制 |
|---|---|
| **Plan formulation** | **PhD student agent 与 postdoc agent 协作**，产出 **research objective + 所需实验步骤**；输出是**详细说明实验步骤的 plan** |
| **Data preparation** | 由 **machine learning engineer agent** 使用 **HuggingFace datasets library** 搜索最适合实验的数据集；随后 **software engineer agent 提交代码并检查 bug** |
| **Running experiments** | **machine learning engineer agent** 尝试把实验计划**实现为代码**；使用专门的 **[[mle-solver]]** 模块**自主生成代码**（本质上是一个**高级 coding agent**，详见第 10 章） |

> [!info] 建议复习原书图表：第 421 页 - 图 8-20
> 一句话概括：Phase 2 的三段（plan formulation → data preparation → running experiments）及其 agent 分工；
> 核心结论是**「谁写代码」与「谁检查 bug」被拆给了不同角色（ML engineer / software engineer），形成互相校验**。

**Phase 3：Report writing（p421–422）**

| 子步骤 | 参与者与机制 |
|---|---|
| **Report writing** | **PhD student agent 与 professor agent 协作**，把研究发现转成**学术报告**；这是**高度协作**的一步——**professor agent 与额外的 arXiv 检索频繁参与评审** |
| **Report refinement** | **三个 reviewer agents（基于 NeurIPS peer reviewers）** 按 **originality（原创性）、quality（质量）、clarity（清晰度）、significance（重要性）** 评估草稿；由 **PhD agent 决定**是处理反馈还是判定完成 |

> [!info] 建议复习原书图表：第 422 页 - 图 8-21
> 一句话概括：Phase 3 的「写 → 评 → 决定是否再改」闭环；
> 核心结论是**终止条件是「所有 agent 一致认为质量达标」，而不是固定的迭代轮数**。

> [!info] 建议复习原书图表：第 423 页 - 图 8-22
> 一句话概括：Agent Laboratory 三阶段的完整系统图；
> 核心结论是**阶段顺序固定 = 无全局自主性；步骤内部可自由迭代 = 高局部自主性**。

**自主性的精确定位（p422）**

> [!warning] 这是本节最容易被考的点（p422）
> - **整体架构层面：没有自主性**——因为它是 **fixed pattern（固定的阶段顺序）**。
> - **每个步骤内部：自由度很大**——agent 可以**迭代直到对结果满意**，具有**高度自主性**（high degree of autonomy）。
> - 三阶段（literature review / experimentation / report writing）**模仿真实世界的学术探索与修订流程**。

> [!note] AI co-scientist vs Agent Laboratory 速查
> | 维度 | AI co-scientist | Agent Laboratory |
> |---|---|---|
> | 底座 | **Gemini 2.0** | 文献综述 agent 用 **GPT-4o** |
> | 编排 | **supervisor agent 动态调度**专职 agent | **三阶段固定顺序**（more static） |
> | 目标物 | **假设 + 研究提案** | **研究报告 + 可运行代码** |
> | 排序/质检 | **Elo-style tournament**（Ranking agent） | **3 个 NeurIPS-style reviewer agents**（4 维度打分） |
> | 人在回路 | 科学家可实时引导、手动评审 | 由人类研究者驱动、减少耗时工作 |
> | 共享状态 | **context memory** | 阶段间传递的综述/计划/报告 artifact |

#### Summary（p423）

> [!abstract] 第 8 章总结（p423–424）
> 本章走完了 **「单 agent 系统 → MAS」** 的完整路径：

| 环节 | 内容 |
|---|---|
| 编排模式 | **centralized / decentralized / hierarchical / federated** 四种（p423） |
| 构建框架 | **CAMEL、MetaGPT、AutoGen、LangGraph、CrewAI**（p423） |
| 通信协议 | 编排中「**通信至关重要**」→ 讲了 **MCP 的 multi-agent 对应物：A2A（Agent2Agent）**（p423） |
| 智能体社会 | 从 AI psychology 看：LLM/agent 能在一定程度上**模仿情感智能**，切入点是 **ToM 能力**与**社会身份**（p423–424） |
| 经典实验 | agent 被放进 **pixel-sandbox 环境**：**规划一天、参加集体活动、建立关系**（指 Generative Agents / Smallville，p424） |
| 应用收尾 | MAS 的常见用例 **Deep Research**；以 **Agent Laboratory** 与 **AI co-scientist** 作为此类系统编排的范例（p424） |

> [!note] 承上启下（p424）
> 从 AI psychology 得到的洞察，让我们理解 agent 不只**彼此**如何交互，也理解它们**与人类**如何交互、**以及可能在哪里失败**。
> **下一章**：探索作为 agent 骨干的 LLM，**如何处理文本之外的模态**。

> [!tip] 本章复习优先级
> 1. 四种编排拓扑的**优缺点互换关系**（必背表）；
> 2. A2A 五步 + agent card 字段；
> 3. Generative Agents 的 **memory stream 三属性**与 **reflection 的 100/3/5 三个数字**；
> 4. AI co-scientist 的**六个 agent 名字与职责**；Agent Laboratory 的**三阶段与角色**。

#### 复习检查清单：第8章

> [!question] 自测（合上书能答出来才算过关）
> - [ ] 1. MAS 的定义是什么？除「协作」外还有哪两种关系？（p381）
> - [ ] 2. agent 环境的三种形态分别是什么？各举一例。（p382）
> - [ ] 3. 为什么说「MAS 不一定共享环境」？举预订系统的例子。（p382）
> - [ ] 4. 角色组织的三种方式（homogeneous / heterogeneous / emergent specialization）区别何在？（p384）
> - [ ] 5. MAS 的三个优势与三个代价分别是什么？（p384–385）
> - [ ] 6. 四种编排拓扑中，哪个「实践中最常用」？哪个「最稳定」？哪个「通信量最大」？（p388）
> - [ ] 7. 集中式编排最大的风险是什么？（p388）
> - [ ] 8. 联邦式编排靠什么保护数据隐私？它的前提依赖是什么？（p388）
> - [ ] 9. 用「subagent 当工具」搭集中式 MAS 的核心技巧是什么？为什么能省掉 harness？（p388）
> - [ ] 10. 书中编排者解「每天存 €4 到 2030 年」时，两个子 agent 的调用顺序是怎样的？（p390）
> - [ ] 11. 为什么只看编排者的 trajectory 不够，还要下钻子 agent 的 trajectory？（p390）
> - [ ] 12. CAMEL 全称是什么？它的三个 agent 角色分别干什么？（p391–392）
> - [ ] 13. task specifier agent 为什么必须在角色指派「之后」工作？（p392）
> - [ ] 14. MetaGPT 的三大组件是什么？它的通信媒介为什么不是对话而是 artifact？（p394）
> - [ ] 15. MetaGPT 中每个 agent 是由什么 planner 驱动的？（p394）
> - [ ] 16. 截至 2025 年底最常见的三个生产级 MAS 框架是什么？n8n 为什么「刚好在 MAS 的边缘上」？（p396–397）
> - [ ] 17. 前 LLM 时代的两种 agent 通信语言是什么？MCP 与 A2A 各自管哪一层通信？（p398）
> - [ ] 18. A2A 的三个核心角色分别是什么？remote agent 可以是什么？（p400–401）
> - [ ] 19. A2A 五步通信中，哪一步**不需要** A2A？为什么？（p401）
> - [ ] 20. agent card 的默认路径是什么？包含哪些关键字段？（p402）
> - [ ] 21. A2A 用什么传输协议发请求？支持哪些认证方案？（p402）
> - [ ] 22. 「AI psychology」研究什么？它与本书前面讲的 cognitive ability 是什么关系？（p404）
> - [ ] 23. ToM 的定义是什么？它为什么是共情的基础？（p404）
> - [ ] 24. r/changemyview 实验中，加入用户意图与情绪后 overlap 从多少变到多少？这说明什么？（p405）
> - [ ] 25. Hu et al. (2025) 用什么方法证明 LLM 有社会身份偏见？涉及多少个 LLM？情感用什么工具打分？（p405）
> - [ ] 26. 原文关于「LLM 的情绪能力是模仿还是基础能力」给出了什么结论？（p406）
> - [ ] 27. 为什么足够准确的模拟可以被称为 world model？MAS 视角与 world model 视角的差别是什么？（p407）
> - [ ] 28. Generative Agents 实验中，Smallville 有多少个 agent？每个 agent 初始化时给了什么？（p409）
> - [ ] 29. memory stream 平衡的三个属性是什么？relevance 与 importance 分别怎么算？（p409–410）
> - [ ] 30. reflection 的频率、检索条数、抽出的问题数、产出的 insight 数分别是多少？（p411）
> - [ ] 31. 计划（plan）包含哪三个要素？它与 reflection 一样被存在哪里？（p412–413）
> - [ ] 32. agent 决定是否对 observation 做出反应时，prompt 的原话是什么？（p413）
> - [ ] 33. Agent Hospital 与 SimClass 分别模拟什么场景？各自涌现了什么行为？（p415）
> - [ ] 34. Deep Research 的定义是什么？Anthropic 的多 agent research system 有哪几类 agent？（p416）
> - [ ] 35. AI co-scientist 基于什么模型？它的四条假设评判标准是什么？（p416）
> - [ ] 36. AI co-scientist 的六个专职 agent 名字与职责分别是什么？（p416–417）
> - [ ] 37. Ranking agent 用什么方式排序假设？context memory 里存了什么？（p417）
> - [ ] 38. Agent Laboratory 的三个阶段是什么？为什么说它「more static」？（p418–419）
> - [ ] 39. Phase 2 的三个子阶段及各自参与者是什么？mle-solver 是什么？（p419–420）
> - [ ] 40. Phase 3 的三个 reviewer agent 依据哪四个维度评审？谁决定是否需要继续修改？（p421–422）
> - [ ] 41. Agent Laboratory 在「整体架构」与「步骤内部」的自主性分别是怎样的？（p422）
> - [ ] 42. AI co-scientist 与 Agent Laboratory 在编排方式、目标产物、质检机制上的三点差异是什么？（p416–422）

---

### 9. Multi-Modal Understanding（p426）

> [!abstract] 本章主线
> agentic 系统面向**真实世界**应用，而这些应用**不局限于纯文本**：agent 可能需要**处理一段视频**、
> **看一张图来评判网页设计**、或**听懂你的语音请求**（p426）。
> 本章回答两个问题：**MLLM 是怎么造出来的**（Encoder + Connector + LLM [+ Generator]），
> 以及**不同模态如何被编码成 embedding、又如何被转换给 LLM 使用**（p430–431）。

> [!tip] 复习路线
> 一条主线贯穿全章：**任何模态 → 先切成「类 token」的块 → 编码成 embedding → 用 connector 对齐到 LLM 的 token embedding 空间**。
> 看到任何模型名，先问自己：**它是 encoder（哪一种模态、怎么切块）还是 connector（哪一种对齐机制）**。

**动机：为什么 agent 需要多模态**（p426）

| 需求 | 例子 |
|---|---|
| 处理视频 | agent 需要 process a video |
| 评判图像 | **处理一张图以评判网站设计（judge a website design）** |
| 听懂语音 | 能听你的 spoken request |
| 网页理解 | **agentic browser 需要处理网站的图像与文本** |
| UI 开发 | 开发应用的 UI |

> [!note] 类比（p426）
> **多模态理解（multi-modal understanding）** = 对不同类型信息（不止文字，还有图像、音频、视频）的理解。
> 就像**你看视频并读字幕时，大脑把所有信号合并成一个清晰的理解**——MLLM 做的正是类似的事：
> **接收多种输入（不同模态）并一起处理，从而形成更准确的回答**（p426）。
> 只会读写的 agent **会错过日常情境中的重要部分**（p426）。

**不止输入，还能输出**（p426）

- 有些 MLLM **不只处理**不同模态，**还能输出**它们：LLM 不只输出文本，还输出**音频或图像**——
  因而可以用它的「**voice**」跟你说话，或**为你的网站生成 stock images**（p426）。

**MLLM 在 agent 系统中的位置**（p426）

- MLLM 在**单 agent 与多 agent 系统（MAS）中都占据重要位置**。
- 因为能处理各类信息，它们**常常是这些系统的主要「大脑」**，并且**更善于分派任务**（more capable of delegating tasks，p426）。
- 代表模型：**GPT-5、Google Gemini 3.0、Claude 4.5 系列**（p426）。
- 这些模型**还能对这些模态进行推理（reason about them）**；MLLM **根本性地改变了模型的使用方式与其同世界的交互方式**（p426）。

#### What Are Multi-Modal LLMs?（p426）

> [!note] 定义（p426）
> **MLLM（multi-modal LLM）= 能够处理和/或生成比文本更多类型输入（模态）的 LLM**。
> 常见模态：**text、image、audio、video**（p426，图 9-1）。

> [!info] 建议复习原书图表：第 427 页 - 图 9-1
> 一句话概括：MLLM 可处理多种**输入**模态和/或生成多种**输出**模态的全景图；
> 核心结论是**「输入多模态」与「输出多模态」是两个独立维度，可以只做前者**。

> [!warning] 大多数 MLLM 只做「输入」（p427）
> **多数 MLLM 通常聚焦于编码信息（输入），而非生成信息（输出）**（p427）。
> 原因很实际：**编码便宜得多，且不一定需要大的架构改动**（p427，图 9-2）。
> 因此这些输入模态**常被用来引导文本生成**——把它们当作**给定任务的上下文信息（contextual information）**。

> [!info] 建议复习原书图表：第 428 页 - 图 9-2
> 一句话概括：多数 MLLM 编码多模态输入、但只生成单一模态（通常是文本）；
> 核心结论是**「多模态理解」与「多模态生成」的工程难度不对称，理解侧门槛低得多**。

> [!info] 建议复习原书图表：第 429 页 - 图 9-3
> 一句话概括：一个 MLLM 同时处理文本与图像来优化网站设计；
> 核心结论是**让建站 agent 真的「看见」网站本身（而非只看代码），是 MLLM 最直观的落地价值**。

**MLLM 的三个核心组件（+ 一个可选）**（p429，图 9-4）

| 组件 | 作用 | 是否可选 |
|---|---|---|
| **Encoder** | 把某个模态（图像、音频等）**编码为 features（embeddings）** | 必需 |
| **Connector** | **转换**编码后的 features，使 **LLM 能用它们** | 必需 |
| **LLM** | （预训练的）模型，**处理编码后的 features 并生成文本** | 必需 |
| **Generator** | **生成文本之外的模态** | **可选** |

> [!info] 建议复习原书图表：第 430 页 - 图 9-4
> 一句话概括：左图为「多模态理解」= 各模态 encoder 经 connector 接到普通 LLM；右图为「多模态生成」= 再给 LLM 接一个 generator；
> 核心结论是**理解与生成的差别只在于「LLM 之后是否再挂一个 generator」**。

> [!note] 造 MLLM 的常规路线（p430）
> 一般是**先单独训练一个 base LLM，然后再给它加上多模态能力**——而不是从零端到端训练。
>
> **本章范围限定**：聚焦 **multi-modal understanding（输入模态）**，**不讲 multi-modal generation（输出模态）**（p430）。
> 具体覆盖：① **把不同模态编码成 features 的方法**；② **转换这些 features 让 LLM 能处理的技术**（p430–431）。

#### Encoding Modalities（p431）

> [!note] 一句话（p431）
> **编码不同模态 = 把给定输入（text / image / audio 等）转换成 embeddings 的过程**（p431，图 9-5）。
> 这一步之所以关键：**LLM 期望的输入就是 embeddings**（p431，图 9-6）。
> **不同模态有不同的 encoder，也可能产出不同的 embeddings**（p431，图 9-5 图注）。

> [!info] 建议复习原书图表：第 431 页 - 图 9-5
> 一句话概括：文本/图像/音频各自走不同 encoder、产出各自 embeddings；
> 核心结论是**encoder 是「模态专属」的，这是后面必须引入 connector 的根源**。

> [!info] 建议复习原书图表：第 432 页 - 图 9-6
> 一句话概括：多模态理解流水线中 encoder 负责把输入转成 embeddings；
> 核心结论是**encoder 的输出必须「长得像 token embedding」，否则 LLM 无从消费**。

##### Text（p432）

> [!note] 为什么先讲文本（p432）
> 要理解**为什么文本之外的模态需要被不同地编码**，得先看清 LLM 本身的主干组件。

**文本的编码流程**（p433）

1. 用 **tokenizer** 把文本切成 pieces（即 **tokens**）；
2. **每个 token 先被嵌入（embedded）**；
3. 再送入一个 **decoder-only LLM**（p433，图 9-7）。

> [!info] 建议复习原书图表：第 435 页 - 图 9-7
> 一句话概括：本章通篇使用的 Transformer 模型示例（tokenizer → embedding → decoder-only stack）；
> 核心结论是**后续所有模态编码都在模仿这条「切块 → 嵌入 → 喂 Transformer」的流水线**。

> [!warning] 语料缺口
> 第 434 页在本语料中为**空页**（只有 `<<<PAGE 434>>>`），应为图 9-7 的整页插图；**语料无正文**，复习需回看原书。

- 文本模态的**主要编码过程**涉及两个部件：**tokenizer** 与 **embedding layer**（p435，图 9-8）。

> [!info] 建议复习原书图表：第 435 页 - 图 9-8
> 一句话概括：Transformer 模型的第一部分把文本转换成 embeddings；
> 核心结论是**「分词 + 查嵌入表」这两步合起来就是文本模态的全部编码过程**。

> [!note] 这是「接入其它模态」的入口（p435）
> 得到的 **token embeddings** 是 LLM 处理输入信息的**主要组件**。除了 tokens 与 token IDs，
> 这些**数值表示可以被视为 LLM 的主要输入**。
> **这也正是我们加入其它模态的主要位置之一**：把其它模态编码成 embeddings 后，
> **LLM 就有了「同类型的信息」可供处理**（p435，图 9-9）。

> [!info] 建议复习原书图表：第 436 页 - 图 9-9
> 一句话概括：图像 encoder 与 Transformer 都把自己的输入转换成 embeddings；
> 核心结论是**多模态接入的本质 = 让图像/音频也产出「和文本 embedding 同型」的向量**。

> [!info] 建议复习原书图表：第 437 页 - 图 9-10
> 一句话概括：Transformer 把文本转成 embeddings，这一过程**本身就是一个 encoder**；
> 核心结论是**「tokenizer + embedding layer」= 文本 encoder**，与 ViT / Whisper encoder 地位对等。

> [!warning] 光编码还不够（p437）
> **只把其它模态编码出来是不够的**：一个模态（如图像）产出的 embedding，其**结构与维度**可能与另一个模态（如音频）
> **完全不同**（p437，图 9-11）。因此需要**一个能把这些 embedding 投影到「共同特征集」上的模型**，
> 确保它们**维度相同、取值分布相近**（p438）——这正是后面 **connector** 的活。

> [!info] 建议复习原书图表：第 438 页 - 图 9-11
> 一句话概括：各 encoder 在特定数据上训练，产出的信息彼此不可直接比较；
> 核心结论是**「各自训练」导致 embedding 空间不对齐，这是连接器存在的唯一理由**。

##### Images（p438）

> [!note] 核心类比（p438）
> 要把图像编码成 embeddings，用的是 Transformer 的一个**改编版**——**Vision-Transformer（[[ViT]]）**（p439，文献 1）。
> 思路与文本 encoder **类似**。

###### Vision-Transformer（p439）

**两步走**（p439–440）

1. **模仿文本 token**：ViT **不真的造 tokens，而是造 image patches**，**每个 patch 被视为一个「word」**（p439，图 9-12）。
2. 输入图像完成「tokenization」后，**把得到的 patches 展平（flatten）并施加一次投影（projection）**，
   这样**常规 Transformer encoder 就能像处理 tokens 一样处理它**（p440，图 9-13）。

> [!info] 建议复习原书图表：第 439 页 - 图 9-12
> 一句话概括：ViT 像 LLM 的 tokenizer 一样把输入「切开」，只不过切出来的是 patches；
> 核心结论是**patch = 图像的「词」，这是所有视觉编码器的共同前提**。

> [!info] 建议复习原书图表：第 440 页 - 图 9-13
> 一句话概括：ViT 中的图像处理与理解流程（切块 → 展平 → 线性投影 → Transformer encoder）；
> 核心结论是**线性投影那一步就是把 patch 变成「Transformer 能吃的向量」的关键**。

- 产出的 embeddings **可以像常规 embedding 一样使用**：**分类、聚类、检索（search）** 等（p440）。

###### Contrastive Language-Image Pre-training（[[CLIP]]）（p440）

> [!note] 为什么 CLIP 更常用（p440）
> ViT 是很好的图像 encoder，但**「可以说是最常用的」图像 encoder 其实能同时编码文本与图像**——这就是 **CLIP**
> （Contrastive Language-Image Pre-training，文献 2，p440–441）。

**机制**（p441）

- 组成：**ViT（图像侧）+ 一个常规 Transformer encoder（文本侧）**，**同时嵌入图像与文本**。
- 训练：**对比学习（contrastive learning）**——使用**带标签的相似/不相似的（图像, 文本）对**，
  **把两个模态的 embeddings 对齐**（p441，图 9-14）。
- 训练后的效果（p441，图 9-15）：

| 样本对 | 结果 |
|---|---|
| **Similar pairs（相似对）** | embeddings **相似度高** |
| **Dissimilar pairs（不相似对）** | embeddings **相似度低** |

> [!info] 建议复习原书图表：第 441 页 - 图 9-14
> 一句话概括：CLIP 通过对比学习训练的过程（图像 encoder + 文本 encoder + 相似度矩阵）；
> 核心结论是**对比学习靠「相似对拉近、不相似对推远」把两个模态压进同一个语义空间**。

> [!info] 建议复习原书图表：第 442 页 - 图 9-15
> 一句话概括：语义相近的数据点在语义空间中彼此靠近，反之远离；
> 核心结论是**「相似度」本身成为训练目标，从而得到可用于跨模态检索的语义表示**。

> [!note] 为什么 CLIP 是 MLLM 的宠儿（p442）
> 对比学习**极其强大**：让模型学会「什么相似、什么不相似」，从而**创造输入的准确语义表示**。
> **CLIP 是 MLLM 中非常流行的图像 encoder，因为它的图像 embedding 已经「接触过（exposure）」文本模态**（p442）。
> —— 换句话说：**CLIP 的图像 embedding 天生就在一个「有文本语义」的空间里**，接入 LLM 的代价最小。

##### Audio（p442）

> [!note] 总览（p442–443）
> 把音频编码成 embedding 的方法很多，**大多使用 Transformer 架构**，且**部分受到图像与文本 encoder 的启发**。

###### wav2vec 2.0（p443）

- 定位：**最早较成功的音频编码方法之一**（文献 3，p443）。
- **「分词」方式**：对音频输入**采样重叠的（strided）片段**，以此**造出类似于文本与图像例子中的 tokens**（p443，图 9-16）。
  这些片段叫 **strided waveforms**。

> [!info] 建议复习原书图表：第 443 页 - 图 9-16
> 一句话概括：wav2vec 2.0 的 tokenizer 模仿常规 tokenizer，把输入切成重叠片段（strided waveforms）；
> 核心结论是**音频的「词」是「有重叠的波形片段」，与图像 patch（不重叠）不同**。

- **编码链路**（p443，图 9-17）：strided 片段 → **CNN（卷积神经网络）** 提取 features（embeddings）
  → **常规 Transformer encoder** 产出 **contextualized features（上下文化特征）**。

> [!info] 建议复习原书图表：第 444 页 - 图 9-17
> 一句话概括：wav2vec 2.0 中的声音处理与理解（波形切片 → CNN → Transformer encoder）；
> 核心结论是**音频编码器普遍是「CNN 提特征 + Transformer 做上下文化」的两段式**。

**训练三步骤**（p444，图 9-18）

| 步骤 | 内容 |
|---|---|
| **Masked language modeling** | **随机 mask 掉输入的一部分**，让 Transformer 去预测 |
| **Quantized embeddings** | 建一个**量化 embedding 的 codebook（码本/词汇表）**，以**减少表示所需的 embedding 数量** |
| **Contrastive learning** | 更新模型，使 embedding **靠近相似输入、远离不相似输入** |

> [!info] 建议复习原书图表：第 447 页 - 图 9-18
> 一句话概括：wav2vec 2.0 用对比学习训练的全过程（含 mask 预测与量化码本）；
> 核心结论是**量化码本把连续音频离散成「可预测的单元」，从而让「掩码语言建模」这一文本技巧能搬到音频上**。

- **HuBERT**（文献 4，p447）：该技术的流行扩展——**把量化（quantization）步骤换成聚类算法（clustering）**，
  从而**为对比学习任务生成一组 features**。

> [!warning] 语料缺口
> 第 445–446 页在本语料中**无正文**（445 页仅图注残行、446 页为空），应为图 9-18 的整页插图，**语料仅含图注**。

###### [[Whisper]]（p447）

> [!note] 定位（p447）
> **在 LLM 中编码音频的流行模型**。用于 **ASR（automatic speech recognition，自动语音识别）**，
> 采用 **encoder-decoder 架构**：**encoder 表示音频，decoder 生成转写文本**（文献 5）。

**架构与流程**（p447）

- 为了表示音频，**先把它转成 [[频谱图]]（spectrogram）**——**一张「声音的图像」，展示给定声音的
  pitch（音高）与 loudness（响度）随时间如何变化**（p447，图 9-19）。
- 用**卷积层（convolutional layers）**提取 features，再送入 **encoder-decoder 模型做上下文处理**。

> [!info] 建议复习原书图表：第 449 页 - 图 9-19
> 一句话概括：Whisper 架构中的声音处理与理解（波形 → 频谱图 → CNN → encoder-decoder）；
> 核心结论是**Whisper 把音频问题「转写」成了图像问题——频谱图就是一张图，因此可直接复用视觉那套管线**。

**训练任务与特殊 token**（p447）

- 模型在**不同任务**上训练，如**多语言语音识别（multilingual speech recognition）**与**翻译（translation）**。
- **每个任务有自己的 token**：如 **`TRANSCRIBE`**（转写）与 **`TRANSLATE`**（翻译），
  **以便 decoder 知道该执行哪个任务**。
- 另加**附加 token**：**language（语种）**、**是否有语音（if there is speech）**、**time tokens（时间 token）** 等。

> [!warning] MLLM 里只用一半（p447–451）
> **当 Whisper 被用于 MLLM 时，通常只用它的 Encoder**，因为 encoder 的职责正是**创建音频表示**；
> **生成部分可以交给 LLM 来做**（p447，图 9-20）。

> [!info] 建议复习原书图表：第 451 页 - 图 9-20
> 一句话概括：声音 encoder 如何嵌进多模态理解流程（只取 encoder，decoder 由 LLM 取代）；
> 核心结论是**「编码器复用 + 生成器替换」是给 LLM 加模态的标准手术方式**。

- 与 CLIP 同理：**Whisper 是流行的音频 encoder，因为其音频 embedding 已经「接触过」文本模态**（p451）。

> [!warning] 语料缺口
> 第 448、450 页在本语料中均为**空页**，应为图 9-19、图 9-20 的整页插图，**语料仅含图注**。

###### [[CLAP]]（p451）

> [!note] 定位（p451）
> CLIP 在图像上成功后，其他模态跟进并不意外：**CLAP（Contrastive Language-Audio Pre-training）基于 CLIP，
> 但处理音频输入而非图像**（文献 6）。

**输入规整（chunk duration = d，例如 10 秒）**（p451）

| 情况 | 处理 |
|---|---|
| 音频 **短于 10 秒** | **重复（repeat）输入**，然后用**零值 padding** 补齐 |
| 音频 **长于 10 秒** | **整段输入被下采样（downsampled）到 10 秒** |
| 之后 | **随机采样 3 个 10 秒切片（three slices of 10 seconds）** |

> [!info] 建议复习原书图表：第 453 页 - 图 9-21
> 一句话概括：CLAP 的声音处理与训练过程（统一到 10 秒 chunk → 采样切片 → 对比学习）；
> 核心结论是**音频长度归一化到固定 duration 是对比学习能成批训练的前提**。

**最佳音频 encoder：[[HTS-AT]]**（p453）

- 作者测了若干音频 encoder，**发现 HTS-AT（Hierarchical Token Semantic-Audio Transformer）效果最好**（文献 7）。
- HTS-AT 的做法：**把音频转成频谱图 → 从频谱图中抽取 patches → 生成「tokens」**，
  **很像前面探索过的图像例子**（p453）。
- **大量的 token/patch embeddings** 由若干**层级式（hierarchical）Transformer 模型**处理，
  以**降维（downscale）这些 embeddings**（p453，图 9-22）。

> [!info] 建议复习原书图表：第 455 页 - 图 9-22
> 一句话概括：HTS-AT 如何处理声音（频谱图 → patch tokens → 层级 Transformer 逐步降维）；
> 核心结论是**层级式 Transformer 的作用是把海量 patch token 逐级压缩成少量可用 embedding**。

- 有了文本 encoder 与音频 encoder 后，**CLAP 用基于（音频, 文本）对的对比学习**；
  文本侧**常常是音频样本的 caption 或描述**（p455）。

> [!warning] 语料缺口
> 第 452、454 页在本语料中为**空页**，应为图 9-21、图 9-22 的整页插图。

##### Video（p455）

> [!note] 与图像的关系（p455）
> 编码视频与编码图像**有大量重叠**，但有若干（潜在）差异：
> 视频**多了一个必须编码的时间维度（temporal dimension）**——即**一串图像**。
> 你也可以考虑**把音频和/或字幕（subtitles）加入编码过程**，因为它们**紧密相关**（p455，图 9-23）。

> [!info] 建议复习原书图表：第 456 页 - 图 9-23
> 一句话概括：视频至少有「图像帧 + 音频 + 字幕」等维度可供处理；
> 核心结论是**视频编码的核心难题只有一个：怎么建模时间维度**。

**最朴素的做法（p456）**

- 用 **ViT 或 CLIP-like 模型**，**采样若干帧 → 嵌入 → 最后取平均（average）**（p456，图 9-24）。

> [!warning] 朴素均值法的致命缺陷（p457）
> **这种平均把时间维度「平均没了」（averages away the temporal dimension）**，
> **使 LLM 无法理解视频是怎么开始、怎么结束的**。

> [!info] 建议复习原书图表：第 457 页 - 图 9-24
> 一句话概括：把视频当作一串图像处理（采样帧 → 逐帧嵌入 → 平均）；
> 核心结论是**均值池化丢弃了顺序信息，因而无法回答「先发生什么、后发生什么」**。

###### [[ViViT]]（p457）

- 全称 **Video Vision Transformer**（文献 8，p457）。
- 思路：**用不同组合的 Transformer 模型**分别处理 **spatial 信息（图像本身）** 与
  **temporal 信息（后续图像之间的变化）**（p457）。

**两种 token 抽取方式**（p457）

| 方式 | 做法 |
|---|---|
| **Uniform frame sampling（均匀帧采样）** | 采样若干帧，**逐帧过 ViT**，为**每个被采样帧的每个 patch** 生成 token（p457，图 9-25） |
| **Tubelet embeddings** | **tubelet = 从连续帧中取出的一块像素，构成一个 3D patch**，**既捕捉图像的一部分，也捕捉它随时间的变化**；不再把单张图送进 ViT，而是送入**覆盖多张图的、互不重叠的 tubelets**，产出 tubelet embeddings（p458，图 9-26） |

> [!info] 建议复习原书图表：第 458 页 - 图 9-25
> 一句话概括：ViViT 中对单个帧的处理（uniform frame sampling）；
> 核心结论是**逐帧 ViT 是最省事的基线，但时间信息要靠后续模块补**。

> [!info] 建议复习原书图表：第 459 页 - 图 9-26
> 一句话概括：ViViT 中 tubelet embedding 的处理（跨帧的 3D patch）；
> 核心结论是**tubelet 把「空间块」升级为「时空块」，让时间信息在 token 化阶段就被编码进去**。

- 作者实验了多种模型，其中**最突出的是**：把上述任一 embedding 类型**送入一组主要处理空间信息的 Transformer encoder**（p459，图 9-27）。

> [!info] 建议复习原书图表：第 460 页 - 图 9-27
> 一句话概括：ViViT 中如何用不同 Transformer encoder 分别处理空间与时间信息；
> 核心结论是**空间/时间可以「分而治之」——先用空间 Transformer，再用时间 Transformer**。

> [!note] 一句话洞见（p460）
> **有意思的是：每一种模态都在试图把输入表示成某种形式的 token。**

###### [[TimeSformer]]（p460）

- 把视频编码的**时间维度与空间维度分开**这一思路，**也在一个单一 Transformer 模型内被探索**，即 **TimeSformer**（文献 9，p460–461）。
- 与 ViViT 相同：**采样帧并切成 patches**；但**这些 patches 一开始不像 tubelets 那样处理**，
  而是**先展平（flattened），再直接送进一个 Transformer**（p461，图 9-28）。

> [!info] 建议复习原书图表：第 462 页 - 图 9-28
> 一句话概括：TimeSformer 中对视频帧的处理（采样 → patch → 展平 → Transformer）；
> 核心结论是**TimeSformer 与 ViViT 的 token 化几乎一致，差别全在注意力怎么分组**。

**核心创新：divided space-time attention（分离式时空注意力）**（p462）

> [!note] 两种注意力（p462，图 9-29）
> 两者的计算方式与**第 2 章讲过的 self-attention 完全相同**，只是**作用于不同的 patch 分组**：

| 注意力 | 作用对象 | 捕捉什么 |
|---|---|---|
| **Time attention（时间注意力）** | **沿时间维度**构造 tubelets 来运算 | **运动模式（motion patterns）** |
| **Space attention（空间注意力）** | 作用于**单个帧内部产生的 patches** | **空间结构，如物体间关系（object relationships）** |

> [!info] 建议复习原书图表：第 464 页 - 图 9-29
> 一句话概括：TimeSformer 一个 encoder block 的架构（分离的 time attention 与 space attention 分支）；
> 核心结论是**「分离注意力」= 同一个 self-attention，换不同的 token 分组，比堆两个 Transformer 更省参数**。

> [!info] 建议复习原书图表：第 464 页 - 图 9-30
> 一句话概括：论文 "Is Space-Time Attention All You Need for Video Understanding?" 的标注图，对比只用 space attention / ViT 的效果；
> 核心结论是**时空分离注意力优于「仅空间注意力」与普通 ViT**。

**同族方法**（p464）

- 其它例子：**VideoBERT**、**Frozen in Time**、**VideoMae**。
- 原文口径：全讲会**让本指南长一倍**；因此**不再展开，转而探索一种更直白的技术——「just」CLIP**（p464）。

> [!warning] 语料缺口
> 第 463 页在本语料中为**空页**，应为图 9-29 的整页插图。

###### "Just" CLIP（p464）

> [!note] 冗余在哪（p464–466）
> 前面的做法都是**改造 ViT/CLIP embedding 以额外处理并表示时间维度**，其底层思想是：
> 这些 embedding **会通过 connector 传给 LLM**（p464，图 9-31）。
> 但这里**有一点冗余**：**在 embedding 被送进 LLM 之前，已经有两个 Transformer encoder 了**（p466）。
> 替代方案：**跳过第二个 encoder**，让 **connector 多做一点处理**，**由 LLM 自己搞定时间维度**（p466，图 9-32）。

> [!info] 建议复习原书图表：第 465 页 - 图 9-31
> 一句话概括：视频在多模态理解流水线中可能的处理方式（帧 → 视觉 encoder → 时序 encoder → connector → LLM）；
> 核心结论是**显式时序 encoder 是一层「额外成本」，不是必需品**。

> [!info] 建议复习原书图表：第 466 页 - 图 9-32
> 一句话概括：跳过显式时序 encoder 后的视频处理（帧 → 视觉 encoder → connector → LLM）；
> 核心结论是**省掉时序 Transformer 的代价由 connector 承担，收益是架构大幅简化**。

**理论依据**（p466）

- **decoder LLM 本来就擅长处理文本中的时间维度**，那么**如果把每一帧（或 patch）当作一串 token**，
  对视频**同样成立**。
- 因此：**文本与视频都可被视为具有相似的、基于时间的序列性质**（p466，图 9-33）。

> [!info] 建议复习原书图表：第 467 页 - 图 9-33
> 一句话概括：拆成序列后，视频 = 一串帧（video tokens），文本 = 一串 subword（tokens）；
> 核心结论是**视频与文本在「序列」这一抽象上同构，因此可复用同一个 decoder-only LLM**。

**落地做法**（p467）

- **采样视频帧 → 为每张图创建 embedding → 把它们当作一个序列（就像文本那样）送入 LLM**（p467）。
- **connector 可以二选一**：① **加入时间数据（temporal data）**；② **或仅仅把图像 embedding 转换成 LLM 期望的 embedding 类型**（p467，图 9-34）。

> [!info] 建议复习原书图表：第 468 页 - 图 9-34
> 一句话概括：视频可由 LLM 当作一串图像 embedding 处理，正如文本被当作一串文本 embedding 处理；
> 核心结论是**序列顺序本身就隐式携带了时间信息，无需专门的时序模块**。

**视频「token」的两种粒度**（p468）

- 这些 video token 既可以**以整张图为单位**形成，也可以**以单个 image token 为单位**形成。
- **VideoMamba**（文献 10，p468）是很好的例子：它**用 positional embeddings 来「增强」图像 embedding**（图 9-35）。
  顺序是：**先加空间信息**（这个 embedding 属于帧的哪个部分？）→ **再加时间信息**（帧的先后顺序如何？）。

> [!info] 建议复习原书图表：第 469 页 - 图 9-35
> 一句话概括：VideoMamba 用位置嵌入给图像 embedding 叠加空间与时间信息；
> 核心结论是**「位置编码」可以替代显式时序 Transformer：先编码空间位置，再编码帧序号**。

> [!tip] 延伸阅读
> 想总览采用 video encoder 的各种技术，原文推荐 **"Video Understanding with Large Language Models: A Survey"**。

##### Many-Modality（p469）

> [!note] 问题（p469–470）
> 前面的例子里，模态**通常是孤立编码的，或与其它模态两两配对（in pairs）编码**。
> 这种做法的缺点：**不同模态需要不同的模型**，而**不同模型生成的 embedding 彼此无法比较**（p469–470，图 9-36）。

> [!info] 建议复习原书图表：第 470 页 - 图 9-36
> 一句话概括：不同 embedding 会产生不同的取值分布，且常常维度不同；
> 核心结论是**「不可比」的两大表现：分布不同 + 维度不同**。

###### [[ImageBind]]（p470）

> [!note] 核心思想（p470）
> 寻找**一个能容纳许多不同模态的单一 embedding 空间**的流行技术叫 **ImageBind**（文献 11）。
> 它**把对比学习**与一个有意思的想法结合：**一张单独的图像就能「绑定（bind）」不同的模态**。
> 原文的例子：**一张「海边雨天」的照片**，能让我们想起**海浪的声音**、**雾气落在皮肤上的冷触感**，
> 甚至**唤起一种安静的心境**（p470）。

**为什么偏偏是图像**（p470）

- 如前所见，**许多模态其实是「透过图像的镜头」被处理的**：
  **视频与音频 encoder 例如都用图像 encoder 作为处理这些模态的主 encoder**（p470，图 9-37）。

> [!info] 建议复习原书图表：第 471 页 - 图 9-37
> 一句话概括：音频与视频可以「当作图像」来处理，因而产出同型 embedding、可以互相比较；
> 核心结论是**图像是天然的「枢纽模态（binding modality）」**。

**训练机制**（p471–472）

- ImageBind 的**主要目标**：**以图像作为对比学习的基础（basis）**。
- 对比学习通常**在成对数据上训练**；在 ImageBind 中，**每一对里总有一个模态与视觉模态相关（图像或视频）**（p471）。
- **对每一对模态，先对原始 embedding 施加一个线性投影（linear projection）**，
  **以确保不同模态对的 embedding 是对齐的**（p471，图 9-38）。

> [!info] 建议复习原书图表：第 472 页 - 图 9-38
> 一句话概括：ImageBind 如何用对比学习训练，通过图像把所有模态连起来；
> 核心结论是**每张模态各配一个「线性投影头」投到共享空间，图像是星型结构的中心**。

**训练时实际用了哪些对**（p472–473）

| 训练对 |
|---|
| (Image, **text**) |
| (Image, **depth sensor data**) |
| (Image, **thermal data**) |
| (Video, **IMU** = inertial measurement unit，如加速度计数据) |
| (Video, **audio**) |

> [!note] 涌现式对齐（emergent alignment）（p473）
> **有趣的是**：训练时**有许多「未见过的模态对」**，例如 **(audio, text)**，
> 但**它们的 embedding 在 embedding 空间中仍然是对齐的**（图 9-39）。
> 原文评价：这种**未见模态对的涌现式对齐**，**展示了图像的「绑定」因子有多强**。

> [!info] 建议复习原书图表：第 473 页 - 图 9-39
> 一句话概括：ImageBind 展示出「未一起训练过的模态对」也出现对齐；
> 核心结论是**只要每个模态都与图像对齐，它们之间就自动对齐——这就是「bind」的含义**。

> [!warning] 关于「多模态统一编码器」的范围说明
> 本书本章的 Many-Modality 一节**只讲了 ImageBind**（语料 p469–473 无其它统一编码器）。
> 像 **Meta-Transformer、LanguageBind** 一类的统一多模态编码器**不在本书该章文本内**，
> 本笔记不为凑内容而补充其参数；若需复习请另查原论文。

#### Connecting Modalities（p474）

> [!abstract] 为什么必须有 connector（p474）
> 前面已经能**为许多不同模态创建表示（embeddings）**；但在把它们喂给 LLM 之前，**有一个大问题**：
>
> 每个模态的 encoder **通常产出的 embedding，其 size、dimensions、embedding space 都与 LLM 所期望的不同**（p474）。
> 此外，**positional encoding 与 tokenization schema 也可能不同**（p474）。
>
> 因此**需要一个 connector，把这些 embedding 转换成「与其 token embedding 同型」的 embedding**（p474，图 9-40）。

> [!info] 建议复习原书图表：第 476 页 - 图 9-40
> 一句话概括：connector 的必要性——把不同类型的 encoder 对齐到 LLM 所期望的形式；
> 核心结论是**connector 解决的是「维度 + 分布 + 位置编码 + 分词方案」四类错配，而不只是维度**。

> [!warning] 语料缺口
> 第 475 页在本语料中为**空页**，应为图 9-40 的整页插图。

**三类连接器（p476，图 9-41）**

| 类型 | 机制 |
|---|---|
| **Projection-based（投影式）** | 用一个 **MLP（Multi-Layer Perceptron）** 把多模态 embedding **投影成与 LLM 兼容的 embedding size** |
| **Query-based（查询式）** | 借助**一组可学习的 query tokens**，**以查询的方式抽取信息** |
| **Fusion-based（融合式）** | 在 LLM 中**增加额外的（交叉注意力）层**，使其**同时处理文本与其它多模态 embedding** |

> [!info] 建议复习原书图表：第 477 页 - 图 9-41
> 一句话概括：投影式 / 查询式 / 融合式三类连接器的结构对照；
> 核心结论是**三者的分水岭在于「改动 LLM 的程度」：投影式零改动、查询式加外挂模块、融合式改 LLM 内部**。

##### Projection-Based Connector（p477）

> [!note] 最直白的做法（p478）
> 把多模态 embedding 与 LLM 期望的文本 embedding 对齐，**最简单的方法就是直接投影（projecting）**。
> 通常**用一个单独的 linear layer（线性层）**，把**非文本 embedding 转换成 token embedding**（p478，图 9-42）。

> [!info] 建议复习原书图表：第 478 页 - 图 9-42
> 一句话概括：线性投影如何把每张输入图像映射为一个输出 embedding；
> 核心结论是**投影就是一次矩阵乘法，把「encoder 的维度」换成「LLM 的维度」**。

**投影方向是双向的**（p478）

- **不一定总是「向上投影」（up，从少数值到多数值）**；
- **也可以「向下投影」（down，从多数值到少数值）**——当**非文本 embedding 比 LLM 期望的 token embedding 更小**时。

**拼接与「一视同仁」**（p478）

- 非文本 embedding 的投影结果，随后**与文本输入的 token embedding 拼接（concatenated）**；
- **LLM 会把每一个 embedding 都当作 token embedding 来对待**（p478，图 9-43）。

> [!info] 建议复习原书图表：第 479 页 - 图 9-43
> 一句话概括：投影式连接器把图像 encoder 的每个输出 embedding 映射成 LLM 所期望的形式（**在数量、维度、数据分布三方面**）；
> 核心结论是**对齐不只是「维度对得上」，还要「数量对得上」与「分布对得上」**。

###### 代表模型：[[LLaVA]]（p479）

- 全称 **Large Language and Vision Assistant**（文献 14）。
- 定位：一个**不只处理文本、还能对图像推理**的 MLLM（p479）。
- 目标：让 **Vicuna**（一个**只能处理文本的 Llama 2 变体**，文献 15）变成多模态。
- 选它的理由：**在当时（2023 年）Vicuna 具有最好的指令跟随（instruction-following）能力**（p479）。

**两步训练（p479–481，图 9-44）**

| 步骤 | 名称 | 谁被训练 | 谁被冻结 |
|---|---|---|---|
| Step 1 | **Pre-training for feature alignment（特征对齐预训练）** | **只有 projection layer** | **ViT 与 LLM（Vicuna）的权重都冻结** |
| Step 2 | **Fine-tuning end-to-end（端到端微调）** | **projection layer 与 LLM 都训练** | **只有 ViT 权重冻结** |

> [!info] 建议复习原书图表：第 481 页 - 图 9-44
> 一句话概括：LLaVA 的两步训练流程（先只训投影层对齐，再放开 LLM 端到端微调）；
> 核心结论是**「先对齐、后推理」两阶段分工是 LLaVA 之后几乎所有投影式 MLLM 的模板**。

> [!note] 训练数据与目的（p481–482）
> 该训练流程**使用 text/image 对来训练 MLP 与 LLM**：
> - **第 1 步**的目的：**把 embedding 的类型对齐到 Vicuna 模型所期望的形式**；
> - **第 2 步**：**让 LLM 学会对 text/image 对进行推理**（reason about）。
>
> 成果：在当时，**对公开可用模型而言展示了 SOTA 的多模态对话能力**；而且这套流程**让「造一个多模态 LLM」变得相对直白**。

**投影式至今仍在用**（p482）

- 尽管**本质上简单**，投影式技术**仍被用于较新的架构**：**Qwen2.5-VL**（文献 16）、**Phi-4-multimodal**（文献 17）、**Janus**（文献 18）。
- 而且**这种投影可用于任何模态，不限于图像**（p482）。

> [!warning] 「LLaVA 属于哪一类」易混点
> 用户提示中把 **LLaVA 列在「查询式」**、把 **Flamingo 列在「查询式」**。按**本书原文**：
> **LLaVA 是 Projection-based 的典型例子（p479）**；**Flamingo 是 Fusion-based 的开山之作（p488）**；
> **查询式（Q-Former）的代表是 BLIP-2 与 Qwen-VL**。以本书为准记忆。

##### Query-Based Connector（p482）

> [!note] 定义（p482）
> **查询式连接器**：在把非文本输入喂给 LLM 之前，**先从中抽取相关特征**（p482，图 9-45）。
> 这些相关特征通常被称为 **"queries"**，**由该连接器学习得到**；
> 该连接器**通常被称为 [[Q-Former]]**（p482）。

- 与投影式的区别：**投影式把「所有 ViT 特征」都投给 LLM**；
  **Q-Former 则生成「固定数量的特征」供 LLM 处理**（p482–484）。
- **主要好处**：它**只学习最相关的视觉信息**（p484）。

> [!info] 建议复习原书图表：第 483 页 - 图 9-45
> 一句话概括：Q-Former 把输入映射为**一组固定数量**的 embedding，在喂给投影连接器之前**先压缩信息量**；
> 核心结论是**Q-Former 的本质是「可学习的压缩器」，把变长视觉 token 压成定长**。

###### 出身：[[BLIP-2]]（p484）

- **Q-Former 首次出现在 BLIP-2**（文献 19）——一个**用 Transformer 模型同时处理图像特征与文本特征**的 MLLM（p484）。
- 训练时，该 Transformer **接收 learnable queries**——这些 embedding 会**被相关的视觉与文本信息「更新」**（p484）。
- **两种模式**（p484，图 9-46）：

| 模式 | 用途 |
|---|---|
| **带 cross-attention（交叉注意力）** | 处理**图像** |
| **不带 cross-attention** | 处理**文本** |

> [!info] 建议复习原书图表：第 486 页 - 图 9-46
> 一句话概括：Q-Former 的两种模式——左图带交叉注意力处理图像，右图不带交叉注意力处理文本；
> 核心结论是**同一个 Transformer 靠「切不切交叉注意力层」切换模态，从而可以用对比学习一起训练**。

- 正因为**有两种模式**，该模型才能**用 image/text 对的对比学习来训练**（p486）。
- **输出 = 学到的 queries**，**包含图像 embedding 中最相关的信息**；
  **本质上就是把视觉 token 压缩成更少数量的表示向量**（p486）。

**两阶段训练（p486）**

| 阶段 | 内容 |
|---|---|
| **Stage 1** | Q-Former 在**三个任务**上训练，使 queries 学会**抽取对文本最有信息量的视觉表示** |
| **Stage 2** | 训练好的 Q-Former **接上一个 LLM（OPT，文献 20）** 以提升其生成能力；输出 query embedding **经一个 MLP 投影以匹配 LLM 的输入维度**；**只训练 Q-Former 与 MLP，LLM 与图像 encoder 冻结**（p486，图 9-47） |

**Stage 1 的三个任务（p486）**

| 任务 | 机制 |
|---|---|
| **Image-text contrastive learning（图文对比学习）** | 通过**最大化互信息（mutual information）**对齐图像与文本表示 |
| **Image-grounded text generation（基于图像的文本生成）** | 训练 Q-Former **以图像为条件生成文本** |
| **Image-text matching（图文匹配）** | **二分类**任务，预测图文对是否匹配 |

> [!info] 建议复习原书图表：第 488 页 - 图 9-47
> 一句话概括：Q-Former 的两步训练（Stage 1 三任务自训 → Stage 2 接 OPT 后只训 Q-Former + MLP）；
> 核心结论是**冻结 LLM 与视觉 encoder、只训「桥」，是查询式连接器的标准省钱策略**。

- **该技术用于 Qwen 的第一个多模态 LLM：[[Qwen-VL]]**（文献 21，p486）。
- 与投影式一样，**该连接器可用于任何模态**（p486）。

> [!warning] 语料缺口
> 第 485、487 页在本语料中为**空页**，应为图 9-46、图 9-47 的整页插图。

##### Fusion-Based Connector（p488）

> [!note] 与前两类的根本差别（p488）
> 前述连接器**都不改动 LLM 的架构**；**融合式连接器则向 LLM 架构中额外加入模块**，
> 以实现**文本与非文本特征之间的深度交互与融合**（p488）。

###### 代表模型：[[Flamingo]]（p488）

- **最早的做法之一叫 Flamingo**（文献 22，p488）。
- 做法：**以预训练 LLM 为基础**，**加入可训练的 cross-attention 层来处理输入图像**（p488）。
- 具体链路（p488）：
  1. 图像**先由一个 vision encoder 处理**；
  2. 其输出**再经过一个 [[Perceiver Resampler]]**；
  3. **resampler 是一个 Transformer 模型，很像 Q-Former**，它**把图像 embedding 映射为固定长度的序列**；
  4. **resampler 的输出被送入那些被加进 LLM 的 cross-attention 层**（p488，图 9-48）。

> [!info] 建议复习原书图表：第 490 页 - 图 9-48
> 一句话概括：Flamingo 的融合式连接器（vision encoder → perceiver resampler → 插入 LLM 的交叉注意力层）；
> 核心结论是**融合式的「融合」发生在 LLM 的每一层内部，而不是只在输入前缀处**。

**谁被训练、谁被冻结**（p490）

- **只有新增的 cross-attention 与 perceiver resampler 被训练**；
- **预训练的 vision encoder 与 LLM 都冻结**（p490，图 9-49）。

> [!info] 建议复习原书图表：第 491 页 - 图 9-49
> 一句话概括：Flamingo 中 ViT/CLIP 模块冻结、perceiver resampler 可训；
> 核心结论是**冻结主干 + 只训「插入件」是融合式依然可行的关键**。

**① Perceiver Resampler 详解**（p490–492）

- 目标：**抽取最重要的视觉特征，并以固定大小输出**——**很像 Q-Former**（p490）。
- 这些**学到的 queries 具有 LLM 所期望的相同形状**；
- **固定大小带来计算量下降**，因为**只关注最重要的视觉特征**（p492）。

**② Gated Cross-Attention（门控交叉注意力）**（p492）

- resampler 的输出 embedding **被送入额外的 cross-attention block**，这些 block **与 LLM 的常规 block 交错（intertwined）排列**；
- 在这些 cross-attention block 中，**LLM 可以同时 attend 到图像与文本特征**（p492）。
- 之所以叫 **"gated"**，是因为用了**一个特殊的门控技巧**：
  **让「被条件化后的模型」在初始化时的行为与原始 LLM 完全一致**。
- 做法：**把层输出乘以 $\tanh(\alpha)$**，其中 **$\alpha$ 是每层一个可学习标量，初始化为 0**。
  由于 **$\tanh(0)=0$**，**这些层初始时不贡献任何东西**，从而**保留了预训练 LLM 的行为**；
  随着训练推进，**$\alpha$ 学会「打开门」**（p492）。
- 收益：**这种初始化策略提升了训练稳定性与最终性能**（p492，图 9-50）。

> [!info] 建议复习原书图表：第 494 页 - 图 9-50
> 一句话概括：Flamingo 的一个 decoder block（常规自注意力 + gated cross-attention 交错）；
> 核心结论是 **$\tanh(\alpha),\ \alpha_{init}=0$ 这个门控让「插入新层」在初始化时等价于「什么都没插」，避免破坏预训练模型**。

> [!note] 权衡（p494）
> 融合式连接器**需要改动原始 LLM 的架构**，因此**比前两种技术灵活性差一点（a bit less flexible）**；
> 但**通过把注意力集成进架构，有获得更高性能的潜力**。

> [!warning] 语料缺口
> 第 489、493 页在本语料中为**空页**，应为图 9-48、图 9-50 的整页插图。

##### Advantages and Disadvantages（p494）

> [!info] 建议复习原书图表：第 494 页 - 表 9-1
> 一句话概括：三类连接器在 Simple/Efficiency/Scalability/Performance/Complexity 上的优缺点对照；
> 核心结论是**没有全能方案：性能、计算效率、可扩展性构成一个三方权衡**。

**表 9-1 原文要点（p494）**

| 连接器 | 优点 | 缺点 |
|---|---|---|
| **Projection-based** | **Simple**：实现轻量。<br>**Computational efficiency**：低延迟、参数少。<br>**Scalability**：**能产出大量 token** | **Scalability（反面）**：大量 token **会迅速填满 LLM 的 context window**。<br>**Performance**：与 LLM **解耦且模型很小**，**表达能力有限** |
| **Query-based** | **Scalability**：**固定数量的 queries 使其能扩展到大的多模态输入（如视频）**。<br>**Performance**：**比投影式表达能力更强** | **Complexity**：需要**相对复杂的训练流程**。<br>**Computational efficiency**：**模型更大，比投影式增加更多延迟** |
| **Fusion-based** | **Integration**：**与 LLM 本身的集成使它在每一层都能「看见」多模态特征，而不仅仅是作为前缀**。<br>**Performance**：**比投影式与查询式的表达能力都更强** | **Complexity**：**需要改动 LLM 的架构**。<br>**Computational efficiency**：**需要 LLM 经历大量微调流程，比另两者都多** |

> [!warning] 表 9-1 的读法陷阱
> 原文把 **Scalability 同时写进了 Projection-based 的「优点」与「缺点」两栏**：
> 优点是**「能产出大量 token」**，缺点是**「因此迅速填满 context window」**。
> 这不是笔误而是**同一属性的两面**——复习时务必分清说的是哪一面。

**三个评估轴 + 选型指南**（p494–495）

> [!note] 三个轴
> **performance（性能）**、**computational efficiency（计算效率）**、**scalability（可扩展性）**。

| 连接器 | 何时用 | 代价 |
|---|---|---|
| **Projection-based** | 为**简单与计算效率**而用：轻量、易训练 | **输入未压缩**，可能**迅速填满 context window** |
| **Query-based** | 为**效率与扩展**而用：**无论图像/视频分辨率多高，输入长度恒定** | 但**可能跳过细节**，因为它**不具备投影式那种细粒度表示** |
| **Fusion-based** | 追求**最佳性能**：多模态输入的**处理贯穿整个模型**，而不只是作为 token embedding | **实现最复杂（要改 LLM 架构）且训练昂贵** |

> [!tip] 一句话选型口诀
> **要快 → 投影式；要长（视频/高分辨率）→ 查询式；要准 → 融合式。**

#### TinyAgent（p495）

> [!abstract] 本节目标
> 把本章的理论落到代码：**给第 6 章的 TinyAgent 加上图像理解能力**，改动量极小。

> [!note] 前提（p495）
> - MLLM 是用 **SFT 与 RL** 等方法造出来的；成品模型**能处理超过文本的东西**，通常具备 **vision 或 audio 理解**。
> - 本书一路使用的 **Gemma 4 E4B 两者都有**：**能处理图像与音频**；为此它有**两个 encoder——一个视觉 encoder 处理图像、一个音频 encoder 处理声音**（p495）。
> - 想深挖 Gemma 4 E4B 的视觉/音频 encoder，原文指向 **"A Visual Guide to Gemma 4"**。

```python
from illustrated_agents.chapters.ch2 import LLM

# Gemma 4 E4B (with native thinking and tool calling)
llm = LLM(model="gemma4:e4b", think=True)
```

**Vision token 与 chat template**（p495）

- 视觉 encoder 生成**一组 embedding（也叫 vision tokens / image tokens）**供 LLM 使用。在**原始 chat template** 里大致长这样：

```text
<|image> <|image|><|image|><|image|><|image|><|image|> … <|image|> <image|>
```

| token | 含义 |
|---|---|
| `<|image>` | 一段 image token 序列的**开始** |
| `<image|>` | 一段 image token 序列的**结束**（注意与中间的 `<|image|>` 只是竖线位置不同） |
| `<|image|>` | 单个 **vision token** |

> [!note] vision token 数量档位（p495）
> Gemma 4 E4B 中**通常最多为 70、140、280、560 或 1,120 个 vision token**。
> **vision token 越多 = 输入图像被以更高分辨率处理**。
> 换模型则可能用**不同的 chat template 与 token 结构**，但**实践上工作原理都相似**。

> [!tip] 不用手搓模板（p495）
> 如第 5 章所见，**chat template 的处理几乎总是由 inference engine 负责**，
> 所以**我们不必自己造一个可能含 1,120 个 vision token 的模板**。

**OpenAI endpoint 期望的消息格式**（p495–496）

```python
[
    {
        "role": "user",
        "content": [
            {
                "type": "image_url",
                "image_url": {
                    "url": "https://raw.githubusercontent.com/HandsOnLLM/
                    Hands-On-Large-Language-Models/main/images/book_cover.png"
                },
            },
            {"type": "text", "text": "What’s in this image?"},
        ],
    }
]
```

> [!warning] URL 还是 base64？（p496）
> 注意**有时 URL 必须是图像本身（base64）而不是图像链接**——**取决于 inference engine**：
> 有的引擎会**自己尝试转换图像**，有的**只能处理 base64 图像**。

> [!note] 为什么改的是 Memory（p496）
> 这个例子正好复现了**第 4 章讲记忆时详细探讨过的 message 结构**：
> **messages 不仅充当模型的记忆，也是我们与它通信的方式**。
> 因此，**启用图像输入的位置就在 Memory 类里**（p496）。

**改动 1：加一个 `MultimodalMemory`**（p496–497）

```python
from illustrated_agents.chapters.ch4 import Memory

class MultimodalMemory(Memory):
    """Simple memory module to store conversation history."""

    def add(
        self,
        role: str,
        content: str,
        tool_call: dict = None,
        image_data: str = None,
    ):
        """Add a message to memory."""
        # Image
        if image_data:
            is_url = image_data.startswith(("http://", "https://"))
            url = image_data if is_url else f"data:image/png;base64,{image_data}"
            content = [
                {"type": "image_url", "image_url": {"url": url}},
                {"type": "text", "text": content},
            ]

        # Main message
        message = {"role": role, "content": content}

        # Tool call
        if tool_call:
            message["tool_calls"] = [tool_call]

        # Append message to memory
        self.messages.append(message)
```

- 关键点：**同时支持 URL 与 base64 编码图像**，以便适配不同 inference engine（p497）。

**改动 2：给 `run` 加 `image_data` 参数**（p497）

```python
from illustrated_agents.chapters import ch6

class TinyAgent(ch6.TinyAgent):
    def run(self, task: str, image_data: str = None) -> str:
        """Run the agent on a task."""
        self.memory.add("user", task, image_data=image_data)
        self.trajectory.initialize(task)

        # *Autonomy* loop
        for step in range(self.planner.max_steps):
            result = self._step()
            if result is not None:
                return result

        return "Max steps reached without completion."
```

> [!note] 只有两处改动（p497）
> 1. 给 `run` 函数加 **`image_data` 参数**；
> 2. 把 **`image_data` 参数传给 `self.memory.add`**。
>
> 「**这就是用上模型图像理解能力所需的全部改动**」（p497）。

**实验：先不给图**（p497）

```python
from illustrated_agents.chapters.ch5 import NativeTools
from illustrated_agents.chapters.ch6 import NativeReAct

# Multi-modal Agent
agent = TinyAgent(
    llm=llm,
    tools=NativeTools(),
    memory=MultimodalMemory(),
    planner=NativeReAct()
)

# Run Agent
agent.run("Which animal is on the cover of 'Hands-On Large Language Models'?")
```

```text
"I do not have the ability to view specific commercial book covers or know
which edition you are referring to, as covers can sometimes change!

If you can provide an image of the book cover, I would be happy to tell you
what animal is featured.

Otherwise, if the cover is highly abstract or
doesn't feature an animal, please let me know!"
```

**实验：给图（base64）**（p498）

```python
import base64
import httpx

# Download and encode the image
image_url = "https://raw.githubusercontent.com/HandsOnLLM/
Hands-On-Large-Language-Models/main/images/book_cover.png"
image_data = base64.b64encode(httpx.get(image_url).content).decode("utf-8")

# Run Agent with Image Data
agent.run(
  "Which animal is on the cover of 'Hands-On Large Language Models'?",
  image_data=image_data
)
```

```text
"The animal on the cover of 'Hands-On Large Language Models' is a **kangaroo**."
```

> [!note] 结论（p498）
> 答案正确（**袋鼠 kangaroo**）。**要用上多模态能力所需的全部工作，只是在 chat template 里处理图像**——
> 而**这一步已由 inference engine 代劳**。

**我们构建了什么（WHAT WE BUILT，p498）**

```text
TinyAgent/
├── agent.py ← Updated (The Agent processes images)
├── evaluator.py
├── llm.py
├── memory.py ← Updated (Track images in the messages)
├── planning.py
├── toolbox.py
├── tools.py
└── trajectory.py
```

> [!warning] 目录树与正文的轻微不一致
> 正文两处改动都写在 **`agent.py`（TinyAgent.run）** 与 **`memory.py`（MultimodalMemory）**，与左侧目录树的标注一致。
> 但正文示例代码里 `MultimodalMemory` 与 `TinyAgent` 是**在 notebook 中直接定义**的，并未说明最终落盘位置——
> 以目录树的 `agent.py` / `memory.py` 为准。

#### Summary（p498）

> [!abstract] 第 9 章总结（p498–499）
> 本章探索 **LLM 如何获得多模态理解能力**，两条主线：

| 主线 | 内容 |
|---|---|
| **① 编码各模态** | 重点讲 **图像（[[ViT]] / [[CLIP]]）**、**音频（[[wav2vec 2.0]]、[[Whisper]]、[[CLAP]]）**、**视频（[[ViViT]]、[[TimeSformer]]、"just" [[CLIP]]）**（p498）<br>——这些技术**通常都是 Transformer 模型**，进一步证明了这一基础技术的威力 |
| | 另发现 **[[ImageBind]]**：一种**一次处理许多不同模态**（**images、audio、videos、thermal、IMU、depth**）的编码技术（p498） |
| **② 把编码器接到预训练 LLM** | **投影式**：编码器的输出**用 MLP 直接投影到 LLM**（p499）<br>**查询式**：编码器的输出**用一个 Transformer 模型 + MLP 做较充分的处理**（p499）<br>**融合式**：**向预训练 LLM 中加入额外的、可训练的 cross-attention block**（p499） |

> [!note] 承上启下（p499）
> **下一章也是最后一章**：如何造一种专用 agent——**coding agent（编码智能体）**。

> [!tip] 全章记忆锚点
> - **编码器速查**：文本 = tokenizer + embedding layer；图像 = ViT/CLIP（patch）；音频 = wav2vec 2.0（strided 波形）/ Whisper（频谱图）/ CLAP（HTS-AT）；视频 = ViViT（tubelet）/ TimeSformer（时空分离注意力）/ "just" CLIP（当序列喂）；统一 = ImageBind（图像为枢纽）。
> - **连接器速查**：投影式 = 一个线性层（LLaVA、Qwen2.5-VL、Phi-4-multimodal、Janus）；查询式 = Q-Former（BLIP-2、Qwen-VL）；融合式 = Perceiver Resampler + gated cross-attention（Flamingo）。

#### 复习检查清单：第9章

> [!question] 自测（合上书能答出来才算过关）
> - [ ] 1. 为什么真实世界的 agentic 应用不能只靠文本？举书中三个例子。（p426）
> - [ ] 2. 文中用什么人类类比解释多模态理解？（看视频并读字幕）（p426）
> - [ ] 3. 哪些模型被列为「能处理不止文本」的代表？（p426）
> - [ ] 4. MLLM 的定义是什么？（p426）
> - [ ] 5. 为什么多数 MLLM 只做「编码输入」而不做「生成输出」？（p427）
> - [ ] 6. MLLM 的三个必需组件 + 一个可选组件分别是什么？（p429）
> - [ ] 7. 造 MLLM 的常规路线是什么？（先训练 base LLM 再加多模态）（p430）
> - [ ] 8. 本章明确排除在外的主题是什么？（p430）
> - [ ] 9. 为什么 encoder 对 LLM 必不可少？（LLM 期望 embeddings 作为输入）（p431）
> - [ ] 10. 文本的编码流程是哪两步？为什么说「tokenizer + embedding layer」就是文本 encoder？（p433–437）
> - [ ] 11. 为什么「只把其它模态编码出来」还不够？需要什么来解决？（p437–438）
> - [ ] 12. ViT 的两步是什么？patch 在 ViT 中扮演什么角色？（p439–440）
> - [ ] 13. 为什么说 CLIP 是最常用的图像 encoder？它的训练机制是什么？（p440–441）
> - [ ] 14. CLIP 训练后，相似对与不相似对的 embedding 分别如何？（p441）
> - [ ] 15. 为什么 CLIP 的图像 embedding 特别适合接入 LLM？（p442）
> - [ ] 16. wav2vec 2.0 怎么「造 token」？编码链路是什么？（p443）
> - [ ] 17. wav2vec 2.0 训练的三个步骤分别是什么？HuBERT 改了哪一步？（p444–447）
> - [ ] 18. Whisper 是什么架构？它把音频转成什么再处理？（p447）
> - [ ] 19. Whisper 的 `TRANSCRIBE` / `TRANSLATE` token 有什么用？还有哪些附加 token？（p447）
> - [ ] 20. 为什么 MLLM 里通常只用 Whisper 的 encoder？（p447）
> - [ ] 21. CLAP 如何把音频统一到固定长度（10 秒）？短于/长于 10 秒各怎么处理？之后采样几片？（p451）
> - [ ] 22. CLAP 中效果最好的音频 encoder 是哪个？它的处理流程是什么？（p453）
> - [ ] 23. 视频编码的核心难题是什么？最朴素做法及其致命缺陷是什么？（p455–457）
> - [ ] 24. ViViT 的两种 token 抽取方式是什么？tubelet 是什么？（p457–458）
> - [ ] 25. TimeSformer 与 ViViT 在 token 化上的共同点是什么？它的核心创新是什么？（p461–462）
> - [ ] 26. TimeSformer 的 time attention 与 space attention 分别作用于什么、捕捉什么？（p462）
> - [ ] 27. "just" CLIP 想省掉什么？省掉后的代价由谁承担？理论依据是什么？（p464–466）
> - [ ] 28. VideoMamba 给图像 embedding 加位置信息的顺序是什么？（p468）
> - [ ] 29. ImageBind 的核心思想是什么？举例说明「图像能绑定多模态」。（p470）
> - [ ] 30. 为什么图像适合当「枢纽模态」？（p470）
> - [ ] 31. ImageBind 训练时用了哪五组模态对？（p472–473）
> - [ ] 32. 什么是 ImageBind 的「涌现式对齐」？举一个训练时未见过的模态对。（p473）
> - [ ] 33. connector 要解决哪四类错配？（p474）
> - [ ] 34. 三类连接器分别是什么？一句话概括各自机制。（p476）
> - [ ] 35. 投影式连接器的投影方向可以是哪两种？什么时候向下投影？（p478）
> - [ ] 36. 投影结果如何与文本输入结合？LLM 如何看待这些 embedding？（p478）
> - [ ] 37. LLaVA 的目标是什么？为什么要选 Vicuna？（p479）
> - [ ] 38. LLaVA 两步训练中，每步谁被训练、谁被冻结？（p479–481）
> - [ ] 39. 哪些较新架构仍在使用投影式连接器？（p482）
> - [ ] 40. Q-Former 的本质是什么？与投影式相比它改变了什么？（p482–484）
> - [ ] 41. Q-Former 首次出现在哪个模型？它的两种模式分别是什么？（p484）
> - [ ] 42. Q-Former Stage 1 的三个训练任务分别是什么？Stage 2 接了哪个 LLM、谁被冻结？（p486）
> - [ ] 43. 融合式连接器与前两类的根本差别是什么？（p488）
> - [ ] 44. Flamingo 的完整链路是什么？perceiver resampler 的作用是什么？（p488–490）
> - [ ] 45. Flamingo 中谁被训练、谁被冻结？（p490）
> - [ ] 46. gated cross-attention 的门控公式是什么？α 初始化为多少、为什么？（p492）
> - [ ] 47. 表 9-1 中 projection-based 的 scalability 为什么同时出现在优点与缺点栏？（p494）
> - [ ] 48. 三类连接器各自的「何时用 / 代价」是什么？（p494–495）
> - [ ] 49. Gemma 4 E4B 的 vision token 有哪几档？数量多意味着什么？（p495）
> - [ ] 50. 给 TinyAgent 加图像理解只需要哪两处代码改动？（p497）

---

## 阶段索引：第 8–9 章相关概念

- [[多智能体系统]] · [[编排模式]] · [[通信协议]] · [[A2A]] · [[MCP]]
- [[Agent Society]] · [[生成式智能体]] · [[心理理论]] · [[世界模型]]
- [[Deep Research]] · [[AI Co-Scientist]] · [[Agent Laboratory]] · [[mle-solver]]
- [[多模态大模型]] · [[视觉编码器]] · [[CLIP]] · [[ViT]] · [[Whisper]] · [[CLAP]] · [[wav2vec 2.0]]
- [[视频理解]] · [[ViViT]] · [[TimeSformer]] · [[ImageBind]] · [[嵌入对齐]]
- [[Q-Former]] · [[Perceiver Resampler]] · [[Flamingo]] · [[LLaVA]] · [[BLIP-2]] · [[Qwen-VL]] · [[交叉注意力]]

### 10. Code Agents and Code LLMs（p501）

> [!abstract] 第10章主线（Code Agents and Code LLMs）
> 本章回答一个贯穿全书的问题：**为什么「代码」是 LLM 智能体最值得投入的落点？**
> 逻辑链是：
> `代码可自动验证（能跑、能测）` → `可验证性让 RLVR 有训练信号` → `模型变强` → `智能体能执行代码并迭代` → `多步问题可解`
> 本章四段式：
> 1. **谁在用、谁在建**（p501）—— 使用者（非程序员 / vibe coder / 软件工程师）vs 构建者（搭智能体 / 训模型）
> 2. **怎么搭代码智能体**（p504）—— [[代码工具]]（文件、沙箱、命令行、GUI、代码检索、SQL）+ [[上下文管理]]（缓存 / 仓库地图 / 压缩）
> 3. **软件工程场景**（p526）—— [[SWE-bench]] 风格的 issue 级修复、规划、[[Agentless]] 静态工作流
> 4. **底层模型怎么训**（p541）—— [[代码大模型]] 的数据配方、SFT、[[RLVR]]、合成数据反馈回路
>

> [!tip] 复习定位
> 本章是全书**收束章**：第2章（LLM/缓存）、第4章（记忆压缩）、第5章（工具）、第6章（ReAct/规划）、第7章（评测）的知识点在这里被**组合成一个真实产品形态**。
> 复习时把「TinyAgent 代码智能体」当作前面所有章节的集成练习。

**为什么代码是 LLM 的关键投资方向（p501）**

| 理由 | 展开 |
|---|---|
| ① 覆盖面 | 从软件工程到研究、数据分析、可视化，**大量知识工作都可以用代码表达** |
| ② 可验证性 | 代码**可以被自动验证**——你可以运行它、测试它，得到一个「是否成功」的**明确信号** |

> [!note] 核心考点（本章的地基）
> **可验证性（verifiability）** 是编码比开放式任务更 tractable 的根本原因。
> 同一条性质在第 541 页又出现一次：它把「代码能跑一遍就知道对不对」直接变成了**训练信号**（[[RLVR]]，Reinforcement Learning with Verifiable Rewards）。
> 索引 `verifiability, Code Agents and Code LLMs`（p581）正是把这条性质挂在第10章上。

时间线：代码生成是 LLM 达到 **GPT-3（2020）** 规模后最早的应用之一；第3章中也已看到，代码生成是推理型 LLM 处理推理问题的重要组成部分（p501）。

#### Users and Builders of Code Agents and Large Language Models（p501）

> [!info] 建议复习原书图表：第 502 页 - 图 10-1
> 一句话概括：代码智能体的目标受众谱系——**终端用户 → vibe coders → 专业软件开发者 → 智能体构建者 → AI 研究者**。
> 核心结论是：**「使用者」与「构建者」的需求完全不同**，这个区分决定了工具形态、权限边界与产品交

![[Pasted image 20261023082752.png|481]]

**五类人群对照表（p501–502）**

| 大类 | 子类 | 与代码的距离 | 典型需求 |
|---|---|---|---|
| **Users** | 只要非代码产出的人 | 可能**永远看不到代码** | 给我一张图 / 一份分析结论 |
| **Users** | **vibe coders** | 用自然语言描述，细节交给智能体 | 我要一个能跑的软件，别让我读代码 |
| **Users** | software engineers | 在代码库内部**阅读、审查、指挥**智能体 | 帮我改这个 repo，但我要 review |
| **Builders** | 智能体构建者 | 组装 tools / context / loop | 本章稍后我们自己动手做 |
| **Builders** | 代码 LLM 训练者 | 训练底层模型 | 本章最后一节 |

> [!warning] 易错点：不要把「vibe coder」和「非程序员」混为一谈
> 原文把二者列为**不同的两组**：
> - 「只要非代码产出的人」——产物是图表/分析，用户不看代码；
> - 「vibe coder」——**要的是能运行的软件**，通过自然语言构建，由智能体处理细节。
> 后者仍然在意「软件能不能跑」，前者只在意「结论是什么」。这个差别直接影响失败处理与 UI 设计。

**从「让 LLM 写代码」到「代码智能体」的三级跃迁（图 10-2，p503）**

| 层级 | 形态 | 关键差别 |
|---|---|---|
| 第1级 | 在 playground UI 里让 LLM 写一段**具体的代码** | 只生成，不执行 |
| 第2级 | LLM 生成代码 → 在**执行环境**中执行 → 把**结果**呈现给用户 | 用户**不必是开发者**；执行环境是分水岭 |
| 第3级 | 用代码智能体介入**软件开发流程** | 单任务可达**数十甚至数百步**，需要**更丰富的执行环境** |

> [!note] 关键结论
> 代码智能体 ≠ 会写代码的 LLM。差别在于三点：**能执行（execute）**、**能调试错误（debug）**、**能跨多步迭代（iterate）**。

#### Building Code Agents（p504）

> [!tip] 为什么先讲「服务非程序员」
> 多数读者看到 "code agents" 第一反应是 Cursor 类软件工程智能体，但原文刻意**先讲服务非程序员的场景**——因为这一类的**受众规模大得多**。
> 本节结构：先非程序员（p504）→ 代码工具（p506）→ 上下文管理（p517）→ 软件工程（p526）→ 任务特定工作流（p531）。

##### Code Agents to Serve Non-Coders（p504）

> [!info] 建议复习原书图表：第 505 页 - 图 10-3
> 一句话概括：智能体为了画一张图，**自己写代码去取数、再调用绘图库渲染**。
> 核心结论是：**用户提出的是「画个图」这样的自然语言意图，智能体内部完成的是「取数 → 绘图 → 排错」的完整代码轨迹**，两者之间的鸿沟就是智能体的价值。

![[Pasted image 20261023083639.png|476]]

**以「让智能体画一张图」为例，期望行为分三步（p505–506）**

**1. Data retrieval（数据获取）——按数据来源分三种难度**

| 场景 | 需要的工具 | 智能体要写的代码 |
|---|---|---|
| **A) 你把文件交给它**（如电子表格） | **Python sandbox 环境**，把确切文件传进去 | 用 `pandas` / `polars` 读取与操作数据 |
| **B) 智能体自己找文件** | **命令行**，运行在带文件系统的 **VM** 上 | 用命令行工具**搜索并浏览文件系统** |
| **C) 数据在数据库里** | **SQL 工具**，可连接一个或多个数据库 | 写 **SQL 语句**并交给工具执行、转换数据 |

> [!note] 难度递增的本质
> A → B → C 的差别不是「模型聪不聪明」，而是**智能体被授予的环境权限**不同：
> A 只给一个沙箱 + 一个文件；B 给文件系统访问权；C 给数据库连接。
> 这正是后面「最小权限原则」的伏笔。

**2. Creating the plot（绘图）——拿到数据后写代码画图并返回图（p506）**

**3. Troubleshooting（排错）——必须预设失败分支（p506）**

- 失败原因举例：数据不可用、模型写的查询有错、查询基于的信息不充分。
- 兜底机制：把执行环境返回的 **error 回传给 LLM** —— 这就是第6章的 **[[ReAct]] 循环**在工作：**错误只是另一种 observation**，模型对它推理后尝试修正动作。
- 但不能只靠这一招：**越是为具体失败情形预先设计，终端用户体验越好**。

> [!warning] 常见误解：以为「把报错丢回给模型」就够了
> 原文明确说 **"we shouldn't rely on that alone"**。
> ReAct 的错误恢复是**通用兜底**，不是**产品级容错**。构建者需要在设计阶段枚举失败模式（数据缺失、权限不足、超时、空结果等）并分别处理。

> [!note] 关键结论：看不见的代码 = 更大的杠杆（p506）
> 在这个例子里，**用户不一定要看到或与任何代码交互**。
> 这是这类系统「 dramatically increase the number of people it can be useful for 」的主要力量来源。

##### Code Tools（p506）

> [!info] 建议复习原书图表：第 508 页 - 图 10-4
> 一句话概括：同一个绘图请求被拆成**两步轨迹**，**每一步用不同工具**（SQL 工具 + Python 执行工具）。
> 核心结论是：**代码工具的本质是「把 LLM 的意图绑定到真实环境」的适配器**——模型决定做什么，工具负责在真实环境里执行。

![[Pasted image 20261023083922.png|425]]

**工具设计的基本原则（p506）**

> [!note] 一句话定义
> **Code tools**：模型决定「想做什么」，工具把这个动作**落到真实环境上**——在沙箱里跑代码、执行 shell 命令、或查询数据库。

**① 文件操作工具（File manipulation tools，p508）**

智能体最早要处理的任务就是**读、搜、改**文件。建议做成**互相独立的工具**，每个带**各自的权限与检查**。

| 能力 | 对应命令行 | 备注 |
|---|---|---|
| 读整个文件 | `cat` | 简单但吃上下文 |
| 读文件的**一部分** | `sed` / `head` / `tail` | **为长文件节省模型上下文**而设计 |
| 列目录 | `ls` | |
| 按模式匹配**文件名** | `glob` | |
| 搜索**文件内容** | `grep` | |

> [!tip] 设计要点
> 「读整个文件」与「读文件片段」要**拆成两个工具**——后者是专门为**上下文管理**服务的设计，不是偷懒。

**② 代码解释器沙箱（Code interpreter sandbox environment，p508）**

比完整虚拟机**更受限**的代码执行环境。限制的存在是**安全需要**：LLM 生成的代码**不保证安全**。

风险来源两类：**有意的恶意攻击**（可能利用 [[提示注入]]）与**善意的、幼稚的智能体行为**（agent actions）。后果包括：删除重要文件、破坏系统、把私有数据分享给外部第三方。

沙箱的四个设计属性（p508–509）：

| 属性 | 说明 |
|---|---|
| **资源受限** | 限制 memory / processor / disk space |
| **临时性（ephemeral）** ① | **每个用户或会话创建全新环境** → 初始状态可预测（如可用包一致），且**用户 A 的数据与用户 B 的智能体隔离** |
| **临时性（ephemeral）** ② | **会话结束即删数据**，不承诺数据持久化 |
| **命令受限** | 限制可运行命令；是否给代码**联网**由你决定 |

> [!warning] 反直觉：每加一项能力都在扩大风险面
> 原文：*"Every such restriction trades convenience for security"*。
> 给宽权限的诱惑在于「智能体永远不会卡住」，但**每加一项能力，一次失误或一次攻击能造成的破坏就更大**。
> 这条与后面命令行工具一节的 **[[最小权限原则]]** 是同一条原则。

**商业化的代码沙箱：** 已成为 LLM 厂商与智能体厂商服务的一部分。Gemini 提供**专用的 code execution tool**，可通过 API 调用（p508–509）：

```python
## install in the terminal with:
## pip install google-genai

## requires a Gemini API key from Google AI Studio (free tier, no credit card)
## note: free-tier prompts may be used to improve Google's products,
## so don't send anything sensitive
## set it in your environment, e.g.:
##   export GEMINI_API_KEY="..."

from google import genai
from google.genai import types

# Alternatively, we can pass the API key here. genai.Client(api_key="<api_key>")
client = genai.Client()

system_message = """
You are a personal math tutor. When asked a math question,
write and run code using the code execution tool to answer the question.
"""

prompt = "We sell 5,000 units a month at $29 each, and each unit costs \
$14 to make. If we cut the price 10% and that lifts volume 10%, what's the change \
in monthly profit?"

resp = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=prompt,
    config=types.GenerateContentConfig(
        system_instruction=system_message,
        tools=[types.Tool(code_execution=types.ToolCodeExecution())],
    ),
)
```

模型写出的代码（p509–510）：

```python
# Original Scenario
original_units = 5000
original_price = 29
cost_per_unit = 14

original_revenue = original_units * original_price
original_cost_of_goods = original_units * cost_per_unit
original_profit = original_revenue - original_cost_of_goods

print(f'{original_profit=}')

# New Scenario
price_cut_percentage = 0.10   # 10%
volume_lift_percentage = 0.10 # 10%

new_price = original_price * (1 - price_cut_percentage)
new_units = original_units * (1 + volume_lift_percentage)

new_revenue = new_units * new_price
new_cost_of_goods = new_units * cost_per_unit
new_profit = new_revenue - new_cost_of_goods

print(f'{new_profit=}')

# Change in Profit
change_in_profit = new_profit - original_profit

print(f'{change_in_profit=}')
```

执行结果回传给模型（p510）：

```
original_profit=75000
new_profit=66550.0
change_in_profit=-8450.0
```

模型据此给出最终回答：*"Cutting the price 10% and lifting volume 10% would result in a **decrease of $8,450** in monthly profit."*

> [!info] 建议复习原书图表：第 512 页 - 图 10-5
> 一句话概括：**agent-interpreter 循环**——LLM 写代码 → 交给 code interpreter → 拿输出决定下一步。
> 核心结论是：**代码执行结果是「观察」，不是「答案」**；模型拿到观察后才进入下一步（向用户呈现最终输出）。

![[Pasted image 20261023092854.png|462]]

> [!warning] 原文疑似笔误（p510）
> 第 510 页在讲解上述 **Gemini** `code_execution` 示例之后，紧接着写：
> *"What happens in the background here is that **OpenAI** creates a container to run this code and charges us for it."*
> 上下文用的是 Gemini API / `google-genai`，此处突然出现 **OpenAI**，与前后文不一致（疑为从 OpenAI 代码解释器示例改写时残留）。
> **不替原文圆过去**：按原文照录并标记矛盾。可迁移的结论是后半句——**执行一条轨迹同时产生两笔成本**：LLM 推理（按 token 计）**+** 一个容器（按会话计）。

**代码执行的三种供给方式（p512，p513 附近）**

| 方式 | 例子 | 适用场景 |
|---|---|---|
| 模型厂商自带 | Gemini code execution tool | 最快上手 |
| **托管沙箱服务** | **Modal、Daytona、E2B、Together Code Sandbox** | 提供 SDK/API，接收代码、返回结果，**隐藏环境管理复杂度** |
| **自建** | **Open Interpreter**、**E2B repo** | 在自己的**隔离容器**里跑；当你有**特定安全或网络要求**、托管服务满足不了时才值得 |

**③ 命令行工具（Command-line tools，p512）**

比代码解释器**权限更高**：让模型访问命令行，进而获得对一台**计算机或专用虚拟机**更强的控制力。

什么时候**必须**给这层权限：

- 需要**检查或改变环境**（例如安装不在 code interpreter 镜像里的 Python 包）
- 软件工程智能体（**[[Cursor]]**、**[[Claude Code]]**）通常需要命令行来做：配置环境、运行 Python 脚本与**单元测试**等

> [!warning] 安全红线：把执行环境当作「对抗面」，不是「可信后端」
> 原文措辞很重：*treat the execution environment of coding agents as an **adversarial surface** rather than a benign and trusted backend*。

**三项安全研究（必记）**

| 工作 | 年份 | 内容 |
|---|---|---|
| **RedCode: Risky Code Execution and Generation Benchmark for Code Agents** | 2024 | 用一组 code prompts 探测智能体的危险行为：**文件删除、权限提升、网络滥用** |
| **SandboxEval: Towards Securing Test Environment for Untrusted Code** | 2025 | 列出安全相关属性：① 暴露系统/目录/元信息；② 操纵文件系统的结构、内容与权限；③ 发起**外部通信**与危险操作 |
| **Your Agent, Their Asset: A Real-World Safety Analysis of OpenClaw** | 2026 | 首个针对个人智能体系统的真实世界安全评测：**污染其持久状态的任一维度**（能力、身份、知识）都会把攻击成功率从约 **25% 抬升到 64%–74%**；结论是**暴露是架构固有的，不是可修的 bug** |

> [!warning] 高频考点：为什么 IDE 里「逐条命令人工批准」对非技术用户几乎无效（p512–513）
> - 该机制成立的前提是**批准者有能力判断每条命令**——IDE 里的开发者通常具备。
> - 但它对本章开头那批**非技术用户**几乎提供不了真实保护，因为他们**无法评估某条命令会做什么**。
> - 因此真正的保障是**构建者在设计阶段**的责任：**遵循最小权限原则**（只授予任务所需的权限与数据访问），并**限定任务与工作流的范围**，让一次错误动作**保持可控**。
> - 这是一个**构建者事先做出的选择，不是智能体自己能决定的事**。

**④ Computer use tools（p513）**

与「在虚拟机上操作的命令行工具」类似，但**可以与操作系统的 UI 交互**，并把 **UI 截图**喂给操作计算机的 **[[视觉语言模型]]** 作为**关键信息源**。

适用场景（p513）：让智能体操作 **Microsoft Excel** 这类应用；或智能体在**构建 UI** 时需要验证界面在**特定浏览器、特定窗口尺寸**下的真实渲染效果。

> [!info] 建议复习原书图表：第 515 页 - 图 10-6
> 一句话概括：computer use 智能体直接与虚拟机的**浏览器**交互完成任务。
> 核心结论是：**当任务目标存在于 GUI 中（没有 API、无法用文本表达）时，截图 + VLM 是唯一入口**；代价是比 CLI 更慢、更脆。

![[Pasted image 20261023093310.png|470]]

**⑤ Code search（p515）**

| 方法 | 机制 | 相比 grep 的优势 |
|---|---|---|
| **ast-grep** | 在代码的**抽象语法树（AST）**上做模式匹配，而非原始文本 | 作用于**代码结构**而非表面表示，**忽略格式、变量名、空白** |
| **代码语义搜索** | 用 **code-embedding model** 生成的**稠密嵌入**检索 | 可以用「找一段遍历列表的代码」这类自然语言查询取回最相关的候选 |
| **CoIR**（Code Information Retrieval Benchmark） | 代码检索评测基准，维护 leaderboard | 用于横向比较各模型的代码检索能力（文献：Li, Xiangyang et al. 2024, arXiv:2407.02883） |

> [!note] 关键结论
> 从 `grep`（文本）→ `ast-grep`（结构）→ `语义检索`（嵌入）是一条**检索粒度升级链**，对应第5章 [[检索增强]] 的思路，只是检索对象换成了代码。

**⑥ SQL tool（p515–517）**

组织最重要的数据通常在数据库里；智能体最有价值的动作之一是**为具体任务取到相关数据**。数据库要用 **SQL** 查询，而 **代码 LLM 恰好会写 SQL**。

- 智能体可利用已有上下文写出**极其复杂的 SQL**，即使需要**不止一条查询**也能完成取数与转换。
- 这类流程对**数据分析**与**报告生成**至关重要。
- 最简单的 SQL 工具：**接收一条查询、在预配置数据库上执行**。

> [!info] 建议复习原书图表：第 517 页 - 图 10-7
> 一句话概括：SQL 智能体执行**多步轨迹**——先查看数据库 schema，再依次查询各表。
> 核心结论是：**SQL 智能体不是「一次性生成 SQL」，而是「先探查 schema 再查数据」的多步过程**，schema 必须先进入上下文。


![[Pasted image 20261023093437.png]]

**SQL 工具的上下文管理 = 数据库研究里的 schema linking（p517）**

| 层次 | 做法 |
|---|---|
| 简单 | 直接提供描述表与列的**通用数据库 schema** |
| 进阶 | 提供**更高级的语义层（semantic layer）**：识别相关列，**索引表内部分数据**，以及**用户实际使用的语言**（可能与库里存的写法不同） |

**典型例子（p517）**：时尚电商店的用户问 "show me all **outerwear** products"，但库里的 category 只有 `jackets`、`blazers`、`coats`，**没有显式的 "outerwear"**。→ 语义层要负责把用户语言映射到库内取值。

延伸阅读（原文推荐）：
- *Large Language Model Enhanced Text-to-SQL Generation: A Survey*（2024）
- *The Dawn of Natural Language to SQL: Are We Fully Ready?*（2024）
- *A Survey on Employing Large Language Models for Text-to-SQL Tasks*（2024）
- **"Arming Data Agents with Tribal Knowledge"**（2026）——用**机构知识**（列的真实含义、用户的提问方式）增强 SQL 智能体；这些知识**从智能体自己的查询错误中积累**，而非手工构建语义层。

> [!tip] 值得记住的迁移思路
> "tribal knowledge" 的做法把**错误日志**变成了**长期资产**：不是人去写语义层，而是让系统**从失败查询中学**。这与第4章的长期记忆、第6章的反思是同一族思想。

###### Code Tools 全景速查表（p506–517）

| # | 工具类别 | 页码 | 关键形态 | 主要风险 / 成本 |
|---|---|---|---|---|
| ① | **File manipulation** | p508 | `cat` / `sed` / `head` / `tail` / `ls` / `glob` / `grep`，**拆成互相独立的工具**，各自带权限与检查 | 整文件读取**吃满上下文**（故必须有「读片段」工具） |
| ② | **Code interpreter sandbox** | p508–512 | 资源受限 + **ephemeral** + 命令受限；厂商自带（Gemini `code_execution`）/ 托管（**Modal、Daytona、E2B、Together Code Sandbox**）/ 自建（**Open Interpreter**） | 删文件、破坏系统、私有数据外泄；[[提示注入]] 跳板 |
| ③ | **Command-line tools** | p512–513 | 完整 VM / 计算机访问；装包、跑脚本、**跑单元测试**；[[Cursor]]、[[Claude Code]] | 权限最高；原文要求当 **adversarial surface** 对待 |
| ④ | **Computer use** | p513 | 与 OS **UI** 交互，把**截图**喂 [[视觉语言模型]]（如操作 Excel、验证浏览器渲染） | 比 CLI 更**慢、更脆** |
| ⑤ | **Code search** | p515 | `ast-grep`（AST 结构匹配）、**code-embedding 语义检索**、**CoIR** 基准 | 检索错 → 改错文件 |
| ⑥ | **SQL tool** | p515–517 | 在**预配置数据库**上执行查询；靠 **schema linking / semantic layer / tribal knowledge** 管上下文 | 越权取数、错误查询 |

> [!warning] 原书**没有**单独列出的两类工具（考点提示，不替原文补充）
> 技术清单里常见的 **[[LSP]]（Language Server Protocol）** 与独立的 **test runner（测试运行器）** 在本节**都不是独立工具类别**：
> - 「运行单元测试」被归在**命令行工具**之下——原文原话是 *configure environments, run Python scripts and unit tests*；
> - 「跳转到定义 / 找符号」被归在 **[[代码检索]]**（ast-grep + 语义检索）之下；
> - 索引里 `pytest` 挂在 **Building Code LLMs**（p571），是作为**训练数据形态**（unit-test data）出现，不是智能体工具。
> 复习时按原书的三分法记忆：**文件 / 执行 / 命令行** 是主干，**computer use、code search、SQL** 是场景扩展。

##### Context Management（p517）

> [!abstract] 本节主线
> 前面每一类工具每次调用都会往上下文里灌东西，**几十步之后就会失控**。
> 本节三条对策：**① 让静态前缀可缓存**（p517）→ **② 用仓库地图压缩「仓库结构」这一大块**（p523）→ **③ 用压缩/摘要收掉动态段**（p525）。
> 三者的共同目标：**降低延迟与成本**，而不是单纯「塞进窗口」。

###### Context optimization for the LLM cache（p517）

**问题起点：用户只提了一个需求，构建者却塞进了一大堆（p517）**

一次软件工程智能体调用的实际构成：

| 组成部分 | 是否逐轮重复 |
|---|---|
| system / developer prompt | ✅ 静态 |
| agent persona（人格设定） | ✅ 静态 |
| tool descriptions（工具描述） | ✅ 静态 |
| **desired security behaviors**（期望的安全行为） | ✅ 静态 |
| **description of the repository**（正在操作的仓库描述） | ✅ 静态（单仓库场景） |

> [!note] 为什么「仓库结构」会进 prompt
> 因为**早期多数软件工程智能体是针对单个项目调用的**（IDE 里打开一个 repo）。
> 这条前提很关键：一旦你的智能体跨仓库工作，"repository description" 这一块就**失去静态性**，缓存收益立刻下降。

**核心机制：kv-caching / prompt-caching / prefix-caching（三个名字同一件事，第2章已引入）**

> [!info] 建议复习原书图表：第 518 页 - 图 10-8
> 一句话概括：**大块固定前缀（system prompt + repository structure）被缓存**，模型复用已算过的输入前缀计算，不再每步重算。
> 核心结论是：**缓存的收益来自「前缀逐 token 完全相同」**，所以「把上下文组织成 静态在前 / 动态在后」本身就是一项工程决策。

![[Pasted image 20261024002722.png|462]]


> [!info] 建议复习原书图表：第 519 页 - 图 10-9
> 一句话概括：软件工程智能体**第一次调用就可能达到数万 tokens**，其中大部分在后续每一次调用里重复出现。
> 核心结论是：**"tens of thousands of tokens" 是首轮常态而非异常**，一上来就要按「长轨迹」设计，不要按「单轮问答」设计。


![[Pasted image 20261024002831.png|475]]

> [!info] 建议复习原书图表：第 521 页 - 图 10-10
> 一句话概括：**缓存随多轮循环增长**——每一步的 action 与 observation 都被**追加**到 prompt 尾部。
> 核心结论是：**第 N 次 LLM 调用时，前面整段轨迹都可以命中缓存，只需计算新增部分**，延迟与 token 成本同时下降。

![[Pasted image 20261024002913.png|409]]

**缓存生效的两个硬性条件（必背，p521）**

1. **被缓存的输入必须保持完全一致** —— 原文强调 *we can't even change a single token*（现有方法下**一个 token 都不能改**）。
2. **所有新输入必须追加在被缓存输入之后**（append to the end）。

> [!warning] 高频陷阱：任何「插入中间」的编辑都会击穿缓存
> 由此推出一条工程纪律：**不要把时间戳、随机数、动态工具列表插在 system prompt 里**；也不要在历史中间插入新的 system 提醒。
> 一旦前缀变了，从第 1 个 token 起全部失效重写——这就是很多智能体"越跑越慢、越跑越贵"的根因。

> [!info] 建议复习原书图表：第 523 页 - 图 10-11
> 一句话概括：到**第三次 LLM 调用（step 5）**时，**此前累积的整个上下文作为一个整块从缓存读出**，只有新输出需要计算。
> 核心结论是：**让缓存随轨迹一起长大，才是把 cache hit rate 拉满的做法**；原文称这是 general agents 的关键设计约束，**对代码智能体尤其如此**。

![[Pasted image 20261024003023.png|400]]

延伸阅读（原书脚注 2）：Ji, Yichao. "Peak." 2025. *Context Engineering for AI Agents: Lessons from Building Manus*（博客，https://oreil.ly/fbw-y）。

###### The repository map（p523）

> [!note] 定义
> **[[仓库地图]]（repository map）** = 「文件与目录结构（在某个分辨率下）」+「全部或部分相关文件的附加信息」。
> 它是软件工程智能体**最基础的一块上下文**，也是上一节里那块"最大、最该被缓存"的静态内容。

**三种生成方法对比（p523–525）**

| 方法 | 机制 | 成本 | 适用 |
|---|---|---|---|
| **[[Gitingest]]** | 输入 GitHub repo URL → 生成**目录列表 + 短文件内容** | 几乎为零（纯程序） | 快速起步，最常用 |
| **Aider 式 repo map** | 用 **AST** 抽取 **class / function 签名**作为文件摘要；再做一轮**排序与过滤**，只留「在仓库其他地方**被使用最多**」的定义 | 低（纯程序 + 图分析） | 上下文预算紧、仓库大 |
| **LLM 摘要** | 额外花 LLM 调用**让模型读文件并总结**关键/相关文件 | **高**（每条额外 LLM 调用） | 任务价值高、可以摊薄成本时 |

> [!info] 建议复习原书图表：第 524 页 - 图 10-12
> 一句话概括：Aider 风格的 repo map = **目录结构 + 最相关文件的内容预览**（签名级）。
> 核心结论是：**"用签名代替全文"是性价比最高的一步压缩**——丢掉函数体，保留调用面。

![[Pasted image 20261024003146.png|497]]

> [!note] 关键考点：CodeMonkeys 的「摊销」论证（p524–525）
> 论文 *CodeMonkeys: Scaling Test-Time Compute for Software Engineering*（Ehrlich, Ryan et al. 2025, arXiv:2501.14723）敢让 **LLM 把仓库里每个文件都读一遍**来找相关文件，
> 理由是 **amortization（摊销）**：系统本来就要为每个 issue **采样多个候选解**，所以这次「全量读文件」的一次性成本被**摊到所有下游 sample 上**，最终只占总预算的 **约 15%**。
> 找到的文件再**排序 + 裁剪（trimmed）**以适配后续步骤的上下文。

> [!warning] 别把 15% 读成「全仓库读取很便宜」
> 15% 是**在多候选采样前提下**摊销后的比例。若你的智能体**只采样 1 次**，全量读文件就是 **100% 的额外开销**，完全不成立。
> **先问"我要采样几次"，再决定用哪种 repo map。**

###### Context compaction（p525）

> [!note] 与第4章的接口
> 第4章讲过：**对长对话做摘要**是[[短期记忆]]的一种形式，用来**缩小上下文以继续对话**。
> 本节补充的是：**摘要里保留什么，必须按领域定制**。

**代码智能体的摘要必须保留什么（p525）**

- **environment** 信息（环境状态、可用包、当前分支）
- **code style preferences**（代码风格偏好）
- **何时 / 如何运行测试**（preferences for when and how to run tests）
- **何时把仓库提交到版本控制**（when to commit the repository to source control）

> [!tip] 记忆口诀
> 通用摘要丢的是"说过的话"，代码智能体的摘要丢的是"走过的路径"，**留的是"规矩"**——环境、风格、测试、提交。

**与缓存协同的三段式切分（p525–526）**

| 区段 | 变化频率 | 例子 |
|---|---|---|
| **static section** | 不动 | system prompt、persona、tool descriptions |
| **stable section** | 偶尔变 | repository map、计划（plan） |
| **dynamic section** | 每步都换 | 本轮的 action / observation |

> [!info] 建议复习原书图表：第 526 页 - 图 10-13
> 一句话概括：把轨迹切成 **static / slow-changing / fast-changing** 三段，分别以不同频率变化。
> 核心结论是：**压缩只发生在 dynamic section**——它缩小的同时，它上面的 static 与 stable 段**继续整块命中缓存**。这就是「压缩」与「缓存」不是二选一、而是互补的原因。

![[Pasted image 20261024003344.png|451]]

> [!note] 关键结论（本节收束）
> 原文：*"If we organize our work properly, after compaction we can find ourselves with a much more shrunken dynamic section, while the static and stable section can generally remain intact and cached for more and more steps."*
> 换句话说：**压缩不是为了省 token（虽然确实省了），而是为了让缓存能一直长大。**

##### Code Agents for Software Engineering（p526）

> [!abstract] 本节主线
> **换一个用户，智能体的性质就完全变了**（原文：*"take on a completely different nature"*）。
> 三条线索：① 从 **autocomplete** 到 **repo 级改动**的形态演化（p526–527）；② [[SWE-bench]] 把「修一个 GitHub issue」变成可客观评分的任务（p529）；③ **[[规划]]** 成为这类系统的关键组件（p529–531）。

**形态演化：IDE 内的三级台阶（p526–527）**

1. **Autocompletion（自动补全）** —— 大多数开发者第一次接触代码智能体就是在 **IDE / code editor** 里。
   用法：写文档、或**先写好函数签名**再让模型生成初稿（*"a first draft of a function if we write the function signature first"*）。
2. **跨多处的编辑** —— 解决 autocomplete 单独做不到的问题（需要在**多个位置**改代码）。
3. **仓库级任务** —— 需要 [[软件工程技能]]，见下表。

> [!warning] 易错点：为什么早期系统需要「重脚手架」
> 原文给出的原因不是模型笨，而是**这类任务在训练数据里代表性不足**（*"a different nature that's not as well represented in their training data"*）。
> 于是早期系统用**大量外部脚手架**（heavy external scaffolding）来补偿。

**实例：SWE-agent 的 Agent-Computer Interface（ACI，p527）**

- 原文 **SWE-agent** 引入了一个**专门设计的 [[Agent-Computer Interface]]**。
- 本质：一组**受约束的命令集**，目的是让仓库对**一个自己还不能可靠导航的模型**变得可导航。
- **对比**：更新的智能体**远不需要这种手把手**（handholding），因为驱动它们的模型**直接在 tool use、multi-step trajectories、software engineering tasks 上训练过**（见 p541 之后）。

> [!note] 关键结论：这是全书最有迁移价值的一条对比
> | | 早期（SWE-agent） | 当下 |
> |---|---|---|
> | 模型能力 | 不会用工具、不会多步 | 在工具使用/多步/软工任务上**训练过** |
> | 系统补偿 | 重型外部脚手架 + 定制 ACI | 轻脚手架 |
> | 启示 | **脚手架是模型能力的函数**——模型升级后，脚手架应当被删掉，而不是继续挂着 |

**从「写函数」到「改仓库」需要的 [[软件工程技能]]（p527）**

| 技能 | 具体是什么 |
|---|---|
| **environment management** | 环境管理 |
| **unit testing** | 单元测试 |
| **debugging and troubleshooting** | 调试与排错 |
| **reproduce bugs / investigate causes** | **复现 bug 并调查成因** |
| **reading the right places** | 读到仓库**足够多的正确位置**，理解程序的**意图（intention）与流程（flow）** |

> [!info] 建议复习原书图表：第 529 页 - 图 10-14
> 一句话概括：代码问题的**性质与范围**从「单个 LeetCode 式题目」演化到「需要 plan-and-code 循环的正规软件工程任务」。
> 核心结论是：**难度跃迁不在"代码写得好不好"，而在"能不能自己找到该改哪儿、并证明改对了"**。

###### SWE-bench: code problems at the level of a GitHub issue（p529）

> [!note] 考点定义
> **[[SWE-bench]]** 是**第一个被广泛采用的代码智能体基准**（Jimenez, Carlos E. et al. 2023, arXiv:2310.06770）。

**任务构成（一张表记全）**

| 要素 | 内容 |
|---|---|
| 数据规模 | **数百个**软件工程 issue |
| 数据来源 | 开源仓库中收集 + **用户真实报告的 issue** |
| 每个样例 | **一个 GitHub issue** + **仓库在某个时间点的快照**（snapshot at a specific point in time） |
| 任务 | 智能体**解决该 issue** |
| 判定 | 通过一组**测试套件（test suites）**验证修复正确性 |

**为什么它能火起来（三个理由，必背）**

1. **它测的是真的东西** —— issue 来自**真实的开源项目**。
2. **自带仓库自己的测试套件** —— 修复可以被**跑测试客观判定**，而不是靠人主观打分。
3. **留出大量上升空间** —— **早期系统只解决了很小一部分 issue**（原文未给出具体百分比）。

> [!note] 核心结论：又是「可验证性」
> 原文把第 501 页那条性质在这里回收了一遍：
> **正是"可验证性"（the same property that makes code a tractable target for LLMs in the first place）+ 早期得分低带来的 headroom**，
> 让 SWE-bench 变成了**各大实验室互相较劲的那个数字**。
> 索引 `verifiability → Code Agents and Code LLMs`（p581）与 `SWE-bench → Coding and Software Engineering, SWE-bench...`（p577）正是这两条主线的交汇。

> [!warning] 语料缺口（不编造）：本部分没有给出 SWE-bench 的具体分数
> p501–584 的语料中**没有出现任何 SWE-bench 数值得分**（既没有 resolved % 也没有排行榜分数），
> 也**没有出现 [[HumanEval]] / [[MBPP]] / BigCodeBench / LiveCodeBench 这几个常见代码评测集**——
> 全书对代码能力评测的处理是：**用 SWE-bench 代表"仓库级"，用 [[CoIR]] 代表"代码检索级"**，其余评测体系在第7章（Public Benchmarks and Leaderboards / Reading Benchmark Scores Critically）讨论。
> **复习时不要凭外部记忆往这本笔记里补分数**：本笔记只记录原书给了什么。索引页另可见 `SWE-bench Verified → Public Benchmarks and Leaderboards`（p577）。

###### Planning for software engineering agents（p529）

> [!note] 为什么规划在这里变成**关键组件**
> 因为智能体 tackling 的是**更大规模的问题**，往往需要**多步**。
> 于是规划从"锦上添花"升级为"系统骨架"。

**规划的两项职责（不是"先写个计划就完事"）**

1. 写出**带具体步骤的详细计划**（a detailed plan with concrete steps）。
2. **不断回到计划**——随着对任务了解更多，**更新状态（status），甚至更新整个计划（the entire plan）**。

> [!info] 建议复习原书图表：第 530 页 - 图 10-15
> 一句话概括：代码智能体**分析 bug 报告**，生成一份**可供人审阅的代码库修改计划**。
> 核心结论是：**计划是给用户看的产物，不只是给模型看的内部状态**——所以 UI 把它做成了独立元素。

![[Pasted image 20261024003930.png|574]]

> [!tip] UI 设计考点
> 代码智能体的 UI 开始把 **plan 与 to-do-list items 显示为独立元素**（distinct elements），让用户能持续跟踪。
> 这与第6章"把中间状态暴露给人类"是同一条原则。

**架构选择：规划要不要单独拆一个智能体（p530）**

| 方案 | 做法 |
|---|---|
| **多智能体** | 「写计划」与「执行各步骤」交给**两个不同 prompt**，甚至**不同智能体**：专门的 **planning agent** + 若干 **code agents** 分担步骤 |
| **单智能体** | 不拆分，但 **plan 仍是解决任务最重要的组件之一** |

**给规划配资源的两条建议（p530）**

- 因为它重要，**把规划分配给当前可用的最强模型**；
- 并让它**为这个任务思考足够长的时间**（think on it for a reasonable amount of time for the task）。

> [!warning] 反直觉考点：不要假设"计划阶段方案已经清清楚楚"（p530–531）
> 设计 planning prompt / agent 时必须记住：**有些任务需要先调查才知道怎么解**。
> **软件任务尤其如此**——往往需要：
> - **exploration / research phases**（探索与研究阶段），或
> - **向用户追问澄清**（asking the user for clarification or more information）。
>
> 所以：**不要在规划时就假定解法 crystal clear**。计划里**必须包含探索与调查步骤**，并**根据这些步骤的发现保留灵活性**。
> 这与第6章"规划 ≠ 一次性分解"完全一致：计划是**可修订的产物**。

##### Task-Specific Workflows（p531）

> [!abstract] 本节立场（全章最容易被忽略的一节）
> **能用[[静态工作流]]（static workflow）解决的问题，就不要上智能体。**
> 静态工作流 = **事先排好的一组固定步骤**，而不是让模型每一轮自己决定做什么。
> 原文的态度很明确：*a proficient agent developer keeps other tools within reach and picks the one that fits the problem, **rather than shoehorning an agent into every job***。

> [!warning] 常见误解纠正
> ❌ "智能体 = 更高级，所以所有任务都该用智能体。"
> ✅ 大量日常任务**简单到用智能体属于杀鸡用牛刀**（overkill）。
> 判断标准不是"任务重不重要"，而是**"路径是否已知、是否可枚举"**：路径已知 → 静态工作流；路径未知、要探索 → 智能体。

###### Agentless（p531）

> [!note] 为什么它值得单独记
> **[[Agentless]]** 的意义在于：它**用极简的三阶段流程，打平了智能体方案**（*"compete with agentic approaches via a simple three-phase process"*，Xia, Chunqiu Steven et al. 2024, arXiv:2407.01489）。
> 也就是说：**"没有智能体"本身是一种有竞争力的架构选择。**

> [!info] 建议复习原书图表：第 532 页 - 图 10-16
> 一句话概括：Agentless 用**三个固定阶段**解决一个 issue —— **localize 相关代码 → 生成多个候选 patch → 用生成的单元测试挑出最好的**。
> 核心结论是：**把"自主决策"换成"检索 + 多样本 + 用测试排序"，可靠性反而更高**。


![[Pasted image 20261024004109.png|448]]

**三阶段拆解（p532–533）**

| 阶段 | 英文 | 做什么 | 对应什么已知机制 |
|---|---|---|---|
| ① **定位** | localization | **搜索**仓库中与 issue 相关的**所有代码片段** | 与 **[[RAG]]** 同源：先检索（原文原话 *"works much like a Retrieval-Augmented Generation (RAG) system"*） |
| ② **修复** | repair | 把 **snippets + issue** 交给 coding LLM，**生成候选解**；**采样多个解**（temperature 设到允许合理多样性），获得**多次尝试**的机会 | [[采样]]多样性 |
| ③ **排序** | ranking | 让 LLM **针对该 bug 生成一组单元测试**，用这些测试对候选解**排序并挑选最优** | 用测试当**排序信号** |

> [!warning] 高频考点：生成的测试**不是**"通过/不通过"的门槛（p533）
> 因为这些单元测试**本身是生成的，我们对它的质量并不完全有信心**，
> 所以被选中的解**不需要通过全部测试**——它只需要**比别的候选通过的更多**。
> **测试在这里是 ranking signal（排序信号），不是 pass/fail signal（及格线）。**

> [!note] 两个「把概率性化为优势」的高级技巧（原文明确要求记住）
> 1. **采样多个解**：在允许一定多样性的 temperature 下采样多个可能解；
> 2. **用生成的单元测试当排序信号**，而不是当通过/失败信号。
>
> 原文评价：*"These are powerful ideas that belong to the agent builder's toolkit."*
> 迁移价值极高——**任何可自动打分但未满分可信的验证器，都可以当排序器用**，不必当守门员。

###### TinyAgent with code tools（p533）

> [!tip] 本节定位
> 到这里，本章的三条线索（**工具 / 上下文 / 软工流程**）被合到一起，用一个**自己写的代码智能体**落地。
> 这是全书 [[TinyAgent]] 的最终形态：**第2章 LLM + 第4章 Memory + 第5章 Tools + 第6章 ReAct + 本章 Display**。

**一、给 TinyAgent 加编码能力：两类工具（p533）**

原书认为最常见的两类：**File manipulation tools**（读/列/写文件）+ **Code interpreter**（执行它自己写的代码）。

```python
import subprocess
import sys

from pathlib import Path

def read_file(path: str) -> str:
    """Read a file's contents."""
    target = Path(path)
    if not target.exists():
        return f"Error: '{path}' not found."
    return target.read_text(encoding="utf-8")

def list_files(directory: str = ".") -> str:
    """List files in a directory."""
    target = Path(directory)
    if not target.is_dir():
        return f"Error: '{directory}' is not a directory."
    entries = sorted(target.iterdir())
    lines = [f"{p.name}/" if p.is_dir() else p.name for p in entries]
    return "\n".join(lines) or "(empty)"

def write_file(path: str, content: str) -> str:
    """Write content to a file."""
    target = Path(path)
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    return f"Written to '{path}'."

def execute_python(code: str) -> str:
    """Execute Python code and return output."""
    try:
        result = subprocess.run(
            [sys.executable, "-c", code],
            capture_output=True,
            text=True,
            timeout=30,
        )
    except subprocess.TimeoutExpired:
        return "Error: Code execution timed out (30s limit)."

    if result.returncode != 0:
        return (
            f"Exit code {result.returncode}\n"
            f"STDOUT:\n{result.stdout}\n"
            f"STDERR:\n{result.stderr}"
        ).strip()
    return result.stdout.strip() or "(no output)"
```

> [!note] 三个值得模仿的工程细节
> 1. **工具无论成功失败都返回字符串**（第5章已定），这个输出作为 **observation** 进入 messages。
> 2. `execute_python` 必须设 **`timeout=30`**（秒）并捕获 `subprocess.TimeoutExpired`——**沙箱的第一道防线是超时，不是权限**。
> 3. 失败返回里**同时带上 `returncode`、`STDOUT`、`STDERR`**：错误信息越完整，[[ReAct]] 的修正成功率越高。

**二、用 `requires_approval` 上人工批准（p534–535）**

```python
from illustrated_agents.chapters.ch5 import NativeTools

# Some tools require approval
tools = NativeTools(requires_approval=["write_file", "execute_python"])
tools.add_tool("read_file", read_file)
tools.add_tool("list_files", list_files)
tools.add_tool("write_file", write_file)
tools.add_tool("execute_python", execute_python)
```

> [!warning] 考点：默认不安全的两个工具
> `execute_python` 与 `write_file` **not safe by default**。
> 若给 TinyAgent 完全自由，它可能**损坏文件或采取危险动作**。
> 原书复用第5章的 `requires_approval`：执行前询问，回复 **`Y`（yes）/ `N`（no）**，由人判断是否安全。
> 注意这与 p512–513 的批评并不矛盾：**批准机制对开发者有效，对非技术用户几乎无效**——所以这里是"开发者自用 CLI"的场景。

**三、Display 类：给 [[ReAct]] 循环的四个阶段上色（p535–537）**

四个阶段（与前面各章一致的配色）：

```python
from illustrated_agents.chapters.ch2 import Response

BOLD = "\033[1m"
RESET = "\033[0m"
GREEN = "\033[32m"    # THOUGHT
RED = "\033[31m"      # ACTION
YELLOW = "\033[33m"   # OBSERVATION
PURPLE = "\033[35m"   # ANSWER

class Display:
    """Chat interface with styling."""

    def __call__(self, event: str, data: str | Response = None) -> None:

        # "Thinking" line
        if event == "thinking":
            print(f"  Thinking...\n{RESET}")

        # THOUGHT
        elif event == "response":
            print(f"{BOLD}{GREEN}{'▒▒ THOUGHT ▒▒':<13}{RESET}")
            print(f"{data.reasoning}{RESET}\n")

            # ANSWER
            if data.content:
                print(f"{BOLD}{PURPLE}{'▒▒ ANSWER ▒▒':<13}{RESET}")
                print(f"{data.content}{RESET}\n")

        # ACTION
        elif event == "tool_call" and data:
            tool = data.tool_call["tool"]
            kwargs = data.tool_call["kwargs"]
            print(f"{BOLD}{RED}{'▒▒ ACTION ▒▒':<13}{RESET}")
            print(f"{tool}({kwargs}){RESET}\n")

        # OBSERVATION
        elif event == "observation":
            print(f"{BOLD}{YELLOW}{'▒▒ OBSERVATION ▒▒':<13}{RESET}")
            print(f"{data}{RESET}\n")
            print(f"{'─' * 40}STEP{'─' * 40}{RESET}\n")
```

试跑一次（手工构造 `Response` 模拟智能体输出）：

```python
# Let's create a Response with a tool call and no final answer
response = Response(
    content="I executed Python.",
    reasoning="Let's execute some python!",
    tool_call= {
        "tool": "execute_python",
        "kwargs": {"code": "print('Hello World!')"}
    }
)

# Display the Response
display = Display()
display("thinking", response)
display("response", response)
display("tool_call", response)
display("observation", "Hello World!")
```

输出：

```
Thinking...

▒▒ THOUGHT ▒▒
Let's execute some python!

▒▒ ACTION ▒▒
execute_python({'code': "print('Hello World!')"})

▒▒ OBSERVATION ▒▒
Hello World!

▒▒ ANSWER ▒▒
I executed Python.
```

**四、把 Display 接进 TinyAgent（p537–539）**

```python
from illustrated_agents.chapters.ch2 import Response, Trajectory
from illustrated_agents.chapters.ch4 import Memory
from illustrated_agents.chapters.ch5 import Tools
from illustrated_agents.chapters.ch6 import ReAct

class TinyAgent:
    """A minimal, modular, and educational agent framework."""

    def __init__(
        self,
        llm: LLM,
        memory: Memory,
        tools: Tools,
        planner: ReAct,
        display: Display,
    ):
        self.llm = llm
        self.memory = memory
        self.tools = tools
        self.planner = planner
        self.display = display

        self.trajectory = Trajectory()

        # Build system prompt with all components
        system_prompt = "You are a helpful assistant.\n\n"
        system_prompt += self.planner.prompt
        system_prompt += self.tools.prompt
        self.memory.add("system", system_prompt)

    def run(self, task: str, image_data: str = None) -> str:
        """Run the agent on a task."""
        self.memory.add("user", task, image_data=image_data)
        self.trajectory.initialize(task)

        # *Autonomy* loop
        for step in range(self.planner.max_steps):
            result = self._step()
            if result is not None:
                return result

        return "Max steps reached without completion."

    def _step(self) -> str | None:
        """Perform a single step."""
        # THOUGHT: Generate response and add to memory
        self.display("thinking")
        response = self.llm.generate(
            self.memory.get_messages(), tools=self.tools.schemas
        )
        self.memory.add(
            "assistant", response.content, tool_call=response.tool_call
        )
        self.display("response", response)

        # Tool parsing
        response = self.planner.parse(response)
        response = self.tools.parse(response)

        # ANSWER: Stopping mechanism
        if self.tools.is_done(response):
            self.trajectory.add(response)
            return response.content

        return self._execute_action(response)

    def _execute_action(self, response: Response) -> None:
        """Execute a tool action."""

        # ACTION: execute tools
        self.display("tool_call", response)
        result = self.tools.execute(response)

        # OBSERVATION: add tool results to memory and display
        role, observation = self.tools.observation(result)
        self.memory.add(role, observation)
        self.trajectory.add(response, observation)
        self.display("observation", observation)

        return None
```

> [!note] 集成方式极简：只在想观测的地方加 `self.display(...)`
> 四个插入点：`"thinking"`（循环开始）、`"response"`（THOUGHT/ANSWER）、`"tool_call"`（ACTION）、`"observation"`（OBSERVATION）。
> 这印证了全书的 [[TinyAgent]] 设计哲学：**可观测性是外挂的，不是侵入业务逻辑的**。

**五、初始化与 CLI（p538–539）**

```python
from illustrated_agents.chapters.ch2 import LLM
from illustrated_agents.chapters.ch6 import NativeReAct

# Gemma 4 E4B (with native thinking and tool calling)
llm = LLM(model="gemma4:e4b", think=True)

# Coding Agent
agent = TinyAgent(
    llm=llm,
    tools=tools,
    memory=Memory(),
    planner=NativeReAct(),
    display=display
)
```

```python
NAME = """
██████ ██ ███  ██ ██  ██   ▄████▄  ▄████  ██████ ███  ██ ██████
  ██   ██ ██ ▀▄██ ▀██▀    ██▄▄██ ██  ▄▄▄ ██▄▄   ██ ▀▄██  ██
  ██   ██ ██   ██   ██     ██  ██  ▀███▀  ██▄▄▄▄ ██   ██  ██
"""  # ANSI Compact

def main():
  import shutil

  print(f"\n{NAME}\n")

  while True:
      try:
          query = input().strip()
          print("\033[0m")
      except (KeyboardInterrupt, EOFError):
          print("\033[0m", end="")
          break
      if not query or query.lower() in ("exit", "quit"):
          break
      try:
          agent.run(query)
      except Exception as e:
          print(f"ERROR: {e}\n")

if __name__ == "__main__":
  main()
```

运行（纯 Python，无外部依赖）：

```
python .\src\illustrated_agents\chapters\ch10.py
```

> [!info] 建议复习原书图表：第 540 页 - 图 10-17
> 一句话概括：运行 TinyAgent 后，**每一步推理循环都被摊开显示**——列出当前目录文件时的 THOUGHT / ACTION / OBSERVATION。
> 核心结论是：**把循环可视化，是理解智能体"内部到底发生了什么"的最快途径**；原文建议你亲自跑一遍，看它**在哪闪光、在哪拉胯**。

**WHAT WE BUILT（p541 的最终文件结构）**

```
TinyAgent/
├── agent.py ← Updated (Add the Display to your TinyAgent)
├── cli.py  ← New (Use the new TinyAgent with Display in the CLI)
├── display.py  ← New (Added a Display to visualize ReAct loops)
├── evaluator.py
├── llm.py
├── memory.py
├── planning.py
├── toolbox.py ← Updated (Added various coding tools)
├── tools.py
└── trajectory.py
```

> [!note] 关键结论：模型是最大的杠杆（p541）
> 原文：*"the biggest lever on your agent's behavior is the model behind it."*
> 小模型（4B）不够用就换更大的，或换**专门为这类工作训练过的模型**。
> 举例：**North Mini Code**（Cohere 的开源 [[MoE]] 模型，专为 agentic coding 打造）：
> - **总参数 30B，每 token 仅激活 3B**；
> - 许可 **Apache 2.0**；
> - 比 Gemma 更吃硬件，但**专为 code-focused、multi-step、tool-using 的工作而生**。
>
> 原书脚注 6 披露：**合著者 Jay 是构建 North Mini Code 的核心团队成员**（*Coauthor Jay was a member of the core team that built North Mini Code*）——读到这类推荐时要意识到其中的利益关系。

> [!warning] 原文缺少本节收尾句
> p539–540 在 "Congratulations! You have created a coding agent in the CLI entirely from scratch and in pure Python!" 之后，
> 直接以 WHAT WE BUILT 目录树进入 p541，中间**没有**对 TinyAgent with code tools 这一小节的总结段落。
> **按原文照录，不替它补结语。**

#### Building Code LLMs（p541）

> [!abstract] 本节主线：从智能体下沉到模型
> **代码智能体的质量，在很大程度上被驱动它的模型质量所限制**（*"limited, in large part, by the quality of the model powering it"*）。
> 而且模型不能只会写代码，还要：① **coding 高性能**；② **会用工具（tool use）**；③ **能做 agentic 软件工程任务**。
> 本节按训练流程展开（图 10-18）：**language modeling → SFT → RL**。

> [!info] 建议复习原书图表：第 541 页 - 图 10-18
> 一句话概括：**代码智能体的训练三阶段**——语言建模、[[监督微调]]（SFT）、强化学习。
> 核心结论是：**与通用 LLM 的差别不在"有没有这三步"，而在每一步喂进去的[[代码数据]]配比完全不同**。

![[Pasted image 20261024004300.png]]
##### The data（p542）

**① Data composition：代码占比是硬指标（p542）**

| 对比项 | 通用 LLM | [[代码大模型]] |
|---|---|---|
| 预训练代码占比 | 低 | **Qwen3 Coder：预训练 7.5 万亿（trillion）tokens，其中 70% 是代码** |

> [!note] 必背数字
> **Qwen3 Coder = 7.5T tokens 预训练，代码占 70%。**
> 这是本节能背下来的最硬的一个数，用来支撑"代码模型 ≠ 通用模型 + 一点代码"。

**② Coding task data：训练数据要**长得像**模型实际会遇到的东西（p542）**

| 数据类型 | 定义（原文举例） |
|---|---|
| **Tool-use data** | 模型**调用工具并使用结果**的轨迹，例如：跑 `grep` 定位一个函数，**然后基于找到的东西行动** |
| **Multi-step data** | 跨越**多个 turn** 的任务，例如：**复现 bug → 编辑文件 → 跑测试 → 读失败信息 → 再次打补丁** |
| **Unit-test data** | **代码 + 验证它的测试**配对，例如：一个函数 +  exercising 它的 `pytest` 用例 |
| **Software engineering tasks** | **仓库级 issue + 解决它的改动**，例如：一个 GitHub issue 配**关闭它的 diff** |

> [!info] 建议复习原书图表：第 543 页 - 图 10-19
> 一句话概括：训练代码智能体的**每一阶段分别用到哪些类型的代码数据集**。
> 核心结论是：**"tool-use / multi-step / unit-test / SWE-task"这四类数据是为了让模型匹配"上线后会看到的输入分布"，不是为了让模型多背代码。**

![[Pasted image 20261024004359.png|421]]

> [!warning] 一张表对应前面四节：数据形态 ← 产品形态
> | 训练数据类型 | 对应本章前面哪一节 |
> |---|---|
> | Tool-use data | `Code Tools`（p506）的 SQL / grep / 文件工具轨迹 |
> | Multi-step data | `Code Agents to Serve Non-Coders`（p504）的取数→绘图→排错 |
> | Unit-test data | `Agentless`（p531）用生成的测试排序候选 patch |
> | SWE-task data | `SWE-bench`（p529）的 issue + 关闭它的 diff |
>
> **记法**：这一节是前面所有工程设计的"数据侧镜像"。

**③ 除了代码数据，还要哪些能力（p543）——同样重要**

- **reasoning**（推理）
- **multi-step tool calling**（多步工具调用）
- **long-context**（长上下文）
- **planning**（规划）
- 以及展示**良好软件工程实践**的轨迹：如何复现 issue、如何使用编码工具与常用库等。

##### Reinforcement learning（p542）

| 时期 | 方法 | 作用 |
|---|---|---|
| 过去 | **[[RLHF]]**（Reinforcement Learning from Human Feedback） | 用来**打磨（polish）模型行为** |
| 现在 | **[[RLVR]]**（Reinforcement Learning with Verifiable Rewards，**大规模**） | 已成为训练流程的一个**主要组成部分**；机制见第2章 |

> [!note] 全章闭环（最重要的一句话）
> 第 501 页说「代码可以跑一遍验证对错」，第 542 页把这句话变成了**训练信号**：
> **代码可由运行验证 → 可验证奖励 → 大规模 RLVR**。
> 原文在 Summary（p546–547）里明确回收了这一点：*"how reinforcement learning with verifiable rewards turns the chapter's opening observation, that code can be checked by running it, into a training signal."*

##### BOOTSTRAPPING INTELLIGENCE: THE SYNTHETIC DATA FEEDBACK LOOP（p544）

> [!note] 核心事实（原文称为"业界外很多人不知道的关键拐点"）
> **大约在 2024 年，LLM 本身就成为了下一代 LLM 训练数据的主要来源。**

**证据链（三代接力，必背）**

| 代际 | 谁生成了谁的数据 |
|---|---|
| **Llama** | **Llama 3.1 的后训练数据，相当一部分实际由 Llama 3 生成** |
| **Qwen** | **Qwen2.5-Math 与 Qwen2.5-Coder** 两者都是生成 **Qwen3 与 Qwen3-Coder** 训练数据的关键 |
| **DeepSeek** | 大量**长推理链（long chains of priceless reasoning traces）** 由 **DeepSeek-R1-Zero** 生成（见第3章） |

> [!info] 建议复习原书图表：第 545 页 - 图 10-21
> 一句话概括：**合成数据生成配方**——用现有模型产出数据，同时喂给 **pre-training 与 post-training**，覆盖 code、reasoning、multi-step tool use 等类别。
> 核心结论是：**每一代模型越来越是在训练下一代模型**，这是一条自我加速的[[合成数据]]反馈回路。

**想动手看管线，原书推荐的开源项目（p545）**

- **NVIDIA Nemotron 3 Nano** 与 **Nemotron 2 Nano**
- AI21：*"Scaling Text-Rich Image Understanding via Code-Guided Synthetic Multimodal Data Generation"*（GitHub）
- *"OmniSQL - Synthesizing High-quality Text-to-SQL Data at Scale"*（带脚本）

> [!info] 建议复习原书图表：第 544 页 - 图 10-20
> 一句话概括：**GLM-5 的完整训练管线**——各阶段的 token 量与上下文长度。
> 核心结论是：**做一个有竞争力的前沿模型，数据量级是"28 万亿 token 预训练 + 200K 上下文中训"这个数量级**，不是小团队能随手复现的。

**GLM-5 管线逐段拆解（p544）**

| 阶段 | 内容 |
|---|---|
| **Pre-training** | 约 **28 万亿（trillion）tokens** |
| **Mid-training** | 用**长代码与智能体数据**把上下文**扩展到 200K** |
| **SFT** | 监督微调 |
| **RL** | **拆成 reasoning / agentic / general 三段**分别做 |
| **Distillation** | **最后一步蒸馏** |

> [!warning] 语料缺口（不编造）：本节没有出现 [[HumanEval]] / [[MBPP]] / BigCodeBench / LiveCodeBench
> 任务清单里常列的这四个**代码评测集**在 p541–547 的原文中**一次都没出现**，也没有任何具体分数。
> 原书对「怎么衡量代码模型」的处理是：
> - **软件工程层**：[[SWE-bench]]（p529，同样**未给分数**，只说"早期系统只解决很小一部分"）；
> - **代码检索层**：[[CoIR]]（p515，有 leaderboard）；
> - **通用评测方法论**（pass^k、benchmark saturation、data contamination 等）在第7章。
>
> 索引也印证了这一点：`SWE-bench → Coding and Software Engineering`（p577）、`SWE-bench Verified → Public Benchmarks and Leaderboards`（p577）、`Code Information Retrieval Benchmark (CoIR) → Code search`（p553），**均无 HumanEval / MBPP / BigCodeBench / LiveCodeBench 条目**。
> 本笔记**只记录原书给了什么**；如果你要复习这四个榜单的分数，请另立笔记，不要混入本页。

#### Summary（p546）

> [!abstract] 第10章总结（原文逐段重构）
> 1. **代码智能体是最有影响力的一类 AI 智能体**。它把"基础 LLM 代码生成"扩展成**多步问题解决**：写代码 → 执行 → 调试失败 → 迭代，直到更大的任务完成。
> 2. **受益者是一般用户，不只是软件开发者**——开篇的**数据分析例子**里，非程序员**从头到尾不必看到代码**。
> 3. **工具与环境设计空间**：文件操作工具、[[执行沙箱]]化的 code interpreter、**专用虚拟机上的命令行访问**，以及各自的安全权衡与**[[最小权限原则]]**；此外还有**与 GUI 交互的 computer-use 工具**、**超越文本匹配的代码检索**、**连接组织数据库的 SQL 工具**。
> 4. **[[上下文管理]]**：软件工程智能体用 **prompt caching / 仓库地图 / 上下文压缩**让长轨迹"付得起"。
> 5. **用户换成软件工程师时会变什么**：[[SWE-bench]] 把任务框定为"**解决一个真实 GitHub issue 直到它的测试通过**"；**规划、记忆、以及 [[Agentless]] 之类的任务特定工作流**来解决它——**有时根本不需要完整智能体**。
> 6. **动手**：把前面的线索合起来，给 TinyAgent 加上文件与代码执行工具 + 终端界面，亲眼看到 **THOUGHT / ACTION / OBSERVATION** 循环跑起来。
> 7. **下沉到模型**：[[代码大模型]] 如何跨 **pre-training / SFT / RL** 构建；为什么它比通用模型需要**多得多的 code、tool-use、软件工程数据**；以及 **[[RLVR]] 如何把"代码跑一遍就能验证"这条开篇观察变成训练信号**。
> 8. **收尾**：[[合成数据]]反馈回路——**每一代模型越来越是在训练下一代**。

**本章注释（原文脚注，p546–547）**

| 编号 | 文献 |
|---|---|
| 1 | Li, Xiangyang et al. 2024. *CoIR: A Comprehensive Benchmark for Code Information Retrieval Models*, arXiv:2407.02883 |
| 2 | Ji, Yichao. "Peak." 2025. *Context Engineering for AI Agents: Lessons from Building Manus*, https://oreil.ly/fbw-y |
| 3 | Ehrlich, Ryan et al. 2025. *CodeMonkeys: Scaling Test-Time Compute for Software Engineering*, arXiv:2501.14723 |
| 4 | Jimenez, Carlos E. et al. 2023. *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*, arXiv:2310.06770 |
| 5 | Xia, Chunqiu Steven et al. 2024. *Agentless: Demystifying LLM-based Software Engineering Agents*, arXiv:2407.01489 |
| 6 | Coauthor Jay was a member of the core team that built North Mini Code |
| 7 | Source: GLM-5 technical report (Zhipu AI et al. 2026) |

> [!tip] 复习定位（第10章）
> 本章是**全书的集成章**：把 [[大语言模型]]（第2–3章）、[[记忆]]（第4章）、[[工具调用]]（第5章）、[[规划]]/[[反思]]（第6章）、[[多智能体系统]]（第8章）、[[评测]]（第7、9章）组合成一个真实产品形态。
> 若只能复习一个动手项：跑一遍 `python .\src\illustrated_agents\chapters\ch10.py`，观察四色 ReAct 循环。

#### 复习检查清单：第10章

> [!question] 自测（合上书能答出来才算过关）

- [ ] 1. 原文给出代码是 LLM 关键投资方向的两条理由是什么？
- [ ] 2. 本章反复出现的关键词 **verifiability（可验证性）** 在 p501 与 p542 分别扮演什么角色？
- [ ] 3. 图 10-1 把代码智能体的受众分成哪几类？「只要非代码产出的人」与「vibe coders」的差别是什么？
- [ ] 4. 图 10-2 的三级跃迁是什么？判断第 2 级与第 1 级的分水岭是哪个组件？
- [ ] 5. "代码智能体 ≠ 会写代码的 LLM" 的三点差别是什么？
- [ ] 6. 让智能体画一张图，数据获取按来源分哪三种场景（A/B/C）？各自需要什么工具、智能体要写什么代码？
- [ ] 7. A→B→C 难度递增的本质是什么？（提示：不是模型聪不聪明）
- [ ] 8. 为什么「把报错丢回给模型」只能算通用兜底而不能算产品级容错？
- [ ] 9. 文件操作工具为什么要**拆成互相独立的多个工具**？「读片段」工具（sed/head/tail）存在的理由是什么？
- [ ] 10. 代码解释器沙箱的四个设计属性是什么？「ephemeral」的两层含义分别是什么？
- [ ] 11. 原文说"Every such restriction trades convenience for security"——这句话与哪条原则同源？
- [ ] 12. 托管沙箱服务举了哪四个？自建方案举了哪两个？各自适用条件？
- [ ] 13. 什么时候**必须**给命令行权限？举出原文的两种情境。
- [ ] 14. 原文要求把代码智能体的执行环境当什么来对待？（原文措辞）
- [ ] 15. RedCode（2024）、SandboxEval（2025）、OpenClaw 分析（2026）三者的结论分别是什么？OpenClaw 的攻击成功率数字是多少？
- [ ] 16. 为什么 IDE 里「逐条命令人工批准」对非技术用户几乎无效？真正的保障措施是什么？
- [ ] 17. computer use 工具与命令行工具的差别是什么？什么场景下非它不可？
- [ ] 18. 代码检索的三条升级路径是什么？ast-grep 相比 grep 的优势是什么？
- [ ] 19. CoIR 是什么？它的全称与 arXiv 编号？
- [ ] 20. SQL 智能体的上下文管理对应数据库研究里的哪个概念？「outerwear vs jackets/blazers/coats」这个例子说明了什么？
- [ ] 21. "Arming Data Agents with Tribal Knowledge"（2026）的核心思路是什么？它与手工构建语义层的差别？
- [ ] 22. 缓存优化的三种叫法是什么？它在第几章首次引入？
- [ ] 23. 缓存生效的两个硬性条件是什么？为什么"在 system prompt 里插时间戳"会击穿缓存？
- [ ] 24. 图 10-11 说明到第几次 LLM 调用（step 几）时整个历史可从缓存读出？
- [ ] 25. 仓库地图的三种生成方法是什么？各自成本与适用场景？
- [ ] 26. Aider 式 repo map 用 AST 抽取了什么作为摘要？之后又做了哪一步过滤？
- [ ] 27. CodeMonkeys 敢让 LLM 读遍全仓库的每个文件，它的论证（amortization）是什么？那个「约 15%」的前提条件是什么？
- [ ] 28. 上下文压缩时，代码智能体的摘要必须保留哪四类信息？
- [ ] 29. 图 10-13 把轨迹切成哪三段？压缩发生在哪一段？为什么压缩与缓存是互补而非二选一？
- [ ] 30. 为什么说早期代码智能体需要「重脚手架」？SWE-agent 的 Agent-Computer Interface（ACI）是什么？
- [ ] 31. 从「写函数」到「改仓库」需要哪五项软件工程技能？
- [ ] 32. SWE-bench 的每个样例由什么组成？判定方式是什么？
- [ ] 33. SWE-bench 为什么能火起来？请给出原文的三个理由。
- [ ] 34. 规划对软件工程智能体有哪两项职责？为什么 UI 要把 plan 做成独立元素？
- [ ] 35. 为什么不该假设「规划时解法已经清清楚楚」？计划里必须包含什么？
- [ ] 36. 静态工作流与智能体的根本差别是什么？原文对"所有任务都上智能体"的态度是什么？
- [ ] 37. Agentless 的三阶段分别叫什么、各做什么？
- [ ] 38. Agentless 为什么说"像 RAG"？
- [ ] 39. Agentless 里生成的单元测试是「及格线」还是「排序信号」？被选中的解需要全部通过吗？
- [ ] 40. 原文的「两个把概率性化为优势的技巧」是什么？
- [ ] 41. TinyAgent 的代码工具里，`execute_python` 的超时是多少秒？失败时返回哪三段信息？
- [ ] 42. 哪两个工具被标记为 not safe by default？用什么参数挂人工批准？
- [ ] 43. Display 类给 THOUGHT / ACTION / OBSERVATION / ANSWER 分别配了什么 ANSI 颜色码？
- [ ] 44. 运行第10章 CLI 的确切命令是什么？
- [ ] 45. North Mini Code 的总参数与每 token 激活参数各是多少？许可协议是什么？原文披露了什么利益关系？
- [ ] 46. [[代码大模型]] 训练的三大阶段是什么？相比通用 LLM，差别最大的两块是什么？
- [ ] 47. Qwen3 Coder 预训练 token 数与代码占比分别是多少？
- [ ] 48. 四种 coding task data 类型分别是什么？各举原文给的例子。
- [ ] 49. 除了代码数据，原文点名了哪四项同等重要的能力？
- [ ] 50. RLHF 与 RLVR 在代码大模型训练里的角色差别是什么？
- [ ] 51. 「合成数据反馈回路」的三代接力证据链是什么（Llama / Qwen / DeepSeek）？
- [ ] 52. GLM-5 管线的五个阶段与关键数字（28T tokens、200K 上下文）是什么？
- [ ] 53. 本章是否给出了 SWE-bench 的具体分数？是否提到了 HumanEval / MBPP / BigCodeBench / LiveCodeBench？（正确答案：都没有——这是本笔记明确标注的语料缺口）

## Afterword（p548）

> [!abstract] 全书最后一段：用「礼物」而非「交易」收尾
> 原文第一句就定了调：***"You bought this book. That was the last transaction in it. Everything else inside arrived as a gift."***
> **买书是唯一一笔交易；书里其余的一切都是礼物。**

**三层递进（p548）**

| 层 | 要点 |
|---|---|
| ① 来源 | 书里的方法、思维习惯、让智能体不跑偏的小技巧——**作者几乎没有发明任何一样**（*"we invented almost none of them"*）。它们是**手递手**传来的：有人琢磨明白了，然后**没有藏起来，而是写下来、放出去**。 |
| ② 代价 | *"Most of them we never paid. Most we could not have."* —— 大多数没付过钱，**大多数也根本付不起**。 |
| ③ 义务 | 引植物学家 **Robin Wall Kimmerer** 的区分：**交易是平的**（你付钱、你收货、账合上、谁也不欠）；**礼物是不平的，而且永不结账**——它只要求一件事：**让它继续流动**。 |

> [!warning] 最关键的一句（易被忽略的反直觉表达）
> *"Held still, hoarded or buried, it stops being a gift and begins to rot."*
> **被攥住、被囤积、被埋起来的礼物，就不再是礼物，而开始腐烂。**
> 对照本笔记：如果这些知识点只被"收藏"而没有被用、没有被再讲出去，按作者的标准它就已经在腐烂了。

**收尾的祝愿（原文三层，逐句对应）**

1. *"This is not an exchange we are closing. It's a gift we're handing on, and it travels with you now, out to people and places you'll never see. **You answer for what it does there.**"*
2. *"So we hope you build well. We hope what you make **outlasts this book and our names**, reaches someone we'll never meet, and is good to them. We hope you become **one of the people the rest of us are quietly counting on**."*
3. *"And then, the way a gift does, it keeps going."*

> [!tip] 复习建议
> 这段没有技术考点，但它是**全书的价值声明**：智能体是"人们想明白后写下来、放出去"的产物链的最新一环。
> 与第10章结尾的「合成数据反馈回路」放在一起读，会发现**知识的传递与数据的传递在作者眼里是同一件事**。

## Index（p549）

> [!abstract] 索引结构说明（p549–582，共 34 页）
> 原书索引是**纯「词条 → 指向位置」的对照表**。本笔记**不逐条展开**（全书词条以千计），只给出**结构说明 + 关键术语抽样 32 条**。

**四条结构规则（从抽取结果反推）**

| 规则 | 形式 | 例子 |
|---|---|---|
| ① 多位置列举 | 同一词条后跟**逗号分隔的多个指向** | `agent scaffolding, The TinyAgent, Reading Benchmark Scores Critically, Code Agents for Software Engineering` |
| ② 区间表示法 | 用 **`-`** 连接起止小节，表示**连续覆盖** | `code LLMs, Building Code LLMs-Building Code LLMs` |
| ③ 交叉引用 | **`(see X)`** 指向正式条目；**`(see also X)`** 指向相关条目 | `MCP (see Model Context Protocol)`；`sandbox, ... (see also code interpreter)` |
| ④ 缩进子词条 | 缩进行是上一级词条的细分 | `code LLMs` → `multi-step data` / `software engineering task data` / `tool-use data` / `unit-test data` |

> [!warning] 重要说明：语料中的索引是「词条 → 小节名」，**不是**「词条 → 页码」
> 抽取出的 p549–582 文本里，每个词条后面跟的是**章节/小节标题名**（如 `Code interpreter sandbox environment`、`Context Management`），而不是印刷版常见的页码数字。
> 因此下表的「索引页」列给出的是**该词条在索引中出现的 PDF 页码**（p549–582 之间），「指向位置」列照录语料中的小节名。
> **不替原文反推页码**——若需精确页码请查原书纸质索引。

**关键术语抽样 32 条**

| # | 词条 | 索引页 | 指向位置（小节名） |
|---|---|---|---|
| 1 | abstract syntax tree (AST) | p549 | Code search |
| 2 | agent scaffolding | p549 | The TinyAgent, Reading Benchmark Scores Critically, Code Agents for Software Engineering |
| 3 | Agent-Computer Interface | p550 | Code Agents for Software Engineering |
| 4 | Agentless | p550 | Agentless |
| 5 | agentic RAG | p550 | Agentic Retrieval-Augmented Generation - Search-o1 |
| 6 | ast-grep | p551 | Code search |
| 7 | code agents | p553 | The Coding Agent, Code Agents and Code LLMs - TinyAgent with code tools |
| 8 | code LLMs | p553 | Building Code LLMs |
| 9 | Code Information Retrieval Benchmark (CoIR) | p553 | Code search |
| 10 | code interpreter | p553 | Code interpreter sandbox environment |
| 11 | code tools | p554 | Code Tools - SQL tool |
| 12 | CodeMonkeys | p554 | The repository map |
| 13 | context management | p555 | Context Management - Context compaction |
| 14 | context compaction | p555 | Context compaction |
| 15 | context engineering | p555 | Memory, Context Engineering - Context As the Specification |
| 16 | context rot | p555 | Context Engineering |
| 17 | execution environment | p558 | Users and Builders of Code Agents and Large Language Models |
| 18 | evaluation | p558 | Evaluating agents, Evaluating Agents - Summary |
| 19 | Gitingest | p560 | The repository map |
| 20 | GLM-5 | p560 | Building Code LLMs |
| 21 | hallucinations | p560 | Responsible agent development and usage, Retrieval-Augmented Generation |
| 22 | human-in-the-loop | p561 | Tool Calling, TinyAgent with code tools |
| 23 | retrieval-augmented generation (RAG) | p563 | Retrieval-Augmented Generation（含 agentic / Graph / Multi-modal / vanilla 等子条目） |
| 24 | memory | p564 | Memory - Memory, Memory - Summary（含 episodic / long-term / parametric / procedural / semantic / short-term / working） |
| 25 | MCP (see Model Context Protocol) | p564 | → Model Context Protocol |
| 26 | Model Context Protocol (MCP) | p565 | Model Context Protocol - The MCP Flow（含 client / flow / host / server） |
| 27 | mixture of experts (MoE) | p565 | The Transformer block: the feed-forward neural network, Mixture of Experts |
| 28 | multi-agent system (MAS) | p566 | Multi-Agent Collaboration, The Multi-Agent System - Summary |
| 29 | multi-modal agents / MLLM | p566–567 | The Multi-Modal Agent, What Are Multi-Modal LLMs? |
| 30 | principle of least privilege | p570 | Code interpreter sandbox environment |
| 31 | prompt injection | p570 | Safety: Does It Avoid Harm?, Code interpreter sandbox environment |
| 32 | planning | p569 | Planning and reflection, Planning - Reason and Act with reinforcement learning, Planning for software engineering agents |

**续表（代码与安全相关，值得单独记）**

| # | 词条 | 索引页 | 指向位置 |
|---|---|---|---|
| 33 | RedCode | p572 | Command-line tools |
| 34 | reflection / Reflexion | p572 | Planning and reflection, Reflection - Reflexion |
| 35 | reasoning | p572 | Reasoning Large Language Models（含 efficient / hybrid / latent space / multi-modal / native / tool-integrated） |
| 36 | Reinforcement Learning from Human Feedback (RLHF) | p573 | Post-training: reinforcement learning |
| 37 | Reinforcement Learning with Verifiable Rewards (RLVR) | p573 | Post-training: reinforcement learning, **Building Code LLMs** |
| 38 | repository map | p573 | The repository map |
| 39 | safety | p574 | Evaluating agents, Safety: Does It Avoid Harm? |
| 40 | SandboxEval | p574 | Command-line tools |
| 41 | sandbox | p574 | Code interpreter sandbox environment（see also code interpreter） |
| 42 | schema linking / semantic layer | p575 | SQL tool |
| 43 | SWE-agent | p577 | Code Agents for Software Engineering |
| 44 | SWE-bench | p577 | Coding and Software Engineering, SWE-bench: code problems at the level of a GitHub issue |
| 45 | SWE-bench Verified | p577 | Public Benchmarks and Leaderboards |
| 46 | synthetic data feedback loop | p577 | Building Code LLMs |
| 47 | tool calling | p579 | Tool Calling |
| 48 | tribal knowledge | p580 | SQL tool |
| 49 | verifiability | p581 | Code Agents and Code LLMs |
| 50 | vibe coders | p581 | Users and Builders of Code Agents and Large Language Models |

> [!tip] 索引的用法（复习技巧）
> 索引最适合用来做**「反向查缺」**：挑一个术语（如 `context rot`），确认自己能否说出它在哪一章、解决什么问题。
> 本笔记给出 50 条抽样（超出 20–40 的要求），足够覆盖全书主干；**其余词条不逐条展开**。

## About the Authors（p583）

**Maarten Grootendorst**

- 职位：**Google DeepMind** 的 member of technical staff。
- 学位：**三个硕士**——组织心理学（organizational psychology）、临床心理学（clinical psychology）、数据科学（data science）。
- 风格成因：用这三个背景**把复杂机器学习概念讲给广大的受众**（原文明确点出 *"often from a psychological point of view"*）。
- 开源贡献：**BERTopic、PolyFuzz、KeyBERT** 的作者与维护者；这些包**被下载数百万次**，被全球的数据从业者与组织使用。

**Jay Alammar**

- 职位：**Cohere** 的 **director and engineering fellow**（Cohere 定位：*pioneering provider of secure AI for the enterprise*）。
- 研究内容：改进 LLM 的 **agentic 与 tool use 能力**。
- 传播：通过博客与 substack 帮**数百万研究者与工程师**在视觉上理解、使用并构建 ML 工具、概念与模型。
- 课程：在 **Deeplearning.ai** 与 **Udacity** 上合创了广受欢迎的机器学习与自然语言处理课程。

> [!note] 读第10章时要注意的作者立场
> 两位作者的日常工作**正好落在本章主题上**：Maarten 在 DeepMind，Jay 在 Cohere 做 **agentic / tool use** 研究。
> 加上原文脚注 6 自陈 **Jay 是 North Mini Code 核心团队成员**，第 538–541 页对 Cohere 模型的推荐应被理解为**带利益关系的推荐**，不是中立评测。

> [!info] 补记：Colophon（p584，原书最后一页）
> 封面动物是**普通瓶鼻海豚（common bottlenose dolphin, *Tursiops truncatus*）**：成体长 **6–13 英尺**、重 **300–1,400 磅**；群居，族群（pod）**2–15 头**，会合作围捕鱼群；平均寿命 **40–60 年**；IUCN 红色名录 **2018 年**评估为**无危（Least Concern）**。
> 封面插画 **José Marzan Jr.**；系列设计 **Edie Freedman、Ellie Volckhausen、Karen Montgomery**；封面字体 Gilroy Semibold 与 Guardian Sans，正文字体 **Adobe Minion Pro**，标题字体 Adobe Myriad Condensed，代码字体 **Dalton Maag's Ubuntu Mono**。
> **与 Afterword 呼应**：海豚是高度社会化、合作围捕的物种——正好对应全书第8章的[[多智能体系统]]主题。

---

## 相关笔记

- [[智能体]] · [[大语言模型]] · [[工具调用]] · [[MCP]] · [[上下文工程]] · [[记忆]] · [[规划]] · [[反思]]
- [[RAG]] · [[多智能体系统]] · [[多模态大模型]] · [[代码智能体]] · [[代码大模型]] · [[评测]] · [[代码评测]]

---

## 全书复习检查清单

> [!question] 自测：全书 10 章核心考点（共 30 题，合上书能答出来才算过关）
> 覆盖：1 Introduction（p15）· 2 Large Language Models（p50）· 3 Reasoning LLMs（p122）· 4 Memory（p187）· 5 Tool Usage（p239）· 6 Planning and Reflection（p297）· 7 Evaluating Agents（p347）· 8 Multi-Agent Systems（p381）· 9 Multi-Modal Understanding（p426）· 10 Code Agents and Code LLMs（p501）

**Part I —— The Anatomy of an AI Agent**

- [ ] 1. **第1章**：AI 智能体的三个组成部分是什么？`agency`（能动性）与 `autonomy`（自主性）如何区分？一个完整的 `agentic system` 包含哪些要素？
- [ ] 2. **第2章**：LLM 的三大训练阶段是什么（pre-training / post-training: SFT / post-training: RL）？tokenizer、Transformer blocks、language modeling head 各自负责什么？
- [ ] 3. **第2章**：[[采样]]阶段的温度、top-p 如何影响输出？为什么同一个 prompt 每次结果不同？这与第10章 Agentless 的「多样本」技巧是什么关系？
- [ ] 4. **第2章**：**kv-caching / prompt-caching / prefix-caching** 的机制是什么？它为什么在第10章成为软件工程智能体的关键设计约束？
- [ ] 5. **第2章**：[[RLHF]] 与 [[RLVR]] 的差别是什么？为什么「可验证奖励」在代码与数学任务上特别有效？
- [ ] 6. **第3章**：推理型 LLM 与「背答案」的差别是什么？test-time compute（推理时算力）与 train-time compute 的权衡是什么？
- [ ] 7. **第3章**：**Tool-Integrated Reasoning（TIR）** 是什么？为什么「把工具调用织进推理链」比「先想完再调工具」更强？
- [ ] 8. **第4章**：记忆的六种类型分别是什么（parametric / working / short-term / long-term / episodic / semantic / procedural）？各举一个例子。
- [ ] 9. **第4章**：短期记忆的三种压缩手段是什么？**conversation summarization** 在第10章如何被定制成代码智能体的摘要？
- [ ] 10. **第4章**：**[[上下文工程]]** 的五个动作是什么（selection / compression / ordering / tracking & storage / context as the specification）？什么是 **context rot**？
- [ ] 11. **第5章**：工具的四大要素是什么（definition / usage / calling / creation）？**native tool calling** 与提示式工具调用（ReAct 式）的差别？
- [ ] 12. **第5章**：[[MCP]] 的四个核心组件（host / client / server / flow）与典型交互流程是什么？它与 [[A2A]] 分别解决什么问题？
- [ ] 13. **第6章**：[[ReAct]] 循环的四个阶段（THOUGHT / ACTION / OBSERVATION / ANSWER）分别做什么？为什么说「错误只是另一种 observation」？
- [ ] 14. **第6章**：**explicit planning** 的三种提示策略（如 plan-and-solve、least-to-most、task decomposition）有什么共性？
- [ ] 15. **第6章**：[[反思]]机制（如 Reflexion 的 Actor / Evaluator / Self-Reflection 三个 LLM）如何工作？它的典型失败模式（local minima）是什么？
- [ ] 16. **第7章**：**capability** 与 **reliability** 的差别是什么？`pass@k` 与 `pass^k` 分别测什么、分别该在什么场景下用？
- [ ] 17. **第7章**：三类评测分别是什么（outcome / trajectory / human evaluation）？各举一个代表基准或方法。
- [ ] 18. **第7章**：**Reading Benchmark Scores Critically** 要警惕哪几件事（benchmark saturation、data contamination、prompt tuning、leaderboard illusion）？

**Part II —— Specialized Agents**

- [ ] 19. **第8章**：**homogeneous / heterogeneous** 智能体的差别？四种多智能体拓扑（centralized / decentralized / hierarchical / federated）分别长什么样？
- [ ] 20. **第8章**：多智能体系统的四条优点与四条缺点是什么？为什么原文强调「不是越多 agent 越好」？
- [ ] 21. **第8章**：**多智能体系统的[[上下文工程]]** 与单智能体有何不同（上下文隔离 / 传递 / 编排者视角）？
- [ ] 22. **第9章**：[[多模态大模型]] 的三段式结构是什么（modality encoder / connector / LLM）？connector 要解决哪四类错配？
- [ ] 23. **第9章**：三类 **connector**（projection-based / Q-Former / fusion-based）的机制与代表模型分别是什么？
- [ ] 24. **第9章**：为什么**图像适合做「枢纽模态」**（ImageBind 的涌现式对齐）？训练时用哪几组模态对？
- [ ] 25. **第10章**：为什么「代码可验证」是本章的**地基**？它如何一路贯穿到 [[RLVR]] 训练信号？
- [ ] 26. **第10章**：代码智能体的六类工具分别是什么？各自的**风险**与**何时必须用**是什么？
- [ ] 27. **第10章**：**[[上下文管理]]** 的三板斧（prompt caching / 仓库地图 / 上下文压缩）如何协同？缓存生效的两个硬性条件是什么？
- [ ] 28. **第10章**：[[SWE-bench]] 的任务构成与判定方式是什么？它为什么能成为实验室互相较劲的那个数字？
- [ ] 29. **第10章**：**[[Agentless]]** 的三阶段是什么？为什么说「生成的测试是排序信号而非及格线」？这对「什么时候不要上智能体」给出什么启示？
- [ ] 30. **第10章**：[[代码大模型]] 相比通用 LLM 的两大差别（数据配比、RLVR）是什么？**[[合成数据]]反馈回路**的三代接力证据链是什么？它对我们「如何评价基准分数」有什么警示？

> [!tip] 全书收束建议
> 全书可以用一句话串起来：**LLM（第2–3章）提供推理与生成 → 记忆与上下文工程（第4章）解决「装不下」→ 工具与协议（第5章）解决「够不着」→ 规划与反思（第6章）解决「走不直」→ 评测（第7章）解决「怎么算好」→ 多智能体（第8章）解决「一个人不够」→ 多模态（第9章）解决「输入不只有文本」→ 代码智能体（第10章）把全部能力落到一个**可自动验证**的场景里。
> **最后一章的「可验证性」其实是全书的答案**：只有当任务能被客观判定对错时，自主系统才有可能被信任、被优化、被训练。
