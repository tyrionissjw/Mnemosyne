---
title: "AI Is Forcing Us To Write Good Code: When Best Practices Are Best"
source: "AI Is Forcing Us To Write Good Code - by Steve Krenzel.pdf"
author: "Steve Krenzel"
tags:
  - AI
  - Agentic Coding
  - 工程实践
  - 代码质量
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 核心必复习
source_chars: 12071
---

# AI Is Forcing Us To Write Good Code

> [!abstract] 全文主线
> 过去被视为"可选"的好实践（测试、文档、小模块、静态类型、可一键拉起的开发环境），在时间压力下总被砍掉；但 [[Agent]] **只会放大代码库最坏的倾向**（原文脚注 1：团队用不好 agentic coding，往往是 AI 在反射和放大代码库自身的坏味道）。作者所在的 **6 人团队**用一套"反直觉但极其有效"的护栏把 agent 关进笼子：**100% 代码覆盖率 + 语义化命名空间 + 快/短暂/可并发的开发环境 + 端到端类型**。
> 一句话结论：**"好代码"不再是奢侈品，而是 agent 能否干活的前提条件。**

> [!note] 核心考点（一句话版）
> Agents are tireless and often brilliant coders, but they're only as effective as the environment you place them in. 护栏（guardrails）才是杠杆点：**减少 LLM 的自由度（degrees of freedom）**。

> [!info] 原文出处
> Substack 专栏 **Bits of Logic**（AI, automation, and decision intelligence），作者 Steve Krenzel，日期 **DEC 30, 2025**，39 Likes ∙ 3 Restacks。语料为 PDF（1 页），文末含读者评论与"推荐阅读"。

---

## 正文

### 1 引言：从"可选"到"必需"

| 旧世界（人写代码） | 新世界（Agent 写代码） |
|---|---|
| 测试/文档/小模块/静态类型都是**可选**的 | 这些是 **agent 能否正确收敛的前提** |
| 时间压力 → 可选项被砍掉 | 可选项被砍掉 → agent 失控 |
| 人能"先搞乱再收拾" | Agent **不擅长先弄乱再清理** |

> [!warning] 反直觉结论
> 原文比喻：Agent 会开心地当那台**碾过狗屎然后把屎拖满全屋的 Roomba**。唯一有效的护栏是**你自己设定并强制执行的**护栏：
> - 护栏不足 → "a world of pain"（无尽的痛）
> - 护栏扎实 → LLM 可以不眠不休地到处碰壁，**直到唯一出口就是正确那条路**

> [!question] 自测
> 为什么"好代码"在 agent 时代从 nice-to-have 变成 must-have？答：人是先弄乱再清理，agent 只会沿最小阻力路径扩散混乱；护栏缺失 = 混乱被放大。

---

### 2 100% Percent Code Coverage（最有争议也最有价值）

> [!tip] 本章定位
> 团队**最争议**的一条规矩，同时也是**最有价值**的一条：**要求 100% 代码覆盖率**。听起来像在追指标，实际是在**逼 agent 证明它写的每一行代码的行为**。

#### 2.1 覆盖率在我们这里的真实含义

- **不是**为了"杜绝 bug"，**不是**在追一个会被 gaming 的指标。
- 真正目的：**保证 agent 对它写的每一行代码都做了二次校验（double-checked the behavior）**。
- 附加收益（原文列举，可当 checklist）：
  1. **不可达代码被删除**（unreachable code gets deleted）
  2. **边界情况被显式化**（edge cases are made explicit）
  3. **code review 变容易**：评审时能看到系统每个方面"预期如何表现/如何变化"的具体例子

#### 2.2 为什么必须是 100%（不同覆盖率档位的对比）

| 覆盖率 | 状态 | 问题 |
|---|---|---|
| 95% | 仍要人为判断"什么重要到值得测" | 判断本身就是**给 agent 的额外自由度** |
| 99.99% | 你无法判断 `./src/foo.ts` 里那行未覆盖代码是"本次改出来的"还是"开工前就在" | **不确定性残留** |
| **100%** | 发生**相变（phase change）**：所有歧义消失 | 若某行未覆盖，**只能是你刚刚干的事** |

> [!note] 核心考点
> 100% 之后，覆盖率报告**变成一个简单明了的待办清单（todo list）**：还差哪些测试一目了然；同时**少了一个必须交给 agent 去推理的自由度**。
> 原文：**"At 100% coverage, the leverage you get from the tests experiences a step-function increase."**（测试的杠杆效应不是线性增长，而是**阶跃**。）

#### 2.3 强制机制：不许停在"看起来对"

- 模型新增/修改代码时，**必须演示（demonstrate）这一行的行为**。
- 不允许停在 "this seems right"，**必须用可执行的例子（executable example）来背书**。

> [!warning] 易错点 / 常见误读
> - 误读 1："你们相信 100% 覆盖 = 没有 bug" → **否**。
> - 误读 2："你们在追指标，指标会被 gaming" → **否**。
> - 补充（原文脚注 2）：**100% 只是最低门槛（minimum bar）**；团队鼓励**为尽可能多的场景写测试，哪怕同一行被执行多次**，以此逼近 **100% 路径覆盖（path coverage）**——但路径覆盖**不强制、也不度量**。

> [!note] 维护成本（原文脚注 3）
> 一旦达到 100%，**维持它出奇地容易**：覆盖率报告精确枚举出"哪些行还缺测试"，而 LLM 很乐意去补。

---

### 3 Namespaces Are One Honking Great Idea（文件系统即接口）

> [!tip] 本章定位
> Agent 导航代码库的**主要机制就是文件系统**：列目录、读文件名、搜字符串、把文件拉进 context。因此**目录结构与文件命名要当作"接口"来设计**。

#### 3.1 命名即信息量

| 文件路径 | 传达的信息 |
|---|---|
| `./billing/invoices/compute.ts` | 高：领域（billing）+ 实体（invoices）+ 动作（compute） |
| `./utils/helpers.ts` | 近乎为零（即使里面的代码**完全相同**） |

> [!note] 核心考点
> **代码相同，文件名不同 → agent 可获得的信息量完全不同。** 给文件"thoughtful organization"就是在给 agent 投喂上下文。

> [!info] 标题出处
> 该小标题化用 **Zen of Python**（PEP 20）名句，原文脚注给出链接：`https://peps.python.org/pep-0020/#the-zen-of-python`（"Namespaces are one honking great idea -- let's do more of those!"）。

#### 3.2 偏好"多而小、边界清晰"的文件（prefer many small well-scoped files）

- 原因：Agent 把大文件拉进 working set 时**经常会做摘要或截断（summarize or truncate）**。
- 小文件 → **可被完整加载** → 模型能在 context 中**保留整个文件的全部内容**。
- 效果：加快 agent 的 flow，**消除一整类"性能退化"**。

> [!warning] 易错点
> 不要为了"文件少、好管理"而堆巨型模块——对人类也许友好，对 agent 会触发截断/摘要，直接造成上下文丢失。

---

### 4 Fast, Ephemeral, Concurrent Dev Environments

> [!tip] 本章定位
> 旧世界：你住在**一个** dev environment 里，反复 tweak、跑命令、重启服务、慢慢收敛。
> 新世界：更像**养蜂（beekeeping）**——你在编排一堆进程，却**不知道每个进程内部具体在发生什么**，所以你必须**养一个健康的蜂巢**。

三个关键词各自的要求：

| 维度 | 要求 | 反例 / 代价 |
|---|---|---|
| **Fast** | 护栏必须跑得快，因为你必须**经常跑** | 慢 → 你不会常跑 → 失去短绳约束 |
| **Ephemeral** | 一天内多次拉起/销毁环境，必须**全自动化** | 手工 → 你会回避去做 |
| **Concurrent** | 多个环境**同时**运行且互不干扰 | 只有 worktree 但一次只能激活一个 = 白搭 |

#### 4.1 Fast：把 agent 拴在短绳上（short leash）

- 目标节奏：**make a small change → check it → fix it → repeat**。
- 三种挂载护栏的方式（任选，**关键是成本足够低**）：
  1. **agent hooks**
  2. **git hooks**（原文脚注 5：他们就是用 githooks 实现部分机制）
  3. **纯提示**（写进 `AGENTS.md`）

> [!note] 真实数值（可直接引用）
> - 他们的 `npm test`：**每次都新建数据库 → 跑 migrations → 跑全量套件**。
> - 之所以可行，是因为每个阶段都做到了极快：**高并发 + 强隔离 + 第三方调用的缓存层**。
> - **10,000+ 断言，约 1 分钟跑完**。
> - **去掉缓存**：需要 **20–30 分钟** → 若要求 agent 每个任务跑多次测试，会**白白多花数小时**。
> - CI/CD 侧（原文脚注 8）：**PR 批准之后**再跑一次**不带缓存**的测试，用来验证缓存没有掩盖某个隐含假设，同时二次确认与所有第三方集成的对接仍然正确。

#### 4.2 Ephemeral：一条命令 = 一个全新环境

```bash
new-feature <name>
```

该命令内部做的事（4 步）：

1. 创建一个新的 **git worktree**
2. 拷入**不在 git 里**的本地配置（例如 `.env`）
3. 安装依赖
4. 启动 agent，并给它一个 prompt：**让它反过来采访你，一起写 PRD**；如果 feature 名字足够描述性，它可能直接请求开工，认为自己能把其余上下文补齐

> [!note] 核心考点：**关键不是脚本，是延迟（latency）**
> - 花几分钟 + 一堆手工配置 → **你不会去做**。
> - **一条命令、1–2 秒** → 你会**一直**做。
> 原文："The important part isn't our specific scripts. It's the latency."

#### 4.3 Concurrent：隔离要做得彻底

- 所有**可能冲突的资源**必须可配置（**最好通过环境变量**）或以其他无冲突方式分配：
  - ports（端口）
  - database names（数据库名）
  - caches（缓存）
  - background jobs（后台任务）
- 用 [[Docker]] 可以免费拿到一部分隔离能力，但**总要求不变**：需要一套扎实的隔离方案，让**一台机器上同时跑多个完整可用的 dev environment 而不串扰（cross-talk）**。

> [!warning] 易错点
> 只做 worktree 不做并发隔离 = 拿一堆 worktree 却一次只能用一个，**等于没做**。

---

### 5 用自动化把最佳实践"强制执行"到底

- 总原则：**automate the enforcement of as many best practices as you can，从 LLM 手里拿掉自由度**。
- 起点：**automatic linters + formatters**（原文脚注 6 位置附近）。
  - 配置得**尽可能严格**。
  - 配置为**自动修复**：在 LLM 完成任务时 / 即将 commit 时自动 apply fixes。
  - 工具偏好（原文脚注 4）：**Biome**。
- 语言层面：**必须用带类型的语言**（见第 6 章）。

> [!warning] 原文立场（有争议，如实记录）
> 脚注原文："**Don't use Python. Even with type annotations. Just use TypeScript.**" 作者自称写了 20+ 年 Python，仍认为 TypeScript 的类型系统好得多。**这是作者主观判断，不是论据**；评论区也有人反对（见第 8 章）。

---

### 6 End-To-End Types（端到端类型）

> [!tip] 本章定位
> 类型的作用在 agent 场景被放大：**消除一整类非法状态与状态转换（illegal states and transitions）**，**缩小模型可行动作的搜索空间**，同时**充当各层数据流的 source-of-truth 文档**。

#### 6.1 TypeScript：把语义压进类型名

- 原则：**如果某样东西能被干净地表达进类型系统，就表达进去**；并把**语义压进类型名**。
- 判定标准：让 **"what is this?"** 和 **"where does it go?"** **一眼可答**。

| 好的类型名（放大器） | 差的类型名 |
|---|---|
| `UserId` | `T` |
| `WorkspaceSlug` | `string` |
| `SignedWebhookPayload` | `any` |

> [!note] 核心考点
> 好名字在 agent 场景下是**放大器（amplifier）**：模型看到 `UserId` 立刻知道在跟什么打交道，而且**能直接搜索到它**。
> `T` 这类泛型名在**写小型自包含泛型算法**时没问题，但在真实业务系统里**传达意图的能力极差**。

#### 6.2 OpenAPI：前后端对 shape 达成一致

- API 侧用 **[[OpenAPI]]**，并**生成类型良好的客户端**，使 frontend 与 backend 对数据形状达成一致。

#### 6.3 Postgres：把类型系统当成最后一道防线

- 尽可能压榨 **Postgres 的类型系统**；对装不进简单列类型的 **invariants** 用 **checks 与 triggers** 来兜。
- 评价：Postgres 类型系统不算丰富，但**足够强制相当多的正确性**。
- 效果：**agent 试图写入非法数据时，数据库通常会清晰响亮地报错**。

> [!note] 工具链（原文点名）
> - 用 **Kysely** 生成类型良好的 TypeScript 客户端。
> - 其他所有第三方客户端：**要么本身提供好类型，要么包一层以获得好类型**（we wrap them to give us good types）。

> [!question] 自测
> 端到端类型的三层分别是什么？答：**TypeScript（应用/语义类型）→ OpenAPI（前后端契约）→ Postgres（数据层 invariant，checks + triggers）**。

---

### 7 结论：把这份"税"有意地交了

- Agent 不知疲倦、常常聪明，但**能力上限由你给它的环境决定**。
- 前置工作（upfront work）感觉像交税，但**这正是我们躲了很多年的那笔税**。
- 行动建议（原文三条）：**pay it intentionally** → 放进 **agentic roadmap** → 找 **eng leadership 批预算** → 最终交付你一直想要的代码库。

---

### 8 评论区要点（值得二次咀嚼）

| 评论者 | 观点 | 我的提炼 |
|---|---|---|
| **bitzuist**（3月6日，作者点赞） | 类型带来的提升最大 | 补充实践：在设计决策**未完全对齐**、或存在**明知但暂不想动的 tech debt** 的地方**主动留下注释**，解释为什么——否则会天然困惑 agent。**最终要管理的核心问题是：如何保证你脑子里的 context 在运行时传递到 agent。** 并指出 OpenAI 关于 **agent harness** 的博文与本文有呼应 |
| **Barry Gitarts**（2月16日） | 质疑类型被高估 | 类型会**占用额外 context**，这些 context 本可用于推理领域问题；实际遇到的 bug 很少是类型问题；**良好的测试覆盖足以覆盖类型问题**，从而释放模型上下文 |

> [!warning] 原文内部存在对立观点（如实标注，不调和）
> 正文主张"必须用带类型的语言、不要用 Python"，评论区 Barry Gitarts 主张"类型占用 context、测试即可覆盖类型问题"。**两边都来自同一页面，未有一方被驳倒**，复习时按"context 预算 vs 静态保障"这对权衡来记。

> [!info] 同站推荐阅读（原文文末，可作为延伸线索）
> - **Codex is a Slytherin, Claude is a Hufflepuff — A Highly Unscientific Assessment of AI Coding Agents**（DEC 24, 2025 · BEN）
> - **Engineering Is Becoming Beekeeping — What it's like to be a frontend engineer at the end of 2025**（DEC 29, 2025 · JOE）
> - **Getting gpt-4o-mini to perform like gpt-4o — Few-Shot Knowledge Distillation**（DEC 31, 2024 · STEVE KRENZEL）

---

### 9 语料脚注还原（原文脚注锚点错乱，如实标注）

> [!warning] 原文矛盾/缺陷：脚注编号与锚点在抽取文本中错位
> PDF 抽取文本里，正文的上标编号（1–8）与文末脚注列表**并非一一对应**。例如上标 4 落在 "Namespaces Are One Honking Great Idea" 上，而脚注 4 的文字却是 "We personally like Biome,"（明显应属 linters/formatters 处）；上标 7 落在 "about to commit" 上，脚注 7 却是 Zen of Python 的 URL（明显应属 Namespaces 标题）。**这是 PDF 抽取导致的编号错位，不是作者笔误。**

推断的正确映射（按语义匹配）：

| 脚注内容 | 应属正文位置 |
|---|---|
| 1. 团队用不好 agentic coding，往往是 AI 反射并放大代码库最坏的倾向 | "world of pain" |
| 2. 100% 只是最低门槛；鼓励多场景测试、逼近路径覆盖但不度量 | "100% code coverage" |
| 3. 达到 100% 后维持成本极低 | "all of that ambiguity goes away" |
| 4. We personally like Biome | linters / formatters |
| 5. Among other mechanisms, we use githooks for this | 护栏挂载方式 / 缓存层 |
| 6. Don't use Python... Just use TypeScript | "you should also be using a typed language" |
| 7. `https://peps.python.org/pep-0020/#the-zen-of-python` | "Namespaces Are One Honking Great Idea" |
| 8. PR 批准后在 CI/CD 跑一次不带缓存的测试 | 第三方调用缓存层 |

> [!info] 语料缺失声明
> 语料为 1 页 PDF 抽取，只含 `<<<PAGE 1>>>` 一个页码标记，无目录、无小节编号；本笔记的章节编号（1–9）是**依据原文小标题与段落主题归纳**的，非原文编号。页面末部的 Substack 订阅框、点赞/分享按钮等 UI 噪音已剔除。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 为什么好实践在 agent 时代从"可选"变成"必需"？Roomba 比喻想说明什么？
> 2. 100% 覆盖率在本文的**真实目的**是什么？（不是什么？）
> 3. 95% / 99.99% / 100% 三档各自残留什么问题？"phase change" 指什么？
> 4. 达到 100% 后为什么"维持起来出奇容易"？覆盖率报告变成了什么？
> 5. 100% 与"路径覆盖（path coverage）"的关系：是否强制、是否度量？
> 6. Agent 导航代码库的主要机制是什么？`./billing/invoices/compute.ts` vs `./utils/helpers.ts` 说明了什么？
> 7. 为什么要 prefer many small well-scoped files？大文件会被怎么处理？
> 8. "beekeeping（养蜂）"比喻对应哪三个词？Fast / Ephemeral / Concurrent 各要求什么？
> 9. 护栏可以挂在哪些地方？（三种方式）
> 10. 他们的 `npm test` 每轮做什么？1 万+断言耗时多少？去掉缓存呢？差多少倍？
> 11. CI/CD 里为什么还要再跑一次**不带缓存**的测试？
> 12. `new-feature <name>` 内部 4 步是什么？作者说"重要的不是脚本，而是什么"？
> 13. 并发环境需要把哪些资源做成可配置？（4 类）
> 14. linters/formatters 该怎么配？（严格程度 + 触发时机）
> 15. 端到端类型的三层分别是什么？各用什么工具/机制？
> 16. 为什么 `UserId` / `WorkspaceSlug` / `SignedWebhookPayload` 这类名字是"放大器"？`T` 什么时候可以接受？
> 17. Postgres 侧如何兜住装不进列类型的 invariants？用哪个工具生成 typed TS client？
> 18. 评论区 bitzuist 与 Barry Gitarts 的分歧点是什么？各自论据？
> 19. 原文脚注存在什么缺陷？推断映射中第 4、6、7 条分别应属哪里？

## 相关笔记

- [[Agentic Coding]]
- **代码覆盖率**
- [[Agent Harness]]
- **git worktree**
- [[AGENTS.md]]
- **git hooks**
- **静态类型**
- **TypeScript**
- [[OpenAPI]]
- **Postgres**
- **Kysely**
- **Biome**
- [[Docker]]
- [[上下文工程]]
