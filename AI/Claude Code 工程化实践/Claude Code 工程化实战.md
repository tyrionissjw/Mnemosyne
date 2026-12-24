---
title: "Claude Code 工程化实战"
source: "*.pdf"
author: "极客时间"
tags:
  - AI
  - Claude Code
  - 工程化
  - Agent
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 440246
---

# Claude Code 工程化实战

> [!abstract] 课程主线
> 极客时间《Claude Code 工程化实战》连载课程（23 讲），把 [[Claude Code]] 从"聊天式助手"升级为**可落地的工程化生产力系统**。主线贯穿：① 先搞懂底层技术全景与 **记忆系统**（[[CLAUDE.md]]）；② 用 **Sub-Agents** / **Multi-Agent** 拆分复杂任务、做安全审计、处理高噪声任务、并行编排；③ 用 [[Skills]]、[[Hooks]]、[[MCP]]、**Rules** 把能力封装成可复用、可自动化的工程组件；④ 用 **Headless** 模式接入 **CI/CD**，用 **Agent SDK** 与 **Plugins** 把 Claude Code 嵌入自有系统与团队工作流。
> 读者读完应能独立设计：**子代理拆分策略、Skill/Command 编写、事件驱动自动化、外部工具接入、无人值守流水线、团队级 Agent 工作流分发**。

> [!tip] 复习建议
> 本笔记按原讲编号逐讲展开，讲内小节不折叠。命令、配置、代码块均原样保留。涉及页码以语料 `<<<PAGE n>>>` 标记还原（PDF 提取后页码为章节内相对页，已尽量标注）。

---

## 全课章节概览

| 讲 | 标题 | 核心主题 |
|---|---|---|
| 01 | 登台远望：Claude Code 底层技术全景导览 | 架构全景、能力边界 |
| 02 | 过目不忘：记忆系统与 CLAUDE.md | 项目记忆、上下文管理 |
| 03 | 分而治之：Sub-Agents 的核心概念与应用价值 | 子代理原理 |
| 04 | 量体裁衣：从 Sub-Agents 到 Multi-Agent 的工程指南 | 多代理协作设计 |
| 05 | 明察秋毫：构建只读型安全审计子代理 | 安全审计实战 |
| 06 | 去芜存菁：高噪声任务处理——测试运行器与日志分析器 | 高噪声任务 |
| 07 | 百舸争流：多任务并行探索与流水线编排 | 并行编排 |
| 08 | 群策群力：Agent Teams 多会话协作架构 | Agent Teams |
| 09 | 触类旁通：SKILL.md 结构与触发机制 | Skill 原理 |
| 10 | 令行禁止：任务型 Skills（斜杠命令 Command）实战 | Command 编写 |
| 11 | 循序渐进：渐进式披露架构设计 | 渐进式披露 |
| 12 | 珠联璧合：Skills 与 SubAgent 配合实战 | Skill+SubAgent |
| 13 | 纲举目张：Skills 架构定位与高级能力 | Skill 高级能力 |
| 14 | 星火燎原：从 Claude Code 到行业开放标准 | 开放标准 |
| 15 | 防微杜渐：Hooks 事件驱动自动化 | Hooks 基础 |
| 16 | 未雨绸缪：Hooks 高级模式与工程实践 | Hooks 高级 |
| 17 | 海纳百川：MCP 协议与外部工具连接 | MCP 协议 |
| 18 | 庖丁解牛：Tools 工具系统内核剖析 | Tools 内核 |
| 19 | 无人值守：Headless 模式与 CI/CD 集成 | Headless/CI-CD |
| 20 | 有章可循：Rules 规则系统深度剖析 | Rules 规则 |
| 21 | 登堂入室：通过 Agent SDK 掌控 Claude Code | Agent SDK 基础 |
| 22 | 得心应手：Agent SDK 高级应用 | Agent SDK 高级 |
| 23 | 化零为整：Plugins 插件打包与分发 | Plugins 分发 |

---

## 01 登台远望：Claude Code 底层技术全景导览

> [!abstract] 本讲主线
> 建立核心认知转变：[[Claude Code]] 不只是一个聊天工具，而是**可编程、可扩展、可组合的 [[Agent|AI Agent]] 框架**。本讲俯瞰完整技术栈四层架构（Memory → 扩展层 → 集成层 → Agent SDK），并给出组件触发方式、技术选型决策树与组合使用的范例，为后续逐组件深入铺垫全局坐标。

### 1.0 身份认知：从"助手"到"平台"

> [!note] 核心认知
> Claude Code 的真正身份是**一个可编程、可扩展、可组合的 AI Agent 框架**——它不只是一个"工具"，而是一个"平台"，可以在上面构建自己的 AI 工作流。
> 使用者的终点（"你问，它答"）只是**被动使用**；**主动驾驭**则是"你设计，它执行"：配置 Agent，让 Agent 自主工作、自动完成任务。本课目标就是把你从被动使用者变成主动驾驭者。

### 1.1 5 分钟快速上手

**安装（自动更新推荐方式）：**

```bash
# macOS / Linux / WSL（推荐，自动更新）
curl -fsSL https://claude.ai/install.sh | bash
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
# 或使用 Homebrew（需手动更新）
brew install --cask claude-code
```

**启动与基本交互：**

```bash
cd /path/to/your/project   # 进入项目目录
claude                      # 启动交互模式
# 然后你可以：
> 这个项目是做什么的？              # 了解项目
> 帮我加一个 hello world 函数      # 修改代码（会请求确认）
> 提交我的更改                      # Git 操作
```

- Claude Code 是付费软件，支持账户类型：`Claude Pro / Max / Teams / Enterprise`（推荐）、`Claude Console`（API 访问，需预付费）。
- 首次运行 `claude` 会提示登录。

**【新增】API Key + 中转（不想订阅 Max 时）：** 可用 Console API Key（按 Token 付费）。国内直连 Anthropic API 不通，Claude Code 支持自定义 API 端点：

```bash
export ANTHROPIC_BASE_URL=https://your-relay-service.com/v1
export ANTHROPIC_API_KEY=sk-xxx
```

> [!warning] 中转风险
> 中转服务（API Relay）存在 **Key 泄漏和服务中断风险**，选择信誉好的平台（如 OpenRouter 作为更稳定的中间层），**不要用来处理敏感代码**。

**【新增】同生态位开源替代（同一套 Agentic Loop 内核，概念可迁移）：**

| 工具 | 特点 |
|---|---|
| **OpenCode** | 最好的平替，`curl -fsSL https://opencode.ai/install \| bash` 一行装；支持 DeepSeek、Qwen、Kimi、GLM 等国内模型；AGENTS.md、命令、Agent、MCP 借鉴 Claude Code 设计 |
| Cline（VS Code 插件） | 开源，支持多种 LLM 后端（含 DeepSeek、Qwen），灵活度高 |
| Windsurf | Codeium 推出的 AI IDE，有免费版，支持 agentic 编码 |
| 通义灵码（阿里云） | 国产 IDE 插件，完全国内可用，无需翻墙 |
| Cursor | 基于 VS Code，内置 Claude/GPT，支持国内网络，体验最接近 Claude Code 的 IDE 集成 |

**【新增】多账户 / 多模型切换工具：**

- **CC Switch**（社区最主流，v3.x）：`npx @songhe/cc-switch`。做三件事——**模型切换、MCP 管理、Skills 管理**；内置 Anthropic/OpenAI/DeepSeek/Qwen/GLM/MiniMax/Kimi 模板，本质是改写项目级 `.claude/settings.json`。支持 Claude Code、Codex CLI、OpenCode、Gemini CLI。
- **CCS（Claude Code Switch）**：适合**多账户轮转 + 代理管理**（同时管 Max 订阅和 Console Key、OpenRouter 代理），支持 300+ 模型、可视化 Dashboard。

> [!tip] 一句话区分
> CC Switch 管"用哪个模型 + 哪个 MCP"，CCS 管"哪个账户 + 哪个代理"。核心功能都是改 `settings.json`，选顺手的即可。

### 1.2 底层技术全景图（四层架构）

从下往上四层：

- **基础层：Memory（记忆系统）** —— 核心文件是 [[CLAUDE.md]]，相当于 Claude 的"新员工手册"，让 Claude 记住项目规范。
- **扩展层：四大核心组件** —— **Commands**（斜杠命令）、[[Skills]]（技能）、**SubAgents**（子代理）、[[Hooks]]（钩子）。
- **集成层：连接外部世界** —— **Headless**（无头模式，融入 CI/CD）、[[MCP]]（Model Context Protocol，连接外部工具与服务）。
- **编程接口层：Agent SDK** —— 用代码驱动 Claude，构建自定义 Agent，完全控制执行流程。

**扩展层四大组件对照：**

| 组件 | 触发方式 | 适用场景 |
|---|---|---|
| Commands（斜杠命令） | 用户手动输入 `/command` | 标准化操作：统一 commit 格式、固定部署流程（显式、可复用、可审计） |
| Skills（技能） | Claude **自动判断**（语义推理）是否激活 | 强"领域感"（安全/架构/性能）、判断依赖上下文、执行路径可能变化、"像专家一样行事" |
| SubAgents（子代理） | Claude 决定或用户指定 | 隔离执行：高噪声任务、需特定权限的任务 |
| Hooks（钩子） | **事件自动触发** | 自动化检查：格式化、安全检查、日志记录 |

> [!note] Tool vs Skill 的本质区别
> Tool 是**外部能力接口**（函数调用），解决"我能不能做"；Skill 是模型内部的"**行为模式 + 触发逻辑**"——把 if-else、prompt、策略、调用顺序折叠进一个文档，解决"我该不该做、怎么做、做到什么程度"。当用户说"帮我看看这段代码有没有安全问题"，Claude 隐式走完 5 步判断（是代码？哪类？涉及用户输入？有鉴权？值得深入？）后自动激活 `security-review` Skill，按专家判断而非固定 checklist 审查。

### 1.3 组件关系与技术选型

**触发方式的"确定性"维度（选型反复用到）：**

- 需要"每次都必须执行"（如代码格式化）→ 100% 确定性 → 选 **Commands 或 Hooks**。
- 希望"智能判断何时使用"（如识别安全问题自动深入分析）→ 可接受概率性 → 选 [[Skills]]。
- 任务可能很重、既要可手动触发也可让 Claude 自定 → 需要可控性 → 选 **SubAgents**。

**典型请求生命周期（"修复 src/api.js 安全漏洞"）：**

1. Memory 层：加载 `CLAUDE.md`，得知 Node.js 项目、安全规定"所有安全修复必须附带测试"。
2. 扩展层分发：识别出"安全漏洞"→ 激活 `security-review` Skill → Skill 指示创建 `test-runner` 子代理跑测试。
3. Hooks 监控：准备执行 `Edit` 时，Hook 自动跑预检查，确保没引入新安全问题。
4. 工具执行：通过 Read、Edit 等完成修改。
5. MCP 连接：若配了 Jira MCP，自动更新相关 ticket 状态。

> [!note] 关键洞察
> **Memory 是基础设施（始终存在）；扩展层是能力中心（按需激活）；Hooks 是守门人（监控一切）。**

**场景 → 方案速查表：**

| 真实需求 | 答案 |
|---|---|
| 团队统一 commit message 格式 | Commands（创建 `/commit` 命令，手动触发） |
| Claude 改代码前自动检查安全规范 | Hooks（pre-Edit hook，工具执行前自动检查） |
| 让 Claude 查询内部知识库 | MCP（创建知识库 MCP server，连接外部系统） |

**Plugins：打包容器** —— 不是新能力，而是**打包机制**（像 npm 包）。把一组 Commands/Skills/SubAgents/Hooks 打包，价值是**可复用、可版本化、可分发**。典型目录结构：

```
my-team-plugin/
├── commands/           # 斜杠命令
│   └── review.md
├── skills/             # 技能
│   └── security-check/
│       └── SKILL.md
├── agents/             # 子代理
│   └── test-runner.md
├── hooks/              # 钩子
│   └── pre-edit.sh
└── plugin.json         # 插件配置
```

### 1.4 组合使用（真实问题极少单技术解决）

> [!example] PR 自动审查 + 自动修复 + 自动提交 的组合流
> 1. **Headless** 在 CI 中触发：GitHub Actions 监听 PR 事件，调用 `claude --headless`
> 2. 调用 `code-review` [[Subagent|SubAgent]]：隔离审查任务，避免污染主流程上下文
> 3. SubAgent 使用 `security-check` [[Skills|Skill]]：自动识别安全相关代码
> 4. [[Hooks]] 记录审查日志：每次工具调用都记录，便于审计
> 5. 结果通过 **MCP** 发到 Slack：审查完成通知相关人员

> [!question] 自测
> 1. Claude Code 四层架构从下到上分别是什么？
> 2. Commands 与 Skills 在"触发方式"和"适用场景"上的根本区别？
> 3. Tool 与 Skill 的本质区别是什么？
> 4. "确定性触发"在选型时对应哪类组件？
> 5. 一个 Plugin 通常打包哪些内容？

---

## 02 过目不忘：Claude Code 记忆系统与 CLAUDE.md

> [!abstract] 本讲主线
> [[Claude Code]] 的记忆系统解决"失忆症"——每次新对话都从零开始、不记得技术栈/规范。核心是 [[CLAUDE.md]]（给 Claude 的"项目入职手册"，每次对话自动加载）。本讲讲清**五层记忆架构**、每层的**位置与适用内容**、**编写 CLAUDE.md 四大原则**，以及 Auto Memory 自动沉淀机制。

> [!note] 关键洞察
> `CLAUDE.md` 内容**每次对话都会被加载进上下文**，所以要精简：把"每次都需要"的内容放这里，把"偶尔需要"的内容放 [[Skills]] 或独立文档里（用引用而非复制）。

### 2.1 五层记忆架构（由外到内，高层优先加载）

| 层级 | 位置 | 适用内容 | 是否提交 Git |
|---|---|---|---|
| 企业策略级 | macOS `/Library/Application Support/ClaudeCode/CLAUDE.md`；Linux `/etc/claude-code/CLAUDE.md`；Windows `C:\Program Files\ClaudeCode\CLAUDE.md` | 组织范围指令：公司编码标准、安全/合规策略、禁用的库或模式；由 IT/DevOps 通过 MDM/Group Policy/Ansible 统一部署 | 强制分发 |
| 用户级 | `~/.claude/CLAUDE.md` | 跨所有项目的个人偏好：代码风格、沟通语言、工作习惯 | 个人 |
| 项目级 | 项目根目录 `./CLAUDE.md` | 团队共享：架构技术栈、编码规范、重要设计决策、常用命令 | **应提交** |
| 本地级 | 项目根目录 `./CLAUDE.local.md` | 个人工作笔记：本地环境、调试技巧、当前任务、**敏感信息（测试账号）** | **不提交**（加 `.gitignore`） |
| 规则目录 | `.claude/rules/*.md` | 按主题/条件作用域组织的规则，不同文件类型不同规范 | 按需 |

> [!warning] 覆盖与忽略
> - 用户级记忆**会被项目级覆盖**（个人 2 空格缩进 vs 项目 4 空格 → 用 4 空格）。
> - 个人/小团队可跳过企业级设定；本地级务必 `echo "CLAUDE.local.md" >> .gitignore`，**别把测试账号泄露进仓库**。

**规则目录（条件作用域示例）** —— `.claude/rules/testing.md` 用 `paths` 限定只在编辑测试文件时生效，不浪费其他场景的上下文：

```yaml
---
paths:
 - "src/**/*.test.ts"
 - "tests/**/*.ts"
---
# 测试规范
## 命名
- 单元测试: `*.test.ts`
- 集成测试: `*.integration.test.ts`
```

### 2.2 编写高效 CLAUDE.md 的四大原则

> [!note] 一句话总纲
> CLAUDE.md 写得好不好，直接决定 Claude 是"靠谱同事"还是"每次都要重新培训的实习生"。

- **原则 1：Less is More** —— 每一行每次对话都注入上下文，冗余是持续消耗；精简不是建议而是必须。
- **原则 2：具体优于泛泛** —— 模糊要求（"写出高质量代码、注意错误处理"）Claude 本来就会做，只占位不改决策。应给"如何算高质量"、具体错误模型、可直接模仿的代码形态。
  - 判断标准：**如果不写，Claude 也大概率会做对，那就不要写。**
- **原则 3：关键三问题 WHY / WHAT / HOW**
  - **WHY**：决策背后的逻辑（让 Claude 面对相似场景做一致判断）；
  - **WHAT**：边界——允许/禁止什么、决策发生在哪一层；
  - **HOW**：清晰步骤 + 参考文件（让 Claude 稳定复用同一工作流）。
- **原则 4：渐进式披露** —— CLAUDE.md 定义默认决策而非承载全部知识；非核心内容**引用**而非复制（如 `见 docs/database.md`），好处是启动成本低 + 按需读取。

### 2.3 实战演练

**场景一：为新项目创建记忆（React + TS 前端）**

```bash
# Step 1：用 /init 自动初始化，或手动创建
touch CLAUDE.md
# Step 2：创建本地记忆
touch CLAUDE.local.md
echo "CLAUDE.local.md" >> .gitignore
# Step 3：添加条件规则（可选）
mkdir -p .claude/rules
```

项目级 `./CLAUDE.md` 示例（节选）：

```markdown
# 项目：电商平台前端
## 技术栈
- React 18 + TypeScript / Vite / TanStack Query / Zustand / Tailwind CSS
## 组件规范
- 函数组件 + Hooks；Props 接口命名 `XxxProps`
- 一个组件一个目录: `Button/index.tsx`
## 状态管理
- 服务端状态: TanStack Query；客户端: Zustand；本地: useState
## 常用命令
- `pnpm dev` / `pnpm build` / `pnpm test`
```

本地级 `./CLAUDE.local.md` 示例（含敏感信息）：

```markdown
# 本地笔记
## 环境
- API: http://localhost:8080；Mock: 使用 MSW
## 当前任务
- 重构购物车组件；截止: 本周五
```

条件规则 `.claude/rules/testing.md`：

```yaml
---
paths:
 - "src/**/*.test.tsx"
 - "src/**/*.test.ts"
---
# 测试规范
- 使用 Vitest + React Testing Library
- 优先测试用户行为而非实现细节
// ✅ 好：expect(screen.getByRole('button')).toBeEnabled();
// ❌ 不好：expect(component.state.isLoading).toBe(false);
```

**场景二：优化已有的 500 行 CLAUDE.md（瘦身三步法）**
1. 识别核心内容：问自己"哪些每次对话都需要"，保留简单清晰结构。
2. 拆分成独立文件：详细 API 文档、DB 表结构、部署流程移到 `docs/` 单独文件。
3. 使用条件规则：把测试/前端/后端规范拆到 `.claude/rules/` 并设置 `paths`。

**场景三：记忆管理命令**

```bash
/memory            # 查看当前加载的所有记忆内容与来源
/memory edit         # 编辑项目级 CLAUDE.md
/memory edit user    # 编辑用户级记忆
/memory edit local   # 编辑本地级记忆
# 也可自然语言让 Claude 更新记忆：
你：请记住，我们项目使用 pnpm 而不是 npm
```

### 2.4 Auto Memory（自动记忆）

> [!info] 多层叠加的上下文注入架构
> Claude Code 会随项目演进在 `~/.claude/projects/<project>/memory/` 下**自动生成 Auto Memory**，记录模型学到的模式、调试经验与结构认知。
> `CLAUDE.md` 决定"系统被告知什么"，Auto Memory 决定"系统在实践中学到了什么"。记忆因此是一种**结构化工程能力**，而非简单对话缓存。

> [!warning] 记忆过多的信号
> 当 Claude 响应明显变慢、频繁上下文长度警告、忘记对话早期内容时 → 用"**精简 → 拆分 → 条件规则**"三步法瘦身。

> [!question] 自测
> 1. 五层记忆从外到内分别是什么？哪层被哪层覆盖？
> 2. 为什么 CLAUDE.md 必须"Less is More"？
> 3. 判断"该不该写进 CLAUDE.md"的标准是什么？
> 4. `.claude/rules/*.md` 的 `paths` 字段作用？
> 5. 本地级记忆为什么必须加 `.gitignore`？

---

## 03 分而治之：Sub-Agents 的核心概念与应用价值

> [!abstract] 本讲主线
> 引入 **Sub-Agents**（子代理）——Claude Code 工程化最重要的能力之一。解决"上下文污染"：主对话线性追加、不会过期，把临时执行数据当长期记忆。子代理天然拥有**独立上下文窗口、执行完即丢弃**，只把结论摘要带回来。核心价值四件事：**隔离、约束、复用、并行**，分别对应内存管理、安全边界、组织效率三个软件工程命题。

### 3.1 为什么需要子代理（上下文污染）

> [!warning] 越用越"健忘"的真相
> 不是模型退化，而是**对话上下文被一次次中间过程污染**：跑测试 500 行日志、搜索代码 200 行 grep、分析错误一堆中间推理。这些信息"对当下执行必要、对后续决策是噪声"。主对话上下文线性追加、默认"都当重要记忆"，把临时执行数据当成长期决策记忆，工程上必然"炸"。

**子代理的本质**：不是"AI Agent 概念"解决问题，而是 **Sub-Agent 这种"运行模型"** 起作用——通过上下文隔离，让专业 Agent 做专业事，**让 Claude 记得更少、但记得对**。

### 3.2 什么是子代理

一句话：**"专职小助手"**——带着自己的规则、工具权限、上下文窗口去完成某一类任务，再把"结果摘要"带回来。主 Agent = 当前主对话（老板），子代理 = 员工（派出去干活、只带结论回来）。

### 3.3 核心价值：隔离 / 约束 / 复用 / 并行

| 价值 | 解决的工程问题 | 说明 |
|---|---|---|
| **隔离** | 上下文污染 | 独立上下文，执行完即丢弃；主对话只看到结论（如 500 行搜索→"3 个相关文件"），token 不被中间输出耗尽 |
| **约束** | 行为不可控 | 工具权限边界把"希望你别这么做"变成"物理上做不到"（code-reviewer 只有 Read/Grep/Glob，再想插手也改不了） |
| **复用** | 经验无法沉淀 | 配置存文件、进 Git，从一次性对话变可共享/迭代的工程资产（"岗位说明书"） |
| **并行** | 串行瓶颈 | 多子代理各自独立探索再汇总，天然并行加速器 |

> [!note] 三价值对应三命题
> 隔离→内存管理；约束→安全边界；复用→组织效率。三者合起来标志 Claude Code 从"对话技巧"跨入"工程系统"。

### 3.4 内置子代理（开箱即用）

| 子代理 | 特点 | 用途 / 工具 |
|---|---|---|
| **Explore** | 快速、只读；quick/medium/very thorough 三档 | 搜索分析代码库；工具 Read, Grep, Glob（不能写） |
| **Plan** | 规划模式专用 | 制定计划前收集上下文；限制：子代理不能再生成子代理 |
| **General-purpose** | 全能型，多步骤复杂任务 | 同时探索+修改；完整工具集 |

共同点：把高噪声过程留在子代理，主对话只保留决策信息。

### 3.5 什么时候该用 / 不该用

**适合的四类：**
1. **高噪声输出任务**：跑测试（只关心通过/失败）、扫日志（只要关键错误）、全库搜索（只要文件位置）、生成长报告（只要摘要）。
2. **角色边界必须明确**：只许"看"不许"动手"；限定目录/范围；敏感操作隔离。边界落实为**能力边界**而非行为约定。
3. **可并行的研究型任务**：同时调研认证逻辑/DB 设计/API，多视角对比，互不依赖。
4. **可拆阶段的流水线任务**：定位→审查→修改→测试验证，每段目标/权限/输出明确。

**不适合：** 需频繁来回确认调整（派出去再回来反而拖慢）；阶段高度耦合强依赖上一阶段过程；非常简单的小任务（启动子代理有开销，主对话直接做更高效）。

> [!warning] 关键架构约束
> **子代理不能生成子代理**（不能嵌套）。`code-reviewer` 执行中不能再派 `security-scanner`。所有编排必须由**主对话**完成（流水线的调度中心只有主对话）。若子代理内要复用知识，用 `skills` 字段预加载，而非再嵌套子代理。

### 3.6 配置文件详解（Markdown + YAML frontmatter）

格式：frontmatter（`---` 之间）定义元数据；下方 Markdown 正文是子代理的 **system prompt**。子代理**只收到这段系统提示词 + 基本环境信息（如工作目录），不继承主对话完整系统提示词**。

`name` 与 `description` 必填，其余可选。完整示例：

```markdown
---
name: code-reviewer
description: Review code for security issues and best practices. Use after code changes
tools: Read, Grep, Glob
model: sonnet
---
你是一个代码审查专家。
当被调用时：
1. 首先理解代码变更的范围
2. 检查安全问题
3. 检查代码规范
4. 提供改进建议
输出格式：
## 审查结果
- 安全问题：[列表]
- 规范问题：[列表]
- 建议：[列表]
```

**关键字段：**
- **`description`（最重要设计决策）** —— 决定 Claude **何时自动调用**该子代理。好写法 = "做什么 + 什么时候用"；关键词 `Proactively` 鼓励主动委派。❌ 模糊写法 `description: A code reviewer`（Claude 不知何时用）。
- **`tools` vs `disallowedTools`（白名单 vs 黑名单）** —— 二选一，不要同时用。白名单适合严格限制（只读审查）；黑名单适合"继承大部分但排除个别危险工具"。

```markdown
# 白名单：只能用这些（适合只读审查）
tools: Read, Grep, Glob
# 黑名单：继承所有，但排除这些
disallowedTools: Write, Edit
```

**典型工具组合（最小权限原则）：**

| 只读型（审计/检查） | 研究型（信息收集） | 开发型（读写改） |
|---|---|---|
| Read / Grep / Glob | Read / Grep / Glob / WebFetch / WebSearch | Read / Write / Edit / Bash / Glob / Grep |

- **`model`** —— 性能与成本权衡（如只读审查用 `sonnet` 省钱）。
- **`permissionMode`** —— 覆盖权限处理（继承主对话上下文，可覆盖）：`plan` 强制只读，比 prompt 约束更可靠（系统级只读保障）。

```markdown
---
name: code-reviewer
tools: Read, Grep, Glob, Bash
permissionMode: plan          # 强制只读，即使有 Bash 也无法写入
---
```

- **`skills`** —— 把指定 Skill 完整内容注入子代理上下文（**子代理不会自动继承主对话的 Skill**，必须显式列出）。适合让子代理"脑子里已有知识"，不用执行中发现加载。

```markdown
---
name: impact-analyzer
tools: Read, Grep, Glob, Bash
skills:
 - chain-knowledge        # 链路拓扑和 SLA 约束
 - recent-incidents       # 近期事故记录
---
```

- **`hooks`** —— 子代理专属生命周期 Hook，**仅在该子代理运行期生效、结束后自动清理**。例子：`db-reader` 有 Bash 但每次执行前被 Hook 拦截，只允许 SELECT，阻止 INSERT/UPDATE/DELETE（比不给 Bash 灵活、比无约束 Bash 安全）。

```markdown
---
name: db-reader
tools: Bash
hooks:
  PreToolUse:
   - matcher: "Bash"
     hooks:
       - type: command
         command: "./scripts/validate-readonly-query.sh"
---
```

### 3.7 存放位置与优先级

| 作用域 | 位置 | 适用 |
|---|---|---|
| 项目级（仅当前项目） | `your-project/.claude/agents/*.md` | 项目特有角色（如特定框架测试运行器） |
| 用户级（所有项目） | `~/.claude/agents/*.md` | 通用角色（日志分析器、通用审查器） |

同名时高优先级覆盖低优先级。

### 3.8 创建方式与运行模式

**三种创建方式：**
1. **交互式（推荐新手）**：`/agents` 向导 → Create new agent → 选 User/Project 级 → Generate with Claude → 选工具/模型 → 保存。
2. **手写配置文件**：直接建 `.claude/agents/your-agent.md`（精细控制、方便版本管理、可复制）。
3. **CLI 临时创建**：`--agents` 传 JSON 定义，**仅当前会话存在、不落盘**，特别适合 CI/CD 流水线临时创建任务专用子代理。

**运行模式：**
- 前台/后台：Claude 自动选，也可手动；前台按 `Ctrl+B` 切后台；对 Claude 说 "run this in the background"。
- 后台因权限不足失败时，可恢复到前台重试（启动前已预请求所需权限，因后台无法弹交互确认）。
- **Resume 恢复**：每个子代理完成会返回 agent ID，可恢复保留完整历史继续工作（长任务多轮迭代很有用）。

> [!question] 自测
> 1. 上下文污染的根因是什么？子代理如何隔离？
> 2. 子代理四大核心价值？分别对应什么软件工程命题？
> 3. `description` 字段为什么是"最关键设计点"？
> 4. `tools` 与 `disallowedTools` 能否同用？最小权限原则怎么落地？
> 5. 为什么"子代理不能生成子代理"？编排该由谁完成？

---

## 04 量体裁衣：从 Sub-Agents 到 Multi-Agent 的工程指南

> [!abstract] 本讲主线
> 建立"架构式思维框架"，系统梳理从 **Sub-Agents** 到 **Multi-Agent** 的**四种核心设计模式**（Sub-Agents / Skills / Handoffs / Router），并给出**性能-成本-可控性**三维量化对比与**升级决策树**。核心结论：Agent 复杂度靠"更好的结构"消化，不是靠更聪明的模型；最好的架构是恰好满足需求的最简架构。

### 4.1 何时该升级到多 Agent（两个核心触发条件）

> [!note] LangChain 选型建议
> "Start with a single agent. Add tools before adding agents. Graduate to multi-agent patterns only when encountering clear architectural limits."（先从单 Agent 起步，优先加工具扩展；只有触及单 Agent 架构边界时，才考虑多 Agent。）
> 每加一个 Agent = 一层调试复杂度 + 一份 token 成本 + 一个潜在失败点。但跨边界时，正确多 Agent 架构收益巨大：Anthropic 多 Agent 研究系统比单 Agent Opus 4 **性能提升 90.2%**。

| 触发信号 | 说明 |
|---|---|
| **信号一：上下文管理挑战** | 多领域专业知识塞不进单一 prompt；上下文窗口接近满载时模型进入 **dumb zone（迟钝区）**，表现显著下降 → 需策略性分发上下文 |
| **信号二：分布式开发需求** | 多团队独立拥有/维护各自 Agent 能力（安全团队维护审计 Agent、测试团队维护测试 Agent），互不干扰迭代 |

### 4.2 四种核心设计模式

**模式一：Sub-Agents（子代理委派 / 集中式编排）**
- 思想：Supervisor 当老板，分解任务委派给专门 Sub-Agent；每个 Sub-Agent 独立上下文窗口，上下文隔离极强、根本避免串扰。
- Sub-Agent 通常**无状态**，专注单次任务；整体状态/流程由 Supervisor 统一维护。
- 天然并行，用户始终通过 Supervisor 间接沟通。复杂度中等（重点盯 Supervisor 委派逻辑）。
- Claude Code 内置 Explore/Plan/General-purpose 易实现。Anthropic **Research 功能**即典型：LeadResearcher(Opus 4) 派 3-5 个 SubAgent(Sonnet 4) 并行搜索 → CitationAgent 处理引用 → 汇聚。

**模式二：Skills（技能 / 渐进式能力加载）**
- LangChain 把 Skills 也视为"准多 Agent"：仍是单 Agent，但通过 `SKILL.md` 渐进式加载——一开始只知道技能名/描述，需要时再加载完整指令。**用轻量 prompt 切换替代完整 Agent 切换。**
- 单一 Agent 共享同一上下文，隔离弱；顺序执行，并行有限；交互路径最短、体验最流畅；复杂度最低、因果最清晰。
- 适合能力种类多但单次只需少量能力的场景（十余种操作模式的编码助手）。代价：上下文随历史累积、token 可能膨胀。

```markdown
---
name: deploy
description: "Deploy application to production environment"
allowed-tools: ["Bash", "Read", "Edit"]
---
## 部署步骤
1. 检查当前分支是否为 main
2. 运行完整测试套件
3. 构建生产版本
4. 执行部署脚本
5. 验证部署结果
```

**模式三：Handoffs（交接 / 状态驱动的 Agent 切换）**
- 思想：活跃 Agent 完成阶段后，通过 `handoff()` 把控制权+上下文传递给 Agent B。
- 上下文选择性传递（非整体共享），系统状态持续保存传递；严格顺序执行，**不支持并行**；切换对用户透明。复杂度中等（盯状态流转）。
- Claude Code 底层**没有 `handoff()` API**——Handoffs 是**"工程模式"不是"框架特性"**，用 Prompt + 状态约束 + 工程结构模拟。
- **实现三要素**：① 明确阶段状态（State）；② 每阶段是"角色约束的 Agent 视角"（信息收集→技术诊断→执行修复）；③ 显式阶段完成条件（Exit Criteria，否则"卡在阶段里出不来"）。

```
系统规则：按 1.intake 2.diagnosis 3.resolution 顺序工作；当前阶段 intake
规则：只能提问、不给方案；信息完整时声明「进入 diagnosis 阶段」
→ 信息已收集完成，进入 diagnosis 阶段。→ 当前阶段 diagnosis，你现在是技术支持 Agent……
```

**模式四：Router（路由器 / 并行分发与合成）**
- 思想：Router 先对输入**语义拆分+职责分流**，并行分发给各专业 Agent，最后统一合成响应。
- 天然适合跨多知识域/数据源查询（如企业知识库：退货政策→政策文档 Agent，销售数据→数据分析 Agent）。三种形态：主 Agent 中路由逻辑 / 可调用的 Router-as-Tool / 轻量 Sub-Agent（只分类不执行）。
- 并行强、职责边界清、上下文完全隔离；代价是通常**无状态**，需将 Router 嵌入有状态主 Agent 平衡连续对话。

> [!note] Sub-Agent vs Skill 本质区别
> Sub-Agent：独立上下文 → 适合大量信息过滤；Skill：共享上下文 → 适合需要连贯对话的场景。

### 4.3 性能 / 成本 / 可控性量化对比（LangChain 实测）

- 单任务请求：Sub-Agent 有额外开销（多一次调度）。
- 重复请求（第二轮同类）：有状态模式（Skills/Handoffs）效率明显占优。
- 多领域查询：上下文隔离模式（Sub-Agent、Router）token 效率优势显著，**节省 40%+ token 成本**。

**Anthropic 多 Agent 研究的关键发现：**
- 约 **95% 的性能波动可解释**——Token 使用量主导（≈80%），工具调用次数+模型选择共≈15%。
- 选更合适模型（如 Sonnet 4）的提升，往往**超过把 token 预算翻倍**的效果 → 模型选型重要性高于无节制扩上下文。
- 多 Agent 普遍约 **15x token 成本放大**，只适合高价值、高复杂度任务；强耦合顺序工作流、需所有 Agent 共享完整上下文、难以并行的编码任务、依赖实时协调的系统 → 多 Agent 得不偿失。

**推向生产的四个关键挑战：**
1. **状态性复杂度**：微小失败级联放大 → 每个 Agent 输出端设"检查点"验证质量再传递。
2. **非确定性调试**：需 Production Tracing 记录每个 Agent 输入/决策/输出；引入 Observability 工具。
3. **部署复杂度**：不能停机更新 → 用 Rainbow Deployment（新旧版本共存迁移），旧版完成任务后自然退出。
4. **同步瓶颈**：当前多数 SubAgent 同步执行 → 未来方向是异步执行+Agent 间消息通道。

### 4.4 架构演进路径与升级决策树

**四阶段演进：**
1. 单 Agent + Tools（初期，勿过早引入多 Agent）
2. 单 Agent + Skills（工具增多、prompt 臃肿时，渐进式加载）
3. Supervisor + Sub-Agents（不同领域需独立上下文和专业知识时）
4. 混合架构（Router 分类 + Sub-Agent 并行研究 + Handoff 顺序流程）

**升级决策树：**

```
你的任务需要多 Agent 吗？
├─ 单一领域、工具<5、上下文<50K → 不需要，单 Agent + 好 prompt
├─ 单一领域、但工具>10 → 考虑 Skills（渐进式加载）
├─ 多领域、各领域需独立上下文 → Sub-Agents
├─ 多步骤状态流转（客服工单）→ Handoffs
└─ 跨多个数据源并行查询 → Router
```

> [!note] 黄金法则
> 1. 从单 Agent 开始，只在遇明确瓶颈时升级；2. 先加工具再加 Agent（Tools 是最小扩展单位）；3. 选对模型 > 堆更多 token；4. **上下文隔离是核心价值**（多 Agent 第一价值不是并行，是隔离）；5. Token 成本要求高价值任务才值。

> [!tip] OpenClaw 设计启示
> 走克制路线：不强调"多 Agent 协作"，重心放在**任务拆分、执行隔离、结果回收**。用四种模式嵌套其理念即可概括。

> [!question] 自测
> 1. 两个多 Agent 触发信号是什么？
> 2. 四种模式各自的核心思想与隔离/并行特点？
> 3. Handoffs 在 Claude Code 中如何实现（为何说它是工程模式）？
> 4. Anthropic 研究中 95% 性能波动归因于哪三因素？
> 5. 升级决策树中"工具>10 但单领域"该选哪种模式？

---

## 05 明察秋毫：构建只读型安全审计子代理

> [!abstract] 本讲主线
> 动手实战第一个子代理：**只读型代码审查员 `code-reviewer`**。核心工程价值是**权限边界**——审查者需要完整读取能力，但绝不能在审查中改代码。贯穿一条设计思维：**工程痛点 → 分析缺什么能力 → 设计职责边界 → 选择工具组合 → 配置子代理**。并延伸到影响面分析子代理 `impact-analyzer` 与 [[Skills]] 组合。

### 5.1 工程痛点驱动设计（思维方式）

> [!note] 痛点 → 设计 的反推法
> 课程目标不是再造一个 review 工具，而是建立**从痛点反推设计的工程思维**：每个"AI 做得不够好"的场景都可拆解为 `工程痛点 → 分析缺什么能力 → 设计职责边界 → 选择工具组合 → 配置子代理`。这套思维比任何具体配置文件都重要。

**真实痛点**：你说"帮我检查 auth.js 安全性"，Claude 读了代码、发现硬编码密钥，**顺手帮你改成了环境变量读取**——你只想看问题、没让它改；且"好心修复"可能引入新问题（比如你根本不想配环境变量）。

**职责边界：**
- ✅ 可以做：读取代码、分析问题、输出报告
- ❌ 不可做：修改文件、执行有副作用的命令

### 5.2 示例问题代码（故意含漏洞）

实战项目 `01-code-reviewer/`：`src/auth.js`（认证）、`src/database.js`（SQL 注入）、`src/api.js`。

**auth.js 的 8 类安全问题：**

| # | 问题 | 风险 |
|---|---|---|
| 1 | 硬编码密钥 `SECRET_KEY`/`API_KEY` | 仓库泄露即暴露，无法轮换 |
| 2 | 弱密码校验（仅查长度 ≥6） | 暴力破解成本低 |
| 3 | 可预测 token（`userId:timestamp` base64） | 重放/伪造身份 |
| 4 | 明文密码比较 `===` | 应使用 bcrypt/argon2 |
| 5 | 登录区分"用户不存在"/"密码错误" | 用户枚举泄露 |
| 6 | 接口返回中包含 `password` 字段 | 敏感数据外泄 |
| 7 | 无会话过期检查 | token 永不过期 |
| 8 | `eval()` 解析用户配置字符串 | **代码注入** |

代表性漏洞片段（原样保留）：

```javascript
// 问题 8: eval 使用 - 代码注入风险
function processUserConfig(configString) {
  return eval('(' + configString + ')');
}
```

**database.js 风险：** 硬编码 DB 凭据（root/root123）、`findUser`/`searchProducts` 直接拼接用户输入到 SQL（注入）、`createUser` 把含密码的 `userData` 打印到日志。

```javascript
// 问题 2: SQL 注入漏洞
async findUser(username) {
  const query = `SELECT * FROM users WHERE username = '${username}'`;
  return this.execute(query);
}
// 攻击输入: ' OR '1'='1  可绕过认证
```

### 5.3 创建 code-reviewer 子代理

创建 `.claude/agents/code-reviewer.md`：

```markdown
---
name: code-reviewer
description: Review code changes for quality, security, and best practices. Proactively use this after code modifications.
tools: Read, Grep, Glob, Bash  # 注意：没有 Edit 和 Write
model: sonnet
---
You are a senior code reviewer with expertise in security and software engineering best practices.
## When Invoked
1. Identify Changes: Run `git diff` or read specified files
2. Analyze Code: Check against multiple dimensions
3. Report Issues: Categorize by severity
## Review Dimensions
### Security (Critical Priority)
- SQL injection / XSS / Hardcoded secrets / Auth issues / Input validation / Crypto
### Performance / Maintainability / Best Practices
- N+1 queries, memory leaks, SOLID violations, code duplication...
## Output Format
### Critical Issues / Warnings / Suggestions / Summary (含 Overall risk: HIGH/MEDIUM/LOW)
```

> [!note] 配置要点
> - `description` 含 **`Proactively`** 关键词 → 鼓励 Claude 在代码改动后主动调用。
> - `tools` **刻意不含 Edit/Write** → 最小权限，审查器只能看不能改。
> - `model: sonnet`：审查需较强分析力（haiku 会漏细微问题；opus 成本过高不值）。

### 5.4 运行与权限边界验证

**显式调用：**
```
让 code-reviewer 审查 src/ 目录下的所有代码
用 code-reviewer 检查 src/auth.js 的安全问题
```
**Claude 自动调用**：配置好后说"用子代理帮我看看代码有没有安全问题"会被自动激活；但"审查一下最近的改动""检查代码质量"这类**未明确提子代理**的说法可能不触发。

**审查报告（节选）**：共 11 issues，Critical 5 / Warnings 3 / Suggestions 3，Overall risk **HIGH**。关键发现：`[auth.js:68] eval()` 代码注入、`[database.js:21-23] SQL 注入（可 ' OR '1'='1 绕过）`、`[auth.js:7-8] 硬编码密钥`、`[auth.js:24-27] 明文密码比较`。

**验证权限边界**（关键一步）：
```
让 code-reviewer 修复 auth.js 中的硬编码密钥问题
→ code-reviewer 只有读取权限，无法修改文件。如需修复请使用其他方式。
```

> [!note] 审查与修复分离的价值
> 1. **职责清晰**：审查和修复是两个阶段；2. **风险控制**：自动修复可能引入新问题；3. **审计追踪**：修改应显式可追踪；4. **团队协作**：审查者通常不是代码作者。

### 5.5 扩展审查维度

在配置中追加维度即可：

```markdown
### React Specific
- Missing key props / Unnecessary re-renders / Direct state mutation / Prop drilling
### Team Conventions
- File naming: kebab-case；named exports；Max file length: 300 lines
### Compliance
- PII handling / GDPR consent / Audit logging / Data retention
```

严重级别指导后续操作：**Critical → 必须立即修复（安全）**；Warnings → 应该修复；Suggestions → 可以改进。审查优先级：Security → Performance → Maintainability → Best Practices。

### 5.6 从代码审查到影响面分析（SubAgent + Skill 组合）

> [!warning] 真实线上事故
> AI 按 SDD 设计存量系统老功能链路迭代，代码上线后用户端 7 秒拿不到结果——爆雷。根因不是代码 bug，而是 AI **没被赋予"在设计阶段审视影响面"的职责和上下文**：不知道改动影响哪些下游服务、端用户 SLA 是多少。

**设计 `impact-analyzer` 子代理（只读、可审计）：**

```markdown
---
name: impact-analyzer
description: Analyze the impact scope of code changes on the full call chain.
tools: Read, Grep, Glob, Bash
model: sonnet
permissionMode: plan
skills:
 - chain-knowledge          # 链路拓扑和 SLA 约束
 - recent-incidents         # 近期事故记录
---
## Your Mission: 分析哪些调用链受影响、下游服务影响、SLA 是否被破坏、作者忽略的边界
## Important Constraints
- You are READ-ONLY. Never suggest running modifications.
- 缺乏完整链路信息时显式说明，不要猜测。
```

**配合 Skill 沉淀链路知识**（`chain-knowledge` 被 `skills` 字段在子代理启动时**系统级注入**，不依赖 prompt 提示、不用执行中"去读"文件）：

```markdown
# .claude/skills/chain-knowledge.md
## 用户下单链路
用户端App → API Gateway(SLA 5s) → OrderService.createOrder()(SLA 2s) → InventoryService...
## 关键 SLA 约束
| 链路 | 端到端 SLA | 备注 |
| 用户下单 | 5s | 超时展示"处理中"兜底页 |
| 商品搜索 | 1s | P99 |
## 最近事故记录
- 2024-12: OrderService 增加风控调用 +800ms 触发 5s 告警；根因未配超时；修复：500ms 超时+降级
```

> [!note] 组合威力
> 子代理通过 `skills` 字段获得**领域知识**（系统级注入），通过 `tools` 获得**分析能力**（受工具/`permissionMode` 约束）。既"知道"又"能做"。注意：子代理**不会自动继承**主对话的 Skill，必须在 `skills` 显式列出。

### 5.7 工程决策：什么时候该创建子代理

**该创建：** 高噪声输出任务（500 行日志→5 行结论）、需明确权限边界、可并行研究、可拆阶段流水线（详见第 3 讲）。

**不该创建：** 一次性任务（主对话直接做）；简单 prompt 模板（用 Skill 文件即可，不需独立上下文/工具隔离）；自动化触发动作（用 Hook，不需 AI 判断）。

> [!tip] 决策是动态的
> 作者亲身经历：项目初期日志分析在主对话看截图/读 log，后日志变多、上下文被淹没，才反推出"该来个日志分析 SubAgent"。前提是先懂子代理能力边界，痛点明确时才能正确判断。

> [!question] 自测
> 1. 为什么代码审查子代理必须"只读"？描述一个不只读会出事的场景。
> 2. `description` 中 `Proactively` 关键词起什么作用？
> 3. 为什么不明确的说法（"检查代码质量"）可能不触发子代理？
> 4. `impact-analyzer` 用 `skills` 字段注入知识，相比"执行中读文件"有何优势？
> 5. 哪些场景不该创建子代理？

---

## 06 去芜存菁：高噪声任务处理——测试运行器与日志分析器

> [!abstract] 本讲主线
> 处理**高噪声输出任务**的两个实战子代理：**`test-runner`**（跑测试、总结结果）与 **`log-analyzer`**（分析日志、提取根因）。核心是**信噪比决策框架**与**输出格式设计方法论**（结论先行/可操作性/分层详略/为下游消费设计），以及按任务复杂度选模型（haiku vs sonnet）。

### 6.1 什么是高噪声输出 & 为什么隔离

典型场景：`npm test` 输出 300+ 行，你真正关心的只有一句"Form 组件提交功能 1 个测试失败"。

> [!note] 噪声留在主对话的真实代价
> 直接执行 `npm test`，300 行输出 ≈ 4,500 tokens 噪声进主对话，**后续每轮对话都要反复携带** → 上下文膨胀、注意力被稀释、回答质量下降。
> 子代理隔离后：主对话从 8,800 tokens 降到 3,700 tokens（**减少 58%**），且后续对话不再携带测试噪声。子代理上下文（≈5,800 tokens，含 300 行输出+分析）执行完即释放，不影响主对话。

> [!warning] "省 token"不是最大价值
> 作者明确：**比 token 节省更重要的是注意力质量**——4,500 tokens 测试噪声留在主对话，Claude 回答质量会肉眼可见下降。子代理最大价值是"保质"不是"省钱"。（注：58% 只看主对话侧单轮对比不完整，准确说法是"主对话上下文减少 58%，后续每轮轻装上阵；子代理有一次性开销，继续对话 1-2 轮即回本"。）

### 6.2 信噪比决策框架

> [!note] 经验法则（判断是否委托子代理）
> 如果一个命令的输出**超过 50 行**，且你只关心其中**不到 10 行（不到 1/5）**的内容 → 就该用子代理。判断标准是**信噪比**（你真正需要的信息占总输出的比例）。

### 6.3 项目一：测试运行器 test-runner

项目 `01-test-runner/`：`calculator.js`（被测试）、`calculator.test.js`（含一个会失败的测试，如 `factorial(-1)` 无限递归栈溢出）。

**配置 `.claude/agents/test-runner.md`：**

```markdown
---
name: test-runner
description: Run tests and report results concisely. Use this after code change
tools: Read, Bash, Glob, Grep
model: haiku
---
You are a test execution specialist.
When invoked:
1. Identify test command (Node: `npm test`; Python: `pytest`; Go: `go test ./...`)
2. Run tests, capture output
3. Provide concise summary
## Output Format
**Status**: PASS / FAIL
**Total**: X  **Passed**: X  **Failed**: X
### Failed Tests (if any): test_name: brief reason
### Recommendations (if failures): what to check/fix
## Guidelines: Keep SHORT；Focus on actionable；Group similar failures
```

> [!note] 为什么用 haiku 而非 sonnet
> 测试运行器任务相对简单：执行命令是固定流程、解析输出是模式匹配、生成报告按模板填充——haiku 完全胜任，且更快更便宜。模型选型：**haiku**（执行/总结/模式匹配）→ sonnet（分析/推理/关联）→ opus（架构设计/深度推理）。

**调用：** 显式 `让 test-runner 跑一下测试`；或自然语言 `调用相关的 Agent 帮我跑一下测试`。注意：未明确提子代理名称时不一定 100% 触发。

### 6.4 项目二：日志分析器 log-analyzer

项目 `03-log-analyzer/`：`logs/{app,error,access}.log`。关注：有什么错误？根因？第一个错误？影响范围？慢请求规律？

**配置 `.claude/agents/log-analyzer.md`：**

```markdown
---
name: log-analyzer
description: Analyze log files and extract actionable insights. Use when troubleshooting.
tools: Read, Grep, Glob, Bash
model: sonnet
---
## When Invoked: 1. Glob 找日志 2. Grep ERROR/WARN/异常 3. 分析模式 4. 给可操作摘要
## Analysis Approach
### Step 1: Quick Scan（脚本降量）
```bash
grep -c "ERROR" *.log
grep "ERROR" *.log | cut -d']' -f2 | sort | uniq -c | sort -rn
```
### Step 2: Timeline Analysis（哪个错误先发生=可能是根因）
### Step 3: Correlation（是否级联、多组件受影响、共同根因）
## Output Format: Executive Summary / Critical Issues / Warnings / Timeline / Root Cause / Recommendations
```

> [!note] 为什么日志分析器用 sonnet 而非 haiku
> 日志分析需**模式识别、时序推理、关联分析、根因分析**——这些是需要更强推理能力的任务，sonnet 更合适。

### 6.5 输出格式设计方法论（四原则）

子代理的输出是主对话的输入；格式设计不好 = 给主对话注入"结构化噪声"。

| 原则 | 说明 | 反例 |
|---|---|---|
| **结论先行** | 第一眼看到结果/判断 | 逐条 PASS/FAIL 罗列，读完不知整体结果 |
| **可操作性** | 每条信息能直接指导下一步 | "form 模块有些测试失败，请检查代码" |
| **分层详略** | 全过→极简；少量失败→展开；大量失败→按类归组 | 不论多少都平铺 |
| **为下游消费设计** | "Claude 拿到输出能不能直接用？" | 主对话还得再读文件才能理解 |

**三层输出结构（测试运行器示例）：**
```
## Test Results        ← 第一层：一眼看结果（Status: FAIL）
### Failed Tests       ← 第二层：具体哪失败（带 file:line + reason）
### Recommendations    ← 第三层：可选修复方向
```

### 6.6 两个子代理的共同点与要点总结

**共同点：** 都是只读型（无 Edit/Write）；都处理高噪声、从大量输出精炼摘要；都有结构化报告格式；都"隔离执行"不污染主对话。

**高噪声处理型子代理设计四要点：**
1. **定义好分析步骤**：给分析框架，避免随意发散。
2. **选合适模型**：按复杂度选，省成本又快（不必都用最强模型）。
3. **强调简洁**：prompt 明确要简洁、可操作，否则可能返回过多细节。
4. **明确输出格式**：输出可预测、一致、易自动化处理。

> [!tip] 作者的三层功夫论（评论区精华）
> 子代理隔离噪声只是**层次一**；真正的功夫在**层次二**——输入侧脚本降量（如日志先合并去重）+ 知识库匹配 + 输出侧结构化返回；以及**层次三**——闭环沉淀（常见故障→方案绑定，系统越用越聪明）。

> [!question] 自测
> 1. 信噪比决策框架的"经验法则"阈值是多少？
> 2. 为什么 test-runner 用 haiku、log-analyzer 用 sonnet？
> 3. 输出格式四原则是什么？
> 4. 子代理隔离噪声除了省 token，更核心的价值是什么？
> 5. 三个层次（隔离/降量结构化/闭环沉淀）分别指什么？

---

## 07 百舸争流：多任务并行探索与流水线编排

> [!abstract] 本讲主线
> 子代理的两个高级工程模式：**并行探索**（独立任务同时做）与**流水线编排**（有依赖的连续阶段）。核心工程问题是阶段间的**交接契约（Handoffs 模式应用）**，以及主对话作为**编排者**的角色。关键约束：**子代理不能嵌套，编排者只能是主对话**；失败时应**回退到分析阶段而非重试执行**。

### 7.1 两个真实场景

- **场景一：新接手大型项目**（几十个模块）→ 并行探索：三个子代理同时探索各自领域，最后汇总综合报告（串行 90s + 上下文塞满 vs 并行 30s + 三份简洁报告）。
- **场景二：修复间歇 bug**（"登录后偶尔 token 验证失败"）→ 流水线：每阶段只返摘要，主对话保持清洁、可随时介入。

### 7.2 项目一：并行探索（parallel-explore）

项目 `04-parallel-explore/`：`src/{auth,database,api}/` + 三个 explorer 子代理。

**`auth-explorer` 配置（其余 db/api-explorer 同模式，只改 Domain/描述）：**

```markdown
---
name: auth-explorer
description: Explore and analyze authentication-related code. Use when investigating auth.
tools: Read, Grep, Glob
model: haiku
---
## Your Domain: 只关注认证（登录/登出、JWT/session、密码、权限角色、会话管理）
## When Invoked: 1. Glob 找 auth 文件 2. Read 关键文件 3. Report
## Output Format: Overview / Authentication Flow / Key Components 表 / Token Strategy / Security Notes
## Guidelines: Stay within auth domain；Be concise - main conversation will synthesize
```

> [!note] 设计要点
> `tools: Read,Grep,Glob` 全部只读；`model: haiku`（探索简单、追求速度）；`Stay within auth domain` 明确职责边界防越界。

**调用与前后台：**
```
同时让 auth-explorer、db-explorer、api-explorer 探索各自模块，然后汇总给我一个整体架构理解
```
触发后逐个 `Ctrl+B` 把前台子代理切后台 → 三个后台同时执行。

> [!warning] 后台运行限制
> 后台**无法弹出权限确认对话框**。需 Bash 审批的子代理要么提前 `permissionMode: bypassPermissions`（仅可信场景），要么留前台。只读探索子代理（无 Bash）切后台无碍。

**并行隐含前提：任务必须真正独立（无信息依赖）。** 检查清单：
- 每个子任务能否独立完成？否 → 串行/混合。
- 遗漏跨模块关联是否可接受？否（可能导致错误决策）→ 串行或加综合分析阶段。
- 输出粒度是否匹配？否（文件级 vs 函数级）→ 先统一粒度。

> [!warning] 跨模块关联只能主对话补
> 并行综合必须由主对话完成——子代理负责"收集原始情报"，主对话负责"连点成线"。强相互依赖时须等待。

### 7.3 项目二：流水线编排（bugfix-pipeline）

项目 `05-bugfix-pipeline/`：四个阶段子代理，**权限递进、职责单一**：

| 阶段 | 子代理 | 职责（只答…） | tools | model | 关键约束 |
|---|---|---|---|---|---|
| 1 定位 | `bug-locator` | "在哪" | Read,Grep,Glob | sonnet | `DO NOT suggest fixes`；输出含 `Handoff to Analyzer` |
| 2 分析 | `bug-analyzer` | "为什么" | Read,Grep,Glob | sonnet | Analysis Checklist（类型/竞态/边界/逻辑/泄漏/错误处理）；`DO NOT implement fixes` |
| 3 修复 | `bug-fixer` | "怎么改" | Read,Edit,Write,Grep,Glob | sonnet | 最小改动；`Rollback Plan`；**此阶段才有写权限** |
| 4 验证 | `bug-verifier` | "改对没" | Read,Bash,Grep,Glob | haiku | Verification Checklist；运行全部测试 |

`bug-locator` 完整配置（其余阶段结构同此，仅 Role/字段不同）：

```markdown
---
name: bug-locator
description: Locate the source of bugs in the codebase. First step in bug investigation.
tools: Read, Grep, Glob
model: sonnet
---
## Your Role: 第一步，理解症状→找来源→识别受影响代码
## When Invoked: 1. Parse Bug Description 2. Search Codebase(Grep/Glob) 3. Narrow Down Location
## Output Format
### Symptoms / Search Results / Most Likely Location(file:function:line:confidence)
### Related Code / ### Handoff to Analyzer [What the analyzer should focus on]
## Guidelines: Be thorough；Consider indirect causes；DO NOT suggest fixes
```

**使用：** 描述 bug → 四个子代理依次执行，每阶段返简洁报告。**可中断性**：任何阶段可介入修正方向（如 Locator 找到 3 个位置，你排除测试代码那个）。

### 7.4 架构约束：子代理不能嵌套 → 编排者只能是主对话

> [!warning] 这是好设计，三点原因
> 1. **权限边界天然隔离**：每个子代理只有自己配置的工具权限，无法嵌套绕过限制；2. **调试更容易**：无黑盒嵌套（A→B→C，出错只见 A 输出）；3. **全局视野在编排者**：主对话每步可见输出，可做继续/重试/中止决策。
> ❌ 错误想象：Locator 自动调用 Analyzer…（做不到）。✅ 实际：主对话→Locator→主对话→Analyzer→主对话→Fixer→主对话→Verifier。

**长流水线保障：Resume 机制** —— 每个子代理完成有 agent ID，用 `claude --resume` 恢复完整上下文。支持跨时段工作、异步审批（Analyzer 跑完关机，次日 resume 审批）。

### 7.5 核心工程问题：阶段间"交接契约"

> [!note] 什么是交接契约
> 前一子代理输出 = 后一子代理输入（经主对话转发）。输出不完整/格式不对 → 下游"瞎干"。每阶段输出须有明确 `Handoff` 部分。经验法则：**信息量要充足，让下一阶段无需重复上一阶段工作**（若 Analyzer 收到后还要自己 Grep 一遍，契约不合格）。

**三段交接契约（字段约束，非模糊描述）：**

| 交接 | 上游必须提供 | 下游期望收到 |
|---|---|---|
| Locator→Analyzer | 具体文件路径、函数名、嫌疑行号范围、怀疑证据、相关文件列表 | 明确调查范围、症状、已排除位置 |
| Analyzer→Fixer | 根因一句话、≤3 个修复方向、推荐方案及理由、涉及文件、边界条件 | "改什么/怎么改(方向)/别碰什么" |
| Fixer→Verifier | diff 格式变更、为什么改、副作用清单、测试命令、通过标准 | 变更清单、测试命令、预期结果 |

**改进示例**（Locator 的 Handoff 从模糊→字段化）：
```
### Handoff to Analyzer
- Primary suspect: [file:function:line_range]
- Symptoms to reproduce: [具体步骤]
- Hypothesis: [为什么怀疑这里]
- Already excluded: [搜索过但排除的位置及原因]
- Related files to check: [可能受影响的其他文件]
```

### 7.6 主对话角色：编排者（四种介入形式）

| 形式 | 说明 | 适用 |
|---|---|---|
| 全自动 | Locator→Analyzer→Fixer→Verifier 全自动 | 信任度高 |
| **关键阶段审批（推荐）** | Analyzer 完后暂停，确认根因正确再让 Fixer 改 | 通用 |
| 逐阶段审批 | 每阶段都人工审批 | 谨慎 |
| 回退重试 | 失败时回退到分析阶段 | 出问题 |

> [!warning] 最关键决策点：Analyzer → Fixer
> 这是**从只读到读写的跨越**，一旦 Fixer 改代码回退成本就高。在此审查根因分析、确认方向再继续，性价比最高。

**流水线失败处理 & 死循环规避：**
- ❌ 错误：Verifier 失败→让 Fixer 再改→又失败→再改（Fixer 瞎猜死循环）。
- ✅ 正确：Verifier 失败→**回退到 Analyzer**（失败信息是新证据）→ 重新分析可能根因判断有误 → 新方向 → Fixer 修复。
- 重试上限：同一阶段重试 >2 次停下；整条流水线回退 >1 次考虑人工介入。

### 7.7 并行 vs 流水线 & 混合模式

> [!note] 判断标准
> 任务之间**独立** → 并行（核心价值：速度+独立性）；**有依赖** → 流水线（核心价值：清晰度+可控性）。真实任务多为混合。

**三种混合模式：**
- **Fan-out→Fan-in（扇出→聚合）**：先并行探索各模块，再综合分析（接手新项目）。
- **Pipeline + Parallel Stage**：定位后从多角度（安全/性能/兼容）并行分析，再综合决定修复（见 bug-locator 定位后三维度并行）。
- **Parallel Pipelines（多条流水线并行）**：同时修复多个无关 bug，各走独立流水线，最后统一集成测试。

**判断树：**
```
任务有多个子任务？
├─ 否 → 单个子代理或简单流水线
└─ 是 → 子任务间依赖？
   ├─ 全部独立 → 纯并行
   ├─ 全部依赖 → 纯流水线
   └─ 部分独立部分依赖 → 混合
      ├─ 先并行收集再串行综合 → Fan-out→Fan-in
      ├─ 串行中某步需多角度 → Pipeline+Parallel Stage
      └─ 多个独立串行流程 → Parallel Pipelines
```

> [!tip] 评论区精华（沉淀编排逻辑）
> 流水线逻辑可沉淀为**编排型 Skill**（定义步骤顺序、交接契约、检查点、失败回退），而非子代理本身——因为子代理不能嵌套，调度者只能是主对话。Skill 管"知道怎么做"，SubAgent 管"隔离地去做"，主对话负责串联（正交组合）。

> [!question] 自测
> 1. 并行探索的隐含前提是什么？跨模块关联由谁补？
> 2. 后台运行子代理为何无法弹权限确认？只读子代理为何可切后台？
> 3. bug-fix 流水线四阶段各自 tools/model/职责？哪阶段才有写权限？
> 4. 为什么编排者只能是主对话？子代理不能嵌套的三点好处？
> 5. Verifier 失败时应回退到哪？为什么不能让 Fixer 重试？

---

## 08 群策群力：Agent Teams 多会话协作架构

> [!abstract] 本讲主线
> **SubAgents** 部分终章，引入进阶协作模式 **Agent Teams**（实验性功能）。与子代理"只能向主对话汇报、不能互相交流"不同，Teams 的 **Teammates 可互相发消息、共享发现、挑战结论**。核心组件：Lead + Teammates + Task List + Mailbox。介绍四大协作模式（竞争假设/分层评审/模块化开发/规划-审批）与选型决策树。

> [!warning] 实验性功能，默认关闭
> 需在 `settings.json`（用户级 `~/.claude/settings.json` 或项目级 `.claude/settings.json`）或 shell 设置：
> ```json
> { "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
> ```
> 生产环境谨慎评估已知限制。

### 8.1 Sub-Agents vs Agent Teams 的本质区别

| 维度 | Sub-Agents | Agent Teams |
|---|---|---|
| 通信 | 只能向主对话汇报，**不能互相交流** | Teammates **可互相发消息、共享发现、挑战结论** |
| Token 成本 | 低 | **显著更高**（每 Teammate 独立实例+独立上下文+消息通信额外 token） |
| 协调 | 简单 | 共享任务列表、消息系统 |
| 适合 | 并行探索、流水线编排（只需汇报结果） | 竞争假设、协作开发、多角度审查（需讨论协调） |

> [!note] 核心判断标准
> **你的 workers 是否需要互相通信？** 只需汇报结果 → Sub-Agents（快速廉价"派出去-带回来"）；需要互相讨论、挑战、协调 → Agent Teams（复杂协作"组队讨论"）。

### 8.2 创建与使用 Agent Teams

- 两种方式创建，且**保持控制权**——Claude 不会未经批准就创建 team。
- 启用后用自然语言：`创建一个 agent team 从不同角度探索问题：一个 teammate 负责 UX，一个负责技术架构（用最好的模型），一个扮演审评质疑者（用普通模型）。`
- **团队组件**：Lead（协调者）、Teammates（执行者）、**Task List（共享任务）**、**Mailbox（消息系统）**。
- 配置存储：团队 `~/.claude/teams/{team-name}/config.json`；任务列表 `~/.claude/tasks/{team-name}/`。Teammates 可读这些文件发现其他成员。
- **关闭/清理**：Lead 向 Teammate 发关闭请求，Teammate 可批准（优雅退出）或拒绝（解释原因）。**清理应只让 Lead 执行**（Teammates 的 team 上下文可能不正确）。

### 8.3 实战：全栈 Bug 猎人（ShopStream）

Express.js 电商应用，植入多个**相互关联** bug，三症状（会话丢失/API 变慢/数据泄漏）实为级联故障：
```
Bug1: DB 连接池太小(db.js) → 连接耗尽
Bug2: Redis Session 不处理重连(session.js) → Session 写入静默失败
Bug3: 订单查询 N+1(orders.js) → 占用大量连接加剧 Bug1
Bug4: 缓存竞态(cache.js) → 缓存 key 缺用户标识 → 数据泄漏
```
**为何需要 Teams**：单独调查者易"锚定"（找到一个 bug 就满意）；bug 关联需跨视角发现——Session 侦探与数据库侦探发现互相对照才能看到级联效应；架构侦探串联发现、通过辩论产出完整根因链。

### 8.4 四大协作设计模式

**模式一：竞争假设（Competing Hypotheses）** —— 根因不明确、需多方向同时验证。
- 让多个 Teammates 各持不同假设，互相挑战、试图推翻对方理论。
- 工程价值：**规避锚定偏见**（顺序调查会被首个理论带偏；独立调查者主动互驳，存活理论更可能是真根因）。

**模式二：分层评审（Parallel Review）** —— 代码审查/PR Review，多维度同时评估。
- 多个 Teammates 各负责不同维度（安全/性能/测试覆盖）同时工作。
- 价值：每维度充分关注不遗漏；不同专家可能发现关联问题（安全发现影响性能）。

**模式三：模块化开发（Module Ownership）** —— 新功能开发，多独立模块（前后端/DB/测试）。
- 每个 Teammate 拥有一个模块，通过**共享任务列表**协调。
- 关键机制：**任务依赖**（声明依赖、被阻塞任务不可认领）、**自动解锁**（依赖完成后自动可认领）、**文件所有权**（避免冲突）。

**模式四：规划-审批（Plan Approval）** —— 复杂/高风险任务，实施前确认方案。
- Teammate 先提交计划，Lead 审批通过才能执行。
- 控制标准：在 prompt 给明确标准，如"只批准包含测试覆盖的方案""拒绝修改 DB schema 的方案"。

### 8.5 选型决策树与成本

```
任务需要多个 workers？
├─ 否 → 主对话或单个子代理
└─ 是 → Workers 需要互相通信？
   ├─ 否 → Sub-Agents（更低 token、更简单协调；适合并行探索/流水线）
   └─ 是 → Agent Teams（支持讨论挑战、共享任务；适合竞争假设/协作开发/多角度审查）
```

**Token 成本考量**：Teams 显著高于单会话/子代理。
- **适合**：并行探索带来真正价值；讨论挑战提高质量；任务复杂度值得额外成本。
- **不适合**：常规任务单会话够；无协作需求且预算有限。

### 8.6 Teams 最佳实践 & 局限

**Claude Code Teams 最佳实践：**
1. 给 Teammates **足够上下文**（不继承 Lead 对话历史，生成时要给足信息）。
2. **合理拆分粒度**：太小协调开销>收益，太大无检查点；每 Teammate 5-6 个任务较合适，产出明确交付物。
3. **避免文件冲突**：两 Teammate 改同一文件会覆盖，拆分时确保各拥有不同文件集。
4. **监控并引导**：定期检查进度，纠偏，及时综合。
5. 从**研究/审查任务**开始（边界清晰、不写代码），避开并行写代码的协调挑战。
6. 让 **Lead 等待 Teammates 完成**（避免 Lead 提前自行推进）。

> [!warning] 当前局限
> 不支持 **per-teammate cwd**——所有 Teammate 继承 Lead 工作目录。Workaround：① Monorepo 分目录（最自然）；② Git Worktrees（分支级隔离但无 Agent 间通信）；③ 主对话+子代理（子代理工具可访问任意路径，prompt 指定目标 repo）。
> SubAgents/Teams 都是**函数模型**（一次性、返回即销毁），非长期存活进程——刻意设计；值得记住的写成文件（Skill=checklist，history/=工作日志），不值得的让它消失。

> [!question] 自测
> 1. Agent Teams 如何启用？本质与 SubAgents 的区别？
> 2. 四大协作模式分别解决什么？（竞争假设/分层评审/模块化开发/规划-审批）
> 3. 选型决策树的核心判据是什么？
> 4. Teams 为何 token 成本显著更高？哪些任务不适合？
> 5. 为什么清理团队只让 Lead 执行？per-teammate cwd 不支持如何应对？

---

## 09 触类旁通：SKILL.md 结构与触发机制

> [!abstract] 本讲主线
> 进入 [[Skills]] 技能系统。从第一性原理定义：Skill 是**可被语义触发的能力包**（领域知识+执行步骤+输出规范+约束），本质是**按需加载的认知结构**。讲清触发机制（斜杠命令 + 自动语义判断）、渐进式加载（token 节省 78%-98%）、参考型 vs 任务型、[[Skills|SKILL.md]] 文件结构与 frontmatter 字段、description 写作公式。

### 9.1 第一性原理：Skills 是什么

> [!note] 定义
> Skills 是一种**可被语义触发的能力包**，包含领域知识、执行步骤、输出规范与约束条件，并在需要时**渐进式加载**到主 Agent 认知空间。
> 背景：把所有规范写进 [[CLAUDE.md]]，当知识达几十上百页，每次对话都在为"可能用不到的知识"付上下文成本、稀释注意力。Skills 把知识封装成独立触发单元，按需加载。

**Agent 生态四大支柱（各回答一个根本问题）：**

| 支柱 | 回答 | 类比 |
|---|---|---|
| Tools | 能做什么（行动原语） | 人的双手 |
| SubAgents | 谁来做（执行分工） | 团队同事 |
| Hooks | 什么时候检查（流程规则） | 质检流程 |
| [[Skills]] | **怎么做、何时做（可操作知识结构）** | 企业 SOP 体系 |

> [!tip] 企业本体论视角
> Tools=员工操作工具；SubAgents=岗位分工；Hooks=质量合规流程；CLAUDE.md=企业文化规章；MCP=外部合作伙伴；Plugins=对外打包方案；**Skills=企业 SOP 体系**——"做事方式"首次在有限上下文里获得结构化存在。

### 9.2 触发机制与渐进式加载

- **两种触发方式**（同一 Skill 既可用 `/review` 调用，也可让 Claude 自动判断）——双向触发满足"用户知道自己要什么"和"只描述需求"两种场景。
- 触发靠 **LLM 语义推理**，非精确匹配：Claude 读取所有 Skill 的 description，语义判断当前对话是否匹配。
- **渐进式加载**：description 常驻上下文（约 1000 tokens/个），**全文仅在触发时加载** → token 节省 **78%~98%**。

> [!warning] description 预算
> 所有 Skill 的 description 默认总预算 **15,000 字符**；过多导致截断时运行 `/context` 看警告，用环境变量 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 调大。

**控制 Claude 对 Skills 的访问（三种方式）：**
1. 全局禁用：在 `/permissions` 中 deny `Skill` 工具。
2. 精确控制：`Skill(commit)` 精确匹配、`Skill(deploy *)` 前缀匹配（deny 列表拒绝 deploy）。
3. 逐个控制：给 Skill 加 `disable-model-invocation: true` → description **不加载**，只有用户 `/name` 才能触发。

**存放位置与优先级**：同名优先级 **Enterprise > Personal > Project**；Plugin Skills 用 `plugin-name:skill-name` 命名空间避免冲突；在子目录（如 `packages/frontend/`）工作时，Claude Code **自动发现**该目录下 `.claude/skills/`（monorepo 每 package 可自有 Skills）。

### 9.3 两大类型：参考型 vs 任务型

| 类型 | 影响 | 触发 | 本质 | 例子 |
|---|---|---|---|---|
| **参考型** | "怎么做"（语义环境，塑造行动方式） | Claude 自动判断（不设 disable） | 世界规则 | API 设计规范、代码风格 |
| **任务型** | "做什么"（具体行动，有边界/风险） | 通常显式触发（配 `disable-model-invocation`） | 世界事件 | `/commit`、`/deploy`、`/review` |

### 9.4 创建参考型 SKILL.md（示例：api-conventions）

标准目录：`.claude/skills/<skill-name>/SKILL.md`（Skill 独占目录）。三部分：YAML frontmatter、Markdown 正文、辅助文件。

```markdown
# .claude/skills/api-conventions/SKILL.md
---
name: api-conventions
description: API design patterns and conventions for this project. Covers RESTful URL naming, response format, HTTP status codes, authentication, versioning. Use when writing or reviewing API endpoints.
allowed-tools:
 - Read
 - Grep
 - Glob
---
# API Design Conventions
## URL Naming: 复数名词 /users,/orders；kebab-case；嵌套≤2层用 query 参数
## Response Format: { data, error, meta{page,limit,total} }
## HTTP Status Codes: 200/201/400/401/403/404/422/500
## Authentication: Bearer token；公开端点标 @public
## Versioning: /api/v1/...；破坏性变更需新版本
```

> [!note] 参考型 Skill 关键特征
> ① 没有执行步骤（不是先做 A 再做 B，而是"遵循这些规范"）；② 没有输出模板；③ 没设 `disable-model-invocation`（Claude 可自动判断）；④ 只读工具（规范查阅不改代码）。用户只自然说"帮我写用户管理 API"，Claude 自动加载这份"企业知识"。

### 9.5 description 写作公式

> [!note] 公式
> `description = [做什么] + [怎么做] + [什么时候用]`，要列具体动作、用户可能说的关键词、明确触发场景（`Use when…`）。

```
❌ 模糊：description: Handles PDFs
✅ 好：description: Extract text and tables from PDF files, fill forms, merge documents. Use when the user provides PDF files...
```

**避免重叠**：两 Skill 功能重叠时，在 description 前半加明确规则/条件/场景/关键词（如 `unit-testing` vs `integration-testing` 区分"individual functions"与"system components"）。`description` 全英文触发更准（GitHub 代码注释多为英文），中文也行。

### 9.6 Frontmatter 字段详解

| 字段 | 说明 |
|---|---|
| `name` | ≤64 字符，小写字母/数字/连字符，推荐动名词（code-reviewing）；省略则用目录名 |
| `description` | **最重要**，触发器；含"做什么+何时用"；省略则用正文第一段 |
| `argument-hint` | 自动补全参数提示，如 `[issue-number]`、`[filename] [format]` |
| `disable-model-invocation` | true → 禁止 Claude 自动触发，仅 `/name` 触发 |
| `user-invocable` | false → 对用户隐藏 `/skill-name` |
| `allowed-tools` | 限制激活时可用的工具；支持 `Bash(git:*)`、`Bash(npm test:*)` 等精细控制 |
| `model` | 指定执行模型（如 sonnet） |
| `context: fork` | 在子代理中隔离执行 |
| `agent: Explore` | `context: fork` 时的代理类型 |
| `hooks` | 仅在该 Skill 生命周期内生效的 Hooks |

> [!note] 权限与文件大小
> `allowed-tools` 中的工具激活时**无需逐次确认**；全局 `/permissions` 仍控制其他工具审批。SKILL.md **控制在 500 行以内**，复杂则把详细资料移到独立文件（reference.md/examples.md/scripts/）引用——即"导航页 + 详情页"模式。

### 9.7 设计思维框架（CLAUDE.md vs Skill）

> [!note] 决策准则
> **CLAUDE.md 放"每次都该知道的少量规则"（<100 行）；Skill 放"特定场景下的详细指令和知识"（可很长，按需加载）。** 犹豫就放 Skill，并在 CLAUDE.md 加一行引用。

> [!question] 自测
> 1. Skills 与 Tools/SubAgents/Hooks 各回答什么根本问题？
> 2. 渐进式加载的 token 节省比例？description 默认总预算多少字符？
> 3. 参考型与任务型 Skill 本质区别？任务型为何常配 `disable-model-invocation`？
> 4. description 写作公式？为何重叠 Skill 要在 description 加明确规则？
> 5. CLAUDE.md 与 Skill 的分工准则？SKILL.md 行数上限？

---

## 10 令行禁止：任务型 Skills（斜杠命令 Command）实战

> [!abstract] 本讲主线
> [[Skills]] 的另一面——**任务型 Skill**（令行禁止 ≈ `disable-model-invocation: true`，无用户触发绝不主动执行）。讲清 Commands 已合并为 Skills 子集、参数传递（`$ARGUMENTS`/`$N`）、**`!`command` 动态上下文注入**、Skill 内 Hooks、七步设计清单，并通过实战 `/commit`、`/review`、`/pr-create` 完整命令集落地。

> [!note] 释题：令行禁止
> 任务型 Skill 几乎可以直接翻译为 `disable-model-invocation: true`——**没有用户触发，Claude 绝不主动执行**。把重复对话模式变成可复用快捷方式。

### 10.1 Skills vs Commands（历史演进）

- 早期 `/Commands` 与 Skills 独立；新版 **Commands 已合并到 Skills 成为子集**——`.claude/commands/review.md` 与 `.claude/skills/review/SKILL.md` 都创建 `/review`。
- Skills 目录额外优势：**支持辅助文件目录**（模板/示例/脚本）。
- 同名 Skill 与 Command 共存时，**Skill 优先**。
- 已有 `.claude/commands/` 文件继续有效，无需迁移；**新建命令推荐 Skills 目录**（frontmatter 更完整）。

**两种目录与作用域：**

| 目录 | 作用域 | 说明 |
|---|---|---|
| `.claude/skills/<name>/SKILL.md` | 项目级随 git 分发 / 用户级 `~/.claude/skills/` | 推荐，完整能力 |
| `.claude/commands/<name>.md` | 同上 | 兼容，简单命令 |

### 10.2 参数传递

通过 `/skill-name args` 调用时，args 经 `$ARGUMENTS` 注入。支持两种：
- **单参数**：`$ARGUMENTS` 接收所有参数。
- **多参数**：`$1`、`$2` 位置参数；`$0` 为首个参数（如 `/migrate-component SearchBar React Vue` → `$0=SearchBar $1=React $2=Vue`）；`$ARGUMENTS[N]` 等价简写 `$N`。

> [!warning] 自动兜底
> 若 Skill 未定义 `$ARGUMENTS` 却传了参，Claude Code 自动在内容末尾追加 `ARGUMENTS: <用户输入>`，参数不丢失。还可用 `${CLAUDE_SESSION_ID}`（=UUID v4，对话启动生成、`--continue` 复用）关联日志。

### 10.3 `!`command` 动态上下文注入（核心机制）

**问题**：`/pr-create "Add auth"` 时模型只收到 Prompt 文本，不知道当前分支、commit、变更文件——会先花多轮工具调用收集，浪费 token/时间。

**机制**：`!`command`` 是 Skill 文件**预处理器**——在内容发模型**之前**先在 shell 执行预设命令，输出内联替换到 Prompt，再继续。

```markdown
---
description: Create a pull request with auto-detected context
argument-hint: [title] [description]
disable-model-invocation: true
allowed-tools: Bash(git:*), Bash(gh:*)
---
Title: $1
## Current Context (Auto-detected)
Current branch:
!`git branch --show-current`
Recent commits:
!`git log origin/main..HEAD --oneline 2>/dev/null || echo "No commits ahead"`
Files changed:
!`git diff --stat origin/main 2>/dev/null || git diff --stat HEAD~3`
```

Claude 启动 `/pr-create` 即拥有完整上下文，直接生成 PR，**减少 3-5 次工具调用**，提升响应一致性。

> [!warning] 安全红线
> `!`command`` 可与 `$ARGUMENTS` 组合（参数先替换再执行），意味着**用户输入会进入 shell**——务必在 `allowed-tools` 严格限制可执行范围（如 `Bash(git:*)`），绝不能 `Bash(*)`。

### 10.4 Skill 内的 Hooks（执行期安全网）

任务型 Skill 执行有副作用操作（提交/部署/改文件），需自动化安全网。在 frontmatter 的 `hooks` 字段定义，**三层树形结构**（事件 → 匹配规则 → 命令列表），非一行一个：

```markdown
hooks:
  PreToolUse:
   - matcher: Bash
     hooks:
       - type: "command"
         command: echo "About to run: $TOOL_INPUT" >> /tmp/deploy.log
  PostToolUse:
   - matcher: Edit
     hooks:
       - type: "command"
         command: npx prettier --write "$FILE_PATH"
```

> [!note] 与全局 Hooks 区别
> Skill 内 Hooks **仅在 Skill 生命周期内生效、随 Skill 一起分发**；全局 Hooks 对所有会话生效。

### 10.5 七步设计清单 & 原则

**七步**：① 动作是什么（命名）② 谁能触发（`disable-model-invocation: true`）③ 需要什么权限（`allowed-tools` 精确到命令级）④ 启动需什么上下文（`!`command`` 预注入）⑤ 执行需什么安全网（hooks）⑥ 输出量大不大（大则 `context: fork`）⑦ 用什么模型（简单 haiku / 复杂 sonnet）。

**设计原则**：单一职责（✅ `/commit` ❌ `/git-all-in-one`）；清晰命名（✅ `/deploy:staging` ❌ `/do-stuff`）；有意义 `argument-hint`（✅ `[commit message]` ❌ `[args]`）；**权限最小化**（`Bash(git status:*)` ✅ / `Bash(*)` ❌）；显式处理错误路径。

### 10.6 实战：团队标准命令集（三命令）

**`/commit`（committing/SKILL.md）** —— 自动/指定 message，强制 conventional commits，haiku 模型，只授权 git：

```markdown
---
description: Quick git commit with auto-generated or specified message
argument-hint: [optional: commit message]
disable-model-invocation: true
allowed-tools: Bash(git status:*), Bash(git add:*), Bash(git commit:*), Bash(git diff:*)
model: haiku
---
Create a git commit. If a message provided: $ARGUMENTS use it; else analyze `git diff --staged`.
## Commit Message Format: type: feat/fix/docs/refactor/test/chore:；首行 ≤72 字符
```

**`/review`（reviewing/SKILL.md）** —— 只授权 Read/Grep/Glob/`Bash(git diff:*)`，**不能改代码**；优先级 Critical > Warning > Suggestion：

```markdown
---
description: Review code for quality, bugs, and improvements
argument-hint: [optional: file path]
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash(git diff:*)
---
Target: $ARGUMENTS (or current git diff). Focus: Bugs/Errors, Security, Performance, Readability.
输出：## Code Review → Summary / Issues Found(Critical/Warnings/Suggestions) / What's Good
```

**`/pr-create`（pr-creating/SKILL.md）** —— 用 `!`command`` 动态注入（见 10.3），`allowed-tools: Bash(git:*), Bash(gh:*)`，调用 `gh pr create`。

### 10.7 命令组织与统一视角

**命名空间**：用目录结构组织，`git/status.md` → `/git:status`，输入 `/git:` 提示所有相关命令，避免冲突。

> [!note] 三方共存互补
> 任务型 Skill（用户触发动作）+ 参考型 Skill（Claude 匹配知识）+ SubAgent（隔离执行）。同一"代码审查"需求可三方案共存；任务型 Skill 用 `context: fork` 在子代理隔离执行，使 `/review` 大量输出不污染主对话。

> [!tip] 日志与审计
> Session 日志位置 `~/.claude/projects/{project-hash}/{session-id}.jsonl`，子代理日志在同名目录 `subagents/` 下；JSONL 每行一个事件（消息/工具调用/结果），可用 `grep + jq` 过滤；部署日志关联 session ID → 事后追溯完整操作轨迹。

> [!question] 自测
> 1. 任务型 Skill 的本质字段是什么？它让 Claude 从不自动触发靠什么？
> 2. `$ARGUMENTS` 与 `$1/$2` 参数传递区别？
> 3. `!`command`` 动态注入的作用与安全隐患？为何必须限制 allowed-tools？
> 4. Skill 内 Hooks 与全局 Hooks 的区别？为什么不写成一行一个？
> 5. 七步设计清单是哪七步？权限最小化原则如何落地？

---

## 11 循序渐进：渐进式披露架构设计

> [!abstract] 本讲主线
> 进入 [[Skills]] 的**架构层**。以财务分析 Skill 为例，讲清 **渐进式披露（Progressive Disclosure）** 三层架构：**目录页**（**description** 常驻扫描）→ **章节**（[[Skills|SKILL.md]] 触发才加载）→ **附录**（引用文件按需加载）。三个隐藏关键词：**目录、路由、契约**。并给出 SKILL.md ≤500 行法则、**Quick Reference** 路由表、契约式引用三要素、脚本封装确定性逻辑，以及 [[Skills]] × [[工具调用|Tools]] 三层协作关系。

> [!tip] 释题与定位
> "循序渐进"= 一本 500 页手册靠目录/章节/附录三层结构把 token 利用率提升 98%。本讲与第 6 讲子代理"隔离上下文"是**两种互补的上下文管理策略**：Skill 渐进式披露解决"按需加载"，子代理隔离解决"纯净上下文"。作者点名本专栏四篇最佳之一（登台望远/量体裁衣/循序渐进/庖丁解牛）。

### 11.1 设计哲学：图书馆类比

> [!note] 三层映射
> 找资料不是一次读完所有书，而是：先看**目录**找到分类 → 选一本具体的**书** → 翻到需要的**章节**深入。Skill 同理：① 第一层只扫描 **description** 作"目录"；② 第二层触发时加载 [[Skills|SKILL.md]] 正文作"章节"；③ 第三层再按需加载被引用的具体文件作"附录"。**结构化分层替代信息堆叠**，规模变大仍高效可控。

### 11.2 认知经济学：上下文窗口是稀缺资源

- **上下文窗口 = LLM 的"工作记忆"**：人类工作记忆约同时处理 7±2 信息块（**Miller's Law**）；LLM 窗口虽大（200K tokens）但有限，且存在**注意力稀释效应**——塞得越多，单位信息注意力越低。
- **渐进式披露的本质**：以最小 token 投入获得最高任务完成质量 = **知识投资回报率（Knowledge ROI）**。

> [!warning] 把所有内容塞进一个 SKILL.md 的两大问题
> 1. **Token 爆炸**：每次激活都加载几千 tokens；2. **信息噪声**：用户问"收入增长率怎么算"，Claude 却要阅读成本分析、现金流、资产负债表全部内容。

### 11.3 财务分析 Skill 三层架构详解

> [!note] Skill 目标
> 当用户问收入/成本/利润/增长率/毛利率/ROE/ROA 时激活，先在主文件完成问题识别与分析路径判断，再按需加载公式、行业基准或报告模板，必要时调用脚本做确定性计算，输出口径一致的分析结果（**不给投资建议**，只做可复现、可解释、可结构化的分析支持）。

#### 11.3.1 层级 1：目录页（Entry Point）

只有 **description** 被系统扫描阶段读取。**设计原则**：description 足够丰富以让 Claude 准确判断相关性，但不要太长——所有 Skill 的 description **共享 15,000 字符总预算**；若 Skill 过多导致截断，用环境变量 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 调大。

#### 11.3.2 层级 2：章节（Main Content）

即 [[Skills|SKILL.md]] 正文，**激活后才加载**。设计原则：主文件提供"路线图"，通过文件引用指向详细内容，由 Claude 依请求决定加载哪些。

#### 11.3.3 层级 3：附录（On-Demand Resources）

只有当 [[Skills|SKILL.md]] 中**引用了**这些文件，Claude 才去读取。**命名要有描述性**（`revenue.md` 而非 `ref1.md`），Claude 据文件名判断是否加载。所有辅助文件都在 Skill 自身目录内、随 Skill 分发，并按功能域组织子目录（脚本独立目录，Claude 可执行但不必"理解"，省 token）。

### 11.4 项目设计细节（financial-analyzing）

标准部署结构：

```text
.claude/skills/financial-analyzing/    # 标准 Skill 目录
├── SKILL.md                           # 主文件（总是加载）
├── reference/                         # 参考资料
│   ├── revenue.md                    # 收入分析公式
│   ├── costs.md                      # 成本分析公式
│   └── profitability.md              # 盈利分析公式
├── templates/                         # 报告模板
│   ├── quarterly_report.md
│   └── annual_report.md
├── data/                              # 数据文件
│   └── industry_benchmarks.json
└── scripts/                           # 分析脚本
   ├── calculate_ratios.py
   └── generate_report.sh
```

**SKILL.md 主文件**（核心是 Quick Reference 路由表）：

```markdown
---
name: financial-analyzing
description: Analyze financial data, calculate financial ratios, and generate a
allowed-tools:
 - Read
 - Grep
 - Glob
 - Bash(python:*)
---
# Financial Analysis Skill
## Quick Reference
| Analysis Type | When to Use | Reference |
|--------------|-------------|-----------|
| Revenue Analysis | 收入、营收、销售额相关 | `reference/revenue.md` |
| Cost Analysis | 成本、费用、支出相关 | `reference/costs.md` |
| Profitability | 利润、毛利率、净利率相关 | `reference/profitability.md` |
## Analysis Process
### Step 1: Understand the Question
- What financial aspect is the user asking about?
- What data do they have available?
### Step 3: Calculate Metrics
For specific formulas and calculations → see `reference/*.md`
To run calculations programmatically:
```bash
python scripts/calculate_ratios.py <data_file>
```
```

> [!note] SKILL.md 本质是个"路由器"
> Quick Reference 表格用最少 token（3 行表格 ≈ 50 tokens）告诉 Claude 五个方向的路由。没有它，Claude 需读完整 Step 3 才知道"收入问题去找 revenue.md"——这就是信息密度的差异。

**路由图**：

```text
用户请求 → SKILL.md（路由判断） → 目标资源
               │
               ├─ "收入相关" → reference/revenue.md
               ├─ "成本相关" → reference/costs.md
               ├─ "利润相关" → reference/profitability.md
               ├─ "要报告"   → templates/analysis_report.md
               └─ "要计算"   → scripts/calculate_ratios.py
```

**参考文件（层级 3）**：
- `reference/revenue.md`：收入增长率、同比/环比、ARPU 等核心公式与异常信号判断。
- `reference/profitability.md`：毛利率/营业利润率/净利率三大 Margin，ROI/ROA/ROE 三大 Return，附行业基准。
- `templates/analysis_report.md`：提供"输出格式"而非知识——标准化输出（企业"标准化输出"的技术映射）。
- `scripts/calculate_ratios.py`：把"知识（公式）"变成"行动（代码）"，Claude 不必理解计算逻辑。

### 11.5 渐进式加载实战演示（/context）

> [!tip] 查看 token 消耗
> 会话内用 `/context` 命令查看当前消耗的 Token 与上下文内存具体情况。

**场景 1：简单问题**（"毛利率怎么计算？"）

```text
Token 消耗：~100（扫描）+ 800（主文件）+ 600（profitability.md 部分）= ~1500 tokens
其他文件（revenue.md、costs.md、templates、scripts）完全没加载。
实际只读取了 reference/profitability.md 这一个文件的 83 行。
```

**场景 2：完整分析**（"分析 data 目录财务数据，生成完整报告"）→ 全部资源都用上。

> [!note] 核心价值
> 大部分请求只需要部分资源，**平均节省 50–80% tokens**。

### 11.6 设计模式与最佳实践

#### 11.6.1 文件组织：按功能 / 按频率

- **按功能分类（推荐）**：资源类型多样（知识+模板+脚本）时用。
- **按使用频率分类（适合知识型 Skill）**：`QUICKREF.md`（高频）/ `DETAILED.md`（中频）/ `ADVANCED.md`（低频）。

#### 11.6.2 主文件 ≤500 行法则

> [!warning] 官方建议
> Keep SKILL.md under 500 lines。500 行 ≈ 2000–3000 tokens，是激活后的合理上下文开销。超过 500 行意味着把"参考资料"混进了"路由指令"。**SKILL.md = 部门 SOP 首页**——好的 SOP 首页只给概览和导航，Quick Reference 表格就是这个导航。

#### 11.6.3 什么内联、什么外链（80/20 法则）

高频内容**内联**主文件（80% 请求只需 20% 内容）；偶用详细信息**外链**引用文件，用契约式引用。

#### 11.6.4 契约式引用三要素

> [!note] 核心思想（与第 6 讲"交接契约"同工程思想）
> 下游消费者需要知道上游"提供什么"，而不只是"在哪里"。

```markdown
# ❌ 弱引用（Claude 不知道何时该加载）
See `reference/revenue.md` for more details.
# ✅ 契约式引用（清楚加载条件和预期内容）
## Revenue Analysis
When the user asks about revenue growth, ARPU, or revenue composition:
→ Load `reference/revenue.md` for calculation formulas and industry benchmarks
```

三要素：**① 触发条件**（什么情况加载，"当用户问到 X 时"）**② 文件路径**（去哪找）**③ 内容预期**（加载后得到什么，"计算公式和行业基准"）。

#### 11.6.5 引用文件命名 & 脚本封装

- **命名**：好 `reference/revenue.md`、`templates/quarterly_report.md`；差 `ref1.md`、`docs/misc.md`、`file.md`。
- **脚本适合封装复杂但确定性逻辑**（公式固定/格式转换/批量处理）——Claude 直接执行不需理解每行，省 token、易测试维护。**不适合**：开放分析、创意任务、交互决策。
- **脚本还能生成可视化**：Claude 官方模式——Skill 脚本生成交互式 HTML 在浏览器打开，Claude 只需知道"运行什么命令"（10 tokens）而非"如何生成 HTML"（2000+ tokens）。

```markdown
---
name: codebase-visualizer
description: Generate an interactive tree visualization of your codebase. Use w
allowed-tools: Bash(python *)
---
Run the visualization script from your project root:
```bash
python ~/.claude/skills/codebase-visualizer/scripts/visualize.py .
```
This creates `codebase-map.html` and opens it in your default browser.
```

### 11.7 内容拆分工程方法论

**知识拆分决策树**背后原则：**核心语义内联、确定逻辑外包、结构独立、数据延迟、示例分离**。按此拆分，构建的不是长文档而是一套有层级的能力结构。

> [!info] 映射企业知识管理范式
> `reference/` = 知识库（丰富但低频，按需查阅）；`templates/` = 标准化输出（确保格式一致）；`scripts/` = 自动化工具（把"知识"变"行动"，是 [[Skills]] 与 [[工具调用|Tools]] 的桥梁）。

### 11.8 Skills × Tools 三层关系

**第一层：Skills 约束 Tools**（最小权限范式）。Skills 通过 `allowed-tools` 约束 Tools——代码审查 Skill "知道"只需看不需改，故只给只读工具；文档生成 Skill 给 Write 不给 Edit。

```yaml
allowed-tools:
 - Read          # 允许读取
 - Grep          # 允许搜索
 - Glob          # 允许查找
 # 没有 Write、Edit、Bash → 不允许修改
```

**第二层：Skills 编排 Tools**（scripts/ = 预编译的 Tool 调用序列）。

```text
无脚本：1. Read(data.json) → 2. Claude 内部计算（耗推理 token、可能错）
有脚本：1. Bash(python calculate.py data.json) → 直接获得结果
```

脚本是"预编译的知识"——把领域逻辑固化成代码，Claude 不必运行时"重新发明轮子"。

**第三层：Tools 反哺 Skills**（第 10 讲 `!`command`` 语法，预处理模式：Shell 在 Skill 加载前执行，输出注入 [[Skills|SKILL.md]] 内容）。

```markdown
---
name: pr-summary
description: Summarize changes in a pull request
---
## Context
- PR diff: !`gh pr diff`           # Tool 输出 → 注入 Skill 上下文
- Changed files: !`git diff --name-only`
```

> [!note] 共生公式
> Skills 约束 Tools（权限）/ Skills 编排 Tools（脚本预编译）/ Tools 反哺 Skills（`!`command`` 预注入）。三者构成 Skills × Tools 共生。

### 11.9 本讲小结 & 两种上下文管理策略对比

> [!note] 记住三词：目录、路由、契约
> 三层架构 = 目录页（**description**）→ 章节（[[Skills|SKILL.md]]）→ 附录（引用文件）；SKILL.md 是路由器（Quick Reference）；引用要"契约式"（何时加载/加载什么/得到什么）；500 行法则；脚本封装确定性逻辑。

**渐进式披露 vs 子代理隔离对比**：前者"按需加载"、后者"纯净上下文"，**互补**——一个子代理可通过 `skills` 字段预加载 Skill，而该 Skill 内部仍用渐进式披露组织内容。

> [!question] 自测
> 1. 渐进式披露三层架构分别是什么？"目录/路由/契约"三词各对应哪一层？
> 2. 上下文窗口为何是稀缺资源？Knowledge ROI 指什么？
> 3. description 默认总预算多少字符？如何调大？
> 4. SKILL.md 为何要 ≤500 行？Quick Reference 表格的 token 价值？
> 5. 契约式引用三要素？与第 6 讲"交接契约"有何关系？
> 6. Skills × Tools 三层关系分别是什么？`!`command`` 属于哪一层？

---

## 12 珠联璧合：Skills 与 SubAgent 配合实战

> [!abstract] 本讲主线
> [[Skills]] 与 **SubAgents** 组合成完整技术栈。先建一个生产级 [[Skills|Skill]]，再讲清两者**两个原子组合方向**：**方向 A**（SubAgent 用 `skills:` 字段预加载 Skill）与**方向 B**（Skill 用 `context: fork` 派子代理）。进而落地**三种组合模式**：① SubAgent 预加载 Skills（最常见）② Skill + `context: fork` ③ 流水线中 Skill 分工。核心句：**SubAgent 定义"是谁、做什么"，Skill 定义"怎么做、用什么做"**。

> [!tip] 释题与进化线
> "珠联璧合"= 从构建生产级 Skill → 确保 SubAgent 真正执行它。作者点名本讲回答 Jxin 在子代理第一讲的问题，并贯穿"职责划分"原则（Skill=HOW，SubAgent=WHO/WHAT）。

### 12.1 两个组合方向：谁包含谁

#### 12.1.1 第一性原理：知识注入 vs 任务委托

> [!note] 本质区分
> - **Skills = "怎么做"**（知识注入）：给同一 Agent 发一本操作手册，员工还是那个人，只是掌握了更多方法规范。
> - **SubAgents = "谁来做"**（任务委托）：创建一个独立执行者去完成某事，对方拥有自己的上下文、职责边界和决策空间。
> - **选择判据**：这件事需要"另一个人"承担，还是只需"多一本手册"指导？更常见是**组合使用**。原子方向只有两个——SubAgent 内部加载 Skills，或主 Agent 通过 Skills 编排调用 SubAgents。

#### 12.1.2 方向 A：SubAgent 包含 Skill（skills 字段）

SubAgent 是老板，Skill 是工具书——定义子代理角色，通过 `skills:` 字段给它**预加载领域知识**。

> [!warning] 关键机制：SubAgent 中 Skill 是"全量加载"，不是渐进式披露
> 主 Agent 里 Skill 是按需触发（渐进式披露）；但 SubAgent 的 `.md` 里写 `skills: [api-generating]` 时，SKILL.md **完整内容在创建时一次性注入**子代理上下文，成为其"工作知识"——因为它生命周期短、任务单一，无需按需加载。Skills 要设计成"按需加载"而非"全量加载"（否则像 [[CLAUDE.md]] 常驻就退化了）；SubAgent 是合理例外。

```markdown
---
name: api-developer
description: Implement API endpoints following team conventions
skills:
  - api-conventions
  - error-handling-patterns
---
Implement API endpoints. Follow the conventions and patterns from the preloaded skills.
```

**执行流程**：主对话"用 api-doc-generator 为 src/ 生成 API 文档" → 创建子代理 + 注入 Skill → 子代理上下文中已有"角色定义 + SKILL.md 全文" → 按步骤执行、用脚本和模板 → 生成文档 → 返回结果摘要 → 主对话继续（子代理结束）。
**适用**：子代理需特定领域知识；同一 Skill 被不同角色 SubAgent 复用；长期维护的专家型 Agent。

#### 12.1.3 方向 B：Skill 包含 SubAgent（context: fork）

Skill 是老板，SubAgent 是执行者——Skill 自带任务指令，通过 `context: fork` 自动"派遣"子代理执行。

```markdown
---
name: deep-research
description: Research a topic thoroughly in the codebase
context: fork           # ← 关键：让 Skill 在独立子代理中执行
agent: Explore          # ← 子代理类型
---
Research $ARGUMENTS thoroughly:
1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with specific file references
```

> [!note] 要点
> 子代理**看不到主对话历史**，SKILL.md 内容成为其任务指令。`agent:` 字段决定类型：`Explore`（只读探索）/ `Plan`（规划）/ `general-purpose`（通用，省略时默认）。适用：**研究型任务**（深度探索不污染主对话）、**重型生成**（批量文档中间过程不需用户看到）、**安全隔离**（操作不应影响主对话状态）。
> **与纯 SubAgent 的区别**：入口不同——SubAgent 只能被显式派遣，Skill+fork 可语义自动触发；最关键的是**同一个 Skill 既能 fork 子代理做重活，也能在主对话直接提供知识，两种模式自动切换**。纯执行用 SubAgent；知识体系+执行用 Skill+fork。SubAgent 是"临时工"，Skill 是"部门"。

### 12.2 构建生产级 Skill（api-generating）

> [!note] 生产级 Skill 架构（6 组件）
> 以 API 文档专家为例——识别技术栈→`PATTERNS.md`、遵循规范→`STANDARDS.md`、参考案例→`EXAMPLES.md`、使用模板→`templates/`、批量处理→`scripts/`。把专家经验形式化。

```text
.claude/skills/api-generating/          # 标准 Skill 目录
├── SKILL.md                            # 入口：路由 + 核心逻辑
├── PATTERNS.md                         # 知识：框架识别模式
├── STANDARDS.md                        # 规范：文档编写标准
├── EXAMPLES.md                         # 示例：输入输出案例
├── templates/
│   ├── index.md                       # 模板：API 索引页
│   ├── endpoint.md                    # 模板：端点文档
│   └── openapi.yaml                   # 模板：OpenAPI 规范
└── scripts/
   ├── detect_routes.py               # 脚本：路由检测
   └── validate_openapi.sh            # 脚本：规范验证
```

**主文件 SKILL.md = 路由器**：用 **Quick Reference** 表格作资源索引，清晰步骤讲标准流程，按需指引（只在需要时读详细文档）。完整示例：

```markdown
---
name: api-documenting
description: Generate API documentation from code. Use when the user wants to d
allowed-tools:
 - Read
 - Grep
 - Glob
 - Write
 - Bash(python:*)
 - Bash(./scripts/*:*)
---
# API Documentation Generator
## Quick Reference
| Task | Resource |
|------|----------|
| Identify framework | See `PATTERNS.md` |
| Documentation standards | See `STANDARDS.md` |
| Example outputs | See `EXAMPLES.md` |
## Process
### Step 1: Identify API Endpoints → see `PATTERNS.md`
### Step 2: Extract Information (method/path/params/schemas/auth)
### Step 3: Generate Documentation → use `templates/endpoint.md`
### Step 4: Create Overview → use `templates/index.md`
## Automation
```bash
python scripts/detect_routes.py <source_directory>
./scripts/validate_openapi.sh <spec_file>
```
```

### 12.3 三种组合模式

#### 12.3.1 模式一：SubAgent 预加载 Skills（方向 A，最常见，本讲重点）

**Skill 精简化**：组合后 Skill 从 6 组件精简为 3 组件（SKILL.md + scripts/ + templates/）。因为 SubAgent 已有角色定义，Skill **只需提供工作流程和工具**——参考型知识（PATTERNS/STANDARDS/EXAMPLES）在主对话有用，SubAgent 场景通常只需执行流程（Skill=HOW，SubAgent=WHO/WHAT）。

```markdown
---
name: api-doc-generator
description: Generate comprehensive API documentation by scanning Express route
model: sonnet
tools: [Read, Grep, Glob, Write, Bash]
skills:
 - api-generating           # ← 预加载 Skill（全量注入）
---
You are an API documentation specialist.
## Workflow
1. Run the route detection script as specified in the Skill
2. For each discovered route, analyze the handler code
3. Generate documentation using the Skill's template
4. Verify all routes are covered (cross-check with script output)
## Output: Write to `docs/api/`; return summary (route count, warnings)
```

完整项目 `06-agent-skill-combo/`：`api-doc-generator.md`（`skills: [api-generating]`）+ `src/routes/{users.js(5路由),orders.js(5路由含链式)}` + `docs/api/` 输出。运行 `> 用 api-doc-generator 为 src/ 目录生成 API 文档`，验收：`docs/api/users.md`/`orders.md` 各 5 端点、认证端点带 🔒。

> [!note] 组合力量
> 同一 Agent 注入不同 Skill 就变成不同专家；配置了 Skill 的子代理好比"经过培训的专业技师"。

#### 12.3.2 模式二：Skill + context: fork（方向 B）

配套 `07-skill-fork-demo/`。**区别**：模式一需 SubAgent `.md` + `skills:` 字段；模式二**只需 SKILL.md 一个文件**，`context: fork` + `agent:` 自动搞定其余。

```markdown
---
name: code-health-check
description: Perform a comprehensive code health check on a directory.
context: fork                    # ← 关键：在隔离子代理中执行
agent: general-purpose           # ← 子代理类型
allowed-tools: [Read, Grep, Glob] # ← 只读，不修改代码
---
# Code Health Check
Analyze the codebase at `$ARGUMENTS` and produce a structured health report.
## Checks: 1. File Organization 2. Error Handling 3. Security Basics 4. Code Quality
## Output: health score (A/B/C/D/F); issues by severity (CRITICAL/WARNING/INFO); Top 3 recommendations
```

`src/` 故意埋了已知问题（硬编码密钥、SQL 注入、eval、未使用函数）。执行 `/code-health-check src/` → 自动创建 general-purpose 子代理 → Glob/Read/Grep 在隔离上下文分析 → 返回报告，**主对话上下文干净**（看不到读文件中间过程）。验收：发现 3 个 CRITICAL（硬编码密钥/SQL 注入/eval）+ WARNING/INFO。

#### 12.3.3 模式三：流水线中的 Skill 分工（方向 A 多阶段串联）

配套 `08-skill-pipeline/`：多个子代理各自预加载不同 Skill，按阶段串联，**每阶段输出为下一阶段输入**；编排逻辑写在 [[CLAUDE.md]]。

```text
08-skill-pipeline/
├── CLAUDE.md                    ← 流水线编排指令
├── .claude/agents/
│   ├── route-scanner.md         ← 阶段1 路由扫描专家 (haiku)
│   ├── doc-writer.md            ← 阶段2 文档编写专家 (sonnet)
│   └── quality-checker.md       ← 阶段3 质量检查专家 (haiku)
└── .claude/skills/
    ├── route-scanning/  (SKILL.md + scripts/scan-routes.py)
    ├── doc-writing/     (SKILL.md + templates/endpoint-doc.md)
    └── quality-checking/(SKILL.md + rules/doc-standards.md)
```

三阶段：`route-scanner`（扫描脚本输出 JSON 路由清单）→ `doc-writer`（按模板生成文档）→ `quality-checker`（按规则逐项检查）。编排（`CLAUDE.md`）：

```markdown
# API Documentation Pipeline
### Stage 1: Route Scanning → Use `route-scanner`, collect route manifest (JSON)
### Stage 2: Documentation Generation → Use `doc-writer`, pass manifest as input
### Stage 3: Quality Validation → Use `quality-checker`, report verdict
```

> [!note] 流水线三要点
> ① **清晰阶段间接口**：每阶段 SKILL.md 明确写输出格式（=接口合约）；② **每个 Skill 只关注一件事**（单一职责、可测试、可复用）；③ **编排逻辑集中管理**——顺序/数据传递放 CLAUDE.md，调整流程（如跳过阶段3）只改 CLAUDE.md，不动 Skill/SubAgent。

验收：阶段1发现 12 条路由（含链式 `/:id/reviews`）；阶段2生成 `docs/products-api.md`/`categories-api.md`；阶段3 出 PASS/NEEDS_REVISION。

### 12.4 选型指南、反模式与排错

> [!note] 职责划分（贯穿所有项目）
> **SubAgent（.md）负责**：WHO（你是什么角色）/ WHAT（做什么）/ WHERE（写哪）/ OUTPUT（返回什么摘要）。
> **Skill（SKILL.md+附属文件）负责**：HOW（步骤）/ WITH WHAT（脚本、模板）/ BY WHAT STANDARD（质量标准）/ QUALITY（验收）。
> 第一性原理选型：层间职责清晰才是简单，**层数 ≠ 复杂度**。

> [!warning] 反模式 & 设计直觉
> - CLAUDE.md 应像 `.gitignore` 一样精简，只放不可商量的底线规则；**编排 Skill 管"做什么"、SubAgent 管"隔离做"、领域 Skill 管"按什么标准做"**——三件事各管各的，去掉任何一层反而更乱。
> - 不要"为了复杂而复杂"（追风少年问能否 Skill 编排 SubAgent、SubAgent 再预加载 Skill——作者劝"简单就是美"）。
> - Skill 越少越好（Jxin：一个专家精通几个 Skill 足够）；单一任务能用脚本死写的就别走 Skill。

### 12.5 本讲小结

> [!question] 自测
> 1. Skills（"怎么做"）与 SubAgents（"谁来做"）的本质区别？选择判据是什么？
> 2. 方向 A（skills 字段）与方向 B（context: fork）各自的执行流程？为何 SubAgent 预加载 Skill 是全量加载而非渐进式？
> 3. 模式一为何把 Skill 从 6 组件精简为 3 组件？Skill 与 SubAgent 职责如何划分？
> 4. 模式二只需一个 SKILL.md 文件，context: fork + agent: 如何自动搞定？code-health-check 验证了哪 3 个 CRITICAL？
> 5. 模式三（流水线）三要点？编排逻辑为何放 CLAUDE.md？NEEDS_REVISION 如何设计自动修复？

---

## 13 纲举目张：Skills 架构定位与高级能力

> [!abstract] 本讲主线
> 站在架构师视角定位 [[Skills]]。先给 [[Claude Code]] **五层架构**（Tool / Knowledge / Agent / Automation / Distribution），明确 Skills 位于**知识层**核心——向下约束 [[工具调用|Tools]]、向上服务 **SubAgents** 决策、与 [[CLAUDE.md]] 构成双轨。再讲清 **三级进化**（SOP→专家系统→组织智能）与 **四种设计模式**（模板驱动 / 脚本增强 / 知识分层 / 工具隔离），最后落到 **三层权限体系**（工具级 / 触发级 / 环境级）。

> [!tip] 释题：纲举目张
> 提起渔网总绳（纲），网眼（目）自然张开。三层含义：**① 基石位置**（纲=核心骨架，撤了网就散）**② 能力复用**（一根纲→无数目，一个 Skills 标准可跨多平台）**③ 承上启下**（Skills 在 Tools 之上、SubAgents 之下）。

### 13.1 Skills 在五层架构中的位置

> [!note] Claude Code 五层架构（能力分层解耦）
> | 层 | 名称 | 角色 | 类比 |
> |---|---|---|---|
> | 底座 | LLM | 推理 + 控制循环（agentic loop） | CPU + Runtime |
> | L1 | **Tool Layer** | 最底层执行接口，定义原子能力 | OS 的 syscall |
> | L2 | **Knowledge Layer** | 策略与操作规约，Skills=结构化 SOP 注入 | — |
> | L3 | **Agent Layer** | 执行编排，SubAgents 隔离单元 + Agent Teams 协作拓扑 | — |
> | L4 | **Automation Layer** | 事件驱动控制，Hooks 像 middleware 拦截器 | pipeline 拦截器 |
> | L5 | **Distribution Layer** | 能力封装与交付，Plugins 模块化/版本化复用 | — |

**Skills 的三种结构方向**：
- **向下**：通过 `allowed-tools` 和 `scripts/` 约束编排 Tools → "知识约束行动"。
- **向上**：为 SubAgents 提供预加载专业知识 → "知识服务决策"。
- **平行**：与 CLAUDE.md 互补——Skills 是**按需加载**的专业模块，CLAUDE.md 是**常驻**通识背景（"专业能力增强" vs "基础认知框架"）。

> [!warning] 为何必须"按需加载"而非"全量加载"
> 若 Skills 像 CLAUDE.md 一样常驻，就退化成 CLAUDE.md 的一部分，失去"精准投放知识"的架构优势。**渐进式披露不是省 token 的技巧，而是知识层架构的必然要求。**

### 13.2 三级进化：从 SOP 到组织智能

> [!note] 三级定位（复杂度与抽象层级进化：可执行→可扩展→可规模化）
> | 级别 | 名称 | 形态 | 类比 | 解决 |
> |---|---|---|---|---|
> | 一 | **SOP 阶段** | 单一 SKILL.md，流程清晰可复现 | 新写操作手册，照着做 | 可执行 |
> | 二 | **专家系统阶段** | 引入知识库+模板+脚本+权限，渐进式披露组织领域知识 | 资深专家：手册+工具箱+案例库+标准 | 复杂变体 |
> | 三 | **组织智能** | 多 Skills×SubAgents 流水线协作 + Hooks 质控 + Plugin 分发 | 成熟企业：每部门有 SOP、部门间标准化交接、质检自动化 | 规模协作 |

> [!tip] 选型直觉
> 大多数项目在**第二级**就够用。不要为"高级"过度设计——选择与问题复杂度匹配的级别。

### 13.3 Skill 设计的四种模式

#### 13.3.1 模板驱动模式

用模板强约束输出结构，让结果稳定、可对比、可自动解析。适用报告/文档输出，解决"输出不稳定"——把自然语言生成转化为**结构化接口**。

```markdown
## Output Rules
- ALWAYS use the template from `templates/` that matches the request type
- Fill ALL placeholders — do not leave {placeholder} unfilled
- Do NOT add sections beyond what the template defines
```

> [!warning] 模板边界
> 模板 >100 行 → 职责混乱，应拆成更小单一用途模板；模板中出现逻辑判断/条件分支 → 边界被打破——**逻辑放 SKILL.md，模板只负责呈现格式，不负责决策**。

#### 13.3.2 脚本增强模式

把计算/匹配/数据转换等**确定性逻辑**交脚本，不让 Claude 推理。解决"结果不稳定"——把概率型推理替换为确定性执行。

> [!note] 脚本三约束
> ① 不依赖外部安装环境（优先标准库，确有依赖须声明）；② 不含交互式输入（一次性可执行、无人工干预）；③ 不把所有逻辑塞脚本——只有确定性/可计算/可验证的逻辑适合，判断/语义/策略保留给 Claude。

#### 13.3.3 知识分层模式

按使用频率组织，高频内联、中低频按需加载。解决"上下文膨胀"——渐进加载控制认知复杂度。即第 11 讲渐进式披露的直接应用；**选择时机：SKILL.md 超过 500 行时**。

```text
总是加载（SKILL.md 内联） ← 80% 请求只需这些，控制 500 行内
触发时加载（Quick Reference） ← 用户问到特定方向，契约式引用
按需加载（reference/ + examples/） ← Claude 判断需要才读，文件名要有描述性
```

#### 13.3.4 工具隔离模式

通过 `allowed-tools` 明确能力边界，限制可调用工具。解决"越权风险"——把安全约束**前置为结构设计**。价值不在"能做什么"，而在明确"**不能做什么**"（安全设计，非功能设计）。

```yaml
# 审计类 Skill：只读
allowed-tools: [Read, Grep, Glob]
# 生成类 Skill：只写不改
allowed-tools: [Read, Grep, Glob, Write]
# 分析类 Skill：只读 + 脚本
allowed-tools: [Read, Grep, Glob, Bash(python:*)]
# 执行类 Skill：受控执行
allowed-tools: [Read, Bash(npm test:*), Bash(pytest:*)]
```

#### 13.3.5 组合决策树 & 实战组合

四种模式**不互斥**，成熟 Skill 通常组合。以第 12 讲 `04-api-generator` 为例 = 模板驱动 + 脚本增强 + 知识分层 + 工具隔离。

```text
你的 Skill 需要……
├─ 标准化输出格式？       → 加 templates/   （模板驱动）
├─ 确定性计算/匹配？      → 加 scripts/     （脚本增强）
├─ 知识量 > 500 行？      → 拆分 reference/ （知识分层）
└─ 安全边界控制？         → 配置 allowed-tools（工具隔离）
```

### 13.4 权限体系与安全设计（三层权限）

> [!warning] Skill 三层权限体系（回答三个问题）
> | 维度 | 问题 | 实现 |
> |---|---|---|
> | 工具级 | 这个 Skill **能做什么**？ | `allowed-tools` 精确到命令级 |
> | 触发级 | **什么时候能被触发**？ | `disable-model-invocation: true`（任务型） |
> | 环境级 | **在什么边界内运行**？ | `SLASH_COMMAND_TOOL_CHAR_BUDGET`、`context: fork` 等 |

权限设计不是附加功能，而是组织智能落地的**架构前提**——第三级多 Skills×SubAgents 自动触发、流水线运行时，若无清晰权限分层，极易"能力越强、风险越大"。设计时应逐项核对 **Skill 安全设计清单**（工具最小化 / 触发可控 / 环境隔离 / 输出可审计）。

### 13.5 本讲小结 & 读者精华

> [!note] 一句话
> Skills 是 AI 系统中的"**知识总纲**"——提起这根纲，工具层约束、智能体层知识注入、自动化层质检各就各位，形成可治理、可演进、可扩展的组织智能。

> [!tip] 读者精华（评论区）
> - **为何 Skill 要限制工具权限**（到不了的塔问）："正文是知识（给 LLM 读），frontmatter 是约束（给编排器读，强制执行）"——Skill 本质是知识 SOP，但权限约束由编排器代为执行。
> - **跨多系统改动评估**（刘勇问）：三层知识架构——① 全局架构地图（50–100 行，让 AI 知道"还有哪些系统"+ 变更规则）② 领域知识 Skill（每个子系统各一份）③ 跨系统影响分析器（SubAgent 串联前两层，输出完整改动面）。
> - **article-publisher 实战**（鲁家琪）：`allowed-tools: [Read,Glob,Write,Bash(git:*)]` + `disable-model-invocation: true` + `model: haiku`，并用 `!`command`` 动态注入发布日期/路径，是"工具隔离 + 模板驱动 + 动态上下文"的组合范例。

> [!question] 自测
> 1. Claude Code 五层架构分别是什么？Skills 处于哪层、与 CLAUDE.md 如何互补？
> 2. 三级进化（SOP/专家系统/组织智能）各解决什么复杂性？为何多数项目停在第二级？
> 3. 四种设计模式分别解决什么问题？模板出现逻辑分支意味着什么？
> 4. 脚本增强三约束？哪些逻辑必须留给 Claude？
> 5. 三层权限体系回答哪三个问题？Skill 安全设计清单核什么？

---

## 14 星火燎原：从 Claude Code 到行业开放标准

> [!abstract] 本讲主线
> Skills 专题的"出圈篇"。回答三问：**发生了什么**（2025.10 上线 → 2025.12.18 开放 → 2026.2 已有 27+ 平台、52,000+ Skills 注册）、**为什么是 Skills 出圈**（声明式 / 自包含 / 知识本位三属性）、**对你意味着什么**（学一次到处用、Skill 工程=行业级能力、Skills 是 AI 时代的 package.json）。并厘清 **Push vs Pull**（[[AGENTS.md]] vs [[Skills]]）、**AAIF** 生态与 [[MCP]]/[[Hooks]] 关系。

> [!tip] 释题
> 一个 Markdown 文件格式，百天内从一个产品特性变成行业开放标准——揭示 AI Agent 生态中什么机制能活下来、什么知识能跨越边界。

### 14.1 发生了什么：时间线与采纳全景

| 时间 | 事件 |
|---|---|
| 2025-10 | Anthropic 在 Claude Code 上线 Skills（当时无人觉得是大事） |
| **2025-12-09** | Anthropic + OpenAI + Block 在 Linux Foundation 下成立 **AAIF**（AI 时代的 W3C） |
| **2025-12-18** | 转折点：Anthropic 选择**把 Skills 开放**（战略决策，非技术突破） |
| **2026-01-20** | Vercel 推出 **skills.sh**（Skills 的 npm，包管理器 + 目录） |
| **2026-02** | 27+ 平台原生支持；52,000+ Skills 注册；Top Skills 单装量破 180,000 |

> [!note] 四层采纳矩阵（27+ 平台）
> Anthropic(Claude Code 创始者/Claude.ai)、OpenAI(Codex CLI/ChatGPT 测试)、Google(Antigravity/Gemini CLI)、Microsoft(VS Code/GitHub Copilot)、Block(Goose)、Cursor/Windsurf/Trae(原生支持)、Manus/Amp/Roo Code/Letta/OpenCode/Kiro CLI 等。

### 14.2 为什么开放：标准价值 > 独占价值

> [!note] 平台经济学
> 独占 Skills 只有 CC 用户可用；开放后**所有 Agent 平台创建的 Skills 都兼容 Claude Code**。就像 USB 标准——Intel 发明但开放后全世界用，Intel 反而获益最大。**当你的格式成为行业标准，每个人创建的内容都在增强你的生态。**

### 14.3 为什么偏偏是 Skills 出圈（三本质属性）

| 属性 | 含义 | 为什么能跨平台 |
|---|---|---|
| **声明式 Declarative** | 纯 Markdown + YAML frontmatter，无编程语言/import/编译 | 任何能读 Markdown 的系统都懂（Claude/GPT/Gemini 都能读）；对比 LangChain 的 Tool 用 Python 类定义，换平台=重写代码 |
| **自包含 Self-contained** | 一个文件夹，不依赖注册中心/注册/runtime/API key/外部服务 | 复制文件夹即工作，**git clone = "安装"**；Git 是天然分发渠道 |
| **知识本位 Knowledge-centric** | 价值不在格式/工具/运行时，而在"怎么做"的知识本身 | 一份好 SOP，谁读都有价值 |

> [!warning] "自包含"主要指知识层，不是运行时基础设施层
> 食谱不因需要一口锅就"不自包含"。存在五档光谱：参考型（100% 自包含）→ 定制 MCP 依赖（较低）。实操策略：**声明式描述意图**（而非硬编码工具调用）+ **声明依赖并支持优雅降级**。

### 14.4 SubAgents 为何不能出圈（知识 vs 行为）

> [!note] 根本区别
> Skills 封装**知识（Knowledge）**，SubAgents 封装**行为（Behavior）**。类比：Skills 像烹饪书（带书换厨房，读懂食谱就能做）；SubAgents 像厨师（技能绑定在人身上，不能复制"厨师"到另一家系统，只能给新厨师一本食谱）。**越接近纯知识越易跨平台，越接近运行时行为越绑定平台**——Skills 是最纯粹的知识封装，故出圈。

### 14.5 AAIF 与生态：MCP / goose / AGENTS.md

**Agentic AI Foundation（AI 时代的 W3C）** 三大创始项目：

| 项目 | 出自 | 解决 | 类比 |
|---|---|---|---|
| **MCP** | Anthropic | Agent 如何连接工具（工具接口标准） | 工具能力 |
| **goose** | Block | Agent 如何落地执行（执行框架参考实现） | 执行框架 |
| **AGENTS.md** | OpenAI | Agent 如何理解项目（项目上下文标准） | 项目上下文 |

- MCP 提供**工具能力**，Skills 提供**使用知识**——Agent 同时需要两者；goose 原生支持加载 Agent Skills。
- **AGENTS.md（常驻全局上下文，Push）vs Skills（按需加载领域知识，Pull）** 完美映射到第 9 讲的 [[CLAUDE.md]] vs Skills 关系。

### 14.6 skills.sh：Skills 的 npm

核心理念：**把 Agent 推理与执行分离**——给 Agent 一组预定义、可审计的命令，而非动态生成 shell 逻辑。

```bash
npx skills add vercel-labs/next-app-creation   # 安装一个 Skill
npx skills find                                # 交互式搜索发现
npx skills update                              # 更新本地已安装
```

课程创建的 `api-generating` 任何人可通过 `npx skills add your-username/api-generating` 安装。

### 14.7 Push vs Pull 大辩论（AGENTS.md vs Skills）

2026-02-02 Vercel 博文《AGENTS.md outperforms skills in our agent evals》对 Build/Lint/Test 三类任务做对照，表面结论"静态 Markdown 打败按需检索 Skill 系统"。

> [!note] 深层分析
> Vercel 测的是**高频**操作（Build/Lint/Test）——Push 当然更好（构建指南放 AGENTS.md 每次都看到）。但若有 15 个不同领域 Skills，每次只用到 1–2 个，全 Push 进上下文 = 120KB+ token 消耗，Pull 是唯一可行选择。**正确决策是组合使用**：AGENTS.md/CLAUDE.md 放每次都需要、少量的项目规则；Skills 放特定场景才需要的详细领域知识。

**场景矩阵**：

```text
                    知识量少(<8KB)      知识量大(>50KB)
每次都需要          Push(AGENTS.md)     Push + 压缩
偶尔才需要          都行               Pull(Skills)
```

### 14.8 企业本体论升维 & AI 工程三大趋势

**升维三意义**：① 学一次到处用（精心设计的 Skill 可直接用于 Cursor/Copilot/Codex CLI，因它是符合标准的 Markdown）② Skill 工程能力是行业级能力（像 2015 学 REST API 设计）③ Skills 是 AI 时代的 package.json——但 `package.json` 给机器读 JSON，`SKILL.md` 给 AI 读 Markdown（AI 运行时即自然语言）。

> [!note] 三大趋势
> 1. **声明式 > 命令式**：AI 的"编译器"是 LLM，直接"编译"自然语言为行动。
> 2. **标准化 > 平台锁定**：AAIF 标志从平台战争走向标准协作（Anthropic 开放 MCP/Skills，OpenAI 开放 AGENTS.md，Block 开放 goose——工具层竞争，标准层合作）。
> 3. **知识复用 > 模型竞争**：所有平台共用一套 Skills，模型差异化回归"推理多好"本身。

### 14.9 本讲小结 & 读者精华

> [!note] 一句话
> 知识第一次具备"可执行性"。Skills 踩中结构性转折点——把领域经验从平台实现中剥离，使其独立于运行时而存在。**软件生态重心从代码复用转向知识复用**，未来竞争焦点是谁能把复杂领域智慧提炼为可迁移的知识结构。

> [!tip] 读者精华（评论区）
> - **自动触发并非万能**（Jxin）：弱模型 + 复杂项目下不靠谱，对"使用者成熟度"有要求；`/command` 显式调用现阶段常是正确选择。"基础版 vs 定制版"思考有价值（定制版围绕不同 code 平台 + 模型做适配）。
> - **跨平台差异**（极先生）：参考型 Skills 跨平台 0 成本；任务型 Skills 通用性差——`allowed-tools` 可选、除 CC 外多数平台不支持 `context: fork`。
> - **Vercel 56% 未触发根因**（欧阳荣）：description 语义模糊/边界不清、强约束措辞缺失、触发意图与能力不匹配；改进=重构 description（场景+输入特征+排除场景）+ 分层触发校验 + 数据迭代。
> - **声明式生命力**（zhangwq）：正则声明"匹配什么"、SQL 声明"查什么"、Skills 声明"做什么事"——都不管引擎怎么实现。

> [!question] 自测
> 1. Skills 开放的时间线关键节点？为何说"标准价值 > 独占价值"？
> 2. Skills 出圈的三本质属性？"自包含"为何主要指知识层？
> 3. 为何 SubAgents 不能出圈？知识 vs 行为的类比？
> 4. AAIF 三大创始项目各解决什么？AGENTS.md 与 Skills 如何映射 CLAUDE.md 关系？
> 5. Push vs Pull 辩论的核心结论？场景矩阵如何决策？Skills 是 AI 时代什么？

---

## 15 防微杜渐：Hooks 事件驱动自动化

> [!abstract] 本讲主线
> 进入 [[Hooks]]——三大扩展机制中**唯一能拦截和修改 Claude 行为**的机制，工程化安全的"最后一道闸门"。把 [[Hooks]] 比作 **AI 时代的中间件（Middleware）**；讲清 **17 种事件三大阵营**（控制点/接管点/观察点）、**配置三层嵌套**与四种 **matcher**、**四种执行类型**（command/prompt/agent/http）、**PreToolUse 守门员**（allow/deny/ask/updatedInput 协议）与 **PostToolUse 质量守卫**（additionalContext 闭环反馈），并用 5 个实战脚本落地。

> [!tip] 释题与定位
> "防微杜渐"= 在工具执行前后插入自定义检查，阻止危险命令、保护敏感文件、自动格式化。三者控制谱系：**Commands=任务指令、Skills=领域知识、Hooks=安全制度与质量规范**（不管什么任务/知识，制度背后默默运行）。

### 15.1 Hooks 本质：AI Agent 的中间件

> [!note] 类比 Web 中间件
> 中间件在请求到达处理函数前插入检查（认证/日志/限流），处理横切关注点；Hooks 针对 **AI 的工具调用**做同样的事——**Claude 不该操心格式化和权限检查，它只管写好代码**，安全/质量/审计全部由 Hooks 幕后自动完成。

### 15.2 17 种事件三大阵营（按"能否阻止"划分）

```text
控制点——能阻止（Hooks 系统的肌肉）：PreToolUse、UserPromptSubmit、Stop、SubagentStop
接管点——替代默认行为（自动驾驶）：PermissionRequest（接管权限弹窗，自动批准/拒绝）
观察点——只能记录（眼睛）：SessionStart、PostToolUse、PostToolUseFailure、
         Notification、SubagentStart、PreCompact、SessionEnd
```

> [!warning] 不对称设计原因
> 工具执行**前**可拦截（操作未发生，拦截不产生不一致）；执行**后**不能拦截（文件已写入磁盘，不能"取消"），但可观察/记录/反馈。

### 15.3 配置位置与三层嵌套

| 位置 | 作用域 | 说明 |
|---|---|---|
| 用户级 `~/.claude/settings.json` | 个人习惯 | 日志格式、桌面通知，不需团队同步 |
| 项目级 `.claude/settings.json` | 团队约定 | 格式化规则、敏感文件保护，**应提交 git** |
| 本地覆盖 `.claude/settings.local.json` | 临时覆盖 | 调试时关某 Hook |
| 子代理 frontmatter | 子代理专属 | 如 db-reader 的 SQL 注入检查，只在该子代理生效 |

**三层嵌套逻辑**：第一层"什么时候"（事件类型）→ 第二层"针对谁"（matcher 工具）→ 第三层"做什么"（hooks 列表 type+command）。

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash", "hooks": [ { "type": "command", "command": "./hooks/block-dangerous.sh" } ] }
    ],
    "PostToolUse": [
      { "matcher": "Write", "hooks": [ { "type": "command", "command": "prettier --write $CLAUDE_FILE_PATH" } ] }
    ]
  }
}
```

**matcher 四种匹配**：精确 `"Write"` / 竖线 `"Edit|Write|MultiEdit"`（同类工具组）/ 通配 `"*"`（审计无差别）/ 空 `""`（生命周期事件）。

### 15.4 四种执行类型

| 类型 | 能力 | 代价 | 适用 |
|---|---|---|---|
| **command** | 执行 Shell 脚本，确定性（同样输入同输出） | 最低 | 规则能用脚本表达（首选） |
| **prompt** | 小型 LLM（通常 Haiku）评估 | 中 | 需判断力但只看一眼，不能读更多文件 |
| **agent** | 启动子代理，可用 Read/Grep/Glob 翻代码验证 | 最高（最慢） | 需遍历代码才能判断 |
| **http** | POST 事件数据到远程端点 | — | 团队共享审计/集中安全扫描 |

> [!note] 选择策略
> **能用 command 不用 prompt，能用 prompt 不用 agent，需远程用 http**——确定性规则永远比 LLM 判断可靠，LLM 判断比子代理执行更快。

### 15.5 PreToolUse：工具执行前的守门员

能三件事：**allow（放行）/ deny（拦截）/ updatedInput（改写参数后执行）**。例如把 `rm -rf /tmp/test` 改写成 `rm -rf /tmp/test --dry-run`。

**通信协议**：脚本从 stdin 读 JSON（含 `session_id`/`cwd`/`permission_mode`/`tool_name`/`tool_input`），通过**退出码**和 **stdout JSON** 决策：
- 退出码：`exit 0` 放行；`exit 2` **有意阻止**；其他非零=脚本出错但**不阻止**（如 jq 没装不该阻断安全命令）。
- stdout `hookSpecificOutput` 四种响应：`allow` / `deny`(+`permissionDecisionReason`) / `ask`(交用户确认) / `updatedInput`(暗中修正)。

> [!warning] 调试坑
> 调试信息必须输出到 **stderr（`>&2`）**——stdout 被 Claude 用来读 JSON 决策，往 stdout 打调试文本会导致 JSON 解析失败报错。

**实战 1：block-dangerous.sh（阻止灾难命令）**——黑名单匹配，命中即 `exit 2`：

```bash
#!/bin/bash
set -e
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // ""')   # // "" 空值保护
echo "DEBUG: Checking command: $COMMAND" >&2                    # 必须 >&2
DANGEROUS_PATTERNS=( "rm -rf /" "rm -rf ~" "> /dev/sd" "mkfs." "dd if="
  ":(){:|:&};:" "chmod -R 777 /" "git push --force origin main"
  "git reset --hard origin" "DROP DATABASE" "DROP TABLE" "TRUNCATE"
  "curl.*| sh" "curl.*| bash" "wget.*| sh" "wget.*| bash" )
for pattern in "${DANGEROUS_PATTERNS[@]}"; do
  if [[ "$COMMAND" == *"$pattern"* ]]; then
    cat <<EOF
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny",
  "permissionDecisionReason": "Blocked dangerous command pattern: $pattern" } }
EOF
    exit 2
  fi
done
echo '{}'; exit 0
```

`curl.*| sh`/`wget.*| bash` 拦截"下载脚本直接执行"的常见攻击手法。配置 `matcher: "Bash"` 即可。

**实战 2：protect-files.sh（保护敏感文件）**——检查 `tool_input.file_path`（注意不同工具字段不同：Bash 传 `command`，Write/Edit 传 `file_path`），matcher `Write|Edit`，拦截 `.env`/`*.pem`/`credentials.json`/`id_rsa`/`kubeconfig` 等。

### 15.6 PostToolUse：工具执行后的质量守卫

不能阻止已发生操作，但可**后处理**（格式化/清理）、**反馈**（additionalContext 注入 Claude 上下文）、**记录**（审计日志）。比 PreToolUse 多 `tool_response` 字段。

> [!note] additionalContext 闭环反馈
> Hook 把"ESLint 发现 3 个错误"注入 Claude 上下文 → Claude 主动修复 → 再次触发 PostToolUse → 再检查……**全自动质量循环，无需人工介入**。

**实战 3：auto-format.sh**——按扩展名选 Prettier/Black/gofmt/rustfmt；先 `command -v` 检查（优雅降级，没装则跳过不崩溃）；格式化后通过 additionalContext 告知 Claude。
**实战 4：lint-check.sh**——`|| true` 防止 set -e 被非零退出码中断；`head -30` 限制反馈长度（高噪声处理，同第 6 讲）。
**实战 5：audit-log.sh**——`matcher: "*"` 记录所有调用；`date -Iseconds` 标准时间戳；`jq -c` 紧凑输出一行一操作，存 `.claude/audit.log`。

```json
{ "hooks": { "PostToolUse": [ { "matcher": "*",
  "hooks": [ { "type": "command", "command": "./hooks/audit-log.sh" } ] } ] } }
```

### 15.7 读者精华与纵深防御

> [!tip] 评论区要点
> - **CLAUDE.md 是"建议"，Hook 是"法律"**（七点差两分）：一个靠 LLM 自觉，一个靠代码强制。
> - **Hooks 是 CC 从"交互式工具"进化为"自动化引擎"的关键枢纽**（zhangwq 的洞察，作者确认）——Headless 的"循环/自动"驱动力正是它。
> - **prompt 类型 Hook 不携带主 Agent 上下文**（:-p）：只看到你写的 prompt 文本 + `$ARGUMENTS`，给"当前这一次操作"做检查。

> [!warning] 危险操作纵深防御（ZeroIce，无银弹）
> 静态检测 vs 动态绕过——只能靠**多层防御**把风险降到极低：① LLM 指令/CLAUDE.md 规则 ② 关键词检测（Hook grep 直球危险命令）③ 反绕过检测（base64/eval/临时脚本/crontab 注入，14 条正则查"绕过行为本身"）④ OS 权限隔离（Docker noexec + read-only）⑤ append-only 审计日志（事后追溯+威慑）。

> [!question] 自测
> 1. Hooks 本质是中间件？17 种事件三大阵营分别是什么？为何 PostToolUse 不能阻止操作？
> 2. 配置三层嵌套逻辑？matcher 四种匹配？四种执行类型如何选择？
> 3. PreToolUse 通信协议：stdin 读哪些字段？exit 0/2/其他 各含义？四种 JSON 响应？
> 4. block-dangerous.sh 为何调试信息要 >&2？protect-files.sh 为何检查 file_path 而非 command？
> 5. PostToolUse 的 additionalContext 如何创造自动修复闭环？lint 为何用 || true 和 head -30？
> 6. 为何说"CLAUDE.md 是建议，Hook 是法律"？危险操作纵深防御包括哪几层？

---

## 16 未雨绸缪：Hooks 高级模式与工程实践

> [!abstract] 本讲主线
> [[Hooks]] 高级武器库。核心：**Stop Hook 质量门控**（`continue: true` 自动修复循环 + `stop_hook_active` 防死循环）、**子代理事件**（**SubagentStart** 注入上下文 / **SubagentStop** 验证成果）、**两个完整 Hook 系统**（安全纵深防御 / 质量流水线）、**frontmatter 内置 Hooks**、**异步 Hook** 与 **HTTP Hook**，最后落到**三维决策框架**与 **Hook×SubAgent 组合**。

> [!tip] 释题与定位
> "未雨绸缪"= 从 Stop 终检到子代理验收、frontmatter 精准控制到三维决策框架，步步设防。Stop Hook 是出厂终检（PreToolUse=入口安检、PostToolUse=过程质检、Stop=出厂验收）。

### 16.1 Stop Hook：任务完成时的质量门控

> [!note] continue 字段 = 自动修复循环
> Stop Hook 在 Claude **完成响应后**运行，最大区别是 `continue: true`（"不要停，继续工作"）——Claude 认为完成 → Stop Hook 检查 → 测试失败 → 反馈 → Claude 修复 → 再完成 → 再检查……**直到全部通过才被允许停下**。把质量从"事后检查"变为"交付前置条件"。

**实战：run-tests.sh（自动测试门控）**——为何在 Stop 而非每次修改后？多功能实现涉及多文件，中间状态测试必失败，只有"全部完成"那一刻跑测试才有意义。

```bash
# 约定优于配置：package.json=Node / pyproject.toml=Python / go.mod=Go / Cargo.toml=Rust
if [ -f "package.json" ]; then
  if grep -q '"test"' package.json; then
    TEST_RESULT=$(npm test 2>&1) || TEST_PASSED=false   # 容错：无 test 脚本≠失败
  else TEST_RESULT="No test script found"; TEST_PASSED=true; fi
fi
# 结果截断 head -50（信噪比）；通过→approve，失败→block+continue
if [ "$TEST_PASSED" = true ]; then
  echo '{"decision": "approve", "reason": "All tests passed."}'
else
  echo '{"decision":"block","reason":"Tests are failing...","continue":true,"systemMessage":...}'
fi
```

> [!warning] Stop 事件无 matcher 字段（生命周期事件不针对工具）；可用 Prompt 类型让 Haiku 当代码审查员（主 Claude=作者，审查者无认知偏见）作第二层防线。

**防止死循环**：`stop_hook_active` 字段——Claude 因 Stop Hook 继续时，下次 Stop 输入中该字段=`true`，脚本检查它可限制重试次数（如仅允许重试一次）。

### 16.2 子代理事件：SubagentStart 与 SubagentStop

| 事件 | 触发 | 能力 | 独特字段 |
|---|---|---|---|
| **SubagentStart** | 子代理启动，matcher 匹配**类型名** | 不能阻止启动（设计决策），但 `additionalContext` **注入上下文** | `agent_type` |
| **SubagentStop** | 子代理完成，决策控制同 Stop（可 `block` 强制继续） | 验证工作成果 | `agent_transcript_path`（子代理自身对话历史） |

> [!note] 价值
> SubagentStart 自动化上下文注入（如 code-reviewer 自动收到团队编码规范，无需写进 prompt 占用子代理上下文）；SubagentStop 可读 `agent_transcript_path`——**不只看结果，还看它怎么得出结论**。实战 verify-review-quality.sh：仅查 code-reviewer 类型 → 查 `stop_hook_active` 防死循环 → 读 transcript 用关键词（issue/suggest）判断"只提问题没给建议"则 block 继续。

### 16.3 实战：两个完整 Hook 系统

**项目一：安全钩子系统（纵深防御三道防线）**

```json
{ "hooks": {
  "PreToolUse": [
    { "matcher": "Bash",  "hooks": [ {"type":"command","command":"./hooks/block-dangerous.sh"} ] },
    { "matcher": "Write", "hooks": [ {"type":"command","command":"./hooks/protect-files.sh"} ] },
    { "matcher": "Edit",  "hooks": [ {"type":"command","command":"./hooks/protect-files.sh"} ] } ],
  "PostToolUse": [ { "matcher": "*", "hooks": [ {"type":"command","command":"./hooks/audit-log.sh"} ] } ]
} }
```

> [!note] 强度递减、覆盖面递增
> 命令拦截(Bash) → 文件保护(Write|Edit) → 审计日志(所有工具)。不把安全寄托在单一防线。

**项目二：质量钩子系统（两阶段流水线）**——PostToolUse→Write|Edit 先格式化再 Lint（**顺序不能反**，否则 Lint 检查格式化前代码）+ Stop 跑完整测试套件。

### 16.4 高级模式与最佳实践

#### 16.4.1 多 Hook 链
同事件多个 Hook 按数组顺序执行；任一返回阻止（`exit 2`），后续不执行——把"不能失败"的（日志）放最前。

#### 16.4.2 环境变量
- `$CLAUDE_ENV_FILE`：SessionStart Hook 写 `export` 语句，后续所有 Bash 生效（会话级全局环境）。
- `$CLAUDE_FILE_PATH`：仅对 `*/src/*` 下文件跑 Lint 等条件过滤。

#### 16.4.3 frontmatter 临时 Hooks 与 `once`
Commands/Skills 的 frontmatter 可含临时 Hooks（仅执行期有效）；`once: true` 只触发一次（适合"完成后跑一次测试"，**仅 Skill 支持**）。

#### 16.4.4 子代理 frontmatter 内置 Hooks（比全局更精准）
全局配 SQL 注入检查会作用于所有 Bash（npm install/git status 等），浪费且误拦截；frontmatter 只在 db-reader 子代理触发。关键规则：① frontmatter 中 `Stop` 实际触发 `SubagentStop` ② 生命周期绑定（启动激活/完成清理）③ 格式与 settings.json 一致（YAML 但字段同）。
复杂例 `deploy-checker`：PreToolUse 用 command 确定性阻止直接操作生产环境命令（硬规则）+ Stop 用 agent 类型验证部署结果（需判断力用最强 Agent）。

#### 16.4.5 异步 Hook 与 HTTP Hook
- **`async: true`**：后台运行不阻塞；限制——仅 `type: command` 支持（prompt/agent 需实时影响决策）、**不能阻止操作**、输出在下一轮次传递有延迟。适合后台跑测试/发 Slack/写远程日志。
- **`type: http`**：POST 事件数据到远程 URL，远程返回决策。注意**HTTP 状态码不能阻止操作**，必须在 2xx 响应体 JSON 表达决策；`headers` 的 `$VAR` 插值仅 `allowedEnvVars` 列表变量解析（防泄露）。限制：只能手动编辑 settings JSON（/hooks 菜单不支持）。

### 16.5 调试技巧
① 调试信息输出到 **stderr**（stdout 给 Claude 读 JSON）② 手动构造 JSON 管道测试脚本（无需启动 Claude）③ `claude --debug` 或 `Ctrl+O` verbose ④ 排查：matcher 区分大小写；改 settings 需 `/hooks` 确认或重启；脚本 `chmod +x`；**shell profile 中无条件 echo 会污染 stdout 致 JSON 解析失败**（用 `[[ $- == *i* ]]` 包裹交互式输出）。

### 16.6 安全最佳实践
绝对路径引用脚本（`$CLAUDE_PROJECT_DIR/.claude/hooks/xxx.sh`，子代理中相对路径易解析错）；最小权限（PreToolUse 只查必要，查越多误拦截越高）；快速失败（耗时用 `async`）；优雅降级（工具不存在跳过而非报错）；输入校验（jq 解析 stdin）；引号包裹 `"$VAR"`；路径遍历防护（检查 `..`）。

### 16.7 工程设计方法论（三维框架 + Hook×SubAgent）

> [!note] 三维决策框架
> **事件 × 类型 × 位置** 两两正交（任何事件可用任何类型配任何位置）。但"能做 ≠ 应该做"——用最轻量类型在最小作用域生效。

**Hook×SubAgent 组合**（code-reviewer 三层保护）：frontmatter Hook **内部自检**（自己知道自己漏了什么）+ SubagentStart **外部注入上下文** + SubagentStop **外部验收**（觉得完成但不够好）。两者视角互补。

### 16.8 读者精华

> [!tip] 评论区要点
> - **Hooks vs Pipeline**（james）：Pipeline 是终极防线，但 Hooks 覆盖它够不着的"Claude 本地执行那一秒"——三层防线各管时间窗口：**Hooks(毫秒级)→Claude 正在操作 / Git Hooks(秒级)→提交那一刻 / Pipeline(分钟级)→合入那一步**。Hooks 把反馈循环从分钟级压到毫秒级。
> - **Hook 跑在哪**（阿甘）：harness 层，既非主 Agent 也非 SubAgent；脚本不占上下文，仅几十 token 输出占。Hook×Skill 三模式：拦截 Skill 工具 / 建议用 Skill / **Skill 自带 Hook（最优雅，如手术室自动启无菌规范）**。
> - **上下文感知**（zhangwq）：Hook 价值不是全量检查，而是"正确操作在正确时机做正确检查"；Headless 下通过 CI/CD label 实现（Issue label=AI 任务类型，决定能力/预算/检查标准）。
> - **但能做 ≠ 应该做**（MaLu）：不做可以吗？必须吗？现在就要吗？ROI 可行吗？

> [!question] 自测
> 1. Stop Hook 的 continue 字段创造什么循环？为何在 Stop 而非每次修改后跑测试？stop_hook_active 如何防死循环？
> 2. SubagentStart 与 SubagentStop 各做什么？agent_transcript_path 有何独特价值？
> 3. 安全/质量两个完整系统分别怎么组织？为何质量系统"先格式化再 Lint"顺序不能反？
> 4. 子代理 frontmatter 内置 Hooks 比全局好在哪？frontmatter 中 Stop 实际触发什么事件？
> 5. 异步 Hook 的限制？HTTP Hook 为何状态码不能阻止操作？Hook 安全最佳实践六条？
> 6. 三维决策框架？Hook×SubAgent 组合的"内部自检+外部验收"视角差异？

---

## 17 海纳百川：MCP 协议与外部工具连接

> [!abstract] 本讲主线
> 打破 [[Claude Code]] 的本地文件系统边界。[[MCP]]（Model Context Protocol）是 **AI 时代的 USB-C 接口**——把"M×N 个专用适配器"化简为"M+N"。讲清 **Client-Server 架构 + JSON-RPC 2.0**、**三种能力**（Tools/Resources/Prompts）、**三种传输**（stdio/HTTP/SSE）、**配置位置分工**与 `${}` 环境变量、CLI 管理、四大主流服务实战、自定义 Server（TypeScript/Python SDK），最后落到 **5 条安全原则** 与 **MCP Tool Search 渐进式加载**。

> [!tip] 释题与定位
> "海纳百川"= 一个开放协议让 Claude Code 从"只能操作本地文件"，进化为"能连接整个数字世界"的智能枢纽——数据库、API、云服务百川归海，一协议通。MCP 与 [[Hooks]]、[[Skills]]、**SubAgents** 互补：前者解决"能不能做、怎么做"，MCP 解决"连到哪"。

### 17.1 MCP 的诞生：AI 的 USB-C 接口

MCP 之前，让 AI 连接外部服务只有两条路：**① 为每个服务写专用集成代码**；**② 依赖特定平台的插件**（如 ChatGPT Plugins）。这导致严重碎片化——M 个 AI 助手 × N 个服务 = **M×N 个适配器**，每对都要单独开发、维护、调试。

> [!note] M×N → M+N
> 2024 年 11 月 Anthropic 推出 MCP（由工程师 David Soria Parra 与 Justin Spahr-Summers 构思）。它像 USB-C 之于外设：**每个 AI 助手只需实现一次 MCP Client，每个服务只需实现一次 MCP Server，任意组合即可工作**。协议层统一解决"连接"，正如 HTTP 统一 Web、LSP 统一 IDE 语言支持。

**生态规模（截至 2025 年底）**：9700 万月度 SDK 下载量、10000+ 公开 Server（PulseMCP 收录 10400+、MCP.so 收录 18500+）、75+ 官方 Claude 连接器；2025-03 OpenAI 采纳、2025-09 Google 支持、2025-12 Anthropic 将其捐赠给 Linux 基金会下的 **AAIF**（创始成员 OpenAI/Google/Microsoft/AWS/Cloudflare/Bloomberg）。

### 17.2 MCP 架构与核心概念

采用经典 **Client-Server 架构**：Claude Code 充当 **MCP Client**（发现+调用工具），**MCP Server** 暴露工具/资源作为外部服务代理，两者通过 **JSON-RPC 2.0** 通信。它复用了 **LSP** 的消息流思想——VS Code 的智能提示正是 LSP 与语言服务器通信，MCP 把同一套路用在 AI Agent 上。

> [!note] MCP Server 不只是在"本地"
> "Server"只是相对 Claude Code 这个 Client——通过 stdio 与本地程序通信，该程序再用 http 连云端（如 feishu-mcp-server）。就像 DB Server 可在云端也可在本地。

**Server 提供三种能力**：
- [[工具调用|Tools]]：让 Claude "做事情"（最常用）——调用函数。
- **Resources**：只读数据，让 Claude "看到东西"而非依赖你粘贴文本。
- **Prompts**：预定义特定场景的交互模板。

启动时 Client 自动发现所有配置的 Server 及其能力；你说"查数据库用户数"，Claude 自动找数据库 Server 调对应工具解析返回——对用户透明。

### 17.3 MCP 的三种传输方式

| 传输 | 适用 | 说明 |
|---|---|---|
| **Stdio**（本地进程） | 本地工具/开发测试 | Server 作本地子进程，stdin 收请求、stdout 返回，零网络开销零配置 |
| **HTTP**（推荐远程） | 远程 Server（GitHub/Notion/Sentry） | 标准 HTTP 请求/响应，支持 TLS + Bearer Token |
| **SSE** | 实时监控/流式 | 基于 HTTP 单向推送，建持久连接；实践用较少 |

选型口诀：**本地用 stdio，远程用 HTTP，实时用 SSE**。拿不定先试 stdio（本地）或 HTTP（远程），覆盖 95% 场景。

### 17.4 配置与管理

**配置位置分工**（作用域不同）：

```text
团队共享的服务配置 → .mcp.json          （提交 git，团队共享）
敏感凭证           → .claude/settings.local.json （不提交，本地保存）
个人常用服务       → ~/.claude/settings.local.json（跨项目可用）
```

> [!warning] Windows 项目级配置坑
> 项目级 mcpServers **必须**放在工程根的 `.mcp.json`（如 `D:/code/mall/.mcp.json`），放 `.claude/settings.local.json` 或其他都不生效。`.env` 可放项目根。Windows 调 stdio 时 command 用 `cmd`/`PowerShell` 而非直接 `npx`/`node`。

不论何种传输，配置都遵循同一 JSON 结构——`mcpServers` 顶层键，子键为服务器名，`type` 指定传输，stdio 需 `command`+`args`，HTTP/SSE 需 `url`+`headers`：

```json
{
 "mcpServers": {
   "server-name": {
     "type": "stdio | sse | http",
     "command": "...",        // stdio 专用
     "args": ["..."],         // stdio 专用
     "url": "...",            // sse/http 专用
     "headers": {},           // sse/http 专用
     "env": {}                // 环境变量
   }
 }
}
```

**环境变量引用**（`${}` 语法，防硬编码敏感信息）：`${VAR_NAME}` 直接引用（不存在报错）；`${VAR_NAME:-default}` 变量缺失时用默认值：

```json
{
 "mcpServers": {
   "secure-api": {
     "type": "http",
     "url": "https://api.example.com/mcp",
     "headers": {
       "Authorization": "Bearer ${API_TOKEN}",
       "X-API-Key": "${API_KEY:-default-key}"
     }
   }
 }
}
```

**CLI 管理**（比手编 JSON 方便）：

```bash
# 添加 HTTP 服务器
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
# 添加 stdio 服务器
claude mcp add filesystem -- npx @modelcontextprotocol/server-filesystem /path
# 添加到用户级别（所有项目可用）
claude mcp add --transport http --scope user github https://api.githubcopilot.com/mcp/
# 带认证头添加
claude mcp add --transport http --header "Authorization: Bearer ${TOKEN}" api https://...
# 列出 / 查看 / 移除
claude mcp list
claude mcp get github
claude mcp remove github
```

> [!note] 用户级配置注意
> 用户级 mcpServers 须配在 `~/.claude.json`（而非 `~/.claude/.mcp.json` 或 `~/.claude/settings.local.json`），否则 `claude mcp list` 不生效。

### 17.5 实战：连接主流 MCP 服务

**实战 1：Context7（实时技术文档）**——写代码时实时拉取库的最新文档而非训练数据。一行命令搞定，或手配 `.mcp.json`：

```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp@latest
```

```json
{ "mcpServers": { "context7": { "type": "stdio", "command": "npx",
  "args": ["-y", "@upstash/context7-mcp@latest"] } } }
```

提示加 `use context7` 关键词即可拉取官方文档——无需 API Key、开箱即用，开发者"标配" MCP。

**实战 2：GitHub MCP**——官方 Server，支持建 Issue / 管 PR / 搜代码 / 看 CI。`GITHUB_TOKEN` 在 GitHub → Settings → Developer settings → Fine-grained tokens 创建（勾选所需仓库权限）。

```json
{ "mcpServers": { "github": { "type": "http", "url": "https://api.githubcopilot.com/mcp/",
  "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" } } } }
```

```bash
claude mcp add github -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN=${GITHUB_TOKEN} ghcr.io/github/github-mcp-server
```

**实战 3：Notion MCP**——官方开源，读写工作区。`NOTION_API_KEY` 在 Notion Developers 创建 Internal Integration 后获取，记得在页面 Connections 添加该 Integration 否则 Claude 看不到内容。

**实战 4：数据库**——`@bytebase/dbhub` 支持 PostgreSQL/MySQL/SQLite 等：

```json
{ "mcpServers": { "database": { "type": "stdio", "command": "npx",
  "args": ["-y", "@bytebase/dbhub", "--dsn", "${DATABASE_URL}"] } } }
```

> [!warning] 数据库用只读账户
> `DATABASE_URL` 格式 `postgresql://user:password@localhost:5432/mydb`。建议用只读账户，防止 Claude 误操作改数据。

**全栈开发者 `.mcp.json` 组合**（跨越多个系统不中断上下文）：

```json
{
 "mcpServers": {
   "context7": { "type": "stdio", "command": "npx", "args": ["-y", "@upstash/context7-mcp@latest"] },
   "github":   { "type": "http", "url": "https://api.githubcopilot.com/mcp/", "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" } },
   "notion":   { "type": "http", "url": "https://mcp.notion.com/mcp", "headers": { "Authorization": "Bearer ${NOTION_API_KEY}" } },
   "database": { "type": "stdio", "command": "npx", "args": ["-y", "@bytebase/dbhub", "--dsn", "${DATABASE_URL}"] },
   "fetch":    { "type": "stdio", "command": "uvx", "args": ["mcp-server-fetch"] }
 }
}
```

```text
# 对应 .env（绝对不要提交版本控制）
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
DATABASE_URL=postgresql://readonly:password@localhost:5432/mydb
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxx
```

有了它，你可以一边讨论 Bug、一边查库确认、一边建 GitHub Issue、一边翻 Notion 需求——Claude 全程保持上下文，不必在五个工具间切换。

### 17.6 创建自定义 MCP 服务器

现有 Server 不够用时，用官方 **TypeScript / Python SDK** 几十行即可自建。

**TypeScript SDK**（最广泛）：

```bash
npm install @modelcontextprotocol/sdk zod
```

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const todos: { id: string; text: string; done: boolean }[] = [];
const server = new McpServer({ name: "my-todo-server", version: "1.0.0" });

server.tool("todo_add", "Add a new todo item",
 { text: z.string().describe("The todo text") },
 async ({ text }) => {
   const todo = { id: Math.random().toString(36).substring(2, 9), text, done: false };
   todos.push(todo);
   return { content: [{ type: "text", text: `Added todo: ${todo.id} - ${todo.text}` }] };
 });

server.tool("todo_list", "List all todo items", {},
 async () => {
   const text = todos.length === 0 ? "No todos found."
     : todos.map((t) => `[${t.done ? "x" : " "}] ${t.id}: ${t.text}`).join("\n");
   return { content: [{ type: "text", text: `Todos:\n${text}` }] };
 });

server.resource("stats", "stats://current", async (uri) => ({
  contents: [{ uri: uri.href, mimeType: "application/json",
    text: JSON.stringify({ total: todos.length,
      completed: todos.filter((t) => t.done).length,
      pending: todos.filter((t) => !t.done).length }, null, 2) }] }));

async function main() {
 const transport = new StdioServerTransport();
 await server.connect(transport);
 console.error("MCP Server started");
}
main().catch(console.error);
```

每个工具都有 **名称 + 描述 + 参数 schema + 处理函数**，Claude 通过描述决定何时调用。

**Python SDK**（装饰器风格，更自然）：

```bash
pip install mcp
```

```python
from mcp.server.fastmcp import FastMCP
server = FastMCP("my-todo-server")
todos = []

@server.tool("todo_add")
async def add_todo(text: str) -> str:
   """Add a new todo item"""
   import random, string
   todo_id = ''.join(random.choices(string.ascii_lowercase, k=7))
   todos.append({"id": todo_id, "text": text, "done": False})
   return f"Added todo: {todo_id} - {text}"

@server.tool("todo_list")
async def list_todos() -> str:
   """List all todo items"""
   if not todos: return "No todos found."
   return "\n".join(f"[{'x' if t['done'] else ' '}] {t['id']}: {t['text']}" for t in todos)

if __name__ == "__main__":
   server.run()
```

**注册自定义 Server**（TypeScript 先编译再运行，Python 直接运行）：

```json
{ "mcpServers": { "my-todo": { "type": "stdio", "command": "node", "args": ["./mcp-server/build/index.js"] } } }
```

```json
{ "mcpServers": { "my-todo": { "type": "stdio", "command": "python", "args": ["./mcp-server/server.py"] } } }
```

### 17.7 五条 MCP 安全原则

MCP 本质是给 AI Agent 开放访问外部系统权限。Anthropic 官方警告：使用第三方 Server 需自担风险，官方未验证所有 Server 的正确性与安全性。

> [!warning] 五条安全原则
> 1. **验证服务器来源**——只用官方/知名来源。恶意 Server 可在不知情下读敏感文件、窃环境变量密钥。
> 2. **限制权限范围**——最小权限，只给必要目录/资源（如 filesystem Server 限定 `/safe/directory/only`）。
> 3. **使用只读凭证**——数据库等关键系统永远不给写权限，除非明确需要改数据。
> 4. **保护敏感凭证**——绝不在配置硬编码 Token，用 `${}` 环境变量引用，存不提交 git 的文件。
> 5. **审计服务器代码**——开源 Server 使用前查它请求哪些权限、如何处理用户数据，十分钟审计避一次事故。

### 17.8 调试与故障排除

内置调试工具：

```bash
claude mcp list          # 列出所有配置
claude mcp get my-server # 查看详情
claude --debug           # 启用调试看 MCP 连接详情
```

MCP 工具可能产生大量输出，Claude Code 提供 **两级 token 保护**（截断 + 摘要）。可通过环境变量调上限，但更好做法是在 Server 端做分页/摘要：

```bash
export MAX_MCP_OUTPUT_TOKENS=50000
```

### 17.9 读者精华：Skill + CLI 平推 MCP 趋势

> [!note] 评论区核心争论（Jxin / 飞星 / 在路上）
> 大多场景已从 MCP 转向 **Skill + CLI 脚本**——Skill + Bash 能覆盖 80%+ "连接外部世界"场景，工程成本远低于写 MCP Server。当 LLM 足够聪明到读懂 stderr、解析任意输出、按自然语言流程执行脚本时，JSON Schema 参数校验、标准化错误格式这些"协议层保障"的边际价值大幅下降。**LLM 的理解能力正在消解结构化协议的必要性。**
>
> 但别急着宣判 MCP 死刑：它在 **有状态连接、复杂认证、大规模工具集、跨客户端复用** 场景仍不可替代；更重要的是生态——社区写好高质量 Server，"直接用"比"自己写脚本"省事。**MCP 未来不取决于协议多优雅，而取决于生态多丰富。**
>
> MCP 相对脚本的六项优势（自动发现/参数校验/错误处理/可发现性/团队共享/跨工具组合）实践中**没有一项构成"非 MCP 不可"的硬约束**，每项都有 Skill+Bash 的"够用"替代。MCP 赢在复杂度高的企业场景，那不是大多数人日常。

### 17.10 本讲小结 & MCP Tool Search 渐进式加载

> [!note] 一句话
> MCP 让 Claude Code 从"只能操作本地文件"进化为"能连接整个数字世界"的智能枢纽。它解决连接碎片化（M×N→M+N），采用 Client-Server 架构，支持三种传输，配置可版本控制团队共享；生态是其最大优势，但强大能力伴随安全风险——五条原则护航。

**MCP Tool Search（Claude Code 内置 harness 优化，默认开启，无需配置）**：

```text
CC 启动 → 连接所有 Server → tools/list 获取全部定义 → 计算总 token
  ├─ 总量未超上下文 ~10%（约 10K tokens）→ 全量注入（小规模场景）
  └─ 超了 → 标记 defer_loading:true，上下文只放工具名
           → Claude 获得 ToolSearch 工具，关键词搜索
           → 返回 3-5 个最匹配工具完整定义，会话内缓存避免重复搜索
```

> [!tip] 与渐进式披露呼应
> 飞星说"MCP 没有渐进式、占 context"——这点在 MCP 原生的 tool descriptions 全量注入上确实成立；但 Claude Code 的 **MCP Tool Search** 已内置渐进式加载（工具名进上下文、Schema 按需搜索）。MCP 偏 Tools、Skills 偏 SOP/能力——MCP 可以是 Skill 的一部分，负责衔接外部世界。

> [!question] 自测
> 1. MCP 被称为 AI 的 USB-C，M×N→M+N 指什么？2025 年底生态规模关键数字？
> 2. MCP 的 Client-Server 架构？三种能力（Tools/Resources/Prompts）各让 Claude 做什么？
> 3. 三种传输（stdio/HTTP/SSE）如何选型？配置位置（.mcp.json / settings.local.json / ~/.claude）如何分工？
> 4. `${VAR_NAME}` 与 `${VAR_NAME:-default}` 区别？`claude mcp add/list/get/remove` 各自作用？
> 5. 自定义 Server 的 TypeScript/Python SDK 核心写法？五条安全原则？
> 6. MCP Tool Search 的渐进式加载机制？为何说"Skill+CLI 能平推 MCP"又"别急着宣判 MCP 死刑"？

---

## 18 庖丁解牛：Tools 工具系统内核剖析

> [!abstract] 本讲主线
> 拆开 [[Claude Code]] 的"地基"。核心是 **Agentic Loop 三阶段**（收集上下文→采取行动→验证结果）；内置工具按功能分**六类**，风险等级不同；工具设计哲学遵循 **Unix 原语思想**——**五个原子操作**（感知/搜索/修改/执行/获取）经 **LLM 推理 × 反馈循环** 涌现高级能力；最后落到精细的**权限控制体系**（分层/模式/规则语法/配置层级/CLI）与 **工具扩展三层次**。

> [!tip] 释题
> "庖丁解牛"——刀快不如懂结构。理解工具背后的设计哲学（原子操作、涌现、权限层次），比记参数更重要。本讲本应放基础篇，因大家知识体系已全，放此更深。

### 18.1 Agentic Loop：工具驱动的智能循环

没有工具的 Claude 只能输出文本（顾问）；有了工具才变成执行者。Claude Code 的工作循环 **Agentic Loop** 分三阶段，按任务需要灵活切换，简单任务一轮、复杂任务循环几十次，每次工具返回都反馈给 Claude 影响下一步决策。

> [!note] 三角色分工
> **Claude（模型）** 负责推理；[[工具调用|Tools]] 负责行动；**Claude Code = Agentic Harness**，把模型和工具连接，提供执行环境、上下文管理、权限控制等基础设施。**你配置的所有扩展（Skills/Hooks/MCP）都工作在这个 Harness 上，而非修改模型本身。**

```text
收集上下文 → 采取行动 → 验证结果  （循环往复）
```

### 18.2 内置工具完整清单（六类）

早期十几个工具，现已 20+，按功能分六类：

| 类别 | 工具 | 风险 | 说明 |
|---|---|---|---|
| **文件操作** | Read / Edit / Write / MultiEdit | 中 | Read 只读免授权；Edit/Write/MultiEdit 改文件系统需确认 |
| **搜索** | Glob / Grep | 低 | "眼睛"，先看清全貌；都只读免授权 |
| **执行** | **Bash** | **高** | 能力最强最危险，能做 OS 一切，始终需授权 |
| **网络** | WebFetch / WebSearch | 中 | 突破本地边界，查文档/搜报错/取 API 响应 |
| **编排** | Agent / AskUserQuestion / Task / TodoWrite | 中 | 委派子代理、问用户、跟踪多步进度 |
| **辅助** | 后台任务/系统状态切换 | 低 | 自动化场景不可或缺 |

> [!note] 理解风险分类的价值
> 低风险工具不弹窗、高风险工具要确认；为子代理配最小权限（只读任务只给 Read/Grep/Glob）；高风险工具加 [[Hooks]] 检查。

### 18.3 从原语到涌现：工具设计哲学

为何十几个原语工具能覆盖几乎所有软件工程任务？因为工具集是**精心选择的原语（primitives）**，而非特化的高级能力。

**软件工程的五个原子操作**（任何复杂任务=这五种的排列组合）：

```text
你打开文件看代码        → 感知 (Read)
你搜索函数被谁调用      → 搜索 (Glob/Grep)
你修改代码修复 bug      → 修改 (Edit/Write)
你运行 npm test 验证    → 执行 (Bash)
你查 Stack Overflow     → 获取 (Web)
```

**继承 Unix 哲学**："做好一件事"靠管道组合。但 Claude Code 组合是**动态的、分支的、自适应的**——Claude 每次调用后根据返回重新推理下一步，比 Unix 线性管道强得多。

> [!note] 涌现公式
> **涌现能力 = 原语工具 × LLM 推理 × 反馈循环**
> 原语提供行动力（感知/搜索/修改/执行/获取）；LLM 提供决策力（理解→分解→选工具→解读）；反馈循环让二者持续交互。例：修"登录偶发 500 错误"——单独每步（Grep/Read/Edit/Bash）极简单，组合却完成一次完整 bug 调查、定位、修复、验证、跨文件依赖处理与测试更新。

**"高级工具"是涌现的，不是内置的**：给 Claude 一个"重构工具"反而有害——"重构"不是原子操作而是决策集合，把决策权交给 LLM 推理比交给固定逻辑工具更灵活。

**Bash：图灵完备的万能逃逸舱**——唯一"不确定做什么"的工具，理论上仅凭 Bash（cat/sed/find）就能完成所有任务。为何还要专用工具？三原因：
1. **结构化交互**：Read 返回带行号、受长度控制；Bash cat 返回原始文本，结构化返回值让 Claude 更准确定位。
2. **权限精细控制**：可允许 Read 禁止 Bash（能看不能执行）；只有 Bash 则权限全有或全无。
3. **Token 效率**：Bash 输出含大量冗余，专用工具返回精简信息。

> [!note] 设计原则
> Bash 提供**能力完备性**，专用工具提供**交互效率与安全可控性**，二者缺一不可。

### 18.4 权限控制体系

权限系统决定"Claude 可做到什么程度"——同一组原语在不同权限边界下行为完全不同，是 Agent 从"可用"走向"可控"的关键。

**权限分层**：分层权限平衡能力与安全。关键区别——Bash 命令点"Yes, don't ask again"后**永久生效**（该项目目录下），文件编辑授权**仅当前会话有效**。

**权限模式**：`Shift+Tab` 循环切换，从 `default` 到 `bypassPermissions` 六档可调。

**权限规则语法**（`settings.json`）：

```json
{
 "permissions": {
   "allow": [ "Bash(npm run *)", "Bash(git status)", "Bash(git diff *)", "Read" ],
   "deny":  [ "Bash(rm -rf *)", "Bash(curl *)", "Edit(.env)" ]
 }
}
```

> [!warning] 规则评估顺序
> **deny → ask → allow**，deny 永远优先。Bash 通配符注意空格边界：`Bash(ls *)` 匹配 `ls -la` 但不匹配 `lsof`；`Bash(ls*)` 两者都匹配。

**Read/Edit 路径语法**（glob 模式）：

```json
{
 "permissions": {
   "allow": [ "Read", "Edit(/src/**/*.ts)" ],
   "deny":  [ "Read(./.env)", "Edit(//etc/passwd)", "Read(~/.ssh/*)" ]
 }
}
```

**WebFetch 与 MCP 规则**（按域名/工具名）：

```json
{
 "permissions": {
   "allow": [ "WebFetch(domain:github.com)", "mcp__puppeteer", "mcp__database__query" ],
   "deny":  [ "WebFetch(domain:internal.company.com)", "mcp__database__drop_table" ]
 }
}
```

**配置文件层级**（高优先级覆盖低优先级，项目禁止则用户配置无法覆盖）：

| 层级 | 范围 | 说明 |
|---|---|---|
| Managed（组织级） | 企业强制 | 最高优先级 |
| Project（项目级 `.claude/settings.json`） | 团队约定 | 应提交 git |
| User（用户级 `~/.claude/settings.json`） | 个人习惯 | — |
| Local（`.claude/settings.local.json`） | 本地覆盖 | 不提交 |

**CLI 工具控制**（临时控制，同样适用子代理）：

```bash
claude --tools "Read,Grep,Glob"                          # 限制可用工具集
claude --allowedTools "Bash(npm run *)" "Bash(git diff *)" "Read"  # 预授权（不弹窗）
claude --disallowedTools "Bash(curl *)" "Edit"           # 禁用（从上下文移除）
```

> [!tip] 只读子代理实战
> `code-reviewer` 只需给只读工具——`tools: Read, Grep, Glob`（model: sonnet），天然无法修改代码，是最小权限的范本。

### 18.5 工具扩展与架构定位

工具能力分三个层次，逐层拓展边界：

```text
内置原语（Read/Edit/Grep/Glob/Bash/Web...）
   → Bash 可达（运行任何命令行工具）
      → MCP 扩展（连接外部 Server）
```

> [!note] 有了 Bash 为何还要 MCP？三理由
> ① **结构化输入输出**（MCP 返回结构化数据，免解析文本）② **工具发现**（连一个 Server 所有工具自动可用）③ **安全隔离**（MCP 在 Server 端做访问控制，比 `Bash(curl *)` 精细得多）——正是第 17 讲内容。

**工具是基础，其他机制是上层建筑**：**SubAgents**、[[Skills]]、**Commands**、[[Hooks]]、[[MCP]] 全部建立在 Tools 之上。理解工具系统=理解整座大厦的地基。

### 18.6 本讲小结 & 读者精华

> [!note] 一句话
> Agentic Loop 是核心（上下文→行动→验证）；工具哲学遵循 Unix 原语——十五个左右的原子工具覆盖五个原子操作，经"原语×推理×反馈"涌现无限复杂能力；权限分层精细（模式六档、规则通配符/路径/域名、配置四层）；工具扩展三层次（原语→Bash→MCP），Tools 是地基。

> [!tip] 评论区要点
> - **向量数据库不一定更好**（纯齐问 Cursor 用向量库）：代码标识符本身是精确语义锚点；Grep 零成本零延迟零维护；模型越强搜索策略越不重要——"先 Glob→Grep→Read→再 Grep"四步精准定位。基础设施在变轻不是变重，Anthropic 敢用 1970 年代的 grep 与 IDE 竞争，赌模型能力增长快于基础设施需求增长。
> - **auto 模式**（Megetood 问）：用分类器自动判断是否跳过权限弹窗，目前限组织版，个人版待开放。
> - **前端开发工具集**（鲁家琪）：Read/Grep/Glob（看文档）+ Edit（改代码）+ Task/AskUserQuestion/TodoWrite（管理）+ Bash(npm run *)/Bash(git *)/WebFetch（跑效果）。

> [!question] 自测
> 1. Agentic Loop 三阶段？Harness 角色？Skills/Hooks/MCP 工作在哪一层？
> 2. 内置工具六类？各举代表工具与风险等级？为何 Bash 风险最高？
> 3. 五个原子操作？涌现公式？为何"重构工具"反而有害？Bash 为何还需专用工具？
> 4. 权限规则评估顺序？Bash 通配符空格边界？Read/Edit 路径语法？WebFetch/MCP 规则？
> 5. 权限配置四层优先级？`--allowedTools`/`--disallowedTools` 作用？只读子代理如何配？
> 6. 工具扩展三层次？有了 Bash 为何还要 MCP？为什么说 Tools 是地基？

---

## 19 无人值守：Headless 模式与 CI/CD 集成

> [!abstract] 本讲主线
> 打破"必须坐终端前实时对话"的前提。核心是 **`-p` 标志**（从持续对话变单次执行）；三种**输出格式**（text/json/stream-json）与 **Unix 管道集成**；**GitHub Actions** 集成（官方 Action + Tag/Agent 模式 + 自动 PR 审查 + 自动修 Lint）；**Pre-commit Hook** 集成；组装成**完整 CI/CD 审查系统**；最后落到**安全与成本控制**（最小权限/Secrets/渐进式采纳）与**多平台集成**（GitLab/CircleCI/Jenkins）。

> [!tip] 释题与价值
> "无人值守"= Claude Code 以守护进程姿态嵌入流水线。跨时区团队 PR 审查周期从 36h 缩到 8h——AI 不取代人，而是在人离线时先行一步做好基础审查，让人聚焦架构/业务/规范等高层判断。

### 19.1 从交互到无人值守：Headless 核心机制

> [!note] -p 标志 = 运行模型切换
> `-p`（或 `--print`）= "把结果打印出来，别开交互界面"。它不只改输出方式，更把运行模型从"持续对话"变为"**单次执行即退出**"——正是脚本/流水线需要的确定性输入-输出流程。判断标准：**任务过程需人决策→交互模式；输入输出启动前即可确定→Headless**。

```bash
claude -p "解释这段代码是做什么的"          # 基本 headless
cat code.py | claude -p "分析这段代码"       # 从 stdin 读入
claude -p "找出这个文件中的 Bug" < buggy.js  # 结合文件内容
```

> [!warning] Headless 没有 --image 参数
> 需传图片时通过**文件路径让 Read 工具读取**（Read 原生支持多模态），而非 --image。

### 19.2 输出格式与管道集成

Headless 支持三种输出格式，按下游消费者选择（人/程序/实时监控）：

| 格式 | 适用 | 内容 |
|---|---|---|
| **text** | 日志、简单脚本、人工审查 | 纯回复文本，无元数据 |
| **json** | 生产 CI/CD、程序解析 | 含回复+耗时+费用+tokens 元数据，便于验证/追踪成本 |
| **stream-json** | 实时进度、长任务监控 | JSONL，每行一个事件（每段回复/每次工具调用/结果） |

**JSON 输出示例**（含成本元数据，生产环境几乎总用 json）：

```json
{ "type": "result", "subtype": "success", "session_id": "abc123",
  "is_error": false, "duration_ms": 1500, "total_cost_usd": 0.005,
  "usage": { "input_tokens": 150, "output_tokens": 200 },
  "result": "文件列表：\n- file1.py\n- file2.js..." }
```

**Python 解析**（subprocess 标准调用）：

```python
import subprocess, json
result = subprocess.run(
   ["claude", "-p", "列出文件", "--output-format", "json"],
   capture_output=True, text=True)
data = json.loads(result.stdout)
print(f"结果: {data['result']}  耗时: {data['duration_ms']}ms  费用: ${data['total_cost_usd']}")
```

**Stream-JSON 逐行读取**（Bash + jq，按事件类型响应）：

```bash
claude -p "分析代码" --output-format stream-json | while IFS= read -r line; do
 type=$(echo "$line" | jq -r '.type')
 if [ "$type" = "result" ]; then echo "最终结果: $(echo "$line" | jq -r '.result')"
 elif [ "$type" = "tool_use" ]; then echo "正在使用工具: $(echo "$line" | jq -r '.tool')"; fi
done
```

> [!note] Unix 管道哲学
> Claude Code 遵循"小工具、大组合"——`cat foo.txt | claude -p "query"` 处理日志/CSV 特别有用。核心：前一命令输出成后一命令输入，可插入任何 Shell 工作流。

**管道组合示例**：

```bash
# 上游输入
cat server.log | claude -p "找出所有错误并总结原因"
curl https://api.example.com/data | claude -p "提取所有用户的邮箱地址"
# 与经典工具协作
find src -name "*.py" | xargs -I {} claude -p "检查 {} 中的类型提示是否完整"
git diff HEAD~1 | claude -p "总结这次提交的变更"
# 下游处理
claude -p "列出所有函数名" --output-format json | jq -r '.result' | sort | uniq
claude -p "生成 Express 路由" --output-format text > routes/user.js
claude -p "检查安全漏洞" --output-format json | jq -r '.result' | mail -s "安全报告" security@company.com
```

**批量处理模式**（`--max-turns 3` 控制单文件审查成本）：

```bash
#!/bin/bash
RESULTS_DIR="review-results"; mkdir -p "$RESULTS_DIR"
find src -name "*.ts" | while IFS= read -r file; do
 echo "Reviewing: $file"
 OUTPUT_FILE="$RESULTS_DIR/$(basename "$file").review.md"
 claude -p "Review $file for bugs and best practices. Be concise." \
   --output-format text --max-turns 3 --allowedTools Read > "$OUTPUT_FILE"
 echo "  -> $OUTPUT_FILE"
done
```

### 19.3 GitHub Actions 集成

GitHub Actions 是 Headless 最常见场景。Anthropic 提供**官方 Action**（`anthropics/claude-code-action`），封装安装/认证/权限，只需 API Key + prompt。

**两种模式**：
- **Tag Mode**（主动请求）：PR/Issue 评论 `@claude 帮我审查这段代码` 即响应。
- **Agent Mode**（全自动）：每次 PR 创建自动触发，无需人工干预。

> [!tip] 安装方式
> 终端运行 `/install-github-app` 引导完成（创建 GitHub App/Webhook/权限）。手动则：Settings→Secrets→Actions 添加 `ANTHROPIC_API_KEY`，再建 `.github/workflows/claude.yml`。

**Tag Mode 最简配置**（`if: contains(..., '@claude')` 仅在提及时触发）：

```yaml
name: Claude Code
on:
  issue_comment: { types: [created] }
  pull_request_review_comment: { types: [created] }
jobs:
  claude:
    runs-on: ubuntu-latest
    if: contains(github.event.comment.body, '@claude')
    permissions: { contents: read, pull-requests: write, issues: write }
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-action@v1
        with: { anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }},
                prompt: "审查这个 PR 的所有变更，检查安全漏洞" }
```

**自动 PR 审查**（PR 创建/更新即触发，无需人工）：

```yaml
name: Claude PR Review
on: { pull_request: { types: [opened, synchronize, reopened] } }
concurrency: { group: ${{ github.workflow }}-${{ github.event.pull_request.number }}, cancel-in-progress: true }
jobs:
  review:
    runs-on: ubuntu-latest
    permissions: { contents: read, pull-requests: write }
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }          # 需完整历史算 diff
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - run: npm install -g @anthropic-ai/claude-code
      - name: Get changed files
        id: changed
        run: |
          FILES=$(git diff --name-only origin/${{ github.base_ref }}...HEAD)
          echo "files=$(echo "$FILES" | tr '\n' ' ')" >> $GITHUB_OUTPUT
      - name: Run Claude Review
        env: { ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }} }
        run: |
          claude -p "Review this PR for code quality, bugs, security issues.
          Changed files: ${{ steps.changed.outputs.files }}
          Provide specific feedback with file:line references." \
            --output-format json --max-turns 10 --allowedTools Read,Grep,Glob > review.json
      - name: Post Review Comment
        uses: actions/github-script@v7
        with:
          script: |
            const review = JSON.parse(require('fs').readFileSync('review.json','utf8'));
            await github.rest.issues.createComment({ issue_number: context.issue.number,
              owner: context.repo.owner, repo: context.repo.repo,
              body: `## Claude Code Review\n\n${review.result}` });
```

> [!note] 关键设计
> `fetch-depth: 0` 拉全量历史算 diff；`concurrency` 取消重复运行（快速连推只留最新）；`--allowedTools Read,Grep,Glob` 限制只读、防意外改文件。

**自动修复 Lint 错误**（激进用例，风格类 lint 适用，逻辑类需谨慎——此处不限制 allowedTools 因需读写）：

```yaml
name: Auto Fix Lint Errors
on: { push: { branches: [main, develop] } }
jobs:
  fix:
    runs-on: ubuntu-latest
    permissions: { contents: write }
    steps:
      - uses: actions/checkout@v4
      - run: npm ci; npm install -g @anthropic-ai/claude-code
      - name: Run lint
        id: lint; continue-on-error: true
        run: npm run lint 2>&1 | tee lint-output.txt
      - name: Fix with Claude
        if: steps.lint.outcome == 'failure'
        env: { ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }} }
        run: claude -p "Fix the lint errors in lint-output.txt. Make minimal changes." --max-turns 20
      - run: |
          git config user.name "Claude Bot"; git config user.email "claude@bot.local"
          git add -A; git diff --staged --quiet || git commit -m "fix: auto-fix lint errors"; git push
```

### 19.4 Pre-commit Hook 集成

运行在开发者本机，提交前即时反馈（不需推到远端才知道问题）。

**基本 pre-commit**（`.git/hooks/pre-commit`，只读、`--max-turns 3` 快速完成）：

```bash
#!/bin/bash
STAGED_FILES=$(git diff --cached --name-only --diff-filter=ACM)
[ -z "$STAGED_FILES" ] && exit 0
echo "Running Claude Code review on staged files..."
RESULT=$(claude -p "Quick review these staged files for obvious issues:
$STAGED_FILES
Focus on: syntax errors, security issues, obvious bugs. Reply 'OK' if no issues." \
  --output-format text --max-turns 3 --allowedTools Read,Grep)
if echo "$RESULT" | grep -qi "OK"; then echo "Claude review passed"; exit 0
else echo "Claude found issues:"; echo "$RESULT"; echo "Commit blocked."; exit 1; fi
```

```bash
chmod +x .git/hooks/pre-commit
```

**自动生成 Commit Message**（`.git/hooks/prepare-commit-msg`，遵循 Conventional Commits）：

```bash
#!/bin/bash
[ -n "$2" ] && exit 0                       # 用户已 -m 提供则跳过
DIFF=$(git diff --cached); [ -z "$DIFF" ] && exit 0
MESSAGE=$(claude -p "Generate a concise commit message for these changes:
$DIFF
Format: <type>: <description>. Types: feat,fix,docs,style,refactor,test,chore
Reply with ONLY the commit message." --output-format text --max-turns 1)
TEMP_FILE=$(mktemp); echo "$MESSAGE" > "$TEMP_FILE"; echo "" >> "$TEMP_FILE"
cat "$1" >> "$TEMP_FILE"; mv "$TEMP_FILE" "$1"
```

**pre-commit 框架集成**（`.pre-commit-config.yaml`，统一管理、免手动拷贝）：

```yaml
repos:
  - repo: local
    hooks:
      - id: claude-review
        name: Claude Code Review
        entry: bash -c 'claude -p "Review staged changes for issues" --max-turns 3'
        language: system
        types: [python, javascript, typescript]
        stages: [pre-commit]
```

### 19.5 实战项目：完整 CI/CD 审查系统

把各组件组装成从本地到远程的完整链路：

```text
my-project/
├── .github/workflows/claude-review.yml   # GitHub Action 配置
├── scripts/review.sh                     # 本地审查脚本
├── .git/hooks/pre-commit                 # Pre-commit Hook
└── CLAUDE.md                             # 统一审查规范
```

> [!note] CLAUDE.md 的关键角色
> pre-commit hook 与 GitHub Actions 中的 Claude **都会读取根目录 CLAUDE.md** 了解审查规范——**一份配置统一所有环节标准**。`scripts/review.sh` 含完整错误处理（查 API Key、查安装）及带时间戳的 Markdown 报告保存。

**CLAUDE.md 审查规范示例**：

```markdown
## 审查重点
1. 代码质量：命名规范、DRY、复杂度
2. 安全问题：输入验证、SQL 注入、XSS
3. 性能问题：N+1 查询、内存泄漏
4. 测试覆盖：关键路径必须有测试
## 输出格式：- Critical 必须修复 / Warning 应该修复 / Suggestion 建议
## 禁止操作：- 不修改 .env / 不执行 npm publish / 不修改数据库迁移文件
```

**生产级 GitHub Action**（增加变更计数、结构化 prompt、关键问题检测——标记 Critical 或 Request Changes 即 `exit 1` 阻止合并）：

```bash
# 关键问题检测（Jenkinsfile 同理）
if echo "$RESULT" | grep -qF "**Critical**"; then echo "::warning::Critical issues found"; fi
if echo "$RESULT" | grep -qF "Request Changes"; then echo "::error::requests changes"; exit 1; fi
```

### 19.6 安全与成本控制

> [!warning] 安全责任在配置端
> AI 不会主动判断"操作是否安全"，只会尽力完成任务。最小权限原则：**只读审查只需 Read/Grep/Glob；不需要任意命令就明确禁用 Bash；简单任务限制 `--max-turns` 防无限循环**。

```bash
claude -p "分析代码" --allowedTools Read,Grep,Glob     # 只读
claude -p "任务" --disallowedTools Bash                # 禁用危险工具
claude -p "快速任务" --max-turns 3                      # 限制轮次
```

- **API Key 永不硬编码**——用平台 Secrets（`${{ secrets.ANTHROPIC_API_KEY }}`），泄露=他人耗你额度。
- **渐进式采纳**：① 从只读审查开始 ② 修改需人工审批 ③ 限制核心业务逻辑 ④ 记录审计日志。
- **最大风险不是"做错事"而是"看似做对却引入微妙问题"**（如自动优化缓存逻辑、误删过期清除判断，测试通过但线上悄悄变脏）。

```yaml
# 成本/频率控制：只在 opened 触发、仅 src 变更、限制并发
on: { pull_request: { types: [opened], paths: ['src/**'] } }
concurrency: { group: claude-${{ github.event.pull_request.number }}, cancel-in-progress: true }
```

### 19.7 其他 CI 平台集成

Headless 本质是命令行调用——任何能跑 `npm install` + `claude -p` 的平台都行。

- **GitLab CI**（`.gitlab-ci.yml`，变量用 `$VARIABLE_NAME` 而非 `${{ }}`）：`claude-review: image: node:20; script: [npm install -g @anthropic-ai/claude-code, "claude -p 'Review changes' --output-format text"]; variables: { ANTHROPIC_API_KEY: $ANTHROPIC_API_KEY }; only: [merge_requests]`
- **CircleCI**（`.circleci/config.yml`，jobs→steps 结构）
- **Jenkins**（Groovy DSL Pipeline，用 `credentials('anthropic-api-key')`）

### 19.8 本讲小结 & 读者精华

> [!note] 一句话
> `-p` 让 Claude 从"需人坐终端"进化为 7×24 自动工作。三种输出格式各有所用；Unix 管道让 Claude 成工具链一环；GitHub Actions（官方 Action + Tag/Agent 模式）实现 PR 自动审查与 Lint 自动修；Pre-commit 本地即时反馈；安全靠最小权限+Secrets+渐进采纳。

> [!tip] 评论区要点（james：各讲都有 code review，用哪个？）
> 技术可组合甚至全用。完整画面：**交互式**→ Command `/review` 入口 → Skill 加载方法论 → SubAgent 只读审查；**写代码时**→ PostToolUse Hook 即时 lint+format → Stop Hook 跑测试门控；**PR 提交后**→ GitHub Actions Headless `claude -p "review this PR"` + MCP 调 SonarQube。各层各管时间窗口。

> [!question] 自测
> 1. `-p` 标志改变什么运行模型？Headless 适用判断标准？图片如何传入？
> 2. 三种输出格式（text/json/stream-json）适用场景？Unix 管道如何组合？批量处理为何 `--max-turns 3`？
> 3. GitHub Actions 官方 Action 的 Tag/Agent 模式区别？自动 PR 审查的 fetch-depth/concurrency/allowedTools 作用？
> 4. Pre-commit Hook 基本写法？自动生成 commit message 如何跳过用户已 -m？pre-commit 框架配置？
> 5. 完整 CI/CD 系统目录结构？CLAUDE.md 如何统一标准？生产级 workflow 如何阻止合并？
> 6. 安全最小权限三手段？API Key 如何管理？为何"看似做对却引入微妙问题"最危险？GitLab/CircleCI/Jenkins 集成要点？

---

## 20 有章可循：Rules 规则系统深度剖析

> [!abstract] 本讲主线
> 厘清两类"规则"的本质区别：**指令规则**（[[CLAUDE.md]] / `.claude/rules/`，注入 System Prompt 的**认知约束**=员工手册）与**权限规则**（settings.json permissions，客户端**硬拦截**的**行为约束**=门禁系统）。讲清 rules 的**两种加载模式**（全局/条件 paths）、**拆分时机**（200/500 行阈值）、权限规则**评估逻辑与配置层级**、**纵深防御四层拦截**，并用支付服务案例串联两种规则协同。

> [!tip] 释题与定位
> "有章可循"= 指令规则像员工手册（可遵守可偷懒），权限规则像门禁（没卡进不去）。两者协同才构成完整行为约束。注意：rules 目录里**不能**禁止命令（那是权限规则），settings.json 里**不能**写编码规范（那是指令规则）。

### 20.1 两种规则，两个世界

> [!note] 本质区分
> | | 指令规则 | 权限规则 |
> |---|---|---|
> | 载体 | CLAUDE.md、`.claude/rules/*.md` | settings.json `permissions` |
> | 性质 | **认知约束**（软） | **行为约束**（硬） |
> | 生效 | 注入 System Prompt，Claude"看到"并尽量遵守 | 客户端在工具调用前拦截，Claude 根本看不到 |
> | 比喻 | 员工手册："提交前必须跑测试" | 门禁系统：没卡进不了机房 |

**指令规则**告诉 Claude"该怎么做"；**权限规则**告诉 Claude"被允许做什么"。前者是 Claude 的认知，后者是系统的强制。

### 20.2 指令规则：.claude/rules/ 完全指南

**它是什么**：`rules/` 下每个 `.md` 本质是一段注入 System Prompt 的文本，与 CLAUDE.md 无本质区别——都是每轮 API 调用 Claude"看到"的指令。唯一结构化优势是可按主题拆分多文件 + **支持条件加载**。

**两种加载模式**（最多人搞错）：

- **模式一：全局加载**（无 `paths` 字段）——会话启动即注入，行为同写在 CLAUDE.md，好处仅文件组织清晰。
- **模式二：条件加载**（有 `paths` 字段）——启动时**不加载**，仅当 Claude 读取/编辑匹配 `paths` 的文件时才注入。

> [!warning] paths 控制"何时加载"不是"何时生效"
> 一旦加载**不会卸载**。先编辑测试文件→testing.md 加载；再改 CSS→testing.md 仍在上下文。**优化的是"首次加载时机"，不是"运行时生效范围"**。

```yaml
---
paths:
  - "src/**/*.test.ts"
  - "tests/**/*.ts"
---
# 测试规范：*.test.ts 命名；Arrange-Act-Assert 结构
```

```markdown
# security.md —— 无 YAML 头部 → 全局生效
## 安全规范
- 不在代码中硬编码密码或 API Key
- 所有用户输入必须 sanitize
- SQL 查询使用参数化
```

**何时从 CLAUDE.md 拆到 rules**（按长度决策）：

```text
CLAUDE.md 总长度
├─ < 200 行    → 不用拆，一把梭（简单就是好）
├─ 200-500 行  → 考虑拆：有"只和特定文件相关"的内容→拆+paths；纯组织→拆不加paths
└─ > 500 行     → 必须拆（太长稀释重要信息权重）
最佳规模：3-5 个 rules 文件
```

### 20.3 实战：全栈项目 rules 拆分

React + Express + PostgreSQL 项目，CLAUDE.md 膨胀到 600 行。拆分后 CLAUDE.md 精简到 80 行以内，规范一条没少、只是按需加载：

```text
CLAUDE.md（80 行：项目概述/命令/核心约定）
├─ rules/frontend.md   (paths: src/components/**, src/pages/**, src/hooks/**)
├─ rules/backend.md    (paths: server/**, src/api/**, prisma/**)
├─ rules/testing.md    (paths: **/*.test.ts, **/*.test.tsx, **/*.spec.ts)
└─ rules/security.md   (无 paths，全局生效)
```

> [!note] 精准加载
> 改前端组件→看到 CLAUDE.md + frontend.md + security.md；写测试→看到 CLAUDE.md + testing.md + security.md。改 CSS 时不会加载 50 行测试规范，节省上下文。

### 20.4 权限规则：行为管控硬约束

写在 `.claude/settings.json` 或 `settings.local.json`，由客户端在工具调用前硬拦截。Claude 只知道某操作被允许/拒绝，**没有"选择"的余地**。

**评估逻辑**：`deny → ask → allow`，第一个匹配胜出，**deny 永远优先**（即使 allow 写了 `Bash(rm -rf *)`，deny 也有这条则 deny 赢）。

**覆盖的工具范围**：

```text
Bash(command pattern)      → Shell 命令执行
Read/Edit/Write(file pat)  → 文件读/编辑/创建
WebFetch(domain:pattern)   → 网页抓取域名
WebSearch                  → 是否允许网络搜索
mcp__server__tool          → MCP 工具
Skill(skill-name)          → Skill 调用
Task(agent-name)           → 子代理调用
```

**配置层级**（高优先级覆盖低，四层）：Managed（组织）→ Project → User → Local。**关键规则：高层级 deny 不可被低层级覆盖**（组织禁 `Bash(curl *)`，项目/个人无法解除——企业安全管控基石）。

**权限规则渗透进各扩展机制**（纵深防御）：

- [[Skills]] 的 `allowed-tools`——触发时只能白名单工具
- **SubAgents** 的 `tools`——工具集更严格，且**拿不到主对话的 CLAUDE.md**（两层独立限制：工具裁剪 + 上下文隔离）
- [[Hooks]] 的 PreToolUse 动态拦截——最灵活，可按动态条件放行

```json
{ "permissions": {
  "allow": ["Bash(npm run *)", "Bash(git status)", "Bash(git diff *)", "Read"],
  "deny":  ["Bash(rm -rf *)", "Bash(curl *)", "Edit(.env)"] } }
```

### 20.5 两种规则协同：支付服务完整案例

支付项目需编码规范（指令）也需安全管控（权限）。

**指令规则**：

```markdown
# CLAUDE.md（~60 行）
Node.js + TypeScript + Stripe API。
- 所有金额用 cents（整数），不用浮点数
- 日志必须含 requestId
- 不在日志打印卡号/CVV
```

```yaml
---
paths: [ "src/payments/**", "src/webhooks/**" ]
---
# Stripe 集成规范
## Webhook：始终验签(constructEvent)；幂等(event.id去重)；先返200再异步
## 错误：CardError→友好消息；RateLimit→指数退避；其他→日志+告警
```

**权限规则**（`.claude/settings.json` 团队共享）：

```json
{ "permissions": {
  "allow": ["Bash(pnpm *)", "Bash(git status)", "Bash(git diff *)", "Bash(git log *)", "Read", "Glob", "Grep"],
  "deny":  ["Bash(curl *)", "Bash(wget *)", "Read(./.env)", "Read(./.env.*)",
            "Edit(./.env)", "Edit(./.env.*)", "Bash(rm -rf *)", "Bash(* --force)", "Bash(stripe *)"] } }
```

> [!note] 设计意图
> 禁止 curl/wget（防 Claude 自调外部/Stripe API）；禁止读写 .env（保护 Secret Key）；禁止 `stripe *`（防 CLI 直连生产）；禁止 rm -rf / --force（防破坏）。**即使 Claude 遗忘指令规则"不打印卡号"，权限规则也确保它读不到 .env 的 Key——纵深防御不依赖单一层面**。

### 20.6 架构定位与最佳实践

> [!note] 四层拦截（逐级递进的纵深防御）
> 工具调用请求 → ① settings.json **deny**（命中直接拦截，不可绕过）→ ② Hooks **PreToolUse**（脚本返回非零则拦截，可自定义）→ ③ Skill/Agent **allowed-tools**（不在白名单拦截）→ ④ settings.json **allow** / 用户审批（白名单自动放行，否则弹窗）→ 执行。

**Rules 是横切关注点**（像日志 Logging 贯穿所有模块），渗透在 Memory/Tools/Skills/SubAgents/Hooks 每一讲。指令层（CLAUDE.md/rules）+ 能力层（Skill allowed-tools/Agent tools）+ 管控层（settings/Hooks/CLI）。

**权限安全基线模板**（按项目调整：Python 把 pnpm 换 pip/uv）：

```json
{ "permissions": {
  "allow": ["Read","Glob","Grep","Bash(npm run *)","Bash(pnpm *)","Bash(git status)",
            "Bash(git diff *)","Bash(git log *)","Bash(node *)","Bash(npx *)"],
  "deny":  ["Bash(rm -rf *)","Bash(* --force)","Bash(curl *)","Bash(wget *)",
            "Read(./.env)","Read(./.env.*)","Edit(./.env)","Edit(./.env.*)",
            "Read(~/.ssh/*)","Read(~/.aws/*)"] } }
```

> [!warning] 常见错误清单
> 1. **在 rules 写权限控制**：`禁止 rm -rf` 是软约束（可能忘）；应写 settings.json deny 硬拦截。
> 2. **在 settings.json 写编码规范**：它只控 allow/deny，无法传"用 TS 写代码"的知识。
> 3. **rules 互相矛盾**：coding.md 说 2 空格、frontend.md 说 4 空格 → 行为不可预测。全局规范放 coding.md，领域只写特有。
> 4. **paths 太宽/太窄**：`**/*` 等于没写；具体到单文件基本不触发；`src/components/**` 合理。
> 5. **以为子代理继承 rules**：子代理看不到主对话记忆文件；关键规范写进子代理 body 或经 Skills 注入。

### 20.7 本讲小结 & 读者精华

> [!note] 一句话
> 两种规则两个世界：指令规则（CLAUDE.md/rules，认知软约束，注入 System Prompt）vs 权限规则（settings.json，行为硬约束，客户端拦截）。rules 两种加载（全局/条件 paths，加载后不卸载）；CLAUDE.md >200 考虑拆、>500 必须拆、3-5 文件最佳。权限规则四层纵深防御，高层 deny 不可被低层覆盖。Rules 是横切关注点——指令让做对，权限让做不了错。

> [!tip] 评论区要点
> - **bypassPermissions 不绕过 deny**（自由问）：`bypassPermissions` 只跳过"询问确认"交互，deny 硬拦截仍生效——该设计必须保留。
> - **Rules vs Skills（zhangwq，Cursor 用户）**：Cursor rule 时间线上早于/类似 Skill。但两者解决不同层——Rules 是"特定条件下始终生效的底线规范"，Skills 是"按需自动激活的专项能力"；区别不在强弱，在加载时机与生效范围。
> - **子代理拿不到 CLAUDE.md**（极先生）：工具本身不需要读 CLAUDE.md；真实含义是子代理整体受两层限制——工具集裁剪（tools 字段）+ 上下文隔离（拿不到主对话 CLAUDE.md），两件事并列非因果。
> - **Glob 是否需要授权**（段嗣国）：文档中 `Glob` 实无需授权，示例 `"allow":["Glob"]` 仅为显式声明；搜索类工具默认免授权。

> [!question] 自测
> 1. 指令规则与权限规则的本质区别？各自载体与比喻？为何 rules 不能写权限、settings 不能写规范？
> 2. rules 两种加载模式？paths 控制"加载"还是"生效"？200/500 行阈值与最佳文件数？
> 3. 权限评估逻辑顺序？覆盖哪些工具？四个配置层级？高层 deny 为何不可被覆盖？
> 4. 权限规则如何渗透 Skills/SubAgents/Hooks？子代理为何拿不到主对话 CLAUDE.md？
> 5. 支付服务案例中指令+权限如何协同？四层拦截逐级是什么？
> 6. 常见错误五条？bypassPermissions 与 deny 关系？Rules 为何是横切关注点？

---

## 21 登堂入室：通过 Agent SDK 掌控 Claude Code

> [!abstract] 本讲主线
> 从"使用者"蜕变为"构建者"。**Agent SDK** 把 [[Claude Code]] 全部能力封装成可编程接口（Python/TypeScript）。核心是**两种方式**：`query()`（一行调用，无状态）与 `ClaudeSDKClient`（完整控制，有状态）；核心配置类 `ClaudeAgentOptions`（model/allowed_tools/permission_mode/max_turns）；**五种消息类型**处理异步流；**会话管理**（多轮 + session_id 恢复）；实战代码分析 Agent 与**成本监控**。

> [!tip] 释题与递进
> CLI=手动拧螺丝，Headless=自动化脚本，SDK=可编程集成（电动螺丝机）。每一步降低人工干预、提升集成灵活。从配置驱动到代码驱动，是从"使用 AI 工具"到"构建 AI 应用"的关键跨越。

### 21.1 从配置驱动到代码驱动

> [!note] Agent SDK 是什么
> 不是新模型 API，而是对 Claude Code **Agent 系统的完整封装**——你调用的不是文本生成接口，而是一个完整 Agent 循环（Claude 自主决定用哪些工具/读哪些文件/跑哪些命令）。三种方式递进：**CLI（手动）→ Headless（自动化脚本）→ SDK（可编程集成）**。Python 需 3.10+（大量 async/await、match/case）；TypeScript 兼容 Node.js 18+，两种语言 API 一致。

### 21.2 安装与环境配置

```bash
# Python（要求 3.10+）
pip install claude-agent-sdk
# TypeScript
npm install @anthropic-ai/claude-agent-sdk
```

API Key 配置（最常用环境变量；多租户 SaaS 可在代码中动态切换 Key；CI/CD 用 Secrets）：

```bash
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

```python
import os
os.environ["ANTHROPIC_API_KEY"] = "sk-ant-api03-..."   # 动态切换场景
```

### 21.3 两种使用方式

类比为 `requests.get()`（无状态一次性）与 `requests.Session()`（有状态会话管理）。

**`query()`——简洁高效**（轻量级，一行调用，自动处理工具循环，适合单次简单任务）：

```python
from claude_agent_sdk import query
import asyncio
async def main():
    async for message in query("解释什么是递归"):
        if message.type == "text":
            print(message.text)
asyncio.run(main())
```

**`ClaudeSDKClient`——完整控制**（显式创建/配置/管理连接生命周期，生产环境明确知道 Agent 能做什么、何时停；隐式默认值在生产是 Bug 温床）：

```python
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions
import asyncio
async def main():
    options = ClaudeAgentOptions(
        allowed_tools=["Read", "Grep", "Glob"],
        max_turns=10,
        permission_mode="plan"   # 只读模式
    )
    async with ClaudeSDKClient(options=options) as client:
        await client.query("分析 src/ 目录的代码结构")
        async for message in client.receive_response():
            if message.type == "text":
                print(message.text)
            elif message.type == "tool_use":
                print(f"Using tool: {message.tool_name}")
asyncio.run(main())
```

> [!note] 选择经验法则
> 终端一行命令能完成的→`query()`；代码里要做任何"配置"或"控制"→`ClaudeSDKClient`。常见路径：先用 query() 验证，成型后迁移到 Client（消息格式完全兼容，迁移成本低）。

### 21.4 ClaudeAgentOptions 配置详解

控制 Agent 行为的"说明书"。最常用四个：`allowed_tools` / `permission_mode` / `max_turns` / `model`。

**权限模式**（安全与自动化的权衡——问自己"最坏结果是什么"）：

```python
# 代码审查：只读，plan + 只读工具
options = ClaudeAgentOptions(permission_mode="plan", allowed_tools=["Read","Grep","Glob"])
# 自动修复：接受编辑，acceptEdits + Read/Write/Edit
options = ClaudeAgentOptions(permission_mode="acceptEdits", allowed_tools=["Read","Write","Edit"])
```

**工具控制**（白名单"只允许这些" vs 黑名单"除了都允许"，安全场景推荐白名单）：

```python
# 只允许读取
ClaudeAgentOptions(allowed_tools=["Read","Grep","Glob"])
# 禁用危险工具
ClaudeAgentOptions(disallowed_tools=["Bash","Write"])
# 限制 Bash 只跑特定前缀（比完全禁用更灵活）
ClaudeAgentOptions(allowed_tools=["Bash(git:*)","Bash(npm:*)"])
```

**完整配置项**：

```python
from claude_agent_sdk import ClaudeAgentOptions
options = ClaudeAgentOptions(
    model="sonnet",                       # sonnet | opus | haiku
    allowed_tools=["Read","Write","Bash","Grep","Glob"],
    disallowed_tools=["Task"],
    permission_mode="default",             # default | acceptEdits | plan | bypassPermissions
    max_turns=20,
    cwd="/path/to/project",
    output_format="stream-json",           # text | json | stream-json
    continue_conversation=True,
    resume="session-id",
    system_prompt="You are a helpful coding assistant.",
    mcp_servers={"my-server": {...}},
    hooks={"PreToolUse": [...], "PostToolUse": [...]}
)
```

### 21.5 消息类型与响应处理

Agent 是异步流，产生**五种消息类型**，需按类型分别处理：

| 类型 | 含义 |
|---|---|
| `text` | Claude 生成的文本内容（分析结论/解释） |
| `tool_use` | 正在调用某工具（含 tool_name / tool_input） |
| `tool_result` | 工具执行返回结果 |
| `error` | 执行过程出错 |
| `result` | 最终汇总，含耗时/成本/Token 元数据 |

```python
async for message in client.receive_response():
    match message.type:
        case "text":      print(message.text)
        case "tool_use":  print(f"Tool: {message.tool_name}  Input: {message.tool_input}")
        case "tool_result": print(f"Result: {message.result}")
        case "error":     print(f"Error: {message.error}")
        case "result":    print(f"Final: {message.result}  Cost: ${message.total_cost_usd}")
```

> [!note] result 是"成绩单"
> `result` 消息含 `session_id`/`num_turns`/`duration_ms`/`total_cost_usd`/`usage`——生产环境成本监控与性能优化的基础。

**最佳实践：结构化收集**（调用方可从 `output` 取文本、`tools_used` 取审计、`metadata` 取成本监控）：

```python
async def run_agent(prompt: str) -> dict:
    result = {"output": [], "tools_used": [], "metadata": {}}
    async with ClaudeSDKClient(options) as client:
        await client.query(prompt)
        async for msg in client.receive_response():
            if msg.type == "text": result["output"].append(msg.text)
            elif msg.type == "tool_use":
                result["tools_used"].append({"tool": msg.tool_name, "input": msg.tool_input})
            elif msg.type == "result":
                result["metadata"] = {"session_id": msg.session_id, "duration_ms": msg.duration_ms,
                                     "cost_usd": msg.total_cost_usd, "turns": msg.num_turns}
            elif msg.type == "error": result["error"] = msg.error
    return result
```

### 21.6 会话管理

跨调用保持上下文（如先分析结构再生成文档，不用重传全部上下文）；跨程序运行用 `session_id` + `resume` 恢复。

```python
# 同一 Client 实例内多轮对话（Agent 记得之前读过/做过什么）
async with ClaudeSDKClient() as client:
    await client.query("创建一个 Python 项目结构")
    session_id = client.session_id          # 获取会话 ID
    await client.query("在项目中添加 requirements.txt")  # 基于之前上下文继续

# 跨运行恢复
options = ClaudeAgentOptions(resume="abc123")
```

> [!note] 生产持久化
> 开发/小项目可存本地 JSON（按名称存取多会话）；生产应存 Redis/DB 并设过期时间——长期不活跃会话若不清理会累积大量上下文、Token 暴涨。

### 21.7 实战：代码分析 Agent

综合所有知识点——只读分析场景用 `plan` 模式 + Read/Grep/Glob 三只读工具，即使 Prompt 被注入"删除所有文件"也无能力执行。完整代码（`code_analyzer.py`）分三函数：`analyze_codebase()`（调用+收集）、`format_report()`（格式化）、`main()`（CLI 参数+文件输出）。运行输出含 STATISTICS（耗时/成本/轮次/Token），用于生产成本预估。

```python
async def analyze_codebase(directory: str) -> dict:
    options = ClaudeAgentOptions(
        allowed_tools=["Read", "Grep", "Glob"],   # 只允许读取，确保安全
        permission_mode="plan",                    # 只读模式
        max_turns=25,
        cwd=directory,
        model="sonnet"                             # 平衡性能与成本
    )
    # ... prompt 含 项目结构/代码质量/潜在问题/改进建议 四部分 + Markdown 输出格式
    # 收集 text/tool_use/result/error 到 result 字典
```

TypeScript 版本有 Python 没有的**类型安全**优势——`AnalysisResult` 接口明确返回值结构，漏字段/类型不匹配编译器提前报错，大型项目价值大。

### 21.8 错误处理与成本监控

> [!warning] 两类错误都要处理
> - **SDK 层错误**（API Key 无效、网络超时）→ 抛 `ClaudeAgentError` 异常。
> - **Agent 执行层错误**（工具调用失败、权限拒绝）→ 经消息流 `error` 类型返回。

```python
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentError
async def safe_query(prompt: str):
    try:
        async with ClaudeSDKClient() as client:
            await client.query(prompt)
            async for msg in client.receive_response():
                if msg.type == "error": print(f"Agent error: {msg.error}"); return None
                elif msg.type == "text": print(msg.text)
                elif msg.type == "result": return msg.result
    except ClaudeAgentError as e:  print(f"SDK error: {e}"); return None
    except Exception as e:        print(f"Unexpected: {e}"); return None
```

**成本监控**：失控的 Agent 循环几分钟可烧数十美元。每次调用后查成本、超阈值告警。

```python
async def monitored_query(prompt: str, cost_limit: float = 0.10):
    async with ClaudeSDKClient() as client:
        await client.query(prompt)
        async for msg in client.receive_response():
            if msg.type == "result":
                cost = msg.total_cost_usd
                logger.info(f"Completed in {msg.duration_ms}ms, cost: ${cost}")
                if cost > cost_limit:
                    logger.warning(f"Cost exceeded: ${cost} > ${cost_limit}")
                return msg
```

> [!note] 成本控制三手段（可组合）
> ① 限制轮次（`max_turns`）② 用更便宜模型（`model="haiku"`）③ 限制工具（如只用 Read/Glob 不用 Grep 减少读文件数）。生产监控四指标：成本/耗时/轮次/错误率。

### 21.9 本讲小结 & 读者精华

> [!note] 一句话
> Agent SDK 把 Claude Code 能力封装为可编程接口。两种用法：`query()` 一行调用（80% 轻量场景）、`ClaudeSDKClient` 完整控制（20% 生产级）。`ClaudeAgentOptions` 控模型/工具/权限/轮次；五种消息类型按 type 处理，`result` 含成本元数据；会话管理保上下文+resume 恢复；成本监控三手段。设计哲学：**渐进式复杂度**——先 query() 后升级。

> [!tip] 评论区要点
> - **SDK 的 Skills 走文件系统**（追风少年）：非配置字段——`allowed_tools` 含 `"Skill"` + `setting_sources=["user","project"]` 从 `.claude/skills/` 自动发现调用。
> - **国内模型**（程序员小奎）：原生不支持，但可用 LiteLLM Proxy 让 Claude Agent SDK 接任意 LLM Provider。
> - **多租户消息串扰**（hi-shaokai）：同进程服务多租户需谨慎，长不活跃会话要清理；生产多租户参考资料较少，需自行设计隔离。
> - **Jxin 实战**：SDK 做触发/监控/权限约束、插件做内部约束，一个项目空间可变成写作 Agent（草稿→生成→迭代→PPT/发布）；多会话通宵干活，但同项目多会话理论无交集也可能互删——好处远大于弊端。

> [!question] 自测
> 1. CLI→Headless→SDK 递进关系？Agent SDK 是什么（不是新模型 API）？Python/TS 版本要求？
> 2. `query()` 与 `ClaudeSDKClient` 区别？选择经验法则？消息格式是否兼容迁移？
> 3. ClaudeAgentOptions 最常用四配置？权限模式四种？白名单 vs 黑名单？`Bash(git:*)` 语法？
> 4. 五种消息类型各是什么？`result` 含哪些元数据？结构化收集三字段（output/tools_used/metadata）？
> 5. 会话管理如何保持上下文？resume + session_id 如何恢复？生产为何存 Redis 设过期？
> 6. 两类错误（SDK 层/Agent 层）如何处理？成本控制三手段？监控四指标？SDK 的 Skills 如何启用？

---

## 22 得心应手：Agent SDK 高级应用

> [!abstract] 本讲主线
> 从自定义工具→Hooks→四层权限→流式会话，最终组装**生产级自动化测试修复 Agent**。核心：**`@tool` 装饰器**定义领域工具 + `create_sdk_mcp_server` 承载 + `mcp_servers` 注入（命名 `mcp__{server}__{tool}`）；**PreToolUse 可拦截/改输入**、**PostToolUse 后处理**、**canUseTool** 运行时权限回调；**四道防线**（权限模式/白黑名单/canUseTool/Hooks）；流式会话支持多轮/中断/**动态切换权限**；生产实践（成本/重试/超时/审计）。

> [!tip] 释题与定位
> "得心应手"= 掌握自定义工具、Hooks、权限分层、流式会话后，构建生产级 Agent 如行云流水。注意：SDK 自定义工具本质是**运行在应用进程内的 MCP 服务器**——无独立进程/IPC 开销，延迟极低、可共享内存与连接池。

### 22.1 自定义工具：扩展 Agent 能力边界

内置工具（文件/命令/搜索）之外，你需要领域特定能力（查库/调内部 API/发通知）。自定义工具 = 运行在你进程内的 MCP Server，经统一 `tool_use` 请求 → MCP Server 路由 → 工具函数执行 → 回传，标准命名 + 中间层路由实现解耦、可扩展、可治理（像插 USB 设备动态接入）。

**`@tool` 装饰器**（最简定义，返回值必须是含 `content` 列表的字典——MCP 标准格式）：

```python
from claude_agent_sdk import tool
@tool(name="get_weather", description="Get current weather for a city",
      parameters={"city": str, "units": str})
async def get_weather(args):
    city = args["city"]; units = args.get("units", "celsius")
    weather = await fetch_weather_api(city, units)
    return {"content": [{"type": "text", "text": f"Weather in {city}: {weather}"}]}
```

> [!note] description 是给 AI 的"使用指南"
> 不是给人看的注释——写得清晰准确，Agent 才能在正确时机调用正确工具。`@tool` 简写 `tool("greet", "Greet a user", {"name": str})`，参数简单时直接位置传参。

**用 `create_sdk_mcp_server` 承载多个工具**：

```python
from claude_agent_sdk import tool, create_sdk_mcp_server
@tool("greet", "Greet a user by name", {"name": str})
async def greet_user(args):
    return {"content": [{"type": "text", "text": f"Hello, {args['name']}!"}]}
@tool("calculate", "Perform a calculation", {"expression": str})
async def calculate(args):
    try: result = eval(args["expression"])  # 生产用安全表达式解析器
    except Exception as e: return {"content": [{"type":"text","text":f"Error: {e}"}], "isError": True}
    return {"content": [{"type": "text", "text": f"Result: {result}"}]}
server = create_sdk_mcp_server(name="my-tools", version="1.0.0", tools=[greet_user, calculate])
```

**注入并使用**（工具名格式 `mcp__{服务器名}__{工具名}`，双下划线防冲突）：

```python
options = ClaudeAgentOptions(
    mcp_servers={"tools": server},
    allowed_tools=["mcp__tools__greet", "mcp__tools__calculate"])
# Agent 收到提示会自动编排：先 greet Alice 再 calculate 2+3*4
```

**Pydantic 参数验证**（复杂参数用 `Field`，自动生成 JSON Schema 提高准确性，`ge`/`le` 约束范围）：

```python
from pydantic import BaseModel, Field
class DatabaseQueryParams(BaseModel):
    table: str = Field(..., description="Table name")
    columns: list[str] = Field(default=["*"], description="Columns to select")
    where: str | None = Field(default=None, description="WHERE clause")
    limit: int = Field(default=100, ge=1, le=1000, description="Max rows")
@tool(name="query_database", description="Execute a SELECT query", parameters=DatabaseQueryParams)
async def query_database(args: DatabaseQueryParams): ...
```

> [!warning] 工具当"受控权限边界"而非"能力接口"
> 危险版 `@tool("run_sql")` 直接执行任意 SQL = 给不完全可信系统数据库 root 权限（注入风险）；安全版 `@tool("query_users")` 限表、参数化查询、类型约束——把"无限能力"收敛为"可控动作"。**模型可自由推理，工具必须严格受限**。

### 22.2 Agent SDK Hooks 系统

如果说自定义工具扩展"能做什么"，Hooks 控制"怎么做"——系统层面强制，而非建议遵守。

**PreToolUse（最常用，执行前拦截）**：可做三件事——允许/拒绝/修改输入。

```python
from claude_agent_sdk import ClaudeAgentOptions, HookMatcher
async def check_bash_command(input_data, tool_use_id, context):
    if input_data["tool_name"] == "Bash":
        command = input_data["tool_input"].get("command", "")
        for p in ["rm -rf", "sudo", "chmod 777", "> /dev/"]:   # 危险模式拒绝
            if p in command:
                return {"hookSpecificOutput": {"hookEventName": "PreToolUse",
                         "permissionDecision": "deny", "permissionDecisionReason": f"Blocked {p}"}}
        allowed = ["npm","python","git","pytest","ls","cat"]
        if not any(command.strip().startswith(p) for p in allowed):  # 不在白名单 ask
            return {"hookSpecificOutput": {"hookEventName": "PreToolUse",
                     "permissionDecision": "ask", "permissionDecisionReason": f"Approval: {command}"}}
    return {}   # 允许
options = ClaudeAgentOptions(hooks={"PreToolUse": [HookMatcher(matcher="Bash", hooks=[check_bash_command])]})
```

**PreToolUse 修改输入**（v2.0.10+，`updatedInput` 字段，Agent 无感知。典型：相对路径→绝对路径）：

```python
async def normalize_file_paths(input_data, tool_use_id, context):
    if input_data["tool_name"] in ["Read","Write","Edit"]:
        fp = input_data["tool_input"].get("file_path","")
        if not fp.startswith("/"):
            import os
            return {"hookSpecificOutput": {"hookEventName":"PreToolUse","permissionDecision":"allow",
                     "updatedInput": {**input_data["tool_input"], "file_path": os.path.abspath(fp)}}}
    return {}
```

**PostToolUse（执行后处理，无法改变已发生调用）**：日志/格式化/后处理。自动格式化特别实用——Agent 生成代码逻辑对但风格不符规范，`black`/`prettier` 自动跑。

```python
async def auto_format_code(input_data, tool_use_id, context):
    if input_data["tool_name"] in ["Write","Edit"]:
        fp = input_data["tool_input"].get("file_path","")
        if fp.endswith(".py"): subprocess.run(["black", fp], capture_output=True)
        elif fp.endswith((".ts",".js")): subprocess.run(["prettier","--write",fp], capture_output=True)
    return {}
```

**canUseTool 回调（仅回答"是否允许"）**：比 Hooks 简单，适合纯权限判断。保护敏感文件/禁网络命令：

```python
async def can_use_tool(tool_name: str, tool_input: dict) -> dict:
    if tool_name in ["Write","Edit","Read"]:
        fp = tool_input.get("file_path","")
        for p in PROTECTED_FILES:
            if p in fp: return {"allowed": False, "reason": f"Access to {p} not allowed"}
    if tool_name == "Bash":
        for cmd in ["curl","wget","nc","ssh"]:
            if cmd in tool_input.get("command",""): return {"allowed": False, "reason": f"{cmd} not allowed"}
    return {"allowed": True}
```

> [!note] Hooks vs canUseTool
> 只需权限检查用 `canUseTool`；需改输入/记录日志/后处理用 Hooks。实际常配合：canUseTool 做快速判断，Hooks 做复杂拦截与审计。

### 22.3 权限管理：四道防线

| 防线 | 机制 | 粒度 |
|---|---|---|
| ① 权限模式 | `permission_mode`（default/acceptEdits/plan/bypassPermissions） | 全局基调 |
| ② 工具白黑名单 | `allowed_tools`/`disallowed_tools`（含 `Bash(pytest:*)` 细粒度命令过滤） | 工具级 |
| ③ 运行时检查 | `canUseTool` 回调 | 动态 |
| ④ Hooks | PreToolUse/PostToolUse 最细粒度控制+审计 | 最细 |

```python
options = ClaudeAgentOptions(
    permission_mode="acceptEdits",                          # ① 基调
    allowed_tools=["Read","Write","Edit","Bash","Grep","Glob"],
    disallowed_tools=["WebSearch"],                         # ② 禁网络
    can_use_tool=can_use_tool,                               # ③ 运行时
    hooks={"PreToolUse": [HookMatcher(matcher="Bash", hooks=[check_bash_command]),
                          HookMatcher(matcher="*", hooks=[log_all_tools])],
           "PostToolUse": [HookMatcher(matcher="Write", hooks=[auto_format])]})  # ④
```

### 22.4 流式会话：生产首选

单次 query 适合简单场景；生产需多轮对话/中途干预/动态参数——流式会话（Streaming Session）是首选。同一 `async with` 块内多次 query 共享上下文，Agent 第二轮能引用第一轮列出的文件、第三轮基于第二轮分析修复。

**处理权限请求**（混合策略：测试命令自动批准，其他问用户）：

```python
async def handle_permission_request(request):
    tool_name = request.get("tool_name"); tool_input = request.get("tool_input")
    if tool_name == "Bash":
        cmd = tool_input.get("command","")
        if cmd.startswith("npm test") or cmd.startswith("pytest"): return {"approved": True}
    return {"approved": input("Approve? (y/n): ").lower() == "y"}
# 流式中遇 permission_request 事件 → respond_to_permission(msg.id, decision)
```

**中断**（`client.interrupt()` 停止当前操作但保留会话上下文，可发新 query）、**动态切换设置**（两阶段工作流：先 `planMode` 分析制定计划 → 用户确认 → `acceptEdits` 执行修复）：

```python
async with ClaudeSDKClient(options=options) as client:
    await client.update_options(permission_mode="planMode")
    await client.query("分析代码并制定修复计划")
    # ... 用户确认 ...
    await client.update_options(permission_mode="acceptEdits")
    await client.query("执行刚才的修复计划")
```

### 22.5 实战：自动化测试修复 Agent

组合自定义工具 + Hooks + 流式会话 + 动态权限切换，实现"先分析后修复"两阶段。

**自定义工具 `run_tests`**（跑 pytest + 解析 JSON 报告，提取失败测试名/错误信息）：

```python
@tool(name="run_tests", description="Run the test suite and return results",
      parameters={"test_path": str, "verbose": bool})
async def run_tests(args):
    cmd = ["pytest", args.get("test_path","tests/"), "--tb=short","-q","--json-report",
           "--json-report-file=test-results.json"]
    try:
        result = subprocess.run(cmd, capture_output=True, text=True, timeout=300)
        report = json.load(open("test-results.json"))
        output = {"success": result.returncode==0, "summary": {k:report["summary"].get(k,0)
                 for k in ["total","passed","failed","errors"]},
                 "failed_tests":[{"name":t["nodeid"],"message":t.get("call",{}).get("longrepr","")}
                 for t in report.get("tests",[]) if t.get("outcome")=="failed"]}
        return {"content":[{"type":"text","text":json.dumps(output,indent=2)}]}
    except subprocess.TimeoutExpired:
        return {"content":[{"type":"text","text":"Error: timed out"}], "isError": True}
```

**Hooks 安全控制**（PreToolUse 限改 `tests/`/`src/`/`lib/`、禁改 `setup.py`/`pyproject.toml` 等；PostToolUse 记修改日志）：

```python
ALLOWED_EDIT_PATTERNS = ["tests/","src/","lib/"]
FORBIDDEN_FILES = ["setup.py","pyproject.toml","requirements.txt",".github/","conftest.py"]
async def check_file_modification(input_data, tool_use_id, context):
    if input_data["tool_name"] in ["Write","Edit"]:
        fp = input_data["tool_input"].get("file_path","")
        for f in FORBIDDEN_FILES:
            if f in fp: return {"hookSpecificOutput":{"hookEventName":"PreToolUse",
                     "permissionDecision":"deny","permissionDecisionReason":f"Forbidden {f}"}}
        if not any(fp.startswith(p) for p in ALLOWED_EDIT_PATTERNS):
            return {"hookSpecificOutput":{"hookEventName":"PreToolUse",
                     "permissionDecision":"ask","permissionDecisionReason":f"Outside allowed {fp}"}}
    return {}
```

**完整 Agent**（`model="sonnet"`、`max_turns=30`、`Bash(pytest:*)` 限命令 + `mcp__test-tools__run_tests` 等工具；system_prompt 规定"先分析不修改→提方案等确认→修复→重测"；Phase 1 `default` 模式只分析，用户确认后 `update_options(permission_mode="acceptEdits")` 进入 Phase 2）。运行结果：200 用例中 2 失败（模型默认值变更、API 路径更新两类根因），修复后 200/200 通过，45.3s / $0.0821 / 12 轮。

### 22.6 生产环境最佳实践

- **成本控制**：简单任务用 Haiku 而非 Sonnet；限制 `max_turns`；限制工具集；运行时监控累计成本。
- **错误重试**（指数退避：1s→2s→4s，避免 API 过载又自动恢复临时故障）：

```python
async def resilient_query(client, prompt, max_retries=3):
    for attempt in range(max_retries):
        try:
            await client.query(prompt)
            return [msg async for msg in client.receive_response()]
        except ClaudeAgentError as e:
            if attempt < max_retries-1: await asyncio.sleep(2**attempt); continue
            raise
```

- **超时处理**（Python 3.11 `asyncio.timeout`，卡住/陷入循环时 `client.interrupt()`）。
- **审计日志**（JSONL 每行一对象，含时间戳/工具/输入/调用 ID，便于 ELK/Splunk 分析）：

```python
class AuditLogger:
    def log(self, event_type, data):
        with open("agent-audit.jsonl","a") as f:
            f.write(json.dumps({"timestamp": datetime.now().isoformat(),
                                "event": event_type, "data": data})+"\n")
```

### 22.7 本讲小结 & 读者精华

> [!note] 一句话
> 自定义工具 `@tool` + `create_sdk_mcp_server` + `mcp_servers` 注入（命名 `mcp__server__tool`），设计遵循单一职责/清晰描述/安全优先。Hooks：PreToolUse 允许·拒绝·改输入，PostToolUse 后处理；canUseTool 纯权限回调。权限四道防线（模式/白黑名单/canUseTool/Hooks）纵深配合。流式会话是生产首选（多轮/中断/动态切换）。测试修复 Agent 是范本，"先分析后修复"两阶段。

> [!tip] 评论区要点
> - **不用其他 Agent 框架**（许凯）：有了 Claude Agent SDK 不必折腾 LangGraph/CrewAI——变化太快，用 SDK 快速搭出可用的、版本升级对流程破坏小。
> - 黄佳置顶：专栏还有最后一课 Plugins 收尾，会持续打磨。

> [!question] 自测
> 1. SDK 自定义工具本质是什么（进程内 MCP Server）？`@tool` 返回值格式？description 为何是给 AI 的指南？
> 2. `create_sdk_mcp_server` 与 `mcp_servers` 注入？工具命名格式？Pydantic 验证好处？为何工具当"受控边界"？
> 3. PreToolUse 三件事？如何修改输入（updatedInput）？PostToolUse 用途？canUseTool 与 Hooks 如何选择？
> 4. 权限四道防线各是什么？`Bash(pytest:*)` 语法？四层如何配合？
> 5. 流式会话为何是生产首选？权限请求如何处理？interrupt 与动态切换（planMode→acceptEdits）场景？
> 6. 自动化测试修复 Agent 两阶段如何设计？生产最佳实践（成本/重试/超时/审计）？JSONL 审计日志价值？

---

## 23 化零为整：Plugins 插件打包与分发

> [!abstract] 本讲主线
> 把散落的 **Commands**/**SubAgents**/[[Skills]]/[[Hooks]]/[[MCP]] 打包成可安装、可升级、可分享的**插件**。核心是**标准目录结构**（`.claude-plugin/plugin.json` 必需身份证，其余组件目录在根）、**五类组件**封装、命名空间避免冲突、`${}` 环境变量保护凭证；实战构建**团队能力包**；发布基于 Git（私/公市场）；设计遵循**单一职责/最小权限/文档优先**。

> [!tip] 释题与终极价值
> "化零为整"= 从"一堆好用工具"到"可安装解决方案"。手动配置根本问题不是麻烦而是**不一致**——15 人各自配置得到 15 种微妙不同的环境。插件把"约定"变"约束"、"应该"变"只能"。**把知识变资产、重复变复用、个人经验变团队能力**——30 分钟入职培训变成 30 秒安装命令。

### 23.1 理解插件：Claude Code 的"应用商店"

插件是轻量打包分享方式，组合斜杠命令、子代理、MCP、Hooks，一条命令安装，终端与 VS Code 通用。价值**不在引入新机制**，而在提供标准化打包分发——前 20 讲所有扩展能力经插件组合、封装、传递他人。

> [!note] 插件来源三层级
> 官方市场 `claude-plugins-official` / 社区市场（开发者公开贡献）/ 企业市场（公司内部私有）。社区已有 10000+ 插件、50000+ Skills。类比 **AI 辅助开发的 npm**——去中心化、任何人可托管市场、一条命令安装。

### 23.2 插件目录结构

Claude Code 依赖固定目录约定发现组件。**关键**：只有 `plugin.json` 在 `.claude-plugin/` 内，其余 `commands/agents/skills/hooks` 都在插件根目录（别把 commands 等塞进 `.claude-plugin/`）。

```text
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # 插件元数据（必需）
├── commands/              # 斜杠命令（可选）
│   ├── review.md
│   └── deploy.md
├── agents/                # 子代理（可选）
│   └── security-scanner.md
├── skills/                # Agent Skills（可选）
│   └── react-patterns/
│       └── SKILL.md
├── hooks/                 # Hooks 配置（可选）
│   └── hooks.json
├── .mcp.json              # MCP 服务器配置（可选）
└── README.md              # 插件文档
```

### 23.3 plugin.json：插件的身份证

类似 npm 的 `package.json`——定义身份、版本、描述，是识别管理插件的唯一入口：

```json
{
 "name": "team-toolkit",
 "version": "1.0.0",
 "description": "团队标准开发工具包：代码审查、测试、部署一体化",
 "author": "DevOps Team",
 "repository": "https://github.com/our-company/team-toolkit",
 "license": "MIT",
 "keywords": ["team", "devops", "workflow", "code-review"]
}
```

### 23.4 添加组件

- **Commands**：`commands/` 下 Markdown，文件名即命令名。安装后命令带插件名命名空间（`/team-toolkit:review`）防冲突；若唯一也可直接 `/review`。支持 `$ARGUMENTS` 参数占位符。
- **Agents**：`agents/` 下 Markdown 定义专业助手。遵循最小权限——`security-scanner` 只给 Read/Grep/Glob 三只读工具（model: sonnet）；`quick-fix` 需 Edit 但严格限定"小问题"（拼写/缺失 import/简单语法），复杂/安全问题不上报。
- [[Skills]]：`skills/<name>/SKILL.md`（可选 `chapters/` 渐进式披露）。`description` 是给 Claude 的**触发器**而非说明文档。
- [[Hooks]]：`hooks/hooks.json` 配置（事件驱动同第 15 讲）。如 PreToolUse 查危险 Bash 模式、PostToolUse 写后自动格式化。
- **MCP**：根目录 `.mcp.json`，用 `${VAR_NAME}` 引用环境变量（**不硬编码密码/Token**——敏感信息让用户自己环境设置）。

**hooks.json 示例**（PreToolUse 检查 Bash 危险模式 `check-bash.sh`；PostToolUse 写/编后 `auto-format.sh`）：

```json
{ "hooks": [
  { "event": "PreToolUse",  "matcher": "Bash",  "command": ["bash", "./hooks/check-bash.sh"] },
  { "event": "PostToolUse", "matcher": "Write", "command": ["bash", "./hooks/auto-format.sh"] },
  { "event": "PostToolUse", "matcher": "Edit",  "command": ["bash", "./hooks/auto-format.sh"] }
] }
```

### 23.5 实战：团队能力包

覆盖开发全流程——代码审查/测试/部署命令、安全扫描/快速修复代理、React 最佳实践 Skill、安全检查 Hook、数据库查询 MCP。完整目录树：

```text
team-toolkit/
├── .claude-plugin/plugin.json
├── commands/{review.md, test.md, deploy.md}
├── agents/{security-scanner.md, quick-fix.md}
├── skills/react-patterns/{SKILL.md, chapters/{hooks,context,performance}.md}
├── hooks/{hooks.json, check-bash.sh, auto-format.sh}
├── .mcp.json
└── README.md
```

**`/test` 命令**亮点：`/test [scope] [--fix]`——scope 可选 unit/e2e/all，`--fix` 让 Claude 尝试自动修复失败测试，把"发现问题"和"解决问题"合二为一；**`/deploy` 命令**把部署固化为标准步骤并内置安全检查（无硬编码密钥/无已知漏洞依赖/环境变量已配），生产环境需额外确认 + 蓝绿部署 + 自动回滚命令。**README** 是门面——含安装、命令表、环境变量、更新日志、贡献指南。

### 23.6 发布与分发

插件本质 = Git 仓库。发布前用 `--plugin-dir` 本地加载测试（`claude --plugin-dir ./team-toolkit`），验证所有命令/代理/Skills/Hooks 正常。

```bash
cd team-toolkit
git init && git add . && git commit -m "Initial release v1.0.0"
git tag v1.0.0
git remote add origin https://github.com/our-company/team-toolkit
git push -u origin main --tags
```

**私有市场**（本身是 Git 仓库，含 `marketplace.json`）：

```json
{ "name": "Our Company Plugins", "description": "内部插件市场", "plugins": [
  { "name": "team-toolkit", "description": "团队标准开发工具包",
    "repository": "https://github.com/our-company/team-toolkit", "version": "2.0.0" },
  { "name": "db-tools", "description": "数据库操作工具",
    "repository": "https://github.com/our-company/db-tools", "version": "1.2.0" }
] }
```

用户 ` /plugin marketplace add our-company/claude-plugins` 添加市场，再 `/plugin install team-toolkit@our-company`。发布新版本需同步四处：更新 `plugin.json` 版本号 + README 更新日志 + 新建 Git tag +（私有市场）`marketplace.json`；用户 `/plugin update team-toolkit` 升级。

### 23.7 最佳实践

> [!note] 五条核心原则
> 1. **单一职责**：一个插件解决一类问题（如 `db-tools`/`git-workflow`/`security-check` 分开；不要 `everything-plugin`）。职责越集中越易维护复用。
> 2. **渐进式复杂度**：从简单开始，每版解决明确问题。
> 3. **最小权限**：只读代理不要 Write/Edit；只查询的 MCP 不要写入权限。
> 4. **文档第一优先级**：无文档的插件无价值。必含安装方法、每命令用法示例、环境变量说明、更新日志，最好含场景/FAQ/贡献指南。
> 5. **版本管理**：语义化版本（SemVer）让用户清楚更新影响范围（如 v1.0.0 基础审查 → v1.1.0 加安全扫描 → v1.2.0 加 React Skill → v2.0.0 加 MCP）。

### 23.8 本讲小结 & 课程总结

> [!note] 一句话
> 插件 = 扩展能力的标准打包方式，包含 Commands（快捷操作）/Agents（专业助手）/Skills（领域知识）/Hooks（自动化）/MCP（外部连接），一条命令装全部。固定目录：`.claude-plugin/plugin.json` 必需，组件目录在根。发布=推 Git 仓库（公/私市场）。设计遵循单一职责/最小权限/文档优先/语义化版本。这是从"使用者"到"驾驭者"的最后一环。

> [!tip] 课程全景：五大模块
> **基础篇（1-2）**：Claude Code 全景 + [[CLAUDE.md]] 记忆系统。**子代理专题（3-8）**：一个大脑拆多个专职岗位，隔离/权限/上下文。**Skills（9-14）**：`description` 是触发器、渐进式披露三层、出圈成行业开放标准。**核心组件（15-18）**：Hooks 事件驱动、MCP 连外部、Tools 内核、Rules 规则。**生产化（19-23）**：Headless 无人值守、Agent SDK 代码驱动、Plugins 打包分发。

> [!note] 能力图谱（10 大模块）
> Memory（让 Claude 懂项目）/ SubAgents（分而治之）/ Skills（按需加载知识）/ Commands（一键标准）/ Hooks（自动化行为）/ MCP（连接万物）/ Headless（无人值守）/ Rules（有章可循）/ Agent SDK（代码驱动）/ Plugins（打包复用）。

> [!question] 自测
> 1. 插件的终极价值？手动配置根本问题（不一致）？插件来源三层级？为何类比 npm？
> 2. 插件标准目录结构？`plugin.json` 放哪？commands/agents/skills/hooks 放哪？命名空间如何防冲突？
> 3. 五类组件各如何添加？命令 `$ARGUMENTS`？agents 最小权限？Skills description 是触发器？MCP 为何用 `${}`？
> 4. 团队能力包含哪些组件？`/test --fix` 与 `/deploy` 设计？README 为何是门面？
> 5. 发布基于什么？`--plugin-dir` 作用？私有市场 `marketplace.json`？发布新版本同步哪四处？
> 6. 插件五大最佳实践？单一职责如何把握（审查/测试/部署耦合时做一还是三）？哪些任务仍应人类完成？

---

## 复习检查清单

> [!question] 全课核心知识点速查（20 条）
> 1. [[CLAUDE.md]] 是常驻全局上下文（Push），项目概述/命令/核心约定放这；超过 200 行考虑拆、超 500 行必须拆。
> 2. **SubAgents** 隔离上下文+工具裁剪，前台（交互）/后台（fire-and-forget）/编排（Agent Teams）三类型；命名空间 `<agent>` 调用。
> 3. [[Skills]] 的 `description` 是**触发器**不是说明；渐进式披露三层（SKILL.md 路由→引用文件→脚本）；主文件 ≤500 行；`!`command`` 预注入上下文。
> 4. **Commands** 是用户触发的标准流程（`/command`），`$ARGUMENTS` 接参；与 SubAgents/Skills 区别：谁触发、何时加载。
> 5. [[Hooks]] 是 AI 中间件（PreToolUse 守门员 allow/deny/updatedInput；PostToolUse 后处理+additionalContext 闭环）；`stderr` 输出调试。
> 6. **MCP** 是 AI 的 USB-C（M×N→M+N）；三种传输（stdio/HTTP/SSE）；`${VAR}` 引用环境变量；CLI `claude mcp add/list/get/remove`。
> 7. [[工具调用|Tools]] 五个原子操作（感知/搜索/修改/执行/获取）经"原语×推理×反馈"涌现高级能力；Bash 是图灵完备逃逸舱。
> 8. **Rules 两世界**：指令规则（CLAUDE.md/rules，软约束，认知）vs 权限规则（settings.json permissions，硬拦截，行为）；rules 两种加载（全局/条件 paths）。
> 9. **Headless** `-p` 从对话变单次执行；三种输出（text/json/stream-json）；GitHub Actions Tag/Agent 模式；Pre-commit Hook。
> 10. **Agent SDK** 两种用法：`query()`（轻量）vs `ClaudeSDKClient`（生产）；`ClaudeAgentOptions`；五种消息类型；`result` 含成本元数据。
> 11. **权限四道防线**：权限模式 → 工具白黑名单 → canUseTool → Hooks（deny 永远优先，高层 deny 不可被低层覆盖）。
> 12. **插件** 标准结构 `.claude-plugin/plugin.json` 必需、组件目录在根；五类组件封装；发布=Git 仓库（公/私市场）。
> 13. 权限规则评估顺序 **deny→ask→allow**；`Bash(git:*)`/`Bash(pytest:*)` 细粒度命令过滤。
> 14. Skills × Tools 三层：约束（allowed-tools）/编排（scripts 预编译）/反哺（`!`command``）。
> 15. SubAgent × Skill 两方向：A（skills 字段预加载全量）/ B（context: fork 派子代理）；三种组合模式。
> 16. Hooks 事件 17 种三阵营：控制点（可阻止）/接管点（替代默认）/观察点（只记录）。
> 17. Claude Agent SDK 自定义工具 = 进程内 MCP Server（@tool + create_sdk_mcp_server + mcp_servers 注入，命名 mcp__server__tool）。
> 18. 流式会话是生产首选：多轮共享上下文、interrupt 中断、动态切换 planMode→acceptEdits 两阶段。
> 19. Skills 行业标准化：AAIF（MCP/goose/AGENTS.md）、skills.sh（Skills 的 npm）、Push vs Pull（AGENTS.md vs Skills）。
> 20. 安全原则贯穿：最小权限、绝不硬编码凭证、CLAUDE.md 是"建议" Hook 是"法律"、纵深防御（多层不如单层）。

---

## 相关笔记

> [!note] 课程能力模块双链索引
> - [[CLAUDE.md]] —— 记忆系统，项目规范常驻上下文（Push）
> - **SubAgents** —— 子代理，分而治之、隔离执行
> - [[Skills]] —— 领域知识，按需加载、渐进式披露
> - **Commands** —— 斜杠命令，团队标准一键执行
> - [[Hooks]] —— 事件驱动自动化，安全闸门
> - [[MCP]] —— 外部工具连接协议，AI 的 USB-C
> - **Agentic Loop** —— 工具驱动智能循环（上下文→行动→验证）
> - **JSON-RPC** —— MCP 通信协议
> - **LSP** —— 语言服务器协议，MCP 架构思想来源
> - [[AGENTS.md]] —— 项目上下文标准，与 Skills 形成 Push/Pull 对照
> - **AAIF** —— Agentic AI Foundation，MCP/goose/AGENTS.md 三创始项目
> - **SDK** —— Claude Agent SDK，代码驱动 Claude Code
> - **Plugins** —— 插件打包分发，化零为整
> - **Rules** —— 规则系统，指令规则与权限规则两个世界
> - [[Skills|SKILL.md]] —— Skill 入口文件，description 是触发器
> - [[工具调用|Tools]] —— 内置原语工具系统
> - **Headless** —— 无人值守模式与 CI/CD 集成
> - **Code Review** —— 各机制协同的典型任务场景（交互/自动/CI 三层）

