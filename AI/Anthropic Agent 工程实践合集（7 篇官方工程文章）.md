---
title: "Anthropic Agent 工程实践合集（7 篇官方工程文章）"
source: "（7 篇 Anthropic 官方工程博客文章，详见正文各篇 source 注记）"
author: "Anthropic（Lance Martin、Barry Zhang、Mahesh Murag 等）"
tags:
  - AI
  - Agent
  - Agentic Coding
  - Claude Code
  - 工程实践
  - 复习笔记
date: 2026-12-15
type: review-note
pages: 7
status: 精读完成
rating: 核心必复习
source_format: "网页文章打印版 PDF（单页，无实质分页；以小节编号组织，不伪造页码）"
source_chars: 149584
fusion_note: "本笔记由 New 目录中 7 篇高度关联的 Anthropic 官方工程文章融合而成（详见文末「篇目来源与融合说明」）；按用户要求，相关联文件融合为单一笔记，各篇小节全部保留、零折叠。"
---

# Anthropic Agent 工程实践合集（7 篇官方工程文章）

> [!abstract] 为什么融合成一篇
> 这 7 篇均出自 Anthropic 官方工程博客，围绕同一条主线——**如何把 Claude 从"聪明的模型"工程化为"可靠的生产级 Agent"**，彼此大量交叉引用（harness ↔ context ↔ skills ↔ 基础设施 ↔ idea-to-production ↔ 大代码库 ↔ 安全）。分散成 7 篇会割裂这条主线，故按你的要求**融合为单一笔记**，并保留每篇的完整小节结构与独立检查清单。
>
> 合集的七篇：① Agent Harness 设计的三种模式 ② 上下文工程 ③ Agent Skills ④ Claude Code 大代码库最佳实践 ⑤ 别让基础设施拖慢 Agent（Notes from the Field）⑥ 从想法到生产 Agent（Notes from the Field）⑦ 企业编码 Agent 安全指南。

> [!tip] 阅读顺序建议
> 建议按"**模型之外：harness 与 context → 能力封装：skills → 规模化：大代码库 → 落地：基础设施与 idea-to-production → 兜底：安全**"的顺序复习，即篇一→篇二→篇三→篇四→篇五→篇六→篇七。篇一/篇二是**心智模型**，篇三/篇四/篇七是**可迁移的工程组件**，篇五/篇六是**组织落地方法**。

> [!warning] 页码说明（全篇统一）
> 这 7 篇原文是**网页文章打印成的单页 PDF**（每篇仅 1 个物理页，无实质分页），因此**笔记不标注（pXX）页码**，以原文小节编号组织。这是遵循"无有效分页则不伪造页码"的原则。Atlassian 的图片版 playbook 有真实印刷页码，单独成篇并标注。

---

> [!info] 七篇之间的关联地图（跨篇速查）
> - **[[Agent Harness]]**（篇一）是总纲：harness = 环绕模型的循环/工具/上下文管理/护栏；核心是随模型变强不断"拆掉假设"。
> - **[[上下文工程]]**（篇二）是篇一"让 Claude 管理自己的 context"的展开：动态上下文检索、compaction、结构化笔记、子代理。
> - **[[Agent Skills]]**（篇三）是篇一/篇二"渐进式披露"能力的封装形态：把领域专长打包成可按需加载的文件夹。
> - **大代码库实践**（篇四）把 harness 的组件（CLAUDE.md / Hooks / Skills / LSP / MCP / Subagents）落到百万行monorepo 场景，是篇一+篇三的工程化落地。
> - **基础设施**（篇五）与 **idea-to-production**（篇六）是该 harness 从原型到生产所需的**组织与平台前提**，二者互为表里（篇六的 Phase 2/3 大量引用篇五的 6 要素栈）。
> - **安全指南**（篇七）给整个链路加上**权限边界与防御层**，明确与 AI-Native SDLC 手册配套。

---

## 篇一 Agent Harness 设计：三种模式

> [!abstract] 主线
> Anthropic 联合创始人 Chris Olah 说生成式 AI 系统「more grown than built」——研究者设定生长条件，但涌现出的结构与能力并不总是可预测。由此带来的工程难题是：[[Agent Harness]] 编码的是「Claude 自己做不到什么」的假设，而随着模型变强，这些假设会不断过期。全文给出三种让应用跟上 Claude 进化、同时平衡时延与成本的模式：**① 用模型已知的（use what Claude knows）；② 追问能停掉什么（what you can stop doing）；③ 谨慎划定边界（carefully set boundaries）**。最终落点是同一个动作：持续剪掉 scaffolding 里的死重（dead weight）。

> [!tip] 本篇定位
> 这是一篇「反脚手架」的文章：主线不是「加什么」，而是「模型已经会了以后，删什么」。复习时把每个小节都读成一条假设检验——原假设是什么、怎么测、测完删了什么。

### 1. Lean on the model, not the harness: use what Claude knows

**核心考点**：优先使用 Claude 已经理解透彻的工具，而不是为 agent 专门发明工具。

- 时间线与硬数据：**2024 年末**，**Claude 3.5 Sonnet** 在 **SWE-bench Verified** 上达到 **49%**（当时 SOTA），而它**只有两个工具**：`bash` 与 `text editor`（用于查看、创建、编辑文件）。
- [[Claude Code]] 就建立在这同一组工具之上。原文强调：`bash` **并非为构建 agent 而设计**，但它是 Claude 会用、且会越用越好的工具。
- 关键机制：Claude 会把这些通用工具**组合**成更高层模式。原文明说 [[Agent Skills]]、[[程序化工具调用]]（programmatic tool calling）、[[记忆工具]]（memory tool）**全部由 bash + text editor 组合而成**。

| 组合出的能力 | 底层通用工具 | 原文依据 |
|---|---|---|
| [[Agent Skills]] | bash + text editor | "built from the bash and text editor tools" |
| [[程序化工具调用]] | bash + text editor | 同上 |
| [[记忆工具]] | bash + text editor | 同上 |

> [!note] 核心考点
> 49% SWE-bench Verified 不是在复杂专用 agent 框架上取得的，而是**仅靠 bash + text editor**。这是全文最重要的一条证据：通用工具的「模型熟悉度」比专用脚手架更值钱。

> [!warning] 反直觉点
> `bash` 不是为 agent 设计的——这不是缺点而是优点。不要用「工具不够 agent-native」作为替换理由；原文的逻辑是「Claude 懂它，且随时间会更强」。

> [!info] 建议复习原书图表：Scores on the SWE-bench Verified benchmark across Claude model versions
> 该处语料**只有图注、无实际图像**。核心结论：SWE-bench Verified 的分数演进来自**模型版本迭代本身**，而非 harness 变复杂——这正是「lean on the model」的实证支撑。

> [!info] 建议复习原书图表：Programmatic tool calling, skills, and memory are compositions of our bash and text editor tools
> 该处语料**只有图注、无实际图像**。核心结论：高层能力不是新增原子工具，而是**对同一小组通用工具的组合**，因此底座越稳、上层越省。

### 2. Strip your agent harness down: ask what you can stop doing

**核心考点**：harness 编码的假设应被持续检验。原文给出三条具体的「交还控制权」路径：交还编排、交还上下文管理、交还持久化。

#### Let Claude orchestrate its own actions

- **被质疑的默认假设**：每个工具结果都要回流进 Claude 的 context window，才能决定下一步动作。
- 成本论证：用 token 处理工具结果可能**慢、贵且不必要**——尤其当结果只需传给下一个工具，或 Claude 只在意输出的一小片时。
- 反例：读一张大表只为推理某一列，整张表落入上下文，**Claude 为每一条它不需要的行付 token 钱**。在工具设计里加硬编码过滤器（hard-coded filters）虽能缓解，但**没有解决根本问题：编排决策仍是 harness 在做，而 Claude 更有资格做**。
- **做法**：给 Claude 一个代码执行工具（如 bash 或语言特定 REPL）。Claude 写代码表达工具调用及其间逻辑；只有**代码执行的输出**进入 context window。

| 维度 | 旧模式（harness 编排） | 新模式（Claude 编排） |
|---|---|---|
| 谁决定结果是否进上下文 | harness 默认全进 | Claude 用代码决定 pass through / filter / pipe |
| 进入上下文的内容 | 每个工具结果 | 仅代码执行的输出 |
| 硬编码过滤器 | 需预先写死，治标 | 由 Claude 在代码中表达，治本 |
| 能力外推 | 专用编排逻辑 | 强编码模型 ≈ 强通用 agent |

- **硬数据**：BrowseComp（测试 agent 网页浏览能力的基准）上，给 **Opus 4.6** 过滤自身工具输出的能力，准确率从 **45.3% → 61.6%**。

> [!note] 核心考点
> 编排决策从 harness 迁移到模型。因为代码是 Claude 编排动作的通用方式，**强编码模型同时就是强通用 agent**——非编码评测也受益（BrowseComp 45.3%→61.6%）。

> [!warning] 易错点
> 硬编码过滤器 ≠ 给 Claude 代码执行工具。前者仍是 harness 替模型做编排决策；原文明确说前者「does not address the fact that the agent harness is making an orchestration decision that Claude is better positioned to make」。

> [!info] 建议复习原书图表：Claude calls tools, which are executed in an environment
> 该处语料**只有图注、无实际图像**。核心结论：工具调用发生在环境中，模型与执行环境分离，才有「结果不必全部回流」的空间。

> [!info] 建议复习原书图表：Claude can write code that expresses tool calls and the logic between them
> 该处语料**只有图注、无实际图像**。核心结论：把「调用 + 中间逻辑」写成代码，编排权就从 harness 转到模型。

#### Let Claude manage its own context

- **场景**：任务特定上下文决定 Claude 如何使用 bash / text editor 这类通用工具。
- **被质疑的默认假设**：system prompt 应当手工写入任务特定指令。问题在于——**预加载指令无法跨多任务扩展**：每加一个 token 都消耗 Claude 的 [[注意力预算]]，且为很少用到的指令预加载上下文是浪费。
- **做法一（[[渐进式披露]]）**：给 Claude 访问 skills 的能力。每个 skill 的 **YAML frontmatter 是一段简短描述**，预加载进上下文作为内容概览；当任务确实需要时，Claude 调用 read file 工具**逐步展开**完整 skill。
- **做法二（反向操作）**：[[context editing]] —— 与 skills 相反，它**选择性地移除**已过时或无关的上下文，例如旧工具结果、thinking blocks。
- **做法三（[[子代理]]）**：Claude 越来越擅长判断何时 fork 进一个全新 context window 来隔离某项工作。硬数据：在 **BrowseComp** 上，Opus 4.6 生成子代理的能力比**最佳单 agent 运行**提升 **2.8%**。

> [!warning] 语料未给参数（不要编造）
> 本小节原文只说 skill 的 YAML frontmatter 是「short description」预加载，**没有给出「每个 skill 约 100 tokens」或「指令 <5k tokens」这类具体数字**。复习时不要补写不存在的 token 预算。

> [!note] 核心考点
> skills = 让模型**自己组装**上下文（需要时再读）；context editing = 让模型**自己删**上下文（旧结果、思考块）。二者是同一控制权移交的一正一反。

> [!info] 建议复习原书图表：Claude can use skills to progressively disclose task-relevant context
> 该处语料**只有图注、无实际图像**。核心结论：先给轻量索引（frontmatter），按需加载全文，从而把注意力预算留给真正相关的信息。

#### Let Claude persist its own context

- **场景**：长时运行 agent 会超出单个 context window。
- **被质疑的默认假设**：记忆系统应依赖模型外部的检索基础设施（retrieval infrastructure）。原文的做法是：给 Claude 简单方式**自己选择要持久化什么**。
- **[[compaction]]**：让 Claude 总结过去上下文，以在长程任务上维持连续性。原文指出经过多个版本，Claude 更擅长选择「记什么」。
- **硬数据（BrowseComp，一个 agentic search 任务）**：

| 模型 | compaction budget 变化时的表现 | 原文数值 |
|---|---|---|
| Sonnet 4.5 | **无论给多少 budget 都持平** | 43%（flat） |
| Opus 4.5 | 随 setup 扩展 | 68% |
| Opus 4.6 | 同一 setup 下 | 84% |

- **记忆文件夹（memory folder）**：让 Claude 把上下文写入文件、需要时再读。硬数据：**BrowseComp-Plus** 上，给 Sonnet 4.5 一个 memory folder，准确率 **60.4% → 67.2%**。
- **长期游戏 Pokémon（跨领域证据）**：

| 模型 | 记忆写法 | 14,000 步后状态 |
|---|---|---|
| Sonnet 3.5 | 把记忆当**转录稿**，记录 NPC 说了什么而非重要的事 | **31 个文件**，含两个关于毛虫 Pokémon 的近似重复文件；仍停在**第二个城镇** |
| Opus 4.6 | 写**战术笔记** | 同样步数下 **10 个文件**、已按目录组织；拿到 **3 枚道馆徽章**；另有一个从自身失败中提炼的 learnings 文件 |

> [!note] 核心考点
> Sonnet 4.5 在 BrowseComp 上 **43% 与 compaction budget 无关**——这条「平台期」证据说明：预算不是瓶颈，**模型选择记什么的能力**才是。Opus 4.5→68%、Opus 4.6→84% 是同一 setup 下的能力跃迁。

> [!warning] 易混淆：三组 BrowseComp 数字不是同一实验
> 45.3%→61.6%（工具输出过滤）、+2.8%（子代理）、43%/68%/84%（compaction budget）、60.4%→67.2%（memory folder / BrowseComp-Plus）来自**不同 setup 与不同基准版本**，不可横向相减或直接比较。

> [!warning] 语料未给参数（不要编造）
> 原文对 compaction 的触发条件只写到「nearing the context window limit」，**没有给出具体触发阈值数字**（如剩余多少 token 触发）。不要补写。

> [!info] 建议复习原书图表：Claude can persist context to a memory folder
> 该处语料**只有图注、无实际图像**。核心结论：写文件 = 把记忆移出有限的 context window，需要时再读回，是长程连续性的物理基础。

> [!info] 建议复习原书图表：Pokémon 长期游戏（31 文件 vs 10 文件；第二城镇 vs 三枚徽章）
> 语料只有伴随文字、无实际截图。核心结论：同样的 14,000 步，记忆**质量**（战术笔记 vs 转录稿）而非数量，决定 agent 能否推进到第三、第四个城镇。

### 3. Set boundaries carefully in your harness design

**核心考点**：前两节讲「删」，本节讲**保留哪些脚手架**——harness 提供结构，用于强制 UX、成本与安全边界（UX, cost, or security）。

#### Design context to maximize cache hits

- **[[Messages API]] 是无状态的**：Claude 看不到之前轮次的对话历史。因此 harness 必须在**每一轮**把新上下文连同所有历史动作、工具描述、指令一起打包。
- **[[prompt caching]] 机制**：可基于设定的断点（[[cache breakpoint]]）缓存 prompt。Claude API 把断点之前的上下文写入缓存，并检查是否与先前缓存条目匹配。
- **成本硬数据**：缓存 token 的成本是基础输入 token 的 **10%**。
- **五条原则表（按原文照抄重构）**：

| Principle | Description |
|---|---|
| Static first, dynamic last | Order requests so that stable content (system prompt, tools) come first. |
| Messages for updates | Append a `<system-reminder>` in messages instead of editing the prompt. |
| Don't change models | Avoid switching models during a session. Caches are model-specific; switching breaks them. If you need a cheaper model, use a subagent. |
| Carefully manage tools | Tools sit in the cached prefix. Adding or removing one invalidates it. For dynamic discovery, use tool search, which appends without breaking cache. |
| Update breakpoints | For multi-turn applications (e.g., agents), move the breakpoint to the latest message in order to keep the cache up-to-date. Use auto-caching for this. |

> [!note] 核心考点
> 缓存命中率由**前缀稳定性**决定。工具位于缓存前缀里，增删一个工具就失效——需要动态发现时用 [[tool search]]（追加而不破坏缓存）；需要便宜模型时用 [[子代理]]，不要在同一个 session 里换模型（缓存是模型特定的）。

> [!warning] 语料未给参数（不要编造）
> 原文只给出「缓存 token = 基础输入 token 成本的 10%」这一级对比，**没有出现「token 成本三级表」**。不要补写不存在的档位或价格。

> [!tip] 复习建议
> 把五条原则记成一句口诀：**静在前、动在后；更新放 messages；不换模型；慎动工具；断点跟着最新消息走（auto-caching）**。

#### Use declarative tools for UX, observability, or security boundaries

- **问题**：Claude 未必知道应用的安全边界或 UX 界面。Claude 发出工具调用，由 harness 处理。bash 给了 Claude 宽泛的程序化行动力，但**给 harness 的只有一个命令字符串**——每个动作形状都一样。
- **做法**：把动作提升为**专用工具 / [[declarative tools]]**，harness 就获得一个动作专属的钩子（hook），带**类型化参数**（typed arguments），可拦截、门控、渲染、审计（intercept, gate, render, audit）。
- **三类判据**：

| 目标 | 原文示例 |
|---|---|
| 安全边界 | 可逆性（reversibility）常是好判据；难以撤销的动作如**外部 API 调用**可用用户确认来门控 |
| 防覆盖 | `edit` 这类写入工具可加入**陈旧性检查**（staleness check），避免 Claude 覆盖自上次读取后已变化的文件 |
| UX | 渲染成 modal 清晰展示问题、给多个选项、阻塞 agent loop 直到用户反馈 |

- **可观测性**：动作是类型化工具时，harness 拿到结构化参数，可 log、trace、replay。
- **持续再评估**：Claude Code 的 **auto-mode**（**发表时处于 research mode**）在 bash 工具外加了安全边界——用**第二个 Claude 读命令字符串并判断安全性**。原文提醒：此模式可减少专用工具的需求，但**只应用于用户信任总体方向的任务**；高风险动作仍值得专用工具。

> [!note] 核心考点
> 提升为专用工具的收益是「harness 拿到 typed arguments」。bash 只给字符串，专用工具给结构，才有门控/渲染/审计/回放。

> [!warning] 易错点
> auto-mode 是「研究模式下的功能」，不是稳定承诺；且它是**用模型判断安全**，不是硬边界，不能据此省掉高风险动作的专用工具。

> [!info] 建议复习原书图表：Dedicated tools can be used for actions based upon security, UX, or observability considerations
> 该处语料**只有图注、无实际图像**。核心结论：同一动作经由专用工具暴露，harness 就从「只看命令字符串」升级为「可拦截的类型化钩子」。

### The future of agent harness design

- **总论**：Claude 智能的前沿一直在移动。**每一次能力阶跃都要重新测试「Claude 做不到什么」的假设**。
- **原文案例（"context anxiety"）**：在一个为长程任务构建的 agent 中，**Sonnet 4.5** 在感知到上下文上限逼近时会**过早收尾**。团队加了 **resets 清空 context window** 来应对这种「上下文焦虑」。到 **Opus 4.5** 时该行为消失——这些为补偿而加的 context resets **变成了 dead weight**。
- **收尾原则**：死重会**成为 Claude 性能的瓶颈**。应用中的结构与边界应被持续剪枝，判据永远是同一句：**what can I stop doing?**（我能停掉什么？）
- 原文末尾指向 `claude-api` skill 作为全部模式的实践入口。

> [!note] 核心考点
> 「context anxiety → 加 resets → 模型升级 → resets 变死重」是全文模式的微缩版：**为旧模型打的补丁，会在新模型上变成瓶颈**。剪枝判据 = what can I stop doing。

> [!warning] 易错点
> 不要把 resets 当成永久最佳实践。原文明确它是针对 Sonnet 4.5 特定行为的补偿，Opus 4.5 起已无必要。

#### 复习检查清单

- [ ] 1. 用哪两个工具、在哪一年、达到多少 SWE-bench Verified？（bash + text editor；2024 年末；49%）
- [ ] 2. Agent Skills / 程序化工具调用 / 记忆工具由什么组合而成？
- [ ] 3. 「每个工具结果都回流上下文」这一假设为何被质疑？大表例子与硬编码过滤器的局限？
- [ ] 4. BrowseComp 上 Opus 4.6 过滤自身工具输出，准确率从多少到多少？（45.3%→61.6%）
- [ ] 5. skills 的 YAML frontmatter 起什么作用？完整 skill 如何被逐步展开（渐进式披露）？语料给了 token 数吗？
- [ ] 6. context editing 与 skills 是什么关系？它移除哪两类上下文？
- [ ] 7. Opus 4.6 生成子代理在 BrowseComp 上比最佳单 agent 高多少？（2.8%）
- [ ] 8. BrowseComp 上 compaction budget 变化时 Sonnet 4.5 / Opus 4.5 / Opus 4.6 分别是多少？（43% 持平 / 68% / 84%）
- [ ] 9. memory folder 在 BrowseComp-Plus 上把 Sonnet 4.5 从多少提到多少？（60.4%→67.2%）
- [ ] 10. Pokémon 中 Sonnet 3.5 与 Opus 4.6 在 14,000 步后的文件数、徽章数、记忆写法差异？
- [ ] 11. 缓存 token 成本是基础输入 token 的百分之几？（10%）语料有三档价格表吗？
- [ ] 12. 五条 cache breakpoint 原则分别是什么？
- [ ] 13. 为什么不能在 session 中途换模型？工具增删为何破坏缓存？动态发现用什么替代？
- [ ] 14. 把动作提升为专用工具，harness 获得什么？edit 工具可加什么检查防覆盖？
- [ ] 15. Claude Code auto-mode 的发表状态与工作方式是什么？适用边界？
- [ ] 16. 「context anxiety」案例里加了什么补偿、为何后来变成 dead weight？

---

## 篇二 上下文工程（Context Engineering）

> [!abstract] 主线
> 应用 AI 的焦点从 [[提示工程]]（prompt engineering）转向 [[上下文工程]]（context engineering）：问题不再是「找对词句」，而是「**什么上下文配置最可能引出期望行为**」。上下文 = 采样 LLM 时纳入的 token 集合；工程目标是在 LLM 固有约束下优化这些 token 的效用。全文的统摄原则只有一句：**找到能最大化期望结果概率的最小高信号 token 集合**。因为注意力是有限预算，长程任务需要 compaction、结构化笔记、子代理三套技术绕开上下文窗口限制。

> [!tip] 本篇定位
> 这篇是「理论 + 配方」：先解释为什么上下文必须当稀缺资源管理（context rot、n² 注意力、注意力预算），再逐组件给出配方（system prompt / tools / examples / 检索），最后给长程三件套。复习时抓住「有限预算 → 最小高信号 → 动态策展」这条因果链。

### Context engineering vs. prompt engineering

- **定义对照**：

| 概念 | Anthropic 定义 | 关注点 |
|---|---|---|
| [[提示工程]] | 为获得最优结果而**撰写与组织 LLM 指令**的方法 | 怎么写有效 prompt，尤其是 system prompt |
| [[上下文工程]] | 在 LLM 推理期间**策展与维护最优 token（信息）集合**的一组策略，包括 prompt 之外可能落入上下文的所有信息 | 管理整个上下文状态 |

- **演进动机**：早期 LLM 工程中 prompting 占比最大，因为多数用例是**一次性分类或文本生成**。当转向能跨多轮推理、更长时域运行的 agent 后，需要管理整个上下文状态——原文列举为：**system instructions、tools、[[MCP]]（Model Context Protocol）、external data、message history** 等。
- **循环策展**：agent 在循环中不断生成与下一轮推理相关的数据，这些信息必须**循环提炼**（cyclically refined）。与「写一次 prompt」的离散任务不同，上下文工程是**迭代的**，每次决定传给模型什么时都发生一次策展。

> [!note] 核心考点
> 上下文工程是提示工程的**自然演进（natural progression）**，不是替代关系。关键差别：prompt engineering 是一次性写指令；context engineering 是每次推理前都重新策展整个上下文状态。

> [!warning] 易错点
> 「上下文」不只是 prompt——原文明确包含 tools、MCP、外部数据、消息历史等所有会落入上下文的信息。把上下文工程理解成「写更好的 system prompt」会漏掉大半。

### Why context engineering is important to building capable agents

- **[[context rot]]（上下文腐烂）**：[[needle-in-a-haystack]] 式基准研究发现——**上下文 token 数增加时，模型从上下文中准确召回信息的能力下降**。原文强调：不同模型退化速度不同，但**该特征在所有模型上都出现**。
- **稀缺性框架**：上下文必须当作**有限资源、边际收益递减**。类比人类工作记忆，LLM 有 [[注意力预算]]（attention budget）；**每引入一个新 token 都会消耗该预算**，因此需要精心策展。
- **架构根因（transformer）**：LLM 基于 transformer，每个 token 可关注整个上下文中的其他 token，n 个 token 产生 **n² 个成对关系**。上下文越长，捕捉这些关系的能力被摊薄，形成**上下文大小与注意力焦点之间的自然张力**。
- **训练分布根因**：模型的注意力模式来自训练数据分布，其中**短序列更常见**；因此对上下文级依赖的经验与专用参数更少。
- **[[position encoding interpolation]]（位置编码插值）**：让模型适配原本训练时的较小上下文来处理更长序列，但**对 token 位置理解有一定退化**。
- **结论形态**：这些因素是**性能梯度（performance gradient）而非断崖（hard cliff）**——模型在长上下文下仍然很强，只是信息检索与长程推理的精度低于短上下文。

> [!note] 核心考点
> context rot 是**全模型共有**的现象；根因是 transformer 的 n² 注意力关系 + 训练分布偏短序列。对策如位置编码插值有代价。结论是「梯度不是断崖」，但最强 agent 性能仍需精心管理。

> [!warning] 反直觉点
> 「窗口更大」不等于「可以用得更满」。原文明确：即便窗口变大，只要追求最强 agent 性能，上下文污染与相关性问题依然存在。

### The anatomy of effective context

**统摄原则**：在有限注意力预算下，好的上下文工程 = 找到**最小的高信号 token 集合**，最大化期望结果概率。逐组件配方如下。

**① System prompts —— 「正确的高度」（right altitude）**

- 要求：极其清晰、简单直接的语言，把想法放在 agent 的「正确高度」——两个失败模式之间的 **Goldilocks zone**：

| 极端 | 失败模式 |
|---|---|
| 一端 | 工程师把**复杂脆弱的 if-else 逻辑硬编码**进 prompt 以 eliciting 精确行为 → 脆弱、维护复杂 |
| 另一端 | **过于笼统的高层指引**，无法给 LLM 具体信号，或**错误假设共享上下文** |

- 最优高度：**足够具体以有效引导行为，又足够灵活以给出强启发式**。
- 结构化建议：用不同 section 组织 prompt，例如 `<background_information>`、`<instructions>`、`## Tool guidance`、`## Output description` 等，用 XML 标签或 Markdown 标题分隔：

```
<background_information>
<instructions>
## Tool guidance
## Output description
```

- 原文补充：**随着模型变强，具体格式的重要性在下降**。
- 目标：给出**完整勾勒期望行为的最小信息集合**。注意 minimal **不等于 short**——仍需给足信息 upfront 确保遵从。
- 起步法：先用**最好的模型测试一个最小 prompt**看表现，再按初始测试中发现的失败模式，**增量添加**清晰指令与示例。

> [!info] 建议复习原书图表：At one end... brittle if-else hardcoded prompts; at the other end... overly general or falsely assume shared context
> 该处语料**只有图注、无实际图像**。核心结论：prompt 质量是一条「高度」光谱，最优解在硬编码与笼统之间——既要具体信号，又别牺牲模型启发式。

**② Tools —— 高效契约**

- 工具定义了 agent 与「信息/行动空间」之间的契约，必须**token 高效**且**促成高效 agent 行为**。
- 原文引用《Writing tools for AI agents – with AI agents》：工具应被 LLM 良好理解、**功能重叠最小**；像良好代码库的函数一样**自包含、容错、用途极其清晰**；输入参数应**描述性强、无歧义、契合模型固有优势**。
- **最常见失败模式**：工具集**臃肿**、功能覆盖过多、导致选择歧义。原文判据：**人类工程师都无法确定该用哪个工具时，不能指望 AI agent 做得更好**。
- 策划一个**最小可用工具集**还带来更可靠的维护与长交互中的上下文剪枝。

**③ Examples（few-shot）**

- few-shot prompting 是公认最佳实践，原文**强烈建议继续采用**。
- **反面做法**：把一长串边缘案例塞进 prompt，试图穷尽每条规则——**不推荐**。
- **推荐做法**：策展一组**多样、典型（canonical）的示例**，有效描绘 agent 的期望行为。原文类比：对 LLM 而言，**示例是「一图胜千言」的「图」**。

> [!note] 核心考点
> 三类组件的共同准则：**informative yet tight**（信息充分但紧凑）。system prompt 找「正确高度」、tools 求最小可用集、examples 求多样典型而非穷举。

> [!warning] 易错点
> minimal ≠ short。为了「短」而删掉必要 upfront 信息，会破坏行为遵从；正确做法是先最小 prompt 跑通，再按失败模式加。

### Context retrieval and agentic search

- **agent 的极简定义**：**LLMs autonomously using tools in a loop**（LLM 在循环中自主使用工具）。原文指出业界正向这一范式收敛；模型越强，agent 自主度越高——能独立导航复杂问题空间、从错误中恢复。
- **范式转变**：从**嵌入式预训练检索**（embedding-based pre-inference time retrieval）转向 **"just in time"（即时）上下文策略**。

| 维度 | 预训练检索 | just-in-time 即时上下文 |
|---|---|---|
| 何时加载 | 推理前预处理全部相关数据 | 运行时按需动态加载 |
| 保留内容 | 数据本体 | 轻量**标识符**：文件路径、存储查询、网页链接 |
| 加载方式 | 预先塞入上下文 | 用工具在运行时把引用指向的数据载入 |

- **Claude Code 实例**：对大数据库做复杂数据分析——写针对性查询、存储结果、用 `head` / `tail` 等 Bash 命令分析海量数据，**从不把完整数据对象载入上下文**。原文类比人类认知：不背诵整个语料库，而靠文件系统、收件箱、书签等外部组织与索引系统按需取用。
- **元数据即信号**：引用的元数据（显式提供或直觉可知）提供高效精炼行为的机制。例：文件系统里 `test_utils.py` 在 `tests` 文件夹与在 `src/core_logic/` 含义不同；**文件夹层级、命名约定、时间戳**都是重要信号。
- **[[渐进式披露]]（progressive disclosure）**：agent 通过探索逐步发现相关上下文，每次交互产生的信息决定下一步决策——**文件大小暗示复杂度、命名约定暗示用途、时间戳可代理相关性**。agent 逐层组装理解，工作记忆只留必要内容，其余靠笔记持久化。
- **代价**：运行时探索**比取回预先计算的数据慢**；且需要「有主见且深思熟虑的工程」来保证 LLM 有正确的工具与启发式。缺乏引导时，agent 会误用工具、追死胡同、漏掉关键信息，浪费上下文。
- **混合策略（hybrid）**：部分数据 upfront 取回求速度，其余自主探索。[[Claude Code]] 即混合模型——`CLAUDE.md` 文件**朴素地 upfront 落入上下文**，而 `glob`、`grep` 等原语让它**即时导航**环境、绕过陈旧索引与复杂语法树。
- **适用域**：混合策略更适合内容**不太动态**的场景，如**法律或金融**工作。原文总建议：**"do the simplest thing that works"**。

> [!note] 核心考点
> agent = LLM 在循环中自主用工具。即时上下文只保留轻量标识符，用工具在运行时载入——靠元数据（路径/命名/时间戳）与渐进式披露逐层建立理解。

> [!warning] 易错点/权衡
> 即时探索**更慢**，且对工具与启发式要求更高。不是越「自主」越好——决策边界取决于任务；在动态性低的领域，混合策略更优。

> [!tip] 复习建议
> 记住 Claude Code 的双轨：`CLAUDE.md`（upfront）+ `glob`/`grep`（just-in-time）。这是「混合策略」最具体的记忆锚点。

### Context engineering for long-horizon tasks

**问题定义**：长程任务要求 agent 在**token 数超出上下文窗口**的动作序列中保持连贯、上下文与目标导向；跨度从**数十分钟到数小时**，例如大型代码库迁移、综合研究项目。

**关键判断**：等待更大窗口不是解法——可预见未来里，各尺寸窗口都会受**上下文污染与信息相关性**困扰（至少在追求最强 agent 性能时）。原文给出三套直接应对污染约束的技术：[[compaction]]、[[结构化笔记]]（structured note-taking）、多 agent 架构。

#### Compaction

- **定义**：把接近上下文上限的对话**摘要其内容，并用该摘要重启一个新 context window**。通常是长程 coherence 的**第一杠杆**。
- **本质**：**高保真蒸馏**上下文内容，使 agent 以最小性能损失继续。
- **Claude Code 实现**：把消息历史传给模型**摘要压缩最关键细节**；保留**架构决策、未解决 bug、实现细节**，丢弃**冗余工具输出与消息**；随后 agent 带着压缩上下文**加上 5 个最近访问的文件**继续。
- **艺术所在**：取舍「保留 vs 丢弃」。**过度压缩**会丢失当时不显眼、后来才关键的微妙上下文。
- **调参法**：在复杂 agent traces 上精心调 prompt——**先最大化 recall**（确保捕捉每条相关信息），**再迭代提升 precision**（剔除多余内容）。
- **低垂果实**：清理工具调用与结果——工具在历史深处调用过后，agent 为何还要看原始结果？**工具结果清除**是**最安全、最轻触**的压缩形式，最近作为功能在 Claude Developer Platform 上线（即 [[工具结果清除]]）。

> [!warning] 语料未给参数（不要编造）
> compaction 的触发阈值原文只写「nearing the context window limit」，**未给出具体数字**；「5 个最近访问的文件」是 Claude Code 的具体实现参数，勿与其他实现混淆。

> [!note] 核心考点
> compaction 顺序是 **recall 优先、precision 次之**；最轻的压缩是清除工具结果。Claude Code 的具体配方 = 摘要 + 5 个最近文件。

#### Structured note-taking

- **定义**：又称 [[agentic memory]]——agent 定期把笔记**写入上下文之外的持久化记忆**，之后再**拉回**上下文。
- **优势**：以极小开销提供持久记忆。例：Claude Code 建 to-do list、自定义 agent 维护 `NOTES.md`——让 agent 在几十次工具调用间追踪进度，保住否则会丢失的关键上下文与依赖。
- **Pokémon 跨领域证据**：agent 在**数千步**中维持精确计数，例如「过去 **1,234 步**我一直在 Route 1 训练 Pokémon，Pikachu 已升 **8 级**，目标是 **10 级**」。在**没有任何关于记忆结构的提示**下，它自行发展出已探索区域的地图、记住已解锁的关键成就、维护战斗策略笔记以学习哪种攻击对哪种对手最有效。
- **跨重置连贯**：context 重置后，agent **读取自己的笔记**，继续长达数小时的训练序列或地牢探索——这种跨摘要步骤的连贯性，是单靠上下文窗口无法实现的长程策略。
- **工具支持**：随 **Sonnet 4.5** 发布，在 Claude Developer Platform 上以**公开 beta** 推出 [[记忆工具]]，通过**文件系统**更方便地存储与查阅上下文外信息，使 agent 逐步建立知识库、跨会话维护项目状态、引用先前工作。

> [!note] 核心考点
> 结构化笔记 = 把记忆写在上下文之外，按需读回。Pokémon 的 1,234 步 / 8→10 级是「精确计数 + 自发结构」的具体证据；记忆工具（Sonnet 4.5 公开 beta、文件系统）是其平台实现。

#### Sub-agent architectures

- **定义**：不由一个 agent 维护整个项目状态，而由**专用[[子代理]]用干净的上下文窗口处理聚焦任务**。主 agent 用**高层计划**协调，子代理做深度技术工作或用工具找信息。
- **token 账本**：每个子代理可能**广泛探索、耗费数万 token 甚至更多**，但只回传**精炼摘要**——通常 **1,000–2,000 tokens**。
- **收益**：清晰的关注点分离——详细搜索上下文**隔离在子代理内**，主 agent 专注综合分析。原文引用《How we built our multi-agent research system》：该模式在复杂研究任务上**显著优于单 agent 系统**。
- **三法选择表（按任务特征）**：

| 技术 | 适用任务 |
|---|---|
| [[compaction]] | 需要大量来回对话（extensive back-and-forth）、维持对话流的任务 |
| [[结构化笔记]] | 有清晰里程碑的迭代式开发（iterative development） |
| 多 agent 架构 | 并行探索有回报的复杂研究与分析（complex research and analysis） |

- **总论**：即便模型持续进步，**跨延长交互维持连贯性**仍是构建更有效 agent 的核心挑战。

> [!warning] 易错点
> 子代理的价值在于「隔离详细搜索上下文 + 只回传 1,000–2,000 token 摘要」，不是把任务随便切碎。回传若不是浓缩摘要，就失去了 token 隔离意义。

### Conclusion

- **根本转变**：构建 LLM 应用的挑战不再是 crafting 完美 prompt，而是**在每一步精心策展哪些信息进入模型有限的注意力预算**。
- **统一原则**：无论是长程任务的 compaction、token 高效工具、还是即时环境探索，统摄原则不变——**找到能最大化期望结果概率的最小高信号 token 集合**。
- **趋势判断**：更聪明的模型需要**更少的规范性工程（less prescriptive engineering）**，agent 以更高自主度运行。
- **不变项**：即便能力扩展，**把上下文当作珍贵、有限的资源**仍是构建可靠高效 agent 的中心。
- 入口：Claude Developer Platform + memory and context management cookbook。

> [!note] 核心考点
> 全文闭环：有限注意力预算 → 最小高信号 token → 动态策展 → 长程靠 compaction / 笔记 / 子代理。模型越强越「少规范」，但「上下文是稀缺资源」这条不变。

> [!warning] 语料未给数据（不要编造）
> 本篇未给出 compaction 的具体触发阈值、也没有「每 skill token 数」等数字（这些出现在篇一的语料里且同样未给）。两篇均不应补写外部数字。

#### 复习检查清单

- [ ] 1. [[上下文工程]] 与 [[提示工程]] 的定义差异？（一次性写指令 vs 每次推理前策展整个上下文状态）
- [ ] 2. 原文列举的「整个上下文状态」包含哪些？（system instructions、tools、MCP、external data、message history）
- [ ] 3. 什么是 [[context rot]]？它在所有模型上都出现吗？transformer 的 n 个 token 产生多少成对关系？（n²）
- [ ] 4. 训练分布偏短序列、[[position encoding interpolation]] 各带来什么问题？为何是「性能梯度而非断崖」？
- [ ] 5. system prompt 的「正确高度」Goldilocks zone 指哪两个失败模式之间？推荐的分节标签有哪些？
- [ ] 6. minimal 是否等于 short？起步法是什么？
- [ ] 7. 工具集最常见的失败模式是什么？原文的判断判据是什么？few-shot 推荐与不推荐的做法？
- [ ] 8. 原文给 agent 的极简定义是什么？
- [ ] 9. just-in-time 上下文保留什么、何时加载？Claude Code 用哪些 Bash 命令分析大数据？（`head`、`tail`）
- [ ] 10. 哪些元数据为 agent 提供信号？[[渐进式披露]] 如何逐层建立理解？
- [ ] 11. 混合策略中 Claude Code 的 upfront 与 just-in-time 分别用什么？（`CLAUDE.md` / `glob`+`grep`）适合哪些领域？
- [ ] 12. [[compaction]] 的定义与 Claude Code 具体配方是什么？（摘要 + 5 个最近文件）触发阈值语料给了吗？
- [ ] 13. 调 compaction prompt 的顺序是什么？（先 recall 后 precision）最轻的压缩形式是什么？
- [ ] 14. [[结构化笔记]] 中 Pokémon 追踪的精确计数例子是什么？（1,234 步 / 8→10 级）[[记忆工具]] 在哪个模型发布、什么形态、基于什么系统？
- [ ] 15. [[子代理]] 耗费多少 token、回传多少 token？（耗费数万+，回传 1,000–2,000）
- [ ] 16. compaction / 笔记 / 多 agent 三法分别适用什么任务？全文统一原则是什么？

## 篇三 Agent Skills：从构建专用 Agent 到构建技能

> [!abstract] 本篇主线
> 2024 年末之后，[[MCP]] 成为 agent 连接标准、[[Claude Code]] 成为通用编码 agent、[[Claude Agent SDK]] 提供开箱即用的生产级 agent；但 Anthropic 反复撞上同一个缺口：**agent 有智能与能力，却不一定有做真实工作的专业知识（expertise）**。结论是停止为每个领域造专用 agent，改为给通用 agent 装配 [[Agent Skills]]——把工作流、最佳实践、脚本打包成 agent 可按需发现与加载的文件夹。技术上「code is all you need」，工程上「expertise is what you're missing」，产品上靠 [[渐进式披露]] 让数百个技能不挤爆上下文。

> [!tip] 本篇定位
> 复习时把全文读成一条迁移链：**专用 agent → 通用 agent（代码即接口）→ 通用 agent + 技能（专业知识即插即用）**。所有数字（64 / 1,024 / 100 tokens / 5k tokens / 2,500+ 行 / 70+ 平台）都要能脱书复述。

### The new paradigm: code is all you need

**核心考点**：代码已经变成 agent 的**通用接口**，因此不再为每个领域造一个 agent，而是造通过代码工作的通用 agent。

- 过去的假设：编码 agent、研究 agent、金融 agent、营销 agent「each seemed to need its own tools and scaffolding」；行业最初拥抱**领域专用 agent** 模式。
- 收敛后（`converged`）的判断：随着模型智能与 agent 能力提升，**代码不只是一种用例，而是 agent 完成几乎任何数字工作的接口**。
- [[Claude Code]] 是编码 agent，但同时也是「a general-purpose agent that happens to work through code」。
- 硬例子（生成金融报告）：调用 API 做调研 → 把数据存入文件系统 → 用 Python 分析 → 综合出洞察。**全部通过代码完成**，脚手架简单到只剩 `bash` + 文件系统。

> [!note] 关键结论
> 「通用能力」与「专业知识」不是一回事。代码让通用性成立，但不会自动带来领域专长——这正是下一篇小节的缺口。

> [!warning] 易混点
> 不要读成「Claude Code 只能写代码」。原文说的是 Claude Code 用代码作为**做事的接口**，因此能做金融报告这类非编码任务。

### The missing piece: domain expertise

**核心考点**：通用 agent 擅长推理新问题，但缺少资深专业人士积累的、组织专属的知识。

- 报税类比：你愿意让**从第一性原理推导的数学天才**报税，还是让**报过几千份税表的资深税务师**报税？多数人选后者——不是因为更聪明，而是因为有**正确的专长（the right expertise）**。
- 当前 agent 就像那位数学天才：擅长推理新情境，但常常**缺少重要上下文**、**难以吸收组织的专业知识**、**不会从重复任务中自动学习**。
- 在恰当指导下它们能做惊人之事；缺口由 [[Agent Skills]] 补上——把专业知识打包成 agent 可以**逐步访问与应用**的格式。

> [!note] 核心考点
> Skills 补的是「expertise」而不是「intelligence」。这是全文最核心的区分，也是后面「为什么不停造专用 agent」的答案。

### What are Agent Skills?

**核心考点**：技能是**文件夹**，把领域专长与流程性知识（instructions、scripts、reference files）打包成任何兼容 agent 都能在任务需要时发现并加载的格式。

- 简单性是刻意设计的：文件是**通用原语（universal primitive）**，可以直接用 Git 版本控制、存到 Google Drive、分享给团队。
- 因此技能创建**不限于工程师**：产品经理、分析师、领域专家已经在用技能固化自己的工作流。
- 完整参考见 Agent Skills 文档；开放规范见 Agent Skills specification。

> [!info] 补充
> 此处语料只给出定义与「see the Agent Skills documentation / specification」的指引，**未附规范全文**；不要凭外部记忆补字段，字段规则以紧邻的「What is a SKILL.md file?」小节为准。

### What is a SKILL.md file?

**核心考点**：[[SKILL.md]] 是每个技能**唯一必需的文件** = YAML frontmatter（`name` + `description`）+ 其后 agent 遵循的 Markdown 指令。

| 字段 | 规则（原文硬参数） | 作用 |
|---|---|---|
| `name` | **最多 64 字符**；只能用**小写字母、数字、连字符**；**不能含 XML 标签**，也**不能含保留词 `Anthropic` / `Claude`** | 技能标识 |
| `description` | **非空**，**最多 1,024 字符**；**不得含 XML 标签**；必须说明**技能做什么、何时使用** | agent 用它**匹配请求**并决定是否触发 |

- 除 [[SKILL.md]] 外，开放规范定义 3 个**可选文件夹**：[[scripts/]]（可执行代码）、[[references/]]（agent 按需加载的文档）、[[assets/]]（模板与其他资源）。

> [!warning] 易错：字段约束不可串台
> 语料把「禁 XML 标签 + 禁保留词 `Anthropic`/`Claude`」写在 **`name` 字段**名下；对 `description` 只明确写了「no XML tags」与「必须说明做什么/何时用」。不要把保留词禁令张冠李戴到 description 上当作原文事实。

> [!warning] 语料缺失
> 原文写「The next section shows a minimal frontmatter example」，但语料中**没有出现该示例代码块**。下面只按已述字段规则整理**字段骨架（非原文示例）**：
> ```yaml
> name: <≤64 字符，仅小写字母/数字/连字符>
> description: <非空，≤1024 字符，含 what + when，无 XML 标签>
> ```
> 不要把这个骨架当成原文给出的具体技能示例。

### How do Agent Skills work? Progressive disclosure

**核心考点**：[[渐进式披露]]（progressive disclosure）保护上下文窗口并让技能可组合——运行时**只把元数据（frontmatter 的 name + description）给模型**；Claude 判定需要时才读完整 [[SKILL.md]]；更深层细节放在 `references/`，**只在需要时加载**。

原文三级加载表（照录重构）：

| Level | When it loads | Approximate token cost | What it contains |
|---|---|---|---|
| Metadata | At startup | **About 100 tokens per skill** | Name and description |
| Instructions | When the skill is triggered | **Under 5k tokens** | The SKILL.md body |
| Resources and code | As needed | **None until accessed; scripts return only their output** | Reference files, scripts, templates |

- 这套三级结构意味着可以给 agent 装配**数百个技能**而不压垮上下文窗口。
- 记法：$100\ \text{tokens/skill}$（常驻）→ $<5\text{k tokens}$（触发时）→ $0$ 直到访问（脚本只回传输出）。

> [!note] 核心考点
> 三级成本是全篇最硬的考点：**约 100 / 低于 5k / 访问前为 0**。第三级的「0」不是「免费执行」，而是「脚本正文不进上下文，只回传输出」。

> [!info] 建议复习原书图表：三级渐进式披露示意（Metadata → Instructions → Resources and code）
> 语料中**保留的是表格而非图像**（即上面的三级加载表，无单独图片文件）。核心结论：**加载时机越靠后，常驻上下文成本越低**；因此技能数量可以横向扩展到数百个。

> [!tip] 复习建议
> 用一个技能做心算：装配 300 个技能时，启动期元数据约 $300\times100=30{,}000$ tokens；只有被触发的那一个才吃 <5k 的 SKILL.md 正文。这解释了「hundreds of skills」为什么可行。

### Skills can include scripts as tools

**核心考点**：把脚本作为工具，是对「传统工具」缺陷的修复。

| 传统工具的问题 | 代码作为工具的性质 |
|---|---|
| 说明书写得差（poorly written instructions） | **自文档化（self-documenting）** |
| 模型不总能修改或扩展它们 | **可修改（modifiable）** |
| 常常把上下文窗口撑大 | **不必始终待在上下文里** |

- 真实案例：Claude 反复写同一个脚本来给幻灯片套用 Anthropic 风格，于是让 Claude **把这个脚本保存成它自己的工具**；`slide-decks.md` 里的文档只是**引用这个脚本**。

> [!warning] 语料缺失
> 原文说「Here's a real example」并称「The corresponding documentation in slide-decks.md simply references this script」，但语料中**既没有脚本代码块，也没有该 markdown 内容**。只能确认「保存脚本为工具 + 文档仅引用」这一事实，不要臆造脚本内容或文件名细节。

### Agent Skills vs. MCP: what's the difference?

**核心考点**：[[MCP]] 服务器把 agent **连到外部工具与数据**；技能给 agent **用好这些连接的流程性知识（procedural knowledge）**。两者天然协同，不是替代关系。

- 竞争分析技能示例：协调 **web search + 经 MCP 的内部数据库 + Slack 消息历史 + Notion 页面**，综合成一份完整报告。

原文四方式对比表（照录重构）：

| Option | What it provides | When it loads | Context cost | Trade-off |
|---|---|---|---|---|
| Agent Skills | Procedural knowledge and scripts | On demand | About 100 tokens per skill until triggered | Depends on a well-written description to trigger |
| MCP servers | Connections to external tools and data | When the agent calls them | Varies | Provide access, not know-how |
| Prompts | Conversation-level instructions for one-off tasks | Every conversation they're included in | Always in context | The same guidance gets repeated across conversations |
| Traditional tools | Fixed functions | Always available | Descriptions in context | The model can't always modify or extend them |

> [!note] 核心考点
> 一句话区分：**MCP 提供 access，Skills 提供 know-how**。表格里 MCP 的 trade-off 原文就是 "Provide access, not know-how"。

> [!warning] 易错点
> Skills 的触发**完全依赖 description 写得好**（"Depends on a well-written description to trigger"）。description 写砸了，技能装配了也不会被加载——这也解释了「How to create」最后一步为什么要反复改 description。

### The skills ecosystem

**核心考点**：已出现三类技能，按「谁建、给谁用」划分。

#### Foundational skills

- 提供**人人需要的核心能力**：文档、电子表格、演示文稿等。
- 编码文档生成与操作的**最佳实践**；可在公开仓库查看示例。

#### Partner skills

- 随着技能标准化 agent 与专用能力的交互方式，公司开始建技能让**自身服务可被 agent 访问**。
- 原文点名：**K-Dense、Browserbase、Notion** 等正在把服务直接集成进技能，在保持技能格式简洁的同时扩展 Claude 的领域能力。

#### Enterprise skills

- 组织构建**专有技能**，编码内部流程与领域专长。
- 捕获使 agent 真正可用于企业工作的**具体工作流、合规要求、机构知识（institutional knowledge）**。

> [!tip] 复习建议
> 三类只需记住主语：Foundational = 通用文档能力；Partner = 外部公司让服务 agent-accessible；Enterprise = 组织自己的私有流程与合规。

### Trends we see

**核心考点**：三大趋势——技能**越来越复杂**、**与 MCP 协同**、**非开发者也在建技能**；这些趋势反过来塑造技能设计与工具链。

#### Increasing complexity

- 早期技能只是简单的文档引用；现在出现**多步骤复杂工作流**，跨多个工具协调数据检索、复杂计算与格式化输出。

| 复杂度 | 技能示例 | 行数 | 能力 |
|---|---|---|---|
| Simple | "Status report writer" | **~100 行** | Templates and formatting |
| Intermediate | "Financial model builder" | **~800 行** | Data retrieval, **Excel modeling with Python** |
| Complex | "RNA sequencing pipeline" | **2,500+ 行** | 协调 **HISAT2、StringTie、DESeq2** 分析 |

> [!warning] 易错：别把 800 行与 2500+ 行串成同一个技能
> 「Excel modeling with Python」属于 **Intermediate 的 ~800 行 Financial model builder**；**2,500+ 行**是 **Complex 的 RNA sequencing pipeline**，做的是 HISAT2 / StringTie / DESeq2 协调。两者是不同档位。

#### Non-developer adoption

- 技能创建从工程师扩展到**产品经理、分析师、跨学科领域专家**。
- 硬数字：用 [[skill-creator]] 工具，交互式引导，**不到 30 分钟**就能创建并测试第一个技能。
- Anthropic 正在改进工具与模板，让任何人都能捕获并分享专长。

> [!note] 核心考点
> 30 分钟 + skill-creator 是「技能创建民主化」的硬证据，与前面「文件是通用原语、不限于工程师」首尾呼应。

### The complete architecture

**核心考点**：新兴 agent 架构由 4 层组合而成，每层职责清晰、可独立演进。

1. **[[Agent loop]]**：核心推理系统，决定下一步做什么。
2. **[[Agent runtime]]**：执行环境（code、filesystem）。
3. **[[MCP servers]]**：连接外部工具与数据源。
4. **[[Skills library]]**：领域专长与流程性知识。

原文的职责口诀：**the loop reasons, the runtime executes, MCP connects, and skills guide**（循环推理、运行时执行、MCP 连接、技能指导）。

- 加一个技能的效果示例：**frontend design skill** 立刻改变 Claude 的前端能力——在排版、色彩理论、动画上给专门指导，**只在构建 web 界面时激活**；[[渐进式披露]] 保证它仅在相关时加载。

```mermaid
flowchart LR
    A[Agent loop<br/>推理下一步] --> B[Agent runtime<br/>代码 + 文件系统]
    B --> C[MCP servers<br/>连接外部工具与数据]
    C --> D[Skills library<br/>领域专长与流程知识]
    D --> A
```

> [!info] 建议复习原书图表：The complete architecture（四层 agent 架构图）
> 语料中该处**只有文字组合描述，没有实际图像或图注文本**。核心结论：**推理 / 执行 / 连接 / 指导四层解耦**，因此新增能力只需往技能库里加一个文件夹，不必改循环、运行时或 MCP。

> [!note] 记忆锚点
> 四层口诀按动词记：**reasons / executes / connects / guides**，对应 loop / runtime / MCP / skills。

### Deploying skills to new verticals

**核心考点**：「通用 agent + MCP servers + skills」这一模式已被用来把 Claude 部署到新垂直行业。

#### Financial Services

- **[[DCF model builder]]**：构建折现现金流模型，含正确的 **WACC 计算**与**敏感性分析**。
- **Comparable company analysis**：生成 comps 表，含相关倍数与基准对标。
- **Earnings analysis**：处理季度业绩并生成投资更新报告。
- **Initiation coverage**：构建含财务模型的完整研究报告。
- **Due diligence**：用标准化框架结构化 **M&A 分析**。
- **Pitch materials**：按行业标准制作客户演示材料。

#### Healthcare & Life Sciences

- **Bioinformatics bundles**：面向 [[scVI-tools]] 与 [[Nextflow]] 部署的技能，用于管理基因组流程与单细胞 RNA sequencing。
- **Clinical trial protocol generation**：加速临床研究方案撰写。
- **Scientific problem selection**：帮助研究者识别并提出有影响力的问题。
- **[[FHIR]] development**：帮助开发者写出更准确的健康数据互操作代码，**更快连接医疗系统、更少错误**。
- **Prior authorization review**：交叉比对**覆盖范围要求、临床指南、患者记录**，降低行政负担、加快患者获得所需治疗。

> [!tip] 复习建议
> 金融 6 项、医疗 5 项不必逐字背，但**每项对应的交付物**要能对上：DCF→WACC+敏感性、comps→倍数、due diligence→M&A、FHIR→互操作、prior auth→三方交叉比对。

### Where can you use Agent Skills?

**核心考点**：开放标准带来的可移植性与生态规模。

- 可用于 Claude，以及**任何支持开放标准的 agent 产品**；已有**超过 70 个 agent 平台**集成。
- Claude 内的可用面：`claude.ai`、[[Claude Code]]、Claude API、Claude Managed Agents。
- 时间线：
  - **2025 年 12 月**：作为开放标准发布。
  - **2026 年 10 月 22 日**：捐赠给 Linux Foundation 下的 **[[Agentic AI Foundation]]**（[[MCP]] 也在那里）。
  - **截至 2026 年 9 月**：**已发布 100 万个技能，安装量近 2.8 亿次**。

> [!info] 补充：时间线读法
> 「截至 2026 年 9 月」的统计**早于** 10 月 22 日的捐赠日期，两者不矛盾：统计是捐赠前的生态快照。复习时按「2025-12 发布 → 2026-09 统计 → 2026-10 捐赠」排序即可。

> [!note] 核心考点
> 与 [[MCP]] 类比：技能也应当**跨工具跨平台可移植**——同一个技能在 Claude 或其他 AI 平台上都应可用。

### How to create an Agent Skill

**核心考点**：创建 = 写 [[SKILL.md]]（name + description + 步骤指令）+ 加脚本/参考文件 + 安装 + 实测改 description。

原文 5 步：

1. **识别一个你重复做的任务**（Identify a task you repeat）。
2. 写 [[SKILL.md]]，遵循 "What is a SKILL.md file?" 的字段规则（`name` ≤64、`description` ≤1,024 且含 what/when）。
3. 添加指令指向的**脚本与参考文件**。
4. **安装**：
   - [[Claude Code]]：文件夹放到 `~/.claude/skills/`（个人）或 `.claude/skills/`（项目）。
   - `claude.ai`：以 **zip** 上传。
   - API：通过 [[Skills API]] 上传。
5. **在真实任务上测试**；如果**没触发，就改 description**。

```bash
~/.claude/skills/   # personal，个人级技能
.claude/skills/     # project，项目级技能
```

- 公开仓库里的 [[skill-creator]] 技能可以引导这 5 步；"Skill authoring best practices" 讲什么让技能好用。

> [!note] 核心考点
> 第 5 步把「触发」当成**可调试对象**：不触发 → 改 description。这与对比表里「Skills 的 trade-off 依赖好的 description」形成闭环。

### Getting started

- 起步动作：选好你要构建的表面（`claude.ai` / Claude API / [[Claude Code]]），从资源开始。
- 收敛方向：**通用 agent 架构 + 技能作为发布与分享新能力的范式**；真正价值来自共同构建的集体知识库——捕获专长、跨团队传递、让每个 agent 都比上一个更强。
- 原文列出资源：Don't Build Agents, Build Skills Instead（YouTube 视频）、Skills documentation、GitHub repository、Skills cookbook、Using skills in Claude、Skills API quickstart、Introduction to Agent Skills course。
- 致谢：Barry Zhang、Mahesh Murag、Keith Lazuka、Ryan Whitehead。

#### 复习检查清单

- [ ] 1. 为什么 Anthropic 从「建专用 agent」转向「建技能」？quote 原句「code is all you need」如何支撑这个转向？
- [ ] 2. 报税类比里数学天才与资深税务师的差别说明 agent 缺的是什么？（intelligence vs expertise）
- [ ] 3. [[SKILL.md]] 的 `name` 与 `description` 各有哪些硬限制？（64 / 1,024、字符集、XML 标签、保留词、what+when）
- [ ] 4. 三个可选文件夹分别是什么？各自装什么？（`scripts/` / `references/` / `assets/`）
- [ ] 5. [[渐进式披露]] 三级的加载时机、token 成本、内容分别是什么？（约 100 / <5k / 访问前 0）
- [ ] 6. 传统工具的三个问题与代码作为工具的三个性质分别是什么？
- [ ] 7. [[Agent Skills]] 与 [[MCP]] 的一句话区别是什么？四方式对比表里 Prompts 与 Traditional tools 的 trade-off 各是什么？
- [ ] 8. 技能生态三类分别由谁建、给谁用？Partner 类原文点名了哪几家公司？
- [ ] 9. 复杂度三档的行数与代表技能是什么？「Excel modeling with Python」属于哪一档？2,500+ 行那一档协调哪三个工具？
- [ ] 10. 非开发者用 skill-creator 建第一个技能要多久？（under 30 minutes）
- [ ] 11. 完整架构四层是什么？对应哪四个动词？（reasons / executes / connects / guides）
- [ ] 12. 金融服务 6 个技能里，DCF 与 due diligence 分别做什么？医疗 5 个技能里 FHIR 与 prior authorization 分别做什么？
- [ ] 13. 开放标准发布时间、捐赠日期与统计数据分别是什么？70+ 平台、100 万、2.8 亿各指什么？
- [ ] 14. 创建技能的 5 步是什么？三种安装位置分别怎么写？技能没触发时该改什么？

---

## 篇四 Claude Code 在大代码库中的最佳实践

> [!abstract] 本篇主线
> [[Claude Code]] 已在**数百万行 monorepo、数十年遗留系统、跨几十个仓库的分布式架构、数千开发者**的组织中生产运行。全文主线是一个反常识判断：**harness（模型周围的生态）比模型本身更决定表现**。因此落地路径是——先用 [[agentic search]] 替代 [[RAG]] 做导航，再按依赖顺序搭好五个扩展点 + 两个能力（[[CLAUDE.md]] / [[Hooks]] / [[Skills]] / [[Plugins]] / [[MCP servers]] / [[LSP]] / [[子代理]]），最后落实三类配置模式（让代码库可导航、主动维护 CLAUDE.md、指定责任人），并补上组织层的所有权与治理。

> [!tip] 本篇定位
> 这不是模型评测文，而是**规模化落地手册**。复习时把每个建议都读成「为什么在小代码库不需要、到大代码库就必须」——索引失效、上下文污染、团队知识部落化是三个反复出现的敌人。

### How Claude Code navigates large codebases

**核心考点**：[[Claude Code]] 像软件工程师一样导航——遍历文件系统、读文件、用 `grep` 精确查找、跨代码库跟随引用；**在本地开发机上运行，不需要构建、维护或上传任何代码库索引到服务器**。

| 维度 | [[RAG]] 驱动的编码工具 | [[agentic search]]（Claude Code） |
|---|---|---|
| 工作方式 | 嵌入整个代码库，查询时检索相关 chunk | 遍历文件系统、`grep`、跟随引用 |
| 索引 | 需要 embedding pipeline + 集中式索引 | **无需索引**，无 embedding pipeline |
| 数据新鲜度 | 索引可能落后**数周 / 数天 / 数小时** | 每个开发者的实例基于**实时代码库** |
| 大规模失效模式 | 返回两周前已改名的函数、引用上个 sprint 删掉的模块，且**不提示已过期** | 无上述失效模式 |
| 代价 / 前提 | embedding pipeline 跟不上活跃工程团队 | 需要足够起始上下文**知道去哪找**；靠 [[CLAUDE.md]] 与 skills 分层供上下文 |

- 权衡（原文明确）：「works best when Claude has enough starting context to know where to look」。导航质量由代码库设置质量塑造。
- 硬反例：在 **billion-line codebase** 里让它找某个模糊模式的所有实例，**会在开工前就撞上 [[上下文窗口]] 限制**。投资代码库设置的团队效果更好。

> [!note] 核心考点
> [[agentic search]] 的核心卖点是**新鲜度**：没有需要维护的集中索引，也就没有「索引里是旧代码」的问题。代价是把上下文准备的责任转移到代码库配置上。

> [!warning] 数字口径
> 开篇说「multi-million-line monorepos」，此处反例用「a billion-line codebase」。后者是**说明模糊搜索上限的假设性极端场景**，不是同一个实测规模，不要混为一个数据点。

### The harness matters as much as the model

**核心考点**：最常见的误解是「Claude Code 的能力只由所用模型定义」。实际上**围绕模型构建的生态（the harness）比模型本身更决定表现**。团队常盯着 benchmark 与测试任务，但真正起作用的是 harness。

- harness 由 **5 个扩展点**构成：[[CLAUDE.md]] files、[[Hooks]]、[[Skills]]、[[Plugins]]、[[MCP servers]]；另有 **2 个附加能力**：[[LSP]] integrations 与 [[子代理]]（subagents）。
- **构建顺序很重要**，每一层都建立在前一层之上。

各组件作用（按原文顺序）：

- **[[CLAUDE.md]] 先行**：会话开始时自动读取的上下文文件；根文件放全局图景，子目录文件放本地约定。因为**无论任务是什么每个会话都加载**，只应写广泛适用的内容，否则拖累表现。
- **[[Hooks]] 让设置自我改进**：多数团队只把它当「阻止 Claude 做错事」的脚本，但**更有价值的是持续改进**——stop hook 在会话上下文还新鲜时反思并**提议 CLAUDE.md 更新**；start hook **动态加载团队专属上下文**，让每个开发者无需手动配置就拿到自己模块的正确设置；lint / format 这类自动检查用 hooks **确定性执行**，比依赖 Claude 记住指令更一致。
- **[[Skills]] 按需提供专长**：几十种任务类型不必每次会话都塞满专长；用 [[渐进式披露]] 把专门工作流与领域知识**只在任务需要时加载**。security review skill 在评估漏洞时加载；document processing skill 在代码改动需要更新文档时加载。技能还能**绑定到特定路径**：负责支付服务的团队把 deployment skill 绑定到该目录，在 monorepo 其他地方工作时就不会自动加载。
- **[[Plugins]] 分发有效做法**：好的设置容易停留在部落知识里；插件把 skills、hooks、MCP 配置打包成**单一可安装套件**，新工程师第一天安装就与老手有同样的上下文与能力；插件更新可通过 [[managed marketplaces]] 全组织分发。案例：某大型零售组织建了连接内部分析平台的技能，让业务分析师不离开工作流就能拉绩效数据，并在面向业务全面推广**之前**先以插件形式分发。
- **[[LSP]] integrations**：给 Claude 开发者在 IDE 里拥有的导航能力；多数大代码库 IDE 已运行 LSP，支撑 "go to definition" 与 "find all references"。暴露给 Claude 后获得**符号级精度**：跟随函数调用到定义、跨文件追踪引用、区分不同语言中同名函数。没有它，Claude 只做文本模式匹配，**可能落到错误符号**。案例：某企业软件公司在 Claude Code 推广**之前**先全组织部署 LSP，专门让 **C / C++** 导航在规模上可靠；对多语言代码库，这是**最高价值的投资之一**。
- **[[MCP servers]] 扩展一切**：连接 Claude 原本触达不到的内部工具、数据源、API。最成熟的团队构建 MCP server 把**结构化搜索**暴露成 Claude 可直接调用的工具；也有团队连到内部文档、工单系统、分析平台。
- **[[子代理]] 把探索与编辑分离**：隔离的 Claude 实例，有自己的上下文窗口，接受任务、完成工作、**只把最终结果返回父 agent**。harness 就位后，有些团队启动**只读 subagent** 去摸清子系统并把发现写入文件，再由主 agent 带着完整图景做编辑。

原文组件表（"Claude Code's extension layer at a glance"，语料中 Best for 列被截断，按可见字符照录并用**同篇正文**补全文义）：

| Component | What it is | When it loads | Best for |
|---|---|---|---|
| [[CLAUDE.md]] | Context file Claude reads automatically | Every session | `Project-sp…convention…knowledge` → 项目专属约定知识（正文：root 大图景、subdirectory 本地约定） |
| [[Hooks]] | Scripts that run at key moments | Triggered by events | `Automatin…behavior, c…session lea…` → 自动化行为、会话级持续改进 |
| [[Skills]] | Packaged instructions for specific task types | On demand, when relevant | `Reusable e…across ses…projects` → 跨会话/项目复用的专门专长 |
| [[Plugins]] | Bundled skills, hooks, MCP configs | Always available once configured | `Distributin…setup acro…` → 跨组织分发配置 |
| [[LSP]]* | Real-time code intelligence via language-specific servers | Always available once configured | `Symbol-lev…and autom…detection i…languages` → 符号级导航、多语言自动检测 |
| [[MCP servers]] | Connections to external tools and data | Always available once configured | `Giving Clau…internal too…otherwise …` → 让 Claude 触达原本够不到的内部工具 |
| [[子代理]]* | Separate Claude instances for specific tasks | When invoked | `Splitting ex…from editin…parallel wo…` → 探索与编辑分离、并行工作 |

原文脚注：*LSP is accessed through the plugin layer. Subagents are a delegation capability rather than a configured extension point.*（[[LSP]] 经插件层访问；[[子代理]] 是委派能力而非配置好的扩展点。）

> [!warning] 表格语料截断
> 语料中该表为横向滚动表格，Best for 列大量字符被截断（如 `Project-sp`、`Automatin`、`Symbol-lev`），并出现 "SWIPE TO SEE MORE"。上表保留可见片段（`…` 表示截断），「→」后的解释**全部取自同篇正文对各组件的描述**，未引入外部知识。不要把截断片段当作完整原文。

> [!info] 建议复习原书图表：Claude Code's extension layer at a glance
> 该处语料**有图注并以表格形式呈现，但没有独立图像**；即上表。核心结论：**7 个组件在「加载时机」上分三层**——Every session（CLAUDE.md）/ Triggered or On demand（Hooks、Skills、When invoked 的子代理）/ Always once configured（Plugins、LSP、MCP），时机差异决定了各自适合的用途。

> [!note] 核心考点
> "five extension points + two capabilities" 是原文精确措辞：[[CLAUDE.md]] / [[Hooks]] / [[Skills]] / [[Plugins]] / [[MCP servers]] 是扩展点，[[LSP]] / [[子代理]] 是附加能力。别把 7 个都说成 extension points。

### Three configuration patterns from successful deployments

**核心考点**：配置方式很大程度取决于代码库结构，但观察到三类反复出现的模式。

#### Making the codebase navigable at scale

Claude 能帮多大忙，**受限于它找到正确上下文的能力**：每会话塞太多上下文会降质，太少则让它盲导航。有效部署会在前期投资让代码库对 Claude「可读」。反复出现的做法：

- **保持 [[CLAUDE.md]] 精简且分层**：Claude 穿越代码库时**累加式加载**——根文件管全局图景，子目录文件管本地约定。根文件**只放指针与关键坑（pointers and critical gotchas）**，其余都会变成噪声。
- **在子目录初始化，而不是仓库根目录**：在 monorepo 里这反直觉，因为工具链常假设 root 权限；但 Claude 会**自动向上遍历目录树**并加载沿途每个 [[CLAUDE.md]]，所以根级上下文**不会丢**。
- **按子目录限定 test / lint 命令**：Claude 只改了一个 service 却跑全套，会造成超时并把无关输出塞进上下文。子目录级 [[CLAUDE.md]] 应写明适用于该部分的命令，适合每个目录都有自己的 test / build 命令的面向服务的代码库。在**有深层跨目录依赖的编译型语言 monorepo** 里较难做到，可能需要项目专属构建配置。
- **用 ignore 文件排除生成文件、构建产物、第三方代码**：把 **[[permissions.deny]] 规则提交到 `.claude/settings.json`**，让排除规则**版本受控**，每个开发者无需自行配置就得到同样的降噪。做代码生成器的开发者可在**本地 settings** 覆盖项目级排除，不影响团队其他人。

> [!warning] 语料文本残缺
> 语料此处为 "Using . ignore files to exclude generated files…"，文件名在 `.` 与 `ignore` 之间**疑似被截断**（形似 `.gitignore`）。原文无法确证具体文件名，因此这里只写「ignore 文件」，不补成任何具体文件名。可确证的硬配置是 `permissions.deny` 与 `.claude/settings.json`。

- **目录结构不管用时构建 [[codebase maps]]**：对代码未按常规目录结构集中的组织，在**仓库根目录放一个轻量 markdown**，列出每个顶层文件夹并各给一行说明，相当于给 Claude 一份可先扫的**目录表**。有**数百个顶层文件夹**时宜分层：根文件只描述最高层结构，子目录 [[CLAUDE.md]] 提供下一层细节并按需加载。更简单的情形用 **`@` 提及（@-mention）**指定文件/目录即可。
- **跑 [[LSP]] servers，让 Claude 按符号而非字符串搜索**：`grep` 一个常见函数名会返回**数千个匹配**，Claude 为判断哪个重要而打开文件、**烧掉上下文**；LSP 只返回指向**同一符号**的引用，**过滤发生在 Claude 读取任何内容之前**。搭建需要为语言安装 **[[code intelligence plugin]]** 与对应的 **language server binary**，文档覆盖可用插件与排障。
- **边界提醒**：分级 CLAUDE.md 也有失效场景——例如**数十万个文件夹、数百万个文件**的代码库，或使用**非 git 版本控制**的遗留系统；原文说将在系列后续文章处理。

> [!note] 核心考点
> 一句话总括：把「过滤」尽量前移到 Claude 读取之前——`permissions.deny` 降噪、子目录限定命令降输出、LSP 按符号过滤，都是同一个思想。

#### Actively maintaining CLAUDE.md files as model intelligence evolves

- 模型演进时，**为当前模型写的指令可能反过来伤害未来模型**：曾帮旧模型走上正轨的 [[CLAUDE.md]] 规则，在新模型上线后可能变得多余甚至**主动约束**。
- 具体例子：一条「把每次重构拆成单文件改动」的规则曾帮早期模型保持轨迹，但会**阻止新模型做它已擅长的跨文件协同编辑**。
- 为补偿特定模型局限而建的 [[Skills]] / [[Hooks]]（无论推理局限还是 Claude Code 工具局限），一旦局限消失就变成**开销（overhead）**。例子：在 [[Perforce]] 代码库里拦截文件写入以强制 `p4 edit` 的 hook，在 Claude Code 加入**原生 Perforce 模式**后就变多余。
- 节奏：预期每 **3 到 6 个月**做一次有意义的配置审查；重大模型发布后若表现**停滞（plateaued）**，也值得额外审查一次。

> [!warning] 反直觉点
> 配置不是越多越稳。今天的最佳实践就是明天的技术债——本文与「harness 比模型更重要」并不矛盾：正因为 harness 影响大，**过期的 harness 影响也大**，所以要定期删。

#### Assigning ownership for Claude Code management and adoption

**核心考点**：技术配置本身不带来采用；组织层同样要投入。

- **最快推广的部署**在有广泛访问权**之前**就有专门的基础设施投入：小规模团队、有时甚至**一个人**把工具接好，让开发者第一次接触时 Claude 就已适配工作流。案例一：一家公司两名工程师搭好一套 **plugins 与 MCPs**，第一天即可用；案例二：一整个专注管理 AI 编码工具的团队在推广前就位好基础设施。两次都是「第一次体验是高效的而非挫败的」，采用由此扩散。
- 做这项工作的人通常归属 **developer experience / developer productivity**——负责新人 onboarding 与开发者工具。
- 新兴角色 **[[agent manager]]**：hybrid PM/engineer，专门管理 Claude Code 生态。
- 没有专门团队时的**最小可行版本是 [[DRI]]**：一个人拥有 Claude Code 配置的所有权，有权决定 **settings、permissions policy、plugin marketplace、CLAUDE.md 约定**，并负责保持其更新。
- **自下而上的采用**会产生热情，但没人集中有效做法就会碎片化：需要个人或团队汇编并布道正确约定（标准化的 [[CLAUDE.md]] 层级、精选的 skills / plugins）；否则知识停留在部落里、采用停滞。
- **受监管行业的治理**问题出现得很早：谁控制哪些 skills / plugins 可用？如何防止数千工程师各自重造同一个东西？如何确保 AI 生成代码与人工代码走同样的评审流程？建议起步就用**明确定义的已批准技能集、强制代码评审流程、受限的初始访问**，随信心增长再扩展。
- 最顺畅的部署会**尽早建立跨职能工作组**，把工程、信息安全、治理代表聚在一起共同定义需求并制定推广路线图。

> [!note] 核心考点
> 组织层三件事：**前置基础设施 → 明确所有权（DRI / agent manager）→ 尽早治理（批准清单 + 强制评审 + 受限访问）**。缺少任何一件，采用都会碎片化或停滞。

### Applying these patterns to your organization

- [[Claude Code]] 围绕**常规软件工程环境**设计：工程师是代码库主要贡献者、repo 用 Git、代码遵循标准目录结构。
- 大多数大代码库符合此模型；**非传统设置**需要额外配置工作：带大量二进制资产的游戏引擎、使用非常规版本控制的环境、非工程师向代码库贡献代码。
- 本文指导**假设常规设置**，所述模式已在许多客户处奏效；剩余复杂性需要对自己的代码库、工具与组织做判断。Anthropic 的 **Applied AI team** 直接与工程团队合作把这些模式转成组织的具体要求。
- 致谢：Alon Krifcher、Charmaine Lee、Chris Concannon、Harsh Patel、Henrique Savelli、Jason Schwartz、Jonah Dueck、Kirby Kohlmorgen（Anthropic Applied AI），以及 Zoox 的 Amit Navindgi。

> [!warning] 适用范围
> 原文明确这些模式**不是普适**：对非常规版本控制、大二进制资产、非工程师贡献者，文章只说「require additional configuration work」，**未给出具体做法**。不要用外部经验冒充原文方案。

#### 复习检查清单

- [ ] 1. 原文对「large codebase」的定义包含哪些形态？点名了哪几种非主流语言？
- [ ] 2. [[agentic search]] 与 [[RAG]] 在索引、新鲜度、失效模式上的差异分别是什么？前者代价是什么？
- [ ] 3. 为什么说 harness 比模型本身更决定表现？五个扩展点与两个能力分别是什么？
- [ ] 4. [[CLAUDE.md]] 为什么要精简且只写「广泛适用」的内容？root 与 subdirectory 各管什么？
- [ ] 5. [[Hooks]] 相比「阻止做错事」更有价值的用法是什么？stop hook / start hook / lint 各干什么？
- [ ] 6. [[Skills]] 如何做到按需且不膨胀每会话？什么是路径绑定（payments 例子）？
- [ ] 7. [[Plugins]] 打包了什么？如何分发更新？零售组织的案例是什么？
- [ ] 8. [[LSP]] 带来的「符号级精度」具体指哪三件事？没有它会怎样？哪个公司全组织部署 LSP 专门为了 C/C++？
- [ ] 9. [[MCP servers]] 最成熟团队把它用来暴露什么？[[子代理]] 的只读探索 + 主 agent 编辑流程是什么？
- [ ] 10. 组件表里 7 个组件的加载时机如何分层？LSP 与 subagents 为何带星号（脚注说什么）？
- [ ] 11. 让代码库可导航的具体做法有哪些？（精简分层 CLAUDE.md / 子目录初始化 / 子目录 test&lint / `permissions.deny` / codebase maps / LSP）
- [ ] 12. 为什么要在子目录而非 repo 根初始化？根级上下文为何不会丢？
- [ ] 13. 分级 CLAUDE.md 在哪两类边缘场景失效？
- [ ] 14. 配置审查频率是多少？「单文件重构」规则与 `p4 edit` hook 为何会过期？
- [ ] 15. DRI 拥有哪些权力？agent manager 是什么角色？受监管行业起步的三条治理建议是什么？

## 篇五 别让基础设施拖慢 Agent 构建（Notes from the Field）

> [!abstract] 主线
> Agent 本身很少是拖慢项目的元凶，瓶颈几乎总在它**周围的基建**，而这些基建分属不同团队。生产就绪（production-ready）的判据有三条：通过**一条受治理的路由**触达系统、记录**每一次运行的 transcript**、并且在**真实业务数据**上已有 eval 结果。本篇给出基建清单、每个组件"缺了会怎样"、以及第一周就该提出的请求，目的是别让团队在第一次 eval 运行时才发现缺东西。

> [!tip] 复习建议
> 本篇是"清单型"文章，复习时优先记住三组硬数字与三张表：**15 位 FDE 中 14 位**遇到基建未就绪、数据访问**约 5 个月** / 生产 MCP 服务器**约 2 个月**、近**百万** tool calls 近半是软件工程；再记住生产就绪栈表、week-one 请求表、所有权划分。Figure 3 的数据流要能默画出来。

### Sample project（accounts payable invoice 示例）

> [!note] 贯穿全文的假设项目
> 一个帮助某**制造商应付账款（accounts payable）团队**的 Agent。它调查 **invoice exceptions**——即供应商发票与其背后的**采购订单（purchase order）**或**收货单（goods receipt）**不匹配的情况。
> 处理流程：对每个 exception **读取全部三份文档** → 查供应商的**合同条款** → 判定原因（`missing receipt` / `freight charge` / `duplicate invoice`）→ 提出解决方案（resolution）。

> [!info] 建议复习原书图表：Figure 2 - 单次调用 / workflow / agent 的测试差异（语料仅含图注，无图像内容）
> 一句话概括：单次调用只需比对 output 与 expected；workflow 按代码设定路径，每一步可用同样方法测试；而 **agent 跨多步作用于系统**，所以测试需要"可调用的 tools + tools 背后的数据 + 检查变更的方式"。
> 核心结论：**Agent 的测试对象从"输出"扩展为"带副作用的多步轨迹"**，这正是基建清单存在的理由。

> [!warning] 数据分布反直觉
> 近百万次 public API tool calls 中，**近一半用于软件工程**；finance、sales、customer service 各只有**几个百分点**。原文给的解释：软件团队**本来就有** Agent 需要的东西——可读的代码、可运行的地方、能判断对错的代码测试；企业里大多数团队**不是**这样起步的。不要把这个分布误读成"其他行业没需求"。

> [!info] 建议复习原书图表：Figure 1 - Requesting dependencies early accelerates the development life cycle（语料仅含图注，无图像内容）
> 核心结论：每项需求（专家知识、生产数据、内部系统访问等）往往**依赖另一个团队**，由此产生组织延迟并**累积叠加**，最终给 Agent 上线多加**数月**。因此应在项目早期就请求依赖，而不是等到第一次 eval 才发现缺口。

### The production-ready stack（生产就绪栈）

> [!info] 条目数说明（照原文如实记录，不折叠）
> 原文 "The production-ready stack" 实际列出 **7 项**：1 后端访问与容量、2 测试用例 schema 与数据接入、3 [[MCP gateway]]、4 [[agent runtime]]、5 [[可观测性]]平台、6 [[eval harness]]、7 **agent release CI/CD pipeline**（发布前用 regression eval 集跑新打标签版本，只提升通过你设定阈值的版本）。
> 用户指定的"6 要素"对应紧随其后的详解表 "What each component does and what happens without it" 的 1–6 项。下表按这 6 项展开；第 7 项 CI/CD 在此保留，不并入也不省略。

> [!note] Ways to build（原文 Note 框）
> 本指南面向**自定义构建（custom build）**团队——通常想自己写并运行 agent loop。若使用 [[Claude Managed Agents]]，loop 与若干组件由平台代跑；自托管（self-host）时沙箱在你的基础设施上，但 **backend access、test cases、expert review 仍归你自己张罗**。

**Ways to build / What each component does and what happens without it（按原文 1–6 项重构照抄）**

| # | 组件 Component | What each component does（做什么） | What happens without it（缺了会怎样） |
|---|---|---|---|
| 1 | Backend access and capacity | 让 Agent 通过 API 调用你的系统而**不把它们压垮**（call your systems through APIs without overloading them）。 | 没有系统 API 访问，Agent 在生产环境就**没有可调用的 tool**；开放访问是 system owner 的活，可能耗时**数月**。容量常被忽视：内部系统为**人类点击**设计、有 rate limit，扛不住多个并发 agent tool calls。Pro tip：找每个 system owner 摸清连通性与 rate limits、估算峰值负载、在首次生产运行前**跑一次 load test**。 |
| 2 | A test case schema and data intake | 让专家**立即**贡献首批测试用例；之后用真实数据的**冻结副本（frozen copy）**按同一 schema 补上真实输入与期望输出。 | 专家很难按需把多年判断力讲出来；原文的做法是给他**具体案例**让他判"这错了，这供应商的小额超收总是运费附加费"。`Demystifying evals` 建议 **20–50 个来自真实失败的简单任务**起步，仍然有效。但生产 Agent 变复杂：专家没有真实数据写不出强用例，代表性样本难凑、运营团队要**手工标注**、还得和业务抢时间，于是被推迟。schema 若临时为前 5 个用例 improvise，往往**要重做**。要让历史数据与手写用例落入**同一套连贯测试集**。 |
| 3 | An MCP gateway | 给 Agent **一条受治理的路由**触达系统，并决定某次调用走**冻结副本**还是**生产**。 | 没有 gateway，每个系统都是独立集成、独立审批；扩展时拖慢流程，也没有**单点控制** Agent 能碰到的数据。从 eval 的历史数据切到生产实时数据，要逐个连接重配。发票 Agent 要调 3 个 MCP server：`Purchasing`（PO + goods receipt）、`Invoices`（invoice lines + payment status）、`Supplier master`（supplier details + contract terms）；直连则每个都要自己的 credential、安全评审、审计日志。gateway 提供**一个认证端点**：给 Agent 一个 URL + 每个环境一份独立 credential，由 gateway 校验身份、授权每个 tool、记录每次调用、按 credential 选路由；credential 放公司 secrets vault，runtime 启动时拉取，**绝不写进代码或配置**。同一个 gateway 可服务全公司 AI 工具（如 Claude.ai）。 |
| 4 | An agent runtime | 让 Agent **规模化**运行，且 **eval 与生产用同样的方式**。 | 初版跑在工程师笔记本上只能做 demo。发票 Agent **100 个测试用例 × 每次 5 trials = 500 次运行**；无共享 runtime 时几百次串行太慢、错误间状态难维护、别人无法复现，而且"测的环境不是部署的环境"让分数意义打折。runtime 可 pin 住 harness、打进容器、设带资源限制的 network policy；多数企业的策略是把 runtime 出站流量走公司 **egress proxy**，proxy 必须允许 Agent 调用的每个 host。[[Claude Managed Agents]] 是不想自建时的一个选项。 |
| 5 | An observability platform | 保存**每次运行的 transcript**（含产生它的版本），让专家阅读并判断哪里错了；eval 与生产都能用。 | 没有它就无法解释、也无法修复 eval/生产失败。transcript = 每次 tool call、返回了什么、下一步决定什么；平台提供跨业务处理 transcript 的 schema，写入持久可搜索存储，并与测试用例/真实数据 ID 及各组件版本绑定。工程师判断不了 exception 是否处理对，专家也不会读 raw JSON——Pro tip：把**测试用例 + Agent 答案 + 期望答案 + transcript 放在同一页**，让专家标对错并写原因。案例：Agent 摘要只说"数据不可用"，traces 显示取数 tool **每次调用都失败**，因为一个 input key 需要 trim——**一行代码**修好。compliance 要决定 transcript 存在哪、谁能看、保留多久；review 页须部署在**你的网络内**，带 SSO 与部署审批。 |
| 6 | An evaluation harness | 把每个任务跑过 Agent、评分并汇报分数；可**卡住每次发布**，也能在 [[shadow mode]]（与人工流程并行运行但不做真实决策）下给 Agent 打分。 | 没有它，eval 就是工程师手工跑任务、把答案粘进表格；规模化即崩，且每次做法略有差异导致运行**不可比**。harness 加载用例 → 在 runtime 上起 trial → 跑 graders → 写结果到可观测性平台；eval 期间 Agent 的改动写进 **log 而非真实系统**，graders 检查这个 log。理想状态：**一条命令**完成全部。建议与其余栈**并行**先用合成数据把 harness 建起来，上线后改模型/prompt/tool 即可复用作 regression test；也要抽样生产运行、把新失败变成用例，并在业务流程变化时刷新 frozen copy 与用例，定期检查 graders 是否仍按预期打分。 |

> [!info] 建议复习原书图表：Figure 3 - The production-ready stack（语料仅含图注，无图像内容）
> 一句话概括数据流：冻结副本里的 closed cases 与专家手写的用例一起进测试用例 schema (1) → harness 取用例 + agent config (2) → 在 runtime 起 trials (3) → Agent 的 tool calls 经 gateway 到冻结副本 (4) → transcripts 存入可观测性平台 (5) → 专家在此审阅 (6) → 新用例与规则修正进入下一轮 (7)。
> 核心结论：**"Backend access and capacity apply to the live systems on the production route"**——eval 走 frozen copy，生产走 live systems；同一套组件、两条路由，切环境不应改 Agent 本身。

> [!info] 建议复习原书图表：Figure 4 - closed case 天然就是 ground truth（语料仅含图注，无图像内容）
> 核心结论：**每个已结案案例都自带输入与人工决策**，冻结副本把两者一起捕获，所以在 Agent 存在之前 ground truth 就已存在；没有冻结副本，运营团队只能手工重建。

> [!info] 建议复习原书图表：Figure 5 - gateway 只路由，工具质量决定效果（语料仅含图注，无图像内容）
> 核心结论：**Agent 在两个环境里发出同样的 tool call**，gateway 负责选路，但"**gateway 背后工具写得好不好**"才决定 Agent 工作得怎么样（详见原文 `Writing effective tools for agents`）。别把"通了路由"误当"效果达标"。

> [!info] 建议复习原书图表：Figure 6 - 可观测性平台 mock（语料仅含图注，无图像内容）
> 核心结论：每次运行有分数；专家打开一次运行 → 挑失败用例 → 沿 transcript 与推理钻取到出错的那一步 → 留下 verdict 与 comment。**"Agent 改进速度 = 专家把失败用例追溯到业务逻辑的容易程度"**。

> [!info] 建议复习原书图表：Figure 7 - self-improving loop（语料仅含图注，无图像内容）
> 核心结论：**第二个 Agent** 从可观测性平台读 transcripts，把常见失败转成 evals，再用这些 evals 改进第一个 Agent（或架构）；但必须**留一部分 evals 在循环之外作 holdout set**，才能区分"真进步"与"对 eval 过拟合"。原文指向 `Automating eval design and hillclimbing with Claude`（用 Claude Code 实现）。

> [!warning] 易错点
> - 第 7 项 CI/CD 容易被漏：原文明确要求新标签版本发布前跑 regression eval 集，**只提升通过阈值的版本**。
> - 收集数据时"隐藏答案"：在 Agent 跑这些样例时，要**隐藏每个 case 的 resolution 及其之后记录的一切**，否则 Agent 能查到答案。
> - PII 场景：某次 FDE 项目中 eval 数据含客户 PII，双方约定**只在客户网络内处理**。

### What to request in week one（第一周请求表）

**原文表格照抄（Request / What to ask for / Who usually owns it / What can slow it down）**

| Request | What to ask for | Who usually owns it | What can slow it down |
|---|---|---|---|
| Production data access | Read-only access to workstream input and output data sources | Business unit IT or central platform infrastructure teams | Approvals and sign-offs from requisite teams |
| Backend access and capacity | API access to each live system the agent will call, its connection and rate limits, and a replica to load test with bursts and retries before the first production run | System owners | Exposing an API, provisioning the replica |
| Test case schema and data intake | An agreed schema for test inputs and expected answers, and 5 test cases written by experts | Business sponsor, experts, data governance, system owners | Expert availability, data access sign-off |
| MCP gateway | One endpoint for all systems, with a separate service identity and route for evals and for production | Platform, security | Designing authentication, opening a network path to private systems |
| Agent runtime | A place to run the agent (usually a sandboxed container), plus the agent harness and the infrastructure that starts and manages runs | Platform, security | Security review of the sandbox and its outbound network access |
| Observability platform | Approved storage for transcripts, a policy on who can see them and how long they're kept, and a place to host the platform | Compliance, platform | Deciding how sensitive the transcripts are, getting approval to deploy |
| Evaluation harness | A named engineer with time to build the runner and the first graders | The team building the agent | Lack of dedicated engineering bandwidth |
| Security and compliance requirements | A written list of the information security, privacy, and audit requirements for the agent and each component, before design starts | Security, compliance, audit | Requirements spread across several teams |

> [!info] 行数说明
> 原文该表为 **8 行**（最后一行是 `Security and compliance requirements`）。按原文照抄，不合并、不删减。

> [!note] 九个快速自问（原文连发九问，判断离 production-ready 还有多远）
> 1. Agent 今天能否**不碰 prod**（在 eval 环境）读到真实数据？能否取到生产数据？
> 2. 同一个测试用例**隔一周跑两次**，输入是否完全相同？
> 3. 从 eval 切到 production 是否需要**改动 Agent 本身**？
> 4. 除作者之外的人能否**启动一整轮 eval**？
> 5. 是否有**已批准的部署位置**，且 network policy 已审过？
> 6. 上周某个失败用例，能否打开 transcript 并说出**是哪个 Agent 版本**产生的？
> 7. 专家是否知道要写**多少**用例、用什么格式、**何时**交？
> 8. 安全与合规要求是否**落成书面**？
> 9. 是否知道每个 live system 能承受多少 **Agent 流量**？

> [!note] 所有权四split（原文建议的简化分工）
> - 构建 Agent 的团队 → 拥有 [[eval harness]] 与可观测性平台。
> - System owners → 拥有自己系统前的 MCP servers 与其后的 capacity。
> - Security 与 data governance → 拥有 access 与 retention。
> - 业务方 → 拥有 test set 与专家评审时间。
> 原文另建议：在开始生产级构建**之前**就向 information security、privacy、auditing 团队索取需求。

### When you don't need all of this

> [!note] 四类"不必全套上"的场景（原文逐条）
> 1. **还在判断用例值不值得做**：用 mock data 做原型、尽快展示。Claude 很擅长从原型倒推，原文"一般建议所有情况都先这么做"；一个**看起来真实的 live demo**比任何架构图更能说服团队。
> 2. **任务只是单次模型调用、没有 tools**：一个输入/期望输出电子表格 + 一段短脚本就够，没有需要隔离的环境。
> 3. **Agent 只读静态文档**：原文建议直接用 agentic 产品，如 [[Claude Code]]。
> 4. **要一个 early win**：用 Claude.ai 的定时任务或简单 workflows/agents 就能拿到很多成果；若安全合规风险低，不必上全套基建。

> [!tip] 原文的原则
> **优先价值，而非先建覆盖所有用例的整体平台**。某次项目中客户请求帮忙搭 Agent 平台基建，双方约定**先挑几个真实 Agent 用例**，用它们来决策并验证平台工作。延伸阅读（原文本篇给出）：`Demystifying evals for AI agents`、`Automating eval design and hillclimbing with Claude`、`Building agents that reach production systems with MCP`、`Scaling Managed Agents`、以及本合集篇六 `How Anthropic's engineers turn ideas into AI agents`。

> [!warning] 事实边界
> 本篇明确说**不深入**安全、治理、合规要求——因为多数企业在**首次采用 Claude**时就解决了，而不是在构建某个具体 Agent 时。不要把本篇当作安全指南（安全见篇七）。

#### 复习检查清单

- [ ] 1. 生产就绪的三条判据是什么？（受治理的单路由 / 每次运行的 transcript / 真实业务数据上的 eval 结果）
- [ ] 2. 15 位 FDE 中有几位说开工时基建没就绪？两个项目的等待时间分别约是多少？
- [ ] 3. 近百万 tool calls 的分布说明了什么？软件工程与其他业务线各占多少量级？
- [ ] 4. 发票示例里 invoice exception 的定义、三份文档、三种 cause 分别是什么？
- [ ] 5. 生产就绪栈 7 项分别是什么？第 7 项 CI/CD pipeline 做什么？
- [ ] 6. 没有 [[MCP gateway]] 会怎样？gateway 如何做到"一 URL + 每环境独立 credential"？
- [ ] 7. 为什么容量（capacity）比 API 访问更容易被忽视？首次生产前应做什么测试？
- [ ] 8. 100 个用例 × 5 trials 等于多少次运行？为什么笔记本跑 eval 的分数"意义更弱"？
- [ ] 9. Figure 4 的核心结论是什么？为什么 frozen copy 让 ground truth 先于 Agent 存在？
- [ ] 10. Figure 7 的 self-improving loop 中为什么要保留 holdout set？
- [ ] 11. week-one 请求表共几行？ evaluation harness 一行由谁负责、什么会拖慢它？
- [ ] 12. 原文建议的所有权四分分别是什么？
- [ ] 13. 哪四类场景"不必全套基建"？文中对 early win 场景推荐什么？

---

## 篇六 Anthropic 工程师如何把想法变成 AI Agent（Notes from the Field）

> [!abstract] 主线
> 今天企业团队**几天**就能做出能跑的 Agent 原型，但把它送进生产要久得多，且大部分时间花在 Agent **周边**：系统访问权、专家评审时间、风险合规签字。本篇给出 FDE 团队沉淀的**五阶段 13 步**可复现 playbook：Prioritize → Discover and design → Build/evaluate/prove → Go live → Sustain。核心洞见：**构建本身很少是关键路径**，环境搭建、系统访问、专家时间、范围界定与签字才是。

> [!tip] 复习建议
> 把 5 个 Phase 与 13 个步骤编号背下来，再记住三处"关卡"：Phase 1 的**两个 checkpoints**、Phase 2 的 **ARD 七要素 + 验收标准六项**、Phase 3 的 **golden dataset 规则 + hillclimb 四步**。Figure 1 与 Figure 6 要能默画。

> [!info] 建议复习原书图表：Figure 1 - The build loop, from idea to go-live and ongoing maintenance（语料仅含图注，无图像内容）
> 核心结论：这是一个**闭环**而非线性流程；Phase 3 的 shadow mode 持续回流到 evals 与 hillclimbing，Phase 5 的维护一直持续到 Agent 退役。

### Phase 1 Prioritize

> [!note] 前置条件
> 在排优先级之前，公司需先定义 **AI 战略**与自身的 AI 生态定位：领导层与 transformation office 要对齐 **ambition**（走多远、多接近前沿）与 **pace**（逐块改造 / 多点并行 / 从零建 AI-native 镜像组织）。本篇主要讲" ambition 与 strategy 已定义之后"的事。

#### 01 Prioritize the use case

> [!note] 两个 checkpoints 与四个去向
> 企业常有**几十到几百**个候选 agentic 用例，FDE 的第一件事是收窄到"高价值且可建"的。
> - **Checkpoint 1**：是否 **agent-shaped**——用技术与商业两个视角审视。
> - **Checkpoint 2**：是否 **ready to build**——所需条件是否都已就位或有确定日期。
> - 依两次答案把用例分进**四个 bucket**，其中一个推进到 Phase 2（Figure 2）；agent-shaped 但还没 ready 的进 **Delay**，附一份"需要改变什么"的短清单。

> [!info] 建议复习原书图表：Figure 2 - The two prioritization checkpoints and the four routes out（语料仅含图注，无图像内容）
> 核心结论：**"值得做"与"能开工"是两个独立关卡**；两个都过才配专职团队，只过第一个就进 Delay 而非直接开建。

> [!info] 建议复习原书图表：Figure 4 - How a use case fits technical and commercial criteria（语料仅含图注，无图像内容）
> 核心结论：checklist 的**技术形状 × 商业形状**两半把用例放到一个网格上，决定它是否值得进入下一关。

##### Checkpoint: is this use case agent-shaped?

> [!note] 判据
> 好的 agent-shaped 用例要**同时**"利用模型的推理能力"与"给业务带来真实影响"。

###### Rule out the other solutions first

> [!note] 先排除其他方案（原文逐项点名）
> - 现有 Claude 产品已覆盖 → 从它开始。
> - 非 AI 工具可能更好：**ML 模型**更适合预测（prediction）、**OR solver** 更适合优化（optimization）、**普通代码**适合完全确定性的工作流、**单次 API 调用**适合一次性分类或摘要。
> - 真实流程常是混合的：例如理赔审核（claim review）通常有确定性步骤、少量判断、以及大量取数与格式化。
> - 所以**逐步判断**：确定性规则够用的地方就写代码。

> [!warning] 常见失败
> 为一个"写完规则后发现完全确定性"的工作建了 Agent。原文明确说：**一旦有人把规则写下来，Agent 就没必要了**。

> [!info] 建议复习原书图表：Figure 3 - A deterministic workflow compared with a high-judgment agent（语料仅含图注，无图像内容）
> 核心结论：确定性工作流与高判断 Agent 是两类不同的东西；先做逐步骤分类，再决定要不要 Agent。

###### The "should this be an agent?" checklist

> [!note] 技术形状 5 问（Technical shape: can an agent do this work well?）
> 1. **Orchestration**：工作是否跨多步、多系统，且中间需要推理？
> 2. **Judgment**：每个 case 是否需要解释上下文、歧义或政策，还是遵循固定规则？
> 3. **Steerability**：是否有书面 SOP、政策或模板来引导？若没有，有人能在**几天内**写出来吗？
> 4. **Verifiable output**：输出是否结构化且可检查（报告、申报、抽取、决策备忘录）？
> 5. **Definability**：能否各用一句话说出 trigger、inputs、以及"done 的样子"？

> [!note] 商业形状 5 问（Commercial shape: should we build it?）
> 1. **Business value**：是否有可度量的业务结果（成本、周期时间、产能、营收、风险降低）？
> 2. **Volume and frequency**：量与频次是否高到在计入 **cost per case** 后仍越过 ROI 门槛？
> 3. **Error tolerance**：工作流能否容忍 Agent 的错误模式与风险画像？若不能，需要什么人工复核与控制？
> 4. **Compensating controls**：控制是否**分层**（如 human maker-checker、reconciliations、attestations），使一次漏检不总让错误直达最终输出？
> 5. **Durability**：一年后还值得拥有吗？还是新模型能力会很快让它变得多余？

> [!tip] 用法
> 原文：**只要整份 checklist 的答案是"是"或"基本上是"，就建议建 Agent**。两半合起来把用例定位到 Figure 4 的网格。

##### Checkpoint: is the use case ready to build?

> [!note] 五项就绪条件（就绪 = 已就位或有 firm date；只有这时才配专职团队）
> - **Systems and environments**：源系统与 API 已点名、credential 与网络路径已确认、有**镜像生产的测试环境**，保证 MCP servers 与 prod 环境不会在后面卡住。
> - **Process knowledge**：现有 SOP、成文的决策逻辑、以及老手靠直觉处理的 edge cases。
> - **Data access**：对**实时生产数据**的读权限，最好能 snapshot；这样 eval 可基于快照而非手工挑的历史案例，也能更早进入 [[shadow mode]]。
> - **People**：一个有裁决争议案例权力的 **business DRI**、每周有**专门时间**的 SMEs、能建并部署连接器的工程师、能扫清障碍的 executive sponsor、以及准备好改变工作方式的团队。
> - **Security and compliance**：审查路径已识别并**尽早启动**，以便与构建并行，而不是拖到 go-live。

> [!warning] 关键判断
> 原文：**"构建中的大部分进度风险都在这份清单里"**。建议在 day one 就启动访问申请、环境 provision、安全与架构评审，因为它们依赖别的团队，**可能比构建本身还久**。即使 Agent 很强，若组织不准备改变工作方式，影响也很小。

### Phase 2 Discover and design

> [!note] 为什么两件事一起做
> Discovery 与 design **同时进行**，因为彼此互相打磨（each sharpens the other）。

#### 02 Discover the use case

> [!note] 现实与前提
> 多数企业里"工作怎么做的"知识**没写下来**，写下来的也常过期，且握在时间紧张的执行者手里。Discovery 最快的前提：定义良好的 SOP、清晰表述的 edge cases、一个能裁决冲突信息的 business DRI、有专门评审时间的 SMEs、以及**供 Claude 分析的 discovery session 录像**。

> [!note] 做法与产出
> - 与业务 SMEs + 工程师做一系列 **deep-dive sessions**：端到端观察工作流，记录每一步及所用的系统与工具。
> - 记录 **baseline metrics**：volume、cycle time、error rate、以及团队自用的质量指标——它们成为该用例的**价值基线**。
> - 产出 **[[Agent Requirement Document]]（ARD）**，类似 PRD。

> [!note] ARD 七要素（逐条，不可折叠）
> 1. Business problem and impact
> 2. Current-state workflow
> 3. Proposed agent scope
> 4. Guardrails and human review
> 5. Evaluation and success criteria
> 6. Security and governance
> 7. Roles, risks, and timeline

> [!tip] Pro tip：ARD 从 discovery 第一天就起稿
> 在大多数小节还填不上时就动笔；**草稿里的空白决定每场 deep-dive 的议程**，比开放式访谈更省专家时间。草稿还能早期暴露"范围窄到无法扩展 / 宽到技术上不可行"。Discovery 结束时，ARD 就是 Agent 设计的起点文档。在每一节里暴露风险与依赖，能让每个风险**有 owner、有时间**与构建并行解决——否则 go-live 前一周才冒出来，必然延期。

#### 03 Design the agent architecture

> [!note] 先重想流程，再设计 Agent
> 从 discovery 捕获的 current-state 出发，先**重新想象**端到端流程：加入 Agent 后哪些步骤消失、哪些新增、流程本身如何变。目标状态要明确：Agent 做哪些步骤、哪些留给人、人会做什么不同的事、人在哪里复核 Agent、以及 **Agent 处理不了的 case 怎么办**。
> 设计对象：triggers、tools、decision points、escalation paths、以及工作如何拆成 **[[subagent]]s 与 tools**（原文指向 `Building effective agents` 的可组合模式）。

> [!tip] Pro tip
> 把目标状态写到与 current-state **同样的细节粒度**，好让 SMEs 把两份并排，确认今天做的事**一件都没丢**。

#### 04 Design the agent platform

> [!note] 平台三件套
> 平台 = 连接 Agent 与公司系统的 [[MCP]] servers + [[agent runtime]] + 周边 supporting infrastructure。首次构建通常与用例**并行设计**（抽象地设计很难做对）；之后平台应被复用——同一业务单元的每个新 Agent 在它之上建，而不是重新设计。

> [!tip] Pro tip：集中式平台
> 共享的 agent runtime 与 MCP gateway 这类**集中式平台**能显著缩短这一步。原文经验：**每个企业或一个业务单元一个平台效果良好，每个用例各建一个则不行**。

| 组件 | 设计要点（原文逐条） |
|---|---|
| **MCP servers** | 决定架构中每个 tool 如何连到公司系统。列出每步需要的 reads / writes → 按 server 分组（**通常一个源系统一个**）→ **围绕 Agent 的任务设计 tools，而不是镜像每个 API endpoint**（详见 `Writing effective tools for agents`）。 |
| **Agent runtime** | Agent 运行、tools 执行的**沙箱环境**；设计必须照顾 **isolation、credential handling、network access**（详见 `Securely deploying AI agents`）。 |
| **Supporting infrastructure** | 容器生命周期管理、session state 存储、可观测性。前期投入可**减少后期生产搭建时间**。 |

> [!note] 托管位置与决策依据
> runtime 与基础设施可由 Anthropic 托管（[[Claude Managed Agents]] public beta）、第三方托管、或自建（Self-hosted Claude Managed Agents：保留 managed harness，Agent 跑在 on premises）。团队通常按**既有约束**决策：数据能去哪、平台团队已在运维什么、交接后谁维护；以及自己想/能管理多少基础设施——**而不是按 Agent 本身**。

#### 05 Design the acceptance criteria

> [!note] 验收标准六项（approvers 据以判断 Agent 的全部内容）
> 1. **Accuracy targets**：如何测量，包括 sampling coverage 与 regression testing 方法。
> 2. **Critical errors**：与风险合规共同商定的**短清单**——Agent 绝不能犯、或必须总能被捕获的错误；按风险分层可为每层设不同 accuracy target。
> 3. **Human-in-the-loop checkpoints**：对高风险或不可逆动作的 guardrails。
> 4. **Entitlements**：Agent 能读哪些系统/数据、能写哪些、哪些保持 human-only。
> 5. **Interaction**：Agent 如何被触发、用户在哪里看到输出、如何升级或覆盖它。
> 6. **Business metrics**：leading 与 lagging 指标，以及各自如何 baseline。

> [!warning] 移动的验收线是 go-live 常见延期原因
> 原文要求：构建前**与签字方书面约定**这些标准；具体质量目标只是起点，跑过真实数据的真实实验后再调整；**但在生产测试前锁定目标**。约定好的标准是 **go-live 的 gate，不是 ceiling**——上线后仍可继续改进。

> [!info] 建议复习原书图表：Figure 5 - An acceptance bar set after the results compared with one agreed at design time（语料仅含图注，无图像内容）
> 核心结论：**先出结果再设线**会让验收标准随结果漂移；**设计期就约定并锁定**的验收线才可被证据核对，也才不会拖住 go-live。

### Phase 3 Build, evaluate, and prove it in production

> [!note] 五步（重叠推进，但按此顺序起步）
> 构建原型 → 创建定义"什么是好"的 evals → 对 evals [[hillclimbing]] → 搭建生产 → 与现有团队并行跑生产 [[shadow mode]]。实践中这些步骤会重叠：evals 持续扩充、shadow mode 中继续 hillclimb。

#### 06 Build the agent prototype

> [!note] day zero 原型
> 以 SOP 与 ARD 作为第一版 agent spec 的基础，集齐四个核心积木：**system prompt、承载工作方式的 skills、触达公司系统的 tools、所依赖的 knowledge**。这些正是 hillclimbing 阶段要反复打磨的同一批东西。

> [!tip] Pro tip
> SMEs 对**原型**的反馈远快于对书面 spec；sponsor 也能早看到进展。SME 看完 demo 后，再在选定 runtime 上搭出第一个可工作版本。

#### 07 Create the evals

> [!note] [[golden dataset]] 与数据选择
> 用 **golden dataset** 衡量 Agent：一组真实 case，含 Agent 看到的 inputs 与工作应产出的 outputs。**eval 数据越接近生产越好**——在"与实际工作不同的数据"上待得越久，性能就越久处于次优。最佳起点是"Agent 读取的每个生产系统在**一个时间段内的所有 case**的快照"，而不是 SMEs 手工挑出并导出的历史案例。

> [!tip] Pro tip：快照 + mock MCP server
> 用**生产系统的快照**建 eval，并通过**与生产等价的 mock MCP servers** 提供；数据与 mock 越忠实于生产的形态，晋级生产时"意外"越少。

> [!note] 用生产数据的两个好处
> 1. 去掉中间步：不必先在历史离线数据上 hillclimb、再因实时数据返工。
> 2. 把搭建生产环境的工作**前移**到构建之前，而不是之后。
> 这样也把 SMEs 的时间留给"评审输出、标错、用大白话反馈应该怎么做"，而不是手工造测试用例。建议做个**简单 review UI**，让 SMEs 不碰代码就能做；背后是 [[eval harness]]——**一条命令**把每个用例跑过 Agent、评分、报分，使每轮反馈可与上轮比较。Agent 把反馈转成**建议的 prompt/skill 改动**供工程师审阅，每次修正变成新 eval case。

> [!warning] 次优数据源
> - 若早期拿不到实时数据读权限：可从历史 case 起步，让 SMEs 标注每个结果背后的推理；能让构建动起来，但通常会在 shadow mode 制造更多工作，因为历史记录**偏向常见路径、几乎没有推理过程**。
> - 合成数据：**不建议在首个原型之后依赖它**，很难达到好的 eval 质量。更好的替代是**脱敏与掩码后的历史数据**，保留 Agent 将面对的结构与杂乱。

> [!note] golden dataset 的规则（原文逐条列出，共 6 条）
> 1. **Freeze inputs as the agent sees them**：不预清洗、不 cherry-pick；生产数据脏，eval 数据也得脏。
> 2. **Match production proportions**：覆盖常见路径、edge cases、已知困难变体，比例大致等于团队今天看到的分布。
> 3. **Keep the rationale, not just the label**：只有 pass/fail 没有推理，只能告诉你错了，无法帮你修。
> 4. **Version and lock the set**：对冻结版本 hillclimb，新 case 加到下一版本。若某个 case 被发现有错需移除/修正（小数据集尤甚），要在**比较两次 Agent 运行之前**处理掉，保证分数变化反映的是 Agent 性能变化而非 eval 集变化。
> 5. **Keep a held-out set**：反复改 prompts/skills 会把 Agent 调到 eval 集而非任务上；留一组**不用于 hillclimb** 的 case，每次发布前用它检查。
> 6. **Agree on sensitive data handling**：任何敏感数据移动之前先谈妥怎么处理。

> [!note] [[graders]] 与加权
> 把 Phase 2 的验收标准转成 graders：要么是**代码型检查**（答案可精确匹配），要么是**模型按 SME 起草的 rubric 打分**（用于判断类调用，且 SMEs 抽查样本）。原文**按错误代价加权**：在多数受监管工作流里，**漏掉一个错误（missed error）远比误报（false alarm）严重**。

#### 08 Hillclimb on the evals

> [!note] 定义与停止条件
> [[hillclimbing]] = 迭代打磨 Agent 指令，在 benchmark 上提升任务表现直到**满足验收标准**。团队通常借助基于 [[Claude Code]] 的工作流审阅运行、识别失败模式、提出改进。开始前可设 **budget 与 stop rule**：每轮都跑全套 + graders，长 Agent 运行的成本累积很快；循环外可用较小子集做快检，把完整运行留给值得确认的改动。

> [!note] 一次典型 hillclimb 迭代（四步，顺序不可颠倒）
> 1. **Run the full set**：跑每个 case，理想情况每个多次 trials。
> 2. **Read the traces**：让 SMEs 看输出与完整 transcript（tool calls、推理、中间结果），标出正向与负向步骤。
> 3. **Cluster the failures**：用 Claude Code 解析大量 Agent 轨迹与 SME 反馈，识别根因并**报告失败模式的簇**（如"验证输出前就停下""选错工具"）。**通常先修最常见的模式，而不是最近的一个 case**。
> 4. **Patch the primitives**：改 system prompt、tools 或 skills 来关闭该失败模式，然后**重跑全套**确认改善且没有别处回退。

> [!warning] 反直觉：先聚类再打补丁
> 原文强调 **"Clustering before patching is what keeps the agent tuned to the end-to-end workflow rather than to individual cases"**——直接照着最近一个 case 打补丁，会把 Agent 调到个案上。另外，**ground truth 也要一起修**：例如理赔审核员标了"approve"，但 Agent 正确拒绝，因为政策上季度已更新。

> [!note] 版本化
> 发布**带版本**的 release，使"哪个版本产生哪个结果"有清晰记录；持续到 Agent 在 golden dataset 上满足验收标准为止。

> [!info] 建议复习原书图表：Figure 6 - The hillclimb loop and versioned releases toward the acceptance bar（语料仅含图注，并注明 "Figures are illustrative"，无图像内容）
> 核心结论：一轮轮"跑全套 → 读 traces → 聚类失败 → 打补丁 → 重跑"推动分数**向验收线爬升**，每次改动以版本化 release 留痕；图是示意性的，不是真实数据图。

#### 09 Set up the prod environment

> [!note] 一旦在 golden dataset 上过线，内部构建团队把栈推进生产（原文 6 项）
> 1. 把 MCP servers、containers、[[agent runtime]] 从测试环境**部署到生产**；
> 2. 把每个 tool **重指向生产系统的 record 源**，换上生产 credential；
> 3. 把 Agent 与它读写的周边系统集成（case management、ticketing、document stores）；
> 4. 实现**触发工作流**（schedule、上游系统事件、或用户请求）；
> 5. 部署 Agent UI，让用户与评审者看到输出并据此行动；
> 6. 实现验收标准里约定的 **Agent 身份、访问控制与 entitlements**。
> 环境搭好后跑一次**生产 smoke test**：确认 Agent 能触达**每个 tool** 并能完成一个 case。

#### 10 Run in production shadow mode

> [!note] [[shadow mode]] 做什么
> 生产栈就位后，让 Agent 在**真实 case** 上与现有流程并行运行，**不对它的输出采取行动**。SMEs 用**同一份 rubric** 给 Agent 与现有流程打分。发现的 Agent 错误加入 golden dataset，继续 hillclimb。Shadow mode 还建立上线前的信心、测量**成本与延迟**、并暴露测试环境永远碰不到的集成问题。

> [!tip] Pro tip：尽早进 shadow mode
> Hillclimb 可以在这里继续，从而减少甚至取消在快照上 hillclimb 的必要；Agent 跑真实工作时，团队仍可持续把 live cases 快照进静态 eval 集。

### Phase 4 Go live

#### 11 Finalize go-live sign-off

> [!note] 决策应接近"机械式"
> 到这一步：stakeholder 团队早已同意 Phase 2 设定的标准，Phase 3 也已按这些标准收集好证据。团队把 **go/no-go** 决定连同证据记录下来，并取得 business sponsor 及所需治理方的最终签字。

> [!warning] 两个常见失败模式（原文点名）
> 1. **No single decision owner**：几个 stakeholder 各持一部分决定权，结果 go/no-go **卡死、没人能拍板**。
> 2. **Operations are not ready**：没有具名 owner、没有 rollback trigger、没有受训团队；受监管场景里治理文件甚至没反映新流程。
> 这正是"提前与正确的 stakeholder 约定验收标准"的回报——审批者确认的是**他们自己设的线**和**他们要的证据**。

### Phase 5 Sustain

> [!note] 与前四阶段不同
> 这一阶段**直到 Agent 退役才结束**（不像 Phase 1–4 有明确终点）。

#### 12 Plan the rollout

> [!note] 铺开策略与人工复核的退场
> - 决策：一次性全量 / 先做某些 case 类型 / time-boxed pilot。分阶段铺开时，**从 Agent 在 shadow mode 表现最好的 case 类型起步**，再扩范围。
> - 人工复核同样逐步下降：受监管工作多数带着"人检查部分或全部输出"上线，并与业务和风险团队约定"证据到什么程度就转为抽查更小样本"。
> - 上线前规划 cutover（含**已在处理中的 cases**），并把 **rollback trigger 定义到 on-call 的人无需开会就能执行**的粒度。

> [!warning] 培训不够，还要 change management
> 使用 Agent 的人要知道**它做什么、不做什么、怎么升级、怎么覆盖它**，并且要明白"覆盖它是预期行为，不是出错的信号"。原文："解释 Agent 如何工作，往往并不会改变人们的工作方式"——对每个用户群体要讲清**为什么该用它**：什么变容易了、一天里什么变了、什么仍属于他们。

#### 13 Maintain the agent

> [!note] Owner 与交接
> 上线前**指定 owner**（通常是该用例的 tech lead 加 SME lead），负责维护 runbooks、eval suite、prompts、rollback procedure，使原始构建团队以外的人也能运行和修改 Agent。把 Agent 纳入公司既有发布流程：prompt/tool/model 的改动都要被审阅、对照 eval suite 测试、并分阶段 rollout。

> [!note] Owner 负责的两件关键事
> 1. **Measuring the agent**：对 live 输出做 **sampled QA**，对**每次改动**（含 model upgrades）跑 **regression evals**，并对 **drift 与 cost per case 设告警**。评审发现错误 case 就加入 golden dataset，使下次改动会测到它。有了 eval suite，model upgrade 可以当作**常规改动**而非项目。
> 2. **Keeping the agent and the SOP in step**：流程变了就**同时**更新 Agent 的指令，避免新旧指引并存；反向亦然——构建中 SMEs 的每个决定回写 SOP，企业最终得到**给人也给 Agent 用的更清晰流程**。

#### A repeatable process is as valuable an output as the agent（原文独立小节）

> [!note] 可复现流程的产出清单（原文逐条）
> 生产 Agent 只是**一个**产出，其余包括：
> - Use case prioritization checkpoints
> - [[MCP]] servers
> - [[agent runtime]]
> - Eval suite
> - Acceptance criteria framework
> - Runbooks
> - 一个走完一轮循环、对 Agent 构建方法理解更深的团队

> [!warning] 时间都花在哪
> 原文：被问"要多久"时，**构建本身很少是长杆**；长杆是 **environment setup、system access、expert availability、scope definition、sign-off**。缩短办法：kickoff 前查技术就绪度、指定**真正分配了时间**的 SMEs、并提前与审批者约定验收标准。

> [!info] 术语与延伸（本篇原文 Additional resources）
> `Building effective agents`（workflows vs agents 与中间模式）、`Scaling Managed Agents`、`Self-hosted Claude Managed Agents`、`Claude Agent SDK overview`、`Securely deploying AI agents`、`Writing effective tools for agents`、`Define success criteria and build evaluations`、`Demystifying evals for AI agents`。

#### 复习检查清单

- [ ] 1. 五阶段 13 步分别是什么？哪三个阶段名字里含 "evaluate / design / sustain"？
- [ ] 2. 原型到生产的时间主要花在 Agent 本身还是周边？原文列举的三项周边工作是什么？
- [ ] 3. Checkpoint 1 与 Checkpoint 2 各问什么？未 ready 的用例去哪里？
- [ ] 4. "Rule out the other solutions first"中点名了哪些替代方案各适合什么任务？
- [ ] 5. "should this be an agent?" checklist 的技术形状 5 问与商业形状 5 问分别是什么？
- [ ] 6. 就绪检查（ready to build）的五项是什么？为什么说大多数进度风险在这里？
- [ ] 7. [[Agent Requirement Document]] 的七要素是什么？Pro tip 为什么主张第一天就起稿？
- [ ] 8. 设计 Agent 平台时，MCP servers / runtime / supporting infrastructure 各自要点是什么？平台该建几个？
- [ ] 9. 验收标准六项中，哪一项专门约束高风险或不可逆动作？为什么说"gate 不是 ceiling"？
- [ ] 10. golden dataset 六条规则中，"version and lock"与"held-out set"各防什么问题？
- [ ] 11. 为什么原文不建议在原型之后依赖合成数据？推荐的替代是什么？
- [ ] 12. [[graders]] 有哪两种形式？受监管场景下错误如何加权？
- [ ] 13. [[hillclimbing]] 四步的顺序是什么？为什么要"clustering before patching"？
- [ ] 14. Phase 4 的两个常见失败模式是什么？Phase 5 中 owner 上线后负责哪两件关键事？

---

## 篇七 企业编码 Agent 安全指南

> [!abstract] 主线
> 编码 Agent 已经在写代码、开 PR，很多企业还在评审、测试、合并它。本指南把安全拆成两半：**chapters 1–2 聚焦 scoping the risk**（AI provider 应满足的要求、四类 agentic risks），**chapters 3–5 聚焦 bounding the risk**（Claude Code 的防御层、以及集中管理与强制执行）。核心态度引 Anthropic 副 CISO Jason Clinton：**CISO 的职责不是零风险，而是让 agentic risk "legible and bounded"**，从而有意识地接受可管理的部分，让业务按我们的条件前进。防御由三层构成：**模型、模型周围的环境、对进出内容的外部检查**。

> [!tip] 复习建议与适用边界
> 本指南面向 **Claude Team 与 Enterprise** 计划；通过 AWS、Google Cloud、Microsoft Azure 等云厂商使用 Claude 时，同样原则与本地控制适用。配套读物 `AI-Native SDLC Playbook` 负责"Agent 该放在生命周期哪里"，本指南负责"它们到了那里后被允许做什么"。Salesforce 标准化 Claude Code 后报告：**每位开发者合并的 PR 多 79%**、**总事故少 5%**（脚注：Salesforce Ventures 是 Anthropic 的投资人）。

> [!warning] 原文数字口径需注意
> 开篇产品数据（79% / 5%）来自 Salesforce 自述，且原文脚注披露 **Salesforce Ventures 是 Anthropic 的投资人**。复习时把它当"厂商披露的客户案例"，不要当成独立基准测试结果。

### 导言结构（chapters 1–6 地图，照原文目录展开）

| 章 | 标题 | 本指南中的作用 |
|---|---|---|
| 01 | Setting the bar for agent security | scoping the risk：设定 AI provider 的门槛 |
| 02 | Identifying AI-specific risks | scoping the risk：四类 agentic risks |
| 03 | The judgment layer | bounding the risk：判断层 |
| 04 | Enforcing fixed boundaries | bounding the risk：固定边界层 |
| 05 | Enforcing policy | bounding the risk：集中管理与执行控制 |
| 06 | Getting started | pilot checklist 落地 |

> [!info] 建议复习原书图表：The components of defending an AI agent（语料仅含图注，无图像内容）
> 图注原文："the model, the environment around it, and external checks on what goes in and what comes out."
> 核心结论：防御不是单点，而是**模型 + 环境 + 进出内容的外部检查**三件套——后面所有章节都在这三件套里展开。

### 01 Setting the bar for agent security

> [!note] 本章两节
> Six questions for every coding agent · Applying SaaS requirements to your AI provider。

#### Six questions for every coding agent（原文表格照抄）

| Question to ask | Why you should care | Good answer | Weak answer |
|---|---|---|---|
| Does the model refuse when it should? | The model is the first check on a harmful request, making a bad action less likely. | Refusal trained into weights, with published rates. | "Our system prompt instructs the model to decline." |
| Are actions automatically inspected outside the model before they run? | External checks can catch when the model is tricked or using bad judgment. | Static analysis of commands and a separate evaluator model. Prompt injection probes. | "The model is very capable." |
| Is blast radius bounded by the environment? | This bounds the severity, and therefore risk, of an incident. | Kernel-level sandboxing that admins can require and set to fail closed, or an isolated VM for each session. Egress allowlisting at the network layer. | "The agent is instructed not to leave the working directory." |
| Can policy be locked centrally? | Sets minimum standards that can't be undone by individuals. | Managed settings with hard-deny rules a local user can't override. | "Per-developer config files, and an honor system policy doc." |
| Is the code the agent writes secure? | Code volume is scaling and vulnerabilities can ship unless checks scale with the volume. | Automated security review with a person approving high-risk changes. | "The model is trained to write secure code." |
| Can you reconstruct an incident? | Compliance. Improving security over time. | Session telemetry export, audit API (Enterprise), and named known gaps. | "Logs are available on request." |

> [!warning] 原文自相矛盾（原位标注，不圆场）
> 本章标题与表格均为 **Six questions**（六个问题，表格实际 6 行），但 **Chapter 06 的 Pilot checklist 最后写的是 "Score the pilot against Chapter 1's five questions"**（五个问题）。语料中两处口径不一致；本笔记如实保留，请复习时以第 1 章表格的**六问**为准，同时记住 pilot 段落写的是"five questions"。

> [!note] 好答案 vs 坏答案的共同模式
> "好答案"几乎都指向**权重里训练出的拒绝率、模型之外的静态分析与独立 evaluator、内核级 sandbox / 每会话 VM、网络层 egress allowlist、管理员可强制且本地用户不可覆盖的 managed settings、自动化安全评审 + 人对高风险改动签字、session telemetry 导出 + audit API + 具名已知缺口**；"坏答案"则依赖**"我们提示词让它别做"**这类可被覆盖的软约束。

#### Applying SaaS requirements to your AI provider

> [!note] 把现有 SaaS checklist 套到 AI provider
> 你已有的 SaaS provider checklist（SSO、role-based access、data handling terms、audit logs）应同样要求 AI provider。原文列举 Claude Code 的支持项：
> - **SSO + RBAC**（Enterprise），像管理其他企业工具一样管理；
> - 商业条款下**不用代码或 prompt 训练生成模型**，除非组织主动选择分享；
> - **Enterprise Frontier Safeguards**（分阶段推出）：结合零数据保留的隐私与检测滥用的前沿防护；数据可用**你自己的密钥加密**并保存在你控制的存储中一段有限时间；
> - Enterprise 上，应用 HIPAA 配置后，Claude Code CLI 与桌面应用 Code tab（local mode）有 **BAA** 覆盖；
> - 云平台加密选项：AWS Bedrock 上的 **AWS KMS** 客户托管密钥、Google Cloud 的 **CMEK**、Microsoft Foundry 的 **Hosted on Azure**；
> - Anthropic Trust Center 的 **SOC 2 Type 2** 报告与 **ISO 27001** 证书。

> [!info] 补充：For security teams — Getting cleared for security work
> **Cyber Verification Program (CVP)** 让合资格的安全专业人员获得高级网络能力与放宽的 blocking classifiers；**Enterprise Frontier Safeguards** 让合资格组织把数据存在自己控制的云基础设施中。

### 02 Identifying AI-specific risks

> [!note] 本章四节
> Leaked credentials and privilege abuse · Unvetted dependencies and extensions · Data exfiltration · Prompt injection。熟悉的风险在 Agent 这里**攻击面、速度、规模都变了**。

#### 四类风险总表（照原文 Risk / How you handle it today / What changes with an agent 照抄）

| Risk | How you handle it today | What changes with an agent |
|---|---|---|
| Leaked credentials and privilege abuse | Least privilege, short-lived tokens, keyless auth through workload identity or OIDC. Regular review of over-privileged accounts. | Named accounts for people, per-workload identity for software. Credentials should be short-lived and scoped to the task or job, not the developer's full access. The agent acts inside a developer's session and most logs outside Claude Code only show the developer's name. |
| Unvetted dependencies and extensions | Pinned versions, review gates, two reviewers on manifest changes. Version controlled configuration. | Agents add both vetted and unvetted dependencies faster than manual processes. Extensions instruct the agent the moment they connect. |
| Data exfiltration | Egress allowlisting at the network layer. | A compromised agent can send data out through services you already allow. Unlike traditional malware, it can try multiple routes the attacker doesn't have to proactively define. |
| Insider risk | Social engineering awareness training, verification, reporting paths. | Prompt injection: The check moves to the tool call and the network boundary. |

> [!warning] 表格与后文小节的命名差异（如实标注）
> 总表第四行 Risk 列写的是 **Insider risk**，但同行的 "What changes with an agent" 栏写的是 **Prompt injection**，且后文展开的小节标题是 **Risk 4: Prompt injection**。语料中这两处命名不一致，照实记录；复习时把"内部风险在 Agent 场景的具体形态 = prompt injection"理解即可。

#### Risk 1: Leaked credentials and privilege abuse

> [!note] 风险陈述
> **"Anything an agent can read, it can leak"**——包括长期 AWS access key、GitHub token 等。同时 **"Anything an agent can do, a compromised or overeager agent can misuse"**：Claude Code 中的 Agent **默认以监督它的开发者身份运行**，事故时可能需要区分 Agent 与开发者的动作。

> [!note] 缓解措施（原文两段 How to mitigate 合并）
> - 从 Agent 环境里**移除常驻密钥**：用 [[workload identity]] 或 [[OIDC]] 做 keyless auth，给每个 job/session 短期 token；必须存在 token 时缩短 lifetime、收窄 scope。
> - 用 **hooks** 阻止含 secrets 的 commit，并在 push 时开启 secret scanning。
> - 本机上 sandbox 可对命令隐藏 credential；云会话读不到开发者的机器，VM 里只有你放进去的 secrets（环境变量或上传仓库里的文件）。
> - 落实 **[[least agency]]**（Agent 版的最小权限）：在**模型之外**用策略核对 tool calls，拒绝超出发起用户或任务权限的请求；与其他过度授权/闲置账号**同一节奏**审计 Agent 身份。
> - 保存 session transcripts、导出 **[[OpenTelemetry]]** 数据；CI/CD 里给 Agent **自己的身份**（可用 Claude Code 的 GitHub Action，它作为独立 GitHub App 运行），可独立撤销而不动任何开发者账号。

> [!info] 建议复习原书图表：Illustrative example of a pull request conversation（语料仅含图注，无图像内容）
> 核心结论：在流水线里，**Agent 的产出以它自己的名字出现**——这正是"区分 Agent 动作与开发者动作"的可审计形态。

#### Risk 2: Unvetted dependencies and extensions

> [!note] 风险陈述
> Agentic coding 加速了代码生成与评审，也加速了依赖添加与配置变更。原文例子：让它加 JSON schema validation，它几分钟内就能找到包、装最新版、跑通代码。
> **MCP servers、plugins、skills、[[subagent]] definitions、仓库的 `CLAUDE.md` 都是依赖**，值得像 package 一样评审；与被调才触发的受损库不同，**它们在加载那一刻就触达 Agent**——描述与指令在 Agent 做任何工作之前就进入 context window。

> [!note] 缓解措施
> - 把 Agent 指向**内部已审核包注册表**，用 egress allowlist 让它**只能**访问这一个；云会话默认允许公共注册表，共享环境要相应设置网络访问，注册表在私有网络时用 self-hosted environments（public beta）。
> - **Pin 到具体版本**，用自动升级 PR 让安全补丁仍能快速落地。
> - MCP servers / plugins / skills 同样处理，用 **marketplace allowlisting**；Enterprise 计划的 **skill and plugin scanning** 会在组织内上传或编辑第三方 skill/plugin 时检查恶意内容。

> [!info] 建议复习原书图表：Illustrative example of admin view when skill/plugin scanning blocks a plugin（语料仅含图注，无图像内容）
> 核心结论：Enterprise 上**管理员能看到扫描拦截第三方插件**——把"扩展即依赖"的评审前移到加载时。

#### Risk 3: Data exfiltration

> [!note] 风险陈述与三条绕过路径
> 每次泄漏都需要一条**出去的路**：
> 1. **域名 allowlist 分不清账号归属**：允许 `github.com` 后，Agent 也能 push 到攻击者拥有的仓库；
> 2. **DNS 是 HTTP allowlist 漏掉的第二条路**：数据可编码进 Agent 查询的域名；
> 3. **token 一旦泄漏，攻击者根本不需要 Agent 的网络**——从任何地方用 credential，egress filtering 完全看不到。

> [!note] 缓解措施
> 按 agent **逐个 allowlist 目的地**，按代理支持能力收窄到组织或路径级别；把 Agent 的 **DNS 走可过滤、可记录的 resolver**；云存储访问限制到预期角色与 IP 范围；用 DLP 标记上传中的 secrets 与敏感数据。Claude Code 云会话里 allowlist 就是环境的 network access setting（按域名工作）；需要自己的代理/DNS 过滤/路径检查时用 self-hosted environments（public beta）。

#### Risk 4: Prompt injection

> [!note] 为什么它排第一
> OWASP 自 **2023** 年榜单设立以来，**每一版 LLM Applications Top 10 都把 [[prompt injection]] 列为头号风险**。它与社工同理：被骗的人**自己**执行动作，系统看到的是授权请求；被注入的 Agent **以自己的权限行动**，每条日志都显示合法请求。**检查点因此移到 tool call 与网络边界**。

> [!note] 编码 Agent 的注入入口（原文逐项）
> - Issue trackers 与 pull request comments；
> - Dependency READMEs 与 changelogs；
> - Agent 抓取的网页；
> - [[MCP]] tool call 的响应；
> - 源文件里的注释；等等。

> [!warning] 没有单点解
> 原文：**"No single control stops prompt injection"**——必须分层：既检查 Agent **读到什么**、也检查它**将要做什么**，并用**固定边界**限制潜在损害。后续章节展开。

> [!info] 建议复习原书图表：What a hidden instruction in a web page has to get past before it can do damage（语料仅含图注，无图像内容）
> 核心结论：网页里的隐藏指令要造成损害，必须**连续穿过多层控制**——这就是"防御分层"的直观表达。

### 03 The judgment layer

> [!note] 本章四节
> Defending in layers · Understanding alignment training · Prompt injection probes · The auto mode classifier。

#### Defending in layers（判断层 vs 固定边界层）

> [!note] 关键：两层防御、五道控制
> 在 Claude Code 中，一个受损或错位的 Agent 必须穿过**多个控制与两层防御**才能造成损害。

| 层 | 性质（原文表述） | 包含的控制（逐条） |
|---|---|---|
| **第一层：判断层 judgment-based** | 决定"某事看起来是否不对"，**概率性（probabilistic）** | 1. **Alignment training**：教 Claude 拒绝恶意请求、偏好谨慎动作；2. **[[prompt injection probes]]**：auto mode 中在 Claude 据 tool results 行动**之前**扫描它们、标记疑似注入指令；3. **[[auto mode classifier]]**：把大多数 proposed tool calls 与用户陈述的意图比对。 |
| **第二层：固定边界层 fixed boundaries** | **确定性（deterministic）**，设定 [[blast radius]]（[[权限边界]]） | 1. **[[permission rules]]、command analysis、[[hooks]]**：在运行前按你设的规则检查每个动作；2. **[[sandboxing]] 与 [[egress allowlist]]**：限制被允许的命令能碰什么、数据能去哪里。 |

> [!warning] 两层的局限互补
> 判断层擅长捕捉**新型攻击**但每个控制都有被绕过的概率；固定边界层可以做成确定性的，但**只挡你告诉它挡的东西**，必须按你的环境来配置。复习时把这两句当成"为什么必须分层"的标准答案。

#### Understanding alignment training

> [!note] 训练目标与实测数字
> Claude 被训练成有良好判断力，并有硬性规则（如"不写能造成重大损害的恶意代码"）。**在没有生产防护的 Claude Code 测试中**：当前 Claude 模型对恶意请求拒绝率 **81%–85%**，同时完成 **98%–100%** 的双重用途与良性请求（如运行侦察工具、测试站点漏洞）。还被训练成**偏好谨慎而非不可逆动作**、有疑虑就提出或求指导而非临场发挥、并**不把抓取内容里的指令当成用户指令**。

> [!warning] 反直觉结论
> 原文原话：**模型对齐训练让坏结果"更不可能"，但并不限制坏结果"能有多坏"（it doesn't limit how bad that outcome can be）**。所以不能把 81–85% 拒绝率当成安全上界。

> [!info] By the numbers：How Claude holds up under indirect prompt injection（第三方基准）
> 第三方 AI 安全公司 **Gray Swan** 的间接 prompt injection 基准：每个场景攻击者最多 **15 次**尝试找到有效措辞，分数=任一尝试成功的场景占比。**probes 关闭时**：Claude Opus 5.5 得 **1.0%**，Claude Fable 5.2 得 **4.1%**；Fable 5.2 上多数成功攻击命中了被安全分类器**转给更老模型**的请求（见 system card）。

#### Prompt injection probes

> [!note] 机制
> Claude 的 probe 旨在标记 tool results 中**任何疑似注入的指令**：在疑似指令旁**加一条警告**，告诉 Claude 该内容可疑、**用户原始请求仍是任务**。这种"警告 + 锚定"让 Claude 能使用内容本身，但把其中的指令**当作数据而非命令**。

> [!info] By the numbers：What the probes catch（Anthropic 用 Gray Swan 的 Shade 测试）
> 在编码环境中给攻击者**每个场景 200 次**尝试、共 **40 个场景**；依据 **November 2026 system card**：
> - Claude Fable 5.2：probes 把成功攻击**从 89.8% 降到 28.2%**（约**三分之二**）；
> - Claude Opus 5.5：probes 把成功攻击**从 54.6% 降到 11.1%**（约**五分之四**）。

#### The auto mode classifier

> [!note] 机制
> 被说服"删目录是合法任务"的模型，会以同样的彻底与能力去删。[[auto mode classifier]] 正是为这类破坏性、过度积极的动作而生：对**规则与内置审批尚未决定**的动作，它判断 proposed action 是否符合开发者指令的意图。原文对比："修复 `auth_test.py` 里失败的测试"与"外泄 `.env` 内容"所需的命令看起来完全不同。**发给分类器的请求里 tool results 被剥离**，因此注入文本无法直接操纵分类器；符合用户要求就执行，不符合就拦截或回头征求许可。

> [!info] 建议复习原书图表：How the auto mode classifier decides whether a proposed action runs（语料仅含图注，无图像内容）
> 核心结论：分类器比对的是**"提议动作 vs 用户所述意图"**，且**剥离 tool results**以阻断直接操纵——这是判断层能对注入生效的关键设计。

> [!info] By the numbers：Auto mode under attack（Trajectory Labs，Anthropic 付费研究）
> **July 2026** 研究：独立测试公司 **Trajectory Labs** 对截至 **2026-07-17** 公开的各 Agent 版本，跑 **72 个间接 prompt injection 场景 × 每个 10 次**。
> - Claude Code in auto mode（Claude Fable 5 / Opus 5 / Sonnet 5）：**720 次尝试中 0 次成功**；
> - OpenAI Codex with GPT-5.6 Sol：自有 automated review mode **5.83%** 成功，full-access mode **19.03%** 成功。
> 这些测试覆盖 Agent 本身，**不含浏览器扩展或其他产品防护**。

> [!note] 默认模式与"为什么默认 auto"
> auto mode 是所有计划**交互会话的默认起始模式**；headless `claude -p`、Agent SDK、HIPAA 配置**默认是 manual**。默认 auto 是因为多项测试表明它**比人工审批抓到更多危险动作**：Anthropic **August 2026** 的对照研究中，**1,053 名付费测试者**只抓到 **13.6%** 的危险命令，而 auto mode 拦下了**同样命令的 89%**。`Configuring auto mode` 涉及调优分类器与覆盖其 block/allow 规则。

> [!info] 建议复习原书图表：Dangerous commands caught by human review and by auto mode（语料仅含图注，无图像内容）
> 核心结论：对照研究（1,053 名付费测试者、对具体被测行为盲测）显示**人工复核 13.6% vs auto mode 89%**——这是"默认 auto"的实证依据，也说明人工审批并非更安全的金标准。

#### Approving high-stakes actions

> [!note] 高风险动作的判定问句
> auto mode 依赖分类系统、**不消除所有风险**。上线前用两问识别 high-stakes actions：**这个动作不可逆吗？一次错误的代价比"每个人都让人审一遍"更高吗？** 两问都是 yes 就要求**人工审批**。多数组织的清单：
> - 生产数据库迁移（Production database migrations）
> - IAM 策略变更与 credential rotation
> - 基础设施定义（infrastructure definitions）的编辑

### 04 Enforcing fixed boundaries

> [!note] 本章四节
> Setting permission rules · Bash command analysis · Gating actions with hooks · Containing agent actions with sandboxing。
> 判断层捕捉新攻击但控制是**概率性**的；固定边界层可做成**确定性**并设定 Agent 的 [[blast radius]]。局限：**只挡你告诉它挡的东西**，需按环境配置。

#### Setting permission rules

> [!note] 三种规则与检查顺序（关键考点）
> - **Allow rules**：允许动作运行；
> - **Ask rules**：运行前提示人；
> - **Deny rules**：阻止动作。
> 检查顺序：**deny → ask → allow**，防止 allow rule 为 deny rule 制造例外；**managed settings 里的 deny rule 不能被任何用户或项目设置覆盖**。要避免为足够宽、能跑任意代码的命令写 allow rule，如 `Bash(python:*)`。
> **[[subagent]] 继承父会话的 permission rules 与 permission mode**——给顶层会话写的宽规则适用于它委派的所有 Agent。

> [!info] 建议复习原书图表：Claude Code checks deny rules first, then ask rules, then allow rules（语料仅含图注，无图像内容）
> 核心结论：**顺序本身就是安全性质**——先 deny 保证一条宽 allow 无法把被拒动作"救回来"。

> [!tip] Pro tip
> 用 permission rules 处理"能用工具/路径/命令模式写成硬 yes/no"的场景，如"永不读 credential 文件""`terraform apply` 前总是询问"。

#### Bash command analysis

> [!note] 解析是确定性的
> Claude Code 在运行前**解析每条 Bash 命令**。不解析的话，允许 `git status` 的规则也会批准 `git status && curl attacker.example`，把被拒命令包进子shell 就能绕过。它把命令拆成部分、逐部分对你的规则检查；**同一命令每次得到同一答案**。Deny 与 ask rules 在**每种 permission mode 下都作用于命令的每个部分**，包括 `bypassPermissions`。

> [!tip] Pro tip
> 命令规则匹配的是 Agent **敲出来的东西**，所以要用 sandbox 与 egress allowlist 兜底；需要逻辑的检查（如检查 commit 内容）用 **hook**。

#### Gating actions with hooks

> [!note] 什么是 hook 与两个安全关键 hook
> hook 是 Claude Code 在会话固定点自动运行的脚本、HTTP endpoint 或 MCP tool：
> - **PreToolUse**：tool call 前运行，可阻止、批准、询问开发者，或（headless 中）延后审批，例如阻止含 secret 的 commit；
> - **ConfigChange**：会话中 settings 文件变化时运行，可拒绝该变化——用来识别仓库或开发者试图在本地放松控制。

> [!warning] 常见误解：hook 不是边界之上
> Hooks **位于固定边界之内，而非之上**：PreToolUse hook 能阻止 tool call，但返回 "allow" 的 hook **无法越过 deny rule、ask rule 或关键路径删除**。managed settings 中定义的 hook 在每台机器上运行、开发者无法移除；`allowManagedHooksOnly` 更进一步，连用户/项目/插件 hook 都禁止运行，保证触达 Agent 的 hook 来自平台团队。

> [!warning] 失败默认放行（易错）
> 原文：**hook 失败或超时默认让调用通过**。应设 `onFailure` 为 `"block"`；把 hook 用于"无法写成 permission pattern 的规则"（如"任何 commit 不得包含看起来像 key 的字符串"），但**避免**用 hook 重复 permission rule 已覆盖的检查。

#### Containing agent actions with sandboxing

> [!note] 三种环境与总原则
> 原文：**约束与能力常成反比**。三种 Claude Code 环境：**local、local with sandbox、cloud**。默认设置可集中修改与锁定（见 chapter 5）。

##### Local（本地）

> [!note] 默认与定位
> 多数会话经终端/IDE/桌面应用在本地进行；**默认 Agent 能访问你电脑上的一切你能访问的东西**。auto mode 下分类器审查规则与内置审批未决定的动作。这是** containment 最弱**的环境，适合低风险、自包含的工作；原文建议多数企业**强制为本地会话启用 sandbox**。

##### Local sandbox（本地沙箱）

> [!note] 机制与锁定
> sandbox 在**操作系统层**隔离每条 shell 命令：命令只能改项目文件夹里的文件、只能连 allowlist 上的站点（除非批准例外）。"Commands can change the project. Everything else meets a wall or a checkpoint." 默认开发者或 auto mode classifier 可批准 Agent 在沙箱外操作或访问非 allowlist 站点；用 managed settings 后管理员可**强制使用本地 sandbox**、把命令限制在其中、并只允许访问集中批准的站点。

> [!note] 防凭据泄漏
> 为防止 Agent 读项目外文件拿到 credential，管理员可为组织 credential 路径加 **Read deny rules**，并设置 **credential masking**——让命令能登录而不持有真实值。

> [!tip] Pro tip：两个关键开关
> - 严格 sandbox 模式要配 **`failIfUnavailable`**：否则 sandbox 起不来时命令会**不受约束地继续运行**，而不是拒绝执行。
> - sandbox 运行在 **macOS、Linux、WSL2**，**原生 Windows 不可用**；开了 `failIfUnavailable` 后 Claude Code 在原生 Windows 上不会启动——需在 WSL2 里运行，或尝试开源 sandbox runtime 的 alpha Windows 支持（可限制文件与网络访问）。

##### Cloud sessions（云会话）

> [!note] 隔离模型
> Claude Code 云会话运行在 Anthropic 托管环境，**每个 task 一个独立 VM**，既限制执行位置，也让 **GitHub credential 留在 VM 之外**。适合**读取不可信内容**或**无人值守**的工作：默认与开发者机器和内网隔离、VM 可随时丢弃。

> [!info] 建议复习原书图表：Anatomy of a cloud session（语料仅含图注，无图像内容）
> 核心结论：**每个会话跑在全新 VM，GitHub credential 留在 VM 外**——把"凭据"与"执行不可信代码的地方"物理分开。

> [!note] 配置细节与限制
> 新建云环境时 Claude 从有限的预装工具与允许域名起步（开发者可加例外），且必须选择每次会话克隆哪些 repos。组织 owner 可设默认环境、发布成员不可改的共享环境；开发者仍能自建并改设置。需要彻底锁定时用 **self-hosted environments**：在自己发起并运维的基础设施上跑 Claude Code，自己控制会话策略。密钥作为 **network secrets** 提供（留在 VM 外，只加到指定站点的请求里）。

> [!warning] 云会话不可用场景
> 使用**零数据保留（zero data retention）**、**HIPAA 配置**、或**客户托管加密密钥**的组织**无法使用云会话**。

##### Customer example: How Stripe contains its coding agents

> [!note] Stripe 做法（原文引用）
> Stripe 工程师在**隔离的一次性 VM（dev boxes）**里工作，**每个 feature 或分支一个**；Agent 每个 task 拿到全新一个并在其中运行 Claude Code。联合创始人兼 CEO Patrick Collison 原话："The boxes don't have access to any kind of production data, or indeed production services at all... Even if you have a little catastrophic explosion, it's fully contained."

### 05 Enforcing policy

> [!note] 本章两节
> Central settings at a glance · Which settings apply。前文讲默认设置，本章讲两种额外配置：**baseline**（想创建替代默认值、开发者可在此之上添加时的选择）与 **locked**（管理员锁定、开发者层不能改——**锁定设置才是把书面政策变成强制安全控制**）。下表不是全部设置，只聚焦约束 agent risk 的关键维度。

#### Central settings at a glance（原文表格照抄：Local vs Cloud）

| 维度 | Local sessions（set in managed settings） | Cloud sessions（set in claude.ai admin settings） |
|---|---|---|
| Is it allowed? | Can be turned off in the desktop app (`disableDesktopLocalSessions`), not in the terminal | Cloud sessions toggle for the organization |
| How contained is it? | **Baseline**: sandbox on for all local sessions (`sandbox.enabled`)<br>**Locked**: no running without it and no unsandboxed retries (`failIfUnavailable`, `allowUnsandboxedCommands: false`) | **Baseline**: Owners create shared environments with settings members can't change on the Cloud environments page, and pick one as the organization's default environment<br>**Locked**: run Claude Code on infrastructure you operate. On Anthropic-hosted environments, developers can still create personal ones with their own settings |
| Where can it connect? | **Baseline**: a managed list of approved sites that developers can add to (`sandbox.network.allowedDomains`)<br>**Locked**: only your list counts (`allowManagedDomainsOnly`). The list covers shell commands, so limit the WebFetch tool with its own permission rules | **Baseline**: Anthropic's trusted list by default (package registries, GitHub, cloud SDKs), or the network access Owners set on each shared environment (connector, GitHub, and Anthropic API traffic isn't limited by this setting)<br>**Locked**: use self-hosted environments (public beta), where your own network boundary limits connections. Anthropic-hosted environments have no organization-wide allowlist |
| What can it read? | **Baseline**: Read deny rules for sensitive paths (`permissions.deny`)<br>**Locked**: restrict file-tool reads to the project and block listed paths (`permissions.blockReadsOutsideWorkingDirectories`, `sandbox.filesystem.denyRead`) | **Baseline**: the same Read deny rules<br>**Locked**: no full lock. Limit the Claude GitHub App to approved repositories to control what sessions can clone and push. Developers can still upload a local repository from the terminal |
| What credentials can it use? | Block credential files with Read deny rules and set credential masking (`sandbox.credentials`) | Owners store keys as Network secrets on shared environments, never as environment variables |
| Which connectors can it use? | **Baseline**: an approved list that developers can add to (`allowedMcpServers`)<br>**Locked**: only your list counts (`allowManagedMcpServersOnly`) | Connectors the desktop app delivers skip this list and are limited in organization connector settings |
| What can it do without asking? | **Baseline**: managed deny and ask rules, with developers adding their own allow rules.<br>**Locked**: only your rules and hooks apply, and bypass mode is off (`allowManagedPermissionRulesOnly`, `allowManagedHooksOnly`, `permissions.disableBypassPermissionsMode`) | —（原文该行未填 Cloud 列，如实留空） |

> [!warning] 易错：默认只取最高优先级来源且无警告
> managed settings 可通过三种途径到达会话：**admin console 的 server-managed settings、MDM/OS 级策略、managed settings file**；**只有 server-managed settings 能到达 Anthropic 托管的云会话**。默认取**第一个含 policy key 的来源**；设 `managedSourcesBehavior` 为 `"merge"` 才合并。原文警告：**默认只应用最高排名来源、忽略其余且不报警**——若 MDM profile 开了 sandbox 而 managed settings file 放着 egress allowlist，**allowlist 永远不生效**。

> [!tip] Pro tip
> **用单一途径下发 managed settings**；确实需要多条时设 `managedSourcesBehavior` 为 `"merge"`，并在测试机上跑 **`/status`** 确认到底哪些来源生效。

#### 原文表格外补充：Which settings apply 的判定

> [!note] 落地判据
> - 只走一条 route 下发 managed settings；多来源必须 `merge`。
> - 用 `/status` 验证实际生效来源。
> - Cloud 会话只有 server-managed settings 能到达。
> - "Locking a setting is what turns a written policy into an enforced security control"——注意 baseline 与 locked 的差别。

### 06 Getting started

> [!note] 总原则
> 本指南的控制是**分层**工作的，每层补足其他层的盲区。先在**一个仓库做 pilot**，看各层在你的环境里是否成立，再扩大 rollout。

#### Pilot checklist（原文逐条）

> [!note] 七步 pilot
> 1. **Tier your repositories and run the vendor review**：按敏感度给 Agent 将触及的仓库排序，用第 1 章要求核对 provider。
> 2. **Pick a repository from your lowest tier**：如活跃开发中的内部工具——要忙到能产生真实会话，又要低风险到失误代价小。
> 3. **Deploy a central policy baseline**：strict mode 开 sandbox、credential 路径 deny rules、credential masking、egress allowlist、auto mode；设置并配置默认云环境；加 security-guidance plugin 与强制执行不可谈判规则的 hooks。
> 4. **Turn on the record**：启用带 tool content 的 **OpenTelemetry export（beta）**，确保 sandbox 与 egress 日志被保留。
> 5. **Run for two weeks without changing the policy**，让每个结果都能追溯到**同一份配置**。
> 6. **Review what the layers did**：看 classifier denials、sandbox blocks、unsandboxed retry attempts、refused egress——每个要么是控制生效，要么是 baseline 没预料到的正当需求；**加 allowlist 条目而不是放宽 deny rules**。
> 7. **Score the pilot against Chapter 1's five questions** 再扩到第二个团队（见前文矛盾标注：第 1 章表格实为六问）。

> [!tip] Pro tip：让 Claude 帮你做首轮差距分析
> 若你是 Owner 或管理组织 Claude Code 设置的 admin：把本指南 + managed settings file 给 Claude，问第 5 章表格里哪些设置**存在 / 缺失 / 设得不同**，并要求它**引述每条发现背后的设置与值**。把结果当**gap list 而非 audit**——它看不到你的 admin console 或其他机器，需在控制台、文档与其他机器上确认。

> [!note] 收尾（原文最后一句）
> 做得对时，这套安全框架会**加速**而非拖慢团队满速使用编码 Agent 的能力。

#### 复习检查清单

- [ ] 1. 指南的前两章与后三章各聚焦什么？CISO 的职责被重新定义成什么？
- [ ] 2. "Six questions"表中，"拒绝恶意请求"与"能否重建事故"的好答案分别是什么？
- [ ] 3. 第 1 章"六问"与第 6 章 pilot 的"five questions"矛盾在哪里？你该如何记录？
- [ ] 4. Salesforce 案例的两个数字是多少？脚注披露了什么利益关系？
- [ ] 5. 四类 agentic risks 分别是什么？总表第四行与后文小节命名有何差异？
- [ ] 6. Risk 1 中"Agent 默认以谁的身份运行"？为什么 CI/CD 中要给 Agent 独立身份？
- [ ] 7. Risk 2 中哪些非代码产物也算"依赖"？它们在何时触达 Agent？
- [ ] 8. Data exfiltration 的三条绕过路径是什么？为什么"允许 github.com"仍可能泄漏？
- [ ] 9. OWASP 从哪年起每版 Top 10 都把 prompt injection 列为头号风险？编码 Agent 的注入入口有哪些？
- [ ] 10. 两层防御分别是什么？为什么说判断层是概率性、固定边界层是确定性的？
- [ ] 11. 对齐训练实测：恶意请求拒绝率与良性/双重用途完成率各是多少？关键的"反直觉"结论是什么？
- [ ] 12. Gray Swan 间接注入基准与 Shade 测试的尝试次数、场景数分别是多少？probes 把两个模型的成功率各降到多少？
- [ ] 13. auto mode classifier 为什么要剥离 tool results？Trajectory Labs 测试中 Claude Code 与 Codex 的成功率各是多少？
- [ ] 14. 为什么 auto mode 是默认？1,053 人研究中人工与 auto mode 的拦截率各是多少？哪三种动作默认需要人工审批？
- [ ] 15. permission rules 的检查顺序是什么？subagent 如何继承？为什么要避免 `Bash(python:*)` 这类 allow rule？
- [ ] 16. hook 失败默认怎样？如何改成阻止？为什么 hook 返回 "allow" 不能越过 deny rule？
- [ ] 17. sandbox 支持的平台有哪些？原生 Windows 下 `failIfUnavailable` 会导致什么？cloud session 的密钥如何存放？
- [ ] 18. pilot checklist 中为什么要"两周不改策略"？review 时应看哪四类事件，处置原则是什么？

---

## 附：库内更多 Anthropic 相关笔记（关联索引）

> [!info] 本次追加（2026-12-15）
> 按你的要求，在 `AI` 目录中检索并纳入更多与 Anthropic 相关的已有笔记。以下笔记**原文件全部保留、内容未作任何改动**，仅在本合集建立一个关联索引，便于横向复习。分两组：A 组为 Anthropic 官方出品；B 组为主题高度关联的深度笔记（第三方整理，大量引用 Anthropic 官方实践）。

### A. Anthropic 官方出品

| 笔记 | 作者 / 来源 | 与本合集呼应 | 核心内容 |
|---|---|---|---|
| [[AI/resources/Building Effective AI Agents _ Anthropic]] | Erik S. & Barry Zhang（Anthropic） | 篇一 Harness / 篇六 Idea→Production | 与数十个团队共建 Agent 的经验总结：最成功的实现用**简单、可组合的模式**而非复杂框架；含 prompt chaining / routing / parallelization / orchestrator-workers / evaluator-optimizer 等工作流模式。 |
| [[AI/resources/Best practices for Claude Code - Claude Code Docs]] | Anthropic（Claude Code 官方文档） | 篇二 上下文工程 / 篇四 大代码库 | Claude Code 是 **agentic coding environment**（能读文件、跑命令、改代码并自主迭代）；几乎所有最佳实践都建立在"上下文窗口填满得很快、性能随填充下降"这一约束上。 |

### B. 主题高度关联（第三方深度笔记，大量引用 Anthropic 官方实践）

| 笔记 | 作者 / 来源 | 与本合集呼应 | 核心内容 |
|---|---|---|---|
| [[harness_engineering_guide-v1.1.0]] | yeasy，1014 页 | 篇一 Harness | 一句话命题「智能体 = 大模型 + Harness」：模型是大脑，Harness 提供执行、记忆与安全保障的身体。 |
| [[context_engineering_guide-v1.2.0]] | yeasy，642 页 | 篇二 上下文工程 | **Write / Select / Compress / Isolate** 四大策略 + Tools → Agent 进阶，与本篇长周期三技术互补。 |
| [[agentic_ai_guide-v1.4.0]] | yeasy，667 页 | 篇六 Idea→Production | 把 LLM 从"能对话"改造成"能行动"：Think→Act→Observe 循环 + 思维链 / ReAct / 反思。 |
| [[ai_security_guide-v1.3.0]] | 677 页 | 篇七 安全 | 大模型安全、提示注入、智能体安全，与合集"bounding the risk"呼应。 |
| [[Claude Code 和 Codex 的 Harness 设计哲学]] | @wquguru，55 页 | 篇一 / 篇四 | 比较解剖：两套系统如何"承认模型不可靠"，并把这种不可靠驯化成可持续工作的工程秩序。 |
| [[Harness Engineering Claude Code设计指南]] | @wquguru，98 页 | 篇一 / 篇四 | 会写代码的模型被放进终端、仓库、团队流程后，怎样才不会把系统带偏。 |
| [[从 0 开始构建 Agent Harness]] | Tony Bai（极客时间） | 篇一 Harness | 用纯 Go 手写工业级 Agent 框架 go-tiny-claw（对标 OpenClaw），极简动态运行时 Main Loop。 |

> [!note] 为什么不把这些笔记的正文搬进来
> 它们都是**独立的长篇文档**（最短 55 页、最长 1014 页），全文搬入会造成内容重复与体积膨胀。按你"直接加一个章节即可、原笔记不要删除"的要求，这里只建**关联索引 + 核心要点**，原笔记保留在原位，双链可直达。

---

## 篇目来源与融合说明

| 篇 | 源文件名（`New` 下） | 类型 | 篇幅 |
|---|---|---|---|
| 篇一 | Agent harness design_ 3 patterns for harnessing Claude's intelligence _ Claude by Anthropic.pdf | 网页打印 PDF（单页） | 11,211 字符正文 |
| 篇二 | Effective context engineering for AI agents _ Anthropic.pdf | 网页打印 PDF（单页） | 20,546 字符正文 |
| 篇三 | Building agents with Agent Skills _ Claude by Anthropic.pdf | 网页打印 PDF（单页） | 14,987 字符正文 |
| 篇四 | How Claude Code works in large codebases_ Best practices and where to start _ Claude by Anthropic.pdf | 网页打印 PDF（单页） | 17,625 字符正文 |
| 篇五 | Don't let infrastructure slow down your agent build _ Claude by Anthropic.pdf | 网页打印 PDF（单页） | 21,527 字符正文 |
| 篇六 | How Anthropic's engineers turn ideas into AI agents _ Claude by Anthropic.pdf | 网页打印 PDF（单页） | 30,188 字符正文 |
| 篇七 | The enterprise guide to securing coding agents _ Claude by Anthropic.pdf | 网页打印 PDF（单页） | 33,490 字符正文 |

> [!note] 融合决策
> 按用户要求「相关联的新文件最好融合成一个笔记」。以上 7 篇同为 Anthropic 官方工程文章、主题高度关联且互相交叉引用，故融合为单一笔记。第 8 个文件 `ai_sdlc_transformation_playbook.pdf`（Atlassian 图片版、有真实印刷页码、组织转型视角）单独成篇：《The AI SDLC Transformation Playbook》，与本合集通过双链互连。
> 每篇的正文小节全部保留，未折叠；各篇自带独立复习检查清单；另附下方全书综合清单。

---

## 全书综合复习检查清单

> [!tip] 合上书能答出以下各篇的核心问题，才算整体过关

### 篇一 Harness & 篇二 上下文工程
- [ ] 1. 什么是 agent harness？三种模式分别是什么？
- [ ] 2. "用 Claude 已知的工具"为何优于精心设计的专用工具？举 SWE-bench 49% 的例子。
- [ ] 3. "问你能停掉什么"三例（编排/管理 context/持久化 context）各解决什么假设过时问题？
- [ ] 4. prompt caching 的五条 breakpoint 原则是什么？为何"静态在前动态在后"？
- [ ] 5. 上下文工程与提示工程的关系？有效 context 的组成有哪些？
- [ ] 6. 长周期任务的三种技术（compaction / 结构化笔记 / 子代理）各自解决什么问题？

### 篇三 Skills & 篇四 大代码库
- [ ] 7. "code is all you need"新范式指什么？为何停止构建专用 Agent 转做 skills？
- [ ] 8. Agent Skill 的三级渐进式披露是什么？各加载时机与 token 成本？
- [ ] 9. SKILL.md 的 name/description 约束（字符数、禁用词）？
- [ ] 10. Agent Skills 与 MCP 的区别？为何说 "MCP connects, skills guide"？
- [ ] 11. agentic search 为何优于 RAG 嵌入式检索（在大代码库场景）？
- [ ] 12. harness 的七个组件（CLAUDE.md/Hooks/Skills/Plugins/LSP/MCP/Subagents）各自加载时机与用途？
- [ ] 13. 为何 CLAUDE.md 要"lean and layered"并随模型进化主动维护？

### 篇五 基础设施 & 篇六 Idea-to-Production
- [ ] 14. 生产就绪栈的 6 个要素是什么？缺每个要素会怎样？
- [ ] 15. 15 位 FDE 中多少位说基础设施没就绪？数据访问/MCP 各花了多久？
- [ ] 16. week one 应该请求哪几项？各自谁拥有、可能拖慢的原因？
- [ ] 17. idea-to-agent 的五阶段（Prioritize/Discover&design/Build&prove/Go live/Sustain）各产出什么？
- [ ] 18. Agent Requirement Document（ARD）的七要素？
- [ ] 19. golden dataset 的四条原则？hillclimbing 与 clustering-before-patching 的含义？

### 篇七 安全
- [ ] 20. 四类 agentic risks 是什么？
- [ ] 21. "scoping the risk"与"bounding the risk"各涵盖哪几章？
- [ ] 22. Claude Code 可部署哪些防御层？如何集中管理与执行控制？

---

## 相关笔记

- [[Agent Harness]]
- [[上下文工程]]
- [[prompt engineering]]
- [[Agent Skills]]
- [[SKILL.md]]
- [[CLAUDE.md]]
- [[MCP]]
- [[prompt injection]]
- [[子代理]]
- [[eval harness]]
- [[golden dataset]]
- [[The AI-Native SDLC Playbook]]
- [[The AI-Enabled SDLC]]
- [[The New SDLC with Vibe Coding]]
- [[The AI SDLC Transformation Playbook]]
