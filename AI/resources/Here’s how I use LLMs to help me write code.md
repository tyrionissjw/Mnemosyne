---
title: "Here's how I use LLMs to help me write code"
source: "Here’s how I use LLMs to help me write code.pdf"
author: "Simon Willison"
tags:
  - AI
  - AI辅助编程
  - 提示工程
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 29501
---

# Here's how I use LLMs to help me write code

> [!abstract] 全文主线（Simon Willison，2025-03-11）
> 用 [[LLM]] 写代码**既困难又反直觉**（difficult and unintuitive），说它容易的人（多半无意中）在误导你。作者的答案是一套**可迁移的工作习惯**，一句话概括：**管理上下文 = 管理产出质量；研究阶段让模型给选项，生产阶段把模型当"数字实习生"下精确指令；代码必须自己跑过才算交付；随时准备接管。**
> 心智模型：把 LLM 当成一个**过度自信（over-confident）的结对编程助手**——查资料飞快、能立刻吐出相关示例、执行枯燥任务毫无怨言，但**一定会犯错**。

> [!tip] 复习定位
> 原文是博客长文（PDF 单页抓取，无页码），共 14 个小节（侧栏目录只列了 8 个，正文目录列全 14 个——本文按**正文目录的 14 节**展开，一节不落）。最有复习价值的是第 3 节（上下文）、第 5 节（精确指令 + 函数签名）、第 10 节（Claude Code 完整实录）。

---

## 0. 文章元信息与前提

| 项 | 值 |
|---|---|
| 作者 | **Simon Willison** |
| 发布 | **11th March 2025 at 2:09 pm** |
| 系列 | *How I use LLMs and ChatGPT* 第 **25** 篇（前后篇：24 = Building Python tools with a one-shot prompt using uv run and Claude Projects；26 = Not all AI-assisted programming is vibe coding） |
| 标签计数（侧栏） | `ai 2,201`、`llms 1,917`、`generative-ai 1,950`、`ai-assisted-programming 403`、`coding-agents 240`、`anthropic 331`、`claude 303`、`claude-code 124`、`github-actions 70`、`vibe-coding 94`、`openai 450`、`gemini 194`、`files-to-prompt 24`、`tools 74`、`prompt-to-app 39`、`claude-artifacts 36` |
| 作者背景主张 | 已用 LLM 写代码**两年多**并持续获得好结果 |

> [!warning] 抓取件的两处噪声（如实标注，不据此推断内容）
> 1. 侧栏「More recent articles」显示 2026 年 8 月的文章日期，而本文发布于 2025-03-11 —— 这是**抓取时刻**的侧栏状态，与正文无关。
> 2. 文末 `#` 行为页面装饰，无内容。

> [!question] 全文总纲（14 节）
> 1 Set reasonable expectations → 2 Account for training cut-off dates → 3 Context is king → 4 Ask them for options → 5 Tell them exactly what to do → 6 You have to test what it writes! → 7 Remember it's a conversation → 8 Use tools that can run the code for you → 9 Vibe-coding is a great way to learn → 10 A detailed example using Claude Code → 11 Be ready for the human to take over → 12 The biggest advantage is speed of development → 13 LLMs amplify existing expertise → 14 Bonus: answering questions about codebases

---

## 1. Set reasonable expectations（设定合理预期）

> [!note] 核心判断
> 别信 "AGI" 炒作——**LLM 仍然是花哨的自动补全（fancy autocomplete）**。它们做的全部事情就是**预测一个 token 序列**；但**写代码恰好主要是把 token 按正确顺序串起来**，所以只要你**把它们指向正确的方向**，它们可以极其有用。

| 错误预期 | 正确用法 |
|---|---|
| 假设这项技术能**完美实现你的项目**、你无需动用任何自身技能 | 用它来**增强（augment）**你的能力 |
| 期望一次成功 | 期望**迭代** |

**心智模型：过度自信的结对编程助手**

- 查东西**闪电般快**；
- 能**随叫随到地**产出相关示例；
- 能**毫无怨言**地执行枯燥任务；
- **"过度自信"是关键**：它们绝对会犯错，有时细微、有时巨大。

> [!warning] 反直觉点：不要拟人化地归罪
> 这些错误可能是**深度非人类（deeply inhuman）**的——如果一个人类合作者**幻觉出一个不存在的库或方法**，你会立刻失去对他的信任。
> **不要陷入陷阱**：认为「足以让人类失去信誉的失败，也应以同样方式让机器失去信誉」。机器幻觉一个库 ≠ 这个机器就没用了。
> 正确做法：把**模型做不到的任务记下来**——这些是**有用的教训**，也是**值得存起来的示例**：当一个新模型能在旧模型搞不定的任务上给出可用结果，那就是**强模型的信号**。

---

## 2. Account for training cut-off dates（考虑训练截止日期）

1. **训练截止日期 training cut-off date** = 模型训练数据**停止收集**的日期。
   - OpenAI 模型通常是 **October 2023** 或 **May 2024**；其他供应商可能更新。
2. 对**代码**极其重要：它决定了模型**熟悉哪些库**。若你用的库自 2023 年 10 月以来有**重大破坏性变更（major breaking change）**，某些 OpenAI 模型不会知道！
3. 作者的应对：**选库时主动考虑这一点**——优先**稳定性好、足够流行**（大量示例已进入训练数据）的库，即 **boring technology** 原则：**在你项目独特的卖点上创新，其余一律用久经考验的方案**。
4. 超出训练数据的库**仍可**让 LLM 帮忙，但你要**多干活**——必须把**该库近期的使用示例**作为 prompt 的一部分喂进去。

> [!question] 自测
> 为什么"选一个 2024 年才发布的新库"会显著削弱 LLM 辅助效果？

---

## 3. Context is king（上下文为王）

> [!abstract] 本节是全文最重要的一节
> 从 LLM 获得好结果的**大部分技艺**归结为**管理它的 context —— 即当前对话中的文本**。

1. **上下文 ≠ 你喂进去的那一句 prompt**：成功的 LLM 交互通常表现为**对话**，上下文 = 当前会话线程中**你的每条消息 + LLM 的每条回复**。
2. **开新对话 = 上下文归零**。这很重要：**当一段对话不再有用时，常见解法就是推倒重来（wipe the slate clean and start again）**。
3. **超越对话的上下文机制**

| 工具 | 上下文扩展方式 |
|---|---|
| **Claude Projects** | 可预置**相当大量**的文本，包括新能力：**直接从 GitHub 仓库导入代码**（作者用得很多） |
| **Cursor / VS Code Copilot** | 自动包含**当前编辑器会话与文件布局**；Cursor 还可用 **@commands** 拉入额外文件或文档 |
| ChatGPT / Claude **网页或 App 界面** | 作者**主要**直接用这两个界面，因为**更容易看清到底什么进了上下文**——把上下文遮住的工具**效果更差** |

4. **利用"之前的回复也是上下文"**：
   - 复杂编码任务：先让 LLM 写一个**更简单的版本**，验证它能跑，再**迭代**到更复杂的实现；
   - 作者常**在开新聊天时先倒进一段现有代码**来播种上下文，然后让 LLM 修改它。
5. **作者最爱的提示技巧**：**丢进几个与我想要构建的东西相关的完整示例**，然后让 LLM 以它们为灵感做新项目。实例：他的 **JavaScript OCR 应用**，结合了 **Tesseract.js** 与 **PDF.js**——两个他用过、且**能在 prompt 里提供可工作示例**的库。

> [!warning] 易错点
> 把「上下文」理解成「单次 prompt」。真正的杠杆在**线程历史 + 预置文本 + 示例代码**。

---

## 4. Ask them for options（让它们给选项）

1. 多数项目始于开放问题：这件事**可能做到吗**？有**哪些潜在实现方式**？哪些选项**最好**？作者用 LLM 做**初期研究阶段**的一部分。
2. 真实 prompt 模板：
   - `what are options for HTTP libraries in Rust? Include usage examples`
   - `what are some useful drag-and-drop libraries in JavaScript? Build me an artifact demonstrating each one`（对 Claude）
3. **训练截止在此同样相关**：更新的库不会被推荐。作者认为这通常**没问题**——他不要最新的，他要**最稳定、存在时间久到 bug 已被磨平**的那个。
4. 若要用更新的东西，**在 LLM 世界之外自己研究**。
5. **启动任何项目的最佳方式是先做一个原型**，证明关键需求可以被满足。作者的经验：坐下打开笔记本后**几分钟内** LLM 就能给他一个可工作的原型，**有时甚至在手机上完成**。

---

## 5. Tell them exactly what to do（精确告诉它做什么）

> [!note] 模式切换（关键）
> 初期研究结束后，作者**彻底改变模式**：写生产代码时，他对 LLM 的使用**更加专断（authoritarian）**——把它当成**一个数字实习生（digital intern）**，按他的详细指令打字。

### 5.1 真实 prompt 实例（原文照录）

```text
Write a Python function that uses asyncio httpx with this signature:
async def download_db(url, max_size_bytes=5 * 1025 * 1025): -> pathlib.Path
Given a URL, this downloads the database to a temp directory and returns a
path to it. BUT it checks the content length header at the start of streaming back
that data and, if it's more than the limit, raises an error. When the download
finishes it uses sqlite3.connect(...) and then runs a PRAGMA quick_check to confirm
the SQLite data is valid—raising an error if not. Finally, if the content length
header lies to us— if it says 2MB but we download 3MB—we get an error raised
as soon as we notice that problem.
```

> [!warning] 原文疑为笔误（如实标注）
> 签名里写的是 `max_size_bytes=5 * 1025 * 1025`，而按字面意思应为 5 MB = `5 * 1024 * 1024`。**原文写的是 1025 而非 1024**，本文照录不改，标注为原文笔误/待核。

| 对比 | 数值 |
|---|---|
| 作者自己写这个函数 | 要花 **接近十五分钟（the better part of fifteen minutes）**去查细节并调通 |
| Claude 完成 | **15 秒** |

### 5.2 为什么用函数签名

- LLM 对**函数签名**响应极好：作者**充当函数设计者**，LLM **按规格填充函数体**。
- 后续常跟一句：`Now write me the tests using pytest`——同样**由他指定技术选型**，让 LLM 省掉把他脑子里已有的代码敲出来的时间。

> [!note] 反驳"打代码比打英文更快"
> 作者的回答：对他而言**真的不是了**。**代码必须正确；英文有巨大的捷径空间**——可以含糊、可以有错别字、可以在记不清名字时说 `use that popular HTTP library`。
> 好的编码 LLM 极擅**填空**，而且**比他勤快**：会记得捕获可能的异常、添加准确的 docstring、标注相关类型。

---

## 6. You have to test what it writes!（必须测试它写的东西）

> [!warning] 唯一不能外包的事
> 有一件事**绝对不能外包给机器**：**测试代码是否真的能跑**。
> 你作为软件开发者的责任是**交付可工作的系统**。**如果你没见过它跑起来，它就不是可工作的系统**。你需要投资强化**手工 QA 习惯**。

- 这也许不 glamorous，但无论有没有 LLM 参与，它一直是发布好代码的关键部分。
- 作者上周（撰写本文时）刚就这一点写过长文。

---

## 7. Remember it's a conversation（记住这是一场对话）

1. 不喜欢 LLM 写的东西？**直接让它重构，它绝不会抱怨**：
   - `Break that repetitive code out into a function`
   - `use string manipulation methods rather than a regular expression`
   - 甚至 `write that better!`
2. LLM 第一次产出的代码**很少是最终实现**，但它能为你**重打几十次**而从不沮丧或厌烦。
3. 偶尔第一次 prompt 就能得到好结果——**练习越多越频繁**——但作者预期**至少需要几次 follow-up**。

> [!note] 作者怀疑这是很多人 missed 的关键技巧之一
> **糟糕的初始结果不是失败，而是把模型推向你真正想要之物的起点。**

---

## 8. Use tools that can run the code for you（用能替你跑代码的工具）

> [!abstract] 选型标准
> **"run-the-code-in-a-loop" 模式强大到作者按「能否安全地运行并迭代我的代码」来挑选核心 LLM 编码工具。**

| 工具 | 机制 | 安全边界 |
|---|---|---|
| **ChatGPT Code Interpreter** | ChatGPT 直接编写并执行 Python，跑在 OpenAI 管理的 **Kubernetes sandbox VM** 中 | **完全安全**：甚至**不能发起出站网络连接**——最坏情况只是临时文件系统被弄乱然后重置 |
| **Claude Artifacts** | 构建完整的 **HTML+JavaScript+CSS** Web 应用，显示在 Claude 界面内 | 显示在**高度锁定的 iframe 沙箱**中，限制能力但防止**意外泄露你的私有 Claude 数据** |
| **ChatGPT Canvas** | 与 Claude Artifacts 能力类似的新特性 | 作者自认**探索得还不够** |

**更冒险一些的**（作者尚未花足够时间给出推荐）：

- **Cursor** 的 "Agent" 功能（**Windsurf** 及越来越多编辑器也有）
- **Aider**：这类模式的**领先开源实现**，也是 **dogfooding 的绝佳例子——Aider 近期版本的 80%+ 由 Aider 自己写成**
- **Claude Code**：Anthropic 进入该领域的新选手（下一节详述）

> [!warning] 作者的谨慎态度
> 他对其中一些工具**略为谨慎**，因为**错误的命令可能造成真实损害**——所以他倾向只用**在安全沙箱里跑代码**的那些。

---

## 9. Vibe-coding is a great way to learn（氛围编码是极佳的学习方式）

1. **Andrej Karpathy** 在本文撰写前**一个多月**创造了 **vibe-coding** 一词，随即流行。原文引用：

   > There's a new kind of coding I call "vibe coding", where you fully give in to the vibes, embrace exponentials, and forget that the code even exists. [...] I ask for the dumbest things like "decrease the padding on the sidebar by half" because I'm too lazy to find it. I "Accept All" always, I don't read the diffs anymore. When I get error messages I just copy paste them in with no comment, usually that fixes it.

2. Andrej 认为这 **"not too bad for throwaway weekend projects"**；作者补充：这也是**探索这些模型能力的绝佳方式——而且真的很好玩**。
3. **学习 LLM 的最佳方式是与它们玩**：把荒唐的想法丢给它们、vibe-coding 到"几乎能跑"，是**加速建立「什么有用、什么没用」直觉**的真正有效方法。
4. 作者**在 Andrej 命名之前就在 vibe-coding**：他的 **`simonw/tools` GitHub 仓库**有 **77 个 HTML+JavaScript 应用 + 6 个 Python 应用**，**每一个都是靠提示 LLM 构建的**；他以**每周数个新原型**的速度添加。
5. 可直接试用：**tools.simonwillison.net**（GitHub Pages 发布的仓库版本）。更详细的笔记见他 10 月的 *Everything I built with Claude Artifacts this week*。
6. **想看每个工具所用聊天记录？** 几乎总是在**该页面的 commit history 里链接着**——或访问新的 **colophon page** 索引（下一节就是它的构建过程）。

---

## 10. A detailed example using Claude Code（完整实录）

> [!info] 背景
> 写本文时作者想到要做 `tools.simonwillison.net/colophon` 页面：一个能比 GitHub 更直观地展示**每个工具的 commit 历史**的索引页。他顺便用它演示自己的 AI 辅助编码流程。
> **选 Claude Code 的原因**：他需要它**能直接在他笔记本上、针对已有的 tools 仓库运行 Python 代码**。

### 10.1 会话 1：从 0 到 colophon 页面

会话结束运行 `/cost`：

```
> /cost
  ⎿  Total cost: $0.61
     Total duration (API): 5m 31.2s
     Total duration (wall): 17m 18.7s
```

> [!note] 结论：初始项目**从开始到结束 17 分钟出头**，API 花费 **61 美分**。

**Prompt 1（收集数据）——作者自称没怎么想，近乎意识流：**

```text
Almost all of the HTML files in this directory were created using Claude prompts,
and the details of those prompts are linked in the commit messages. Build a
Python script that checks the commit history for each HTML file in turn and
extracts any URLs from those commit messages into a list. It should then output
a JSON file with this structure: {"pages": {"name-of-file.html": ["url"], {"name-of-
file-2.html": ["url1", "url2"], ...—as you can see, some files may have more than
one URL in their commit history. The script should be called gather_links.py and
it should save a JSON file called gathered_links.json
```

**Prompt 2（检查初版结果后发现的 bug）：**

```text
It looks like it just got the start of the URLs, it should be getting the whole URLs
which might be to different websites—so just get anything that starts https:// and
ends with whitespace or the end of the commit message
```

**Prompt 3（改主意：连完整 commit message 也要）：**

```text
Update the script—I want to capture the full commit messages AND the URLs—
the new format should be {"pages": {"aria-live-regions.html": {"commits": [{"hash":
hash, "message": message, "date": iso formatted date], "urls": [list of URLs like
before]
```

> [!note] 技巧
> **像这样提供示例（example）是拿到你确切想要之物的捷径。**
> 注意：到这一步为止，作者**一眼都没看过 `gather_links.py` 的代码**——这是**纯 vibe-coding**：他只看它在做什么，把实现细节完全留给 LLM。

**Prompt 4（生成页面）：**

```text
This is working great. Write me a new script called build_colophon.py which
looks through that gathered JSON file and builds and saves an HTML page. The
page should be mobile friendly and should list every page—with a link to that
page—and for each one display the commit messages neatly (convert newlines
to br and linkify URLs but no other formatting)—plus the commit message dates
and links to the commits themselves which are in
https://github.com/simonw/tools
```

> [!note] Claude 知道 GitHub URL 的规则
> 告诉它要链接到 commit 并提供仓库名，**足以让它猜出** `https://github.com/simonw/tools/commit/fd9daf885c924ba277806b3440457d52b0ad90a8` 这样的 URL。
> 作者在网页设计上**信任 Claude 的默认品味**——只说了 `the page should be mobile friendly` 就到此为止。

**Prompt 5（修 bug，自动完成）：**

```text
it's not working right. ocr.html had a bunch of commits but in colophon.html there
is only one link and heading for the first commit and the rest are shown within
that same block—there should be separate HTML chunks with links and
formatted dates for each of the other commits. Also the neatly formatted date
should include the HH:MM as well as the date
```

**Prompt 6、7（最后两处微调）：**

```text
it's almost perfect, but each page should have the commits displayed in the
opposite order—oldest first
```
```text
One last change—the pages are currently listed alphabetically, lets instead list
them with the most recently modified at the top
```

> [!info] 会话 1 复盘
> 整个项目到此结束：得到 `build_colophon.py` 与生成的页面。**7 次 prompt**，作者全程未读实现代码，靠**观察行为 + 提供输出格式示例 + 指出具体偏差**驱动。

### 10.2 会话 2：自定义 GitHub Pages 构建

需求：把 colophon 部署为站点的一部分，但**不想把 `colophon.html` 签进仓库**。

> [!warning] 作者**开了一个全新的 Claude Code 会话**（clearing the slate），并且**这次他非常仔细地盯着它在做什么**——因为他**不知道如何**这样自定义 GitHub Pages 构建，既想学会，又要提防它**幻觉细节**而失败。

```text
This repo is deployed using GitHub Pages. I want to modify the build slightly—
before deploying to GitHub Pages it should run python gather_links.py which will
generate a file called gathered_links.json—then it should run python
build_colophon.py which will use that file to create colophon.html—I want both
gathered_links.json and colophon.html to be published to GitHub pages but I do
not want them checked into the repo itself
```

**Claude 请求许可后创建的 `.github/workflows/pages.yml`（原文照录）：**

```yaml
name: Deploy to GitHub Pages
on:
  # Run on push to main branch
  push:
    branches: [ main ]
  # Allow manual trigger
  workflow_dispatch:
# Sets permissions of the GITHUB_TOKEN
permissions:
  contents: read
  pages: write
  id-token: write
# Allow only one concurrent deployment
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Need full history for git log in gather_links.py
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
      - name: Generate links and build colophon
        run: |
          python gather_links.py
          python build_colophon.py
      - name: Setup Pages
        uses: actions/configure-pages@v4
      - name: Build with Jekyll
        uses: actions/jekyll-build-pages@v1
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

> [!note] 作者欣赏的细节
> `fetch-depth: 0  # Need full history for git log in gather_links.py` —— **这正是他很容易漏掉的一点**（git log 需要完整历史）。

**Claude 的自述摘要**：① 创建 `.github/workflows/pages.yml`（push 到 main 触发、签出完整历史、装 Python 3.12、依次跑两个脚本、构建并部署）；② 创建 `.gitignore` 防止生成文件被提交。

**会话 2 成本：**

```
> /cost
  ⎿  Total cost: $0.1788
     Total duration (API): 44.6s
     Total duration (wall): 10m 18.6s
```

> [!note] 作者自述「17 美分、45 秒」——**10 分钟的墙钟时间是因为他自己走神了**。

### 10.3 人工介入：两次 deploy 之谜

1. 代码看起来不会造成不可逆破坏，作者 push 上去试 —— **它成功了**，colophon 上线。
2. **但有个坑**：他在 GitHub Actions 界面看到**不寻常之处**——他预期只有一个 "Test" job，**为什么会出现两个独立的 deploy？**
3. 他的猜测：**之前的默认 Jekyll 部署仍在运行**，与新部署同时跑；**纯粹靠时间运气**，新脚本完成得更晚、覆盖了原结果。
4. **是时候抛开 LLM 去读文档了！**
   - 找到 *Using custom workflows with GitHub Pages* 页面，**没告诉他需要的东西**；
   - 又一个直觉：去仓库的 **GitHub Pages 设置界面**，发现一个选项——他的仓库设为 **"Deploy from a branch"**，他把它**切换成 "GitHub Actions"**。
5. 手动改 README 加链接触发又一次构建 —— 这次**只跑了两个 job**，结果正确部署。
6. 后续：他又发现一个 bug（**部分链接的 `href=` 里误含了 `<br>` 标签**），用**另一次 11 美分的 Claude Code 会话**修掉。再之后他进一步改进 colophon，加入了 **AI 生成的工具描述**。

> [!info] 本节核心结论（值得记住的图景）
> LLM 把项目做到 90%，最后 10% 的**环境/平台配置真相**要靠**人的经验 + 读设置界面**补齐；而且**两次并发 deploy 能"碰巧成功"是运气，不是正确性**。

---

## 11. Be ready for the human to take over（随时准备人工接管）

> [!note] 核心结论
> **LLM 无法替代人类的直觉与经验。** 作者在 **GitHub Actions** 上花过足够时间，**知道该去哪里找问题**；这个案例里，**他自己接手把项目收尾比继续靠 prompt 更快**。
> 作者说他在这个例子上"很幸运"，因为它恰好演示了他的最后一条建议：**预期你终将需要接管**。

---

## 12. The biggest advantage is speed of development（最大优势是开发速度）

| 度量 | 值 |
|---|---|
| colophon 页面从构想到上线 | **不到半小时（just under half an hour）** |

> [!note] 关键洞察（背下来）
> 作者关心 LLM 带来的生产力提升，**不是因为「把工作做得更快」，而是因为能发布那些本来根本不值得花时间做的项目**——「我几乎可以肯定，没有 LLM 协助它会花掉我显著更长的时间，长到我可能根本就不会去建它」。
> 他在 **2023 年 3 月**写过 *AI-enhanced development makes me more ambitious with my projects*；**两年后这种效应毫无消退迹象**。

**学习加速的正循环**：LLM 让他**更快执行想法** ⇒ 能实现**更多想法** ⇒ 学到**更多东西**。当天的例子就是**如何用 Actions 自定义 GitHub Pages 构建**——他确定以后还会再用。

---

## 13. LLMs amplify existing expertise（LLM 放大既有专业能力）

> [!warning] 反直觉但极重要
> **换别人能用同样方式完成这个项目吗？大概不能。** 作者的提示过程依赖 **25+ 年专业编码经验**，包括他此前对 GitHub Actions、GitHub Pages、GitHub 本身以及所用 LLM 工具的探索。
> **而且他事先就知道这条路走得通**：他与这些工具相处足够久，**确信**「用 Git 历史里的信息拼一个新 HTML 页面」完全在一个好 LLM 的能力范围内。

- 正因为没有特别新颖的东西，他才能**口述设计、边跑边测、偶尔推它修个 bug**。
- **反例**：如果他要去写 **Linux kernel driver**（一个他几乎一无所知的领域），他的**整个流程会完全不同**。

---

## 14. Bonus: answering questions about codebases（附加：回答代码库问题）

> [!abstract] 给不喜欢「让 LLM 写代码」的人的替代用法
> 好的 LLM **极擅长回答关于代码的问题**。而且**风险极低（very low stakes）**：最坏情况是它说错，你多花一点点时间搞清楚——**相比自己翻几千行代码，仍然很可能省时间**。

**技法**：把代码**倒进一个长上下文模型**，然后开始提问。作者当时的首选是 **`gemini-2.0-pro-exp-02-05`**（Google Gemini 2.0 Pro 的预览版，**当时可通过其 API 免费使用**）。

**实例：搞清楚 `monolith`（Rust 写的 CLI 工具，下载网页及其依赖资源 CSS/图片等，打包成单个归档文件）如何工作：**

```bash
cd /tmp
git clone https://github.com/Y2Z/monolith
cd monolith
files-to-prompt . -c | llm -m gemini-2.0-pro-exp-02-05 \
  -s 'architectural overview as markdown'
```

| 环节 | 工具 |
|---|---|
| 把仓库所有文件内容聚成单一流 | **`files-to-prompt`**（作者自己的工具，去年由 Claude 3 Opus 为他构建） |
| 管道送入并指定模型 | **`llm`** CLI + **`llm-gemini`** 插件 |
| 系统提示 | `architectural overview as markdown` |

**结果**：得到一份详细描述该工具如何工作的文档——**哪些源文件做什么**，以及**关键地**，它用了哪些 Rust crate：**`reqwest`、`html5ever`、`markup5ever_rcdom`、`cssparser`**；并得知它**完全不执行 JavaScript**——一个**重要限制**。

> [!note] 使用频率与价值
> 作者**每周用好几次**这个技巧，这是**开始深入一个新代码库的极佳方式**——而且**替代方案往往不是"花更多时间"，而是"好奇心根本得不到满足"**。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. 作者对 LLM 的本质判断是什么（fancy autocomplete / 预测 token 序列）？为什么这反而适合写代码？
> 2. 「过度自信的结对编程助手」这个心智模型里，"过度自信"为什么重要？
> 3. 为什么不能把「人类幻觉一个库」与「机器幻觉一个库」同等看待？遇到模型做不到的事该怎么做？
> 4. 训练截止日期对 OpenAI 模型通常是什么？对选库的实践影响是什么？boring technology 原则怎么说？
> 5. 用超出训练数据的库时，需要额外做什么？
> 6. 上下文到底包含什么？开新对话意味着什么？一段对话失效时的标准解法是什么？
> 7. 三种上下文扩展机制（Claude Projects / Cursor·Copilot / 网页界面）各是什么？作者为什么偏好网页界面？
> 8. 「利用之前的回复也是上下文」的两个具体做法是什么？
> 9. 作者最爱的提示技巧是什么？举出实际例子（Tesseract.js + PDF.js）。
> 10. 两个研究阶段的 prompt 模板分别是什么？为什么作者不介意模型推荐老库？
> 11. 生产代码阶段，作者把 LLM 当作什么角色？`download_db` 那个 prompt 里规定了哪四件事？
> 12. 自己写 vs Claude 写，时间对比是多少？签名里的 `1025` 有什么问题？
> 13. 为什么「打英文指令」可能比「打代码」快？LLM 比人勤快的三个表现是什么？
> 14. 唯一不能外包给机器的事情是什么？判断"可工作系统"的标准是什么？
> 15. 举出三个可以直接下达的重构指令示例。为什么"糟糕的初始结果"不是失败？
> 16. 三类沙箱工具（Code Interpreter / Artifacts / Canvas）的安全边界各是什么？Code Interpreter 为什么"完全安全"？
> 17. Aider 的 dogfooding 数据是多少？作者挑选核心工具的首要标准是什么？
> 18. Karpathy 对 vibe coding 的原话要点是什么？他建议的适用场是什么？
> 19. 作者 `simonw/tools` 仓库有多少 HTML+JS 应用、多少 Python 应用？更新速度如何？
> 20. colophon 项目会话 1 的 `/cost` 三项数值是多少？总耗时与花费如何表述？
> 21. 会话 1 的 7 个 prompt 分别解决什么问题？关键技巧（提供示例格式）在哪一步体现？
> 22. 作者为什么信任 Claude 猜出 GitHub commit URL？他只给了什么？
> 23. 会话 2 的 workflow 中，`fetch-depth: 0` 的作用与注释是什么？用了哪些 action 及其版本？
> 24. 会话 2 的 `/cost` 是多少？为什么墙钟 10 分钟但作者说"45 秒"？
> 25. 「为什么出现两次 deploy」的根因与最终解决办法是什么（设置项从什么改为什么）？
> 26. 后续又发现什么 bug？花了多少钱修？
> 27. 第 11 节的核心主张是什么？为什么"预期需要接管"不是失败主义？
> 28. 第 12 节关于"最大优势"的洞察是什么？为什么不是"做得更快"？
> 29. 为什么"换别人大概做不了这个项目"？Linux kernel driver 反例说明什么？
> 30. 用 LLM 读代码库的技法是什么？`monolith` 用了哪四个 crate、有什么重要限制？

## 相关笔记

- [[LLM]]
- **上下文**
- [[提示工程]]
- [[Claude Code]]
- **ChatGPT**
- **Cursor**
- **Aider**
- **GitHub Actions**
- **GitHub Pages**
- **vibe coding**
- **pytest**
- **asyncio**
- **httpx**
- **SQLite**
- [[幻觉]]
- **训练截止日期**
- **Gemini**
- [[Rust]]
