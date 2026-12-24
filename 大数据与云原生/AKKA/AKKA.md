---
title: AKKA（Actor模型与企业级消息模式 · Akka实战 双来源合集）
source: "corpus/f55bbbf7ac22e70b.txt; corpus/76040b48da9b8a7a.txt; corpus/321c2ad3a3318e92.txt; corpus/7f057afb9cfea19b.txt; corpus/fda66de869aa9e6d.txt; corpus/f66cd2c1306c410d.txt; corpus/6aab219fe3b76663.txt"
author: ""
tags:
  - 大数据与云原生/Akka
  - 并发编程/Actor模型
  - 分布式/集群与远程
  - Scala/响应式
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 62858
---

# AKKA（Actor模型与企业级消息模式 · Akka实战 双来源合集）

> [!abstract] 全局主线
> 本笔记由**两本不同来源**的 Akka 资料合并而成，**刻意分开编排，不混为一谈**：
> - **来源 A ——《Actor模型和企业级软件》（企业级消息模式向）**：先讲 *为什么企业软件难* → *Actor 模型本身* → *Akka 如何实现 Actor 模型*（Scala 速成、ActorSystem、监督、远程、集群）→ *如何用 Actor 传递消息* → *消息通道的 9 种类型*。视角是**架构与消息模式（EIP）**。
> - **来源 B ——《Akka 实战》（框架 API 向）**：引言 → Actor 系统/监管/引用路径/JMM 概述 → Actors 的**创建、API、生命周期、定位、收发消息、停止**。视角是**具体 API 与线程/内存语义**。
>
> 一句话串起来：**Actor模型 用"邮箱 + 单线程处理 + 无共享状态"消灭锁；Akka 用 **ActorSystem** 树形监管 + 位置透明，把这个模型一路扩展到远程与集群；消息模式（管道过滤器、路由器、发布订阅）则是其上的建筑学。**

> [!warning] 阅读前必读：两份来源的术语冲突
> - 来源 A 把 `ActorRef` 常译作"**Actor 引用/ActorRef 引用**"，把邮箱叫"**消息缓存**"；来源 B 统一叫"**邮箱**"。本笔记按来源分别保留。
> - 来源 A 中的"**监督**"（supervision）在来源 B 中译作"**监管**"，二者是同一件事：`supervisorStrategy` / `SupervisorStrategy`。本笔记按来源分别保留，但会交叉标注。
> - 来源 A 示例基于 **Akka 2.4**（`build.sbt` 中 `"com.typesafe.akka" %% "akka-cluster" % "2.4"`），来源 B 示例混杂 Scala 与 Java（`UntypedActor` 属 Akka 2.x 早期 API）。**版本差异不要互相套用。**

---

## 目录概览

### 第一部分 · 来源 A：Actor 模型和企业级软件
| 章节 | 标题 | 语料字符 |
|---|---|---|
| 第1章 | Actor模型和企业级软件概述 | 3029 |
| 第2章 | Akka框架实现Actor模型（2.1–2.9.6） | 26781 |
| 第4章 | 通过Actor对象传递消息（4.1–4.4） | 3498 |
| 第5章 | 消息通道（5.1–5.4） | 1518 |

### 第二部分 · 来源 B：Akka 实战
| 章节 | 标题 | 语料字符 |
|---|---|---|
| 第1章 | 引言 | 742 |
| 第2章 | 概述 | 13122 |
| 第3章 | Actors（3.1–3.15） | 14168 |

> [!info] 语料说明
> 7 份语料均为**纯文本抽取**，不含 `<<<PAGE n>>>` 页码标记，因此本笔记**无法标注页码**，仅保留原书章节/小节编号。原书第 3 章（来源 A）、第 6 章及以后（来源 A）、第 4 章及以后（来源 B）**均不在本次语料内**，见文末「未纳入源文件」。

---

## 第一部分 来源 A：Actor模型和企业级软件

> [!tip] 本部分定位
> 回答三个问题：①企业软件为什么难；②**Actor模型** 凭什么解决它；③Akka 如何把模型落地到 Scala，并一路扩到远程与集群。

### 第1章 Actor模型和企业级软件概述

> [!abstract] 本章主线
> 企业软件的复杂度来自**分层堆栈 + 阻塞 I/O + 共享可变状态**；Actor 模型用「**异步消息 + 无共享 + 状态机**」三个武器拆解它，代价是**接受不确定性**。

#### 1.1 为什么企业级软件难以开发

**企业软件的四段堆栈**（原文横向示意，重排如下）：

| 层 | 承担的职责 | 适配器 |
|---|---|---|
| 表现层 | 安全 + 用户界面 + 表现 | **输入适配器** |
| 应用层 | 安全 + 事务 + 任务协调 + 用例控制器 | 应用程序服务 |
| 领域层 | 实体 + 业务逻辑 + 领域事件 | 领域模型 |
| 基础设施层 | 仓库 + 文档 + 缓存 + 消息 | **输出适配器** |

调用链：`输入适配器 → 应用程序服务 → 领域模型 → 输出适配器`。

> [!note] 核心考点
> 难点不在"写业务"，而在**跨层的横切关注点**（安全、事务、协调、缓存、消息）被塞进了同一条同步调用链里 → 任何一层的**阻塞**都会把线程钉死在整条链上。这正是 Actor 模型用异步消息替换同步方法调用的动机。

#### 1.2 Actor模型

**Actor 的定义**：一种**计算实体**，对收到的消息作出回应，并且可以做下列三件事：

1. 向其他 Actor 对象发送**一定数量**的消息
2. 创建**一定数量**的新 Actor 对象
3. 设定对**下一条消息**作出的回应方式

> [!warning] 易错点
> 这三件事**没有先后次序**，而且**可以并行执行**。别把它读成"接收 → 处理 → 发送"的固定流程。

**纯 Actor 系统 vs 一般 Actor 系统**

| 形态 | 说明 |
|---|---|
| 纯粹 Actor 系统 | **所有事物都是 Actor**，包括基本数据类型 |
| 一般 Actor 系统 | 把 Actor 用作**特殊类型的系统组件**；Actor 对象"比整型对象稍大一点"，并且遵守 **SRP（单一职责原则）** |

**订单系统示例**（原文字符画重排）：

```
客户 --1--> 订单处理器 --2--> 订单
                       --3--> 账号
                       --4--> 库存订单 --5--> 库存条目
                       --5--> 发货人
```

**Actor 系统和 Actor 对象的 6 个基本特点**：

| # | 特点 | 要点 |
|---|---|---|
| ① | **异步消息传递** | A1 要给 A2 发消息，必须**知道 A2 的地址**；A2 用**独立线程**接收处理；两者之间有**邮箱作为间接层**。这种传输模式叫**直接传输方式**——它提供的抽象让消息看起来像"直接从一个 Actor 传到另一个" |
| ② | **状态机** | 支持**有限状态机**：转为某个预设状态后，就改变对未来消息的处理模式（变成另一种消息处理器） |
| ③ | **无共享** | 一个 Actor **不与其他 Actor 或组件共享可变状态** |
| ④ | **无锁并发** | 因为无共享 + **同一时刻仅接收一条消息**，处理前**不需要加锁**；不阻塞线程 → 吃满多核，提高吞吐量 |
| ⑤ | **并行性** | 并发 = 多个计算**同时出现**；并行 = 以并发方式**完成单个目标**（把复杂处理拆成小任务并发执行）。**高层 Actor 把多任务分派给下级 Actor，或任务含复杂处理层级时**，就适合并行 |
| ⑥ | **Actor 对象的系统性** | （原文到此中断，未展开） |

> [!warning] 原文缺失
> 语料中第 ⑥ 条「Actor对象的系统性」**只有标题，没有内容**，此处如实标注为原文缺失，不做补充推测。

**Akka 框架具有的扩展特点**（4 项）：

| # | 特点 | 说明 |
|---|---|---|
| ① | **位置透明性** | 用**抽象引用**代表 Actor 地址；是本地还是远程，由 Actor 系统负责传送，业务代码不感知 |
| ② | **监督（supervision）** | 父子依赖：父监督子。合法响应 = **继续运行 / 重启 / 停止**；监督者还可通过**自身失效**使失效**升级**。适合"把多任务分派给多个下级 Actor 形成任务处理层级"的并行场景 |
| ③ | **Future / Promise** | 提供接收**异步操作结果**的手段；它们是**特殊的 Actor** |
| ④ | （见下） | — |

**Actor 类似原子**：收到消息后处理，且**同一时刻仅能处理一条消息**。因为不共享状态，**不必锁定资源**，吞吐量非常高。

**阿姆达尔定律（Amdahl's Law）推导**（原文数值必须记）：

- 单核运行某程序需 **20 小时**，其中 **1 小时无法并行**，另外 **19 小时可以并行**。
- 结论：**无论加多少处理器，最短时间也无法降到 1 小时以下 → 性能提升上限 20 倍**。

$$\text{Speedup} = \frac{1}{(1-p) + \frac{p}{n}}$$

其中 $p$ 为可并行比例（本例 $=19/20$），$n$ 为处理器数；$n \to \infty$ 时 $\text{Speedup} \to \frac{1}{1-p} = 20$。

> [!note] 那"无法并行的 1 小时"是什么？
> 原文给出答案：很可能**只是各种 I/O 阻塞操作**。若用**异步方式**处理这部分，就能继续压榨性能——**但会显著增加系统复杂度**。
> **核心权衡：并行程度 ↑ ⇒ 性能 ↑，但复杂度 ↑。必须在性能与复杂度之间权衡。**

**状态切换如何保持"不可阻塞的回应性"**（本章最绕的一段，务必背下这条链路）：

```mermaid
flowchart TD
    A[Actor 收到异步消息] --> B[初始化一个'最终回应协定']
    B --> C{是否被阻塞?}
    C -->|否| D[继续处理后续消息<br/>直到收到真正的回应]
    C -->|是: 必须等回应才能继续| E[进入'暂停状态'<br/>新消息存入内部缓冲区]
    E --> F{收到预期回应?}
    F -->|是| G[像往常一样处理所有缓存的消息]
    F -->|否: 久等且缓存无限增长| H[对超出缓存容量的发送者<br/>返回'无法处理,稍后再试']
```

> [!warning] 易错点：为什么 Actor 是"有限"状态机
> 原文的逻辑链：Actor 收到一条消息后可切换到新状态 → 但**彻底完成切换前**，新状态由中间计算决定 → 期间必须保持不可阻塞 → 用**请求-响应模式** + **缓存**兜底 → 但**缓存操作的数量是有限的**（可以把先前收到的操作存到栈里再取出，也可以直接用另一种操作替换当前操作）→ **缓存容量有限 ⇒ 状态数有限 ⇒ 有限状态机。**

#### 1.3 管理不确定性系统

| 概念 | 要点 |
|---|---|
| **不确定性系统** | 使用**相同的输入多次执行程序**，会**输出不同的结果** |
| 不确定 = 不可靠？ | **不是**。事件驱动的响应式应用程序**天生就是不确定**的 |
| 应对方式 | 不确定性**要求你思考完整的业务处理过程** |

> [!note] 核心考点（反直觉）
> **单个 Actor 是原子的、确定的单元**；但**整个 Actor 系统在任意时间点是不确定的**——因为以并行方式执行的业务系统在任何时间点都不确定。
> 这是**事件驱动（消息驱动）架构的固有特性**，不是 bug。设计系统时要接受它，而不是试图"修掉"它。

#### 1.4 对象的性能模型

**Actor 对象只能通过发送消息交互**，因此"拿到引用"的方式决定了性能。四种获得引用的方式（必背）：

| 方式 | 说明 |
|---|---|
| ① **初始情况** | Actor A 可能**一开始就已经拥有** Actor B 的引用 |
| ② **父子关系** | A 创建 B 后，A 就拥有 B 的**唯一引用** |
| ③ **赠予** | A 创建 B 后，可以把 B 的引用**赠予**其他 Actor |
| ④ **介绍** | A 同时拥有 B 和 C 的引用 → A 可以**发消息让 B 获得 C 的引用**，B 保留并可在将来使用 |

> [!tip] 记忆锚点
> 这四种方式与**对象能力（capability）安全模型**同构：引用即权限，能发消息才谈得上交互。后文 5.1 的"**只有在远程 Actor 创建完毕后才能把 RemoteActorRef 赠予他人**"正是这条规则的直接推论。

### 第2章 Akka框架实现Actor模型（来源 A）

> [!abstract] 本章主线
> 一条清晰的落地路径：**先补 Scala 语法**（2.1）→ **为什么用 Akka**（2.2）→ **ActorSystem 是根**（2.3）→ **怎么写一个 Actor**（2.4）→ **崩了怎么办：监督**（2.5）→ **跨 JVM：远程处理/创建/查询**（2.6–2.8）→ **跨机器：集群**（2.9）。

> [!tip] 复习建议
> 本章是全笔记**信息密度最高**的一章（26k+ 字符）。优先掌握：2.3 的守护者层次、2.4 的 `become/unbecome` 行为栈、2.5 的 `OneForOneStrategy` vs `AllForOneStrategy`、2.9 的集群四件套（单例/分片/客户端/路由器）。

#### 2.1 Scala概要教程

> [!note] 为什么 Akka 书要先讲 Scala
> **Scala 语言本身不支持 Actor**，但它自带一个基于 Actor 的工具——**Akka 框架**。Akka **取代了 Scala 早期的默认 Actor 库**。所以要用 Akka 写程序，先得能读 Scala。

##### 2.1.1 文件、包与导入

| 项 | 规则 |
|---|---|
| 扩展名 | `.scala` |
| 包声明 | 所有类和对象**必须放在包中**，包在源文件开头声明：`package xx.xx` |
| 语句结束 | **不需要 `;`** |
| 导入 | `import akka.actor.Actor`；`import akka.actor._` 等价于 Java 的 `import akka.actor.*` |

##### 2.1.2 类与实例

```scala
class ItemChecker {
}
abstract class ItemContainer {
}
class ShoppingCart extends ItemContainer {
}
val shoppingCart = new ShoppingCart()
```

- 实例引用可存进 `val` 或 `var`。**`val` 一旦赋值引用就无法再赋值**（`shoppingCart = differentCart // wrong`）；`var` 可以。
- **类型推断**：`val shoppingCart: ShoppingCart = new ShoppingCart` —— 显式声明与推断**作用相同**，属最佳实践。

##### 2.1.3 构造器参数（`val` / `var` / 裸参数）

```scala
class ShoppingCart(val maximumItems: Int) extends ItemContainer {
}
val shoppingCart = new ShoppingCart(50)
```

| 声明方式 | 是否生成字段 | 可读性 | 可写性 |
|---|---|---|---|
| `class C(val x: Int)` | 是 | **外部可读**（`shoppingCart.maximumItems`） | 否（val 不可再赋值） |
| `class C(var x: Int)` | 是 | 外部可读 | **内部外部都可修改**（一般用 val，别滥用 var） |
| `class C(x: Int)` | **否**——不生成字段，**也不生成任何访问器** | 只能在构造期间临时使用 | 否 |

```scala
class ShoppingCart(catalogSource: CatalogSource, val maximumItems: Int) extends ItemContainer {
  val catalog: Catalog = catalogSource.catalog(catalogSource.name) getOrElse DefaultCatalog()
}
```

> [!note] `Option` + `getOrElse`
> `catalogSource.catalog(...)` 返回 **`Option`**：值不是 `Some` 就是 `None`。`Option` 是**值封装器，用于避免返回空值**。
> `getOrElse`：值为 `Some` 时返回其中的值；否则返回 `DefaultCatalog()`。**这是 Scala 替代 null 的标准写法。**

- **无点号调用**：某些情况无需点号和括号即可调用方法，例如 `catalogSource.name`（调用 `name()` 方法）。

##### 2.1.4 伴生对象（companion object）

```scala
// 使用 object 声明
object DefaultCatalog {
  def apply = new DefaultCatalog(catalogConfig)
  def name = catalogConfig.name
}
val catalog: Catalog = DefaultCatalog()      // 触发 apply
val catalogName = DefaultCatalog.name        // 调用伴生对象的方法
```

| 要点 | 说明 |
|---|---|
| 少了 `new` 会怎样 | `DefaultCatalog()` **不是**直接引用构造器，而是调用**伴生对象**的 `apply` |
| 单例 | 伴生对象**永远是单例**，程序中仅存在一个该类型对象 |
| 工厂作用 | `apply` 仅返回 `DefaultCatalog` **类**的一个新实例 |
| 为什么需要它 | **Scala 不支持静态方法** → 伴生对象提供伴生类所需的**工厂方法和使用方法** |

##### 2.1.5 方法定义

```scala
object DefaultCatalog {
  def apply: Catalog = {
    new DefaultCatalog(catalogConfig)
  }
  def name = catalogConfig.name
}
```

四个"为什么"（Scala 语法灵魂）：

| 疑问 | 答案 |
|---|---|
| 为什么 `def` 后跟 `=` | Scala 可以把一个**代码块赋予某个已命名的引用**；`=` 左侧是引用名，通过 `=` 执行赋值 |
| 花括号呢 | 若代码块**仅是单个表达式**，不必用花括号 |
| 返回类型在哪 | 在引用后加 `: Type`；**明确的返回类型是最佳实践** |
| `return` 呢 | **Scala 自动把方法最后一个表达式的结果作为返回值** |

##### 2.1.6 完整类定义与 `Vector`

```scala
class ShoppingCart(catalogSource: CatalogSource, val maximumItems: Int) extends ItemContainer {
  import scala.collection.immutable.Vector
  val catalog: Catalog = catalogSource.catalog(catalogSource.name) getOrElse DefaultCatalog()

  private var itemsContainer = Vector.empty[Item]
  ..
  def add(item: Item): Unit = {
    itemsCotainer = itemContainer :+ item
  }
}
```

| 要点 | 说明 |
|---|---|
| 类主体即构造器体 | 类主体中**所有表达式都在对象构建过程中执行**，`itemsContainer` 被初始化为**空的 `Vector`** |
| `private` | 可变状态必须 `private`，**不能被外部访问** |
| **`Vector` 每次都新建？** | **`Vector` 是不可变集合**，`:+` 产生新 `Vector` 再赋回引用。**Scala 已做优化**：新元素会被添加到已存在的数据结构中，只改变当前 `Vector` 对象而不改变原 `Vector` 的引用 → 但引用仍要重新赋值 |
| `Unit` | 类似 `void`；**返回 `Unit` 的方法不能在表达式链条中被调用** |
| `import` 的位置 | **不一定要在文件顶部**，可放在任何花括号封装的代码中（类主体、方法定义内） |

##### 2.1.7 符号方法名（`!`）

```scala
def !(message: Any): Unit = {
}
// 实际上，下面就是一种发送 AKKA 消息的方式
actor ! someMessage()
```

> [!note] 记忆锚点
> `actor ! someMessage()` 中：**`actor` 是接收者，`SomeMessage` 是参数**。Akka 的 `!` 就是这么来的——它只是个普通的符号方法，不是语言魔法。

##### 2.1.8 特征（trait）

- trait **类似接口**，为使用它的类定义协议，且**至少有一部分拥有默认实现代码**（类似抽象类）。
- **多重 trait** 可由单个类实现/扩展 → 称为**混入（mixin）**。

```scala
class ShoppingCart(catalogSource: CatalogSource, val maximumItems: Int)
  extends ItemBrowser with ItemContainer {
  val catalog: Catalog = catalogSource.catalog(catalogSource.name) getOrElse DefaultCatalog()
}

trait ItemBrowser {
  val catalogSource: CatalogSource // 抽象值
}
trait ItemContainer {
  val maximumItems: Int // 抽象值
}
```

> [!warning] 易错点
> **第一个 trait 用 `extends` 混入，其余所有 trait 用 `with` 混入。** trait 中声明的**抽象值**由 `ShoppingCart` 的构造器参数初始化。

##### 2.1.9 样本类（case class）

```scala
case class ProcessOrder(orderId: String)
val message = ProcessOrder("123")   // 不需要 new
```

| 要点 | 说明 |
|---|---|
| 无需 `new` | 创建实例时**不需要关键字 new** |
| 参数自动 `val` | `orderId` 被**自动声明为 val** |
| 自动生成方法 | Scala 自动产出 `equals()`、`hashCode()` 等，且可访问参数 |
| **最佳用途** | **创建不可变值对象的最简单方式 → 完美契合"Actor 之间传递的不可变消息"** |
| 可加行为 | 可以在 case class 内部定义方法，例如 `def timeOut(): Duration` |

##### 2.1.10 模式匹配

```scala
// 集合上的模式匹配：不必对集合迭代
Vector(1,2,3) map {
  case 1 => println("1")
  case 2 => println("2")
  case 3 => println("3")
}

// 单个对象也可匹配，_ 是默认匹配
10 match {
  case 1 => println("1")
  case 2 => println("1")
  case _ => println("1")
}
```

**Actor 接收消息时的典型用法**：

```scala
case class ConfigureProcessor (...)
case class ProcessOrder(orderId: String)
val message = ProcessOrder("1")
message match {
  case config: ConfigureProcessor => configureProcessor(init)
  case processOrder: ProcessOrder => val order = orderFor(processOrder.orderId)
}
```

> [!note] 核心考点
> **`case class` + 模式匹配** 是 Akka `receive` 的标准组合：消息用 case class 保证不可变 + 可匹配，`receive` 用 `case` 分支分派。**这就是 Akka 消息分派的语法基础。**

#### 2.2 使用AKKA框架编写程序

- Akka **专门用于处理**普通多线程、分布式计算和容错编程方式**无法处理的问题**，其手段就是 **Actor模型**。
- 它使并发问题变得简单（**但也仍需处理锁定等情况**——原文并未宣称 Akka 完全消灭锁）。

> [!warning] 不要过度解读
> 原文说的是"它使并发问题变得简单，它也需要处理锁定等情况"。**Akka 不等于"永远不用管并发"**；只有在**严格无共享 + 只走消息**的前提下才无需加锁。

#### 2.3 Actor系统

##### 2.3.1 创建 ActorSystem

```scala
import akka.actor._
...
val system = ActorSystem("ReactiveEnterprise")
```

| 要点 | 说明 |
|---|---|
| 每个 Akka 应用都必须创建 | 名为 **`ActorSystem`** 的类，代表 Actor 系统 |
| 包含什么 | Actor 对象的**层次结构**；**系统中所有 Actor 共用同一套配置** |
| 配置内容 | 消息缓存类型、访问远程 Actor 的方式、**调度器（dispatcher）**声明、其他系统与 Actor 属性 |
| 多实例 | 可以创建多个 `ActorSystem`，**但一般只需要一个**。多系统协作 → 用 Akka **远程功能**；用**集群功能** → 可把一个 `ActorSystem` 扩展到多个 JVM |
| 配置位置 | **`application.conf`** |

```hocon
akka {
  loggers = ["akka.event.Loggin$DefaultLogger"]
  ...
}
```

> [!warning] 原文疑似笔误
> 语料中写的是 `akka.event.Loggin$DefaultLogger`（`Loggin` 少一个 `g`，且 `$` 分隔）。Akka 实际类名为 **`akka.event.Logging$DefaultLogger`**。**此处按原文保留并标注，不要照抄到生产配置。**

##### 2.3.2 守护者层次结构

创建 ActorSystem 时会**自动创建几个 Actor**，它们是系统中所有其他 Actor 的**最高监督者**：

```
                  /
            root 守护对象
                  ↓
    ↓--------------------------↓
 /user                       /system
 守护对象                     守护对象
    ↓
 ↓---------------------------------↓
processManagers             domainmodel
```

| 守护者 | 作用 |
|---|---|
| **root 守护对象** | 顶层 |
| **`/user` 守护对象** | **应用程序创建的 Actor 都位于它下方** |
| **`/system` 守护对象** | 系统级 Actor |

##### 2.3.3 监督机制（概览，详见 2.5）

- **任何创建子 Actor 的 Actor 都会变成其子 Actor 的监督者**。
- 子 Actor 崩溃或抛异常时，父 Actor 必须在四者中做选择：**继续运行 / 重启 / 停止 / 使失效升级**。
- 前三种是**父对象执行的恢复操作**；**升级**则把控制权转交给父对象的父对象。

##### 2.3.4 在 user 守护对象下创建 Actor

```scala
import akka.actor._
..
val system = ActorSystem("ReactiveEnterprise")
..
// 创建Actor对象并获取该对象的ActorRef引用
val processsManagerRef: ActorRef = system.actorOf(Props[ProcesssManagers], "processManagers")
// 使用ActorRef引用向Actor对象发送消息
processsManagerRef ! BrokerForLoan(banks)
```

**`!` vs `tell`**：

```scala
processsManagerRef.tell(BrokerForLoan(banks), self)
```

| 对比 | `!` | `tell()` |
|---|---|---|
| 参数 | 只传消息实例 | **必须传两个参数**：消息实例 + 发送者的 `ActorRef` |
| 发送者引用 | 成为**隐式参数**，Scala 编译器在上下文中自动寻找隐式 `ActorRef` 并填入 | 显式传 `self` |

**关键点**：

| # | 要点 |
|---|---|
| ① | `actorOf()` 创建名为 `processManagers`、类型为 `ProcesssManagers` 的 Actor。**返回的是 `ActorRef` 而不是 Actor 实例** |
| ② | 这个**隔离机制**在真正的 Actor 和其客户端之间创建**间接层**：客户端用引用发消息时，`ActorRef` 的作用**仅是把消息入队到 Actor 的消息缓存** |
| ③ | `processManagers` 的父对象是 **`user` 守护对象**——一个**自动防故障组件**，防止直接子对象崩溃时整个系统灾难性故障 |
| ④ | **别在 `user` 下塞无数子 Actor**，会让系统停滞。应**划分等级**：让 `processManagers` 成为 Actor 系统中**顶级的 Actor 和最高级的监督者**，它本身**不做**处理过程管理器，只负责**创建和监督**各类型处理过程管理器 |

> [!note] 设计原则
> **为粗粒度处理过程、任务或领域实体单独创建监督者。** 监督树越深，`user` 守护者直面失效的面就越窄，系统越稳。

##### 2.3.5 找到某个 Actor 对象的引用

```scala
val system = ActorSystem("ReactiveEnterprise")
// 返回一个ActorSelection对象
val selection = system.actorSelection("/user/processManagers")
selection ! BrokerForLoan(banks)
```

| 对比 | `ActorRef` | `ActorSelection` |
|---|---|---|
| 获得方式 | `actorOf` 创建 / 随消息传递 | `actorSelection(路径)` |
| 速度 | **快** | **慢，且占用资源多** |
| 广播 | 单个 | **支持通配符**，可向任意个 Actor 广播 |

```scala
// 找到user守护对象下的直接子对象
val selection = system.actorSelection("/user/*")
selection ! FlushAll()
```

##### 2.3.6 ActorSystem 的其他方法

| 方法 | 作用 |
|---|---|
| `awaitTermination(...)` | 调用 `shutdown()` 后，**等待系统彻底结束运行** |
| `isTerminated()` | 执行 `shutdown()` 后若**彻底停止运行**返回 `true` |
| `log` | 获得系统的 **`LoggingAdapter`** 对象 |
| `name` | 获得系统名称 |
| `scheduler` | 获得用于**创建计时器事件**的调度器 |
| `shutdown()` | 停止 `user` 守护对象 → 停止其所有子对象 → 停止 `system` 守护对象和所有系统级 Actor → **停止整个系统** |
| `stop(actor: ActorRef)` | **异步**停止 `ActorRef` 指向的 Actor，并向 `user` 守护对象发消息；虽是异步，**但内部会为回复消息执行阻塞操作** |

> [!warning] 易错点
> `stop()` 名为异步，**内部却有阻塞等待回复**——这是 Akka 2.x 早期实现的坑，不要在热路径里高频调用。

#### 2.4 实现Actor对象

##### 2.4.1 最小 Actor 与生命周期四钩子

```scala
import akka.actor._
class ShoppingCart extends Actor {
  def receive = {
    case _ =>
  }
}
```

- Akka 中所有 Actor **必须扩展 `akka.actor.Actor` 特征**，且**至少要支持 `receive` 代码块**。
- 上例：接收消息并**立刻回复**。

**四个生命周期方法**（定义在 `Actor` 基类中，Akka 在启动/停止/重启时**自动调用**）：

| 钩子 | 调用时机 | 默认实现 | 是否建议重写 |
|---|---|---|---|
| `preStart()` | Actor 被创建后、启动时（Actor 是**异步创建**的，完全创建成功后才启动） | 空 | **需要重写以便执行初始化** |
| `postStop()` | 停止运行时（`ActorSystem.stop` 是**异步**停止） | 清理 `preRestart()` 没处理的无子对象资源 | **大多数情况应重写，做清理** |
| `preRestart()` | 失效的子 Actor **被重启前** | 处理停止前使用的资源，**处置所有子对象**；执行完后**自动调用 `postStop()`** | **通常不必重写**，重写要小心 |
| `postRestart()` | 重启后，用于重新初始化 | **默认调用 `preStart()`** | **通常不必重写**，重写要小心 |

##### 2.4.2 ActorContext 与子 Actor 创建

- 每个 Actor 都有一个 **`ActorContext`** 对象，通过 `context()` 方法获得。它让所有者以**安全的、非破坏的方式**使用基础代码。

```scala
import akka.actor._
class TaskManager extends Actor {
  ..
  def nextTaskName(): String = {
    "task-"+...
  }
}
def receive = {
  case RunTask(definition) =>
    val task = context.actorOf(Props[Task], nextTaskName)
      task ! Run(definition)
  case TaskCompleted =>
}
```

**路径命名示例**（必背）：

```
父对象:            "/user/taskManagers/taskManager1"
三个子任务对象:     "/user/taskManagers/taskManager1/task1"
                   "/user/taskManagers/taskManager1/task2"
                   "/user/taskManagers/taskManager1/task3"
```

> [!note] `ActorSystem.actorOf` vs `ActorContext.actorOf`
> 前者在**系统根（`/user` 下）**创建顶级 Actor；后者在**当前 Actor 之下**创建子 Actor，并且**当前 Actor 自动成为其监督者**。

##### 2.4.3 动态切换行为（`become` / `unbecome`）

> [!note] 核心考点
> **Actor 模型与对象模型区分开的关键**：Actor 能**动态更改自身行为**，即实现**状态模式**。

```scala
import akka.actor._
class TaskManager extends Actor {
  var statusWatcher: ActorRef = None
  ...
  override def preStart(): Unit {
    context.become(houseKeeper)
  }
  def houseKeeper: Receive = {
    case StartTaskManagement(externalStatusWatcher) =>
      statusWatcher = Some(externalStatusWatcher)
      context.become(taskDistributor)
    case StartTaskManagementWithoutStatus =>
      context.become(taskDistributor)
  }
  def taskDistributor: Receive = {
    case RunTask(definition) =>
      val task = context.actorOf(Props[Task], nextTaskName)
        task ! Run(definition)
    case TaskCompleted =>
      ...
  }
}
```

| 行为 | 可接收的消息 |
|---|---|
| **`houseKeeper`（管家行为）** | 仅 `StartTaskManagement`、`StartTaskManagementWithoutStatus` |
| **`taskDistributor`（任务分配者行为）** | `RunTask`、`TaskCompleted` |

- `preStart()`（对象启动前）切到 `houseKeeper`；处理完上述两类消息之一后切到 `taskDistributor`。
- **`unbecome()`**：用上一个行为替换当前行为。

##### 2.4.4 ActorContext 提供的函数

| 函数 | 作用 |
|---|---|
| `actorOf(...)` | **创建子 Actor**；自己编写的大 Actor 都应在应用程序级 Actor 的 `ActorContext` 下方创建 |
| `actorSelection()` | 查找 Actor |
| `become()` | 通过指定**偏函数**设置当前行为。第二个参数 **`discardOld`**：`true` → **丢弃上一个行为**；`false`（默认）→ **上一个行为仍保存在堆栈中**，当前行为也被推入堆栈、位于上一个行为条目之上 |
| `children` | 所有**直接子对象**的 `ActorRef` |
| `parent` | 父对象 |
| `props` | 创建该 Actor 的 `Props` 配置对象 |
| `self` | 当前自身的 `ActorRef` |
| `sender` | **消息发送者的 `ActorRef`** |
| `system` | 所属的 `ActorSystem` |
| `unbecome()` | 恢复上一个行为 |

> [!warning] 易错点：`discardOld`
> 默认 `false` → **每次 `become` 都压栈**。若在一个长生命周期 Actor 里高频切换行为而不用 `discardOld = true`，**行为栈会无限增长**（内存泄漏）。

#### 2.5 监督

##### 2.5.1 默认监督策略

父对象的行为由**子对象崩溃的方式** + **已定义的监督回复策略**决定。默认情况下，所有父 Actor 继承默认的 `supervisorStrategy`：

| 异常类型 | 默认处置 |
|---|---|
| `ActorInitializationException` | **停止**失效的子对象 |
| `ActorKilledException` | **停止**子对象 |
| `Exception` | **重启**子对象 |
| **任何其他 `Throwable`** | **父对象将失效情况升级（Escalate）** |

##### 2.5.2 覆盖默认策略

```scala
class LoanRateQutoes extends Actor {
  override val supervisorStrategy = OneForOneStrategy {
    maxNrOfRetries = 5,
    withinTimeRange = 1 minute) {
      case NullPointerException => Restart
      case IllegalArgumentException => Stop
      ...
    }
  }
}
```

**被重写的两个部分**：

| 部分 | 说明 |
|---|---|
| ① **策略子类** | 必须是 `SupervisorStrategy` 的子类：**`OneForOneStrategy`** 或 **`AllForOneStrategy`** |
| ② **Decider 偏函数** | 用括号封装成闭包，把失效情况映射到 **4 个指令**：`Escalate`、`Restart`、`Resume`、`Stop` |

`maxNrOfRetries` = 崩溃次数上限；`withinTimeRange` = 放弃该 Actor 前重启它的时限。

##### 2.5.3 四条指令的语义

| 指令 | 语义 |
|---|---|
| **`Resume`（继续运行）** | **完整保留 Actor 的状态**，可处理下一条消息 |
| **`Restart`（重启）** | **停止并彻底重建** Actor ⇒ **清空消息缓存**；**该对象已与原来的 Actor 不同** |
| **`Stop`（停止）** | 永久停止 |
| **`Escalate`（升级）** | 交给父对象的父对象处理 |

> [!warning] `Resume` vs `Restart` —— 最易混的一对
> 二者**完全不同**：`Resume` **保留状态**；`Restart` **丢弃状态**（重建实例 + 清空邮箱）。选错会导致"状态脏了却一直 Resume"或"每次小错都丢状态"。

##### 2.5.4 OneForOne vs AllForOne

| 策略 | 作用范围 | 典型场景 |
|---|---|---|
| **`OneForOneStrategy`** | **仅应用于崩溃的那个子对象** | 某个**数据库查询操作失败** → 只处理执行该操作的那个 Actor。*通常只需声明这个* |
| **`AllForOneStrategy`** | **对所有子 Actor** 产生 Decider 偏函数效果，不只崩溃的那个 | **整个数据库都无法访问** → 停止执行数据库查询操作的**整层** Actor |

> [!tip] 选型口诀
> **单点故障 → OneForOne；整层失效（共享资源挂了）→ AllForOne。**

> [!note] 核心价值
> 相比 Java 异常处理"**难定位异常出现位置并恢复**"，Akka 监督策略能**在执行恢复操作前根据故障情况作出调整**，轻松处理故障。前提：你要**先找出程序会遇到哪种类型的失效情况，再设计恢复策略**。

#### 2.6 远程处理

| # | 要点 |
|---|---|
| ① | Akka 远程功能用于**通过网络访问不同的 `ActorSystem` 实例**；通信模式是**对等网络（P2P）** |
| ② | 一台 JVM 中的 Actor 可与另一台 JVM 中的 Actor **直接异步传递消息**。**不存在**"专供非 Actor 客户端访问 Actor 服务器"的 API |
| ③ | **客户端也必须有一个 `ActorSystem`**，其 Actor 能与服务器远程 JVM 中的 Actor 通信，**反之亦然** |
| ④ | 服务器和客户端**网络地位相同、双向通信**。重新定义这两个角色更贴切：**用户体验系统** vs **业务功能系统** |
| ⑤ | 一个 Actor 系统**可以存在于多个节点**；Actor 命名**包含主机 + ActorSystem 名** → 避免命名冲突。**只有同一台机器上的同一个 `ActorSystem` 中，重名才会冲突** |
| ⑥ | 发送者 `someActor ! SomeMessage(...)` **不知道**目标 Actor 的引用——`ActorRef` 抽象化了这些细节 |
| ⑦ | **即使所有 JVM 都在同一台机器上，`ActorSystem` 之间也是通过网络协议通信的** |
| ⑧ | 消息跨网络**一定会被序列化**。默认使用 **Java 序列化**，可配置 |

> [!warning] 易错点（原文表述含糊）
> 语料写"每个 JVM 拥有一个 JVM"，结合上下文应为"**每个 `ActorSystem` 拥有一个 JVM / 每个 JVM 运行一个 ActorSystem**"的笔误。**要点是：跨 `ActorSystem` 一定走网络协议，哪怕同机。**

**序列化配置（`application.conf`）**：

```hocon
akka {
  actor {
    serializers {
      proto = "akka.remote.serialization.ProtobufSerializer"
      kryo = "com.romix.akka.serialization.kryo.KryoSerializer"
      ..
    }
    serialization-bindings {
      "java.io.Serializable" = none
      ...
    }
    kryo = {
      type = "graph"
      idstrategy = "incremental"
      serializer-pool-size = 16
      buffer-size = 4096
      max-buffer-size = -1
      ..
    }
  }
}
```

**启用远程处理的最小配置**：

```hocon
akka {
  ...
  actor {
    # default is: "akka.actor.LocalActorRefProvider"
    provider = "akka.remote.RemoteActorRefProvider"
    ..
  }
  remote {
    enabled-transports = ["akka.remote.netty.tcp"]
  }
  netty.tcp {
    hostname = "hound"
    port = 2552
  }
}
```

| 配置项 | 值 | 说明 |
|---|---|---|
| `akka.actor.provider` | `akka.remote.RemoteActorRefProvider` | **默认是** `akka.actor.LocalActorRefProvider` |
| `akka.remote.enabled-transports` | `["akka.remote.netty.tcp"]` | 传输方式 |
| `akka.remote.netty.tcp.hostname` / `port` | `hound` / **`2552`** | **2552 是 Akka 远程默认端口** |

> [!note] `RemoteActorRefProvider` 的工作方式
> 它会**区分目标是本地还是远程** Actor；若是本地，**内部仍会使用 `LocalActorRefProvider`** 配置来走本地路径。

**远程创建（概念）**：本地 Actor 在远程节点创建子 Actor 并派活，**本地 Actor 是它的监督者**；工作完成后，**本地 Actor 负责停止它所有的远程子 Actor**。

#### 2.7 远程创建

##### 2.7.1 通过配置文件部署

```hocon
akka {
  ...
  actor {
    # default is: "akka.actor.LocalActorRefProvider"
    provider = "akka.remote.RemoteActorRefProvider"
    ..
  }
  ..
  deployment {
    /riskManager1 {
      remote = "akka.tcp://RiskyBusiness@basesethound:2552"
    }
  }
}
```

| 要点 | 说明 |
|---|---|
| `deployment` 块 | 把 **Actor 名称设为 `riskManager1`**，并命令远程主机用 `ActorSystem`（或 `ActorContext`）的 `actorOf()` 创建它 |
| 结果 | `riskManager1` 会在 **`bassethound` 主机**的、名为 **`RiskyBusiness`** 的 ActorSystem 中被创建 |
| 端口 | 默认 **2552**；**如果不是远程创建，两个不同 `ActorSystem` 必须设置不同端口号** |

##### 2.7.2 代码侧写法

```scala
class RiskWorkManager extends Actor {
  val riskManager = context.system.actorOf(Props[RiskManager], "riskManager1")
  def receive = {
    ..
      riskManager ! CalculateRisk(..)
    ...
  }
}
```

- `RemoteActorRefProvider` 在内部命令 `RiskyBusiness` 系统创建名为 `riskManager1` 的新 Actor；发起方用 `riskManager` 变量保存返回的 **`RemoteActorRef`**。

##### 2.7.3 远程 Actor 的落点：`/remote` 伪守护者

本地系统中 Actor 建在 `user` 守护对象下方，**这不是放远程 Actor 的地方**。远程 Actor 创建后会被部署到目标系统的特殊路径——**伪守护者对象 `remote`**，它也位于 Actor 层次结构的**最顶层**。

```
akka.tcp//RiskyBusiness@basesethound:2552/remote/RiskRover@hounddog:2552/user/riskWorkManager/riskManager1
```

| 片段 | 含义 |
|---|---|
| `RiskyBusiness@basesethound:2552` | **远程** ActorSystem 与主机 |
| `/remote` | 伪守护者 |
| `RiskRover@hounddog:2552` | **本地** ActorSystem（`RiskRover`）与本地机器（`hounddog`） |
| `/user/riskWorkManager/riskManager1` | 本地逻辑路径 |

> [!warning] 前提
> **远程 ActorSystem 和本地 ActorSystem 都需要能加载 `RiskManager` 类**（否则反序列化失败）。

##### 2.7.4 响应如何回到发送者

**发现送的消息里带有发送者 Actor 的 ID** → 远程接收 Actor **通过该 ID 找到发送者**并返回响应。

##### 2.7.5 通配符部署：子对象也远程化

```hocon
akka {
  ...
  actor {
    provider = "akka.remote.RemoteActorRefProvider"
    ..
  }
  ..
  deployment {
    /riskManager1 {
      remote = "akka.tcp://RiskyBusiness@basesethound:2552"
    }
    /riskManager1/* {
      remote = "akka.tcp://RiskyCalculators@basesethound:2552"
    }
  }
}
```

- **所有 `ActorSystem` 共用该配置文件**。
- `riskManager1` **无论在哪个节点被创建，永远部署到** `RiskyBusiness@basesethound:2552`。
- `/riskManager1/*`：**只有 `riskManager1` 创建子对象时**，子对象才会被部署到 `RiskyCalculators@basesethound:2552`。

#### 2.8 远程查询

> [!note] 术语
> 在指定系统中查询 Actor 的操作，Akka 中称为 **Actor 选择（actor selection）**——因为该操作可能**选中多个** Actor。

```scala
import akka.actor.ActorSelection
...
val path = "akka.tcp://RiskyBusiness@basesethound:2552/user/riskManager1"
val selection = context.system.actorSelection(path)
selection ! CalulateRisk(...)
```

- 返回结果类型 **`ActorSelection`**，可代表 **0 个、1 个或多个** Actor（取决于 path 是否有通配符）。

**`ActorSelection` vs `ActorRef`（可靠性对比）**：

| 维度 | `ActorRef` | `ActorSelection` |
|---|---|---|
| 依据 | 指向**具体的 Actor 化身** | 以 **`ActorPath` 路径**为基础 |
| 目标停止后 | **可能指向已停止/不存在的 Actor ⇒ 发送失败** | Akka 内部**按路径查找**，找到才发 → **更可靠** |
| Actor 重启后 | **引用会改变** | **系统路径不会改变** |

##### 2.8.1 `resolveOne()` 解析出单个 ActorRef

```scala
import akka.actor.ActorSelection
...
val path = "akka.tcp://RiskyCalculators@basesethound:2552/user/riskManager1"
val selection = context.system.actorSelection(path)
val resolvedActor = selection.resolveOne(Timeout(3000)).onComplete {
  case Success(resolved) => Some(resolved)
  case Failure(e) => None
}
if (resolvedActor isEmpty)
 ...
else
 resolvedActor.get ! CalculateRisk(...)
```

- **3 秒内无法解析** → 操作失败，得 `None`；成功 → 得 `Some(ActorRef)`，用 `get()` 取出。

#### 2.9 集群功能

> [!abstract] 本节主线
> 集群 = **远程处理 + 成员管理 + 自动故障转移**。用 Akka 集群时**不必知道任何资源的具体位置**，可随时加减机器，**具备高度可伸缩性**，且**能实现故障转移**。

**集群的四个工具**（必背四件套）：

| 工具 | 作用 |
|---|---|
| **集群单例对象** | 在集群中**仅存在一个实例**的 Actor |
| **集群分片** | 让 Actor **均匀分布在集群所有节点**中 |
| **集群客户端** | 集群**外部**的 Actor 在**不知道内部 Actor 位置**的情况下向内部发消息 |
| **集群路由器** | 集群中各节点使用**路由器**分派工作 |

##### 2.9 集群基础（节点、通信、最小配置）

| 要点 | 说明 |
|---|---|
| 节点定义 | 任一节点 = 一个能用 **TCP 通过某端口通信**的 `ActorSystem`，这样才拥有唯一标识 |
| 名称约束 | **所有节点必须使用相同名称的 `ActorSystem`** |
| 端口约束 | 同一集群的**两个节点不能使用相同端口** ⇒ **一个 JVM 上的两个节点必须不同端口** |
| 唯一标识符 | `JVM 的主机名称 : 端口号 : ActorSystem 实例提供的标识符` |
| 节点离开 | **原来的 Actor 系统必须关闭** |
| 通信协议 | **Gossip协议**，**有一个领导者，并且它有备份** |

`build.sbt` 最小依赖：

```scala
libraryDependencies ++= Seq("com.typesafe.akka" %% "akka-cluster" % "2.4")
```

`application.conf` 最小配置：

```hocon
akka {
  actor {
    provider = "akka.cluster.ClusterActorRefProvider"
  }
  remote {
    log-remote-lifecycle-events = off
    netty.tcp {
      hostname = "hounddog"
      port = 0
    }
  }
  cluster {
    seed-nodes = [
      "akka.tcp://RiskRover@hounddog:2551",
      "akka.tcp://RiskRover@basesethound:2551",
    ]
  }
}
```

| 配置 | 说明 |
|---|---|
| `akka.actor.provider` | **`akka.cluster.ClusterActorRefProvider`** |
| `akka.remote.netty.tcp.port = 0` | 由系统**自动分配端口** |
| `akka.cluster.seed-nodes` | **不限制集群只能有两个节点**——只指明**至少存在这两个** |

> [!warning] 种子节点三原则
> 1. 种子节点的作用是**让其他节点能够加入集群**；它只是"大家都认识它"，**不必成为领导者**。
> 2. **种子节点列表的第一个节点必须先于其他节点启动。**
> 3. Gossip 依赖**不间断的存活确认消息**，必须**保证这些消息的优先级**——**延迟过多会导致集群误判该节点故障并将其移除**。

##### 2.9.1 加入集群

**方式一：通过配置使用已定义的种子节点**

```scala
val port = 0
val config = ConfigFactory.parseString("akka.remote.netty.tcp.prot=$port")
                          .withFallback(
                            ConmfigFactory.parseString("akka.cluster.roles = [frontend]"))
                        .withFallback(ConfigFactory.load())
val system = ActorSystem("RiskRover", config)
```

- 使用 `application.conf` 中定义的种子节点创建集群的**初始连接**。

**方式二：编程方式（种子信息保存在 [[ZooKeeper]] 等服务中时使用）**

```scala
val system = ActorSystem("RiskRover")
val address = Cluster(system).selfAddress
Cluster(system).join(address)
```

> [!note] 关键规则
> **第一个加入集群的节点必须加入自己**（`join(selfAddress)`）。

##### 2.9.2 集群角色和事件

**角色配置**（两种方式）：

```hocon
akka {
  ...
  cluster {
    roles = [riskWorkManagers]
    ..
  }
}
```

```bash
-Dakka.cluster.roles=[riskCalculators]
```

**订阅集群事件**：

```scala
cluster.subscribe (
  self,
  classOf[MemberEvent],
  classOf[UnreachableMember]
)
```

```scala
class RiskWorkManager extends Actor {
  ...
  def receive = {
    case state: CurrentClusterState =>
    case MemberUp(member: Member) => ...
    case MemberExited(member: Member) => ...
    case MemberRemoved(member: Member) => ...
    case UnreachableMember(member: Member) => ...
    case ReachableMember(member: Member) => ...
  }
}
```

**主动查询状态**：

```scala
val system = ActorSystem("RiskRover")
..
val state = Cluster(system).state   // 引用一个 CurrentClusterState 实例
```

> [!warning] 状态快照会过期
> `Cluster(system).state` 返回时，**集群的状态可能已经发生变化**——它只是那一刻的快照。

**六种事件解释**：

| 事件 | 含义 |
|---|---|
| **`CurrentClusterState`** | 订阅后收到的**第一个事件**，含集群全部状态。订阅时集群若还没有其他节点，则**不含节点信息**；否则含 `members` 集合，每个 `Member` 代表一个节点。可用 `allRoles()`、`leader()`、`hasRole("roleName")` 查询 |
| **`MemberUp`** | 新加入的节点**彻底启动**，可以投入工作。用 `hasRole("roleName")` 判角色，`status` 取状态 |
| **`MemberExited`** | 某个节点**被关闭**了；收到该事件时它可能**已经退出集群** |
| **`MemberRemoved`** | 集群**主动移除**了某个节点 |
| **`UnreachableMember`** | 集群检测到某节点故障并**标记为不可用**——**只是临时状态**，可能升级为 `MemberRemoved`。**网络拥堵也可能导致该事件** |
| **`ReachableMember`** | 集群重新认为该节点可用；网络好转时 `UnreachableMember` → `ReachableMember` |

> [!note] 事件流顺序
> 第一个事件是 `CurrentClusterState`，之后跟着**增量改变事件**（如 `MemberUp`）。写 `receive` 时**必须处理这两类**，否则会漏掉初始成员。

##### 2.9.3 集群单例对象

**适用场景**：某个 Actor **在整个集群中起作用、作用始终如一**——如监听/收集集群信息，或作为中心节点为其他节点转发消息。（例：收集各节点权值并广播；把某 Actor 当**唯一路由器**，所有任务都必须经过它。）

```scala
import akka.contrib.pattern.ClusterSingletonManager
。。
val clusterSingletonProperties = ClusterSingletonManager.props(
  singletonProps = Props(classOf[SingletonActor]),
  singletonName = "SingletonActor",
  terminationMessage = PoisonPill,
  role = None)
system.actorOf(clusterSingletonProperties, "clusterSingleton")
```

| 要点 | 说明 |
|---|---|
| 创建位置 | 会在集群中**运行时间最久的节点**上创建，**不必在提出创建请求的节点上** |
| 节点失效时 | 发送给该对象的消息会**缓存在本地代理对象中**，直到新的集群单例对象被创建为止 |

##### 2.9.4 集群分片

**三个使用理由**：

1. Actor **均匀分布**在所有节点中，**每个 Actor 只占用较少内存**；
2. 建立**节点与 Actor 的紧密关系**，把有关联的 Actor 放同一节点，使它们**以本地方式**传递消息；
3. 把特定类型的 Actor **集中到集群中某个固定区域**。

**核心概念**：

| 概念 | 说明 |
|---|---|
| **条目（entry）** | 分片中的一个 Actor |
| **分片（shard）** | 包含多个条目；**一个节点上可以有多个分片** |
| **`ShardCoordinator`**（**集群单例**） | 知道每个分片的位置，并把每个分片与一个**区域**对应起来 |
| **`ShardRegion`** | 在集群**所有节点**运行，含有许多分片 |
| 分配策略 | `ShardCoordinator` 监视哪个区域分片数量最多，**默认向分片最少的区域分配新分片** |

**消息路径**：消息先到达节点相关的 **`ShardRegion`** → `ShardRegion` **提取条目的位置信息** → 转发给符合条件的 Actor。

```mermaid
flowchart LR
    M[消息] --> SR[ShardRegion<br/>每节点一个]
    SR -->|提取条目位置| SC[ShardCoordinator<br/>集群单例, 知道分片在哪]
    SC --> SH[目标 Shard]
    SH --> E[条目 Actor]
```

> [!warning] 易错点：分片 ≠ 负载均衡
> 分片**只能确保 Actor 均匀分布**在节点中。**如果某些分片或节点负载较重，分片无法解决**——**数据性能问题在应用程序层面**。

**完整示例（用户建模为条目）**：

```scala
object UserEntry {
  def props(): Props = Props(new UserEntry())
  case class GetData(ussername: String)
  case class UserDataAdd(firstName: Option[String], lastName:Option[String])
  val idExtractor: ShardRegion.IdExtractor = {
    case gd: GetData => (gd.username, gd)
  }
  vcal shardResolver: ShardRegion.ShardResolver = {
    msg => msg match {
      case GetData(username) =>
        (math.abs(username.hashCode) % 100).toString
    }
  }
  val shardName: String = "UserEntry"
}

class UserEntry extends PersistentActor with AtLeastOnceDelivery {
  import UserEntrry._
  private var firstName: Option[String] = None
  private var lastName: Option[String] = None

  override def receiveRecover = {
    case UserDataAdded(f, 1) =>
      firstName = Option(f)
      lastName = Option(l)
  }

  override def receiveCommand = {
    case AddUserData(f, 1) =>
      persist(UserDataAdded(f, 1)) {
        evt =>
          firstName = f
          lastName = l
      }
    case GetData(_) =>
      sender() ! UserData(firstNaem, lastName)
  }
}
```

**启动分片**：

```scala
ClusterSharding(system).start(
  typeName = UserEntry.shardName,
  entryProps = Some(UserEntry.props()),
  idExtractor = UserEntry.idExtractor,
  shardResolver = UserEntry.shardResolver
)
```

| 要点 | 说明 |
|---|---|
| `idExtractor` | 从消息中提取**条目 ID**（此处为 `username`） |
| `shardResolver` | 从消息中算出**分片 ID**：`(math.abs(username.hashCode) % 100).toString` → **100 个分片** |
| 条目不存在 | 收到 `GetData(username)` 后，`ShardCoordinator` 查明条目所在分片并转发；**若条目当前不在内存，会被自动创建** |
| 持久化 | `extends PersistentActor with AtLeastOnceDelivery` 以便**从节点故障和消息丢失中恢复** |

##### 2.9.5 集群客户端

**`ClusterReceptionist`**：在集群内部注册"将向集群外部客户端提供服务"的 Actor。**它必须存在于集群的每个节点中**（是普通 Actor）。

```hocon
akka.extensions = ["akka.contrib.pattern.ClusterReceptionistExtension"]
```

**注册服务**：

```scala
val requestLimiter: ActorRef = system.actorOf(Props[RequestLimiter], "requestLimiter")
ClusterReceptionistExtension(system).registerService(requestLimiter)
```

**客户端配置联络点**：

```hocon
contact-points = [
  "akka.tcp://RiskRover@host1:2551",
  "akka.tcp://RiskRover@host2:2552",
]
```

```scala
val initialContacts = immutable.Seq(config.getStringList("contact-points")).map {
  case AddressFromURIString(addr) =>
    system.actorSelection(RootActorPath(addr) / "user" / "receptionist")
}.toSet
```

等价于：

```scala
val path1 = "akka.tcp://RiskRover@host1:2551/user/receptionist"
val path2 = "akka.tcp://RiskRover@host2:2552/user/receptionist"
val initialContacts = Set(system.actorSelection(path1), system.actorSelection(path2))
```

**初始化并发送**：

```scala
val clusterClient = system.actorOf(ClusterClient.props(initialContacts))
// 向 actor 对象 /user/requestLimiter 发送消息：集群中某个节点在60秒内不接收请求，而且不知道具体节点
clusterClient ! ClusterClient.Send("/user/requestLimiter", LimitForSeconds(60))
```

> [!note] `Send` vs `SendToAll`
> `Send`：消息使用**一致性散列算法**、**随机方式**向（某一个）节点发送。
> `SendToAll()`：向该 Actor **在每个节点中的所有实例**都发送。

**主题（topic）模式**：

```scala
// 集群中注册订阅该主题的 Actor
val requestLimiter: ActorRef = system.actorOf(Props[RequestLimiter], "requestLimiter")
ClusterReceptionistExtension(system).registerSubscriber("requestLimiter", requestLimiter)
// 客户端通过 Publish() 向所有订阅者发布消息
clusterClient ! ClusterClient.Publish("requestLimiter", LimitForSeconds(60))
```

> [!warning] 两种注册方式的区别
> `registerService`（按**路径**注册，客户端用 `Send`/`SendToAll`）vs `registerSubscriber`（按**主题字符串**注册，客户端用 `Publish`）。**别混用。**

##### 2.9.6 集群路由器

**两种形式**：

| 形式 | 说明 | 适用 |
|---|---|---|
| **分组（group）** | 路由器与**一组已经存在的、正在集群多个节点中运行的 Actor** 通信；**无法控制这些 Actor 的生命周期** | 集群中许多节点被划分成做相同工作（通常后台服务）的 Actor 分组，**多对多**路由 |
| **池（pool）** | 路由器**控制 Actor 的生命周期**，能**在不同节点创建新 Actor**；**一对多**，整个集群**仅存在一个**这样的路由器 ⇒ **定义为单例对象** | 资源密集型任务 |

> [!note] 分组"没用"吗？
> 初看分组路由器没用——它无法**直接增加 Actor 或节点**。但当"**多少个路由器为一个 Actor 分组提供路由服务**"是已知需求时，分组就是正解。

```
                        节点1
路由器1------------|--> Actor对象
                   |
                   |    节点2
                   |---> Actor对象
                   |
路由器2            |    节点3
                   |---> Actor对象
```

**分组路由器配置**：

```hocon
akka.actor.deployment {
  /groupRouter {
    router = consistent-hashing-group
    nr-of-instances = 100
    routees.paths = ["/user/backenedService"]
    cluster {
      enabled = on
      allow-local-routess = on
    }
  }
}
```

| 配置 | 说明 |
|---|---|
| `router = consistent-hashing-group` | **集群路由器的默认定义**（一致性散列分组） |
| `nr-of-instances = 100` | 提供服务的 Actor 数量上限；**随着 Actor 增多，它们会按此值被添加到路由器对象中** |
| `routees.paths = ["/user/backenedService"]` | 被路由的 Actor 路径，**该 Actor 必须独立于路由器启动** |
| `cluster.enabled = on` / `allow-local-routess = on` | 启用集群 / 允许本地路由目标 |

```scala
// 后台服务必须独立启动
val backendService = system.actorOf(Props[BackendService], name="backendService")
// 创建分组路由器
val groupRouter = system.actorOf(FromConfig.props(Props.empty), name="groupRouter")
```

**必须用信封封装消息**（为散列函数提供关键信息）：

```scala
// 发送 QueryForUser(userId) 时，用下面的方式设置关键信息
val key = s"QueryForUser-${userId}-${System.currentTimeMillis}"
groupRouter ! ConsistentHashableEnvelope(message, hashKey=message.id)
```

> [!warning] 易错点
> 通过一致性散列路由器发消息**必须使用 `ConsistentHashableEnvelope` 封装**，否则散列函数没有 key，路由结果不可控。

### 第4章 通过Actor对象传递消息（来源 A）

> [!abstract] 本章主线
> 企业级集成模式（EIP）在 Actor 模型上的落地：**消息通道（4.1）→ 消息（4.2）→ 管道和过滤器（4.3）→ 消息路由器（4.4）**。

#### 4.1 消息通道

| 要点 | 说明 |
|---|---|
| 定义 | 消息通道是**消息生产者和消息消费者进行通信的方式**，它**不会让生产者和消费者产生耦合** |
| 谁提供 | **每个 Actor 对象提供本身的消息通道**，通过这些通道收发消息 |
| 核心组件 | 最能代表该通道的就是 **Actor 对象的消息缓存**——一个 **FIFO 队列** |
| **谁创建通道** | **不是消息生产者创建的，而是由"导致消息通道概念被生成"的 Actor 对象创建的**（即接收方创建） |
| 通道类型 | **基于 Actor 的消息通道都是点对点通道**；**即使使用发布-订阅，每个订阅者 Actor 依旧用点对点通道与发送者通信** |

> [!note] 反直觉结论
> 发布-订阅在 Akka 中**并非原生的另一种通道类型**，它是**建立在点对点通道之上的**使用模式。

#### 4.2 消息

**消息的两个基本部分**：

| 部分 | 内容 |
|---|---|
| **头部** | 供**消息传输系统**使用的信息 |
| **主体** | **被传送的数据** |

- **Actor模型 仅包含消息主体**。Actor 可传递各类型的消息，可接受的 Scala 类型有：`String`、`Int`、`Char`、`Any`（样本类类型）等。

| 类型用途 | 说明 |
|---|---|
| **标量类型**（`String`/`Int`/`Char`） | 仅用于传输**简单消息** |
| **`Any`（样本类）** | 可传输**规范化消息** |

**用样本类作为消息的两个优点**：

1. 可支持 **Scala 的模式匹配**；
2. **不可改变是消息的公认原则**，样本类也不可改变 —— 天然契合。

**声明消息类型的最佳实践**：

| 做法 | 说明 | 取舍 |
|---|---|---|
| ① **与接收者 Actor 的定义放在一起** | 把"模块中由指定类型 Actor 支持的所有消息"与该 Actor 定义放一起 → **哪种 Actor 收哪种消息一目了然** | 可读性最好 |
| ② **全部放进一个 Scala 源文件** | 当消息需**跨多个远程 Actor 系统**使用、必须部署在多个系统中时，**少数几个文件就能找到全部跨系统消息** | 方便跨系统，但**难以区分哪些 Actor 支持哪些消息** |
| ③ **折中：用 `object` 做命名空间** | 见下 | 兼顾 |

```scala
// 做法②
case class ExecuteBuyOrder(protfolioId: String...)
case class ExecuteSelllOrder(protfolioId: String...)
...
// 做法③：放进 object
object OrderProcessorMessage {
  case class ExecuteBuyOrder(protfolioId: String...)
  case class ExecuteSelllOrder(protfolioId: String...)
}
// 使用时导入
import orders.processor.OrderProcesssorMessages._
```

> [!note] `object` 命名空间的双重收益
> ①**文档作用**——`OrderProcessorMessage` 这个名字本身就说明了消息归属；②**命名空间**——避免与其他模块的消息类重名。

#### 4.3 管道和过滤器

| 要点 | 说明 |
|---|---|
| 过滤器是什么 | **由 Actor 对象起过滤作用** |
| **过滤什么？** | **不是过滤消息中的数据**，而是**在管道中执行处理操作**（即"过滤器"= 处理步骤） |
| 消息约定 | 管道中**除第一个外**的所有过滤器都收到**相同的标准消息 `ProcessIncomingOrder`** |
| 构造方式 | **除最后一个外**，所有过滤器 Actor 都**作为构造器参数**接收"下一个过滤器" |
| 创建顺序 | **以它们在管道中的位置相反的顺序创建**（先建下游，再建上游） |

```scala
object PipesAndFilterDriver extends CompletableApp {
  val orderText ="....";
  val rawOrderBytes = orderText.toCharArray.map(_.toByte)

  val filter5 = system.actorOf(Props[OrderManagementSystem], "orderManagementSystem")
  val filter4 = system.actorOf(Props[Deduplicator], filter5, "deduplicator")
  val filter3 = system.actorOf(Props[Authenticator], filter4, "authenticator")
  val filter2 = system.actorOf(Props[Decrypter], filter3, "decrypter")
  val filter1 = system.actorOf(Props[OrderAcceptanceEndpoint], filter2, "orderAcceptanceEndpoint")

  filter1 ! rawOrderBytes

  awaitCompletion()
}

class OrderAcceptanceEndpoint(nextFilter: ActorRef) extends Actor {
  def receive = {
    case rawOrder: Array[Byte] =>
      val text = new String(rawOrder)
      // 第一个过滤器对象没有ProcessIncomingOrder，需要先创建
      nextFilter ! ProcessIncomingOrder(rawOrder)
      PipesAndFilterDriver.completedStep()
  }
}
```

> [!warning] 易错点：第一个过滤器特殊
> 入口 Actor `OrderAcceptanceEndpoint` 收到的是 **原始字节 `Array[Byte]`**，它必须**自己构造出** `ProcessIncomingOrder(rawOrder)` 再发给下游——**下游过滤器收到的才是统一的 `ProcessIncomingOrder`**。

> [!info] 管道还原（按创建顺序倒推得到真实流向）
> `OrderAcceptanceEndpoint → Decrypter → Authenticator → Deduplicator → OrderManagementSystem`
> 典型金融订单处理链：**接收 → 解密 → 认证 → 去重 → 订单管理系统**。

#### 4.4 消息路由器

**路由器的分类**（原文列举）：

- 有状态路由器 / 无状态路由器
- 基于环境的路由器 / 基于上下文的路由器
- 回环路由器
- 基于内容的路由器

**一般作用**：收到消息 → 检查消息 → 分发。**路由器本身就可以是一个 Actor**，被放置在处理管道的合适位置；**符合路由条件的 Actor 对象只会有一个**。

```scala
object MessageRouterDriver extends CompletableApp {
  val processor1 = system.actorOf(Props[Processor], "processor1")
  val processor2 = system.actorOf(Props[Processor], "processor2")

  val alternatingRouter = system.actorOf(classOf(AlternatingRouter), processor1, processor2, "alternatingRouter")

  for (count <- 1 to 10) {
    alternatingRouter ! "Message #" + count
  }
}

class AlternatingRouter (processor1: ActorRef, processor2: ActorRef2) extends Actor {
  val alternate = 1;
  del alternateProcessor() = {
    if (alternate == 1) {
      alternate = 2
      processor1
    } else {
      alternate = 1
      processor2
    }
  }
  def receive = {
    case message: Any =>
     val processor = alternateProcessor
     processor ! message
     MessageRouterDriver.completedStep()
  }
}

class Processor extends Actor {
  def receive = {
    case mssage: Any =>
      MessageRouterDriver.completedStep()
  }
}
```

> [!warning] 原文代码有明显错误（照抄无法编译，务必标注）
> 1. `del alternateProcessor()` —— 应为 **`def`**（原文 OCR/笔误）。
> 2. `val alternate = 1` 却在其后执行 `alternate = 2` —— **`val` 不可重新赋值**，应为 **`var`**（与 2.1.3 节中"val 无法再次赋值"的规则**直接冲突**）。
> 3. 参数类型写作 **`ActorRef2`**，应为 **`ActorRef`**。
> 4. `MessageRouterDriver.completedStep()` 在**路由器和 Processor 中各调用一次**，因此 10 条消息会记 20 步。
> **本笔记按原文保留代码，不代为修正**，但复习时请以上述 4 点为准。

> [!note] `AlternatingRouter` 的语义
> **交替（轮询）路由**：维护一个状态在 `processor1`/`processor2` 之间来回切换 → 属于**有状态路由器**。这与第 2.9.6 节的**一致性散列路由器**（无状态、按 key 路由）形成对比。

### 第5章 消息通道（来源 A）

> [!abstract] 本章主线
> 完整枚举消息通道的 9 种类型，并展开点对点 / 发布订阅 / 本地事件流 / 数据类型通道。**这一章是来源 A 的核心"模式清单"。**

**消息通道的 9 种类型**（必背清单）：

| # | 类型 | 说明 |
|---|---|---|
| ① | **点对点通道** | 它**替代了面向对象系统中的方法调用模式**；**Actor 对象的通信方式就是点对点通道**，**可以显示消息顺序** |
| ② | **发布-订阅通道** | 在 Akka 中，有**本地的**和**远程的** |
| ③ | **数据类型通道** | 当接收消息的应用必须**在不检查消息内容的情况下**接收指定数据类型的消息时，应为之**创建独立的 Actor 对象**作为数据类型通道 |
| ④ | **非法消息通道** | 客户端发送的消息**Actor 无法识别**或**在当前状态无法处理** → Actor 将其转发给非法消息通道 |
| ⑤ | **死信通道** | Actor 系统**无法将某条消息送到接收者**时，把消息发给死信通道。**发给已停止的 Actor 时就会出现这种情况** |
| ⑥ | **确保送达机制** | **Actor 模型不会自带确保送达的功能**；默认使用**至多发送一次（at-most-once）**的消息传输机制 |
| ⑦ | **通道适配器** | 应用程序**外围**的 Actor 向**内部** Actor 发消息时，需要使消息**遵守内部协定** → 用通道适配器 |
| ⑧ | **消息桥** | 连接**两个不同的消息系统**（如 **JMS 和 Akka**） |
| ⑨ | **消息总线** | — |

#### 5.1 点对点通道

- 使用 Actor 模型时，**所有 Actor 对象的专用消息通道都是点对点通道**；发布-订阅也是**通过点对点实现**的。
- **默认 Actor 对象的消息缓存是 FIFO 通道**，Actor 模型确保以顺序方式传送消息。

> [!warning] 顺序保证的边界（高频考点）
> 假设 A 发送消息 1 和消息 2，B 也发消息 1 给 C：
> - ✅ **保证**：A 的消息 1 一定先于 A 的消息 2 到达 C（**同一发送者内有序**）。
> - ❌ **不保证**：A 的两条消息与 B 的消息之间的**相对顺序**（**不同发送者之间无序**）。
>
> **推论**：Actor 对象必须**根据其当前状态来接收或拒绝消息**，也**必须根据其过去状态对延迟的消息作出回应**。→ **用 `become` 完成这类情况**（呼应 2.4.3）。

**远程 Actor 的引用赠予陷阱**：

```mermaid
flowchart TD
    A[本地 Actor 通过 Akka Remoting 创建远程 Actor] -->|异步创建| B[返回 RemoteActorRef]
    B --> C{谁用它发消息?}
    C -->|本地 Actor 立即使用| D[消息会在远程 Actor 创建完毕后被收到 ✅]
    C -->|第三方 Actor 用该引用发消息| E[消息丢失 ❌]
```

> [!warning] 解决方案
> **只有在确定远程 Actor 对象已经被创建完毕后，才能将 `RemoteActorRef` 引用赠予其他 Actor 对象。**
> 做法：为本地 Actor 设置**请求-回复协议**，**强制被创建的远程 Actor 向它的父对象/创建者报告它本身的存在情况**（呼应 1.4 的"赠予"规则）。

#### 5.2 发布-订阅通道

- **Actor 模型不专门支持发布-订阅模式**——Actor 模型看重的是**点对点通信**。
- 使用 Akka 的 **`EventBus`** 类可实现发布-订阅通道的方式。

#### 5.3 本地事件流

- Akka 框架内置**几个发布-订阅通道**，其中一个使用 **`EventBus` 特征**。
- 标准的 `EventBus` 实例称为**事件流**，通过**本地 ActorSystem 的 `eventStream` 属性**获得。
- 它**只能在本地 JVM 中使用**，可轻松注册订阅者和发布事件。

```scala
val system = ActorSystem("TradingSystem")
val sysListener = system.actorOf(Proprs[SystemListener], "systemListener")
system.eventStream.subscribe(sysListener, classOf[akka.actor.DeadLetter])
```

| 要点 | 说明 |
|---|---|
| 用途 | 通过 `EventBus` 可传送 **Akka 框架的标准系统消息** |
| 上例效果 | 订阅者 `sysListener` 会收到所有 **`akka.actor.DeadLetter`**（死信） |
| 典型应用 | 监听 `DeadLetter` / `UnhandledMessage` 做**诊断与告警** |

> [!warning] 原文笔误
> 语料中写作 `Proprs[SystemListener]`，应为 **`Props[SystemListener]`**。按原文保留并标注。

#### 5.4 数据类型通道

> [!warning] 原文缺失
> 语料中 5.4 节**只有标题 `1、` 而无正文**。此处如实标注为原文缺失（定义见 5 章开头的 9 类型表第 ③ 条）。

---

## 第二部分 来源 B：Akka 实战

> [!abstract] 本部分主线
> 从"**Akka 是什么**"（第1章）到"**Actor/ActorSystem/监管/路径/JMM 的语义**"（第2章），再到"**Actor 的创建、生命周期、消息收发、停止的具体 API**"（第3章）。
> 与来源 A 的区别：**来源 A 讲模式与架构，来源 B 讲语义细节与 API 用法**。

### 第1章 引言（来源 B）

> [!tip] 本章定位
> 一页纸讲清 Akka 的**四大特性 + 两种用法 + 三个使用理由**。面试/复述用。

#### 1.1 Akka实现了独特的混合模型

| 特性 | 要点（原文列举，必须逐条记住） |
|---|---|
| **① Actors** | a. 对并发/并行程序的**简单的、高级别的抽象**<br/>b. **异步、非阻塞、高性能**的**事件驱动**编程模型<br/>c. **非常轻量**的事件驱动处理——**1G 内存可容纳数百万个 actors** |
| **② 容错性** | a. 使用 **"let-it-crash"（任其崩溃）语义**的**监控层次体系**<br/>b. 监控层次体系**可以跨越多个 JVM** → 提供**真正的容错系统**<br/>c. 非常适合编写**永不停机、自愈合**的高容错系统 |
| **③ 位置透明性** | Akka 的**所有元素都为分布式环境而设计**：所有 actor **只通过发送消息**交互，**所有操作都是异步的** |
| **④ 持久性** | actor 收到的消息可**选择性被持久化**，并在 actor **启动或重启时重放** → 即使 **JVM 崩溃**或**正在迁移到另一节点**，actor 也能恢复状态 |

> [!note] 记忆锚点：1G 内存 / 数百万 actors
> 这是 Akka 轻量级的量化指标——**actor 不是线程**，它由 `dispatcher` 在少量真实线程上复用。对比：Java 线程栈默认 1MB 级，1G 内存也就千级线程。

#### 1.2 Akka的两种使用方式

| 方式 | 说明 | 部署形态 |
|---|---|---|
| **① 以库（library）的形式** | 在 web 应用中使用，放到 **`WEB-INF/lib`** 中，或作为**普通 Jar 包放进 classpath** | 嵌入现有应用 |
| **② 以微内核（microkernel）的形式** | 把应用放进一个**独立的内核**。可**任意选择** Akka 的某些组件集成，也可使用**完整包——Akka 微内核**，它是**一个独立的容器**，可直接部署 Akka 应用 | 独立容器 |

#### 1.3 为什么使用Akka

1. Akka 提供**可扩展的实时事务处理**。
2. Akka 为以下三个目标提供**一致的运行时与编程模型**：
   - **垂直扩展（并发）**
   - **水平扩展（远程调用）**
   - **高容错**

> [!note] 核心卖点
> Akka 是**高度可扩展**的软件，这不仅指**性能**，也指**它适用的应用规模**。核心模块 **`akka-actor` 非常小**，可方便地加入你的应用，提供所需的**异步无锁并行**功能，**不会有任何困扰**。

### 第2章 概述（来源 B）

> [!abstract] 本章主线
> 五大块：**Actor系统**（树形/配置容器/最佳实践/阻塞管理）→ **什么是Actor**（引用/状态/行为/邮箱/子Actor/监管策略/终止）→ **监管与监控**（四选择/顶级监管者/重启顺序/生命周期监控）→ **Actor引用、路径与地址**（逻辑路径 vs 物理路径）→ **Akka 与 Java内存模型**（两条 happens-before 规则）。

#### 2.1 Actor系统

- **Actor 是封装状态和行为的对象**，它们**唯一的通讯方式是交换消息**——把消息**存放在接收方的邮箱**里。
- **"从某种意义上来说，actor 是面向对象最严格的形式。"**

> [!tip] 建模心法（原文比喻）
> 使用 actor 建模时：**把 actor 想象成一群人**，把子任务分配给他们，将他们的功能整理成一个有组织的结构，考虑**如何将失败逐级上传**。这个结果就可以**作为软件实现的思维框架**。

> [!warning] 性能铁律
> **一个 Actor 系统是一个很"重"的结构，它会分配 1 到 N 个线程，所以对每个逻辑应用创建【一个】就够了。**

##### 2.1.1 树形结构

| 要点 | 说明 |
|---|---|
| 自然形成树 | 负责某功能的 actor 需要把任务**分拆成更小、更易管理的部分** → 启动子 actor 并监督它们 |
| 唯一前提 | **每个 actor 有且仅有一个监管者，就是创建它的那个 actor** |
| **精髓** | 任务被**拆开、委托**，直到**小到可以被完整地处理**。这样不仅清晰划分任务结构，最终 actor 也能按"**应处理什么类型的消息**""**如何处理正常流程**""**如何应对失败流程**"来推理 |
| 失败处理 | actor 对某种状况无法处理 → **发送失败消息给监管者请求帮助**。递归结构使**失败能在正确的层次得到处理** |
| 与分层设计对比 | 分层设计**最终很容易形成防护性编程**（防止任何失败泄露）；相比之下，**把问题交由正确的人处理，比把所有事情"藏在深处"更好** |

**如何决定谁应该监管什么（三条指导原则）**：

| # | 原则 | 理由 |
|---|---|---|
| a | 如果 actor **管理另一个 actor 所做的工作**（如分配子任务），那么**父 actor 应该监督子 actor** | 父 actor **知道可能出现哪些失败情况，以及如何处理它们** |
| b | 如果一个 actor **携带着重要数据**（状态要尽可能不被丢失），它应该把**任何可能危险的子任务分配给它所监管的子 actor**，并酌情处理子任务失败 | 保护状态。**最好为每一个请求创建一个子 actor**，这样能简化收集回应的状态管理 |
| c | 如果 actor A **依赖** actor B 才能完成任务，A 应该**观测 B 的存活状态**并对 B 的**终止提醒消息**响应 | **这与监管机制不同**：观测方对监管机制**没有影响**；**仅仅是功能上的依赖，不足以决定是否在树形监管体系中添加子 actor** |

##### 2.1.2 配置容器

| 要点 | 说明 |
|---|---|
| 定位 | actor 系统是**多个协作 actor 的组**，天生就是管理**调度服务、配置、日志等共享设施**的单元 |
| 共存 | 使用**不同配置**的多个 actor 系统可以**在同一个 JVM 中共存** |
| **无全局状态** | **Akka 自身没有全局共享的状态** |

##### 2.1.3 Actor最佳实践

| # | 实践 | 说明 |
|---|---|---|
| ① | **Actor 应被视为友好的同事** | 高效完成工作，**不无必要地打扰别人，不争抢资源**。编程含义：**以事件驱动方式处理事件并生成响应（或更多请求）**。actor **不应该因为某个外部实体而阻塞**（占据线程被动等待）——这个外部实体可能是**一个锁、一个网络 socket**；**除非不可避免** |
| ② | **不要在 actor 之间传递可变对象** | 选择**不可变消息**。若把可变状态暴露给外界 = **打破封装** → **回到普通 Java 并发领域并遭遇其所有缺点** |
| ③ | **Actor 是行为和状态的容器** | 拥抱这一点意味着**不要在消息中传递行为**（例如在消息中使用 **Scala 闭包**）→ 这会**意外地在 actor 之间共享可变状态** |
| ④ | **顶级 actor 在错误内核最深处，尽量少创建** | 选择**真正的树形分层系统**。对故障处理有好处（同时考虑配置的粒度和性能），也**减少对"监管 actor"这个竞争单点的过度使用** |

##### 2.1.4 阻塞需要仔细的管理

- **某些情况下阻塞不可避免**：必须不定期地休眠一个线程，等待外部事件唤醒。
- **错误做法**：只是把阻塞调用包在 `Future` 里替代 —— **这个策略太简单了**：**当应用负载增加，你很可能会发现性能瓶颈，或者出现内存或线程耗尽**。

**四条正确建议**：

| 方案 | 做法 |
|---|---|
| **a** | 在**一个 actor**（或由一个**路由器**管理的一组 actor）内做阻塞调用，**确保配置一个足够大或专门用于此目的的线程池** |
| **b** | 在 `Future` 内做阻塞调用，**确保任意时间点内这种调用的数量都有上限**（无限制提交会耗尽内存或线程） |
| **c** | 在 `Future` 内做阻塞调用，使用一个线程数上限**对运行硬件合适**的线程池 |
| **d** | **奉献一个单独的线程**来管理一组阻塞资源（如**一个 NIO 选择器驱动多个频道**），并在事件发生时**把它们作为 actor 消息发送** |

> [!note] 本质
> 阻塞操作**吃的是线程资源**。所有方案的核心都是**把阻塞隔离到专门的、有界的线程池**，避免污染默认的 actor dispatcher。

#### 2.2 什么是Actor

- **actor 是应用创建中最小的单元**。一个 Actor 是一个**容器**，包含：**状态、行为、一个邮箱、子 Actor、一个监管策略**。
- **所有这些封装在一个 Actor 引用里**；最终在 Actor 终止时会有相应的事发生。

```mermaid
flowchart LR
    subgraph Actor
        S[状态]
        B[行为]
        M[邮箱]
        C[子Actor]
        P[监管策略]
    end
    R[ActorRef 引用] -.封装.-> Actor
```

##### 2.2.1 Actor引用

- actor 对象**需要与外界隔离开**才能从 actor 模型中获益 → **actor 以"actor 引用"的形式展现给外界**；**actor 引用作为对象，可以被无限制地自由传递**。
- 内部/外部划分使得所有操作透明：
  - **重启 actor 而不需要更新别处的引用**；
  - **最重要的一点：从外界不可能到 actor 对象内部获取其状态**。

##### 2.2.2 状态

| 要点 | 说明 |
|---|---|
| 内容 | 一些变量反映其所处状态：可是一个**明确的状态机**、一个**计数器**、**一组监听器**、**待处理的请求**等 |
| 保护 | 必须保护这些数据**不被其它 actor 破坏** |
| **轻量线程模型** | 概念上**每个 Akka actor 都有自己的轻量线程**，与系统其它部分**完全隔离** ⇒ **不需要用锁做资源同步**，可以**完全不必担心并发问题**地写 actor 代码 |
| **幕后真相** | Akka 会在**一组真实线程**上运行 Actor 组，**通常是很多 actor 共享一个线程**；**对某一个 actor 的调用可能会在不同线程上得到处理** |
| **Akka 的承诺** | **这个实现细节不影响处理 actor 状态的单线程性** |
| **自愈合** | **状态不一致是致命的**。当 actor 失败并被监管者重启时，**状态会被重新创建，就像第一次创建这个 actor 一样** |

##### 2.2.3 行为

- **每当一个消息被处理，它会与 actor 的当前行为进行匹配。**
- **行为是一个函数**，它定义在某个时间点**处理当前消息所要采取的动作**。

##### 2.2.4 邮箱

| 要点 | 说明 |
|---|---|
| 定义 | 连接发送者与接收者的纽带是 **actor 的邮箱**；**每个 actor 有且仅有一个邮箱**，所有发来的消息在邮箱里**排队** |
| 顺序 | **排队按照发送操作的时间顺序进行** |
| 可选实现 | 缺省是 **FIFO**；**优先邮箱**可根据消息优先级把消息放在**非队尾的某个指定位置，甚至队头** |
| **Akka 的重要区别** | **当前的行为总是必须处理下一个从队列中取出的消息**——**Akka 不会扫描邮箱队列来获取下一个匹配的消息** |
| **后果** | **无法处理某个消息通常被认为是失败情况**，**除非这个行为被重写** |

> [!warning] 易错点（Akka 与 Erlang 的关键差异）
> 有些 actor 实现支持"**选择性接收**"（扫描邮箱找能处理的消息）。**Akka 不支持**——**队首消息必须被当前行为处理**，否则视为失败。要"暂存"消息只能自己缓存或用 `become` 切换行为（呼应来源 A 的 1.2 有限状态机）。

##### 2.2.5 子Actor

- **每个 actor 都是一个潜在的监管者**：如果它创建了子 actor 来委托处理子任务，它**会自动地监管它们**。

##### 2.2.6 监管策略

| 要点 | 说明 |
|---|---|
| 作用 | 处理**其子 actor 错误状况**的机制 |
| 透明性 | 错误处理**由 Akka 透明完成**，针对每个失败应用一个策略 |
| **不可变** | **策略是 actor 系统组织结构的基础，所以一旦 actor 被创建，它就不能被修改** |
| **推论** | **对每个 actor 只有唯一的策略**。若某些子 actor 需要不同策略 → **应按相同策略分组，放在一个中间的监管者下**（又一次回到"按任务到子任务划分"的设计方法） |

##### 2.2.7 当Actor终止时

- 触发条件：失败且**不能用重启解决** / **停止它自己** / **被监管者停止**。
- 发生的事：
  1. **释放其资源**；
  2. 把**邮箱中所有未处理的消息**放进系统的**"死信邮箱"（dead letter mailbox）**——即将所有消息**作为死信重定向到事件流**中；
  3. **actor 引用中的邮箱将会被一个系统邮箱所替代**，把所有新消息**作为死信重定向到事件流**。

> [!warning] 不能依赖它实现"投递保证"
> 原文明确：**不能依赖它来实现"投递保证"**。死信是**尽力而为**的诊断通道，不是可靠投递机制。

#### 2.3 监管与监控

> [!note] 术语对齐
> 来源 B 的"**监管**" = 来源 A 的"**监督**"，都是 `supervision` / `supervisorStrategy`。

##### 2.3.1 监管的意思

- 监管描述的是 **actor 之间的依赖关系**：监管者把任务委托给下属，并对下属的失败状况进行响应。
- 当一个下属失败（**抛出一个异常**）时：它**自己会将自己和自己所有的下属挂起**，然后**向自己的监管者发送一个提示失败的消息**。
- 监管者有 **4 种基本选择**：

| 选择 | 含义 |
|---|---|
| **a. 恢复下属** | 保持下属**当前积累的内部状态** |
| **b. 重启下属** | **清除**下属的内部状态 |
| **c. 永久停止下属** | — |
| **d. 升级失败** | **沿监管树向上传递失败**，由此**失败自己** |

**前三种选择的隐含意义（重要）**：

- **恢复** actor → 会**恢复其所有下属**；
- **重启**一个 actor → 也**必须重启其所有下属**；
- **终止**一个 actor → 会**终止其所有下属**。

> [!note] `preRestart` 钩子
> `Actor` 类的 **`preRestart` 钩子缺省行为是在重启前终止它的所有下属**，但**这个钩子可以被重写**；**对所有子 actor 的递归重启操作在这个钩子之后执行**。

**Decider 函数的特点**：

- 每个监管者配置了一个函数，把所有可能的**失败原因（异常）**翻译成上述四种选择之一。
- **这个函数并不将失败 actor 的标识作为输入** —— 看起来不够灵活（例如希望对不同下属应用不同策略）。
- **但监管是为了组建一个递归的失败处理结构**。**如果你试图在某一个层次做太多事情，这个层次会变得复杂并难以理解** → **推荐的方法是增加一个监管层次**。

- **Akka 实现的是"父监管"形式**：**Actor 只能被其它的 actor 创建**——**顶部的 actor 由库来提供**。

> [!warning] 系统消息与普通消息无序
> 监管相关的父子沟通**使用了特殊的系统消息及其固有的邮箱**，从而**和用户消息隔离开**。
> **监管相关的事件相对于普通的消息没有确定的顺序关系**。**一般情况下，用户不能影响正常消息和失败通知的顺序。**

##### 2.3.2 顶级监管者

一个 actor 系统在创建过程中**至少要启动三个 actor**：

```
      ↓------"root guardian"-----------↓
      ↓                                ↓
   user "guardian"              system "system guardian"
      ↑                                ↑
your actor hierarchy            your actor hierarchy
```

| 守护者 | 说明 |
|---|---|
| **`/user`：守护 Actor** | 所有**用户创建 actor 的父 actor**，打交道最多。**`system.actorOf()` 创建的都是其子 actor**。<br/>该守护者终止时，**系统中所有普通 actor 都将被关闭**。<br/>它的监管策略**决定了普通顶级 actor 如何被监督**，可用 **`akka.actor.guardian-supervisor-strategy`** 配置。<br/>**当这个守护者上升一个失败，根守护者的响应是终止该守护者，从而关闭整个 actor 系统** |
| **`/system`：系统守护者** | 目的：**实现正确的关闭顺序**——**日志要保持可用直到所有普通 actor 终止**（即使日志本身也是用 actor 实现的）。<br/>实现方法：**系统守护者观察 user 守护者**，并在收到 **`Terminated`** 消息时**初始化它自己的关闭过程**。<br/>顶级系统 actor 的监管策略：对收到的**除 `ActorInitializationException` 和 `ActorKilledException` 之外的所有 `Exception` 无限地执行重启**（这也将终止其所有子 actor）；**所有其他 `Throwable` 被上升** → **导致整个 actor 系统关闭** |
| **`/`：根守护者** | 所谓"顶级"actor 的祖父，监督所有在 Actor 路径的顶级作用域中定义的特殊 actor。<br/>使用**发现任何 `Exception` 就终止子 actor** 的 **`SupervisorStrategy.stoppingStrategy`** 策略。<br/>其他所有 `Throwable` 都会被上升……**但上升给谁？** 所有真实 actor 都有监管者，但**根守护者没有父 actor** → 使用一个**虚拟的 `ActorRef`**，在发现问题后**立即停掉其子 actor**，并**在根守护者完全终止之后（所有子 actor 递归停止）立即把 actor 系统的 `isTerminated` 置为 `true`** |

> [!note] 三个守护者的策略对比（必背表格）
> | 守护者 | 对 `Exception` | 对 `ActorInitializationException` / `ActorKilledException` | 对其他 `Throwable` |
> |---|---|---|---|
> | `/user`（可配置 `akka.actor.guardian-supervisor-strategy`） | 可配置 | — | 上升 → 根守护者终止它 → **关闭整个系统** |
> | `/system` | **无限重启**（会终止其所有子 actor） | **不重启** | **上升 → 关闭整个 actor 系统** |
> | `/`（根） | **终止子 actor**（`stoppingStrategy`） | — | 上升给**虚拟 ActorRef**（没有父 actor） |

##### 2.3.3 重启的含义

**失败原因的三分类**：

| 类别 | 说明 |
|---|---|
| a | 对收到的**特定消息的系统错误**（即**程序错误**） |
| b | 处理消息时**一些外部资源的（临时性）失败** |
| c | **actor 内部状态崩溃了** |

**核心推理**：

- **除非故障能被专门识别，否则第 c 类不能被排除** → **内部状态需要被清除**。
- 如果监管者确定**其他子 actor 或本身不会受到影响**（例如使用了**错误内核模式**的自恢复应用）→ **最好只重启这个孩子**。
- **具体实现**：建立**底层 Actor 类的新实例**，并**用新的 `ActorRef` 更换故障实例**。然后**新 actor 恢复处理其邮箱** ⇒ **该启动在 actor 外部是不可见的**。
- **但：在发生失败期间的消息不会被重新处理。**

**重启过程的 7 个步骤（严格顺序，必背）**：

```mermaid
flowchart TD
    1["1) actor 被挂起（不再处理正常消息直到恢复），并递归挂起其所有子actor"]
    2["2) 调用旧实例的 preRestart hook<br/>（缺省实现：向所有子actor发送终止请求并调用 postStop）"]
    3["3) 等待所有子actor终止（context.stop()）直到 preRestart 最终结束<br/>所有操作非阻塞；最后被杀掉的子actor的终止通知会影响下一步"]
    4["4) 再次调用原来提供的工厂生成 actor 的新实例"]
    5["5) 调用新实例的 postRestart 方法（默认调用 preStart）"]
    6["6) 对步骤3中没有被杀死的所有子actor发送重启请求<br/>（重启的actor遵循相同过程，从步骤2开始）"]
    7["7) 恢复这个actor"]
    1-->2-->3-->4-->5-->6-->7
```

##### 2.3.4 生命周期监控的含义

| 要点 | 说明 |
|---|---|
| 实现 | 监管 actor 通过收到 **`Terminated` 消息**实现生命周期监控；**默认行为是抛出一个 `DeathPactException`** |
| 开始监听 | **`ActorContext.watch(targetActorRef)`** |
| 停止监听 | **`ActorContext.unwatch(targetActorRef)`** |
| **何时特别有用** | 当**监管者不能简单地重启其子 actor，而必须终止它们**时（例如 **actor 初始化时发生错误**）。此时它应该**监控这些子 actor 并重新创建它们，或安排自己在稍后重试** |

#### 2.4 Actor引用, 路径与地址

##### 2.4.1 什么是Actor引用

- **Actor 引用是 `ActorRef` 的子类**，最重要的目的是**支持向它所代表的 actor 发送消息**。
- 获取途径：
  - 每个 actor 通过 **`self` 字段**访问自己的**标准（本地）引用**；
  - **在给其它 actor 发送的消息中也缺省包含这个引用**；
  - 在消息处理过程中，actor 可通过 **`sender()` 方法**访问**当前消息的发送者的引用**。

**按 actor 系统配置划分的引用类型**：

| 类型 | 说明 |
|---|---|
| **a. 纯本地 actor 引用** | 配置为**不使用网络功能**的 actor 系统中使用。**若通过网络连接传给远程 JVM，将不能正常工作** |
| **b. 本地 actor 引用** | 配置为**使用远程功能**的系统中使用，代表**同一个 JVM** 的 actor；为能在被发到其它节点时仍可达，**这些引用包含了协议和远程地址信息** |
| **c. 路由器用本地引用（子类）** | 用在 **routers**（混入 `Router` trait 的 actor）中。**逻辑结构与 b 相同，但发给它们的消息会被直接重定向到它的子 actor** |
| **d. 远程 actor 引用** | 代表可通过远程通讯访问的 actor；发消息时会**透明地序列化**并发送到别的 JVM |
| **e. 内部实现（永不使用）** | ① 有一个 actor 引用**并不表示任何 actor**，只是作为**根 actor 的伪监管者**存在；② 在 actor 创建设施启动之前运行的**第一个日志服务**——伪 actor 引用，**接收日志事件并直接显示到标准输出**，即 **`Logging.StandardOutLogger`** |

##### 2.4.2 什么是Actor路径

| 概念 | 说明 |
|---|---|
| 由来 | actor 以**严格的树形结构**创建 → 沿子到父的监管链一直到根，存在一条**唯一的 actor 名字序列**；可看作文件系统路径 → 称为"**路径**" |
| **符号链接** | 就像真正的文件系统，也存在"符号链接"——**一个 actor 也许能通过不同的路径被访问到**；除原始路径外，其它路径都涉及**对实际监管祖先链某部分路径的转换** |
| 结构 | **一个锚点**（标识 actor 系统）+ **各路径元素的连接**（从根监护者到指定 actor）；路径元素是路径经过的 actor 名字，以 **`/`** 分隔 |

**Actor 引用 vs 路径（核心区别，必背）**：

| 维度 | **ActorRef（引用）** | **ActorPath（路径）** |
|---|---|---|
| 指代 | 标明**一个 actor**（具体化身） | 表示**一个名称**，背后**可能有也可能没有真实的 actor** |
| 生命周期 | **与 actor 的生命周期匹配** | **本身不具有生命周期，永远不会失效** |
| 创建 | **不能在创建 actor 引用时不创建相应的 actor** | **可以创建一个 actor 路径而无需创建 actor** |
| 重建后 | 指向**老的化身**的引用**不适用于新的化身**；发给老引用的消息**不会**传递给新化身 | 相同路径可反复使用 |

**路径锚点示例**：

```
"akka://my-sys/user/service-a/worker1"                   // 纯本地
"akka.tcp://my-sys@host.example.com:5678/user/service-b" // 远程
```

> [!note] 传输协议
> **`akka.tcp` 是 Akka 2.2 及以上版本默认的远程传输方式**；其它方式可通过插件引入。**对使用 UDP 的远程主机可以使用 `akka.udp` 访问**。

##### 2.4.3 逻辑路径 vs 物理路径

| 路径 | 定义 |
|---|---|
| **逻辑路径** | 顺着 actor 的**父监管链**一直到根的**唯一路径**。与 actor 的**创建祖先关系完全吻合** |
| **物理路径** | 从 **actor 对象实际所在的 actor 系统的根**开始的路径 |

**为什么需要物理路径**：

- 基于配置的**远程部署**意味着 actor 可能在**另一台网络主机（另一个 actor 系统）**上被创建。
- 从根守护者穿过 actor 路径去找它**肯定需要访问网络，这是很昂贵的操作**。
- 因此每个 actor 同时还有一条物理路径。**与其它 actor 通信时使用物理路径作为发送方引用，能够让接收方直接回复到这个 actor 上，将路由延迟降到最小。**

> [!warning] 关键性质
> **物理路径决不会跨多个 actor 系统或跨 JVM。** ⇒ **如果一个 actor 有祖先被远程监管，则其逻辑路径（监管树）和物理路径（actor 部署）可能会分叉。**

##### 2.4.4 如何获得Actor引用

**两类方法**：**创建 actor** 或 **查找 actor**。后者又分两种：**通过具体 actor 路径创建引用**、**查询 actor 逻辑树**。

| 方式 | 说明 |
|---|---|
| **创建 Actor** | 每个 actor 都拥有到**它的父亲、它自己和它的子 actor** 的引用（通过 `ActorContext` 访问）；**`ActorContext.actorOf`** 展开 actor 树；这些引用**可以与消息一起发送给别的 actor**，以便**接收方直接回复** |
| **通过具体路径查找** | **`ActorSystem.actorSelection`** |

##### 2.4.5 绝对路径 vs 相对路径

- 除了 `ActorSystem.actorSelection`，还有 **`ActorContext.actorSelection`**（在任何 actor 实例中通过 **`context.actorSelection`** 访问）。
- 区别：**路径查找从当前 actor 开始**，而不是从 actor 树的根开始。**可以用 `..` 路径访问父 actor。**

```scala
// 向一个指定兄弟发送消息（相对路径）
context.actorSelection("../brother") ! msg
// 绝对路径也可以在 context 中使用
context.actorSelection("/user/serviceA") ! msg
// 通配符：把 msg 发给包括当前 actor 在内的所有兄弟
context.actorSelection("../*") ! msg
```

> [!note] 通配符规则
> 对 actor 路径的匹配**与 Unix shell 中支持的样式一样**：可用 **`*`（0 或多个）** 和 **`?`** 替换路径的一部分，组成对 **0 个或多个实际 actor** 的选择。
> 匹配结果**不是一个单一的 actor 引用** → 类型是 **`ActorSelection`**，**它不完全支持 `ActorRef` 的所有操作**。

##### 2.4.6 actorOf vs actorSelection vs actorFor

| 方法 | 语义 |
|---|---|
| **`actorOf`** | **永远只会创建一个新的 actor**；这个新 actor 是 `actorOf` 所调用上下文（任一 actor 或 actor 系统本身）的**直接子 actor** |
| **`actorSelection`** | **只会在消息送达后查找已经存在的 actor 集合**；**不会创建 actor，也不会在创建选择集合时验证 actor 是否存在** |
| **`actorFor`**（**已废弃**，被 `actorSelection` 取代） | 永远只是**查找到一个已存在的 actor**，不会创建新的 actor |

##### 2.4.7 Actor引用和路径相等性

| 要点 | 说明 |
|---|---|
| 相等条件 | 两个 actor 引用比较时，**若有相同的路径且指向同一个 actor 化身，则两者相等** |
| 不等的例子 | 指向**已终止** actor 的引用 ≠ 指向**相同路径但是另一个（重新创建）** actor 的引用 |
| **重启的特殊性** | **由于失败导致的 actor 重启，仍意味着它是同一个 actor 化身** ⇒ **重新启动对 `ActorRef` 消费者是不可见的** |
| 只关心身份不关心化身 | 若需跟踪一个集合中的 actor 引用而不关心具体化身 → **用 `ActorPath` 为键**（比较路径时**目标 actor 的标识符没有被用到**） |

##### 2.4.8 与远程部署之间的互操作

- 当一个 actor 创建子 actor 时，**actor 系统的部署者会决定新的 actor 是在同一个 JVM 还是在其它节点**。
- 若是后者：创建通过网络连接引到另一个 JVM（另一个 actor 系统）中进行。
- **远程系统会把新的 actor 放在一个专为这种场景保留的特殊路径下**；**新的 actor 的监管者将会是一个远程 actor 引用**（代表触发它创建动作的 actor）。

> [!warning] `context.parent` ≠ `context.path.parent`
> 这时 **`context.parent`（监管者引用）** 和 **`context.path.parent`（actor 路径上的父 actor）** 表示的 actor 是**不同的**。
> 然而，**在其监管者中查找这个 actor 的名称将会在远程节点上找到它，保持其逻辑结构**。

```
Actor System
akka.tcp://sys@A:2552                                    sys@B:2552
  LocalActorRef
     "user"
        ↑
        ↑
        ↑
  LocalActorRef <-----------routes to------------- RemoteActorRef
     "parent" <------------------------------|          "parent"
        ↑                                    |              ↑
        |    .children                       |----------    |  .parent
  RemoteActorRef ---------routes to--------------> LocalActorRef
     "child"                                              "child"

local path:            akka.tcp://sys@A:2552/user/parent/child
physical actor path:   akka.tcp://sys@B:2552/remote/sys@A:2552/user/parent/child
```

##### 2.4.9 路径中的地址部分用来做什么

- **在网络上传送 actor 引用时，是用它的路径来表示的。** ⇒ **路径必须包括能够用来向它所代表的 actor 发送消息的完整信息**。

##### 2.4.10 Actor路径的顶级作用域

| 路径 | 作用 |
|---|---|
| **`/`** | **根监管者**，所有其他 actor 都能通过它找到；**名字是 `/`** |
| **`/user`** | 所有**由用户创建的顶级 actor** 的监管者；**`ActorSystem.actorOf`** 创建的 actor 在其下 |
| **`/system`** | 所有**由系统创建的顶级 actor** 的监管者，如**日志监听器**，或**由配置指定在 actor 系统启动时自动部署的 actor** |
| **`/deadLetters`** | **死信 actor**；所有发往**已经终止或不存在的 actor** 的消息会被重定向到这里（**以尽最大努力为基础：即使在本地 JVM，消息也可能丢失**） |
| **`/temp`** | 所有**系统创建的短时 actor** 的监管者，例如 **`ActorRef.ask` 实现中用到的 actor** |
| **`/remote`** | **人造虚拟路径**，用来存放**所有其监管者是远程 actor 引用**的 actor |

> [!note] 设计哲学
> 为 actor 构建这样的名称空间源于一个**非常简单却核心的设计目标**：**在层次结构中的一切都是一个 actor，且所有的 actor 都以相同方式工作。**
> 这个强大的原则意味着**不需要记住额外的怪异模式**，它使整个系统**更加统一和一致**。

#### 2.5 Akka与Java内存模型

##### 2.5.1 JMM 基础

**Java内存模型（JMM）** 是一组基于 **"发生在先"（happens-before）** 关系的规则，限制：一个内存访问行为**何时必须**在另一个之前发生，以及反过来**何时能够不按顺序发生**。

两个例子：

| 规则 | 内容 |
|---|---|
| **监视器锁规则** | 对一个锁的**释放**先于所有后续对同一个锁的**获取** |
| **volatile 变量规则** | 对一个 `volatile` 变量的**写**操作先于所有对同一 `volatile` 变量的后续**读**操作 |

##### 2.5.2 Actors与Java内存模型

**两种让多个线程操作共享内存的途径**：

| 途径 | 风险 |
|---|---|
| ① 消息被发送到 actor | 大多数情况消息是不可变的；**但如果这条消息不是一个正确创建的不可变对象**，且**没有 happens-before 规则** → 接收方**有可能看到部分初始化的数据，甚至可能看到无中生有的数据** |
| ② actor 处理消息时改变了自己的内部状态，之后处理其它消息时又访问了这个状态 | **一条很重要的规则：使用 actor 模型时你无法保证，同一个线程会在处理不同的消息时使用同一个 actor** |

**Akka 保证的两条 happens-before 规则（必背）**：

| 规则 | 内容 |
|---|---|
| **① actor 发送规则** | **一条消息的发送动作先于同一个 actor 对同一条消息的接收** |
| **② actor 后续处理规则** | **一条消息的处理先于同一个 actor 的下一条消息处理** |

> [!note] 推论（极大简化并发编程）
> 这意味着**当这个 actor 处理下一个消息的时候，对 actor 的内部字段的改变是可见的** ⇒ **你的 actor 中的域不需要是 `volatile` 或同等可见性的**。
> **这两条规则都只应用于同一个 actor 实例。**

##### 2.5.3 Future与Java内存模型

- **一个 `Future` 的完成"先于"任何注册到它的回调函数的执行**。
- **建议不要在回调中捕捉（close over）非 final 的值**（Java 中称 `final`，Scala 中称 `val`）。
- **如果你一定要捕捉非 final 的域，则它们必须被标记为 `volatile`**，来让它的当前值对回调代码可见。

##### 2.5.4 STM与Java内存模型

- **事务性引用规则**：对一个**事务性引用**，在提交过程中**一次成功的写操作**先于所有对同一事务性引用的**后续读操作**发生。

##### 2.5.5 Actor与共享的可变状态

因为 Akka 运行在 JVM 上，还有其它规则要遵守。

```scala
class MyActor extends Actor {
  var state = ...
  def receive = {
    case _ =>
      // 错误的做法

      // 非常错误，共享可变状态，
      // 会让应用莫名其妙地崩溃
      Future { state = NewState }
      anotherActor ? message onSuccess { r => state = r }

      // 非常错误, 共享可变状态 bug
      // "发送者"是一个可变变量，随每个消息改变
      Future { expensiveCalculation(sender) }

      // 正确的做法

      // 非常安全， "self" 被闭包捕捉是安全的
      // 并且它是一个Actor引用, 是线程安全的
      Future { expensiveCalculation() } onComplete { f => self ! f.value.get }

      // 非常安全，我们捕捉了一个固定值
      // 并且它是一个Actor引用，是线程安全的
      val currentSender = sender
      Future { expensiveCalculation(currentSender) }
  }
}
```

| 写法 | 判定 | 原因 |
|---|---|---|
| `Future { state = NewState }` | ❌ 非常错误 | 共享可变状态 |
| `anotherActor ? message onSuccess { r => state = r }` | ❌ 非常错误 | 共享可变状态 |
| `Future { expensiveCalculation(sender) }` | ❌ 非常错误 | **`sender` 是一个可变变量，随每个消息改变** |
| `Future { ... } onComplete { f => self ! f.value.get }` | ✅ 安全 | **捕捉 `self` 是安全的**（`ActorRef` 线程安全） |
| `val currentSender = sender; Future { expensiveCalculation(currentSender) }` | ✅ 安全 | **捕捉了一个固定值** |

> [!warning] 最隐蔽的坑：`sender`
> `sender` **不是 val**，它**随每条消息变化**。把它直接放进 `Future`/回调闭包 = **读到一个已被改写的值**。
> **必须先 `val currentSender = sender` 再闭包捕捉**，或者干脆只捕捉 `self` 然后**把结果作为消息发回自己**。

> [!note] 原则
> **消息应当是不可变的**，这是为了**避开共享可变状态的陷阱**。

### 第3章 Actors（来源 B）

> [!abstract] 本章主线
> Actor 的**完整 API 手册**：创建（`Props`/`actorOf`/DI/`Inbox`）→ API → 生命周期 → DeathWatch → 启动/重启/终止 Hook → Actor Selection → 消息与不可变性 → 发送/Ask/转发/接收超时 → 终止。

#### 3.1 创建Actor

##### 3.1.1 定义一个Actor类

```scala
import akka.actor.Actor
import akka.actor.Props
import akka.event.Logging

class MyActor extends Actor {
  val log = Logging(context.system, this)
  def receive = {
    case "test" => log.info("received test")
    case _ => log.info("received unknow message")
  }
}
```

| 要点 | 说明 |
|---|---|
| 定义方式 | 继承 **`Actor`** 并实现 **`receive`** 方法 |
| `receive` 类型 | 一系列 `case` 语句，类型为 **`PartialFunction[Any, Unit]`**，用标准 Scala 模式匹配描述能处理哪些消息以及如何处理 |
| **消息循环是"完全的"** | 你需要提供模式匹配来**处理这个 actor 能够接受的所有消息**；**若希望处理未知消息，必须提供缺省 `case` 分支** |
| **未提供缺省分支的后果** | 会有一个 **`akka.actor.UnhandledMessage(message, sender, recipient)`** 被发布到 `ActorSystem` 的**事件流（EventStream）** 中 |

##### 3.1.2 Props

- **`Props` 是一个用来在创建 actor 时指定选项的配置类**；可看作**不可变的**，因此在创建包含相关部署信息的 actor 时（例如**使用哪一个调度器 dispatcher**）**可以自由共享**。

```scala
import akka.actor.Props

val props1 = Props[MyActor]                        // MyActor是上面定义的Actor的类名
val props2 = Props(new ActorWithArgs("arg"))
val props3 = Props(classOf[ActorWithArgs], "arg")
```

| 变量 | 说明 | 建议 |
|---|---|---|
| `props1` | 类型参数形式，不传构造参数 | ✅ |
| `props2` | 演示如何把**构造函数参数**传进去 | ⚠️ **只应在 actor 之外使用** |
| `props3` | 在**不关注上下文**的情况下传递构造函数参数 | ✅ |

> [!warning] 构造匹配检查
> 构造 `Props` 对象时**会检查是否存在匹配的构造函数**；**如果没有或存在多个匹配的构造函数，会导致 `IllegalArgumentException`**（原文写作 `IllegalArgumentEception`，为笔误）。

> [!warning] 危险写法：不要在另一个 actor 内使用 `Props(new MyActor)`
> ```scala
> // 因为它鼓励封闭作用域，在另一个actor中声明一个actor是非常危险的，会打破actor的封装
> // 永远不要将一个actor的this引用传进Props
> val props7 = Props(new MyActor)
> ```
> 原因：**鼓励封闭作用域** → 导致 **不可序列化的 `Props`** 和**可能的竞态条件**，**打破 actor 的封装**。

**推荐改进：在伴生对象中提供工厂方法**

```scala
object DemoActor {
  def props(magicNumber: Int): Props = Props(new DemoActor(magicNumber))
}

class DemoActor(magicNumber: Int) extends Actor {
  def receive = {
    case x: Int => sender() ! (x + magicNumber)
  }
}

class SomeOtherActor extends Actor {
  // Props(new DemoActor(42)) would not be safe
  context.actorOf(DemoActor.props(42), "demo")
  // ...
}
```

> [!note] 为什么伴生对象工厂是安全的
> 它避免了 `Props.apply(...)` 采用**"按名"（by-name）参数**的缺陷：**伴生对象的给定代码块中将不会保留包含作用域的引用**。同时还**让合适的 `Props` 尽可能接近 actor 的定义**。

##### 3.1.3 使用Props创建Actor

```scala
import akka.actor.ActorSystem

// ActorSystem is a heavy object: create only one per application
val system = ActorSystem("mySystem")
val myActor = system.actorOf(Props[MyActor], "myactor2")
```

| 用法 | 结果 |
|---|---|
| **`ActorSystem.actorOf`** | 创建**顶级 actor**，由 actor 系统提供的**守护 actor** 监管 |
| **`ActorContext.actorOf`** | 创建**该 actor 的子 actor** |

```scala
class FirstActor extends Actor {
   // 名称参数是可选的，名称不能为空，且不能以$开头，
   // 不过它可以包含URL编码字符（如空格用%20表示）。
   // 如果给定的名称已经被同一个父亲下的另一个子actor使用，则抛出 InvalidActorNameException。
  val child = context.actorOf(Props[MyActor], name = "myChild")
}
```

**命名规则汇总**：

| 规则 | 内容 |
|---|---|
| 可选性 | 名称参数**可选** |
| 非空 | **不能为空** |
| 首字符 | **不能以 `$` 开头** |
| 编码 | 可包含 **URL 编码字符**（空格 → `%20`） |
| 唯一性 | **同一父亲下重名 ⇒ `InvalidActorNameException`** |

**`actorOf` 返回什么**：

- 返回一个 **`ActorRef`** 实例——**actor 实例的句柄，并且是与之进行交互的唯一方法**。
- **`ActorRef` 是不可变的**，与其代表的 actor 有**一一对应关系**。
- **`ActorRef` 可序列化，并能通过网络传输** → 序列化后发到远程主机上使用，**跨网络仍代表在原始节点上相同的 actor**。
- **actor 在创建时会自动异步启动。**

> [!tip] 设计建议
> 推荐创建**包含子 actor、孙子等等的树形结构**，使之**符合应用的逻辑错误处理结构**。

##### 3.1.4 依赖注入

- 如果 actor 有带参数的构造函数，则这些参数也需要成为 `Props` 的一部分。
- **有些情况下必须使用工厂方法**——例如**实际构造函数的参数由依赖注入框架决定（与 Spring 集成时使用该方法）**。

```scala
import akka.actor.IndirectActorProducer

class DependencyInjector(applicationContext: AnyRef, beanName: String)
  extends IndirectActorProducer {

  override def actorClass = classOf[Actor]
  override def produce =
    // obtain fresh Actor instance from DI framework ...
}

val actorRef = system.actorOf(
  Props(classOf[DependencyInjector], applicationContext, "hello"),
  "helloBean")
```

> [!warning] 原文笔误
> 语料中导入写作 `mport akka.actor.IndirectActorProducer`（缺首字母 `i`），应为 **`import`**。按原文保留并标注。

##### 3.1.5 收件箱（Inbox）

**为什么需要 `Inbox`**：在 actor 外编写与 actor 交互的代码时，`ask` 模式可作为方案，**但有两件事它不能做**：

1. **接收多个答复**（例如将 `ActorRef` 订阅到一个通知服务）；
2. **查看其他 actor 的生命周期**。

**示例 1：收件箱收发消息（Java）**

```java
import akka.actor.UntypedActor;

public class MyActor extends UntypedActor {

    private int x;
    private int y;

    public MyActor(int x, int y) {
        this.x = x;
        this.y = y;
    }

    @Override
    public void onReceive(Object message) throws Exception {
        System.out.println("message=" + message);
        int result = x + y;
        this.getSender().tell(result, this.getSelf());
        this.getContext().stop(this.getSelf());
    }
}

public class InboxDemo {
    public static void main(String args[]) {
        ActorSystem system = ActorSystem.create("myActorSystem");
        Inbox inbox = Inbox.create(system);
        ActorRef cal = system.actorOf(Props.create(MyActor.class, 5, 7), "myActor");
        inbox.send(cal, "hello world!");
        Integer result = (Integer) inbox.receive((FiniteDuration) Duration.create(1, TimeUnit.SECONDS));
        System.out.println("result=" + result);
    }
}
```

- **有一个从收件箱到 actor 引用的隐式转换** ⇒ 本例中**发送者引用将成为收件箱隐藏的 actor**，这就允许了**收件箱收到回应**。

**示例 2：监控 actor（Java）**

```java
import akka.actor.ActorRef;
import akka.actor.ActorSystem;
import akka.actor.Inbox;
import akka.actor.Props;
import akka.actor.Terminated;
import scala.concurrent.duration.Duration;
import scala.concurrent.duration.FiniteDuration;

import java.util.concurrent.TimeUnit;

public class InboxWatchDemo {

    public static void main(String args[]) {
        ActorSystem system = ActorSystem.create("myActorSystem");
        Inbox inbox = Inbox.create(system);
        ActorRef cal = system.actorOf(Props.create(MyActor.class, 5, 7), "myActor");
        inbox.watch(cal);
        cal.tell("good afternoon", ActorRef.noSender()); //这个消息没有发送者
        Terminated terminated = (Terminated) inbox.receive((FiniteDuration) Duration.create(1, TimeUnit.SECONDS));
        System.out.println(terminated.toString());
        System.out.println(terminated.getActor().path());//actor path = akka://myActorSystem/user/myActor
    }
}
```

| 要点 | 说明 |
|---|---|
| `Inbox.create(system)` | 创建收件箱 |
| `inbox.send(cal, msg)` | 发送消息，**发送者引用 = 收件箱隐藏的 actor** |
| `inbox.receive(duration)` | 同步等待接收（本例超时 **1 秒**） |
| `inbox.watch(cal)` | 监控 actor 生命周期 |
| **`ActorRef.noSender()`** | 表示**这个消息没有发送者** |
| 路径输出 | `akka://myActorSystem/user/myActor` |

#### 3.2 Actor API

- **`Actor` trait 只定义了一个抽象方法**，就是 `receive`，用来实现 actor 的行为。
- 另外它还包括：

| 成员 | 说明 |
|---|---|
| **`self`** | 代表**本 actor** 的 `ActorRef` |
| **`sender`** | 代表**最近收到消息的发送 actor**，通常用于消息回应 |
| **`supervisorStrategy`** | 用户可**重写**它来定义**对子 actor 的监管策略** |
| **`context`** | 暴露 actor 和当前消息的上下文信息 |

**`context` 暴露的信息**：

| 信息 | 说明 |
|---|---|
| 工厂方法 | **`actorOf`**（用于创建子 actor） |
| 系统 | actor 所属的系统 |
| 父监管者 | — |
| 子 actor | 所监管的子 actor |
| 生命周期监控 | — |
| **hotswap 行为栈** | 见 **Become/Unbecome** |

```scala
class FirstActor extends Actor {
  import context._
  val myActor = actorOf(Props[MyActor], name = "myactor")
  def receive = {
    case x => myActor ! x
  }
}
```

> [!tip] 可以 `import context._`
> 这样可以**避免总加上 `context.` 前缀**（呼应来源 A 的 2.4.4）。

**可重写的生命周期 hook（默认实现）**：

```scala
def preStart(): Unit = ()

def postStop(): Unit = ()

def preRestart(reason: Throwable, message: Option[Any]): Unit = {
  context.children foreach { child ⇒
    context.unwatch(child)
    context.stop(child)
  }
  postStop()
}

def postRestart(reason: Throwable): Unit = {
  preStart()
}
```

#### 3.3 Actor生命周期

| # | 要点 |
|---|---|
| ① | actor 系统中的**路径代表一个"地方"**，这里可能会被**活着的 actor** 占据。**最初（除了系统初始化 actor）路径都是空的** |
| ② | 调用 `actorOf()` 时，它将为指定路径分配**根据传入 `Props` 创建的一个 actor 化身（incarnation）** |
| ③ | **actor 化身 = 路径 + 一个 UID 标识**。**重新启动只会替换由 `Props` 定义的 Actor 实例，但不会替换化身 ⇒ UID 保持不变** |
| ④ | actor 停止时，**其化身的生命周期结束** → 相关生命周期事件被调用，**监视该 actor 的 actor 都会获得终止通知** |
| ⑤ | 化身停止后，**路径可以重复使用**，通过 `actorOf()` 创建新 actor。**除 UID 不同外，新化身与老化身是相同的** |
| ⑥ | **`ActorRef` 始终表示化身（路径 + UID），而不只是一个给定的路径** ⇒ **指向老化身的 `ActorRef` 不会指向新的化身** |
| ⑦ | **`ActorSelection` 指向路径（或多个路径，若用了通配符），且完全不关注有没有化身占据它** ⇒ **`ActorSelection` 不能被监视** |

**如何从 `ActorSelection` 拿到当前化身的 `ActorRef`**：

| 方法 | 说明 |
|---|---|
| **`Identify` 消息** | 向该 `ActorSelection` 发送 `Identify`，**若收到 `ActorIdentity` 回应，则正确的引用就包含其中** |
| **`resolveOne` 方法** | 返回一个**包含匹配 `ActorRef` 的 `Future`** |

#### 3.4 使用DeathWatch进行生命周期监控

```scala
import akka.actor.{ Actor, Props, Terminated }

class WatchActor extends Actor {
  val child = context.actorOf(Props.empty, "child")
  context.watch(child) // <-- this is the only call needed for registration
  var lastSender = system.deadLetters

  def receive = {
    case "kill" => context.stop(child); lastSender = sender()
    case Terminated(`child`) => lastSender ! "finished"
  }
}
```

- 为了在**其它 actor 终止时**（即**永久停止**，而不是**临时的失败和重启**）收到通知，actor 可以把自己注册为**其它 actor 终止时所发布的 `Terminated` 消息的接收者**。
- 该服务由 actor 系统的 **`DeathWatch`** 组件提供。

| 要点 | 说明 |
|---|---|
| **注册只需一行** | `context.watch(child)` |
| **顺序无关** | **`Terminated` 消息的产生与注册和终止行为所发生的顺序无关**。特别地，**即使在注册时被观察的 actor 已经终止了，监视 actor 仍会收到一个 `Terminated` 消息** |
| **不保证有且只有一个** | 若被监控 actor 已生成消息并入队，**在这个消息被处理之前又发生了另一次注册**，则**会有第二个消息进入队列**（因为对已终止 actor 的监控注册操作会**立刻**导致 `Terminated` 产生） |
| 取消监控 | **`context.unwatch(target)`**。**即使 `Terminated` 已加入邮箱，该操作仍有效**；一旦调用 `unwatch`，被观察 actor 的 `Terminated` 消息**都不会再被处理** |

> [!warning] 易错点：`Terminated` 可能重复
> 别假设"只会收到一次 `Terminated`"。**幂等处理**是关键。

#### 3.5 启动Hook

| 要点 | 说明 |
|---|---|
| 时机 | actor 启动后，**`preStart` 方法会被立即执行** |
| 首次创建 | 在 actor **第一次创建时**将调用此方法 |
| **重启期间** | 它被 **`postRestart` 的默认实现**调用 ⇒ 通过重写该方法，你可以**选择是仅仅在初始化该 actor 时调用一次，还是为每次重新启动都调用** |
| **构造函数** | actor **构造函数中的初始化代码将在每个 actor 实例创建时被调用**，**这也发生在每次重启时** |

> [!note] 三处初始化点的区别（必背）
> | 位置 | 首次创建 | 每次重启 |
> |---|---|---|
> | **构造函数体** | ✅ | ✅ |
> | **`preStart()`** | ✅ | ✅（因为 `postRestart` 默认调用 `preStart`） |
> | **重写 `postRestart` 后不调 `preStart`** | ✅ | ❌ |

#### 3.6 重启Hook

**重启流程**：

1. **调用 `preRestart`**：包含**导致重启的异常**以及**触发异常的消息**。
   - **如果重启并不是因为消息处理而发生的，则所携带的消息为 `None`** —— 例如：**当一个监管者没有处理某个异常继而被其监管者重启时**，或者**因其兄弟节点的失败导致的重启**。
   - **如果消息可用，则消息的发送者通常也可用**。
   - **这个方法是完成清理、准备移交给新 actor 实例的最佳位置**。其**缺省实现是终止所有子 actor 并调用 `postStop`**。
2. **最初调用 `actorOf` 的工厂将被用来创建新的实例。**
3. **调用新实例的 `postRestart`**，携带**导致重启的异常信息**。**默认实现中，`preStart` 被调用**，就像一个正常的启动一样。

> [!warning] 易错点：重启不影响邮箱
> **actor 的重启只会替换掉原来的 actor 对象；重启不影响邮箱的内容** ⇒ **对消息的处理将在 `postRestart` hook 返回后继续**。
> **触发异常的消息不会被重新接收。**
> **在 actor 重启过程中，所有发送到该 actor 的消息将象平常一样被放进邮箱队列中。**

#### 3.7 终止Hook

- 一个 Actor 终止后，其 **`postStop` hook** 将被调用，可以用来**取消该 actor 在其它服务中的注册**。
- **这个 hook 保证在该 actor 的消息队列被禁止后才运行**，**之后发给该 actor 的消息将被重定向到 `ActorSystem` 的 `deadLetters` 中**。

#### 3.8 通过Actor Selection定位Actor

- 每个 actor 拥有一个**唯一的逻辑路径**（从 actor 系统的根开始的父子链）；还拥有一个**物理路径**——**如果监管链包含有远程监管者，此路径可能会与逻辑路径不同**。
- 用途：在系统中查找 actor（例如**收到远程消息时查找收件者**）；更直接的用处是 **actor 可以通过指定绝对或相对路径（逻辑的或物理的）来查找其它 actor**，并随结果获取一个 **`ActorSelection`**。

```scala
// 绝对路径
context.actorSelection("/user/serviceA/aggregator")
// 相对路径
context.actorSelection("../joe")
// 通配符广播
context.actorSelection("../*")
context.actorSelection("/user/serviceB/worker*")
// 远程
context.actorSelection("akka.tcp://app@otherhost:1234/user/serviceB")
```

**路径解析规则**：

| 规则 | 说明 |
|---|---|
| URI | 指定的路径被解析为一个 **`java.net.URI`**，以 **`/`** 分隔成路径段 |
| 以 `/` 开始 | **绝对路径**，从**根监管者（`/user` 的父亲）**开始查找 |
| 不以 `/` 开始 | 从**当前 actor** 开始 |
| `..` | 找到当前所遍历到的 actor 的**上一级**；否则向下一级寻找**具有该名字的子 actor** |
| **`..` 的语义** | **actor 路径中的 `..` 总是表示逻辑结构，即其监管者** |
| 广播 | 消息可通过 `ActorSelection` 发送，**投递每条消息时 `ActorSelection` 的路径都会被查找**；**如果 selection 不匹配任何 actor，消息将被丢弃** |

**用 `Identify` / `ActorIdentity` 取得 `ActorRef`**：

```scala
import akka.actor.{ Actor, Props, Identify, ActorIdentity, Terminated }

class Follower extends Actor {
  val identifyId = 1
  context.actorSelection("/user/another") ! Identify(identifyId)

  def receive = {
    case ActorIdentity(`identifyId`, Some(ref)) =>
      context.watch(ref)
      context.become(active(ref))
    case ActorIdentity(`identifyId`, None) => context.stop(self)

  }

  def active(another: ActorRef): Actor.Receive = {
    case Terminated(`another`) => context.stop(self)
  }
}
```

| 要点 | 说明 |
|---|---|
| `Identify` | **内置的 `Identify` 消息，所有 actor 会理解它并自动返回一个包含 `ActorRef` 的 `ActorIdentity` 消息** |
| 否定结果 | 该消息被遍历到的 actor **特殊处理**为：若**一个不含通配符的路径没有对应的活动 actor**，则生成**否定结果** |
| **不保证送达** | **这并不意味着应答消息有到达保证，它仍然是一个普通的消息** |
| `resolveOne` | 存在这样的 actor 时返回**包含匹配 `ActorRef` 的 `Future`**；若不存在或识别未在指定时间内完成 → **以 `akka.actor.ActorNotFound` 失败告终** |

#### 3.9 消息与不可变性

- **消息可以是任何类型的对象，但必须是不可变的。**
- **（目前）Scala 还无法强制不可变性，所以这一点必须作为约定。**
- **`String`、`Int`、`Boolean` 这些原始类型总是不可变的。**
- 除它们以外，**推荐的做法是使用 Scala `case class`**：它们是不可变的（**如果你不专门暴露状态的话**），并与接收侧的**模式匹配**配合得非常好。

```scala
// define the case class
case class Register(user: User)

// create a new case class message
val message = Register(user)
```

#### 3.10 发送消息

**两种方式**：

| 操作符 | 名称 | 语义 |
|---|---|---|
| **`!`** | **tell** / "fire-and-forget" | **异步发送一个消息并立即返回** |
| **`?`** | **ask** | 异步发送一条消息并**返回一个 `Future`** 代表一个可能的回应 |

> [!warning] 顺序保证的边界
> **对每一个消息发送者，分别有消息顺序保证。**（呼应来源 A 的 5.1：同一发送者有序，不同发送者之间无序。）

#### 3.11 Tell: Fire-forget

```scala
actorRef ! message
```

- **这是发送消息的推荐方式。不会阻塞地等待消息。它拥有最好的并发性和可扩展性。**
- **如果是在一个 Actor 中调用**，那么**发送方的 actor 引用会被隐式地作为消息的 `sender(): ActorRef` 成员一起发送**；目的 actor 可以用 **`sender() ! replyMsg`** 回应。
- **如果不是从 Actor 实例发送的，`sender` 成员缺省为 `deadLetters` actor 引用。**

#### 3.12 Ask: Send-And-Receive-Future

> [!note] `ask` 不是 `ActorRef` 的方法
> **ask 模式既包含 actor 也包含 future，所以它是一种"使用模式"，而不是 `ActorRef` 的方法。**

```scala
import akka.pattern.{ ask, pipe }
import system.dispatcher // The ExecutionContext that will be used
case class Result(x: Int, s: String, d: Double)
case object Request

implicit val timeout = Timeout(5 seconds) // needed for `?` below

val f: Future[Result] =
  for {
    x <- ask(actorA, Request).mapTo[Int] // call pattern directly
    s <- (actorB ask Request).mapTo[String] // call by implicit conversion
    d <- (actorC ? Request).mapTo[Double] // call by symbolic name
  } yield Result(x, s, d)

f pipeTo actorD // .. or ..
pipe(f) to actorD
```

| 要点 | 说明 |
|---|---|
| 三种等价写法 | `ask(actorA, Request)` / `actorB ask Request`（隐式转换）/ `actorC ? Request`（符号名） |
| **完全非阻塞** | `ask` 产生 `Future`，三个 `Future` 通过 **for 语法**组合成一个新 future，再用 **`pipeTo`** 在其上安装 `onComplete` 处理器，把收集到的 `Result` 发给另一个 actor |
| **如何填充 Future** | 接收方**必须通过 `sender() ! reply` 发送回应**来为返回的 `Future` 填充数据 |
| **内部 actor** | **ask 操作包括创建一个内部 actor 来处理回应**，**必须为这个内部 actor 指定一个超时期限，并且过期销毁该内部 actor 以防止内存泄露** |
| **异常完成** | 要以异常来完成 future，你**需要发送一个 `Failure` 消息给发送方**。**这个操作不会在 actor 处理消息发生异常时自动完成** |

```scala
try {
  val result = operation()
  sender() ! result
} catch {
  case e: Exception =>
    sender() ! akka.actor.Status.Failure(e)
    throw e
}
```

**超时设置**：

```scala
import akka.util.duration._
import akka.pattern.ask
val future = myActor.ask("hello")(5 seconds)
```

> [!warning] 两个必须记住的后果
> 1. **如果 actor 没有完成 future，它会在超时时限到来时过期，以 `AskTimeoutException` 结束。**
> 2. **异常不会自动传播**——必须**手动 `sender() ! Status.Failure(e)`**，否则对端只会等到超时。

#### 3.13 转发消息

- 你可以将消息**从一个 actor 转发给另一个**。虽然经过了一个"**中间人**"，但**最初的发送者地址/引用将保持不变**。
- **适用场景**：实现类似**路由器、负载均衡器、复制器**等功能的 actor 时。

```scala
myActor.forward(message)
```

> [!note] `forward` vs `!`
> `forward` 保留**原始 sender**；`!` 会把**当前 actor** 变成 sender。**做代理/路由时必须用 `forward`**，否则回应会回到中间人手上。

#### 3.14 接收超时

- **`ActorContext` 的 `setReceiveTimeout`** 定义一个**不活动时间**，到达后触发一个 **`ReceiveTimeout` 消息**的发送。
- 当指定超时时，**接收函数应该能够处理 `akka.actor.ReceiveTimeout` 消息**。
- **最低支持的超时是 1 毫秒。**

```scala
import akka.actor.ReceiveTimeout
import scala.concurrent.duration._
class MyActor extends Actor {
  // To set an initial delay
  context.setReceiveTimeout(30 milliseconds)
  def receive = {
    case "Hello" =>
      // To set in a response to a message
      context.setReceiveTimeout(100 milliseconds)
    case ReceiveTimeout =>
      // To turn it off
      context.setReceiveTimeout(Duration.Undefined)
      throw new RuntimeException("Receive timed out")
  }
}
```

| 要点 | 说明 |
|---|---|
| **持续有效** | 一旦设置，**接收超时将一直有效（即继续在空闲期后重发）** |
| **关闭方式** | 传入 **`Duration.Undefined`** |
| **不精确** | 接收超时引发的 `ReceiveTimeout` **可能在另一条消息后加入队列** ⇒ **不能保证收到的接收超时必须与设置的空闲时间长度一致** |

#### 3.15 终止Actor

```scala
// 通常 context 用来终止子 actor，而 system 用来终止顶级 actor
```

| # | 要点 |
|---|---|
| ① | 通过调用 **`ActorRefFactory`（即 `ActorContext` 或 `ActorSystem`）的 `stop` 方法**终止 actor。**实际的终止操作是异步执行的，即 `stop` 可能在 actor 被终止之前返回** |
| ② | **如果当前有正在处理的消息，对该消息的处理将在 actor 被终止之前完成**，但是**邮箱中的后续消息将不会被处理**。缺省这些消息会被送到 `ActorSystem` 的 **`deadLetters`** 中（**但这取决于邮箱的实现**） |
| ③ | **两步终止**：先**挂起对邮箱的处理**，并向**所有子 actor 发送终止命令** → 处理来自子 actor 的终止消息**直到所有子 actor 都完成终止** → **最后终止自己**（调用 `postStop`，清空邮箱，向 `DeathWatch` 发布 `Terminated`，通知其监管者） |
| ④ | 该过程保证 actor 系统中的**子树以一种有序的方式终止**，将终止命令传播到**叶子结点**并**收集它们回送的确认消息**给被终止的监管者 |
| ⑤ | **如果其中某个 actor 没有响应**（即**由于处理消息用了太长时间以至于没有收到终止命令**），**整个过程将会被阻塞** |
| ⑥ | **`ActorSystem.shutdown()`** 被调用时，**系统根监管 actor 会被终止**，以上过程保证整个系统的正确终止 |
| ⑦ | **`postStop()` hook 是在 actor 被完全终止以后调用的**，用于清理资源 |

> [!warning] 三个高频坑
> 1. **不能马上复用刚终止的子 actor 的名字** —— 由于终止是异步的，这会导致 **`InvalidActorNameException`**。
>    **正确做法**：**`watch()` 正在终止的 actor，并在 `Terminated` 最终到达后作为回应创建它的替代者**。
> 2. **可以用 `PoisonPill` 优雅停止**：发送 **`akka.actor.PoisonPill`** 消息，**这个消息处理完成后 actor 会被终止**。
>    **`PoisonPill` 与普通消息一样被放进队列 ⇒ 会在已经入队列的其它消息之后被执行。**
> 3. **某个子 actor 卡住会阻塞整棵子树的终止**。

---

## 双来源交叉对照

> [!info] 同一件事，两种讲法（复习时对照看）
> | 主题 | 来源 A（模式向） | 来源 B（API 向） |
> |---|---|---|
> | 获取引用 | 1.4 四种方式：初始/父子/赠予/介绍 | 2.4.4 两类：创建 / 查找（具体路径 + 逻辑树） |
> | 查找 | `system.actorSelection("/user/*")` 广播，**比 ActorRef 慢** | 2.4.5 相对路径 `../brother`、通配符 `*`/`?`、2.4.6 `actorOf` vs `actorSelection` vs `actorFor`（废弃） |
> | 引用/路径 | 2.8 ActorRef 会因重启而变，路径不变 | 2.4.2 **引用 vs 路径的本质差异**；3.3 **化身 = 路径 + UID** |
> | 监督/监管 | 2.5 `OneForOneStrategy` / `AllForOneStrategy` + Decider | 2.3.1 四选择（恢复/重启/停止/升级）+ 2.3.2 三个顶级守护者 |
> | 重启语义 | — | 2.3.3 **重启 7 步**；3.6 **重启不影响邮箱，触发异常的消息不会重处理** |
> | 行为切换 | 2.4.3 `become`/`unbecome` + `discardOld` 栈 | 3.2 `context` 暴露 **hotswap 行为栈** |
> | 邮箱 | 4.1 消息缓存 = FIFO 队列；1.2 无锁 | 2.2.4 **Akka 不扫描邮箱**，队首消息必须被当前行为处理 |
> | 顺序保证 | 5.1 同发送者有序、异发送者无序 | 3.10 **对每一个消息发送者，分别有消息顺序保证** |
> | 死信 | 5 章 ⑤ 死信通道 | 2.2.7 死信邮箱 + 2.4.10 `/deadLetters` 顶级作用域 |
> | 发布订阅 | 5.2/5.3 `EventBus` + `system.eventStream` | 3.1.1 `UnhandledMessage` 发布到 `EventStream` |
> | 停止 | 2.3.6 `shutdown()` / `stop(actorRef)`（内部阻塞） | 3.15 两步终止 + `PoisonPill` + 名字复用陷阱 |

## 未纳入源文件

> [!warning] 本次语料未覆盖的章节（原书存在但语料中没有，笔记不做补写）
> | 来源 | 缺失章节 | 说明 |
> |---|---|---|
> | 来源 A（《Actor模型和企业级软件》） | **第 3 章**（编号缺）、第 6 章及以后 | 语料只给了第 1、2、4、5 章；第 3 章标题在语料清单中亦未出现 |
> | 来源 A | 5.4 数据类型通道**正文** | 该节只有标题无正文，已在 5.4 标注"原文缺失" |
> | 来源 B（《Akka 实战》） | **第 4 章及以后** | 语料只给了第 1、2、3 章 |
> | 来源 B | 2.4.10 之后的"调度器 dispatcher / 邮箱类型 / 路由器（非集群）" | 第 2 章语料在 2.5 之后结束 |

> [!info] 说明
> 本笔记为**合并组交付形态**，已覆盖调度清单中的全部 7 个成员文件，无遗漏。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Actor 收到消息后能做的**三件事**是什么？它们的**顺序**如何？（提示：无先后、可并行）
> 2. Actor 系统/对象的 **6 个基本特点**逐条背出来；Akka 的**扩展特点**有哪些？
> 3. **阿姆达尔定律**例题：单核 20 小时、1 小时不可并行、19 小时可并行 → 加速上限是多少？公式怎么写？
> 4. Actor 为什么是**有限状态机**？（答到"缓存操作数量有限"这一层）
> 5. 获得 Actor 引用的**四种方式**是什么？
> 6. Scala 中 `val` / `var` / 裸构造器参数三者在**字段生成与访问器**上的区别？
> 7. 伴生对象存在的根本原因是什么？（Scala 无静态方法）`DefaultCatalog()` 到底调用了什么？
> 8. `system.actorOf` 与 `context.actorOf` 的区别？为什么**不该**在 `user` 守护对象下塞无数子 Actor？
> 9. `ActorRef` vs `ActorSelection`：速度、广播、可靠性、重启后的行为差异。
> 10. Actor 生命周期**四个钩子**的调用时机与"是否建议重写"。
> 11. `become` 的第二个参数 `discardOld` 为 `false` 时会不会内存泄漏？为什么？
> 12. 默认监督策略对 `ActorInitializationException` / `ActorKilledException` / `Exception` / 其他 `Throwable` 分别怎么处理？
> 13. **`Resume` 与 `Restart` 的本质区别**是什么？
> 14. `OneForOneStrategy` 与 `AllForOneStrategy` 的选型口诀？
> 15. 启用 Akka 远程处理的**最小 `application.conf`**（provider / enabled-transports / 默认端口）。
> 16. 远程 Actor 在目标系统里落在哪个**伪守护者**路径下？写出示例完整路径并解释每一段。
> 17. `deployment { /riskManager1/* { remote = ... } }` 中通配符 `*` 的语义？
> 18. 集群四件套（单例/分片/客户端/路由器）各自解决什么问题？
> 19. 种子节点**三原则**；Gossip 消息为什么要保证优先级？
> 20. 六种集群事件中，`UnreachableMember` 与 `MemberRemoved` 的关系？`ReachableMember` 何时出现？
> 21. 集群分片中 `ShardCoordinator` 与 `ShardRegion` 的分工；**分片能否解决负载不均**？
> 22. `ClusterClient.Send` / `SendToAll` / `Publish` 分别对应哪种注册方式？
> 23. 一致性散列分组路由器为什么**必须**用 `ConsistentHashableEnvelope`？
> 24. 消息通道 **9 种类型**逐条说出；其中"确保送达机制"的默认语义是什么？
> 25. 点对点通道的**顺序保证边界**（同一发送者 vs 不同发送者）。
> 26. 为什么**必须等远程 Actor 创建完毕后**才能把 `RemoteActorRef` 赠予第三方？怎么解决？
> 27. Akka 的**两大 happens-before 规则**是什么？actor 的域为什么**不需要 volatile**？
> 28. 在闭包里直接用 `sender` 为什么是错的？两种正确写法是什么？
> 29. **`Props(new MyActor)` 写在 actor 内部为什么危险**？正确写法是什么？
> 30. actor 命名规则的**四条**（可选、非空、不以 `$` 开头、同父下唯一 → 抛什么异常）？
> 31. **化身（incarnation）= 路径 + UID**；重启是否改变 UID？停止后重建呢？
> 32. `ActorSelection` 为什么**不能被 watch**？如何拿到它的 `ActorRef`？
> 33. `Terminated` 消息**是否保证只收到一次**？为什么？
> 34. **重启是否清空邮箱**？触发异常的那条消息会不会被重新处理？
> 35. `ask` 为什么**必须设超时**？异常如何传给对端？不传会怎样？
> 36. `forward` 与 `!` 在 sender 上的区别？什么时候必须用 `forward`？
> 37. 接收超时的**最低值**、如何关闭、为什么"不精确"？
> 38. 终止 Actor 的**两步过程**；`PoisonPill` 的执行时机；刚 stop 的子 actor 名字能否立即复用？
> 39. 三个顶级守护者 `/user` `/system` `/` 各自的**监管策略**差异。
> 40. `context.parent` 与 `context.path.parent` 在什么情况下**不同**？给出示例路径。
> 41. Akka 邮箱**不支持选择性接收**，这条限制带来的后果是什么？
> 42. 阻塞调用的**四条正确处置建议**；为什么"直接包进 Future"不够？

## 相关笔记

- **Actor模型**
- **ActorSystem**
- **位置透明性**
- **阿姆达尔定律**
- **Gossip协议**
- [[ZooKeeper]]
- **Future**
- **Java内存模型**
- [[Scala]]
- **响应式编程**
- [[分布式系统]]
- **消息中间件**
- **一致性哈希**
- [[Spark]]

