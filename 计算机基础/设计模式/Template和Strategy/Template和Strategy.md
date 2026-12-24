---
title: "Template 和 Strategy：从模板方法到策略模式的演进"
source: "8bc681091b56d9c9.txt; 30b0455580e077af.txt; 7956cb00de00c072.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 642
---

# Template 和 Strategy：从模板方法到策略模式的演进

> [!abstract] 主线
> 这一组三个文件讲的是一个**演进故事**，主线只有一句：
>
> **Template（模板方法）与 Strategy（策略）解决的是同一类问题——把"通用算法骨架"和"算法的具体实现"分开，让通用算法依赖抽象而不是具体实现（遵循 DIP）。**
> 区别在于：**Template 用继承**，派生类与基类**绑定在一起，部分违反了 DIP**；**Strategy 用组合**——把通用方法搬进一个独立的具体类（`AppRunner`），让它**只引用 `App` 接口**，从而彻底解除绑定。
>
> 代码演示的是后者（Strategy 形态）：`AppRunner.run()` 是固定算法骨架，`App.f1()/f2()` 是可替换的具体步骤。

> [!tip] 定位
> 这是理解**模板方法模式**与[[策略模式]]关系的**最短样本**：同一个需求，两种实现，差别只在"继承 vs 组合"。
> 也是理解 **DIP（依赖倒置原则）** 的绝佳小例子——见 **SOLID原则**。

## 文件清单与调用关系

| 文件 | 类 | 在模式中的角色 |
| --- | --- | --- |
| `AppRunner.java` | `AppRunner` | **Context / 通用算法持有者**：固定骨架 `run()` |
| `ConcreteApp.java` | `ConcreteApp` | **ConcreteStrategy / 具体实现**：实现 `f1()`、`f2()` |
| `Main.java` | `Main` | **Client**：装配 `ConcreteApp` → `AppRunner` → 触发 `run()` |

**运行时调用链：**

```
Main.main()
  ├─ new ConcreteApp()          → 赋给 App 类型的变量（面向抽象）
  ├─ new AppRunner(app)         → 构造器注入策略
  └─ ar.run()
        ├─ System.out.println("通用方法")   ← 骨架中的固定部分
        ├─ app.f1()                        ← 委派给策略（输出 "App f1"）
        └─ app.f2()                        ← 委派给策略（输出 "App f2"）
```

**程序输出：**
```
通用方法
App f1
App f2
```

> [!warning] 语料缺失声明
> 本组只有 3 个源文件，但代码中被引用了 **`App`** 这个类型（`ConcreteApp implements App`、`AppRunner` 的字段类型为 `App`）——**`App.java` 并未包含在本次语料中**。
> 从用法可判定它是一个**接口**（被 `implements`、可声明变量类型、且定义了 `f1()`/`f2()` 两个抽象方法），但**其原始声明源码缺失，本笔记不作伪造**。

---

## AppRunner.java

```java
public class AppRunner {
	 private App app;
	 
	 public AppRunner(App app) {
		 this.app = app;
	 }
	 
	 
	 public void run() {
		 System.out.println("通用方法");
		 app.f1();
		 app.f2();
	 }
}
```

### 要点解读

**职责**：持有通用算法骨架，把"变化的部分"委派给注入进来的 `App`。

| 成员 | 作用 |
| --- | --- |
| `private App app;` | 字段类型是**抽象 `App`**，不是任何具体类——这是 Strategy 形态的关键 |
| `AppRunner(App app)` | **构造器注入**：策略在创建对象时就确定 |
| `run()` | **通用算法骨架**：固定步骤 `"通用方法"` + 调用 `app.f1()` + 调用 `app.f2()` |

**关键点：**

1. `run()` 里 `"通用方法"` 是**不变的通用逻辑**，写死在 `AppRunner` 内部；`f1()/f2()` 是**可变的具体步骤**，交给 `App` 的多态实现。
2. `AppRunner` **完全不认识 `ConcreteApp`**——它只依赖 `App` 接口。这正是 Strategy 相对 Template 的核心改进。
3. 想换算法实现？**只需在 `Main` 里换一个 `App` 的实现类**，`AppRunner` 一行都不用改（符合**开闭原则**）。

> [!note] 为什么这就是"把 Template 的通用方法放进一个具体类"
> 原文注释第 3 条说得很直白：**"使用 Strategy 将 template 中通用方法放进一个具体类（apprunner）中"**。
> Template 形态下，通用方法住在**抽象基类**里，具体步骤由子类覆写；Strategy 形态下，通用方法住在 `AppRunner` 这个**独立的具体类**里，具体步骤由 `App` 接口的实现类提供。
> **`AppRunner` 就是"被搬出来的模板方法"。**

> [!tip] 对比记忆
> | | Template（模板方法） | Strategy（策略） |
> | --- | --- | --- |
> | 复用机制 | **继承**（子类 extends 基类） | **组合**（Context 持有接口引用） |
> | 通用方法所在 | 抽象基类 | 独立具体类 `AppRunner` |
> | 抽象步骤所在 | 基类的抽象方法 | `App` 接口的方法 |
> | 绑定关系 | 派生类**与基类绑定** | 实现类与 Context **不绑定** |
> | DIP 遵循度 | **部分违反** | 遵循 |

---

## ConcreteApp.java

```java
public class ConcreteApp implements App {
	 public void f1() {
		 System.out.println("App f1");
	 }
	 
	 public void f2() {
		 System.out.println("App f2");
	 }
}
```

### 要点解读

**职责**：`App` 接口的一个具体实现，提供算法骨架中两个可变步骤的真实行为。

| 成员 | 作用 |
| --- | --- |
| `implements App` | 声明自己是可替换的策略实现之一 |
| `f1()` | 步骤一，输出 `"App f1"` |
| `f2()` | 步骤二，输出 `"App f2"` |

**关键点：**

1. 它是**策略的载体**，本身**不控制流程**——什么时候调用 `f1()`、`f2()`，由 `AppRunner.run()` 说了算。这就是"算法骨架与实现分离"：流程在 Context，内容在 Strategy。
2. 它**不继承任何基类**，因此与通用算法**没有继承耦合**。新增一个 `AnotherApp implements App` 就能扩展，无需动 `AppRunner`。
3. 两个方法都只是 `println`，说明本例的重点是**结构关系**而非业务语义。

> [!warning] 别把"能替换"理解成"必须多变"
> 策略模式的价值不取决于你实际有几个策略实现——**结构上具备可替换性**就已经达到了解耦目的（遵守 DIP）。
> 但也要注意：如果 `f1()/f2()` 永远只有一个实现、且可以预见未来也不会变，那么引入接口 + 组合就是过度设计。

---

## Main.java

```java
/*
 1.Template和Strategy解决的问题是类似的，比如：分离通用的算法和算法具体的实现，有一个通用算法
	 为了遵循DIP，使通用的算法依赖于抽象而不是具体的实现。
 2.Template中派生类和基类绑定，部分违反了DIP
 3.使用Strategy将template中通用方法放进一个具体类(apprunner)中，该类引用App接口，该接口定义了
	 template中基类的抽象方法
*/
public class Main {
	 public static void main(String[] args) {
		 App app = new ConcreteApp();
		 AppRunner  ar = new AppRunner(app);
		 ar.run();		 
	 }
}
```

### 要点解读

**职责**：客户端，负责**装配（选择具体策略 + 注入 Context）**并**启动算法**。

三条注释是本组的**理论核心**，逐条拆解：

| 注释 | 原文要点 | 解读 |
| --- | --- | --- |
| ① | Template 和 Strategy **解决的问题类似**：分离通用算法与算法具体实现；有一个通用算法，**为遵循 DIP，使通用算法依赖于抽象而不是具体实现** | 点明两模式**是同一问题的两种解法**，共同目标是 DIP |
| ② | **Template 中派生类和基类绑定，部分违反了 DIP** | 这是 Template 的代价：子类必须 extends 基类，编译期就绑死了 |
| ③ | 使用 Strategy **将 template 中通用方法放进一个具体类（apprunner）中**，该类**引用 App 接口**，该接口定义了 **template 中基类的抽象方法** | 给出改造路径：基类抽象方法 → `App` 接口；通用方法 → `AppRunner` |

**方法体内的四步装配：**

```java
App app = new ConcreteApp();      // ① 变量声明为抽象类型 App，实例化具体策略
AppRunner ar = new AppRunner(app); // ② 把策略注入 Context（构造器注入）
ar.run();                          // ③ 启动通用算法骨架
```

> [!note] 角色 → 类映射总表
> | 模式角色 | 本组中的类 |
> | --- | --- |
> | Strategy（抽象策略） | `App` 接口（**源码未在语料中**） |
> | ConcreteStrategy（具体策略） | `ConcreteApp` |
> | Context（上下文/通用算法） | `AppRunner` |
> | Client（客户端） | `Main` |
> | （Template 形态下的对照）抽象基类 | —— 已被 `AppRunner` + `App` 取代，本组未给出 |

> [!question] 自测
> 如果把 `App app = new ConcreteApp();` 改成 `ConcreteApp app = new ConcreteApp();`，还能编译运行吗？设计上有什么损失？
> → **能**编译运行（`ConcreteApp` 是 `App` 的子类型，仍可传给 `AppRunner`）。但在 `Main` 里就**直接依赖了具体类**，把耦合从 `AppRunner` 转移到了 `Main`——客户端这一处依赖具体类通常是可接受的（总要有人 `new`），但**领域逻辑类绝不该这么做**。

> [!tip] 一句话判断用 Template 还是 Strategy
> - 可变步骤少、且**本来就该是同一族类的不同变体** → Template（继承够用，代码少）
> - 需要**运行时动态替换算法**、或希望算法实现**完全独立于流程** → Strategy（组合，遵循 DIP）
> - 想彻底避免"派生类与基类绑死" → 选 Strategy

> [!info] 与相关模式的联系
> - **模板方法模式**：本组的"改造前形态"
> - [[策略模式]]：本组的"改造后形态"
> - [[Spring中的模板方法]]：框架里 Template 思想的工程化落地
> - [[工厂模式]]：常与 Strategy 配合，负责"选出并创建那个具体策略"
> - [[依赖注入]]：`AppRunner(App app)` 这种构造器注入是最朴素的 DI 形态

## 复习检查清单

1. Template 和 Strategy 解决的问题是什么？请用一句话概括。
2. 遵循 DIP 在"通用算法"这件事上意味着什么？
3. Template 中"派生类和基类绑定"为什么说是**部分违反**了 DIP？
4. Strategy 是如何改造 Template 的？通用方法被放到了哪个类？
5. `App` 接口对应 Template 形态中的什么？
6. 本组代码中 `App.java` 是否提供？笔记对此如何标注？
7. `AppRunner` 的字段类型是什么？为什么不能写成 `ConcreteApp`？
8. `AppRunner` 通过什么方式拿到策略（注入方式）？
9. `run()` 中哪一部分是"固定"的，哪一部分是"可变"的？
10. `ConcreteApp` 实现了哪些方法？它是否控制调用流程？
11. 程序的完整输出是什么（三行）？
12. `Main` 里装配对象的三步分别是什么？
13. 想更换算法实现时，需要修改哪些类？哪些类不用改？
14. 为什么说 `AppRunner` 就是"被搬出来的模板方法"？
15. 继承 vs 组合，在本组中分别对应哪个模式？
16. 什么时候用 Template 更合适？什么时候该选 Strategy？
17. 如果 `f1()/f2()` 永远只有一个实现，引入 Strategy 会有什么问题？
18. 把 `App app = new ConcreteApp()` 改成 `ConcreteApp app = ...` 能否运行？设计上损失什么？
19. Strategy 模式通常和哪个创建型模式配合使用来创建具体策略？
20. 说出本组中 Strategy 的四个角色分别对应的类。

## 相关笔记

- [[设计模式]]
- **模板方法模式**
- [[策略模式]]
- **行为型模式**
- **SOLID原则**
- **依赖倒置原则**
- [[依赖注入]]
- [[工厂模式]]
- [[Spring中的模板方法]]
- **Java基础**
