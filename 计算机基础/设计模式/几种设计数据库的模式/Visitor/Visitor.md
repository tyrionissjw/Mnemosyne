---
title: Visitor
source: "corpus\\a93f50f5a5ce0b4c.txt; corpus\\a0e0da174208f0d4.txt; corpus\\b924d601dbdaeb23.txt; corpus\\aa3527a9808c7be7.txt; corpus\\eb4666d9d4977ef9.txt; corpus\\f6f82a99d08e0c19.txt; corpus\\82c9352b14012e78.txt; corpus\\f81f6afb11c4ade8.txt"
author: ""
tags:
  - 设计模式
  - 设计模式/行为型
  - 访问者模式
  - 计算机基础
  - Java
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 5827
---

# Visitor

> [!abstract] 这一组源码解决什么问题
> **问题**：已有一个类层次结构 `Moderm`（调制解调器），现在要**给它增加一个新能力**——"**让这个 Moderm 在 Unix 下工作**"，且**每个子类的实现方式都不同**。
> 如果直接往 `Moderm` 接口里加 `configureForUnix()`，那么每来一个操作系统（Unix / Windows / Linux / …）就要改一次接口 → **`Moderm` 永远无法关闭**（源码注释原话）。
>
> **解法：访问者模式（Visitor）** —— 用**访问者子类**来**替代**"往 Node 层次里加新方法"。核心机制是**双重分发（double dispatch）**：`accept` 一次 + `visit` 一次，两次分发构成一个 **Moderm 类型 × OS 类型** 的**功能矩阵**。
>
> 本目录实际上实现了**两个版本**：
> - **标准 Visitor**（`Moderm` / `ModermNode` / `ModermVisitor` + `UnixModermConfiguration`）—— **`Main` 里真正跑的就是这一套**；
> - **Acyclic Visitor（无环访问者）**（`AModermVistor` / `*AcyclicVisitor` / `A*ModermNode` / `AUnixModermConfiguration`）—— 用来**解决标准 Visitor 的依赖环问题**，但**在 `Main` 里一次都没被调用**。

> [!warning] 缺失源码 + 目录名偏差 + 满屏笔误（先看清再读代码）
> 1. **`AModermVistor.java` 未提供源文件** —— 但 `AUnixModermConfiguration`、`AHayezModermNode`、`AZoomModermNode`、`AErnleModermNode` 四处都 `implements AModermVistor` / 用它作 `accept` 的形参 → **这 4 个文件无法编译**。
>    据 `Main.java` 注释第 ① 条推断，它是**退化（degenerate）接口**，即 **没有任何方法**的空接口：`public interface AModermVistor { }`（**推断，非原文**）。
> 2. **目录名叫「几种设计数据库的模式」，但本例讲的是调制解调器（Modem）配置** —— 与数据库设计**毫无关系**。目录名偏差，如实标注。
> 3. **源码里有一串拼写笔误**（全部原样保留，不替它改）：
>    - **`Moderm`** → 应为 **`Modem`**（调制解调器），**出现 20+ 次**；
>    - **`Vistor`** → 应为 **`Visitor`**（`ModermVisitor` 拼对了，但 `AModermVistor` 拼错了）；
>    - **`Hayez`** → 应为 **`Hayes`**（贺氏，著名的 Hayes 调制解调器厂商）；
>    - **`Ernle`** → 疑为 **`Ernie`** 或某个厂商名，无法确认。
>    这些**一致地错**，所以类之间互相引用能编译通过。

---

## 一、源码清单与角色对照

| 源文件 | 版本 | 模式角色 | 内容 |
|---|---|---|---|
| `Moderm.java` | 标准 | **被访问层次的基础接口**（改造前） | `Moderm`：`dial()` / `send()`；另含 3 个空实现的 `HayezModerm` / `ZoomModerm` / `ErnleModerm` |
| `ModermNode.java` | 标准 | **Element（元素）** | `ModermNode extends Moderm` + `accept(ModermVisitor)`；另含 `HayezModermNode` / `ZoomModermNode` / `ErnleModermNode` |
| `ModermVisitor.java` | 标准 | **Visitor（访问者）** | `ModermVisitor`：3 个 `visit` 重载；另含 `UnixModermConfiguration` |
| `Main.java` | — | **Client** | 头部注释（模式动机 + 双重分发 + Acyclic 对比）+ `main()` 调用 |
| `HayesAcyclicVisitor.java` | 无环 | **具体访问者接口** + 节点 | `HayesAcyclicVisitor` + `AHayezModermNode` |
| `ZoomAcyclicVisitor.java` | 无环 | 同上 | `ZoomAcyclicVisitor` + `AZoomModermNode` |
| `ErnleAcyclicVisitor.java` | 无环 | 同上 | `ErnleAcyclicVisitor` + `AErnleModermNode` |
| `AUnixModermConfiguration.java` | 无环 | **具体访问者** | `implements AModermVistor, HayesAcyclicVisitor, ZoomAcyclicVisitor, ErnleAcyclicVisitor` |

> [!note] 结构对照表：访问者模式五角色 → 本例具体类
> | 模式角色 | 标准 Visitor | Acyclic Visitor |
> |---|---|---|
> | **Visitor** 访问者接口 | `ModermVisitor`（**3 个 `visit` 重载**） | **`AModermVistor`（退化，0 个方法，源码缺失）** |
> | **ConcreteVisitor** 具体访问者 | `UnixModermConfiguration` | `AUnixModermConfiguration`（**实现 4 个接口**） |
> | **Element** 元素接口 | `ModermNode`（含 `accept`） | （同上，靠 `accept(AModermVistor)` 表达） |
> | **ConcreteElement** 具体元素 | `HayezModermNode` / `ZoomModermNode` / `ErnleModermNode` | `AHayezModermNode` / `AZoomModermNode` / `AErnleModermNode` |
> | **Client** 客户端 | `Main` | （**未使用**） |
>
> 补充：Acyclic 版把"一个大 Visitor 接口"**拆成了每个元素一个接口**：`HayesAcyclicVisitor` / `ZoomAcyclicVisitor` / `ErnleAcyclicVisitor`。

---

## 二、`Main.java` 注释逐条解读（本组理论核心）

### 2.1 模式动机（头部注释 + `main` 内第一段）

| 出处 | 原文要点 |
|---|---|
| 文件头 | "**Visitor 模式：另一个可以不改变类层次结构而向其增加新方法的模式**" |
| 文件头·使用场景 ① | 若一个应用存在**需要以许多不同的方式进行解析**的数据结构，就可以使用 Visitor。**在每个访问者的情况中，所使用的数据结构都独立于它的用途** |
| 文件头·使用场景 ② | 应用程序使用**配置的数据**，**不同的子系统通过使用它们自己特有的访问者遍历配置数据来对自己进行初始化** |
| `main` 内·需求 1 | "有类层次结构 `Moderm`，需要向该类层次结构中（`Moderm` 接口）**增加一个新方法**，用于使各个 Moderm **可以在 Unix 环境下工作**，并且**子类对该方法的实现都不同**" |
| `main` 内·需求 2 | "若对**每一个操作系统**的 Moderm 配置都向 Moderm 层次结构增加一个新方法，**则导致 Moderm 永远无法关闭**" |

> [!note] "永远无法关闭"怎么理解（关键）
> 新增一种"能力"= 往 `Moderm` 接口加一个方法 = **所有实现类都要改**。操作系统种类是**开放的、会增长的**（Unix / Windows / Linux / macOS / …）→ `Moderm` 接口会被**无限次修改**，永远稳定不下来（**无法关闭**）。
> 访问者模式把变化方向**翻转**了：**不改 `Moderm`，改 `ModermVisitor`** —— 新增一种 OS 就新增一个 `XxxModermConfiguration` 类，**`Moderm` 层次一行不动**。
> 这就是文件头那句"**不改变类层次结构而向其增加新方法**"。

### 2.2 双重分发（注释第 1~5 条，必背）

| # | 原文要点 |
|---|---|
| 1 | "Visitor 模式解决上述问题，它使用了 Visitor 的**双重分发**技术" |
| 2 | "对于**被访问层次（Moderm）的每一个子类**，访问者都有**一个对应的方法**，这是**从子类到方法的 90 度转换**" |
| 3 | "Visitor 模式**使用其 Visitor 的子类替代了向 Node 层次中增加的新方法**" |
| 4 | "**第一个分发是 `accept` 函数，第二个分发是 `visit` 函数**" |
| 5 | "visitor 模式的两次分发形成一个**功能矩阵**，矩阵的**一条是不同类型的 Moderm**，**另一条是不同类型的 OS**，该矩阵的**每一条单元格都被一项功能填充**" |

**双重分发的具体机制**（以 `node1.accept(visitor)` 为例）：

| 步骤 | 代码 | 分派依据 | 类型 |
|---|---|---|---|
| **第 1 次分发** | `node1.accept(visitor)` | 按 **`node1` 的实际类型**（`HayezModermNode`）选中 `HayezModermNode.accept()` | **运行期多态**（虚方法） |
| — | `v.visit(this)` | `this` 的**静态类型**是 `HayezModermNode` → **编译期重载解析**选中 `visit(HayezModermNode)` | **编译期重载** |
| **第 2 次分发** | 执行 `visit(...)` 的方法体 | 按 **`v` 的实际类型**（`UnixModermConfiguration`）选中具体实现 | **运行期多态** |

> [!note] 为什么要"两次"？
> Java（以及 C++、C#）是**单分派**语言：`a.f(b)` 只对 **`a`** 做运行期多态，`b` 的类型在**编译期**就定死了。
> 而访问者需要的行为是"**既要看 node 的真实类型、又要看 visitor 的真实类型**" → **必须分两次**：
> - 第一次（`accept`）解决"**node 是什么类型**"（靠多态传进 `this`，此时 `this` 的**静态类型**在子类里是精确的）；
> - 第二次（`visit`）解决"**visitor 是什么类型**"。
> 二者合起来 = **双分派**，效果等价于"按 (node 类型, visitor 类型) 这个**二元组**选方法"。

> [!info] 功能矩阵（注释第 5 条）
> | | **Unix** | **Windows**（未来） | **Linux**（未来） |
> |---|---|---|---|
> | **`HayezModermNode`** | `UnixModermConfiguration.visit(Hayez)` | … | … |
> | **`ZoomModermNode`** | `UnixModermConfiguration.visit(Zoom)` | … | … |
> | **`ErnleModermNode`** | `UnixModermConfiguration.visit(Ernle)` | … | … |
>
> **行 = 被访问者类型（Moderm），列 = 访问者类型（OS），单元格 = `visit` 方法体**。
> 新增一列（新 OS）= **新增一个 Visitor 类**（不改 `Moderm`）；新增一行（新 Moderm）= **所有 Visitor 都要加一个 `visit`**（这就是下面的缺点）。

### 2.3 标准 Visitor 的缺点与 Acyclic Visitor（注释第 1~5 条）

| # | 原文要点 |
|---|---|
| 1 | **缺点：存在一个依赖环** —— "**被访问层次（moderm）依赖于访问层次的基类（`ModermVisitor`），而访问层次依赖于所有被访问的子类**。这种方式把访问者和被访问者绑定，**每当被访问者增加一个新类时，就必须重新编译访问者（`ModermVisitor`）及其所有子类**（即对 Visitor 基类及子类增加一个新的方法）" |
| 2 | "使用 **Acyclic Visitor 模式**解决上述依赖环的问题" |
| 3·① | "基类 `ModermVisitor` 变为**退化的**（`AModermVistor` **即没有方法**），从而**解除依赖环**（原因：**退化后的接口没有方法，因此不依赖于被访问者的三个子类（Moderm）**）" |
| 3·② | "访问者的子类（`AUnixModermConfiguration`）同样派生自接口，但是是 **4 个**。**对于被访问层次结构中的每一个子类都有一个对应的接口**，这是一个**子类到接口的 180 度转换**" |
| 4 | "**Acyclic Visitor 适用于被访问层次结构不稳定的情况**，但是**不适用于实时系统**（因为**转型需要花费时间**）。而 **Visitor 模式相反**" |
| 5 | "**Acyclic Visitor 创建了一个稀疏矩阵**。所有访问者类**不需要**针对每一个被访问的派生类都实现 `visit` 函数。它允许通过**不实现**某个被访问者子类对应的访问者的接口来**忽略**某些派生类和功能的组合（**而 visitor 模式中则会对忽略的 `visit` 函数进行空实现**）" |

> [!note] 依赖环长什么样（对照代码看）
> ```
> ModermVisitor ──依赖──> HayezModermNode / ZoomModermNode / ErnleModermNode   （3 个 visit 重载的形参）
>      ↑                                    │
>      └────────────accept(ModermVisitor)───┘   （ModermNode 反过来依赖 ModermVisitor）
> ```
> 这是一个**循环依赖**。后果：新增一个 `XxxModermNode` → **`ModermVisitor` 接口要加一个 `visit(Xxx)`** → **所有 Visitor 实现类全部要改、全部要重新编译**（"霰弹式修改"）。
> **Acyclic Visitor 的破解法**：把 `ModermVisitor` 退化成**空接口** → `AModermVistor` **不依赖任何具体 node** → **环被切断**。

> [!note] 密集矩阵 vs 稀疏矩阵（注释第 5 条，最实用的对比）
> | | 标准 Visitor | Acyclic Visitor |
> |---|---|---|
> | 矩阵形态 | **密集** —— 每个 Visitor **必须**实现**全部** `visit`（接口强制） | **稀疏** —— 想支持谁就 `implements` 谁的接口 |
> | 忽略某个组合 | 只能**空实现**（留一个空方法体，是噪音） | **干脆不 implements 那个接口**（真正忽略） |
> | 代价 | 接口改动牵一发动全身 | 运行期**向下转型**（`cast`），有失败风险 |
> | 失败表现 | 编译期就能发现（缺方法编译不过） | **运行期** `ClassCastException` |
> | 适用 | 被访问层次**稳定** | 被访问层次**不稳定** |
> | 实时系统 | **适用** | **不适用**（转型耗时） |

---

## 三、标准 Visitor 三件套

### 3.1 `Moderm.java`（改造前的原始层次）

```java
public interface Moderm {
	 public void dial();
	 public void send();	 
}

class HayezModerm implements Moderm {
	 public void dial() {
		 ;
	 }
	 
	 public void send() {
		 ;
	 }
}

class ZoomModerm implements Moderm {
	 public void dial() {
		 ;
	 }
	 
	 public void send() {
		 ;
	 }
}

class ErnleModerm implements Moderm {
	 public void dial() {
		 ;
	 }
	 
	 public void send() {
		 ;
	 }
}
```

**要点解读**

- `Moderm` 是**被访问层次的基础接口**，只有两个业务方法：`dial()`（拨号）、`send()`（发送）。
- 三个实现类 `HayezModerm` / `ZoomModerm` / `ErnleModerm` 的**方法体全是空语句 `;`** —— 它们是**占位类**，没有任何实现。
- **关键点**：这三个类**没有 `accept` 方法**，因此**无法参与访问者模式**。真正参与的是 `ModermNode.java` 里那三个 `XxxModermNode`。

> [!warning] 这一组"死代码"说明了什么
> 1. `Moderm` / `HayezModerm` / `ZoomModerm` / `ErnleModerm` **在整个 `Main` 里一次都没被用到**（`Main` 用的是 `ModermNode` 那套）。
> 2. 方法体是 **`;`**（空语句）而不是 `{}` —— 是**未完成**的痕迹。
> 3. 合理推测：这是作者**先写的"改造前"版本**，用来对照展示"为什么要引入 `ModermNode`（即给层次加 `accept`）"。所以 `ModermNode extends Moderm` 正是"**在不破坏原接口的前提下扩展出 `accept`**"。
> 4. 注意 `Moderm` 与 `ModermNode` **是两个接口**，不是同一个被改造 —— 严格说这不是"给已有类加方法"，而是**新建了一个平行层次**。真实工程里通常是**直接在原类上加 `accept`**。

### 3.2 `ModermNode.java`（Element）

```java
public interface ModermNode extends Moderm {
	 public void accept(ModermVisitor v);
}


class HayezModermNode implements ModermNode {
	 public void dial() {
		 System.out.println("HayezModermNode dial");
	 }
	 
	 public void send() {
		 System.out.println("HayezModermNode send");
	 }
	 
	 public void accept(ModermVisitor v) {
		 v.visit(this);
	 }
}

class ZoomModermNode implements ModermNode {
	 public void dial() {
		 System.out.println("ZoomModermNode dial");
	 }
	 
	 public void send() {
		 System.out.println("ZoomModermNode send");
	 }
	 
	 public void accept(ModermVisitor v) {
		 v.visit(this);
	 }	 
}

class ErnleModermNode implements ModermNode {
	 public void dial() {
		 System.out.println("ErnleModermNode dial");
	 }
	 
	 public void send() {
		 System.out.println("ErnleModermNode send");
	 }
	 
	 public void accept(ModermVisitor v) {
		 v.visit(this);
	 }	 
}
```

**要点解读**

| 成员 | 作用 |
|---|---|
| `ModermNode extends Moderm` | **元素接口**：继承原 `Moderm`（保留 `dial`/`send`），**新增 `accept(ModermVisitor v)`** —— 这新增的 `accept` 就是访问者模式的**入口** |
| `dial()` / `send()` | 具体元素自己的业务方法（**打印**，不是空实现） |
| **`accept(ModermVisitor v) { v.visit(this); }`** | **第 1 次分发的终点 + 第 2 次分发的起点**。三个类的 `accept` **代码一模一样**，但 `this` 的**静态类型不同** → 编译期解析到不同的 `visit` 重载 |

> [!note] 为什么三个 `accept` 写得一模一样却不能提到父类？
> 因为 **`this` 的静态类型**是关键：`HayezModermNode` 里的 `this` 静态类型是 `HayezModermNode` → 解析到 `visit(HayezModermNode)`。
> 若把 `accept` 提到一个抽象基类里，`this` 的静态类型就变成那个基类 → **重载解析会失败**（除非用反射或 `instanceof`）。
> **这是访问者模式一个著名的"样板代码"代价：每个 ConcreteElement 都要写一遍 `accept`。**

### 3.3 `ModermVisitor.java`（Visitor）

```java
public interface ModermVisitor {
	 public void visit(HayezModermNode node);
	 public void visit(ZoomModermNode node);
	 public void visit(ErnleModermNode node);
}

class UnixModermConfiguration implements ModermVisitor {
	 public void visit(HayezModermNode node) {
		 System.out.println("config HayezModermNode to unix");
		 node.dial();
		 node.send();
	 }

	 public void visit(ZoomModermNode node) {
		System.out.println("config ZoomModermNode to unix");
		 node.dial();
		 node.send();
	 }

	 public void visit(ErnleModermNode node) {
		 System.out.println("config ErnleModermNode to unix");
		 node.dial();
		 node.send();
	 }	 
	 	 

}
```

**要点解读**

| 成员 | 作用 |
|---|---|
| `ModermVisitor` 的 **3 个 `visit` 重载** | 每个**被访问子类**对应一个 `visit` —— 这就是注释说的"**从子类到方法的 90 度转换**" |
| `UnixModermConfiguration` | **ConcreteVisitor**：Unix 下的配置逻辑 |
| 每个 `visit` 的三步 | ① 打印 `config Xxx to unix`；② `node.dial()`；③ `node.send()` |

- **这里就是"新增的方法"真正落地的地方** —— 注释第 3 条："Visitor 模式**使用其 Visitor 的子类替代了向 Node 层次中增加的新方法**"。
- 三个 `visit` 的**结构完全一样**（打印 + dial + send），只有打印的 node 名不同。真实场景里三者逻辑会**大相径庭**（不同厂商的 Modem 配置指令完全不同）。

> [!warning] 依赖环就写在这个接口里
> `ModermVisitor` 的形参是 `HayezModermNode` / `ZoomModermNode` / `ErnleModermNode` —— **Visitor 接口依赖了全部 ConcreteElement**；
> 而 `ModermNode.accept(ModermVisitor v)` 又让 **Element 依赖 Visitor**。
> **环成立** → 新增一个 `XxxModermNode` 就必须改 `ModermVisitor` 接口 → **所有 Visitor 实现类都要跟着改、都要重新编译**。这正是 Acyclic Visitor 要解决的问题。

---

## 四、`Main.java`

```java
/*
	 Visitor模式：另一个可以不改变类层次结构而向其增加新方法的模式	 
	 使用场景：
	 ①若一个应用存在需要以许多不同的方式进行解析的数据结构，就可以使用Visitor。在每个访问者的情况中，所使用的数据结构都独立于它的用途
	 ②应用程序使用配置的数据，不同的子系统通过使用它们自己特有的访问者遍历配置数据来对自己进行初始化
*/
public class Main {
	 /*		 
		 1.需求：有类层次结构Moderm，需要向该类层次结构中(Moderm接口)增加一个新方法，用于
		 使各个Moderm可以在Unix环境下工作，并且子类对该方法的实现都不同。
		 2.若对每一个操作系统的Moderm配置都向Moderm层次结构增加一个新方法，则导致Moderm
		 永远无法关闭。		 
	 */
	 public static void main(String[] args) {
		 /*
			 1.Visitor模式解决上述问题,它使用了Visitor的双重分发技术
			 2.对于被访问层次(Moderm)的每一个子类，访问者都有一个对应的方法，这是从子类到方法的90度转换
			 3.Visitor模式使用其Visitor的子类替代了向Node层次中增加的新方法。
			 4.第一个分发是accept函数，第二个分发是visit函数
			 5.visitor模式的两次分发形成一个功能矩阵，矩阵的一条是不同类型的Moderm，另一条是不同类型的OS，
			 该矩阵的每一条单元格都被一项功能填充			 
		 */
		 ModermVisitor visitor = new UnixModermConfiguration();
		 ModermNode node1 = new HayezModermNode();
		 node1.accept(visitor);		 
		 ModermNode node2 = new ZoomModermNode();
		 node2.accept(visitor);
		 ModermNode node3 = new ErnleModermNode();
		 node3.accept(visitor);
		 
		 /*
			 1.Visitor模式缺点：存在一个依赖环，被访问层次(moderm)依赖于访问层次的基类(ModermVisitor),
				而访问层次依赖于所有被访问的子类。这种方式把访问者和被访问者绑定，每当被访问者增加一个新类
				时，就必须重新编译访问者(ModermVisitor)及其所有子类(即对Visitor基类及子类增加一个新的方法)
			 2.使用Acyclic Visitor模式解决上述依赖环的问题
			 3.它相对Visitor的改变：		
				 ①.基类ModermVisitor变为退化的(AModermVistor即没有方法)，从而解除依赖环(原因：退还后的接口没有方法
				 因此，不依赖于被访问者的三个子类(Moderm))
				 ②.访问者的子类(AUnixModermConfiguration)同样派生自接口，但是是4个。对于被访问层次结构中的每一个子类都有
				 一个对应的接口，这是一个子类到接口的180度转换
			4.Acyclic Visitor适用于被访问层次结构不稳定的情况，但是不适用于实时系统(因为转型需要花费时间)。而Visitor模式相反
			5.Acyclic Visitor创建了一个稀疏矩阵。所有访问者类不需要针对每一个被访问的派生类都实现visit函数。它允许通过不实现
			某个被访问者子类对应的访问者的接口忽略某些派生类和功能的组合(而visitor模式中则会对忽略的visit函数进行空实现)。
		 */
	 }
}
```

### 4.1 `main()` 的执行流程与输出

**代码主体只有 7 行**（其余全是注释）：

1. `ModermVisitor visitor = new UnixModermConfiguration();` —— 造访问者（**声明成接口类型**）。
2. `ModermNode node1 = new HayezModermNode(); node1.accept(visitor);`
3. `ModermNode node2 = new ZoomModermNode(); node2.accept(visitor);`
4. `ModermNode node3 = new ErnleModermNode(); node3.accept(visitor);`

**完整输出 9 行**：

| # | 输出 | 来自 |
|---|---|---|
| 1 | `config HayezModermNode to unix` | `UnixModermConfiguration.visit(Hayez)` |
| 2 | `HayezModermNode dial` | `node.dial()` |
| 3 | `HayezModermNode send` | `node.send()` |
| 4 | `config ZoomModermNode to unix` | `visit(Zoom)` |
| 5 | `ZoomModermNode dial` | |
| 6 | `ZoomModermNode send` | |
| 7 | `config ErnleModermNode to unix` | `visit(Ernle)` |
| 8 | `ErnleModermNode dial` | |
| 9 | `ErnleModermNode send` | |

**调用链展开（以 node1 为例）**：

```
node1.accept(visitor)                       ← 第 1 次分发：node1 实际类型 = HayezModermNode
  └─ HayezModermNode.accept(ModermVisitor v)
       └─ v.visit(this)                     ← 编译期按 this 的静态类型选中 visit(HayezModermNode)
            └─ UnixModermConfiguration.visit(HayezModermNode node)   ← 第 2 次分发：v 的实际类型
                 ├─ println("config HayezModermNode to unix")
                 ├─ node.dial()  → "HayezModermNode dial"
                 └─ node.send()  → "HayezModermNode send"
```

> [!warning] `Main` 只跑了标准 Visitor，**Acyclic 那一套一次都没用**
> `main()` 里**没有任何一行**引用 `AModermVistor` / `AUnixModermConfiguration` / `AHayezModermNode` 等。
> 所以下面 5~8 节讲的 Acyclic 类**全是"只定义、未使用"的对照实现**。
> 若想跑起来，需要自己写类似这样的客户端：
> ```java
> AModermVistor v = new AUnixModermConfiguration();
> new AHayezModermNode().accept(v);   // 内部 (HayesAcyclicVisitor)v → visit(this)
> ```

---

## 五、Acyclic Visitor：三个访问者接口 + 三个节点

> [!abstract] Acyclic 版的改造思路
> 把"**一个大 Visitor 接口（3 个 `visit` 重载）**"拆成"**每个 ConcreteElement 一个小接口**"，并把**基类退化成空接口**。
> 于是**访问者想支持谁，就 `implements` 谁的小接口** → 形成**稀疏矩阵**。

### 5.1 `HayesAcyclicVisitor.java`

```java
public interface HayesAcyclicVisitor {
	 public void visit(AHayezModermNode node);
}

class AHayezModermNode implements AModermVistor {
	 public void dial() {
		 System.out.println("AHayezModermNode dial");
	 }
	 
	 public void send() {
		 System.out.println("AHayezModermNode send");
	 }
	 
	 public void accept(AModermVistor v) {
		 try {
			 HayesAcyclicVisitor hayes = (HayesAcyclicVisitor)v;
			 hayes.visit(this);
		 } catch(ClassCastException ex) {
			 throw new RuntimeException(ex);
		 }
	 }
}
```

### 5.2 `ZoomAcyclicVisitor.java`

```java
public interface ZoomAcyclicVisitor {
	 public void visit(AZoomModermNode node);
}

class AZoomModermNode implements AModermVistor {
	 public void dial() {
		 System.out.println("AZoomModermNode dial");
	 }
	 
	 public void send() {
		 System.out.println("AZoomModermNode send");
	 }
	 
	 public void accept(AModermVistor v) {
		 try {
			 ZoomAcyclicVisitor zoom = (ZoomAcyclicVisitor)v;
			 zoom.visit(this);
		 } catch(ClassCastException ex) {
			 throw new RuntimeException(ex);
		 }
	 }
}
```

### 5.3 `ErnleAcyclicVisitor.java`

```java
public interface ErnleAcyclicVisitor {
	 public void visit(AErnleModermNode node);
}

class AErnleModermNode implements AModermVistor {
	 public void dial() {
		 System.out.println("AErnleModermNode dial");
	 }
	 
	 public void send() {
		 System.out.println("AErnleModermNode send");
	 }
	 
	 public void accept(AModermVistor v) {
		 try {
			 ErnleAcyclicVisitor ernle = (ErnleAcyclicVisitor)v;
			 ernle.visit(this);
		 } catch(ClassCastException ex) {
			 throw new RuntimeException(ex);
		 }
	 }
}
```

**三个文件结构完全同构**，逐个对照：

| 文件 | 小接口 | `visit` 形参 | 节点类 | 转型目标 |
|---|---|---|---|---|
| `HayesAcyclicVisitor.java` | `HayesAcyclicVisitor` | `AHayezModermNode` | `AHayezModermNode` | `(HayesAcyclicVisitor)v` |
| `ZoomAcyclicVisitor.java` | `ZoomAcyclicVisitor` | `AZoomModermNode` | `AZoomModermNode` | `(ZoomAcyclicVisitor)v` |
| `ErnleAcyclicVisitor.java` | `ErnleAcyclicVisitor` | `AErnleModermNode` | `AErnleModermNode` | `(ErnleAcyclicVisitor)v` |

**`accept` 的四步**（替代了标准版的一行 `v.visit(this)`）：

1. **`try`** 包住整个转换-调用过程；
2. **向下转型**：`(HayesAcyclicVisitor) v` —— 把**退化接口** `AModermVistor` 转回**具体小接口**；
3. **调用** `hayes.visit(this)` —— 此时 `this` 静态类型是 `AHayezModermNode`，与 `visit` 形参**精确匹配**；
4. **`catch (ClassCastException)` → `throw new RuntimeException(ex)`** —— 若访问者**没有实现**这个小接口（即"忽略了这个组合"），转换失败 → 包成 `RuntimeException` 抛出。

> [!note] 依赖环是怎么被切断的
> - 标准版：`ModermVisitor` 的 3 个 `visit` **形参**是 3 个具体 node → **Visitor 接口依赖 ConcreteElement**。
> - Acyclic 版：基类 `AModermVistor` **一个方法都没有** → **不依赖任何 node** → `AModermVistor ← node` 这条边还在，但 `AModermVistor → node` 这条边**断了** → **环消失**（无环 = Acyclic，名字由此而来）。
> - 具体小接口 `HayesAcyclicVisitor` 依赖 `AHayezModermNode`，但**它是叶子接口，没有环**。

> [!warning] 三处设计问题
> 1. **语义错位：`AHayezModermNode implements AModermVistor`**
>    节点类实现的是**访问者**接口（`AModermVistor` = Acyclic **Visitor**），而不是"被访问层次"的基类。
>    语义上它应该实现的是"被访问者的基接口"（标准版里是 `ModermNode`）。因为 `AModermVistor` 是**空接口**，实现它**不会报错**，但**读起来非常别扭**（"节点是一个访问者"）。
>    推测：作者把退化接口**同时**当成了"被访问层次的基类"来用（标准版里 `ModermNode` 有 `accept`，Acyclic 版把 `accept` 下放到各节点类，基类就彻底空了，于是和 `AModermVistor` 混为一谈）。
> 2. **`catch` 后抛 `RuntimeException` 丢失了语义**：调用方无法区分"访问者不支持这个节点"（**可预期的业务情况**）和"真的出错了"。更好的做法是抛一个**专门的异常**（如 `UnsupportedNodeException`），或者**干脆什么都不做**（既然设计上允许"忽略"）。
> 3. **每个 `accept` 都要 `try/catch`**，代码比标准版一行 `v.visit(this)` **臃肿得多**，且**运行期转型有开销** —— 这正是注释第 4 条说"**不适用于实时系统**"的原因。

> [!warning] 三个节点类都是**包级私有**（无 `public`）
> `class AHayezModermNode`（不是 `public class`）与 `public interface HayesAcyclicVisitor` **同处一个文件** —— 这是**合法的**（一个 `.java` 文件只能有一个 `public` 顶层类型，且文件名必须与之相同）。
> 但这意味着：**这些节点类只能在同一个包内使用**，外部包拿不到。

---

## 六、`AUnixModermConfiguration.java`（Acyclic 版的具体访问者）

```java
public class AUnixModermConfiguration implements AModermVistor,HayesAcyclicVisitor,ZoomAcyclicVisitor,ErnleAcyclicVisitor {	 
	 public void visit(AHayezModermNode node) {
		 System.out.println("config HayezModermNode to unix");
		 node.dial();
		 node.send();
	 }

	 public void visit(AZoomModermNode node) {
		 System.out.println("config ZoomModermNode to unix");
		 node.dial();
		 node.send();
	 }	 
	 
	 public void visit(AErnleModermNode node) {
		 System.out.println("config ErnleModermNode to unix");
		 node.dial();
		 node.send();
	 }	 
}
```

**要点解读**

| 要点 | 说明 |
|---|---|
| **`implements` 后面跟了 4 个接口** | `AModermVistor`（退化基类）+ 3 个小接口 —— 正对应注释 3·②"**访问者的子类同样派生自接口，但是是 4 个**" |
| 3 个 `visit` | 形参分别是 `AHayezModermNode` / `AZoomModermNode` / `AErnleModermNode`，**互不冲突**（不是重载，是实现不同接口的方法） |
| 每个 `visit` 的三步 | 与标准版 `UnixModermConfiguration` **完全一致**：打印 → `dial()` → `send()` |
| 输出差异 | 打印的是 `HayezModermNode` / `ZoomModermNode` / `ErnleModermNode`（**没有 `A` 前缀**），但 `dial`/`send` 是 `A*` 节点类打印的（**有 `A` 前缀**）→ 输出会**两种名字混着出现**，是个小瑕疵 |

> [!note] 稀疏矩阵怎么体现（对照注释第 5 条）
> 假设只想支持 Hayes 和 Zoom、不支持 Ernle，那么：
> ```java
> public class APartialConfiguration implements AModermVistor, HayesAcyclicVisitor, ZoomAcyclicVisitor {
>     public void visit(AHayezModermNode node) { ... }
>     public void visit(AZoomModermNode  node) { ... }
>     // 完全没有 Ernle 的方法 —— 不是空实现，是真的没有
> }
> ```
> 用这个访问者去 `new AErnleModermNode().accept(v)` → `(ErnleAcyclicVisitor) v` 转型失败 → `ClassCastException` → `RuntimeException`。
> **对比标准版**：必须写 `public void visit(ErnleModermNode node) { }`（**空实现**），否则**编译不过**。
> 这就是"**稀疏矩阵 vs 密集矩阵**"。

> [!warning] `AUnixModermConfiguration` 的 3 个 `visit` 与 `UnixModermConfiguration` 的**签名不同**
> | 类 | `visit` 形参 |
> |---|---|
> | `UnixModermConfiguration`（标准版） | `HayezModermNode` / `ZoomModermNode` / `ErnleModermNode` |
> | `AUnixModermConfiguration`（Acyclic 版） | `AHayezModermNode` / `AZoomModermNode` / `AErnleModermNode` |
>
> 所以**两版之间没有任何继承/实现关系**（`AUnixModermConfiguration` **没有** `implements ModermVisitor`）。
> 它们是**两套并行的、互不相干的类层次** —— 这也说明 Acyclic 版是**另起炉灶**，不是对标准版的改造。

---

## 七、标准 Visitor vs Acyclic Visitor 总对照

| 维度 | **标准 Visitor** | **Acyclic Visitor** |
|---|---|---|
| Visitor 基类 | `ModermVisitor`（**3 个 `visit` 重载**） | **`AModermVistor`（0 个方法，退化，源码缺失）** |
| 每个元素的对应物 | **一个 `visit` 方法**（90 度转换） | **一个接口**（180 度转换） |
| 具体访问者实现几个接口 | **1 个**（`ModermVisitor`） | **4 个**（基类 + 3 个小接口） |
| `accept` 实现 | **一行** `v.visit(this)` | **`try` + 向下转型 + 调用 + `catch ClassCastException`** |
| 依赖环 | **有**（Visitor 接口 ↔ 元素） | **无**（基类无方法） |
| 新增一个**元素**（新 Moderm） | **改 Visitor 接口 + 改所有 Visitor 实现类 + 全部重编译** | **只加一个小接口 + 一个节点类**，已有访问者**不受影响** |
| 新增一个**访问者**（新 OS） | 加一个类，**不改元素** | 加一个类，**不改元素** |
| 矩阵形态 | **密集**（必须实现全部 `visit`，忽略=空实现） | **稀疏**（不 implements 即忽略） |
| 错误发现时机 | **编译期**（缺方法编译不过） | **运行期**（`ClassCastException`） |
| 运行开销 | 两次虚方法调用，**快** | 多一次**向下转型 + 异常机制准备**，**慢** |
| 实时系统 | **适用** | **不适用**（注释第 4 条） |
| 适用条件 | 被访问层次**稳定**（很少新增元素） | 被访问层次**不稳定**（经常新增元素） |
| 本例使用情况 | ✅ **`Main` 实际使用** | ❌ **只定义未使用** |

> [!note] 选型口诀
> - **元素种类稳定、访问者种类常变** → **标准 Visitor**（本例的 Unix/Windows/Linux 场景正是如此）。
> - **元素种类常变** → **Acyclic Visitor**（避免每次加元素都改所有访问者）。
> - **要实时、要性能** → 标准 Visitor。
> - **能接受运行期失败、想要稀疏组合** → Acyclic Visitor。

> [!tip] 访问者模式的其他要点
> - **与 **合成模式** 是黄金搭档**：访问者天生适合遍历合成树（本目录的父亲目录叫"几种设计数据库的模式"就不太对，但"遍历配置数据"这个场景本身就是树）。
> - **与 **迭代器模式** 的区别**：迭代器负责"**怎么遍历**"，访问者负责"**遍历时做什么**"。
> - **"伪访问者"**：如果 `visit` 里只是 `node.dial()` 这种**节点自己的方法**（本例正是如此），说明这个操作**本来就该是节点的方法** —— 这是访问者被滥用的信号。真正的访问者应该做**跨节点的、与节点自身职责无关的**操作（如序列化、类型检查、报表生成）。
> - **与其它模式的对比**：访问者 ≈ **在不改类的前提下加方法**；**装饰模式** ≈ **不改类加职责（叠加）**；[[策略模式]] ≈ **替换内部算法**。

> [!warning] 何时别用访问者模式
> 1. **元素层次经常变动** → 每次加元素都要改 Visitor 接口 + 所有实现类（**霰弹式修改**）。此时要么用 Acyclic Visitor，要么重新考虑设计。
> 2. **操作本来就该是元素自己的方法** → 强行外置会让代码绕一大圈（本例的 `dial`/`send` 就有这个嫌疑）。
> 3. **元素类的封装被破坏** —— 访问者往往需要访问元素的**内部字段**，这会迫使元素暴露细节（**破坏封装**，这是访问者模式最大的争议点）。
> 4. **追求简单** → 双重分发对初学者很不直观，且样板代码（`accept`）多。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. 访问者模式解决什么问题？源码注释里那句"**永远无法关闭**"是什么意思？
> 2. 什么叫**双重分发**？**第一次分发**和**第二次分发**分别是什么函数、各自按什么分派？
> 3. 为什么 Java 需要"两次"分发才能做到双分派？（提示：Java 是单分派语言）
> 4. 注释说的"**90 度转换**"和"**180 度转换**"分别指什么？
> 5. 什么叫**功能矩阵**？行和列各是什么？单元格是什么？
> 6. **密集矩阵 vs 稀疏矩阵**：哪个是标准 Visitor、哪个是 Acyclic？忽略某个组合时各自怎么做？
> 7. 标准 Visitor 的**依赖环**是怎么形成的？用本例的类名画出来。
> 8. **Acyclic Visitor 怎么切断这个环**？"退化接口"是什么意思？
> 9. 为什么 `AModermVistor` 没有方法就能解除依赖？
> 10. Acyclic 版里 `accept` 比标准版多了哪几步？`catch ClassCastException` 后做了什么？
> 11. Acyclic 版为什么"**不适用于实时系统**"？
> 12. 新增一个**元素**（新 Moderm）时，两版各要改几处？
> 13. 新增一个**访问者**（新 OS）时，两版各要改几处？
> 14. `main()` 跑完输出**哪 9 行**？按什么顺序？
> 15. **`Main` 有没有用到 Acyclic 那一套**？要用起来得怎么写？
> 16. `Moderm.java` 里那三个 `XxxModerm` 类有什么特点？它们为什么**不能**参与访问者模式？
> 17. 为什么三个 `accept` 写得一模一样却**不能提到父类**？
> 18. **`AModermVistor.java` 缺失**，据注释推断它长什么样？
> 19. `AHayezModermNode implements AModermVistor` 有什么**语义问题**？
> 20. `AUnixModermConfiguration` 实现了**几个**接口？分别是哪几个？
> 21. 两版的 `visit` **形参类型**一样吗？两版之间有继承关系吗？
> 22. 本例的**包名/目录名**有什么偏差？（提示："几种设计数据库的模式" vs 调制解调器）
> 23. 源码里有哪些**拼写笔误**？（`Moderm` / `Vistor` / `Hayez` / `Ernle`）
> 24. `AUnixModermConfiguration` 的输出里名字有什么**不一致**？（提示：`A` 前缀）
> 25. 什么叫"**伪访问者**"？本例有没有这个嫌疑？
> 26. 访问者模式与 **合成模式** / **迭代器模式** / **装饰模式** / [[策略模式]] 的关系各是什么？
> 27. 什么情况下**不该**用访问者模式？（至少 4 条）

## 相关笔记

- [[设计模式]]
- **访问者模式**
- **双重分发**
- **合成模式**
- **迭代器模式**
- **装饰模式**
- [[策略模式]]
- [[9-合成模式]]
- [[10-装饰模式]]
- [[33-策略模式]]
- [[21-命令模式]]
