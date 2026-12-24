---
title: "Mastering OpenCode: Open-Source Agentic Coding for Modern Developers"
source: "Mastering OpenCode Open-Source Agentic Coding for Modern Developers (Zenva Academy) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Zenva Academy"
tags:
  - AI
  - Agentic Coding
  - OpenCode
  - AI编程
  - 复习笔记
date: 2026-11-05
type: review-note
pages: 156
status: 精读完成
rating: 核心必复习
source_chars: 152708
---

# Mastering OpenCode: Open-Source Agentic Coding for Modern Developers

> [!abstract] 全书主线
> 一本以 [[OpenCode]] 为载体教 [[Agentic Coding]]（智能体编程）的实操书：先安装与 provider 配置（OpenAI/Anthropic 等 75+ 模型源），再进入项目内用 `/init` 扫描代码库生成 [[AGENTS.md]] 建立上下文。
> 核心工作流是 Build/Plan 双 [[Subagent|agent]] 切换 + [[undo]] 安全网：Plan 只分析不动代码，Build 才执行；配合 [[权限系统]]（opencode.json 的 allow/ask/deny 三级规则）控制 agent 能自动做什么。
> 之后讲 [[AGENTS.md]]/配置文件/[[Skills]] 三层指引机制，进入 [[Vibe Engineering]] 逐任务执行阶段（一个任务一个 prompt），再做一个应用挑战（Django slug 字段/views 计数）。
> 收尾是 [[Ollama]] 本地模型的完整接入流程与小型本地模型的实用边界，附录给出 AGENTS.md / PLAN.md / README.md / SKILL.MD 四个模板文件。
> 全书强调的不是记 prompt，而是**习惯**：先理解、再规划、后修改，并始终保留人类审查环节。

## Introduction（p8）

> [!tip] 本章定位
> 全书的方法论导言：定义 [[Agentic Coding]] 的心态——把 AI 从"高级自动补全"升级为"有约束的协作伙伴"，学会引导（guide）、限制（constrain）、质疑（question）、打磨（refine）agent。

### What to Expect（p8）

- 本书定位：**实操、项目驱动**，重真实使用而非抽象理论。
- 学习目标不是记住 prompt 或追求完美输出，而是养成跨项目可复用的习惯。
- 各章风格有战术（tactical）与战略（strategic）之分，但都指向同一结果：**高效、有意识（deliberate）、可持续**地使用 OpenCode。
- 作者明确鼓励试错：不必第一次就对，学会"引导 agent、从弱输出中恢复、逐步建立直觉"。

### How to use this Book（p9）

三条使用建议：

| # | 建议 | 要点 |
|---|---|---|
| 1 | 按顺序读 | 各章建立在前面章节的工作流与心态之上，跳读会让后期内容不自然 |
| 2 | 记自己的笔记 | 找到有效的指令风格/工作流模式/调试方法就写下来，积累个人 playbook |
| 3 | 敢于暂停重试 | 感觉不清晰是正常的：**重述任务、收窄范围、先要计划再要实现** |

### A Practical Mindset for this Book（p9–10）

- 把本书当 **workshop（工作坊）**，不要被动阅读：读一节 → 测一个想法 → 观察调整指令或拆小任务后结果有何变化。
- 语料给出的主动实验清单：
	- 换一个 prompt 并对比结果；
	- 让 agent 先解释计划再写代码；
	- 用更紧的约束重跑任务；
	- 不时暂停，自问输出是否在解决**正确的问题**。

> [!note] 关键结论
> 学习的增量来自"对比的瞬间"（moments of comparison）。本书要培养的是 **judgment（判断力）**，不只是熟悉度。

### 复习检查清单：Introduction

- [ ] 1. 作者如何定义从"AI 自动补全"到"协作伙伴"的转变？agentic coding 关注的四个动作是什么（guide/constrain/question/refine）？
- [ ] 2. 使用本书的三条建议分别是什么？
- [ ] 3. "workshop 而非被动阅读"的心态下，作者建议做哪四种主动实验？
- [ ] 4. 本书的最终目标是什么——记 prompt、追完美输出，还是别的？
- [ ] 5. 为什么"允许自己第一次结果不对"是本书方法论的一部分？

## Getting Started（p11）

> [!abstract] 本章主线
> 前置要求与素材 → 定义 [[OpenCode]] 是什么（开源、终端/桌面/IDE 三接口、75+ provider、内置 Build/Plan [[Subagent|agent]]）→ 为什么存在（反 vendor lock-in、隐私优先）→ 它能做什么（[[LSP]] 诊断、权限系统、[[MCP]]/插件扩展、GitHub/GitLab 集成）→ 对 [[Agentic Coding]] 的意义（可复现性）。

### Prerequisites（p11）

必备基础：

- 基本编程经验
- 基本使用 AI 助手的经验
- 熟悉 Terminal / Command Prompt
- 可选：Web 开发经验
- 可选：Python 经验

需要准备的工具（p11–12）：

| 工具 | 说明 |
|---|---|
| [[OpenCode]] | https://opencode.ai/ |
| 代码编辑器 | 如 Visual Studio Code（https://code.visualstudio.com/），安装不在本书范围 |
| LLM API key | 如 ChatGPT、[[Claude Code]] 或类似 provider |

> [!warning] 原文笔误
> p12 把 "Claude Code" 列为"大模型 API key（如 ChatGPT、Claude Code 或类似 provider）"的例子——Claude Code 本身是编程 agent 工具而非 API key/模型服务；结合 p31 上下文，此处应指 Anthropic 的 Claude 模型 API。阅读时按"OpenAI 或 Anthropic 的 API key"理解即可。

> [!note] 免费模型兜底
> OpenCode 自带免费模型（后文 p26 的 Big Pickle），**付费 provider 不是硬性要求**；但更大、更重型的项目建议接付费模型。

新手补课资源（Zenva 课程）：Intro to Web Development with HTML and CSS、JavaScript Programming for Beginners、Intro to Coding with Python Turtle（p11）。

### Project Files（p12）

- **Starter Assets**：https://academy.zenva.com/wp-content/uploads/2026/04/Assets-OpenCode-Development.zip
- **Completed Project**：https://academy.zenva.com/wp-content/uploads/2026/04/Complete-Project-OpenCode-Development.zip

授权（p12–13）：

- Zenva 制作的素材：**CC0（Public Domain）**，https://creativecommons.org/publicdomain/zero/1.0/
- Zenva 制作的源码：**MIT License**
- 第三方库/依赖：仍遵循各自原许可证

> [!warning] 非确定性
> AI 辅助开发不是完全确定性的：即使使用相同 prompt，你的结果也可能与 completed project 不完全一致——把完成版当**参考点**而非标准答案。

### What OpenCode Is（p13）

定义：**在真实开发环境内工作的 AI 编程 agent**，不是"挂在代码库上的聊天框"。

核心特征（p13–14）：

| 特征 | 内容 |
|---|---|
| 开源 | 开源项目，可审查其配置与行为 |
| 三种接口 | 终端（terminal）、桌面（desktop）、IDE——在你已有的环境里工作，不强迫切换 |
| 模型灵活性 | 支持 **75+ provider**（含本地模型），按成本/能力/隐私/部署约束选模型 |
| 内置 agent | `build` 与 `plan` 分离不同类型的工作：一个专注分析规划，一个专注改代码 |

> [!info] 建议复习原书图表：第 13-14 页 - OpenCode 定位/接口示意
> 语料仅含正文与图注线索，无图内文字；核心结论是：OpenCode 的卖点是"**模型无关 + 接口多样**"——工作流层与模型后端解耦。

### OpenCode Insight: Primary agents and subagents（p14–15）

> [!note] 两类 agent（本书后文反复用到）
> **Primary agents（主 agent）**：你直接对话、用 **Tab 键**循环切换的 agent。
> - **Build**：所有工具全开，是写代码的标准模式；
> - **Plan**：受限模式，文件编辑与 shell 命令受 [[权限系统]] 门控，只分析、只提改动建议，**不改任何东西**。
>
> **Subagents（子 agent）**：由主 agent（或你用 `@` 提及）按需调用的专职帮手。
> - **General**：通用型，适合多步骤工作；
> - **Explore**：快速**只读** agent，搜索代码库、回答问题，不碰文件。
>
> 官方文档：https://opencode.ai/docs/agents

### Why OpenCode Exists（p15–16）

- 动机：很多 AI 编码工具有**控制、透明度、vendor lock-in**三方面的取舍。
- OpenCode 面向想把 AI 直接嵌进现有工作流（尤其终端）、又不依赖封闭生态的开发者与团队。
- **隐私优先**：OpenCode **不存储代码或上下文数据**——对有安全/合规要求的团队，评估与采用更容易。
- 存在理由总结为三件事同时满足：
	- Openness（开放）
	- 模型选择灵活性
	- 契合真实工程环境的部署选项

### What OpenCode Can Do（p16–18）

能力清单（对应 [[权限系统]]、[[MCP]] 等概念）：

1. **[[LSP]] 集成**（p17）：连接 Language Server Protocol 服务器，接收诊断信息与语言感知上下文 → 上下文更好 → 建议更准。
2. **交互式决策引导**：不是一次性生成代码，而是带你走实现决策过程。
3. **可配置 [[权限系统]]**（p17）：团队可决定
	- 什么 agent 可自动执行；
	- 什么需要人工批准；
	- 什么完全禁止。
4. **扩展机制**（p18）：plugins 与 [[MCP]]（Model Context Protocol）服务器——让 agent 使用内置工具之外的能力、接入外部系统。
5. **GitHub / GitLab 集成**（p18）：同一套 agent 逻辑可出现在 pull request、issue triage、CI 相关工作流中，个人与团队通用。

### Why This Matters for Agentic Coding（p18–19）

> [!note] 关键结论：可复现性（repeatability）
> 很多 AI 编码工具在产品更新后，**即使模型和 prompt 都不变，行为也会意外改变**；昨天能跑的工作流今天表现不同。
> OpenCode 更透明可控：可以检查它的配置、显式引导其行为、必要时**锁定在特定版本**上。

对团队的实际收益（p19）：

- 模型自由选择 → 降低 vendor lock-in
- 隐私优先设计 → 支持安全敏感环境
- 可从个人终端使用扩展到 GitHub/GitLab/企业部署的团队自动化

注意边界：这**不**消除人工审查的必要，也**不**替代工程判断力。

### Key Takeaway（p19）

> [!note] 一句核心
> OpenCode 是为真实开发工作流而生的开源 AI 编程 agent：**provider 灵活性 + 隐私设计 + 可扩展性 + 结构化 agent 行为**，四者结合使它特别适合现代 [[Agentic Coding]]。

### 复习检查清单：Getting Started

- [ ] 1. OpenCode 的三种官方接口是什么？它支持的 provider 数量级是多少？
- [ ] 2. Primary agents 和 subagents 各指什么？各自内置的两个叫什么名字？
- [ ] 3. Build 与 Plan 两个主 agent 的本质区别是什么（工具权限层面）？
- [ ] 4. 用什么按键在主 agent 之间循环切换？
- [ ] 5. OpenCode 在隐私方面做出了什么具体承诺（存储代码/上下文数据吗）？
- [ ] 6. OpenCode 可以通过哪两种机制扩展内置工具之外的能力？
- [ ] 7. 作者认为 OpenCode 相对其他 AI 编码工具在"可复现性"上有什么优势？
- [ ] 8. 使用本书的三条建议是什么？其中哪一条强调"先要计划再要实现"？

## Installation（p21）

> [!abstract] 本章主线
> 用 npm 全局安装（`npm i -g opencode-ai`）→ 首次运行 `opencode` 验证 → Windows/[[WSL]] 权衡 → `--help` 与 `opencode web` → 默认免费模型 Big Pickle → [[斜杠命令]]（/init /models /connect /agents /editor /review /undo /redo /share）→ 用 `/connect` 连接 OpenAI（浏览器登录/headless/手动 API key 三种认证）与 Anthropic（手动 API key）→ provider 灵活性：OpenCode 是工作流层，模型是可换后端。

### Installing OpenCode（p21–22）

- 官网（最新安装方式）：https://opencode.ai/
- 支持 curl、npm 及其他包管理器多种安装方式。
- 本书环境：**Windows + PowerShell**，因此选 npm（前提：已装 Node.js 和 npm）。

安装步骤：

1. `Win + X` → 选 **Terminal** 打开终端
2. 运行：

```bash
npm i -g opencode-ai
```

> [!note] 为什么是 -g
> `-g` 全局安装，使 `opencode` 命令在**任意目录**下都可用——这是从任何项目文件夹直接启动的前提。

> [!info] 建议复习原书图表：第 21-22 页 - 安装方式选项截图
> 语料为"官网安装选项页"截图，无图内文字；核心结论是**安装渠道多（curl/npm/包管理器），按平台选**，本书走 npm 路线。


![[Pasted image 20261105090846.png]]
### Running OpenCode for the First Time（p23）

```bash
opencode
```

- 目的：验证命令可用 + 快速看一眼终端界面。
- 启动后会显示终端界面与可交互的 prompt。
- 若本机已配置过 provider，会**自动显示该 provider 和模型**；没有也没关系，本章稍后配置。
- 退出：**`Ctrl + C`**。

> [!info] 建议复习原书图表：第 23 页 - 首次启动终端界面截图
> 界面截图；核心结论是首次运行即可零配置进入交互界面（默认带免费模型），配置 provider 是后续可选项。

### A Note on Windows and WSL（p24）

| 方案 | 官方态度 | 本书选择 |
|---|---|---|
| 直接 Windows（PowerShell） | 可运行，多数常见场景实践良好 | ✅ 本书继续用 |
| [[WSL]]（Windows Subsystem for Linux） | **官方推荐**（最佳整体体验） | 不采用 |

- WSL 的优势：Linux 环境、强终端支持、开发工具兼容广、代码相关操作更顺滑。
- WSL 的代价：要装完整 Linux 发行版和相关开发工具，**耗时远超**直接 Windows 安装。
- 已熟悉 Linux 工具链的开发者可把 WSL 当长期方案，按官方文档设置。

### Exploring the Help System（p25）

```bash
opencode --help
```

- 显示命令行帮助：flags 包括 **log level、hostname、port、model 选择**等；还列出与 agent、MCP servers 相关的高层级命令。

> [!warning] 原文笔误
> 原文将帮助命令写作 `opencode –help`（en-dash 破折号 `–` 而非双连字符 `--`），复制执行会失败；正确写法是 `opencode --help`。

另一个实用命令（p25–26）：

```bash
opencode web
```

- 启动一个本地服务器，把 OpenCode 打开在**浏览器界面**而非终端。
- 本书以终端界面为中心，但知道有 web 选项即可。

### Launching OpenCode with the Default Model（p26）

- 不带任何额外 flags 启动 `opencode` 时，默认使用 **Big Pickle**——由 **OpenCode Zen** 驱动的免费模型。
- 用途：基础实验、在连接外部 provider 前确认安装可用。
- 简单任务可能够用；更重的编码工作应连接更强的 provider（见下文）。

### Using Slash Commands（p26–28）

进入 OpenCode 后，输入 **`/`** 打开命令面板（command palette），是导航模型选择、provider 设置、项目初始化等功能的主要方式。

核心内置 [[斜杠命令]]（p26–27）：

| 命令 | 作用 |
|---|---|
| `/agents` | 切换不同 agent |
| `/connect` | 连接外部 AI provider |
| `/editor` | 打开配置好的文本编辑器（如 VS Code） |
| `/init` | 初始化当前项目，生成或更新 [[AGENTS.md]] |
| `/models` | 切换当前活跃的 AI 模型 |
| `/review` | 审查最近的代码变更 |
| `/undo` / `/redo` | 回退/重做 agent 的改动 |
| `/share` | 获取会话分享链接 |
| `/help` | 应用内参考 |

> [!note] /init 的位置
> `/init` 分析当前文件夹的源码并创建 AGENTS.md，为 OpenCode 提供**项目专属上下文**，帮助它更有效地推理代码库。实践惯例：**在项目文件夹内运行 OpenCode，并在工作流开头就运行 /init**。

> [!info] OpenCode Insight：内置命令与自定义命令（p27–28）
> 自定义命令是放在 **`.opencode/commands/`** 目录（或 OpenCode 配置旁边）的 markdown 文件：每个文件是一个带小型 YAML 头的 prompt 模板。例如一个 `/test` 命令可以一行调用就展开成"跑测试套件、总结失败、提出修复"的完整 prompt——还能**钉死特定 agent 和模型**。本书不写自定义命令，但当某个 prompt 成为日常例程时值得了解。文档：https://opencode.ai/docs/commands

### Reviewing Model Options（p28）

- 打开方式：输入 `/` → 选 `/models` → 打开模型切换器（model switcher）。
- OpenCode 不是绑定单一后端的，**模型选择是日常工作流的一部分**而非一次性设置。

模型分层（p28）：

| 层 | 例子 | 定位 |
|---|---|---|
| 免费模型 | **Big Pickle**、Minimax / Nematron / Qwen 的 limited 版本 | 测试用；复杂实现、调试、重构可能不够可靠 |
| 付费选项 | **OpenCode Zen**、**OpenCode Go** | 更强性能 |
| 直连已有 provider | OpenAI / Anthropic / Google | 已有账号则直接连接用其模型 |

### Connecting a Provider（p28–29）

- OpenCode 支持 **75+ LLM provider**，含云服务和本地模型 runner（如 **LM Studio**、[[Ollama]]）。
- 最大优势：**模型换了，工作流不变**。
- 连接方式：
	- 命令面板用 `/connect`；
	- 或在模型选择界面按 **`Ctrl + A`** 打开完整 provider 列表。
- 之后选择目标 provider，按认证步骤走完即可。

> [!info] 建议复习原书图表：第 29 页 - provider 列表截图
> 界面截图；核心结论是 provider 列表规模庞大（75+），`Ctrl + A` 是从 /models 界面直达完整列表的快捷键。

![[Pasted image 20261105091211.png]]
### Configuring OpenAI（p29–31）

在 provider 列表选中 **OpenAI** 回车，OpenCode 给出**三种认证方式**（p29–30）：

1. **浏览器登录**：用 ChatGPT Pro 或 Plus 订阅 sign in；
2. **headless browser** 选项；
3. **手动输入 API key**。

浏览器登录流程：OpenCode 给出一个 URL → 浏览器打开 → 用 ChatGPT 账号登录 → 回到终端完成连接。

认证成功后：

- 显示账号内可用的 OpenAI 模型列表，选择其一；
- 可能再让你选一个**速度/质量平衡的变体**（如 `high`）；
- 完成后 OpenCode 后续交互都使用所选模型。

> [!info] 建议复习原书图表：第 30-31 页 - OpenAI 模型选择与变体截图
> 界面截图；核心结论是**认证→选模型→选变体**三步式流程，ChatGPT 订阅（非 API key）也能作为凭证。

### Configuring Anthropic（p31–33）

- 与 OpenAI 流程类似，但 **Anthropic 要求手动输入 API key**（没有浏览器订阅登录选项）。

步骤：

1. `/models` → `Ctrl + A` → 从列表选 **Anthropic**；
2. 到 **Claude Console**（https://console.anthropic.com）登录，在 dashboard 创建 key：可选默认 workspace、给 key 起个描述性名字、复制；
3. 回到 OpenCode 终端，提示时**粘贴 API key**；
4. 认证后选择要用的 Claude 模型；
5. 提示时选变体（如 `max`）完成设置。

> [!info] 建议复习原书图表：第 31-32 页 - Claude Console 建 key 与 Claude 模型选择截图
> 界面截图；核心结论是 Anthropic 路径**只走 API key**（与 OpenAI 的三认证方式形成对比），key 在 Claude Console 的 dashboard 中创建。

### Provider Flexibility（p33–34）

> [!note] 关键结论
> OpenCode = **工作流层（workflow layer）**，模型 provider = **可配置后端（configurable backend）**。界面与 agent 行为在模型更换时保持一致。

实际收益（p33–34）：

- 免费模型起步，之后随时升级；
- 按成本或性能切换 provider；
- 隐私或离线场景换本地模型；
- 不锁定任何单一 vendor。

日常含义：需求变化时，随时用 `/models` 切换 provider 或模型。

### Key Takeaway（p34）

> [!note] 一句核心
> 安装很简单：终端安装 → 启动 → 熟悉命令 → （可选）连接更强 provider。更重要的是安装过程本身引出了 OpenCode 核心工作流：**从终端启动、在项目目录内工作、用[[斜杠命令]]控制行为、初始化代码库让 agent 拿到有用上下文**。

### 复习检查清单：Installation

- [ ] 1. Windows/PowerShell 环境下，本书使用的 OpenCode 安装命令是什么？`-g` 的作用？
- [ ] 2. 官方对 Windows 用户的建议运行环境是什么？本书为什么没用它？
- [ ] 3. 不带参数启动 `opencode` 默认使用的免费模型叫什么？由什么驱动？
- [ ] 4. 怎样打开命令面板？怎样从模型选择界面打开完整 provider 列表（快捷键）？
- [ ] 5. `/init` 命令做什么？它与 `git init` 的区别？
- [ ] 6. 列出至少 5 个核心斜杠命令及作用（/agents、/connect、/editor、/init、/models、/review、/undo、/share、/help）。
- [ ] 7. 自定义命令放在什么目录？本质是什么格式的文件？
- [ ] 8. OpenAI 的三种认证方式是什么？Anthropic 支持几种？
- [ ] 9. Anthropic 的 API key 在哪里创建？
- [ ] 10. "OpenCode 是工作流层，provider 是可配置后端"这句话的含义是什么？
- [ ] 11. OpenCode 免费模型层包括哪些（Big Pickle、Minimax/Nematron/Qwen limited）？付费选项有哪些？
- [ ] 12. `opencode web` 命令做什么？如何退出 OpenCode？

## Codebase Exploration（p35）

> [!abstract] 本章主线
> 像有经验的工程师对待陌生项目一样：**先读、先理解，再决定改什么**。流程：`cd` 进项目 → `opencode` → `/init` 扫描生成 [[AGENTS.md]]（背后是 Explore subagent + [[LSP]]/Pyright）→ 在编辑器里审查 AGENTS.md → 问高价值架构问题（含"哪里有什么"映射与请求流）→ 用 `@` 做[[模糊文件搜索]]把 prompt 钉在具体文件上 → 用 `/agents` 在 [[Build Agent]]/[[Plan Agent]] 间切换 → [[undo]] 作安全网。核心习惯：**先理解后修改（understand first, modify second）**。

### Prerequisites（p35）

- OpenCode 已安装、至少一个 provider 已连接、准备好要探索的项目文件夹。
- 本章示例项目：一个 **Django 应用**，结构如下：

| 目录/文件 | 职责 |
|---|---|
| `accounts` | 用户认证与 profile app |
| `blog` | 博客与内容 app |
| `MyProjects` | Django 项目配置文件夹 |
| `templates` | 共享的项目级模板 |
| `db.sqlite3` | SQLite 数据库 |
| `manage.py` | Django 管理入口 |

> [!info] 建议复习原书图表：第 35-36 页 - Django 项目目录结构截图
> 目录树截图；核心结论是典型 Django 布局（两个 app + 项目配置 + 共享模板），规模适中：足以演示真实探索工作流，又小到能完全看清。

![[Pasted image 20261105091800.png]]
### Navigating to the Project and Launching OpenCode（p36）

OpenCode 必须从**项目目录内**启动，才能把 Django 项目当作活跃工作上下文：

```bash
cd MyProjects
opencode
```

启动后看到终端界面和命令面板。反复会用到的命令（p37）：`/agents`、`/connect`、`/editor`、`/init`、`/models`、`/review`（`/review` 审查一个 commit、branch 或 pull request 的变更）。

- 界面支持主题定制：**Material、Monokai、Gruvbox** 等（个人偏好，长时间探索/规划时舒适界面有帮助）。

> [!info] 建议复习原书图表：第 36-37 页 - 项目内启动后的界面截图
> 界面截图；核心结论是"cd 进目录再启动"这一动作本身就是在为 agent 设定工作上下文边界。

### Initializing the Codebase with /init（p38）

```text
/init
```

> [!warning] 易混淆：/init ≠ git init
> OpenCode 的 `/init` **不创建 Git 仓库**。它扫描当前项目、检测框架与结构，并在**项目根目录生成 AGENTS.md**。

- AGENTS.md 是给 AI 的**持久指南**：帮 OpenCode 在未来会话中理解项目架构、约定与组织方式 → 后续 prompt 更准、更贴合真实代码库。
- 新仓库开工的第一目标是 **context（上下文）**，不是 implementation。

### Understanding the Scanning Process（p38–40）

`/init` 不是黑盒单命令，背后用 sub-agents 与语言工具做结构化检查：

- 运行中按 **`Ctrl+X`** 可查看参与其中的 sub-agents。
- 第一个出现的典型 sub-agent 是 **Explore task**：遍历仓库、检查文件、构建项目结构理解。
- 界面中可能出现 **LSP indicator**：本项目（Python）中 OpenCode 可激活 **Pyright**，让模型更好访问诊断与代码结构。
- 扫描按项目大小**可能需要几分钟**；完成后仓库对 AI 来说"可持续地更容易推理"。

> [!info] 建议复习原书图表：第 38-39 页 - /init 扫描过程与 sub-agent 视图截图
> 界面截图；核心结论是 /init 的内部可见性：`Ctrl+X` 暴露 Explore subagent 与 LSP 状态，验证扫描是结构化多 agent 协作而非单一魔法命令。

![[Pasted image 20261105091851.png]]

> [!note] 关键习惯
> **先 init → 再提问 → 再规划 → 最后才开始编辑**，这是 agentic coding 最有价值的习惯之一。

### Opening the Project in a Code Editor（p40–42）

- OpenCode 有 `/editor` 命令，但依赖 **EDITOR 环境变量**的配置（配置方法见官方文档）。
- Windows 上更简单的做法：开一个新终端，进入项目文件夹后：

```bash
code .
```

打开整个仓库，便于同时检查生成的文档与它描述的源码。

> [!info] 建议复习原书图表：第 41-42 页 - VS Code 打开项目截图
> 界面截图；核心结论是有两条看 AGENTS.md 的路：配置 `EDITOR` 用 `/editor`，或直接 `code .`——后者更省事。

![[Pasted image 20261105092122.png]]
### Reviewing the AGENTS.md File（p42–43）

- 目的：给**你和 OpenCode** 一份简明项目地图；提问前先读它，知道工具已捕获了哪些上下文。
- 本章 Django 项目的 AGENTS.md 内容概要（p42）：
	- **Django 5.2.3** + **Python 3.11**，两个 app；
	- `accounts`：signup、login、logout、Profile model、profile 编辑；
	- `blog`：Post model、contact form、search、dashboard、index 页。
- 还记录的实现细节（p43）：数据库设置、项目结构、**build/run 命令、test 命令**、编码约定。

> [!note] 关键结论
> 即使之后开一个全新的 OpenCode 会话，工具重新加载 AGENTS.md 就能**恢复对仓库的强基线理解**——上下文不随会话消失。

### Asking High-Value Architecture Questions（p43）

初始化之后，不要逐个翻随机文件，而是问**宽泛的、揭示系统组织方式**的问题。好的例子：

- "Briefly explain the architecture of this project."
- "What are the main entry points in this codebase?"
- "How does authentication work across this project?"
- "Which folders contain the API routes, data access, and the UI logic?"

> [!tip] prompt 技巧
> 把相关问题**合并进一个 prompt** 往往比逐条发送效果更好——OpenCode 能产出连贯的整体概览，而非碎片化答案。

### Understanding the Architecture Response（p44–46）

架构回答的价值：不仅产解释，还帮你**验证代码库是否如你预期的结构**、并指出下一步该看哪里。

本章项目的回答要点：

- **模式**：标准 Django、**Model-Template-View（MTV）**、两个 app、**无 REST API**，所有路由返回服务端渲染 HTML。
- **主要入口**（p44）：

| 文件 | 作用 |
|---|---|
| `manage.py` | CLI 入口（runserver、migrate 等命令） |
| `MyProjects/urls.py` | 根 URL dispatcher |
| `MyProjects/settings.py` | 中央配置文件 |
| `MyProjects/wsgi.py` / `asgi.py` | 生产服务器入口 |

- **认证**（p45）：基于 Django 内置认证系统 + accounts app 的轻量定制（signup/login/logout/profile）。
- **"Where Things Live" 映射**（p45）：routes → URL 配置文件；data access → model 文件；business/view 逻辑 → app 的 view 模块；forms → form 模块；UI 模板 → 共享与 app 专属模板目录；admin 定制 → admin 模块。

> [!note] 关键结论
> 这类回答把目录树变成**工作地图**：按关切点直奔对应代码，而不是漫无目的浏览。

### Understanding the Request Flow（p46–47）

OpenCode 对本项目描述的典型请求流：

1. HTTP request 经**根 URL dispatcher** 进入；
2. 控制权传给 **app 级 URL 配置**；
3. 一个 **function-based view** 处理请求；
4. view 通过 Django ORM 查询 models，或校验 form 数据；
5. view 渲染模板（通常**继承共享 base layout**）；
6. 服务器返回 **HTML 响应**。

> [!warning] 负信息同样重要（p47）
> OpenCode 同时指出项目**没有**的东西：无 service 层、无 serializer 层、无 REST/GraphQL API——view 直连 model、直接渲染模板。
> "不存在什么"防止你浪费时间去找不存在的抽象，与正面信息同样有价值。

### Using Fuzzy File Search with @（p47）

在写 prompt 时输入 **`@`** 即可对当前项目做模糊文件搜索，直接选中要引用的文件（如 `accounts/views.py`）。

文件引用的三重收益：

- 请求更**具体**；
- 降低模型猜错的概率；
- 收窄上下文，**往往降低 token 用量**。

> [!note] 关键结论
> 让 OpenCode 从**实际源码**推理，而不是只靠宽泛的项目摘要——真实代码库里这是提升可靠性的最简单手段之一。

### Switching Between Build and Plan Agents（p47–48）

- **[[Build Agent]]**：默认模式，用于**修改**代码库。
- **[[Plan Agent]]**：分析与规划专用，工作期间**禁用代码修改**——还在决定"该做什么"时更安全。
- 切换方式：`/agents` → 选择目标 agent（如 Plan）。

实用工作流（p48）：

```text
Build/Explore 行为检查仓库
  → /init 生成 AGENTS.md
  → 问架构问题
  → 切 Plan 安全地列出下一步
  → 准备实现时才切回 Build
```

> [!note] 关键结论
> 这是 [[Agentic Coding]] 做得好坏的最清晰示例之一：**不同模式支持不同类型的工作**，抑制了从"模糊意图"直接跳到"代码编辑"的冲动。

### Using Undo as a Safety Net（p48–49）

- OpenCode 的 undo 命令可**撤销最近的变更**：生成的编辑不合意时有快速恢复路径。
- 价值有二：实验风险更低；强化"AI 辅助编码应保持**可逆、可控**"的理念。
- 仍要依赖常规工程保障（**版本控制**），但工具内的即时 undo 让日常迭代顺滑得多。

### Key Takeaway（p49）

> [!note] 一句核心
> 代码库探索是 OpenCode 工作流的第一项严肃技能：实现之前，先 init、让 agent 建上下文、审查 AGENTS.md、问宽泛架构问题；再用文件引用钉住 prompt、用 [[Plan Agent]] 做安全分析、准备好改代码才回 [[Build Agent]]。**先理解后修改**是高产 agentic coding 最重要的习惯。

### 复习检查清单：Codebase Exploration

- [ ] 1. `/init` 与 `git init` 的区别是什么？生成的文件放在哪里？
- [ ] 2. `/init` 运行中用什么按键查看 sub-agents？典型出现的第一个 sub-agent 叫什么？
- [ ] 3. Python 项目中 OpenCode 可激活哪个 LSP server？LSP 的全称？
- [ ] 4. 审查 AGENTS.md 时，本项目记录了哪些关键信息（框架版本、Python 版本、两个 app、命令约定）？
- [ ] 5. 为什么要问"宽泛的架构问题"而不是逐文件检查？合并多个相关问题进一个 prompt 有什么好处？
- [ ] 6. 本项目架构回答指出的"不存在的东西"有哪些？为什么负信息有价值？
- [ ] 7. Django 项目的请求流六步是什么（URL dispatcher → app URL → view → ORM/form → template → HTML）？
- [ ] 8. `@` 模糊文件搜索有哪三重收益？
- [ ] 9. Build 与 Plan agent 的定位差异？用什么命令切换？
- [ ] 10. "先理解后修改"的完整序列是什么？undo 安全网与版本控制是什么关系？

## Agent Workflows（p50）

> [!abstract] 本章主线
> 两大主题：**选对 agent**（Build=全工具实现 / Plan=受限规划 / Explore=只读搜索 / General=多步调查）+ **控制 agent 被允许做什么**（[[权限系统]] allow/ask/deny）。实操链路：切 Plan → 提 senior-engineer 式规划 prompt → 得多阶段 roadmap → 让 Plan 反问澄清问题（Tab 移动、Enter 选择）→ 生成收窄后的计划 → 存成 PLAN.md（Plan 只提议，写文件要切 Build）→ 在 opencode.json 配置权限（全局 + agent 级、项目级 + 全局级两层位置）。

### Understanding OpenCode's Agent Roles（p50–51）

OpenCode 把 agent 分两组：

- **Primary agents**：处理你的主对话；
- **Sub-agents**：按需调用做更专门的工作。

四个内置 agent（p50–51）：

| Agent | 组别 | 权限/工具 | 用途 |
|---|---|---|---|
| **Build** | primary | **全工具访问** | 准备好实现改动、创建文件、执行命令时用 |
| **Plan** | primary | 文件编辑与 bash 命令默认 **"ask" 权限** | 只**提议**改动而非直接做；先分析后实现 |
| **Explore** | subagent | **只读** | 快速在代码库里找东西，不做修改 |
| **General** | subagent | 广泛、研究型 | 需要跨多文件/多步骤的调查 |

> [!info] 建议复习原书图表：第 51 页 - 界面中的 active agent 指示
> 界面截图；核心结论是**当前活跃 agent 始终在界面可见**——选中的 agent 不仅决定 OpenCode 怎么回应，还决定它**被允许做什么**。

> [!note] 关键结论
> 不要让一个"万能助手"包办一切，而是**把工具匹配到工作类型**（match the tool to the job）。

### Why Agent Choice Matters（p51–52）

- agent 选择同时影响**风险与效率**：不同 agent 有不同权限和角色定位，选择的是 agent 对你文件与工具的**访问级别**。
- 它不是便利性功能，而是**工作流控制手段的一部分**。

经验法则（rule of thumb，p52）：

- **Build**：准备好实现时用；
- **Plan**：改动之前需要分析时用；
- **Explore**：想快速找东西时用；
- **General**：任务更宽或多步调查时用。

- 刻意选择 agent 的收益：降低不必要的 token 消耗、加快读代码、多步工作更可靠（agent 在正确的作用域内运作）。

### Using the Plan Agent for Project Roadmapping（p52–53）

目的：改代码之前，先拿到项目**当前状态、风险、最高价值下一步**的结构化视图。在项目文件夹内打开 OpenCode → 切到 Plan agent → 提交规划 prompt。

书中使用的规划 prompt（原文，p53）：

```text
You already have full knowledge of this project, including its source
code, architecture, and current state.
Your task is to act as a senior engineer and product thinker to plan
the next steps.
Analyze the current project and provide:
- What should be built next?
- Prioritize based on real value (not just ideas)
- Separate into a number of phases.
What should be improved or refactored?
What security issues or risks exist?
Create a clear execution roadmap ordered by priority.
```

- Plan agent随后通读源码、架构与实现现状，产出的是**多阶段 roadmap**（如：bug 修复与安全 / 核心功能开发 / 测试或工具化），不是模糊的建议清单。

> [!info] 建议复习原书图表：第 53 页 - 规划 prompt 与 roadmap 响应截图
> 界面截图；核心结论是 prompt 的框架是"senior engineer + product thinker"视角，强调**优先级、重构、安全、执行顺序**四个维度。

![[Pasted image 20261105093406.png]]
### Refining the Roadmap with Interactive Questions（p54–56）

- 第一版 roadmap 通常**方向正确但过宽**：先留在 Plan 模式收窄范围，别急着切 Build。
- 方法：让 Plan **反过来问你**问题，把开放决策变成显式选择。书中 prompt（原文）：

```text
Good roadmap, but let's first ask me some questions regarding this
roadmap! Maybe come up with questions and answers, so I can select
and we can order them here.
```

- Plan 生成交互式问答流；覆盖的决策类型（p55）：
	- contact form 怎么处理；
	- 用户能否创建 posts；
	- post 的 author 字段怎么建模；
	- 需要多高的测试覆盖率；
	- 是否加 linting；
	- 是否初始化 Git；
	- secret key 怎么管理。
- 交互操作：**Tab** 在问题间移动、**Enter** 选择答案、提交前可复查。

本例选定后显著收窄的范围（p55–56）：

- contact form 持久化暂时跳过；
- posts 保持 **admin-only**；
- author 字段保持 **CharField**；
- 暂时跳过测试覆盖率；
- 暂时跳过 linting 设置；
- 跳过 Git 设置；
- secret key 策略用 **`os.environ.get()`**。

> [!note] 关键结论
> 这一步把"泛泛的 roadmap"转换成**与项目真实优先级匹配的受限计划**（constrained plan）。

### Generating the Refined Plan（p57）

- 提交答案后，Plan 产出更新版 roadmap：**被砍掉的条目显式列出**，剩余工作组织成更小的一组具体任务。
- 此时你拥有的不再是头脑风暴，而是能**以受控方式指导实现**的 scoped roadmap。

> [!info] 建议复习原书图表：第 57 页 - refined plan 输出截图
> 界面截图；核心结论是"显式列 dropped items"是这版的识别特征——**推迟的工作被记录而非静默消失**。

![[Pasted image 20261105093458.png]]
### Saving the Plan as a Reference File（p57–58）

理由：规划要成为**存活的项目工件**（living project artifact），而不是转瞬即逝的聊天回复。书中 prompt（原文，p57）：

```text
Create a PLAN.md file based on the latest updated project plan. The file should
clearly structure the project phases, include goals and tasks for each phase, allow easy
tracking of progress (for instance, checkboxes or status indicators), and ensure the
document is clean, consistent, and serves as a single source of truth for project
planning and execution.
```

> [!warning] Plan agent 不能写文件（p58）
> Plan 仍处于活跃状态时，它**不会**真的创建或修改文件——只**提议**文件的结构和内容并请求确认；你让它创建时它会说明当前模式不可写文件、建议切到 Build。
> 要实际落盘：切 **Build agent**，下达同样指令，Build 直接写出 PLAN.md。

- PLAN.md 可包含：phases、goals、tasks、status indicators、dropped items、**changelog** → 实施推进中的 single source of truth。

### Permissions and the Review Loop（p58–59）

- agent 选择只是安全工作流设计的一半，另一半是 **permissions**：OpenCode 能读文件、改代码、跑命令，**事先**决定它的自由度。
- 本节防两个常见错误：给 agent 过多自由太早 + 没有审查环节就接受变更。

### Two Common Mistakes with AI Coding Agents（p59）

| 错误 | 后果 | OpenCode 的对策 |
|---|---|---|
| 任务尚未收窄就给 agent 广泛自由 | 大范围改动，更难审查、理解、撤销 | [[权限系统]]：控制哪些动作可自动执行 |
| 过快接受生成的变更 | 看似合理但未审查的编辑引入 bug、回归、非预期行为 | **snapshots 与 undo**：需要时的回滚路径 |

> [!note] 关键结论
> 这正是 OpenCode 比"prompt-and-accept"式工作流更适合纪律性开发的原因。

### The OpenCode Permission System（p59–60）

每条 permission 规则解析为三种动作之一（p59–60）：

| 动作 | 行为 |
|---|---|
| **Allow** | 无需批准直接运行 |
| **Ask** | 运行前弹出提示请求批准 |
| **Deny** | 完全阻止 |

> [!note] 使用策略
> 三级看似简单但很强大：先定义一个**谨慎的基线**，再在合适处**选择性放宽**。

### Configuring Permissions in opencode.json（p60）

权限写在 **`opencode.json`** 文件里。一般模式：**先宽（严格默认），再对具体工具覆写**。书中示例（原文 JSON）：

```json
{
    "$schema": "https://opencode.ai/config.json",
    "permission": {
        "*": "ask",
        "bash": "allow",
        "edit": "deny"
    }
}
```

即：所有动作默认 ask → bash 自动放行 → 编辑完全禁止。

> [!info] OpenCode Insight：细粒度权限模式（p60）
> 除工具级规则外，OpenCode 支持**按工具的对象语法 + 通配符模式**，可表达"git 命令自动跑、其余都要确认、`rm` 永不运行"。
> 两个要点：
> 1. **模式按顺序匹配，最后匹配的规则获胜**——惯例是把 catch-all `"*"` 放最前、更具体的规则放后面；
> 2. `*` 匹配**零或多个**字符，`?` 匹配**恰好一个**字符——足以覆盖常见文件 glob 和命令前缀。
> 文档：https://opencode.ai/docs/permissions

### Default Permission Behavior（p61）

不定义自定义权限时，OpenCode 从**相对宽松**的默认开始：

- 大多数动作默认 **"allow"**（无需提示直接执行）；
- 例外：**`doom_loop` 和 `external_directory` 默认 "ask"**；
- read 权限一般 "allow"；
- **`.env` 文件被显式拒绝读取（denied）**。

> [!warning] 默认≠正确
> 这些默认是合理起点，但**不应视为普遍正确**：敏感项目可能需要严格得多的基线。

### Agent-Specific Permissions（p61）

- 权限也可以配在 **agent 级别**：不同 agent 按不同规则运作。
- 典型场景：build 型 agent 自动跑某些工具，但**仍禁止 commit 或 push**。
- 合并时 **agent 级权限覆写全局设置** → 更精细的控制。
- 对大工作流尤其有用：planning、exploration、implementation 不应拥有相同能力。

### Where to Place the Configuration File（p61–63）

`opencode.json` 有两个主要位置，按作用域选：

| 位置 | 路径 | 作用域 |
|---|---|---|
| 项目级 | 项目根目录创建 `opencode.json` | 只对该仓库生效（最简单） |
| 全局级 | 用户配置目录下的 `.config/opencode/` 里创建/编辑 | 跨项目生效（Windows 可经 Run 对话框导航过去） |

实践组合（p63）：

- **全局配置**放默认安全基线；
- **项目级配置**为特定仓库写不同规则；
- 既有一致性又不失灵活性。

> [!info] 建议复习原书图表：第 62 页 - 全局配置目录导航截图
> 界面截图；核心结论是"两层配置"是设计意图而非补丁：**全局=安全底线，项目=例外覆写**。

### Building a Safer Workflow（p63）

更安全工作流的完整序列（p63）：

```text
explore the codebase first
  → switch to Plan when you need analysis or roadmapping
  → refine the scope before implementation
  → save the plan into the repository
  → switch to Build only when you are ready to make changes
  → use permissions and review to keep those changes controlled
```

这一序列在保留 AI 提速优势的同时降低不必要的风险。

### Key Takeaway（p63–64）

> [!note] 一句核心
> 把 agent 选择与权限都当作**工程过程的一部分**：[[Explore Agent|Explore]] 安全搜索、[[Plan Agent|Plan]] 分析与定范围、General 做更宽调查、[[Build Agent]] 只在准备实现时用；再把权限配到与任务匹配。**好的审查环 + 对的 agent + 对的权限设置** = OpenCode 在真实项目里的可靠性。

### 复习检查清单：Agent Workflows

- [ ] 1. 四个内置 agent（Build/Plan/Explore/General）各自的权限特征和适用场景是什么？
- [ ] 2. Plan agent 中"文件编辑与 bash 命令"的默认权限级别是什么？
- [ ] 3. 书中的规划 prompt 要求 Plan 扮演什么角色？强调哪四个维度（优先级/重构/安全/执行顺序）？
- [ ] 4. 收窄 roadmap 的交互问答中，用什么键移动问题、什么键选择答案？
- [ ] 5. 本例交互问答后收窄的 7 个决定是什么（contact form/posts/author 字段/测试/linting/Git/secret key）？
- [ ] 6. secret key 的最终策略用了哪个 Python 调用？
- [ ] 7. 生成 PLAN.md 时 Plan agent 和 Build agent 各负责什么？为什么 Plan 不能直接写文件？
- [ ] 8. PLAN.md 应包含哪些要素才能成为 single source of truth？
- [ ] 9. AI 编码 agent 的两个常见错误是什么？OpenCode 分别用什么机制应对？
- [ ] 10. permission 的三种动作（Allow/Ask/Deny）分别是什么行为？
- [ ] 11. 写出书中的 opencode.json 权限示例 JSON；`"*"`、`"bash"`、`"edit"` 三条规则分别什么效果？
- [ ] 12. 通配符匹配规则：`*` 和 `?` 各匹配什么？多条规则匹配时谁获胜？catch-all 应放在哪？
- [ ] 13. 不配置时默认行为是什么？`doom_loop`、`external_directory`、`.env` 文件分别是什么默认？
- [ ] 14. agent 级权限与全局权限合并时谁覆盖谁？举一个用例。
- [ ] 15. opencode.json 的两个放置位置及推荐的两层组合策略是什么？

## Agent Instructions（p65）

> [!abstract] 本章主线
> 本章解决 [[Agentic Coding]] 中「如何让 agent 稳定、可复用地理解你的项目」的问题：OpenCode 提供三层指引机制——[[AGENTS.md]]（项目级上下文，常驻）、配置内 `instructions`（全局行为规则）、[[Skills]]（按需加载的模块化工作流）。本章实战为 Django 项目创建 `django-backend-engineer` skill，完整走一遍 [[SKILL.md]] 的创建、检测与激活流程。

### Why Guidance Files Matter——指引文件为什么重要（p65）

- 比喻：模型是 AI 辅助开发的**引擎**，指引文件是**转向系统**（steering system）的一部分。没有它，agent 只会退回通用默认行为（generic defaults）。
- 本项目此阶段已有两个指引文件：[[AGENTS.md]] 和 [[PLAN.md]]。它们不只是给人看的文档——它们直接塑造 OpenCode 如何解读仓库、遵循哪些约定、偏好哪些工作流。
- 指引文件带来的核心收益：**仓库本身能恢复的上下文越多，你在每个 prompt 里需要重复说明的就越少**。

指引文件解决的四类常见问题（p66）：

| 问题 | 指引文件如何解决 |
|---|---|
| 生成代码与现有代码库不一致 | 项目约定常驻上下文，约束每次生成 |
| 重复的 prompt 样板代码 | 规则写进文件，随项目走 |
| 架构决策跨会话丢失 | 决策持久化在仓库里 |
| 多人/多 agent 协作时行为不可预测 | 统一的规则参考点 |

> [!note] 关键区别
> 随手用 AI（casual AI use） vs. 纪律化的 agentic 工作流的分水岭：**把重要规则从"记忆和反复 prompting"搬进随项目一起旅行的文件**。

### Three Mechanisms for Guidance in OpenCode——三层指引机制（p67）

三种机制各司其职，并非所有指令都该放在同一个地方：

1. **AGENTS.md** —— 项目级指引
2. **配置文件中的 instructions 字段** —— 更宽泛的行为规则
3. **skills** —— 按需加载的模块化指令集

#### AGENTS.md——项目级"代码库地图"（p67）

- 位置：通常在仓库根目录。内容：项目结构、主要组件、重要约定、agent 应理解的 recurring 实现模式。
- 定位：**codebase map**——告诉 OpenCode 仓库里有什么、如何组织、后续任务应携带哪些假设。
- 这也是前面章节 `/init` 命令价值所在：它创建一个 OpenCode 可以**持续复用**的持久上下文文件。

**加载位置与分层（OpenCode Insight，p67–68）：**

| 层级 | 文件路径 | 用途 |
|---|---|---|
| 项目规则 | 仓库根 `AGENTS.md` | 团队共享、提交进仓库的项目专属指令 |
| 全局规则 | `~/.config/opencode/AGENTS.md` | 跨项目随个人走，适合个人风格偏好，不应提交到他人仓库 |
| Claude Code 兼容回退 | 项目 `CLAUDE.md` / `~/.claude/CLAUDE.md` | 无 AGENTS.md 时回退加载，从 [[Claude Code]] 迁移无需改名 |

> [!tip] 合并机制
> 所有适用的文件会**合并（merged）进 agent 上下文**：团队级约定放项目文件、个人偏好放全局文件，不必重复。

官方文档：Rules（https://opencode.ai/docs/rules）

#### Instructions in Configuration——配置内行为指令（p68）

- 位置：OpenCode 配置文件中的 `instructions` 字段。
- 定位差异：**AGENTS.md 解释项目，instructions 塑造 agent 行为**——后者更像全局 prompt / system role。
- 典型规则示例：
  - 除非明确批准，不使用外部库
  - 优先标准 Python 而非第三方包
  - 需求含糊时主动要求澄清
- 特别适合的场景：**加载额外的规则文件**，而不是把所有规则塞进一个大 markdown 文档。

#### Skills——按需加载的模块化指令集（p68）

- 定义方式：通过 `SKILL.md` 文件定义的模块化指令集，每个 skill 放在自己的文件夹里。
- 与前两者的关键差异：AGENTS.md **总是激活**，instructions 是**全局的**，而 skills 设计为**相关时才加载**。
- 最适合：可复用工作流——如 Django 后端、React 前端、测试密集的 Python 服务。为该上下文定义一个 skill，需要时激活。
- 模块化的主要优势：**不用把一个文件变成覆盖所有可能情况的巨型规则集合**，而是把专门指引保存在聚焦、可复用的单元里。

### Understanding Agent Skills——Skill 的发现路径（p69）

skill 通过放在自己文件夹内的 `SKILL.md` 被发现，OpenCode 搜索以下路径：

| 级别 | 路径 |
|---|---|
| 项目配置 | `.opencode/skills/<name>/SKILL.md` |
| 全局配置 | `~/.config/opencode/skills/<name>/SKILL.md` |
| 项目 Claude 兼容 | `.claude/skills/<name>/SKILL.md` |
| 全局 Claude 兼容 | `~/.claude/skills/<name>/SKILL.md` |
| 项目 agent 兼容 | `.agents/skills/<name>/SKILL.md` |
| 全局 agent 兼容 | `~/.agents/skills/<name>/SKILL.md` |

- 项目级 skill 只对当前仓库生效；全局 skill 跨项目生效。
- 建议：**从项目级开始**——指引贴近仓库，降低"专门规则被误用到错误上下文"的风险。

> [!info] 建议复习原书图表：第 69 页 - Skills 搜索路径列表
> 核心结论：OpenCode 在 6 个约定目录（OpenCode 原生 / Claude 兼容 / agents 兼容 × 项目 / 全局）中按约定发现 skill，无需额外配置节点；本页语料为纯文字列表，无图形界面截图。

**OpenCode Insight：Skills 是按需加载的（p70）**

AGENTS.md 与 skill 最本质的区别是**内容何时到达模型**：

| 机制 | 进入上下文的时机 | 代价 |
|---|---|---|
| AGENTS.md | 每次提示前都在上下文中（always in context） | 常驻消耗上下文窗口 |
| Skill | agent 只看到 skill 列表（YAML frontmatter 中的 name 与 description），用内置 skill 工具在判断相关时才加载完整 SKILL.md | 不用时零上下文成本 |

> [!warning] description 字段为何至关重要
> **description 是 agent 决定是否拉取 skill 的唯一信号**——写得含糊，agent 就不会在正确时机加载它。这就是为什么可以保留很多 skill 而不撑爆每个 prompt。

官方文档：Agent skills（https://opencode.ai/docs/skills）

### Creating a Skill for the Project——为项目创建 Skill（p70）

目标：为 Django 项目定义可复用的后端指引，做成**项目级** skill（与仓库绑定）。

目录结构（在仓库根下创建，p71–72）：

```
.opencode/
.opencode/skills/
.opencode/skills/django-backend-engineer/   ← 最终文件夹
    SKILL.md                                 ← 在其中创建此文件
```

> [!info] 建议复习原书图表：第 71–72 页 - 文件浏览器中创建 skill 文件夹结构
> 核心结论：OpenCode **按约定（by convention）发现 skill**——只要文件夹与文件放对位置，无需任何额外配置节点即可被识别；语料中本页仅有文字步骤，图形为编辑器目录树截图（语料未含图片文字）。

### Defining the Skill Content——SKILL.md 结构详解（p72）

一个强健的 skill 文件通常包含六类信息（p73）：

1. skill 的名称与**何时使用**（name / description，写在 YAML frontmatter）
2. 期望的技术栈（tech stack）
3. 首选项目结构（project structure）
4. 编码与架构约定（coding & architectural conventions）
5. 安全与测试期望（security & testing expectations）
6. 显式的 AI 行为规则（AI behavior rules）

本项目的 [[SKILL.md]] 完整结构（p73–88）逐节拆解：

**① YAML frontmatter（p73）：**

```yaml
---
name: django-backend-engineer
description: Django backend development with DRF, service layer 
architecture, PostgreSQL, and production-ready patterns. Use for 
building APIs, models, views, serializers, and tests in Django 
projects.
---
```

**② Tech Stack（p74）**：Python 3.12+、[[Django]] 5.x、[[DRF]] 3.15+、PostgreSQL 16+、Redis（可选）、Celery（可选）、Docker/Docker Compose、python-decouple（[[环境变量]]管理）、pytest + pytest-django、factory_boy。

![[Pasted image 20261106081424.png]]

> [!warning] 技术栈与本书项目实际不符
> SKILL.md 写的技术栈是 Python 3.12+/DRF/PostgreSQL，而本书实际项目是 Python 3.11 + SQLite3 + 无 DRF（见 p109、p127 附录）。原书 p88 自己也说明：该 skill 是为 Django 后端这一技术域设计的示例，**不应当作无关项目的通用模板**。这是"skill 是领域规范而非项目快照"的直接体现。

**③ Project Structure（p74–76）**：`config/settings/` 拆分为 `base.py / development.py / production.py / test.py`；每个功能域一个 app 放在 `apps/` 下；app 内含 `models / views / serializers / services / selectors / urls / permissions / signals / admin / tests / migrations`；公共层 `common/` 放抽象基类、共享权限、分页、异常、工具。核心规则：
- **业务逻辑永远不放 views 或 models**：views 只处理 HTTP，models 只管数据完整性，业务逻辑进 `services.py`。
- 复杂查询进 `selectors.py`。
- app 注册用全路径 `apps.<app_name>`。
![[Pasted image 20261106081441.png]]
![[Pasted image 20261106081457.png]]

**④ Coding Standards（p76–77）**：PEP 8 严格、行宽 88（Black 默认）、全函数类型注解、Google 风格 docstring、默认 class-based view、`get_object_or_404` 优于手写 try/except、f-string（禁 `%` 与 `.format()`）、isort 导入排序（stdlib → 第三方 → Django → 本地）、禁通配符/未用导入、禁 print（用 `logging`）。

![[Pasted image 20261106081508.png]]

**⑤ Model Conventions（p77–78）**——共享抽象基类：

```python
# common/models.py
import uuid
from django.db import models

class TimeStampedModel(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True
        ordering = ["-created_at"]
```

规则：UUID 主键；每个 model 必须定义 `__str__` 与 `Meta.ordering`；ForeignKey/ManyToMany 必须 `related_name`；高频过滤字段加 `db_index=True`；model 方法只限数据完整性与展示，**无 HTTP 逻辑、无副作用**。

![[Pasted image 20261106081523.png]]

**⑥ [[服务层模式]] Service Layer Pattern（p78–79）：**

```python
# apps/orders/services.py
from django.db import transaction
from apps.orders.models import Order

def create_order(*, user, items: list[dict]) -> Order:
    """Creates a new order for the given user."""
    with transaction.atomic():
        order = Order.objects.create(user=user)
        # ... build order items
        return order
```

规则（p79）：
- service 函数用 **keyword-only 参数**（签名里的 `*`）强制调用点清晰。
- 多步写入包在 `transaction.atomic()` 里。
- 失败时抛 Django `ValidationError` 或 `common/exceptions.py` 的自定义异常，**绝不返回错误字典或状态码**。
- service **不直接接触 `request` 对象**——view 提取所需数据后传入。
![[Pasted image 20261106081544.png]]

**⑦ Serializer Conventions（p79–80）**：
- 输入/输出序列化器分离，命名 `<Entity>CreateInputSerializer` / `<Entity>UpdateInputSerializer` / `<Entity>OutputSerializer`。
- 输入序列化器只做校验，**不调用 `.save()` / `.create()`**——校验后的数据交给 service 函数。
- 输出序列化器只做展示。
- **禁用 `fields = "__all__"`**，必须显式列出字段。

**⑧ View Conventions（p80–82）**：

```python
# apps/orders/views.py
class OrderCreateView(APIView):
    permission_classes = [IsAuthenticated]

    def post(self, request):
        serializer = OrderCreateInputSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        order = create_order(user=request.user, **serializer.validated_data)
        output = OrderOutputSerializer(order)
        return Response(output.data, status=status.HTTP_201_CREATED)
```

规则：**view 是瘦的（thin）**，只做五件事——权限、输入反序列化、调 service、输出序列化、返回响应；每个 view **显式设置 `permission_classes`**，绝不静默依赖全局默认；用 DRF `Response` 而非 Django `JsonResponse`；用 `status` 常量而非裸整数。

**⑨ URL Conventions（p82）**：每个 app 自带 `urls.py` 与 `app_name`；根 `config/urls.py` 以版本化前缀 `api/v1/` 挂载；主键用 `uuid` path converter；统一尾斜杠。

**⑩ API Response Format——响应信封（p82–83）**：

```json
// 成功
{
    "data": { ... },
    "meta": { "page": 1, "page_size": 20, "total_count": 100 }
}
// 错误
{
    "error": {
        "code": "validation_error",
        "message": "Items list cannot be empty.",
        "details": { ... }
    }
}
```

通过 `common/exceptions.py` 的自定义异常处理器 + response wrapper 实现。

**⑪ Error Handling（p83–84）**：领域错误定义自定义异常类；注册自定义 DRF exception handler 统一格式化错误信封；除 re-raise/logging 外**禁止裸捕 `Exception`**；意外错误用 `logging.exception()`，预期内但值得注意的失败用 `logging.warning()`；**响应中绝不暴露堆栈或内部细节**。

![[Pasted image 20261106081616.png]]

**⑫ Authentication and Permissions（p84）**：token 认证（DRF TokenAuthentication 或 SimpleJWT）；自定义权限类放 `apps/<app_name>/permissions.py` 或 `common/permissions.py`；每个 view 显式权限；User 用内置或继承 `AbstractUser` 的自定义模型。

![[Pasted image 20261106081827.png]]

**⑬ Security Rules（p84–85）**——"non-negotiable"：
- **绝不硬编码 secrets/keys/tokens/密码**，全部经 python-decouple 从环境变量读取。
- 生产环境 `DEBUG = False`；校验清洗所有用户输入；保持 CSRF middleware 与 SecurityMiddleware 激活。
- 显式设置 `ALLOWED_HOSTS` 与 `CORS_ALLOWED_ORIGINS`，生产禁通配符。
- 数据库查询一律走 Django ORM；除非有书面性能理由才允许 raw SQL，且必须参数化。
- 生产设置 `SECURE_SSL_REDIRECT` / `SESSION_COOKIE_SECURE` / `CSRF_COOKIE_SECURE = True`。
- 部署前跑 `python manage.py check --deploy`。

![[Pasted image 20261106081819.png]]

**⑭ Database and Migrations（p85）**：模型变更后必跑 `makemigrations`；**提交前人工审查迁移文件**，绝不盲交自动生成的迁移；`RunPython` 仅限数据迁移且必须带 reverse 函数；**绝不修改/删除已应用到共享环境的迁移**；用 `db_index` / `unique` / 数据库约束在**数据库层**保证完整性；selectors 中用 `select_related` / `prefetch_related` 避免 N+1 查询。

![[Pasted image 20261106081808.png]]

**⑮ Testing（p85–86）**：pytest + pytest-django；factory_boy 生成测试数据（除非极简单，不用裸 `Model.objects.create()`）；测试文件结构镜像被测模块（`tests/test_models.py` 等）；每个 service 函数必须有**成功路径 + 至少一个失败/边界**用例；每个 API 端点必须覆盖状态码、响应结构、认证与权限强制；端点测试用 `APITestCase`，service/selector 单测用普通 `TestCase` 或 pytest 函数；**追求有意义覆盖率而非百分比指标**。
![[Pasted image 20261106081800.png]]

**⑯ Logging（p86）**：`logging` 模块，配置在 `config/settings/base.py`；每模块命名 logger：`logging.getLogger(__name__)`；级别：DEBUG 开发细节 / INFO 常规操作 / WARNING 可恢复问题 / ERROR 失败；**绝不记录敏感数据**（密码、token、PII）。

![[Pasted image 20261106081751.png]]

**⑰ Dependency Management（p86–87）**：`requirements/` 目录拆分 `base.txt / development.txt / production.txt`，后两者以 `-r base.txt` 开头；**所有依赖 pin 到精确版本**；无清晰理由不加依赖，内置方案够用就优先内置。
![[Pasted image 20261106081737.png]]

**⑱ AI Behavior Rules（p87）**：
- 不发明/幻觉 Django API、settings 或 DRF 特性；不确定是否存在就直说。
- 只用本文件定义的模式与约定。
- 新建 app 严格按上述目录结构。
- 修改现有代码前先读周边代码并匹配其风格。
- 需求含糊时**要求澄清而不是猜**。
- 优先简单可维护的方案而非聪明的抽象。
- 加依赖/middleware/signal 必须说明理由。
- 建议变更时解释它做什么、为什么必要。
![[Pasted image 20261106081731.png]]

**⑲ Things to Avoid（p87–88）**：过度工程（抽象/mixin/模式要等到解决真实重复问题）；不必要的第三方包；超 30 行的函数考虑拆分；前端关注点混入后端；**用 signals 写业务逻辑**（signals 只用于解耦的副作用，如缓存失效、审计日志——调用方应当知道的副作用就显式在 service 里调用）；`GenericViewSet` 或 router 魔法（显式 `APIView` 更清晰时）；跨端点响应结构不一致。

![[Pasted image 20261106081640.png]]

> [!note] skill 与短风格指南的本质区别
> 这个文件之所以详尽，是因为**有用的 skill 捕捉的不只是语法偏好，还有架构期望与决策规则**——它告诉 agent 如何思考这个项目、逻辑放哪、避开什么模式、偏好什么权衡。

> [!info] 建议复习原书图表：第 73–88 页 - SKILL.md 完整文件在编辑器中的展示（多页连续截图）
> 核心结论：一份生产级 [[SKILL.md]] 从 YAML frontmatter 到 Things to Avoid 共约 18 个规则区块，覆盖结构/编码/模型/服务层/序列化器/视图/URL/响应格式/错误/认证/安全/迁移/测试/日志/依赖/AI 行为/反模式——**宽度本身就是它的价值**；语料仅含文件文字内容，无额外图注。

### Why This Kind of Skill Is Useful——长 skill 文件的价值（p88）

没有可复用 skill 时，agent 会退回**技术上有效但与项目不一致**的通用框架模式。此类 skill 的四点收益：
- 减少生成代码间的**架构漂移**（architectural drift）
- 跨多个任务保持相同约定
- 帮助不同贡献者产出更兼容的结果
- 给 agent 一个特定技术域的可复用工作流

适用边界：本 skill 明确面向 Django 后端——在正确上下文中强大，但**不是无关项目的通用模板**。

### Restarting OpenCode to Detect the New Skill——重启检测新 skill（p89）

- 新建 skill 文件后，**当前会话可能不会立即检测到**——最简单的修复是重启让 OpenCode 重新扫描项目配置。
- 步骤：`Ctrl + C` 关闭当前会话 → 在项目目录重新启动 `opencode` → 确认新 skill 出现在可用 skills 列表 → 提交 prompt 前激活它。
- 之后的工作流变成：做 Django 项目时启用该 skill，让 OpenCode 遵循 SKILL.md 的约定而非仅靠通用默认值。

> [!info] 建议复习原书图表：第 89 页 - 重启后 OpenCode 的可用 skills 列表界面
> 核心结论：skill 的生效以**重启重扫描**为分界，激活入口在 skills 列表；语料此页仅有文字说明，界面图为编辑器/TUI 截图（语料无图注文字）。

### A Practical Way to Think About Guidance Layers——三层如何配合（p89）

实用心智模型：

| 机制 | 角色 | 存放内容 |
|---|---|---|
| [[AGENTS.md]] | 描述仓库本身 | 项目结构与组成 |
| instructions | 定义更宽泛的行为规则 | 全局行为约束 |
| [[Skills]] | 可复用的专门工作流 | 按域拆分的模块化指引 |

分层的好处：项目事实放一处、全局行为规则放另一处、领域工作流放模块化 skill 文件——**并非每条规则都该进 AGENTS.md**；随项目增长，关注点分离让系统更易维护、agent 更易持续遵循。

### Key Takeaway——本章要点（p89）

Agent 指引是高效使用 [[OpenCode]] 的核心部分：AGENTS.md 提供项目上下文，instructions 塑造更宽泛的行为，skills 提供相关时可激活的模块化可复用工作流。在 `.opencode/skills/django-backend-engineer/SKILL.md` 创建 skill 后，后续 prompt 更一致、更可预测、更贴合真实架构。

### 复习检查清单：Agent Instructions（章）

- [ ] 1. 指引文件被称为"转向系统"，它解决的四类常见问题分别是什么？
- [ ] 2. OpenCode 的三层指引机制是什么？各自适合放什么内容？
- [ ] 3. AGENTS.md 会从哪些位置加载？项目级与全局级各适合放什么？与 CLAUDE.md 的回退关系如何？
- [ ] 4. 所有适用的规则文件是如何进入上下文的（合并还是覆盖）？
- [ ] 5. 配置内 instructions 字段与 AGENTS.md 的定位差异是什么？举三条典型的 instructions 规则。
- [ ] 6. skill 的六个搜索路径分别是什么？为什么建议从项目级 skill 开始？
- [ ] 7. AGENTS.md 与 skill 在"内容何时到达模型"上的本质区别是什么？为什么说 skill 不用时零上下文成本？
- [ ] 8. 为什么 SKILL.md 的 description 字段是 agent 决定是否加载 skill 的唯一信号？新建 skill 后如何让它被检测到？
- [ ] 9. django-backend-engineer skill 中，业务逻辑、复杂查询、HTTP 处理分别应放在哪个文件？service 函数的三条核心规则是什么？
- [ ] 10. 该 skill 的安全规则中"non-negotiable"的条款有哪些（secrets、DEBUG、ORM、SSL 相关）？

---

## Vibe Engineering（p91）

> [!abstract] 本章主线
> 本章进入 Django 项目实施阶段，演示**从计划出发的受控工作流**：读 [[PLAN.md]] → 写 planning prompt（禁止写码）→ 回答澄清问题 → 确认最终计划 → 激活 [[Skills]] → 写 implementation prompt（逐任务、每步暂停复审）→ 处理 [[速率限制]] → 依次完成 Task 1–4 → 更新 PLAN.md。核心论点：**最好的 vibe engineering 是 guided engineering**——够灵活能快速推进，够结构能保持可靠。

### Starting from the Plan——从计划出发（p91）

- 动手改代码前，先把工作锚定在项目计划上：仓库里已有的 `PLAN.md` 定义了下一阶段工作。
- Phase 1 主题：**bug 修复与安全改进（Bug Fixes & Security）**——先稳定既有行为通常比在已知问题上叠新功能更有价值。

Phase 1 的四个任务（p92）：

| 任务 | 改动 | 原因 |
|---|---|---|
| 1.1 | 给 `accounts/views.py` 的 `edit_profile_view` 加 `@login_required` | 匿名用户当前会让 profile 编辑页崩溃 |
| 1.2 | `blog/views.py` 搜索结果按 `is_public=True` 过滤 | 搜索视图当前暴露私密帖 |
| 1.3 | 项目根创建 `requirements.txt`，pin `django==5.2.3` 唯一依赖 | 无依赖文件导致复现困难 |
| 1.4 | `MyProjects/settings.py` 用 `os.environ.get()` 读 `SECRET_KEY` | 密钥进 [[环境变量]]，当前 key 保留为本地开发回退 |

四个都是小而隔离的改动——正是逐步实施工作流的理想对象。

> [!info] 建议复习原书图表：第 92 页 - 编辑器中打开的 PLAN.md（Phase 1 内容）
> 核心结论：[[PLAN.md]] 是实施的单一事实来源，Phase 1 四任务各有明确目标文件与动机；语料此页仅有文字转述（"As shown above"），图形为文件内容截图。

![[Pasted image 20261106082421.png]]
### Writing a Planning Prompt——编写规划提示词（p93）

即使计划已存在，让 agent 在实施前**先审阅**仍是有价值的——目标不是生成代码，而是确认 AI 理解范围、尽早暴露歧义。

好的 planning prompt 要求 OpenCode：
1. 读 PLAN.md
2. 对齐做法
3. 在做任何修改前先提出澄清问题
4. **显式禁止在此阶段写码**——例如以这句结尾："Don't write any code until I say we're good to go."

> [!note] 为什么最后一句重要
> 它把控制权留在开发者手里：agent 可以分析、质疑、细化计划，但在获得批准前**不开始改文件**。

提交 planning prompt 后 OpenCode 提出的典型澄清问题（p93）：
- **搜索页行为**：`/search/` 无查询参数加载时，应显示所有公开帖，还是等用户输入词条后才显示？→ 推荐选择**显示所有公开帖**：保留"浏览+搜索"式行为，同时修复隐私问题。
- **环境变量命名**：secret key 用 `DJANGO_SECRET_KEY`（清晰合理的选择）。
- **范围纪律**：若 agent 建议扩大范围（例如把 `DEBUG` 也移入环境变量），除非有强理由，**遵守计划、不扩大任务**。

> [!info] 建议复习原书图表：第 93 页 - OpenCode 提出搜索页行为澄清问题的交互界面
> 核心结论：澄清问题把实现决策**前置到改文件之前**公开化，推荐答案选"显示全部公开帖"以兼顾浏览体验与隐私修复；语料仅含文字描述，图形为 TUI 交互截图（无图注文字）。

![[Pasted image 20261106082715.png]]

### Confirming the Finalized Plan——确认最终计划（p94）

澄清问题解决后，OpenCode 以更具体的形式复述实施计划——把高层路线图变成**绑定具体文件与变更的任务清单**。此时范围已显式化：
- 每个任务有目标文件
- 每个改动都窄幅定义
- **不需要迁移（no migrations required）**
- **不引入新依赖**

> [!tip] 计划先行工作流的主要优势
> 在第一次编辑发生之前就消除了歧义。

### Activating the Right Skill——激活正确的 skill（p94）

进入实施前，让 agent 在正确的约定下工作：本项目对应的 skill 是 `django-backend-engineer`，激活后 OpenCode 获得编码风格、项目约定与后端最佳实践的更具体期望。

> [!warning] 容易被忽略的一步
> 让 agent 改 Django 代码库时，**应加载 Django 专属指引而非仅靠通用默认值**——这一步很小但很关键。

> [!info] 建议复习原书图表：第 94–95 页 - skill 激活界面（skills 列表中选择 django-backend-engineer）
> 核心结论：skill 激活发生在实施 prompt 之前，是"计划确认 → 激活约定 → 执行"链条的中间环节；语料此两页为文字叙述，图形为 TUI 列表截图。

![[Pasted image 20261106083345.png]]

### Writing the Implementation Prompt——编写实施提示词（p95）

实施 prompt 应比"把所有事都做了"式请求更受约束。目标：agent 按顺序逐个任务执行，**每个任务后暂停等待复审**。原书给出的 prompt 原文：

```text
Now let's implement it. Work through tasks one at a time, in order. For each task: 
implement the change, explain what you did and why, then wait for my 
confirmation before moving to the next one. Do not batch them all together.
```

这个 prompt 同时做到三件事：
1. **强制任务顺序**（enforces task order）
2. **要求解释而非静默修改**（requires explanation, not silent edits）
3. **阻止批量执行**（prevents batching），保持复审可控

> [!warning] 为什么禁止批量
> agent 一次性做四个无关改动时，复审变难、回滚变乱。一次一任务短期更慢，但**通常更安全、更易管理**。

### Handling Rate Limits During Implementation——处理速率限制（p96）

- 触发条件：更大的 prompt、skill、重上下文会话。本例中 `django-backend-engineer` skill 文件相当大，请求会消耗大量输入 token；使用 **Claude Opus 4.6**（原书所用模型）时，模型有**每分钟输入 token 上限**，可能触发临时限流（temporary throttle）。
- 解决方案：**等待约 40–50 秒**让请求继续——这不一定意味着出了问题，只是基于 token 的吞吐量限制是常态。

> [!note] 心态要点
> 在 agentic coding（尤其搭配更丰富的上下文与可复用 skills）中，偶发限流是**实际约束而非异常故障**——理解这点能减少挫败感。

### Executing Phase 1 One Task at a Time——逐任务执行 Phase 1（p96）

#### Task 1: Protect the Profile Edit View——保护 profile edit view（p97）

- 改动：给 `accounts/views.py` 的 `edit_profile_view` 加 `@login_required` 装饰器。
- 目的：匿名用户不应能到达一个**假定已认证用户存在**的 profile 编辑视图。
- agent 完成后会解释改了什么，并确认没有引入无关编辑。
- 复审动作：在编辑器中打开文件，确认装饰器**恰好出现在预期位置**。

> [!note] 复审习惯
> 即便是简单改动也要检查——这强化了"AI 生成的编辑在工作流继续前应被检视"的习惯。

> [!info] 建议复习原书图表：第 97 页 - Task 1 完成后 agent 的解释输出与代码 diff 展示
> 核心结论：一次一任务 + 改后解释 + 人工在编辑器确认装饰器位置，构成最小可行的复审闭环；语料为文字叙述，图形为 TUI/编辑器截图（无图注文字）。

![[Pasted image 20261107084224.png]]
#### Task 2: Restrict Search Results to Public Posts——搜索限公开帖（p97）

- 改动：`blog/views.py` 中把 `Post.objects.all()` 替换为 `Post.objects.filter(is_public=True)`。
- 目的：堵上隐私缺口——没有该过滤时，搜索页可能暴露本应保持私密的帖子。
- 定位：**小代码改动 + 大安全影响**的典型例子；实现简单，但背后的推理重要：**搜索功能应与应用其余部分遵守相同的可见性规则**。

#### Task 3: Add a requirements.txt File——添加 requirements.txt（p97–98）

- 改动：项目根创建 `requirements.txt`，内容 pin `django==5.2.3`。
- 目的：更多是**项目可靠性**而非运行时行为——没有依赖文件，克隆仓库的人无从知道项目期望哪个 Django 版本，造成可避免的安装摩擦与版本不匹配风险。
- 收益：项目更易复现、更易上手。

#### Task 4: Move SECRET_KEY to an Environment Variable——SECRET_KEY 进环境变量（p98）

- 改动：更新 `MyProjects/settings.py`，`SECRET_KEY` 改用 `os.environ.get()` 读取。
- 策略：当前 key 保留为本地开发回退值；生产环境通过 `DJANGO_SECRET_KEY` 供给。
- 定位：**务实的渐进式改进**——向更安全的 secret 处理迈进，而不强迫在同一阶段做更复杂的配置大改。
- 因为该任务触碰配置，**孤立地复审它**（而非混在一批无关编辑里）正体现逐步工作流的价值。

> [!info] 建议复习原书图表：第 98 页 - Task 4 后 settings.py 中 SECRET_KEY 的改动展示
> 核心结论：`os.environ.get("DJANGO_SECRET_KEY", "<原key回退>")` 的写法实现"生产走环境变量、本地开发零配置"的平滑过渡；语料仅文字描述，图形为编辑器截图。

### Reviewing the Completed Phase——复审完成的阶段（p98）

四个任务全部实施并确认后，OpenCode 更新 [[PLAN.md]]：
- 把 Phase 1 各项标记为 done
- 追加 changelog 条目，让计划文档保持最新

> [!note] PLAN.md 的角色转变
> 它不再只是路线图，而是**已完成工作的活记录（living record）**——计划与实施保持对齐。

agent 还会提示 Phase 2 随时可以继续。留在同一会话做后续工作的实际好处：**部分上下文可能仍被缓存**，可降低后续 prompt 的 token 消耗（p99）。

> [!info] 建议复习原书图表：第 98–99 页 - 更新后的 PLAN.md（Phase 1 打勾 + changelog）
> 核心结论：阶段收尾动作 = 标记完成 + 写 changelog，让 PLAN.md 成为可信的进度事实源；语料为文字转述，图形为文件截图。

### Why This Workflow Matters——为什么这个工作流重要（p99）

本章名为 Vibe Engineering，但真正的教训不是即兴发挥，而是**把动力与结构结合起来**。高效的 OpenCode 实施工作流：

```text
review the plan first                ← 先审计划
ask clarifying questions before coding ← 写码前先问澄清
confirm the final scope              ← 确认最终范围
activate the relevant skill          ← 激活相关 skill
implement one task at a time         ← 一次一个任务
review each change before continuing ← 每步改后复审
update the plan when the phase is complete ← 阶段完成更新计划
```

> [!abstract] 金句
> **最好的 vibe engineering 是 guided engineering**：灵活到能快速推进，结构化到能保持可靠——避免"让 AI 一把梭"式混乱。

### Key Takeaway——本章要点（p99–100）

OpenCode 中的 vibe engineering 最好锚定在清晰计划与受控执行循环上：从审阅 PLAN.md 开始，让 agent 提澄清问题、确认最终范围、激活正确 skill，然后逐任务实施并在每步后复审。这样既保持开发者控制权，又享受 AI coding agent 的速度。

### 复习检查清单：Vibe Engineering（章）

- [ ] 1. Vibe Engineering 工作流的七个步骤按顺序是什么？
- [ ] 2. planning prompt 的四项要求是什么？为什么必须以"禁止写码"的句子结尾？
- [ ] 3. `/search/` 无查询时推荐显示什么？理由是什么？
- [ ] 4. agent 建议把 DEBUG 也移入环境变量时，正确的处理原则是什么？
- [ ] 5. 确认后的计划明确了哪四个范围事实（文件、改动、迁移、依赖）？
- [ ] 6. implementation prompt 原文做到的三件事是什么？为什么"阻止批量"尤其重要？
- [ ] 7. 速率限制的触发原因与推荐处理方式（等待多少秒）是什么？
- [ ] 8. Task 1–4 各自的具体代码改动是什么？Task 4 采用了什么回退策略？
- [ ] 9. 阶段完成后 OpenCode 对 PLAN.md 做了哪两件事？留在同一会话继续 Phase 2 有什么好处？
- [ ] 10. "最好的 vibe engineering 是 ___ engineering"，如何理解这句话？

---

## Applied Challenge（p101）

> [!abstract] 本章主线
> 本章把工作流推进到 Phase 2 的任务 2.1「Post detail view」：先批判性读题、识别隐藏假设（slug 字段、views 计数器是否存在），再交给 [[Plan Agent]] 检查代码库并提出 **4 个澄清问题**，确认实施计划后切换 [[Build Agent]] 执行，最后让 agent 生成 [[README.md]]。核心方法论：**plan first, build second**。

### The Challenge——挑战任务（p101）

Phase 1 已完成，进入 **Phase 2: Core Feature Completion**。本章挑战是 PLAN.md 中的任务 2.1「Post detail view」，共六项要求：

1. 新 URL 模式：`/post/<slug>/`
2. 新视图：`blog/views.py` 中的 `post_detail_view`
3. 新模板：`blog/post_detail.html`
4. 每次访问递增 `Post.views` 计数器
5. 按 `is_public=True` 过滤，私密帖返回 404
6. 把搜索结果链接从 `#` 改为指向新视图

紧凑的功能需求，却横跨**路由、视图、模板、可能还有数据库模型**——正是 agentic coding 纪律的好练习。

### Reading the Task Critically——批判性读题（p102）

常见错误：把任务清单直接粘贴进 prompt，假设模型能正确推断一切——实践中常导致**不完整或有风险的改动**。

更好的做法：审视需求，问"**要让此任务可行，代码库里必须已经存在什么**"。

#### Does the Model Support a Slug Field?——模型有 slug 字段吗（p103）

- URL 是 `/post/<slug>/`，立即引出关键问题：`Post` 模型是否已有 `slug` 字段？
- 若**没有**：这就不只是视图/模板任务，而是**模型变更 → 需要迁移**；且若库中已有帖子数据，还需为存量行填充 slug 的策略——URL 依赖 slug，不能留空。
- 这类问题必须在实施前、而不是 agent 已开始改文件后发现。

#### Does the Model Support a Views Counter?——模型有 views 计数器吗（p103）

- 同样逻辑适用于 `Post.views`：字段已存在 → 任务主要是更新视图逻辑；不存在 → 又是一次模型变更 + 迁移，且字段需合理默认值（如 0）保证存量行有效。

> [!note] 为什么这很重要
> 这些问题看似小，却**决定实现的形状**——"只是加个详情页"的任务在底层模型缺字段时会迅速变成数据库变更。agentic coding 最重要的习惯之一：**先检查代码库、识别隐藏依赖，然后再让 AI 规划或构建**。

### Recommended Approach——推荐方法（p103）

不急于代码生成，像谨慎的工程师使用强大工具那样使用 OpenCode：**收集上下文 → 澄清假设 → 再执行**。好的工作流（p104）：

1. 打开 OpenCode，审阅任务需求
2. 检查代码库当前状态
3. 判断是否需要模型变更或迁移
4. 写码前列出实施大纲
5. 优先选择**保护现有可用系统**的最安全路径

### Switching to the Plan Agent——切换到 Plan Agent（p104）

第一步：把 OpenCode 从 build agent 切换到 **plan agent**——因为任务仍有不确定性，而 plan agent 的设计就是**先分析后编辑**。操作：打开 agent 选择菜单，选择 plan agent。Plan 模式下 OpenCode 专注分析与提案，不直接实施。

> [!info] 建议复习原书图表：第 104 页 - OpenCode 的 agent 选择菜单（切换到 Plan Agent）
> 核心结论：Plan/Build 双 agent 分工是本章方法论的基础——**分析归 Plan、编辑归 Build**；语料含操作文字描述，图形为 TUI 菜单截图（无图注文字）。

### Prompting the Plan Agent——给 Plan Agent 写提示词（p105）

原书 prompt 原文：

```text
Read Plan.md, focus on task 2.1 Look at the Post model in 
blog/models.py, the search view and template, and also any base 
templates the project uses. Tell me what currently exists and what 
needs to change. Ask me about anything that is unclear!
```

这个 prompt 的三个优点：
1. 把 agent 指向计划文档
2. 把代码库检查**收窄到相关文件**
3. 显式邀请澄清问题，而非过早实施

> [!tip] 效率细节
> prompt **不粘贴 PLAN.md 全文**——让 agent 直接读文件更高效；必要时也可只粘贴相关任务小节。

### Answering Clarifying Questions——回答四个澄清问题（p105）

读代码库后，plan agent 带回四个关键问题：

#### 澄清问题 1: View Counter Behavior——浏览计数行为（p106）

**问**：views 字段应每次页面加载（含刷新）都递增，还是每会话只计一次？
**答**：选**每次加载都递增**——实现直接，且避免引入任务并不要求的会话跟踪逻辑。

#### 澄清问题 2: Template Content——模板内容（p106）

**问**：详情页应展示多少信息？
**答**：选**完整内容 + 元数据**——页面显示标题、作者、日期、正文与浏览计数。

#### 澄清问题 3: Content Rendering——内容渲染（p106）

**问**：`post.content` 是纯文本，模板应保留换行（Django 的 `linebreaks` 过滤器）还是原样渲染？
**答**：选 **`linebreaks`**——无需更丰富的格式支持就能让内容在 HTML 中可读。

#### 澄清问题 4: Access Control——访问控制（p106）

**问**：详情页要求登录还是公开？
**答**：博客帖子定位为公开可访问，**不加登录要求**。

> [!note] 规划的价值再证
> 原始任务清单并没有明确回答这四个问题，但**实现仍然依赖它们**——这就是"规划先行"的意义。

> [!info] 建议复习原书图表：第 105–106 页 - Plan Agent 提出的澄清问题与选项界面
> 核心结论：四个澄清问题分别敲定**计数语义、信息密度、文本渲染方式、访问策略**——全部是任务清单未写明但实现必需的决策；语料含问题全文文字，图形为 TUI 交互截图（无图注文字）。

### Reviewing the Implementation Plan——审阅实施计划（p107）

澄清解决后，plan agent 生成具体实施计划——**关键发现：无需模型变更，因此无需迁移**，任务比表面看起来更小。计划含四个具体步骤：

1. **`blog/views.py` 添加 `post_detail_view`**：从 `django.db.models` 导入 `get_object_or_404` 与 `F`；视图函数按 slug 取公开帖，用 `F('views') + 1` **原子递增**浏览计数，渲染详情模板。
2. **`blog/urls.py` 添加路由**：以 `post_detail` 名称注册 `post_detail_view` 的 path，且**必须排在 catch-all index 路由之前**。
3. **创建 `blog/templates/blog/post_detail.html`**：继承 `base.html`，页面标题设为帖子标题，显示标题、作者、发布日期、正文与浏览计数。
4. **修复 `blog/templates/blog/search.html` 的搜索结果链接**：把占位 `#` 替换为 `{% url 'post_detail' post.slug %}`。

> [!warning] 两个实现细节考点
> ① `F('views') + 1` 是**数据库端原子自增**，避免读-改-写竞态；② 路由顺序——具体路由必须在 catch-all 之前，否则永远不会匹配。

> [!info] 建议复习原书图表：第 107–108 页 - Plan Agent 输出的四步实施计划
> 核心结论：一份好计划的价值在于**排除项**同样明确（无模型变更、无迁移），并给出每步的目标文件与关键实现手法（F 表达式、路由顺序）；语料含计划全文文字，图形为 TUI 输出截图。

![[Pasted image 20261107085717.png]]
### Switching to the Build Agent——切换到 Build Agent（p108）

计划确认后，从分析转入实施：切回 **build agent**（Build 模式负责实际编辑文件）。prompt 原文：

```text
Good plan. Now use it and start implementing the changes, and update 
the PLAN.md file.
```

这个 prompt 刻意简单——**重思考已在 Plan 模式完成**，build agent 只需专注执行。它随后按计划改动相关文件，并更新 PLAN.md 把任务 2.1 标记为完成。

### Creating a README File——生成 README（p108）

详情视图实现后的收尾任务：为项目生成 `README.md`。prompt 原文：

```text
Now create a README.md file explaining the project briefly. Also 
include setup process and development environment configuration.
```

生成的 README.md 包含的板块（p109）：
- **项目描述**：Django 应用及其用途的简短说明
- **技术栈**：Python 3.11、Django 5.2.3、SQLite3、Bootstrap 5.3.3（CDN）
- **功能**：认证、profile、公开/私可见性的博客帖、浏览计数、搜索、联系表单、登录保护的 dashboard
- **安装步骤**：创建虚拟环境 → 安装依赖 → 应用迁移 → 创建 superuser → 运行开发服务器
- **环境变量**：`DJANGO_SECRET_KEY` 配置

> [!tip] AI agent 的能力边界提醒
> AI coding agent **不限于代码生成**——也能产出提升开发者体验的项目配套工件（文档等）。

> [!info] 建议复习原书图表：第 108–109 页 - Build Agent 执行改动与生成的 README.md
> 核心结论：Build 阶段 prompt 只需"执行 + 更新 PLAN.md + 生成文档"，产出横跨代码与文档工件；语料含 README 板块文字列表，图形为 TUI/编辑器截图（无图注文字）。

### Why This Workflow Works——工作流为何有效（p109）

可复现的 [[Agentic Coding]] 模式：

```text
read the task critically before prompting       ← 先批判读题
identify hidden assumptions in the requirements  ← 识别隐藏假设
use the plan agent to inspect the codebase and ask questions ← Plan Agent 检查+提问
resolve ambiguities before implementation        ← 实施前解决歧义
switch to the build agent only when the scope is clear ← 范围清晰才切 Build
update project documentation as part of the work ← 文档更新算工作的一部分
```

该序列降低错误假设、不必要迁移与不完整实现的风险；且因为计划在代码改动前已显式化，**AI 的工作更容易复审**。

### Key Takeaway——本章要点（p110）

看似简单的功能也可能涉及关于模型、路由、模板与数据处理的隐藏决策。最可靠的 OpenCode 工作流是 **plan first, build second**：让 plan agent 检查代码库、回答它的澄清问题、确认实施路径，然后再交给 build agent——这一步通常带来更安全的改动、更干净的 prompt 与更好的结果。

### 复习检查清单：Applied Challenge（章）

- [ ] 1. 任务 2.1 的六项要求分别是什么？它横跨了哪几层技术关注点？
- [ ] 2. 读题时发现的两个"隐藏假设"是什么？它们分别会把任务变成什么样的更大改动？
- [ ] 3. 如果 Post 模型没有 slug 字段且库中已有帖子，还需要什么额外策略？
- [ ] 4. 推荐方法的五步工作流是什么？"最安全路径"指什么？
- [ ] 5. 为什么先切 Plan Agent 而不是直接让 Build Agent 写码？给 Plan Agent 的 prompt 有哪三个优点？
- [ ] 6. 四个澄清问题分别是什么？各自选定的答案与理由是什么？
- [ ] 7. 实施计划的四个步骤是什么？为什么说"无模型变更"是关键发现？
- [ ] 8. `F('views') + 1` 的作用是什么？路由顺序有什么要求？
- [ ] 9. 切回 Build Agent 用的 prompt 是什么？为什么刻意保持简单？
- [ ] 10. 生成的 README.md 包含哪五个板块？这说明了 AI agent 的什么能力边界外延？
- [ ] 11. "Why This Workflow Works" 的六步模式按顺序是什么？

---

## Local Models（p111）

> [!abstract] 本章主线
> 本章讲 OpenCode 最灵活的部署选项——[[本地部署]]模型：为什么用（隐私/离线/成本/实验）、硬件期望、安装 [[Ollama]]、下载 Gemma 4 e4b 模型、启动本地 server（127.0.0.1:11434）、用 `config.json` 把 OpenCode 指向本地端点、以及小模型的真实局限。核心观点：**OpenCode 是工作流层而非模型本身**——换后端不换纪律。

### Why Use a Local Model——为什么用本地模型（p111）

此前的workflow聚焦托管（hosted）提供商——对多数开发者是最实际的起点（云模型更易访问、通常更强）。本地模型解决的是**另一类问题**：

| 需求 | 本地模型如何满足 |
|---|---|
| 控制 prompt 与代码的处理位置 | 全部在本机计算 |
| 不依赖外部 API | 断网/离线可用 |
| 低成本实验 | 无按 token 计费 |
| 隐私优先的本地开发 | 代码不出机器 |

OpenCode 对此支持良好，因为它**把模型当作可配置后端**——provider 换了，工作流保持熟悉。

### Hardware Expectations——硬件期望（p111）

> [!warning] 原书给出的数值（如实照录）
> - **8–16 GB RAM + 约 8 GB 独立显存（VRAM）**：能跑**较小模型**——轻量编码任务、短 prompt、基础实验可能够用。
> - 日常开发（更大上下文窗口、更强推理性能）：**建议更强硬件**。
> - **64–128 GB RAM + 大得多 GPU 显存预算**（p123）：更大本地模型才现实。
> - 本地模型的有用程度**随系统内存与 GPU 内存增加而显著提升**——本地部署不只是软件决策，更是硬件权衡。原书未给出除上述区间外更精确的数值。

### Installing Ollama——安装 Ollama（p112）

本地模型需要本地模型运行器（runner），本章用 [[Ollama]]——在机器上下载并服务开放模型的简单方式。

安装步骤（Windows）：
1. 访问官网 https://ollama.com/ ，复制 PowerShell 安装命令或直接下载安装器。
2. 安装完成后打开终端，运行：

```bash
ollama
```

安装成功则打开交互菜单；按 `Esc` 退出菜单。

> [!info] 建议复习原书图表：第 112–113 页 - Ollama 官网首页与 `ollama` 命令的交互菜单
> 核心结论：Ollama 的安装入口是官网一键命令，装完用裸 `ollama` 命令验证并进入交互菜单；语料仅含文字步骤，图形为网页/终端截图（无图注文字）。

3. 再运行查看可用命令：

```bash
ollama help
```

最重要的命令之一是 `pull`——把模型下载到本机。

> [!info] 建议复习原书图表：第 114 页 - `ollama help` 的命令列表输出
> 核心结论：`pull`（下载模型）是接 OpenCode 前唯一必须掌握的核心命令；语料仅含文字说明，图形为终端输出截图。

### Browsing Available Models——浏览可用模型（p114）

选模型的原则：**最好的模型不是最大的那个，而是你的硬件能可靠运行的那个**。

- 在 Ollama 网站打开 Models 板块，按热度或能力排序筛选。
- 本章选定 **Gemma 4**：有多种尺寸可选，是"模型选择取决于硬件约束"的好例子。
- 采用 **e4b 变体**：足够有用，同时对中端机器仍现实（相比大得多的选项）。

> [!warning] 模型名称如实照录
> 原书全章使用 "Gemma 4" / `gemma4:e4b` 的写法（p115 起，包括配置中的 `ollama/gemma4:e4b`），笔记按原文照录，不做更正。

### Downloading the Model——下载模型（p115）

```bash
ollama pull gemma4:e4b
```

让 Ollama 抓取 Gemma 4 e4b 并存到本地。下载需几分钟（取决于模型大小与网速）；完成后模型即可从本机提供服务。

> [!info] 建议复习原书图表：第 115–116 页 - `ollama pull gemma4:e4b` 的下载进度输出
> 核心结论：`pull` 完成即模型落地本机，接下来只差启动 server；语料仅含文字说明，图形为终端进度截图（无图注文字）。

### Starting the Ollama Server——启动本地服务器（p116）

下载只是设置的一部分，要让 OpenCode 使用模型，还需 Ollama 以**本地服务器**方式运行：

```bash
ollama serve
```

- 若报错"Ollama 图形应用已在运行"：**关闭该图形应用后重试**。
- 启动成功的标志：终端显示日志输出，Ollama 报告监听地址：

```text
127.0.0.1:11434
```

- 日志还可能显示检测到的 GPU 硬件与可用 VRAM。

该输出的两个意义（p117）：
1. 确认**本地 API 可用**
2. 确认**是否启用了 GPU 加速**——对本地编码工作流，GPU 加速对响应速度影响巨大。

> [!info] 建议复习原书图表：第 116–117 页 - `ollama serve` 启动日志（监听地址与 GPU 检测信息）
> 核心结论：`127.0.0.1:11434` 是后续 OpenCode 配置 `baseURL` 的依据，GPU 检测行决定体验上限；语料含关键文字（监听地址），图形为终端日志截图。

### Verifying the Model with Ollama Chat——用 Ollama Chat 验证模型（p117）

接 OpenCode 前先单独验证模型——**把本地模型设置与 OpenCode 配置步骤隔离**，出问题时好定位。

步骤：
1. 保持 server 在原终端运行，**开第二个终端窗口**，运行 `ollama`，选择 "Chat with a model"（只装了一个模型时可能自动连接）。
2. 试一个简单 prompt：

```text
Hey, who are you?
```

3. 模型有回应 → 本地设置正常工作，问题不在 Ollama 本身，可进入 OpenCode 集成。
4. 测试完 `Ctrl + D` 退出聊天，必要时再用 `Ctrl + C`。

> [!info] 建议复习原书图表：第 117–118 页 - Ollama 交互式聊天界面（模型回答 "Hey, who are you?"）
> 核心结论：先独立验证再集成，是排查"模型问题还是配置问题"的隔离手段；语料仅含文字步骤，图形为终端聊天截图（无图注文字）。

### Configuring OpenCode to Use Ollama——配置 OpenCode 接 Ollama（p118）

目标：OpenCode 的请求不再发往托管提供商，而是发往本机运行的 Ollama server。

配置文件位置（Windows，p118）：`Win + R` 打开运行对话框，导航到 OpenCode 配置目录：

```text
C:\Users\<USERNAME>\.config\opencode
```

> [!warning] 路径写法勘误（按原书说明如实标注）
> 语料 p118 原文显示为 `C:\Users\.config\opencode`，紧接一句 "Replace <USERNAME> with your actual Windows username"——即完整路径应为 `C:\Users\<你的用户名>\.config\opencode`（PDF 提取丢失了尖括号占位符）。照原书说明理解即可。

在该文件夹内创建 `config.json`，粘贴以下配置（p119–120 原文）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/gemma4:e4b",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://127.0.0.1:11434/v1"
      },
      "models": {
        "gemma4:e4b": {
          "name": "gemma4:e4b",
          "reasoning": true,
          "tools": true
        }
      }
    }
  }
}
```

> [!warning] JSON 注释说明
> 原书该配置中各字段后带有 `// 注释`（如 "// The specific model to be used"）用于讲解；**标准 JSON 不支持注释**，实际保存时应去掉，此处略去注释以保证可直接使用。

该配置完成的三件事（p120）：
1. 激活模型设为 `ollama/gemma4:e4b`
2. 把 OpenCode 指向本地端点 `http://127.0.0.1:11434/v1`
3. 为该模型启用 reasoning（推理）与 tools（工具调用）支持

这些字段缺一不可：OpenCode 需要 **provider 定义 + 精确模型映射**才能把本地 server 当作可用后端。

**OpenCode Insight：OpenCode 如何与 provider 通信（p120–121）**

- 该配置形状对 OpenCode 全部 **75+ providers** 通用，两块内容在做工：
  - **provider 块**：在自选 key（此处 `ollama`）下声明条目，指向正确的 SDK 与端点。`npm` 字段选择会讲该 provider 协议的 AI SDK 包；`@ai-sdk/openai-compatible` 适用于**任何暴露 OpenAI 风格 HTTP API 的后端**——正是 Ollama 服务的形态。`options.baseURL` 是请求发送地：指向 `http://127.0.0.1:11434/v1` 即告诉 OpenCode 调用本机而非托管 API。
  - **顶层 `model` 字段**：选默认模型，值格式为 `<provider-key>/<model-name>`，故 `ollama/gemma4:e4b` = "使用我们在上面定义为 ollama 的 provider 里名为 gemma4:e4b 的模型"。随时可用 TUI 的 `/models` 覆盖，无需改文件。
- 理解此布局后，换别的本地后端（**LM Studio、vLLM 或任何 OpenAI 兼容 server**）只是改 `baseURL` 与模型名——**其余 OpenCode 工作流完全不变**。

官方文档：Providers（https://opencode.ai/docs/providers）

**关键字段速查（p121）：**

| 字段 | 值 | 含义 |
|---|---|---|
| `model` | `ollama/gemma4:e4b` | 默认使用的 provider 与模型 |
| `baseURL` | `http://127.0.0.1:11434/v1` | 本地 Ollama API 地址 |
| `reasoning` | `true` | 视该模型具备推理能力 |
| `tools` | `true` | 视该模型具备工具调用能力 |

> [!info] 建议复习原书图表：第 119–121 页 - config.json 全文及其逐字段讲解
> 核心结论：**provider 块（协议 SDK + baseURL）+ 顶层 model（provider/model 命名约定）** 两件套是 OpenCode 一切 provider 配置的通用骨架；语料含配置全文文字，图形为编辑器截图。

### Launching OpenCode with the Local Model——用本地模型启动 OpenCode（p121）

Ollama 在服务模型、配置文件已保存后，正常启动 OpenCode：

```bash
opencode
```

一切正确时，OpenCode 检测到本地模型并把 **Ollama 显示为激活的 provider**——此时编码工作流用的是完全托管在自己机器上的模型。

测试连接的简单 prompt（p122）：

```text
Create a hello world program in Python.
```

模型返回代码 → 集成成功。这是本章的关键里程碑：**OpenCode 运行在自托管本地后端上，而非付费外部服务**。

> [!info] 建议复习原书图表：第 122 页 - OpenCode 以 Ollama 为激活 provider 的 TUI 界面
> 核心结论：界面中 Ollama 出现在 provider 位置即标志本地后端接管成功；语料仅含文字描述，图形为 TUI 截图（无图注文字）。

### Practical Limits of Smaller Local Models——小模型的实际局限（p122）

本地模型有用，但**不自动等价于顶级托管模型**——尤其在消费级硬件上跑小变体时：

| 小本地模型通常够用 | 通常吃力 |
|---|---|
| 短代码片段 | 大型多文件改动 |
| 简单文件生成 | 跨代码库的长上下文推理 |
| 轻量重构 | 多步骤间保持一致性 |
| 基础解释 | 更高质量的长文本生成 |

这不妨碍其价值：**私有实验、快速脚本、低风险编码任务**可能完全够用；大型实施工作仍建议更强的托管模型。更强机器（64–128 GB RAM + 更大 GPU 显存）上更大本地模型更现实；随硬件进步，本地与托管工作流的差距在缩小（p123）。

### Local Models in an Agentic Workflow——本地模型与 agentic 工作流（p123）

本章强化全书的一个观点：**OpenCode 是工作流层，不是模型本身**——后端变了，同样的 agentic 习惯照样适用。好的本地工作流仍然受益于全书实践：
- 先初始化项目（/init）
- 实施前先规划
- 保持权限与复审机制
- 把模型选择当作工程设置的一部分

> [!note] 核心结论
> 换本地模型改变的是**部署模式**，不改变对**纪律化 prompting、范围受控的任务、人工复审**的需求。

### Key Takeaway——本章要点（p124）

通过 [[Ollama]] 接入本地模型后，OpenCode 可以不依赖外部 provider 在自己机器上跑 AI 编码工作流。流程六步：安装 Ollama → 下载模型（如 `gemma4:e4b`）→ 启动本地 server → 在 Ollama chat 验证模型 → 配置 OpenCode 使用 Ollama 端点 → 启动 OpenCode 测试连接。本地模型在隐私、控制与成本上有实际优势；全书核心思想不变：**agentic coding 在速度与结构配对时效果最好**。

### 复习检查清单：Local Models（章）

- [ ] 1. 本地模型的四类典型需求是什么？OpenCode 为什么对此支持良好？
- [ ] 2. 原书给出的硬件期望三档数值分别是什么（入门/日常/大模型）？
- [ ] 3. 安装 Ollama 后如何验证？`ollama`、`ollama help` 分别做什么？
- [ ] 4. 本章选择的模型与变体是什么？选型原则是什么？
- [ ] 5. 下载模型的命令是什么？启动 server 的命令是什么？监听地址是多少？
- [ ] 6. `ollama serve` 报"图形应用已在运行"时怎么办？启动日志确认了哪两件事？
- [ ] 7. 为什么要先用 Ollama chat 单独验证模型？测试 prompt 与退出快捷键是什么？
- [ ] 8. `config.json` 的四个关键字段及值是什么？`model` 字段的命名约定 `<provider-key>/<model-name>` 如何理解？
- [ ] 9. `npm` 字段的 `@ai-sdk/openai-compatible` 适用于什么？换 LM Studio/vLLM 需要改什么？
- [ ] 10. 小本地模型"够用"与"吃力"的场景各有哪些？"OpenCode 是工作流层而非模型"如何理解？
- [ ] 11. 本地工作流仍应保留的四项全书实践是什么？

---

## Closing Words（p125）

> [!abstract] 本章主线
> 收官章：盘点你获得的能力（探索陌生代码库、动手编程直觉、以及隐技能"品味/taste"），给出后续路径（打磨指引习惯、读官方文档、加入社区），并以"agentic coding 不是交出思考，而是学会用更好的工具思考"作结。

### What you Accomplished——你完成了什么（p125）

读完本书不只是完成一套教程，而是**为一种新的工作方式打下地基**：
- **探索陌生代码库的信心**：读结构、追踪行为、定位该改的文件、用 agent 加速探索而非取代判断——项目越大该技能越值钱。
- **动手编程直觉与系统思维**：真实项目不是孤立技巧的集合，而是系统；你练习了把碎片连起来思考。
- **品味（taste）这一隐技能**：开始察觉 agent 回应何时太宽泛、太字面、太冒险或出奇有用；知道何时要计划、何时要实施、何时收窄范围、何时亲自下场。

### Where to go From Here——接下来去哪（p125）

- **打磨 prompting 与指引习惯**：写更清晰的项目级指引、更强的任务边界、更好的复审清单——目标不是更快拿到代码，而是**产出你可信任的代码的可复现协作风格**。
- **精读官方文档**：https://opencode.ai/docs ——教程给了实践路径，文档帮你深化理解、发现未用过的功能、构建更高级工作流。
- **加入社区**：https://opencode.ai ——看别人如何组织 prompt、使用 agent、解决真实问题；"大家仍在共同摸索"本身就是常态。
- **持续学习资源**：Zenva Academy（https://academy.zenva.com），300+ 课程、40+ 策划 Learning Pathways（原书 p126 数据）。

### A Final Thought——最后的思考（p126）

> [!note] 全书结语金句
> **Agentic coding 不是交出思考（handing off thinking），而是学会用更好的工具思考（learning how to think with better tools）。**
> OpenCode 让你探索更快、迭代更大胆、项目停滞时保持前进——但最重要的仍是你：你的判断、好奇、标准与持续构建的意愿。"做点更大的、试点更怪的，让 agent 帮忙，但继续磨快你自己的直觉。"

### 复习检查清单：Closing Words（章）

- [ ] 1. 原书认为你从本书获得的三类能力是什么？"taste"具体指什么？
- [ ] 2. 后续精进的四个方向（指引习惯/官方文档/社区/课程平台）分别指什么？
- [ ] 3. "Agentic coding 不是交出思考，而是 ___"——如何理解这句结语？

---

## Appendix - OpenCode Files（p127）

> [!abstract] 附录主线
> 附录给出全书 AI agent 用到的四个指引文件的完整参考版本：[[AGENTS.md]]、[[PLAN.md]]、[[README.md]]、[[SKILL.md]]，供对照工作流之用。官方下载：Completed Project（https://academy.zenva.com/wp-content/uploads/2026/04/Complete-Project-OpenCode-Development.zip）。原书特别提醒：AI 辅助工作流的结果因人而异，**你的最终项目可能和书中不同**。

### AGENTS.md——项目 agent 指引完整版（p127）

位置：`/`（仓库根）。用途：为在本 Django 仓库工作的 AI coding agent 提供指令——项目结构、安装命令、需遵循的编码约定，从跑服务器到 views/models/templates 的具体风格规则。

**① Project Overview（p127）**：Django 5.2.3 web 应用（Python 3.11），两个 app（数据库 [[SQLite]]，前端 Bootstrap 5.3.3 CDN）：
- **blog**：Post 模型、contact 表单、search、dashboard（需登录）、index 页
- **accounts**：用户 signup/login/logout、Profile 模型（与 User 一对一）、profile 编辑

数据库 SQLite3（`db.sqlite3`）；前端 Django templates + Bootstrap 5.3.3（CDN）；settings 模块 `MyProjects.settings`。

**② Project Structure（p128）**：

```
MyProjects/              # Django 项目配置（settings、根 urls、wsgi、asgi）
accounts/                # 认证与 profile app
  models.py              # Profile 模型 + post_save signal
  views.py               # signup, login/logout, profile, edit_profile
  forms.py               # SignUpForm, ProfileForm
  urls.py                # /accounts/* 路由
  templates/accounts/
blog/                    # 博客与内容 app
  models.py              # Post 模型
  views.py               # index, dashboard, contact, search
  forms.py               # ContactForm, SearchForm
  urls.py                # 根级路由 (/, /contact/, /search/, /dashboard/)
  templates/blog/
templates/               # 项目级共享模板（base.html）
manage.py
```

**③ Build & Run Commands（p128–129）**——全部从项目根运行：

```bash
pip install django==5.2.3        # 安装依赖（注释：no requirements.txt exists yet）
python manage.py runserver       # 开发服务器
python manage.py migrate         # 应用迁移
python manage.py makemigrations  # 模型变更后创建新迁移
python manage.py createsuperuser # 创建管理员
python manage.py check           # Django 系统检查
```

**④ Test Commands（p129–130）**：Django 内置测试运行器（unittest 基）。跑全部 / 单 app（`test blog`、`test accounts`）/ 单测试类 / 单测试方法 / `--verbosity=2`。写测试用 `django.test.TestCase` 基类，放各 app 的 `tests.py`（文件大了拆 `tests/` 包）。

**⑤ Linting & Formatting（p130）**：未配置任何 lint/format 工具；若添加，推荐 **ruff**（替代 flake8、isort、black），命令 `ruff check .` 与 `ruff format .`。配置前按下方既有代码风格执行。

**⑥ Code Style Guidelines（p130–134）**：
- **Python/Django 约定**：4 空格缩进；Python 字符串单引号（模板中双引号可接受）；行宽 <100；多行数据结构用尾逗号；顶层定义间 2 空行、方法间 1 空行。
- **Imports（p131）**：顺序 stdlib → Django/第三方 → 本地 app（相对），组间空行；app 内用相对导入（`.models`、`.forms`），跨 app 或 Django 引用用绝对导入。
- **Views（p131–132）**：**本项目以 function-based views 为标准模式**，除非明确受益（如静态页 `TemplateView`）才用 class-based；需要认证的 view 用 `@login_required`；遵循 **Post/Redirect/Get** 模式（表单 POST 成功后必 `redirect()`）；用户反馈用 `django.contrib.messages`；渲染 `return render(request, "app_name/template.html", context_dict)`。标准骨架：

```python
def my_view(request):
    if request.method == "POST":
        form = MyForm(request.POST)
        if form.is_valid():
            form.save()
            messages.success(request, "Saved successfully.")
            return redirect("named_url")
    else:
        form = MyForm()
    return render(request, "app/template.html", {"form": form})
```

- **Models（p132）**：定义在各 app 的 `models.py`；必须实现 `__str__`；用 `class Meta` 做 ordering/verbose name；相似字段对齐 `=` 号；创建时间戳用 `auto_now_add=True`、更新用 `auto_now=True`；admin 注册用 `@admin.register(Model)` 装饰器。
- **Forms（p132）**：`forms.ModelForm`（绑定模型）/ `forms.Form`（独立）；Meta 中 **显式指定 `fields`，禁用 `fields = '__all__'`**。
- **URLs（p132–133）**：用 `path()` 且 **`name=` 关键字参数强制**；app 级 URL 从 `MyProjects/urls.py` 用 `include()` 挂载；模板里 `{% url 'name' %}`、Python 里 `redirect("name")`。
- **Templates（p133）**：全部继承 `templates/base.html`；app 模板路径 `<app>/templates/<app>/template_name.html`；`{% block content %}` 放正文、`{% block title %}` 放标题；`<form method="post">` 内**必须**含 `{% csrf_token %}`；Bootstrap 5.3.3（base.html 里 CDN 加载）。
- **命名约定（p133）**：views `<action>_view`（`signup_view`、`contact_view`）；URL 名短、小写、尽量无下划线（`login`、`signup`、`dashboard`）；模板 `<app>/<descriptive_name>.html`；模型单数 PascalCase（`Post`、`Profile`）；表单 `<Purpose>Form`；admin 类 `<Model>Admin`。
- **Error Handling（p133–134）**：让 Django 内置异常处理与表单校验兜底；一律 `form.is_valid()`，不手工校验 POST 数据；用 `messages.success()` / `messages.error()` 反馈；按 pk/slug 取单对象用 `get_object_or_404()`。
- **Signals（p134）**：Profile 在 User 保存时自动创建，由 `accounts/models.py` 的 `post_save` signal 处理；用 `@receiver` 装饰器模式；signal handler 与相关模型同放一个 `models.py`。

**⑦ Important Notes for Agents（p134）**——agent 必须知道的"坑"：
- 尚无 `requirements.txt`，Django 5.2.3 是唯一依赖
- 尚无 `.gitignore`；创建时排除：`db.sqlite3`、`__pycache__/`、`*.pyc`、`.env`
- settings.py 的 `SECRET_KEY` 是 Django 生成的不安全默认值——**不要提交到公开仓库**
- `DEBUG = True`——纯开发项目
- `db.sqlite3` 含真实数据；**不警告用户不得删除**
- 任何模型变更后必须 `makemigrations` + `migrate`
- 修改 settings 或模型后总是跑 `python manage.py check` 捕捉配置错误

> [!warning] 附录 AGENTS.md 与 PLAN.md 存在状态矛盾
> 附录版 AGENTS.md（p129、p134）两处写 "**No requirements.txt exists yet**"，但同附录 PLAN.md 的任务 1.3 已完成（`requirements.txt` 已创建）且 changelog 记录 "Phase 1 complete"。这说明**附录的 AGENTS.md 是任务 1.3 之前的快照，未随实施同步更新**——实际使用中应在 Phase 1 后更新 AGENTS.md 的相关条目。此为原书文件间的真实不一致，如实标注。

> [!info] 建议复习原书图表：第 127–134 页 - AGENTS.md 完整文件（分页展示）
> 核心结论：AGENTS.md = 项目的"agent 操作手册"，**结构 + 命令 + 风格 + 已知坑**四位一体；注意它面向本项目实际栈（Python 3.11/SQLite/FBV），与 SKILL.md 的通用 DRF 栈刻意不同；语料为文件全文文字。

### PLAN.md——项目执行路线图完整版（p134）

位置：`/`。用途：Django 应用升级的路线图，两个阶段——先 bug 修复与安全，后功能开发。文件自述："**Project execution roadmap. Single source of truth for planning and progress tracking.**"（规划与进度跟踪的单一事实来源。）状态图例：⬜ 未开始 / 🔲 进行中 / ✅ 完成 / ❌ 放弃。

**Phase 1 — Bug Fixes & Security（p135）**（目标：先修复既有破坏行为、堵上安全缺口再建新东西）：

- ✅ **1.1** 给 `edit_profile_view` 加 `@login_required`（`accounts/views.py`）——匿名用户当前在 `/accounts/profile/edit/` 崩溃
- ✅ **1.2** 搜索结果按 `is_public=True` 过滤（`blog/views.py`）——`search_view` 当前返回含私密帖的全部帖子
- ✅ **1.3** 项目根创建 `requirements.txt`——pin `django==5.2.3`（唯一依赖）
- ✅ **1.4** `SECRET_KEY` 移到 `os.environ.get()`（`MyProjects/settings.py`）——当前 key 留作本地开发回退，生产从 env var 读

**Phase 2 — Core Feature Completion（p135–136）**（目标：补齐让应用完整的功能，全部用既有 Django 机制）：

- ✅ **2.1** Post detail view——新 URL `/post/<slug>/`、新视图 `post_detail_view`、新模板 `blog/post_detail.html`、每次访问递增 `Post.views`、按 `is_public=True` 过滤且私密帖 404、搜索结果链接指向此视图（替代 `#`）
- ⬜ **2.2** Useful dashboard——最近公开帖列表（标题/作者/日期/浏览数）、基础统计（总帖数/总浏览数）、更新 `blog/dashboard.html` 与 `dashboard_view`
- ⬜ **2.3** Password reset flow——接 Django 内置 `PasswordResetView` / `PasswordResetDoneView` / `PasswordResetConfirmView` / `PasswordResetCompleteView`，加 4 个模板到 `accounts/templates/accounts/`，登录页加 "Forgot password?" 链接，开发用 `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'`
- ⬜ **2.4** Pagination on search——给 `search_view` 加 `Paginator`（每页 10 条），`blog/search.html` 加上/下页导航链接

**Dropped（决定不做）表格（p136–137）**：

| 放弃项 | 原因 |
|---|---|
| Contact form persistence（存储/邮件） | 暂缓 |
| User-authored posts（用户发帖） | 帖子保持 admin 专属 |
| Post.author FK migration | 保持 CharField |
| Test suite | 极简/暂缓 |
| Ruff / linting setup | 暂缓 |
| Git init + .gitignore | 另行处理 |

> [!tip] "Dropped" 表的价值
> 计划文档不只记录"要做什么"，还应记录**决定不做什么及原因**——防止后续会话重复提议已被否决的方案。

**Changelog 表（p137）**：

| 日期 | 更新 |
|---|---|
| 2026-04-05 | 初建计划。2 阶段、8 任务 |
| 2026-04-06 | Phase 1 完成，4 任务全做 |
| 2026-04-06 | 任务 2.1 完成，Post detail view 已实现 |

> [!info] 建议复习原书图表：第 134–137 页 - PLAN.md 完整文件（含状态标记、Dropped 表与 Changelog 表）
> 核心结论：一份好的 [[PLAN.md]] 由**任务（带状态图例）+ 放弃决策表 + changelog**三件套构成，是"单一事实来源"的具体形态；语料为文件全文文字。

### README.md——项目文档完整版（p137）

位置：`/`。用途：Django web 应用的说明文档——功能、结构、安装与使用，服务安装/运行/理解该应用的开发者。项目名 **MySite**：带用户认证、博客帖、联系表单与搜索功能的 Django web 应用。

**① Tech Stack（p137）**：Backend Python 3.11 + Django 5.2.3；数据库 SQLite3；前端 Django templates + Bootstrap 5.3.3（CDN）。

**② Features（p138）**：
- 用户认证——signup / login / logout
- 用户 profile——signup 时自动创建，bio 字段可编辑
- 博客帖——公开/私可见性、浏览计数、基于 slug 的 URL
- 搜索——按标题或内容过滤帖子
- 联系表单——带校验输入与用户反馈
- Dashboard——需登录的落地页
- Admin 面板——`/admin/` 全量帖与 profile 管理

**③ Project Structure（p138–139）**：与 AGENTS.md 一致，额外反映 Phase 1–2 后的变化——`blog/views.py` 含 `post_detail`、根级路由含 `/post/<slug>/`、根目录有 `requirements.txt`（pinned dependencies）。

**④ Setup（p139–140）**——完整安装六步：

```bash
# 1. 克隆仓库
git clone <repository-url>
cd MyProjects

# 2. 创建并激活虚拟环境
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. 安装依赖
pip install -r requirements.txt

# 4. 应用迁移
python manage.py migrate

# 5. 创建 superuser（管理员访问）
python manage.py createsuperuser

# 6. 运行开发服务器
python manage.py runserver
# 站点位于 http://127.0.0.1:8000/
```

**⑤ Environment Variables（p140–141）**：

| 变量 | 说明 | 默认 |
|---|---|---|
| `DJANGO_SECRET_KEY` | Django 加密签名用 secret key | 不安全的回退值（仅开发） |

本地开发无需任何环境变量（内置回退值）；生产需把 `DJANGO_SECRET_KEY` 设为强随机值，生成命令：

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

**⑥ URL Routes（p141）**：

| URL | Name | 说明 |
|---|---|---|
| `/` | `index` | 首页 |
| `/search/` | `search` | 按标题或内容搜帖 |
| `/post/<slug>/` | `post_detail` | 查看单个帖子 |
| `/contact/` | `contact` | 联系表单 |
| `/dashboard/` | `dashboard` | 用户 dashboard（需登录） |
| `/accounts/signup/` | `signup` | 用户注册 |
| `/accounts/login/` | `login` | 用户登录 |
| `/accounts/logout/` | `logout` | 用户登出 |
| `/accounts/profile/` | `profile` | 查看 profile（需登录） |
| `/accounts/profile/edit/` | `edit_profile` | 编辑 profile（需登录） |
| `/admin/` | -- | Django admin 面板 |

**⑦ Common Commands（p141–142）**：`runserver` / `migrate` / `makemigrations` / `test`（全部、单 app `test blog`、`test accounts`）/ `check`。

> [!info] 建议复习原书图表：第 137–142 页 - README.md 完整文件（含 URL 路由表与环境变量表）
> 核心结论：README 的完整闭环是**栈 → 功能 → 结构 → 安装 → 环境变量 → 路由表 → 常用命令**，且其内容与 PLAN.md 完成状态同步（含 `post_detail` 与 `requirements.txt`）；语料为文件全文文字。

### SKILL.MD——Skill 定义完整版（p142）

位置：`/.opencode/skills/django-backend-engineer`。用途：为开发 Django 项目定义一组规则与约定——项目结构、编码标准、models/services/serializers/views 的模式，作为在该代码库内生成或修改代码的严格指南。

> [!note] 与第 5 章内容的关系
> 附录版 SKILL.md（p142–156）与正文 p73–88 的版本**内容完全一致**（同样的 YAML frontmatter、Tech Stack、Project Structure、Coding Standards、Model/Service/Serializer/View/URL 约定、API Response Format、Error Handling、Authentication、Security Rules、Database and Migrations、Testing、Logging、Dependency Management、AI Behavior Rules、Things to Avoid）。区别仅在：附录版**去掉了正文中 JSON 配置里的行内注释**（如 `"$schema"` 等字段的 `//` 注释未再出现）。复习时以第 5 章的逐节详解为准（见上文「Defining the Skill Content」小节），此处列其完整章节清单作索引：

| 区块 | 页码 | 区块 | 页码 |
|---|---|---|---|
| YAML frontmatter（name/description） | p142–143 | API Response Format | p151–152 |
| Purpose | p143 | Error Handling | p152 |
| Tech Stack | p143 | Authentication and Permissions | p152–153 |
| Project Structure | p143–145 | Security Rules | p153 |
| Coding Standards | p145–146 | Database and Migrations | p153–154 |
| Model Conventions | p146–147 | Testing | p154 |
| Service Layer Pattern | p147–148 | Logging | p154–155 |
| Serializer Conventions | p148–149 | Dependency Management | p155 |
| View Conventions | p149–150 | AI Behavior Rules | p155–156 |
| URL Conventions | p150–151 | Things to Avoid | p156 |

> [!warning] 附录 SKILL.md 与实际项目栈的偏离（再次提醒）
> SKILL.md 的 Tech Stack 是 Python 3.12+/DRF/PostgreSQL/Docker/pytest，而本书项目实际是 Python 3.11/SQLite/内置 test runner（见 README 与 AGENTS.md）。原书 p88 明确该 skill 是 Django 后端域的通用规范示例而非本项目快照——**这份"不匹配"本身就是教学点**：skill 定义的是目标工作流规范，AGENTS.md 记录的是当前项目事实。

> [!info] 建议复习原书图表：第 142–156 页 - SKILL.md 完整文件（分页展示）
> 核心结论：附录把四个指引文件并置呈现，正好复习三/四层指引的**分工**——AGENTS.md（项目事实）/ PLAN.md（执行路线）/ README.md（人类文档）/ SKILL.md（域级规范）；语料为文件全文文字。

### 复习检查清单：Appendix - OpenCode Files（章）

- [ ] 1. 附录包含哪四个文件？各自位于哪个目录？
- [ ] 2. AGENTS.md 的 "Important Notes for Agents" 列出了哪些"坑"（至少五条）？
- [ ] 3. AGENTS.md 里 views 的标准模式是什么（FBV/CBV、PRG、messages）？与 SKILL.md 的 view 约定有何矛盾？为什么可以不同？
- [ ] 4. AGENTS.md 建议的 lint 工具是什么？替代了哪三个工具？
- [ ] 5. PLAN.md 的三件套结构是什么？Dropped 表记录了哪六项及原因？Changelog 记录了哪三条？
- [ ] 6. README.md 的完整板块顺序是什么？生产环境如何生成强随机 SECRET_KEY？
- [ ] 7. README 的 URL 路由表共列出哪些路由？哪几条需登录？
- [ ] 8. 附录版 SKILL.md 与正文版的差异是什么？
- [ ] 9. 附录中 AGENTS.md 与 PLAN.md 之间存在哪处状态矛盾？这说明实践中应怎么做？
- [ ] 10. AGENTS.md（项目事实）与 SKILL.md（域规范）的技术栈为何刻意不同？这体现了什么设计原则？

---

## 相关笔记

- [[OpenCode]] —— 本书主题：开源 agentic coding 工具，75+ provider 支持
- [[Agentic Coding]] —— 全书核心方法论：速度与结构配对、plan first build second
- [[AGENTS.md]] —— 项目级常驻指引文件的编写与分层加载
- [[Skills]] —— 按需加载的模块化指令集机制与六大搜索路径
- [[SKILL.md]] —— skill 文件的完整结构与 django-backend-engineer 实例
- [[PLAN.md]] —— 单一事实来源路线图：任务状态 + Dropped 表 + changelog
- [[README.md]] —— AI 生成项目文档的完整板块套路
- [[Plan Agent]] —— 先分析后编辑的规划代理
- [[Build Agent]] —— 负责实际文件编辑的执行代理
- [[Ollama]] —— 本地模型运行器与 127.0.0.1:11434 服务
- [[本地部署]] —— 隐私/离线/成本导向的自托管工作流
- [[速率限制]] —— Claude Opus 4.6 输入 token 限流与 40–50 秒等待策略
- [[环境变量]] —— DJANGO_SECRET_KEY 与 secrets 管理实践
- [[Django]] / [[DRF]] —— 本书实战的 Web 框架与 REST 框架约定
- [[服务层模式]] —— SKILL.md 中 views→services→selectors 的分层核心
- [[AI 编程]] —— 更大的话题域：prompting 习惯与人类复审
- [[Claude Code 工程化实战]] —— 对照阅读：CLAUDE.md 兼容与迁移路径

## 全书复习检查清单

- [ ] 1. OpenCode 是什么？与托管 IDE assistant 相比它的开源属性带来哪些部署自由度？
- [ ] 2. OpenCode 支持 75+ providers，配置一个 provider 的两块核心内容（provider 块 + 顶层 model 字段）如何工作？
- [ ] 3. `@ai-sdk/openai-compatible` 适用于哪类后端？`baseURL` 指向本地端点意味着什么？
- [ ] 4. Plan Agent 与 Build Agent 的分工边界是什么？什么信号告诉你该切换了？
- [ ] 5. 权限（permissions）机制在 agentic 工作流中为什么不可省——即使换了本地模型？
- [ ] 6. `/init` 命令做什么？它创建的文件为什么是"durable context"？
- [ ] 7. AGENTS.md 的加载层级（项目/全局/CLAUDE.md 回退）与合并规则是什么？
- [ ] 8. 配置内 instructions 字段与 AGENTS.md 的定位差异是什么？
- [ ] 9. Skills 的六大搜索路径是什么？项目级与全局级如何取舍？
- [ ] 10. skill 与 AGENTS.md 在上下文占用上的本质区别是什么？description 字段为何关键？
- [ ] 11. 新建 SKILL.md 后如何让它被检测？激活入口在哪？
- [ ] 12. 一份生产级 SKILL.md 应包含哪六类信息？django-backend-engineer 的服务层三规则是什么？
- [ ] 13. planning prompt 为什么必须以"禁止写码"结尾？它要求 agent 完成哪三件事？
- [ ] 14. implementation prompt 的三条约束（顺序、解释、禁批量）分别解决什么问题？
- [ ] 15. 速率限制触发时正确的心态与操作是什么（等待多久）？
- [ ] 16. Phase 1 的四个任务（login_required / is_public 过滤 / requirements.txt / SECRET_KEY 环境变量）各自的动机是什么？
- [ ] 17. 批判性读题时要问的核心问题是什么？slug 与 views 字段的隐藏假设如何改变任务形状？
- [ ] 18. Plan Agent 的四个澄清问题是什么？各自选定答案与理由？
- [ ] 19. `F('views') + 1` 为什么是原子自增？路由为何必须排在 catch-all 之前？
- [ ] 20. 阶段完成后对 PLAN.md 要做哪两件事？留在同一会话继续有什么 token 层面的好处？
- [ ] 21. 本地模型的三档硬件期望（8–16GB/8GB VRAM、64–128GB RAM）分别对应什么体验？
- [ ] 22. Ollama 接入 OpenCode 的完整六步流程是什么？`config.json` 四个关键字段的值？
- [ ] 23. 小本地模型"够用"与"吃力"的场景边界在哪里？"OpenCode 是工作流层而非模型"如何理解？
- [ ] 24. PLAN.md 的"单一事实来源"体现在哪三件套？Dropped 表为什么重要？
- [ ] 25. 全书结语的核心命题是什么——"agentic coding 不是交出思考，而是学会用更好的工具思考"，结合 taste（何时要计划、何时收窄范围、何时亲自下场）说明你在自己的工作流中如何落地？
