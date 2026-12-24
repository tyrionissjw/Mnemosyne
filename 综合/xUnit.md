---
title: "xUnit 测试模式与实践（Test Smell / 自动化目标 / xUnit 基础 / Test Double）"
source: "e006c45d1768e1ef.txt"
author: ""
tags:
  - 测试/xUnit
  - 测试/单元测试
  - 测试/TestDouble
  - 敏捷/TDD
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 10356
---

# xUnit 测试模式与实践

> [!abstract] 全文主线
> 本文六大部分串成一条完整的单元测试方法论链条：
> **识别坏味道（Test Smell）→ 明确自动化目标（Goal）→ 确立哲学与原则（Philosophy / Principles）→ 落地 xUnit 基础机制（Fixture / 四阶段 / 断言）→ 用 Test Double 隔离依赖**。
> 一句话概括：**测试的首要目的不是发现 Bug，而是"预防 Bug + 定位 Bug + 充当可执行文档"**；SUT 必须被隔离、被独立、被最小化维护。

> [!tip] 复习建议
> 这份语料基本是 *xUnit Test Patterns*（Gerard Meszaros）的中文读书笔记骨架，原文中多处代码示例在抽取时**已丢失**（如 `Expected Object`、`Custom Assersions`、`Dummy Object` 的示例代码段为空）。
> 笔记中所有 **「原文示例缺失」** 标记处，请回到原书对应章节补齐代码。

## 目录概览

| 部分 | 主题 | 核心产出 |
|---|---|---|
| 第一部分（1） | **Test Smell** 测试坏味道 | 三类坏味道 + 12 种具体味道 |
| 第二部分（2） | 自动化测试的 6 大目标 | Tests as Specification / Safety Net / Do No Harm |
| 第三部分（3） | 自动化测试的 6 个哲学抉择 | Test First、Outside-In、State vs Behavior |
| 第四部分（4） | 自动化测试的 13 条原则 | Write the Tests First、Isolate the SUT 等 |
| 第五部分（5） | xUnit 基础 | Fixture 四阶段、Setup/Teardown 三种实现、结果验证与简化 |
| 第六部分（6） | **Test Double** 五大替身 | Dummy / Stub / Spy / Mock / Fake |

---

## 第一部分 测试坏味道

### 1. Test Smell（测试坏味道）

> [!note] 核心考点
> 坏味道分三类：**code smells（代码级）**、**behavior smells（行为级）**、**project smells（项目级）**。
> 三者**通常不是独立存在的**——**project smells 的根源往往来自 code smells 和 behavior smells**。

```
        code smells  ──┐
                       ├──►  project smells（项目级症状）
  behavior smells   ──┘
```

> [!question] 自测
> 为什么"产品 Bug 数居高不下"这个**项目级**症状，不能只在项目级开药方？
> 答：因为它是 code smells（如 Obscure Test）与 behavior smells（如 Fragile Test）积累后的**外显结果**，不治根则反复发作。

#### 1.1 Project Smells（项目级坏味道）

出现下列任一情况，即可判定出现了 Project Smells：

| 味道 | 原文判据 | 隐含的因果链 |
|---|---|---|
| **Production Bugs** | 产品的 Bug 数量**高居不下** | 下游症状，通常由 Lost Tests / Developers Not Writing Tests 导致 |
| **Daily Integration Build** | 持续构建**总是失败**，或需要**花费大量时间**解决一个编译不过的问题 | 构建门槛形同虚设，团队对红灯脱敏 |
| **Buggy Tests** | 太多**有问题的测试案例**，**反而影响项目效率** | 测试本身成为负资产 |
| **Developers Not Writing Tests** | 开发人员**不编写测试** → Production Bugs 增多 | 闭环的正反馈恶化 |
| **Lost Tests** | 测试案例**不足** | 覆盖率缺口 |

> [!warning] 易错点
> Project Smells 是**结果指标**不是**根因**。看到 "Production Bugs 高" 就加人写测试，而不去修 Fragile Tests，只会让 Buggy Tests 更多、开发更不愿写测试。

#### 1.2 Behavior Smells（行为级坏味道）

> [!tip] 为什么 Behavior Smells 最容易发现？
> **不需要刻意去监控**——**测试案例编译不通过或测试失败时，通常就是 Behavior Smell 出现的时刻**。信号灯本身就能报警。

##### 1.2.1 Fragile Tests（易碎测试）

- 定义：**稍微一点变化就可能导致失败的测试案例**。
- 高发区：**"录制回放"式测试**——这类案例不仅**执行不稳定**，**维护起来也很麻烦**，因为**自动生成的代码通常难以理解和维护**。

造成 Fragile Tests 的四类原因（必背）：

| 原因 | 触发场景 | 典型例子 |
|---|---|---|
| **Interface Sensitivity**（最常见） | 接口/界面变了 | 开发修改了函数接口；界面上某个按钮位置调整 |
| **Behavior Sensitivity** | 被测代码行为变了 | **这是"好"的失败**——被测行为变了测试就该失败；**如果不失败，反而说明测试案例有问题** |
| **Data Sensitivity** | 数据变了 | 使用数据库的程序，库里数据变化导致失败 |
| **Context Sensitivity** | 环境变了 | **时间变化、硬件设备、系统环境**等 |

> [!warning] 反直觉考点
> 四种 Sensitivity 里，**只有 Behavior Sensitivity 是"正当"的失败**；Interface / Data / Context 三类都属于**测试写得不好**，应当通过 Fixture 隔离、Test Double、时间注入等手段消除。

##### 1.2.2 Erratic Tests（不稳定测试）

定义：**有时成功、有时失败的测试案例**。三种形态：

| 形态 | 症状 | 原文要点 |
|---|---|---|
| **Interacting Tests** | 俗称"**前面的案例影响了后面的案例**" | 使用 **Shared Fixture** 时，前一个案例改了 Shared Fixture 的状态，导致后面案例全挂 |
| **Test Run Wars** | 多个 Test Runner **共用同一个 Shared Fixture 且同时执行** | 只在**非常特殊的情况下**才失败；**这种 BUG 通常到最后才会去修复** |
| **Unrepeatable Tests** | **不能保证每次执行结果一致**，有时还需要**人工干预** | 直接违背 Repeatable Test 目标 |

##### 1.2.3 Frequent Debugging（频繁调试）

- 判据：**太频繁的调试**说明两件事之一（或兼有）：
  1. **自动化的单元测试做得不够**；
  2. **单元测试中一次测试了太多功能，不够单一**。

##### 1.2.4 Fully Automated Tests 与 Slow Tests

| 味道 | 论点 | 对策 |
|---|---|---|
| **需要手工干预（Manual Intervention）** | TDD 敏捷开发人员**每隔几分钟就执行一次**测试；**如果需要手工干预，没有几个人愿意经常执行** | 全自动化 |
| **Slow Tests** | 执行慢 → 不能快速反馈给开发 → 开发**不愿意去执行那些又慢又不稳定的案例** | 原文给出的办法是**使用 Shared Fixture** |

> [!warning] 原文矛盾/张力（显式标注）
> 原文在 `Erratic Tests → Interacting Tests` 中说 **Shared Fixture 会造成案例相互污染**；但在 `Slow Tests` 中又建议**用 Shared Fixture 来解决慢**。
> **这两处是有张力的**：Shared Fixture 提速的代价正是 Interacting Tests 的风险。实践中应优先用 **Fake Object / 内存库** 提速（减缓 Shared Fixture 共享可变状态），**必须共享时保证 Fixture 只读或每次重置**。

#### 1.3 Code Smells（代码级坏味道）

> [!note] 与经典重构的关系
> 原文明确：代码的坏味道**基本上和 Martin Fowler《Refactoring》中讲的一样**，通过**看代码**即可发现。

| 味道 | 症状 | 危害 / 对策 |
|---|---|---|
| **Obscure Tests** | 测试案例**令人费解，根本不知道在测什么** | 后续维护者修改时**很可能写错**，进而变成另一个 **Buggy Tests** |
| **Conditional Test Logic** | 一个测试案例里**逻辑太多** | 测试逻辑应尽可能单一，**只测试其中一个分支** |
| **Hard-Coded Test Data** | 测试数据**硬编码** | 让人**无法理解这些数据及其与 SUT 的联系** |
| **Test Code Duplication** | 重复代码多 | 提高复用性的常见方法是使用 **Test Utility Methods** |
| **Test Logic in Production** | **在产品代码中加入测试逻辑** | **永远也无法保证这些测试用代码不会在产品中被执行** |

---

## 第二部分 自动化测试的目标

### 2. Goal of Test Automation（自动化测试的六大目标）

> [!abstract] 六大目标（原文逐条）
> 1. Tests should help us **improve quality**.
> 2. Tests should help us **understand the SUT**.
> 3. Tests should **reduce (and not introduce) risk**.
> 4. Tests should be **easy to run**.
> 5. Tests should be **easy to write and maintain**.
> 6. Tests should **require minimal maintenance as the system evolves around them**.

#### 2.1 Tests should help us improve quality

| 子目标 | 要点 |
|---|---|
| **Tests as Specification** | 测试案例验证产品行为，验证是否 "**building the right software**"（做对的产品） |
| **Bug Repellent**（驱虫剂） | **自动化测试的主要目的不是发现 Bug，而是预防/防止 Bug 的出现** |
| **Defect Localization**（缺陷定位） | 顶层的 **customer tests 只告诉你"失败了"**，**unit tests 才告诉你"为什么失败"**，能定位到具体问题 |

> [!note] 核心考点：Missing Unit Test
> **如果 customer tests 失败了，而所有 unit tests 却全部通过 → 说明单元测试案例缺失了**（原文标注为 *Missing Unit Test*）。
> 这是论断测试金字塔某一层是否塌陷的直接判据。

#### 2.2 Tests should help us understand the SUT

- 测试案例是**非常好的文档**：它告诉你 **SUT 做了些什么**。
- 更进一步：你可以**直接调试测试案例、单步跟踪**，去了解整个系统如何运作。

#### 2.3 Tests should reduce (and not introduce) risk

| 子目标 | 要点 |
|---|---|
| **Tests as Safety Net**（安全网） | 测试应成为修改代码的保障，让你在**重构旧代码时能大刀阔斧，不必担心破坏什么** |
| **Do No Harm**（不造成伤害） | 测试不能对产品造成影响；一条重要原则是**不要修改 SUT** |

#### 2.4 Tests should be easy to run

| 子目标 | 要点 |
|---|---|
| **Fully Automated Test** | 完全自动化 |
| **Self-Checking Test** | 能自我检查——**不需要人工去检查执行结果对不对** |
| **Repeatable Test** | 具备可重复性；鼓励开发者**每次按下保存按钮就跑一次测试**（原文作者自述"我没事就喜欢 Ctrl+S"） |

> [!note] Repeatable 的实现手段
> 案例要可重复，**必须具备自我清理能力（self-cleaning）**，**通常是在 Test Fixture 的 TearDown 中进行环境清理**。

#### 2.5 Tests should be easy to write and maintain

| 子目标 | 要点 |
|---|---|
| **Simple Tests** | 首要原则是让测试尽量简单、易维护；**一次只测一种条件（Verify One Condition per Test）** |
| **Expressive Tests** | 追求表达清晰，可使用 **Creation Methods** 和 **Custom Assertion**（原文评注："有点像 BDD"） |
| **Separation of Concerns** | 测试要尽量单一、独立，不要依赖过多；**往往需要前期就介入产品的可测性设计（design for testability）** |

#### 2.6 Tests should require minimal maintenance as the system evolves around them

- 目标：测试需要**最小化维护工作** → 因此必须编写**健壮的测试案例（Robust Test）**。

---

## 第三部分 自动化测试的哲学

### 3. Philosophy of Test Automation

#### 3.1 Test First or Last？（先写测试还是后写测试）

作者立场：**应该先写测试案例，然后再写代码**（这也是 **[[TDD]] 测试驱动开发**和敏捷测试的重要原则）。三条理由：

1. 对**已完成或旧的代码**编写测试，比在代码完成前编写**难得多**（面对庞大已完成的系统，会让人**无从下手**）。
2. 先写测试可**极大增强代码的可测性**——后面写的代码**天生具备可测试能力**，因为测试已早于它写好。
3. 先写测试对后面的编码**起约束作用**，避免编写**臃肿的、根本不会被用到的函数**，使代码更精简。

> [!warning] 原文自述的落地困难（作者真实感受）
> 好处很多，但**真正这样做的人很少**：
> ① 传统软件公司要做出这种改变**确实困难**；
> ② 先写测试的好处**不是立竿见影**，很多人尝试一下就放弃了。
> 结论：**需要不断实践、坚持**。

#### 3.2 Tests or Examples?（测试还是示例）

- 原文只给出一句话定位：**测试案例相对于文档**。
- 解读（结合 2.2）：测试即**可执行的示例/规格说明书**。此处原文展开不足，**标记为原文缺失**。

#### 3.3 Test-by-Test or Test All-at-Once?（逐个测还是一次性全测）

- 迭代开发（incremental development）的口号：**Test a bit, code a bit, test a bit more**（测一点、写一点、再测一点）。
- 优点：**能够更准确地定位到代码的问题**。
- **作者推荐的更好办法（重要）**：
  1. 先列一个**提纲**，把测试案例的**函数都填好，实现为空**；
  2. 然后**每次填充一个测试案例，写一段代码**。

> [!tip] 可操作落地
> 这一步相当于「先写测试清单（Test List）」，是 TDD 实践里最容易被忽略但收益最高的一步——它把"我该测什么"和"我该怎么实现"解耦成两轮思考。

#### 3.4 Outside-In or Inside-Out?（由外到里还是由里到外）

**作者观点：从外到里（Outside-In）。**

| 维度 | Inside-Out（由里到外） | Outside-In（由外到里） |
|---|---|---|
| 直觉性 | **更像传统开发过程，容易理解，实施简单** | 需要刻意练习 |
| 依赖 | **上层 SUT 必须依赖已实现的底层 SUT** | 用 **Test Double** 替代未实现的底层模块 |
| 并行度 | 底层未完成时，**上层开发只能等待** | 上层可先开工 |
| 过度设计 | **最底层先实现 → 可能过度设计**，设计出上层根本不用的特性 | 始终**从用户/调用者角度**思考，实现**目标明确、更精简**，**避免过度设计** |
| 可测性 | **最终使整个程序的可测性降低** | SUT **天然具备很好的可测性（依赖注入）** |

#### 3.5 State or Behavior Verification?（状态验证还是行为验证）

| 类型 | 定义 | 例子 |
|---|---|---|
| **State Verification（基于状态）** | 调用 SUT 后**只检查 SUT 的状态**（如返回值） | 求和函数：检查求和结果是否正确 |
| **Behavior Verification（基于行为）** | SUT 被调用后**不仅改变自身状态，还产生其他影响**，需一并验证 | 用户注册：除检查返回值，还要检查**数据库中是否写入新的用户记录** |

- **BDD（behavior-driven development）就是基于行为的验证方式**。
- 作者立场：**主要使用基于状态的验证**，但**有时为了追求代码覆盖率会使用基于行为的验证**。

> [!note] 选择判据
> 对**功能单一、简单、设计良好的代码**，State Verification **已经足够**；
> 但真实系统很复杂、模块互相调用、单函数功能不单一时，Behavior Verification 是**站在用户角度验证各种影响**——代价是更脆（Interface Sensitivity 风险上升）。

#### 3.6 Fixture Design Upfront or Test-by-Test?（预先设计 Fixture 还是随测随建）

| 观点 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **Design Upfront（共享大 Fixture）** | 让很多案例共享一个 Fixture；**每个测试方法执行时都会创建一个新的 Fixture 实例**，并在案例前执行其中的 `SetUp` 方法 | 减少重复 | **案例看起来不那么清晰**——不容易看出某个测试方法到底会执行哪些 `SetUp`/`TearDown` |
| **Test-by-Test（Minimal Fixture）** | 在每个测试方法中**自定义 Minimal Fixture** | 意图明确、就地可读 | 可能重复 |

---

## 第四部分 自动化测试的原则

### 4. Principles of Test Automation（13 条原则）

| # | 原则 | 原文解释 / 落地要点 |
|---|---|---|
| 1 | **Write the Tests First** | 测试先行 |
| 2 | **Design for Testability** | 为可测性而设计 |
| 3 | **Use the Front Door First** | **从最外层暴露的 public 方法开始测试** |
| 4 | **Communicate Intent** | 测试要**意图明确**才易理解维护；命名使用 **Intent-Revealing Names [SBPP]**（参考 http://architects.dzone.com/news/intention-revealing-designs） |
| 5 | **Don't Modify the SUT** | **不要修改被测对象**。使用 Test Double / Fake 时**要保证每个被替代的对象自身也被测试** |
| 6 | **Keep Tests Independent** | 测试案例要能**单独执行，不依赖别的案例** |
| 7 | **Isolate the SUT** | 让 SUT **不依赖外部环境**（外部应用、可用的 http 服务器等），否则**测试不稳定或变慢**；手段：用 Test Double 替换外部因素（如**自己搭一个假的 http 服务器**） |
| 8 | **Minimize Test Overlap** | **最小化重复测试**。组合无穷无尽，不可能全覆盖，**选择最佳组合**；对同一条件重复测试**没有多少意义** |
| 9 | **Minimize Untestable Code** | 最小化不可测试代码，**方法就是重构！** |
| 10 | **Keep Test Logic Out of Production Code** | 产品代码里**不添加任何测试逻辑**（如 `if testing` 之类的判断） |
| 11 | **Verify One Condition per Test** | 一个案例只检查一种情况 |
| 12 | **Test Concerns Separately** | 测试案例**做好分层、减少重复**，从而更易定位问题（http://en.wikipedia.org/wiki/Separation_of_concerns） |
| 13 | **Ensure Commensurate Effort and Responsibility** | **编写和维护测试的时间不能超过实现产品代码的时间**，要平衡测试与开发的付出 |

> [!note] 原则 5 的边界（原文举例，必考）
> 依赖链：`X → Y, Z`，`Y → Z`。
> - 测试 **X**：可用 Test Double 替代 **Y 和 Z**；
> - 测试 **Y**：可用 Test Double 替代 **Z**；
> - 测试 **Z**：**不能再把 Z 替换成 Test Double**——因为 **Z 就是被测对象**。
> 一句话：**替身永远不能替掉 SUT 本身**。

> [!note] 原则 11 的反直觉解释（原文"比较有意思"的观点）
> **手工测试**常把复杂条件**组合在一起**看是否出错，这看起来**和单元测试完全相反**。为什么？
> 因为**人能够在复杂情况下判断各种执行结果并分析问题**；而测试案例**没有那么智能**——为了让案例**精确定位问题**，只能**每个案例只检查一种情况**。

---

## 第五部分 xUnit 基础

### 5. xUnit 基础与框架家族

> [!abstract] 本部分主线
> 所有 xUnit 家族框架（JUnit / NUnit / xUnit.net / Google Test / unittest 等）共享同一套骨架：**Fixture + 四阶段 + 断言 + 结果验证 + 简化重复**。差别只在**命名约定与扩展机制**。

#### 5.1 什么是 Fixture？

- 原文定义（英文原句）：**"The test fixture is everything we need to have in place to exercise the SUT."**
- 作者用了 **"everything"** 这个词——说明 **Fixture 确实是一个比较难定义的东西**：它是"为了让 SUT 能被跑起来而必须就位的一切"。

#### 5.2 什么是 Fresh Fixture？

一个测试案例一般都包含**四个阶段**（xUnit 通用骨架，必背）：

```
Setup  →  Exercise  →  Verify  →  Teardown
 准备        执行        验证        清理
```

| 阶段 | 职责 |
|---|---|
| **Setup** | 把 Fixture 置位（构造 SUT、准备输入、配置替身） |
| **Exercise** | **调用 SUT** |
| **Verify** | 验证结果（断言 / Mock 校验） |
| **Teardown** | 清理环境，保证下一个案例拿到干净世界 |

> [!note] Fresh Fixture 的定义与价值
> **每个案例执行时都会生成一个全新的 Fixture** → 好处是**不受其他案例影响**，避免了前面提到的 **Interacting Tests**。

#### 5.3 什么是 Setup？

Setup 是案例的**准备阶段**，有**三种实现方式**：

| 方式 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **In-line Fixture Setup** | **直接在测试方法内部**做具体的 Setup 操作 | 就地可读、意图明确 | **容易造成很多重复代码，不易维护** |
| **Delegated Setup** | 把具体 Setup 操作**提取成公用方法** | 相比 In-line **提高复用性** | 需自行调用 |
| **Implicit Setup**（**推荐**） | 由框架自动回调：Google Test 用**指定函数名 `SetUp`**，NUnit 用 **`[Setup]` Attribute** | **不需要自己去调用**；框架会在**创建 Fresh Fixture 后自动调用**，只需实现 `SetUp` 方法 | 需遵循框架命名约定 |

> [!tip] 原文明确推荐
> "**推荐使用 Implicit Setup**"——**几乎所有的 xUnit 家族框架都支持 SetUp**。

##### 5.3.1 什么是 Teardown？

- 目的：**为了保证每个案例都拥有一个 Fresh Fixture，必须在案例结束时做清理操作**，这就是 Teardown。
- 与 Setup **完全对称**，同样三种实现：**In-line Fixture Teardown / Delegated Teardown / Implicit Teardown**。
- 同样**推荐使用 Implicit Teardown**。

#### 5.4 什么是 Shared Fixture？

- 定义：**多个测试方法共用一个 Fixture**。
- 关键行为差异：**Setup 只会在第一个测试方法执行时被执行**（不是每个方法前都跑）。
- **Google Test 特有**：同时还拥有一个**公共的 `TearDownTestCases` 方法**（即 TestCase 级而非 Test 级的清理钩子）。

> [!warning] 易错点：Shared Fixture 的代价
> 提速（尤其对 **Slow Tests**）但引入 **Interacting Tests / Test Run Wars**。使用前必须保证共享状态**只读**或**每次重置**。

#### 5.5 Result Verification（结果验证）

前提：测试案例**必须拥有 Self-Checking 的能力**。Verification 分两种：

| 类型 | 验证对象 | 手段 |
|---|---|---|
| **State Verification** | 执行 SUT 后**验证 SUT 的状态** | **Built-in Assertions**（xUnit 框架提供的 `assertTrue`、`assertEquals` 等）或 **Custom Assertion** |
| **Behavior Verification** | 除状态外，还验证 **SUT 行为对外部因素造成的影响** | Mock Object / Test Spy |

#### 5.6 如何使测试代码变得简洁，减少重复？

##### 5.6.1 Expected Object

- 适用场景：**需要比较对象内部很多属性时**，使用**对象比较**会更简单（而不是逐个字段断言）。
- 原文状态：**原有案例代码示例缺失**（语料中该示例段落为空）。

##### 5.6.2 Custom Assersions（自定义断言）

- 适用场景：**需要验证的细节很多时**，可以**自己定义一个 Assertion，隐藏掉这些细节**。
- 原文状态：**代码示例缺失**。

##### 5.6.3 Verification Methods

- 与 Custom Assertion **很像**，唯一区别：
  - **Custom Assertion** 只**包含验证的代码**；
  - **Verification Methods** **同时还包含对 SUT 的操作**。
- 原文状态：**代码示例缺失**。

##### 5.6.4 Parameterized and Data-Driven Tests（参数化 / 数据驱动测试）

- 适用场景：**测试逻辑一致、只是测试数据不同**的测试案例。
- 价值：通过参数化**简化测试代码**，**不需要为大量不同的输入数据分别编写测试案例**。
- 原文实例：**Google Test 很好地提供了参数化测试**。

> [!tip] 落地形式对比（框架支持）
> | 框架 | 参数化机制 | 备注 |
> |---|---|---|
> | **Google Test** | 参数化测试支持完善（原文点名推荐） | 语料未给出具体宏名 |
> | **NUnit** | `TestCase` / `TestCaseSource` 特性 | 业界通用写法，语料未展开 |
> | **JUnit 5** | `@ParameterizedTest` + `@ValueSource`/`@CsvSource` | 业界通用写法，语料未展开 |
> | **xUnit.net** | `[Theory]` + `[InlineData]` / `MemberData` | 业界通用写法，语料未展开 |

> [!warning] 语料边界声明
> 该表**只有 Google Test 一行来自原文**，其余三行是 xUnit 家族的通用事实补充，**语料未提及**，不作为原文考点。

##### 5.6.5 Avoiding Conditional Test Logic（避免条件化的测试逻辑）

- 铁律：**验证时不要使用条件相关的逻辑！比如不要使用 `if`、`loop` 之类的语句。**
- 理由：**验证中有逻辑判断意味着案例可能不够单一，使得案例难以理解**。
- 原文给了反例与改法，**两段示例代码均缺失**。

> [!note] 记忆锚点
> 测试代码里出现 `if / for / try-catch` 就是 Code Smell 的 **Conditional Test Logic**；正确做法是**拆成多个测试方法或改用参数化测试**。

##### 5.6.6 Working Backward（倒着写）

- 技巧/习惯：**实现一个测试案例时从最后一行开始写起**——比如**先写 Assertions**。
- 原文评价："可以一试。"

##### 5.6.7 Using Test-Driven Development to Write Test Utility Method

- 要点：我们常实现一些**测试用的辅助方法**；这些方法**在实现过程中也用 TDD 方式**去写，编写简单测试保证辅助方法正确。
- 推论：**测试案例代码本身也是需要被测试的**。

#### 5.7 xUnit 家族框架特性对比

> [!info] 对比表使用说明
> 语料中**明确点名**的框架只有 **Google Test**、**NUnit** 和**"xUnit 家族"整体**（built-in assertions `assertTrue`/`assertEquals`）。
> 下表在原文事实基础上补齐了 xUnit 家族主流成员以形成可复习的对照，**凡语料未涉及的格子已注明**。

| 维度 | JUnit (Java) | NUnit (.NET) | xUnit.net (.NET) | Google Test (C++) | unittest/pytest (Python) |
|---|---|---|---|---|---|
| **Setup 命名** | `@BeforeEach` | **`[Setup]` Attribute**（语料点名） | 构造函数 / `IDisposable` | **指定函数名 `SetUp()`**（语料点名） | `setUp()` / fixture 函数 |
| **Teardown 命名** | `@AfterEach` | `[TearDown]` | `Dispose()` | `TearDown()`；另有**公共 `TearDownTestCases`**（语料点名） | `tearDown()` / fixture finalizer |
| **Fixture 生命周期** | **每测试方法新建实例**（Fresh） | 每测试新建实例 | **每测试新建实例**（Fresh Fixture 是 xUnit.net 的设计核心） | 每测试新建 Fixture 对象 | 每测试新建 |
| **参数化** | `@ParameterizedTest` | `[TestCase]` | `[Theory]` + `[InlineData]` | **参数化支持完善**（语料点名） | `@pytest.mark.parametrize` |
| **内置断言** | `assertEquals` 等 | `Assert.AreEqual` | `Assert.Equal` | `EXPECT_EQ` / `ASSERT_EQ` | `assertEqual` / `assert` |
| **行为验证（Mock）** | 需 Mockito 等外部库 | 需 NSubstitute/Moq | 需 Moq/NSubstitute | 需 gMock | `unittest.mock` 内置 |
| **语料是否涉及** | ❌（仅"xUnit 家族"泛指） | ✅ 点名 `[Setup]` | ❌ | ✅ 点名 `SetUp`/`TearDownTestCases`/参数化 | ❌ |

> [!question] 自测
> 1. Fresh Fixture 靠什么机制保证？→ **每个测试方法执行时都创建新的 Fixture 实例**，并在其前后自动跑 `SetUp`/`TearDown`。
> 2. Shared Fixture 与 Fresh Fixture 在 Setup 执行次数上的差别？→ **Shared：只在第一个测试方法前执行一次**；Fresh：每个方法前都执行。
> 3. 为什么 Implicit Setup 优于 In-line/Delegated？→ **无需自己调用**，框架在创建 Fresh Fixture 后自动回调，**杜绝忘记调用导致的脏状态**。

---

## 第六部分 Test Double

### 6. Test Double（测试替身）

> [!abstract] 本部分主线
> 五个替身按**"参与程度"递增**排列：**Dummy（占位）→ Stub（喂输入）→ Spy（窃输出）→ Mock（窃输出+自验证）→ Fake（真实现，简化版）**。
> 理解它们的关键不是名字，而是三个要素：**① 是否处理间接输入（indirect inputs）② 是否处理间接输出（indirect outputs）③ 是否做验证**。

> [!note] 区分三要素（复习时按这个框架走）
> - **indirect inputs**：SUT 从**外部依赖**那里**取回来的值**（如 DAO 查询返回的记录）。
> - **indirect outputs**：SUT **写给外部依赖**的东西（如调用 `sendMail()` 的实参）。
> - **验证在谁身上**：测试案例验证 = Spy；替身自己验证 = Mock。

#### 6.1 五类替身总览

| 替身 | 间接输入 | 间接输出 | 是否验证 | 与测试案例交互 |
|---|---|---|---|---|
| **Dummy Object** | ❌ | ❌ | ❌ | **不产出任何作用**，仅为调用而必须传入 |
| **Test Stub** | ✅ **提供** | ❌ | ❌ | **不返回内容给测试案例**，也**不对 SUT 内部输入做验证** |
| **Test Spy** | ❌ | ✅ **捕获并回传** | ❌（**不负责验证正确性**） | **把情报发给测试案例，由案例验证** |
| **Mock Object** | ✅ | ✅ | ✅ **替身自己验证** | **总部（测试案例）信任 Mock 的验证结果** |
| **Fake Object** | ❌（不关注） | ❌（不关注） | ❌ | **仅替代真实对象，功能与真实对象几乎一致** |

#### 6.2 Dummy Object

- 定义：**测试中必须传入、但实际上并不会产出任何作用**的对象——**仅仅是为了能够调用被测对象而必须传入的一个东西**。
- 原文状态：**使用 Dummy Object 的示例代码缺失**。

#### 6.3 Test Stub（测试桩）

- 定义：用来**接受 SUT 内部的间接输入（indirect inputs），并返回特定的值给 SUT**。
- 形象理解：**"在 SUT 内部打的一个桩"**，可以按我们的要求返回特定内容给 SUT。
- 边界（两条否定）：
  1. **Test Stub 的交互完全在 SUT 内部**，因此它**不会返回内容给测试案例**；
  2. 它也**不会对 SUT 内部的输入进行验证**。

> [!warning] 易错点：Stub ≠ Mock 的分水岭
> Stub **只管喂值、绝不断言**；一旦替身开始断言"我被这样调用了"，它就变成了 **Mock**。

#### 6.4 Test Spy

- 定义：像一个**间谍**，安插在 SUT 内部，**专门负责将 SUT 内部的间接输出（indirect outputs）传到外部**。
- 特点：**把内部间接输出返回给测试案例，由测试案例进行验证**；
- 边界：**Test Spy 只负责获取内部情报并把情报发出去，不负责验证情报的正确性**。

#### 6.5 Mock Object

- 定义：和 Test Spy 类似，**也安插在 SUT 内部获取间接输出（indirect outputs）**；**不同的是 Mock 还负责对情报进行验证**，**总部（外部测试案例）信任 Mock Object 的验证结果**。
- 风格：Mock 框架通常使用**基于行为（Behavior）的描述性调用方法**——**在调用 SUT 前**，只需描述 Mock 对象**预期会接收什么参数、执行什么操作、返回什么内容**。
- 收益：**这样的案例更具有可读性**。
- 原文状态：**使用 Mock 的测试案例示例代码缺失**。

> [!info] Mock vs Spy 一句话
> **Spy：抓回来，我（测试）来验。Mock：抓回来，它自己验，我只信它。**
> 这正是 **State Verification 与 Behavior Verification** 在替身层面的对应：**Mock/Spy 支撑的是 Behavior Verification**。

#### 6.6 Fake Object

- 定义：**并不关注 SUT 内部的间接输入或间接输出，仅仅是用来替代一个实际的对象，并且拥有几乎和实际对象一样的功能，保证 SUT 能够正常工作**。

> [!warning] 最易混淆：Fake vs Stub
> **二者都和外部没有交互，对内部输入输出也不进行验证**——这是混淆的根源。
> 真正的区别：**Stub 只提供预设的固定返回值（无真实逻辑）；Fake 有简化但真实的业务逻辑**（如内存版数据访问层）。

**需要使用 Fake Object 的四种典型情形（必背）**：

| # | 情形 | 说明 |
|---|---|---|
| ① | **实际对象还未实现出来** | 先用一个简单的 Fake Object 代替它 |
| ② | **实际对象执行需要太长时间** | 提速（对应 Slow Tests 的另一条解法） |
| ③ | **实际对象在实际环境下可能不稳定** | 例：**网络发送数据包，不能保证每次都能成功发送** |
| ④ | **实际对象在实际系统环境下不可用或很难变得可用** | 例：依赖**实际数据库**的数据库访问层对象，**必须安装数据库并进行大量配置**才能生效 |

**原文给出的经典例子（记忆锚点）**：

> 把**依赖实际数据库的数据库访问层对象** → 替换成**基于内存、使用 Hash Table 管理数据**的数据访问层对象；
> 它具有**和实际数据库访问层一样的接口实现**。

> [!question] 自测
> Q：一个"内存版 DAO，用 HashMap 存数据，支持增删改查"是 Stub 还是 Fake？
> A：**Fake**——它有真实（简化）逻辑、与真实对象同接口，而 Stub 只会按预设返回固定值。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Test Smell 分哪三类？三者的因果关系是什么？
> 2. Project Smells 的 5 个判据分别是什么？
> 3. Fragile Tests 的四类 Sensitivity 是哪四个？**哪一类是"正当的失败"**？
> 4. Erratic Tests 有哪三种形态？Interacting Tests 的根源是什么？
> 5. 原文在 Shared Fixture 上存在什么矛盾？实践中怎么化解？
> 6. Code Smells 有哪五种？"Test Logic in Production"的危害是什么？
> 7. 自动化测试六大目标是什么？"自动化测试的主要目的"是发现 Bug 还是预防 Bug？
> 8. 什么是 Missing Unit Test？customer tests 失败而 unit tests 全绿说明什么？
> 9. Do No Harm 原则与 Repeatable Test 的自我清理分别落在哪一层？
> 10. Test First 的三条理由是什么？作者承认落地困难的原因是什么？
> 11. "Test a bit, code a bit, test a bit more" 之外，作者推荐的更好办法是什么？
> 12. Outside-In 相比 Inside-Out 的两大收益是什么？
> 13. State Verification 与 Behavior Verification 的区别？作者主要用哪种？
> 14. 13 条原则中，哪一条要求"测试维护成本不得超过产品代码实现成本"？
> 15. 原则 5（Don't Modify the SUT）的依赖链举例中，**谁不能被替换**？
> 16. 为什么测试要 Verify One Condition per Test，而手工测试却可以组合复杂条件？
> 17. 测试四阶段是什么？Fresh Fixture 的定义？
> 18. Setup 的三种实现方式？推荐哪种？为什么？
> 19. Google Test 的 SetUp 与 TearDownTestCases 分别是什么级别？
> 20. Shared Fixture 的 Setup 执行几次？
> 21. 简化测试代码的 7 个手法分别是什么？
> 22. Custom Assertion 与 Verification Methods 的唯一区别是什么？
> 23. 为什么测试里不能写 if/loop？
> 24. Working Backward 是什么技巧？
> 25. 五类 Test Double 按"间接输入 / 间接输出 / 是否验证"三个维度如何区分？
> 26. Stub 与 Fake 的最本质区别是什么？
> 27. 需要用 Fake Object 的四种情形是什么？原文的经典例子是什么？

## 相关笔记

- **Test Smell**
- **Test Double**
- **Mock**
- [[单元测试]]
- [[TDD]]
- **BDD**
- [[依赖注入]]
- **重构**
- [[持续集成]]
- **代码覆盖率**
