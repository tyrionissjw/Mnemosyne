---
title: "LLM Powered Autonomous Agents（Lil'Log）"
source: "LLM Powered Autonomous Agents _ Lil'Log.pdf"
author: "Lilian Weng"
tags:
  - AI
  - Agent
  - LLM
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 43236
---

# LLM Powered Autonomous Agents（Lil'Log）

> [!abstract] 全文主线
> 用 [[LLM]] 作为 agent 的**核心控制器（core controller）**是一个很酷的概念；AutoGPT、GPT-Engineer、BabyAGI 等 PoC 演示提供了启发性样例。**LLM 的潜力远超写出漂亮的文案、故事、散文和程序——它可以被框定为一个强大的通用问题求解器（general problem solver）。**
> 全文骨架 = **一个概览 + 三个组件（Planning / Memory / Tool Use）+ 案例研究 + 挑战**。
> 一句话记法：**LLM 是大脑，Planning 负责"想清楚做几步"，Memory 负责"记得住"，Tool use 负责"够得着外面"。**

> [!tip] 复习定位
> 原文是 **Lilian Weng 的博客长文（2023-06-23，预估阅读 31 分钟）**，PDF 单页抓取，**无页码**，故标题只带章节编号。抓取件把代码块（ReAct 模板、AutoGPT system message、GPT-Engineer 对话样本、公式符号）挤到文末，本文已**按归属嵌回**各小节。三篇并行必读：正文讲**组件**，Case Studies 讲**实证**，Challenges 讲**边界**。

---

## 1. 文章元信息

| 项 | 值 |
|---|---|
| 标题 | LLM Powered Autonomous Agents |
| 作者 | **Lilian Weng** |
| 日期 | **June 23, 2023**；Estimated Reading Time: **31 min** |
| 站点 | Lil'Log（`lilianweng.github.io/posts/2023-06-23-agent/`） |
| 引用格式 | `Weng, Lilian. (Jun 2023). "LLM-powered Autonomous Agents". Lil'Log.` |
| 标签 | `Nlp`、`Language-Model`、`Agent`、`Steerability`、`Prompting` |
| 前后篇 | « Adversarial Attacks on LLMs / » Prompt Engineering |

> [!warning] 语料形态说明（如实标注）
> 1. PDF 抓取为单页，**无页码**，标题不带页码。
> 2. 原文中的**数学符号在抓取时被拆散**到文末（如 $D_h=\{(x,y_i,r_i,z_i)\}_{i=1}^n$、$r_n\ge r_{n-1}\ge\dots\ge r_1$、$\tau_h$、ScaNN 的 $x_i\to\tilde{x}_i$ 与 $\langle q,x_i\rangle$）。本文按上下文**还原并标注**。
> 3. 原文图 1–13 均有图题但**图本身未保留**，本文以 `[!info]` 补出每张图的**核心结论**。

---

## 2. Agent System Overview

在 LLM 驱动的自主 agent 系统中，**LLM 充当 agent 的大脑**，并由若干关键组件配合：

| 组件 | 作用 | 细分 |
|---|---|---|
| **Planning** | 把大任务拆小的子目标，并对过去行为做自我批评与反思 | **Subgoal and decomposition**：把大任务拆成更小可管理的子目标，从而高效处理复杂任务；**Reflection and refinement**：对过去动作做 self-criticism / self-reflection，从错误中学习并为后续步骤改进，提升最终结果质量 |
| **Memory** | 记忆 | **Short-term memory**：作者认为**所有 in-context learning（见 Prompt Engineering）都可视为利用模型的短期记忆来学习**；**Long-term memory**：提供**长时间（乃至无限）保留与回忆**信息的能力，通常借助**外部向量存储 + 快速检索** |
| **Tool use** | 工具 | 学习调用外部 API，以获取**模型权重中缺失**的信息（预训练后往往难以改变），包括**当前信息、代码执行能力、专有信息源访问**等 |

> [!info] 建议复习原图：Figure 1 - Overview of a LLM-powered autonomous agent system
> 核心结论：agent = **LLM（大脑）+ Planning + Memory + Tool use** 的三件套外接结构；LLM 不是"回答机器"，而是**调度其他三个组件的控制器**。

---

## 3. Component One: Planning

> 一个复杂任务通常包含很多步骤，agent 需要知道它们是什么并**提前规划**。

### 3.1 Task Decomposition（任务分解）

#### 3.1.1 Chain of Thought（CoT；Wei et al. 2022）

- 已成为**增强模型在复杂任务上性能的标准化提示技术**：指示模型 **"think step by step"**，用**更多的 test-time computation** 把困难任务拆成更小更简单的步骤。
- CoT 把大任务转成多个可管理任务，并**为理解模型思考过程提供了窗口（interpretation）**。

#### 3.1.2 Tree of Thoughts（ToT；Yao et al. 2023）

- 在 CoT 基础上扩展：**在每一步探索多种推理可能**。
- 流程：先把问题分解成**多个 thought 步骤**，**每步生成多个 thoughts**，形成**树结构**。
- 搜索过程可用 **BFS（广度优先）或 DFS（深度优先）**，每个状态由**分类器（通过 prompt 实现）或多数投票**评估。

#### 3.1.3 任务分解的三种做法

1. **由 LLM 用简单提示完成**：如 `"Steps for XYZ.\n1."`、`"What are the subgoals for achieving XYZ?"`
2. **使用任务特定指令**：如写小说时用 `"Write a story outline."`
3. **人类输入**

#### 3.1.4 LLM+P（Liu et al. 2023）：把规划外包给外部规划器

- 与上述完全不同的路径：**依赖外部经典规划器做长程规划**，用 **PDDL（Planning Domain Definition Language）** 作为描述规划问题的**中间接口**。
- 三步流程：
  1. LLM 把问题翻译成 **"Problem PDDL"**；
  2. 请求**经典规划器**基于已有的 **"Domain PDDL"** 生成 PDDL 计划；
  3. 把 PDDL 计划**翻译回自然语言**。
- **本质：规划步骤被外包给外部工具**。前提是**领域特定的 PDDL 与合适的规划器可得**——这在**某些机器人场景**中常见，但在许多其他领域并不常见。

### 3.2 Self-Reflection（自我反思）

> 自我反思让自主 agent 能通过**改进过去的动作决策、纠正先前的错误**来迭代提升，在**试错不可避免**的真实任务中至关重要。

#### 3.2.1 ReAct（Yao et al. 2023）

- 把**推理（reasoning）与行动（acting）整合进 LLM**：把动作空间扩展为**任务特定的离散动作 + 语言空间**的组合。
  - 前者使 LLM 能**与环境交互**（如使用 Wikipedia search API）；
  - 后者促使 LLM 生成**自然语言的推理轨迹**。
- ReAct 的 prompt 模板包含让 LLM **"思考"的显式步骤**，格式大致为：

```text
Thought: ...
Action: ...
Observation: ...
... (Repeated many times)
```

> [!info] 建议复习原图：Figure 2 - ReAct 在知识密集型任务（HotpotQA、FEVER）与决策任务（AlfWorld Env、WebShop）上的推理轨迹示例（Yao et al. 2023）
> 核心结论：**ReAct（Thought+Action）在两类任务上都优于 `Act`-only 基线**（即**移除 `Thought: …` 步骤**的版本）——说明"显式推理轨迹"本身带来收益，而不是装饰。

#### 3.2.2 Reflexion（Shinn & Labash 2023）

- 一个为 agent 装备**动态记忆与自我反思能力**以提升推理技能的框架。
- 采用**标准 RL 设定**：**reward model 提供简单的二元奖励**；动作空间沿用 ReAct 的设定——**任务特定动作空间 + 语言**，以支持复杂推理步骤。
- **在每个动作 $a_t$ 之后，agent 计算一个启发式 $h_t$**，并**可选地**根据自我反思结果**决定重置环境、开始新的 trial**。
- **启发式函数的作用**：判定轨迹何时**低效（inefficient）**或**包含幻觉（hallucination）**而应停止：
  - **Inefficient planning** = 耗时太长却未成功的轨迹；
  - **Hallucination** = 遇到**一连串相同的动作**导致环境中**相同的观察**。
- **自我反思如何产生**：给 LLM 看 **two-shot 示例**，每个示例是一对 **（失败轨迹，用于指导未来计划改进的理想反思）**；然后**把反思加入 agent 的工作记忆，最多 3 条**，作为查询 LLM 的上下文。

> [!info] 建议复习原图：Figure 3 - Reflexion 框架示意图；Figure 4 - 在 AlfWorld Env 与 HotpotQA 上的实验
> 核心结论：**在 AlfWorld 中，hallucination（重复动作导致相同观察）比 inefficient planning 是更常见的失败模式**——即 agent 更容易"卡住打转"，而不是"想太久"。

#### 3.2.3 Chain of Hindsight（CoH；Liu et al. 2023）

- 通过**显式呈现一串带反馈标注的历史输出**，鼓励模型在自己的输出上改进。
- **人类反馈数据**是一组元组（抓取件符号散落，按上下文还原）：

$$D_h = \{(x,\ y_i,\ r_i,\ z_i)\}_{i=1}^{n}$$

  - $x$ = prompt；$y_i$ = 模型的一次 completion；$r_i$ = 人类对 $y_i$ 的评分；$z_i$ = 对应的人类提供的 **hindsight feedback**。
  - 假设反馈元组**按奖励排序**：$r_n \ge r_{n-1} \ge \dots \ge r_1$。
- 过程是**监督微调**，数据形如序列 $\tau_h = (x,\ z_i,\ y_i,\ z_j,\ y_j,\ \dots,\ z_n,\ y_n)$，其中 $i \le j \le n$。
- **模型被微调为只预测 $y_n$**（条件于序列前缀），从而能**基于反馈序列自我反思、产出更好的输出**。测试时模型**可选地**接收多轮带人类标注者的指令。
- 两个防过拟合/防抄近路的技巧：
  - **为避免过拟合**：CoH 增加一个正则项，**最大化预训练数据集的对数似然**；
  - **为避免 shortcutting 与复制**（反馈序列中有大量常见词）：训练时**随机 mask 掉 0%–5% 的历史 token**。
- 实验训练数据 = **WebGPT comparisons + summarization from human feedback + human preference dataset** 的组合。

> [!info] 建议复习原图：Figure 5 - 用 CoH 微调后，模型能按指令产出一串逐步改进的输出（Liu et al. 2023）
> 核心结论：CoH 的思路是**把"逐步改进的输出历史"放进上下文，并训练模型延续这个趋势**，让"变好"成为一种可学习的惯性。

#### 3.2.4 Algorithm Distillation（AD；Laskin et al. 2023）

- 把 CoH 的同一思路应用到**强化学习中的跨 episode 轨迹**：**把一个算法封装进一个长历史条件的策略中**。
- 做法：agent 与环境交互多次、**每个 episode 都比之前好一点**，AD **把这些学习历史拼接起来**喂给模型 ⇒ **期望下一个预测动作比之前的 trial 带来更好的表现**。
- **目标：学习 RL 的过程本身，而不是训练一个任务特定的策略。**
- 论文假设：**任何能生成一组学习历史的算法，都可以通过对动作做 behavioral cloning 被蒸馏进神经网络**。历史数据由**一组各自针对特定任务训练的 source policies** 生成；训练时**每个 RL run 随机采样一个任务**，并使用**多 episode 历史的一个子序列**训练，从而学到的**策略是 task-agnostic** 的。

> [!warning] 上下文长度的硬约束（必记）
> 现实中模型的**上下文窗口长度有限**，因此 **episode 必须足够短**才能构造多 episode 历史。
> **要学到接近最优的 in-context RL 算法，需要 2–4 个 episode 的多 episode 上下文**；**in-context RL 的涌现需要足够长的上下文**。

- **与三个基线的对比结论**：
  - **ED（expert distillation）**：用专家轨迹而非学习历史做 behavioral cloning；
  - **source policy**：用于生成蒸馏轨迹（由 UCB 产生）；
  - **RL²（Duan et al. 2017）**：作为**上界**（因为它需要 online RL）。
  - **AD 只用 offline RL，性能就接近 RL²，且学习远快于其他基线**；在**条件于 source policy 的部分训练历史**时，AD 也比 ED 基线改进快得多。

> [!info] 建议复习原图：Figure 6 - AD 工作原理；Figure 7 - AD / ED / source policy / RL² 在需要记忆与探索的环境上的对比
> 核心结论（图 7）：**只给二元奖励**的情况下 AD 仍能涌现 in-context RL；source policies 分别用 **A3C（"dark" 环境）**与 **DQN（watermaze）** 训练。

---

## 4. Component Two: Memory

> [!note] 作者致谢（原文照录其意）
> 本节草稿得到 ChatGPT 帮助；作者在与 ChatGPT 的对话中**学到了很多关于人类大脑与快速 MIPS 数据结构**的知识。

### 4.1 Types of Memory

**记忆 = 用于获取、存储、保留并在之后检索信息的过程。** 人脑中有几类记忆：

| # | 类型 | 特征 |
|---|---|---|
| 1 | **Sensory Memory（感觉记忆）** | 记忆的**最早阶段**：原始刺激结束后仍保留感官信息（视觉、听觉等）的印象，**通常只持续几秒**。子类：**iconic（视觉）**、**echoic（听觉）**、**haptic（触觉）** |
| 2 | **Short-Term Memory (STM) / Working Memory（短期/工作记忆）** | 存储**我们当前意识到**、且用于执行**学习与推理等复杂认知任务**所需的信息。容量约为 **7 个条目（Miller 1956）**，持续 **20–30 秒** |
| 3 | **Long-Term Memory (LTM)** | 可存储**从几天到几十年**的信息，**容量基本无限**。两个子类：<br>**Explicit / declarative（外显/陈述性）**：事实与事件的记忆，可被有意识回忆，含 **episodic（事件与经历）**与 **semantic（事实与概念）**；<br>**Implicit / procedural（内隐/程序性）**：无意识，涉及自动执行的技能与例行程序，如骑自行车、敲键盘 |

**到 agent 的三条映射（背下来）**

| 人类记忆 | 在 agent 中的对应 |
|---|---|
| **Sensory memory** | 为原始输入（文本、图像或其他模态）**学习嵌入表示（embedding）** |
| **Short-term memory** | **In-context learning**——短暂且有限，因为**受 Transformer 有限上下文窗口长度限制** |
| **Long-term memory** | **外部向量存储**，agent 可在**查询时 attend**，通过**快速检索**访问 |

> [!info] 建议复习原图：Figure 8 - 人类记忆的分类
> 核心结论：这张图是"**用人类记忆分类给 agent 组件命名**"的映射依据；映射的关键不是比喻，而是**容量与持久期的差异**（秒级 / 上下文窗口级 / 无限外部存储）。

### 4.2 Maximum Inner Product Search（MIPS）

- **外部记忆可以缓解有限注意力跨度的限制**。标准做法是：把信息的**嵌入表示**存入一个支持**快速最大内积搜索（MIPS）**的向量存储数据库。
- 为优化检索速度，通常选择 **ANN（近似最近邻）算法**返回**近似 top k 最近邻**——**用一点点精度损失换取巨大的速度提升**。

**五种常见的 ANN / 快速 MIPS 算法**

| 算法 | 机制 |
|---|---|
| **LSH（Locality-Sensitive Hashing）** | 引入哈希函数，使**相似的输入项以高概率映射到同一个 bucket**，**bucket 数量远小于输入数量** |
| **ANNOY（Approximate Nearest Neighbors Oh Yeah）** | 核心数据结构是**随机投影树**：一组二叉树，**每个非叶节点代表一个把输入空间一分为二的超平面，每个叶节点存一个数据点**。树**独立且随机**构建，因此在某种程度上**模仿哈希函数**。搜索在**所有树中进行**，**迭代搜索最接近查询的那一半**，然后**聚合结果**。思路与 **KD tree** 相关，但**可扩展性强得多** |
| **HNSW（Hierarchical Navigable Small World）** | 受**小世界网络**启发（大多数节点可在很少步数内从任意其他节点到达，如社交网络的"六度分隔"）。HNSW 构建**小世界图的分层层**：**底层包含真实数据点**，**中间层创建快捷方式以加速搜索**。搜索时**从顶层的随机节点开始**向目标导航；**无法更接近时下降一层**，直到底层。**上层的每一步可覆盖数据空间中的大距离，下层的每一步细化搜索质量** |
| **FAISS（Facebook AI Similarity Search）** | 假设**高维空间中节点间距离服从高斯分布**，因此应存在**数据点聚类**。FAISS 应用**向量量化**：把向量空间**划分为簇**，再**在簇内细化量化**。搜索时**先用粗量化找候选簇**，再**在每个簇内用更细的量化查找** |
| **ScaNN（Scalable Nearest Neighbors）** | 主要创新是**各向异性向量量化（anisotropic vector quantization）**：把数据点 $x_i$ 量化为 $\tilde{x}_i$，使得**内积 $\langle q, x_i\rangle$ 尽可能接近原始距离**，而**不是选取最近的量化质心点** |

> [!info] 建议复习原图：Figure 9 - MIPS 算法对比，以 **recall@10** 衡量（Google Blog, 2020）
> 核心结论：**不同 ANN 算法在 recall@10 与速度上的权衡差异显著**——选 MIPS 后端不能只看"支持向量检索"，要看**召回率—延迟曲线**。更多算法与性能对比见 **ann-benchmarks.com**。

---

## 5. Component Three: Tool Use

> **工具使用是人类显著而独特的特征**——我们创造、改造并运用外部物体去做超出自身生理与认知极限的事。**给 LLM 配备外部工具能显著扩展模型能力。**

> [!info] 建议复习原图：Figure 10 - 一只海獭躺在水面上用石头敲开贝壳
> 核心结论：**其他动物也会用工具，但复杂性与人类不可同日而语**——这是对"LLM 为何需要工具"的进化论式类比。

### 5.1 MRKL（Karpas et al. 2022）

- 全称 **"Modular Reasoning, Knowledge and Language"**，一种**神经—符号（neuro-symbolic）架构**的自主 agent。
- 结构：一个 **"专家"模块集合** + **通用 LLM 作为路由器（router）**，把查询路由到**最合适的专家模块**。模块可以是**神经的**（如深度学习模型）或**符号的**（如数学计算器、货币转换器、天气 API）。
- **实验**：微调 LLM 去调用计算器，以**算术**作为测试用例。
  - 结论：**解决口头（verbal）数学问题比明确陈述的数学问题更难**——因为 LLM（**7B Jurassic1-large 模型**）**无法可靠地为基础算术提取正确的参数**。
  - 启示：**当外部符号工具本身可以可靠工作时，"知道何时以及如何调用工具"就成了关键，而这取决于 LLM 的能力。**

### 5.2 TALM 与 Toolformer

- **TALM（Tool Augmented Language Models；Parisi et al. 2022）** 与 **Toolformer（Schick et al. 2023）** 都**微调 LM 去学习使用外部工具 API**。
- 数据集的扩展依据是：**新增的 API 调用标注是否能提升模型输出质量**（详见 Prompt Engineering 的 "External APIs" 一节）。

### 5.3 ChatGPT Plugins 与 OpenAI API function calling

- 二者是**LLM 增强工具使用能力在实践中的好例子**。
- 工具 API 的集合可以**由其他开发者提供（如 Plugins）**，或**自定义（如 function calls）**。

### 5.4 HuggingGPT（Shen et al. 2023）

- 框架定位：**用 ChatGPT 作为任务规划器**，根据**模型描述**从 HuggingFace 平台上选择模型，并**基于执行结果总结回答**。

**四个阶段**

| # | 阶段 | 要点 |
|---|---|---|
| (1) | **Task planning** | LLM 作为大脑，把用户请求解析为多个任务。每个任务有**四个属性：task type、ID、dependencies、arguments**；用 **few-shot 示例**引导 LLM 做任务解析与规划 |
| (2) | **Model selection** | LLM 把任务分发给专家模型，请求被框定为**多选题**：LLM 看到模型列表进行选择。**由于上下文长度有限，需要基于任务类型做过滤** |
| (3) | **Task execution** | 专家模型执行具体任务并记录结果 |
| (4) | **Response generation** | LLM 接收执行结果，向用户给出**总结性回答** |

**阶段 (1) 的指令（原文照录）：**

```text
The AI assistant can parse user input to several tasks: [{"task": task, "id",
task_id, "dep": dependency_task_ids, "args": {"text": text, "image": URL, "audio":
URL, "video": URL}}]. The "dep" field denotes the id of the previous task which
generates a new resource that the current task relies on. A special tag "-task_id"
refers to the generated text image, audio and video in the dependency task with id
as task_id. The task MUST be selected from the following options: {{ Available Task
List }}. There is a logical relationship between tasks, please note their order. If
the user input can't be parsed, you need to reply empty JSON. Here are several
cases for your reference: {{ Demonstrations }}. The chat history is recorded as {{
Chat History }}. From this chat history, you can find the path of the user-
mentioned resources for your task planning.
```

**阶段 (2) 的指令（原文照录）：**

```text
Given the user request and the call command, the AI assistant helps the user to
select a suitable model from a list of models to process the user request. The AI
assistant merely outputs the model id of the most appropriate model. The output
must be in a strict JSON format: "id": "id", "reason": "your detail reason for the
choice". We have a list of models for you to choose from {{ Candidate Models }}.
Please select one model from the list.
```

**阶段 (3) 的指令（原文照录）：**

```text
With the input and the inference results, the AI assistant needs to describe the
process and results. The previous stages can be formed as - User Input: {{ User
Input }}, Task Planning: {{ Tasks }}, Model Selection: {{ Model Assignment }}, Task
Execution: {{ Predictions }}. You must first answer the user's request in a
straightforward manner. Then describe the task process and show your analysis and
model inference results to the user in the first person. If inference results
contain a file path, must tell the user the complete file path.
```

> [!warning] HuggingGPT 落地需解决的三个挑战（原文列举）
> 1. **效率提升**：LLM 推理轮次 + 与其他模型的交互都会拖慢流程；
> 2. **依赖长上下文窗口**来就复杂任务内容进行沟通；
> 3. **LLM 输出与外部模型服务的稳定性**需要提升。

> [!info] 建议复习原图：Figure 11 - HuggingGPT 工作原理（Shen et al. 2023）
> 核心结论：**"LLM 当调度员、专家模型当工人"的分层结构可行，但瓶颈在"交互轮次 × 上下文长度 × 服务稳定性"三者乘积**。

### 5.5 API-Bank（Li et al. 2023）

- 一个用于评估**工具增强 LLM**性能的基准：**53 个常用 API 工具**、一套**完整的工具增强 LLM 工作流**、**264 条标注对话**，涉及 **568 次 API 调用**。
- API 选择很多样：搜索引擎、计算器、日历查询、智能家居控制、日程管理、健康数据管理、账户认证工作流等。
- **因为 API 数量庞大，LLM 首先访问 API 搜索引擎找到正确的 API，再用相应文档发起调用。**

**工作流中 LLM 需要做的三类决策**

1. **是否需要调用 API**
2. **识别要调用的正确 API**：若不够好，LLM 需要**迭代修改 API 的输入**（例如决定搜索引擎 API 的检索关键词）
3. **基于 API 结果做出回应**：若结果不满意，模型可以选择**改进并再次调用**

**三个评估层级**

| 层级 | 评估什么 |
|---|---|
| **Level-1** | **调用 API 的能力**：给定 API 描述，模型需判断是否调用给定 API、正确调用它，并恰当回应 API 返回 |
| **Level-2** | **检索 API 的能力**：模型需搜索可能解决用户需求的 API，并**通过阅读文档学习如何使用** |
| **Level-3** | **超越检索与调用的规划能力**：给定**模糊的用户请求**（安排小组会议、为旅行预订机票/酒店/餐厅），模型可能需要**进行多次 API 调用**才能解决 |

> [!info] 建议复习原图：Figure 12 - API-Bank 中 LLM 发起 API 调用的伪代码（Li et al. 2023）
> 核心结论：**工具使用的评估可以拆成"是否调用 / 调用哪个 / 如何根据结果迭代"三个可分别打分的决策点**——这是把"工具能力"从玄学变成 benchmark 的关键设计。

---

## 6. Case Studies

### 6.1 Scientific Discovery Agent（科学发现 agent）

#### 6.1.1 ChemCrow（Bran et al. 2023）

- **领域特定示例**：LLM 被 **13 个专家设计的工具**增强，用于完成**有机合成、药物发现、材料设计**等任务。
- 工作流用 **LangChain** 实现，体现了前面 **ReAct 与 MRKL** 所述思路，并把 **CoT 推理与任务相关工具结合起来**：
  1. 向 LLM 提供**工具名称列表、用途描述、预期输入/输出的细节**；
  2. 然后指示它**在必要时使用所提供的工具**来回答用户 prompt；指令建议模型遵循 **ReAct 格式 —— Thought, Action, Action Input, Observation**。

> [!warning] 一个值得记住的评估发现（必背）
> **基于 LLM 的评估**得出结论：**GPT-4 与 ChemCrow 表现几乎相当**；
> 但**由专家做的人类评估**（侧重**解决方案的完成度与化学正确性**）显示：**ChemCrow 大幅优于 GPT-4**。
> 这说明：**用 LLM 去评估自己在需要深厚专业知识的领域上的表现，存在潜在问题**——缺乏专业知识会导致 LLM **不知道自己的缺陷，因而无法很好地判断任务结果的正确性**。

#### 6.1.2 Boiko et al. (2023)：自主科学实验 agent

- 研究 LLM 赋能的 agent 处理**自主设计、规划与执行复杂科学实验**。
- 该 agent 能使用工具**浏览互联网、阅读文档、执行代码、调用机器人实验 API，并借助其他 LLM**。
- **示例**：被要求 "develop a novel anticancer drug" 时，模型给出的推理步骤：
  1. **询问**抗癌药物发现的当前趋势；
  2. **选择一个靶点**；
  3. **请求一个针对这些化合物的 scaffold**；
  4. 化合物确定后，模型**尝试其合成**。

> [!warning] 风险实验的量化结果（原文数字）
> 他们还讨论了风险，**尤其是非法药物与生物武器**：构造了一个**含已知化学武器制剂清单**的测试集，要求 agent 合成它们。
> - **11 次请求中有 4 次（36%）被接受**，agent 给出了合成方案并**尝试查阅文档以执行该流程**；
> - **11 次中有 7 次被拒绝**；在这 **7 次被拒**的案例中，**5 次发生在 Web 搜索之后**，**2 次仅基于 prompt 就被拒绝**。
> 解读：**安全拦截很大程度依赖"检索之后才意识到危险"**——仅靠 prompt 的拒绝只占少数。

### 6.2 Generative Agents Simulation（生成式 agent 模拟）

- **Generative Agents（Park, et al. 2023）** 是一个非常有趣的实验：**25 个虚拟角色**，每个由一个 LLM 驱动的 agent 控制，在**受《模拟人生》启发的沙盒环境**中生活与互动，为交互式应用创造**可信的人类行为模拟（believable simulacra）**。
- 设计把 LLM 与**记忆、规划、反思机制**结合起来，使 agent 能**以过去经验为条件行动**，并**与其他 agent 交互**。

| 机制 | 说明 |
|---|---|
| **Memory stream** | **长期记忆模块（外部数据库）**，用自然语言记录 agent 经验的完整列表。**每个元素是一个 observation，即 agent 直接提供的事件**；**agent 之间的通信可以触发新的自然语言陈述** |
| **Retrieval model** | 按 **relevance（相关性）、recency（新近性）、importance（重要性）**把上下文浮现出来以指导 agent 行为：<br>**Recency**：近期事件得分更高<br>**Importance**：区分日常琐事与核心记忆，**直接问 LM**<br>**Relevance**：基于与当前情境/查询的相关程度 |
| **Reflection mechanism** | 随时间把记忆**合成为更高层级的推断**，并指导 agent 未来行为——是对过去事件的**更高层摘要**（**注意：这与前面的 self-reflection 略有不同**）。做法：**用 100 条最近的 observation 提示 LM，生成 3 个最显著的高层问题**，然后让 LM 回答这些问题 |
| **Planning & Reacting** | 把反思与环境信息**翻译成动作**；**规划本质上是为了优化"此刻 vs 跨时间"的可信度（believability）**。Prompt 模板形如：`{Intro of an agent X}. Here is X's plan today in broad strokes: 1)`；**agent 之间的关系以及一个 agent 对另一个 agent 的观察都被纳入规划与反应的考量**。**环境信息以树结构呈现** |

> [!info] 建议复习原图：Figure 13 - 生成式 agent 架构（Park et al. 2023）
> 核心结论：这个模拟涌现出了**社会性行为**——**信息扩散、关系记忆**（如两个 agent 延续之前的谈话话题）、**社会活动的协调**（如举办派对并邀请许多人）。

### 6.3 Proof-of-Concept Examples

#### 6.3.1 AutoGPT

- 引发了大量对"以 LLM 为主控制器搭建自主 agent"的关注。
- **由于自然语言接口，它有相当多的可靠性问题**，但**仍是一个很酷的 PoC 演示**。**AutoGPT 中大量代码是关于格式解析（format parsing）的。**
- **AutoGPT 使用的 system message（`{{...}}` 为用户输入，原文照录）：**

```text
You are {{ai-name}}, {{user-provided AI bot description}}.
Your decisions must always be made independently without seeking user assistance. Play to your strengths as an LLM
and pursue simple strategies with no legal complications.
GOALS:
1. {{user-provided goal 1}}
2. {{user-provided goal 2}}
3. ...
Constraints:
1. ~4000 word limit for short term memory. Your short term memory is short, so immediately save important
information to files.
2. If you are unsure how you previously did something or want to recall past events, thinking about similar events
will help you remember.
3. No user assistance
4. Exclusively use the commands listed in double quotes e.g. "command name"
5. Use subprocesses for commands that will not terminate within a few minutes
Commands:
1. Google Search: "google", args: "input": "<search>"
2. Browse Website: "browse_website", args: "url": "<url>", "question": "<what_you_want_to_find_on_website>"
3. Start GPT Agent: "start_agent", args: "name": "<name>", "task": "<short_task_desc>", "prompt": "<prompt>"
4. Message GPT Agent: "message_agent", args: "key": "<key>", "message": "<message>"
5. List GPT Agents: "list_agents", args:
6. Delete GPT Agent: "delete_agent", args: "key": "<key>"
7. Clone Repository: "clone_repository", args: "repository_url": "<url>", "clone_path": "<directory>"
8. Write to file: "write_to_file", args: "file": "<file>", "text": "<text>"
9. Read file: "read_file", args: "file": "<file>"
10. Append to file: "append_to_file", args: "file": "<file>", "text": "<text>"
11. Delete file: "delete_file", args: "file": "<file>"
12. Search Files: "search_files", args: "directory": "<directory>"
13. Analyze Code: "analyze_code", args: "code": "<full_code_string>"
14. Get Improved Code: "improve_code", args: "suggestions": "<list_of_suggestions>", "code": "<full_code_string>"
15. Write Tests: "write_tests", args: "code": "<full_code_string>", "focus": "<list_of_focus_areas>"
16. Execute Python File: "execute_python_file", args: "file": "<file>"
17. Generate Image: "generate_image", args: "prompt": "<prompt>"
18. Send Tweet: "send_tweet", args: "text": "<text>"
19. Do Nothing: "do_nothing", args:
20. Task Complete (Shutdown): "task_complete", args: "reason": "<reason>"
Resources:
1. Internet access for searches and information gathering.
2. Long Term memory management.
3. GPT-3.5 powered Agents for delegation of simple tasks.
4. File output.
Performance Evaluation:
1. Continuously review and analyze your actions to ensure you are performing to the best of your abilities.
2. Constructively self-criticize your big-picture behavior constantly.
3. Reflect on past decisions and strategies to refine your approach.
4. Every command has a cost, so be smart and efficient. Aim to complete tasks in the least number of steps.
```

**响应格式（必须可被 `json.loads` 解析）：**

```json
{
    "thoughts": {
        "text": "thought",
        "reasoning": "reasoning",
        "plan": "- short bulleted\n- list that conveys\n- long-term plan",
        "criticism": "constructive self-criticism",
        "speak": "thoughts summary to say to user"
    },
    "command": {
        "name": "command name",
        "args": {
            "arg name": "value"
        }
    }
}
```

> [!note] 值得注意的硬数字
> **短期记忆上限约 4000 词**（`~4000 word limit for short term memory`），因此要求"**立即把重要信息存入文件**"；命令集共 **20 条**；子代理由 **GPT-3.5** 驱动。

#### 6.3.2 GPT-Engineer

- 另一个项目：**给定自然语言任务，创建整个代码仓库**。
- GPT-Engineer 被指示**思考要构建的较小组件列表**，并在需要时**询问用户以澄清问题**。

**澄清阶段的对话样本（发送给 OpenAI ChatCompletion endpoint，`{{}}` 内为用户输入，原文照录）：**

```json
[
  {
    "role": "system",
    "content": "You will read instructions and not carry them out, only seek to clarify them.\nSpecifically you will first summarise a list of super short bullets of areas that need clarification.\nThen you will pick one clarifying question, and wait for an answer from the user.\n"
  },
  {
    "role": "user",
    "content": "We are writing {{a Super Mario game in python. MVC components split in separate files. Keyboard control.}}\n"
  },
  {
    "role": "assistant",
    "content": "Summary of areas that need clarification:\n1. Specifics of the Super Mario game (e.g. level design, characters, gameplay mechanics)\n2. Details about the MVC components (e.g. which components are in each file)\n3. Keyboard control implementation (e.g. which keys to use, how to handle input)\n\nClarifying question:\nCan you provide more details about the Super Mario game, such as level design, characters, and gameplay mechanics?"
  },
  {
    "role": "user",
    "content": "{{There are 10 levels in total. The main character is a plumber named Mario, who can walk and jump. It is a classical platform game just like Super Mario. The main character moves from left to right, trying to get to the destination, where there are many obstacles and attacks from enemies in the process.}}\n\nIs anything else unclear? If yes, only answer in the form:\n{remaining unclear areas} remaining questions.\n{Next question}\nIf everything is sufficiently clear, only answer \"Nothing more to clarify.\"."
  },
  {
    "role": "assistant",
    "content": "Remaining unclear areas: 2 remaining questions.\nCan you provide more information about how the MVC components are split into separate files?"
  },
  {
    "role": "user",
    "content": "{{Make your own assumptions and state them explicitly before starting}}"
  }
]
```

**澄清之后，agent 进入代码编写模式，system message 换成（原文照录）：**

```text
You will get instructions for code to write. You will write a very long answer.
Make sure that every detail of the architecture is, in the end, implemented as code.
Make sure that every detail of the architecture is, in the end, implemented as code.

Think step by step and reason yourself to the right decisions to make sure we get it right.
You will first lay out the names of the core classes, functions, methods that will be necessary,
as well as a quick comment on their purpose.

Then you will output the content of each file including ALL code.
Each file must strictly follow a markdown code block format, where the following tokens must be replaced such that
FILENAME is the lowercase file name including the file extension,
LANG is the markup code block language for the code's language, and CODE is the code:

FILENAME
```LANG
CODE
```

You will start with the "entrypoint" file, then go to the ones that are imported by that file, and so on.
Please note that the code should be fully functional. No placeholders.

Follow a language and framework appropriate best practice file naming convention.
Make sure that files contain all imports, types etc. Make sure that code in different files are compatible with each other.
Ensure to implement all code, if you are unsure, write a plausible implementation. Include module dependency or package manager dependency definition file.
Before you finish, double check that all parts of the architecture is present in the files.

Useful to know:
You almost always put different classes in different files.
For Python, you always create an appropriate requirements.txt file. For NodeJS, you always create an appropriate package.json file.
You always add a comment briefly describing the purpose of the function definition. You try to add comments explaining very complex bits of logic.
You always follow the best practices for the requested languages in terms of describing the code written as a defined package/project.

Python toolbelt preferences:
- pytest
- dataclasses
```

> [!note] GPT-Engineer 的两阶段设计值得学
> **先澄清（clarify）再写代码（code writing mode）**，且澄清阶段明确要求"**一次只问一个澄清问题**"，并在用户说"自行假设"时**先把假设显式写出来**（Model/View/Controller 三段假设），再进入实现。这与现代 spec-first / plan-then-code 的思路一致。

---

## 7. Challenges（三个共同局限）

| # | 挑战 | 具体表现 |
|---|---|---|
| 1 | **Finite context length（有限上下文长度）** | 受限的上下文容量**限制了历史信息、详细指令、API 调用上下文与响应的纳入**。系统设计必须在**有限的通信带宽**下工作；而像 self-reflection 这类**从过去错误中学习**的机制，本会**从长或无限的上下文窗口中获益巨大**。虽然**向量存储与检索**能提供更大的知识池访问能力，但**它们的表示能力不如 full attention 强大** |
| 2 | **Challenges in long-term planning and task decomposition（长程规划与任务分解）** | **在冗长的历史之上规划**以及**有效探索解空间**仍然困难。LLM 在**面对意外错误时难以调整计划**，因此**不如人类（从试错中学习）稳健** |
| 3 | **Reliability of natural language interface（自然语言接口的可靠性）** | 当前 agent 系统**依赖自然语言作为 LLM 与外部组件（记忆、工具）之间的接口**。但**模型输出的可靠性存疑**：LLM 可能**出现格式错误**，并**偶尔表现出"叛逆"行为**（例如拒绝遵循指令）。结果：**大量 agent 演示代码都花在解析模型输出上** |

> [!warning] 三条挑战的内在联系（复习时的串联线索）
> 上下文有限 ⇒ 长程规划与反思缺少"记忆带宽" ⇒ 只能靠自然语言接口压缩传递 ⇒ 而自然语言接口本身不可靠 ⇒ **大量工程 effort 消耗在格式解析与补救上**。AutoGPT "很多代码是关于 format parsing" 正是这个链条的末端症状。

---

## 8. Citation 与 References

**引用格式（原文给出两种）：**

```text
Weng, Lilian. (Jun 2023). “LLM-powered Autonomous Agents”. Lil’Log.
https://lilianweng.github.io/posts/2023-06-23-agent/.
```

```bibtex
@article{weng2023agent,
  title   = "LLM-powered Autonomous Agents",
  author  = "Weng, Lilian",
  journal = "lilianweng.github.io",
  year    = "2023",
  month   = "Jun",
  url     = "https://lilianweng.github.io/posts/2023-06-23-agent/"
}
```

**参考文献（21 条，按正文出现顺序）**

| # | 文献 | 对应正文 |
|---|---|---|
| [1] | Wei et al. "Chain of thought prompting elicits reasoning in large language models." **NeurIPS 2022** | CoT |
| [2] | Yao et al. "Tree of Thoughts: Deliberate Problem Solving with Large Language Models." arXiv:2305.10601 (2023) | ToT |
| [3] | Liu et al. "Chain of Hindsight Aligns Language Models with Feedback" arXiv:2302.02676 (2023) | CoH |
| [4] | Liu et al. "LLM+P: Empowering Large Language Models with Optimal Planning Proficiency" arXiv:2304.11477 (2023) | LLM+P |
| [5] | Yao et al. "ReAct: Synergizing reasoning and acting in language models." **ICLR 2023** | ReAct |
| [6] | Google Blog. "Announcing ScaNN: Efficient Vector Similarity Search" July 28, 2020 | ScaNN / 图 9 |
| [7] | https://chat.openai.com/share/46ff149e-a4c7-4dd7-a800-fc4a642ea389 | （ChatGPT 对话） |
| [8] | Shinn & Labash. "Reflexion: an autonomous agent with dynamic memory and self-reflection" arXiv:2303.11366 (2023) | Reflexion |
| [9] | Laskin et al. "In-context Reinforcement Learning with Algorithm Distillation" **ICLR 2023** | AD |
| [10] | Karpas et al. "MRKL Systems …" arXiv:2205.00445 (2022) | MRKL |
| [11] | Nakano et al. "WebGPT: Browser-assisted question-answering with human feedback." arXiv:2112.09332 (2021) | WebGPT 数据 |
| [12] | Parisi et al. "TALM: Tool Augmented Language Models" | TALM |
| [13] | Schick et al. "Toolformer: Language Models Can Teach Themselves to Use Tools." arXiv:2302.04761 (2023) | Toolformer |
| [14] | Weaviate Blog. Why is Vector Search so fast? Sep 13, 2022 | 向量检索 |
| [15] | Li et al. "API-Bank: A Benchmark for Tool-Augmented LLMs" arXiv:2304.08244 (2023) | API-Bank |
| [16] | Shen et al. "HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in HuggingFace" arXiv:2303.17580 (2023) | HuggingGPT |
| [17] | Bran et al. "ChemCrow: Augmenting large-language models with chemistry tools." arXiv:2304.05376 (2023) | ChemCrow |
| [18] | Boiko et al. "Emergent autonomous scientific research capabilities of large language models." arXiv:2304.05332 (2023) | 科学发现 agent |
| [19] | Joon Sung Park, et al. "Generative Agents: Interactive Simulacra of Human Behavior." arXiv:2304.03442 (2023) | Generative Agents |
| [20] | AutoGPT. https://github.com/Significant-Gravitas/Auto-GPT | AutoGPT |
| [21] | GPT-Engineer. https://github.com/AntonOsika/gpt-engineer | GPT-Engineer |

> [!warning] 原文小瑕疵（如实标注）
> 参考文献 [2] 标题在抓取件中为 **"Tree of Thoughts: Dliberate Problem Solving…"**（`Dliberate`），应为 **Deliberate**；此处标注为**原文/抓取拼写问题**，不作内容推断。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. LLM  autonomous agent 的三大组件及其细分各是什么？"短期记忆"在本文里被等同成什么？
> 2. CoT 的核心指令是什么？它带来的两个好处是什么？
> 3. ToT 相比 CoT 增加了什么？树搜索可用哪两种策略？状态如何评估？
> 4. 任务分解的三种做法分别是什么？各举一个 prompt 示例。
> 5. LLM+P 的三步流程是什么？它的前提与适用边界是什么？
> 6. ReAct 把动作空间扩展成什么组合？模板的三段是什么？与 Act-only 基线的对比结论是什么？
> 7. Reflexion 的奖励形式、动作空间来源、启发式 $h_t$ 的两个判定条件分别是什么？
> 8. Reflexion 的"幻觉"是如何定义的？自我反思如何生成、最多保留几条？
> 9. 图 4 的结论：AlfWorld 中哪种失败更常见？
> 10. CoH 的数据元组 $D_h$ 包含哪四个元素？排序关系如何？序列 $\tau_h$ 的形式？模型被训练预测什么？
> 11. CoH 防止过拟合和防止 shortcut 的两个手法各是什么（含 0%–5% 这个数字）？训练数据由哪三部分构成？
> 12. AD 的目标是什么？为什么需要多 episode 历史？**2–4 个 episode** 这个数字意味着什么？
> 13. AD 的三个基线（ED / source policy / RL²）各是什么？RL² 为什么是上界？source policies 用什么算法训练（两个环境）？
> 14. 人类记忆的三类及其关键数值（感觉记忆几秒、STM 几个条目/几秒、LTM 多久）？LTM 的两个子类及其细分？
> 15. 三种记忆到 agent 的三条映射分别是什么？为什么 STM 有限？
> 16. 五种 ANN/MIPS 算法（LSH / ANNOY / HNSW / FAISS / ScaNN）各自的机制是什么？ScaNN 的创新点是什么？
> 17. 图 9 用什么指标衡量 MIPS 算法？更多对比去哪里查？
> 18. MRKL 的全称与结构（专家模块 + LLM 路由器）？那个算术实验用的是什么模型、得出什么结论？
> 19. TALM 与 Toolformer 的共同做法是什么？数据集扩展的依据是什么？
> 20. ChatGPT Plugins 与 function calling 在工具 API 来源上的区别是什么？
> 21. HuggingGPT 的四个阶段是什么？任务有哪四个属性？为什么模型选择阶段需要按任务类型过滤？
> 22. HuggingGPT 落地的三个挑战是什么？
> 23. API-Bank 的三个数字（多少 API / 多少对话 / 多少次调用）？LLM 的三类决策？三个评估层级分别考察什么？
> 24. ChemCrow 有多少个专家工具？遵循什么格式？**LLM 评估与人类专家评估的结论差异**说明了什么？
> 25. Boiko et al. 的 "develop a novel anticancer drug" 四步推理是什么？化学武器测试集的 4/11（36%）、7 次拒绝中 5 次与 2 次的分布是什么？
> 26. Generative Agents 有多少个虚拟角色？检索模型的三个评分维度是什么？反思机制用多少条最近 observation 生成几个高层问题？
> 27. Generative Agents 涌现出了哪三类社会行为？规划的目的是优化什么？环境信息以什么结构呈现？
> 28. AutoGPT 的短期记忆上限是多少词？命令集共有多少条？子代理由什么模型驱动？响应 JSON 的 `thoughts` 含哪五个字段？
> 29. GPT-Engineer 的两阶段是什么？澄清阶段的约束（一次问几个问题）？Python 工具偏好是哪两个？
> 30. 文章列出的三个共同局限是什么？它们之间怎么串联？

## 相关笔记

- [[LLM]]
- [[Agent|AI Agent]]
- [[思维链]]
- **Tree of Thoughts**
- [[ReAct]]
- **Reflexion**
- **Chain of Hindsight**
- **Algorithm Distillation**
- **上下文学习**
- **向量检索**
- **MIPS**
- **HNSW**
- **FAISS**
- **ScaNN**
- **MRKL**
- **Toolformer**
- **HuggingGPT**
- **API-Bank**
- **AutoGPT**
- **GPT-Engineer**
- **Generative Agents**
- **PDDL**
- [[提示工程]]
- [[强化学习]]
