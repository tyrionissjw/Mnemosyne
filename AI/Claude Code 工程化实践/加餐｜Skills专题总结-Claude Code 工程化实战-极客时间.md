---
title: "加餐｜Skills专题总结 - Claude Code 工程化实战 - 极客时间"
source: "加餐｜Skills专题总结-Claude Code 工程化实战-极客时间.pdf"
author: "黄佳"
tags:
  - AI
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 核心必复习
source_chars: 9044
---

# 加餐｜Skills专题总结 - Claude Code 工程化实战 - 极客时间

> [!abstract] 全文主线
> 本加餐对 Skills 专题六讲（第 9-14 讲）做全景回顾：**Skills 是 Claude Code 架构中的"知识层"**——把人类组织几十年的知识管理经验（SOP、专家系统、组织学习）技术化映射到 [[Agent]] 架构。主线是"从会写 SKILL.md → 理解 Skills 为什么是 AI 工程化的关键基础设施"。
> 离开 Anthropic 原生环境后，Skills 退化为"结构化能力描述格式"，需自己实现路由/加载/编排——洞穿本质才是关键。

---

## 一、六讲全景与两层能力体系（p1）

> [!tip] 能力层级划分
> 和子代理专题一样，六讲按能力层级划分：
> - **第一层 知识工程（第 9-11 讲）**：让 AI 在正确时刻拥有正确知识——解决知识管理问题（编码规范、架构约定、审查标准、部署流程如何精准获取）。
> - **第二层 系统集成（第 12-14 讲）**：让知识驱动整个智能体系统——Skills 与 [[Subagent|SubAgent]]、[[Hooks]]、Plugins 组成完整工程体系。

六讲演进路径（从第 9 讲到第 14 讲）：

```text
第 9 讲：知识的结构与触发   → 知识怎么写、什么时候被加载
第 10 讲：知识的操作化       → 知识怎么变成可执行的标准流程
第 11 讲：知识的经济学       → 如何用最少 token 传递最多知识
第 12 讲：知识 × 智能体      → Skill 怎么和 SubAgent 组合成领域专家
第 13 讲：知识在架构中的位置 → 五层架构全景定位，从 SOP 到专家系统
第 14 讲：知识的平台逃逸     → 声明式 + 自包含 + 知识本位 = 跨平台标准
```

---

## 二、Skills 的四种设计模式（第 13 讲）（p1）

> [!note] 四种模式（非互斥，生产级 Skill 通常组合多种）
> | 模式 | 作用 | 例子 |
> |---|---|---|
> | **模板驱动** | 约束输出格式 | `templates/api-doc.md` 约束输出格式 |
> | **脚本增强** | 封装确定性逻辑 | `!`find src -name "*.ts"`` 动态发现文件 |
> | **分层知识** | 按频率分级加载 | `reference/naming-conventions.md` 按需加载 |
> | **工具隔离** | 权限是最重要的设计决策 | `allowed-tools: Read, Grep, Glob, Write` |

---

## 三、综合案例：遗留 Java 微服务现代化（p1）

> [!tip] 纯 Skills 视角（不依赖 SubAgent 编排）
> 场景：对遗留 Java 微服务项目做现代化改造（重构为符合新规范的代码结构，不破坏现有功能）。

**第一步：规范建立（模板驱动 + 分层知识）**

```text
.claude/skills/java-modernization/
├── SKILL.md（入口：重构流程 + 检查清单）
├── reference/
│   ├── naming-conventions.md      （命名规范）
│   ├── package-structure.md       （包结构标准）
│   ├── error-handling-patterns.md （异常处理模式）
│   └── api-design-guidelines.md   （API 设计规范）
└── templates/
    ├── refactor-plan.md           （重构方案模板）
    └── review-checklist.md        （审查清单模板）
```

> [!note] 渐进式披露
> 重构命名时**只加载 `naming-conventions.md`**，不加载无关的 `api-design-guidelines.md`——规范知识按需加载，避免浪费上下文。

**第二步：标准流程固化（脚本增强 + 任务型）**

```yaml
---
name: java-refactor-check
description: 检查 Java 代码是否符合团队现代化规范
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash
---
## 执行流程
1. !`find src -name "*.java" -newer .refactor-baseline | head -50`
  → 动态获取最近修改的文件
2. 逐个检查是否符合 reference/ 中的规范
3. 按 templates/review-checklist.md 格式输出报告
4. 标注：合规 / 不合规 / 需要人工判断
```

> [!warning] 关键提示
> `disable-model-invocation: true` —— 这是**任务型 Skill**，只有开发者主动 `/java-refactor-check` 才执行，**不会在 AI 写代码时"好心帮倒忙"自动触发审查**。

**第三步：Skill × SubAgent 组合（领域专家模式）**

```yaml
---
name: java-modernizer
description: Java 遗留代码现代化改造专家
tools: Read, Write, Edit, Grep, Glob, Bash
model: sonnet
permissionMode: default
skills:
 - java-modernization      ← 预加载改造规范
 - java-refactor-check     ← 预加载检查能力
---
你是 Java 现代化改造专家。改造代码时严格遵循预加载的
java-modernization 规范。每完成一个文件的改造后，
立即使用 java-refactor-check 的流程自检。
```

**第四步：流水线中的 Skill 切换（Pipeline 模式）**

```text
Phase 1: 扫描评估  → java-modernizer + java-modernization  产出：重构方案
Phase 2: 逐模块改造 → java-modernizer + java-modernization  每模块改完立即自检
Phase 3: 全量检查  → 手动触发 /java-refactor-check         产出：合规报告
Phase 4: 代码审查  → code-reviewer SubAgent（只读, plan）  关注：是否引入新风险
```

> [!note] 与子代理案例的关键差异
> | 维度 | 子代理案例（电商支付超时） | Skills 案例（遗留代码现代化） |
> |---|---|---|
> | 核心 | **编排**（谁先做后做、输出给谁） | **知识**（规范怎么沉淀/加载/执行） |
> | 主角 | SubAgent 是主角，Skills 是配角 | SubAgent 是载体，Skills 是灵魂 |

---

## 四、贯穿六讲的方法论主线（p1）

> [!note] 每讲一个方法论（工程化思考框架）
> | 讲次 | 方法论 | 解决什么 |
> |---|---|---|
> | 第 9 讲 | `description` 三要素（做什么+怎么做+什么时候用） | Claude 什么时候加载这个 Skill |
> | 第 10 讲 | 七步设计清单（动作→触发→权限→上下文→安全网→隔离→模型） | 怎么从零设计任务型 Skill |
> | 第 11 讲 | 知识 ROI 框架（常驻/按需/排除） | 知识太多怎么组织 |
> | 第 12 讲 | 两个原子方向（Skill 管 Agent / Agent 载 Skill）× 三种组合 | Skill 和 SubAgent 怎么配合 |
> | 第 13 讲 | 企业本体论映射（"企业里谁管这个"） | 用哪个机制解决哪类问题 |
> | 第 14 讲 | Push vs Pull 框架（高频 Push 到 CLAUDE.md / 低频 Pull 到 Skills） | 这条知识放哪里最高效 |

> [!warning] 核心认知（来自读者留言）
> **Skill 负责"知道怎么做"（知识层），SubAgent 负责"自动做"（执行层）。** 当自动化操作需要完全不同的权限集（如从"只读+checkout+nvm"变成"自动唤起开发者工具"），正是引入 SubAgent 的信号——**关键看需不需要隔离上下文**。

---

## 五、行业架构走向：Skill 与分布式的融合（p1）

> [!note] 读者提问（刘凯）与作者回复
> 单体 agent / 传统分布式 agent / OpenClaw 模式，未来架构是什么？
> **终局不是单体 agent，也不是传统分布式 agent，而是"云端 agent OS + 每个用户一个隔离 runtime + skills/subagents 作为能力插件"。** 外面看是 web/enterprise agent 平台，里面是一堆按用户/任务/租户隔离的 agent runtime。
> - 信号 1：LangChain 已把 skills 和 subagents 纳入多 agent 架构选型框架。
> - 信号 2：Anthropic 2025 公开的 Research 系统是 "lead agent + parallel subagents" 生产实践。
> - 信号 3：2026-01 Anthropic 封堵第三方用订阅 OAuth 给 OpenClaw 供能 → agent 运行时一旦持续化/平台化/多人化，必然回到服务端治理、配额、隔离、商业化架构。

---

## 六、脱离 Claude 生态后 Skills 的本质（p1）

> [!warning] 易错点：Skills 的"平台逃逸"依赖原生能力
> Anthropic 原生环境里 Skills 的"自动发现、自动触发、渐进式加载、文件系统上下文、代码执行环境"等能力，**脱离原生环境后退化为"结构化能力描述格式"**。需自己实现技能路由、加载、工具编排（LangChain 当时也未实现 skills 支持）。
> 作者点评：公众号常把简单东西复杂化（流量机制）；洞穿技术本质就那么点事，剩下是用它解决自己的什么问题。

---

## 七、Skills 的终极定义（p1）

> [!note] 佳哥版定义
> **Skills 是 Claude Code 架构中的知识层**，把人类组织几十年积累的知识管理经验（SOP、专家系统、组织学习）技术化映射到 AI Agent 架构。它**不是被动文档**，而是有触发条件、执行流程、质量标准、工具约束、自动检查的可操作知识体系。
> - 与 [[工具调用|Tools]]（行动层）关系：**共生**（约束、编排、反哺）。
> - 与 [[Subagent|SubAgent]]（智能体层）关系：**互补**（知识注入 vs 任务委托）。
> - 在五层架构中**承上启下**：向下约束工具，向上服务智能体。
> - 出圈成行业标准的三属性：**声明式**（纯 Markdown，无运行时依赖）、**自包含**（一个目录完整交付）、**知识本位**（价值在内容不在格式）。

---

## 八、大作业：生产级 Skill 体系（p1）

> [!tip] 交付物清单与评估标准
> 1. **Skill 目录结构**（第 11 讲）：`SKILL.md` + `reference/`（≥2）+ `templates/`（≥1）+ `scripts/`（可选）。
> 2. **SKILL.md 设计决策文档**（第 9-10 讲）：回答 description 写法、任务型/认知型、allowed-tools 理由、用了哪种模式。
> 3. **与 SubAgent 配合方案**（第 12 讲）：要不要配、用哪个原子方向、画协作图。
> 4. **知识 ROI 分析**（第 11 讲）：哪些常驻主文件、哪些放 reference、哪些该放 CLAUDE.md、token 差异估算。
> 5. **企业本体论映射**（第 13 讲）：对应企业角色、五层架构交互、规模扩大 10 倍怎么演进。

| 评估线 | 要求 |
|---|---|
| 及格 60 | 目录完整、SKILL.md 能加载、description 能被正确触发 |
| 良好 80 | 渐进式披露合理、token 可控、权限最小化、有决策文档 |
| 优秀 95 | 与 SubAgent 配合有深度、ROI 有数据、本体论映射有架构思维、能说清"为什么不用 CLAUDE.md/SubAgent/Hook" |

> [!question] 终极检验标准
> 把 Skill 目录复制给从没见过的同事，**5 分钟内理解它做什么、10 分钟内开始使用、30 分钟内产出符合团队标准的工作成果**——若能，就是合格的可操作知识体系。核心价值：让知识**可执行、可传递、可复用**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Skills 在 Claude Code 架构中属于哪一层？它与 Tools、SubAgent 分别是什么关系？
> 2. 六讲按哪两层能力体系划分？分别解决什么问题？
> 3. 四种设计模式（模板/脚本/分层/隔离）各自作用是什么？为什么说生产级 Skill 通常组合多种？
> 4. `disable-model-invocation: true` 的含义与作用？为什么任务型 Skill 要加它？
> 5. 在遗留 Java 改造案例中，Phase 1-4 分别由谁执行、产出什么？
> 6. "Skill 管 Agent" 与 "Agent 载 Skill" 是两种什么原子方向？
> 7. 第 9-14 讲每讲的核心方法论分别是什么？
> 8. 脱离 Anthropic 原生环境后 Skills 会退化成什么？哪些原生能力会丢失？
> 9. Skills 出圈成为行业标准的三属性是什么？为什么"格式趋近纯知识，采纳成为必然"？
> 10. 判断 Skill 设计水平的终极检验标准是什么（时间指标）？

## 相关笔记

- [[Claude Code]]
- [[Skills]]
- [[Subagent|SubAgent]]
- [[Agent Harness]]
- [[Hooks]]
- [[CLAUDE.md]]
- [[MCP]]
- [[工具调用|Tools]]
- [[提示工程]]
- **渐进式披露**
- **知识ROI**
- [[Agent]]
