---
title: "Claude Code 和 Codex 的 Harness 设计哲学：殊途同归，还是各表一枝"
source: "Claude Code 和 Codex 的 Harness 设计哲学.pdf"
author: "@wquguru（agentway.dev）"
tags:
  - AI
  - Agent
  - Harness 工程
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 55
status: 精读完成
rating: 核心必复习
source_chars: 39450
---

# Claude Code 和 Codex 的 Harness 设计哲学：殊途同归，还是各表一枝

> [!abstract] 全书主线
> 这不是功能对照表，而是**比较解剖**：比较两套系统如何**承认模型不可靠**，并把这种不可靠**驯化成可持续工作的工程秩序**。
> 封面三句话即全书的坐标：
> **Claude Code —— 控制流先落地 / RUNTIME DISCIPLINE / 秩序住在运行时**
> **Codex —— 制度层先设防 / POLICY AND LOCAL RULES / 规矩住在系统外沿**
> 扉页题词：**"做系统的人，不过是把必然会来的摧残，提前写进控制流，省得它反过来支配你。"**
> 六个关键词：**CONTROL / LOOP / POLICY / STATE / LOCAL GOVERNANCE / VERIFICATION**。

> [!tip] 复习定位
> 全书 55 页，目录给了**正文页码**（PDF 页 = 正文页 + 6，例如正文 p8 = PDF 第 14 页）。本文标题中的页码一律用**原书页码**。结构：**导读 + 阅读地图 + 序言 → 第 1~8 章 → 附录 A（源码地图）+ 附录 B（检查清单）**，一级标题全部展开，**不折叠任何一节**。
> 一句话总判断（p6，背下来）：**"Claude Code 与 Codex 的共同点，不在于它们都很会调用工具，而在于它们都不肯把模型当作一个可以放任自流的部件。"**

---

## 一、前置部分：导读 / 阅读地图 / 序言

### 1. 导读（p1）

> [!note] 三个判断前提
> 1. Claude Code 和 Codex 比较的重点**不在模型，而在 harness**
> 2. **harness 是一种权力分配方式**，而不是若干功能的拼盘
> 3. 工程系统的差别，常常**不在名词，而在秩序住在哪一层**

- 题记：**"人活在世上，就是为了忍受摧残。"** 做 harness 也是——区别只在于，**有人把摧残写进控制流，有人把摧残写进制度层**。
- 建议读法：① 先读序言，确认比较对象是 **harness 的秩序设计**而非模型；② 再读第 1~6 章，顺着**控制面、连续性、工具治理、本地制度、多代理验证**五条比较轴走；③ 读第 7 章收束成总判断；④ 最后读第 8 章转成可执行路径。**只想看总判断可直接跳第 7 章。**

### 2. 阅读地图：如何理解第一本书与这本比较书（p2）

| 两本书的分工 | 定位 | 回答的问题 |
|---|---|---|
| **第一本书**（Claude Code 单体解剖） | 以 Claude Code 为样本，讨论可控 agent 为何必须具备**控制面、query loop、工具权限、上下文治理、恢复路径、多代理验证、团队制度**这些器官 | 一套能在真实工程环境持续工作的 harness，**内部骨架应该是什么样** |
| **这本比较书**（比较解剖） | 把 Claude Code 与 Codex 并置 | 同样做 harness，**哪些更接近共识，哪些体现不同工程路线的取舍** |

> [!warning] 第三类路线（全书反复敲打的"伪第三条路"）
> 很多第三方 harness 表面上也有 memory、skills、compact 和多代理，但**上下文治理的主轴仍然是"先把大量文本塞进 prompt，超了再截断和补救"**。
> 看起来"信息更全"，实际**更费 token，也更容易把工作语义冲淡**。作者认为这更像**尚未把上下文真正治理起来的过渡状态**。

#### 2.1 先看第一本书：Claude Code 给出的九个结构判断（p2）

第一本书主线可压成**九条**：

1. harness 先约束模型**别把工程环境弄坏**
2. **prompt 是控制平面的一部分**
3. **query loop 才是 agent 的心跳**
4. 工具是**受审批、调度、中断语义约束的执行接口**
5. 上下文越多不等于越好；**memory / CLAUDE.md / compact 本质是预算治理**
6. **错误属于主路径**，恢复要第一等设计
7. 多代理的价值在**职责分区与独立验证**
8. 团队落地必须**把规则沉淀成可复用制度**
9. 最终抽成一套稳定的 **Harness Engineering 原则清单**

> [!note] 只读第一本书得到的印象
> Claude Code 的气质偏**运行时治理**——先关心**会话如何连续运行、工具如何别闯祸、恢复如何别把系统拖进死循环、验证如何别沦为形式**。

#### 2.2 再看这本比较书：同一个问题，两者从哪里起笔（p3）

| 比较轴 | Claude Code | Codex |
|---|---|---|
| **控制面** | 更像**动态 prompt 装配线**：秩序压进运行前后的 prompt 拼装、会话状态、上下文治理 | 更像**显式控制层**：instruction fragments、审批策略、工具 schema、thread、rollout、hook 尽量**模块化、类型化、可组合化** |
| **连续性** | 压进**主循环**，强调 **query loop 的心跳纪律** | 拆进 **thread、rollout 和 state bridge**，强调**状态如何被结构化持有和恢复** |
| **工具与权限** | 偏**运行时约束**：调用时如何审批、如何中断、如何避免危险动作直接落地 | 偏**策略语言与工具契约**：schema、approval policy、sandbox、exec policy 这些**显式器官** |
| **本地治理** | 把地方经验**收编成现场记忆**（CLAUDE.md、memory、skills、工作流约束） | 把地方制度**挂到结构化注入和事件系统**（instructions、skills、hooks、明确工具边界） |
| **多代理与验证** | 多代理 = **运行时职责分区**，验证必须**独立于实现阶段** | 通过**显式委派、持久状态和工具化协作**，把验证从"礼仪动作"变成**可跟踪的系统能力** |

#### 2.3 合起来以后，真正清楚的是什么（p4）

1. **比较的重点主要落在 harness**：AI coding system 的核心挑战，首先是**如何让模型在终端、文件系统、权限和团队制度中不失控**；模型能力提升要放在这个前提里理解。
2. **差别主要是秩序安放的位置不同**：Claude Code 更像**从运行时事故经验里塑出来的系统**（优先连续性、恢复、现场治理）；Codex 更像**从显式结构设计里塑出来的系统**（优先控制层命名、策略表达、边界清晰、可组合性）。
3. **后来者不该照抄产品，而该识别自己的主要不确定性**：
   - 问题是**长会话失控、恢复路径脆、验证总被跳过** → 先学运行时纪律；
   - 问题是**规则来源太散、权限边界不清、工具契约不稳、团队难复制** → 先学显式控制层。

#### 2.4 推荐阅读顺序（p5）

1. 序言 → 2. 第 1 章（建立问题意识）→ 3. 第 2~6 章（五条比较轴）→ 4. 第 7 章（总判断）→ 5. 第 8 章（自己动手的路径选择，**含三路对照图**：为什么有些 harness "上下文很满"却依然又贵又乱）。

#### 2.5 一句话总结（p5）

- 第一本书解释：**为什么一个可控的 agent 必须采用这种结构**。
- 这本比较书解释：**当两套系统都认真做 harness 时，它们为什么会长得不一样**。

### 3. 序言：两套 Harness，不必假装是同一匹马的附件（p6）

> [!warning] 最容易犯的错误
> 拿一张功能对照表当思想史：左边"有技能"右边"有技能"、左边"有沙箱"右边"有沙箱"……**省事，但几乎什么也没说**。
> **工具栏上的名词相同，不代表系统的骨架相同。就像两个城市都修了桥，不能说明它们是按同一条河设计的。**

- 两者都把模型放进了**更麻烦的环境**：终端、文件系统、权限、工具调用、团队规范、长会话、恢复路径。此时决定成败的**往往不再是模型本身**，而是外面那套**不怎么讨喜的约束装置 = harness**。
- **Codex 的系统意志**（看 `core/src/lib.rs`）：把 **thread、rollout、state bridge、instructions、skills、hooks、sandboxing、exec policy、tools** 拆成模块，让控制层显式地**可组合、可导入、可序列化、可策略化**。
- **Claude Code 的系统意志**（看 `src/query.ts` 及其周围的 compact、tool orchestration、permission、中断与恢复）：精华发生在**"这轮怎么接下一轮"**——**先得连续运转，然后才谈如何把规则拆得更漂亮**。
- **共同前提：都承认模型不可靠**。于是都不能让模型在无边界条件下操作 shell、文件与网络，也不能指望它凭一时聪明维持长会话秩序；早晚都要补齐 **prompt 分层、状态持久化、权限控制、上下文治理、失败恢复、验证机制、本地制度**这些器官——**只是器官的位置不一定一样**。

> [!note] 边界声明（作者自述，p7）
> 本书**不提供 Claude Code / Codex 的源代码副本，也不大段转录实现文本**（版权与边界感）。结论基于**文件结构、模块接口和可观察的设计意图**——讨论的是**系统怎样思考自己**。

> [!note] 两个比喻（p6-7，必背）
> - **Claude Code**：从**运行时纪律**出发。担心会话怎么断、工具怎么串、compact 怎么救、用户怎么插话、子代理怎么收尸。**"像个知道现场会出乱子的人"**，把本该由"聪明"解决的问题提前交给控制流与恢复流。
> - [[Codex]]：从**结构化控制层**出发。把 instruction fragment、thread、approval policy、tool schema、hook event、exec policy 尽量明说，**"它不相信默契，宁可多定义几个类型，也不愿靠一团含混的约定维持秩序"**。

> [!question] 序言留下的真问题
> 别问"有没有最佳实践"（太像买厨具）。要问：**你的主要不确定性在哪？你准备把秩序安放在哪？**
> **"你把控制权放在哪一层，系统以后就会围着哪一层长肉。"**

> [!info] 版本信息（p2 / p7）
> `agentway.dev`，系列《从会用 Agent，到做出 Agent PoC》；**2026-04-01 ‧ rev fbf2b4**；作者署名 **@wquguru**；在线版 `harness-books.agentway.dev/book2-comparing`。附注彩蛋：**"Claude Code 源码泄漏的愚人节"**（2026.04.01）。

---

## 二、正文：第 1~8 章

### 4. 第 1 章 为什么要把 Claude Code 和 Codex 放在一起看（p8）

> [!abstract] 章主线
> 比较它们，是为了看**两种不同的驯化路线**，而不是看谁更会调用命令。

#### 4.1 因为它们比较的是对模型的不信任（p8）

- 当作"两个会写代码的助手"来比会很无聊（谁支持更多工具、终端体验、配置项细不细）——**这些不解释系统为何呈现今天的形态**。
- 真正值得比的：它们都承认一件对产品宣传不友好的事实——**模型不能直接拿来当执行体**。它会误判、会忘记上下文、**会把语气里的自信和结论里的正确性混为一谈**。
- 一旦接上 shell、文件系统和多轮状态，问题就不再是"答得对不对"，而是**"它做过的事以后谁来收拾"**。

| 系统 | "不信任"的表现形式 | 依据文件 |
|---|---|---|
| **Claude Code** | 像**做过事故复盘的系统**：对失败、膨胀、中断、误操作的**想象力很丰富** | `query.ts`、`toolOrchestration.ts`、`compact.ts`、Bash 相关 prompt |
| [[Codex]] | 落实为**显式模块边界**：把职责拆出来，**秩序不能靠模型自己领会** | `core/src/lib.rs`：`instructions`、`skills`、`sandboxing`、`exec_policy`、`rollout`、`state_db_bridge`、`thread_manager` |

> [!note] 作者金句
> "一个系统如果老是预设好几种失败路径，通常是因为**它见过太多乐观主义留下的烂摊子**，而不只是因为悲观。"

#### 4.2 Claude Code 代表一种运行时优先的驯化路线（p8）

- 问题意识强烈围绕**"会话如何连续"**：不只是要回答，还要**在回答之后继续存在**；不只是要执行，还要**在执行之后保留秩序**。这种压力让架构自然向**运行时编排**倾斜。
- **关键词（像值班表，不像品牌文案）**：`query loop`、`compact`、`tool orchestration`、`interrupt`、`permission ask/allow/deny`、`forked agent lifecycle`。
- **长处**：对"连续工作中的脏活"特别敏感——**消息膨胀、输出截断、工具结果回灌、上下文裁剪、子代理状态隔离、验证阶段独立、hook 生命周期收口**。这些**不是靠漂亮接口定义能解决的，必须经运行时一轮轮摔打**。

#### 4.3 Codex 代表一种显式控制面优先的驯化路线（p9）

- 控制层尽量做成**显式结构**，三处证据：
  1. **`instructions/src/fragment.rs` + `user_instructions.rs`**：用户指令与 skill 指令以**带有清楚 marker 的 contextual fragment** 进入 prompt；AGENTS.md 被包装成**边界明确的用户消息**，skill 以 `<skill>` 片段注入。**近乎文书工作的偏爱：不拒绝灵活，但不愿让灵活失去边界。**
  2. **`tools/src/lib.rs` + `local_tool.rs`**：工具是**一组 schema 化的构造结果**，而不只是一堆运行时对象。`exec_command`、`shell`、`write_stdin`、`request_permissions`、`spawn_agent`、`wait_agent` 在系统里**首先是接口定义，其次才是执行动作**。
  3. **`execpolicy/src/lib.rs`**：审批与执行限制**单独做成 crate**，含 `Policy`、`Rule`、`Evaluation`、`Decision`、`parser` 等概念——把权限策略往**"可解析的政策语言"**推了一步（很多系统的权限策略散落在运行时各处）。

#### 4.4 两者都在回答同一个问题，但起笔位置不同（p10）

> 共同问题：**如何让一个会说话、会调工具、但本质不可靠的模型，在工程环境里做出可接受的事？**

| 系统 | 起笔位置 |
|---|---|
| **Claude Code** | "模型已经在循环里了。**我们怎样保证它这一轮不会把下一轮弄坏？**" |
| [[Codex]] | "模型会接触很多控制信息。**我们怎样把这些信息做成显式、可组合、可策略化的结构？**" |

- **前者强调流转，后者强调分层**；前者把秩序安在 **runtime heartbeat** 上，后者安在 **typed substrate** 上。**都不轻信模型，但把"不信任"安放在不同地方。**

#### 4.5 为什么这种差异值得团队认真看（p10）

> 一个团队以后会形成什么样的工作方式，**常常取决于它最先把秩序放在哪**。

| 先强调运行时连续性 → 团队关注 | 先强调显式控制面 → 团队关注 |
|---|---|
| 错误恢复 | 指令边界 |
| 中断响应 | 配置层级 |
| 状态污染 | tool schema |
| 工具编排 | policy 语言 |
| 长会话可靠性 | thread state 与持久化 |

> [!warning] 真正的错法
> 两种方向都没错。**错的是混着用**——最后**既没有运行时纪律，也没有清楚的控制层，只剩一堆可以演示、但不好维护的聪明把戏**。

#### 4.6 本文的基本判断（p11）

- 两者代表**两种 harness 设计哲学**，不只是"谁功能更全"。
- **殊途同归**：都知道模型不可信，**真正可信的只能是约束结构**。
- **各表一枝**：一个更接近**从现场经验里塑出来的运行时系统**，另一个更接近**由类型、策略和线程模型塑出来的控制系统**。

---

### 5. 第 2 章 两种控制面：Prompt 拼装与 Instruction Fragment（p12）

> [!info] 建议复习原书图表：p12 - 图 1 控制面对比图
> 核心结论：控制面的差别**不在文风**，而在**指令是"层层拼装的动态组合物"还是"带编号、有边界、有来源类型的结构化片段"**——这决定了后续能不能程序化治理（优先级、合并规则、可见性规则）。

#### 5.1 控制面这件事，首先不是文风问题（p13）

> 谈 prompt 最容易落到文风上，仿佛控制的核心是把一段文字写得更像老工程师——**"这有点像把警察制度理解成说话语气"**。

| 系统 | 做法 | 重点 |
|---|---|---|
| **Claude Code** | `constants/prompts.ts`、`utils/systemPrompt.ts`、`claudemd.ts`、memory 与 output style **按运行时条件注入 system prompt**（层层拼装） | 不是文案，而是**多个来源如何排优先级、避免互相打架** |
| [[Codex]] | `instructions/src/fragment.rs` 定义 AGENTS.md 与 skill 的 fragment 标记；`user_instructions.rs` 把用户指令**序列化成带目录和边界标记的消息** | instruction 不是随意串接的自由文本，而是**"有开始、有结束、有来源类型"的上下文单元** |

#### 5.2 Claude Code 的控制面是动态装配线（p13）

- 朴素前提：**控制面会随任务、memory、工具能力和团队注入而变化，不是固定文本**。
- 装配顺序：**默认 prompt 做底板 → append prompt 加要求 → agent prompt 补角色 → CLAUDE.md 与 memory 带现场条件**。
- **好处**：同一主循环适配多场景。**代价**：必须在乎**装配顺序**，否则层层叠加**容易互相覆盖、语义稀释**。
- 因此它很依赖**运行时的 prompt 治理**——控制面是**不断被注入、覆盖、折叠和压缩的动态组合物，而非静止法规**。与 loop 性格相配：**每轮都要重新计算"现在什么最重要"**。

#### 5.3 Codex 的控制面是带编号的公文系统（p13）

- 命名即立场：**`ContextualUserFragmentDefinition`**——强调**片段类型、起止边界、包裹规则和消息转换**。一段本地规则不只"有内容"，还必须**能被识别为某一类内容**。
- 具体常量（p13-14）：`AGENTS_MD_START_MARKER` / `AGENTS_MD_END_MARKER` / `SKILL_OPEN_TAG` / `SKILL_CLOSE_TAG`；由 `ContextualUserFragmentDefinition::wrap()` 与 `into_message()` 包装成 `ResponseItem::Message`。
- `UserInstructions` 把目录序列化成 `# AGENTS.md instructions for ...`；`SkillInstructions` 还带 `<name>` 和 `<path>`——**连"这段规则来自哪个目录、哪个 skill 文件"都不让模型猜**。
- **直接后果**：**控制面可调试性更强**（哪段内容来自哪里一目了然）；**更适合继续程序化**——今天是 marker，明天就可能细化为 **precedence、merge rule 或 visibility rule**。

**骨架：两种控制面装配（p14，原文 pseudocode）**

```
// 骨架: Claude Code 动态拼装 (源: constants/prompts.ts, utils/systemPrompt.ts ...)
system_prompt = concat(
    default_prompt,      // 底板
    append_prompt,       // 外加
    agent_prompt,        // 角色
    claudemd_layers,     // team / personal / project
    memory_sections,     // session memory
    output_style         // 表达约束
)
// 运行时每轮重算：memory 预取、collapse、microcompact、autocompact

// 骨架: Codex fragment 拼装 (源: instructions/src/fragment.rs, user_instructions.rs)
for frag in [agents_md, skill, user_instructions]:
    body = ContextualUserFragmentDefinition::wrap(
        START_MARKER, content, END_MARKER,
        meta { source_dir, name, path }
    )
    msg = frag.into_message()      // -> ResponseItem::Message
    thread.append(msg)
```

**不变式（invariants，p14）**

```
assert every fragment has matching (START_MARKER, END_MARKER)     # marker 成对
assert fragment.source ∈ {AGENTS_MD, SKILL, USER}                 # 类型可识别
assert precedence(project) > precedence(team) > precedence(default) # 优先级单调
assert claudemd_layers 覆盖顺序 = team → personal → project        # 后注入覆盖先注入
assert child_agents_md enabled ⇒ 附加 scope/precedence 说明        # 作用域显式
```

#### 5.4 AGENTS.md 与 CLAUDE.md：同样是本地规则，气质却不同（p15）

| 文件 | 比喻 | 特征 |
|---|---|---|
| [[CLAUDE.md]] | **工程现场公告板** | 贴近任务目录，与 memory/skill 一起构成"做事时该记住什么"；适合登记**常识、禁忌与局部制度** |
| **AGENTS.md** | 被拉进 **hierarchy 讨论**的制度文件 | `docs/agents_md.md` 明确：**即便当前没有 AGENTS.md，开启 `child_agents_md` 时系统也会追加作用域与优先级说明**；关心的不只是"有没有规则"，还有**"适用范围与继承关系有没有被系统明说"** |

> [!note] 一句话概括
> **Claude Code 让现场规则进入会话，Codex 让现场规则进入制度。**

#### 5.5 两种控制面的代价（p15）

| 路线 | 优点 | 代价 |
|---|---|---|
| 运行时装配线 | 灵活 | **难以彻底形式化**，依赖主循环与工程经验；规则一多要防**互相覆盖与语义稀释** |
| 结构化片段 | 显式 | **更重**：marker、类型、序列化与注入方式都要定义，还得区分**谁是一等对象** |

> **前者养出经验型控制力，后者养出制度型控制力**——一个长于灵活但不够显式，一个长于清楚但要持续维护结构成本。

#### 5.6 这章的比较结论（p15）

- Claude Code 把 prompt 视为**运行时控制面的动态拼装结果**；Codex 把 instruction 视为**可识别、可包裹、可序列化的结构化片段**。
- **前者更像现场编导，后者更像制度秘书。**
- 选择依据：**你更怕哪种失控**——怕**长会话指令失真、现场变化太快** → 欣赏动态装配；怕**规则来源不清、作用域模糊、无法系统化治理** → 欣赏 fragment 化。

---

### 6. 第 3 章 心跳放在哪：Query Loop 对照 Thread、Rollout 与 State（p16）

> [!info] 建议复习原书图表：p16 - 图 2 连续性对比图；p18 - 图 3 Codex 线程、turn 与状态细节图
> 核心结论：**连续性主权归谁，谁就定义了 harness 的中心**；Codex 的图 3 说明它更接近**执行记录器**而非**现场对话管理器**。

#### 6.1 代理系统的核心是连续性（p17）

> 把代理系统当成"多轮聊天"，**就像把数据库当成"一个比较耐心的记事本"**——掩盖了真正的架构难题。

连续性真正难在：**上一轮做了什么这一轮怎么接、工具结果怎么回填、中断后怎么收口、上下文过长怎么整理、失败时要重试还是忠实汇报**。**这些问题决定系统是不是 agent**。

#### 6.2 Claude Code：把连续性压进主循环（p17）

- 主轴在 **`query()` 与 `queryLoop()`** 一带，把关键问题压进**循环状态**：当前消息序列、`tool use context`、**compact 跟踪**、**output token 恢复计数**、`pending summary`、`turn count`、`transition`。
- 对"代理如何活着"的回答是**运行时性的**：系统骨架是**一个不断自我校正的会话发动机**。
- **优势很现实**：工具返回顺序、输出截断、`prompt too long`、`history snip`、`microcompact`、用户插话——**这些真实麻烦都发生在 loop 里**。它不回避，而**把它们当作 loop 内部的合法状态**。
- 设计有**工程的粗粝感——不优雅但通常更稳**。

#### 6.3 Codex：把连续性拆成线程、rollout 与状态桥（p17）

- **更"账本化"**：`core/src/lib.rs` 把连续性分摊到 `codex_thread`、`thread_manager`、`rollout`、`state_db_bridge`、`state`、`message_history`。
- **`sdk/typescript/src/thread.ts` 里 thread 已是外部开发者可直接操作的一级概念**：`Thread` 持 `id`，可 `runStreamed()` 或 `run()`，`thread.started` 回填线程 ID；**approval policy、working directory、sandbox mode、network access、additional directories 等 turn 级条件都是紧耦合的显式参数**。
- **"线程主权"很具体**：`runStreamedInternal()` 先做 `normalizeInput()`（分离文本与图像）、调 `createOutputSchemaFile()` 备 schema，再把 `threadId`、`approvalPolicy`、`sandboxMode`、`workingDirectory`、`networkAccessEnabled`、`additionalDirectories` 一并送进 `_exec.run()`；收到 `thread.started` 事件，对象即更新 `_id`。
- **rollout 的存在尤其说明问题**：Codex 在乎**回放、索引、持久化和会话外可见性**——系统更接近**执行记录器**，而非现场对话管理器。

#### 6.4 差别在于状态安放的位置（p19）

> **Claude Code 当然有状态，Codex 当然有循环——差异不在有没有，而在主权在哪。**

| 系统 | 状态主权 | 心智位置 |
|---|---|---|
| **Claude Code** | 交给 **query loop**："会话怎么继续"是 runtime 核心问题 | query loop 像**发动机室**——重要但不一定是用户心智模型的中心 |
| [[Codex]] | 交给 **thread 与 rollout 结构**：连续性不该是内部控制流的副产物，而是**被线程与状态基础设施承接的显式事实** | `Thread` 在 TypeScript SDK 里已是**产品概念**，开发者直接围绕它思考 agent turn |

**不变式：连续性主权（p19）**

```
// Claude Code (源: src/query.ts)
assert loop owns {messages, toolUseContext, compactTracking, turnCount}
assert every loop iteration recomputes "what matters now"
assert pending tool_use 在同一 loop iteration 内必须被闭合或 synthetic 兜底

// Codex (源: core/src/lib.rs, sdk/typescript/src/thread.ts)
assert thread.id is stable across runs; rollout records every turn
assert turn-level {approvalPolicy, sandboxMode, workingDirectory} 在 exec.run 前固定
assert thread.started 事件先于任何工具调用 emitted
assert state_db_bridge 持久化早于主循环退出
```

**中断与 pending tool_use 的故障矩阵（p19-20，原文表格）**

| 事件顺序 | 前置状态 | 触发 | Claude Code 下一步 | Codex 下一步 |
|---|---|---|---|---|
| 用户中断 + 工具在飞 | `tool_use` 未闭合 | 用户 abort | **在 loop 内 synthesize tool_result，闭账** | **线程层 abort，写 rollout `interrupted` 事件** |
| 模型输出被截断 | `max_output_tokens` 上限触发 | 截断 | **提升 cap 或追加 meta user msg 续写** | **线程记录 truncation，由 caller 重启 turn** |
| `prompt too long` | 会话过胀 | PTL | **loop 内 collapse / reactive compact / surface** | **由 `thread_manager` 裁剪 history 再下一轮** |
| 进程重启 | 会话中途崩溃 | crash / kill | **依赖外部 PR / Git 重建，loop 状态易丢** | **rollout + `state_db_bridge` 可按 `thread.id` 重放** |
| 恢复失败 | 连续 compact 失败 | 熔断阈值 | **跳过 stop hook，faithful 报错** | **返回 state bridge 错误，保留 thread 记录** |

#### 6.5 对恢复与可审计性的影响（p20）

| 系统 | 恢复强项 | 比喻 |
|---|---|---|
| **Claude Code** | **离现场近**：reactive compact、token 上限恢复、工具中断处理**在 loop 内部被发现与修复**，不需先搬运到更高层状态模型 | **现场救火队**——擅长**维持运行** |
| [[Codex]] | **状态可追踪性**：线程有 ID、rollout 有记录、state bridge 与 message history 提供更清楚的外部结构，容易回答"上一轮到底发生了什么" | **带档案系统的调度中心**——擅长**说清楚运行是如何被维持的** |

> [!note] "档案意识"证据
> `core/src/lib.rs` **不只暴露 `CodexThread`，还显式导出 `ThreadManager`、`RolloutRecorder`、`state_db_bridge`、`message_history`**——把这些器官放到根模块出口附近，**等于承认连续性不是 loop 的副产品，而是基础设施本身**。

#### 6.6 对产品和团队接口的影响（p21）

- **主权在 loop** → 团队沿**运行时问题**组织：哪些错误要恢复、哪些动作应中断、**compact 何时触发**、工具结果如何串回主对话。
- **主权在线程与状态结构** → 团队沿**接口与治理**组织：thread 生命周期、**rollout 保留哪些事件**、状态库放哪、**approval policy 如何成为 turn 级选项**。
- **Claude Code 更像先把 agent 做会再嵌制度；Codex 更像先立制度接口再让 agent 在里面工作。**

#### 6.7 本章结论（p21）

> **Claude Code 的连续性更多由 query loop 承担，Codex 的连续性更多由 thread、rollout 与 state 基础设施承担。**
> 前者强调 **runtime heartbeat**；后者强调 **persisted session substrate**。
> **这不是审美差异，这是系统权力分配。谁来拥有连续性，谁就定义了 harness 的中心。**

---

### 7. 第 4 章 工具、沙箱与策略语言：谁来阻止模型动手太快（p22）

> [!info] 建议复习原书图表：p22 - 图 4 工具治理对比图
> 核心结论：真正区分 AI coding system 的，是**调工具之前谁拥有最后解释权**；shell 不大关心文风。

#### 7.1 真正危险的是开始执行（p22）

> **模型说错话只浪费时间，跑错命令就可能把目录、仓库、进程和工作流一起带坏。**

| 系统 | "认真"的方式 | 依据文件 |
|---|---|---|
| **Claude Code** | 在**运行时**把工具纳入**调度纪律**：能不能跑、怎么跑、能否并发、用户有没有拒绝、如何中断、结果怎么回到上下文 | `toolOrchestration.ts`、`toolExecution.ts`、`StreamingToolExecutor.ts`、`useCanUseTool.tsx`、Bash 专门 prompt、`allow/deny/ask` 语义 |
| [[Codex]] | 把工具本身做成**类型化接口**：`tools/src/lib.rs` 导出工具构造器，`local_tool.rs` 定义 `exec_command`、`shell`、`shell_command`、`request_permissions` 等 schema | **工具在 Codex 里首先是规范化 API，其次才是执行单元** |

#### 7.2 Claude Code：重点在运行时编排和危险动作约束（p23）

- 强烈**现场调度感**：并发看 schema 与 **`isConcurrencySafe()`**；上下文修改要保证**回放顺序稳定**；流式执行还要处理**中断、synthetic result 和 UI 反馈**。
- 它承认工具调用是**"一个带后果的过程"而非单点动作**——**像给模型装工地监工**：先做哪个、哪些能并行、哪些串行、做完怎么记账、中途被叫停怎么办。
- **对 Bash 这类高风险工具的"唠叨"，正是成熟工程对危险接口的态度。**

#### 7.3 Codex：重点在工具 schema、审批参数和策略引擎（p23）

- `local_tool.rs` 里 **`exec_command` 显式拥有 `cmd`、`workdir`、`shell`、`tty`、`yield_time_ms`、`max_output_tokens`、`login` 和 approval 相关字段**——不是接收一个字符串命令了事；`shell` / `shell_command` 描述层**直接要求设 `workdir`、提醒别滥用 `cd`**。**正确使用方式被嵌进工具定义本身。**
- 审批与权限提升抽成**显式参数**，**`request_permissions` 做成单独工具**，**`execpolicy` 单独做成 crate**——`Policy`、`Rule`、`Evaluation`、`Decision`、`parser` 这套命名等于说：**执行边界已经是一门小型政策语言，不只是几个 if/else**。
- **不是虚张**：schema **required 字段明确、`additional_properties` 关闭**；`execpolicy/src/lib.rs` 不仅导出 `parser` 和 `PolicyParser`，还导出 **`blocking_append_allow_prefix_rule`、`blocking_append_network_rule`** 这种修正 helper——**Codex 不只检查政策，还准备了修改和补丁的正式入口**。

#### 7.4 运行时审批对照策略语言（p23）

| 系统 | 机制 | 长处 | 缺点 |
|---|---|---|---|
| **Claude Code** | **运行时审批链**：`ask/allow/deny` 与调用现场紧耦合，按**上下文、工具类型、用户动作和会话状态**决定 | **灵敏** | 规则容易**藏在 runtime 逻辑里** |
| [[Codex]] | **显式策略语言与参数化审批**：exec policy 把规则抽离，**可单独解析和评估** | **可读性与可迁移性更强**，适合团队治理 | **系统更重**，policy 设计必须当正事维护 |

> 直说：**前者像"值班经理现场拍板"，后者像"公司先写好制度，再看这单是否合规"。**

**骨架：两种风险闸门（p24）**

```
// 骨架: Claude Code 运行时审批 (源: src/hooks/useCanUseTool.tsx, StreamingToolExecutor.ts)
decision = hasPermissionsToUseTool(tool, input, ctx)     // allow | deny | ask
match decision:
    allow: schedule_with_concurrency_check(tool)          // isConcurrencySafe()
    deny:  reject(reason)                                 // sticky
    ask:   route_to(coordinator | swarm | interactive)
interrupt_semantics = tool.interruptBehavior ∈ {cancel, block}

// 骨架: Codex exec-policy 评估 (源: execpolicy/src/lib.rs, local_tool.rs)
policy = PolicyParser.parse(source)
for rule in policy.rules:
    eval = rule.evaluate(exec_command { cmd, workdir, shell, tty,
                                        yield_time_ms, max_output_tokens, login })
    if eval.matches: return Decision::{Allow | Deny | RequestPermissions}
return Decision::default
```

**审批决策树（p24）**

```
tool_call
├─ schema 校验失败            → deny（additional_properties=false 阻止乱塞）
├─ 高危前缀匹配 deny rule     → deny
├─ 网络/提权匹配 ask rule     → request_permissions（显式工具）
├─ 无匹配 & sandbox 可覆盖    → allow（受 workdir/sandbox mode 约束）
└─ 无匹配 & sandbox 保守      → ask
```

**超时与参数阈值（p24-25）**

| 名称 | 含义 | 源引用 |
|---|---|---|
| `yield_time_ms` | 单次 exec 允许阻塞的毫秒上限 | `local_tool.rs`（`exec_command`） |
| `max_output_tokens` | 工具输出纳入上下文的 token 上限 | `local_tool.rs` |
| `additional_properties=false` | 阻止模型乱塞参数 | `local_tool.rs`（schema） |
| Bash 子命令数 cap | 单次 Bash 调用允许的复合子命令上限 | `bashPermissions.ts` |

#### 7.5 沙箱与审批：产品定义问题（p25）

> **沙箱、审批、权限不是安全附属件——对 coding agent 而言，它们定义了产品是什么。**

- 若允许模型在用户目录直接跑任意命令，**就是把风险转嫁给了用户**；反过来，**能显式表达 sandbox mode、network access、approval policy、additional directories、state DB 位置和 MCP tool approvals**，才是**同时交付能力与行为边界**。
- Codex 把 **turn 级条件暴露在 `thread.ts` 里，视之为线程语义**；Claude Code 把边界**压到运行时现场**（工具执行、中断、permission hook、Bash 限制）。
- **一个"边做边看守"，一个"先给出执行契约再开始做"。**

#### 7.6 MCP、扩展工具与边界外移（p25）

- **Claude Code**：把 **skill / hook / permission / 工具 prompt 拼成场景化治理链**，让本地规则跟着现场进主循环。
- [[Codex]]：把外部能力**统一纳入工具系统**——`tools/src/lib.rs` 的 **MCP resource、dynamic tool、tool discovery** 说明**扩展也应是 schema 化、公理化的工具对象，而非临时约定**。
- **生态一旦变大，"扩展能力如何服从总规则"就成了压舱石：谁先想清楚边界外移，谁的扩展体系就不会变成杂物间。**

#### 7.7 本章结论（p25-26）

> **Claude Code 的工具治理更强地依赖运行时编排与现场审批，Codex 的工具治理更强地依赖 schema、参数化权限和独立策略系统。**
> **前者像经验丰富的工头，后者像有制度处和法务部的施工单位。**
> 只看"都能跑命令"就会错过真正重要的差异——**重要的是，谁在工具动手之前拥有最终秩序。**

---

### 8. 第 5 章 技能、Hook 与本地规则：系统如何学会守乡约（p27）

> [!info] 建议复习原书图表：p27 - 图 5 本地治理对比图
> 核心结论：同样"支持 skills 和 hooks"是同义反复；真正的差别是 **"让 agent 在这里干活更像本地人"（Claude Code）** 还是 **"让本地规则进入一套可管理的制度框架"（Codex）**。

#### 8.1 真正能落地的 agent，一定会地方化（p27）

- 通用 coding agent 一旦给团队干活就遇到同一问题：**公司有公司规矩，仓库有仓库规矩，目录有目录规矩，人还有怪脾气**。**系统不能吸收这些局部制度，就只能停在演示环境里。**

#### 8.2 Claude Code：把局部制度做成现场记忆（p28）

- 地方化能力落在 **`CLAUDE.md`、skill、hook、session memory**，组合起来有**"现场经验沉淀"味道**：CLAUDE.md 说清此仓库/目录/团队的常识，skill 打包工作流，hook 挂生命周期，session memory 让当前工作**不必每轮重新做人**。
- **共同特点：贴近任务现场**——让规则**进入当前会话、参与当前执行**，而不是先定义万古不变的制度。
- 比喻：**一个随身带笔记本的工程师，走到哪把当地规矩抄下来**——很实用，适合多项目/多目录/多约束并存；**但没额外整理的话，知识容易以"现场补丁"扩张**。

#### 8.3 Codex：把局部制度做成结构化注入和事件系统（p28）

| 器官 | 制度化表现 |
|---|---|
| **skill** | `skills/src/lib.rs` 把 system skills 装到 **`CODEX_HOME/skills/.system` 并做 fingerprint**——skill 不是临时读入的文本，而是**被安装、被管理、可追踪版本的资产**；`install_system_skills()` **比对 fingerprint，仅 marker 不匹配时才覆写** |
| **AGENTS.md** | 不只是"读一份本地说明"，还伴随**作用域和 hierarchy 讨论**——局部规则**不只是内容，还带位置关系** |
| **hook** | `hooks/src/engine/mod.rs` 把事件拆成 **`session_start`、`pre_tool_use`、`post_tool_use`、`user_prompt_submit`、`stop`**；每个 handler 都有 **`event_name`、`matcher`、`timeout`、`status message`、`source path`、`display order`**——接近**显式生命周期事件系统** |

- engine 还分 **`preview_*` / `run_*` 两条路径（先预览再执行）**；**Windows 上因能力不完整，明确关闭 `codex_hooks` 并返回 warning**——**hook 能不能开、为什么不开，都希望可解释**。

#### 8.4 Claude Code 偏经验收编，Codex 偏制度挂载（p28）

- Claude Code：把现场经验**不断收编进主循环附近**，擅长让 agent 在当前上下文里迅速学会**"这里怎么办事"**。
- Codex：把地方规则**挂载到明确控制面与生命周期机制上**，擅长让规则被**分类、排序、安装、触发**。
- 团队感：**前者像熟悉现场、懂看气氛的老员工；后者像制度意识极强的新项目经理——先把规则贴出来再协调人做事。**

**骨架：Codex hook 生命周期（p28-29）**

```
// 骨架: Codex hook engine (源: hooks/src/engine/mod.rs)
events = [session_start, user_prompt_submit, pre_tool_use, post_tool_use, stop]
for ev in events:
    handlers = preview_handlers(ev, ctx)          // 先预览命中
    emit(preview_event { ev, handlers })
    for h in handlers sorted by display_order:
        if match(h.matcher, ctx) and not timed_out(h.timeout):
            run_handler(h)                        // 真正触发
        else:
            log_skip(h, reason)
on platform == windows: disable(codex_hooks); warn("incomplete support")
```

**不变式：hook 事件顺序（p29）**

```
assert session_start fires once per thread before any tool_use
assert pre_tool_use fires immediately before execution; post_tool_use after
assert stop fires exactly once per thread termination path
assert preview_* path never executes handlers; only run_* does
assert each handler has {event_name, matcher, timeout, source_path, display_order}
assert display_order 稳定 ⇒ 同一事件下多 handler 可重放
assert skill fingerprint 不匹配 ⇒ 触发重装；匹配则跳过    (skills/src/lib.rs)
```

#### 8.5 对组织可复制性的影响（p29）

| 路线 | 适应力 | 复制力 | 代价 |
|---|---|---|---|
| 主要靠**现场经验注入** | 适应新仓库更快、在复杂局部语境中更有效 | 复制到更多团队**需要额外整理**，否则**各写各的 CLAUDE.md、各做各的 skill，像各省自印教材** | 知识以补丁扩张 |
| 主要靠**结构化注入与事件挂载** | —— | **组织扩展上更有潜力**：规则易**统一分发、版本化和审计** | **学习成本更高**，团队要先接受更多显式制度 |

> 经典取舍：**越贴近现场越有弹性，越制度化越易复制。真正决定结果的，是团队需要哪一种稳定性。**

#### 8.6 本章结论（p29-30）

- **Claude Code 更倾向于把局部治理做成现场记忆与运行时注入；Codex 更倾向于把局部治理做成结构化资产与生命周期事件系统。**
- **差别在于：Claude Code 问"怎样让 agent 在这里干活更像本地人"，Codex 问"怎样让本地规则进入一套可管理的制度框架"。**

---

### 9. 第 6 章 委派、验证与持久状态：谁来防止系统自己给自己打高分（p31）

#### 9.1 多代理的真正问题是责任（p31）

> 一听多代理就想到效率提升，**像听公司扩编**——其实真正棘手的从来是**多出来的责任怎么切**。
> **若同一系统既执行又总结又验证，还顺手给自己写评语，结论多半令人宽慰但不可靠："干得不错"。**

- Claude Code 清醒地把 **explore、execute、synthesis、verification 拆开**——**verify 是独立纪律而非礼貌动作**，系统不愿让"完成"由执行代理自己宣布。
- Codex 也走这条路：`tools/src/lib.rs` 里的 **`create_spawn_agent_tool_v*`、`create_wait_agent_tool_v*`、`create_send_message_tool`、`create_close_agent_tool_v*`** 说明**委派是正式工具能力，不是黑魔法**。

#### 9.2 Claude Code：多代理服务于运行时职责分区（p31）

- 围绕**主循环与任务推进**展开——**主代理不该什么都自己干，尤其不该既干活又验收**。
- 四个用途：**探索外包、执行分流、synthesis 汇总、verification 独立复核**。
- 很符合它"强项在运行时编排"的定位：多代理被纳入**"当前这轮怎么推进"的治理框架**，而不是**先有 agent platform 再往里塞任务**。

#### 9.3 Codex：多代理服务于显式工具化协作（p31）

- 把**委派定义成工具接口**，多代理更像**正式子系统**。两个直接影响：
  1. 委派动作**更易被记录、审计和组合**（显式工具调用，不是 runtime 魔法）；
  2. 协作**更易与线程、状态和审批体系对齐**（thread/rollout/policy 本就是一等公民）。
- `agent_tool.rs` 里 `spawn_agent`、`send_input`、`wait_agent`、`close_agent` **各有 schema**：
  - `send_input` 区分 **`interrupt=true` 立即打断** 与 **默认排队**；
  - `wait_agent` 有 **default/min/max timeout**；
  - `close_agent` **连 open descendants 一起关闭**。
  - **抢占、等待、收尾都是协议字段**——适合做成平台能力，**不见得更灵巧但更易长期维护**。

#### 9.4 持久状态让验证不只是礼仪（p32）

> 验证流于形式的一个主因：**系统没有足够好的状态承接**——上一步干了什么、为什么、哪些工具动过、哪些文件变过，**若只在执行代理脑子里，验证就容易沦为貌似认真实则缺材料的表演**。

| 系统 | 补的是哪一类问题 |
|---|---|
| **Claude Code** | 让**会话状态、工具结果和恢复分支在 runtime 里连续可见**，配合独立验证纪律**降低自我美化** → 补**执行者过于沉浸现场**的问题 |
| [[Codex]] | 通过 **thread、rollout、message history、state DB bridge** 给验证提供更清楚的**材料基础** → 补**系统协作必须留下结构化证据**的问题 |

#### 9.5 对恢复与收尾的不同态度（p32）

- **Claude Code**：很在乎 **task cleanup、父子 abort 传播、subagent lifecycle hook**——多代理首先是**运行时现场的一部分**，出问题必须能**及时收口**。→ **现场总工，担心人散场后地上还留坑**。
- [[Codex]]：把代理生命周期纳入**显式状态管理和调用协议**——不只关心"子代理死没死"，还关心**"委派行为作为系统事件该如何留存"**。→ **带项目管理系统的组织者，担心每个协作动作是否进入记录体系**。

**骨架：Codex 代理委派协议（p32）**

```
// 骨架: agent_tool.rs spawn/wait/send/close
handle = spawn_agent { role, prompt, timeout, inherit_approval }
for msg in updates:
    send_input(handle, msg, interrupt ∈ {true, false})   // true=立即打断, false=排队
result = wait_agent(handle, timeout ∈ [min, default, max])
close_agent(handle, cascade=true)                        // 连同 open descendants 一并关闭
```

**孤儿与超时故障矩阵（p32-33）**

| 事件顺序 | 前置状态 | 触发 | 下一步 | 阈值 |
|---|---|---|---|---|
| 父代理 abort | 子代理在飞 | `parent.abort` | **cascade abort 传到 handle；写 rollout 事件** | — |
| `wait_agent` 超时 | 子代理未返回 | `timeout ≥ max` | **关闭 handle，返回 timeout 结果** | `wait_agent.max` |
| `send_input(interrupt=true)` | 子代理排队中 | 抢占 | **丢弃队列，注入新输入** | — |
| `close_agent` | 有 open descendants | 显式关闭 | **级联关闭所有后代** | `cascade=true` |
| 子代理崩溃 | — | 异常退出 | **返回 error，保留 thread 记录** | — |
| handle 泄漏 | 任务结束未 close | finalize | **强制 close + evict** | **不允许悬挂句柄** |

#### 9.6 本章结论（p33）

> **Claude Code 的多代理设计更强调运行时职责分离与现场收尾；Codex 的多代理设计更强调工具化委派、状态承接与可审计协作。**
> **二者都试图避免系统自己给自己打高分**——只是 **Claude Code 更靠角色分离和验证纪律，Codex 更靠显式接口、线程状态和协作记录。**

---

### 10. 第 7 章 殊途同归，还是各表一枝（p34）

#### 10.1 先说"同归"的部分（p34）

> [!note] 五条共同承认
> 1. **prompt 不等于控制全部**
> 2. **工具必须受约束**
> 3. **长会话一定需要状态治理**
> 4. **本地规则必须进入系统**
> 5. **多代理必须有分工和验证**

- 两者都已越过**"只要模型更强，系统问题就会自动消失"的幼稚阶段**。
- **同归的终点**：**把 harness 当成真正的控制层，把模型当成这层控制之下最不稳定、但也最有生产力的部件。**

#### 10.2 再说"各表一枝"的部分（p34）

| Claude Code 的主轴 | Codex 的主轴 |
|---|---|
| 从 **query loop** 出发 | 从**模块边界和控制层显式化**出发 |
| 在**运行时**处理连续性 | 把 **instruction 做成 fragment** |
| 用 **compact、工具编排、中断和恢复**维持秩序 | 把**工具做成 schema** |
| 用**技能、hook、验证**把现场规则和团队制度接进来 | 把**执行边界做成 policy** |
| —— | 把**会话做成 thread / rollout / state** |
| —— | 把**本地规则与 hook 做成结构化资产和事件系统** |

> **前者像从机械经验里塑出来的系统，后者像从制度设计里塑出来的系统。差别不在目的，而在骨架。**

#### 10.3 如果非要给它们起一个更难听但更准确的名字（p35）

| 系统 | 政体比喻 | 含义 |
|---|---|---|
| **Claude Code** | **运行时共和制** | 很多权力集中在**主循环与现场调度**上，秩序通过**不断的现实协商**维持；**不是不讲制度，只是制度往往服务于会话现场** |
| [[Codex]] | **控制面立宪制** | 很多权力首先被写进**类型、片段、策略、线程和事件系统**；运行时仍要判断，但**那套判断更倾向于在明确框架下展开** |

> [!note] 作者的元结论
> **harness 从来不只是技术组件堆积，它也是一种权力分配方式。** 谁定义边界、谁解释状态、谁拥有最后的执行解释权——**这些事情最后都会体现在架构里。**

#### 10.4 对后来者的启发（p35）

**两类错误**

1. **误以为只要学一套功能表就够了** → 得先决定自己的**主要矛盾**：是**长会话里容易失控**，还是**规则来源太散、权限边界不清**？不同矛盾推向不同 harness 形态。
2. **试图把两者最顺眼的特性不加判断地拼在一起** → **工程上最危险的往往不是取舍，而在没有取舍**。既想要完全动态的运行时灵活性、又想要彻底显式的结构化控制面，**最后多半会得到两头都不彻底的系统**。

**更合理的做法**

- 更怕**现场失控** → 先把 **runtime heartbeat** 做扎实；
- 更怕**制度失真** → 先把 **instruction、tool、policy、state** 显式化；
- **等主矛盾稳住，再逐步补另一边。**

> [!warning] 第三类路线的两个长期症状
> 靠堆 **bootstrap 文件、角色设定、技能说明、工作区文本**进 prompt 的系统，短期常显得能跑，长期容易同时暴露：**token 烧得快** + **工作语义不够稳**。

#### 10.5 最终判断（p36）

- **是殊途同归**：最终承认的现实一致——**模型不可靠，harness 才是秩序来源**。
- **也是各表一枝**：实现这个现实的**政治经济学**不同——**Claude Code 更信运行时纪律，Codex 更信显式控制层**。
- 靠 prompt 堆叠维持上下文的系统**还停在中间地带**：已意识到模型会忘、会漂移，于是加 memory、skills、compact；但**若上下文治理仍主要依赖"先注入，再抢救"，就还没有真正决定把秩序放在哪一层**。
- **"真正的问题是，你的系统准备把不确定性关进哪一层笼子里。笼子的位置，决定了系统以后会演化成什么样。"**

---

### 11. 第 8 章 如果你要自己做：该向谁学，先学什么（p37）

> [!abstract] 章定位
> 工程系统不是耳机，不靠横评下单。有用的问题是：**自己做一套 harness 或重构现有 agent，先学谁的哪一部分**。Claude Code 与 Codex 给出的是**两种起手式，不是两份答案**。

#### 11.1 比较的最终用途是少走弯路（p37）

| 向谁学 | 提醒 |
|---|---|
| **Claude Code** | **别把运行时问题想得太文雅**——真正拖垮系统的是 query loop 里的**脏活**：工具结果收口、上下文膨胀、中断恢复、子代理清理、验证独立、失败熔断。**轻视它们就会得到一个看着聪明、用着费命的系统。** |
| [[Codex]] | **别把控制层做成一团心照不宣**——instruction 来源、tool schema、approval policy、thread state、hook event、skills 资产**越早显式化越好治理**；**指望运行时临场发挥代替制度的系统，最后都像口头约定搭起来的棚子。** |

#### 11.2 三种常见团队，三种起手方向（p37）

**第一种：已有 agent 原型，但长会话经常失控 → 先学 Claude Code**
症状：上下文越来越乱、工具调用链断裂、中断后状态说不清、子代理跑完没人收口、验证变成随口一说。
**该补的是主循环纪律，而不是更多配置项。先把 runtime heartbeat 做稳，再谈制度美学。**

**第二种：已有不少规则，但规则来源过散、权限边界不清 → 先学 Codex**
症状：本地规则四处散落、哪些约束进了 prompt 哪些进了工具没人说得清、审批逻辑混在代码里难以解释、多种扩展接进来后边界越来越模糊。
**先把 instruction、tool、policy、thread 这些概念定义清楚，再让 runtime 在里面工作。**

**第三种：还没成型系统，准备从零开始 → 最危险**
最容易同时羡慕两边的优点，然后把自己搞成**折中失败品**。稳妥路线：**先选一个主矛盾 → 先围绕主矛盾设计主骨架 → 另一边只补最低限度，不要一口气学全。**
- 第一阶段主要风险是**"模型会乱来"** → 先做 Claude Code 式 **runtime discipline**；
- 第一阶段主要风险是**"团队会失去秩序"** → 先做 Codex 式**显式控制层**。

**三类团队的分阶段清单（p38-39，原文 checklist）**

```markdown
# 类型一：原型已在，长会话失控（先学 Claude Code）
- [ ] Week 1: 明确主循环状态集 {messages, toolUseContext, compactTracking, turnCount}
- [ ] Week 1: 每个 tool_use 闭账或 synthetic 兜底；abort 路径落地
- [ ] Week 2: 上下文治理三件套：memory / collapse / autocompact 阈值表固化
- [ ] Week 2: 验证独立于实现（verifier ≠ implementer）
- [ ] Week 3: 子代理生命周期 SubagentStart/Stop 事件可观测
Gate: 连续 24h 会话无 token 熔断、无孤儿子代理、无 tool_result 泄漏

# 类型二：规则已多，来源散乱、边界不清（先学 Codex）
- [ ] Week 1: 所有 instruction 进入 fragment 化：marker、source、precedence 三要素
- [ ] Week 1: 工具 schema 化，additional_properties=false
- [ ] Week 2: approval policy 抽为 rule，deny/ask/allow 可单独评估
- [ ] Week 2: thread.id / rollout 建立，turn 级 {approvalPolicy, sandboxMode} 显式化
- [ ] Week 3: hook 事件拆 pre/post/session_start/stop，skill 资产 fingerprint 安装
Gate: 任何规则变更可通过 PR 直接 diff，无需运行时改代码

# 类型三：从零开始（选一个主矛盾再动手）
- [ ] Week 1: 声明主矛盾——"模型乱来" or "团队失序"
- [ ] Week 1: 定义最小权限模型（高危动作 deny/ask 清单）
- [ ] Week 2: 主矛盾侧骨架立起（loop 或 fragment+thread 二选一）
- [ ] Week 3: 另一侧只补最小必要（恢复路径 or 基本 hook）
- [ ] Week 4: 引入 1–2 个 skill/工具，验证闭环
Gate: 新成员能沿清单推进，不需要原作者口传
```

#### 11.3 什么该学 Claude Code，什么该学 Codex（p39）

| 优先学 Claude Code | 优先学 Codex |
|---|---|
| **query loop 的状态心智** | **instruction fragment 化** |
| **compact 与上下文治理** | **tool schema 化** |
| **工具编排与中断处理** | **approval/policy 的显式表达** |
| **子代理生命周期与验证独立** | **thread/rollout/state 的基础设施化** |
| **把失败路径当主路径设计** | **hook 事件和 skills 资产管理** |

> [!warning] 这不是折中
> 前提是你得知道自己在学什么。**学习的理由应该是那一块正好补你的短板，而不是因为别人已经做了。**

**三条路线一句话总结（p40，全书对上下文治理的最终判词）**

| 路线 | 把上下文当作 | 先想的问题 |
|---|---|---|
| **Claude Code** | **工作内存**来经营 | 什么该保住、什么该压缩 |
| [[Codex]] | **结构化单元**来治理 | 来源类型、作用域和状态承接 |
| **OpenClaw 这一类** | **prompt 容器**来扩容 | 还能再塞什么，超了再说 |

> [!note] 第三类的真实代价
> 不把上下文拆成**不同寿命、不同职责、不同入口成本**的单元，而是塞进 prompt、溢出时靠截断/compact/恢复链补锅。治理主轴仍是**"先注入，再抢救"**。
> **token 浪费只是第一层代价，更麻烦的是语义信号稀释**——模型看到了很多东西，却不一定更清楚下一步该抓哪一类工作语义。
> **它解决的是"装进去多少"，不是"继续工作真正需要保住什么"。**

#### 11.4 一个危险误区：把"显式"与"灵活"误认为天然对立（p40）

- 偷懒的对立法：一说显式控制层就觉得**太重太慢**；一说运行时灵活就觉得**可以先靠经验做，结构以后再说**。**都不高明。**
- **显式不必然僵硬，灵活也不必然混乱。** 真正的问题是：**你有没有清楚定义"哪些必须显式、哪些可以留给现场判断"。**
- Claude Code 的长处**不在排斥结构**，而在**知道哪些麻烦必须运行时正面处理**；Codex 的长处**不在排斥灵活**，而在**知道哪些边界不先讲清楚，后面任何灵活都会变成争议**。
- **好的第三种 harness 不折中平均，而明确区分：哪些规则必须先写死、哪些判断留给运行时、哪些状态必须持久化、哪些经验只在会话内暂存。**

#### 11.5 给后来者的一组顺序建议（p40）

从零开始做一套 harness，推荐顺序：

1. **高风险动作和最小权限模型**
2. **主循环或线程生命周期**
3. **上下文治理与恢复路径**
4. **技能、本地规则与 hook**
5. **多代理、平台化和复杂生态**

> [!note] 排序原则（金句）
> **"顺序不性感，但大致符合事故发生的顺序。工程里的设计顺序，应该按事故出现的先后排，而不是按演示时的好看程度排。"**

#### 11.6 本章结论（p40-41）

> **学 Claude Code，主要是学如何让系统在现场稳定运行；学 Codex，主要是学如何让系统在组织里长久维持秩序。**
> **谁只学前者，容易变成经验过强、制度不足；谁只学后者，容易变成制度漂亮、现场发虚。**
> 真正值得做的，是**根据自己的主矛盾决定先长哪根骨头，而不是选边站。**

---

## 三、附录

### 12. 附录 A 源码地图：这套比较主要依据哪些文件（p42）

> [!note] 附录边界（p42）
> 只说明各章判断**基于哪些文件**。它**不是源码转载目录**，也不意味着会提供相关源代码副本：
> ① 仅做必要的**工程性引用和模块定位**；② **不附带** Claude Code 或 Codex 的实现正文；③ **不做大段源码转录**。

#### 12.1 Claude Code 侧主要依据（p42）

| 类别 | 文件 |
|---|---|
| **总体控制面与 prompt** | `src/constants/prompts.ts`、`src/utils/systemPrompt.ts`、`src/utils/claudemd.ts`、`src/memdir/memdir.ts` |
| **运行时循环与恢复** | `src/query.ts`、`src/QueryEngine.ts`、`src/services/compact/autoCompact.ts`、`src/services/compact/compact.ts` |
| **工具与权限** | `src/services/tools/toolOrchestration.ts`、`src/services/tools/toolExecution.ts`、`src/services/tools/StreamingToolExecutor.ts`、`src/hooks/useCanUseTool.tsx`、`src/tools/BashTool/prompt.ts`、`src/tools/BashTool/bashPermissions.ts` |
| **多代理、skills、hooks** | `src/utils/forkedAgent.ts`、`src/coordinator/coordinatorMode.ts`、`src/tasks/LocalAgentTask/LocalAgentTask.tsx`、`src/tools/SkillTool/SkillTool.ts`、`src/tools/SkillTool/prompt.ts`、`src/utils/hooks/hooksConfigManager.ts` |

#### 12.2 Codex 侧主要依据（p43）

| 类别 | 文件 |
|---|---|
| **核心模块骨架** | `core/src/lib.rs`、`tools/src/lib.rs`、`skills/src/lib.rs`、`hooks/src/lib.rs` |
| **instruction fragment 与用户注入** | `instructions/src/lib.rs`、`instructions/src/fragment.rs`、`instructions/src/user_instructions.rs`、`docs/agents_md.md` |
| **工具、审批与执行策略** | `tools/src/local_tool.rs`、`tools/src/agent_tool.rs`、`execpolicy/src/lib.rs`、`docs/execpolicy.md`、`docs/sandbox.md` |
| **线程与状态** | `sdk/typescript/src/thread.ts`、`core/src/lib.rs`、`core/src/thread_manager.rs`、`core/src/rollout.rs`、`core/src/state_db_bridge.rs`、`core/src/message_history.rs` |
| **hook 事件引擎** | `hooks/src/engine/mod.rs` |

#### 12.3 各章对照（p44）

| 章 | Claude Code 侧依据 | Codex 侧依据 |
|---|---|---|
| 第 1 章 | `query.ts`、`toolOrchestration.ts` | `core/src/lib.rs` |
| 第 2 章 | prompt assembly 与 CLAUDE.md | `fragment.rs`、`user_instructions.rs` |
| 第 3 章 | query loop / QueryEngine | `thread.ts`、`thread_manager`、`rollout`、`state_db_bridge` 暴露模块 |
| 第 4 章 | 工具编排、Bash 限制、权限语义 | `tools/src/lib.rs`、`local_tool.rs`、`execpolicy/src/lib.rs` |
| 第 5 章 | skill / hook / memory 体系 | skills 体系、hooks engine |
| 第 6 章 | forked agent / verification 纪律 | agent tool 集合、thread / rollout / state |
| 第 7 章 | **综合前述所有文件形成总判断** | 同左 |

### 13. 附录 B 检查清单：如何判断你的 Harness 更像 Claude Code、Codex，还是半成品（p46）

> [!abstract] 附录主旨
> **比较如果不能落成检查清单，最后很容易只剩一些表述完整却难落地的判断。** 下面这份附录就是前面几章压成的**团队可直接讨论的清单**。

#### 13.1 控制面清单（invariants，p46）

```
assert every instruction has {source, type, precedence}    # fragment 可识别
assert prompt 中 control-plane 与 output-style 明确区分     # 文风不等于秩序
assert 本地规则的作用域（CLAUDE.md / AGENTS.md）显式标注
assert team 规则变更可通过 diff 追踪                        # 非口头约定
```
**答不清这些，说明控制面还停留在"能用就行"。**

#### 13.2 连续性清单（invariants，p46）

```
assert 连续性主权 ∈ {main loop, thread+rollout+state}      # 明确归属
assert 中断 ⇒ tool_result 同步闭账（synthetic 兜底也算）
assert 长会话有 compact / truncation / recovery 三件套
assert thread.id / 会话索引 / 状态落地为系统一等概念
```
**长会话若主要靠模型自己"记得住"，基本不必再看。**

#### 13.3 工具与审批清单（invariants，p47）

```
assert tool = schema 化接口，additional_properties=false
assert approval policy 可独立评估（不混在代码 if/else 里）
assert 危险工具（Bash 等）有专门治理                       # 非一视同仁
assert {workdir, network, sandbox, approval} 可显式表达
```
**系统只能回答"我们也有权限控制"，基本等于没设计权限。**

#### 13.4 本地治理清单（invariants，p47）

```
assert 本地规则可按 {目录, 团队, 任务类型} 分层
assert skill 视为可复用制度切片，非长 prompt               # 有版本/来源
assert hook 挂在明确生命周期事件（pre/post/session_start/stop）
assert {skill, rule, hook} 具备 {version, source, trigger boundary}
```

#### 13.5 多代理与验证清单（invariants，p47）

```
assert 多代理的第一目的是职责分离，并行是附带             # 否则是把混乱并行化
assert 存在独立 verifier（verifier ≠ implementer）
assert 委派为显式工具或显式状态事件，非 runtime 魔法
assert 子代理 {failure, timeout, cancel} ⇒ 明确 cleanup owner
```

#### 13.6 你更像哪一类系统（p47）

| 更像 **Claude Code** | 更像 [[Codex]] | 更像**半成品** |
|---|---|---|
| 最重视 query loop、工具编排、中断、compact 与恢复 | 最重视 instruction fragment、tool schema、approval policy、thread/rollout/state | **两边的名词都说得出来，但谁负责秩序说不清** |
| 擅长让规则快速进入现场会话 | 擅长把本地规则做成结构化资产 | **有很多能力入口，但没有清楚的恢复路径** |
| 更关心 agent 如何在复杂任务里持续运行 | 更关心 agent 如何在组织里被长期治理 | **有很多规则文本，但没有作用域和优先级** |
| —— | —— | **有多代理，但没有责任分离和收尾机制** |

#### 13.7 最后六问（p48）

时间不够时只问这六句：

1. **谁拥有最终控制权，模型还是 harness？**
2. **连续性主要住在 loop 里，还是住在线程和状态里？**
3. **工具动手前，谁来拦最后一道？**
4. **本地规则怎么进入系统，怎么分层？**
5. **验证由谁负责，如何独立？**
6. **出事以后，团队靠什么追溯？**

**这六句问下来，系统大概属于哪一派，通常也就露出来了。**

#### 13.8 阈值与顺序速查（thresholds & orderings，p48-49）

| 名称 | 值 | 作用 | 源引用 |
|---|---|---|---|
| `MAX_ENTRYPOINT_LINES` | **200** | 入口文件行数上限 | 书一 ch5 / `memdir/memdir.ts` |
| `MAX_SECTION_LENGTH` | **2_000** | session memory 单节上限 | `SessionMemory/prompts.ts` |
| `MAX_TOTAL_SESSION_MEMORY_TOKENS` | **12_000** | 会话记忆总预算 | `SessionMemory/prompts.ts` |
| `AUTOCOMPACT_BUFFER_TOKENS` | **13_000** | autocompact 警戒缓冲 | `compact/autoCompact.ts` |
| `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` | **3** | 熔断阈值 | `compact/autoCompact.ts` |
| `yield_time_ms` | per-tool | 单次 exec 阻塞毫秒上限 | `local_tool.rs` |
| `wait_agent.timeout` | min/default/max | 子代理等待窗口 | `agent_tool.rs` |
| Bash 子命令数 cap | implicit | 复合子命令上限 | `bashPermissions.ts` |

> [!warning] 语料排版瑕疵（如实标注）
> 原表第二行在抓取件中呈现为 `MAX_SECTION_LENGTH2_000`（**名称与数值粘连**），按上下文应为 **`MAX_SECTION_LENGTH` = 2_000**；此处按含义拆分呈现，**数值照录不改**。
> `"书一 ch5"` 指的是本系列**第一本书（Claude Code 单体解剖）第 5 章**，本册未展开。

**事件顺序速查（p49）**

```
· session_start → user_prompt_submit → pre_tool_use → tool exec → post_tool_use → stop
· spawn_agent → send_input* → wait_agent → close_agent（cascade 关闭后代）
· PTL → collapse → reactive compact → 若仍 PTL 则 surface 错误（不再循环）
```

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. 封面给 Claude Code 与 Codex 各配的三句话是什么？扉页题词是什么？
> 2. 作者的三个判断前提是什么？"功能对照表当思想史"为什么几乎什么也没说？
> 3. 序言给出的总判断（共同点 / 不同点）分别怎么说？
> 4. 第一本书的九个结构判断是哪九条？
> 5. 五条比较轴（控制面/连续性/工具权限/本地治理/多代理验证）两侧各是什么取向？
> 6. "第三类路线"（prompt 堆叠）的两个长期症状是什么？
> 7. Claude Code 的六个"值班表"关键词是什么？Codex 的 `core/src/lib.rs` 拆出哪些模块？
> 8. 两者对同一个问题的"起笔位置"分别怎么表述？runtime heartbeat vs typed substrate 指什么？
> 9. 先强调运行时连续性的团队关注哪五件事？先强调显式控制面的团队关注哪五件事？"混着用"的后果是什么？
> 10. Claude Code 的 system prompt 装配顺序是什么？代价是什么？
> 11. Codex 的四个 marker 常量与两个方法是什么？`UserInstructions` / `SkillInstructions` 各带什么元信息？
> 12. 控制面的五条 invariants 分别是什么？CLAUDE.md 与 AGENTS.md 的比喻各是什么？`child_agents_md` 的行为是什么？
> 13. 第 2 章的"现场编导 vs 制度秘书"分别指谁？选择依据是什么？
> 14. 为什么"把代理系统当多轮聊天"是个错误类比？连续性的五个难题是什么？
> 15. Claude Code 把哪些状态压进 loop？Codex 的 `Thread` 在 SDK 里有哪些能力？`runStreamedInternal()` 的三步是什么？
> 16. 连续性主权的 7 条 invariants 是什么？
> 17. 中断与 pending tool_use 故障矩阵中，五种情形下两侧各怎么做？
> 18. "现场救火队 vs 带档案系统的调度中心"各自擅长什么？`core/src/lib.rs` 导出了哪四个连续性器官？
> 19. 第 4 章：`exec_command` 的 8 个字段是什么？`execpolicy` crate 的五个概念是什么？两个 blocking_append helper 叫什么？
> 20. 审批决策树的五个分支是什么？四个阈值参数及其来源文件是什么？
> 21. 为什么"沙箱、审批、权限"是产品定义问题？
> 22. Codex 的 5 个 hook 事件与 handler 的 6 个字段是什么？`preview_*` / `run_*` 两条路径与 Windows 行为是什么？
> 23. hook 事件顺序的 7 条 invariants 是什么？skill fingerprint 的更新规则是什么？
> 24. 第 5 章"各省自印教材"比喻说的是哪种路线的什么风险？
> 25. Codex 委派四件套（`spawn_agent`/`send_input`/`wait_agent`/`close_agent`）各自的协议字段是什么？
> 26. 孤儿与超时故障矩阵中，六种情形的下一步与阈值是什么？"不允许悬挂句柄"对应哪一行？
> 27. 为什么"持久状态"能防止验证沦为礼仪？两侧各补什么问题？
> 28. 第 7 章"同归"的五条共同承认是什么？"运行时共和制 vs 控制面立宪制"各指谁？
> 29. 后来者的两类错误与三条更合理的做法是什么？
> 30. 三类团队各自的症状、起手方向与 Gate 条件是什么？
> 31. "什么该学 Claude Code / 什么该学 Codex"各五条是什么？
> 32. 三条路线（Claude Code / Codex / OpenClaw 类）对上下文的比喻各是什么？第三类的真实代价是什么？
> 33. 第 8 章给从零开始的五步顺序是什么？排序原则那句金句怎么说的？
> 34. 附录 B 的四组 invariants（控制面/连续性/工具审批/本地治理/多代理）各几条，分别是什么？
> 35. "最后六问"是哪六问？
> 36. 五个硬阈值（200 / 2_000 / 12_000 / 13_000 / 3）各是什么含义、来自哪个文件？
> 37. 三组事件顺序速查分别是什么？

## 相关笔记

- [[Agent Harness|Harness]]
- [[Claude Code]]
- [[Codex]]
- **控制面**
- **query loop**
- [[上下文压缩]]
- **工具编排**
- **沙箱**
- **审批策略**
- [[MCP]]
- [[Subagent]]
- **Hook**
- [[Skills]]
- **状态持久化**
- **rollout**
- **thread**
- [[AGENTS.md]]
- [[CLAUDE.md]]
- [[提示工程]]
- **验证**
