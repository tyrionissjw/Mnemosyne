---
title: "Best practices for Claude Code（Claude Code Docs）"
source: "Best practices for Claude Code - Claude Code Docs.pdf"
author: "Anthropic"
tags:
  - AI
  - Claude Code
  - AI辅助编程
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 31816
---

# Best practices for Claude Code（Claude Code Docs）

> [!abstract] 全文主线
> **[[Claude Code]] 是一个 agentic coding environment**——不是"回答问题然后等待"的聊天机器人：它能**读文件、跑命令、做修改**，并**自主地**把问题走完，而你可以旁观、纠偏、或者完全走开。工作方式因此反转：**不是你写代码让 Claude 审，而是你描述要什么，Claude 自己探索、计划、实现。**
> **几乎所有最佳实践都建立在同一个约束上：Claude 的上下文窗口填满得很快，而性能随填充而下降。** 上下文窗口是**最需要管理的资源**。

> [!tip] 复习定位
> 官方文档（PDF 单页抓取，无页码）。本文按官方目录的 **15 个一级小节 + 11 个二级小节**展开，另补上目录中遗漏但正文存在的 **「Install plugins」**。抓取件把表格与代码块挤到文末，本文已按归属**嵌回**各小节；凡抓取丢失的内链文字，均标注为「原文链接缺失」。

---

## 0. 前提：上下文是核心约束

| 事实 | 说明 |
|---|---|
| 上下文窗口装什么 | **整个对话**：每条消息、Claude 读过的**每个文件**、**每条命令输出** |
| 填充速度 | 一次调试会话或代码库探索就可能**生成并消耗数万个 token** |
| 后果 | LLM 性能随上下文填充而**下降**；接近满时 Claude 会**"忘记"早先指令**或**犯更多错** |
| 官方评价 | **上下文窗口是最重要、最需要管理的资源** |

> [!info] 原文链接缺失（如实标注）
> 本节原文引用了三个外链资源，抓取件只保留链接文字占位：**`watch an interactive walkthrough`（会话如何填满的演示）**、**`custom status line`（启动加载项与每次文件读取的成本）**、**`Reduce token usage`（降低 token 的策略）**——具体参数未在抓取文本中保留。

---

## 1. Give Claude a way to verify its work（给它一个可运行的验证）

> [!note] 一句话核心
> 给它一个**它能自己跑的检查**（测试、构建、可对比的截图）。这是**"你得盯着看的会话"**与**"你可以走开的会话"**之间的分水岭。
> **Claude 在"看起来做完了"时就停下**。没有可运行的检查，"看起来做完了"就是唯一信号 ⇒ **你变成了验证循环**：每个错误都等你发现。给了检查，循环就**自我闭合**：Claude 干活 → 跑检查 → 读结果 → 迭代到通过。

**检查 = 任何能在对话中返回 Claude 可读信号的东西**：测试套件、构建退出码、linter、把输出与 fixture 做 diff 的脚本、或**与设计要求对比的 browser screenshot**。

### 1.1 三种 prompt 改造（Before → After）

| 策略 | ❌ Before | ✅ After |
|---|---|---|
| **Provide verification criteria** | `implement a function that validates email addresses` | `write a validateEmail function. example test cases: user@example.com is true, invalid is false, user@.com is false. run the tests after implementing` |
| **Verify UI changes visually** | `make the dashboard look better` | `[paste screenshot] implement this design. take a screenshot of the result and compare it to the original. list differences and fix them` |
| **Address root causes, not symptoms** | `the build is failing` | `the build fails with this error: [paste error]. fix it and verify the build succeeds. address the root cause, don't suppress the error` |

### 1.2 检查对"停止"的门控强度（四级）

| 方式 | 机制 | 代价/收益 |
|---|---|---|
| **In one prompt** | 在同一条消息里要求 Claude 跑检查并迭代（如上表） | 今天就能用在任何任务上，零配置 |
| **Across a session（`/goal condition`）** | 把检查设为 `/goal condition`；**一个独立的 evaluator 在每轮之后复查**，Claude 持续工作直到目标解决 | 原文链接缺失：`/goal condition`、`how /goal evaluation works`；已知行为：**若 Claude 停滞，Claude Code 最终会在 goal 仍开启的情况下停止运行** |
| **As a deterministic gate（Stop hook）** | **Stop hook** 把你的检查当脚本跑，**在通过之前阻止该轮结束** | **Claude Code 会在连续 8 次被阻止后覆盖该 hook 并结束该轮**（硬数字，背下来） |
| **By a second opinion** | 一个 **subagent** 或 **`/code-review`** 让**另一个模型**尝试反驳结果 | 干活的那个 agent 不是给自己打分的那个 |

> [!note] 官方总结
> **每一步都是用"设置成本"换"注意力成本"。** prompt 版今天就能用；`/goal` 与 Stop hook 版才能让**无人值守的运行正确收尾**。

> [!warning] 要证据，不要断言
> 让 Claude **展示证据**而非声称成功：测试输出、它跑的命令及其返回、或结果截图。**审阅证据比自己重跑验证更快**，而且适用于你没盯着的会话。

---

## 2. Explore first, then plan, then code

> [!note] 为什么
> **把研究与计划同实现分开，避免解决错误的问题**。让 Claude 直接跳去写代码，可能产出**解决错误问题**的代码。用 **plan mode** 把探索与执行分开。

### 2.1 推荐工作流的四个阶段

| # | 阶段 | 模式/操作 |
|---|---|---|
| 1 | **Explore** | 按 **Shift+Tab** 直到状态栏显示 `⏸ plan mode on`，或以 `claude --permission-mode plan` 启动。Claude **只读文件与回答问题，不做修改** |
| 2 | **Plan** | 让 Claude 产出详细实现计划；按 **Ctrl+G** 在文本编辑器中直接编辑该计划，再让 Claude 继续 |
| 3 | **Implement** | 批准计划或再按 Shift+Tab 退出 plan mode，让 Claude 编码，并**对照其计划验证** |
| 4 | **Commit** | 让 Claude 用描述性 message 提交并创建 PR |

**示例（Google OAuth 的连贯 prompt 链）：**

```text
read /src/auth and understand how we handle sessions and login.
also look at how we manage environment variables for secrets.
I want to add Google OAuth. What files need to change?
What's the session flow? Create a plan.
implement the OAuth flow from your plan. write tests for the
callback handler, run the test suite and fix any failures.
commit with a descriptive message and open a PR
```

> [!warning] plan mode 也有开销——什么时候跳过
> - **直接干**：范围清晰且改动很小（改 typo、加一行日志、重命名变量）。
> - **值得先计划**：对方案**不确定**、改动涉及**多个文件**、或**对要改的代码不熟悉**。
> - 判据：**如果你能用一句话描述这个 diff，就跳过计划。**

---

## 3. Provide specific context in your prompts

> [!note] 指令越精确，需要的纠正越少。Claude 能推断意图，但**不会读心**。要**引用具体文件、说明约束、指向示例模式**。

### 3.1 四种具体化策略（Before → After）

| 策略 | ❌ Before | ✅ After |
|---|---|---|
| **Scope the task**（指定哪个文件、什么场景、测试偏好） | `add tests for foo.py` | `write a test for foo.py covering the edge case where the user is logged out. avoid mocks.` |
| **Point to sources**（指向能回答问题的来源） | `why does ExecutionFactory have such a weird api?` | `look through ExecutionFactory's git history and summarize how its api came to be` |
| **Reference existing patterns**（指向代码库既有模式） | `add a calendar widget` | `look at how existing widgets are implemented on the home page to understand the patterns. HotDogWidget.php is a good example. follow the pattern to implement a new calendar widget that lets the user select a month and paginate forwards/backwards to pick a year. build from scratch without libraries other than the ones already used in the codebase.` |
| **Describe the symptom**（给症状、可能位置、"修好"长什么样） | `fix the login bug` | `users report that login fails after session timeout. check the auth flow in src/auth/, especially token refresh. write a failing test that reproduces the issue, then fix it` |

### 3.2 Provide rich content（四种喂上下文的方式）

1. **用 `@` 引用文件**（而不是描述代码在哪）——Claude 会**先读文件再回答**；
2. **直接粘贴图片**——复制/粘贴或拖拽进 prompt；
3. **给文档与 API 参考的 URL**——用 `/permissions` 把常用域名加入 allowlist；
4. **管道输入数据**——如 `cat error.log | claude` 直接发送文件内容。
5. 也可**让 Claude 自己取**：告诉它用 Bash 命令、MCP 工具或读文件来自行拉取上下文。

> [!note] 模糊 prompt 也有用武之地
> 当你在**探索**且**负担得起纠偏**时，像 `what would you improve in this file?` 这样的模糊提问能浮出你没想到要问的东西。

---

## 4. Configure your environment

> [!info] 原文链接缺失
> 本节开头引用了扩展特性总览页（抓取件仅剩链接占位），具体清单未保留。

### 4.1 Write an effective CLAUDE.md

- **`CLAUDE.md` 是 Claude 在每次对话开始时读取的特殊文件**。放入 Bash 命令、代码风格、工作流规则——提供 **Claude 无法仅从代码推断出的持久上下文**。
- 用 **`/init`** 基于当前项目结构生成** starter 文件**，然后**随时间迭代精炼**。
- **没有强制格式**，但要**简短、人类可读**。用 **`/context`** 确认 Claude 已加载该文件。
- `CLAUDE.md` **每次会话都加载**，所以**只放通用适用**的内容；领域知识/偶发工作流用 **skills**——**按需加载，不撑爆每次对话**。
- 可用 `@path/to/import` 语法**导入额外文件**（导入规则与文件可放位置见原文链接，抓取件未保留）。

**取舍清单（逐行对齐）**

| ✅ Include | ❌ Exclude |
|---|---|
| **Claude 猜不到的 Bash 命令** | 任何 Claude 读代码就能搞明白的东西 |
| **与默认值不同的代码风格规则** | Claude 已知的标准语言惯例 |
| **测试指令与偏好的 test runner** | 详细的 API 文档（**改为链接到文档**） |
| **仓库礼仪**（分支命名、PR 惯例） | 频繁变化的信息 |
| **项目特有的架构决策** | 长篇解释或教程 |
| **开发环境怪癖**（必需的 env vars） | 逐文件的代码库描述 |
| **常见坑 / 非显而易见的行为** | 自明的实践，如 "write clean code" |

**示例：**

```markdown
# Code style
- Use ES modules (import/export) syntax, not CommonJS (require)
- Destructure imports when possible (eg. import { foo } from 'bar')
# Workflow
- Be sure to typecheck when you're done making a series of code changes
- Prefer running single tests, and not the whole test suite, for performance
```

**维护纪律（四条硬规则）**

1. 保持精炼：**每行都问"删掉它会导致 Claude 犯错吗？"**，不会就删。**臃肿的 CLAUDE.md 会导致 Claude 忽略你的真实指令！**
2. **诊断信号**：有规则却仍做你不要的事 ⇒ **文件太长，规则被淹没**；问你 CLAUDE.md 里已回答的问题 ⇒ **措辞有歧义**。
3. **像代码一样对待它**：出错时 review、定期 prune、通过**观察 Claude 行为是否真的改变**来测试改动。可用 **"IMPORTANT" / "YOU MUST"** 等强调提高遵从度。
4. **签入 git** 让团队共建——**它的价值会随时间复利增长**。

### 4.2 Configure permissions

- 目标：**少被打断但不放弃控制**。用 **`/permissions`** 预批你信任的工具，用 **`/sandbox`** 让沙箱命令免询问；想自己批准编辑与命令时切 **Manual mode**。
- **auto mode**：在 **Pro / Max / Team** 套餐上是**交互式终端与 VS Code 会话的内置起始权限模式**——**一个独立的 classifier 模型**代替你审查大多数动作，**只拦截看起来有风险的**：范围扩大（scope escalation）、未知基础设施、受恶意内容驱动的动作。
- **Manual mode**：其他套餐上的内置起始模式，会在**可能修改系统的动作**前询问（文件写入、Bash 命令、MCP 工具）。**安全但繁琐——第十次批准之后你就是在点"通过"而不是在审查。**

**在 Manual mode（以及 auto mode）下减少打断的两个手段**

| 手段 | 说明 |
|---|---|
| **Permission allowlists** | 放行你确信安全的特定工具，如 `npm run lint` 或 `git commit` |
| **Sandboxing** | 启用 **OS 级隔离**，限制文件系统与网络访问，从而在既定边界内让 Claude **更自由地工作** |

> [!info] 原文链接缺失
> 本节末尾三个外链（permission modes / permission rules / sandboxing）仅剩链接文字，内容未保留。

---

## 5. Use CLI tools

> [!note] 核心理由
> CLI 工具是**与外部服务交互最省上下文的方式**。

- 让 Claude 在与外部服务交互时使用 **`gh`、`aws`、`gcloud`、`sentry-cli`** 等 CLI 工具。
- 用 GitHub 就**装 `gh` CLI**：Claude 知道怎么用它**创建 issue、开 PR、读评论**。
- **没有 `gh` 时**，Claude 仍可用 GitHub API，但**未认证请求经常撞上限流**。
- Claude 也擅长**学习它还不认识的 CLI 工具**，可用这类 prompt：

```text
Use 'foo-cli-tool --help' to learn about foo tool, then use it to solve A, B, C.
```

---

## 6. Connect MCP servers

- 用 `claude mcp add` + 服务器名 + URL 或命令来连接外部工具（Notion、Figma、你的数据库等）：

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

- 借助 **MCP servers**，可让 Claude：**实现 issue tracker 中的特性、查询数据库、分析监控数据、集成 Figma 设计、自动化工作流**。

---

## 7. Set up hooks

> [!note] 定位
> **Hooks 用于那些"每次都必须发生、零例外"的动作**。它们在 Claude 工作流的**特定时点自动运行脚本**；与 CLAUDE.md 指令（**advisory，建议性**）不同，**hooks 是确定性的，保证动作发生**。

- Claude 可以**替你写 hook**，示例 prompt：
  - `Write a hook that runs eslint after every file edit`
  - `Write a hook that blocks writes to the migrations folder.`
- 手工配置：直接编辑 **`.claude/settings.json`**；用 **`/hooks`** 浏览已配置项。

---

## 8. Create skills

- 在 **`.claude/skills/`** 下创建 **`SKILL.md`**，为 Claude 提供**领域知识与可复用工作流**。skills 用**项目/团队/领域特有信息**扩展 Claude 的知识，**相关时自动应用**，也可用 **`/skill-name`** 直接调用。
- 创建一个 skill = 往 `.claude/skills/` 加一个含 `SKILL.md` 的目录。

**示例 1：领域约定（`.claude/skills/api-conventions/SKILL.md`）**

```markdown
---
name: api-conventions
description: REST API design conventions for our services
---
# API Conventions
- Use kebab-case for URL paths
- Use camelCase for JSON properties
- Always include pagination for list endpoints
- Version APIs in the URL path (/v1/, /v2/)
```

**示例 2：可复用工作流（`.claude/skills/fix-issue/SKILL.md`）**

```markdown
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---
Analyze and fix the GitHub issue: $ARGUMENTS.
1. Use `gh issue view` to get the issue details
2. Understand the problem described in the issue
3. Search the codebase for relevant files
4. Implement the necessary changes to fix the issue
5. Write and run tests to verify the fix
6. Ensure code passes linting and type checking
7. Create a descriptive commit message
8. Push and create a PR
```

> [!note] 用 `/fix-issue 1234` 调用它。
> **`disable-model-invocation: true`** 用于**有副作用、你希望手动触发**的工作流。

---

## 9. Create custom subagents

- 在 **`.claude/agents/`** 下定义专门助手，让 Claude **委派隔离任务**给它们。**Subagents 在自己的上下文中运行，拥有自己的一组允许工具**；适用于**要读很多文件**或**需要专门聚焦**而不污染主对话的任务。
- **要明确告诉 Claude 使用 subagent**：`Use a subagent to review this code for security issues.`

**示例（`.claude/agents/security-reviewer.md`）**

```markdown
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob, Bash
model: opus
---
You are a senior security engineer. Review code for:
- Injection vulnerabilities (SQL, XSS, command injection)
- Authentication and authorization flaws
- Secrets or credentials in code
- Insecure data handling
Provide specific line references and suggested fixes.
```

---

## 10. Install plugins

> [!info] 说明
> 该小节**未出现在抓取到的目录中，但正文存在**，故本文补为一节，不跳过。

- 运行 **`/plugin`** 浏览 marketplace。**Plugins 把 skills、tools、integrations 打包**，无需配置即可添加。
- Plugins 把来自社区与 Anthropic 的 **skills、hooks、subagents、MCP servers** 打包成**单个可安装单元**。
- **如果你用带类型的语言，装一个 code intelligence plugin**，可给 Claude 提供**精确的符号导航**与**编辑后的自动错误检测**。

> [!info] 原文链接缺失
> 本节的 "code intelligence plugin" 与"如何在 skills / subagents / hooks / MCP 之间选择"的指南页仅剩链接文字。

---

## 11. Communicate effectively

> [!abstract] 本节原则
> **问 Claude 你会问另一位工程师的问题**；对于较大的 feature，**先让 Claude 采访你并写出一份 spec，再开始实现**。

### 11.1 Ask codebase questions

- 用 **Claude Code 学习与探索**来 onboard 新代码库，问你会问其他工程师的同类型问题：

```text
How does logging work?
How do I make a new API endpoint?
What does async move { ... } do on line 134 of foo.rs ?
What edge cases does CustomerOnboardingFlowImpl handle?
Why does this code call foo() instead of bar() on line 333?
```

- 这是**有效的 onboarding 工作流**：缩短 ramp-up 时间、**降低对其他工程师的负载**。**无需特殊提示技巧，直接问即可。**

### 11.2 Let Claude interview you

对较大的 feature，**先让 Claude 采访你**：用一个最小 prompt，并要求它用 **AskUserQuestion 工具**采访你。

```text
I want to build [brief description]. Interview me in detail using the AskUserQuestion tool.
Ask about technical implementation, UI/UX, edge cases, concerns, and tradeoffs. Don't ask
obvious questions, dig into the hard parts I might not have considered.
Keep interviewing until we've covered everything, then write a complete spec to SPEC.md.
```

- Claude 会问到你**可能还没考虑过的事**：技术实现、UI/UX、边界情况、权衡。
- **spec 完成后，开一个全新会话来执行它**：新会话有**干净的上下文、完全聚焦实现**，而且你有一份**可引用的书面 spec**。

> [!note] 好 spec 的三个特征
> **自包含**：① 点名涉及的**文件与接口**；② 声明**什么不在范围内**；③ 以**端到端的验证步骤**收尾，证明 feature 能用。
> **把时间花在让 spec 精确上，比花在盯着实现上回报更高。**

---

## 12. Manage your session

> [!abstract] 前提
> **对话是持久且可逆的——利用这一点。**

### 12.1 Course-correct early and often

- **一发现跑偏就纠正**。最佳结果来自**紧密的反馈循环**：虽然 Claude 偶尔一次就完美解决，但**快速纠偏通常更快地产出更好的方案**。
- **硬规则：在同一会话中同一问题上纠正超过两次，上下文已被失败方案污染 ⇒ 运行 `/clear`，带着"已学到什么"写一条更具体的 prompt 重开。** 一个**干净的会话 + 更好的 prompt，几乎总是优于一个积累了大量纠正的长会话**。

**纠偏/控制速查**

| 操作 | 作用 |
|---|---|
| **Esc** | 中途**停下** Claude。**上下文保留**，你可重新定向 |
| **Esc + Esc** 或 **`/rewind`** | 打开 rewind 菜单，恢复**先前的对话与代码状态**，或从选定消息开始做总结 |
| **"Undo that"** | 让 Claude **回滚它的改动** |
| **`/clear`** | 在**不相关任务之间**重置上下文 |

### 12.2 Manage context aggressively

- 在**不相关任务之间运行 `/clear`** 重置上下文。**频繁使用 `/clear`。**
- **自动压缩**：接近上下文上限时，Claude Code 会**自动 compact 对话历史**——保留重要代码与决策，释放空间。压缩时 Claude 会总结**代码模式、文件状态、关键决策**。
- **手动控制**：`/compact <instructions>`，如 `/compact Focus on the API changes`。
- **部分压缩**：用 **Esc + Esc** 或 `/rewind`，选一个消息 checkpoint，再选 **Summarize from here**（压缩该点之后的消息，保留更早上下文）或 **Summarize up to here**（压缩更早消息，完整保留近处）。
- **定制压缩行为**：在 CLAUDE.md 里写指令，例如 `When compacting, always preserve the full list of modified files and any test commands`，确保关键上下文**在摘要中存活**。
- **`/btw`**：用于**不需要留在上下文里**的问题——**答案不进入对话历史**，查细节而不增大上下文。

> [!warning] 长会话的隐患
> 长会话中上下文会被**无关对话、文件内容、命令**填满，**降低性能并有时分散 Claude 的注意力**。

### 12.3 Use subagents for investigation

- 用 `use subagents to investigate X` 委派研究：**它们在独立上下文中探索，保持主对话干净以便实现**。
- **因为上下文是你的根本约束，subagents 是最强大的工具之一**：Claude 研究代码库会读大量文件，**全都消耗你的上下文**；subagents 在**独立的上下文窗口**中运行，**只回报摘要**。

```text
Use subagents to investigate how our authentication system handles token
refresh, and whether we have any existing OAuth utilities I should reuse.
```

> [!note] 也可在实现后用 subagent 做验证（原文该处链接缺失：`verification subagent`）。

### 12.4 Rewind with checkpoints

- **你发送的每一条 prompt 都会创建一个 checkpoint**。可把**对话、代码或两者**恢复到任意先前的 checkpoint。
- Claude 在**每次改动前自动快照文件**，因此 checkpoint 能恢复它们。**双击 Escape** 或运行 **`/rewind`** 打开菜单；可只恢复对话、只恢复代码、恢复两者，或从选定消息开始总结。
- **用法哲学**：不必谨慎规划每一步——**可以告诉 Claude 去试一件有风险的事，不行就 rewind 换路子**。Checkpoint **随会话保存**，所以你能关掉终端、之后恢复会话，**仍然可以 rewind**。

> [!warning] 边界（必记）
> **Checkpoints 只跟踪通过 Claude 文件编辑工具所做的更改。通过 Bash 命令或外部进程做的更改不会被捕获。它不是 git 的替代品。**

### 12.5 Resume conversations

- 用 **`/rename`** 给会话命名，**把它们当成分支**：**每个工作流拥有自己的持久上下文**。
- Claude Code **在本地保存对话**，跨多次坐下来做的任务**不必重新解释上下文**。
- **`claude --continue`** 接续最近的会话；**`claude --resume`** 从列表中选择。
- 起**描述性名字**（如 `oauth-migration`）便于以后查找。

---

## 13. Automate and scale

> [!abstract] 前提
> 当你能高效驾驭一个 Claude 后，用**并行会话、非交互模式、fan-out 模式**把产出倍增。

### 13.1 Run non-interactive mode

- `claude -p "prompt"` 可**非交互**运行，**除非传 `--no-session-persistence`，否则仍会创建一个可恢复的会话**。这是把 Claude 接入 **CI 流水线、pre-commit hook 或任何自动化工作流**的方式。

```bash
# One-off queries
claude -p "Explain what this project does"
# Structured output for scripts
claude -p "List all API endpoints" --output-format json
# Streaming for real-time processing
claude -p "Analyze this log file" --output-format stream-json --verbose
claude -p "<your prompt>" --output-format json | your_command
```

| 输出格式 | 行为 |
|---|---|
| **plain text** | 第一个命令的形式，直接打印文本 |
| **json** | 返回**单个 JSON 对象**，含 `result` 字段 |
| **stream-json** | **每行一个 JSON 对象**，以 **init event** 开头 |

### 13.2 Run multiple Claude sessions

- 并行运行多个 Claude 会话，用于**加速开发、跑隔离实验、启动复杂工作流**。按你想自己做多少协调来选择并行方式（抓取件只保留链接文字）：

| 方式 | 特点 |
|---|---|
| **Worktrees** | 在**隔离的 git checkout** 中运行独立 CLI 会话，**编辑不会互相撞车** |
| **Desktop app** | **可视化地**管理多个本地会话，各自在自己的 worktree 中 |
| **Claude Code on the web** | 在云端运行，**默认跑在 Anthropic 管理的基础设施**上 |
| **Agent teams** | **多个会话的自动协调**：共享任务、消息传递，并有 **team lead** |

- **质量向的用法**：**全新上下文能改善代码审查**，因为 Claude 不会偏向它刚写的代码。**Writer/Reviewer 模式**：

```text
Session A (Writer):  Implement a rate limiter for our API endpoints
Session B (Reviewer): Review the rate limiter implementation in
@src/middleware/rateLimiter.ts. Look for edge cases, race conditions,
and consistency with our existing middleware patterns.
(then back to A)    Here's the review feedback: [Session B output]. Address these issues.
```

- 类似地：**一个 Claude 写测试，另一个写代码去通过测试**。

### 13.3 Fan out across files

对大型迁移或分析，可把工作分发到**大量并行 Claude 调用**：

```bash
for file in $(cat files.txt); do
  claude -p "Migrate $file from React to Vue. Return OK or FAIL." \
    --allowedTools "Edit,Bash(git commit *)"
done
```

**三步法**

| # | 步骤 |
|---|---|
| 1 | **生成任务清单**：让 Claude 把需要迁移的文件列表写到文件里，供下一步的循环读取。示例 prompt：`list all 2,000 Python files that need migrating and save the list to files.txt` |
| 2 | **写脚本循环该清单**（如上） |
| 3 | **先试几个文件，再全量跑**：根据前 2-3 个文件出的问题**精炼 prompt**，再跑全量。`--allowedTools` **限制 Claude 能做什么**——**无人值守运行时尤其重要** |

> [!note] 也可把 Claude 接入既有数据/处理流水线。
> **开发期用 `--verbose` 调试，生产环境关掉。**

### 13.4 Run autonomously with auto mode

- 需要**不中断执行 + 后台安全检查**时用 **auto mode**。**一个 classifier 模型在运行命令前审查它们**，拦截 scope escalation、未知基础设施、恶意内容驱动的动作，同时**让常规工作无需提示地推进**。

```bash
claude --permission-mode auto -p "fix all lint errors"
```

> [!warning] 非交互下的特殊行为
> 在带 `-p` 的**非交互**运行中，若 classifier **反复阻止**动作，**Claude Code 不会停止该次运行**（具体行为与阈值见原文链接，抓取件仅剩 `when auto mode falls back` 链接文字，内容缺失）。

### 13.5 Add an adversarial review step

- **在认定任务完成之前**，让一个 **subagent 在全新上下文中审查 diff 并报告缺口**。Claude **无人值守工作越久**，这一独立检查越重要：reviewer 在全新上下文中**只看到 diff 和你给的判据**，看不到产生该改动的推理过程，因此**按自己的标准评估结果**。
- 正确性检查：运行内置的 **`/code-review` skill**——**在当前 diff 上以全新 subagent 审查 bug** 并把 findings 返回会话。若要**对照你的计划**检查，就自己写 review prompt：**指明要检查的工作、要对照的计划、以及什么算一个 finding**：

```text
Use a subagent to review the rate limiter diff against PLAN.md. Check that
every requirement is implemented, the listed edge cases have tests, and
nothing outside the task's scope changed. Report gaps, not style preferences.
```

- 因为 reviewer 作为 **subagent** 运行，**实现会话直接收到缺口并可修复后重新审查**，无需你在窗口间搬运 findings。更长的自主运行可用 **dynamic workflow** 让这个循环跨多任务持续，而你**抽查记录的 findings**。

> [!warning] 反直觉提醒（必记）
> **被要求"找缺口"的 reviewer 通常会报告一些缺口，即使工作是健全的**——因为它就是被这么要求的。
> **追逐每一个 finding 会导致过度工程**：多余的抽象层、防御性代码、为不可能发生的情况写测试。
> **只让 reviewer 标记影响正确性或既定需求的缺口，其余视为可选。**

---

## 14. Avoid common failure patterns（五种）

| 反模式 | 症状 | 修法 |
|---|---|---|
| **The kitchen sink session** | 从一个任务开始，又问不相关的事，再回到第一个任务。**上下文塞满无关信息** | **`/clear` between unrelated tasks** |
| **Correcting over and over** | Claude 做错 → 你纠正 → 仍错 → 再纠正。**上下文被失败方案污染** | **两次纠正失败后 `/clear`**，用学到的东西写一条更好的初始 prompt |
| **The over-specified CLAUDE.md** | CLAUDE.md 太长 ⇒ **Claude 忽略其中一半**，重要规则淹没在噪声里 | **无情地 prune**：若没有某条指令 Claude 也做得对，就删掉它，**或转成 hook** |
| **The trust-then-verify gap** | Claude 产出**看起来合理**但**不处理边界情况**的实现 | **始终提供验证**（测试、脚本、截图）。**无法验证就不要发布** |
| **The infinite exploration** | 让 Claude "investigate" 某件事**却不界定范围** ⇒ 它读几百个文件，填满上下文 | **收窄调查范围**，或**用 subagents**，让探索不消耗主上下文 |

---

## 15. Develop your intuition

> [!abstract] 收尾立场
> 本指南的模式**不是铁律**，是**一般有效的起点**，未必对每种情况都最优。

**三个"有时应该反过来"**

1. 有时应**让上下文累积**——你正深陷一个复杂问题，**历史很有价值**；
2. 有时应**跳过计划**让 Claude 自己搞定——任务是探索性的；
3. 有时**模糊的 prompt 恰恰正确**——你想先看 Claude 如何理解问题，再去约束它。

> [!note] 建立直觉的方法
> **注意什么有效**：Claude 产出好结果时，留意你做了什么——prompt 结构、提供的上下文、所处的模式。
> **Claude 卡住时问为什么**：上下文太吵？prompt 太含糊？任务对一次通过来说太大？
> 久而久之你会形成**任何指南都抓不住的直觉**：知道何时具体、何时开放，何时计划、何时探索，何时清空上下文、何时让它累积。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Claude Code 与普通 chatbot 的根本区别是什么？工作方式发生了什么反转？
> 2. 几乎所有最佳实践都基于哪一条约束？上下文窗口里装的是什么？填满后会出现哪两种退化？
> 3. 为什么"可运行的检查"是"盯着的会话"与"走开的会话"的分水岭？Claude 默认在什么条件下停止？
> 4. 举出 5 种可作为"检查"的信号源。
> 5. 三条 Before→After prompt 改造分别是什么（验证标准 / 视觉验证 / 根因而非症状）？
> 6. 检查门控的四级方式各是什么？**Stop hook 在连续几次被阻止后会被覆盖？**
> 7. 为什么要"要证据而非断言"？
> 8. plan mode 怎么进入（两种）？四阶段工作流分别做什么？Ctrl+G 是干什么的？
> 9. 什么情况下可以跳过计划？一句话判据是什么？
> 10. 四种"具体化 prompt"策略各举一例（界定范围 / 指向来源 / 参照模式 / 描述症状）。
> 11. 四种富上下文输入方式是什么？`@` 引用相比"描述代码在哪"好在哪？
> 12. `CLAUDE.md` 何时被读取？用什么命令生成 starter、用什么命令确认已加载？
> 13. `CLAUDE.md` 的 ✅ 7 条与 ❌ 7 条分别是什么？
> 14. 判断 CLAUDE.md 出问题的两个信号是什么？维护它的四条纪律是什么？
> 15. auto mode 与 Manual mode 各是什么、适用于哪些套餐？auto mode 的 classifier 拦截哪三类动作？
> 16. 减少打断的两个手段是什么？sandboxing 限制什么？
> 17. 为什么优先用 CLI 工具？没有 `gh` 会怎样？让 Claude 学新 CLI 的 prompt 模板是什么？
> 18. `claude mcp add` 的命令形态（含 `--transport http`）是什么？举一个例子。
> 19. hooks 与 CLAUDE.md 指令的本质区别（deterministic vs advisory）？配置在哪个文件、用什么命令浏览？
> 20. 两个 SKILL.md 示例各是什么？`disable-model-invocation: true` 的用途是什么？
> 21. subagent 存放在哪个目录、有什么特性？security-reviewer 示例里的 tools 与 model 是什么？
> 22. plugins 打包了哪四类东西？typed language 建议装什么？
> 23. 「Let Claude interview you」的 prompt 模板是什么？好 spec 的三个特征是什么？为什么 spec 完成后要开新会话？
> 24. 「同一问题纠正超过两次」的硬规则是什么？为什么干净会话几乎总是更优？
> 25. Esc / Esc+Esc / "Undo that" / `/clear` 各自的作用？
> 26. 自动压缩保留什么？`/compact <instructions>` 与 rewind 的两种 summarize 各有什么区别？
> 27. `/btw` 的独特价值是什么？
> 28. 为什么 subagents 是"最强大的工具之一"？checkpoint 的两个边界是什么（Bash 改动 / git 替代品）？
> 29. `claude --continue` 与 `claude --resume` 的区别？会话命名命令是什么？
> 30. 非交互模式的三种输出格式各有什么行为？`--no-session-persistence` 的作用？
> 31. 四种并行方式（worktrees / desktop / web / agent teams）各是什么？Writer/Reviewer 模式怎么跑？
> 32. fan-out 的三步法是什么？`--allowedTools` 为什么在无人值守时重要？示例里限制了什么？
> 33. auto mode 在 `-p` 非交互运行中被反复阻止时会怎样？
> 34. 对抗式 review 为什么要在全新上下文中做？内置 `/code-review` 做什么？
> 35. 为什么"追逐每个 finding"会导致过度工程？正确的 reviewer 指令怎么写？
> 36. 五种常见失败模式与各自的修法是什么？
> 37. 第 15 节列出的三个"有时应该反过来"分别是什么？

## 相关笔记

- [[Claude Code]]
- [[上下文窗口]]
- [[CLAUDE.md]]
- **权限**
- [[MCP]]
- [[Hooks]]
- [[Skills]]
- [[Subagent]]
- **Plan Mode**
- [[上下文压缩]]
- **Checkpoint**
- **CI**
- **Worktree**
- **gh CLI**
- **代码审查**
- **自动化测试**
- [[提示工程]]
- **非交互模式**
