---
title: "How to add skills support to your agent"
source: "How to add skills support to your agent - Agent Skills.pdf"
author: ""
tags:
  - AI
  - Agent
  - Agent Skills
  - 上下文工程
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 重点复习
source_chars: 18619
---

# How to add skills support to your agent

> [!abstract] 全文主线
> 面向 **client implementors（客户端实现方）** 的指南：如何给一个 AI agent 或开发工具加上 [[Skills|Agent Skills]] 支持。
> 覆盖**完整生命周期 5 步**：**发现 skills → 解析 SKILL.md → 向模型披露 catalog → 激活 skill → 长期维护 skill 上下文**。
> 贯穿全文的**核心原则 = progressive disclosure（渐进式披露）**：三级加载，**按需付费 token**。

> [!note] 前提
> 熟悉 **Agent Skills specification**（定义 `SKILL.md` 文件格式、frontmatter 字段、目录约定）。语料中该处为链接锚文本，**未给出 URL**。

> [!warning] 语料说明（如实标注，非原文缺陷）
> 本 PDF 抽取文本**段落顺序被打散**：大量正文块（目录树示例、scanning rules、lenient validation 规则、filter 原因、XML 示例等）被抽取到文末。本笔记已**按语义把它们还原到各自小节**，还原依据为原文的行文指引（如 "Practical scanning rules:"、"Common approaches:" 等提示语）。**所有代码块与数值均按原文原样保留，未改写。**

---

## 正文

### 1 引言：核心集成与两个变量因子

- 目标读者：**client implementors**——要给 AI agent / 开发工具加 skills 支持的开发者。
- **核心集成（core integration）无论 agent 架构如何都相同**；实现细节取决于**两个因子**（原文在 Step 1 后给出完整表述）：

| 因子 | 说明 |
|---|---|
| **Where do skills live?** | 本地运行的 agent 可扫描用户文件系统找 skill 目录；**云托管或沙箱化 agent** 需要替代发现机制——**API、远程 registry、或打包进来的 assets** |
| **How does the model access skill content?** | 若模型**有文件读取能力** → 直接读 `SKILL.md`；否则 → **提供专用工具**，或以**编程方式把 skill 内容注入 prompt** |

> [!note] 核心考点
> 原文明确：**"You don't need to support every scenario — follow the path that fits your agent."** 只需支持匹配自己 agent 的那条路径。

---

### 2 The core principle: progressive disclosure

> [!tip] 本章定位
> **所有 skills-compatible agent 都遵循同一套三级加载策略**。这是全文最核心的一张表，必须背。

| Tier | 加载内容 | 加载时机 | Token 成本 |
|---|---|---|---|
| **1. Catalog** | **name + description** | **session start** | **约 50–100 tokens / skill** |
| **2. Instructions** | **完整 SKILL.md body** | **skill 被激活时** | **< 5000 tokens（recommended）** |
| **3. Resources** | **scripts / references / assets** | **当 instructions 引用它们时** | **视情况而定（varies）** |

- 模型**从一开始就能看到 catalog**，因此知道有哪些 skill 可用。
- 模型判断某个 skill 相关 → 加载完整 instructions。
- instructions 若引用支撑文件 → 模型**按需逐个加载**。
- 效果：**基础 context 保持很小**，同时模型**可按需获得专业知识**。

> [!note] 核心考点（一句话）
> **装了 20 个 skill 的 agent，不必预先支付 20 份完整 instructions 的 token 成本——只为本次对话真正用到的那几个付费。**

---

### 3 Step 1: Discover skills

> [!tip] 本章定位
> 在 **session startup** 时，**找出所有可用 skill 并加载其元数据**。

#### 3.1 Where to scan

##### 3.1.1 两个基本 scope（绝大多数本地 agent 至少扫这两个）

| Scope | 定义 | 说明 |
|---|---|---|
| **Project-level** | 相对于**工作目录（working directory）** | 属于某个项目/仓库特有的 skill |
| **User-level** | 相对于 **home 目录** | 对该用户**跨所有项目**可用 |

- 其他可能的 scope：**管理员部署的组织级（organization-wide）skill**、**agent 自带的内置 skill**。
- 正确的一组 scope **取决于你的 agent 的部署模型**。

##### 3.1.2 目录对照表（每个 scope 内建议同时扫"客户端专属目录"和 `.agents/skills/` 约定）

| Scope | Path | Purpose |
|---|---|---|
| Project | `<project>/.<your-client>/skills/` | 你的客户端的**原生位置** |
| Project | `<project>/.agents/skills/` | **跨客户端互操作** |
| User | `~/.<your-client>/skills/` | 你的客户端的**原生位置** |
| User | `~/.agents/skills/` | **跨客户端互操作** |

> [!note] 核心考点
> - `.agents/skills/` 已成为**被广泛采用的跨客户端 skill 共享约定**。
> - **Agent Skills 规范并不规定 skill 目录放在哪里**（它只定义**目录里面放什么**）。
> - 扫描 `.agents/skills/` 的意义：**其他合规客户端安装的 skill 自动对你的可见，反之亦然**。

##### 3.1.3 其他常见扫描位置

| 额外位置 | 理由 |
|---|---|
| `.claude/skills/`（project 级与 user 级都扫） | **pragmatic compatibility**——很多现存 skill 装在这里 |
| **git root 之前的祖先目录（ancestor directories）** | 对 **monorepo** 有用 |
| **XDG config 目录** | 语料仅留锚文本 "XDG"，未展开 |
| **用户配置的路径** | 自定义 |

##### 3.1.4 目录树示例（原样保留）

```
~/.agents/skills/
├── pdf-processing/
│   ├── SKILL.md          ← discovered
│   └── scripts/
│       └── extract.py
├── data-analysis/
│   └── SKILL.md          ← discovered
└── README.md             ← ignored (not a skill directory)
```

#### 3.2 What to scan for

##### 3.2.1 判定规则

- 在每个 skills 目录内，寻找**包含名为 `SKILL.md`（名字必须精确匹配）的子目录**。

##### 3.2.2 Practical scanning rules（原样保留四条）

| 规则 | 内容 |
|---|---|
| 跳过不含 skill 的目录 | 例如 **`.git/`** 和 **`node_modules/`** |
| 可选尊重 `.gitignore` | 避免扫描 build artifacts |
| 设置合理边界 | 例如 **max depth of 4-6 levels**、**max 2000 directories**，防止在大目录树中失控扫描（runaway scanning） |

#### 3.3 Handling name collisions

- 两个 skill 同名时，应用**确定性的优先级规则（deterministic precedence rule）**。

| 层级 | 规则 |
|---|---|
| **跨 scope** | **通用约定：project-level 覆盖 user-level** |
| **同 scope 内**（例如 `code-review` 同时出现在 `<project>/.agents/skills/` 与 `<project>/.<your-client>/skills/`） | **first-found 或 last-found 都可以——选定一个并保持一致** |

> [!warning] 必做动作
> **发生碰撞时记录一条 warning**，让用户知道某个 skill 被 shadowed（遮蔽）了。

#### 3.4 Trust considerations

> [!warning] 易错点 / 安全风险
> - **Project-level skill 来自你正在操作的仓库，可能是不可信的**（例如刚 clone 下来的开源项目）。
> - 建议：**把 project-level skill 的加载门槛设为一个 trust check——只有用户把该项目文件夹标记为 trusted 时才加载**。
> - 目的：**防止不可信仓库静默地把指令注入 agent 的 context**（prompt injection 的现实路径）。

#### 3.5 Cloud-hosted and sandboxed agents

- 若 agent 跑在**容器或远程服务器**上，就**访问不到用户的本地文件系统**；发现机制按 scope 分别处理：

| Scope | 在沙箱/云环境下的处理方式 |
|---|---|
| **Project-level** | **通常最简单的一种**：即使 agent 在 sandbox 里操作 clone 下来的仓库，**project-level skill 随代码一起走**，可从仓库目录树扫描 |
| **User-level / organization-level** | **沙箱里不存在** → 需从**外部来源供给**：clone 一个配置仓库、通过设置接受 **skill URLs 或 packages**、或让用户**通过 Web UI 上传 skill 目录** |
| **Built-in skills** | 可作为**静态 assets 打包进 agent 的部署制品**，每次 session 都可用，**无需外部拉取** |

> [!note] 核心考点
> **一旦 skill 对 agent 可用，生命周期的其余部分（parsing、disclosure、activation）完全相同**——云/沙箱只影响 Step 1。

---

### 4 Step 2: Parse SKILL.md files

> [!tip] 本章定位
> 对每个发现的 `SKILL.md`，**抽取 metadata 与 body content**。

#### 4.1 Frontmatter extraction

- `SKILL.md` 由两部分组成：**`---` 定界符之间的 YAML frontmatter** + **结束定界符之后的 markdown body**。
- 解析三步：

1. 找到文件**开头**的 `---` 与其**之后**的 `---`
2. 解析其间的 YAML block，抽取 **`name`** 与 **`description`（必需）**，以及任意可选字段
3. **closing `---` 之后的全部内容，trim 之后**，就是 skill 的 body content

> [!info] 补充
> 完整 frontmatter 字段及约束见 **Agent Skills specification**（语料仅留锚文本，无 URL）。

#### 4.2 Handling malformed YAML

- 背景：为**其他客户端**编写的 skill 文件可能含有**技术上不合法**、但对方解析器恰好能接受的 YAML。
- **最常见的问题：值里含冒号却没加引号。**
- 原文示例（原样保留）：

```yaml
# Technically invalid YAML — the colon breaks parsing
description: Use this skill when: the user asks about PDFs
```

- 建议对策：**考虑一个 fallback——把这类值用引号包起来，或转成 YAML block scalars，然后重试**。代价很小，能显著改善跨客户端兼容性。

#### 4.3 Lenient validation（宽松验证）

> [!note] 原则
> **对问题发出 warning，但只要可能就仍然加载该 skill。** 记录 diagnostics 以便呈现给用户（**debug 命令、日志文件、或 UI**），**但不要因为表面问题阻断加载**。

| 情况 | 处理 |
|---|---|
| **name 与父目录名不匹配** | **warn，仍然加载** |
| **name 超过 64 字符** | **warn，仍然加载** |
| **description 缺失或为空** | **跳过该 skill**（description 对 disclosure 是必需的），**记录 error** |
| **YAML 完全无法解析** | **跳过该 skill**，**记录 error** |

> [!warning] 有意放松规范（如实标注）
> **Agent Skills 规范对 `name` 字段定义了严格约束**（须与父目录匹配、字符集、最大长度）。上面的**宽松做法是故意放松这些约束**，以提升与其他客户端所写 skill 的兼容性。

#### 4.4 What to store

**最小必需三字段：**

| Field | Description |
|---|---|
| `name` | 来自 frontmatter |
| `description` | 来自 frontmatter |
| `location` | **指向该 SKILL.md 文件的绝对路径** |

- 存进一个**以 name 为 key 的内存 map**，便于激活时快速查找。
- **body 的存储时机**是个权衡：

| 方案 | 优点 | 缺点 |
|---|---|---|
| **discovery 时就存 body** | **激活更快** | 占内存 |
| **激活时再从 location 读** | **总体内存更省**，且能**拾取两次激活之间 skill 文件的改动** | 激活稍慢 |

> [!note] base directory
> skill 的**基目录 = `location` 的父目录**，之后用于**解析相对路径**与**枚举打包资源**——需要时从 `location` 推导即可。

---

### 5 Step 3: Disclose available skills to the model

> [!tip] 本章定位
> **告诉模型有哪些 skill 存在，但不加载其完整内容。** 这就是 **Tier 1: Catalog**。

#### 5.1 Building the skill catalog

- 每个 skill 包含：**`name`**、**`description`**，可选 **`location`**（SKILL.md 路径）。
- **格式随意**（适合你的技术栈即可）：**XML、JSON、或 bulleted list 都行**。

原文 XML 示例（原样保留；语料中 `</description>` 与 `<description>` 结尾有截断，如实保留）：

```xml
<available_skills>
<skill>
<name>pdf-processing</name>
<description>Extract PDF text, fill forms, merge files. Use when handling PDFs.<
<location>/home/user/.agents/skills/pdf-processing/SKILL.md</location>
</skill>
<skill>
<name>data-analysis</name>
<description>Analyze datasets, generate charts, and create summary reports.</des
<location>/home/user/project/.agents/skills/data-analysis/SKILL.md</location>
</skill>
</available_skills>
```

**`location` 字段的两个作用：**

1. 使 **file-read activation** 成为可能（见 Step 4）
2. 给模型一个**基路径**，用于解析 skill body 中的**相对引用**（如 `scripts/evaluate.py`）

> [!note] 何时可省略 location
> 若你的**专用激活工具在其结果中已提供 skill 目录路径**（见 Step 4），就可以从 catalog 中省略 `location`；**否则必须包含**。

- 成本：**每个 skill 约增加 50–100 tokens**。即使装了几十个 skill，catalog 依然紧凑。

#### 5.2 Where to place the catalog

| 方案 | 做法 | 适用/优劣 |
|---|---|---|
| **System prompt section** | 把 catalog 作为系统提示中一个**带标签的 section**，前面加一段简短的"如何使用 skills"说明 | **最简单**，且**任何有文件读取工具的模型都能用** |
| **Tool description** | 把 catalog **嵌入一个专用 skill-activation 工具的 description** | **保持系统提示干净**，并天然把 discovery 与 activation 耦合起来 |

> [!note] 结论
> **两种都可行**。System prompt 更简单、兼容性更广；**当你有专用激活工具时，嵌进 tool description 更干净**。

#### 5.3 Behavioral instructions

- 在 catalog 旁**放一小段指令块**，告诉模型**如何以及何时**使用 skills。措辞取决于你支持哪种激活机制。

**若模型通过读文件激活（原样保留）：**

```
The following skills provide specialized instructions for specific tasks.
When a task matches a skill's description, use your file-read tool to load
the SKILL.md at the listed location before proceeding.
When a skill references relative paths, resolve them against the skill's
directory (the parent of SKILL.md) and use absolute paths in tool calls.
```

**若模型通过专用工具激活（原样保留）：**

```
The following skills provide specialized instructions for specific tasks.
When a task matches a skill's description, call the activate_skill tool
with the skill's name to load its full instructions.
```

> [!warning] 易错点
> 指令要**简洁**。目标是告诉模型"**skills 存在 + 怎么加载**"；**详细指令由 skill 内容自己在加载后提供**。

#### 5.4 Filtering

**应从 catalog 中排除的 skill（常见原因，原文列举）：**

| # | 排除原因 |
|---|---|
| 1 | **用户在设置中禁用了该 skill** |
| 2 | **权限系统拒绝对该 skill 的访问** |
| 3 | **该 skill 已选择退出模型驱动激活**（例如通过 **`disable-model-invocation` flag**） |

> [!warning] 关键实现细节
> **被过滤的 skill 要从 catalog 里彻底隐藏，而不是列入 catalog 后在激活时再拦截。** 否则模型会**浪费轮次**去尝试加载用不了的 skill。

#### 5.5 When no skills are available

> [!note] 核心考点
> 如果一个 skill 都没发现 → **完全省略 catalog 与 behavioral instructions**。
> **不要**显示一个空的 `<available_skills/>` block，**不要**注册一个没有合法选项的 skill tool——**这会迷惑模型**。

---

### 6 Step 4: Activate skills

> [!tip] 本章定位
> 当模型或用户选中某个 skill 时，**把完整 instructions 投递进对话 context**。这就是 **Tier 2: Instructions**。

#### 6.1 Model-driven activation

> [!note] 核心考点（反直觉）
> **多数实现依赖模型自己的判断作为激活机制，而不是在 harness 侧做 trigger matching 或关键词检测。** 模型读 catalog → 判断某 skill 与当前任务相关 → 加载它。

**两种实现模式：**

##### 6.1.1 File-read activation

- 模型用它的**标准文件读取工具**，传入 catalog 中的 `SKILL.md` 路径。
- **无需任何特殊基础设施**——agent 已有的读文件能力就够。
- 模型以 **tool result** 的形式收到文件内容。
- **当模型有文件访问能力时，这是最简单的方案。**

##### 6.1.2 Dedicated tool activation

- 注册一个工具（例如 **`activate_skill`**），**接收 skill name，返回其内容**。
- **当模型不能直接读文件时，这是必需的**；即使能读文件，这也是**可选但有用**的。
- **相较裸文件读取的优势（原文列举）：**

| # | 优势 |
|---|---|
| 1 | **控制返回什么内容**——例如剥离 YAML frontmatter 或保留它 |
| 2 | **用结构化标签包裹内容**，便于 context management 期间识别 |
| 3 | **把打包资源（如 `references/*`）与 instructions 一起列出** |
| 4 | **强制执行权限或提示用户同意** |
| 5 | **跟踪激活情况以做 analytics** |

> [!warning] 防幻觉必做
> 若使用专用激活工具，**把 `name` 参数约束为合法 skill name 的集合**（例如在 tool schema 中用 **enum**）。这可以**防止模型幻觉出不存在的 skill name**。
> **若没有任何 skill 可用，就完全不要注册该工具。**

#### 6.2 User-explicit activation

- 用户也应能**直接激活** skill，无需等模型决定。
- 最常见模式：**slash command 或 mention 语法**（**`/skill-name`** 或 **`$skill-name`**），由 **harness 拦截**。
- 具体语法自定，**关键在于 harness 负责查找与注入**，使**模型不需要自己采取激活动作**就收到 skill 内容。
- 可选增强：**autocomplete widget**（用户打字时列出可用 skill）提升可发现性。

#### 6.3 What the model receives

| 选项 | 内容 | 说明 |
|---|---|---|
| **Full file** | 模型看到**整个 SKILL.md，含 YAML frontmatter** | **file-read activation 的自然结果**；对专用工具也是合法选择。**frontmatter 可能含有激活时有用的字段**（原文举例：某个字段标注 **environment requirements**，可影响模型如何执行该 skill 的指令） |
| **Body only（剥离 frontmatter）** | harness 解析并移除 YAML frontmatter，**只返回 markdown instructions** | **在采用专用激活工具的现有实现中，多数走这条路**——在 discovery 阶段抽取 name/description 之后剥离 |

> [!note] 结论：**两种做法在实践中都可行。**

#### 6.4 Structured wrapping

- 若使用专用激活工具，考虑**用标识性标签包裹 skill 内容**。原文示例（原样保留）：

```xml
<skill_content name="pdf-processing">
# PDF Processing
## When to use this skill
Use this skill when the user needs to work with PDF files...
[rest of SKILL.md body]
Skill directory: /home/user/.agents/skills/pdf-processing
Relative paths in this skill are relative to the skill directory.
<skill_resources>
<file>scripts/extract.py</file>
<file>scripts/merge.py</file>
<file>references/pdf-spec-summary.md</file>
</skill_resources>
</skill_content>
```

**实际收益（原文列举）：**

| # | 收益 |
|---|---|
| 1 | **模型能清楚区分 skill 指令与对话中的其他内容** |
| 2 | **harness 能在 context compaction 期间识别 skill 内容** |
| 3 | **打包资源被呈现给模型，但又不会被急切加载** |

#### 6.5 Listing bundled resources

- 专用激活工具返回 skill 内容时，**可以枚举 skill 目录中的支撑文件（scripts、references、assets）——但不应急切读取它们**。
- 模型在 **skill 指令引用到某个具体文件时**，才用它的文件读取工具**按需加载**。
- 对**很大的 skill 目录**：考虑**给列表加上限（capping the listing）**，并**注明该列表可能不完整**。

#### 6.6 Permission allowlisting

> [!warning] 易错点（体验杀手）
> 若 agent 有**权限系统**管控文件访问，**要把 skill 目录加入 allowlist**，让模型读取打包资源时**不再触发用户确认弹窗**。
> 否则：**每引用一次打包脚本或参考文件就弹一次权限对话框**，对"资源不止 SKILL.md 本身"的 skill 会**彻底打断流程**。

---

### 7 Step 5: Manage skill context over time

> [!tip] 本章定位
> skill 指令进入对话 context 之后，**要让它在这整个 session 期间持续有效**。

#### 7.1 Protect skill content from context compaction

> [!warning] 最关键的一条（必考）
> **若你的 agent 在 context window 填满时会截断或摘要较旧的消息——请把 skill 内容从剪枝中豁免（exempt from pruning）。**
> **理由**：skill 指令是**持久的行为指引（durable behavioral guidance）**；中途丢失会**静默地降低 agent 表现，且不产生任何可见错误**——**模型继续运行，但已经没了 skill 提供的专门指令**。

**Common approaches（原文列举）：**

| # | 做法 |
|---|---|
| 1 | **把 skill 工具的输出标记为 protected**，让剪枝算法跳过它们 |
| 2 | **使用 Step 4 中的结构化标签**来识别 skill 内容，并在 compaction 期间保留它们 |

#### 7.2 Deduplicate activations

- 建议**跟踪当前 session 中已激活的 skill**。
- 若模型（或用户）试图加载**已在 context 中**的 skill → **跳过这次重新注入**，避免同一份指令在对话中重复出现多次。

#### 7.3 Subagent delegation (optional)

> [!note] 高级模式（仅部分 client 支持）
> **不把 skill 指令注入主对话，而是在一个独立的 subagent session 中运行该 skill**：
> `subagent 接收 skill 指令 → 执行任务 → 把工作摘要返回主对话`
> **适用**：**当某个 skill 的 workflow 复杂到值得拥有一个专注的独立 session 时**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 生命周期 5 步按顺序是什么？
> 2. 核心集成因哪**两个因子**而变？（skills 住哪 / 模型怎么访问）
> 3. Progressive disclosure 三级各自加载什么、何时加载、token 成本？
> 4. "装 20 个 skill" 的 token 代价到底是多少？为什么？
> 5. Project-level 与 User-level 的定义分别相对什么目录？
> 6. 四个目录路径表（两种 scope × 原生/` .agents/skills/`）？
> 7. 规范是否规定 skill 目录放哪？扫 `.agents/skills/` 的意义是什么？
> 8. 除基本四处外还有哪些可选扫描位置？（至少说出 `.claude/skills/`、祖先目录、XDG、用户配置）
> 9. 判定"这是不是一个 skill 目录"的标准？
> 10. Practical scanning rules 三条（跳过什么 / gitignore / 边界数值）？最大深度与最大目录数是多少？
> 11. 同名冲突的跨 scope 规则？同 scope 内规则？必须做什么额外动作？
> 12. Trust consideration 的风险与建议门槛做法？要防的是什么攻击？
> 13. 云/沙箱环境下 project / user+org / built-in 三类 skill 分别怎么供给？
> 14. 解析 SKILL.md 的三步？
> 15. 最常见的 malformed YAML 问题是什么？原文示例？fallback 建议？
> 16. Lenient validation 的四种情况各怎么处理？（哪两种 warn 但加载、哪两种跳过）
> 17. name 字段的严格约束被有意放松，理由是什么？
> 18. 必须存储的三个字段是什么？存在什么结构里？
> 19. body 在 discovery 时存 vs 激活时读，各自的取舍？
> 20. catalog 里 `location` 的两个作用？何时可省略？
> 21. catalog 放哪两种位置？各自优劣？
> 22. 两种 behavioral instruction 分别怎么措辞（file-read / dedicated tool）？
> 23. Filtering 的三个常见原因？为什么必须"完全隐藏"而不是"激活时拦截"？
> 24. 没有任何 skill 时**不要**做什么两件事？
> 25. 激活的主流机制是什么（harness 匹配 vs 模型判断）？
> 26. File-read activation 与 Dedicated tool activation 各自的适用条件？
> 27. 专用激活工具的**五个优势**？
> 28. 防模型幻觉 skill name 的做法？没有 skill 时工具怎么处理？
> 29. 用户显式激活的常见语法？harness 的职责是什么？
> 30. 激活时模型收到的两种内容形态？多数实现选哪种？
> 31. 结构化包裹的**三个收益**？
> 32. 打包资源列举时的两条要求（不急切读取 / 大目录怎么办）？
> 33. 权限 allowlist 不做的后果是什么？
> 34. context compaction 时为什么要豁免 skill 内容？失效的表现是什么（有无可见错误）？
> 35. protect skill content 的两种做法？
> 36. 去重激活的目的是什么？subagent delegation 适用条件？

## 相关笔记

- [[Skills|Agent Skills]]
- [[Skills|SKILL.md]]
- **渐进式披露**
- [[上下文工程]]
- [[上下文压缩]]
- [[Agent]]
- [[Subagent]]
- [[Agent Harness]]
- **Tool Use**
- **Prompt Injection**
- **YAML Frontmatter**
- **XDG**
