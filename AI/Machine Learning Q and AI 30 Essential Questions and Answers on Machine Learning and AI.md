---
title: "Machine Learning Q and AI: 30 Essential Questions and Answers on Machine Learning and AI"
source: "62504b9e638dbbe5.txt"
author: "Sebastian Raschka"
tags:
  - 机器学习
  - 深度学习
  - AI
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 200
status: 精读完成
rating: 核心必复习
source_chars: 389000
---

# Machine Learning Q and AI: 30 Essential Questions and Answers on Machine Learning and AI

> [!abstract] 全书主线
> Sebastian Raschka 以 30 个独立的「问题—解答」形式，串起从神经网络基础、计算机视觉、NLP 到生产部署与模型评估的核心进阶主题。本书定位在「入门之后」，重点不是推导公式，而是**讲清每个概念「为什么这样、什么时候用、和别的方法差在哪」**。每章自包含、可跳读，但建议从 Part I 的 embedding 起顺序阅读——后续章节（自监督、少样本、Transformer）都以它为基础。

## 目录概览

**Part I 神经网络与深度学习**
- [[#Chapter 1 - Q1 Embeddings, Latent Space, and Representations（p36）]]
- [[#Chapter 2 - Q2 Self-Supervised Learning（p41）]]
- [[#Chapter 3 - Q3 Few-Shot Learning（p49）]]
- [[#Chapter 4 - Q4 The Lottery Ticket Hypothesis（p53）]]
- [[#Chapter 5 - Q5 Reducing Overfitting with Data（p?）]]
- [[#Chapter 6 - Q6 Reducing Overfitting with Model Modifications（p?）]]
- [[#Chapter 7 - Q7 Multi-GPU Training Paradigms（p?）]]
- [[#Chapter 8 - Q8 The Success of Transformers（p?）]]
- [[#Chapter 9 - Q9 Generative AI Models（p?）]]
- [[#Chapter 10 - Q10 Sources of Randomness（p?）]]

**Part II 计算机视觉**
- [[#Chapter 11 - Q11 Calculating the Number of Parameters（p?）]]
- [[#Chapter 12 - Q12 Fully Connected and Convolutional Layers（p?）]]
- [[#Chapter 13 - Q13 Large Training Sets for Vision Transformers（p?）]]

**Part III 自然语言处理**
- [[#Chapter 14 - Q14 The Distributional Hypothesis（p?）]]
- [[#Chapter 15 - Q15 Data Augmentation for Text（p?）]]
- [[#Chapter 16 - Q16 Self-Attention（p?）]]
- [[#Chapter 17 - Q17 Encoder- and Decoder-Style Transformers（p?）]]
- [[#Chapter 18 - Q18 Using and Fine-Tuning Pretrained Transformers（p?）]]
- [[#Chapter 19 - Q19 Evaluating Generative Large Language Models（p?）]]

**Part IV 生产部署**
- [[#Chapter 20 - Q20 Stateless and Stateful Training（p?）]]
- [[#Chapter 21 - Q21 Data-Centric AI（p?）]]
- [[#Chapter 22 - Q22 Speeding Up Inference（p?）]]
- [[#Chapter 23 - Q23 Data Distribution Shifts（p?）]]

**Part V 预测性能与模型评估**
- [[#Chapter 24 - Q24 Poisson and Ordinal Regression（p?）]]
- [[#Chapter 25 - Q25 Confidence Intervals（p?）]]
- [[#Chapter 26 - Q26 Confidence Intervals vs. Conformal Predictions（p?）]]
- [[#Chapter 27 - Q27 Proper Metrics（p?）]]
- [[#Chapter 28 - Q28 The k in k-Fold Cross-Validation（p?）]]
- [[#Chapter 29 - Q29 Training and Test Set Discordance（p?）]]
- [[#Chapter 30 - Q30 Limited Labeled Data（p?）]]

---

## Chapter 1 - Q1 Embeddings, Latent Space, and Representations（p36）

> [!abstract] 主线
> 深度学习中常混用 embedding（嵌入）、latent space（隐空间）、representation（表示）三词。本章厘清三者**异同**：embedding 强调「相似相近」，latent 强调「中间压缩」，representation 是最上位的「编码形态」。

**[Q] 这三个概念有什么共同点，又有什么区别？**

三者都指「把原始输入编码成另一种形态」，可细分为：
- **Embedding vectors（嵌入向量）**：让相似项彼此靠近的表示。
- **Latent vectors（隐向量）**：输入数据的中间表示。
- **Representations（表示）**：原始输入的编码版本（最上位概念）。

### 1.1 Embeddings（p36）

- 核心作用：把**高维**数据编码为**低维**的**稠密（dense，非稀疏）**向量。
- 典型来源：用 embedding 层学到的权重矩阵，把**稀疏 one-hot** 映射成连续向量。
  - One-hot 例：`Color={Red,Green,Blue}` → `Red=[1,0,0]`、`Green=[0,1,0]`、`Blue=[0,0,1]`。
- 也用于稠密数据（如图像）：CNN 最后几层输出即 embedding（图 1-1）。
- 维度可高可低：极端情况下可压到 **2 维** 做可视化/聚类（图 1-2，词与图像映射到 2D 特征空间）。

> [!note] 关键性质：embedding 编码「距离/相似性」
> 相似输入在 embedding 空间中彼此靠近，从而捕捉语义。

**形式化定义**：embedding 是输入空间 $X$ 到 embedding 空间 $Y$ 的一个**单射（injective）且保持结构（structure-preserving）**的映射：

$$f: X \hookrightarrow Y,\quad x_i \approx x_j \;\Rightarrow\; f(x_i) \text{ 与 } f(x_j) \text{ 邻近}$$

「保持结构」即：相似输入在映射后落在邻近点。

### 1.2 Latent Space（p38）

- 通常与 embedding space **同义**，是 embedding 向量被映射进去的空间。
- 相似项「可以」靠近，但**不是硬性要求**；更宽松地说，latent space 是任何包含特征（常为原始输入的压缩版）的特征空间。
- 例：自编码器（autoencoder，图 1-3）重建输入图像，其**瓶颈层（bottleneck）**把输入编码成低维表示，目标空间即 latent space。
  - 训练目标：重建输入，即最小化输入与输出图像的距离。
  - 为优化该目标，自编码器会把相似输入（如猫图）的编码特征放在 latent space 中彼此靠近 → 形成「相似相近」的 embedding。

### 1.3 Representation（p39）

- 输入的**编码的、通常是中间形态**。embedding 向量 / latent 向量都是 representation。
- 也可由更简单流程得到：**one-hot 向量本身就是一种 representation**。
- 关键点：representation 捕获了原始数据的某些本质特征，使其利于后续分析/处理。

> [!question] 自测
> 1. embedding、latent space、representation 三者的包含关系是什么？
> 2. 为什么说 one-hot 是 representation 但不是 embedding？
> 3. 自编码器的瓶颈层输出属于哪种「空间」？

---

## Chapter 2 - Q2 Self-Supervised Learning（p41）

> [!abstract] 主线
> 自监督学习（SSL）是一种**用无标签数据做「有监督式」预训练**的方法。它与迁移学习（TL）的根本区别只在「第一步的标签从哪来」。

**[Q] 什么是自监督学习，何时有用，主要实现途径有哪些？**

### 2.1 SSL vs. Transfer Learning（p41）

- **迁移学习 TL**：把在任务 A 上预训练的模型，作为任务 B 的起点。例：先在 **ImageNet（有标签）** 上预训练 CNN，再在更小的鸟类数据集上微调，通常只需改掉分类输出层（图 2-1）。
- **自监督 SSL**：在**无标签**数据上预训练；从数据自身结构中**构造标签**，形成** pretext task（前置任务）**（图 2-2）。
- 本质差异在图 2-1/2-2 的「第一步」：
  - TL：标签随数据提供（人工标注）。
  - SSL：标签**直接由训练样本推导**出来。

> [!note] 经典 SSL 例子（NLP）
> 「It is beautiful and sunny outside」→ 挖掉 sunny → 输入「It is beautiful and [MASK] outside」→ 让网络预测 [MASK] 处单词。CV 中同理可挖掉图像块让网络补全。

SSL 在 pretext task 上等价于 **representation learning（表示学习）**，之后再把预训练模型**微调到下游任务（downstream task）**。

### 2.2 何时该用 SSL（Leveraging Unlabeled Data，p44）

| 场景 | SSL 是否有用 |
|---|---|
| 大型神经网络 + 标签数据有限 | **有用**（LLM、ViT 预训练必须靠 SSL） |
| 2–3 层小 MLP | 既无用也不必要 |
| 树模型（随机森林、梯度提升） | 不兼容（无固定连接参数结构，无法迁移/SSL） |

> [!warning] 易错点
> SSL 只对**有固定参数结构（权重矩阵）**的神经网络有意义。树模型结构随数据变化，既不能迁移学习也无法自监督。

### 2.3 两大类 SSL（Self-Prediction & Contrastive，p45）

**① 自预测（self-prediction）**：改动/遮盖部分输入，训练模型重建原输入。
- 去噪自编码器（denoising AE）：学去除输入噪声。
- 掩码自编码器（masked AE）：重建被遮掩部分（图 2-4）。
- NLP 中的「下一词预测」：GPT 以 next-word prediction 为 pretext task。

**② 对比学习（contrastive）**：学一个 embedding 空间，使**相似输入靠近、不相似输入远离**。

> [!note] 最简单的对比损失 = L2 范数（欧氏距离）
> 记模型为 $M(\cdot)$，更新权重使同类距离减小、异类距离增大：
> $$\min \;\big\|M(\text{cat}) - M(\text{cat}')\big\|_2 \quad\text{同时}\quad \max \;\big\|M(\text{cat}) - M(\text{elephant})\big\|_2$$
> 其中 $\text{cat}'$ 是 cat 的增强/扰动版本（加噪、裁剪）。同一模型用两次，即 **siamese network（孪生网络）** 结构（图 2-6）。

对比学习细分：
- **sample-contrastive（样本对比）**：关注训练样本对之间的距离（猫-象例）。
- **dimension-contrastive（维度对比）**：只让相似对的 embedding 中**特定维度**靠近，其余维度拉远（如 VICRegL）。

---

## Chapter 3 - Q3 Few-Shot Learning（p49）

> [!abstract] 主线
> 少样本学习是针对「每类样本极少」的小训练集的一种监督学习，本质是**「学会学习」（learning to learn）**——在 support set 上采样出多个不同类别的训练任务（episode）来训练。

**[Q] 什么是少样本学习？它与常规监督训练有何不同？**

### 3.1 术语与数据集（Datasets and Terminology，p49）

- 常规监督：在固定类别集合上迭代训练；Iris 每类 50 样本算「极小」，MNIST 每类 5000 样本对深度学习仍算「很小」。
- 少样本：每类样本**远更少**，用 **N-way K-shot** 描述：
  - $N$ = 类别数，$K$ = 每类样本数，常见 $K=1$ 或 $K=5$。
  - 例：**5-way 1-shot** = 5 类、每类仅 1 样本（图 3-1 给出 3-way 1-shot 示意）。

### 3.2 训练机制：episode（p50）

- 不用单一训练集，而用 **support set（支持集）**，从中采样出多个训练任务，拼成 **training episodes**。
- 每个训练任务含若干 support 样本 + 一个待分类的 **query（查询）图像**。
- **训练时见到的类叫 base classes（基类）**，对应的支持集叫 base set。
- **测试时给全新任务，其类别与训练类完全不重叠**（图 3-2）。

> [!note] 核心策略（meta-learning）
> 训练目标：更新模型参数，使其能**快速适配新任务**。常见做法：学一个能产生好 embedding 的模型，分类时只在 support set 图像中做**最近邻搜索（nearest-neighbor）**找目标类（图 3-3）。

> [!warning] 与常规监督的关键区别
> 常规监督「学一个固定分类边界」；少样本「学一种能跨任务泛化的嵌入 + 适配能力」，测试类别在训练时从未出现。

---

## Chapter 4 - Q4 The Lottery Ticket Hypothesis（p53）

> [!abstract] 主线
> 彩票假设：随机初始化的神经网络中，存在一个「中奖子网络（winning ticket）」，单独训练它、用**原始随机初始化权重**，能达到与完整网络相同的测试精度。由 Frankle & Carbin（2018）提出。

**[Q] 什么是彩票假设？若成立，实践中何用？**

### 4.1 训练流程（4 步，图 4-1，p54）

1. **➊ 初始化并训练**：大模型用常规小随机权重初始化，训练至收敛（最小化训练损失、最大化分类精度）。
2. **➋ 剪枝（prune）**：把权重置零形成稀疏矩阵。两种剪法：
   - **非结构化剪枝（unstructured）**：剪单个权重。
   - **结构化剪枝（structured）**：剪整块（如整个卷积滤波器通道）。
3. **➌ 迭代幅度剪枝（iterative magnitude pruning）**：按权重**绝对值最小**者迭代移除。
4. **➍ 重置权重并训练**：把保留权重**重置回第 1 步的原始小随机值**（复用，不是重新随机初始化！），训练剪枝后的网络。

> [!warning] 最易错点
> 重置时**必须复用 step 1 的原始初始化权重**，而非重新随机初始化——这正是「彩票」能中奖的关键。

重复 ➋–➍ 直到目标规模。原论文把网络压到**原尺寸的 10%** 而不损精度，且稀疏「中奖票」比原稠密大模型**泛化更好**。

### 4.2 实践意义与局限（p55）

| 乐观面 | 现实面 |
|---|---|
| 若存在与原网络等价、却小至 1/10 的子网络 → 大幅降低训练/推理成本与基础设施 | **目前无法不先训练原网络就找到中奖票**；加上剪枝步骤，比常规训练**更贵** |
| 中奖票确实存在，训练后可用于更高效的推理 | 原初始化对**大规模网络可能失效**，需对剪枝后网络的初始权重做额外实验 |

> [!question] 自测
> 1. 彩票假设的 4 个步骤是什么？重置权重时为什么要用原始初始化？
> 2. 非结构化 vs 结构化剪枝的区别？
> 3. 为什么「找中奖票」本身在目前比常规训练还贵？

---

## Chapter 5 - Q5 Reducing Overfitting with Data（p57）

> [!abstract] 主线
> 过拟合 = 模型过度拟合训练集的噪声/离群点，训练好、测试差。从**数据侧**降过拟合，首选「收集更多高质量标签数据」，其次「数据增强」「用无标签数据预训练」。

**[Q] 用改动/增加数据来减少过拟合有哪些常见办法？**

- 过拟合定义：模型把训练数据的噪声也学进去了，导致对未见数据泛化差。理想是消除，但现实只能**尽量减小**。
- 最成功的方案：收集更多**高质量标签数据**；不可行时 → 数据增强，或用无标签数据做预训练。

### 5.1 常见方法分类（p57）

| 方法 | 要点 |
|---|---|
| 收集更多数据 | 用**学习曲线**判断是否需要 |
| 数据增强 | 基于已有数据造新样本 |
| 预训练 | SSL（无标签）或迁移学习（有标签） |

### 5.2 Collecting More Data（p58）

- **学习曲线做法**：用不同训练集比例（10%、20%…）训练，在同一固定验证/测试集上评估。图 5-1 显示验证精度随训练集增大而上升 → 说明收集更多数据有用。
- 训练/验证之间的**差距 = 过拟合程度**；验证精度仍在上升的「斜率」说明模型**欠拟合**、可从更多数据受益。
- 额外数据**同时减小欠拟合与过拟合**。

### 5.3 Data Augmentation（p59）

- 基于现有数据生成新记录/特征，无需额外采集。图像（图 5-2：调亮度、翻转、裁剪）和文本（第 15 章）都常用，表格数据也有方法。
- 原理：增强后更难记住**虚假信息/特定像素值** → 泛化更好。
- 也可用**合成数据**（图像/文本/表格皆可生成）。

### 5.4 Pretraining（p60）

- SSL（第 2 章）利用无标签大数据预训练 → 减小小目标集上的过拟合。
- 替代方案：在**大规模有标签**数据上做迁移学习，且**标签集与目标任务越相关越有效**（如鸟类分类 → 先在动物分类集预训练，没有则退用 ImageNet）。
- 若每类只有极少数标签 → 考虑**少样本学习**。

### 5.5 Other Methods（p60）

特征工程与归一化、对抗样本、标签/特征噪声注入、**标签平滑（label smoothing）**、**更小 batch**、**Mixup / Cutout / CutMix** 等。

> [!warning] 易错点
> 数据增强不是万能：若增强过强或破坏语义，分类精度可能反而比增强前更差（见练习 5-2）。

---

## Chapter 6 - Q6 Reducing Overfitting with Model Modifications（p63）

> [!abstract] 主线
> 从**模型/训练循环**侧降过拟合三大类：①正则化（dropout、weight decay）②更小模型（剪枝、知识蒸馏）③集成。经验法则是参数越多越需要数据；集成最有效但最贵。

**[Q] 如何改模型或训练循环进一步降过拟合？**

### 6.1 Regularization（p64）

- **L2 正则（weight decay）**：在损失上加权重惩罚项（权重平方和），$\lambda$ 控制强度：

$$\mathcal{L}_{\text{reg}} = \mathcal{L} + \lambda \sum_i w_i^2$$

反向传播同时最小化原损失与惩罚 → 权重变小 → 泛化更好。

- **Weight decay** 与 L2 常混用，但它直接作用于**优化器**而非改损失；实现细节不同可能有微妙差异。
- **Dropout**：训练时以概率 $p$（常用 0.2–0.8）随机把部分隐藏单元置零 → 模型不能依赖特定神经元 → 学到更多独立表示。
- **Early stopping**：监控验证集，验证性能开始下降即停（图 6-1）。**训练/验证精度最接近处 = 过拟合最小处**，是合适的停止点。

### 6.2 Smaller Models（p65）

- 偏差-方差理论：参数越少 → 记忆噪声的容量越小。
- **迭代剪枝**：先训大模型，迭代删参数并重训维持性能（第 4 章彩票假设即用此法）。
- **知识蒸馏（knowledge distillation）**：把大模型（teacher）知识迁到小模型（student）。student 的训练目标同时最小化：
  - 与真实标签的**交叉熵**；
  - 与 teacher 输出分布的 **KL 散度**（图 6-2）。
  - 副作用：更小的 student 可能比 teacher **过拟合更少**。

### 6.3 Caveats with Smaller Models（p66）

> [!warning] 反直觉结论：更小模型 ≠ 必然降过拟合
> - **双下降（double descent）**：参数很少 **或** 极多时泛化好，但参数数≈训练样本数时泛化差。
> - **Grokking（顿悟）**：数据集越小，越需要更多优化步数，泛化可在过拟合点之后继续提升。
> - 新研究：剪枝带来的泛化改善，部分来自**更长的训练过程与学习率调度重放**，而非仅因模型变小。

### 6.4 Ensemble Methods（p68）

- 组合多个模型预测。**多数投票（majority voting）**：训 $k$ 个分类器，取出现最多的标签（平局用置信度/随机/最小索引）。
- 在经典 ML 更常见（DL 用多模型算力太贵）。随机森林、梯度提升即集成。也可混合 SVM+MLP+近邻，用 **stacking（堆叠）** 训一个元模型来组合。
- **k-fold 交叉验证造集成**（图 6-3）：每轮在 $k-1$ 折上训一个模型，最后组合成多数投票或 stacking 集成。

### 6.5 Other Methods & Choosing（p70）

- 其他：skip-connection（ResNet）、look-ahead 优化器、随机权重平均（SWA）、多任务学习、snapshot 集成。
- BatchNorm / LayerNorm 稳定训练、常有正则效果；WeightNorm 正则性更间接。
- **选择建议**：先提升数据质量；大模型上**叠加**数据增强 + 预训练 + dropout + weight decay，视作超参优化问题。

---

## Chapter 7 - Q7 Multi-GPU Training Paradigms（p73）

> [!abstract] 主线
> 多 GPU 范式分两类：分**数据**（数据并行）与分**模型**（模型/张量并行）。流水线并行两者兼取；序列并行专治长序列。现代大模型通常混用「数据并行 + 张量并行」。

**[Q] 不同的多 GPU 训练范式及其优劣？**

### 7.1 Model Parallelism（模型并行，p74）

- 把模型不同段放不同 GPU，**顺序**计算、传递中间结果。适合单卡放不下的模型。
- **缺点**：GPU 互相等待（链式依赖），无法真正并行。

### 7.2 Data Parallelism（数据并行，p75）

- 把 minibatch 拆成 **microbatch**，各 GPU 独立算梯度，再合并梯度更新权重。
- **优点**：GPU 可并行。**代价**：每张卡需**完整模型副本**，模型超出显存时不可行。

### 7.3 Tensor Parallelism（张量并行，p76）

- 把**权重/激活矩阵**切开跨设备分布（按行或列切，图 7-1），把单个矩阵乘法分到多卡。
- 兼得模型并行的「绕开显存限制」与数据并行的「可并行」。**弱点**：切分矩阵导致**高通信开销**、需频繁同步参数。

### 7.4 Pipeline Parallelism（流水线并行，p78）

- 前向传激活（同模型并行），反向传输入梯度防止空闲，是数据+模型的混合。
- 比模型并行好，但仍有**空闲气泡（bubble）**，设计复杂，小模型收益不如纯数据并行。现代大模型更常用 **数据并行 + 张量并行** 而非流水线。

### 7.5 Sequence Parallelism（序列并行，p79）

- 针对 transformer LLM 长序列：原始 scaled-dot product attention 随序列长度**平方**增长。把输入序列切块分到多卡（图 7-3）降低自注意力显存。
- **缺点**：通信开销；需复制模型（同数据并行）；切分序列可能降低长序列精度。

> [!tip] 实践建议（Recommendations，p80）
> 单卡放得下的小模型 → 数据并行最省；放不下 → 模型或张量并行，**张量并行更高效**（无顺序依赖）；现代方案通常组合数据并行 + 张量并行。

---

## Chapter 8 - Q8 The Success of Transformers（p82）

> [!abstract] 主线
> Transformer 成功的四大因素：**自注意力机制、易并行化、自监督预训练、参数量巨大**。其中自注意力的权重是**输入相关、动态变化**的，这是它与固定权重的 FC/卷积的本质区别。

**[Q] 促成 transformer 成功的主要因素？**

### 8.1 The Attention Mechanism（p82）

- 注意力 2010 年先在图像识别提出，后用于 RNN 长句翻译；transformer 用**自注意力**做序列到序列，每个 token 关注所有其他 token → 上下文感知表示。
- **关键区别**（图 8-1）：FC/卷积权重训练后**固定**；自注意力权重**随输入动态变化**，即使训练完也依赖输入。这让模型能选择性加权重要特征。

### 8.2 Pretraining via Self-Supervised Learning（p85）

- 在大规模无标签数据上用 SSL 预训练（预测缺失词/下一句）→ 学到通用语言表示，可微调到各种下游任务。NLP 极有效；CV 仍在研究。

### 8.3 Large Numbers of Parameters（p85）

- GPT-3（2020）175B 参数；Switch Transformer 达**万亿**级。
- **线性 scaling law**：训练损失随模型尺寸成比例下降（模型翻倍 → 损失减半）。但必须**模型尺寸与训练 token 数同步翻倍**（Hoffmann et al.）。标签数据有限 → 无监督预训练至关重要。

### 8.4 Easy Parallelization（p86）

- 输入是定长 token 序列；自注意力中**成对 token 比较相互独立**（图 8-2）→ 易跨 GPU 核并行；权重矩阵也可分布到多机。

> [!question] 自测
> 1. 自注意力权重为何说是「输入相关」的？与卷积权重有何不同？
> 2. scaling law 对「模型尺寸 vs 训练 token 数」的同步要求是什么？

---

## Chapter 9 - Q9 Generative AI Models（p88）

> [!abstract] 主线
> 深度生成模型分多类：EBM、VAE、GAN、Flow、Autoregressive、Diffusion、Consistency。核心权衡在**生成质量、训练稳定性、采样速度、能否算精确似然**之间。

**[Q] 深度生成模型的主要类别及其缺点？**

### 9.1 Generative vs. Discriminative（p88）

- **生成式**：建模 $p(x)$ 或联合分布 $p(x,y)$（如朴素贝叶斯）。
- **判别式**：建模条件分布 $p(y\mid x)$（如逻辑回归）。

### 9.2 各模型类型与缺点（p90）

| 类型 | 机制 | 主要缺点 |
|---|---|---|
| **EBM**（能量模型/DBM） | 学能量函数，真实样本能量低；用对比散度、Gibbs 采样生成 | 训练贵、复杂度低、已不流行 |
| **VAE** | 编码器把输入映到潜变量高斯分布，解码器采样重建；损失=重建损失+KL 散度（逼近标准高斯） | 损失复杂、表达力低 → 图像偏模糊 |
| **GAN** | 生成器+判别器对抗；生成器把噪声变样本，判别器辨真假 | 训练不稳定、**模式崩溃（mode collapse）**、多样性低 |
| **Flow**（归一化流/NICE） | 用**可逆**变换把简单分布（高斯）变复杂分布 | 图像质量通常低于 GAN；需存/算逆变换，更耗资源 |
| **Autoregressive**（PixelCNN/LLM） | 按链式法则逐像素/逐词预测：$P(\text{Image})=\prod_i P(i_t\mid i_1..i_{t-1})$ | 生成慢（逐步）、难捕长程依赖 |
| **Diffusion** | 用 SDE 逐步加噪到高斯，再反向去噪生成 | 采样慢（需多步顺序去噪） |
| **Consistency** | 训网络把噪声图一步映射到干净图（ODE 轨迹） | 训练贵（需大量噪声-干净图对） |

> [!note] 关键结论
> - Flow 与 Autoregressive 能提供**精确似然**，适合异常检测/密度估计；GAN/VAE 不能。
> - 2022 年起 **Diffusion 几乎完全接管图像生成**；Consistency 质量可比 Diffusion 且**单步生成更快**，但训练成本高。

---

## Chapter 10 - Q10 Sources of Randomness（p100）

> [!abstract] 主线
> 训练/推理不可复现的随机源有六类。部分为意外，部分为设计（生成式模型的采样随机性）。要复现需**固定随机种子**，并在推理时关闭 dropout、启用确定性算法。

**[Q] 训练深度网络导致不可复现行为的常见随机源？**

### 10.1 五大意外随机源（p101）

1. **权重初始化**：框架默认随机初始化 → 非凸损失收敛到不同局部极小（图 10-1）。建议多跑几次；用种子（如 123）可确定化。
2. **数据集采样/打乱**：train/test 划分、k-fold、holdout 都受随机影响，除非固定种子。
3. **非确定算法**：如 **dropout** 以概率 $p$ 随机置零单元（图 10-2）；训练前播种子，推理时**必须关闭** dropout 才确定。
4. **不同运行时算法**：卷积有 direct / FFT / Winograd 多种实现；cuDNN 默认自选算法。启用：`torch.use_deterministic_algorithms(True)`。细微数值差会累积。
5. **硬件与驱动**：不同 GPU 架构（Volta/Turing/Ampere）NVIDIA 官方**不保证逐位复现**。

### 10.2 Randomness and Generative AI（p105）

- 生成模型的随机性是**设计使然**：扩散模型每步采不同噪声；自回归 LLM 用 **top-k / nucleus（top-p）/ temperature** 控制随机度。
- **Top-k**：每步从概率最高的 $k$ 个 token 中重归一化后采样，$k$ 固定。
- **Nucleus（top-p）**：按概率降序累加，直到累计概率 ≥ $p$；候选集大小**每步可变**（图 10-4）。

> [!warning] 易错点
> 生成式模型的随机输出是**特性不是 bug**——用于多样响应、避免重复。若想确定性推理，需关 dropout、固定种子、启用确定性算法，并对 LLM 用贪心/温度=0（练习 10-1）。

---

## Chapter 11 - Q11 Calculating the Number of Parameters（p108）

> [!abstract] 主线
> 算 CNN 参数量 = 各层权重+偏置之和。卷积层参数 = `k_w·k_h·in_ch·out_ch + out_ch`；全连接 = `in·out + out`。参数总数用于估计模型规模、存储与显存。

**[Q] 如何计算 CNN 参数量，为何有用？**

### 11.1 卷积层参数（p110）

- 单输入单输出、5×5 核：$5\times5+1=26$（25 权重 + 1 偏置），输出 $z=b+\sum_j w_j x_j$。
- 3 输入单输出：$3\times25+1=76$（每输入通道一套核）。
- 3 输入 5 输出、5×5 核：$5\times(5\times5\times3)+5=380$。

### 11.2 全连接层参数（p112）

- 权重 = 输入数 × 输出数，偏置 = 输出数。例：5 入 3 出 → $5\times3+3=18$。

### 11.3 完整算例（图 11-1，p110）

- 卷积 1：3 入 5 出 k=5 → $5\times(5\times5\times3)+5=380$
- 卷积 2：5 入 12 出 k=3 → $12\times(3\times3\times5)+12=552$
- 池化层：0 参数
- 卷积合计：$380+552=932$
- 全连接 1：192 入 128 出 → $192\times128+128=24{,}704$
- 全连接 2（输出 10 类）→ $128\times10+10=1{,}290$
- 全连接合计：$25{,}994$
- **总计：$932+25{,}994=26{,}926$**

> [!note] 实践用途
> 参数越多 → 所需训练数据越多；参数规模帮助判断是否放得进 GPU 显存（训练显存常因矩阵乘与梯度存储而**超过**模型本身大小）。

---

## Chapter 12 - Q12 Fully Connected and Convolutional Layers（p115）

> [!abstract] 主线
> 卷积层与全连接层**仅在两种情形等价**：①卷积核尺寸 = 输入尺寸（无滑动窗口）②卷积核尺寸 = 1（把输入 reshape 成 1×1「图像」，通道数=输入特征数）。等价本身在标准机器无性能优势，但在专用卷积加速硬件（如边缘设备）上有用。

**[Q] 什么情况下可用卷积层替换全连接层做相同计算？**

### 12.1 情形一：核尺寸 = 输入尺寸（p116）

核等于输入时**无滑动窗口**，元素逐个相乘再求和 = 点积，与 FC 计算一致（图 12-2）。输出 $o=\sum_i(W*x)_i+b$，其中 $*$ 为逐元素乘。

### 12.2 情形二：核尺寸 = 1（p118）

把输入 reshape 成 1×1「图像」，通道数 = 输入特征数；每个核是跨所有输入通道的权重栈（图 12-3），等价于 FC。

> [!tip] 建议
> 该等价在标准计算机上无即时收益，但配合**专用卷积加速器**有优势；也有助于理解层机制、实现「无 FC 的纯 CNN」以简化代码。

---

## Chapter 13 - Q13 Large Training Sets for Vision Transformers（p119）

> [!abstract] 主线
> ViT 比 CNN 需要更大数据集，根本原因是 **CNN 把归纳偏置（inductive bias）硬编码进结构**（局部连接、权共享、层次处理→平移等变），而 ViT 缺这些偏置，必须从数据中学习 → 需更多样本。

**[Q] 为何视觉 Transformer（ViT）通常比 CNN 需要更大的训练集？**

### 13.1 CNN 的归纳偏置（p120）

- **局部连接**：隐藏单元只连前层子集（邻近像素更相关）。
- **权共享**：同一小核用遍整图（同图案处处可用）。
- **层次处理**：多层逐步组合低层特征成复杂特征。
- 三者叠加 → **空间不变性**，更精确说是**平移等变（translation equivariance）**：输入平移，输出**相应平移**（图 13-1/13-2）；而 FC/MLP **没有**此性质（图 13-3）。

> [!warning] 易错点
> CNN 不是真正的「平移不变」而是「平移等变」：输出随输入**相应移动**而非完全不变。

### 13.2 ViTs Can Outperform CNNs（p124）

- 硬编码偏置大幅减少 CNN 参数；ViT 参数更多 → 更需数据。
- 无充分预训练时 ViT 不及 CNN；数据足够时反超。原 ViT 论文显示**预训练至少 1 亿张图**后才胜过 ResNet。
- 与 NLP 不同，视觉 transformer 常用**大规模有标签**（如 ImageNet）做常规监督预训练。

### 13.3 ViTs 的归纳偏置（p125）

- **patchify**：把图切块，每块可关注所有块 → 捕捉远距离关系（图 13-4）。
- ViT 各层特征更均匀、自注意力早期聚合全局信息、残差强传播特征。
- 自注意力常作**低通滤波**（关注形状/曲率）；卷积常作**高通滤波**（关注纹理/边缘），但卷积可二者兼具。

> [!tip] 建议
> 数据足够时 ViT 已超越 CNN，但 CNN（如 EfficientNetV2）更省内存/数据；现代 ViT 借鉴 CNN 加入软卷积偏置或卷积层，取长补短。

---


## 复习检查清单

### Part I 神经网络与深度学习

- [ ] embedding、latent space、representation 三者的包含关系是什么？为什么说 one-hot 是 representation 但不是 embedding？
- [ ] embedding 的形式化定义中"单射且保持结构"分别指什么？写出那个蕴含式。
- [ ] 自编码器的瓶颈层输出属于哪种空间？它的训练目标是什么，为什么会形成"相似相近"？
- [ ] 迁移学习与自监督学习的根本区别在哪一步？各举一个例子。
- [ ] 自监督学习为什么只对神经网络有意义，而对随机森林/梯度提升不兼容？
- [ ] 自预测（self-prediction）与对比学习（contrastive）两大类 SSL 各自的目标是什么？
- [ ] 最简单的对比损失用 L2 范数怎么写？siamese network 在对比学习里起什么作用？
- [ ] sample-contrastive 与 dimension-contrastive 的区别是什么？
- [ ] N-way K-shot 里的 N 和 K 分别表示什么？5-way 1-shot 是什么意思？
- [ ] 少样本学习的训练单位 episode 由什么组成？base classes 与测试时类别的关系是什么？
- [ ] 常规监督学习与少样本学习在"学到什么"上的关键区别是什么？
- [ ] 彩票假设的四个步骤是什么？第 4 步重置权重时必须复用什么，为什么这是关键？
- [ ] 非结构化剪枝与结构化剪枝的区别？迭代幅度剪枝按什么标准移除权重？
- [ ] 为什么"找中奖票"目前在实践上比常规训练还贵？
- [ ] 从数据侧降过拟合的三类方法是什么？学习曲线怎么判断"该不该继续收集数据"？
- [ ] 训练/验证精度之间的差距代表什么？验证精度仍在上升说明模型处于什么状态？
- [ ] 为什么说数据增强不是万能的？
- [ ] 从模型侧降过拟合的三大类是什么？L2 正则的损失公式怎么写？
- [ ] weight decay 与 L2 正则在实现上的差别是什么？dropout 常用概率范围是多少？
- [ ] early stopping 的合适停止点在哪里？
- [ ] 知识蒸馏中 student 的训练目标同时最小化哪两项损失？
- [ ] 什么是双下降（double descent）？什么是 Grokking（顿悟）？
- [ ] 多数投票与 stacking 的区别？如何用 k-fold 交叉验证造集成？
- [ ] 模型并行、数据并行、张量并行各自的切分对象、优点与缺点是什么？
- [ ] 流水线并行的"空闲气泡（bubble）"是怎么产生的？序列并行针对什么问题、随序列长度呈什么增长？
- [ ] 单卡放得下的小模型推荐用哪种并行？放不下时为什么张量并行比模型并行高效？
- [ ] Transformer 成功的四大因素是什么？自注意力权重与卷积/FC 权重的本质区别是什么？
- [ ] scaling law 对"模型尺寸 vs 训练 token 数"的同步要求是什么？
- [ ] 生成式模型与判别式模型分别建模哪个概率分布？各举一个例子。
- [ ] 说出 EBM、VAE、GAN、Flow、Autoregressive、Diffusion、Consistency 各自的机制与主要缺点。
- [ ] 哪些生成模型能提供精确似然？为什么这适合异常检测？
- [ ] 训练不可复现的五类意外随机源是什么？推理时要得到确定性输出需要做哪几件事？
- [ ] top-k 与 nucleus（top-p）采样的区别是什么？哪个候选集大小每步可变？

### Part II 计算机视觉

- [ ] 卷积层参数量公式是什么？全连接层呢？池化层有多少参数？
- [ ] 算例里卷积 1（3 入 5 出 k=5）与卷积 2（5 入 12 出 k=3）各是多少参数？总计 26,926 是怎么来的？
- [ ] 卷积层与全连接层在哪两种情形下等价？
- [ ] CNN 的三个归纳偏置是什么？它们叠加产生了什么性质？
- [ ] CNN 是"平移不变"还是"平移等变"？两者的区别是什么？
- [ ] 为什么 ViT 比 CNN 需要更大的训练集？原论文显示预训练多少张图后才胜过 ResNet？
- [ ] 自注意力更常作低通滤波还是高通滤波？卷积呢？

## 相关笔记

- **机器学习**
- **深度学习**
- [[过拟合]]
- **正则化**
- **偏差方差权衡**
- **交叉验证**
- **超参数调优**
- [[梯度下降]]
- **反向传播**
- [[Transformer]]
- [[注意力机制]]
- **词嵌入**
- [[微调]]
- [[LoRA]]
- **大语言模型**
- [[提示工程]]
- [[RAG]]
- **模型评估**
- **集成学习**
- **决策树**
- **随机森林**
- **梯度提升**
- **特征工程**
- **降维**
- [[对比学习]]
- [[大模型技术30讲]]
- [[图解大模型：生成式AI原理与实战]]
