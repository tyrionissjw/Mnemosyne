---
title: "AGENTS.md"
source: "AGENTS.md.pdf"
author: ""
tags:
  - AI
  - 工程化
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 5910
---

# AGENTS.md

> [!abstract] 主线
> [[AGENTS.md]] 是「给 AI 编码 agent 看的 **README**」——一个开放、统一的格式，用来在仓库里给 **AI 编码智能体** 提供构建步骤、测试命令、代码规范等「人类 README 不需要、agent 却必须知道」的上下文。它已被 6 万+ 开源项目采用，且跨多种 agent 工具通用。一句话记忆：**README 给人类看，AGENTS.md 给 agent 看，二者互补、刻意分离**。

---

## 正文

### 1. AGENTS.md 是什么

> [!note] 核心定义
> [[AGENTS.md]] 是一种**简单开放的格式**，用于引导 **编码智能体** 工作，被 6 万多个开源项目使用。可以把它理解为「**给 agent 的 README**」：一个专门、可预测的位置，用来放帮助 AI 编码 agent 参与项目所需的上下文与指令。

| 维度 | README.md | AGENTS.md |
|---|---|---|
| 面向读者 | 人类贡献者 | **AI 编码智能体** |
> [!warning] 易错点：不是又一个专有配置文件
> 设计者**刻意不引入新的专有文件格式**，而是选了一个任何人都能用的名字与 Markdown 格式。它本质是普通 Markdown，无强制 schema。

### 2. 为什么需要 AGENTS.md（与 README 分离的原因）

> [!tip] 定位
> **README** 承载 quick start、项目描述、贡献指南；[[AGENTS.md]] 补充「额外的、有时很详细的」agent 才需要的上下文：构建步骤、测试、约定——这些放 README 会显得杂乱，对人类贡献者也不相关。

刻意分离的三个目的：

1. 给 agent 一个**清晰、可预测**的指令位置；
2. 让 README **保持简洁**、聚焦人类贡献者；
3. 提供**精确、面向 agent** 的指导，与现有 README / docs 互补。

> [!note] 关键结论
> 它**不**取代 README，而是「互补」。凡是你会对一个新同事讲的上下文，都适合放进去。

### 3. 跨 agent 兼容生态

一份 AGENTS.md 可在不断增长的 **AI 编码智能体** 生态中通用。语料列举的代表项目：

| 项目 | 用途 | 语言 |
|---|---|---|
| `openai/codex` | 通用 CLI 编码 agent 工具 | Rust |
| `apache/airflow` | 编程式编排/调度/监控工作流 | Python |
| `temporalio/sdk-java` | Temporal 工作流编排 Java SDK | Java |
| `PlutoLang/Pluto` | Lua 5.4 超集，通用编程 | C++ |

支持的 agent 工具还包括：Windsurf、Kilo Code、Augment Code、Codex、Amp、Cursor、goose、RooCode、opencode、Gemini CLI、GitHub Copilot、Ona、Jules 等。

### 4. 如何使用 AGENTS.md（4 步走）

> [!abstract] 使用总览
> 落地的 4 步：加文件 → 写关键章节 → 加额外指令 → 大仓库用嵌套。

#### 4.1 添加 AGENTS.md
在仓库**根目录**创建 `AGENTS.md`。多数编码 agent 甚至能在你要求时自动 scaffold 一个。

#### 4.2 覆盖关键内容
常用章节（帮助 agent 高效工作）：

- **Project overview**（项目概览）
- **Build and test commands**（构建与测试命令）
- **Code style guidelines**（代码风格规范）
- **Testing instructions**（测试说明）
- **Security considerations**（安全注意点）

#### 4.3 添加额外指令
提交信息 / PR 规范、安全陷阱、大型数据集、部署步骤——任何你会对新同事讲的内容都放这里。

#### 4.4 大型 monorepo 用嵌套 AGENTS.md

> [!warning] 易错点：层级优先级
> 在子包内再放一个 `AGENTS.md`。agent 会**自动读取目录树中最近的那个文件，最近的优先**（closest wins）。例如 OpenAI 主仓库写作时已有 **88 个** AGENTS.md 文件。

### 5. 背景与治理

[[AGENTS.md]] 由 AI 软件开发生态协作产生，参与方包括 OpenAI Codex、Amp、Google 的 Jules、Cursor、Factory 等。现由 **Linux Foundation 下的 Agentic AI Foundation** 托管维护，定位为「无论用哪个 agent 都受益的开放格式」。

### 6. FAQ（关键问答）

> [!question] 自测式 FAQ
> 1. **有必填字段吗？** 没有。就是标准 Markdown，随便用你喜欢的标题，agent 直接解析你给的文本。
> 2. **指令冲突怎么办？** 离被编辑文件**最近的 AGENTS.md 胜出**；而**显式的用户聊天指令覆盖一切**（explicit user chat prompts override everything）。
> 3. **agent 会自动跑 AGENTS.md 里的测试命令吗？** 会——只要你列出来。agent 会尝试执行相关程序化检查并在结束前修复失败。
> 4. **能之后更新吗？** 能，把它当**活文档（living documentation）**。
> 5. **怎么迁移已有文档？** 重命名为 AGENTS.md，并为向后兼容建符号链接：`mv AGENT.md AGENTS.md && ln -s AGENTS.md AGENT.md`。
> 6. **配置 Aider / Gemini CLI？** Aider 用 `.aider.conf.yml`；Gemini CLI 用 `.gemini/settings.json`。

### 7. 实战样例片段（来自语料）

> [!info] 样例：最小 AGENTS.md
> ```markdown
> ## Setup commands
> - Install deps: `pnpm install`
> - Start dev server: `pnpm dev`
> - Run tests: `pnpm test`
>
> ## Code style
> - TypeScript strict mode
> - Single quotes, no semicolons
> - Use functional patterns where possible
> ```

> [!info] 样例：monorepo 的 Dev/测试/PR 片段
> - 跳转包：`pnpm dlx turbo run where <project_name>`
> - 加包到 workspace：`pnpm install --filter <project_name>`
> - 跑某个包全部检查：`pnpm turbo run test --filter <project_name>`
> - 单测聚焦：`pnpm vitest run -t "<test name>"`
> - 移动文件后复查：`pnpm lint --filter <project_name>`
> - PR 标题格式：`[<project_name>] <Title>`；提交前必须 `pnpm lint` + `pnpm test` 全绿

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. AGENTS.md 与 README.md 的根本区别是什么（读者 + 内容定位）？
> 2. 设计者为什么刻意不用新的专有格式？
> 3. 刻意把两者分离的三个目的是什么？
> 4. 列举至少 3 个采用 AGENTS.md 的代表项目及其语言。
> 5. 落地 AGENTS.md 的 4 个步骤是什么？
> 6. 大型 monorepo 里 AGENTS.md 的优先级规则是什么？举出语料里的数字证据。
> 7. 指令冲突时「最近的 AGENTS.md」与「用户显式聊天指令」谁优先？
> 8. agent 是否会自动执行 AGENTS.md 里的测试命令？前提是什么？
> 9. AGENTS.md 由哪个基金会托管？
> 10. 迁移旧文档时符号链接命令怎么写？
> 11. 配置 Aider / Gemini CLI 各自的配置文件名是什么？

## 相关笔记

- **README**
- **AI 编码智能体**
- **编码智能体**
- **Linux Foundation**
- **monorepo**
- **living documentation**
- **openai/codex**
- **GitHub Copilot**
- **Gemini CLI**
- **TypeScript**
- **Turbo**
