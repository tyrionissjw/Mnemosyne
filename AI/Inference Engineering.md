---
title: "Inference Engineering"
tags:
  - 推理工程
  - LLM推理
  - GPU
  - 性能优化
  - 复习笔记
source: "D:\\Work\\MyDemos\\New\\Inference Engineering.pdf"
source_format: pdf
pages: 259
source_chars: 331631
date: 2026-12-28
type: note
status: 完成
---

# Inference Engineering：推理工程

> [!abstract] 一句话结论
> 这是一本围绕「把模型推理做到又快又省又稳」的系统工程书：从应用画像与延迟/吞吐度量出发，逐层拆解模型计算机制（LLM/图像/视频与算术强度）、GPU 硬件代际、CUDA 与推理引擎软件栈、量化/推测解码/缓存/并行/PD 分离等核心技术、多模态推理优化，最终落到容器化、自动扩缩、多云容量与生产可观测性。全书 Chapter 0–7 + 2 个附录，146 条内嵌目录逐条展开、零折叠。

> [!info] 页码与图表口径
> PDF 共 259 页，本笔记 `（pXX）` 一律为 **PDF 物理页码**，与语料中的分页标记一致。原书印刷页码比 PDF 页码小约 2，仅作参考。原书含 31 页纯图表/截图空页与大量插图，语料仅有图注无图像内容；凡此类位置均以 `> [!info] 建议复习原书图表：第 X 页 - ...` 标注并如实说明「该页为图表/截图，语料无文字层」，**没有编造截图中的命令、参数或数值**。

> [!tip] 复习主线
> 1. Chapter 0–1：先建立推理的成本/延迟/吞吐语言（TTFT、ITL、TPS、延迟百分位）与应用画像（在线/离线、消费者/B2B）。
> 2. Chapter 2–3：理解 prefill/decode、KV cache、Attention、算术强度与 roofline 瓶颈判据，再对照 GPU 代际规格（Hopper/Ada/Blackwell/Rubin）与实例形态。
> 3. Chapter 4–5：软件栈（CUDA、PyTorch/ONNX/TensorRT、vLLM/SGLang/TensorRT-LLM、NVIDIA Dynamo）与核心优化技术（量化、推测解码、前缀缓存、TP/EP/多机、PD 分离）。
> 4. Chapter 6–7：多模态特性与生产化（容器化/NIM、自动扩缩、冷启动、多云容量、零停机部署、成本估算、客户端延迟）。
> 5. Appendix A/B：213 条推理术语表与 109 条分类推荐阅读，作为查词与延伸阅读索引。

---

## 篇目结构总览

| 章节 | 主题 | 核心问题 |
|---|---|---|
| Ch0–Ch1 | Inference / Prerequisites | 推理为何特殊、应用画像、模型选择、延迟与吞吐度量 |
| Ch2–Ch3 | Models / Hardware | 神经网络与 LLM/图像推理机制、算术强度、GPU 架构与代际 |
| Ch4–Ch5 | Software / Techniques | CUDA 与推理引擎、量化/推测解码/缓存/并行/PD 分离 |
| Ch6–Ch7 | Modalities / Production | VLM/Embedding/ASR/TTS/图像/视频、容器化/扩缩/多云/部署 |
| Appendix A–B | Glossary / Reading | 术语表、架构/工具/模型/硬件/研究/评估六类延伸资源 |

---

## 卷前内容（p1–p16）

> [!abstract] 卷前主线
> 《Inference Engineering》（Philip Kiely 著，Baseten Books 出版，Copyright © 2026 Baseten Labs, Inc，ISBN 979-8-9943597-2-3，封面艺术 Luke de Haas，编辑 Robin Bourjaily，p3–p4）的立论是：**推理是 AI 产业中价值最高的环节，而[[推理工程]]仍处幼年**。三年前业界以为只有少数前沿实验室需要推理工程、其余公司按 token 租用智能；开放模型爆发后，每个工程师都能部署自己的模型，推理工程由此成为所有要做差异化 AI 产品的公司的必备战略（p11、p14）。

> [!warning] 页码口径（全篇通用）
> 目录（p5–p9）与正文页眉使用的是**原书印刷页码**，本笔记标题与正文一律标注 **PDF 物理页码 pXX**。二者偏移固定为 +2：Preface 印刷 p9 = PDF p11，Chapter 0 印刷 p15 = PDF p17，Chapter 1 印刷 p23 = PDF p25，1.1 印刷 p26 = PDF p28，1.4.2 印刷 p37 = PDF p39。查原书时须做这个换算。

> [!info] 建议复习原书图表：第 1–2 页 - 封面/前置图像页
> 该页为图表/截图，语料无文字层。上下文：紧接其后的 p3 是书名页（*INFERENCE ENGINEERING* / BY PHILIP KIELY），p4 是版权页；这两页不含可提炼的技术内容。

> [!info] 建议复习原书图表：第 10 页 - 目录与前言之间的图像/分隔页
> 该页为图表/截图，语料无文字层。上下文：p5–p9 为全书目录，p11 起进入 Preface；此页承担卷首视觉分隔，无正文技术要点。

### Table of Contents（p5）

目录展示了全书「从产品前置条件 → 模型与硬件软件原理 → 优化技术 → 多模态 → 生产运维」的推进顺序（印刷页码见下表，PDF 页码 = 印刷页码 + 2）：

| 部分 | 印刷页码 | PDF 页码 | 主题 |
|---|---|---|---|
| Preface | 9 | p11 | 开放模型崛起与推理工程的必要性 |
| Chapter 0: Inference | 15 | p17 | 推理定义与三层栈 |
| Chapter 1: Prerequisites | 23 | p25 | 产品约束、模型选择、延迟吞吐度量 |
| Chapter 2: Models | 39 | p41 | 神经网络、LLM/图像生成机制、瓶颈与注意力优化 |
| Chapter 3: Hardware | 71 | p73 | GPU 架构与代际、实例、其他加速器、本地推理 |
| Chapter 4: Software | 93 | p95 | CUDA、框架、vLLM/SGLang/TensorRT-LLM、Dynamo、压测 |
| Chapter 5: Techniques | 117 | p119 | 量化、推测解码、缓存、模型并行、分离式部署 |
| Chapter 6: Modalities | 153 | p155 | VLM、Embedding、ASR、TTS、图像/视频生成 |
| Chapter 7: Production | 177 | p179 | 容器化、自动扩缩容、多云、测试部署、客户端 |
| Appendix A / B | 209 / 231 | p211 / p233 | 推理工程术语表 / 推荐阅读（含 Architecture、Developer Tools、Frontier Open Models 等专题清单） |
| Acknowledgements | 257 | p259 | 致谢 |

> [!note] 目录暴露的知识地图（p5–p9）
> Chapter 2（2.4 Calculating Inference Bottlenecks、2.5 Optimizing Attention）与 Chapter 5（5.1–5.5 五类优化技术）是全书技术核心；Chapter 7 才处理生产化。第 1 章反复强调「先确定用例、预算与模型，再谈优化」，这是全书的方法论前提。

> [!warning] 目录中的断词排版（p9）
> TOC 条目「1.3.2 Fine-Tuning for Domain- Specific Quality」中的 `Domain- Specific` 是行尾连字符断词，本笔记按语义还原为 `Domain-Specific Quality`（对应标题见下文 p34）。

> [!tip] 复习顺序建议
> 先记住 Chapter 0 的三层栈（[[运行时]] / [[基础设施]] / [[工具链]]）作为总纲，再按 Chapter 1 的「约束清单 → 模型选择 → 指标定义」顺序复习，后续章节都挂在这套框架上。

### Preface（p11）

#### 从 ChatGPT 到开放模型爆炸（p11）

> [!note] 历史坐标与定义（p11–p13）
> - **2022-11-30**（ChatGPT 发布日）：全世界「或许只有几百名」推理工程师，当时并不这么自称，主要集中在 OpenAI、Midjourney、Anthropic 等前沿实验室和 Google、NVIDIA 等大厂（p11）。
> - **三年后**：训练生成式模型依然既难又贵，但没有难/贵到只属于少数玩家。Hugging Face 上开放模型「超过 200 万个且仍在增长」，比五年前多 **25 倍**（p11–p12）。
> - **开放模型阵营**：美国 OpenAI、NVIDIA Nemotron；欧洲 Mistral AI、Black Forest Labs；中国 Alibaba Qwen、DeepSeek AI、Z AI、Moonshot AI，持续发布各种模态的开放模型（p11）。
> - **两类模型的判据是权重可得性**：
>
> | 类型 | 定义 | 原文示例 |
> |---|---|---|
> | Closed model | 专有模型，权重不向公众开放 | GPT-5、Claude Sonnet |
> | Open model | 权重公开可得，通常以 MIT 或类似宽松许可发布 | Llama、DeepSeek |
>
> - **能力拐点**：直到 **2024 年 12 月**，闭源与开源之间仍有明显智能差距；**DeepSeek V3 与 R1** 发布后该差距消失。如今新闭源模型往往在数月甚至数周内被开源追平，Kimi K2 Thinking 等开放模型还曾短暂超过闭源能力（p12–p13）。

> [!warning] 许可证不可想当然（p12）
> 原文明确提醒：开源模型「通常」用 MIT 或类似宽松许可，但**部分模型限制商业用途，务必逐条核对许可条款**。把「权重公开」等同于「可任意商用」是常见错误。

> [!info] 建议复习原书图表：第 12 页 - 图 P.1
> 该页有图注、语料无图像内容。图注核心结论：Hugging Face 上的开放模型已远超 200 万个，是五年前的 25 倍——开放模型生态不是线性增长而是爆发式扩张（p12）。

> [!info] 建议复习原书图表：第 13 页 - 图 P.2
> 该页有图注、语料无图像内容。图注核心结论：开放与闭源模型都在快速变强，两类模型跨过能力阈值后会解锁并扩大新类别产品（如客服语音智能体、AI 驱动的 IDE），2022 年这些产品还无法构建（p13）。

> [!info] 建议复习原书图表：第 14 页 - 图 P.3
> 该页有图注、语料无图像内容。图注核心结论：定制开放模型（尤其是[[微调]]）既解锁新能力，又保留对[[延迟]]、可靠性与经济性的控制权；许多产品团队用微调让开放模型在其特定领域超过闭源模型（p13–p14）。

#### 转向开放模型的三项工程收益（p14）

闭源 API 越做越强、越做越便宜，但转向开放模型仍改变了 AI 产品构建者的方程，因为只有在自己掌控部署时才能做[[推理工程]]：

| 维度 | 闭源 API 现状 | 开放模型专属部署可达成 | 原文依据 |
|---|---|---|---|
| [[延迟]] | 为**吞吐量**而设计 | 可针对**实时应用**优化 | p14 |
| 可用性 | GPT、Claude 的 API 停留在 **two nines**（99%） | 专属部署可达 **four nines 或更好**（99.99%+） | p14 |
| 成本 | 按 token 付费 | 规模化时通常**至少便宜 80%** | p14 |

> [!note] 结论（p14）
> 三年前看似小众的推理工程，如今「每一个想构建真正差异化、有竞争力 AI 产品的公司都需要一套推理策略」。API 为吞吐优化、专属部署为实时与可控优化，这一对比是后面 1.2.2 节在线/离线权衡的伏笔。

#### 本书定位、读者与覆盖边界（p15–p16）

> [!abstract] 定位与读者（p11、p15）
> - **定位**：一本从 CUDA 到 Kubernetes 跨全栈的[[推理工程]]实践指南，目标是「更快、更便宜、更可靠」地在生产环境服务生成式 AI 模型；覆盖作者 four years at Baseten 的全部经验，材料来自对工程团队数十位专家的访谈、在 NVIDIA GTC / PyTorch Conference / AWS re:Invent / AI Engineer World's Fair 的技术演讲，以及与全球客户和构建者的交流（p11、p15）。
> - **读者**：从开发者到高管，任何想学习推理工程以推进职业与业务的人；作者强调领域年轻、从业者少、新人能快速成为专家，全栈各层都有新颖且深度技术的问题可解（p15）。
> - **产业验证（举例均出自 p15）**：AI 原生初创 Cursor、Clay、Gamma、Mercor 依赖开放与自研模型实现超高速增长；数字原生公司 Notion、Superhuman 深度集成 AI；研究工程混合团队 World Labs、Writer、Mirage 训练并产品化自有基础模型；受监管行业中 OpenEvidence、Abridge、Ambience 让生成式 AI 在医疗普及。
> - **知识截止**：全书完稿于 **2026 年 1 月**；具体细节会变，但原理、概念与基础技术可作长期底座（p24）。落款 Philip Kiely，San Francisco, CA（p16）。

> [!warning] 本书的覆盖边界（p11、p24）
> 本书讲的是**生产服务（serving）与优化**，不是模型训练教程；它以生成式模型（LLM、图像、视频、语音、Embedding 等）为主，并把经典 ML（如 XGBoost 在轻量 CPU 上）作为对照。读者的产品/模型前置决策在第 1 章，而具体模型架构、硬件、软件栈、优化手法分别在第 2–5 章展开。

#### 复习检查清单

- [ ] 1. 按原文定义，区分 Closed model 与 Open model，并说出 DeepSeek V3 / R1 在何时消除了二者之间的智能差距。
- [ ] 2. 转向开放模型专属部署带来的三个工程收益分别是什么？闭源 API 的可用性被原文形容为几个 nine，专属部署可达几个 nine？成本降幅是多少？
- [ ] 3. 目录（p5–p9）中印刷页码与 PDF 物理页码的换算关系是什么？Chapter 0、Chapter 1 各对应哪个 PDF 页？
- [ ] 4. 全书的知识截止时间是哪个月？作者 writing 本书所依据的三类一手材料是什么？

## Chapter 0: Inference（p17）

> [!abstract] 本章主线
> 「推理」指在生产环境服务生成式 AI 模型，是模型生命周期的第二阶段（第一阶段是[[训练]]）。与经典 ML 不同，生成式 AI 的推理无法靠「拿权重 + 租 GPU」解决，必须由[[运行时]]、[[基础设施]]、[[工具链]]三层协同，才能承担任务关键型（mission-critical）的大规模服务（p19、p23）。

> [!info] 建议复习原书图表：第 18 页 - Chapter 0 章节图像页
> 该页为图表/截图，语料无文字层。上下文：p17 为「CHAPTER 0 Inference」标题页，p19 起正文定义推理并给出三层栈；此页是章节 opener 图像，无文字层可提炼。

### 推理的定义与经典 ML 的对比（p19）

- 生成式 AI 模型生命周期的两阶段：
  - **Training**：从数据中学习模型权重的过程。
  - **Inference**：在生产中服务生成式 AI 模型（p19）。
- **对照**：过去十年 ML 热潮中，数十万数据科学家与 ML 工程师熟悉完整训练+推理生命周期；经典 ML 模型的推理相对简单。Baseten 早期用轻量 CPU 与简单软件栈就能运行 XGBoost 等工具构建的模型（p19）。
- **差异**：生成式 AI 不能简单拿权重、配 GPU 就期待达到大规模生产所需的速度与可靠性；做好推理必须覆盖三层（p19）：

| 层 | 原文职责 | 典型手段 |
|---|---|---|
| [[运行时]]（Runtime） | 优化**单个模型**在**单个 GPU 支撑的实例**上的性能 | CUDA、PyTorch、推理引擎、内核与模型性能技术 |
| [[基础设施]]（Infrastructure） | 跨集群、区域、云扩展，不产生孤岛，同时维持高可用性 | 自动扩缩容、多云容量统一、就近部署 |
| [[工具链]]（Tooling） | 给推理工程师恰当的抽象层级，平衡掌控力与生产力 | 平台 API 与底层原语之间的中间层 |

> [!note] 三层的关系（p19、p23）
> 三层必须协同工作才能支撑任务关键型推理；任何单层的极端优化（只有内核、或多云算力、或纯黑盒）都不构成完整推理平台。

> [!info] 建议复习原书图表：第 20 页 - 图 0.1
> 该页有图注、语料无图像内容。图注核心结论：完整的推理栈同时包含运行时优化与基础设施优化——单实例再快也挡不住超出容量的流量，二者缺一不可（p20）。

### Runtime 层：软件栈与六类模型性能技术（p20）

- **软件栈自底向上**：CUDA → PyTorch → 推理引擎（[[vLLM]]、[[SGLang]]、[[TensorRT-LLM]]）；低层优化同样重要，例如 [[FlashAttention]] 内核能带来显著性能收益（p20）。
- **依赖模型性能技术**把新研究落到生成式推理的特有挑战上（p21）：

| 技术 | 原文机制 | 主要收益 |
|---|---|---|
| [[批处理]]（Batching） | 并行运行进入的请求，按 token 粒度把它们编织在一起 | 提高[[吞吐量]] |
| [[KV缓存]]复用（Caching） | 在共享前缀的请求之间复用注意力算法的缓存结果 KV cache | 减少重复计算 |
| [[量化]]（Quantization） | 降低模型部分组件的精度 | 获得更多算力、减轻显存负担 |
| [[推测解码]]（Speculation） | 生成并校验草稿 token，使 decode 每次前向传播产出多于一个 token | 降低生成延迟 |
| [[模型并行]]（Parallelism） | 高效利用多块 GPU 加速大模型且不引入新瓶颈 | 支撑大模型运行 |
| [[预填充与解码分离]]（Disaggregation） | 把 LLM 推理的 prefill 与 decode 两阶段拆到可独立扩展的 worker 上 | 两阶段各自优化 |

> [!note] 适用范围不止 LLM（p21）
> 这些运行时技术适用于**所有模态**的模型：视觉语言模型（VLM）、[[Embedding 模型]]、[[自动语音识别]]（ASR）、语音合成、图像生成、视频生成，各自还需要针对性的推理优化。

> [!info] 建议复习原书图表：第 22 页 - 图 0.2
> 该页有图注、语料无图像内容。图注核心结论：以[[推测解码]]为代表的运行时性能优化能够改善[[推理延迟]]；具体图示内容语料未给出，复习时回看原书。

### Infrastructure 层：从自动扩缩容到统一算力池（p21）

运行时优化不够：单实例再快，流量终将超过它的承载能力。这不是 CUDA 或 PyTorch 问题，而是**系统问题**（p21）。随规模升级，问题形态按阶段变化：

1. **自动扩缩容阶段**：判断何时增减副本，并做到足够快（p21）。
2. **容量阶段（一般约几百块 GPU 之后）**：为拿到足够 GPU，开始把工作负载铺到多个区域、多个云厂商（p21）。
3. **孤岛问题**：一个集群的模型资源饥饿，另一个集群却有闲置容量（p21）。
4. **最终形态**：全局系统把所有可用资源视作**单一统一算力池**（p21）。

> [!note] 多云基础设施的另外两个收益（p22）
> - [[可靠性]]：避免任何单个区域或云厂商宕机导致服务中断。
> - [[端到端延迟]]：全球性应用把推理放在靠近终端用户的位置，可降低端到端延迟。

> [!info] 建议复习原书图表：第 23 页 - 图 0.3
> 该页有图注、语料无图像内容。图注核心结论：规模化服务模型推理需要跨多家云服务商统一容量，否则就会形成资源孤岛。

### Tooling 层与全书路线图（p23）

- 运行时与基础设施建好后，必须以恰当抽象呈现。推理服务商（如 Baseten）和内部团队都要决定提供何种[[开发者体验]]（p23）。
- **两个极端**：
  - 黑盒：给平台模型权重，换回一个 API。
  - 裸原语：只提供计算、网络、磁盘等基础构件。
- **正确位置在中间**：让推理工程师有足够掌控力以自信运行 mission-critical 推理，又有足够抽象以高效工作（p23）。
- **全书路线**（p23–p24）：

| 章节 | 内容 |
|---|---|
| Chapter 1: Prerequisites | 推理工程登场前的[[产品思维]]与 AI 工程工作：用例定义、延迟与成本预算、选择与评估待优化部署的模型 |
| Chapter 2: Models | 从 LLM 到图像/视频生成模型的架构，建立推理瓶颈位置，重点优化注意力 |
| Chapter 3: Hardware | 现代 GPU 规格中的算力与显存，辨析 NVIDIA 数据中心代际与 SKU，概览其他加速器 |
| Chapter 4: Software | CUDA → PyTorch / Transformers / Diffusers → vLLM / SGLang / TensorRT-LLM；NVIDIA Dynamo 大规模分布式服务；性能基准测试与压测 |
| Chapter 5: Techniques | [[量化]]、[[推测解码]]、[[KV缓存]]复用、[[模型并行]]、[[分离式部署]]在生产中的落地 |
| Chapter 6: Modalities | VLM、Embedding、ASR、语音合成沿用 LLM 架构与工具；图像/视频生成需自有架构与优化 |
| Chapter 7: Production | 容器化、[[自动扩缩容]]、多云容量、测试部署、可观测性、客户端代码与 Baseten 生产实践 |
| Appendices A / B | 推理工程术语表 / 推荐延伸阅读 |

> [!tip] 复习抓手
> 用「Runtime 六技术 + Infrastructure 四阶段 + Tooling 一个中间态」三句话复述 Chapter 0，再对照上表检查后续章节各自落在哪一层。

#### 复习检查清单

- [ ] 1. 生成式模型生命周期的两个阶段是什么？为什么经典 ML（如 XGBoost）的推理经验不能直接迁移到生成式 AI？
- [ ] 2. 完整推理栈的三层分别解决什么问题？各自举出一个原文提到的具体组件或技术。
- [ ] 3. Runtime 层的六类模型性能技术是什么？分别用一句话写出其机制（按 token 编织请求 / 复用 KV cache / 降精度 / 草稿校验 / 多 GPU / prefill 与 decode 分离）。
- [ ] 4. 基础设施随规模演进的顺序是什么？「一般几百块 GPU」之后出现的核心问题及最终形态是什么？
- [ ] 5. Tooling 层的两个极端是什么？原文认为正确的抽象位置在哪里？

## Chapter 1: Prerequisites（p25）

> [!abstract] 本章主线
> [[推理工程]]是在给定选项中找「最优解」，而许多性能收益本质上是[[延迟]]、[[吞吐量]]与质量的权衡；所以必须先定义产品层面的「最好」，再优化模型与基础设施。约束越多，越容易得到好结果：橄榄球运动员兼具大体型、速度与力量，但每一项都胜过他的分别是相扑选手、奥运短跑选手和力量举冠军（p27）。

> [!info] 建议复习原书图表：第 26 页 - Chapter 1 章节图像页
> 该页为图表/截图，语料无文字层。上下文：p25 为「CHAPTER 1 Prerequisites」标题页，p27 以运动员类比引入「推理服务必须为工作负载专业化」，此页是章节 opener 图像。

### 优化前必须明确的五项约束（p27–p28）

| 待明确项 | 原文问题 |
|---|---|
| [[模型要求]] | 需要在哪些模型上运行推理？ |
| 应用接口 | 输入如何送达模型、输出期望以何种格式返回？ |
| [[延迟预算]] | 端到端看，产品对用户操作需要多快响应？ |
| [[单位经济性]] | 每请求 / 每用户 / 每月花多少钱才合理？ |
| 使用模式 | 并发用户有多少，使用是否有规律（如工作时段更活跃）？ |

> [!note] 早期阶段的判据（p28）
> 答案尚不清晰时，宁可尽量使用现成 API，不要投入[[专属部署]]；随着产品规模化、需求变明确，推理工程才值得投入。

> [!info] 建议复习原书图表：第 27 页 - 图 1.1
> 该页有图注、语料无图像内容。图注核心结论：与精英运动员一样，推理服务必须针对其工作负载的需求做专业化，而非追求单项指标最大化（p27）。

### 1.1 Scale and Specialization（p28）

把 AI 模型加入产品有两种方式（p28）：

- **[[共享推理]]（Shared inference）**：把流量发给某模型的公共 API 端点，按每百万 token 或其他消耗型指标付费。
- **[[专属部署]]（Dedicated deployments）**：租 GPU 并为自己的应用独占搭建推理服务，按 GPU 小时付费，或采购 GPU 本地部署（on-premises）。

> [!warning] 两组概念不能画等号（p28）
> Shared vs dedicated **不完全等同于** closed vs open：开放模型也有大量共享端点，许多模型实验室也为大客户提供闭源模型的专属配置。但采用开放模型的关键动机之一，正是它解锁了「不受限制的专属推理」。

共享推理的利弊（原文表格照录，p29）：

| Pros of shared inference | Cons of shared inference |
|---|---|
| Zero overhead, only pay for consumption | Cost scales linearly with usage |
| No cold start times, model is always available | Provider uptime caps product uptime, noisy neighbors |
| Minimal engineering work, just need an API key | No control over latency, model quality, or rate limits |

转向专属部署的三个理由（p29）：

1. **Scale（规模）**：流量足够大，按 GPU 付费比按每百万 token 付费更经济。
2. **Specialization（专业化）**：运行自定义/[[微调]]模型，或有特定延迟/可用性要求。
3. **Orchestration（编排）**：产品依赖多模型与多步流水线，需要最小化网络延迟与部署复杂度。

> [!warning] 切换的代价（p29）
> 掌控权与灵活性的代价是**工程表面积扩大**与**月度推理支出下限抬高**。只有在存在清晰且紧迫的业务需求时才切换；早期找产品市场契合（PMF）阶段按 token 付费的权衡是合理的。

### 1.2 About Your App（p29）

每一个推理工程决策都由用例向下游决定：篮球教练挑最高的学生，体操教练挑最矮的——运动项目决定选材标准（p29–p30）。只有两种情况需要按**最高通用性**构建：

- **基础模型（Foundation models）**：自训模型并通过公共共享推理 API 直接售卖消耗量，需支持多种使用模式（p30）。
- **推理平台（Inference platforms）**：构建内部或对外推理平台，需支持任意模型与任意用例（p30）。

> [!tip] 垂直应用的策略（p30）
> 大多数 [[AI原生应用]] 是代码编辑器、客服智能体这类**垂直应用**。为垂直应用做推理时应通过把用例具体化来**尽可能增加约束**，而不是模仿通用平台。

#### 1.2.1 AI-Native Applications（p30）

不同应用类别依赖不同模型与模态，推理优化重点随之不同（原文表格照录，p30–p31）：

| Category | Example | Considerations |
|---|---|---|
| Agents | Prospecting agent for sales teams | One user action triggers many inference calls |
| Chat | Front-line customer support chat with RAG | Time to first token makes chat feel fast |
| Voice | Real-time translation between languages | End-to-end latency for natural conversation |
| Media | Virtual try-on for clothes, shoes, and jewelry | Balance output quality vs. speed |
| Search | Legal document discovery | Offline corpus filling vs. online user requests |
| RecSys | E-commerce product recommendations | Consistent latency with high request volume |
| Completion | Tab completion for coding in an IDE | Full completion chunk at user's typing speed |
| Moderation | Scan user-generated content for safety | High throughput for cost-effective checks |

> [!note] 从表格提炼的三种典型瓶颈（p30–p31）
> - 链式调用型（Agents）：一次用户动作触发**多次**推理，总耗时与调用次数叠加。
> - 实时交互型（Chat / Voice / Completion）：关注 [[TTFT]]、[[端到端延迟]] 或与用户打字速度匹配的输出节奏。
> - 高并发批处理型（Search 离线库、RecSys、Moderation）：关注稳定[[延迟]]或高[[吞吐量]]带来的单位成本。

> [!tip] 覆盖面（p31）
> 原文强调这 8 类只是极小样本；模型更快、更便宜、更聪明后还会出现今天无法想象的新用例，所以推理系统要围绕**具体用例约束**而非固定品类设计。

#### 1.2.2 Online versus Offline（p31）

推理工程的核心权衡之一是[[延迟]] vs [[吞吐量]]：低延迟让应用更快，高吞吐让规模化更便宜（同样用户数用更少 GPU）（p31）。

| 维度 | 在线（Online） | 离线（Offline batch） |
|---|---|---|
| 用户关系 | 每次 API 调用另一端都有不耐烦的用户等待 | 无实时等待，整批吞吐更重要 |
| 典型用例 | 代码补全、聊天、语音智能体 | 目录转录、文档处理、语料准备 |
| 优化目标 | 延迟优先 | 吞吐优先：单请求慢到不适合交互，但系统每小时并行处理远多请求 |

三类离线负载（p31）：
- **Catalog transcription**：转录播客、访谈等存量音频使其可检索。
- **Document processing**：按周期对一批文档做 Embedding、转换或分析。
- **Corpus preparation**：清洗、Embedding 或准备大规模语料用于模型训练。

> [!note] 同一模型的双部署判据（p32）
> Whisper（语音转文字）既可用于实时听写，也可用于批量转录。**假设两种用例都有足够量**，为同一模型建两个独立部署（一个优化延迟、一个优化吞吐）比混跑更省钱——这是「专业化优于通用」的具体落地。

#### 1.2.3 Consumer versus B2B（p32）

| 维度 | 消费者应用（Consumer） | 企业应用（B2B） |
|---|---|---|
| 成本/利润 | 更成本敏感 | 通常毛利更好 |
| 用量模式 | 较难预测，为病毒传播设计，一次发布/营销可一夜带来流量尖峰 | 更稳定 |
| 可靠性要求 | 延迟与可用性维持「体面标准」即可 | 处于营收路径上的任务关键软件，要求高可用与持续低延迟 |
| 优化优先级 | **边际成本 + 弹性/灵活性**优先 | **延迟 + 在线率（uptime）**优先，成本与规模是次要考量 |

合规会限制基础设施选型，尤其在受监管行业，三项必查（p32–p33）：
- **[[数据主权]]（Data sovereignty）**：GPU 所在地理区域是否允许接收用户数据？
- **用户隐私（User privacy）**：模型输入与输出是否保持私密与安全？
- **监管合规（Regulatory compliance）**：自己与底层服务商是否满足全部相关法规？

> [!tip] 组织协作（p33）
> 推理工程师必须与**安全、法务专家**协作来确保基础设施合规；这是纯技术指标之外的硬约束。

### 1.3 Model Selection（p33）

在硬件、[[运行时]]、优化、架构全部相同的前提下，**参数更少的更小模型推理更快也更便宜**。因此模型性能优化中最重要的决定不是推理引擎或推测算法，而是**一开始就选哪个模型**（p33）。

> [!note] 两阶段相反的建议（p33）
> - **早期迭代**：直接用现成按 token 付费 API 调前沿模型，如 Kimi、DeepSeek，甚至闭源的 GPT、Gemini；在达到 PMF 之前，不值得花时间或金钱自建推理。
> - **规模化时**：反过来——找到或造出**足够聪明以完成任务的最小、最易运行模型**。原文指出很多时候这仍会是**万亿参数级前沿模型**，但永远值得检查更小、更便宜、更快的模型能否胜任。

> [!warning] 架构选择会锁死优化空间（p33）
> 推理引擎对不同模型架构的支持深度不一。应优先选用**流行模型架构**，以保证性能工具链的广泛支持；小众架构可能拿不到成熟内核与引擎优化。

#### 1.3.1 Model Evaluation（p33）

[[模型评估]]（evals）= 系统性地度量模型智能。原文称「高置信度的模型评估是推理工程的前提」，它有两个作用（p33–p34）：

1. **把时间花对地方**：在投入让模型变快之前，先确认模型有用。
2. **建立基线**：部分性能优化有降低模型质量的风险，必须有基线可比。

> [!warning] 基准分数不等于产品能力（p34）
> MMLU、SWE-bench 等标准智能基准适合**初筛候选模型**，但已趋于饱和甚至被「刷榜」。Goodhart's Law：「when a measure becomes a target, it ceases to be a good measure」——前沿实验室有强烈动机在每次发布时刷新世界纪录。比总分更好的整体智能信号是**两两胜负的 Elo 评分**，但仍**没有任何东西能替代直接测量模型在自己的应用上的表现**。

三条实用评估建议（p34）：
- **Look at your data**：用自己对产品与问题空间的直觉核对 eval 结果。
- **Be precise**：明确模型必须解决的最难问题，把评估集中在那里。
- **Use tools**：不要在 AI 工程这一基础问题上重复造轮子（工具与延伸阅读见 Appendix B，p231 起）。

#### 1.3.2 Fine-Tuning for Domain-Specific Quality（p34）

[[微调]] = 取一个预训练基础模型，通过引入新数据把它适配到特定用例（p34）。

> [!note] 微调改变什么（p34–p35）
> 图 1.2 的核心结论：**微调改变模型权重的值，但保持整体架构不变**。如果能把一个小模型微调到通过[[模型评估]]，达成[[延迟]]与成本目标就会容易得多。

**Text-to-SQL 案例**（p35）：通用编程模型擅长写 SQL，但体量达**数千亿参数**；SQL 是约束性较强的语言，对只需「自然语言 → SQL 查询」的应用，**仅几十亿参数**的微调小模型就能在该特定任务上达到同等表现。

> [!warning] 别把极端案例当通例（p35）
> 原文明确说 Text-to-SQL 是**极端例子**，多数领域做不到如此悬殊的模型缩小。可复制的前提是三件事同时具备：**边界清晰的领域 + 强有力的评估准则 + 高质量标注数据**。

> [!info] 建议复习原书图表：第 35 页 - 图 1.2
> 该页有图注、语料无图像内容。图注核心结论：微调只改变权重数值，不改变整体模型架构（p35）。

#### 1.3.3 Distillation（p35）

[[蒸馏]]的目标：以更小的体积保留大模型的大部分智能（p35）。

| 对比项 | 在合成数据上[[微调]] | [[蒸馏]]（Distillation） |
|---|---|---|
| 教师信号 | 输入—输出对（最终答案） | 教师模型的**真实概率分布** |
| 学到什么 | 在特定领域做得更好 | 模仿大模型的行为——**好的和坏的都学** |
| 现实使用 | 广泛 | 明显少于微调 |

> [!warning] 为什么大厂的小模型通常不是蒸馏来的（p36）
> 前沿实验室发布同一家族的不同尺寸模型时，小模型一般**不是**从大模型蒸馏，而是**独立训练**，以免大模型的偏差人为限制小模型上限。只有当实验室只训练了大模型时，蒸馏才是让该模型更易用的手段；且蒸馏会一并继承教师的缺陷。

**实证案例（p36–p37）**：**2025 年 1 月**，开放模型研究机构 DeepSeek 发布当时旗舰推理模型 **DeepSeek-R1**，因体量达 **671B 参数**，同时在当时最流行的开放架构 **Llama 3** 与 **Qwen 2.5** 上发布了蒸馏版本。这些蒸馏模型表现出与 R1 相似的推理行为，智能基准分数更差，但体积相对较小且能直接复用 Llama / Qwen 架构已有的性能优化工作。截至成书，DeepSeek-R1 蒸馏模型仍是 Hugging Face 上最流行的蒸馏模型之一，同列的还有 Whisper 音频转录的蒸馏版与部分图像生成模型蒸馏版。

> [!info] 建议复习原书图表：第 36 页 - 图 1.3
> 该页有图注、语料无图像内容。图注核心结论：蒸馏把一个大模型的行为保留到更小、更高效的模型中（p36）。

### 1.4 Measuring Latency and Throughput（p37）

LLM 最常用的两个性能指标是 [[TTFT]] 与 [[TPS]]（多模态专属指标见 Chapter 6，p153 起）（p37）：

| 指标 | 定义 | 物理归因 | 方向 |
|---|---|---|---|
| Time to first token (TTFT) | 流式输出下，用户多久看到第一个输出 token | 基于**计算受限（compute-bound）的 prefill** | Lower TTFT == better latency |
| Tokens per second (TPS) | 首 token 生成后，用户每秒收到多少 token | 基于**带宽受限（bandwidth-bound）的 decode** | Higher TPS == better latency |

> [!warning] TPS 是有歧义的缩写（p37）
> TPS 既可指**延迟指标**（单用户每秒 token 数），也可指**吞吐指标**（整个推理服务每秒 token 数）；多数人默认用作单用户延迟指标。需要精确时改用下列三词：
> - **Perceived TPS**：首 token 后单用户实测每秒 token 数（[[延迟]]）。
> - **Total TPS**：推理服务每秒生成的 token 总数（[[吞吐量]]）。
> - **Inter-token latency (ITL)**：相邻 token 之间的时间；ITL 为 **10 毫秒 = 每用户每秒 100 tokens**：
>
> $$\text{Perceived TPS} = \frac{1000\,\text{ms}}{\text{ITL}\,(\text{ms})} = \frac{1000}{10} = 100\ \text{tokens/s/user}$$

> [!note] 何时不用 TTFT/TPS（p38）
> TTFT/TPS 主要面向输出流式传给用户的聊天机器人等场景；对[[智能体]]的工具调用等请求，token 单独看没有意义，应直接测**总响应时间**。

> [!info] 建议复习原书图表：第 38 页 - 图 1.4
> 该页有图注、语料无图像内容。图注核心结论：TTFT 是生成第一个 token 的时间，TPS 衡量后续 token 的生成速度——两者的瓶颈阶段不同（p38）。

#### 1.4.1 Latency Percentiles（p38）

直接看平均值（mean）TTFT 或 TPS 是天真做法：LLM 总响应时间通常呈**右偏分布**，大多数集中在众数附近，但离群值会显著更长；「十次里有一次要几秒」足以破坏用户体验与信任，因此推理工程师用[[延迟百分位]]度量（p38–p39）。

| 百分位 | 含义 | 原文解释 |
|---|---|---|
| P50 | Median latency（中位数） | 1 in every 2 requests is slower |
| P90 | 90th percentile latency | 1 in every 10 requests is slower |
| P95 | 95th percentile latency | 1 in every 20 requests is slower |
| P99 | 99th percentile latency | 1 in every 100 requests is slower |

> [!warning] 均值会被右偏尾部抬高（p38）
> 图 1.5 的核心结论：**平均延迟通常高于 P50 延迟**，因为推理时间的右偏分布存在离群值。因此压低平均值不等于体验稳定；好的性能工作还要专门压低 **P90 / P99**，换取更可靠的体验（p39）。

> [!info] 建议复习原书图表：第 38 页 - 图 1.5
> 该页有图注、语料无图像内容。图注核心结论：右偏分布下的离群值使 mean latency 一般高于 P50，这正是不该只看均值的原因（p38）。

#### 1.4.2 End-to-End Metrics（p39）

另一组关键区分：**仅推理时间**（on-GPU 生成 token 所需时间）vs **[[端到端延迟]]**（还计入网络延迟与排队时间）（p39）。

| 指标口径 | 回答的问题 |
|---|---|
| Inference-only（推理时间） | 模型性能优化做得有多有效 |
| End-to-end（端到端） | 用户实际感知应用有多快 |

> [!note] 故障定位规则（p39）
> 当**推理时间很快而端到端很慢**时，应把注意力转向**基础设施**（排队、路由、网络），而不是继续做模型性能优化。两种口径都有价值，不可互相替代。

> [!info] 建议复习原书图表：第 40 页 - 第 1.4.2 节末尾图像页
> 该页为图表/截图，语料无文字层。上下文：p39 完成「推理时间 vs 端到端指标」的对比并给出按指标定位瓶颈的判据，随后 Chapter 1 结束；此页无文字层可提炼。

#### 复习检查清单

- [ ] 1. 优化前必须明确哪五项约束？为什么原文主张早期用现成 API、需求清晰后再做专属部署？
- [ ] 2. 共享推理的三条优点与三条缺点分别是什么？转向专属部署的三个理由是什么？
- [ ] 3. 1.2.1 表格中的 8 类 AI 原生应用各自的关键考量是什么？举出 Agents、Chat、Completion、Moderation 四类的对应考量。
- [ ] 4. 在线与离线推理的优化目标有何不同？原文列举的三类离线负载是什么？为什么 Whisper 适合拆成两个部署？
- [ ] 5. 消费者应用与 B2B 应用在优化优先级上的差异是什么？合规方面必须核查哪三点？
- [ ] 6. 为什么原文说「模型选择是模型性能优化中最重要的决定」？早期与规模化阶段的选择策略如何相反？
- [ ] 7. 模型评估的两个作用是什么？为何 MMLU / SWE-bench 不适合作为最终判据？Goodhart's Law 如何解释刷榜？
- [ ] 8. 微调与蒸馏在训练信号与学到内容上的本质区别是什么？DeepSeek-R1 蒸馏模型的参数规模、底座架构与基准表现如何？
- [ ] 9. TTFT 与 TPS 分别对应哪个推理阶段？Perceived TPS、Total TPS、ITL 如何区分？P50/P90/P95/P99 各表示多久有一次请求更慢？推理快而端到端慢时该查哪一层？

## Chapter 2: Models（p41）

> [!abstract] 本章主线（p41–p71）
> 本章回答[[推理工程]]的两个底层问题：**模型内部到底在算什么**（神经网络 → Transformer → LLM/图像/视频生成机制），以及**为什么不同阶段会撞上不同硬件瓶颈**（[[算术强度]] vs [[Roofline模型]]）。全章结论可收束为三句话：LLM [[预填充与解码]]的 prefill 是计算受限、decode 是内存带宽受限；图像/视频生成的迭代去噪是计算受限；[[注意力机制]]在两条路上都是最贵的操作，因此必须靠 [[FlashAttention]]、[[PagedAttention]] 与复杂度更低的注意力变体来优化（p63、p69–p71）。

> [!warning] 页码口径（p41–p94 通用）
> 目录与正文页眉使用**原书印刷页码**，本笔记标题与正文一律标注 **PDF 物理页码 pXX**，二者偏移固定为 **+2**（如印刷 p41 = PDF p43，印刷 p89 = PDF p91）。查原书时须做换算。

> [!tip] 复习定位（p41、p43）
> 2.4 节的「H100 989 teraFLOPS / 3.35 TB/s → 295 ops:byte」与「d=128、N=4096 → 算术强度 62」是全书最重要的一组推导，务必能独立复算；3.2 节各代 GPU 的显存/带宽/算力表则要与 2.4 节的瓶颈判据对照记忆。

> [!info] 建议复习原书图表：第 42 页 - Chapter 2 章节分隔/图像页
> 该页为图表/截图，语料无文字层。上下文：p41 是 Chapter 2 标题页，p43 起进入「Models」导言（神经网络简史与两类 Transformer 生成范式）；此页无文字层可提炼。

### 2.1 Neural Networks（p44）

> [!note] 神经网络的基本构件（p44）
> - **节点（node / neuron）**：一个短程序，接收输入、乘权重、加偏置、返回结果。
> - **层（layer）**：同层节点彼此独立，层与层之间才存在连接；前一层输出 = 后一层输入，隐藏层的输出称为 **hidden states**（内部表示）。LLM 背后的网络有**几十到几百层**。
> - **三类层**：Input layer（接收输入）、Hidden layers（迭代变换）、Output layer（给出预测）。
> - **维度直觉**：文本的内部表示会**升维**到数百/数千个数以编码语义；图像模型的内部表示会把数百万像素**降维**到可管理规模（p45）。
> - **Encoder / Decoder**：Encoder 把文本或图像编码为含语义的内部表示；Decoder 用内部表示生成输出。网络可组合成单个模型或顺序流水线（p45）。

| 架构取向 | 代表模型 | 说明（p46） |
|---|---|---|
| Decoder-only | 现代 LLM | 当今主流 |
| Encoder-only | BERT 系文本嵌入模型 | 如今较少见 |
| Encoder-decoder | Whisper（音频转录） | Encoder 处理音频输入，Decoder 生成文本 token |

> [!info] 建议复习原书图表：第 45 页 - 图 2.1
> 该页为图表/截图，语料无文字层。图注写明：多层神经网络由一个输入层、多个隐藏层和一个输出层组成；结合 p44 正文，核心结论是「连接发生在层间，隐藏层输出即 hidden states」。

#### 2.1.1 Linear Layers and Matmul（p46）

> [!note] 线性层 = 矩阵乘法 + 偏置（p46）
> 神经网络中最核心的操作是 **matmul（矩阵乘法）**：输入向量乘权重矩阵得到输出向量；线性层是最简单的 matmul 形式：
>
> $$y = xW + b$$
>
> 其中 $x$ 为输入向量、$W$ 为权重矩阵、$b$ 为偏置向量、$y$ 为输出向量。某一线性层的权重只占生成式模型总权重的一小部分，矩阵中各元素在训练阶段确定。

> [!info] 建议复习原书图表：第 46 页 - 图 2.2
> 该页为公式/示意图截图，语料无文字层。图注写明：在线性层中，输出向量 $y$ 是输入向量 $x$ 与权重矩阵 $W$ 的乘积再加偏置向量 $b$；据此复述上式，具体排版请核原书。

#### 2.1.2 Activation Functions（p46）

> [!note] 为什么必须要有非线性（p46–p47）
> [[矩阵乘法]]可组合：向量连续乘两个矩阵等价于乘这两个矩阵的乘积：
>
> $$(xW_1)W_2 = x(W_1W_2)$$
>
> 若多层全是线性层，整个网络会**塌缩成单层**，参数与深度失去意义。因此层间插入**非线性且（基本）可微**的[[激活函数]]：非线性阻止塌缩，可微性支持反向传播。

> [!info] 建议复习原书图表：第 47 页 - 图 2.3
> 该页为公式截图，语料无文字层。图注写明：两层对应的两个 matmul 方程因线性可组合性而塌缩；上下文即上文 $(xW_1)W_2 = x(W_1W_2)$。

> [!note] 推理中常见的激活函数（p47）
> - **[[ReLU]]（Rectified Linear Unit）**：$f(x)=\max(0,x)$——大于 0 返回自身，否则返回 0。
> - 其他：**SiLU、Swish**（因形似 Nike logo 得名）、**SwiGLU**；大多把负值映射到 0 或接近 0，正值基本保持不变。
> - 共同优点：运行快、易训练（大部分取值有梯度）、打破线性以支持多层网络。

> [!warning] 别把「可微」当成「处处可微」（p47）
> 原文措辞是 differentiable or **mostly-differentiable**——ReLU 在 0 点不可微，但绝大多数点有梯度，因此够用。

> [!info] 建议复习原书图表：第 48 页 - 图 2.4
> 该页为函数曲线截图，语料无文字层。图注写明：ReLU 一类激活函数用于在多层神经网络中打破线性；核心结论是「负值截断为 0、正值保留」的非线性形状。

### 2.2 LLM Inference Mechanics（p48）

> [!note] [[自回归生成]]与分词（p48–p49）
> LLM 每次基于此前所有 token **逐个**生成新 token。token 是语言模型的原子单位，现代 LLM 使用 **subword tokenization**：常见词与标点各占一个 token，生僻词被拆成多个 token。分词器只是字符串与数字 token 的简单映射，**不需要神经网络**；vocabulary 是该映射的完整集合。
>
> - 多数模型词表 **超过 100,000 个 token**；语音合成等模态会扩展词表以表示音频波形等信息。
> - **越高效的切分（同样文本所需 token 越少），端到端推理越快**（p49）。

> [!info] 建议复习原书图表：第 48 页 - 图 2.5
> 该页为分词示意截图，语料无文字层。图注写明：subword 分词对常见词和标点每类用一个 token，生僻词拆成多个 token。

> [!note] 输入序列与 step zero（p49）
> 推理涉及的 token 序列有 2–3 段：**Input**（prompt、chat、context、functions 等）、**Reasoning**（推理模型可选的 thinking 中间序列）、**Output**（回答）。三者合计受 **context window** 限制，请求还可用 `max_tokens` 进一步限制输出长度。多轮对话角色、工具函数签名、多模态输入须经**[[聊天模板]]（chat template）**拼成单一序列——各模型模板有细微差异，推理引擎必须正确实现；**应用 chat template 后对输入分词是推理的第 0 步**。

> [!note] [[预填充与解码]]两阶段与采样参数（p49–p51）
> | 阶段 | 做什么 | 对应指标 | 瓶颈（p65） |
> |---|---|---|---|
> | Prefill（预填充） | 并行处理整个输入序列，计算每个输入 token 的注意力并写入 [[KV缓存]] | TTFT | 计算受限 |
> | Decode（解码） | 逐 token 自回归前向传播，产出 logits 并采样 | TPS | 内存受限 |
>
> 输出层产生长度等于词表大小的 **logits 向量**，归一化后即各 token 概率；再按归一化概率加权随机抽样。推理参数：
>
> | 参数 | 作用时机 | 效果 |
> |---|---|---|
> | Temperature | 归一化**前**调整 logits | 越低越确定 |
> | Top-k | 归一化**后**取概率最高的 k 个并重归一化 | 限制候选集 |
> | Top-p | 归一化**后**取概率和达 p 的最小 token 集合 | 动态候选集 |
>
> `temperature=0` 或 `top-k=1` 使选择**确定性**（总选最高概率 token）。结构化输出（如 JSON）还可用 **logit biasing** 在每次前向传播后约束输出，这是工具调用等能力的关键；循环直到生成 **stop token**，或触及 context window / `max_tokens`（p51）。

> [!info] 建议复习原书图表：第 50 页 - 图 2.6
> 该页为流程截图，语料无文字层。图注写明：一次 decode pass 为词表中每个 token 生成一个 logit，再把 logits 归一化为百分比；对应 p50 正文的采样流程。

> [!warning] 词表向量不是 token（p50）
> 神经网络输出的是 logits 向量，必须经过归一化与采样才变成 token；「一次前向 = 一个 token」是常见简化说法，严格说是「一次前向 = 一个 logits 向量」。

#### 2.2.1 LLM Architecture（p51）

> [!note] config.json 与架构命名（p51–p52）
> Hugging Face 上每个 LLM 都带 `config.json`，用几十行描述模型架构。同一架构下可有：不同**尺寸**（Llama 8B / 70B）、不同**变体**（base / instruct 共享架构）、无限**微调**（LoRA 只改行为不改架构）。架构决定运行时与推理引擎支持：同一架构的优化可复用到其他变体（p52）。
>
> 解析 `Qwen3MoeForCausalLM`：
>
> | 片段 | 含义 |
> |---|---|
> | `Qwen` | 模型家族/品牌 |
> | `3` | 家族内架构大版本 |
> | `MoE` | [[MoE]]（见 2.2.4） |
> | `CausalLM` | 因果语言模型 |
>
> **Causal LM** 依据此前 token 预测下一个 token；与之相对的是 **masked LM**（同时看左右上下文填空）。当今所有生成式 LLM 都是 causal LM（p52）。除架构名外，`config.json` 还给出各层与流转向量的维度和性质。

#### 2.2.2 Transformer Blocks（p52）

> [!note] LLM 主体的三段式结构（p52–p53）
> | 组成部分 | 角色 |
> |---|---|
> | Embedding layer | 输入层，把 token 转为嵌入向量 |
> | Transformer blocks | 隐藏层，几十到上百个块，产生预测 |
> | Output layer（LMHead） | 把隐藏状态转为词表大小的 logits 向量 |
>
> Transformer block 内含三类子层：**attention、feed-forward neural network（FFN，多层感知机）、normalization**（p53）。
>
> - **权重占比**：线性子层（FFN）占 LLM 可训练权重的**绝大部分**，注意力子层**第二大**；归一化与激活函数只占「四舍五入误差」量级（p53）。
> - **推理复杂度**：线性子层虽最大，但推理时**更复杂的是注意力**（p54）。

> [!info] 建议复习原书图表：第 53 页 - 图 2.7
> 该页为架构图截图，语料无文字层。图注写明：Transformer block 图改编自 Vaswani et al. (2017)《Attention Is All You Need》；结合正文，核心结论是块由 attention、FFN、normalization 子层构成。

#### 2.2.3 Attention（p54）

> [!note] [[缩放点积注意力]]与 Q/K/V（p54–p55）
> 注意力让 token 与序列中其他 token 建立关系（例：「I decided to write a book because I thought it would be easy, but it was actually hard」中 `it` 指代写书）。标准形式是 **scaled dot-product attention**：
>
> $$\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
>
> - **Q（queries）**：正在生成/更新的 token 的嵌入表示。
> - **K（keys）**：所有此前 token 的表示。
> - **V（values）**：所有此前 token 计算出的注意力值。
>
> **[[多头注意力]]**：注意力子层由多个并行 head 组成，每个 head 是一次注意力运算，可关注主谓一致、共指消解等不同关系（p54）。

> [!info] 建议复习原书图表：第 54 页 - 图 2.8
> 该页为公式截图，语料无文字层。图注写明：注意力方程改编自 Dao et al. (2022)《FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness》；上式按标准缩放点积注意力复述，具体排版请核原书。

| 类型 | Q / K / V 来源 | 使用场景（p55） |
|---|---|---|
| Self-attention | 全部来自同一序列 | LLM（配 causal mask 防止「偷看」未来 token） |
| Cross-attention | Q 来自不同序列，K/V 来自另一序列 | 图像生成与多模态（生成中的图像 ↔ 文本 prompt） |

> [!warning] 「二次复杂度」与「线性时间」并不矛盾（p55）
> 注意力本身要关联当前 token 与每个历史 token，是**序列长度的二次方程**（$O(N^2)$）；但借助 [[KV缓存]] 存储此前 token 的 K/V、避免逐步重算，decode 阶段在实践中变为**线性时间**。KV cache 在 prefill 建立、decode 中读取并更新，默认驻留 GPU 显存（细节见 5.3 节）。

#### 2.2.4 Mixture of Experts Models（p55）

> [!note] [[MoE]]：在线性层引入稀疏性（p55–p56）
> 网络密度由层间连接数决定：稠密网络保留更多信息，稀疏网络计算与内存开销更低。MoE 不用单个巨大矩阵，而是用**数百个小矩阵（experts）**，把每个输入路由到少数专家（称为**激活专家**）。
>
> **原文实例 Qwen3-235B-A22B**：总参数 **235B**，每请求激活 **22B**；有 **128 个 experts**，router（LLM 内的小模型）在**每一层、为每个生成 token** 选择 **8 个**专家，共 **94 层**（p55–p56）。

> [!warning] 单请求稀疏 ≠ 批处理稀疏（p56）
> MoE 因激活参数少而非常适合**单请求本地推理**；但在生产服务器的 **batched inference** 中，不同请求激活不同专家，**除非通过大规模[[专家并行]]（5.4.2）实现稀疏，否则任一时刻几乎所有模型参数都会被激活**——不要把「22B active」直接当成批量吞吐下的算力账单。

> [!note] 适用规模与并行方式（p56）
> - MoE 在 **100B+** 大模型中尤其流行，也有 **20–30B** 的小 MoE。
> - MoE 解锁 **[[专家并行]]（Expert Parallelism）**，支撑大模型在多 GPU 上的高吞吐推理。
> - **<32B**（尤其 **<8B**）用传统稠密架构更高效；表格填充等领域专用模型收益也不大，因为整个模型实际上就相当于一个专家。

> [!info] 建议复习原书图表：第 56 页 - 图 2.9
> 该页为架构图截图，语料无文字层。图注写明：MoE 架构同时包含分片（sharding）与复制（replicating）以利用多 GPU 推理。

### 2.3 Image Generation Inference Mechanics（p57）

> [!note] 图像生成是多模型流水线，不是单体模型（p57）
> 2022 年夏 Midjourney（闭源）与 Stable Diffusion（开源）相继发布。基础模型的三大组件：
>
> | 组件 | 作用 |
> |---|---|
> | Text encoder | 把文本 prompt 转为图像模型可理解的指令 |
> | Denoising model | 核心，从噪声迭代到符合 prompt 的图像 |
> | Variational Autoencoder (VAE) | 把输出从 latent space 转换回 pixel space |
>
> 流水线之外常挂 **LoRAs**（轻量微调，改风格/提质量）与 **ControlNets**（轮廓/边缘约束形状与配色），社区用 **ComfyUI** 组装复杂流水线并替换组件（p57）。

> [!note] [[潜在空间]]与迭代[[迭代去噪]]（p57–p58）
> 普通 HD 图像为 **1024×1024**（远超一百万像素）；因去噪模型需对整图并行计算注意力，直接在像素空间不可行。潜在空间是低维表示，一张图可能只需 **128×128**，约为对应像素空间总数值的 **1%**。整个图像生成流水线都在潜在空间运行：先初始化为随机噪声，再按 prompt 经多步去噪，**每一步更新整个 latent space**（与 LLM 逐 token 处理相反）。多数模型需 **30–50 步**生成高质量图像（p58）。

> [!info] 建议复习原书图表：第 58 页 - 图 2.10
> 该页为扩散过程截图，语料无文字层。图注写明：扩散模型从噪声迭代生成图像，通常 30–50 步。

> [!warning] 步数 ≠ 前向传播次数（p58）
> 去噪的**每一步内跑两次前向传播**：一次带条件（文本 prompt），一次不带条件，再按 **guidance scale** 合并结果。因此 **50 步图像生成实际是 100 次前向传播**，这也解释了为何图像模型被归为计算受限。

| 推理参数 | 作用（p58） |
|---|---|
| Prompt | 描述期望图像 |
| Negative prompt | 单独描述不希望出现的风格/物体 |
| Number of steps | 速度与质量权衡，多数模型 30–50 |
| Guidance scale | 控制创造力 vs prompt 遵循度，原文称「整数，一般约 4」 |
| Image size | 从固定分辨率与宽高比菜单中选择 |

#### 2.3.1 Image Generation Model Architecture（p59）

> [!note] [[扩散Transformer]]与 SDXL 流水线（p59）
> 图像生成模型基于 **diffusion transformers**：与 LLM Transformer 很相似，但处理的是图像数据而非离散 token 的嵌入。训练时图像以 **2×2 或 4×4 像素的重叠 patch** 输入并嵌入潜在空间；推理方向相反，最后才由 latent 转回像素。**SDXL** 含两个去噪扩散模型：**base**（纯噪声 → 连贯图像）与 **refiner**（补细节、保 prompt 遵循度）。

> [!info] 建议复习原书图表：第 59 页 - 图 2.11
> 该页为流水线架构图截图，语料无文字层。图注写明：SDXL 架构流水线改编自 Podell et al. (2023)《SDXL: Improving Latent Diffusion Models for High-Resolution Image Synthesis》。

| 组件 | SDXL (2023) | Qwen Image (2025)（p60） |
|---|---|---|
| Text encoder | CLIP-based model | Qwen 2.5 VL (7B) |
| Denoiser | <4B parameters | 20B parameters |
| VAE | Single encoding | Dual encoding |

> [!note] 能力跃升的来源（p60）
> 现代模型在 prompt 遵循、人脸/手部细节、可读文字渲染、图生图上的提升，来自**把文本编码器从极小 NLP 模型换成完整 LLM**、**去噪器参数扩大约五倍**以及更复杂的流水线；代价是资源消耗更大，不能只靠硬件进步。

> [!warning] 原文数字口径的小张力（p60）
> 表格写 SDXL denoiser `<4B`、Qwen Image `20B`，紧跟一句「increasing parameter counts on denoisers by a factor of five」；按 `<4B → 20B` 实为 **>5 倍**。复习时理解为「约 5 倍量级」，不要误记为精确 5 倍。

> [!note] 融合 LLM 架构的新方向（p60）
> 「任何能 tokenize 的东西都能用 LLM 建模」。扩散模型只能固定输出尺寸、生成一张图需**最多 100 次前向传播**；LLM 自回归可输出变长结果，且**单次前向就生成一个 token**。HunyuanImage-3.0 等采用 LLM 式图像生成架构，把内建文本理解带进图像生成。

#### 2.3.2 Few-Step Image Generation Models（p61）

> [!note] [[少步数图像生成]]：少步而非快步（p61）
> 既然 30–50 次去噪最耗时，就训练**用 8 步或更少**生成高分辨率图像：开箱即**快 80–90%**，但**输出质量明显下降**。两条主路径：
>
> 1. **Latent consistency**：训练模型直接预测目标 latent 图像向量，并重复预测 **2–4 次**以提升质量。
> 2. **Distillation**：用对抗蒸馏和/或渐进蒸馏，让小模型在更少推理步内模仿大模型。
>
> 如今**蒸馏更常见**（FLUX、Qwen Image 发布后社区都会做蒸馏版）。适合实时生成滤镜等对延迟敏感、质量可让步的场景。

#### 2.3.3 Video Generation（p61）

> [!note] 视频生成的规模与三维 latent（p61–p62）
> 架构与图像生成相似但更大：**参数多 3–5 倍**，**潜在空间编码的信息多 10–100 倍**。
>
> - **早期逐帧（framewise）**：先生成首帧，再逐帧续写；致命问题是**误差累积**，小瑕疵逐帧放大，视频迅速崩坏（p62）。
> - **现代做法**：整个视频驻留潜在空间，每次去噪步统一修改；**每帧 attend 其他所有帧**并在每次前向中更新。图像 latent 是二维 **X、Y**，视频 latent 是三维 **X、Y、T（时间）**。
> - **约束**：视频长度固定（现代模型仅生成数秒），瓶颈是算力——即便最新 GPU，对巨型 latent 做注意力也要**每生成 1 秒视频耗数秒推理**；总步数与图像模型相近（约 **50 步**），通常 **batch size = 1**，即**整个 8 GPU 节点服务单个请求**（p62）。

| LLMs（Late 2023） | Video gen models（Late 2025）（p62） |
|---|---|
| High TTFT, Low TPS | Slow generation times |
| Frequent hallucinations | Unrealistic physics |
| Maxed out Ampere GPUs | Max out Blackwell GPUs |
| Limited context windows | Short video outputs |

> [!note] 自回归回到视频（p63）
> 新方向如 **Self Forcing**：结合全局质量视角与迭代生成，避免纯逐帧的误差累积。给视频模型加入自回归成分可部分缓解注意力瓶颈，但注意力仍是最重要、最昂贵的推理组件；3D 物体生成（XYZ 而非 XYT）、世界模型亦属同一活跃领域。

### 2.4 Calculating Inference Bottlenecks（p63）

> [!note] GPU 的两大资源与三类典型瓶颈（p63）
> | 资源 | 度量 |
> |---|---|
> | Compute | 每秒浮点运算数（FLOPS） |
> | Memory bandwidth | 每秒搬运字节数（GB/s 或 TB/s） |
>
> 理想状态是两者同时满载；现实中的瓶颈是一方饱和、另一方空转。**诊断瓶颈是优化第一步**：若受内存带宽限制，再怎么优化算力也无用，反之亦然（p63）。
>
> | 场景 | 瓶颈 |
> |---|---|
> | LLM prefill（构造 KV cache） | Compute bound |
> | LLM decode（生成 token） | Memory bound |
> | Image / video generation | Compute bound |
>
> **Batching** 能缓解 decode：同一内存流量下处理更多请求、做更多计算，从而提高算术强度（p64）。

#### 2.4.1 Ops: Byte Ratio and Arithmetic Intensity（p64）

> [!note] 硬件侧：ops:byte ratio（p64）
> 以 **H100 FP16** 为例：**989 teraFLOPS dense** 对 **3.35 TB/s** 带宽：
>
> $$\text{ops:byte} = \frac{989\times 10^{12}\ \text{FLOP/s}}{3.35\times 10^{12}\ \text{B/s}} \approx 295\ \text{FLOP/byte}$$
>
> 即 FP16 推理要在 H100 上完全平衡，算法必须**每访问 1 字节内存做 295 次浮点运算**。

> [!info] 建议复习原书图表：第 64 页 - 图 2.12
> 该页为公式截图，语料无文字层。上下文：正文定义算术强度（arithmetic intensity / operational intensity）为「单个函数或算法的工作量 ÷ 内存流量」，而 ops:byte 是每秒尺度；据此写作 $\text{Arithmetic Intensity}=\frac{\text{总计算次数}}{\text{总内存字节数}}$，具体排版请核原书。

> [!note] [[Roofline模型]]判据（p64–p65）
> [[算术强度]]把性能对带宽上限（斜线）与算力上限（水平线）作图，得到 roofline：
>
> | 判据 | 命中的天花板 | 结论 |
> |---|---|---|
> | 算术强度 **>** 硬件 ops:byte | 水平性能天花板 | **Compute bound（计算受限）** |
> | 算术强度 **<** 硬件 ops:byte | 斜线带宽天花板 | **Memory bound（内存受限）** |
>
> 找瓶颈的方法：计算系统中**最昂贵计算**的算术强度（推理中典型是注意力），与硬件 ops:byte 比较（p65）。

> [!info] 建议复习原书图表：第 65 页 - 图 2.13
> 该页为 roofline 曲线截图，语料无文字层。图注写明：roofline 图展示随算术强度变化，瓶颈如何从内存受限切换到计算受限；判据即上表。

> [!warning] 算力口径必须对齐（p64、p77–p78）
> 295 用的是 **FP16 dense** 的 989 teraFLOPS；若拿 FP8 dense（1,979 teraFLOPS）或 sparse 规格去比 3.35 TB/s，ops:byte 会完全不同。比较硬件或做 roofline 判定时，精度与稀疏性必须一致。

#### 2.4.2 LLM Inference Bottlenecks（p65）

> [!note] 两阶段的算术强度直觉（p65–p66）
> - **Prefill**：模型权重**只加载一次**，随后输入矩阵与注意力矩阵做一系列大矩阵乘法——计算量远大于单次内存读取，**算术强度高 → compute bound**；决定 **TTFT**。
> - **Decode**：**每生成一个 token 都要重新加载全部模型权重**，而计算只是便宜得多的向量-矩阵乘——相对权重加载量，浮点运算很少，**算术强度低 → memory bound**；决定 **TPS**。
> - 两阶段最贵的操作都是注意力，其精确算术强度取决于模型维度、head 数、序列长度与注意力实现（p66）。

> [!note] 精确算例：标准注意力（d=128、N=4096、FP16）（p66–p68）
> 三步注意力算法（按上下文给出的矩阵名与「load → compute → store」模式复述，原图无文字层）：
>
> ```text
> S = Q K^T
> P = softmax(S)
> O = P V
> ```
>
> | 符号 | 尺寸 | 说明（p67） |
> |---|---|---|
> | N | 4096 | 序列长度 |
> | d | 128 | 注意力头维度 |
> | Q, K, V | 4096×128（N×d） | 三个输入矩阵 |
> | S, P | 4096×4096（N×N） | 约 **32 MiB**（FP16 每值 2 字节，类比一张高分辨率 RAW DSLR 照片） |
> | O | 4096×128（N×d） | 输出矩阵 |
>
> 每步「从内存加载 → 计算 → 写回内存」，下表按原文给出的矩阵尺寸与 FP16 2 字节口径推算（图 2.15 无文字层；推算结果与原文结论 62 一致）：
>
> | 步骤 | 读 | 写 | 计算量 |
> |---|---|---|---|
> | S = QK^T | Q、K：$2Nd$ | S：$N^2$ | $2N^2d$ |
> | P = softmax(S) | S：$N^2$ | P：$N^2$ | 约 $3N^2$（softmax 近似） |
> | O = PV | P：$N^2$，V：$Nd$ | O：$Nd$ | $2N^2d$ |
> | **合计** | $4Nd+4N^2$（读写合计，元素数） | | $4N^2d+3N^2$ |
>
> 内存流量 $=2\times(4\times4096\times128+4\times4096^2)=138{,}412{,}032$ 字节 ≈ 132 MiB；计算量 $\approx 8.64\times10^9$ ops；故
>
> $$\text{Arithmetic Intensity}=\frac{8.64\times10^9}{1.384\times10^8}\approx 62$$
>
> **62 ≪ H100 的 295 ops:byte ⇒ 内存受限**。原文强调：精确数字随模型、序列长度、硬件而变，这只是建立直觉的学术练习，并非工程师日常任务（p68）。

> [!info] 建议复习原书图表：第 66 页 - 图 2.14
> 该页为算法截图，语料无文字层。图注写明：标准注意力实现改编自 Dao et al. (2022)《FlashAttention》；上下文说明该算法共 3 行，每行都遵循「加载 → 计算 → 存回」，上述伪代码据此复述。

> [!info] 建议复习原书图表：第 67 页 - 图 2.15 与图 2.16
> 该页为表格/公式截图，语料无文字层。上下文：图 2.15 列出标准注意力各步的读写与计算量，图 2.16 把「所有读 + 所有写」求和得到总内存流量；上表与合计式按上下文参数推算，请核原书排版。

> [!info] 建议复习原书图表：第 68 页 - 图 2.17 与图 2.18
> 该页为公式截图，语料无文字层。上下文：图 2.17 对三步计算量求和，图 2.18 用「总工作量 ÷ 内存流量」得算术强度；原文给出的最终数值为 **62**（远低于 H100 的 295），与上文推算一致。

> [!warning] 原文算例的维度与「decode 逐 token」存在张力（p66–p67）
> 正文称此例为「a decode step」，且用 prefill/decode 的区别解释算术强度；但给出的矩阵维度是 $Q,K,V=N\times d$、$S,P=N\times N$（$N=4096$），即**整个序列并行计算**，与前文「decode 生成 tokens one at a time」（p66）及[[KV缓存]]下单步仅一个新 token 的 $Q$ 不符。结论「decode 内存受限」仍成立，但**不要把 62 当作单 token decode 的精确算术强度**；这是原文内部的口径不一致。

#### 2.4.3 Image Generation Inference Bottlenecks（p69）

> [!note] 媒体生成为何是计算受限（p69）
> 图像/视频模型相对较小——参数量约为前沿语言模型的 **1/10**——但注意力同样计算密集。它们使用[[迭代去噪]]而非自回归 token 生成：与 LLM prefill 一样，**一次前向就考虑潜在空间中整个图像/视频对象**，因此同样是 **compute bound**。对应优化技术见 6.5、6.6 节。

### 2.5 Optimizing Attention（p69）

> [!note] 两条优化路线（p69–p70）
> 基础注意力实现效率低下：中间矩阵 $S$、$P$ 在一步末尾写回显存，下一步又立刻读出（p69）。两条路线：
>
> | 路线 | 做法 | 复杂度 | 质量影响 |
> |---|---|---|---|
> | Implementation improvements（实现改进） | 手写高性能 kernel，更高效地用内存与计算 | 仍是 $O(N^2)$ | **无损（lossless）** |
> | New algorithms（新算法） | 改变注意力本身的时间/空间复杂度 | 优于二次 | 通常以质量换复杂度（训练可缓解） |

> [!warning] 原文笔误（p69）
> 「In one Compute step」为 `In one step` 的排版/识别异常；语义指注意力三步中的单步结束即写回 $S$ 或 $P$。

> [!note] [[FlashAttention]] 与 [[PagedAttention]]（p70）
> - **FlashAttention**：最著名的实现系列，用**数万行代码**写成针对特定 GPU 的**手工融合 kernel**（H100 版与 B200 版代码不同）；核心是**消除多余的内存读写**、按 GPU 能力精排注意力算法。对 **LLM prefill、视频生成等计算受限操作尤其有用**。
> - **PagedAttention**：针对 [[KV缓存]] 迅速膨胀、占满显存且读取耗时的问题，把 KV cache 切分为可通过**查找表（lookup table）**访问的块（pages），从而允许**碎片化显存存储**，不再要求一整块连续内存。
> - 两者都**没有改变注意力是二次算法**的事实。

> [!note] 改变复杂度的注意力变体（p70–p71）
> | 变体 | 机制 |
> |---|---|
> | [[滑动窗口注意力]]（Sliding window） | 只对前 $w$ 个 token 计算，复杂度 $O(N^2)\to O(Nw)$，$w$ 常为 **8K–32K** |
> | Gated attention | 训练中引入的各类门控层，对某些上下文块按块长线性近似注意力 |
> | Linear attention | 用线性时间算法替换二次 softmax 方程以近似注意力 |
> | Compressed attention | 周期压缩较早上下文，注意力同时看压缩上下文与未压缩近邻 token |
> | Multi-latent attention | 在低维潜在空间近似注意力 |
>
> 直觉：相邻 token 相互影响更大。**训练时**就采用 sliding window 等技术的模型，在推理用同样技术时能保持质量（p71）。

> [!note] 绕开 Transformer：[[Mamba]] 与混合架构（p71）
> **Mamba** 是选择性状态空间模型（selective state-space model），用**循环状态更新**替代自注意力，实现序列长度线性扩展。混合模型把 Mamba 式 SSM 块与 Transformer 块混用；纯 SSM 应用仍有限，但混合架构在开放模型中愈发流行，例如 **NVIDIA Nemotron 3 Nano**。

> [!warning] 注意力优化极其敏感（p69）
> 每个 token 依赖所有此前 token，注意力中的**微小误差会快速累积**；因此任何近似算法都要靠训练配合与质量验证，不能把「更快」直接等价于「可用」。

> [!info] 建议复习原书图表：第 72 页 - Chapter 2 末尾图像页
> 该页为图表/截图，语料无文字层。上下文：p69–p71 已完成 2.5 节（FlashAttention、PagedAttention、五类注意力变体与 Mamba 混合架构），随后 p73 进入 Chapter 3: Hardware；此页无文字层可提炼。

#### 复习检查清单

- [ ] 1. 2.1 节中节点、层、hidden states 的关系是什么？文本与图像的内部表示在维度变化上有何相反趋势？
- [ ] 2. 为什么纯线性层会塌缩成单层？写出矩阵可组合式，并说明[[激活函数]]需同时满足哪两个性质；ReLU 的定义是什么？
- [ ] 3. 分词器为什么不需要神经网络？subword 分词如何影响端到端推理速度？词表规模通常是多少？
- [ ] 4. 推理的第 0 步是什么？输入/推理/输出三段序列与 context window、`max_tokens` 是什么关系？
- [ ] 5. 对比 prefill 与 decode 的定义、对应指标（TTFT / TPS）与瓶颈；Temperature、Top-k、Top-p 各自在归一化前还是后生效？如何做到确定性输出？
- [ ] 6. 如何解析 `Qwen3MoeForCausalLM`？Causal LM 与 Masked LM 的区别是什么？同一架构下尺寸、变体、LoRA 微调分别改变什么？
- [ ] 7. LLM 主体的三层结构是什么？FFN 与注意力在权重占比和推理复杂度上分别排第几？
- [ ] 8. 写出缩放点积注意力公式并解释 Q/K/V；self-attention 与 cross-attention 的差别及各自使用场景是什么？
- [ ] 9. 为什么注意力既是 $O(N^2)$ 又在 decode 中呈线性？[[KV缓存]]在哪一阶段建立、驻留何处？
- [ ] 10. Qwen3-235B-A22B 的总参数、激活参数、专家数、每 token 每层选中专家数、层数分别是多少？为什么批处理下 MoE 可能几乎激活全部参数？
- [ ] 11. 图像生成基础模型的三大组件是什么？为何必须在潜在空间工作？1024×1024 像素对应怎样的 latent 尺寸与比例？
- [ ] 12. 30–50 步去噪为何对应最多 100 次前向传播？guidance scale 的作用是什么？SDXL 的 base/refiner 各负责什么？
- [ ] 13. 对比 SDXL 与 Qwen Image 的 text encoder / denoiser / VAE；少步数模型的两种训练路径与速度-质量代价是什么？
- [ ] 14. 视频生成相比图像生成的参数量、潜在信息量、latent 维度增幅各是多少？逐帧法的致命问题与 8 GPU 单请求的原因是什么？
- [ ] 15. 用 H100 FP16 的 989 teraFLOPS 与 3.35 TB/s 算出 ops:byte；写出[[Roofline模型]]的 compute/memory bound 判据。
- [ ] 16. 复算 d=128、N=4096、FP16 标准注意力的算术强度为何约为 62，并说明原文该算例与「decode 逐 token」之间的口径矛盾。
- [ ] 17. [[FlashAttention]] 与 [[PagedAttention]] 分别解决什么问题？为什么二者都不改变二次复杂度？列出 2.5 节的五种注意力变体及 sliding window 的 $w$ 范围。

## Chapter 3: Hardware（p73）

> [!abstract] 本章主线（p73–p93）
> 本章把第 2 章的瓶颈判据落到具体硅片与部署形态：**算力求 prefill/图像视频，带宽求 decode，显存容量求能装下模型与 KV cache**（p78–p79）。随后按代际展开 Hopper → Ada Lovelace → Blackwell → Rubin 的规格与特性，再讲云实例的多 GPU 互连（NVLink/NVSwitch/InfiniBand）与 [[MIG]] 切分、非 NVIDIA 加速器，以及桌面/移动[[本地推理]]。

> [!tip] 复习定位（p73、p75）
> 把 3.2 节四张规格表（H100/H200、L4/L40、B200/B300）与 2.4.1 的 ops:byte 判据连起来记：H200 相对 H100 是「同算力、更高带宽与显存」，专治 decode；L40 无 NVLink；B200/B300 是计算与显存的双重跃升。

> [!info] 建议复习原书图表：第 74 页 - Chapter 3 章节分隔/图像页
> 该页为图表/截图，语料无文字层。上下文：p73 是 Chapter 3 标题页，p75 起进入「Hardware」导言（GPU 三类市场形态与云/自建/气隙三种使用模式）；此页无文字层可提炼。

### 3.1 GPU Architecture（p76）

> [!note] GPU 是吞吐机器（p75–p76）
> CPU 擅长复杂的**顺序执行**，GPU 擅长对**数千个独立数据做同一简单操作**。AI 推理本质是一串向量与矩阵乘法，天然契合 GPU。市场上三类 GPU（p75）：
>
> | 类型 | 定位 | 原文示例 |
> |---|---|---|
> | Datacenter GPUs | 机架式互联的高性能 GPU | NVIDIA B200 |
> | Workstation GPUs | 专业工作流单机桌面卡 | NVIDIA RTX Pro 6000 |
> | Personal computing GPUs | 日常桌面卡 | NVIDIA GeForce RTX 5090 |
>
> 数据中心 GPU（如 B200）不仅单体性能最高，更关键的是**高带宽 GPU 间互连、标准化配置、全球数百万片可得**。三种使用模式：**Cloud**（AWS/GCP 等超大规模云或 Coreweave/Nebius 等 neocloud）、**On-premise**（自建自控数据中心）、**Air-gapped**（需物理接触机器才能运行推理）（p75–p76）。

#### 3.1.1 Compute（p76）

> [!note] SM 与三类计算单元（p76–p77）
> GPU 的基本单位是 **Streaming Multiprocessor（SM）**，每个 SM 含多个 core：
>
> | 单元 | 处理对象 |
> |---|---|
> | CUDA Core | 标量（单个数字） |
> | [[张量核心]]（Tensor Core） | 向量与矩阵 |
> | Special Function Unit (SFU) | `sin`、`cos`、`log` 等特定数学运算 |
>
> 推理算力应看 **[[张量核心]]**：SFU 对 softmax 必不可少，但 [[张量核心]] 负责 **Matrix Multiply and Accumulate（MMA）**，即推理的基础指令。MMA 的「accumulate」是把 $A\times B$ 的乘积加到基矩阵 $C$ 得到 $D$：
>
> $$D = A \times B + C$$
>
> 线程（thread）概念与 CPU 类似，但 GPU 有**数万到数十万**并发线程，可单时钟周期切换任务（p77）。算力单位 FLOPS，数据中心 GPU 达 teraFLOPS / petaFLOPS。

> [!info] 建议复习原书图表：第 77 页 - 图 3.1
> 该页为 MMA 示意图截图，语料无文字层。图注写明：MMA 将矩阵 A 乘矩阵 B、加矩阵 C，结果存为矩阵 D；对应上式。

| 规格口径 | 含义（p77） |
|---|---|
| Dense | 张量每个元素都参与时的原始浮点算力 |
| Sparse | 2:4 结构化稀疏（**50% 为 0**）时 [[张量核心]] 可跳过乘 0；常为 dense 的 2 倍，但**并非总是** |

> [!warning] 选型必须看 dense 与同精度（p77–p78）
> 默认推理是 **dense**，查规格表务必取「without sparsity」的 FLOPS；且**精度每减半，FLOPS 大致翻倍**（16-bit 1 petaFLOPS → 8-bit 2 petaFLOPS），跨 GPU 比较必须对齐精度。prefill 与图像/视频生成计算受限，选 FLOPS 更高的卡。

#### 3.1.2 Memory and Caches（p78）

> [!note] VRAM、[[HBM]] 与三级缓存（p78–p79）
> - **VRAM**：板载高速内存，现以 **HBM3 / HBM3e / HBM4**（高带宽内存）形态加装，容量数十到数百 GB。
> - **DRAM vs SRAM**：DRAM 是片外通用内存（GB 级）；SRAM 是片内更快更贵内存（KB/MB 级）。VRAM 属 DRAM，片内缓存属 SRAM。
>
> | 缓存层级 | 范围 |
> |---|---|
> | L0 | 单个[[张量核心]]的指令缓存 |
> | L1 | 每个 SM 的共享内存 |
> | L2 | 跨 SM 的全局缓存 |
>
> **H100 具体数字**：每 SM **256 KB L1**，全芯片 **50 MB L2**。VRAM 带宽衡量 GPU core 与 VRAM 间的峰值传输率，决定 VRAM 向缓存层级供数的速度（p78）。

> [!info] 建议复习原书图表：第 79 页 - 图 3.2
> 该页为 GPU 结构图截图，语料无文字层。图注写明：GPU 有多个 SM，每个 SM 含多个[[张量核心]]；L1 位于 SM 内，L2 共享。

> [!note] 显存预算与带宽选型（p79）
> - **50% 余量法则**：VRAM 需容纳**模型权重 + 至少 50% 余量给 [[KV缓存]]**；长上下文、大 batch、视频生成需更多。权重装不下直接 **OOM**；余量不足则推理变慢或 OOM 崩溃。
> - **带宽决定 decode**：低到中等 batch 下 LLM decode 受内存带宽限制；想提高 TPS 应选更高带宽的卡，例如 **H200 而非 H100**（4.8 vs 3.35 TB/s，见 3.2.1）。

### 3.2 GPU Architecture Generations（p79）

> [!note] 命名规则与代际版图（p79–p81）
> 硬件迭代慢：架构定稿到出货有数年提前期，因此新架构发布时其设计目标对应的模型能力往往已落后于当下。随着推理成为主导负载，新架构开始引入**面向推理的特性**。型号名 = **字母（架构代际）+ 数字（代内型号）**：H100 直接替代 A100，H200 是同代更大卡，之后被 B200 接替；数字越大一般越大、越强、越贵，字母则承载代际意义。1998 年起 NVIDIA 以著名科学家命名架构（p80）。
>
> | 时期 | 架构与代表型号 | 定位（p81） |
> |---|---|---|
> | 遗留/低流量 | Turing (T4)、Ampere (A10, A100) | 偶见于低流量或老系统 |
> | 低成本小模型 | Lovelace (L4, L40) | 低成本推理 |
> | 主力 | Hopper (H100, H200)、Blackwell (B200, B300) | 低精度[[张量核心]]、高带宽显存、推理特性 |
> | 未来 | Rubin (2026)、Feynman (2028) | 更强性能 |

> [!info] 建议复习原书图表：第 80 页 - 图 3.1（原文图号重复）
> 该页为架构命名时间线截图，语料无文字层。图注写明：展示 2017 至已公布未来架构的 NVIDIA GPU 架构命名；上下文说明 1998 年起以科学家命名、每 1–2 年发布一代。

> [!warning] 原文图号重复（p77 与 p80）
> p77 的 MMA 示意图与 p80 的架构命名时间线**都标为「Figure 3.1」**，属原书编号重复。引用时须带页码区分。

#### 3.2.1 Hopper GPUs（p81）

| GPU | FP8 compute (dense) | Memory | Bandwidth（p81） |
|---|---|---|---|
| H100 | 1,979 teraFLOPS | 80 GB | 3.35 TB/s |
| H200 | 1,979 teraFLOPS | 141 GB | 4.8 TB/s |

> [!note] [[Hopper]] 的关键推理特性（p81–p82）
> 以海军少将 Grace Hopper 命名，**2022 年 3 月**随 H100 首发。引入 **FP8**（8 位浮点）：FP8 [[张量核心]] 速度是 FP16 的 **2 倍**，搬运 FP8 数据只需**一半内存带宽**（但不线性转化为 2 倍端到端性能，见 5.1 节）。同时引入**第四代[[张量核心]]**、更多更快的 SM，以及动态规划指令、thread block clusters、distributed shared memory 等 kernel 工具。
>
> **FlashAttention 3** 利用 Hopper 新增的**异步数据传输与执行**特性提升注意力性能与显存效率。H100/H200 至今广泛使用：足够新（性能强）+ 足够成熟（生态与 kernel 优化完善）+ 尺寸贴合常见多模态负载（p82）。

> [!warning] H100 的两套算力数字（p64 vs p81）
> 2.4.1 用 **FP16 dense 989 teraFLOPS** 得 295 ops:byte；3.2.1 表格给的是 **FP8 dense 1,979 teraFLOPS**。二者正好 2 倍关系，均正确但精度不同，切勿混用。

#### 3.2.2 Ada Lovelace GPUs（p82）

| GPU | FP8 compute (dense) | Memory | Bandwidth（p82） |
|---|---|---|---|
| L4 | 242 teraFLOPS | 24 GB | 300 GB/s |
| L40 | 362 teraFLOPS | 48 GB | 864 GB/s |

> [!note] [[Ada Lovelace]]：Hopper 的图形向对照，而非继任者（p82）
> 以第一位计算机程序员命名，首发仅比 Hopper **晚 6 个月**，同样支持 FP8 推理。但 Lovelace **更偏图形**，且**不支持 NVLink**——这是重大限制：8 卡 Hopper/Blackwell 节点靠高带宽互连做高效并行，Lovelace 只能单卡使用或走 Pipeline Parallelism 等低效并行方式。L4 适合文本嵌入、计算机视觉等小模型低成本推理；L40 一般不是好选择，同等显存占用下 [[MIG]] 切分的 H100 算力与带宽高得多。

#### 3.2.3 Blackwell GPUs（p83）

| GPU | FP8 compute (dense) | Memory | Bandwidth（p83） |
|---|---|---|---|
| B200 | ~5 petaFLOPS | 192 GB | Up to 8 TB/s |
| B300 | ~5 petaFLOPS | 288 GB | Up to 8 TB/s |

> [!note] [[Blackwell]]：FP4 与异步流水线（p83）
> 以数学家 David Blackwell 命名，**2024 年 11 月**随 B200 发布，后有 B300（B100 存在但推理中不常见）。在 Hopper 的 FP8 之上引入 **FP4**（4 位浮点）及 **MXFP8、MXFP4、NVFP4** 微缩放格式以更好保真（见 5.1 节）。扩展 Hopper 异步编程范式，增加 tensor memory 与 global memory 间加载/存储能力；**FlashAttention 4** 重度依赖异步流水线中的 **tiling 加载、计算与写入**。B200/B300 是当下 LLM 与视频生成等重负载的「新黄金标准」，软件支持、优化 kernel 与供货已陆续到位。

#### 3.2.4 Rubin GPUs（p83）

> [!note] [[Rubin]] 与 Feynman（p83–p84）
> 以天文学家 Vera Rubin 命名，**2026 年**发布，是 NVIDIA 下一代 GPU 架构。两大要点：
>
> 1. 采用 **HBM4**，升级自前几代的 HBM3 / HBM3e，直接利好 [[HBM]] 带宽受限的 LLM decode（p84）。
> 2. 引入独立的 **CPX 芯片**，专为 LLM prefill 等计算受限任务设计，将纳入 NVIDIA 面向大流量推理的机架级系统（p84）。
>
> 其后 **Feynman** 定于 **2028 年**，细节尚少，预计支持更大更强芯片与更快内存架构（p81、p84）。

> [!warning] 别为「纸面架构」提前下结论（p83）
> 原文明确提醒：新架构发布后需约一年才能被全行业软件栈充分吃透，**务必等真实业务负载的 benchmark 再评判**，不要仅凭发布会规格选型。

#### 3.2.5 Grace and Vera CPUs（p84）

> [!note] CPU-GPU 互连为何影响推理（p84–p85）
> NVIDIA 自研 ARM 架构 CPU，与 GPU 集成在 **GH200、GB200** 等 superchip 上；「G」即 Grace（Grace Hopper）。对推理真正重要的是 **NVLink Chip to Chip**：CPU 与 GPU 内存间**双向高达 900 GB/s**，比 PCIe 等标准 CPU-GPU 连接快数倍。由此可把 **LoRA 微调权重、历史调用的 [[KV缓存]]** 卸载到远大于显存的 CPU 内存，并以高带宽快速取回（p85）。Rubin 架构上由 **Vera CPU**（以 Vera Rubin 命名）取代 Hopper/Blackwell 系统上的 Grace CPU。

> [!warning] 原文笔误：「NVIDIA Grace GPUs」（p84）
> 正文写「NVIDIA Grace GPUs have overall strong compute performance」，但同段与标题均为 **Grace CPUs**（Grace 是 ARM CPU 而非 GPU），此处按 Grace CPU 理解。

> [!info] 建议复习原书图表：第 84 页 - 图 3.3
> 该页为互连带宽对比图截图，语料无文字层。图注写明：Grace CPU 与 GPU 之间的互连带宽高于标准 CPU；结合正文核心数字为 NVLink C2C 双向最高 900 GB/s。

### 3.3 Instances（p85）

> [!note] 云上 GPU 分配的原子单位是 instance（p85）
> 一台 instance 即一台虚拟机，包含六类资源：
>
> | 组成 | 说明 |
> |---|---|
> | GPUs (device) | 一枚或多枚执行推理的 GPU |
> | CPUs (host) | 通用计算 |
> | Memory (host memory) | 传统 RAM |
> | Storage | 加载/存放大文件的磁盘 |
> | Networking | 到数据中心及公网的物理网络 |
> | Interconnect | GPU 间与节点间的物理连接（用于多 GPU） |
>
> 不仅云厂商之间配置不同，**同一型号 GPU 也可能有形态差异**：A100 有 PCIe 与 SXM 两种形态，多数 A100 推理跑 SXM，因**SXM 内存带宽比 PCIe 高 5%**。配置实例时任何组件都可能成为瓶颈或故障点（p85–p86）。

#### 3.3.1 Multi-GPU Instances（p86）

> [!note] Node、[[NVLink]]、[[NVSwitch]] 与 [[InfiniBand]]（p86–p88）
> 大模型（如 DeepSeek）或视频生成常需 2、4、8 甚至更多 GPU。**标准单位 node = 8 枚 GPU**（如 B200 node = 8×B200）。节点内两套互连：
>
> | 互连 | 拓扑 | 带宽 |
> |---|---|---|
> | [[NVLink]] | GPU 间一对一 | Blackwell **1800 GB/s**，Hopper **900 GB/s** |
> | [[NVSwitch]] | 架在 NVLink 之上，节点内 all-to-all | 协调节点内全部 GPU |
> | [[InfiniBand]] | 节点到节点的标准互连 | 每 NIC 最高 **400 Gb/s** |
> | Ethernet | 与 InfiniBand 竞争 | 每 NIC 最高 **100 Gb/s** |
>
> 2019 年 NVIDIA 收购制造 InfiniBand 的 Mellanox。多节点超过 8 卡时须核查云商是否提供 InfiniBand 及其带宽——并非所有云商、所有 GPU 都配（p86–p87）。

> [!note] 机架级系统（p87）
> - **NVL72 GB200**：整机架 **72 枚 Blackwell GPU + 36 枚 Grace CPU**，为超大模型的超高流量服务提供巨大吞吐。
> - **NVIDIA Vera Rubin NVL 144 CPX**：下一代，配备 Vera CPU、Rubin GPU 与新的 Rubin CPX。
> - 多 GPU/多节点系统要牢记**相对带宽**：[[NVLink]] 比 [[InfiniBand]] 快一个数量级，因此在成为瓶颈前能承载远多的数据；5.4、5.5 节的并行与分离式部署正是围绕此拓扑设计（p88）。

> [!info] 建议复习原书图表：第 87 页 - 图 3.4
> 该页为互连拓扑图截图，语料无文字层。图注写明：[[NVLink]]、[[NVSwitch]] 与 [[InfiniBand]] 协同实现 GPU 间通信；结合正文即「节点内高速 all-to-all、节点间 InfiniBand」。

#### 3.3.2 Multi-Instance GPUs（p88）

> [!note] [[MIG]]：把「太大」的卡切给小模型（p88–p89）
> 反向问题：H100/B200 跑几十亿参数的小模型时利用率极低。[[MIG]]（Multi-Instance GPU）是 **A100、H100、H200、B200** 等大卡的硬件级能力，最多可拆成 **7 份**，每份同时获得 CPU、RAM、存储等资源以组成完整 instance。
>
> - **H100 切分**：**8 个 memory slice + 7 个 compute slice**（p88）。
> - **3-slice 实例**：约 **3/7 算力**，最多访问**一半 VRAM 即 40 GB**，并约占底层 H100 配套 CPU 核、CPU 内存、存储与网络带宽的一半（p89）。
> - **为什么是 7 而不是 2 的幂**：compute slice 由 SM 组成，SM 数往往不是 2 的干净倍数——**SXM H100 有 132 个 SM**，因此切成 7 个等大计算片，余下 SM 闲置。
> - **例子**：Orpheus TTS（**3B 参数**）用两个 MIG 实例有时比整卡单实例更高效。

> [!info] 建议复习原书图表：第 88 页 - 图 3.5
> 该页为 MIG 切分示意截图，语料无文字层。图注写明：H100 有 8 个 memory slice 与 7 个 compute slice 用于组装 MIG instance。

> [!warning] 3/7 算力 ≠ 3/7 显存（p89）
> 3-slice 的算力约 **3/7**，但显存上限是**一半（40 GB）**、CPU/内存/存储/网络也约**一半**——算力与内存资源并不按同一比例切分。

### 3.4 Other Datacenter Accelerator Options（p89）

> [!note] 非 NVIDIA 数据中心加速器清单（p89–p90）
> | Company | Stage | Flagship Product |
> |---|---|---|
> | AMD | Public | MI350 GPU：数据中心 GPU，在 AMD 自有软件栈上规格有竞争力 |
> | AWS | Public | Inferentia 与 Trainium：分别专为推理与训练打造的芯片 |
> | Cerebras | Startup | WSE-3：晶圆级芯片，极高内存带宽以消除 decode 瓶颈 |
> | Etched | Startup | Sohu：面向 Transformer 架构的 ASIC |
> | Furiosa | Startup | RNGD：面向张量收缩（tensor contraction）的低功耗加速器 |
> | Google | Public | TPU：面向推理与训练的 AI 专用 ASIC |
> | Groq | Startup | LPU：可组合语言处理单元，依赖 [[HBM]] 之外的 **SRAM** 获得高内存带宽 |
> | Qualcomm | Public | Cloud AI 100 Ultra：原文称「由多个低功耗移动 GPU 组成的全尺寸 GPU」 |
> | Sambanova | Startup | RDU：可重构数据流单元，大内存分配面向万亿参数模型 |

| 押注方向 | 代表厂商（p90） |
|---|---|
| 内存带宽（拉高 LLM TPS） | Cerebras、Groq（超高带宽内存加速 decode） |
| 功耗效率（降低运营成本） | Furiosa、Qualcomm |
| 平台集成（云 + 闭源模型深度绑定） | Amazon、Google |

> [!warning] 共同的三大门槛（p90）
> 1. **Software**：没有 CUDA，就要为自家硬件重建整个推理栈；2. **Manufacturing**：制造人类最复杂的工业品；3. **Distribution**：造出芯片后还要装机上线形成可用产能。此外，Qualcomm Cloud AI 100 Ultra 的「full-sized GPU composed of multiple power-efficient mobile GPUs」为原文原话表述，复习时按「低功耗多核推理加速器」理解即可，不必把它等同于通用 GPU。

### 3.5 Local Inference（p91）

> [!note] [[本地推理]]的四利四弊（p91）
> 又称 edge inference / client-side inference / on-device inference，直接在终端用户设备运行模型，而非集中式服务器。
>
> | 四大优势 | 四大弱点 |
> |---|---|
> | Zero network latency：省下数十甚至数百毫秒 | Hardware capabilities：高端消费级桌面卡也只及数据中心卡一小部分 |
> | Independence：不依赖网络，不受服务器拥堵/宕机影响 | Thermal constraints：散热弱于数据中心，进一步限制速度/功耗 |
> | Improved privacy：用户数据不离开设备 | Fragmented support matrix：软硬件组合无穷，标准化困难 |
> | Cost：开发方无需承担数据中心 GPU 成本，解锁新商业模式 | Battery life：推理负载迅速耗尽笔记本/手机电量 |
>
> 面向用户要考虑**中位用户设备往往更旧更弱**，而非发烧友的最新旗舰；本地推理正从实验走向生产，与开放模型社区紧密相连（p91–p92）。

#### 3.5.1 Desktop Inference（p92）

> [!note] 桌面推理：内存容量 vs 带宽的取舍（p92）
> 传统本地设备是装 1–2 张 NVIDIA/AMD 高端消费卡的工作站或游戏 PC，但研究者/发烧友只占桌面推理市场一小部分；**Apple 正成为桌面推理领导者**：自研 M 系列 CPU 与 GPU 共享**统一内存（unified memory）**，让 GPU 可访问远更大的内存，代价是速度较慢。
>
> | Hardware | NVIDIA RTX 5090 | Apple M3 Ultra |
> |---|---|---|
> | Memory | 32 GB | 512 GB |
> | Bandwidth | 1,792 GB/s | 819 GB/s |
> | Cost (full computer) | $5,000 | $10,000 |
>
> **结论**：RTX 5090 带宽约为 M3 Ultra 的 **2.2 倍**，而 M3 Ultra 内存容量是其 **16 倍**、整机价格 2 倍——这正对应「带宽决定 decode 速度、容量决定能装多大模型」（p92）。Chromebook 等低端机无法运行有意义的本地推理。

> [!note] 桌面生态与 [[MoE]] 顺风（p92–p93）
> 发烧友开源生态用 **Ollama、llama.cpp** 在高端个人硬件上跑**激进量化的 100B+ 参数模型**；MoE 的流行也是利好——单用户单请求只触碰部分总权重（p93）。图像生成靠 **ComfyUI** 组装多组件流水线；中等配置可跑小语言模型与语音；**WebLLM** 等浏览器推理库正推动跨平台普及。

#### 3.5.2 Mobile Inference（p93）

> [!note] 移动端工具链与能力边界（p93）
> 移动端本地推理目前占 on-device 负载的**大多数**，两大 OS 均提供官方工具：
>
> | 平台 | 工具 / 模型 |
> |---|---|
> | Android | Google **AI Edge SDK**、**ML Kit GenAI APIs**，对接 **Gemini Nano** 与开源 **Gemma** |
> | iOS | Apple **Foundation Models**、**Core ML** 框架，覆盖多模态 |
>
> 移动端算力与电池极其受限：**高端手机也难以运行超过 1–2B 参数的模型**。但**转写（transcription）、语音合成**等延迟敏感且模型够小的模态可实时运行；翻译等离散任务可由小型微调模型在端侧完成。

> [!tip] 终局是端云协同（p93）
> 原文结论：推理的未来不是「本地 or 云端」，而是**两者协同**——小模型与快速查询跑在终端，重负载留在云端数据中心 GPU。复习时把这章的硬件选型（带宽/算力/显存/互连）与这一分工对应起来。

> [!info] 建议复习原书图表：第 94 页 - Chapter 3 末尾图像页
> 该页为图表/截图，语料无文字层。上下文：p93 完成 3.5.2 移动端推理与「端云协同」结论，Chapter 3 至此结束；此页无文字层可提炼。

#### 复习检查清单

- [ ] 1. GPU 的三种市场形态与三种数据中心使用模式分别是什么？为何数据中心 GPU 的关键不只是单体性能？
- [ ] 2. SM 内三类计算单元各处理什么？为何推理算力要看[[张量核心]]的 dense FLOPS？写出 MMA 公式并解释 sparse 2:4 与精度减半的口径陷阱。
- [ ] 3. VRAM 属于 DRAM 还是 SRAM？L0/L1/L2 各覆盖什么范围？H100 的 L1/L2 具体是多少？
- [ ] 4. 显存「50% 余量法则」是什么？权重不足与余量不足分别导致什么后果？为何提高 TPS 应选 H200 而非 H100？
- [ ] 5. GPU 型号命名中字母与数字各代表什么？列出书中 3–5 代主力架构及代表型号，以及 Rubin/Feynman 的年份。
- [ ] 6. 默出 Hopper 表（H100/H200 的 FP8 dense 算力、显存、带宽）与 Ada Lovelace 表（L4/L40）；为何 L40 通常不如 [[MIG]] 切分的 H100？
- [ ] 7. 默出 Blackwell 表（B200/B300 的 FP8 dense 算力、显存、带宽）；FP4 与 MXFP8/MXFP4/NVFP4 解决什么问题？FlashAttention 4 依赖什么机制？
- [ ] 8. Rubin 的 HBM4 与 CPX 分别针对哪类瓶颈？为什么原文要求等真实 benchmark 再评价新架构？
- [ ] 9. Grace CPU 的 NVLink C2C 双向带宽是多少？它如何帮助 LoRA 权重与 [[KV缓存]] 的卸载？Vera CPU 对应哪一代架构？
- [ ] 10. 云 instance 包含哪六类资源？A100 PCIe 与 SXM 的带宽差多少？
- [ ] 11. 一个 node 有几枚 GPU？[[NVLink]] 在 Hopper 与 Blackwell 上的带宽各是多少？[[NVSwitch]] 与 [[InfiniBand]] 各自负责哪一层通信？InfiniBand 与 Ethernet 每 NIC 上限是多少？
- [ ] 12. NVL72 GB200 与 Vera Rubin NVL 144 CPX 各自的配置是什么？为什么要注意 NVLink 与 InfiniBand 的相对带宽？
- [ ] 13. [[MIG]] 支持哪些卡、最多几片？H100 的 memory/compute slice 数与 SXM H100 的 SM 数是多少？3-slice 实例的算力与显存各是多少，对应什么例子？
- [ ] 14. 3.4 节表格中 AMD、AWS、Cerebras、Etched、Furiosa、Google、Groq、Qualcomm、SambaNova 的旗舰产品各是什么？非 NVIDIA 加速器的三条押注方向与三大共同门槛是什么？
- [ ] 15. [[本地推理]]的四项优势与四项弱点分别是什么？为什么不能以发烧友设备推断中位用户？
- [ ] 16. 对比 RTX 5090 与 M3 Ultra 的显存、带宽、整机价格，说明统一内存的意义；桌面端运行 100B+ 模型与 MoE 的关系是什么？
- [ ] 17. Android 与 iOS 各自提供哪些端侧推理工具与模型？手机参数规模上限是多少？哪些模态适合端侧？端云如何分工？

## Chapter 4: Software（p95）

> [!abstract] 本章主线（p95–p117）
> 硬件迭代以年为单位、软件迭代以天/周为单位，因此新模型的 day-zero 支持往往依赖 nightly 构建；NVIDIA 在推理市场的统治力很大程度来自从 [[CUDA]] 到 [[NVIDIA Dynamo]] 的完整软件栈（p97）。全章按**抽象层级由低到高**展开：CUDA（显式控制计算与显存）→ 深度学习框架与库（Python 中描述/编译网络）→ 推理引擎（面向常见架构的可配置高吞吐服务）→ Dynamo（跨引擎的大规模编排）。作者强调：今天的推理工程大多发生在高层，但**必须对相邻抽象层有清晰心智模型**，否则调参和排障都会失焦（p98）。

> [!warning] 页码口径（p95–p154 通用）
> 目录与正文页眉使用**原书印刷页码**，本笔记标题与正文一律标注 **PDF 物理页码 pXX**，二者偏移固定为 **+2**（如印刷 p95 = PDF p97，印刷 p120 = PDF p122，印刷 p150 = PDF p152）。查原书时须做换算。

> [!tip] 本章复习定位（p97–p98）
> 重点不是背 API，而是记住**每一层解决什么问题、代价是什么**：4.1 的 kernel 选择/融合解释「为什么快」，4.2 的文件格式与导出解释「模型怎么落地」，4.3 的三引擎对比表与 4.4 Dynamo 是部署选型核心，4.5 的压测与 profiler 是所有优化可验证的前提。

> [!info] 建议复习原书图表：第 96 页 - Chapter 4 章节分隔/空白页
> 该页为图表/截图，语料无文字层。上下文：p95 为 Chapter 4 标题页，p97 起进入「Software」导言（软件生态关键玩家与四层抽象）；此页无文字层可提炼。

**软件栈的关键玩家（p97）**

| 主体 | 在推理栈中的角色 |
|---|---|
| NVIDIA | 重投入自有（部分专有）软件生态，从 [[CUDA]] 一直到 [[NVIDIA Dynamo]] |
| Hugging Face | 维护所有开源模型的模型仓库，以及 [[Transformers]]、[[Diffusers]] |
| The Linux Foundation | 维护硬件无关项目，如 [[PyTorch]]、[[vLLM]] |
| LMSYS Org | 开发推理与评估的关键工具，最著名的是 [[SGLang]] |

**四层抽象（p97–p98）**

| 层级 | 能力 | 对应节 |
|---|---|---|
| [[CUDA]] | 直接与 GPU 通信，显式控制计算与内存 | 4.1 |
| 深度学习框架 | 在 CUDA 之上的 Python 抽象，用于训练、导出、运行网络 | 4.2 |
| 推理引擎 | 基于 PyTorch 的高度可配置推理，面向常见架构 | 4.3 |
| [[NVIDIA Dynamo]] | 位于推理引擎之上，支撑大规模部署 | 4.4 |

### 4.1 CUDA（p98）

> [!note] CUDA 的四个组成部分（p98）
> CUDA（Compute Unified Device Architecture，如今很少展开全称）是 NVIDIA 专有的 GPU 并行计算平台与编程模型，拆开看是四件事：
> - **[[CUDA Kernel]]**：用户定义的函数，在 GPU 上执行并行化代码。
> - **[[CUDA Graph]]**：由 kernel 及其他 GPU 操作构成的有向无环图（DAG），用于优化重复工作流。
> - **CUDA driver**：应用与 GPU 硬件之间的底层接口，管理内存与执行。
> - **CUDA runtime**：面向开发者的 API，负责启动 kernel 与管理内存。
>
> 关键辨析：**CUDA 不是编程语言**（p99）。通常用 C++ 等语言编写 CUDA 程序，再由 `nvcc` 一类编译器分别编译成 CPU 与 GPU 代码。看到「CUDA kernel」可直接替换为「一段为 NVIDIA GPU 写的代码」。

> [!info] 建议复习原书图表：第 99 页 - 图 4.1 Example CUDA kernel doubles each value in an array
> 该页为图表/截图，语料无文字层。上下文：正文提到「六行 C++ 代码」实现长度为 n 的数组逐元素乘 2，代码本体为截图。核心结论：CPU 上顺序线性执行，GPU 上可同时处理数千个元素，因此把算法思想转成 GPU 实现是推理工程的关键跃迁。

> [!warning] 算法简单 ≠ 实现简单（p99）
> 传统注意力算法用几十行代码即可表达，但数学上等价的 [[FlashAttention]] 为在特定 GPU 上更省显存地实现同一运算，需要**数万行代码**。写 CUDA kernel 把推理工程从「想算法」推向「想实现」；这也是为什么多数工程师应当做 **kernel 选择**而非手写 kernel（p100–p101）。

#### 4.1.1 CUDA Kernels for Inference（p100）

> [!note] 现成 kernel 的来源谱系（p100）
> 写 kernel 不必从零开始，BLAS（Basic Linear Algebra Subprograms）的规范可追溯到 1970 年代的 Fortran，是点积到矩阵乘等线性代数操作的集合。推理用到的是其 GPU 实现与上层模板库：

| 库 / 工具 | 定位与用途（p100） |
|---|---|
| [[cuBLAS]] | BLAS 的 CUDA 实现，提供预构建的线性代数 kernel；推理中最高频的是 **GEMM**（General Matrix-Matrix Multiplication），模型每个线性层都用到 |
| [[cuDNN]] | CUDA Deep Neural Network，提供神经网络原语 |
| [[CUTLASS]] | 模板库，提供编写高性能 kernel 的构建块；FlashAttention 3 即使用 CUTLASS |
| [[CuTe]] | 模板库，为较新架构引入 tiled tensor 操作的抽象 |
| [[FlashInfer]] | LLM 推理专用高性能 kernel 库，包含多种优化注意力 kernel 与融合采样函数 |

> [!note] 为什么还要自定义 GEMM（p100）
> GEMM 对推理过于关键，cuBLAS 虽是强起点，但仍可能需要更细粒度控制：针对不同**矩阵形状**或特定 **GPU 架构**编写不同 GEMM kernel。CUTLASS/CuTe 的价值在于「更高抽象层级 + 保持强性能」。

> [!tip] 复习建议（p100）
> 记住一条主线：`BLAS → cuBLAS/GEMM` 是底座，`CUTLASS/CuTe` 是造 kernel 的积木，`cuDNN/FlashInfer` 是面向神经网络与 LLM 的现成原语；面试/复习时能用「矩阵形状 + 硬件架构」解释为何 cuBLAS 并非总是最优。

#### 4.1.2 CUDA Kernel Selection（p100）

> [!note] kernel 选择为何重要（p100–p101）
> 大多数推理工程师**永远不需要自己写 kernel**，但从多个实现中挑出最优 kernel 是重要优化手段。kernel 实现高度专用：CUDA 暴露底层内存管理与并行 API，kernel 工程师常把**显存带宽、Tensor Core 数量与布局**等值硬编码进实现。

> [!warning] 硬件代际不兼容（p101）
> 为 **H100** 写的 kernel 很可能无法利用 **B200** 的新架构与更大显存；为 B200 写的 kernel 又可能与上一代 **Hopper** 向后不兼容。每代 GPU 都要投入大量工程工作把手写 kernel 移植到新架构并重新调优。

> [!note] 自动选择 vs 手动插入（p101）
> - **自动**：[[PyTorch]] 与 [[TensorRT-LLM]] 的编译步骤均包含自动 kernel 选择；框架与推理引擎为各种架构预置了 kernel。
> - **手动**：针对关键算法手动指定 kernel。典型例子是 DeepSeek 发布更新版 DeepSeek-V3 时同时开源的 [[DeepGEMM]]——为 **Hopper** 架构上 **FP8** 矩阵乘提供更高效 GEMM kernel；可将其作为插件替换特定维度矩阵乘的 cuBLAS 步骤。
> - **兼容代价**：若升级到 B200，必须换回原 kernel、等待 DeepGEMM 的 Blackwell 支持（出版时已支持），或自行移植。

#### 4.1.3 Reducing Memory Accesses with Kernel Fusion（p102）

> [!note] [[算子融合]] 的本质：消除一次内存往返（p102）
> 同一份数据上连续跑两个 kernel，会产生无谓的读/写。原文以 `multiply_by_2` 接 `multiply_by_3` 为例，输入 `[1, 2, 3]`：

```text
未融合（6 步）：
1. 从内存读输入向量 [1, 2, 3]
2. 执行 multiply_by_2
3. 把中间结果 [2, 4, 6] 写回内存
4. 再从内存读新输入 [2, 4, 6]
5. 执行 multiply_by_3
6. 把最终结果 [6, 12, 18] 写回内存

融合为 multiply_by_6（3 步）：
1. 从内存读输入向量 [1, 2, 3]
2. 执行 multiply_by_6
3. 把最终结果 [6, 12, 18] 写回内存
```

> 步骤 3、4 构成一次**不必要的内存往返**。decode 是 LLM 推理的**带宽受限（bandwidth-bound）**阶段，负担不起这种额外读写（p102）。

> [!note] 常见融合模式与实现方式（p102–p103）
> 实践中函数更复杂、数据重叠也不如此干净，但存在通用模式：**矩阵乘 + 偏置相加 + 激活函数**合并为一个 kernel。融合可自动也可手动：
> - **编译器自动融合**：识别简单融合机会并生成融合 kernel（如 `torch.compile`）。
> - **手写融合 kernel**：更复杂的算法如 [[FlashAttention]] 需要手写，推理时以插件形式使用。

> [!info] 建议复习原书图表：第 103 页 - 图 4.2 Kernel fusion reduces reads and writes between memory and compute within a GPU
> 该页为图表/截图，语料无文字层。图注与上下文给出的核心结论：把两个 kernel 合并为一个，减少 GPU 计算单元与显存之间的读写次数，直接省下 decode 阶段的带宽开销。

> [!warning] 别把融合当作万能（p103）
> 自动融合覆盖不到用插件引入的自定义 kernel；而手写融合 kernel 又与具体 GPU 架构绑定（见 4.1.2）。因此「融合」与「kernel 选择」是耦合的两个决策。

### 4.2 Deep Learning Frameworks and Libraries（p103）

> [!note] 框架层定位与三个候选（p103–p104）
> 框架与库是「直接写 CUDA」和「开箱即用推理引擎（如 vLLM）」之间的桥梁，训练与推理共用。过去几年 [[PyTorch]] 已成为该层明确领导者；另外两个仅简述：

| 框架 | 原文评价（p103） |
|---|---|
| [[PyTorch]] | 生成式 AI 训练与推理的事实标准，最初来自 Meta，现属 Linux Foundation |
| TensorFlow | Google 官方支持的端到端 ML 平台，2010 年代盛行，如今已失势 |
| JAX | 与非官方 Google 研究项目关联，接口更简洁、历史包袱少，但文档警告「expect sharp edges」 |

#### 4.2.1 PyTorch（p104）

> [!note] 训练与推理的双重能力（p104–p105）
> [[PyTorch]] 是用于描述张量操作的 Python 包。其 `autograd` 模块对任意可微函数**自动计算梯度**——定义计算图即得训练用梯度，这是训练侧的强大之处；同时它又能用 Python 写出 CPU/GPU 高性能推理代码，必要时插入 CUDA kernel 下沉到低层。推理侧的关键一步是**编译**：`torch.compile` 针对特定 GPU 执行自动 kernel 选择与 [[算子融合]]（p105）。

> [!info] 建议复习原书图表：第 104 页 - 图 4.3 A basic neural network in PyTorch
> 该页为图表/截图，语料无文字层。上下文：代码改编自 PyTorch 官方文档，正文指出其中可辨认出第 2 章讨论过的线性层与 ReLU 激活；具体代码排版请核原书。

> [!warning] `torch.compile` 的硬限制（p105）
> `torch.compile` **不能融合插件 kernel**，包括 [[DeepGEMM]]、[[FlashAttention]] 以及自定义 kernel。LLM 推理中大部分 kernel 是自定义 kernel，这直接限制了编译的收益。它更适合的场景是：**冷门/自定义架构**、以及**编译一长串轻量 kernel**。优化罕见架构时，常需把函数改写得更抽象（尤其是绕开 Python 特有语言特性）才能编译成功。

#### 4.2.2 Model File Formats（p105）

> [!note] 两大主流格式对比（p105–p106）
> 模型权重序列化的事实标准是 Hugging Face 创建的 [[safetensors]]，另一主流是 [[ONNX]]：

| 维度 | [[safetensors]] | [[ONNX]]（Open Neural Network Exchange） |
|---|---|---|
| 存什么 | **只存权重**，架构与权重分离 | **权重 + 模型执行图**打包在一起 |
| 安全性 | 只含 tensor 数据、不含可执行代码；替代 `bin` 等通用格式，避免反序列化时执行任意 Python 代码 | 与 PyTorch 深度集成，支持多种硬件 |
| 大模型的加载方式 | 数百 GB 权重拆成数十个 safetensors 文件，用 **memory mapping** 加载，无需一次分配全部内存，加载更快更安全 | 可移植性强，适合需要保存模型图的场景 |

> [!tip] 与后文呼应（p106、p126）
> 4.2.3 会说明工业界如何「只导出 safetensors 权重、跳过中间图表示」直接进推理引擎；5.1.1 会介绍本地/边缘量化分发常用的 [[GGUF]] 格式，不要与 safetensors 混淆。

#### 4.2.3 ONNX Runtime and TensorRT（p106）

> [!note] 两种高性能推理运行时对照（原文表格，p106）
> PyTorch 模型可导出为 ONNX 格式，由 ONNX Runtime 直接执行，或由 TensorRT 编译为高度优化的 engine。

| ONNX Runtime | TensorRT |
|---|---|
| Open source, associated with the Linux Foundation | Mix of proprietary and open components, built by NVIDIA |
| First-class exporter in the PyTorch ecosystem | Integrated with PyTorch via Torch-TensorRT |
| Supports many types of GPUs | NVIDIA GPUs only |

> [!warning] 导出不是无损透明的（p106–p107）
> ONNX/TensorRT 标准**不支持 PyTorch 中的全部数据结构、类型与操作**；导出过程能报出不支持项，但模型越复杂越棘手。原文例子是 DeepSeek V3 的 **Multi-Latent Attention（MLA）**：按 PyTorch 写法难以导出，而 transformers 架构整体足够简单，手工融合 kernel 反而可行。

> [!note] 行业正在分叉（p107）
> 如今越来越流行的做法是：对引擎支持的模型，**直接从 PyTorch 跳到 [[vLLM]] 或 [[TensorRT-LLM]]**，跳过中间表示，只以 safetensors 导出权重。[[ONNX Runtime]] 与 [[TensorRT]] 仍被广泛使用（TensorRT 尤其擅长图像/视频模型的开箱即用运行时），但产业正分化为「手写 PyTorch 代码的掌控力」与「预构建推理引擎的便利性」两端。

#### 4.2.4 Transformers and Diffusers（p107）

> [!note] 定位：参考实现而非生产服务（p107）
> Hugging Face 的 [[Transformers]] 与 [[Diffusers]] 构建在 PyTorch 之上，**并非为大规模生产推理设计**；它们提供的是供推理工程师学习与改造的**参考实现（reference implementations）**。

> [!tip] 该用什么、不该用什么（p107）
> - **值得用**：随模型发布的 `config.json`（含关键模型信息）、下载权重等 Hugging Face 工具函数；模型卡中的示例代码适合核对**精确的输入/输出规格**、本地推理与 notebook 实验。
> - **生产环境**：要么直接编写并编译 PyTorch 代码，要么使用生产级推理引擎（见 4.3）。

### 4.3 Inference Engines（p107）

> [!note] 三大竞争引擎与总体取舍（p107–p108）
> 市场上三大竞争推理引擎：[[vLLM]]、[[SGLang]]、[[TensorRT-LLM]]，为 LLM 及相似架构的其他模态提供良好开箱性能。**2025 年末**，vLLM 与 SGLang 分别通过 **vLLM Omni** 与 **SGLang Diffusion** 开始支持部分图像/视频生成模型；TensorRT-LLM **不支持**图像/视频生成（此类模型可用 TensorRT 或 PyTorch 直接运行，见 6.5）。

> 高层结论：**vLLM 与 SGLang 更通用、更易上手、新模型 day-zero 支持更多；TensorRT-LLM 学习曲线更陡，但通常性能最佳**（p108）。Baseten 三家都用，其中 TensorRT-LLM 用得最多，应按部署逐一选型。

| Engine | vLLM | SGLang | TensorRT-LLM |
|---|---|---|---|
| Performance | Good | Good | Best |
| Ease of use | Easy | Easy | Hard |
| Model support | Most | Most | Some |
| Hardware | GPU, TPU | NVIDIA, AMD | NVIDIA only |
| License | Apache 2.0 | Apache 2.0 | Apache 2.0 |

> [!note] 三引擎的共同基线（p108）
> 均开箱支持 **continuous batching**，并支持主要优化技术：**训练后量化（PTQ）、推测解码、前缀缓存、并行、分离（disaggregation）**。引擎的价值在于「用预优化组件做配置组合实验」，而不是反复重造实现。

#### 4.3.1 vLLM（p108）

> [!note] 背景与最大优势：覆盖最广（p108–p109）
> [[vLLM]] 在推理引擎中市场份额最大，出版时 GitHub star 数是 SGLang 与 TensorRT-LLM **之和的两倍**。2023 年夏首发，是三者中最早的，最初出自 UC Berkeley，现托管于 Linux Foundation 旗下 The PyTorch Project。
> - **硬件**：支持最多——NVIDIA、AMD、Intel GPU 以及 Google TPU。
> - **模型**：几乎所有开源 LLM 都做 day-zero 集成；通过 **vLLM Omni** 支持图像、音频、视频的输入与输出（多模态 Omni 模型）。
> - **开发体验**：围绕 `vllm serve` 命令，通过命令行 flag 传配置；可 `pip` 安装，也提供官方 Docker 镜像（预打包依赖、支持多硬件架构）。

> [!info] 建议复习原书图表：第 109 页 - 图 4.4 vLLM inference example on eight GPUs
> 该页为图表/截图，语料无文字层。上下文：紧接 `vllm serve` 命令的介绍，展示 8 GPU 上的 vLLM 推理示例；具体 flag 与参数不在文字层，**不要凭空补写命令**，请直接核对原书截图。

> [!warning] 表格与正文的硬件口径差异（p108 vs p109）
> 4.3 总表把 vLLM 的 Hardware 简写为「GPU, TPU」，而 4.3.1 正文明确列出 NVIDIA、AMD、Intel GPU + Google TPU；复习时以正文为准。另：作者经验是 vLLM 平台虽宽，但经良好配置后仍**达不到 TensorRT-LLM 这类窄框架的最高上限**（p109），原因是「约束越多越容易压出性能」。

> [!tip] 何时选 vLLM（p109–p110）
> 1. 想快速为几乎任何开源模型搭起开箱性能扎实的模型服务；
> 2. 需要运行多输入/多输出模态的「Omni」模型；
> 3. 使用较小 GPU 或较老架构，TensorRT-LLM 带来不了多少收益。

#### 4.3.2 SGLang（p110）

> [!note] 定位：快速后端 + 灵活前端语言（p110）
> [[SGLang]] 于 **2023 年 12 月**首发，是另一个重要社区驱动推理框架，随 DeepSeek、Qwen 等中国开源模型崛起，也是 xAI 的推理引擎选择。其独特角度是**开发体验**：把快速后端运行时与灵活前端语言配对，从而可以只替换引擎的个别组件做深度定制，而不必重写其余部分。

> [!note] 生态与大规模 MoE 投入（p110–p111）
> - 支持 **NVIDIA 与 AMD GPU**，对大量模型有强 day-zero 支持；与 DeepSeek、Qwen、Kimi、Z AI 等实验室紧密合作，为新架构特性（如 DeepSeek 的 MLA）发布优化实现。
> - 重点投入 **MoE LLM 的大规模部署**，特别是 **GB200 NVL72** 等多节点系统上的高吞吐，面向大流量大模型的高性价比推理。
> - 开发体验围绕 `sglang.launch_server` 命令与 flag 配置；通过 **SGLang Diffusion** 支持图像/视频生成，引入 **pipeline abstraction** 编排多个阶段，并复用主包的 scheduler 与优化 kernel，另加扩散模型专用并行方式。

> [!info] 建议复习原书图表：第 110 页 - 图 4.5 SGLang inference example on eight GPUs
> 该页为图表/截图，语料无文字层。上下文：紧接 `sglang.launch_server` 介绍，展示 8 GPU 上的 SGLang 推理示例；具体 flag 不在文字层，请核原书。

> [!tip] 何时选 SGLang（p111）
> 1. 要在 DeepSeek、Kimi 等大型 [[MoE]] 模型上获得优秀开箱吞吐与尚可的延迟；
> 2. 要为图像/视频生成模型寻找推理引擎级体验；
> 3. 想要可控性与定制自由度、愿意参与社区。

#### 4.3.3 TensorRT-LLM（p111）

> [!warning] 命名陷阱：V0 与 V1 并非同一架构（p111–p112）
> [[TensorRT-LLM]] 有两个大版本，**只有旧版真的与 [[TensorRT]] 有关**：

| 版本 | 编号 | 实质 |
|---|---|---|
| TensorRT-LLM V0 | `0.X.Y` | NVIDIA TensorRT 的**插件**，为其构建 TensorRT engine 服务语言模型 |
| TensorRT-LLM V1 | `1.X.Y` | **独立包**，基于 [[PyTorch]]，**不依赖 TensorRT**，绕过其中间表示 |

> V1 于 **2025 年夏**发布，但旧版部署仍常见——**部署排障第一步就是确认版本号**（p112）。

> [!note] 为什么性能最好（p112）
> TensorRT-LLM 可用 NVIDIA 工程师编写的 kernel，其中**包含部分闭源 kernel**；这些手写、手工融合的 kernel 对 **Hopper / Blackwell** 最新架构及 NVIDIA 专有数值格式如 **[[NVFP4]]** 支持极佳。同时它提供稳健的 **in-flight batching（token 级 continuous batching）**，并几乎覆盖全部模型优化设置：量化、推测解码算法、前缀缓存、chunked prefill、灵活并行、分离（disaggregation）。

> [!note] 开发体验与安装（p112–p113）
> V1 的体验向 vLLM/SGLang 靠拢：`trtllm-serve` 命令支持 flag 参数，另需 **`config.yaml`** 做更深层定制；最佳安装方式是使用 NVIDIA 官方 Docker 容器。

> [!info] 建议复习原书图表：第 112 页 - 图 4.6 TensorRT-LLM inference example on eight GPUs
> 该页为图表/截图，语料无文字层。上下文：展示 `trtllm-serve` 与 `config.yaml` 在 8 GPU 上的推理示例；具体配置字段不在文字层，请核原书。

> [!tip] 何时选 TensorRT-LLM（p113）
> 1. 运行受良好支持的模型架构，且硬件为 **Hopper 或更新 GPU**；
> 2. 愿意投入额外工程换取极致性能；
> 3. 计划使用 [[NVIDIA Dynamo]] 服务，希望获得集成最深的引擎。

### 4.4 NVIDIA Dynamo（p113）

> [!abstract] 定位：大规模部署的编排层（p113–p114）
> [[NVIDIA Dynamo]] 是 **2025 年 3 月 NVIDIA GTC** 首次公布的分布式模型服务系统，可把 **vLLM、SGLang、TensorRT-LLM 全部作为后端**，自身提供大规模部署的编排层。Apache 2.0 开源，功能仍在持续建设，有公开 CI 与 NVIDIA 工程师支持（p114）。

> [!note] 三大核心能力（p113）
> - **KV cache re-use**：跨请求保留 KV 信息，并基于 prefix match 路由请求（见 5.3.1、5.3.3）。
> - **Disaggregation（[[PD分离]]）**：把 prefill 与 decode 拆到各自独立优化的引擎上，并可独立扩缩（见 5.5）。
> - **Multi-node parallelism**：单个模型副本可跨两个或更多 GPU 节点，通常使用 [[专家并行]]（见 5.4.3）。
>
> Dynamo 对分布式 KV 路由、分离、多机并行的抽象能在运行时聚合信息并**实时调整配置**：例如由 **SLA-based planner** 基于用户定义的 **TTFT 与 TPS 约束**自动扩缩 prefill 与 decode worker 数量。

> [!warning] 规模不够就不要上 Dynamo（p114）
> 一般原则是「规模越大，可用的优化工具越多」。Dynamo 为大模型、大流量而生（原文举例：服务万亿参数 **Kimi** 家族给大量并发用户）；小模型虽也能有中等收益，但**若流量不足以让分离与 KV-aware 路由产生价值，引入 Dynamo 只是多余复杂度与开销**，直接用推理引擎即可。

### 4.5 Performance Benchmarking and Load Testing（p114）

> [!note] 压测的金标准：流量阴影（shadowing）（p114）
> 没有精确的性能基准，就无法判断优化是否真的生效。最佳 benchmark 是**把真实生产流量 shadow 到测试系统**：复制进入的请求到测试系统，在不影响原请求的前提下测性能。无法 shadow 时再模拟，且必须在多个维度匹配预期生产负载（p114–p115）：

| 维度 | 具体要求（p115） |
|---|---|
| 序列长度 | TTFT 与显存依赖 **ISL**（输入序列长度）与 **OSL**（输出序列长度），即 prompt 与 response 的 token 数 |
| 流量规模与模式 | 批处理与服务器负载取决于并发请求数；要加入 **jitter（抖动）**模拟真实使用 |
| 请求内容 | 实际 prompt 影响 **cache hit rate** 与 **draft token acceptance** |
| 输入参数 | `temperature`、`reasoning effort` 等设为预期生产值 |

> [!warning] 对着坏输入优化毫无意义（p115）
> 优化本质是在约束下做权衡；如果基准的输入分布与生产不符，基准成绩再好也无法兑现到线上。

#### 4.5.1 Performance Benchmarking Tooling（p115）

> [!note] 常用压测工具与评测集（p115）
> 由于基准应贴近各自的生产流量，每家配置都不同，但常见工具包括：
> - **SGLang Genai-bench**：SGLang 团队出品的 CLI 与 dashboard，可对**任意推理框架**部署的模型压测。
> - **NVIDIA GenAI-Perf**：NVIDIA 的客户端工具，在多种流量下测延迟与吞吐。
> - **Locust**：开源负载测试工具，并非生成式 AI 专用，可模拟多达数百万并发用户。
> - **开源评测集**：通用如 **MMLU、gsm8k**，领域专用如 **SWE-bench**；作为真实多样的输入集合，同时**抽检性能优化是否损伤输出质量**。选与生产用途匹配的评测集，例如给代码补全系统降延迟时用 **HumanEval**。

> [!tip] 别把 eval 当成 quality benchmark 的唯一用途（p115）
> 压测的目标是测性能而非模型质量，但评测集同时承担「拟真输入源」与「质量回归抽检」两个角色，这是常被忽略的工程细节。

#### 4.5.2 Performance Benchmarking Tips（p116）

> [!note] 一致性与单变量原则（p116）
> 1. 先建立扎实的 **baseline benchmark**，再开始任何优化。
> 2. 发送足够流量以免被离群值左右；有疑问就**多次运行取平均**。
> 3. 保持压测配置一致，**分别测试每项优化并同时测试全部组合**，搞清究竟是什么带来了提升。
> 4. **一次只改一个变量**——无论是引擎配置还是流量模式/序列形状。

> [!warning] 优化之间可能互相抵消（p116）
> 原文反例：**大 batch size 下跑推测解码**（详见 5.2），算力已被占满，二者会互相拖累。因此「单独测 + 组合测」缺一不可。

#### 4.5.3 Profiling Performance（p116）

> [!note] Benchmark 与 Profiling 的分工（p116–p117）
> Benchmark 给**单一数字**（例：**P90 TTFT = 350 ms**），回答「表现如何」；Profiling 展示**每一毫秒花在哪里**，回答「为什么如此」。使用 TensorRT-LLM 这类已高度优化的引擎时，日常只需「配置—基准」循环；但若贡献 vLLM/SGLang、自写 PyTorch 推理服务、或做视频生成等前沿模态，profiling 必不可少。

> [!info] 建议复习原书图表：第 116 页 - 图 4.7 A kernel profiler shows you how long each operation within a kernel takes to execute
> 该页为图表/截图，语料无文字层。图注与上下文的核心结论：kernel profiler 揭示 kernel 内部各操作的耗时分布，从而定位瓶颈；对应「benchmark 看结果、profiling 找原因」的分工（p116）。

| 工具 | 定位（p117） |
|---|---|
| **PyTorch Profiler** | 易用的库，捕获推理逐步指标：CPU time、GPU time、memory usage |
| **NVIDIA Nsight Systems (NSys)** | 功能强但复杂，GPU/CPU 采样与 tracing，提供跨多 GPU 及互连的系统级分析 |
| **NVIDIA Nsight Compute (NCU)** | 分析与 CLI 工具，深入单个 [[CUDA Kernel]] 的计算与内存使用 |

> [!note] 闭环示例（p117）
> TensorFlow 与 TensorRT 也自带 profiler。典型闭环：用 PyTorch Profiler 发现**激活函数因过多内存读取而异常耗时** → 编写把激活与注意力合并的 [[算子融合]] kernel 以消除多余读取 → 插入代码 → 重跑系统级 benchmark 验证延迟目标。Profiling 指出「最贵的步骤」，benchmark 给出「是否达标」的信心。

> [!info] 建议复习原书图表：第 118 页 - Chapter 4 末尾空白页
> 该页为图表/截图，语料无文字层。上下文：p117 完成 4.5.3 Profiling 与全章收束，Chapter 4 至此结束；此页无文字层可提炼。

#### 复习检查清单

- [ ] 1. 按抽象层级说出本章四层软件栈及各层代表技术，并解释为什么硬件迭代慢、软件迭代快会放大 day-zero 适配工作（p97–p98）。
- [ ] 2. [[CUDA]] 的四个组成部分分别是什么？为什么说 CUDA 不是编程语言？以 FlashAttention 为例说明「算法 vs 实现」的差距（p98–p99）。
- [ ] 3. 推理中最高频的 BLAS 操作是什么？[[cuBLAS]]、[[cuDNN]]、[[CUTLASS]]、[[CuTe]]、[[FlashInfer]] 各自定位如何？FlashAttention 3 用了哪个库（p100）？
- [ ] 4. 为什么 kernel 实现与具体 GPU 强绑定？H100 与 B200 之间双向移植各有什么问题（p101）？
- [ ] 5. [[DeepGEMM]] 针对哪代架构、哪种数值格式？手动插入它做 kernel 选择时，升级到 B200 有哪些应对路径（p101）？
- [ ] 6. 用 `multiply_by_2` + `multiply_by_3` 的例子复述 [[算子融合]] 省掉了哪两步；为何这对 decode 尤其关键？常见的融合模式是什么（p102–p103）？
- [ ] 7. 自动融合与手写融合 kernel 的分界在哪里？[[FlashAttention]] 属于哪一类（p103）？
- [ ] 8. [[PyTorch]] 的 `autograd` 与 `torch.compile` 各解决什么问题？为什么 `torch.compile` 对 LLM 推理的融合能力受限（p104–p105）？
- [ ] 9. [[safetensors]] 相比 `bin` 的两点安全/加载优势是什么？[[ONNX]] 与它的核心区别是什么（p105–p106）？
- [ ] 10. 默写 ONNX Runtime 与 TensorRT 的三行对比表；为什么 DeepSeek V3 的 MLA 难以导出？行业当前的「分叉」指什么（p106–p107）？
- [ ] 11. [[Transformers]]/[[Diffusers]] 在生产中适合做什么、不适合做什么？`config.json` 与模型卡代码各有什么用（p107）？
- [ ] 12. 默写三引擎对比表（性能、易用性、模型支持、硬件、License）；2025 年末三引擎对图像/视频生成的支持情况如何（p107–p108）？
- [ ] 13. [[vLLM]] 的出身、硬件与模型覆盖、开发命令、Omni 扩展分别是什么？什么场景应选它（p108–p110）？
- [ ] 14. [[SGLang]] 的差异化开发体验是什么？它与哪些实验室合作、在哪种多节点系统上投入 MoE 高吞吐？SGLang Diffusion 的 pipeline abstraction 与复用策略是什么（p110–p111）？
- [ ] 15. [[TensorRT-LLM]] V0 与 V1 的本质区别是什么？为何它能取得最佳性能？`trtllm-serve` 之外还需要什么配置文件（p111–p113）？
- [ ] 16. [[NVIDIA Dynamo]] 的定位、发布时点与三大技术是什么？SLA-based planner 依据什么指标扩缩 worker？为什么小流量不该用它（p113–p114）？
- [ ] 17. 什么是 shadowing？模拟生产流量需匹配哪四个维度？SGLang Genai-bench、NVIDIA GenAI-Perf、Locust 与评测集各扮演什么角色（p114–p115）？
- [ ] 18. 一致性压测与本立线的具体要求是什么？为什么「单独测 + 组合测」和「单变量」缺一不可（p116）？
- [ ] 19. Benchmark 与 Profiling 的区别是什么？PyTorch Profiler、NSys、NCU 各适合哪一层分析（p116–p117）？
- [ ] 20. 复述「profiler 发现激活函数内存读取过多 → 融合 kernel → 重跑系统基准」这一闭环（p117）。

## Chapter 5: Techniques（p119）

> [!abstract] 本章主线（p119–p153）
> 论文技术从发表到生产落地往往只需数周至数月， bridging research and production 本身就是推理工程最可见的工作之一（p119）。本章两条主线原则：**（1）约束越多，性能越好**（如 [[PD分离]] 把引擎约束为只做 prefill 或只做 decode）；**（2）流量越大，可用的优化越多**（更高并行度、KV-aware 路由、动态分离都需大量 GPU 与多节点，同时保持单位经济合理）（p119）。五类技术：[[量化]]、[[推测解码]]、[[缓存]]、[[模型并行]]、[[分离]]。

> [!note] 技术的共生与互斥（p120、p122）
> - **共生**：量化 KV cache 缓解了 [[PD分离]] 的显存瓶颈，并放大 [[前缀缓存]] 收益。
> - **互斥**：增大 batch size 会压缩 [[推测解码]] 可用的算力。
> - **调参是持续过程**：原文作者回忆 Baseten 内部 hackathon 中，一位工程师用手写脚本试了 **77 种不同配置**，才找到一个「非显然」方案，把某客户代码补全模型的 TPS **翻倍**（p121）。
> - 生产级量化要求**零可感知质量损失**；除量化外，本章其他四类技术对输出质量**无损**（p130–p131）。

> [!info] 建议复习原书图表：第 120 页 - Chapter 5 章节分隔/空白页
> 该页为图表/截图，语料无文字层。上下文：p119 为 Chapter 5 标题页，p121 起进入「Techniques」导言（研究与生产之间的差距、两条核心原则）；此页无文字层可提炼。

> [!tip] 复习定位（p122）
> 每节都要重点记「**适用条件 + 瓶颈/权衡**」，而不是只记名词：量化看质量风险与数值格式粒度，推测解码看接受率与 batch，缓存看前缀命中与存储层级，并行看互连拓扑，分离看流量门槛与 xPyD 配比。

### 5.1 Quantization（p122）

> [!note] [[量化]] 的收益与机理（p122）
> 模型原生权重/激活通常用 **BF16 或 FP16**（8-bit、4-bit 原生精度训练也在变流行）。训练后量化把权重等从原生格式转为更低精度，精度减半同时改善两个阶段：
> - **Prefill（计算受限）**：在低精度 Tensor Core 上运行，**FLOPS 翻倍**。
> - **Decode（内存受限）**：每个值加载的数据量减半，**等效显存带宽翻倍**。
>
> 但量化计算本身有开销，**16→8 bit 并非线性 2 倍速**；实践中「降一级精度」通常给 LLM 带来 **30%–50%** 的性能提升（p122）。量化还能为 [[PD分离]]、[[推测解码]]、[[前缀缓存]] 腾出空间，放大彼此效果。

> [!warning] 精度误差会逐层累积（p122–p123）
> 量化在全计算链路引入精度误差，且误差随时间复合。原文以 π 的平方、立方展示（**原文表格，p123**）：

| Pi precision | Pi squared | Pi cubed |
|---|---|---|
| 3.14159 | 9.869588 | 31.006198 |
| 3.14 | 9.8596 | 30.959144 |
| 3 | 9 | 27 |

> 量化工作的大部分精力，就是**既防止精度误差、又最小化其对最终输出的影响**（p123）。

#### 5.1.1 Number Formats（p123）

> [!note] 数值格式全表（原文表格，p123）
> 推理最需要记住的术语与缩写，以及各格式首次出现的 GPU 架构：

| Name | Abbr | First architecture |
|---|---|---|
| 64-bit Floating Point | FP64 | Fermi (2010) |
| 32-bit Floating Point | FP32 | Kepler (2012) |
| 16-bit Floating Point | FP16 | Pascal (2016) |
| Brain Floating Point 16 | BF16 | Ampere (2020) |
| 8-bit Floating Point | FP8 | Hopper (2022) |
| Mixed-Precision FP8 | MXFP8 | Blackwell (2024) |
| 8-bit Integer | INT8 | Pascal (2016) |
| 6-bit Floating Point | FP6 | Blackwell (2024, experimental) |
| 4-bit Floating Point | FP4 | Blackwell (2024) |
| Mixed-Precision FP4 | MXFP4 | Blackwell (2024) |
| NVIDIA FP4 | NVFP4 | Blackwell (2024, proprietary) |
| 4-bit Integer | INT4 | Turing (2018) |

> [!note] 哪些格式真正用于推理（p124）
> **FP64**（双精度）只用于高精度科学计算，不用于 AI 训练或推理；**FP32** 有时用于训练，几乎不用于推理；**FP6** 出版时仍属实验性，但 AMD GPU 正快速采纳。因此推理主力是 **16 / 8 / 4 bit**。

> [!note] 决定表示能力的三个属性与两个结果（p124）
> 数值格式具有：**Precision**（表达单个值的位数，如 FP16 用 16 bit）、**Type**（整数无小数 vs 浮点有小数）、**Scale factor**（把低精度值映射回高精度的乘数）。三者共同决定：
> - **[[动态范围]]（dynamic range）**：可表示的最小值与最大值之差。16 bit 可表达 **65,536** 个不同值，8 bit 仅 **256** 个。
> - **[[量化粒度]]（granularity）**：共用**一个 scale factor** 的参数/值个数。
>
> 浮点格式比整数格式更适合推理，因为它有 **sign（符号位）+ exponent（指数位）+ mantissa（尾数位）**，指数带来更大动态范围，能更好地表示推理中显著的 **outlier（离群值）**；整数格式只有符号与数值位。例如 **FP8 的 E4M3**：4 bit 指数 + 3 bit 尾数 + 1 bit 符号（p125）。

> [!info] 建议复习原书图表：第 125 页 - 图 5.1 Floating-point number formats have both exponent and mantissa bits along with the sign bit
> 该页为图表/截图，语料无文字层。图注给出的核心结论：浮点格式由符号位、指数位、尾数位共同构成，指数位带来的动态范围是它优于整数格式、能保住 outlier 的关键（p124–p125）。

> [!note] 三级量化粒度与微缩放（p125–p126）
> 按共用 scale factor 的范围，可在三级施加量化：
> 1. **Tensor level**：整个 QKV tensor 算一个 scale factor。
> 2. **Channel level**：tensor 内每个特征向量各算一个 scale factor。
> 3. **Block level**：每个特征向量再切成 N 个值的块，每块各算一个 scale factor。
>
> 粒度越细越不易抹平 outlier、质量越好，但**存储与应用 scale factor 的开销越大**。Blackwell 的 [[MXFP8]]、[[MXFP4]] 属于「微缩放（microscaling）」格式，**每 32 个参数**计算一个块级 scale factor；NVIDIA 的 [[NVFP4]] 粒度更高，**块大小 16**，外加一个**二级 32-bit 全局 scale factor** 对抗 4-bit 质量损失。代价是小块 scale factor 也要占显存，且 tensor 与 block 两级 scale 都要应用；Blackwell 通过在 **Tensor Core 内应用 scale factor** 抵消这部分计算开销（p126）。

> [!note] 本地/边缘生态与生产推荐（p126–p127）
> 本地与边缘推理中，[[GGUF]] 是 Hugging Face 上分发高量化模型最流行的二进制格式（如把 DeepSeek 之类大模型塞进 Apple 消费级硬件）。**动态量化**把部分层保留原精度、其余压到最低 1 bit，报告的是平均精度——例如 Unsloth 流行的 **1.58-bit 量化**。

> [!warning] 生产系统应坚持浮点格式（p126–p127）
> 整数格式缺少动态范围，**不适合质量敏感的生产负载**。**[[FP8]] / [[MXFP8]] 通常是性能与质量的最佳平衡点**；[[FP4]]（尤其 [[NVFP4]]，粒度更细、精度更高）有前景，但 FP8/MXFP8 灵活性最高，**尤其在量化 [[KV缓存]] 时**（p127）。

#### 5.1.2 Quantization Approaches（p127）

> [!note] QAT 与 PTQ（p127）
> 模型参数越多，对量化越不敏感（单个参数重要性下降），但即便超大模型也需谨慎量化。两条路线：

| 方法 | 机制（p127） |
|---|---|
| [[QAT]]（Quantization-aware training，量化感知训练） | 训练权重与计算 scale factor 同步进行，确保收敛后的权重在给定精度下准确 |
| [[PTQ]]（Post-training quantization，训练后量化） | 对已完成权重计算 scale factor，通过 **calibration（校准）**保持精度 |

> 少数实验室发布 QAT 模型，如 **GPT-OSS 用 MXFP4**、**Kimi K2 Thinking 用 INT4**；但使用开源模型的推理工程师拿到的是成品权重，**只能做 PTQ**。领先工具是开源 **NVIDIA TensorRT Model Optimizer（[[ModelOpt]]）**，同时支持剪枝、蒸馏与稀疏，输出兼容 vLLM、SGLang、TensorRT-LLM 全部引擎。

> [!note] PTQ 前的两个决策（p127–p128）
> 1. 量化模型的**哪些部分**（weights、activations、KV cache、attention）？
> 2. 选择何种**动态范围与粒度**的数值格式？
>
> 这使量化从「是/否」变成性能与质量的连续谱。各组件敏感度**由低到高**（p128）：

| 敏感度排序 | 组件 | 说明（p128） |
|---|---|---|
| 1（最低） | **Weights** | 尤其是线性层，最不敏感 |
| 2 | **Activations** | 激活函数的中间输出稍敏感；激活函数本身占比极小、很少量化 |
| 3 | **KV cache** | 注意力计算的缓存值，中等敏感 |
| 4（最高） | **Attention** | 注意力层高度敏感，尤其 `softmax` 等方程 |

> [!note] 更细的选择性与 KV cache 的双重收益（p128）
> 即便在线性层与激活层，也可把**首尾层（输入/输出层）保留原精度**，因为它们更敏感。量化权重与激活直接提速，而 **[[KV缓存]] 量化**额外惠及 [[前缀缓存]] 与 [[PD分离]]：同样显存能存更多 KV、读取更快。但每个 token 的 KV 会被后续**每个 token** 使用，故量化误差会 token-to-token 累积，这正是注意力层风险最高的原因——几千 token 的序列上误差快速累积（p128–p129）。

> [!info] 建议复习原书图表：第 129 页 - 图 5.2 Quantization risk is low for weights and activations, moderate for KV cache, and high for attention
> 该页为图表/截图，语料无文字层。图注直接给出核心结论：权重/激活风险低、KV cache 中等、attention 高；与上表一致，解释了为何注意力误差随序列长度复合。

> [!warning] 除最激进方案外，softmax 保持原精度（p129）
> 几乎所有非最激进的量化方案都让 `softmax` 等函数维持原精度；温和的低碳精度推理方案是：用高动态范围的 **[[FP8]]**（最好 **[[MXFP8]]**）谨慎量化部分线性层、激活以及常见 KV cache 值，而**注意力层组件几乎不量化**（p129）。

#### 5.1.3 Measuring Quality Impact（p130）

> [!note] 生产门槛：零可感知质量损失（p130）
> 量化后必须与原始精度做全面质量对比，判据是**分数差异与噪声不可区分**（LLM 非确定性，多次运行本就有波动）。三种检查方法：

| 方法 | 做法与判据（p130） |
|---|---|
| **1. Perplexity（困惑度）** | 不生成输出，给定期望输出序列计算模型预测这些 token 的似然；困惑度越高说明模型越「惊讶」，量化后追求**最小上升** |
| **2. Intelligence benchmarks** | 跑 **MMLU**、**SWE-bench** 等标准基准与原始分数对比，追求**最小下降** |
| **3. Custom evals** | 用产品专属评测集对比原始权重，最贴近真实使用 |

> [!tip] 三种全做、同条件对比（p130）
> 最完整的做法是三类检查全跑，并与原始权重做 **apples-to-apples** 比较。量化是**光谱而非开关**：担心质量就选 FP8 而非 FP4，或只做 weights-only 量化；若领域高度敏感不敢量化，本章其他四类技术都是无损的（p131）。

### 5.2 Speculative Decoding（p131）

> [!note] 利用空闲算力突破 decode 带宽墙（p131）
> decode 是自回归逐 token 生成，瓶颈在**显存带宽**，低/中等 batch 下算力闲置。[[推测解码]] 用富余算力让**目标模型每次前向验证并产出多个 token**：
> 1. **Speculator** 生成一个或多个 draft token。
> 2. **Target model（目标模型）** 验证这些 token 是否等于自己会生成的结果。
> 3. 目标模型接受所有合法 draft token，并**额外自生成一个 token** 完成该次前向。
>
> 结果：每次 decode 循环前向产出 **N+1 个 token**（N = 被接受的 draft token 数）。类比数独：**求解很难，验算很简单**——目标模型验证 draft token 远快于从头生成。

> [!warning] 只改善 TPS/ITL，不改善 TTFT（p131）
> 推测解码**只提升 TPS / ITL，不改变 TTFT**。性能收益取决于三个因素（p132）：**① draft token 生成成本；② 每次前向生成的 draft 序列长度；③ token 接受率（acceptance rate）**。序列越深 draft 越不可靠，应追求**短而高接受率**的序列：一旦某个 draft token 被拒，**其后所有 token 一并被拒**。

> [!info] 建议复习原书图表：第 132 页 - 图 5.3 Speculative decoding from draft token generation and validation to prefix acceptance with subsequent token generation
> 该页为图表/截图，语料无文字层。图注与正文给出的核心结论：流程为「生成 draft → 目标模型验证 → 接受前缀 + 目标模型补生成 1 token」，一次前向得 N+1 token；核心变量是接受率与 draft 长度（p131–p133）。

> [!warning] 接受率的两个隐蔽杀手（p133）
> - **Temperature**：温度越高，token 分布越难预测，接受率越低；甚至**主题**也有影响——若 draft 模型/额外头更擅长数学而非历史，接受率会随题材变化。
> - **Batch size**：推测解码只在**低 batch、有空闲算力**时有用；高 batch 下算力饱和，必须**动态关闭**推测解码，否则验证成本超过收益（p133；呼应 4.5.2）。

#### 5.2.1 Draft-Target Speculative Decoding（p133）

> [!note] 原始方案：两个模型（p133–p134）
> - **Draft model**：额外的小模型负责生成 draft token。
> - **Target model**：原模型，既正常 decode 又验证 draft。
>
> 选 draft model 是核心配置决策：要**接受率高、资源占用小**。通常取**同系列更小的模型**（共享 tokenizer 与行为模式），经验法则是**参数量至少比目标模型小 10 倍**；微调或蒸馏可让小模型更像目标模型、提高接受率。优点是**开箱即用、无需训练或微调**。

> [!warning] 开销最大的一种推测解码（p134）
> 即便 draft model 很小，引擎仍须在内存中保存它的**权重、激活与 KV cache**，还要为 draft model 的 prefill 分配算力，并协调两个模型不互相抢资源（[[TensorRT-LLM]] 等引擎可处理这种编排）。因此其他算法通常性能更好。

#### 5.2.2 Medusa（p134）

> [!note] 去掉独立 draft model：给目标模型加头（p134）
> [[Medusa]] 是 draft-target 的首批替代方案之一：不再运行单独的 draft model，而是**微调目标模型**，在原有一个 decoder head 之外**嫁接 2–4 个额外 decoder head**，顺序生成 draft token；下一次前向中照常验证（p134）。

> [!info] 建议复习原书图表：第 135 页 - 图 5.4 Medusa heads each generate a draft token on top of the token generated by the target model
> 该页为图表/截图，语料无文字层。图注给出的核心结论：多个 Medusa head 在目标模型生成的 token 之上各自产出一个 draft token，随后由目标模型验证。

> [!warning] 历史地位 > 生产使用（p134）
> Medusa 仍受 draft token 数量与接受率限制，**如今生产中使用不广**；其主要价值是启发了更流行的 [[EAGLE]]。

#### 5.2.3 EAGLE（p135）

> [!note] 专用 draft 模型 + 隐藏状态（p135–p136）
> 现成预训练小模型（如 Qwen 0.5B）是为「廉价硬件上的独立 LLM」设计的，不是为在 B200 上做 draft 设计的：运行低效、接受率偏低。[[EAGLE]] 改为**从零训练专用 draft 模型**，可生成**最多 8 个 draft token（约 Medusa 的两倍）**且接受率很高。
> 关键创新：LLM 层间 **hidden states** 累积了大量关于预测 token 的上下文，传统 draft model 拿不到这些信息；EAGLE 被训练为**以 hidden states 为输入、产出 draft token**，具体输入是**早层、中层、晚层三层各一个 hidden state**；模型通常**小于 10 亿参数**，随训练数据增加扩展性良好。

> [!info] 建议复习原书图表：第 136 页 - 图 5.5 EAGLE speculative models take hidden states as input and produce draft tokens as output
> 该页为图表/截图，语料无文字层。图注与正文核心结论：EAGLE 复用目标模型的早/中/晚层 hidden states 作为输入，产出 draft 序列，因此接受率远高于独立小模型（p135–p136）。

> [!note] 工程落地与代价（p136）
> 在 [[TensorRT-LLM]] 等引擎中，EAGLE 的时序创建与单序列推测已很直接；**EAGLE 可挂在与目标模型同一个 PyTorch module（类）上**，使每次前向同时跑目标模型与 EAGLE speculator，从而消除 draft-target 方案中**多次 CPU 往返协调**的问题。它是有能力训练 EAGLE head 的工程师的**通用首选算法**，引擎支持良好；但与其他推测技术一样，为降延迟需**减小 batch**，导致吞吐下降、单位成本上升。

#### 5.2.4 N-gram Speculation and Lookahead Decoding（p136）

> [!note] 无 draft model：从上下文匹配 n-gram 后缀（p136–p137）
> [[N-gram推测]] 构建与生成 KV cache 并行的 **n-gram dictionary**，把单个起始 token 映射到观察到的 N token 序列：
> 1. **Prefill** 阶段：用输入文本中的常见序列首次建字典。
> 2. **Decode** 阶段：把已生成 token 送入字典，取可用后缀作为 draft token。
> 3. 下一次前向：目标模型按常规验证这些 draft token。

> [!info] 建议复习原书图表：第 137 页 - 图 5.6 An n-gram dictionary matches prefixes to likely suffixes and is especially useful for constrained languages like code
> 该页为图表/截图，语料无文字层。图注与正文的核心结论：前缀匹配后缀在语法高度受限的代码场景命中率最高，是 n-gram 推测的主战场（p137）。

> [!note] 与 EAGLE 的取舍（p137）
> [[EAGLE]] 大约产出 8 个 draft token，而 **n-gram 序列可超过 10 个 token**；但 n-gram 接受率高的前提是**输出内容与输入相似**，因此主要用于**代码补全与代码修订**——在该领域它**轻松超过 EAGLE**。[[Lookahead Decoding]] 是类似方法，在**推理过程中**生成 n-gram 填充字典：不像 n-gram 推测那样强依赖高重复上下文，更通用，但需要额外算力生成 n-gram，适合算力富余的系统（p137–p138）。

| 算法 | draft 来源 | 序列长度 | 适用与代价 |
|---|---|---|---|
| Draft-Target | 同族小模型（≥10× 小） | — | 开箱即用，但开销最大（权重/激活/KV/prefill/协调） |
| [[Medusa]] | 嫁接 2–4 个额外 decoder head | 受 head 数限制 | 免去独立 draft model，生产少用 |
| [[EAGLE]] | 专用 <1B draft 模型，输入三层 hidden states | 最多 8 | 接受率高、通用首选；需训练、需降 batch |
| [[N-gram推测]] | 输入/输出构建的 n-gram 字典 | 可 >10 | 代码场景最优；输出须与输入相似 |
| [[Lookahead Decoding]] | 推理中在线生成 n-gram | — | 更通用，但额外算力开销 |

### 5.3 Caching（p138）

> [!note] [[KV缓存]] 的基础（p138）
> Prefill 阶段引擎在输入序列上构建 KV cache（每个 token 的 key/value 存储），decode 阶段逐 token 更新。由于自回归特性，每个新 token 的值依赖序列中所有先前 token。**所有推理引擎默认按请求使用 KV caching**；否则每个后续 token 都要重算整段历史，推理会慢到无法接受。进一步的价值在于**跨请求复用 KV cache**。

> [!info] 建议复习原书图表：第 138 页 - 图 5.7 A pair of four-token sequences with two-token matching prefixes
> 该页为图表/截图，语料无文字层。图注与正文给出的核心结论：两条四 token 序列共享前两个 token 的前缀，第二条请求可跳过这两个 token 的 prefill 直接复用 KV cache（p138–p139）。

#### 5.3.1 Prefix Caching and KV Cache Re-Use（p138）

> [!note] [[前缀缓存]] 的机制与计费含义（p139）
> 以两条各 4 token 的提示为例，共享开头两 token「Weather in」：默认二者都要 prefill 全部 4 token；开启 prefix caching 后，第二个请求**跳过前 2 token 的 prefill，直接读入已有 KV cache**，降低 TTFT。这正是按 token 计费 API 中「cache hit」输入 token 比「cache miss」更便宜的原因——复用几乎不耗算力与时间（p139）。

> [!note] 四类高收益场景（原文要点，p139）

| 场景 | 为何重复前缀长（p139） |
|---|---|
| **复杂 system prompt** | Agent、面向客户的聊天机器人、RAG 脚手架、tool call 每次都带长而复杂的 system prompt |
| **代码补全** | 补全/生成要传入相同的数千行代码作为共享上下文 |
| **文档与检索** | 摘要、问答、检索都在用户问题前加重复上下文 |
| **多轮对话** | 聊天模板每轮重复回传所有历史消息，收益随轮次增长 |

> [!warning] 前缀止于第一个不重复 token（p139–p140）
> 天气示例中第 4 个 token（问号）虽在两条序列里相同，但**前缀在第 3 个首次不重复的 token 处终止**，所以第 4 个 token **不会**从缓存读取。更极端地：若**首 token 不同**，即使后续三个 token 全相同，也**零收益**（图 5.8）。因 LLM 自回归，单个新 token 就会改变模型对后续所有 token 的内部表示。

> [!info] 建议复习原书图表：第 140 页 - 图 5.8 A pair of four-token sequences with no prefix match
> 该页为图表/截图，语料无文字层。图注与正文核心结论：首 token 不同则前缀匹配为空，后续三 token 相同也无任何 prefix caching 收益；这是「上下文工程决定 TTFT」的直接证据（p140）。

> [!tip] 上下文工程准则（p140）
> **让新出现的 token 尽可能放在上下文末尾**。此外，[[前缀缓存]] 只是 KV 复用的主流形态；针对中间 arbitrary 序列的复用仍是活跃研究方向——需修正位置嵌入并选择性重算 KV 条目，代表工具 **CacheBlend** 与 **LMCache**（p140）。

#### 5.3.2 Where to Store the KV Cache（p141）

> [!note] 显存分配算例（p141）
> 推理引擎可配置分配给 KV cache 的显存比例（原文以 [[TensorRT-LLM]] 的配置截图说明）。算例：**B200 有 180 GB VRAM**，若 **100 GB** 用于模型权重与 buffer，剩余 80 GB；把剩余显存的 **80%** 分给 KV cache 即 **64 GB**。一旦分配用满（而且很快会用满），就得删除已保存的 KV cache，后续请求 cache miss 概率上升。

> [!info] 建议复习原书图表：第 141 页 - 图 5.9 Allocating free GPU memory to the KV cache is an essential configuration decision
> 该页为图表/截图，语料无文字层。截图展示 TensorRT-LLM 中把剩余显存按比例分配给 KV cache 的配置项；**具体参数名与命令行不在文字层，禁止编造**，请核原书。上下文即上文 180 GB / 100 GB / 80% / 64 GB 算例。

> [!note] KV cache 四级存储层级（原文表格，p141）
> 按到 GPU 的带宽**从高到低**，KV cache 有四个存放位置：

| Level | Memory type | Approximate speed | Approximate size |
|---|---|---|---|
| G1 | Device Memory (GPU VRAM) | Terabytes per second | 10s to 100s of gigabytes |
| G2 | Host Memory (CPU RAM) | 10s to 100s of GB per second | 100s of gigabytes to terabytes |
| G3 | Local SSD | 5-10 GB per second | Terabytes |
| G4 | Networked SSD | Gigabytes per second | 10s of terabytes |

> [!note] 卸载与 KVBM（p142）
> 某些 SKU（如 **GB200**）配备更快 CPU 与互连，使 **G2** 卸载效果显著更好。[[NVIDIA Dynamo]] 通过 **KVBM（KV Block Manager）** 支持 KV cache 卸载：提供 API 在各层内存间搬移 KV block；一般原则是**高频块留在高带宽内存，低频块下沉到慢速存储直到需要**。

#### 5.3.3 Cache-Aware Routing（p142）

> [!warning] 原文/目录断词说明
> TOC 条目「5.3.3 Cache- Aware Routing」中的 `Cache- Aware` 为行尾连字符断词，本笔记按语义还原为 `Cache-Aware Routing`（对应标题见本节，p142）。

> [!note] [[Cache-Aware Routing]]：按缓存命中而非按负载均分（p142–p143）
> 生产环境有多个推理副本，通常按忙碌程度分流；但重度使用 [[前缀缓存]] 时，路由逻辑必须改变：**与聊天机器人长对话或反复问同一代码库的用户，应尽量始终路由到同一副本**，以命中缓存、获得更快更便宜的请求。

> [!info] 建议复习原书图表：第 142 页 - 图 5.10 Cache-aware routing allocates traffic based on KV cache rather than simply dividing requests evenly across replicas
> 该页为图表/截图，语料无文字层。图注直接给出核心结论：流量按 KV cache 分布分配，而非简单均匀摊到各副本（p142）。

> [!note] G4 全局 KV cache（p142–p143）
> 另一方案是用 **G4 networked storage** 构建跨副本的**全局 KV cache**。此时路由仍重要——**拥有热 G1 缓存的副本仍比从 G4 读取的副本更快**——但全局缓存保证所有副本最终都能访问任何已预计算序列，且节点轮转或 autoscaling 缩容时**缓存不丢失**。

#### 5.3.4 Long Context Handling（p143）

> [!note] 什么是「长上下文」及三大通用优化（p143）
> 定义近乎同义反复：**当序列生成的 KV cache 大到在推理中引发问题时，它就是「长上下文」**；视模型、硬件、引擎与流量不同，问题可能在 **32K、64K 或 128K token** 之后出现。压测务必发送超长输入序列。基础模型实验室用 **RoPE** 等扩展上下文窗口，但计入 KV cache 后，**注意力方程随序列长度线性增长**，长序列下注意力可能成为 VRAM 主要消费者——恰是 decode 受限的资源。

| 通用方法 | 机制（p143） |
|---|---|
| [[FlashAttention]] | 一系列优化注意力 kernel，减少内存读写次数来计算注意力 |
| [[PagedAttention]] | 把 KV cache 存为**固定大小页**的内存管理技术，减少碎片与重复 |
| [[Chunked Prefill]] | 把大输入切块，在资源允许时**与 decode 并行执行**，避免长序列冲垮引擎 |

> [!warning] 还有逐模型方案与最终出路（p143）
> 滑动窗口注意力、压缩注意力、稀疏注意力是按模型逐一提供的方案。若上述优化后 KV cache 仍超过单卡显存，唯一出路是**跨多 GPU 并行推理**，引出 5.4。

### 5.4 Model Parallelism（p144）

> [!note] 显存估算：为什么单卡与四卡都不够（p144）
> **在 [[FP8]] 下，10 亿参数权重约占 1 GB VRAM**。DeepSeek-V3.1 有 **6710 亿参数**，仅权重就会让单张 B200 立刻 OOM。**4×B200 共 720 GB VRAM** 理论上装得下权重，但 KV cache 通常占权重之外剩余显存的 **80% 或更多**，四卡留不出合理序列长度/batch 的空间；生产服务 DeepSeek 这种规模需要**整节点 8×B200**。最少 GPU 数可用「**精度 × 参数量 × 预期 KV cache 分配**」估算。

> [!info] 建议复习原书图表：第 144 页 - 图 5.11 After figuring out how much VRAM inference requires, round up to the next available instance size
> 该页为图表/截图，语料无文字层。上下文：先估权重与 KV cache 总显存，再向上取整到下一个可用实例规格以确定最少 GPU 数；对应上文 4×B200 不够、需 8×B200 的结论（p144）。

> [!note] 上限不在算力而在互连（p145）
> 很多情况下，即便中等规模模型（如 GPT OSS）也会**超出理论最少卡数**，以换取更大 KV cache 与更好单用户延迟。扩展多卡的真正限制是 **GPU 间通信开销**：节点内 [[NVLink]]/[[NVSwitch]]、节点间 [[InfiniBand]] 虽带宽高，仍只是 VRAM 速度的一小部分；decode 被显存带宽约束，因此多卡推理必须按 **topology-aware parallelism（拓扑感知并行）** 设计（p145）。

> [!note] 三种主要并行方式（原文表格，p145）

| Method | Mechanism | Drawback |
|---|---|---|
| PP（[[流水线并行]]） | Each GPU handles a stage of the forward and backward pass. | Not recommended due to poor latency and utilization from step-by-step pipeline. |
| TP（[[张量并行]]） | Compute-heavy operations like matmuls are split across GPUs. | Requires synchronization across GPUs, not suitable for multi-node. |
| EP（[[专家并行]]） | Each expert lives within a single GPU, making in-expert inference fast. | Requires routing between GPUs to reach multiple experts, better for throughput. |

> 结论：**[[张量并行]] 是单节点低延迟推理的最佳选择，[[专家并行]] 提升 MoE LLM 吞吐，[[流水线并行]] 只用于多节点推理**（p145）。此外 **Context Parallelism** 等数据并行策略在 LLM 推理中罕见，却是视频生成的关键（见 6.6，p146）。

#### 5.4.1 Tensor Parallelism for Lower Latency（p146）

> [!note] 默认的多卡策略（p146–p147）
> [[张量并行]] 应作为多 GPU 推理的**默认策略**，同时支持 **Llama 405B** 这类稠密模型与当下主流的 MoE 模型。它把**每一层内部切开**、把层片段分到各卡（区别于 [[流水线并行]] 保持层完整）：每层的权重读取与矩阵乘开销被各卡分摊；但每层结果需以 **all-reduce** 汇总成单一输出后才能算下一层。在高带宽节点内 NVLink + NVSwitch 上这一通信开销最小。

> [!info] 建议复习原书图表：第 146 页 - 图 5.12 与图 5.13（Tensor Parallelism）
> 该页为图表/截图，语料无文字层。图 5.12 展示 TP 把权重切分到多卡以共享 VRAM、加速大模型；图 5.13 展示 MoE 中每个专家自身也跨多卡做 TP。具体切分示意请核原书。

> [!warning] TP 的收益有前提（p147）
> 增加 TP 可提升**单用户 TPS**，前提是模型足够大、序列足够长，使通信开销不抵消更快的前向——对大多数前沿模型成立。但 TP 需要大量跨卡同步，因此**不适合放到 InfiniBand 上跨节点**（p145、p149）。

#### 5.4.2 Expert Parallelism for Higher Throughput（p147）

> [!note] EP：整专家落单卡，换系统吞吐（p147–p148）
> [[专家并行]] 把 MoE 专家直接分配到各卡。原文算例：**128 个专家、EP8 部署在 8 张 GPU 上 → 每张 GPU 托管 16 个完整专家**。专家各自处理 token，**单个 token 耗时不变，但系统整体能同时处理更多 token**，从而提升总吞吐、降低单位成本。实践中常 **TP + EP 混用**，兼得两者。

> [!info] 建议复习原书图表：第 147 页 - 图 5.14 Expert Parallelism runs each expert within a single GPU, with GPUs each hosting multiple experts
> 该页为图表/截图，语料无文字层。图注与正文核心结论：每个专家完整落在单卡内、每卡承载多个专家，使专家内推理快速且系统吞吐可扩展（p147）。

> [!info] 建议复习原书图表：第 148 页 - 图 5.15 This deployment uses TP for attention and EP for the sparse MoE layer
> 该页为图表/截图，语料无文字层。图注直接给出核心结论：混合部署中 **attention 部分用 TP，稀疏 MoE 层用 EP**，是 TP/EP 组合的典型形态（p148）。

> [!note] 为什么 EP 更适合多机（p148）
> EP 的跨卡通信**少于 TP**：**Expert Router**（决定每个 token 激活哪些专家）体量小，复制到每张 GPU；卡间通信只发生在把 token 送到各专家时，**不像 TP 那样每层都要 all-reduce 收集结果**。因此 EP 能良好扩展到多节点与互连带宽受限的系统。

#### 5.4.3 Multi-Node Inference（p148）

> [!note] 什么时候需要超过 8 张 GPU（p148–p149）
> 触发情形：超高精度的巨大模型、支持**数百万 token** 输入、或追求极致速度。多节点推理有两大新挑战：**Infrastructure**（可靠供给多节点互连 GPU、跨云抽象，见第 7 章）与 **Parallelism**（如何在远慢于 NVLink 的 InfiniBand 上高效通信）。

> [!info] 建议复习原书图表：第 149 页 - 图 5.16 InfiniBand enables multi-node inference across more than eight GPUs
> 该页为图表/截图，语料无文字层。图注与正文核心结论：InfiniBand 提供节点间高带宽互连，支持超过 8 GPU 的多机推理，但带宽远低于 NVLink，因此 TP 不宜跨节点（p148–p149）。

> [!note] InfiniBand 上的两种可行组合（p149）

| 模型类型 | 推荐并行 | 取舍 |
|---|---|---|
| 稠密模型 | 节点内 TP、节点间 PP，例 **TP8PP2** | 一般**每用户延迟更低**（MoE 也适用） |
| MoE 模型 | 可试 [[专家并行]]，例 **EP16**（或 TP8PP2） | 通信开销低于 TP，**系统总吞吐更高** |

> [!warning] 多机不一定是最佳用法（p149–p150）
> 除非模型与 KV cache 大到**必须**多机，否则通常不如把额外节点用于**跨副本水平扩展**，或用于 **[[PD分离]] 服务**。TP 因通信过密，原则上不跨节点。

### 5.5 Disaggregation（p150）

> [!abstract] [[PD分离]] 的三个前提（p150）
> 1. **Prefill 计算受限、决定 TTFT；decode 内存带宽受限、决定 TPS。**
> 2. **专业化提升性能**——从 kernel 选择到推理引擎参数调优皆然。
> 3. 只要避开低带宽互连瓶颈，就能把模型服务并行化到多 GPU 甚至多节点。
>
> 同一节点上 prefill 与 decode 在高流量下会互相干扰：理想情况下 prefill 多吃算力、decode 多吃内存，可以共存；但 batch 变大、计算密集型优化启用后，两者开始争抢资源（p150）。

#### 5.5.1 How Disaggregation Works（p150）

> [!note] 标准分离的三步流程（p150）
> [[PD分离]]（disaggregated serving）把 prefill 与 decode 拆到**不同 GPU/节点上的独立引擎**：

```text
1. prefill engine 接收输入序列，计算第一个 token，同时生成 KV cache
2. prefill engine 通过硬件互连把 KV cache 发送给 decode engine
3. decode engine 计算所有后续 token
```

> [!note] 条件分离（conditional disaggregation）（p150–p151）
> 真实流量下更实用的做法是**先把请求发到 decode engine**，由其判断输入是否已缓存或足够短、可本地处理：
> 1. 若是 → decode engine **本地完成 prefill，跳过分离**；
> 2. 若否 → 把请求转给 prefill engine 走分离式服务。
>
> 原文判断：**条件分离更适合真实流量**（p151）。分离的另一收益是可分别优化两类引擎与整体系统——例如计算受限的 prefill engine 需要**更低的 TP**，而内存受限的 decode engine 需要更高的 TP（p151）。

> [!info] 建议复习原书图表：第 151 页 - 图 5.17 Disaggregation assigns prefill workers to generate the first token and decode workers to generate subsequent tokens
> 该页为图表/截图，语料无文字层。图注与正文核心结论：prefill worker 生成首 token 与 KV cache，decode worker 用传来的 KV cache 续写后续 token；两类 worker 可独立调优（p150–p151）。

> [!warning] 分离不是免费的（p150–p151）
> 它把一次 KV cache 跨引擎/跨节点传输引入了关键路径，且需要多 GPU 与额外工程工作；何时值得做见 5.5.2。

#### 5.5.2 When to Use Disaggregation（p151）

> [!note] 三条启用门槛（p151）
> 仅当**同时**满足以下三条时才应考虑 [[PD分离]]：
> 1. **流量大**：按模型规模不同，起点约 **1 亿至 10 亿 tokens/天**。
> 2. **模型大**：**至少 1000 亿参数**。
> 3. **流量偏 prefill**：输入序列很长。

> [!warning] 门槛不满足就是浪费钱（p152）
> 若**第 1 或第 2 条不成立**，额外硬件几乎换不来性能，是在浪费钱；若**第 3 条不成立**，不如把多余 GPU 用于**水平扩展副本**——对短序列或前缀缓存命中，decode engine 本身效率更高。

> [!tip] 教科书级用例（p152）
> **在代码编辑器中服务前沿 LLM**：大量开发者同时传入大而各异的代码片段作为上下文——token 量大、以 prefill 为主、模型达万亿参数，正是分离服务的典型负载。

#### 5.5.3 Dynamic Disaggregation with NVIDIA Dynamo（p152）

> [!note] Dynamo 的生产级分离工具（p152）
> [[NVIDIA Dynamo]] 为异构真实流量提供生产级 [[PD分离]] 支持：
> - **prefill queue**：所有 prefill engine 饱和时暂存请求。
> - **强健的条件分离**：依据**prefix cache 之后的 ISL** 与 **prefill 队列长度**的可配置阈值做 prefill 路由。
> - **基于 [[NIXL]] 的高效 KV 传输**：prefill → decode；当两端 **TP 配置不同**时，提供 kernel 在 KV block 布局之间做 **transpose**。
>
> 三者合起来实现**动态分离**：prefill 与 decode engine 的数量可在**运行时配置并随流量变化调整**。

> [!note] xPyD 记法（p152）
> prefill 与 decode engine **不必 1:1**。真实系统两者都有多个，记作 **xPyD**：例如 **5P3D** 表示 5 个 prefill engine 与 3 个 decode engine 共同服务一个模型部署。

> [!warning] 分离后的两个新瓶颈（p153）
> 1. **Prefill 队列长度**：不能让队列无限增长——既要给 decode engine 设合理的本地 prefill 阈值，也要在运行时**重配 xPyD** 把更多资源分给 prefill。
> 2. **Decode engine KV cache 耗尽**：高负载下靠 **[[量化]]** 与 **[[KV缓存]] 卸载**（如 G2/[[KVBM]]）增加可用容量（呼应 5.1.2、5.3.2）。

> [!info] 建议复习原书图表：第 154 页 - Chapter 5 末尾空白页
> 该页为图表/截图，语料无文字层。上下文：p153 完成 5.5.3 动态分离与新瓶颈讨论，Chapter 5 至此结束；此页无文字层可提炼。

#### 复习检查清单

- [ ] 1. 说出本章两条核心原则（约束越多性能越好；流量越大优化越多）、77 种配置把 TPS 翻倍的例子、技术间的共生/互斥关系，以及除量化外其他四类技术的质量属性（p119–p122、p131）。
- [ ] 2. [[量化]] 为何同时改善 prefill 与 decode？16→8 bit 的实际性能提升区间是多少，为什么达不到 2 倍（p122）？
- [ ] 3. 默写数值格式表（FP64/FP32/FP16/BF16/FP8/MXFP8/INT8/FP6/FP4/MXFP4/NVFP4/INT4）及各自首发架构；哪些才用于推理（p123–p124）？
- [ ] 4. 数值格式的三个属性与两个结果是什么？16 bit 与 8 bit 各能表示多少不同值？FP8 E4M3 如何分配位（p124–p125）？
- [ ] 5. tensor / channel / block 三级量化粒度如何影响 outlier 与开销？[[MXFP8]]/[[MXFP4]] 与 [[NVFP4]] 的块大小、全局 scale factor 与 Blackwell Tensor Core 优化各是什么？[[GGUF]] 与 Unsloth 1.58-bit 属于何种场景，为何生产质量敏感负载应坚持浮点、8-bit 浮点是甜点（p125–p127）？
- [ ] 6. [[QAT]] 与 [[PTQ]] 的区别是什么？开源模型工程师为何只能做 PTQ？[[ModelOpt]] 支持哪些功能与引擎（p127）？
- [ ] 7. 默写组件量化敏感度四档排序；为什么 attention 风险最高、softmax 通常保留原精度（p128–p129）？
- [ ] 8. 量化质量评估的三种方法及其判据是什么？如何进行 apples-to-apples 比较（p130）？
- [ ] 9. [[推测解码]] 的三步通用机制是什么？为何一次前向产出 N+1 token？它只改善哪些指标（p131）？
- [ ] 10. 决定推测解码收益的三因素是什么？为何要「短序列高接受率」、一个 token 被拒会导致什么、temperature 与大 batch 分别如何影响（p132–p133）？
- [ ] 11. Draft-Target 的选模型经验法则（小多少倍）、开销构成与适用场景是什么（p133–p134）？
- [ ] 12. [[Medusa]] 嫁接几个 head、为何生产少用？[[EAGLE]] 最多生成几个 draft token、输入哪三个 hidden states、参数规模如何？为何挂在同一 PyTorch module 能消除 CPU 往返（p134–p136）？
- [ ] 13. [[N-gram推测]] 与 [[Lookahead Decoding]] 的机制差异、序列长度优势、适用领域与额外开销分别是什么（p136–p138）？
- [ ] 14. [[前缀缓存]] 为何按「cache hit」计费更便宜？四类高收益场景是什么？前缀为何止于首个不重复 token（p139–p140）？
- [ ] 15. 默写 KV cache 存储 G1–G4 层级表（速度/容量）；B200 180 GB / 100 GB / 80% 算例算出多少 GB？[[KVBM]] 与 GB200 的 G2 优势是什么（p141–p142）？
- [ ] 16. [[Cache-Aware Routing]] 与 G4 全局 KV cache 如何配合？为何有全局缓存仍需缓存感知路由（p142–p143）？
- [ ] 17. 长上下文的定义、常见 token 阈值与三大通用优化（[[FlashAttention]]/[[PagedAttention]]/[[Chunked Prefill]]）各解决什么（p143）？
- [ ] 18. FP8 下 10 亿参数 ≈ 多少 GB？DeepSeek-V3.1 671B 为何 4×B200（720 GB）不够而需 8×B200？最少 GPU 数的估算公式是什么（p144）？
- [ ] 19. 默写 PP/TP/EP 三种并行的机制与缺点表；为何 TP 适单节点低延迟、EP 适 MoE 吞吐、PP 仅多机（p145）？
- [ ] 20. [[张量并行]] 的 all-reduce 开销与 NVLink/NVSwitch 的关系是什么？128 专家 EP8 下每卡几个专家？为何 EP 通信少于 TP（p146–p148）？
- [ ] 21. 多节点推理的两大挑战是什么？dense 的 TP8PP2 与 MoE 的 EP16 在延迟/吞吐上如何取舍，何时不该多机（p148–p150）？
- [ ] 22. [[PD分离]] 的三个前提与标准三步流程是什么？条件分离先到哪个引擎、如何决策（p150–p151）？
- [ ] 23. 启用分离的三条门槛（tokens/天、参数量、流量形态）分别是什么？不满足时该如何替代，举一典型用例（p151–p152）？
- [ ] 24. [[NVIDIA Dynamo]] 动态分离的三项能力（prefill queue、条件分离阈值、[[NIXL]] 与 transpose kernel）与 xPyD（5P3D）记法是什么？分离后 prefill 队列与 decode KV cache 耗尽两个新瓶颈分别如何缓解（p152–p153）？

## Chapter 6: Modalities（p155）

> [!abstract] 本章主线（p155–p178）
> 第 1–5 章聚焦「文本进、文本出」的 LLM，本章扩展到六种常见模态：[[视觉语言模型]]、[[嵌入模型]]、[[ASR]]、[[TTS]]、图像生成、视频生成（p157）。尽管模态繁多，生成式 AI 模型只有**两大原型**：**自回归 token 生成**与**迭代去噪**（p157–p158）。前四者与 LLM 共享自回归 transformer 骨架与大部分推理引擎技巧；图像/视频生成则是潜空间中的多模型迭代去噪流水线，约束从带宽受限变为**算力受限**，优化重点转向 kernel、量化与并行策略（p158、p172）。每换一种模态，延迟/吞吐/质量的度量口径也要随之改变。

> [!warning] 页码口径（p155–p210 通用）
> 目录与正文页眉使用**原书印刷页码**，本笔记标题与正文一律标注 **PDF 物理页码 pXX**，二者偏移固定为 **+2**（如印刷 p155 = PDF p157，印刷 p206 = PDF p208）。查原书时须做换算。

> [!tip] 本章复习定位（p157–p158）
> 按「**同一套 LLM 引擎能用在哪里、哪里必须换思路**」来复习：6.1–6.4 记「新增的编排层」（降采样、分块/VAD、音频解码、流式协议）；6.5–6.6 记「算力受限下的三板斧」（kernel/融合、选择性量化、[[上下文并行]]）。

> [!info] 建议复习原书图表：第 156 页 - Chapter 6 章节分隔空白页
> 该页为图表/截图，语料无文字层。上下文：p155 为 Chapter 6 标题页，p157 起进入「Modalities」导言（模态分类表与两大模型原型）；此页无文字层可提炼。

**模态分类表（p157，照抄原文表格）**

| Input | Output | Category |
|---|---|---|
| Text and image/video | Text | Vision language |
| Text or image/video | Vector | Embedding |
| Audio (voice) | Text | Transcription |
| Text | Audio (voice) | Speech synthesis |
| Text | Audio (music) | Music generation |
| Audio (voice) | Audio (voice) | Speech-to-speech |
| Text and/or image | 3D model | Generative CAD |
| Text and/or image | Image/Video | Image/video generation |
| Image/video | Text | Captioning |
| Image/video | Mask | Segmentation |
| Text and image | Image | Image editing |

**两大原型与度量口径切换（p157–p158）**

| 原型 | 机制 | 覆盖模态 | 优化重心 |
|---|---|---|---|
| 自回归 token 生成 | 从 token 化序列预测下一个最可能的 token | LLM、[[视觉语言模型]]、[[嵌入模型]]、[[ASR]]、[[TTS]] | 复用第 5 章的 [[量化]]、[[推测解码]]、[[前缀缓存]]、[[张量并行]]、[[PD分离]] |
| 迭代去噪 | 从随机噪声出发逐步细化到最可能输出 | 图像生成、视频生成（含混合扩散 transformer） | kernel 选择/融合、算力受限下的 8-bit GEMM、缓存复用、[[上下文并行]] |

> [!warning] 不要照搬 TTFT 到所有模态（p158）
> 原文明确指出：TTS 输出的一个 audio token 本身对用户没有意义，因此**不要用 TTFT**，而应测「到第一个词的时间」或「到第一个句子的时间」（6.4 节进一步给出 TTFB 与 time to first sentence 两个指标）。[[ASR]] 长文件则不用 TTFT，改用 [[RTF]]（Real-Time Factor，p166）。

### 6.1 Vision Language Models（p158）

> [!note] 结构与核心瓶颈（p158–p159）
> [[视觉语言模型]] = **LLM（标准大模型）+ Vision encoder（小模型，把原始图像/视频转成 image tokens）**，输入为一张或多张图像/视频加文本 prompt，输出文本。参数对比的极例：**Mistral Large 3 的 vision encoder 仅 2B，而 LLM 为 673B**。
> 经验法则：送一张高分辨率图片给 VLM，大约向输入序列**追加约 1000 个视觉 token**。视觉编码器实现碎片化，使得 [[vLLM]] 与 [[SGLang]] 对 VLM 服务尤为重要。
> 主要瓶颈是**更长的输入序列 + 更大的 [[KV缓存]]**：
> - Prefill：图像要先 patch、embed、tokenize，再作为输入序列的一部分进入 prefill。
> - Decode：机制与 LLM 相同，但上下文更长，部分模型还会为图像 token 加注意力变体。

> [!info] 建议复习原书图表：第 158 页 - 图 6.1 VLMs add image and video understanding to LLMs
> 该页为图表/截图，语料无文字层。上下文：紧接图注给出 VLM 的两模块构成（LLM + vision encoder）；核心结论是图像/视频经视觉编码器变成视觉 token 后并入 LLM 序列，因此**视觉理解的成本最终体现为更长的 prefill 序列与 KV cache**。

**从 LLM 直接继承的五类优化（p159）**

| 技术 | 在 VLM 上的具体作用 |
|---|---|
| [[量化]] | KV cache 量化降低长序列的显存带宽与存储开销 |
| [[推测解码]] | VLM decode 与 LLM 一致，尤其适合 [[EAGLE]] |
| [[前缀缓存]] | 多轮对话或重复查询中复用同一张图的 KV cache |
| [[张量并行]] | 加速推理同时获得更多 VRAM，容纳大模型与长上下文 |
| [[PD分离]] | 把 prefill 迁到可独立扩缩的专用 worker，处理长序列 |

> [!note] VLM 独有的质量-速度权衡：降采样（p160）
> 图像/视频可按不同分辨率转成视觉 token：**高分辨率表示所需 token 约为低分辨率的 4 倍**，但信息更细。单图输入一般不必降采样；多图或视频片段则往往需要。

#### 6.1.1 Video Processing for Vision Language Models（p160）

> [!note] 视频 token 爆炸的算术（p160）
> 电影级视频 **1 秒 = 24 帧**，每帧都是一张图。若高清图约需 **1000 tokens**，则 **4 秒片段 ≈ 96 帧 × 1000 ≈ 96,000 ≈ 100,000 tokens**。原文据此指出：实际视频输入**降采样几乎不可避免**，且视频理解模型仍只能处理很短的片段。
> 工程要点：
> 1. 视频不只是帧之和：可能含音频（许多 VLM 不能处理音频，须**单独用 [[ASR]] 转写并加入 prompt**），且帧间运动信息在静态图中丢失，因此高质量推理要求**一次调用处理完整视频片段**。
> 2. 降低分辨率与帧率，使整段视频可在单次推理请求内完成评估。
> 3. tokenize/encode 之后与图像推理相同，只是上下文长达数万 token：[[前缀缓存]]、KV cache 卸载、优化注意力实现的重要性进一步提高。

> [!warning] 切勿按 24 fps 原帧率直接送 VLM（p160）
> 4 秒视频即可逼近 10 万 token，远超常规上下文预算；.frame 采样 + 降分辨率是必选项而非可选项，同时要意识到**跨帧运动理解会因采样而受损**。

#### 6.1.2 Omni-Modal Models（p161）

> [!note] 全模态模型的收益与代价（p161）
> VLM 是「omni」模型趋势的一部分：接受多类输入、产出多类输出。优势是独特能力组合，代价是**在细分领域，小型专用模型通常更快更准**。
> 具体例证：许多 VLM 的图像输入处理中自带文字识别能力，但仍**落后于体积仅为其一小部分的专用 OCR 模型**。

> [!note] 生产 VLM 是多模型流水线（p161）
> 生产环境常需协调多个模型与预处理步骤：PDF 数据抽取、图像 OCR、视频音轨转写各自独立；**每个组件需各自优化速度并独立扩缩以避免瓶颈**（呼应 7.2.5 独立组件扩缩）。

### 6.2 Embedding Models（p161）

> [!note] 定义与两类流量画像（p161–p162）
> [[嵌入模型]] 把变长文本（或图像等其他模态）映射为**定长向量**，捕捉语义；借助共享语义向量空间，用简单数学（距离/相似度）即可比较条目，支撑 agent memory、[[RAG]]、搜索与推荐。
> 两类截然不同的流量：
> 1. **高吞吐回填（backfills）**：索引数百万文档、更新商品目录、为 LLM 预训练准备数据。
> 2. **低延迟查询（lookups）**：面向用户的搜索/检索/推荐，每毫秒都影响体验。
> 结论：先明确服务哪一类；若两者都要且流量足以摊薄成本，**应各自建一套独立系统**。

> [!info] 建议复习原书图表：第 162 页 - 图 6.2 Embedding models convert unstructured input data into vectors that encode semantic meaning
> 该页为图表/截图，语料无文字层。上下文：图注后紧接着说明两类流量画像。核心结论是嵌入模型把非结构化输入压缩进共享语义向量空间，使语义检索变成向量距离计算。

#### 6.2.1 Embedding Model Architecture（p162）

> [!note] 两类 transformer 架构（p162）
> Hugging Face 上有数万个嵌入模型，但架构只有两类：

| 架构 | 形态 | 参数规模 | 定位 |
|---|---|---|---|
| BERT-style | encoder-only，最初为 masked token prediction 构建 | 通常 **<1B** | 仍用于分类等简单、延迟敏感任务 |
| LLM-based | 现代语言模型改造用于生成嵌入 | 一般 **≤8B** | 当今能力显著更强 |

> [!note] 维度与 Matryoshka（p162–p163）
> 输出向量含**几百到几千个数值**，越长的信息越多，构成嵌入维度上的速度/质量权衡。现代模型用 [[Matryoshka表示]] 在**不显著改变推理时间**的前提下动态换取维度与质量；但向量维度会影响系统内的**存储、检索与相似度计算时间**。

> [!warning] 不同模型的嵌入向量不可混比（p163）
> 即使长度相同，来自不同嵌入模型的向量也**不能做有意义的比较**，因为它们把输入编码进不同的语义空间。切换模型必须重建索引，不能「维度一样就直接比余弦相似度」。

#### 6.2.2 Embedding Model Inference（p163）

> [!note] 引擎选型与量化验证（p163–p164）
> 文本嵌入可选运行时：[[vLLM]]、[[SGLang]]、Infinity、TEI（Text Embedding Inference by Hugging Face）；但**最佳性能来自改造 [[TensorRT-LLM]]**：提供优化过的 **XQA kernel** 做快速注意力，以及 kernel 融合减少访存开销，对支持的模型在延迟与吞吐上均最优。
> 进一步收益来自 [[量化]]：小模型更易因量化掉质量，但 **FP8 权重量化**可带来性能提升且质量损失极小。
> 量化质量的核验方法（p164）：同一批输入分别过原模型与量化模型，比较输出向量的**余弦相似度**；100% 表示完全一致，**至少要看 ≥99%** 才对量化有信心。

> [!info] 建议复习原书图表：第 163 页 - 图 6.3 A high-performance embedding inference pipeline adds parallel tokenization and batch management in front of an optimized inference engine
> 该页为图表/截图，语料无文字层。上下文：正文随即说明 TensorRT-LLM 的 XQA kernel 与融合。核心结论是**高性能嵌入流水线不只在引擎内做优化，还要在引擎前面加并行 tokenization 与 batch management**。

> [!warning] 嵌入模型不适用三类 LLM 优化（p164）
> 因为嵌入模型**并行处理所有 token**，[[前缀缓存]] 与 [[PD分离]] 都无关；又因为模型较小，**跨多 GPU 的张量并行也不划算**。高流量部署应**水平扩展，每块 GPU 作为一个独立副本**。

> [!note] 大批量与队列（p164）
> 嵌入模型支持远高于其他模型的 batch size：单个请求可在 list 里打包**几十到上百条**文本，多个请求还能在单 GPU 上并行。回填或流量洪峰超过大 batch 容量时，**健壮的队列系统是必备基础设施**。

### 6.3 ASR Models（p164）

> [!note] Whisper 的架构与硬件定位（p164–p165）
> [[ASR]] 把音频转成文本。最流行的开源模型是 OpenAI 的 **Whisper**，支持数十种语言；最大最高质量的 Whisper 也仅 **1.55B 参数**，可借助 **MIG（Multi-Instance GPUs）** 在 [[H100]] 等大卡的 fraction 上极快运行。实践中 **Whisper 3 Large 与 Whisper 3 Turbo** 通常就能满足多数延迟预算。
> Encoder-decoder 结构：
> - Encoder：输入处理后的音频波形（**log-Mel spectrogram**），编码为 audio features。
> - Decoder：把 audio features 转成文本 token，是**几乎全部推理时间的瓶颈**，架构与 LLM 的自回归 transformer 高度相似。
> 因此主优化工具是 [[TensorRT-LLM]]：为 decoder 提供 **in-flight batching**、高效 CUDA kernel 与优化 C++ runtime，尤其在 **Hopper / Blackwell** 上表现好，使 MIG 方案更具性价比。

> [!info] 建议复习原书图表：第 164 页 - 图 6.4 ASR models transcribe input audio into text
> 该页为图表/截图，语料无文字层。上下文：图注后介绍 Whisper 参数量、MIG 与 encoder-decoder 结构。核心结论是语音转写的关键瓶颈在自回归 decoder，因此可直接套用 LLM 解码优化。

#### 6.3.1 Single-Chunk Latency Optimization（p165）

> [!note] 实时转写指标与编排层优化（p165–p166）
> 实时场景（听写、voice agent）看**单个音频块的往返时间**，目标 **200 ms**（人类平均反应时间）。
> 在 [[TensorRT-LLM]] 已优化 runtime 的前提下，剩余收益主要来自**编排与基础设施**：
> - 最大体验升级是**流式**，实现在 **API server 层而非模型 runtime 层**：建立 [[WebSocket]] 连接，音频连续进、文本连续出。
> - runtime 层增加 **VAD（Voice Activity Detection）** 模型监控输入流，把流切分为离散块交给 ASR；文本再经 WebSocket 回传。
> - 多流并发时，把各块放在**同一 GPU** 上顺序处理，可用**上一块的输出序列作为下一块的 prefix**，提升转写质量。

> [!warning] 流式 ASR 的 prefix 复用有条件（p166）
> 只有「同一 GPU + 顺序处理」才能用前块输出作下块前缀；一旦为了吞吐把块并行分发到多 GPU（6.3.2），这个质量增益就消失了，需要用幻觉检测/重跑等补偿手段。

#### 6.3.2 Long File Latency Optimization（p166）

> [!note] 30 秒上限与 RTF 指标（p166）
> Whisper 单次**仅支持 30 秒块**，转写一小时播客需专门的流水线。性能用名字容易混淆的 **RTF（Real-Time Factor）** 衡量：
> $$RTF = \frac{\text{音频时长}}{\text{转写耗时}}$$
> 原文示例：最快打字员 30 分钟打完 1 小时音频 → **RTF = 2X**；优化过的长文件 Whisper 部署 **<4 秒转完 1 小时音频 → RTF = 1000X**。

**长文件三步流水线（p166–p167）**

1. **VAD 预处理（独立专用硬件）**：去除静音、按语义切分有意义音频段，**避免按固定时间间隔切分把词从中间截断**。
2. **分块并行转写**：多 GPU（或多 MIG）并行处理更多块，RTF 随 GPU 数**近似线性提升**；每块 GPU 内用 in-flight batching 同时跑多块以保持高利用率。
3. **按时间戳拼接**：chunk 级转写结果按 timestamp 缝回完整文本。

> [!info] 建议复习原书图表：第 167 页 - 图 6.5 A two-stage pipeline for long audio file transcription parallelizes chunk transcription to improve end-to-end request time
> 该页为图表/截图，语料无文字层。上下文：图注前后给出 VAD 切块 → 并行转写 → 时间戳拼接的流程。核心结论是**把串行长音频变成可并行的分块任务，RTF 随 GPU 数近似线性增长**。

> [!note] 幻觉检测与两种补救（p167）
> ASR 输出可通过**压缩比（compression ratio）**与**每分钟词数（words per minute）**自动检测重复词/短语类幻觉。发现某块异常时：
> 1. **用更高 temperature 重跑该块**；
> 2. 把整段音频或其中一段**重新切成更小块**再转写。
> 原文指出，实践中这两种手段已足以替代「上一序列作前缀」的质量收益，从而解锁高效且准确的并行长文件转写。

> [!warning] 反直觉：幻觉重跑反而调高 temperature（p167）
> 通常高温会制造更多幻觉，但此处目的是**打破重复词的循环、生成不同输出**。不要按「降温更稳」的直觉去改。

#### 6.3.3 Diarization（p168）

> [!note] [[说话人分离]] 是另一类模型（p168）
> Diarization 给转写文本标注「谁在何时说话」。流程：按**声音特征**分类音频 → 在整文件上分段与聚类 → 给说话人切换打时间戳。
> 与 Whisper 的 encoder-decoder transformer 完全不同，**pyannote audio** 等 diarization 系统是**经典 ML 模型组成的流水线**，至少包含 **segmentation、embedding、clustering** 三类模型。
> 优化方式：逐个模型加速（[[PyTorch]]、pyannote、Torch compilation）+ 高效编排整条流水线。

> [!warning] 分离比转写更慢（p168）
> 即便高度优化，diarization 处理同一音频**至少是转写耗时的 2 倍**；做语音流水线预算时不能只算 [[ASR]] 的时间。

### 6.4 TTS Models（p168）

> [!note] 现代 TTS = 微调 LLM + 音频解码器（p168–p169）
> [[TTS]]（语音合成）输入文本、输出语音。2025 年 **Orpheus TTS** 等开放模型把高度拟真的语音带入开源生态，许多公司基于它微调音色，推动语音 AI 广泛采用开放模型。
> - Orpheus TTS 源自 **Llama 3.2 3B**；3B 在 TTS 中已算偏大，因此与 [[ASR]] 一样适合 [[H100]] 上的 **MIG**。
> - 与 ASR 一般跑 FP16 不同，TTS 的**权重与 [[KV缓存]] 都可量化到 FP8**，再叠加 [[TensorRT-LLM]] 的优化 kernel 与 in-flight batching。
> - 训练方式：扩充 LLM 词表，加入**数万个编码音频 token**，用「文本输入 ↔ token 化音频输出」配对训练；因此推理时必须再接一个**音频解码器**把音频 token 转成波形。
> - 音频解码器是潜在瓶颈：应以 [[PyTorch]] 实现并针对目标 GPU 编译，使用**短超时（如 15 ms）的动态 batching**；**音频解码器无法做 in-flight batching**。

**TTS 关键指标（p169–p170）**

| 指标 | 含义与数值 |
|---|---|
| TTFB | Time to first byte，相当于 TTS 版的 TTFT |
| Time to first sentence | 面向用户的指标：生成第一个有意义短语/句子的时间 |
| TPS | 每秒生成 token 数；**实时语音约需 80–100 tokens/s**，超过此值对用户无额外收益 |
| Orpheus 实测 | 单张 [[H100]] 上 TTFB 可低至 **150 ms** |

> [!note] TPS 达标后该优化什么（p170）
> 超过 80–100 tokens/s 后，性能提升应转向**提高单卡可同时服务的实时输出数量（并发流）**，从而摊薄每用户语音合成成本。

> [!info] 建议复习原书图表：第 168 页 - 图 6.6 Text to speech models synthesize input text into audio
> 该页为图表/截图，语料无文字层。上下文：图注后说明 Orpheus 源自 Llama 3.2 3B 及音频解码器瓶颈。核心结论是**TTS 主体是 token 自回归生成，但末端音频解码器形成独立的动态批处理瓶颈**。

> [!warning] 指标命名差异（p158 vs p169）
> 章导言说「测 time to first word 或 time to first sentence」，6.4 节则给出 **TTFB** 与 **time to first sentence**；复习时以 6.4 节的 TTFB/首句时间/TPS 三元组为准，不要混用 LLM 的 TTFT。

#### 6.4.1 Streaming Real-Time Text to Speech（p170）

> [!note] 流式 TTS 的容量配比（p170）
> runtime 已由 [[TensorRT-LLM]]、FP8 量化、编译后的 **SNAC 音频解码器**优化好，实时收益主要来自基础设施。与 [[ASR]] 一样，最大解锁是**通过 WebSocket 流式传输**而非离散收发文本/音频。
> 实操规则：**先压测出引擎能稳定支撑多少条并发实时流，再把 batch size 设为与活跃 WebSocket 连接数相同**，使利用率高且稳定。

> [!warning] 批量 TTS 的输入长度限制（p170）
> 若做批量用途（如把大量文档转成音频以改善无障碍访问），注意 TTS 模型不擅长长输入：**语音大约在 30 秒后开始退化**。

#### 6.4.2 Speech-to-Speech Models（p170）

> [!note] 级联 vs 端到端语音到语音（p170–p171）
> 当前多数语音系统采用**级联（cascading）流水线**：[[ASR]] → LLM → [[TTS]] 完成「听、想、答」，并配合 VAD、[[嵌入模型]] 等辅助组件实现自然对话与上下文。
> 语音到语音模型（如 OpenAI 的 **gpt-realtime**）在核心 LLM 上直接增加音频消费/生成能力，把流水线统一为单模型——之所以可行，是因为 ASR、LLM、TTS 的架构（尤其 decoder）高度相似。

> [!info] 建议复习原书图表：第 171 页 - 图 6.7 Most voice-based applications use a cascading approach with a multi-model pipeline
> 该页为图表/截图，语料无文字层。上下文：图注后讨论 gpt-realtime 统一单模型的尝试。核心结论是**级联多模型流水线仍是当下主力，其每个环节可独立优化与扩缩（见 7.2.5）**。

> [!warning] 出版时开源语音到语音尚不可用（p171）
> 原文明确：出版时**没有商业可行的开源 speech-to-speech 模型**，而 gpt-realtime 等闭源选项**能力明显弱于、成本明显高于级联多模型方案**。别把这一新兴模态当作当前生产默认选型。

### 6.5 Image Generation Models（p171）

> [!info] 建议复习原书图表：第 171 页 - 图 6.8 Image generation models may accept both text and reference images to create new output images
> 该页为图表/截图，语料无文字层。上下文：紧接进入 6.5 节，说明图像生成与 LLM 在架构、工具、约束与质量评估四方面的差异。核心结论是输入可为文本与参考图的组合，输出在潜空间逐步去噪生成。

> [!note] 与 LLM 的四点根本差异（p172）
> 1. **架构**：少数新模型如 **HunyuanImage-3.0** 更接近 LLM，但多数图像/视频生成模型是**迭代去噪器**，由潜空间中协作的多个小模型组成流水线，而非 LLM 那样统一的 decoder。
> 2. **工具链**：出版时 [[SGLang Diffusion]] 与 **vLLM Omni** 都很新；多数推理直接在更低层用 [[PyTorch]] 或 [[TensorRT]] 实现（模型卡示例通常只用几乎无优化的 [[Diffusers]]）。
> 3. **约束**：图像生成模型比前沿语言模型**小 10–20 倍**，推理**受算力（compute）约束而非带宽约束**；但往往需要选省显存的 kernel 并做 kernel 融合，才能真正到达算力瓶颈（p172）。
> 4. **质量评估**：难以程序化评估；用 VLM 做自动评测只能给方向性信号且可能偏离人类偏好，主流仍是让人类从数千张图中挑选来聚合偏好基准。

#### 6.5.1 Image Generation Kernel Optimization（p172）

**三档性能库（p172–p173）**

| 库 | 定位 |
|---|---|
| [[SGLang Diffusion]] | 面向流行图像/视频生成架构的高性能推理引擎 |
| [[TensorRT]] | 用 NVIDIA 自研 kernel 提供热门模型的黑盒高质量实现 |
| [[PyTorch]] | 通过谨慎的 kernel 选择与融合获得控制权、灵活性与高端性能 |

> [!note] 关键 kernel 选择（p173）
> - **注意力 kernel 最核心**：许多图像生成模型开箱用 [[FlashAttention]] 2，但在 **Hopper 与 Blackwell** 上分别应选 **FlashAttention 3 与 4**。
> - **小 kernel 融合**：RMSNorm 等归一化函数是融合以降低访存开销的好目标。
> - **GEMM 决定算力受限性能**：作用于线性层，一般可安全量化到 **8-bit 浮点**，在 Tensor Core 上获得 **2 倍 FLOPS**；逐模型测试 **CuTe、CUTLASS、DeepGEMM**。
> - **Torch compilation**：带自动 kernel 融合与插件系统以手动插入选定 kernel；编译耗时**数分钟**，应缓存编译结果以加快节点启动。

> [!warning] 编译必须与目标 GPU 同架构进行（p173）
> [[Torch编译]] 针对**执行编译的具体 GPU 型号与架构**生成结果——要在 **B200** 上跑，就必须在 B200 上编译；缓存的引擎也不能跨 GPU 型号/CUDA 版本复用（见 7.2.2）。

#### 6.5.2 One Weird Trick for Faster Image Generation（p174）

> [!info] 建议复习原书图表：第 174 页 - 图 6.9 Recall that diffusion is a step-by-step process and that the general outline of the image is established in early steps
> 该页为图表/截图，语料无文字层。上下文：图注后讲解 skip guidance 技巧。核心结论是**去噪前几步决定大体轮廓与 prompt 遵循度，后几步只补细节**，因此后段可省去 prompt-guided 的那次前向。

> [!note] 中途关闭 classifier-free guidance（p174）
> 图像生成耗时与步数**线性相关**（因此 few-step 与 latent consistency 模型比完整 50-step 快得多，但减步数可能伤质量）。
> 每步去噪以 **batch size = 2** 运行：一次带 prompt guidance、一次不带；guidance 参数控制合并两者时 prompt 引导结果的权重。若 guidance = 0，则无需生成 prompt-guided 那次。
> 技巧：**前几步保留 guidance 确定轮廓，后半程关掉 guidance**。50-step 运行中若跳过最后 20 步的 guidance：
> $$50 + (50-20) = 80 \text{ 次去噪前向，而非 } 100 \text{ 次}$$
> 步数未减、质量通常仍高。其洞见与 6.6.1 视频模型的「按步选择性量化」完全同源：**早期步骤决定轮廓与 prompt 遵循度，后期步骤只精修细节**。

### 6.6 Video Generation Models（p175）

> [!info] 建议复习原书图表：第 175 页 - 图 6.10 Video generation models take text prompts and may take keyframes or other image, audio, and video input
> 该页为图表/截图，语料无文字层。上下文：图注后指出视频生成是要求最高的模态，架构与图像生成类似但每步处理的数据量大得多。核心结论是输入除文本外还可含关键帧/图像/音频/视频，输出为整段视频的潜空间去噪结果。

> [!note] 最高要求模态的硬件与并行基线（p175–p176）
> 尽量用 **Blackwell**（或上市后的 **Rubin**）GPU：大显存支撑 [[上下文并行]]、快速 Tensor Core 做注意力、微缩放数据格式支持更精细量化。
> - 与图像生成相同：潜空间**迭代去噪**，约 **~50 步**，但每步处理的数据量远大于单帧；早期逐帧生成的模型质量与连贯性差，如今在**三维潜空间（width, height, time）**上对整段视频去噪。
> - **计算量分配**：注意力占 **70%–80% 计算时间**，是首要优化目标。
> - **并行/批处理**：算力受限，batching 不像文本生成那样有用；通常**整节点 8 块 GPU、batch size = 1**，8 卡协同一次只生成一条视频。因此无法靠调 batch size 换延迟/吞吐，**提升吞吐与成本的唯一途径是让模型本身更快**。

#### 6.6.1 Attention Optimization and Quantization（p176）

> [!note] kernel 与缓存复用（p176）
> kernel 选择上逐一测试 [[FlashAttention]]、[[DeepGEMM]]、[[CuTe]]、[[CUTLASS]]。语言模型用 KV cache 加速注意力，视频生成则用其他缓存模式复用模型输出：**复用部分注意力计算在实际中可提速 30%–40%**，两条基本路线：
> - **Timestep-based caching**：缓存并复用某些 timestep 的输出，跳过整步。
> - **Transformer-based caching**：缓存并复用 hidden states，跳过 transformer 内部的层。

> [!warning] 缓存算法质量差异极大（p176）
> 原文提醒：不同算法与实现的质量退化范围从「可忽略」到「输出不可用」，**生产使用前必须逐一实测**，不能默认 30–40% 提速是免费的。

> [!note] 量化的对象从权重转向注意力（p176–p177）
> - 对带宽受限的 LLM，量化收益是少搬数据；对算力受限的视频模型，量化收益是**切换到低精度 Tensor Core 获得 2 倍 FLOPS**。
> - LLM 量化聚焦**权重**（大线性层，但只占视频模型很小一部分计算时间）；视频模型量化聚焦**注意力**——注意力是全模型量化风险最高的部分，因为误差会在推理过程中累积；不过视频只有 ~50 步而非自回归的数千次迭代，风险略低但仍需谨慎。
> - 降低质量损失的首选：**blockwise 量化 + 微缩放格式 MXFP8**（Hopper 与 Blackwell 均支持），微缩放能更好**保留对注意力精度影响很大的 outlier 值**。
> - 最精细的做法是**选择性量化**：
>   - **按步**：早期步保留 **FP16**，后期步量化（与 6.5.2 关闭 guidance 同理）；
>   - **按层**：首层与末层保留高精度，只量化中间隐藏层（首末层负责接收输入与产出最终输出，隐藏层中间计算更耐近似）。
> - 落地 kernel：**SageAttention**，一个 8-bit 注意力 kernel，用于视频生成模型的高质量低精度注意力。

> [!warning] 疑似原文笔误（p177）
> 「SageAttention, an 8-bit attention kernel that you can use for **quality low-precision** attention」中 `quality low-precision` 疑为 `high-quality low-precision` 漏字；结合上下文（强调保真）应按「高质量低精度注意力」理解，勿照字面误读为「降低质量」。

#### 6.6.2 Context Parallelism（p178）

> [!note] [[上下文并行]] vs [[张量并行]]（p178）
> 视频生成通常跑在 8 GPU 整节点上，但用 [[上下文并行]] 而非 [[张量并行]]：
> - **复制权重到每块 GPU**：视频模型足够小，8 份权重复制占显存可观但在 **B200** 上可行。
> - **切分的是注意力计算**：用 **ring attention** 一类机制协调，每块 GPU 持有上下文的一段，把中间结果传给环中的下一块 GPU。
> - 多头注意力通常 **8 个或更多 head**，各 head 相互独立，可分开计算后再合并结果。
> - 不止注意力可并行：**VAE（variational autoencoder）潜空间解码**占总推理时间 **3%–5%**，也可跨 GPU 并行。

> [!info] 建议复习原书图表：第 178 页 - 图 6.11 Context Parallelism replicates model weights but shares latent space to compute attention during video model inference
> 该页为图表/截图，语料无文字层。上下文：图注前后解释 ring attention 与 VAE 解码并行。核心结论是**显存换并行：每卡复制全量权重、共享潜空间并切分注意力上下文**，使长视频序列可被 8 卡协同处理。

> [!tip] 趋势判断（p178）
> 随着视频序列变长、模型变大，[[上下文并行]] 等并行策略将持续是视频生成推理最关键的技术。

#### 复习检查清单

- [ ] 1. 生成式 AI 的两大原型是什么？为何前四种模态可直接复用 LLM 引擎，而图像/视频生成不行（p157–p158）？
- [ ] 2. 默写模态分类表（至少 8 行），并说明为什么 TTS 不该用 TTFT、长文件 [[ASR]] 该用什么指标（p157–p158、p169）？
- [ ] 3. [[视觉语言模型]] 的两模块、Mistral Large 3 参数对比、一张高分辨率图约增多少 token，以及从 LLM 继承的五类优化各是什么（p158–p159）？
- [ ] 4. VLM 降采样的 token 倍率是多少？24 fps / 1000 token 的算例如何得出 4 秒 ≈ 10 万 token？视频音频该如何处理（p160）？
- [ ] 5. Omni 模型相对专用模型（如 OCR）的短板是什么？生产 VLM 流水线为什么要各组件独立优化与独立扩缩（p161）？
- [ ] 6. [[嵌入模型]] 的两类流量画像是什么？为何流量足够时应拆成两套系统（p162）？
- [ ] 7. BERT-style 与 LLM-based 嵌入模型的参数界限与定位差异是什么？[[Matryoshka表示]] 解决什么问题（p162–p163）？
- [ ] 8. 为什么不同嵌入模型的向量即使维度相同也不可比较？嵌入推理为何不用 [[前缀缓存]]、[[PD分离]] 和张量并行？最佳引擎、XQA kernel 与 FP8 量化余弦相似度验收阈值各是多少（p163–p164）？
- [ ] 9. Whisper 最大参数量、encoder 输入形式、耗时瓶颈在哪？为何 MIG + [[TensorRT-LLM]] 是合适组合（p164–p165）？
- [ ] 10. 实时 [[ASR]] 的目标往返时延是多少？流式实现位于哪一层、VAD 起什么作用、prefix 复用的前提是什么（p165–p166）？
- [ ] 11. 写出 RTF 定义与原文两个算例（2X、1000X），并给出长文件转写三步流水线（p166–p167）？
- [ ] 12. ASR 幻觉如何自动检测？两种补救手段是什么，为什么其中一种要调高 temperature（p167）？
- [ ] 13. [[说话人分离]] 与 Whisper 在模型类别上有何不同？pyannote 流水线的三类模型与相对转写的耗时倍率是多少（p168）？
- [ ] 14. Orpheus TTS 源自哪个模型？为何 TTS 可量化到 FP8 而 ASR 一般 FP16？音频解码器的 15 ms 动态 batching 与 in-flight batching 限制是什么（p168–p169）？
- [ ] 15. TTS 的 TTFB / 首句时间 / TPS 指标中，实时语音需要多少 tokens/s？单 H100 上 Orpheus 的 TTFB 可低至多少？流式 TTS 的 batch size 与活跃 WebSocket 数如何配比、批量输入为何不宜超过约 30 秒（p169–p170）？
- [ ] 16. 级联语音流水线与 gpt-realtime 的差别是什么？出版时对开源 speech-to-speech 的结论是什么（p170–p171）？
- [ ] 17. 图像/视频生成与 LLM 在架构、工具、约束、质量评估四方面有何差异？为何「算力受限」却仍需省显存 kernel（p171–p172）？
- [ ] 18. 图像生成三档库是什么？FlashAttention 2/3/4 分别对应哪代 GPU？GEMM 8-bit 量化的收益与可选 kernel 库有哪些？[[Torch编译]] 为何要缓存、为何必须在目标 GPU（如 B200）上编译（p172–p173）？
- [ ] 19. 关闭 classifier-free guidance 技巧的原理是什么？50 步跳过最后 20 步 guidance 的算术是多少（p174）？
- [ ] 20. 视频生成为何用 8 GPU / batch size 1？注意力占比与三维潜空间分别是什么？两种缓存复用路线、实测提速区间与质量风险如何（p175–p176）？
- [ ] 21. 视频模型量化为何聚焦注意力而非权重？MXFP8 的作用、按步/按层选择性量化的依据、SageAttention 是什么（p176–p177）？
- [ ] 22. [[上下文并行]] 与 [[张量并行]] 的区别是什么？ring attention 如何协调？VAE 解码占比是多少（p178）？

## Chapter 7: Production（p179）

> [!abstract] 本章主线（p179–p210）
> 推理工程的价值只有在**上线并扛住超高速增长与病毒式流量尖峰**时才兑现（p181）。本章从单实例优化切换到基础设施视角：[[容器化]] 固化已知可用构建（7.1）→ [[自动扩缩]] 匹配副本数与流量并压低 [[冷启动]]（7.2）→ [[多云推理]] 解决全球 GPU 容量、地理延迟、可靠性与合规（7.3）→ 端到端测试与 [[零停机部署]]、成本估算、[[可观测性]]（7.4）→ 客户端延迟、[[异步推理]] 与流式协议（7.5）→ Baseten 平台实践（7.6）。核心提醒：**生产延迟不只来自 prefill/decode，还来自服务器、网络乃至客户端**；从按 token 付费转向自建 GPU 后，成本也不再是线性函数。

> [!info] 建议复习原书图表：第 180 页 - Chapter 7 章节分隔空白页
> 该页为图表/截图，语料无文字层。上下文：p179 为 Chapter 7 标题页，p181 起进入「Production」导言；此页无文字层可提炼，尤其注意 p179 章节标题页也只有标题两行、无其他可提炼正文。

> [!tip] 本章复习定位（p181）
> 用三条主线串联：**「资源怎么来」**（容器/NIM/多云采购）→ **「资源怎么配」**（副本数、并发/批大小、路由与队列、冷启动）→ **「变化如何安全地发生」**（测试、金丝雀、监控、客户端协议）。数字型考点集中在 7.2.5、7.3.2、7.3.3、7.5.1。

### 7.1 Containerization（p181）

> [!note] [[容器化]] 基础术语（p181–p182）
> 把应用与依赖打包成标准化部署产物，消除「在我机器上能跑」。容器轻量是因为**共享宿主机操作系统内核**（此处 kernel 指 Linux kernel，不是 CUDA kernel）。

| 术语 | 定义 |
|---|---|
| Container | 活跃运行（actively running）的隔离环境，隔离应用及其依赖 |
| Image | 可执行包，含运行软件所需的一切 |
| Dockerfile | 人类可读、机器可解释的构建镜像指令文件 |
| Registry | 集中管理、存储、分享、分发镜像的仓库 |

> Docker Hub 是常见 AI 镜像仓库：**Docker Hub 之于镜像 ≈ Hugging Face 之于模型权重 ≈ PyPi 之于 Python 包**；NVIDIA、多家云厂商与 Docker 自身都运营 registry。

**Docker 三层结构（p182）**

| 层 | 内容 |
|---|---|
| Base image | OS 发行版（如 Ubuntu）或 registry 中更复杂的镜像，本身也由多层组成 |
| Additional layers | Dockerfile 指令引入的依赖、应用代码、配置文件等文件系统变更 |
| Container layer | 运行时创建的薄且**短暂**的可写层；容器终止后其中的所有变更丢失 |

> [!tip] 官方基础镜像优先（p183）
> [[vLLM]]、[[SGLang]] 等推理引擎对活跃版本提供官方 base image；一般应从这些经验证镜像起步，而不是从零自建。

#### 7.1.1 Dependency Management（p183）

> [!info] 建议复习原书图表：第 183 页 - 图 7.1 Docker containers are composed of layers, from a base image up to an ephemeral, writable top layer
> 该页为图表/截图，语料无文字层。上下文：正文给出 base/additional/container 三层定义及官方 base image 建议。核心结论是**只有最顶层容器层可写且随容器销毁而丢失，因此依赖必须固化进镜像层以保证可复现**。

> [!note] 镜像必须锁定四类运行时组件（p183–p184）
> 镜像针对**特定 GPU 架构与特定模型**构建，包含：
> 1. **CUDA toolkit 版本**：相互兼容的 CUDA、cuDNN、driver 版本；
> 2. **Python 包**：`torch`、`transformers`、`diffusers` 等；
> 3. **推理引擎**：vLLM、SGLang、[[TensorRT-LLM]] 等的具体版本；
> 4. **系统包**：如 `ffmpeg`，在音频/图像/视频模型中尤为常见。

> [!warning] 镜像要「轻」且要「钉死版本」（p184）
> 推理镜像动辄数 GB，只放严格必要的依赖以加快部署与运行；**pinning versions（精确锁定每个依赖版本）** 才能保证跨环境行为一致、重复构建出同一结果。`uv`、`poetry`、`pip` 会在构建时报告版本冲突并报错，锁定后即抵御上游 breaking changes。

> [!info] 建议复习原书图表：第 184 页 - 图 7.2 Requirements should be pinned to exact versions to prevent future changes from breaking inference containers
> 该页为图表/截图，语料无文字层。上下文：图注前后讨论 pinning 与 `uv`/`poetry`/`pip` 的依赖解析。核心结论是**精确版本锁定是对抗推理生态频繁 breaking changes 的主要手段**。

> [!note] Day-zero 模型的特殊风险（p184）
> 新模型（如 DeepSeek 新版本）发布时，整个推理生态竞相提供 day-zero 支持，工程师常被迫依赖 **nightly 构建或开发者预发布版**，比 stable 版更容易出 bug；**须在发布后数天到数周内基于 stable 依赖重建镜像**。

#### 7.1.2 NIMs（p185）

> [!note] [[NIM]] 的两种形态（p185）
> **NVIDIA Inference Microservices (NIMs)** 是面向热门开源模型的**预构建 Docker 容器**，按「模型 × GPU 架构 × GPU 数量 × 配置」的常见组合提供：
> - **Multi-LLM NIM**：灵活容器，在受支持 GPU 架构上运行一整个模型家族；
> - **LLM-specific NIM**：针对特定模型 + 特定 GPU 调优到最大性能的引擎。
> 三种用法：作为自建起点、作为参考架构学习、或开箱即用的推理服务。

> [!warning] 追求最大控制时别改 NIM（p185）
> 若需要最大自由度，从**较少预设意见的 base image** 自建容器通常优于改造 NIM。

### 7.2 Autoscaling（p185）

> [!note] 目标与 Kubernetes 分层（p185–p187）
> [[自动扩缩]] 目标：**始终有足够资源满足所有请求、守住延迟 SLA，同时不为闲置 GPU 花钱**。
> 系统基于 **Kubernetes**（开源容器编排系统）+ 集群级计算供给/调度系统；每个 replica 跑在自己的 instance（含容器所需 GPU 等硬件）上。集群分两部分：
> - **Control plane**：做路由与扩缩决策；
> - **Worker plane**：运行实际容器化应用。

> [!info] 建议复习原书图表：第 186 页 - 图 7.3 / 图 7.4（无自动扩缩 vs 强自动扩缩）
> 该页为图表/截图，语料无文字层。上下文：图注指出无自动扩缩会在流量低谷浪费资源、在尖峰错过 SLA；强自动扩缩让资源匹配需求。核心结论是**副本数必须随流量动态调整，静态副本数无法同时兼顾成本与 SLA**。

> [!info] 建议复习原书图表：第 187 页 - 图 7.5 Kubernetes clusters have a single control plane that orchestrates multiple workers
> 该页为图表/截图，语料无文字层。上下文：图注前后给出 control plane / worker plane 职责划分。核心结论是**决策面与执行面分离**，一个 cluster 可承载多个模型的多个副本。

**两类扩缩信号（p187–p188）**

| 信号 | 依据 | 特性 |
|---|---|---|
| Utilization | GPU 显存/算力使用率 | **滞后指标**；与流量不总一致：少数含数十万未缓存 token 的 prefill 请求，可能比大量高缓存命中的小请求利用率更高 |
| Traffic | 系统中正在处理的请求数 | 可**主动（proactive）**决策 |

> 应**两者结合**使用。

**流量型自动扩缩的五个配置项（p188）**

| 配置项 | 含义 |
|---|---|
| Min replicas | 无论流量如何都保持运行的最小副本数 |
| Max replicas | 高流量时最多可分配的副本数 |
| Autoscaling window | 测量流量并做决策的滑动时间窗 |
| Scale down delay | 触发缩容建议后再等待多久，以防又一波尖峰 |
| Concurrency target | 单个副本可同时处理的请求数 |

> [!warning] 缩容延迟的两难（p188）
> 增大 `scale down delay` 可避免尖峰流量下的过早缩容，但流量真正回落后会造成不必要的开支。

#### 7.2.1 Concurrency and Batch Sizing（p188）

> [!note] 三种 batching 对比（p188–p190）

| 方式 | 机制 | 延迟特征 |
|---|---|---|
| Static batching | 等 batch 填满才开始推理 | 早到的请求等待最久 |
| Dynamic batching | 等 batch 填满**或**超过设定时间即开始推理 | 用超时截断等待 |
| Continuous batching | 持续推理，有 slot 空出就换入新请求；在 **token 级** batching | 相对 static 最小化延迟；vLLM、SGLang 实现 continuous batching，[[TensorRT-LLM]] 称为 **in-flight batching** |

> [!info] 建议复习原书图表：第 189 页 - 图 7.6 Static batching / 图 7.7 Dynamic batching
> 该页为图表/截图，语料无文字层。上下文：图注分别说明「填满才跑」与「超时即跑」。核心结论是**等待策略决定队头延迟：static 最差，dynamic 用截止时间兜底**。

> [!info] 建议复习原书图表：第 190 页 - 图 7.8 Continuous batching operates at the token level, switching in new requests as old requests finish
> 该页为图表/截图，语料无文字层。上下文：图注后说明 batch size 的延迟/吞吐权衡及扩缩联动。核心结论是**token 级换入换出消除整批等待**，使并发能力可直接映射到副本并发目标。

> [!note] 批大小与扩缩配置必须对齐（p190）
> 增大 batch size 提升总吞吐，但**每用户延迟变差**；须针对模型、实例、延迟目标与预算实测多个 batch size。控制端两处数值应一致：**autoscaling 的 `concurrency target` = replica 级的 `batch size`**。
> 扩缩信号：所有活跃副本达到最大并发 → 扩；若大量副本跑着半满 batch → 缩。

#### 7.2.2 Cold Starts（p190）

> [!note] [[冷启动]] 四段构成（p190–p191）

| 阶段 | 内容 | 谁可优化 |
|---|---|---|
| GPU procurement | 多快把 GPU 加入集群并分配给模型 | 主要看云厂商；节点启动时间可写入合同谈判；若有 warm node 池在模型间弹性切换则可自控 |
| Image loading | 多快把容器镜像拉到新实例 | 减小镜像、提高带宽 |
| Model loading | 多快把权重加载进容器 | 减小权重（[[量化]]）、提高带宽 |
| Engine startup | 多快启动推理引擎（含编译时间） | 缓存编译好的引擎 |

> 冷启动越慢，越不敢放心缩容，结果就是过度预置资源（over-provisioning）。

> [!info] 建议复习原书图表：第 191 页 - 图 7.9 Each step in the cold start process adds to the overall timeline
> 该页为图表/截图，语料无文字层。上下文：图注前后逐项拆解 GPU procurement / image / model / engine 四阶段。核心结论是**冷启动是串行累加的时间线，必须逐段优化，任何一段慢都会拖住整个弹性能力**。

> [!note] 权重加载的带宽策略（p191–p192）
> 加载镜像与权重本质是**写入数十到数百 GB 数据**的速度问题：要么变小，要么加带宽。
> - 过去小模型常把权重 bake 进镜像简化缓存；如今模型动辄数百 billion 参数，**权重远大于镜像，应分开加载**。
> - 从 Hugging Face 等第三方加载受其 egress 限制；放 S3 桶则引入网络延迟与传输费用。
> - 加载数百 billion 参数模型需要 **GB/s 级带宽**，最佳做法是**同 datacenter 内、物理上靠近 GPU 实例的节点经网络缓存加载**。
> - [[量化]] 权重除省显存外也直接加快冷启动加载。

> [!warning] 编译引擎缓存的环境强绑定（p192）
> [[vLLM]]/[[SGLang]] 启动快，但 [[TensorRT-LLM]] 与 [[Torch编译]] 优化模型需针对特定硬件编译（常耗**数分钟**），缓存引擎可大幅缩短冷启动；但缓存引擎**只能在与构建时完全相同的 GPU 型号、CUDA 版本与软件依赖环境下运行**。

#### 7.2.3 Routing, Load Balancing, and Queueing（p192）

> [!note] Router 与 Load Balancer 的分工（p192–p193）

| 组件 | 粒度 | 回答的问题 |
|---|---|---|
| Router | 请求级（request level） | 「这条请求**应该**去哪里？」 |
| Load balancer | 系统级（system level） | 「这条请求**可以**去哪里？」 |

> 复杂系统中路由贯穿全栈，并在关键节点插入负载均衡器维持系统稳定。

> [!warning] 按请求数均分并不均衡（p193）
> 3 副本 12 请求 ≠ 每副本 4 请求：若多数请求仅 **100 input tokens**，一个 **10,000 input tokens** 的请求就会打破平衡；且有些请求更适合特定副本。

**智能路由的两类典型感知（p193）**

- **KV cache-aware routing**：把请求导向 [[KV缓存]] 中已有匹配前缀的副本（配合 [[前缀缓存]]）。
- **LoRA-aware routing**：把请求导向内存中已加载目标 LoRA 微调权重的副本。
- 可结合推理引擎信息与 **[[NVIDIA Dynamo]]** 等编排器，按序列长度、prefix、LoRA 需求路由。

> [!note] 队列是新副本上线前的缓冲（p193）
> 流量超过当前容量时，用**队列**暂存请求等待扩容或资源释放：标准 FIFO，也可实现**优先级队列**（如付费用户优先于免费用户）。关键细节：**新副本上线后队列必须立刻感知到它们**，并立即给每个新副本分配最多到其并发上限的排队请求，避免请求继续在老副本上干等。

#### 7.2.4 Scale to Zero（p194）

> [!note] [[Scale to Zero]] 的两个前提与适用面（p194）
> 无流量时缩到 **0 个活跃副本**，有流量时自动拉起。两个前提：
> 1. **快速 [[冷启动]]**（用户可能正在线等）；
> 2. **健壮队列**（在副本拉起前托住请求）。

| 适合 | 不适合 |
|---|---|
| 开发/测试（突发式测试、首请求延迟无所谓） | 延迟敏感 + 轻量且**无规律**流量的生产应用 |
| 周期性流量：仅某国工作时间被访问的 agent、每日批处理离线系统 | 应先用 pay-per-token API，等规模更大再上专用基础设施 |

> [!warning] 别用 scale to zero 掩盖「还没到自建规模」（p194）
> 原文直言：若靠 scale to zero 压低延迟敏感应用的成本，通常说明该 AI 应用**尚不适合专用基础设施**，应继续用按 token 计费 API。

#### 7.2.5 Independent Component Scaling（p194）

> [!note] 多模型多阶段流水线要逐组件扩缩（p194–p195）
> 一次请求可能跨越多个模型与步骤，各步硬件需求与扩缩参数不同：VAD 只需很弱的 GPU，为其切块的 [[ASR]] 转写模型需要更强 GPU，处理转写文本的 LLM 可能需要**多 GPU 整节点**。应**拆解扩缩决策、每步独立扩缩**以对齐资源，同时避免瓶颈与过度预置。

> [!warning] 独立扩缩 ≠ 跨集群拆分：同集群的 10 ms vs 50 ms 算例（p195）
> 流水线中**每个模型仍应跑在同一 cluster**。原文算例：集群内消息 **10 ms**、跨集群 **50 ms**，差值 **40 ms**；一条 5 步流水线累计多出 $40 \times 5 = 200\text{ ms}$，占 **1 秒延迟 SLA 的 20%**。因此组件独立扩缩是在集群内分包副本，而不是把各阶段分到不同区域。

> [!info] 建议复习原书图表：第 195 页 - 图 7.10 Independent component scaling gives each model access to appropriate resources and individual scaling
> 该页为图表/截图，语料无文字层。上下文：图注后给出同集群约束与 10 ms/50 ms 算例。核心结论是**按组件右尺寸配资源与扩缩，但所有组件同集群部署以守住跨步网络延迟**。

### 7.3 Multi-Cloud Capacity Management（p195）

> [!note] 真多云 vs 烟囱式多云（p195–p197）
> 简单把不同云上的算力堆成孤岛，无法跨云灵活调度、迁移工作负载既繁琐又易错；**真正的 [[多云推理]] 需要多区域、多Provider 的「bin packing」工具**，把不同算力池视作可互换资源，具备全局视角、自愈与全局调度（类似单集群内的 Kubernetes）。
> 收益四项：**Capacity**（合并多家容量，更易拿到 GPU）、**Redundancy**（跨 Provider 抗故障）、**Latency**（靠近终端用户）、**Compliance**（数据主权与监管要求）。
> 架构两层：
> - **Control plane**：处理模型部署与全局扩缩决策，接收实时事件流；
> - **Workload planes**：处理直接推理流量与集群内扩缩决策，上报利用率与需求。
> 职责分离保证各 workload plane 可独立服务流量；控制面或某一个 workload plane 出事时，其余工作负载不受影响。

> [!info] 建议复习原书图表：第 196 页 - 图 7.11 A multi-cloud approach extends the idea of control and workload planes to a multi-cluster, multi-region system
> 该页为图表/截图，语料无文字层。上下文：图注前后定义 control plane / workload planes 的职责隔离。核心结论是**把单集群的控制面/工作负载面分离思想扩展到多集群多区域，使局部故障不连带全局**。

#### 7.3.1 GPU Procurement（p197）

> [!note] 三类供应商与三种采购机制（p197–p198）

| 供应商类型 | 代表 |
|---|---|
| Hyperscalers | AWS、GCP |
| Neoclouds | Coreweave、Nebius |
| Resellers | SF Compute Company |

> 各家在容量、可得性、可靠性上差异明显：hyperscalers 通常溢价；所有 Provider 都存在**成本 vs uptime SLA / 支持 / 区域可得性 / 实例配置 / 集群规模**的权衡。大集群尤其难拿，很多厂商把抢手 GPU 的大头分配给长期预订的大客户，因此常需**跨多家云**才能在正确区域凑够 GPU。

| 采购机制 | 机制 | 代价 |
|---|---|---|
| Reserved | 数百/数千块 GPU 预订数月或数年 | 折扣价，需提前锁定 |
| On-demand | 按需单实例，受配额限制 | 每小时单价较高 |
| Spot | 折扣按需实例，按约定通知期（常为数分钟）可被抢占 | 可能被中断 |

> [!tip] 大规模推理的典型组合（p198）
> **低成本 reserved 作基线 + on-demand/spot 承接流量峰值**，并把 GPU 分布在多个区域集群以贴近终端用户；GPU procurement 速度主要是云厂商的函数，节点启动时间属于可谈判合同条款（见 7.2.2）。

#### 7.3.2 Geo-Aware Load Balancing（p198）

> [!note] 跨时区延迟经验法则（p198）
> 全局多集群需要 global load balancer：既不能让请求在某队列干等而别处有空闲容量，也不能习惯性地把新加坡请求发到旧金山。
> **经验法则：请求每穿越一个时区约 5 ms**；因此**纽约 → 旧金山单向约 15 ms**。在极紧的延迟预算下，工作负载必须尽量贴近终端用户运行。

#### 7.3.3 Building for Reliability（p198）

> [!note] GPU 故障率与 Llama 3 实测数据（p198–p199）
> 硬件故障是常态。Llama 3 论文（Grattafiori et al., 2024）披露：在 **16,000 块 GPU 上运行 54 天**期间经历 **419 次非预期中断**（主要源于硬件故障），约等于**每 50,000 GPU-hours 一次故障**。
> $$16000 \times 54 \times 24 = 20{,}736{,}000\ \text{GPU-hours} \div 419 \approx 49{,}489 \approx 50{,}000$$
> 但这并不宽裕：**单个 8 GPU 节点跑满一整年 = 8 × 8760 = 70,080 GPU-hours > 50,000**，因此推理工程师**必须预期硬件故障**。
> GPU 健康是**节点级**问题：一块 GPU 故障后，同节点其他 GPU 常随后失效或需下线维护；应主动记录故障、**cordon 节点、cycling pods**，维持集群健康；云厂商的计划内维护与计划外停机同样要设防。

**多云高可用的两种姿态（p199–p200）**

| 姿态 | 机制 | 特点 |
|---|---|---|
| Active-active | 多区域/多集群**同时**服务在线流量 | 任一 plane 故障时流量无缝由其他 plane 承接 |
| Active-passive | 「热备」集群/区域保持就绪但空闲 | 主 plane 故障后切流到备用 plane |

> [!info] 建议复习原书图表：第 199 页 - 图 7.12 Root cause of failures when training Llama 3, adapted from “The Llama 3 Herd of Models” (Grattafiori et al., 2024)
> 该页为图表/截图，语料无文字层。上下文：图注前后给出 16,000 GPU / 54 天 / 419 次中断的数字与「每 50,000 GPU-hours 一次故障」结论。核心结论是**硬件故障由多种根因频繁引发，可靠性必须作为架构前提而非例外处理**。

#### 7.3.4 Security and Compliance（p200）

> [!note] 三大保护对象与最简降险动作（p200）
> 1. **User data**：用户输入与模型输出都要保护；
> 2. **Model weights**：微调/专有模型的权重是核心商业机密；
> 3. **Infrastructure**：GPU 本身与「智能访问权」都是滥用目标。
> 最直接的降攻击面措施：**不存储用户输入与模型输出**（若有日志或为未来训练留存数据的协议则可能做不到）。
> 其余做法与其他容器化工作负载一致：数据加密、容器安全、网络与访问控制、工作负载隔离，并由**广泛的第三方渗透测试**验证——仍是黄金标准。

> [!note] 合规与数据驻留（p200–p201）
> 要拿到 **SOC 2 Type II** 等认证或满足 **HIPAA** 等法规，底层 Provider 通常也必须合规，因此**多云具备把工作负载迁到合规 Provider 的能力**很有价值。多集群还可满足**数据驻留（data residency）**：例如在 Toronto 附近和一个 New York 附近各设集群，使加拿大数据留在本国、美国数据留在美国，同时对该地理区域用户保持低延迟。

### 7.4 Testing and Deployment（p201）

> [!note] 三种端到端测试策略（p201）
> 配置推理引擎时已做副本级测试与 benchmark，上线前还须**端到端**测试：

| 策略 | 做法 |
|---|---|
| Manual testing | 写脚本（或点按钮）向推理服务发送合成流量 |
| Load testing | 自动发送大流量，检验扩缩能力与性能保持 |
| Shadow traffic | 把线上真实流量复制到测试部署，在真实条件下测性能 |

> 测试成本包含工程时间与测试用 GPU，应控制开销：例如 shadow traffic 可**先随机抽样一小部分生产流量**，再做**较短时长**的压测；同时注意 AI 产品使用量通常呈**日周期与周周期**波动。

#### 7.4.1 Zero-Downtime Deployment（p202）

> [!note] [[零停机部署]]：蓝绿 vs 金丝雀（p202–p203）

| 策略 | 机制 | 大规模推理下的代价 |
|---|---|---|
| 蓝绿部署（blue-green） | 蓝（原）与绿（新）两套完全相同环境，绿就绪后全量切流，蓝保留待回滚 | 若蓝用 **100 GPU**，绿也需**额外 100 GPU**，大规模推理下成本与容量难以承受 |
| 金丝雀部署（canary） | 渐进把在线流量切到新部署，边切边监控 | GPU 开销小；配合自动扩缩，生产系统流量下降会自动缩掉部分副本 |

**金丝雀 4 步（p202–p203）**

1. 构建新推理服务部署并使其准备好接收请求。
2. 将**小比例**在线流量导向新服务。
3. 监控新服务是否正确处理流量，有问题立即回滚。
4. 逐步加大流量并持续监控，直到新部署承接 **100%** 流量。

> [!info] 建议复习原书图表：第 202 页 - 图 7.13 Iteratively shifting traffic over to the new deployment prevents multiple issues during inference service updates
> 该页为图表/截图，语料无文字层。上下文：图注后给出金丝雀 4 步流程。核心结论是**渐进切流 + 每阶段监控/回滚**，用少量额外容量换取大规模推理下的安全更新。

> [!warning] 金丝雀 + 自动扩缩的隐藏陷阱（p203）
> 无流量时新部署会默认缩到 `min replicas`；整个金丝雀过程中**必须确保新部署有足够活跃副本**，否则用户请求会排队并出现延迟尖峰，直到扩容完成。切流速度可快（几分钟）也可慢（逐阶段确认稳定）。

#### 7.4.2 Cost Estimation（p203）

> [!note] 成本心智切换：线性 token 账单 → 多变量基础设施（p203–p205）
> 公共 API 成本 = **每百万 token 单价 × token 用量**，虽有缓存命中/未命中与高用量折扣等变量，本质上仍是**用量的线性函数**。
> 自建专用 GPU 后，成本变成多变量函数，带来控制权但也难估算：
> - **Batch sizing**：为低延迟（小 batch）还是高吞吐（大 batch）优化；
> - **Traffic patterns**：流量是持续打满活跃 GPU，还是大量容量闲置；
> - **Sequence lengths**：请求平均与离群的输入/输出 token 数。
> 更有效的做法：**把 API token 价格换算成总成本，再与专用部署总成本对比**，而不是反过来从 GPU 账单硬凑「每 token 单价」（输入/输出 token 价格不同，反推很别扭）。

> [!info] 建议复习原书图表：第 204 页 - 图 7.14 / 图 7.15（按 token API 与专用部署的总成本估算公式）
> 该页为图表/截图，**公式以图片形式呈现、语料无文字层**，故不抄录或杜撰公式符号。上下文：正文指出估算应取**至少一周**的长时间窗以抹平使用波动，并需把**构建与维护推理系统的工程时间**计入 GPU 成本，得到完整 **TCO（total cost of ownership）**。复习原书时请直接对照这两条公式。

> [!warning] 别忘了工程时间与长时窗（p204–p205）
> 只算 GPU 账单会低估 [[TCO]]：可靠性、安全性与控制权带来的收益，需以**工程人力投入 + GPU 成本**共同衡量；估算窗口**至少一周**。

#### 7.4.3 Observability（p205）

> [!note] [[可观测性]] 的七类指标（p205）

| 指标 | 具体内容 |
|---|---|
| Total volume | 模型部署收到的请求数 |
| Request and response sizes | 输入/输出序列长度 |
| Response codes | 2XX / 4XX / 5XX 计数 |
| Latency | TTFT、TPS、端到端延迟，按 **P50 / P90 / P99** 统计 |
| Replica count | 正在服务流量的实例数 + 正在启动的实例数 |
| Utilization | CPU、主机内存、GPU、GPU 显存利用率 |
| Queue depth | 异步系统中排队等待的请求数 |

> [!note] 指标必须联动看，日志与告警要融入现有体系（p205–p206）
> 指标相互依赖：延迟尖峰可能源于请求量，也可能源于输入序列变长；**放在一起看才知道「发生了什么」以及「为什么」**。排障需要 server logs 与记录服务变更的 audit logs 实时信息。可观测性**不能孤立建设**，应与 **Grafana、Datadog、PagerDuty、Sentry** 等既有监控告警工具深度集成，把推理信息放进整个应用的上下文。

### 7.5 Client Code（p206）

> [!note] 调用链两端与常见客户端（p206）
> - **Client**：发起请求的浏览器、agent 或应用；**Server**：处理请求并返回模型结果的推理服务。
> - 行业事实标准是 **OpenAI SDK**（同时支持众多兼容 Provider），此外 **LangChain、Vercel AI SDK、LiteLLM、LlamaIndex** 等框架/库也充当客户端。
> 无论自研还是用库，都可能引入延迟开销或吞吐瓶颈；实时应用还可能需要 HTTP 之外的协议（如 WebSocket）。

> [!info] 建议复习原书图表：第 206 页 - 图 7.16 On-server inference time is just a fraction of the end-to-end latency for a given request
> 该页为图表/截图，语料无文字层。上下文：图注即核心结论——**服务端推理时间只占端到端延迟的一部分**，因此客户端、网络与握手也必须纳入优化。

#### 7.5.1 Client Latency Overhead（p207）

> [!warning] TLS 握手可吃掉 ≥10% 延迟预算（p207）
> 视客户端网络与协议而定，建立 client-server 会话需**几十毫秒**。在 **P95 端到端延迟 SLA = 300 ms** 的高性能系统中，一次 **TLS 握手就至少占 10%** 的预算，且发生在推理开始之前。
> 对策：**[[会话复用]]**——同一客户端的后续请求复用已有会话。OpenAI SDK 已在底层静默实现；为非常规模态自研客户端时必须主动遵循这一最佳实践。

#### 7.5.2 Asynchronous inference（p207）

> [!note] [[异步推理]]：以吞吐换即时响应（p207）
> 批量文档处理、语料嵌入等吞吐型、非延迟敏感场景适合切换为异步作业，即 **fire and forget**。
> - 普通同步请求有超时（一般**几分钟**），超时即失败；
> - 异步作业**立即确认请求**，稍后把结果回调到原请求中提供的 **webhook**；
> - 异步作业仍有时限，但通常以**小时**而非分钟计；
> - 与强大的服务端**队列**配合，让高吞吐、延迟不敏感系统更稳健高效。

#### 7.5.3 Streaming and Protocol Support（p207）

> [!info] 建议复习原书图表：第 208 页 - 图 7.17 One-time HTTP requests and responses are a good fit for use cases like text chat, but not for continuous streaming
> 该页为图表/截图，语料无文字层。上下文：图注后指出语言模型用 HTTP 流式输出即可，但实时语音/视频需要双向连续流。核心结论是**一次性 HTTP 请求-响应适合文本聊天，双向连续流需要持续连接协议**。

**两种主流双向流式协议（p208–p209）**

| 协议 | 适用 | 特点与代价 |
|---|---|---|
| [[WebSocket]]s | 流式场景且**不需要强 schema 约束** | 适合音频等**非结构化实时数据**，服务端自行解析并向下游处理；服务器可支持的客户端数为**固定的、开发者可配置的上限**，达到上限后新连接必须等空位或等新副本扩起 |
| [[gRPC]] | **定义良好的服务间通信** | 双向流式但传输**结构化数据**，必须遵循预定义 schema，省去解析负担；额外校验层使其**比 WebSocket 略慢** |

> [!info] 建议复习原书图表：第 208 页 - 图 7.18 WebSockets establish a continuous connection for unstructured data like audio streams
> 该页为图表/截图，语料无文字层。上下文：图注后说明 WebSocket 的固定并发客户端上限与扩容等待。核心结论是**连接并发上限直接绑定到副本并发/批大小配置**（呼应 6.4.1 与 7.2.1）。

> [!info] 建议复习原书图表：第 209 页 - 图 7.19 gRPC establishes a continuous connection for well-defined service-to-service communication
> 该页为图表/截图，语料无文字层。上下文：图注前对比 gRPC 的预定义 schema 与略高延迟。核心结论是**用一点点速度换结构化校验与免解析的服务间契约**。

### 7.6 Production Inference with Baseten（p210）

> [!note] [[Baseten]] 的定位与四根支柱（p210）
> Baseten 是 **2019 年**成立的 AI 基础设施公司，聚焦开放模型与自定模型的高性能、高可用推理，也提供预训练、后训练与强化学习平台；服务 Cursor、World Labs、Notion、OpenEvidence、Clay、Abridge、Gamma、Ambience、Writer 等客户。作者总结其交付最快 mission-critical 推理的四根支柱：
> - **Performance**：由 Baseten Inference Stack 支撑的规模化稳定低延迟；
> - **Infrastructure**：可靠多云部署、快速且细粒度的自动扩缩、稳健安全；
> - **Tooling**：直观高效的开发者体验，含日志、可观测性、程序化访问；
> - **Applied expertise**：forward deployed engineers 动手实施与协助。

> [!warning] 本节为厂商自述，非技术规范（p210）
> 7.6 是作者所在公司的介绍与招聘段落（https://baseten.com/careers），**不含可验证的调优参数或命令**，复习时不必当作技术考点；本章实操要点以 7.1–7.5 为准。

#### 复习检查清单

- [ ] 1. [[容器化]] 的四个术语与 Docker 三层结构分别是什么？为什么说容器轻量（p181–p182）？
- [ ] 2. 推理镜像必须锁定的四类运行时组件是什么？为何要 pinning versions、day-zero 模型有何额外风险？[[NIM]] 的两种类型与三种用法是什么，何时不宜改造 NIM（p183–p185）？
- [ ] 3. [[自动扩缩]] 的目标是什么？Kubernetes 的 control plane 与 worker plane 各做什么（p185–p187）？
- [ ] 4. Utilization 与 Traffic 两类扩缩信号有何差异？流量型扩缩的五个配置项是什么，`scale down delay` 的两难在哪（p187–p188）？
- [ ] 5. 默写 static / dynamic / continuous 三种 batching 的机制与延迟差异，连续 batching 在 vLLM/SGLang/TensorRT-LLM 中分别叫什么（p188–p190）？
- [ ] 6. Batch size 如何权衡延迟与吞吐？为什么 `concurrency target` 应与 replica 的 batch size 对齐，扩缩上下限信号各是什么（p190）？
- [ ] 7. [[冷启动]] 的四段构成是什么？哪些段主要由云厂商决定？为何小模型可 bake 权重而大模型不行，多百 billion 参数模型需要什么量级的加载带宽与最佳加载路径（p190–p192）？
- [ ] 8. 编译引擎缓存为何有用、又为何严格要求 GPU 型号/CUDA/依赖完全一致（p192）？
- [ ] 9. Router 与 Load Balancer 各回答什么问题？「3 副本 12 请求」为何不能简单均分，KV cache-aware 与 LoRA-aware 路由各解决什么？队列在扩容期间起什么作用、新副本上线后如何配合（p192–p193）？
- [ ] 10. [[Scale to Zero]] 的两个前提、适用与不适用场景是什么？原文对延迟敏感轻量流量给出的建议是什么（p194）？
- [ ] 11. 为何多阶段流水线要独立组件扩缩，却又必须同集群？10 ms/50 ms/5 步/1 s SLA 的算例是多少（p194–p195）？
- [ ] 12. 真[[多云推理]]与烟囱式多云的区别、四项收益、control plane 与 workload planes 的职责分离各是什么（p195–p197）？
- [ ] 13. 三类 GPU 供应商与 reserved / on-demand / spot 三种采购机制各是什么？大规模推理的典型组合是什么？地理感知负载均衡的经验法则（每时区毫秒数、纽约→旧金山单向）是多少（p197–p198）？
- [ ] 14. Llama 3 的 16,000 GPU / 54 天 / 419 次中断如何导出「约每 50,000 GPU-hours 一次故障」？为什么 8 GPU 节点跑一年仍超过这一数字（p198–p199）？
- [ ] 15. Active-active 与 Active-passive 的区别是什么？GPU 故障为何是节点级问题，应如何处理（p199–p200）？
- [ ] 16. 安全合规的三大保护对象、最简降攻击面动作、黄金标准措施、SOC 2 Type II/HIPAA 与 Toronto/New York 数据驻留例子各是什么？三种端到端测试策略是什么，如何控制测试成本（p200–p201）？
- [ ] 17. 蓝绿部署在大规模推理下为何不可取？[[零停机部署]] 金丝雀的 4 步与自动扩缩下的副本陷阱各是什么（p202–p203）？
- [ ] 18. API 线性成本与专用部署多变量成本有何差异？应如何比较两者，估算时窗与 [[TCO]] 还需计入什么（p203–p205）？
- [ ] 19. [[可观测性]] 的七类指标是什么？为什么要联动看指标，日志与哪些既有工具集成（p205–p206）？
- [ ] 20. 300 ms P95 SLA 下 TLS 握手占多少预算？[[会话复用]] 如何规避（p207）？
- [ ] 21. [[异步推理]] 与同步请求的超时、结果返回机制有何差异？为何要配队列（p207）？
- [ ] 22. [[WebSocket]] 与 [[gRPC]] 在数据类型、schema 校验、速度、并发上限上有何区别（p208–p209）？

## Appendix A: Inference Glossary（p211）

> [!abstract] 附录主线（p211–p231）
> 本附录是全书 213 条术语的**可复习索引**，按字母序从 Activation function（p213）到 Workload plane (multi-cloud)（p231）；PDF p211 为 Appendix A 标题页、p212 为空白页，正文起于 p213。术语分布高度集中在四条主线：**服务指标与调度**（[[TTFT]]/[[ITL]]/[[TPS]]/[[连续批处理]]/[[PD分离]]）、**显存与计算瓶颈**（[[KV缓存]]/[[Prefill]]/[[Decode]]/[[算术强度]]/[[Roofline模型]]）、**并行与硬件**（[[张量并行]]/[[专家并行]]/[[流水线并行]]/[[NVLink]]/[[HBM]]/[[VRAM]]）、**优化技术**（[[量化]]/[[推测解码]]/[[前缀缓存]]/[[FlashAttention]]）。复习时按这四条主线反查表格，比按字母序硬背更有效。

> [!warning] 页码口径（p211–p259 通用）
> 目录与正文页眉使用**原书印刷页码**，本笔记标题与正文一律标注 **PDF 物理页码 pXX**，二者偏移固定为 **+2**（如印刷 p211 = PDF p213，印刷 p257 = PDF p259）。附录 A 的表内「PDF 页」列即该术语定义所在的物理页。

> [!tip] 复习定位与方法（p213–p231）
> 本附录不新增技术论证，而是把前 7 章的概念压成「**名称 → 一句话机制 → 关键数值/单位 → 关联术语**」。复习目标：看到任意术语能在 10 秒内说出它解决什么瓶颈、属于 prefill 还是 decode、以及它与哪些术语成对出现（如 [[Prefill]]↔[[Decode]]、[[TP]]↔[[EP]]↔[[PP]]、[[SLA]]↔[[SLO]]）。

> [!note] 术语覆盖与原文交叉引用（p213–p231）
> 原文实际收录 **213 条**定义（含 3 组同义/互指重复：[[Large Language Model (LLM)]] 与 `LLM`、[[Continuous batching (in-flight)]] 与 `In-flight batching`、`GPU node` 与 `Node`，后者合并为一行），下表逐条覆盖、零遗漏。核心术语加双链，关键数字（192 GB、8 TB/s、1800 GB/s、4:3、2:4、600、8/7、72/36 等）均照原文保留。

> [!warning] 两处「看起来该有、原文却没有」的条目（p213–p231）
> 1. **TPOT（Time Per Output Token）未被原文单列**：原文收录的是 [[TTFT]]、TTFB、[[ITL]]、[[Perceived TPS]]/[[TPS]]。复习时可由 [[ITL]] 推导：稳态 decode 下 `TPOT ≈ ITL = 1 / Perceived TPS`（单位秒/token），例如 ITL = 2 ms 对应 500 TPS（p222），**不要声称 TPOT 是原文词条**。
> 2. **没有独立的 `Majority` 词条**：`Majorly` 仅作为程度副词出现在 Prefix caching（「Majorly improves TTFT」，p226），`Most inference is dense, not sparse` 出现在 Sparsity (FLOPS)（p228）；两处均非术语条目，勿据此造词。

**A1. 模型、架构与生成范式（p213–p231）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| Activation function | （基本）可微非线性函数，如 ReLU，插在线性层之间，防止多层网络塌缩成一次 matmul | p213 |
| Agent | 采取动作而非只提供信息的 AI 应用；工作流通常含多次推理调用、跨模型与模态，并需访问工具 | p213 |
| AI-native application | 核心 UX 与价值依赖生成式模型的产品；推理选型由模态、延迟预算、单位经济性、使用模式等应用约束**向下游决定** | p213 |
| [[Attention]] | Transformer 核心机制：经 Q/K/V 投影与 softmax 关联当前 token 与前序 token；因算力与显存开销大，是首要优化目标 | p213 |
| [[Autoregressive token generation]] | 逐 token 迭代生成，每个 token 依赖此前所有 token；拆为 [[Prefill]]（处理输入）与 [[Decode]]（生成输出）两阶段 | p214 |
| Causal language model (CLM) | decoder-only transformer，给定前文预测下一个 token；本书所有生成式 LLM 均为 CLM | p215 |
| Chat template | 模型特定的消息格式化与序列化：角色、分隔符、序列起止 token | p216 |
| Classifier-free guidance | 图像生成每步平衡无条件与 prompt 条件去噪；低 guidance 更有创意，高 guidance 更贴合 prompt | p216 |
| CLIP (text encoder) / [[CLIP]] | 早期图像流水线（如 [[SDXL]]）的文本/图像编码器；现代系统常换成完整 LLM 以提升 prompt 理解 | p216 |
| Closed model | 权重不可得的专有模型，如 GPT-5、Claude Sonnet、Google Gemini | p216 |
| Compute‑bound / [[Compute-bound]] | 受可用 FLOPS 而非显存带宽限制的算法；LLM prefill 与图像/视频生成通常属于此类 | p216 |
| Context window | 单次请求中模型可处理的输入 + 推理 + 输出的最大 token 数 | p216 |
| Cross-attention | 用一个序列的 Q 条件化另一序列的 K/V（如文本条件化图像）；常见于多模态与去噪流水线 | p217 |
| [[Decode]] | LLM 推理中**带宽受限**阶段：自回归循环每次前向只吐出 1 个 token | p218 |
| Denoising model | 扩散流水线核心，把潜空间噪声迭代细化为图像或视频 | p218 |
| Distillation / [[Distillation]] | 训练小 student 模仿大 teacher 的**概率分布**而非仅最终输出，以更少参数保留行为 | p218 |
| [[Embedding model]] | 把文本/图像编码为定长向量用于语义相似度，服务 [[RAG]] 与 agent 记忆；现代变体常用 LLM 骨架与 [[Matryoshka表示]] | p219 |
| Encoder | 把原始输入转为内部表示的网络（如 Whisper 中的音频特征），在 encoder-decoder 模型中与 decoder 配对 | p219 |
| Few-step image generation | ≤ 8 步即可出可用图像，快 80%–90%，但质量有明显取舍；适合实时应用 | p219 |
| Fine‑tuning | 把预训练基座适配到特定领域，常使**更小的模型**也能满足质量要求 | p219 |
| [[Foundation model]] | 在广域数据上训练、可作为多下游任务基座（GPT、Claude、Llama）；通过微调或直接 prompting 使用 | p220 |
| Function calling | 亦称 tool calling / tool use：把可用函数集连同 prompt 给模型，返回含所选函数与参数的结构化输出 | p220 |
| Generative AI | 与预测型 ML 相对，学习训练数据底层模式并生成文本、图像、音频、视频、代码等新内容 | p220 |
| Generative Pretrained Transformer (GPT) | OpenAI 创建的文本生成大语言模型家族 | p220 |
| Head (attention) | 一层内的一次独立注意力计算 | p221 |
| Image generation pipeline | 图像基础模型是多模型流水线：text encoder + 迭代去噪器 + [[VAE]] | p221 |
| Inference | 在生产环境中服务 AI 模型 | p221 |
| Input sequence | 请求中提供给模型的 token，在 [[Prefill]] 阶段处理 | p221 |
| Input Sequence Length (ISL) | 单次请求输入序列的 token 数 | p221 |
| Iterative denoising (diffusion) / [[Iterative denoising]] | 从噪声出发，在[[潜空间]]中逐步细化为图像或视频 | p222 |
| Large Language Model (LLM) | 接收文本 prompt、返回新文本序列的生成式 AI；GPT、Claude、Llama、DeepSeek 均属此类 | p222 |
| [[Latent consistency]] | 少步策略：直接预测目标 latent，可重复细化；速度极快，保真度低于完整扩散 | p222 |
| Latent space (images/videos) / [[Latent space]] | 去噪发生的低维表示空间（如 128×128） | p223 |
| LLM | Large language model 的缩写（GPT-5、Llama、DeepSeek） | p223 |
| [[Logit biasing]] | 在采样前微调/约束 token 概率以引导结构化输出（JSON / tool calls） | p223 |
| Logits | 每次 decode 前向生成的、词表中每个 token 对应的**未归一化**分数向量 | p223 |
| [[Lookahead decoding]] | 在推理时构造 n-gram 以预测 draft token，**无需独立草稿模型** | p223 |
| [[LoRA]] | 低秩适配，轻量微调产生小幅权重增量；推理服务常需在单一基座上热切换数千个 LoRA | p223 |
| Machine learning (ML) | 分类、趋势预测等预测型建模，与生成新内容的生成式 AI 相对 | p223 |
| Matmul | 矩阵乘法 | p223 |
| Matryoshka representations (embeddings) / [[Matryoshka表示]] | 嵌套向量方案，向量前段承载更多语义，支持可变维度以权衡向量大小与嵌入质量 | p223 |
| [[Mixture of Experts (MoE)]] | 把线性层权重拆为稀疏专家，由 router 在每次前向仅激活一部分专家 | p224 |
| Neural audio codec | 学习式编码器把音频压成 token，配对的解码器把 token 还原为音频 | p224 |
| Omni‑modal | 接受多模态输入（文本、图像、视频、音频）并产出多模态输出 | p225 |
| Open model | 权重自由获取的模型，如 Llama、DeepSeek、Whisper | p225 |
| Output sequence | 模型在 [[Decode]] 阶段生成的 token | p225 |
| Output Sequence Length (OSL) | 单次请求生成的输出 token 数 | p225 |
| [[Perceived TPS]] | 单用户流式输出时观察到的 token/s；比泛称 TPS 更精确，本质是**延迟指标** | p226 |
| [[Prefill]] | LLM 推理中**算力受限**阶段：处理输入序列并构建 [[KV缓存]] | p226 |
| Pretraining | 通常自监督的大规模广域语料训练，产出基座模型 | p226 |
| Prompt | 给模型的指令；扩散模型还包括 negative prompt 与步数/guidance 参数 | p226 |
| Retrieval‑augmented generation (RAG) / [[RAG]] | 在 prompt 之外为 LLM 拉取额外上下文的常见应用模式 | p227 |
| Rotary positional embeddings (RoPE) | 以旋转编码位置，改善长上下文外推，但推理时注意力显存需求更高 | p227 |
| Sampling (decode) | 依 logits 选择输出 token；常见策略：greedy(argmax)、temperature、top-k、top-p(nucleus) | p227 |
| Softmax | 在注意力中把分数转为概率，在解码中把 logits 归一化为概率分布 | p228 |
| [[Structured output]] | 遵循指定 schema 的 LLM 输出；通过 **[[Logit biasing]] 约束生成**实现，而非靠 prompting | p229 |
| [[Temperature]] | 控制 token 选择随机性：低值（如 0.1）更确定，高值（如 1.5）更多样 | p229 |
| [[Token]] | LLM 文本处理原子单位，是代表一串字符的整数；英语中多数分词器约 **4:3 token:word**（即 1.33 token/词） | p229 |
| [[Tokenizer]] | 确定性地把字符串转为 token 序列并反向还原；各模型分词器不同，更高效的分词器降低端到端延迟 | p229 |
| Training | 用反向传播与优化从数据学习权重的过程；算力密集、跑在大 GPU 集群上，产出推理所用权重 | p230 |
| [[Transformer]] | 生成式 AI 的基础架构 | p230 |
| VAE (variational autoencoder) | 图像/视频生成推理中把[[潜空间]]解码回像素空间（训练时亦用于像素→潜空间编码） | p230 |
| Vector database | 存储并查询 [[Embedding model]] 生成语义向量的数据库 | p230 |
| Vector similarity | 用余弦相似度等公式衡量两向量接近程度；高相似度意味着语义相近 | p230 |
| Vision‑language model (VLM) / [[VLM]] | 接受图像/视频 + 文本 prompt，输出文本 | p230 |
| Vocabulary | LLM 表示数据所用的全部 token 集合，通常 **>100,000** | p230 |

**A2. 性能指标、瓶颈诊断与基准测试（p213–p230）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| Arithmetic intensity / [[算术强度]] | 某算法每移动 1 字节所执行的运算数；与 GPU 的 [[Ops:byte ratio]] 比较即可判断 kernel 是 compute-bound 还是 memory-bound | p213 |
| Bandwidth | 每秒可穿过显存（VRAM）或互连（NVLink）的数据量 | p214 |
| Baselines | 优化前仔细记录的性能与质量初值，用于明确归因收益或退化 | p214 |
| Batch | 同时处理多个输入，LLM 推理常规手段 | p214 |
| [[Batch sizing]] | 核心延迟-吞吐杠杆：batch 越大总吞吐越高，但**单用户延迟越差** | p214 |
| Benchmark (intelligence) | 衡量模型答对问题或采取恰当行动的能力（如 [[MMLU]]） | p215 |
| Benchmark (performance) | 在给定模型与明确负载下测量推理服务的延迟与吞吐 | p215 |
| FLOPS | 每秒浮点运算数，通常在 [[Tensor Core]] 上测量 | p220 |
| Inter‑token latency (ITL) / [[ITL]] | decode 期间相邻生成 token 的时间间隔，可换算为感知 TPS（**2 ms ITL = 500 TPS**） | p222 |
| Jitter traffic (bench) | 为到达时间与序列形状加入随机性，比均匀/突发合成负载更贴近真实流量 | p222 |
| Real‑time factor (RTF) | 衡量 ASR 转写速度：1 小时音频 6 秒转完即 RTF = 600（音频时长 / 处理耗时） | p227 |
| Latency percentiles | 以 P50/P90/P95/P99 度量延迟，兼顾平均与最差用户体验 | p222 |
| Load testing | 持续施加高流量，探查吞吐上限、队列行为与自动扩缩表现 | p223 |
| Ops:byte ratio (GPU) / [[Ops:byte ratio]] | 给定精度下 GPU 峰值「运算数/字节带宽」；与 [[算术强度]] 对比诊断瓶颈 | p225 |
| Roofline model / [[Roofline模型]] | 把算术强度与带宽、算力天花板画在同一张图上，直观判断该优化访存还是算力 | p227 |
| Throughput | 单位时间总工作量（如总 token/s），与单用户延迟相对 | p229 |
| Time to first byte (TTFB) | 返回首个输出字节的时间，延迟指标 | p229 |
| Time to first token (TTFT) / [[TTFT]] | 返回首个输出 token 的时间，延迟指标；主要受 [[Prefill]] 与排队影响 | p229 |
| Tokens per second (TPS) / [[TPS]] | 见 [[Perceived TPS]]：流式送达终端用户的 token/s，本质是延迟指标 | p230 |

> [!note] 指标换算与易混口径（p222、p226、p229–p230）
> `Perceived TPS ≈ 1 / ITL`（2 ms → 500 TPS，p222）；[[TTFT]] 看首 token，TTFB 看首字节，[[TPS]]/[[ITL]] 看 decode 流畅度，Throughput 看**全局总量**。原文把 TPS 明确归类为「延迟指标」而非吞吐指标，复习时不要与 Throughput 混为一谈。

> [!warning] RTF 定义与常见文献相反（p227）
> 原文 Real-time factor (RTF) 定义为「ASR 转写音频的速度」：**1 小时（3600 s）音频用 6 s 转完 → RTF = 600**（即 音频时长 / 处理耗时，越大越快）。不少语音文献把 RTF 定义为 处理耗时 / 音频时长（越小越好，6/3600 ≈ 0.0017）。答题时须先声明口径，按本书原文作答为 600。

**A3. 批处理、缓存、PD 分离与路由（p214–p228）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| Autoscaling / [[自动扩缩]] | 按流量或利用率自动增减服务某模型的副本数，兼顾延迟 SLA 与避免浪费 | p214 |
| Autoscaling window | 决定扩/缩容的滚动时间窗；窗越长副本数越稳定，窗越短对突刺响应越快 | p214 |
| Cache‑aware routing / [[缓存感知路由]] | 把请求导向已持有匹配前缀或所需 LoRA 的副本；缓存命中率越高，[[TTFT]] 越低 | p215 |
| [[Chunked prefill]] | 把长输入切块并与 decode 或其他工作重叠，避免单条长序列独占资源 | p216 |
| Continuous batching (in‑flight) / [[连续批处理]] | token 级交错调度请求，使 GPU slot 始终被占满，把批处理的单用户延迟惩罚降到最低 | p216 |
| Disaggregation / [[PD分离]] | 把 [[Prefill]] 与 [[Decode]] 拆到各自独立扩缩的引擎与硬件资源上（PD 分离） | p218 |
| Dynamic batching | 批满或短定时器到时即启动，兼顾延迟稳定与利用率；LLM 场景已被 [[连续批处理]] 取代 | p218 |
| In-flight batching | 见 [[Continuous batching (in-flight)]]：token 级交错，高利用率 + 稳定延迟 | p222 |
| KV cache / [[KV缓存]] | 缓存每个 token 的 K/V 张量以避免重算注意力，把注意力方程从**二次时间**变成**线性时间** | p222 |
| [[PagedAttention]] | 把 KV 块存入固定大小页以优化注意力，长上下文场景收益尤为明显 | p226 |
| Prefix caching / [[前缀缓存]] | 跨请求复用共享前缀的 KV 以跳过 prefill；显著改善代码补全、多轮对话、agent 的 [[TTFT]]（原文用 "Majorly improves TTFT"） | p226 |
| EAGLE (speculation) | 小型专用草稿模型，消费隐藏状态并一次提出多个 draft token，以提高[[推测解码]]接受率 | p219 |
| Medusa (speculation) | 通过微调增加额外 decoder head，每次前向生成多个 draft token | p223 |
| N‑gram speculation | 利用 prefill 阶段观察到的 n‑gram 在 decode 时提出长草稿序列，对代码补全极有效 | p225 |
| Speculative decoding | 生成并验证 draft token 的一类策略，使 decode 每次前向可产出多个 token | p228 |
| Routing (inference) | 依据负载、KV cache、可用 LoRA、序列形状把请求分配到副本，提升速度与利用率 | p227 |
| [[Scale to zero]] | 空闲时关停全部副本、按需拉起；依赖快速[[冷启动]]与稳健排队，适合可预测或开发负载 | p228 |
| Shadow traffic | 把真实生产请求镜像到候选部署做验证 | p228 |

**A4. 并行策略与多节点扩展（p216–p229）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| [[Context Parallelism (CP)]] | 各 GPU 复制权重、切分注意力上下文；视频模型在巨大 latent 空间上做注意力时必需 | p216 |
| [[Expert Parallelism (EP)]] | 把 MoE 的专家切分到各 GPU，每卡容纳多个完整专家；总吞吐高、卡间通信开销低 | p219 |
| Model parallelism (overview) | 用 TP / EP / PP 把工作切到多卡；选型取决于模型规模、拓扑与「延迟 vs 吞吐」目标 | p224 |
| Multi‑node inference | 单节点 8 卡 VRAM 装不下权重+激活+KV 时，借 [[InfiniBand]] 跨 2 个及以上节点；节点间用 PP 或 EP，**不用 TP** | p224 |
| [[Pipeline Parallelism (PP)]] | 按层切分为多 GPU 阶段；可用于多节点稠密模型，但会产生 pipeline bubble（部分 GPU 空等） | p226 |
| Ring attention / [[Ring Attention]] | [[Context Parallelism]] 机制：GPU 环形传递部分注意力结果，降低超大上下文的 all-to-all 压力 | p227 |
| [[Tensor Parallelism (TP)]] | 节点内把张量运算切到多卡；**单用户延迟最佳**，但需频繁 all-reduce 同步 | p229 |
| GPU node / Node | 8 张 GPU 经 [[NVLink]]/[[NVSwitch]] 互连的标准机箱；多节点再以 [[InfiniBand]] 相连 | p220 / p224 |

> [!warning] 原文三处笔误 / 内部矛盾（p224、p230）
> 1. `Multi-node inference` 写作 "Scaling across two or **mode** nodes"，`mode` 显系 `more` 的笔误。
> 2. 同条称「TP 在 InfiniBand 上产生过多 **all-to-all** 通信」，但 `Tensor Parallelism (TP)` 自条明确写的是「需要频繁 **all-reduce** 同步」；复习应记 TP 的同步原语为 **all-reduce**，跨节点避免 TP 的原因是通信过于频繁而非 all-to-all 语义。
> 3. `Vera CPU` 写作 "Succeeds **Grace GPUs**"——Grace 是 CPU（见 `Grace CPU` 条），此处应为 Grace CPUs。

**A5. 量化、数值格式、CUDA 与推理引擎生态（p214–p230）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| BF16 | 16 位浮点，指数位比 FP16 宽；训练常用、有时也用于推理，更大的动态范围有助于保留离群值 | p215 |
| Dynamic range (quantization) | 数值格式可表示的绝对值范围；因指数-尾数结构，同字节浮点比整数动态范围更大 | p218 |
| Floating-point data formats | FP16、FP8、FP4 等指数-尾数结构高精度格式，动态范围大 | p219 |
| Integer data formats | INT8、INT4 等整数格式，动态范围有限 | p222 |
| [[Microscaling formats]] | MXFP8、MXFP4、NVFP4 等：按小块（如每 32 元素）设置 blockwise scale factor 提升精度 | p223 |
| [[NVFP4]] | NVIDIA 4 位浮点微缩格式，双 scale factor，块大小 **16** 的块量化 | p224 |
| Quantization (post‑training) / [[量化]] | 降低权重、激活乃至 KV cache 的精度，以减少算力与显存带宽需求 | p226 |
| Quantization‑aware training | 训练时联合计算量化 scale 并优化权重，使最终模型已针对低精度部署校准 | p227 |
| Scale factor (quantization) | 把低精度值映射回原数值格式的乘数 | p227 |
| Sparsity (FLOPS) | 2:4 结构化稀疏中 50% 值为 0，[[Tensor Core]] 可跳过乘 0；**大多数推理仍是稠密而非稀疏** | p228 |
| Weights‑only quantization / [[Weights-only quantization]] | 只降线性层权重精度，保留 KV cache/注意力等较高精度；最保真但性能收益最低的保守方案 | p231 |
| Basic Linear Algebra Subprograms (BLAS) | 基础线性代数运算的标准接口 | p214 |
| Core (CUDA) | 通用算术单元，执行各类标量与逐元素运算 | p217 |
| Core (Tensor) / [[Tensor Core]] | 专为混合精度矩阵乘累加（MMA）优化的硬件单元，是推理最重要的算力来源 | p217 |
| [[cuBLAS]] | CUDA 的 BLAS 实现，提供高质量 GEMM 等原语 | p217 |
| [[CUDA]] | NVIDIA 的 GPU kernel、图、内存与执行编程模型及平台 | p217 |
| CUDA driver | 应用与 GPU 硬件之间的底层接口，管理显存与执行 | p217 |
| [[CUDA graph]] | 由 kernel 及其他 GPU 操作构成的有向无环图（DAG），用于优化重复工作流 | p217 |
| CUDA kernel | 在 GPU 上并行执行的用户定义函数 | p217 |
| CUDA runtime | 面向开发者的 kernel 启动与显存管理 API | p217 |
| cuDNN | 在 CUDA 上构建深度神经网络的原语库 | p217 |
| CuTe | 领域专用 C++ 模板库，抽象分块张量操作，便于组合精度感知、硬件优化的 GEMM 与融合 kernel | p217 |
| [[CUTLASS]] | CUDA C++ 模板库，提供编写高性能、架构调优 GEMM 及相关 kernel 的构件 | p217 |
| [[DeepGEMM]] | DeepSeek AI 团队打造的简洁高效 GEMM kernel 库，FP8 表现突出 | p218 |
| [[FlashAttention]] | 最小化显存访问的优化注意力 kernel 系列：FA3 面向 Hopper，FA4 面向 Blackwell | p219 |
| General matrix-matrix multiplication (GEMM) | BLAS 中的通用矩阵-矩阵乘法，是推理的关键运算 | p220 |
| [[Kernel fusion]] | 把两个以上 kernel 重写为单一 kernel，省去往返显存的无谓开销 | p222 |
| L0/L1/L2 caches (GPU) | 片上缓存层级：指令、共享内存、全局缓存 | p222 |
| ONNX | 模型的中间表示与运行时 | p225 |
| PyTorch compile (torch.compile) / [[torch.compile]] | 针对特定 GPU 的图捕获与 kernel 选择/融合；缓存编译引擎可缩短[[冷启动]] | p226 |
| PyTorch Profiler | 逐操作测量 CPU/GPU 时间与显存的开发者工具 | p226 |
| Special Function Unit (SFU) | 加速 sin/cos 等专用数学运算的硬件单元，使专用操作不占用 CUDA Core | p228 |
| Streaming Multiprocessor (SM) | 含核心与缓存的 GPU 计算单元 | p228 |
| Thread | GPU 最小执行单元；kernel 启动大量线程实现大规模并行 | p229 |
| [[TensorRT]] | NVIDIA 面向高性能推理的优化运行时，支持融合 kernel、量化等 | p229 |
| [[TensorRT-LLM]] | NVIDIA 构建的推理引擎，提供 Python API 与 TensorRT-engine / PyTorch-backend 两条执行路径，含融合 kernel、量化、[[推测解码]] | p229 |
| Triton Inference Server | NVIDIA 的生产服务框架，支持多后端 | p230 |
| [[vLLM]] | 广泛采用的推理引擎，模型/硬件支持广、默认配置强 | p230 |
| [[SGLang]] | 快速推理引擎，前端/后端灵活，MoE 支持强 | p228 |
| Inference engine | 高性能运行时（[[vLLM]]、[[SGLang]]、[[TensorRT-LLM]]），支持批处理、缓存、量化、推测等优化 | p221 |
| NIM | NVIDIA 为特定模型预打包的容器化微服务 | p224 |
| NVIDIA Dynamo | 开源分布式服务平台，支持 KV 复用、[[PD分离]]、多 GPU/多节点编排 | p224 |
| ComfyUI | 组装图像流水线的工作流工具（base model、refiner、LoRA、ControlNet），鼓励模块化可替换组件 | p216 |
| Diffusers (library) | 图像与视频生成流水线的参考实现 | p218 |
| Transformers (library) | LLM 及其他 transformer 模型的参考实现 | p230 |

> [!note] 数值格式对照速记（p215、p218–p224、p228、p231）
> 宽动态范围：BF16（指数位 > FP16）> FP8/FP4；整数：INT8/INT4 动态范围有限；微缩格式用块级 scale factor 补偿低比特精度（MXFP8/MXFP4 约每 32 元素，[[NVFP4]] 块大小 16、双 scale）；量化强度梯度：[[Weights-only quantization]]（最保守）→ PTQ（权重/激活/KV）→ QAT（训练期联合校准）。

**A6. GPU 硬件、显存与互连（p213–p231）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| Ada Lovelace (architecture) | NVIDIA 2022 年与 Hopper 同期发布的图形向架构；适合小模型与成本敏感负载，**不适合大规模 LLM 推理** | p213 |
| Ampere (architecture) | 较老的 NVIDIA 架构，仍见于遗留/小规模部署；规模化时 Hopper 与 Blackwell 在速度与成本上普遍更优 | p213 |
| B200 | Blackwell 数据中心 GPU：**192 GB VRAM、8 TB/s 带宽、5 petaFLOPS FP8** | p214 |
| B300 | Blackwell 数据中心 GPU：**288 GB VRAM、8 TB/s 带宽、5 petaFLOPS FP8** | p214 |
| Blackwell (architecture) | NVIDIA 2024 年末 GPU 代际，支持 FP4、微缩格式（MXFP8/MXFP4/NVFP4）与高显存带宽 | p218 |
| Central Processing Unit (CPU) | 面向串行负载的通用处理器；承担编排、调度、 networking、预处理，很少直接做生成式 AI 推理 | p215 |
| Feynman (architecture) | Rubin 之后的 NVIDIA 未来代际，细节有限，预计延续低精度与显存带宽重心 | p219 |
| GB200 | Grace CPU + B200 GPU 经高带宽 NVLink-C2C 组成的超级芯片；用于 [[NVL72]] 等机架级系统，利于 [[KV缓存]] offload、LoRA 热换 | p220 |
| GH200 | Grace CPU + H200 GPU 经 NVLink-C2C 组成的超级芯片；同样用于 [[NVL72]]，利于 KV offload、LoRA 热换 | p220 |
| Grace CPU | NVIDIA ARM CPU，与 GPU 间具高带宽 chip-to-chip 互连，配 Hopper/Blackwell 使用 | p220 |
| Graphics Processing Unit (GPU) | 高度并行处理器，原为图形渲染设计，现广泛用于生成式 AI 训练与推理 | p221 |
| High‑Bandwidth Memory (HBM) / [[HBM]] | 数据中心 GPU 的 VRAM 形态，代际含 HBM3、HBM3e、HBM4 | p221 |
| Hopper (architecture) | NVIDIA 2022 年 GPU 代际，引入 FP8 支持与异步编程特性 | p221 |
| Hyperscaler | 广义云服务提供商，如 AWS、GCP | p221 |
| Instance (cloud) | 含 GPU、CPU/RAM、存储、网络与互连的已配置虚拟机 | p221 |
| Multi‑Instance GPU (MIG) / [[MIG]] | 较大 Ampere/Hopper/Blackwell/Rubin GPU 可切为**最多 8 份显存、7 份算力**切片 | p224 |
| [[NVL72]] | 机架级 Blackwell 系统，互连 **72 GPU + 36 CPU**，为超大模型极高吞吐服务而造 | p225 |
| [[NVLink]] | GPU 间一对一通信层：Blackwell 最高 **1800 GB/s**，Hopper **900 GB/s** | p225 |
| [[NVSwitch]] | 架在 NVLink 之上的 all-to-all 通信层，协调节点内所有 GPU | p225 |
| PCIe (GPU form factor) | 使用标准 PCI Express 插槽的数据中心 GPU 形态；相比同型号 SXM 通常基础规格更低、互连选项更少 | p226 |
| Rubin (architecture) | NVIDIA 下一代（2026），引入 HBM4 与面向 compute-bound 负载的 CPX | p227 |
| SXM (GPU form factor) | 插槽式 GPU 模块，带宽更高、供电更强；基础规格常高于 PCIe，是推理标准形态 | p229 |
| Vera CPU | NVIDIA ARM CPU，具高带宽 chip-to-chip 互连，与 Rubin GPU 代际配合，接替 Grace（原文误作 "Grace GPUs"） | p230 |
| VRAM (device memory) / [[VRAM]] | 板载显存，存放权重、KV 与激活；**总容量决定模型大小与 KV 余量，带宽决定 decode TPS** | p231 |
| [[InfiniBand]] | 跨节点互连；带宽高于以太网等替代方案，但**显著低于 NVLink** | p221 |

**A7. 部署、高可用、多云与传输协议（p213–p231）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| [[Active-active]] | 高可用姿态：多区域/集群同时服务实时流量，任一平面失效时流量无缝由其余平面承接 | p213 |
| [[Active-passive]] | 故障转移姿态：热备集群/区域待命空载，主平面失效后流量切到备用平面 | p213 |
| Application Programming Interface (API) | 发送请求、接收响应的结构化接口；推理引擎通过 API 暴露模型查询 | p213 |
| Bin packing (multi‑cloud) / [[Bin packing]] | 借助多云容量管理，把跨云/跨区/跨集群的异构 GPU 池视作单一可调度资源 | p215 |
| Blue-green deployment | 并行维护 blue/green 两套生产环境，切换流量实现零停机部署与快速回滚 | p215 |
| Canary deployment | 新部署先承接小比例实时流量验证稳定性与性能，逐步扩至全部生产流量 | p215 |
| Cold start / [[冷启动]] | 副本从 0 扩到首次成功响应的耗时：GPU 供给 → 容器启动 → 模型加载 → 推理引擎编译 | p216 |
| Control plane (multi-cloud) | 负责模型部署与资源分配的全局编排器 | p217 |
| Data sovereignty | 关于模型输入/输出在**地理上**何处处理与存储的法律约束 | p218 |
| Docker | 容器化技术，把推理服务及依赖打包为标准化包 | p218 |
| Dockerfile | 人类可读、机器可解释的镜像构建指令文件 | p218 |
| Local (edge) inference | 在手机、PC 等终端设备上运行推理 | p223 |
| Multi-cloud capacity management | 跨云厂商与区域放置负载的全局调度器 | p224 |
| Neocloud | 专注 GPU 的专用云服务商，如 Coreweave、Nebius | p224 |
| Offline inference | 大作业异步批处理，优化吞吐与成本而非单请求延迟 | p225 |
| Online inference | 实时服务请求，优化紧迫的延迟预算 | p225 |
| Out‑of‑memory error (OOM) | GPU VRAM 不足，无法加载权重或执行推理的常见故障 | p225 |
| Queue (request) | 在自动扩缩拉起新副本期间暂存溢出流量 | p227 |
| Service Level Agreement (SLA) / [[SLA]] | 对延迟、吞吐、可用性等性能做出的**契约性承诺** | p228 |
| Service Level Objective (SLO) / [[SLO]] | 为达成或优于 SLA 而设定的**内部目标** | p228 |
| [[gRPC]] | 结构化、schema 优先的双向流式协议 | p221 |
| [[WebSocket]] | 轻量双向流式传输，适合非结构化音频块与实时 UX | p231 |
| Workload plane (multi-cloud) | 承载计算资源、实际运行推理并处理请求的单个集群 | p231 |

**A8. 评估、质量元指标与语音/图像专用术语（p214–p231）**

| 术语 | 定义 / 复习要点 | PDF 页 |
|---|---|---|
| Elo (quality meta‑metric) / [[Elo]] | 基于两两胜负率的打分，用于比较模型质量，是超越智能基准的方向性信号 | p219 |
| Evals | 镜像真实用例的任务特定测试，用于产品场景的模型智能评估 | p219 |
| Goodhart’s Law / [[Goodhart's Law]] | 「当指标成为目标，它就不再是好指标」——基准优化须警惕过拟合 | p220 |
| Automatic Speech Recognition (ASR) / [[ASR]] | 音频进、文本出的转写模型（如 Whisper）；**decoder 主导耗时**，受益于 LLM 式优化与 in-flight batching | p214 |
| Diarization | 按说话人切分音频（"who spoke when"），ASR 流水线常与 [[VAD]] 配对 | p218 |
| SNAC (audio decoder) | 常与 TTS token 流配对的高性能音频解码路径 | p228 |
| Voice activity detection (VAD) / [[VAD]] | 轻量模型，把流/文件切为含语音片段供 [[ASR]] 使用 | p231 |
| [[SDXL]] | 有教学意义的早期扩散图像流水线（base + refiner + [[CLIP]]）；现代系统保留该结构但换成更强组件 | p228 |

> [!warning] 术语表使用提醒（p213–p231）
> 三条最易在复习时混淆的边界：① `Benchmark (intelligence)` 评**模型答题/行动能力**（如 [[MMLU]]），`Benchmark (performance)` 评**推理服务延迟/吞吐**；② [[SLA]] 是对外合同承诺，[[SLO]] 是对内目标；③ `Compute-bound` 由 [[算术强度]] 与 [[Ops:byte ratio]] 的对比判定，而 [[Decode]] 属 memory-bound、[[Prefill]] 属 compute-bound。

## Appendix B: Recommended Reading（p233）

> [!abstract] 附录主线（p235–p257）
> 作者先给三本「接着读」的书与 Baseten 博客（p235），再按 **6 个主题**列出 **109 条**论文、文档、书籍与博客，并声明「按主题分类、类内按标题字母序」（p235）。实际分布：Architecture 27 条（p236–p240）、Developer Tools 20 条（p241–p244）、Frontier Open Models 14 条（p245–p247）、GPU Infrastructure 12 条（p248–p250）、Inference Optimization Research 27 条（p251–p255）、Intelligence Evaluation 9 条（p256–p257）。

> [!note] 延伸书单与更新入口（p235）
> - *AI Engineering: Building Applications with Foundation Models* — Chip Huyen（O'Reilly Media, 2025）： breadth 覆盖 AI 工程全貌。
> - *Build a Large Language Model (From Scratch)* — Sebastian Raschka（Manning, 2024）：动手拆解 LLM 架构。
> - *AI Systems Performance Engineering: Optimizing Model Training and Inference Workloads with GPUs, CUDA, and PyTorch* — Chris Fregly（O'Reilly Media, 2025）：面向性能优化的工程实践。
> - 最新研究与实现：Baseten 博客 `https://www.baseten.com/blog`。

> [!warning] 「类内按标题字母序」并非严格成立（p235、p251–p255）
> 原文 p235 声称 "alphabetized by title within each section"，但 Inference Optimization Research 明显未严格按标题排序：第 2 条即 "Train Short, Test Long"（T 开头），且 "Efficient Memory Management for Large Language Model Serving with PagedAttention"、"Fast Inference from Transformers via Speculative Decoding" 排在 "Megatron-LM" 之后。复习时不要按字母序检索，应按**技术主题**定位。

### Architecture（p236）

> [!note] 分类理由（p236–p240）
> 27 条覆盖「Transformer 起源 → 架构变体与长上下文 → 注意力 kernel 演进 → 扩散/视频/语音/视觉基础模型 → 嵌入与 MoE」，是理解**模型为什么长成这样**的地基；与术语表的 [[Attention]]、[[FlashAttention]]、[[RoPE]]、[[Matryoshka表示]]、[[Mixture of Experts (MoE)]]、[[SDXL]] 一一对应。

| 条目（作者 / 出处 / 年份） | 说明与推理关联 | PDF 页 |
|---|---|---|
| "Attention is All You Need" — Ashish Vaswani et al.（NeurIPS 2017，`arxiv.org/abs/1706.03762`） | [[Transformer]] 与 [[Attention]] 的奠基论文 | p236 |
| "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding" — Jacob Devlin et al.（NAACL 2019，1810.04805） | 双向编码器预训练；理解 encoder 与 [[Causal language model (CLM)]] 的分野 | p236 |
| "BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models" — Junnan Li et al.（ICML 2023，2301.12597） | 冻结图像编码器 + LLM 桥接，多模态架构范式 | p236 |
| *Deep Learning* — Ian Goodfellow, Yoshua Bengio, Aaron Courville（The MIT Press, 2016，`deeplearningbook.org`） | 深度学习基础教材 | p236 |
| *Deep Learning with Python* (2nd Edition) — François Chollet（Manning, 2021） | 入门实现向教材 | p236 |
| "Denoising Diffusion Probabilistic Models" — Jonathan Ho et al.（arXiv 2006.11239, 2020） | [[迭代去噪]]/扩散模型起点 | p236 |
| "DiT: Scalable Diffusion Models with Transformers" — William Peebles & Saining Xie（ICCV 2022，2212.09748） | 用 Transformer 替换 U-Net 做扩散骨干，解释图像/视频生成为何算力受限 | p237 |
| "FlashAttention: Fast and Memory-Efficient Exact Attention with IO Awareness" — Tri Dao et al.（2022，2205.14135） | IO 感知精确注意力，[[FlashAttention]] 系列第 1 代 | p237 |
| "FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning" — Tri Dao（2023，2307.08691） | 改进并行与工作划分 | p237 |
| "FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision" — Jay Shah et al.（2024，2407.08608） | 面向 Hopper 的异步与低精度注意力 | p237 |
| Flash-Attention-4 — Tri Dao（Dao AI Research Lab, 2025，`github.com/Dao-AILab/flash-attention`） | 面向 Blackwell 的新一代实现 | p237 |
| "Imagen Video: High Definition Video Generation with Diffusion Models" — Jonathan Ho et al.（2022，2210.02303） | 高清视频扩散生成 | p237 |
| "Language Models Are Few-Shot Learners" — Tom Brown et al.（arXiv 2005.14165） | GPT-3 少样本 prompting 范式（原文未标年份） | p238 |
| "Learning Transferable Visual Models from Natural Language Supervision" — Alec Radford et al.（ICML 2021，2103.00020） | [[CLIP]] 原文，图文对比学习 | p238 |
| "Longformer: The Long-Document Transformer" — Iz Beltagy et al.（2020，2004.05150） | 长文档稀疏注意力 | p238 |
| "Mamba: Linear-Time Sequence Modeling with Selective State Spaces" — Albert Gu & Tri Dao（2023，2312.00752） | 线性时间状态空间模型，Transformer 之外的序列架构 | p238 |
| "Matryoshka Representation Learning" — Aditya Kusupati et al.（NeurIPS 2022，2205.13147） | [[Matryoshka表示]] 可变维度嵌入原文 | p238 |
| "Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer" — Noam Shazeer et al.（2017，1701.06538） | 稀疏门控 [[Mixture of Experts (MoE)]] origin，对应 [[专家并行]] | p238 |
| "Reformer: The Efficient Transformer" — Nikita Kitaev et al.（2020，2001.04451） | 高效注意力变体（LSH / 可逆残差） | p239 |
| "Robust Speech Recognition via Large-Scale Weak Supervision" — Alec Radford et al.（ICML 2022，2212.04356） | Whisper 原文，对应 [[ASR]] 与 encoder-decoder | p239 |
| "RoFormer: Enhanced Transformer with Rotary Position Embedding" — Jianlin Su et al.（2021，2104.09864） | [[RoPE]] 旋转位置编码原文，支撑长上下文外推 | p239 |
| "SDXL: Improving Latent Diffusion Models for High-Resolution Image Synthesis" — Dustin Podell et al.（2023，2307.01952） | [[SDXL]] 高分辨率潜扩散流水线（base + refiner） | p239 |
| "Segment Anything" — Alexander Kirillov et al.（ICCV 2023，2304.02643） | 可提示图像分割基础模型 | p239 |
| "Sentence-BERT: Sentence Embeddings Using Siamese BERT-Networks" — Nils Reimers & Iryna Gurevych（2019，1908.10084） | 孪生网络句向量，[[嵌入模型]] 与 [[向量相似度]] 的经典基线 | p239 |
| "The Llama 3 Herd of Models" — Aaron Grattafiori et al.（arXiv 2407.21783, 2024） | 开放权重模型家族技术报告，含训练与推理规模实践 | p240 |
| "Video Diffusion Models" — Jonathan Ho et al.（2022，2204.03458） | 视频扩散生成基础 | p240 |
| "Visual Instruction Tuning" — Haotian Liu et al.（2023，2304.08485） | 视觉指令微调，[[VLM]] 主流路线 | p240 |

> [!tip] Architecture 类阅读顺序（p236–p240）
> 先读 "Attention is All You Need" 与 *Deep Learning* 打底，再沿 FlashAttention 1→2→3→4 理解「同一算法如何随 Hopper/Blackwell 硬件演进而重写」，最后按模态挑读 DiT / SDXL / Whisper / BLIP-2 / Visual Instruction Tuning。

### Developer Tools（p241）

> [!note] 分类理由（p241–p244）
> 20 条全部是**可直接落地**的引擎、库、文档与 profiler，覆盖「量化与 kernel 编写 → 推理引擎与服务框架 → KV/缓存与编排 → 调试与性能剖析」。与 [[vLLM]]、[[SGLang]]、[[TensorRT-LLM]]、[[CUTLASS]]、[[DeepGEMM]]、[[torch.compile]]、NVIDIA Dynamo 直接呼应。

| 条目（维护者 / 年份） | 说明与推理关联 | PDF 页 |
|---|---|---|
| BitsAndBytes — bitsandbytes-foundation（`github.com/TimDettmers/bitsandbytes`） | 量化常用库 | p241 |
| ComfyUI — comfyanonymous | 图像流水线组装工具，模块化 base/refiner/LoRA/ControlNet | p241 |
| "CUDA by Example: An Introduction to General Purpose GPU Programming" — Jason Sanders & Edward Kandrot（NVIDIA developer, 2025） | [[CUDA]] 编程入门 | p241 |
| "CUDA C++ Programming Guide Release 13.0" — NVIDIA（2025） | 13.0 版官方编程指南 | p241 |
| "CUDA cuBLAS Release 13.0" — NVIDIA（2025） | [[cuBLAS]] 13.0 文档，GEMM 调优依据 | p241 |
| CUTLASS — NVIDIA | 高性能 GEMM 与融合 kernel 的 C++ 模板库 | p241 |
| DeepGEMM — DeepSeek-ai | FP8 高性能 GEMM kernel 库 | p242 |
| Hugging Face Diffusers — Hugging Face | 图像/视频扩散流水线参考实现 | p242 |
| LMCache — LMCache Project | KV cache 复用/卸载相关项目 | p242 |
| "NVIDIA Dynamo Documentation" — NVIDIA（2025） | [[PD分离]]、KV 复用、多节点编排平台文档 | p242 |
| NVIDIA Nsight Systems — NVIDIA | GPU/CPU 时间线与系统级性能剖析 | p242 |
| NVIDIA Triton Inference Server — NVIDIA | 多后端生产服务框架 | p242 |
| ONNX Runtime — Microsoft | [[ONNX]] 模型运行时 | p243 |
| "PyTorch Performance Tuning Guide" — Szymon Migacz（PyTorch Foundation, 2020） | PyTorch 调优手册 | p243 |
| "PyTorch Profiler" — Shivam Raikundalia（PyTorch Foundation, 2021） | 逐操作 CPU/GPU 时间与显存测量 | p243 |
| SGLang Project — LMSYS Org | [[SGLang]] 推理引擎源码与文档，MoE 支持强 | p243 |
| "TensorRT Documentation" — NVIDIA（2025） | [[TensorRT]] 官方文档 | p243 |
| TensorRT-LLM — NVIDIA | [[TensorRT-LLM]] 引擎源码 | p243 |
| Transformers — Hugging Face | 模型定义与分词器参考实现 | p244 |
| vLLM Project — The Linux Foundation | [[vLLM]] 引擎源码与文档 | p244 |

### Frontier Open Models（p245）

> [!note] 分类理由（p245–p247）
> 14 条均为 Hugging Face 上的**开放权重模型家族入口**，横跨文本 LLM、图像/视频生成、语音转写与 TTS；与术语表 `Open model`（相对 `Closed model`）及「前沿开放模型支撑全书实操」的主题呼应。原文只给组织与链接，不列具体版本号——复习时不要补编参数量。

| 模型家族 / 发布方 | 链接（原文） | PDF 页 |
|---|---|---|
| DeepSeek — DeepSeek AI | `huggingface.co/deepseek-ai` | p245 |
| FLUX — Black Forest Labs | `huggingface.co/black-forest-labs` | p245 |
| Gemma — Google | `huggingface.co/google` | p245 |
| GLM — Z.ai | `huggingface.co/zai-org` | p245 |
| GPT OSS — OpenAI | `huggingface.co/openai` | p245 |
| Kimi — Moonshot AI | `huggingface.co/moonshotai` | p245 |
| Llama — Meta Llama | `huggingface.co/meta-llama` | p246 |
| MiniMax — MiniMax AI | `huggingface.co/MiniMaxAI` | p246 |
| Mistral — Mistral AI | `huggingface.co/mistralai` | p246 |
| Nemotron — NVIDIA | `huggingface.co/nvidia` | p246 |
| Orpheus — Canopy Labs | `huggingface.co/canopylabs` | p246 |
| Qwen — Alibaba Qwen | `huggingface.co/Qwen` | p246 |
| Wan — Wan-AI | `huggingface.co/Wan-AI` | p247 |
| Whisper — OpenAI | `huggingface.co/openai` | p247 |

> [!warning] 链接去重提醒（p245–p247）
> GPT OSS 与 Whisper 同属 `huggingface.co/openai`，复习时按**模型名**而非组织 URL 区分用途：前者是开放权重 LLM，后者是 [[ASR]] 转写模型。

### GPU Infrastructure（p248）

> [!note] 分类理由（p248–p250）
> 12 条围绕「GPU 微架构与互连（Tesla → Hopper/H100 → Blackwell）、系统级工程（Grace Hopper/Blackwell、NVLink/NVSwitch、InfiniBand）、集群与可靠性（Kubernetes、SRE、DDIA）以及硬件/产业情报（GPU Glossary、SemiAnalysis）」，支撑 [[HBM]]、[[NVLink]]、[[NVL72]]、[[InfiniBand]]、[[MIG]] 等硬件术语与生产运维章节。

| 条目（作者 / 出处 / 年份） | 说明与推理关联 | PDF 页 |
|---|---|---|
| *Designing Data-Intensive Applications* — Martin Kleppmann（O'Reilly Media, 2017，`dataintensive.net`） | 分布式数据系统基础，对应调度与状态管理思维 | p248 |
| Grace Hopper / Grace Blackwell Systems — NVIDIA | [[Grace CPU]] 与 Hopper/Blackwell 超级芯片系统资料，对应 [[GH200]]/[[GB200]] | p248 |
| GPU Glossary — Frye et al.（Modal, 2025，`modal.com/gpu-glossary`） | GPU 硬件术语速查，与附录 A 互参 | p248 |
| InfiniBand — NVIDIA | 跨节点互连，[[Multi-node inference]] 的通信基础 | p248 |
| Kubernetes Documentation — The Kubernetes Authors（The Linux Foundation, 2025） | 容器编排与[[自动扩缩]]官方文档 | p248 |
| NVIDIA Blackwell Architecture Technical Brief: Built for the Age of AI Reasoning — NVIDIA（2025） | [[Blackwell]] 架构技术简报（FP4 / MXFP8 / MXFP4 / NVFP4） | p249 |
| NVIDIA H100 Tensor Core GPU Architecture: Exceptional Performance, Scalability and Security for the Data Center — NVIDIA（2023） | [[Hopper]]/H100 架构白皮书（FP8、异步特性） | p249 |
| "NVIDIA Tesla: A Unified Graphics and Computing Architecture" — E. Lindholm et al.（IEEE Micro, 2008 年 3–4 月） | 统一图形/计算架构历史起点 | p249 |
| NVLink / NVSwitch — NVIDIA | 节点内 GPU 互连（Hopper 900 GB/s、Blackwell 1800 GB/s） | p249 |
| *Programming Massively Parallel Processors: A Hands-on Approach* — Wen-mei Hwu, David Kirk, Izzat El Hajj（Morgan Kaufmann, 2022） | 并行编程与 GPU 性能建模教材，[[算术强度]]/[[Roofline模型]] 基础 | p249 |
| SemiAnalysis — Dylan Patel（2025，`semianalysis.com`） | GPU 供应链、云经济与硬件产业分析 | p249 |
| *Site Reliability Engineering: How Google Runs Production Services* — Betsy Beyer et al. 编（O'Reilly Media, 2017，`sre.google/books/`） | [[SLA]]/[[SLO]]、错误预算与生产可靠性方法论 | p250 |

### Inference Optimization Research（p251）

> [!note] 分类理由（p251–p255）
> 27 条是全书**优化技术的论文索引**，可精确映射到五组：① 量化/稀疏（[[AWQ]]、GPTQ、LLM.int8()、SmoothQuant、SparseGPT）；② 推测解码（[[EAGLE]]/EAGLE-2/EAGLE-3、[[Medusa]]、[[Lookahead decoding]]、SpecVLM、原始 Speculative Decoding）；③ KV/缓存与注意力（[[PagedAttention]]、[[Ring Attention]]、FlashInfer、SageAttention、CacheBlend、TeaCache、ALiBi）；④ 并行与分离（Megatron-LM、Sequence/Context Parallelism、Beyond the Buzz）；⑤ 扩散加速（[[Adversarial Diffusion Distillation]]、[[Latent Consistency Models]]、ControlNet、LDM、Cache-DIT）。

| 条目（作者 / 出处 / 年份） | 说明与推理关联 | PDF 页 |
|---|---|---|
| "Adversarial Diffusion Distillation" — Axel Sauer et al.（ECCV 2023，2311.17042） | 对抗扩散蒸馏，少步图像生成加速 | p251 |
| "Train Short, Test Long: Attention with Linear Biases Enables Input Length Extrapolation" — Ofir Press, Noah Smith & Mike Lewis（2021，2108.12409） | ALiBi 长度外推，关联 [[RoPE]] 与长上下文 | p251 |
| "AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration" — Song Han（MIT, 2024，`mit-han-lab/llm-awq`） | 激活感知权重量化，[[量化]] 代表方法 | p251 |
| Cache-DIT — Vipshop（`vipshop/cache-dit`） | 扩散 Transformer 缓存加速 | p251 |
| "CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion" — Jiayi Yao et al.（EuroSys 2024，2405.16444） | [[RAG]] 场景缓存知识融合，关联 [[前缀缓存]]/[[KV缓存]] | p251 |
| "Adding Conditional Control to Text-to-Image Diffusion Models" — Lymin Zhang et al.（ICCV 2023，2302.05543） | ControlNet，给扩散加条件控制 | p252 |
| "Beyond the Buzz: A Pragmatic Take on Inference Disaggregation" — Tiyasa Mitra et al.（2025，2506.05508） | [[PD分离]] 的务实评估 | p252 |
| "Break the Sequential Dependency of LLM Inference Using Lookahead Decoding" — Yichao Fu et al.（2024，2402.02057） | [[Lookahead decoding]] 原文，免草稿模型并行生成 | p252 |
| "EAGLE: Speculative Sampling Requires Rethinking Feature Uncertainty" — Yuhui Li et al.（2024，2401.15077） | [[EAGLE]] 初代，利用隐藏状态做草稿 | p252 |
| "EAGLE-2: Faster Inference of Language Models with Dynamic Draft Trees" — Yuhui Li et al.（EMNLP 2024，2406.16858） | 动态草稿树 | p252 |
| "EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test" — Yuhui Li et al.（2025，2503.01840） | 训练时测试思路扩展加速 | p252 |
| "FlashInfer: Efficient and Customizable Attention Engine for LLM Inference Serving" — Ye et al.（2025，2501.01005） | 面向服务的可定制注意力引擎 | p253 |
| "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers" — Elias Frantar（2022，2210.17323） | [[量化 (post-training)]] 经典方案 | p253 |
| "High-Resolution Image Synthesis with Latent Diffusion Models" — Robin Rombach et al.（CVPR 2021，2112.10752） | [[潜空间]]/LDM 高分辨率图像合成基础 | p253 |
| "Latent Consistency Models: Synthesizing High-Resolution Images with Few-Step Inference" — Simian Luo（2023，2310.04378） | [[Latent consistency]] 少步推理原文 | p253 |
| "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale" — Tim Dettmers et al.（2022，2208.07339） | 8-bit 矩阵乘与离群值处理 | p253 |
| "Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads" — Tianle Cai et al.（2024，2401.10774） | [[Medusa]] 多头并行草稿 | p253 |
| "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism" — Mohammad Shoeybi et al.（2019，1909.08053） | [[张量并行]] 的工程源头 | p254 |
| "Efficient Memory Management for Large Language Model Serving with PagedAttention" — Woosuk Kwon et al.（SOSP 29th, 2023，2309.06180） | [[PagedAttention]] 与 [[vLLM]] 显存管理原文 | p254 |
| "Fast Inference from Transformers via Speculative Decoding" — Yaniv Leviathan et al.（ICML 2022，2211.17192） | [[推测解码]] 奠基论文 | p254 |
| "Ring Attention with Blockwise Transformers for Near-Infinite Context" — Hao Lin et al.（2023，2310.01889） | [[Ring Attention]]/[[上下文并行]] 近无限上下文 | p254 |
| "SageAttention: Accurate 8-Bit Attention for Plug-and-play Inference Acceleration" — Jintao Zhang et al.（2024，2410.02367） | 8-bit 注意力即插即用加速 | p254 |
| Sequence/Context Parallelism — Megatron-LM for NVIDIA（`NVIDIA/Megatron-LM`） | 序列/上下文并行实现资料（原文作者栏即为此写法） | p254 |
| SmoothQuant — Song Han（MIT，`mit-han-lab/smoothquant`） | 激活离群值迁移的平滑量化 | p255 |
| "SparseGPT: Massive Language Models Can Be Accurately Pruned in One-Shot" — Elias Frantar & Dan Alistarh（2023，2301.00774） | 一次性剪枝，关联 [[Sparsity (FLOPS)]] | p255 |
| "SpecVLM: Fast Speculative Decoding in Vision-Language Models" — Haiduo Huang et al.（2025，2509.11815） | [[VLM]] 上的 [[推测解码]] | p255 |
| "TeaCache: Efficient KV Cache Compression via Tensor Decomposition" — Feng Lu et al.（Alibaba TongYi Vision Intelligence Lab, 2025，2411.19108） | 张量分解做 KV 缓存压缩 | p255 |

> [!warning] 原文条目细节存疑处（p252、p256）
> ControlNet 一条在语料中署名 "Lymin Zhang et al."（通行拼写为 Lvmin Zhang），此处按语料照录、检索时用 "ControlNet" 或 arXiv 2302.05543 定位；HumanEval 一条语料署名 "Michelle Pokrass, Qiming Yuan, and Yichen Xu (OpenAI, 2021)"，同样照录而不擅自改写。

### Intelligence Evaluation（p256）

> [!note] 分类理由（p256–p257）
> 9 条覆盖「综合知识与推理基准（[[MMLU]]、Humanity's Last Exam、ARC AGI Prize）、代码与真实软件工程（HumanEval、[[SWE-Bench]]）、嵌入评测（[[MTEB]]）、数学（Grade School Math）、产品级评测方法论（Evals for AI Engineers）与微调实战（How to Fine-Tune Qwen3）」，对应 [[Goodhart's Law]]、[[Elo]]、Evals 等术语，回答「怎么证明模型与优化没有伤到智能」。

| 条目（作者 / 出处 / 年份） | 说明与推理关联 | PDF 页 |
|---|---|---|
| ARC AGI Prize — Greg Kamradt（2025，`arcprize.org`） | 抽象推理竞赛与奖励，考察泛化智能 | p256 |
| *Evals for AI Engineers: Systematically Measuring and Improving AI Applications* — Shreya Shankar & Hamel Husain（O'Reilly Media, forthcoming 2026） | 产品级 eval 体系，与术语 `Evals` 对应 | p256 |
| Grade School Math: Training Verifiers to Solve Math Word Problems — Karl Cobbe & Vineet Kosaraju（2021，2110.14168，`openai/grade-school-math`） | GSM8K 数学应用题与验证器 | p256 |
| "How to Fine-Tune Qwen3 to GPT-4o Level Performance" — Greg Schoeninger（Fine-Tune Fridays, Oxen AI, 2025） | 微调实践案例，关联 [[Fine-tuning]] 与 [[Qwen]] 开放模型 | p256 |
| "Humanity's Last Exam" — Long Phan et al.（Center for AI Safety and Scale AI, 2025，2501.14249，`lastexam.ai`） | 高难度前沿综合试题 | p256 |
| "HumanEval: Evaluating Large Language Models Trained on Code" — Michelle Pokrass, Qiming Yuan & Yichen Xu（OpenAI, 2021，`openai/human-eval`） | 代码生成功能正确性基准 | p256 |
| "MMLU: Measuring Massive Multitask Language Understanding" — Dan Hendrycks et al.（ICLR 2021，`hendrycks/test`） | 多任务语言理解，术语表 `Benchmark (intelligence)` 的举例 | p257 |
| "MTEB: Massive Text Embedding Benchmark" — Niklas Muenninghoff et al.（EACL 2022，2210.07316） | 文本嵌入基准，检验 [[Embedding model]] 质量 | p257 |
| "SWE-Bench: Can Language Models Resolve Real-World Github Issues?" — Carlos Jimenez et al.（ICLR 2024，`swebench.com`） | 真实 GitHub issue 修复，衡量 [[Agent]] 端到端能力 | p257 |

> [!tip] 阅读与复习策略（p235–p257）
> 按问题反查而非通读：问「为什么 decode 慢」→ Architecture 的 FlashAttention 系列 + Inference Optimization Research 的 PagedAttention/FlashInfer；问「如何降本」→ Developer Tools 的 [[vLLM]]/[[SGLang]]/LMCache + Optimization 的量化与推测解码；问「如何验收」→ Intelligence Evaluation 的 [[MMLU]]/[[SWE-Bench]]/[[MTEB]] 与 [[Elo]]。

## Acknowledgements（p259）

作者感谢早期无条件支持他的 Mike Bilodeau、Dannie Herzberg 与四年前录用他的 Tuhin Srivastava、Amir Haghighat、Phil Howes、Pankaj Gupta、Emmiliese von Avis，感谢 Megha 与家人、20 位审稿人（Raymond Cano、Tianshu Cheng、Tri Dao 等）、编辑 Robin Bourjaily、封面与插图/设计贡献者 Luke de Hass、Aaron Relph、Javier Crocco、Raúl López，以及开放模型研究者、开源库贡献者、论文作者与读者——并以「没有读者，我不过是在造非常精细的训练数据」收尾（p259）。

#### 复习检查清单

- [ ] 1. 原文术语表共收录多少条、含哪 3 组同义互指术语？PDF 页码与原书印刷页码的偏移是多少？为什么原文未单列 TPOT，ITL 与 Perceived TPS 如何换算（p211–p231）？
- [ ] 2. 默写 [[TTFT]]、TTFB、[[ITL]]、[[Perceived TPS]]/[[TPS]]、Throughput、Latency percentiles 的定义与度量对象，并解释为何 TPS 被归为延迟指标（p222、p226、p229–p230）。
- [ ] 3. [[Prefill]] 与 [[Decode]] 在算力/带宽属性、产出、关键瓶颈上有何差异？[[Chunked prefill]] 与 [[Disaggregation]] 分别解决什么问题（p214、p216、p218、p226）？
- [ ] 4. [[KV缓存]] 如何把注意力的二次时间降为线性时间？[[PagedAttention]] 与 [[前缀缓存]] 各作用于哪一层，对 [[TTFT]] 的影响是什么（p222、p226）？
- [ ] 5. 对比 static / dynamic / [[连续批处理]] 三种 batching 的触发机制与延迟-吞吐权衡；[[Batch sizing]] 的方向性结论是什么（p214、p216、p218、p222）？
- [ ] 6. 逐条说出 [[Tensor Parallelism]]、[[Expert Parallelism]]、[[Pipeline Parallelism]]、[[Context Parallelism]] 的切分对象、同步原语与适用场景；多节点为何避免 TP（p216、p219、p224、p226、p229）？
- [ ] 7. [[算术强度]] 与 [[Ops:byte ratio]]、[[Roofline模型]] 三者如何联合判定瓶颈？为何 [[Decode]] 是 memory-bound 而 prefill 是 compute-bound（p213、p216、p218、p225、p227）？
- [ ] 8. 列举 PTQ、QAT、[[Weights-only quantization]]、[[Microscaling formats]] 与 [[NVFP4]] 的定义与精度/性能取舍，BF16 相对 FP16 的优势是什么（p215、p218、p223–p224、p226–p227、p231）？
- [ ] 9. [[推测解码]] 的四种原文方案（[[EAGLE]]、[[Medusa]]、[[Lookahead decoding]]、N-gram speculation）各自如何产生 draft token（p219、p223、p228）？
- [ ] 10. [[算子融合]]、[[CUDA graph]]、[[CUTLASS]]/[[CuTe]]、[[FlashAttention]]、[[torch.compile]] 各减少哪类开销（p217–p219、p222、p226）？
- [ ] 11. 写出 B200、B300、[[NVL72]]、[[NVLink]]、[[NVSwitch]]、[[MIG]] 的关键数字；[[GB200]] 与 [[GH200]] 分别配哪款 GPU，为何利于 [[KV缓存]] offload 与 LoRA 热换（p214、p220、p224–p225）？
- [ ] 12. [[冷启动]] 的四段构成是什么？[[Scale to zero]]、[[Autoscaling window]]、[[Cache-aware routing]]、Queue 各自解决什么（p214、p216、p215、p227–p228）？
- [ ] 13. [[Active-active]] 与 [[Active-passive]]、蓝绿部署、Canary、Shadow traffic 的区别是什么？[[SLA]] 与 [[SLO]]、Data sovereignty 分别约束什么（p213、p215、p218、p228）？
- [ ] 14. [[ASR]]、[[VAD]]、Diarization、[[RTF]] 的关系是什么？为什么原文 1 小时音频 6 秒转完的 RTF 写作 600，且与常见口径相反（p214、p218、p227、p231）？
- [ ] 15. 图像生成流水线的三段是什么？[[CLIP]]、[[SDXL]]、[[Latent consistency]]、Few-step image generation、Classifier-free guidance、[[VAE]] 各自扮演什么角色（p216、p219、p222、p228、p230）？
- [ ] 16. [[Goodhart's Law]]、[[Elo]]、Evals、Benchmark (intelligence) 与 Benchmark (performance) 如何区分？Appendix B 的 Intelligence Evaluation 类列出了哪 9 条资源（p215、p219–p220、p256–p257）？
- [ ] 17. Appendix B 的 6 个分类及各自条数是多少？作者另荐的三本书是哪三本？为什么原文「类内按标题字母序」的说法不成立（p235–p257）？

---

## 全书概念速查（双链索引）

> [!tip] 核心术语横向跳转
> [[推理工程]] · [[延迟百分位]] · [[吞吐量]] · [[端到端延迟]] · [[TTFT]] · [[ITL]] · [[模型选择]] · [[微调]] · [[蒸馏]] · [[AI原生应用]] · [[预填充与解码]] · [[KV缓存]] · [[算术强度]] · [[Roofline模型]] · [[FlashAttention]] · [[MoE]] · [[HBM]] · [[张量核心]] · [[MIG]] · [[Hopper]] · [[Blackwell]] · [[CUDA]] · [[算子融合]] · [[vLLM]] · [[SGLang]] · [[TensorRT-LLM]] · [[量化]] · [[FP8]] · [[推测解码]] · [[Medusa]] · [[EAGLE]] · [[前缀缓存]] · [[张量并行]] · [[专家并行]] · [[PD分离]] · [[视觉语言模型]] · [[ASR]] · [[TTS]] · [[说话人分离]] · [[上下文并行]] · [[容器化]] · [[NIM]] · [[自动扩缩]] · [[冷启动]] · [[Scale to Zero]] · [[零停机部署]] · [[可观测性]]

---

## 全书综合复习检查清单

> [!note] 使用方法
> 各章与附录末尾已有分组检查题，以下为跨章综合题，用于检验是否能从「应用 SLA」一路推到「硬件选型 + 优化组合 + 生产扩缩」。

- [ ] 1. TTFT、ITL、TPS、端到端延迟分别度量什么？为什么延迟要看百分位而不是均值？
- [ ] 2. 在线 vs 离线、消费者 vs B2B 应用对推理系统的 SLA 与成本约束有何不同？
- [ ] 3. prefill 与 decode 阶段的计算/访存特征有何差异？KV cache 为什么是 decode 阶段的主要瓶颈？
- [ ] 4. 如何用算术强度（Ops:Byte）与 roofline 模型判断一个推理负载是 compute-bound 还是 memory-bound？
- [ ] 5. Hopper、Ada Lovelace、Blackwell、Rubin 各代 GPU 在算力、显存、带宽与互联上的关键差异是什么？
- [ ] 6. CUDA kernel 选择与 kernel fusion 各自解决什么开销？vLLM、SGLang、TensorRT-LLM 的调度与内存管理有何差异？
- [ ] 7. 量化如何同时影响显存、带宽、算力与质量？PTQ 与 QAT、FP8/FP4 各自的适用条件是什么？
- [ ] 8. 推测解码为什么能加速而不改变输出分布？Draft-Target、Medusa、EAGLE、N-gram/Lookahead 的差别在哪里？
- [ ] 9. 前缀缓存、KV cache 分层存储与 cache-aware routing 如何配合？长上下文场景下如何避免缓存失效？
- [ ] 10. 张量并行、专家并行、多机推理各自解决什么瓶颈，通信代价如何？
- [ ] 11. PD 分离（Disaggregation）的工作原理与适用条件是什么？NVIDIA Dynamo 在其中的角色是什么？
- [ ] 12. VLM、Embedding、ASR、TTS、图像生成、视频生成各自最突出的推理瓶颈与优化手段是什么？
- [ ] 13. 自动扩缩中并发、批大小、冷启动、路由与队列、scale to zero 之间如何相互制约？
- [ ] 14. 多云 GPU 采购、地理感知负载均衡、可靠性与安全合规要注意哪些问题？
- [ ] 15. 零停机部署、成本估算、可观测性以及客户端异步/流式协议各自在生产链路中承担什么职责？

> [!warning] 原文问题阅读提示
> 本笔记已在正文原位用 `[!warning]` 标注原书的印刷/PDF 页码差异、纯图像页无文字层、图号重号、表格与正文硬件口径差异、TensorRT-LLM V0/V1 命名陷阱、原文笔误（如「Grace GPUs」、TOC 断词 `Cache- Aware`、附录 TPOT 缺条与字母序声明不成立等）。所有标注均据原文如实记录，未编造截图内容，也未用外部知识补写原文未给出的参数。

## 相关笔记

- [[Designing Machine Learning Systems An Iterative Process for Production-Ready]] —— 本轮同批整理，覆盖训练数据、特征、离线评估、部署与监控的完整 ML 系统链路
- [[AI Engineering Building Applications with Foundation Models]] —— 基础模型应用工程视角，与本书的推理底层优化互补
