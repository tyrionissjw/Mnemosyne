---
title: "Extension（Extension Object 模式源码示例）"
source: "991d4680df2bbc15.txt; b26925b052076e48.txt; 73df1957f8f0db9f.txt; 93ac7cab1bab12f2.txt; e3d20158765106b7.txt; 9672d6ace6c881c9.txt"
author: ""
tags:
  - 设计模式
  - 计算机基础
  - 结构型模式
  - 扩展对象模式
  - 空对象模式
  - Java
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 4046
---

# Extension（Extension Object 模式源码示例）

> [!abstract] 这篇 demo 解决什么问题
> 一套 **Extension Object（扩展对象）模式**的最小实现，包路径 `dp.extension`，共 6 个源文件。
> 解决的问题：**在不改变既有类层次结构的前提下，给对象横向"挂"一批可插拔的功能**（持久化 DB、导出 XML…），并且这些功能**可以在运行时按 key 取出来用**。
> 与 **装饰模式** 的区别一句话：**装饰是"把对象包起来"，扩展对象是"把小对象注册进去、按名字取出来"** —— 装饰者必须和被装饰者同接口，扩展对象则**自成一派接口体系**，完全不必伪装成原对象。
>
> `Main` 注释原话把它定位得很准：**"Extension Object 模式：在本身模型中(product)注册一些 Extension 对象，在运行时通过 key 得到相应的扩展对象执行相应的功能。"**

> [!tip] 阅读顺序
> `ProductExtension`（**一个文件里 4 个类型**：扩展体系的根 + 两个功能子接口 + 空对象）→ `Product`（持有 Map 的主体）→ `PieceProduct` / `AssembleProduct`（两个具体产品 + 各自的扩展实现）→ `Factory`（工厂）—— 最后看 `Main`（含注释与三处 bug）。

---

## 一、文件清单与角色对照

| 源文件 | 角色 | 包可见性 |
|---|---|---|
| `ProductExtension.java` | **扩展体系根接口** + `DBExtension` / `XMLExtension` 子接口 + `BadExtension`（空对象实现） | `public interface ProductExtension` + 3 个包级私有类型 |
| `Product.java` | **主体抽象基类**，持有 extension Map | `public abstract class` |
| `PieceProduct.java` | **具体产品 1**（在构造器里注册自己的扩展） | `public class` + 2 个包级私有扩展实现 |
| `AssembleProduct.java` | **具体产品 2**（**构造器里什么都不注册**，靠工厂注入） | `public class` + 2 个包级私有扩展实现 |
| `Factory.java` | **工厂接口 + `AssemblyFactory` 实现**（负责「new 产品 → 装扩展 → 返回」） | `public interface` + 包级私有实现类 |
| `Main.java` | Client（含 5 条模式说明注释） | `public class` |

> [!note] 本 demo 全部位于 **`package dp.extension;`**
> 这点很重要：`DBExtension`、`XMLExtension`、`BadExtension`、`PieceProduct*Extension`、`AssembleProduct*Extension`、`AssemblyFactory` **都没有 `public` 修饰**，是包级私有。
> 只有 `Main`（同包）能直接 `new AssemblyFactory()`、直接向上转型到 `AssembleProductDBExtension` 等 —— 换到别的包就会「类型不可见」报错。

---

## 二、ProductExtension.java

```java
package dp.extension;

public interface ProductExtension {

}

interface DBExtension extends ProductExtension {
	public void doPersist();
}

interface XMLExtension extends ProductExtension {
	public String getXml();
}

class BadExtension implements ProductExtension {
	
}
```

**要点解读**

- **`ProductExtension` 是一个空的"标记接口"（Extension 体系的顶级父标识接口）**。它本身没有任何方法，作用只有两个：
  1. 作为 **Map 的 value 类型**（`Map<String, ProductExtension>`），让主体能统一存放任意扩展;
  2. 作为子接口的共同父类型，形成**扩展自己的类体系结构**。
- **`DBExtension`**：`doPersist()` —— 持久化能力。
- **`XMLExtension`**：`getXml()` —— 导出 XML 能力。
- **`BadExtension`**：`implements ProductExtension` 且**空实现** —— 这是标准的 **空对象模式（Null Object）**，用途见第四节。

> [!note] 关键设计点 4（Main 注释第 8 行）
> **"对于每个功能，都有一个扩展子接口，子接口继承一个顶级父标识接口，扩展功能自己形成一个类体系结构。"**
> 这条是 Extension Object 与「直接在主体接口上加方法」的根本区别：**功能不是加到 `Product` 上，而是加到一套平行的扩展接口体系里**。
> 好处：新增一种能力（比如 Excel 导出）**完全不用动 `Product` 及其子类**，只需加一个 `interface ExcelExtension extends ProductExtension` 和对应的实现类。

---

## 三、Product.java

```java
package dp.extension;

import java.util.HashMap;
import java.util.Map;

public abstract class Product {
	private Map<String, ProductExtension> its =new HashMap<String, ProductExtension>();
	
	
	public void addExtension(String name, ProductExtension extension) {
		its.put(name, extension);
	}
	
	public ProductExtension getExtension(String name) {
		ProductExtension extension = its.get(name);
		if (extension == null)
			return new BadExtension();
		return extension;
	}
}
```

**要点解读**

| 成员 | 作用 |
|---|---|
| `private Map<String, ProductExtension> its` | **"特定于该对象的扩展对象列表"**（Main 注释第 6 行）。注意是 **`private` 的实例字段** ⇒ **每个产品对象都有自己的一份扩展表**，同一个类的两个实例可以挂不同的扩展 |
| `addExtension(String name, ProductExtension extension)` | 注册：`its.put(name, extension)`。**key 是字符串** ⇒ 同一个 key 后注册的会覆盖先注册的 |
| `getExtension(String name)` | **按名字查找扩展对象**（Main 注释第 6 行） |

> [!note] `getExtension` 为什么返回 `new BadExtension()` 而不是 `null`？
> ```java
> ProductExtension extension = its.get(name);
> if (extension == null)
>     return new BadExtension();   // ← 不是 return null
> return extension;
> ```
> 这是**空对象模式的典型用法**：宁可返回一个"什么都不做的实现"，也不返回 `null`。
> 收益：调用方**不必写 `if (ext != null)`**，直接 `instanceof` 判断或强转即可（`Main` 第 18-21 行就是这样干的）。
> 代价：**每次查不到就 new 一个 `BadExtension`**（浪费），而且**如果调用方忘记判断就强转，会得到 `ClassCastException` 而不是友好的"不支持"**。
> 更好的做法是**返回一个共享的静态单例 `BadExtension.INSTANCE`**，避免反复创建。

> [!warning] 设计缺口：`Product` 是 abstract，却没有定义任何抽象方法
> 整个类只有 Map + 两个方法，**没有任何抽象业务方法**（不像前一篇 `Product` 有 `doBusiness()`）。
> 这不影响 demo 成立（它演示的是"挂扩展"而非"业务"),但意味着本 demo 里 `Product` 除了当容器身份之外**没有业务语义**。

---

## 四、PieceProduct.java

```java
package dp.extension;

public class PieceProduct extends Product {
	public PieceProduct() {
		this.addExtension("db", new PieceProductDBExtension());
		this.addExtension("xml", new PieceProductXMLExtension());
	}
}

class PieceProductDBExtension implements DBExtension {
	@Override
	public void doPersist() {
		System.out.println("db");
	}	
}

class PieceProductXMLExtension implements XMLExtension {

	@Override
	public String getXml() {		
		return "xml";
	}
	
}
```

**要点解读**

- **第一种注册方式：在构造器里自己注册**。`new PieceProduct()` 一出来，就已经带完善整的两条扩展能力：
  - `"db"` → `PieceProductDBExtension`（`doPersist()` 打印 `"db"`）
  - `"xml"` → `PieceProductXMLExtension`（`getXml()` 返回 `"xml"`）
- 注意**具体扩展实现类是包级私有的**：客户端（`Main`）拿到的是"发生了一次 `"db"` → 具体类的绑定"这一事实，却**不需要知道实现类名**（虽然同一个包里其实能看到，靠 `getExtension("db")` 取）。
- 对应 Main 注释第 9 行：**"对于产品对象，产品的顶级是一个抽象父类，对于每一个子产品，上面扩展子接口都针对该对象有一个具体的实现类。"**
  —— 即 **N 个产品子类 × M 种扩展能力 = N×M 个具体扩展类**（本例 2×2 = 4 个）。这是 Extension Object 模式的**代价：类数量按乘积增长**。

> [!warning] 这种做法的隐患：**产品类直接依赖其扩展实现类**
> `PieceProduct` 的构造器里 **`new PieceProductDBExtension()`** —— 主体对扩展是**编译期硬依赖**。
> 后果：加一种扩展就要改 `PieceProduct` 的源码，**主体并没有真正解耦**。
> 这正是 `Main` 第 25-28 行注释要引入工厂的原因（见第六节）。

---

## 五、AssembleProduct.java

```java
package dp.extension;

public class AssembleProduct extends Product {
	 
}

class AssembleProductDBExtension implements DBExtension {
	@Override
	public void doPersist() {
		System.out.println("db");
	}	
}

class AssembleProductXMLExtension implements XMLExtension {

	@Override
	public String getXml() {		
		return "xml";
	}
	
}
```

**要点解读**

- **第二种注册方式：主体什么都不干**。`AssembleProduct` 的**类体是空的**，构造器（默认无参构造）里**一条 `addExtension` 都没有**。
- 它的两个扩展实现类同样存在、同样是包级私有，但**由谁注册？由工厂**（见下一节）。
- 换句话说：`new AssembleProduct()` 得到的是一个**"没有能力的空壳"** —— **`main` 里如果直接 `new AssembleProduct()` 然后 `getExtension("db")`，拿到的是 `BadExtension`，一强转就 `ClassCastException`**。必须用 `AssemblyFactory` 创建才可用。

> [!note] 两种注册方式的正面对比（本 demo 的核心考点之一）

| | `PieceProduct`（自注册） | `AssembleProduct`（工厂注入） |
|---|---|---|
| 注册时机 | **构造器内** `this.addExtension(...)` | 由 `AssemblyFactory.getInstance()` 完成 |
| 主体是否依赖扩展实现类 | **是**（构造器里 new） | **否**（主体类体为空） |
| 新增/替换扩展要不要改主体 | 要 | **不要**（只改工厂） |
| 风险 | 耦合高 | **漏提供服务 = 运行时空对象/强转异常** |

---

## 六、Factory.java

```java
package dp.extension;

public interface Factory {
	public Product getInstance();
}

class AssemblyFactory implements Factory {

	@Override
	public Product getInstance() {
		Product assemble = new AssembleProduct();
		assemble.addExtension("xml", new AssembleProductXMLExtension());
		assemble.addExtension("db", new AssembleProductDBExtension());
		return null;
	}
	
}
```

**要点解读**

- `Factory` 是**工厂方法/抽象工厂的极简版**：只有一个 `getInstance()`。
- `AssemblyFactory` 的职责顺序：
  1. `Product assemble = new AssembleProduct();`
  2. `assemble.addExtension("xml", new AssembleProductXMLExtension());`
  3. `assemble.addExtension("db", new AssembleProductDBExtension());`
  4. 返回（**这里有 bug，见下**）
- 为什么要用工厂？`Main` 第 25-28 行注释说得清楚：
  > **"扩展对象是通过构造函数传入结构对象(PiecePart, Assembly)中的，这在某种程度上让结构对象仍然依赖于扩展对象，因此用一个工厂去创建对象结构对象并装入扩展对象。"**
  即：**把"new 主体 + 装配扩展"这两步收拢到一处**，避免每个客户端都重复这段装配代码，也让主体不再 new 自己的扩展。

> [!warning] 源码 bug 1（严重）：`getInstance()` 返回 `null`
> ```java
> Product assemble = new AssembleProduct();
> assemble.addExtension("xml", ...);
> assemble.addExtension("db",  ...);
> return null;            // ← 应该是 return assemble;
> ```
> **辛辛苦苦装配好的 `assemble` 被丢弃，方法返回 `null`。**
> 后果往下传：`Main` 第 30 行 `Product assemble = factory.getInstance();` 拿到的是 `null`，第 31 行 `assemble.getExtension("db")` 立刻抛 **NullPointerException**。
> 也就是 **`main` 从第 29 行往下必然崩溃**。这不是"我理解不同"，它就是漏写 return 的典型错误。正确写法只有一种：`return assemble;`。

> [!info] 顺带注意注册顺序
> 工厂里先注册 `"xml"` 后注册 `"db"`，而 `PieceProduct` 构造器里是先 `"db"` 后 `"xml"`。
> 由于扩展存在 `HashMap` 里、**取值靠 key**，注册顺序**不影响结果** —— 但如果换成有顺序语义的容器（如 List）就要小心了。

---

## 七、Main.java

```java
package dp.extension;

/*
 1.Extension Object模式:在本身模型中(product)注册一些Extension对象，在运行时通过key得到相应的扩展对象执行相应的功能
 2.它是另一种可以在不改变类层次结构的情况下向类增加功能的方法
 3.层次结构中每个对象都有一个特定的扩展对象列表(product中的itsExtension)，同时，每个对象也提供一个通过名字查找扩展对象的方法(getExtension)
 	扩展对象提供了操作原始层次结构对象的方法。
 4.对于每个功能，都有一个扩展子接口，子接口继承一个顶级父标识接口，扩展功能自己形成一个类体系结构
 5.对于产品对象，产品的顶级是一个抽象父类，对于每一个子产品，上面扩展子接口都针对该对象有一个具体的实现类。

 */
public class Main {

	public static void main(String[] args) {
		Product pieceProduct = new PieceProduct();
		PieceProductDBExtension db = (PieceProductDBExtension) pieceProduct.getExtension("db");
		PieceProductXMLExtension xml = (PieceProductXMLExtension) pieceProduct.getExtension("xml");
		ProductExtension badExtension = pieceProduct.getExtension("aa");
		if (badExtension instanceof BadExtension) {
			System.out.println("bad");
		}
		db.doPersist();
		xml.getXml();

		/*
		 * 扩展对象是通过构造函数传入结构对象(PiecePart,
		 * Assembly)中的，这在某种程度上让结构对象仍然依赖于扩展对象，因此用一个工厂去创建对象结构 对象并装入扩展对象
		 */
		Factory factory = new AssemblyFactory();
		Product assemble = factory.getInstance();
		AssembleProductDBExtension db1 = (AssembleProductDBExtension) assemble.getExtension("db");
		AssembleProductXMLExtension xml1 = (AssembleProductXMLExtension) pieceProduct.getExtension("xml");
		db1.doPersist();
		xml1.getXml();
	}

}
```

**要点解读 —— 逐行拆**

| 行 | 代码 | 说明 |
|---|---|---|
| 15 | `Product pieceProduct = new PieceProduct();` | 构造时**自动注册** `"db"`、`"xml"` 两个扩展 |
| 16 | `(PieceProductDBExtension) pieceProduct.getExtension("db")` | 按 key 取 → 向下强转成具体扩展类型。命中时正常 |
| 17 | `(PieceProductXMLExtension) pieceProduct.getExtension("xml")` | 同上 |
| 18 | `getExtension("aa")` | **查一个不存在的 key** —— `"aa"` 谁都没注册过 → `its.get` 返回 `null` → **`getExtension` 返回 `new BadExtension()`** |
| 19-21 | `if (badExtension instanceof BadExtension) System.out.println("bad");` | 空对象模式的**消费端写法**：用 `instanceof` 识别"没找到"，打印 `"bad"` |
| 22 | `db.doPersist();` | 实际执行 `PieceProductDBExtension.doPersist()` → 打印 `"db"` |
| 23 | `xml.getXml();` | 返回 `"xml"`，**返回值被丢弃**（没赋变量、没打印，等于白调用） |
| 29 | `new AssemblyFactory()` | 拿到工厂（能 new，是因为同包） |
| 30 | `factory.getInstance()` | ⚠️ **返回 null**（见上一节 bug） |
| 31 | `assemble.getExtension("db")` | ⚠️ **NPE** |
| 32 | `(AssembleProductXMLExtension) pieceProduct.getExtension("xml")` | ⚠️ **变量写错**，见下 |
| 33-34 | `db1.doPersist(); xml1.getXml();` | 由于前面已崩溃，**永远不会执行** |

> [!warning] 源码 bug 2：第 32 行 `pieceProduct` 应为 `assemble`
> ```java
> AssembleProductXMLExtension xml1 = (AssembleProductXMLExtension) pieceProduct.getExtension("xml");
> //                                                                ^^^^^^^^^^^^ 从上下文看应该是 assemble
> ```
> 从变量命名（`xml1` 对应 `db1`）和"刚刚才创建 assemble 产品"的语境看，**这里明显是复制上一行时忘了改对象名**。
> 后果也很明确：即便修好了 bug 1，`pieceProduct.getExtension("xml")` 返回的是 **`PieceProductXMLExtension`**，把它强转成 **`AssembleProductXMLExtension`** 必然 `ClassCastException`（两者都实现 `XMLExtension`，但彼此没有继承关系）。

> [!warning] 源码 bug 3（潜在）：强转型风格的脆弱性
> 第 16、17、31、32 行**全部是"先 `getExtension` 再盲目强转"**。这种模式只有在 **key 一定存在且类型一定匹配**时才安全。
> 一旦 key 拼错或产品没注入扩展，`getExtension` 返回 `BadExtension`，强转就 `ClassCastException`。
> 更安全写法：**先 `instanceof` 判断**（就像第 19-21 行对 `badExtension` 做的那样），或者：`if (ext instanceof DBExtension) ((DBExtension) ext).doPersist();`
> —— 注意这个写法还有个好处：**依赖抽象子接口 `DBExtension`，而不是具体类 `PieceProductDBExtension`**，客户端就不必知道产品类型了。

> [!note] 实际能跑出什么？（把 bug 都算进去）

| 阶段 | 行 | 结果 |
|---|---|---|
| 第一段能跑完 | 15-23 | 打印 **`"bad"`**（第 20 行）+ **`"db"`**（第 22 行）;`xml.getXml()` 有返回值但没被使用 |
| 第二段崩溃 | 30-31 | `factory.getInstance()` 返回 `null` → 第 31 行 **NullPointerException** |
| 永远到不了 | 32-34 | NPE 后直接终止 |

> **也就是说：即使修好 bug 1 和 bug 2，`main` 也只有 `bad` 和 `db` 两行可见输出（`getXml()` 的返回值一直被丢弃）**。

> [!note] Main 顶部 5 条模式说明（翻译成可执行的判断标准）

| 条目 | 原话要点 | 落到本 demo 的代码 |
|---|---|---|
| 1 | 在模型对象(product)里**注册**扩展对象，**运行时通过 key 取得**并调用 | `Product.addExtension` / `getExtension`，Map<String, ProductExtension> |
| 2 | **另一种**不改变类层次结构加功能的方法 | 对比 **装饰模式**、**访问者模式** |
| 3 | 每个对象有**一个特定的扩展对象列表**;每个对象提供**按名字查找**的方法;扩展对象**提供操作原对象的方法** | `private Map its` + `getExtension(String)` |
| 4 | 每个功能一个**扩展子接口**，子接口继承**顶级父标识接口**，形成扩展自己的类体系 | `ProductExtension` ← `DBExtension`/`XMLExtension` |
| 5 | 产品顶级是**抽象父类**，每个子产品针对每种扩展接口都有**一个具体实现类** | `Product`(abstract) ← `PieceProduct`/`AssembleProduct`;`PieceProductDBExtension`/… |

---

## 八、模式结构对照表

> [!note] Extension Object 角色 → 本例具体类

| 模式角色 | 本 demo 中的实现 | 说明 |
|---|---|---|
| **Subject / 主体基对象** | `Product`（abstract） | 持有 `Map<String, ProductExtension>`，提供 add/get |
| **ConcreteSubject（具体主体）** | `PieceProduct`、`AssembleProduct` | 两种截然不同的注册策略 |
| **Extension 根接口** | `ProductExtension` | **空标记接口**，统一 Map 的 value 类型 |
| **具体 Extension 子接口** | `DBExtension`（`doPersist()`）、`XMLExtension`（`getXml()`） | 每种能力一个接口，各成体系 |
| **ConcreteExtension（扩展实现）** | `PieceProductDBExtension`、`PieceProductXMLExtension`、`AssembleProductDBExtension`、`AssembleProductXMLExtension` | **2 主体 × 2 能力 = 4 个类**（模式固有代价） |
| **Null Extension（空对象）** | `BadExtension` | `getExtension` 找不到时返回，避免 null |
| **Factory（装配者）** | `Factory` / `AssemblyFactory` | 把「new + 装扩展」收拢一处 |
| **Client** | `Main` | 按 key 取、强转、调用 |

> [!info] 运行时调用链（第一段成功的部分）

```
new PieceProduct()
  └─ 构造器: addExtension("db", new PieceProductDBExtension())
             addExtension("xml", new PieceProductXMLExtension())

pieceProduct.getExtension("db")
  └─ its.get("db") → PieceProductDBExtension   → 强转 → db.doPersist() → 打印 "db"

pieceProduct.getExtension("aa")
  └─ its.get("aa") → null → return new BadExtension()
        → instanceof BadExtension == true → 打印 "bad"
```

---

## 九、何时用 / 何时别用

> [!tip] 该用 Extension Object 的信号
> 1. 需要在**运行时动态增删**对象的功能（装饰模式是静态包装，包好就拆不了）;
> 2. 一个体系需要**一批横向功能**（持久化、导出、校验、打印），这些功能**与主体接口毫无关系**、硬塞进主体会污染它;
> 3. 功能数量**事先不可预知**，不想每加一种就改接口、改所有子类;
> 4. 想让**不同实例拥有不同的功能组合**（`Product` 的 Map 是实例字段，天然支持）。

> [!warning] 别用 / 要小心的地方
> - **类数量按乘积膨胀**：N 个主体子类 × M 种能力 = N×M 个扩展类（`Main` 注释第 9 行就是这个意思）;
> - **类型转换是有风险的**：客户端要 `getExtension` 后强转，**写错 key 或者没能注入 → `ClassCastException`**。必须有 `instanceof` 守卫或统一的空对象处理;
> - **Map + String key 是弱契约**：key 拼错**编译期查不出来**，只能运行时炸（本 demo 的 `"aa"` 就是演示这个）。建议用枚举或常量;
> - 扩展对象默认是**包级私有**，跨包使用要重新设计可见性;
> - 从调用方看，**能力是"隐藏"的**：不读文档根本不知道一个 `Product` 支持哪些 key。

> [!info] Extension Object vs 装饰模式 vs 访问者模式（三者都是"不改动类层次加功能"）

| 对比 | 加功能的方式 | 类型要求 | 能否运行时增删 |
|---|---|---|---|
| **装饰模式** | 包装成同接口的新对象 | 装饰者必须**实现 Component 接口** | 否（包装后一般不拆） |
| **Extension Object（本篇）** | 注册到对象的 **Map**，按 key 取 | 扩展**自成接口体系**，不必实现 Component | **是**（`addExtension` 随时加） |
| **访问者模式** | 把操作放到 Visitor 里，双分派调用 `accept` | 被访问者需提供 `accept(Visitor)` | 否（除非配合本篇的注册表） |

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. Extension Object 模式的**一句话定义**是什么？"另一种不改变类层次结构加功能的方法"具体指什么？
> 2. 为什么 `ProductExtension` 是一个**空接口**？它起什么作用？
> 3. `Product` 里那个 Map 的 key、value 分别是什么类型？它是 static 吗？这决定了什么？
> 4. `getExtension` 查不到时返回什么？为什么这样设计？有什么缺点、怎么改进？
> 5. `PieceProduct` 和 `AssembleProduct` 的**注册方式**有什么差别？各自的利弊？
> 6. **`new AssembleProduct().getExtension("db")` 会得到什么？直接强转会怎样？**
> 7. `Factory` / `AssemblyFactory` 为什么存在？Main 注释怎么解释的？
> 8. **列出本 demo 的三个 bug**（含所在行号与后果）;
> 9. `main` 实际能打印出哪几行？哪些代码永远执行不到？
> 10. `xml.getXml()` 返回了什么？这个返回值被处理了吗？
> 11. 每种主体 × 每种扩展都要有一个具体实现类，本 demo 一共产生了几个具体扩展类？这是模式的什么代价？
> 12. 用 String 当 key 有什么风险？怎么改进？
> 13. 哪些类型是**包级私有**的？如果 `Main` 移到别的包会怎样？
> 14. Extension Object 与装饰模式的核心区别是什么？（从"是否实现同一接口"、"能否运行时增删"两个维度答）
> 15. 本 demo 有 `.java` 文件缺失吗？

---

## 相关笔记

- [[设计模式]]
- **扩展对象模式**
- **装饰模式**
- **访问者模式**
- **空对象模式**
- **工厂方法**
- **单一职责原则**
- [[24-访问者模式]]
- [[Java]]
- [[Decorator]]
