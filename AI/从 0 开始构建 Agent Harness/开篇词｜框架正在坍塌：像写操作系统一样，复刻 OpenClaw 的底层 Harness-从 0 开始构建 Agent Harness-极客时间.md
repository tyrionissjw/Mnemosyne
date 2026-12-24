---
title: "开篇词｜框架正在坍塌：像写操作系统一样，复刻 OpenClaw 的底层 Harness - 从 0 开始构建 Agent Harness - 极客时间"
source: "开篇词｜框架正在坍塌：像写操作系统一样，复刻 OpenClaw 的底层 Harness-从 0 开始构建 Agent Harness-极客时间.pdf"
author: "Tony Bai"
tags:
  - AI
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 核心必复习
source_chars: 6823
---

# 开篇词｜框架正在坍塌：像写操作系统一样，复刻 OpenClaw 的底层 Harness - 从 0 开始构建 Agent Harness - 极客时间

> [!abstract] 全文主线
> 传统 AI Agent 应用框架（LangChain / AutoGen）正在坍塌，底层 **Harness Engineering（驾驭工程）** 正在崛起：**The Framework Layer is Collapsing into the Harness**。根因：现代模型（GPT-5.2 / Claude 4.6 Sonnet）原生具备顶级 Planning 与 Function Calling，"微管家式"框架反而成阻碍。解法：像写**微型操作系统**一样写 Harness——模型是 CPU、上下文窗口是 RAM、本地操作是外设。本专栏用 **Go** 从零写出工业级 Harness 引擎 **go-tiny-claw**，吸收 OpenClaw 极简哲学。
> 三大失控摩擦力：上下文失控 / 状态失控 / 边界失控。

---

## 一、从"盲目调包"到"黑盒失控"：三大失控摩擦力（p1）

> [!warning] Agent 开发的"三大失控摩擦力"
> 1. **上下文失控**：盲目塞入几十个工具描述 → 大模型注意力被冗长系统设定稀释 → "降智"和幻觉。例：读 3000 行日志文件，API 冰冷抛出 `400 Token limit exceeded`，翻框架文档找截断配置项。
> 2. **状态失控**：传统框架在内存维护极复杂隐式状态机。对话轮数过多模型得"健忘症"；遇顽固报错陷入**死循环（Doom Loop）**（连续 10 次执行完全相同错误 bash 命令原地打转）。状态被黑盒封装，人类无法中途介入。
> 3. **边界失控**：既希望 Agent 有改变物理世界的能力（执行代码/改文件），又缺底层物理拦截机制。幻觉中误解工作路径试图 `rm -rf ./*` → 灾难。只能事后重写正则黑名单。

> [!note] 结论
> 单纯堆砌 Prompt 或调用更高层应用框架，**永远无法构建工业级 Agent**。真正解法是底层 Harness。

---

## 二、认知重塑：Framework 坍塌，Harness 崛起（p1）

> [!note] 底层暗线
> *The Framework Layer is Collapsing into the Harness.* 早期大模型推理弱，需厚重 Framework 做意图识别/路由分发（"事无巨细的微管家"）。今天面对 GPT-5.2 / Claude 4.6 Sonnet 这种极聪明模型，它们原生具备顶级 Planning 与 Function Calling——"微管家"式框架反而成阻碍。
> 我们需要的不是教模型"怎么想"的抽象层，而是为模型提供**健壮物理躯体和生存环境的底层引擎 = Harness**。

**OS 类比（核心记忆锚点）**：

| 计算机 | Harness 中的对应 |
|---|---|
| **CPU** | 大模型（决定智力/算力上限） |
| **RAM（极珍贵内存）** | 上下文窗口（需严苛管理回收 = 上下文压缩） |
| **外设（硬件）** | 各种本地操作（需调度极简工具集） |
| **系统中断** | 拦截高危操作与死循环 |

> [!tip] 核心论断
> 大模型（CPU）决定智力上限，Harness（OS）决定这套智力在现实世界能发挥几成。**Harness 原意"马具/缰绳"**，Harness Engineering = 通过构建受控环境（约束机制、反馈回路、工作流控制、持续改进循环）让 AI 在约束下高效可靠工作，国内译"驾驭工程/管控工程"。

---

## 三、为什么是 OpenClaw：极简哲学的胜利（p1）

> [!note] OpenClaw（及底层运行时 pi）的化繁为简哲学
> 1. **极简工具法则（Minimal Toolset）**：别人疯狂集成几十 API 的臃肿 MCP，OpenClaw 只暴露 **4 个完备基础原语：Read / Write / Edit / Bash**。给模型一个 bash，它自己跑 git、grep、甚至写脚本解决问题——从根源消灭工具层上下文膨胀。
> 2. **状态外部化（Externalized State）**：完全抛弃内存中维护复杂任务状态机，强制 Agent 把数据写进工作区 **Markdown 文件**——宏大规划写 `PLAN.md`、微观进度写 `TODO.md`。记忆不再是黑盒，是人类可随时打开/阅读/手动修改的纯文本，实现"零成本人机协同"。
> 3. **YOLO 哲学与防御纵深**：本地开发奉行 **YOLO（You Only Live Once，全权信任）**让 Agent 自由狂奔；底层埋坚固**安全中间件（Middleware）**，部署到远端服务器时瞬间挂起高危命令、等待人类审批放行。

> [!warning] 易错点
> 极简 ≠ 弱。OpenClaw 用 4 个原语 + 状态外部化 + YOLO/防御纵深，反而比集成几十工具的框架更可控、上下文更省。这是"大道至简"的工程智慧。

---

## 四、角色跃迁：从调包侠到驾驭者（p1）

> [!tip] 开发者自我价值重塑
> AI 拥有强原生推理与行动力后，角色从"调包侠 / Prompt 裱糊匠"蜕变为 AI 物理法则的**"设计者"与"驾驭者"**、构筑 AI 世界秩序的**系统架构师**。更多时间思考：约束机制怎么设计、反馈回路怎么接、工作流怎么控。

---

## 五、专栏模块设计：go-tiny-claw（24 讲 / 六章）（p1）

> [!note] 为什么选 Go
> 构建高并发、流式通信、底层基础设施时 Go 有优势。核心资产是"架构思想与驾驭逻辑"，放之四海皆准；Python / Rust 开发者也能读懂并将示例翻译。

| 章 | 主题 | 核心内容 |
|---|---|---|
| 一 | 认知与核心引擎（The Core Engine） | 纯手写大模型原生 **ReAct 循环**；多模型适配层（Claude + OpenAI 兼容）；独立"慢思考（Thinking）"机制提升复杂任务规划成功率 |
| 二 | 极简工具与物理交互（Action & Tools） | 强扩展 Tool Registry；极简工具哲学；手写多级模糊匹配 Edit 工具；Go 并发压榨并行工具执行 |
| 三 | 上下文工程体系（Context Engineering） | 系统提示词动态组装；超长文本**阶梯降级压缩（Compaction）**；记忆与待办外部化为本地文件系统 |
| 四 | 稳定性控制与多智能体（Safety & Coordination） | 运行时 Reminders 斩断死循环；Middleware 拦截危险操作 + 飞书卡片 Human-in-the-loop；Subagent 隔离复杂任务 |
| 五 | 可观测性与科学度量（Observability & Evaluation） | 链路追踪（Tracing）、成本审计、自动化 Benchmark 评估脚本 |
| 六 | 端到端实战串讲（End-to-End Practice） | 打造强悍 CLI 工具 + 飞书群可召唤、有安全底线的 AgentOps 运维自动化助手 |

---

## 六、造轮子的意义与前沿风险（p1）

> [!note] 为什么从零造轮子
> "只有亲自造过轮子的人，才知道车辆高速过弯时底盘极限在哪。" 固守调包框架会被底层性能瓶颈与失控反噬；主动向下深钻，学会像写 OS 一样驾驭新力量。

> [!warning] 前沿风险（作者坦诚）
> Harness Engineering 是极前沿、业界"野蛮生长"的全新命题。底层认知几乎每月重塑。今天"奉为圭臬"的某些设计哲学，未来可能因更强原生规划能力的模型问世而被证明偏颇、甚至被抛弃。专栏定位**不是静态文档**——后续以"加餐"形式带来新架构理论复盘、纠偏与源码迭代。

---

## 七、读者高频疑问精选（p1）

> [!question] 来自留言区的真问题
> - **TS/JS 为何没选**：Agent Harness 编写语言无关；选 Go 因是作者主力语言，且 Go 在 AI 基础设施潜力大。Claude Code 当时尚未"开源"，后续加餐跟踪。
> - **Java 开发适合吗**：思路语言无关，可借 LLM 理解 Go 示例甚至翻译成 Java。
> - **都调包了为何还学造轮子**：懂得造轮，调包更顺（手里有粮心中不慌）。
> - **eino（字节 Go 框架）与 harness 关系**：eino 类似 LangChain 的 AI 应用框架，已封装部分 harness 底层机制；有 agent SDK 可构建 agent。
> - **OpenClaw vs Hermes**：Hermes 是可自演进的 AI Agent，近期才火。
> - **"Agent = Model + Harness"**：模型差距缩小，主要卷 harness。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Agent 开发三大失控摩擦力（上下文/状态/边界）各指什么？举一例。
> 2. "The Framework Layer is Collapsing into the Harness" 的根因是什么？现代模型具备什么能力让框架成阻碍？
> 3. OS 类比中 CPU / RAM / 外设 / 中断分别对应 Harness 中什么？
> 4. OpenClaw 极简哲学的三条是什么？4 个基础原语是哪 4 个？
> 5. 状态外部化具体怎么落地（哪两个 Markdown 文件）？为什么叫"零成本人机协同"？
> 6. YOLO 哲学与防御纵深如何共存（本地 vs 远端）？
> 7. 专栏用哪种语言实现 go-tiny-claw？六章分别覆盖什么能力？
> 8. 第三章"上下文工程体系"要做什么（动态组装/压缩/外部化）？
> 9. 为什么作者说 Harness Engineering 是"前沿且野蛮生长"、专栏不是静态文档？
> 10. 开发者角色从"调包侠"跃迁成什么？

## 相关笔记

- [[Agent Harness]]
- **Harness Engineering**
- **OpenClaw**
- [[ReAct]]
- [[上下文工程]]
- [[工具调用|Function Calling]]
- [[MCP]]
- [[Subagent]]
- **Middleware**
- **Human-in-the-loop**
- **AgentOps**
- [[Claude Code]]
