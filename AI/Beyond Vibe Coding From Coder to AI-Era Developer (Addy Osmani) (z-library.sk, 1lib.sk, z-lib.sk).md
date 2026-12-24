---
title: "Beyond Vibe Coding: From Coder to AI-Era Developer"
source: "Beyond Vibe Coding From Coder to AI-Era Developer (Addy Osmani) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Addy Osmani"
tags:
  - AI
  - Vibe Coding
  - Agentic Coding
  - AI编程
  - 复习笔记
date: 2026-12-02
type: review-note
pages: 255
status: 精读完成
rating: 核心必复习
source_chars: 577275
---

# Beyond Vibe Coding: From Coder to AI-Era Developer

> [!abstract] 全书主线
> 1. 定义与光谱：[[Vibe Coding]] 是 prompt-first 的探索式编程，另一端是 plan-first 的 [[AI-Assisted Engineering]]，二者构成一条可上下移动的光谱。
> 2. 基础能力：从「写指令」转向 [[意图编程]]，核心是 [[提示工程]] 与 [[上下文工程]]——把意图写成 AI 能可靠执行的描述，并用反馈循环迭代。
> 3. 现实约束：70% 问题与真正有效的工作流（roll-not-fix、并行提示、模块化与测试），速度不能替代纪律。
> 4. 质量责任：理解、[[代码审查]]、重构 AI 生成代码，让「能跑」升级为「可维护、可信任」。
> 5. 落地场景：AI 驱动原型与 Web 应用，从零到一、再从原型走向生产。
> 6. 底线工程：安全、可维护性、可靠性与测试框架，避免技术债、幻觉 API 与 GPL 类许可风险。
> 7. 进阶形态：自主后台编码 [[Agentic Coding]] agent、多模型编排与并行 agent 系统。
> 8. 未来图景：AI 增强开发——人负责方向、深度与价值判断，AI 负责速度、广度与不知疲倦的执行。

## Cover（p1）

- 书名：**Beyond Vibe Coding: From Coder to AI-Era Developer**（《超越氛围编程：从编码者到 AI 时代开发者》）。
- 作者：**Addy Osmani**，Google Chrome 工程负责人，领导 Chrome Developer Experience 组织，工作重点是降低开发者构建优质用户体验的摩擦（p2 作者简介）。
- 出版社：O'Reilly Media；第一版 2025 年 8 月，首次发布 2025-08-18（p4）。
- ISBN：979-8-341-63475-6；定价 US $69.99 / CAN $87.99（p2）。
- 全书 255 页，分三篇（Part I Foundations / Part II AI Coding in Practice / Part III Trust and Autonomy）。

> [!warning] 原文笔误（p2）
> 封底简介写作「Iike a high-speed exploratory vehicle」，其中 `Iike` 应为 `like`（首字母大写 I 误作 l）。语料照录，此处不替原书修正。

## Copyright（p4）

- 版权声明：Copyright © 2025 Addy Osmani；印刷于美国；O'Reilly Media, Inc., 141 Stony Circle, Suite 195, Santa Rosa, CA 95401。
- 编辑团队（具体人名属于可检索的硬信息）：Acquisitions Editor **Louise Corrigan**；Development Editor **Sarah Grey**；Production Editor **Katherine Tozer**；Copyeditor **nSight, Inc.**；Proofreader **Piper Content Partners**；Indexer **Ellen Troutman-Zaig**；Interior Designer **David Futato**；Cover Designer **Susan Brown**；Cover Illustrator **José Marzan Jr.**；Interior Illustrator **Kate Dullea**。
- 勘误页：`http://oreilly.com/catalog/errata.csp?isbn=9798341634756`；企业/机构销售电话 **800-998-9938**，`corporate@oreilly.com`。
- 免责声明：书中观点不代表出版社；代码示例的开源许可合规性由使用者自行负责；本书不构成法律建议。

> [!note] 两组联系电话别混淆
> p4 的 **800-998-9938** 是「企业/机构销售」，p13 的 **800-889-8969** 是「美加地区读者支持」。两者用途不同，不是同一号码的前后矛盾。

## Table of Contents（p5）

全书目录骨架（PDF 页码 → 章节，便于定位后续精读范围）：

| 篇 | 章 | PDF 页 | 主题 |
|---|---|---|---|
| Preface | — | p9 | 面向谁、期望什么、体例约定 |
| Part I Foundations | 1 Introduction: What Is Vibe Coding? | p17 | 定义、光谱、意图编程、工具与模型、利弊 |
| Part I Foundations | 2 The Art of the Prompt | p39（书内页） | 提示词基础、具体性、迭代、技巧 toolbox |
| Part II AI Coding in Practice | 3 The 70% Problem | p67 | 真实工作流、golden rules |
| Part II | 4 Beyond the 70% | p81 | 资深/中级/初级开发者如何分工 |
| Part II | 5 Understanding Generated Code | p97 | 审查、精炼、拥有代码 |
| Part II | 6 AI-Driven Prototyping | p109 | 快速原型工具与技术 |
| Part II | 7 Building Web Applications with AI | p121 | 脚手架、数据库、全栈集成 |
| Part III Trust and Autonomy | 8 Security, Maintainability, Reliability | p143 | 漏洞、审计、测试、性能 |
| Part III | 9 Ethical Implications | p171 | 知识产权、透明归因、偏见 |
| Part III | 10 Autonomous Background Coding Agents | p187 | agent 工作原理、对比、最佳实践 |
| Part III | 11 Beyond Code Generation | p205 | 测试/调试/维护之外的未来 |
| Index | — | p225 | 索引 |

> [!info] 建议复习原书图表：第 5 页 - 目录结构表（原文为目录列表，语料无独立表格图）
> 核心结论：本书采用「概念（Part I）→ 实践（Part II）→ 信任与自主（Part III）」三段式，第 1 章承担全部术语与光谱的地基，后续所有章节都回指本章定义。

> [!warning] 目录中的原文笔误（p6）
> 第 3 章结尾在目录里写作「c. Summary and Next Steps」，多了前缀 `c.`，其余各章均为正常的「Summary and Next Steps」。这是排版残留，不是章节编号。

## Preface（p9）

- 核心判断：我们正处于软件构建方式的深刻转变中。**Professional vibe coding** 是「与 AI 协作创造软件的艺术」，把开发者从 code artisans 变成 **product visionaries and orchestrators**（p9）。
- 定义：让 AI 承担编码的重活（heavy lifting），开发者把精力集中在想法、设计与高层问题解决上。引用 Andrej Karpathy：像是「forget[ting] the code even exists」，只描述需求，让 AI 填充实现细节。
- 收益量级：可带来 **order-of-magnitude** 的生产力提升，让神话中的「10x engineer」有可能成为 **100x** 现实（p9）。
- 全书主题（p12）：**人类与 AI 优势的融合**——AI 带来速度、知识广度、不知疲倦的执行；人带来方向、理解深度与价值观。理想工作流是共生关系：一位大师级工匠 + 一个能瞬间取来任何工具或参考资料的「超能力学徒」。

> [!tip] 复习建议
> 序言给出了全书的「地图」：Part I 划清能力边界，Part II 给出工作流，Part III 处理信任与自主。复习时先记住这张地图，再逐章回填细节，避免把第 1 章的工具列表误当成全书重点。

### Who This Book Is For（p9）

三类目标读者（p9-10）：

| 读者 | 诉求 | 本书给什么 |
|---|---|---|
| 资深开发者 / 工程负责人 | 放大影响力，摆脱重复任务 | 把琐事委托给 AI，把自己提升为 architect & strategist；在不牺牲质量的前提下提速 |
| 产品思维的工程师 | 视觉与实现之间的落差令人沮丧 | 快速原型、迭代、交付过去要数月才能做出的产品 |
| 工程经理 / CTO | AI 对团队与流程的冲击 | 如何组建团队、评估人才、在单人产出等于过去一个团队的时代维持代码质量与工程文化 |

- 明确不写什么：**不是编程入门指南**。AI 降低了编码门槛，但有效使用 AI 仍需要经验带来的判断力（p10）。
- **知识悖论（knowledge paradox）**：AI 帮助资深开发者的程度大于初学者。这看起来反直觉——AI 不是应该让编程民主化吗？

> [!warning] 反直觉结论：AI 更像「热情的初级开发者」，而非「自动导师」（p9-10）
> 原文比喻：AI 像一个非常 eager 的 junior developer——写代码很快，但需要持续监督与纠正。**你懂得越多，就越能指导它**。
> - 资深工程师用 AI：快速原型化自己已懂的想法、生成可精炼的基础实现、探索已知问题的替代方案、自动化例行任务。
> - 新手常犯：接受错误或过时的方案、忽略关键安全与性能考量、难以调试 AI 生成代码、构建自己并不理解的脆弱系统。
> 结论：AI 加速「你已知怎么做」的事；它不能替你学会「该做什么」。参见 [[知识悖论]]。

### What to Expect（p10）

- 角色演进：从 hands-on-keyboard programming 走向 **product engineering**——用人类判断力引导 AI，确保质量、架构与用户需求得到满足。人提供创造力、系统思维与同理心；AI 放大而非取代我们（p10）。
- **Part I**（p10-11）：
  - vibe coding 擅长：启动新产品、功能原型、标准 CRUD 应用、集成代码——速度与模式匹配胜过原创性的领域。
  - 需要谨慎：真正复杂、底层或新颖的算法，AI 可能栽跟头。认识当前边界可避免挫败与失败。
  - 人的不可或缺：保证架构合理、调试棘手 bug、判断「能跑」之外的质量、注入以用户为中心的思维。开发者成为 AI 输出的 **curators and editors**。
- **Part II**（p11）：
  - **roll, not fix**：别陷在调试里——有时重新生成比调试更快，参见 [[Roll Not Fix]]。
  - **parallel prompting**：从多个角度同时解决问题，参见 [[并行提示]]。
  - 平衡快速迭代与最终精炼，避免积累不可持续的混乱；做法包括模块化 AI 代码、充分测试、迭代式精炼。
  - 规模化后要管理加速涌入的代码与 [[技术债]]：AI 能让仓库洪水般涌入代码，只有纪律与良好工程实践（也许再加 AI 辅助重构）才能维持可维护性。
  - 用人侧：雇用并训练善于使用 AI 的工程师，重视适应性与系统设计能力；在需要长期维护的稳定期或关键系统上，知道何时切回传统模式。
- **Part III**（p11）：安全与可靠性、伦理，以及让 vibe coding 成为可能的工具。

> [!warning] 原文前后不一致：工具归属的篇章（p11 vs p17-38）
> 序言说「Part III covers ... an arsenal of tools that make vibe coding possible today: AI-augmented IDEs like Cursor and Windsurf...」；但实际的 [[Cursor]] / [[Windsurf]] 工具巡礼出现在 **Part I 第 1 章 p32-38**，Part III 按目录是 Trust and Autonomy（安全、伦理、agent、未来）。以后者（目录 + 正文页码）为准，序言此处属于概述性错位。

- 未来展望（p11）：更抽象的构建方式（通过 GUI 与更高层输入的「**vibe designing**」）、对通用库的依赖下降（AI 生成更多定制代码）、基于 AI 反馈循环自主演化的软件。当编码的蛮力门槛降到极低，成功将更依赖人类创造力、分发能力与网络效应。新的 UX 范式可能涌现：对话式界面、自适应 UI 等。
- 收束句（p12）：要拥抱工具、练习把问题拆解给 AI、打磨提示词与结果策展的技能；同时加倍投资自己真正独特的价值——系统设计、用户同理心、让软件贴合现实的判断力。

### Conventions Used in This Book（p12）

| 排版约定 | 含义 |
|---|---|
| *Italic* 斜体 | 新术语、URL、邮箱地址、文件名与文件扩展名 |
| Constant width 等宽 | 程序清单；正文中的变量/函数名、数据库、数据类型、环境变量、语句、关键字 |
| Note 图标 | 一般性提示（general note） |
| Warning 图标 | 警告或注意（warning or caution） |

### O'Reilly Online Learning（p13）

- O'Reilly Media 超过 **40 年**历史；在线学习平台提供直播课程、深度学习路径、交互式编码环境，以及来自 O'Reilly 与 **200+** 其他出版商的文本与视频资源；网址 `https://oreilly.com`。

### How to Contact Us（p13）

- 出版社地址：O'Reilly Media, Inc., 141 Stony Circle, Suite 195, Santa Rosa, CA 95401。
- 电话：美加 **800-889-8969**；国际/本地 **707-827-7019**；传真 **707-829-0104**；邮箱 `support@oreilly.com`。
- 本书勘误与补充信息页：`https://oreil.ly/BeyondVibeCoding`。
- 其他：`https://oreilly.com`（新闻与课程）、`https://linkedin.com/company/oreilly-media`、`https://youtube.com/oreillymedia`。

## Part I Foundations（p15）

- 卷首分隔页（p15-16 无实质正文）。本篇（第 1-2 章）建立全书的词汇表与思维框架：第 1 章界定 [[Vibe Coding]] 与 [[AI-Assisted Engineering]] 的光谱、意图编程、工具与模型生态、收益与局限；第 2 章进入 [[提示工程]] 的具体技巧。
- 复习定位：本篇是「概念地基」，后面所有实战章节都引用这里的分类与术语。

### 第 1 章 Introduction: What Is Vibe Coding?（p17）

- 定义：[[Vibe Coding]] 是一种 **prompt-first、探索式**的编程方式——用自然语言描述你想要什么，让大语言模型（LLM）填充实现细节。该词由 AI 先驱 Andrej Karpathy 提出，形容开发者「fully give in to the vibes」的编程方式（p17）。
- 本章要做的事：把「开发者角色从给机器写详细指令，转向通过与 AI 表达意图协作」这件事讲清楚（p17）；说明这场「vibe shift」为何重要、高层如何运作、带来哪些机会与挑战。
- 本章引入的核心对照：vibe coding 与作者所称的 [[AI-Assisted Engineering]]（一种更正式的增强式编码流程）——后者不是替代前者，而是**互补**（p17）。
- 目标产物：读者应能负责地、有效地在自己的实践中「驾驭 vibes」，不只成为更快的 coder，而成为 AI 时代更有创造力、更有影响力的 software product engineer。

> [!info] 建议复习原书图表：第 18 页 - 图 1-1（A conceptual illustration of programming with intent）
> 核心结论：开发者提供高层规格（即「intent」），AI 将其翻译成代码——价值重心从「逐行写代码」上移到「高层引导代码生成」，这正是 [[意图编程]] 的定义图。

> [!warning] 语料图缺失（p18 图 1-1）
> 语料中该图**只有图注、没有图像内容**。上方 info 只依据图注与紧邻正文给出核心结论，未描述图中任何具体元素；复习时请回原书第 18 页看图。后文图 1-2（p21）、图 1-3（p36）同样处理。

#### The AI Coding Spectrum: From Vibe Coding to AI-Assisted Engineering（p18）

- 作者观察到一种明显分裂，尤其在**中级与高级 Web 开发者**中：光谱一端是 [[Vibe Coding]]，另一端是 [[AI-Assisted Engineering]]——一种有纪律的方法，把 AI 在清晰约束下编织进软件开发的每个阶段（从设计到测试）（p18）。
- 两者都使用强大的 AI，但**目标、受众、期望**差异显著（p18）。全书将反复回到这两个极端及其对现代 Web 开发的意义。

> [!note] 一句话记住两端
> vibe coding = 从宽泛想法出发、让实现在与 AI 的互动中涌现；AI-assisted engineering = 先定计划与约束，再有针对性地用 AI 加速计划中的某些环节。前者 prompt-first，后者 plan-first。

##### The Vibe-Coding Approach: Code by Conversation（p18）

- 做法：把 LLM 当作编码伙伴，让它承担代码生成的重活，自己聚焦更高层目标。Business Insider 的概括：vibe coding「means using AI tools...for the heavy lifting in coding to quickly build software」（p18）。
- NVIDIA CEO Jensen Huang： thanks to AI，「the hottest new programming language」是 **English**，不是 Java 或 Python（p18）。
- Karpathy 的描述（p18-19）：
  > "It's not really coding—I just see stuff, say stuff, run stuff, and copy-paste stuff, and it mostly works."
  > "I 'Accept All' always, I don't read the diffs anymore.…When I get error messages, I just copy paste them in.…Sometimes the LLMs can't fix a bug so I just work around it or ask for random changes until it goes away."
- 实质：编码变成与 AI 结对程序员的**互动对话**，而不是独自啃语法与 stack trace。目标是**速度与探索**——以最小摩擦拿到一个能工作的方案（p19）。

> [!warning] 原文内部张力：Karpathy 的「不看 diff」不是全书建议
> Karpathy 自述「I don't read the diffs anymore」「ask for random changes until it goes away」是**极端 vibe 端的个人实验描述**；同一章 p23-24 与 p49-51 反复要求「review its work」「careful review of any security-sensitive code」。不要把引语当成本书的操作规范；它只是用来说明「速度优先」这一端的真实形态。参见 [[代码审查]]。

**促成 vibe coding 的三股汇流趋势（p19）**

| # | 趋势 | 关键证据 |
|---|---|---|
| 1 | 模型能力跃升 | OpenAI Codex、ChatGPT、Anthropic [[Claude]] 等生成/纠错代码的能力「astonishingly good」；Karpathy：这「possible because the LLMs…are getting too good」——它们吞下了大量 GitHub 代码 |
| 2 | 工具无缝集成 | 新一代开发工具把模型接进编码工作流（见 p32-38） |
| 3 | 心态演进 | 社区愿意把越来越大的工作块交给 AI：不再是「加强版 autocomplete」，而是整个函数、整个文件外包；感觉像拥有无限供给的 eager junior developers，且以云计算速度工作 |

**生产力主张（p19-20）**

- 早期采用者报告：创建功能或原型比以前快 **10 到 100 倍**。
- Codeium [[Windsurf]] 工程师 John Hoestje：「Why be a 10x engineer when you could be a 100x engineer?」；Windsurf 宣称可达成「100x productivity」。
- 保守研究同样给出巨大增益：作者在 2025 年 1 月为 Pragmatic Engineer 写的博客中指出，调查显示 **75%** 的开发者已把某种形式的 AI 接入工作流，许多公司报告开发速度有**两位到三位数百分比**提升。
- 普通人入场：一位被裁的、无编码背景的营销人员用 AI 编码助手造了 **100 个**简单 Web 工具， collectively 冲上 Product Hunt 榜首（p20）。

> [!info] 建议复习原书图表：第 19–20 页 - 生产力数据表（原文为叙述与案例，语料无图表）
> 核心结论：本章同时给出 10–100x（体验性主张）、75% 采用率与两位数/三位数提速（调查性证据）、以及「周末做出全栈应用」的案例；复习时要区分**厂商口号**与**调查数据**，不要混用为同一种证据等级。

**具体案例（p20）**：开发者想做一个统计播客脚本字数并估算阅读时间的 Web app → 打开 AI 编码环境说出想法 → 几分钟内得到可运行原型 → 追加「Make the stats counters bright colors and add a PDF export」→ AI 更新代码 → 一键部署，**全程不到 10 分钟**（Replit AI 用户案例）。

**严重警告（p20-21）**

- Happy path 能跑，但可能藏着 bug 雷区与糟糕设计；没有计划或约束时，LLM 可能生成缺少错误处理、安全检查、可扩展性考虑的方案——「built on sand」，表面结实、真实条件下才暴露问题，形成一碰就塌的「house of cards」代码。
- 登录系统例子：AI 可能很快给出能用的认证流程，但使用**简化加密方法**或**已知有漏洞的库**；不上心检查就部署，等于盲目相信一切没问题。
- 专家引语（p20）：「Vibe coding your way to a production codebase is clearly risky. Most of the work we do as software engineers involves evolving existing systems, where the quality and understandability of the underlying code is crucial.」
- 弱化前期规划：传统工程重视数据模型、模式选择、最小规格；vibe coding 从零脚手架直接靠 prompt 进入实现，容易「prompt 进死角」——AI 选了你没打算用的状态管理方案或库，之后要么掰回来要么将就。适合快速 PoC，在大代码库中则麻烦。
- 但 vibe coding 并非「坏」：它是编程民主化的一部分（类似早期 low-code 平台与脚本语言）；对资深开发者是强大的头脑风暴工具——像 pseudo coding 但有可立即运行的结果。关键在认识边界：**「vibe coding is not an excuse for low-quality work」，它应是方案的起点而非终点**（p21）。

##### The AI-Assisted Engineering Approach: Structure with an AI Partner（p21）

- 定义：更**结构化、有条理**的构建方式，AI 在每一步担任 copilot，**开发者始终握方向盘**（p21）。
- 覆盖范围：在整个传统 SDLC 中使用 AI——AI 驱动的 autocomplete、chat、代码迁移、bug 检测、测试生成，以及细粒度（函数/模块/组件）与完整代码生成。
- 核心方法论：**plan-first**。先写计划（哪怕很轻量），明确要构建什么、约束与验收标准；再有针对性地把 AI 工具接入计划的某些环节。可以正式到一份 mini-PRD，也可以简单到一张任务清单。关键差别：在放开 AI 之前，先用清晰的意图与约束「打底」（p22）。

> [!info] 建议复习原书图表：第 21 页 - 图 1-2（The plan-first AI-assisted engineering workflow）
> 核心结论：流程是「开发者写规格 → 给 AI 定向提示 → 审查生成的代码片段 → 把批准的方案集成进项目」；AI 的创造性被规格约束，而不是自由生长。

> [!warning] 语料图缺失（p21 图 1-2）
> 语料中该图**只有图注**。上方结论来自图注与 p22 正文，不描述图中元素；请回原书第 21 页看图。

**React dashboard 规格示例（p22，保留原文 prompt 结构）**

```text
Dashboard component shows a list of analytics cards, supports filtering by date range,
and has refresh and export buttons. It should fetch data from our API (with proper
error handling), and it must follow our design system for styling.
```

- 这份 outline 本质上就是一份 spec。开发者甚至可以先草拟 data model 或指出可复用的 utility functions，然后才让 AI 基于描述生成组件骨架（带数据抓取占位符与 stubbed event handlers）。
- 因为给了清晰指引，AI 输出更可能吻合项目需要（用对 design system class、调对 API endpoint）；代码不是惊喜，而是**格式良好的请求的产物**（p22）。

**贯穿生命周期的具体用法（p22-23）**

| 环节 | AI 用法 | 原文例子 |
|---|---|---|
| 例行编码 | autocomplete 建议后续几行 | 写单元测试时按函数名自动建议断言 |
| 测试 | 把组件 spec 或代码喂进 prompt 要边界案例 | 「generate test cases once a feature is in place」 |
| 迁移/重构 | 让 AI 转换代码或至少列出步骤 | class-based React 组件 → hooks 函数组件；「migrate this code from Redux to React Context API」 |
| 完整 mini-app | 输入类 mini-PRD 的描述，拿回可运行代码库/原型 | 见下方 prompt |

```text
a to-do list app with React frontend and Node.js backend, supporting user
authentication and real-time updates
```

- AI 会 scaffold 项目、创建关键组件、建立 database schema。这不是魔法，只是把勤勉工程师开新项目时的动作（建目录、选库、写样板）加速版；**AI 的创造性被 spec 中的约束限定**，结果是 adherence to requirements 的 MVP（p23）。
- 有经验的开发者不会把第一代输出当生产就绪，而是当**初稿**：跑起来、写或重新生成测试验证每个功能、审查不一致或不安全配置、按需精炼——即施加全部常规工程严谨性，只是由 AI 批量产出代码加速。

**目标 / 受众 / 期望（p23-24）**

| 维度 | Vibe coding | AI-assisted engineering |
|---|---|---|
| 目标 | 快速拿到能工作的代码 | 更高效拿到**高质量**代码；提速但不牺牲（甚至提升）可靠性 |
| 团队口号 | 「今晚跑起来看看想法行不行」 | 「deliver this feature two times faster but with zero compromise on our standards」 |
| 受众 | 单人 hack demo 的开发者、有编码知识的产品人、用 AI 补经验缺口的新手 | 已有成熟流程（code review、testing、deployment pipeline）的专业开发者与团队；中高级工程师 |
| 期望 | 会被 AI 惊讶到；也要接受颠簸与最后一段的棘手 | 人掌控决策，AI 提供建议/加速器；质量、性能、安全至上 |
| 心智模型 | 「即兴爵士」 | 「古典作曲」 |

> [!note] 必须记住的一句（p23-24）
> **「Treat the AI as your intern, not your replacement.」** 你可以把任务委派给它，但必须审查它的工作。正如不会不经 review 就部署人类实习生的代码，也不该在不理解的情况下部署 AI 写的代码。

##### Different Mindsets, Different Expectations（p24）

- **即兴爵士 vs 古典作曲**（p24）：vibe coding 是 top-down、探索式——最小结构、大量即兴 riff，边弹边发现曲子的形状；AI-assisted engineering 是 systematic、iterative——从主题/动机（需求）出发有条理地展开，在写好的乐谱小节内适度即兴（AI 建议）。两者都能产出「音乐」，但过程与结果类型不同。
- **vibe coding 的期望**：会被惊喜（AI 可能用你不会写的库或不熟的惯用法），一部分魅力在于从惊喜中学习或快速越过乏味部分；但也要预料颠簸——「enthusiasts should go in with eyes open that they'll be responsible for that tricky last stretch」。「The magic is real, but it's not total.」
- **AI-assisted engineering 的期望**：更克制、对长期项目更现实——AI 省时间、也许启发一两个解法，但不会替你做完整个工作。
- **microdose 用法**（p24）：好的 AI-assisted engineer 会在大框架内小剂量切换 vibe 模式。例如实现一个规格明确的模块时，临时问一句「Hey AI, generate a quick utility function to format these dates」，随即切回 engineer 模式集成并检查该函数。
- **分工线**（p24）：把 AI 擅长的事交给它——boilerplate、重复代码、粗线条实现；人负责其余——关键逻辑、集成、最终审查。
- **期望清单**：生产力提升、更少的机械错误（AI 不太会拼错变量名）、更大的解空间（可能建议没想过的算法）；但要投入时间做验证——调试 AI 辅助的代码仍然是调试，跑测试、必要时在 debugger 里单步；区别只是你在调试 AI 为你写的代码，有学习曲线（第 5 章详述，参见 [[代码审查]]）。
- **根本差异（p25）**：vibe coding 优化**短期速度**，AI-assisted engineering 优化**持续速度与可靠性**。前者满足于「基本能用」，后者在意「干净到别人能在其上继续构建」。

> [!info] 建议复习原书图表：第 24–25 页 - 两种心态对比表（原文为类比与叙述，语料无图表）
> 核心结论：爵士/古典的类比不是修辞——它直接对应「是否预设结构」这一变量：结构缺失换来探索自由，但也把「最后一段正确性」的成本留给人。

##### Finding Your Place on the Spectrum（p25）

- **不是二选一**（p25）：两者不是互斥类别，而是一条光谱的两端；真实工作流常混合两者。可以先用一阵 vibe coding 搭出新鲜脚手架，再切到 engineering 模式加固；也可以总体遵循工程纪律，但对一次性的小脚本或扔掉的原型说「我就 vibe 一下看看结果」。
- **两个比喻**（p25）：vibe coding 是**高速探索车**——能迅速带你离开常走的路，适合发现；AI-assisted engineering 是**轨道上的可靠列车**——要先铺轨（计划），但更稳妥、更可能抵达既定目的地而不脱轨。中高级开发者应当**两种车都能开**，按任务选择。
- **选择规则**（p25）：目标是创新/快速构思（hackathon、验证可行性）→ vibe coding 提供动量，但打算复用代码时要把事情收紧；目标是在专业环境中构建可维护的产品功能 → 偏向 AI-assisted engineering，避免在代码库里留下没人真正理解的黑箱代码。
- **经验会带来迁移（p25-26）**：作者观察到，随着开发者对 AI 工具熟练，用法往往自然地从 vibe 端向 engineering 端移动——蜜月期过后是务实：学会把问题拆开分块喂给 AI，而不是一次要整个解法。角色从「**prompt artists**」变成 AI「**orchestra conductors**」——仍利用 AI 的创造力，但以熟练的手、按清晰的乐谱引导。
- **作者的个人做法（p26）**：写小块 pseudocode 或注释，让 AI 去补全，而不是开放式提问——这样既保留 vibe 般的流畅，又处于自己掌控的结构之内。
- **工具在支持整条光谱（p26）**：一端是专为 vibe coding 设计的 chat 界面与自然语言编码环境（你甚至可能在主动要求前看不到代码）；另一端是 IDE 里无缝融入传统编码的 AI 功能——AI linters 建议改进、文档生成器解释代码、版本控制 bot 自动创建 PR 并建议修改供审查。这些工具鼓励工程心态，因为契合「编辑→审查→测试」的常规流程。
- **边界会模糊（p26）**：作者认为理想未来是能在这条光谱上**轻松上下移动**——需要时探索创意解法，到了加固与交付时用扎实工程实践收紧。

> [!info] 建议复习原书图表：第 25–26 页 - 光谱定位示意图（原文为比喻与叙述，语料无图表）
> 核心结论：光谱不是「谁更好」，而是「何时用哪端」；判断变量是**代码是否要长期存活**。探索车负责发现，轨道列车负责抵达。

#### Beyond Lines of Code: Programming with Intent（p27）

- 数十年来，编程意味着**写指令**：一行行代码告诉计算机怎么做，每个函数、循环、条件都由人精心打造。[[意图编程]] 翻转了这个脚本：开发者聚焦**结果或目标**（what you want the program to accomplish），以高层方式（通常是自然语言）表达意图，由 AI 系统找出实现它的代码（p27）。
- 类比（p27）：传统编码像给人**逐步路线指引**；意图编码像告诉对方**目的地**，让他自己找最佳路线。重心从 how 转向 what，工作在更高的抽象层上。
- 并非全新概念：可视化编程、low-code 平台、代码生成器早就承诺提高抽象层；但今天的 AI 进步才让「用平实语言描述复杂行为并拿到可运行代码」真正实用。

> [!info] 建议复习原书图表：第 27 页 - 意图编程概念示意（原文为类比叙述，语料无图表）
> 核心结论：从「逐步指令」到「描述目的地」不是语法变化，而是**抽象层上移**；AI 承担的是「路线规划」，人保留的是「目的地定义」。

##### The Rise of the Prompt: From Instructions to Descriptions（p27）

- **prompt** = 你给 AI 编码系统的输入或问题；本质上是**对你想让程序做什么的描述**，而不是对怎么做的指令（p27）。
- 原文 prompt 示例（保留英文）：

```text
Read this CSV file and extract the email addresses of all users older than 18.
```

- AI 会尝试生成实现该描述的代码。注意：这里没有写解析循环，也没有指定库——这些都由模型推断。
- 为什么是现在：LLM 在理解与生成文本（含编程语言）上的快速进步是 game changer。模型在海量代码与自然语言文本上训练，学会了「人类如何描述任务」以及「这些任务如何翻译成代码」的模式（p27-28）。
- **prompt 成为新的思维单元**：从「Do X, then Y, then Z」变成「I need X, Y, and Z done」，并信任 AI 填空。很多人称提示词写作为**新的编程读写能力（programming literacy）**（p28）。

> [!warning] 原文交叉引用矛盾：提示词技巧到底在第几章？（p28 vs p51 vs 目录 p5）
> - p28 说「writing a good prompt is itself a skill (which we'll dive into in **Chapter 3**)」；
> - p51 说「specificity in prompts (**Chapter 2**'s topic)」；
> - 目录 p5 明确 **Chapter 2 = The Art of the Prompt: Communicating Effectively with AI**，Chapter 3 = The 70% Problem。
> 三处冲突，**以目录与 p51 为准：提示词技巧在第 2 章**。p28 的「Chapter 3」应属笔误。参见 [[提示工程]]。

##### How It Works: The Iterative Cycle and AI's Role in Code Generation（p28）

**LLM 为什么能生成代码（p28-29）**

- 「large」指**参数数量**（内部配置），常达数十亿或更多，使模型能捕捉自然语言与编程语言的复杂性。
- 训练语料：公开代码仓库、论坛、文档、Q&A 网站——同时学到语法与「代码如何解决问题」的语义。
- 四个环节：

| 环节 | 机制 | 关键限定 |
|---|---|---|
| Understanding the prompt | 分析 prompt 文本，用统计模式推断意图，预测最可能的补全 | 例：「Generate a function that checks if a number is prime」 |
| Leveraging context | 除单行 prompt 外，还会考虑当前文件内容、编码风格、注释甚至相关文件 | 类似人读周边代码与文档来理解下一步；参见 [[上下文工程]] |
| Generating code | 一次生成**一个 token**（词或代码符号的一部分），依据训练中学到的概率 | 模型「doesn't think in the conventional sense」，**没有编译器或运行时在检查代码**；只是极擅长延续出高概率正确的文本 |
| Validating with human oversight | AI 不会自己部署应用；你审查、测试、接受或修改，也可要求它解释代码 | AI 是起草者，人是决策者 |

- 整个过程在**秒级或更短**时间内完成；用户层面的感受像与一个能瞬间回忆起几乎任何实现的专家协作。

**迭代循环：六步示例（p29-30，保留原文 prompt）**

```text
Step 1 你描述需求：Generate a function to calculate monthly loan payments given
                   principal, interest rate, and term.
Step 2 AI 给出初解：生成带参数与贷款公式的代码，甚至附解释公式的注释。
Step 3 你审查与测试：合理吗？处理边界吗？利率为 0 会怎样？——发现没处理好。
Step 4 你精炼请求或代码：Modify the function to handle a 0% interest rate gracefully.
                       或自己改完再问：Explain this part.
Step 5 AI 精炼：现在函数会检查零利率并妥善处理。
Step 6 按需重复：继续要求生成单元测试并运行验证。
```

> [!info] 建议复习原书图表：第 29–30 页 - 迭代循环流程图（原文为六步列表，语料无图表）
> 核心结论：这是本书反复出现的「反馈循环」原型——描述→生成→审查/测试→精炼→再生成→重复；迭代不只是**修错**，更是**演化解法**（从粗糙 prompt 逐步收紧意图）。

- 心智模型：像 pair programming——人定方向、掌握高层需求；AI 给建议、写样板、加速乏味部分。复杂任务上两者单独都不够：AI 需要人的方向与验证，人把部分工作外包以加速（p30）。
- 试错成本很低：第一次不对没浪费多少时间，改 prompt 或调代码重试即可。传统编码里写完模块再扔掉令人沮丧，AI 生成代码则鼓励探索不同路径。

#### Productivity, Accessibility, and the Changing Nature of Programming（p30）

**五项收益（p30-31）**

| 收益 | 具体要点 |
|---|---|
| Boosting developer productivity | 例行代码（数据库模型、API endpoint、数据清洗脚本）从数小时压缩到数分钟。早期研究：使用 [[Copilot]] 的开发者在给定任务上**时间减少 55%** |
| Keeping developers "in the flow" | 写样板或查语法会打断心流；AI 接手这些中断后，人能专注在正在解决的问题上，减少挫败感、提升愉悦度，而「快乐的 coder 往往产出更好的代码」 |
| Lowering the barrier to entry | 新人不必记住打开文件、绘图函数的精确语法，能描述即可；领域专家（生物学家、经济学家）也能写本领域的原型。注意：仍需理解程序应该做什么 |
| Changing developer roles and skills | 架构设计、问题分解、验证变得更重要；「knowing how to code」转向「knowing how to get the AI to code」；围绕「如何有效引导 AI」将形成新最佳实践 |
| Productivity versus creativity | AI 处理重复的 **80%**，人把脑力留给创造性的 **20%**（打磨 UX、头脑风暴新功能、啃 AI 不擅长的算法难题） |

**四项挑战（p31-32）**

| 挑战 | 具体要点 |
|---|---|
| Trust and correctness | 看不到每一行就有漏错风险；必须彻底测试与审查，正确性/安全/效率的责任在人 |
| Losing some low-level skills | 类似「过度依赖计算器削弱算术能力」；需要有意识地在便利与保持基础知识之间平衡 |
| Shifting job landscape | 只会产出样板逻辑的需求可能下降；会设计系统、集成组件、验证正确性的人更受重视 |
| 上下文窗口是关键变量 | [[Gemini]] 提供所有 AI 模型中最长的 [[上下文窗口]]；部分模型支持**超过 100 万 token**，可维持对整个应用的感知，把整个代码库喂给 AI 做全面理解 |

> [!warning] 证据强度提示（p30）
> 「一项研究发现使用 Copilot 的任务时间减少 **55%**」在语料中**未给出研究名称、样本量或出处**；同章 p19 的 10–100x、75% 采用率同样没有引文。复习时把它们记成「作者引用的行业说法」，不要当成可复核的实验结论。

> [!info] 建议复习原书图表：第 30–32 页 - 收益/挑战对照表（原文为分点列表，语料无图表）
> 核心结论：所有收益都指向「把人的注意力从样板移到设计」，所有挑战都指向「验证责任没有转移」；核心变量是 [[上下文窗口]] 大小——它决定 AI 能否真正「读全项目」。

#### A Glimpse of the Tools: The Emerging Ecosystem（p32）

- 定位：vibe coding 是一种哲学，但由新一代 AI 工具支撑。本节快速巡览工具箱：VSCode 及其 AI 扩展生态、AI 原生 IDE（[[Cursor]]、[[Windsurf]]）、LLM（[[Claude]] 各版本、[[ChatGPT]]）（p32-33）。
- 范围声明：**本节不覆盖后台编码 agent**，那些在第 10 章详述（p33）。
- 阅读建议（p33）：不要 memorize 具体工具名或功能——生态变化太快；目标是理解**可用方案的类型**。

##### VSCode + Copilot: Microsoft's Integrated AI Development Platform（p33）

- VSCode 从「世界上最流行的代码编辑器」通过与 GitHub [[Copilot]] 的深度集成，演变为**全面的 AI 辅助开发平台**；微软的战略是把 AI 能力留在开发者每天已熟悉的 VSCode 环境里（p33）。
- Copilot 基于自然语言 prompt 与现有代码上下文，提供代码建议、解释与自动实现；其特点是**无缝**——不是外挂，而像编辑器本身的自然延伸。

**三种核心交互模式（p33-34）**

| 模式 | 机制 | 操作细节 |
|---|---|---|
| Inline code autocompletion | 随输入给出 inline 建议，从单行补全到整个函数实现 | 出现 **ghost text**，按 **Tab** 接受，或逐个词部分接受 |
| Chat interface | 侧边栏面板，可围绕代码对话、提问、要求具体实现 | 适合需要解释与定向修改的场景 |
| Agent mode | 使用 **tool calling** 访问 Visual Studio 内不断扩大的能力集；给定目标后自行选择并执行合适的工具 | 能分析代码库、跨多文件建议编辑、运行终端命令、响应构建错误，并**自我纠错循环**直到任务完成 |

**MCP：关键差异化能力（p33）**

- **Model Context Protocol（MCP）** 为 AI 模型发现并与外部工具、应用、数据源交互提供标准化方式（参见 [[MCP]]）。
- 效果：VSCode 中的 Copilot 可以连接数据库、调用 API、访问文档、融入整个开发生态。
- 原文例子：启用 **GitHub MCP server** 后，可要求 Copilot「create an issue for each bug we discussed」，它会直接通过 GitHub API 创建这些 issue。
- 结论：MCP 把 Copilot 从「代码生成器」升级为「理解你整个工作流的综合开发助手」。

**实操选择（p34）**

- 简单补全与重构：用 inline 建议，以及错误旁出现的 **sparkle icon**，点击即得 AI 修复。
- 复杂任务：打开 chat 面板，从下拉框选择「**Agent**」；agent mode 为跨多文件的自主编辑优化，尤其适合既需改代码又需调用工具与终端命令的任务。
- 定位：想要企业级 AI 辅助、又不愿离开既有开发环境的团队，这是一个有说服力的选项。

> [!info] 建议复习原书图表：第 33–34 页 - Copilot 三模式对照表（原文为分点叙述，语料无图表）
> 核心结论：模式按**自主程度**递增排列——inline（人主导）→ chat（对话协作）→ agent（工具调用 + 自纠错循环）；MCP 是 agent 能「动手做事」的标准化接口。

##### VSCode + Cline: The Open Source Autonomous Coding Agent（p34）

- Cline（**原名 Claude Dev**）把 VSCode 变成强大的 AI 辅助开发环境。与微软 Copilot 的理念不同：它不是紧耦合的助手，而是一个**自主编码 agent**，能从头到尾承担复杂的多步开发任务（p34）。
- 定位：开源扩展，能力常超过专有 AI 编辑器，同时保留 VSCode 用户期待的灵活性与可扩展性。

**agentic 行为（p34-35）**

- 给定高层请求如「Create a REST API for user management with authentication」，Cline 不会只生成样板，而是：
  1. 分析项目结构；
  2. 规划跨多文件的实现；
  3. 建立合适的文件夹层级；
  4. 安装必要依赖；
  5. 甚至运行测试验证实现。
- **human-in-the-loop**：全过程展示每个计划动作（文件创建、修改、终端命令），给你**逐项批准或修改**的机会——自动化与控制的平衡（p34）。

**技术能力（p34-35）**

| 能力 | 原文细节 |
|---|---|
| 浏览器自动化 | 可用来研究 API 文档 |
| 调试 | 粘贴错误信息后，Cline 追踪代码库定位根因、提出修复、实施修复、并加入适当错误处理防止重现 |
| MCP 支持 | 连接数据库先理解 schema 再生成查询；接入项目管理工具让实现对齐需求；与任何 MCP 兼容服务交互 |
| 多模型供应商 | Anthropic [[Claude]]、OpenAI 模型、Google [[Gemini]]，甚至通过 [[Ollama]] 使用本地模型 |

**团队优势与使用要点（p35）**

- 开源：团队可审查代码、贡献改进、为特定需求 fork——对有安全或合规要求的组织至关重要。
- 模型选择灵活：可按性能、成本或**数据驻留（data residency）**要求挑选。
- 有效用法：写包含项目上下文与约束的详细 prompt；先让它分析整个代码库再改动；利用迭代开发能力——实现功能后在同一对话上下文里立刻测试并要求精炼。

> [!info] 建议复习原书图表：第 34–35 页 - Cline 与 Copilot 理念对比表（原文为叙述，语料无图表）
> 核心结论：Copilot 是「嵌入编辑器的助手」，Cline 是「可逐项审批的自主 agent」；差异不在功能多少，而在**是否自行动手执行多步计划**。

##### Cursor: The AI-Driven Code Editor（p35）

- [[Cursor]] 是 vibe-coding 运动的旗舰工具之一：AI 增强 IDE，快速在追求流畅编码体验的开发者中流行。本质是 **AI-first 代码编辑器（实际上是 VSCode 的一个 fork）**，把先进的代码生成与理解能力直接建进开发环境（p35）。
- Tagline：**"The AI Code Editor"**；让你用平实语言指令编写与修改代码。例：高亮一个函数后要求「optimize this function」或「add error handling here」，它立即建议改动。
- **project-aware**：索引你的代码库、理解文件上下文，因此建议远超出简单 autocomplete。原文金句：**「It's ChatGPT that knows your codebase.」**
- 底层：常用 Anthropic [[Claude]] 或 OpenAI 模型；有 chat 侧边栏；还有用于多步代码生成的「**Composer**」模式。Karpathy 在自己的 vibe-coding 实验中用过 Composer 搭配名为「**Sonnet**」的模型，并通过「**SuperWhisper**」语音转文字对着编辑器说话，让代码出现后再接受或精炼（p35）。

**原文 prompt 示例（p35-36）**

```text
Could you make it easier to switch certificates in the transport listener?
```

- Cursor 会理解你指的是自己的代码，在相关文件中提出直接编辑，或读取相关文件（如某个 specification markdown 文件）。
- 版本差异：**免费版**常在 chat 里给出 diff 供你批准；**Pro 版**可自动把改动应用到工作区。

> [!info] 建议复习原书图表：第 36 页 - 图 1-3（Cursor's interface）
> 核心结论：通过索引项目并迭代 prompt，Cursor 这类工具支持「让编辑器一直跑着、去喝杯咖啡、回来已是可用功能」的工作方式，带来指数级生产力增益——但图注本身是**厂商式宣传语**，复习时别把它当成实测数据。

> [!warning] 语料图缺失（p36 图 1-3）
> 语料中该图**只有图注**。上方核心结论来自图注原文，未描述界面元素；请回原书第 36 页看图。

**专业工作流（p36-37）**

1. 在 Cursor 中开 chat，描述想要的功能或修复。原文示例：

   ```text
   add a user login form with email and password, including validation and error messages
   ```

2. Cursor 以**草稿态**生成所需代码（新建或修改文件）；你审查（它显示 diff 或预览）后点「**Apply**」合并进代码库。
3. 循环是 **prompt → review → accept**。不满意就精炼 prompt，例：

   ```text
   Use Tailwind CSS for styling the form
   Now, handle the case where the email is already registered
   ```

4. 处理错误与日志：把 traceback 或错误信息粘进 chat，AI 常能定位问题并建议修复——调试变成协作体验；但原文提醒「verify the fixes, as the AI might not always get it right on the first try」。
5. **多文件上下文**：选定一组文件（或在 prompt 中说明项目上下文），让它考虑整个代码库。原文示例：

   ```text
   add a new API endpoint in the backend to support the login form, and connect it to
   the frontend form we just made
   ```

   Cursor 会回忆刚写的前端代码，据此生成对应后端逻辑——这是相对早期「逐文件工作」助手的 game changer。
6. 总结：像 IDE 里 24/7 的 AI 结对程序员；直觉（平实语言对话）、可直接改代码；特别适合迭代开发——建一点、运行看输出、立刻要求调整或扩展、重复。

##### Windsurf: An AI-Powered IDE with Full Codebase Indexing（p37）

- [[Windsurf]] 由 **Codeium** 团队打造；差异化在于**索引整个代码库**并用检索技术把相关片段喂给模型，因此特别擅长「答案分散在多个文件里」的大型项目（p37）。
- 核心技术：**retrieval-augmented generation（RAG，检索增强生成）**——查找与 prompt 相关的代码片段作为上下文提供给 AI，使建议与既有代码一致（参见 [[RAG]]、[[上下文工程]]）。

**原文 prompt 示例（p37）**

```text
Where in the codebase is the user authentication logic handled?
```

- Windsurf 搜索索引，指向正确文件或函数。随后打开 chat（称为「**Cascade**」视图，快捷键 **Cmd+L**）并要求：

```text
Add a phone-based two-factor authentication to the login flow.
```

- 因掌握认证逻辑上下文，它能生成跨数据库、API、前端的多文件改动，并做出符合系统结构的选择。

**Write mode 与自主度（p38）**

- Windsurf 的 **Write mode** 会大胆地直接应用改动：自动新建或编辑文件，而不只是在侧边栏给 diff——像自主的初级开发者在整个代码库上实现功能。
- 对比：[[Cursor]] 的理念更保守，要求确认（不过其 Pro 版也有「auto-apply」）。

**三大强项（p38）**

| 强项 | 说明 |
|---|---|
| Codebase Q&A | 用平实英语查询代码库，像项目专属 Stack Overflow；大型遗留项目中「定义在哪」可能要几小时，Windsurf 秒级从索引中回答 |
| Global context suggestions | 喂入相关文件，擅长「Refactor the payment module to use the new logging utility we wrote」这类同时涉及两个模块的任务 |
| Modes of operation | Autocomplete、Chat、Command、Cascade；Cascade 是「superchat」，考虑更广上下文；Write mode 在 chat 内真正执行改动；由工程师决定给它多大自主度 |

**选型建议（p38）**

- 偏好 Windsurf：速度更大胆（生成与应用改动感觉更快）、索引适合超大项目。
- 偏好 Cursor：界面让 VSCode 用户更熟悉。
- 不必二选一：有些工程师两个都留着，团队也可能统一其中一个。
- 结论：Windsurf 像「写前会真正读文档/代码」的 AI 助手，减少幻觉函数与变量名拼错；但仍要审查改动，尤其关键代码——「smart, but it's not infallible」。

> [!info] 建议复习原书图表：第 33–38 页 - 四款工具机制对比表（原文为分节叙述，语料无图表）
> 核心结论：按「自主度 × 上下文获取方式」区分四者——Copilot 靠 MCP + 三种模式嵌入编辑器；Cline 靠逐项审批的 agent 流程 + 多模型/本地模型；Cursor 靠项目索引 + Composer + prompt→review→accept；Windsurf 靠全库 RAG 索引 + Cascade/Write mode 直接应用。详见 [[Windsurf]] / [[Cursor]] / [[Cline]] / [[Copilot]]。

#### AI Models: The Landscape for Code Generation（p39）

- AI 编码格局剧变：多个强大模型争夺开发者注意力，包括 [[Claude]]、[[Gemini]]、OpenAI 家族。曾经可能由单一模型主导，如今生态提供丰富选择，各有独特优势、适合不同编码场景（p39）。
- 核心态度：**不要找「唯一最佳」模型**，而是把模型与具体任务匹配（p39-40）。

##### Understanding Model Categories（p39）

| 类别 | 定位 | 优势 / 代价 |
|---|---|---|
| Speed optimized 速度优化 | 优先快速响应，适合实时补全与快速迭代 | 低延迟；复杂任务上精度略降 |
| Deep reasoning 深度推理 | 花更多时间「想透」问题 | 擅长复杂调试、架构决策、多步问题求解；能逐步拆解复杂 bug |
| Multimodal powerhouses 多模态 | 除代码与文本外还能处理图像、图表甚至视频 | 适合理解可视化文档、处理 UI/UX 元素 |
| Open source alternatives 开源替代 | [[DeepSeek]] 突出：无需付费或注册即可提供与闭源模型相当的能力 | 可能缺少图像生成、网页浏览等功能 |

> [!info] 建议复习原书图表：第 39 页 - 模型四分类对照表（原文为分类列表，语料无图表）
> 核心结论：分类维度是「速度 ↔ 深度」与「是否多模态/开源」；没有全能冠军，只有**任务—模型匹配**。

##### Choosing the Right Model for Your Task（p39）

任务→模型映射（p39-40）：

| 任务 | 应选模型类型 |
|---|---|
| 快速原型、通用编码 | 速度优化 + 广泛语言支持 |
| 复杂调试、系统设计 | 深度推理模型（能有条不紊追踪逻辑） |
| 大型代码库 | 拥有**广泛 [[上下文窗口]]** 的模型（保持项目级感知） |
| 预算敏感团队 | 开源模型（无订阅成本） |

- 许多工具现在支持多模型（OpenAI、Claude、Gemini 变体及专有模型），允许按任务随时切换（p40）。

##### Practical Tips for Any Model（p40）

1. **提供丰富上下文**：不要只说「a payment processing function」，而要给出数据模型、既有代码模式、错误处理方式与具体要求。上下文越丰富，输出越贴合你的代码库（参见 [[上下文工程]]）。
2. **让模型自我批评**：多数现代编码模型擅长审查自己的输出。拿到生成代码后，要求它检查潜在问题、建议改进或解释推理过程——这种 self-critique 常能抓到细微 bug 或优化点（参见 [[Self-Critique]]）。
3. **利用对话上下文**：先要一个基础实现，再通过后续请求逐步精炼；这种迭代方式常优于一开始就试图指定一切。
4. **摸清每个模型的脾气**：有的解释冗长、有的简洁；有的默认用新语法、有的偏保守。了解这些倾向有助于写出更好的 prompt。

> [!note] 与 p29-30 的循环呼应
> 「先基础实现再逐步精炼」与 How It Works 的六步迭代循环是同一件事在模型层面的表述；self-critique 则是把 [[代码审查]] 的一部分提前交给 AI，但**不能替代人的最终审查**。

#### Major Models（p40）

- 格局**按月演进**，新模型不断挑战既有领先者；竞争之激烈让开发者获得前所未有的选择权与能力提升（p40）。
- 关键不是挑「完美模型」，而是理解如何发挥手上工具的强项。
- **portfolio approach（组合策略）**：用快速模型做例行任务、强大模型应对复杂挑战、专用模型处理特定领域（如数据库优化或前端开发）。部分 IDE 甚至允许任务中途无缝切换模型（p40-41）。
- 成功来自理解这些选项并 strategic 地把它们应用到开发工作流中（p41）。

> [!info] 建议复习原书图表：第 40–41 页 - 多模型组合策略示意图（原文为叙述，语料无图表）
> 核心结论：portfolio approach 的本质是**把模型当工具箱而非单选题**；同一项目内按任务粒度切换模型，是后面「Choosing the Right Model for Your Needs」的实操前提。

##### Google Gemini: The Multimodal Coding Powerhouse（p41）

- [[Gemini]] 家族代表 AI 辅助开发的根本转变：**原生多模态**。不同于主要基于文本与代码训练的模型，Gemini 从底层架构就设计为无缝理解文本、代码、图像、视频及其他数据格式（p41）。
- Web 开发价值：开发者可分享设计稿截图，Gemini 生成**pixel-perfect** 且匹配视觉风格的实现；擅长理解图表、图示与 UI 元素；能力不止于图像识别——能推理视觉元素、理解设计模式、在整个项目中保持美学一致性。
- 工作流集成：通过 VSCode、[[Cursor]]、[[Windsurf]] 等编辑器及 [[Cline]]、Code Assist 等插件接入；可创建**自定义命令**处理重复任务、建立**适用于每次代码生成的规则**、在大代码库中维持一致的编码模式。
- 商业门槛：慷慨的免费层面向学生、爱好者与初创公司，企业功能支持复杂组织需求。
- 独特之处：**深度思考与实用速度兼得**——能在简单任务上快速响应、在复杂挑战上扩展推理，按问题自适应；这种灵活性与视觉理解能力使其在**全栈开发**（后端逻辑与前端美学同等重要）中特别有效（p41）。

##### Claude: The Reasoning Virtuoso（p41）

- Anthropic [[Claude]] 的编码辅助以**透明性与深度推理**为中心。Claude 家族（尤其 **Sonnet** 系列）在需要细致分析与逐步求解的复杂软件工程任务上表现突出（p41）。
- 差异化：**能展示思考过程**，开发者可以跟随其推理并在采纳方案前验证逻辑。
- **Artifacts** 功能（p42）：范式转变——不再只在 chat 中给代码，而是创建**专用工作区**，代码可实时查看、编辑与预览。对前端开发、数据可视化以及任何「即时视觉反馈能加速开发」的场景特别强大；可在同一对话中迭代设计、测试功能、精炼实现。
- 基准表现：在真实世界软件工程基准上持续位居前列，任务包括 bug 修复、功能实现、代码重构。优势不止生成代码，更在理解软件项目的**更广上下文**：分析既有代码库、识别模式与反模式、建议架构改进、保持与既有编码风格一致——对 greenfield 与遗留系统维护都有价值（p42）。
- 记忆与上下文管理：在长时间编码会话中积累理解——提取并保留代码库结构、设计决策、项目特定模式等关键信息；随开发推进给出越来越相关、贴合上下文的建议，更像逐渐熟悉项目的团队成员，而非无状态助手（p42）。

##### ChatGPT: The Versatile Coding Companion（p42）

- [[ChatGPT]] 是 AI 编码助手中的「瑞士军刀」：不以专门功能取胜，而以**极高的通用性与广博知识**立足。定位独特——不像其他模型那样集成进 IDE 或提供专门编码环境，而是开发者整个工作日都开在浏览器里的「随时可用的编程顾问」（p42）。
- 对话式界面适合**探索式问题求解与学习**：开发者常用它做 **rubber-duck debugging**（粘贴问题代码，用自然语言梳理思路）；训练广泛，能识别几乎所有常用语言、框架与工具的模式——调试正则、解读晦涩错误信息、探索陌生库的文档都能给出相关洞见。
- 核心优势：**双向翻译**——自然语言描述→可工作代码，以及复杂代码→平实英语解释；因此对文档编写、代码评审、团队知识传递极有价值（p42-43）。
- 能力广度延伸至配置文件、脚本、数据格式与领域特定语言；在跨越不同技术边界、或问题横跨多个领域时尤其有用；长对话中保持上下文，可迭代地精炼复杂问题的解法（p43）。

> [!warning] 厂商式表述的语气（p41-43）
> 三小节大量使用「exceptionally powerful」「consistently ranking among the top」「unmatched versatility」等评价词，但语料**未给出任何基准分数、模型版本号或测试日期**。复习时把它们记成「作者/厂商的定位叙述」，不要当成可复核的排名。模型能力按月变化（p40），具体版本需另查最新资料。

#### Choosing the Right Model for Your Needs（p43）

| 模型家族 | 最适合的场景 | 原文定位 |
|---|---|---|
| Google [[Gemini]] | 视觉上下文与多模态理解关键时，尤其 UI/UX 开发与依据设计规格工作 | 「excels when visual context and multimodal understanding are crucial」 |
| Anthropic [[Claude]] | 需要深度推理、复杂重构、透明的问题求解 | 「shines in scenarios requiring deep reasoning, complex refactoring, and transparent problem-solving」 |
| OpenAI 家族 / [[ChatGPT]] | 学习、调试、跨域挑战 | 「unmatched versatility and broad knowledge」 |

- **典型多模型工作流（p43）**：用 Gemini 把设计稿转成初始实现 → 用 Claude 做复杂架构决策与代码审查 → 用 ChatGPT 做通用问题求解与文档。这种 multimodel approach 通过把每种工具的强项匹配到具体开发挑战来最大化生产力。
- 关键不在于选单个「最佳」选项，而在于理解如何**编排多个 AI 助手**，加速并增强软件开发生命周期的每一面（p43）。
- 生态年轻且快速变化，每隔几个月就有新玩家与新能力；要点是**不必从零造 AI**——现成工具已把意图编程的能力交到你手上（p43）。

> [!info] 建议复习原书图表：第 43 页 - 三模型选型与协作流程表（原文为叙述，语料无图表）
> 核心结论：三者的分工可压缩成「**Gemini 看视觉 → Claude 管深度 → ChatGPT 覆盖广度**」；多模型编排的目的不是比较优劣，而是让每个任务落到最强项上。

#### The Benefits and Limitations of Vibe Coding: A Nuanced View（p44）

- 立场：要认清 AI 辅助开发真正闪光的场景，以及仍会失手、需要大量人工介入的场景；本节给出「sweet spots」与「AI 仍挣扎」两侧（p44）。

##### Ideal Use Cases for Vibe Coding（p44）

**1. Zero-to-one product development（p44）**

- 「zero to one」术语由 Peter Thiel 推广，指从零创造新事物。AI 让你从空白画布以闪电速度走到可用原型（p44）。
- 典型动作：一次 prompting session 同时生成前端、后端、database schema 甚至部署脚本的样板代码；适合初创公司与 hackathon 验证想法。过去数周搭建「scaffolding」的工作压缩到几分钟。
- 大量开发者报告**一个周末借助 AI 结对做出 MVP**——过去独自做可能要一个月。更早拿给用户或利益相关者测试。
- **转折提醒（p44-45）**：MVP 获得 traction、走向生产后必须切换方式——重构快速生成的代码、补上错误处理与全面测试覆盖、建立清晰架构边界。从原型到产品，是从探索自由到工程纪律的自然演化；聪明团队识别这个 inflection point 并相应调整 AI 用法，在保持速度的同时引入可持续增长的护栏。参见 [[零到一]]。

**2. Feature prototyping and CRUD applications（p45）**

- 大量软件工程（尤其业务应用）围绕 CRUD（create, read, update, delete）数据操作——这是 AI 极其擅长的公式化工作，因为见过无数例子。
- 例子：给系统加一个「Inventory」模块（CRUD 屏幕 + API）→ 可产出数据库迁移、ORM 模型、API endpoint、带校验的 UI 表单，基本全栈且很少出错；自定义规则写进 prompt 即得不错的初稿。原本一周的乏味接线变成一下午的 prompting 与测试。
- 内部工具/管理后台本质就是大 CRUD 应用，可几乎完全依赖 AI 生成。
- **工程接管点（p45）**：当 CRUD 涉及复杂业务逻辑、数据校验规则或与既有系统集成时——需要工程纪律处理并发更新、引用完整性、组织既有模式。可先用 vibe coding 生成初始 CRUD 脚手架，再切工程模式实现领域规则：**inventory threshold alerts、multiwarehouse allocation logic、与既有认证授权系统集成**。

**3. Glue code and integration（p45）**

- 集成两个服务/API 通常要读文档、写格式转换代码；AI 模型常在 API 文档与代码示例上训练过，可加速这类工作。
- 原文示例：「show how to call Service A's API from Language B」——大概率给出带正确端点、甚至带认证示例的代码。
- 组合支付网关与订单系统、接入第三方 analytics SDK 等标准集成模式尤其擅长（含边界情况建议）。

**4. Modern framework utilization（p45-46）**

- AI 助手「读遍了」React、Angular、Django、Rails、Node/Express、Flutter 等流行框架的手册，能生成地道的框架代码：带 hooks 与状态管理的 React 组件、带 admin class 与 serializer 的 Django model。
- 好处：不必记住每个细节；对「生成带正确 class 的 HTML/JSX、接好 controller endpoint」这类反复出现的 Web 任务表现尤其好，像随时有框架专家在旁写样板。

**5. Repetitive code generation（p46）**

- 需要大量相似代码（每个 schema 类型一套相似 endpoint/class）时，人做既乏味又易错；AI 喜欢重复结构——给一两个例子就能一致地产出其余部分。
- 原文例子：为 **50 种记录类型**写数据模型类，prompt 一个示例后让 AI 按模式生成全部 50 个，几秒内且大概率无错——省掉一整天单调编码。

**6. When AI-assisted engineering should take precedence（p46-47）**

| 场景 | 为什么必须工程优先 |
|---|---|
| 复杂算法实现 | 复杂数据结构、性能关键算法、新颖计算问题需要对实现每一面精确控制；AI 当「知识渊博的助手」解释方法、审查正确性，人掌架构与优化 |
| Mission-critical 系统 | 金融交易、医疗应用、安全基础设施等不能承受探索性；每行代码都要仔细考量、全面测试、常需合规；失败成本远超快速生成的速度收益 |
| 遗留系统集成 | 数十年老代码库、专有协议、大量技术债；模式匹配常失败，需要深度理解既有约束、谨慎规划集成点、有条不紊重构 |
| 性能优化 | 内存管理、缓存优化、并行处理、延迟降低需要对硬件、OS、算法复杂度的深刻理解；AI 很少产出性能关键路径的最优解，宜当研究助手做基准与方案探索 |

> [!info] 建议复习原书图表：第 44–47 页 - vibe coding 适用场景与工程接管点对照表（原文为分节叙述，语料无图表）
> 核心结论：判断标准不是「任务难不难」，而是「模式是否常见 + 代码是否需长期存活 + 失败代价」；三者任一偏向负面就该切到工程端。

##### Where AI Still Struggles（p47）

**1. Deeply complex systems（p48）**

- 写研究论文里的全新算法、编译器、高并发系统等，涉及错综逻辑与真正的理解乃至创造性跳跃，AI 可能「approximately correct but not exactly correct」，导致大量来回。
- **[[70% 问题]]**：AI 很快带你走完大部分，但最后约 **30%** 的正确性极难攻克（第 3、4 章讨论）。资深开发者的做法是让 AI 生成骨架或 helper functions，核心逻辑自己写。

> [!note] 本段与后续章节的钩子
> 这是第 1 章首次点出「70% 问题」这一全书核心概念（第 3 章 The 70% Problem、第 4 章 Beyond the 70% 展开）。记住定义：**AI 快速覆盖前 70%，最后 30% 的行动/正确性/收尾靠人**。

**2. Low-level optimizations and systems programming（p48）**

- 当前模型主要在高阶语言与抽象上训练；低位操作（bit-twiddling）、为特定微控制器写高度优化的 C、生成向量化 SIMD 指令等，AI 可能不可靠——代码看起来合理，但在硬件层面并非最优甚至不正确。
- 内存管理、实时约束等 AI 没有真实概念（「it doesn't simulate a CPU cache in its head」）。性能关键代码要么彻底测试 AI 建议，要么手写；AI 仍可提供起始模板或解释汇编，但不能盲信。

**3. Unique or niche frameworks（p48）**

- 训练时不存在的新框架/冷门框架，AI 不知道；可能泛化、调用不存在的函数（**hallucinations**）或用过时 API 版本。例：上个月刚发布、含破坏性变更的新版本，AI 会给出旧版代码。
- 应对：回退到文档，甚至**在 prompt 中喂入文档上下文**给它「即时教学」。

**4. Creative UI/UX design（p48-49）**

- 已知模式（标准表单、仪表盘）能生成 UI 代码；但完全没有先例的创新界面，AI 不擅长那种创造性跳跃，可能只是把熟悉的组件拼接起来。人类设计师与前端开发者仍不可或缺——AI 能快速给你「标准长相」的界面，独特的定制感要靠人引导或手调。

**5. Interpreting intent and requirements（p49）**

- 需求隐含或自相矛盾时 AI 会挣扎；除了你明确说的，它没有对最终目标的真正理解。「make it efficient」这种模糊要求（具体指内存还是速度？）会让它猜错重点。
- 与不懂技术的利益相关者澄清意图，人更擅长；AI 也可能误解它不知道的领域特定业务规则，产出「逻辑正确但没解决真正问题」的方案。

**综合案例（p49）**：用 **Rust** 开发新 **3D 图形引擎**（复杂系统 + 系统级性能关键 + 新颖渲染算法）——AI 大概能帮忙搭窗口与基础渲染循环（常见任务）、提供伪代码层面的算法帮助，但定制部分要人按传统方式谨慎编码；若要求把 hot loop 优化成汇编，必须逐条指令验证。

**根本限制（p49）**：AI 缺乏真正的问题解决洞见——本质是**模式匹配**；需要「aha!」顿悟的问题它可能会乱撞，给出「看起来像代码但不解决问题」的东西。人跳出来抽象思考、调用真实经验能救场；一旦有了洞见，再用 AI 快速实现。

**使用原则（p49-50）**：把广度交给 AI（大量代码、样板），把深度留给人（复杂逻辑、架构）；AI 是 booster，但在艰难路段别怕接过方向盘。对安全敏感代码要仔细审查，因为它可能漏掉一两个边界情况。

> [!info] 建议复习原书图表：第 47–49 页 - AI 不擅长的五类场景表（原文为分点叙述，语料无图表）
> 核心结论：五类场景的共同点是「**训练数据中没有可靠先例**」或「**需要对真实世界约束的理解**」；AI 在这两处只能做助手，不能做负责人。参见 [[70% 问题]]。

**收益清单（p50）**

| 收益 | 要点 |
|---|---|
| Faster development cycles | 概念→原型→成品更快；AI 瞬间生成脚手架代码，人把时间花在独特部分 |
| Enhanced prototyping and experimentation | 尝试成本降低（描述即得草稿），可用不同 prompt 原型化多种方案再择优，带来更有创意的解法 |
| Knowledge at your fingertips | LLM 训练语料广博，常「知道」冷门 API 或错误信息解法，提出你没想过的方案 |
| Consistency and standardization | 团队中按统一风格生成代码；若配置了项目 style guide 可确保一致；即便未显式训练，AI 也常产出地道代码，降低 review 成本 |

**局限与权衡清单（p50-52）**

| 局限 | 要点 | 指向章节 |
|---|---|---|
| Variable output quality | 可能看似正确但有细微 bug/低效；因训练数据含大量老代码而选过时做法；不可不假思索接受 | Part II 验证与测试技术 |
| Ambiguity in prompts leads to ambiguity in code | prompt 欠指定则 AI 猜错意图——「sort a list of names」默认按字母序，但你也许想按名字长度；具体性至关重要 | 第 2 章 [[提示工程]] |
| Overreliance and skill atrophy | 类似依赖 GPS 削弱方向感；要把 AI 当学习工具（问「为什么」），并偶尔不用它练习以保住基本功 | — |
| Privacy and security concerns | 云端工具常把（可能是专有的）代码送第三方；可考虑 on-prem 模型或「不存储代码」承诺；还有生成代码与训练数据中 GPL 类许可内容高度相似的风险（已有措施防止逐字长输出） | 第 8 章 |
| Bias in AI output | 可能偏好某些变量名（如到处用 foo/bar）、对用户 locale 做假设；更隐蔽的是偏向「见得更多」的解法而非最优解 | 第 9 章 |
| Human factors and trust | 并非所有人都立即适应；编码有乐趣与艺术性，有人觉得被 AI 削弱；初期的不信任只能靠良好实践与时间克服；团队应给适应期并鼓励经验分享 | — |

> [!warning] 两个易混点（p50-51）
> 1. **「歧义 prompt → 歧义代码」被明确归到第 2 章**，再次印证 p28 的「Chapter 3」是笔误。
> 2. **许可风险被作者自己定性为「unlikely」**——原文说已有措施防止 verbatim 长输出。不要把它夸张成「AI 生成代码必然污染 GPL」，但也不能因此跳过审查。

> [!info] 建议复习原书图表：第 50–52 页 - 收益/局限总表（原文为两组分点列表，语料无图表）
> 核心结论：收益大多是**速度与广度**层面，局限大多是**正确性与责任**层面；两者不对称——收益可以立即兑现，风险需要长期纪律来对冲。

#### Summary and Next Steps（p52）

- 向意图编程的 vibe shift 有巨大潜力：让开发更快、更易及、在许多方面更愉悦；但兑现潜力需要理解新动态——**如何有效与 AI 沟通、如何验证其输出、如何负责地把它集成进开发流程**（p52）。
- 作者观点（源于亲身使用与观察多个项目）：AI 的最佳用途在于把**创造性的「vibe」与扎实的工程卫生**结合起来。鼓励 AI 带来的狂野想法与快速草稿——这是新的超能力；但要用软件工程几十年积累的智慧来引导它们：规划、测试、理解你所构建之物的重要性。
- 结论：达到这种平衡就得到两全其美——软件构建得更快、可能更有想象力，同时**可信任、可维护、可自信地成长**。在 AI 时代提升技艺的方式，不是选择 vibe 而不要工程、或反过来，而是**掌握两者之间的整条光谱**（p52）。
- 下一章（p52）：第 2 章探讨**提示词的艺术**与和 AI 协作；带着本章基础概念，进入新编程时代的实践面，为后续章节的动手示例与更深提示技巧铺路。

> [!tip] 复习落点
> 第 1 章的产出是一张「判断地图」：光谱两端 → 意图/提示/上下文 → 模型与工具 → 适用与不适用场景 → 70% 问题伏笔。复习时优先能**口头复述这张地图**，其次才是工具名与具体数字；工具会过时，判断框架不会。

#### 复习检查清单：第1章

- [ ] 1. 用一句话定义 vibe coding，并说出「prompt-first」与「exploratory」分别指什么（p17）。
- [ ] 2. Karpathy  coined 该词时说的「fully give in to the vibes」对应什么开发者行为（p17）？
- [ ] 3. [[Vibe Coding]] 与 [[AI-Assisted Engineering]] 在目标、受众、期望三个维度上分别有何差异（p23-25）？
- [ ] 4. 为什么 vibe coding 是「即兴爵士」而 AI-assisted engineering 是「古典作曲」？这个比喻对应的实质变量是什么（p24）？
- [ ] 5. 什么是在大框架内「microdose」式使用 vibe prompting？举出原文的例子（p24）。
- [ ] 6. 「Treat the AI as your intern, not your replacement」如何落到具体的审查要求上（p23-24）？
- [ ] 7. 「高速探索车 vs 轨道上的列车」两个比喻分别对应哪一端？选择的关键变量是什么（p25）？
- [ ] 8. 为什么作者说经验增长会让开发者从「prompt artists」变成「orchestra conductors」（p25-26）？
- [ ] 9. 促成 vibe coding 的三股汇流趋势是什么？Karpathy 说 LLMs「are getting too good」指什么（p19）？
- [ ] 10. 原文给出的生产力数字有哪些？请区分「体验性主张」与「调查数据」（p19-20、p30）。
- [ ] 11. Replit AI 案例中，播客字数统计 Web app 从想法到部署经历了哪些步骤？耗时多少（p20）？
- [ ] 12. 为什么说 vibe coding 可能产生「built on sand」「house of cards」的代码？登录系统例子暴露了什么风险（p20）？
- [ ] 13. plan-first 的「打底」可以正式到什么程度、简单到什么程度（p22）？
- [ ] 14. 默写原文 React dashboard 规格示例，并指出它包含了哪四类约束（职责、过滤、数据来源、样式）（p22）。
- [ ] 15. AI 生成完整 mini-app 后，有经验的开发者的四步处理流程是什么（p23）？
- [ ] 16. 什么是「programming with intent」？它和「给逐步路线指引」的类比如何对应（p27）？
- [ ] 17. 原文 CSV 提取邮箱的 prompt 是什么？它体现了 prompt 作为「描述而非指令」的哪一点（p27）？
- [ ] 18. LLM 从 prompt 到代码的四个环节是什么？为什么说模型「doesn't think in the conventional sense」（p28-29）？
- [ ] 19. 完整复述计算月供函数的六步迭代循环，并指出第 3、4 步为什么关键（p29-30）。
- [ ] 20. 文中「55% time reduction」来自什么工具？作者是否给出研究出处（p30）？
- [ ] 21. AI 让开发者保持「in the flow」的心理机制是什么（p31）？
- [ ] 22. 为什么上下文窗口大小是 vibe coding 的关键因素？文中给出的 token 数量级是多少（p32）？
- [ ] 23. VSCode + [[Copilot]] 的三种交互模式分别是什么？ghost text 与 sparkle icon 各怎么用（p33-34）？
- [ ] 24. [[MCP]] 是什么？GitHub MCP server 的例子展示了什么能力（p33）？
- [ ] 25. [[Cline]] 相对 Copilot 的理念差异是什么？它处理高层请求时的五个动作是什么（p34）？
- [ ] 26. [[Cursor]] 为什么被称为「It's ChatGPT that knows your codebase」？免费版与 Pro 版在应用改动上有何差异（p35-36）？
- [ ] 27. [[Windsurf]] 的 RAG 机制解决什么问题？Cascade 视图的快捷键是什么？Write mode 与 Cursor 的策略有何不同（p37-38）？
- [ ] 28. 模型的四个分类是什么？各自适合什么任务（p39）？
- [ ] 29. 「portfolio approach」指什么？典型的多模型工作流如何安排 Gemini / Claude / ChatGPT 的分工（p40、p43）？
- [ ] 30. [[Gemini]]、[[Claude]]、[[ChatGPT]] 各自最核心的定位差异是什么（p41-43）？
- [ ] 31. vibe coding 的五个理想使用场景是什么？CRUD 场景下何时必须切到工程模式（p44-46）？
- [ ] 32. 什么是「zero to one」？MVP 走向生产时必须补上哪三件事（p44-45）？
- [ ] 33. [[70% 问题]] 指什么？为什么最后 30% 最难（p48）？
- [ ] 34. AI 仍不擅长的五类场景是什么？请各举一个原文例子（p48-49）。
- [ ] 35. 为什么说 AI「缺乏真正的问题解决洞见」？综合案例（Rust 3D 引擎）说明了什么（p49）？
- [ ] 36. 本章结尾说「掌握两者之间的整条光谱」——结合你的实际工作，写出一个你会从 vibe 切到 engineering 的具体触发条件（p52）。

### 第 2 章 The Art of the Prompt: Communicating Effectively with AI（p53）

> [!abstract] 本章主线
> 一句话定调：**In vibe coding, prompts are the new source code**（p53）。你向 AI 传达意图的方式，直接决定它生成代码的质量。本章沿三段推进——① **基础**：为什么提示词重要（你是在"通过 AI 编程"，提示词相当于高级语言，AI 是解释器）；② **方法**：具体性/清晰度原则、迭代反馈循环、八种提示技巧工具箱；③ **边界**：技巧组合、模型局限、stateful vs one-shot、七类[[提示词反模式]]。终点是把提示词当成一门需要刻意练习的"指令语言"（p77）。参见 [[提示工程]]、[[Vibe Coding]]。

> [!info] 页码口径与语料完整性（阅读前先看清）
> 语料按 **PDF 页码**切分；本段 PDF 第 53–77 页对应书内印刷页码 39–63（偏移 14）。本笔记**一律用 PDF 页码 pXX**。PDF 第 78 页在语料中只有一个页码标记、无任何正文，故本章实际正文止于 **p77**——不要误以为漏读了一页。

- 开篇断言（p53）：「In vibe coding, prompts are the new source code.」写提示词既是 art 也是 science，通常称为 **prompt engineering**（[[提示工程]]）。
- 章节路线（p53）：先讲 fundamentals（为什么重要），再给出从简单到高级的 prompting techniques 工具箱，最后落到 craft effective prompts 与 **iteratively refine**（Figure 2-1）——目标是与 AI 更高效、更准确地共创。
- 本章与第 1 章的接口（p52→p53）：第 1 章已把「歧义 prompt → 歧义代码」列为局限并指向第 2 章；本章就是兑现这个指针。
- 复习落点：本章的核心不是背八个技巧的名字，而是形成**判断力**——什么任务用哪种技巧、什么时候该停下手改 prompt 而不是改代码。

> [!info] 建议复习原书图表：第 54 页 - 图 2-1（chatbot 辅助编码的对话示意；语料仅含图注，插图未随文本提取）
> 核心结论：开发者给出 instructions/questions（prompts），AI 回以 code/answers，两者构成**对话**；「well-crafted prompts」是准确、有用代码生成的前提。本章所有技巧都在优化这条对话链路，而不是替代它。

![[Pasted image 20261203003610.png|423]]
#### Prompt Engineering Fundamentals（p54）

- 定义（p54）：如果把 vibe coding 看作你与 AI 模型的一场对话，那么 **prompt engineering 就是"说 AI 的语言以获得最佳结果"的技能**。精心构造的 prompt 可以决定结果是 "irrelevant or buggy code suggestion" 还是 "perfect solution"。
- 三件事：如何**有效引导** AI、如何**提供上下文**、当第一个答案不太对时如何**与 AI 迭代**。

**核心类比：prompt 是"高级语言"，AI 是解释器/编译器（p54-55）**

| 环节 | 传统编程 | 通过 AI 编程（vibe coding） |
|---|---|---|
| 你写的东西 | 源代码（函数、算法） | 自然语言描述的需求（"you might write a paragraph instead of a function"） |
| 转换者 | compiler | AI interpreter，把 prompt 翻译成实际代码 |
| 质量瓶颈 | 「compiler’s output is only as good as the source code fed to it」 | 「an AI’s output is only as good as the prompt」 |
| 你的思考重点 | 算法与写法 | **如何把需求准确地传达给 AI**，但仍须 precise 且 logical |

> [!note] 为什么 prompt 如此重要（p55）
> 1. **LLM 不是读心术者**：「not mind readers」，只响应你给的输入；歧义/措辞差的 prompt → 无关或错误代码，清晰的 prompt 可能一次命中。
> 2. **角色切换**：传统编码花时间想算法、写代码；vibe coding 花时间想"怎么表达需求"——这是「what 'writing code' means」的迁移，不是要求降低。
> 3. **可复现与面向未来**：一个可靠产出好代码的 prompt 会变成**有价值的知识**（近乎 snippet/template），可保存、复用；团队间可像分享 coding best practices 一样分享 prompt patterns。
> 4. **新能力的杠杆**：模型越集成，越支持把大量指令或整份参考文档挂进 context；**知道如何组织这份输入**才能用得上这种能力（p55）。

**"挑剔的初级开发者"心智模型（p55）**

- 把写 prompt 想成给一个 **very literal and pedantic junior developer** 写文档或 user story：他会**严格照做、且只做文档写的**，知识很多但「no common sense beyond patterns they have seen」。
- 推论：只要你的指令**留有解释空间**，AI 就会按你没预料到的方式填空。因此「learning to communicate with the AI is as crucial as learning a programming language’s syntax used to be」。
- 结论（p55）：「In many ways, prompting is programming」——只不过你用英语（或自然语言）写，AI 再转成代码；清晰、有逻辑、预判边界情况的责任仍在**你**。

> [!warning] "会说话"不等于"会写 prompt"（p55）
> 原文强调自然语言只是**外壳**：你仍需 anticipate edge cases。把 prompt 当聊天随口说，正是后面「The vague prompt」反模式（p74）的根源。

> [!info] 建议复习原书图表：第 54–55 页 - "编译器类比 + 挑剔的初级开发者"心智模型（原文为叙述，语料无图表）
> 核心结论：AI 没有"言外之意"通道，prompt 的质量上限就是输出的质量上限；把 prompt 当**规格说明书**写，而不是当聊天写。

#### Specificity and Clarity: Writing Prompts That Deliver（p55）

- 黄金法则（p55，原文说"将在第 3 章完整展开"）：**be specific and clear about what you want**。AI 除你给出的文字外并不真正理解你的目标。
- 典型错误：给出「Make a website」这种高层 prompt 然后期待魔法；AI 更喜欢 concrete details。
- 总原则（p56）：**Always assume it knows nothing about your project beyond what you provide**——写明编程语言、框架、库、涉及的具体函数/片段；有报错就给**确切错误信息**并说明代码本应做什么。任何含糊与解释空间都会导致非预期输出。

**正例：把「Write a sorting function」改写成规格（p56）**

```text
Write a Python function sort_by_lastname(customers) that takes a list of customer
records (each with a first_name and last_name field) and returns a list sorted by
last_name alphabetically. Include a brief docstring and handle the case of missing last
names by treating them as empty strings.
```

- 这条 prompt 一次性钉死了六个维度（p56）：语言（Python）｜函数名与用途｜输入结构（每条记录含 `first_name`/`last_name`）｜排序键（`last_name` 字母序）｜附加要求（docstring）｜边界情况（缺失姓按空字符串处理）。
- 心法（p56）：「think like a spec writer」——你指定得越精确，AI 要猜的越少，需要的返工越少。

**具体化的五条策略（p56）**

| 策略 | 原文做法与示例 |
|---|---|
| Mention the language or environment | 「Write a JavaScript function...」而非只说「Write a function...」；特定框架/版本要写明：「Using React Hooks...」「in Python 3...」 |
| Define the scope of the output | 只要一个函数？整份文件/模块？要不要测试？「Provide only the function implementation」与「Provide a complete runnable script」会得到不同回答 |
| Include requirements and constraints | 登录例子里写明密码长度与尝试次数上限；性能/算法要求直说：「using O(n) time and O(1) space」「using a binary search approach」 |
| Avoid ambiguous references | 不用无先行词的 `it`：「Process it and return the result」→「Process the array and return the resulting array」 |
| Name your desired output format | 「Give only the code, no explanation」或「Provide code and a brief comment for each step」 |

**三类"不要"（p57）**

| 反做法 | 为什么错 / 正确做法 |
|---|---|
| Don't write a whole novel | 冗长且夹带无关信息的 prompt 会迷惑模型、让它关注错东西；要 concise but complete。编码场景下通常**不必**铺垫「You are a world-class programmer...」——会增加噪声（一般 ChatGPT 用法里有人这么做，但编码任务常无必要） |
| Don't assume the AI will fill in details by itself correctly | 重要事项（thread safety、特殊字符处理等）必须**明说**；没提就假定 AI 不会处理 |
| Avoid open-ended "creative" prompts when you need deterministic outputs | 「Write some code to analyze data」会让 AI 猜；改成「Calculate the average and standard deviation of a list of numbers.」 |

- 自检问题（p57）：「If you find yourself having to correct the AI multiple times, ask: could my initial prompt have been clearer?」——若 AI 的答案总需大量修正，先怀疑 prompt 欠指定，而不是先怀疑模型。

> [!warning] 具体性 ≠ 啰嗦（p56-57）
> 原文同时要求「concise but complete」与「include relevant details」：删掉的是**无关背景与套话**（如世界级程序员前缀），保留的是**语言、范围、约束、格式、边界情况**。二者冲突时，以"能否只适用于你的场景"为判据（见 p74）。

> [!info] 建议复习原书图表：第 56–57 页 - 具体化五策略与三类"不要"对照表（原文为分点列表，语料无图表）
> 核心结论：好 prompt 的密度来自**约束的数量与精确度**，不是字数；把「spec writer」的五类槽位填满，同时把噪声清空。

#### Iterative Refinement: The Feedback Loop with the AI（p57）

- 前提（p57）：即便 prompt 清晰，第一次也未必拿到完美答案；把交互当**对话/迭代开发过程**，即第 1 章提过的 feedback loop。
- 操作闭环（p57）：AI 给出代码 → **critically review**（像审人写的代码一样：是否满足需求？缺什么、错在哪？）→ 给反馈或改写 prompt → 再拿输出。对话式 AI 里直接继续对话，编辑器里再写一条 comment 让 AI 响应。
- 术语（p57）：「you are training it on the fly for your specific problem」——通过反馈把它往目标方向 steer。

**反馈循环的完整形态（p57，对应图 2-2）**

```text
Prompt → AI output → Review → Refine prompt → AI output → ... until satisfied
```

> [!note] 迭代的关键约束（p57）
> **每一轮的改动要小**（"Keeping each iteration's changes small is useful"）：一次性大改 prompt，可能丢掉上一轮输出中好的部分。

> [!info] 建议复习原书图表：第 58 页 - 图 2-2 Advanced prompt engineering loop（语料仅含图注，插图未随文本提取）
> 核心结论：提示工程是**带反馈的循环**而非一次性下单；闭环里最容易被跳过、也最不该跳过的是 "Review" 环节——审查缺位时，后续所有 refine 都建立在错误输出上。

![[Pasted image 20261203003946.png|407]]

**四种典型 refinements（p58-59）**

| 场景 | 原文 prompt / 做法 |
|---|---|
| 补全边界情况 | 先「Write a function that takes a list of integers and returns their sum.」→ AI 没处理空列表 → 回复「That looks good. However, please modify it to return 0 if the list is empty.」；AI 已有上文代码的 context，无需从零写 |
| inline assistant 里的微调 | 直接改代码，或写注释「# TODO: handle empty list」看 AI 是否给出修复 |
| 补信息重问（reprompting） | 「Sort a list of names」得到区分大小写的排序 → 改成「Sort a list of names case-insensitively.」或「The previous code sorts case-sensitively. Modify it to be case-insensitive.」 |
| 用具体输入纠正 | 「If input is [], it should return 0, but now it errors.」——LLM thrives on examples and corrections，一个反例即可让它纳入考虑 |

**调试型 prompt：让 AI 把执行过程"说出来"（p58-59）**

- 逻辑 bug（不抛错但结果错）时，让 AI 逐行走查：

```text
Walk through this function line by line and track the value of total at each step. It's not
accumulating correctly—where does the logic go wrong?
```

- 这是「rubber duck」debugging prompt：本质是让 AI 模拟人用 print/debugger 做的调试过程。它 often reveal **变量未重置、条件逻辑错误**这类细微问题，因为 AI 会把每一步状态写清楚。参见 [[Rubber Duck 调试]]。
- 缩小范围（zoom in）：「Explain what the filter call is doing here and if it might be excluding more items than it should.」——**解释的过程本身就会暴露 bug**。
- 解释后直接要结果：「What might be causing this issue, and how can I fix it?」→ 让 AI 既诊断又给方案；若回答不清楚，追问「That explanation makes sense. Can you show me how to fix the code? Please provide the corrected code.」
- 反向校验：「Can you explain why that change solves the problem?」——既学到下次怎么避坑，也**复核 AI 的推理是否站得住**（p59）。

**chat 与 inline 工具的差异（p59）**

| 维度 | Chat 设置 | Inline 工具（VSCode Copilot / Cursor，无 chat） |
|---|---|---|
| 上下文 | 有 conversation history，可直接输出修改后的代码 | 要在代码上方写注释，例如「// BUG: returns NaN, fix this function and see how it autocompletes」 |
| 解释充分度 | 「the interactive chat yields more thorough explanations」 | 偏补全，解释较少 |
| 适用 | 复杂调试、需要追问"为什么" | 局部、快速的小修 |

> [!tip] 反馈也要具体（p59-60）
> 不要说「No, that's wrong」，要说「This code doesn't handle negative numbers correctly. It should treat them as 0 in the sum.」。**耐心且具体的反馈**与**清晰的初始 prompt**同等重要。有时两次来回比把每个细节塞进一个 prompt 更有效——「Use that to your advantage」。

> [!warning] 何时该推翻重来（p60）
> 如果 AI 完全误解、明显跑偏，「sometimes resetting or rephrasing is easier than trying to salvage a very incorrect attempt」——**从头澄清 prompt** 比在错误轨道上修补更划算。判断权在你。

- 副产品（p60）：迭代过程会让你看清 AI **如何解释**你的 prompt（例：它把 "login system" 理解成整套 UI → 下次写明 backend only），这些观察反过来提升你未来写 prompt 的水平。
- 总结比喻（p60）：AI 输出错了，「the 'bug' might be in your prompt」；把与 AI 的对话当成一场 debugging session，每次来回都在定位并修复问题。

> [!info] 建议复习原书图表：第 57–60 页 - 反馈循环的四类 refine 路径与 chat/inline 对照（原文为示例叙述，语料无图表）
> 核心结论：refine 的主语是**你**，AI 负责按反馈改写；小步快跑 + 明确"错在哪" + 必要时清空上下文重来，是这个循环的三条纪律。

#### Comparing Two Prompts（p60）

- 场景（p60）：一个 Node.js 函数要把 user 对象数组转成按 ID 索引的 lookup map，但抛错。故意埋的 bug 是循环上界用了 `i <= users.length`（应为 `<`），最后一次迭代 `users[i]` 为 `undefined`，访问 `user.id` 触发运行时错误。

```javascript
// Buggy function: converts array of users to a map by ID
function mapUsersById(users) {
  const userMap = {};
  for (let i = 0; i <= users.length; i++) {  
    // Note: using <= will go out of bounds on the last iteration
    const user = users[i];
    userMap[user.id] = user;
  }
  return userMap;
}
// Example usage:
const result = mapUsersById([{ id: 1, name: "Alice" }]);
```

- 预期行为（p60）：遍历数组，构建以 `user.id` 为 key 的对象。对照图 2-3 展示两种 prompt 的冲击（p61）。

> [!info] 建议复习原书图表：第 61 页 - 图 2-3 Prompt quality impact comparison（语料仅含图注，插图未随文本提取）
> 核心结论：图注直接给出结论——「vague prompts produce generic or incorrect code, while specific, well-structured prompts generate accurate, contextually appropriate solutions」；同一个 bug、同一个模型，差别只在 prompt。

##### Poor prompt（p61）

```text
Why isn’t my mapUsersById function working?
```

> [!note] AI 的回答（simulated，p61）
> 「It's hard to say without more information. Are you sure the function is being called with a proper array of users? Perhaps the issue is that users is empty or not an array, causing the loop not to execute properly. It could also be that there's an error when setting the property on userMap. Make sure that each user has an id property. If users is undefined or null, that would also cause it to not work.」

- 诊断（p61）：prompt 除了函数名什么都没给 → AI 只能猜通用原因（"数组为空/不是数组"、"确保每个 user 有 id"），**没有定位真正的 bug**。
- 本质（p61）：欠指定 → 模型只能 regurgitate 常见调试建议；相当于 AI 版的「Have you tried turning it off and on again?」。这类回答对开发者几乎无用，因为它没碰到真正的错误。

##### Improved prompt（p62）

```text
I have a JavaScript function mapUsersById that should convert an array of user objects
into a map (object) keyed by user ID. However, it throws an error when I run it. For
example, when I pass [ {id: 1, name: "Alice"} ], I get TypeError: Cannot read
property 'id' of undefined. Here is the function code:
function mapUsersById(users) {
  const userMap = {};
  for (let i = 0; i <= users.length; i++) {  
    const user = users[i];
    userMap[user.id] = user;
  }
  return userMap;
}
It should return { "1": {id: 1, name: "Alice"} }. What is the bug and how can I
fix it?
```

> [!note] AI 的回答（simulated，p62）
> 「The error Cannot read property 'id' of undefined suggests that at some point, user is undefined, and then you try to access user.id. Looking at your loop, the issue is with the loop bounds. You are using i <= users.length. If users.length is 1 …, the loop runs with i = 0 and i = 1. When i is 1, users[1] is undefined … Thus user becomes undefined on that iteration, and user.id throws a TypeError. The fix is to change the loop condition to i < users.length …」

```javascript
for (let i = 0; i < users.length; i++) {
  const user = users[i];
  userMap[user.id] = user;
}
```

**逐条差异对照（p61-62）——这是本节最该背下来的表**

| 维度 | Poor prompt（p61） | Improved prompt（p62） | 造成的结果差异 |
|---|---|---|---|
| 语言/环境 | 未提 | 明确 "JavaScript" | 不需模型猜语法生态 |
| 函数用途 | 只有函数名 `mapUsersById`，无语义 | 说明「把 user 对象数组转成按 user ID 为键的 map（object）」 | 模型知道"正确"长什么样 |
| 输入样例 | 无 | `[ {id: 1, name: "Alice"} ]` | 有具体对象可推演索引 |
| 错误信息 | 无，只说 "not working" | 原样给出 `TypeError: Cannot read property 'id' of undefined` | **错误信息成为定位循环边界的线索** |
| 代码 | 未贴 | 贴出完整函数体（`<=` 的 bug 直接可见） | 从"猜场景"变成"读代码" |
| 期望输出 | 无 | `{ "1": {id: 1, name: "Alice"} }` | 有可验证的目标态 |
| 提问方式 | "Why isn't … working?"（开放式、无指向） | "What is the bug and how can I fix it?"（要诊断 + 要修复） | 输出从泛泛建议变为定位 + 修复代码 + 确认结果 |
| AI 回答性质 | 通用调试清单，列出数组为空、缺 id 等猜测 | 直接指出 `i <= users.length`、解释 `users[1] === undefined`、给出 `i < users.length`、确认预期输出 | 从"无关"变为"spot-on" |

- 成功要素（p62 原文归纳）：specified the language (JavaScript)｜described the function’s purpose｜included the **exact error message** and a **sample input**｜provided the code snippet in question。
- 更深的机制（p62-63）：AI 把错误信息当线索，聚焦到循环边界——「effectively simulating how a human debugger would think: 'Where could undefined come from? Likely from the loop indexing.'」这说明**目标明确的 prompt 能触发真正的 problem solving**，而不是复述常识。

> [!warning] 两段回答都是 "simulated"（p61-62）
> 原文明确标注 AI 的响应是**模拟示例**，不是某次真实运行记录；不要把它当作模型能力的实证数据。这里要学的是 prompt 的结构差异，不是逐字背诵 AI 的措辞。

> [!info] 建议复习原书图表：第 60–62 页 - 同一 bug 的 poor/improved prompt 全量对照（原文含代码块与模拟回答，语料无独立图表）
> 核心结论：improved prompt 的全部增量就是**语言 + 用途 + 确切报错 + 输入样例 + 代码 + 期望输出 + 明确提问**七项；把它们做成写 prompt 时的固定检查表。

#### Prompting Techniques: A Toolbox for Effective Communication（p63）

- 定位（p63）：当一条直白指令不够用、或你想以特定方式引导 AI 时，技巧就是可复用的 **patterns or recipes**。
- 能力面：用普通英语下指令、给示例、让它解释或结构化输出、把它设入不同 mindset/role——都在扩大你对输出的控制面。
- 关键原则（p63）：**技巧之间不互斥**；复杂任务上往往**组合使用**多种技巧效果最好。
- 原文语气提示框 **A Note on Style**（p63）：语气要适配模型；许多模型对礼貌/中性的指令响应良好；**不必**用古奥或过度正式的措辞，「Please do X」「Let's do Y」这种直接而礼貌就够；CoT 里流行的触发语是「Let's think step-by-step.」，GPT-4 等模型会把它识别为"展示推理"的线索。

**八种技巧速查（按原文顺序，p63-72）**

| 技巧 | 一句话机制 | 原文典型触发语 |
|---|---|---|
| [[零样本提示]] Zero-Shot | 零示例，直接下指令 | 「Write a Python function that checks if a number is prime.」 |
| [[少样本学习]] One-Shot / Few-Shot | 给 1 个或 2–5 个输入→输出样例，让模型照格式推 | 「Example … Instruction: … Pseudocode:」 |
| [[思维链]] Chain-of-Thought | 要求先推理/分步再给答案 | 「Let's think step-by-step.」 |
| [[角色提示]] Role Prompting | 赋予身份以改变风格、深度、视角 | 「You are a Python instructor.」 |
| [[上下文提示]] Contextual Prompting | 补进模型不知道的事实/定义/规格/约束 | 「Given the class below, implement the function X.」 |
| [[元提示]] Metaprompting | 规定**输出本身**的格式与行为 | 「Format the output as JSON.」 |
| [[自一致性]] Self-Consistency | 多次采样，取共识/最优 | 「Give two different solutions to this problem.」 |
| [[ReAct]] Reason + Act | 推理之外再调用工具/执行动作并回灌结果 | 「First write a test for this function, run it, then adjust the code accordingly.」 |

> [!info] 建议复习原书图表：第 63–72 页 - 八种提示技巧工具箱总表（原文为八个小节，语料无独立图表）
> 核心结论：八种技巧分别作用在**示例数量、推理过程、身份设定、上下文事实、输出格式、采样次数、外部动作**七个不同的控制旋钮上；因此它们可叠加，不是互斥选项。

##### Zero-Shot Prompting（p63）

- 定义（p63）：**在指令之外不提供任何示例或额外引导**地让模型做事，即"从零个例子"解题。
- 何时用：最常见场景——用自然语言说出你要什么；任务标准且 prompt 清晰时通常够用。
- 原文示例：

```text
Write a Python function that checks if a number is prime.
```

- 预期：AI 大概给出用循环或 trial division 的质数判断函数。
- Pros（p63）：quick；依赖模型已学知识；现代模型对常见编程任务（质数判断、排序、字符串操作）的 zero-shot 表现"surprisingly good"。
- Cons（p64）：任务**不常见**或输出**格式特定**时，第一次可能不匹配——模型有多种解释方式。
- 实践策略（p64）：简单任务**先试 zero-shot**；结果不对再 refine 或换技巧。参见 [[零样本提示]]。

> [!note] Zero-shot 是默认起点，不是低级技巧
> 原文明确说这是 "the most common scenario"。判断顺序应是：zero-shot → 看输出 → 再决定加示例（few-shot）、加推理（CoT）还是加约束（metaprompting）。

##### One-Shot and Few-Shot Prompting（p64）

- 定义（p64）：**one-shot** = 在 prompt 里给**恰好一个**例子（输入 + 期望输出）；**few-shot** = 给**几个**例子（typically **two to five**），然后让模型对新输入执行任务。
- 心智模型（p64）：「Here's how I solve one instance. Now you do the next one similarly.」
- 何时用：模型可能不知道你要的**格式或风格**，或任务有点不寻常时；给例子可降低歧义。

**One-shot 原文示例：英译 Python-like 伪代码（p64）**

```text
Convert the following English instructions to Python-like pseudocode.
Example instruction: “Calculate the factorial of n”:
Example pseudocode:
function factorial(n):
    if n <= 1:
        return 1
    else:
        return n * factorial(n-1)
Instruction: "Find the largest number in a list"
Pseudocode:
```

- 作用：给了一个 example（factorial）+ 目标格式，模型更可能以同样格式（带 function、按需 if/else 或循环）输出 "largest number" 的伪代码。

**Few-shot 原文示例：英文→SQL（p65）**

```text
Convert The Following English Statements To SQL Queries.
1. "Get All Employees Hired After 2020" → Select * From Employees Where Hire_Date > '2020-01-01';
2. "List Customer Names Who Made A Purchase In The Last Month" → Select Name From Customers Join Purchases On ... Where Purchase_Date > ...;
3. "Count Of Products That Are Out Of Stock" →
```

> [!warning] 语料中的 `\N` 转写异常（p65）
> 语料把该例题转写成「`\N1."Get All Employees ...` `\N2.` `\N3.`」——`\N` 是编号项在文本提取时的转义残留，并非提示词内容；上面代码块已按编号 1/2/3 还原其可见结构，**未改动任何 SQL 与英文文本**。原文还用 `’`（弯引号）表示 `'2020-01-01'`，此处按同一字符含义呈现。

- 作用（p65）：给两条 English-to-SQL 样例后，AI 大概率按模式正确答出第三条；few-shot 也可用于编码——先展示一小段目标风格，再要更多。「like giving it a **minitraining dataset within your prompt**」。
- Pros（p65）：能拿到**非常特定风格**的输出；适合"遵循模式 / 反复套用概念"的任务。
- Cons（p65）：prompt 变长，**消耗 [[上下文窗口]]**；示例很大/很复杂时会"吃掉"大量容量，但通常一两个小例子无妨。
- Tip（p65）：想让模型**严格遵守输出结构**，给一个例子几乎能保证结构匹配，省掉你解析自由格式回复的功夫。

> [!note] Context Window 旁栏（p65，原文方框）
> 定义：**模型在单次交互中能处理的最大文本量（以 token 计）**，**同时包含输入 prompt 与生成的回复**。达到阈值后无法再处理更多信息。构造 prompt 时，指令、示例、数据以及留给回答的空间**全部**要塞进这个固定容量。=> few-shot 的成本不是抽象的"字多"，而是实打实地挤占回复空间。

> [!info] 建议复习原书图表：第 64–65 页 - one-shot factorial 伪代码与 few-shot English→SQL 示例（原文为代码块，语料无图表）
> 核心结论：示例的作用不是"教知识"，而是**锁定映射关系和格式**；当任务只有一个正确答案但格式特殊时，一个例子就足以把自由度压下来。

##### Chain-of-Thought Prompting（p65）

- 定义（p65）：要求模型 **think step-by-step 或在给最终答案前展示推理**，即把问题拆开。又称 [[思维链]]（CoT）。
- 何时用：涉及推理与多步计算的复杂问题；怀疑模型直接跳答案会出错时；希望输出中带解释时。

**三个原文示例（p66）**

```text
Solve 12 choose 4 step-by-step.
```
→ 模型可能列出：`12 choose 4 = 12!/(4!*8!) = ... = 495`

```text
Explain step-by-step how to merge two sorted lists, then provide the Python code.
```
→ 先outline「We will use two pointers starting at the heads of each list, compare the elements, append the smaller to a result list, and move that pointer, and so on…」，再给代码；这保证它**先结构化解法再编码**。

```text
Walk through the logic to determine if the number 19 is prime, then give the result.
```
→ 列出被各质数整除的检查，最后得出「19 is prime.」

> [!note] Combinatorial Math 旁栏（p66，原文方框）
> 组合数学处理按规则**计数、排列、选取**对象：排列（permutations）**顺序有关**，组合（combinations）**顺序无关**；记号「n choose k」写作 `C(n,k)` 或 `nCk`，公式 $$C(n,k)=\frac{n!}{k!(n-k)!}$$。例：`12 choose 4 = 12!/(4!·8!) = 495`。

- Pros（p66）：提高需要推理任务的正确性；原文说有研究证据表明让模型「think out loud」在数学与逻辑任务上结果更好；还能让你看清模型过程，便于建立信任或学习。
- Cons（p67）：输出更长（最终代码里未必想要）；典型 code completion 界面不区分推理与代码；因此更常用于 Q&A/chat。折中做法：**让模型把推理作为代码注释写进去**，拿到注释详尽的代码。
- 与其他技巧叠加（p72-73）：few-shot 的例子里可演示 CoT；也可与角色组合：「As a senior engineer, think step-by-step through the problem, then give the code.」

> [!info] 建议复习原书图表：第 65–67 页 - CoT 三条示例路径（数学 / 算法 / 判定，语料无图表）
> 核心结论：CoT 的收益来自**把一次性跳跃拆成可检查的中间状态**；中间状态既提高正确率，也给你审查的抓手——代价是长度与界面适配。

##### Role Prompting（p67）

- 定义（p67）：让 AI **假设某种身份或角色**，从而影响它的回答方式。
- 何时用：想影响回答的**风格、细节深度或视角**。专家角色→更高级的解法/更多解释；新手角色→解释更基础的概念。
- 原文三条示例（p67）：

```text
• You are a Python instructor. Explain the following code and then modify it to be more Pythonic.
• Act as a security analyst. Here's some code. Identify any security vulnerabilities.
• Pretend you are a linter that checks code for style issues.
```

- 作用机制（p67）：security analyst 角色会让它关注**本来可能不提**的东西——data validation、安全编码实践、潜在漏洞；instructor 角色会让解释更清晰、不假设前置知识。
- 编码场景示例（p67）：「You are an expert C++ programmer well-versed in optimization, instructing a junior developer.」→ 结果更可能用高级 C++ 特性、解释为何这么选，兼顾技术深度与教学清晰度。
- Pros（p67）：steer 语气与深度；可定制复杂度/详尽度——要极简就让它当 novice（可能避开复杂技巧），要极致优化就让它当 performance guru。
- Cons（p67-68）：模型有时**过度入戏**（"instructor" 可能解释你已经懂的东西）；部分 AI 安全系统对某些角色描述更敏感——尤其暗示**欺骗、冒充权威、潜在有害活动**的角色；而 "data analyst"、"software engineer" 这类直白的技术/专业角色通常没问题。

> [!warning] 与 p57「不必铺垫 You are a world-class programmer」的关系（p57 vs p67）
> 这两处**不是矛盾而是条件不同**：p57 说的是编码任务里用空泛的"世界级程序员"头衔属于噪声；p67 说的是**具体、与任务相关**的角色（security analyst、Python instructor、linter）能改变关注点与深度。判据：角色是否带来了**具体的视角/检查清单**；只是形容词就删掉。参见 [[角色提示]]。

> [!info] 建议复习原书图表：第 67–68 页 - 三种角色示例及其"被激活的关注点"对照（原文为分点列表，语料无图表）
> 核心结论：角色提示的本质是**选择关注维度**（安全 / 教学 / 风格检查），不是给模型戴更响亮的头衔。

##### Contextual Prompting（p68）

- 定义（p68）：在**任务描述之外**给 AI 额外上下文/信息。AI 对你整个项目**没有持久记忆**，除非你在 prompt 里提供（或通过高级 IDE 集成的 context window 提供）。
- 何时用：解题需要模型不知道或可能记错的数据/定义时；或需要与外部信息（API spec、之前的对话片段）保持一致时。

**三类原文示例（p68）**

1. 贴数据结构定义：

```text
Given the class below, implement the function X.
class Node:
    def __init__(self, value, next=None):
        self.value = value
        self.next = next
# Now write a function to count the nodes in a linked list starting at head.
```
→ 有了类定义，AI 更可能正确使用 `Node.value` 与 `Node.next`。

2. 贴 API 文档片段：

```text
Using the requests library, fetch the data from the API. (The API returns JSON with
format: {...})
```
→ 哪怕只是一小段文档里的用法示例，AI 也能模仿。

3. 消歧：「Using the term student to refer to high school students, write a function that…」——先定义术语再写需求。

- Pros（p69）：把 AI **grounding 在你关心的上下文**， supplied facts 减少错误假设；对模型不记得/不知道的特定用例细节尤其有用。
- Cons（p69）：prompt 变长；模型偶尔会**把提供的上下文原样吐回答案**（例如把文档片段的行抄进代码），不过通常能恰当使用。
- Tip（p69）：大上下文（大 schema、大量代码行）时，**摘要关键要素**优于逐字全塞——既守住 context 限制，又保留最相关信息；内容小则直接贴原文。
- 同时可写**约束**（p69），它们像 guardrails：性能「Optimize for O(n log n) or better」｜兼容性「Must run on Python 3.8」｜库选择「Use standard library only, no external dependencies」。参见 [[上下文提示]]。

> [!info] 建议复习原书图表：第 68–69 页 - contextual prompting 的"贴定义/贴文档/消歧/加约束"四条路径（原文为示例列表，语料无图表）
> 核心结论：上下文提示解决的是**事实缺失与术语歧义**，不是风格问题；大上下文要先摘要再喂，避免把 token 预算浪费在无关细节上。

##### Metaprompting（p69）

- 定义（p69）：给**关于输出本身**的指令，而不只是说解法要做什么——告诉 AI 如何格式化、如何推进解法。
- 何时用：需要特定格式/风格的输出，或想控制 AI **如何处理**问题时。

**原文五条范式（p69）**

| 指令 | 控制的是什么 |
|---|---|
| 「First, explain the approach in two sentences, then provide the code.」 | 阻止 AI 直接冲进代码；规定输出顺序与篇幅 |
| 「Do not use any libraries in the solution.」 | 对解法施加约束 |
| 「Format the output as JSON.」 | 用 AI 产出**数据而非代码**时 |
| 「Only provide the function body, without the definition line.」 | 便于把函数插进既有代码 |
| 「If the input is invalid, instead of error, return None.」 | 并非输出格式，而是规定**特定情形下的行为** |

- Pros（p70）：拿到「exactly what you need, how you need it」，免去额外编辑；若要把 AI 输出**自动接入流水线**，一致的格式至关重要。
- Cons（p70）：指令与模型默认风格冲突时，可能只被部分遵守——即使说了「only code, no explanation」，偶尔仍带一条小注释。改用**直接祈使句**更有效：

```text
Do not include any explanation; output only code inside a single code block.
```
- 「Models like GPT follow that quite well.」参见 [[元提示]]。

> [!info] 建议复习原书图表：第 69–70 页 - 元提示的"输出顺序/约束/格式/边界行为"控制表（原文为分点示例，语料无图表）
> 核心结论：元提示管的是**交付形态**而非任务内容；流水线场景里，把它写成强祈使句比写成建议可靠得多。

##### Self-Consistency (Multiple Outputs and Majority Voting)（p70）

- 定义（p70）：更接近一种**策略**而非 prompt 风格——对**同一个 prompt** 取多个输出，再挑最好或最常见的一个。原文引 Learn Prompting 的 Sander Schulhoff：多次（带轻微随机性）提问，若很多答案一致，这个共识大概率正确。参见 [[自一致性]]、[[多数投票]]。
- 何时用：复杂问题、不确定第一个答案是否正确、自己不易验证时；或想用"是否反复给出同一答案"做**置信度检查**。
- 手动做法（p70）：ChatGPT 可点「Regenerate answer」，或把 prompt 复制到新会话看是否同结果。**三个答案里两个相同一个不同 → 信那两个**（前提是问题有唯一正确答案）。
- 编程场景（p70）：确定性代码任务通常每次给非常相似的代码（变量名/风格微差）；但算法题（如「What's the output of this code?」）值得跑多次核对。原文说该技巧在**非编码任务（逻辑谜题）上更强**，但仍值得知道。
- 另一角度——**[[集成提示]] ensemble prompting**（p70）：在**一条 prompt 内**让模型考虑多种可能：

```text
Give two different solutions to this problem.
```
→ 相当于"一次拿到多个答案"的自一致性，你可以挑喜欢的或两个都测。

- Pros（p71）：多次收敛可提高对解的信心；也能拿到多样性（便于挑最优雅的方案）。
- Cons（p71）：多次调用并比较输出**耗时**。
- 作者习惯（p71）：不确定时「repose the question differently」看是否得到同一答案，是则更有信心。

> [!note] 标题与正文的细微差别（p70）
> 标题写 "Majority Voting"，正文实际说的是「decide on the **best or most common** one」：既有"挑最好"，也有"取多数"。手动操作示例是"三取二"的多数逻辑；`Give two different solutions` 那条则偏"择优"。复习时把两者都记住，别只背"投票"。

> [!info] 建议复习原书图表：第 70–71 页 - 自一致性的"多次生成 → 比较 → 取共识/择优"流程（原文为叙述，语料无图表）
> 核心结论：它用**冗余**换**置信度**；代价是调用次数与时间，收益是能暴露"第一次只是碰巧对"的情况。

##### ReAct (Reason + Act) Prompting（p71）

- 定义（p71）：更进阶的技巧，**结合推理与行动**——不只像 CoT 那样思考，还**执行动作**：做计算、调 API、用工具。原文指向 ReAct Prompt Engineering Guide。
- 常见落地（p71）：与 [[LangChain]] 等框架配合——AI 输出一种**特殊格式**，被程序解释为动作（执行命令或发起查询），再把结果**回灌**给模型。
- 本书的适用边界（p71）：本书范围里**没有执行环境在环**，所以只能做简化版——先让 AI outline plan，再输出结果；形似 CoT，但**明确面向工具使用/子任务**。

**原文天气示例（p71）**

```text
Using Python, determine the current weather in Paris and print it.
```
- 除非具备浏览能力，AI 无法真拿到实时天气。ReAct 思路是让它先推理并声明：

```text
I need to access current weather data for Paris, which requires calling a weather API.
```
- 然后尝试用可用工具发起调用：成功则拿到真实数据；无工具则可能**承认限制**或用假设数据；最后写 Python 代码展示拿到的数据。
- 能力评估（p71）：为组织选型 AI 工具时，**能否访问互联网上的当前信息**是关键能力项；许多模型有 [[知识截止]]（knowledge cutoff），训练数据只到某日期 → 对快速变化的话题给出过时信息。

**可运行环境中的 ReAct（p72）**

```text
First write a test for this function, run it, then adjust the code accordingly.
```
- 三步即 ReAct 模式：推理（写测试）→ 动作（执行测试）→ 据结果改代码。原文提醒：纯靠 prompt 编排这种工作流需要高级技巧与相应技术基础设施。
- 更简单的模拟（p72）：「Think step-by-step and if you need to, do calculations.」——「essentially CoT but with a more imperative tone」。
- Pros（p72）：有工具时，能解决需要外部信息或反复试错的问题；调试时 AI 能**实际运行代码自测**很理想。
- Cons（p72）：没有特定工具链时不易获得；在普通 ChatGPT 里这么写，它要么**想象**动作，要么就只是 CoT。原文结论：tool-using agents 确实存在，但在 vanilla prompting 中我们主要做 CoT，**动作由我们自己执行**（跑代码、跑测试）。

> [!warning] 别把"写了 ReAct 字样"当成真 ReAct（p71-72）
> 没有工具/执行环境时，提示词里的 "call an API" 只会得到**模拟**或假设数据。判断标准是"结果是否来自真实外部系统回灌"，而不是 prompt 里有没有写 reason/act。参见 [[ReAct]]。

> [!info] 建议复习原书图表：第 71–72 页 - ReAct 的 reason → act → observe → adjust 闭环（原文为叙述，语料无图表）
> 核心结论：ReAct 相对 CoT 只多一件事——**动作的执行结果被回灌**；缺了这一步，它就退化成 CoT 或幻觉式"假装执行"。

#### Advanced Prompting: Combining Techniques and Handling Complexity（p72）

- 核心主张（p72）：**技巧可组合**。例：few-shot 的例子本身就演示 CoT；角色与 CoT 叠加——

```text
As a senior engineer, think step-by-step through the problem, then give the code.
```

- 调试场景的角色 + CoT（p72）：

```text
You are a Python debugger. Let's think step-by-step to find the bug in the following code.
```
→ 后面跟代码；AI 可能逐行分析并 pinpoint the bug。

**综合示例：一条 prompt 同时要"解释 + 代码 + 注释 + 测试"（p73）**

```text
You are an expert Python developer. Let’s solve this step-by-step. We need a function
merge_sorted_lists(list1, list2) that merges two sorted lists into one sorted list.
First, explain the approach, then provide the Python code with comments. After that,
give 2–3 example tests in code to demonstrate it works.
```

| 句子 | 承担的旋钮 |
|---|---|
| ① "You are an expert Python developer." | 设**角色**（[[角色提示]]） |
| ② "Let’s solve this step-by-step." | 请求**逐步推理**（[[思维链]]） |
| ③ "We need a function merge_sorted_lists(list1, list2)…" | 给**主任务**与函数签名 |
| ④ "First, explain the approach, then provide the Python code with comments." | 规定**输出顺序与形态**（[[元提示]]） |
| ⑤ "After that, give 2–3 example tests in code…" | 追加**验证产物**（测试） |

- 输出（p73）：解释 → 带行内注释的代码 → 末尾测试用例。原文称其为 "an advanced use"，展示如何用**一条 prompt 指挥一次多面响应**。
- 章节过渡（p72）：接下来用场景演示技巧的实战，然后讨论**如何审查与精炼 AI 的输出**——这导出下一章"理解并拥有生成的代码"。

> [!tip] 组合的收益与边界（p72-73）
> 组合能一次覆盖多个维度，但也要警惕 p75 的「overloaded prompt」：这里的五句话都围绕**同一个任务的不同交付面**；若把它们换成五个互不相关的功能，就滑向反模式。判据仍是"能否一次验证"。

> [!info] 建议复习原书图表：第 72–73 页 - 综合 prompt 的五句解剖表（原文为示例 prompt，语料无图表）
> 核心结论：高级提示 = 在**同一任务**上叠加角色、推理、任务、格式、验证五个旋钮；每一句都可独立追溯到前面学过的某个技巧。

##### Know the Model’s Limits（p73）

- 主旨（p73）：提示工程也包括**知道不该问什么、如何避坑**。理解模型行为，才能针对性调整 prompt 绕过弱点。参见 [[幻觉]]。

| 观察到的症状 | 原文给出的对策 |
|---|---|
| prompt 太大 / 指令太多 → 模型困惑或**截断**部分输出 | 若发现它开始忽略部分指令，**简化或拆成多次** |
| 模型编造事实或代码（it "hallucinates"） | 学会**复核**，不要把它当 factual oracle |
| 代码过度冗长 | 预防式写明「Make the solution as concise as possible.」 |
| 用到不存在的函数 | 写明「Use only the API functions listed below」并**把函数列出来** |

**复杂任务拆解为子任务（p73）**

```text
List the steps to implement a basic compiler for a simple arithmetic expression language.
```
→ 拿到步骤后，再用**独立 prompt**（甚至独立文件/会话）逐步落实：

```text
Now implement step 1: tokenization.
```
- 比喻（p73）：「like doing system design with the AI: you can outline then refine each piece」——利用 AI 的**规划能力**，不只是编码能力。

> [!note] "知道局限"其实是元技巧
> 上表四条对策本质上分别是：缩短输入、外部验证、风格约束、白名单约束。它们不新增技巧，而是把 p57/p69/p74 的原则用在**模型出错的具体模式**上。

> [!info] 建议复习原书图表：第 73 页 - 四类症状→对策表 + 编译器拆解示例（原文为叙述，语料无图表）
> 核心结论：模型弱点不可消除，但可被**prompt 结构对冲**；复杂任务先要"步骤清单"再逐项实现，是把规划与执行分离的标准手法。

##### Stateful Conversation Versus One-Shot Prompting（p74）

| 维度 | Stateful conversation（chat） | One-shot / 文件上下文（IDE completion） |
|---|---|---|
| 上下文来源 | **conversation history，称为 state** | 主要是**文件内容与注释** |
| 累积方式 | 通过持续讨论逐步 build up context | 靠文件内容/注释提供当下 context |
| 适用 | 需要 AI **记住前面说过什么**（如 refine 一个答案） | 想确保它**只聚焦当前相关的事** |
| 风险 | 可能一直抱着早先的错误假设 | 缺少跨轮背景 |
| 特殊价值 | — | **清空上下文**可防止模型固守可能错误的早先假设 |

- 原文权衡（p74）：两种都允许累积上下文，只是方式不同；要"记住"就用对话，要"只关注现在"就用新 prompt/文件上下文。参见 [[上下文窗口]]。

**选择规则速记（p74，作者练习建议）**

| 情况 | 该用的手段 |
|---|---|
| 输出格式重要 | 给示例（few-shot）或**显式格式指令** |
| 逻辑棘手 | CoT / step-by-step |
| 解法质量浮动 | 设角色（如 "seasoned engineer"）提升风格 |
| 模型不遵守 | 把 prompt **拆开、简化，或用更强的约束措辞** |

> [!warning] "清空上下文"是主动决策，不是 defaults（p74）
> 多数人习惯在长对话里一直往下聊；原文特别指出**有时擦掉上下文反而更好**——尤其当模型把最初的误解当既定事实时。别把 stateful 当"总是更好"。

> [!info] 建议复习原书图表：第 74 页 - stateful 对话 vs one-shot 的上下文来源对照表（原文为叙述，语料无图表）
> 核心结论：state 是**资源也是负担**；选择标准是"旧上下文对新任务是资产还是负债"。

##### Common Prompt Antipatterns and How to Avoid Them（p74）

- 定位（p74）：正面示例之外，**反模式**同样有教学价值——识别常见失败并修复。原文共列 **7 类**。

**1. The vague prompt（p74）**

- 症状：「It doesn't work, please fix it」「Write something that does X」「Why isn't my function working?」——缺细节，逼 AI 猜上下文，得到通用建议或无关代码。
- 修复：加 context 与 specifics（错误信息、代码摘录、期望 vs 实际结果）。判断口诀：若回答像 **Magic 8-Ball**（"Have you tried checking X?"），就重写。自检："Could this question apply to dozens of different scenarios?" —— 能，就太含糊；要具体到**只适用于你的场景**。

**2. The overloaded prompt（p75）**

```text
Generate a complete Node.js app with authentication, a frontend in React, and deployment scripts.
Fix these 5 bugs and also add these 3 features in one go.
```
- 症状：AI 可能尝试，但结果 jumbled/incomplete、忽略部分请求；即便都做到，回答也长而难验证。
- 修复：**拆分任务，一次一件**；若你写的段落里出现多个 "and"，就考虑拆成多个 prompt 或顺序步骤。

**3. Missing the question（p75）**

- 症状：贴一大段代码只说「Here's my code.」——没明确要什么。
- 修复：始终给出 clear ask，例如：

```text
• Identify any bugs in the above code.
• Explain what this code does.
• Complete the to-dos in the code.
```
- 提醒：否则 AI 可能自作主张（如**总结**代码而不是修代码）；哪怕只加「What's wrong with this code?」或「Please continue implementing this function」也能给方向。

**4. Vague success criteria（p75-76）**

- 症状：「Make this function faster.」——按什么指标更快？可能 micro-optimize 无关紧要处，或用理论上快、实际可忽略的做法；「Make this code cleaner」中 "cleaner" 是主观的。
- 修复：**量化或限定**目标：

```text
• Optimize this function to run in linear time (current version is quadratic).
• Refactor this to remove global variables and use a class instead.
```
- 也可用「reduce duplication」「improve variable names」这类显式目标；否则 AI 可能在解决**另一个问题**。

**5. Ignoring AI’s clarification or output（p76）**

- 症状：AI 反问「Are you using React class components or functional components?」「I assume the input is a string—please confirm.」，你却无视它、重复原请求。
- 修复：这是 AI 在** signalling 需要更多信息**——回答问题或把细节补进 prompt；输出明显不对时也别逐字重试同一 prompt，要改措辞（像人误解时你会换种解释）。

**6. Inconsistency（p76）**

- 症状：指令里第一人称/第三人称混用；伪代码与真实代码混乱混排。
- 修复：单条 prompt 内**保持风格一致**；例子要清晰分隔（代码用 Markdown 三反引号，输入/输出用引号）；偏好风格（如 ES6 vs ES5）要**每次都提**，否则前后建议不一致。

**7. Vague references like "the above code"（p76-77）**

- 症状：长对话中说「Refactor the above code」，AI 可能跟不上或挑错代码片段；模型 attention window 有限，时间推移/消息变多后更易混淆。
- 修复：**重新贴一遍代码**或**点名具体函数**，显式给回上下文。

| 反模式 | 一句话症状 | 核心修复 |
|---|---|---|
| The vague prompt | "不工作，修一下" → Magic 8-Ball 式回答 | 加错误信息 / 代码 / 期望 vs 实际 |
| The overloaded prompt | 一条里塞多个功能/多个 bug | 拆开，一次一件；警惕多个 "and" |
| Missing the question | 只贴材料不提问 | 写明 clear ask（找 bug / 解释 / 补全） |
| Vague success criteria | "更快/更干净" 无指标 | 量化或限定（线性时间、去全局变量） |
| Ignoring clarification | 无视 AI 的反问或异常输出 | 回答反问；换措辞而非原样重试 |
| Inconsistency | 人称/格式/风格混用 | 单 prompt 内风格一致；例子清晰分隔 |
| Vague references | "the above code" 指代不明 | 重贴代码或点名函数 |

> [!warning] 反模式 1 与 p60-62 的 improved prompt 是同一条原则的两次出现
> p61 的 poor prompt 就是「The vague prompt」的具象化，p62 的七项增量就是该反模式的完整修复模板。复习时把这两处**合并记忆**，不要当成两个孤立知识点。参见 [[提示词反模式]]。

> [!info] 建议复习原书图表：第 74–77 页 - 七类提示词反模式症状/修复对照表（原文为分小节叙述，语料无图表）
> 核心结论：七类反模式可归为三组——**信息不足**（vague / missing question / vague criteria / vague reference）、**信息过载**（overloaded / inconsistency）、**反馈失灵**（ignoring clarification）；修复方向都是把"你脑中的隐含意图"显式化。

#### Summary and Next Steps（p77）

- 总纲（p77）：提示的艺术是**iterative 且 creative** 的。模型演化后 best practices 可能变化（例如未来模型用更少措辞就能理解意图），但底层原则不变：**communicate effectively, and the AI will serve you better**。
- 类比（p77）：掌握提示工程像掌握一门新编程语言——「the language of instructions for AI」，是**技术写作 + 前瞻 + 对 prompt 本身的交互式调试**的混合体。
- 收益（p77）：熟练后 AI 真正像「an extension of your own mind」——能以极小摩擦稳定取出你想到的解法，甚至**引导 AI 发现你还没完全想清楚的解法**。
- 地位（p77）：这项技能很可能变得像「会用 Google 搜索、会用调试器」一样基础，是 vibe coding 时代现代开发者的必备技能。
- 下一章钩子（p77）：「If AI can solve about 70% of a problem, how do you approach it as a partner in coding?」——第 3 章讲开发者**实际怎么用 AI**，给出 vibe coding 的 "golden rules"。参见 [[70% 问题]]、[[AI-Assisted Engineering]]。

> [!note] 与第 1 章的闭环
> 第 1 章（p52）把读者交给第 2 章"提示词的艺术"；第 2 章末尾把读者交给第 3 章"70% 之后怎么办"。两处的指针一致，且第 1 章已出现过一次「Chapter 3」页码/章号笔误的标注——本章的指向同样指向第 3 章，不是新矛盾。

> [!tip] 全章复习落点
> 把本章压缩成一张**决策卡**：先 zero-shot → 不够就按"缺什么补什么"旋钮（示例/推理/角色/上下文/格式/多次采样/工具动作）→ 输出不好先做小步 refine → 检查是否踩了七类反模式 → 记住模型局限并拆任务。能口头复述这张卡，比背八个术语更重要。

> [!info] 建议复习原书图表：第 77 页 - 章节总结与第 3 章钩子（原文为叙述段，语料无图表）
> 核心结论：本章把"提示"从技巧清单上升为**开发者基础素养**；它承接第 1 章的意图编程，又把未解问题（AI 只能解决约 70%）交给第 3 章。

#### 复习检查清单：第2章

- [ ] 1. 为什么原文说「In vibe coding, prompts are the new source code」？提示词与 AI 输出之间的"编译器类比"具体指什么（p53-54）？
- [ ] 2. "very literal and pedantic junior developer" 这个心智模型想提醒你什么？如果指令留有解释空间会发生什么（p55）？
- [ ] 3. 提示词为什么还关乎 reproducibility 与 future-proofing？团队层面应该怎么做（p55）？
- [ ] 4. 「Write a sorting function」改写成 `sort_by_lastname` 那条 prompt 后，具体钉死了哪六个维度（p56）？请默写该 prompt。
- [ ] 5. 具体化五条策略分别是什么？各背出原文的一个示例措辞（p56）。
- [ ] 6. 为什么编码任务里通常不必铺垫「You are a world-class programmer...」？它与 p67 的[[角色提示]]矛盾吗（p57 vs p67）？
- [ ] 7. 需要确定性输出时，为什么「Write some code to analyze data」不好？原文给的替代 prompt 是什么（p57）？
- [ ] 8. 完整写出反馈循环的四步（Prompt → … → until satisfied），并解释为什么每轮改动要小（p57）。
- [ ] 9. 用求和函数例子说明：AI 没处理空列表时，原文给出的两句追问分别是什么（p58）？
- [ ] 10. 什么是 "rubber duck" debugging prompt？默写逐行追踪 `total` 的那条 prompt（p58）。
- [ ] 11. chat 与 inline 工具（Copilot / Cursor）在 refine 上的差异是什么？各举原文的一个操作示例（p59）。
- [ ] 12. 为什么反馈要具体？把「No, that's wrong」改写成原文给出的具体反馈（p59）。
- [ ] 13. 什么时候应该**放弃修补、从头重写 prompt**？你会从迭代中学到关于 AI 解释方式的什么信息（p60）？
- [ ] 14. 默写 `mapUsersById` 的 buggy 代码，并指出 bug 所在行与它触发的错误类型（p60）。
- [ ] 15. poor prompt 的原文措辞是什么？AI 的模拟回答为什么"无用"（p61）？
- [ ] 16. improved prompt 相比 poor prompt 增加了哪七项信息？请逐条列出（p61-62）。
- [ ] 17. improved prompt 里给出的**确切错误信息**与**期望输出**分别是什么？它们如何帮助 AI 定位循环边界（p62）？
- [ ] 18. 为什么 AI 能把 `Cannot read property 'id' of undefined` 与循环上界联系起来？原文如何描述这个"人类调试式"推理（p62-63）？
- [ ] 19. [[零样本提示]]的定义、适用场景、Pros/Cons 各是什么？原文示例是什么（p63-64）？
- [ ] 20. one-shot 与 few-shot 在示例数量上如何界定？原文为什么说 few-shot「like a minitraining dataset」（p64-65）？
- [ ] 21. 默写 one-shot 的 factorial 伪代码 prompt；few-shot 的 English→SQL 例题中，语料里的 `\N` 是什么问题（p64-65）？
- [ ] 22. [[上下文窗口]]的定义是什么？它为什么构成 few-shot 的成本（p65）？
- [ ] 23. [[思维链]]解决什么问题？默写"12 choose 4"与"合并两个有序链表"两条 CoT prompt（p65-66）。
- [ ] 24. Combinatorial Math 旁栏里，`C(n,k)` 的公式是什么？排列与组合的区别是什么（p66）？
- [ ] 25. CoT 的 Pros/Cons 各是什么？为什么它更常见于 chat/Q&A 而非 code completion（p66-67）？
- [ ] 26. [[角色提示]]如何改变回答？原文三条角色示例分别激活了什么关注点（p67）？
- [ ] 27. 为什么安全系统对某些角色描述更敏感？哪些角色"通常没问题"（p67-68）？
- [ ] 28. [[上下文提示]]解决的是什么问题？原文的 Node 类定义、requests API、student 消歧三个例子分别怎么用（p68）？
- [ ] 29. 大上下文为什么要先摘要再喂？原文给了哪三类约束措辞（p69）？
- [ ] 30. [[元提示]]管的是"任务内容"还是"交付形态"？默写五条范式指令与那条强祈使句（p69-70）。
- [ ] 31. [[自一致性]]的核心假设是什么（引 Sander Schulhoff）？"三取二"的手动做法怎么操作（p70）？
- [ ] 32. 什么是 [[集成提示]]？它与自一致性有什么区别（p70）？
- [ ] 33. [[ReAct]] 与 CoT 的**唯一关键差别**是什么？天气例子里 AI 应怎么说、怎么做（p71-72）？
- [ ] 34. 没有工具环境时，在普通 ChatGPT 里写 ReAct 风格 prompt 实际会得到什么？原文结论是什么（p72）？
- [ ] 35. 默写"角色 + CoT + 代码 + 测试"的综合 prompt，并指出五个句子各自对应哪个技巧（p72-73）。
- [ ] 36. 模型"prompt 太大/幻觉/代码冗长/调用不存在的函数"四类症状的对策分别是什么（p73）？
- [ ] 37. 如何用"先列步骤、再逐项实现"的方式让 AI 帮忙写编译器？这利用了 AI 的什么能力（p73）？
- [ ] 38. stateful conversation 与 one-shot/file context 在**上下文来源、适用场景、风险**上分别有何不同（p74）？
- [ ] 39. p74 的四条"选择规则"分别是什么？为什么有时应该清空上下文（p74）？
- [ ] 40. 七类[[提示词反模式]]分别是什么？请为每类写出一句症状和一个修复动作（p74-77）。
- [ ] 41. "Magic 8-Ball 式回答"出现在哪个反模式下？自检问题「Could this question apply to dozens of different scenarios?」怎么用（p74）？
- [ ] 42. 「Make this function faster」为什么不合格？原文给的两条量化/限定改写是什么（p75-76）？
- [ ] 43. 长对话里「Refactor the above code」有什么风险？两种安全做法是什么（p76-77）？
- [ ] 44. 章末说提示工程是「a blend of technical writing, foresight, and interactive debugging」——结合你当前工作，写出一个你会套用本章旋钮的具体场景（p77）。
- [ ] 45. 第 2 章末尾把什么问题交给了第 3 章？它与第 1 章的 [[70% 问题]] 伏笔如何衔接（p77）？

## Part II AI Coding in Practice（p79）

> [!abstract] 本篇主线（p79–p115）
> Part I 解决「AI 编程是什么、有哪些工具与模型」；Part II 转向「在真实团队与项目里怎么用」。三段递进：**第 3 章**指出 AI 只能覆盖约 70%，剩下 30% 靠工作流纪律与人类判断兜底；**第 4 章**按 senior / midlevel / junior 分层说明该把稀缺精力投在哪些不可替代的能力上；**第 5 章**落到最具体的动作——读懂、审查、调试 AI 生成的代码。
> 一句话记忆：**不要和 AI 比生成代码，要和它比理解、验证、架构与责任。**

> [!info] 语料说明（p79–p80）
> p79 为篇名页「PART II / AI Coding in Practice」，p80 为空白页，语料中除篇名外无正文；本篇导语由上列三章结构归纳，不虚构原文内容。

### 第 3 章 The 70% Problem: AI-Assisted Workflows That Actually Work（p81）

> [!abstract] 第 3 章主线（p81–p93）
> 本章源于作者 2024-12-04 的 Substack 文章《The 70% Problem: Hard Truths About AI-Assisted Coding》（p81 脚注）。核心命题：AI 能快速完成约 **70%** 的常规、有模式可循的工作，但最后 **30%**——边界情况、架构权衡、可维护性与生产就绪——仍需人类专家。作者用「开发者实际怎么用」「哪里会失败」「什么工作流真正有效」「vibe coding 黄金法则」四步给出答案。
> 复习时先记住这条因果链：**70% 是偶发复杂度 → AI 擅长；30% 是本质复杂度 → 人负责；工具越强，越需要人做架构师而非操作员。**

**70% 问题精确定义（p81–p83）**

| 维度 | 前 70%（AI 强项） | 后 30%（人类领地） |
|---|---|---|
| 工作性质 | boilerplate、routine functions、有先例可循的常规功能 | 边界输入、竞态条件、性能约束、未来需求、架构精炼、可维护性 |
| 复杂度类型 | accidental complexity（偶发复杂度，重复的机械劳动） | essential complexity（本质复杂度，理解与管理问题固有的复杂性） |
| Brooks 术语 | incidental difficulties（附带的困难） | intrinsic difficulties（内在的困难） |
| 失败代价 | 低——重写成本低 | 高——隐藏的长期 landmine，上线后才爆炸 |
| 谁负责 | AI 的「turbo boost」 | trained, thoughtful developers 的 durable skills（第 4 章） |

- Peter Yang 的现场观察（p81）：非工程师用 AI 编码「70% 很快就到了，但最后 30% 令人沮丧」，表现为「**进一步、退两步**」（one step forward and two steps backward）——新 bug、新问题不断；他自述「如果我知道代码怎么工作，我大概能自己修；正因为不知道，我怀疑自己到底学到了多少」。这句话把「70% 问题」与**知识悖论**绑在一起。
- Hacker News 评论（p82）用 Fred Brooks 的术语概括：AI 处理 accidental complexity，essential complexity 留在人肩上。
- 典型的「最后一公里」缺口（p82）：AI 给出基本场景「技术上能跑」的函数，但不会自动考虑异常输入、竞态、性能约束、未来需求，除非你明确告诉它。
- 关键判断（p82）：**AI's confidence far exceeds its reliability（AI 的自信远超其可靠性）**。Steve Yegge 称当今 LLM 是「wildly productive junior developers」——极快、热情，但「potentially whacked out on mind-altering drugs」，会编出疯狂或不可行的方案；经验不足者一句「Looks good to me!」就跑，几周后就是灾难。Simon Willison 也见过 AI 提出「bewitchingly clever」的设计，只有深入理解问题的资深工程师才看得出缺陷。
- 根本边界（p82）：AI 不创造训练数据之外的新抽象或新策略——不会发明新算法或新架构，只**重组已知**；也不为决策承担责任。原话：「AIs don't have 'better ideas' than what their training data contains. They don't take responsibility for their work.」
- 结论（p82–p83）：**决定建什么、如何组织、为什么**这类创造性与分析性思考牢固属于人类；AI 是 force multiplier（[[力倍增器]]），不是银弹。剩下 30% 所需的正是第 4 章的 durable skills。

> [!warning] 易错点：别把「70%」当成时间比例
> 70% 不是「70% 的时间」或「70% 的代码行数」，而是**「有可靠先例、模式化的那部分工作」被先完成**。判断某任务落在哪一侧，看的是「有没有现成模式 + 失败代价高不高」，不是进度条数字。参见 [[70%问题]]。

> [!info] 建议复习原书图表：第 81–83 页 - 70/30 分界与偶发/本质复杂度对照（原文为叙述与引语，语料无图表）
> 核心结论：**AI 解决的是「已知的麻烦」，人解决的是「未知的难点」**；把后者误交给 AI，就会得到看似完成、实则脆弱的系统。

#### How Developers Are Actually Using AI（p83）

作者观察到团队使用 AI 的两种截然不同的模式：**bootstrappers（引导者）** 与 **iterators（迭代者）**（p83）。两者都在缩短「想法 → 执行 / MVP」的距离，但路径与风险不同。

| 对比项 | bootstrappers 引导者 | iterators 迭代者 |
|---|---|---|
| 典型场景 | 新项目从 0 到 MVP | 日常开发工作流 |
| 代表工具 | Bolt、v0、screenshot-to-code AI | Cursor、Cline、Copilot、Windsurf |
| 起点 | 一个设计稿或粗略概念 | 已有代码库与日常任务 |
| AI 的角色 | 生成**完整初始代码库** | 补全、重构、生成测试与文档、当「pair programmer」 |
| 时间尺度 | 几小时/几天出原型（过去要数周） | 持续、高频的小步交互 |
| 目标 | 快速验证与迭代 | 稳定提升日常产出 |
| 真实案例（p83） | 独立开发者用 Bolt 把 Figma 设计变成可运行的 web app，「next to no time」，未达生产级但足以拿去收初始用户反馈 | 见下文「资深工程师的秘密动作」 |

**资深工程师用 AI 的秘密动作（p83–p84）**：旁观资深工程师用 Cursor / Copilot 时，几分钟就能搭好带测试和文档的 feature，看似魔法；但关键动作在于他们**不只是接受 AI 建议**，而是持续：
1. 把生成代码重构成更小、更聚焦的模块（refactor into smaller, focused modules）。
2. 补上 AI 遗漏的全面错误处理与边界情况处理。
3. 强化类型定义与接口（strengthening its type definitions and interfaces）。
4. 质疑其架构决策（questioning its architectural decisions）。

> [!note]  ：知识悖论（p84）
> 这些动作是「把多年-hard-won 工程智慧用来塑造与约束 AI 输出」。**AI 加速的是实现，expertise 才让代码可维护**。这正是前言提出的 **[[知识悖论]]**：senior 用 AI 加速他们已经会做的事，junior 却想用它来学该做什么。对照 [[AI-assisted Engineering]] 的「先规划、再生成、后验证」立场。

> [!info] 建议复习原书图表：第 83 页 - bootstrappers 与 iterators 两组行为清单（原文为两组项目符号列表，语料无图表）
> 核心结论：两种模式的差别不在「用不用 AI」，而在**「AI 产出的是项目起点还是日常补丁」**；前者要警惕 demo-quality trap，后者要警惕无深挖的 whack-a-mole。

##### Common Failure Patterns（p84）

**失败模式 1：house of cards code（纸牌屋代码，p84）**
Junior 工程师常跳过资深工程师那些「秘密动作」，更容易直接接受 AI 输出，得到「**house of cards code**」——看起来完整，一到真实世界压力下就垮掉。

**失败模式 2：two steps back 反模式（p84，Figure 3-1）**

六步循环（原文逐条）：
1. 你试图修一个小 bug。
2. AI 建议一个看起来合理的改动。
3. 这个修复弄坏了别的东西。
4. 你让 AI 修新出现的问题。
5. 于是又冒出两个问题。
6. Rinse and repeat（反复循环）。

> [!info] 建议复习原书图表：第 84 页 - 图 3-1 The "two steps back" antipattern
> 核心结论：**每一步局部看起来都合理，但整体是发散的**——没有心智模型的人只能打地鼠（whack-a-mole）；破解方法是先建立对系统的理解，再让 AI 动手。参见 [[调试]]。

- 为什么对非工程师尤其痛（p84–p85）：他们缺少「问题到底出在哪」的 mental models；有经验的开发者靠多年 pattern recognition 推理成因与方案，没有这个背景就只能对着不懂的代码打地鼠。
- 连资深 iterators 也会中招（p85）：只要过度依赖 AI 建议而不做深度验证（deep validation），同样掉进 whack-a-mole 陷阱。

**失败模式 3：可达性反而阻碍学习（p85）**
让非工程师也能用的那个特性——「AI 替你处理复杂性」——恰恰会阻碍学习：代码「凭空出现」而你不理解底层原理，就练不出 [[调试]] 技能、学不到基本模式、无法推理架构决策，于是越来越依赖回去找 AI 修问题，而不是自己长出处理能力。

**失败模式 4：自主代理放大技能萎缩（p85）**
随 autonomous AI coding agents 出现（第 10 章展开），风险进入新维度：当前工具只建议代码片段，而代理能**在极少人类监督下独立规划、执行、迭代整个开发任务**，从实现到测试到部署。
- 技能萎缩变得尖锐：深度依赖代理又不保住基础知识的开发者，当 AI 决策偏离预期时，可能无法有效审计、引导或介入（audit, guide, or intervene）。
- 级联决策（cascading decisions）：每个单独选择在孤立看都合理，累积效果却把开发带向意想不到的方向；缺乏及早识别并纠正 trajectory shifts 的能力，团队会在自己不完全理解的地基上越建越复杂。
- 定论（p85）：自主代理**不削弱软件工程基础的重要性，而是放大它**；工具越强，越要保住「做架构师而非操作员」的专业能力。

**失败模式 5：demo-quality trap（演示质量陷阱，p86）**

| 阶段 | 表现 |
|---|---|
| 快速搭建期 | 团队用 AI 迅速做出令人印象深刻的 demo；happy path 完美运行，投资者与社交网络惊叹 |
| 真实用户期 | 错误提示让正常用户看不懂；边界情况让应用崩溃；混乱的 UI 状态从未清理；无障碍（accessibility）完全被忽略；慢设备上出现性能问题 |
| 后果 | 这些不是低优先级 bug，而是「用户容忍的软件」与「用户喜爱的软件」的分界线 |

- 真正的 self-serve software（用户永远不需要联系客服）需要「the lost art of polish（被遗忘的打磨工艺）」：纠结错误文案、在慢连接下用真实非技术用户测试、让功能可发现（discoverable）、优雅处理每个边界情况。
- 原文措辞留有余地：这种对细节的关注「perhaps can't be AI-generated」——它来自 empathy（同理心）、experience（经验）与对 craft 的深切在意。

> [!warning] 易错点：demo 能跑 ≠ 产品可用
> happy path 通过只证明「模式化的 70% 到位」。**error message、慢设备、无障碍、边界情况正是那 30%**；这些恰恰是 AI 不会主动补、而用户第一时间碰到的地方。

> [!info] 建议复习原书图表：第 86 页 - demo-quality trap 的失败清单（原文为分点叙述，语料无图表）
> 核心结论：**抛光来自同理心与经验，不来自 prompt**；「self-serve」是把 30% 做到位的可验收标准（用户永不找客服）。

##### What Actually Works: Practical Workflow Patterns（p86）

**先摆正前提（p86）**：软件开发不只是写代码，而是包含 planning、collaboration、testing、deployment、maintenance 的完整工作流；vibe coding 不是孤立的新奇玩法，可以织进 agile 与 DevOps，在保住质量与可靠性的同时提升产能。本节关注三件事：团队成员如何协作而不互相踩脚、如何平衡 AI 建议与人类洞察、CI/CD 管线如何接纳 AI 或适配 AI 生成代码，以及版本控制策略。

作者观察数十个团队后，总结出在个人与团队中都稳定有效的**三种工作流模式**（p86–p87）：

| 模式 | 定义（原文） | 人 / AI 分工 |
|---|---|---|
| **AI as first drafter**（AI 当第一稿作者） | AI 生成初始代码，开发者再 refine、refactor、test | AI 起草，人打磨 |
| **AI as pair programmer**（AI 当结对伙伴） | 开发者与 AI 持续对话，紧反馈环、频繁代码审查、提供最少上下文 | 人 AI 协同，边写边审 |
| **AI as validator**（AI 当验证者） | 开发者先写初始代码，再用 AI 验证、测试、改进 | 人起草，AI 挑错 |

> [!info] 建议复习原书图表：第 87 页 - 图 3-2 AI validation workflow
> 核心结论：**开发者写初始代码 → AI 分析 bug 与安全风险并建议改进 → 开发者审查并采用**；验证模式的顺序是「人先 AI 后」，与 first drafter 正好相反，二者不是互斥而是按风险选择。

###### AI as first drafter（p87）

**团队先对齐，再让 AI 起草（p87–p88）**
- 在 daily stand-up 里不只说「我在做什么」，还要说「我打算把哪些任务交给 AI」。例：两人做不同 feature，都要日期格式化工具；若都让 AI 生成 `formatDate` helper，就会得到两个近似实现；提前协调「我来生成 date utility，我们共用」即可避免重复。
- 团队先约定 coding standards 与 prompting practices：统一风格（linting rules、project conventions），并把这些指南喂给 AI 工具（部分助手支持 style preferences 或示例代码来引导输出）。Codacy 博客观点：让 AI 熟悉团队编码标准，产出会更统一、人人更好接手。
- 实操落地：在项目 README 里设「AI Usage Tips」小节，写明「We use functional components only」「Prefer using Fetch API over Axios」这类偏好，供开发者写 prompt 时参照。
- 用工具的协作功能：部分 AI IDE 支持分享 AI 会话或至少分享 prompt；Developer A 的好 prompt 通过 issue tracker 或团队聊天分享给 Developer B，省时且保持一致。

**版本控制：基本盘不变，权重更高（p88）**
- Git（或其他 VCS）在现代开发中不可协商，vibe coding 不改变这一点；AI 快速生成代码时，version control **更加关键**——commit 是捕捉 AI 失误的安全网，改坏了就回滚到上一个 commit。
- 策略 1：**更频繁地 commit**。每次接受 AI 产出的较大块代码（生成一个 feature、一次大重构）就写一条清晰 message 的 commit，让 bisect 与回退有足够细的粒度。
- 策略 2：**隔离不同来源的 AI 改动**。别让 AI 跨多区域改动后一次性提交。例：agent 优化了性能又顺手改了 UI 文案，就分开提交——「Optimize list rendering performance [AI-assisted]」与「Update UI copy for workout completion message [AI-assisted]」。
- 策略 3：描述性 commit message；有的团队给重度 AI 参与的 commit 打标签，只为 traceability。**不是追责，而是理解代码来历**——带 `[AI]` 的 commit 会提醒 reviewer 对边界情况做更彻底的审查。
- 把 AI 使用当成开发对话的正常部分：分享经验、有效技巧与「不要做什么」的警告（如「Copilot suggests using an outdated library for X, so be careful with that」）。

**审查与打磨不可省（p88）**：人工审查并重构以获得模块化，补全面错误处理，写 thorough tests，并在打磨过程中记录关键决策；细节由下一章展开。参见 [[代码审查]]、[[可维护性]]。

###### AI as pair programmer（p89）

- 传统结对编程是两人在一台机器上协作；AI 带来混合形态：**一名人类开发者 + 一个 AI 助手**，兼具人类直觉与机器效率。
- 动态过程：开发者与 AI 交互生成代码建议，同时审查与精炼输出；借 AI 速度处理重复任务（boilerplate、test cases），同时保持监督以保住质量与相关性。
- 具体例子（p89）：集成新库时，先让 AI 起草初始集成代码，再审查建议，**对照官方文档交叉验证准确性**；既加速开发，又因深度参与 AI 输出与库的细节而促进知识获取。

**人机结对 vs 人人结对（p89）**

| 维度 | human-AI pairing | human-human pairing |
|---|---|---|
| 强项 | 快速生成代码、高效处理 mundane tasks | 复杂问题解决、细腻理解与协作式头脑风暴 |
| 额外价值 | 特别适合 solo developers 或团队资源有限时 | 培养 shared ownership 与集体代码理解 |
| 选择依据 | 项目复杂度、资源可用性、开发过程的具体目标 | 同左 |

**AI 结对编程最佳实践（p89–p90）**
1. **Initiate new AI sessions for distinct tasks**——不同任务开新会话，保持上下文清晰，让建议贴合当前任务。
2. **Keep prompts focused and concise**——清晰具体的指令提升输出质量。参见 [[提示工程]]。
3. **Review and commit changes frequently**——定期集成与测试 AI 代码，早发现问题、保持项目动能。
4. **Maintain tight feedback loops**——持续评估 AI 贡献，按需纠正或精炼，引导其后续建议。

###### AI as validator（p90）

- AI 可做 validator，辅助代码审查与 QA：分析潜在 bug、安全漏洞、是否遵守 best practices。
- 原文点名的工具与能力（p90）：

| 工具 | 用途 |
|---|---|
| DeepCode、Snyk's AI-powered code checker | 识别缺失的输入清洗（missing input sanitization）、不安全配置，在开发环境内给出 actionable insights |
| Qodo、TestGPT | 自动生成测试用例，扩大覆盖范围、减少手工投入 |
| 多种 AI 监控工具 | 监控应用性能，探测可能暗示潜在问题的异常（anomalies） |

- 价值（p90）：把 AI validators 接进工作流可提升代码质量、降低缺陷概率、确保合规；这种主动验证补充人类监督，让软件更稳健可靠；QA 层面 AI 接管重复耗时任务，人类测试者聚焦更复杂、更细微的 QA。
- QA 中结合 AI 与人类的三条最佳实践（p90）：
  1. 用 AI 做 initial assessments 与 preliminary scans，先抓明显问题。
  2. 关键区域优先人工审查：复杂功能、用户体验、AI 自身的局限。
  3. 营造持续协作环境，AI 工具与人类测试者并行工作，用持续反馈环同时改进 AI 表现与人类决策。

> [!tip] 三种模式怎么选
> **赶零到一、失败代价低** → first drafter；**边写边学、需要持续判断** → pair programmer；**已有代码、风险高（安全/支付/核心逻辑）** → validator。真正的团队往往按模块混用，但每次交互要明确「此刻我处在哪种模式」。

#### The Golden Rules of Vibe Coding（p90）

**为什么需要规则（p90–p91）**：vibe coding 提供空前的速度与创作自由，但这份灵活本身要求结构化方法，才能维持一致质量与团队凝聚力；快速、直觉式的 AI 辅助开发，一旦缺少「平衡创作探索与工程纪律」的清晰指南，就会迅速滑向混乱。

> [!abstract] 规则的来源与定位（p91）
> 这些 [[黄金法则]] 来自已成功把 vibe coding 融入工作流的团队的集体经验，是「AI 在哪里强、在哪里绊倒、人类判断为何始终必要」的 hard-won insights。**它们不是限制创造力，而是提供一个框架**：让团队在保持生产级软件标准的前提下放心实验，避免技术债、安全漏洞与不可维护的代码库。

**三条关键维度（p91）**：① 人与 AI 的互动；② AI 生成代码融入既有系统的方式；③ 支撑可持续 AI 辅助开发的团队实践。下面按这三个维度归类原文的 12 条规则（归类为本笔记的整理，规则文本与要求忠实原文）。

**维度一：人与 AI 的互动（p91）**

| 规则 | 原文要求 |
|---|---|
| Be specific and clear about what you want | 清楚表达需求、任务与结果；**precise prompts yield precise results** |
| Always validate AI output against your intent | 始终对照最初目标检查生成代码：验收 functionality、logic、relevance |
| Treat AI as a junior developer (with supervision) | 把 AI 输出当草稿，需要你的仔细监督；给反馈、精炼、确保质量与正确性 |
| Use AI to expand your capabilities, not replace your thinking | 用 AI 自动化常规或复杂任务，但**始终积极参与问题解决与决策** |

**维度二：AI 生成代码融入既有系统（p91–p92）**

| 规则                                                                       | 原文要求                                                                                     |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Isolate AI changes in Git by doing separate commits                      | 在版本控制中清晰识别并分离 AI 改动，简化审查、回滚与追踪                                                           |
| Ensure that all code, whether human or AI-written, undergoes code review | 所有代码一视同仁走同样严格的 [[代码审查]]，提升质量与团队理解                                                        |
| Don't merge code you don't understand                                    | 未彻底理解其功能与影响前绝不合并；理解是可维护性与安全的关键                                                           |
| Prioritize documentation, comments, and ADRs                             | 写清 rationale、functionality、context；好文档确保长期清晰、减少未来技术债（ADR = Architecture Decision Record） |

**维度三：团队实践（p91–p92）**

| 规则 | 原文要求 |
|---|---|
| Coordinate up front among the team before generating code | 开始前就 AI 使用标准、代码预期与实践与团队对齐 |
| Treat AI usage as a normal part of the development conversation | 定期讨论经验、技巧、成功与坑；把 AI 正常化为集体改进的又一件工具 |
| Share and reuse effective prompts | 记录能产出高质量结果的 prompt，维护「已验证 prompt」仓库，提升一致性 |
| Regularly reflect and iterate | 周期性回顾与精炼 AI 开发工作流，用过往经验持续改进团队做法 |

> [!warning] 最硬的一条：Don't merge code you don't understand
> 这条是其他规则的底线：可以不采纳某个 prompt 技巧，但**不能在没读懂的情况下合并 AI 代码**。它与第 5 章「理解生成代码」、第 4 章 senior 的 editor-in-chief 角色直接呼应。参见 [[70%问题]]、[[Vibe Coding]]。

> [!info] 建议复习原书图表：第 91–92 页 - 12 条黄金法则清单（原文为两组项目符号列表，语料无图表）
> 核心结论：**规则覆盖「人机互动 / 系统集成 / 团队实践」三层**，说明作者把 vibe coding 当工程问题而非个人技巧问题；复习时按三层默写，再补具体条目。

#### Summary and Next Steps（p92）

- 70% 问题定义了 AI 辅助开发的现状：擅长 boilerplate 与 routine functions，苦于边界情况、架构决策与生产就绪；两类使用模式（bootstrappers 快速做 MVP、iterators 融入日常）与两类失败模式（two steps back、demo-quality trap）已辨识清楚（p92）。
- 三种被验证的工作流：AI as first drafter（生成后精炼）、AI as pair programmer（持续协作）、AI as validator（人写码、AI 分析）；[[黄金法则]] 提供护栏，强调清晰沟通、彻底验证、团队协调，以及「合并前必须理解所有代码」这一不可协商要求（p92）。
- 给个人（p92–p93）：**系统性地选一种工作流模式实验**，同时在日常落实黄金法则；专注第 4 章的 durable skills——system design、[[调试]]、architecture——而不是在代码生成上和 AI 竞争。
- 给团队（p93）：为 AI 使用建立标准、创建共享的有效 prompt 仓库、把 AI 考量纳入现有 agile 实践；定期分享成功与踩坑，避坑同时放大收益。
- 向前看（p93）：随自主编码代理出现，人的角色转向 architectural oversight 与 strategic decision making；第 4 章讨论如何最大化这份不可替代的人类贡献，让各层级工程师成为 AI 的伙伴而非竞争者。参见 [[AI-assisted Engineering]]、[[力倍增器]]。

#### 复习检查清单：第3章

- [ ] 1. 用一句话定义 [[70%问题]]，并说明为什么「70%/30%」不是时间或代码行比例（p81–83）。
- [ ] 2. 什么叫 accidental complexity 与 essential complexity？用 Fred Brooks 的术语分别对应 AI 与人负责的部分（p82）。
- [ ] 3. Peter Yang 那段非工程师自述同时点出了哪两个问题？（提示：进一步退两步 + 学习怀疑）（p81）。
- [ ] 4. 为什么说「AI's confidence far exceeds its reliability」？举出 Steve Yegge 与 Simon Willison 各自的例证（p82）。
- [ ] 5. AI 在「新抽象/新策略」与「承担责任」上的边界原话是什么？这对「谁来决策」意味着什么（p82）？
- [ ] 6. bootstrappers 与 iterators 分别用什么工具、目标是什么？Figma → web app 的案例说明了什么（p83）？
- [ ] 7. 资深工程师旁观起来「像魔法」，他们实际做了哪四个关键动作（p83–84）？
- [ ] 8. 默写 two steps back 六步循环，并说明为什么它对非工程师尤其痛（p84）。
- [ ] 9. 什么是 [[知识悖论]]？它如何解释 senior 与 junior 用 AI 的根本差异（p84）？
- [ ] 10. 「可达性反而阻碍学习」的因果链是什么？为什么会形成对 AI 的依赖（p85）？
- [ ] 11. 自主编码代理带来的两个新风险是什么？（提示：技能萎缩、级联决策）（p85）。
- [ ] 12. demo-quality trap 在真实用户面前暴露了哪五类问题？self-serve software 的验收标准是什么（p86）？
- [ ] 13. 三种工作流模式的定义分别是什么？first drafter 与 validator 在「谁先写码」上如何相反（p86–p87）？
- [ ] 14. first drafter 模式中，为什么要在 stand-up 上说「我打算用 AI 做哪些任务」？举出 formatDate 重复的例子（p87）。
- [ ] 15. README 的「AI Usage Tips」应写什么？给带 `[AI]` 标签的 commit 是追责吗？它的真实作用是什么（p88）？
- [ ] 16. AI 结对编程的四条最佳实践是什么？human-AI 与 human-human 结对各自适合什么场景（p89–p90）？
- [ ] 17. AI as validator 提到了哪些工具？它们分别解决什么问题？QA 三条最佳实践是什么（p90）？
- [ ] 18. 默写 [[黄金法则]] 的 12 条，并按「人机互动 / 系统集成 / 团队实践」三维归类（p91–p92）。
- [ ] 19. 为什么「Don't merge code you don't understand」是底线条款？它与第 5 章的关系是什么（p92）？
- [ ] 20. 本章给个人和团队的建议各是什么？为什么说下一章才是「不可替代的贡献」（p92–p93）？

### 第 4 章 Beyond the 70%: Maximizing Human Contribution（p95）

> [!abstract] 第 4 章主线（p95–p110）
> 本章基于作者两篇 Substack 文章：《Beyond the 70%: Maximizing the Human 30% of AI-Assisted Coding》（2025-03-13）与《Future-Proofing Your Software Engineering Career》（2024-12-23）（p95 脚注）。论点：AI 扛走了约 70% 的 grunt work 与 boilerplate，但把玩具方案变成生产系统所需的 30%——理解复杂需求、架构可维护系统、处理边界情况、确保正确性——恰恰是「人」的部分。Tim O'Reilly 说我们面对的不是 programming 的终结，而是「the end of programming as we know it today」：**角色在演化，不是在蒸发**。
> 复习主线：**senior 放大判断力 → midlevel 深化专长与系统思维 → junior 用「无安全网练习」把基本功长在身上**；三者共同指向 [[70%问题]] 中那 30% 的 durable skills。

> [!tip] 本章阅读方式
> 三层建议不是「谁会被淘汰」的排名，而是**投入方向清单**。复习时逐条问自己：这条建议对应的 30% 能力是什么、原文给的理由是什么？不要只记标题。

#### Senior Engineers and Developers: Leverage Your Experience with AI（p96）

资深工程师拥有 deep domain knowledge、对「哪里会出错」的直觉、做高层技术决策的能力——这些正是 AI 无法独自处理的 30%。本节讨论资深开发者如何最大化自身价值（p96）。

##### Be the Architect and the Editor in Chief（p96）

- 让 AI 处理代码第一稿，你聚焦**架构方案**并精炼 AI 输出。
- Steve Yegge 观察到组织可能转向只需要「only senior associates」的团队，他们做两件事：**(a) describe the tasks to be done（写 prompt / 规格）；(b) review the resulting work for accuracy and correctness**。作者说「Embrace that model」。
- 实操：把复杂需求翻译成给 AI 的有效 prompt 或 specification，再用 critical eye 逐行审查（vet every line produced）。本质是和 AI 结对——**it's the fast typer, but you're the brain**。
- 审查要守高标准：代码必须满足组织的 quality、security、performance benchmarks。
- 防止「high review burden」压垮自己：如果 junior 把原始 AI 输出直接「throw over the wall」给你，**要 push back**——建立「他们必须先自行验证 AI 生成物」的流程，别让自己成为唯一安全网。参见 [[代码审查]]、[[领域专长]]。

> [!note] 核心考点：角色换算
> senior 的价值不在打字速度，而在「**翻译需求 → 设定约束 → 逐行验收**」。Yegge 的 (a)(b) 两步是对 [[AI-assisted Engineering]] 中「architect / editor-in-chief」定位的最简表述。

##### Use AI as a Force Multiplier for Big Initiatives（p96）

- 资深工程师常驱动大项目或处理 junior 无法独自上手 hairy refactors；AI 可在你的指导下承担大量机械改动、探索备选方案，从而 supercharge 这些工作。
- Yegge 造词 **chat-oriented programming（CHOP）**：「coding via iterative prompt refinement」，把 AI 当协作者；用 CHOP 让你接手的项目更有野心。
- 经济账（p96）：AI 把「值得投入时间」的门槛降低了——过去几天的活现在几小时能做完，于是那些「Wouldn't it be nice if…?」的边际项目也变得可做。
- 关键：你始终是 guiding mind——**你决定**采用哪些工具/路径，并把各块集成为 cohesive whole；经验让你筛选 AI 建议（accepting those that fit, rejecting those that don't）。参见 [[力倍增器]]、[[CHOP]]。

> [!info] 建议复习原书图表：第 96 页 - architect/editor-in-chief 与 CHOP 两种工作姿态（原文为叙述，语料无图表）
> 核心结论：**CHOP 放大的是「你愿意尝试什么」，而不是「你不用懂什么」**；没有 guiding mind，降低的门槛只会制造更多需返工的半成品。

##### Mentor and Set Standards（p97）

- senior 的另一个关键角色：辅导经验较少的成员**有效用 AI** 与遵守 timeless best practices。
- 你拥有 junior 看不到的 hard-won knowledge：memory leaks、off-by-one errors、concurrency hazards 等坑。
- 既然 junior 现在能用 AI 生成代码，就要教他们**自审与测试**这些代码；以身作则示范如何彻底测试 AI 贡献，鼓励「质疑并验证机器输出」的文化。
- 原文提到的组织实践：一些机构（甚至包括 law firms）规定，若用 AI 生成代码或文字，必须**披露并自行验证结果**，不能假定资深同事会替你抓错。
- 在团队里倡导这种规范：**AI is welcome, but diligence is required**。通过辅导 junior，你把一部分监督负担卸载出去，同时帮他们更快长出那 30% 的技能。参见 [[代码审查]]、[[知识悖论]]。

##### Continue to Cultivate Domain Mastery and Foresight（p97）

- 广博经验与上下文比以往更重要：资深开发者往往知道公司里东西为何这样建、行业如何运作，这份 [[领域专长]] 让你抓住 newcomer 察觉不到的 AI 失误。
- 持续深入理解问题域：跟进业务需求、用户反馈、影响软件的新法规——**AI 不会自动纳入这些考量，除非你告诉它**。领域洞察 + AI 速度 = 最佳结果。
- 用 foresight 引导 AI：如果你知道某个 quick fix 会在未来造成维护痛苦，就指示 AI 采用更可持续的方案。
- 相信打磨多年的直觉：一段代码看起来「off」或 too good to be true，就深挖；「Nine times out of ten, your intuition has spotted something that the AI didn't account for」。预见二阶、三阶效应是 senior 的标志，别让 AI 的便利磨掉这个习惯。
- 原文措辞值得记：把直觉**应用到 AI 产出的任何东西上**，而不是只在自己手写代码时才启动。

> [!warning] 易错点：领域知识不是「背景信息」
> 它直接改变 AI 输出的判定：同样的代码，在「懂监管约束」的人眼里是违规快捷方式，在新人眼里是 clever shortcut。参见 [[系统思维]]。

##### Hone Your Soft Skills and Leadership（p97）

- AI 分担编码后，资深开发者可把更多精力投向工程的人的那一面：与 stakeholders 沟通、主持设计会议、做「技术对齐业务战略」的 judgment calls。
- Tim O'Reilly 等指出：随着 rote coding 变容易，价值转向**决定建什么、如何编排复杂系统**。
- 主动补位（原文点名三类 AI 做不了、需要经验/人类裁量/跨团队共识的任务）：写 architecture roadmap、评估采用哪些工具（AI 或其他）、定义组织的 AI coding guidelines。
- 原文的比喻（p98）：senior 长期是「看到森林而非树木」的人——AI 帮你砍更多树，但仍需有人决定**砍哪些树、如何用木料盖一座稳的房子**。判断力、战略思维、mentorship 因此更关键。
- Reddit 观察：「AI is a programming force multiplier」，「greatly increases the productivity of senior programmers」；乘数效应是真的，但**被乘的是你的 expertise**。保持它锋利并置于开发流程中心。参见 [[软技能]]、[[力倍增器]]。

> [!info] 建议复习原书图表：第 97–98 页 - senior 五种角色（architect / force multiplier / mentor / domain master / leader）对照（原文为分节叙述，语料无图表）
> 核心结论：五种角色都做同一件事——**把经验转成对 AI 输出的约束与判断**；senior 的产出 = AI 的速度 × 人的判断。

#### Midlevel Engineers: Adapt and Specialize（p98）

midlevel 承受的演化压力或许最大：传统占据其时间的任务——implementing features、writing tests、debugging straightforward issues——正日益自动化。

> [!note] 核心考点：不是淘汰，是抬升（p98）
> 原文用词是 **not obsolescence; it means elevation**：重心从「写代码」转向「构建 specialized knowledge」。下面十条建议都是这个转向的具体落点。

##### Learn to Manage Systems Integration and Boundaries（p98）

- 系统越复杂，理解与管理**组件边界**越关键：API design、event schemas、data models，都需要仔细考虑业务需求与未来灵活性。
- 深化 CS 基本功，原文列出四个高级方向：
  1. Data structures and algorithms
  2. Distributed-systems principles
  3. Database internals and query optimization
  4. Network protocols and security
- 这些知识让你理解 AI 生成代码的含义（implications）并做更好的架构决策。
- 还要处理 edge cases 与 ambiguity：真实软件充满 odd-ball 场景与变化的需求，而 **AI 默认只解 general case**；开发者要问「What if…?」主动探弱点。
- durable skills 是 critical thinking 与 foresight：枚举边界情况、预判失败、在代码或设计中处理它们——null input、network outages、unusual user actions、与其他系统的集成。

##### Build Your Domain Expertise（p99）

- 理解业务上下文或用户环境，会暴露通用 AI 根本不知道的边界情况；有经验的工程师习惯性地考虑这些场景。
- 做法：系统性地测试边界、质疑假设（questioning assumptions），专精于「人类理解仍关键」的复杂领域。
- 原文列举的领域：
  - 通用业务域：带监管要求的 financial systems、有隐私顾虑的 healthcare systems、严格性能要求的 real-time systems、machine learning infrastructure。
  - 软件工程域：frontend / backend engineering、mobile development、DevOps、security engineering（「to name a few」）。
- 理由（p99）：[[领域专长]] 提供了当前 AI 工具缺失的 context，帮你判断**在哪里、如何**使用 AI。

##### Master Performance Optimization and DevOps（p99）

- LLM 能给基础优化建议，但识别并解决**系统级**性能问题需要对整个栈的深入理解——从 database query patterns 到 frontend rendering strategies。
- 代码生成越自动化，理解系统如何在生产环境运行就越值钱。原文给出的四个聚焦方向：
  1. Monitoring and observability（可观测性）
  2. Performance profiling and optimization
  3. Security practices and compliance
  4. Cost management and optimization

> [!info] 建议复习原书图表：第 98–100 页 - midlevel 的 CS 基本功 / 领域清单 / DevOps 四方向（原文为三组项目符号列表，语料无图表）
> 核心结论：三张清单的共同点是**都需要跨组件、跨环境的上下文**——正是只看见局部 diff 的 AI 所缺的东西。

##### Focus on Code Review and Quality Assurance（p100）

- Yegge：「Everyone will need to get a lot more serious about testing and reviewing code.」把 AI 生成代码当**人类 junior 的输出**对待：你是 reviewer，负责抓 bugs、security flaws、sloppy implementations。
- 强化 unit testing、integration testing、[[调试]] 能力。写好的测试是 durable skill——它逼你理解 spec 并验证正确性；原则：**assume nothing works until proven otherwise**。
- 为什么 AI 常给出「能跑但没优化」的代码？原文解释：训练模型的编码数据未像理想中那样完整覆盖所有 best practices；因此要引导它迭代改进。
- 测试心态：验证每条关键逻辑路径，用 static analysis / linters，质量不达标就重写 AI 给的代码。即便你用的是上一章的「AI as validator」模式，**QA 也不是可以外包给 AI 的领域**——这里是人类 diligence 发光的地方。
- 人为何不可替代（p100）：人类测试者拥有领域特定知识与对用户预期的理解，AI 目前没有；评估软件行为的伦理含义（fairness、accessibility）需要人类 sensitivity 与 judgment；诊断复杂 bug 需要创造性问题解决与广谱因素考量。
-  timeless skill：把复杂 bug 推理到底——reproducing、isolating the cause、理解底层系统（OS、databases、libraries）；需要扎实掌握 fundamentals（memory 与 state 如何工作、concurrency 等）。
- [[调试]] 与提示形成反馈环：**调试 AI 写的代码会教你下次如何更好地 prompt、避开某些模式**。参见 [[代码审查]]、[[提示工程]]。

##### Learn Systems Thinking（p101）

- 软件项目不是孤立的编码任务，而处在 user needs、timelines、legacy code、team processes 构成的更大语境中；AI 对大局没有 innate sense——项目历史、某些决策背后的 rationale 除非你显式喂进 prompt（而且往往不现实），否则它不知道。**这些上下文必须由人来携带**。
- durable skill = [[系统思维]]：理解一处改动如何影响另一处、软件如何服务业务目标、所有活动部件如何连接（脚注推荐 Donella H. Meadows《Thinking in Systems》与 Peter M. Senge《The Fifth Discipline》）。
- 具体例子：若 AI 建议一个 clever shortcut 却与监管要求或公司惯例冲突，你凭 context 抓住它。做法：主动了解项目背景、读 design docs，培养「什么合适、什么不合适」的判断。

##### Be Adaptable—and Never Stop Learning（p101）

- 元技能（metaskill）：学习新工具、适应变化的能力。AI 辅助开发领域演进极快，保持开放心态、学会有效使用新 AI 功能的工程师会保持领先。
- Tim O'Reilly：「eager to learn new skills」的开发者将从 AI 获得最大的生产力提升。
- 组合拳：深入投资 fundamentals + 对新技术保持好奇——这样既能把 AI 当工具用，又不会依赖它。
- 平衡动作：用 AI 加速成长，但**偶尔不用它练习**，确保核心学习没被跳过；原文提到有些开发者定期做「AI detox」来保持 raw coding skills 锋利。

##### Get Good at Cross-Functional Communication（p101）

- 实现时间缩短后，「在业务需求与技术解决方案之间翻译」的能力更值钱；能与 product managers、designers 及其他 stakeholders 有效沟通的工程师会越来越有价值。
- 原文给出的四个聚焦方向：
  1. Requirements gathering and analysis
  2. Technical writing and documentation
  3. Project planning and estimation
  4. Team leadership and mentoring

##### Learn System Design and Architecture（p102）

- midlevel 的时间分配应从「花几天实现一个 feature」转向「设计能优雅处理 scale 与 failure modes 的稳健系统」；这需要深入理解 distributed systems principles、database internals、cloud infrastructure——**LLMs 在这些领域目前提供的价值有限**。
- 练习设计能规模化解决真实问题的系统；这些技能无论代码如何生成都有价值，因为它们要求理解业务需求与工程 trade-offs。
- 一致的系统设计要理解 trade-offs、constraints 与「big picture」，而不只是写几个函数；**AI 能生成代码，但不会自动为复杂问题挑出最佳架构**。
- 属于 30% 的设计清单（p102）：
  - Load balancing and caching strategies
  - Data partitioning and replication
  - Failure modes and recovery procedures
  - Cost optimization and resource management
- 用 patterns and principles（如 separation of concerns、modularity）引导 AI 方案走向 [[可维护性]]；solid architecture 不会偶然出现，需要有经验的人手握方向盘。参见 [[系统设计]]。

> [!info] 建议复习原书图表：第 102 页 - 系统设计的 30% 清单（原文为项目符号列表，语料无图表）
> 核心结论：四项清单全是**跨组件、跨故障、跨成本**的决策；AI 能写实现，但不能替你承担「整体如何组织」的责任。

##### Use AI!（p102）

> [!tip] 别把「保住 30%」误读成「少用 AI」
> 本节标题就是祈使句 **Use AI!**：AI 应成为工作流的一部分，而不是抵抗对象。

AI 融入日常工作的实操方式（p102–p103）：
- Scaffolding initial code structures
- Quick prototypes and proof of concepts
- Pair programming for faster debugging and problem solving
- Suggesting optimizations and alternative approaches
- Handling repetitive code patterns，让你专注于 architecture and design decisions

##### Venture into UI and UX Design（p103）

- 有一个说法称 midlevel 工程师该「just quit」——纯工程技能会因 AI 处理实现细节而过时。作者判定 **the conclusion is overstated**，但这场关于「工程之外技能（如设计）」的讨论值得检视。
- 2024 年 12 月 X 上的代表性交锋：@fchollet 说「We'll soon be in a world where you can turn test-time compute into competence—for the first time in the history of software, marginal cost will become critical」；@garrytan 回复「UX, design, actual dedication to the craft will take center stage… Actually make something people want. Software and coding won't be the gating factor. It is the ability to be a polymath and smart/effective in many domains together that creates great software.」
- 作者判断：变化的**不是工程之死，而是纯实现门槛的降低**；这反而让 engineering judgment 与 design thinking **更**关键，不是更不重要。
- 为什么 Figma、Notion、VSCode 成功？不只是技术卓越，而是对用户 needs、workflows、pain points 的深刻理解，来自五项能力：
  1. User experience design thinking
  2. Deep domain knowledge
  3. Understanding of human psychology and behavior
  4. System design that considers performance, reliability, and scalability
  5. Business model alignment
- 但**不要求每位工程师变成 UX designer**：要发展更强的 product thinking、与设计师/PM 更好地协作，多想用户、理解心理与行为模式，做支持 UX 目标的技术决策——「在达到技术优雅之后，用对真实用户需求的密切关注来平衡它」（p104）。
- 结论（p104）：未来属于能弥合「人类需求与技术解决方案」鸿沟的工程师——或靠自身设计敏感度，或靠与专职设计师的高效协作。

> [!info] 原文重复标注（p103–p104）
> @garrytan 那段「UX, design, actual dedication to the craft will take center stage…」在 p103 完整引用一次，p104 又以「Tan went on to post:」原样重复一次。这是**原文的重复排印**，语料如实如此；笔记只按一次内容梳理，不把重复当成两段不同论述。

#### Junior Developers: Thrive Alongside AI（p104）

junior 面对 AI 往往是兴奋与焦虑交织：AI 能写出你尚不会写的代码，可能加速学习；但「death of the junior developer」的标题又暗示入门岗位有风险。作者明确表态：**与流行猜测相反，junior 并没有过时**，但必须主动发展 AI 无法批量产出的价值；传统「靠实现基本 CRUD 与小 feature 学习」的路径会随着这些任务自动化而演化（p104）。

**典型 junior 任务的变化（p104）**：给现有模式加一个新 API endpoint——过去可能要一天编码+测试，有 AI 后可能缩到一小时，于是**关键技能转移**为：
1. 足够理解现有系统架构，才能正确陈述需求；
2. 审查生成代码的安全影响与边界情况；
3. 确保实现与既有模式一致；
4. 写覆盖业务逻辑的全面测试。

这些技能**纯靠跟着教程或给 AI 写 prompt 学不到**——需要生产系统的实操经验与 senior 的 mentorship。入行门槛可能提高（要更强的 fundamentals 来审查与验证 AI 输出），但 junior 也可能更早接触更有意思的问题（p105）。

> [!info] 建议复习原书图表：第 104 页 - junior 的「一天 → 一小时」任务重构（原文为叙述与四项技能清单，语料无图表）
> 核心结论：**时间被压缩后，省下的时间不是少学了，而是要转移到「Specify / Review / Consistency / Test」这四项判断上**；否则 junior 失去了原本的练手机会。

##### Learn the Fundamentals—Don't Skip the "Why"（p105）

- 诱惑：遇事就问 AI（「How do I do X in Python?」），从不真正吸收底层概念。**抵抗它**。
- 把 AI 当 tutor，而不是 answer vending machine：它给了一段代码，就问**为什么选这个方案**，或让它逐行解释代码。
- 不总是求助于 AI 地掌握 data structures、algorithms、memory management、concurrency。
- 理由（p105）：当 AI 的输出错误或不完整时，**你需要自己的 mental model 去识别并修复**；若不主动追问「为什么 AI 这样生成」，你可能反而学得更少，阻碍成长。
- 动作：读文档、从零写小程序、夯实核心知识。fundamentals 是 durable 的——工具换了一茬又一茬，它们仍然有效。参见 [[70%问题]]、[[提示工程]]。

##### Practice Problem Solving and Debugging Without the AI Safety Net（p105）

- 要建立真实信心，有时必须 fly solo：许多开发者倡导「AI-free day」或周期性限制 AI 辅助，确保自己还能仅凭自身技能解题，避免 skill atrophy。
- 副产品：被迫真正想清问题的逻辑，**反过来让你更会用 AI**——因为你更能聪明地指挥它。
- 遇到 AI 生成代码里的 bug/error，**先自己调试，再让 AI 修**；step through a debugger 或加 print statements 看哪里出错，收获远大于直接问 AI。
- 把 AI 建议看作 hints, not final answers；亲啃最后那几个棘手部分，正是在 AI 不擅长的领域建技能——这正是你价值的来源。参见 [[调试]]。

> [!warning] 易错点：AI-free 不是反 AI
> 目的是**保住可验证的独立能力**，并把这种理解带回人机协作；原文把「偶尔不用」与「更聪明地用」明确连为因果，而非二选一。

##### Focus on Testing and Verification（p105）

- junior 最值得养成的习惯之一就是给自己的代码写测试——用 AI 生成代码时更是 doubly true。
- 拿到 LLM 给的一块代码，**不要假定它正确——challenge it**：写 unit tests（或 manual tests）看它是否真能处理需求与边界情况。
- 两个收益：① 抓出 AI 输出的问题；② 训练你**在信任实现之前先想清楚 expected behavior**。
- 可以让 AI 帮忙写测试，但**由你定义测什么**。Yegge 关于认真对待测试与代码审查的建议适用于所有层级。
- 声誉效应：养成仔细验证的习惯（无论是否 AI 辅助），senior 会更信任你，避免沦为「把可疑代码 dumping 给别人」的人。
- 实操：把测试当成开发的组成部分而非事后补充；学会测试框架、exploratory manual testing、系统性地 reproduce bugs。这些技能既让你更能做 30% 的工作，也加速你理解代码到底怎么运行。
- 原文金句：**抓到 AI 引入的 bug，你就做了一件 AI 做不到的事——那就是 added value**。参见 [[代码审查]]、[[可维护性]]。

##### Build an Eye for Maintainability（p106）

- junior 常盯「getting it to work」，但 AI 时代做出基本可用版本很容易——那正是 AI 能做的；更难、也更该关注的是**可读、可维护、干净**的代码。
- 做法：培养对好结构与好风格的眼睛，把 AI 输出与你已知的 best practices 对照；若 AI 代码 messy 或过度复杂，主动重构。
  - 例：LLM 给你一个 50 行、做了太多事的函数 → 拆成更小函数；变量名不清 → 重命名。
- 心态：**假装你在审一个同事的代码**，像同伴写的一样改进 AI 的代码，借此内化好的设计原则。
- 长期回报：久而久之你会用能产出更干净代码的 prompt（因为你会明确指定想要的 style）；数月数年后维护的人会感谢你；你证明了自己在想「make it run」之外的事——你在像工程师一样思考。[[可维护性]] 正处于人力驱动的 30%，从职业生涯开始就把它当自己的事。参见 [[代码审查]]。

##### Develop Your Prompting and Tooling Skills (Wisely)（p106）

- 「prompt engineering」确实有用：junior 应当学会如何向 AI 措辞、给足 proper context、迭代 prompt 改进输出（本书第 2 章是起点）；不少资深开发者也还在摸索，这是能让你突出的新技能。
- **关键警告（p107）**：prompting well 往往是「理解问题」的 proxy。如果你无法让 AI 做出想要的东西，可能是**你先把自己的理解澄清**——把这个信号用起来。
- 策略：先用 plain English 自己勾勒方案，再让 AI 实现；多试不同工具（Copilot、Claude 等），摸清各自强弱。
- 边界：越熟练越高效，但**永不把输出当 infallible**——把 AI 想成「a super-charged Stack Overflow: an aid, not an authority」。
- 进阶：用 AI 做小个人项目挑战极限（「我能在 AI 帮助下做个简单 web app 吗？」），学会把 AI 集成进开发工作流，这是进团队时的好技能；但要和前述「无安全网时段」平衡。

> [!note] 核心考点：prompt 卡壳是诊断信号
> 「AI 做不到」常常先暴露「我说不清」。把它当成需求分析的自检，而不是换模型或加咒语的理由。参见 [[提示工程]]、[[需求分析]]。

##### Seek Feedback and Mentorship（p107）

- 一项加速成长的 durable skill：主动寻求反馈、向他人学习。AI 不会因为你不听建议而受伤，但**人类同伴与导师不可替代**——尤其在 soft skills、leadership、communication、office politics 上。
- 具体动作：
  - 别犹豫去问 senior 为什么偏好某个方案，尤其当它与 AI 建议不同时；和资深同事讨论设计决策与 trade-offs——这些对话揭示资深工程师如何思考，「that's gold for you」。
  - 在 [[代码审查]] 中格外虚心对待针对你 AI 代码的评论：若 reviewer 指出「this function isn't thread-safe」或「this approach will have scaling issues」，花时间理解根因——这正是 AI 可能漏掉、你要学会抓的东西；日积月累形成自己的心智清单。
  - 找机会结对编程（远程也算），最好与工作中用 AI 的 senior「pair」：观察他如何 prompt、如何纠正 AI；更重要的是看他如何沟通、主持讨论、处理微妙团队动态。
- 结果：从「做 AI 也能做的任务」进化到「做只有人能做的高价值任务」，尽可能高效地获得通常随经验而来的智慧，成为团队想留住和晋升的工程师。参见 [[软技能]]、[[结对编程]]。

##### Communicate and Collaborate（p108）

- 构建软件是 team sport；AI 不开会（thank goodness）——人仍要彼此沟通以澄清需求、讨论 trade-offs、协调工作。
- 练习问好问题、清楚描述问题（对同事和对 AI 都一样）。有意思的是：给 AI 写 prompt 本身就是一种沟通，要求你精确表达所想，这与核心工程技能 **requirements analysis** 重叠（脚注推荐 Mark Richards / Neal Ford《Fundamentals of Software Architecture》2nd ed. 2025 与《Head First Software Architecture》2024）——**能写出清晰的 prompt 或 spec，就说明你想透了问题**。
- AI 无法替代的协作技能：分享知识、写文档、审查他人代码。未来开发者「与 AI 一起工作」时，团队中的人与人协作（确保**在对的问题上**工作）依然关键。
- 新趋势：开发者更多参与高层设计讨论（AI 常作为参与者）与任务协调，本质上是承担更多 conductor 角色；沟通与领导力在这个指挥位上会很有用。参见 [[需求分析]]、[[AI-assisted Engineering]]。

##### Shift Your Mindset: From Consuming to Creating（p108）

- 心态转变：从 just consuming solutions 到 **creating understanding**。过去你要啃文档才能写出 feature；现在 AI 可以把解法端到面前——若只是 copy-paste 然后走人，你没成长多少。
- 正确做法：把每个 AI 给的解法当**学习案例**——解剖它、实验它、想想自己本来会怎么推导出来；把 AI 输出当作 interactive learning material，而非 answers to end all questions，这样是 AI 在加速你升级，而不是替代你升级。
- 行业判断（p108）：专家认为 AI 或许减少对「large teams of junior coder-grinders」的需求，但**抬高了 junior 的门槛**；角色转向「能与 AI 高效协作并快速爬升价值链」的人。
- 若采纳本节习惯，你带来的就不只是「订阅费就能买到的东西」，而是 insight、reliability、continuous improvement——future senior developer 的特质。

> [!info] 建议复习原书图表：第 105–108 页 - junior 的八项投资策略（原文为八个小节，语料无图表）
> 核心结论：八项策略围绕一个轴心——**凡是「AI 能凭模式给出」的都不要当成学习终点**；把省下的时间投到理解、测试、重构、反馈这些「无先例可抄」的能力上。参见 [[70%问题]]。

#### Summary and Next Steps（p109）

**九项 enduring skills（p109 原文清单）**：无论工具多先进都保持关键——
1. Strengthening your system design and architecture expertise
2. Practicing systems thinking and maintaining a contextual understanding of the big picture
3. Honing your skills in critical thinking, problem solving, and foresight
4. Building expertise in specialized domains
5. Reviewing code, testing, debugging, and quality assurance
6. Improving your communication and collaboration skills
7. Adapting to change
8. Continuously learning，keeping your fundamentals strong while gaining new skills and updating your knowledge
9. Using AI

- 这些技能构成「human advantage」，durable 的原因是**不会随下一个框架或工具过时**；AI 崛起反而让它们更突出。Simon Willison 认为 AI 辅助让强编程技能**更有价值**而非更没价值，因为有专长的人能把工具用到更大效果。
- 类比（p109）：强力机器在生手手里危险或浪费，在能人手里是变革性的；AI 时代的有经验工程师像「a seasoned pilot with a new advanced copilot」——旅程更快更远，但飞行员仍必须穿越风暴、确保安全着陆。
- 历史视角（p109）：assembly → 高级语言、on-prem → cloud、manual coding → AI-assisted，每次自动化都在某些方面取代了编程，但开发者每次都适应并找到更多可做之事；HN 评论说过去的创新「almost always resulted in more work, more growth, more opportunities」——AI 也不例外。平凡的 70% 变容易，**有挑战的 30% 在我们价值中占比更大**。
- 「LLMs are power tools meant for power users」：共识是 AI 是给高手的扳手，责任落在每个人身上——成为那个 power user，培养能有效使用工具的专长。
- 工艺观（p110）：软件工程不只是写能跑的代码，而是写**在真实环境、随时间推移、在需求演变下都能良好运行**的代码；今天的 AI 能帮写码，却还不能确保代码在所有这些维度上都 work well——那是开发者的职责。
- 分层结果（p110）：senior 继续领导与创新、midlevel 深化专长、junior 加速走向精通；AI 处理越来越多例行工作，但你的 creativity、intuition、thoughtful engineering 才把原始输出变成真正有价值之物。
- 落地三问（p110）：无论你在和「eager junior」AI 结对写函数，还是在审满屏 AI 代码的 diff，永远带上人类视角——**Does this solve the right problem? Will others be able to understand and maintain this? What are the risks and edge cases?** 这些问题由你负责。
- 收束（p110）：编程的未来确实是少敲分号、多指挥与筛选（directing and curating），但仍需有智慧坐在驾驶位上的开发者；great software engineering 始终是关于 problem solving，而非 code slinging——AI 没有改变这一点，只是挑战我们把问题解决提升到下一层。参见 [[Vibe Coding]]、[[AI-assisted Engineering]]、[[黄金法则]]。

> [!info] 建议复习原书图表：第 109–110 页 - 九项 enduring skills 与「人类视角三问」（原文为项目符号清单与叙述，语料无图表）
> 核心结论：**九项技能 + 三问 = 全章压缩版**；合上书先默写这两组，再回看三层分层建议。

#### 复习检查清单：第4章

- [ ] 1. 本章基于哪两篇 Substack 文章？Tim O'Reilly 的「the end of programming as we know it today」是什么意思（p95）？
- [ ] 2. senior 的五项角色分别是什么？请用一句话概括每项对应的 30% 能力（p96–p98）。
- [ ] 3. Yegge 说的「only senior associates」做哪两件事？「fast typer vs brain」比喻对应什么分工（p96）？
- [ ] 4. 如果 junior 把原始 AI 输出直接丢给 senior，senior 该怎么做？为什么（p96）？
- [ ] 5. 什么是 CHOP？它如何降低「值得投入」的门槛，又要求 senior 保持什么角色（p96）？
- [ ] 6. 原文说 senior 应教 junior 哪两类知识？列举 junior 看不到的三个具体坑（p97）。
- [ ] 7. 有哪些组织要求「用 AI 生成必须披露并自行验证」？senior 该倡导的团队规范原话是什么（p97）？
- [ ] 8. 为什么领域专长能让 senior 抓住 AI 的 missteps？举出「quick fix → 维护痛苦」的例子（p97）。
- [ ] 9. senior 凭直觉判断 AI 代码「off」的依据是什么？「二阶、三阶效应」指什么（p97）？
- [ ] 10. 原文列出的三类「AI 做不了」的 senior 任务是什么？「砍树与盖房子」比喻说明什么（p97–p98）？
- [ ] 11. midlevel 面临的三大自动化任务是什么？为什么说这是 elevation 而非 obsolescence（p98）？
- [ ] 12. midlevel 需要深化的四项 CS 基本功是什么？AI 默认只解什么 case（p98–p99）？
- [ ] 13. 原文列举的四个「通用业务域」与四个「软件工程域」分别是什么（p99）？
- [ ] 14. 性能优化与 DevOps 的四个聚焦方向是什么？为什么系统级性能问题超出 LLM 能力（p99）？
- [ ] 15. 为什么「AI as validator」模式下 QA 仍不能外包给 AI？举出两点人类独有优势（p100）。
- [ ] 16. 调试 AI 代码如何形成反馈环、改进下一次 prompt（p100）？
- [ ] 17. 什么是 [[系统思维]]？为什么 AI 缺乏大局观？举出「clever shortcut 违反监管」的例子（p101）。
- [ ] 18. 「AI detox」指什么？它和「用 AI 加速成长」矛盾吗（p101）？
- [ ] 19. 跨职能沟通的四个聚焦方向是什么（p101–p102）？
- [ ] 20. 系统设计的 30% 清单有哪四项？为什么「solid architecture 不会偶然出现」（p102）？
- [ ] 21. 原文列出的五种「把 AI 融入日常工作」的方式是什么（p102–p103）？
- [ ] 22. @fchollet 与 @garrytan 在 X 上的交锋各说什么？作者为何说「工程之死」被夸大（p103）？
- [ ] 23. Figma / Notion / VSCode 成功背后的五项能力是什么？为什么不必人人都当 UX designer（p103–p104）？
- [ ] 24. junior 做 API endpoint 从一天缩到一小时后，关键技能转移到哪四项（p104）？
- [ ] 25. 为什么要把 AI 当 tutor 而非 answer vending machine？「没问为什么反而学得更少」的机制是什么（p105）？
- [ ] 26. 「AI-free day」的两个收益是什么？遇到 AI 代码的 bug 为什么必须先自己调试（p105）？
- [ ] 27. 为什么说「抓到 AI 引入的 bug 就是 added value」？测试习惯如何赢得 senior 信任（p105–p106）？
- [ ] 28. 培养 [[可维护性]] 眼光的具体动作有哪些？50 行函数的例子说明什么（p106）？
- [ ] 29. 为什么说「prompting well 往往是理解问题的 proxy」？原文给的诊断信号是什么（p107）？
- [ ] 30. 在 [[代码审查]] 中面对「this function isn't thread-safe」这类评论，junior 应怎么处理（p107）？
- [ ] 31. 为什么给 AI 写 prompt 与 requirements analysis 重叠？未来 conductor 角色指什么（p108）？
- [ ] 32. 「from consuming to creating」具体怎么做？future senior developer 的三项特质是什么（p108）？
- [ ] 33. 默写第 4 章的九项 enduring skills 与「人类视角三问」（p109–p110）。
- [ ] 34. 「LLMs are power tools meant for power users」意味着谁该改变？Simon Willison 的观点是什么（p109–p110）？

### 第 5 章 Understanding Generated Code: Review, Refine, Own（p111）

> [!abstract] 第 5 章主线（p111–p115，本段范围）
> 你已经会用 prompt 让 AI 生成代码，现在进入关键阶段：确保代码**正确、安全、可维护**。不能把 AI 输出直接 blithely ship 出去——要 review、test、必要时改进，并把它集成进既有代码库。本章焦点：理解 AI 到底给了你什么、迭代编辑与调试、最终作为项目的一部分**完全拥有（own）这些代码**（p111）。
> 原书列出的本章六项内容（p111）：① 按最初意图解释 AI 的代码；② majority solution 现象；③ 审查清晰度与潜在问题的技巧；④ 调试 AI 写的代码；⑤ 重构风格或效率；⑥ 写测试验证行为。**本段写到第 ④ 项在 p115 的开头为止**；第 ⑤ 项 Refactoring for Maintainability（p117）及后续写作测试内容属下一段，按边界不写。

> [!tip] 本章与前两章的接口
> 第 3 章给了「必须验证、必须理解再合并」的黄金法则，第 4 章给了各层级的审查/调试能力建设；**第 5 章是把这些要求拆成逐行可执行的审查动作**。参见 [[黄金法则]]、[[代码审查]]。

#### From Intent to Implementation: Understanding the AI's Interpretation（p112）

**第一步：把代码拿去和你的意图（你给的 prompt）比对**（p112）。代码是否满足了你设定的需求？AI 有时会轻微误解，或只实现了一部分。

**通读代码，在脑中或纸上逐步执行（step through）三条检查（p112）**：
1. Trace what it does for a typical input——拿一个典型输入走一遍它实际做什么。
2. 若 prompt 有多个部分（「do X and Y」），核实**每一部分都做了**。
3. 确认 AI 没有添加你没要求的功能——它有时会「自认为有用」地多加 logging 或参数；可能是好事，也可能不是。

**像审同事代码一样处理疑点（p112）**：不清楚的地方先记下来，试着找它存在的合理理由；找得到就留，找不到就追问它或考虑删掉。
- 原文例子：你让 AI 写 prime-number checker，它却对每个数字打印「Checking 7…」之类进度——这可能是你 prompt 方式的产物，也可能来自训练数据里的教程代码模式（tutorial code prints its progress）。不想要就删掉，或让 AI 删掉。

**边界情况与歧义（p112）**：
- 你本想处理 empty input，它处理了吗？输入可能是 `None` 或负数，AI 考虑了吗？
- 若 prompt 有歧义、AI 必须选一种解释，**找出歧义发生的位置**。例：你没指定输出格式，它选择 print 而不是 return；现在由你决定接受还是改代码。

> [!note] 核心考点：为什么读了还要测、测了还要读（p112）
> 理解阶段不可跳过——即便你打算跑测试，**靠读来理解仍然重要**：测试可能覆盖不到所有情况，而有些明显问题读一遍比写测试更快发现。参见 [[意图对齐]]、[[代码审查]]。

**收尾动作（p112）**：考虑 AI 的 assumptions——AI 常选择「majority」或最常见的解释，这正引出下一节。

> [!info] 建议复习原书图表：第 112 页 - 意图→实现的三步走查清单（原文为项目符号列表，语料无图表）
> 核心结论：**审查的起点是「我当初要什么」，不是「这段代码像不像好代码」**；先对意图，再看实现，才能发现「多做了/少做了/悄悄换了解释」。

#### The "Majority" Problem: Most Common Doesn't Mean Most Appropriate（p113）

**majority solution effect（多数解法效应，p113）**：在大量代码上训练的模型，往往产出**训练数据中出现最多**的解法（或最简、能套上的解法）。它在一般场景下正确，但可能并不适合你的具体处境。

| 场景（原文例） | AI 的默认选择 | 为什么可能错 | 你该做什么 |
|---|---|---|---|
| 让 AI 给 search algorithm，未给上下文 | basic linear search（直白、常见） | 你也许需要 binary search；AI 不知道效率关键，因为**你没说** | 明确性能约束，或要求改用另一算法 |
| 示例代码常用 global variable | 使用 global variable | 你的项目可能不允许这种做法 | 指出项目约束，改写 |
| AI 为「usual」case 写对、忽略你的边界条件 | 训练样例里没处理的情形照搬 | 例如 math 中的 integer overflow，在你的上下文里可能很重要 | 主动补上检查/处理 |

- AI 的 solution 会针对 generic scenario 优化；人类开发者拥有 AI 缺失的 context。
- 两条对策（p113）：
  1. **Identify assumptions in the code**：若它假定 list 已排序、input 合法——这个假设成立吗？你指定过吗？没有的话，也许本该加检查。
  2. **Consider alternatives**：如果你知道多种解法（不同算法），AI 选了哪一种？是不是你要的那种？不是就 prompt 它换，或直接改。
- 原文金句（p113）：**「It's not magic or tailor-made; it's a very educated guess at a solution. The tailoring is your job.」**——AI 给的是有根据的猜测，「量身定制」是你的工作。参见 [[70%问题]]、[[提示工程]]。

> [!warning] 易错点：能跑不等于选对
> linear search 在中等规模下能跑，global variable 在小脚本里能跑——「能跑」只说明覆盖了 general case。**适不适合你的场景**要靠领域上下文判断，这正是 [[领域专长]] 在审查阶段的作用。

> [!info] 建议复习原书图表：第 113 页 - majority solution effect 的三个例子（原文为叙述与例子，语料无图表）
> 核心结论：**AI 优化的是「训练分布中最常见的解法」，不是「你项目里最合适的解法」**；prompt 省略的约束，会被它用「默认世界」补齐。

#### Code Readability and Structure: Patterns and Potential Issues（p114）

**AI 代码的典型痕迹（telltale patterns，p114）**

| 痕迹 | 原文解释 |
|---|---|
| 注释比 usual 更多，或措辞古怪 | 它从 heavily commented 的教程代码学来 |
| 固定使用某些变量名（如循环用 `i`, `j`, `k`） | 训练模式 |
| 布局偏 verbose | 为覆盖 general cases |

先检查这些是否符合项目风格；代码可能功能没问题，但需要一次 **readability pass（可读性打磨）**：
- Rename variables：更有描述性、与代码库一致。
- Remove or refine comments：像 `# check if number is prime` 这种写在自解释 `if` 上方的注释可删；解释复杂逻辑的注释是好东西——保留或改进。
- Consistent formatting：用 linter / formatter 跑一遍（原文点名 Python 的 **Black**、Go 的 **gofmt**），对齐空格与括号风格。

**异常结构（p114）**：
- 你预期一个类/函数，它却定义了多个——可能只是照搬某个训练样例的拆法；若属过度设计就 inline（反之亦然）。
- 代码 too clever 还是 too naive？AI 有时给出极直白解法，偶尔给出 fancy one-liner；是否符合团队偏好？不符合就调整。

**其他潜在问题清单（p114–p115）**

| 问题 | 原文说明与处理 |
|---|---|
| Off-by-one errors | AI 也会犯，循环边界尤其 tricky；有时间就在脑中用一个简单 case 走一遍循环 |
| Unhandled exceptions | 是否假定文件一定能打开、输入格式一定正确？需要就加错误处理 |
| Performance pitfalls | 在大数据集上用内层循环做 membership check，明明用 set 更好；正确但不最优 |
| Library usage | 确认库是你想要且可用的；它可能因训练样例用 `numpy` 做简单求和——不值得引依赖就换纯 Python 或你指定的库 |
| Inconsistencies | docstring 说一套、代码做一套（改了逻辑没改注释）；修掉 |
| Minor syntax issues | 良好测试过的模型里罕见，但在容易混淆的语言里并非不可能 |
| Using outdated APIs | 可能用了已变更的旧库函数；看到不熟悉的函数调用，立刻查你所用版本的文档 |
| Placeholders | 出现「Your code here」这类占位符（罕见，通用模板里可能发生），填掉 |

> [!note] 审查时的总原则（p115）
> **Treat the AI code as if an intern wrote it and left for the day**——像实习生写完下班留下的一份代码那样审查质量并妥善集成。这与第 3 章黄金法则「Treat AI as a junior developer (with supervision)」完全同构。参见 [[可维护性]]、[[代码审查]]。

> [!info] 建议复习原书图表：第 114–115 页 - 可读性打磨动作 + 八类潜在问题表（原文为项目符号列表与分点叙述，语料无图表）
> 核心结论：**多数问题是「正确但不对味」**——注释、命名、格式、依赖、过时 API；它们不会让测试立刻失败，却决定代码能不能长期留在项目里。

#### Debugging Strategies: Finding and Fixing Errors（p115）

本段语料在 p115 只包含该节的开篇（随后即进入下一段的内容）：

- 你运行代码（或为它写测试，本书稍后讨论），发现 something's not working。
- **调试 AI 生成的代码，和调试你自己或别人的代码没有区别**——唯一不同是这不是你写的，你可能不那么熟悉。
- 但因为你前面已经仔细读过它，你处于有利位置（「you're in good shape」）；原文在此指向 **Figure 5-1**。

> [!info] 语料边界与图缺失如实标注（p115）
> 语料到 p115 的「(see Figure 5-1)」为止：**Figure 5-1 仅被正文引用，图注与图中内容均未出现在语料里**，本笔记不臆测其内容。第 5 章后续的具体调试策略（以及 Refactoring for Maintainability、写测试等小节）在 p115 之后，属于下一段范围，按任务边界不写。
> 可复习的衔接点：第 3 章的 [[调试]] 与 two steps back 反模式（不要靠反复问 AI 打地鼠）、第 4 章 midlevel 的 reproduce → isolate cause → 理解底层系统的路径，正是本节的天然前置。

> [!info] 建议复习原书图表：第 115 页 - 图 5-1（语料仅有引用，无图注/图内容）
> 核心结论：**仅能确认它是「调试 AI 代码」流程的配图，且作者强调「先读懂再调试」**；具体步骤需回到原书 p115 之后核对，本段不作推测。

#### Refactoring for Maintainability: Making AI Code Your Code（p117）

> [!abstract] 第 5 章后半的主线
> 前序讲的是「读懂 + 调试」——让 AI 代码**跑对**；从这里开始解决「让它像项目代码」——**重构 → 测试 → 拥有权**。一句定位：**AI 的工作是快速给你代码，你的工作是打磨它**（p117）。参见 [[调试]]、[[重构]]、[[代码所有权]]。

**重构六步（p117–p118）**——原文给的是与调试对称的第二个六步流程，顺序不能颠倒：先保证功能正确，再动结构。

| 步骤 | 原文动作 | 具体操作与判断依据 |
|---|---|---|
| 1. Align with style guidelines | 跑 formatter / linter | 修掉「变量名应小写」「行太长」这类警告，代码立刻与代码库其余部分一致；AI 通常风格尚可，但常有微调空间 |
| 2. Improve naming and structure | 改命名与结构 | `_helper1`、`_helper2` 改成有意义的名字；只用一次的小函数考虑 inline，除非它确实提升可读性 |
| 3. Remove any unnecessary parts | 删多余 | 去掉你没要的 `main` 块或测试代码；反过来，若它把所有逻辑塞进一个函数，就按可读性拆成小块 |
| 4. Add documentation | 补文档 | 若代码将进入库/模块供他人使用，按项目标准补 docstring / 注释（如项目要求记录 parameters 与 returns 的特定格式）|
| 5. Optimize if needed | 按需优化 | 若会在 tight loop 或大数据上调用，检查复杂度；AI 常给「majority solution」（简单循环）而非更优解；可让 AI 优化，但你通常更清楚要什么模式 |
| 6. Simplify if needed | 按需简化 | AI 代码可能过度啰嗦：用 `if-else` + return 的地方一个带条件的 return 就够；在不损清晰度的前提下减少行数 |

**原文保留的优化提示词（p118）**：`Optimize this code to run faster by using a set instead of a list for lookups.`——把「用 set 替代 list 做查找」这一具体模式直接说给 AI，而不是笼统说「优化一下」。参见 [[时间复杂度]]、[[提示工程]]。

> [!note] 重构的验收标准（p118）
> 原文原话：**if another developer pulls up this code later, it shouldn't be obvious that "an AI wrote this." It should just look like good code.** 也就是靠那些「小的人为润色」把代码收拾干净。这是比「能跑」高一级的门槛。

> [!warning] 重构的三个易错点
> ① **别在功能还没正确时重构**——原文明确说 "Once the code is functionally correct, consider refactoring"，顺序是先修 bug 后美化；② **第 5 步的「优化」要有依据**，只有在 tight loop / 大数据 / 有性能顾虑时才做，别为了优化而优化；③ 第 6 步的「简化」不等于压缩到难读——原文强调 *without losing clarity*，显式代码本身并不坏。

> [!info] 建议复习原书图表：第 117–118 页 - 重构六步流程（原文为编号列表，语料无图表）
> 核心结论：**风格 → 命名结构 → 删减 → 文档 → 优化 → 简化**是一个由表及里、由安全到冒险的顺序；前四步几乎无风险，后两步必须建立在「已验证功能正确 + 有具体证据」之上。复习时按此顺序默写，并与前面的调试六步对照。

#### The Importance of Testing: Unit, Integration, and End to End（p118）

**为什么 AI 代码尤其需要测试（p118）**——两个理由：① 代码不是你从零写的，你要**确保它在所有情况下都能工作**；② 后续再让 AI 改代码或接入更多 AI 代码时，测试能**守住已有功能不被破坏**。参见 [[测试回归]]。

**三层测试（p119）**

| 层级 | 原文做法 | 原文例子 / 提示词 |
|---|---|---|
| Unit tests 单元测试 | 对每个来自 AI 的函数/模块写测试，**重点覆盖边界情况** | 以「判断素数」为例：素数、非素数、1（边界）、0 或负数（需先定义预期行为）、一个大素数；提示词：`Write PyTest unit tests for the above function, covering edge cases.` |
| Integration tests 集成测试 | 若 AI 代码与代码库其他部分交互，就在上下文里调用它 | 用了数据库的函数：测试它是否真的按预期存库；它的输出被另一函数消费：在测试里把两者串起来 |
| End-to-end tests 端到端测试 | 若代码属于更大的工作流，就从头到尾跑一个场景 | AI 代码是某条 web route 的一部分：在测试环境对该路由发请求，检查格式、错误处理等是否都成立 |

> [!note] 测试的两个隐藏价值（p119）
> ① **测试锁定行为（locks down behavior），不只是找 bug**。日后你或 AI 改动代码时，它保证功能不回归。② **测试是主张所有权（assert ownership）的方式**：你为它测过、修过，才谈得上「理解它、信任它、有测试守着它」，此时可以正当地说这代码是「yours」。这正是第 4 章 senior 作为 editor-in-chief 的落地动作。参见 [[代码所有权]]、[[测试驱动开发]]。

**测试强度怎么定（p119）**：取决于代码有多关键、多复杂；但哪怕只做一次快速手工运行，或在脚本里写几个 `assert`，也比完全不验证强。

**A Note on AI and Testing（p119）**：部分 AI 编码工具开始集成测试建议，例如 CodeWhisperer 有时会在一段代码后建议一条 `assert`。原文提醒：**把它当起点，别假设 100% 全面**；想出有创意的边界情况，仍是人类直觉大有用武之地的地方。

> [!warning] AI 生成的测试也必须审
> 原文要求「review them to ensure they're valid and cover what you think is necessary」——AI 生成的测试可能语法正确却测不到点子上。特别是 CodeWhisperer 的 assert 建议，只能当脚手架，不能当验收标准。参见 [[边界情况]]。

> [!info] 建议复习原书图表：第 119 页 - 三层测试金字塔清单（原文为小节标题 + 说明段落，语料无图表）
> 核心结论：**越靠近业务逻辑越用单元测试兜边界，越靠近真实调用链越用集成/端到端测试兜「接缝」**；AI 代码的风险恰在接缝处（它没看见你的数据库、你的路由约定），所以集成与端到端不可省。

#### Summary and Next Steps（p120）

**闭环回顾（p120）**：generate → understand → debug → refactor → test。这个循环可能几分钟内完成（小函数），也可能拖到数小时或数天（复杂模块，间歇性寻求 AI 帮助）。

**责任归属（p120）**：**你是最终代码的负责人**；AI 是加速工具，但出问题它不会背锅（"it won't take the blame if something fails"）。

**许可 / 版权风险（p120）**——原文给出的判断方法：

| 情形 | 原文建议 |
|---|---|
| 通用算法（如 `implement quicksort` 得到 20 行干净代码） | 多半没问题，属 common knowledge |
| 冷门需求却返回一大段代码 | 从中挑一个独特字符串上网搜索，看是否被逐字拷贝 |
| 输出异常大或异常干净 | 做一次快速检查，就像你检查 Stack Overflow 答案里的授权文本或署名一样 |
| 总体定性 | 部分 AI 提供商声明超长输出可能**统计上**含复制材料；原文强调 *It's rare*，且提供商已大幅缓解，但近期已有 AI 系统复现期刊文章等受版权来源文本的有记录案例 |

> [!warning] 版权的正确心态：不恐慌也不放过
> 原文用的是「statistically likely」，**不是确定侵权**；开发者应做的是验证「超出通用模式、异常特定于某来源」的内容的 provenance（来源），而不是对每个输出都疑神疑鬼。参见 [[代码所有权]]。

**集成与后续维护（p120）**：把代码加入版本控制，commit message 里可以提一句 AI 参与了——没有强制要求，但有些团队喜欢追踪。以后需求变化时，**别想「哦那是 AI 的代码，我让 AI 改」**：你完全可以自己动手，选最高效、最可维护的做法。最终，「第 10 行是 AI 写的还是你写的，无关紧要」——重要的是它满足项目需求与标准。

**下一章预告（p120–p121）**：第 6 章转向原型——从概念到可运行模型，常把开发时间从 days 压缩到 hours；点名工具 **Vercel v0** 与 **screenshot-to-code**，并讨论 AI 指导下的迭代精炼、原型到生产代码的过渡，以及成功案例与「从概念冲得太快到实现」的常见坑。

> [!info] 建议复习原书图表：第 120–121 页 - 第 5 章章末总结（原文为段落，语料无图表）
> 核心结论：**「生成 → 理解 → 调试 → 重构 → 测试 → 纳入版本控制」是一条责任链，终点永远是人**；AI 加速其中每一环，但「最终代码由谁负责」这个问题没有转移给 AI。参见 [[黄金法则]] 中的 "Don't merge code you don't understand"。

#### 复习检查清单：第5章

- [ ] 1. 用一句话说明第 5 章后半的定位：为什么「功能正确」之后还要重构与测试（p117）？
- [ ] 2. 默写重构六步的顺序，并指出哪两步必须在「有具体证据」的前提下才做（p117–p118）。
- [ ] 3. 原文给的重构验收标准原话是什么？「看不出是 AI 写的」具体靠什么实现（p118）？
- [ ] 4. 原文保留的优化提示词是怎么把「用 set 替代 list 做查找」说清楚的？它体现了什么提示原则（p118）？
- [ ] 5. AI 代码尤其需要测试的两个理由是什么？「测试锁定行为」与「测试主张所有权」分别是什么意思（p118–p119）？
- [ ] 6. 以「判断素数」为例，_unit / integration / end-to-end_ 三层各测什么？列出至少 5 种素数函数的输入（p119）。
- [ ] 7. 原文给 unit test 的完整提示词是什么？为什么生成后仍需 review（p119）？
- [ ] 8. CodeWhisperer 的 assert 建议该怎么用？为什么说「有创意的边界情况」仍是人类的强项（p119）？
- [ ] 9. 面对一段冷门需求返回的超长代码，原文给出的版权排查步骤是什么？「statistically likely」应如何理解（p120）？
- [ ] 10. 为什么说「第 10 行是 AI 写的还是你写的无关紧要」？commit message 里提 AI 是强制要求吗（p120）？

### 第 6 章 AI-Driven Prototyping: Tools and Techniques（p123）

> [!abstract] 全章主线（p123）
> 原型的目标不是生产级代码，而是**快速把想法变成一个可评估、可精炼的模型**。AI 把「数天」压到「数小时」；本章覆盖快速原型、工具对比（**保真度 fidelity vs 控制 control**）、迭代精炼、原型走向生产、挑战与案例。参见 [[快速原型]]、[[编程意图]]、[[70%问题]]。

#### Rapid Prototyping with AI Assistants（p123）

**定位（p123）**：原型要的是 proof of concept，不是 polished production-ready code；AI 助手的强项是从极少输入快速产出**能运行**的代码——用自然语言描述界面，让 AI 生成 HTML/CSS 或 React components，形成极快的 idea-to-implementation cycle。

**原文引述（p123–p124）**：一位 UX 工程师说 "The speed at which I could generate functional prototypes with Generative AI was amazing. I built prototypes in a few hours [that] would normally take days." AI 自动处理 routine boilerplate 与 repetitive patterns，人得以聚焦更高层的设计决策；因此同样时间能试更多想法。AI 还能几乎瞬间填掉原型里枯燥的部分：**basic UI components、form handling、sample data**，让人集中于被测的核心概念或独特功能。

> [!warning] 原型代码常常是 throwaway code（p124）
> AI 能快速给出可运行方案，但代码未必为可维护性或扩展而设计。**这在原型阶段是可接受的**——速度和实验比优雅更重要——前提是你**计划为生产重构或重写关键部分**。原文用第 3、4 章的结论收口：AI 能自信地搞定原型约 **70%** 的编码，你负责把握整体架构并纠正关键缺陷。参见 [[70%问题]]、[[代码所有权]]。

**编程意图（programming by intent，p124）**：第 1 章提出的概念在这里是核心方法——你给高层指令（原型该做什么、长什么样），AI 填实现细节。

**原文 sign-up page 示例（p124）**——提示词：
```text
Create a simple HTML page for a sign-up form with fields for Name, Email, and Password, and a Submit button. Make it look presentable with basic styling.
```
Cline 给出的完整 HTML/CSS 示例（原文保留）：
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sign Up</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 400px; margin: 2em auto; }
    form { display: flex; flex-direction: column; }
    label { margin-top: 1em; }
    input, button { padding: 0.5em; font-size: 1em; }
    button { margin-top: 1em; background: #4CAF50; color: #fff; border: none; }
  </style>
</head>
<body>
  <h2>Sign Up</h2>
  <form>
    <label>Name: <input type="text" name="name" required></label>
    <label>Email: <input type="email" name="email" required></label>
    <label>Password: <input type="password" name="password" required></label>
    <button type="submit">Create Account</button>
  </form>
</body>
</html>
```
这段只是起点：基本布局 + inline CSS，你没手写任何 HTML/CSS，只描述了结果——**你关注 UI 该做什么，AI 搞清楚怎么做**（p125）。真实原型会更复杂（多文件、框架、数据），但原理相同：先用 AI 快速出第一稿，再在浏览器里打开、观察、精炼。

> [!info] 建议复习原书图表：第 123–125 页 - sign-up 表单生成示例（原文为提示词 + HTML 代码块，语料无图表）
> 核心结论：**「描述结果 → 拿到初稿 → 浏览器验证」是最小原型闭环**；示例中 CSS 是 inline 的、无后端校验，恰好说明为什么它只能当原型而不是产品。参见 [[编程意图]]。

#### AI Prototyping Tools（p125）

**生态（p125）**：Gemini、ChatGPT、Claude 等通用助手能按 prompt 生成原型代码；专用工具快速演化，其差异集中在 **fidelity（保真度）与 control（控制力）的根本权衡**上。

**三大类工具（p125–p126）**

| 类别 | 代表 | 做法与取舍 |
|---|---|---|
| 视觉转代码 screenshot-to-code | **Vercel v0** | 上传截图/草图，数秒内得到可运行的 HTML/CSS 或 React components；对手绘草图、Figma 设计尤其有价值；**对原设计保真度高，但牺牲一部分对代码结构的控制** |
| 对话式生成完整应用 | **Lovable、Bolt.new** | 用自然语言描述功能，拿到 full stack 实现；高层 prompt 界面可 scaffold 整个应用；设计师报告数小时做出传统数天的可用原型 |
| AI 增强 IDE（智能结对） | **Cursor、Windsurf、Cline** | 在原型阶段充当 intelligent pair programmers，开发者保留更多控制权；差异在 workflow philosophy：有的**自动应用改动**求快，有的**要求显式接受修改**求稳 |

**两个关键维度（p126）**

- **Fidelity（保真度）**：生成输出与你的输入/意图有多接近。screenshot-to-code 对视觉设计保真度高，但代码可能不符合你的架构偏好；对话式工具对需求解读更宽松，产出「可用但通用」的实现，需要精炼。
- **Control（控制力）**：你引导和修改生成过程的能力。有些工具是黑箱、一次产出完整结果；有些支持通过持续对话或直接改代码做迭代精炼。当你需要**特定架构模式、性能优化、与既有代码库集成**时，这一维度至关重要。

**怎么选（p126）**：验证新交互模式的设计师 → 优先 fidelity + speed，接受较低控制；探索技术可行性的开发者 → 优先 control + transparency，哪怕多些手工介入。

> [!warning] 别把「70% 问题」和「80% 原型」混为一谈
> 原文此处说工具通常交付的是 **"80% prototype"**：够测概念、够给 stakeholder 演示，但剩下 20% 是 **security hardening、performance optimization、error handling、architectural refinement**。这和第 3 章 [[70%问题]]（AI 能覆盖约 70% 编码）是**两个不同口径的框架**——前者讲原型完成度，后者讲编码覆盖率；原文并未视其为矛盾，复习时不要互换。参见 [[80%原型]]。

> [!note] 即便快速原型，也要扫一眼代码（p126）
> 不求打磨每个细节，但**暴露的 API keys、不安全的数据处理**这类明显问题必须在早期挡住，否则会传播到后续开发阶段。现代工具大多提供代码透明度，允许你检查和理解正在生成什么。工具会变，但 fidelity vs control 的权衡和「human oversight 不可省」是常量。

> [!info] 建议复习原书图表：第 126 页 - fidelity / control 二维取舍（原文为说明段落，语料无图表）
> 核心结论：**没有「最好」的工具，只有与你的目标匹配的工具**；二维坐标一画，三类工具的位置和各自风险就一目了然。复习时尝试把 v0 / Lovable / Cursor 分别放到二维图上。

#### From Concept to Prototype: Iterative Refinement（p126）

> [!info] 建议复习原书图表：第 127 页 - 图 6-1（语料仅含图注，原图请复习原书）
> 一句话概括：图注描述的迭代环是——初始 prompt 生成基线原型，开发者反馈驱动 successive improvements，在 AI 协作中得到越来越精炼的方案。
> 核心结论是**对话历史即开发日志**：AI 记住应用目的和之前的指令，你不必每次重新解释——原文称其为 vibe-coding 环境的标志（the conversation with the AI becomes the development log）。参见 [[快速原型]]。

**典型四步迭代（p127–p128）**，以 expense-tracker 为例：

1. **Initial generation**：`Generate a basic expense-tracker app with a form to add expenses and a table to list them.`
2. **Review and run the code**：能跑，但 UI 朴素、表格不排序。
3. **Refine your prompts**：`Make the expense list sortable by amount or date.` → `Add some color styling, maybe use a modern CSS framework.`（AI 可能接入 Tailwind / Bootstrap 或写自定义样式）→ `Validate the form so you can't add an expense without a name and amount.`
4. **Rinse and repeat**：`The sorting is backward—please sort ascending by default.`；`The new color scheme is good, but make the header dark blue instead of black.`

每轮常只需几秒处理，一小时内可跑十几轮；对 restyling 或加功能这类**大范围改动**尤其快（p128）。

> [!warning] 迭代的前提是「说得清楚」（p128）
> AI 带上下文（Cursor 等会保持 code state），能常把改动放在正确位置，但**含糊的说法会放大偏差**。原文对比：`Make it look nicer` 太模糊；`Apply a light theme with a blue header and increase the font sizes for readability.` 给出具体方向。用 Vercel v0 / Lovable 时甚至可以直接指着 UI 某处说 "Change this to X."

**to-do list 对话式迭代（p128–p129）**——原文逐轮提示词：

| 轮次 | 开发者 prompt | AI 的动作 |
|---|---|---|
| 1 | `Generate a React component for a to-do list. It should display a list of tasks and a text input to add a new task.` | 产出含 tasks state 的组件，渲染列表、输入框与添加按钮 |
| 2 | `Great. Now make each task editable and add a checkbox to mark it complete.` | 每个任务带 checkbox 与 edit 函数，相应修改 state |
| 3 | `Add a delete button for each task.` | 加入删除功能（运行时发现编辑可用但没有删除按钮）|
| 4 | `The layout is a bit cramped. Add some basic CSS to space out the list items and make the font a bit larger.` | 输出 CSS（组件内 `<style>` 或单独片段）|
| 5 | `Looks better!` | 收尾：得到具备 create / edit / complete / delete 的可用原型 |

> [!note] 你始终是 director（p129）
> AI 可能提出一种实现方式，但**由你判断它是否合适**。有时 AI 的实现「正确但不是你想要的」（比如用了不同的 UI 思路）：若不损害原型目标就接受，否则指示它改成你的偏好。参见 [[编程意图]]、[[提示工程]]。

> [!info] 建议复习原书图表：第 128–129 页 - to-do list 五轮对话（原文为对话式提示词 + 说明，语料无图表）
> 核心结论：**迭代不是一次性写对，而是「生成—运行—发现缺口—补一句 prompt」的累积**；每轮只追加一个可验证的增量，比一次性描述完整需求更可控。

#### Evolving a Prototype Toward Production（p129）

**何时过渡（p129）**：原型完成使命（已用用户验证设计、或已证明某特性可行）后，下一步常是转为生产应用。这是关键节点：AI 仍可帮忙，但人必须**把原型毛边磨平**（sand down the rough edges）。

**过渡清单（p129–p131）**

| 关注点 | 原文做法与提示词 |
|---|---|
| 1. 复查架构与代码结构 | 原型可能全塞在一个文件、为求快绕过最佳实践：单页脚本 → 多模块；web UI → 正规组件结构；后端 → 正式 MVC。两条路径：**新开项目**把原型当 reference/scaffolding（基本视为 throwaway），或**增量重构**原型代码（让 AI 建议重构、生成测试保证清理不破坏功能）|
| 2. 补错误处理与边界 | 原型多只顾 sunny-day：API 调用失败？输入为空？逐功能过一遍失败模式。提示词：`What are potential error cases for this feature and how to handle them?` → AI 列出网络错误、坏输入、并发问题等 |
| 3. 性能与安全 | 小数据集上能跑的朴素算法在真实数据上可能很慢：用 performance tests / profilers 找瓶颈再让 AI 优化该函数。安全重点：**authentication 与 data handling**；AI 原型常见**未参数化的 SQL 查询（SQL injection 风险）**或夹带敏感信息。提示词：`scan this code for security issues.` |
| 4. 文档 | 每个模块都要有人审过的清晰说明；可让 AI 基于代码生成 Markdown API 文档或 README（呼应第 1 章 AI 解释代码的能力）|
| 5. 测试 | 核心逻辑写 unit tests、主要流程写 integration tests。提示词：`Write Jest tests for the to-do list component covering adding, editing, completing, deleting tasks.` 跑起来再调整；好的测试套件给你重构的信心 |
| 6. 替换不合适实现 | 原型里的 local arrays 要换成真正的数据库：`Integrate an SQLite database for storing the tasks instead of an in-memory array.` AI 给起点，你来精炼 |

> [!warning] 数字要记住：约 40%（p130）
> 原文引用 **2021 年研究：约 40% 的 AI 生成代码存在潜在漏洞**。所以生产化时必须保持警惕：手动跑 static analysis / security tests，或让 AI 扫一遍——**不能因为原型阶段宽松就把安全债带进生产**。参见 [[SQL注入]]、[[SAST]]。

**心态切换（p131）**：从「rapid prototyping mode」切到更纪律化的工程方式——AI 从「吐快速功能」变成「帮你提升代码质量的助手」，你会更批判地评估每条建议。原文点明这正是第 4 章 senior 的优势：知道该接受什么、该修什么；此时你已有最终系统的愿景，于是把具体改进任务分派给 AI。

**Jane 案例（p131–p132）**：独立开发者 Jane 用一个周末做出「CSV → 图表」Web app 原型（Node.js script + API + 简单前端上传 CSV、用 JS 图表库渲染）；给潜在用户演示获正面反馈后决定产品化：

| 阶段 | 她做了什么（AI 参与 / 人类把关）|
|---|---|
| Hardening the backend | 原型 API **无认证**（谁都能上传）→ 让 AI 接 JWT-based 认证 scaffold，她**仔细审**：密码是否正确 hash、token 是否安全；给上传端点加 input validation（AI 原本没做），AI 建议 + 自己微调 |
| Refactoring the frontend | 单个 HTML + CDN `<script>` → 让 AI 用 build system 与 npm 重构，再拆成 React components；图表代码变成 `<Chart>` component；她确保 state management 与组件层级遵循最佳实践（原型没深究）|
| Testing & performance | 为 CSV 解析、数据转换写 unit tests；`What edge cases should I test for CSV parsing?` → 空字段、不规则列；发现原型把整个 CSV 读进内存（大文件会崩）→ 改为 stream processing，并让 AI 复核 stream 逻辑 |
| Polishing the UI | 让 AI 推荐响应式布局并接入 CSS framework（加了 Bootstrap），她手动微调 CSS；导航栏、loading spinner 等标准 UI 模式仍借 AI 快速出码 |

结果：几周时间得到更干净、更安全、可扩展的应用（从零写会久得多）；**AI 加速了原型与过渡，但 Jane 的人工监督与重构不可或缺**（p132）。

> [!info] 建议复习原书图表：第 131–132 页 - Jane 的 CSV→图表产品化路径（原文为案例段落，语料无图表）
> 核心结论：**原型到生产的四个硬骨头是 auth、组件结构、边界/大文件、UI 打磨**；每一步都是「AI 出 scaffold + 人做安全与架构判断」，可用这张表当产品化 checklist。参见 [[原型到生产]]。

#### Addressing Challenges in AI Prototyping（p133）

**挑战一：scope creep（范围蔓延）**（p133）。因为加功能太容易，你会忍不住一直「再来一个」，原型不断膨胀、企图变成最终产品。记住原型的目的：聚焦你要回答的关键问题或要演示的核心体验。若发现自己在做登录、支付处理，先问「原型阶段真的需要吗？」——**更好的做法是 stub 掉**（AI 能生成假登录流程，只为模拟）。保持聚焦既省时间，也便于日后丢弃或返工。

> [!tip] 原文 "Stay Focused" 旁栏（p133）
> 把原型目标写下来——原文例子："Demonstrate that users can upload a CSV and get a chart to test viability"——当作 **North Star**。用 AI 快速抵达那个目标，**抵制 gold-plating 的诱惑**。

**挑战二：接入真实系统（integration）**（p133）。原型常用 mock data 或简化子系统：dummy data / 本地文件 → 生产里的真实数据库/服务，接入可能并不简单。要有意识地记录「抄过的近路」：比如原型里的邮件其实只打印到 console，生产需要真实邮件服务。做法：维护一份「things to address if we move forward」清单；团队协作时明确沟通；在代码里留注释 `// TODO: integrate real email service here`——很多 AI 工具在生成简化方案时自己就会写这类 TODO，很有帮助。

> [!warning] 两个陷阱的共同根源：原型「太容易成功」
> 加功能快 → 范围蔓延；模拟件能跑 → 误以为已接真实系统。对策都是**在原型阶段就写下目标与临时件清单**，而不是等生产化时凭记忆补。参见 [[范围蔓延]]、[[原型到生产]]。

> [!info] 建议复习原书图表：第 133 页 - 两大挑战对照（原文为段落 + "Stay Focused" 旁栏，语料无图表）
> 核心结论：**scope creep 管「别做多」，integration 管「别忘债」**；前者靠 North Star 目标收敛，后者靠 TODO/清单显式记账。

#### Summary and Next Steps（p134）

- AI-assisted vibe coding 让原型「turbocharged」：把代码生成的重活交给 AI，concept → working model 的速度空前（p134）。
- 工具回顾：**Vercel v0**（UI 生成）、**Lovable**（full stack 原型）、**Cursor / Windsurf**（AI 增强 IDE）——各自支撑快速原型的不同侧面（p134）。
- 强调迭代本质：generate → test → refine 的快速循环，用自然语言 prompt 驱动变更（p134）。
- **关键结论：原型不是最终产品，只是第一稿（first draft）**。人必须重构与加固代码，AI 继续协助（建议改进、生成测试）。案例显示真实生产力提升：原型从数周缩短到数天，换来更快的用户反馈与业务决策（p134）。
- 氛围变化：vibe coding 让原型更像「和助理头脑风暴」，而非苦抠 boilerplate——更对话化、更高层、更快；但**即使在快速原型里也要保持代码质量意识**，走向生产时更要如此（p134）。
- 下一章：从第 6 章的快速原型转向第 7 章的完整 Web 应用开发——全面开发需要对 architecture、implementation、deployment 采取系统化方法（p134）。

> [!info] 建议复习原书图表：第 134 页 - 第 6 章章末总结（原文为段落，语料无图表）
> 核心结论：**「快」不是原型的豁免权**——速度换来的是更早的用户反馈，代价必须由「人继续重构与加固」来偿付；这一句直接搭桥到第 7、8 章。

#### 复习检查清单：第6章

- [ ] 1. 原型的目标是什么？为什么原文说原型代码常常是 throwaway code（p123–p124）？
- [ ] 2. UX 工程师那句引述说了什么？AI 在原型中具体填掉了哪些「枯燥部分」（p123–p124）？
- [ ] 3. 默写 sign-up 表单的 prompt，并说明示例中的 inline CSS 为什么注定它只是原型（p124–p125）。
- [ ] 4. 三大类原型工具各有哪些代表？Vercel v0、Lovable/Bolt.new、Cursor/Windsurf/Cline 的核心差异是什么（p125）？
- [ ] 5. fidelity 与 control 分别指什么？screenshot-to-code 与对话式工具在这两维上如何表现（p126）？
- [ ] 6. 「80% 原型」剩下的 20% 具体包含什么？它与第 3 章的「70% 问题」为什么不是同一口径（p126）？
- [ ] 7. 图 6-1 的核心结论是什么？为什么说「对话即开发日志」（p127）？
- [ ] 8. 默写 expense-tracker 四步迭代的至少四条 prompt，并指出「含糊 prompt」与「具体 prompt」的对照例子（p127–p128）。
- [ ] 9. to-do list 五轮对话里，第三轮补了什么功能？为什么「AI 实现正确但不是你想要的」仍需要你决策（p128–p129）？
- [ ] 10. 原型走向生产时，架构复查的「两条路径」是什么？错误处理可用哪条 prompt 让 AI 头脑风暴（p129–p130）？
- [ ] 11. 2021 年研究给出的漏洞比例是多少？SQL 未参数化对应什么攻击风险（p130）？
- [ ] 12. Jane 案例中，后端加固、前端重构、性能与 UI 打磨各做了什么？哪一步暴露了「原型没做 input validation」（p131–p132）？
- [ ] 13. scope creep 与 integration 两大挑战的对策分别是什么？原文 "Stay Focused" 旁栏的 North Star 例子是什么（p133）？
- [ ] 14. 第 6 章章末为什么说「原型不是最终产品，只是第一稿」？它为第 7 章铺垫了什么（p134）？

### 第 7 章 Building Web Applications with AI（p135）

> [!abstract] 全章主线（p135）
> 第 6 章是「快速验证想法」，本章转向**完整 Web 应用**：frontend（React / Angular / Vue）+ backend（APIs、databases、servers）+ 把各层粘起来的 glue。原文给出端到端流程五步：**搭脚手架 → 写前端 UI → 实现后端逻辑 → 集成数据库 → 测试验证整栈**；贯穿始终的问题是「人机如何分工，让各自贡献最强项」。参见 [[全栈集成]]、[[脚手架]]、[[编程意图]]。

#### Setting Up the Project: Scaffolding with AI（p135）

**脚手架（scaffolding）** = 构建工具、文件结构、依赖等初始设置；AI 能自动创建大量 boilerplate（p135）。现代框架自带 CLI，但你仍需配置或集成额外库；AI 要么**引导你走 CLI**，要么**按需生成自定义结构**。

**前 AI 工作流 vs AI 工作流（p136）**：以前搭 React + Express 要 ① 用 CLI / Vite 建 React 项目 ② `npm init` 装 Express ③ 配开发代理或 [[CORS]] ④ 集成 MongoDB 或 SQLite；现在一条 prompt 搞定：

```text
Set up a new project with a React frontend (using Vite) and an Express backend. The backend should serve a REST API for a to-do list and use an in-memory array to start. Configure the frontend to proxy API requests to the backend in development.
```

**高级 AI IDE 会做（p136）**：① 建 `frontend` 与 `backend` 两个目录；② 跑 `npm create vite@latest`（若有 shell 权限）或套 React 模板；③ 在 backend 建基础 Express server，含 `/api/to-dos` 端点返回示例数据；④ 每个目录放 `package.json`，含如 `start both` 的脚本；⑤ 通过配置 React dev server 的 proxy 或给出 CORS headers 实现说明，打通前后端。几分钟内得到全栈骨架；即便 AI 不能全自动，它也会给出代码和收尾指令（如「把这段 proxy 设置加进你的 React `package.json`」）。

**不用 AI IDE 时的分步对话（p137）**：`I want to create a new React app. What commands should I run?` → AI 推荐 Vite / Next.js；`Now set up an Express server with a /api/to-dos route.` → 生成代码供复制；`How do I connect my React app to this API during development?` → proxy 配置或直接调用完整 URL。于是「搭管线」变成对话，而不是翻文档——这正是 programming by intent：**你说要什么结果，AI 想步骤**。

> [!note] 架构决策必须由人先定（p137）
> AI 会跟着你的 lead 走。必须自己先决定：**monorepo 还是前后端分仓？REST 还是 [[GraphQL]]？用哪个数据库？** 然后再下指令：`Also set up a basic Prisma schema for the SQLite database.` 或 `Include a GraphQL server instead of REST.` AI 未必完美执行复杂配置，但能完成大头，剩下你精炼。参见 [[架构决策]]。

> [!tip] AI 脚手架相对模板的优势（p137）
> 资深开发者常用项目模板 / boilerplate generator；AI 更灵活——**用自然语言即时定制**。项目稍微不寻常（要三个服务而非两层、要预配置 [[Tailwind CSS]]）时，直接开口要求即可。

> [!info] 建议复习原书图表：第 136 页 - 一条 prompt 生成全栈骨架（原文为提示词 + 项目符号清单，语料无图表）
> 核心结论：**脚手架是最适合交给 AI 的环节**——它几乎全是约定俗成的样板；但「用哪套栈、REST 还是 GraphQL、库怎么分仓」这类决策仍在人手里，AI 只执行。

##### Frontend Development Patterns with AI（p137）

**按描述生成组件（p138）**——提示词：

```text
Create a React component called TodoList that takes a list of to-do items and displays them. Each item should show its title and a checkbox to mark it complete.

Create a Vue component for a login form with inputs for username and password, and emit an event with the form data on submit.
```

AI 产出 functional component（按需带 props 与 state）；Vue 版会给出 `<template>`、`<script>`、`<style>` 三段。你跳过样板直接拿结构，若 prompt 暗示需要，AI 常顺手带上基础校验或 state handling。

> [!warning] 组件一致性必须自己兜（p138）
> 若**分别孤立地**生成多个组件，它们可能无法协同：比如 `TodoList` 期待某种 prop shape，使用它的组件就得提供对应形状。做法二选一：**在同一个 prompt 里生成全部组件**（让 AI 掌握全局），或**自己接线后让 AI 修不匹配处**。参见 [[契约对齐]]。

**样式与布局（p138）**：描述外观，让 AI 处理 CSS 细节，例如 `Style the to-do list component: use a flex column for the list, add some spacing, and change the text color of completed items to gray and crossed out.`；`For the login form component, center it on the page and make the input fields larger with rounded borders.` AI 可输出 CSS-in-JS、普通 CSS 或 inline styles；用 Tailwind 时可要求输出对应 classes——**但要记住不是所有模型都精通 Tailwind**（p138）。重点是把注意力保持在更高抽象层：说「什么好看」，而不是逐个写 margin 和 color。

**集成 API 与状态管理（p139）**：

```text
Add code to fetch the to-do list from /api/to-dos when the TodoList component mounts, and store it in state.
Implement a function in the TodoList that, when a checkbox is toggled, sends a POST request to /api/to-dos/{id}/complete and then updates the state accordingly.
```

AI 会生成 React 的 `useEffect` hook 或 Vue 的 `mounted()` hook，并用 `fetch` / Axios stub 出 HTTP 调用。用 Redux、context 或简单组件 state 管理均可。**必须确认 API endpoints 与 payload 和后端期待一致**（p139）；前后端可以并行用 AI 生成，前提是你盯住二者之间的接口。参见 [[状态管理]]。

**用 AI 处理复杂逻辑（p139）**：拆成一步步的 prompt——

```text
Add a feature: when the user checks the "complete" box on a to-do, fade out that list item (CSS transition), then remove it from the list after 1 second.

The form has an optional field for 'notes'. Only show the notes text area if an 'Add notes' checkbox is checked.
```

AI 会给组件加 CSS class + timeout 并补淡出样式，或改 state 与 JSX 做条件渲染。**每加一项就测一次**（p139）。

**框架特化提示（p140）**

| 框架 | AI 倾向 | 你要检查什么 |
|---|---|---|
| React | 用 `useState`、`useEffect` 等 hooks | **重点核对 `useEffect` 的 dependencies array 是否正确** |
| Vue | 视训练所见输出 Options API 或 Composition API | 有偏好就明说，如 `Use Vue 3 Composition API` |
| Angular | 可生成 template、TypeScript class、基础 service injection | 学习曲线陡；更可能要手工补结构或先用 Angular CLI 搭架，再让 AI 填具体部分（如表单校验逻辑）|

> [!info] 建议复习原书图表：第 138–140 页 - 前端四类模式清单（原文为提示词 + 小标题，语料无图表）
> 核心结论：**「组件 → 样式 → API/state → 复杂交互」逐层外包给 AI，但一致性、依赖数组、框架习惯用法三处必须人审**；AI 擅长单个组件，不擅长跨组件契约。

##### Backend/API Development Patterns with AI（p140）

**范式（p140）**：描述 endpoints、data models、logic，AI 出码；常见后端组件——route handlers、business logic、database interactions、validations，AI 都能帮。

**逐端点实现 REST API（p140）**：以 to-do 的 `GET /to-dos`、`POST /to-dos`、`PUT /to-dos/:id`、`DELETE /to-dos/:id` 为例——

```text
In the Express app, add a GET /api/to-dos route that returns the list of to-dos (just use an array stored in memory for now).
Add a POST /api/to-dos route that accepts a JSON body and adds a new to-do to the list. Return the new to-do with an ID.
Refactor the Express routes into a separate router module.
```

AI 写出 `app.get('/api/to-dos', ...)`，若你说明了 Express + JSON，还会补 `app.use(express.json())`；拆分 router 模块是可维护性的好实践（p141）。

**数据库集成（p141）**：原型用 in-memory，完整应用要数据库（MongoDB / PostgreSQL）。提示词：

```text
Integrate MongoDB into the Express app using Mongoose. Create a to-do model with fields: title (string), completed (boolean). Modify the GET/POST routes to use the database instead of an in-memory array.
```

AI 输出 [[Mongoose]] model 并改用 `Todo.find()`（GET）与 `Todo.create()`（POST）；SQL 侧可要求 [[Prisma]] 或 [[Sequelize]] 这类 [[ORM]]。**连接字符串得你自己填**——AI 不知道你的 DB URI，但通用代码它来写。参见 [[数据库集成]]。

**业务逻辑与校验（p141）**：

```text
Add validation to the POST /api/to-dos route: reject if the title is empty or longer than 100 chars, and return 400 status.
Add logic: when a to-do is marked complete (say via PUT /api/to-dos/:id), if all to-dos are complete, log a message 'All done!'
```

你用大白话描述规则，AI 改代码；**仍需测试它确实按预期工作**。

**框架与 boilerplate（p141–p142）**：NestJS、Django 等也能用，但复杂任务要拆细：`Create a Django model for to-do with fields X, and corresponding views for list and create.` → AI 可能输出 model + 通用 view，若它认得上下文还会给 DRF serializer / viewset；Ruby on Rails 可让它生成 model/controller（或直接用 Rails scaffolding，再用 AI 补校验、调路由）。

> [!warning] 模型对不同技术栈的熟练度差异很大（p142）
> JS、Python、Java 因训练语料丰富通常支持更强；原文说「确定模型对你所用栈的熟练度**只能靠实践评估**」：先测基础任务，再逐步加复杂度，观察是否输出**符合语言习惯（idiomatic）**的代码、是否无需多解释就认得常见框架/库、是否建议合适设计模式。提供商文档很少给语言级 benchmark；新框架或小众语言结果更不稳定，要在 prompt 里补更多上下文。实战例子：Rails 要测它懂不懂 ActiveRecord 惯例、能否生成正确的 RSpec 测试。参见 [[提示工程]]。

**编排多步操作（p142–p143）**：

```text
When a new user signs up (POST /api/users), create a user record and also send a welcome email via SendGrid API.
Implement a transaction: when transferring money (POST /api/transfer), deduct from account A and add to account B, ensure it's atomic (all-or-nothing).
```

AI 会用 ORM 存用户 + 向 SendGrid 发 HTTP 请求（你填真实 API key / 调内容）；转账则会用 SQL transaction block 或 ORM 的 transaction 方法。**事务逻辑尤其要谨慎审查**（p143）——原文给出的 AI 生成代码如下：

```javascript
async function transferMoney(fromAccountId, toAccountId, amount) {
  const session = await db.startSession();
  
  try {
    await session.startTransaction();
    
    // Deduct from source account
    const sourceAccount = await Account.findByIdAndUpdate(
      fromAccountId,
      { $inc: { balance: -amount } },
      { session, new: true }
    );
    
    if (sourceAccount.balance < 0) {
      throw new Error('Insufficient funds');
    }
    
    // Add to destination account
    await Account.findByIdAndUpdate(
      toAccountId,
      { $inc: { balance: amount } },
      { session }
    );
    
    await session.commitTransaction();
    return { success: true };
  } catch (error) {
    await session.abortTransaction();
    throw error;
  } finally {
    session.endSession();
  }
}
```

> [!note] 这段代码的正面评价（p143）
> AI **正确地把两个数据库操作包进事务**、加了余额不足校验、并在任何错误时 rollback；原文认为它展示了对原子操作（atomic operations）的理解。参见 [[事务]]。

> [!warning] 原文代码的边界仍需你补
> 余额检查发生在**扣款之后**（`new: true` 返回更新后文档）；事务未 commit 时抛错会 rollback，逻辑成立，但原文也明说仍需「review edge cases 并加适当 logging」。作为复习点：**`amount` 是否为正数、并发扣款的隔离级别、幂等性**原文未涉及，不应当作「AI 已替你解决」。这是分析补充，不是原文自相矛盾。

**API 文档与测试（p144）**：`Write a brief documentation for the /api/to-dos endpoints.` →

```text
GET /api/to-dos - returns list of to-dos.
POST /api/to-dos - create a new to-do. Expects JSON: {title: string}. Returns the created to-do.
...
```

既便于快速查阅，也便于发给前端同事。测试可让 AI 用 Jest / Mocha（Node）或 PyTest（Python）生成：`Generate tests for the to-dos API (one test for listing, one for creating, one for validation error).` 输出后跑一遍验证。参见 [[集成测试]]。

> [!info] 建议复习原书图表：第 143 页 - transferMoney 事务代码（原文为代码块，语料无图片）
> 核心结论：**AI 能生成结构正确的事务骨架（session / startTransaction / commit / abort / endSession 齐全），但「正确结构」≠「生产可用」**，边界与日志仍要人补。这是全书 [[70%问题]] 在后端代码上的一个具体切片。

#### Database Design and Integration（p144）

**人管领域知识，AI 管翻译（p144）**：设计 database schema 时**人的业务领域知识至关重要**；AI 擅长把设计转成迁移脚本或 ORM models，也能在你不确定 schema 时做头脑风暴。

**原文 brainstorm 例子（p144）**：应用从 to-do 扩展成项目管理工具，提示词 `What data models would I need for a simple project management app with users, projects, and tasks? Include relationships.` → AI 给出起点：

| 模型 | 字段 / 关系 |
|---|---|
| User | `id, name, email, ...` |
| Project | `id, name, owner_id referencing User` |
| Task | `id, description, project_id, assigned_to (User), status, ...` |

它可能不完全合你意，但给了起点；你确认或调整后再实现。参见 [[数据库设计]]。

##### Using an ORM（p144）

**用 ORM（Prisma、Entity Framework、SQLAlchemy）时**，可让 AI 生成 model classes 或 schema definitions（p144）：

```text
Using Sequelize (for Node), define models for User, Project, Task with associations:
One User has many Projects, Project belongs to User; Project has many Tasks, Task belongs to Project; Task can be assigned to a User (many-to-one).
```

AI 写出定义这些 [[Sequelize]] models 与 associations 的 JS/TS 代码，你集成进代码库；熟悉的话它还会建议 foreign keys 或 cascade rules（p145）。

**不用 ORM 时**，让 AI 起草迁移脚本：`Write an SQL script to create tables for users, projects, tasks with appropriate foreign keys.` → 输出 SQL DDL，**审过正确性再运行**（p145）。

##### Database Queries（p145）

比简单 CRUD 更复杂的查询——要跨 Project / Task / User 做 join：

```text
Write an SQL query to retrieve projects with their tasks and each task's assigned user name.
Using Sequelize, fetch all projects with associated tasks and the user for each task.
```

ORM 版会出现加载关联数据的写法，如 `include: [Task, { model: User, as: 'assignedUser' }]`（p145）。参见 [[数据库查询]]。

##### Checking AI-Generated Queries（p145）

> [!warning] AI 不知道你的具体 schema（p145）
> 除非你在 prompt 里显式提供，AI **无法知道你的表名、字段名、关系**；即使模型有对话记忆，**每个复杂数据库相关 prompt 都要带上 schema 细节**。这样才能避免它引用通用字段名 `user_id`，而你的库里其实叫 `userId` 或 `customer_ref`。参见 [[提示工程]]、[[数据库查询]]。

**三类必须人审的点（p145–p146）**

| 类别 | 原文说明 |
|---|---|
| 性能 | AI 懂主键与 join 等基础概念，但**未必主动建议索引**或考虑 query execution plan；对高频或大数据量操作要专门审查效率 |
| 数据一致性 | 删除操作必须先定级联行为：删 Project 时是数据库靠 cascade 自动删 Task，还是应用逻辑先查再处理？ |
| 显式表达规则 | `When a project is deleted, configure the database to cascade delete all related tasks.`（AI 生成带 `ON DELETE CASCADE` 的外键约束）或 `When deleting a project, first check for existing tasks and prevent deletion if any exist.`（生成删除前查关联记录的代码）——**关键是把数据完整性要求说清，而不是指望 AI 替你推断领域行为** |

> [!info] 建议复习原书图表：第 144–146 页 - 数据库小节三连（原文为提示词 + 代码/项目符号，语料无图表）
> 核心结论：**schema 设计靠人、翻译与样板靠 AI、查询正确性靠「把 schema 喂进 prompt + 人工审查」**；ORM 生成的 join 看着对，字段对不上就全错。参见 [[ORM]]。

#### Full Stack Integration: Marrying Frontend and Backend（p146）

前后端都用 AI 建好后，下一步是把它们接成连贯的 Web 应用：API endpoints 被正确调用、数据正确流转、整体系统自洽（p146）。参见 [[全栈集成]]。

##### Aligning Frontend and Backend Contracts（p146）

**这是最要紧的一环**：前端期待某种数据形状，后端就必须匹配。若让 AI 各自孤立地写两端，会出现细微错配——原文例子：后端返回 `{ success: true, data: [...] }`，前端却期待直接拿到数组。

**两种对策（p146）**：

1. 前后端 coding 时**明确指示 AI 使用同一响应格式**；
2. 都写完后**测一次端到端调用**：打开 Web app 看列表是否加载；若不加载，把浏览器 console 与 server logs 对照着查。

**用 AI 让一侧适配另一侧（p146–p147）**：`Modify the code to use 'tasks' (plural) instead of 'taskList' (singular) in the JSON.`；若前端以 form-encoded 发数据而后端要 JSON，可让 AI 在前端用 `JSON.stringify`，或在后端加 body-parser。参见 [[契约对齐]]。

> [!warning] 契约错配的典型症状
> 「接口 200 但页面空白」「列表不出现」——优先怀疑 JSON key 名或包装层级不一致，而不是先怀疑业务逻辑。两端由不同 prompt 生成时，这是头号高频 bug。

##### Real-Time Collaboration with AI（p147）

**AI 增强 IDE 在集成阶段尤其有用**（Cline / Cursor 持有全项目上下文）：把前后端文件并排打开，提示：

```text
Ensure that the frontend fetch from /api/to-dos matches the Express route's expected request/response. Fix any discrepancies.
```

AI 会调和两侧（比如前端漏了 `await response.json()` 就补上，或调整 JSON 结构）。

**State management and sync（p147）**：专业结果需要前端的 loading states 与失败处理：

```text
Add loading indicators: when the React component is fetching tasks, show a 'Loading...' text until data is loaded.
Handle errors: if the API call fails (non-200 response), show an error message on the UI.
```

AI 会加 `isLoading` state 与条件渲染，或用 try/catch 包住 `fetch` 显示错误信息。参见 [[状态管理]]。

**WebSockets 与高级集成（p147）**：

```text
Set up a WebSocket using Socket.io. When a new task is created on the server, broadcast it to all connected clients. Modify the frontend to listen for new tasks and add them to the list in real time.
```

AI 可能生成服务端 [[Socket.io]] 设置（`io.on('connection', ...)`、新建任务时 emit 事件）与客户端连接监听代码。原文评价：这很复杂，但**这些描述竟能直接产出可运行的实时代码，相当惊人**；若不完美，靠迭代 prompt 与测试收敛。参见 [[WebSocket]]。

> [!info] 建议复习原书图表：第 147 页 - 集成阶段的三类 prompt（原文为提示词段落，语料无图表）
> 核心结论：**契约对齐 → 状态/错误反馈 → 实时广播**，是集成由「能连通」到「体验稳健」的递进；每一层都能用一条具体 prompt 外包给 AI，但都要人验收。

**完整全栈流程示例：contact-manager（p148）**：

1. 像前文一样 scaffold React 前端 + Node/Express 后端。
2. 前端先要 `ContactList` 与 `ContactForm` 组件，再加 API 调用：`In ContactList, fetch contacts from /api/contacts on mount.`；`In ContactForm, on submit, send a POST to /api/contacts with the form data, then update the list of contacts on success.`
3. 后端先用 in-memory array 或接数据库，再要 `GET /api/contacts`（返回列表）与 `POST /api/contacts`（新增）。
4. 在 UI 加一条联系人：出现了就成功；没出现就 debug——可能是 POST 没正确返回新对象，或表单代码没刷新列表。修法：`After adding a contact, the backend should return the new contact object in the response, and the frontend should append it to the list without requiring a full reload.`
5. edit / delete 同理，AI 处理例行部分，你聚焦「功能该做什么」。

原文对比：**junior 手工做这一套轻松要一到两周，有 AI co-developer 一到两天**，因为大量模板代码与接线被自动化（p148）。

**优化人机协作的五条策略（p148–p149）**

| 策略 | 原文做法 |
|---|---|
| Use the AI for boilerplate; write any custom logic yourself | 让 AI 生成 CRUD API / 标准组件；**专有算法或特殊业务规则**自己写，再让 AI 审查或测试——把重复任务外包，新颖任务自留 |
| Use AI to tackle your to-do list one item at a time | 维护任务清单，逐条解释给 AI：`Add password hashing using bcrypt in the POST /api/register route before saving the user.` 系统化，不漏项 |
| Prompt AI to improve code quality as you go | 功能达成后 `Refactor this code for better readability` / `Optimize this function`；**务必验证改动仍通过测试** |
| Use AI for cross-checking | `Is using an array to store contacts in memory fine or should I use a database? What are the pros and cons?` → AI 可能补你没想到的点：`If there are multiple server instances, an in-memory store won't sync across them.` |
| Use AI to coordinate with your team | 让 AI 把你的做法写成文档；向团队说明「我用 AI 快速生成了这些 controllers，已检查，但留意非常规模式」；建立**所有人一视同仁审查 AI 代码**的 code-review 文化 |

> [!note] 数据与社区信号（p149）
> 采用 AI 的真实团队（如 Snyk）报告生产力提升，但强调**始终让人在回路中验证**。GitHub 2024 年调查：**97% 的开发者在工作中以某种形式使用 AI 编码工具**。参见 [[代码审查]]。

#### Testing and Validation for AI-Generated Web Applications（p150）

**测试矩阵（p150–p151）**

| 层级 | 工具 / 做法 | 原文提示词 |
|---|---|---|
| Unit tests | 后端关键函数（计算、校验）；AI 写的函数尤其要靠测试暴露隐藏 bug | `Write tests for the password strength function, including edge cases like empty password, very long password, password with special chars, etc.`——AI 生成的测试有时很 trivial 或**预设了实现**，要主动引导测边界 |
| Integration tests | [[Supertest]]（Node）或直接 HTTP 调用，验证每个 endpoint 返回预期结果 | `Write integration tests for the /api/to-dos endpoints using Jest and Supertest.`（AI 产出启动 app、打 endpoint、断言响应的测试）|
| Frontend tests | Jest（组件逻辑）+ [[Cypress]] / [[Playwright]]（端到端 UI） | `Write a Cypress test that loads the app, adds a new to-do via the form, and checks that it appears in the list.`——快速拿到端到端覆盖 |
| Manual tests | 始终做探索性手工测试；浏览器 Back 键可能破坏 state、特定操作序列引发 glitch；UI/UX 主观判断（流程别不别扭）AI 不会评 | 发现问题就自己修或让 AI 帮忙修；人类反馈是关键 |
| Code review | 同事用新眼光看 AI 代码，能抓到你滑过去的安全疏漏或不地道写法 | 团队保留正常 code-review 流程，**额外聚焦 AI 可能引入的细微 bug 与安全问题** |
| Security audit | linter 与 [[SAST]] 工具；第 8 章详述安全 | `Review the Express app code and list any potential security vulnerabilities or best practice violations.` → AI 会标出 "You are not sanitizing user input here"、"You should set up CORS properly" 等，当作加固 checklist |

> [!note] 一个正面副作用（p151）
> 因为 AI 让写测试变得容易，**你会写出原本懒得写的测试**，最终代码反而更健壮。原文建议养成「生成功能后立刻生成测试」（AI-assisted TDD 或至少 post hoc tests）的习惯：**把 AI 省下的时间，投一部分回测试**——快速开发才不会牺牲质量。参见 [[测试驱动开发]]。

> [!warning] 别因为「是 AI 写的」就跳过验证（p151）
> ① 早期 AI 版本若不专门提示，会生成易受 injection 攻击的 SQL 查询；② 有研究发现使用 AI 辅助的开发者**对自己的代码安全性过度自信，即使实际比手写更差**。结论：**Assume it can have bugs, just like any human-written code.** 参见 [[SQL注入]]、[[过度自信]]。

> [!info] 建议复习原书图表：第 150–151 页 - 六层验证清单（原文为小节标题 + 提示词，语料无图表）
> 核心结论：**自动化 tests 管可重复，manual / review / security audit 管主观与新型风险**；AI 既能生成功能也能生成测试，但「验证责任」始终在人。

#### Examples of Successful AI-Built Web Projects（p152）

> [!info] 原文性质说明（p152）
> 作者明说这些例子是 **composites drawn from various reports**（由多份报告综合而成），不是单一可复现实验；复习时应把它当「模式示例」而非严格数据。

**三个案例对照（p152–p153）**

| 案例 | 栈与做法 | AI 贡献 / 人的贡献 | 结果与教训 |
|---|---|---|---|
| Solo developer 的 ecommerce 站 | GPT（经 IDE extension）生成 React 前端（商品列表、购物车、结账）+ Node.js 后端（products / orders endpoints）；[[Stripe]] 支付靠 AI 帮接 API | AI 做了**约 70%** 编码，尤其重复 UI 与表单；人专注 Stripe 正确配置与品牌化 UI | 晚上做两周，站点可用；**外部服务集成可行，前提是文档可供模型查阅或你提供** |
| 内部 company dashboard | 有少量编码能力的 PM 用 Replit Ghostwriter / GitHub Copilot：Flask 后端查库（**safe read-only credentials**）+ Vue.js 前端图表库 | 她描述每张图该显示什么（"total sign-ups over time"、"active users by region"），AI 写 SQL 查询与图表代码 | 几周捣鼓出可用 dashboard；代码非 enterprise grade 但内部够用；**解锁了原本排在 backlog 的任务**，呼应第 10 章 "unbundling of the programmer" |
| Startup [[MVP]] | 两名创始人（商务 + 技术）；Next.js SSR React 前端 + 简单 Node API；社交登录（AI 写 [[OAuth]] flows）、图片上传（接云存储 API）、产品内 AI 特性、经 API 接 NLP 模型 | 技术合伙人高度依赖 vibe coding，一人数月做出**小团队通常 4–6 个月**的东西 | 产品有点 hacky 但能演示、能接 beta 用户；后来招人发现代码**大体可读**，但为可扩展性重构了相当部分——**AI 帮你快速到第一阶段，下一阶段要投质量** |

**行业信号与反面案例（p153）**：Microsoft 等研究报告称有 AI 的开发者完成任务明显更快；但也有 cautionary tale——开发者因为**没完全理解代码**而部署了带安全漏洞的 AI Web app，再次说明 testing 与 review  crucial。

> [!note] 章末结论（p153）
> AI 构建 Web 应用正成为主流，但它**不是取代熟练开发者，而是增强**：人规划架构、确保正确性、处理复杂或新颖部分；AI 处理把一切粘起来的重复 boilerplate。从 scaffold 到 frontend 到 backend 到 testing 的端到端流程，**每一步都能被 AI 加速，前提是你沿途施加人类判断与专业知识**。参见 [[架构决策]]、[[代码所有权]]。

> [!info] 建议复习原书图表：第 152–153 页 - 三案例对照（原文为案例段落，语料无图表）
> 核心结论：**三个案例共享同一形状——AI 承包 70% 左右的样板，人守住集成/配置/质量**；差别只在「内部工具可糙、对外产品必须加固」。

#### Summary and Next Steps（p154）

- 把 AI 当**随时可用的 pair programmer**：前后端任务并行推进、从自然描述生成组件与 APIs、把原型迭代到生产质量（p154）。
- 成功三要素：**清楚沟通 intent**（让 AI 每一步知道你要什么）、**仔细验证**（抓 AI 输出的问题）、**把 AI 用在生成代码之外**（头脑风暴 schema、写测试）（p154）。
- AI 让人有效成为「被增强的全栈工程师」：在你不熟的领域补上建议代码、大幅缩短常见功能开发时间、在某种程度上**民主化开发**——无需大团队也能做定制 Web 方案（第 10 章主题）（p154）。
- **AI doesn't replace understanding the requirements or ensuring quality; it accelerates execution.**（p154）
- 下一章：Web app 跑起来之后， concern 转向 secure / reliable / maintainable——第 8 章讲 AI 生成代码库的安全与可靠性挑战、常见漏洞、审计与修复方法，以及「测试与审查」这类最佳实践；**从 building 转向 hardening**（p154）。

> [!info] 建议复习原书图表：第 154 页 - 第 7 章章末总结（原文为段落，语料无图表）
> 核心结论：**「AI 加速执行，人负责需求理解与质量」是第 7 章的最终公式**；它与第 8 章的衔接词是 hardening——先建起来，再扛得住真实世界。参见 [[代码所有权]]、[[SAST]]。

#### 复习检查清单：第7章

- [ ] 1. 第 7 章给出的端到端五步流程是什么？为什么脚手架最适合交给 AI（p135–p136）？
- [ ] 2. 默写那条「React + Vite + Express + REST + proxy」的脚手架 prompt，AI 会自动做哪五件事（p136）？
- [ ] 3. 为什么说「架构决策必须由人先定」？原文举了哪三个必须先决定的问题（p137）？
- [ ] 4. 组件生成后为什么会出现 prop shape 不一致？原文给的两种解法是什么（p138）？
- [ ] 5. 前端集成 API 时，React / Vue 分别用哪个 hook？为什么必须核对 endpoints 与 payload（p139）？
- [ ] 6. React / Vue / Angular 三框架各自要重点检查什么？（提示：useEffect 依赖数组、Composition API、Angular CLI）（p140）？
- [ ] 7. 逐端点实现 REST API 时，AI 会补哪行 Express 中间件？为什么要 `Refactor the Express routes into a separate router module`（p140–p141）？
- [ ] 8. 用 Mongoose 集成数据库时，GET / POST 分别变成什么调用？连接字符串为什么必须人填（p141）？
- [ ] 9. 原文给的两条业务规则 prompt（标题长度校验、全部完成时打印 'All done!'）分别对应哪个 HTTP 方法（p141）？
- [ ] 10. 如何判断模型对你所用技术栈的熟练度？为什么 JS/Python/Java 通常支持更强（p142）？
- [ ] 11. 默写 transferMoney 代码里事务的五个关键动作（startSession / startTransaction / commit / abort / endSession），并指出原文明确要求人补的两件事（p143）。
- [ ] 12. 数据库小 brainstorm 例子给出哪三个模型及关键关系？ORM 版 join 的 `include` 写法是什么（p144–p145）？
- [ ] 13. 检查 AI 生成查询时，为什么要「每个复杂 prompt 都带 schema」？级联删除的两种对立做法分别生成什么（p145–p146）？
- [ ] 14. 契约错配的典型例子是什么？前后端各用一条什么 prompt/手段来对齐 JSON（p146–p147）？
- [ ] 15. contact-manager 例子里，为什么新增联系人后列表不刷新？原文给出的修复 prompt 是什么（p148）？
- [ ] 16. 优化人机协作的五条策略是什么？GitHub 2024 调查给出的使用比例是多少（p148–p149）？
- [ ] 17. 六层验证矩阵里，unit / integration / frontend 各用什么工具？为什么还要 manual tests（p150）？
- [ ] 18. AI 生成测试有什么通病？「生成功能后立刻生成测试」为什么反而让代码更健壮（p150–p151）？
- [ ] 19. 三个成功案例分别由谁做、用了什么栈？「AI 做约 70%」在哪个案例中明确出现（p152–p153）？
- [ ] 20. 第 7 章的最终公式是什么？它如何搭桥到第 8 章的 hardening（p153–p154）？

## Part III Trust and Autonomy（p155）

> [!abstract] 篇主线
> 前两部分讲「怎么写得更快」，这一部分讲「怎么保证写得对」。第 8 章把工程 rigor 重新套回 AI 生成代码——安全审计、测试框架、性能优化、可维护性、代码审查、可靠部署；第 9 章退后一步看伦理——知识产权、透明度与归属、偏见与公平、负责任使用的黄金法则。核心姿态一句话：**Trust but verify**（p184）。

> [!note] 页码说明
> 本片使用 PDF 页码（p155–200）；原书**印刷页码**从 p157 的 143 开始，两者相差 14（p157 = 印刷 p143）。所有 `（pXX）` 一律为 PDF 页码，以便回查语料中的分页标记。

> [!tip] 本篇核心概念速查（双链索引）
> [[代码安全审计]] · [[SQL注入]] · [[XSS]] · [[用户枚举]] · [[密钥管理]] · [[包幻觉]] · [[SAST]] · [[污点分析]] · [[模糊测试]] · [[渗透测试]] · [[训练截止]] · [[属性测试]] · [[集成测试]] · [[时间复杂度]] · [[可维护性]] · [[技术债]] · [[代码审查]] · [[灰度发布]] · [[蓝绿部署]] · [[影子测试]] · [[可观测性]] · [[回滚]] · [[知识产权]] · [[开源许可]] · [[合理使用]] · [[模型卡]] · [[算法偏见]] · [[透明度与归属]] · [[负责任AI]] · [[Trust but verify]]

### 第 8 章 Security, Maintainability, and Reliability（p157）

> [!abstract] 章主线
> 速度与生产力如果换来的是满是漏洞、动辄崩溃的软件，就毫无意义。本章依次处理：AI 生成代码的常见安全陷阱 → 审计与审查技术 → 测试与 QA 框架 → 性能优化 → 可维护性 → 适配 AI 的代码审查实践 → 可靠部署最佳实践（p157）。

#### Common Security Vulnerabilities in AI-Generated Code（p157）

> [!info] 建议复习原书图表：第 158 页 - 图 8-1 AI-introduced security vulnerabilities
> 核心结论：AI 生成代码可能含细微安全缺陷，需要**仔细人工审查 + 自动化安全扫描**双重手段才能识别与修复；AI 从大量公开代码（好坏参半）学习，若提示与上下文不引导，会复现不安全模式。

**典型问题清单（p158-160）**

| 问题 | 原文示例 / 表现 | 纠正方式与提示词 |
|---|---|---|
| 硬编码密钥 | `api_key = "ABC123SECRET"`；要求集成 AWS 时直接塞 dummy secret key | 用环境变量或配置文件管理；看到真实 key 出现在源码就是红旗 |
| SQL 注入 | `sql = "SELECT * FROM users WHERE name = '" + username + "'";` 直接拼接用户输入 | 预编译语句 / 参数绑定（`?` 或占位符）；提示 `Modify this query to use parameters to prevent SQL injection.` |
| XSS | 模板直接插入 `{{comment.text}}` 不转义；DOM 操作用 `innerHTML` | 输出编码 / 净化；优先 `innerText`；提示 `Add sanitization for user inputs to prevent XSS.` |
| 认证授权缺陷 | JWT secret 太弱、密码哈希校验不正确、删除资源不检查归属 | 明确提示 `Ensure that only the owner of the resource can delete it. Add checks for user ID.` 并测试该条件 |
| 不安全默认配置 | HTTP 而非 HTTPS；`verify=false` 跳过 SSL 校验；CORS 全开；MD5/SHA1 而非 SHA-256/Bcrypt/Argon2 | 审计配置文件与初始化代码；发现 `app.UseCors(allowAll)` 或旧 cipher 立即纠正 |
| 错误信息泄露 | `res.send(err.toString())` 暴露栈轨迹、内部细节、文件路径 | 给用户的信息净化；日志单独处理 |
| 依赖管理 | 选了训练数据里流行但已停止维护 / 有已知漏洞的库 | 升级到最新稳定版；跑 `npm audit`；提示 `Is this library still maintained and secure?` |

- **量化证据（p160）**：2023 年对真实项目中 GitHub Copilot 的大规模分析发现，**25%–33%（依语言而异）的生成代码含潜在安全弱点**，包括命令注入、代码注入、XSS 等高严重度 CWE。结论是 Copilot **反映了训练数据中的不安全模式**，而非有意产出坏代码。建议一致：人工审查 + 安全感知工具 + 严格代码卫生；vibe coding 下代码更多更快 = 审计面更大。

##### Improper Authentication and Authorization（p160）

- 不安全的 Express 登录路由原文（p160）：

```javascript
// Insecure example
app.post('/login', async (req, res) => {
  const { username, password } = req.body;
  const user = await Users.findOne({ username: username });
  if (!user) return res.status(401).send("No such user");
  if (user.password === password) { // plain text password comparison
    res.send("Login successful!");
  } else {
    res.status(401).send("Incorrect password");
  }
});
```

- 问题（p161）：① 明文比较密码 → 暗示数据库明文存储；② 响应过于具体 → **user enumeration（用户枚举）**："Incorrect password" 等于确认该用户名存在，攻击者可先建立合法用户名清单再集中爆破。AI 的「乐于给出具体错误信息」倾向会无意中帮攻击者，除非明确要求安全敏感操作用**恰当模糊**的响应。
- 安全实现要点（p161）：哈希存储 + 安全比较函数；**constant-time 算法**防时序攻击；限流 / throttle 防爆破；失败登录记录日志供监控。纵深防御 = 一层失守仍有保护。
- 修正提示词与结果（p162）：`Improve the login route to use bcrypt to hash and compare passwords, and ensure the password in the database is hashed.`

```javascript
const bcrypt = require('bcrypt');
app.post('/login', async (req, res) => {
  const { username, password } = req.body;
  const user = await Users.findOne({ username });
  if (!user) {
    return res.status(401).send("Invalid credentials");
  }
  const match = await bcrypt.compare(password, user.passwordHash);
  if (!match) {
    return res.status(401).send("Invalid credentials");
  }
  res.send("Login successful!");
});
```

> [!note] 原文强调的模式（p162）
> 有一点引导，AI 就能做对；但它最初的朴素输出很可能不安全。模式始终是 **review and refine（审查并精炼）**。创建用户时也要用 `bcrypt.hash` 哈希密码。

##### Package Management Issues（p162）

- **package hallucination（包幻觉）**：AI 虚构库名或记错名字——包可能不存在，但攻击者理论上可以用常见幻觉名发布含恶意代码的包。**安装前确认包存在且是正确包**，不确定就 web search 或直接查 npm/PyPI。
- AI 可能产出与训练数据中授权片段几乎相同的代码——这更是知识产权而非安全问题。GitHub Copilot 有 **duplicate detection** 功能可标记生成代码与公开仓库高度相似的情况（p162）。第 9 章详述。
- 反复出现的核心训诫（p163）：**把 AI 输出当作初级开发者的代码来审查**。引 Frank Herbert《沙丘之神帝》（1981）："They increase the number of things we can do without thinking. Things we do without thinking—there's the real danger." AI 会让人对例行代码少思考，必须有意识地启用安全审查心态。

#### Security Audits（p163）

##### Leverage Automated Security Scanners（p163）

静态分析（SAST）工具清单（p163-164）：

| 工具 | 适用范围与检测能力 |
|---|---|
| ESLint + security plugins | JavaScript / Node：不安全函数、未净化输入 |
| Bandit（Python） | 生产环境用 `assert`、弱加密、硬编码密钥 |
| GitHub CodeQL | 跨代码库查询：SQL 注入、XSS 等常见模式 |
| Semgrep | 多语言（JS/Python/Java/Go 等），社区规则，开箱即抓重点问题 |

- 集成到 CI/CD 或开发流水线；抓不到全部，但能标记明显错误（明文密码比较、未净化 SQL、不安全加密）——是扎实的 safety net（p163）。

##### Use a Separate AI as a Reviewer（p164）

两种路径（p164）：

1. **同一模型换视角自审**：生成后提示 `Review this code for security vulnerabilities and explain any issues you find.`——常能发现明文密码存储、缺输入校验、潜在 SQL 注入等常见问题；
2. **不同模型独立评审**：ChatGPT 生成的代码粘到 Claude 或 Gemini 分析。不同训练侧重 / 数据集带来不同视角，可能抓到原模型漏掉的漏洞类别。

> [!warning] 边界（p164）
> 两种技术都是**补充层**，绝不替代正式安全测试与人类专业判断。AI reviewer 会有误报、会漏细微漏洞；它擅长快速抓常见反模式。把它当安全评估的**另一个输入**，而非安全通行证。

##### Perform a Human Code Review with a Security Checklist（p164）

人工审查清单（原文 p164）：

- ☐ 认证流程是否牢固？
- ☐ 任何数据**进入**系统的地方：是否校验输入？
- ☐ 任何数据**离开**系统的地方：是否净化输出？是否保护敏感数据？
- ☐ 外部 API 使用：是否处理失败？是否暴露 key？
- ☐ 数据库访问：ORM 是否安全使用？是否参数化查询？
- ☐ 低级代码（C/C++/Rust）的内存管理：是否溢出、误用？

> [!note] 核心判断（p164）
> AI 常产出「正常用例能跑」但未针对恶意用例加固的代码。

##### Penetration Testing and Fuzzing（p165）

- **Fuzz testing**：向函数/端点喂随机或特制输入看是否崩溃或行为异常。AI 可帮忙生成 fuzz case，或用现成工具如 Google **OSS Fuzz**。
- **渗透测试**：OWASP **ZAP** 对 AI 写的 web app 自动扫 XSS 与 SQL 注入（如尝试注入脚本并检查是否被回显）；Postman 或自定义脚本对 API 发畸形数据，看是否抛 500 还是优雅处理错误。

##### Add Security-Focused Unit Tests（p165）

- 为关键代码写**断言安全属性**的测试：登录限流在 X 次失败后是否触发；`<script>alert(1)</script>` 是否在响应中被转义；未授权用户访问受保护资源是否被拒。
- 提示：`Write tests to ensure an unauthorized user gets 403 on the /deleteUser endpoint.`

##### Provide Updates to Compensate for Training Cutoffs（p165）

- **知识冻结**是直接影响安全的根本限制：模型训练完成后，之后发现的漏洞、发布的安全补丁、新最佳实践都不会知道。2023 训练的模型 2025 写代码，中间两年的新攻击面、框架安全特性、最佳实践演进全部缺失（p165）。
- OWASP Top 10 会周期性更新；让 AI「写一个安全的文件上传函数」它可能给出基于旧数据的合理防护（文件类型校验、大小限制、web root 外存储），但漏掉新发现的攻击向量或新推荐的缓解措施（p165-166）。
- 解法：**在提示中主动补当前安全知识**，例如 `Write a file upload function that addresses the security concerns in the 2025 OWASP Top 10, particularly focusing on injection attacks and server-side request forgery.`（p166）。
- 框架特性同理：Helmet 中间件成标准实践之前训练的 AI 可能生成没有安全 header 的 Express 应用（p166）。

##### Optimize Your Logging Practices（p166）

- 关键操作与失败点要有好日志；AI 写的 catch block 若只是吞错误，改成记录错误（含上下文）；日志也要净化，不含敏感信息。

##### Use Updated Models or Tools with a Security Focus（p166）

- **Snyk** 是代表：混合 LLM 生成建议 + **rule-based taint analysis（基于规则的污点分析）**。即使从 OpenAI / Anthropic / Hugging Face 的 LLM 库请求代码，Snyk Code 追踪潜在不安全数据流，在不可信输入到达敏感 sink 前标记。若 AI 建议数据库查询，Snyk 确保参数化——即便你忘了。这类工具特别适用于避免通过 AI 建议引入不安全代码（p166）。

##### Pay Attention to Warnings in Context（p167）

- IDE 的波浪线与告警（IntelliSense 可能抓到可疑的 SQL 字符串拼接）**不要因为「是 AI 写的」就忽略**——AI 生成代码时看不到这些实时警告。

##### Slow Down（p167）

- 快速生成一大批代码后，审计时要**换挡减速**。别追下一个功能，要安排彻底审查的时间。原文表述：**"AI-accelerated development, human-accelerated security."** Snyk 的最佳实践建议在 IDE 内直接扫描 AI 代码，别让 AI 速度超过安全检查速度——把安全扫描集成进开发循环（p167）。
- 小结：审计 AI 代码用的是传统开发的同一套工具（静态分析、动态测试、代码审查），只是**应用频率更高**，因为代码产出更快。**把每个 AI 输出都当作需要检查**（p167）。

#### Building Effective Testing Frameworks for AI-Generated Systems（p167）

- 可靠性（reliability）关心系统失败及其后果：是否 fail-safe？是否任务关键（关乎人命安全）？失败是否造成重大财务损失？这些决定开发与测试的严谨程度（p167）。
- **AI 参与不改变可靠性要求**：AI 辅助写的银行应用对交易准确性与数据完整性要求与手写相同；医疗系统对患者安全标准相同（p167）。

> [!warning] 过度自信的实证（p168）
> 2022 年研究发现：使用 AI 助手的开发者**对自己代码的安全性更有信心**，尽管其代码客观上**比不用 AI 的人写的代码更不安全**。必须用实际测试抵消这种过度自信。

- **尽早且频繁地自动化测试**：开发慢时容易跳过测试想推功能；开发快（有 AI）时同样容易跳过——新功能不断涌来。但代码快速产出时**恰恰最需要测试**抓回归与集成问题（p168）。
- 让 AI 生成测试：`Write unit tests for this module, covering edge cases.` 通过则好；失败则要么有 bug、要么测试预期有偏差——调查并修代码或测试（p168）。
- **把 AI 的测试也当建议，不当 ground truth**：AI 可能假设错误的输出或行为；调整测试预期以匹配意图本身也有价值——它迫使你明确定义预期行为（p168）。
- 把测试套件纳入 **CI，每次 commit 都跑**；AI 可能引入细微破坏性变更（函数签名或输出格式略变），稳健套件能抓到。CI 中也加安全扫描（`npm audit` / 静态分析）（p168）。

**测试类型（p168-170）**

| 类型 | 要点与工具 |
|---|---|
| **Property-based testing / fuzzing** | Hypothesis（Python）/ fast-check（JS）。不写单个用例，而定义**代码应始终满足的高层属性**，框架生成大量输入验证。例：排序只需断言「输出有序」+「元素与输入相同」；邮箱规范化函数可测**幂等性**（跑两次 = 跑一次），框架会给反例 |
| **Load / performance testing** | JMeter / Locust / k6 模拟大量请求；AI 可能写 O(n²) 朴素算法，100 条没事、10,000 条崩；用真实或最坏数据测关键路径执行时间、profiling |
| **Error handling** | 故意制造错误：关数据库看 API 是否返回友好错误还是崩溃；模拟后端 500 看前端是否显示错误信息而非白屏/无限 spinner。AI 写码时通常不会自己想到这些失败模式 |
| **Monitoring and logging** | 某动作应触发审计日志条目就测它；测试运行中若有未捕获异常被记录 → 视为测试失败 |
| **Maintainability** | linters + formatters（Prettier / Black）；加函数复杂度上限等规则抓过度复杂代码 |

- **重构更自信**：测试到位后可以让 AI 自重构 `Refactor this function for clarity while keeping it passing the current tests.`，用测试确认没破坏行为（p170）。

> [!note] 区分两种「非确定性」（p170）
> - **运行时 AI**（生产中的 chatbot / 推荐引擎）：相同输入可能不同输出，源于 temperature、随机 seed、模型状态演化；测试需接受**合理变化范围**而非精确匹配。
> - **AI 辅助代码生成**：代码一旦提交进仓库，就和人写的代码一样**确定**——税率计算函数相同输入永远相同输出。传统测试方法完全适用。

- **真正的微妙挑战：多个 AI 生成组件的隐含假设不匹配（p171）**。原文实例：订单处理模块按美式格式 `12/25/2024`，独立生成的运费计算服务按欧式期望 `25/12/2024`；两者各自单元测试通过，集成时 `12/01/2024` 被解释为 1 月 12 日而非 12 月 1 日，运费按错月份计算。**全面集成测试（覆盖组件间真实数据流）是 catching 这类不兼容的必需手段**。
- AI 可能产出你没明确考虑的功能 —— 也要测；有隐藏行为就移除或正确测试（p171）。尽量在与生产相似的环境中、用真实数据负载测试（p171）。

#### Performance Optimization（p171）

- LLM 本身不做性能分析，通常复现训练数据中的常见写法；关键路径与大规模使用场景要保持警惕（p171）。
- 可向 AI 要提示：`What is the complexity of this code? Can it be improved.` / `This function is slow—any ideas on how to make it faster?`（p171）。
- **不要过度优化 / 过早优化**：数据小或操作不频繁时 AI 方案完全够用。用 profiling 数据聚焦真实瓶颈。vibe coding 的优势是没在手写代码上花太多时间，所以非关键部分保持简单、不超优化是可以接受的（p172）。与敏捷一致：**make it work, then make it fast (if needed)**（p172）。

**优化方向清单（p172-174）**

| 方向 | 具体做法与提示词 |
|---|---|
| 复杂度分析 | 警惕暴力解、不必要的双重排序、O(n²) 嵌套循环（有 O(n) 方案时）；提示 `Can we optimize this to avoid nested loops? Perhaps use a set for lookups.`；用 profiler 找慢函数；关键算法写小 benchmark harness |
| 内存 / 泄漏 / 持有 | `loadAllRecords()` 改为批处理或流式；检查文件/DB 连接是否关闭（Java/C# 用 `finally`）；前端事件监听是否移除（Chrome Memory Inspector / Valgrind） |
| 并发与并行 | I/O 密集（Node/Python）确保 async；CPU 密集考虑 worker thread、更高性能语言或后台 job |
| 缓存 | 重复计算的结果缓存（内存或 Redis）；提示 `Add caching to this function to avoid redundant calculations.` |
| 数据库查询优化 | 检查索引；避免 `SELECT *` 与 N+1 查询；循环中 `findOne` 改为 `WHERE id IN (...)` 批量查询；migration 中为常查字段加索引 |

- 示例：合并两个有序数组时 AI 用「拼接后排序」O(n log n)，而线性归并 O(n) 已存在；提示 `Optimize the mergeSortedArrays function to perform the merge in linear time without using built-in sort.` 后 AI 写出经典归并算法，测试通过即在不牺牲正确性下获得性能（p173-174）。

> [!warning] 原文笔误（p172）
> 原文写 "resulting in O(n log n × 2) where O(n log n) could do (**the capital O stands for memory usage**)"。大 O 记号在此上下文描述的是**时间复杂度**，不是内存用量；括号里的解释与上下文矛盾。照录并标注，不替作者改正。另 p158 关于用户枚举处说 "It sends very generic responses, which may be appropriate for security but could also inadvertently expose sensitive information"——与后文「具体响应才泄露信息」的论证方向略冲突，按原文保留。

#### Ensuring Maintainability in AI-Accelerated Codebases（p174）

> [!abstract] 可维护性的定义
> 代码库随时间被**修改、扩展、理解**的难易程度。担忧在于 AI 输出风格不一致、多次建议混杂导致混乱（p174）。

##### While Prompting（p174）

- **使用一致编码标准**：用 linter/formatter（Prettier / Black / gofmt）统一风格，减少读码时的认知切换；命名约定要定死（AI 一处 `get_user_data`、另一处 `fetchUserData` → 选 snake_case 或 camelCase 并统一）（p174）。
- **用架构模式鼓励模块化、防止蔓延**：不要让它写一个巨文件，拆任务——`Create a UserService class for user logic.` / `Create a separate module for sending emails.` / `Put database access code in a separate file or class from the API routing code.`（p174-175）。
- **警惕 feature creep 与 big ball of mud**：AI 让加功能的摩擦消失，架构腐化会加速。提示中明确引用项目模式：`Add this new feature following the repository/service pattern used in the project.` / `Implement this using the hexagonal architecture established in our domain layer.`（p175）。
- 原文推荐三本架构书（p175）：`Design Patterns`（GoF，1994）、`Fundamentals of Software Architecture`（Richards & Ford）、`Domain-Driven Design`（Evans，2003）。
- **关键判断**：AI 擅长**实现模式**，但无法判断哪个模式适合你的具体场景——架构判断本质上仍是人的（p175）。

##### Working with Code Output（p176）

- **持续重构**：首版常正确但结构不佳（长函数、重复逻辑）。用查重 linter 找「DRY out」机会；提示 `Refactor this code to remove duplication and improve clarity.`；重构后必测（p176）。
- **测试**：好套件让维护容易；测试把「做什么」与「怎么做」解耦，给定信心去改后者而不动前者（p176）。
- **避免过度复杂或过度依赖 AI 特有构造**：过 terseness 的 regex / list comprehension 改成显式循环或加注释；去掉不产生价值的抽象层；简单代码更好维护（p176）。
- **内置韧性与回退**：AI 叫外部 API 时若挂了或返回意外数据，有无 fallback（缓存数据、默认响应）？加熔断器、指数退避重试、超时；单个微服务挂掉不应拖垮整个 app（p176-177）。

##### Follow-Up（p177）

- **充分文档与注释**：AI 默认注释很少，主动要 `Add comments to explain the purpose of each section in this code.` / `Write a docstring for this function.`；但 AI 偶尔解释错细微点，要审准确性。维护高层 README / design doc（p177）。
- **记录 AI 怪癖**：「AI 总把这个参数起得很怪」写进开发笔记，否则新人会疑惑（p177）。
- **溯源标注（可选）**：不强制，但有些团队加注释 `Generated with the help of GPT-4 on 2025-05-01`；PR 描述里标 `Used ChatGPT to help with this function; it seems to work, but please check the error-handling logic carefully.`。这不是普遍实践；**审查标准不因此改变**（所有代码都该同样审），但有助于理解风格不匹配或奇怪惯用法来自 AI artifact 而非刻意选择（p177）。
- **团队规范**：所有成员都审，即便代码是「一人 + AI」共写；把风格要求写进 system prompt 或初始指引（`Write this in functional style` / `Use async/await, not callbacks`）（p178）。
- **追踪技术债**：接受明知不理想的 AI 方案时记录 TODO，如 `TODO: The solution works but is O(n2); if data grows, optimize this.`；可让 AI 自己插 TODO：`If there are any areas that need future improvement, add to-do comments.`（p178）。
- **从 AI 模式中学**：遇到陌生模式或库，花时间搞懂而非忽略；太晦涩就换成自己熟悉的，但有时 AI 会带来惊喜的有用模式（p178）。
- **generation-heavy sprint 与 cleanup sprint 交替**：有些公司在 AI 大量生成后安排 "hardening sprint" 专门重构与补文档，这是一个可选策略（p178）。

#### Code Review Strategies（p179）

- **别让「AI 写得快」削弱审查**：审查变瓶颈的担忧合理，但不能因此跳过。分配适当审查时间；更频繁地提交**更小的变更**（小 PR 比巨型 PR 更易彻底审）；可以让 AI 帮忙把任务拆成小 PR（p179）。
- **别因为「AI 写的 + 测试通过」就假定正确**：批判性地推理逻辑、用额外用例或运行代码尝试刁钻输入，因为测试不覆盖全部（p179）。
- **审查也是学习时刻**：AI 引入的好方案可让审查者学到东西；次优方案可让审查者解释更好做法。反馈环会改进团队用 AI 的方式（p179）。
- **第一优先级：是否满足需求与意图设计**（p179-180）：
  - 代码是否做了 feature/bugfix 该做的？是否覆盖规格中提到的边界情况？
  - 提示偏了 AI 可能解决略不同的问题（多处理不需要的 case、漏掉该处理的）；
  - 例：格式化日期的 AI 代码假定某时区，可能与需求不符。
- **红旗信号**：若某处代码不明显，让作者解释。如果作者解释不出、或说「AI 做的，我假定它是对的」→ **红旗**。团队应理解代码库中一切；鼓励作者复查 AI 或文档后给出恰当解释，可能写成代码注释（p180）。
- 具体审查意见示例（p180）：
  - `The AI created 3 separate functions for different user roles that mostly duplicate each other. Can we merge these into one function with a parameter for role?`
  - `We usually use the requests library for HTTP calls, but this code is using http.client. Let's stick to requests for consistency.`
  - 复杂算法可拉其他审查者或团队做深度审查。
- **AI 辅助审查工具**：GitHub Copilot for Pull Requests 可生成摘要、标记潜在 bug，如指出「这段代码与模块 X 的片段略有不同」（重复提示）——补充而非替代人工审查（p180）。
- **态度**：尊重、建设性，即便缺陷源于 AI 也别指责开发者；目标是改进代码与分享知识，不是指指点点。例如 "This part seems to have a security issue—likely an oversight from the AI suggestion; let's fix it."（p180）。
- **概念定位**：代码审查是 human/AI 伙伴关系中「人类智能」一侧的充分行使；也正式化了 Grant Gross 在 CIO 提出的「开发者即编辑（developers as editors）」——审查者是编辑，确保代码打磨到可上生产（p180）。

#### Best Practices for Reliable Deployment（p181）

> [!note] 前提
> AI 辅助开发不改变部署核心原则，但引入了**部署速度**与**运维复杂度**方面的考量。原文推荐 Gene Kim 等《The DevOps Handbook》（2016）作为全面基础（p181）。

##### Before and During Deployment（p181）

- **自动化 CI/CD**：每次 commit（无论是否 AI 代码）都经自动化流水线 build/test/可能部署；减少人为错误，确保测试、lint、安全扫描一致运行；AI 代码破坏构建立刻被发现；快速迭代便于打补丁（p181）。
- **Infrastructure as Code**：Terraform / CloudFormation 定义部署环境；可以让 AI 帮写 Terraform，但与其他 AI 代码同等审慎（先在 sandbox 测再 apply 到生产）。原文推荐 Yevgeniy Brikman《Terraform: Up & Running》（O'Reilly，2022）（p181）。
- **灰度发布 + 回滚计划**：先 staging 或 canary，如新 AI 功能先给 5% 用户，监控 metrics/logs，无问题再推 100%。永远有回滚计划——Kubernetes 保留旧 deployment 供快速切回；serverless 保留旧版本直到确认新版本稳定（p181-182）。
- **可观测性**（p182）：
  - Sentry 追踪错误与异常（AI 代码在生产抛出未覆盖的边界错误时告警）；
  - APM 追踪响应时间、吞吐、内存（新部署是否引入变慢或内存泄漏）；
  - 可用性监控：ping 端点；崩溃即告警。
- **安全 vigilance**：密钥在 CI/CD 或云配置里设好，别被日志暴露；用 HashiCorp Vault / AWS Secrets Manager；容器镜像要扫漏洞（p182）。
- **Blue-green / shadow testing**（p182-183）：
  - **Blue-green**：两套相同生产环境，蓝=当前在线，绿=新版本；流量先全在蓝，绿就绪并测试后切换；有问题快速切回蓝；
  - **Shadow testing**：新旧版本并行部署，真实生产输入同时喂给两者，但只把当前版本的输出展示给用户；收集影子版本输出与当前版本对比，评估性能、准确性、稳定性；满意后再切为主版本。

##### Ongoing Best Practices（p183）

- **运维 runbook**：给 ops 团队写清 AI 生成部分的特殊点——「本服务用 AI 模型做 X；若模型输出看起来有误，尝试重启服务或检查模型版本」「特性 Y 重度依赖缓存；性能问题出现时查缓存命中率」；AI 引入了临时文件依赖就提醒监控磁盘空间（p183）。
- **Production testing（TiP）**：用 feature flag 对少量用户开启 AI 生成特性，看错误率是否变化；比 canary 更细粒度（p183）。
- **定期审计**：安排周期性安全与性能审计，尤其 AI 贡献累积后；观察 drift（AI 生成 SQL 时确保 migration 与代码同步、部署先跑 migration 再接流量）（p183）。
- **Keep humans in the loop**：AI 能帮你写代码，但**不会凌晨 2 点修生产事故**；要有懂系统的 on-call。可用 AI 辅助分析日志，但最终修复决策由人做（p183）。
- **从失败中学习**：事故后做 postmortem，识别是否与 AI 使用相关（「我们信任了这里的 AI 代码，它在场景 X 下失败」），更新流程与测试防同类问题（p184）。
- **频繁小部署优于不频繁大部署**：每次变更更小 → 更易定位问题、回滚更快更简单；大版本把大量改动捆绑，难定位原因且失败影响更大（p184）。

> [!tip] 章末金句（p184）
> **Trust but verify.** 信任 AI 处理苦力活，但用你的工具与专长验证一切。vibe coding 不移除工程严谨性——它**放大**了运用严谨性的工程师的生产力。下一章转向伦理：知识产权、偏见、对开发者工作的影响。

### 第 9 章 The Ethical Implications of Vibe Coding（p185）

> [!abstract] 章主线
> 从技术细节退后一步，用伦理视角审视 vibe coding：知识产权归属 → 偏见与公平 → 透明度与归属 → 负责任使用的黄金法则与检查清单。核心立场：这些方法可以有效，但必须**负责任地实施**，让个人与社会受益（p185）。

> [!warning] 法律免责声明（p185，原文照录）
> 本节从**美国视角**讨论版权与知识产权等复杂法律主题；全球法律体系与解释持续演进，尤其涉及 AI。内容**仅为教育目的，不构成法律建议**；在据此决策前应咨询合格的知识产权律师。本笔记照录此声明，不提供任何法律意见。

#### Intellectual Property Considerations（p186）

- **核心问题**：AI 生成的代码归谁？使用它是否尊重了训练语料的许可与版权？（p186）
- GPT 类模型在海量互联网代码上训练，包括各种许可（MIT / GPL / Apache）的开源仓库。若 AI 生成与 GPL 项目非常相似或相同的片段，放进专有代码库可能无意中违反 GPL（GPL 通常要求衍生代码共享）（p186）。
- **小片段的边界**：几行的小片段若缺乏足够原创性可能不受版权保护，或其使用可视为 de minimis（过于琐碎不值得法律关注）；但任何实质性内容或表达独特创意选择的内容更可能受保护。**"open source" ≠ "public domain"**——默认情况下包括代码在内的创作受作者独占版权保护，开源许可只是明确授予了原本受版权法限制的权限（p186）。
- 了解开源规范的资源（p186）：Open Source Initiative（维护 Open Source Definition、审批许可）、Free Software Foundation（GPL 管理者）、项目自身的 LICENSE / README / CONTRIBUTING、GitHub 文档与 Linux Foundation 等合规资源。

**Fair use 四要素（p187，美国；其他法域称 fair dealing）**

| 要素 | 内容 |
|---|---|
| 使用的目的与性质 | 商业 vs 非营利；转换性 vs 复制性 |
| 受版权作品的性质 | 高度创造性 vs 事实性 |
| 使用部分的数量与实质性 | 相对于整体的比例与重要性 |
| 使用对潜在市场或价值的影响 | 是否损害原作市场 |

- 为互操作性复制极小功能性片段、或访问不受版权保护的思想，可能落入 fair use（尤其转换性使用），但**代码领域并非明确 settled 的法律区域**，没有普遍认可的「几行算 fair use / de minimis」的数字。最安全路径：取得许可，或理解底层思想后用自己的方式重写（p187）。
- **Google LLC v. Oracle America, Inc.**：美国最高法院在软件 API 语境下认定 Google 重新实现 Java API 声明代码属 fair use——但这是针对 API 声明的特定复杂裁决，**不适用于所有代码**。通行理解：版权保护思想的**具体表达**，不保护思想、过程或操作方法本身（p187）。
- **作者归属**：通常把使用 AI 的开发者视为「作者」，AI 是类似编译器或文字处理器的工具。因此工作语境下，公司很可能拥有开发者用该工具产出的代码——但受 AI 工具服务条款与底层 IP 问题约束（p187）。
- OpenAI ToS 示例："You own the outputs you create with GPT-4, including code."（p187）——通常意味着 AI 供应商不主张你创建内容的所有权，但**前提是你对输入拥有权利**，且不自动意味着输出本身可受版权保护、或免于第三方 IP 主张（p187）。
- 输入自有原创代码修改/扩展 → 输出很可能归你或雇主；输入**他人受版权代码**修复/转换 → 输出可能被视为该第三方代码的**衍生作品**（p188）。别把大量不属于你或未获许可的版权代码喂给 AI（p188）。
- **AI 输出自身的版权状态**：美国版权局表示，缺乏足够人类作者身份、完全由 AI 生成的作品不可版权。人类若以创意方式实质修改或编排 AI 生成材料，该人类贡献可能可版权，但纯 AI 生成元素本身不行（p188）。稳妥假设：纯 AI 输出可能无人可版权，或版权仅延及人类的创意贡献（p188）。
- **诉讼现状（截至 2025 年中）**：Doe v. GitHub, Inc. 集体诉讼控告 GitHub / Microsoft / OpenAI，称 Copilot 产出与授权开源代码过于相似且无适当归属或遵守许可；部分诉求被驳回或上诉中（涉及 DMCA 主张的第九巡回上诉、剩余违约主张），但凸显真实担忧：AI **确实会**复述或近似改述训练数据中的版权代码（p188）。GitHub 自家早期研究也指出 Copilot 输出在某些情况下与训练数据匹配，罕见情况下有较长逐字片段（p188）。专有代码同样有风险，且由于不公开，终端用户更难确认相似性（p188）。
- **务实结论**：伦理且审慎的做法是——**把你接受的任何 AI 代码都当作自己的责任**：彻底审查、测试、理解，并确保符合所有适用许可与版权法（p188-189）。

##### What to Do If You Get Suspicious Output（p189）

- 若输出看起来是已知代码的逐字或近似拷贝（尤其含独特注释或作者名）：用抄袭检测工具做相似性检查，或搜索独特字符串找匹配（p189）。
- **When in doubt, leave it out**：要么不用，要么确保许可兼容并按要求归属。若 Copilot 给出你认出的 Stack Overflow / 开源项目算法实现，引用来源或用自己的方式重写（以 AI 答案为指引但不逐字引用）（p189）。
- 若怀疑匹配现有库方案，考虑直接引入该库（带正确许可）；也可提示 `Please provide an original implementation rather than one copied from a library.`（不保证不受训练代码影响，但至少尝试不直接复制）（p189）。
- **不得用 AI 刻意剥离归属**：借 AI 从 Stack Overflow 拷代码且不署名以规避署名政策是不道德的，侵蚀开放知识生态（p189）。具体做法：
  - AI 写出带作者名的代码注释（如 "John Doe 2018"）→ 保留或移到正式归属区完整引用，而非删除；
  - 已知来自某算法/片段 → 像自己查到的一样引用；
  - AI 产出有创意性的东西（独特方法或文档文字）→ 承认其贡献（它无权利，但关乎透明度）。
- **许可差异**：MIT 等宽松许可只需带归属即可包含拷贝代码；GPL / AGPL 则会「感染」整个代码库，对闭源项目不可取（p190）。

##### Gray Areas（p190）

- 文档文本、配置文件、图像等非代码资产同样有 IP 问题：用训练于版权图像的 AI 工具生成图标，新图归谁？（p190）
- AI 写了软件的重要部分，训练语料的原作者是否应获署名？（p190）
- 别人能否因你的 AI 代码看起来像他们的而主张侵权？非平凡长度的相似段落需要用相似性检查（p190）。
- 新动向：AI 公司可能需要实现**尊重许可的过滤器**，或允许团队选择退出训练数据；仍在演进，一线开发者应保守行事（p190）。
- 法院厘清需要时间；期间以**智识诚实与尊重**为准则：AI 用了论文里的已知算法就在注释里引论文；用了常见开源 helper 就署名项目。**AI 的知识底层来自数千名公开分享代码的开发者；行业欠这个社区遵守开源许可与规范的尊重**——别以「是 AI 写的，不是我」为借口滥用他人成果（p190）。

#### Transparency and Attribution（p191）

- 定义：透明度 = 对开发过程与产出中 AI 使用保持开放；归属 = 当 AI 派生代码来自可识别来源时给予恰当署名（p191）。
- **问责**：若 AI 代码引入 bug 或安全缺陷，坦诚「这段代码是 AI 建议的」有助于根因分析——也许是提示含糊需重写。可在代码注释、README 或文档里泛述「本项目借助 ChatGPT 等 AI 工具构建」，或具体写「Added a function to parse CSV (generated with ChatGPT's help, then modified).」（p191）。
- **信任**：团队、客户、终端用户、监管方可能想知道软件是如何开发与验证的；有人可能过度信任或过度不信任。透明度让关于可靠性的对话成为可能：「是的我们用了 AI，但彻底测试过」或「这部分很难——先让 AI 生成初始代码，之后我们验证了」（p191）。
- 学术场合要求归属；某些开源项目因 IP 担忧限制或禁止 AI 贡献，用前查 contributor guidelines；向维护者坦白补丁是 AI 生成的有助于评估（p191）。
- **受监管行业**：某些要求软件供应商披露 AI 使用以供审计；**EU AI Act** 对影响个人的自动化决策（如信用评分算法）要求透明度——若 vibe coding 产出这类系统，告知用户「推荐是自动生成的，可能反映数据中的模式」成为法律/伦理必需（p191）。
- 若产品把用户数据或专有数据喂给模型微调/分析，隐私政策可能需说明用户数据经许可用于改进模型——透明度与隐私交汇（法律问题咨询律师）（p191）。
- **表述方式很重要**（p192）：开发者可能怕承认用 AI 会削弱 perceived contribution 或被视作 cheating——随着规范化这种污名应减少，不用 AI 反而可能显得落伍。把 AI 正常化为工具，不比用 Stack Overflow 或 IDE 更「作弊」。但过多免责声明也会引发不必要担忧——对客户说「我们用了 AI 写代码」时，同一口气强调质量措施：「我们利用先进编码助手加速开发，**所有 AI 生成代码都经过严格审查与测试以满足质量标准**」（p192）。
- 小结：透明度与归属培养信任与社区价值，确保功劳流向人类创作者，诚实说明软件如何构建。类比艺术家列出工具与灵感——不减损艺术，而是提供语境（p192）。

#### Bias and Fairness（p192）

- 模型输出反映训练数据；数据中的偏见与排斥模式会产生有偏见或不公平的输出（p192）。
- **「代码怎么会有偏见？」——偏见以微妙方式渗入**（p192-194）：
  - 代码反映创造者的假设；AI 生成的用户可见文本可能带文化偏见或不敏感语言。例：微软 2016 年的 Tay 聊天机器人在上线数小时内就学会复述 Twitter 上的种族主义与厌女辱骂；
  - 假设针对特定文化规范（中产北美生活方式：假设有车、普遍能访问某些技术）。例：2014 年 Apple Health 初始版本缺经期追踪器——很可能源于设计团队缺乏多样性与视角。即便在示例代码、注释或合成数据中，模型也可能总用 he/him 代词强化性别偏见；
  - 代码仓库与软件行业主要反映西方视角与英语使用者 → AI 可能忽略国际化要素（Unicode / 多字节字符对中文、日文、韩文、阿拉伯文、印地文等非拉丁/音节文字至关重要），或默认英语中心的类型名。**开发者必须主动做国际化设计与编码**（p193）；
  - 算法中若出现 race / gender / age 等变量要警惕；AI 不会自动加入公平约束，它不懂道德或法律语境（p193）。
- **内容领域的偏见**（p193）：信用评分算法在美国有反映并延续种族偏见的历史（redlining 等系统性歧视）；若训练数据反映这些历史偏见，AI 可能纳入歧视性变量——如用 zip code（因居住隔离成为种族人口结构的代理）或其他与受保护特征相关的看似中性的数据点，导致不公平放贷。预测性警务中历史逮捕数据本身可能有偏，导致对特定社区的过度 targeting。
- **领域专精模型同理**：历史上部分医学指南的研究以男性受试者为主，导致其他性别误诊或疗效较差；AI 推荐医疗诊断代码时必须复查是否无意编码了这些偏见（p193）。
- 检测偏见的工具在涌现（更多用于内容生成类 GPT），AI 供应商也过滤明显有偏见或有毒输出；代码向 AI 很少自发产生仇恨言论，但有内容过滤器是好事。**构建伦理约束意味着当用户试图让 AI 写恶意软件或歧视性算法时它会拒绝——不要试图绕过这些过滤器**（p194）。
- **缓解措施（p194）**：
  - **用多样化例子测试**：表单校验只接受 First Name / Last Name 吗？有些文化只有单名。示例用户名是否全是 "JohnDoe"？
  - **明确提示包容性**：`Generate examples using a variety of names from different cultures.` / `Avoid gendered language in this code comment; use neutral phrasing or they/them pronouns.`；AI 没有议程，它只输出对它而言「正常」的东西——**是我们塑造那个「正常」**；
  - **雇佣多元化团队**：多元团队审查能发现问题（如文档中的 persona 全是男性）；让代表性不足群体参与审阅 AI 使用指南。
- 小结：偏见与公平关乎让 vibe coding 工具产出对所有背景用户公平的代码，不反映（更不延续）历史歧视；团队使用工具的方式也应对不同层级与背景的开发者公平（p194）。第 4 章讨论 AI 改变职场（尤其对初级开发者）的伦理含义。

#### Golden Rules for Responsible AI Use（p195）

**八条黄金法则（p195-198）**

1. **Always keep a human in the loop**（p195）：绝不让 AI 无监督工作；开发者审查每一行并做决定，不部署未经人工验证的原始 AI 输出。
2. **Take responsibility for your code**（p195）：出问题不是 AI 的错，是开发团队的责任。别被问「代码为什么这样」时答「不知道，Copilot 写的」。这呼应第 3 章黄金法则「Never commit code you don't fully understand」。
3. **Protect users' privacy and ask for their consent**（p195）：别把真实用户记录喂给 ChatGPT（用净化或合成数据）；企业用户用 opt-out 设置或本地部署；若 AI 功能直接接触用户，要征得同意并允许退出，如提示 "This feature uses an AI service; your input will be sent to it for processing."。
4. **Comply with laws and regulations**（p195）：GDPR 与 EU AI Act 等持续演进；含个人数据的 AI 输出可能被视为个人数据；用用户数据训练可能需要同意；监管机构可能把代码生成归类为 general AI 并施加透明度或风险管理义务。与法务合规团队紧密合作。
5. **Foster a responsible AI culture in your organization**（p196-197）：鼓励伦理讨论与培训；指定 "ethics champion" 或小伦理委员会（不是伦理的唯一所有者，而是牵头跟进最新发展、促进具体项目的伦理讨论、倡导把伦理原则集成进开发生命周期、策划分发资源与培训、做伦理疑问联系人）。
   - **Model cards（模型卡）**（p197）：标准化文档，相当于 AI 模型的营养标签——模型是什么/版本/何时开发、设计测试的用例、不应使用的场景、各基准表现（含跨人群公平与偏见评估）、训练数据集信息及已知局限与偏见、潜在风险社会影响与缓解策略。用预训练模型或评估模型时找它的 model card；自己微调或开发模型时创建 model card 是最佳实践。
6. **Create guardrails and safety nets**（p197）：AI 系统应有安全网——如 AI 建议的越界索引修复可能掩盖底层问题，宁可安全失败也别静默出错；推荐系统可能出错就给用户纠正/覆盖的方式，尊重其 human agency；AI 组件行为异常时系统要优雅降级。
7. **Document AI usage decisions within your team**（p197-198）：内部记录为何采用/不采用某 AI 建议（「模块 X 试过 AI，但产生太多重复代码，所以那部分手写了」）；帮助提炼流程、给新人背景、增强团队集体记忆、审计时也有用。
8. **Proactively work to avoid bias, discrimination, and unfairness**（p198）：若 app 面向全球，AI 是否多语还是偏英语？所有团队成员是否平等获得 AI 工具与培训？

> [!info] 建议复习原书图表：第 196 页 - 图 9-1 Responsible AI development checklist
> 核心结论：把 AI 生成代码集成进生产系统前，必须走知识产权审查、偏见评估、安全审计三类关键验证步骤。

**伦理例外（原文脚注 2，p196）**：渗透测试人员与安全研究员在**负责任披露协议**下可以合乎伦理地用 AI 找应修复的漏洞。除此之外，不要用 AI 生成恶意软件、无伦理正当性的利用代码、或自动化不道德/非法行为（违反伦理、多数国家法律、以及可能的 AI 服务条款）（p196）。

**Responsible AI Checklist 三层清单（p198-199）**

| 层级 | 条目 |
|---|---|
| **1. Prompting and code generation（开发者）** | ☐ 提示无保密/敏感数据（客户信息、PII、密钥）；☐ 输出许可检查，确认不含专有或 GPL 代码（用 FOSSA 等扫描器）；☐ 测偏见，确保代码与注释不强化刻板印象或歧视；☐ 确认安全卫生（提示安全默认；避免 `eval`、未净化输入）；☐ 在提示中明确风格、框架、性能、兼容性约束 |
| **2. Code review checks（开发者 + 审查者）** | ☐ 无未授权的版权材料；☐ 该署名时署名；☐ 审计逻辑/语言/命名的偏见与公平（尤其用户/UI 层）；☐ 代码不促成伤害、滥用、操纵、歧视；☐ 验证输入净化、数据处理、日志、密钥泄漏；☐ 单元测试/边界/错误处理/覆盖率确认功能与正确性；☐ 检查低效或耗电模式；☐ 检查依赖无未审库或隐藏许可风险；☐ 可读性与可维护性（风格指南、清晰命名）；☐ 无用代码已移除；☐ 注释解释意图（尤其 AI 逻辑）；☐ 审查反馈尊重、具体、有同理心 |
| **3. Governance and process（组织）** | ☐ 集成许可扫描器、审计日志、溯源追踪；☐ 提供伦理与 AI 辅助编码培训并定期更新；☐ 维护 AI 工具白名单，禁用未批准/高风险工具；☐ 建立事故流程、升级渠道、举报选项；☐ 监控负责任 AI 指标（偏见事件、安全发现、许可违规），定期修订清单；☐ 征求社区反馈，通过回顾会议或外部审计纳入多元视角 |

- **怎么用这份清单（p199）**：为组织与业务领域定制；从小处开始（「我们避免敏感数据了吗？」「扫过许可了吗？」）；通过 PR 模板、CI 流水线、代码审查工具集成；每季度或重大事故后复审并迭代；**把它当对话起点而非死板规则**——正如飞行员与外科医生用清单（p199）。
- 软件行业可能引入 AI 标准或认证；公司可通过 IEEE / ISO 的 AI 软件工程工作组参与塑造规则——由开发者社区参与制定好过只留给监管者或法院（p199）。

#### Summary and Next Steps（p200）

- 负责任的 vibe coding = 以尊重所有利益相关者的方式把 AI 集成进 SDLC（p200）：
  - 尊重原始创作者（尊重其 IP）；
  - 尊重同事（透明度与公平）；
  - 尊重用户（隐私、安全、结果公平）；
  - 尊重社会（不让滥用造成伤害）。
- 利用 AI 长处，同时勤勉防范其弱点。FAQ：**vibe coding 不是低质量工作的借口，也不是伦理捷径的借口**；作为负责人，开发者必须确保速度不损害价值观（p200）。
- 下一章转向正在改变我们与 AI 模型协作方式的新技术：**自主编码 agent（autonomous coding agents）**（p200）。

#### 复习检查清单：第8章

- [ ] 1. 为什么「速度快」不能替代安全性与可靠性？（p157）
- [ ] 2. 原文列出哪七类 AI 生成代码的常见安全问题？（p158-160）
- [ ] 3. 2023 年 Copilot 大规模分析给出的不安全代码比例是多少？（p160）
- [ ] 4. 不安全的 Express 登录路由有哪些问题？user enumeration 如何发生？（p160-161）
- [ ] 5. 安全登录实现的四个关键要素是什么？（p161）
- [ ] 6. package hallucination 的风险是什么？如何防范？（p162）
- [ ] 7. SAST 工具清单中四个工具各自检测什么？（p163）
- [ ] 8. 用同一个 AI 自审 vs 换一个 AI 独立评审各有什么优缺点？（p164）
- [ ] 9. 人工安全审查清单的六个方面是什么？（p164）
- [ ] 10. fuzzing、渗透测试、安全单元测试分别怎么做？（p165）
- [ ] 11. 训练截止（training cutoff）为什么直接影响安全？如何用提示补偿？（p165-166）
- [ ] 12. Snyk 的 hybrid 方案如何工作？（p166）
- [ ] 13. 为什么审计时要「slow down」？（p167）
- [ ] 14. 2022 年研究关于 AI 助手用户的「过度自信」说了什么？（p168）
- [ ] 15. property-based testing 与传统用例测试的区别是什么？（p168-169）
- [ ] 16. 为什么集成测试对 AI 生成组件特别重要？原文的日期格式例子是什么？（p171）
- [ ] 17. 运行时 AI 的非确定性与 AI 生成代码的确定性如何区分？（p170）
- [ ] 18. 复杂度分析、内存、并发、缓存、数据库五类优化各关注什么？（p172-174）
- [ ] 19. 原文 p172 关于大 O 记号的笔误是什么？（warning）
- [ ] 20. 为什么架构判断仍是人类的工作？（p175）
- [ ] 21. 「generation-heavy sprint 与 cleanup sprint 交替」是什么策略？（p178）
- [ ] 22. 审查 AI 代码时第一优先级是什么？什么算红旗信号？（p179-180）
- [ ] 23. blue-green 与 shadow testing 的区别是什么？（p182-183）
- [ ] 24. 为什么频繁小部署优于不频繁大部署？（p184）

#### 复习检查清单：第9章

- [ ] 25. 原文的法律免责声明说了什么？（p185）
- [ ] 26. 为什么说 "open source" ≠ "public domain"？（p186）
- [ ] 27. fair use 的四要素是什么？（p187）
- [ ] 28. Google v. Oracle 裁决的适用范围是什么？（p187）
- [ ] 29. OpenAI ToS 中「you own the outputs」的边界条件是什么？（p187）
- [ ] 30. 什么情况下 AI 输出可能被视为第三方代码的衍生作品？（p187-188）
- [ ] 31. Doe v. GitHub 诉讼说明了什么？（p188）
- [ ] 32. 遇到疑似逐字拷贝的输出应该怎么处理？（p189）
- [ ] 33. MIT 与 GPL/AGPL 对拷贝代码的要求有何不同？（p190）
- [ ] 34. Tay 聊天机器人与 Apple Health 的例子分别说明什么偏见？（p192）
- [ ] 35. 为什么 Unicode / 多字节字符是 AI 代码常见的国际化盲点？（p193）
- [ ] 36. zip code 为什么可能成为种族歧视的代理变量？（p193）
- [ ] 37. 透明度对问责、信任、合规分别意味着什么？（p191-192）
- [ ] 38. EU AI Act 对自动化决策的透明度要求是什么？（p191）
- [ ] 39. 负责任使用的八条黄金法则是什么？（p195-198）
- [ ] 40. model card 应包含哪些信息？（p197）
- [ ] 41. 伦理检查清单的三个层级分别覆盖什么？（p198-199）
- [ ] 42. 渗透测试人员使用 AI 找漏洞的伦理例外条件是什么？（p196 脚注 2）
- [ ] 43. 「vibe coding 不是伦理捷径的借口」如何体现？（p200）

### 第 10 章 Autonomous Background Coding Agents（p201）

> [!info] 目录对应
> 原书 TOC 条目：Chapter 10. Autonomous Background Coding Agents（p201）。

> [!abstract] 本章主线
> 从「你写代码时 AI 给建议」的 [[Copilot 模式]]，跃迁到「你把任务交给 AI、它在云端沙箱里跑完整条流水线再交 PR」的 [[自主后台编码智能体]] 模式。核心机制是 **Plan → Execute → Verify → Report** 四步闭环（p202-205）；核心代价是信任、环境与并发协调的复杂度上升（p213-215）；核心对策是把 agent 用在「边界清晰、可度量、可并行」的任务上，并把人的精力从「写」转向「选任务 + 审计划 + 审结果」（p216-218）。

> [!note] 页码对照
> PDF 第 201 页对应书内印刷页码 187（p202 页脚为 188，p218 页脚为 204），二者恒差 14；以下一律用 PDF 页码。

#### From Copilots to Autonomous Agents: What Are Background Coding Agents?（p201）

**定义（p201-202）**：后台编码 agent 是「[[异步工作流|异步派活]]」的自主编码者——给一个高层目标，它自己读代码、改代码、跑测试，最后交付 commit / PR 供人审查。原文比喻：copilot 在副驾驶座上等你输入，autopilot（后台 agent）能自己飞一段（p202）。

| 维度 | 监督式助手（Cursor / GitHub Copilot / Cline） | 自主后台 agent（Codex / Jules / Devin） |
|---|---|---|
| 交互 | 同步、逐键/逐提示响应 | 异步，派活后「忘了它」直到完成 |
| 执行位置 | 你的编辑器内 | 隔离环境：云 VM / 容器 / 沙箱，克隆仓库、装依赖、可编译测试 |
| 权限边界 | 人逐条 accept | 沙箱受限（默认无外网，「No internet access unless explicitly allowed」）、临时性（ephemeral） |
| 交付物 | 一段建议代码 | diff + 摘要 + 通常是一个 PR（含 commit message 与说明） |
| 工作模式 | 单线程来回 | 多线程并行：「像背景里一个能干的初级开发」 |

- 能承接的任务粒度（p202）：跨代码库写完整特性 X；为效率重构模块 Y；升级项目依赖。原文强调这是「从辅助建议到委派实现」的转变。
- 关键约束：环境必须预装正确语言运行时与构建工具；原文直言配置 agent 环境的体验「as frustrating, if not more, than it can be for CI pipelines」（p203）。
- 防止数据外泄：多数 agent 在环境搭好后禁用网络；OpenAI 后来为 Codex 开放可选联网，用于拉包更新或查文档（p203）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：图注把后台 agent 定义为「self-directed agents plan tasks, execute solutions, verify results, and report outcomes with minimal human intervention」——四步闭环、人只在首尾把关，是本节的最终归纳。

> [!warning] 易错点
> 「自主」不等于「无边界」。沙箱隔离、默认断网、临时环境是安全前提，不是可选项（p202-203）。

#### How Do Autonomous Coding Agents Work?（p202）

总流程：`理解意图 → Plan → Execute → Verify → Report`，对应「understand → plan → code → test → deliver」（p205-206）。

##### Plan（p202）

- agent 先解析请求并生成执行计划；部分 agent **显式展示计划供审阅与修改**。代表：Google Jules 的 execution plan 可 tweak，目的是「prevents the anxiety of wondering whether the agent understood your request correctly」（p202-203）。
- 计划拆步示例（p203）：Step 1 搜索代码库相关段落；Step 2 改 A/B/C 文件；Step 3 跑测试；Step 4 提交。
- 环境准备：Jules 把代码库克隆进安全的 Google Cloud VM；Codex 每任务一个预载仓库的云沙箱；Cursor 的后台 agent 用远程 Ubuntu 机器，可联网装包，并可用 Docker / snapshots 或 `environment.json` 定制（p203、p212）。
- 目标：云端开发环境要「镜像」人类开发者跑代码和测试所需的一切（p203）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：Plan 是整条自主链路的「意图对齐门」——计划错了，后面 Execute/Verify 只会把错误高效地执行完。

##### Execute（p203）

- agent 读多文件、生成新代码、必要时新建文件；位置定位 + 改代码 + 插逻辑，像程序员一样工作（p203）。
- **反直觉观察**：agent 常用 `grep` 这类暴力全文搜索定位代码，而不是语义搜索或 AST 分析；Birgitta Böckeler 指出许多编码 agent 默认全文搜索，因为它「最广泛有效」——简单但可靠（p203）。
- 可观测性：Codex 暴露 agent 「thoughts」与命令的摘要日志；Cursor 允许查看状态并「enter the machine the agent is running in」，可中途观察甚至干预；但设计意图是不必 babysit（p204）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：Execute 阶段是「按计划落盘」而非自由发挥；日志/实时状态只是可观测性入口，不等于要求人逐步盯梢。

> [!warning] 原文笔误
> p208 原句「a modified a config in a third」多了一个冠词 `a`，语义为「在第三个文件里修改配置」，引用时不要照抄该语法错误。

##### Verify（p204）

- agent 不只写代码，还会编译并跑测试：Codex 被设计为**迭代跑测试直到通过**；能捕获错误并在后续迭代自动修正——AI 从「生成者」扩展到「自调试 + 自验证者」（p204）。
- 理论闭环：尝试修复 → 测试失败 → 调整 → 循环直到通过，全程可无人。现实反例：某次 Codex 因环境不匹配（缺工具）跑不了完整测试套件，最终 PR 仍留 **2 个失败测试**；若环境完全对齐，这些琐碎问题本可在提 PR 前修掉（p204）。
- Devin 把该循环写进日常操作：「writes code, finds bugs in the code, corrects the code, and runs its own end-to-end tests」，甚至为前端应用起一个 live preview 部署供人在浏览器里手工验证（p204）。

> [!note] 关键结论
> Verify 的有效性上限由**环境保真度**决定：能不能跑 lint / test / build，直接决定 agent 能否自纠错（p204）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：Verify 是四步闭环里唯一能把「看起来对」变成「确实能跑」的一步；缺了它，agent 输出与 IDE 助手的「似是而非代码」没有本质区别。

##### Report（p204）

- 交付形态：GitHub PR、聊天中的 diff + 解释、或待合并文件（p204-205）。
- 人做最后把关，原则是 **Trust but verify**：Jules 直接建分支和 PR；Codex 在 ChatGPT 内展示 diff 供批准或追问；Devin 能从关联的 Slack thread 接收反馈并「start working on a reply」去改（p205）。
- Devin 的真实细节：它曾回复一条 GitHub PR 评论——先用「eyes」emoji 表示看到了，再发长文解释自己的改动理由；但原文明确指出那次解释「turned out to be not entirely correct」（p205）。
- **沉没成本困境**（作者自造概念）：agent PR 只完成 90% 时，要不要自己补最后 10%–20%？尤其当这本来是低优先级、才外包出去的任务。Böckeler 的追问：什么时候丢弃 PR，什么时候投入时间把它推到「最后 20%」——没有标准答案，取决于上下文与改动价值（p205）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：Report 把机器产出重新接回人类评审系统；「PR 质量不足以合并」时，沉没成本会诱使人做低价值收尾，这是 agent 时代新出现的决策负担。

> [!warning] 反直觉结论
> agent 能解释自己的 PR，并不等于解释可信——Devin 那次解释就不完全正确（p205）。把「理由」当线索，不当证据。

> [!note] 插图如实标注
> 语料中第 206 页只出现图注（Figure 10-1），未提取到图内文字；上述图表 callout 均依据图注与正文归纳，未虚构图中细节。

#### How Do Background Agents Compare to In-IDE AI Assistants?（p206）

| 对比维度 | IDE 内助手 | 后台 agent |
|---|---|---|
| 自主性 | 同步、被调用才响应，人决定 accept | 按一次「go」可自主做数百次动作（改文件、运行、搜索），无需逐步确认（p206） |
| 任务粒度 | 微任务：写函数、补一行、API 用法问答 | 项目级：加载/索引整个仓库，跨多模块协调改动（p207） |
| 记忆与视野 | 仅编辑器打开文件与有限窗口 | 维护多步计划、全仓可见性；例：一个任务里同时改实现、测试和配置三个文件（p207） |
| 主动性 | 反应式，不主动发起 | 主动：自己决定「新建文件」「现在跑测试」，甚至主动汇报「发现另一处也该改」（p207） |
| 执行能力 | 通常不能执行命令（Code Interpreter 偏数据分析，不接项目构建） | 能跑测试、起 dev server、编译、甚至部署；闭环 verify/fix（p207） |
| 副作用面 | 只影响你接受的建议 | 沙箱内执行，但跑数据库迁移/改数据仍需警惕（p207-208） |
| 工具链整合 | 活在编辑器里 | 接 issue tracker / CI/CD：CodeGen 让 issue 转「In Progress」时 agent 开工；PR 上 lint 错误可自动修复（p208） |
| 人的角色 | 像结对编程：仍觉「我在编程，只是更快」 | 像委派+审查：写任务描述、审产出；**generator versus reviewer asymmetry**（p208） |

- 心智模型：copilot = AI pair programmer，逐键陪你；background agent = AI assistant developer，并行做另一个 issue（p206）。越强的主动性，越需要更强的监督（p207）。
- 审查准则：把 agent 代码当作「一个稍微过度热情的初级开发写的」——假定意图良好、能力尚可，但**全部验证**，不达标就要求改动或直接拒绝（p208）。
- 两者不是替代关系：作者本人在写复杂逻辑时用 Copilot / Cursor 内联建议保持 tight control，同时把「更新所有 API 客户端库以适配新端点」这类外围耗时活交给后台 agent 并行做；预判 IDE 会提供从「补全这一行」到「帮我实现整张 ticket」的统一工具谱系（p208）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：图 10-1 描绘的是「agent 端到端自走」，而 IDE 助手只覆盖其中的「code」片段——这正是两者任务粒度与信任模型差异的根源。

#### Combining Multiple AI Models to Maximize Strengths（p209）

别把「AI」当单一整体：有的擅长自然语言理解，有的擅长生成代码，有的专精数学或 UI 生成。高级 vibe coder 像指挥专家团队一样编排多个 AI（p209）。

| 角色 | 专长 | 流水线中的位置 |
|---|---|---|
| CodeGen AI | 编程训练充分，产出与修代码高效 | 主实现者 |
| TestGen AI | 生成测试用例、找边界条件 | 紧跟实现，生成测试或批评代码 |
| Doc AI | 写清晰文档与解释 | 吃代码+测试，产出文档/使用指南 |
| Design AI | UI 布局与图形 | 前端场景中先出布局结构，再由 CodeGen 实现 |
| Optimization AI | 性能调优、低层细节 | 性能敏感环节 |

- 串联示例（p209）：CodeGen 写实现 → TestGen 生成测试 → Doc AI 写文档；涉及 UI 时先让 Design AI 提布局。
- **交叉验证**：两个不同厂商/架构的代码模型各自求解，比较或测试两份输出——一个全过测试、一个不过就选过的；都过但思路不同就挑可读性更好的；失败者可以把成功代码当提示「学习」。两个模型犯完全相同错误的概率更低，相当于 second opinion（p209）。
- 已有研究/工具用一个 AI 判断另一个的推理（generator–judge）（p209）。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：图 11-1 的多 agent 架构正是本节「每个 AI 只做一件事」的落地形态——测试、设计、编码、安全等专精角色由开发者统一编排。

##### Differentiate Models by Task Type（p210）

- 「Use the right tool for the job」：LLM 是通才，但算术或某些算法用确定性工具/更受约束的 AI 更好；高级开发环境会把 symbolic solver、老式规则 AI 与 LLM 混用（p210）。
- 工具箱思路：正则交给 regex 专用生成器；commit message 交给为摘要微调的模型；这些可通过简单脚本/提示包装器整合。原文给出本地脚本 `ai_regex_generator`：内部调 AI，前后加处理保证输出是合法正则，并在给定样例上测试（p210）。

##### Use an Orchestration System（p210）

- 频繁组合模型时，引入「AI orchestration / agents」框架：定义 flow，如 Step 1 Model A 解析请求 → Step 2 数据分析走 Model B 生成 SQL、文本走 Model C → Step 3 结果交 Model D 解释（p210）。
- 个人开发也可脚本化：自定义 CLI `ai_dev_assist` 接收 prompt，先让 AI 分类成 code / design / test / optimize，再转发给对应专家 AI，结果可选择再送另一个 AI 复审或改进（p210）。
- 原文判断：这类「meta-AI 协调其他 AI」今天高级用户已能搭出来，未来 IDE/云平台会提供专门支持（p210）。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：编排系统是图 11-1 的「指挥中枢」——价值不在某个模型多强，而在把分类、路由、复审串成可复用流程。

##### Human-AI Hybrid Teams（p210）

- 别忘了人类协作者：让 AI 生成 2–3 个设计原型给团队 UX designer 选（是否符合品牌、是否直觉）；AI 写了复杂代码就组织一次同事 review，明说「an AI helped write this, so I want another pair of human eyes on it too」（p210-211）。
- 广义上「多模型」可把人视为最高级模型——每个实体（人或 AI）有独特优势，未来是 human + AI 结对甚至团队，其中部分「成员」是 AI（p211）。
- 小 Web 应用的五步混合流水线（p211）：
  1. UI Layout AI 按描述生成 HTML/CSS；
  2. Content AI 生成占位文案/图片（可用 copywriting 向模型）；
  3. 主 Code AI 生成 JavaScript 交互，喂入 HTML 以知道要挂哪些 element ID；
  4. Testing AI 生成 Selenium / Playwright 界面交互测试；
  5. Security AI 扫常见漏洞（模型或 AI 增强的静态分析工具）。
- 结论：角色从 AI prompter 扩展为 **AI conductor**；像微服务一样「每个服务做好一件事」，多模型降低单点失败——某模型不擅长的地方由另一个补上（p211）。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：图 11-1 里「人」的位置是编排者与验收者；把人当成团队中的特殊模型，才能解释为何 AI 原型仍需 UX 设计师和同事复核。

#### Major Players in Autonomous Coding Agents（p212）

> [!note] 时点说明
> 原文写于 2025 年，明确说格局「over the past year」快速演进（p212）。产品能力以成书时为准。

| 产品 | 定位 | 关键机制与特征 | 页 |
|---|---|---|---|
| **OpenAI Codex** | 云端命令行 agent | 经 ChatGPT 界面或开源 CLI；隔离沙箱并行跑任务，从 React 升级到单测生成都做；**强化学习训练于真实编码任务**，倾向迭代跑测试到通过；对边界清晰任务通常收敛到可用解；首次真正与开发流水线「pair」的 agent | p212 |
| **Google Jules** | 工作流集成 agent | 深度集成 GitHub；Google Cloud VM 上跑完整仓库克隆；**先展示推理与计划、执行前可改**；实时反馈；GitHub 原生，直接建分支和 PR 无上下文切换；甚至试验 audio changelogs 提升可及性 | p212 |
| **Cursor** background agents | IDE 集成 agent | 从编辑器发起、远程机器执行；可编排多个 AI worker，保留本地控制；Ubuntu 实例，环境可经 `environment.json` / Dockerfile 定制，给足外网与装包能力；可监控、中途介入、完成后本地立即拿到改动 | p212 |
| **Devin**（Cognition Labs） | 团队集成「AI teammate」 | 接 Slack、GitHub、Jira；自研模型调优长程推理与多步执行；擅长并行处理常被延后的小维护任务（bugfix、补测试、linter 清理）；有状态更新、澄清请求、自动 preview 部署；复杂问题仍需大量人工介入 | p212-213 |
| **CodeGen** | 企业向创业公司 | 用 Anthropic 的 Claude，宣称「SWEs that never sleep」；agent 可挂 issue tracker，issue 进入「In Progress」即开工 | p213、p208 |
| **Microsoft Copilot++** | 演进方向 | 原文仅说「hinted at」，从内联建议走向 agent 能力，未给具体发布细节 | p213 |

- 四个 emergent 差异化维度（p213）：执行环境（本地 vs 云端）、集成深度（IDE vs 工作流工具）、自主级别（监督 vs 独立）、目标场景（维护 vs 特性开发）。
- 范式判断：个体开发者编排多个专精 AI agent，成为新开发范式（p213）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：四款主流产品的差异，本质上是「同一条 Plan→Execute→Verify→Report 链路」在环境、集成深度与自主度上的不同取舍。

#### Challenges and Limitations（p213）

继承全书共性问题（尤其第 3 章的 [[70% 问题]]），自主性又带来六类新麻烦（p213-215）：

| 挑战 | 机制 | 后果/例证 | 页 |
|---|---|---|---|
| **顺序决策的复合效应** | 人不再逐步干预，误解初始需求会在后续每一步被强化，形成作者称为 **coherent incorrectness**（内部自洽但根本偏离需求）的代码 | 后端 API 改对，却把错误假设传播到前端、数据库 schema、测试套件；整份 PR 的纠错比交互式增量纠正更费力 | p213-214 |
| **规模化环境脆弱** | 每次运行都要起一个精确镜像本地配置的隔离环境，并发时扩展性差 | 5 个 agent 并行：A 的 Node 版本略旧、B 缺系统库、C 时区不同 → 集成时才暴露的 subtle bugs，即 **environment drift** | p214 |
| **异步协调悖论**（作者自造） | agent 没有人类那种隐式沟通（「你在改 auth 模块吗？」的 Slack 消息、standup 感知） | 并行 agent 越多、集成越难；A 重构工具函数，B 还在给旧版本加调用 → 冲突 | p214 |
| **审查瓶颈被放大** | 不再是随开发增量到达，而是隔夜后多份完整 PR 同时到达 | 周一早上 5 个各 500+ 行的 PR；人类 PR 可借 commit message/描述还原思路，agent PR 只能从代码反向工程「推理」，像考古 | p214-215 |
| **委派需要信任** | 离开后即在对「可接受风险」下注；agent 有仓库写权限和执行能力，构成新的攻击面 | 被攻破或被误导的 agent 不只是建议坏代码，而是**主动提交甚至部署**；沙箱与访问控制要比建议型工具更复杂（第 8 章） | p215 |
| **组织挑战** | 传统 AI 辅助不存在的新问题 | agent 生成的代码谁「拥有」（请求者请假时）？跨团队如何追踪资源用量？一个月的重构项目撞上紧急特性怎么办？需要新角色（agent coordinators）、新流程（agent impact assessments）、新工具（agent fleet management） | p215 |

- 总结判断：agent 因独立、顺序决策、规模化运作，正从「生产力工具」变为「接近团队成员」，需要全新的协调、信任与集成框架（p215）。

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：图 10-1 的闭环一旦脱离人的逐步监督，原来的「纠错闭环」就可能变成「把误解一路贯彻到底的复合闭环」。

> [!warning] 易错点
> 「coherent incorrectness」「async coordination paradox」「environment drift」是作者在本章定义的概念，不是通用行业术语；复习时要能说出各自的具体机制与例子。

#### Best Practices for Using AI Coding Agents Effectively（p216）

基于 Codex、Jules、Devin、Cursor 等工具的集体经验（p216）。

##### Strategically Select the Tasks Autonomous Agents Are Going to Implement（p216）

- agent 擅长：**边界清晰、封装良好、成功标准明确**的任务，尤其「许多小任务并行」。理想派活（p216）：
  - 全面的测试覆盖率提升；
  - 系统性依赖更新；
  - 批量重构；
  - 跨组件的标准化特性实现。
- 对比示例：让助手「帮忙写一个测试」 vs 让 agent「把整个模块的测试覆盖率做到 80%」——agent 可逐个未测函数生成用例、跑通验证、迭代到达标（p216）。
- 仍留给人：重大架构决策、解释复杂利益相关方需求、设计新算法（p216）。

##### Leverage Agent-Specific Planning and Oversight Features（p216）

- **计划阶段是首要质量门**：不仅看正确性，还看效率与是否符合代码库惯例。反例：Jules 计划更新 Next.js 应用却漏掉关键 webpack 配置改动，在计划期抓住可避免大量返工；这是「主动审计划」，与被动审代码根本不同（p216）。
- 运行时监控是第二层：不必盯每一步，但周期性检查可防止 agent 走进低效方案或做过宽改动；Cursor 可「enter」agent 环境中途介入。核心技能是判断**何时介入、何时让它自纠错**（p217）。

##### Manage Concurrent Agent Operations（p217）

- 真并行带来新协调需求：如一个更新依赖、另一个加 logging 基础设施，要考虑两者冲突与依赖。
- 做法：给每个 agent 划定清晰边界（尽量分配到不同模块/层）；考虑集成顺序（加特性的 agent 可能要等基础设施 agent 完成）。这更像管理分布式团队，而非传统单人开发（p217）。

##### Evolve Your Team Practices to Integrate Agents（p217）

- agent PR 常「技术上正确但风格不一致」，需要 agent 专属审查清单：不只看正确性，还看团队惯例与架构模式（p217）。
- 把观察到的共性问题写进团队知识：某 agent 反复用某种 anti-pattern、漏掉某类优化机会；这些机构知识让审查者快速定位重复问题（p217）。

##### Build Feedback Loops with Autonomous Systems（p217）

- 反馈环超越代码审查：PR 需要细化时送回 agent 要求「带具体指导的再迭代」；与把活退回人类同事不同，这里没有社交成本与时间成本（p217）。
- 把成功的提示表述沉淀成模板，包含任务所需的全部上下文与约束——这是**针对 agent 的 prompt engineering**，要考虑它的计划、执行、修订循环，是区别于一般 AI 交互的独立技能（p217-218）。

| 实践 | 一句话口诀 | 页 |
|---|---|---|
| 选任务 | 交给 agent：可度量、可并行、边界清；留给人：架构、需求解读、新算法 | p216 |
| 规划监督 | 计划是质量门，运行时周期性抽查，学会「何时不插手」 | p216-217 |
| 并发管理 | 划模块边界、排集成顺序，像管分布式团队 | p217 |
| 团队实践 | agent 专属审查清单 + 记录它的重复毛病 | p217 |
| 反馈环 | 退回再迭代 + 沉淀任务模板（agent 专用提示工程） | p217-218 |

> [!info] 建议复习原书图表：第 206 页 - 图 10-1
> 核心结论：五条最佳实践都是围绕图 10-1 的闭环设闸——在 Plan 前选任务、在 Plan 处审计划、在 Execute 处管并发、在 Report 处审 PR、在反馈处再迭代。

#### Summary and Next Steps（p218）

-  echoes 第 4 章：AI 不会取代开发者，但善用 AI 的开发者可能取代不善用的（p218）。
- 学会驾驭这些「headless colleagues」的人能「用更少时间做更多事」；工具变了，目标没变——构建可靠、高效、创新的软件。结尾俏皮话：「while the bots burn the midnight oil」（p218）。
- 下一章把视角拉到 AI 在编码中的更远未来，包括 agentic AI 的未来（p218）。

#### 复习检查清单：第10章

- [ ] 1. 后台编码 agent 与 copilot 的本质区别是什么？「copilot vs autopilot」比喻说明什么？（p201-202）
- [ ] 2. [[沙箱环境]]的三个安全/运行特征是什么？为什么环境配置体验被比作 CI pipeline？（p202-203）
- [ ] 3. Plan/Execute/Verify/Report 四步各自做什么？举出每一步的具体工具行为。（p202-205）
- [ ] 4. Jules 为什么要在执行前展示可修改的计划？（p202-203）
- [ ] 5. agent 为什么常用 grep 而非语义搜索？谁指出了这一点？（p203）
- [ ] 6. 那次 Codex 留下 2 个失败测试的原因是什么？说明什么原理？（p204）
- [ ] 7. Devin 的 Verify 有什么独特扩展？（p204）
- [ ] 8. 什么是「沉没成本困境」？Böckeler 的追问原文怎么说？（p205）
- [ ] 9. Devin 对 GitHub PR 评论的「eyes」emoji 与解释说明了什么局限？（p205）
- [ ] 10. 后台 agent 与 IDE 助手在自主性、任务粒度、主动性、执行能力上的差异是什么？（p206-208）
- [ ] 11. 什么是「generator versus reviewer asymmetry」？（p208）
- [ ] 12. 作者为什么主张 copilot 与后台 agent 并用？举出他自己的例子。（p208）
- [ ] 13. 多模型流水线的五类角色分别是什么？如何串联？（p209）
- [ ] 14. 两个代码模型交叉验证的四种结果处理方式是什么？（p209）
- [ ] 15. `ai_regex_generator` 与 `ai_dev_assist` 分别演示了什么技巧？（p210）
- [ ] 16. 人机混合团队中，人类的两个典型介入点是什么？小 Web 应用五步流水线是什么？（p210-211）
- [ ] 17. Codex / Jules / Cursor / Devin / CodeGen 各自定位与关键机制是什么？（p212-213）
- [ ] 18. 什么是 coherent incorrectness？为什么多文件改动更难纠错？（p213-214）
- [ ] 19. 五个 agent 并行的环境漂移例子具体是什么？（p214）
- [ ] 20. 什么是异步协调悖论？审查瓶颈为何被放大？（p214-215）
- [ ] 21. 委派 agent 带来的安全攻击面与组织问题各有哪些？（p215）
- [ ] 22. 哪类任务适合交给 agent？哪类必须留给人？（p216）
- [ ] 23. 为什么计划阶段是「首要质量门」？Next.js/webpack 例子是什么？（p216）
- [ ] 24. 管理并发 agent 的两个要点是什么？（p217）
- [ ] 25. 反馈环为什么比退回人类同事成本低？应如何沉淀提示模板？（p217-218）

### 第 11 章 Beyond Code Generation: The Future of AI-Augmented Development（p219）

> [!info] 目录对应
> 原书 TOC 条目：Chapter 11. Beyond Code Generation: The Future of AI-Augmented Development（p219）。

> [!abstract] 本章主线
> 本章是**前瞻性**的：作者明说这是「speculative yet informed」的一瞥，目标是把 AI 从「代码生成器」扩展为软件工程的**整体参与者**（p219）。四条线索：①AI 渗透测试/调试/维护全周期；②生成式设计与 UX 个性化；③项目管理的分析与预测；④agent 改变工程角色、自然语言可能成为高层接口、行业重塑。

> [!warning] 阅读前提
> 本章数字（30% 延期风险、20% 未来工时节省、70% 完成度等）是原文为说明机制而设的**示例性预测**，不是实测研究结论；复习时记「机制 + 数量级」，不要当成实验数据背。

#### AI in Testing, Debugging, and Maintenance（p219）

愿景：写完函数（手写或 vibe coding）后，AI 立刻写单测、找潜在 bug 甚至修复，「all in a matter of seconds」（p219）。

##### Automated Test Generation（p219）

- 现状（呼应第 7 章）：给定代码，AI 能建议覆盖 typical cases / edge cases / error conditions 的单测（p219-220）。
- 未来能力：扫描整个代码库，找出覆盖不足的函数/模块并补测；甚至模拟人类测试者想不到的输入（如 fuzz testing），抓 corner-case bug（p220）。
- **关键 caveat**：测试质量取决于 AI 对 spec 的理解。人必须审 AI 生成的测试——AI 可能断言「代码实际做的事」而非「需求想要的事」；只要人在环内，这反而能暴露代码或测试中的误解（p220）。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：图 11-1 把 Testing 列为与 Coding、Design、Security 并列的专精 agent；自动测试生成不是孤立功能，而是多 agent 流水线中的一环。

##### Intelligent Debugging（p220）

- 现状（呼应第 5 章）：把错误信息 + 问题代码给 AI，它返回解释和修复建议（p220）。
- 未来：AI 监控程序执行，崩溃时分析 stack trace 与变量状态定位原因，输出类似：
  - 「The application crashed because `userProfiles` was null when calling `getEmail()`. This suggests a missing null-check when loading user profiles.」
  - 修复建议：「A possible solution is to initialize `userProfiles` if it's null or add a condition before calling `getEmail()`. Would you like me to apply this fix?」（p220）
- 更进一步：直接接运行时环境实时发现问题，甚至**预测**问题——「This function might throw a `DivisionByZero` exception if called with `y = 0`; consider handling that case.」这类似静态分析，但由 AI 从无数代码库与错误模式中学到的知识驱动，更灵活（p220）。

> [!note] 关键结论
> 智能调试的演进路径：事后解释 → 定位原因并建议修复 → 接运行时实时诊断 → 基于代码路径的事前预测。

##### Predictive Maintenance and Refactoring（p220）

维护 = 重构（不改行为地改善结构）+ 更新依赖 + 性能优化（p220-221）。

| 方向 | AI 能做什么 | 原文例子 | 页 |
|---|---|---|---|
| **Refactoring** | 识别 [[代码坏味道|code smells]]（重复代码、长函数）并自动重构；编辑器未来或有「后台持续重构、人来审批」模式 | 三处相似代码 → 抽成 helper function；深层嵌套循环 → 更可读形式 | p221 |
| **Updating dependencies** | 监控依赖，自动生成升级 PR，并适配 breaking changes | 新版本 Web 框架改了 API → AI 改代码适配，省去读 migration guide | p221 |
| **Performance tuning** | 分析性能 profile、指出低效点；在 staging 模拟高负载出报告 | 慢查询 → 加索引或重写查询；循环冗余计算 → 加缓存；报告「Under high load, Module X becomes a bottleneck due to Y. Consider refactoring using approach Z.」 | p221 |

- 附加价值：AI 不只找问题，还「educates the team on better patterns」（p221）。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：图 11-1 中各类专精 agent 协同的前提，正是维护工作可被拆成「重构/依赖/性能」这类可委派子任务。

#### AI-Driven Design and User Experience Personalization（p221）

前提判断：好软件不只「引擎盖下正确」，还要直觉、可及、令人满意；AI 将影响界面设计与个体体验（p221）。

##### Generative Design Tools（p222）

- 技术基础：GAN 或 transformer，从描述生成 UI mockup。产品经理解释「We need a mobile sign-up screen with a welcome message, a playful illustration, and a form for name, email, and password. It should have our brand colors and a friendly look.」→ AI 秒级出多个候选设计（布局、占位文本、样式组件），人挑最接近的再细化（p222）。
- 未来：直接集成进设计软件或编码环境，AI 输出 HTML/CSS 或 Flutter 代码，设计即刻可测；设计/编码的界线模糊，迭代周期大幅缩短（p222）。
- 创意伙伴角色：生成 mood board、logo 草图（「I need a logo that combines the ideas of code and music.」→ 花括号 + 音符），加速探索阶段（p222）。
- **人仍是主导**：审美、情绪理解、品牌认同是 AI 只能近似而不能真正拥有的；AI 增强而非替代创造力（p222）。
- 对开发者的影响：design→dev 交接更流畅；前端少花时间逐像素微调，多花时间保证功能一致与可及性，并编写「个性化钩子」（让 AI 依据用户数据在 layout A/B 间选择，且两者都要高性能、稳固）（p222-223）。
- 「vibe design」：描述你想要的 vibe，AI 帮你实现产品整体体验（p223）。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：图 11-1 中的 Design agent 与 Coding agent 并列，印证「设计与编码融合」的方向——AI 输出可直接执行的设计代码。

##### AI for UX Research（p223）

- 分析使用数据（注意隐私）找出用户卡点：很多人悬停某图标以为可点但不可点 → UX 改进机会；某人群在工作流某步骤持续流失 → 该步骤对他们不够直觉（p223）。
- 未来「virtual UX testing」：用用户行为模型模拟交互，在真实用户遇到前预测 UX 问题（导航过复杂、标签不清），且在开发期就修（p223）。

##### Personalized User Experiences（p223）

- 实时微调软件行为与界面：发现某用户偏好搜索而非菜单 → 搜索框更突出，甚至按上下文预载其可能要的搜索结果（p223）。
- 可及性场景：检测到 screen-reader → 自动切高对比、大字体、优化朗读标签，超过静态可及性设置（p223）。
- 电商动态布局：有人看网格、有人看详情列表；这些变化细微且持续，像「个体级、自主运行的 [[A/B 测试]]」（p223）。

> [!note] 关键结论
> 个性化从「基于历史给不同内容」升级到「实时适配行为与界面」；软件由此变成 adaptive。但隐私边界与透明度是前提（p223）。

#### The Evolution of Project Management with AI（p224）

AI 以分析与预测能力介入计划、协调与决策（p224）。

| 方向 | AI 的作用 | 原文具体例子 | 页 |
|---|---|---|---|
| **Task allocation** | 综合 commit history、专长领域（从改过哪些代码推断）、个人生产力节奏（有人早上效率高），推荐任务人选并预测工时 | 新特性涉及数据库工作，Alice 做过很多且未过载 → 建议派给她；对比类似任务与个人速度估时，避免过度负载 | p224 |
| **Scheduling & sprint planning** | 把高层目标拆成 Work Breakdown Structure；按团队历史 velocity 选进下个 sprint；标依赖；长期 roadmap 做情景模拟 | 「Task B should be done after Task A, as it builds on that functionality.」/「If we prioritize Feature X now, the model predicts we risk delaying Feature Y by 2 weeks due to overlapping resource needs.」 | p224 |
| **Risk analysis** | 从公司/行业历史数据识别风险因子；监控当前进度发警报 | 「Projects involving a switch in technology stack have a 30% higher chance of running over schedule」；连续三项目在 integration testing 阶段延期；「The team is closing tasks at half the expected rate this sprint; possible blockers need attention.」 | p225 |
| **Decision support** | 不替人决策（含业务与人的因素），只给数据 | 重构模块 Z：复杂度指标+团队输入显示可让后续相关特性开发时间降 20%，现在延 2 周、6 个月回本；自研 vs 买库时扫描文档、社区支持、已知问题做优缺点摘要 | p225 |
| **Natural-language status queries** | 解析 ticket 更新、commit message、测试结果后答自然语言提问 | 问「How is the payment integration feature going? What are the blockers?」→ 答「The payment integration is 70% complete... failing test related to currency conversion... on track for completion by Friday.」 | p225-226 |
| **Team health（较推测）** | 在尊重隐私前提下分析沟通模式，温和提醒主管 | review 评论变短、Jira ticket 多次 reopen → 可能困惑或挫败；远程团队「digital mood」监测需谨慎透明 | p226 |

- 定位总结：AI 是项目经理的 force multiplier，强化「科学」（数据、预测、分析），让「艺术」（领导、愿景、应变）更突出；开发者也受益——更少 status meeting 和填表，更多创造性开发（p226）。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：图 11-1 的「开发者编排 agent」在组织层面延伸为「AI 做分析与例行建议、人做判断与激励」的分工。

#### How Autonomous Agents Could Change Software Engineering（p226）

作者自认「still in the early innings」，以下为基于趋势的推测（p226）。

| 变化 | 关键内容 | 页 |
|---|---|---|
| **agent 成为团队标准配置** | 像 source control / CI/CD 一样常规；每天早上看「AI assistant board」上隔夜完成的任务和待审 code review；开发者更像「AI developers 的产品经理」——定义问题、整合方案、把关需求 | p226-227 |
| **多 agent 协作** | 前端专精 + 后端专精 agent 协同；Kojo 所称 **multibranch exploration**：一个复杂问题分三条不同路径/架构并行探索，再选最优或让人选方向 | p227 |
| **智能检查点（intelligent checkpointing）** | agent 在不确定时主动求助而非硬猜：「I could use Library A or B for this—do you have a preference?」；依托不确定性估计、自我反思、tool-use reflection、带不确定性阈值的规划、运行中显式反馈入口 | p227 |
| **agent UX 改善** | Kojo 提 **agent inbox**：统一看任务在跑什么、完成了什么、需要你关注什么；IDE 或加「Agents」侧边栏 + 通知（「Agent X has finished task Y and opened PR #123」/「Agent Z needs input to continue」）；没人想要 10 个静默 bot 失控运行 | p228 |
| **与 issue tracker / CI 深度整合** | 流程：PM 建 ticket → 开发/tech lead 批准给 AI → agent 完成并附 PR → 人审测关单；CI 失败时 agent 尝试升级漏洞库或重构风险代码；覆盖率跌破阈值自动补测 | p228 |
| **超级 Dependabot** | Dependabot 今天只开依赖更新 PR；未来 agent 还能修因更新而坏掉的代码、跑测试、确保全绿 | p228 |
| **模型进步缩小 30% gap** | GPT-4 / Gemini / Claude 持续进步，「last 30%」缺口可能缩到 5%–10%；本地/自托管 agent 因模型效率提升变得可行，开源编码模型追上云端大模型 | p228-229 |
| **agent 与工具专精化** | BugFixer、PerformanceGuru、DocsBot、TestBot、RefactorBot、SecurityBot；可接游戏引擎、数据工程流水线；Cursor 已有 **BugBot**——不写代码，只在 PR 上评论 bug 风险，「static analysis on steroids」 | p229 |
| **文化与技能迁移** | 技能转向设计、架构、监督；清晰沟通需求（对人/对 AI）更重要；**代码阅读与审查技能可能与写代码同等重要**；测试能力仍关键；初级开发者可能从「管 agent 做简单任务」起步（好处是快速产出，风险是把 AI 当拐杖、不学基本功） | p229-230 |
| **新角色与新流程** | 「AI Wrangler」「Automation Lead」类比 build/release engineer 与 DevOps engineer；code review 中可能出现「AI 是否引入不安全模式」的标准审计；要求每条 agent PR 必须带测试，且可能由人写测试以保证独立验证 | p230 |

- 终局判断（p230）：开发者**编排与验证**，agent **执行与实现**；软件工程更像「监督一支自动编码舰队」。能释放巨大生产力、清理技术债、降低原型门槛；但人的创造力、直觉与伦理判断不可替代——AI 能放大能力，也能 unchecked 地放大错误。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：这张图是本章的视觉总结——人居中编排，测试/设计/编码/安全等专精 agent 协作，对应「orchestrate and verify vs execute and implement」的分工。

> [!note] 插图如实标注
> 语料中第 231 页只出现图注（Figure 11-1），未提取到图内文字；以上图表 callout 均依据图注与正文归纳，未虚构图中细节。

#### The Future of Programming Languages: Natural-Language-Driven Development?（p231）

核心问题（p231）：如果「只要告诉 AI 我们想要什么」，还需要传统语法吗？英语（或任一人类语言）会成为新编程语言吗？

- 已现端倪：用自然语言描述任务、AI 写代码，等于把编程重心从实现转向**意图与需求规格**（p231）。
- 示例规格（p231）：
  ```text
  Every hour, check our database for inactive users, and send an email reminder to any
  user who hasn't logged in for 90 days, using template X. If the email bounces, mark the
  user as 'invalid email' in the database.
  ```
  AI 将其翻译为 cron job / scheduled function、SQL 或 ORM 查询、邮件 API 调用——程序员角色变成「policy and behavior description」（p231）。
- **不会一夜取代**：更可能是分层——自然语言做高层编排，传统语言在底层做细粒度控制。自然语言有歧义，AI 可靠上下文消歧与追问来补，但有极限；复杂算法/优化用代码比散文更精确。未来程序员需「双语」：对人类语言流利，对底层技术概念也流利（p232）。
- 领域专用自然语言：受约束的英语变体（如「requirements language」），AI 可稳定地把用例转成测试或代码（p232）。
- 抽象层次继续上升：汇编→高级语言→GC 的延续，AI 允许「即时定义抽象」；即全书反复讲「programming with intent」（p232）。
- 混合语言伪代码示例（p232，原文为 pseudo example，保留其 `->` 管道与英文注释）：
  ```java
  // Create a list of customer names from the orders, excluding duplicates
  // and sorted alphabetically, then print it.
  list<Customer> customers = orders -> map(order -> order.customerName)
                                     -> unique()
                                     -> sort()
                                     -> print();
  ```
  注释几乎「可执行」；未来甚至不需要 lambda 语法，AI 从注释推断意图并补全，或语言本身看起来像英语但足够形式化可被 AI 解析——注释与伪代码演进为真正代码（p232）。
- 对话式编程示例（p233）：
  ```text
  Prompt: "I need a function to calculate loyalty points for customers based on their purchase history."
  AI: "Sure. Do all products count equally, or do some products give more points? And how should time factor in (e.g., recent purchases versus older)?"
  Prompt: "Electronics give 2x points compared to other categories. And purchases in the last month give a 10% bonus."
  AI: "Understood. Here is the function implementing that… Shall I also generate tests for different scenarios?"
  Prompt: "Yes, and also make sure it handles the case of no purchase history gracefully (should return 0 points)."
  ```
  这 akin [[结对编程]]，只是结对伙伴是 AI；ChatGPT plugins / Copilot Chat 已有早期形态（p233）。
- ** fundamentals 仍在**：计算器与电子表格没有消灭数学家/会计对算术的理解；AI 误解英文指令时，熟练开发者会切回伪代码或真代码把它钉死。语法细节重要性下降，算法思维与调试仍核心（p233）。
- 门槛降低：领域专家与 nondevelopers 可直接用 vibe coding 创建简单应用；专业开发者转向 harder problems、安全集成这些 citizen-developed scripts、或构建支撑平台（p233）。
- AI 专用语言：留占位符的局部程序（如 `[Optimize here for speed]`）、模糊逻辑由 AI 细化为确定逻辑（p233）。
- 收束（p234）：不是「英语取代编程语言」，而是**融合**。引 Andrej Karpathy：「Maybe the future of programming isn't about writing perfect code anymore. Maybe it's about perfectly explaining what you want.」编程本质——清晰思考问题并指定解法——不变，只是规格形式更自然，AI 充当翻译。

> [!info] 建议复习原书图表：第 231 页 - 图 11-1
> 核心结论：图 11-1 的「人描述目标、agent 分解执行」正是自然语言驱动开发的组织级对应物。

> [!warning] 原文伪代码提示
> p232 的 `list<Customer> ... -> map(...) -> unique() ...` 是作者明确标注的 pseudo example，不是任何真实语言的语法；不要在复习中把它当成可编译代码。

#### How Vibe Coding Is Reshaping the Industry（p234）

全书五条 Fundamentals（p234-235）：

| 原则 | 内涵 | 页 |
|---|---|---|
| **Intent over implementation** | 从逐步写代码转向表达意图/期望结果，AI 处理实现细节 | p234 |
| **AI as a collaborative partner** | 交互式、迭代式；靠 prompt engineering 引导、审查输出、优势互补；不是「AI 取代程序员」 | p234 |
| **Ethics and responsibility** | 缓解偏见、公平、透明、问责；测试 AI 输出、记录 AI 参与、处理 IP 问题正成为标准流程 | p234 |
| **AI goes beyond code generation** | 延伸到测试、调试、设计、项目管理；IDE 内 AI 测试生成、AI 项目排期工具已现 | p235 |
| **Skills are evolving, fundamentals are evergreen** | 新增 prompt engineering、AI 监督、数据分析、高层设计；不变的是深入理解问题域、写清晰规格（prompt 即 spec）、严格测试验证、聚焦用户需求——AI 的极速执行会**放大**任何含糊 | p235 |

- 现实影响（p235）：团队报告显著生产力提升（同资源做更多/更复杂项目）；低经验开发者借 AI 更快成长；资深开发者被推动突破旧工作流。
- 招聘变化：不只考编程知识，还考「[[AI 素养]]」——有效使用 AI 工具的能力；JD 可能会像今天要求版本控制/云平台一样要求熟悉 AI coding assistants（p235）。
- 民主化：领域专家借 AI 做 niche 软件，专业开发者提供 guardrails、平台与打磨好的核心组件（p235）。
- 历史类比：早期拥抱个人电脑革命的人塑造了今天的世界；AI 编程是类似的 inflection point（p235）。

#### Summary and Next Steps（p236）

给读者的行动清单（p236-237）：

1. **Experiment**：在不同场景试 vibe coding，用 AI 做「quirky and new」的东西，push boundaries；成功失败都贡献社区知识（p236）。
2. **Share your findings**：写文章或与同伴讨论；发布有效技巧、警示坑；一个 AI quirk 的解法可能帮别人省几天调试（p236）。
3. **Contribute to tools**：给开源 AI 框架贡献代码，或给工具厂商详细反馈——许多今日助手因 beta 测试者的洞察才走到现在（p236）。
4. **Advocate for positive change**：在组织内倡导用 AI 提效，同时倡导正确培训；推动经理给学习时间、更新因误解而禁止 AI 的政策；展示如何安全有益地做（p236）。
5. **Keep a lifelong student mentality**：保持谦逊开放；明天的 junior 可能原生懂 AI 工具；向任何人学习，因为这对所有人都是新的（p236）。
6. **Balance enthusiasm with prudence**：热情激励他人，但也做审慎之声——倡导 AI 驱动开发的同时坚持单测与代码审查，使 vibe coding 可持续且受尊重（p237）。
7. **Mentor the next generation**：门槛降低意味着更多新手进来；引导他们学扎实基本功，避免对 AI 形成不理解式的依赖，传递良好工程实践（p237）。

- 收尾（p237）：指数级变化是罕见机会，从工业革命到互联网泡沫，参与者塑造行业；「你写的每一行 AI 代码、设计的每个 prompt、教的每个同事、影响的每项政策」都在塑造 vibe coding 的未来。最后的落点：coding 的本质始终是创造与解决问题；保持人的创造力、判断与价值居中。「Happy vibe coding, and I'll see you in the future you help create!」

#### 复习检查清单：第11章

- [ ] 26. 第 11 章为何自称「speculative yet informed」？哪些数字只是示例？（p219）
- [ ] 27. 自动测试生成当前能做到什么？未来能做到什么？关键 caveat 是什么？（p219-220）
- [ ] 28. AI 生成的测试为什么会「技术上对但需求上错」？人审的价值在哪？（p220）
- [ ] 29. 智能调试的四阶段演进是什么？写出 `userProfiles`/`getEmail()` 的例子。（p220）
- [ ] 30. `DivisionByZero` 预测例子说明 AI 调试相对静态分析的什么优势？（p220）
- [ ] 31. 重构、依赖更新、性能调优三类维护工作，AI 各举一个例子。（p221）
- [ ] 32. 生成式设计工具的技术基础是什么？为什么人仍是主导？（p222）
- [ ] 33. 什么是「vibe design」？前端开发者的新职责是什么？（p222-223）
- [ ] 34. virtual UX testing 与基于使用数据的 UX 分析有何区别？（p223）
- [ ] 35. 个性化体验的三个例子是什么？为什么隐私与透明是前提？（p223）
- [ ] 36. AI 项目管理的六个方向分别是什么？举出至少三个原文示例数字/句子。（p224-226）
- [ ] 37. 为什么 AI 只能做 decision support 而不能替人做决定？（p225）
- [ ] 38. Kojo 提出的 multibranch exploration 与 agent inbox 分别是什么？（p227-228）
- [ ] 39. 什么是 intelligent checkpointing？它依赖哪些技术？（p227）
- [ ] 40. 「超级 Dependabot」比今天的 Dependabot 多做什么？（p228）
- [ ] 41. 30% gap 可能缩到多少？为什么作者认为总会有 gap？（p228-229）
- [ ] 42. Cursor 的 BugBot 做什么？它与「写代码 agent」的区别是什么？（p229）
- [ ] 43. 开发者技能迁移与初级开发者的「双刃剑」分别是什么？（p229-230）
- [ ] 44. 可能出现哪些新角色与新流程？（p230）
- [ ] 45. 自然语言驱动开发为什么不会完全取代编程语言？「双语」指什么？（p231-232）
- [ ] 46. 写出原文的定时任务规格示例与 loyalty points 对话示例，各说明什么？（p231、p233）
- [ ] 47. Karpathy 关于「未来编程」的原话是什么？（p234）
- [ ] 48. 全书五条 fundamentals 是什么？为什么 AI 会放大含糊？（p234-235）
- [ ] 49. 「AI literacy」如何影响招聘？民主化的两面是什么？（p235）
- [ ] 50. 作者的七条行动建议是什么？（p236-237）

## Index（p239）

> [!info] 索引结构说明
> p239–253 为 A–Z 字母序主题索引，位于书内印刷页码 225–239（PDF 页码 = 索引页码 + 14）。条目采用**层级子项 + 页码范围 + `(see also …)` 交叉引用**三种组织方式：例如 `autonomous background coding agents, 187` 下挂 about / best practices / challenges / comparison / how they work / major players 等子项；`async agents, 188` 则指向 `(see also autonomous background coding agents)`。页码是**书内印刷页码**，不是 PDF 页码，复习时勿混用。索引本身不展开正文，只作为定位工具。

**关键术语抽样（索引页码 → PDF 页码）**

| 术语（索引条目） | 索引页 | PDF 页 |
|---|---|---|
| AI-augmented development, future of | 205-223 | 219-237 |
| automated test generation | 205 | 219 |
| intelligent debugging | 206 | 220 |
| predictive maintenance and refactoring | 206 | 220 |
| project management, evolution with AI | 210-212 | 224-226 |
| possible changes by autonomous agents to software engineering | 212-216 | 226-230 |
| natural-language-driven development | 217-220 | 231-234 |
| shaping the future of vibe coding | 222-223 | 236-237 |
| autonomous background coding agents, about | 187 | 201 |
| how they work | 188-192 | 202-206 |
| best practices for effective use | 202-204 | 216-218 |
| challenges and limitations | 199-201 | 213-215 |
| comparison to in-IDE AI assistants | 192 | 206 |
| major players in | 198-199 | 212-213 |
| async agents | 188 | 202 |
| async coordination paradox | 200 | 214 |
| brute-force text searches by agents | 189 | 203 |
| execution of code and commands by agents | 193 | 207 |
| execution stage, autonomous coding agents | 189 | 203 |
| feedback loops with autonomous systems | 203 | 217 |
| concurrent agent operations, managing | 203 | 217 |
| cloud-based command-line agents | 198 | 212 |
| workflow-integrated agents | 198 | 212 |
| Devin / as AI teammate | 190, 198 | 204, 212 |
| Codex | 188, 190, 198 | 202, 204, 212 |
| combining multiple models to maximize strengths | 195-197 | 209-211 |
| domain-specific natural languages | 218 | 232 |
| emotional and team health insights | 212 | 226 |
| code reviews, bottleneck amplified by agents | 200 | 214 |
| generated code, understanding | 97-107 | 111-121 |
| unit, integration, and end-to-end testing | 104 | 118 |
| blue-green deployments | 168 | 182 |
| chain-of-thought (CoT) prompting | 51-53 | 65-67 |
| ReAct prompting | 57 | 71 |
| few-shot prompting | 50 | 64 |
| zero-shot prompting | 49 | 63 |
| fair use | 173 | 187 |
| EU's AI Act | 177 | 191 |
| Doe v. GitHub, Inc. class-action lawsuit | 174 | 188 |
| transparency and attribution | 177-178 | 191-192 |
| XSS in web apps | 145 | 159 |
| ZAP (OWASP), penetration testing with | 151 | 165 |

> [!note] 索引的复习用法
> 索引把「概念名 → 页码」标准化了：想复习 agent 章节，直接查 `autonomous background coding agents`（187）及其六个子项；想串起全书，用 `(see also)` 跳转，例如从 `async agents` 跳到 `background coding agents`。

## About the Author（p254）

- **Addy Osmani**：Google 高级工程负责人，专注 developer experience、性能与 AI 驱动软件开发工具；拥有 **25 年**构建 Web 技术的行业经验，著有多本软件工程最佳实践书籍（p254）。
- 深度使用并评测过新兴 AI 开发工具：**Cursor、Cline、Copilot、Bolt、v0、Lovable、Claude Code**；其关于 AI 辅助软件开发的写作影响大量开发者；在 Google Chrome 的领导工作参与了 Web 性能与 AI 增强开发工作流 shaping（p254）。
- 本书定位：把他的软件工程专长与 AI 编码助手实战经验提炼成开发者可落地的日常工作流策略与适应方法（p254）。

> [!tip] 与正文的呼应
> 他在 p203 关于「agent 环境配置体验堪比 CI pipeline」的判断、p208 对 copilot + agent 并用的实践，都带有这种一线工具评测背景。

## Colophon（p254）

- 封面鸟种：**wallcreepers（Tichodroma muraria）**，分布于欧洲、中东与亚洲内陆峭壁与山峰；飞行时像大蝴蝶，停在岩壁上难被发现；翅膀 rich red 配黑白羽尖，身体多蓝灰，繁殖期雄鸟黑颈（p254）。
- 体长约 **6 英寸**、体重约 **0.6 盎司**；每年单窝，产 **3–5 枚**卵，巢用苔草杯状筑于岩缝；食虫。IUCN 红色名录列为 **Least Concern**（p254）。
- 封面插画：José Marzan Jr.，基于 Lydekker《Royal Natural History》的古老线刻版画；系列设计：Edie Freedman、Ellie Volckhausen、Karen Montgomery；封面字体 Gilroy Semibold 与 Guardian Sans，正文 Adobe Minion Pro，标题 Adobe Myriad Condensed，代码 Dalton Maag 的 Ubuntu Mono（p254）。
- p255 为 O'Reilly 学习平台广告与版权信息：©2025 O'Reilly Media, Inc.

## 相关笔记

- [[Vibe Coding]]
- [[Agentic Coding]]
- [[代码智能体]]
- [[上下文工程]]
- [[代码审查]]
- [[测试]]
- [[AI编程]]
- [[自主后台编码智能体]]
- [[多模型编排]]
- [[异步工作流]]
- [[沙箱环境]]
- [[70% 问题]]
- [[自然语言驱动开发]]
- [[负责任 AI]]

## 全书复习检查清单

- [ ] 1. AI-assisted engineering 与 vibe coding 的核心差异是什么？如何找到自己在 coding spectrum 上的位置？（p3-11）
- [ ] 2. 「code by conversation」工作流与 plan-first development 各是什么？（p4-8）
- [ ] 3. zero-shot、few-shot、chain-of-thought、ReAct 四类提示技术分别解决什么问题？（p49-58）
- [ ] 4. 为什么要在提示中写清约束（compatibility / environment / feedback loop）？（p42-55）
- [ ] 5. 第 3 章的 70% 问题指什么？AI 作为 first drafter / validator / pair programmer 三种角色如何配合？（p68-76）
- [ ] 6. 为什么「AI 的置信度远超其可靠性」是危险信号？（p68）
- [ ] 7. 中级工程师应如何适应 AI？列出至少四条方向性建议。（p84-90）
- [ ] 8. 高级工程师为什么应成为 architect 与 editor in chief？（p82-84）
- [ ] 9. 初级开发者在 AI 时代如何成长？哪些基本功不能丢？（p90-94）
- [ ] 10. 如何把 demo-quality prototype 演进为生产代码？（p111-118）
- [ ] 11. 理解 AI 生成代码时，为什么「多数解不是最合适解」？（p97-107）
- [ ] 12. 单测、集成测试、端到端测试对 AI 生成代码各验证什么？（p104-105）
- [ ] 13. 2023 年 Copilot 大规模分析给出的不安全代码比例是多少？（p160）
- [ ] 14. AI 生成代码的主要安全缺陷有哪些？（p145-146）
- [ ] 15. package hallucination 是什么？如何防范？（p162）
- [ ] 16. SAST 工具清单中四个工具各检测什么？（p163）
- [ ] 17. 用同一个 AI 自审 vs 换独立 AI 复审有何利弊？（p164）
- [ ] 18. property-based testing 与传统用例测试的区别是什么？（p168-169）
- [ ] 19. blue-green 部署与 shadow testing 的区别是什么？（p182-183）
- [ ] 20. fair use 四要素是什么？Google v. Oracle 裁决的适用范围是什么？（p187）
- [ ] 21. OpenAI ToS 中「you own the outputs」的边界条件是什么？（p187）
- [ ] 22. MIT 与 GPL/AGPL 对拷贝代码的要求有何不同？（p190）
- [ ] 23. Doe v. GitHub 诉讼说明了什么？（p188）
- [ ] 24. EU AI Act 对自动化决策的透明度要求是什么？（p191）
- [ ] 25. 负责任使用的八条黄金法则是什么？（p195-198）
- [ ] 26. model card 应包含哪些信息？（p197）
- [ ] 27. 自主后台编码 agent 的 Plan/Execute/Verify/Report 四步各做什么？（p202-205）
- [ ] 28. 为什么说「环境保真度」决定 agent 能否自纠错？举出环境漂移的例子。（p204、p214）
- [ ] 29. 多模型编排有哪三种做法？为什么它降低单点失败？（p209-211）
- [ ] 30. 第 11 章的 AI 在测试/设计/项目管理/语言演进四条线索各得出什么结论？（p219-234）
