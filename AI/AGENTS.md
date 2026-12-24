---
title: "AGENTS.md"
source: "AGENTS.md.pdf"
author: "AGENTS.md / Agentic AI Foundation (Linux Foundation)"
tags:
  - AI
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 重点复习
source_chars: 5679
---

# AGENTS.md

> [!abstract] 全文主线
> **AGENTS.md** 是一个简单、开放的格式，用于指导 AI 编码 Agent，已被 **6 万+ 开源项目**采用。它相当于"给 Agent 看的 README"——在仓库根目录提供一个**可预测、专用**的位置，写清构建步骤、测试、规范等上下文，让编码 [[Agent]] 高效工作。与 README.md（给人看）互补，刻意分离以保持 README 简洁。现由 **Linux Foundation 下的 Agentic AI Foundation** 托管维护。

---

## 一、为什么需要 AGENTS.md（p1）

> [!note] README vs AGENTS.md 的定位
> | 文件 | 对象 | 内容 |
> |---|---|---|
> | **README.md** | 人类贡献者 | 快速开始、项目描述、贡献指南 |
> | **AGENTS.md** | 编码 Agent | 额外且详细的上下文：构建步骤、测试、规范——这些会弄乱 README 或对人类贡献者无关 |

> [!tip] 刻意分离的三个理由
> 1. 给 Agent 一个清晰、可预测的指导位置。
> 2. 让 README 保持简洁、聚焦人类贡献者。
> 3. 提供精确的、面向 Agent 的指导，补充现有 README 与文档。
> 选择通用名字与格式（而非又一种专有文件），让任何人都能采用。

---

## 二、一个 AGENTS.md 跨多种 Agent 通用（p1）

> [!info] 支持的 Agent / 工具生态（持续增长）
> openai/codex、Cursor、Windsurf（Cognition）、Kilo Code、Augment Code、Amp、goose、RooCode、opencode、Gemini CLI（Google）、GitHub Copilot、Ona、Jules（Google）、Autopilot &（UiPath）、Warp、Semgrep、Zed、VS Code、Devin（Cognition）、Factory 等。
> 示例项目：apache/airflow（Python）、temporalio/sdk-java（Java）、PlutoLang/Pluto（C++）、Rust 等。GitHub 上可查 **60k+ 示例**。

---

## 三、如何使用 AGENTS.md（p1）

> [!note] 四步落地
> 1. **添加 AGENTS.md**：在仓库根目录创建。大多数编码 Agent 也能替你生成（scaffold）。
> 2. **覆盖关键内容**：写有助于 Agent 协作的章节，常见选择：
>    - Project overview（项目概览）
>    - Build and test commands（构建与测试命令）
>    - Code style guidelines（代码风格规范）
>    - Testing instructions（测试说明）
>    - Security considerations（安全考量）
> 3. **追加额外指令**：Commit / PR 规范、安全坑、大数据集、部署步骤——任何你会告诉新同事的都放这里。
> 4. **大型 monorepo**：用**嵌套 AGENTS.md** 给子项目单独写。Agent 自动读取目录树中**最近的**那个文件，最近的优先；每个子项目可交付定制指令。例：OpenAI 主仓库有 **88 个 AGENTS.md**。

**示例（最小骨架）**：

```markdown
# AGENTS.md
## Setup commands
- Install deps: `pnpm install`
- Start dev server: `pnpm dev`
- Run tests: `pnpm test`

## Code style
- TypeScript strict mode
- Single quotes, no semicolons
- Use functional patterns where possible
```

> [!warning] 冲突解决规则（FAQ）
> - **指令冲突**：离被编辑文件**最近的 AGENTS.md 胜出**；显式用户聊天提示**覆盖一切**。
> - **会自动跑测试吗**：会——若你在 AGENTS.md 列出了测试命令，Agent 会尝试执行相关程序化检查并在结束前修复失败。

---

## 四、Sample AGENTS.md（monorepo 实战范式）（p1）

> [!tip] 来自真实 monorepo 的写法
> **Dev environment tips**
> - 用 `pnpm dlx turbo run where <project_name>` 跳转包，而非 `ls` 扫描。
> - `pnpm install --filter <project_name>` 把包加入 workspace，让 Vite / ESLint / TypeScript 可见。
> - `pnpm create vite@latest <project_name> -- --template react-ts` 拉起带 TS 检查的 React+Vite 包。
> - 确认每个包 package.json 里的 `name` 字段（跳过顶层那个）。

> **Testing instructions**
> - 在 `.github/workflows` 找 CI 计划。
> - `pnpm turbo run test --filter <project_name>` 跑该包所有检查；包根目录直接 `pnpm test`，commit 前应全绿。
> - 聚焦单步：`pnpm vitest run -t "<test name>"`。
> - 改文件/import 后跑 `pnpm lint --filter <project_name>` 确认 ESLint/TS 仍过。
> - 改的代码**即使没人要求也要加/更新测试**。

> **PR instructions**
> - 标题格式：`[<project_name>] <Title>`。
> - commit 前必跑 `pnpm lint` 和 `pnpm test`。

---

## 五、FAQ 与迁移（p1）

> [!note] 关键问答
> | 问题 | 答案 |
> |---|---|
> | 有必填字段吗 | 无。就是标准 Markdown，随意用标题，Agent 直接解析文本 |
> | 指令冲突怎么办 | 最近的 AGENTS.md 胜；显式聊天提示覆盖一切 |
> | Agent 会自动跑测试吗 | 会（若列出），会尝试修复失败再收工 |
> | 能之后更新吗 | 能，当作"活文档"（living documentation） |
> | 怎么迁移现有文档 | 改名 + 建符号链接兼容：`mv AGENT.md AGENTS.md && ln -s AGENTS.md AGENT.md` |
> | 配置 Aider | 在 `.aider.conf.yml` 让 Aider 用 AGENTS.md |
> | 配置 Gemini CLI | 在 `.gemini/settings.json` 配置用 AGENTS.md |

> [!info] 治理
> AGENTS.md 由 AI 软件开发生态协作产生（OpenAI Codex、Amp、Google Jules、Cursor、Factory 等），现由 **Linux Foundation 下的 Agentic AI Foundation** 托管演进，作为开放格式惠及所有开发者。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. AGENTS.md 与 README.md 的定位区别是什么？为什么刻意分离？
> 2. AGENTS.md 现在由哪个组织托管？
> 3. 使用 AGENTS.md 的四步是什么？
> 4. monorepo 场景下嵌套 AGENTS.md 的优先级规则是什么？举一个真实例子说明数量。
> 5. 指令冲突时谁胜出？用户聊天提示的优先级如何？
> 6. Agent 会自动执行 AGENTS.md 里的测试命令吗？行为是什么？
> 7. 最小 AGENTS.md 骨架应覆盖哪些章节（至少列 4 个）？
> 8. 迁移旧 AGENT.md 的命令是什么？
> 9. 写出 Sample 中 PR 标题格式与 commit 前必跑的两个命令。
> 10. AGENTS.md 有必填字段吗？它本质是什么格式？

## 相关笔记

- [[AGENTS.md]]
- [[Claude Code]]
- [[CLAUDE.md]]
- [[Agent]]
- **编码 Agent**
- **Monorepo**
- [[Codex]]
- **Cursor**
- **README**
- [[上下文工程]]
- [[Agent Harness]]
- **living documentation**
