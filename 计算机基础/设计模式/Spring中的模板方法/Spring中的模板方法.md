---
title: "Spring 中的模板方法：Main.java / SpringTemplate.java 源码解读"
source: "26a4d7ce4e36ea36.txt; a532307dbe158195.txt"
tags:
  - 计算机基础
  - 设计模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1391
---

# Spring 中的模板方法：Main.java / SpringTemplate.java 源码解读

> [!abstract] 主线
> 这一组讲的是一个非常实用的工程结论：**Spring 用"回调"替代了传统模板方法里的"继承"**。
> 传统**模板方法模式**要定制一个步骤，必须 `extends` 抽象类、覆写基本方法；Spring 的做法是——**模板方法还是那个模板方法（`execute`），但可变步骤由调用方通过 callback 现场传入（`new SpringCallBack(){ doPrimary(...) }`）**。
> 注释第 3 条一句话点题：**体现了 Spring "依赖优于继承"的思想。**
>
> 本组还给出了**适用边界**（注释第 4 条）：步骤多、每个步骤都要真正实现时用 callback 会很丑（要传多个回调 + 内部类语法难看）——这才是判断"用经典模板方法还是 Spring 式回调"的硬标准。

> [!tip] 定位
> 这是 **模板方法模式** 在框架层面的工程化落地，也是理解 **Spring 的 `JdbcTemplate` / `TransactionTemplate` / `RestTemplate`** 为什么长那样的钥匙——它们的 `execute(...)` 里都塞了一个回调。相关：**回调模式**、[[策略模式]]、**依赖倒置原则**。

## 文件清单

| 文件 | 类 | 角色 |
| --- | --- | --- |
| `SpringTemplate.java` | `SpringTemplate` | **模板类**：`execute()` 是模板方法，`load1()` 是商业方法 |
| `Main.java` | `Main` | **客户端**：创建模板、调用商业方法 |

> [!warning] 语料缺失声明
> 代码中使用了类型 **`SpringCallBack`**（`execute` 的参数类型、`load1` 中匿名内部类的父类型），但 **`SpringCallBack.java` 未在本次语料中提供**。
> 由其用法可判定：它是一个**接口或抽象类**，定义了 `Object doPrimary(Object arg1)` 这个抽象方法（原文注释称 `doPrimary` 为"传统模板方法的**基本方法**"）。**其原始声明源码缺失，本笔记不作伪造。**

## 执行时序与输出

```
Main.main()
  ├─ new SpringTemplate()
  └─ template.load1("TEST", 1)
         ├─ println("pre business")                       ← 商业方法的前置处理
         └─ execute(new SpringCallBack(){...}, "TEST", 1)
                ├─ println("arg1: TEST")
                ├─ result = callBackArg.doPrimary("TEST")
                │        └─ println("自己的商业逻辑")      ← 回调里的定制逻辑
                │        └─ return arg1  →  "TEST"
                ├─ println("result: TEST")
                ├─ println("arg2: 1")
                └─ return result
```

**完整输出（5 行）：**
```
pre business
arg1: TEST
自己的商业逻辑
result: TEST
arg2: 1
```

---

## SpringTemplate.java

```java
public class SpringTemplate {
	/*
		 模板方法
	*/	
	 public Object execute(SpringCallBack callBackArg, String arg1, int arg2) {
		 System.out.println("arg1: "+arg1);
		 Object result  = callBackArg.doPrimary(arg1);
		 System.out.println("result: "+result);
		 System.out.println("arg2: "+arg2);
		 return result;
	 }
	 	 
	 
     /*
		 商业方法1
	 */
	 public Object load1(String arg1, int arg2) {
		 System.out.println("pre business");
		 return execute(new SpringCallBack() {
			 public Object doPrimary(Object arg1) {
				 System.out.println("自己的商业逻辑");
				 return arg1;
			 }
		 },arg1, arg2) ;		 
	 }
}
```

### 要点解读

**两个方法的分工：**

| 方法 | 注释标注 | 对应传统模板方法的角色 | 职责 |
| --- | --- | --- | --- |
| `execute(SpringCallBack, String, int)` | 模板方法 | **模板方法（Template Method）** | 固定流程：打印参数 → 调 `doPrimary` → 打印结果 → 返回 |
| `load1(String, int)` | 商业方法1 | **对外业务入口** | 做前置处理 `"pre business"`，再**现场造回调**并调用 `execute` |
| `SpringCallBack.doPrimary(Object)` | （外部类型） | **基本方法（Primitive Method）** | 由调用方定制的那一步 |

**`execute` 内部四步（这就是"不变的算法骨架"）：**

```java
System.out.println("arg1: "+arg1);        // ① 前置：使用 arg1
Object result = callBackArg.doPrimary(arg1); // ② 委派：把可变步骤交给回调
System.out.println("result: "+result);    // ③ 后置：处理回调返回值
System.out.println("arg2: "+arg2);        //     （arg2 在骨架里使用）
return result;                            // ④ 返回结果
```

> [!note] 关键映射（注释第 1 条原文）
> 原文：*"SpringCallBack 中的 **doPrimary** 作为传统模板方法的**基本方法**，SpringTemplate 的 **execute** 作为传统模板方法的**模板方法**。"*
>
> | 传统模板方法（GoF） | 本组代码 |
> | --- | --- |
> | 抽象基类 | `SpringTemplate`（但**不是抽象类**，是被组合使用的普通类） |
> | 模板方法（固定流程） | `execute(...)` |
> | 基本方法 / 抽象方法（子类实现） | `SpringCallBack.doPrimary(Object)` |
> | 具体子类 | **不存在** —— 被匿名内部类取代 |

> [!warning] 注意：`SpringTemplate` 不是抽象类，也没有子类
> 传统模板方法里"抽象基类 + 子类"这套继承结构，在这里**被压平了**：`SpringTemplate` 就是个普通类，定制内容从**"继承时覆写"**变成**"调用时传入"**。
> 这正是"依赖优于继承"的具体体现。

**`load1` 的三步：**

```java
System.out.println("pre business");          // ① 商业方法自己的前置逻辑
return execute(new SpringCallBack() {        // ② 匿名内部类现场定制 doPrimary
           public Object doPrimary(Object arg1) {
               System.out.println("自己的商业逻辑");
               return arg1;
           }
       }, arg1, arg2);                       // ③ 把 arg1/arg2 透传给 execute
```

> [!note] 为什么要包一层 `load1`？
> `load1` 模拟的是框架里**"针对某种业务的便捷方法"**（类比 `JdbcTemplate.query(...)`）。
> 它把"前置处理 + 构造回调 + 调模板方法"打包好，**对使用者屏蔽了 `execute` 和回调细节**——用户只调 `load1("TEST", 1)` 就完事。

> [!question] 自测
> 这里的 `doPrimary` 是同步执行还是异步？`arg1` 传进去后，回调返回了什么值？
> → **同步**，就在 `execute` 里被就地调用。回调 `return arg1;` 把入参原样返回，所以 `result` 打印为 `TEST`。

---

## Main.java

```java
/*
 1.SpringCallBack中的doPrimary作为传统模板方法的基本方法,SpringTemplate的execute作为传统模板方法的模板方法
 2.通过回调的方式，就可以通过只添加商业方法(load1等)实现传统模板方法模式中子类实现的功能
 3.体现了spring依赖优于继承的思想
 4.适用范围：
	 1.Spring模板方法适用于模板类需要有多个子类实现不同基本方法时，不可能一个操作就通过继承一个子类实现。而spring模板方法通过实现某些callback
	 就可轻松定制Template
	 2.经典的模板方法设计模式适用于如果每个具体的步骤都需要真正去具体实现有多个具体方法，而不是简单的改变参数或设置某个对象就ok的话，
		 使用Callback很难去订制，因为你可能需要传递多个Callback作为参数，并让用户去实现，使用Java的内部类本来就是一个比较丑陋的语法，更何况参数是多个
*/
public class Main {
	 public static void main(String[] args) {
		 SpringTemplate template = new SpringTemplate();
		 template.load1("TEST",1);
	 }
}
```

### 要点解读

**`main` 只有两行——这正是本模式追求的"调用方极简"：**

```java
SpringTemplate template = new SpringTemplate();  // ① 建模板（注意：不是 new 某个子类）
template.load1("TEST",1);                        // ② 直接调商业方法
```

**四条注释逐条拆解（本组理论核心）：**

| 注释 | 原文要点 | 解读 |
| --- | --- | --- |
| ① | `doPrimary` = 传统模板方法的**基本方法**；`execute` = 传统模板方法的**模板方法** | 给出角色映射，见上表 |
| ② | 通过回调方式，**只添加商业方法（`load1` 等）**就能实现传统模板方法中"由子类实现"的功能 | 定制方式从"加子类"变成"加商业方法（内含回调）" |
| ③ | 体现了 **Spring "依赖优于继承"** 的思想 | 组合/回调 > 继承 |
| ④-1 | **Spring 模板方法适用**：模板类需要**多个子类实现不同基本方法**时，不可能一个操作就继承一个子类；而 Spring 式通过实现某些 callback **轻松定制 Template** | 选 Spring 式回调的判据 |
| ④-2 | **经典模板方法适用**：如果**每个具体步骤都需要真正去具体实现、有多个具体方法**，而不是简单改参数或设某个对象就完事 —— 用 Callback 很难定制，因为**可能要传多个 Callback**，而 **Java 内部类语法本来就丑陋**，参数多了更甚 | 选经典继承的判据 |

> [!note] 选型判据表（把注释 ④ 翻译成决策规则）
> | 场景 | 推荐 | 理由 |
> | --- | --- | --- |
> | 只有 **1 个** 步骤需要定制，且定制内容简单（改参数/设对象即可） | **Spring 式回调** | 一个 callback 搞定，无需建子类 |
> | 需要**多种不同定制**，不想为每种定制建一个子类 | **Spring 式回调** | "不可能一个操作就继承一个子类" |
> | 有 **多个（≥2~3）具体步骤**都要真正实现 | **经典模板方法（继承）** | 传多个 callback + 内部类语法很丑 |
> | 定制逻辑复杂、需要复用/继承父类状态 | **经典模板方法（继承）** | 回调里拿不到模板类的 protected 状态 |

> [!warning] 注释 ④-2 里那句"Java 的内部类本来就是一个比较丑陋的语法"
> 这是**原文对 Java 匿名内部类可读性的明确批评**，不是笔者的评价。
> 也正因为如此，Java 8 的 **Lambda表达式** 才让 Spring 式回调真正好用起来——`JdbcTemplate` 的现代写法几乎全是 Lambda。

> [!tip] 现实中的对应物
> | 本组代码 | Spring 中的真实对应 |
> | --- | --- |
> | `SpringTemplate.execute(callback, ...)` | `JdbcTemplate.execute(StatementCallback)` / `TransactionTemplate.execute(TransactionCallback)` |
> | `SpringCallBack.doPrimary(Object)` | `StatementCallback.doInStatement(...)` / `TransactionCallback.doInTransaction(...)` |
> | `load1(...)` | `jdbcTemplate.query(...)` 这类**便捷业务方法** |

> [!info] 与 Template/Strategy 那一组的关系
> [[Template和Strategy]] 讲的是"用 Strategy（组合）替代 Template（继承）"；
> 本组是**同一个思想的 Spring 工程版**：用**回调**替代继承。
> 三者关系：**Template（继承） → Strategy（组合注入接口） → Spring 式 Callback（调用时匿名传入接口实现）**。

## 复习检查清单

1. 本组体现的 Spring 核心思想是哪四个字？
2. 注释第 1 条中，`doPrimary` 和 `execute` 分别对应传统模板方法的什么角色？
3. 传统模板方法的"子类"在本组代码里被什么取代了？
4. `SpringTemplate` 是抽象类吗？它有子类吗？
5. `execute` 方法内部依次做了哪四件事？
6. `load1` 做了哪三步？它为什么要包一层？
7. 程序的完整输出是几行？顺序是什么？
8. `doPrimary` 的返回值是什么？`result` 打印成什么？
9. 本例是同步回调还是异步回调？
10. `SpringCallBack` 的源码是否在语料中？笔记如何标注？
11. 注释第 4 条第 1 点：什么时候适合用 Spring 模板方法？
12. 注释第 4 条第 2 点：什么时候适合用经典模板方法？
13. 为什么"多个具体步骤"用 Callback 很难定制？原文给了哪两个理由？
14. 原文如何评价 Java 匿名内部类的语法？
15. Java 8 的什么特性缓解了这个问题？
16. 举出至少两个 Spring 中采用这种"模板 + 回调"的真实类。
17. `main` 方法中创建的是模板类还是某个子类？这说明了什么？
18. Template → Strategy → Spring Callback 这条演进线，每一步的变化是什么？
19. 匿名内部类 `new SpringCallBack(){...}` 实现了哪个方法？
20. 如果定制逻辑需要访问模板类的 protected 状态，回调方案会遇到什么麻烦？

## 相关笔记

- [[设计模式]]
- **模板方法模式**
- **回调模式**
- [[策略模式]]
- **Spring**
- [[Template和Strategy]]
- **SOLID原则**
- **依赖倒置原则**
- **Lambda表达式**
- **Java基础**
