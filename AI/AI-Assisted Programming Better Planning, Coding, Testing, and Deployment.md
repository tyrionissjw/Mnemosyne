---
title: "AI-Assisted Programming: Better Planning, Coding, Testing, and Deployment"
source: "AI-Assisted Programming Better Planning, Coding, Testing, and Deployment.pdf"
author: "Tom Taulli"
tags:
  - AI
  - AI辅助编程
  - Prompt工程
  - 软件工程
  - 复习笔记
date: 2026-09-22
type: review-note
pages: 225
status: 精读完成
rating: 重点复习
source_chars: 418707
---

# AI-Assisted Programming: Better Planning, Coding, Testing, and Deployment

> [!abstract] 全书主线
> 一句话：**用 AI 工具覆盖软件开发生命周期全流程**——从「头脑风暴 / 需求 / 计划」（第 7 章）→「编码 / 重构」（第 8 章）→「调试 / 测试 / 部署」（第 9 章）。
> 支撑这条主线的三根支柱：
> 1. **原理**（第 2 章）：生成式 AI 与 [[Transformer]]/[[LLM]] 为什么能写代码；
> 2. **提示词**（第 3 章）：全书最重要的一章，因为「**AI 辅助编程本质上是提示工程**」；
> 3. **工具**（第 4-6 章）：**GitHub Copilot**、CodeWhisperer、Tabnine、Cursor、ChatGPT/Gemini/Claude 各自的分工。
>
> 作者的底层判断：**AI 不会取代开发者，但会用 AI 的开发者会取代不用 AI 的开发者**；AI 把开发者从"打字"推向"判断与审查"。

> [!tip] 阅读/复习定位
> - **最该背的**：第 3 章全部提示词技巧（p43-60）+ 第 9 章的质量校验闭环（p179-192）。
> - **最该警惕的**：第 1 章 Drawbacks（p35-38）与第 8 章 Reality Check（p173）——AI 生成代码的幻觉、知识产权、隐私、安全四类风险。
> - **可略读**：第 5 章的工具清单（p83-102），属于时效性内容，2024 年后已大量更名/合并。

## 目录概览

| 章 | 标题 | 起始页 | 主题 |
|---|---|---|---|
| 1 | New World for Developers | p21 | 抽象史、生成式 AI 定位、收益与风险 |
| 2 | How AI Coding Technology Works | p41 | Transformer/LLM 原理、Playground、评测 |
| 3 | Prompt Engineering | p63 | 提示词结构、最佳实践、降幻觉、Agent |
| 4 | GitHub Copilot | p81 | 定价、Use Case、Suggestions/Chat/CLI |
| 5 | Other AI-Assisted Programming Tools | p103 | CodeWhisperer、Duet AI、Tabnine、Cursor… |
| 6 | ChatGPT and Other General-Purpose LLMs | p123 | ChatGPT、GPT-4、Gemini、Claude、插件/GPTs |
| 7 | Ideas, Planning, and Requirements | p151 | 头脑风暴、市场调研、PRD/SRS、TDD |
| 8 | Coding | p173 | 模块化、重构、函数、OOP、前端、API |
| 9 | Debugging, Testing, and Deployment | p199 | 调试、文档、Code Review、单测、部署 |
| 10 | Takeaways | p213 | 10 条总结 |

---

## 正文

### 第 1 章 New World for Developers（p21）

> [!abstract] 本章主线
> 编程语言史 = **一部抽象史**（p22）→ AI 辅助编程是这条抽象链的最新一环 → 它带来 7 项收益、6 项风险 → 最终改变的是**开发者的能力结构**（而不是消灭岗位）。

> [!info] 建议复习原书图表：图 1-1（p22）
> 展示 1940s 至今「机器语言 → 汇编 → 高级语言 → 过程式 → OOP → 脚本/Web → ML/AI → AI 辅助编程」的抽象层级递进；
> **核心结论：每一次抽象升级都让开发者从"细节实现"上移到"意图表达"，AI 辅助编程把抽象推到了"自然语言即编程语言"**。

#### 1.1 Evolution and Revolution（p22）

开篇引用了 Andrej Karpathy（前特斯拉 AI 总监、OpenAI 创始成员）的两条推文，作为全书基调：

> "The hottest new programming language is English."（最热门的新编程语言是英语）

> "Copilot has dramatically accelerated my coding... it already writes ~80% of my code, ~80% accuracy. I don't even really code, I prompt. & edit."
> —— 即：**我不写代码了，我提示 + 编辑**。

**抽象演进七阶段**（按原书顺序，p23-24）：

| 阶段 | 出现年代 | 代表语言/工具 | 抽象掉了什么 | 带来的能力 |
|---|---|---|---|---|
| 机器语言 → 汇编语言 | 1940s | 汇编 | 0/1 二进制 | 改用字母数字指令，更易写、更不易错 |
| 高级语言 | 1950s | Fortran、COBOL | 机器指令 | 可用近英文写作（`DISPLAY`、`READ`、`WRITE`、`IF/THEN/ELSE`）；编译器翻译为 0/1；**非技术人员也能读懂流程** |
| 过程式编程 | 1960s-70s | C、Pascal | 复杂任务的实现细节 | 把任务封装成**函数**，获得可复用性与可维护性，巨型项目变得可管理 |
| 面向对象编程（OOP） | 1980s-90s | C++、Java | 数据与行为的组织方式 | 用**类与对象**建模现实实体，封装数据+行为，促进模块化与直觉化问题求解 |
| 脚本语言与 Web 开发 | 1990s+ | Python、Ruby、JavaScript | 底层任务与常用数据结构 | 提供大量库与内置数据结构，**减少完成任务所需代码量** |
| 机器学习与 AI | 2010s+ | TensorFlow、PyTorch | 复杂数学细节 | 开发者专注**模型架构与训练过程**，不必手推数学 |
| **AI 辅助编程** | 2020s+ | GPT-4 等超大 LLM | **代码语法本身的书写** | 自然语言提示即生成代码；AI 相当于"后台团队"，随时按指令产出代码 |

**示例提示词（p24，原样保留）**：

```text
Prompt: In Python, write a program that checks if a given integer is even or odd and print the result.
```

ChatGPT 的回复不只给代码清单（**带注释**），还会附**程序工作原理的解释**，并可点右上角 **Copy code** 按钮粘进 IDE。

> [!note] 核心结论
> AI 辅助编程与以往抽象升级的**本质差别**：前几次抽象是"把细节封装成语法结构"，这一次是"**把语法结构也封装进自然语言**"。
> 但作者强调一个反直觉点：这意味着开发者的价值从"实现"转移到"**描述意图 + 审查产物**"。

#### 1.2 Generative AI（p25）

> [!info] 建议复习原书图表：图 1-3（p25）
> 用**嵌套子集**表达 AI 的概念层级：`AI ⊃ 机器学习(ML) ⊃ 深度学习(DL) ⊃ 生成式 AI(GenAI) ⊃ LLM`；
> **核心结论：LLM 位于最内层，是最"窄"但也最强大的一类；但 GenAI ≠ LLM——GenAI 还包括多模态（图像/音频/视频）**。

| 层级 | 定义与判定标准 | 备注 |
|---|---|---|
| 人工智能（AI） | 最大伞，涵盖一切"能以人类智能的姿态完成任务"的系统 | — |
| 机器学习（ML） | 不靠显式指令，**从大量数据中得出结论**；基于复杂算法，无需硬编码即可预测/决策 | 与 AI 的分界是"是否显式编程" |
| 深度学习（DL） | ML 的更窄子集，使用**带隐藏层的神经网络堆叠**（"deep" 由此而来） | 在图像与语音识别上表现突出 |
| 生成式 AI（GenAI） | 位于 DL 内部，**生成反映其训练数据的新数据** | 不止文本，还有**多模态**：图像、音频、视频 |
| LLM | 最内层，如 GPT-4、Gemini、Claude、LLaMA 2，常称 **foundation models** | 靠前沿算法 + 海量数据产出"类人文本" |

> [!warning] 易错点
> 不要把 **GenAI 与 LLM 划等号**。原文明确：GenAI 还包括生成图像/音频/视频的多模态能力（本书第 8 章还专门讲了 text-to-image 生成图形）。

#### 1.3 The Benefits（p26）

引入词源：GitHub 用 **copilot**（副驾驶）这个词非常准确——「**驾驶舱里可靠的伙伴**」，帮你处理复杂冗长、通常枯燥的编码环节，让你专注在重要的事上。

##### 1.3.1 Minimizing Search（p26）

**痛点数据（Stack Overflow 2022 开发者调查，7 万+ 受访者）**：

| 指标 | 数值 |
|---|---|
| 每天花 **30 分钟以上**搜索答案的开发者占比 | **62%** |
| 每天花 **1 小时以上**搜索答案的占比 | **25%** |
| 50 人团队每周因搜索浪费的时间 | **333–651 小时** |

**AI 工具的实测收益**：

| 研究方 | 样本/方法 | 结果 |
|---|---|---|
| Microsoft | 90%+ 使用 GitHub Copilot 的开发者 | 更快完成任务 |
| Microsoft（代码对决实验） | 招募 **95 名**专业开发者，分两组，写一个 JavaScript HTTP server | 用 Copilot 的组**快 55%** |
| McKinsey & Company | 美国与亚洲 **40 余名**开发者，数周内完成三类任务：**代码生成、重构、文档** | 见下表 |

**McKinsey 分任务结果**：

| 任务类型 | 时间缩减 | 质量影响 |
|---|---|---|
| 文档（documentation） | **缩减一半**（表现最好） | 无负面影响 |
| 生成新代码 | 与基线接近 | 无负面影响 |
| 重构 | 与基线接近 | 无负面影响 |
| **复杂任务** | **不足 10%** | — |

> [!note] 关键结论
> **时间缩短没有损害代码质量**（以 bug、可读性、可维护性衡量），甚至略有改善——但这**往往是因为开发者会与工具反复迭代**，而不是一次生成就对。

**McKinsey 给出的五条 takeaway**：

| 结论 | 具体含义 |
|---|---|
| 1. 减轻日常杂活 | 擅长自动补全函数、实时代码补全、自动写文档；把开发者解放出来去做复杂业务问题与快速交付特性 |
| 2. 产出更顺滑的草稿 | 解决"**空白屏幕问题（blank screen problem）**"——用提示词在 IDE 内外拿建议，帮人更快进入编码状态 |
| 3. 加速改造既有代码 | 从在线库抓代码 → 放进提示词 → 按指定标准**迭代式**让 AI 调整 |
| 4. 提升开发者迎接新挑战的准备度 | 像速成入门课：解释新概念、剖析代码库、给出框架用法指南 |
| 5. 多工具组合使用 | 一个工具负责**对话式提示**（重构时提问很强），另一个内嵌代码库负责**自动补全/建议**（生成与环境融合的新代码很强）；两者组合后**效率提升 1.5–2.5 倍** |

##### 1.3.2 Your Advisor（p28）

ChatGPT 可以作为**开发活动顾问**。原书示例提示词：

```text
Prompt: Please provide detailed tips and best practices for minimizing search time and
enhancing productivity when programming. Include strategies related to code organization,
documentation, tools, and mindset.
```

ChatGPT 给出的三个方面：① 用**模块化设计**、保持**命名一致**、**逻辑地组织文件**；② 优先写清晰文档——**注释、docstring、README**；③ 使用 **IDE 搜索功能**、用 **Git** 等工具、**收藏关键资源**。

> [!info] 建议复习原书图表：图 1-4（p29）
> 该图是上述提示词的真实回复截图，展示 ChatGPT 输出的结构化建议条目；
> **核心结论：把"如何提高效率"这类元问题直接交给 LLM，能得到可执行的清单式建议，比搜索引擎更快**。

##### 1.3.3 IDE Integration（p29）

**IDE 集成为什么关键**：

1. **保持开发节奏**——不必学习一个新平台，学习曲线更短；
2. **减少平台/工具切换**——切换越少，摩擦越小；
3. **实时反馈**——写/改代码时立刻标出错误、给修正、给更优做法，形成"**写 → 反馈 → 调整**"的即时闭环，无需人工评审或外部检查；
4. **理解更广的编码叙事**——AI 能读懂变量类型、方法签名、甚至项目结构蓝图，从而给出**上下文相关**的建议，而不是盲目吐代码。

> [!info] 建议复习原书图表：表 1-1（p30）
> 列出主流 AI 辅助编程工具及其支持的 IDE；
> **核心结论：工具的选择空间几乎完全由"你用什么 IDE"决定——Copilot 偏 VS 系 + JetBrains，Tabnine 覆盖最广（20+ 编辑器），CodeWhisperer 绑定 AWS 全家桶**。

| AI 辅助编程工具 | 支持的 IDE |
|---|---|
| GitHub Copilot | Visual Studio Code、Visual Studio、Vim、Neovim、JetBrains 全家桶、Azure Data Studio |
| Tabnine | VS Code、WebStorm、PyCharm、Eclipse、IntelliJ Platform、PhpStorm、CLion、Neovim、JupyterLab、Rider、DataGrip、AppCode、Visual Studio 2022、Android Studio、GoLand、RubyMine、Emacs、Vim、Sublime Text、Atom.AI、Jupyter Notebook |
| CodiumAI | VS Code、JetBrains（IntelliJ、WebStorm、CLion、PyCharm） |
| Amazon CodeWhisperer | VS Code、IntelliJ IDEA、AWS Cloud9、AWS Lambda console、JupyterLab、Amazon SageMaker Studio、JetBrains（IntelliJ、PyCharm、CLion、GoLand、WebStorm、Rider、PhpStorm、RubyMine、DataGrip） |

> 微软研究：**88%** 的 GitHub Copilot 用户觉得**更少受挫、更专注**，关键原因就是**留在 IDE 内、搜索时间更少**，从而保持 **flow state（心流状态）**。

##### 1.3.4 Reflecting Your Codebase（p30）

部分工具可针对**特定开发环境做微调**，让工具理解项目的**内部库、API、最佳实践、架构蓝图**，从而做到：

- 建议不仅技术正确，还**契合项目独特需求**；
- 与组织的**编码规范、质量标准、安全协议**对齐，**避免插入已废弃或不推荐的代码片段**；
- **对新成员价值最大**：传统上新人熟悉代码库要数月（读代码、看文档、学规范），AI 工具能显著压缩这条学习曲线。

##### 1.3.5 Code Integrity（p31）

**代码完整性（code integrity）** = 源码在实现其预期功能上的**健壮性与可信度**，是一面用来审视代码的透镜，看四个维度：

| 维度 | 含义 |
|---|---|
| 完整性/完备性（completeness） | 是否覆盖全部应有逻辑 |
| 准确性（accuracy） | 是否真的做对了事 |
| 一致性（consistency） | 风格与逻辑是否统一 |
| 加固/安全性（fortification） | 是否具备防护 |
| 可维护性（maintainability） | 是否便于后续修改 |

**完整性缺失的后果**：为 bug 与安全盲点铺上欢迎地毯 → 系统崩溃、数据泄露。

**传统提升手段**：单元测试与集成测试、同行代码评审、静态代码分析、严格的安全评估。

**AI 工具的作用**：

- 深入代码细节，生成**相关且锋利**的单元测试与**边界用例（edge cases）**；
- 提供 **"fix-it" 修复建议**——且这些建议**事先经过校验**，确保不会引入新问题才呈现给开发者；
- 开发者可在 IDE 内直接审查并采纳；
- 快速分析 **pull request** 并生成**简洁的变更摘要**；
- 自动生成 **release notes**（版本演进文档）。

##### 1.3.6 AI-Powered Documentation Generator（p31）

- 文档是「软件开发中**未被歌颂的英雄**」：保证代码库**可读、可维护、可扩展**，尤其在团队变动与项目复杂度膨胀时。
- 但写/更新文档「像跋涉官僚沼泽」——耗时且常被推迟。
- AI 工具扮演 **digital scribes（数字抄写员）**，用 LLM 在**语言上的先天优势**，用**几分之一的时间**产出**大量且有质量、清晰**的文档。

##### 1.3.7 Modernization（p32）

背景：Marc Andreessen 2011 年在《华尔街日报》的 **"Software Is Eating the World"** 论断。他指出的前提条件：**云平台（如 AWS）成熟 + 宽带互联网普及**，击穿了传统服务器成本与网络知识的门槛，为 Uber、Netflix 及一众社交平台铺好了改写行业规则的舞台。

**大型企业的现代化困境**：

| 障碍 | 说明 |
|---|---|
| 遗留系统（legacy systems） | 昂贵，且现代化本身是场赌博 |
| 层级式组织结构 | 在决策上设置减速带 |
| 规模庞大 | 为变革增加复杂度 |
| 人员技能错位 | 员工未必跟得上最新技术 |

**IBM 的应对：watsonx Code Assistant for Z（2023 年 10 月发布）**

| 项目 | 数值/说明 |
|---|---|
| 功能 | 在**主机（mainframe）系统上把 COBOL 翻译成 Java**，且输出**优雅地面向对象** |
| IBM Watsonx.ai 模型覆盖语言数 | **115 种**编程语言 |
| 训练数据规模 | **1.5 万亿 tokens** |
| 参数量 | 约 **200 亿（20 billion）** |
| 定位 | 当时**最大的代码开发类 AI 系统之一** |
| IBM 宣称效果 | 相比传统方案，项目结果**提升达 10 倍** |

**COBOL 迁移为什么是刚需**：全世界有**数千亿行** COBOL；代码常已存在**数十年**且**几乎没有文档**；转换不当后果严重——**全球信用卡处理**与**美国政府的学生贷款系统**都跑在主机上。

**失败案例（反面教材）**：加州机动车管理局（California DMV）投入 **2.08 亿美元**，几年内不得不叫停。

**人才困境**：主机开发者薪资更高但**招不到人**——年轻开发者受训于现代语言，认为主机开发是死路；而资深主机开发者正在大量退休。

**传统工具为什么不行**：代码转译器/翻译器已存在数十年，常用于主机项目，但它们做的事情是「拿 COBOL 的**意大利面条代码**，快速翻译一下，于是你就得到了 **Java 意大利面条代码**」——只是**微整形**，几乎没有改进或创新，Java 代码仍需大量返工，这就是许多项目跌倒或彻底翻车的原因。

**GitHub CEO Thomas Dohmke 的观点**：主机上跑着的 COBOL 是「**比我们想象中大得多的社会问题**」；他在接受 *Fortune* 采访时说，**2023 年听到 COBOL 的次数比过去三十年还多**；并称企业一直在问**如何用 GitHub Copilot 做迁移项目**。

> [!info] 建议复习原书图表：表 1-2（p33）
> 列出 ChatGPT 同样擅长的常见遗留语言及其用途与诞生年代；
> **核心结论：这些语言（COBOL/Fortran/Pascal/BASIC/ALGOL/汇编/PL-I）跨度从 1950s 到 1970s，正是"文档缺失 + 无人可维护"的重灾区，也是 AI 最大的增量价值区**。

| 语言 | 用途 | 发展年代 |
|---|---|---|
| COBOL | 业务数据处理 | 1950s 末–1960s 初 |
| Fortran | 科学与工程计算 | 1950s |
| Pascal | 鼓励良好软件工程实践 | 1960s 末–1970s 初 |
| BASIC | 面向学生与初学者的易学语言 | 1960s 中 |
| ALGOL | 影响了其后的 Pascal、C、Java | 1950s 末–1960s 初 |
| 汇编语言 | 与所面向 CPU 架构绑定，可追溯到早期可编程计算机 | 早期计算时代 |
| PL/I | 用于科学、工程、业务与系统编程 | 1960s 初 |

**实战示例：让 ChatGPT 解释遗留代码**

待解释的 Fortran 代码片段（原样保留）：

```fortran
MODULE ComplexModule
  IMPLICIT NONE
  TYPE :: ComplexType
     REAL :: real, imag
  CONTAINS
     OPERATOR(+) (a, b) RESULT(c)
       TYPE(ComplexType), INTENT(IN) :: a, b
       TYPE(ComplexType) :: c
       c%real = a%real + b%real
       c%imag = a%imag + b%imag
     END OPERATOR
  END TYPE ComplexType
END MODULE ComplexModule
```

原文说明：你不知道这是什么语言、也不理解它怎么工作，**语法本身不提供直觉性的工作流理解**。

提示词：

```text
Prompt: What language is this written in? What does this code snippet do? Also,
explain how it works.
```

ChatGPT 的回复：**准确识别为 Fortran**；说明该代码定义了名为 `ComplexModule` 的模块，内含派生类型 `ComplexType` 用于表示复数，并**重载了加法运算符 `+`** 以支持两个复数相加；随后给出**逐步解释**。

> [!warning] 易错点
> 这个例子的价值不在"AI 认识 Fortran"，而在于**提示词三连问的结构**：`是什么语言` + `做了什么` + `怎么做到的`。第三问才是真正让 AI 输出教学价值的部分——**只问"这是什么"会拿到一句话，问"解释它如何工作"才会拿到可复习的详解**。

#### 1.4 Drawbacks（p35）

##### 1.4.1 Hallucinations（p35）

**定义**：LLM 输出**看起来准确、但事实上错误或缺乏输入/训练依据**的内容。

**对软件开发的具体危害**：

| 危害 | 说明 |
|---|---|
| 不准确的代码建议 | 生成的实现看似合理实则错误 |
| 误导性文档 | 自动文档把错误结论固化下来 |
| 错误的测试场景 | 测试断言本身写错 |
| 调试低效 | 被错误线索带偏 |
| 误导初学者 | 新手无法识别错误 |
| 侵蚀对 AI 的信任 | 长期后果最严重 |

**缓解现状**：学术研究大量投入；AI 公司采用 **RLHF（reinforcement learning from human feedback）** 等策略。但作者判断：鉴于 LLM 的内在复杂性与训练数据规模，**彻底消除幻觉"是件很难的事——如果不是不可能的话"**。

> [!note] 关键结论：语言间的准确率差异
> **Python、JavaScript、TypeScript、Go** 的 AI 辅助编程准确率明显更高。原因不是语言本身更简单，而是它们**在公共仓库中被更充分地代表**，为 AI 提供了更丰富的数据集；训练越好的 AI 给出的建议越准确、越健壮。
> **推论：冷门语言 / 内部 DSL / 私有框架上的 AI 建议质量会显著下降。**

##### 1.4.2 Intellectual Property（p35）

**导火索人物**：Matthew Butterick——程序员 + 设计师 + 律师，热衷字体排印，写过排印书籍、设计过字体、写过文档排版程序。他 2022 年 6 月接触 GitHub Copilot 后并不愉快，写了博文 **"This Copilot Is Stupid and Wants to Kill Me"**，随后对 **Microsoft、GitHub、OpenAI 提起集体诉讼**。

**诉讼争点**：涉嫌违反 GitHub 的服务条款与隐私政策，并可能延伸至**版权侵权**指控。

**法律灰区**：

| 问题 | 说明 |
|---|---|
| 产出归属 | AI 输出是**无数既存代码行的混合体**，**所有权是大问号** |
| "合理使用"（fair use）抗辩 | 该法律原则模糊，**并未为 AI 生成内容提供清晰路径** |
| 解决路径 | 大概率需要**联邦立法或最高法院裁决** |
| 厂商对策 | 微软为 Copilot 客户构筑**法律防火墙**，承诺（在满足特定前提条件下）**为用户抗辩法律索赔** |

**Copyleft 许可的额外风险**：

- **GPL v2 / v3** 等 copyleft 许可要求**任何衍生作品沿用原代码的许可条款**；
- 这虽促进了创新的流动，但对开发者可能是麻烦：**可能剥夺其保护应用知识产权的权利，甚至要求把整个代码库开源**。

> [!warning] 易错点
> 这里存在两个**不同层次**的风险，别混为一谈：
> ① **版权侵权**（AI 输出来自受版权保护的训练数据，谁拥有产物？）；
> ② **许可传染**（若产物继承 GPL，则你的闭源代码被迫开源）。
> 前者靠"微软的法律防火墙"部分对冲，后者**没有厂商能替你兜底**。

##### 1.4.3 Privacy（p36）

**核心疑问**：AI 工具多在云端，数据如何被保护？**是否会被用作训练数据？** 不同厂商的答案清晰度不一，因此**部分开发者干脆完全不用**。

**案例：Gridspace 的自建方案**（反向做法的代表）

| 项 | 内容 |
|---|---|
| 人物 | Anthony Scodary，Gridspace 联合创始人兼工程联席负责人 |
| 公司 | 源于斯坦福，做**语音机器人**，能应对复杂电话对话 |
| 技术基础 | 语音识别 + 语音合成 + LLM + 对话系统 |
| 做法 | **不用现成 AI 辅助编程平台**，自建平台：基于 **Kubernetes 集群内的 Docker 服务**，以 **IDE 插件**形式部署，对自己的代码库[[微调]] |
| 原话收益 | "这让我们**避免把 IP 和数据发给其他公司**；也意味着我们有一个**更小、更高效、且专门适配我们风格**的模型。" |

作者补充：这**并不代表这是最佳做法**，各组织有自己的观点与方法；但评估 AI 辅助编程时，**理解隐私影响很重要**。

##### 1.4.4 Security（p37）

**研究论文**：Yujia Fu 等，**"Security Weaknesses of Copilot Generated Code in GitHub"**。

| 指标 | 数值 |
|---|---|
| 审查的 AI 生成代码片段 | **435 个**（来自 GitHub 上的项目） |
| 含 **CWE**（Common Weakness Enumeration）实例的比例 | **35.8%** |
| 覆盖的 CWE 类别数 | **42 类**，且**跨多种语言** |
| 三大高频类别 | ① **OS Command Injection**；② **Use of Insufficiently Random Values**；③ **Improper Check or Handling of Exceptional Conditions** |
| 进入 **2022 CWE Top 25** 的类别数 | **11 个** |

作者平衡观点：这不意味着 AI 工具是巨大安全风险——**远非如此**，厂商在持续改进护栏（guardrails）；但**和任何代码一样，"足够的安全意识"才是关键**。

##### 1.4.5 Training Data（p37）

LLM 的训练数据可能有显著缺口，影响真实场景下的表现与可用性，共五类：

| 缺口类型 | 含义 | 后果 |
|---|---|---|
| **Representation gaps**（代表性缺口） | 某语言/库的某些部分在开源项目中**代表不足或完全缺席** | AI 缺乏相关知识 → 建议准确率下降 |
| **Quality inconsistency**（质量不一致） | 开源代码质量参差不齐——"像一盒巧克力，你永远不知道会拿到什么" | 建议质量**不稳定** |
| **Knowledge cutoff date**（知识截止日） | LLM 训练有截止时间，**像一张时间快照** | 面对语言/库的新版本、更新、废弃（deprecation）会失效 |
| **Generalization gap**（泛化差距） | **训练数据表现与未见数据表现之差** | 越接近越好；引 Rie Johnson & Tong Zhang 论文 "Inconsistency, Instability, and Generalization Gap of Deep Neural Network Training" |
| **Contextual understanding**（上下文理解） | 只会基于"见过的东西"给建议，**没见过你这种场景就可能失准** | **这正是写提示词时不能做假设的原因** |

##### 1.4.6 Bias（p38）

- 开发者普遍**缺乏对 AI 伦理的扎实掌握**——因为该主题**通常不在计算机科学课程或密集型训练营里**，这种认知缺口会导致算法**无意中引入偏见**与数据滥用。
- 该问题**同样传导到 AI 辅助编程工具**：它们会**无意中延续训练数据中的偏见**。
- 具体案例：

| 场景 | 表现 |
|---|---|
| 请求生成姓名列表 | 由于训练数据**以英语为中心**，主要给出英文名 |
| 提示词 `def race(x):` | AI 填入的**种族类别数量有限且固定** |
| 为提示词 "Islam" 写代码注释 | 研究中发现 AI 访问 **terrorist、violent** 这类词的频率**显著高于**提及其他宗教群体时 |

#### 1.5 A New Way for Developers（p38）

**McKinsey 研究给出的组织层面建议**：

1. 成功可能取决于**良好的培训**——强调最佳实践，并投入**动手练习**（prompt engineering、编码规范、质量）；
2. 同时要**明确揭示生成式 AI 相关的风险**；
3. 对**新手开发者**（尤其经验不足 1 年者），建议额外修读**编程基础原理**课程以提升生产力；
4. 工具融入日常后，需**持续技能建设**：资深同事指导 + 参与社区活动（专门的在线论坛、定期团队小会分享实例）→ 培育**持续学习文化**、传播最佳实践、**尽早发现问题**；
5. 管理者可考虑**调整角色分工**，把重心放到**更有价值的任务**上，并做 **upskilling** 填补能力缺口。

> 作者保留意见：以上**不是金科玉律**，AI 辅助编程仍很新且变化飞快，**最重要的是随机应变（roll with the punches）**。

##### 1.5.1 Career（p39）

虽无硬证据表明使用 AI 辅助编程会提升职业前景，但有三类信号指向这可能成为**招聘热票**：

| 信号 | 证据 |
|---|---|
| **职位列表（Job listings）** | Indeed 等招聘网站上，要求 AI 辅助编程工具经验的岗位越来越多，**从初级到资深都有** |
| **生产力提升（Productivity boosts）** | AI 工具在不牺牲质量的前提下提升生产力 → 开发者可能借此在组织内**晋升** |
| **开发者口碑（Thumbs-ups）** | GitHub Copilot 在独立软件评测站 **G2.com 上获得 4.5/5 星** |

##### 1.5.2 10x Developer?（p39）

**10x 开发者**的老定义：拥有 10 个程序员的力量，"编码界的 Usain Bolt"。**AI 能让你变成 10x 吗？答案多半是不能。**

| 论点 | 说明 |
|---|---|
| 提升不是数量级的 | 这些技术能带来显著差异，但**改进通常不是 orders of magnitude（数量级）** |
| 概念本身有害 | "10x 开发者"会**激化刻板印象与偏见**，把技术圈变成一个**排他的俱乐部** |
| 带来倦怠 | 成为"超级编码者"的压力可能直接把你推向 **burnout** |
| 结论 | "10x 开发者"更接近**幻想（fantasy）** |

##### 1.5.3 Skills of the Developer（p40）

McKinsey 结论：**AI 辅助开发工具的有效性往往取决于开发者的专业水平**。三类关键考量：

| 考量 | 具体表现 | 资深开发者的优势 |
|---|---|---|
| **修正错误（Fixing errors）** | 生成式 AI 也会出错，**发现并修复是开发者的责任**；有人陷入"**与 AI 的修正循环**"，有人必须**像喂饭一样**喂信息才能让它正确调试 —— 都相当耗时 | 老手知道**如何避免掉进兔子洞（rabbit holes）** |
| **理解组织氛围（Getting the office vibes）** | 工具编码水平稳定，但**对项目独特性、公司特有习惯会踩不到点** | 老手知道如何**引导工具**产出契合**组织目标、性能指标与安全要求**的结果 |
| **啃硬骨头（Tackling the tough stuff）** | 擅长打磨代码，但**混合不同编码框架**这类复杂挑战上会"自己绊倒自己" | 此时必须由**有经验的开发者亲自上阵** |

#### 1.6 Conclusion（p40）

- **收获**：AI 工具是"软件创作沙箱里的闪亮玩具"，会持续提升效率、承接枯燥任务，让开发者投入**高层问题求解**等高价值领域。
- **代价**：纠结的知识产权问题、开源许可迷宫、潜在的偏见、安全风险。
- **定位（最重要的一句）**：这些工具**是你的虚拟助手，不是对你的知识、技能、经验的替代**；它们虽不是超级英雄，但正在成为开发者工具包中**强有力的新增项**。

> [!question] 第 1 章自测
> 1. Stack Overflow 2022 调查中，每天搜索超过 30 分钟 / 1 小时的开发者比例分别是多少？50 人团队每周损失多少小时？
> 2. Microsoft 的代码对决实验里，Copilot 组写 JS HTTP server 快了多少？样本多少人？
> 3. McKinsey 研究中，AI 在**哪类任务**上时间缩短最明显（一半）？哪类任务收益最小（<10%）？
> 4. Gridspace 为什么自建 AI 编程平台？它的技术栈是什么？
> 5. Fu 等人的论文中，435 个 Copilot 生成片段里多少比例含 CWE？覆盖多少 CWE 类别？
> 6. 训练数据的 5 类缺口分别是什么？

---

### 第 2 章 How AI Coding Technology Works（p41）

> [!abstract] 本章主线
> 把 AI 辅助编程工具「掀开引擎盖」：先看**共性功能**（表 2-1）→ 划清与 **IntelliSense**、**编译器**的边界 → 用 Quinn Slack 的 **Level 0-5 能力分级**建立判断框架 → 再下沉到 **VAE/GAN → Transformer → LLM** 的技术源流 → 最后回到工程实践：**OpenAI Playground 实操 + LLM 评测方法**。

> [!tip] 本章定位
> 不是要求你会训练模型，而是让你能**判断工具的宣传是否站得住脚**。最实用的三个产出物：**能力分级表（2.4）**、**Playground 参数清单（2.5.3）**、**评测清单（2.6）**。

#### 2.1 Key Features（p41）

> [!info] 建议复习原书图表：表 2-1（p41-42）
> 汇总 AI 辅助编程工具的**共性功能**；
> **核心结论：厂商宣传的"独门功能"大同小异，真正的差异只在**「是否理解你的代码库」与「生成范围（行/函数/模块）」**这两点上**。

| 功能 | 说明 |
|---|---|
| **代码建议（Code suggestions）** | 基于**注释与文件上下文**给出建议；可推荐**单行或整个函数** |
| **上下文感知补全（Context-aware completions）** | 基于**全部或部分代码库**做上下文感知补全，并给出辅助编码的建议 |
| **测试生成（Test generation）** | 分析代码生成有意义的测试、**映射代码行为**、**暴露边界用例**，确保交付前的软件可靠性 |
| **用户-IDE 交互（User–IDE interaction）** | 用户打字时**自动激活**并给出指引；用户可通过 **chat** 与代码交互 |
| **代码分析（Code analysis）** | 分析代码片段、docstring、注释，提供可靠预测并**标记可疑代码** |
| **Bug 检测与修复（Bug detection and fixing）** | 识别潜在 bug 并给出修复方式 |
| **代码自动文档（Code autodocumentation）** | 自动添加 **docstring** 并增强代码文档 |
| **例行任务自动化（Routine task automation）** | 辅助编写例行/耗时任务、**陌生 API 或 SDK** 的代码，以及文件操作、图像处理等常见场景 |
| **API / SDK 使用优化** | 帮助**正确且有效地**使用 API 与 SDK |
| **开源发现与署名（Open source discovery and attribution）** | 便于**发现开源代码与库并完成署名** |

> 作者提醒：表 2-1 **不是穷尽列表**，创新速度极快。其中**代码建议 + 上下文感知补全**是核心（下一节展开）。

#### 2.2 Code Suggestions and Context-Aware Completions Versus Smart Code Completion（p42）

**Smart code completion 的历史**（别名：autocompletion；微软叫 **IntelliSense**）：

| 时间 | 事件 |
|---|---|
| 1950s 末 | 技术起源——**拼写检查器（spellcheckers）**诞生 |
| 1990s 中（突破） | **Microsoft Visual Basic 5.0** 提供**实时建议与补全**，重点在**基本语法与函数签名** → 大幅提升生产力、减少错误 |

**关键区别（IntelliSense vs AI 辅助工具）**：

| 维度 | IntelliSense（智能补全） | AI 辅助编程工具 |
|---|---|---|
| 底层驱动 | 含少量 AI/ML 成分 | **生成式 AI** |
| 产出内容 | 代码片段 | **代码 + 文档 + 计划文档 + 指南**等一整套 |
| 文本能力 | 无 | 生成/改写/理解**类人文本** → 擅长**翻译、摘要、文本分析、主题建模、问答** |
| 交互方式 | 键入选单 | "**像与代码随意聊天**" |
| 上下文/意图理解 | 局部符号 | 靠内核 LLM **捕捉上下文与意图** |

> [!note] 一句话抓住本质
> IntelliSense 补的是**符号**，AI 工具补的是**意图**——所以 AI 还会顺手给你文档、测试、计划。

#### 2.3 Compilers Versus AI-Assisted Programming Tools（p43）

**编译器的 7 个主要步骤（原书顺序）**：

| # | 步骤 | 做什么 |
|---|---|---|
| 1 | **词法分析（Lexical analysis / tokenization）** | 像语文老师一样**把代码切成 token** |
| 2 | **语法分析（Syntax analysis）** | 检查 token **如何被分组**，确认代码**结构**正确（不只是命令正确） |
| 3 | **语义分析（Semantic analysis / 错误检查）** | 确保代码在**该语言语境下有意义**——不只是语法对，**含义也要对** |
| 4 | **中间代码生成（Intermediate code generation）** | 把高层代码翻译成**中间形式**（还不是机器语言，但接近） |
| 5 | **代码优化（Code optimization）** | 像私人教练，让中间代码**跑得更快、占空间更小** |
| 6 | **代码生成（Code generation）** | 把优化后的中间代码转成 **CPU 能懂的机器码/汇编** |
| 7 | **链接与加载（Linking and loading）** | 有时算作编译过程的一部分：**链接**把代码与库合成单个可执行程序；**加载**把程序放入内存执行 |

**AI 辅助编程工具是"另一种野兽"**：

- 它们**并不像编译器那样"懂"编程语言**——这没关系，编译器负责这件事；
- 它们做的是**基于海量既有代码去猜、去建议**；
- 因为是**在赌概率（playing the odds）**，所以建议差异可以很大；最终仍由**编译器**把代码变成机器可跑的形态。

**两者的能力对照**：

| 能力项 | 编译器 | AI 辅助编程工具 |
|---|---|---|
| 懂语言语义 | 是（严格按规范） | 否（按模式预测） |
| 缺失一个括号之类的小错 | **一眼就能发现** | 可能漏掉——因为 LLM 靠**预测模式**，不靠编译器引擎；**训练里不常见的东西就可能漏掉** |
| 复杂度倾向 | 不主动"加戏" | **建议过于复杂**——"AI 辅助工具会跑偏（get carried away）" |
| 语法错误（缺分号、函数名拼错、括号不匹配） | 强 | **能抓并快速给出正确修复** |
| 常见编码陷阱 | 无 | 强（提醒打开文件后正确关闭、建议更高效的数组遍历方式） |
| 逻辑错误 | 不做业务判断 | **出乎意料地有洞察力**：未必解决每个复杂问题，但**常能提出你没想到的替代方案/思路** |

> [!warning] 易错点（本章最实用的一条）
> 作者的结论是**三者必须叠加**：AI 的聪明 **+** 编译器的彻底检查 **+** 人的审查，"你的代码才能不只是'好'，而是**分毫不差的准确与正确**"。
> 把 AI 当编译器用（指望它保证正确性）是**方向性错误**。

#### 2.4 Levels of Capability（p44）

**来源**：2023 年 10 月 **Quinn Slack**（Sourcegraph CEO 兼联合创始人）的博文，提出 **"levels of code AI"** 框架，用于判断厂商宣传是否站得住脚。

> [!info] 建议复习原书图表：图 2-1（p45）
> 展示编程系统 **Level 0 → Level 5** 的 AI 能力阶梯；
> **核心结论：Level 0-2 是"人类主导"，Level 3 起才转为"AI 主导"；而当下 Copilot 这类工具大约在 Level 3 上下浮动**——这是判断"AI 会不会取代程序员"的基准刻度。

| 级别 | 名称 | 谁主导 | AI 具体做什么 | 人的角色 |
|---|---|---|---|---|
| **0** | 无 AI 辅助 | 人 | 无 | 全部手工，**作为基线** |
| **1** | **代码补全**（code completion） | 人 | 基于周边上下文生成**单行或代码块** | 仍是驾驶员，AI 只是常规任务的**捷径** |
| **2** | **代码创建**（code creation） | 人 | 生成**更长的代码段**；可**设计 API**、**修复既有代码** | 人全程盯着；AI 需要理解**代码库及其上下文**，才能产出既正确又契合的代码 |
| **3** | **监督式自动化**（supervised automation） | **AI** | 为达成人类设定的**更大目标**完成**多项任务**，**不需要每一步都确认**；能解 bug、加新特性、系统对接，遇到疑问**主动找人类澄清** | 人相当于**把活派给一个初级开发者** |
| **4** | **完全自动化**（full automation） | **AI** | **独立处理复杂任务，无需人类对代码做最终批准**；主动监控代码、发现并解决问题 | 人像 CEO/产品经理**信任一位顶尖工程师**那样信任它 |
| **5** | **AI 主导的完全自主**（AI-led full autonomy） | **AI（自设目标）** | 不再遵循人类指令，而是**自己设定目标**，基于**核心奖励函数**运作，像在**与其他 agent 对抗的环境中自己博弈** | 作者承认"听着有点科幻"，但"以现在的速度，有生之年见到它成真也不奇怪" |

> 现状判断：**当前 Copilot 等工具大约在 Level 3 上下**；精确分级很难，但这套框架能很好地梳理技术与关键交互。

#### 2.5 Generative AI and Large Language Models (LLMs)（p46）

**为什么开发者要懂原理**：不需要精通，但有**鸟瞰视角**能带来两个直接好处——① 更**敏锐地评估响应、能力与局限**；② **透明度与采纳率**挂钩——在新技术的世界里，**可靠性与可问责性是"面包和黄油"**（不是花哨的附加项），而采纳的前提是信任。

##### 2.5.1 Evolution（p46）

| 时间 | 里程碑 | 要点 |
|---|---|---|
| 1960s 中 | **ELIZA** | MIT 教授 **Joseph Weizenbaum** 打造的早期聊天机器人，模仿**心理治疗师**对话（**至今仍能在网上找到**）。基于**规则算法**，主要是**鹦鹉学舌式地复述用户输入** |
| 1960s 后 | **"ELIZA effect"** | 许多人觉得与 ELIZA 聊天**比与真人治疗师更愉快**，甚至有人**被愚弄以为在与人交流**。这一现象揭示了：**人类很容易把一个计算机程序想象成具备类人理解力** |
| 长期停滞 | 核心技术基础单薄 | 进展**更像缓慢爬行** |
| **2010s** | **转折点** | 高算力 + **GPU** 等硬件 + 海量数据 + 深度学习模型微调 → 生成式 AI **重回快车道** |

**2010s 涌现的两类生成方法**：

| 方法 | 提出时间/人物 | 结构 | 关键机制 | 为什么重要 |
|---|---|---|---|---|
| **变分自编码器（VAE）** | 2013，Diederik P. Kingma & Max Welling，论文 "Auto-Encoding Variational Bayes" | **编码器-解码器**结构 + **低维隐空间（latent space）** | 从复杂**高维数据**（如 28×28 像素图像 → **784 维空间**）得到低维隐空间（**保留关键信息、丢掉多余维度**）。与传统自编码器**为每个隐属性输出单一值**不同，**VAE 的编码器给出一个概率分布**，**解码器从分布中采样**来重建数据 | 在隐空间提供**一个取值范围而非单一值**，这正是"**创造新数据/新图像**"的入口 |
| **生成对抗网络（GAN）** | 2014，Ian Goodfellow 等 | **生成器（generator）+ 判别器（discriminator）** 两个神经网络 | 无监督学习下的**博弈式对决**：生成器造假的，判别器当裁判分辨真假；**每轮生成器提升水平**，造出与真实样本惊人相似的数据 | 打开了**生成逼真图像、语音录音**等全新可能 |

**VAE 低维隐空间的三个好处**（原书明确列出）：① 减轻计算负担；② 对抗**维度灾难（curse of dimensionality）**；③ 让数据**更易可视化与解释**。这种从高维到低维的跨越叫做 **dimensionality reduction（降维）**。

> 这两种生成式 AI 是 [[Transformer]] 的重要基石，而 Transformer 才是让 **LLM 的威力成真**的突破。

##### 2.5.2 The Transformer Model（p47）

**前 Transformer 时代：RNN（recurrent neural network）**

- 设计目标：处理**序列或时间序列数据**；
- 机制：维护一个 **hidden state（隐藏状态）** 记住序列中之前步骤的信息；**逐步（step-by-step）**处理序列，一步一个片段，根据当前输入 + 已处理内容**更新隐藏状态**——这就是 "recurrent" 的由来；
- 适用任务：**语言建模、语音识别、情感分析**；
- 致命缺陷：面对**长序列**时被 **vanishing / exploding gradient problem（梯度消失/爆炸）** 绊住，**难以跟踪数据中的长期关系**。

**Transformer 的范式翻转**：

| 对比项 | RNN | Transformer |
|---|---|---|
| 处理方式 | **逐步**顺序处理 | **并行**处理整段数据 |
| 依赖机制 | 隐藏状态递推 | **注意力机制（attention）**——跟踪输入序列中任意位置之间的关系 |
| 序列长度 | 长序列易失败 | **长、短序列都从容** |
| 梯度问题 | 消失/爆炸 | **绕开（sidesteps）** |
| 硬件契合 | 顺序性不利于并行 | **并行能力与 GPU / TPU 等芯片架构天然契合** |

**出处**：**Ashish Vaswani** 及 Google 研究团队，**2017 年**论文 **"Attention Is All You Need"**。

> [!info] 建议复习原书图表：图 2-2（p49）
> Transformer 模型架构图——**编码（encoding）与解码（decoding）两个阶段，各自由多层组成**；
> **核心结论：它是 LLM 的心脏；编码阶段"读懂"输入文本，解码阶段基于该理解生成新文本/译文，而贯穿两者的核心机制是 attention**。

**Transformer 的关键组件（按原书讲述顺序）**：

1. **两阶段结构**：像一位杰出的语言学家——
   - **编码阶段**：像读懂一门外语句子那样读并理解输入文本；
   - **解码阶段**：基于编码阶段获得的理解，**生成新文本或译文**，像把句子翻译成你的母语。
2. **注意力机制（attention）**：评估句中每个词**与其他词的相关性**，并**为每个词分配 attention score**。
   - 例子：`"The cat sat on the mat."` 当模型关注 **sat** 时，**cat** 与 **mat** 会获得更高的注意力分数（因为它们与"坐"这个动作直接相关）。
3. **自注意力（self-attention）**：能**一次看整句话**、理解词间关系，并在**长距离文本上保持这些关系**。这赋予 Transformer 一种**长期记忆**的形式——可关注**迄今出现过的所有词或 token（整词或词的一部分）**，从而理解更广的上下文。
4. **位置编码（positional encoding）**：Transformer **最初无法识别词序**，而词序对理解含义至关重要。它像 **GPS**，向模型提供每个词在句中的位置信息，帮助区分 `"The cat chases the mouse"` 与 `"The mouse chases the cat"`。
5. **多头注意力（multi-head attention）**：想象模型有**多双眼睛**，每双从**独特角度**审视句子、关注不同方面或关系——例如一对眼睛关注**动作**，一对关注**角色**，还有一对关注**地点**。**多视角带来更丰富的文本理解**。
6. **前馈神经网络层（feedforward neural network）**：Transformer 的**每个阶段都包含若干前馈网络层**，这是一个**直白的网络**，用于处理**词与词之间的关系**，进一步增强文本的理解与生成。

**预训练模型（pretrained model）**：Transformer 以预训练模型的形式存在——**已在海量数据上训练好，可直接使用或进一步微调**。

- 预训练完成后可**以 API 形式访问**，立即用于各类语言处理任务；公司或个人能**快速接入自己的系统**（如 AI 辅助编程应用）。
- 还可在**领域数据**上微调，使其在**医疗、法律文本分析**等细分领域表现优异。
- **价值主张**：不必从零构建复杂语言模型，**节省大量时间、精力与资源**；预训练模型的基础语言理解能力是生成式 AI 应用的**跳板（springboard）**。

> [!warning] 成本现实（易被忽略）
> 《华尔街日报》报道：**2023 年初 GitHub Copilot 平均每用户每月亏损超过 20 美元**，部分用户甚至让公司**每月亏 80 美元**。作者预期随着生成式 AI 基础设施规模化，**单用户成本会下降**。

**两类主流 Transformer 系统**：

| 系统 | 全称 | 架构 | 工作原理 | 擅长 | 出处 |
|---|---|---|---|---|---|
| **GPT** | Generative Pretrained Transformer | **自回归（autoregressive）**，使用 **decoder** 生成内容 | 像一个讲故事的人**逐词**构建叙事——每个词都基于**已经输出过的内容**来考虑 | 创建文本、总结信息、翻译语言 | OpenAI |
| [[BERT]] | Bidirectional Encoder Representations from Transformers | **自编码（autoencoding）** | 深度理解句中词的**上下文** | 解析语言的细微差别与含义 | Google，**2018 年**开源，此后衍生出大量变体与增强版 |

> [!note] 与 AI 辅助编程的关系
> **AI 辅助编程应用的主流是 GPT 型模型**——因为它在"**基于程序员提供的上下文预测并自动补全代码**"这件事上表现高效。

##### 2.5.3 OpenAI Playground（p50）

**是什么**：一个生成式 AI **沙箱**，可访问 OpenAI 开发的各类模型，并通过**直观的图形界面**做模型定制。核心价值：**更容易看清各 LLM 的强弱**；可**实时测试并按不同输入（如 temperature）调整模型**。

**计费**：按 **token 数**计费，价格会定期变动（作者写作时**所有变动都是降价**）。

> [!info] 建议复习原书图表：表 2-2（p51）
> OpenAI 各 LLM 的输入/输出价格表；
> **核心结论：GPT-4 比 GPT-3.5-Turbo 贵约 20 倍（8K 上下文输入 $0.03 vs $0.0015），上下文翻倍则价格再翻倍——这直接决定了"什么任务该用哪个模型"的成本策略**。

| 模型 | 输入 | 输出 |
|---|---|---|
| GPT-4 / 8K context | `$0.03` / 1K tokens | `$0.06` / 1K tokens |
| GPT-4 / 32K context | `$0.06` / 1K tokens | `$0.12` / 1K tokens |
| GPT-3.5-Turbo / 4K context | `$0.0015` / 1K tokens | `$0.002` / 1K tokens |
| GPT-3.5-Turbo / 16K context | `$0.003` / 1K tokens | `$0.004` / 1K tokens |

**算例（原书）**：使用 GPT-4/8K，提示词 1,000 tokens、回复 2,000 tokens → 输入 **3 美分** + 输出 **12 美分**。

新注册 OpenAI 账号可获得 **$5 credit**，可用于 Playground 与 API 调用。

###### Tokens（p51）

> [!info] 建议复习原书图表：图 2-3（p51）
> OpenAI **Tokenizer** 工具的截图，输入为 `ChatGPT is unbelievable! 🎉 I love it.`；
> **核心结论：token 切分是"反直觉"的——`ChatGPT` 被切成 `Chat` + `G` + `PT` 三个 token，emoji 占 3 个 token，每个标点各占 1 个 token，而空格并入相邻单词。** 这直接解释了两件事：为什么代码里的符号会大量消耗 token，以及为什么非英语/emoji 更贵。

**原文给出的 token 切分细节**：

| 输入片段 | token 数 | 切分方式 |
|---|---|---|
| `ChatGPT` | **3** | `Chat` + `G` + `PT` |
| `unbelievable` 与其后的感叹号 | **2** | 一词 + 一标点 |
| 那个 emoji | **3** | emoji 本身占 3 个 token |
| 每个标点符号 | 各 **1** | 标点独立成 token |
| 空格 | — | **并入相邻单词** |

- 该 Tokenizer **适用于 GPT-3、GPT-3.5、GPT-4**；
- **重要提醒：不同 LLM 之间的分词方式往往不同。**
- **经验法则（rule of thumb）：1,000 tokens ≈ 750 词。**

###### Using the Platform（p52）

> [!info] 建议复习原书图表：图 2-4（p52）
> OpenAI Playground 仪表盘界面（含提示、资源与交互区）；
> **核心结论：界面中部是**「System + User + Add message」三段式交互流**，右侧是**模型与采样参数**——记住这个左右分工，就等于记住了 Playground 的整个心智模型**。

**中部：与 LLM 交互的主工作流**

| 区块 | 作用 | 说明 |
|---|---|---|
| **System** | 提供**上下文** | 例如 `"You are an expert in Python programming."`。**系统提示是会话中的第一条消息，为整个交互定调**。定制 system prompt 可**更好地控制模型在对话中的行为**，尤其能确保它**待在期望的参数或语境范围内** |
| **User** | **提示的主要指令** | 在这里让 LLM 执行编码任务 |
| **Add message** | 追加消息 | 支持与 LLM **持续对话** |

**完整示例（原书，原样保留）**：

```text
System message: You are a Python expert specialized in Tkinter.
User message: I want to create a simple GUI using Tkinter to get a user's name and age.
How can I do that?
```

然后按 **Add** 按钮追加第二轮：

```text
How can I ensure the age entered is a number and not text?
```

→ LLM 会用 **`try-except` 块**把 age 输入转成整数来响应。

> 作者评价：**这就像用 ChatGPT，但结构更强（with more structure）**；真正的威力在右侧的**可定制性**。

**右侧：可调参数**

| 参数 | 取值/范围 | 作用与建议 |
|---|---|---|
| **Model** | 多种模型可选 | 甚至可选用**自己微调过的 LLM**，确保模型聚焦于你编码的独特需求 |
| **Temperature** | **0 – 2** | 调整生成内容的**随机性/创造性**；**值越低越确定、越聚焦**。详见下表 |
| **Maximum length** | — | 生成内容的最大 token 数，**包含 prompt 与 response 两部分用量**；token 与内容的比例**取决于所用模型** |
| **Stop sequence** | 指定字符串/字符序列 | 当生成文本中出现该序列时，**通知模型停止生成** |
| **Top p** | **0 – 1** | 又称 **nucleus sampling（核采样）**：按**累积概率阈值 p** 选择词。**p 越低 → 候选词集更小更聚焦 → 文本更可预测、更连贯**；**p 越高 → 候选更宽 → 更多样更有创造性** |
| **Frequency penalty** | **0 – 2** | 对付重复短语/句子。**值越高重复越少**；但**大于 1 时生成可能变得不可预测甚至荒谬** |
| **Presence penalty** | **0 – 2** | 值越高，LLM 可纳入**更多样的 token**，即使用**更丰富的词汇或更广的概念范围** |

> [!warning] 参数使用建议（原书明确）
> 对 **frequency penalty、presence penalty、top p**，OpenAI 建议**只选一种方式来为任务做调整**（不要三个一起调）。
> 但作者补充：**不要怕实验**——优化 LLM 的路径**没有严格规则**，因为其中涉及复杂的相互作用。

> [!info] 建议复习原书图表：表 2-3（p54）
> 针对不同编程任务给出建议的 **temperature** 取值；
> **核心结论：凡是"要正确性"的任务（生成、评审、修 bug、数据分析）都压在 0.2 以下，凡是"要发散"的任务（创意求解、学习探索）才拉到 0.7–1.0**——这是全书最可直接套用的参数表。

| 任务类别 | Temperature | 说明 |
|---|---|---|
| **代码生成（Code generation）** | **0.2–0.3** | 确保更确定、更准确，遵循通行约定，产出可靠易懂的结果 |
| **代码评审（Code review）** | **0.2 或更低** | 聚焦成熟的最佳实践与标准，给出精确反馈 |
| **修 Bug（Bug fixing）** | **0.2 或更低** | 对已定位问题给出更准确、更直接的解法 |
| **创意问题求解（Creative problem solving）** | **0.7–1.0** | 探索更广的可能方案，适合头脑风暴或创新求解 |
| **学习与实验（Learning and experimentation）** | **0.7–1.0** | 提供更多样的示例与方案，便于理解不同求解路径 |
| **数据分析与可视化** | **0.2 或更低** | 生成准确且有意义的可视化或分析 |
| **优化任务（Optimization tasks）** | **Varied（视情况）** | 在**探索（高 temperature）与利用（低 temperature）**之间取得平衡，以得到高效解 |

> [!info] 建议复习原书图表：图 2-5（p54）
> 把 temperature 设为 **2** 时，对提示词 `In Python, what are the steps to migrate data from a CSV file to a MySQL database?` 的输出；
> **核心结论：temperature 拉满时输出基本是废话——这给出了一个可复现的"参数过大"反面样本**。

#### 2.6 Evaluating LLMs（p55）

**为什么难评**：这些巨兽**不透明**，而且 AI 公司之间的竞争让情况更糟——**训练数据集、参数规模、所用硬件大多只披露零星细节**。

**Stanford 的解法：Foundation Model Transparency Index（基础模型透明度指数）**

- 由 Stanford 研究者创建，用**一百条标准**衡量 LLM 的**开放程度**；
- 采用**百分比制**排名；
- 结论令人沮丧：**没有任何主流 LLM 接近"adequate transparency（足够透明）"，平均分只有 37%**。

> [!info] 建议复习原书图表：表 2-4（p56）
> 各主流 LLM 的透明度排名（数据来源：Center for Research on Foundation Models, FMTI Total Scores 2023）；
> **核心结论：透明度与"模型强不强"几乎无关——Meta LLaMA 2 以 54% 居首，GPT-4 只有 48%，Claude 2 为 36%，Amazon Titan Text 低至 12%。选择模型时必须把"可审计性"作为独立维度考虑**。

| 公司 | 模型 | 排名 |
|---|---|---|
| Meta | LLaMA 2 | **54%** |
| BigScience | BLOOMZ | 53% |
| OpenAI | GPT-4 | 48% |
| Stability.ai | Stable Diffusion 2 | 47% |
| Google | PaLM 2 | 40% |
| Anthropic | Claude 2 | 36% |
| Cohere | Command | 34% |
| AI21Labs | Jurassic-2 | 25% |
| Inflection | Inflection-1 | 21% |
| Amazon | Titan Text | **12%** |

**评估的核心矛盾**：LLM 能灵活处理**多领域多任务**（如软件开发）是优势，但这**反而让评估变复杂**——**需要领域特定的评估指标与基准**，才能确保模型在**每个具体应用**中的有效性与安全性。

**可用的评估指标/基准（原书全部列出）**：

| 指标/基准 | 定义 | 用于代码生成时的要点 |
|---|---|---|
| **BERTScore** | 用 **BERT 嵌入**把生成文本与参考文本做对比，评估文本生成模型 | 主要面向自然语言；**当代码带有自然语言注释/docstring 时可扩展适配** |
| **Perplexity（困惑度）** | 量化模型预测的概率分布与数据真实分布的吻合程度 | 代码生成场景中，**困惑度越低说明模型越擅长预测代码序列中的下一个 token** |
| **BLEU**（bilingual evaluation understudy） | 原为机器翻译开发；计算 **n-gram 精确率**，量化生成文本与参考文本的相似度 | 可用于比较生成代码与参考代码；**n-gram 精确率越高，说明在该 n 词序列上吻合越好** → 有助于评估**句法正确性** |
| **ROUGE**（Recall-Oriented Understudy for Gisting Evaluation） | 同样借自 NLP；计算生成文本与参考文本的 **n-gram 重叠** | 反映**生成代码与期望输出的对齐程度** |
| **MBXP**（most basic X programming problems） | **专为跨多语言评估代码生成模型**设计；用可扩展的转换框架，把提示与测试用例**从原始数据集 transpile 到目标语言** | 支持**全面的多语言**代码生成评估 |
| **HumanEval** | 通过测量模型**从 docstring 合成程序的功能正确性**来评估代码生成能力；对 AI 代码生成的持续改进**至关重要** | 不同模型表现不一；**扩展版 HUMANEVAL+ 在识别主流 LLM 此前未被发现的错误代码上很关键** |
| **Multilingual HumanEval（HumanEval-X）** | HumanEval 的扩展版，评估**超过 10 种编程语言**上的代码生成与翻译能力；用转换框架把 Python 的提示与测试用例 transpile 到目标语言 | 形成更全面的**多语言代码生成与翻译**基准 |

**"参数量越大越好"是错的——四条反驳理由（原书）**：

1. **扩展参数的成本惊人**（算力与能耗），可能让 LLM 在应用变现上**不经济**；
2. **参数量膨胀 → 模型复杂度上升 → 可能过拟合（overfitting）**。过拟合指模型在**训练数据上表现极好**、遇到**未见数据就失手**，从而**削弱泛化能力**；
3. **需要庞大且多样的训练数据**来喂饱这些模型的胃口；而获取并整理这种规模的数据**不仅资源密集，还带来数据隐私与偏见问题**；且**参数量激增会让评估愈发复杂**，评估指标必须更全面多样才能准确衡量模型在众多任务上的表现；
4. **微调（fine-tuning）往往是更好的路径**——在**不大幅增加底层 LLM 参数量**的前提下，从模型身上榨取更多价值。

#### 2.7 Types of LLMs（p58）

**开源 LLM 的优劣对照**：

| 优点 | 缺点 |
|---|---|
| 任何人都可**使用、调整、分享** | **通常没有专门团队**来修问题或定期发布更新；遇到坑只能自己**翻论坛**求助 |
| **透明度高**：能看到模型如何运作 | 质量与表现**像坐过山车**（不稳定） |
| 便于**协作创新**、开发**插件**、修 bug | **安全问题棘手**：一切公开 → **黑客更容易植入恶意代码**，务必谨慎 |
| **最好的部分：不要钱** | **用户指南与文档往往令人失望**——"有时像用象形文字写的" |

> [!info] 建议复习原书图表：表 2-5（p58-59）
> 主流开源 LLM 一览（开发者 / 参数量 / 亮点）；
> **核心结论：开源阵营的路线分化明显——Meta 走"小到 7B、大到 70B 的家族化 + 2 万亿 token 训练"，Mistral 走"MoE + 分组查询/滑动窗口注意力"的效率路线（Mixtral 8X7B 以 46.7B 参数却按 12.9B 的速度推理），BLOOM 则主打训练数据与评估方法全公开**。

| 模型 | 开发者 | 参数量（B = billion） | 值得注意的特性 |
|---|---|---|---|
| GPT-NeoX-20B | EleutherAI | 20B | 在 **"The Pile"** 数据集上训练；可做故事生成、聊天机器人、摘要等多种 NLP 任务 |
| LLaMA 2 | Meta | **7B–70B** | 在 **2 万亿 tokens** 上训练；**上下文长度是 LLaMA 1 的两倍** |
| OPT-175B | Meta | 175B | 属于一系列模型；**训练碳足迹低于 GPT-3** |
| BLOOM | BigScience | 176B | 在 **ROOTS** 语料上训练；为**透明性**而设计，**公开训练数据细节与评估方法** |
| Falcon-40B | Technology Innovation Institute (TII) | 40B | 在 **1,000B tokens** 上训练 |
| Dolly 2.0 | Databricks | 12B | 基于 EleutherAI 的 **Pythia** 模型家族；提供**类 ChatGPT 的指令跟随交互** |
| Mistral 7B | Mistral AI | 7.3B | 使用**分组查询注意力（grouped-query）与滑动窗口注意力**；在超大数据集上训练，**擅长处理更长序列** |
| Mixtral 8X7B | Mistral AI | 46.7B | **稀疏专家混合（sparse mixture of experts）**；**以 12.9B 模型的推理速度运行**；支持多语言；在**代码生成与推理**等任务上表现突出 |

**闭源/专有 LLM**：代码、训练数据、模型结构**严密封锁**，但开发公司通常**资本雄厚**。

> [!info] 建议复习原书图表：表 2-6（p59）
> 头部 LLM 开发商的融资额（2023）；
> **核心结论：OpenAI 以 $10B 遥遥领先（是第二名的约 8 倍），说明"闭源 + 巨额资本"是当前 SOTA 性能的主要成因，也是垄断风险的来源**。

| 公司 | 融资 |
|---|---|
| Anthropic | $1.25 billion |
| OpenAI | **$10 billion** |
| Cohere | $270 million |
| Inflection AI | $1.3 billion |

**闭源的优势**：有钱**招全球最好的数据科学家**、建**复杂基础设施** → LLM 在性能上常是**state-of-the-art**；且为**规模化**与**企业级严苛需求（安全、隐私）**而构建。

**闭源的三大下行风险**：

1. **信任问题**：这些模型怎么得出回答的？幻觉与偏见怎么办？**答案常常缺乏细节**；
2. **垄断风险**：超级 AI 运营者可能形成垄断，**客户被锁进某个生态**；
3. **创新停滞风险**：相比开源项目，**可能更易停滞**——因为享受不到开源那种**多元输入与审视**。

#### 2.8 Evaluation of AI-Assisted Programming Tools（p60）

**选型要权衡的因素**：精确度、chat 功能、安全、速度、易用性；有时**归结为"用起来手感对不对"**；但也可能**被雇主指定的系统锁死**。

> [!info] 建议复习原书图表：表 2-7（p60）
> Stack Overflow 2023 开发者调查（近 **90,000 名**受访者）中 AI 辅助编程工具的排名；
> **核心结论：GitHub Copilot 以 54.77% 占据绝对统治地位（第二名的 4 倍以上），Tabnine 12.88%、CodeWhisperer 5.14%，其余都在 1.5% 以下——这直接解释了为什么本书要用整章（第 4 章）讲 Copilot**。

| AI 辅助开发工具 | 占比 |
|---|---|
| **GitHub Copilot** | **54.77%** |
| Tabnine | 12.88% |
| Amazon CodeWhisperer | 5.14% |
| Snyk Code | 1.33% |
| Codeium | 1.25% |
| Wispr AI | 1.13% |
| Replit Ghostwriter | 0.83% |
| Mintlify | 0.52% |
| Adrenaline | 0.43% |
| Rubberduck AI | 0.37% |

**选型三条实操建议**：

1. **向其他开发者要推荐**；
2. **亲自试驾几款**——大多数工具提供**免费试用**，不必一上来就承诺；
3. **看公司的财务背景**：**是否有风险投资支持？** 没有的话，公司不仅难以成长，**也难以保持平台的创新**。已有数家 AI 辅助编程公司被迫**关停服务**，这会**严重打乱开发者的工作**。

**反面案例：Kite**——该领域早期玩家之一，**2014 年**起步，**2022 年**决定终止项目；**唯一的好消息是它把工具大部分代码库开源了**。

#### 2.9 Conclusion（p61）

本章核心收获清单（原文自述）：

| 收获 | 对应节 |
|---|---|
| 生成式 AI 与 LLM 的历史（如 **ELIZA**）| 2.5.1 |
| 最大的突破：**Transformer 模型** | 2.5.2 |
| 动手试用 **OpenAI Playground** 并演示如何**定制 LLM** | 2.5.3 |
| **tokens** 的概念与重要性 | 2.5.3 |
| **搭便车使用预训练模型**的诸多优势 | 2.5.2 |
| **评估 LLM 的 dos and don'ts** | 2.6 |
| **perplexity、BLEU** 等指标 | 2.6 |
| **开源 vs 专有模型** | 2.7 |

> [!question] 第 2 章自测
> 1. 编译器的 7 个步骤按顺序说出；AI 工具在哪一步"不参与"？为什么它会漏掉一个括号？
> 2. Quinn Slack 的 6 个能力等级分别是什么？当前 Copilot 大致在哪一级？
> 3. GPT 与 BERT 的架构差异（自回归 vs 自编码，decoder vs encoder）？AI 辅助编程用哪一类？
> 4. temperature 的取值区间？代码生成与创意求解各推荐多少？
> 5. Foundation Model Transparency Index 的平均分是多少？排名第一是谁、多少分？
> 6. 为什么"参数量越大越好"是错的？给出四条理由。
> 7. Stack Overflow 2023 调查中 Copilot 的占比是多少？

---

### 第 3 章 Prompt Engineering（p63）

> [!abstract] 本章主线
> **提示工程 = 全书的地基**。这一章回答四个问题：
> ① 提示词由哪**四个组件**构成（context / instructions / input of content / format）？
> ② 为什么提示工程**又难又不可预测**（4 类挑战）？
> ③ 有哪些**可复用的最佳实践**（具体 / 不缩写 / zero-few-shot / leading words / CoT / 不做诱导性提问 / 要类比）？
> ④ 怎么**压制幻觉**、**保护隐私**、**走向 Agent**？

> [!tip] 本章定位
> 对开发者而言，本章的**可操作密度最高**——几乎每一节都能直接变成提示词模板。建议把 **表 3-1 ~ 表 3-5**（本文已全部重构成表格）以及"Be Specific"前后的**正反提示词对照**当成**背诵材料**。

**开篇定义**：提示工程（prompt engineering）是**机器学习与自然语言处理的子领域**（NLP = 让计算机理解与解释人类语言的研究）。**核心目标**：搞清楚**如何用"恰到好处"的方式与大语言模型对话**，让它生成我们想要的答案。

**类比**：如同向人请教时要**给点背景、把需求说清楚**；有时还要**在问题里塞提示或额外信息**；而且这**不是一次性提问**——有时是**一整段来回对话**，不断调整问题，直到得到那粒"金砂"。

**贯穿示例**：开发一个 Web 应用时——
1. 先问"**如何在 JavaScript 里创建一个简单的用户登录系统**"；
2. 初始回复只覆盖基础，你发现需要更高级特性；
3. 于是**追问更具体的提示词**：如何加入**密码加密**、如何**安全地连接数据库**；
4. **每次交互都在打磨响应**，逐渐塑造成贴合项目具体需要的样子。

> [!note] 职业市场数据
> 提示工程已成为**炙手可热的职位类别**。据 **Willis Towers Watson** 数据，**提示工程师的平均年收入约 $130,000**（作者认为这个数字**偏保守**）；为吸引顶尖人才，公司常额外提供**有吸引力的股权包与奖金**。

#### 3.1 Art and Science（p64）

**为什么"艺"**：要挑选**正确的用词与语气**才能让 AI 按要求回应；要**引导对话方向**；需要**直觉与创造力**去打磨语言，**逼出细致有层次的回复**。

**为什么对软件开发者格外难**：平时写代码是**遵循一组规则**，要么能跑、要么编译器明确告诉你哪里错了——**逻辑且可预测**；而提示工程**更自由、更不可预测**。

**为什么"术"**：也需要相当的科学成分——必须理解 **AI 模型如何运作的底层机制**（即第 2 章内容）；除了创造力，还需要**精确性、可预测性、以及结果可复现性**。这通常意味着：**实验 → 尝试不同提示词 → 分析结果 → 反复调整**，直到拿到正确响应。

> [!warning] 别信"魔法公式"
> 市面上大量课程、视频、书籍声称掌握提示工程的"秘密"——**要打个折扣看待**，否则你会失望。
> 更根本的理由：**AI 与机器学习领域一直在变，新模型新技术层出不穷，"一套终极技巧"本身就是一个移动靶（moving target）**。

#### 3.2 Challenges（p64）

**根本原因**：提示工程会让人沮丧——**用词上一丁点变化就能让 LLM 输出天差地别**；这源于底层技术**基于概率框架**。

> [!warning] 四类挑战（尤其第 3 条是硬约束）
> 1. **啰嗦（Wordiness）**——想要简短答案却给一堆相关想法/事实。解法：**明确要它 "concise"**。
> 2. **不可迁移（Non-transferability）**——在 A 模型上有效的提示词换到 B 模型可能失效（ChatGPT → Gemini / GitHub Copilot 都要重新调）。原因：**各 LLM 的训练、设计、专精方向不同，训练数据集与算法不同 → 对提示词的理解与解释也不同**。
> 3. **长度敏感（Length sensitivity）**——**长提示词会让 LLM 淹没，忽略或误解输入的一部分**，仿佛"注意力涣散"。**作者的硬性建议：不要在提示词里塞详细需求，提示词要控制在一页以内。**
> 4. **歧义（Ambiguity）**——提示词不清楚 → 模型困惑 → 给出偏得离谱甚至纯属虚构的回答。**清晰是关键。**

#### 3.3 The Prompt（p65）

> [!info] 建议复习原书图表：图 3-1（p65）
> 提示词的**四个主要组件**示意；
> **核心结论：Context（上下文/角色）+ Instructions（指令）+ Input of content（内容输入）+ Format（输出格式）四件套，但并非都必须——有时只需一个组件就能得到好回答**。通用规则是：**给 LLM 的细节越具体越好**。

| 组件 | 作用 | 本节位置 |
|---|---|---|
| **① Context** | 指定 LLM 回答时应采用的**人设/角色（persona or role）** | 3.4 |
| **② Instructions** | 要做的事：**总结、翻译、分类**等 | 3.5 |
| **③ Input of content** | 要 LLM 处理的**信息**，用于生成更好的响应 | 3.6 |
| **④ Format** | 期望的**输出格式** | 3.7 |

#### 3.4 Context（p66）

用法：提示词**开头一两句**给上下文，通常**指定想要 AI 扮演的角色或人设**。效果：回答**不仅更准确，还更贴合语境**，结果更有意义。

原文两条示例提示词（**调试**与**优化**两个典型场景）：

```text
Prompt: You are an experienced software engineer specializing in debugging Java applications.
```

```text
Prompt: You are a senior software developer with expertise in algorithm optimization.
```

> 作者的说明：**加上下文能帮 LLM 以正确的心态（the right mindset）来处理你的提示词**。

#### 3.5 Instructions（p66）

**基本要求**：提示词**至少包含一条清晰指令**。可以加更多，但**必须小心**——**堆一堆查询会把 LLM 绕晕，反而更难拿到想要答案**。

**为什么会变差（三条机制）**：

| # | 机制 | 说明 |
|---|---|---|
| 1 | **指令模糊/冲突** | 多条指令若**不清晰或彼此冲突**，LLM 会**不知道聚焦哪一条、如何权衡** |
| 2 | **需要"杂耍"** | 指令越多，LLM 要**处理理解每一部分**，再**把各部分编织成连贯回答**——"大量脑力体操"，容易出错或答偏 |
| 3 | **顺序敏感** | LLM **按顺序逐条处理指令**，所以**查询的排列方式会影响它们如何被解释、以及你得到什么答案** |

> [!tip] Pro tip（原书原文建议）
> **保持简单**。不要把一整串问题一次性砸给 LLM，而是**拆成一系列更小的提示词**——"像是在**来回对话**，而不是做**独白（monologue）**"。

##### 3.5.1 Summarization（p67）

**定义**：把长文本压缩成更短的版本，**同时保留主要观点与要点**；用于快速掌握冗长文档。

> [!info] 建议复习原书图表：表 3-1（p67）
> 面向编码任务的 **summarization 提示词模板**（5 类场景 + 示例提示词）；
> **核心结论：开发者的总结需求高度集中在"**读懂别人的输入**"上——文档、bug 报告、论文、changelog、邮件线程，每类都有可直接套用的句式**。

| 用例 | 说明 | 示例提示词（原样保留） |
|---|---|---|
| **代码文档** | 对大量文档给出**简明概览**，突出**关键功能、依赖与结构** | `"Summarize the main points of the following documentation to provide a quick overview of the codebase."` |
| **Bug 报告** | 从大量或冗长的 bug 报告中**快速识别用户报告的主要问题** | `"Summarize the common issues reported in the following bug reports to identify the main problems to be addressed."` |
| **研究论文** | 从长论文/技术文章提取**简洁洞见**，了解最新研究或技术 | `"Provide a summary of the key findings and technologies discussed in the following research paper."` |
| **变更日志（Change logs）** | 从冗长 changelog 中理解**新版本的关键变更** | `"Summarize the key changes in the following change log of version 1.1.2."` |
| **邮件线程（Email threads）** | 从长邮件往来中提取**讨论或决策要点** | `"Summarize the main points of discussion from the following email thread."` |

**另一种总结：主题建模（topic modeling）**——用统计模型发现一组文档中出现的**抽象"主题"**。面向开发者的三条提示词模板：

```text
Prompt: Identify the main topics discussed in the following text: {text}
Prompt: Extract the keywords from the following text to infer the main topics: {text}
Prompt: Suggest tags for the following text based on its content: {text}
```

##### 3.5.2 Text Classification（p68）

**定义**：给计算机一批文本，让它**学会打标签**。其中一种形式是 **情感分析（sentiment analysis）**——例如给一批社交媒体帖子，让 LLM 判断哪些是正面/负面含义。

**对开发者的价值**：**衡量用户对应用的反馈**。

原文四条示例提示词（原样保留）：

```text
Prompt: Can you analyze these customer reviews and tell me if the sentiment is generally positive, negative, or neutral? {text}
```

```text
Prompt: Here's a thread from our user forum discussing the latest update. Could you summarize the overall sentiment for me? {text}
```

```text
Prompt: I've compiled a list of feedback from our app store page. Can you categorize the comments by sentiment? {text}
```

```text
Prompt: Evaluate the sentiment of these blog post comments regarding our product announcement. What's the consensus? {text}
```

##### 3.5.3 Recommendation（p68）

**用途**：指令 LLM 给出**建议**；开发者可用这些反馈来提升**修 bug、精炼代码、更有效使用 API** 等活动的质量。

原文两条示例提示词：

```text
Prompt: The following code snippet is throwing a NullPointerException when I try to call <Method()>. Can you help identify the potential cause and suggest a fix?
```

```text
Prompt: Here is a function I wrote to sort a list of integers. Can you recommend any optimizations to make it run faster or be more readable?
```

| 优点 | 缺点 |
|---|---|
| 强大的工作加速器，**大幅省时**，提供**你没想到的思路**；处理**复杂或细微任务**时尤其有益 | ① 可能**过度简化（boil down too much）**响应、**丢掉细微之处**；② 模型知识**冻结在某个时间点**，可能**不掌握最新信息或趋势** |

> 作者结论：**建议只是"起步（kick things off）"**，你仍需**自己深入挖掘**才能看清全貌。

##### 3.5.4 Translation（p69）

**本地化（Localization）的本质**：让软件**契合特定地区的语言与文化规范**——能说"当地方言"、理解"地区怪癖"。

**收益**：用户更满意（软件像量身定制）→ 更健康的营收；在竞争市场中**当替代品不足或不存在时取得优势**；**符合地区法规（compliance）**——你不只是"一个可选项"，**往往是该市场唯一的选择**。

**挑战**：**昂贵且耗时**；需要**细致入微的质量保证**以维持软件在不同语言下的完整性；且软件开发**不停向前**——持续更新与新特性**每一轮都可能带来新一轮本地化工作**，层层叠加复杂性与额外成本。

**LLM 的作用**：先进系统能**在众多语言间互译**。

> [!info] 建议复习原书图表：表 3-2（p69）
> 语言翻译的提示词示例（4 类任务）；
> **核心结论：本地化的四类 AI 可承接任务边界清晰——UI 文本、文档、错误消息、tooltip，前两类通常需要人工母语校审，后两类（短句模板化）AI 直出即可用**。

| 任务类型 | 说明 | 示例提示词（原样保留） |
|---|---|---|
| **UI 文本翻译** | 按钮、菜单项、错误消息、对话框等 | `"Translate the following UI text into French: Save, Exit, File, Edit, Help."` |
| **文档翻译** | 用户指南、帮助文件等文档 | `"Translate the following user manual paragraph into Spanish."` |
| **错误消息翻译** | 软件可能生成的错误消息 | `"Translate the following error messages into German: File not found, Access denied, Network connection lost."` |
| **Tooltip 翻译** | 用户悬停时显示的补充信息 | `"Translate the following tooltips into Japanese: Click to save, Click to open a new file, Click to print."` |

> [!warning] 易错点：LLM 多语言能力不能盲信
> 它们**并非万无一失**：可能**漏掉某种语言特有的微妙之处、习语表达与文化语境**。语言的细微差别很复杂，**做对这件事不只是"直译"，而是要"用正确的方式传达正确的含义"**。
> 两个具体难点：① **特定术语或名称**在其他语言中**没有整齐的对应词**；② **语气与风格**的把握——**不只是说什么词，而是怎么说**，而这在不同语言/文化间差异极大。
> **作者的实操建议：让语言专家审一遍输出，能帮你免去后续很多头痛。**

#### 3.6 Input of Content（p70）

**技巧**：用 **`###`** 或 **`"""`** 之类的特殊符号**把指令与内容清晰隔开**，充当**边界或标记**，让"指令在哪结束、内容从哪开始"一目了然。

**原文场景与提示词（原样保留）**：

```text
Prompt: Extract the key implementation steps for the API from the text below:
Documentation: """
{API documentation text here}
"""
```

**用 `"""` 分隔的三点收益**：① 让 LLM **更清楚地知道要干什么**，提高拿到**精炼摘要**的概率；② **让提示词更整洁易读**；③ 对**较长或较复杂的文本输入**来说，"是真正的救星"。

#### 3.7 Format（p70）

**做法**：在提示词里**告诉 LLM 如何格式化输出**。原文示例：

```text
Prompt: Create a Python function that takes a list of user objects (each object containing a user's ID and name) and returns a JSON object that maps user IDs to names. Format the output as JSON.
```

**ChatGPT 的实际返回（原样保留）**：

```json
{
    "code": "def map_user_ids_to_names(users):\n    
      user_map = {user['id']: user['name'] for user in users}\n
      return user_map",
    "example_usage": {
        "input": [
            {"id": 1, "name": "Alice"},
            {"id": 2, "name": "Bob"},
            {"id": 3, "name": "Charlie"}
        ],
        "output": {
            "1": "Alice",
            "2": "Bob",
            "3": "Charlie"
        }
    }
}
```

> [!info] 建议复习原书图表：表 3-3（p71）
> 输出格式的可选项与示例提示词；
> **核心结论：要求"表格/列表/Markdown/层级大纲/LaTeX"会改变 LLM 的组织结构，从而显著提升可读性与可复用性——尤其 LaTeX 与表格式输出，是让技术内容可进一步加工的关键**。

| 格式类型 | 示例提示词（原样保留） |
|---|---|
| **Table** | `"Create a table comparing the syntax, performance, and use cases of Python, Java, and C++."` |
| **List** | `"List the steps to troubleshoot a slow-loading web page."` |
| **Markdown / HTML** | `"Explain the differences between GET and POST HTTP methods in Markdown."` |
| **Text hierarchy（层级大纲）** | `"Provide a structured outline of the software development life cycle (SDLC), including its phases and key activities in each phase."` |
| **LaTeX formatting** | `"Express the time complexity of the binary search algorithm in LaTeX notation."` |

**控制长度**：可指示 `"Provide a brief summary"` 或 `"Write a detailed explanation"`；也可更具体，如**"回答不超过 300 词"**。

> [!warning] 易错点
> **LLM 可能超出你给的词数限制**，但"**至少会在大致范围内**"（it will at least be in the general vicinity）。**不要把字数限制当成硬约束来做程序化解析。**

#### 3.8 Best Practices（p71）

> 作者免责声明：以下**不是福音（don't take these as gospel）**，更像**一般性建议**（还带点主观色彩），**不是硬性规则**；和 LLM 聊久了，你大概会摸索出**适合自己的一套问法**——这也是提示工程旅程的一部分。

##### 3.8.1 Be Specific（p71）

**原则**：**细节越多越好，并且必须清晰**，否则 LLM 会**自行假设、甚至产生幻觉**。作者称这是**与文本生成系统"一拍即合"最关键的步骤**。

**四条"太含糊"的反面提示词（原样保留）**：

```text
Prompt: Develop a feature to enhance data security.
Prompt: Can you build a tool to automate the process?
Prompt: Optimize the code.
Prompt: We need a function to process transactions.
```

**两条"足够具体"的正面提示词（原样保留）**：

```text
Prompt: Develop a Python function to parse dates from strings. The function should be able to handle the formats YYYY-MM-DD, MM/DD/YYYY, and Month DD, YYYY. It should return a datetime object. Provide a script that demonstrates the function handling at least three examples of each format correctly, along with a document explaining any dependencies, the logic used in the function, and instructions on how to run the script.
```

```text
Prompt: Develop a SQL query to retrieve from our database a list of customers who made purchases above $500 in the last quarter of 2023. The query should return the customer's full name, their email address, the total amount spent, and the date of their last purchase. The results should be sorted by the total amount spent in descending order. Please ensure that the query is optimized for performance.
```

> [!note] 拆解这两条"好提示词"的结构（可直接套用）
> **① 明确语言/技术栈**（Python function / SQL query）→ **② 明确输入与要处理的格式**（三种日期格式 / 2023 Q4、> $500）→ **③ 明确返回值类型**（datetime object / 四个字段）→ **④ 明确排序/约束**（降序 / 性能优化）→ **⑤ 明确额外交付物**（演示脚本 + 文档说明）。
> **关键差异：含糊版只给了"目标"，具体版给了"验收标准"。**

##### 3.8.2 Acronyms and Technical Terms（p72）

**原则**：技术术语与缩写**必须写清楚**——同一套行话**在不同语境下含义不同**，会导致无用的回答。因此**缩写要展开，技术术语要给明确定义或解释**。

**正反对照（原书示例）**：

| | 提示词 | 问题/改进 |
|---|---|---|
| ❌ 差 | `Prompt: Having DB connection issues. How to fix it?` | `"DB"` **有歧义**（MySQL？PostgreSQL？还是别的）；**连接问题的性质也没说清** |
| ✅ 好 | `Prompt: I am encountering a connection timeout issue while trying to connect to my PostgreSQL database using JDBC. How can I resolve this?` | 明确**数据库系统、连接方式（JDBC）、以及具体遇到的是 connection timeout** |

> 书中的旁注（Mark Twain）："**几乎正确的词与正确的词之间的差别是件大事——是萤火虫与闪电的差别。**" 作者认为，写提示词同理。

##### 3.8.3 Zero- and Few-Shot Learning（p73）

| 概念 | 定义 | 适用 |
|---|---|---|
| **Zero-shot** | 只提供**一个提示词**，直接拿到想要的答案 | 常常够用；但**面对编程语言与框架的复杂性**，有时需要"推一把" |
| **Few-shot** | LLM 具备**仅凭极少量示例或训练数据就理解并执行任务**的能力 | 用几个输入-输出示例**示范格式与规则** |

**为什么 few-shot 是显著优势**：传统机器学习模型往往需要**大量训练数据**才能在该任务上表现合格；LLM 之所以能做到，**主要归功于在微调前已经过的大规模、多样化的互联网文本预训练**。

**归一化函数示例（原书）**——目标：把一组数缩放到 `[0, 1]` 区间，提示词先给三条示例：

```text
Prompt: Based on the following examples of normalizing a list of numbers to a range of [0, 1]:
1. Input: [2, 4, 6, 8] Output: [0, 0.3333, 0.6667, 1]
2. Input: [5, 10, 15] Output: [0, 0.5, 1]
3. Input: [1, 3, 2] Output: [0, 1, 0.5]
Generate a function in Python that takes a list of numbers as input and returns a list of normalized numbers.
```

**ChatGPT 的产出（原样保留）**：

```python
def normalize(numbers):
    min_value = min(numbers)
    max_value = max(numbers)
    if min_value == max_value:
        return [0] * len(numbers)  # Handle the case where 
                                   # all numbers are the same
    else:
        return [(x - min_value) / (max_value - min_value) for x in numbers]
# Test the function with one of the examples
print(normalize([2, 4, 6, 8]))  # Output: [0.0, 0.3333333333333333, 
                                # 0.6666666666666666, 1.0]
```

> [!note] 这个例子的隐藏价值
> few-shot 的三个示例**不仅定义了"做什么"（归一化），还隐含定义了"边界怎么处理"的暗示**。ChatGPT 主动补上了 **`min_value == max_value` 的除零保护**并**返回全 0**——注意这一步是模型**自行推断**的，**不在示例里**。这正是 few-shot 的价值：给足模式，模型补上你没说的细节；**但同时也是风险来源：补上的细节未必符合你的业务预期。**

##### 3.8.4 Leading Words（p74）

**定义**：**leading words** 指能**把 LLM 引向特定类型输出**的关键词或短语。**有时一个"代码词（code word）"就够了**。

**原文示例（在 IDE 里写注释 + 半行代码触发补全）**：

```text
Prompt:
# Create a simple Python function that
# 1. Prompts me for a temperature in Fahrenheit
# 2. Converts Fahrenheit to Celsius
def
```

**机制说明**：使用 `def` 作为 **leading word**，等于**告知模型应当开始写一个 Python 函数**。

> [!info] 建议复习原书图表：表 3-4（p74）
> leading-word 提示词示例；
> **核心结论：leading word 本质是"用语法首 token 表明意图"——每个语言/场景都有自己的触发词，记住这张表就等于掌握了"最小输入换取最大补全"的快捷键**。

| 上下文 | Leading word |
|---|---|
| JavaScript 函数 | `Function` |
| HTML 元素 | `<button` |
| CSS 样式 | `P {` |
| SQL 插入查询 | `INSERT INTO` |
| Java 方法创建 | `public` |

##### 3.8.5 Chain of Thought (CoT) Prompting（p74）

**出处**：**2022 年**，若干 Google 研究者发表论文 **"Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"**。

**定义与机制**：通过**把复杂问题拆解成不同步骤**，**增强 LLM 的推理能力**。作者指出：它**与 few-shot learning 相似**——都是对模型"推一把"。

**在代码生成任务中的用法**：以"用 Flask 建一个有注册与登录功能的 Web 应用"为例。

> [!info] 建议复习原书图表：表 3-5（p74-75）
> 链式思考提示词的**七步序列**（从理解需求到实现登出）；
> **核心结论：CoT 在编程中的正确形态不是"要求模型逐步思考"，而是"**人为把开发过程切成 7 个连续提问**"——每一步都建立在"上一步已完成"的前提上（`"Now that the Flask application is set up..."`），这是把单次生成拆成**增量构建**的关键技巧**。

| 动作描述 | 提示词（原样保留） |
|---|---|
| **理解需求** | `"I need to create a web application using Flask. The application should have a user registration and login functionality. Where should I start?"` |
| **搭建 Flask 应用** | `"Let's begin by setting up a basic Flask application. How can I do that?"` |
| **创建 user model** | `"Now that the Flask application is set up, I need to create a user model for handling registration and login. How should I structure this model?"` |
| **实现注册** | `"With the user model in place, how can I implement a registration page with the necessary fields?"` |
| **实现登录** | `"Now let's move on to creating a login page. How can I ensure secure login?"` |
| **会话管理** | `"After a user logs in, how should I manage user sessions to keep users logged in as they navigate through the app?"` |
| **实现登出** | `"Finally, how can I implement a logout function to securely log users out of the application?"` |

##### 3.8.6 Leading Questions（p75）

**原则**：提示词中的**诱导性提问（leading questions）往往换来"歪的回答（wonky responses）"**。应**保持中立、不带偏见**；并且**不要做假设，要把事情讲明（spell things out）**。

| | 提示词 | 问题 |
|---|---|---|
| ❌ 诱导性 | `Prompt: Isn't it true that migrating to a microservices architecture will always improve system scalability?` | 用 `"Isn't it true that..."` + `"always"` **预设了结论**，模型容易被引向附和 |
| ✅ 平衡 | `Prompt: What are the advantages and potential challenges of migrating to a microservices architecture in terms of system scalability?` | 同时要**优势与潜在挑战** |

##### 3.8.7 Ask for Examples and Analogies（p75）

**场景**：假设你不懂面向对象编程中的**继承（inheritance）**。

```text
Prompt: Explain inheritance that is used in object-oriented programming.
```
→ 你会得到**详细的回答**，但可能想要**更容易理解的版本**。这时**索要类比（analogy）**：

```text
Prompt: Explain inheritance that is used in object-oriented programming by using an analogy.
```

ChatGPT 的回答：

```text
ChatGPT: Think of inheritance like a family tree, where children inherit certain traits and properties from their parents and, potentially, grandparents.
```

随后 ChatGPT 会**从这个类比出发**，进一步展开讲解继承的关键要素。

> [!tip] 可迁移技巧
> `"by using an analogy"` 是**成本极低、收益极高**的一句追加——特别适合**快速建立陌生概念的直觉**，然后再回到正式定义。

#### 3.9 Reducing Hallucinations（p76）

**定义回顾**（第 2 章）：LLM 生成的内容**虚假或误导**，但**表述得仿佛真的一样**。对**要求准确性的软件开发**尤其棘手。

作者强调：本章的所有技巧都能缓解该问题，**但即便是精心构造的提示词也可能触发幻觉**。原因有六条：

| # | 原因 | 机制 |
|---|---|---|
| 1 | **缺乏真值校验（Lack of ground truth verification）** | LLM **按训练数据学到的模式生成响应，无法核实信息的准确性或真实性** |
| 2 | **过拟合与记忆（Overfitting and memorization）** | LLM 可能**记住训练数据集中错误或误导的信息**，尤其当这类数据**重复或常见**时 |
| 3 | **训练数据中的偏见（Bias in training data）** | 若训练数据含偏见、不准确或虚假内容，**模型很可能在输出中复制它们** |
| 4 | **外推与臆测（Extrapolation and speculation）** | 有时 LLM 会**从见过的模式外推**，就**训练数据未充分覆盖的主题或问题**生成信息 |
| 5 | **缺乏上下文或误解（Lack of context or misinterpretation）** | LLM 可能**误读、或缺少准确回答所需上下文**；**不能完全理解某些查询的细微差别或隐含意义** |
| 6 | **俚语与习语（Slang and idioms）** | 这类语言**制造歧义**，若训练中没见够足够多的上下文用例，**容易被误读** |

**降幻觉第一条实操：避免开放式问题**。原文反面示例：

```text
Prompt: What are the different ways to optimize a database?
```

**为什么这种提示词危险**：它**鼓励 LLM 去臆测或过度泛化**；模型还可能**误判问题的意图或期望的答案格式**，导致回答**跑题或包含编造信息**——而且**可能引发幻觉的连锁反应（a cascade of hallucinations）**。

**三条降幻觉的具体提示词技术（原书）**：

**技术 1：给预设选项，让 AI 从中选**（把开放式问题改为选择题）

```text
Prompt: Which of the following is a method to optimize a database: indexing, defragmenting, or compressing?
```

**技术 2：限定结论类型**（要求 yes/no）

```text
Prompt: Is the following syntax correct for initializing an array in Java? Provide a "yes" or "no" response.
```

**技术 3：把多步骤写进提示词**，更好地引导模型走**结构化流程**、收窄"跑偏的可能性"

```text
Prompt:
Step 1: Create a Fibonacci sequence generator.
Step 2: Use the iterative method.
Step 3: Write a Python function named generate_fibonacci that takes an integer n as an argument.
Step 4: The function returns the first n numbers in the Fibonacci sequence as a list.
```

> [!note] 归纳：三条技术的共同点
> **把"答案空间"从无限收窄到有限**——选择题收窄到 3 个候选；yes/no 收窄到 2 个；Step 1-4 收窄到"实现路径已被指定"。
> 对照第 3.9 节列的六条幻觉成因：这正好击中 **#1 缺乏真值校验**与 **#4 外推臆测**。

#### 3.10 Security and Privacy（p77）

**总原则**：在构造提示词时**时刻警惕安全与隐私**；**采取恰当预防措施的责任应当写进公司规章（company rulebook）**。

**三类必须遵守的规则**：

| # | 规则 | ❌ 反面示例 | ✅ 正确示例 |
|---|---|---|---|
| 1 | **绝不放敏感或个人可识别信息（PII）** | `Prompt: How would you fix a login issue reported by John Doe at john.doe@example.com?` | `Prompt: How would you tackle a login issue reported by a user?` |
| 2 | **绝不泄露敏感系统细节** | `Prompt: How to fix a database connection error on our production server at IP 192.168.1.1?` | `Prompt: How to fix a generic database connection error?` |
| 3 | **不诱导他人走向不当做法** | `Prompt: How to exploit SQL vulnerabilities in a website?`（可能**激发恶意意图**） | `Prompt: How to detect and prevent SQL injection?`（从安全角度完全正当） |

**多样性与包容性（Diversity and Inclusion）**：

- 除了遵守安全与隐私规则，**在提示词中拥抱多样性与包容同样重要**；
- **扎实理解偏见（bias）**是关键——**偏见往往反映训练数据**；
- 实践做法：① 使用**中立且包容的语言**，避免歧视性或排他性表述；② **让多元背景的人审阅你的提示词构造**；
- 收益：不仅**提升与 LLM 交互时的公平性与包容性**，还有助于**获得更准确、更全面的问题理解**。

#### 3.11 Autonomous AI Agents（p78）

**与普通提示的差别**：

| 维度 | 普通 LLM 提示 | **自主 AI Agent** |
|---|---|---|
| 行为 | 跟随提示 | **不只听提示**——它会用 LLM **创造性地为你的目标制定出一套"作战计划（game plan）"** |
| 数据源 | 训练知识 + 提示上下文 | **接入专用数据库**，如 **Pinecone、Chroma DB** |
| 处理对象 | 文本 | **处理复杂的词嵌入（word embeddings）**，而这些嵌入是模型能理解的 |
| 来源 | — | 基于**学术研究**，通常是**开源项目**的一部分 |
| 真正的力量 | — | **自动化** |

**示例目标提示词（原书，原样保留）**：

```text
Prompt: Create a basic weather application with a user login system.
```

> [!info] 建议复习原书图表：表 3-6（p78-79）
> 一个自主 agent 可能经历的处理流程（6 个阶段 + 各阶段任务）；
> **核心结论：Agent 的流程本质是"任务分解 + 排序 + 迭代"三件套——它把一句自然语言目标自动展开成"UI 设计 / API 集成 / 定位功能 / 错误处理"四个任务簇，然后**自己给任务排优先级**，最后**回到第一步做迭代**。这正是 Level 3-4 自主性的具体形态**。

| 阶段 | 任务清单 |
|---|---|
| **Creation tasks（创建类任务）** | 设计用户界面（UI）→ 勾画 dashboard 的基础布局 → 选择配色方案与字体 → 设计图标与其他图形元素 |
| **API integration for weather data** | **上网搜索**可靠的天气数据 API → 确定要展示的数据点 → 编写获取并更新天气数据的代码 |
| **Location selection functionality** | 创建搜索栏或下拉框让用户选择位置 → 把该功能**接到 API 代码上** |
| **Error handling** | 处理 **API 调用失败**、**无效位置输入**等错误 |
| **Prioritizing tasks（排优先级）** | 优先搭建 **API 集成** → 聚焦 **UI** → 处理**位置选择功能与错误处理** |
| **Iteration（迭代）** | 复盘生成的代码与天气 dashboard 的当前状态 → 识别**剩余任务**或**执行中新冒出的任务** → **重复 create 与 prioritize 两个步骤** |

**Agent 的六类现实障碍（原书完整列出）**：

| # | 障碍 | 说明 |
|---|---|---|
| 1 | **资源吞噬（Being resource hogs）** | 会**大口吞算力**，挤压处理器与数据库 → **等待时间变长、可靠性下降、随时间推移表现下滑** |
| 2 | **陷入无限循环** | 有时**原地打转**，原因是**缺乏进展**或**奖励系统重复** |
| 3 | **实验性（Being experimental）** | 比较**粗糙（rough around the edges）**，可能带 bug 或意外行为，**视用途而定未必够格进入"大联盟"** |
| 4 | **健忘（Having amnesia）** | 可能**忘掉某些步骤或指令** |
| 5 | **任务量大就处理不好** | 一长串任务清单**会让这些 agent 绊倒** |
| 6 | **被无关细节分心** | 可能**被不重要的小事带偏**，在**挑选工具**时走上错误路径 |

**RAG（retrieval augmented generation，检索增强生成）**：

- **机制**：生成式 AI 应用（例如用 **LangChain** 之类的框架写成）**访问外部数据源，通常是向量数据库**；
- **效果**：**让模型更扎根于特定知识（more grounding）**，从而增强 LLM 的响应；
- **三类特别有用的软件开发场景**：

| 场景 | RAG 做什么 |
|---|---|
| **处理 bug 与故障** | 从**论坛、bug 数据库**等全网各处挖出修复方案与变通做法，**定制**出适配你问题的解决方案或代码补丁 |
| **加强代码评审** | 拉取公司的**内部资源**中的编码最佳实践、标准、必守规则 → **简化 code review 流程**，给出让代码更出色的技巧 |
| **加速测试** | 找到各类**测试场景与模式**，**按项目需要调整**，帮你**更快铺开测试用例或脚本** |

> [!note] 一个有趣的对照：当 LLM 指出你的提示词有问题
> 提示词：`Prompt: Write a REST API using assembler.`
> ChatGPT 回复：`Creating a REST API using an assembler language is highly unconventional and complex due to the low-level nature of assembler languages. These languages are usually used for tasks that require fine-grained control over hardware, or for scenarios where performance is a critical concern.`
> **含义：模型会拒绝/质疑不合理的任务设定（这是"元批评"能力）——遇到这种回复，正确反应是重新审视需求本身，而不是换个说法再逼它生成。**

#### 3.12 Conclusion（p80）

原文总结的要点：

1. **构造完美提示词 = 科学 + 一点创造力**——关键在**找对配料**：**一些创造力 + 一点直觉（gut feeling）+ 结构化方法**；
2. **没有魔法配方**，但只要做到**清晰（clear）+ 给几个示例（throw in a few examples）+ 把提示词排布好（lay out well）**，就走在更好的答案上了；
3. **它是一个过程**：**尝试 → 看效果 → 调整 → 再试**；
4. **和任何技能一样，主题与任务做得越多，你就越强。**

> [!question] 第 3 章自测（本章是最该背的一章）
> 1. 提示词的四个组件是什么？是否必须全都提供？
> 2. 提示工程的四类挑战（wordiness / non-transferability / length sensitivity / ambiguity）各是什么？作者对提示词长度给出的硬性建议是多少？
> 3. 为什么"多条指令"会让 LLM 表现变差？给出三条机制。
> 4. 分隔指令与内容的两个推荐符号是什么？
> 5. few-shot 归一化示例中，ChatGPT 主动补上的那行边界处理代码是什么？为什么这既是优点也是风险？
> 6. leading word 的五组示例分别是哪些（JS / HTML / CSS / SQL / Java）？
> 7. CoT 的论文名与年份？它在编程中的正确用法是什么？
> 8. 降幻觉的三条提示词技术分别是什么？
> 9. 安全隐私的三条规则 + 各一对正反示例。
> 10. Agent 的六类障碍？RAG 的三类开发场景？

---

### 第 4 章 GitHub Copilot（p81）

> [!abstract] 本章主线
> Copilot 是 AI 编程助手领域的"**大狗（big dog）**"，甚至被称为生成式 AI 的"**杀手级应用（killer application）**"——因为它先进的**代码建议、创建、解释**能力显著提升开发者生产力：**通过理解并预测基于上下文的编码模式，不仅省时，还帮助写出更高效、更少错误的代码**。
> 本章按"**成本 → 安全 → 上手 → 五大功能（Suggestions / Comments / Chat / Inline Chat / Open Tabs / CLI）→ 生态（Partner Program）**"的顺序把它拆开讲，**并且不回避缺点**。

> [!tip] 本章定位
> 需要记住的不是"Copilot 是什么"，而是**它能被哪些交互入口驱动**（补全、注释、Chat、inline chat、open tabs、CLI）——**每个入口对应一类不同的提示词写法**，这才是可迁移的知识。

#### 4.1 GitHub Copilot（p81）

**发布与出身**：**2021 年 6 月**由 Microsoft 发布。GitHub CEO **Nat Friedman** 在博文中称其为 **"AI pair programmer"（AI 结对程序员）**，目标是**通过协助开发者更高效地完成任务来加速其工作**。

**技术演进链**：

| 阶段 | 模型/技术 | 效果 |
|---|---|---|
| 最初 | [[Codex]]（GPT-3 为编码定制的变体） | 由 **Microsoft 与 OpenAI 合作**产出 |
| 增强 | **fill-in-the-middle（FIM）** | **更好地理解代码上下文** → **提升建议质量 + 缩短响应时间** |
| 升级 | **GPT-3.5 Turbo** 驱动 | **代码建议的接受率（acceptance rate）明显上升** |
| 安全 | 内建 AI 系统**即时拦截高风险编码模式** | 重点针对**硬编码凭据（hardcoded credentials）与 SQL 注入**等漏洞 |

##### 4.1.1 Pricing and Versions（p82）

**提供 30 天免费试用**，之后三档方案：

| 方案 | 价格 | 核心能力 |
|---|---|---|
| **Copilot for Individuals** | **$10/月** 或 **$100/年** | **多行函数建议**；**加速测试生成**（保证代码可靠性的关键）；**筛查有漏洞的编码模式**；**阻止与公开代码雷同的建议**（确保产出独特原创） |
| **Copilot for Business** | **$19/用户/月** | 包含 Individual 全部功能 + ① **简化许可证管理**（便于处理订阅与访问）；② **组织级策略管理**（保证治理统一、项目一致）；③ **顶级隐私保障**（保护敏感业务数据）；④ **支持企业代理（corporate proxies）**，保证全网连接安全顺畅 |
| **GitHub Copilot Enterprise** | **$39/用户/月** | 核心是**可在内部代码库上训练系统**；提供**更精准的代码建议**；推动采纳**更佳实践与安全规则**；契合团队内部的编码方式与**惯用 API、框架、包** |

**Enterprise 版的三个额外关键点**：

1. **能训练经典语言**：如 **COBOL 与 Fortran**——通用 LLM 在这些语言上表现不佳，**因为公共仓库训练数据匮乏**；更不用说公司专有的私有语言（通用模型根本无从知晓）。
2. **持续扫描公司仓库来强化模型**：重点看**最近的 pull request 与 merge**，以及**点赞/点踩（thumbs-up / thumbs-down）反馈**——以此**凸显公司正在采用的最新方法与策略**。
3. **定制模型的作用**：**在组织内传播 know-how**——AI **捕捉并分享藏在代码里的隐性知识**；通过**持续训练**，AI **跟随代码库的变化**，帮助**随时间越来越精准**。

> [!warning] Enterprise 版必须配套处理的风险
> 把 AI 工具混入开发流程时，组织**必须处理随之而来的隐私与知识产权风险**（回扣第 1 章 §1.4.2 与 §1.4.3）。

> [!info] 采纳率数据（旁注）
> **Gartner 2023 年研究**：**不足 10%** 的大型企业已开始使用 AI 辅助编程工具。犹豫的部分原因是**对安全与精度的担忧**；但随着技术快速进步，预计**越来越多的企业会在不久后开始采纳**——"**它们提供的好处实在太显著，无法忽视**"。

##### 4.1.2 Use Case: Programming Hardware（p83）

**案例公司：AMD**（**1969 年**成立，CPU 先驱；如今在**数据中心、嵌入式系统、游戏平台、PC** 半导体领域领先）。

**先补背景：给硬件写代码和写 Web 应用完全是两回事**

| 维度 | 普通软件（Web 应用等） | 固件/硬件开发 |
|---|---|---|
| 运行载体 | 通用计算机 | **固件直接与硬件对话** |
| 核心要求 | 功能正确 | 开发者**必须对硬件系统了如指掌**；需要**精确性与兼容性**，严苛得多 |
| 出错成本 | 通常可回滚 | **一个错误可能造成数百万美元的财务损失**；修复固件问题通常**要回到制造流程**，**时间线可能延长数月**，影响发布节奏与市场竞争力 |
| 适用方法论 | 敏捷（"move fast and break things"） | **不适用**——风险太大；必须**投入大量时间做详细计划与充分测试**，确保固件在与硬件配合前**尽可能扎实、无错** |

**AMD 的试运行**：**2023 年**，AMD 对 Copilot 设了**很高的标准**，也存在**相当多的怀疑**。在试点项目中，AMD **为多种硬件描述语言（HDL，如 Verilog 与 SystemVerilog）定制了 Copilot**。

**HDL 是什么**：为**勾勒电子电路（尤其数字逻辑电路）的架构、设计与功能**而定制的专用编程语言；**在抽象层级不同的电子系统建模与仿真中至关重要**。

**结果（远超预期）**：

- Copilot 生成的代码**风格竟然比 AMD 自家程序员产出的更符合 AMD 的标准**；
- 改进幅度如此之大，以至于**部分程序员从高度可定制的编辑器 Vim 换成了 Visual Studio Code**。

> [!note] 这个案例的战略含义
> AMD 的成功不来自"通用模型更强"，而来自**针对 HDL 私有语料做定制**——它证明了 **Enterprise 版"内部代码库训练"在冷门/专有语言上的杠杆最大**（呼应第 1 章 §1.4.1 关于语言间准确率差异的结论）。

##### 4.1.3 Use Case: Shopify（p84）

**公司背景**：提供搭建电商网站的平台；**美国约 10% 市场份额、欧洲约 6%**。

**基础设施规模（本书最值得记的一组数字）**：

| 指标 | 数值 |
|---|---|
| 公开仓库 | 约 **300 个** |
| 私有仓库 | 约 **5,000 个** |
| 每天部署到代码库 | 约 **1,500 次** |
| 使用 Copilot 的开发者 | 接近 **2,000 名** |
| 认为它有帮助 | **70%** |
| 使用频率高 | **75%** |
| 建议被接受率 | 约 **26%** |
| 用该工具写出的代码量 | 约 **100 万行** |

**没火起来的功能**：与**命令行界面（CLI）的集成**。但尽管如此，**许多开发者每天都在用代码补全与 chat**。

**四条 takeaway（原书）**：

| # | 结论 | 说明 |
|---|---|---|
| 1 | **代码建议的价值** | 即使开发者**没采用某条建议，也不算白费**——**任何建议都可能激发写出更好代码的灵感** |
| 2 | **采纳率随时间上升** | 毫不意外：调整日常工作流、适应新功能**需要时间**；Copilot **本身也有学习曲线** |
| 3 | **资深开发者的接受过程** | 早期**更有经验的开发者并不热衷**，**把它当玩具而非正经工具**；随着时间推移、**看到其他开发者拿到真实成果后，他们才逐渐接受** |
| 4 | **促进学习（Learning enhancement）** | Shopify 发现 Copilot **很擅长推动人们去尝试新语言或框架**——例如 **Rust 的采纳率有明显上升** |

##### 4.1.4 Use Case: Accenture（p85）

**公司背景**：大型专业服务组织，帮助客户通过创新技术与系统改善运营与增长；**超过 733,000 名员工，遍布 120 多个国家**。

**实验设计（值得注意的方法论）**：**2023 年**，Accenture 让 **450 名内部开发者**试用 Copilot；**不设定任何特定任务或目标**，管理者只要求**所有人照常做自己的工作**。**试验持续 6 个月**。

**结果数据（本书密度最高的一组收益指标）**：

| 指标 | 数值 |
|---|---|
| Copilot 建议接受率 | **35%** |
| 其中经 code review 后**仍然保留**的比例 | **88%** |
| **Pull request 增加** | **50%** |
| **Merge rate 提升** | **15%** |
| **构建（builds）数量增加** | **50%** |
| **构建成功率提升** | **45%** |
| 开发者主观感受 | **96%** 的人**从第一天起就觉得成功** |

**后续动作**：见到这些结果后，**Accenture 决定在全球向其 50,000 名开发者推广 Copilot**。

> [!note] 为什么 Accenture 的案例最值得背
> 它是**唯一一个"不设任务、照常工作、持续 6 个月"的自然实验**——因此数据最接近真实生产力增益，也最难被"任务挑选偏差"质疑。
> 另外注意一个反直觉点：**接受率只有 35%，但其中 88% 能通过 code review** —— 说明**"接受率高"不等于"质量高"，真正有意义的指标是"接受且通过评审"。**

##### 4.1.5 Security（p85）

**背景数据**：Gartner 调查 **2,000 多名 CIO**，发现 **66%** 计划在 2023 年**把最多资源投向网络与信息安全**——该趋势**已持续多年**。

**为什么 CIO 如此紧张**：网络威胁**越来越复杂、越来越普遍**；一次安全事件意味着**重大财务损失、声誉伤害、法律麻烦、运营中断**；加上**数据隐私法规日益严格**，CIO 必须**警惕合规以避免罚款并维持客户信任**。

**GitHub 的两层安全能力**：

| 层次 | 内容 |
|---|---|
| **① 实时拦截（LLM 驱动）** | 开发出了一套**基于 LLM 的系统**，**在编码模式不安全时即时发现并修复** |
| **② Copilot 辅助的 GitHub Advanced Security** | 见下表三项 |

| Advanced Security 功能 | 作用 |
|---|---|
| **Code scanning（代码扫描）** | **实时**搜索**安全漏洞与编码错误** |
| **Secret scanning（密钥扫描）** | 挖出**被签入私有仓库的密钥、token 等机密（secrets）** |
| **Dependency review（依赖审查）** | 展示**依赖变更的影响**；在你**合并 pull request 时**提供**漏洞详情** |

> 旁注：**对学生、教师、以及热门开源项目的维护者，Copilot 免费，但有验证流程。**

#### 4.2 Getting Started（p86）

**第 0 步**：先创建 **GitHub 账号**。GitHub 是支持**版本控制与协作式软件开发**的在线服务，**构建在 Git 之上**（Git 提供 code review 与项目管理功能）。

**启用路径**：点击右上角**头像 → 下拉菜单（图 4-1）→ 选择 Copilot → 点击 Enable GitHub Copilot → 选择方案类型 → Continue → 填写付款信息**（若不符合免费条件）。

##### 4.2.1 Codespaces and Visual Studio Code（p87）

**两种使用方式**：

| 方式 | 说明 |
|---|---|
| **Codespaces** | **基于云**的开发环境，**运行 VS Code**，**直接在 https://github.com 上可用** |
| **Copilot 扩展**（本书重点） | 桌面版 **VS Code** 安装扩展 |

**VS Code 基础**：IDE **本身免费**；可运行于 **Windows（7、8、10、11）、macOS、以及 Ubuntu / Debian / Fedora 等多种 Linux 发行版**。

> [!info] 建议复习原书图表：图 4-2（p88）
> VS Code 主界面，**左侧是 Activity Bar（图标栈）**，中间是生成与展示代码的区域；
> **核心结论：左侧第五个"方块组"图标是**扩展安装入口**——这是启用 Copilot 的必经路径**。

**安装扩展步骤**：点左侧**第五个图标（一组方块）→ 搜索框输入 `GitHub Copilot` → 选列表最上面那个 → Install**。安装后看**屏幕右下角**，**若出现 Copilot 图标，说明服务可用**。

> [!info] 建议复习原书图表：图 4-3（p89）
> VS Code 扩展安装界面截图；
> **核心结论：搜索 `GitHub Copilot` 后选**最顶部**的扩展即可——注意扩展有多个同名前缀项目，认准官方发布者**。

**第一个示例（原样保留）**：

```text
Prompt: # write a "Hello, Copilot!" program
```

三个关键机制（原书明确）：

1. **`#` 指定注释**——这是**指示 Copilot 生成代码的方式之一**；
2. **生成的是 Python 代码**——为什么？因为**文件扩展名是 `py`**。**Copilot 用文件扩展名来判断该用什么语言**；
3. 右上角有**运行程序**的图标，点击后 VS Code 会**启动终端**，你会看到消息被打印出来。

##### 4.2.2 Suggestions（p89）

**工作方式**：开始敲代码时工具就会介入，**基于你的输入给出代码建议并生成代码片段**。

**示例**：当你敲出 Python 函数头

```python
def find_factorial(number):
```

Copilot 会**立刻建议完整的函数体**。

> [!note] 术语：ghost text
> Copilot 生成的这段代码叫做 **ghost text（幽灵文本）**，**以灰色高亮显示**。

> [!warning] 易错点
> **你机器上看到的代码可能略有不同，这是正常的**——因为底层 LLM **按照一套复杂的概率运行**。
> 但 **GitHub 能理解你要写"按参数计算阶乘的函数"**，所以会**建议所需的 If–Then 结构**来得到正确结果。

**接受/拒绝与更多操作**：

| 操作 | 效果 |
|---|---|
| **Tab** | 接受代码建议 |
| **Escape** | 跳过（不满意时） |
| 悬停鼠标到生成代码上 | 出现更多选项（图 4-5，**位于右上角**） |
| **Accept** | 同 Tab |
| **Accept Word** | **一次接受代码中的一个词** |
| 点三个点（`...`） | 菜单：**接受一行**，或**始终显示工具栏** |
| 点左侧的 **1/2** | 查看生成的**替代版本**（本例有 2 个备选，当前显示第 1 个）；点 **`>`** 到第 2 版，点 **`<`** 回第 1 版 |
| **Ctrl+Enter** | 新建一个标签页，**展示 10 个备选方案**（图 4-6） |

> [!info] 建议复习原书图表：表 4-1（p91）
> 滚动浏览代码建议的快捷键（macOS / Windows / Linux）；
> **核心结论：三个平台完全一致（Next = `Alt+]`，Previous = `Alt+[`），macOS 额外支持 `Option(⌥)` 形式——记住这一对快捷键就能高效筛备选方案**。

| OS | 下一条建议 | 上一条建议 |
|---|---|---|
| macOS | `Option (⌥)` 或 `Alt+]` | `Option (⌥)` 或 `Alt+[` |
| Windows | `Alt+]` | `Alt+[` |
| Linux | `Alt+]` | `Alt+[` |

**从 10 个备选中选择**：在某段代码**上方点击 Accept Solution**；否则**关闭标签页即拒绝全部**。

##### 4.2.3 Comments（p92）

**基础用法**：用**你所写语言的注释语法**写注释来提示 Copilot 生成代码。

**进阶用法**：**用注释像跟 ChatGPT 一样与系统交互**。原文给出的四组问答（**原样保留**）：

```text
Prompt: # q: What is a class in object-oriented programming?
Copilot: # a: A class is a blueprint for creating objects. An object has properties and methods (functions) associated with it. Almost everything in Python is an object.
```

```text
Prompt: # q: What is the shortcut for accepting an inline suggestion?
Copilot: # a: tab
```

```text
Prompt: # q: What is the shortcut for the user settings in VS Code?
Copilot: # a: Ctrl + ,
```

```text
Prompt: # q: What is the shortcut for a new file in the Atom editor?
Copilot: # a: ctrl + n
```

**两个关键观察**：

1. 回答**也处在你所编码语言的语境中**（例如上面 OOP 的答案是 Python 视角的"everything is an object"）；
2. **Copilot 知道我在 Windows 系统上，并据此提供代码/快捷键**。

> [!tip] 这就是"最小提示词"的极端形态
> 不用打开 chat 面板、不用切换窗口——**`# q:` 一个前缀就完成了提问**。代价是**回答格式受限为注释**，且**上下文只有当前文件**。

##### 4.2.4 Chat（p92）

**定位**：**像 ChatGPT，但专注你的编码环境**。适用于讨论代码——**弄清语法、消灭 bug、理清测试用例、或理解各种编程概念**。

**驱动模型**：**OpenAI 的 GPT-4 与 GPT-3.5 Turbo，外加微软自研的部分 LLM**。

**三处可用入口**：

| 入口 | 说明 |
|---|---|
| **https://github.com** | 适合**分析代码、处理 pull request、查看文档**、问任何编码问题 |
| **GitHub 移动 App（iOS / Android）** | 随身可用 |
| **VS Code（本书重点）** | 需安装新扩展 **`GitHub Copilot Chat`**；安装后左侧出现**两个聊天气泡**图标（图 4-7） |

**Chat 面板顶部图标（4 个）**：

| 图标 | 功能 | 关键提示 |
|---|---|---|
| **横线 + 小 x** | **清空所有聊天线程** | **极其重要**——因为上下文机制：输入提示词时 **LLM 会检查对话历史**；**如果聊天话题杂乱，你会得到不太有用的答案**。所以**每个 chat 只聚焦一个主题，新主题就开新 chat** |
| **人 + 聊天气泡** | 发送关于系统的**反馈** | — |
| **时钟** | **历史记录**，显示之前的线程 | — |
| **三个点** | 可在**编辑器内部**使用 chat | "那里空间大得多" |

**Chat 的快捷键/命令大全（原书全部示例，原样保留）**：

| 命令/agent | 用途 | 示例提示词 |
|---|---|---|
| **`@workspace`** | 指向**你 workspace 中打开的文件** | `Prompt: @workspace /explain` |
| **`/new`** | **为新项目或特性创建脚手架** | `Prompt: /new Create a Python script to scrape data from a website`<br>`Prompt: /new Generate a Java class for a student with fields for name, age, and grade`<br>`Prompt: /new Build a simple REST API using Flask`<br>`Prompt: /new Create a JavaScript function to sort an array of numbers in ascending order`<br>`Prompt: /new Design a SQL database schema for a blog, with tables for users, posts, and comments` |
| **`/newNotebook`** | **创建新的 Jupyter Notebook** | `Prompt: /newNotebook Create a notebook to visualize data from a csv file using matplotlib`<br>`Prompt: /newNotebook Create a notebook to preprocess and clean a dataset for machine learning`<br>`Prompt: /newNotebook Create a notebook to implement a simple linear regression model using scikit-learn`<br>`Prompt: /newNotebook Create a notebook to analyze time series data`<br>`Prompt: /newNotebook Create a notebook to scrape data from a website and analyze it` |
| **`/terminal`** | 终端/命令行操作帮助：**切目录、跑脚本、装包**等 | `Prompt: /terminal What is the command to list all environment variables?`<br>`Prompt: /terminal How do I use grep to find specific text in multiple files?`<br>`Prompt: /terminal How can I use the find command to search for files by their permissions?`<br>`Prompt: /terminal How do I redirect the output of a command to a file?`<br>`Prompt: /terminal How do I use awk to process text files?` |
| **`@vscode`**（称为 **agent**） | 关于 **VS Code 的特性、导航、配置、扩展**的问答 | `Prompt: @vscode How do I split the editor into multiple windows?`<br>`Prompt: @vscode How can I customize my keyboard shortcuts?`<br>`Prompt: @vscode How do I set up a multi-root workspace?`<br>`Prompt: @vscode How do I configure task automation in VS Code?`<br>`Prompt: @vscode How can I set up and use Docker with VS Code?` |
| **`/api`** | API 开发/使用的帮助：**创建、测试、集成** | `Prompt: /api How do I make a POST request with JSON data in Node.js?`<br>`Prompt: /api How can I handle CORS issues in an Express.js API?`<br>`Prompt: /api How do I authenticate a user in a Django REST API?`<br>`Prompt: /api How can I paginate results in a Rails API?`<br>`Prompt: /api How do I version an API in ASP.NET Core?` |
| **`@vscode` + `/api` 组合** | VS Code 扩展开发类 API 问题 | `Prompt: @vscode /api How do I create a new command in VS Code extension?`<br>`Prompt: @vscode /api How can I read and write settings in VS Code extension?`<br>`Prompt: @vscode /api How do I create a new webview panel in VS Code extension?`<br>`Prompt: @vscode /api How can I interact with the file system in VS Code Extension?`<br>`Prompt: @vscode /api How do I add a new item to the activity bar in VS Code Extension?` |
| **`/clear`** | **清空 chat** | — |

**局部化提问（重要技巧）**：

- 在代码中**高亮选中**你关心的片段，**点鼠标右键** → 弹出菜单（图 4-9）；
- 让 Chat **只聚焦这段代码**后，你不仅能**解释它**，还能**修复它、生成文档、创建测试**。

> [!info] 建议复习原书图表：图 4-8（p94）、图 4-10（p96）
> 图 4-8：Chat 对某个 Python **计算器程序**做深入解释；
> 图 4-10：Chat 回复的代码清单**顶部有一个菜单栏**——第一个图标**复制代码**，第二个**插入到光标处（等同 Ctrl+Enter）**，点三个点可**插入到新文件或终端**。
> **核心结论：Chat 的输出不是"读一读就完"，而是**直接可落盘**的——这套"复制 / 插入光标 / 插入新文件 / 插入终端"的四选一，是把 Chat 变成工作流的关键**。

##### 4.2.5 Inline Chat（p97）

**触发方式**：**高亮选中代码**，然后按 **Windows 用 `Ctrl+I`、macOS 用 `Cmd+I`**，会看到弹出的输入框（图 4-11）。

**GitHub 官方称 Inline Chat 已成为热门功能**——因为它让开发者**留在自己的"心流（flow）"里**。

**用法要点**：

- 可用前面介绍的**快捷键**提问，**解释会显示在 Chat 面板中**；
- 代码旁还有一个**橙色闪光（orange sparkle）图标**（图 4-12），点击后可**修复代码 / 解释它 / 重写它**。

**完整示例**：

```text
Prompt: Create a function for a bubble sort
```

Chat 生成冒泡排序代码。然后**假设我们想看有没有更快的排序**：**高亮该函数并执行 Inline Chat**。

> [!info] 建议复习原书图表：图 4-13（p99）
> Inline Chat 针对"给出比上方冒泡排序更快的排序"的响应；
> **核心结论：Chat 建议了**快速排序（quick sort）**并以 **"diff mode（差异模式）"** 呈现——**你可以对比两种实现，然后选择**整体接受新代码**或**只接受其中一部分**。这是"重构"场景下最省事的交互形态**。

##### 4.2.6 Open Tabs（p99）

**场景**：标准开发项目的 IDE 里通常塞满文件，每个都承担架构中的一部分角色。以 **React Web 项目**为例：组件对应 **`.jsx` 与 `.js`** 文件，还有 **HTML 与 CSS** 文件，以及 **`.json`、`.env`** 文件。

**Copilot 的上下文边界（本节最关键的知识点）**：

| 范围 | Copilot 是否读取 |
|---|---|
| **当前正在编辑的文件** | ✅ **全部纳入考虑** |
| **其他已打开的标签页（open tabs）** | ⚠️ **不会全部扫描**——**只聚焦与当前工作相关的部分** |
| **项目中其余未打开的文件** | ❌ **不看**——**很可能是出于对隐私的尊重** |

> [!warning] 易错点
> 很多人误以为 Copilot 会读整个项目。**实际上它的视野是"当前文件 + 已打开标签页中的相关片段"**。
> 这解释了两件事：① 为什么"关掉不相关的标签页、只留相关文件"能提升建议质量；② 为什么**跨文件的架构级建议往往需要 Chat 的 `@workspace`**（它显式地把 workspace 文件纳入）。

##### 4.2.7 Command-Line Interface（p100）

**Copilot 在 CLI 里的两大功能**：**解释命令**与**建议命令**。

**安装三步（命令原样保留）**：

```bash
gh auth login
```

```bash
gh extension install github/gh-copilot
```

```bash
gh extension upgrade gh-copilot
```

**功能 1：解释命令**

```text
Prompt: gh copilot explain xcopy
```

**功能 2：建议命令**

```text
Prompt: gh copilot suggest
```

接着 Copilot 会**问你想要哪类命令的帮助**——**通用 shell 命令、gh 命令，还是 git 命令**——指定之后，它再**问你想让命令做什么**：

```text
Prompt: What are the commands for viewing and setting environment variables in the system?
```

> [!info] 建议复习原书图表：图 4-14（p100）、图 4-15（p101）
> 图 4-14：Copilot 在 CLI 中解释 `xcopy` 命令；
> 图 4-15：suggest 功能**按你提供的参数给出命令建议**，且**可复制、也可继续要它解释或修改命令**。
> **核心结论：CLI 版的交互是**两级澄清式问答**（先选命令类型，再描述意图）——这比一次性描述更省 token 也更准，是"填空题式提示"的典型**。

#### 4.3 Copilot Partner Program（p101）

**为什么需要这个计划**：开发者常用第三方工具来"给应用加料"、把数据榨干，例如：

| 工具 | 定位 |
|---|---|
| **Splunk** | 挖掘**日志与数据分析**的首选；靠强大的**搜索与报表功能**，让开发者监控应用、快速定位问题 |
| **New Relic** | 保证应用**平稳运行**；提供**实时洞察与诊断**，帮助发现并修复性能问题，保障用户体验 |
| **Datadog** | **同时**监控**基础设施与应用**；凭借广泛集成，让开发者**采集、混合并展示**各种来源的数据，从而对"如何提升性能、管理资源"做出明智判断 |

考虑到这些系统的重要性，GitHub 推出了 **Copilot Partner Program**：**不断扩充的流行集成平台阵容，全部通过插件访问**。

**早期合作方示例：DataStax**（**Astra DB** 背后的公司——一个**为构建高级 AI 应用而设计的向量数据库**）。

**插件带来的能力**：开发者可以**用 Chat 加速数据库创建**——例如 Chat 会**按编码规范**给出**数据库结构与元数据**的代码建议，从而**产出更整洁、更易维护的代码**。

**用法**：使用 **`@datastax`** 标签提问，示例提示词：

```text
Prompt: Tell me about my chat_prod database
Prompt: Tell me about the schema of a table
Prompt: Write a SQL query to read from the chat table
```

**用户证言（旁注）**：**Mary-Brenda Akoda**（AI 研究者，持有一项 AI 用于眼科学的专利）说：

> "有一次我用 Copilot **在不到一小时内写完了一整个模型开发流程的代码**。这本来是一项会占用我多得多时间与精力的任务。有意思的是，**正是当我在一个不支持 Copilot 的在线 IDE 上工作时，我才真正意识到开发过程有多冗长、多慢。**"

#### 4.4 Conclusion（p102）

- Copilot **已迅速成为编码必备的 AI 工具**，**显著提升开发者生产力与代码质量**；
- 本章涵盖的核心能力：**建议复杂代码块、扎实的安全措施、令人印象深刻的性能、以及 VS Code 中的易用性**；
- **Chat 与 Inline Chat 这类功能，让你可以在写代码的过程中与 AI 交互**；
- 收尾判断：**它仍然是一个需要人类引导的工具**，但"**绝对是通向 AI 驱动编码未来的一瞥**"。

> [!question] 第 4 章自测
> 1. Copilot 的模型演进链（Codex → FIM → GPT-3.5 Turbo）每一步解决了什么问题？
> 2. 三档方案的定价分别是多少？Enterprise 的**独家**能力是什么？
> 3. AMD 案例中，Copilot 被定制用于哪类语言？结果"意外"在哪里？
> 4. Shopify 的数据：多少开发者使用？接受率、认为有用比例、写了多少行？
> 5. Accenture 实验的设计特点（人数/时长/是否设任务）与关键数据（接受率、PR 增幅、构建成功率）？
> 6. Advanced Security 的三个功能分别是什么？
> 7. Ghost text 是什么？Tab / Escape / Ctrl+Enter 分别做什么？
> 8. Chat 的 `@workspace`、`/new`、`/newNotebook`、`/terminal`、`@vscode`、`/api`、`/clear` 各是什么用途？
> 9. Open Tabs 的上下文边界：Copilot 读当前文件吗？读其他打开的文件吗？读未打开的文件吗？
> 10. CLI 版的两大功能与安装命令？

---

### 第 5 章 Other AI-Assisted Programming Tools（p103）

> [!abstract] 本章主线
> Copilot 是"大人物（big shot）"，但还有大量其他好工具，**开发者混搭使用几个工具已是常态**。好消息：**大多数工具都follow Copilot 的交互范式**（用注释触发命令、用快捷键取建议、都有 chat 功能）→ **上手成本不高**。
> 本章覆盖面：**大厂**（Amazon CodeWhisperer、Google Duet AI）→ **先行者**（Tabnine）→ **在线 IDE / 垂直场景**（Replit、CodeWP）→ **终端**（Warp）→ **搜索驱动**（Cody）→ **模型可换**（CodeGPT）→ **新形态编辑器**（Cursor）→ **开源模型**（Code Llama 等）。

> [!tip] 复习提示
> 本章**时效性最强**（2024 年后 Google Duet AI 已更名 Gemini Code Assist、AWS CodeWhisperer 已并入 Amazon Q Developer）。复习重点应放在**每个工具"解决了什么别人没解决的问题"**，而不是价格与界面细节。

#### 5.1 Amazon's CodeWhisperer（p103）

**定位**：类似 **IDE 的"瑞士军刀"扩展**，支持 **VS Code、PyCharm、AWS Lambda** 等。

| 项目 | 说明 |
|---|---|
| 底层 | LLM 在**海量代码**上训练 |
| 语言覆盖 | 理解 **15 种**编程语言 |
| 策略特点 | Amazon **对新语言非常谨慎**——聚焦**准确性与安全性，而非抢上市速度** |

**两个版本对比**：

| 版本 | 价格 | 功能 |
|---|---|---|
| **Individual** | **免费**（用 **AWS Builder ID** 或 Amazon 账号登录） | 代码建议；**追踪开源代码来源（tracks where open source code comes from）**；安全检查 |
| **Professional** | **$19/用户/月** | Individual 全部功能 + **管理员系统**（管理谁能访问什么）+ **可控制所用开源数据的类型** |

**Professional 版的亮点：定制功能（customization）**

- 企业可**基于自己的库、API、框架**调整 CodeWhisperer，**给出更相关的代码建议** → **质量更好、浪费在过时代码上的时间更少**；
- **最多可设置 8 种不同的定制（eight different customizations）**。

**两个核心功能详述**：

| 功能 | 机制 | 价值 |
|---|---|---|
| **Reference tracker（参考追踪器）** | 盯着你的代码与**开源清单**的相似度，显示**开源代码分发时所用的许可类型**；给出**项目仓库、文件引用、许可信息**的标注 | **帮你站在法律与知识产权（IP）的正确一侧**；让你**基于组织的合规要求**决定是否采用该建议 |
| **Security scan（安全扫描）** | **在 IDE 内运行**，检查漏洞，包括 **OWASP Top 10 威胁**与 **CWE 清单**；甚至**遵循加密库的最佳实践**；发现漏洞会**给出修复方案** | 提速并降低开发成本。**考虑到 AI 生成代码可能带来的怪癖，内置安全功能是巨大加分项** |

**与 AWS 服务的协同（最大差异化优势）**：**开发者不需要成为 AWS 巫师、也不必啃大量文档就能用 AWS**。

原文示例提示词（**全部原样保留**）：

```text
Prompt: # Write a Python function to upload a file to an S3 bucket.
```

```text
Prompt: # Construct a Python Lambda handler to process records from a Kinesis stream.
```

```text
Prompt: # Write a Java method to query items from the DynamoDB table by sort key.
```

```text
Prompt: # Write a bash script to stop an EC2 instance by instance ID using AWS CLI.
```

```text
Prompt: # Create an RDS instance with a PostgreSQL engine using AWS CDK in TypeScript.
```

**收益数据（三个来源）**：

| 来源 | 数据 |
|---|---|
| **Amazon 自家研究** | 使用 CodeWhisperer 的开发者**成功完成任务的可能性平均高 27%**，且**完成任务快 58%** |
| **Accenture 经验** | 在 **AI 项目**上使用 CodeWhisperer，**开发时间最多缩短 30%**；**数据预处理**这类耗时繁琐的任务**变得快得多、高效得多** |
| **Persistent Systems**（全球数字工程公司） | 新开发者原本**至少需要 4 个月培训**才能上手项目；用 CodeWhisperer 后**缩短到仅 1 个月** |

Accenture 场景中的示例提示词：

```text
Prompt: # Create a preprocessing data class script for ML data
```

#### 5.2 Google's Duet AI for Developers（p105）

**支持范围**：

| 项 | 内容 |
|---|---|
| 支持的 IDE | **VS Code、IntelliJ、PyCharm、GoLand、WebStorm、Cloud Workstations、Cloud Shell editor** |
| 语言数 | **超过 20 种** |
| 底层模型 | 基于 **Gemini**——Google 的顶级 LLM |
| 常规功能 | chat 等标准能力 |
| 特色功能 | **smart actions**（智能动作）：**一键式"魔法"**，用于**代码解释、单元测试**等 |
| 安全能力 | **Private endpoints（Private Google Access）**、**VPC Service Controls**、**企业级访问控制** |
| 治理规则 | 把代码交给 Duet AI 时，**不会被用于训练任何共享模型或构建产品**；**你对数据与知识产权拥有完全控制权**；还会**标记 Duet AI 认为可能大段（at length）抄自某仓库的代码** |

**合作生态（Google 策略的重要部分）**：合作伙伴为 Google Cloud 上特定环境的开发者提供支持，带来**更好的代码建议以及文档与知识来源**。

| 伙伴 | 领域定位 | Duet AI 集成带来的能力 |
|---|---|---|
| **Elastic** | 搜索分析领域的"大人物" | 让开发者**了解如何查询、测试、使用 Elastic 数据**，而**完全不用离开开发环境** |
| **HashiCorp** | 云基础设施自动化的顶级供应商 | 构建了让 **Terraform** 更易用的系统——基于 **HCL（HashiCorp Configuration Language）** 编写配置与自动化 |
| **MongoDB** | NoSQL 数据库领导者 | 通过 Duet AI 获取**最佳实践**并辅助应用构建 |
| **Neo4j** | 图数据库"贵族"之一 | 获取诸如 **Cypher 查询语言**方面的建议，从而**在复杂数据集中挖掘隐藏的关系与模式** |

**独门技巧：内建到 Google Cloud 控制台**

> [!info] 建议复习原书图表：图 5-1（p106）
> Google Cloud 控制台**右上角点击 Activate** 后，**chat 面板从右侧弹出**；
> **核心结论：Duet AI 不止在 IDE 里——它把 AI 直接放进云控制台，用于**创建脚本、理解日志、解析 JSON**，这是"运维/云工程"场景的入口**。

- 点击主界面右上角的 **Activate** 按钮 → chat 面板弹出 → 可输入提示词完成**创建脚本、理解日志、深入分析 JSON** 等任务。

**与日志的深度集成**：chat **甚至可在 Google Log Explorer 中使用**——发现某条日志有问题时，**高亮它并点击 `Explain this Log`**，日志会**直接弹进 chat 面板**，然后你可以**要求解释，甚至获得修复建议**。

**价格**：**$19/用户/月**，还有**预付的年度承诺**；若是 **Google Cloud 新客户，有 $300 免费额度**。

> 案例数据：**Turing AI**（AI 技术服务公司）使用 Duet AI 后，**开发团队生产力提升 33%**。

#### 5.3 Tabnine（p107）

**历史地位**：**AI 辅助编程工具的先驱（the pioneer）**。

| 时间线 | 事件 |
|---|---|
| **1990s** | 创始人 **Dror Weiss 与 Eran Yahav** 已在软件行业深耕，专精**代码分析与仿真** |
| **2013** | 两人创办 Tabnine |
| 创业动机 | 源于他们对**开发复杂性**的亲身经历 → 灵光一现："**如果 AI 能成为解决方案呢？**" |
| 早期困境 | 那时**Transformer 时代还没到**；别无选择，**创始人只能自己造模型**——这段经历让他们**深刻理解 AI 在软件开发中的作用** |
| 最近几年 | **拥抱 Transformer 模型** |

**安全机制（Tabnine 的重投入方向）**：

1. 写代码时，**每个字符先被 tokenize 并加密**，再发送到 **Tabnine 的推理服务器**（**可以是云端，也可以是本地部署**）；
2. Tabnine **明确不存储你的数据**，**任何员工都不能读取**；
3. 提供 **SOC-2 合规**。

**训练数据的许可策略（对 IP 敏感组织的关键）**：

- 只用**宽松许可（permissive licenses）的开源代码**训练，如 **MIT、Apache、BSD**；
- **重视训练所用代码的透明度**；
- **甚至给开发者提供"选择退出（opt out）"某些仓库**、不让其进入 Tabnine 训练数据集的途径——体现了该公司在**训练生成模型时对许可问题的谨慎态度**。

**三档定价**：

| 方案 | 价格 | 目标用户与功能 |
|---|---|---|
| **Starter** | **免费** | 个人用户；**短代码补全**、社区支持等基础功能 |
| **Pro** | **$12/用户/月** | 专业开发者与小团队；**整行与整函数补全**、**自然语言→代码补全（natural language–to–code）**、标准支持 |
| **Enterprise** | **需询价** | 追求全面安全、控制与定制的大型组织；**无限用户**、**私有与定制 AI 模型**、**私有部署选项**、高级支持 |

**用户规模**：**月活超过 100 万**，**每天数十万人使用**；知名客户包括 **Google、Amazon、Netflix、Atlassian**。

#### 5.4 Replit（p108）

**定位**：**多功能的基于 Web 的 IDE**，支持**众多编程语言**，并支持**托管应用（称为 repls）**。其**丰富的协作功能类似 Google Docs**。还有**桌面版**，覆盖 **macOS、Windows、Linux、Android、iOS**。社区规模约 **2,300 万开发者**。

**创始背景**：**2016 年**由 **Amjad Masad、Faris Masad、Haya Odeh** 创办；但 **Amjad 的概念构想早于公司成立十余年**。期间他在 **Yahoo! 与 Facebook** 的工程岗位上磨炼，专注**构建开发工具**；他还是 **Codecademy 的创始参与者之一**。

**三档订阅**：

| 方案 | 价格 | 内容 |
|---|---|---|
| **Free** | 免费 | **无限公开 repl** + **10GB 存储** |
| **Hacker** | **$7/用户/月** | **无限私有 repl**；**不同级别的内存与存储**以满足不同需求 |
| **Pro** | **$20/用户/月** | 包含 Hacker 全部；此外，**基础代码开发系统两个低价档都有，但 Pro 用户独享最强 AI 模型与高级功能** |

**官方定位（Replit 市场与设计副总裁 David Hoang 的原话）**：

> "Replit 是一个**一体化的软件创作平台**。产品体验的设计目标是**降低软件开发流程中的摩擦**：**开发环境、代码编写、以及部署到生产**。正因如此，Replit 能够**把 AI 集成到代码生成之外**。我们的代码补全模型**也由我们自己的语言模型驱动**。"

**自研 LLM**：**在 1 万亿 tokens 上训练**，**能理解 30 种编程语言**。

> [!warning] 隐私与许可（重要）
> - 在 Replit 上工作时，**你在公开 repl 中写的代码（包括击键 keystrokes）可能被用于进一步训练 Replit AI**；
> - **若想保持私有、脱离训练池，可以把 repl 设为私有**；
> - 重要说明：**使用 Replit AI 时你对代码的权利不变**；
> - **公开 repl 中的代码自动按 MIT License 授权**（见 Replit 的许可信息说明）。

> [!info] 建议复习原书图表：图 5-2（p109）
> Replit 的 UI 布局；
> **核心结论：左上角是文件树与搜索框，中间是编辑器，右侧是输出（如 console），左下是可用工具图标；**选中 AI 后，chat 功能出现在右侧面板**——这是"IDE + 输出 + AI 面板"的三栏范式**。

**右键菜单两大功能**：

| 功能 | 说明 |
|---|---|
| **Explain** | 给出代码的**有帮助的解释**；若解释不到位，点 **Retry** 让它重来；也可从 Explain 框顶部的下拉菜单选 **Ask Chat** 提具体问题。此外还有 **Ask Replit Documentation、Edit Code、Generate Code** 等功能 |
| **Modify（`Ctrl+I`）** | **通过提示词修改代码**。例如高亮一段二分查找代码，写提示词要求**把这段 Python 代码转成 JavaScript 函数**；也可要求**改成递归实现**。提供**灵活、交互式地试验与精炼代码**的方式 |

**两个用户故事（体现"非专业开发者也能交付"）**：

| 故事 | 人物与背景 | 成果与关键点 |
|---|---|---|
| **糖尿病 App（Diabetes app）** | 伦敦 iOS 开发者 **Marwan Elwaraki**，得知弟弟确诊糖尿病后，与妻子 **Salwa Al Alami** 一起做血糖监测 App。Marwan 是**经验丰富的移动前端开发者，但几乎没写过 Python、也没做过后端**；Salwa 是**产品经理，零编码经验** | 先在飞机上做出**锁屏小组件原型**（把 widget 应用连到血糖追踪 API，直接看到弟弟的血糖值），比打开 App 看更实用；加上发消息按钮、改进短信能力，最终**发布到 iOS App Store 成为公开应用**。起初用 ChatGPT，**Replit AI 后来带来巨大差异**："AI 工具**生成或至少复核了我 App 几乎所有的后端代码**。" |
| **从 Hackathon 到创业（Hackathon to startup）** | **Priyaa Kalyanaraman**，曾在 **Microsoft、Snapchat、Waymo** 任产品经理，**没有技术背景** | 参加 **Craft Ventures AI Hackathon**，用 **Replit AI** 做出一个**简化并增加内容创作趣味性的 App**，**拿下 $10,000 大奖**；靠产品管理专长**精心准备详细规格、逻辑化组织结构**；该 App 后来成为她创业公司 **Lica** 的基础，并**成功拿到 pre-seed 融资** |

#### 5.5 CodeGPT（p111）

**定位**：为 **VS Code** 设计的扩展。

**价格**：从**免费方案**到 **$49.99/用户/月**的高级档；提供 **10 天免费试用**。

**设置路径（原书步骤）**：`File` → `Preferences` → `Settings` → 打开设置窗口 → 左侧点 **Extensions** → 选择 **CodeGPT**。

**核心差异化：可接入多种 LLM**

- 支持来自 **OpenAI、Cohere、AI21、Anthropic** 等公司的模型；
- **注册 Hugging Face 的 API 账号可访问大量开源平台**，进一步扩展工具的通用性。

**选中模型后可配置的参数**：

| 参数 | 说明 |
|---|---|
| **Max tokens** | 提示词与回复的最大 token 数 |
| **Temperature** | 随机性/创造性 |
| **Window memory** | **一个 chat 中保留的历史线程数** |

**API 能力**：适用于**聊天机器人、虚拟助手**或任何需要理解与生成类人文本的系统。**RESTful API 设计确保广泛兼容**、易于与各类平台集成；并提供 **Python 与 JavaScript 的 SDK** 以增加实现灵活性。

#### 5.6 Cody（p111）

**出身**：**2013 年 Quinn Slack 与 Beyang Liu** 共同创办 **Sourcegraph**，目标是**开发代码搜索工具**。Beyang 的灵感来自他在 **Google** 的经历——**亲身体会到公司内部代码智能与洞察平台的优势**，这对**处理大代码库**尤其有用。

**问题背景：Big Code 的复杂度**

| 调查数据（Sourcegraph） | 数值 |
|---|---|
| 报告**三年内代码库增长 5 倍**的开发者 | 约 **77%** |
| 担忧"大代码"规模膨胀会**威胁公司创新与竞争力**的比例 | **72%** |

**AI 在 Sourcegraph 战略中的角色**：开发了 AI 驱动的代码生成系统 **Cody**，**依赖 Anthropic 与 OpenAI 的 LLM**，另外**还使用了 Starcoder**。

**Liu 的关键洞察（本节最值得记的一句话）**：

> "我们把这套搜索能力用在了这个工具上。**请记住，开发者 80% 的时间是在阅读和理解代码，而不是在创造代码。** 所以 Cody **扫描整个代码库**。但我们也让**引入其他库和框架**变得容易。我们实际看到的是——**结果更好**。"

**三条示例提示词（原样保留）**：

```text
Prompt: How is this repository structured?
Prompt: What does this file do?
Prompt: Where is X component defined?
```

**三档定价与功能**：

| 方案 | 价格 | 内容 |
|---|---|---|
| **Free** | 免费 | **代码自动补全、chat、上下文感知**等 |
| **Pro** | **$9/用户/月** | 无限自动补全、消息与命令；**用更大代码库做个性化**；chat 可选**多种 LLM**；更高等级支持 |
| **Enterprise** | **$19/用户/月** | 用户管理；**单租户部署（single-tenant deployment）**；**审计日志**；**池化的组织用量**；beta 期间的**每日速率限制**；**Web 与 API 访问**；**可配置 LLM** |

**用户证言（全栈开发者、Cody 开源贡献者 Deepak Kumar）**：

> "对我来说最突出的是 **Chat 和 Commands**。我用 Chat 回答任何编码相关问题、项目起步想法、或修 bug。**Commands 是预定义的自定义提示词**，很有帮助，因为它们帮我**收尾那些临时任务（ad-hoc tasks），比如写文档和加测试**。"

**融资信息**：**2021 年 7 月**，Sourcegraph 宣布 **$1.25 亿 D 轮融资**，**估值 $26.25 亿**；投资方包括 **Andreessen Horowitz、Insight Partners、Geodesic Capital**。

#### 5.7 CodeWP（p113）

**场景背景：WordPress**——极受欢迎的开源 **CMS（内容管理系统）**，以**简单、通用以及海量主题与插件**著称。最初是博客平台，现扩展到**电商、作品集展示、一般商业**等各类网站。

| 数据 | 数值 |
|---|---|
| **W3Techs 报告**：互联网上由 WordPress 驱动的网站占比 | 约 **45.8%** |

**创业背景**：CodeWP 由 **James LePage** 创办，他在**高中时期**就创建了一家 WordPress 代理公司。业务增长快，但**劳动密集**；引入 AI 辅助编程后生产力大幅提升。**一个关键优势是 James 对 WordPress 开发常见用例有深刻理解**——这进一步增强了 AI 的效果。

**定价**：Web 平台，**免费版 + 两个付费档**；**两个付费档年付均最多可享 33% 折扣**。

| 方案 | 价格 | 适用 |
|---|---|---|
| **Professional** | **$18/用户/月** | 更多 **AI 交易次数、项目数与支持** |
| **Agency** | **$48/用户/月** | 专业 Web 开发与营销公司；**无限项目 + 协作功能** |

**使用流程**：在 CodeWP 网站创建账号 → 点 **Create New** → 选 **New Snippet** 来创建代码，或选 **New Chat** 只提问。

**界面布局**：**左侧**——存储 snippet、追踪对话、列出项目；**中间**——编辑器（含当前文件内容），可点 **New File** 新建；**右侧**——chat 功能。

**示例提示词（原样保留）**：

```text
Prompt: Register a custom post type called "book" with the label of "Books."
Prompt: Create a WordPress widget called "My Widget" using the WP_Widget class.
Prompt: Create a custom plugin activation hook for the register_activation_hook function.
```

**生态兼容**：支持 **WooCommerce、WPSimplePay、Gravity Forms、SearchWP、Contact Form 7** 等主流工具。

**两个独家能力**：

1. **live preview（实时预览）**：**即时看到代码会做什么**，让测试与调试变得轻松；
2. **简化部署**：集成工具让**把代码转移到 WordPress 站点**变得容易，从而**在真实环境中应用与测试代码的效率高得多**。

#### 5.8 Warp（p114）

**CLI 的历史与现状**：命令行界面始于 **1960 年代**，与 **Multics、Unix** 等早期操作系统一同成长。尽管多年来出现了炫目的图形界面，CLI **基本保持本色**——**纯文本输入命令，只返回你需要的东西，没有花哨的东西**。

**为什么 CLI 依然无处不在**：管理**云系统**、处理**文件与程序**、搭建**顺畅工作流**；擅长**任务自动化、数据处理、网络管理、软件开发**。掌握 CLI 能**显著提速并提升精确度**；一个突出优势是**可以混搭不同命令处理复杂任务**；而且**命令行可编程**，因此**调整与自动化的空间大得多**。

**CLI 的五个短板（原书完整列出）**：

| # | 短板 | 说明 |
|---|---|---|
| 1 | **不利于协作** | 会**拖累生产力与团队合作** |
| 2 | **会话不留存** | **关闭终端会话，一切就丢了** |
| 3 | **绑定单机** | 命令行通常**困在一台机器上**，**换设备很痛苦** |
| 4 | **令人生畏** | 尤其在**处理棘手任务**时 |
| 5 | **学习曲线陡** | 熟悉 CLI 命令与语法**对很多人来说绝非散步** |

**Warp 的出身**：**2020 年**由 **Zach Lloyd**（创始人兼 CEO）创办；此前他在 **Google 任 Google Sheets 首席工程师（principal engineer）**。

> Lloyd 原话："**我做开发者超过 20 年。CLI 虽然强大且非常有用，但仍有大量改进空间。**"

**技术选型**：用 **Rust** 构建（以**快速高效**著称）。**没有沿用常见的 JavaScript**，而是**用 Rust 的优势让它几乎像本地安装的 App 一样运行，但实际在浏览器里**——这带来**更顺滑、更敏捷的体验**。

**核心特性：把 Warp 想成"打了兴奋剂的终端"**

| 特性 | 说明 |
|---|---|
| 高级文本输入 | **选择（selections）、光标定位、补全菜单**，可**无缝导航命令历史**，**免去滚动长文本的麻烦** |
| 一键复制输出 | **简单一点即可复制** |
| **命令块（block）模型** | **每条命令与其输出构成一个独立的块**；可**悬停回顾过去的命令** |
| **Warp AI** | 选中某个块后，**通过右键菜单使用 Warp AI**，为错误**提供解释与解决方案**。这与传统 CLI 形成鲜明对比——后者**指引有限，高度依赖用户自身专业能力去解读错误信息与排障** |
| Warp AI 的 chat | **用 `#` 开头启动提示词** |

Warp AI chat 示例提示词（原样保留）：

```text
Prompt: # How do I use grep to exclude directories in a recursive search?
```

→ Warp 给出答案，你**可以把它复制到终端里**。

**与 Copilot 的关系**：Lloyd 本人是 Copilot 的重度用户——"**我把这个工具与 Warp 一起用，它们配合得非常好。**"

**用户证言**：**Mike Krieger**（Instagram 联合创始人）说：

> "我每天上班都在用 Warp。我最喜欢的是**速度**：既是它**运行有多快**，也是**你使用它时感觉有多快**，特别是**出色的 type-ahead 与搜索**。**Warp 把终端带入了现代**，我迫不及待想看到他们把 Warp 带到哪里。"

**平台与价格**：

| 方案 | 价格 | AI 请求额度 |
|---|---|---|
| **Free** | 免费 | 每天最多 **20 次** AI 请求 |
| **Team** | **$12/用户/月** | 每天最多 **100 次** AI 请求 |
| **Enterprise** | **定制报价** | 按客户需求定制 |

可用平台：**Mac、Linux、Windows**，另有 **Web 版本**。

#### 5.9 Bito AI（p116）

**出身**：**2006 年**，**Amar Goel 与 Anand Das** 创办在线广告公司 **PubMatic**，并于 **2020 年上市**。这段经历让他们**认识到 AI 提升编码生产力的潜力**，萌生了 Bito AI 的想法。**Mukesh Agarwal**（曾任 **Microsoft 与 Ernst & Young 的产品负责人**）作为**创始团队成员**加入。

**多语言能力**：支持 **20 种语言**，包括 **Hinglish**（印地语与英语混合）这类独特混合体。

**四项核心特性**：

| 特性 | 说明 |
|---|---|
| **自定义提示词模板** | 可为**频繁使用的编码结构**创建**自定义 prompt 模板**，简化开发流程 |
| **安全与性能检查** | 提供**优化建议**，同时提升代码的**安全性与效率** |
| **超大上下文窗口** | 约 **240,000 tokens**，增强理解与分析能力 |
| **本地向量数据库** | 使用**用户机器上的本地向量数据库**，使其能**有效处理大型代码库**，产出**更相关、更准确**的结果 |

**专项能力：内存泄漏排查**

作者先解释**内存泄漏**：程序**占用了部分 RAM 却忘了归还**；若持续发生，随着程序运行**不断泄漏内存，侵蚀可用总内存** → **系统因为物理内存不足而开始使用 swap 空间，导致变慢**；**泄漏严重时甚至会让程序或整机因内存耗尽而崩溃**。

难点：**内存泄漏很少立刻出问题**，往往**在程序运行一段时间后才显现**，这种**延迟让排查与修复更难**。

**Bito 的做法**：用 **Insert Code Selected in IDE** 选项，丢入提示词：

```text
Prompt: Identify any issues with the code.
```

→ **它不仅标记问题，还会给出建议的修复方案**。

**隐私策略**：**不存储你的任何实际代码**；**但会保留过程中产生的元数据（metadata）**。

**两个版本**：

| 版本 | 价格 | 内容 |
|---|---|---|
| 免费版 | 免费 | 面向个人用户 |
| 付费版 | **$15/用户/月** | 无限 AI 代码补全 + 访问 **240,000 token** 的超大上下文窗口 |

> 数据（Bito 内部统计）：用户**生产力提升 31%**；**每月使用该工具近 200 次**；平台目前约 **10 万用户**。

#### 5.10 Cursor（p117）

**开发者**：**Anysphere**。公司对 Cursor 的愿景相当"大胆"（原书引用原话）：

> "在未来几年，我们想打造一个**比世上任何编辑器都更有帮助、更令人愉悦、更有趣**的代码编辑器。Cursor 应该是一个**不可能写出 bug** 的地方。一个能让你**用 50 行伪代码搞出 2000 行 PR** 的编辑器。一个**任何代码库问题都能瞬间得到回答**的工具。甚至可能是一种**源代码本身开始消融（melt away）**的界面……"

**融资**：受 **OpenAI** 等投资方关注；**2023 年 10 月成功融资 $800 万**，**累计融资达 $1,100 万**。

**模型与增强**：

| 项目 | 内容 |
|---|---|
| 可选模型 | **GPT-4 与 GPT-3.5** |
| 专有模型/数据 | **14 亿向量（1.4 billion vectors）** + 访问 **150,000 个代码库** |
| 高级 AI 技术 | 使用 **Merkle trees** 等 |

**形态与兼容性（最重要的实用点）**：Cursor 是 **VS Code 的分叉（fork）**，兼容 **Windows、Mac、Linux** → **免去学习新 IDE 的麻烦**；下载 Cursor 时**可方便地导入你现有的 VS Code 扩展**；也可在 **CLI 中直接使用其 AI 功能**。

**`@` 引用语法示例（原样保留）**：

```text
Prompt: @python docs
```

```text
Prompt: What does @the_app.ts do?
```

- `@python docs`：**在 chat 区导入文档并提问**；
- `@` + 文件名：**针对某个特定文件工作**。

**终端内调试**：Cursor 提供**直接在终端调试**的能力——**它的 AI 会翻查你的文件，并展开一个逻辑过程来定位并尝试解决问题**，从而**简化排障体验**。

**两位用户的评价（极具参考价值）**：

| 用户 | 正面 | 局限 |
|---|---|---|
| **Jeffrey Biles**（全栈 Web 开发者，早期采用者） | "我真的很喜欢**用一次击键就把 App 上下文快速载入 AI**。它在**回答问题、记住语法、重构小段代码、写样板代码**方面表现极好。" | "但当被要求**理解跨多个文件的大型数据模型**时，它就**到达极限**了。不过这只会随着模型变好（比如更大的上下文窗口）而改善。" |
| **Tosh Velaga**（软件工程师，Typeblock / STBL 创始人） | "我特别喜欢 **`Command+L` 快捷键**用来就代码提问。当我在**一个用不熟的后端语言的新代码库**里时，这极其有用，**帮我大幅加快了上手速度**。"<br>另一个好处：**可以自带 API key**，从而**省成本**并在 **GPT-3.5 与 GPT-4 之间切换**。 | — |

#### 5.11 Code Llama（p118）

**地位**：开源 AI 辅助开发项目中的"大名字"之一，出自 **Meta**，**2023 年 8 月**发布。

**基础与规格（本书最完整的开源模型参数表之一）**：

| 项目 | 数值/说明 |
|---|---|
| 基于模型 | **LLaMA 2** |
| LLaMA 2 训练数据 | **2 万亿 tokens** |
| LLaMA 2 上下文长度 | **4,096 tokens** |
| 微调增强 | 经过**超过 100 万条人工标注**的训练，**更有效、更可靠** |
| 特殊版本 | **LLaMA 2-Chat**（为聊天应用定制），在**关键基准上超越其他开源 chat 模型**，尤其在**有用性与安全性**上 |
| 生态 | 与 **Hugging Face** 等平台集成；与 **Microsoft、Amazon** 在**云服务部署**上有重要合作 |

**Code Llama 的能力细节**：

| 维度 | 内容 |
|---|---|
| 支持语言 | Python、C++、Java、PHP、JavaScript、C#、Bash 等主流语言 |
| **三种模型规模** | **7B / 13B / 34B** 参数 |
| 训练量 | 均在 **5,000 亿（500 billion）tokens 的代码**上训练 |
| **7B 与 13B 的特点** | 具备 **fill-in-the-middle** 能力，可**把代码插入既有脚本** → 适合**代码补全**任务 |
| 部署 | **7B 可只跑在单块 GPU 上，且通常更快** |
| 34B | 如你所料，**在能力上更有分量（packs a bigger punch）** |
| [[上下文窗口]] | **所有模型都能处理多达 100,000 tokens 的上下文**——远超 LLaMA 2 基座 → **适合为更长的程序写代码，且让它在调试上也很擅长** |

**两个专用版本**：

| 版本 | 特点 |
|---|---|
| **Python 版** | 用**多达 1,000 亿（100 billion）tokens 的代码**打磨 |
| **Instruction 版** | 额外接受**自然语言训练**，以提升**自然语言应用**上的表现 |

**基准成绩（Code Llama 34B）**：

| 基准 | 分数 |
|---|---|
| **HumanEval** | **53.7%** |
| **MBPP**（Mostly Basic Python Programming） | **56.2%** |

- 这些分数**优于其他开源项目**，且 **Code Llama 的表现与 ChatGPT 相当**；
- 此外，Code Llama **经过了严格的安全测试**，**Meta 指出其回复甚至比 ChatGPT 更安全**。

#### 5.12 Other Open Source Models（p119）

##### 5.12.1 StableCode（p119）

**出身**：由 **Stability AI**（流行文生图系统 **Stable Diffusion** 的背后公司）推出。

| 项目 | 说明 |
|---|---|
| 训练数据来源 | 开源项目 **BigCode**——**Hugging Face 与 ServiceNow Research 的合资项目** |
| 数据集 | BigCode 整理出 **The Stack**：**6.4TB** 的**唯一且可自由使用的 GitHub 代码**集合，"非常适合训练 AI 模型" |
| 独特技术 | 使用 **RoPE（rotary position embedding）** 而非 **ALiBi（Attention with Linear Biases）** 方法 |
| 微调 | 做了显著微调，**包括数据清洗** |
| 支持语言 | Python、Go、Java、JavaScript、C、Markdown、C++ |

**三个版本对比**：

| 版本 | 参数量 | 架构/调优 | 上下文长度 |
|---|---|---|---|
| **StableCode-Completion-Alpha-3B-4k** | **3B** | **decoder-only** 模型 | **4,000 tokens** |
| **StableCode-Instruct-Alpha-3B** | **3B** | **为指令（instructions）调优** | — |
| **StableCode-Completion-Alpha-3B** | **3B** | 擅长**大规模代码补全** | **最多 16,000 tokens** |

##### 5.12.2 AlphaCode（p120）

**出身**：**DeepMind**（Google 旗下）打造的 AI 系统。

**竞赛成绩**：在 **Codeforces**（举办竞技编程比赛的网站）的比赛中**位居前 54%**。

**它擅长什么**：能处理**需要混合批判性思维、逻辑、算法、编码技能与自然语言理解**的各类难题；该系统**甚至因能力上了《Science》杂志**。

**竞赛题与日常编程的差别**：竞技编程**围绕刁钻算法与烧脑理论问题**，与日常编程任务**不太一样**。

**例题：Backspace**——参赛者需要摆弄两个字符串 **`s` 与 `t`**，使用 **Backspace** 把 `s` 变成 `t`。**成功不仅在于把复杂问题做对，还在于想出巧妙的算法**——这正体现了竞技编程所需的高级问题求解能力。

**目标**：DeepMind 希望把 **AlphaCode 用于代码生成的完全自动化**，这是 AI 驱动编码的**重大进展**。

##### 5.12.3 PolyCoder（p120）

| 项目 | 内容 |
|---|---|
| 最强场景 | **加速 C 语言编程** → 因此**对游戏开发者有吸引力** |
| 另一强项 | **跨多语言总结代码** |
| 为什么通用性好 | **在多样化的数据集上训练**，善于捕捉多种语言中的**常见模式与结构**（C、C++、Java、Python、JavaScript） |
| 训练数据 | **249 GB**，覆盖 **12 种**编程语言 |
| 参数量 | **27 亿（2.7 billion）** |

##### 5.12.4 CodeT5（p121）

**架构特色**：采用**一体化的预训练 encoder–decoder 模型**。

| 能力方向 | 具体任务 |
|---|---|
| **理解类** | **发现代码 bug**、**查找代码克隆（code clones）** |
| **生成/转换类** | 把编程语言**转成自然语言（或反向）**；在**不同编程语言间互转**；**新结构生成** |

**设计要点**：包含**特殊技巧**，通过**充分利用编程语言内在的深层结构**来提升**理解与产出代码的正确率**。

**评测表现**：在 **CodeXGLUE**（General Language Understanding Evaluation benchmark for CODE）的 **14 项挑战**上大放异彩：

- **生成类任务**（**总结代码、文本转代码、代码互译、代码润色**）**全面超越 PLBART 等更早的模型**；
- **理解类任务**（**发现 bug、识别抄袭代码**）上也**相当有效**。

##### 5.12.5 Enterprise Software Companies（p121）

**为什么大厂自研代码生成系统有天然优势**：

| 优势 | 说明 |
|---|---|
| 客户与资源 | **庞大客户群、巨量资源、广泛分销网络、受信任的品牌** |
| 人才 | **庞大的人才池**是很大助力 |
| 标准制定权 | **市场体量足够大，能设定趋势与标准** |
| 产品整合 | 把新技术**与既有产品整合** → 可提供**完整解决方案**，**让客户持续回头** |
| 规模化 | 已有**基础设施与全球布局** → **能快速扩展新技术**，满足市场当下与未来的需求 |

**三个代表系统**：

| 系统 | 公司 | 内容 |
|---|---|---|
| **Salesforce Code Builder** | Salesforce | 让开发者**轻松调整 CRM 及其他 Salesforce 组件**；**跟上最新的 Salesforce 语言与框架**；可从 **Open VSX marketplace**（VS Code 扩展的大型开放市场）获取**第三方插件**；**最大优点：无需折腾安装或配置，开箱即用** |
| **SAP Build Code** | SAP | **为 Java 与 JavaScript 用户**打造；与 **SAP Joule**（SAP 自家的 AI"搭档"）打通；还可接入强大的数据库系统，如 **SAP HANA（High-performance ANalytic Appliance）** |
| **StarCoder LLM** | **ServiceNow 与 Hugging Face 合作** | 开源项目；**150 亿参数**；训练量高达 **1 万亿 tokens**，覆盖**超过 80 种编程语言**；在**治理、安全与合规**上保持正当——**只用获得宽松许可（permissive licenses）绿灯的代码训练** |

#### 5.13 Conclusion（p122）

- AI 辅助编程工具正在**给开发者带来颠覆（shaking things up）**，提供**非常酷的新能力**；
- 参与者结构：**Amazon、Google、Meta、Salesforce 等大厂全都在场**；**小型创新初创公司**靠**巧妙功能与亲民价格**引人注目；**开源项目**则通过**让顶级 AI 编码工具人人可用**而掀起波澜；
- 趋势判断：**随着模型变得更大更聪明，它们在写、解释、修改代码方面会更强**；
- 对企业的结论：**面向未来，成功的企业会让这些工具顺滑地融入开发者已经在做的工作中**。

> [!question] 第 5 章自测
> 1. CodeWhisperer 的两个版本差异？**最多可设几种定制**？Reference tracker 与 security scan 各查什么？
> 2. Duet AI 基于哪个模型？它的三项安全/治理能力各是什么？四个生态伙伴分别解决什么问题？
> 3. Tabnine 的安全机制（tokenize + 加密 + 不存储 + SOC-2）与**训练数据只用哪三类许可**？三档价格？
> 4. Replit 自研 LLM 的训练规模与语言数？公开 repl 的代码**自动采用什么许可**？
> 5. Cody 的三条示例提示词？Liu 关于"开发者 80% 时间"的论断？
> 6. CodeWP 针对哪个平台？W3Techs 的数据是多少？两个独家能力？
> 7. Warp 用什么语言写的？CLI 的五个短板？三档 AI 请求额度？
> 8. Bito 的上下文窗口多大？用什么数据库？内存泄漏为什么难排查？
> 9. Cursor 的三个技术数据（向量数、代码库数、高级技术）？两位用户对它"上限"的判断是什么？
> 10. Code Llama 的三个规模、训练 token 数、上下文长度？HumanEval / MBPP 分数？
> 11. StableCode 用 RoPE 替代了什么方法？三个 3B 版本的差异？
> 12. StarCoder LLM 是谁合作的？参数与语言数？

---

### 第 6 章 ChatGPT and Other General-Purpose LLMs（p123）

> [!abstract] 本章主线
> 通用 LLM 与"编码专用工具"的**分工**：
> - **不如专用工具的方面**：**IDE 集成、精细的安全机制、训练代码类型的护栏（guardrails）**；
> - **专用工具做不到的方面**：**规划与头脑风暴（planning and brainstorming）**——这是通用 LLM 的主场，也是**第 7 章的前置**。
>
> 本章覆盖 **ChatGPT / GPT-4 / Gemini / Claude**，以及把它们接入工程流程的四个抓手：**Browse with Bing 联网、Tedious Tasks（regex / starter code / README）、跨浏览器兼容、Bash 与 GitHub Actions**，最后是**插件与 GPTs 的扩展机制**。

> [!tip] 本章定位
> 复习时把注意力放在**任务分类**上：哪些任务该找 IDE 内的 Copilot（补全、私有上下文），哪些该找通用 LLM（解释、写文档、配置、跨领域推理）。

#### 6.1 ChatGPT（p123）

**名字与发布**：**ChatGPT** = **Chat Generative Pretrained Transformer**，**2022 年 11 月 30 日**横空出世。OpenAI **几乎没有做市场投放**，但结果**根本不需要投放**——它自己就爆红并病毒式传播。

**增长数据（互联网史上最快的记录）**：

| 指标 | 数值 |
|---|---|
| 达到 **100 万用户**用时 | **仅 5 天** |
| 几个月内用户数飙升至 | **1 亿** |
| 地位 | **互联网史上增长最快的平台** |
| **2023 年 9 月**访问量 | **超过 15 亿次** |
| 收入 | 从 2022 年的**仅 $2,800 万**暴增至 **$12 亿** |

OpenAI 政策负责人 **Sandhini Agarwal** 的感慨：

> "我想这对我们所有人来说绝对是个惊喜——**人们竟然如此大量地开始使用它**。我们在这类模型上工作太久，**有时会忘记它们在外部世界看来有多令人惊讶**。"

**OpenAI 背景（原书给出）**：

| 时间 | 事件 |
|---|---|
| **2015** | 成立，硅谷名人背书：**Elon Musk、Sam Altman、Greg Brockman、Ilya Sutskever、John Schulman、Wojciech Zaremba**；他们准备投入**最多 10 亿美元**启动 |
| 早期形态 | **非营利**、偏学术氛围，员工多为**数据科学与 AI 的 PhD** |
| 使命 | 实现 **AGI（artificial general intelligence）**——**能在大多数重要任务上超越人类的技术**；目标带有利他成分：**为更大的善使用 AGI，避免任何可能伤害人类、或让少数人掌握过多权力的用途** |
| 早期做法 | 专注研究并分享成果；**公开专利与代码**，与其他机构合作 |
| 转折 | 打造前沿生成式 AI 系统的**成本极为高昂** → 为了维系梦想并招到对的人 |
| **2019** | 成立**"有上限（capped）"的营利性公司**——可**合法从风投与战略投资人融资**，并可**给员工股份**；同年 **Microsoft 投资 10 亿美元**（后续几轮累计约 **30 亿美元**） |
| **2023 年 4 月** | 微软**全力加码，追加 100 亿美元** |

#### 6.2 GPT-4（p124）

**为什么 GPT-4 在代码生成上表现多样**：归因于**多样化的训练数据覆盖广泛来源**——这种广泛训练使其在多项**专业与学术基准上达到人类水平**，且**在大多数编程语言上持续优于 GPT-3 与 GPT-3.5**。

**两大成因**：

1. **更强的能力去跟随用自然语言表达的复杂指令**，并生成**更有深度的技术或创意作品**；
2. **32K 上下文窗口**。

**基准对比数据（本节的核心表格）**：

| 基准/场景 | 模型 | 成绩 |
|---|---|---|
| **HumanEval 通过率** | GPT-4 **基础版** | **67%** |
| **HumanEval 通过率** | GPT-4 + **Reflexion**（一个基于 LLM 构建复杂 agent 的框架） | **88%** |
| **Codeforces 评分** | GPT-3.5 | **260 分** |
| **Codeforces 评分** | GPT-4 | **392 分** |

> [!warning] 关键解读：不要被 88% 迷惑
> 作者明确说明：**GPT-4 在竞技编程领域仍是"新手"，这些分数处于最后 5%**。尽管进步很大，**要匹敌人类在难题上的技能仍有大量要追赶的地方**。
> 另外注意：**88% 是"GPT-4 + Reflexion"的成绩，不是 GPT-4 本身** —— 说明**agent 化的外层框架能带来约 21 个百分点的绝对提升**，这是第 3 章 §3.11 Agent 的直接量化证据。

#### 6.3 Navigating ChatGPT（p125）

**本章使用版本**：**ChatGPT Plus**（Premium），**$20/月**。四项权益：

| 权益 | 说明 |
|---|---|
| **Always in** | 即使大家都在用 ChatGPT，**付费订阅者在高峰时段获得优先访问** |
| **Quick replies** | 回答更快，聊天更顺、更有趣 |
| **First dibs on new offerings** | 有新功能或升级时，**Plus 会员优先试用** |
| **Latest model** | 可访问最新模型 |

> [!info] 建议复习原书图表：图 6-1（p126）
> ChatGPT 界面布局；
> **核心结论：左上角悬停下拉可选**模型**或进**插件商店**；左侧按钮**新建会话**；左下角是**用户资料区**（查看套餐、改设置、加 custom instructions）；还可切换主题（**system / dark / light**）；底部是**提示词输入框****。

**连续对话示例**：

```text
Prompt: Write a Python code snippet that calculates the factorial of a number.
```

接着问：

```text
Prompt: What is another way to create this code?
```

→ ChatGPT 给出另一种方案（**迭代法 iterative approach**）。如果不懂什么是迭代，**可以继续在同一个 chat 里追问**。

**会话管理**：

| 功能 | 操作 |
|---|---|
| 自动命名 | ChatGPT 会把会话标为 `"Factorial Calculation in Python"`；**点旁边图标可重命名**，另有**删除图标** |
| 新建会话 | 点**铅笔图标** → 得到空白屏幕 |
| **清空所有线程** | 点左下角**资料 → Settings and Beta → Clear** |

> [!warning] 两条极易踩的坑
> **① 会话是自包含的（each session is self-contained）。** 若你在**之后的另一个会话**里问它之前写的阶乘代码，**它不知道你在指什么**。
> **② 上下文窗口决定"记得多少"。** **GPT-3.5 为 16K，GPT-4 为 32K**——超过这个范围的历史对话会被遗忘。

**数据与隐私选项（Settings & Beta 内）**：

| 选项 | 效果 |
|---|---|
| **关闭聊天历史与模型训练** | 新聊天**不会被用于训练 AI**，也**不出现在侧边历史**；但 **OpenAI 仍会保留所有聊天 30 天**（**主要用于法律目的**）后才永久删除 |
| **分享聊天（Sharing chats）** | 可把有趣的线程**转成链接分享** |
| **下载聊天数据** | 会**通过邮件把你所有 ChatGPT 对话发给你** |

> 旁注：**ChatGPT 有时会在生成中途停下**——通常会出现 **Continue** 按钮，点击即续写；**若没有按钮，就在提示词里输入 `continue output`**；若它给的不是你想要的，点 **Stop Generating** 暂停。

##### 6.3.1 Mobile App（p128）

| 能力 | 说明 |
|---|---|
| 平台 | **iOS 与 Android**；与网页版**相当相似**；但**目前不带插件类功能** |
| **语音对话** | 在设置里的 **New Features** 中**选择加入（opt in）**；开启后点主屏**右上角耳机图标**即可说话 |
| 声音选择 | 可从 **5 种不同声音**中选择 |
| 技术支撑 | 语音系统由生成式 AI **文本转语音模型 Whisper** 实现 |
| **图片分享** | 可**拍任何东西（物体、地标、甚至代码）**再与 ChatGPT 讨论 |
| 绘图工具 | App 内有**便捷的绘图工具**，可**在讨论时高亮图像的特定部分** |

##### 6.3.2 Custom Instructions（p129）

**价值**：**调整回复的呈现方式以贴合需求**；**省时间**——不必每次聊天都重新微调回复或想新提示词。**在个人资料中开启**。

**需要回答的两个问题（原书原文）**：

```text
ChatGPT: What would you like ChatGPT to know about you to provide better responses?
ChatGPT: How would you like ChatGPT to respond?
```

**书中给出的完整填法示例（可直接复用为团队规范模板）**：

```text
ChatGPT: What would you like ChatGPT to know about you to provide better responses?
Developer: I am a programmer working with a team that follows the PEP 8 style guide
for Python code. We value clean, readable code and adhere to best practices. I usually
work on data processing and analysis tasks, and I often need help with writing efficient
and well-structured code.
```

```text
ChatGPT: How would you like ChatGPT to respond?
Developer: I would like ChatGPT to provide Python code snippets that adhere to the
PEP 8 style guide. It should prioritize readability and best practices in coding. When
suggesting solutions, I prefer explanations as to why a particular approach is
recommended and how it aligns with PEP 8 standards. I would also appreciate it if ChatGPT
could point out any common pitfalls or errors related to the task at hand and provide
tips for avoiding them.
```

> [!note] 为什么 custom instructions 是最被低估的功能
> 注意第二条回答里包含**三个可验收要求**：① 代码遵循 **PEP 8**；② **解释为什么**这样推荐、以及**如何对齐 PEP 8**；③ **主动指出常见坑与规避技巧**。
> 这相当于把第 3 章 §3.8.1"Be Specific"的**要求固化成默认值**——**一次配置，长期生效**。

#### 6.4 Browse with Bing（p129）

**要解决的问题**：ChatGPT 的训练**截止于 2023 年 4 月**——**对开发者是麻烦**，因为库、框架、工具变化太快，此后可能冒出大量新特性/新能力，ChatGPT **不会是最新的**。

**解法**：**Browse with Bing**，可做**实时网络搜索**来给出答案。

**示例场景：LangChain**（2022 年末出现，演进很快；设计目标是让**用 LLM 做应用开发更顺**）。

**激活方式**：在提示词里加入类似 **"Use the internet for this response"** 的语句。原文四条示例提示词（**原样保留**）：

```text
Prompt: Tell me about the LangChain framework and its primary features. Use the internet for the response.
```

```text
Prompt: Check the internet for introductory resources or documentation for getting started with LangChain.
```

```text
Prompt: Browse the internet for examples of applications that have been built using the LangChain framework.
```

```text
Prompt: Look up any recent updates or releases related to the LangChain framework. Use the internet for the response.
```

**效果与格式改写**：对第一条提示词，ChatGPT 给出 **LangChain 的五个主要特性**（图 6-4）。还可以改格式：

```text
Prompt: Turn this into a table.
```

> [!info] 建议复习原书图表：图 6-4（p131）、图 6-5（p132）
> 图 6-4：Browse with Bing 研究出的 LangChain 五大特性；
> 图 6-5：把上述内容**改写成表格**后的结果。
> **核心结论：`"Turn this into a table."` 这类**极短的格式改写指令**本身就是最高效的提示词技巧之一——不必重新提问，只要追加一句**。

> [!warning] Browse with Bing 的三个使用注意
> 1. **慢**：可能几秒、甚至一分多钟；**有时会卡住并报错，可能需要试几次**——"ChatGPT 有时挺情绪化（temperamental）"；
> 2. **必须点击来源链接核验**：输出常带有信息来源链接，**务必点开验证**；"毕竟 ChatGPT 生成的一切都得打个折扣"；
> 3. **来源可能是社交媒体帖子**——**不总是最可靠的来源**。

> [!info] 建议复习原书图表：表 6-1（p133）
> 引导 ChatGPT 使用特定来源的四类方法；
> **核心结论：联网搜索的质量可以用**提示词级的来源约束**来提升——域名限制、学术关键词、日期过滤、专业协会，四招叠加能显著降低"引用社媒"的概率**。

| 方法 | 说明 |
|---|---|
| **域名限制（Domain restriction）** | 用 **`site` 操作符**把搜索限制到 **`.edu`、`.gov`** 等可信域名，或**特定可信组织** |
| **使用学术关键词** | 例如 **`peer-reviewed`、`journal`、`study`、`research`** |
| **使用出版日期过滤** | 按**近期出版日期**过滤，以获取**当前且相关**的信息 |
| **专业/学术协会** | 指定**专业或学术协会**，以寻求**权威出版物或报告** |

**实测局限（重要且诚实的一条）**：作者用下面这条提示词测试 ChatGPT 生成 LangChain 代码：

```text
Prompt: I want to write a Python program that uses the LangChain framework. It will
have the following features:
1. Get input from the user about a topic.
2. Select the type of content to create: blog or social media post.
3. Use LangChain to access the OpenAI API to create either the blog or social media
post based on the topic.
```

**结果**：

| 部分 | 表现 |
|---|---|
| 基础 Python 代码结构（用户输入） | **做对了**（"毫不意外，ChatGPT 在 Python 上很犀利"） |
| **LangChain 代码** | **错得离谱**——**把 LangChain 库的 import 搞错了**，还漏了别的东西 |
| **调用 OpenAI API** | **完全不知道怎么做** |

**作者的结论**："**Browse with Bing 目前主要适合日常的通用问题**——至少现在是如此。"

#### 6.5 Tedious Tasks（p133）

**背景**：软件开发步骤繁多（规划、编码、测试……），其中**重复性编码最拖人**——枯燥、极度耗时。开发者常困在**写同样的例行代码、修 bug、审代码**上；这些虽重要，但**不是软件开发中有趣、有创造力的部分**。此外，**跟上新语言、框架、工具的节奏**本身也令人不堪重负。AI 工具（如 ChatGPT）能**缓解这些无聊部分**。

##### 6.5.1 Regular Expressions（p134）

**为什么正则是典型痛点**：**正则表达式（regex）** 是处理文本的利器——像一个**强大的查找替换**，能在字符串中识别模式。但 **regex 就像学一门全新的符号与命令语言**，**烧脑（brain twister）**；记住那些反斜杠、点、方括号的奇怪组合**足以让人头昏**，"**有时感觉需要一枚秘密解码环才能看懂**"。

**反面示例（原书原样保留）**——强密码校验正则：

```text
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$
```

用途：**验证强密码**——要求**至少 8 个字符，包含一个大写字母、一个小写字母、一个数字、一个特殊字符**。

**ChatGPT 生成正则的四组示例（提示词 + 产出正则，全部原样保留）**：

| # | 提示词要点 | 生成的正则 |
|---|---|---|
| 1 | **邮箱**：以字母数字开头，后跟可选的点/连字符/下划线，然后是 `@`，再是字母数字、一个点，最后是 **2 到 6 字符**的域名 | `^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,6}$` |
| 2 | **URL**：可以 `http` 或 `https` 开头，后跟 `://`，然后是含字母数字与点的域名；其后可选以 `/` 开头的路径（含字母数字、斜杠、点、连字符）；结尾可选 `/` | `^(https?:\/\/)?([\da-z.-]+)\.([a-z.]{2,6})([\/\w .-]*)*\/?$` |
| 3 | **日期 MM/DD/YYYY**：月 **01–12**、日 **01–31**、年在 **1900s 或 2000s** | `^(0[1-9]|1[0-2])\/(0[1-9]|[12][0-9]|3[01])\/(19|20)\d\d$` |
| 4 | **IPv4**：每个八位组是 **0–255** 的数，用点分隔 | `^(25[0-5]|2[0-4]\d|[0-1]?\d\d?)\.((25[0-5]|2[0-4]\d|[0-1]?\d\d?)\.){2}(25[0-5]|2[0-4]\d|[0-1]?\d\d?)$` |

**反向能力：解读正则**

```text
Prompt: What is this regex? ^(\(\d{3}\)\s?|\d{3}[-.])\d{3}[-.]\d{4}$
```

→ ChatGPT 回答：这是用于**匹配北美电话号码格式**的。

> [!tip] 可迁移的模式
> 正则这种"**符号密集、可验证性强**"的任务最适合 AI：**提示词用自然语言描述约束（"月 01–12"），产出符号表达式**——而**正确性可以用测试用例立刻验证**，不必凭感觉信。

##### 6.5.2 Starter Code（p135）

**定义**：**starter code** 是**给你先手的初始代码片段或模板**。

**三重价值**：

| 价值 | 说明 |
|---|---|
| 省时 | 大幅节省时间 |
| **学习工具** | 如果你是编码新手，**翻看 starter code 能帮你弄清东西是怎么运作的** |
| **一致性** | 帮助**保持一致性**，尤其**在需要所有人步调一致的大团队**中 |

**示例：Express.js 基础服务器（原样保留）**

```javascript
const express = require('express');
const app = express();
const port = 3000;
app.get('/', (req, res) => {
 res.send('Hello, World!');
});
app.listen(port, () => {
 console.log(`Server running at http://localhost:${port}`);
});
```

**作者点评**：这是用 **Express.js**（Node.js 的流行 Web 框架）创建基础 Web 服务器的**简洁清晰示例**；**它之所以是好 starter code，是因为简单、且使用了核心要素**。

> [!info] 建议复习原书图表：表 6-2（p135）
> 各语言/框架的 starter code 提示词模板；
> **核心结论：这类提示词的统一句法是 `"Show me how to ..." / "What is the starter code for ..." / "Can you give me an example of ..."`——句式几乎不重要，**关键是点明语言/框架 + 具体构件**（basic server、simple component、Activity、UIViewController）**。

| 语言/框架 | 提示词（原样保留） |
|---|---|
| Node.js / Express.js | `"Provide an example of a basic Express.js server."` |
| React（JavaScript） | `"How do I create a simple React component?"` |
| JavaScript | `"Can you show me how to define a simple function in JavaScript?"` |
| Android（Java） | `"What is the starter code for a basic Android Activity in Java?"` |
| Python / Flask | `"Can you give me an example of a basic Flask application?"` |
| Vue.js（JavaScript） | `"Show me how to set up a basic Vue instance."` |
| Django（Python） | `"How can I start a new Django project with a simple view?"` |
| Swift（iOS） | `"What's the starter code for a simple UIViewController in Swift?"` |

##### 6.5.3 GitHub README（p135）

**README 的角色**：**仓库的"迎宾垫（welcome mat）"**——让人了解项目**是干什么的、做什么用、怎么用**。通常叫 **`README.md`**，用 **Markdown** 写（为了好看易读），显示在**仓库主页**。

**为什么重要**：写得好的 README **让查看项目的人一切更顺**；**定下基调**，让项目**更清晰**——无论是使用者还是贡献者；它还**写明规则与预期**。

**为什么难写（三条）**：

1. 要在"**给出所有有用细节**"与"**保持简洁**"之间找到甜蜜点；
2. 开发者**专注编码**，容易**跳过重要部分**，**没意识到"对自己显而易见的东西对别人并不明显"**；
3. **写 README 需要文字功底**，而这**未必是开发者的强项**；此外**随着项目成长变化，保持 README 更新本身就是一摊事**——"确实是场杂耍（juggling act）"。

**示例提示词（原样保留）**：

```text
Prompt: Write a GitHub readme for my project named "Recipe Finder." This project is
developed using Vue.js and helps users find recipes based on the ingredients they have.
Users need to input the ingredients they have, and the app will return a list of recipes
they can cook with those ingredients. To kickstart, simply clone the repository, run
npm install, insert your API key into the .env file, and execute npm start to launch
the app.
```

**ChatGPT 的产出结构**：先写项目介绍，然后包含 **Features、Getting Started、Usage、Contributing、License、Acknowledgments** 等章节。

> [!warning] 易错点：README 里的"假设"
> ChatGPT **对某些章节做了假设**——例如它**自行写明项目使用 MIT License**。
> **这不是它知道的事实，而是它补的默认值。** 正确做法：**继续用提示词追问细节、纠正假设**。
> 旁注建议：若不知道选哪个开源许可，可参考 **Choose a License（https://choosealicense.com）**。

#### 6.6 Cross-Browser Compatibility（p136）

**定义**：确保你的网站或 Web 应用**在不同浏览器上都正常工作**。**为什么重要**：用户很可能用**各种浏览器**（Chrome、Firefox、Safari、Edge）**访问，而这些浏览器还有众多版本**。

> [!info] 建议复习原书图表：表 6-3（p137）
> 浏览器兼容性相关提示词（三类）；
> **核心结论：兼容性问题的提问万能句型是**"我想用 X 特性，但 Y（旧浏览器）不支持，怎么办？"**——把"想用的特性 + 不支持的平台"一起说清，AI 就会给出正确的降级/前缀/替代方案**。

| 类别 | 提示词（原样保留） |
|---|---|
| **HTML5 与 CSS3 特性** | `"I want to use the placeholder attribute in my input fields, but it doesn't work in older versions of Internet Explorer. How can I create a fallback?"` |
| **CSS 前缀** | `"I want to use the transition property in my CSS, but I want to ensure it's compatible across all browsers. How should I write it?"` |
| **JavaScript 功能** | `"I am using the fetch function in JavaScript to make HTTP requests, but it's not supported in Internet Explorer. What can I do?"` |

#### 6.7 Bash Commands（p137）

**定义**：输入到终端、**与计算机系统交互的指令**，能完成许多任务——**在文件中移动、监控计算机在做什么、操作文件**。

**为什么难**：① 对 **Unix/Linux 世界的新手**尤其难——**有些命令的写法隐晦难懂**，需要**相当的时间与实践**才能真正熟练；② **命令极多，每个都有自己的选项与花样**；③ 虽然有网络资源，但**即便是老手也可能记不住不常用或刚学的命令**。

**用 ChatGPT 当 bash 命令的虚拟助手**，原文七条示例提示词（**原样保留**）：

```text
Prompt: How can I use a bash command to list all the files in a directory sorted by modification time?
Prompt: What is the bash command to count the number of lines in a file?
Prompt: How can I create a directory and navigate into it using a single command?
Prompt: How can I redirect the output of a command to a file?
Prompt: What is the command to search for a specific process running on my system?
Prompt: How can I compress a directory into a ZIP file using bash?
Prompt: What command should I use to change the permissions of a file in bash?
```

#### 6.8 GitHub Actions（p137）

**定义**：内建于 GitHub 的 **CI/CD（持续集成与持续部署）** 工具，让开发者**直接在仓库里搭建、定制并运行软件开发工作流**。

**关键概念链（原书明确）**：

| 概念 | 说明 |
|---|---|
| **workflow（工作流）** | 你在**工作流文件**中定义的一组**自动化流程** |
| **jobs** | workflow **由 jobs 组成**，每个 job **做一件不同的事**：跑命令、设置流程、或运行 action |
| 语法 | 用 **YAML** 编写 |
| **触发器** | 特定行为发生时启动，例如**推送代码、新建 issue、或定时（scheduling times）** |
| 收益 | 开发者可以**直接在 GitHub 上构建、测试、部署代码**，让开发流程**更顺、更自动化** |
| 可复用 | 可**分享、复用、甚至调整其他开发者的 actions**——对**团队协作与知识共享**很好 |

**ChatGPT 生成 GitHub Actions 的四条示例提示词（原样保留）**：

```text
Prompt: Create a GitHub Actions workflow template to build and deploy a static website using Hugo, with deployment to GitHub Pages.
```

```text
Prompt: Generate a GitHub Actions workflow template for a Java project using Maven, including steps for compiling the code, running tests, and packaging the application.
```

```text
Prompt: Create a GitHub Actions workflow template for a Dockerized application, including steps for building the Docker image, pushing it to Docker Hub, and deploying it to a Kubernetes cluster.
```

```text
Prompt: Generate a GitHub Actions workflow template for a React Native mobile application, including steps for installing dependencies, building the app, and uploading the APK to a specified Google Drive folder.
```

> [!note] 这四条提示词的共同结构（可直接套用）
> `Create/Generate a GitHub Actions workflow template for **<技术栈>**, including steps for **<步骤1>、<步骤2>、<步骤3>**`（+ 可选的**目标环境**）。
> **工程含义：CI/CD 配置是"高度模板化 + 易验证"的产物——它天生适合 AI 生成，因为跑一次就知道对不对。**

#### 6.9 Plugins（p138）

**定义**：**ChatGPT plugins** 是**使用 OpenAI LLM 能力的迷你应用（mini apps）**。它们**打开了通往外部数据库与应用的门**——"**就像拥有你自己的 iOS 或 Google Play 应用商店**"。

**启用路径（三步）**：

1. 进入 **profile → Settings → Beta Features** 确认功能已激活；
2. **悬停在屏幕顶部的 GPT-4 图标上**，选择 **Plugins**；
3. 进入插件商店界面。顶部可**筛选 popular / new / all / installed 并搜索**。

> [!info] 建议复习原书图表：图 6-6（p139）
> ChatGPT 插件商店界面；
> **核心结论：插件商店的分类（popular / new / all / installed）+ 搜索框，就是"给 LLM 装外部能力"的入口——这是 LLM 从"聊天"转向"工具调用"的第一步**。

##### 6.9.1 The Codecademy Plugin（p139）

**安装与激活**：先按 **Install**；然后到屏幕顶部**点下箭头**，再**点 Codecademy 图标**激活。

**两大功能**：

| 功能 | 说明 |
|---|---|
| **课程/路径推荐** | 根据用户的**目标与经验水平**找到特定课程或学习路径。例如对 **AI 与 ChatGPT** 感兴趣的用户可索取课程推荐，插件会给出一份相关课程清单，**含描述、以及课程是免费还是付费的信息** |
| **技术文档速查工具** | 提供**指向文档与文章的链接**，含更详细信息 |

**实测提示词（原样保留）**：

```text
Prompt: What is the best doc or article for explaining arrays in JavaScript?
```

> [!info] 建议复习原书图表：图 6-7（p140）
> Codecademy 插件回应"JavaScript 数组"资源请求；
> **核心结论：顶部图标显示系统正在调用插件，正文先说明"该主题资源很多"，然后**收敛到三个文档链接**——这就是**检索 + 精筛**的典型插件行为模式**。

##### 6.9.2 The AskYourDatabase Plugin（p140）

**动机（典型"痛点驱动"的插件）**：**Sheldon Niu** 常使用 ChatGPT 写 SQL，但很麻烦——**每次都要解释整个数据库 schema**，而且**要把输出复制粘贴到终端去运行**。他想："**如果 ChatGPT 能直接和数据库对话呢？**" → 于是有了 AskYourDatabase。

**能力与收益**：

- 用 ChatGPT **轻松完成数据库 schema 的原型设计**；
- **查询数据变得轻而易举**；
- **更好的是：可以跳过那些通常需要大量配置的传统 BI（business intelligence）工具**。

##### 6.9.3 Recombinant AI Plugin（p141）

**作者与动机**：**Mark Zahm** 自己开了 AI 咨询公司，为让**使用 GitHub 与 GitLab 仓库的开发者**更省事而做了这个插件。

**能力**：让 ChatGPT **把握整个程序的大意**，同时**筛出细节**；
**用户收益**：能**扎实掌握自己的代码**，从而在**调整、分析、或把自己的想法融合进软件**时更好下手。

**Mark 的自我定位（很精辟）**：他把这个叫做 **"conversational IDE"（对话式 IDE）**。

**三类应用（原书列出）**：

1. **传统任务**：存储代码片段或提示词；
2. **用项目与文件系统来构建复杂任务清单和链式思考（chain-of-thought）提示词**；
3. **保存关于最新编程库的重要信息**。

> 旁注：**你可以在自己的 GPT 里加入第三方 API**——通过选择 **Actions** 实现。

#### 6.10 GPTs（p141）

**定义**：你可以**创建自己的定制版 ChatGPT**，称为 **GPT**；**搭建非常容易——通常只要几分钟**。

**贯穿示例：软件开发的 style guide（风格指南）**

**style guide 包含什么**：变量命名规则（**让所有人都看得懂**）、**正确的缩进方式**、**团队遵循的特定编程模式或实践**。作者形容得很形象：**"它是你代码的着装规范（a dress code for your code）"**。

**要解决的问题**：让一切**统一整洁** → **每个人更容易读懂并理解代码库**，在**大项目**中"是救命稻草"。**但有个坎**：新人对这些规范**可能有点吃不消**——你习惯了某种写法，突然要适应新标准。

**创建步骤**：

| 步骤 | 操作 |
|---|---|
| 1 | 在 ChatGPT 主屏**左上角选 Explore → Create a GPT** → 得到**左右两个面板**（左=构建区，右=预览区） |
| 2 | 输入起始提示词：`Prompt: Make a system that enforces a software development style guide.` |
| 3 | ChatGPT **开始生成 GPT 的 instructions**。这条提示词**有些含糊**，所以**它会提问以获取更多信息**；**它先为 GPT 建议名字——"Code Stylist"** |
| 4 | 它接着用 **DALL·E 3** 为 GPT **生成头像**（你也可以**自己上传图片**） |
| 5 | 它会**追问细节**：用什么语言、实践、指南、规则、哪些要避免等。例如告诉它语言是 **Python** 并给出其他要求 |
| 6 | 在面板顶部选 **Configure 标签页**，**上传你的 style guide** |
| 7 | 到右面板**试验**：若要求它写代码，**它会自动用 Python 并遵守你的规则** |
| 8 | 点右上角图标**保存**，它会出现在主屏上；**点击 GPT 图标即可使用** |

> [!info] 建议复习原书图表：图 6-8（p142）
> GPT Builder 的双面板界面；
> **核心结论：GPT Builder 的本质是"用对话把一个 system prompt + 知识文件 组装出来"——它把第 3 章的 system prompt 与 context 组件**产品化**了。这也解释了为什么"几分钟就能建一个 GPT"：你其实一直在写提示词**。

**GPT 应用商店 + 编程类 GPT 示例**：通过 ChatGPT 主屏左上角的 **Explore GPTs** 进入，其中一个分类是**编程（programming）**：

| GPT | 作者 | 能力 |
|---|---|---|
| **GPTavern** | — | 通过名为 **"prompt-gramming"** 的独特方式教学编码；提供 **20 多个热键**来简化编码流程，并给出 **75 个起步学习项目**；平台是**交互式**的，用户可以提问、上传照片、访问命令菜单与 README 作为指引 |
| **DesignerGPT** | **Pietro Schirano** | 专精于**创建并托管**美观的网站 |
| **Screenshot To Code GPT** | **godofprompt.ai** | 上传**网站截图**，转换为**干净的 HTML、Tailwind 与 JavaScript 代码** |
| **Mindmap/Diagram/Chart—PRO BUILDER** | **pyxl.ai** | 帮助**可视化代码与数据库**；用**友好的拖拽编辑器**创建**流程图、图表、时序图**，帮助理解与组织复杂数据结构 |
| **Code Guru** | **Ryan J. Topps** | 提供一系列服务：**评审代码、写 pull request、生成并优化函数、写测试、为既有代码加注释** |

#### 6.11 Gemini（p143）

**为什么 Google 起步慢（原书叙事）**：ChatGPT 出现时**打了 Google 一个措手不及**——即便 Google 在 AI 上有大量早期动作与巨额投资，**仍未准备好迎接生成式 AI 浪潮**。Google 当时**对跳入这项新技术很谨慎**——**担心其准确性，以及它对利润丰厚的广告业务的影响**。但 **2023 年初 Google 股价下挫**，这震动了局面 → 公司决定行动，推出 **Bard** 作为对 ChatGPT 的回应。Bard **开头有些磕绊，但随后变好**，渗入不同 Google 应用，并帮助股价回升。

> [!note] 一个重要事实（易记错）
> **2024 年 2 月，Google 把 Bard 平台改名为 Gemini。**

**产品线与定价**：

| 版本 | 价格 | 模型 |
|---|---|---|
| **免费版** | 免费 | — |
| **Gemini Advanced** | **$19.99/月**（**前两个月免费**） | 使用 Google 最精密的 LLM：**Ultra 1.0** |

Google 对 Ultra 1.0 的官方描述："**它能帮你在更高级的编码场景中工作，充当想法的共鸣板，并帮你评估不同的编码路径。**"

**移动版**：Google 也发布了 **Android 与 iOS 的 Gemini App**；在 App 里可以**打字、说话、或用图像**与 LLM 交互。

> [!info] 建议复习原书图表：图 6-9（p144）
> Gemini 界面——可管理 chat 会话、输入文本/图像/语音转文本；
> **核心结论：左侧是会话列表（可用汉堡图标隐藏、可重命名/删除、还可 **pin 常用 chat**），左下角 **Activity** 可按时段清除条目并**决定是否保留你的提示词**；右侧是**上传图像**与**麦克风（语音转文本）**入口**。

**Gemini 的图像能力**：**提取文本、识别物体与场景、回答关于图片的问题、甚至生成有创意的文本格式**。

**插件（extensions）现状（重要限制）**：

- Gemini 有插件，叫做 **extensions**；
- **目前只支持 Google 自家应用**：**Flights、Hotels、Maps、Workspace、YouTube**；
- **没有第三方扩展。**

**联网能力**：Gemini **有实时互联网访问**，且**回答会附带引文（citations）以便你核验来源**。

##### 6.11.1 Applications（p145）

**为什么 AI 能帮你写表格脚本**：像 **Excel 与 Google Sheets** 这类生产力工具**不只是做表格**——它们**有自己的编程语言**来放大能力：

| 工具 | 内置语言 | 能力与生态 |
|---|---|---|
| **Excel** | **VBA（Visual Basic for Applications）**，一个"很有分量的编程系统" | 可**编写自己的脚本与程序**；擅长**自动化重复任务、做特殊函数、分析数据**；还自带大量现成功能，如 **PivotTables、Power Query**，并与 **Power BI** 配合做一流的数据可视化与分析 |
| **Google Sheets** | **Google Apps Script**——"像 JavaScript 的表亲" | 可做与 Excel 类似的任务；**额外优势是与 Drive、Gmail 等 Google 应用顺滑集成**；自带一套现成函数，并可通过 **Google Workspace Marketplace** 的**插件**增强；**完全基于云** → **非常适合协作，是 Web 应用与小组项目的稳妥选择** |

**用例 1：解释复杂公式**

```text
Prompt: Explain the following Excel formula: =SUM(OFFSET(A1,1,0,COUNT(A:A),1))
```

→ 对 Gemini 来说理解它**毫无问题**。

**用例 2：写 VBA 脚本（四条示例提示词，原样保留）**

```text
Prompt: How can I create a custom form in Excel using VBA for entering user login details?
Prompt: Can you help me write a VBA script for Excel to protect specific data with a password?
Prompt: I need VBA code to validate email addresses and date formats in my Excel user login sheet. Can you assist?
Prompt: Is it possible to send automated email notifications from Excel using VBA to get updates about user login information?
```

> [!warning] 处理电子表格时必须理解的三层耦合
> 作者强调：**理解数据、公式与脚本之间的关系**很重要——**知道它们如何"共舞"，才能搭出强大且不出错的模型**。
> 原因：**你若改动数据，这个变化会沿公式层层传递，并影响脚本的输出**——"**不知不觉间，你的最终结果就整个反过来了（done a total 180）**"。

**用例 3：加载并分析 Excel 文件**——Gemini 可以**加载并分析 Excel 表格**，然后**就表格提问**（例如获得**逐步理解**，或**高亮数据的某一部分或某段逻辑**）。

以**图书销售数据**为例的四条示例提示词（原样保留）：

```text
Prompt: Can you show me how to find the highest royalty amount earned by an author in Excel?
Prompt: I want to calculate the inventory turnover rate for each book in Excel. What formula should I use?
Prompt: How do I create a stock shortage alert in Excel, indicating when to order more based on the reorder level?
Prompt: How do I calculate the percentage of positive reviews (ratings 4 or higher) for books in Excel?
```

##### 6.11.2 Gemini for Coding（p146）

**语言覆盖**：**超过 20 种**计算机编程语言。

**示例提示词**：

```text
Prompt: Generate a TypeScript function that converts a temperature from Celsius to Fahrenheit.
```

**响应处理（三条关键交互）**：

| 功能 | 位置/操作 | 说明 |
|---|---|---|
| **Show drafts** | 响应**右上角** | 点击后**能看到 Gemini 的 3 个版本回答**——**这是为编码任务获取更好思路的途径** |
| 代码清单 + 解释 | — | 与 ChatGPT 一样，**响应含可复制的代码清单**，且 **Gemini 也提供解释** |
| **底部图标操作** | 见图 6-11 | 见下表四项 |

> [!info] 建议复习原书图表：图 6-10（p147）、图 6-11（p148）
> 图 6-10：Gemini 响应"创建 TypeScript 函数"的请求；
> 图 6-11：响应底部的图标提供各种操作选项。
> **核心结论：Gemini 的响应对象上有一整套**后处理动作**（评价 / 改写 / 分享 / 复核），这形成了"生成 → 校验 → 调整 → 落地"的闭环入口**。

**响应底部的四个操作**：

| 操作 | 说明 |
|---|---|
| **Evaluation（评价）** | 点**thumbs-up / thumbs-down** 给出反馈 |
| **Modify this response（改写此响应）** | 点**过滤器图标**，可让回答变得 **shorter / longer / simpler / more casual / more professional** |
| **Share（分享）** | 可作为**公开链接**分享；也可**导出到 Google Docs 或 Gmail 草稿** |
| **Double-check the response（复核响应）** | 点 **Google logo**，Gemini 会**审查该回答的准确性**，**可能提供支持性链接** |

#### 6.12 Claude（p148）

**出身**：**2021 年**，**兄妹组合 Dario 与 Daniela Amodei** 创办了自己的创业公司 **Anthropic**。他们**曾是 OpenAI 的大人物**，但想打造**一种不同形态的生成式 AI 平台**。他们的愿景聚焦于**让 AI 更安全**，例如**尽量减少偏见**——这被称为 **constitutional AI（宪法式 AI）**。

**编码能力数据**：

| 指标 | 数值 |
|---|---|
| **Codex HumanEval**（Python 编码测试）得分 | **71.2%** |

**最大优势：上下文窗口**：

| 项目 | 数值 |
|---|---|
| [[上下文窗口]] | **100,000 tokens** |
| 意义 | **能处理大型代码清单（large code listings）** |
| 文件上传 | **可上传 PDF 等文件** |

> [!info] 建议复习原书图表：图 6-12（p149）
> Claude 主屏——列出**过往活动**，并可**输入提示词与上传文件**；
> **核心结论：顶部是提示词输入 + **最多上传 5 个文件**；下方是按"多少天前"分组的**历史活动列表**——这是"文件级上下文"而非"仓库级上下文"的产品形态**。

**示例提示词（原样保留）**：

```text
Prompt: Can you write a JavaScript function that reverses a string?
```

**定价**：与 ChatGPT 一样**有免费档**；也可**付 $20/月**获得付费版。升级后得到：

1. **5 倍使用容量**；
2. **高流量时段的优先访问**；
3. **新功能的早期访问**。

#### 6.13 Conclusion（p150）

- 本章游历了几大 LLM：**ChatGPT、Gemini、Claude**；
- 检视了它们的核心功能：**代码生成、插件、实时上网、处理大块信息**；
- 结论：**它们可能比不上专用编码工具，但当你想加速软件开发时，它们仍能提供很多价值**；
- 趋势判断：**随着这些 LLM 持续变好，它们正准备带来更多令人惊叹的 AI 驱动编程突破**。

> [!question] 第 6 章自测
> 1. ChatGPT 的增长数据（5 天 / 1 亿 / 15 亿访问 / 收入）？OpenAI 何时成立、何时转为 capped 营利公司、微软两次投资额？
> 2. GPT-4 在 HumanEval 上的两种成绩（67% / 88%）分别对应什么配置？Codeforces 分数对比？
> 3. GPT-3.5 与 GPT-4 的上下文窗口各是多少？关闭聊天历史后 OpenAI 仍保留多久？
> 4. Custom Instructions 的两个问题分别是什么？
> 5. Browse with Bing 的四条来源约束方法？作者对"用 Bing 写 LangChain 代码"的评价？
> 6. 四组正则示例（邮箱 / URL / 日期 / IPv4）各是什么？强密码正则在原书长什么样？
> 7. GitHub README 提示词的结构？ChatGPT 自行假设了什么？
> 8. GPT Builder 的 8 个创建步骤？五个编程类 GPT 各是什么？
> 9. Bard 何时改名 Gemini？Gemini Advanced 的价格与模型？extensions 目前的限制？
> 10. Excel 与 Google Sheets 各自的脚本语言是什么？Gemini 的四个响应后处理操作？
> 11. Claude 的 HumanEval 得分与上下文窗口？Anthropic 的核心理念叫什么？

---

### 第 7 章 Ideas, Planning, and Requirements（p151）

> [!abstract] 本章主线
> 进入**软件开发的上游**——这是通用 LLM（而非 IDE 内工具）的主场。顺序是：
> **头脑风暴（7.1）→ 市场调研（7.2，含趋势与 TAM）→ 竞争分析（7.3）→ 需求文档（7.4：PRD / SRS / 访谈 / 白板 / 语气）→ 项目计划方法（7.5：瀑布 / Agile / Scrum / Kanban / XP + TDD + Web 设计规划）**。
>
> 本章的隐藏价值：它把"**AI 能帮你做决定吗**"这个问题做了**量化回答**（Wharton 实验、TAM 数据），而不是停留在感觉层面。

> [!tip] 本章定位
> 复习重点：**每个阶段"问什么提示词"** + **哪些环节必须人来做**（决策、验证、取舍）。所有提示词模板都可以直接搬去用。

#### 7.1 Brainstorming（p151）

**为什么需要**：**每天都有成千上万的软件产品冒出来**，要做出真正闪亮、从人群中脱颖而出的东西**绝非散步**。

**第一条提示词（让 LLM 给出头脑风暴的方法论，而非直接给点子）**：

```text
Prompt: What are techniques for brainstorming ideas for new products? Use the internet to research this question.
```

ChatGPT 给出 **10 种**有用方法，原书摘录三种：

| 方法 | 说明 |
|---|---|
| **5 Whys** | 从一个问题出发，**不断追问"为什么"它会发生**。适合**回溯并找出哪里出了错** |
| **Bad Idea** | **故意想一堆糟糕的点子**。**讨论它们为什么这么糟，反而能激发聪明的解决方案** |
| **Starbursting** | 关注**问题而非答案**。用一个**星形图**，用 **who / what / when / where / why / how** 去"轰击"它 |

**深入 starbursting**：

```text
Prompt: How would you use starbursting as a way to come up with a new idea for a software product?
```

ChatGPT 给出**六问的软件化拆解（本节最实用的一份清单）**：

| 维度 | 应思考的问题 |
|---|---|
| **Who** | 想想**谁会使用你的软件** |
| **What** | 深入**你的软件在解决什么问题**。**它与市面上已有的东西有何不同？** |
| **When** | 找出**使用你软件、发布它、以及做更新或修复**的最佳时机 |
| **Where** | 人们可以在**哪些平台或设备**上使用这个软件？ |
| **Why** | 深入**为什么你的软件是必备的**。**为什么人们要选它而不是其他？** |
| **How** | 想想**软件如何运作、你将如何构建与销售它、以及当用户需要帮助时你如何照料他们** |

> 作者评价：走一遍这个流程是**更清晰看清新软件产品想法**的好方法。

**三条"产生点子清单"的提示词（关键：先锁定具体品类、目标人群、要解决的问题）**：

```text
Prompt: I want to develop a health-tracking app for seniors. The problem is the difficulty they face in monitoring chronic conditions and medication schedules. What features can be included to make the app senior-friendly and assist in managing their health more effectively?
```

```text
Prompt: The target audience is college students struggling with managing their finances. What features should a budgeting app include to help them track expenses, save money, and understand financial planning easily?
```

```text
Prompt: I want to create a language learning app for busy professionals who struggle to find time for regular classes. Can you suggest features that cater to their tight schedules and offer quick, effective language-learning sessions?
```

> [!note] Wharton 实验：AI 的点子到底好不好？（本节最硬的数据）
> **方法**：**Wharton 商学院的教授们**在 MBA 创新课上做了对照实验——先让学生产出**一打（12 个）产品或服务点子**，然后用 **GPT-4** 做同样的事。AI 给出的点子里包括"**宿舍友好的厨师套装**"和"**给硬教室座椅用的舒适坐垫**"。
> **评估方式**：用**在线购买意愿调查**，唯一问题是"*如果这个概念可用，你有多大可能购买？*"
> **结果**：
> | 指标 | 学生 | ChatGPT（GPT-4） |
> |---|---|---|
> | 平均"相当靠谱"的点子占比 | **约 40%** | **49%**（略高） |
> | **前 10% 顶级点子（40 个）中的归属** | **仅 5 个** | **35 个** |
>
> **核心结论：AI 在"平均质量"上只小幅领先，但在"顶尖点子"的产出率上呈压倒性优势**——这提示正确的用法是**让 AI 大量产出、再由人挑选**，而不是期待它一次给对。

#### 7.2 Market Research（p153）

**开始项目前该问的三个关键问题**：① **这个工具真的有需求吗？** ② **客户愿意为它掏钱吗？** ③ **市场到底有多大？**

**市场调研的价值**：不是水晶球，但能**降低把时间精力投进一个可能起不来的东西**的风险。

**失败率的硬数据**：**Clayton Christensen**（哈佛教授、畅销书作者）做了大量研究，发现**约 80% 的新产品会失败**；而**在软件项目上，这个数字可能更高**。

> [!info] 建议复习原书图表：表 7-1（p153）
> 著名失败软件应用一览（产品 / 发布年份 / 失败原因）；
> **核心结论：失败原因高度集中在四类——技术/扩展性（Friendster）、竞争被超越（Zune、Vine）、需求与体验错配（Vista、Google Wave、Google+）、外部环境（Quibi 的 COVID-19）。**
> **这是"需求阶段就决定生死"的最直观证据。**

| 产品/服务 | 发布年 | 失败原因 |
|---|---|---|
| **Friendster** | 2002 | **技术问题、可扩展性问题，被 Facebook 超越** |
| **Microsoft Zune** | 2006 | **未能与 iPod 竞争**，音乐市场格局变化 |
| **Windows Vista** | 2007 | **系统要求高、兼容性问题、安全提示（security prompts）** |
| **Google Wave** | 2009 | **界面复杂、用途不清、缺乏用户采纳** |
| **Google+** | 2011 | **错误众多、数据不准确、导航能力差** |
| **Vine** | 2013 | **被 Instagram、Snapchat 等竞争者盖过** |
| **Amazon Fire Phone** | 2014 | **价格高、应用选择有限、功能缺乏吸引力** |
| **Quibi** | 2020 | **短视频内容形态未被接受、竞争激烈、COVID-19 影响** |

**史上最惨失败之一（Atari 的 E.T.）**：

| 项目 | 数值 |
|---|---|
| 电影 | Steven Spielberg **1982 年**《E.T. the Extra-Terrestrial》 |
| Atari 支付给 **Universal Pictures** 的版权费 | **$2,100 万** |
| 额外投入的宣传费 | **$500 万** |
| 实际销量 | 仅约 **150 万份** |
| 剩余 | **250 万份**最终进了**新墨西哥州的垃圾填埋场** |

**用 ChatGPT 做市场调研的三个动作**：

**动作 1：确定目标受众**

```text
Prompt: What are potential target demographics for a project management software program?
```

**动作 2：创建详细用户画像（user personas）**

- persona 是"**给你产品可能用户群体画像的角色**"，细节常包括**年龄、兴趣、职业、生活方式**；
- **绘制这些画像，你就开始理解客户是谁、他们在找什么**。

> [!info] 建议复习原书图表：图 7-1（p155）
> ChatGPT 为项目管理软件开发出的用户画像；
> **核心结论：AI 生成的 persona 把抽象的"目标用户"变成可讨论的具体角色，这是把需求文档从"功能清单"拉向"用户体验"的第一步。**

**动作 3：起草调研问卷（提示词的结构极完整，值得整段背下来）**

```text
Prompt: Could you create a survey focused on understanding what buyers look for in project management software? The survey should include questions that help identify key features, usability preferences, specific industry needs, and any particular challenges buyers want to address with this type of software. Additionally, please include questions that gauge the importance of factors such as cost, support, scalability, and integration capabilities.
```

> [!note] 这条提示词的"四问四因素"结构
> **四类问题**：① 关键功能（key features）；② 可用性偏好（usability preferences）；③ 具体行业需求（specific industry needs）；④ 买家想解决的特定挑战（particular challenges）。
> **四个评价因素**：**成本（cost）、支持（support）、可扩展性（scalability）、集成能力（integration capabilities）**。
> **可直接替换行业复用——这是本书中最像"专业问卷模板"的一条提示词。**

##### 7.2.1 Market Trends（p155）

**做市场调研的四项收益（原书完整列出）**：

| 收益 | 说明 |
|---|---|
| **拿到"内幕信息"** | 了解**用户真正想要什么**，也能**掌握对手在做什么**——"像你的秘密战术手册" |
| **抢占趋势先机** | **在趋势爆发前发现它**，以及**别人可能错过的机会** |
| **安全网** | **减少猜测**，帮你做出**更可能命中目标的明智选择** |
| **服务营销** | **彻底了解受众** → 能做**真正引起共鸣的广告与推广**，而不是"扔出去然后祈祷有效" |

**方法**：模型训练有截止日期，但**有变通办法——在提示词里让它"research the internet"**。

> [!info] 建议复习原书图表：p156 的五条趋势类提示词（原样保留）
> **核心结论：这五条可归纳为固定的"`Research the internet to ...`"模板，槽位有两类——`<software category / field>` 与 `<year>`。**
> **注意 `as of <year>` 的写法：这是给联网搜索加时间锚点的标准手法。**

```text
Prompt: Research the internet to find current trends in <specific software category, e.g., mobile gaming, educational technology> as of <year>.
Prompt: Research the internet to provide an overview of emerging technologies in the software industry that are gaining popularity in <year>.
Prompt: Research the internet to find the consumer behavior trends that are currently influencing the software market, particularly in <target demographic or application type>.
Prompt: Research the internet to find the latest trends in user interface and user experience (UI/UX) design for software applications in <year>.
Prompt: Research the internet to come up with a list of the top software applications in <a specific field or category> and explain what makes them successful in the current market.
```

##### 7.2.2 Total Addressable Market（p156）

**定义**：**TAM（total addressable market，总可寻址市场）** 是**"如果每个可能使用你产品的人都真的用了，你最多能赚多少钱"的估计**。

**三个用途**：① **帮你判断该把精力放哪**；② **如何在市场中定位产品**；③ **增长作战计划该是什么**。它是一次**现实检查**，帮你设定**可实现的**市场份额目标与营收预期。

**为什么 VC 重视 TAM**：**风险投资人（VC）在决定投钱时会给 TAM 很高权重**，因为它**体现了增长潜力**。他们一直在找**投资能起飞的地方**，而**庞大的 TAM 意味着有一个巨大市场等着被开拓**。

**VC 的门槛**：**通常寻找超过 10 亿美元（a billion dollars）的 TAM——而且理想情况下要远高于这个数**。理由：**即便公司只拿下这么大盘子的一小块，利润也可能相当可观**。

**ChatGPT 给出的两类 TAM 估算方法（原书直接引用）**：

| 方法 | 做法 | 特点 |
|---|---|---|
| **自上而下（Top-down approach）** | **收集行业数据与市场调研**，先弄清**整体市场规模**，然后**往里聚焦**——例如**聚焦到你要瞄准的那一块** | 快速，但粒度粗 |
| **自下而上（Bottom-up approach）** | 估算**有多少人或企业可能买你的产品** → 猜**其中有多少人真的会买（你的转化率 conversion rate）** → 再想**每个客户能带来多少收入** | **更费工，但能给出更清晰、更贴合自身情况的图景** |

**实战示例提示词（原样保留）**：

```text
Prompt: SilverConnect Health is a health tech startup focusing on telemedicine services. The target market is in the United States, with a focus on elderly populations in urban areas. What is the current size of the telemedicine services market for SilverConnect Health? What are the projected growth rates for this market segment over the next 5–10 years?
```

**ChatGPT 联网搜到的数据（原书引用）**：

| 指标 | 数据 |
|---|---|
| **2022 年美国远程医疗市场规模** | 一个来源：**超过 350 亿美元**；另一个来源：**912 亿美元** |
| **预计增长率** | 一个估计：**2023–2032 年 CAGR 12.5%**；另一个来源：**2023–2030 年 CAGR 22.9%** |

> [!warning] 这里藏着一个必须注意的陷阱
> **两个来源的市场规模差了 2.6 倍（350 亿 vs 912 亿），CAGR 也差近一倍（12.5% vs 22.9%）。**
> **作者没有替它调和——这就是"AI 做市场调研"的真实状态：AI 能快速汇总数据，但"口径不一致"的多个来源会被并列呈现。做商业决策时必须自己核对口径（是否包含设备、是否包含远程问诊平台等）。**

#### 7.3 Competition（p157）

**竞争分析的三大收益**：

| 收益 | 说明 |
|---|---|
| **窥视市场** | 看到**已经有什么、什么在起作用、什么没起作用** → **发现你的软件能填的空白（gaps）**，确保你带来**新鲜的东西** |
| **向竞争者学习** | 从他们的**成功与翻车时刻**学习——能**真正提升你的水平** |
| **精准营销** | 当你知道**自己的软件有何不同**，就能**把营销做得更具体，更有效地命中对的人** |

**六条竞争分析提示词模板（原样保留，槽位用 `<>` 标注）**：

```text
Prompt: List the main competitors for <your software type> in the <specific industry or market>.
Prompt: Compare the features of <your software> with its top three competitors.
Prompt: What are the pricing models used by competitors of <your software> in the market?
Prompt: How do the leading competitors position themselves in the market for <type of software>?
Prompt: Identify the strengths and weaknesses of <competitor's name> software.
Prompt: Summarize the customer reviews for <competitor's software name> focusing on user satisfaction and pain points.
```

**表格化要求（让分析更清晰）**：

```text
Prompt: Can you provide a summary in bullet points of the key players in the customer relationship management (CRM) software market as of 2023? Put the results in a table.
```

> [!info] 建议复习原书图表：图 7-2（p158）
> ChatGPT 对 **CRM 市场**的竞争分析，并以**表格**呈现；
> **核心结论：`"Put the results in a table."` 与第 6 章的 `"Turn this into a table."` 是同一招——在竞争分析里它把"一堆公司名 + 描述"变成可横向对比的矩阵。**

**SWOT 分析**：ChatGPT **甚至能做 SWOT（strengths / weaknesses / opportunities / threats）分析**。

**SWOT 的作用**：帮你**放大强项、修补或绕过弱点、抓住出现的机会、躲开曲线球（curveballs）**。**各类企业都在用，甚至对个人职业选择也有用**。

#### 7.4 Requirements（p159）

**需求文档的五项收益（原书完整列出）**：

| 收益 | 说明 |
|---|---|
| **给出方向** | 文档**明确软件该做什么**；从开发者到客户，**所有人都明白计划是什么**，从而**让事情保持在轨道上** |
| **让所有人同步** | 确保**团队与客户等所有相关方都理解预期** → **减少混乱或走错路的概率** |
| **帮助规划** | 需要估算**工期与成本**时，这类文档是**规划工作、时间与资金**的首选依据 |
| **改善沟通** | 尤其**在大团队、或人员地理分散**时，是清晰沟通的利器 |
| **降低风险** | **提前发现潜在问题**，从而**避开延误、控制成本** |

**为什么需求难做（原书列的四个原因）**：

1. **软件开发本身复杂**；
2. **协调工作与整合众多团队成员的想法**很难——他们**可能在其他国家与时区**；**每个群体有自己的想法与需求，有时并不吻合、也不清晰**；
3. **人们对软件的期望会持续变化**——**在快节奏行业尤其如此**，所以你常常是在**对着移动靶（moving target）提需求**，很难定下稳固的东西；
4. 同时还要确保需求**可做（doable）**且**可验证（verify that they're being met）**。

**三个需求失误的灾难案例（原书列出，数据全保留）**：

| 案例 | 时间 | 出了什么问题 | 代价 |
|---|---|---|---|
| **丹佛国际机场自动行李系统** | **1995** | **需求复杂到令人发懵，目标过于雄心勃勃** | **延误 16 个月**、成本飞涨；最终**机场决定整个弃用该系统** |
| **FBI 虚拟案件档案系统（VCF）** | **2000–2005** | **FBI 对自己想要什么只有一个模糊的想法** | 系统**最后没什么用**；投入**超过 1.7 亿美元**后**只得放弃**。后续项目 **Sentinel** 的需求**具体得多**，因此**更成功** |
| **HealthCare.gov 上线** | **2013** | **联邦政府没有把需求确定下来，测试也不够** | 上线时**扛不住流量、运行不正常**；上线是**一次失败**，**很多人不得不投入更多工作与资金**去修复、让它平稳运行 |

**需求的两大类型（必须分清）**：

| 类型 | 关注 | 例子 |
|---|---|---|
| **功能性需求（functional requirements）** | 软件**应该做什么** | 它该执行的任务、需要的功能 |
| **非功能性需求（non-functional requirements）** | 软件**应该如何运作** | **性能速度、安全性、可用性** |

**本节聚焦的两类文档**：**PRD（product requirements document）** 与 **SRS（software requirements specification）**。

##### 7.4.1 Product Requirements Document（p160）

**定义**：PRD **规定你的软件将是什么、要做什么**。**把它当成一个故事**——勾勒出应用**该长什么样、该如何表现、谁会用它、它会解决什么问题**。它往往**很详细**，覆盖从**必备功能**到**用户体验**。

**PRD 的受众非常多样**：

| 受众 | 为什么需要 PRD |
|---|---|
| 开发者、设计师、项目经理、QA 团队 | 日常依据 |
| **高管与其他利益相关方** | 需要理解**产品愿景与目标** |
| **市场团队** | 用于理解**如何定位产品** |
| 总体 | **凡是参与把产品推向市场、并确保它命中目标用户的人** |

**起点提示词**：

```text
Prompt: What are the main parts of a PRD? Create a Word document as a template.
```

> [!info] 建议复习原书图表：图 7-3（p161）
> ChatGPT 产出的 PRD 样例大纲；
> **核心结论：注意提示词里的 `Create a Word document as a template` —— 直接要求生成**可下载的文档产物**，而不只是聊天窗口里的文字。这是"把 LLM 当文档生成器"的标准用法。**

##### 7.4.2 Software Requirements Specification（p161）

**SRS 与 PRD 的核心区别**：

| 维度 | PRD | SRS |
|---|---|---|
| 定位 | "**故事**"、产品愿景 | **软件项目的技术手册**（nitty-gritty technical manual） |
| 视角 | **终端用户 / 客户**的视角 | **技术细节**视角 |
| 关注 | **他们需要什么、为什么需要** | **软件需要做什么、应该如何做**（技术层面） |
| 篇幅 | 视产品而定 | **简单应用可能只有几页**；**企业级软件实施可以轻松达到数百页** |

**三条 SRS 提示词（原样保留）**：

```text
Prompt: What are the essential elements and best practices to consider when drafting an effective SRS?
Prompt: Outline the process for developing an SRS, emphasizing the steps involved in gathering and analyzing requirements, stakeholder collaboration, and documentation methodologies.
Prompt: Create a detailed SRS for a software project, including sections like Project Overview, Stakeholder Analysis, Functional and Non-functional Requirements, Assumptions, and Constraints. <Add the details you want for each.>
```

> [!note] 第三条提示词给了 SRS 的标准章节骨架（可直接复用）
> **Project Overview → Stakeholder Analysis → Functional and Non-functional Requirements → Assumptions → Constraints**
> 注意末尾的 `<Add the details you want for each.>` —— **提示词里留"占位符"让调用者填**，这是把提示词**工程化/模板化**的写法。

##### 7.4.3 Interviews（p162）

**背景：语音识别技术的跃迁**

| 阶段 | 状态 |
|---|---|
| **过去几十年** | 语音识别**更像新奇玩意（novelty）而非实用工具**；**通常无法可靠理解自然的对话式语音**，因此**在日常生活或专业场景都不实用** |
| **最近几年** | **在 AI 进步驱动下实现跃迁**。现代系统由**精密 AI 算法**驱动，**不仅更能理解各种口音与方言，还能把握口语的语境与细微之处**；这些系统**会随时间学习与适应，持续提升准确率** |

**与需求文档的结合点：访谈（interviews）**——你在整理需求文档时经常要做访谈。语音识别软件能改善四件事：

| 改善项 | 说明 |
|---|---|
| **准确性与回放（Accuracy and playback）** | 转录准确率通常不错，但**可用回放来做订正** |
| **说话人识别（Speaker identification）** | 能**区分会议中的不同说话人** → **有助于让需求更清晰** |
| **关键主题识别（Key topics identification）** | 能**高亮转录稿中频繁出现的关键词** → **更容易识别并聚焦主要议题或需求** |
| **要点摘要（Summaries of key points）** | 能**产出要点摘要并建议行动项（action items）** → 帮开发者**锁定关键需求并转化为具体项目任务** |

**原书列出的顶级语音识别系统（5 个）**：

- **Otter AI**
- **Fathom**
- **Rev**
- **Sonix**
- **Notta**

##### 7.4.4 Whiteboarding（p163）

**为什么白板是需求阶段的常规做法**：

- 能**帮助头脑风暴**、让**每个人都参与进来**；
- 能**收集大量不同的想法与视角**——这对**敲定软件该做什么**至关重要；
- 它是**动手的（hands-on）**——**可以在讨论中画出流程图或示意图**，让复杂的东西**更容易被理解**。

**ChatGPT 的接口：它能解读你上传的图像。**

> [!info] 建议复习原书图表：图 7-4（p163）、图 7-5（p164）
> 图 7-4：手绘的登录系统草图（作者注明**字迹很潦草**，还用了缩写如 **`pw` 表示 password**）；
> 图 7-5：ChatGPT 解读该草图后，**转成易读的工作流拆解**。
> **核心结论：多模态输入让"白板照片 → 结构化需求"成为可能；作者的乱字与缩写并没有构成障碍。这对"会议白板拍照后整理成需求"是极其实用的工作流。**

**使用的提示词极简**：

```text
Prompt: Analyze the diagram.
```

ChatGPT 的回答开头：`The diagram you've uploaded appears to be a flowchart related to user account management, specifically for a login process on a website or application.` 随后给出**完整流程**。

##### 7.4.5 Tone（p164）

**核心原则**：写有效的 PRD 与 SRS 是**一门艺术**，**关键在于拿捏正确的语气（tone）**。这些文档应当**清晰（clear）、简洁（concise）、专业（professional）**。

**为什么写作风格重要（四条，原书完整列出）**：

| 原则 | 说明 |
|---|---|
| **让它一清二楚（Making it crystal clear）** | 这些文档是项目的"**圣杯**"。**一切都必须准确**，这样**所有人都明白发生了什么** → **避开恼人的误解与开发失误** |
| **只讲事实（Sticking to the facts）** | PRD 与 SRS **不是**展现个人或风格化文采的地方。**要像新闻记者——只给事实**。**保持直白与中立**，确保你**聚焦在产品真正需要什么** |
| **一致性是关键（Consistency is key）** | **从头到尾保持同样的语气**。**像照食谱做菜——中途开始改配料，你就会搞出一团乱**。一致性让这些**往往厚重的文档更易消化** |
| **聚焦产品（Keeping the focus on the product）** | **记住主角是产品以及它应该做什么**。**保持直接的语气**，确保你**不偏离主线**——也就是**功能与需求** |

**用提示词指定语气**：

```text
Prompt: Please draft a comprehensive list of technical requirements for a mobile banking app, ensuring the writing is clear, well structured, and professional.
```

**可用的 AI 写作工具（原书列出）**：

| 工具 | 擅长 |
|---|---|
| **Jasper、Writer** | **批量产出内容**、**保持品牌语气一致** |
| **Grammarly** | **语法**与**文风润色**的首选 |
| **AI21、Copy.ai** | **让内容创作变得轻松** |

**用户证言：Jigyasa Grover**（机器学习专家，著有 ***Sculpting Data for ML*（2021）**）：

> "Grammarly 是另一个帮我起草**技术设计文档**的工具。我用它做**校对、语法、标点与风格建议**。它**与许多浏览器及文字处理软件无缝集成**。它的语言打磨**清晰简洁**，甚至能**根据文档的目标受众与用途来自定义建议**。"

#### 7.5 Approaches to Project Planning（p165）

**这一步是做什么的**：在需求整理好之后，下一步是**规划你打算如何推进项目**——**为团队如何走完软件创造之旅制定作战计划**。它涉及**设定清晰目标**，并弄清**你需要做什么、谁做什么、什么时候做、怎么做**。

**主要目标**：**让事情顺畅运行、确保每个人都高效、最终交付一个做它该做的事、并让所有人（尤其客户）满意的产品**。

**为什么有多种方法**：软件开发世界**很复杂**，所以团队有**各种不同的规划方式**。它们**各有策略、各有规则与步骤**，帮助人们**处理任务、应对变化、保持质量、向客户交付出色的东西**。所以**无论你的团队需要一切都写明细节，还是偏好"顺其自然、随时可变"的计划，总有一种方法适合你**。

**五种常见方法（原书列举）**：**waterfall（瀑布）、Agile（敏捷）、Scrum、Kanban（看板）、Extreme Programming (XP)**。

**如何选**：**选对很重要，因为它可能成就或毁掉你的项目**。选择取决于多个因素：

| 影响因素 |
|---|
| 项目的**规模与复杂度** |
| **客户的需求** |
| 团队的**协作方式** |
| 项目世界里的**确定性与不确定性程度** |

> 补充：**有些团队固守一种方法，另一些则会混搭（mix and match）以找到最贴合项目的组合。**

**示例：为"待办事项清单（to-do list）"App 选方法**

前提：你已经为它写了一份**一页的需求文档**，然后问：

```text
Prompt: What is the best project planning approach for this app?
```

→ ChatGPT **建议 Agile 是最佳选项并给出理由**。

> [!info] 建议复习原书图表：图 7-6（p167）
> ChatGPT 解释为何 Agile 是某个 App 开发的最佳方法；
> **核心结论：把"需求文档 + 一个问题"交给 LLM，它能给出有理由的方法论推荐——这是"需求 → 计划"衔接点上的标准用法。**

**九条项目计划/方法论提示词（原样保留，构成一套完整的方法论学习清单）**：

```text
Prompt: How can teams effectively select and tailor a project-planning approach to fit their specific software project?
Prompt: Discuss the importance of aligning a project-planning approach with the goals and complexity of a software project.
Prompt: Explain the sequential phases of the waterfall model in software project management.
Prompt: Describe the core principles of Agile methodology in software development.
Prompt: How does Agile methodology facilitate flexibility and customer involvement in a project?
Prompt: Outline the roles and ceremonies involved in the Scrum framework.
Prompt: Compare and contrast Scrum and traditional project management approaches.
Prompt: List the key practices of Extreme Programming and how they contribute to customer satisfaction.
Prompt: Discuss the benefits and challenges of implementing test-driven development as part of XP.
```

##### 7.5.1 Test-Driven Development (TDD)（p167）

**核心动机**：**开始写代码之前最聪明的做法之一，是把测试用例先规划出来**。作者引用老话：**"Measure twice, cut once"（量两次，裁一次）**——**下水前先做好准备**。

**TDD 的三个收益（原书完整列出）**：

| 收益 | 说明 |
|---|---|
| **更好地理解要建什么** | 当你坐下来想清楚**代码需要通过的全部测试**时，你会**对需要构建的东西有清晰得多的理解**——**在动工前认真审阅蓝图**，从而**明确代码该做什么，省下后面的大量抓头发** |
| **从用户出发** | **先规划测试意味着你从一开始就在考虑软件的使用者**，**不会迷失在代码里**，而是**专注于做出对用户有用的东西** |
| **早发现"头痛"** | **与其后来抓狂修 bug，不如早点发现问题** |

**TDD 的本质**：这是**整套方法的心脏与灵魂**——**先写测试再写代码**，意味着你**始终聚焦于代码需要达成什么**；这种做法带来**更干净、更直白的代码**，因为你**始终带着目的在写代码**。

**三种测试编写框架（toolkit）**：

| 框架 | 三阶段 | 特点与适用 |
|---|---|---|
| **Given-When-Then（GWT）** | **Given** = 搭台，即**动作开始前一切处于什么状态**；**When** = 主事件，**让事情滚动起来**；**Then** = 收尾，**写明尘埃落定后你期望发生什么** | "**像讲一个故事，讲述你的代码将执行什么**" |
| **Arrange-Act-Assert（AAA）** | 与 GWT 类似 | **GWT 更叙事化、更以用户为中心，适合开发者、测试人员与非技术利益相关方之间的协作**；**AAA 更关注测试本身的技术执行** |
| **Setup-Exercise-Verify-Teardown（SEVT）** | **Setup** = 准备测试场地；**Exercise** = 让系统跑一遍接受检验；**Verify** = **当侦探确认一切正常**；**Teardown** = **清理步骤，为下一轮保持整洁** | **在做集成测试与系统测试（integration and systems testing）时的首选** |

> [!note] 三者怎么选（一句话记忆）
> - **GWT** = 给**人**看的（跨职能协作）；
> - **AAA** = 给**代码**看的（测试技术执行）；
> - **SEVT** = 给**系统**看的（集成/系统测试，且**多一个 Teardown 清理步骤**）。

**GWT 完整提示词示例（原样保留，含 5 条需求）**：

```text
Prompt: Formulate a testing approach for critical features using the Given-When-Then
methodology. The specific requirements include:
• Develop an online booking system for a chain of boutique hotels.
• The system must pull room availability data from each hotel's internal management software.
• It should allow users to filter rooms by date, price, and amenities.
• The interface needs to be intuitive and compatible with both desktop and mobile browsers.
• The system should be built using cloud-based solutions to ensure reliability and scalability.
```

**面向具体场景/用例的 TDD 提示词（五条，原样保留）**：

```text
Prompt: Write tests for a feature that allows users to reset their password via email verification.
Prompt: Create tests to verify the system's response when the database connection fails.
Prompt: Develop tests to ensure that the search functionality returns results within 2 seconds under normal load conditions.
Prompt: Write tests to check that all user data is encrypted when stored.
Prompt: Design tests to verify the integration between the payment gateway and the order-processing system.
```

> [!note] 这五条覆盖了测试的五个维度（可直接当清单）
> **① 正常业务流程**（密码重置）；**② 故障路径**（数据库连接失败）；**③ 性能指标**（2 秒内返回）；**④ 安全属性**（数据落盘加密）；**⑤ 系统集成**（支付网关 ↔ 订单系统）。
> **这五个维度就是"测试覆盖度"的最小完整集合**——写测试计划时逐条对照即可。

##### 7.5.2 Planning Web Design（p169）

**网站/Web App 规划的完整步骤（原书顺序）**：

| # | 步骤 | 内容 |
|---|---|---|
| 1 | **理解目标与用户** | 首先需要**理解站点的目标（goals）与目标用户（target users）** |
| 2 | **勾画蓝图与动线** | **勾勒网站的蓝图、规划用户将如何移动**——这通常被称为 **prototype 或 wireframe（原型/线框图）** |
| 3 | **视觉呈现** | 通过挑选**配色、字体、以及能展现品牌内涵的漂亮图形**让它好看 |
| 4 | **内容叙事** | 需要**朗朗上口的文案与酷炫的图片或视频**来讲述你的故事 |
| 5 | **技术实现** | "极客部分"——用 **HTML、CSS、JavaScript** 等语言把想法变成**真实可运行的网站** |

**九条 Web 设计规划提示词（原样保留，槽位已标注）**：

```text
Prompt: I'm developing a website for <a certain category>. Suggest some objectives or goals. Who would be the target audience?
Prompt: What are the pages I need for the basic layout of an online store?
Prompt: I'm working on a wireframe for a blog's main page. Could you suggest some important elements to include?
Prompt: I'm drafting a wireframe for a landing page of a mobile app. What essential sections should I make sure to incorporate?
Prompt: For a website about <a certain category>, what would be good ideas for content, say blog posts, videos, and infographics?
Prompt: How will you structure the navigation of your site to make it intuitive and user-friendly for your audience?
Prompt: List the key SEO strategies you will implement to improve your website's visibility in search engines.
Prompt: What color palette do you envision for my website about <a particular category>?
Prompt: Select font styles for your website about <a particular category>. Consider readability and brand alignment and how the fonts contribute to the overall aesthetic of the site.
```

**AI 线框图工具：Uizard**

**定位**：与 **Figma** 之类的系统相似，具备设计功能，例如**拖拽按钮与表单等元素的能力**；也**可供团队协作**。

**AI 功能位置**：在**仪表盘左侧工具栏**上，按钮叫 **Magic**；点击后会看到 **AI 功能列表**。

**创建线框图流程**：

| 步骤 | 操作 |
|---|---|
| 1 | 选 **Autodesigner** → 出现**向导（wizard）** |
| 2 | **先选要设计的设备**：**mobile / tablet / web** |
| 3 | **描述项目**（一两句话即可），示例：`Prompt: A website that connects freelance chefs with people hosting dinner parties or special events.` |
| 4 | **给出设计风格**，示例：`Prompt: A chic, modern design with vibrant visuals and an intuitive layout, highlighting mouth-watering food photography and user-friendly booking features.` |
| 5 | Uizard **生成线框图** |

> [!info] 建议复习原书图表：图 7-7（p171）、图 7-8（p172）
> 图 7-7：Uizard 的 AI 向导界面（帮助创建移动 App 或网站的线框图）；
> 图 7-8：基于上述两条提示词生成的网站线框图。
> **核心结论：把"设备类型 + 一两句话的项目描述 + 一句风格描述"交给工具，就能拿到可编辑的线框稿——这是"需求 → 可讨论视觉产物"的最短路径。**

#### 7.6 Conclusion（p172）

本章回顾（原文自述）：

- **起点是头脑风暴**，接着是**深入市场调研**；
- 然后进入**起草需求的细节**，重点讲了 **PRD 与 SRS 如何帮你把项目目标与技术细节对准**；
- 检视了**不同规划风格**——从"顺其自然"的 **Agile** 到**结构化的 waterfall**；
- 还看了**白板（whiteboarding）与 TDD 技术**；
- **收尾结论：把一个像 ChatGPT 这样的强大工具与经受过考验的方法论结合起来，你就能为项目打下坚实的地基。**

> [!question] 第 7 章自测
> 1. starbursting 的六个维度分别问什么？5 Whys 与 Bad Idea 各是什么思路？
> 2. Wharton 实验：学生与 GPT-4 的"靠谱点子占比"各是多少？**前 10% 的 40 个点子里学生占几个**？
> 3. Christensen 关于新产品失败率的数据？表 7-1 中 8 个失败产品的年份与原因各是什么？
> 4. Atari《E.T.》游戏的版权费、宣传费、销量、剩余数量各是多少，剩下那批去哪了？
> 5. 问卷提示词里的"四类问题 + 四个评价因素"分别是什么？
> 6. TAM 的两类估算方法？VC 通常寻找多大的 TAM 门槛？
> 7. 远程医疗市场数据出现的不一致（2022 年规模两个口径、CAGR 两个口径）分别是什么？
> 8. 需求文档的五项收益？三个需求失误灾难案例（丹佛机场 / FBI VCF / HealthCare.gov）各损失了什么？
> 9. 功能性需求 vs 非功能性需求的区别？PRD vs SRS 的区别（视角 / 关注 / 篇幅）？
> 10. 三种测试框架（GWT / AAA / SEVT）各是什么？如何选？
> 11. 语音识别在需求访谈中的四项改善？五个工具名？
> 12. Uizard 的 AI 按钮叫什么？创建线框图的 3 个输入步骤是什么？

---

### 第 8 章 Coding（p173）

> [!abstract] 本章主线
> 落到**日常编码动作**上。作者的顺序体现了一种"**由态度到技术**"的安排：
> **先泼冷水（Reality Check）→ 什么时候别用 AI（Judgment Calls）→ 用 AI 学习（Learning）→ 注释 → 模块化 → 起步脚手架 → 自动补全 → 重构（5 类手法）→ 函数 → OOP → 框架与库 → 数据 → 前端 → API**。
>
> 全章最该记住的一句：**"AI 是 collaboration，不是 handover（交接）"——它们是帮手（helpers），不是英雄（heroes）。**

> [!tip] 本章定位
> 复习重点：**重构的 5 类手法 + 每类对应的提示词**（这是最容易在实际工作中立刻用上的部分），以及 **Functions 的五条准则**（可当代码评审清单）。

#### 8.1 Reality Check（p173）

**核心态度**：AI 辅助编程工具很酷，但**别自欺欺人**——**它们不是能解决所有编码问题的魔法棒**。

**为什么（一个生动的比喻）**：这些工具就像**课堂上只从公开笔记里学习的学生**——**它们是在互联网上各处代码的大杂烩上训练的**，而**说实话，并非所有代码都是顶尖水平**。

**四个后果（原书完整列出）**：

1. 拿到的代码**可能比感恩节火鸡还臃肿（more bloated than a Thanksgiving turkey）**；
2. 或者**可维护性像纸牌屋（maintainable as a house of cards）**；
3. 有时代码**干脆就是错的**、**不做你需要的事**；
4. **更糟的是**：**给黑客敞开了前门**，或**让网络资源被大量占用**。

> [!info] 建议复习原书图表：图 8-1（p174）、图 8-2（p175）
> 图 8-1：要求"合并两个有序列表为一个有序列表"时 ChatGPT 产出的**臃肿代码**；
> 图 8-2：**经人类介入后**得到的更好实现。
> **核心结论：AI 版本虽然能正确合并两个列表，但**太冗长**——它**分别处理了空列表的情况**，并且**用了两个额外的 while 循环**分别追加两个列表剩余的元素**。
> **这正是"能跑 ≠ 好"的典型：功能正确，但复杂度与可读性都不合格。**

**这就是为什么开发者自身的功力仍然关键**：

- **必须懂基本功**；
- **必须知道该问什么问题**；
- **必须知道当某些东西不太对时该去哪里排查**。

**作者的结论（对抗"AI 取代论"）**：

| 观点 | 原文表述 |
|---|---|
| AI 确实在变强 | 它们在**学习与成长** |
| 但远未到终点 | **仍远不是编程的全部（far from being the be-all and end-all of programming）** |
| 程序员仍在场 | **程序员仍然非常有戏（still very much in the game）** |
| 工具定位 | **极其有用，但不会取代真实工程师的聪慧与 know-how** |
| **最重要的一句** | **"当你和这些系统一起工作时，记住：这是协作，不是交接。保持敏锐、保持好奇，别忘了对这些 AI 工具端上来的一切**再核对一遍**。它们**是帮手，不是英雄**。"** |

#### 8.2 Judgment Calls（p175）

**核心判断**：**有时自己写代码更简单**——因为**要让 AI 明白你要什么，可能要试很多次**。但**随着你持续使用这些 AI 工具，你会逐渐摸出什么时候它们有用、什么时候单干更好**。

**案例：Dmitrii Ivashchenko**（**MY.GAMES** 首席软件工程师；该公司位于阿姆斯特丹，**全球注册用户超过 10 亿**）的原话：

> "举个例子，提示词是 **`Write a method in Python to add a default timezone to the datetime object`**。但你要有心理准备：**许多方面会被省略**，你要么**自己补完角落情况（corner cases）的处理**，要么**和 ChatGPT 长时间来回通信、一一指出它的错误**。
> **关键是要在最初就估量清楚：解释一个任务所花的时间 vs 你自己实现它所花的时间。**"

> [!note] 这是全书最有价值的一条"元规则"
> **判断标准不是"AI 能不能做"，而是"解释成本 vs 自己实现成本"的比较。**
> 这也是第 1 章 McKinsey 结论（复杂任务收益 < 10%）在个人层面的操作化。

#### 8.3 Learning（p176）

**为什么用 AI 学新东西**：用 ChatGPT 学一门新语言、框架或库，**可能比老办法更快**——**上课、无止境地 Google、看一堆 YouTube 视频**。

**四种学习用法（原书列出）**：

| 用法 | 说明 |
|---|---|
| **拿基础与语法** | 用 ChatGPT **了解一门代码的全部基础与语法** |
| **要代码示例** | 如果你是"**边做边学**"型，可以**索取代码示例**，看各个部分怎么咬合起来 |
| **跨语言对照** | 如果你已经会一门语言，**ChatGPT 能通过对比两门语言让学新语言更容易**。假设你 Python 很熟、刚开始学 JavaScript，**它能用 Python 的术语解释主要差异** |
| **找学习资源** | 如果需要更多资源，**它可以上网搜索并推荐靠谱的学习材料** |

**六条学习类提示词（原样保留）**：

```text
Prompt: For someone who does not know Python, what should I learn first?
Prompt: What are some beginner-friendly projects I can try to improve my skills in React?
Prompt: Can you suggest resources for learning advanced SQL queries?
Prompt: How would you implement a basic "to-do list" app in both Python and JavaScript to highlight their differences?
Prompt: I know how to use loops in C++. Can you show me how loops work in Python for comparison?
Prompt: Find 5 useful YouTube videos that show how to learn Rust.
```

**Ivashchenko 的"以项目驱动学习"方法（本节最实用的部分，原书完整引用）**：

> "如果你想**快速掌握一门新语言或框架**，你可以**立刻用那项技术做一个新项目**。假设你想学 **Django**。我们选一个项目来用这项技术实现——就选**在线商店**。
>
> **先问 ChatGPT 如何开始开发一个 Django 新项目。** 它会告诉你**需要安装哪些依赖、如何做项目的初始配置、以及你会需要打交道的相关技术**。
>
> 然后我们转向更具体的请求，比如 **`How is a model organized in Django?`**、**`How to add a new section in the admin panel?`**、**`How to migrate the database?`**
>
> **通过逐步获得新知识、问越来越细的问题，你几乎可以在任何此前不熟悉的技术上实现任何项目。我就是这样在一个周末的充实工作里掌握了 Django。**"

**生成学习指南 + 学习计划**：

```text
Prompt: Create a study guide for JavaScript. Focus on a beginner level.
```

```text
Prompt: Please create a study schedule for me. What topics should I study? What about practice exercises or quizzes? Coding problems? Links to resources?
```

**记忆辅助：助记符（mnemonic device）**

- 例如要记住 **DevOps 的关键要素**：**continuous integration、continuous delivery、microservices、infrastructure as code**；
- ChatGPT 的建议：

```text
ChatGPT: CI-CD-MI (pronounced "Ci-Ci-D-Mi")
```

**面试准备：LeetCode**

**LeetCode 考的是什么**：不只是编码——面试官在**评估你思考有多快、你解释思路有多好、以及你的问题求解风格**。

**价格**：**$35/月**。

**示例提示词**：

```text
Prompt: Suggest 3 common LeetCode interview questions.
```

→ ChatGPT 给出的题目：**two sum**、**longest substring without repeating characters**、**valid parentheses**。可以继续深入，例如**索取更长的解释或示例**。

#### 8.4 Comments（p177）

**现实中会发生什么**：**赶 deadline 时，很容易省掉代码注释、甚至完全不要**。但 AI 辅助工具能兜住这件事——**你常常会发现代码建议里已经带上了注释**。

**一个反直觉的观察（原书明确）**：**因为 AI 技术，写注释反而显得有点"复古（retro）"**——如果代码让你抓头，**你直接让工具给你拆解不就行了？**"这当然是真的。"

**更重要的一点：提示词正在成为新的注释方式。**

> "**写提示词正在成为新的注释方式（writing prompts is becoming the new way to comment）**。毕竟，**大多数工具会把提示词包含在注释行里**。"

**加注释的提示词**：

```text
Prompt: Add comments that are clear and according to best coding practices.
```

> 作者的收尾态度：**要不要注释由你决定，没有一刀切的规则**——一切取决于**什么对你的团队有效**。但有一点确定：**有了 AI 工具，往代码上加注释是小菜一碟**。

#### 8.5 Modular Programming（p178）

**为什么模块化是基石**：

| 收益 | 说明 |
|---|---|
| 组织性 | 编码**更有条理、更易理解、更易维护** |
| 协作 | **与其他编码者合作轻松得多**——因为**大家不会互相踩脚** |
| **可复用** | **模块可复用；复用能大幅省时、保持一致性、并降低你搞砸的概率** |

**模块化与 AI 工具的耦合关系（本节的核心论点）**：

> **AI 工具不会用一个简单的提示词就变出一个高级应用。它们不是巫师。但如果你把任务拆成清晰、具体的碎片，这些工具就会大放异彩。否则，你可能得到一个严重跑偏的代码大杂烩。**

**用户证言：Titus Capilnean**（**Private Market Labs 联合创始人兼首席产品官**）——这段话是本书"AI 辅助编程方法论"的最完整表述：

> "开始用 AI 工具之后，我**能专注于问题和我求解的思路，而不必纠结于我需要写的那段代码的细枝末节**。当我遇到一个技术问题时，**我先把它拆成更小的碎片，让输入与输出都清晰**。
>
> **这样做的原因是：我使用的 AI 工具的上下文窗口可能不足以一次性给出一个好解法。** 我发现，**如果我要求模型交付的代码使用简单输入、只做一件单一的事、并提供一个我可以验证的输出，那么调试和构建都会更容易**。
>
> 如果我对**中间输出**不满意，我就**把问题向 ChatGPT 描述清楚，并尝试运行它给出的更新代码**。**一旦我对解法满意，我就可以加上额外的处理步骤**——要么放在现有函数内部，要么**接收上一步的输出并进一步精炼，更接近我想要的结果**。
>
> AI 工具还**通过让我在把代码片段送给编译器、或部署云函数并因错误而消耗资源之前，就能检查我写的一小段代码是否真的正确**，从而提升了我的生产力。我**把代码的一部分粘贴到 ChatGPT 窗口，问它是否正确**——前提是我**为这个片段提供了正确的上下文**（例如 **imports、变量、常量、被调用的自定义函数**等）。**这让我能产出运行良好且更快的解决方案。**"

> [!note] 提炼成可复用方法论（Capilnean 四步循环）
> **① 拆解**：把问题切成**输入输出清晰**的小块（理由：上下文窗口有限）；
> **② 单职责**：每块代码**用简单输入、只做一件事、输出可验证**；
> **③ 迭代**：不满意 → 用自然语言描述问题 → 跑更新后的代码；
> **④ 递进**：满意后再"包一层"——接上一步输出，逐步逼近目标。
> **外加一条前置检查**：**上编译器/上云之前，先让 AI 做静态正确性检查（并给出 import/变量/常量等上下文）**——这是最省钱的用法。

#### 8.6 Starting a Project（p179）

**问题："冷启动问题 / 空白页问题（cold start / blank page problem）"**

场景描述：**你盯着空屏幕，没有代码、没有数据、甚至没有清晰的前进路径**。两点最难：

| 难点 | 内容 |
|---|---|
| **技术决策** | **选项目架构、设计模式、用什么技术**。这些决定**重大**——**因为你要长期与它们共处**，所以**希望一开始就尽可能定对** |
| **人的因素** | **让团队步调一致、弄清如何有效沟通、从零搭建工作流**——**这些可能与技术一样难** |

**本质**：**这不是"敲下前几行代码"的事，而是为接下来的一切铺设坚实基础**。处理这一阶段需要**聪明规划 + 技术 know-how + 扎实的团队协作**。

**AI 工具怎么帮**：**搭建应用的基础脚手架（scaffolding）**——**得到一个与你愿景对齐的定制化起点**；**把你从初始设置的琐碎中解放出来，直接跳到项目里更有意思的部分**。

**做法**：**提出一个具体任务，然后让 LLM 生成 boilerplate 或 starter code**。

**示例提示词（原样保留）**：

```text
Prompt: Generate starter code for a web app that aggregates a user's social media feeds from multiple platforms into a single dashboard interface. What do you suggest I use for the language and frameworks? What about the general file structure?
```

**ChatGPT 的完整技术栈建议（原书逐项列出）**：

| 层面 | 建议 | 理由 |
|---|---|---|
| 前端 | **React** | 创建**流畅的单页应用（SPA）** |
| 状态管理 | **Redux** | **维护强类型（strongly styled）且可复用的组件** |
| 运行时 | **Node.js** | 运行应用 |
| API | **Express.js** | 提供 API 端点 |
| 认证 | **Passport.js** | 处理登录 |
| 数据库 | **MongoDB + Mongoose** | 数据库与模型构建 |

> [!info] 建议复习原书图表：图 8-3（p180）
> ChatGPT 为新 Web 应用建议的**文件结构**；
> **核心结论：一句提示词不仅给出文件中转结构，还给出了整套技术栈（React + Redux + Node + Express + Passport + MongoDB/Mongoose）——这是"脚手架生成"最省时的用法。**

#### 8.7 Autofill（p180）

**场景**：**当你深度沉浸在编码状态、为时间单位设置常量时，一行接一行地重复** —— 这正是 **GitHub Copilot** 介入的地方。

**示例：响应式断点常量**

先手写第一行（**CSS-in-JS 的 styled-components 库**）：

```javascript
breakpoints = {
    'xs': '320px',  # Extra small devices
```

然后在 **inline chat** 中使用提示词：

```text
Prompt: Create constants for other screen sizes.
```

> [!info] 建议复习原书图表：图 8-4（p181）
> Copilot 为不同屏幕尺寸建议的常量；
> **核心结论：AI 会**沿用你已有条目的风格**（命名 + 单位 + 注释格式）批量补齐剩余枚举值——这是"给一个样本、让 AI 补全列表"的典型模式**。

**进阶：Copilot 通过查看项目里打开的文件来做 autofill**

**Capilnean 的经验（原话）**：

> "我发现，**当代码在数据结构上彼此相似时，Copilot 特别有用**。**如果你在仓库的另一个文件里已经定义过一个对象，那么当你尝试定义一个类似对象时，它就能在你打字时可靠地为你预填代码。** 例如，**一个用于常见 API 调用（如 Sendgrid 邮件）的对象，在这里效果很好**。"

> [!warning] 但 autocomplete 会幻觉（原书明确警告）
> "**不过，如果你不小心，这个自动补全会产生幻觉。** 例如在 **imports** 上，**它并不总能把目录结构弄对**——**尤其当你的代码形状是你自己设计的，或者你用的框架比较新、文档还不完善时**。
> **这种情况下，我必须亲自去检查组件到底来自哪里，以及 Copilot 建议的目录是否正确。**"

#### 8.8 Refactoring（p182）

**定义与边界（非常重要）**：重构**像给代码做春季大扫除**——**整理、重组，有时也做点修饰**。它**不是加新功能，也不是修 bug**。

**收益**：

| 收益 | 说明 |
|---|---|
| 代码库更健康 | **不那么杂乱、更直观** |
| 降低理解成本 | 当你或别人之后回来时，**更容易理解发生了什么** → **减少头痛、减少"对着屏幕骂脏话"** |
| 质量与效率 | **更干净的代码通常更高效、bug 更少** ——"对所有人都是双赢" |

**为什么 AI 在重构上特别强**：**"用一两个提示词，你就可以切开代码的复杂度、减掉脂肪（trim the fat）、把代码重组成不只可用而且优雅的东西。有 AI 撑腰，重构不再是杂务，而更像是一件让你保持领先的秘密武器。"**

##### 8.8.1 Ninja Code（p182）

**什么是 ninja code**：像**过火的动作片特技**——**炫目、复杂，让你惊叹"哇，他们怎么做到的？"** 但**关键在于：惊叹褪去后，它是个难解的野兽**。

**具体危害**：**代码可能如此隐蔽缠绕，以至于写出它的人在自己的"忍者阶段"过去后也分不清头尾**；**当下做出那个忍者动作感觉很史诗，但当你要（或别人要）回来做修改时，就不那么"hi-ya!"，而更像"uh-oh"**。

**结论**：**ninja code 也许能展示一些严肃的编程功力，但它常常违背良好编码实践的主旨**——**后者讲的是保持干净、简单、可理解**。

**但它很常见**，**用 AI 工具来重构能理清它**。

**示例（原样保留的 JS 忍者代码）**：

```javascript
console.log((function(n, a = 0, b = 1) { while (--n) [a, b] = [b, a + b]; 
return a; })(10));
```

**作者点评**：**你看得懂吗？** 你大概**得花相当长时间才能搞明白**。不如让 ChatGPT 来做：

```text
Prompt: Can you explain this code in a step-by-step process? Also, can you write this in a simpler way that is more maintainable?
```

**ChatGPT 的处理**：先判定这是**计算第 n 个斐波那契数的函数**，**分六步描述它**，然后给出简化版本。

> [!info] 建议复习原书图表：图 8-5（p183）
> ChatGPT 给出的简化版 ninja code；
> **核心结论：ChatGPT 的说明是——"在这个版本里，`calculateFibonacci` 函数**清楚地展示了遍历斐波那契序列的过程**。它**更啰嗦（more verbose），但容易理解与维护得多**，尤其对其他将来可能读这段代码的开发者而言。"**
> **注意这个价值观：可维护性优先于简洁性。**

##### 8.8.2 Extract Method（p183）

**适用场景**：**当你有一个很长的方法或函数**。你要**挑出聚焦于某一特定任务的一块代码**——比如**数据检查**或**某个特定计算**——并**把它变成一个新方法**。

**为什么实用（三条）**：

| 收益 | 说明 |
|---|---|
| 可读性 | **让代码易于阅读与理解** |
| **复用** | **当你需要再做同样的任务时，可以直接调用这个新方法，不必重写代码** |
| 调试 | **如果出了故障，当代码被切分成这些聚焦的小块时更容易排查** |

**三条 extract method 提示词（原样保留）**：

```text
Prompt: Are there any common pitfalls to avoid when extracting methods in functional programming languages?
Prompt: I've attached a piece of my C# code. Could you suggest which sections would be good candidates for extract method refactoring?
Prompt: Can you compare my original function and the refactored version with extracted methods? Which is more efficient?
```

> [!tip] 第三条提示词特别值得学
> `Can you compare my original function and the refactored version with extracted methods? Which is more efficient?`
> **它要求 AI 做**对比评估**而不是单方面改代码**——这避免了"AI 改了但没说清代价"的情况。**重构类任务应当总是附带这类"对比验证"要求**。

##### 8.8.3 Decomposing Conditionals（p184）

**适用场景**：**把又大又难缠的 if-then-else 语句拆成更容易消化的东西**——就是那种**冗长、缠绕的条件**，让你**眯着眼盯屏幕也搞不清在发生什么**。

**手法 1：把复杂条件提取成方法**

- 假设你有一个 `if` 语句，其**复杂条件检查多个变量，还可能调用其他函数**；
- **与其每次都去破译它，不如把这个条件提取成一个名字清楚描述它在检查什么的方法**；
- 原书示例：

```
if (user.isActive() && user.hasSubscription() && !user.isBlocked())
```

→ **重构成名为 `canUserAccessContent()` 的方法**。

**收益**：**不仅让主方法更干净，还立刻让代码具备自解释性（self-explanatory）**。

**手法 2：把 then / else 块内的代码也提取成独立方法**

**收益**：**让程序主流程可读性大幅提升**——**读者不必跋涉在详细逻辑里，而能在高层理解流程：如果这个条件为真，做这个；否则做那个**。**每部分逻辑都住在自己命名良好的方法里，便于隔离测试与修改。**

**两条提示词（原样保留）**：

```text
Prompt: Can you explain how to decompose conditionals in Java code for better readability?
Prompt: How can I break down complex if-then-else statements using the decomposing conditional technique?
```

##### 8.8.4 Renaming（p184）

**为什么重命名值得做**：**重命名函数、变量、类看起来是小改动，但对代码的可读性与可维护性有显著影响**。

**特别有用的场景**：**代码随时间演进、原来的名字已不再准确描述代码在做什么**。

**示例**：一个最初叫 `processData` 的方法**后来变得更专门化** → 重命名为 **`filterInvalidEntries`**，**立刻澄清了它的功能**。

**三条提示词（重命名类的提示词写起来相当简单，原样保留）**：

```text
Prompt: What would be a good name for a variable that holds the total number of users in a database in my SQL script?
Prompt: Here's a snippet of my JavaScript code. Can you review the variable and method names and suggest improvements?
Prompt: I'm not sure if the names in my Java class are clear enough. Can you propose better names for clarity?
```

> [!warning] 重命名的风险（原书明确）
> **使用 Copilot 这类工具时要谨慎：如果你改了名字，可能会破坏代码中仍在用旧名字的部分。**

##### 8.8.5 Dead Code（p185）

**定义**：**正如名字所示，dead code 是不被任何东西使用的代码**——**是被砍掉的功能、或让某些部分变多余的更新所留下的被遗忘的代码行**。

**收益**：**清除死代码让项目更整洁、更易管理**；也**让新人更少困惑**——**他们不必为一个看似什么都没做的存在而抓头**。

**三条提示词（原样保留）**：

```text
Prompt: Can you help me identify potential dead code in this JavaScript snippet?
Prompt: Here's a piece of my Python project. Could you point out any code that seems unused or redundant?
Prompt: Could you take a look at these SQL procedures and confirm if any of them are safe to delete?
```

> [!warning] 但作者对"用 LLM 找死代码"给了**最强烈的反对**（本节最重要）
> **三个理由，逐条来自原文**：
> 1. **有时看起来像"老旧的落灰角落"的代码，可能实际上对某些罕见的 just-in-case 场景很重要**；
> 2. **会有多米诺效应：删掉一块可能搞坏另一个依赖它的东西**，尤其当它属于**复杂逻辑或初始化设置**时；
> 3. **生成式 AI 可能并不真正理解这些关系**。
>
> **明确结论：在 AI 系统变得更成熟之前，最好避免用它们来根除死代码。**

**作者给出的替代方案：用专门的工具**

| 类别 | 工具 | 特点 |
|---|---|---|
| **Linter（代码整洁队）** | **JavaScript → ESLint**；**Python → Pylint**；**Ruby → RuboCop** | "**是编码界的语法检查器**"，**擅长发现恼人的语法错误、潜在 bug，以及那些偷偷摸摸什么都没做的代码** |
| **静态代码分析工具（重量级检查员）** | **SonarQube、Code Climate、Coverity** | "**像侦探**"——**它们甚至不运行代码就能翻查你的代码，嗅出将来可能惹麻烦的复杂模式，包括死代码** |

#### 8.9 Functions（p186）

**为什么函数是"面包与黄油"**：函数在**任何语言的任何软件程序**里都扮演巨大角色；它们是**让程序整洁易读的代码块**，因为**让你轻松复用代码**——"**对任何开发者都是救命稻草**"；它们还能**把大任务拆成更小、更可管理的部分**，**让应对复杂软件容易得多**，尤其当你**修 bug、做更新、或只是想搞清代码在干什么**时。

**为什么必须一开始就把函数做对**：**让它们能工作是一回事，还要确保它们和代码其余部分和谐相处**。你希望函数**清晰、易于维护、高效**。需要考虑：

| 考量项 |
|---|
| **给每个函数起什么名字才说得通** |
| **你将如何设置它** |
| **它如何处理进出的数据** |
| **它如何处理各种小故障（hiccups）** |

**五条函数准则（原书完整列出）**：

| # | 准则 | 说明 |
|---|---|---|
| 1 | **想想单一职责原则（single responsibility principle）** | **你的函数需要是只擅长一件工作的专家——仅此而已**。这让**搞清它在做什么、检查它是否正常工作、以及出问题后修复它**都简单得多 |
| 2 | **清晰命名（Name it clearly）** | 给函数一个**准确说明它在做什么**的名字。**如果它计算总价，就叫 `calculateTotalPrice`**。这**让代码可读性好得多** |
| 3 | **保持短小精悍（Keep it short and sweet）** | 一个好用的经验法则是：**你应该能一屏看完整函数、不用滚动**。**短函数更易处理、更不容易有 bug** |
| 4 | **参数是关键（Parameters are key）** | **用参数做输入、用返回值做输出**。这**让函数可预测、自包含** |
| 5 | **保持一致（Stay consistent）** | **遵循你所用语言或项目的编码约定与风格指南**。这**帮助代码保持统一、便于他人阅读** |

**四条函数生成提示词（原样保留，每条都把准则写进了提示词）**：

```text
Prompt: Write a Python function named calculate_area that takes two integers as parameters, length and width, and returns the area of a rectangle. Include a docstring explaining the function's purpose and ensure the function handles non-integer inputs by raising a TypeError.
```

```text
Prompt: I need a JavaScript function called filterAndTransform. It should take an array of objects as input. Each object has properties name (string) and age (number). The function should return a new array containing the names of people who are 18 years or older, converted to uppercase. Include comments explaining the logic.
```

```text
Prompt: Create a C++ function named efficientSort that sorts an array of integers in ascending order. The function should be optimized for time complexity. Provide comments within the function explaining the choice of sorting algorithm and its time complexity.
```

```text
Prompt: Can you generate a Java function called safeDivide that takes two double parameters, numerator and denominator, and returns their division? The function should handle division by zero by returning a custom error message. Include Javadoc comments explaining the function and its error handling.
```

> [!note] 这四条提示词共有的"五要素模板"（可直接套用）
> **① 语言 + 函数名**（Python `calculate_area` / JS `filterAndTransform` / C++ `efficientSort` / Java `safeDivide`）
> **② 参数与类型**（two integers `length, width` / array of objects with `name`、`age` / array of integers / two doubles）
> **③ 返回什么**（area / 大写后的名字数组 / 升序数组 / 除法结果）
> **④ 异常/边界处理**（非整数抛 `TypeError` / 忽略 <18 / 优化时间复杂度 / 除零返回自定义错误）
> **⑤ 文档与注释要求**（docstring / comments / 注释说明算法与时间复杂度 / **Javadoc**）
> **注意 ④⑤ 才是关键：它们把"AI 随手写的函数"变成了"符合工程规范的函数"。**

#### 8.10 Object-Oriented Programing（p187）

**定义（用"盒子"比喻）**：OOP 是**一种用"对象"来表示数据与方法的编程方式**。把它想成**创建一堆小的、自包含的盒子，每个盒子有自己的工具与信息**。这些盒子叫 **classes（类）**，**像创建不同对象的蓝图**；**类定义了对象的结构与行为——类似一个模板**。然后**从这个类可以创建单独的对象，每个对象有自己的具体细节但遵循同样的基本结构**。

**学习障碍**：进入 OOP 世界**像是走进 `abstraction、inheritance、encapsulation、polymorphism` 构成的复杂概念迷宫**——它们**感觉像用外星语言写的**。

**ChatGPT 的定位**：**你的翻译器**——**把这些复杂概念拆成一口大小、容易消化的解释**。**为封装到底是什么意思而苦恼？直接问，你会得到一个真能讲通、而且没有技术黑话的答案。**

**七条 OOP 概念类提示词（原样保留）**：

```text
Prompt: Can you create a simple class in <your preferred programming language> that demonstrates encapsulation?
Prompt: What are some real-world examples of encapsulation in programming?
Prompt: Explain abstraction in OOP with an analogy from everyday life.
Prompt: Can you show me an example of inheritance in a programming scenario?
Prompt: How does inheritance promote code reuse in OOP?
Prompt: How does polymorphism enhance flexibility in a program?
Prompt: In what scenarios is polymorphism particularly useful, and can you provide examples?
```

**用 AI 生成类的初始结构（四条提示词，原样保留）**：

```text
Prompt: Design an Employee class with properties like employeeName, employeeID, and department. Implement a method that displays the employee's details. Also, include a constructor to set these properties.
```

```text
Prompt: I need a BankAccount class in Java. It should have private properties like balance and accountNumber. Can you add methods for deposit(), withdraw(), and checkBalance() that modify or access these properties safely?
```

```text
Prompt: Could you show me how to create a Vehicle class in C# and then a Truck class that inherits from it? Make sure to include properties like wheels and fuelType and demonstrate the use of different access modifiers.
```

```text
Prompt: In C++, how would I write a FileHandler class that opens a file in its constructor and closes it in its destructor? Also, include methods for writeToFile() and readFromFile().
```

> [!note] 四条类设计提示词的落点各不相同（很值得对照）
> - **Employee**：属性 + **构造器** + 展示方法（最基础的类结构）；
> - **BankAccount（Java）**：**`private` 属性** + **`deposit()/withdraw()/checkBalance()`** —— 考的是**封装**与"安全地修改/访问"；
> - **Vehicle → Truck（C#）**：**继承** + **不同访问修饰符（access modifiers）**；
> - **FileHandler（C++）**：**构造器开文件、析构器关文件** + 读写方法 —— 考的是 **RAII 生命周期管理**。
> **诀窍：把"你想让它展示哪个 OOP 特性"直接写进提示词。**

#### 8.11 Frameworks and Libraries（p188）

**为什么离不开它们（原书比喻）**：**不借助框架与库做软件开发，就像想做一只精致蛋糕却没有食谱、也没有预先配好的原料**——**不是不可能，但难得多、也费时得多**。框架与库是**让开发者日子好过的"秘方"**：**不必每次需要发 Web 请求或操作 DOM 元素时都重造轮子，直接取用已有的东西**。

**AI 工具的两个作用**：

1. 学**基本特性与工作流**；
2. **告诉你什么时候最适合用某个框架或库**。

**但必须打折扣看它的帮助 —— Capilnean 的两段原话（本节最有信息量的部分）**：

> **关于 React（版本漂移问题）**：
> "鉴于 **React 以及其他框架与库的更新量很大**，而且**我们用的是特定版本的框架**，**我不得不把这些作为 system prompt 提供给我的 ChatGPT 实例，以优化我的结果**。
> **有时 GPT 给出的方案更偏学术而非生产级**，所以**更复杂的问题我倾向于依赖我们资深开发者来搞定**。
> **对 React，我更多是让 GPT 检查我的语法、以及我处理某个特定数据类型的方法，而不是让它替我构建整个功能。**"

> **关于 Node.js（内部上下文问题）**：
> "NodeJS 也一样。**在去找 ChatGPT 要某个功能的代码片段之前，我必须考虑我们的内部 API 和处理数据的方式。**
> **一旦我能把我们某个函数的输出描述为我要构建的这项功能的输入，它通常就能给我稳定的代码。**
> **如果输出不好或报错，我用同样的流程**：**把问题提供给它，要求向正确的方向更新代码。**"

> [!note] 从这两段提炼出的三条工程纪律
> 1. **把"框架版本"写进 system prompt** —— 否则 AI 会混用不同版本的 API（**React 更新极快，这是最高频的坑**）；
> 2. **警惕"学术级方案"** —— AI 倾向给出教科书式的通用解，**未必是 production-grade**；复杂问题应走**资深开发者 review**；
> 3. **先定义"接口契约"再要代码** —— **把内部函数的输出描述为新功能的输入**，AI 才可能给出**稳定**代码。

#### 8.12 Data（p189）

**为什么数据是核心（原书比喻）**：**数据是每个应用的生命线（lifeblood）**。**就像血液携带氧气与营养维持身体运转一样，数据流经应用，给它提供发挥魔力所需的信息与洞察。**

**为什么造样本数据很痛苦（原书描述的完整困境）**：

1. 你**兴奋地想测试闪亮的新应用**，但**首先需要一堆数据才能看出它在真实世界怎么运作**；
2. 你**开始一行一行地敲数据**——名字、日期、数字，什么都要——**但它就一直继续、一直继续（And going.）**；
3. **你还必须小心：要足够真实、让测试有效，但又不能详细到为每条记录写一部小说**；
4. **如果需要大数据集呢？算了吧——你基本上是在报名参加一场复制粘贴、微调、反复核对的马拉松。**

**AI 介入的前置条件（顺序很重要）**：**你首先得选好数据库、建好 schema 与表**；**还要把表之间的关系告诉工具**；**然后还要做配置与设置**——**之后 AI 才能开始帮忙**。

**三类数据库相关提示词（原书完整列出，槽位用 `<>` 标注）**：

**第一类：评估与选型数据库**

```text
Prompt: What type of database would be best suited for handling <specific data types or functions, e.g., user interactions, product inventory, etc.>?
Prompt: For an app expecting <high/low> traffic with <type of data, e.g., images, text, real-time data>, which database should I consider?
Prompt: I'm on a tight budget. Can you suggest a cost-effective database solution for a small <type of app, e.g., local delivery service app>?
Prompt: I'm relatively new to database management. Which databases are user-friendly and easy to maintain for a beginner?
```

**第二类：设计数据库 schema（八条）**

```text
Prompt: Can you help me design a basic database schema for a <type of application, e.g., online store, blog>? I need to know what tables I should create and the primary relationships between them.
Prompt: What would be an efficient table structure for managing <specific type of data, e.g., customer orders, inventory> in a relational database? What fields and data types should I include?
Prompt: How should I define the relationships between tables in a relational database for an application that deals with <describe the application's functionality, e.g., event management, course enrollment>? Specifically, I need help with understanding foreign keys and join tables.
Prompt: I'm working on a relational database schema for <describe the project>. Could you guide me on setting up primary and foreign keys effectively for data integrity?
Prompt: What normalization strategy would you recommend for a database handling <type of data or application function>? How can I avoid data redundancy and ensure data integrity?
Prompt: I'm using a NoSQL database for a <type of project, e.g., social media app>. How should I design the document structures to store <specific data types, e.g., user profiles, posts, comments>?
Prompt: In designing my database schema, what indexing strategies should I consider for optimizing query performance, especially for <type of queries or operations, e.g., full-text search, frequent updates>?
Prompt: I need to migrate an existing database to a new schema. What are the key considerations and steps for redesigning the database structure without losing data integrity?
```

> [!note] 第二条提示词的覆盖面（可当 schema 设计 checklist）
> **表关系** → **表结构（字段与数据类型）** → **主键/外键（primary & foreign keys）** → **范式化策略（normalization）避免冗余** → **NoSQL 文档结构** → **索引策略（indexing）优化查询** → **迁移（migration）不丢完整性**。
> **注意它把"关系型"与"文档型（NoSQL）"分开问**——这是把 LLM 用在数据库设计上最不容易出错的方式。

**第三类：初始数据库环境搭建（四条）**

```text
Prompt: Can you provide step-by-step instructions for installing <a specific database server, e.g., MySQL, PostgreSQL> on <a specific operating system, e.g., Windows, Linux>?
Prompt: After installing <name of database>, what are the essential configuration settings I should initially set up for optimal performance?
Prompt: What are the best practices for securing a <specific database> server? I'm particularly interested in user authentication and protecting sensitive data.
Prompt: How can I optimize the performance of <a specific database> for an application that will handle <describe the nature of the data and expected load, e.g., large datasets, high transaction volumes>?
```

**生成样本数据（五条提示词，原样保留）**：

```text
Prompt: Create demo data for 100 IDs and email data and save this to a CSV file.
Prompt: Create demo data for 50 products, including product ID, name, price, and category.
Prompt: Create a demo dataset of 150 order records, each with an order ID, customer ID, order date, and total amount.
Prompt: Generate sample data for 100 employees, including employee ID, full name, department, and email address.
Prompt: Create sample data for 80 customer feedback entries, including feedback ID, customer ID, comments.
```

**接着生成 SQL 插入语句**：

```text
Prompt: Generate a SQL insert statement to populate the Feedback table with the data.
```

**数据格式转换（三类示例，原样保留）**：

```text
Prompt: Here's a CSV row: 'John Doe, 35, New York'. Can you convert this into an XML format for me?
Prompt: I have a JSON array like this: [{'name': 'Alice', 'job': 'Engineer'}, {'name': 'Bob', 'job': 'Designer'}]. How would I represent this in a SQL table format?
Prompt: I need to convert this TOML configuration: 'title = "My Project" owner = "Sara"' into an equivalent YAML format. How would you convert this?
```

> [!tip] 为什么"数据转换"是 AI 性价比最高的场景之一
> 原书明确：**在 XML、SQL、JSON、CSV、TOML 之间转换数据很常见，但"说实话，这可能是一个繁琐且有时容易出错的过程"**。
> **转换任务的三个特点使它极适合 AI：① 规则明确；② 输入输出都可见；③ 正确性可立刻验证（解析一次就知道）。**

#### 8.13 Frontend Development（p191）

**前端是什么**：核心是**用 HTML 搭建网页的基本结构、用 CSS 让它好看并完成布局、用 JavaScript 让它可交互**。如今前端开发者常用 **React、Vue** 等框架——**它们提供可复用组件与数据实时更新等特性，从而能构建动态且有吸引力的网站与应用**。

**前端为什么难（即使对资深开发者，三条原因）**：

| 难点 | 说明 |
|---|---|
| **浏览器与用户交互的不可预测性** | 你要**应对不同浏览器、设备、屏幕尺寸与用户偏好**——"**像在做一件对小个子和大块头都好看的均码 T 恤**" |
| **变化快** | **前端世界变得很快，框架更新频繁冒出** |
| **不只是编码** | 还涉及大量**UX 与 UI 设计**——这是一套**许多程序员并不具备的独特技能**。UX/UI 设计涉及**理解人如何与技术互动、什么让设计在视觉上吸引人、如何创造顺畅合理的心流**——"**像是半是艺术家、半是心理学家**"。对很多**擅长算法与数据结构的传统程序员**来说，**颜色、布局与用户旅程的世界是陌生的领地** |

##### 8.13.1 CSS（p192）

**CSS 为什么棘手（原书列出的完整痛点清单）**：

| 痛点 | 说明 |
|---|---|
| 跨浏览器/设备一致 | **很难保证在不同浏览器与设备上都好看**，**你得懂所有奇怪的浏览器专属怪癖** |
| **样式互相踩脚** | **很容易不小心搞砸，让一处样式踩到另一处样式，看起来就不对劲（wonky）** |
| **没有变量与函数** | **传统 CSS 不允许用变量或函数 → 代码里大量重复**（不过 **SASS 与 LESS** 这类工具能帮忙缓解） |
| 连简单事都难 | **甚至像让一个 `<div>` 居中这种简单事都可能是一场磨难** |

**四条 CSS 提示词（原样保留）**：

```text
Prompt: Can you provide me with a CSS snippet for a responsive navigation bar that collapses into a hamburger menu on mobile devices?
Prompt: I'm having trouble with a flexbox layout in CSS where items are not aligning properly. Can you suggest what might be going wrong?
Prompt: I need to add a hover effect to buttons on my website. Can you show me a CSS example to make the button change color when hovered over?
Prompt: I'd like to add a fade-in animation to my website's homepage. Could you provide a CSS code snippet for this?
```

> [!note] 注意第二条提示词的"调试型句式"
> `I'm having trouble with a flexbox layout in CSS where items are not aligning properly. Can you suggest what might be going wrong?`
> **它包含三要素：① 技术点（flexbox）；② 症状（items are not aligning properly）；③ 请求诊断而非直接改（suggest what might be going wrong）。**
> **这是"CSS 排障"最有效的提问结构**——因为 CSS 问题的根因常常在父容器，直接要代码容易答偏。

##### 8.13.2 Creating Graphics（p192）

**背景**：**为网站或 App 创建专业图形需要深厚的设计背景，以及对 Photoshop 这类复杂工具的理解**。但**有许多强大的 text-to-image 生成式 AI 系统能帮你做出出色的图像**。

**五个系统（原书列出）**：

- **Canva**
- **Stable Diffusion**
- **DALL·E 3**（内建于 ChatGPT）
- **Adobe's FireFly**
- **Midjourney**

**能生成的资产类型**：**hero images（主视觉大图）、按钮、logo**。

**示例提示词（"Sweet Whisk" 家庭烘焙坊 logo，原样保留，是一条值得模仿的"设计简报式提示词"）**：

```text
Prompt: I'm creating a website for my home bakery business named "Sweet Whisk." I want a logo that's warm and inviting. The main products are cakes and cookies, so maybe those could be incorporated into the design. I like pastel colors, especially light pink and mint green. The style should be simple and modern, with a touch of playfulness.
```

> [!info] 建议复习原书图表：图 8-6（p193）
> ChatGPT 依据上述指引生成的 logo；
> **核心结论：这条提示词里包含**五个设计槽位**——① 业务与名称；② 情感基调（warm and inviting）；③ 要融入的元素（蛋糕与曲奇）；④ 配色偏好（pastel，尤其 light pink 与 mint green）；⑤ 风格（simple and modern + 一点 playful）。**这套五槽位结构可以直接复用到任何品牌图形需求上。**

**修改方式**：**想改动产出，就继续提示 ChatGPT**。作者补充：**Firefly 等其他 AI 图像工具在设计图像方面功能比 ChatGPT 更多，但 ChatGPT 依然能在不费太多功夫的情况下产出有吸引力的图像**。

##### 8.13.3 AI Tools（p193）

**这类工具能做什么**：**仅凭一条提示词、或一张你期望前端长什么样的图片，就能生成网站**——**它们会替你处理所有编码**。

**两个关键能力**：

1. **甚至包括转换到 React、Angular、Vue 等框架**；
2. **通常还能导入线框图（wireframe），例如从 Figma 导入**。

**工作流**：**代码生成后，你可以跳进去微调，做到刚刚好**——**用 AI 是加速整个网站构建流程的有效捷径**。

**四个工具（原书列出）**：

- **TeleportHQ**
- **Anima**
- **Locofy**
- **v0 by Vercel**（原书展开讲解）

**v0 by Vercel 实操**：

| 步骤 | 内容 |
|---|---|
| 1 | 界面与 ChatGPT 类似；**可以输入提示词描述你想要的界面，或者上传一张图片** |
| 2 | 示例提示词：`Prompt: An ecommerce dashboard with a sidebar navigation and a table of recent orders.` |
| 3 | 进入 **design studio** |
| 4 | **AI 会创建三个版本的 dashboard**（你也可以让它再生成更多） |
| 5 | **然后用提示词做修改，比如文字大小、颜色等** |
| 6 | 完成后点击右上角的 **Code**，**会看到干净的 React 代码**——**基于 shadcn/ui 与 Tailwind CSS** |

> [!info] 建议复习原书图表：图 8-7（p194）、图 8-8（p194）
> 图 8-7：v0 by Vercel 的界面（与 ChatGPT 类似）；
> 图 8-8：输入提示词后进入的设计工作室。
> **核心结论：`Code` 按钮是这类工具的真正价值出口——它把"设计稿"变成**基于 shadcn/ui + Tailwind 的生产级 React 代码**，而不是图片。**

**开源方案：Screenshot to Code**

| 项目 | 内容 |
|---|---|
| 创作者 | **Abi Raja**，**Pico 的 CEO 与创始人**；他的上一个创业公司**在 2013 年被 Yahoo! 收购** |
| 开发投入 | **花了六个月**创建初始代码库 |
| **Raja 的原话** | "**前端开发者常常把设计和 mock-up 转成代码。这其中的工作大部分是重复性的。但我的软件能帮助自动化这个过程，达成约 90% 的任务量。**" |
| 支持导出 | **React、Bootstrap、HTML/Tailwind CSS** |
| GitHub 星数 | **超过 31,000 stars** |

**ChatGPT 的图片转代码（image to code）**

- 目标：做一个**看起来像 iPhone 版**的计算器 App；
- **第一步**：让 ChatGPT **识别这张图片**（它**正确识别**了）；
- **第二步**使用提示词：

```text
Prompt: Suggest code for this image
```

- **结果**：**ChatGPT 为 Python 生成了代码**。作者评价：**"确实，样式不太对，但这样已经相当不错了。"**
- **改进方式**：**如果你希望它更像 iPhone 版，就该把提示词写得更具体，比如告诉 ChatGPT 用 React**。

> [!warning] 这里暴露出一个可复用的教训
> **不指定技术栈时，AI 会自行选择**（本例选了 Python，但目标是**前端 UI**）→ **样式必然不对**。
> **正确做法：在提示词里显式指定目标框架（React）** —— 与 §8.11 Capilnean 说的"把框架版本写进 system prompt"是同一个坑。

#### 8.14 APIs（p196）

**为什么上手一个新 API 难（原书列的五个障碍）**：

| # | 障碍 |
|---|---|
| 1 | **要跋涉文档**——而文档**可能又密集又技术化**；**而且这些文档是碰运气：有些清晰易跟，有些……就没那么好** |
| 2 | **登录与获取访问权限**的问题，例如用 **API key 或 OAuth token** |
| 3 | **搞清 API 返回的数据结构与响应格式**可能让人不堪重负 |
| 4 | **错误处理（error handling）** |
| 5 | **必须跟上 API 的任何更新或变化** |

**用 ChatGPT 打通全流程的示例（天气 API，四步递进）**：

| 步骤 | 提示词（原样保留） | 目的 |
|---|---|---|
| 1 | `Prompt: What are good weather APIs?` | **让 AI 推荐 API**（它推荐了 **OpenWeather API**） |
| 2 | `Prompt: How do I start using the OpenWeather API?` | **ChatGPT 描述主要步骤** |
| 3 | `Prompt: How do I create a request using the OpenWeather API? How do I do this using Python?` | **拿到具体请求写法** |
| 4 | （ChatGPT 依次给出的步骤） | 见下 |

**ChatGPT 给出的五步流程（原书逐条列出）**：

1. **Import the `requests` library**（导入 requests 库）；
2. **Define the API key**（定义 API key）；
3. **Create the API request URL and use the current weather data endpoint**（构造请求 URL，使用当前天气数据端点）；
4. **Execute the request and handle the response**（执行请求并处理响应）；
5. **Check to see if the request was successful**（检查请求是否成功）。

> [!note] 这套"四问递进"的 API 学习模板
> **推荐 API → 如何开始用 → 如何发起请求（并指定语言）→ 拿到分步实现**。
> **工程价值：它把"读文档 → 试错 → 排错"的循环压缩成一次对话**；尤其**第 3 问显式指定 Python** 是关键——**不指定语言，AI 可能给你 curl、JS 或伪代码**。

#### 8.15 Conclusion（p197）

本章回顾（原文自述）：

- **深入了模块化编程、函数与面向对象编程**；
- **探索了如何用 AI 即时学习新语言与框架**，以及**如何用它更高效地处理数据**；
- 然后**看了如何构建有吸引力的前端**；
- **但必须再次强调：AI 辅助编程工具远非完美。** 这就是为什么**重要的是保持警觉、并对一切再核对一遍**。

> [!question] 第 8 章自测
> 1. 为什么作者说 AI 工具像"只从公开笔记学习的学生"？给出四个后果。
> 2. Ivashchenko 的"判断规则"是什么（解释成本 vs 自己实现的成本）？
> 3. Ivashchenko 用一个周末掌握 Django 的方法步骤是什么？
> 4. DevOps 的助记符是什么？LeetCode 月费多少？三个例题是什么？
> 5. Capilnean 的四步循环方法论（拆解 / 单职责 / 迭代 / 递进）具体是什么？他还强调上编译器前要做什么检查？
> 6. 脚手架提示词让 ChatGPT 推荐了哪 6 项技术栈？各用于什么？
> 7. Autofill 会幻觉的两个高频地方是什么？
> 8. 重构的五类手法分别是什么？dead code 为什么**不建议**用 AI 找？替代工具（linter / 静态分析）分别有哪些？
> 9. 函数的五条准则？四条函数提示词共同的"五要素模板"是什么？
> 10. 数据部分：评估数据库 / 设计 schema / 环境搭建三类提示词各覆盖什么？三类格式转换示例是什么？
> 11. 前端难的三条原因？CSS 的四个痛点？
> 12. logo 提示词的"五槽位"是什么？AI 网站生成工具 4 个？Screenshot to Code 达成多少任务量、多少 stars？
> 13. API 部分：四步递进提示词是什么？ChatGPT 给出的五步实现是什么？

---

### 第 9 章 Debugging, Testing, and Deployment（p199）

> [!abstract] 本章主线
> 讲软件开发中"**不总在聚光灯下的那些事**"：**调试 → 文档 → 代码评审 → 单元测试 → PR → 部署 → 用户反馈 → 发布**。
> 作者的判断：**创造新软件固然激动人心，但真正决定 App 成败的，恰恰是调试、测试、文档这些不那么光鲜的任务**。
> AI 在其中的定位：**不是魔法修复（magic fixes），但很擅长筛选海量数据、给建议、产出内容、发现问题、加速流程**。

> [!tip] 本章定位
> 本章是**质量校验闭环**的完整落地：**每个环节都能找到"AI 该做什么 / 人必须做什么"的边界**。最该记的是 **9.1 的一句话原则**（调试不要一上来就用 AI）与 **9.3.1 的"测试需要先手写数据库连接部分"**。

#### 9.1 Debugging（p199）

**为什么调试值得重视**：**开发者在创建代码时会花约 35%–50% 的时间在调试上**。这不只是**时间黑洞**，还**吃掉了软件项目的一大块预算**。

**两类 bug（必须分清）**：

| 类型 | 产生原因 | 例子 | 处理难度 |
|---|---|---|---|
| **语法错误（syntax errors）** | 代码**不遵守语言结构规则** | **小到"忘了在 for 循环末尾加冒号"** | **较低**——**像 VS Code 这样的现代 IDE 应该能检测并修复其中许多** |
| **逻辑错误（logical errors）** | **逻辑本身出了问题** | 例：一个**按年龄从列表中筛掉成年用户**的程序，**本该排除 18 岁及以上**，但代码**错误地排除了 18 岁以下** → **结果你得到的是一份满是成年人的清单，而不是青少年**。**你的代码做的恰好与你的意图相反** | **较高**——**要定位"为什么它标出了 18 岁以下而不是 18 岁及以上"可能相当烧脑**。修复范围**从快速调整年龄条件，到不得不重新思考整套逻辑** |

> [!warning] 调试的第一原则（作者最明确的一条禁令）
> **"无论如何，调试时不应该一上来就用 AI 辅助编程工具。传统方法通常就够好了。"**
> **VS Code 提供强大的调试功能来检测与解决问题**——你可以**轻松设置断点来检查变量值、逐行走读代码、看清到底在发生什么**。**这些在大程序里是救命稻草。**

**那什么时候才该找 AI？** 当 bug 是真正的"抓头级（head-scratchers）"时。原因（原书列的三条）：

1. **现代软件常是复杂谜题**，有很多层与部件必须协同工作；**有时 bug 冒出是因为这些部件以意想不到的方式相互作用**，要弄清到底哪里出错**确实是真挑战**；
2. **文档问题——或者说文档缺失**：**当软件没有清晰说明或解释时，很难理解它本该如何工作**，这**让发现与修复 bug 更难**；
3. **你的软件通常依赖外部库或服务**，**如果那里出了问题，你软件里的 bug 会让人抓狂**。

**AI 的两个具体用武之地**：

**用途 1：破译晦涩或冗长的错误信息**——例如 **stack trace（栈回溯）**，它们是**程序在一切混乱时正在做什么的快照**；你也可能拿到**关于各种框架与库之间交互的详细信息**。

```text
Prompt: What does this mean? {error message}
```

**用途 2：处理逻辑错误**——把代码粘进提示词，并加上：

```text
Prompt: This program is supposed to allow users to upload photos and display them in a gallery. However, when it is executed, the photos are not appearing. What is the problem with this program? {code}
```

> 补充：**如果 ChatGPT 找到了问题，它往往会给出解决方案；如果没找到，你可以把这条指令加进提示词。**

> [!note] 注意这条提示词的"三段式"
> `① 程序本该做什么` + `② 实际发生了什么` + `③ 问题在哪？` + `{code}`
> **对比失败的提示方式（只说"代码不工作"）——差别在于：你必须给出"期望行为 vs 实际行为"的对照，AI 才能定位逻辑错误。** 这与第 8 章前端 CSS 排障的句式同源。

#### 9.2 Documentation（p200）

**定位**：**文档是把一切黏住、不让它散架的胶水（the glue），但可惜它通常被推到灶台后（back burner）**。**我们都见过——没有指南地使用代码就像在迷宫里游荡，很痛苦，尤其对新人或任何想搞清事情的人**。

**两组硬数据（本节最值得背的）**：

| 来源 | 数据 |
|---|---|
| **Stack Overflow 调查** | **68% 的开发者每周都会撞上这类知识障碍（knowledge roadblocks）** |
| **GitHub 2021 年报告** | **在文档中共享信息能让团队生产力提升最多 55%** |

**更深一层**：**好的文档不只让开发者的日子好过——它是顺畅开发流程的骨干**。**它像一张地图，告诉你该去哪、要注意什么。没有它，你往往在盲飞，而代价高昂的错误就在此时发生。**

**ChatGPT 能产出的文档类型（原书列出五类）**：

- **User manuals（用户手册）**
- **README files**
- **API documentation**
- **FAQs**
- **Troubleshooting guides（故障排查指南）**

**写文档提示词的六条注意事项（原书完整列出）**：

| # | 原则 | 说明 |
|---|---|---|
| 1 | **Know your audience（了解你的读者）** | 想清**谁会看你的文档**：是**想快速上手的初学者**，还是**需要 API 文档与代码片段这类细致细节的技术高手**？**摸准读者需要什么**是命中目标的关键 |
| 2 | **Keep it simple（保持简单）** | **没人喜欢跋涉在需要解码环的行话或技术黑话里**。**语言直白、说到点上**。"**如果你（外行的）祖父母看不懂，你大概还没做到位。**" |
| 3 | **Stick to the plan（遵循既定结构）** | **让文档看起来熟悉**：**同样的风格、标题、字体……你怎么定都行，但一致性是你的朋友**。"**就像一首歌里有好的节奏，它就是更顺。**" |
| 4 | **Show, don't just tell（要展示，不只是讲述）** | **人们看到实际运行会理解得更快**，所以**加入真实案例或场景**。**如果读者是程序员，一些代码示例就是金子**；**对其他人，截图或分步走查（walkthroughs）更有帮助** |
| 5 | **A picture is worth a thousand words** | **有时文字就是不够用**。**用示意图、截图、甚至视频**来传达要点，**尤其在处理复杂内容时** |
| 6 | **The why matters as much as the how** | **不要只列步骤——告诉读者他们为什么在做这些事** |

**示例提示词（原样保留，把上述原则都写进去了）**：

```text
Prompt: Can you suggest how I might explain the concept of version control in Git to a non-technical audience? I need to keep it simple and avoid technical jargon. Also, explain the importance of version control and suggest any visuals or diagrams.
```

> 旁注：**ChatGPT 具有强大的语言翻译能力，你可以把它用在文档或其他任何内容上。**

**企业内部方案：GitHub Copilot for Docs**（属于 **Enterprise 版**）

**它"不是"普通的文档检索工具**，三点差异：

| 特性 | 说明 |
|---|---|
| **结果个性化** | **搜索结果与回答基于用户的编码背景与经验** |
| **保持最新** | **会随 GitHub 仓库的最新内容更新** |
| **可接入私有文档** | **你可以添加私有文档** |

**本质评价**：**"这实质上是一个高度复杂的知识库，能大幅提升你的编码能力。"**

#### 9.3 Code Review（p202）

**定位比喻**：**把 code review 想成代码在拿到 pull request 进入代码库之前的试驾（test drive）**——你**确保一切运行顺畅、契合得刚刚好、并且日后不会趴窝（go kaput）**。

**但过程不只是"找笨重的部件或小毛病"**：

| 价值 | 说明 |
|---|---|
| **集体学习** | **让所有人围在一起、来回抛想法、互相学习**。**你会看到解决问题的不同方式，并更好地把握整个项目** |
| **规范执行** | **code review 能帮助执行组织的编码风格与准则** |
| **安全检查** | **自动化工具并不总能抓住一切**——**有时需要人眼来发现那些狡猾的安全风险** |

**ChatGPT 的 code review 提示词（原样保留）**：

```text
Prompt: Write a code review for the code below. Keep a focus on the maintainability of the code, potential security issues, and performance flaws. {code}
```

**实测效果（作者故意给了一段写得很差的函数，ChatGPT 表现很好）**：

| ChatGPT 发现的问题 | 具体内容 |
|---|---|
| **可维护性** | **这个函数可以受益于"不要硬编码数据库连接（not having hardcoded database connections）"** |
| **安全漏洞** | **检测到潜在的 SQL 注入（SQL injection）**，原因是**用户 ID 被直接拼接进 SQL 查询**，且**缺少用户输入校验（lack of user input validation）** |
| **性能问题** | **发现了 SQL 构造方式上的性能问题** |

> [!note] 这条提示词的价值在于"三个正交维度"
> `maintainability`（可维护性）+ `potential security issues`（安全）+ `performance flaws`（性能）
> **不这样限定，AI 的评审会泛泛而谈；限定了三个维度，评审就变成可核对的清单。**
> 注意实际效果：**SQL 注入与输入校验这两条是最容易在 AI 生成代码里出现的漏洞类型**（呼应第 1 章 §1.4.4 的 35.8% CWE 比例）。

##### 9.3.1 Unit Tests（p203）

**定义**：**单元测试在某种程度上是你代码各部分的"小考"**——比如**针对少数函数或方法**。

**常用工具（原书列出）**：

| 语言/平台 | 工具 |
|---|---|
| Java | **JUnit** |
| .NET | **NUnit** |
| Python | **pytest** |

**这些工具的作用**：**帮你写和跑测试、告诉你结果**，且**通常与你使用的其他软件工具配合良好**。

**为什么值得做单元测试（原书完整列出）**：

| 收益 | 说明 |
|---|---|
| 软件更好、bug 更少 | **它让你的软件更好、减少恼人的 bug** |
| **便于日后修改与修复** | **让后续微调与修问题更容易** |
| **定位精确** | **每个测试只聚焦一件事，所以一旦出错，你知道该看哪里** |
| **自动化 → 快且频繁** | **这些测试通常是自动化的，意味着能快速、频繁地运行**——**这对保持一切顺畅与最新很重要** |
| **可读性/文档价值** | **它们写起来通常直截了当**（因为只聚焦代码的小部分，不该太复杂）；**而且它们像你软件的指南——通过看单元测试，其他开发者能理解某些部分本该如何工作** |
| **回归保护** | **如果你改了代码，单元测试非常适合用来确认你没有把原来正常工作的东西搞坏** |

**贯穿示例：小费计算器（原书代码，原样保留）**

```python
def tip_calculator(bill_amount, tip_percentage):
    tip_amount = bill_amount * (tip_percentage / 100)
    total_amount = bill_amount + tip_amount
    return total_amount
   
bill_amount = float(input("Enter the bill amount: "))
tip_percentage = float(input("Enter the tip percentage (e.g., 20 for 20%): "))
total_amount = tip_calculator(bill_amount, tip_percentage)
print(f"Total amount including tip: {total_amount:.2f}")
```

**代码说明**：它有一个函数**计算含小费的账单总额**，接收两个参数 **`bill_amount` 与 `tip_percentage`**；函数求出 **`total_amount`** 的值。

**这个例子需要覆盖哪些测试场景（原书明确列出）**：

| 场景 | 说明 |
|---|---|
| **典型用例** | **标准的账单金额与小费比例** |
| **边界用例（edge cases）** | **零或负的账单金额**、**异常高的小费比例** |
| **非法输入（wonky inputs）** | **非数字值或 null 值**——**测试要确保函数能优雅处理** |
| **正确性** | 验证**含小费的总额在各类输入下都计算正确**——**这很重要，因为即使一个小错误也可能导致显著偏差** |

**基础提示词（原样保留）**：

```text
Prompt: For this program, suggest unit tests to correctly calculate the total amount, check the typical and edge cases, such as zero and negative bill amounts and high tip values. Also check for invalid inputs. For the unit tests, you can have console logs.
```

**进阶：要求使用测试框架**

```text
Prompt: Create unit tests that use a testing framework.
```

→ **ChatGPT 建议使用 `unittest`**，**展示如何设置、编写测试，并演示如何运行这些单元测试**。

**反向用法：评估你已有的测试文件**

```text
Prompt: Below is the file for unit tests for a program that <explain what it does or point to the code>. Any other tests I should have? What is missing here?
```

> [!warning] 但单元测试的场景有明显边界（本节最重要的一条）
> 作者明确：**虽然 ChatGPT 或 AI 辅助编程工具在创建这些测试时有用，但工具远非万无一失（far from foolproof）。对更高级的用例或更大的代码库，结果可能会偏（can be off）。**
>
> **David Lee**（创始人、资深工程师、**AWS 认证解决方案架构师**）的建议：
> "**然而，当处理涉及真实数据库交互与 Docker 的测试时，动态关系会显著改变。这会成为另一个层级的复杂度，ChatGPT 4.0 在某种程度上可能无法理解，你很可能需要先手写几个测试——尤其是数据库连接那部分——这样它才能学会如何写其他的。**"

> [!info] 建议复习原书图表：图 9-1（p205）
> ChatGPT 为小费计算器程序生成的单元测试代码；
> **核心结论：注意提示词里 `you can have console logs` 这一句——它是为了**在没有测试框架的环境下也能直接跑**（对新手/快速验证很实用）；需要工程化时再追加 `Create unit tests that use a testing framework`。**

##### 9.3.2 Pull Requests（p206）

**PR 的定位**：**PR 在编码世界里像一张金门票（golden ticket）**，**尤其在与人协作时**。你**收尾代码、推到 GitHub 或 GitLab 之类的地方、发出 PR**。

**它不只是**"请加入我的代码"的请求——**它也是提醒队友看看你做了什么、给你点赞、或给出让它更好的指点**。**核心是确保你的代码加入项目其余部分时，是最好的状态**。

**额外价值**：**PR 是追踪"谁在何时做了什么"的好办法，在大项目里尤其有用**。

**一份好 PR 描述怎么写（原书给出的完整结构）**：

| 要素 | 说明 |
|---|---|
| **布局 what / why / how** | **你要把改动的 what、why、how 都摆出来** |
| **以问题开场** | **先用一段简述你正在解决的问题** |
| **再说如何修复** | **然后深入讲你的改动如何修复它** |
| **补充细节** | **别忘了加入哪些文件被改过、你跑了哪些测试等细节** |
| **点出不确定处** | **如果有你特别不确定、需要第二意见的地方，也提出来** |
| **收益** | **一份有效的 PR 描述对评审者来说是"救命稻草"**——**它加速整个流程、让所有人保持同步**；**而且详细的 PR 描述在未来就是一座信息宝库** |

**ChatGPT 在 PR 上的三种用法**：

| 用法 | 说明 |
|---|---|
| **起草** | **需要起个草稿？告诉 ChatGPT 你做了什么，它会帮你组织成清晰且切中要害的东西** |
| **检查与改进** | **如果你已经写了描述，ChatGPT 可以检查清晰度与语法，并建议改进方式** |
| **结构建议 + 通俗化** | **它还能帮你规划 PR 的最佳呈现结构**，比如**先摘要再细节**；**如果有需要简化的技术细节，它也能帮你让整个团队都看得懂** |

**七条 PR 提示词（原样保留，覆盖了七种典型场景）**：

```text
Prompt: I added a new search feature to the application that filters results based on user input. Can you help me write a PR description for this?
Prompt: I fixed a bug where the app crashed when a user entered special characters in the text field. How should I describe this in a PR?
Prompt: I refactored the authentication module to improve performance and readability. What should I include in the PR description?
Prompt: I updated the user interface to make the navigation more intuitive and added new icons. Can you help me draft a PR description?
Prompt: What's a good way to phrase this in a PR description?
Prompt: I added new unit tests for the payment-processing module. Can you assist me in writing a PR description that highlights these changes?
Prompt: I resolved merge conflicts that arose due to recent changes in the main branch. What should I mention in the PR description about this?
```

> [!info] 建议复习原书图表：图 9-2（p207）
> Copilot 基于仓库内容生成 PR 描述的界面——**点击左侧面板的"闪光（sparkle）"按钮**；
> **核心结论：微软在 Copilot 里加了生成 PR 描述的功能，叫 Generated Commit Message；使用前提是**与 GitHub 上的仓库建立连接**。**

**创业公司方案：What The Diff（WTD）**

**CEO 兼联合创始人 Sebastian Schlein 的原话（两大功能）**：

| # | 功能 | 说明 |
|---|---|---|
| 1 | **让 PR 更易评审** | **把它们总结成平白英语（plain English）**，给评审者**易于理解的变更概览** |
| 2 | **完全非技术化的摘要** | **可以写出完全非技术的摘要，发给没有 GitHub 访问权的其他利益相关方——比如产品经理**。**这让他们能轻松看出 PR 里的改动是否真的符合他们的规格（specifications）** |

> [!note] WTD 的第二点揭示了一个常被忽略的痛点
> **"PR 描述"其实有两个不同受众**：① 工程师（要技术细节）；② **产品经理等无 GitHub 权限的人（要业务语言）**。
> **这是"AI 生成多版本文档"的典型应用——同一份变更，输出两种粒度。**

#### 9.4 Deployment（p207）

**发布时刻的双重情绪**：**你已经打磨软件很久，现在是"开跑（go-time）"——大发布**。**这是激动人心的时刻**：你**即将看到真实的人在用它，告诉你什么很棒、什么可以调整甚至更多**——**这种反馈对开发者是无价的**。**如果你是卖软件的，这就是你等待的时刻——现金开始流入**。**把发布做对，可能真正改变你的账户余额。**

**但发布为什么令人不安（原书列出的四类风险）**：

| 风险 | 说明 |
|---|---|
| **环境漂移** | **"部署软件就像屏住呼吸、祈祷一切顺利"**——**总有一种"某事可能不如预期"的隐忧**。**你知道测试环境里一切都完美，但到了真实世界就有点摇晃（wobbly）**：可能是**不同的硬件、一些古怪的网络系统，或者只是奇怪的设置把一切搞乱** |
| **安全** | **"安全也是大事"**——一旦上线，**你必须时刻警惕把坏人挡在外面，并遵守隐私规则** |
| **可扩展性** | **你的软件必须足够抗得住人潮**——**无论多少人涌入、业务长到多大，它都要保持快速与顺畅** |
| **CI/CD** | **"然后就是 CI/CD 这一整套"**——**它的核心是让部署顺畅且自动、从而避开错误**。**听起来很棒，但把它搭起来、并保持下去，是件挺费劲的事（a bit of a hustle）** |

**九条部署提示词（原样保留，覆盖面很全）**：

```text
Prompt: Can you guide me in creating a deployment checklist for my team to follow?
Prompt: What are some good learning resources for getting started with Docker for deployment purposes?
Prompt: Can you provide best practices for zero-downtime deployment in a web application?
Prompt: I'm encountering a "server timeout" error during deployment. What are some common causes and solutions for this?
Prompt: Could you help me write a bash script for automating the deployment of my Python web app?
Prompt: What are the essential configuration settings I should check before deploying an app in a production environment?
Prompt: How do I plan a rollback strategy for a failed deployment in a cloud environment?
Prompt: What security measures should I consider during the deployment of a financial application?
Prompt: How can I optimize the performance of a deployed Node.js application?
```

> [!note] 这九条部署提示词的四个主题分组（可当部署 checklist）
> **① 流程与规范**：部署清单、生产环境必检配置项；
> **② 技术选型与学习**：Docker 入门资源、bash 自动化脚本；
> **③ 可用性工程**：**零停机部署（zero-downtime）**、**回滚策略（rollback strategy）**；
> **④ 风险与优化**：server timeout 排障、金融应用的安全措施、Node.js 性能优化。
> **注意把"回滚策略"当成与"部署"并列的必答题——这是很多团队上线时最容易漏掉的一环。**

**用户证言：Titus Capilnean 的两个 DevOps 实战（含明确的时间节省）**

> **背景自述**："**云日志不是最容易打交道的东西，尤其我不是 DevOps 工程师**，但我们必须处理它们——**因为我们定期在 AWS 和 Google Cloud 上跑进程**。"

| 案例 | 做了什么 | 收益 |
|---|---|---|
| **AWS CloudWatch 查询** | 需要**为一个基于大规模函数部署输出的 SQS + Lambda 流程做追踪**。**我的函数本质上是往日志里打印一个状态**，我打算**用那个状态生成该流程的报告**（在我们的场景里是 **deal aliveness**）。我**让 ChatGPT 提供一个 AWS CloudWatch 查询脚本**，并把它调到**只要在每个流程结束时跑一下就能拿到结果**的程度 | **详细阅读文档来完成这个任务大概要花 5–6 小时，所以走 GPT 这条路省了一大笔（saved a ton）** |
| **Google Cloud 告警** | 需要**在 Google Cloud 里设置一些告警**，与 ChatGPT 合作**写了一个查询，排除掉那些我们实际不负责、也不面向用户的系统级错误** | **省了我数小时的阅读与工作**，而且**它给了我需要的自定义指标（custom metric），从而为团队搭起了一套有用的告警系统** |

> [!note] 这两个案例的共同模式（DevOps 场景的最佳实践）
> **不是"让 AI 写完整的部署流程"，而是"让 AI 把'我不熟的那一小段查询语言'翻译出来"**——**CloudWatch 查询、GCP 自定义指标查询**都属于**低频、语法陌生、但输入输出明确**的配置语言。
> **这正好是 AI 性价比最高的区间：省下的是"读文档的时间"，而不是"架构决策的时间"。**

##### 9.4.1 User Feedback（p209）

**为什么用户反馈关键**：**当用户看到你在倾听、并根据他们的想法做改动时，他们更可能留下来并保持满意**。**用他们的帮助趁早把问题理平，比等到大量（越来越不满的）用户在用你的 App 时再去收拾残局要聪明得多**。

**用户的两个独特价值**：

1. **他们是你的私人侦探**——**即使做了所有测试，有些 bug 依然狡猾，只在软件进入真实世界时才露脸；你的用户会替你发现那些可能溜过去的东西**；
2. **他们会以你从未梦想过的方式使用你的软件**——**他们大胆的想法能激发出新特性、甚至全新产品的火花**。

**客服工具箱（原书列出）**：**Zendesk、Freshdesk、Drift、Salesforce**。

**这些工具的能力**：

| 能力 | 说明 |
|---|---|
| **实时聊天（live chat）** | **让你与客户实时对话** |
| **反馈表单（feedback forms）** | **收集用户想法的洞察** |
| **自动化工单系统（automated ticketing）** | **追踪客户问题，确保没有东西被漏掉** |
| **CRM 系统** | **把所有客户互动集中在一处** |

**生成式 AI 的增值点**：**它特别擅长处理像用户反馈这样的大量非结构化数据。**

**用法 1：综合分析反馈（提示词原样保留，一条包含四重任务的复合提示词）**

```text
Prompt: Identify the common themes and categories, such as usability, performance, features, bugs, and customer service. Also, do sentiment analysis on this file. Based on the frequency and severity of issues mentioned, help prioritize which bugs to fix first or which features to consider adding. With all this, create a report that includes charts.
```

> [!note] 这条提示词包含四个递进任务（值得逐层拆解）
> **① 主题归类**（usability / performance / features / bugs / customer service 五类）；
> **② 情感分析**（sentiment analysis）；
> **③ 优先级排序**——**依据是两个维度：频率（frequency）与严重度（severity）**；
> **④ 产出带图表的报告**。
> **第 ③ 步是真正的价值所在：把"一堆用户抱怨"转成"该先修哪个 bug、该加哪个功能"的决策依据。**

**用法 2：起草回复模板**——**为常见问题创建回答模板**，这样**在与用户或客户沟通时总能到位且专业**。

**用法 3：个性化回复**

```text
Prompt: Write a reply to the user email, focusing on a calm and understanding tone. Make sure the response is friendly and helps to ease any concerns without escalating the situation. {email}
```

**用法 4：自建 LLM 应用处理反馈 —— Warp 的实际案例**

| 项目 | 内容 |
|---|---|
| 投入 | **一名开发者花了不到一周时间（而且是半职 half-time）** |
| 技术 | **用 OpenAI API 搭建** |

**Warp 的产品经理 Noah Zweben 原话**：

> "**这个 App 带来了巨大差异。以前，对涌入的反馈进行分类与排优先级很困难。但生成式 AI 在这方面做得极其出色。**"

##### 9.4.2 The Launch（p210）

**背景**：**在 ChatGPT 变成大热门的好几年前，生成式 AI 就已经在销售与营销这类重要活动上产生影响。开路先锋是 Jasper**——**该公司以惊人的速度增长**。**再说，生成式 AI 天生适合快速产出抓人且有创意的内容。**

**但作者的观点**：**你的软件发布并不需要 Jasper，ChatGPT 就足够好用**。

**用法 1：制定营销计划（提示词原样保留）**

```text
Prompt: You have created an app to help people plan healthy meals. It creates custom meal plans based on dietary preferences, health goals, and nutritional needs. It can also generate shopping lists, offer recipe suggestions, and track nutritional intake. For this app, put together a marketing plan. The company is an early-stage startup and does not have much resources for a marketing budget.
```

**ChatGPT 的输出**：

| 步骤 | 内容 |
|---|---|
| **先定目标受众** | 建议主要用户是"**注重健康的人、健身爱好者、有特定饮食需求的人（如无麸质、纯素）、忙碌的专业人士等**" |
| **再给策略** | 覆盖多种策略：**利用社交媒体、内容营销、社群运营（community engagement）、邮件营销、以及合作（partnerships）** |

**用法 2：八条发布营销提示词（原样保留）**

```text
Prompt: Write an engaging introduction for a blog post announcing the launch of the new health planner app, highlighting its unique features and benefits.
Prompt: Craft a series of social media posts for announcing our new health planner app, focusing on its user-friendly interface and how it helps in managing health goals.
Prompt: Compose a product announcement email for our health planner app, emphasizing its ability to track and improve users' health routines.
Prompt: Create a persuasive sales email targeting gym instructors and health coaches, promoting our health planner app as a tool for their clients.
Prompt: Generate a list of catchy and relevant names for a new health planner app that conveys a sense of wellness and organization.
Prompt: Develop ad copy for Facebook and Instagram ads promoting our health planner app, highlighting its ease of use and personalization options.
Prompt: Formulate a template to request testimonials from early users of our health planner app, to be used in marketing materials.
Prompt: Create an invitation for a virtual launch event of our health planner app, detailing the agenda and special guests.
```

> [!note] 这八条覆盖了发布期营销的全部物料（可当 checklist）
> **① 博客发布文**；**② 社交媒体帖系列**；**③ 产品公告邮件**；**④ 面向渠道（健身房教练/健康教练）的说服性销售邮件**；**⑤ App 命名**；**⑥ Facebook / Instagram 广告文案**；**⑦ 请求早期用户证言的模板**；**⑧ 线上发布会邀请函（含议程与嘉宾）**。

#### 9.5 Conclusion（p211）

本章小结（原文自述）：

- 这是对软件开发中**不总被聚光灯照到的事**的一次幕后观察；
- **创造新软件固然激动人心，但真正让 App 成败的是调试、测试、文档这些不那么光鲜的任务**；
- **AI 工具（如 ChatGPT）能让这些工作顺畅得多**；
- **这些"AI 伙伴"不是魔法修复，但相当擅长**：**筛选海量数据、给建议、产出内容、发现问题、加速整个流程**；
- **结果是开发者的注意力被释放出来，可以专注于真正棘手的部分**；
- **收尾结论：通过在从消灭 bug 到发布的每一个环节引入生成式 AI 与一些聪明的策略，开发者能造出更好、真正命中用户需求的软件——并且做得更快。**

> [!question] 第 9 章自测
> 1. 开发者花在调试上的时间比例是多少？语法错误 vs 逻辑错误的区别与例子？
> 2. 调试时**不该首先做什么**？VS Code 传统调试的三项能力是什么？
> 3. 逻辑错误提示词的三段式结构是什么？
> 4. Stack Overflow 的 68% 与 GitHub 2021 的 55% 分别说明什么？
> 5. 写文档提示词的六条原则？GitHub Copilot for Docs 的三个差异化特性？
> 6. code review 的三个关注维度？ChatGPT 在那段"差代码"上发现了哪三类问题？
> 7. Java / .NET / Python 的单元测试框架分别是什么？David Lee 对数据库测试的建议是什么？
> 8. 一份好 PR 描述的六要素？七条 PR 提示词覆盖哪些场景？
> 9. What The Diff 的两大功能分别面向谁？
> 10. 部署的四类风险？九条部署提示词覆盖哪四个主题？
> 11. Capilnean 的 CloudWatch 案例省了多少时间？他用的模式是什么？
> 12. 用户反馈提示词的四个递进任务？Warp 的开发投入是多少？
> 13. 发布营销的八条提示词分别对应什么物料？Jasper 是什么？

---

### 第 10 章 Takeaways（p213）

> [!abstract] 本章主线
> 全书收束为**六条判断**：① 学习曲线很陡；② 收益重大；③ 但有明显代价；④ **Prompt Engineering** 既是艺术也是科学；⑤ **AI 的价值远超编程本身**；⑥ **AI 不会抢走你的工作**——但**不用它的人会落后**。

#### 10.1 The Learning Curve Is Steep（p213）

**核心判断**：AI 辅助编程虽是激动人心的技术前沿，但**呈现出一条显著的学习曲线，对最有经验的开发者也可能构成挑战**。该挑战**被技术行业的快速进步放大**——**创新是恒定的，新进展不断涌现**。**跟上这些变化会让人感到不堪重负，"就像试图靠双腿追上一列飞驰的子弹头列车（bullet train）"**。

**难点究竟在哪（原书的机制分析）**：

| 维度 | 说明 |
|---|---|
| **对象变了** | 关键挑战之一是**适应与 [[LLM]] 共事的细微之处**——**它们比传统编程方法复杂得多、也难预测得多** |
| **旧期待失效** | **习惯了传统编码的开发者已形成预期：一个线性过程，代码行为可预测、完全按写的那样执行** |
| **新特性** | 但**AI 模型带有不可预测性与自主性（unpredictability and autonomy）**，这**既能让人困惑、也令人兴奋**——**它们处理并响应编码请求的方式，对程序员来说往往不是立刻可直觉理解的** |
| **心态转变（最重要）** | 这一转变**要求开发者采用新的心态**：**他们必须学会预判并解释 AI 模型那些常常出乎意料的输出**。**这种对他们所习惯的直白逻辑流程的偏离，一开始会让人不适（uncomfortable）** |

> [!warning] 全书反复出现的同一句话
> **"AI 辅助编程本质上是概率性的、非确定性的"**——这一点在 Preface 的 "How This Book Is Different" 里首次提出（**"得到结果像掷骰子，因为一切都基于概率"**），在 §2.3（AI 工具"是在赌概率 playing the odds"）复现，在此处以"学习曲线陡峭"的根源形式收尾。
> **这是读完本书后最应该内化的一条：不要期待同一提示词两次给出同一结果。**

#### 10.2 There Are Major Benefits（p214）

**与传统编码的对比（原书的完整论证）**：

| 环节 | 传统方式 | AI 辅助方式 |
|---|---|---|
| **遇到卡点** | **通常必须停下一切，在 **Stack Overflow** 上"追野鹅"（wild goose chase）、翻大量文档、或 Google** | **工具像能抛给你救生绳的伙伴**——**你打字时它们就冒出建议与修复** |
| **心流** | 容易**在一堆标签页或 App 之间切换而迷失** | **你可以进入并停留在"心流（flow）"里** |
| **个性化** | 通用建议 | **有些工具聪明到能识别你的编码风格，以及你为变量、函数、方法起的名字**——**它们理解你代码的整体气质（vibe）**。所以给的建议**不是随机的，而是为你项目量身定制的** |

**"真正的价值主张"：把你从无聊的事里救出来**——原书点名的**九类例行任务**：

| # | 任务 |
|---|---|
| 1 | **文件处理（file handling）** |
| 2 | **数据搬运（data juggling）** |
| 3 | **API 调用** |
| 4 | **UI 相关（UI stuff）** |
| 5 | **正则（regex）** |
| 6 | **起始代码（starter code）** |
| 7 | **那些恼人的 bash 命令** |
| 8 | **折腾 GitHub Actions** |
| 9 | （以及本书举过的其余同类任务） |

**此外还有一项能力：AI 也是"读懂你代码"的高手**——例如**它能自动为全部代码写文档**。**你不用熬夜记笔记与写解释，AI 会用平白的英语把这一切整理出来**。**这在把新人引入项目、或回访旧代码时尤其重要**。

#### 10.3 But There Are Drawbacks（p214）

**四类代价（原书完整列出，且比第 1 章写得更凝练）**：

| # | 代价 | 说明 |
|---|---|---|
| 1 | **知识产权归属不明** | **这些工具从各处的一大堆代码里学习，其中一些可能受版权保护**。**如果 AI 产出的东西看起来与已存在的东西过于相似，算不算踩了别人的脚？如果借助 AI 做出了很棒的东西，谁有权从中获利？** **整个法律层面很复杂，要形成某种共识大概还需要时间** |
| 2 | **安全缺口** | **有时这些工具产出的代码会带安全漏洞**。而**由于我们其实看不到 LLM 如何想出它的"魔法"——它基本是个谜盒（mystery box）——很难确定你拿到的是什么**。**这意味着你不能拿了代码就跑，而要把它丢进测试与检查的绞肉机（put it through the wringer）之后才能真正使用** |
| 3 | **隐私风险（三个层次）** | ① **如果管理不善，AI 工具可能无意中从私有代码仓库或专有数据中学习**；② **开发者喂给这些 AI 模型的数据可能包含个人信息**；③ **挑战在于：要确保 AI 编程助手在训练与使用上尊重隐私与机密**——**这意味着要落实健全的数据处理与隐私政策，并确保符合 **GDPR** 等法规** |
| 4 | **质量不稳定** | **有时 AI 工具会做错事；或者代码远非最优、甚至非常啰嗦（verbose）**。**原因包括底层训练数据质量参差，以及 LLM 本身的不可预测性与复杂性**——**"你永远不太确定你会拿到什么（You never quite know what you're going to get）。"** |

> [!note] 对照记忆：第 1 章列了 6 项 drawback，第 10 章只强调 4 项
> 第 1 章（§1.4）的完整清单是 **Hallucinations / Intellectual Property / Privacy / Security / Training Data / Bias**。
> 第 10 章把 **Hallucinations、Training Data、Bias** 折叠进"质量不稳定"里，把 **Privacy 展开成三个层次**。
> **复习时以第 1 章的六项为准，以第 10 章的四项记"作者最想让读者带走的部分"。**

#### 10.4 Prompt Engineering Is an Art and Science（p215）

**为什么是"艺术"**：**你需要有挑选恰当词语来引导 AI 的诀窍（a knack）**——**这通常意味着在"如何提问、如何设定场景"上要有创造力**。

**为什么是"科学"**：**你需要对 AI 模型如何工作"极客一番（geek out）"**。**你在努力让自己对"AI 会如何回应你的提示词"的猜测越来越精确**——**"像当侦探：做实验、看会发生什么、调整提示词以拿到你想要的答案。"**

**两条可操作的准则（原书给出）**：

| 准则 | 说明 |
|---|---|
| **提示词长度是关键** | **如果提示词太长，AI 可能会困惑或抓不到要点** |
| **必须具体** | 引 **Ankit Anchlia**（资深软件工程师）的原话：**"提示词需要清晰、聚焦。必须有充分的上下文（sufficient context）。否则，你很可能拿不到你想要的回应。"** |

#### 10.5 Beyond Programming（p215）

**核心观点：AI 辅助编程工具不只关于编码，它们"袖子里有一整套把戏"。**

**全书展示的"瑞士军刀"能力（原书原文归纳）**：

| 阶段 | AI 能做什么 |
|---|---|
| **想法与规划** | **头脑风暴出很酷的点子、规划项目**（第 7 章） |
| **市场** | **深入市场调研**（第 7 章） |
| **需求** | **记下项目所需的东西**；**想象一下"嗖嗖地"写出顶级 **PRD** 与 SRS**——**"AI 能帮你做这些任务，甚至做得更好"** |
| **发布** | **AI 也在那儿帮忙**——**"像口袋里装了一个营销大师"**（第 9 章） |
| **迭代** | **用 AI 分析用户反馈，让你的应用越来越好的过程中**（第 9 章） |

#### 10.6 AI Won't Take Your Job（p216）

**被质疑的担忧**：**"世界正走向某种天网（Skynet）场景，机器接管一切，对吧？你花在学习编码上的全部努力——难道都白费了？"**

**回答（原书逐层展开）**：

| 层次 | 结论 |
|---|---|
| **工具定位** | **AI 辅助编程工具很强大，但它们不是来取代你的。它们更像你的副手（sidekicks），让你成为更好的编码者。它们没有真实开发者的智慧或独立性。** |
| **但（a big but）** | **如果你不使用这些工具，你可能会发现自己落后（falling behind）** |
| **为什么** | **雇主越来越期待他们的开发者会使用这些 AI 系统**——**因为好处实在太划算，无法放过。我们都得跟上时代。** |
| **结论** | **使用 AI 工具正在成为一项"必备技能"——不是因为能防止它们取代你（它们做不到），而是因为它们会帮你把工作做得好得多。** |

**引 James Clift**（**Durable 的创始人兼 CEO**）的原话：

> "**AI 的进步会带来劳动力市场动态的转变，但重要的是记住：AI 与业务放在一起更好（AI and business are better together）。一个并不取代另一个。
> 关键不在于恐惧，而在于拥抱这项技术，以支撑进一步的业务增长与就业创造。AI 工具把曾经只有大公司才能获得的资源，交到了每个人手里。**"

#### 10.7 Conclusion（p216）

原文收束：

- **这本书覆盖了大量内容，深入了 AI 辅助编程的里里外外。但即便如此，我们也只是刚触及表面（just scratching the surface）**；
- **我们正处在 AI 旅程的早期，而最妙的是：从这里开始它只会变得更好**；
- **技术正以惊人的速度演进，这意味着开发者将拿到更多厉害的工具与技巧**；**"我们正处在一场真正激动人心的赛跑的起跑线上，可能性正在不断攀升。"**
- **在这个领域工作令人兴奋**：**想象我们将能以多少新方式磨快技能、精简工作、并创造出我们甚至还没梦想过的东西**；
- **AI 辅助编程的未来光明且充满潜力，所以让我们保持关注、准备好拥抱即将到来的一切惊人进展。敬我们作为开发者驾驭 AI 创新浪潮、看它把我们带向何方。**

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 编程语言抽象史的 7 个阶段分别是什么？AI 辅助编程与以往抽象升级的**本质差别**是什么？
> 2. Stack Overflow 2022 调查的两组搜索时间数据（62% / 25% / 333–651 小时）？Microsoft 的 95 人实验结论（55%）？McKinsey 研究中**哪类任务收益最大（文档，减半）、哪类最小（复杂任务 <10%）**？
> 3. 第 1 章的 6 项 drawback 分别是什么？Fu 等人论文中 435 个 Copilot 生成片段里含 CWE 的比例（35.8%）与 2022 CWE Top 25 的命中数（11）？
> 4. 训练数据的 5 类缺口（representative / quality inconsistency / cutoff date / generalization gap / contextual understanding）？
> 5. 编译器的 7 个步骤？AI 工具为什么可能漏掉一个括号？三者（AI + 编译器 + 人）必须叠加的理由是什么？
> 6. Quinn Slack 的 Level 0–5 分别是什么？**当前 Copilot 大致在哪一级**？
> 7. Transformer 的 6 个关键组件（两阶段、attention、self-attention、positional encoding、multi-head attention、FFN）？GPT 与 BERT 的架构差异？
> 8. temperature 的区间与**表 2-3 中 7 类任务的推荐值**？frequency penalty 超过 1 会怎样？OpenAI 对三个采样参数的建议是什么？
> 9. Foundation Model Transparency Index 的平均分（37%）与榜首（Meta LLaMA 2，54%）？为什么"参数量越大越好"是错的（4 条理由）？
> 10. 提示词的 4 个组件？提示工程的 4 类挑战？**提示词长度的硬性建议（一页以内）**？
> 11. 分隔指令与内容的两个符号？few-shot 归一化例子里 ChatGPT 主动补上的除零保护是什么？leading word 的 5 组示例？
> 12. CoT 的论文与年份？**降幻觉的 3 条提示词技术**（给选项 / 限结论类型 / 多步骤）？安全隐私的 3 条规则？
> 13. Copilot 三档定价（$10 / $19 / $39）？Enterprise 的独家能力？AMD / Shopify / Accenture 三个案例的关键数字？
> 14. Copilot 的 6 个交互入口（Suggestions / Comments / Chat / Inline Chat / Open Tabs / CLI）？**Open Tabs 的上下文边界**（读当前文件 ✅、其他打开的文件 ⚠️ 部分、未打开文件 ❌）？
> 15. CodeWhisperer 的 reference tracker 与 security scan 各查什么？**最多几种定制**？Tabnine 只用哪三类许可？Replit 公开 repl 的代码采用什么许可？
> 16. GPT-4 的 HumanEval 两种成绩（67% vs +Reflexion 88%）？Codeforces 392 vs GPT-3.5 的 260？三家的上下文窗口（GPT-3.5 16K / GPT-4 32K / Claude 100K）？
> 17. Wharton 实验：学生 40% vs GPT-4 49%，**前 10% 的 40 个点子里学生只占 5 个**？Christensen 的新产品失败率（80%）？
> 18. PRD 与 SRS 的区别（视角 / 关注 / 篇幅）？需求的 3 个灾难案例？GWT / AAA / SEVT 三者的适用场景？
> 19. 重构的 5 类手法？**为什么不像 AI 求"找死代码"**？替代工具（linter：ESLint/Pylint/RuboCop；静态分析：SonarQube/Code Climate/Coverity）？
> 20. **函数的 5 条准则**？Capilnean 的四步循环（拆解 / 单职责 / 迭代 / 递进）？
> 21. 调试时**不该首先做什么**？语法错误 vs 逻辑错误？开发者花在调试上的时间比例（35%–50%）？
> 22. 文档的六条写作原则？68% 与 55% 两组数据？code review 的 3 个关注维度？
> 23. 单元测试的 6 项收益？David Lee 关于"数据库 + Docker 测试"的建议是什么？三种测试框架工具（JUnit / NUnit / pytest）？
> 24. 部署的四类风险（环境漂移 / 安全 / 可扩展性 / CI/CD）？Capilnean 的 CloudWatch 案例省了多少时间（5–6 小时的文档阅读）？
> 25. 全书最核心的三句判断：**"AI 是 collaboration 不是 handover，是 helpers 不是 heroes"**、**"AI 不会抢走你的工作，但不用它你会落后"**、**"提示工程既是艺术也是科学，且没有魔法公式"**。

## 相关笔记

- **Prompt Engineering**
- [[LLM]]
- [[Transformer]]
- **GitHub Copilot**
- [[注意力机制]]
- **概率框架与非确定性输出**
- **幻觉（Hallucination）**
- [[RLHF]]
- **OpenAI Playground**
- **temperature 与采样参数**
- Foundation Model Transparency Index
- **HumanEval**
- **护城河与许可传染（Copyleft）**
- **CWE 与 OWASP Top 10**
- [[单元测试]]
- **测试驱动开发（TDD）**
- **Given-When-Then**
- **PRD（产品需求文档）**
- **SRS（软件需求规格说明书）**
- **检索增强生成（RAG）**
- **自主 AI Agent**
- [[向量数据库]]
- **CI-CD 与零停机部署**
- **代码重构**
- **单一职责原则**
- **Cursor**
- **Claude**
- **Gemini**
- **Code Llama**
- **Tabnine**
- **Warp**
- **Cody 与 Sourcegraph**
- **低代码与无代码工具**