---
title: "ARCHITECTURE.md"
source: "ARCHITECTURE.md.pdf"
author: "matklad (Aleksey Kladov)"
tags:
  - AI
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 1
status: 精读完成
rating: 重点复习
source_chars: 3843
---

# ARCHITECTURE.md

> [!abstract] 全文主线
> 如果你维护一个 **1 万–20 万行**的开源项目，作者强烈建议在 README / CONTRIBUTING 旁加一个 **ARCHITECTURE.md**。这不是"多写文档"的老生常谈，而是一份**低成本高杠杆**的文件：填补"偶然贡献者"与"核心开发者"之间的认知鸿沟——后者强在掌握项目的**物理架构（physical architecture）**心智地图。核心法则：**只写不太可能频繁变化的东西**，保持简短，每年 revisit 几次即可，不要试图与代码同步。

---

## 一、为什么需要 ARCHITECTURE 文档（p1）

> [!note] 核心开发者与偶然贡献者的差距
> 作者基于贡献与维护双视角得出：两者最大差异在于**对项目物理架构的知识**。
> - 不熟悉项目：写一个 patch 约多花 **2×** 时间；但**搞清楚该改哪里**要多花 **10×** 时间。
> - 老贡献者：脑中有代码心智地图（mental map），不再顺序读文件，而是直接跳到"东西应该在的地方"，不在就移动它。**心智地图即事实来源（source of truth）**。

> [!tip] ARCHITECTURE 文件的价值
> 是**低成本高杠杆**弥合差距的方式。作者自认文档马虎（常把 commit message 写成 "simplify"），仍强烈安利此文件。

---

## 二、核心法则：只写稳定内容（p1）

> [!warning] 主经验法则（rule of thumb）
> **只指定不太可能频繁变化的东西（only specify things that are unlikely to frequently change）。** 不要试图让它和代码保持同步——改为**每年 revisit 几次**。保持简短：每位常驻贡献者都得读它；越短，越不容易被未来变更作废（invalidate）。

---

## 三、怎么写：结构建议（p1）

> [!note] 三段式骨架
> 1. **鸟瞰概述（bird's eye overview）**：先讲清楚要解决什么问题。
> 2. **Codemap（代码地图）**：描述粗粒度模块及其相互关系，回答两个问题：
>    - "做 X 的东西在哪？"（where's the thing that does X?）
>    - "我正看的东西是干嘛的？"（what does the thing I'm looking at do?）
> 3. **横切关注点（cross-cutting concerns）**：codemap 之后单独成节。

> [!warning] Codemap 的边界
> Codemap 是**国家的地图，不是各州地图的 atlas**——避免深入每个模块内部实现，把细节抽到单独文档或（更好）内联文档。借机反思项目结构：codemap 里想摆在一起的东西，运行 `tree .` 时是否真的相邻？

---

## 四、命名与链接的写法（p1）

> [!note] 命名重要实体，但不要直接链接
> - **要**明确命名重要的文件、模块、类型。
> - **不要**直接链接它们（链接会失效 / go stale）。
> - 改为**鼓励读者用符号搜索（symbol search）按名字找实体**——无需维护，还能顺带发现同名相关事物。

---

## 五、显式标注架构不变量与边界（p1）

> [!note] 架构不变量（invariants）
> 重要不变量常以"**某物的缺失**"表达，从读代码很难悟出。例：web 开发里"model 层**不依赖** view"——代码里 Nothing specifically 表达这点，必须有文档点明。

> [!tip] 边界（boundaries）
> 指出层与系统间的边界。边界隐含了其后系统的实现信息，甚至**约束所有可能实现**；但随机看代码极难发现好边界（good boundaries have measure zero——好边界测度为 0，几乎无处可寻）。文档要把它点出来。

---

## 六、范例与出处（p1）

> [!info] 推荐范例
> 好的 ARCHITECTURE 文档范例：rust-analyzer 的 `architecture.md`。本文出自 matklad 的系列 "One Hundred Thousand Lines of Rust"。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. ARCHITECTURE.md 建议用在什么规模的项目？它与 README / CONTRIBUTING 什么关系？
> 2. 核心开发者与偶然贡献者的差距，最主要体现在哪里（2× vs 10× 指什么）？
> 3. 写 ARCHITECTURE 的主经验法则是什么？要不要和代码同步？多久 revisit？
> 4. Codemap 要回答哪两个问题？为什么比喻成"国家地图不是各州 atlas"？
> 5. 命名实体时，为什么"不要直接链接"而鼓励符号搜索？
> 6. 架构不变量常以什么形式表达？举一个 web 开发的例子。
> 7. 为什么"好边界测度为 0"？文档为什么要显式点出边界？
> 8. 推荐的好 ARCHITECTURE 范例是哪个项目的哪个文件？
> 9. 心智地图（mental map）在作者视角下是什么角色？
> 10. 横切关注点（cross-cutting concerns）放在文档哪一部分？

## 相关笔记

- [[ARCHITECTURE.md]]
- [[CLAUDE.md]]
- [[AGENTS.md]]
- **README**
- **Codemap**
- **架构不变量**
- **物理架构**
- **心智地图**
- **横切关注点**
- **rust-analyzer**
- **开源项目维护**
- **技术文档**
