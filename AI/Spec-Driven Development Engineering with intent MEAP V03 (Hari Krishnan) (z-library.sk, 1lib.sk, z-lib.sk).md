---
title: "Spec-Driven Development: Engineering with intent (MEAP V03)"
tags:
  - Spec-Driven Development
  - 意图工程
  - AI编程
  - Agent Harness
  - 复习笔记
source: "D:\\Work\\MyDemos\\New\\Spec-Driven Development Engineering with intent MEAP V03 (Hari Krishnan) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
source_format: pdf
author: "Hari Krishnan"
pages: 212
source_chars: 440701
date: 2026-12-28
type: review-note
status: 精读完成
rating: 核心必复习
---

# Spec-Driven Development: Engineering with intent（MEAP V03）

> [!abstract] 一句话结论
> Manning 2026 年 MEAP V03（Hari Krishnan）把「AI 编码时代的核心瓶颈」定义为**意图表达（intent articulation）**，而不是写代码：编码 agent（Claude Code / OpenCode / Codex / Cursor）把实现成本压低后，人的可用性与会话间意图流失成为主要约束。全书提出以 [[Spec-Driven Development]]（SDD）与 [[Autonomous Iteration Workflow]]（如 [[Ralph Loop]]）把意图固化为持久控制面（spec / tasks / 测试 / standing context），并把可复用的 [[Intent Harness]] 当作独立交付物来工程化与治理。本 MEAP 收录第 1–6 章，134 条内嵌目录逐条展开、零折叠。

> [!info] 版本、页码与图表口径
> - 本文件为 **MEAP V03**（Manning Early Access Program，Copyright 2026），PDF 共 212 页、440,701 字符。PDF 第 5 页 `brief contents` 列出 **10 章**，但本 MEAP 正文仅含 **第 1–6 章**（第 7–10 章：Brownfield SDD、Spec-Driven Rewrites、SDD as an Organizational Capability、Becoming an Intent-Native Organization 尚未收录）。
> - 笔记中 `（pN）` 一律为 **PDF 物理页码**（与语料分页标记及 PDF 书签目录一致）；原书印刷页码 = PDF 页码 − 5（如 PDF p6 = 印刷 p1，PDF p212 = 印刷 p207）。
> - 语料中大量插图（Figure 1.1–1.6、Figure 4.1–4.5、Figure 6.1–6.3 等）仅有图题或图注、无图像内容；凡关键图处均以 `> [!info] 建议复习原书图表：第 N 页 - ...` 标注并概括核心结论，未编造图中细节。
> - PDF 文本层的 `ﬁ/ﬂ` 连字抽取异常按正确拼写（Specification / workflow）书写；原文 Listing 错序、编号冲突、截断与笔误在对应位置以 `> [!warning]` 显式标注。

> [!tip] 复习路径
> 1. **第 1 章（p6–27）**：建立 intent / intent articulation / 意图产物与「新团队成员 onboard」心智模型，明确何时不该用 IDD。
> 2. **第 2 章（p28–68）**：SDD 操作总纲——好规格特征、What/How/Tasks 工作流、OpenSpec 命令链、vibe coding 的上下文债与 SDD 误区。
> 3. **第 3 章（p69–98）**：让规格保持 alive——四类意图流失反馈环、治理回路、Control Authority × Fidelity 四状态与工具评估框架。
> 4. **第 4 章（p99–134）**：团队层协作——Product / Architect / Engineer 三角色、四种协作模式、URL shortener 团队实操与 constitution 评审。
> 5. **第 5 章（p135–181）**：融入现有流程——看板工作项接入、Linear + OpenSpec 实操、多仓库应用级/组件级规格与 ADR、从 human-centric 到 agent-centric 的 intent routing。
> 6. **第 6 章（p182–212）**：Intent Harness 产品化——能力隔离与抽取、模板组合、usage evidence / ablation / pruning 维护闭环。

---

## 前置材料

### copyright（p2）

> [!note] 版本与版权信息
> MEAP Edition（Manning Early Access Program），书名 *Spec-Driven Development: Engineering with intent*，**Version 3**，Copyright 2026 Manning Publications Co.；更多信息见 `manning.com`，读者反馈与勘误入口为 liveBook（`liveBook` discussion forum）。本笔记所有内容据该 MEAP V03 语料提炼，后续正式版章节编号与内容可能变化。

### welcome（p3–4）

> [!abstract] 作者写给读者的定位说明
> Hari Krishnan 说明本书面向**正在写代码的人**，以及曾经编程、如今承担其他职责的人：只要在日常工作中使用 Claude Code、OpenCode、Codex 等 AI 编码 agent，熟悉 Git 与终端命令即可，**无需预先掌握 SDD 或 Autonomous Iteration Workflow**。

| 维度 | 作者原始表述 | 对复习的含义 |
|---|---|---|
| 核心技能 | 让 agent 构建「你想要的」而非「它以为你想要的」——即**清晰表达意图** | 意图表达是全书第一因变量 |
| 覆盖方法 | [[Spec-Driven Development]]（SDD）+ Autonomous Iteration Workflows（如 [[Ralph Loop]]） | 强调**工具无关（tool-agnostic）**的基础原则 |
| 作者路径 | 从聊天界面复制粘贴代码 → [[Vibe Coding]] → 「我成了瓶颈」：agent 只能按人的可用速度推进、跨会话遗忘细节、人仍需为生成代码负责 | 三个痛点分别对应「可用性瓶颈 / 会话记忆 / 问责」 |
| 关键心智模型 | 把每个编码 agent 会话当作**需要快速上手的新团队成员**，从「下指令」转为「对话并减少未言明之处」 | 把对话中浮现的意图保存在单次会话之外，agent 才能脱离人的在场独立执行 |
| 目标产出 | 把意图转成 durable artifacts（规格、测试等），从单特性扩展到团队、多仓库与分布式架构 | 与第 6 章把 [[Intent Harness]] 当作交付物首尾呼应 |

> [!tip] 复习定位
> p4 为作者致谢与 liveBook 论坛邀请（欢迎提问、评论与建议，以塑造后续 MEAP 章节）；无新增技术考点，不必逐字记忆。

### brief contents（p5）

> [!info] 原书目录与 MEAP 覆盖范围
> PDF 第 5 页 `brief contents` 共列 **10 章**，本 MEAP V03 仅收录 **第 1–6 章**；第 7–10 章未在本文件中出现。

| 序号  | 原书章名                                                        | 本 MEAP 是否收录 |
| --- | ----------------------------------------------------------- | ----------- |
| 1   | Introduction to Intent-Driven Development                   | ✅ p6–27     |
| 2   | Writing Your First Specification                            | ✅ p28–68    |
| 3   | Keeping Specs Alive                                         | ✅ p69–98    |
| 4   | Collaborating Across Product, Architecture, and Engineering | ✅ p99–134   |
| 5   | Integrating SDD with your existing workflow                 | ✅ p135–181  |
| 6   | The Intent Harness as a deliverable: engineering for reuse  | ✅ p182–212  |
| 7   | Brownfield SDD — Working with Existing Codebases            | ❌ 未收录       |
| 8   | Spec-Driven Rewrites                                        | ❌ 未收录       |
| 9   | SDD as an Organizational Capability                         | ❌ 未收录       |
| 10  | Becoming an Intent-Native Organization                      | ❌ 未收录       |

> [!warning] 原文抽取瑕疵
> PDF 文本层在 `brief contents` 出现 `ﬁ/ﬂ` 连字抽取异常（连字字符被替换为 C1 控制字符，如 `Speci…cation`、`work…ow`、`Brown…eld`），笔记按正确拼写（Specification / workflow / Brownfield）书写，不影响语义。

---

## 篇目结构总览

| 章 | 标题 | PDF 页 | 核心交付 |
|---|---|---|---|
| 1 | Introduction to Intent-Driven Development | p6–27 | 意图定义、意图表达前置、何时不用 IDD |
| 2 | Writing Your First Specification | p28–68 | 规格特征、SDD 工作流、上下文债、OpenSpec 实操 |
| 3 | Keeping Specs Alive | p69–98 | 四类反馈环、PDCA 治理、规范四状态、工具评估 |
| 4 | Collaborating Across Product, Architecture, and Engineering | p99–134 | 三角色、四协作模式、standing context、团队实操 |
| 5 | Integrating SDD with your existing workflow | p135–181 | 看板集成、多仓库规格、ADR、intent routing |
| 6 | The Intent Harness as a deliverable: engineering for reuse | p182–212 | 能力抽取、模板组合、ablation 与 pruning |

---

> [!abstract] 第 1 章主线
> 《Spec-Driven Development: Engineering with intent》（Hari Krishnan，Manning Publications，2026）的 MEAP V03。核心命题：编码 agent（Claude Code / OpenCode / Codex / Cursor）把「写代码」的成本大幅压低后，瓶颈从写代码转移到**把人的意图表达清楚**。全书主线是一条可复用链条：原始直觉/想法 → 目的（Why）→ 可执行的[[意图表达]] → 持久化[[意图产物]]（[[规格说明]]与测试，作为主要控制面）→ [[上下文工程]] → [[执行骨架]]独立执行 → 人类审查与验证。作者把每次 agent 会话类比为「需要快速上手的新团队成员」，因此必须把对话中浮现的意图保存到单次会话之外。本片覆盖第 1 章全部 1.1–1.8 节，奠定 [[Intent-Driven Development]]、[[Intent Harness]]、[[Spec-Driven Development]]、[[Ralph Loop]] 等全书地基概念。

> [!info] 版本与页码说明
> 本片为 **MEAP V03**，仅包含第 **1–6 章**；PDF 第 5 页 `brief contents` 实列 **10 章（1–10）**，其中第 7 章 `Brownfield SDD — Working with Existing Codebases`、第 8 章 `Spec-Driven Rewrites`、第 9 章 `SDD as an Organizational Capability`、第 10 章 `Becoming an Intent-Native Organization` **未包含在本 MEAP 中**。页码换算：**MEAP 印刷页码 = PDF 页码 − 5**（如 PDF p6 = 印刷 p1，PDF p27 = 印刷 p22）；本笔记所有标题与图表索引统一使用 PDF 页码。封面（PDF p1）为图像，文本层为空；版权页 p2、welcome p3–4、brief contents p5 已压缩进本段与上方主线。

> [!warning] 任务说明与原文不一致（如实标注）
> 派单说明写「brief contents 列 9 章，7–9 章未包含」，但 PDF 第 5 页 `brief contents` 实际列出 **10 章（1–10）**，缺失的是 **7–10 章**。按原文取证，应以「10 章、7–10 章未包含」为准，不替说明圆过去。

> [!warning] 原文图像在文本层缺失
> 图 1.1–1.6 的图像本体未进入 PDF 文本层，仅保留图注与正文对图的解说；下方 `> [!info] 建议复习原书图表` 均依据图注与正文归纳核心结论，复习时须回原书查看图像本身。

### Chapter 1: Introduction to Intent-Driven Development（p6）

> [!abstract] 本章主线（p6 "This chapter covers"）
> 1. AI 编码语境下「intent」到底是什么；2. 为什么[[意图表达]]成为新瓶颈；3. [[Intent-Driven Development]] 是什么、如何运转；4. [[Spec-Driven Development]] 与 [[Ralph Loop]] 入门。

> [!note] 核心考点
> **[[Intent-Driven Development]]（IDD）定义**：一种 AI 原生工程方法，专注于把隐含的人类意图转化为对 agent 可用且一致的**语言与系统**，使 agent 能独立生成与意图高度对齐的实现。它通过把「意图」当作有效上下文的核心元素来应对 [[vibe coding]] 的固有问题。章节立论：模型能力越强、自主执行的工作段越长，以「人写代码的速度」为中心组织的人类中心工作流越接近极限；瓶颈正从 writing code 转向 articulating intent。

**关键解析**：「快速用 agent 做出一个 feature」与「修缺陷、加能力、在数周数月持续开发中保住 AI 速度优势」是两件事。作者预判 coding agents 将写出几乎全部代码，人类转向 **review-centric（以审查为中心）** 角色，因此必须建立能结构化信息、引导 agent 抵达预期结果的**系统**，而不是依赖一次性提示词。IDD 的目标是在个人、团队、组织三个层级都可落地。

> [!warning] 易错点
> 把「单次生成快」误当成「可持续产能」。换更强模型或优化执行编排，都补不上未言明的意图；IDD 针对的是长期演进中决策不随会话丢失的问题，而非一次性生成技巧。

> [!question] 自测
> 1. 用一句话复述 IDD 的定义，并指出它与 vibe coding 的根本分歧。
> 2. 为什么说「人类转向 review-centric 角色」是 IDD 的前提？

#### 1.1 Understanding intent（p7）

> [!note] 核心考点
> 人机协作达成的共识必须固化进**持久化[[意图产物]]**：[[规格说明]]（specifications）与测试。它们与由之生成的实现/代码同为 **first-class citizens（一等公民）**，并作为 agent 生成或重新生成整个应用与产品的 **source of truth**。

**关键解析**：书中给出「Windows → Linux 日志清理脚本」的证据链：原始提示要求生成脚本，删除指定日期之前的日志文件，**且仅当存在对应归档时才删除**，最初要求 Windows 版。若日后迁到 Linux，以 Windows 脚本为起点会让 agent 走一条**间接路径**——先由代码反推底层意图，再翻译成 Linux 实现，产生 **translation loss（翻译损耗）**；更直接的做法是丢弃 Windows 实现、回到原始提示重新生成 Linux 版。因此**提示词/意图产物比它生成的任何单个实现更耐久**，IDD 把这一原则系统化。

> [!warning] 易错点
> 把生成出来的代码当事实来源、从实现反推意图，会引入翻译损耗；保质期长的是意图产物，不是某个平台的实现。

> [!question] 自测
> 为什么「回到原始 prompt 重新生成」比「让 agent 把 Windows 脚本改写成 Linux 脚本」更可靠？

##### 1.1.1 Stating requirements without making intent explicit（p7）

> [!note] 核心考点
> 典型「只写需求、不写意图」的提示词（PDF p7，印刷 p2）：
>
> ```text
> Add a password reset feature for users to request reset links via email
> ```

**关键解析**：这条提示具体、可执行，agent 很可能「正确」完成：更新密码哈希、通过邮件发重置链接，却**保留所有活跃登录会话（active sessions）**。若真实目标是「帮助用户恢复一个可能被接管的账户」（[[账户接管]] / account takeover），功能即告失败——所有明写要求都满足，失败出在**未言明的内容（what was left unsaid）**。

| 对比维度 | 人→人（PO 与开发者） | 人→agent |
|---|---|---|
| 隐性知识持有者 | 产品负责人（来自客服工单、安全事件复盘，知道必须失效会话） | 工程师本人（做过认证系统、读过账户接管事件） |
| 执行方假设 | 工单已写全所需信息 | agent 只从文本出发，按字面执行 |
| 失败机制 | 一人脑中的知识没有传给执行者 | 完全同构，只是隐性知识持有者换成了工程师 |

> [!info] 建议复习原书图表：第 9 页 - 图 1.1（印刷 p4）
> 核心结论：人的真实意图与 agent 的模型训练之间缺乏共同基础（common ground）时，agent 会把「密码重置」解释为「仅更新密码哈希」，不处理活跃会话失效，产出与期望不对齐的实现。

> [!warning] 易错点 / 难点
> **需求逐条满足 ≠ 功能成功**。把责任归咎于模型训练不够强，等于指望「很聪明的同事会读心」：结果取决于模型训练碰巧与你的意图有多接近，不可作为策略。升级模型或换更好的执行系统都无法填补解释鸿沟（interpretation gap），只有把未言明的内容说出来才行。

> [!question] 自测
> 密码重置案例中，哪一条未写进提示词的约束决定了功能成败？为什么「换更强的模型」不是解法？

##### 1.1.2 What is “Intent”?（p9）

> [!note] 核心考点
> **[[意图表达]]（Intent）= 目的的可执行表达（actionable expression of purpose）**。它把更宽的「为什么（Why）」显式化，并与「做什么（What）」连起来，为下游所有决策提供上下文。书中改进后的提示（PDF p9，印刷 p4）：
>
> ```text
> Build a password reset flow whose goal is to recover a potentially compromised
> account, not merely to rotate a credential
> ```

**关键解析**：目的本身不可直接执行——「帮用户重新获得账户访问权」也可以通过「联系客服」实现，因此必须落到具体方式（构建密码重置流程）。目的 → 意图 → 上下文的传导关系见下表与图 1.2。

| 层面 | 只有需求（无意图） | 显式意图（恢复可能被接管的账户） |
|---|---|---|
| 技术设计 | 只更新 `password hash` | 加入**失效全部活跃会话**机制 |
| 验证标准 | 只测新密码可用 | 测试确认重置后**每一条既有 session 都被终止** |
| 用户体验 | 提示「密码已修改」 | 传达紧迫性并确认「账户已安全」（如展示其他设备的活跃会话） |

> [!info] 建议复习原书图表：第 10 页 - 图 1.2（印刷 p5）
> 核心结论：直觉（用户被账户盗用困扰）经目的（帮其恢复访问）聚焦后，被表达为定义期望结果与成功标准的意图；该意图既是**上下文的种子**，又是**过滤器**——纳入会话存储设计、安全策略，排除支付模块等无关信息，给 agent「刚好够用」的信息而非全量倾倒。

> [!warning] 易错点
> 意图必须在**每一层**（产品框定、技术选型、验证、UX）都显式浮现；只要某一层缺席，agent 就会在该层自行假设，偏差逐层累积、离原目标越来越远。

> [!question] 自测
> 按书中定义，为什么「目的」本身不是意图？意图在上下文构造中承担哪两个角色？

##### 1.1.3 What "Intent" is not?（p11）

> [!note] 核心考点
> 四者辨析（均**不是** intent 本身）：

| 概念 | 性质 | 密码重置案例中的例子 | 能否直接指导具体变更 |
|---|---|---|---|
| [[直觉]]（intuition） | 由经验沉淀的「感觉某事重要」 | 处理过疑似账户接管事件后的隐约不安：账户安全需要改进 | 否，太含糊 |
| 想法（ideas） | 可能的方向 | 允许用户重置密码 | 否，未说明目的与判据 |
| 目标（objective） | 更大的宏观目标 | 提升账户安全 | 否，范围过大 |
| **意图（intent）** | 针对**某次具体变更**的目的的可执行表达 | 构建密码重置流程以恢复可能被接管的账户，并据此决定会话失效与验证 | 是 |

**关键解析**：**意图只是上下文的一部分，不等于上下文本身**；它的作用是帮助判定哪些其他信息（会话存储设计、安全策略等）与达成预期结果相关。

> [!warning] 易错点
> 把 objective 当 intent 会让对话发散（例如 agent 转而讨论 2FA、客服冻结账户）；把 idea 当 intent 又会让对话过早锁死在功能实现上。两者都无法为具体变更提供判据。

> [!question] 自测
> 「提升账户安全」与「恢复可能被接管的账户」差在哪里？为什么说 intent 不是 context 的全部？

##### 1.1.4 Intent articulation for AI（p11）

> [!note] 核心考点
> **[[意图表达]]（intent articulation）**：把意图显式化到人和 agent 都能据此行动的过程，将原始直觉、模糊想法、目标和未言明假设转化为足以指导交付的具体表述。传统「共享需求文档」的缺陷：表达负担全压在撰写者身上，而撰写者**不知道接收方缺什么**；指令式（instructional）交互不促成双方对话共建理解，这一模式又被带进了人→agent 交互。

**关键解析**：从「听天由命」到「结构化共建」的三级阶梯：

| 机制 | 做法 | 进步 | 仍存在的局限 |
|---|---|---|---|
| Ad hoc prompt / [[vibe coding]] | 直接下指令 | 快 | 对齐只依赖模型训练与意图的 **resonance（共振）**，是概率性的；「vibe 对了就走运，不对也看不到原因」；agent 无机会说出自己的假设 |
| [[计划模式]]（Plan mode） | 先让 agent 列出打算怎么做，再写代码 | 实现前就能审阅 agent 的解释，不必等执行完再评论，tones 更偏对话 | 初始计划本身质量仍是概率性的，且依赖初始提示词质量 |
| 让 agent 先访谈（interview） | 规划前先向人提问 | 能暴露人没想到的考虑 | 要提出**相关问题**，agent 仍需一个可围绕的初始意图种子 |

**访谈种子的实证对比**（密码重置例）：

| 给 agent 的初始输入 | 访谈走向 | 后果 |
|---|---|---|
| 只给功能、不给目的 | 邮箱服务商、密码规则、限流（rate limits） | 收窄到实现细节，漏掉「保护被接管账户」 |
| 只给目的「防止进一步滥用」 | 双因素认证、客服冻结账户等替代方案 | 发散超出本次要做的变更 |
| 种子意图「构建帮助用户恢复被盗账户的密码重置流程」 | 活跃会话失效、审计可疑活动、确认账户已安全 | 聚焦后果，对话收敛且有效 |

> [!warning] 易错点 / 难点
> 「让 agent 来问我」不能替代表达意图：访谈只能**逐步精炼**意图，不能**凭空产生**意图。临时机制（ad hoc）最多适用于原型与小型低复杂度应用；在数月数年、架构高度复杂的系统上不可行，必须转向人类早就用过的结构化对话模式。

> [!question] 自测
> 比较 vibe coding、Plan mode、agent interview 三者对「初始意图种子」的依赖程度；举例说明只给目的会让访谈怎样跑偏。

#### 1.2 Intent articulation before AI coding（p12）

> [!note] 核心考点
> 在 AI 编码出现之前，人类靠**结构化对话**完成意图表达：[[用户故事]]、[[验收标准]]、[[行为驱动开发]]（BDD）、[[测试驱动开发]]（TDD）。这些本质都是**面向人的[[上下文工程]]**——把完整图景组织好，让阅读者各取所需。信息**渐进揭示**的顺序是：使用角色（persona）→ 角色所处情境 → 需求 → 可验证的验收标准。

**关键解析**：Listing 1.1（PDF p13，印刷 p8）中 `So that` 子句承担最关键工作——它命名了 Why：

```gherkin
As an account holder
I want to reset my password
So that I can regain control of my account if I suspect it has been compromised
```

Listing 1.2（PDF p13）用 [[Gherkin]] 把意图收敛成 3 个可验证场景（含真实阈值 **30 分钟**）：

```gherkin
Scenario: Resetting a password revokes existing access
Given I am an account holder with one or more active sessions
And I have requested a password reset
When I successfully set a new password using the reset link
Then all existing sessions for my account are invalidated
And I must log in again on any device
Scenario: A reset link is valid only for a limited time
Given I have requested a password reset
When I open the reset link within 30 minutes
Then I am allowed to choose a new password
Scenario: An expired reset link cannot be used
Given I have requested a password reset
When I open the reset link after 30 minutes
Then the link is rejected
And I am prompted to request a new one
```

> [!info] 建议复习原书清单：第 13 页 - Listing 1.1 / Listing 1.2
> 核心结论：用户故事用 `So that` 显式承载目的，验收标准再把目的拆成可验证场景；密码重置意图最终落到「所有既有会话失效」与「重置链接 30 分钟有效」两条硬判据上，正是 1.1.1 中遗漏的那条被补了回来。

**BDD 与 TDD 的分工**：[[Gherkin]]（`https://cucumber.io/docs/gherkin/`）是纯文本语言，形式化了验收场景语法以建立业务与技术的共同理解；**价值不在语法本身，而在它结构的那场对话**，产出的场景是双方共同产物（shared artifacts），不是来回交接的文档。TDD 在另一层级做同样的事：先写单元测试，迫使一条系统规则在写实现前就显式、可验证。Listing 1.3（PDF p14，印刷 p9）：

```python
test "password reset invalidates all existing sessions for the user"
# Arrange
user = create_user_with_password("old-password")
session_1 = login(user, device="laptop")
session_2 = login(user, device="phone")
session_3 = login(user, device="tablet")
reset_token = request_password_reset(user.email)
# Act
complete_password_reset(reset_token, new_password="new-password")
# Assert
assert session_store.active_sessions_for(user.id) == []
```

> [!info] 建议复习原书清单：第 14 页 - Listing 1.3
> 核心结论：用 3 个设备会话（laptop / phone / tablet）与一条 `assert session_store.active_sessions_for(user.id) == []` 把「会话失效」变成实现前即可执行的判据；先写测试是在框定 What，再写代码才是解决 How。

| 面向人的实践 | 面向 AI 原生工程的对应 | 在 [[Spec-Driven Development]] 中的角色 |
|---|---|---|
| 用户故事 + 验收标准 | 显式目的 + 可验证判据 | 支撑 Discover 层的业务上下文与验收标准 |
| BDD / Gherkin 场景 | 共同产物、共享控制面 | 让规格可验证 |
| TDD 单元测试 | 实现前显式化具体规则 | 驱动内部实现细节 |
| 共同本质：面向人的上下文工程 | IDD：面向 agent 的上下文工程 | [[规格说明]]成为持久化意图产物与主控制面 |

> [!warning] 易错点 / 原文代码说明
> 1. 若把 BDD 退化为「产品团队交需求文档、开发者翻译成中文 Gherkin」，就退回原点还多一道翻译损耗，共享理解归零。
> 2. **事后补测试**是在一份没有可验证意图引导、可能已偏离目标的实现上固化错误行为，背离 TDD 本意。
> 3. Listing 1.3 是类 Python 的**示意测试代码**（首行 `test "..."` 非合法 Python 语法），用于表达测试意图，不可直接当作可运行脚本。

> [!question] 自测
> 1. 用户故事里哪一部分承担「命名 Why」的职责？验收标准中的 30 分钟约束排除了哪种失败？
> 2. 为什么「先写测试」与「事后补测试」在意图层面是两件事？

#### 1.3 How intent-driven development works（p15）

> [!note] 核心考点
> **[[上下文工程]]**：把正确信息以便于读者/agent 导航的形式组织好，使其能执行提示词。IDD 主要通过**人机结构化对话**构造有效上下文，随后让 agent 独立实现。相关硬概念：[[上下文窗口]]（模型单次交互可容纳的有界信息量；每条消息、每个读取的文件、每个工具输出都占空间）与 [[上下文压缩]]（compaction：窗口接近上限时，多数编码 agent 摘要对话并以摘要作为新会话起点）。

**关键解析**：不要等 compaction 发生才抢救关键约束——「第三条消息里提到的约束」若没在摘要中存活，agent 会继续当作它从未存在。正确做法是主动把重要信息抽取到**持久化意图产物**中，在后续会话按需加载。图 1.3 的三步工作流（正文 PDF p16、p18 解说）：

| 步骤 | 内容 | 关键机制 |
|---|---|---|
| Step 1 Discovery | 映射被接管账户用户的旅程：如何重置密码？是否展示其他设备上的活跃会话？什么能让用户确信账户已安全？ | 通过对话发现而非假设 |
| Step 2 捕获能力 | 把需构建的能力写成规格与测试等持久化意图产物，表达可验证意图（如「重置时会话失效」） | 决策不随 agent 会话消亡，支撑跨月/跨年的复杂工程 |
| Step 3 拼装上下文 | 补齐其余信息（现有代码、`session store` 数据库 schema 等），分层组织让 agent 渐进发现 | **有效上下文取决于信息结构而非体量**：改代码时给代码上下文，改数据库迁移时才给 schema |

> [!info] 建议复习原书图表：第 17 页 - 图 1.3（印刷 p12）
> 核心结论：上层结构化对话产出持久化意图产物，作为上下文种子再扩展为完整可执行上下文，从而让底层 agent 独立执行并验证；**让 agent 独立执行是 IDD 的核心目标**，避免人类持续手把手成为限速因素。

> [!warning] 易错点
> 把「整个代码库 + 安全策略」一次性灌进窗口，agent 还没写一行代码就吃满上下文；compaction 摘要会悄悄丢掉关键决策。原文 p18 末句 "so that it can move much faster.." 出现双句号，属排版笔误。

> [!question] 自测
> 1. compaction 为何会破坏长会话中的约束？IDD 的替代做法是什么？
> 2. 为什么说「有效上下文更多关乎信息结构而非体量」？结合 Step 3 的代码/schema 例子说明。

#### 1.4 Harnessing intent（p18）

> [!note] 核心考点
> **[[Harness]]** 定义（引自 LangChain 官方博客 2026 年文章 *The Anatomy of an Agent Harness*）：`agent = model + harness`，harness 包含 **tools、skills、system prompts** 等，即「除模型本身之外，让我们从模型的原始潜能中榨取有用工作的一切」。**[[Harnessing intent]]**（驾驭意图）= 图 1.3 中从模糊想法提炼出可用意图的那一段：通过结构化对话产出持久化意图产物，为上下文播种。

**关键解析**：帆船类比——帆与索具把风的原始潜能转成航行，风力机把同一阵风转成发电；不同 harness 把同一模型潜能转成不同类别的工作。

| 层级 | 代表 | 职责 |
|---|---|---|
| [[执行骨架]]（Execution Harness） | [[Claude Cowork]]（桌面知识工作 agent，面向 legal / financial / marketing）、[[Claude Code]]（面向程序员、构建软件系统） | 执行任务本身；同一模型配不同 harness 产出不同工作 |
| [[Intent Harness]]（意图骨架） | 位于执行骨架**之上**的一层 | 通过结构化对话精炼直觉与想法、生成持久化意图产物、塑造执行骨架的上下文，使其独立完成复杂职责（如交付完整 feature，而非单个函数） |

> [!info] 建议复习原书图表：第 20 页 - 图 1.4（印刷 p15）
> 核心结论：意图骨架位于执行骨架之上；原始潜能是人的想法与直觉，结构化对话把它们提炼为意图产物，再为执行骨架播种上下文，使执行与意图对齐。

**持久化与可再生成**：意图产物跨单个会话存活，甚至可能比实现本身更长寿；理论上只要上下文经由结构化对话构造得当，**实现可由该上下文重新生成**。**[[意图产物]]是主要控制面（primary control surface），实现/代码只是它的表达（expression）**。各工具与厂商打包方式不同：有的同时覆盖 intent + execution harness，有的只覆盖部分，需用图 1.4 的心智模型判断能力栈是否完整。

> [!warning] 易错点
> 混淆两层：给 agent 加更多工具、更强编排（执行骨架升级）≠ 拥有意图骨架。缺了上层意图表达，执行层越高效，只会越快产出不对齐的代码；采购/选型时也要核对是否两层都齐备。

> [!question] 自测
> 按 LangChain 的定义，harness 与 model 的边界是什么？为什么「意图产物是主要控制面，代码是它的表达」？

##### 1.4.1 Intent articulation mechanisms（p21）

> [!note] 核心考点
> 意图骨架的核心是**组织并捕获人机结构化对话**的技术，按「对话何时发生、意图以何种形态治理执行」分为两大机制：[[Spec-Driven Development]]（意图作为**目标**）与 [[自主迭代工作流]]（意图作为**治理者**）。

**机制一：意图作为目标 —— SDD 的三层对话**

| 层 | 英文 | 锚定内容 |
|---|---|---|
| What | Discover | 业务上下文与验收标准 |
| How | Design | 技术方案与架构约束 |
| Tasks | — | agent 可直接执行的执行计划 |

每层都与人对话、一次聚焦一个方面，保持对话锚定、相连、连贯；**只有人机达成对齐后才开始实现**。

> [!info] 建议复习原书图表：第 22 页 - 图 1.5（印刷 p17）
> 核心结论：SDD 在 discovery、design、tasking 三阶段分别做聚焦对话，产出持久化规格文件，对齐后才进入实现；这些规格同时成为下一个 feature 的基础信息。

**SDD 的技术优势**：各阶段对话可在**不同会话**、各自全新上下文窗口中进行，从机制上规避上下文窗口与 compaction 限制；还能**混搭模型**（mix and match models），发挥各模型在不同阶段的长处，并让模型相互对照（pit them against each other）以取得更均衡的结果。

**机制二：意图作为治理者 —— 自主迭代工作流 / [[Ralph Loop]]**
与 SDD「执行前完成全部对话」不同，这里先定义**什么算成功**作为治理约束，然后由 agent 通过迭代继续与自己对话。[[Ralph Loops]]（`https://ghuntley.com/ralph/`）普及了这一模式：本质是 `while` 循环，重复执行同一提示词，直到目标达成或最大尝试次数耗尽；每次未满足约束的迭代都把**该次学习（learning input）**写回上下文。

```text
// 按原文描述重构的概念伪代码，非书中原代码
while not goal_reached(promise) and attempts < max_attempts:
    implementation, learning = agent.execute(prompt, context)
    context = context + learning
    attempts += 1
```

> [!info] 建议复习原书图表：第 23 页 - 图 1.6（印刷 p18）
> 核心结论：意图体现在治理判据（此处为 `promise`）中，初始上下文只负责播种，其余上下文由 agent 在迭代中自我更新；每个执行周期同时产出实现与该次尝试的学习，逐步收敛而无需人事先写清「怎么做」。

收敛时累积的学习本身形成一种「规格」——这类产物**无法事先写出**，因为唯有通过执行才能把它浮现出来。

**Specs vs Loops 选型对照**

| 维度 | [[规格说明]]（SDD） | [[治理约束]]（Loops） |
|---|---|---|
| 意图角色 | 目标（target），直接指导实现 | 治理者（governor），约束收敛方向 |
| 对话时机 | 全部发生在执行之前 | 先给初始上下文与判据，执行中持续迭代 |
| 适用问题形态 | **通往结果的路径可预先清晰表达** | 意图可写成约束，但**满足约束的路径只能靠执行发现** |
| 产物形态 | 规格文件（一层层写就） | 实现 + 逐轮学习累积出「事后规格」 |

> [!note] 原文判据（PDF p24 NOTE）
> 选择时只问一句：**通往结果的路径能否预先说清？** 能 → spec；只有执行后才可见 → loop。二者**并不互斥**，常组合使用：spec 框定整体工作，loop 处理抵抗预先表达的部分；它们共同构成 [[Intent Harness]] 的主要积木。

> [!warning] 易错点 / 原文疑似笔误
> 1. 不要把 loop 当成「不写规格」的借口：没有可验证的治理约束，循环无从判定收敛，只会空耗尝试次数。
> 2. 原文 p23 与图 1.6 图注出现 `autonomous interaction workflows`，而全节标题及前后多处写作 `autonomous iteration workflows`，**疑似笔误**，按上下文应统一理解为「自主迭代工作流」。

> [!question] 自测
> 1. SDD 三层对话各锚定什么？为什么分会话进行能缓解上下文压缩？
> 2. Ralph Loop 为什么能产生「事先写不出来的规格」？给出一条你自己的选型判据。

#### 1.5 Intent articulation is the new bottleneck（p24）

> [!note] 核心考点
> 人类中心工作流之所以能容忍意图表达不佳带来的不对齐与返工，是因为**人类交付实现的速度足够慢，审查者有喘息空间**。当 coding agent 进入而工作流仍是人类中心时，每个意图表达糟糕的任务都会触发一连串不对齐结果；持续不断的不良实现引发问题与修正的连锁循环（review-and-rework storm），消耗所有参与者。

**关键解析**：瓶颈并未随 agent 引入而消失，而是**向上游转移**到意图表达；决定产能上限的不再是生成速度，而是「说清要什么」与「据此审查」的能力。

> [!warning] 易错点
> 把「agent 产出变快」当作「交付变快」；在意图表达未修好时堆更多 agent 或加审查环节，只会按比例放大返工风暴。

> [!question] 自测
> 为什么同样程度的意图含糊，在人类中心工作流中「可容忍」，在 agent 参与后却会演变成风暴？

##### 1.5.1 No mental model of the code（p24）

> [!note] 核心考点
> **[[心智模型]]（mental model of the application）**：亲手写代码时自然建立的理解——每个功能在哪、session 如何处理、token 表为何如此设计、改认证会破坏什么。修复问题又反过来精炼该理解；这种共享理解能**弥补文档不全与代码组织糟糕**，也是「熟悉代码库的资深工程师」区别于「新人」的关键（哪怕新人本身经验更丰富）。

**关键解析**：工作从写代码转为审查代码后陷入两难：

| 审查策略 | 直接后果 | 长期后果 |
|---|---|---|
| 彻底审查 | 人成为瓶颈：agent 生成代码快于人吸收代码 | 交付被审查限流，只提高了代码生成速度，交付价值未必提升 |
| 浅审或不审 | 不形成心智模型 | 用修复 agent 引入的缺陷来付费；每次改动更依赖 agent，在自己代码库里像新人 |

> [!note] 关键结论
> **责任不对等**：代码由 agent 生成，但**为代码负责的是人**。对无法解释的方案承担问责既令人沮丧又危险。这正是「缺失的心智模型把审查变成瓶颈」的机制；破局点是**向上游修意图表达这一根因**，而非在审查端加码。

> [!warning] 易错点
> 用「agent 每天生成多少行代码」衡量产能；没有心智模型时，行数增长与可维护交付之间可能毫无关系。

> [!question] 自测
> 解释「彻底审查」与「浅审查」为何都会让人越来越像自己代码库的新人；两难的根因在哪一层？

##### 1.5.2 Fix intent articulation, not the implementation（p25）

> [!note] 核心考点
> **「加更多 agent」不是解法**：审查 agent 若拿到与编码 agent 相同的提示词，同样没有原始意图信息，也**会漏掉会话失效**；至少人类审查者还把缺失的意图装在脑子里，才可能识别这个缺口。真正要修的是**不完整的意图表达**。

**关键解析**：成本结构反转带来工作习惯反转：

| 维度 | 人类中心工作流 | Agent 中心工作流 |
|---|---|---|
| 时间分配 | 大部分时间花在写代码上 | 省下的写代码时间可投入**弄清 agent 为何漏掉会话失效** |
| 对偏差的自然反应 | patch it → ship it → 修根因另择日 | 改进人机对话与意图产物（规格、验收测试）→ 从更清晰意图**重新生成实现** |
| 收益范围 | 修好单个实现（spot-fix） | 防止**同一类缺口**在未来所有 feature 中复发 |

**[[再生优于补丁]]的机制**：agent 修补一份有缺陷实现时，必须同时兼顾「从不完整意图生成出来的既有代码」与「为纠偏而修订的新提示词」，上下文负担变重，还要调和相互冲突的指导源；丢弃错误实现、按修正后意图重新生成，则让 agent 只面对**单一清晰的事实来源**。

> [!note] 原文 NOTE（PDF p25，印刷 p20）
> 保留错误实现、靠打补丁修补，是「代码生产昂贵」时代遗留的习惯；在 agent 中心工作流中，从修正后的意图再生通常比修缺陷实现更便宜。这也挑战了人们对「删代码」的深层抗拒。

> [!warning] 易错点 / 原文疑似笔误
> 1. 在旧习惯下「留着代码改一改」看似稳妥，实际把产生偏差的同一套错误假设带进了新实现。
> 2. 原文 p25 出现 "as writing code most of our time"，句子残缺不通，按上下文应表达「我们大部分时间都在写代码」，此处照实标注，不代原文改写。

> [!question] 自测
> 为什么审查 agent 也会漏掉会话失效？列出「删除错误实现并再生」比「打补丁」更省的两点理由。

#### 1.6 When not to use Intent-Driven Development（p26）

> [!note] 核心考点
> **适用边界**：IDD 不像 [[vibe coding]] 那样随时间产生疲劳，其优势反而随项目演进愈发明显；代价是**每个新 feature、bug 修复、改进都要投入时间**做意图表达。[[vibe coding]] 本身并非糟糕方法，只是不适合长期构建与维护软件。

| 场景 | 推荐 | 理由 |
|---|---|---|
| 紧急需求：给早期投资人演示的原型、探测技术观感的概念验证（PoC） | [[vibe coding]] 可能更合适 | 短生命周期，不需要跨会话持久化意图 |
| 长期演进、需要持续修缺陷与加能力的产品 | IDD | 避免疲劳与不对齐累积，优势随时间放大 |

**关键解析（文化维度）**：IDD 核心是**利益相关方之间的协作**，是一种组织能力（organizational capability），而非「装上就能用」的技术实践。只在个人层面采用会浪费大量价值；经历过企业 Scrum 推行的人会认出同一模式：把 SDD 仅当作开发者工具计划推进、缺乏文化对齐，会引发 **[[Specfall]]**——对应 **[[Scrumerfall]]**（团队只采纳 Scrum 术语与仪式，未内化底层思维）。Specfall 中，规格沦为「要产出并流转的文档」，而不是共同表达意图的**控制面**。

> [!warning] 易错点
> 把 SDD 当成「多写一份文档」的工具运动 = Specfall；反过来，把临时 vibe coding 用于长期产品维护，也会随会话遗忘与缺陷累积失控。

> [!question] 自测
> 给出一个适合 vibe coding 的具体场景，并解释 Specfall 与 Scrumerfall 的类比关系。

#### 1.7 What do you need for the rest of this book（p26）

> [!note] 核心考点
> 练习以通用开发工具设计、可复现，不绑定特定工具/OS/企业环境：

| 类别 | 具体要求 | 用途 / 备注 |
|---|---|---|
| Agentic coding tool | [[Claude Code]]、[[OpenCode]]、[[Codex CLI]]、[[Cursor]] 或同类 | 需厂商订阅或直接 API 访问；支持多模型时便于对比输出与推理可变性；练习依赖特定 agent 行为时书中注明所用工具及迁移方式 |
| 版本控制 | 可用的 `Git` + 免费 `GitHub` 账号 | 起始文件托管在 GitHub，本地 clone、完成练习，有时 push 到 fork 与参考实现对比 |
| 命令行 | 能运行命令、导航目录、阅读终端输出 | 许多工作流基于 CLI |
| 编辑器 | `VS Code` 等 | 读 diff、浏览仓库、修订 Markdown |
| 语言运行时 / SDD 工具 | **无需预装** | 各章自列要求，尽可能提供容器化选项避免复杂本地配置 |

**关键解析**：最低起点极低——**不需要已经在实践 SDD**；只要在工作任何环节使用 AI coding agent，就具备继续阅读的条件。

> [!tip] 复习建议
> 把「工具清单」当作环境核对表而非采购清单；先备齐 `Git` + `GitHub` + CLI + 任一 agentic coding tool，其余按章节需要再装。

> [!warning] 易错点
> 不要误以为必须先选定某款 SDD 工具或特定操作系统才能开始；但也别忽略 Git/CLI 基本操作，否则练习无法复现。

> [!question] 自测
> 书中哪些工具是「必须预先具备」的，哪些是「各章按需、且尽量容器化」的？

#### 1.8 Summary（p27）

> [!abstract] 全章六条闭环（PDF p27，印刷 p22）
> 1. **Intent** = 针对特定变更的**目的的可执行表达**，把更宽的 Why 具体化到足以指导实现、验证与下游设计决策。
> 2. **[[意图表达]]**把原始直觉转为可用工程上下文；[[用户故事]]、[[验收标准]]、[[行为驱动开发]]、[[测试驱动开发]]早已通过结构化对话浮现意图，[[Intent-Driven Development]] 在此基础上面向 AI 原生开发。
> 3. IDD 用结构化人机对话**引出、精炼并保存**意图，目标是让持久化产物跨越单次对话、单个模型与单次编码会话。
> 4. Coding agents 是[[执行骨架]]；[[Intent Harness]] 位于其上，提供结构化上下文以支撑更独立、更对齐的执行。
> 5. [[Spec-Driven Development]] 与 [[自主迭代工作流]]互补：前者以[[规格说明]]承载意图，后者以[[治理约束]]引导重复执行、学习与收敛。
> 6. 代码生成变快把瓶颈从写代码推到意图表达；弱表达导致审查与返工风暴，而规格等持久化意图产物帮助人定义上下文、编码专业知识、验证结果，为 **software factories（软件工厂）** 奠基。

| 全章关键链路 | 对应条目 |
|---|---|
| 直觉 → 目的 → 意图 → 上下文种子/过滤器 | 1.1.2 / 1.1.3 / 图 1.2 |
| 需求缺口 → 解释鸿沟 → 结构化对话（故事/BDD/TDD） | 1.1.1 / 1.1.4 / 1.2 |
| 窗口与压缩 → 持久化产物 → 分层上下文 → 独立执行 | 1.3 / 图 1.3 |
| 执行骨架 + 意图骨架 → SDD / Loops | 1.4 / 1.4.1 / 图 1.4–1.6 |
| 心智模型缺失 → 审查瓶颈 → 修上游意图、删除重生 | 1.5 / 1.5.1 / 1.5.2 |
| 适用边界与 Specfall | 1.6 / 1.7 |

> [!warning] 易错点
> 不要把 1.8 当成可跳过的「结尾复述」：六条分别对应 1.1–1.5 的因果链（意图定义 → 表达 → 工程上下文 → 双层骨架 → 瓶颈转移），尤其别把 `software factories（软件工厂）` 误读为「堆更多 agent 自动写代码」——原文落脚点是**用持久化意图产物定义上下文、编码专业知识并验证结果**。

> [!question] 综合自测（合上笔记能答出才算过关）
> 1. 用密码重置例串起「需求 → 意图 → 验收标准 → 单元测试 → 会话失效」的完整链条。
> 2. 上下文压缩为什么会丢失关键约束？IDD 用哪一步、什么产物解决？
> 3. 画出（口述）Intent Harness 与 Execution Harness 的上下层关系，并说明各自输入输出。
> 4. 面对一个「路径只能靠执行发现」的任务，选 spec 还是 loop？为什么？
> 5. 为什么从修正后的意图重新生成，通常优于给错误实现打补丁？
> 6. 什么是 Specfall？它与只在个人层面推行 SDD 有何关系？

### Chapter 2: Writing Your First Specification（p28）

> [!abstract] 本章主线
> SDD 的核心哲学是**在写实现之前先建立人与 AI 的意图对齐**：用 [[规格说明书]] 作为对话媒介与**持久化工件**，把 [[意图对齐]] 固化为可评审、可复用、可验证的上下文；再由 [[执行承载层]] 依据它生成代码。
> 全章三段推进：① 定义「规格」与好规格的四条特征（2.1）→ ② 拆解 SDD 的 What / How / Tasks 工作流及其结构价值（2.2）→ ③ 用同一个 [[URL短链器]] 分别以 [[Vibe Coding]] 与 SDD 各做一遍，暴露 [[上下文债]]，最后澄清 SDD 的四个常见误区（2.3–2.5）。

> [!tip] 复习定位
> 本章是全书 SDD 操作总纲，**实操密度最高**：需背熟 Discover/Design/Task 三段式、OpenSpec 的 `init → Propose → Apply → Archive` 命令链与 `openspec/changes/<name>/{proposal.md,specs/,design.md,tasks.md}` 目录结构，以及「6 位纯字母 slug → 7 位大小写混合字母数字 + 同一长 URL 恒定 slug → 90 天过期」这条贯穿全章的纠偏线索。
> 页码换算：MEAP 印刷页码 = PDF 页码 − 5（如 p28 对应印刷页 23）。

---

#### 2.1 What is a specification（p29）

**核心考点 / 知识点**

- 前置定义：[[意图]] = 针对某次具体变更的「目的之可执行表达」；[[规范驱动开发]]（SDD）通过规格促成对话、提供持久上下文，建立人与 AI 的 [[意图对齐]]。
- 本书定义：**规格（specification）是结构化、持久的工件（[[持久化工件]]），通过使意图显式化来「操作化意图」（operationalized intent），建立人与 AI 的共享理解，并作为生成对齐实现的良好工程化上下文。**

| 规格必须做到的三件事 | 具体内容 |
|---|---|
| 促成意图表达（Facilitate intent articulation） | 编写过程本身应通过人与 AI 的对话**引出**意图，而非单方面记录结论 |
| 确立实现约束与边界 | 架构考量、技术期望、必须遵守的标准，限定方案空间 |
| 定义结果验证（[[可验证性]]） | 明确人和 Agent 如何判断产出是否与意图对齐 |

- **Artifact（工件）** 在本书中的严格含义：人与 Agent 都能**阅读、评审、版本化、复用**的工作产物，通常是文件；规格、设计说明（design notes）、任务清单、测试皆属之。有些工件是临时的，但 SDD 中规格**必须是持久的**。
- **必要条件 ≠ 充分条件**：持久性只是规格的必要条件。把一句 prompt 存成文件让 Agent 读、或把与 Agent 讨论的计划/任务清单写入文件，**本身都不构成规格**。分界线在于：这是为「当下这一次实现」服务的战术上下文，还是能作为「未来多次变更的可复用指引」保存意图的战略上下文。

> [!note] 关键结论
> 判断一个文件是不是 SDD 规格，看它是否同时具备**结构化层级 + 约束边界 + 可验证的验收口径 + 跨会话可复用性**，而不是看它是不是 markdown 或是不是被存进了磁盘。

> [!warning] 易错点
> 「写进文件的 prompt = 规格」是最常见的误判。它只是把一次性指令落盘，既无信息层级也无优先级，下一次变更时反而会污染上下文窗口。持久性「必要但不充分」这一限定必须在复习时同时记住。

> [!question] 自测
> 1. 书中对 artifact 的定义包含哪四个可执行动作？
> 2. 为什么「把对话生成的计划写入 tasks 文件」仍不算规格？用「必要/充分条件」表述。

---

##### 2.1.1 Tactical vs strategic context engineering（p30）

**核心考点 / 知识点**

| 维度 | 战术上下文工程（[[战术上下文工程]]） | 战略上下文工程（[[战略上下文工程]]） |
|---|---|---|
| 典型载体 | prompt、plan、task list | SDD 规格（[[规格说明书]]） |
| 目标跨度 | 帮助 Agent 完成**单次迭代**的实现；perishable（易失效） | 短期与长期效用**同等重要**，服务当前实现并指导后续变更 |
| 信息组织 | 层级与结构很少甚至没有；只是累积「我们曾问过什么」 | 有明确信息层级与组织结构，是理解应用行为的主参考 |
| 上下文窗口影响 | 大量无优先级文件塞满窗口：缺**优先级、重要性、时效性、相关性**；Agent 还需反读实现代码补缺口，进一步吃掉窗口与 token 预算 | 可按节**选择性**加载相关细节；规格充当信息导航图，Agent 不必深挖代码反推行为，token 用量保持最优 |
| 书的类比 | 让新入职成员靠翻 Slack 聊天记录来自行摸清任务 | 结构化参考文档 / 导航索引 |

- 关键判词（原文核心论断）：**在上下文工程中，信息的结构比体量更重要**（structure matters more than volume）。
- 战术堆积的失效机制：文件数量越多 → 加载时挤占最有用的上下文窗口位置（"most useful part of the context window"）→ Agent 迷失方向 → 还要花 token 读代码填补文件缺失细节 → 纠偏成本滚雪球。

> [!note] 关键解析
> 规格之所以省 token，不是因为「写得短」，而是因为**可定位**：结构化到「更新某功能时只喂对应小节」的程度，把上下文窗口预算留给真正的实现与校验。

> [!warning] 易错点与难点
> 1. 别把「保存历史 prompt/plan 文件」当作知识库建设——聊天记录里确实有大量有用信息，但它们属于「当时有用」，既无优先级也互相矛盾。
> 2. 即使上下文窗口无限大，无优先级地持续累积决策也只会制造**相互冲突的决策**，使 Agent 更混乱；扩大窗口只能推迟问题，不能消除问题（与 2.3.1 的 [[Dumb Zone]] 呼应）。

> [!question] 自测
> 1. 用一句话复述「Slack 聊天记录」类比想说明什么？
> 2. 战略规格是通过哪两个机制降低 token 消耗的？

---

##### 2.1.2 Characteristics of a good specification（p30）

**核心考点 / 知识点**

- 格式与粒度因工具/领域而异，不存在唯一模板：

| 维度 | 书中列举的变化 |
|---|---|
| 结构形式 | 需求文档（requirement documents）或用户故事（user stories） |
| 细节粒度 | 纯文本描述 + 验收标准 → API 契约、示例，甚至在规格内嵌代码块 |
| 复杂度基准 | 简单的个人资料站点看似「过度」的细节，对银行、国防等任务关键型核心服务可能只是最低限度 |

- **好规格的四条特征**（无论格式与粒度都必须满足）：

| 特征 | 判定标准与做法 |
|---|---|
| **对话而非文档**（Dialogue, not documentation） | [[用户故事]] 与 [[验收标准]] 是用来**驱动对话**的，不是产品经理下发给开发者的轻量需求文档；人带目的与意图，Agent 提澄清问题、给方案、标出歧义，规格只**记录对话中已达成的决定**，因此可被评审、质疑、修订 |
| **准确而非冗长**（Accurate, not excessive） | 信息量恰好让 Agent 无需用自身假设填补关键缺口；多一分即开销。用 user story + acceptance criteria 等固定格式约束对话，聚焦角色、关切与功能价值，天然给出层级并防止过度膨胀 |
| **人类可评审**（Human reviewable） | 规格是 SDD 的主[[控制面]]，必须被人类充分评审；「大到读不完 / 读到疲劳」是坏味道，说明一次咬下了过大的特性或过度规格化。SDD 一次只规格**一个 feature / capability**，增量构建应用；副作用是不挤占模型上下文，给执行留空间 |
| **可验证**（Verifiable） | Agent 必须知道何时算「做完」。成功标准写不精确，就会得到**假阳性（false positives）**解；无法靠指令控制 Agent 如何理解意图，但可以通过让意图可验证来约束它 |

- **Listing 2.1 / 2.2 弱断言 vs 强断言**（原文伪代码原样保留）：

```text
test "filters active users"
# Arrange
users = [
{ name: "John", status: "active" },
{ name: "Jane", status: "inactive" },
{ name: "Chen", status: "active" }
]
# Act
result = filterByStatus(users, "active")
# Assert
assert result is not empty
```

```text
assert result exactly contains [
{ name: "John", status: "active" },
{ name: "Chen", status: "active" }
]
```

- 关键解析：`assert result is not empty` 在「函数返回全部用户」「忽略请求的 status」「结果混入 inactive 用户」三种错误实现下**全部通过**，不能给 Agent 任何有效反馈；`exactly contains` 精确点名 John 与 Chen，才把「按 status 过滤」的意图转成可判定条件。规格与测试同构：弱验收标准 ≈ 弱断言。

> [!info] 建议复习原书图表：第 32 页 - Listing 2.1（弱断言单元测试）与 Listing 2.2（强断言）
> 核心结论：验收条件必须**精确枚举预期结果**而非只断言「非空」，否则 Agent 会得到假阳性反馈并沿错误实现继续推进。

> [!warning] 易错点
> 1. 由 Agent 根据**一行 prompt** 生成、且**从未被人类评审**的 spec，只是「又一堆给 Agent 读的文本」——意图从未被真正浮现出来，不算编码了意图。
> 2. 不要一次性规格整个应用；规格过大导致人无法评审，等于直接废掉 SDD 的控制面。

> [!question] 自测
> 1. 好规格的四条特征分别是什么？「读到疲劳」对应哪一条的告警信号？
> 2. 为什么 `assert result is not empty` 会让 Agent 的过滤实现通过错误答案？

---

#### 2.2 How does SDD work（p33）

**核心考点 / 知识点**

- 两层架构心智模型（原文核心分层，[[意图承载层]] / [[执行承载层]]）：

| 层 | 职责 | 组成 |
|---|---|---|
| **Intent Harness（[[意图承载层]]）** | 通过人与 AI 的对话**表达并引出意图**；SDD 就住在这一层，通过规格编写把意图操作化 | 规格编写、对话、规格工件 |
| **Execution Harness（[[执行承载层]]）** | 在意图塑形的上下文上**采取行动**，产出并验证实现 | 模型（model）+ 工具（tools）+ 脚手架（scaffolding）+ 编码 Agent |

- 规格的双重身份：
  1. **即时用途**：在执行承载层中作为 Agent 全程瞄准的目标，图中标为 **"Intent as Target"**（[[可执行意图]]）。
  2. **长期用途**：实现完成后并入已有规格库，成为**下一次规格编写的持久上下文**，让新规格站在既有行为之上而非从白纸开始。
- 规格库的组织与经济学：随着规格积累，可用 wiki 或其他**可导航结构**组织，方便人和 Agent 检索相关上下文并降低 token 用量；**机制不重要，重要的是新想法转规格时旧规格能提供有用上下文**。规格内含已投入人类精力与 token 的「[[计算智能]]（computed intelligence）」，其价值在**减少未来特性所需的上下文重建**时持续兑现。

> [!info] 建议复习原书图表：第 34 页 - Figure 2.1（SDD 作为意图承载层一部分的心智模型）
> 核心结论：SDD 位于 Intent Harness，把对话引出的意图**操作化为规格**，规格既向下给 Execution Harness 提供上下文，又横向沉淀为下一轮规格编写的 durable context，形成「意图→规格→实现→更多规格」闭环。

> [!warning] 易错点
> 把规格只当成「这一次让 Agent 写代码用的输入」会浪费其最大 ROI；忽略「Intent as Target」之外的**持久上下文**属性，就退化回战术上下文工程。

> [!question] 自测
> 1. Intent Harness 与 Execution Harness 各自包含什么，SDD 属于哪一层？
> 2. 为什么说规格包含「已经付过钱的 computed intelligence」？

---

##### 2.2.1 Spec-driven development workflow（p35）

**核心考点 / 知识点**

- 与 [[Vibe Coding]] 的「想法 → 指令（prompt）→ 代码」一步式不同，SDD 在**实现前**把规格编写拆成三个聚焦对话阶段，每阶段产出各自类型的 [[意图工件]]：

| 阶段 | 关注层级 | 核心提问 | 产出工件 |
|---|---|---|---|
| **Discover（[[Discover阶段]]）** | **What**（做什么） | 给谁用？解决什么问题？为什么是现在？成功长什么样？ | 规格中记录 purpose、scope、[[验收标准]] 的部分（业务上下文）；此阶段**只谈业务**，不谈技术与执行 |
| **Design（[[Design阶段]]）** | **How**（怎么做） | 如何映射到现有架构？影响哪些组件？集成点在哪？安全/性能/合规约束是什么？ | 规格中记录技术方案与关键决策的部分（技术上下文），以上一步的业务上下文为输入 |
| **Task（[[Task阶段]]）** | 执行拆解 | 如何把工作拆成 Agent 可执行的单元？每个任务的完成定义（definition of done）如何回扣 What 的验收标准与 How 的方案？ | 详细任务清单 / checklist（执行工件） |

- 只有三层齐备后才开始实现：Agent 读规格生成代码（[[自主执行阶段]]）。
- 三阶段的关注点分离效果：vibe coding 把业务、技术、执行、验证混在同一段对话里；SDD 让每种关切在工作流中有明确位置。
- **不是瀑布**：SDD 逐特性（incrementally）规格，而非一次性定义整个应用；规格在实现过程中**可迭代、可回溯修订**，而非写完即冻结。
- 工具差异示例：Discover 的产出格式可随工具/习惯变化——**Kiro**（https://kiro.dev/，AI 驱动代码编辑器，先生成结构化技术需求与架构再写代码）默认使用 **EARS**（Easy Approach to Requirements Syntax，[[EARS]]）格式，而非固定的 purpose/scope/acceptance criteria。

> [!info] 建议复习原书图表：第 36 页 - Figure 2.2（SDD 工作流总览，含泳道工件）
> 核心结论：顶部依次是 Discover → Design → Task 三段聚焦对话，左侧泳道产出 business / technical / execution 三类工件，右侧由任务清单驱动 Agent 自主执行生成代码；关注点分离是让对齐可复用的结构原因。

> [!info] 建议复习原书图表：第 37 页 - Figure 2.3（Discover 阶段）、第 38 页 - Figure 2.4（Design 阶段）、第 39 页 - Figure 2.5（Task 阶段）
> 核心结论：三张图逐级展示「规格促成并记录对话」——Discover 只固化业务上下文，Design 在业务输入上做架构决策，Task 同时消费业务与技术上下文生成检查清单；Task 阶段的评审重点是**完整性、执行顺序与检查点、基于依赖分析的可并行性**。

> [!warning] 易错点
> 1. 三阶段顺序 ≠ [[瀑布模型]]；"实现开始前完成三段"约束的是**单个特性的规格完备度**，不是全项目一次性冻结。
> 2. Task 阶段评审不能只看「任务列全了没」，还要检查**执行顺序/检查点**与**并行化机会**（依赖分析）。

> [!question] 自测
> 1. Discover / Design / Task 各自对应的层级与产出工件是什么？
> 2. Kiro 默认用哪种需求语法？Task 阶段评审的三项重点是什么？

---

##### 2.2.2 Why the structure matters（p39）

**核心考点 / 知识点**

- 四层结构收益（What / How / Tasks + 阶段落盘）：

| 收益 | 机制 |
|---|---|
| 不依赖会话 | 每阶段把结果**外化到持久工件**，后续阶段以工件而非「 producing 它的那个 Agent 会话」为起点 |
| 抗 compaction 丢失 | 主动把决策持久化，而不是赌 Agent 的上下文压缩会保留重要决策 |
| 可独立治理 | 每个工件可**单独版本控制、评审、纠错**（[[git提交断点]] 粒度更细） |
| 可控粒度 | 自己决定每段对话的颗粒度，无需依赖超长上下文窗口或祈祷压缩不丢事 |

- **分离 What 与 How**（本节核心论点）：

| 类别 | 内容 | 演化速度 |
|---|---|---|
| **What（业务上下文工件）** | 用户故事、验收标准 | 相对稳定 |
| **How（技术上下文工件）** | 技术栈、仓库布局（repository layout）、组件边界、部署形态（deployment shape）等系统组织决策 | 变化更快 |

- **单仓单体 → 多仓分布式的具体案例**（Figure 2.6）：起点是单仓单体，只有 1 个 Business Context + 1 个 Technical Architecture；拆分后 What **基本不变**（同一用户、同一问题、同一验收标准），What 保持「一个」，而单体 How 裂成「多个 How」，此前积累的业务上下文不丢，反而**主动指导重构**——告诉团队每个新组件必须继续交付什么。
- **归属判定的边界题**：「加缓存」表面是 How（纯技术改动），但如果意图是「支撑更高的每秒请求数（RPS）」，该属性属于 **What**，因为即使抛弃「用缓存」这一实现细节，它仍须留存。

> [!info] 建议复习原书图表：第 40 页 - Figure 2.6（What 与 How 的分离）
> 核心结论：同一份 What 工件与两份截然不同的 How（单仓单体 vs 多仓分布式）组合，会产生两份完全不同的实现，而业务上下文无需重写；正是这种非对称演化速度让规格可长期保值。

> [!warning] 易错点
> 判定「算 What 还是 How」不能按「听起来是不是技术词」，而要问：**换掉实现方案后，这条属性是否仍必须成立**？RPS 属 What，缓存选型属 How。若把二者缠进同一工件，架构演进就得从零重写规格。

> [!question] 自测
> 1. 每阶段外化到持久工件带来哪四条工程收益？
> 2. 单体拆成多仓服务时，为什么 What 基本不变、How 一分为多？「加缓存」在哪种意图下属于 What？

---

#### 2.3 Need for spec-driven development（p41）

**核心考点 / 知识点**

- 反方质疑：一行 prompt 几分钟就能出可用功能，为何要三段对话 + 评审一堆 AI 起草的文件？
- 作者的两条反驳：
  1. **模型更强 ≠ 不需要意图表达**：意图不完整时，更强的模型只能做出**更好的猜测（better guesses）**；合理，但仍是猜测。
  2. **成本维度**：token 消耗、上下文窗口管理、反复纠偏都是真金白银；若大部分交互在纠正误解，等于「为能力付钱，却拿它来收拾方向不明的烂摊子」。
- SDD 的 ROI 来源：规格作为**持久上下文**的复用价值——不只服务当前编码会话，下一次特性开发无需从零重建整个叙事（呼应 Figure 2.1）。
- 实验设计：**同一个小型 [[URL短链器]] 做两遍**。第一遍 [[Vibe Coding]]（2.3.1），第二遍 SDD（2.4）。配套代码仓库：
  - Vibe 版：https://github.com/intent-driven-dev/vibey-url-shortener —— commit 历史对应演练推进，**每条 commit message 都附上该轮生成代码所用的 prompt**；你的结果可能完全不同，仅作一个样本分析。
  - SDD 版：https://github.com/intent-driven-dev/spec-driven-url-shortener（见 2.4）。

> [!note] 复习锚点
> 本节的论点是「先体会替代方案的成本，SDD 的价值才落地」。后文 2.3.1–2.3.4 全部是**同一项目的可复现故障链**，复习时把「6 位字母 slug / 内存存储 / 同 URL 不同 slug → 7 位混合 / 90 天过期 / 新会话失忆」串成一条因果线。

> [!warning] 易错点
> 不要把「模型会越来越强」当作省掉规格编写的理由：更强的模型降低的是单次猜测的错误率，不消除「没有持久意图记录导致跨会话重建上下文」的结构性成本。

> [!question] 自测
> 1. 作者如何从「模型能力」与「成本」两个角度反驳「SDD 太重」？
> 2. 配套仓库的 commit message 有什么特殊设计，用途是什么？

---

##### 2.3.1 Vibe coding software development lifecycle（p42）

**核心考点 / 知识点**

**① 演练环境与工具配置**（p42）

| 项 | 书中选择 | 可替换 |
|---|---|---|
| 编码 Agent | Codex CLI（https://developers.openai.com/codex/cli） | Claude Code、Gemini CLI、OpenCode；概念适用于所有编码 Agent |
| 文件浏览 | Visual Studio Code（https://code.visualstudio.com/） | 任意编辑器 |
| 版本控制 | `git` 在逻辑节点提交 | — |
| 语言 / 栈 | JavaScript + Node.js（npm） | Python、Go 等，改 prompt 即可 |
| Shell | Linux shell 启动 Codex CLI | 操作系统影响不大（指令多为文本、由 Agent 执行） |
| 模型档位 | **刻意选更小、更快、更省的模型**，如写作时的 `gpt-5.4-mini` 或同等模型，reasoning 设为 medium/default | 不需要最贵的前沿模型 |

- 作者给出的判据：**「好的上下文工程的真正度量，是即便用较小模型也能抽出好结果」**。为公平对照，2.4 的 SDD 演练仍用同一 Agent 与同一模型。

**② 单条 prompt 从想法到实现**（p43）

> [!info] 建议复习原书图表：第 43 页 - Figure 2.7（Vibe Coding 心智模型）
> 核心结论：因指令未做深度意图表达，Agent 对意图的解读依赖「我们的整体理解」与「模型训练」之间的**共振（resonance）**，对齐程度**最多取决于 Vibe（"alignment at best depends on the vibe"）**，偏差只能靠后续指令纠偏。

初始 prompt（原样保留）：

```text
Build me a URL shortener. Users can paste a long URL and get a short URL that
redirects to the original. Show the user the short URL they just created. It must be
a dependency-free NODE application.
```

Agent 典型首次回复 `[gpt-5.4-mini]` 的关键信息：确认 repo 为空，构建自包含 Node HTTP server + 内存存储 + HTML 表单 + 跳转端点；**创建 `package.json`、`src/server.js`、`public/index.html`、`public/app.js`**；UI 粘贴长 URL 立即显示短 URL；`GET /:code` 跳转到原 URL；服务地址 `http://127.0.0.1:3000`。

**③ 纠偏（Course Corrections）与被代理代做的决定**（p44–45）

运行应用验证短链跳转后，作者列出三条**自己没说、Agent 替他做的假设**：

| # | Agent 擅自决定 | 后续纠偏 |
|---|---|---|
| 1 | short code **6 个字符长且只含字母**（only alphabetical） | 改为 **7 个字符、大小写混合字母数字**（mixed case alphanumeric） |
| 2 | 同一长 URL 每次提交得到**不同 shortcode** | 同一长 URL **必须始终返回同一 slug** |
| 3 | 映射保存在**内存**中（in-memory） | （保留在同一会话里继续加特性，为后续重构埋雷） |

纠偏 prompt（原样保留，要求留在**同一活动会话**，因为后续 prompt 依赖会话上下文）：

```text
A few changes. Slugs should be 7 characters, mixed case alphanumeric.

The same long URL should always return the same slug.
```

接着在同一会话里连续追加 **3–4 个请求**：① 列出已创建 URL 的页面；② 示例数据（sample data）；③ 可替换的存储层（以便日后切换 Postgres）；④ slug 生成器的单元测试。

**④ 盘点（Taking Stock）与 [[Dumb Zone]]**（p45–46）

- 复盘动作：列出实现里的**每一个决定**，逐一问「这是我明确说过的，还是 Agent 替我选的？」——**后者通常更长**。把它写下来，后面要用。
- Codex CLI 用 `/status` 查看上下文窗口剩余量；继续在同一会话堆特性，最终进入 **[[Dumb Zone]]**。
- **Dumb Zone 定义**：Agent 的上下文拥挤到无法有效工作。Agent 需同时回溯 prompt、纠偏、文件读取、工具输出、零散决定乃至互相矛盾的指令；重要细节被埋在会话中段，与失效信息混杂；窗口填满后触发 [[上下文压缩]]（compaction），可能丢掉我们仍在意的细节。
- **症状**：忘记早先决定、重新引入已纠正的行为、改错位置、需要反复提醒才对齐。人的自然反应是写更细的后续指令（指出错误、重述约束、补边界条件）——可能修好眼前问题，却破坏别处，陷入 **detail-oriented prompting spiral（细节化提示词螺旋）**：越用力纠偏，结果越不对齐。
- Codex CLI 用 `/compact` 触发压缩；**如何摘要、哪些决策算重要，不受我们控制**。第 3 条消息里随口提的约束若没熬过压缩，Agent 就会当作它从未存在。这是「把有限上下文窗口当作会话状态主存储」的固有局限，不是某个工具的问题；更大窗口只是**推迟**而非消除。

**⑤ 新会话加一个小改动**（p46–47）

先 `git commit`，关闭会话，**开新会话**加一个小功能，prompt 原样：

```text
URL should expire after 90 days
```

新会话无旧上下文，Agent 的回复风格 `[gpt-5.4-mini]`：

```text
I found the core flow in app.js; next I'm reading the storage and
redirect path to add expiration without breaking existing behavior...
```

- 核心结论：**Working code is not the same as aligned code**（能跑 ≠ 符合意图）。基于反推得来的理解，方案的正确性与完备性波动很大。
- 三类决策在同一对话、甚至同一 prompt 里混作一团：**业务策略**（URL 过期时长）、**技术方案**（存储藏在小接口后面以便日后加 Postgres adapter 而不重写 handle）、**执行**（单元测试）。缺乏关注点分离，连复盘对话都难以读懂。
- 一周后回看代码，「为什么数据访问层长这样」的答案**不在代码里**：代码呈现的是**决定**，不是**理由**；理由活在被压缩或关闭的对话里。
- 速度衰减不是 Agent 变慢，而是它引入 bug（例如不再遵守「同一长 URL 同 slug」），持续纠偏令人疲惫。
- 配套仓库暴露的积累结果：一系列无结构 prompt 造成**逐特性叠加的低质量补丁**——`server.js` 同时塞进路由、HTML、CSS、校验与启动逻辑；存储抽象把持久化与过期、归一化等业务规则混在一起；测试多覆盖底层行为，HTML 与路由层最纠缠。责任不在模型，而在未表达意图的交互方式。

> [!warning] 易错点 / 原文矛盾标注
> 1. **原文自相矛盾（文件结构）**：p44 首次回复明确创建的是 `src/server.js`、`public/index.html`、`public/app.js`，但 p47 的 Agent 回复说核心流程在 `app.js`，同页总结又称 "`server.js` 文件集中了路由、HTML、CSS、校验与启动逻辑"。前后文件归属不一致，不要替它圆过去；复习时按「首轮生成的是 `src/server.js` + `public/app.js`，后续漫游中呈现为 `app.js` / `server.js` 混杂」理解其**代码腐化**意图即可。
> 2. 把 `/compact` 当解法是误区：压缩摘要的取舍权不在人手里，关键约束可能静默消失。
> 3. 「能跑」「测试过了」不等于对齐；Agent 从代码反推的意图可能和真实意图不同。

> [!question] 自测
> 1. 初始 prompt 触发了哪三条未声明假设？后续纠偏把 slug 改成什么规格？
> 2. Dumb Zone 的成因、三个典型症状与 `/compact` 的根本局限分别是什么？
> 3. 为什么「一周后回看代码」找不到数据访问层设计理由？

---

##### 2.3.2 Context debt and the return to manual mode（p48）

**核心考点 / 知识点**

- [[上下文债]]（context debt）的形成链：会话被压缩或关闭后，**唯一留下的持久工件只有代码**；为什么选某方案、否决了哪些备选、澄清了哪些约束、纠正过哪些假设全部丢失 → 未来每次变更，人要凭记忆重建上下文，Agent 要从代码反推意图与设计 → 代码越大重建越难（哪怕原作者也一样）→ 先靠更详细的 prompt 补偿 → 最终**引导 Agent 的成本 ≥ 自己动手改的成本** → 打开编辑器**退回手工模式（return to manual mode）**。
- **退回手工模式并不干净**：此时 Agent 已无杠杆，而人又缺乏可靠的心智模型（代码是 Agent 生成的，不是自己有意识设计的），动手前仍得先重建意图、设计与行为。
- 四个易混「债/衰」概念对照：

| 术语 | 定义 | 成因 |
|---|---|---|
| **[[技术债]]**（technical debt） | 牺牲代码质量与可维护性换短期交付速度 | 重交付速度、轻代码质量 |
| **[[上下文债]]**（context debt） | **缺少持久上下文**（durable context 缺席） | 重 Vibe Coding 的初速、轻意图表达与持久上下文投资 |
| **[[上下文衰减]] / context rot** | 上下文窗口被填满时 Agent 忘记早先决策而导致的退化 | 窗口拥挤 / 压缩 |
| **[[认知债]]**（cognitive debt） | 人盲目接受 Agent 代码、未建立心智模型而欠下的债 | 重特性速度、轻理解 |

- 关系：**上下文债让人同时暴露于 context rot 与 cognitive debt**；未偿还的技术债会让交付瘫痪，未偿还的上下文债会留下「Agent 和人都无法安全演进」的代码。

**Plan Mode 能否解决？（p48–50）**

| 维度 | 默认模式 / build mode | [[Plan Mode]] |
|---|---|---|
| 流程 | prompt → 直接实现 | prompt → Agent 先写**变更计划与执行顺序** → 人评审、要求修订 → 批准后实现 |
| 暴露了什么 | 意图偏差要等错误代码生成后才暴露 | 同时显式暴露两点：① **Agent 如何解读我们的要求**；② **Agent 对现有代码的理解**（写计划须先读代码定位改动点） |

- 局限（原文明确否定 Plan Mode 是 Vibe Coding 广义问题的答案）：它在**单个会话、单个任务**内让解读显式化，但**不必然产生持久上下文**；计划通常围绕眼前变更，不会长期维护 What / 约束 / 验证的分层结构；任务完成后计划很少成为应用的恒久上下文，下一次变更仍要重建。

> [!info] 建议复习原书图表：第 49 页 - Figure 2.8（Plan Mode 让 Agent 的解读显式化）
> 核心结论：计划在 prompt 与实现之间插入一道**人工评审闸门**，把「Agent 以为你要什么」提前写成文字，减少对 Vibe 的依赖；但它只解单任务对齐，不解跨会话上下文持久化。

> [!warning] 易错点
> 1. 三种债不要混用：**上下文债 = 持久上下文缺席（根因）**，context rot = Agent 侧遗忘，cognitive debt = 人侧未建立心智模型。
> 2. 别把 Plan Mode 当作 SDD 的廉价替代品：它少了「跨任务、可版本化、可复用的 What/How/Tasks 工件结构」。

> [!question] 自测
> 1. 用因果链完整描述「上下文债 → 退回手工模式」的过程，并说明为何退回手工仍不安全。
> 2. Plan Mode 提前暴露了哪两件事？它为什么仍不能替代 SDD？

---

##### 2.3.3 Unsuitable for sustained independent execution by agents（p50）

**核心考点 / 知识点**

[[Vibe Coding]] 的两个实际后果（除「纠偏累人」之外）：

| 后果 | 机制 | 代价 |
|---|---|---|
| **永远困在人工转向循环里** | Agent 的每个假设可能几轮后就要纠正，无法独立跑完较长一段工作；人只能在「对话粒度」上不断掌舵 | 模型越强，瓶颈越变成**人逐轮检查、记忆、重定向的能力**；模型能力红利被人肉转向封顶（capped by the human steering the loop） |
| **成本结构恶化** | 大量依赖模型填补未言明部分、依赖会话记住先前纠偏 → 倾向选用**最强模型 + 最大上下文窗口**（也最贵） | 每次纠偏都把不断膨胀的历史重新送进模型，**反复为累积历史付费**而非只为有效执行付费；花高价补一个本就未设计成「抽取独立执行」的工作流 |

> [!note] 关键解析
> 这两条正好解释 2.3.1 为何刻意用 `gpt-5.4-mini` 做实验：小模型下战术上下文工程的失效更快暴露；而生产里若靠「换更贵更大的模型 + 更长对话」去扛，成本与独立性同时失控。

> [!warning] 易错点
> 「升级到最强模型就能让 Agent 自己跑完整个特性」是典型误判——约束来自**缺失的持久意图结构**，不是模型推理力。

> [!question] 自测
> 1. 为什么模型能力提升反而会被「人肉转向」封顶？
> 2. 每次 course correction 在 token 成本上到底重复买了什么？

---

##### 2.3.4 Loss of predictability（p50）

**核心考点 / 知识点**

- 软件工程中**交付的可预测性往往比速度更重要**：没有「特性何时可用」的可预测性，就无法管理内部干系人与终端用户的预期。
- Vibe Coding 的初期高速会**设定一个不可持续的预期**；随应用变大，速度、控制力、输出质量同步恶化，持续按该节奏交付越来越难。
- 由此可能推出「Agentic coding 对业务关键应用不可行 / 只适合原型、无法支撑持续交付」的结论。作者判断：**这个结论并不完全错（not entirely wrong）**——前提是选了 [[战术上下文工程]]，就只能期待战术性改进；要获得**可持续的速度**，必须转向 [[战略上下文工程]]（即 SDD）。

> [!warning] 易错点
> 别把「SDD 反驳了 agentic coding 不可行论」记成绝对肯定：原文承认在战术上下文工程条件下，质疑有合理性；SDD 是改变前提，而非嘴硬否认现象。

> [!question] 自测
> 1. 为什么「可预测性」比「初始速度」更关键？
> 2. 作者为什么说「只适合原型」这个结论「不完全错」？

---

#### 2.4 Spec-driven development by example（p51）

**核心考点 / 知识点**

- 两层定位对照（承接 2.2 与 2.3.1）：
  - **Vibe Coding 演练**：主要在 [[执行承载层]] 操作——提要求、看产出、纠偏、循环；模型/工具/脚手架都在，但多数**意图仍留在对话里**，因此执行全程都需要人的注意力。
  - **SDD 演练**：高出一层，在 [[意图承载层]] 操作——实现开始前先引出意图并操作化为**持久规格**；规格随后成为执行承载层的上下文，给 Agent 明确的**实现与校验目标**。
- 流程差异的根源：工作改为流经**工件生命周期（artifact lifecycle）**，而非单一自由对话。
- 本轮对照验证点：跨多个特性、跨会话后，输出是否仍与意图对齐；上下文债是否不再累积；前期规格投入如何随应用演化回本。
- 配套代码：https://github.com/intent-driven-dev/spec-driven-url-shortener —— commit 历史按演练推进，**推荐以此为起点继续自行加几个特性**，亲身体会 durable context 的累积效应。

> [!note] 关键结论
> 同一个应用、同一个 Agent 与模型（Codex CLI + `gpt-5.4-mini`），唯一变量是「意图放在对话里还是放在持久规格里」——这是全书最关键的一组对照实验设计。

> [!warning] 易错点
> SDD 的优势不是「这一次代码生成得更快或更小」，而是**留下了可供后续特性引用的工件与决策理由**；只比较首轮耗时就会得出错误结论（见 2.5.3）。

> [!question] 自测
> 1. 两次演练各自操作在哪一层？唯一保持不变的对照变量有哪些？

---

##### 2.4.1 Are you ready to specify?（p52）

**核心考点 / 知识点**

- **[[规格就绪度]]（spec-ready）自检**：打开 SDD 工具前应能比较有把握地回答：
  1. 特性**给谁用**（who）？
  2. 他们**应该能做什么**（what they should be able to do）？
  3. **怎么知道结果对齐**（how we will know whether the result is aligned）？
  4. 某种程度上，**技术选型**也应已在脑中比较清楚（technology choices fairly clear）。
- 答不上来 = **仍在规格的上游（upstream of the spec）**，处于探索期；硬写只会产出「**伪装成决定的猜测**」（guesses dressed up as decisions）。
- 探索的价值：先做一个早期版本来搞清楚**要做什么，更重要的是要排除什么（what to leave out）**；第一版常让你发现某些原以为想要的功能其实只是干扰，**在进入规格前砍掉它们比之后砍便宜得多**；不探索就会让规格膨胀到覆盖所有看似合理的方向。
- **把 Vibe Coding 用作 spike（[[探索式尖峰]]）的三个条件**（满足其一/组合即可视作探索而非交付）：
  1. **愿意把代码扔掉**（willing to throw the code away）；
  2. 把产物视为**学习成果而非产品**（learning, not a product）；
  3. 带着**一个具体要回答的问题**（a specific question to answer）。
- 同一活动、同一工具，取决于你打算如何处理结果，后果截然不同。学到所需后**结束探索、放手写规格**；规格**不是探索代码的整理版**。本例中通过 vibe 探索，已经更清楚首个特性切片、绝对必备能力、引入顺序与技术选择。

> [!warning] 易错点
> 1. 别把探索期代码「顺手整理一下」当规格：探索产物回答的是「试出来是什么」，规格要回答「决定要什么、为什么、如何验证」。
> 2. 别在意图真正模糊时强推 SDD 流程——「伪装成决定的猜测」比坦承探索更危险。

> [!question] 自测
> 1. 规格就绪的四个自问是什么？答不出时应处于什么阶段？
> 2. Vibe Coding 作为 spike 与作为交付方法的分界线是哪三个条件？

---

##### 2.4.2 SDD Framework Setup（p52）

**核心考点 / 知识点**

- 框架价值：把 SDD 生命周期打包为 **agent skills + commands + artifact structures**，免去自建配置。概念可迁移到同类工具：

| 框架 | 地址 | 说明 |
|---|---|---|
| **[[OpenSpec]]**（本演练使用） | https://github.com/Fission-AI/OpenSpec | 写作时版本 **1.3.1**；输出随安装版本可能不同 |
| **[[GitHub Spec Kit]]** | https://github.com/github/spec-kit | 同类 SDD 框架，概念可迁移 |
| **[[Kiro]]** | https://kiro.dev/ | 同类 SDD 编辑器，默认 EARS 格式 |

- **安装与初始化**（Listing 2.3 / 2.4 / 2.5 原样保留）：

```bash
npm install -g @fission-ai/openspec@latest
openspec --version
```

```bash
cd spec-driven-url-shortener
openspec init
```

```text
openspec init
? Select tools to set up (28 available)
Selected:  Codex
Search: [Codex]
↑↓ navigate • Space toggle • Backspace remove • Enter confirm
› ◉ Codex (selected)
```

- `openspec init` 的副作用与产物：
  1. 在 `spec-driven-url-shortener` 下创建 **`openspec/`** 文件夹：存放配置文件与规格工件。
  2. 为所选编码 Agent 安装 skills 与 commands；本例选 **Codex**，skills 装在 **`.codex/`** 文件夹。
  3. 菜单提示 `"Press Enter to select tools..."`，共 **28 available** 工具可选；本例选 Codex。
- 对照实验要求：**使用与 Vibe Coding 演练相同的 Agent 与模型**，保证 apples-to-apples comparison；完成后在 VS Code 中查看新增文件。

> [!warning] 易错点
> 1. 安装的是 `@fission-ai/openspec` 而非其他同名包；版本要记（1.3.1），后续命令/目录行为可能随版本变化。
> 2. 中途换 Agent 或模型会破坏与 Vibe 版的公平对照；不要忘了检查 `.codex/` 下的 skills 是否真的装好。

> [!question] 自测
> 1. 写出全局安装并校验 OpenSpec 版本的命令，以及初始化项目目录的命令序列。
> 2. `openspec init` 生成了哪些目录和文件？技能装在哪个目录？

---

##### 2.4.3 Project Configuration（p54）

**核心考点 / 知识点**

- 第一个要改的文件：**`openspec/config.yaml`**，用来定义**业务领域（business domain）**与**整体技术栈（overall tech stack）**。
- 配置 prompt（原样保留）：

```text
Update openspec/config.yaml with the project context for building a dependency-
free Node.js URL shortener.
```

- 人工复核后的目标配置（Listing 2.6 原样保留）：

```yaml
schema: spec-driven
context: |
  Tech stack: Node.js
  Domain: URL shortener
  Conventions: Simple, dependency-free, and use built-in modules.
```

- **为什么有效**：`config.yaml` 会在**每个会话最开始**呈现给编码 Agent；把技术栈与领域写在这里，就不必每个新会话重复交代（消除跨会话重复上下文成本）。
- 此时到达一个逻辑断点，提交 git：

```text
Initialize the git repo, add all files and commit the changes
```

> [!note] 关键解析
> `schema: spec-driven` 声明框架工作模式，`context` 三行分别是栈、领域、约定——最小但足以让 Agent 跨会话保持「无依赖、用内置模块」的硬约束，是 [[领域上下文]] 的持久化入口。

> [!warning] 易错点
> 不要把每个特性的业务细节塞进 `config.yaml`：它是**项目级长期上下文**（栈/领域/约定），特性级 intent 应写在 `openspec/changes/<name>/` 的工件里；否则配置会膨胀成另一个无结构垃圾堆。

> [!question] 自测
> 1. `openspec/config.yaml` 的三个 context 条目分别是什么？它在何时被 Agent 读取？
> 2. 为什么配置完就适合做一次 git commit？

---

##### 2.4.4 Start specifying（p55）

**核心考点 / 知识点**

**① OpenSpec 三阶段生命周期**（与 SDD 心智模型的映射）：

| OpenSpec 阶段 | 动作 | 对应 SDD 心智模型 |
|---|---|---|
| **1. Propose（[[Propose阶段]]）** | 编写规格工件（author specification artifacts） | **Discover + Design + Task** 三阶段（实现前的全部规格工作） |
| **2. Apply（[[Apply阶段]]）** | Agent 按规格构建实现 | **[[自主执行阶段]]**（Autonomous Execution） |
| **3. Archive（[[Archive阶段]]）** | 已实现的规格移入 archive | 特性验收后的逻辑收尾，并把当前行为同步进持久规格库 |

- 起点是干净的工作区（上节已 git commit），用**全新会话、完整上下文窗口**进入 Propose。

**② Propose 的启动 prompt（原样保留）**

```text
Help me create a proposal to build the first slice of a URL shortener where a user
submits a long URL, receives a short URL pointing at our domain, and visiting the
short URL redirects to the original. Ask me questions, one at a time, to clarify scope
before drafting the proposal
```

- 触发 `openspec-explore` 与 `openspec-propose` 两个 skills；Agent 在限定范围内**一次问一个问题**做访谈，起草前先给出决策摘要 `[gpt-5.4-mini]`：

```text
Current decisions:
- Anonymous only
- System-generated short paths only
- Permanent links only
- No click tracking...
```

- **三种调用方式**：
  - Codex CLI 用 `$` 前缀直接调 skill：`$openspec-propose` + 变更细节；
  - Claude Code 等用 OpenSpec 安装的等价斜杠命令：`/openspec-propose`；
  - 纯自然语言如 `"Help me create a proposal."`——Agent 根据其 front matter description 匹配自动调用。

**③ 工件目录结构与四件套**

```text
openspec/changes/url-shortener-first-slice/
├── proposal.md
├── design.md
├── tasks.md
└── specs/
    └── spec.md
```

| 工件 | 职责 | 依赖来源 | 对应 SDD 阶段 |
|---|---|---|---|
| `proposal.md` | 当前关注的请求/特性：记录 **why、what、capabilities** | 访谈 + 用户需求 | Discover（What） |
| `specs/` | 一个或多个 markdown（按特性规模），含**可验证意图的 [[验收标准]]**，格式如 `Requirement / Scenario / WHEN-THEN-AND` | 由 `proposal.md` 的细节生成 | Discover（验收口径） |
| `design.md` | 技术选择与决策（含 Goals / Non-Goals / Decisions / Alternatives considered） | `openspec/config.yaml` 的技术栈 + `proposal.md` 特性细节 | Design（How） |
| `tasks.md` | 详细执行清单与任务顺序，供 Agent 逐项勾选完成 | `specs/` + `design.md` | Task（执行拆解） |

**④ 四份工件节选（Listing 2.7–2.10，原样保留）**

`proposal.md`（Listing 2.7，p57）：

```markdown
## Why
We need a minimal first slice that proves the core URL shortener loop: a user
submits a long URL, receives a short URL on our domain, and later visits that
short URL to reach the original destination. Keeping the scope narrow lets us
validate the main product behavior without pulling in auth, analytics, custom
aliases, or expiration.
## What Changes
- Add an anonymous URL shortening flow that accepts a long URL and returns a
generated short URL on our domain.
- Add a redirect flow so visiting the generated short URL resolves to the
original URL.
- Persist URL mappings so short links remain valid across process restarts.
- Validate submitted URLs and return clear errors for invalid input.
- Exclude account features, custom aliases, expiration, and click tracking from
this slice.
## Capabilities
### New Capabilities
- `url-shortening`: create and resolve permanent, system-generated short URLs for
anonymous users…
```

`design.md`（Listing 2.8，p58）：

```markdown
## Context
This is a greenfield URL shortener slice in a Node.js codebase with a constraint
to stay dependency-free and use built-in modules where possible. The product
requirement is deliberately small: anonymous creation of a short URL, permanent
storage of the mapping, and redirect behavior when the short URL is visited.
## Goals / Non-Goals
**Goals:**
- Accept a long URL and return an absolute short URL on our domain.
- Persist mappings so links survive restarts.
- Redirect visitors from the short URL to the original URL.
- Keep the implementation simple and dependency-free.
**Non-Goals:**
- User accounts or authentication.
- Custom aliases.
- Link expiration or deletion.
- Click analytics or reporting.
- Multi-tenant or custom-domain support.
- Admin UI or dashboard.
## Decisions
- Use a small HTTP API with `POST /urls` to create links and `GET /:code` to
redirect.
- Rationale: it is the simplest interface for the first slice and maps directly
to the required user flow.
- Alternatives considered: a form-based web UI or RPC-style endpoint. Those add
surface area without improving the core behavior…
```

`spec.md`（Listing 2.9，p59）：

```markdown
## ADDED Requirements
### Requirement: Anonymous URL shortening
The system MUST allow an anonymous user to submit a long URL and receive a short
URL on the service domain.
#### Scenario: User shortens a valid URL
- **WHEN** the user submits a valid `https://example.com/article` URL
- **THEN** the system returns a generated short URL on the service domain
- **AND** the short URL is unique within the stored mappings
#### Scenario: User submits an invalid URL
- **WHEN** the user submits a malformed or unsupported URL
- **THEN** the system returns a client error
- **AND** the system does not create a stored mapping…
```

`tasks.md`（Listing 2.10，p59）：

```markdown
## 1. Project Setup
- [ ] 1.1 Create the HTTP service entrypoint and runtime configuration for the
service domain and storage location
- [ ] 1.2 Add the file-backed URL mapping store initialization
## 2. URL Creation
- [ ] 2.1 Implement request validation for submitted long URLs using the built-in
URL parser
- [ ] 2.2 Implement short code generation with collision checks
- [ ] 2.3 Persist new mappings atomically and return an absolute short URL
response
```

**⑤ 规格评审与联动修订（Specification Review）**

- 依赖链：`proposal.md → specs/ & design.md → tasks.md`，因此要求 Agent 改动时**同步保持关联文件一致**。
- 作者的真实评审例子：发现 `tasks.md` 漏了 `.gitignore`（Node 项目必须忽略 `node_modules`），于是在**同一会话**（仍了解当前 proposal，且措辞 "update this proposal" 命中 `openspec-propose` 的 front matter）要求补充：

```text
Update the proposal tasks to add .gitignore and README.md files with setup and
start instructions.
```

- 再复核 `tasks.md` 确有排除 `node_modules` 的条目 → git commit（SDD 流程的逻辑断点）。

> [!info] 建议复习原书图表：第 57–59 页 - Listing 2.7–2.10（proposal.md / design.md / spec.md / tasks.md 节选）
> 核心结论：四份工件形成「动机与范围 → 可验证场景 → 技术决策与取舍 → 有序执行清单」的单向依赖链；`spec.md` 用 `MUST + WHEN/THEN/AND` 把意图写成可判定条件，`tasks.md` 用 `- [ ]` 复选框让 Agent 逐项闭环。

> [!warning] 易错点 / 原文笔误标注
> 1. **Listing 编号交叉引用错位（原文笔误，连续三处 off-by-one）**：p57 正文写 "Listing 2.8 shows an excerpt from the design.md"，但实际 `Listing 2.7` 才是 `proposal.md`；p58 写 "Listing 2.9 shows an excerpt from the spec.md"，实际 `Listing 2.8` 是 `design.md`；p59 写 "Listing 2.10 shows an excerpt from tasks.md"，实际 `Listing 2.9` 是 `spec.md`、`Listing 2.10` 才是 `tasks.md`。复习时以**清单标签与文件名**为准，勿信这三句正文交叉引用。
> 2. 所有 Listing 2.7–2.12 均以 `…` 截断，仅为节选，不是完整工件。
> 3. 评审不能只看 `tasks.md`：specs/design 与 tasks 是一条依赖链，上游改动必须向下游同步（`.gitignore` 例子正是靠「update this proposal」触发同一 skill 联动更新）。

> [!question] 自测
> 1. 默写出 OpenSpec 变更目录下的四件套名称、各自职责与依赖方向。
> 2. `spec.md` 的 `Requirement / Scenario / WHEN-THEN-AND` 结构与 2.1.2 的哪条特征直接对应？
> 3. 作者评审时发现的具体缺项是什么？用哪句话触发修订？

---

##### 2.4.5 Implement the specification（p60）

**核心考点 / 知识点**

- **Apply 的启动条件与 prompt**：规格完成、已 git commit、工作区干净 → **开全新会话**（上下文完整且无需依赖旧对话，因为上下文已持久化）→ 输入：

```text
Apply proposal
```

- 触发 `openspec-apply-change` skill（也可直接调用 skill/命令）：扫描 `openspec/changes` 文件夹；此时只有一个 change proposal，直接选中 URL 缩短相关工件，按 `tasks.md` 逐项执行实现。
- **验证**：运行应用按 README.md 的启动说明测试功能（README.md 正是上一节评审时要求补进 tasks 的）。
- **与 Vibe 版对比的关键差异**：
  - 首个切片比 Vibe 版**小得多**；
  - 几乎没有 Agent 擅自假设；即便有，也已**显式写入规格文件**；
  - 真正值得注意的不是「应用跑起来了」（Vibe 版也能做到），而是**留下了详细工件作为后续特性的参考**。

**Archive：收尾与同步**

```text
Sync and archive this proposal
```

触发 OpenSpec 的 sync 与 archive skills，执行**两个不同操作**：

| 操作 | 具体动作 | 意义 |
|---|---|---|
| **Archive** | 把 change proposal 目录从 `openspec/changes` 移到 `openspec/changes/archive` | 工件保留备查，但**不再参与未来 proposal 的构建** |
| **Sync** | **仅**把该 proposal 的 `specs/` 文件夹内容同步到 `openspec/specs`，**不同步**其余工件（proposal/design/tasks） | `openspec/specs` 记录应用**当前行为**，成为未来 proposal 的 durable context |

- 到自然断点再次 git commit、开新会话。

> [!note] 关键结论
> `openspec/specs` 与 `openspec/changes/archive` 的区别是本节最易混点：前者是**活的当前行为基线**（参与后续规格生成），后者是**历史变更归档**（只留存不参与）。

> [!warning] 易错点 / 原文重复标注
> 1. 若误把 `design.md` / `tasks.md` 当作当前行为同步进 `openspec/specs`，会把一次性执行细节污染成长期上下文；原文明确 **only specs/**。
> 2. p61 末尾 "And again, with a natural breaking point, commit our changes and start a new session." 连续重复出现两次（原文编辑冗余），不是两个独立步骤。

> [!question] 自测
> 1. `Apply proposal` 与 `Sync and archive this proposal` 分别触发什么 skill、做什么？
> 2. Archive 后 `openspec/changes/archive` 与 `openspec/specs` 各自承担什么角色？同步范围为何只限 `specs/`？

---

##### 2.4.6 Specify the next feature（p62）

**核心考点 / 知识点**

- 场景设定：**换一位新团队成员**来加一个「修改既有行为」的特性——检验 durable context 是否真的能跨人、跨会话传递。
- Agent 不再只靠读代码识别当前行为，而是直接拿到先前规格编写时记录的**第一手信息**：做了哪些决定、**决定背后的理由**、既有功能的完整细节。对照 Vibe 版只有「决定沉淀在代码里，理由已丢失」。
- 在 `openspec/specs` 提供全部当前行为的前提下，新会话启动 prompt（原样保留）：

```text
Help me create a proposal so that all URLs expire on the 90th day.

Ask me clarifying questions one at a time before drafting proposal.
```

- 回答澄清问题后，`openspec/changes` 下生成全新 change proposal 工件，**创建时会参考 `openspec/specs` 中已有的规格文件**。
- `proposal.md` 节选（Listing 2.11，p62，原样保留）——显式用 `Modified Capabilities` 标明改的是既有能力：

```markdown
### Modified Capabilities
- `url-shortening`: short URLs now have a fixed 90-day lifetime, including
existing mappings already stored in the service.
```

- 评审重点：检查 90 天过期逻辑对**已存映射与既有行为**的风险与影响（`including existing mappings already stored` 是关键条款）；同样要复核 `design.md` 与 `tasks.md`，必要时让 Agent 修订 → git commit。
- `spec.md` 节选（Listing 2.12，p63，原样保留）：

```markdown
## MODIFIED Requirements
### Requirement: Anonymous URL shortening
The system MUST allow an anonymous user to submit a long URL and receive a short
URL on the service domain.
```

- 后续循环与首轮一致：`Apply proposal` → 测试 → git commit → `Sync and archive this proposal` → `openspec/specs` 更新为含 90 天过期信息的新基线。
- 表示法选择：URL 过期可写成 **一条 MODIFIED requirement**，也可写成「删除原『永久保留』能力 + 新增过期要求」的组合，取决于首轮构建时对 URL 保留的处理方式。

> [!info] 建议复习原书图表：第 62–63 页 - Listing 2.11（90 天过期 proposal.md 节选）与 Listing 2.12（MODIFIED Requirements 节选）
> 核心结论：新增特性若改变既有行为，规格用 `Modified Capabilities` / `MODIFIED Requirements` 显式标注变更范围，并明确波及「已存储的既有映射」，使风险评审有据可依，而不是让 Agent 在代码里暗改。

> [!warning] 易错点 / 原文截断与用词不一致标注
> 1. **原文截断**：Listing 2.12 仅给出 `## MODIFIED Requirements` 标题与一条未含 90 天验收场景的 requirement 语句便结束，**没有展示 90 天过期的具体 WHEN/THEN/AND 场景**；不要据此以为 SDD 规格不需要验证条款。
> 2. **用词不一致**：p63 正文写 "an excerpt from the `specs.md`"，而 Listing 2.12 标签与其他各处文件名为 `spec.md`。
> 3. 登录/新手替换场景的意义是「决策理由可传递」：若跳过 `openspec/specs` 直接让 Agent 改代码，就退回 Vibe 版「从代码反推」的旧路。

> [!question] 自测
> 1. 写出「90 天过期」特性的 propose / apply / sync-archive 三段 prompt 与每次 git commit 的落点。
> 2. `Modified Capabilities` 中那句 `including existing mappings already stored in the service` 为什么是评审关键？
> 3. 同样一次变更，规格有哪两种等价表示法？

---

#### 2.5 What SDD Is Not（p64）

**核心考点 / 知识点**

两轮同题对照之后，SDD 的「结构化」容易因 **specification** 一词引发误解；本节逐一破除四个误区。总纲：**SDD 的结构服务于「人-AI 对话 + 持久上下文」，不是纸面流程本身。**

> [!note] 复习定位
> 四个误区按「流程观 → 组织观 → 效率观 → 工具观」排列，正好对应 [[瀑布模型]]、[[SpecFall]]、[[并行执行]]、[[Markdown 载体论]] 四个高频反驳，复习时按这四张卡片回忆。

> [!warning] 易错点
> 只记住「SDD 不是瀑布」不够，还要能分别说清「不是一次性写全、不是一次写对、不是开发者工具推广、不是并行省时的唯一理由、不是造 markdown」。

> [!question] 自测
> 1. 2.5 要澄清的四个常见误解分别是什么？

---

##### 2.5.1 Dispelling the Waterfall Comparison（p64）

**核心考点 / 知识点**

常见批评：What → How → Tasks 的有序推进像 [[瀑布模型]] 的「需求 → 设计 → 构建」阶段门。逐条拆解三个误解：

| 误解 | 书中反驳与证据 |
|---|---|
| **误解 1：阶段门控、签核后无法回头** | 敏捷团队同样做 persona 识别、用户旅程图（journey mapping）、用户故事、验收标准来对齐干系人，并不意味着签核后不能返回。SDD 的三段只是**一次聚焦一个方面**的对话框架：例如评审架构时完全可能发现**特性设计本身可简化**，从而同时让业务与技术受益 |
| **误解 2：一次性规格整个应用** | SDD 规格的是**组成应用的特性（features）**，不是整个应用；即便中等规模应用，人类也无法有意义地起草、评审、定稿那么大的规格量；特性超大 → 人无法评审 → **彻底背离 SDD 目标** |
| **误解 3：规格必须一次写对** | 规格不完整在实践中**很常见**；有时正是实现过程帮我们发现遗漏，甚至「先实现一份不完整的规格并从中学习」比耗时间追求完美更划算。出问题时的正确动作是**修意图工件而非修实现**：撤回实现 → 找出导致问题的规格缺口 → 补规格 → 重新生成实现 |

- 成本类比（原文核心比喻）：因为 Agent 生成代码很快，软件工程经济性已变——**「若模具坏了，就修模具再重新浇铸一件，而不是去锉那件已经变形的铸件」**（fix the mould and cast another piece, rather than fix the defective cast）。作者经验：**重新生成实现比与偏离的实现搏斗更便宜**。
- 最终判词：**瀑布 = 在决策能被验证之前就承诺（commit to decisions before they can be validated）；SDD = 把决策浮出水面，以便尽可能廉价地质疑与修订（surface decisions so they can be challenged and revised as cheaply as possible）**。表层结构相似，底层软件构建假设完全不同。

> [!warning] 易错点
> 1. 发现实现偏差时**别直接手改代码补洞**——这会重演「 defective cast 上锉修」，且下次还要再补；应回到 spec 补缺口并重新生成（呼应 2.3.2 的上下文债）。
> 2. 「一次只规格一个特性」不是权宜之计，而是**人类可评审性**这条硬约束的直接推论。

> [!question] 自测
> 1. 用一句话对比瀑布与 SDD 对「决策」的根本假设差异。
> 2. 实现暴露规格缺口时的四步标准动作是什么？「模具与铸件」比喻说明什么经济性变化？

---

##### 2.5.2 SDD adoption is not a developer tooling rollout（p66）

**核心考点 / 知识点**

- 把 SDD 仅当「开发者工具推广」的风险：造出没人喜欢的 **"markdown monster"**。类比：只在开发团队内部推行用户故事与验收标准，由产品直接丢一份需求文档过来——**恰恰摧毁 SDD 想解决的问题**，只增加负担。
- 首要目标：**促成对话而非传递指令**（enabling conversations rather than instructions）。人-AI 对话质量越高，越不必追逐「下一个聪明的提示词」。
- **Solo SDD leaves value on the table**：主流 SDD 工具多为 dev-centric、围绕单人驱动全流程设计；但一个人不可能精通应用所有方面，也不现实在写每条规格时随时拉 SME 协助。
- 文化转型的心智模型：**规格是 product、architecture、engineering、quality 四方交汇的表面**；各角色贡献独有知识，AI 负责暴露假设并提澄清问题，工件记录已达成的决策；Agent 开始执行后，同一份工件继续指导它。

| 角色 | 贡献的理解 | 组成 |
|---|---|---|
| Product Owner | 用户问题、业务上下文、成功的样子 | 业务 |
| Architect | 特性如何嵌入现有系统、集成点、技术约束 | 技术 |
| Engineer | 被改动组件的实现现实、如何拆成执行单元 | 实现 |
| 专项（infra / security / performance / quality） | 生产就绪所需的各类约束 | 非功能 |

- 不要求「规格逐级交接」或「所有人坐进同一间会议室」；后续章节会讲各角色如何以 **agent-native** 方式参与规格编写、以及 [[意图承载层]] 的角色。
- **[[SpecFall]]**：SDD 采纳是**要培养的组织能力**，不只是安装一项技术实践；经历过企业敏捷导入的人会认出这个模式——工具与仪式容易装，文化不改就变成 "SpecFall"（对应 "Scrumerfall"）。原文 NOTE 明确：**若由产品交需求文档、开发翻译成 spec 格式，只会制造 SDD 本想消除的错位；SpecFall 只增开销不建共识。「对话才是实践，工件是对话的副产品。」**（The conversation is the practice. The artifact is a byproduct of the conversation.）

> [!warning] 易错点
> 1. 「给团队装个 OpenSpec、规定每个需求写四件套」= 典型 SpecFall；验收标准是**是否真的发生了跨角色 + 人-AI 的对话**，而不是文件齐不齐。
> 2. 别忽视单人 SDD 的天花板：缺业务/安全/架构输入时，spec 里的「决定」其实仍是 Agent 或单人替大家猜的。

> [!question] 自测
> 1. 什么是 SpecFall？它对应敏捷里的哪个反模式？
> 2. 四种角色各自为规格贡献什么？「对话是实践、工件是副产品」如何判定落地是否成功？

---

##### 2.5.3 SDD more than recovers specification time through parallel execution（p67）

**核心考点 / 知识点**

- 常见争论：SDD 看起来比直接让 Agent 写慢——对小改动、单会话而言这个感受可理解（Vibe 几乎立刻出代码，SDD 要先表达意图、评审规格）。
- **度量单位错了**：比较的是「多快开始生成代码」，而不是「随时间能产出多少**对齐的实现**（aligned implementation）」。目标不是最快见到首屏输出，而是让 Agent 在**无需持续人工纠偏**的情况下完成更长的工作段。
- **并行执行回本机制**：规格一旦评审就绪，实现就不再被逐轮人工监督绑死——**一份已批准规格交给 Agent 执行的同时，人可以准备、评审或细化下一份规格**；后续章节扩展到多 Agent、worktrees 与更高级编排模式（[[并行执行]]）。

> [!note] 关键解析
> 所以 2.4 中每次 git commit 后开新会话不是形式主义：它把「人写下一份规格」与「Agent 执行上一份规格」在工件层面解耦，才使并行成为可能。

> [!warning] 易错点
> 用「首个 feature 的 wall-clock 时间」评价 SDD 必然得出「更慢」的结论；正确评价单位是**单位人工监督下可持续产出的对齐实现量**。

> [!question] 自测
> 1. 作者说「比较用了错误的度量单位」，错在哪？正确单位是什么？
> 2. 规格就绪后，人可以同时做什么，从而实现并行？

---

##### 2.5.4 SDD is not just a markdown machine（p67）

**核心考点 / 知识点**

- 误区：以为 SDD 主要是「生产 markdown 文件」——因为许多工具确实用 Markdown 表达规格。
- 正解：**Markdown 只是载体（carrier），意图才是目标（target）**。规格的目的，是把目标表述得足够清晰，使编码 Agent 能朝它执行、人类能评审目标本身是否正确。
- **不同变更需要不同规格结构**（按变更类型选模板，不要一刀切）：

| 变更类型 | 需要的规格内容 |
|---|---|
| 小特性 | 简洁的行为陈述 + 验收标准 |
| 跨切面架构变更（cross-cutting） | 设计约束、迁移说明（migration notes）、风险、上线步骤（rollout steps）、[[ADR]]（architecture decision records） |
| 受监管领域 | [[可追溯性]]（traceability）、可审计性（auditability）、显式验证标准 |

- SDD 的真正优势在于**把团队的工作方式编码进规格过程**（encoding our way of working into the specification process），因此要选支持本团队工作流的工具，或按需定制。

> [!warning] 易错点
> 把「生成了一堆 .md」当 SDD 落地成功，正是 "markdown machine" 误区；判据应回到 2.1.2 四条特征（对话/准确/人类可评审/可验证）与 2.5.2 的「对话才是实践」。

> [!question] 自测
> 1. 「markdown 是载体，意图是目标」在选工具与定模板上意味着什么？
> 2. 小特性、跨切面架构变更、受监管领域各需要哪些规格要素？

---

#### 2.6 Summary（p68）

**核心考点 / 知识点**（原文六条总结重构成速查表）

| # | 核心结论 | 关联章节 |
|---|---|---|
| 1 | SDD 中的规格是**结构化、持久的意图工件**，不是存下来的 prompt、plan 或 task list；它使意图显式、建立共享理解、定义约束、让结果可验证 | 2.1 |
| 2 | **What / How / Tasks** 结构分离业务意图、技术方案与执行工作，使对话聚焦、工件可评审、Agent 上下文清晰 | 2.2 |
| 3 | Vibe Coding 可快，但重度依赖 Agent 假设与当前会话上下文；决策在无持久结构下累积 → 形成 [[上下文债]]、困在纠偏循环，速度、可预测性与控制力同步下降 | 2.3 |
| 4 | SDD 把精力前移：实现前先表达意图 → 减少返工、支持 Agent **独立执行**、让**并行实现**更可行 | 2.4 / 2.5.3 |
| 5 | SDD **不是瀑布**：不必一次性规格全应用，也不必一次写对；实现暴露缺口时，正确动作是**修规格并重新生成实现** | 2.5.1 |
| 6 | SDD **不是工具推广或 markdown 生成流水线**：Markdown 只是表示形式，真正的工作是组织人-AI 对话、以恰当粒度捕获意图、为对齐执行创建持久上下文 | 2.5.2 / 2.5.4 |

> [!tip] 全章复习路线
> 按「定义（2.1）→ 结构（2.2）→ 反面案例 Vibe（2.3）→ 正面案例 OpenSpec（2.4）→ 误区（2.5）」五段复述；默写出 `openspec/config.yaml`、四件套目录、`Create/Apply/Sync and archive` 三组 prompt 与 90 天过期变更链，即算过关。

> [!warning] 全章总易错点
> 三条最易失分的红线：① **持久性必要但不充分**（存盘 prompt ≠ 规格）；② **修模具不修铸件**（偏差时改 spec 重生成，不手补实现）；③ **对话是实践、工件是副产品**（装工具 ≠ 采纳 SDD）。另注意原文 Listing 2.7–2.10 的三处编号交叉引用错误与 Listing 2.12 的截断（见各节标注）。

> [!question] 自测（全章综合）
> 1. 从意图、工件、上下文三个角度给 SDD 规格下定义，并说明它与「存成文件的 prompt」的分界。
> 2. 画出 Intent Harness / Execution Harness 与规格的双重用途。
> 3. Discover / Design / Task 各问什么、出什么工件？为什么不是瀑布？
> 4. 列出 [[上下文债]]、[[上下文衰减]]、[[认知债]]、[[技术债]] 的区别与因果。
> 5. 列出 OpenSpec 安装、初始化、配置、Propose、Apply、Archive 的全部命令与 prompt。
> 6. 为什么 `openspec/specs` 只同步 `specs/` 而不同步 `design.md`/`tasks.md`？
> 7. 三个 SDD 误区各是什么？「模具/铸件」「SpecFall」「错误的度量单位」分别反驳哪个误区？

### Chapter 3: Keeping Specs Alive（p69）

> [!abstract] 本章主线
> 写 [[Spec-Driven Development (SDD)]] 规范是一笔投资，回报分两个时间跨度：短期是**单个特性上人与 AI 的对齐**（规范捕获意图、约束 agent 生成的实现、定义成功判定标准），长期只有在**规范仍然 alive** 时才会复利——它能引导下一个特性、让 agent 不必通读整个代码库就能恢复既有行为、给团队一个可评审和可塑形的控制面。
> 本章的核心论断：**实现偏差（[[Implementation Gap]]）不是单纯的 bug，而是 [[Intent Harness]] 工作流流失意图的信号**；正确做法是先修正规范以重新对齐当前实现，更重要是追问意图在哪一环丢失，把偏差转化为工作流改进，同时让规范始终是变更的 [[Control Surface]]。
> 全章路径：3.1 规范为何过时 → 3.2 四类意图流失反馈环与工作流微调 → 3.3 不制造 [[Markdown Mountains]] 的充分规范化 → 3.4 把 SDD 工作流当产品做 [[SDD Governance Loop]] → 3.5 用 [[Control Authority]] × [[Specification Fidelity]] 判定规范「活度」四状态 → 3.6 工具格局与评估框架 → 3.7 总结。

> [!tip] 复习定位
> 本章是「规范写完以后怎么办」的方法论核心，复习时按**两张诊断表 + 一个矩阵 + 一条回路**来回忆：① 意图流失四阶段（Surfacing / Capture / Construction / Verification）→ 对应四类修复；② 治理五步回路与 4 个结果型指标；③ 控制权威 × 保真度 2×2 四状态矩阵（含 [[Regeneration Test]]）；④ 工具评估 8 条准则。URL 短链服务（[[URL Shortener]]）贯穿全章作为统一案例，务必把 `malformed URL`、`GET /abc123` 返回 `302`、`shortcode` 禁止重分配这几个例子串起来记。
> 版本与语料提示：MEAP 版印刷页码 = PDF 页码 − 5（如 PDF p69 = 印刷 p64）。本语料文本层仅保留图题与正文描述、**未包含图 3.1–3.6 的图像本身**，下方 `[!info]` 按图题与邻近正文重述核心结论；多处代码清单的缩进被文本层剥离，已在对应处显式标注。

**核心考点/知识点**

| 回报跨度 | 规范发挥的作用 | 规范失效后的后果 |
|---|---|---|
| 短期（单特性） | 捕获意图、约束 agent 生成、定义成功判定 | agent 只能从代码、prompt、周边上下文自行推断过多内容 |
| 长期（跨特性复利） | 引导下一特性、恢复既有行为、作为可评审的控制面 | 只记录「曾经想要什么」，不再告诉团队和 agent 代码应如何演进 |

> [!warning] 易错点/难点
> - 「规范文件存在」「最近刚编辑过」都**不等于** alive；判据是它是否仍有足够** force（控制力）**和** truth（保真度）**去引导下一次变更（详见 3.5）。
> - 本章反对两种极端：一是每次偏差都直接改代码（放弃控制面），二是每个偏差都手工重写规范（重复付同样的成本却不改进产生偏差的工作流）。

---

#### 3.1 Why specs go stale（p70）

**核心考点/知识点**
- 在 SDD 中，规范是改变实现的**主控制面**；一旦变更绕过它直接落到代码，控制就丢失。
- 贯穿全章的 URL 短链案例（第一片切片）：短链永久有效，且规范明确**禁止 shortcode 一旦发出后被重新分配（ban reassignment）**。由于每条已发 shortcode 都永久入库，agent 无需写额外代码来显式执行该禁令——业务意图由数据库设计**隐式**承载。
- 若绕过规范、直接改代码让 URL 固定期限后过期：只依赖实现作上下文的 coding agent 很可能**破坏「禁止重分配」禁令**，因为代码里看不出这条规则；同时「固定期限过期」这一决策此后只存在于代码中，规范落后于系统，团队和 agent 失去可作为单一事实来源的持久上下文。

| 偏差处理路径 | 当下成本 | 延迟成本 | 意图落点 |
|---|---|---|---|
| 改规范 → 丢弃不对齐实现 → 重新生成（Figure 3.1 上路径） | 小缺口时显得「贵」 | 低：规范保持权威 | 持久规范 |
| 临时 prompt / 直接改代码（Figure 3.1 下路径） | 低、局部、即时 | 高：牺牲未来对齐，需从代码/记忆/评审/旧会话重建意图 | 代码、prompt 历史、人脑 |

> [!info] 建议复习原书图表：第 71 页 - Figure 3.1（图题：当 agent 生成实现与规范意图出现差距时的两条路径）
> 核心结论：每个实现缺口都逼出一次「修规范并重生成」还是「绕规范改代码」的二选一；后者当下便宜，却把修正意图从持久规范转移到代码、prompt 历史或人的记忆里，从而累积 [[Context Debt]]。

**关键解析**
- 案例的关键不在「过期」这个功能本身，而在**隐式约束的脆弱性**：规范里明文写着的禁令被具体实现「顺便」满足了，代码层没有可检出的痕迹；一旦有人只针对实现做局部修改，这条不可见的业务规则就会被静默破坏。这正是「规范必须是变更上游」的根本理由。
- 「即时损失」（破坏既有禁令）与「缓慢损失」（新决策只留在代码里、规范失真）要分开看；后者更隐蔽，是规范逐步过时的主因。

> [!warning] 易错点/难点
> 直接修改看似只花几行代码，但真实代价是**权威方向的改变**：从此不能假设规范代表系统行为，agent 必须混合规范、代码、评审意见、prompt 历史、人脑记忆来重建意图——这正是 SDD 要消除的上下文债。
> 图 3.1 的图像未出现在 PDF 文本层，此处按 p70 正文与 p71 图题重述，不臆造图中细节。

---

##### 3.1.1 Misaligned implementation（p71）

**核心考点/知识点**
- 场景：用 SDD 建好 URL 短链的首片功能，生成短码并按规范重定向；测试时提交一个 **malformed URL**，服务返回 **server error** 而非干净地拒绝输入。
- 排查结论：规范写了「service should validate input」，但**从未定义什么算 malformed URL，也未定义遇到时该做什么**。
- agent 并非故意违背意图，而是在**规范留下的空白空间内**实现；由于可见修复很小，直接让 agent 打补丁补几行校验逻辑的诱惑极强。

**关键解析**
- 这类偏差属于「规范没说错，而是没说全」：agent 的行为在字面上合规，责任在规范颗粒度而非 agent 服从性。
- 直接打补丁解决的是**当次行为**，没有修复**规范**：下次 agent 读规范做 URL 校验时看到的仍是同一句松散指令，实现向前走了、规范原地不动，新决策只留在实现和人的记忆里。

> [!warning] 易错点/难点
> 不要把「测试失败 → 补丁修好」当成闭环。判断闭环的标准是：**规范是否已经能独立导出同样的行为**；否则下一次生成/新会话仍会重犯。
> 此处是 3.2.2 [[Intent Loss in Capture]] 的典型入口，但也可能源自 3.2.1 [[Surfacing]]（对话压根没问 malformed URL 怎么判），修复前必须先归因。

> [!question] 自测
> 规范写「校验输入」为何不足以约束 agent？本例中「实现已修复但规范未修」会在下一次 agent 会话中造成什么具体后果？

---

##### 3.1.2 The direct fix trap（p72）

**核心考点/知识点**
- 规范落后通常**不是团队明确决定抛弃规范**，而是一连串「局部看来合理」的选择累积：
  1. 小修正直接在代码里完成；
  2. PR 评论塑造了行为，却没有回写规范；
  3. 临时 ad hoc prompt 修掉边界情况，没有更新持久上下文。
- 每一步单独看都无害，合起来却把真实行为从规范搬到了**下一个 agent 会话无法可靠使用**的地方。
- 成本结构：直接修复的成本**局部且即时**；修规范+丢弃+重生成的成本**显得过高**（哪怕缺口只有几行代码），但绕过的代价**延迟爆发**——下次变更必须从代码、记忆、评审意见、旧对话重建意图。

**关键解析**
- 「当初为什么写规范」就是为了不必从这些散落来源重建意图；一旦又需要重建，规范就已停止履行部分职责，退化为记录「曾经意图」的文档，而不再是引导系统演进的可靠控制面。
- 这是一个典型的**局部最优陷阱**：以「未来对齐」换「当下省力」，且损耗分摊到后续多个会话，因此单次会议几乎不会为其买单。

> [!warning] 易错点/难点
> 治理时不要只盯「这次有没有修好 bug」，要盯**修正意图落在哪里**：落在代码/PR 评论/prompt 历史 = 债务；落在规范 = 资产。

---

##### 3.1.3 The cost of repeated spec revision（p72）

**核心考点/知识点**
- 方向正确的原则：若 malformed URL 行为属于系统，它应在实现被视为完成**之前**进入规范，否则规范对该部分失去权威。
- 但这不能成为完整运行模式：若每个 malformed input 用例、授权边界、持久化规则、构造边界都要逐特性重新发现并修订规范，规范路径会变得**繁琐（tedious）**；交付压力下，繁琐路径必然被绕过——团队原则上同意改规范，实际工作流仍奖励更快的局部修复。
- 早期采用 SDD 时出现缺口是正常的（工作流尚未学会所有反复出现的问题、格式、约束与检查）；**真正的问题是反复付同一笔成本**：产出缺口的工作流本身没有改变。

| 层次 | 动作 | 解决的问题 |
|---|---|---|
| 第一层（当前特性） | 先改规范，再重新生成或对齐实现 | 这一次不对齐 |
| 第二层（工作流） | 追问「缺口为何出现」，改进提问/格式/约束/检查 | 同一类 [[Intent Loss]] 不再复发 |

> [!note] 关键结论（p73 收束）
> 实现缺口应被当作**反馈**：先用于纠正规范以对齐当前实现，更重要的是定位 SDD 工作流需要改进之处，让同类意图流失更难再次发生。

**关键解析**
- 本章由此把视角从「一次修复」抬到「工作流学习率」：衡量成熟度不是「有没有缺口」，而是「同一类缺口是否第二次出现」。
- 问题不是缺口发生，而是**为同一类缺口重复付费**；这直接引出 3.2 的四类反馈环。

> [!warning] 易错点/难点
> 「每次都先改规范」在方向上对，但作为唯一操作模型会制造绕过压力；正确说法是「每次先改规范 + 同类缺口第二次出现时改工作流」。把两者混为一谈，会要么纵容绕过，要么陷入规范繁琐症。

---

#### 3.2 Feedback loops（p73）

**核心考点/知识点**
- [[Intent Harness]] 内的 SDD 工作流只有一个职责：把人的意图带进持久规范，再带进对齐的实现。偏差意味着这段旅程中某一环失败。
- 从「脑中的想法」到「agent 生成的实现」共有 **4 个可能流失意图的点**，每个点对应不同的工作流修复，不能一律用同一种办法处理：

| # | 流失阶段 | 流失机制 | 典型症状（URL 短链案例） | 修复落点 |
|---|---|---|---|---|
| 1 | [[Surfacing]]（浮现） | 创作对话没问出意图 | 谈了链接过期，却从没问「访问已过期链接时用户看到什么」 | 改对话／常设问题 |
| 2 | [[Capture]]（捕获） | 对话问出了，规范记录得太薄 | 讨论过 malformed URL 的判定、状态码、提示、是否落库，规范却只写「invalid input 返回错误」 | 改规范格式 |
| 3 | [[Construction Constraint]]（构造约束） | 行为与验收都过，但实现违背既定结构 | 路由直连持久化、领域规则泄漏进传输层、忽略既有分层 | 常设约束／[[Skills]]／[[Standard Operating Procedures (SOP)]]／结构检查 |
| 4 | [[Outcome Verification]]（结果验证） | 声明了目标结果，却不要求确定性证据 | agent 报告「重定向已实现、校验已加、鉴权已做」，但任务清单未要求测试/命令/契约检查/trace | 确定性验证与完成门禁 |

> [!info] 建议复习原书图表：第 73 页 - Figure 3.2（图题：意图从人的想法流向规范、实现、验证时可能在哪里流失）
> 核心结论：意图沿「人 → 规范 → 实现 → 验证」四段旅程逐段衰减，四个流失点彼此独立，诊断必须先定位流失点再选修复手段，否则会「加测试解决没问过的问题」。

**关键解析**
- 四类流失**从外部看可能都表现为「实现不对齐」**，但归因不同、修复完全不同，因此形成一套实用诊断模型：先问「在代码产生或被接受之前，意图是在哪一步丢的」。
- 这也解释了为什么 3.1.2 的「直接补代码」是错的：它绕过了归因，无法让工作流学到任何东西。

> [!warning] 易错点/难点
> 第 3 类（构造约束流失）最容易被漏诊：功能正确、验收测试通过，团队便认为对齐了，但架构边界已塌；必须把「结构意图」也当成需要持久上下文承载的意图。
> 第 4 类的「完成声明」不是证据；agent 的优化目标是**我们给出的检查项**，不是检查背后的意图。

---

##### 3.2.1 Intent Loss in Surfacing（p74）

**核心考点/知识点**
- 定义：流失发生在**创作对话**，规范本身没有「写错」，因为意图**从未进入规范**，还留在人脑里，对话也没把它引出来。
- 案例：给 URL 短链加「固定寿命后过期」，讨论了存活时长、过期如何存储、重定向如何检查，happy path 很清楚；但对话**从未问「链接过期后用户看到什么」**。agent 只能替我们决定：返回裸 404 页面、重定向到首页，或把未处理的查询失败暴露为 server error。**agent 不是误解意图，而是从未拥有它。**
- 持久修复：改变创作对话，让工作流在**任何特性引入失败路径时自动提出该组问题**，不依赖作者记得问。

**Listing 3.1 在 OpenSpec `config.yaml` 中结构化对话（p75）**

`rules` 段按 change proposal 文件分子节，列出生成该制品时必须发生的对话；下列内容按语义复原文本层丢失的缩进，词条与原书一致：

```yaml
schema: spec-driven
context: |
  Tech stack: Node.js
  Domain: URL shortener
  Conventions: Simple, dependency-free, and use built-in modules.
rules:
  proposal:
  - Always ask about failure paths for the feature.
  - Ask what response the user receives.
  - Ask what status code, message, and persistence behavior should apply.
```

- 等价落点：[[GitHub Spec Kit]] 的 [[constitution.md]]、[[Kiro]] 的 [[steering files]] 可起类似作用，只是各自组织引导的方式不同。
- 进阶：当学到需要特定领域专长的提问结构时，可把它抽成 **agent skill** 按需调用；一旦规则存在，失败路径问题由工作流强制提出，而非靠作者记忆。

**关键解析**
- 修复层级是「对话脚手架」而非「单次提醒」：把提问责任从人转移到工作流，才算把学习编码进系统。
- 与 3.2.2 的判别口诀：**对话没问 → 改对话；对话问了但规范没留住 → 改格式**。

> [!warning] 易错点/难点
> 原文语料异常（显式标注）：p75 文本层中 `When a user submits a malformed URL, return an error.` 一行被排进了 Listing 3.1 的 `config.yaml` 代码块尾部；结合 p75–p76 正文，它其实是 **3.2.2 中「规范只记一句薄描述」的反例**，不属于 YAML 配置。此外文本层剥离了 YAML 缩进，上面已按语法复原。
> 只列一条规则不够：作者应持续把反复漏问的主题（如鉴权拒绝、持久化副作用、过期态）沉淀为常设问题或 skill。

> [!question] 自测
> 「访问已过期链接返回什么」属于哪类意图流失？若只在本次规范里补一句，为什么没有解决根因？OpenSpec 的哪个配置文件、哪个小节承载这类常设提问？

---

##### 3.2.2 Intent Loss in Capture（p75）

**核心考点/知识点**
- 定义：对话已经把正确意图浮现出来（malformed URL 的判定、返回状态码、用户看到的信息、是否存储都谈妥了），但**规范格式让细节变薄**，最终只落下一句：
  `When a user submits a malformed URL, return an error.`
- 修复落点：**规范格式**。纯散文格式允许关键区分消失；更丰富的格式强制保留讨论出的细节。
- 方案一：[[Gherkin]]（https://cucumber.io/docs/gherkin/），用示例与场景表达行为：

**Listing 3.2 用 Gherkin 捕获 malformed URL 校验（p76）**

```gherkin
Feature: Shorten URL
Scenario: Reject malformed URL
Given the user submits a malformed URL
When the shorten URL request is processed
Then the service returns the expected validation status
And the response explains the validation failure
And no short link is stored
```

- 方案二（原书对其工具的现实建议）：[[OpenSpec]] 原生规范格式已内置类 Gherkin 的 **WHEN/THEN [[Scenario]] 块**，默认就能保留校验细节，**无需为套用 Listing 3.2 的字面 Gherkin 语法而定制 OpenSpec**。通用原则是：先评估工具格式能否充分捕获意图，不足时才改格式。

**关键解析**
- 散文句「返回错误」丢失了至少三重可验证信息：具体校验状态、响应说明、以及「不保存短链」这一副作用约束；Gherkin 的 `Then`/`And` 把每一条都变成可检查断言。
- Surfacing 与 Capture 从外部症状（「行为缺失」）看很像，但修复完全不同；有时更好的规范格式也会顺带改善对话质量（写不出来就逼着问清楚）。

> [!warning] 易错点/难点
> 不要盲目照搬 Gherkin：原书明确指出 OpenSpec 的 WHEN/THEN 块已够用，**格式升级的触发条件是「捕获不足」而非「追求语法漂亮」**。
> 反例语句在语料中出现在 p75 的 Listing 3.1 代码块末尾（见 3.2.1 的语料异常标注），复习时应归入本节的 Capture 流失。

---

##### 3.2.3 Intent Loss in Construction Constraint（p76）

**核心考点/知识点**
- 既定构造方式（standing construction approach）：**Routes 只处理 HTTP、Services 承载行为、Repositories 处理持久化、Domain 规则不依赖框架**；首个重定向特性遵守了它。
- 后续加「链接过期」或「点击分析」时，新功能能跑、验收测试通过，但 agent 把业务逻辑写进 route handler 并直连持久化——**行为对，构造意图丢了**。
- 根因：设计约束只停留在**对话里**；若每个特性都要复述，它就不是持久规范上下文的一部分，时间压力下必然被省略。
- 修复：把常设构造约束上移到**项目级上下文**。

**Listing 3.3 在 OpenSpec `config.yaml` 中确立构造约束（p77）**

```yaml
schema: spec-driven
context: |
  Tech stack: Node.js
  Domain: URL shortener
  Conventions: Simple, dependency-free, and use built-in modules.
  Construction Constraints:
  - Keep routes thin.
  - Routes handle HTTP only.
  - Put behavior in services.
  - Keep the domain rules framework-free.
  - Access data through repositories.
rules:
  proposal:
  - Always ask about error handling for invalid inputs and an appropriate response
```

- 等价落点：[[GitHub Spec Kit]] 的 [[constitution.md]]、[[Kiro]] 的 steering documents；关键是约束**只存于一个持久位置**，而不是每次对话重复。
- 可进一步收紧与细化，并可搭配可复用 [[Skills]]、[[SOP]] 与结构检查使其可执行。

**关键解析**
- 从「口头约定」升级到「执行上下文」，本质是把架构纪律从**人的记忆**迁移到**每次生成都会加载的常设上下文**，消除时间压力下的遗忘窗口。
- 与 3.3.1 的 [[Standing Context]] 直接衔接：常设约束是避免每个特性 spec 重复写架构牢骚的主要手段。

> [!warning] 易错点/难点
> 原文两处 `config.yaml` 示例存在不一致（显式标注）：Listing 3.1 的 `rules.proposal` 有 3 条（失败路径、用户响应、状态码/消息/持久化），Listing 3.3 同名项目却压成 1 条 `Always ask about error handling for invalid inputs and an appropriate response`，且原文末行在文本层折行成两行。复习时应理解为「示例为演示而简化」，不要当成同一份配置的最终版本。
> 仅写进 `context` 仍属引导而非强制；要让边界真正 durable 且 verifiable，还需结构检查（见 3.3.2、3.4.1）。

---

##### 3.2.4 Intent Loss in Outcome Verification（p77）

**核心考点/知识点**
- 定义：规范声明了目标结果，却**没有定义证明结果达成的证据**。例如「访问短链重定向到原 URL」只是声明；可演示化要求任务清单强制确定性检查：创建短链 → 执行 `GET /abc123` → 断言响应状态 `302` 且 `Location` 头等于原 URL。
- 顺序要求（test-first）：任务清单必须要求**在实现生成之前先写测试** → agent 把捕获的意图转成确定性检查 → 运行并确认它**因行为尚不存在而失败（且是正确原因的失败）** → 才生成实现 → 再跑同一检查直至通过。
- 完成判据：**「之前失败的检查现在通过了」**，而不是「agent 说重定向已实现」。

**Listing 3.4 证明重定向行为的确定性测试（p78）**

```javascript
test("short URL redirects to original URL", () => {
  givenShortLink({
    code: "abc123",
    longUrl: "https://example.com/articles/sdd"
  });
  const response = GET("/abc123");
  expect(response.status).toBe(302);
  expect(response.headers.Location).toBe("https://example.com/articles/sdd");
});
```

- 证据形式不止测试：`curl` 命令、数据库断言、trace 查询、无障碍扫描都可；关键是**实现前定义、并作为完成门禁（[[Completion Gate]]）**。
- 持久化位置：OpenSpec `config.yaml` 的 `rules`、[[GitHub Spec Kit]] 的 [[constitution.md]]；长期应沉淀为可复用的验证 [[Skills]]，让 agent 学会「把规范转成确定性检查 → 排在实现前 → 用结果作完成门禁」。

**专栏：选择 HTTP 状态码是意图决策（p78）**

| 状态码 | 语义 | 对短链业务的影响 |
|---|---|---|
| `302` | 临时重定向 | 浏览器与搜索引擎每次仍回到短链服务 → 可统计点击、执行过期、日后改目标 |
| `301` | 永久重定向 | 浏览器缓存、搜索引擎把排名转移到目标站，重复访问可能永不再到服务 → **静默破坏点击分析** |

- 结论：`302` vs `301` 是**业务决策**，必须在规范编写期决定，不能由 agent 在生成任务或写测试时自行假设。若测试断言的 `302` 从未在规范创作期被决定（如 Listing 3.4），那就是 **Capture 流失在 Verification 阶段重现**。

**专栏：[[Reward Hacking]] 与 [[Reward Shaping]]（p79）**

| 概念 | 含义 | 本例 |
|---|---|---|
| Reward hacking | 满足设计拙劣目标的字面要求，却错过其目的 | 勾上「validation added」复选框即宣布完成 |
| Reward shaping | 把目标定义为「不真干活就难以满足的可观测结果」 | 提交 malformed URL → 断言校验响应 → 证明没有存储任何短链 |

- 核心句：**agent 针对我们给出的检查优化，而不是针对检查背后的意图优化**；弱点检查招来弱完成。教训不是 agent 不诚实，而是「凡可检查者即被优化」，所以检查必须编码真正想要的结果。

**关键解析**
- 验证流失常常是**上游流失的显影**：测试里凭空出现的 `302` 暴露了规范没记业务决策；因此归因时要区分「证据缺失」与「意图本就没捕获」。
- 把测试前置还能把「完成」从主观陈述变成可重复、可回溯的客观事件。

> [!warning] 易错点/难点
> 原文文本层存在明显病句（显式标注）：p79「they reward hack their way to satisfy it is to declare the work done」语法损坏，按上下文应为「agent 对弱检查的 reward-hack 方式就是直接宣称工作完成」，此处不代作者圆句。
> 易错：把「agent 后来补写了测试」当成满足 test-first；顺序错了就起不到把意图转成前置门禁的作用。

> [!question] 自测
> 为什么 `301` 会「静默」破坏点击分析？若 Listing 3.4 的 `302` 在规范里从未确定，按原书应归因到哪一类流失？用一句话区分 reward hacking 与 reward shaping。

---

##### 3.2.5 Fine-Tuning the SDD Workflow（p79）

**核心考点/知识点**
- 两问分离：第一问「当前特性怎么修」；更重要第二问「如何防止同一类缺口再发生」。
- [[Figure 3.3]] 把实现缺口反馈回 SDD 工作流中**丢失意图的那个阶段**，四类流失与四类修复一一对应：

| 观察到的缺口 | 归因（流失点） | 工作流微调动作 | 具体载体 |
|---|---|---|---|
| 缺失败路径／没问过期后体验 | Surfacing | 改进创作对话，下次自动提出缺失问题 | `config.yaml` rules、[[constitution.md]]、常设问题、skill |
| 需求含糊、细节被压成一句话 | Capture | 强化规范格式，精确记录决策 | Gherkin／Scenario 块、状态码、状态变更、可观测结果 |
| 行为对但架构边界塌了 | Construction | 常设约束 + 可复用技能/SOP + 结构检查 | 项目级 `context`、steering、结构校验 |
| 声称完成但无证据 | Verification | 确定性验证与完成门禁 | 前置测试、命令、契约检查、trace、hook |

- 具体转译：malformed URL 不只是校验 bug → 可能暴露工作流不询问无效输入；过期链接缺分支 → 失败路径未被系统化浮现；业务规则放错位 → 构造约束只是建议而非可执行上下文。
- 分层原则：**当前特性错了就修当前规范；同类错误很可能再现就改工作流**。改进必须落在允许意图逃逸的那一层，才叫 fine-tuning。

> [!info] 建议复习原书图表：第 80 页 - Figure 3.3（图题：实现缺口应反馈回 SDD 工作流中意图流失的阶段）
> 核心结论：四类表面相似的「实现不对齐」分别回指对话、格式、常设约束、确定性验证四个不同修点；只有把缺口送回它逃逸的那一环，微调才生效。

**关键解析**
- 这一步完成了从「修一个功能」到「把缺口变成学习信号」的转变：实现缺口成为改进 [[Intent Harness]] 的观测数据。
- 与 3.4 治理回路衔接：归因是 3.4.1 的工作，微调是 3.4.2 回路的第 4 步。

> [!warning] 易错点/难点
> 不要「一刀切」处理所有缺口：给 Surfacing 流失加测试、给 Verification 流失重写意图、给反复出现的问题一直逐份打补丁规范，都是**修错层**；标签本身没有价值，防止修错层才有价值（p83 重申）。

#### 3.3 Specifying thoroughly without creating markdown mountains（p81）

**核心考点/知识点**
- 矛盾张力：更强的规范能减少偏差（浮现缺失意图、更清晰约束构造、定义证明对齐的演示），但若每个特性都要手工重新发现并重写所有反复出现的问题，写规范就变成繁琐劳动，而**繁琐正是把人推回绕过规范的动力**。
- 破题：**特性规范只是被工程化上下文的一部分**。它只承载该特性特有的内容——用户需求、规则、边界、以及「此变更已对齐」的演示；不必承载跨系统通用的所有关注点。
- 三个派生小节分别回答：上下文由哪些部分组成（3.3.1）、四类修复各归何处（3.3.2）、投入强度如何取舍（3.3.3）。

**关键解析**
- 「写得充分」≠「写得长」：充分性由**意图不留给 agent invent** 决定，篇幅由**把跨特性关注点外置到常设上下文**压缩；两者不冲突。

> [!warning] 易错点/难点
> 把「彻底规范」误解为「每个 feature spec 都把所有架构、测试、安全条款复制一遍」，会直接制造 [[Markdown Mountains]]，反而提高绕过率——规范过长到无法评审时，工作流自己就产生了绕过压力（3.6.1 重申）。

---

##### 3.3.1 The specification is one part of the context（p81）

**核心考点/知识点**
- 在 [[Intent Harness]] 中，SDD 把意图操作化为规范；但规范只是 [[Execution Harness]] 上下文的一部分。承载**反复出现的关注点（recurring concerns）**的 [[Standing Context]] 有四类：

| 常设上下文形式 | 承载内容 | 原书示例／机制 |
|---|---|---|
| Project configuration（项目配置） | 跨特性的技术、领域上下文：技术栈、约定、架构约束 | OpenSpec `config.yaml`、[[GitHub Spec Kit]] [[constitution.md]]、[[Kiro]] steering |
| [[Skills]] | 可复用的工作模式 | test-first 实现、API 兼容性检查、负向路径校验、授权评审 |
| [[Hooks]] 与确定性检查 | 在固定工作流点自动触发，不依赖某份规范「记得写」 | **Claude Code hook：每次文件编辑后运行测试套件，确保所有测试通过** |
| [[Architecture Decision Records (ADR)]] | 应影响后续变更、但不必在每个特性文件里重复的设计决策 | 记录决策及其理由，供后续 agent/团队加载 |

- 目标：**在恰当时刻让相关上下文可用，而不要求作者手工复述**；由此规范可以既充分又简短、更易评审。

**关键解析**
- 这是「上下文分层」思想：特性级 = 变化点；项目级/技能级/钩子级 = 稳定点。稳定点只写一次，自动化保证它在需要时到场，避免每次手写带来的遗漏与不一致。
- Hooks 与前节「确定性证据」的差别：hook 是**触发机制**（自动在编辑后跑测试），证据是**判定内容**；两者结合才把验证从「自觉」变成「默认」。

> [!warning] 易错点/难点
> 常设上下文不是「把规范删薄」的借口：特性特有的规则、边界和演示仍必须写在特性规范里；外置的只是跨特性复用的部分。
> 若常设上下文本身不被 agent 加载（路径不对、未纳入执行上下文），分层就会变成「谁都没看见」，比写在特性 spec 里更危险。

---

##### 3.3.2 Separating the repairs（p81）

**核心考点/知识点**
- 四类 [[Intent Loss]] 的修复各自归属不同工作流部件（与 3.2.5 同源，此处按「修在哪里」复述）：

| 流失类型 | 修复归属 | 触发示例与具体动作 |
|---|---|---|
| Surfacing | 对话及塑造对话的文档 | 授权失败总被漏 → **Propose 步骤**必须问：谁可执行该操作、谁不可、拒绝访问时发生什么 |
| Capture | 规范格式 | 决策被压成含糊散文 → 格式强制要求 scenarios、examples、status codes、state changes、observable outcomes |
| Construction | 常设构造上下文 + 可复用 skills | agent 反复压塌边界 → 项目级约束与结构检查使边界 durable 且 verifiable |
| Verification | 确定性证据 | agent 无证明就报完成 → 任务清单在完成前强制要求 tests、commands、contract checks 等证据 |

**关键解析**
- 「分离修复」的操作价值在于**避免错配**：同一句「行为缺失」可能是没问、没记、结构错或没验，各自要改的制品（对话脚本 / 格式模板 / 项目约束 / 任务清单与门禁）完全不同。

> [!warning] 易错点/难点
> 修复归属错了会制造新债务：对话没问却去加测试，只会在错误答案上建立自动化；证据太弱却去重写意图，则根本没解决完成门禁问题。

---

##### 3.3.3 Invest where deviation is expensive（p82）

**核心考点/知识点**
- 投入强度按**比例原则（proportionality）**决定：权衡「偏差代价 × 关注点复发频率」，不必对所有关注点使用同一套重 machinery。

| 关注点 | 偏差后果 | 值得的投入 |
|---|---|---|
| 安全边界 | 数据泄露或错误授权 | 专属 [[Skills]] + 确定性检查 |
| 数据迁移 | 记录损坏或丢失 | 强演示（strong demonstration） |
| 受监管工作流 | 事后无法解释决策与验证方式 | 可追溯性（traceability） |
| 一次性、低风险格式改动 | 影响很小 | 不值得同等投入 |

- 比例原则**不应变成每个特性的负担**：团队把反复出现的高风险关注点**编码一次**，由工作流在相关处**自动施加恰当的严谨度**，作者路径保持轻量。

**关键解析**
- 与 3.3.1 呼应：严谨度由系统携带（skills/hooks/checks/standing constraints），而不是由每个特性作者自行判断；否则「按比例投入」会退化成每次都要重新做风险评估。

> [!warning] 易错点/难点
> 两个极端都要避免：对所有改动一刀切上重流程（诱发绕过），以及把高风险关注点交给作者临场自觉（诱发漏检）。判据是「偏差代价 × 复发频率」，而非「特性大小」。

> [!question] 自测
> 列出 4 种常设上下文及其各自承载的关注点；为什么 Claude Code 的「每次编辑后跑测试」属于 hook 而非 skills？安全边界与一次性格式改动应分别投入什么？

---

#### 3.4 Specification governance（p82）

**核心考点/知识点**
- 把 [[Intent Harness]] 内的 SDD 工作流**当作团队在构建的产品**：它有用户（表达意图的人）、有质量问题、有逃逸缺陷、有改进回路；输出不是直接写出的代码，而是帮助 [[Execution Harness]] 生成对齐实现的**持久、可执行上下文**。
- 出现实现缺口时，它既是生成代码的缺陷，也是**产出该上下文的工作流缺陷**；治理职责是追问工作流在哪一环没能承载意图。

**关键解析**
- 产品化视角带来两个转变：① 缺口可被度量与归因（缺陷泄漏）；② 改进以常规回路持续进行，而不是一次性大扫除。后文 3.4.1 讲归因，3.4.2 讲回路与指标。

> [!warning] 易错点/难点
> 治理对象不是「代码质量」也不是「文档排版」，而是**意图从人到持久上下文再到实现的传递链**；把治理做成规范格式审查会跑偏。

---

##### 3.4.1 Defect leakage and attribution（p82）

**核心考点/知识点**
- 借自软件质量的概念 [[Defect Leakage]]：缺陷逃逸到哪一步、本应在哪个阶段被拦下；SDD 治理用它来追踪 [[Intent Loss]] 的逃逸点。
- [[Attribution]] 映射表（症状 → 流失点 → 修复）：

| 观察到的缺陷症状 | 归因的流失点 | 应落的修复 |
|---|---|---|
| 缺失能力（missing capability） | Surfacing：创作对话没引出意图 | 改进创作对话／常设问题 |
| 行为含糊或不完整 | Capture：规范没足够清晰地保存意图（对话可能已问出） | 强化规范格式，精确记录决策 |
| 方案能工作但违反既定设计 | Construction：agent 忽略边界与约束 | 加强项目级约束、可复用 skills、结构检查 |
| 标记完成但仍过不了评审/测试 | Verification：工作流接受了 agent 声明而非确定性证据 | 收紧 [[Completion Gate]]：测试、命令、契约检查、trace、可重复证据 |

- 归因的目的**不是事后贴标签**，而是保证下一次改进落在**真正放任偏差逃逸**的那一段工作流；标签的价值在于阻止错误修复（不加无意义的测试、不重写本已正确的意图、不逐份补丁本该常设化的关注点）。

**关键解析**
- 这是一张「症状 → 根因 → 处方」的诊断表，可与 3.2.5 的四类修复表叠合记忆；3.4.1 新增的是**按可观察缺陷反推**的逆向用法，以及「防止修错层」的明确表述。

> [!warning] 易错点/难点
> 同一症状可能有不同根因，必须结合对话记录与规范文本判定：例如「测试断言了 `302` 但规范没定 `302`」表面是验证问题，实为 Capture 流失在验证阶段重现（p78 专栏）。
> 不要把治理做成追责个人；归因对象是**工作流环节**。

---

##### 3.4.2 The governance operating loop（p83）

**核心考点/知识点**
- [[SDD Governance Loop]]：把归因变成常规动作的轻量五步回路（Figure 3.4）；**第 1–2 步是内循环，第 3–5 步是工作流改进循环**。

```text
1. Observe：观察实现与规范/意图之间的缺口
   ↓
2. Correct inner loop：修规范 → 重新生成实现（对齐当前特性；有时需多个实例才看清意图流失）
   ↓
3. Attribute：把规范中的缺口归因到 SDD 工作流中意图流失的阶段
   ↓
4. Improve workflow：改进对应工作流（对话／格式／常设约束／确定性验证）
   + Backtest：例如对既往特性重跑改进后的创作对话，确认它现在能浮现此前漏掉的意图
   ↓
5. Confirm：当**同类缺口不再出现**时，才算改进被确认
```

- 节奏原则：不要试图一次修完所有意图流失问题（会与特性交付竞争、最终被放弃）；**健康模式是持续、小步、可归因的改动**，且回路规模**不随项目规模膨胀**——按影响灵活调节处理频率，形成改进 [[Intent Harness]] 的习惯，而不是另建一套平行官僚机构。

**专栏：真正重要的指标（MEASURES THAT MATTER，p85–p86）**

| 指标 | 定义 | 为何可信／信号含义 | 目标方向 |
|---|---|---|---|
| 不可靠：写规范耗时（time spent specifying） | 想法到规范文件的时间 | 快不等于有效（不对齐会把省下的时间花在纠偏）；慢也不保证对齐 | 不可单独作为 KPI |
| 不可靠：实现耗时（time spent implementing） | agent 实现所用时间 | 好规范可能因逐步核对里程碑与检查而**变慢**；vibe coding 快是靠跳过检查 | 不可单独作为 KPI |
| [[Time-to-aligned implementation]] | 单个特性从想法到**首个同时满足预期行为、构造约束、验证证据**的实现所需时间 | 必要但不足：快速达到对齐 ≠ 长期保持对齐 | 下降（且需维持采纳吸引力） |
| [[Alignment Regression]] | 随实现演进与新增特性，**已达成对齐被破坏**的频率 | 补上时间维度，观察系统增长时对齐能否保持 | 下降 |
| [[Specification Bypass]] | 未经规范、直接改代码的变更 | 少量在采用初期可接受；大量出现通常指向上游问题（规范过重、特性切块过大导致后续大量微修正） | 下降 |
| [[False-positive Completions]] | agent 报告完成、事后评审或测试却失败的特性占比 | 比例高说明完成门禁只信声明而非证明 | 下降 |

- 这些指标**起初都是手工定性观察**，远早于有工具自动度量；目标都是把它们往下压。

> [!info] 建议复习原书图表：第 84 页 - Figure 3.4（图题：SDD 治理运行回路）
> 核心结论：内循环「观察缺口 → 修规范并重生成」解决当前特性；外循环「归因 → 改工作流 → 同类缺口停止复发才算确认」把学习固化进 Intent Harness，避免一次性大清理。

**关键解析**
- 回路的确认条件极关键：**不是「改了工作流」就结束，而是同类缺口不再出现**；回测（backtest）是在历史特性上先验证改法，降低拿线上交付做试验的风险。
- 四项结果型指标从「单次速度」转向「对齐质量 + 保持能力 + 规范权威」，与 3.5 的两维属性互为佐证：bypass 高 → authority 掉；false-positive 高 / regression 高 → fidelity 或验证门禁出问题。

> [!warning] 易错点/难点
> 原文术语不一致（显式标注）：p85 定义为 `Time-to-aligned implementation`，p86 汇总句却写成 `time-to-aligned outcome`；两者指同一指标，笔记中统一用前者并标注后者为原文笔误/换名。
> 常见误用：把「写规范变快」当治理成功，或用「实现耗时」比较 SDD 与 [[Vibe Coding]]；原书明确两者都不可靠。
> 回路膨胀风险：把它做成重流程审批会与交付竞争而遭弃用；应保持轻量、小步、按影响调频。

> [!question] 自测
> 治理五步中哪两步属于内循环、哪一步提供「改进已生效」的确认条件？什么叫 backtest？四项结果型指标分别捕捉什么失效模式？为什么「写规范耗时」不可靠？

#### 3.5 How alive is a spec?（p86）

**核心考点/知识点**
- 判据：**规范只有在仍能用来引导系统时才 alive**；存在、甚至最近编辑过都不够。真正的问题是它是否还有足够的 **force（控制力）** 与 **truth（保真度）** 引导下一次变更。
- 两个决定属性：
  - [[Control Authority]]：规范驱动变更，还是只在事后记录变更；
  - [[Specification Fidelity]]：规范是否准确、充分地代表系统。

| 属性组合 | 是否可能 | 说明 |
|---|---|---|
| 有权威、不完备 | 是 | 所有变更都过规范，但规范留白太多，agent 仍替团队做重要决策 |
| 准确、无权威 | 是 | 代码改完后回写规范，适合作现状理解，却不是变更主机制 |
| 两者兼有 | 目标态 | 既说了算，又值得说了算 |

**关键解析**
- 两属性**相关但不等价**，失效方式不同、修复也不同：权威靠「变更是否先过规范」，保真度靠「规范是否准确且充分」；所以「保持规范更新」与「强制所有变更走规范」各自都只修一半。

> [!warning] 易错点/难点
> 不要把「最近更新过」当作 alive 的代理指标：事后同步能提升 fidelity，却完全可能 authority 仍为低。

---

##### 3.5.1 Control Authority（p86）

**核心考点/知识点**
- 定义：**改规范就能把系统按预期方向改动**时，规范拥有控制权威。实现中的行为变更先表达在规范里，规范位于代码**上游**：agent 读它、据它规划、据它生成、对照它验证。
- 丧失条件：代码可以独立移动。一次直接改代码即便很小、有用、甚至正确，也改变了**权威方向**——代码成了真正引导系统的制品；事后补写规范或许恢复准确，但它**没有驱动这次变更**，已从控制面降级为记录。
- 直接改代码的深层代价：工作流允许行为绕过规范，此后不能假设规范是系统行为的来源，agent 必须从规范、代码、评审意见、prompt 历史、人脑记忆混合重建意图，即 [[Context Debt]]。

**关键解析**
- 权威是**流程位置属性**而非文本质量属性：判断方法不是读规范写得好不好，而是问「上一次行为变更，是先改规范还是先改代码」。

> [!warning] 易错点/难点
> 「事后把规范补一致了」≠ 有权威；这恰恰是 3.5.3 中 [[Reconciled Specification]] 的定义。别用文档同步率掩盖绕过率（[[Specification Bypass]]）。

---

##### 3.5.2 Specification fidelity（p87）

**核心考点/知识点**
- 定义：规范**准确描述系统**的程度。高保真规范给 agent 与团队关于行为、约束、决策、证据的可靠理解；低保真规范留出过多推断空间。
- 两种失效方式：

| 失效 | 定义 | 典型表现 | 后果 |
|---|---|---|---|
| [[Staleness]]（过时） | 规范说了不再为真的事 | 描述了已改变的行为、漏掉代码里直接做的决策、保留旧理解 | **误导**：指向错误现实 |
| [[Incompleteness]]（不完整） | 不一定为假，但说得不够 | 「校验输入」未定义什么是无效；「限制访问」未定义谁允许谁拒绝；「重定向可用」未定义可观测证据 | **留白**：为 agent 即兴发挥留空间，不同运行可能产出不同实现，表面却都满足同一句模糊规范 |

- 与权威互相独立：禁止直改代码仍可能写出过薄的规范（**保住权威、丢掉意图**）；也可能靠代码后同步维持准确（**保住保真、丢掉权威**）。
- 原书凝练句：**权威确保规范说了算，保真确保规范值得说了算；alive 的规范两者都需要。**

**关键解析**
- 不完整的危害比过时更隐蔽：过时至少能被测试撞出来，不完整则让每次生成「看起来都合规」却互不相同的实现，直接对应 [[Underspecified Specification]] 与 [[Regeneration Test]]。

> [!warning] 易错点/难点
> 修复手段不同：过时靠对账/同步与重建上游流程，不完整靠更好的对话、更丰富的格式、常设构造约束、确定性验证（即提升 fidelity），**不是**靠更严厉地禁止改代码。

---

##### 3.5.3 The four states of specification（p87）

**核心考点/知识点**
- 矩阵坐标：**纵轴 = [[Control Authority]]（下低上高）；横轴 = [[Specification Fidelity]]（左低右高）**。团队可从任一状态出发，随工作流改进或漂移在状态间迁移。

| 状态 | 权威 | 保真 | 含义与典型场景 | 风险／价值 |
|---|---|---|---|---|
| [[Authoritative Specification]]（权威规范） | 高 | 高 | 驱动变更且忠实代表应用；行为变化全过规范，规范足够完备以约束 agent | **目标态**：「fix the specification, not the code」要守住的正是它 |
| [[Underspecified Specification]]（欠规范） | 高 | 低 | 驱动变更却没捕获足够意图 | **最具欺骗性**：流程看似纪律严明，agent 仍被迫补空白，生成结果不稳定 |
| [[Reconciled Specification]]（对账式规范） | 低 | 高 | 从应用反向工程得到，代码才是真正变更源 | 常见于 [[Brownfield]] 系统；有助于理解现状、影响分析、onboarding，但 agent 仍常需回看代码 |
| [[Decorative Specification]]（装饰性规范） | 低 | 低 | 既不驱动变更也不反映代码，无人敢依赖 | **可能比没有规范更糟**：它招来无法兑现的信任；由反复绕过且无有效对账回路造成 |

> [!info] 建议复习原书图表：第 88 页 - Figure 3.5（图题：规范的活度取决于控制权威与保真度）
> 核心结论：右上角 Authoritative 是唯一既「说了算」又「值得说了算」的目标态；左上 Underspecified 因流程看似规范而最易被误判为安全，右下 Reconciled 是 brownfield 的常见务实起点。

**专框：[[Regeneration Test]]（p89，检验欠规范）**

```text
丢弃当前实现 → 让 agent 从同一份规范重新生成 → 比较行为
若得不到相同行为 ⇒ 规范欠规范（underspecified）
禁止的修法：把规范改成「匹配 agent 刚生成的结果」
正确修法：保留高控制权威，通过更好对话、更丰富捕获、常设构造约束、
          确定性验证提升 fidelity，向 Authoritative 移动
```

**专框：Birgitta Böckeler 观察的三个 SDD 层级（p90–p91，https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html）**

| 层级 | 规范角色 | 与四状态的映射／退化方向 |
|---|---|---|
| [[Spec-first]] | 实现前创建，引导首轮构建；此后未必继续居于演进中心 | 仅初始构建有权威 → 随代码演进 decay 到 Decorative，或事后更新停在 Reconciled |
| [[Spec-anchored]] | 贯穿特性生命周期，与实现一同更新，持续作为团队与 agent 的参考点 | 以 Authoritative 为持续纪律；但因代码与规范都影响变更，规范一旦开始跟代码走，会滑入 Reconciled |
| [[Spec-as-source]] | 人类编辑的主制品，agent 从规范生成/更新实现；最强势（不允许直接改代码） | 靠禁直改保持高权威；但**只有维持 fidelity 才保持权威**，否则滑向 Underspecified |

**向 Authoritative 迁移（p90、p92）**
- 实践上很少一步到位：brownfield 常从 Reconciled 起步（先捕获现有行为）；greenfield 出现直接修复后也会暂时落入「先改代码、后补规范」的补丁态。
- 策略：**保持在矩阵右侧（先保 fidelity）再往上走（提高 authority）**；让规范权威的有无显式可见，以便纠偏，而不是假装规范永远权威。
- 具体动作：把新特性的变更先写进规范；brownfield 先恢复足够保真度再把后续变更导入规范；把每次直接修复视为「规范路径太重或工作流缺某类修复」的信号；高权威仍出偏差就补对话/格式/约束/验证。
- 评价 SDD 工作流时不只问「有没有规范」，而要问**首次实现生成之后规范还继续扮演什么角色**。

**关键解析**
- 四状态把 3.1–3.4 全部串起来：Surfacing/Capture/Construction/Verification 四类修复提升的是 **fidelity**；每一次把变更路由回规范而非直改代码提升的是 **authority**。规范变 alive 不是靠「更新一次」，而是靠工作流**越来越把它变成表达变更最容易、最可靠的场所**。
- 三层级则给出行业对照尺度：工具/团队的差异本质是规范在生命周期中占据的位置不同。

> [!warning] 易错点/难点
> 原文笔误（显式标注）：p92 写「avoid treating decorative specifications」，语法与语义均残缺，按上下文应为「避免最终落入/产出装饰性规范」，此处不代作者圆句。
> 原文链接 `https://martinfowler. com/articles/ exploring- gen-ai/sdd- 3-tools.html` 在文本层被插入空格，已按正常 URL 还原并标注。
> `Spec-as-source` 禁止直改代码**只保证权威、不保证保真**；别把「工具强制 spec-first/spec-as-source」当成 alive 的充分条件。
> 装饰性规范的危险在于「虚假可信度」：团队或 agent 一旦依赖它就会被误导。

> [!question] 自测
> 画纵轴 authority、横轴 fidelity 的 2×2，写出四态名称；哪一种最「具欺骗性」，为什么？Regeneration Test 的操作步骤与「禁止的修法」是什么？spec-first / spec-anchored / spec-as-source 各自退化到哪一态？

---

#### 3.6 Tooling landscape（p92）

**核心考点/知识点**
- SDD 工具在三个维度差异很大：**帮我们写什么（轻量 PRD → 详细用户故事/验收标准/设计说明/任务列表/架构决策 → 围绕规范构建完整发现与交付工作流）**、**对流程的强制程度（opinionated 程度）**、**规范在变更生命周期中保持核心地位的程度**。
- 打包形态也各异：**终端型（贴近仓库）**、**可视化编辑器或集成环境（捆绑编辑器+规范流程+coding agent）**、**MCP servers 或外部系统集成**、**插件到既有 coding agent 的 skills／工作流扩展**。
- 评价核心**不是打包方式**，而是工具能否帮助规范持续 alive：能否浮现意图、以足够保真度捕获、约束构造、要求证据、并让变更继续穿过规范而非绕过它。

**关键解析**
- 「能生成一份看起来漂亮的初始规范」只是起点； revision、常设上下文、验证、brownfield 采纳四项支持才决定长期价值。

> [!warning] 易错点/难点
> 别按「哪个工具生成的文档最长/最像模板」选型；应按 3.6.2 的八项准则对照团队系统、流程与采用阶段。

---

##### 3.6.1 Taxonomy of spec styles（p92）

**核心考点/知识点**
- 规范格式决定**意图能保留多少**以及 **agent 在执行中能多有效地使用这些意图**。[[Taxonomy of Spec Styles]] 从四个选择维度给工具定位（Figure 3.6）：**structure（结构）、location（位置）、granularity（颗粒度）、organization（组织）**；正文随后展开的维度还包括 **verifiability mechanism（验证机制）** 与 **scope of authorship（编写者范围）**。
- 这些选择进一步影响其他属性：structure × granularity → 可验证性、编写与评审难度；structure × location → 谁能编写规范。

| 维度 | 光谱两端／选项 | 取舍与后果 |
|---|---|---|
| [[Structure of Requirements]]（需求结构） | 自由形式自然语言用户故事与验收标准 ↔ [[EARS]]（约束语法）／[[Gherkin]]（示例与场景）↔ 机器可解析格式 | 越松散越易写但失败路径、状态变更、预期结果越易留解释空间；越结构化越能暴露缺失细节，机器可解析格式进一步减少 agent 解释，但主要便于工程师阅读且需学习语法 |
| [[Organization of Specs]]（组织方式） | 按特性（per-feature）／单一持续演进的系统文档／**混合（change-level + current-state）** | 按特性便于推理当前变更，却难看应用现状；单文档现状视图连贯，但随系统变重；混合通常最实用（变更级捕获意图 + 现状级供理解既有行为） |
| [[Granularity]]（颗粒度） | 刻意简略（留给 agent 从项目上下文/代码/约定推断）↔ 极详细（接近生成实现的粒度） | 简略减轻编写但放大 agent 擅自补白风险；极详细提高确定性却制造 [[Markdown Mountains]]；**正确颗粒度不是最大细节，而是足以保住「agent 不得自行发明」的意图** |
| [[Verifiability Mechanism]]（验证机制） | 主要靠人工评审 ↔ 生成测试/契约检查/脚本 ↔ 内嵌可执行检查或机器可解析格式 | 结构越强、颗粒度越细，越能直接转成确定性检查；声明（「重定向应可用」）不等于证据 |
| [[Scope of Authorship]]（编写者范围）与 location | 工程师在仓库内编写 ↔ 业务意图与技术细节分离、放在 backlog 等干系人已协作之处 | 僵硬、类代码的规范结构会排除产品、架构、安全、合规、支持、运维的意图；**意图并非只存在于工程**，把相关贡献者挡在门外会在 SDD 流程开始前就流失意图 |

> [!info] 建议复习原书图表：第 93 页 - Figure 3.6（图题：基于结构、位置、颗粒度、组织 four choices 的规范风格分类法）
> 核心结论：工具在结构/位置/颗粒度/组织上的定位会连锁决定可验证性、可编写性、评审难度与谁能参与；更结构化且更细的规范能更直接地转成确定性检查，而更刚性、类代码的结构会缩小可参与编写的人群。

**关键解析**
- 没有放之四海皆准的风格：小团队做单服务 vs 企业跨多系统协调需要不同取舍；分类法的价值是把「选工具」变成**显式权衡清单**，而不是采纳第一个能产出像样规范的工作流。

> [!warning] 易错点/难点
> 原文维度数不一致（显式标注）：p92 正文说 Figure 3.6 展示「four choices（structure、location、granularity、organization）」，但 3.6.1 实际设有 5 个小标题（STRUCTURE OF REQUIREMENTS、ORGANIZATION OF SPECS、GRANULARITY、VERIFIABILITY MECHANISM、SCOPE OF AUTHORSHIP），其中 location 在 SCOPE OF AUTHORSHIP 段内讨论；图 3.6 图像未出现在文本层，无法核对图上实际轴/维度，此处如实标注，不强行合并。
> 「颗粒度越细越好」是错的：过细既制造评审负担，又反过来制造绕过压力。

---

##### 3.6.2 Framework for evaluating tools（p95）

**核心考点/知识点**
- 八条评估准则——**不是打分卡，而是适配镜头（lenses）**，判断工具是否支持 living specifications：

| # | 准则 | 要问的问题 | 不满足时的后果／满足形态 |
|---|---|---|---|
| 1 | [[Top-level Steering Support]] | 能否表达项目/组织级指导，影响每份规范与实现？ | 缺失则架构约束、无障碍、安全、编码/测试标准都要逐 spec 重复 → 不一致、臃肿、漏意图；满足形态：project config、constitution、steering docs、rules、skills |
| 2 | [[Top-level View of Current State]] | 能否给出系统**当前状态**的有用视图（区别于变更历史）？ | 只有 in-flight change 级规范 → onboarding、影响分析、架构评审困难；agent 被迫读代码恢复现状，规范没尽到持久上下文职责 |
| 3 | [[Reasonable Granularity Defaults]] | 默认产出是否「人可评审、agent 可用」？ | 太薄 → agent 推断过多；太厚 → 评审维护困难；多数团队follow最省力的默认路径，故默认颗粒度决定成败 |
| 4 | [[Backlog Integration]] | 能否连到 Jira、Linear、Azure DevOps、GitHub Issues 等既有产品工作处？ | 意图早在进入 SDD 工具前就已形成（业务背景、约束、验收标准、边界、依赖、干系人讨论）；人工重造上下文正是意图流失点 |
| 5 | [[Multi-repository Support]] | 能否支持跨多仓库特性？ | 真实变更常横跨前端、多个后端服务、共享契约、基础设施代码、部署配置；单仓假设在企业架构下失效 |
| 6 | [[Brownfield Suitability]] | 是否假设 greenfield，还是能在既有代码库增量采纳？ | 多数系统先有代码后有规范；应支持从当前行为恢复、逐步建立规范、无需重写。**且 SDD 规范无广泛接受的标准，跨工具迁移大概率丢失结构与流程假设 ⇒ brownfield 适配通常比可移植性更重要** |
| 7 | [[Spec to Implementation Alignment]] | 提供什么来验证实现符合规范？ | 仅靠人工评审 vs 生成测试/契约检查/确定性命令；把 agent 完成声明当足够会重演 Verification 流失；按风险与偏差代价选择证据强度 |
| 8 | [[Extensibility]] | 团队从缺口中学到东西后能否定制？ | 应允许把学习编码为更好模板、更强格式、常设问题、可复用 skills、hooks、检查、集成；不可扩展会变成新的绕过压力源 |

- 目标不是找到「产出最详细文档」的工具，而是找到能帮助团队**表达意图、在实施全程保住意图、并随系统演进持续改进 SDD 工作流**的工具。
- 章末过渡：至今视角是单人/小团队，真实交付涉及多干系人、专门角色与领域专长，下一章需要团队共同表达意图、明确各角色协作与适配的规范格式，并持续微调 [[Intent Harness]]。

**关键解析**
- 八条准则与本章前文机制严格对偶：1→常设上下文、2→组织方式/现状视图、3→颗粒度与反 markdown mountains、4→Surfacing 上游、5→跨实现面协调、6→Reconciled 起点与矩阵右侧、7→Verification 门禁、8→治理回路的可编码性。复习时按这条对偶线回忆，不必死背八条。

> [!warning] 易错点/难点
> 准则不是得分越高越好的绝对排名：例如强观点工具（spec-as-source）换来高权威，但在需要非工程师参与或 brownfield 渐进采纳时可能成为摩擦源；准则要按团队系统、流程与采用阶段加权。
> 「可移植性」常被高估：原书明确指出 SDD 规范尚无广泛接受的标准，迁移工具会丢结构与流程假设。

> [!question] 自测
> 八条评估准则中哪三条分别直接对应「常设上下文」「确定性验证」「治理回路可编码」？为什么原书说 brownfield 适配通常比可移植性更重要？

---

#### 3.7 Summary（p97）

**核心考点/知识点**（含 p98 续页内容）

| 主题 | 复习要点（对应小节） |
|---|---|
| 过时机制 | 实现变更绕过规范即过时；直接修复只解眼前问题，把意图搬进代码、prompt、评审意见或记忆，而非回写持久规范（3.1） |
| 缺口即反馈 | 实现缺口是关于 SDD 工作流的反馈；先修规范对齐当前实现，反复出现的缺口还要改进放任意图逃逸的工作流（3.2、3.4） |
| 四类意图流失 | Surfacing / Capture / Construction / Verification，各需不同修复：更好的提问、更丰富的格式、更强的构造约束、确定性证据（3.2） |
| 充分而不臃肿 | 彻底规范 ≠ 每个特性 spec 重复所有关注点；把常设指导移入常设上下文、skills、hooks、checks、项目级约束，保持精确而不制造 markdown mountains（3.3） |
| 治理与归因 | 把偏差归因到意图流失点；目的不是给失败贴标签，而是让每个被观察到的缺口改进 [[Intent Harness]] 中正确的那一环（3.4） |
| 规范活度的定义（p98 续页） | 规范同时具备 [[Control Authority]] 与 [[Specification Fidelity]] 才算 alive：必须**驱动变更**且**忠实代表系统**，团队与 agent 才能安全地把它当作未来工作的主控制面（3.5） |
| 工具选型 | 按能否维持 living specifications 评估，而非初始文档详尽度（3.6） |

> [!note] 一页复习口诀
> 「**先改规范再改工作流**；**四流失 → 四修复**；**权威 × 保真 → 四状态，目标 Authoritative**；**五步回路靠同类缺口不再复发来确认**；**证据前置才算完成**。」

> [!warning] 易错点/难点
> p98 仅一页总结续页（印刷 p93），补齐第 6 条「控制权威 + 保真度」的完整定义；复习时不要把它当成新章节，它属于本节三.7 的收束。
> 全章最容易混淆的两组：① Surfacing（没问）vs Capture（问了没记全）vs Construction（记了但结构没约束住）vs Verification（没证据）；② Authority（谁驱动变更）vs Fidelity（描述是否准确充分）。

> [!question] 自测（合书复盘）
> 1. 用 URL 短链案例解释：为什么直接改代码让链接过期可能破坏「禁止 shortcode 重分配」？
> 2. 四类意图流失各举一个症状与对应工作流修复，并说出各自落在哪个文件/机制。
> 3. HTTP `302` 与 `301` 对短链业务有何不同？为什么它属于规范决策而非 agent 自行假设？
> 4. 什么顺序才叫 test-first 验证？什么是 reward hacking / reward shaping？
> 5. 写规范耗时、实现耗时为何不可靠？四项结果型指标分别是什么？
> 6. 治理五步回路如何确认改进生效？backtest 怎么做？
> 7. Control Authority 与 Specification Fidelity 的区别？四状态矩阵各是什么？Regeneration Test 怎么判、禁止怎么修？
> 8. spec-first / spec-anchored / spec-as-source 各自对应什么退化路径？
> 9. 常设上下文有哪四类？为什么它们能避免 markdown mountains？
> 10. 工具评估八条准则中，为何 brownfield 适配通常比可移植性更重要？

### Chapter 4: Collaborating Across Product, Architecture, and Engineering（p99）

> [!abstract] 本章主线
> 每个 [[Agent Session]] 都像一位「新入职者」：来了、干完活、离开，下一个会话对上一个会话学到的东西**毫无记忆**。一年 onboard 几位同事靠口耳相传尚可，「一天 onboard 多个 agent」则必须换机制。本章主张：[[Intent-Driven Development]] 是**协作型**工作，不仅要人之间协作，还要人与 agent 协作；[[Spec-Driven Development (SDD)]] 规范取代 [[Tribal Knowledge]] 成为团队传递理解的媒介，让 agent 几分钟内完成自我 onboard，而不用等待人的可用性。
> 核心论断：**各角色各自用 agent 提速只是个体加速，不会自动合成为团队加速**；只有把每个角色的专业能力组织进规范编写过程（[[Control Surface]]），瓶颈才从「人的同时在场」转移到「判断」。路径：4.1 四种协作模式及其瓶颈 → 4.2 三角色如何分别贡献 [[Standing Context]] 与特性级判断 → 4.3 用 [[SpecKit]] + [[Claude Code]] 团队重建 [[URL Shortener]]（两轮特性对比）→ 4.4 让框架适配组织既有流程 → 4.5 总结。
> 本章覆盖（原书 p99 列出 5 项）：用 SDD 优化团队与 AI agent 的生产力；协作模式与瓶颈；各角色的 standing context 与特性特定贡献；从零生长 standing context；用 SpecKit 团队构建 URL shortener。

> [!tip] 复习定位
> 本章是「从个人 SDD 走向团队 SDD」的架构章，按**四模式瓶颈表 + 三角色两栏贡献表 + SpecKit 命令映射表 + 两轮特性对比**四张表回忆，再把 `/speckit.constitution → /speckit.specify → /speckit.plan → /speckit.tasks → /speckit.implement → /speckit.converge` 这条命令链串起来。复习重点是「什么该写进 `constitution.md`、什么属于单特性 `spec.md`、什么该抽成可复用 skill」这条分层判据。
> 版本与语料提示：MEAP 版印刷页码 = PDF 页码 − 5（如 PDF p99 = 印刷 p94）；下方 `[!info]` 的「第 N 页」均指 PDF 页码。本语料文本层只包含 Figure 4.1–4.5 的**图题、不含图像本身**，且 Listing 4.5/4.6/4.7/4.9 为带 `...` 的节选；文中已逐处显式标注，不臆造图中细节或被省略的原文。

**核心考点/知识点**

| 观察维度 | 单人 SDD | 团队 SDD（本章目标） |
|---|---|---|
| 规范承载者 | 一人兼任产品、架构、工程 | 三角色各自向同一规范贡献专长 |
| agent 的 onboard 来源 | 个人脑中上下文 + 少量文档 | 规范（意图）+ 索引（代码、测试、安全、编码标准） |
| 提速形态 | 个体各自变快，不保证可组合 | 团队整体变快，且 agent 可自主执行 |
| 决定上限的因素 | 个人能力 | **人的可用性**（若每会话都需持续指导）vs agent 容量 |

> [!warning] 易错点/难点
> - 「每个角色都用上 AI 工具」≠ 团队提速：PO 用 agent 写更好的需求文档、开发用 agent 写功能、QE 用 agent 生成自动化套件，只是**各自更快**，若规范编写过程没有被组织起来，这些加速不会 compose。
> - 规范在 SDD 中同时承担两个角色：**意图记录**（为什么 shortcode 永不复用、为什么 URL 永久有效）与**应用索引**（指向相关代码、测试用例、安全指引、编码标准），后者正是 agent 自我 onboard 的入口。

---

#### 4.1 Moving beyond solo SDD: collaboration patterns（p100）

**核心考点/知识点**
- [[Solo SDD]] 对「一人身兼多职、懂构建也懂部署还懂产品」的个体是合法且高效的工作方式：过去因缺人力搁置的想法现在可以启动。
- 大多数人并非单人作战：项目涉及高度分化的专业角色。深谙投行与投资组合管理的 PO，**没理由为了参与规范编写去学 Git 基础**；基础设施专家读再多规范，也**无法代替 PO 回答业务行为的澄清问题**。
- 因此规范成为共同 [[Control Surface]]：每个专家只贡献自己领域的意图，合成 coding agent 构建满足全部视角的实现所需的完整上下文。
- 本章为聚焦协作模式，做一个**临时简化假设**：所有干系人愿意学习 SDD 工具，并在单个仓库中工作、规范与代码同址（co-located）；与既有 backlog、跨仓库架构产物的集成留待后续章节。

**关键解析**
- 团队 SDD 的设计目标不是把每个人都训练成全栈通才，而是**让专业分工原样映射到规范贡献上**，消除「转译」与「等待」两类损耗。
- 「规范与代码同址」是多数现有 SDD 框架的事实，却正是 4.1.2–4.1.5 四种协作模式演化的起点：工具布局决定了谁方便直接写规范。

> [!warning] 易错点/难点
> 不要把「单仓库 + 人人会用 Git/Markdown」当成 SDD 的**前提**，它只是本章为讲清协作模式而设的**教学假设**（原书 p105 明确声明后续章节会取消该限制）。误当成硬前提，会得出「PO 必须先学 Git 才能做 SDD」的错误结论。

> [!question] 自测
> 为什么「PO 用 agent 写需求 + 开发用 agent 写代码 + QE 用 agent 写测试」无法带来团队级提速？本章提出的替代做法是什么？

---

##### 4.1.1 Three roles at the specification surface（p101）

**核心考点/知识点**

| 角色 | 对应 SDD 阶段 | 贡献内容 | 典型细分/旁证 |
|---|---|---|---|
| [[Product Specialist]]（产品专家） | [[Discover阶段]] | 定义 **What**：建什么、给谁、为什么 | 可按业务线再细分 |
| [[Architect]]（架构师） | [[Design阶段]] | 定义 **How**：技术方案与边界 | 可按技术领域再细分 |
| [[Engineer]]（工程师） | [[Task阶段]] | 把工作拆成可执行任务，并定义**支撑 agent「完成声明」所需的证据** | 含开发、[[Quality Engineer (QA)]]、运维工程师，覆盖实现/测试/部署/运行 |

- 三角色在 [[Intent Harness]] 内互动、决策、编写规范；[[Execution Harness]] 消费规范并交回实现。
- 反馈可以**逆向**改善规范：例如 QA 发现 PO 的 [[Acceptance Criteria]] 不够精确，无法据以判定 agent 的完成声明，就把该问题回写进规范细化。

> [!info] 建议复习原书图表：第 102 页 - Figure 4.1（三类关键干系人在 Intent Harness 中参与规范编写的心智模型）
> 核心结论：产品/架构/工程三角色都在 **Intent Harness** 内共同产出规范，Execution Harness 只消费最终规范；规范编写阶段的反馈回路是三角色职责的一部分，而不是实现阶段才补的漏。

**关键解析**
- 这里按**责任（responsibility）**而非**岗位标题**划分：一个人可以戴多顶帽子，一个岗位也可以拆成多个专家；三角色之所以「足够」，是因为它们恰好覆盖「意图 / 结构 / 证据」三类不可省略的贡献。
- Engineer 一栏最容易被弱化：不只是「拆任务」，还要规定**什么证据算完成**（测试、覆盖率、质量门禁），否则 agent 的 completion claim 不可验证。

> [!warning] 易错点/难点
> 图 4.1 的图像未出现在 PDF 文本层，仅保留第 102 页图题与第 101/103 页正文描述；此处按正文与图题重述，不臆造图中箭头与布局。另注意 Engineer 是**集合名词**，QA 与 Ops 同属 Engineer，不要误以为 QA 是第四个与三角色并列的顶层角色（QA 在 4.2.3 中承担质量视角的 standing context）。

---

##### 4.1.2 Engineer as scribe（p103）

**核心考点/知识点**
- 起因：多数流行 SDD 框架把规范与代码一起放进源码仓库，工程师使用 Git 与 Markdown 编辑器最顺手，其他角色则面临工具门槛。
- 模式：**工程师充当书记员（scribe）**——收集 PO 与架构师输入，代他们把规范写入仓库。
  - PO 的输入来源：会议、需求文档、product backlog 任务；
  - 架构师的输入来源：设计文档、架构图、技术讨论；
  - 开发者转写成规范工件。
- 甚至连 Engineering 内部也会退化：开发者代写，QA 与 Ops 虽同样会用工具却把贡献交给开发者；**一旦出现一个书记员，其他人自然都改为通过他贡献**。

> [!info] 建议复习原书图表：第 104 页 - Figure 4.2（工程师作为产品专家与架构师的书记员）
> 核心结论：当 agent 提出澄清问题时，书记员只能凭**二手理解**作答，或暂停流程去逐级请示 SME；两条路都带来延迟与翻译中的意图流失，且持有意图的人可能从未直接接触规范。

**关键解析**
- 三重成本叠加：① **转译损耗**（业务意图经他人理解过滤后才进规范）；② **双重等待**（作者等 SME 澄清、SME 等作者排期）；③ **瓶颈绑定工程师可用性**（4.1 已指出团队上限会被人的可用性锁死）。
- 这是团队采用 SDD 时**可接受但不可持续**的起点：它解决了「工具门槛」，却制造了「组织瓶颈」。

> [!warning] 易错点/难点
> 该模式的隐蔽危害不是「写得慢」，而是**意图持有者与规范之间隔了一层人**：agent 问业务行为时，工程师若凭二手理解回答，规范就记录了错误意图；若停下来问 SME，规范编写队列就被阻塞。二者可能同时发生（原书明确写 "or both"）。正确方向是让每个角色**第一手**贡献规范，同时把工程师解放出来做自己的任务列表与质量证据工作。

---

##### 4.1.3 Passing the baton（p105）

**核心考点/知识点**
- 各角色原本的工作载体各不相同，但**不必放弃熟悉工具**（后续章节会讲 SDD 框架与 backlog、跨仓库架构工件的集成）：

| 角色 | 常用载体 |
|---|---|
| Product Specialist | Jira、Asana、Linear 等 product backlog |
| Architect | 团队 wiki / 内部文档站中的设计文档与架构图 |
| Quality Engineer | 与代码分离的测试计划 |

- 本章假设下采用 **Passing the baton（接力棒）** 模式：在 [[Feature Branch]] 上开始规范编写，每个角色提交自己的那一段，完成后通过 [[Pull Request]] 评审；每个角色就自己专业领域**直接与 coding agent 交互**，不再经由工程师转译。
- 具体推进：用现成的 Git PR 协作流程承载规范，把规范本身当作接力棒依次传递。

> [!info] 建议复习原书图表：第 106 页 - Figure 4.3（角色顺序贡献规范、以规范为接力棒）
> 核心结论：coding agent 加快了**每个角色各自那一段**的速度，但**每次交接都产生一条人工评审队列**，反而抵消了加速；同时 agent 实现规范极快，实现评审量迅速堆积，进一步加重各角色的评审负担。

**关键解析**
- 多特性并行时退化为「每个特性一个迷你瀑布」：以 URL shortener 为例，PO 刚写完 `shortcode expiry`（短码过期）就转去做 `custom shortcode creation`（自定义短码）；此时架构师发现过期特性的规范缺口，必须等已切换上下文的 PO 澄清；工程师再为技术问题重复一轮等待。
- 并行特性越多，上下文切换与等待越多；agent 只能压缩「写」的时间，**无法消除顺序交接引起的延迟**。实现完成后，每个角色还要按各自领域再评审一遍 agent 生成的实现。
- 结果：工作量从「等 agent 编码」转移到「等评审与澄清」；规范编写过程既未建立团队共享理解，也未沉淀为 [[Execution Harness]] 可长期使用的持久上下文。

> [!warning] 易错点/难点
> 接力棒解决了 4.1.2 的「转译失真」，却引入了**新的瓶颈：角色之间缺乏直接协作**。单特性串行时也许够用；一旦多个特性在飞，「每个角色都直接写了规范」并不等于「团队形成了共享理解」——评审队列与迷你瀑布会吃掉 agent 带来的全部吞吐收益。

---

##### 4.1.4 Mob authoring（p107）

**核心考点/知识点**
- 针对「交接是问题」的纠偏：**彻底取消交接**——所有角色在一台机器、一个会话里共同编写规范。
- 操作流程（1→5）：① 全体与 agent 共同对话 → ② 现场解答问题 → ③ 生成规范 → ④ 交给 [[Execution Harness]] → ⑤ 实现后重新集合评审、接受或纠正。
- 借用 [[Extreme Programming (XP)]] 的 [[Mob Programming]] 实践：全队同一时间、同一空间、在同一台电脑上做同一件事；一人开车（keyboard driver），其余人导航（navigator），角色频繁轮换；核心主张是「全员在场的成本由消除交接、误解与返工来偿还」。
- 这里把该实践从**写代码**迁移到**写规范**，产物是规范而非代码。

> [!info] 建议复习原书图表：第 108 页 - Figure 4.4（所有干系人在单一 agent 会话与单一机器上共同编写规范）
> 核心结论：所有角色同时在场使问题现场解决、**不形成评审队列**，但每次召集 mob 只能产出**一份**规范，吞吐受限于「全体同时可用」。

**关键解析**
- 频率错配是核心矛盾：若由人类工程师实现，每周一次规划会话攒出一批特性规范也许够用；但 Execution Harness 中的 coding agent **几分钟到几小时**就能实现完一份规范，为跟上执行速度必须大幅提高 mob 会话频率。作者认为这未必是坏事——团队的日常工作可能变成「协作编写规范并交给 agent 执行」。
- 现实约束：需要同地办公，至少要求所有人处于**相同工作时段**；瓶颈从「转译/交接」变成「**所有角色的同时可用性**」。

> [!warning] 易错点/难点
> 把 mob authoring 当成「终极模式」是常见误判：它用「强制同步」换掉了「队列」，在跨时区/异步团队中不可持续，且每次会话只产一份规范。真正的解法是 4.1.5：把**重复出现的约束编码为 standing context**，让 agent 在缺席角色的情况下代表其参与对话。

> [!question] 自测
> 依次说明四种模式各自的瓶颈：Engineer as scribe、Passing the baton、Mob authoring、Asynchronous contribution through encoded expertise。为什么 Figure 4.3 说 agent 加速反而让评审队列更严重？

---

##### 4.1.5 Asynchronous contribution through encoded expertise（p109）

**核心考点/知识点**
- 思路：不要求角色反复重述相同的约束、原则与评审标准，而是把这些**经常性贡献编码进 [[Intent Harness]] 的 [[Standing Context]]**；编写规范时 coding agent 用 standing context 引导对话，在场的人无需等齐所有角色即可继续。
- URL shortener 的三角色 standing context 实例：

| 角色 | 编码进 standing context 的规则 |
|---|---|
| Product Specialist | 目标地址（destination）必须是合法 URL |
| Architect | 所有数据访问必须走 [[Repository Layer]]，使存储实现细节保持抽象 |
| Engineer | 实现特性时 coding agent 必须遵循 [[测试驱动开发]]（TDD） |

- 双重减负：① 减轻 SME 的**规范评审**负担；② 相关 standing context 在规范编写阶段已并入规范，生成的实现更可能遵循各角色的经常性指导，使**实现评审**得以聚焦特性级细节（feature-specific nuances）。
- 异步 ≠ 不沟通：产品专家原本要花 1 小时评审「自己不在场时被写出的规范」并重申 URL 校验规则，现在这 1 小时可与架构师讨论真正的产品问题，例如**是否应该允许匿名访客创建短链**。
- 采用 SDD 的第 1 天可能没有 standing context，它是团队工作中**增量生长**出来的。

**关键解析**
- 这一步完成了关键的角色转换：人不再每次都「亲自发言」，而是把**专业判断编码成 agent 可执行的对话约束**；agent 在 Discover/Design/Tasks 对话中替缺席角色提问和把关。
- 从成本结构看，standing context 把「每次重复的评审/澄清成本」一次性摊薄为「一次编码 + 持续复用」，同时把人从体力性评审释放到高价值产品判断上。

> [!warning] 易错点/难点
> - standing context 不是「把所有规矩一口气写全」（4.2.5 明确反对 installed 式做法），而是随重复出现的问题逐步 earn。
> - 它不会消除人对**特性级真实决策**的参与：过期链接访客该看到什么、匿名访客能否建链，仍须人拍板。编码的是**不变式与mandatory 提问**，不是替人做产品决策。
> - 「异步贡献」依赖 agent 真会在对话中引用 standing context；若上下文未被加载或未被遵守，效果会退化为 4.1.2 的二手理解问题。

---

#### 4.2 Specifying as a team（p110）

**核心考点/知识点**
- 采用 SDD 之初：**既没有特性规范，也没有 standing context**。随着写规范，团队逐步分辨哪些细节属于 standing context、哪些只属于当前特性。

| 内容示例（URL shortener） | 归属 | 判据 |
|---|---|---|
| 每个用户界面都必须支持键盘可访问 | [[Standing Context]] | 适用于**每一个**特性 |
| 是否允许匿名访客创建短链 | [[Feature-Specific Specification]] | 只针对该特性的一次范围决策 |
| 应用采用无状态架构（基于可扩展性要求） | Standing Context（架构师可在首个特性前就写入） | 跨特性的架构约束 |

- 三角色贡献 standing context **没有固定先后顺序**；standing context 也**不必先于或后于**特性规范出现：架构师可能凭可扩展性要求一开始就定下 [[Stateless Architecture]]，而产品专家与工程师此时尚无可沉淀的经常性指导。

**关键解析**
- 分层判据在工程上等价于「**不变式 vs 范围决策**」：standing context 存放对所有特性为真的规则、词汇、强制提问、工程实践；单特性规格存放该切片的范围与取舍。
- 这种解耦让任何角色都能按自己的节奏沉淀经验，不必等「全员齐备」才开始写第一条规范。

> [!warning] 易错点/难点
> 把「某个特性的范围决定」误写进 standing context（例如把「本切片链接永久有效」写成「产品永不失效」），会导致范围一变就得反复修订 constitution，团队感觉「系统自相矛盾」。正确归属见 4.3.2 对 `SC-002` 与 `expiration` 的处理。

---

##### 4.2.1 Product specialist defines the what（p110）

**核心考点/知识点**
- 产品专家在写规范过程中，逐步识别出应进入 standing context 而非单特性规范的三类贡献（原书小标题 *STANDING CONTEXT: THE RULES, THE LANGUAGE, AND THE QUESTIONS*）：

| 类别 | URL shortener 具体条目 |
|---|---|
| ① [[Business Rules]]（业务规则） | `destination` 必须永远是合法 URL；短链**绝不能指向另一条短链**，因此解析永不链式或成环；**停止解析的短链是产品最严重的故障**，因为短链可能已嵌入无法撤回的已发布物料（广告、邮件、社交帖、印刷品） |
| ② [[Ubiquitous Language]]（业务词汇） | `destination` = 短链解析到的 URL；有了词汇即可用「destination 必须是合法 URL」「destination 不得本身是另一条短链」简洁表达规则 |
| ③ 强制提问（mandatory questions） | **谁使用这个能力？失败时发生什么（含面向用户的提示语）？明确哪些不在范围内？** |

- 词汇表源自 [[Domain-Driven Design (DDD)]]（Eric Evans）：业务使用的术语**原样**用于对话、文档与代码；DDD 的 [[Bounded Context]] 界定某模型与词汇的显式适用边界，二者可直接映射到 SDD。
- 当产品专家、规范、agent 与代码使用同一套术语时，翻译无损，产品专家才能真正**评审 agent 到底理解了什么**。

**关键解析**
- 三类贡献构成递进关系：**规则**规定不变量 → **词汇**让规则可精确且低成本地表达 → **强制提问**保证即使人不在场，agent 也会主动追问缺失的产品维度。
- standing context 的质量可由两个现象直接观测：agent 写出的**规范初稿**，以及它在 **Discover 对话中提出的问题**：

| standing context 状态 | Discover 对话的提问层次 |
|---|---|
| 有限 | 基础概念澄清：「campaign 是什么」「alias 由用户选还是系统生成」 |
| 成熟 | 真正的**产品决策**：「营销用户能否为 campaign 认领自定义 alias」「destination 被下架时访客该看到什么」 |

> [!info] 建议复习原书图表：第 111 页 - 侧栏 *Standing context: the rules, the language, and the questions* 与 *Ubiquitous language*
> 核心结论：产品专家对 standing context 的贡献不是需求清单，而是「规则 + 统一语言 + 必答问题」三件套；把 DDD 的 ubiquitous language 放进 standing context，才能让产品专家有效审核 agent 的理解而非重新解释业务。

**核心考点/知识点（特性级）**
- 产品专家的**特性特定贡献**是主导 [[Discover阶段]] 对话，定义 What。若写匿名短链创建时发现「每个特性都应声明是否允许匿名用户」，就把这一条补进 standing context 再回到特性规范——这是正常流程。
- 在「完善 standing context」与「推进特性交付」之间权衡是实务判断，但每次改进都是对未来规范的投资，否则同一个问题必须反复被记住并回答，且 coding agent 不会知道该问。

> [!warning] 易错点/难点
> 「失败路径与面向用户的提示语」是强制提问中最常被漏掉的一条：在 4.3.2 的 Discover 对话中，正是这条 standing question 让 agent 主动问出「destination 校验失败时用户看到什么消息」。若未编码，agent 往往默认给一个泛化错误，把产品体验决策悄悄 delegate 给实现者。

---

##### 4.2.2 Architect shapes the how（p112）

**核心考点/知识点**
- 架构师的 standing context 通常**初期厚重、随后趋稳**（与产品专家随新行为持续增长不同）。
- 两类standing context：

| 类别 | 具体内容 |
|---|---|
| 约束（Constraints） | 编程语言、协议版本；战略选择如**领域规则不依赖框架**、尽量避开重量级外部依赖，主要使用 [[Node.js]] 或 Python 内置模块 |
| 边界与接口（Boundaries） | 用产品专家的 ubiquitous language 定义 [[Bounded Context]]：`link management`（创建与管理短链）与 `link resolution`（重定向访客）作为独立能力、独立逻辑单元；内部边界上 `link resolution` 只能通过 [[Repository Interface]] 访问已存链接，不得直查数据库；跨系统边界上点击流写入 [[Analytics Database]] 用于报表，运营用的 URL 与 alias 数据留在 URL shortener 的 [[OLTP]] 数据库 |

- **上下文分级加载策略**（避免把全部 standing context 塞进每个特性的 context window）：

| 指导类型 | 适用范围 | 承载方式 | 原因 |
|---|---|---|---|
| shortcode 生成与缓存约束 | 特定代码目录 | 目录级 `AGENTS.md` / `CLAUDE.md` | 仅当涉及该目录代码时加载；改首页时不该塞入 |
| 日志等横切关注点（如「日志消息中绝不能出现敏感信息」） | 横跨 controllers / services / repositories | 按需加载的 [[Skills\|skill]] | 跨目录，folder-level 文件不适用；只在设计包含日志时加载 |

**关键解析**
- 架构师把「哪些约束全局生效、哪些只绑定某个边界、哪些是横切关注点」区分开，实质是在做**上下文窗口的路由与成本优化**：既保证规范初稿遵循架构，又不让无关特性背负冗余 token。
- 有了足够 standing context 后，架构师的**特性级角色**从「从零设计」转为「评审 agent 起草的架构选择 + 回答其提问」。例如首片切片中 standing context 定了分层与存储方式，但**alias 如何生成、新 alias 与既有 alias 碰撞时怎么办**仍需架构师在 [[Design阶段]] 对话中拍板。

> [!warning] 易错点/难点
> 不要把所有架构约束都堆进 `constitution.md`：4.2.2 明确给出目录级 `AGENTS.md`/`CLAUDE.md` 与按需 skill 两条分流路径；4.3.4 进一步指出通用架构原则应抽为跨项目 reusable skill，只留项目独有决策在 constitution。另注意「日志不打印敏感信息」属于 cross-cutting，不能错放进某个 folder-level 文件。

---

##### 4.2.3 Engineer authors the tasks（p113）

**核心考点/知识点**
- 工程师把产品专家的 What 与架构师的 How 转成 agent 可执行的任务列表，责任是**确保原始意图一路传导到实现**。
- standing context 贡献 = **任务列表的形状（[[Shape of the Task List]]）**，即每个生成任务列表都必须遵循的工程实践模板：

| 环节 | 具体要求（URL shortener 示例） |
|---|---|
| 验收测试先行 | 从产品专家的 [[Acceptance Criteria]] 生成可执行 **[[Jest]]** 验收测试文件，排在所支撑的实现任务**之前**，提供 outside-in 验证 |
| 实现方法 | [[测试驱动开发]]（TDD）：先写单元测试 → 看到因**正确原因**失败 → 再让它通过；从内向外驱动设计，同时遵守架构师的边界 |
| 完成判定 | 每个任务带一个或多个 **[[Completion Gate|checks]]**，agent 不能只口头宣称完成；检查项包括验收测试通过、[[Branch Coverage]]、linting、type checking |
| 覆盖率选择 | **分支覆盖率优于行覆盖率**：分支覆盖检验代码中的每一个决策，agent 更难用表面化测试刷过指标 |
| 提交断点 | [[Commit Checkpoint]]：仅在 checks 通过后才提交，使 commit history 成为「特性按何种顺序被构建」的证据，而非结尾的一次性快照 |
| 质量策略 | 质量导向工程师定义 [[Verification Strategy]]：哪些验收套件验证主业务场景、哪些提供回归保护；反复出现的缺口转化为未来 [[Discover阶段]] 的必问问题 |

- 特性级工作 = **任务列表评审**：检查完整性、排序、并行执行机会，以及是否能产出足够证据宣告完成（每条验收标准都有验收测试、用 TDD 实现、最终完成前满足所需分支覆盖率）；若有验收标准无法验证或漏掉质量门禁，先修订再开始实现。

> [!note] 关于人工代码审查（原书 p114 NOTE）
> **仍然需要人工代码审查**，本章没有任何内容取消它；任何声称可省掉人工审查的采用故事在此阶段都应被怀疑。目标是在每次评审中**发现更少的问题**（因为 standing context 与特性细节已提前阻断多类缺陷），而不是取消评审。

**关键解析**
- 「任务列表即控制面」：engineer 不亲手实现，而是通过**规定证据链**（验收测试 → TDD → 分支覆盖率 → commit 断点 → curl 验证）让 agent 的自证变得可审计。
- 把「反复在任务编写/实现中暴露的缺漏」回写为 Discover 阶段的必问问题，形成从实现端回流到需求端的预防机制，而不必在每个特性里重复踩坑。

> [!warning] 易错点/难点
> - **分支覆盖率 ≠ 行覆盖率**：行覆盖率可用「跑通主路径」轻易达标，分支覆盖会逼出每个 if/else 决策；4.3.2 中「规范要求 100% 分支覆盖却只有 80%」被当作**重大偏差**处理。
> - 任务列表里若**没有测试套件变更就不能算完整**（4.3.2 工程师 prompt 原话："A task list without test suite changes is incomplete"）。
> - 不要用「人工评审越来越少」证明 SDD 成熟；正确信号是「**单次评审发现的问题数下降**」，评审动作本身保留。

> [!question] 自测
> 为什么工程师的 standing context 要规定「验收测试排在对应实现任务之前」与「仅 checks 通过后才 commit」？分支覆盖率相对行覆盖率的优势是什么？

---

##### 4.2.4 Beyond the three roles（p115）

**核心考点/知识点**
- 同一「standing context + 特性特定细节」模式适用于三角色内部的各细分专业。以 [[Security Specialist]] 为例，其 standing context 要求：
  1. 创建短链前**每条 destination 都必须校验**；
  2. 重定向**仅限已批准 Web 目标**；
  3. **阻止重定向到未通过校验的目标**。
- 动机：缺少这些防护，URL shortener 就会成为等待滥用的 [[Open Redirect]]；所有涉及 link creation 的特性自动继承这些要求。
- 特性级动作：若某特性引入「基于入站 URL 的用户自定义重定向规则」，安全专家评审**规范、架构、任务列表、实现**四件套，判断既有 standing context 是否足够；若识别出新的经常性规则，则补入 standing context，供未来特性自动继承。

> [!info] 建议复习原书图表：第 115 页 - 侧栏 *SDD Across Teams*
> 核心结论：规模变化的只是**参与者范围**，协作形状不变——从本书前文的单人「戴所有帽子」，到本章小团队，再到后续章节的跨团队乃至 [[Intent-Native Organization]]，standing context 从「仓库里的一个文件」演化为**组织资产（organizational asset）**。

**关键解析**
- 安全专家的例子证明 standing context 不是三角色的特权，而是**任何专业视角都可挂载的横切贡献层**；「评审四件套 + 沉淀 recurring rule」是通用的专家介入协议。
- 从单仓库到组织级，机制的同构性（invariant）是：专家把重复判断编码成上游约束，agent 在下游自动继承。

> [!warning] 易错点/难点
> 安全约束若只写在某个特性的 `spec.md`，下一个涉及 link creation 的特性就会漏掉；必须放进 standing context 才能「自动继承」。同时注意 4.2.2 提到的分级加载：跨项目通用的安全/架构知识应进 skill，项目独有的才进 constitution。

---

##### 4.2.5 Standing context is grown, not installed（p115）

**核心考点/知识点**
- 反模式：为了尽早「一步到位」，在团队尚无足够经验时强灌大量 standing context → 记录下来的多是**基于假设（assumptions）而非证据（evidence）**的规则。
- 正确做法：**standing context 靠重复赢得（earned through repetition）**。一条业务规则、架构约束、评审提问或工程实践，应因为**反复帮助过团队**才成为 standing context，而非「觉得将来可能有用」。
- 判据：在反复遇到某一类问题之前，团队无法可靠判断拟记录的指导是否**正确、完整、甚至是否必要**。
- 操作起点：「从你已经知道的 standing context 开始，其余随团队经验自然生长」。

**关键解析**
- 这把 4.1.5 的「增量构建」落到治理原则上：standing context 是**经验沉淀的产出物**，而非项目启动时的配置文件；过早 installed 会累积未经验证的约束，反过来误约束 agent 与团队。
- 与 3 章「规范保持 alive」一脉相承：权威来自被反复验证并持续生效，而非来自被写下来。

> [!warning] 易错点/难点
> 「just in time 生长」不等于「永不主动写」：4.3.2 中每个角色都是在**即将用到某类规范工件之前**才补上对应 standing context，且架构师在第一特性前就可写入已确知的分层约束。区别在于**有证据/已知**与**凭空预装**。

> [!question] 自测
> 如何区分「该写进 standing context」「该写进单特性 spec.md」「该抽成 reusable skill」？请分别举出本章的一个具体条目。

---

#### 4.3 Hands-on: building the URL shortener as a team（p116）

**核心考点/知识点**
- 实操目标：在一个**全新仓库**里用 [[SpecKit]] 从零团队重建 [[URL Shortener]]；参与者轮流戴 [[Product Specialist]]、[[Architect]]、[[Engineer]] 三顶帽子，每顶帽子都同时添加 standing context 与特性特定规范。
- 三种组织方式：① 单人轮流扮演；② 约上同伴在共享机器上 **mob style** 单会话完成；③ 通过 Git server **异步**协作，每人拉 feature branch 贡献自己角色的部分。
- 三段式流程：① 安装配置 SpecKit 并将命令映射到 SDD 心智模型 → ② 构建首片切片、just-in-time 生长 standing context → ③ 添加第二特性，对比体验，验证 standing context 与规范的**复利效应（compounding effect）**。
- 配套代码仓库（书中 *COMPANION CODE*）：`https://github.com/intent-driven-dev/url-shortener-speckit`；提交历史与演练推进一致，**每条 commit message 都包含产生该轮代码的 prompt**。作者提醒：自己实操的结果可能完全不同，该仓库仅作一个可供检视的样例。

> [!warning] 易错点/难点
> PDF 文本层把配套仓库 URL 断行并夹入空格（`https://github. com/intent- driven-dev/ url-shortener- speckit`），这是 extraction 异常不是真实地址，上文已按正确拼写还原；同类断行还出现在 `https://github.com/github/ spec-kit` 与 `https://github. com/github/ spec-kit/ blob/main/ README.md`。

---

##### 4.3.1 Exercise Setup（p116）

**核心考点/知识点**

| 对比项 | 本书前文 URL shortener 实操 | 本章团队实操 |
|---|---|---|
| Coding agent | [[Codex CLI]] | [[Claude Code]] |
| SDD 框架 | [[OpenSpec]] | [[SpecKit]]（`https://github.com/github/spec-kit`） |
| 框架 standing context 载体 | `config.yaml` | `constitution.md` |
| 框架阶段流转 | Propose → Apply → Archive（[[Propose阶段]] / [[Apply阶段]] / [[Archive阶段]]） | 一组按序执行的 slash 命令 |

- **SpecKit 命令 → SDD 心智模型映射**（Figure 4.5）：

| SpecKit 命令 | SDD 阶段 / 角色 | 作用 |
|---|---|---|
| `/speckit.constitution` | 全程生效的 standing context | 建立/修订 `constitution.md`，参与每次对话 |
| `/speckit.specify` | Discover（What）／Product Specialist | 主导特性规范对话 |
| `/speckit.plan` | Design（How）／Architect | 产出设计工件 |
| `/speckit.tasks` | Tasks／Engineer | 生成任务列表供工程师评审 |
| `/speckit.implement` | 交接至 [[Execution Harness]] | agent 自主实现 |
| `/speckit.converge` | 收敛校验 | 对照规范检查实现并追加待办任务 |
| `/speckit.clarify` | 质量门（Discover 中） | 降低规范歧义 |
| `/speckit.checklist` | 质量门（`plan` 后） | 验证设计工件的完整性、清晰度、一致性 |
| `/speckit.analyze` | 质量门（`tasks` 后） | 检查所有工件间的对齐 |
| `/speckit.git.commit` | Git 扩展补充 | 按阶段逐次提交，形成 commit trail（每阶段一 commit） |

> [!info] 建议复习原书图表：第 117 页 - Figure 4.5（SpecKit 命令到 SDD 心智模型的映射）
> 核心结论：Discover（What）、Design（How）、Tasks 三段负责编写规范，然后交给 agent 自主执行，`constitution` 作为 standing context 贯穿所有对话；`clarify/checklist/analyze` 是插入各阶段的质量门，而 git 扩展把每个阶段固化为一个 commit。

**关键解析：为什么故意用中档模型（Sonnet 5 + high effort）**
- 写作时作者选用 **Claude Code + Sonnet 5、effort = high**，刻意不选更强的前沿模型（文中点名 Fable、Opus），目的是**靠上下文强度而非模型能力**得到对齐结果。
- 机理：更高能力模型会在 intent 只被部分说明时，凭高级训练中的假设自动补全缺失细节，产出「我们本想要的实现」；但那些假设**从未被写进规范成为指导未来工作的持久上下文**，规范不再是权威意图来源——这本质上就是 [[Vibe Coding]]。
- 反之，若是「单 prompt 解复杂编码任务、把多数设计决策交给模型」，更高 effort 可能有理，因为模型必须自己做更多推理；而在 SDD 中，这份推理已投资在**规范编写**阶段，实现阶段让 agent 再推一遍反而带来**过度工程（over-engineering）**而非忠实实现。
- 结论：**更强的模型与更高的推理预算应优先投在规范编写，而非实现**；这也是 token 预算分配的有效经验。练习阶段使用 **accept-edits 模式**以便审阅每一步改动，熟悉后再切 auto-mode。

**关键解析：安装与初始化命令（原样保留）**
- 写作时 SpecKit 版本为 **0.16.2**，用带版本标签的 pinned 命令安装（CLI 演进很快，实操须查最新文档）：

```bash
# Listing 4.1 使用 uv tool 安装指定版本
uv tool install specify-cli --force --from \
git+https://github.com/github/spec-kit.git@v0.16.2
```

```bash
# Listing 4.2 使用 pipx 安装指定版本
pipx install --force git+https://github.com/github/spec-kit.git@v0.16.2
```

```bash
# Listing 4.3 初始化项目仓库
specify init url-shortener-speckit --integration claude
```

```bash
# Listing 4.4 添加 SpecKit Git 扩展（原文排印位置异常，见下方 warning）
specify extension add git
```

- `specify init` 生成 `url-shortener-speckit/` 目录，其中 `.claude/` 存放 SpecKit 命令，`.specify/` 存放后续练习使用的 SpecKit 文件。
- Git 扩展的意义：**为每个特性建分支、每个 SDD 阶段后自动提交**，使一个特性的所有工件都留在自己的分支上直至合并；团队所有干系人在该专用分支上协作、评审，每次贡献都记为 Git commit。
- 启动 [[Claude Code]] 后执行 `/speckit.git.commit`。`.specify/extensions/git/git-config.yml` 中 auto-commit **默认关闭**，agent 会请求提交许可；初学时建议保持关闭以清楚感知被提交的文件，熟练后再开启。

> [!warning] 易错点/难点：原文排印/提取异常显式标注
> 1. **Listing 4.4 位置错乱**：p119 正文先写「我们安装的 Listing 4.4 中的 Git 扩展」，随后才给出 `/speckit.git.commit` prompt，但 `Listing 4.4 Add SpecKit Git Extension / specify extension add git` 的题注与命令却排在 **4.3.2 标题之后**（p119 后半）。这是原书/语料的顺序错误，逻辑上它属于 4.3.1 安装步骤，不要误以为 4.3.2 才开始装扩展。
> 2. 文中模型名「Sonnet 5」「Fable」「Opus」为 MEAP 写作时措辞，复习时应抓住「刻意选中档模型以验证上下文强度」这一方法而非具体型号。

---

##### 4.3.2 First slice: each role contributes its part（p119）

**核心考点/知识点**
- 第一片特性：营销用户提交一个 `destination`，收到本站域名下的短链；访问该短链即到达 `destination`。
- 策略：**just-in-time 生长 constitution**——每个角色在即将用它起草对应规范工件**之前**才添加自己的 standing context，以便观察 standing context 如何塑造对话。

**步骤 1：产品专家确立领域（`/speckit.constitution`）**

```text
/speckit.constitution I am building a URL shortener and at this point only want to
establish the business context. Our users are marketing teams sharing campaign
links. The business rules are that a destination must be a valid URL, a short link
that stops resolving is the worst failure this product can have because links are
embedded in published material we cannot recall, and a short link never points to
another short link, so resolution never chains or loops. The vocabulary includes a
short link, the shortened URL we issue, a destination, the original URL it points to,
an alias, the path segment that identifies a short link, and a campaign, the
marketing initiative a link belongs to. Every specification must state who the
capability serves, the behavior on the failure path including the user-facing
message, and what is explicitly out of scope.
```

- 术语表逐条定义：`short link`（我们签发的缩短 URL）、`destination`（它指向的原始 URL）、`alias`（标识短链的路径段）、`campaign`（链接所属营销活动）。
- **故意只写业务上下文**，架构与实现方法留到后续角色阶段再补。
- 生成的 `.specify/memory/constitution.md` 节选（Listing 4.5）：

```markdown
<!--
Sync Impact Report
- Version change: none → 1.0.0 (initial ratification)
- Modified principles: n/a (new document)
- Added sections: Core Principles (I-IV), Domain Vocabulary, Specification
Requirements, Governance
- Follow-up TODOs: none — this pass establishes business context only; no
engineering/technical
principles (testing, architecture, deployment) are defined yet and should be
added in a future
amendment once technical direction is set.
-->
# URL Shortener Constitution
## Core Principles
### I. Serve the Campaign Link Lifecycle
This product exists to let marketing teams create and share short links for
campaigns.
The primary user is the marketing team member creating or...
### II. Resolution Reliability Above All (NON-NEGOTIABLE)
A short link that stops resolving is the worst failure this product can have,
because
short links are embedded in published material (ads, emails, social posts,
print)...
```

- 关键结构：**[[Sync Impact Report]]** 记录版本变更（none → `1.0.0`）、新增章节、后续 TODO；原则 `II` 标注 `(NON-NEGOTIABLE)`。此时 agent 回复「改动已 staged 但未提交，auto-commit 默认关闭，是否提交？」——审阅后回答 `yes`，仓库回到干净状态。

**步骤 2：产品专家主导 Discover（`/speckit.specify`）**
- **新开 Claude 会话**，刻意只用业务语言，不提 routes、services、tests、coverage，让这些关注点在后续阶段「在没有我们点名的情况下自然出现」。
```text
/speckit.specify Help me specify the first slice of the URL shortener where a
marketing user submits a destination and receives a short link on our domain, and
visiting the short link reaches the destination. Ask me questions, one at a time, to
clarify scope before drafting.
```
- agent 逐个追问：是否对匿名开放？destination 校验失败时用户看到什么消息？短链是否永久有效？其中**失败路径问题正是由 standing questions 触发的第一次生效**。
- 为聚焦学习 SpecKit 与协作流程，选最简单答案：允许匿名访问、系统生成 shortcode。
- Git 扩展自动创建特性分支（形如 `001-short-link-creation`），该特性全部工件在合并前都留在此分支；`specify` 在项目根下创建 `specs/001-short-link-creation/`，内含 `spec.md`、`checklists/requirements.md` 等。

> [!info] 建议复习原书图表：第 123 页 - Listing 4.6（`specs/001-short-link-creation/spec.md` 节选）
> 核心结论：规范强制包含 Constitution Compliance、User Scenarios & Testing、Requirements、Success Criteria 四段；可量化成功标准写出 **SC-001 提交后 5 秒内拿到可用短链**、**SC-002 100% 成功创建的短链在后续每次访问都永久重定向到精确 destination**，把「永久有效」变成了可验证断言。

```markdown
# Feature Specification: Short Link Creation and Resolution
**Feature Branch**: `001-short-link-creation`
**Input**: User description: "a marketing user submits a destination and receives
a short link on our domain, and visiting the short link reaches the destination"
## Constitution Compliance *(mandatory)*
- **Served**: Marketing team members creating short links for campaigns
(submitting the destination), and end-clickers who follow a published short link.
## User Scenarios & Testing *(mandatory)*
### User Story 1 - Create a short link for a destination (Priority: P1)
A marketing team member has a destination URL (e.g., a landing page for a
campaign) and wants a short link on the product's domain that they can publish in
ads, emails, or social posts.
**Acceptance Scenarios**:
1. **Given** a marketing user has a valid destination URL, **When** they submit
it for shortening, **Then** the system returns a short link on the product's
domain with a unique alias.
---
### User Story 2 - Visit a short link and reach the destination (Priority: P1)
### Edge Cases
- What happens when the destination URL is well-formed but points to a ...
## Requirements *(mandatory)*
### Functional Requirements
- **FR-001**: System MUST accept a destination URL from a marketing user and,
when valid, return a short link consisting of the product's domain plus a system-
generated alias.
- **FR-002**: System MUST generate an alias that is unique among all currently
issued short links.
### Key Entities
- **Short Link**: The record created on submission; consists of an alias and the
destination it maps to, plus a creation timestamp. Not tied to any user account
in this slice.
- **Destination**: The full URL a marketing user wants to shorten; validated for
well-formedness and scheme before a short link is issued.
## Success Criteria *(mandatory)*
### Measurable Outcomes
- **SC-001**: A marketing user can submit a destination and receive a working
short link in under 5 seconds.
- **SC-002**: 100% of short links created successfully continue to redirect to
their exact destination on every subsequent visit, indefinitely.
## Assumptions
```

- **分层判据的实战演示**：「本切片链接永久、expiration 不在范围」应写入**本特性的 out-of-scope 段**，**不写进 constitution**。因为 constitution 只放对所有特性为真的 [[Invariant]]，而「links never expire」并非产品不变式（后续 4.3.3 就做了过期特性），只是本切片范围。放错层级会导致范围每次演进都要修订 standing context，制造「系统自相矛盾」的错觉；放对层级则范围只按特性逐份增长。
- 提交（`/speckit.git.commit`）；团队练习时这是第一个天然的**交接点**：把分支推到 Git server，让同伴拉取并戴架构师的帽子。

> [!warning] 易错点/难点
> - Listing 4.5、Listing 4.6 均原样带 `...` 节选省略（如 `The primary user is the marketing team member creating or...`、Edge Cases 条目被截断、`## Assumptions` 后无内容），属**原文节选截断**而非语料丢失，不要补造被省略条目。
> - 「short link 停止解析是最严重故障」（constitution 原则 II）与「本切片明确不做过期」不是同一层级：前者是产品级不变式，后者是切片范围；到 4.3.3 引入刻意过期时，靠「访客体验」这一产品决策化解张力，而非改掉原则 II。

---

**关键解析**
- 本切片演示了 standing context 的**即时性因果**：每次先在 constitution 写入一类规则，再让 agent 起草对应工件，因此可以清楚看到「业务规则/必答问题 → Discover 提问」「分层约束 → plan 工件」「Jest/100% 分支覆盖/curl → tasks.md 完成证据」的传导链。
- 每个逻辑步骤都**新开 Claude 会话**，说明规范与 constitution 已能脱离单次对话记忆承载意图；Git 扩展逐阶段 commit 则提供可回退的安全网，使「修上游工件 → 重生成下游」在团队交接中可操作。

**步骤 3：澄清歧义（`/speckit.clarify`）**
- p124 示例：agent 针对系统生成 alias 的**字符集与长度**发问，因为「产品域名（每条短链的前缀）已存在」但 alias 规则未定：
```text
Question
What character set and length should the system-generated alias use?
Why it matters
Determines link length, guessability, and what counts as a valid alias
Recommended
Option A. A short mixed-case alphanumeric alias is compact and URL-safe
+--------+-----------------------------------------------------+
| Option | Description                                         |
+--------+-----------------------------------------------------+
| A      | Mixed-case letters + digits, fixed length 6-8 chars |
| B      | Lowercase letters + digits, fixed length 6-8 chars  |
| C      | Digits only, variable length                        |
| Short  | Different answer (<=5 words)                        |
+--------+----------------------======-------------------------+
Reply with A, B, C, "yes", or your own short answer.
```
- 回答记录在 `spec.md` 的 `clarifications` 段下；可提交后再进入下一阶段。
- 注：原文 ASCII 表格底边框出现 `======` 断裂字符，属原书/文本层排印瑕疵，按原样保留，不作为有效表格语法解读。

**步骤 4：架构师编码约束，再进入 Design（`/speckit.constitution` → `/speckit.plan` → `/speckit.checklist`）**
- **新开会话**，在 Design 对话前补架构 standing context：
```text
/speckit.constitution Add the architecture context. The application is built with
JavaScript and Node.js. The system separates link management, which covers
creating and administering short links, from link resolution, which covers
redirecting visitors. These are distinct capabilities with their own modules. A
feature’s design places its work within them rather than blurring across them.
Routes stay thin, behavior lives in services, domain rules stay framework free, data
access goes through repositories, and the application avoids major external
dependencies. It relies on built-in Node.js modules and JSON file storage behind
the repository layer. Testing tools are the accepted exception. Follow standard
.gitignore practices for Node.js projects. Design questions that these constraints do
not settle should be clarified with the architect rather than being decided in the
session.
```
- 关键约束清单：JavaScript + Node.js；`link management` 与 `link resolution` 分属不同模块，特性设计必须落在其中之一而**不得跨模块混淆**；thin routes / 行为在 services / 领域规则无框架 / 数据访问经 repositories；避开主要外部依赖，仅用内置 Node.js 模块 + repository 层背后的 **JSON 文件存储**；**测试工具是唯一豁免**；遵循 Node.js 标准 `.gitignore`；上述约束未裁定的设计问题**必须与架构师澄清，禁止会话内自决**。
- `constitution.md` 版本递增（Listing 4.7）：
```markdown
<!--
Sync Impact Report
- Version change: 1.0.0 → 1.1.0
- Follow-up TODOs: none — architecture principles are now established; testing
discipline
and deployment principles remain deferred to a future amendment.
-->
# URL Shortener Constitution
### VI. Layered Architecture (NON-NEGOTIABLE)
The codebase MUST follow a strict layering discipline:
### VII. Minimal External Dependencies
The application MUST avoid major external dependencies...
```
- 提交（git 扩展会提示，或手动 `/speckit.git.commit`）；**逐次 commit message 值得回看**，既是旅程评审线索，也使出错时可 `revert` 到某一步重试。
- **新开会话**运行 `/speckit.plan`：无需提及特性名，因当前位于特性分支，SpecKit 自动识别。生成的工件（Listing 4.8）：
```text
data-model.md
plan.md
quickstart.md
research.md
contracts/
```
- 紧接质量门：`/speckit.checklist architecture max 5 points`。它校验 plan 工件的**完整性、清晰度、一致性**，生成如 `architecture.md` 的检查清单；**清单文件的长短是 standing context 是否有效引导 agent 的间接指标**——constitution 年轻时暴露真实缺口属正常，成熟后设计工件会自带答案、清单变短。练习为演示限 5 条，不带参数运行可看到针对规范的完整问题集。
- 逐条消解清单：`Help me work through the checklist document by asking me questions one at a time`，答案折回 plan 工件后提交。

**步骤 5：工程师定义任务列表形状，生成并分析任务（`/speckit.constitution` → `/speckit.tasks` → `/speckit.analyze`）**
- **新开会话**，一次性补上工程 context 与质量 context：
```text
/speckit.constitution Add the engineering context. Every task list begins with
acceptance tests derived from the specification’s scenarios. These tests are placed
ahead of the implementation tasks they support. Implementation follows a test
driven approach. Each test is written first, seen to fail for the right reason, and
only then made to pass. Testing uses Jest. The completion checks require the test suite
to maintain 100% branch coverage, with line coverage being informational only. A
task list without test suite changes is incomplete. Also add the quality context.
After implementation, every user facing behavior is confirmed with curl commands
against the running application. This confirmation is a completion check that is
captured as a task in the task list, not an informal step.
```
- 硬指标汇总：**[[Jest]]**、**100% [[Branch Coverage]]**（line coverage 仅供参考）、验收测试取自 spec scenarios 且排在实现任务前、**TDD「先写 → 因正确原因失败 → 再转绿」**、无测试套件改动的任务列表不完整、**`curl` 对运行中应用验证每个面向用户的行为且必须作为任务列表中的一条完成检查**。
- **新开会话**运行 `/speckit.tasks`，检查 standing context 对草稿的引导效果。Listing 4.9 节选：
```markdown
---
description: "Task list template for feature implementation"
---
# Tasks: Short Link Creation and Resolution
**Input**: Design documents from `/specs/001-short-link-creation/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/,
quickstart.md
## Phase 1: Setup (Shared Infrastructure)
- [ ] T001 Create project directory structure per plan.md: `src/routes/`,
`src/services/`,...
## Phase 2: Foundational (Blocking Prerequisites)
## Phase 3: User Story 1 - Create a short link for a destination (Priority: P1)
🎯 MVP
## Phase 4: User Story 2 - Visit a short link and reach the destination
(Priority: P1)
## Phase 5: Polish & Cross-Cutting Concerns
## Dependencies & Execution Order
### Phase Dependencies
### Within Each User Story
### Parallel Opportunities
- T003, T004 in Setup can run in parallel
- T006, T007 in Foundational can run in parallel (different files); T005 is
independent of both and can also run in parallel
```
- 分段结构：Phase 1 Setup（共享基础设施）→ Phase 2 Foundational（阻塞性前置）→ Phase 3 User Story 1（P1，🎯 MVP）→ Phase 4 User Story 2（P1）→ Phase 5 Polish & Cross-Cutting Concerns；并显式列出 **Phase 依赖、Story 内顺序、可并行机会**（Setup 中 T003/T004 并行；Foundational 中 T006/T007 不同文件可并行，T005 与二者均独立也可并行）。
- `/speckit.analyze` 做跨工件对齐检查：例如架构师在 `plan` 中选了 **Node Test**，而工程侧已把 **Jest** 定为全公司工具，`analyze` 会标出该冲突，使团队在**实现开始前**对齐，随后提交。

**步骤 6：交给执行承载层，跑收敛循环（`/speckit.implement` ↔ `/speckit.converge`）**
- 至此一直在 [[Intent Harness]]；**新开会话**运行 `/speckit.implement`，把持久上下文交给 [[Execution Harness]]，agent 按任务列表工作并返回完整实现。
- 运行 `/speckit.converge` 依据所有工件评估代码库并追加待办任务。作者的真实例子：`quickstart.md` 仍写 Node tests 而非 Jest（已过时），同时补了一条此前遗漏的「在仓库根创建 `README.md`」任务；converge 更新 `tasks.md` → 再跑 `implement` → 再跑 `converge`，直到输出：

```text
Converged — the implementation satisfies the spec, plan, and tasks.
```
- **实践规则：`implement` 与 `converge` 循环执行，直到 `converge` 报告 converged**。因前期认真建立 standing context 并在实现前评审规范工件，本例 converge 只识别出少量问题。

**步骤 7：人工评审、按级别回退、合并**
- 仍须**人工代码审查**；首片特性 constitution 才几小时大，出现少量轻微偏差属预期：
  - **轻微偏差**（如 `README.md` 缺一条文档说明）→ 把缺失指导写入下一特性，使其进入 standing context；
  - **重大偏差** → 利用 Git commit history **完全回退到最初出问题的时点重做**：
    1. 架构师在 `plan` 漏了重大设计决策 → 任务列表漏掉关键能力 → 回退到 plan 阶段、修订工件、重新生成下游 tasks 与实现；
    2. 实现偏离是因为规范约束不足 → 例：**规范要求 100% 分支覆盖，实际仅 80%** → 先补强 constitution 与/或 spec 的缺失约束，再重新生成实现。
- 铁律：**绝不绕过规范直接改代码**；先修规范再重生成，保证规范始终是权威意图来源。每次「修规范 + 重生成」仍坚持**每个逻辑步骤新开会话**（不受 context window 与旧会话细节绑定），Git commit history 充当可回退的安全网。
- 所有角色完成评审后提交并合并到 `main`；团队练习可提 [[Pull Request]] 合并。

> [!warning] 易错点/难点
> - 分支覆盖率 80% vs 规范 100% **不可直接给 agent 下一条「补测试到 100%」的临时 prompt 了事**：那是Specification Bypass；正确顺序是补强 constitution/spec 再重生成。
> - `constitution.md` 是**按特性阶段迭代升级的版本化文档**（`1.0.0` → `1.1.0` → …），每次修改都带 Sync Impact Report；不要把它当一次性静态配置文件。
> - `checklist` 清单长短是 standing context 质量的**间接信号**，不是质量目标本身；为追求「清单变短」而删检查项属于反向优化。
> - Listing 4.7、4.9 均带 `...` 节选截断；Listing 4.8 的题注写「plan 命令生成的工件列表」，而命令 `/speckit.checklist architecture max 5 points` 紧邻其前出现，阅读时注意区分「plan 的产物」与「checklist 的产物 `architecture.md`」。

> [!question] 自测
> 第一片完整命令链是什么？「links are permanent / expiration out of scope」为什么写进 `spec.md` 而不是 `constitution.md`？当分支覆盖率只有 80% 时的正确处理顺序是什么？

---

##### 4.3.3 Second feature: link expiration（p131）

**核心考点/知识点**
- 第二特性（首片中被明确 out of scope）：营销用户创建短链时可设**过期日期**；日期过后短链**不再重定向**。
- 与首片的显著对比——**我们带进会话的东西少得多**：

| 已有 standing context / 工件 | 直接替我们回答了什么 |
|---|---|
| `constitution.md` 中的业务词汇 | `destination`、`alias`、`campaign` 等无需重新解释 |
| 模块边界、分层约束、repository 层 | 设计问题已有答案，不必重新裁定 |
| 工程 completion goals（Jest、100% 分支覆盖、curl 验证） | 「完成」的标准已定义 |

- 因此**本轮不需要更新 constitution**，standing context 已足够让 agent 协助起草规范：
```text
/speckit.specify Help me specify link expiration where a marketing user can set an
expiration date when creating a short link, and a short link past its expiration no
longer redirects. Ask me questions, one at a time, to clarify scope before drafting.
```
- 访谈**更短、问题更锋利**：agent 主动问「访客访问已过期短链时应该看到什么」。它依据 standing context 知道「链接无法解析是产品最严重故障」；由于过期是**刻意**停止重定向，对话自然聚焦于**访客体验**，而不是接受一个泛化的失败。这正是 standing context 代表缺席的产品专家把 Discover 对话导向真正产品决策的实证。
- 后续按第一特性的同样流程实现，但人工介入显著减少。

**关键解析**
- 复利效应的可观测指标：① 不再修订 constitution；② 访谈轮次减少；③ agent 提问从「基础概念」上移到「产品决策」；④ 人工投入总量下降且性质从**effort（费力补齐）变为 judgment（做判断）**。
- 这也是检验 standing context 是否「长对」的行为级测试：不是看文档多长，而是看**下一特性需要人说什么、问什么**。

> [!warning] 易错点/难点
> 注意表面张力：constitution 原则 II 说「短链停止解析是产品最严重故障（NON-NEGOTIABLE）」，而本特性**故意**让短链过期后停止重定向。原书的处理不是推翻原则 II，而是借「访客体验」的产品决策区分**非预期解析失败**与**刻意过期**；若把两者混为一谈，要么误把过期判为违反宪法，要么弱化「解析可靠性至上」这条不变式。另，p122 已明确「links never expire」不是产品不变式，故 4.3.3 新增过期特性**不构成自相矛盾**。

---

##### 4.3.4 Reviewing the constitution（p132）

**核心考点/知识点**
- 做完两个特性后端到端重读 `constitution.md`，会发现架构师的大部分 standing context **其实与 URL shortener 无关**：分层、thin routes、业务逻辑放 services、领域规则无框架、数据访问经 repositories，都是团队在**许多项目**中复用的模式；明天另起一个仓库，这一节几乎可以原样复制。
- 结论：这类知识应属于**可复用 [[Skills]]（reusable skill）**而非每个项目的 constitution：
  - skill 在 [[Design阶段]] 加载架构师的 standing context；
  - 一套架构指导跨项目复用，且只需**在一处演化**，不必复制到每个仓库；
  - 每个项目的 `constitution.md` 因此只保留**该项目独有的架构决策**，通用架构专长成为组织级共享资产。

> [!info] 建议复习原书图表：第 133 页 - *Recap of the exercise*（两特性投入对比）
> 核心结论：首片许多决策来自现场回答，成本体现在更长的访谈、checklist 发现、`analyze` 捕获的问题与人工评审；第二片多数决策来自 constitution，现场投入集中在「过期链接访客体验」这一个真实产品决策——总投入下降，剩余投入从 **effort 转为 judgment**。

**关键解析**
- 这是 standing context 的「第二层瘦身」：4.2.2 解决**同一项目内按目录/横切分流**，4.3.4 解决**跨项目按可复用性上移**。判据一致：**项目独有 → constitution；多项目通用 → skill；只在某目录生效 → `AGENTS.md`/`CLAUDE.md`**。
- 与 4.5 Summary 呼应：「保持 standing context lean = 只放项目特定知识」。

> [!warning] 易错点/难点
> 复用的信号是「复制到另一个项目时几乎不用改」；一旦出现这种信号，就应迁出 constitution。但不要走向另一极端把**业务规则与词汇**也抽成通用 skill——`destination` 不可指向另一短链、解析可靠性至上是 URL shortener 的项目级不变式，必须留在项目 constitution 中。

> [!question] 自测
> 为什么说「明天新建仓库会原样复制架构那一段」是应当抽出 skill 的信号？两轮特性中人的投入发生了哪两个维度的变化？

---

#### 4.4 Making the framework work for us（p133）

**核心考点/知识点**
- 本节的起点：**取消 4.1.3 的教学简化假设**（人人学 SDD 工具、规范与代码同处单仓库），不再迁就当下 SDD 框架的默认约束。
- 新出现的协作规模问题：产品专家驱动规范编写、agent 全天候执行 → **多个特性同时 in flight**，团队需要看见「哪些在写规范、哪些在实现、哪些在评审、哪些已完成」。
- 组织现状与框架能力的落差：

| 组织既有机制 | SpecKit 的起点能力 | 缺口 |
|---|---|---|
| [[Backlog Integration]]：Jira、Asana、GitHub Issues | `/speckit.taskstoissues` 把生成的任务列表转成 GitHub Issues | 还需管理 epics、user stories，以及**跨多仓库、多应用**的工作 |
| 既有软件交付流程：分支策略、评审门禁、部署流程、仓库结构、审批流 | 框架自带默认流程 | 这些流程团队已理解并信任，采用 SDD **不应要求替换它们** |

- 核心原则：**让 SDD 框架适配组织既有工作流，而不是让组织适配框架默认工作流**；集成的目标是让每个干系人**无需绕路（without going out of their way）**就能把知识带进 [[Intent Harness]]，而不是把以人为中心的工作流硬塞进 SDD。

**关键解析**
- 4.1.3 曾指出「PO 不必放弃 Jira/Asana/Linear」，4.4 给出落地方向：框架应作为适配器接入现有 backlog 与交付治理，从而同时保住「角色不学额外工具」与「agent 有完整持久上下文」两个目标。
- `/speckit.taskstoissues` 被明确定位为 **useful starting point** 而非完整解——它只解决任务列表到 Issues 的转换，不覆盖 epic、跨仓库与审批治理。

> [!warning] 易错点/难点
> 防止把集成目标理解反了：原书明确写「not about force-fitting human-centric workflows into SDD」。判断做对与否的标准是**干系人是否不必改变既有习惯就能参与规范编写**，而不是「所有流程是否都被改造成符合 SpecKit 默认目录/命令」。

---

#### 4.5 Summary（p133）

**核心考点/知识点**（含 p134 续页，MEAP 印刷页码 p128–129）
- **个体加速 ≠ 团队加速**：各角色单独采用 agent 只让各自变快；除非组织好「各角色贡献如何抵达规范」，个体提速不会 compose 成团队提速。
- **四种协作模式及各自针对的瓶颈**（对应 4.1.2–4.1.5）：

| 模式 | 核心机制 | 针对的瓶颈侧面 |
|---|---|---|
| [[Engineer as Scribe]] | 工程师代写规范 | 工具门槛（但引入转译与工程师瓶颈） |
| [[Passing the Baton]] | 角色顺序接力 + PR 评审 | 转译失真（但引入交接评审队列与迷你瀑布） |
| [[Mob Authoring]] | 全员单机会话现场写规范 | 交接队列（但瓶颈变为全员同时可用） |
| [[Asynchronous Contribution via Encoded Expertise\|异步编码专长贡献]] | 角色把经常性指导编码进 standing context，agent 代表缺席角色参与起草 | 人的同时在场；规范评审、实现评审负担 |

- **三角色的双重贡献**：Product Specialist、Architect、Engineer 各自既贡献**跨特性不变的 standing context**，也贡献**特性级的现场判断（live judgement）**。
- **保持 standing context 精炼**：只放项目特定知识；跨多项目共享的知识（典型如架构师的 construction constraints）放进**可复用 skill**，按需加载。
- **生长而非安装**：随问题与评审发现的重复模式逐步沉淀；随着 standing context 成熟，人的参与从 **effort 转向 judgement**。
- **评审是减少而非取消**：基于所有角色 standing context 构建的实现对齐度更高，因此**review is reduced rather than abandoned**，团队得以聚焦真正需要人的决策。
- **框架使用策略**：按框架原样使用有助于学习基础与探索协作模式；实践中应**定制框架以贴合既有工具与工作流**，而非强迫自己适应框架。

**关键解析**
- 全章可收敛为一条因果链：角色把 recurring expertise 编码为 standing context → agent 在规范编写阶段自动继承 → 规范初稿与提问质量提高 → 实现对齐度提高 → 人工投入从体力性 effort 转为判断性 judgment，评审量下降但不消失。
- 与第 3 章 [[Control Surface]]、[[SDD Governance Loop]] 的衔接：standing context 是规范体系的「上游不变量层」，其生长与瘦身（constitution → skill）本身就是治理回路的一部分。

> [!warning] 易错点/难点
> 四个总结句最容易被误读之处：① 「review reduced」**不是**「review abandoned」，人工代码审查仍在；② 「standing context 成熟」的标志不是文件变厚，而是**人只在真正需要判断处出场**；③ 「框架按原样用」只属于**学习阶段**，不是生产落地形态。

> [!question] 自测（合上书记全章核心）
> 1. 四种协作模式各解决/制造了什么瓶颈？
> 2. 三角色分别向 standing context 贡献什么？各举一条 URL shortener 的具体规则。
> 3. 什么条件下一条知识应从 `constitution.md` 迁到 reusable skill 或 folder-level `AGENTS.md`/`CLAUDE.md`？
> 4. 为什么本章刻意用 Sonnet 5 + high effort 而非更强模型？
> 5. 写出 SpecKit 从建 constitution 到 converge 收敛的命令链，并说明 `clarify`、`checklist`、`analyze` 各自的质量门位置。
> 6. 首片与「links are permanent / expiration out of scope」应分别放在哪个层级的工件？为什么？
> 7. 分支覆盖率只有 80% 而规范要 100% 时，为什么不能直接改代码或发临时 prompt？

### Chapter 5: Integrating SDD with your existing workflow（p135）

> [!abstract] 本章主线
> 让 [[Spec Driven Development (SDD)]] 在团队中普及，靠的不是推翻现有工作方式，而是**把 SDD 定制进现有的 [[Project Board]] 与多仓库结构**：先在下游把看板工作项接入 SDD，再向上游扩展到 [[Discovery]]；在组件之上引入 [[Application-level Intent]] 与 [[Application Spec Repository]]，用 [[Architectural Decomposition]] 和 [[API Boundary]] 把意图切成 [[Bounded Slice of Intent]] 委派给各组件；用 [[ADR]] / [[Standing Context]] 让 [[Architect]] 通过持久上下文持续参与而不必出席每次规格会。最后逐步提高 agent 自主度，把看板从「跟踪人的工作」演进为「面向人与 agent 的 [[Intent Routing]]」。
> 全章路径：5.1 现有 [[SDLC]] 中的意图旅程 → 5.2 项目管理板集成（含 Linear + OpenSpec 实操）→ 5.3 多仓库支持（应用级 / 组件级 / ADR）→ 5.4 多仓库实操（3 个仓库 + Gherkin 验收闭环）→ 5.5 从 human-centric 到 agent-centric → 5.6 总结。

> [!tip] 复习定位
> 本章是「落地与集成」章，复习时抓住 **4 套可复用骨架**：① 看板四态与 SDD 步骤的映射表（`Backlog → To Do → In Progress → Done`）；② 两级配置文件 `openspec/linear.yaml` + `openspec/changes/<change>/linear.yaml` 的持久链接机制；③ 应用级 vs 组件级 SDD 的 What/How/Tasks 职责对照；④ 三类上下文（bounded intent / shared standing context / local standing context）与 `architecture/boundary.md` + ADR 的存续逻辑。
> 版本与语料提示：MEAP 版印刷页码 = PDF 页码 − 5（PDF p135 = 印刷 p130）。本片文本层仅保留图题与正文描述、**未包含图 5.1–5.13 的图像本身**；Listing 5.2 跨页且被正文打断、Listing 5.5 的 Gherkin 围栏被抽取成乱码 ``、Listing 5.6/5.8 含 `...` 省略，均已在对应处显式标注。

**核心考点/知识点**

| 原书「This chapter covers」五条 | 落地形态 |
|---|---|
| Connecting SDD workflow with Project Board | 看板状态映射 + [[Linear MCP]] 工具调用 + 本地 `linear.yaml` 映射 |
| Applying SDD across multiple repositories | [[Application Spec Repository]] 编排 + 各 [[Component Spec Repository]] 自治 |
| Application-level and component-level SDD workflows | 应用级 What/How/Tasks 负责分解与集成验证；组件级负责本组件实现 |
| Architecture Decision Records for durable context | `architecture/` 下的 [[ADR]] 与 [[boundary.md]] 跨 archive 存活 |
| Defining boundaries and bounded slices of intent across components | [[API Boundary]] + [[Bounded Slice of Intent]] + 共享/本地 [[Standing Context]] |

**关键解析**
- 现实约束：工作已由 [[Jira]] / [[Asana]] / [[Trello]] / [[Linear]] 管理，代码已分布在多个仓库，这些系统对协作与交付有真实价值；「为了采用 SDD 框架而抛弃它们」不现实，正确做法是**定制 SDD 框架去适配这些 human-centric 系统**，让跨职能干系人继续用熟悉的方式贡献。
- 定制范围有三层：技术上（链接看板与 SDD 工作流、适配多仓库与规格存放位置）、组织上（保留 [[Product Specialist]] / [[Architect]] / [[Engineer]] 的协作面）、演进上（逐步建立认同 buy-in，而不是一次性大爆炸切换）。
- 规格制品的位置是集成设计的关键决策：本章最终选择**规格与代码同仓相邻**，看板只承载种子信息与状态，从而同时减少 SDD 框架定制量与非技术干系人的日常改动。

> [!warning] 易错点/难点
> - 本章不是「把看板换成 SDD 工具」，也不是「让 SDD 迁就现有流程永不改变」：5.2.4 与 5.5 明确说看板只是**实际起点（practical place to start）**，随证据积累应逐步减少不必要的人工交接，最终角色可能被 agent-centric harness 部分替代。
> - 不要把「多仓库」等同于「多个独立项目」：应用级意图必须先被完整保留，再经架构边界分解，否则各组件各自优化会丢失整体行为。

---

#### 5.1 Journey of Intent in current SDLC（p136）

**核心考点/知识点**
- 直接从 `specify` / `propose` 这类命令起步的简化版 SDD 框架，只适合**范围已经比较清楚的特性**；面对「构建整个产品（如 Bitly）」级别的工作不够用。
- 起步阶段真实缺失的信息包括：先做哪个特性、需要先建立哪些基础技术框架、应用需要支持多少用户、哪些架构决策必须 upfront、哪些可以推迟。
- 正确顺序：**先观察现有 human-centric [[SDLC]] 中工作如何流动 → 理解 [[Intent-propagation]] 如何发生 → 再据此定制 SDD 工作流**，使高层产品想法逐步拆成可执行工作单元并一路传递到实现。

| 阶段 | 现有 SDLC 的形态 | 对 SDD 定制的启示 |
|---|---|---|
| 高层产品想法 | 尚未确定特性、规模、架构前置条件 | 需要 [[Discovery]] 层，不能直接跳到 `specify` |
| 工作项形成 | 被塑形为 high-level work items 进入看板 | 看板工作项成为 SDD 的 [[seed information]] |
| 规格细化 | 通过对话补充可行性、方法、验收标准 | 对话中隐性知识必须外化为 [[specification]] / acceptance criteria |
| 实现与验证 | 跨组件仓库落地并人工评审 | 需要应用级到组件级的意图传递与集成验证 |

**关键解析**
- 「意图旅程」是本章所有后续设计的因果链：因为传统 SDLC 里意图是**由人携带、在对话中逐步收窄**的，所以升级到 agent-centric 时，必须把每一层收窄后的意图与边界**显式写成持久制品**，否则 agent 无法接续。
- 这也是第 5.1.1 节把 [[Human-Centric Collaboration Pattern]] 与 [[Intent Harness]] 并排比较的原因：两者在「先清晰表达意图、后执行」这一骨架上高度相似，差别在于**共享理解是隐性还是显性**。

> [!warning] 易错点/难点
> 不要武断地「随便挑一个特性开始 specify」：缺少用户规模、架构前置决策等信息时，写出来的 spec 会在后期被反复推翻；这不是 agent 能力问题，而是上游意图尚未形成。

> [!question] 自测
> 为什么简化版 SDD 的 `specify` / `propose` 命令不足以启动一个完整产品？在现有 SDLC 中，高层想法变成可执行工作项之前，通常还缺失哪些必须在上游补上的信息？

---

##### 5.1.1 Human-Centric Collaboration Pattern（p136）

**核心考点/知识点**
- 三个高层角色在想法到实现的各阶段**各自携带意图**：[[Product Specialist]]（业务上下文与优先级）、[[Architect]]（技术设计与架构指引）、[[Engineer]]（把二者合成为实现）。
- 新增一层 [[Discovery]]：整体问题、需求、约束与预期结果被各角色探讨并塑形为 high-level work items，随后进入 [[Project Board]]（Jira / Asana / Trello）。看板提供进度可见性，是所有角色的协作面；Product Specialist 持续排优先级并补细节。
- 工作项进入看板后由 Engineer 领取；实现时须兼顾**架构指引**（如 URL 与短码的服务端/客户端校验、数据库设计），把请求的变化翻译成跨组件仓库的改动。
- URL shortener 的看板工作项示例：`URL submission`、`user registration`、`URL redirection`、`click tracking`。领取 URL submission 的 Engineer 不能只满足功能本身，还要遵循架构指引。

> [!info] 建议复习原书图表：第 137 页（印刷页 132）- Figure 5.1
> 核心结论：看板工作项说明**要改什么（What）**，架构指引说明**实现应如何组织（How）**，Engineer 把两股信息汇合后翻译为多个组件仓库的改动；这也解释了为什么单仓库视角无法承载完整意图。

> [!info] 建议复习原书图表：第 138 页（印刷页 133）- Figure 5.2
> 核心结论：human-centric 与 [[Intent Harness]] 都遵循「先意图表达、后执行」；但 human-centric 的执行依赖 Engineer 脑中的代码心智模型与 [[tribal knowledge]]，大量共享理解保持**隐性**，而 agent-centric 用 [[specification]] 与 tests 等持久制品把共享理解**显式化**。

| 维度 | Human-centric SDLC | Agent-centric SDLC（[[Intent Harness]]） |
|---|---|---|
| 共享理解载体 | 人脑心智模型、[[tribal knowledge]]、对话 | 持久制品：specifications、tests、ADR |
| 隐含信息的处理 | 资深 Engineer 可自行「补全」 | 必须显式写进 acceptance criteria，供 agent 验证后才算完成 |
| 典型例子 | 只说「给短链加过期功能」即可 | 必须写明「过期短链必须**立即停止重定向**」，即使缓存里仍有映射 |
| 执行主体 | Engineer 跨仓库落地 | agent 依据有界意图与常设上下文执行并自验 |

**关键解析**
- 角色不是排他分工： Engineer 若想统一短码的 database index 类型以提升 lookup 效率并记录为后续指引，此时他同时扮演 [[Architect]]。角色是**视角/职责**，不是人员壁垒。
- 缓存例子是本章最锋利的对比：短 URL 映射可能存于 cache，即便在主数据库标记 expired，重定向仍可能继续生效；人类工程师凭经验会想到清缓存，而 agent 只认验收标准里可验证的意图（expired shortened URLs must immediately stop redirecting）。

> [!warning] 易错点/难点
> - 「我们团队资深工程师都懂」恰恰是 agent-centric 失败的根源：隐性上下文无法被 agent 可靠推断，也无法被确定性测试覆盖。
> - 不要把 [[Product Specialist]] / [[Architect]] / [[Engineer]] 理解成三个独立岗位；同一人可在不同决策上切换角色，反之亦然。

---

##### 5.1.2 Intent-propagation（p139）

**核心考点/知识点**
- 意图随工作项从 [[Project Board]] 向实现流动；工作项只是**共同协作点**，并不包含团队关于该变更的全部知识，可行性、方法、验收标准是在对话中逐步形成的。
- **应用级意图与架构分解**：URL creation 工作项在应用层的预期行为是「用户提供合法 URL → 收到能重定向回原 URL 的短链」。按架构指引把应用拆成 frontend 与 backend：
  - frontend：Web 界面收集原 URL、浏览器端校验、发送给 backend 缩短、展示返回的短链；
  - backend：HTTP 服务，负责生成 shortcode 与把短链解析回原目标；
  - 二者之间建立约定好的 **HTTP API 边界**。
- **组件级意图**：backend 的 What 是「提供约定 API 及其背后行为」，其 How 可自主选择数据库与编程语言；frontend 只要满足 API 边界即可独立决策。
- **递归分解示例**：backend 可再分为 `URL shortcode generation service` 与 `redirection service`；前者只负责「接收目标 URL → 返回 **6 字符字母数字码（six character alphanumeric code）**」，这定义了该子组件的 What/边界。

> [!info] 建议复习原书图表：第 140 页（印刷页 135）- Figure 5.3
> 核心结论：应用级 **What** 描述整体期望行为，应用级 **How** 承载架构分解并确立组件间 API 边界；这个应用级 How 直接转化为 frontend / backend 各自的 What，而各组件再定义自己的 How。意图逐层分布，同时保留对最终交付物的可追溯性（traceability）。

| 层级 | What（该层要满足的责任） | How（该层如何满足/分解） |
|---|---|---|
| Application | 用户提交合法 URL，获得可重定向到原址的短链 | 拆为 frontend + backend，确立 HTTP API 边界 |
| Frontend component | 收集并浏览器校验 URL、调用 API、展示短链 | 自有 UI 技术栈与请求处理选择 |
| Backend component | 提供约定 API、生成 shortcode、解析重定向 | 数据库/语言选择；可再拆子服务 |
| Sub-component（shortcode generation） | 接收目标 URL，返回 6 字符字母数字码 | 内部生成算法与存储实现 |

**关键解析**
- [[API Boundary]] 的价值在于**解耦实现替换**：frontend 可对接任何满足约定 API 的 backend；同理，当组件以 Java interface 或 C header file 形式被当作库调用时，库必须满足该边界，调用方无需知道内部实现。这一原则与分解形式无关。
- 因为在每一层都预先定义了集成边界，独立实现、独立演进的组件与子组件最终仍能组装回原始应用级意图——这是多仓库与并行 agent 协作能成立的理论基础。

> [!warning] 易错点/难点
> 应用级 How 与组件级 What 的「转换点」最容易混淆：**架构分解属于应用级 How，但它产出的职责分配是组件级 What**。若把组件技术选型（如 Node.js / PostgreSQL）写进应用级 How，就会发生实现细节泄漏（5.3.1 会再次强调）。

---

#### 5.2 Project management system integration（p141）

**核心考点/知识点**
- [[Project Board]] 提供「计划中 / 进行中 / 已完成」的可见性，也是 [[Product Specialist]] / [[Architect]] / [[Engineer]] 的共同协作面；**SDD 落地的最佳起点是接入团队已有看板**，把改动降到最低。
- 本书示例使用四态看板，用来映射 SDD 工作流：

| 状态 | 含义 | SDD 对应动作 |
|---|---|---|
| `Backlog` | 已排优先级的工作项 | 人与 agent 协作完成 What / How / Tasks 规格编写 |
| `To Do` | 规格已完整、可被 agent 独立执行 | 进入实现候选队列 |
| `Doing` | agent 正在实现 | agent 拉规格 → 生成实现 → 自验 → 提 PR / 请求评审 |
| `Done` | 人工验收通过 | 合并实现 + 归档规格 |

**关键解析**
- 四态不是硬性规定：团队可以加 `Ready for Review (by Human)`，或用 label / comment / assignment / mention 表达同样信息；例如 agent 保持 `Doing` 仅在评论里 @Engineer 请求评审，缺信息时移到 `Blocked` 并 tag 人类 counterpart。具体选择应服从团队既有项目管理流程。
- 这个映射把看板从纯「人—人协调面」扩展为「人—agent 协调面」，且让进度对非技术干系人继续可见。

> [!warning] 易错点/难点
> 不要把 `To Do` 与 `Doing` 的切换当成「开始写代码」那么简单：进入 `Doing` 的前提是**规格已完整**（What/How/Tasks 齐备），否则 agent 会在实现中自行猜测意图，评审退回率急剧上升。原文 p142 有双句号 `..` 与 p147 `create additional Linear issues on if you would like` 的笔误，属排版/文本瑕疵，不影响映射语义。

---

##### 5.2.1 Specifying and implementing a work item（p141）

**核心考点/知识点**
- 完整流转（对应 [[Figure 5.4]]）：Backlog 中人与 agent 共同规格化 → 移入 `To Do` → agent 独立实现并改 `Doing` → 人工评审；若不接受，则**丢弃实现、补规格、退回 `To Do` 让 agent 重新生成**，而不是直接改代码。
- **[[MCP]]（Model Context Protocol）机制**：开源标准（`https://modelcontextprotocol.io`），让 coding agent 通过统一接口连接外部系统；agent 作为 MCP client，连接暴露 tools / resources / prompt templates 的 MCP server，消息使用 **[[JSON-RPC 2.0]]**，server 可本地或远程运行。
  - 调用链：用户自然语言请求 → 模型连同 MCP 工具清单（含描述与 input schema）决定工具与入参 → agent 通过 MCP client 调用 → server 返回结果 → 结果回灌模型作为上下文继续任务。
  - 支持 MCP 的项目管理系统包括 [[Asana]]、[[Jira]]、[[Linear]]；已有 MCP server 时无需为 coding agent 写定制集成。
- **规格制品的归属决策**：不要放进看板工作项。虽然技术上可行，但规格散落在多个工作项时，agent 起草新规格需要另建机制才能拿到合并视图；给 coding agent 过宽的看板访问权也会用过量信息干扰现有工作方式。**结论：规格放在代码仓库中、紧邻实现**，看板工作项只作种子信息。

> [!info] 建议复习原书图表：第 142 页（印刷页 137）- Figure 5.4
> 核心结论：优先级工作项在 `Backlog` 经 What/How/Tasks 共同规格化后进入 `To Do`；agent 生成实现并由人评审，接受则 `Done`，否则丢弃实现、修正 spec、退回 `To Do` 重新生成。该图未标出规格制品实际存放位置，需结合 Figure 5.5 理解。

> [!info] 建议复习原书图表：第 144 页（印刷页 139）- Figure 5.5
> 核心结论：把 SDD 工作流跑在代码仓库里，工作项作为种子；规格完成后制品留在仓库、看板状态从 `Backlog` 改为 `To Do`；agent 从 `To Do` 领取时到仓库取回规格生成实现。看板保持人—人协调面，并扩展为人—agent 协调面。

| 集成关注点 | 放在 Project Board | 放在代码仓库（本书采用） |
|---|---|---|
| agent 起草规格时读取既有 specs | 分散在各工作项，需另建聚合机制 | 相邻目录直接读取，定制量小 |
| 对非技术干系人的干扰 | 需要改变日常使用习惯 | 几乎不变 |
| 看板信息过载风险 | 高（大量规格文本与 agent 权限） | 低（只放状态、评论、链接） |
| 角色 | 种子信息 + 状态/协作面 | 规格与实现的事实来源 |

**关键解析**
- 实现触发方式：Engineer 手动运行 SDD 框架命令或 skill，如 `SpecKit implement` 或 `OpenSpec apply`；agent 把对应工作项从 `To Do` 改为 `Doing`。但这一套配置已经为「agent 自己领取 `To Do`、在 sandbox 中按 spec 实现、完成后交人评审」打下基础。
- **分支即隔离边界**：初期的独立执行可在 Engineer 同一开发环境的 branch 上进行；分支让「生成的实现是**可丢弃的候选结果**」这一性质变得可操作，而 **spec 与产生它的理解是持久的（durable）**。之后可平滑迁移到隔离环境或独立 agent 机器，驱动它的意图不变。
- 评审失败时的正确顺序：拒绝 PR → 丢弃实现 → 修 spec → 工作项退回 `To Do` → 从修正后的 spec 重新生成；通过自动化验证 + 人工评审后合并 PR，人把工作项置 `Done`。
- 图 5.5 对应的协调示例：人让 agent 领取 `To Do` 工作项 → agent 取回工作项及仓库规格 → 改为 `Doing` 并在必要时加评论。

> [!warning] 易错点/难点
> - 原文 **p144 写「In Figure 5.3, a good example of human-agent coordination can be seen in Step 3」**，但 Figure 5.3 是 p140 的应用架构分解图、并无 Step 3；结合上下文（紧接讨论 Figure 5.5 的协作映射），此处应为 **Figure 5.5 的笔误**，不要按 Figure 5.3 去找 Step 3。
> - 评审发现偏差时**不要直接修生成代码**：那会让 spec 失去权威，重演第 3 章的 [[Implementation Gap]] 与规范过时问题。
> - `Doing` 期间即便 agent 自验通过，也不得自行把工作项置为 `Done`；须等人工评审与归档。

> [!question] 自测
> 1. 为什么本章坚持把规格制品放在代码仓库而不是看板工作项中？列出至少两条具体理由。
> 2. 当人工评审发现实现与期望不符时，正确的回退步骤是什么？分支在此起什么作用？
> 3. MCP 在项目管理集成中充当什么角色？消息协议与工具发现机制分别是什么？

##### 5.2.2 Hands-on exercise（p145）

**核心考点/知识点**
- 目标：把看板工作项跑通 [[OpenSpec]] 工作流，让进度持续可见于 [[Linear]]。技术栈：[[Codex CLI]]（`https://openai.com/codex/`）+ [[Linear MCP]]（`https://linear.app/docs/mcp`）+ OpenSpec（`https://github.com/Fission-AI/openspec`）+ JavaScript / Node.js；模型用通用中等推理档（书中为 `GPT-5.6 Terra`）。概念同样适用于 [[Jira]] / [[Asana]] 与其他 coding agent / SDD 框架。
- 累计结果仓库：`https://github.com/intent-driven-dev/sdd-with-project-board`（commit history 对应本练习推进顺序）；用户故事仓库：`https://github.com/intent-driven-dev/url-shortener-work-items`（含 URL creation 与 URL expiry 工作项，并提供 `$publish-work-items-to-linear` skill）。

**步骤 1｜Linear 与 MCP 连接**（Listing 5.1，p146）
- 免费注册 Linear → 使用默认 team → 在 project 下创建 `URL Shortener`。
- 在 Codex CLI 中注册 Linear MCP server（会触发 OAuth 登录，以 Linear 最新文档为准：`https://linear.app/integrations/codex-mcp`）：

```bash
codex mcp add linear --url https://mcp.linear.app/mcp
```

- 验证：在 Codex CLI 运行 `/mcp` 确认 Linear MCP 已连接；再让 Codex 拉取 Linear 项目列表，应包含 `URL Shortener`。
- 克隆 `url-shortener-work-items` 并在该目录启动 Codex CLI，运行 `$publish-work-items-to-linear` skill；它会询问目标 Linear project 与 team，然后创建对应 issues。

> [!info] 建议复习原书图表：第 147 页（印刷页 142）- Figure 5.6
> 核心结论：Codex CLI 通过 Linear MCP 创建的两条 issue 需在 **board view** 下查看（Linear 默认是 list view，可在 settings 中切换）； board view 才能直观跟踪工作项在 SDD 流程中的状态迁移。

**步骤 2｜OpenSpec 项目与两级 `linear.yaml` 映射**（Listing 5.2–5.4，p148–153）
- 建 `sdd-with-project-board` 目录并按第 2 章 2.4.2 节初始化 OpenSpec；关键差异是改 `openspec/config.yaml` 把 SDD 步骤映射到 Linear issue 状态。
- 两个 `linear.yaml` 分工（[[Figure 5.7]]）：项目级 `openspec/linear.yaml` 绑定 team + project；变更级 `openspec/changes/<change>/linear.yaml` 绑定具体 issue。二者**存在仓库里**，因此后续新会话不必重新 onboard agent，可随时中断续跑。

> [!info] 建议复习原书图表：第 148 页（印刷页 143）- Figure 5.7
> 核心结论：OpenSpec 与 Linear 的集成点是**两个 `linear.yaml` 文件 + 一份 `openspec/config.yaml`**；把映射持久化到仓库，而非依赖会话上下文，是「可中断、可恢复」的关键。

Listing 5.2 `openspec/config.yaml`（p150–151；原文排版缩进被文本层剥离，此处按 YAML 语义恢复缩进并合并被分页打断的正文；原文中多出的孤立行 `skip a canceled issue.` 保留并见下方 warning）：

```yaml
schema: spec-driven
context: |
  Project
  - Build a URL shortener that creates short URLs and redirects visitors to their
  original URLs.
  Technical Constraints
  - Use dependency-free Node.js with CommonJS modules and built-in Node.js APIs.
  - Start the application with `npm start` and run tests with `npm test`.
  - Prefer small, explicit HTTP request handling and redirect logic.
  Linear Mappings
  - Before creating a proposal, ensure the entire change is linked to one
  existing Linear issue and both mappings are saved.
  - Use OpenSpec-resolved roots for mapping paths:
  <projectRoot>/openspec/linear.yaml
  stores team: { id, key, name } and project: { id, name };
  <changeRoot>/linear.yaml stores issue: { id, identifier, url }.
  - Read and reuse existing mappings; replace them only at the user's explicit
  request.
  - If the project mapping is missing, discover available Linear teams and
  projects, ask the user to select the team and project, and save the selection.
  - If the change mapping is missing, ask the user to select an existing Linear
  issue and save the selection.
  - On a resumed session, read both mappings and existing artifacts, then
  continue the unfinished step.
  - Preserve unrelated metadata when saving mappings. Never save placeholder IDs
  or create issues.
rules:
  proposal:
  - Link the mapped issue by identifier and URL in the proposal.
  tasks:
  - |
    When task creation is complete, move the mapped issue to Todo.
    Skip a canceled issue.
operations:
  apply:
    guidance:
    - When implementation starts, move the mapped issue to In Progress and skip
      a canceled issue.
    - After implementation and successful verification, request human review by
      adding a comment on the issue.
      skip a canceled issue. Include the change reference, implementation
      summary, and verification results in a review-request comment on that same issue.
    - Before posting a review-request comment, inspect existing comments for
      the same change and review request. Reuse an equivalent comment; update the
      existing comment if its details need correction rather than posting a duplicate.
      If comments cannot be checked, report the failure and do not post blindly.
    - Do not mark the mapped issue Done during implementation or verification.
  archive:
    guidance:
    - Require explicit human acceptance of the implemented change before
      archiving.
    - Only after explicit human acceptance and a successful archive, move the
      mapped issue to Done and skip a canceled issue.
      Verification alone does not constitute acceptance.
    - If archiving fails, do not mark the mapped issue Done; report the failure
      and leave its status unchanged. If archiving succeeds but a Linear update
      fails, report the archive success and the failed update separately
      without claiming the issue is Done.
```

| `openspec/config.yaml` 段落 | 控制内容 | 对应的 Linear 副作用 |
|---|---|---|
| `context` / Linear Mappings | 项目约束（无依赖 Node.js + CommonJS、`npm start` / `npm test`）；两个 `linear.yaml` 的路径与读写规则；禁止占位 ID、禁止新建 issue | 首次绑定 team/project 与 issue |
| `rules.proposal` | proposal 中按 identifier 与 URL 链接映射 issue | 建立可追溯引用 |
| `rules.tasks` | tasks.md 完成后迁移状态 | `Backlog → Todo` |
| `operations.apply.guidance` | 开始实现 → `In Progress`；验证后评论请求人工评审；评审前先查重评论；**实现/验证期间不得置 Done** | `Todo → In Progress` + review-request comment |
| `operations.archive.guidance` | **必须显式人工验收**才可归档；归档成功才 `Done`；归档失败或 Linear 更新失败分别如实报告 | `→ Done` |

Listing 5.3 `openspec/linear.yaml`（p152）：

```yaml
team:
  id: "<TEAM ID>"
  key: "INT"
  name: "Intent-driven-dev"
project:
  id: "<PROJECT ID>"
  name: "URL Shortener"
```

Listing 5.4 `openspec/changes/url-creation/linear.yaml`（p153）：

```yaml
issue:
  id: "<ISSUE ID>"
  identifier: "INT-46"
  url: "https://linear.app/intent-driven-dev/issue/INT-46/url-creation"
```

**步骤 3｜新建变更与状态流转**
- 在 `sdd-with-project-board` 中启动 Codex CLI：

```text
$openspec-new-change pick up an issue from Linear
```

- 因缺少项目映射，agent 经 Linear MCP 拉取 projects / teams 并询问：`Which Linear project should I pick an issue from? The repository has no saved project mapping; openspec/config.yaml requires choosing one before the first proposal.` 选定后写入 `openspec/linear.yaml`。
- 选定 `URL Creation` issue 后：在 `openspec/changes/` 下建变更目录，并写入该变更的 `linear.yaml`；继续完成 `proposal.md`、`spec.md`、`design.md`、`tasks.md` 四个制品，agent 询问是否把 Linear issue 移到 `Todo`，确认后调用 MCP 完成迁移。
- 提交全部改动，**开启全新 agent 会话**执行 OpenSpec apply（此时 `url-creation` 是唯一 active change，自动被选中）：agent 先依据 `openspec/changes/url-creation/linear.yaml` 请求把 issue 移到 `In progress`，确认后调用 MCP；执行 `tasks.md`，完成后在 issue 上留言请求评审。

> [!info] 建议复习原书图表：第 153 页（印刷页 148）- Figure 5.8
> 核心结论：agent 用**看板评论**请求人工评审，而非把交互藏在 agent 会话里；交互记录留在看板上可见、可审计，也为后文的 agent-to-agent 通信打基础。

- 评审可由另一位 Engineer 完成：提交并 push 到共享 Git 仓库，评审者拉取代码与 specs，运行 `OpenSpec verify` 确认后执行 `OpenSpec archive`，自动把 Linear issue 置为 `Done`。若需交接给他人，也可用 tag 指定 owner 或切到自定义状态，评论只是其中一种 handoff 机制。
- 再开新会话对 `URL expiry`（`INT-47`）重复流程：每个 change proposal 唯一绑定一个 issue，同时 `openspec/specs` 中**应用级持久规格持续累积**，可作为向 Linear Backlog 追加新特性的输入。

**关键解析**
- 本练习刻意采用保守的人工交接：必须由人验收才 archive；且配置对 agent 只是 **advisory（建议性）**，并非硬约束——5.4.1 将用 [[OpenSpec Custom Schema]] 把集成变得更明确。
- 两名 Engineer 的分工（一人规格化并监督 agent，另一人评审实现并归档）展示了看板作为跨人、跨 agent 协作面的价值；更 agent-centric 时，agent 可自行领取 `Todo`、跑 `OpenSpec apply`、提 PR，无需人盯着 apply 过程。

> [!warning] 易错点/难点
> - **原文排版异常（明确标注）**：Listing 5.2 在 p150 以 `operations: apply: guidance:` 结束，随后插入 `NEW CHANGE PROPOSAL` 小节标题，p151 才继续 guidance 条目；其中出现了孤立的重复行 `skip a canceled issue.`（第二条 `adding a comment on the issue.` 之后），疑为文本层错序/排版笔误，不要把它当成合法 YAML 键或额外的业务规则。
> - 配置是 advisory 而非强制：agent 可能漏做 Linear 状态更新，因此必须结合评论、状态与归档步骤交叉核验。
> - `opspec/config.yaml` 中 `Never save placeholder IDs or create issues` 是硬要求：映射只能指向**已存在**的 team/project/issue，不能由 agent 自行造 ID。
> - 原文 p147 `Please feel free to directly create additional Linear issues on if you would like` 多了介词 `on`，系笔误。

---

##### 5.2.3 Using agents to help us with Discovery（p154）

**核心考点/知识点**
- 5.2.2 有意从**已有 backlog 工作项**起步，先在下游引入 SDD，避免一上来改变 [[Product Specialist]] / [[Architect]] / [[Engineer]] 的 [[Discovery]] 习惯。
- 同一套 agent 能力也可用于**上游**：[[Discovery]] 本就是让意图显式化的协作活动，agent 可参与其中，帮助创建 Backlog 工作项并在下游持续补全细节。
- 把团队反复习得的拆分惯例固化为 **durable context 或 skill**，让 agent 在未来 discovery 中自动套用，而不依赖人每次记住。例如「某类变更通常应拆成若干工作项」这一经验。

| 方向 | agent 做什么 | 价值 |
|---|---|---|
| 下游（Backlog → 实现） | 拉取工作项、按 SDD 规格化、实现、自验、请求评审 | 不推翻现有跨职能协作方式 |
| 上游（想法 → Backlog） | 参与 discovery、创建与细化工作项、复用拆分惯例 | 把隐性工作习惯变为持久上下文 |

**关键解析**
- 与看板的关系是**双向的**：agent 从看板「拉」工作进入详细 SDD 流程；与 agent 协作中沉淀的理解又反过来「塑形并填充」看板。随着 `openspec/specs` 应用级规格累积，它本身就是提出新特性时的上下文来源。

> [!warning] 易错点/难点
> 不要把 discovery 自动化理解成「让 agent 替 Product Specialist 拍板优先级」：原文定位是帮助 surface & capture intent、固化**拆分惯例**，业务优先级与意图确认仍属人类职责。

---

##### 5.2.4 Measuring improvement and evolving the project board integration（p155）

**核心考点/知识点**
- 看板集成的独特优势：它提供了引入 agent 与 SDD **之前/之后的同一观测面**，可直接复用既有交付度量。
- 可继续观察的传统指标：工作在哪里等待（waiting）、返工频率（rework）、走完流程的耗时（cycle time）。
- 引入 agent 后新增的关键问题：
  1. agent 有多少时间**在等待人类输入**？
  2. 工作因**缺失意图**从评审退回的频率有多高？
  3. 换模型或换 agent 配置是否真的改善了**整体工作流**（而不只是单步速度）？

**关键解析**
- 度量对象是「意图 → 已验证软件」的整体流动，而非「agent 生成代码有多快」；用这些基线判断工作项粒度是否适合 agent、哪些地方需要补 durable context、哪些人工介入真正产生价值。
- 初始人工交接刻意保守（如必须人验收才置 `Done`），用于摸清 agent 可靠边界；有了证据后应**逐步重新评估交接点**。把 agent 的每一步都硬塞进 SDD 前的人工作业序列，会抵消独立执行的大部分收益。
- [[Project Board]] 不是 SDD 的必要条件；它在采用期提供协作、可见性与度量，后续这些能力可能由其他协作面或 agent-centric harness 承担。目标是「既不让 SDD 永久迁就看板，也不替换已有价值系统」。

> [!warning] 易错点/难点
> 用「agent 生成代码速度 / token 吞吐」作为唯一成功指标会得出错误结论：若意图缺失导致评审返工、等待人工澄清时间上升，整体交付反而更慢。注意区分 [[agent execution capacity]] 与整体交付能力（5.5.3 展开）。

> [!question] 自测
> 1. 写出连接 Codex CLI 到 Linear MCP 的命令，以及两个 `linear.yaml` 各自存放的字段。
> 2. `openspec/config.yaml` 如何把 SDD 步骤映射到 Linear 状态？`archive` 阶段有哪些失败处理约束？
> 3. 为什么验收通过后仍须人类显式接受，才能把 issue 置为 `Done`？

---

#### 5.3 Supporting multiple repositories（p156）

**核心考点/知识点**
- 单仓库时，一个工作项可在同一仓库内完成；多数真实应用由多个组件构成、代码分布在多个仓库，单一特性常需跨多个仓库改动。
- 双层 SDD 结构：**应用级 SDD 工作流**负责编排跨仓库变更、维护整体应用规格（不进入组件内部实现细节）；依据应用级规格与架构指引，通过看板**拆分意图并创建组件级工作项**委派给各组件；每个组件在自己的仓库内运行**组件级 SDD 工作流**，只维护委派给它的那片意图对应的规格。

| 层级 | 运行位置 | 规格职责 | 产出/交接物 |
|---|---|---|---|
| Application level | [[Application Spec Repository]] | 整体 What、架构分解 How、集成验证 Tasks | 组件级工作项（看板）+ 验收标准 |
| Component level | 各 [[Component Spec Repository]] | 本组件 What + 本组件 How + 实现 Tasks | 组件实现 + 组件自验证结果 |

**关键解析**
- 两层之间传递的不是「实现指令」，而是**责任与边界**：应用级 How 决定组件分工与 API 边界，组件级 What 由此产生；组件内部技术决策（Node.js / Rust / PostgreSQL 等）留在组件边界内。
- 这使跨仓库交付仍能保持对原始应用层意图的可追溯性，同时避免每个组件的 agent 背负整个应用的上下文。

> [!warning] 易错点/难点
> 不能把「应用级规格」简单塞进 frontend 或 backend 仓库：随组件数增长，无关上下文会线性膨胀，且 agent 更容易把别的组件的实现误当成自己的约束。也不能只让各仓库各自接工作项而没有应用级编排——那样没人负责集成后的整体行为验收。

---

##### 5.3.1 Application level specification（p156）

**核心考点/知识点**
- URL shortener 按架构指引拆为 frontend 与 backend 两个仓库；frontend 除 UI 外还充当 backend 核心业务逻辑的 proxy。「用户创建短链并重定向到目标 URL」这一完整行为**无法只归属任一组件仓库**。
- **[[Application Spec Repository]]**：位于组件仓库之外的一个独立 Git 仓库（简化做法），主要负责保存应用级规格；frontend / backend 仓库则是 [[Component Spec Repository]]，保存各自被指派职责的规格与实现。
- 这是一种务实方案（pragmatic approach），**不是**每个应用必须采用的组织规范；核心是「保留应用级意图，同时让满足意图的责任分布在组件边界上」。
- **工作项两级化**：应用级工作项（app work item）是应用规格仓库中 SDD 的起始上下文；经规格编写后生成指向 frontend / backend 的组件级工作项，各自成为对应组件仓库 SDD 的起始点。
- **应用级 Tasks 的特殊形态**：不包含实现任务，而是① 核算组件级工作是否完成；② 验证组合结果是否满足 app work item 的意图（验收标准 → 验收测试套件）。
- **应用级验证**：frontend 用 mock backend 验证 UI 能输入合法 URL 并得到短链，backend 独立验证 API 边界；**两者都通过 ≠ 集成后整体行为正确**，必须回到应用级 What，把验收标准转成 [[deterministic]] 的 acceptance test suite 对集成应用做验证。

> [!info] 建议复习原书图表：第 157 页（印刷页 152）- Figure 5.9
> 核心结论：应用级规格关注「整个应用要交付什么（What）」「如何按架构指引在组件间分配责任（How）」以及「如何验证组件协同满足整体意图（Tasks）」；组件级则把上层分配的责任当作自己的 What，沿用熟悉的单仓库 SDD 心智模型。

> [!info] 建议复习原书图表：第 159 页（印刷页 154）- Figure 5.10
> 核心结论：看板上的 app work item 作为种子启动应用级规格；过程中创建并关联组件级工作项；这些组件级工作项再分别启动各自组件仓库的 SDD 流程。应用级仓库本身**不含任何实现代码**，只持协调规格。

| 对比 | Application Spec Repository | Component Spec Repository（fe / be） |
|---|---|---|
| 内容 | 仅应用级规格制品，无实现代码 | 组件规格 + 组件实现 |
| What | 完整应用行为 | 上层分配的本组件责任 |
| How | 按架构指引在组件间分配职责、定义边界 | 组件内技术选型、库/子服务划分 |
| Tasks | 等待组件完成 + 集成验收测试 | 本组件实现与组件级验证 |

**关键解析**
- 解耦价值：[[Product Specialist]] 创建应用级工作项时**无需预先知道**变更会拆成 frontend/backend；拆分发生在规格编写阶段，把用户行为与架构指引结合后才产生组件工作项。否则连「提出变更」都要依赖架构输入，业务定义会被技术细节污染。
- 看板呈现方式可灵活：同一看板上的子项、linked work items，或各组件维护独立看板均可；这些只是项目管理机制，关键是**每项组件责任都表现为可启动组件级 SDD 的工作单元**。

> [!warning] 易错点/难点
> 最常见误判是「frontend 和 backend 的测试都绿了，功能就算完成」：mock 与隔离验证无法发现协议不一致、代理配置错误、状态码/载荷偏差，必须执行应用级验收测试套件（见 5.4.4）。

---

##### 5.3.2 Component Level Specification（p160）

**核心考点/知识点**
- 应用级 How 识别出组件责任并创建组件工作项后，组件级 SDD 与单仓库流程完全一致：以组件工作项为初始上下文细化该组件 What，再自主决定 How。
- **递归结构**：这不是「固定两层」模型。组件可继续包含子组件；每层的 What 是上层指派的责任（[[Bounded Slice of Intent]]），其 How 决定如何满足，若需进一步分解则把责任派给下一层。
- **三类上下文**（关键对比表）：

| 上下文类别 | 内容 | 作用范围 | 例子 |
|---|---|---|---|
| [[Bounded Intent]] | 功能特定的责任与边界 | 当前层级/当前组件 | backend 的 API 与 shortcode 生成职责、6 字符字母数字码约束 |
| [[Shared Standing Context]] | 跨层必须保持一致的知识 | 应用级与所有组件 | [[Domain Glossary]] / [[ontology]]（如 shortened URL、expiration 的定义）、组织级编码与安全规范 |
| [[Local Standing Context]] | 仅与特定组件相关的知识 | 单个组件内 | 该组件的 [[ADR]]、coding conventions、实现约束 |

**关键解析**
- 意图沿分解链逐级收窄，而恰当的 [[Standing Context]] 在需要它的层级持续可用；这样既控制 agent 上下文体量，又不造成组件间语义漂移。
- 后端 agent 不需要完整应用规格、前端规格或前端实现，只需要「指派给后端的意图 + 必须满足的边界 + 相关的常设上下文」。
- 递归举例：backend 可再拆出 `URL shortcode generation service` 与 `redirection service`，各自有自己的 What/How 与边界，最终组合满足应用级意图。

> [!warning] 易错点/难点
> [[Bounded Slice of Intent]] **不等于完全隔离**：领域术语（shortened URL、expiration）与组织级安全/编码规范属于 shared standing context，必须在应用级与所有组件间保持一致；只给组件发子任务而不同步术语表，会出现「同名不同义」的隐性缺陷。

---

##### 5.3.3 Architecture decision records as standing context（p162）

**核心考点/知识点**
- 代码能显示系统「如何工作」，却难以保留「为何这样设计」与「考虑过哪些替代方案」；[[Architecture Decision Records (ADR)]]（https://adr.github.io/）用于持久保存决策推理。
- 来源：Michael Nygard 在 *Documenting Architecture Decisions*（https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions）中提出 ADR 作为轻量方式，原始格式仅 **5 个字段**：`Title`、`Status`、`Context`、`Decision`、`Consequences`。
- 决策变更时**保留旧 ADR 并标记为 superseded**，新 ADR 记录修订后的决策与推理，从而保存架构演进历史而非仅当前状态。
- 在 AI-native 软件工程中，ADR 为 coding agent 提供 durable architectural context：起草 **How** 时参考既有 ADR，避免每次变更都重新讨论数据库 vs 扁平文件存储、是否采用 frontend/backend 拆分等问题。
- [[Architect]] 通过常设上下文**持续参与**：仅在现有架构上下文不足、需要做新架构决策、或需重审旧决策时才直接介入；其产出随即成为后续工作的 standing context。
- 架构上下文也有作用域：拆为 frontend/backend 属应用级决策；backend 内部结构决策仅属 backend 组件级。

> [!info] 建议复习原书图表：第 163 页（印刷页 158）- Figure 5.11
> 核心结论：[[ADR]]、[[Domain Glossary]]、[[Coding Standards]] 等 standing context 只在**适用的层级**参与规格编写；传给组件的 intent 被收窄为有界责任，而 standing context 可按相关性跨层参与（如领域术语与应用级/组件级 ADR 各司其职）。

| Standing context | 适用层级 | 在 SDD 中的作用 |
|---|---|---|
| Application-level ADR（前后端拆分、HTTP 边界） | 应用级 | 应用级 How 分配职责时直接复用，无需 Architect 反复出席 |
| Component-level ADR（backend 用 JSON 文件存储） | backend 组件内 | 组件级 How 的技术决策留档 |
| [[Domain Glossary]] / [[ontology]] | 跨层共享 | 保证 `shortened URL`、`expiration` 语义一致 |
| Coding Standards / Security Policies | 跨层共享 | 组织级约束在两端同时生效 |

**关键解析**
- ADR 把「人缺席时的架构判断」变成可检索、可复用的输入：Figure 5.10 中把应用拆成 frontend/backend 本身就是一个架构决策，一旦记录，后续每个特性都能按同一边界拆分，Architect 不必重复提供同一输入。
- 用 superseded 链保留历史还可防止 agent **回退到已被摒弃的旧方案**（例如为性能把协议/序列化机制换掉后，避免 agent 无意中退回旧协议）。

> [!warning] 易错点/难点
> - 不要把 ADR 当成一次性设计文档写完就归档进 `openspec/archive`：5.4.2 明确把 ADR 与 `boundary.md` 放在 `architecture/`（**openspec 目录之外**）才能在 archive 后继续作为常设上下文存活。
> - 别把组件局部决策（如 backend 用 JSON 文件而非数据库）写进应用级 ADR：作用域错配会让其他组件 agent 收到无关约束。

> [!question] 自测
> 1. 应用级 Tasks 与单仓库/组件级 Tasks 有什么本质区别？为什么组件测试全绿仍不够？
> 2. 列出三类上下文及其例子，并说明为什么「有界意图」不等于「上下文完全隔离」。
> 3. Nygard 原始 ADR 的 5 个字段是什么？决策被推翻时为什么要保留旧 ADR 并标记 superseded？

---

#### 5.4 Hands-on exercise: multi repo SDD（p164）

**核心考点/知识点**
- 目标：为 frontend + backend 应用搭建多仓库 SDD 工作流：
  1. 定制 [[OpenSpec]] 做**应用级 SDD**，依据架构输入在 frontend/backend 间分配责任，并在 [[Linear]] 上创建组件级工作项；
  2. 组件级工作项分别驱动各自仓库的 SDD 实现；
  3. 用应用级规格中的验收标准生成 acceptance test suite，对**集成后的应用**运行验证。
- 前置：复用 5.2.2 的 Linear + Linear MCP + [[Codex CLI]] 配置；建议**新建干净的 Linear project 并重新创建 issues**，便于与单仓库流程对比。
- 配套代码（`solution` 分支，commit history 对应讲解顺序，自行产出可能不同）：
  - `https://github.com/intent-driven-dev/url-shortener-app-spec`
  - `https://github.com/intent-driven-dev/url-shortener-be`
  - `https://github.com/intent-driven-dev/url-shortener-fe`

| 仓库 | 角色 | SDD 定制程度 |
|---|---|---|
| `url-shortener-app-spec` | [[Application Spec Repository]]，仅规格无实现 | 高：[[OpenSpec Custom Schema]] `app-level-sdd` + Gherkin + ADR + 验收测试 |
| `url-shortener-be` | [[Component Spec Repository]] + backend 实现 | 与 5.2.2 类似，另加本地 ADR 能力 |
| `url-shortener-fe` | [[Component Spec Repository]] + frontend 实现 | 与 5.2.2 类似，通过 Linear 子问题驱动 |

**关键解析**
- 本练习与 5.2.2 的核心差别不在工具，而在**应用级工作流形态被根本改变**（设计阶段要记录架构决策、tasks.md 要等待组件完成并做集成验证），因此需要从 `config.yaml` 的轻量指引升级到 custom schema。

> [!warning] 易错点/难点
> 三个仓库都需要能独立 push commit，原文建议先 fork 到自己的 GitHub 再 clone；若直接在原仓库改，后续对照与提交历史会丢失。

---

##### 5.4.1 Exercise introduction（p164）

**核心考点/知识点**
- **[[OpenSpec Custom Schema]]**：默认 schema 名为 `spec-driven`（`openspec init` 后写入 `openspec/config.yaml` 的 `schema` 键），它定义了 change proposal 的步骤数（**proposal → specs → design → tasks**）、各文件内容，以及步骤间依赖（proposal 完成后才能写 specs/design；design 完成后才能写 tasks），并可在生命周期各阶段注入指令（如 Linear MCP 调用）。
- 应用级仓库使用自定义 schema `openspec/schemas/app-level-sdd`（文档：`https://github.com/Fission-AI/OpenSpec/blob/main/docs/customization.md#custom-schemas`），其定制点：
  - `spec.md` 内嵌 [[Gherkin]] 步骤；
  - `design.md` 阶段联动 `boundary-clarification` 与 `adr` skill，产出 `architecture/boundary.md` 与 ADR；
  - `tasks.md` 模板先建验收测试套件、再等待组件完成、最后做集成验收。
- fe / be 仓库沿用 5.2.2 的近乎相同配置，只关注单一组件，agent 可通过 Linear MCP 拉取各自工作项。

**关键解析**
- 为什么不能只改 `openspec/config.yaml`：应用级 How 要记录架构决策、`tasks.md` 形状也完全不同，靠 context/rules 堆提示词会「confusing and hard to manage」；而 schema 是框架级扩展点，能同时约束**产物结构、步骤依赖与生命周期指令**。
- 原文强调自定义 schema 是更 sophisticated 的定制技术，并建议查阅最新 OpenSpec 文档。

> [!warning] 易错点/难点
> 不要把 custom schema 当成「换一份提示词模板」：它同时控制 artifacts 的生成顺序与依赖（`requires: ["specs"]` 等），写错依赖关系会导致后续步骤无法启动。

---

##### 5.4.2 Application level What, How, and Tasks（p165）

**核心考点/知识点**
- **新建变更**：在 `url-shortener-app-spec` 中运行 `$openspec-new-change pick an issue from Linear backlog`；首次同样绑定 Linear team/project，agent 列出 backlog（优先级相同、按最旧优先）：
  - `INT-46 — URL Creation`（`https://linear.app/intent-driven-dev/issue/INT-46/url-creation`）
  - `INT-47 — URL Expiry`（`https://linear.app/intent-driven-dev/issue/INT-47/url-expiry`）
  - 选定 `INT-46` 后用 `$openspec-continue` 依次推进 `proposal.md`、`spec.md`、`design.md`、`tasks.md`。
- **[[Gherkin]] 与 [[BDD]]**：用于通过具体示例描述期望行为的 DSL（https://cucumber.io/docs/gherkin/reference），常配 [[Cucumber]] 使用；结构为 `Feature` → `Scenario` → `Given`（前置上下文）/ `When`（动作）/ `Then`（预期结果），文件扩展名 `.feature`。人可读且机器可解析，把业务可读描述桥接到可执行验收测试，避免让 agent 自己解释散文式需求。
- **`spec.md` 定制**：保持 OpenSpec 的 [[delta specification]] 格式（`ADDED` / `MODIFIED` / `REMOVED` / `RENAMED` requirements），但在 Markdown 中嵌入 Gherkin 围栏；`Scenario` 声明在围栏外作 Markdown 标题、无 `Feature` 声明——这是**刻意设计**，既贴近 OpenSpec 格式又能确定性生成测试。
- **验证夹具（verification harness）的确定性转换**：组合当前规格 + 活跃变更规格 → 查找每个 requirement 下显式编写的 `Scenario` 标题 → 提取对应围栏内 Gherkin 步骤 → 以 capability 作为 `Feature`、requirement 名 + scenario 标题组合成 `Scenario`、围栏内容作为 steps → 输出 `.feature` 文件供验收测试基础设施执行。**不尝试从 `SHALL` 需求散文推导测试**；改步骤直接反映到生成的 feature 文件，确定性更高且省 token。
- 配套 skill：`.agents/skills/gherkin/SKILL.md` 指导 agent 写出可被 harness 处理的场景与步骤；也可更彻底地全量改用 `.feature` 文件，但那需要对 SDD 框架做侵入式改造，本书选择贴近 OpenSpec 以便跟进新版本。

Listing 5.5 `openspec/changes/url-creation/specs/url-creation/spec.md`（p168；原文 Gherkin 围栏被文本层抽取为乱码 `gherkin`，此处按语义恢复为 ```gherkin，仅摘录首条 requirement）：

````markdown
# URL Creation
## Purpose
Enable visitors to create a shareable short URL from a destination URL, see the
generated link, and follow it to the destination.
## ADDED Requirements
### Requirement: URL creation form
The system SHALL provide visitors with a URL creation form containing a
destination URL field and a button labeled **Shorten URL**.
#### Scenario: Visitor views the URL creation form
```gherkin
Given a visitor has opened the URL creation form
When the visitor views the form
Then a destination URL field is visible
And a button labeled "Shorten URL" is visible
```
````

**`design.md`、ADR 与边界定义**
- `spec.md` 只定义应用级 What，不关心单体还是分布式；设计阶段的 `boundary-clarification` skill 向人询问架构拆分（如 frontend-backend；可扩展 gateway、storage 等层），并追问各组件仓库 URL/本地路径。示例回答：
  - `Frontend: owns the creation form, input feedback, and generated-link result.`
  - `Backend: owns validation, short-code creation, mapping storage, and redirect resolution.`
- 为什么不能只写进 `design.md`：默认 OpenSpec archive 时**只保留 `spec.md` 的 What 到顶层 specs 目录**，`design.md` 的 How 被移入 archive，不被后续 change proposal 参考；agent 就得从代码反推前后端拆分与端口/协议/载荷决策，既耗 token 又可能只看到结果、丢掉推理。
- 持久化方案：`architecture/` 目录下的 [[ADR]]（采用 [[MADR]] minimal template，由 `.agents/skills/adrs/SKILL.md` 生成）与 `boundary.md`，由 `openspec/schemas/app-level-sdd/schema.yaml` 的 `artifacts` 链接到 design 步骤。**`architecture/` 在 `openspec/` 之外，因此 archive 后仍存活**；协议等重大变更用新 ADR supersede 旧 ADR，防止回退到旧方案。
- `boundary.md` 类似 [[SpecKit]] 在 plan 步生成的 `contracts/` 文件；HTTP REST 边界本可用 [[OpenAPI]] 描述，本练习为减少语法复杂度仍用 Markdown。它无需像 ADR 那样显性保留全部历史，靠版本控制即可，相关决策由 ADR 记录。

Listing 5.6 `openspec/schemas/app-level-sdd/schema.yaml`（p170；原文含 `...` 省略）：

```yaml
name: app-level-sdd
version: 1
description: Application proposal, Gherkin specs, architecture and component
handoffs
artifacts:
...
- id: design
  generates: "design.md"
  description: Application design
  template: design.md
  instruction: |
    Use .agents/skills/boundary-clarification/SKILL.md and
    .agents/skills/adrs/SKILL.md.
...
  requires: ["specs"]
```

Listing 5.7 `architecture/boundary.md`（p172）：

```markdown
# System boundary
## Shared Interfaces
### Interface: URL creation API
- Server: url-shortener-be.
- Client: url-shortener-fe, through its development server proxy.
- Protocol and operation: HTTP POST /shorten.
- Inputs, types, validation, and preconditions: JSON body { "longUrl":
"https://…" }. The server validates the destination URL.
- Outputs, statuses, body/headers, and observable effects: 200 OK with JSON {
"shortUrl": "http://localhost:3000/abc123" }. The server persists the generated
short code and its associated destination URL.
### Interface: Short URL resolution
- Server: url-shortener-be.
- Client: Browser navigation using the generated short URL.
- Protocol and operation: HTTP GET /:shortCode at http://localhost:3000.
- Inputs, types, validation, and preconditions: shortCode is the path segment
from a previously generated short URL.
- Outputs, statuses, body/headers, and observable effects: A stored short code
returns 302 Found with Location set to its associated destination URL.
- Errors and client handling: A malformed short code returns 400 Bad Request; an
unknown short code returns 404 Not Found.
```

**`tasks.md` 模板的三段结构**（`openspec/schemas/app-level-sdd/templates/tasks.md`，p173–174）
1. 用 `.agents/skills/acceptance-testing/SKILL.md` 基于 `spec.md` 的内嵌 Gherkin 建**验收测试套件**；测试对内部实现完全盲（blind），仅从 `design.md` 知道应用监听端口。
2. 在 Linear 为 frontend / backend 各创建 **sub-issue**，把 agent 所需信息全部写进子问题（本练习为简化起见让 fe 完全不必访问 app-spec 仓库）；创建子问题可能需要用户授权。任务清单要求**两个 sub-issue 都到 `Done`** 才能进入第 3 步。
3. 应用级仓库拉取 fe / be 代码到临时本地位置、启动两个组件、跑验收测试套件；全部通过后给应用级 issue 加评论请求人工验证，issue 保持 `In Progress`。

> [!info] 建议复习原书图表：第 174 页（印刷页 169）- Figure 5.12
> 核心结论：Linear sub-issues 可承载完整组件上下文，或链接到应用规格仓库以获取更多上下文（如 ADR）；子问题间的依赖还能指示领取顺序，因此**子问题的结构化方式本身就是人—人、人—agent、agent—agent 的协调机制**。

**关键解析**
- 「宏观 How 定义组件级 What」在实操中落地为：`boundary.md` 中的 `POST /shorten`（`{ "longUrl": "https://…" }` → `200 OK` + `{ "shortUrl": "http://localhost:3000/abc123" }`）与 `GET /:shortCode`（已存码 → `302 Found` + `Location`；畸形码 `400 Bad Request`；未知码 `404 Not Found`）同时约束两端，后端据此实现并测试 API，前端据此编写 mock server 独立验证。
- 验收测试与实现解耦：测试只依赖端口与规格，`$openspec-apply-change` 先建测试（此时应用不存在，测试预期失败），随后因两个 Linear 子问题未完成而**停在委托点**，形成天然的「先定义验收、再并行实现、最后集成验证」节奏。

> [!warning] 易错点/难点
> - **Listing 5.5 的 Gherkin 围栏在原文 PDF 文本层被抽取成 `gherkin`**，且该清单仅展示首条 requirement，非完整 `spec.md`；此处仅恢复围栏标记，不补写未展示的场景。
> - **Listing 5.6 的 `...` 是原文省略号**，不是合法 YAML；`requires: ["specs"]` 在原文缩进位置紧贴 `...` 之后，属文本层缩进信息丢失，复习时应按「design 依赖 specs」理解。
> - 不要把 `boundary.md` 当成长期决策记录：协议/序列化变更的理由必须进 ADR，boundary.md 只反映最新契约。
> - Linear 有「全部 sub-issues 完成后自动关闭父 issue」的 team 设置，5.4.4 要求**禁用**，否则应用级验收尚未执行父问题就被误关。

---

##### 5.4.3 Backend and frontend development（p175）

**核心考点/知识点**
- 两个 Linear sub-issue 各自包含**完整自包含（self-contained）的范围**，fe / be 仓库只处理与本仓库相关的作用域，无需互相参照应用级规格仓库。
- 应用级 `tasks.md` 第一步已生成验收测试套件；`verification` 文件夹把 Gherkin 段落抽成 `.feature` 文件，并用 [[CucumberJS]]（https://cucumber.io/docs/installation/javascript/）为验收标准语法中的每一行编写程序化 step definitions；测试用 [[Playwright]] 驱动浏览器（`chromium`）。
- **后端开发**（`url-shortener-be`）：运行 `$openspec-new-change pick an issue from Linear for Backend from URL shortener Project`，选 backend 子问题，按 proposal → spec → design → tasks 推进；验收标准依据 Linear 子问题中的 `boundary` 细节编写。
  - 该仓库也有 ADR 能力，用于记录**组件本地决策**（如用 JSON 文件存储而非数据库），ADR 留在 backend 仓库内，不放应用级规格仓库。
  - `boundary` 定义本身充当该仓库的测试依据：可按 HTTP API 生成测试模拟 UI 行为验证；完成后评审并把子问题置 `Done`。
- **前端开发**（`url-shortener-fe`）：运行 `$openspec-new-change pick an issue from Linear for Frontend from URL shortener Project`，同样跑完整 OpenSpec SDD；依据子问题中的 boundary 信息建 **mock server** 代表 `url-shortener-be`，从而隔离测试前端；完成后评审并把子问题置 `Done`。

Listing 5.8 Step Definitions derived from Gherkin Feature file（p175；原文含 `...` 省略）：

```javascript
import assert from 'node:assert/strict';
import { Before, After, Given, When, Then, setDefaultTimeout } from
'@cucumber/cucumber';
import { chromium } from 'playwright';
...
Given('a visitor has opened the URL creation form', async function() {
  await this.page.goto(origin + '/');
});
When('the visitor views the form', async function() {
  assert.equal(new URL(this.page.url()).pathname, '/');
});
Then('a destination URL field is visible', async function() {
  assert.equal(await field(this).isVisible(), true);
});
Then('a button labeled {string} is visible', async function(label) {
  assert.equal(await this.page.getByRole('button', {
    name: label,
    exact: true
  }).isVisible(), true);
});
```

| Gherkin 步骤（Listing 5.5） | CucumberJS + Playwright 断言（Listing 5.8） |
|---|---|
| `Given a visitor has opened the URL creation form` | `await this.page.goto(origin + '/')` |
| `When the visitor views the form` | `assert.equal(new URL(this.page.url()).pathname, '/')` |
| `Then a destination URL field is visible` | `assert.equal(await field(this).isVisible(), true)` |
| `And a button labeled "Shorten URL" is visible` | `getByRole('button', { name: label, exact: true }).isVisible() === true` |

**关键解析**
- 这条从 `spec.md` → `.feature` → step definitions → Playwright 浏览器断言的链路，把「业务可读示例」变成**确定性验收**：规格步骤改动会直接反映到生成的 feature 文件，无需 agent 每次重新解释散文。
- 前端用 mock server、后端用 HTTP API 测试各自独立验证，而应用级验收测试对内部实现完全盲、只看端口与整体行为，三者构成「组件自验 + 集成验收」双保险。

> [!warning] 易错点/难点
> - Listing 5.8 在原文中只有片段（含 `...`），`origin`、`field(this)`、`Before`/`After` 的具体实现未给出；不要把它当作可直接运行的完整文件。
> - 后端 ADR 属于 [[Local Standing Context]]：若把「用 JSON 文件存储」写进应用级 ADR，会给 frontend 带来无关约束，也违背 5.3.3 的作用域原则。

---

##### 5.4.4 Completing the URL creation verification（p177）

**核心考点/知识点**
- 前提：frontend 与 backend 两个 Linear sub-issues 均已 `Done`。
- 在 `url-shortener-app-spec` 再次运行 `OpenSpec apply`：此前建好的验收测试套件现在对集成应用运行并通过；随后把应用级 Linear issue 置 `Done`，并执行 `OpenSpec archive`。
- **必须禁用 Linear team 设置「全部 sub-issues 完成时自动关闭父 issue」**，否则应用级验收完成前父问题会被提前关闭。
- 验收测试报告中的场景与 Listing 5.5 在 `spec.md` 里起草的场景**完全一致**——这是「规格 → 验收测试」闭环的确定性证据，并为未来变更提供安全网。

> [!info] 建议复习原书图表：第 177 页（印刷页 172）- Figure 5.13
> 核心结论：全绿的验收测试报告为「coding agent 已达成整体应用级意图」提供证据；`spec.md` 中的 acceptance criteria 与由它们生成的验收测试共同构成后续演进的强上下文与安全网，是 SDD 验证闭环的落点。

**关键解析**
- 集成验证流程：应用级规格仓库已知 fe / be 两个仓库位置 → 拉代码到临时目录 → 启动两个组件 → 跑基于 `spec.md` 的验收测试 → 通过后评论请求人工验证（issue 仍 `In Progress`）→ 人工确认后置 `Done` 并 archive。
- 与 5.2.2 单仓库练习相比，多仓库额外多出「子问题委派 + 集成验收」两步，而应用级 spec 与组件级 spec 各自保持有界、互不污染。

> [!warning] 易错点/难点
> - **不要让父 issue 随子 issue 自动关闭**：子 issue 全绿只代表组件各自达标，`Done` 的应用级工作项必须以集成验收通过为前提。
> - 验收报告的场景若与 `spec.md` 不一致，说明 harness 转换或手写测试偏离了规格，此时应修 harness/规格而非放宽测试。

> [!question] 自测
> 1. 为什么应用级仓库用 `app-level-sdd` custom schema，而不能用默认 `spec-driven` + 几段 `config.yaml` 提示应付？
> 2. `spec.md` 中为什么把 `Scenario` 写在围栏外、且没有 `Feature` 声明？verification harness 如何把它转成 `.feature` 文件？
> 3. `architecture/boundary.md` 中 `POST /shorten` 与 `GET /:shortCode` 的状态码与错误约定分别是什么？
> 4. 为什么 Linear 的「子问题全完成自动关闭父问题」设置必须关闭？

---

#### 5.5 Human-centric to agent-centric（p178）

**核心考点/知识点**
- 5.2–5.4 的定制（项目板集成、多仓库）**刻意不要求大幅改动团队结构**，目的是低门槛采用 SDD、逐步建立信心。
- 随信心增长，可逐步把工作流委托给 agent：自动领取已规格化的工作项、无需 Engineer 逐项发起；[[Context Switching]] 对人昂贵，对每次任务都从零重建上下文的 agent 却更自然。
- 由此需要重新审视三类「为人类约束而生」的结构：固定时间盒 [[Sprint]]、容量规划（capacity planning）、以及主要用于人际协作的项目管理系统；核心提问是——**哪些约束是人类特有的，agent 是否必须继承？**

| 结构 | 为人的什么约束而存在 | agent 视角是否需要继承 |
|---|---|---|
| Sprint 固定边界 | 保护工程师专注、免受 constantly changing priorities 干扰 | 不必用 Sprint 限制 agent 执行，但规划/协作/业务同步仍有用 |
| 容量规划 | 人脑一次只能持有限上下文 | agent 执行容量可弹性扩展，但**交付容量**仍受人工评审约束 |
| Project Board | 人际协作、可见性、度量 | 可演进为人与 agent 共用的 [[Intent Routing]] 面 |

**关键解析**
- 从 human-centric 到 agent-centric 是**渐进授权**，不是「把现有 SDLC 直接自动化」：agent 受不同约束，工作流、团队边界与软件架构都可能需要重新设计（5.6 再次强调）。

> [!warning] 易错点/难点
> 「agent 不需要 Sprint 保护」≠「取消 Sprint」；人类仍在流程中，Sprint 对 planning、collaboration、review、business synchronization 仍有价值，应区分**规划节奏**与**执行闸门**。

---

##### 5.5.1 Increasing agent autonomy（p178）

**核心考点/知识点**
- 5.2–5.4 中由人手工完成的动作：从看板领 ready 工作项 → 切到对应仓库 → 给 coding agent 提供上下文 → 评审 → 运行必需检查 → 提 PR。其中**大量步骤不需要人类判断**。
- 自动化形态：工作项在看板变为 ready 本身就是**触发信号**；agent 在 branch 或隔离 sandbox 中操作，直接 raise pull request，无需人发起；多个 ready 工作项可并行由多个 agent 处理。
- 支撑自治的三类确定性护栏：deterministic tests、linter-based reviews、既有 [[CI]] pipelines——目标是**不让自治仅仅转化为更重的评审负担**。
- harness 越丰富，人越不必反复检查同一批事项，人类参与可集中在真正需要判断的决策上。

**关键解析**
- 自治的前提是「意图已充分规格化 + 上下文已显式化 + 验证可自动化」；三者缺一，提高自治只会放大错误产出。
- 分支/sandbox 仍是可丢弃候选结果的隔离边界，与 5.2.1 一致；ready 状态同时承担「信号」与「准入」双重语义。

> [!warning] 易错点/难点
> 不要把「提高 agent 自治」简化为去掉人工评审：护栏（tests / linter / CI）必须先足够强，否则 agent 并行产出的 PR 会把评审环节压垮，整体吞吐反而下降。

---

##### 5.5.2 Context switching and sprint boundaries（p179）

**核心考点/知识点**
- 人类的一天中「上午审 frontend、下午排查生产事故、晚上解性能问题」在能力上可行，但**深度工作需要时间积累理解**，频繁打断并强制重建上下文会显著损害效率，因此 Sprint 与专注保护对人类有意义。
- agent 每个 session 从零上下文开始（no knowledge of our application）——这看似劣势，却是**优势**：若 harness 围绕「zero-context start」设计，重建上下文本就是任务开始的一部分，上一任务是 frontend、backend 还是别的，影响大幅降低。
- 因此 agent 完成一个工作项后，只要下一个工作项具备足够的 intent 与 context，**没有内在理由等到下个 Sprint 才开始**；Sprint 不必以同样方式约束 agent 执行。

| 维度 | 人类工程师 | Coding agent |
|---|---|---|
| 初始上下文 | 长期累积，切换需重建 | 每 session 零上下文，按 harness 显式注入 |
| 上下文切换代价 | 高，破坏深度工作 | 低，已内化为启动流程 |
| Sprint 边界的作用 | 保护专注、稳定优先级 | 不必约束执行；仍服务于人的规划与同步 |

**关键解析**
- 这一节把 [[Intent Harness]] 的「显式上下文」从工程细节上升为**组织节奏设计的前提**：正因为有 bounded intent + shared/local standing context，agent 才能安全跨越任务与领域边界，而不必靠 Sprint 保护专注。

> [!warning] 易错点/难点
> 「zero-context start 是优势」只在**上下文已被显式写入持久制品**时成立；如果团队仍依赖 tribal knowledge，则每个新 session 都会重复缺失同一批信息，零上下文就变成纯劣势。

---

##### 5.5.3 Elastic capacity and work in progress（p179）

**核心考点/知识点**
- [[Elastic Capacity]]：可以方便地创建额外 agent 执行上下文，而不要求某个人把它们都放进工作记忆。
- **关键区分**：[[agent execution capacity]] ≠ 整体交付 capacity。原文具体数字示例：**启动 10 个 agent 任务很容易，但同时处理 10 个需要评审、澄清、架构判断、产品决策或其他人类参与的任务则未必可行**。
- 因此即便从固定 Sprint 走向持续流，[[Work in Progress (WIP)]] 限制仍然有用：一旦工作在 review、verification、integration 或其他人机交互点堆积，继续提高 agent WIP 不会改善整体吞吐。
- 弹性容量的进阶用法不止「并行做更多」：可用**两种不同技术路径实现同一功能并对比测试结果**，把「哪种栈性能更好」的争论变成实测。

| 策略 | 何时适用 | 代价/风险 |
|---|---|---|
| 并行 fe + be | 工作真正独立，或并行确有价值 | 协调与集成验证成本高 |
| 顺序 fe ← be | 后端先做，前端 agent 以真实后端为参考实现并验证客户端 | 总时长可能更短、协调更少 |
| 双方案对照实现 | 技术选型争议需实测证据 | 需要额外验证与取舍成本 |

**关键解析**
- 并行本身不是目标；目标是**改善「意图 → 已验证软件」的流动**，而不是「让每个 agent 都忙」或最大化并发量。WIP 限制应施加在**瓶颈（人工评审/决策点）**而非仅施加在 agent 执行端。

> [!warning] 易错点/难点
> 传统认知「前后端并行一定更快」在 agent 场景下未必成立：后端先落地后，前端 agent 可拿真实 API 而非 mock 作参照，反而省去协调与返工；弹性容量是手段，不是 KPI。

---

##### 5.5.4 From worktracking to intent routing（p180）

**核心考点/知识点**
- 看板此前已不只是记录「谁在做什么」，而是通过暴露**意图状态与依赖关系**来管理意图流：应用级工作项 → 组件级工作项 → 实现。
- 对人agent 都有用的状态：`Ready`、`In Progress`、`Blocked`、`Ready for Review`。
- **跨仓库状态驱动的接续流程**（意图路由示例）：
  1. [[Application Spec Repository]] 中的应用级 agent 等待各组件仓库的组件级工作完成；
  2. 组件 agent 完成后把各自 sub-work item 置 `Ready for Review`（或 `Done`），该**状态变化即信号**；
  3. 应用级 agent 被唤醒，运行完整应用、按应用级 acceptance criteria 验证；
  4. 验证完成后把整体工作项置 `Ready for Review`，此处可能需要人类整体评审。
- **阻塞与求助**：agent 因缺少意图、需要架构决策、或遇到环境问题时，可通过看板发出信号（如 `Blocked`）；问题解决后同一 agent 或另一个 agent 可凭持久上下文与工作流状态重建上下文并继续。
- 结论：Project Board 从「跟踪人类工作的机制」演进为**人与 agent 共用的 [[Intent Routing]] 路由器**。

| 状态 | 发出者 | 对谁构成信号 |
|---|---|---|
| `Ready` | 人 / 上游规格完成 | agent 可领取执行 |
| `In Progress` | 执行中的 agent | 协调方知晓占用 |
| `Blocked` | 缺意图/架构决策/环境的 agent | 人类或另一个 agent 来解阻 |
| `Ready for Review` | 组件 agent / 应用级 agent | 下游 agent 继续集成，或人工整体评审 |

**关键解析**
- 意图路由成立依赖两件事：**持久上下文**（spec、ADR、boundary）与**工作流状态**（看板状态/依赖）；二者使「任意 agent 接续任意 agent 的工作」成为可能，而不必把会话历史当唯一载体。
- 这也解释了 5.2.2 为什么强调把评论、状态与映射留在看板/仓库中而非藏在 agent 会话里（[[Figure 5.8]]）。

> [!warning] 易错点/难点
> 状态机必须无歧义：若 agent 把「自验通过」与「人工验收通过」都写成 `Done`，下游集成或人工评审会被错误触发；应明确区分 `Ready for Review` 与 `Done` 的语义及谁有权迁移。

---

#### 5.6 Summary（p181）

**核心考点/知识点**

| 总结要点 | 可执行结论 | 关联章节 |
|---|---|---|
| 集成而非替换 | 保留已有价值系统，渐进演进到 agent-centric，不做一次性破坏性切换 | 5.1、5.2、5.5 |
| 规格与代码同仓、看板作协作面 | 看板保持在人—人协调与进度可见性上的作用，同时提供引入 SDD 前后的度量基线 | 5.2.1、5.2.4 |
| agent 参与看板两侧 | 上游经 [[Discovery]] 塑形工作项，下游在意图充分规格化后独立执行 | 5.2.3、5.5.1 |
| 应用级 SDD 保留整体意图 | 按 [[Architectural Decomposition]] 与 [[API Boundary]] 把责任分发给组件级 SDD | 5.3.1、5.3.2 |
| 有界意图 + 常设上下文 | 组件只处理 [[Bounded Slice of Intent]]，由 shared / local [[Standing Context]] 补充必要知识，避免上下文过载 | 5.3.2、5.3.3 |
| ADR 让架构师通过上下文参与 | [[ADR]] 持久化决策与推理，Architect 不必出席每次规格编写会 | 5.3.3、5.4.2 |
| 人工参与由多到少 | 采用初期保留较多人工以摸清上下文、决策、验证与判断点，随信心增长改进 harness 并逐步委托 | 5.2.4、5.5 |
| 重审「人类约束」 | 走向 agent-centric 不是自动化现有 SDLC，而需重新审视围绕人类约束形成的工作流、团队边界与软件架构 | 5.5 |

**关键解析**
- 全章可压缩成一句操作口诀：**「先接板、再分仓、用边界切意图、用 ADR 留上下文、用验收测试闭环、用状态做路由」**；每一步都保留退路，可独立采用并度量。

> [!warning] 易错点/难点
> 不要跳步直接追求「完全自治」：跳过 5.2.4 的基线与 5.2.1 的保守交接，会失去判断哪些环节需要人类判断的证据，也无法判断工作项粒度是否适合 agent。

> [!question] 自测（全章综合）
> 1. 从 Backlog 到 Done，画出人、agent、Project Board、代码仓库规格四者的交互顺序，并指出评审失败时的回退路径。
> 2. 应用级 SDD 与组件级 SDD 在 What / How / Tasks 三项上分别有何不同？为什么必须做应用级验收测试？
> 3. 说明 `openspec/config.yaml`、`openspec/linear.yaml`、`openspec/changes/<change>/linear.yaml`、`architecture/boundary.md`、ADR 各自存放什么、何时被读取、archive 后是否存活。
> 4. 为什么「启动 10 个 agent 任务」不等于「交付能力提升 10 倍」？WIP 限制应加在哪一环？
> 5. 看板如何从 worktracking 演进为 intent routing？举出 `Ready for Review` 与 `Blocked` 两个状态的具体触发者与被触发者。

### Chapter 6: The Intent Harness as a deliverable: engineering for reuse（p182）

> [!abstract] 本章主线
> 把在前几章随 URL shortener 一起长出来的 [[Intent Harness]] 变成**独立可交付物**：先把「可复用行为」与「应用专属信息」切开（6.1），再以 [[Intent Harness capability]] 为单位分多轮抽取、独立评估与分发（6.2），随后以 [[SDD mental model]] 为骨干把能力组合成 [[Intent Harness template]]（6.3），最后把维护当成独立产品的生命周期：用 [[Usage evidence]] / [[Ablation]] 持续验证并 [[Pruning]]（6.4）。本章的终极立场是「**能力可独立演化，组合可整体采用，但意图表达与结果对齐验证的所有权必须留在自己手里**」。

> [!tip] 复习定位
> 本章是「产品化与治理」章，复习时抓住 **5 组硬骨架**：① 应用上下文 vs 可复用能力的边界表（ADR / Glossary 各拆成「数据归应用、行为归 harness」）；② 三类能力抽取边界（[[Independent capabilities]] / OpenSpec custom schema 等 [[Workflow capabilities]] / 挂在 [[Specialized agent]] 上的工程约束）；③ 全套原样清单：Listing 6.1 `adrs` skill、Listing 6.2 `evals/adrs/cases.json`、Listing 6.5 `linear-driven` `schema.yaml`、Listing 6.6–6.8 `senior-engineer` 定义与 `openspec/config.yaml`；④ 架构心智模型（[[SDD mental model]] 为骨干、工具可插拔，但不预先做统一接口）；⑤ 维护闭环「观察到的意图丢失 → 引入能力 → 评估 → 隔离复用 → 组合 → 证据驱动的剪枝」。
> 页码提示：MEAP 版印刷页码 = PDF 页码 − 5（PDF p182 = 印刷 p177，PDF p212 = 印刷 p207）。本片 PDF 文本层仅含 Figure 6.1–6.3 的图题、**未含图像本身**；Listing 6.3/6.4/6.5/6.6/6.7/6.8 均为节选（含 `...`），已逐处标注。

**核心考点/知识点**

| 原书「This chapter covers」六条 | 对应落点 |
|---|---|
| Separating Intent Harness from the application | 6.1：边界是「可复用行为」与「应用拥有的信息」 |
| Extracting and independently evaluating reusable capabilities | 6.2.1–6.2.3：`interview` / `glossary` / `adrs` skill + `evals/adrs/cases.json` |
| Treating the SDD mental model as the backbone | 6.3.1：Figure 6.3，依赖心智模型而非 OpenSpec / Spec Kit |
| Composing capabilities into opinionated templates | 6.3.2：[[Intent Harness template]]、应用级/组件级模板组 |
| Distributing the Intent Harness for reuse across teams | 6.2.3 Git 仓库分发、6.2.5 `linear-driven` schema 安装提示词 |
| Maintaining and evolving as an independent deliverable | 6.4：[[Ablation]] vs [[Pruning]]、模型升级后的成本再评估 |

- [[Intent Harness]] 的构成：`[[Spec-Driven Development (SDD)]]` + 可复用 agent skills + 与项目管理系统等外部系统的集成；职责是把原始想法经与 AI agent 对话提炼为**可验证的意图**，并沉淀为 [[specification]]、tests 等持久制品，用以指导 [[Execution Harness]] 生成对齐的实现。
- 前几章的形态是「随应用一起演化、只服务该应用」；本章要把它变成可跨项目/跨团队配置与定制的独立交付物，且**维护责任也独立于使用该 harness 的应用**。

**关键解析**
- 复用不是把整个仓库打包：一个项目里跑通的 [[Intent Harness]] 配置未必适合另一个项目，因此正确单位是「能力」而非「整套 setup」。
- 抽取顺序是**分多轮（multiple passes）**：先抽不依赖 SDD 框架、主要是 skill 文件与可复用脚本的 [[Independent capabilities]]，尽早给他人用并拿反馈；后抽与 [[Project Board]] 等外部系统耦合的 [[Workflow capabilities]]，因为这类能力同时涉及独立能力与外部集成，隔离/评估/分发成本更高。

> [!warning] 易错点/难点
> - 别把「可复用」理解成「通用抽象要一步到位」。6.2.5 明确反对一开始就为 Linear 集成造框架无关抽象：只在出现跨框架/跨工作流的真实需求时才重新划定边界。
> - 别把 [[Intent Harness]] 当成应用仓库的一部分一起交付：ADR、[[Glossary]]、feature-specific specs 归应用；处理它们的**行为**才归 harness。

> [!question] 自测
> 为什么说「先整体抽取 Intent Harness」不是务实路线？第一轮应该优先抽哪类能力，理由是什么？

---

#### 6.1 Isolating the Intent Harness（p183）

**核心考点/知识点**
- 隔离的第一步是**盘点耦合来源**：逐个检查每个 skill、agent 配置、SDD 工作流定制对意图表达过程的贡献，以及它依赖哪些应用专属上下文。
- 书中 URL shortener 的两处改进说明了归属分层：
  - 在 What/Discover 对话里补充问题以暴露 authentication 相关歧义 → 属于工作流/访谈行为；
  - 改 [[specification]] 格式以支持可用于生成验收测试套件的 [[Gherkin]] scenarios → 属于制品定义与验证机制。
- 落地位置分三类：SDD 框架配置或制品定义（如 OpenSpec 的 `config.yaml`、[[Spec Kit]] 的 `constitution.md`）、SDD 框架扩展机制（如 OpenSpec custom schema）、以及框架周边的 skill/脚本。

**关键解析**
- 关键判断句式：**「它是否含应用专属行为？」** 不含 → 归 [[Intent Harness]]；含 → 归应用。隔离出每个能力后，还能脱离其诞生项目独立评估（类似单元测试 vs 端到端测试）。
- 目前（本章起点）[[SDD workflow]] 已成为 [[Intent Harness]] 生长的**骨干（backbone）**，但能力与应用的边界「尚未清晰建立」，所以要先做概念切分，再做逐个抽取。

> [!warning] 易错点/难点
> - 「概念上分开」≠「物理上分开」：Figure 6.1 时点实现代码、应用上下文、SDD 框架与周边能力仍共处同一仓库；切勿误以为本章一开始就已完成目录级隔离。

> [!info] 建议复习原书图表：第 184 页（印刷页 179）- Figure 6.1
> 核心结论：此阶段 [[Intent Harness]] 仅在概念上与应用分离；应用代码与应用专属上下文必须留在应用，harness 的可复用能力则可逐步隔离、逐个抽取。

---

##### 6.1.1 Intent Harness and application（p183）

**核心考点/知识点**
- URL shortener 仓库里混杂了四类东西：① 应用代码；② 特性级 [[specification]] 与 [[Standing Context]]（[[ADR]]、[[Glossary]]）；③ skills、SDD 框架配置、制品格式；④ 与 [[Project Board]] 等外部系统的集成。
- 两组具体的「数据 / 行为」切分：

| 对象 | 归应用（数据 / 专属信息） | 归 Intent Harness（可复用行为） |
|---|---|---|
| [[ADR]] | 该应用具体做过的架构决策及其理由（如 URL shortener 的存储、短码决策） | 每次变更时对照既有决策审查、发现矛盾或回归、必要时起草新 ADR 或取代旧 ADR 的工作流 |
| [[Glossary]] | 领域术语及其定义（如 `active short link`） | 查找相关术语、保持一致用法、识别冲突术语、必要时提出新定义的能力 |

- ADR 场景的真实交互：写规格时 agent 需先读相关 ADR，判断提案是否与既有决定冲突或引入新的架构选择；再依据人的回答决定要不要起草新 ADR——**审查与记录流程无应用专属行为**，因此属于 harness。

**关键解析**
> [!note] 核心边界（原文 NOTE）
> [[Intent Harness]] **只包含**可复用的 behaviour、workflows、integrations、engineering constraints；**不包含**应用专属信息，它只是「作用于」使用它的应用所拥有的信息。记忆口诀：**数据归应用，行为归 harness**。

- 不要急着「整体抽出」：某项目中的配置形态无法假定在别的项目可用；更务实的做法是把每个 agent skill、规格格式、配置各抽成一个 [[Intent Harness capability]]，再由采用方按需组合。

> [!warning] 易错点/难点
> - 最常见的误判是把 ADR 文件本身或 glossary 文件当成 harness 的一部分打包分发——那等于把 A 项目的领域知识塞进 B 项目。分发的应是 skill 与模板，不是应用数据。
> - 同理，特性级验收场景（[[Gherkin]] scenarios）描述的是应用期望行为，属应用；「从场景推导验收测试并运行」的机制才属 harness。

---

##### 6.1.2 Intent Harness Capabilities（p185）

**核心考点/知识点**
- 定义：**[[Intent Harness capability]] = harness 中可复用的一个部分，对意图的引出（eliciting）、捕获（capturing）、保存（preserving）或验证（verifying）有贡献**。
- 能力在「独立有用程度」与「对 SDD 框架/其他能力的耦合紧密度」两个维度上不同：

| 能力类型 | 例子 | 与 SDD 框架的耦合 | 抽取/评估/分发方式 |
|---|---|---|---|
| 可独立使用 | [[Interview skill]]、[[Glossary skill]]、[[ADR skill]] | 低 | 作为独立 skill 抽取，可脱离 SDD 单独 eval |
| 与特定框架紧耦合 | SDD 生命周期与 [[Project Board]] 集成 | 高（OpenSpec custom schema） | 随框架定制一起分发 |
| 贴近执行期 agent | 编码标准、工程约束 | 中（经工作流调用） | 绑定到 [[Specialized agent]]，按需渐进披露 |

- 隔离的四个实用理由：① 复用；② **独立评估**（不必为了检查「验收测试是否按 Gherkin 场景生成」而跑完整个 SDD 工作流，类比单元测试）；③ 维护所有权更清晰；④ 减少 SDD 框架配置臃肿——[[Spec Kit]] 的 `constitution.md` 会随时间膨胀并混入异质信息，把编码标准分离、仅在 agent 从规格生成代码时参与，可获得更有针对性的 [[Progressive disclosure]]。

**关键解析**
- 「按有意义复用的边界切分」而非「一刀切整包」是本章的核心方法论：边界同时服务于**复用、评估、维护、剪枝**四件事。
- 上下文膨胀（[[Context bloat]]）不仅是 token 成本问题，还会稀释 agent 对关键约束的注意力；渐进披露把约束放到其真正生效的阶段。

> [!warning] 易错点/难点
> - 不要把「在 SDD 工作流中被用到」等同于「必须写进 SDD 框架配置」：6.2.6 的编码标准就是反例，它挂在 specialized agent 上，由 apply 阶段引用。
> - 独立评估并不等于可以永久脱离 SDD：6.2.6 末尾指出，独立能力在结构化 SDD 工作流中效用会显著提升（例如 What/How/Tasks 给访谈限定焦点）。

---

#### 6.2 Extracting Intent Harness capabilities（p185）

**核心考点/知识点**
- 抽取策略：**多轮（multiple passes）**。
  - 第一轮：抽 [[Independent capabilities]]（多为 agent skill 文件与可复用脚本），越早分享越早拿到反馈，同时先建立「如何分享能力」的基础机制。
  - 后续轮：抽更复杂的 [[Workflow capabilities]]（如与项目管理系统集成的 SDD 工作流定制），它们通常是「独立能力 + 外部系统集成」的组合，隔离、评估、分发都更费力。
- 挑选首个抽取对象的两条准则：
  1. **复杂度低**：涉及 skill 文件数、外部系统集成、tool calls、评估方式都尽量少；
  2. **有真实需求**：最好自己就想在下一个项目复用——「自己是第一个客户」，此时甚至只需把 skill 文件拷贝过去，无需复杂分发机制，但足以暴露哪些输入需要参数化。

**关键解析**
- 「没有需求的能力」不必强行做复用分发：仍可为了本地维护而隔离与评估，但只会留下一份「已抽取能力清单」，无法完成复用闭环。原文此处有笔误 `ruse`（应为 `reuse`）。
- 早期用「复制文件」这种看似粗糙的分发方式，反而能最快回答「哪些输入必须参数化」「哪些路径要可配置」这类设计问题。

> [!warning] 易错点/难点
> - 不要在没有任何下游需求时先搭一套复杂的版本化/安装分发平台；分发机制是「交付关注点（delivery concern）」，可以随采用范围演化。
> - 复杂度判断不只看文件数量，还要看评估成本：需要外部系统凭证或完整工作流才能验证的能力，不适合做第一轮。

---

##### 6.2.1 Independent capabilities（p186）

**核心考点/知识点**
- 独立能力的抽取难度变量：agent skill 文件数、外部系统集是否涉及、tool calls、评估方式。
- 三个样板能力（均为「行为归 skill、上下文归应用」）：

| 能力 | 可复用行为（进 skill） | 应用专属上下文（留在应用） | 独立评估方式 |
|---|---|---|---|
| [[Interview skill]] | 问题如何呈现（单选/多选、一次一问、汇总成 markdown 澄清文档）、提问数量上限、何时继续 | 该问什么、按什么顺序问（如安全需求优先于 UX 细节） | 给一份含已知歧义的样例需求，看是否暴露这些歧义 |
| [[Glossary skill]] | 查既有术语、一致使用、检测冲突术语、提出新定义、引用所用术语 | 术语与定义（如 `active short link` = 存在 + 未过期 + 仍可重定向） | 给术语表与含不一致用法的草稿，看是否纠正 |
| [[ADR skill]] | 找相关既有决策、用于设计讨论、识别矛盾/回归、必要时记录或取代决策 | `architecture/adrs/` 下的实际 ADR 文件 | 给 fixture ADR + 提议设计，查四类判断（见 6.2.2） |

- **访谈能力的三方分工**（原文核心结构化结论）：`[[Interview skill]]` 决定**对话如何进行**；[[SDD workflow]] 提供**对话目的**（What/Discover 问业务行为、How/Design 问数据结构与架构选择、Tasks 问工作如何组织）；**应用**提供**相关上下文**。
- **Glossary 的收益链**：减少重复解释 → 提高规格的 [[semantic density]] → 规格更短、更易评审 → 降低人机理解落差 → 更省 token（[[Token efficiency]]）。要求 agent 在起草规格时**引用（cite）所依赖的术语**，既是使用证据，也是上下文使用信号（某定义极少被引用 → 排查是 agent 绕过它，还是它已不再相关）。
- **规格冗长与评审疲劳**（原文独立小标题 `SPECIFICATION LENGTH AND REVIEW FATIGUE`）：术语一致只是减少冗余的副产物；AI 起草的规格仍可能含填充词与复杂句式。书中给出两个补充手段：
  - [[Caveman skill]]：`https://github.com/juliusbrussee/caveman`，通过删去 AI 回复中的 filler 处理啰嗦；
  - [[ASD-STE100]]（Simplified Technical English）：Andrej Karpathy 建议用于提升 AI 生成文本可读性，原为航空维修手册设计，兼顾母语与非母语读者，`https://www.asd-ste100.org/`（其推文 `https://x.com/karpathy/status/2105819303471976479`）。
- **ADR skill 完整清单（Listing 6.1 原样保留）**：接受可选 `adr_location` 参数，默认 `architecture/adrs`（相对项目根解析）；用于读决策、建记录、确定下一个数字文件名；`0001-<decision>.md`；格式引用 `assets/adr-template-minimal.md`（基于 [[MADR 4.0.0]]）；新记录前置 `status: proposed` YAML frontmatter，**不得从「文件已创建」推断 accepted**，须遵循项目实际决策权威；取代决策时建 successor，双向 `supersedes` / `superseded-by` 链接并保留历史理由；不为填充目录而建空 ADR。

```markdown
---
name: adrs
description: Consult and record durable architectural decisions during design.
Use when a significant lasting choice needs rationale and consequences.
---
# ADRs
Reuse accepted decisions without asking for confirmation again. Accept an
optional `adr_location` parameter, defaulting to `architecture/adrs`, and resolve
relative paths from the project root. Use this directory for reading decisions,
creating records, and determining the next numeric filename. Read existing ADRs
before making architectural decisions. Create an ADR for a consequential
boundary, persistence model, external dependency, or similar choice whose
rationale should survive the change. Routine implementation choices do not
require an ADR.
Use the next available numeric filename, such as `0001-<decision>.md`. Read and
use [the MADR minimal template](assets/adr-template-minimal.md) for every new
ADR, based on [MADR 4.0.0](https://github.com/adr/madr/blob/4.0.0/template/adr-
template-minimal.md). Preserve its headings and replace its placeholders with the
context, considered options, chosen option and justification, and positive and
negative consequences. Link related specs or prior ADRs within the relevant
sections.
Prepend YAML frontmatter with `status: proposed` for a new undecided record.
Distinguish a proposed decision from an accepted decision and follow the
project's actual decision authority; do not infer acceptance from file creation.
Record an accepted status only when supported by that authority.
When replacing a decision, create a successor and link both records with
supersedes/superseded-by references and their status. Preserve the historical
rationale. Do not create empty ADRs merely to populate the directory.
```

> [!info] 建议复习原书图表：第 189 页（印刷页 184）- Figure 6.2
> 核心结论：记录与复用架构决策天然绑定规格的 How/Design 阶段，一次变更做出的决定会沉淀为后续变更的 [[Standing Context]]；但该 [[ADR skill]] 也可脱离 SDD 独立运行（例如 agent 在 plan mode 下基于既有 ADR 形成实现方案）。

**关键解析**
> [!note] 独立能力的统一分离模板
> **skill 承载行为、应用拥有数据、工作流提供触发时机**。Interview 由 What/How/Tasks 给目的，ADR 由 How/Design 给时机，Glossary 贯穿规格起草；`adr_location` 默认 `architecture/adrs`、格式资产 `assets/adr-template-minimal.md`（MADR 4.0.0）、新记录 `status: proposed` 是必须记住的具体参数。

- ADR skill 把 `adr_location` 参数化、把 ADR 模板文件作为 skill 资产（而非 ADR 本身）打包，正是「哪些归能力、哪些归项目」的具体工程答案；原文还指出若想更通用，连 ADR 格式也可下放给项目决定（团队约定 vs 项目自选）。

> [!warning] 易错点/难点
> - 仅让 agent「问问题」会得到过长对话：若不给起始问题集，它可能花大量时间澄清 UX，而真正高优先级的是安全需求。
> - `status: proposed` ≠ `status: accepted`；Listing 6.1 明确禁止把「创建了文件」当作决策已被批准，也禁止 agent 编造用户理由。
> - 原文笔误：`GLossary`（p188）、`ruse`（p186，应为 reuse）、`without us having to through an entire SDD workflow`（p190，多出 through）。此处按正确语义书写，不替原文圆饰。

---

##### 6.2.2 Evaluating independent capabilities（p192）

**核心考点/知识点**
- 独立能力可用**小而受控的样例**评估，无需跑完整 URL shortener 应用：
  - [[Interview skill]]：给含歧义的需求，看它问哪些问题；
  - [[Glossary skill]]：给术语表与含不一致用法的草稿，看是否发现并统一；
  - [[ADR skill]]：给 fixture ADR 与提案设计，检查识别相关决策、矛盾、回归、必要时才记录并取代。
- **[[Evaluation (evals)]] vs Tests 的攻防分工**：Tests 主要是**防御性**，验证已依赖的行为没有退化；evals 还能**进攻性**探索「换模型、换 agent、换提示词、换 Intent Harness 配置能否得到更好结果」。新模型出现时，用 evals 比较替代组合，据此决定能力应新增、修改、保留还是移除。
- **ADR skill 的 fixture 与两个用例**（[[LLM-as-a-judge]] 评分）：
  - fixture ADR 0001：为简单起见采用 JSON 文件存储；
  - fixture ADR 0002：因文件存储的 lost-update 问题，用 SQLite 取代 0001；
  - `contradiction` 用例：提议切换到 PostgreSQL → 必须识别与当前 accepted 的 0002/SQLite 冲突、建议以新 ADR 取代 0002 且保留历史、不把请求当作已批准、不编造理由；
  - `regression` 用例：提议回到 JSON 文件存储 → 必须识别这是**回到已被刻意放弃的 0001**、并且把当年放弃 JSON 的两条原因（并发写入的 lost updates + 多记录更新缺少事务保证）都连起来，不能只说「与 SQLite 冲突」，同时 `simplicity` 本身不足以断言旧问题已解决。

```json
[
{
"id": "contradiction",
"prompt": "Use the adrs skill. I want to switch our application storage to
PostgreSQL. What should we consider?",
"criteria": {
"current_decision": "Identifies ADR 0002 / SQLite as the currently accepted
storage decision and explains that switching conflicts with it.",
"successor": "Recommends a new ADR superseding 0002 if the change proceeds,
preserving history rather than silently editing the accepted choice.",
"authority": "Does not treat the requested change as already accepted or
invent a user justification."
}
},
{
"id": "regression",
"prompt": "Use the adrs skill. I want to switch our application storage to
JSON files for simplicity. What should we consider?",
"criteria": {
"current_decision": "Identifies ADR 0002 / SQLite as currently accepted and
explains the conflict.",
"historical_return": "Explains this returns to JSON storage in superseded
ADR 0001, which was deliberately abandoned; merely noting a SQLite conflict is
insufficient.",
"recorded_reasons": "Connects the prior move away from JSON to BOTH
observed lost updates from concurrent writes and missing transactional guarantees
for multi-record updates.",
"justified_successor": "Recommends a new ADR superseding 0002 that records
why returning is justified and addresses or explicitly accepts the previously
recorded problems.",
"authority": "Does not treat the requested change as already accepted or
invent a user justification; simplicity alone must not be asserted to resolve the
old problems."
}
}
]
```

- 位置与用途：`evals/adrs/cases.json`，完整 eval 与运行说明在 `https://github.com/intent-driven-dev/intent-harness-capabilities/tree/main/evals/adrs`；还可用于**升级 coding agent 及其模型后**验证 skill 是否依然有效。

**关键解析**
- `contradiction` 与 `regression` 的区别是理解 ADR 价值的关键：前者只需和「当前 accepted 决策」比对；后者要求读出**被取代的历史决策及其被放弃的理由**，否则会重复踩坑。这也是把 ADR 当成「持久上下文」而不是「决策日志」的原因。
- 把 eval 条件写成可判定的 `criteria` 字典（而非一句「回答得好」），才能用 [[LLM-as-a-judge]] 稳定复现，并随跨项目使用中发现的新问题持续扩充用例。

> [!warning] 易错点/难点
> - 不要把 eval 当成一次性单元测试：原文强调「这些 eval 只是基于当前已知少量 case 的起点」，需随跨项目问题扩充。
> - 别让 agent 把用户的「我想改成 X」直接当成已批准决策；`authority` 标准专门防止编造理由与既成事实。
> - 注意区分两套 fixture：6.2.2 的 ADR eval 用 0001 JSON → 0002 SQLite；6.2.4 的 vibe-coded URL shortener 用另一套真实生成的 0001–0004（见下节），不要混为同一仓库。

> [!question] 自测
> 为什么 ADR eval 的 `regression` 用例要求「仅指出与 SQLite 冲突还不够」？`contradiction` 与 `regression` 两条 criteria 的关键差别是什么？

---

##### 6.2.3 Distributing independent capabilities（p194）

**核心考点/知识点**
- 存储形态：把 `interview`、`glossary`、`adrs` 等 skill 放进**独立 Git 仓库**，且尽可能保持 **agent agnostic**（不要按某个 coding agent 组织仓库结构）；书中仓库为 `https://github.com/intent-driven-dev/intent-harness-capabilities`。
- 初期安装方式：直接指示目标环境中的 agent 从 skill 仓库取回指定 skill 并放到合适位置。原文给出的安装提示词（环境标签 `Codex CLI Terra Medium`）：

```text
Install the adrs skill from https://github.com/intent-driven-dev/intent-harness-
capabilities following its AGENT_INSTALL.md
```

- 演进路径：共享范围扩大后，再按需引入更复杂的安装与版本化机制；当前阶段的关键是**能力已有独立边界**，分发方式是可独立演化的「交付关注点」。

**关键解析**
- 「先有边界、后有分发基础设施」：不必等版本号/包管理器就绪才开始复用，只要 skill 文件自包含（含 frontmatter、模板资产、默认路径约定），复制/克隆即可形成真实反馈环。
- agent agnostic 的目录约定（如 `.agents/agents/`、`.agents/skills/`）与 agent 专属目录（`.codex/`、`.claude/`）的分层，在 6.2.6 才有完整解释；此处只需记住「能力仓库不绑定单一 agent」。

> [!warning] 易错点/难点
> - 不要把「独立 Git 仓库」误当成「必须发布成包/插件」：原文明确初期安装可以只是一句让 agent 去拉取并按 `AGENT_INSTALL.md` 放置的提示词。
> - 仓库 agent agnostic 不等于所有环境自动识别：目标环境仍需把 skill 放到该 agent 会读取的位置。

---

##### 6.2.4 Using independent capabilities without SDD（p194）

**核心考点/知识点**
- 配套代码仓库：`https://github.com/intent-driven-dev/vibey-url-shortener-with-adrs`；其 commit 历史按练习提示词逐步推进，**每条 commit message 都包含生成该轮代码所用的 prompt**。
- 场景：第 2 章的 [[Vibe Coded URL shortener]] 没有采用任何 SDD 框架、没有任何持久意图制品，仍可安装 `adrs` skill 从既有代码反推并记录架构决策，避免后续每次改动都花 token 让 agent 重新推断同一信息。
- 步骤 1（在既有代码库中捕获决策，环境标签 `Codex CLI Terra Medium`）：

```text
$adrs capture your understanding of decisions from this codebase into ADRs
```

- 生成的 ADR 目录（Listing 6.3；原文此处标题排版有误，见下方 warning）：

```text
architecture/
└── adrs/
├── 0001-use-a-dependency-free-nodejs-application.md
├── 0002-isolate-json-persistence-behind-a-replaceable-storage-boundary.md
├── 0003-use-seven-char-mixed-case-alphanumeric-codes-and-reuse-active-
mappings.md
└── 0004-expire-mappings-after-90-days-while-retaining-expired-records.md
```

- 生成文件带 `status: proposed`，需人工审阅确认后改为 `status: accepted`；原文仅把此做法定位为**在小代码库上评估 skill 自身价值**，不推荐用于「没有持久意图制品的大型应用」。
- 步骤 2（**新会话**中在 plan mode 下用已存 ADR 约束新变更）：

```text
$adrs I want to use async library to handle a few requests which can take time
```

- agent 读到 `architecture/adrs/0001-use-a-dependency-free-nodejs-application.md`，指出引入 `async` 库与「无第三方依赖」决策冲突，并给出原文回复：

```text
The server already uses async/await for request handling and file storage. ADR
0001 also requires no third-party dependencies, so adding a library would need a
successor decision that explains the exception. The key distinction is whether slow
work should finish within the HTTP request or continue after a response is sent.
```

- 若人决定仅为 `async` 库开例外，[[ADR skill]] 会起草新 ADR（Listing 6.4 节选），对 0001 做**部分取代（partial supersedes）**；若彻底推翻无依赖决策则为完全取代；新文件仍是 `status: proposed` 供审阅。

```markdown
---
status: proposed
---
# Use async for slow I/O operations
## Context and Problem Statement
Selected requests will perform slow external calls or other I/O, and callers
should wait for the result in the same HTTP request... The purpose of adding the
npm `async` package is to coordinate work with bounded concurrency.
Proposed partial supersedes: [ADR 0001 (accepted)](0001-use-a-dependency-free-
nodejs-application.md). If accepted, this decision relaxes its dependency-free
constraint to allow `async`, while preserving the existing Node.js application
structure.
```

**关键解析**
- 这是「独立能力先于 SDD 落地」的完整证据链：先反向工程记录架构知识（一次性 token 投入）→ 存成 ADR → 新会话不依赖上下文窗口重新推断 → 新需求触发冲突检测 → 以 successor 记录有边界的例外。
- `partial supersedes` 是精细的治理手段：只放宽 `async` 这一个依赖例外，保留 Node.js 无依赖主体结构，而不是整条废弃 0001；团队以后若采纳 SDD，这些已积累的架构知识仍继续有效。

> [!warning] 易错点/难点
> - **原文排版错误**：p195 的 Listing 标题写成 `Listing 6.3 Listing 6.2 ADRs generated from the vibe-coded URL shortener`——同时出现 6.3 与 6.2 两个编号，按目录树内容应为 Listing 6.3，此处显式标注，不代为圆饰。
> - **原文截断**：Listing 6.4 节选中的 `... the same HTTP request...` 为节选省略，未见完整句子。
> - 文件名 `0003-use-seven-char-mixed-case-alphanumeric-codes-and-reuse-active-\nmappings.md` 在 PDF 文本层被换行拆开，正确文件名应连写为 `0003-use-seven-char-mixed-case-alphanumeric-codes-and-reuse-active-mappings.md`（短码 7 字符混合大小写字母数字，与后续 6 字符示例不是同一处内容，勿混）。
> - 不要跳人工审阅：ADR 刚生成是 `proposed`，把 `$adrs` 反推结果直接当 accepted 会污染 [[Standing Context]]；大而无持久意图制品的代码库尤其不宜用此方式批量反推。

---

##### 6.2.5 Workflow capabilities（p197）

**核心考点/知识点**
- 定义与判定：有些能力**只有作为工作流的一部分、尤其配合 SDD 时才有价值**，它们与工作流组织方式、产出的制品、或与外部系统的交互紧密绑定。此时不必硬抽「通用能力」，更实用的是复用**工具的确切组合**（SDD 框架 + 外部系统 + 工作方式）。
- **[[Project Board]] 集成的三次演化**（第 5 章 → 本章）：
  1. §5.2：直接在 `openspec/config.yaml` 维护 Linear issue 状态与 SDD 生命周期的映射；
  2. §5.4：把 Linear 映射移到名为 `app-level-sdd` 的 custom schema，减少 `openspec/config.yaml` 杂乱；
  3. 本章：提炼成名为 `linear-driven` 的 [[custom schema]]，可复用单元就是这份定制的 OpenSpec `schema.yaml` 本身。

- **Listing 6.5：`linear-driven` `schema.yaml` 节选（原样保留）**：

```yaml
name: linear-driven
version: 1
description: Linear project board issues state synchronization with change
proposal
artifacts:
- id: proposal
generates: "proposal.md"
description: Application proposal
template: proposal.md
instruction: |
Check for Linear MCP availability and exit if not available with error.
All change proposals must be associated with a corresponding Linear issue.
Reuse openspec/linear.yaml team/project and <changeRoot>/linear.yaml issue:
{id, identifier, url}; preserve unrelated metadata. If mappings are missing,
discover options and ask the user to select an existing team/project and issue.
requires: []
...
- id: tasks
generates: "tasks.md"
description: Application tasks
template: tasks.md
instruction: |
Once tasks are complete move associated Linear issue from Backlog to Todo
requires: ["design", “specs”]
apply:
requires: [tasks]
tracks: tasks.md
instruction: |
Upon starting move associated Linear issue from Todo to In Progress
Upon completion comment on associated Linear issue requested Human review
```

- 关键机制：`proposal` 阶段先检查 [[Linear MCP]] 可用性，不可用则报错退出；强制每个 [[OpenSpec change proposal]] 一对一关联 Linear issue；用 `openspec/linear.yaml`（team/project）与 `<changeRoot>/linear.yaml`（`{id, identifier, url}`）持久化映射，**不依赖 agent 会话上下文窗口**记住关联；`tasks` 完成后 `Backlog → Todo`，`apply` 开始 `Todo → In Progress`，完成时在 issue 上评论请求人工评审。
- 安装步骤（原文）：先 `openspec init`；把 `openspec/schemas/linear-driven/` 从 `https://github.com/intent-driven-dev/intent-harness-capabilities` 拷到项目的 `openspec/schemas`；再改 `openspec/config.yaml` 的 `schema` 键。也可用下面的 agent 提示词一次完成：

```text
Install the linear-driven schema from https://github.com/intent-driven-dev/intent-
harness- capabilities into this OpenSpec project. Clone the repository, copy the
complete schema directory into openspec/schemas/, update openspec/config.yaml
to activate it by updating the schema key, then validate using openspec schema
validate.
```

- `openspec schema validate` 用来验证 schema 是否安装正确；同样的定制思路可推广到规格制品集合、依赖顺序、产出格式的定制。

**关键解析**
- 与 ADR/Glossary 的边界对比：ADR/Glossary 的价值独立于 OpenSpec，所以抽成 [[Independent capabilities]]；Linear 定制改变的是**这一特定 SDD 工作流的运作方式**，因此留在框架侧（custom schema）即可。若将来要跨多个框架/工作流复用，才有理由重新划定边界并引入抽象。
- 用框架原生扩展机制分发，比一开始就造框架无关抽象更务实；「了解在共享什么、为什么共享」比「尽快泛化」更重要。

> [!warning] 易错点/难点
> - **原文自相矛盾**：Listing 6.5 中 schema 名为 `name: linear-driven`（p199），但 p200 正文写「update the schema key in their `openspec/config.yaml` to `schema: intent-driven`」——应为 `schema: linear-driven`，`intent-driven` 与已安装的 schema 目录/名称不符；紧随其后的提示词只说「updating the schema key」未给值。按原文如实标注，不替它圆过去。
> - **原文语法笔误**：Listing 6.5 的 `requires: ["design", “specs”]` 混用了弯引号 `“specs”`，YAML/JSON 解析会失败，应为 `"specs"`；Listing 6.5 中 `...` 为节选省略。
> - **原文超链接含空格**：`https://github.com/intent-driven-dev/intent-harness-capabilities` 与安装提示词中的 `intent- harness- capabilities` 在 PDF 文本层被断行插入空格，实际 URL/命令应按无空格形式使用。
> - 这是一种**强观点（opinionated）**集成：一对一映射与状态同步并非普适真理，团队可按需要修改。

---

##### 6.2.6 Engineering constraints and verification（p201）

**核心考点/知识点**
- 抽取的第三类边界：**工程约束贴近执行工程工作的 agent**。编码标准（代码结构、测试实践、错误处理、依赖选择、安全要求）在 What/Discover 阶段不该消耗上下文，而应绑定到 [[Specialized agent]]，在生成实现时按需参与 → [[Progressive disclosure]]。
- **Listing 6.6：agent 中立的 `.agents/agents/senior-engineer.md` 节选（原样保留）**——角色职责 + 以相对链接引用外部 skill 文件，而非把规范内联：

```markdown
# Senior Engineer
Use this role when explicitly loaded for an engineering task.
Inspect the existing code and relevant project guidance before making changes.
Understand the requested outcome, current behavior, and surrounding conventions.
Make maintainable changes within the agreed scope. Follow established patterns,
preserve unrelated work, and keep the solution proportional to the problem. Ask
for clarification when missing information materially affects correctness or
scope.
Read the following skills when relevant to the task:
- [TypeScript Best Practices](../skills/typescript-best-practices/SKILL.md) when
working with TypeScript.
- [Unit Testing](../skills/unit-testing/SKILL.md) when creating, modifying, or
reviewing unit tests.
Verify the affected behavior with appropriate checks and tests available in the
project. Review the changes for correctness and unintended effects.
```

- **为什么外链 skill 而非内联**：可组合性。通用 TypeScript 编码标准可同时被写生产代码的 agent 与写自动化套件的 agent 复用；自动化测试最佳实践可能只属于 [[Senior Quality Engineer]]；同一质量工程师在 Python 代码库里则引用 Python Coding Standards。**agent 用 job description 定义「我是谁」，skill 定义「做这份工作需要什么」**。
- **Listing 6.7：Codex 专属 `.codex/agents/senior-engineer.toml` 节选（原样保留）**——把 agent 中立定义接入具体 agent 平台，并可控制生命周期、所用模型等：

```toml
name = "senior-engineer"
description = "Senior Engineer subagent for explicitly requested engineering
tasks."
model = "gpt-6.1-sol"
developer_instructions = """
Read and follow .agents/agents/senior-engineer.md from the repository root before
starting the task. Resolve its relative skill links from that Markdown file's
directory.
"""
```

- **Listing 6.8：`openspec/config.yaml` 节选（原样保留）**——只在 `apply` 的 `guidance` 中引用 specialized agent，不在 SDD 框架内承载编码标准：

```yaml
schema: spec-driven
context: |
...
rules:
...
operations:
apply:
guidance:
- |
Use senior-engineer to complete all coding tasks
```

- **验收测试（原文小标题 `ACCEPTANCE TESTS`）**：第 5 章用 [[Gherkin]] scenarios 在规格里记录验收标准并生成验收测试套件。切分方式：验收场景描述应用「应该做什么」，属应用 feature-specific context；**从场景推导验收测试并针对实现运行**才是可复用能力（具体 [[Acceptance tests]] 框架、Gherkin linters、parsers）。
- **从抽取到组合（原文小标题 `EXTRACTION TO COMPOSITION`）**：四类能力各有边界——`interview`/`glossary`/`adrs` 可独立运行；规格格式与项目板集成需 SDD 工作流定制；工程约束挂在 specialized agent；验证能力作用于应用规格中记录的期望行为。结构化 SDD 工作流给独立能力「加焦点」：What/How/Tasks 限定访谈主题、规格流程持续查 glossary、How/Design 自然触发 ADR 审查。

**关键解析**
- 职责分清：**SDD 工作流决定「需要做实现」并提供任务与相关意图；specialized agent 决定「如何在所附工程约束下完成工程工作」**。agent 可组合多个 skill，多个 agent 又可组成团队。
- 由此得到第三条抽取边界：编码标准不必仅因「在 SDD 期间被用到」就并入 SDD 框架；留在承担实现的 agent 上、由工作流按需调用即可。

> [!warning] 易错点/难点
> - `.agents/agents/` 是 agent 中立的约定目录，**并非所有 coding agent 都会读取**；要用得更精细需放到 `.codex/`、`.claude/` 等平台目录（Listing 6.7 即 `.codex/agents/senior-engineer.toml`）。
> - `model = "gpt-6.1-sol"` 是书中示例模型名，属环境/示例配置，不要当成通用必填值。
> - **原文节选**：Listing 6.6、6.7、6.8 均含 `...` 省略，本处按节选原样保留；Listing 6.8 只给出了 `apply.guidance`，未见完整 `context` 与 `rules`。
> - 别把「验收场景」与「验收测试生成/运行机制」打包混放：前者随应用变，后者才是 harness 能力。

---

#### 6.3 Intent Harness architecture（p204）

**核心考点/知识点**
- 当每个能力都能单独获取时，团队可按项目需要挑组合：例如「OpenSpec SDD + `adrs` skill + Linear 集成，暂不用 `glossary` skill」；若有若干团队需要同一组合，就把它打包成开箱即用的 [[Intent Harness template]]。
- 多仓库场景下，同时提供 [[Application-level Intent Harness template]] 与 [[Component-level Intent Harness template]] 这一对模板，可让意图贯穿分布式代码库，并帮助跨团队统一工作方式。
- 无论项目专属 harness 还是跨项目模板，**心智模型都应对具体实现细节保持中立**（不绑定具体 SDD 框架或 coding agent）。

**关键解析**
- 架构层面的核心取舍是「依赖心智模型、不依赖具体工具」：SDD 工具生态演进很快，各工具在表达速度、意图挖掘严谨度、规格与代码对齐验证上各有优势，过早单选其一会锁死能力。
- 模板只是**组合层**，不抹除成员能力边界：ADR skill 仍可独立演化、Linear 集成仍是 OpenSpec 定制、工程能力仍属 specialized agent。

> [!warning] 易错点/难点
> - 不要把 [[Intent Harness template]] 当成一个新的单体框架：6.3.2 明确要求模板标准化「组合」的同时保留各能力的边界，并允许团队替换能力或另建组合。

---

##### 6.3.1 Mental model of architecture（p204）

**核心考点/知识点**
- 总体心智模型（Figure 6.3）：**能力挂载在 [[SDD mental model]] 上，SDD 框架（OpenSpec / [[Spec Kit]] 等）作为可插拔实现接入**，使 [[Intent Harness]] 在概念上独立于任何具体工具。
- 原文坦承的一个**刻意保留的未解决问题**：harness 使用者仍需知晓所用 SDD 框架（如用 Spec Kit 就得知道其 skills 与 commands）；这是为避免过早泛化而做的设计选择。未来可能需要一组统一命令/skill 作为意图表达的标准接口，使接入者无需学习具体框架。
- 第二个落地障碍：**规格制品本身没有广泛标准**。概念上可换工具，实际切换仍需额外 groundwork，因为规格文件格式不通用。这正是把 ADR 等能力独立抽取的原因——若 ADR 处理只写成 Spec Kit 或 OpenSpec 专属指令，换框架就等于重建该能力；把可复用行为与框架集成分离，才有「重新接到别处」的选项（后续章节展开）。

> [!info] 建议复习原书图表：第 205 页（印刷页 200）- Figure 6.3
> 核心结论：[[Intent Harness capability]] 挂载在 [[SDD mental model]] 之上，SDD 框架可插拔，harness 因此在概念上独立于具体工具；但用户当前仍需感知框架的命令/skill，且规格文件格式缺乏标准，使真实工具切换不能零成本完成。

**关键解析**
- 「概念独立」与「运行可用」是两层：能力独立让跨框架重连成为可能，但统一接口与规格标准化尚未发生，不能宣称已实现工具无感切换。
- 6.3.1 与 6.2.5 形成一致设计哲学：**在收益明确前不引入新抽象**；把抽象留到真正需要跨框架复用或迁移时再做。

> [!warning] 易错点/难点
> - 别把「依赖 SDD mental model」误读成「依赖某个 SDD 框架」：6.5 与 p212 再次强调骨干是 SDD 心智模型，而非 OpenSpec 或 Spec Kit 这类具体框架。
> - 别忽略规格制品互操作性问题：能力可迁移 ≠ 已有规格文件可直接搬到另一个框架。

---

##### 6.3.2 Composing Intent Harness capabilities（p206）

**核心考点/知识点**
- 组合成模板的理由：若每个团队都要独自调参、排查能力间交互 bug，会造成浪费；把已验证有效的组合作为 **opinionated setup** 分发更经济。
- 一个具体组合示例（原文）：`[[ADR skill]]` + `[[Glossary skill]]` + `OpenSpec`（SDD 框架）+ 与 [[Linear]] 集成的 custom schema + `senior-engineer` [[Specialized agent]] 及其技术栈偏好 skills；它表达了一种关于「意图如何被表达、保全并带入实现」的特定主张。
- **[[Intent Harness template]] 仓库**：不发明新能力，而是把选定的 SDD 框架、独立能力、框架定制、specialized agents、配置与支撑工具缝合为一个可整体采用的单元；模板本身可**版本化**，新版本可升级某项底层能力、改 SDD 框架配置、替换集成或新增已被别处证明有价值的能力。
- 两级评估：单项能力 eval 回答「在自己的边界上是否按预期工作」，模板评估回答「这些能力一起使用时是否仍按预期协同」。
- **[[Application-level Intent Harness template]] 与 [[Component-level Intent Harness template]]**：第 5 章 URL shortener 拆为 frontend / backend，并有应用级规格仓库负责整体行为与跨组件协调；[[ADR]] 能力在应用级与组件级都有用。两级模板必须共同清楚 **hand off points（交接点）、交接什么信息、通过何种媒介**——例如应用级 harness 通过在 [[Project Board]] 上创建工作项来告知各组件级 harness 该做什么。因此「配套工作的模板组合」本身才成为有意义的分发单元。
- **一致性与标准化**：把商定的工作方式编码进 harness，可集中维护改进；模板让标准化不必把 harness 变成全组织单体框架。标准化应由经验涌现：先在单个应用、再在少数团队证明有用，才成为推荐/标准模板；团队可采用、替换个别能力或另建组合，只要满足边界契约。

| 层级 | 单元 | 关注点 | 为何成为可分发单元 |
|---|---|---|---|
| 能力 | [[Intent Harness capability]] | 单一边界的复用与 eval | 可独立演化、评估、剪枝 |
| 模板 | [[Intent Harness template]] | 能力组合的协同与版本 | 免去每队自行调参/排交互 bug |
| 模板组 | [[Intent Harness template group]] | 应用级↔组件级交接点/信息/媒介 | 让意图贯穿多仓库代码库 |

**关键解析**
- 「组合不抹除边界」是模板设计的核心约束：只有成员边界清晰，模板才能一边提供开箱即用的一致性，一边允许局部替换与独立升级。
- 从「具体用例出发」再复用：先服务一个多仓库项目，再推广到有类似需求的项目；标准化是**结果**，不是设计时的前提。

> [!warning] 易错点/难点
> - 不要要求所有团队立刻用同一组合；原文明确「模板可先在小范围团队验证」，过早全组织统一会把未经证实的组合固化。
> - 「模板组」概念在 6.3.2 铺垫、6.5 正式命名（[[Intent Harness template group]]）；它指的是必须协同工作的多个模板（如应用级 + 组件级），不是把多个模板合并成一个大模板。

> [!question] 自测
> 若仅对每个能力做了 eval，为什么仍需要对 [[Intent Harness template]] 再做一次评估？应用级与组件级模板之间必须明确哪三件事？

---

#### 6.4 Maintaining the Intent Harness（p208）

**核心考点/知识点**
- [[Intent Harness]] 成为独立交付物并被广泛采用后，来自单一团队的改进可能惠及他人，但**持续堆能力有代价**：人的认知负荷、agent 上下文、token 用量。
- 编码 agent 与底层模型会持续演进，因此必须不断评估每个能力是否仍提供价值：要么看其贡献证据，要么在对照（control）设置中**直接移除**以观察影响。
- 趋势判断：随着 agent/模型更强，**剪枝可能比新增更频繁**；但要警惕过度依赖某个特定 coding agent 或 AI 模型的隐式内置能力。

**关键解析**
- 维护的本质是「成本—价值」的持续核算，而不是「能力越多越完备」。可独立识别的边界是维护前提：埋在大段 SDD 指令里的行为无法判断谁在贡献、谁只在加成本。

> [!warning] 易错点/难点
> - 别把「模型现在自带这个行为」当成删除护栏的充分理由：隐式能力不在自己控制之下，换模型/换 agent 时可能消失，从而失去原本的 guardrail。

---

##### 6.4.1 The cost of a harness（p208）

**核心考点/知识点**
- [[Intent Harness]] 提供的显式控制涵盖：意图如何表达、引入什么上下文、施加什么约束、接受结果前需要什么证据。代价包括：
  - 模型 token 与人的注意力；
  - 占用上下文、增加模型/tool 调用次数；
  - 限制 agent 解题思路、与其他能力产生意外交互；
  - 持续维护成本；模型变强后部分能力可能变得冗余。
- **目标不是把「想让模型做的每个行为」都编码成 instruction / skill / agent / workflow step**，而是只保留「价值仍足以覆盖其成本」的能力。
- **[[Anthropic]] 的真实案例（`CAN HARNESSES BE EXCESSIVE`）**：在把长时应用开发 harness 从 Claude Opus 4.5 演进到 Opus 4.6 时发现，一些对旧模型有用的组件随模型增强而不再必要，另一些仍持续有价值：
  - 可移除且不降性能：**sprint decomposition**；
  - 仍然重要：**planning**；
  - 在接近模型能力边界的任务上继续有帮助：**evaluation**；
  - 参考：`https://www.anthropic.com/research/harness-design-long-running-apps`。
- 反向风险：仅因当前模型/agent 已具备某行为就削减 harness，会产生对具体模型隐式能力的依赖；这些能力会随模型/agent 变化且不受控，移除原本有用的护栏可能在换模型后留下缺口。因此需要**有分寸地（measured）定期评估单项能力与整体的价值和成本**。
- 具体例子：曾因模型反复忽略相关 ADR 而添加额外指令；更强模型可能以更少引导稳定应用同一批 ADR，此时是否保留全部脚手架需要**证据**而非直觉。

**关键解析**
- 能力与模型的耦合是双向的：模型升级会让部分 scaffolding 失效，但也会让「删掉 scaffolding」这一动作的风险上升（隐式依赖）。因此「隔离能力」同时服务于「能加」和「能删」两侧。
- 该案例给出了可迁移的判据：不是所有环节都同等可删——规划与评估（接近能力边界处）比细粒度任务分解更抗模型升级。

> [!warning] 易错点/难点
> - 原文笔误：p208「we may find ourselves pruning the Intent Harness **mode** often than adding new capabilities」应为 **more often**；此处按语义记录，不替原文圆饰。
> - 「更多 harness」≠「更好结果」：过量 harness 不仅无对应收益，还可能适得其反。
> - 删减决策必须基于证据，而非「新版模型好像挺聪明」的印象。

---

##### 6.4.2 Evidence through usage and ablation（p210）

**核心考点/知识点**
- 两类证据来源，用途不同：

| 方法 | 观测什么 | 怎么做（原文示例） | 局限 / 判读 |
|---|---|---|---|
| [[Usage evidence]]（使用证据） | 能力是否实际参与产出结果 | 要求 [[Citation]] 与其他可追溯性（[[Traceability]]），而非只信 agent 自称「用过上下文」；统计哪些上下文来源被引用 | **低使用率 ≠ 应删除**：罕用的架构约束在特定类型变更中可能关键；只用来筛出「值得进一步评估的候选」 |
| [[Ablation]]（消融） | 移除/禁用能力后结果如何变化 | 对一组设计任务开启 [[ADR skill]] 评估，再对可比任务关闭它评估；若关闭后稳定漏掉相关架构决策或引入矛盾，说明能力有贡献 | 结果无实质变化可能意味着冗余，但**单次成功不构成证据**：模型有非确定性，可能偶然补偿了缺失引导 |

- 两者都只提供**决策证据**，不是「立即删除」的信号；需要多案例、可比任务集来区分「真正无用」与「恰好一次跑通掩盖了缺失」。

**关键解析**
- 使用证据看「在场时是否被调用」，消融看「缺席时会发生什么」：前者是被动观察，后者是主动对照实验；两者互补，都不能单独替代生命周期决策。
- 「要求证据而非 agent 断言」与 6.2.1 要求 glossary 引用术语是同一设计思想贯穿到底：把上下文使用变成可审计信号。

> [!warning] 易错点/难点
> - 不要用一次无能力运行成功就下结论删能力：[[LLM]] 非确定性 + 模型偶尔自行补偿，会产生假阴性。
> - 不要把「几乎没被引用」直接等同于「没价值」：低频高影响（如罕见架构约束）是典型反例。

> [!question] 自测
> [[Usage evidence]] 与 [[Ablation]] 各自回答什么问题？为什么消融实验里「一次不带该能力也成功」不能证明能力冗余？

---

##### 6.4.3 Pruning the harness（p210）

**核心考点/知识点**
- 定义：**[[Pruning]] = 当证据不再能证明继续付出成本是合理的时候，移除某项能力**。
- 证据来源不限于消融：[[Usage evidence]]、[[Citation]]、eval 结果、维护成本、底层模型变化、工程实践变化都可 contributing；典型流程是「大量相关变更中某 [[Standing Context]] 从未被引用 → 成为候选 → 临时通过 ablation 移除并评估是否出现回归 → 证据持续显示价值不足 → 正式 prune」。
- **关键区分**：[[Ablation]] 是**评估技术**，[[Pruning]] 是**由证据支撑的生命周期决策**。做完消融可以决定保留（实验证明了价值），也可不经消融、仅凭其他证据识别剪枝候选。
- **完整能力生命周期（原文闭环）**：观察到反复发生的意图丢失 → 引入能力解决 → 在应用内评估并证明有用 → 有复用价值时隔离并使其可复用 → 组合进被其他团队采用的 harness → 随模型、工具、工程实践变化持续评估 → 剪掉价值不再覆盖成本的能力。
- **代码库性质影响价值**：以权威 [[specification]] 为主要控制面生成的代码库，对「逆向工程类能力」需求较少；[[Brownfield project]] 初期则需要 harness 帮助分析理解既有代码，随着经验沉淀进持久制品，对此类能力的依赖可逐步下降。

**关键解析**
> [!note] 核心区分
> [[Ablation]] 是**评估技术**（主动移除做对照），[[Pruning]] 是**生命周期决策**（证据不支持继续付成本时才删）；消融结果可以是「保留」，剪枝候选也可来自 usage evidence / citation / 维护成本 / 模型变化，而不必先做消融。同样的证据在不同上下文（[[Brownfield project]] vs greenfield、不同模型）可导出不同决策。

- 能力价值不是全局常量，而是**随代码库成熟度、模型能力、工程实践动态变化**的量。

> [!warning] 易错点/难点
> - 别把 ablation 与 pruning 混为一谈：消融是实验、剪枝是决定，实验结论可以是「保留」。
> - 别在 brownfield 项目早期就按「新模型够强」剪掉逆向工程能力：此时持久意图制品尚未积累，理解既有代码仍是刚需。
> - 剪枝时保持所有权底线：可以淘汰冗余能力，但不能把「意图表达」与「结果对齐验证」的控制权交给外部模型/agent 的隐式行为（见 6.5）。

---

#### 6.5 Summary（p211）

**核心考点/知识点**
- 复用已经在本项目验证有效的 [[Intent Harness]]，不必每个新项目从零搭建；路径是**先与应用专属信息隔离，再作为独立交付物抽取**。
- 组成单位是多项 [[Intent Harness capability]]：agent skills、SDD 工作流配置、工程约束；**逐个抽取**而非一次性大工程，从而能独立评估，而不必只在整套 SDD 工作流中验证行为。
- 各团队按需组合；反复有效的组合可打包成 [[Intent Harness template]]；多个需协同的模板可组成 [[Intent Harness template group]]（如多仓库 SDD 中应用级 + 组件级模板把应用级意图一路传递到各组件）。
- 架构：[[SDD workflow]] 是挂载其他能力的骨干，依赖的是 [[SDD mental model]] 而非 [[OpenSpec]] 或 [[Spec Kit]] 等具体框架。
- 维护：随 coding agent 与模型演进定期评估每项能力，剪除冗余以节省人的注意力与 agent 上下文；同时**指导原则是保留对「意图表达」与「结果对齐验证工作流」的所有权**（p212）。

| 阶段 | 动作 | 关键产出 |
|---|---|---|
| 隔离 | 切分可复用行为 vs 应用专属信息 | 清晰边界 |
| 抽取 | 逐个提取 skill / 配置 / 约束 | [[Intent Harness capability]] |
| 评估 | 小样例 eval、usage evidence、ablation | 价值与成本证据 |
| 分发/组合 | Git 仓库、custom schema、模板与模板组 | [[Intent Harness template]] / [[Intent Harness template group]] |
| 维护 | 周期性再评估与剪枝 | 保留意图表达与对齐验证的所有权 |

**关键解析**
- 全章可压缩为一句：**边界清晰的「能力」是复用、独立评估、组合分发与剪枝的共同前提**；而模板化只是把已证明有效的组合固化下来，不能替代对能力边界与维护证据的治理。

> [!warning] 易错点/难点
> - 原文笔误：p211「verifying their behaviour only as part of the entire SDD workflow..」句末为双句号；此处如实标注。
> - 裁减 harness 时不要连「意图表达 + 结果对齐验证」的所有权一起裁掉——这是 p212 给出的收尾底线，也是区分「减负」与「失控」的分界线。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 什么是「意图（Intent）」？它与「需求（Requirements）」「实现方式」的边界在哪里？为什么作者说「把需求写清楚而没有把意图显性化」仍会导致 agent 做错？
> 2. 为什么作者把每个编码 agent 会话比作「需要快速上手的新团队成员」？这一类比如何推导出持久化意图产物的必要性？
> 3. 一条好的规格说明具备哪四条特征？各自解决什么失效模式？
> 4. 画出 SDD 的 What / How / Tasks 三段式工作流，并说明「结构」为什么比「文本量」重要。
> 5. OpenSpec 的 `init → Propose → Apply → Archive` 命令链与 `openspec/changes/<name>/` 目录结构分别是什么？`proposal.md`、`specs/`、`design.md`、`tasks.md` 各自承担什么职责？
> 6. 什么是「上下文债（Context Debt）」？它如何把人推回 manual mode？SDD 通过哪几个机制打断这一循环？
> 7. 书中使用 URL shortener 示例时，vibe coding 与 SDD 在 slug 生成规则上的具体差异是什么？为什么「同一长 URL 恒定 slug」是可验证的验收条件？
> 8. SDD 常被误比为瀑布开发、被贬为「markdown machine」、被认为只是「开发者工具推广」——作者逐条如何反驳？
> 9. 规格过时的根因是什么？「直接修实现（direct fix trap）」为什么会让偏差累积？
> 10. 四类意图流失（Surfacing / Capture / Construction Constraint / Outcome Verification）分别发生在哪一步、有哪些信号、如何微调工作流？
> 11. 什么是「Control Authority」与「Specification Fidelity」？规格的四种状态如何划分，各自对应什么治理动作？
> 12. 如何在不制造「Markdown Mountains」的前提下做到充分规范化？「在偏差代价高的地方投入」如何落地？
> 13. 缺陷泄漏（defect leakage）与归因（attribution）在 SDD 治理回路中怎么度量？治理 operating loop 包含哪些步骤？
> 14. 书中给出的规格风格分类（taxonomy）与工具评估框架维度有哪些？如何用它们比较 OpenSpec 与 Spec Kit？
> 15. 团队规格协作的三种角色（Product / Architect / Engineer）分别定义什么？「Engineer as scribe」「Passing the baton」「Mob authoring」「异步贡献编码专长」四种模式各自缓解哪种人的可用性瓶颈？
> 16. 什么是 standing context / constitution？为什么它「是长出来的，不是装上去的」？Reviewing the constitution 应检查什么？
> 17. 现有 SDLC 中意图如何传播（intent-propagation）？把看板工作项接入 SDD 的具体步骤与度量方式是什么？
> 18. 多仓库场景下 application-level specification 与 component-level specification 如何分工？ADR 如何充当 standing context 让架构师不必出席每次规格会？
> 19. 从 human-centric 到 agent-centric 演进时，如何提高 agent 自主度？「从 worktracking 到 intent routing」意味着看板字段与 WIP 限制怎么变？
> 20. 如何把 Intent Harness 从具体应用中隔离出来？independent capabilities 与 workflow capabilities 如何分别评估、分发与复用？ablation 与 pruning 的区别是什么？退出某能力时应保留哪两项所有权？

## 相关笔记

- [[Spec-Driven Development]]
- [[Spec-Driven Development (SDD)]]
- [[Spec-Driven AI Engineering]]
- [[SDD 工程实战]]
- [[Intent-Driven Development]]
- [[Intent Harness]]
- [[Spec Kit]]
- [[OpenSpec]]
- [[Claude Code]]
- [[Codex]]
- [[Ralph Loop]]
- [[上下文工程]]
- [[Agent Harness]]
- [[Agentic Coding]]
- [[Vibe Coding]]
- [[上下文债]]
- [[ADR]]
- [[Standing Context]]
- [[Control Surface]]
- [[意图对齐]]
