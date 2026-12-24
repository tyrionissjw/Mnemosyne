---
title: "热点加餐｜Harness 架构深度解析-Claude Code 工程化实战-极客时间"
source: "热点加餐｜Harness 架构深度解析-Claude Code 工程化实战-极客时间.pdf"
author: "黄佳"
tags:
  - AI
  - Claude Code
  - 复习笔记
date: 2026-09-22
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 9057
---

# 热点加餐｜Harness 架构深度解析

> [!abstract] 全文主线
> 这一讲回答一个根本问题：**Claude Code 本身是什么？**
> 答案不是"模型"、也不是"命令行工具"，而是 [[Agent Harness|Harness]] —— 包裹在 [[LLM]] 外面的**智能体编排框架**。
> 全文按 8 步推进：① 定义 Harness → ② 拆五组件 → ③ **Agentic Loop** 心脏 → ④ 内置工具（少而精）→ ⑤ [[上下文工程]]（最被低估）→ ⑥ 开源真相 → ⑦ **Claude Agent SDK** → ⑧ 2026 = Harness 之年。
> **最终结论（必须背下来）**：`Agent = Model + Harness`；同一模型在不同 Harness 中的表现差距，**远大于**不同模型在同一个 Harness 中的差距 → **理解 Harness 比理解模型更重要**。

> [!tip] 本篇定位与复习建议
> - 这是整门课的**收口加餐**：前面学的 [[CLAUDE.md]]、[[Skills]]、[[Hooks]]、[[MCP]]，本质都是在**调教 Harness**。
> - 复习优先级：五组件（Tools / Context / Memory / Hooks / Permissions）> **Agentic Loop** > 上下文压缩 > 生态格局。
> - 面试向：能用一句话说清"为什么同一个 Claude Sonnet，走 API 和走 [[Claude Code]] 差距那么大"。

---

## 1 引子：同一个模型，为什么表现天差地别

> [!note] 核心问题（原文提出的两个等价问题）
> 1. "为什么说 Claude Code 最懂工程？"
> 2. "Claude Code 为什么强，究竟强在哪里？"

**观察事实**：同一个 `Claude Sonnet` 模型 ——
- 直接调 **Anthropic API** → 表现一般；
- 通过 **[[Claude Code]]** 调用 → 表现好得多。

| 对比项 | 结论 |
|---|---|
| 差异来自模型本身？ | **否**，模型是同一个 |
| 差异来自 API 协议？ | **否** |
| 差异来自哪里 | 来自包裹模型的那层 [[Agent Harness|Harness]] |

> [!warning] 易错点：三个"不是"
> Claude Code **不是** Claude 模型（模型是 Anthropic 的 API，任何人都能调）；
> Claude Code **也不是**"一个简单的命令行工具" —— 如果只是 CLI 壳，不可能带来数量级的能力差距。

---

## 2 什么是 Harness

### 2.1 Anthropic 官方定义（必背原文）

> [!note] 官方原句（英文）
> ```
> Claude Code serves as the agentic harness around Claude: it provides the
> tools, context management, and execution environment that turn a language
> model into a capable coding agent.
> ```

中译：**Claude Code 是一个智能体编排框架，包裹在 Claude 模型外面。它提供工具、上下文管理和执行环境，把一个语言模型变成一个有能力的编码 Agent。**

官方定义里的**三个关键词**：

| 关键词 | 它给了模型什么 |
|---|---|
| **工具（Tools）** | 读文件、写代码、搜代码库、在终端执行命令 |
| **上下文管理（Context management）** | 决定模型每轮能看到什么、知道什么 |
| **执行环境（Execution environment）** | 支撑工具真正落地运行的沙箱/运行时 |

> [!note] 一句话形象化
> 没有 Harness，Claude 就是**一个只会说话的大脑** —— **有智力，没有手脚**。

### 2.2 业界共识（更完整的定义）

> [!note] Agent Harness 通用定义
> ```
> Agent Harness = 包裹 LLM 的运行时基础设施，管理
>   ① 工具调度（tool orchestration）
>   ② 上下文工程（context engineering）
>   ③ 安全执行（safe execution）
>   ④ 状态持久化（state persistence）
>   ⑤ 会话连续性（session continuity）
> LLM 只负责推理决策。
> ```

> [!warning] 原文表述差异（不算矛盾，但要注意口径）
> - 官方定义列 **3 个**关键词：工具 + 上下文管理 + 执行环境。
> - 业界共识列 **5 个**职责（多了状态持久化、会话连续性）。
> - 本讲"总结"里又写成 **4 个**：`Harness = 工具 + 上下文管理 + 执行环境 + 权限控制`（多了 Permissions）。
> → 三者口径不同，**回答时说明取哪种口径**，别混着背。

---

## 3 Harness 的五组件：`Agent = Model + Harness`

> [!abstract] 架构事实
> **模型不直接接触外部世界**，所有交互都通过 Harness 的组件中转 —— **Harness 是模型和现实之间的唯一接口**。

> [!info] 建议复习原书图表：五组件架构图
> 一句话概括：**Model（蓝色芯片图标）在最中心，五个组件环绕，整体被一个名为 Harness 的边框包裹**；
> 核心结论是**空间关系即架构关系** —— 模型居中且被完全包围，意味着它对外部世界零直连。

### 3.1 五个组件逐一拆解

| 组件 | 原文比喻 | 职责 | 关键实现/例子 |
|---|---|---|---|
| **Tools（工具）** | 模型的**手脚** | 赋予模型与文件系统、终端、网络交互的能力 | `Read` / `Write` / `Edit` / `Bash` / `Grep` …… |
| **Context（上下文）** | 模型的**记忆加载器** | 决定模型看到什么、知道什么；含**主动的压缩与重注入**策略 | [[CLAUDE.md]]、系统提示词、对话历史、工具定义 |
| **Memory（记忆）** | 模型的**长期存储** | 跨会话持久化偏好、项目规则、历史决策 | **显式记忆** = [[CLAUDE.md]]；**隐式记忆** = 自动记忆 `~/.claude/memory/` |
| **Hooks（钩子）** | 模型的**神经反射** | 事件驱动，在工具执行**前后**触发自定义逻辑，**不需要模型决策就自动发生** | 保存文件前自动格式化；提交前自动跑 lint |
| **Permissions（权限）** | 模型的**安全围栏** | 决定哪些工具自由用、哪些要人工审批、哪些完全禁止 | Harness 的安全底线 |

> [!note] 没有 Memory 会怎样
> **每次对话都从零开始。** 这是"有 Harness"和"Harness 带 Memory"的区别。

### 3.2 五组件不是孤立的（协同关系）

> [!note] 组件间数据流（考试常考）
> 1. **Tools 的执行结果 → 变成 Context 的一部分**（工具产出回注上下文）
> 2. **Hooks 在 Tools 执行前后触发**（前置/后置拦截）
> 3. **Permissions 决定哪些 Tools 可以被调用**（门控）
> 4. **Memory 跨会话保留 Context 中的关键信息**（沉淀）

> [!warning] 结论
> 五个组件**构成协同运转的系统，少了任何一个，Agent 的能力都会大打折扣**。

> [!info] 建议复习原书图表：Harness 在系统中的层级位置图
> 原文标注该图展示 Harness 在整个系统中的层级位置；**语料未提供图内文字**，复习时对照原 PDF 图 —— 记住层级次序即可：底层模型 API → Harness（五组件）→ 上层交互表面（CLI / IDE / SDK）。

---

## 4 **Agentic Loop** —— Harness 的心脏

> [!abstract] 一句话
> 如果 Harness 是一台机器，**Agentic Loop 就是它的发动机**。Claude Code 的全部运转，归根到底就是**一个循环**。

### 4.1 循环的四步

$$
\text{推理} \xrightarrow{①} \text{工具调用} \xrightarrow{②} \text{结果回注} \xrightarrow{③} \text{继续推理} \xrightarrow{④} \cdots
$$

| 步骤 | 动作 |
|---|---|
| ① | 模型思考，决定要不要用工具 |
| ② | 调用工具 |
| ③ | 工具结果回注上下文 |
| ④ | 带着结果继续推理 → 回到 ① |

> [!note] 关键点：模型**不是**一次性给出最终答案
> 原文描述的典型链条：
> `读一个文件` → `看完结果后决定再搜索一下` → `搜索完又决定编辑某行代码` → `编辑完再运行测试`
> **每一步都是一次循环**；一个复杂任务可能跑**几十轮**循环。

> [!warning] 原文关键信息：step ② 与 step ④ 之间的循环是核心
> 进步/涌现就发生在这段"调用—回注—再推理"的闭环里。把它讲成"模型调一次工具"是错的。

### 4.2 循环何时结束（两个终止条件）

| # | 终止条件 | 机制细节 |
|---|---|---|
| 1 | **模型主动停止** | Claude 认为任务完成，生成**纯文本**回复，**不再请求工具调用**；API 返回 `stop_reason: "end_turn"` |
| 2 | **达到最大轮次** | Harness 设置 `--max-turns` 限制，**防止无限循环** |

```bash
# 最大轮次是 Harness 层（不是模型层）的护栏
claude -p "..." --max-turns 20
```

> [!note] API 返回体里的判据要背
> `stop_reason: "end_turn"` —— 这是判断"模型认为干完了"的信号；出现 `tool_use` 则说明还要继续跑循环。

---

## 5 内置工具 —— Harness 的手脚

> [!abstract] 一句话
> **Agentic Loop** 是引擎，**工具是车轮**。

### 5.1 规模与覆盖范围

| 项目 | 数值/内容 |
|---|---|
| 内置工具数量 | **20+ 个左右** |
| 覆盖的软件工程**五个原子操作** | **读（Read）、写（Write/Edit）、执行（Bash）、联网（WebFetch/WebSearch）、编排（Task/Sub-Agent）** |

### 5.2 设计哲学：少而精

> [!note] 核心论断
> Claude Code **没有**内置重构工具、测试工具、部署工具……它只给**最基础的原语**。

| 能力 | 由哪些原语**组合涌现** |
|---|---|
| 重构 | `Read` + `Edit` + `Bash` |
| 测试 | `Bash` + `Read` |
| 部署 | `Bash` |

> [!note] 类比（背这句）
> 就像**计算机只需要几条指令就能图灵完备** —— Harness 不需要为每种场景造一个工具，只需**确保基础工具的组合空间足够大**。

### 5.3 **Bash 逃逸舱**：唯一的例外

> [!warning] 反直觉但极其重要
> **`Bash` 是一个图灵完备的逃逸舱。** 通过它 Claude 可以：`安装依赖 / 运行测试 / 调用 API / 操作数据库`。
> 推论：**Claude Code 的能力上限，理论上等于操作系统的能力上限。**
> 也正因如此，**Harness 才必须有权限控制**（Permissions 存在的根本原因）。

---

## 6 [[上下文工程]] —— 被忽视的关键能力

> [!abstract] 一句话
> 大多数人讨论 Agent 框架只关心**工具和循环**；但 **Harness 最精巧的部分其实是上下文管理**。

### 6.1 为什么必须管理

| 事实 | 数值 |
|---|---|
| Claude 上下文窗口 | **200K tokens**（有限） |
| 一个真实编码任务 | 读 20 个文件 + 搜索 50 次 + 执行 30 条命令 |
| 后果 | 对话历史迅速膨胀到**几十万 tokens** → **要么爆窗口，要么模型开始"遗忘"早期信息** |

### 6.2 自动压缩机制

> [!note] 触发阈值（数字必背）
> 当对话历史接近上下文窗口的 **92%** 时，Harness 触发一次压缩操作。

```
对话历史（180K tokens）
   │
   ▼ 压缩触发
┌────────────────────────────┐
│ 保留：最近的消息（完整）      │
│ 压缩：早期消息 → 摘要        │
│ 重注入：CLAUDE.md 内容       │
│ 重注入：系统提示词            │
│ 重注入：工具定义              │
└────────────────────────────┘
   │
   ▼
压缩后对话历史（~80K tokens）
   │
   ▼ 继续工作
```

| 项 | 处理策略 |
|---|---|
| 最近的消息 | **完整保留** |
| 早期消息 | 压缩为**摘要** |
| [[CLAUDE.md]] 内容 | **压缩后重新注入** |
| 系统提示词 | **压缩后重新注入** |
| 工具定义 | **压缩后重新注入** |

> [!warning] 高频考点：CLAUDE.md 为什么那么"持久"？
> **不是因为模型记住了它，而是 Harness 在每次压缩后都重新塞给模型。**
> 这条解释了为什么项目规则写进 [[CLAUDE.md]] 就一定生效 —— 它属于"不可被压缩掉的三件套"之一。

---

## 7 开源还是闭源？一个被误解的事实

> [!abstract] 一句话：**Claude Code 不是开源软件，它是专有软件。**

| 证据 | 内容 |
|---|---|
| GitHub 仓库 | `github.com/anthropics/claude-code` |
| Stars | 截至 **2026 年 3 月 81K+** |
| LICENSE 原文 | `© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service.` |

### 7.1 仓库里有什么 vs 没有什么

| 仓库里**有** | 仓库里**没有**（已编译，源码不可见） |
|---|---|
| 安装脚本 | 核心 **Agentic Loop** |
| 插件模板 | **工具执行引擎** |
| GitHub Action | **上下文管理器** |
| 文档 | —— |
| 示例配置 | —— |

> [!note] 分发形式
> Harness 核心代码以**编译后的 npm 包 `@anthropic-ai/claude-code`** 分发。

> [!info] 时间线事件
> **2026 年 1 月**，GitHub issue **#22002** 请求将 Claude Code CLI 以 Apache 2.0 / MIT 开源；**截至目前仍为 "Open" 状态（未解决）**。

---

## 8 **Claude Agent SDK** —— 可编程的 Harness

> [!abstract] 一句话
> CLI 不开源没关系；**Anthropic 在 2025 年发布了 Claude Agent SDK** —— 一套**可编程的 Harness 接口**。

### 8.1 SDK 提供什么 vs 与 CLI 的区别

| 维度 | [[Claude Code]] CLI | **Claude Agent SDK** |
|---|---|---|
| 面向 | **终端用户**的交互式产品 | **开发者**的编程库 |
| 共有能力 | **完全相同的** **Agentic Loop**、内置工具、上下文管理、权限系统、[[Hooks]]、**Sub-Agent** 支持、[[MCP]] 集成 | 同左 |
| 产物形态 | 开箱即用的 CLI | 可嵌入自有产品 / 工作流 / CI-CD 的定制 Agent |

> [!note] 类比（背这句）
> **Claude Code 是一辆出厂配置的整车；Agent SDK 是发动机总成** —— 你可以把它装进任何车身里。

### 8.2 安装

```bash
# TypeScript 版本
npm install @anthropic-ai/claude-agent-sdk
# Python 版本
pip install claude-agent-sdk
```

### 8.3 最小可用代码（原样保留）

```python
from claude_agent_sdk import AgentClient
client = AgentClient(api_key="...")
# 创建一个有工具能力的 Agent
result = client.run(
   prompt="审查这个 PR 的安全问题",
   tools=["Read", "Grep", "Glob", "Bash"],
   max_turns=20,
   allowed_tools={"Bash": ["npm test", "npm run lint"]}
)
print(result.text)
```

> [!warning] 考点：这段 demo 代码里同时出现了三个 Harness 概念
> - `tools=[...]` → **工具调度**
> - `max_turns=20` → **Agentic Loop 的终止护栏**（呼应第 4.2 节 `--max-turns`）
> - `allowed_tools={"Bash": ["npm test","npm run lint"]}` → **Permissions 白名单**，且专门针对 **Bash 逃逸舱** 做命令级收敛

---

## 9 第三方 Harness 的崛起与冲突

> [!abstract] 一句话
> Claude Code 证明了 **`模型 + Harness = 10× 生产力`**，于是大量第三方涌进来自建 Harness。

### 9.1 OpenCode（原 SST）：最成功的第三方 Harness

| 指标 | 数值（截至 2026 年 3 月） |
|---|---|
| Stars | **119K**（**超过 Claude Code 本身**） |
| 月活 | **65 万+** |
| 架构 | **Client-Server 架构**，解决 Claude Code 的 **"单表面"局限** |
| 共享同一后端的表面 | **TUI / 桌面 App / IDE 插件 / Slack 机器人** |

### 9.2 2026 年 1 月的封堵事件

> [!warning] 争议事件（必背因果）
> **2026 年 1 月，Anthropic 封堵了第三方工具通过消费者 OAuth Token 调用 Claude API 的通道。**
> - 直接影响：**OpenCode、Cursor、Windsurf** 等工具的用户
> - 封堵前：可用 **Claude Pro 订阅的 Token** 在第三方工具里用 Claude
> - 封堵后：**必须购买独立的 API Key**

### 9.3 生态的核心张力

| 一方诉求 | 具体内容 |
|---|---|
| **模型提供商**（Anthropic） | 希望**控制 Harness 层** —— 因为 **Harness 决定了 API 调用量和用户体验** |
| **第三方 Harness** | 希望**模型层是可替换的商品** —— 这样它们才能建立**独立的价值** |

> [!info] 建议复习原书图表：Harness 生态格局表
> 原文标注梳理了"当前的 Harness 生态格局（截止 2026-03-31）"，但**表格正文未在语料中提取出来 → 原文此处内容缺失**，需对照原 PDF 补齐具体厂商条目。

---

## 10 为什么 2026 年是 Harness 之年

> [!abstract] 一句话
> **2025 年的关键词是 Agent；2026 年的关键词是 Agent Harness。**

> [!note] 最核心的不等式（背下来）
> **同一个模型在不同 Harness 中的表现差距，远大于不同模型在同一个 Harness 中的差距。**
> → **Harness 比模型更重要。**

### 10.1 前提：模型正在商品化

模型本身**正在商品化** —— `Claude` / `GPT` / `Gemini` / `DeepSeek` 的**能力差距在缩小**。

### 10.2 三个佐证数据点

| # | 数据点 | 说明 |
|---|---|---|
| 1 | **Claude Code 在 2025 年 11 月达到 10 亿美元年化收入** | 这是**一个 Harness 产品的收入，不是模型本身的收入** |
| 2 | **Anthropic 在 2026 年 3 月收购 Bun（JavaScript 运行时）**，明确表示要加强 Claude Code 的基础设施 | **收购一个运行时来加强一个 Harness** ⇒ Anthropic 把 Harness 视为**战略级资产** |
| 3 | GitHub 上以 `harness` 为关键词的新仓库数量，在 **2026 Q1 翻了三倍** | 开源社区出现了 **"Agent Harness" 作为独立品类** |

> [!info] 外部佐证（参考资料里给出）
> LangChain **Deep Agents**（开源 Harness 实现）：**仅调 Harness 就让 Terminal Bench 提升 13.7 分**。

### 10.3 对开发者意味着什么

> [!note] 结论三连
> 1. **理解 Harness 比理解模型更重要。**
> 2. 模型能力由 Anthropic/OpenAI 决定 —— **你无法改变**。
> 3. 但 **Harness 的配置全在你手中**：[[CLAUDE.md]] 怎么写、工具权限怎么设、[[Hooks]] 怎么接、[[MCP]] 怎么连。
> → **前面学的每一讲，本质上都是在调教 Harness。**

---

## 11 动手验证：感受 Harness 的存在

> [!tip] 复现方式：同一个任务，走两条路对比

| 路线 | 命令 | 结果 |
|---|---|---|
| **无一：裸 API**（无 Harness） | `curl https://api.anthropic.com/v1/messages ...` | 只能**告诉你"你可以用 grep 命令来搜索"** —— **没有手脚，只能说** |
| **无二：[[Claude Code]]**（有 Harness） | `claude -p "..." --output-format text` | **直接执行 Grep 工具**搜索 TODO，返回完整的**文件名、行号、上下文** |

```bash
# 方式一：裸 API 调用（没有 Harness）- 你可以换成Deepseek或GPT等任何模型
curl https://api.anthropic.com/v1/messages \
 -H "x-api-key: $ANTHROPIC_API_KEY" \
 -H "content-type: application/json" \
 -H "anthropic-version: 2023-06-01" \
 -d '{
   "model": "claude-sonnet-4-6-20260320",
   "max_tokens": 1024,
   "messages": [{"role":"user","content":"找出当前目录下所有 TODO 注释并列出文件名和行号"}]
 }'
# 方式二：通过 Harness（Claude Code）
claude -p "找出当前目录下所有 TODO 注释并列出文件名和行号" --output-format text
```

> [!note] 实验结论
> **同一个大脑，有没有 Harness，结果天壤之别。**

---

## 12 总结（原文 6 条要点，逐条展开）

| # | 要点 | 关键展开 |
|---|---|---|
| 1 | **Harness = 工具 + 上下文管理 + 执行环境 + 权限控制** | 它把模型的**智力转化为行动力** |
| 2 | **Agentic Loop 是 Harness 的心脏** | "推理 → 工具调用 → 结果回注 → 继续推理" 是所有复杂行为的**涌现基础** |
| 3 | **20+ 个内置工具覆盖 5 个原子操作**（读、写、执行、联网、编排） | **少而精**的设计让**组合空间最大化** |
| 4 | **上下文管理是被低估的关键能力** | **自动压缩 + CLAUDE.md 重注入**，确保长任务中不丢关键信息 |
| 5 | **Claude Code 不是开源软件**，核心 Harness 以编译后 npm 包分发 | **Agent SDK** 提供可编程的 Harness 接口 |
| 6 | **2026 年是 Harness 之年** | 同一模型在不同 Harness 的差距 > 不同模型在同一 Harness 的差距 |

> [!warning] 口径提醒（原文小结与正文的小出入）
> 正文引官方定义时是 **3 个关键词**（工具 / 上下文管理 / 执行环境），小结里写成 **4 项**（多了权限控制）。二者不冲突但**口径不同**，答题时说明依据哪种口径。

---

## 13 思考题（原文 3 题，自测用）

> [!question] 思考题 1
> 若要为团队定制一个 Harness（如专用于**数据分析**），你会**保留** [[Claude Code]] 的哪些内置工具、**去掉**哪些、**新增**哪些？为什么？

> [!question] 思考题 2
> 上下文压缩策略是"**摘要早期消息 + 重注入 CLAUDE.md**"。它的**局限性**是什么？在**什么场景**下会出问题？

> [!question] 思考题 3
> 从商业角度看，Anthropic"**开放 Agent SDK、封闭 Claude Code CLI**"的策略是否合理？如果你是 Anthropic 的**竞争对手**，你会怎么应对？

---

## 14 参考资料（原文三层分级，原样索引）

> [!tip] 一手资料优先
> 作者多次强调"**一手资料的重要性**"。

### 14.1 Tier 1：AI 实验室一手资料

> [!warning] 原文此处缺失
> 语料中 Tier 1 只列出了 **Anthropic**、**OpenAI** 两个条目**名称**，其下具体文档链接/标题**未在抽取文本中给出**。

### 14.2 Tier 2：学术论文

> [!note] 核心论文
> **Building Effective AI Coding Agents（arXiv 2603.05344）**
> - 贡献：**学术界对 Harness 概念的首次严肃形式化** —— **`scaffolding vs harness` 的边界定义是本文最大贡献**
> - 分界线：**以"首次 prompt"为界** —— **之前是 scaffolding（搭脚手架）**，**之后是 harness（操控）**
> - 作者评价：这个定义**简洁有力，应该成为行业标准**

### 14.3 Tier 3：行业内高影响力文章

| 来源 | 篇目 | 一句话要点 |
|---|---|---|
| Anthropic 官方 | *Effective Harnesses for Long-Running Agents* | 官方定义 harness 架构；**Initializer + Coding Agent 两阶段设计** |
| Anthropic 官方 | *Building Effective Agents*（2024.12） | 行业奠基文章；**Workflow vs Agent 的区分**，Harness 概念前身 |
| Anthropic 官方 | *Building Agents with the Claude Agent SDK* | Agent SDK 官方文档，**暴露 Claude Code 内部的 Agent Loop** |
| Anthropic 官方 | *Harness Engineering*（2026.2） | 正式提出 "**harness engineering**" 概念；**~1500 自动化 PR** |
| OpenAI 侧 | *Unrolling the Codex Agent Loop* | Codex CLI agent loop 详解 |
| OpenAI 侧 | *Unlocking the Codex Harness* | Codex harness 的 **App Server 层**实现 |
| Simon Willison | *How Coding Agents Work* | 提出经典定义："**Coding agent = harness for LLM**" |
| Inngest | *Your Agent Needs a Harness, Not a Framework* | 重点看 **Harness vs Framework 的区分** |
| Swyx / Latent Space | *Is Harness Engineering Real?* | 行业讨论；核心观点：**竞争优势在 Harness 而非 Model** |
| LangChain | *Deep Agents (GitHub)* | 开源 Harness 实现；**仅调 Harness 就让 Terminal Bench 提升 13.7 分** |
| Lilian Weng | *LLM Powered Autonomous Agents*（2023） | 奠基综述；**虽未用 "harness" 一词但定义了同一架构** |
| Parallel.ai | *What is an Agent Harness* | 最佳独立解释文；定义 **Harness 6 大组件**，区分 **Harness / Framework / Orchestrator** |

> [!info] 术语对照口径（三处定义互不一致，注意别混）
> - 本讲：Harness 五组件 = **Tools / Context / Memory / Hooks / Permissions**
> - Parallel.ai：Harness **6 大组件**（语料未展开具体 6 项）
> - 官方定义：3 个关键词（工具 / 上下文管理 / 执行环境）
> → 组件划分尚无统一标准，**答题时明确自己采用哪套**。

> [!info] 语料说明
> 本 PDF 语料仅含 1 处页码标记（`PAGE 1`），**正文多张架构图（五组件图、层级图、Agentic Loop 图、生态格局表）的文字内容未被提取**，故本文标题未带页码；建议复习时对照原 PDF 看图。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. 说出 Anthropic 官方对 Claude Code 的英文原句定义，及其**三个关键词**。
> 2. 官方 3 关键词 / 业界共识 5 职责 / 小结 4 项，三处口径分别是什么？
> 3. Harness 五组件是哪五个？各自对应的比喻是什么？（手脚/记忆加载器/长期存储/神经反射/安全围栏）
> 4. 五组件之间的四条协同关系分别怎么流动？少了任一个会怎样？
> 5. **Agentic Loop** 四步是什么？关键循环发生在哪两步之间？
> 6. 循环的两个终止条件分别是什么？API 侧用什么字段判断"模型认为完成了"？
> 7. 防止无限循环的 Harness 参数叫什么？demo 代码里给的值是多少？
> 8. 内置工具有多少个？覆盖哪 5 个原子操作？
> 9. "重构/测试/部署"分别由哪些原语组合涌现？这套设计叫什么哲学？
> 10. 为什么说 `Bash` 是图灵完备的逃逸舱？它和 Permissions 的因果关系是什么？
> 11. Claude 上下文窗口多大？压缩触发阈值是多少？压缩后被重注入的三样东西是什么？
> 12. 为什么 CLAUDE.md 里写的东西那么"持久"？（答案：不是模型记住，是每次压缩后重注入）
> 13. Claude Code 是开源软件吗？LICENSE 原文怎么写？仓库里有啥、没哈？核心代码以什么 npm 包分发？
> 14. request Claude Code 开源的 issue 编号、时间、当前状态？截至 2026 年 3 月 stars 多少？
> 15. Agent SDK 发布于哪一年？它与 CLI 在**能力**和**定位**上的区别分别是什么？整车 vs 发动机总成的比喻怎么对应？
> 16. OpenCode 的 stars、月活、架构、解决的痛点（"单表面"局限）分别是什么？
> 17. 2026 年 1 月 Anthropic 封堵了什么通道？影响了哪些工具？用户被迫做什么？
> 18. 生态核心张力：模型提供商 vs 第三方 Harness 各自的诉求是什么？
> 19. 佐证"Harness 之年"的三个数据点分别是什么？（10 亿美元 ARR / 收购 Bun / GitHub 仓库数翻三倍）
> 20. 那条最核心的**不等式**怎么表述？（同模型跨 Harness 差距 > 跨模型同 Harness 差距）
> 21. 动手实验里裸 API 和 Claude Code 分别会给出什么结果？两条命令分别怎么敲？
> 22. `scaffolding` 与 `harness` 的分界线是什么？（arXiv 2603.05344）

## 相关笔记

- [[Agent Harness|Harness]]
- [[Claude Code]]
- **Agentic Loop**
- [[上下文工程]]
- [[上下文压缩]]
- [[CLAUDE.md]]
- **Claude Agent SDK**
- [[Hooks]]
- **Sub-Agent**
- [[MCP]]
- **Bash 逃逸舱**
- **OpenCode**
- [[Skills]]
- [[Agent]]
- [[LLM]]
