---
title: Harness Engineering：Claude Code 设计指南
source: "Harness Engineering Claude Code设计指南.pdf"
author: "@wquguru"
tags:
  - AI
  - Agent
  - Claude Code
  - Harness Engineering
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 98
status: 精读完成
rating: 核心必复习
source_chars: 68087
---

# Harness Engineering：Claude Code 设计指南

> [!abstract] 全书主线
> 模型是 agent 里**最会说话、也最不稳定的那个部件**。本书不讨论"模型会不会写代码"，而讨论：一个会写代码的模型被放进终端、仓库、团队流程以后，**怎样才不会把系统带偏**。
> 核心立场一句话：**Prompt 决定它怎么说话，Harness 决定它怎么做事。**
> Harness = 一组**持续生效的控制结构**，用来约束模型在工程环境中的行为边界。没有约束的能力只会**扩大事故半径**。

> [!tip] 复习建议
> 本书的证据形式高度统一：**源码位置 → 骨架伪代码 → 不变式（invariants）→ 失败矩阵 → 阈值表 → 章末原则**。
> 复习时按"**源码 → 结构 → 参数 → 原则**"四层回忆：先背下 7 组具体阈值数字，再背 6 个骨架伪代码，最后背第 9 章十条原则。
> 若只看一处，直接看 `第 9 章` 十条原则 + `附录 A` 检查清单。

> [!warning] 阅读前提（作者明示的三个"重点不在"）
> 1. 重点**不在**模型能力，而在 harness 如何组织约束与执行
> 2. 重点**不在**函数逐条解释，而在运行时结构**为什么必须呈现为这种形态**
> 3. 重点**不在**个人技巧，而在这些结构怎样变成**团队可复用的制度**

> [!note] 版权边界
> 原书**不附带 Claude Code 源代码**，也不长篇逐段转录源码，只做结构引用、模块定位与工程分析。因此本书出现的行号（如 `src/query.ts:219`）是**分析锚点**，不可据此复现实现。

---

## 正文

### 导读（p9）

> [!abstract] 核心考点
> Claude Code 如何把**不稳定模型**收束进**可持续运行的工程秩序**，让 7 个子系统组织成一套完整骨架。

| 骨架组成 | 对应章节 | 解决的问题 |
|---|---|---|
| 控制面（control plane） | 第 2 章 | 谁定义行为边界 |
| 主循环（query loop） | 第 3 章 | 谁维持跨轮执行 |
| 工具权限 | 第 4 章 | 谁授权动作 |
| 上下文治理 | 第 5 章 | 谁管理预算 |
| 恢复路径 | 第 6 章 | 出错后如何继续 |
| 多代理验证 | 第 7 章 | 谁复核结果 |
| 团队制度 | 第 8 章 | 如何规模化复用 |

**建议阅读顺序**（作者给出，13 步）：序言 → 第 1 章 → 第 2 章 → 第 3 章 → 第 4 章 → 第 5 章 → 第 6 章 → 第 7 章 → 第 8 章 → 第 9 章 → 附录 A → 附录 B → 附录 C。

> [!tip] 只想看总判断 → 直接跳第 9 章。

---

### 序言 Harness、终端与工程约束（p10）

> [!abstract] 本章主线
> 从"只会输出文本的模型"到"能执行命令的模型"，错误代价从**理解成本**升级为**执行结果**。

#### 序言.1 风险性质的跃迁（p10）

| 维度 | 纯文本模型 | 带工具的 agent |
|---|---|---|
| 出错后果 | 主要是理解成本 | **执行结果**（目录变化、进程中断、配置损坏、历史难追踪） |
| 核心问题 | 回答得够不够好 | 系统是否提供**足够约束** |
| 出错载体 | 一句话 | 文件系统 / 进程 / Git 历史 |

> [!note] 关键定义
> [[Agent Harness|Harness]] = 一组持续生效的控制结构，约束模型在工程环境中的行为边界。
> 对 AI coding agent 而言：**没有约束的能力只会扩大事故半径**。

#### 序言.2 为什么不写"源码注释汇编"（p10）

只沿目录逐个解释源码，能说明**函数做了什么**，却回答不了**系统为什么必须呈现为现在这种结构**。
只知道有 `queryLoop()`、`compactConversation()`、`runTools()` 不够；真正的问题是：

> 为什么一个"会写代码"的系统，最终需要 **prompt 分层、权限判定、状态机、compact、恢复分支、subagent 生命周期、verification 阶段、团队制度** 这些结构？

答案：**因为模型本身并不稳定**。

#### 序言.3 Claude Code 的五项工程克制（p10–p11）

| 不做的假定 | 因此引入的结构 |
|---|---|
| 不假定模型会持续正确 | `query loop` 管理状态 |
| 不假定工具调用天然安全 | 权限 + 调度约束工具 |
| 不假定上下文越多越好 | `memory` / `CLAUDE.md` / `compact` / `session memory` |
| 不把错误视为偶发事件 | 为 prompt too long、max output tokens、中断、hook 回环设计恢复路径 |
| 不把多代理等同于更强能力 | 把 `synthesis` 与 `verification` 单独拆开，**避免系统自我背书** |

> [!warning] 反直觉结论（全书最重要的判断之一）
> **模型只是 agent 里最会说话、也最不稳定的那个部件。**
> 过度追求"像人一样自然"的代理体验，常见结果是：系统具备了**类似人的失误模式**，却**没有承担后果的能力**。

#### 序言.4 六条可迁移的工程原则（p11）

```text
错误路径要按主路径设计
验证必须进入完成定义
权限是系统器官，而不是附属功能
上下文是资源，不是垃圾桶
多代理要靠角色分离，不靠人海战术
团队制度比个人技巧重要
```

> [!note] 本书不做什么
> 不讨论**如何用模型包装出一个"像工程师"的幻觉**，而讨论：在模型**并不具备工程师稳定性**的前提下，仍然构造出一个**可运行的工程系统**。
> 不显眼的部分（回滚、审批、权限、验证、compact、清理孤儿进程）才决定系统能否长期稳定运行。

> [!info] 版本信息
> 作者 `@wquguru`，日期 `2026.04.01`（文中自注"Claude Code 源码泄漏的愚人节"）；
> 在线版：`harness-books.agentway.dev/book1-claude-code`；
> 封面标注 `agentway.dev`，`2026-04-01 ‧ rev fbf2b4`。

---

### 第 1 章 为什么需要 Harness Engineering（p13）

> [!abstract] 本章主线
> 五层 Harness 逐层加码，最终收敛到第一条原则：**代理系统的关键能力是约束执行**。
> 一句话：**Harness Engineering 就是把一个不稳定的核心部件约束成可管理系统的那一套制度化控制平面。要处理的现实只有一条：模型并不天然值得信任。**

#### 1.1 问题在于让模型别乱来（p13）

「一个会说话的概率分布」一旦能接触 `shell`、`Git`、网络和本地文件，问题就从「回答得不够好」变成「执行造成实际破坏」。

> [!warning] 易错点
> 把 Harness Engineering 理解成 prompt engineering 的附属品 —— 错。
> 前者关心**状态机**，后者关心**措辞**。措辞当然重要，但**状态机决定系统行为最终由谁负责**。

#### 1.2 第一层 Harness：受约束的会话系统（p13）

`system prompt` 不是一段话，而是**分段拼装**的多段控制文本：

| 源码位置 | 内容 |
|---|---|
| `src/constants/prompts.ts:175` | 身份 + 总任务（"交互式代理，用可用工具帮助用户完成软件工程任务"），内嵌安全约束（如不要乱猜 URL） |
| `src/constants/prompts.ts:186` | 系统级说明：工具、权限、系统提醒、上下文压缩 |
| `src/constants/prompts.ts:199` | 工程性指令：不要越权改动、不要把验证说成已完成、不要为省事发明抽象 |
| `src/constants/prompts.ts:444` `getSystemPrompt()` | 静态部分与动态部分**明确拆开**；`memory`、`language`、`output style`、`MCP instructions`、`scratchpad` 按段注入 |
| `src/utils/systemPrompt.ts:28` | 默认 / 自定义 / agent / append prompt 组织成**优先级规则** |

> [!note] 控制平面的三条硬约束（invariants）
> ```
> assert prompt.layers ⊇ {default, project, custom, agent, append}   # 身份 ≠ 运行
> assert ∀tool_call t: scheduler.decides_concurrency(t) before exec(t) # 工具受调度
> assert on recoverable_error: route ∈ {recover, terminate_clean}      # 错误进主路
> ```
> 三条中任意一条被越过，后面 query loop、工具、上下文、恢复机制都会立刻显得可疑。

#### 1.3 第二层 Harness：代理依赖持续循环（p14）

核心不在某个 API 调用，而在 `src/query.ts:219` 的 `query()` 与 `src/query.ts:241` 的 `queryLoop()`。

`src/query.ts:268` 把以下内容放进**同一个跨迭代状态**：
`messages`、`toolUseContext`、`autoCompactTracking`、`maxOutputTokensRecoveryCount`、`hasAttemptedReactiveCompact`、`pendingToolUseSummary`、`turnCount`、`transition`。

`src/query.ts:365` 往后，每轮调用前处理：消息裁剪、`tool result budget`、`history snip`、`microcompact`、`context collapse`、`autocompact`。

> [!note] Harness 思维的四个自检问句
> - 有没有**预算**概念
> - 有没有**恢复**概念
> - 有没有上下文膨胀后的**自救机制**
> - 有没有工具调用失败后**继续推进任务**的能力
>
> 缺这些结构，所谓智能体只是一个**不稳定的执行者**。

#### 1.4 第三层 Harness：工具调用必须服从调度（p15）

| 步骤 | 源码位置 | 行为 |
|---|---|---|
| 分组 | `toolOrchestration.ts:19` `runTools()` → `partitionToolCalls()` | 先按并发安全性分批 |
| 判定 | `toolOrchestration.ts:91` | 读工具 `inputSchema`，调 `isConcurrencySafe()` |
| 并发回放 | `toolOrchestration.ts:31–63` | `contextModifier` **先缓存，再按原始 block 顺序回放** |

> [!warning] 关键结论
> 即便执行是**并发**的，语义上的**上下文演化仍然保持确定顺序**。
> 并发可以提高吞吐，**但不能破坏因果秩序**。成熟系统不迷信并发 —— 把并发当成**需要证明自身无害的例外**，而不是默认自由。

#### 1.5 第四层 Harness：最危险的工具，必须配最细的规矩（p15）

Bash 是**风险放大器**：几乎不受领域边界约束，可直接接触文件、进程、网络、Git，还带重定向、管道等复杂 shell 语义。

`src/tools/BashTool/prompt.ts:42` 往后围绕 git 与 PR 的操作规约（原文列举）：

```text
不要乱改 git config
不要跳过 hooks
不要随手 git add .
不要在 pre-commit 失败后用 --amend 把上一条提交也搭进去
不要在没有明确要求时提交
更不要默认 push
```

> [!note] 原则
> **把高风险能力包装成高约束能力。能力越强，控制越细。**
> 外部世界不会因为模型语气坚定，就自动原谅一次错误执行。

#### 1.6 第五层 Harness：错误属于主路径的一部分（p16）

代理系统的失败**不是偶发性的，是一种稳定存在**。会遇到的常态：超 token、`prompt too long`、撞上 `max_output_tokens`、工具拒绝、用户打断、hook 阻塞、API 重试。

| 设计逻辑 | 普通助手 | Harness |
|---|---|---|
| 顺序 | 先回答，错了再道歉 | **先约束，再执行**；出错走恢复路径 |
| 失败处理 | 最后用几个 catch 打发 | 在 `query.ts:453`（autocompact）、`:592`（上下文上限与阻断）结构性处理 |

> [!warning] 成熟度的判据
> **一个会道歉的系统，不一定成熟。**
> 一个知道**何时不该开始、何时该重试、何时该中止、何时该准确汇报失败**的系统，才更接近成熟。

#### 1.7 从源码里可以提炼出的第一个原则（p16）

> [!note] 第一原则
> **代理系统的关键能力是约束执行。**

| 源码 | 说明的道理 |
|---|---|
| `constants/prompts.ts` | prompt 是控制平面的一部分，不是人格装饰 |
| `utils/systemPrompt.ts` | 系统行为必须有清楚的分层优先级 |
| `query.ts` | 代理运行依赖持续的循环状态，不是单次问答 |
| `services/tools/toolOrchestration.ts` | 工具调用必须服从调度纪律 |
| `tools/BashTool/prompt.ts` | 高风险工具必须伴随高密度约束 |

六条被忽视的工程常识：模型会犯错 / 工具会扩大错误后果 / 上下文会膨胀 / 状态会污染下一轮 / 用户会打断你 / 失败会反复出现。

> **系统不能靠"聪明"维持秩序，只能靠结构维持秩序。**

---

### 第 2 章 Prompt 不是人格，Prompt 是控制平面（p18）

> [!abstract] 本章主线
> 人设解决"它**像什么**"，控制平面解决"它**能做什么、什么时候做、做错了怎么办、谁来兜底**"。两者不在同一层。
> 章末原则：**Prompt 的价值，在于它是否被纳入一套清楚的控制结构。**

#### 2.1 把 prompt 当成人设，是一种常见误会（p18）

> 对聊天系统这种理解够用，对要读文件、调工具、动 shell、跨轮执行的代理系统**明显不够**。
> Claude Code 的 system prompt 是**一组分层拼装的行为区块**，更接近一套**运行时协议**，而不是一篇人物小传。

#### 2.2 从源码看，prompt 从一开始就是分层的（p18）

`src/constants/prompts.ts:444` 的 `getSystemPrompt()` 返回的是**由多个 section 组成的数组**，而不是一段完整字符串。

| 层次 | 起始位置 | 内容 |
|---|---|---|
| 身份与总任务 | `:175` | 交互式代理 + 安全约束（不要乱猜 URL） |
| 系统级规则 | `:186` | 用户能看见哪些文本 / 工具调用可能触发权限审批 / 用户拒绝后不能机械重试 / tool result 与 user message 里可能混入 system-reminder / 上下文会被自动压缩 |
| 工程性指令 | `:199` | 不要随意增加需求、不要越权优化、不要为显得完整而隐瞒验证失败、不要无必要制造抽象 |

> [!note] 判断语气的方法
> 这些文字不关心模型"像不像一个聪明助手"，而关心它**是否是一个守规矩的执行体** —— 这就是**控制平面的语气**，核心任务是**定义边界**。
> "会自动顺手优化一切"的模型：产品角度很热情，**工程角度相当危险**。

#### 2.3 Prompt 的真正价值，不在文字本身，而在优先级（p19）

`src/utils/systemPrompt.ts:28` 的 `buildEffectiveSystemPrompt()` 把来源排成一条链：

```text
1. override system prompt
2. coordinator system prompt
3. agent system prompt
4. custom system prompt
5. default system prompt
最后统一拼接 appendSystemPrompt
```

`src/utils/systemPrompt.ts:99` 往后：**proactive mode 特例** —— 若 agent prompt 与 proactive mode 同时存在，agent prompt **不再替换**默认 prompt，而是**附加在其后**。

> [!note] 骨架：prompt 装配的优先级链
> ```
> // skeleton: buildEffectiveSystemPrompt() (src/utils/systemPrompt.ts:28)
> sources = [override, coordinator, agent, custom, default]
> base = first_present(sources)          // 高优先级源会整段替换默认
> if proactive_mode and agent:
>     base = default + agent             // 特例：叠加而非替换
> return base + appendSystemPrompt       // append 永远在最后一层
>
> assert exists unique base in sources   # 基线必须唯一
> assert precedence(override) > precedence(default)  # 顺序硬编码，不靠"后写为准"
> assert appendSystemPrompt never replaces base      # 追加只能附加
> ```
> 三条不变式任一被破坏，prompt 就退化成**一块谁后写谁说了算的涂鸦板**。

> [!warning] 易错点
> 通用制度**可以叠加**岗位说明书，但**不能被岗位说明书直接冲掉**。

#### 2.4 Prompt 不是静态文案，它还连接着记忆系统（p20）

| 源码位置 | 作用 |
|---|---|
| `src/utils/claudemd.ts:1153` `getClaudeMds()` | 把 project instructions、local instructions、team memory、auto memory 整理成统一格式拼接进 prompt；**连每种内容的来源说明都写得很细**（项目级指令 / 用户私有项目指令 / 共享 team memory / 跨会话持久化 auto memory） |
| `src/memdir/memdir.ts:187` `buildMemoryLines()` | 把"**如何保存记忆**"本身变成 prompt 的一部分 |

`buildMemoryLines()` 明确告诉模型：
1. memory 是**文件化持久系统**
2. `MEMORY.md` 是**索引，不是正文**
3. 如何写 frontmatter
4. 哪些信息**不该**保存
5. plan 和 task **不该被误用成 memory**

> [!note] 层级跃迁
> prompt 的职责从「约束当前行为」扩展到「**约束未来知识的沉淀方式**」。
> 一旦走到这一步，prompt 就不可能只是语气问题，而必然进入**制度问题**。

#### 2.5 真正的控制平面，还要考虑缓存与计算成本（p21）

`src/constants/systemPromptSections.ts:16` 往后把 prompt section 分成两类：

| 类型 | 说明 |
|---|---|
| 可缓存的 `systemPromptSection` | 会话中相对稳定 |
| 会打破缓存的 `DANGEROUS_uncachedSystemPromptSection` | 逐轮变化 |

- `resolveSystemPromptSections()` 优先从缓存取已计算内容，只在必要时重算
- `clearSystemPromptSections()` 在 `/clear` 或 `/compact` 之后清空状态
- `src/constants/prompts.ts:560` 往后：`getSystemPrompt()` 用 **boundary** 显式分开静态与动态部分

> [!warning] 反直觉
> **文案追求完整表达，控制平面追求可治理、可复用、可预测的行为成本。**
> 一个系统只要开始关心"哪部分 prompt 会导致缓存失效"，它就已经不再把 prompt 当作文案创作。

#### 2.6 用户可以覆盖 prompt，但不能跳过这套结构（p21）

`src/main.tsx:1342` 往后支持的 CLI 选项：

```text
--system-prompt
--system-prompt-file
--append-system-prompt
--append-system-prompt-file
```

> [!note] 关键取舍
> 系统允许覆盖和追加，却仍坚持用统一的 `buildEffectiveSystemPrompt()` 做最终装配。
> **允许自定义，但不放弃秩序。用户可以改内容，系统仍然保留结构。**
> 没有结构的可定制，最后会退化成另一种随意 —— 像**临时口头通知**。

#### 2.7 为什么说 prompt 在这里更像宪法，而不是台词（p22）

> 台词是给角色在场上说的；宪法是规定**权力边界、责任关系和例外情况如何处理**。

Claude Code 的 prompt 满足五个结构条件：
1. 它**分层**，而不是一块写到底
2. 它有**优先级**，而不是谁后写谁说了算
3. 它与 memory、CLAUDE.md、agent instructions、MCP instructions 一起组成**完整控制平面**
4. 它有**缓存和动态 section 机制**
5. 它和 **runtime 紧密耦合**，不是游离于系统之外的装饰物

> [!question] 自测
> "写一个好 prompt"单独拿出来为什么价值有限？
> → 因为更重要的问题是：prompt 在**系统里处于什么位置**，与哪些模块配合，是否参与权限、状态、上下文和长期记忆的治理。不回答这些，所谓好 prompt 往往只在某个顺利场景里暂时成立。

#### 2.8 从源码里可以提炼出的第二个原则（p22）

> [!note] 第二原则
> **Prompt 的价值，在于它是否被纳入一套清楚的控制结构。**

| 源码 | 贡献 |
|---|---|
| `constants/prompts.ts` | 分段控制结构，而非统一宣言 |
| `utils/systemPrompt.ts` | 明确来源优先级 |
| `utils/claudemd.ts` | 项目级与长期记忆纳入上下文装配 |
| `memdir/memdir.ts` | 用 prompt 规定长期记忆保存规则 |
| `constants/systemPromptSections.ts` | prompt 变成**可缓存、可失效、可按段重算**的运行时对象 |

> **prompt 规定边界，循环决定命运。**

---

### 第 3 章 Query Loop：代理系统的心跳（p24）

> [!abstract] 本章主线
> `src/query.ts:219` 的 `query()` 只是壳，真正重要的是 `src/query.ts:241` 的 `queryLoop()`。
> 关键名词是 **lifecycle**：一个系统能否被称为 agent，不在于它会不会说，而在于**它几轮之后还知不知道自己在做什么**。
> 章末原则：**代理系统的核心能力，是维持可恢复的执行循环。**

#### 3.1 一个代理系统是否成熟，先看它有没有循环（p24）

> [!warning] 最常见的错误
> 把会写代码的模型当**加强版问答接口**。一旦开始调用工具、跨轮执行、处理中断、保存状态、压缩上下文，"一问一答"就失效。

`queryLoop()` 的顺序：先处理**前置治理** → 进入**流式阶段** → 模型返回后再决定进入工具执行 / 恢复 / 压缩 / 继续下一轮 / 终止。

#### 3.2 状态属于主业务（p24）

`src/query.ts:203–217` 定义 query loop 的可变状态：

| 状态字段 | 用途 |
|---|---|
| `messages` | 消息账本 |
| `toolUseContext` | 工具上下文 |
| `autoCompactTracking` | 压缩追踪 |
| `maxOutputTokensRecoveryCount` | 截断恢复计数 |
| `hasAttemptedReactiveCompact` | 是否已试过响应式压缩 |
| `pendingToolUseSummary` | 待处理工具摘要 |
| `stopHookActive` | stop hook 是否激活 |
| `turnCount` | 轮次计数 |
| `transition` | 状态转移 |

`src/query.ts:268`：这些状态在每次 query loop 启动时**整体装配成一个 State 对象**，并在各 continue 分支里**整体更新**。

> [!note] 骨架：queryLoop()
> ```
> // skeleton: queryLoop() (src/query.ts:203–1305)
> state = { messages, toolUseContext, autoCompactTracking,
>           maxOutputTokensRecoveryCount, hasAttemptedReactiveCompact,
>           pendingToolUseSummary, stopHookActive, turnCount, transition }
> while not done(state):
>     govern_input(state)                    // prefetch / snip / microcompact / collapse
>     events = stream_model(state)
>     for e in events:
>         if e.is(tool_use): schedule(e, state.toolUseContext)
>         if e.is(api_error): return surface(e)
>         if interrupted:
>             drain_tools_with_synthetic_results(state); break
>     state = advance(state, recover_if_needed(state))
>
> assert state.turnCount_{t+1} >= state.turnCount_t      # 状态单调
> assert every emitted tool_use has a matching tool_result  # 账本闭环
> assert hasAttemptedReactiveCompact ⇒ no further compact   # 防自回环
> ```

> [!warning] 设计态度
> 不是把恢复、压缩、预算、hook、turn 计数散落在局部变量里，而是承认它们共同构成"**本轮结束后下一轮如何继续**"的基础。
> 脚本只关心这一步有没有跑完；代理系统还要关心：**这一步失败之后，下一步能不能继续承接前面留下的状态。**

> [!info] 建议复习原书图表：第 25 页 - 图 1：Claude Code Query Loop Core
> 一句话概括：该图展示 query loop 的**前置治理 → 流式消费 → 分支判定**三段式；核心结论是**输入治理位于模型推理之前**，运行时不把"从混乱中整理秩序"的责任交给模型。
> （注：语料中仅有图题，图像内容未提取，需回看原书。）

#### 3.3 Query loop 的第一职责是治理输入（p26）

进入模型流**之前**的固定顺序（`src/query.ts`）：

| 序 | 动作 | 源码行 |
|---|---|---|
| 1 | 启动 memory 预取 | `:297` |
| 2 | 预取 skill discovery | `:323` |
| 3 | 截取 compact boundary 之后的有效消息 | `:365` |
| 4 | 应用 `tool result budget` | `:369` |
| 5 | `history snip` | `:396` |
| 6 | `microcompact` | `:412` |
| 7 | `context collapse` | `:428` |
| 8 | 最后才尝试 `autocompact` | `:453` |

> [!note] 这串顺序本身就是一种架构声明
> **Claude Code 把"上下文治理"放在"模型推理"之前。**
> 反面教材：先把大量上下文塞进去，再寄希望于模型自己判断什么重要 —— 这是**把运行时应承担的责任转嫁给概率分布**。

#### 3.4 调用模型只是循环的一段，不是循环本身（p27）

- 模型调用阶段在 `src/query.ts:652` 往后
- 系统进入 `for await` **流式消费**模型输出，而非同步拿完整结果

模型输出是一串**事件流**，可能包含：

```text
assistant 文本
tool_use block
usage 更新
stop reason
API 错误
```

`src/query.ts:826` 往后：把 assistant message 存起来 → 提取 `tool_use` block → 决定是否需要 follow-up → 可能**边流边把工具送给 `StreamingToolExecutor`**。

> [!warning] 架构层面的根本变化
> 一旦把模型输出当成事件流，架构就不再只是"请求-响应"，而更像"**驱动-调度-反馈**"。
> 流式输出的意义不只是更早看到几个字，而是**允许运行时在模型尚未完全结束之前就开始安排下一步执行**。

#### 3.5 心跳必须处理中断，否则它就只是惯性（p28）

`src/query.ts:1011` 往后优先处理 streaming abort：

| 条件 | 动作 |
|---|---|
| 启用了 `streamingToolExecutor` | 必须先消费剩余结果，生成 **synthetic tool_result**，避免已发出的 `tool_use` 没有配套结果 |
| 否则 | 用 `yieldMissingToolResultBlocks()` 主动补全中断说明 |

> [!note] 基础工程原则
> **只要系统向外承诺了一段执行，就要在中断时把账补平。**
> 不能因为用户打断了，就假装前面的几个 `tool_use` 从未发生。外部系统、UI 和 transcript 都需要一致的因果链 —— **哪怕结果是"中断了"，也必须中断得完整。**

#### 3.6 心跳还必须处理恢复，否则它只是脆弱的重复劳动（p28）

恢复**层层递进**，不是简单重试：

| 错误 | 恢复路径 | 源码 |
|---|---|---|
| prompt too long | 先判最后一条 assistant message 是否被 withheld → 先让 `context collapse` 把积压 collapse 提交出去（`:1086–1116`）→ 还不够再进 `reactive compact`（`:1119–1166`） | `src/query.ts:1065` 往后 |
| max_output_tokens | 先尝试提升 token cap → 还不行再生成 meta message 让模型**从被截断处继续往下做** | `src/query.ts:1185` 往后 |

> [!note] 恢复按**成本和破坏性从低到高**逐层尝试。恢复的意义在于给系统一个**继续工作的机会** —— 在真实工程里，**继续工作通常比维持表面上的礼貌更重要**。

#### 3.7 停止条件不能只有一个，否则系统会把失败和完成混为一谈（p29）

`src/query.ts:1062–1305` 至少区分 7 种情况：

1. streaming 正常完成但有 `tool_use`，需要 follow-up
2. 没有 `tool_use`，进入 stop hooks 和可能的后续判定
3. 被用户中断
4. 触发 prompt-too-long 恢复
5. 触发 max-output-tokens 恢复
6. stop hook 阻塞导致重进循环
7. API 错误直接返回

> [!warning] 必须记住的特例（`:1267–1305`）
> 专门防止"**compact 后仍然太长，再被 hook 阻塞，再继续 compact**"的死循环。
> **重试本身也是一种需要被管理的行为。** 系统必须知道为什么重试、已试过什么、哪些保护状态不能被重置、哪些情况会导致无限循环。

**停止条件矩阵（failure matrix）**：

| 事件顺序 | 前置状态 | 触发 | 下一步 |
|---|---|---|---|
| stream 正常结束 + tool_use | 有未完成 tool_use | stop reason | follow-up，进入工具执行 |
| stream 正常结束，无 tool_use | 无 pending tool | stop reason | 进入 stop hooks |
| 用户中断 | 任意 | abort signal | 消费 remaining results，yield synthetic tool_result |
| prompt_too_long | 未试过 compact | recoverable error | 走 collapse / reactive compact |
| max_output_tokens | cap 未到最大 | stop reason | 提 `maxOutputTokensOverride`，重跑 |
| max_output_tokens | cap 到最大 | stop reason | 追加 meta user msg，续写 |
| stop hook block + PTL 再现 | `hasAttemptedReactiveCompact` | double failure | 跳过 stop hooks，surface error |
| API 错误 | — | api_error | 直接返回，不重试 |

#### 3.8 QueryEngine 说明它属于会话生命周期（p30）

`src/QueryEngine.ts:176` 源码原句：

> **QueryEngine owns the query lifecycle and session state for a conversation.**

`src/QueryEngine.ts:180`：一个 QueryEngine 对应一个 conversation，每次 `submitMessage()` 都是在**同一个 conversation 里开启新一轮 turn**，状态持续保存。
`src/QueryEngine.ts:675` 往后：把 `messages`、`systemPrompt`、`userContext`、`systemContext`、`toolUseContext` 一起交给 `query()`，再把 assistant、user、compact boundary 等消息写回 transcript。

> [!info] 建议复习原书图表：第 31 页 - 图 2 Claude Code QueryEngine Turn Flow；第 32 页 - 图 3 Claude Code QueryEngine State Carry-Over
> 一句话概括：两图共同说明 **turn 不是独立调用而是同一 conversation 上的连续轮次**，状态跨 turn 携带；核心结论是 query loop 是**会话系统真正的执行中心**，UI / SDK / session persistence 都围着它转。
> （注：语料中仅有图题，图像内容未提取。）

#### 3.9 从源码里可以提炼出的第三个原则（p33）

> [!note] 第三原则
> **代理系统的核心能力，是维持可恢复的执行循环。**
> 一个成熟 agent 的"心跳"，至少要把**跨轮状态、输入治理、流式消费、中断账本、{完成, 失败, 恢复, 继续} 的区分**同时管住。
> 缺这些结构的系统，也许仍能做出漂亮 demo，但更接近**一次性表演**，而不是运行时。

---

### 第 4 章 工具、权限与中断：为什么代理不能直接碰世界（p34）

> [!abstract] 本章主线
> **工具不是意见，是动作，动作接触真实世界。** 模型把一段解释写错，影响停留在理解层面；跑了一条不该跑的命令，文件会被删、进程会中止、Git 历史会乱。
> 章末原则：**工具是受管执行接口；权限是代理系统的基本器官。**

#### 4.1 一旦模型开始调用工具，问题的性质就变了（p34）

> [!note] 能力增强伴随后果增强。工具系统最重要的问题只有一个：**谁来约束这些工具**。
> Claude Code 的回答：把工具变成**受管执行接口**，避免让模型直接伸手碰世界。

#### 4.2 工具调度属于行为宪法的一部分（p34）

`src/services/tools/toolOrchestration.ts:19` `runTools()` 先按并发安全性分批：
`toolOrchestration.ts:91` 的 `partitionToolCalls()` 读 `inputSchema` → 调 `isConcurrencySafe()` → 适合的归并发批次，不适合的拆成串行单元。

> [!warning] 这不是性能优化，是一致性设计
> 并发路径里**没有让最先完成的工具抢先改上下文**，而是在 `:31–:63` **先缓存 `contextModifier`，再按原始 block 顺序回放**。
> **并发可以提高吞吐，但不能破坏因果秩序。** 工具如果只会跑得更快却不能保证上下文一致性，就会替系统制造**另一种随机性**。

#### 4.3 运行一个工具，真正执行前已经发生了很多事（p35）

`src/services/tools/toolExecution.ts:30` 之后 `runToolUse()` 依赖的执行逻辑，已接入 **permission、hooks、telemetry、synthetic error materialization**。

工具执行是一段完整流程：**前置校验 → 执行中事件 → 执行后修正 → 失败补偿**。

> [!note] 建模方式的根本差别
> - **库函数**：默认属于程序内部，调用者自己承担后果 → **模型能力的延长线**（错）
> - **工具**：属于模型与外部世界之间的接口 → **需要运行时代为管理风险的外部能力**（对）
>
> 工具执行周围需要这么多包裹层，是因为**调用者本身就是最不稳定的变量**。

#### 4.4 权限先于能力：Claude Code 没把模型当有天然授权的人（p35）

`src/hooks/useCanUseTool.tsx:27` 往后 —— `CanUseToolFn` 的存在本身说明：**工具是否允许执行不由模型说了算**。

| 源码位置 | 行为 |
|---|---|
| `useCanUseTool.tsx:37` | 先调 `hasPermissionsToUseTool(...)`，返回 **allow / deny / ask** |
| `useCanUseTool.tsx:64` 往后 | deny → 直接拒绝；ask → 协调器 / swarm worker / classifier / 交互式审批；allow → 才真正放行 |

> [!note] 骨架：权限判定链
> ```
> // skeleton: useCanUseTool() (src/hooks/useCanUseTool.tsx:27)
> decision = hasPermissionsToUseTool(tool, input, ctx)
> match decision:
>     case allow: return exec(tool, input)
>     case deny:  return reject(reason)
>     case ask:   return route_to(coordinator | swarm_worker | classifier | interactive)
>
> assert decision ∈ {allow, deny, ask}      # 三态，不允许布尔偷懒
> assert ask never auto-escalates to allow  # 无授权不得升级
> assert deny is sticky for this tool_use_id # 同一请求不得重试为 allow
> ```

> [!warning] 最容易漏掉的一点
> 真正成熟的权限系统，除了"能"和"不能"，还要承认**第三种状态：系统自己也不该替用户做决定**。
> **理解意图 ≠ 拥有授权，更 ≠ 拥有持续授权。** 系统必须把"会做"和"可以做"分开。

#### 4.5 权限结果本身也是一种运行时语义（p36）

`src/utils/permissions/PermissionResult.ts:23` 往后，为权限行为准备了专门的**描述函数**：`allow`、`deny`、`ask`。

> [!note] 权限在 Claude Code 里不只是内部布尔值，而是**有独立语义的运行时对象**。
> 责任边界一旦说清楚，后续的**拒绝、放行、缓存规则、临时授权、永久授权**才有地方安放。
> **一个代理系统如果连"这一步是我能做、不能做，还是需要问"的区别都说不清，就不该碰终端。** 因为终端不会替系统补完语义，终端只会执行。

> [!info] 建议复习原书图表：第 37 页 - 图 4 Claude Code Permission Decision Layers
> 一句话概括：该图展示权限判定的分层拦截结构；核心结论是 **allow/deny/ask 三值不可塌缩为布尔**，ask 必须路由到人或协调者而非自动升级。
> （注：语料中仅有图题，图像内容未提取。）

#### 4.6 StreamingToolExecutor 说明中断是一等语义（p38）

`src/services/tools/StreamingToolExecutor.ts:34` 往后是**独立的流式工具执行器**，队列状态含 `queued`、`executing`、`completed`、`yielded`。

| 源码位置 | 行为 |
|---|---|
| `:64–:70` | streaming fallback 时允许**整体 discard** 当前工具集合 |
| `:153–:205` | 按不同原因生成 synthetic error message：**sibling error / user interrupted / streaming fallback** |
| `:210` 往后 | 判断中断原因：因别的并行工具出错取消 / 因用户 interrupt 取消 / 因 fallback 放弃当前批次 |
| `:233` 往后 | 工具带 `interruptBehavior`，决定用户插话时该 **cancel 还是 block** |

> [!note] Harness Engineering 的基本特点：**不仅设计开始，也设计停下。**
> 没有停下语义的执行系统，最终只能依赖**用户外部打断**来补完设计。

**并发与中断的失败顺序矩阵（failure matrix）**：

| 事件顺序 | 前置状态 | 触发 | 下一步 |
|---|---|---|---|
| 并发批内单个工具失败 | sibling 仍在 executing | sibling error | 其它工具照常；按 block 顺序回放 contextModifier |
| 用户插话 + `interruptBehavior=cancel` | 工具尚未完成 | user interrupt | 取消执行，生成 `user interrupted` synthetic result |
| 用户插话 + `interruptBehavior=block` | 工具尚未完成 | user interrupt | 继续工具至自然终点，阻塞新消息 |
| streaming fallback 批次 | queued / executing | fallback | discard 整批，按顺序 yield fallback synthetic result |
| abort 时有 pending tool_use | 任意 | abort signal | 补齐 synthetic tool_result，账本闭环 |
| Bash 多段复合命令超过 subcommand 上限 | — | classifier 拒绝 safety check | **deny，不进入 ask 路径** |

#### 4.7 Bash 为什么永远比别的工具更可疑（p39）

| 约束层 | 源码 | 内容 |
|---|---|---|
| prompt 层 | `src/tools/BashTool/prompt.ts:42` 往后 | git、PR、危险命令、hook、force push、interactive flags 的大量明确规则 |
| 权限与安全判定层 | `src/tools/BashTool/bashPermissions.ts:1` 往后 | shell 语义、命令前缀、重定向、wrapper、安全环境变量、classifier 与规则匹配 |
| 复合命令防护 | `bashPermissions.ts:95` 往后 | **专门给 subcommand 数量设上限**，防止复合命令导致检查失控 |

> [!warning] 可迁移判断
> **高风险能力不应该享受通用能力的待遇。能力越通用，越要特殊看管。**
> 把 Bash 当成普通工具，往往只是**设计上的偷懒**。
> 凡是后果大的地方，系统就不怕啰嗦。

> [!info] 建议复习原书图表：第 40 页 - 图 5 Claude Code Tool Execution Lifecycle
> 一句话概括：该图展示工具从前置校验到失败补偿的完整生命周期；核心结论是**执行不是裸调用**，permission / hooks / telemetry / synthetic error 四层包裹缺一不可。
> （注：语料中仅有图题，图像内容未提取。）

#### 4.8 工具系统真正保护的，不只是用户，还包括系统自己（p41）

query loop 在中断时补齐 synthetic tool_result；`StreamingToolExecutor` 内部预留 `discarded`、`hasErrored`、`siblingAbortController`、`interruptBehavior`。两边咬合，目的是让系统在"**执行过什么、没执行完什么、为什么停了**"上保持一条**可追溯的因果链**。

> [!note] Harness 的核心含义之一：**替系统保住秩序。**
> 很多约束表面在防止误操作，更深一层是防止**系统自己变成一堆无法解释的状态残片**。

#### 4.9 从源码里可以提炼出的第四个原则（p41）

> [!note] 第四原则
> **工具是受管执行接口；权限是代理系统的基本器官。**

| 源码 | 说明 |
|---|---|
| `toolOrchestration.ts` | 先分批再执行 → **调度先于冲动** |
| `toolExecution.ts` | hooks/permission/telemetry/synthetic error 包在工具执行周围 → **执行不是裸调用** |
| `useCanUseTool.tsx` | allow / deny / ask → **授权是独立语义** |
| `StreamingToolExecutor.ts` | 为中断、fallback、并发出错预留专门语义 → **停止和开始同样重要** |
| `BashTool/prompt.ts` + `bashPermissions.ts` | 对 Bash 特殊高压治理 → **高风险能力必须接受更密约束** |

提炼成工程原则：模型提建议 ≠ 拥有授权；并发要保持因果秩序；中断必须有一等语义；Bash 按特例治理；工具系统保护的**既是用户，也是运行时本身**。

---

### 第 5 章 上下文治理：Memory、CLAUDE.md 与 Compact 是预算制度（p43）

> [!abstract] 本章主线
> "信息越多，系统越聪明"是**危险的神话**。代理系统不是图书馆，上下文不是"存进去就算拥有"的仓库，它首先是一笔**昂贵、易膨胀、会自我污染的预算**。
> 章末原则：**上下文是工作内存。治理它的目标是支持系统继续工作。**

#### 5.1 上下文一多，系统就容易产生一种低级幻觉（p43）

> [!note] "记住更多" 和 "治理记忆" 看起来相近，工程上是**两种制度**。
> 该加载什么、该截断什么、什么长期保留、什么只能短期摘要 —— 全是运行时要严肃治理的事。

#### 5.2 CLAUDE.md 体系说明，长期指令不能和临场对话混在一起（p43）

`src/utils/claudemd.ts` 开头的 instruction source 分层：

| 层次 | 示例路径 | 加载特性 |
|---|---|---|
| managed memory | `/etc/claude-code/CLAUDE.md` | 组织托管 |
| user memory | `~/.claude/CLAUDE.md` | 用户级 |
| project memory | 项目根 `CLAUDE.md`、`.claude/CLAUDE.md`、`.claude/rules/*.md` | **离当前工作目录越近，优先级越高** |
| local memory | `CLAUDE.local.md` | 越私有 / 越本地，**越晚加载**，因而越靠近模型注意力前沿 |

> [!warning] 为什么要分层
> 若把长期协作规则与临场对话混成一锅粥，系统会在两个极端间摇摆：**要么每轮重复注入浪费上下文，要么靠模型自己回忆迟早失手**。
> 团队规范、个人偏好、仓库约束的**寿命远长于某一轮用户消息**。

> [!note] 一个克制的细节
> 支持 `@include`，但**只允许一大批明确列出的文本扩展名** —— 提防有人把二进制、巨型文档、不该进 prompt 的东西糊里糊涂带进来。
> 系统会先问："什么东西值得进入系统记忆，什么东西一旦进入就是污染。"

#### 5.3 MEMORY.md 是索引，不是日记本（p44）

`src/memdir/memdir.ts`：`ENTRYPOINT_NAME` = `MEMORY.md`，但**不被鼓励直接堆内容，它被定义为 index**。

保存 memory 是**两步**：
1. 把具体 memory 写进**独立文件**
2. 再在 `MEMORY.md` 里加一个**一行指针**

| 硬约束 | 值 | 超限行为 |
|---|---|---|
| `MAX_ENTRYPOINT_LINES` | **200** | `truncateEntrypointContent()` 截断，并在结尾追加明确警告：只加载了一部分，请把细节移到 topic files |
| `MAX_ENTRYPOINT_BYTES` | **25_000**（25 KB） | 同上 |

> [!warning] 易错点
> 入口文件**天然会被频繁加载**，频繁加载的东西一旦变胖，整套上下文会被它慢慢拖成"不好收拾的胖子"。
> 入口文件一旦既当目录又当正文，最后就**既不是目录，也不是正文**，只是一个谁都不愿再读第二遍的烂尾摘要。
> **长期记忆必须分成"入口"和"正文"。入口负责低成本寻址，正文负责高密度承载。**

#### 5.4 Session memory 说明，短期连续性也不能靠聊天记录硬扛（p45）

`src/services/SessionMemory/prompts.ts` 的默认模板栏目（9 项）：

```text
Current State
Task specification
Files and Functions
Workflow
Errors & Corrections
Codebase and System Documentation
Learnings
Key results
Worklog
```

更新 prompt 的语气约束：
- 只能用 **Edit tool** 更新 notes file
- **不要提 note-taking 这件事本身**
- 不要改模板结构
- `Current State` 必须始终反映最近工作
- 每节信息密集但**要控制预算**

| 预算 | 值 |
|---|---|
| `MAX_SECTION_LENGTH` | **2_000** |
| `MAX_TOTAL_SESSION_MEMORY_TOKENS` | **12_000** |

超预算不会夸你记得细，而是要求 **aggressively condense**，尤其优先保留 `Current State` 和 `Errors & Corrections`。

> [!note] session memory 不是"另存一份聊天记录"，而是把当前会话萃取成**可继续工作的操作说明书**。
> **上下文预算是工作内存。工作内存的第一职责是可操作。**

#### 5.5 自动 compact 说明，上下文治理首先是预算治理（p46）

`src/services/compact/autoCompact.ts`：

| 概念 | 说明 |
|---|---|
| `getEffectiveContextWindowSize()` | 模型 context window **减去**留给 summary 输出的预算 |
| `MAX_OUTPUT_TOKENS_FOR_SUMMARY` | **20_000** tokens 预留 |
| `getAutoCompactThreshold()` | 在有效窗口上**再扣掉** `AUTOCOMPACT_BUFFER_TOKENS = 13_000` |
| 其它 | 警告阈值、错误阈值、手动 compact 预留空间各自分出 buffer |

**预算阈值表（thresholds）—— 必须背下**：

| 名称 | 值 | 作用 | 源引用 |
|---|---|---|---|
| `MAX_ENTRYPOINT_LINES` | 200 | MEMORY.md 入口文件行数上限 | `memdir/memdir.ts` |
| `MAX_ENTRYPOINT_BYTES` | 25_000 | 入口文件字节上限 | `memdir/memdir.ts` |
| `MAX_SECTION_LENGTH` | 2_000 | session memory 单节上限 | `SessionMemory/prompts.ts` |
| `MAX_TOTAL_SESSION_MEMORY_TOKENS` | 12_000 | session memory 总预算 | `SessionMemory/prompts.ts` |
| `MAX_OUTPUT_TOKENS_FOR_SUMMARY` | 20_000 | compact 预留输出空间 | `compact/autoCompact.ts` |
| `AUTOCOMPACT_BUFFER_TOKENS` | 13_000 | autocompact 警戒缓冲 | `compact/autoCompact.ts` |
| `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` | **3** | 连续失败熔断阈值 | `compact/autoCompact.ts` |

> [!warning] 阈值背后的道理
> **上下文治理需要提前为失败和恢复留出余地。** 不留余地的系统，平时看着像节俭，出事时才暴露真相 —— 不过是把**风险账单留给了下一轮**。

`AutoCompactTrackingState` 不仅记 `compacted`，还记 `turnCounter`、`turnId` 和 **`consecutiveFailures`** —— autocompact 是**会被追踪、会失败、会被限流的运行时行为**。

> [!note] 源码注释的直白理由
> 全球每天曾浪费大量 API calls 在**连续失败的 autocompact** 上，所以 `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3`，再失败触发 **circuit breaker**。
> **你可以失败，但不能无限次、无记忆地失败。**

#### 5.6 compactConversation() 说明，摘要要重建可继续工作的上下文（p47）

`src/services/compact/compact.ts` 的 `compactConversation()` 真正做的是：把原有上下文**拆开、摘要、再注入必要附件，重新搭出一个还能工作的 post-compact 世界**。

**压缩前的清洗**：

| 函数 | 作用 |
|---|---|
| `stripImagesFromMessages()` | 把图片、文档替成 `[image]`、`[document]` 标记 |
| `stripReinjectedAttachments()` | 把之后还要重新注入的 attachment 先剥掉，免得浪费 token |

**摘要失败时**：`truncateHeadForPTLRetry()` 应对"**compact 请求自己都 prompt too long**"的尴尬场面。

**compact 成功后的重建动作**：
1. 清空旧的 `readFileState`
2. 重新生成 post-compact file attachments
3. 把 plan attachment 补回来
4. 把 plan mode attachment 补回来
5. 把 invoked skills attachment 补回来
6. 把 deferred tools、agent listing、MCP instructions 的 delta attachment 重新补回来
7. 执行 session start hooks 和 post-compact hooks
8. 写 **compact boundary message**，记录 pre-compact token 数与边界信息

> [!warning] 反直觉
> **compact 更像一次受控重启，而不是一次聊天总结。**
> 很多系统只做前半截，结果 compact 之后虽然"还记得大概"，却已失去工具状态、计划状态、附件状态，接下来还得**再花几轮找回自己**。

#### 5.7 上下文治理的关键是保留工作语义（p48）

- 恢复最近访问文件的 attachment —— 这些文件构成当前工作面的**局部现实**
- 恢复 plan mode —— 否则模型压缩完可能忘了自己还处在 plan discipline 里
- 保留 invoked skills 内容，但**给每个 skill 设 token cap**，避免 skill 在 post-compact 阶段反客为主

> [!note] 源码金句
> **`per-skill truncation beats dropping`** —— 即使要裁，也优先保住开头那一段最关键指令，而不是整个扔掉。
> **纯节流是砍，治理是知道该砍哪里、该保什么。**

> [!note] 稳妥经验
> 上下文系统应优先保留**能维持行动语义**的东西（文件细节、当前计划、错误修正、技能约束），而不是**看起来信息量最大**的东西。
> 冗长历史对话、重复附件、运行时随时可重新拿到的东西，**没必要再占着座位**。

#### 5.8 从源码里可以提炼出的第五个原则（p48）

> [!note] 第五原则
> **上下文是工作内存。治理它的目标是支持系统继续工作。**

| 源码 | 贡献 |
|---|---|
| `claudemd.ts` | 长期指令分层加载 → 稳定规则与临时对话分开治理 |
| `memdir.ts` | MEMORY.md 定义为索引并强行截断 → 入口文件必须短而可寻址 |
| `SessionMemory/prompts.ts` | 固定模板 + section/总量预算 → 短期记忆也必须结构化 |
| `autoCompact.ts` | 预留输出预算、缓冲区、失败熔断 → 上下文窗口**按风险经营** |
| `compact.ts` | 摘要后恢复计划、文件、技能、工具附件、hook 状态 → **重建工作语义** |

工程原则：长期规则 / 长期记忆 / 会话连续性**应分层，不混写**；入口型记忆必须短小；session summary 服务"**继续工作**"，不是"回忆完整"；**compact 是主路径，不是异常**；压缩后必须保住运行语义。

---

### 第 6 章 错误与恢复：出错后仍能继续工作的代理系统（p50）

> [!abstract] 本章主线
> **判断一个代理系统成熟不成熟，不是看它顺畅时多像人，而是看它出故障时像不像系统。**
> 章末原则：**代理系统是否可靠，体现在错误发生后仍能维持可解释、可限界、可继续的执行秩序。**

#### 6.1 工程世界最不值得相信的话，就是"正常情况下"（p50）

> [!warning] 很多设计文档只讲"正常情况下"，仿佛主路径漂亮就能让错误退场。代理系统进入真实运行环境后，这种写法会**迅速露馅**。
> 会遇到的：模型被截断、请求超长、hook 制造回环、工具中断、fallback 发生、**恢复逻辑本身也会失手**。

#### 6.2 prompt too long 是一种必然周期（p50）

> [!note] 对长会话代理来说，prompt too long 是一种**迟早会来的季节变化**。你如果把它当偶发异常，系统迟早会被它教育。

流式阶段里 **withheld 逻辑**会识别的 recoverable errors（三类）：
```text
prompt too long
media size error
max output tokens
```

> [!note] 顺序很关键
> 有些错误要**先交给恢复系统试着处理**，再决定是否展示给用户。
> 因为用户真正关心的通常是**系统还能不能继续干活**。

PTL 恢复分层：先 `recoverFromOverflow()` 把已 staged 的 collapse 提交掉 → 还不行再 `reactiveCompact.tryReactiveCompact()`。

> **恢复是分层的：先排空已知积压，再做更重的全文压缩，不会一上来就重建世界。**
> **真正好的恢复系统，不会把所有错误都交给"最重的一把锤子"。**

#### 6.3 响应式 compact 说明，恢复的关键在于别把自己逼进死循环（p51）

两处警惕：

| 机制 | 作用 |
|---|---|
| `hasAttemptedReactiveCompact` | 一旦 reactive compact 已试过，再次遇到同类问题**不会装傻重来** |
| stop hooks 防死循环 | 若 PTL 之后还让 stop hooks 介入，可能出现 **death spiral** |

> [!warning] death spiral 路径（源码原文）
> ```
> 错误 -> hook blocking -> retry -> 错误 -> hook blocking
> ```
> **系统里最危险的错误，是失败分支和恢复分支彼此咬住，开始无限自我复制。**
> 所以 PTL 无法恢复时会**直接 surface 错误并跳过 stop hooks** —— 这时候继续走形式流程，**只会让坏事更有仪式感**。

#### 6.4 max_output_tokens 的处理说明，恢复要以续写为主（p51）

`src/query.ts:1185` 往后的两层恢复：

| 层 | 条件 | 动作 |
|---|---|---|
| 第一层 | 当前使用较保守 cap | 把 `maxOutputTokensOverride` 提升到更高值，**直接重跑同一请求**。不插入 meta message，不让模型先寒暄 |
| 第二层 | 更高 cap 也不够 | 追加一条 meta user message |

meta user message 内容大意（原文）：

> 直接继续，不要道歉，不要 recap，若中断发生在半句，就从半句接着写；剩余工作拆小一点。

> [!warning] 反直觉
> 大模型产品有个很坏的习惯：一旦输出截断，就先来一段很客气的废话（"抱歉，刚才被截断了，我来总结一下"）。**听上去态度不错，实际上对工作几乎没帮助。**
> 每一次截断后的 recap 都会**进一步消耗预算并增加语义漂移**。最后系统做的就不再是任务本身，而是**一轮轮地回顾自己做任务**。
> **对 max_output_tokens 来说，较好的恢复通常是续写。**

#### 6.5 auto compact 的失败熔断，说明恢复系统自己也要受治理（p52）

`src/services/compact/autoCompact.ts`：`AutoCompactTrackingState.consecutiveFailures`。一旦失败次数超阈值，`shouldAutoCompact` 即便判断"按理说该 compact 了"，系统也会**直接跳过**。

> [!note] 硬原则
> **任何自动恢复机制都必须可计数、可限次、可熔断。否则恢复会从保险丝变成新的起火点。**
> **不会收手的恢复系统，和不会刹车的汽车差不多** —— 理论上都叫系统，实际上都不该上路。

**熔断不变式（invariants）**：
```
assert withheld_error ∈ {prompt_too_long, media_size, max_output_tokens}
assert hasAttemptedReactiveCompact ⇒ skip further reactive compact   # 不自回环
assert consecutiveFailures < MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES    # 熔断
assert compact aborted by user ⇏ summary_success                     # 中断不记成成功
assert every withheld recoverable_error surfaces iff recovery exhausted # 扣下必结算
```

**恢复路径失败矩阵（failure matrix）**：

| 事件顺序 | 前置状态 | 触发 | 下一步 | 阈值 |
|---|---|---|---|---|
| PTL → collapse | `stagedCollapse > 0` | prompt_too_long | `recoverFromOverflow()` | — |
| PTL → compact | `stagedCollapse = 0` | prompt_too_long | `tryReactiveCompact()` | 每回合一次 |
| PTL → surface | `hasAttemptedReactiveCompact` | prompt_too_long | 直接 surface，跳过 stop hooks | — |
| compact PTL | compact 输入过长 | 内层 prompt_too_long | `truncateHeadForPTLRetry()` 成组丢早期 API round | — |
| MOT → cap↑ | `cap < MAX` | max_output_tokens | 提 `maxOutputTokensOverride` | cap ∈ {保守, 最大} |
| MOT → 续写 | `cap = MAX` | max_output_tokens | 追加 meta user msg，续写，**不 recap 不道歉** | — |
| autocompact 连败 | `consecutiveFailures ≥ 阈值` | 再次触发 | 跳过 compact，surface | `MAX_CONSECUTIVE_AUTOC = 3` |
| user abort | 流式中 tool_use 悬空 | Esc | 消费剩余结果 + synthetic tool_result | 账本必须闭合 |

#### 6.6 compact 自己也会爆，所以连"修复动作"都需要修复策略（p53）

> [!note] 一个现实主义时刻
> 系统为了缩短上下文去发摘要请求，**结果摘要请求也因为上下文太长而失败**。
> 工程系统首先要解决的是**继续运行**，而不是保持表面完整。

`compact.ts` 引入 `truncateHeadForPTLRetry()`：当 compact 自己太长时，先把**更早的 API round 成组地从头部剥掉**，再重试 compact，避免让用户卡在"连压缩都压不动"的状态。

> [!warning] 取舍很清楚
> 这种修复**有损，也会丢历史**，但它优先保证**用户不被完全锁死**。源码注释称之为 **last-resort escape hatch**。
> 系统快要窒息时，优先级是**先恢复呼吸，再讨论信息保真度**。

> [!info] 建议复习原书图表：第 54 页 - 图 6 Claude Code Recovery Decision Paths；第 55 页 - 图 7 Claude Code Compact Fallbacks
> 一句话概括：两图展示从可恢复错误到分层恢复再到最终 surface 的判定树；核心结论是**恢复按成本/破坏性从低到高分层，且每层都有防自回环与熔断出口**。
> （注：语料中仅有图题，图像内容未提取。）

#### 6.7 abort 语义说明，中断也属于错误恢复的一部分（p54）

两层处理：
1. `query.ts`：流式打断先消费 `StreamingToolExecutor.getRemainingResults()`，为悬空 `tool_use` 生成 synthetic tool_result
2. `compact.ts`：把 compact 的 abort controller 传给 forked agent，处理 `APIUserAbortError`，**防止"被 Esc 的 compact"误算成一次成功摘要**

> [!warning] 中断不只是"用户不想看了"，而是**需要正确收尾的状态转移**。
> 错误恢复只管异常不管中断，会留下大量**语义半残的执行轨迹** —— 短期无人查，长期都是祸根。

#### 6.8 错误处理真正保护的，是执行叙事的一致性（p56）

> [!note] 常被忽略的目标
> 系统还能不能说清楚：**刚才试图做什么、为什么没做成、用了什么恢复路径、现在是继续 / 停止 / 换轨**。

反失忆机制清单：`query.ts` 的 `transition.reason`、`maxOutputTokensRecoveryCount`、`hasAttemptedReactiveCompact`、**compact boundary**、synthetic error message。

> [!warning] 后果递进
> 今天用户看到几句废话 → 明天运维看到 hook retry 与 compact retry 理不清因果 → 后天团队根本说不清系统经历过什么。
> **解释能力一断，工程对象就退化成玄学对象。**

#### 6.9 从源码里可以提炼出的第六个原则（p56）

> [!note] 第六原则
> **代理系统是否可靠，体现在错误发生后仍能维持可解释、可限界、可继续的执行秩序。**

| 源码 | 贡献 |
|---|---|
| `query.ts` | 暂时扣下可恢复错误 → 错误要先尝试转化 |
| PTL 恢复顺序 | 先 collapse drain 再 reactive compact → **按成本和破坏性分层** |
| `hasAttemptedReactiveCompact` + stop hook guard | 防死循环 → **恢复本身也要受治理** |
| MOT 处理 | 先提 cap 再续写 → **恢复目标是延续任务，不是补充礼貌动作** |
| `autoCompact.ts` | consecutive failure + circuit breaker → **自动恢复必须可熔断** |
| `compact.ts` | 对 compaction 自身 PTL 也有降级修复 → **连修复动作本身都要有恢复策略** |

工程原则：恢复分层，不用一把重锤；恢复逻辑必须防自回环；自动恢复要可计数可熔断；截断后优先续写而不是总结；中断也是需要语义收尾的失败态；**可靠性最终体现在出错后系统还能不能把自己的行为讲明白**。

---

### 第 7 章 多代理与验证：用分工和验证管理不稳定性（p58）

> [!abstract] 本章主线
> 任务一大，研究、实现、验证就**挤在同一条上下文链上抢预算、抢注意力、抢叙事中心**。多代理看上去是自然答案，**实际并不便宜**：不加约束的并行只会把单代理的混乱复制几份。
> 章末原则：**多代理依赖清晰分工：研究、实现、验证和综合各自处在不同约束容器里，最后由协调者把结果重新缝合成可交付结果。**

#### 7.1 单代理走到一定程度，问题就不再是"会不会做"，而是"怎么分工"（p58）

> [!note] Claude Code 没有把 subagent 当成"另一个会说话的窗口"，而是当成一段**需要明确缓存边界、状态边界、验证职责和清理责任的受管执行流程**。
> 真正困难的是**隔离各 agent 的不稳定性**，同时把结果组织回来。

#### 7.2 forked agent 的第一原则是 cache-safe（p58）

`src/utils/forkedAgent.ts` 开头注释列出 forked agent utility 的四项职责：
1. 与父代理**共享 cache-critical params**，确保 prompt cache hit
2. 跟踪整个 query loop 的 usage
3. 记录指标
4. **隔离可变状态**，防止干扰主循环

> [!warning] 为什么第一条是 cache
> 这说明在 Claude Code 眼里，**fork 是运行时层面的受控分叉**。既然是分叉，就必须非常在意哪些参数必须和父请求保持一致，否则 **prompt cache 共享失效，成本和延迟会立刻变坏**。
> **多代理首先是运行时经济学问题。** 一个子代理如果每次都把父上下文重新烧一遍 token，看上去像在并行提效，实际只是**把浪费并行化**。

`CacheSafeParams` 明确列出：
```text
systemPrompt
userContext
systemContext
toolUseContext
forkContextMessages
```

> [!note] 源码专门提醒
> **别随便改 `maxOutputTokens`** —— 因为 thinking config 也会受影响，而 **thinking config 又是 cache key 的一部分**。

> [!note] 骨架：forkAgent()
> ```
> // 骨架: forkAgent() (源: src/utils/forkedAgent.ts, src/utils/createSubagent)
> params = CacheSafeParams {
>     systemPrompt, userContext, systemContext,
>     toolUseContext, forkContextMessages   // 必须与父一致，保 prompt cache hit
> }
> ctx = createSubagentContext(parent):
>     readFileState := clone(parent.readFileState)          // 默认隔离
>     abortController := new ChildAbortController(parent)   // 子控制器挂父上
>     getAppState := wrap(parent.getAppState, suppress_prompt)
>     setAppState := noop                                   // 默认只读
>     nestedMemoryAttachmentTriggers := new Set()
>     loadedNestedMemoryPaths := new Set()
>     if opt_in.shareAbortController: ctx.abortController := parent.abortController
>     if opt_in.shareSetAppState:     ctx.setAppState := parent.setAppState
> hooks.fire(SubagentStart, { agent_id, agent_type })
> track_usage(parent, child)
> defer hooks.fire(SubagentStop, { agent_transcript_path })  // 生命周期必须闭合
>
> assert child.CacheSafeParams == parent.CacheSafeParams       # fork 不破坏 prompt cache
> assert child.mutable_state isolated unless opt_in.share_*     # 共享必须显式
> assert parent.abort ⇒ propagate(child.abort)                 # 父死子亡
> assert SubagentStart fired ⇒ SubagentStop fired eventually    # 生命周期闭合
> assert verification_worker ≠ implementation_worker           # 验证与实现角色分离
> ```

#### 7.3 状态隔离说明，子代理首先要减少污染（p60）

`createSubagentContext()` 默认行为：**所有 mutable state 都隔离**。

| 项 | 默认行为 |
|---|---|
| `readFileState` | 先 clone |
| `abortController` | 生成 child controller，**不直接共享** |
| `getAppState` | 做包装，让子代理避免 permission prompt |
| `setAppState` | 默认 **no-op** |
| `nestedMemoryAttachmentTriggers`、`loadedNestedMemoryPaths` | **重新建** |

只有明确 **opt-in** 才共享，例如 `shareSetAppState`、`shareSetResponseLength`、`shareAbortController`。

> [!note] 隔离伦理
> **共享要靠明确同意，隔离才是默认伦理。** 这很像 **数据库事务设计**，不像聊天玩具。
> 它不假定"大家都是自己人，状态可以随便串"，而假定"**只要是可变状态，就必须先隔离，再决定共享哪些部分**"。

> [!warning] 子代理最宝贵的价值
> 子代理可以**避免把自己的局部混乱污染主线程**。研究中的误判、临时读到的文件状态、一次性的推理枝杈、正在进行的工具决策，若全都直接写回主上下文，得到的只会是**更快的脏化**。

#### 7.4 协调者模式说明，synthesis 才是稀缺能力（p60）

`src/coordinator/coordinatorMode.ts` 对 coordinator 的要求：
- 帮用户达成目标
- 指挥 worker 做 research、implementation、verification
- 综合结果并和用户沟通
- **能直接回答的问题就直接回答，不要滥委派**

> [!note] 多代理的命门（第 5 节 prompt 原句）
> **Always synthesize.** 当 worker 回报研究结果后，协调者必须**先读懂，再写出具体 prompt**；**不要说 "based on your findings"**，不要把理解继续外包给 worker。

> [!warning] 后续 prompt 必须出现**具体文件、具体位置、具体变更** —— **研究可以分布式，但理解必须重新收束。**
> 缺这一层，多代理很快退化成**礼貌的任务转发机**。

#### 7.5 验证必须独立成阶段，否则"实现完成"很快就会冒充"问题解决"（p61）

`coordinatorMode.ts` 把常见任务分成四类：
```text
Research / Synthesis / Implementation / Verification
```

verification 的目标是**证明代码有效，而不只是确认代码存在**。源码要求近乎不留情面：

```text
run tests with the feature enabled
investigate errors, don't dismiss as unrelated
be skeptical
test independently, don't rubber-stamp
```

> [!note] prompt 里明确分层为"**implementation 自证 + verification 作为独立 QA**"。
> "我改了代码" 和 "代码因此正确" 之间隔着一条很宽的河，**模型尤其擅长在上面搭纸桥** —— 它会给出改动、解释、甚至像样的测试输出，但这些都不等于功能真的在系统里站住。
> **实现专注于改，验证专门怀疑这些改动配不配活着。**

#### 7.6 hooks 和任务生命周期说明，子代理不是扔出去就算了（p62）

| 源码 | 机制 |
|---|---|
| `src/utils/hooks/hooksConfigManager.ts` | `SubagentStart`（输入含 `agent_id`、`agent_type`）/ `SubagentStop`（输入还带 `agent_transcript_path`，**允许 exit code 2 把 stderr 反馈给 subagent，继续让它跑**） |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` `registerAsyncAgent()` | 每个 async agent 注册 **cleanup handler**；父 abort 自动传播给子 abort controller；任务结束后 **evict output**、更新状态、解除 cleanup 注册 |

四个核心问题：这个 agent 是否仍在运行 / 父任务死了它是否该跟着死 / 它的输出文件是否还要保留 / 它的 cleanup callback **有没有泄漏**。

> [!note] 成熟度对照
> 很多多代理 demo 只做到"我能再起一个 agent"；Claude Code 至少多做一步：把 agent 当作**会泄漏资源、会残留状态、会在父进程结束后变成孤儿**的运行实体。
> **这才像是在把代理当系统组件处理。**

**子代理生命周期失败矩阵（failure matrix）**：

| 事件顺序 | 前置状态 | 触发 | 下一步 | 阈值 |
|---|---|---|---|---|
| parent abort + child in-flight | 子任务未完成 | parent abort | 传播 child.abort，等 cleanup | **不可留孤儿** |
| child crash | 子代理异常退出 | SubagentStop exit ≠ 0 | evict output，fire stop hook | **exit 2 允许 stderr 回灌续跑** |
| child timeout | 子运行超限 | `registerAsyncAgent` 超时 | abort child，写 synthetic result | — |
| cache key drift | `CacheSafeParams` 被改 | fork | 拒绝 fork 或重算 cache | 必须完整对齐 |
| shared state 未声明 | opt-in 未开 | child 试图写 `setAppState` | no-op，不污染父 | 默认隔离 |
| stale memory 冲突 | memory 与现状不符 | 读取旧 record | **信任现状**，update/delete memory | **必须先 verify** |
| cleanup 泄漏 | task 结束未取消 handler | finalize | 强制 unregister + evict | 不可留回调 |

#### 7.7 验证不仅针对代码，也针对记忆和建议（p63）

`src/memdir/memoryTypes.ts` 专门提醒：**memory records can become stale**。在基于 memory 给用户建议之前，要先 **verify current state**；如果记忆与现状冲突，要**相信眼下读到的真实状态**，并更新或删除 stale memory。

> [!note] 更一般的事实
> **验证是整个系统用来抵抗时间漂移和上下文漂移的基本习惯。**
> 一个系统如果只验证新写下去的代码，却不验证旧记忆、旧假设、旧索引，那它仍然会被历史信息带偏。
> **你可以把工作分出去，可以把信息存起来，可以让其他 agent 先跑在前面，但在用户准备据此行动之前，总要有人回到当前现实重新确认这些东西还是真的。**

#### 7.8 多代理真正解决的是不确定性的分区（p63）

| 角色 | 职责容器 |
|---|---|
| research worker | 在局部上下文里探索 |
| implementation worker | 专注修改 |
| verification worker | 专门怀疑 |
| coordinator | 在中间收束、综合、接口用户 |

> [!note] 分区的最大好处是**职责清晰，错误可定位**：research 漏线索、synthesis 没吃透、implementation 写错、verification 放水 —— 每一种都能被指认。
> 一锅浓汤式的单代理方案出问题只能**整体返工**。
> **多代理真正有价值的地方，不是并发，而是把不同种类的不确定性关进不同容器，再由 coordinator 组织回来。**

> [!info] 建议复习原书图表：第 64 页 - 图 8 Claude Code Multi-Agent Runtime Lifecycle
> 一句话概括：该图展示 fork → 隔离运行 → 生命周期 hook → 回收的完整链路；核心结论是**子代理是可观测、可中止、可清理的运行实体，不是黑箱线程**。
> （注：语料中仅有图题，图像内容未提取。）

#### 7.9 从源码里可以提炼出的第七个原则（p65）

> [!note] 第七原则
> **多代理依赖清晰分工：研究、实现、验证和综合各自处在不同约束容器里，最后由协调者把结果重新缝合成可交付结果。**

| 源码 | 贡献 |
|---|---|
| `forkedAgent.ts` | cache-safe 参数、usage tracking、状态隔离放第一位 → **fork 首先是运行时控制问题** |
| `createSubagentContext()` | 默认隔离 mutable state，仅允许显式 opt-in → **先防污染再谈协作** |
| `coordinatorMode.ts` | coordinator 必须 synthesize → **综合理解不能外包** |
| 同文件 verification 独立成阶段 | 要求独立证明变更有效 → **实现与验证角色分离** |
| `hooksConfigManager.ts` | `SubagentStart` / `SubagentStop` → **子代理是可观测对象** |
| `LocalAgentTask.tsx` | parent abort、cleanup、output eviction → **生命周期需要回收机制** |

工程原则：fork 先看 cache 与状态边界，再谈"人格分工"；子代理默认隔离，可共享必须显式；**研究可委派、综合不可外包**；验证必须与实现解耦，**否则系统会奖励自证正确**；agent 生命周期必须可观测、可中止、可清理；**并行的真正价值在于职责更清楚**。

---

### 第 8 章 团队落地：把一个聪明工具变成可承受的工作流（p66）

> [!abstract] 本章主线
> 个人技巧之所以有效，恰恰因为它依赖**个人持续盯防、背景知识和临场判断**。团队一旦接手，问题就变了。
> 目标：把原来靠高手**脑内维持的秩序**，压成**多数人都能重复执行的工作流**。
> 章末原则：**团队落地的关键，是先把可接受边界、验证标准和高频工作流稳稳固定下来。**

#### 8.1 个人顺手，不代表团队就能稳定复用（p66）

> [!warning] 常见错觉
> "既然高手已经能把它用顺，那推广不过是多写几篇经验文档" —— 错。
> 团队里你不能再假定每个人都知道：哪些命令危险、哪些 memory 已过期、哪些 skill 会 fork 子代理、哪些步骤必须 ask、哪些步骤只是"看起来没事"。

> [!note] 采用一个 coding agent，既是在引入一个更聪明的补全工具，也是在**重新安排"谁在什么边界内做什么事"**。

#### 8.2 团队第一步，是先把最低边界做清楚（p66）

多数团队一开始**不会**先上 hooks、审计链和复杂 skill 目录。更常见的起点只有**四件事**：
1. 哪些任务允许 agent 直接参与
2. 哪些改动必须经过人工 review
3. 改完至少要跑什么验证
4. 哪些资源一律不能碰

> [!warning] 边界画错的四种失真
> - 允许范围没定义 → 大家会拿 agent 去做**本不该自动化**的事
> - review 责任没定义 → 出问题时没人知道**最后一层把关是谁**
> - 验证标准没定义 → 系统会自动学会**迎合最低标准**
> - 禁区没定义 → 所谓效率提升最后只是**扩大事故半径**

现实的落地顺序：① 可接受使用范围 → ② review 和验证口径 → ③ 高频流程复用。

**团队分阶段落地清单（builder checklist）**：

```text
- [ ] 第1周：分层 CLAUDE.md 生效，team / personal / project 三级可验证
- [ ] 第1周：统一验证定义（lint / type / test 命令写进 CLAUDE.md）
- [ ] 第1周：禁区写入仓库级硬约束（禁目录、危险命令）
- [ ] 第2周：按后果划 allow / deny / ask，Bash 单独规则
- [ ] 第2周：首批 ≤3 个 skill 上线，每个有 precondition / postcondition / 可验证输出
- [ ] 第2周：定义"完成但带已知问题"的允许条件
- [ ] 第3周：stop / post-tool-use hook 落地，记录 transcript + task output
- [ ] 第3周：stale memory 月度维护流程生效
- [ ] 第3周：基线复盘（Git diff / PR / CI）无缺口才考虑高阶审计
Gate：新人首次使用无需高手旁站，即视为制度成熟。
```

> [!question] 自测
> 团队落地最常见的失败原因是什么？
> → **不是因为 agent 不够强，而是因为起步时跳过了"最低边界"这一步。**

#### 8.3 CLAUDE.md 的价值，在于稳定、分层、少争议（p68）

**适合承载**：代码库级硬约束（禁止写某类目录、禁止危险命令）、统一验证口径（改完至少跑哪些检查）、协作纪律（不要覆盖用户未要求改动、不要在脏工作区擅自 reset）、输出风格（review 先报 findings 再报总结）。

**不适合堆进去**：频繁波动的临时流程、只有少量任务才用到的操作细节、本应沉淀成 command / skill / 脚本的步骤。

> [!warning] 写成百科全书的后果
> 团队成员搞不清哪些是**现行规则**、哪些是**半年前的残留**，系统也会学会**把过期规范当现行法律**。
> **团队 CLAUDE.md 的理想状态不是信息越多越好，而是内容稳定、几乎不需要争论。它更像地基，而不是公告栏。**

#### 8.4 复用的重点，先是验证定义，再是 skill 数量（p68）

> [!note] 最常见的失败**不在 prompt，不在 model，也不在 skill 数量**，而在团队对"完成"根本没有统一定义。
> 有人觉得能跑就行，有人觉得测试过一半就行，有人觉得模型解释得挺像样也行 —— 这样一来，再聪明的系统也只能学会**迎合最低标准**。

先把三件事写清楚：
1. 哪些任务必须有独立验证
2. 验证至少包含哪些动作（测试、运行、日志检查或人工验收）
3. 验证失败时能不能标记为"**已完成但带已知问题**"

> [!note] 落地优先级
> **先统一验证定义 → 再把高频流程沉淀成 skill 或命令 → 最后才考虑更复杂的自动化编排。**
> **skill 可以复制流程，但只有验证定义才能复制质量。**

#### 8.5 skill 更适合作为工作流模块来理解（p69）

两种走偏的误解：① 当成"长一点的 prompt 模板"；② 反过来神圣化成"组织制度切片"。**都不对。**

从实现看，`SkillTool` **不是提示词仓库**：匹配到必须调用、已加载不应重复加载、必要时还会在 forked sub-agent 里执行，**自带上下文边界和工具集合**。

> [!note] 做 skill 时必须先答的四条
> 1. 这个 skill 服务哪类任务
> 2. 默认能动哪些工具
> 3. 直接执行还是 fork 子代理
> 4. 调完留下什么**可验证结果**
>
> 答不出这四条，skill 很快退化成名字好听、内容冗长、谁也说不准实际做了什么的"**半自动口号**"。

#### 8.6 approval 的重点，是按风险分层（p69）

> [!note] 会做，不等于应该被允许做。代理每做一步都不只是技术动作，也是在**移动责任边界**。

按**后果**分层（不按工具名一刀切）：

| 风险层级 | 典型动作 |
|---|---|
| 较低 | 读文件、列目录、纯分析 |
| 明显更高 | 改工作区、改配置、执行写操作 |
| 再上一个等级 | 推 Git、打外网、访问敏感环境 |

> [!warning] 团队真正要控制的是**不可逆性和环境敏感度**，而不是按钮名称。

**审批规则模板（approval template）**：
```
// 模板: approval rule (参照 useCanUseTool 三值判定)
rule {
  name:        <短名>
  match:       { tool, args_pattern, cwd_scope }
  risk_tier:   read | write | irreversible      // 按后果，而非按工具名
  decision:    allow | deny | ask
  ask_to:      coordinator | reviewer | operator
  ttl:         session | turn | persistent
  audit:       transcript + PR comment + CI log
}
assert every irreversible action ⇒ decision ∈ {deny, ask}  # 不可逆必问
assert Bash compound commands > subcommand_cap ⇒ deny      # 复合命令不放行
assert ask never auto-escalates to allow                   # 三值不塌缩
```

#### 8.7 hook 是高级能力，通常不必作为第一步（p70）

`hooksConfigManager.ts` 暴露的生命周期事件：
```text
SessionStart / SessionEnd / SubagentStart / SubagentStop /
PreCompact / PostCompact / FileChanged / DirectoryChange
```

| hook 时点 | 可挂的制度 |
|---|---|
| instruction file 加载时 | 补充组织级上下文 |
| subagent 停止前 | 补一轮验证 |
| compact 前后 | 记录摘要 |
| session 结束时 | 归档或清理 |

> [!warning] 有用 ≠ 应该优先引入
> 对多数普通研发团队，第一步更常见是：仓库级说明文件、code review 规则、CI 和测试要求、少量高频命令或 skill。
> 只有当**使用规模、风险等级或合规要求继续上升**时，hook 才真正有价值；否则会带来新复杂度：**脚本没人维护、触发时机没人说清、调试成本反而比人工更高**。
> **hook 属于高级自动化接口，适合挂"时点动作"，更适合放在基础治理已经稳定之后再引入。**

#### 8.8 可复盘轨迹很重要，但要分清基线层和高阶层（p71）

| 层级 | 内容 | 定位 |
|---|---|---|
| **基线层** | Git diff / commit、PR 评论、CI 与测试日志、issue 与验收结论 | 多数团队本就有，**足够支撑日常复盘**，是必需品 |
| **高阶层** | transcript path、tool 调用记录、hook 事件、compact 前后摘要、子代理 usage 与状态变化 | 高风险 / 高规模 / 强合规团队的**增强项** |

> [!warning] 顺序不能反
> 很多团队连验证和 review 都没统一，过早追求全链路审计，治理会做成**高成本摆设**。
> **关键是先确认基线层没有缺口。**

#### 8.9 从源码里可以提炼出的第八个原则（p71）

> [!note] 第八原则
> **团队落地的关键，是先把可接受边界、验证标准和高频工作流稳稳固定下来。**

| 可迁移启发 | 说明 |
|---|---|
| 指令先分层 | 稳定规则和临时流程不要混在一起 |
| skill 沉淀高频工作流 | 前提是适用边界、工具范围、输出物清楚 |
| approval 按风险和环境分层 | 不必按工具名字粗暴切割 |
| hook 是高阶能力 | 应在基础治理稳住以后再引入 |
| 复盘轨迹分层建设 | 先保证基线层清楚，再决定是否上高阶审计 |

翻成团队可执行原则：先定义可接受使用范围再谈大规模推广；**先统一验证定义再扩 skill**；先用 review / CI / 最少说明文件把底线稳住，再引入 hooks 和复杂编排；任何自动化都要能解释做了什么，但**不必起手就追求全链路重审计**；目标不是制度越堆越多，而是**边界越清楚、系统越可承受**。

---

### 第 9 章 Harness Engineering 十条原则（p73）

> [!abstract] 本章主线
> 前面八章绕来绕去，无非在逼近一个事实：**模型不可靠，但系统仍然可以可靠**；前提是你别把可靠性寄托在模型身上，而要把它**做进 harness**。
> 一句话总纲：**Harness Engineering 关心的是：在模型并不可靠的前提下，系统仍然能表现出工程系统应有的行为。**

#### 9.1 把模型当不稳定部件，不要当同事（p73）

> 同事可以被信任地承担职责，**模型不能**。模型也许能像同事一样说话，但它不会自动获得同事那种**稳定性、责任感和持续判断力**。
> 越早承认这一点，系统就越早开始补上**权限、恢复、验证和回滚**。

#### 9.2 Prompt 是控制面的一部分（p73）

`system prompt` 用来定义**行为协议**。它与 runtime、tool schema、memory、hook 一起组成**控制平面**。
> 把 prompt 当人格设定，最后你会得到一个**很会表演、但不受约束**的系统。

#### 9.3 Query loop 才是代理系统的心跳（p73）

真正的 agent 依赖一段**持续的执行循环**：输入治理、流式消费、工具调度、恢复分支、停止条件，都是这个心跳的一部分。
> 没有 query loop 的系统，也许能做 demo，但**还谈不上运行时**。

#### 9.4 工具是受管执行接口（p74）

一旦模型开始碰 shell、文件系统、Git 和网络，问题就从"它会不会说"变成"**它会不会留下后果**"。
> 工具必须被**调度、被授权、被中断、被补账**。越危险的工具，越不能按普通能力对待。

#### 9.5 上下文是工作内存（p74）

> 能塞进上下文，**不等于应该塞进去**。长期规则、持久记忆、会话连续性和临时对话，应该分层治理。
> **compact 的目标是保住继续工作的语义底座。** 好的上下文管理，标准**不是"够多"，而是"可治理"**。

#### 9.6 错误路径就是主路径（p74）

`prompt too long`、`max output tokens`、中断、hook 回环、compact 自身失败 —— 这些都是长会话代理**迟早要面对的日常天气**。
> 恢复、熔断、限次、防死循环，必须在**设计时就存在**，而不是出问题以后再补。

#### 9.7 恢复的目标是继续工作（p74）

> 截断之后最好的动作，通常是**续写**；压缩失败时最重要的是**先让系统恢复呼吸**。
> **工程系统真正的礼貌，在于别把用户困在失败态里。**

#### 9.8 多代理的意义，是把不确定性分区（p74）

多代理会把研究、实现、验证、综合放进**不同职责容器**里。隔离状态，分离角色，最后由 coordinator 收束理解。
> **并行真正带来的价值，不是更快，而是让职责边界更清楚。**

#### 9.9 验证必须独立，不能让系统自己给自己打分（p74）

> 实现者天然倾向于相信自己的改动"差不多行了"，**模型更是如此**。
> 凡是重要任务，验证都应该成为**独立阶段**，最好还有独立角色。否则所谓"完成"，很快就会退化成"**已经写完并且我觉得没问题**"。

#### 9.10 团队制度比个人技巧重要（p75）

一个高手可以靠经验把代理驯服，**一个团队不行**。团队需要的是：分层 `CLAUDE.md`、明确 approval、可执行 skill、生命周期 hook、可追踪 transcript、统一验证定义。
> **只有把个人经验制度化，代理系统才可能成为组织能力，而不是个人把戏。**

#### 9.11 最后一句话（p75）

> [!note] 全书缩成一句
> **Harness Engineering 关心的是：在模型并不可靠的前提下，系统仍然能表现出工程系统应有的行为。**
> Claude Code 源码真正教人的，是这种**克制**：始终把不稳定性当**已知前提**，再围着这个前提设计 prompt、loop、tools、memory、compact、recovery、verification 和 team workflow。

> [!note] 三句话收尾
> **Harness 比激情重要，制度比聪明重要，验证比自信重要。**

---

## 附录

### 附录 A 检查清单：把原则落成能执行的约束（p76）

> [!abstract] 本章主线
> 原则如果不能落成检查清单，最后很容易只剩一些**听起来都对、却落不了地**的判断。
> 工程里很多进步，本来就靠**少犯重复错误**，而不只是靠灵感。

#### A.1 Agent Runtime 设计清单（p76）

- 是否存在明确的 **query loop**，而非把每轮调用都当作独立问答
- 是否有**跨轮状态对象**，明确记录恢复、预算、压缩、hook、turn 计数
- 是否把模型输出当**事件流**处理，而不只是当最终文案
- 是否能在中断时**补齐未完成的 tool result**，保持执行账本闭环
- 是否区分**完成、失败、恢复、继续**这些不同终止语义
- 是否为长会话设计了 **context budget**，而非只在超长时临场补锅

> [!warning] 判据
> 这些问题里有**两三个答不上来**，那么这个系统大概率还停留在"会做 demo"阶段，离"会跑工程流程"还有距离。

#### A.2 Prompt 设计清单（p76）

- 是否把**身份描述、行为规则、工具约束、输出纪律**分开组织
- 是否明确 prompt 的**优先级来源**（默认 / 项目 / 自定义 / 追加 / agent 专属）
- 是否把**危险动作、越权动作、验证纪律**写成明确规则，而非隐约暗示
- 是否避免让 prompt 承担**本该由 runtime 处理**的职责
- 是否允许团队稳定维护，而非每次修 bug 都往 prompt 里再塞一段话

> [!note] 最实用的判断标准
> **删掉某段 prompt 以后，系统行为会不会出现结构性变化？**
> 如果会，说明它真是控制面；如果不会，可能只是**装饰**。

#### A.3 Tool 与 Permission 设计清单（p77）

- 工具调用是否经过**统一调度**，而非让模型直接裸调
- 并发是否需要**显式证明安全**，而非默认允许
- 是否存在 **allow / deny / ask** 这样的权限语义分叉
- 高风险工具是否被当成**特例治理**，而非与普通工具一视同仁
- 是否能对**中断、fallback、sibling failure** 生成明确收尾语义
- 是否能记录工具执行因果链，避免出现**悬空 tool_use**

> [!warning] 一句诊断
> **如果你的 Bash 和 ReadTool 在治理上几乎一样，那通常说明风险理解得还不够。**

#### A.4 Context 治理清单（p77）

- 长期规则、长期记忆、会话连续性、临时对话**是否分层**
- 是否有明确**入口文件**和**正文文件**的区分，避免索引型文件不断膨胀
- 是否对 memory、session memory、skill 附件设 **token 预算**
- 是否**预留 compact 输出空间**，而非把窗口吃满再抢救
- compact 之后是否恢复**工作语义**（计划、技能、关键文件、工具状态）
- 是否对 **compact 自己失败**也准备了恢复策略

> [!note] 上下文治理做得好的系统，往往看起来**有点吝啬**。那种吝啬通常是**优点**，不是缺点。

#### A.5 Error Recovery 设计清单（p78）

> 错误恢复最怕两件事：**没有设计，和设计成死循环。**

- 可恢复错误是否**先进入恢复分支**，而非第一时间只展示给用户
- 恢复路径是否**分层**，先低破坏性，再高破坏性
- 是否有防止 **reactive compact、stop hooks、retry 相互咬住**的保护
- `max_output_tokens` 后是否**优先续写**，而非优先 recap
- 自动恢复是否有**计数、限次和熔断**
- 中断是否也被当作**需要语义收尾的失败态**

> [!note] 金句
> **一个不会收手的恢复系统，和一个不会恢复的系统一样危险，只是它危险得更勤奋一点。**

#### A.6 Multi-Agent 设计清单（p78）

- fork 时是否考虑 **prompt cache 共享**和 **cache-safe 参数一致性**
- 子代理默认是否**隔离 mutable state**
- 是否区分 **research、implementation、verification、synthesis** 角色
- coordinator 是否真正承担**综合理解**，而非只转发 worker 结果
- verification 是否**独立于** implementation
- agent 生命周期是否**可观测、可中止、可清理**
- 父 abort 是否能**传播到子代理**，防止孤儿任务残留

> [!warning] 一句诊断
> 如果一个系统号称 multi-agent，但所有 agent 都在做差不多的事，而且没人真正负责 **synthesis 和 verification**，那它通常只是在**把混乱扩成并行**。

#### A.7 Team 落地清单（p78）

> 团队推广时，最容易误判的一点，是**把个人熟练度误当成制度成熟度**。

- 是否已有分层 `CLAUDE.md`，且团队知道什么该写进去、什么不该写
- 是否**先统一验证定义**，再批量造 skill
- 是否按**后果和环境敏感度**划 approval 边界
- 是否把关键制度挂在**合适 hook 时点**，而非全塞进静态文档
- 是否保留 transcript、task output、hook event 等**复盘证据**
- 是否有对 **stale memory、过期规则、失效 skill** 的维护机制

> **一个团队真正能承受代理系统，往往是因为普通成员也能在制度内把它用对，而不只是依赖几个高手。**

#### A.8 Review 问题单（p79）

如果要 review 一个 AI coding agent 方案，直接追问这 8 个问题：

1. 哪些行为由 prompt 约束，哪些由 runtime 强制？
2. 模型误用工具时，**谁来拦？在哪里拦？**
3. 上下文何时压缩，压缩后如何恢复工作语义？
4. `prompt too long` 和 `max output tokens` 分别怎么恢复？
5. 中断后怎样保证 transcript 和工具结果一致？
6. 多代理里**谁负责 synthesis，谁负责 verification**？
7. 失败恢复有没有熔断和防死循环机制？
8. 团队如何审计代理做过什么、为什么这么做？

> [!warning] 判据
> 一个方案如果在这些问题上总回答"**到时候可以再加**"，通常说明它现在还没有真正设计运行时，只是**设计了一个乐观场景**。

#### A.9 最后一个清单（p79）

嫌前面都太长，至少记住这**六条先后**：

```text
先设计权限  再设计能力
先回滚      再自治
先验证      再交付
先上下文预算 再长期对话
先生命周期  再多代理
先制度      再指望团队熟练
```

> 做到这六条**未必立刻优秀**；做不到**大概率只是暂时没出事**。

#### A.10 实现种子（pseudocode stubs）（p79）

> 把前几章的几个骨架压成可直接抄写的起点，这里只保留**最小脊柱**。

##### A.10.1 queryLoop（骨架，引自第 3 章）（p80）

```
state = { messages, toolUseContext, autoCompactTracking, turnCount, transition }
while not done(state):
    govern_input(state)                 // memory / snip / collapse / autocompact
    events = stream_model(state)
    for e in events:
        if e.is(tool_use): schedule(e, state.toolUseContext)
        if e.is(api_error): return surface(e)
        if interrupted: drain_tools_with_synthetic_results(state); break
    state = advance(state, recover_if_needed(state))
assert state.turnCount monotonic ∧ every tool_use has tool_result
```

##### A.10.2 permission decision（骨架，引自第 4 章）（p80）

```
decision = hasPermissionsToUseTool(tool, input, ctx)
match decision:
    allow: exec(tool, input)
    deny:  reject(reason)
    ask:   route_to(coordinator | worker | classifier | interactive)
assert decision ∈ {allow, deny, ask}      # 三值不塌缩
assert ask never auto-escalates to allow  # 不可越权升级
```

##### A.10.3 forkAgent（骨架，引自第 7 章）（p80）

```
params = CacheSafeParams { systemPrompt, userContext, systemContext, toolUseContext, ... }
ctx = createSubagentContext(parent)       // mutable state isolated by default
hooks.fire(SubagentStart, { agent_id, agent_type })
defer hooks.fire(SubagentStop, { agent_transcript_path })
assert parent.abort ⇒ propagate(child.abort)
```

##### A.10.4 recoverFromError（骨架，引自第 6 章）（p80）

```
on recoverable_error(e):
    if e.is(prompt_too_long):
        if stagedCollapse > 0: recoverFromOverflow()
        elif not hasAttemptedReactiveCompact: tryReactiveCompact()
        else: surface(e); skip_stop_hooks()
    if e.is(max_output_tokens):
        if cap < MAX: raise(maxOutputTokensOverride); retry()
        else: append(meta_continue_msg); retry()
assert consecutiveFailures < MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES
```

---

### 附录 B 图示：把运行时骨架画出来（p82）

> [!abstract] 本章主线
> 有些东西画成图以后，读者会更快意识到：**Claude Code 是一套相当明确的状态机**，不只是"一团 prompt 加几个工具"。

#### B.1 图一：Claude Code 总体控制面（p82）

> [!warning] 画法纠正
> 不该画成"用户 → 模型 → 工具 → 输出"那种幼儿读物 —— 那种画法会把**真正重要的器官都藏起来**。

更合理的五层划分：

| 层 | 名称 |
|---|---|
| 1 | 用户交互层 |
| 2 | **控制面层** |
| 3 | 执行循环层 |
| 4 | 外部能力层 |
| 5 | 持久化与观测层 |

图的重点（不是把模块列全）：
- **模型不在最上层，也不在最底层**
- **模型只是 query loop 中的一环**
- 真正把系统绑在一起的，是**控制面和恢复面**

> [!info] 建议复习原书图表：第 83 页 - 图 9 Claude Code 总体控制面
> 一句话概括：该图以五层结构定位模型位置；核心结论是**模型位于执行循环层内部而非系统中心**，控制面与恢复面才是粘合剂。
> （注：语料中仅有图题，图像内容未提取，需回看原书。）

#### B.2 图二：Query Loop 主循环与恢复分支（p88）

对应图 10（p84，Query Loop 主循环）与图 11（p85，Query Loop 恢复分支）。

> [!info] 建议复习原书图表：第 84 页 - 图 10 Query Loop 主循环；第 85 页 - 图 11 Query Loop 恢复分支
> 一句话概括：两图把主循环与恢复分支拆开画；核心结论是**恢复分支不是异常旁路，而是主循环的既定出口之一**，停止条件必须区分完成/失败/恢复/继续。

#### B.3 图三：Tool Batch Ordering 与 StreamingToolExecutor（p88）

对应图 12（p86，Tool Batch Ordering）与图 13（p87，StreamingToolExecutor Lifecycle）。

> [!info] 建议复习原书图表：第 86 页 - 图 12 Tool Batch Ordering；第 87 页 - 图 13 StreamingToolExecutor Lifecycle
> 一句话概括：两图展示并发分批与流式执行器的状态流转；核心结论是**执行可并发但 contextModifier 必须按原始 block 顺序回放**，因果秩序优先于吞吐。

#### B.4 图四：Context Sources 与 Compact Rebuild（p88）

对应图 14（p89，Context Sources And Budget）与图 15（p90，Compact Rebuild Pipeline）。

> [!info] 建议复习原书图表：第 89 页 - 图 14 Context Sources And Budget；第 90 页 - 图 15 Compact Rebuild Pipeline
> 一句话概括：两图展示上下文来源的预算分配与压缩后重建流水线；核心结论是 **compact 是一次受控重启**，重建工作语义比写好摘要更重要。

#### B.5 图五：Coordinator-Worker Flow 与 Verification Separation（p88）

对应图 16（p91，Coordinator And Worker Flow）与图 17（p92，Verification Separation）。

> [!info] 建议复习原书图表：第 91 页 - 图 16 Coordinator And Worker Flow；第 92 页 - 图 17 Verification Separation
> 一句话概括：两图展示 coordinator 收束与验证角色分离；核心结论是**研究可委派、综合不可外包，实现与验证必须角色分离**。

#### B.6 图六：团队治理图（p88）

对应图 18（p93，团队治理图）。

> [!info] 建议复习原书图表：第 93 页 - 图 18 团队治理图
> 一句话概括：该图把 CLAUDE.md / approval / skill / hook / transcript 排进团队制度；核心结论是**先稳住可接受边界与验证定义，再谈 hook 与高阶审计**。

> [!warning] 语料缺失说明
> 附录 B 的 B.2–B.6 在原书中**只有图题与图注位置，正文无补充文字**；原书 p83–p93 的 10 张图（图 9–图 18）在语料中**仅保留标题，图像内容未提取**。复习时须回看原书 PDF 对应页。

---

### 附录 C 源码地图：本书各章主要依据哪些文件（p94）

> [!abstract] 本章主线
> 这份地图**不是完整索引**，只列与本书论点直接相关的主文件。
> **版权边界**：作用是说明分析依据来自哪些文件，而**不承诺随内容提供这些文件的正文内容**。仅保留必要的工程性引用、模块定位和结构分析，不附源码副本，不做大段实现转载。

#### C.1 第 1 章 为什么需要 Harness Engineering（p94）

核心文件：`src/constants/prompts.ts`、`src/utils/systemPrompt.ts`、`src/query.ts`、`src/services/tools/toolOrchestration.ts`、`src/tools/BashTool/prompt.ts`
论点来源：prompt 属于控制面组成部分而非人格包装 / **query loop 才是代理系统骨架** / 工具和 Bash 风险说明 harness 的必要性

#### C.2 第 2 章 Prompt 是控制面，不是人格装修（p95）

核心文件：`src/constants/prompts.ts`、`src/utils/systemPrompt.ts`、`src/utils/claudemd.ts`、`src/memdir/memdir.ts`、`src/constants/systemPromptSections.ts`、`src/main.tsx`
论点来源：system prompt 的分层拼装 / CLAUDE.md 与 memory 作为控制面输入 / 动态系统提醒与上下文注入

#### C.3 第 3 章 Query Loop：代理系统的心跳（p95）

核心文件：`src/query.ts`、`src/QueryEngine.ts`
论点来源：query loop 的状态机性质 / **输入治理先于模型调用** / 流式事件消费与恢复分支 / QueryEngine 对 conversation lifecycle 的所有权

#### C.4 第 4 章 工具、权限与中断（p95）

核心文件：`src/services/tools/toolOrchestration.ts`、`src/services/tools/toolExecution.ts`、`src/services/tools/StreamingToolExecutor.ts`、`src/hooks/useCanUseTool.tsx`、`src/utils/permissions/PermissionResult.ts`、`src/tools/BashTool/prompt.ts`、`src/tools/BashTool/bashPermissions.ts`
论点来源：并发安全与上下文顺序回放 / 工具执行包裹层 / **allow / deny / ask 权限语义** / streaming 工具中断与 synthetic result / Bash 的特殊高压治理

#### C.5 第 5 章 上下文治理：Memory、CLAUDE.md 与 Compact（p96）

核心文件：`src/utils/claudemd.ts`、`src/memdir/memdir.ts`、`src/services/SessionMemory/prompts.ts`、`src/services/compact/autoCompact.ts`、`src/services/compact/compact.ts`、`src/query.ts`
论点来源：CLAUDE.md 的分层发现和加载 / MEMORY.md 作为入口索引而非正文仓库 / session memory 的结构化连续性 / **autocompact 阈值、buffer 与 circuit breaker** / compact 后的工作语义重建

#### C.6 第 6 章 错误与恢复（p97）

核心文件：`src/query.ts`、`src/services/compact/autoCompact.ts`、`src/services/compact/compact.ts`、`src/services/api/withRetry.ts`
论点来源：withheld recoverable errors / prompt-too-long 的 collapse drain 与 reactive compact / max_output_tokens 的 escalate 与 resume / autocompact failure 熔断 / compaction 自身 PTL 重试

#### C.7 第 7 章 多代理与验证（p97）

核心文件：`src/utils/forkedAgent.ts`、`src/coordinator/coordinatorMode.ts`、`src/tasks/LocalAgentTask/LocalAgentTask.tsx`、`src/utils/hooks/hooksConfigManager.ts`、`src/skills/bundled/verify.ts`、`src/memdir/memoryTypes.ts`
论点来源：forked agent 的 cache-safe 参数与状态隔离 / coordinator 的 synthesis 责任 / verification 独立成阶段 / subagent lifecycle hook / task cleanup 与父子 abort 传播 / **对 stale memory 的 verify discipline**

#### C.8 第 8 章 团队落地（p98）

核心文件：`src/utils/claudemd.ts`、`src/tools/SkillTool/prompt.ts`、`src/tools/SkillTool/SkillTool.ts`、`src/utils/forkedAgent.ts`、`src/utils/hooks/hooksConfigManager.ts`、`src/main.tsx`
论点来源：团队 CLAUDE.md 的分层稳定性 / **skill 作为制度切片而非 prompt 收藏夹** / approval 边界与 allow rules / hook 生命周期治理 / session startup 与 instructions / skill loading

#### C.9 第 9 章 十条原则（p98）

第 9 章**并非直接从单一文件推出**，它是对前面所有章节的压缩。依据就是全书已使用过的核心模块共同呈现的系统结构：

```text
prompt assembly / query loop / tool orchestration / permission model
context governance / recovery system / multi-agent orchestration / team governance hooks
```

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Harness 的定义是什么？为什么说"没有约束的能力只会扩大事故半径"？
> 2. 全书的基本立场是哪一句话？（Prompt 决定…Harness 决定…）
> 3. 第 1 章说的五层 Harness 分别是什么？各对应哪个源码文件？
> 4. 控制平面的三条硬约束（invariants）是什么？破坏任一条会怎样？
> 5. prompt 优先级链的 5 个来源顺序是什么？proactive mode 的特例是什么？
> 6. `buildEffectiveSystemPrompt()` 的三条 assert 分别是什么？
> 7. `queryLoop()` 的 9 个状态字段有哪些？三条 assert 是什么？
> 8. 输入治理在模型调用之前的 8 个步骤及对应源码行号是什么？
> 9. 停止条件矩阵中，`stop hook block + PTL 再现` 这一行的前置状态和下一步是什么？
> 10. QueryEngine 的源码原句是什么？一个 QueryEngine 对应几个 conversation？
> 11. 权限判定为什么必须是 allow/deny/ask 三值？`ask` 会路由到哪四个目标？
> 12. 并发执行时为什么 `contextModifier` 要先缓存再按原始 block 顺序回放？
> 13. Bash 的三层治理分别在哪三个源码位置？subcommand 上限在哪一行？
> 14. 7 个上下文预算阈值的**名称和数值**分别是多少？（入口行数/字节、session 单节/总量、compact 预留、缓冲、连续失败熔断）
> 15. `MEMORY.md` 为什么必须是索引而不是正文？超限后系统做什么？
> 16. compact 成功后要执行哪 8 类重建动作？"per-skill truncation beats dropping" 是什么意思？
> 17. `withheld` 逻辑识别哪三类 recoverable errors？PTL 的两层恢复顺序是什么？
> 18. death spiral 的路径是什么？系统用什么机制打断它？
> 19. max_output_tokens 的两层恢复分别是什么？meta user message 的内容要点是什么？
> 20. 熔断的 5 条 invariants 是什么？`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` 等于几？
> 21. `CacheSafeParams` 包含哪 5 项？为什么不能随便改 `maxOutputTokens`？
> 22. `createSubagentContext()` 默认隔离哪 5 项？哪些可以显式 opt-in 共享？
> 23. coordinator 的四项职责是什么？"Always synthesize" 禁止做什么？
> 24. verification 的四条源码要求是什么？为什么不能让实现者自证？
> 25. 子代理生命周期失败矩阵中，child crash 且 exit code 2 时的下一步是什么？
> 26. 团队落地起步的"四件事"是什么？三周 checklist 的 Gate 是什么？
> 27. 团队复用的正确顺序是什么？（验证定义 vs skill 数量）
> 28. approval 的三个风险层级分别对应什么动作？审批规则模板的三条 assert 是什么？
> 29. 复盘轨迹的基线层和高阶层分别包含什么？为什么不能反过来建？
> 30. 十条原则（9.1–9.10）分别是什么？全书最后一句话是什么？
> 31. A.9 "最后一个清单" 的六条先后是什么？
> 32. 附录 B 五层总体控制面是哪五层？模型在第几层？

> [!tip] 高频数字速记
> ```
> MAX_ENTRYPOINT_LINES                    200
> MAX_ENTRYPOINT_BYTES                    25_000
> MAX_SECTION_LENGTH                      2_000
> MAX_TOTAL_SESSION_MEMORY_TOKENS         12_000
> MAX_OUTPUT_TOKENS_FOR_SUMMARY           20_000
> AUTOCOMPACT_BUFFER_TOKENS               13_000
> MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES    3
> 首批 skill 数量                          ≤3
> ```

> [!warning] 复习时最容易混淆的三组概念
> 1. **prompt 的 proactive mode 特例是"叠加"而非"替换"** —— 与默认链的"整段替换"相反。
> 2. **compact 不是摘要而是"受控重启"** —— 摘要只是中间产物，重建工作语义才是目的。
> 3. **autocompact 的熔断阈值是 3，但"每回合一次"限制的是 reactive compact** —— 两者是不同的限流机制，不要混为一谈。

> [!info] 原文一致性说明
> 原书第 6 章正文提到 PTL 恢复：`src/query.ts:1065` 往后先判 withheld，`:1086–1116` 走 collapse，`:1119–1166` 走 reactive compact；第 3 章 3.6 节对同一流程的行号描述一致，**未发现矛盾**。
> 原书 TOC 中第 3 章标题为「Query Loop」，附录 C 中写作「Query Loop：代理系统的心跳」，第 3 章正文页眉为「QUERY LOOP」，属标题详略差异，**非内容矛盾**。

## 相关笔记

- **Harness Engineering**
- [[Claude Code]]
- [[Agent]]
- **System Prompt**
- **Query Loop**
- **控制平面**
- **Prompt Caching**
- [[上下文窗口|Context Window]]
- **Compact**
- [[Subagent]]
- [[工具调用|Tool Calling]]
- **Permission**
- **多代理系统**
- [[CLAUDE.md]]
- **Hook**
- [[Skills|Skill]]
- **Circuit Breaker**
- **Verification**


