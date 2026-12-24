---
title: "Proxy 和 StraiwayToHeaven：跨越数据库/网络障碍的代理"
source: "8b73cf4617b8144d.txt; ffb075658f9ff3ef.txt; c2dd397b659bd3c3.txt; d1d36c122d457699.txt; 6233ad1876ac4690.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1658
---

# Proxy 和 StraiwayToHeaven：跨越数据库/网络障碍的代理

> [!abstract] 主线
> 这一组来自 Robert C. Martin《敏捷软件开发》中 PROXY 模式一节的"Stairway to Heaven"讨论，核心命题只有一句：
>
> **软件更多的是要解决问题，而不是跨越障碍。**（原文注释第 1 条）
> - **障碍**是什么？把数据从程序移到数据库 = 正在**跨越数据库障碍**；把消息从一台 PC 发到另一台 = 正在**跨越网络障碍**。
> - **怎么解决？** 用 **代理模式**：**在两个作用对象（商品和订单）都不知道的情况下，把 Proxy 插入到它们之间**（客户端透明调用），由它去跨障碍。
> - **反面教材**：`Order.addItemBad` 把商业逻辑和 SQL 概念混在一起，**违反 **SRP**（单一职责原则）**。
>
> 五个文件的分工：`Main` 讲道理 + 演示，`Order` 给正反两例，`Proxy`/`SubjectImp` 是代理结构本体，`DBOrSocketHinder` 是被隔离出去的"障碍细节"。

> [!tip] 定位
> 这是**代理模式**在**架构层面**的意义（不只是"懒加载/权限控制"那种小用法）：**用代理把"业务"与"持久化/通信"解耦**。
> 相关：**SRP**、**SOLID原则**、**门面模式**、**DAO模式**、**依赖倒置原则**。

## 文件清单与角色映射

| 文件 | 类 | 角色 |
| --- | --- | --- |
| `Main.java` | `Main` | 客户端 + **全部设计说明（4 条注释）** |
| `Order.java` | `Order`（另有包级 `Product`、`Item`） | 业务对象，**正例 `addItem` / 反例 `addItemBad`** |
| `Proxy.java` | `Proxy implements Subject` | **代理**：先跨障碍，再调真实业务 |
| `SubjectImp.java` | `SubjectImp implements Subject` | **真实主题（RealSubject）**：纯业务 |
| `DBOrSocketHinder.java` | `DBOrSocketHinder` | **被隔离的障碍细节**（数据库/网络实现） |

> [!warning] 语料缺失声明（两处，均如实标注）
> 1. 代码中使用的 **`Subject`** 接口（`Proxy implements Subject`、`SubjectImp implements Subject`、`Main` 中的变量类型）**未提供 `Subject.java`**。由其用法可判定它是**接口**，声明了 `void business()`。
> 2. `Main` 注释里提到的 **`Straiway 2 Heaven` 模式（应为 Stairway To Heaven）只有一行注释标记，本组语料中没有任何对应实现代码**。笔记不作伪造。

**`Main` 的执行流程与输出：**

```java
Order o = new Order();
o.addItem(new Product(), 100);      // 正例：只做业务，无输出
o.addItemBad(new Product(), 100);   // 反例：方法体空，无输出
Subject proxy = new Proxy();        // 变量声明为抽象 Subject，实际是代理
proxy.business();                   // → 两行输出
```

**完整输出（2 行）：**
```
数据库或网络实现细节
Real Business
```

---

## Main.java

```java
/*
 1.软件更多的是要解决问题而不是跨越障碍(障碍:把数据从程序移到数据库，正在跨越数据库障碍。
	 把消息从一台PC发到另一台，正在跨越网络障碍)	 
*/
public class Main {
	 public static void main(String[] args) {
		 /*
			 1.比较addItem和addItemBad。两者都实现相同的逻辑，而前者忽略数据库的存在，后者完全依赖数据库,
				 是违反SRP的，因为它把商业逻辑和SQL的概念混合。
			 2.Proxy模式有助于程序关注本要解决的问题而不是如何跨越障碍,解决这类问题的方法。他可以在两个作用
				 对象(商品和订单)都不知道的情况下被插入到它们之间(客户端透明调用)，因此可以跨越像数据库和网络这样的障碍。
			 3.在合适的时候使用数据容器-没有方法只有数据的对象，属性用public修饰
			 4.大多数系统无需proxy，但在受着频繁数据库模式或者API变更的庞大系统中，或出现可以运行
				 在许多不同数据库引擎的情况时需要代理。			 
		 */
		 Order o = new Order();
		 o.addItem(new Product(), 100);
		 o.addItemBad(new Product(), 100);
		 // Proxy
		 Subject proxy = new Proxy();
		 proxy.business();		
		 
		 /*
		     Straiway 2 Heaven模式
		 */
		 
	 }
}
```

### 要点解读

**类注释（编号 1）——全篇的立论：**

> *"软件更多的是要**解决问题**而不是**跨越障碍**。
> （障碍：把数据从程序移到数据库，正在跨越**数据库障碍**。把消息从一台 PC 发到另一台，正在跨越**网络障碍**。）"*

> [!note] "问题" vs "障碍" 的区分（本组最核心的思维框架）
> | | 问题（Problem） | 障碍（Barrier） |
> | --- | --- | --- |
> | 是什么 | 业务本身要做的事 | 达成目的不得不穿过的"通道" |
> | 例子 | 向订单中加入指定商品、计算总价 | 把数据存进数据库、把消息发到另一台机器 |
> | 该不该出现在业务代码里 | **应该** | **不应该**（应由代理隔离） |
>
> **好代码里，业务对象应该"忽略数据库的存在"。**

**方法体内注释（编号 1-4）逐条拆解：**

| 编号 | 原文要点 | 解读 |
| --- | --- | --- |
| ① | 比较 `addItem` 与 `addItemBad`：**两者实现相同的逻辑**，前者**忽略数据库的存在**，后者**完全依赖数据库**，**违反 SRP**，因为**把商业逻辑和 SQL 的概念混合** | 正反对照：同样的功能，一个干净一个脏，差别只在"是否掺入 SQL" |
| ② | Proxy 模式有助于程序**关注本要解决的问题**而不是**如何跨越障碍**；它可以在**两个作用对象（商品和订单）都不知道的情况下被插入到它们之间**（**客户端透明调用**），因此可以**跨越数据库和网络这样的障碍** | 给出方案：**对双方透明的插入**——这是代理相对"直接在业务里写 SQL"的关键优势 |
| ③ | 在合适的时候使用**数据容器**——**没有方法、只有数据的对象**，属性用 **public** 修饰 | 一条务实建议：DTO/数据容器不必硬套封装 |
| ④ | **大多数系统无需 proxy**；但在①**受着频繁数据库模式或 API 变更**的**庞大系统**中，②或**可以运行在许多不同数据库引擎**的情况下**需要代理** | 给出**适用边界**，防止过度设计 |

> [!warning] 注释 ③ 与常规"封装"教条冲突——要理解它说的是什么
> 常规 OOP 教学说"字段一律 private + getter/setter"。但原文说**数据容器（只有数据、没有行为的对象）用 public 字段是合适的**。
> 理由很简单：**如果一个对象没有行为（方法），封装就无从谈起**——你无法通过方法保护不变量，因为根本没有不变量。此时 public 字段 + 无方法 = 最诚实的表达。
> 这正是现代 Java 里 **Record类** / DTO 的写法思路。

> [!note] 注释 ④ 是"何时用代理"的硬判据（背下来）
> **不需要代理**：大多数普通系统——直接访问数据库即可，加代理是过度设计。
> **需要代理**：
> 1. **庞大系统** + **频繁的数据库模式 / API 变更** → 代理是隔离变更的缓冲层
> 2. 需要**跑在多种不同数据库引擎上** → 代理屏蔽引擎差异

**方法体代码三步：**

```java
Order o = new Order();
o.addItem(new Product(), 100);       // ① 正例：业务方法（忽略数据库）
o.addItemBad(new Product(), 100);    // ② 反例：被 SQL 污染的方法
Subject proxy = new Proxy();         // ③ 代理演示：类型是 Subject（抽象），实现是 Proxy
proxy.business();
```

> [!warning] `Subject proxy = new Proxy();` —— 客户端**不知道**自己拿到的是代理
> 变量声明为抽象 `Subject`，所以 `proxy.business()` 这行**看起来就是在调真实业务**。
> 代理在内部偷偷先做了"跨障碍"（`hinder.DBorSocketDetail()`）再调真实对象——**客户端完全无感**，这就是注释 ② 说的"**客户端透明调用**"。

> [!info] `Straiway 2 Heaven` 模式
> 原文在 `main` 末尾留了注释 `Straiway 2 Heaven模式`（应为 **Stairway To Heaven**，即"通往天堂的阶梯"，出自 PPP 一书中 PROXY 章节对该问题的命名）。
> **本组语料在此处之后没有任何实现代码**，仅一个注释标记。如实标注为"语料未提供实现"。

---

## Order.java

```java
import java.util.*;
public class Order {
	 private List itsItem = new ArrayList();
	 
	 public void  addItem(Product p, int money) {
		 Item item = new Item(p, money);
		 itsItem.add(item);
	 }
	 
	 public void  addItemBad(Product p, int money) {
		 /*
			 数据库细节细节:向订单中加入指定商品
		 */
	 }
}

class Product{
}

class Item {
	 public Item(Product p, int money) {
		;
	 }
}
```

### 要点解读

**职责**：业务对象，**用正反两个方法对比"是否掺入持久化细节"**。

| 成员 | 说明 |
| --- | --- |
| `private List itsItem = new ArrayList();` | 订单项集合（**原始类型 `List`，未用泛型**） |
| `addItem(Product, int)` | **正例**：`new Item(p, money)` → 加入集合。**完全不提数据库** |
| `addItemBad(Product, int)` | **反例**：方法体**只有一个注释**「数据库细节细节：向订单中加入指定商品」，示意这里要写 SQL |
| `class Product { }` | **包级可见的空类**（非 public），只作占位 |
| `class Item { public Item(Product, int) { ; } }` | 包级可见的订单项，构造器**空实现**（只有一个空语句 `;`） |

> [!note] 正反例对比（注释 ① 的代码化）
> | | `addItem`（好） | `addItemBad`（坏） |
> | --- | --- | --- |
> | 实现的逻辑 | **相同**（向订单加入指定商品） | 相同 |
> | 是否提数据库 | **忽略数据库的存在** | **完全依赖数据库** |
> | 职责 | 单一：只管业务 | 混合：**商业逻辑 + SQL 概念** |
> | 违反的原则 | 无 | **违反 SRP** |
>
> 关键在于：**两者功能一样，坏的那个只是把 SQL 混了进来**——所以问题不在"能不能实现"，而在"职责是否单一"。

> [!warning] 两个源码事实，别当成笔误
> 1. `private List itsItem` 是**原始类型**（raw type），没有写成 `List<Item>`——这是**老式写法**，现代 Java 应加泛型，否则编译会有 unchecked 警告。
> 2. `Item` 构造器体里只有一个 **`;`**（空语句），表示**什么都不做**。这是**示例代码刻意留空**，不是残缺。
> 3. 注释原文写的是「**数据库细节细节**」——**"细节"重复了一次**，属于原文的笔误，本笔记**原样保留、不作修正**。

> [!question] 自测
> `addItemBad` 方法体是空的，为什么还能编译通过、调用后也不报错？
> → 方法体里只有**注释**，没有语句，这在 Java 中是**合法的空方法体**（返回 `void`，无需 `return`）。调用它**什么都不做**，所以无输出、无异常。

---

## Proxy.java

```java
public class Proxy implements Subject {	
	 private SubjectImp si = new SubjectImp();
	 private DBOrSocketHinder hinder = new DBOrSocketHinder();
	 
	 public void business() {
		 hinder.DBorSocketDetail();
		 si.business();
	 }
	 
	 
}
```

### 要点解读

**职责**：**代理本体**——把"跨障碍"和"真业务"串起来。

| 成员 | 说明 |
| --- | --- |
| `implements Subject` | 与真实主题**实现同一接口** → 二者可互换（这是代理能"透明插入"的前提） |
| `private SubjectImp si = new SubjectImp();` | **持有真实主题**（组合，不是继承） |
| `private DBOrSocketHinder hinder = new DBOrSocketHinder();` | **持有障碍处理者**（数据库/网络细节） |
| `business()` | **先跨障碍，后做业务**：`hinder.DBorSocketDetail()` → `si.business()` |

> [!note] 角色 → 类映射
> | 代理模式角色 | 本组类 |
> | --- | --- |
> | Subject（抽象主题） | `Subject`（**源码未提供**） |
> | RealSubject（真实主题） | `SubjectImp` |
> | Proxy（代理） | `Proxy` |
> | Client（客户端） | `Main` |
> | 被隔离的障碍 | `DBOrSocketHinder` |

> [!warning] 本例的顺序是"先障碍后业务"，与虚拟代理相反
> 常见的虚拟代理是"**先返回空壳，需要时才加载真实对象**"（懒加载）。
> 本例是**"先完成跨障碍的动作，再执行真实业务"**——即**前置增强**（类似 **AOP** 的 before advice）。
> 所以别用"懒加载"去套这个例子，它的目的是**把障碍动作从业务代码里挪走**，不是延迟加载。

> [!tip] 两个字段都是 `private` + 直接 `new`——说明什么？
> 说明本例**没有用依赖注入**，代理自己负责创建依赖。
> 优点：代码最短、客户端零感知；缺点：代理与 `SubjectImp`/`DBOrSocketHinder` **编译期绑死**，不易替换和测试。真实项目里通常会改成构造器注入。

---

## SubjectImp.java

```java
public class SubjectImp implements Subject {
	 public void business() {
		 System.out.println("Real Business");
	 }
}
```

### 要点解读

**职责**：**真实主题（RealSubject）**，即"真正要解决的问题"所在。

| 成员 | 说明 |
| --- | --- |
| `implements Subject` | 与 `Proxy` 实现同一接口 |
| `business()` | 纯业务：输出 `"Real Business"` |

> [!note] 这个类的价值在于"它有多干净"
> `SubjectImp` **完全没有数据库、网络、SQL 的任何痕迹**——它只做业务。
> 这正是全篇追求的终点：**让业务对象"忽略数据库的存在"**，障碍交给代理去跨。
> 与 `Order.addItemBad` 形成鲜明对照。

---

## DBOrSocketHinder.java

```java
public class DBOrSocketHinder {
	 public void DBorSocketDetail() {
		 System.out.println("数据库或网络实现细节");
	 }
}
```

### 要点解读

**职责**：**障碍细节的集中地**——所有"数据库或网络的实现细节"都被关在这里。

| 成员 | 说明 |
| --- | --- |
| `DBorSocketDetail()` | 输出 `"数据库或网络实现细节"`，代表跨障碍的具体动作 |

> [!note] 类名解读
> `DBOrSocket` = **数据库** 或 **Socket（网络）**；`Hinder` = **障碍**（呼应注释里"跨越障碍"的措辞）。
> 合起来就是：**"数据库/网络这类障碍"**——这个类就是"障碍"本身的一个具象化占位。

> [!tip] 类名的命名意图
> 把它单独成一个类，而不是写在 `Proxy.business()` 里，是为了强调：**障碍细节应该被隔离成独立的可替换单元**。
> 这样换数据库引擎、换通信协议时，**改的是这个类（或它的实现），`Proxy` 和 `SubjectImp` 都不用动**。

---

## 全组串联：从"混在一起"到"分层隔离"

```
【坏的做法】
Order.addItemBad( )  ──>  业务逻辑 + SQL 概念 混在一个方法里（违反 SRP）

【好的做法】
Main
 └─ Subject proxy = new Proxy()      ← 客户端只认 Subject，透明
        └─ Proxy.business()
              ├─ DBOrSocketHinder.DBorSocketDetail()   ← 跨障碍（可替换）
              └─ SubjectImp.business()                 ← 真业务（干净）
```

> [!info] 一句话总结本组
> **代理模式在这里的价值不是"控制访问"，而是"隔离障碍"——让业务代码只谈业务，让跨越数据库/网络的代码待在代理后面。**

> [!question] 自测（综合）
> 注释说"大多数系统无需 proxy"。如果你在一个**小型内部系统**（数据库稳定、只有一个 MySQL）里引入这套代理，会付出什么代价？
> → 多出 `Subject`/`Proxy`/`DBOrSocketHinder` 三个类和一层间接调用，但**换不来任何隔离收益**（数据库不变更、引擎只有一个）——**纯粹是过度设计**。这正是注释 ④ 要防的。

## 复习检查清单

1. 类注释说的"软件更多的是要 X 而不是 Y"中，X 和 Y 分别是什么？
2. 原文定义的两种"障碍"是什么？各举一例。
3. `addItem` 与 `addItemBad` 实现相同逻辑，区别在哪？
4. 为什么 `addItemBad` 违反 SRP？它混合了哪两样东西？
5. Proxy 模式为什么能"在两个作用对象都不知道的情况下被插入它们之间"？
6. 原文提到的"两个作用对象"具体指什么？
7. 注释 ③ 对"数据容器"的建议是什么？为什么 public 字段在这里是合理的？
8. 注释 ④ 说的大多数系统需要 proxy 吗？
9. 哪两种情况下**需要**代理？
10. `Subject.java` 是否在语料中？`Straiway 2 Heaven` 是否有实现代码？
11. `Main` 中的变量 `proxy` 声明为什么类型？这样写的好处？
12. 程序的完整两行输出是什么？顺序如何？
13. `Order` 的 `itsItem` 用了泛型吗？这属于什么写法？
14. `Item` 的构造器体里只有一个 `;`，这是什么意思？
15. 注释里"数据库细节细节"这个重复是原文的什么问题？笔记如何处理？
16. `addItemBad` 方法体只有注释，为何能编译？
17. `Proxy` 持有哪两个私有字段？分别是什么角色？
18. `Proxy.business()` 的调用顺序是什么？这属于前置增强还是懒加载？
19. 本例中代理模式与"虚拟代理（懒加载）"的用法有何不同？
20. `Proxy` 的两个字段直接 `new`，带来了什么缺点？
21. `SubjectImp` 的价值体现在哪（它有多干净）？
22. `DBOrSocketHinder` 这个类名怎么解读？为什么要单独成类？
23. 在小型稳定系统中引入这套代理会有什么问题？

## 相关笔记

- [[设计模式]]
- **代理模式**
- **结构型模式**
- **SRP**
- **SOLID原则**
- **依赖倒置原则**
- **门面模式**
- **AOP**
- **DAO模式**
- **Java基础**
