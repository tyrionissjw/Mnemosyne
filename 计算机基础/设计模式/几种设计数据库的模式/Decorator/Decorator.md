---
title: "Decorator（装饰模式源码示例 / 几种设计数据库的模式）"
source: "13943172508cbcd0.txt; ef51620cd8a5420b.txt; bb6959151bdd5b15.txt; 82f31092caa903cb.txt; df03050c22a01e57.txt; 1b9254ecbe6e6167.txt"
author: ""
tags:
  - 设计模式
  - 计算机基础
  - 结构型模式
  - 装饰模式
  - 单一职责原则
  - Java
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 4141
---

# Decorator（装饰模式源码示例 / 几种设计数据库的模式）

> [!abstract] 这篇 demo 解决什么问题
> 目录下有 **两套互不相干的装饰模式演示**，各自解决一种「不想改既有类就想加功能」的痛点：
> 1. **DBDecorator 路线**（`Product` 系）：给业务对象**加上"读写数据库"的能力**。可以在**不修改 `ConcreteProduct`** 的前提下，让它在做业务前后自动 read/write DB;
> 2. **LoudDialModerm 路线**（`Moderm` 系）：给调制解调器加"**大声拨号**"能力。`Main` 的长注释用**三种失败方案**做反衬，最后给出装饰模式作为正解 —— 这一段是整篇最有价值的内容。
>
> 装饰模式的核心命题（`Main` 首行注释）：**"另一种不改变**类层次结构**为类增加功能的方法。"**

> [!tip] 阅读顺序
> `Moderm`（接口 + 三个同文件内的实现类）→ `LoudDialModerm` → `Main`（先读那三段注释）→ `ConcreteProduct` → `ProductDecorator` → `DBDecorator`。
> **优先级：把 `Main` 里三种候选方案的对比读懂，比记代码更重要。**

---

## 一、文件清单与角色对照

| 源文件 | 所属演示 | 装饰模式角色 |
|---|---|---|
| `Moderm.java` | LoudDial 路线 | **Component（抽象构件）** = `Moderm` 接口；**ConcreteComponent（具体构件）** = `HayezModerm` / `ZoomModerm` / `ErnleModerm` |
| `LoudDialModerm.java` | LoudDial 路线 | **Decorator（装饰者）** |
| `Main.java` | **两条路线共用** | Client（含大段设计推演注释） |
| `ConcreteProduct.java` | DBDecorator 路线 | **ConcreteComponent（具体构件）** |
| `ProductDecorator.java` | DBDecorator 路线 | **Decorator（抽象装饰类）** |
| `DBDecorator.java` | DBDecorator 路线 | **ConcreteDecorator（具体装饰者）** |

> [!warning] 语料缺口（如实标注，不推测）
> **`Product` 接口的源码未提供**。从 `ConcreteProduct implements Product`、`ProductDecorator implements Product` 以及两者的 `doBusiness()` 方法，只能推断它至少声明了 `void doBusiness()`，其余成员一概不知，**此处不编造**。

> [!note] 一个文件里装了 4 个类型
> `Moderm.java` 里有 **1 个 public 接口 + 3 个包级私有类**（`HayezModerm`/`ZoomModerm`/`ErnleModerm`）。Java 规定一个 `.java` 只能有 **1 个 public 顶层类型**，所以文件名必须叫 `Moderm.java`；另外三个**没有 public 修饰**，只能被**同包**（本例为默认包）访问。读的时候别把文件名和类数量搞混。

---

## 二、Moderm.java

```java
public interface Moderm {
	 public void dial();
	 public void setVolumn(int v);
}

class HayezModerm implements Moderm {
	 public void dial() {
		 ;
	 }
	 
	 public void setVolumn(int v) {
		 ;
	 }
}

class ZoomModerm implements Moderm {
	 public void dial() {
		 ;
	 }
	 
	 public void setVolumn(int v) {
		 ;
	 }
}

class ErnleModerm implements Moderm {
	 public void dial() {
		 ;
	 }
	 
	 public void setVolumn(int v) {
		 ;
	 }
}
```

**要点解读**

- `Moderm` = **抽象构件（Component）接口**，只有两个方法：`dial()`（拨号）、`setVolumn(int v)`（设置音量）。
- 三个实现类 `HayezModerm` / `ZoomModerm` / `ErnleModerm` 代表**不同厂商/型号的调制解调器**（Hayes 是真实的调制解调器厂商名）。
- **三个实现的方法体都是一个孤立的分号 `;`** —— 即**空实现**（合法 Java 语句）。说明这份 demo **不在意 modem 怎么做**，只关注**装饰者怎么包装它**。
- 它们存在的意义：**证明同一个 `LoudDialModerm` 可以装饰任意一个 `Moderm` 实现**，这正是"装饰比继承灵活"的证据。

> [!warning] 命名问题（源码如此，如实标注）
> - **`Moderm` 应为 `Modem`**（调制解调器）;`LoudDialModerm` 也跟着拼错了;
> - **`setVolumn` 应为 `setVolume`** —— 而且**连 demo 自己的注释都对不上**：`Main` 注释里写的是 `m.setVolume(11)` / `setVolume(11)` / `setVolume(0)`，**代码里却是 `setVolumn`**。这是一处真实的**注释与代码不一致**;
> - `Hayez`/`Ernle` 大概率是 `Hayes`/`Ernie` 的拼写偏差。
> 这些不影响编译运行，但**别把它们当成正确的命名习惯记住**。

---

## 三、LoudDialModerm.java

```java
public class LoudDialModerm implements Moderm {
	 private Moderm itsModerm;
	 
	 public LoudDialModerm(Moderm itsModerm) {
		 this.itsModerm = itsModerm;
	 }
	 
	 public void dial() {
		 itsModerm.setVolumn(100);
		 itsModerm.dial();
	 }
	 
	 public void setVolumn(int v) {
		 itsModerm.setVolumn(v);
	 }
}
```

**要点解读 —— 这就是装饰者的标准形态**

| 要素 | 本类的实现 | 说明 |
|---|---|---|
| **实现同一接口** | `implements Moderm` | 装饰者和被装饰者**类型兼容**，可以一层套一层，也可以直接扔给原本要 `Moderm` 的地方 |
| **持有被装饰对象引用** | `private Moderm itsModerm;` | 用一个成员变量记住"我包装的是谁" |
| **构造注入** | `LoudDialModerm(Moderm itsModerm)` | 构造器接收 **`Moderm` 接口**而非具体类 → 能装饰任意实现（这正是反驳"方案③ 继承+模板方法"的关键） |
| **增强的方法** | `dial()` | 先 `setVolumn(100)` 强制把音量拉满，再转发 `dial()` —— **"大声拨号"这个需求被完整封装在这两行里** |
| **纯转发的方法** | `setVolumn(int v)` | 不改行为，直接转给被包装对象。**这是所有装饰者都要付的成本：接口有几个方法，就得写几个转发** |

**调用顺序**（`decoratorModerm.dial()`）：

```
decoratorModerm.dial()
  → itsModerm.setVolumn(100)     // 装饰者加入的行为：音量拉到 100
  → itsModerm.dial()             // 转发给真正的 modem
```

> [!note] 为什么这就解决了"响不响"的需求？
> **要不要听拨号声，由客户端决定要不要包一层**：
> - 想听声 → `new LoudDialModerm(m)`，得到一个大声版 modem;
> - 不想听 → **直接用 `m`**，完全不引入 `LoudDialModerm`。
> `Moderm` 的**类层次结构一个字都没动**，也不需要任何 `if (wantsLoudDial)` 判断。
> 对照 `Main` 注释第 51-52 行的总结：**"使用者的突然想法不应该影响 Moderm 结构;另外因为根据 SRP 原则，大声拨号的需求和调制解调器的内在功能没关系，所以它不应该成为调制解调器的一部分。"**

---

## 四、Main.java

```java
/*
	 另一种不改变类层次结构为类增加功能的方法。
*/
public class Main {
	 public static void main(String[] args) {
		 /*
		 1.可以使用两种方式进行装饰。装饰一个业务对象并赋予read和write方法，或者装饰
		 一个知道如何读写自身的数据库对象并赋予它业务规则，后一种方法在使用面向对象数据库
		 时是很有用的。
         */
		 Product p = new ConcreteProduct();
		 Product decorator = new DBDecorator(p);
		 decorator.doBusiness();
		 
		 /*
			 1.对于Moderm类层次，如果有以下需求:
				 假设有一个有很多使用者的应用程序，每一个使用者都可通过计算机要求通过改程序利用调制解调器呼叫另一台计算机。
				 但是有些用户希望听到拨号声，有些则不。
			 对此，可以有以下设计：
				 ①通过在代码中每一处对调制解调器拨号(Moderm的dial方法)的地方询问使用者是否希望听声，代码如下				 	
					 ...
					 Moderm m = user.getModerm();
					 if (user.wantsLoudDial())
						 m.setVolume(11);
					 m.dial(...);
					 ...
				     缺点：代码重复出现在应用程序中
				 ②在每个Moderm的子类中设置一个是否听声的标志，dial方法中根据标志去设置音量
					 ...
					 private boolean wantsLoudDial = false;
					 public void dial() {
						 ...
						 if (wantsLoudDial)
						  setVolume(11);
						 else
						   setVolume(0);
					 }
					 ..
					 缺点：Moderm的子类中必须都有这段代码，Moderm新子类的编写者必须记住这段代码。
				 ③对于实现②的缺点(依赖程序员记忆)，使用Template重构Morderm将其从一个接口变为一个抽象类。
				  让它持有wantsLoudDial实例变量，并且在它的dial函数中先检测完该变量后再去调用真正的dial函数dialForReal
				  ...
				  public void dial() {
					 ...
					 if (wantsLoudDial)
						 setVolume(11);
					 else 
						 setVolume(0);
					 dialForReal();	 
				  }
				  缺点：使用者的突然想法不应该影响Moderm结构，另外因为根据SRP原则，大声拨号的需求和调制解调器的内在功能没关系，所以
				  它不应该成为调制解调器的一部分。				  				  
		 */
		 /*
			 Decorator模式对以上问题的解决.
		 */	
		 Moderm m = new HayezModerm();
		 Moderm decoratorModerm = new LoudDialModerm(m);
		 decoratorModerm.dial();
	 }
}
```

**要点解读 —— 代码本体（只有 6 行）**

| 行 | 代码 | 说明 |
|---|---|---|
| 11 | `Product p = new ConcreteProduct();` | 造一个**裸的**业务对象 |
| 12 | `Product decorator = new DBDecorator(p);` | **把裸对象包进装饰者**，变量类型仍是 `Product` —— 客户端看不出被包了几层 |
| 13 | `decorator.doBusiness();` | 一次调用，触发 read → 业务 → write 的完整链路 |
| 57 | `Moderm m = new HayezModerm();` | 造一个真实的 modem（空实现） |
| 58 | `Moderm decoratorModerm = new LoudDialModerm(m);` | 包一层装饰者 |
| 59 | `decoratorModerm.dial();` | 调 `dial()`，装饰者先调音量再拨号 |

**实际输出**：
```
read DB
doBusiness
write DB
```
（`LoudDialModerm` 那条链路因为 `HayezModerm` 的方法体是空的，**没有任何输出**。）

> [!note] 【本篇核心】三种失败方案 vs 装饰模式（必背对比表）

| 方案 | 做法 | 缺点（注释原话） |
|---|---|---|
| **① 调用点加 if** | 每一处调 `dial()` 前都写 `if (user.wantsLoudDial()) m.setVolume(11);` | **"代码重复出现在应用程序中"** —— 有多少个拨号点就要写多少遍，漏一处就行为不一致 |
| **② 子类加标志位** | 每个 `Moderm` 子类里加 `private boolean wantsLoudDial`，`dial()` 里按标志设音量 | **"Moderm 的子类中必须都有这段代码，Moderm 新子类的编写者必须记住这段代码"** —— 依赖人的记忆，必然出错 |
| **③ 模板方法（改为抽象类）** | 用 Template 把 `Moderm` 从接口改成抽象类，持有 `wantsLoudDial`，`dial()` 里判断后调 `dialForReal()` | **"使用者的突然想法不应该影响 Moderm 结构;另外因为根据 SRP 原则，大声拨号的需求和调制解调器的内在功能没关系，所以它不应该成为调制解调器的一部分"** |
| **✓ ④ 装饰模式** | `new LoudDialModerm(m)`，把"大声"作为**可选项**包在外面 | `Moderm` 层次不动、不需要判断标志、符合 **单一职责原则**、可任意组合 |

> [!warning] 记忆要点：为什么③（模板方法）也不行？
> ③ 看起来解决了"要记住"的问题（逻辑上提到父类了），但它**把一个跟调制解调器无关的需求塞进了调制解调器的类层次**。
> **判定标准两条**：(a) **这个需求属于谁？** 大声拨号是"使用者偏好"，不是 modem 的内在功能 → 违反 SRP;(b) **这个需求是可选的吗？** 是 → 不该成为基类的一部分，否则**所有子类都被迫背上**。
> 注释还写错了一处拼写：`Morderm`（第 40 行）应为 `Moderm`。

> [!note] DBDecorator 那边的两种装饰方向（Main 注释第 6-9 行，很容易被忽略）
> "**可以使用两种方式进行装饰**：
> 1. **装饰一个业务对象并赋予 read 和 write 方法** ← 本 demo 走这条路（`DBDecorator` 包 `ConcreteProduct`）;
> 2. **装饰一个知道如何读写自身的数据库对象并赋予它业务规则** ← 反向：给数据库对象加业务规则;
> 注释明确说：**"后一种方法在使用面向对象数据库时是很有用的"**（对象能自己持久化，再把业务规则装饰上去）。
> 这解释了为什么这条路放在标题叫「几种设计数据库的模式」的目录下。

---

## 五、ConcreteProduct.java

```java
public class ConcreteProduct implements Product {
	 public void doBusiness() {
		 System.out.println("doBusiness");
	 }
}
```

**要点解读**

- **具体构件（ConcreteComponent）**：最朴素的业务对象，`doBusiness()` 只打印一行。
- **它对数据库一无所知** —— 不 import 任何 DAO、不持有 Connection。DB 读写能力是**后来被包装上去的**，这是装饰模式与"在类里写 persistence 代码"的根本差别。
- 符合 SRP：只负责业务规则，持久化是别人的事。

---

## 六、ProductDecorator.java

```java
public abstract class ProductDecorator implements Product {
	 private Product p;
	 
	 public ProductDecorator(Product p) {
		 this.p = p;
	 }
	 
	 public void doBusiness() {
		 p.doBusiness();
	 }
}
```

**要点解读 —— 抽象装饰类为什么是 abstract**

| 要素 | 本类的实现 | 说明 |
|---|---|---|
| `implements Product` | ✓ | 保证装饰者和 `ConcreteProduct` **类型可互换**，客户端拿到的永远是 `Product` |
| `private Product p;` | ✓ | 持有**被装饰对象**，注意是**接口类型 `Product`**（与 `LoudDialModerm` 里持有 `Moderm` 接口一致，都是"面向抽象"） |
| 构造器 `ProductDecorator(Product p)` | ✓ | 由子类通过 `super(p)` 调用并注入 |
| `doBusiness()` 转发给 `p.doBusiness()` | ✓ | **默认实现 = 纯转发**，本身不加任何行为 |
| `abstract` 修饰 | ✓ | 它**没有也不应该有独立实例**，只能被具体装饰者继承 |

> [!note] 这里是它与 `LoudDialModerm` 的差别 —— 值得对比着记
> **`LoudDialModerm` 没有抽象基类**，直接 `implements Moderm` 搞定；**DBDecorator 路线多了一层 `ProductDecorator` 抽象基类**。
> 差别在于：**要装饰的方法只有 1 个且装饰者只有一个时，抽象基类是多余的**；当产品线跨度大、装饰者很多时，抽出一个 `abstract ProductDecorator` 有好处：
> - 所有装饰者共享"持有引用 + 转发"这段样板代码;
> - **新增 `Product` 接口方法时，只需在 `ProductDecorator` 里加一个转发方法**，所有装饰者自动 OK（否则每个装饰者都要改）。
> 也就是说：**抽象装饰类是对"接口方法数量爆炸"的一种保险**。

---

## 七、DBDecorator.java

```java
public class DBDecorator extends ProductDecorator {	 
	 public DBDecorator(Product p)  {
		 super(p);
	 }
	 
	 public void doBusiness() {
		 read();
		 super.doBusiness();
		 write();
	 }
	 
	 // readDB
	 public void read() {
		 System.out.println("read DB");
	 }
	 
	 // writeDB
	 public void write() {
		 System.out.println("write DB");
	 }
	 
}
```

**要点解读 —— 具体装饰者如何"加功能"**

- `extends ProductDecorator`，构造器**唯一的动作是 `super(p)`** —— 把被装饰对象交给基类保存。自己**不重复持有引用**。
- **`doBusiness()` 的三段式结构**（这是具体装饰者的标准写法）：

```
DBDecorator.doBusiness()
  ├─ read()                    ← 新增职责：读 DB，打印 "read DB"
  ├─ super.doBusiness()        ← 调用抽象父类 → p.doBusiness() → ConcreteProduct 打印 "doBusiness"
  └─ write()                   ← 新增职责：写 DB，打印 "write DB"
```

- **`super.doBusiness()` 而不是 `p.doBusiness()`**：因为 `p` 是**基类的 private 字段**，子类拿不到，只能通过父类的转发方法访问。这个细节解释了为什么要有 `ProductDecorator` 这层。
- `read()` / `write()` 是**装饰者自己新增的方法**（`Product` 接口里没有），这就是注释说的"**赋予 read 和 write 方法**"。注意：**由于变量声明类型是 `Product`，这两个新方法客户端直接调用不到**——它们只在 `doBusiness()` 内部被调用。

> [!warning] 易错点：装饰者新增的方法对客户端是"看不见的"
> ```java
> Product decorator = new DBDecorator(p);
> decorator.read();        // ← 编译错误！Product 接口里没有 read()
> ((DBDecorator)decorator).read();   // 必须向下强转才行
> ```
> 这正是装饰模式 vs 继承的一个代价：**一旦用接口类型接住装饰后的对象，装饰者新增的方法就不可见了**。
> 所以装饰模式的正确姿势通常是**只覆写 Component 已有的方法**（本 demo 的 `doBusiness()`），新增方法只作为内部实现细节使用。

---

## 八、模式结构对照表

> [!note] 装饰模式角色 → 本例具体类（两条路线对照）

| 模式角色 | DBDecorator 路线 | LoudDialModerm 路线 |
|---|---|---|
| **Component（抽象构件）** | `Product`（⚠️ 源码未提供） | `Moderm` |
| **ConcreteComponent（具体构件）** | `ConcreteProduct` | `HayezModerm` / `ZoomModerm` / `ErnleModerm` |
| **Decorator（抽象装饰类）** | `ProductDecorator`（abstract） | **无**（直接实现接口） |
| **ConcreteDecorator（具体装饰者）** | `DBDecorator` | `LoudDialModerm` |
| **Client** | `Main`（第 11-13 行） | `Main`（第 57-59 行） |

> [!info] 两条链路的完整对象图

```
DBDecorator 路线                          LoudDialModerm 路线
┌──────────────┐                          ┌──────────────────┐
│ DBDecorator  │ ──引用(经父类)──→        │ LoudDialModerm   │ ──itsModerm──→
│ extends      │                          │ implements Moderm│
│ ProductDecorator                        └──────────────────┘
│ extends/implements Product │                    │
└──────────────┘    │                              ↓
                    ↓                        HayezModerm (ConcreteComponent)
            ConcreteProduct (ConcreteComponent)
```

---

## 九、何时用 / 何时别用

> [!tip] 该用装饰模式的信号
> 1. 想**在不影响其他对象的前提下、动态地给单个对象添加职责**，且这些职责**可以撤销**（不包这层就没了）;
> 2. 需求是**可选的、偶发的**（如"有些用户想听拨号声"）—— 用继承会让所有子类都背上这个职责;
> 3. 不能用**继承**的场景（类被 `final` 修饰，或类层次已很臃肿）;
> 4. 想要**多种职责任意组合**（理论上可以 `new A(new B(new C(target)))`）。

> [!warning] 别用 / 要小心的地方
> - **接口方法多时，转发代码很啰嗦**：装饰者必须覆写（转发）Component 的全部方法。这也是本 demo 抽出 `ProductDecorator` 的原因;
> - **装饰者新增的方法对客户端不可见**（见第七节 warning）;
> - **大量小对象**：层层包装会产生很多只有一两个方法的小类，调试时堆栈会很长;
> - **层层嵌套后的 equals/identity 问题**：装饰对象和原对象不是同一个实例，用 `==` 或做身份比较时会踩坑。

> [!info] 装饰 vs 代理 vs 适配器（一句话区分）

| 对比 | 区别 |
|---|---|
| vs **代理模式** | 装饰**加功能**，可由客户端**层层叠加**;代理**控制访问**，一般单层。**二者结构几乎一模一样，区别只在意图** |
| vs **适配器模式** | 适配器**换接口**（让不兼容的接口能一起工作）;装饰**保持接口不变，加行为** |
| vs **继承 / 模板方法** | 继承是**编译期静态**、对所有实例生效且不可逆;装饰是**运行期动态**、 per-object、可组合 |

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. 这个目录下有**两套**装饰演示，分别是哪两个套？各解决什么需求？
> 2. `Main` 里列出的**三种失败方案**（if 判断 / 子类标志位 / 模板方法）各自的缺点原话是什么？
> 3. 为什么方案③（改成抽象类 + 模板方法）也不可取？用 **SRP** 怎么说？
> 4. 装饰模式的四条适用判断标准是什么（对着"会不会污染类层次、是不是可选需求"说）？
> 5. `LoudDialModerm` 凭什么能"给对象加功能"？它的三个结构要素是什么？
> 6. `LoudDialModerm` 与 `ProductDecorator` 在结构上最大的差别是什么？为什么后者要额外的抽象基类？
> 7. 为什么 `DBDecorator.doBusiness()` 里写的是 `super.doBusiness()` 而不是 `p.doBusiness()`？
> 8. `DBDecorator` 那一路的完整打印输出顺序是什么？共几行？
> 9. `LoudDialModerm` 那一路执行后有输出吗？为什么？
> 10. 为什么 `Product decorator = new DBDecorator(p);` 之后不能直接 `decorator.read()`？怎么才能调到？
> 11. `Moderm.java` 一个文件里放了几个类型？为什么必须叫这个名字？那三个 modem 类的访问修饰符是什么？
> 12. 本 demo 里有哪些**拼写不一致**的地方（`Moderm`/`Modem`、`setVolumn`/`setVolume`、`Hayez`/`Hayes`、注释 `Morderm`）？
> 13. **音量值的矛盾**：注释里写 `setVolume(11)`，`LoudDialModerm.dial()` 里实际写的是多少？
> 14. 哪个源文件缺失？它的 `doBusiness()` 是依据什么推断出来的？
> 15. `Main` 注释提到的"反向装饰"（装饰数据库对象 + 业务规则）在什么场景下有用？

---

## 相关笔记

- [[设计模式]]
- **装饰模式**
- **代理模式**
- **适配器模式**
- **单一职责原则**
- [[开闭原则]]
- **模板方法**
- [[Java]]
- [[Extension]]
- [[10-装饰模式]]
- [[11-代理模式]]
- [[8-适配器模式]]
- [[17-模板方法]]
- **继承**
- **类层次结构**
- [[面向对象设计原则]]
