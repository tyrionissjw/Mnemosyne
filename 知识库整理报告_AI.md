---
title: "知识库整理报告_AI"
tags:
  - 知识库整理报告
  - AI
  - RAG
  - 智能体
  - Agent
  - Spec驱动开发
  - 多模态
  - 生产部署
  - LangChain
  - Agentic Coding
  - Claude Code
  - 上下文工程
  - SDLC
  - 复习笔记
date: 2026-12-19
type: report
status: 完成
---

# 知识库整理报告 · New 目录（AI 专题）

---

## 🆕 第九轮（2026-12-19 21:16）：1 本新书《SDD工程实战·OpenSpec》→ 新建笔记

> [!abstract] 本轮一句话结论
> `New` 目录本轮只有 **1 个文件**：`SDD工程实战：用OpenSpec从零构建真实项目 (李海武)`（268 页 / 6.2 万字语料 / 106 条内嵌目录，11 章 + 5 附录）。经核验为**新主题**（库中无任何 OpenSpec/SDD 相关笔记），按标准新建笔记《SDD工程实战用OpenSpec从零构建真实项目...(李海武).md》放入 `AI\` 目录：**86,935 字符 / 62 唯一双链 / 152 题 / 221 Callout / 106 条目录零折叠覆盖**。

> [!warning] 本书特点：截图/图表为主的实战书
> 268 页中 **47 页为纯截图页**（CLI 输出、界面截图、表格图片），文字层仅 6.2 万字符、有字页最多 932 字符。凡截图页均以 `[!info] 建议复习原书图表：第 X 页 - ...` 标注"该页为操作截图、语料无文字层"并概括上下文，**未编造截图内容、未伪造表格数据**；表格为图片的按正文可辨识信息还原并注明"以原书为准"。

### 本轮文件与产出

| 源文件（`New`） | 格式 | 处理结论 |
|---|---|---|
| SDD工程实战用OpenSpec从零构建真实项目 (李海武) | PDF 268 页 / 6.2 万字 / 106 条目录 / 47 截图页 | **新建笔记** → `AI\SDD工程实战用OpenSpec...(李海武).md` |

### 本轮产出总览

| 指标 | 数值 |
|---|---:|
| 字符 | **86,935** |
| 唯一双链 | 62 |
| 复习检查题 | **152** |
| Callout | 221（其中 95 处 `[!info]` 多为截图标注） |
| 标题 | h1=1 / h2=9 / h3=22 / h4=106 |
| 代码围栏 | 8 行（4 对，成对） |
| 锚点 / `[!question]` / `<<<PAGE` 残留 | **0** |
| 目录覆盖 | **106/106 = 1.000**（零折叠） |

### 逐篇要点

- **第一篇 SDD初探（Ch1-3）**：软件延期三大顽疾与传统困境 → AI 编程范式转变 → SDD 是什么；OpenSpec 设计哲学、核心概念、目录结构、两种工作流、与 Spec-Kit 对比；安装配置与第一个 Change。
- **第二篇 OpenSpec基础（Ch4-8）**：写高质量 Spec（需求≠规格、Spec 结构、GIVEN/WHEN/THEN、Delta Spec、Lite/Full Spec）→ 设计决策与任务拆解（Design、可执行清单、Fast-Forward/Continue）→ `/opsx:apply` 让 AI 写符合规格的代码（Claude Code vs Codex）→ `/opsx:verify`/`sync`/`archive` 验证同步归档闭环 → `/opsx:explore` 探索模式与渐进式开发。
- **第三篇 OpenSpec进阶（Ch9-11）**：团队协作与工作流定制（Schema/Config、跨角色应用）→ 源码透视（依赖图引擎、Skill 指令机制、Skill vs Command 双轨制、3 核心 Skill 对比）→ 10 最佳实践、7 陷阱与未来展望。
- **附录 A-E**：CLI 命令速查、Slash Command 速查、Team KB Change 索引、术语表、实践案例。

> [!warning] 原文问题标注
> 33 处 `[!warning]`：多处表格为图片无法逐字还原、3.3 节页码差异（大纲 p43 vs TOC p42）、第 4 章小结把 Design/Tasks 误写为"第 6 章"（实为第 5 章）、Team KB 的 Change 数（11.3 称 6 个 vs 附录 E 称 5 个）等，均原位标注未编造。

---

## 🆕 第八轮（2026-12-19 晚）：1 本新书《Spec-Driven Development》→ 新建笔记

> [!abstract] 本轮一句话结论
> `New` 目录本轮只有 **1 个文件**：`Spec-Driven Development: From Specs to Code with AI Agents (Simon Martinelli)`（167 页 / 20.2 万字语料 / 177 条内嵌目录，10 章）。经核验为**新书**（与库内《Spec-Driven AI Engineering》(Gem Iroko)、《Spec-Driven Development for Legacy Code》(Teklor) 作者与内容均不同，MD5 独立），按标准新建笔记《Spec-Driven Development...(Simon Martinelli).md》放入 `AI\` 目录：**114,223 字符 / 82 唯一双链 / 191 题 / 202 Callout / 177 条目录零折叠覆盖**。

> [!info] 为什么是新书而非重复
> 库内已有两本 Spec-Driven 主题书，但：①《Spec-Driven AI Engineering》作者 Gem Iroko；②《Spec-Driven Development for Legacy Code》作者 Teklor；③本本作者 **Simon Martinelli**，标题为 "From Specs to Code with AI Agents"。三者作者、标题、章节结构均不同，正文 MD5 各自独立 → 属同主题不同书，新建独立笔记，并通过双链互连。

### 本轮文件与产出

| 源文件（`New`） | 格式 | 处理结论 |
|---|---|---|
| Spec-Driven Development From Specs to Code with AI Agents (Simon Martinelli) | PDF 167 页 / 20.2 万字 / 177 条目录 | **新建笔记** → `AI\Spec-Driven Development...(Simon Martinelli).md` |

### 本轮产出总览

| 指标 | 数值 |
|---|---:|
| 字符 | **114,223** |
| 唯一双链 | 82 |
| 复习检查题 | **191** |
| Callout | 202 |
| 标题 | h1=1 / h2=16 / h3=124 / h4=56 / h5=1 |
| 代码围栏 | 88 行（44 对，成对） |
| 锚点 / `[!question]` / `<<<PAGE` 残留 | **0** |
| 目录覆盖 | **177/177 = 1.000**（零折叠） |

### 逐章要点

- **Ch1-2 为什么/框架**：code-first 与 vibe coding 的迷失；规格作为事实来源；AI Unified Process 五原则（可执行规格/极简/内建可追溯/AI 协作/一切版本控制）+ 三类工件（需求目录/实体模型/系统用例）；与 RUP 对比。
- **Ch3-4 写规格**：AI 辅助需求捕获 + 人工审查质量关口；系统用例 13 字段结构；可执行规格（可观察行为、一语句一规则、消除歧义）；验收标准与业务规则。
- **Ch5-7 实践/测试/工具**：use case→代码映射、guideline files 项目记忆、Skills/Plugins/MCP、先改规格再同步；规格即测试（test trophy 分层、TDD、覆盖率即规格完备度、AI 生成测试但不能验证）；Amazon Kiro / GitHub Spec Kit / AI Unified Process Marketplace 对比——"工具可选，纪律不可缺"。
- **Ch8-10 案例/规模化/实践**：Task Manager 10 步实战（含 `/requirements`、`/entity_model`、`/use-case-diagram`、`/implement` 等命令）；瓶颈转向需求工程、限界上下文扩缩、Kanban 优于 Sprint、规格仪表盘；五类失败模式与"审查无法被自动化掉"。

> [!warning] 原文问题标注
> 48 处 `[!warning]`：导言与目录第 5/6 章内容对调、多张表格 OCR 损坏（Table 3-1/3-4/3-6/9-1/9-2）、编号不一致（状态值、BR 编号、tag 名）、命令笔误、脚注缺失等，均原位标注未编造；图片仅图注无图像处如实说明。

---

## 🆕 第七轮（2026-12-19）：1 个文件，经核验为重复书 → 复用已有笔记

> [!abstract] 本轮一句话结论
> `New` 目录本轮只有 **1 个文件**：`The New SDLC with Vibe Coding - From Ad-Hoc Prompting to Agentic Engineering (Addy Osmani, Shubham Saboo etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf`（51 页 / 63,437 字符 / 44 条内嵌目录）。经逐字核验，其**正文与第五轮（2026-12-02）处理的版本完全一致**（去页码后归一化 MD5 均为 `8f028353dfd645d835ecb726021bbd97`，53,352 字符逐字符相同），系**同一本书的同一拷贝**。按既有规则「同书同内容 → 不新建、复用已有笔记」，**本轮不重复生成笔记**；已有笔记 `AI\The New SDLC with Vibe Coding...md` 质量复核达标（25,679 字符 / 49 标题覆盖全部 44 条 TOC / 17 双链 / 40 题 / 42 Callout / 211 处页码标注 / 12 图表索引，零折叠、围栏成对）。

> [!warning] 为什么没有新增笔记
> - **重复书判定**：本次 PDF 的页数（51）、字符数（63,437 正文）、TOC 条目（44）与第五轮语料完全吻合；正文归一化后逐字符相同。文件名、作者、章节结构也完全一致。
> - 与第四轮「Infante 终版 vs MEAP V08」不同——那是**同书异版**（页码体系不同，故新建）；本轮是**同书同拷贝**（内容零差异），故复用。
> - 已有笔记已满足全部标准（不折叠小节、带原书页码、Callout/双链/检查清单/图表索引/原文问题标注），无补写必要。重复生成只会制造冗余笔记、冲淡双链。

### 本轮文件与处理结论

| 源文件（`New`） | 格式 | 核验结果 | 处理结论 |
|---|---|---|---|
| The New SDLC with Vibe Coding… (Addy Osmani, Shubham Saboo etc.) | PDF 51 页 | 与第五轮版本正文 MD5 完全一致 | **复用已有笔记**，不新建、不扩写 |

### 已有笔记复核明细

| 指标 | 数值 |
|---|---:|
| 字符 | 25,679 |
| 标题 | 49（覆盖全部 44 条 TOC，零折叠） |
| 唯一双链 | 17 |
| 复习检查题 | 40 |
| Callout | 42 |
| 原书页码标注 | 211 |
| 图表索引 | 12 |
| 代码围栏 | 成对 |
| 残留锚点 / `[!question]` | 0 |

---

## 🆕 第六轮（2026-12-15）：8 个新文件，按「关联融合」重组

> [!abstract] 本轮一句话结论
> `New` 目录本轮**全部换新**为 8 个全新文件。按你新增的要求「**相关联的新文件最好融合整成一个笔记**」：**7 篇高度关联的 Anthropic 官方工程文章融合为 1 篇**《Anthropic Agent 工程实践合集》（**97,239 字符 / 84 唯一双链 / 128 题 / 225 Callout**，七篇小节零折叠）；**Atlassian 图片版《AI SDLC Transformation Playbook》单独成篇**（7,100 字符 / 13 题，逐页视觉精读 + 真实印刷页码）。本轮合计 **104,339 字符 / 141 题 / 241 Callout**。

### 本轮文件清单与融合决策

| 源文件（`New`） | 格式 | 处理结论 |
|---|---|---|
| Agent harness design_ 3 patterns… (Anthropic) | 网页打印 PDF（单页） | **融合** → 合集篇一 |
| Effective context engineering for AI agents (Anthropic) | 网页打印 PDF（单页） | **融合** → 合集篇二 |
| Building agents with Agent Skills (Anthropic) | 网页打印 PDF（单页） | **融合** → 合集篇三 |
| How Claude Code works in large codebases… (Anthropic) | 网页打印 PDF（单页） | **融合** → 合集篇四 |
| Don't let infrastructure slow down your agent build (Anthropic) | 网页打印 PDF（单页） | **融合** → 合集篇五 |
| How Anthropic's engineers turn ideas into AI agents (Anthropic) | 网页打印 PDF（单页） | **融合** → 合集篇六 |
| The enterprise guide to securing coding agents (Anthropic) | 网页打印 PDF（单页） | **融合** → 合集篇七 |
| ai_sdlc_transformation_playbook.pdf (Atlassian) | 扫描图片版 PDF（17 页） | **独立成篇** → `The AI SDLC Transformation Playbook (Atlassian).md` |

> [!warning] 为什么这样融合
> - **7 篇 Anthropic 文章**主题高度关联、互相交叉引用（harness ↔ context ↔ skills ↔ 基础设施 ↔ idea-to-production ↔ 大代码库 ↔ 安全），同属"把 Claude 工程化为生产级 Agent"一条主线 → 融合为单一笔记，各篇小节全部保留、零折叠，各带独立检查清单。
> - **Atlassian playbook** 是图片版、有真实印刷页码、组织转型视角，与库内 3 本 SDLC 笔记配套 → 单独成篇，通过双链与合集互连。
> - 融合只合并**同源同主题**内容，不把异质来源硬拼；7 篇网页文章无实质分页，按"不伪造页码"原则以小节编号组织。

### 本轮产出总览

| 指标 | 融合笔记（Anthropic 7 篇） | Atlassian playbook | 合计 |
|---|---:|---:|---:|
| 字符 | **97,239** | **7,100** | **104,339** |
| 唯一双链 | **84** | 8 | 92 |
| 复习检查题 | **128** | 13 | **141** |
| Callout | **225** | 16 | **241** |
| 锚点 / `[!question]` 残留 | **0** | **0** | **0** |
| 代码围栏 | 6 行（3 对，成对） | 0 | 全部成对 |

> [!note] 图片版 PDF 的处理（如实标注）
> `ai_sdlc_transformation_playbook.pdf` 17 页文字层几乎为空（全文 245 字符），本机无 OCR 引擎。采用**逐页高分辨率渲染（1792×2534）+ 视觉精读**，密集页切块放大。正文用**原文印刷页码**（右下 `n/15`），PDF 物理页 = 印刷页 + 1。凡图形化排版难以逐字辨认处（Design 阶段、Navigating change 举措、QUICK WIN 框）均 `[!warning]` 如实标注，未编造。

### 融合笔记逐篇要点

- **篇一 Harness 三模式 / 篇二 上下文工程**：用 Claude 已知工具（SWE-bench 49%）；问"能停掉什么"（自编排/自管 context/自持久化，BrowseComp 45.3%→61.6%）；谨慎设边界（prompt caching 五原则）；上下文工程的组成与长周期三技术（compaction/结构化笔记/子代理）。
- **篇三 Agent Skills / 篇四 大代码库**："code is all you need"、三级渐进式披露（100/<5k/按需 tokens）、SKILL.md 约束、"MCP connects, skills guide"；agentic search vs RAG、harness 七组件表、CLAUDE.md lean & layered。
- **篇五 基础设施 / 篇六 Idea-to-Production**：生产就绪 6 要素、15 位 FDE 中 14 位说基础设施没就绪（数据访问约 5 月、MCP 约 2 月）、week-one 请求表；五阶段流程、ARD 七要素、golden dataset 四原则、hillclimbing。
- **篇七 企业编码 Agent 安全**：scoping risk（四类 agentic risks）+ bounding risk（防御层与集中管控）；原文 "Insider risk" vs "Risk 4: Prompt injection" 命名矛盾已标注。

---

> [!abstract] 截至第四轮的一句话结论（历史）
> `New` 目录累计处理 **10 个文档**（8 个 PDF + 2 个 EPUB，抽取正文合计 **650.4 万字**），产出 **9 篇全新笔记 + 深度扩写 1 篇已有笔记**，合计 **354.7 万字 / 3,256 个标题 / 4,527 个 Callout / 706 个双链 / 2,066 道自测题**，全部放入 `AI\` 目录。目录覆盖度校验：**1.00 × 5 + 0.99 + 1.00（终版 Infante）+ 1.00（OpenCode，按正文目录条目）**，**无一小节折叠**。
>
> 本轮（第四轮，2026-11-04/05）新增两本：`AI Agents and Applications`（Roberto Infante，**正式出版终版**，450 页 / 90.3 万字）→ 产出 **37.1 万字 / 393 个标题 / 377 道自测题 / 117 处图表索引**，目录覆盖 **1.00**；`Mastering OpenCode`（Zenva Academy，156 页 / 15.0 万字）→ 产出 **7.5 万字 / 138 个标题 / 130 道自测题**。
>
> 历轮：第三轮（2026-11-03）`AI Agents: The Definitive Guide`（Koenigstein，602 页）53.8 万字；第二轮（2026-10-22）`An Illustrated Guide to AI Agents` 34.3 万字；首轮（2026-09）RAG/Neo4j/Spec-Driven 六本。

---

## 一、这次整理了什么

| 源文件 | 格式 | 大小 | 抽取正文 | 处理结论 |
|---|---|---:|---:|---|
| **AI Agents and Applications（Roberto Infante）** | PDF 450 页（**终版**） | 11.5 MB | **90.3 万字** | **本轮新建笔记**（库内已有同书 MEAP V08 版笔记，两版并存，见 3.2） |
| **Mastering OpenCode（Zenva Academy）** | PDF 156 页 | 4.1 MB | **15.0 万字** | **本轮新建笔记**（无内嵌 PDF 目录，按正文前扁平目录逐条落地） |
| AI Agents: The Definitive Guide（Nicole Koenigstein） | PDF 602 页 | 8.4 MB | 77.8 万字 | 新建笔记（第三轮） |
| An Illustrated Guide to AI Agents（Grootendorst & Alammar） | PDF 584 页 | 51.3 MB | 65.1 万字 | 新建笔记（第二轮） |
| 从零开始构建企业级RAG系统（李多多, 范国斌） | PDF 259 页 | 124.9 MB | 28.7 万字 | 新建笔记（首轮） |
| building-neo4j-powered-applications-with-llms | PDF 417 页 | 6.4 MB | 45.5 万字 | 新建笔记（首轮） |
| Hands-On RAG for Production | PDF 359 页 | 8.0 MB | 77.7 万字 | 新建笔记（首轮） |
| Spec-Driven AI Engineering（Gem Iroko） | **EPUB** 70 章 | 14.8 MB | 75.4 万字 | 新建笔记（超规格纳入） |
| Spec-Driven Development for Legacy Code | **EPUB** 56 章 | 38.6 MB | **146.7 万字** | 新建笔记（超规格纳入） |
| 智能体设计模式（Antonio Gulli） | PDF 304 页 | 5.8 MB | 28.0 万字 | **重复书** → 不新建，改为扩写已有笔记 |

> [!info] 为什么两个 EPUB 也做了
> 原定格式范围是 Word / PDF / TXT / Markdown。这两本 AI 主题 EPUB 能无损抽取（zip + XHTML），用轻量抽取器（zipfile + lxml，按 OPF spine 还原章节、保留 H1–H6 层级）纳入。**代价**：EPUB 无物理页码，这两篇笔记不带页码（frontmatter 标 `source_format: epub`），未伪造。

> [!warning] 智能体设计模式是重复书
> 与 `agentic-design-patterns.pdf` 为同一本书的拷贝（正文 285,436 vs 285,372 字、目录 335 vs 336 条）。不新建重复笔记，改为在 `AI\agentic-design-patterns.md` 深度补写。

---

## 二、产出总览

| 指标 | 数值 |
|---|---:|
| 处理文档 | **10 个** |
| 新增笔记 | **9 篇** |
| 扩写已有笔记 | **1 篇** |
| 抽取正文 | **650.4 万字** |
| 新增笔记字数 | **354.7 万字** |
| 标题总数 | **3,256** 个 |
| Callout | **4,527** 个 |
| 双链（各篇去重后求和） | **706** 个 |
| 复习检查清单 | **2,066 题** |
| 原书页码标注 | **5,980 处** |
| 图表索引 | **822 处** |
| 代码块 | **1,645** 个 |
| 残留续写锚点 | **0** |
| 代码围栏配对 | **全部成对**（逐篇按 CommonMark 规则校验） |

### 逐篇明细

| 笔记 | 字符 | 源字符 | 标题 | 双链 | Callout | 检查题 | 页码 | 图表索引 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **AI Agents and Applications（Infante 终版，本轮）** | **370,796** | 903,171 | **393** | **137** | **388** | **377** | **799** | **117** |
| **Mastering OpenCode（本轮）** | **74,640** | 152,708 | **138** | **30** | **109** | **130** | **222** | **39** |
| AI Agents: The Definitive Guide | 538,349 | 777,872 | 145 | 240 | 743 | 366 | 1,711 | 152 |
| An Illustrated Guide to AI Agents | 343,023 | 651,334 | 205 | 168 | 684 | 409 | 1,753 | 297 |
| 从零开始构建企业级RAG系统 | 238,141 | 286,885 | 187 | 36 | 313 | 62 | 360 | 23 |
| building-neo4j-powered-applications-with-llms | 267,919 | 454,964 | 272 | 17 | 219 | 112 | 442 | 26 |
| Spec-Driven AI Engineering | 325,307 | 754,259 | 570 | 26 | 536 | 212 | —（epub） | — |
| Hands-On RAG for Production | 391,325 | 776,953 | 269 | 22 | 452 | 40 | 368 | 31 |
| Spec-Driven Development for Legacy Code | **933,078** | 1,466,854 | **737** | 62 | 845 | **268** | —（epub） | 132 |
| 智能体设计模式（扩写） | 156,457 | 285,372 | 340 | 68 | 238 | 90 | 324 | 5 |

---

## 三、本轮新增之一：《AI Agents and Applications》（Infante 正式出版终版）

> [!abstract] 这本书的定位
> Roberto Infante，Manning，450 页，**2026 正式出版终版**（非 MEAP）。一条五部分能力阶梯：**提示词编程（Ch1–2）→ 摘要引擎与 LangGraph agentic 工作流（Ch3–5）→ RAG 问答机器人（Ch6–7）→ 高级 RAG（Ch8–10）→ 工具型 Agent / 多智能体 / MCP / 生产化（Ch11–14）**，附录 A–E（LangChain 速试 / Jupyter 环境 / LLM 选型 / SQLite / 开源 LLM 本地部署）。全书围绕一个「旅行助手」项目从 prompt 一路长成带 MCP 工具、guardrails、记忆的生产级 agent。

### 3.1 章节骨架（14 章 + 5 篇 + 附录 A–E，逐级展开）

| 章 | 页码 | 关键内容 |
|---|---|---|
| preface / about this book / author / cover | p18–28 | 卷前：路线图 / 阅读法 / 代码约定 / liveBook |
| Part 1 Getting started | p29 | Ch1(p31)：LLM 应用三层递进、LangChain 架构与核心对象模型、三条适配路线（提示工程/RAG/微调）、模型选型；Ch2(p55)：环境搭建、六种提示类型、one/two/few-shot、思维链、八要素提示结构 |
| Part 2 Summarization | p81 | Ch3(p83)：MapReduce 文档摘要、跨文档渐进式精炼；Ch4(p97)：研究摘要引擎（查询重写→搜索→抓取→摘要→报告）；Ch5(p131)：LangGraph StateGraph/条件边/循环、web research 的 agentic 化 |
| Part 3 Q&A chatbots | p147 | Ch6(p149)：RAG 基础与 ChromaDB；Ch7(p171)：问答机器人、对话记忆、LangSmith 追踪 |
| Part 4 Advanced RAG | p199 | Ch8(p201)：四种切块策略、多向量表示（摘要/假设问题/Parent-Child）；Ch9(p233)：查询重写、MultiQuery、Step-back、HyDE；Ch10(p256)：Text-to-SQL、语义 SQL、查询路由、RAG Fusion + RRF(k=60)、检索后处理四类 |
| Part 5 AI agents | p293 | Ch11(p295)：工具定义与 agent graph、REPL、多工具 agent、预构建 ReAct agent、LangSmith；Ch12(p321)：router/handoff/Supervisor 多智能体；Ch13(p336)：MCP 动机与架构、FastMCP 天气 server、Inspector 测试、接入 travel agent；Ch14(p355)：checkpointer 短期记忆、状态回卷、双层 guardrails、LangGraph Platform 部署 |
| 附录 A–E | p379–438 | A：LangChain 速试；B：Jupyter 环境；C：**模型选型**（12 家族表 + 9 维度 + 6 基准）；D：Windows SQLite；E：开源 LLM 本地部署（Ollama/LM Studio/llama.cpp/llamafile/vLLM/GPT4All + Transformers + 本地摘要引擎） |
| Index / 封底 | p439 / p450 | 「词条→印刷页码」索引（印刷页码比 PDF 页码约小 28，已给换算说明）+ 30 条关键术语抽样表 |

### 3.2 同书异版的处理决策

> [!warning] 为什么新建而不是扩写 MEAP 笔记
> 库中已有同书 **MEAP V08** 版笔记（527 页 / 83.7 万字 / 42.9 万字符）。逐条比对终版 450 页 / 90.3 万字：14 章标题完全一致，按节号仅 14 个末级小节在 MEAP 笔记中缺失——**内容同源但重排 + 修订约 6.6 万字**。
> 与「智能体设计模式」（两份拷贝内容一致 → 扩写）不同，这里**页码体系完全不同**（MEAP p7 ≈ 终版 p31 起），扩写会造成两套页码混排、无法复习定位。故按标准流程为终版新建独立笔记（文件名逐字符照抄），并在两篇笔记的「相关笔记」节互相链接，**复习时以终版页码为准**。

### 3.3 硬内容（具体机制、命令、代码、参数）

- **提示工程**：六类提示模板实例、回文数案例链（969/1691/1790 的错误演进）、`FewShotPromptTemplate` 全代码、8 要素提示结构（Markdown 与 XML 双版）。
- **摘要与工作流**：MapReduce 五步、refine 循环、web_search/web_scrape（含 User-Agent 反爬）、LCEL 全套链、`ResearchState` TypedDict、条件边路由 `route_based_on_relevance`（`iteration_count≥3` 终止）。
- **RAG 全链路**：Chroma 摄取/查询、四种切块策略对比表（500/300/300 参数）、Parent-Child / MultiVector / 摘要嵌入 / 假设性问题四套实现、Rewrite-Retrieve-Read / MultiQueryRetriever / Step-back / HyDE 完整 LCEL 链、Self-querying 三方式、语义 SQL（pgvector）三步、Literal 枚举路由器 + 分派表、RAG Fusion 的 RRF 公式（k=60）。
- **Agent 与 MCP**：`@tool` 装饰器与 schema、agent graph 组装、多工具 system guidance、预构建 ReAct agent、Supervisor「往返票」交互、FastMCP 2 + Streamable HTTP 天气 server、MCP Inspector 测试、`MultiServerMCPClient` 接入、stdio vs 远程通信取舍。
- **生产化**：`checkpointer`/`thread_id`/`use_previous_response_id` 四步改造、`get_state_history` 状态回卷、router 级拒答 + agent 级 `pre_model_hook` 双层 guardrails、LangGraph Platform / Open Agent Platform。
- **附录 C/E 数值表全照抄**：12 模型家族表、选型 9 维度 + 6 基准、本地推理引擎六选项（端口 11434/8000/8080/4891）、Llama-70B 140GB、A100 ≥$10,000、量化 13.5→3.9GB 等硬件数字。

### 3.4 覆盖度与质量校验

| 项目 | 结果 |
|---|---|
| 原书内嵌目录条目 | **399**（含索引字母 26 条） |
| 笔记标题（不含代码块内） | **393** |
| 未命中条目 | **0**（附录/封底 6 条为中文标题写法，实际全覆盖）→ 覆盖率 **1.00** |
| 代码围栏 | 628 行 / **314 块，全部成对** |
| 检查清单 | 14 章各一组 + Part 2 总览 + 全书清单，共 **377 题**，全部 `- [ ]` 可勾选 |
| 残留 `<!--NEXT-->` / `<!--CHUNK-->` / 分片衔接痕迹 | **0**（合并后统一清理） |
| frontmatter | 完整（source 绝对路径、pages 450、source_chars 903,171） |

### 3.5 原文问题标注（92 处 `[!warning]`，未编造）

典型：第5章节点 `num_search_queries=3` 与第4章常量 2 不一致（两章同应用不同阶段）；p167 测试输出 `model='gpt-4o-mini-2024-07-18'` 与正文 GPT-5-nano 不一致（旧输出未更新）；p181 把第 6 章实现误写为 chapter 5；chunk expansion 的 `if previous_chunk_num:` off-by-one bug；listing 9.1 摄入循环重复切分；RRF 代码 `(group_id, local_rank)` key 无法跨组累加（与 RRF 定义矛盾）；`hypotetical_document` 拼写；图 11-2 "lim_node" 排印、清单 12.1 `},,` 双逗号；表 C.1 Llama-4/Grok 3.5 与正文矛盾、Claude Opus 4.5 命名混乱；Ollama 专有 API vs 表 E.3「兼容」矛盾；原书**未给出任何模型定价**（如实标注，未用外部价格表补写）；「REPL 调试」与 RAPTOR 在相应章节原文中未出现（显式声明，不编造）。

---

## 四、本轮新增之二：《Mastering OpenCode》（Zenva Academy）

> [!abstract] 这本书的定位
> 156 页的 **agentic coding 实操教程**，载体是开源 CLI 工具 OpenCode。主线：安装与 provider 配置 → `/init` 代码库探索与 AGENTS.md 生成 → Plan/Build 双 agent 工作流与权限系统 → 三层指引（AGENTS.md / 配置 instructions / Skills）→ Vibe Engineering 逐任务执行（Django 项目 4 个任务）→ 应用挑战（澄清问题驱动的完整规划-实现循环）→ Ollama 本地模型 → 附录四件套（AGENTS.md / PLAN.md / README.md / SKILL.md 全文）。

- **产出**：74,640 字符 / 138 标题 / 30 双链 / 109 Callout / **130 道自测题**（各章 55 + 全书 25 + 前半 50）/ 222 处页码 / 39 处图表索引（界面截图为主，无图注处如实标注）。
- **覆盖度**：原书无内嵌 PDF 目录，按正文前扁平目录（p3–7）逐条落地——11 章（Introduction/Getting Started/Installation/Codebase Exploration/Agent Workflows/Agent Instructions/Vibe Engineering/Applied Challenge/Local Models/Closing Words/Appendix）下所有小节（含 Task 1–4、澄清问题 1–4、SKILL.md 19 区块）**零折叠**，围栏全部成对。
- **硬内容**：`npm i -g opencode-ai`、OpenAI 三种认证 vs Anthropic 仅 API key、opencode.json 权限 JSON（默认例外 doom_loop/external_directory/.env denied、通配符 `*`/`?` 与「最后匹配获胜」）、/init 扫描、@ 模糊搜索、Plan/Build 切换与 undo、SKILL.md 结构、速率限制应对（40–50 秒）、Task 1–4 的 Django 改动（login_required / is_public 过滤 / requirements.txt / SECRET_KEY 环境变量）、澄清问题 1–4、Ollama（gemma4:e4b、127.0.0.1:11434、config.json 四字段、75+ provider）、硬件三档（8–16GB RAM/8GB VRAM 起，64–128GB 高档）。
- **原文问题 18 处 `[!warning]`**：p12 把 Claude Code 误列为 provider、`opencode –help` en-dash 笔误、SKILL.md 技术栈与项目实际栈偏离（原书自述域规范示例）、附录 AGENTS.md "No requirements.txt exists yet" 与 PLAN.md 1.3 已完成状态矛盾、config.json 含 `//` 注释非标准 JSON、模型名 "Gemma 4/gemma4:e4b" 照录未更正等。

---

## 五、历轮新增（摘要）

### 5.1 《AI Agents: The Definitive Guide》（Koenigstein，第三轮）

> [!abstract] 定位
> O'Reilly，602 页，12 章。核心论断：**智能体不是更强的模型，而是一套被工程化约束起来的系统**。全书一条工程闭环：状态机蓝图（Ch1–2）→ 学习与测试时算力（Ch3）→ 模型选型（Ch4）→ 生产契约与工具（Ch5）→ 隔离执行（Ch6）→ 部署物理（Ch7）→ 双层评测（Ch8–9）→ 记忆治理（Ch10）→ 成本（Ch11）→ 威胁建模（Ch12）。

- 产出 538,349 字符 / 145 标题 / 366 题；目录覆盖 **116/116 = 1.00**。
- 硬内容：FSM/HSM→LangGraph 映射、GRPO/ART/AB-MCTS、Pydantic 契约/Instructor/MCP/Deep Agents、Docker 隔离与 `exec()` 泄漏实证、冷启动 124.6s、trace→自定义 benchmark、time travel 与三类长期记忆、KV cache 显存公式与 cost multiplier **4.8**、红队 11 条用例库。
- 186 处 `[!warning]`：Table 7-8 称前缀缓存 2–5× vs 实测 1.11×/1.23×、p119 标题与正文相反、STRIDE/OWASP 映射显式标「非原书」等。

### 5.2 《An Illustrated Guide to AI Agents》（Grootendorst & Alammar，第二轮）

图解 + 直觉优先 + 边读边搭 TinyAgent：LLM → 推理 → 记忆 → 工具/MCP → 规划/反思 → 评测 → 多智能体/多模态/代码智能体。343,023 字符 / 205 标题 / 409 题 / 162/162 覆盖。硬内容：pass@k vs pass^k、多模态三类连接器、DeepSeek-R1 五步流水线、A2A vs MCP。126 处 `[!warning]`。

### 5.3 智能体设计模式：扩写而非新建

与 `agentic-design-patterns.pdf` 同书拷贝 → 在已有笔记上深度补写：91,828 → **156,457 字符**、163 → 340 标题、目录覆盖 0.49 → 309 条逐条对齐；附录 B–G 从一整节拆为 6 节 38 子节。

---

## 六、覆盖度校验（「有没有折叠小节」的硬指标）

方法：拿 PDF 内嵌目录（或 EPUB 章节层级 / 正文前扁平目录）条目，逐条在笔记里检索，**全部命中才算不折叠**。

| 笔记 | 目录条目 | 笔记标题 | 缺失 | 覆盖率 |
|---|---:|---:|---:|---:|
| **AI Agents and Applications（本轮）** | 399 | 393 | **0** | **1.00** |
| **Mastering OpenCode（本轮，正文目录）** | ~110 | 138 | **0** | **1.00** |
| AI Agents: The Definitive Guide | 116 | 145 | **0** | **1.00** |
| An Illustrated Guide to AI Agents | 162 | 205 | **0** | **1.00** |
| Hands-On RAG for Production | 239 | 269 | **0** | **1.00** |
| building-neo4j-powered-applications-with-llms | 199 | 272 | **0** | **1.00** |
| 从零开始构建企业级RAG系统 | 174 | 187 | 1（封底） | **0.99** |

> [!note] 校验发现的缺口已全部补掉
> 首轮缺失 41 条：21+20 条卷前页 → 补两个 `## 卷前内容` 章节；4 条 Neo4j 正文小节折叠 → 按 `#####` 插入；1 条 Part 级标题、1 条封底（无内容）。本轮 6 条「缺失」均为附录/封底中文标题写法（`附录 A.` vs `appendix A`），人工复核实际全覆盖。

---

## 七、原文问题标注汇总

| 笔记 | `[!warning]` 标注 | 主要类型 |
|---|---:|---|
| **AI Agents and Applications（本轮）** | **92** | 数值不一致（章节间配置/模型名）、代码 bug（off-by-one/RRF key）、拼写笔误、模型定价缺失如实标注 |
| **Mastering OpenCode（本轮）** | **18** | provider 误列、状态矛盾（requirements.txt）、非标准 JSON、图注缺失 |
| AI Agents: The Definitive Guide | 186 | 表格截断 / 数值矛盾 / 代码不自洽 / 术语归属声明 |
| An Illustrated Guide to AI Agents | 126 | 图注缺失 / 代码笔误 / 前后矛盾 |
| 从零开始构建企业级RAG系统 | 35 | 图 7-7 RRF 数值不自洽、公式 OCR 错乱 |
| building-neo4j-powered-applications-with-llms | 26 | p374 "AWS: For Azure"、表格列错位 |
| Spec-Driven AI Engineering | 25 | 约 30 处 Figure 仅图注 |
| Hands-On RAG for Production | 55 | `calc` vs `calculator` 口径不一致 |
| Spec-Driven Development for Legacy Code | 177 | 六维 vs 七维、必填项数不一致 |
| 智能体设计模式 | 19 | 印刷页码 ↔ PDF 页码勘误表 |

> [!note] 处理原则
> 原文笔误、矛盾、图缺失一律**保留原样 + `[!warning]` 原位标注**，不替原书圆场、不拿外部知识冒充原书内容。第三方框架映射显式标「非原书」；补充性内容另设 `[!note] 补充（非原书内容）` 与正文严格分离。

---

## 八、顺带做的格式统一

| 动作 | 对象 | 结果 |
|---|---|---|
| 检查清单统一 `- [ ]` 可勾选 | 历轮全部分片 | 合并时统一转换，`[!question]` 残留 **0** |
| 章标题统一「第 N 章」前缀 | Infante 终版 | 第 3–9 章补齐前缀，14 章风格一致 |
| 分片衔接痕迹清理 | Infante 终版 | 删除 `<!--CHUNK2-END-->`、重写「本段/片段」为章域表述、`相关笔记` 改名 `阶段索引`，残留 **0** |
| 卷后补全 | 本轮两书 | 自写 `Index` 结构说明 + 印刷/PDF 页码换算 + 30 条词条抽样表、封底要旨、相关笔记、全书复习检查清单 |
| 枢纽页挂载 | 本轮两书 | `枢纽\Agent.md`（refs 66→73，docs 19→20）、`枢纽\MCP.md`（refs 76→88，docs 19→20）、`枢纽\RAG.md`（refs 180→198，docs 23→24）、`枢纽\Agentic Coding.md`（refs 10→18，docs 5→6）、`枢纽\AI 编程.md`（refs 4→5，docs 4→5）、`枢纽\Skills.md`（refs 80→85，docs 18→19） |
| 代码围栏校验 | 全部 10 篇 | 按 CommonMark 规则逐篇模拟配对，**全部成对** |

---

## 九、全库终态（2026-12-19 21:16 实测，含第九轮）

| 指标 | 数值 |
|---|---:|
| 全库笔记（所有 `.md`，含报告与枢纽页） | **725 篇 / 5,470.6 万字** |
| AI 目录笔记 | **57 篇 / 1,188.4 万字** |
| AI 目录标题总数 | 16,137 |
| AI 目录复习检查题 | 4,088 |
| AI 目录唯一双链 | 2,302 |
| AI 目录 Callout | 15,056 |
| 残留 `<!--NEXT-->` / `<!--PARTn-END>` / `<!--CHUNK` / `<<<PAGE` / `[!question]` | **0** |

> [!note] 篇数变化脉络
> 全库 721（第六轮）→ 723（第七轮，架构目录 2 篇）→ 724（第八轮，AI 目录新增《Spec-Driven Development》）→ **725（第九轮，AI 目录新增《SDD工程实战·OpenSpec》）**；AI 目录 55 → 55（第七轮重复书复用）→ 56 → **57**。

---

## 十、建议复习顺序

> [!tip] 按「智能体解剖图 → 工程闭环 → LangChain/LangGraph 全栈实战 → RAG → 工程化」的顺序
> 1. **`An Illustrated Guide to AI Agents`** —— 智能体解剖图建立心智模型，配合 TinyAgent 边学边写
> 2. **`AI Agents: The Definitive Guide`** —— 补生产视角：契约/隔离/部署物理/评测/记忆治理/成本/威胁建模
> 3. **`AI Agents and Applications`（Infante 终版）** —— 第 3 位换挡到**框架全栈实战**：同一项目从 prompt 一路长成 MCP 工具 + guardrails + 记忆的生产级 agent；附录 C/E 当作模型选型与本地部署的速查表。与 MEAP V08 版对照时**以终版页码为准**
> 4. **`Mastering OpenCode`** —— 读完立即上手的 agentic coding 操作手册，与 `Claude Code 工程化实战` 互为印证（Plan/Build 双 agent、三层指引、权限系统可直接迁移）
> 5. **`从零开始构建企业级RAG系统`** → 6. **`Hands-On RAG for Production`** → 7. **`building-neo4j-powered-applications-with-llms`**（GraphRAG）→ 8. **`智能体设计模式`** → 9. **`Spec-Driven AI Engineering`** → 10. **`Spec-Driven Development for Legacy Code`**

> [!tip] 第六轮新增两篇的插入位置
> - **`Anthropic Agent 工程实践合集`**（本轮融合笔记）—— 接在第 1 篇 `An Illustrated Guide` 之后作为**"工程化"主干**：从 harness/context 到 skills/大代码库，再到生产落地与安全，是官方视角的完整工程主线。
> - **`The AI SDLC Transformation Playbook (Atlassian)`**（本轮）—— 与 `The AI-Native SDLC Playbook` 配套复习，一实操一战略，属组织级 AI 原生 SDLC 转型视角。

> [!tip] 第八轮新增的插入位置
> - **`Spec-Driven Development (Simon Martinelli)`**（本轮）—— 放在 Spec-Driven 三本**之首**：先读它建立"规格即事实来源 + AI Unified Process"的完整框架，再读 `Spec-Driven AI Engineering`（Iroko，侧重工程化流水线）与 `Spec-Driven Development for Legacy Code`（Teklor，侧重遗留代码逆向）。三者视角互补，构成规格驱动开发三部曲。

> [!tip] 第九轮新增的插入位置
> - **`SDD工程实战：用OpenSpec从零构建真实项目`**（本轮）—— 作为 Spec-Driven 主题的**工具落地篇**，放在三部曲之后：前三本讲"为什么/怎么写规格"，本本讲"用 OpenSpec 工具把规格驱动真正跑起来"（`/opsx:apply`/`verify`/`sync`/`archive`/`explore` 全流程 + Team KB 实战）。

配套枢纽页：`枢纽/RAG.md`（24 篇）、`枢纽/Agent.md`、`枢纽/Agentic Coding.md`、`枢纽/上下文工程.md`、`枢纽/MCP.md`、`枢纽/AI 编程.md`、`枢纽/Skills.md`、`枢纽/CLAUDE.md`、`枢纽/Claude Code.md`，可作横向索引入口。
