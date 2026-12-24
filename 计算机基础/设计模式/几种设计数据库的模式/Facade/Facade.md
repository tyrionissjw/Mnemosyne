---
title: "几种设计数据库的模式 · Facade：DataBaseFacade / Product / Assembly / Main 源码解读"
source: "4bde3d8a92c95cdb.txt; 8d567f0dd7d16630.txt; 24287437843e8561.txt; fb0d34d7b931eb44.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1385
---

# 几种设计数据库的模式 · Facade：四个类的源码解读

> [!abstract] 主线
> 这一组是**用门面模式访问数据库**的"最简单形态"：`DataBaseFacade` 把 `Product` 与 `Assembly` 的**读写操作**统一封装成 `readProduct()/writeProduct()/readAssembly()/writeAssembly()`，业务对象不必自己写 SQL。
> 但 `Main` 的注释**毫不含糊地指出了它的代价**：
> - **优点：简单有效**
> - **缺点：使对象（`Product` 和 `Assembly`）与 `DataBaseFacade` 耦合**
> - **应用场合：耦合稍大的系统中不适合；较小和刚开始的系统中使用。当后来决定改变到一个耦合较小的系统时，facade 也易于重构**
>
> 一句话：**这是一个"先用起来"的门面——它换来了简单，代价是双向耦合；适合小系统起步，并预留了重构的出口。**

> [!tip] 定位
> 本组是**门面模式**在**持久化场景**下的应用，可与 [[13-门面模式]]（门面模式的一般理论）**对照阅读**——本组恰好演示了"门面原则被部分违反"的样子，是非常好的反例教材。相关：**DAO模式**、**数据访问层**、**迪米特法则**。

## 文件清单与角色映射

| 文件 | 类 | 角色 |
| --- | --- | --- |
| `DataBaseFacade.java` | `final class DataBaseFacade` | **门面**：封装数据库读写 |
| `Product.java` | `class Product` | **业务对象 · 产品**（持有门面引用 ⚠） |
| `Assembly.java` | `class Assembly` | **业务对象 · 装配件**（持有门面引用 ⚠） |
| `Main.java` | `class Main` | 客户端（**空方法体**）+ 三条优劣说明 |

> [!warning] 语料中的源码问题（如实标注，不修改、不伪造）
> 1. **`setPart1()` / `setPart2()` 无法真正赋值**：`Product` 与 `Assembly` 中的这两个方法**没有参数**，方法体却是 `this.part1 = part1;`——即**把字段赋给它自己**（等价于什么都不做）。
>    ```java
>    public void setPart1() {
>        this.part1 = part1;      // 左右是同一个字段，赋值无效果
>    }
>    ```
>    合理的写法应是 `setPart1(String part1)`。**这是源码事实**：本笔记**原样保留并标注**，不替它改写。
> 2. **`Main.main` 的参数名拼写为 `argfs`**（应为 `args`）。
> 3. `DataBaseFacade` 的 `writeProduct()` / `writeAssembly()` **方法体只有一个 `;`**，即**空实现**——数据库写入逻辑未实现。
> 4. `readProduct()` / `readAssembly()` 返回 **`new Product()` / `new Assembly()`**（新建的空对象），**并未真正从数据库读取**。

---

## Main.java

```java
/*
 1.优点：简单有效
 2.缺点：使对象(product和Assembly)与DataBaseFacade耦合。
	 对象要知道Facade因为它们要调用facade的read和write函数，Facade要知道对象因为它必须使用对象的访问方法去实现read和write
     3.应用场合:耦合稍大的系统中不适合，较小和刚开始的系统中使用。当后来决定改变到一个耦合较小的系统时，facade也易于重构
*/
public class Main {
	 public static void main(String[] argfs) {
	 }
}
```

### 要点解读

**职责**：客户端（**`main` 方法体为空**，本组是结构演示），并承载**三条关键评价**。

| 编号 | 原文 | 拆解 |
| --- | --- | --- |
| ① | **优点：简单有效** | 门面把数据库读写集中到一个类，业务对象只需调 `read/write`，**上手极快** |
| ② | **缺点：使对象（product 和 Assembly）与 DataBaseFacade 耦合**。对象要知道 Facade，因为**它们要调用 facade 的 read 和 write 函数**；Facade 要知道对象，因为**它必须使用对象的访问方法去实现 read 和 write** | **双向耦合**：对象 → 门面（要调读写）；门面 → 对象（要用 getter/setter） |
| ③ | **应用场合**：**耦合稍大的系统中不适合**，**较小和刚开始的系统中使用**。当后来决定改变到一个**耦合较小的系统**时，**facade 也易于重构** | 明确给出**适用范围**与**演进路径** |

> [!warning] 这个"双向耦合"违反了门面模式的一般原则
> [[13-门面模式]] 注释 ③ 明确要求：**"子系统不知道门面的存在（即门面不能耦合入子系统，子系统不能持有门面的引用）。对于子系统而言，门面仅仅是另一个客户端。"**
> 而本组的 `Product` 和 `Assembly` **都持有 `private DataBaseFacade dbfacade;`** —— **子系统反向依赖了门面**。
>
> | | 13-门面模式（理想） | 本组（现实妥协） |
> | --- | --- | --- |
> | 依赖方向 | 门面 → 子系统（**单向**） | 门面 ↔ 对象（**双向**） |
> | 子系统是否持有门面引用 | **否** | **是**（`dbfacade` 字段） |
>
> **这不是笔记的判断，而是 `Main` 注释 ② 自己承认的"缺点"。** 本组正是把它当作**可接受的早期妥协**来演示的。

> [!note] 注释 ③ 的"易于重构"为什么成立？
> 因为**所有数据库访问都集中在 `DataBaseFacade` 一处**（`readProduct/writeProduct/readAssembly/writeAssembly` 四个方法）。
> 将来要换成耦合更小的方案（如 **DAO模式**、**ORM**、**依赖倒置原则**下的接口抽象），**改动范围被限制在这一个类里**——这就是"门面易于重构"的底气。

> [!question] 自测
> 能不能既保留门面的"简单"，又消除"对象持有门面引用"这个缺点？
> → 可以：**让对象变回纯粹的"数据容器"（只有 `part1/part2` 和 getter/setter，去掉 `dbfacade` 字段）**，由**外部（客户端或服务层）** 调用 `DataBaseFacade` 来读写它们。这样依赖就变成了**单向**：门面 → 对象。
> 这也正是 [[13-门面模式]] 注释 ③ 所主张的形态。

---

## DataBaseFacade.java

```java
public final class DataBaseFacade {
	 private Product product;
	 private Assembly assembly;
	 
	 public DataBaseFacade(Product product, Assembly assembly) {
		 this.product = product;
		 this.assembly = assembly;
	 }
	 

	 
	 public DataBaseFacade() {
	 }
	 
	 public void setProduct(Product product) {
		 this.product = product;
	 }
	 
	 public void setAssembly(Assembly assembly) {
		 this.assembly = assembly;
	 }
	 
	 public void writeProduct() {
		  ;
	 }
	 public void writeAssembly() {
		 ;
	 }
	 public Product readProduct() {
		 return new Product();
	 }
	 public Assembly readAssembly() {
		 return new Assembly();
	 }
}
```

### 要点解读

**职责**：**门面本体**——把数据库读写集中成四个语义化方法。

| 成员 | 说明 |
| --- | --- |
| `public final class DataBaseFacade` | **`final`**：禁止被继承 |
| `private Product product;` / `private Assembly assembly;` | 持有两个业务对象（**门面 → 对象** 的依赖） |
| `DataBaseFacade(Product, Assembly)` | 带参构造器：一次性注入两个对象 |
| `DataBaseFacade()` | **无参构造器**：先建门面，后用 setter 注入 |
| `setProduct` / `setAssembly` | **setter 注入** |
| `writeProduct()` / `writeAssembly()` | 写库（**方法体只有一个 `;`，空实现**） |
| `readProduct()` / `readAssembly()` | 读库（**返回新建空对象**） |

**四个数据库方法 = 门面提供的"统一接口"：**

| 方法 | 语义 | 当前实现 |
| --- | --- | --- |
| `writeProduct()` | 把 `product` 写入数据库 | 空（`;`） |
| `writeAssembly()` | 把 `assembly` 写入数据库 | 空（`;`） |
| `readProduct()` | 从数据库读出 `Product` | `return new Product();` |
| `readAssembly()` | 从数据库读出 `Assembly` | `return new Assembly();` |

> [!note] `final` 修饰类的含义
> `public final class` 表示**该类不能被继承**。
> 与 [[13-门面模式]] 注释 ④ 对照：那里说"可以通过修改门面类或继承的方法把行为提供出去"——**本例选择了 `final`，即封死了继承这条路**，只能**修改门面类本身**来扩展。
> 这是一个**设计取舍**：`final` 换来的是"门面行为不可被子类意外改变"的稳定性。

> [!warning] 两个构造器并存，意味着两种装配方式
> | 方式 | 代码 | 特点 |
> | --- | --- | --- |
> | 构造器注入 | `new DataBaseFacade(product, assembly)` | 一步到位，**对象不可缺** |
> | setter 注入 | `new DataBaseFacade()` 然后 `setProduct(...)`/`setAssembly(...)` | 分步，**灵活但可能漏设**（漏设则字段为 `null`） |
>
> 注意：**无参构造器存在时，编译器不再强制你传对象**——用错方式会在后续 `writeProduct()` 时踩 `NullPointerException`（虽然本例这两个方法是空的）。

> [!question] 自测
> `readProduct()` 返回 `new Product()`，这是"从数据库读出来"吗？
> → **不是**。它只是**新建了一个空对象**返回，**没有读取任何数据**。这是**未完成的占位实现**（与 `writeProduct()` 空实现一致）。本笔记如实标注，不伪造其"读库"细节。

---

## Product.java

```java
public class Product {
	 private String part1;
	 private String part2;
	 private DataBaseFacade dbfacade;
	 
	 public void setDbfacade(DataBaseFacade dbfacade) {
		 this.dbfacade = dbfacade;
	 }
	 
	 
	 
	 public String getPart1() {
		 return part1;
	 }
	 
	 public String getPart2() {
		 return part2;
	 }
	 
	 public void setPart1() {
		 this.part1 = part1;
	 }
	 
	 public void setPart2() {
		 this.part2 = part2;
	 }
}
```

### 要点解读

**职责**：业务对象（产品），**既是数据载体，又持有门面引用**。

| 成员 | 说明 |
| --- | --- |
| `private String part1;` / `private String part2;` | 业务数据字段 |
| `private DataBaseFacade dbfacade;` | ⚠ **持有门面引用**（注释 ② 说的耦合点） |
| `setDbfacade(DataBaseFacade)` | 注入门面（**只有 setter，没有 getter**） |
| `getPart1()` / `getPart2()` | 读取字段（**门面靠它们实现 read**） |
| `setPart1()` / `setPart2()` | ⚠ **无参数、赋值给自己**，实际无效（见下） |

> [!warning] `setPart1()` / `setPart2()` 是无效的（源码事实，原样标注）
> ```java
> public void setPart1() {
>     this.part1 = part1;    // 右边 part1 就是左边那个字段本身 → 自我赋值，什么都没变
> }
> ```
> **问题**：方法**没有形参**，`part1` 只能解析为**字段自身**，于是 `this.part1 = part1` 等价于 `this.part1 = this.part1`。
> **后果**：调用它**不会改变任何状态**，`part1` 永远保持 `null`（因为没有别的赋值途径）。
> **正确写法**应为 `public void setPart1(String part1) { this.part1 = part1; }`。
> 本笔记**保留原样**，仅标注问题，**不替源码改写**。

> [!note] 为什么 `dbfacade` 只有 setter 没有 getter？
> 因为对象**只需要"用"门面**（调它的 `read/write`），**不需要把门面暴露给外部**。
> 只给 setter = **最小暴露**，符合"尽量少地暴露内部结构"的思路。

> [!tip] 这段代码正好印证了注释 ② 的前半句
> 注释说："**对象要知道 Facade，因为它们要调用 facade 的 read 和 write 函数**"。
> `Product` 里的 `private DataBaseFacade dbfacade;` 就是这句话的**代码证据**——对象为了能自己读写数据库，不得不认识门面。

---

## Assembly.java

```java
public class Assembly {
	 private String part1;
	 private String part2;
	 private DataBaseFacade dbfacade;
	 
	 public void setDbfacade(DataBaseFacade dbfacade) {
		 this.dbfacade = dbfacade;
	 }
	 public String getPart1() {
		 return part1;
	 }
	 
	 public String getPart2() {
		 return part2;
	 }
	 
	 public void setPart1() {
		 this.part1 = part1;
	 }
	 
	 public void setPart2() {
		 this.part2 = part2;
	 }
}
```

### 要点解读

**职责**：业务对象（装配件/部件），**与 `Product` 结构几乎完全相同**。

| 成员 | 与 `Product` 的差异 |
| --- | --- |
| 三个字段 `part1` / `part2` / `dbfacade` | **完全一致** |
| `setDbfacade` / `getPart1` / `getPart2` / `setPart1` / `setPart2` | **完全一致** |
| 代码格式 | 略紧凑（方法之间的空行更少） |

> [!note] 两个业务对象是"复制粘贴式同构"
> `Product` 与 `Assembly` **字段、方法、甚至那个无效的 `setPart1()` 都一模一样**。
> 在本组里，它们的**唯一作用是充当"两种需要被持久化的业务对象"**——用来证明门面可以同时管理多个对象（`DataBaseFacade` 里同时有 `product` 和 `assembly` 两个字段）。
> **它们继承自同一套模板，业务语义上并无区别**（都只有 part1/part2 两个字符串）。

> [!warning] 同样的无效 setter，同样的耦合字段
> `Assembly` 也带着 **①无效的 `setPart1()/setPart2()`** 和 **②对门面的反向引用 `dbfacade`**。
> 这两处与 `Product` **完全一致**，复习时记住"**两个对象都有这两个问题**"即可。

---

## 全组结构总览

```
        ┌──────────────────────────────┐
        │   final DataBaseFacade       │
        │  - product : Product         │──┐ 门面→对象
        │  - assembly : Assembly       │──┤（要用 getter 实现 read/write）
        │  + writeProduct()      (空)  │  │
        │  + writeAssembly()     (空)  │  │
        │  + readProduct()             │  │
        │  + readAssembly()            │  │
        └──────────────────────────────┘  │
                    ▲                     │
                    │ 对象→门面           ▼
                    │（要调 read/write）  ┌──────────────┐   ┌──────────────┐
                    └────────────────────│   Product    │   │  Assembly    │
                       - dbfacade        │ - part1/2    │   │ - part1/2    │
                                         └──────────────┘   └──────────────┘
```

> [!info] 一句话总结本组
> **这是一个"够用就好"的数据库门面：四个读写方法就把持久化收拢了，代价是业务对象反向依赖门面；注释明确说明它适合"较小和刚开始的系统"，并承诺将来"易于重构"。**

> [!tip] 从本组出发的重构路径（对应注释 ③ 的"耦合较小的系统"）
> 1. **去掉 `Product`/`Assembly` 里的 `dbfacade` 字段** → 对象回归纯数据容器（依赖变单向）
> 2. **给门面抽接口**（如 `DataBaseAccessor`），业务层依赖接口 → 符合**依赖倒置原则**，便于测试与替换实现
> 3. **补全 `setPart1(String)` 等 setter 的参数** → 让状态真的可被设置
> 4. 若对象种类继续增多，可演进为 **DAO模式**（每个实体一个 DAO）或 **ORM** 框架

> [!question] 自测（综合）
> 注释说"耦合稍大的系统中不适合"。请说出**两个具体的不适合原因**。
> → ①每个业务对象都要 `new` 或注入一个门面，**类越多、重复越多**；②对象与门面**互相知道**，任一方改动都可能引发另一方改动，且**对象无法脱离门面单独测试/复用**。

## 复习检查清单

1. 本组设计的"优点"（原文注释 ①）是什么？
2. 本组设计的"缺点"（原文注释 ②）是什么？
3. 注释 ② 里说的双向耦合，两个方向分别是什么（谁要知道谁、为什么）？
4. 注释 ③ 说的使用场合是什么？不适合哪种系统？
5. 为什么原文说这种门面"易于重构"？
6. 本组与 13-门面模式注释 ③ 的原则有何冲突？具体体现在哪个字段？
7. `DataBaseFacade` 被什么关键字修饰？这意味着什么？
8. `DataBaseFacade` 有几个构造器？两种装配方式分别是什么？
9. 用无参构造器 + setter 注入时，漏设字段会导致什么后果？
10. `DataBaseFacade` 提供了哪四个数据库方法？
11. `writeProduct()` / `writeAssembly()` 的实际实现是什么？
12. `readProduct()` 返回的是什么？是真的从数据库读吗？
13. `Product` 与 `Assembly` 各有哪些字段？
14. 两个业务对象中的 `dbfacade` 字段有什么访问方法？有 getter 吗？
15. `setPart1()` 存在什么问题？为什么赋值无效？正确写法是什么？
16. 这个无效 setter 在 `Product` 和 `Assembly` 中都存在吗？
17. `Product` 与 `Assembly` 在结构上是什么关系？
18. `Main.main` 的参数名原文写成了什么？
19. 如何改造才能既保留门面的简单、又消除对象对门面的依赖？
20. 从本组出发，可以向哪几个方向重构（列举三个）？
21. "耦合稍大的系统中不适合"的两个具体原因是什么？

## 相关笔记

- [[设计模式]]
- **门面模式**
- [[13-门面模式]]
- **结构型模式**
- **DAO模式**
- **ORM**
- **数据访问层**
- **依赖倒置原则**
- **迪米特法则**
- **Java基础**
