---
title: Java 8 实战
source: "Java8"
author: "Raoul-Gabriel Urma, Mario Fusco, Alan Mycroft"
tags:
  - 后端开发
  - Java
  - Java8
  - Lambda
  - Stream
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 71343
---

# Java 8 实战

> [!abstract] 全书主线（一条线索串起 11 章）
> Java 8 的全部改动可以归结为一个核心命题：**把「行为」变成可以像数据一样传递的一等值**。
> 全书沿着这条主线分四段推进：
> 1. **动机与基础（第 1-3 章）**：为什么要行为参数化 → **行为参数化** 的笨拙写法（匿名类）→ **Lambda** 表达式与 **函数式接口** 让行为传递变得廉价。
> 2. **数据处理新范式（第 4-7 章）**：**Stream** API 把「外部迭代」升级为「内部迭代」，配合惰性求值 + 流水线；**Collectors** 负责把流归约成结果（第 6 章）；再把流水线放到 **ForkJoinPool** 上并行（第 7 章）。
> 3. **语言与库的现代化（第 9-10 章）**：**默认方法** 解决接口演进（向后兼容）；**Optional** 用类型系统消灭 `NullPointerException`。
> 4. **异步与日期（第 11-12 章）**：**CompletableFuture** 把 Future 从「阻塞拿结果」升级为「声明式组合异步流水线」；`java.time` 用不可变值类型替换 `Date/Calendar`。
>
> 复习时的总纲：**凡是「一段代码块被传来传去」的地方，就该想起 Lambda；凡是「对集合做多步处理」的地方，就该想起 Stream；凡是「方法可能没有结果」的地方，就该想起 Optional。**

> [!tip] 复习策略
> 本书是「语法糖 + API 熟练度」型书籍，复习的重点不是背概念，而是**手能写出来**。建议按「算子签名 → 典型流水线 → 陷阱」三层自测。
> 第 4-7 章（Stream）和第 6 章（Collectors）是日常用得最多、也最容易忘的部分，应优先复习；第 7 章的并行流性能陷阱是面试高频坑；第 11 章 CompletableFuture 的组合运算是进阶分水岭。

> [!warning] 关于源文件结构
> 本合集依据 11 个章节语料文件生成，章节编号为 **1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12**——**原目录中没有第 8 章**（第 7 章之后直接是第 9 章）。文末 `## 未纳入源文件` 一节对此有专门说明，此处不补写第 8 章、不做任何编造。

---

## 目录概览

| 章节 | 主题 | 核心考点 |
|---|---|---|
| 第 1 章 | Java 8 为何改变 | 行为参数化动机、方法引用、流并行、默认方法 |
| 第 2 章 | 通过行为参数化传递代码 | 谓词模式、匿名类对比、策略模式 |
| 第 3 章 | Lambda 表达式 | 语法、函数式接口、类型推断、方法引用 |
| 第 4 章 | 引入流 | 流 vs 集合、惰性求值、中间/终端操作 |
| 第 5 章 | 使用流 | 筛选/映射/查找/匹配/归约、数值流、构建流 |
| 第 6 章 | 用流收集数据 | Collectors 工厂、分组、分区、自定义收集器 |
| 第 7 章 | 并行数据处理与性能 | parallelStream、ForkJoinPool、Spliterator、性能陷阱 |
| 第 9 章 | Java 默认方法 | 菱形继承规则、`X.super.m()`、接口演进 |
| 第 10 章 | 用 Optional 取代 null | Optional 各方法、误用反例 |
| 第 11 章 | CompletableFuture：组合式异步编程 | thenApply/thenCompose/thenCombine、异常处理、超时 |
| 第 12 章 | 新的日期和时间 API | LocalDate/Instant/Duration/TemporalAdjuster/DateTimeFormatter |

---

## 正文

### 第 1 章 Java 8 为何需要改变

> [!abstract] 第 1 章主线
> 本章只回答一个问题：**Java 8 到底加了什么，为什么非要加？**
> 答案是四个互相咬合的特性：**Stream API → 传递代码的能力（**方法引用** / **Lambda**）→ **行为参数化** → 默认方法**。
> 其中 Stream 是目的，代码传递是手段，默认方法是让手段能塞进既有接口而不破坏兼容性的工程妥协。
> 用一个排序的例子就能看清这三者的因果关系：`inventory.sort(comparing(Apple::getWeight()))` 这一行里同时出现了方法引用（传代码）、行为参数化（把排序规则当参数）、默认方法（`List.sort` 是新加进接口的）。

> [!info] 建议复习原书图表：图 1-2 / 图 1-3 —— 行为参数化示意
> 核心结论：**把"怎么做"作为参数传进方法，方法本身只保留"做什么"**——这正是 Stream API 全部算子（filter/map/reduce）的设计前提。

#### 1.1 Java 8 的一些基本实现思路

| 特性 | 作用 | 为什么必须一起出现 |
|---|---|---|
| **Stream** API（`java.util.stream`） | 支持并行的数据处理操作，思路类似数据库查询语言 | 它是目的：用**更高级的方式表达想要什么**，由库选择最佳低级执行机制，从而避免手写 `synchronized` |
| 向方法传递代码（**方法引用** / **Lambda**） | 把行为作为参数传入 | Stream 的每个算子都要接收"行为"，没有廉价的代码传递语法，Stream 就写不动 |
| 接口中的 **默认方法** | 让接口可以演进而不破坏实现类 | 有了 Stream 就得给 `Collection` 加 `stream()`，不加默认方法就必然破坏既有实现 |

> [!note] 因果链（原文明示）
> 原文明确指出：**Streams 是把另外两项扩充加入 Java 8 的直接原因**——即「传递代码的简洁方式（方法引用、Lambda）」和「接口中的默认方法」。
> 记住这个方向：**不是先有 Lambda 再顺便做了 Stream，而是先想要 Stream，才被迫发明 Lambda 和默认方法。**

对比：Java 8 之前 vs 之后的排序

```java
// Java 8 之前：行为（比较规则）必须先包成一个对象，再传进去
inventory.sort(new Comparator<Apple>() {          // 匿名类：5 行样板代码
    public int compare(Apple a1, Apple a2) {
        return a1.getWeight().compareTo(a2.getWeight());  // 真正有价值的只有这一行
    }
});

// Java 8：规则本身就是参数，读起来接近问题的自然语言描述
inventory.sort(comparing(Apple::getWeight()));    // 1 行，方法引用 + 静态辅助方法
```

> [!warning] 易错点
> 行为参数化的价值不只是"少写几行"。真正的好处是**消除复制粘贴带来的不一致风险**：两个只有一行 if 条件不同的方法，改了一处忘了另一处，是典型的隐性 bug 源。

#### 1.1.2 流处理

- **流的定义**：流是一系列数据项，**一次只生成一项**（不是一次性把全部数据装进内存）。程序的输出流可以是另一个程序的输入流（Unix 管道模型）。
- **Java 8 的 `Stream<T>`**：`java.util.stream` 包中的 `Stream<T>` 就是一系列 `T` 类型的项目，初学时可以把它看成**一种比较花哨的迭代器**。
- **流水线（pipeline）**：Stream API 的很多方法可以链接起来形成复杂流水线，如同 Unix 命令用 `|` 链接。

```bash
# Unix 管道：每个命令只做一件事，数据一项项流过
cat file1 file2 | tr "[A-Z]" "[a-z]" | sort | tail -3
```

> [!note] 抽象层次的跃迁（本章最重要的思想转变）
> - 旧思路：**一次只处理一个项目**（for-each 里对每个元素做完整的多步处理）。
> - 新思路：**把这样的流变成那样的流**，思路与写 SQL 查询语句一致——你描述"要什么"，不描述"怎么一步步做"。
> - 直接收益：Java 8 可以**透明地把输入的不相关部分拿到几个 CPU 核上分别执行**你的 Stream 流水线——这是几乎免费的并行，用不着费劲搞 `Thread`。

#### 1.1.3 用行为参数化把代码传递给方法

- 需求场景：让 `sort` 方法利用**自定义顺序**比较两张发票，比如写个 `compareUsingCustomerId`。
- Java 8 之前：没法把这个方法直接传给另一个方法，只能创建一个 `Comparator` 对象传进去——**既啰嗦，也让"重复使用现有行为"这件事变得不清楚**。
- Java 8 之后：方法（你的代码）本身可以作为参数传递。
- **术语**：把 `compareUsingCustomerId` 传进 `sort`，就是**把 sort 的行为参数化了**，这一概念称为 **行为参数化**。

> [!note] Stream API 与行为参数化的关系
> 原文关键句：**Stream API 就是构建在"通过传递代码使操作行为实现参数化"这一思想上的。**
> 也就是说，`filter` 之所以强大，是因为它接收的是一个"判断行为"（`Predicate`），而不是一个写死的字段。

#### 1.2 Java 中的函数

**一等值 vs 二等公民**（这是理解 Lambda 的哲学基础）：

| 类别 | 定义 | Java 8 之前的例子 |
|---|---|---|
| **一等值（一等公民）** | 程序执行期间**可以被传递**的值 | 原始值（`int`、`double`）、对象引用 |
| **二等公民** | 有助于表示值的结构，但**运行时不能传递** | 方法、类 |

- 编程语言的整个目的就在于操作值，值因此被称为一等值。
- 类可以实例化来产生值，但**类本身和方法本身在 Java 8 之前无法作为值传递**。
- **Java 8 的突破**：在运行时传递方法，**将方法变成一等公民**。

#### 1.2.1 方法和 Lambda 作为一等公民

**例 1：筛选隐藏文件（方法引用）**

```java
// Java 8 之前：明明已有现成的 File.isHidden()，却非得把它包进一个 FileFilter 里再实例化
File[] hiddenFiles = new File(".").listFiles(new FileFilter() {
    public boolean accept(File file) {
        return file.isHidden();     // 3 行里只有这 1 行有用
    }
});

// Java 8：用 :: 语法（"把这个方法作为值"）直接传给 listFiles
File[] hiddenFiles = new File(".").listFiles(File::isHidden);
```

- 写下 `File::isHidden` 时，你就**创建了一个方法引用**，它同样可以被传递。
- 判定标准：**只要方法中有代码（方法中的可执行部分），用方法引用就可以传递代码。**

**例 2：Lambda —— 匿名函数**

```java
(int x) -> x + 1   // "调用时给定参数 x，就返回 x + 1 值的函数"
```

> [!note] 方法引用 vs Lambda，什么时候用哪个？
> - 有**现成的命名方法**可用 → 用方法引用：`MyMathsUtils::add1`。
> - **没有方便的方法和类**可用、逻辑只写一次 → 用 **Lambda** 更简洁：`(int x) -> x + 1`。
> 二者是同一个东西（函数值）的两种写法，Lambda 是"匿名"版本。

#### 1.2.2 传递代码：一个例子

**从复制粘贴到参数化**（`Apple` 类有 `getColor()`、`getWeight()`，`inventory` 是 `List<Apple>`）：

```java
// 需求 1：选出所有绿苹果
public static List<Apple> filterGreenApples(List<Apple> inventory) {
    List<Apple> result = new ArrayList<>();
    for (Apple apple : inventory) {
        if ("green".equals(apple.getColor())) {   // ← 只有这一行是差异
            result.add(apple);
        }
    }
    return result;
}

// 需求 2：选出超过 150 克的苹果（复制粘贴 + 改一行）
public static List<Apple> filterHeavyApples(List<Apple> inventory) {
    List<Apple> result = new ArrayList<>();
    for (Apple apple : inventory) {
        if (apple.getWeight() > 150) {            // ← 只有这一行是差异
            result.add(apple);
        }
    }
    return result;
}
```

> [!warning] 复制粘贴的危险（原文强调）
> 两个方法只有一行不同。**给一个做了更新/修正，却忘了另一个** —— 这就是隐性 bug。
> 正确做法：把那一行条件代码**作为参数**传进去，让 `filter` 方法本身不再重复。

**谓词（predicate）**：

- 数学上指"类似函数的东西，接受一个参数值，返回 `true` 或 `false`"。
- Java 8 也允许写 `Function<Apple, Boolean>`，**但用 `Predicate<Apple>` 是更标准的方式，效率也会更高一点儿**——因为避免了把 `boolean` 装箱成 `Boolean`。

> [!note] 选型结论
> 需要"返回布尔值的判断行为"时，一律用 `Predicate<T>`，不要用 `Function<T, Boolean>`。理由：语义更标准 + 免装箱。

#### 1.2.3 从传递方法到 Lambda

为 `isHeavyApple`、`isGreenApple` 这种**可能只用一两次的短方法**写一堆定义很烦人。Java 8 的新记法（匿名函数 / Lambda）解决了它：

```java
// 直接把条件写成 Lambda 传进去，连方法定义都不用写
filterApples(inventory, (Apple a) -> "green".equals(a.getColor()));

filterApples(inventory, (Apple a) -> a.getWeight() > 150);

// 复杂条件同样可以，可读性依然很好
filterApples(inventory, (Apple a) -> a.getWeight() < 80
                                  || "brown".equals(a.getColor()));
```

> [!tip] 收益总结
> 1. 不需要为只用一次的方法写定义；
> 2. 代码更干净清晰——**你用不着去找自己到底传递了什么代码**（行为就在调用点，不需要跳转到方法定义）。

#### 1.3 流

**集合的痛点**：几乎每个 Java 应用都制造和处理集合，但集合用起来并不理想。例如"筛选金额较高的交易，然后按货币分组"，用集合要写一大堆套路化代码。

**外部迭代 vs 内部迭代**（核心对照表）：

| 维度 | 外部迭代（集合） | 内部迭代（**Stream**） |
|---|---|---|
| 谁控制循环 | **你**：写 for-each，一个个取元素再处理 | **库**：你根本不用操心循环 |
| 数据处理位置 | 在客户端代码中 | 完全在库内部进行 |
| 并行化 | 需自己写 `Thread` / `synchronized` | 库可以透明地分块并行 |
| 抽象层次 | "一次处理一个项目" | "把这样的流变成那样的流" |

> [!warning] 关键区别：Collection vs Stream（原文明示，高频考点）
> - **`Collection` 主要是为了存储和访问数据**；
> - **`Stream` 则主要用于描述对数据的计算**；
> - 关键点：**Stream 允许并提倡并行处理一个 Stream 中的元素**。
> 因此"筛选一个 `Collection` 的最快方法**常常是**先转成 Stream → 并行处理 → 再转回 `List`"。

#### 1.4 多线程并非易事

**并行为什么难**：

1. 通过多线程利用并行（旧 `Thread` API）**并非易事**。
2. 线程可能同时访问并更新**共享变量**，若没协调好，**数据会被意外改变**。
3. `synchronized` 相关的东西都容易出问题。

**Java 8 用 Stream API 同时解决了两个问题**：① 集合处理时的套路和晦涩；② 难以利用多核。

```java
import static java.util.stream.Collectors.toList;

// 顺序处理
List<Apple> heavyApples1 =
    inventory.stream().filter((Apple a) -> a.getWeight() > 150).collect(toList());

// 并行处理：只把 stream() 换成 parallelStream()，其余完全不变
List<Apple> heavyApples2 =
    inventory.parallelStream().filter((Apple a) -> a.getWeight() > 150).collect(toList());
```

> [!note] "几乎免费的并行"是怎么实现的（两条机制）
> 1. **库负责分块**：把大的流分成几个小的流，以便并行处理（底层是 **ForkJoinPool**，见第 7 章）。
> 2. **无共享可变状态**：这个"几乎免费的并行"，**只有在传给 `filter` 之类的库方法的方法没有共享变量时才能工作**。
>
> 因此"函数式编程中的函数"有两层含义：
> ① 把函数作为一等值（可以来回传递、组合）；
> ② **执行时在元素之间无互动**（无副作用、不共享可变状态）。第 ② 条是并行正确性的前提。

> [!question] 自测
> 为什么把 `stream()` 改成 `parallelStream()` 就能"免费"并行，但如果你在 Lambda 里修改了一个共享的 `ArrayList`，结果就可能出错？

#### 1.5（原文标为 1.4）默认方法

> [!warning] 原文编号矛盾（显式标注）
> 语料中出现了**两个 `1.4`**：`1.4 多线程并非易事` 与 `1.4 默认方法`。按内容顺序，后者应为 **1.5**。
> 本笔记按语义修正为 1.5，但保留此说明，**不替原文圆过去**。
> 另：语料中 `1.1` 与 `1.1.1` 小节标题缺失（直接从"基本实现思路"跳到 `1.1.2 流处理`），原文此处同样缺失，如实标注。

**问题**：Java 8 之前，`List<T>` 没有 `stream()` / `parallelStream()` 方法，它实现的 `Collection<T>` 接口也没有。那 Java 8 怎么把这些方法加进去？

| 方案 | 后果 |
|---|---|
| ① 把 `stream()` 加入 `Collection` 接口 + 在 `ArrayList` 等类中实现 | **导致兼容性问题**——所有第三方实现类若不改就编译失败；改了则每个类都要重复实现 |
| ②（Java 8 采用）接口提供**默认实现** | 缺失的方法主体随接口提供，实现类无需改动 |

```java
// java.util.List 中的默认方法（Java 8 源码形态）
default void sort(Comparator<? super E> c) {
    Collections.sort(this, c);   // 委托给既有的工具类，实现类零改动
}
```

- **语法**：接口声明中使用新的 `default` 关键字。
- **含义**：`List` 的任何实体类都**不需要显式实现 `sort`**；而在以前的 Java 版本中，除非提供了 `sort` 的实现，这些实体类**重新编译时都会失败**。
- **本质**：给接口设计者提供了一种**扩充接口而不破坏现有代码**的方式（详见第 9 章）。

> [!note] 串起全章的因果链（复习时默背）
> 想做 Stream → 必须给 `Collection` 加方法 → 不能破坏实现类 → 需要 **默认方法** → Stream 的算子要接收行为 → 需要廉价的代码传递 → **Lambda + 方法引用** → Lambda 的目标类型必须是 **函数式接口**。

### 第 2 章 通过行为参数化传递代码

> [!abstract] 第 2 章主线
> 本章是**第 1 章"行为参数化"动机的完整推演**。用"筛选苹果"这一个需求，连续五次改进代码，展示为什么最终必然走向 **Lambda**：
> **值参数化（颜色）→ 多值参数化（颜色+重量+flag）→ 接口建模谓词（**行为参数化**）→ 匿名类 → Lambda**。
> 核心结论：**行为参数化 = 拿出一个代码块，准备好但不执行它，推迟到以后被程序的其他部分调用**；它让你把"迭代集合的逻辑"与"对元素应用的行为"彻底分离（DRY）。

> [!tip] 复习定位
> 本章的价值在于**建立审美**：看到任何"只有 if 条件不同的一堆方法"，都要本能地想到"这里该用行为参数化"。

#### 2.1 应对不断变化的需求

> [!note] 行为参数化的定义（原文定义，背下来）
> 它是**处理频繁变更的需求**的一种软件开发模式。
> 一言以蔽之：**拿出一个代码块，把它准备好却不去执行它**；这个代码块以后可以被程序的其他部分调用，意味着**你可以推迟这块代码的执行**。
> 例如：把代码块作为参数传给另一个方法，稍后再去执行它——**这样，这个方法的行为就基于那块代码被参数化了**。

背景设定：农场库存程序，需要从列表中筛选苹果（`Apple` 有 `getColor()` / `getWeight()`）。

##### 2.1.1 初试牛刀：筛选绿苹果

```java
// 第一个解决方案：把"绿"这个判断硬编码在方法里
public static List<Apple> filterGreenApples(List<Apple> inventory) {
    List<Apple> result = new ArrayList<>();
    for (Apple apple : inventory) {
        if ("green".equals(apple.getColor())) {   // 硬编码：绿色
            result.add(apple);
        }
    }
    return result;
}
```

> [!warning] 语料缺失说明
> 语料在 2.1.1 与 2.1.2 处**只保留了文字说明，代码段在抽取时丢失**（原文写"第一个解决方案可能是下面这样的："后无代码）。
> 上例按本书标准示例补全，逻辑与原文描述一致。

**需求变更 1**：农民还想要筛选红苹果。
- 简单办法：复制这个方法，改名为 `filterRedApples`，改 if 条件。
- **失效点**：要是农民想筛选多种颜色（浅绿色、暗红色、黄色…），这种方法应付不了。
- **良好原则**：**在编写类似的代码之后，尝试将其抽象化**。

##### 2.1.2 再展身手：把颜色作为参数

```java
// 把"颜色"提升为参数，应对颜色变化
public static List<Apple> filterApplesByColor(List<Apple> inventory, String color) {
    List<Apple> result = new ArrayList<>();
    for (Apple apple : inventory) {
        if (color.equals(apple.getColor())) {     // 颜色由调用方决定
            result.add(apple);
        }
    }
    return result;
}
```

**需求变更 2**：农民要区分轻苹果与重苹果（重 = 重量 > 150 克）。于是再加一个参数：

```java
// 再加重量参数
public static List<Apple> filterApplesByWeight(List<Apple> inventory, int weight) {
    List<Apple> result = new ArrayList<>();
    for (Apple apple : inventory) {
        if (apple.getWeight() > weight) {         // 重量由调用方决定
            result.add(apple);
        }
    }
    return result;
}
```

> [!warning] 这个方案的问题（原文批判）
> 1. **复制了大部分代码**：遍历库存 + 对每个苹果应用筛选条件的骨架被复制了多份，**打破了 DRY（Don't Repeat Yourself，不要重复自己）原则**。
> 2. **可维护性差**：若想改变筛选的遍历方式来提升性能（比如换成并行），**得修改所有方法**的实现，而不是只改一个。

##### 2.1.3 第三次尝试：对你能想到的每个属性做筛选

把所有属性塞进一个方法的"笨拙尝试"：

```java
// 反例：用 flag 区分属性 —— 本书明确批评为"再差不过了"
public static List<Apple> filterApples(List<Apple> inventory, String color,
                                       int weight, boolean flag) {
    List<Apple> result = new ArrayList<>();
    for (Apple apple : inventory) {
        // flag == true 表示按颜色筛，false 表示按重量筛
        if ((flag && color.equals(apple.getColor()))
                || (!flag && apple.getWeight() > weight)) {
            result.add(apple);
        }
    }
    return result;
}

// 调用方：
List<Apple> greenApples = filterApples(inventory, "green", 0, true);
List<Apple> heavyApples = filterApples(inventory, "", 150, false);
```

> [!warning] 为什么这是最差方案（三条，原文逐条列出）
> 1. **客户端代码糟透了**——`true` / `false` 是什么意思？调用点完全不可读。
> 2. **仍然不能很好地应对变化**：农民要求按大小、形状、产地筛选怎么办？
> 3. **无法组合属性**：要做"绿色的重苹果"这种复合查询怎么办？
>
> 结局只有两种：要么有**好多个重复的 filter 方法**，要么有一个**巨大的、非常复杂的方法**。

#### 2.2 行为参数化

**后退一步，做更高层次的抽象**：

- 你考虑的是苹果，需要根据 `Apple` 的某些属性（是绿色的吗？重量超过 150 克吗？）返回**一个 boolean 值**。
- 这种"返回 boolean 值的函数"称为**谓词（predicate）**。
- 做法：**定义一个接口来对选择标准建模**。

```java
// 对"选择标准"建模：一个返回 boolean 的函数
public interface ApplePredicate {
    boolean test(Apple apple);
}
```

用多个实现代表不同的选择标准（这就是**策略模式**的结构）：

```java
// 策略 1：只选绿苹果
public class AppleGreenColorPredicate implements ApplePredicate {
    public boolean test(Apple apple) {
        return "green".equals(apple.getColor());
    }
}

// 策略 2：只选重苹果（>150 克）
public class AppleHeavyWeightPredicate implements ApplePredicate {
    public boolean test(Apple apple) {
        return apple.getWeight() > 150;
    }
}

// 策略 3：复合条件 —— 绿且重（组合需求终于可以表达了）
public class AppleRedAndHeavyPredicate implements ApplePredicate {
    public boolean test(Apple apple) {
        return "red".equals(apple.getColor()) && apple.getWeight() > 150;
    }
}
```

| 设计模式对应 | 说明 |
|---|---|
| `ApplePredicate` | **抽象策略**（Strategy） |
| `AppleGreenColorPredicate` 等 | **具体策略**（ConcreteStrategy） |
| `filterApples` | **上下文**（Context），接受策略并在内部使用 |

**让 filterApples 接受行为参数**：

```java
// 行为参数化：方法接受"行为（战略）"作为参数，并在内部使用
public static List<Apple> filterApples(List<Apple> inventory, ApplePredicate p) {
    List<Apple> result = new ArrayList<>();
    for (Apple apple : inventory) {
        if (p.test(apple)) {          // ← 筛选行为由传入的 p 决定
            result.add(apple);
        }
    }
    return result;
}

// 调用：想要红且重的苹果，只需新建一个实现类传进去
List<Apple> redAndHeavy = filterApples(inventory, new AppleRedAndHeavyPredicate());
```

> [!note] 行为参数化的本质收益（原文核心句）
> 你把 **`filterApples` 方法迭代集合的逻辑** 与 **你要应用到集合中每个元素的行为（这里是一个谓词）** **区分开了**。
> 于是：
> 1. **多种行为，一个参数**——重复使用同一个方法，给它不同行为来达到不同目的；
> 2. 代码足够灵活，**可以应对任何涉及苹果属性的需求变更**。

> [!warning] 遗留的遗憾（引出一节 2.3）
> 由于 `filterApples` 方法**只能接受对象**，所以你必须把代码**包裹在 `ApplePredicate` 对象里**。
> 这种做法类似于**内联"传递代码"**——你想传的其实只是一段逻辑，却被迫造一个类、new 一个对象。

#### 2.3 对付啰嗦

##### 2.3.1 匿名类

**问题**：每传递一个新行为给 `filterApples`，你就得**声明好几个实现 `ApplePredicate` 接口的类**，然后**实例化好几个只会提到一次的对象**。

**匿名类机制**：Java 有一个机制称为匿名类，它**可以同时声明和实例化一个类**，帮你改善代码、让它更简洁。

##### 2.3.2 第五次尝试：使用匿名类

```java
// 匿名类：声明 + 实例化合二为一，不必再新建 .java 文件
List<Apple> redApples = filterApples(inventory, new ApplePredicate() {
    public boolean test(Apple apple) {
        return "red".equals(apple.getColor());   // 真正的行为
    }
});
```

> [!warning] 匿名类仍不够好（原文两条批评，高频考点）
> 1. **往往很笨重，占用了很多空间**——6 行里只有 1 行是真正的逻辑。
> 2. **很多程序员觉得它让人费解**。好的代码应该**一目了然**。
>
> 结论：匿名类**改善了"为一个接口声明好几个实体类"的啰嗦，但仍不能令人满意**——在只需要传递一段简单代码（例如表示选择标准的 boolean 表达式）时，**你还是要创建一个对象，明确地实现一个方法来定义一个新的行为**。

##### 2.3.3 使用 Lambda 表达式

```java
// 最终形态：只留下"行为"本身，样板代码全部消失
List<Apple> result =
    filterApples(inventory, (Apple apple) -> "red".equals(apple.getColor()));
```

对比三种写法的"信噪比"：

| 写法 | 行数 | 样板/真逻辑比 |
|---|---|---|
| 实现类 + new | ~7 + 1 | 8 : 1 |
| 匿名类 | 5 | 4 : 1 |
| **Lambda** | **1** | **0 : 1** |

> [!note] 为什么 Lambda 能这么短
> 因为 `ApplePredicate` 是**只有一个抽象方法的接口**（即 **函数式接口**），编译器知道 Lambda 就是那个方法的实现，**方法名、返回类型、参数类型都可省略/推断**。详见第 3 章。

##### 2.3.4 其他例子

**例 1：用 `Comparator` 排序**

- Java 8 中 `List` 自带了 `sort` 方法（也可以用 `Collections.sort`）。
- **`sort` 的行为可以用 `java.util.Comparator` 对象来参数化**。

```java
// 匿名类
inventory.sort(new Comparator<Apple>() {
    public int compare(Apple a1, Apple a2) {
        return a1.getWeight().compareTo(a2.getWeight());
    }
});

// Lambda：参数类型也可省略（类型推断）
inventory.sort((a1, a2) -> a1.getWeight().compareTo(a2.getWeight()));

// 更地道：Comparator.comparing + 方法引用
inventory.sort(comparing(Apple::getWeight));
```

**例 2：用 `Runnable` 执行代码块**

```java
// 匿名类
Thread t = new Thread(new Runnable() {
    public void run() {
        System.out.println("Hello world");
    }
});

// Lambda：无参数时用 () 表示
Thread t = new Thread(() -> System.out.println("Hello world"));
```

> [!tip] 本章 → 下章的衔接
> `Comparator`、`Runnable`、`ApplePredicate` 都是**只有一个抽象方法**的接口——这正是 Lambda 能生效的前提。第 3 章把这类接口正式命名为**函数式接口**，并给出 `@FunctionalInterface` 注解、类型推断规则与 **方法引用** 的四种形式。

### 第 3 章 Lambda 表达式

> [!abstract] 第 3 章主线
> 本章回答三个问题：**Lambda 怎么写**（3.1 语法）、**Lambda 为什么能写**（3.2 **函数式接口** + 3.5 类型检查/推断）、**Lambda 还能更短吗**（3.6 **方法引用** + 3.8 复合）。
> 一条主线：**Lambda 本身不带类型信息，它的类型完全由"目标类型"（所处的函数式接口）决定。**

> [!tip] 复习优先级
> 3.4（四大函数式接口签名）、3.5（类型检查 + 捕获局部变量的 final 限制）、3.6（方法引用三类 + 构造器引用）、3.8（比较器/谓词/函数复合）是必须能手写的四块。

#### 3.1 Lambda 管中窥豹

**Lambda** 表达式 = **简洁地表示可传递的匿名函数**的一种方式。四个关键词：

| 关键词 | 含义 |
|---|---|
| **匿名** | 不像普通方法那样有明确的名称：**写得少而想得多** |
| **函数** | 不像方法那样属于某个特定的类；但和方法一样**有参数列表、函数主体、返回类型，还可能有可以抛出的异常列表** |
| **传递** | 可以作为参数传给方法，或存储在变量中 |
| **简洁** | 无需像匿名类那样写很多模板代码 |

```java
// 一个典型 Lambda 被赋给函数式接口变量
Comparator<Apple> byWeight =
    (Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight());
```

**三个组成部分**：

1. **参数列表** —— 这里采用了 `Comparator` 中 `compare` 方法的参数：两个 `Apple`。
2. **箭头** —— `->` 把参数列表与 Lambda 主体分隔开。
3. **Lambda 主体** —— 比较两个 Apple 的重量；**表达式的值就是 Lambda 的返回值**。

**基本语法**（两种形式）：

```java
(parameters) -> expression          // 表达式形式：表达式的值即返回值，无需 return
(parameters) -> { statements; }     // 语句形式：注意花括号
```

**五组合法性练习（原文给出，必记）**：

```java
(1) () -> {}                            // 合法：空参数 + 空语句块 → void
(2) () -> "Raoul"                       // 合法：无参，返回 String
(3) () -> { return "Mario"; }           // 合法：显式 return 必须配花括号
(4) (Integer i) -> return "Alan" + i;   // ✗ 非法！
(5) (String s) -> { "IronMan"; }        // ✗ 非法！
```

> [!warning] 这两条非法的原因（高频考点）
> - **(4)**：`return` 是一个**控制流语句**，不是表达式。要使此 Lambda 有效，**必须使用花括号**：`(Integer i) -> { return "Alan" + i; };`
> - **(5)**：`"IronMan"` 是一个**表达式，不是一个语句**。要使其有效，可以**去除花括号和分号**：`(String s) -> "IronMan"`；或者保留花括号但用**显式 return**：`(String s) -> { return "IronMan"; }`。
>
> 记忆口诀：**花括号 ↔ return，要么都有，要么都没有。**

#### 3.2 在哪里以及如何使用 Lambda

##### 3.2.1 函数式接口

**定义**：**函数式接口** 就是**只定义一个抽象方法的接口**。Java API 中的典型例子：`Comparator`、`Runnable`。

- Lambda 表达式允许你**直接以内联的形式为函数式接口的抽象方法提供实现**，并把整个表达式**作为函数式接口的实例**。
- 匿名内部类也能完成同样的事，只不过**比较笨拙**。

##### 3.2.2 函数描述符

- **函数式接口的抽象方法的签名基本上就是 Lambda 表达式的签名**。我们将这种抽象方法叫作**函数描述符**。
- **Lambda 表达式必须和调用它的方法签名一致**（参数个数、类型、返回类型、异常列表都要对得上）。

**`@FunctionalInterface` 注解**：

| 特性 | 说明 |
|---|---|
| 位置 | Java 8 中函数式接口带有 `@FunctionalInterface` 标注 |
| 语义 | 表示该接口**被设计成一个函数式接口** |
| 编译期校验 | 若用它定义的接口不是函数式接口，编译器会返回带原因的错误，例如：<br>**`Multiple non-overriding abstract methods found in interface Foo`**（存在多个抽象方法） |
| 是否必需 | **不是必需的**；但对于为此设计的接口，**使用它是比较好的做法** |
| 类比 | 它就像 `@Override` 标注表示方法被重写了 |

> [!note] 关键机制
> `@FunctionalInterface` 保证的正是"只有一个抽象方法"这一前提；而**默认方法不是抽象方法**（见第 9 章），所以带默认方法的接口**仍然是**函数式接口——这正是 3.8 节 `Predicate.and()`、`Function.andThen()` 能存在的原因。

#### 3.3 把 Lambda 付诸实践：环绕执行模式

**场景**：资源处理（例如处理文件或数据库）时一个常见模式是**打开一个资源 → 做一些处理 → 关闭资源**。
- **设置和清理阶段总是很类似**，并且**会围绕着执行处理的那些重要代码**——这就是**环绕执行（execute around）模式**。

**第 1 步：原始写法（行为写死）**

```java
public static String processFile() throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
        return br.readLine();        // ← 只有这一行是"重要代码"，却被 try/资源管
    }                                //   理的样板代码包围着
}
```

**第 2 步：行为参数化**

需要把 `processFile` 的行为参数化——**需要一种方法把行为传递给 `processFile`**，以便它可以利用 `BufferedReader` 执行不同的行为：

```java
String result = processFile((BufferedReader br) -> br.readLine() + br.readLine());
```

**第 3 步：使用函数式接口来传递行为**

> [!warning] 硬约束
> **Lambda 仅可用于上下文是函数式接口的情况。**

因此你需要创建一个能匹配 `BufferedReader -> String`、还可以抛出 `IOException` 的接口：

```java
@FunctionalInterface
public interface BufferedReaderProcessor {
    String process(BufferedReader b) throws IOException;   // 函数描述符：BufferedReader -> String
}

// 环绕执行的骨架：样板代码只写一次，"重要代码"由调用方注入
public static String processFile(BufferedReaderProcessor p) throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
        return p.process(br);        // ← 行为在这里被调用
    }
}
```

**第 4 步：传递 Lambda**

```java
// 处理一行
String oneLine  = processFile((BufferedReader br) -> br.readLine());
// 处理两行
String twoLines = processFile((BufferedReader br) -> br.readLine() + br.readLine());
```

> [!note] 收益
> 现在你可以**通过传递不同的 Lambda 重用 `processFile` 方法**，以不同的方式处理文件——`try-with-resources`、打开/关闭资源的样板代码只出现一次。

#### 3.4 使用函数式接口

Java 8 的库设计师在 **`java.util.function` 包**中引入了几个新的函数式接口。

##### 3.4.1 Predicate

- `java.util.function.Predicate<T>` 定义了一个名叫 **`test`** 的抽象方法，**接受泛型 `T` 对象，返回一个 `boolean`**。
- 用途：**需要表示一个涉及类型 `T` 的布尔表达式**时使用。

```java
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);      // 函数描述符：T -> boolean
}

// 用法
Predicate<String> nonEmptyStringPredicate = (String s) -> !s.isEmpty();
List<String> nonEmpty = filter(listOfStrings, nonEmptyStringPredicate);
```

##### 3.4.2 Consumer

- `java.util.function.Consumer<T>` 定义了一个名叫 **`accept`** 的抽象方法，**接受泛型 `T` 的对象，没有返回（`void`）**。
- 用途：**需要访问类型 `T` 的对象并对其执行某些操作**（副作用）时使用。

```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);       // 函数描述符：T -> void
}

// 例：自己写一个 forEach
public static <T> void forEach(List<T> list, Consumer<T> c) {
    for (T t : list) {
        c.accept(t);        // 对每个元素执行操作，无返回值
    }
}
forEach(Arrays.asList(1, 2, 3, 4), (Integer i) -> System.out.println(i));
```

##### 3.4.3 Function

- `java.util.function.Function<T, R>` 定义了一个名叫 **`apply`** 的方法，**接受一个泛型 `T` 的对象，返回一个泛型 `R` 的对象**。
- 用途：**将输入对象的信息映射到输出**。

```java
@FunctionalInterface
public interface Function<T, R> {
    R apply(T t);           // 函数描述符：T -> R
}

// 例：把字符串映射为其长度
public static <T, R> List<R> map(List<T> list, Function<T, R> f) {
    List<R> result = new ArrayList<>();
    for (T t : list) {
        result.add(f.apply(t));
    }
    return result;
}
List<Integer> lengths = map(Arrays.asList("lambdas", "in", "action"),
                            (String s) -> s.length());
```

##### 3.4.4 一些其他的 Lambda 接口

**原始类型特化（primitive specialization）**——为避免装箱开销，`java.util.function` 提供了大量专用接口：

| 函数式接口 | 函数描述符 | 原始类型特化 |
|---|---|---|
| `Predicate<T>` | `T -> boolean` | `IntPredicate`、`LongPredicate`、`DoublePredicate` |
| `Consumer<T>` | `T -> void` | `IntConsumer`、`LongConsumer`、`DoubleConsumer` |
| `Function<T, R>` | `T -> R` | `IntFunction<R>`、`IntToDoubleFunction`、`IntToLongFunction`、`LongFunction<R>`、`DoubleFunction<R>`、`ToIntFunction<T>`、`ToDoubleFunction<T>`、`ToLongFunction<T>` |
| `Supplier<T>` | `() -> T` | `BooleanSupplier`、`IntSupplier`、`LongSupplier`、`DoubleSupplier` |
| `UnaryOperator<T>` | `T -> T` | `IntUnaryOperator`、`LongUnaryOperator`、`DoubleUnaryOperator` |
| `BinaryOperator<T>` | `(T, T) -> T` | `IntBinaryOperator`、`LongBinaryOperator`、`DoubleBinaryOperator` |
| `BiPredicate<L, R>` | `(L, R) -> boolean` | — |
| `BiConsumer<T, U>` | `(T, U) -> void` | `ObjIntConsumer<T>`、`ObjLongConsumer<T>`、`ObjDoubleConsumer<T>` |
| `BiFunction<T, U, R>` | `(T, U) -> R` | `ToIntBiFunction<T, U>`、`ToLongBiFunction<T, U>`、`ToDoubleBiFunction<T, U>` |

补充两个常用接口的方法名：

| 接口 | 抽象方法 | 签名 |
|---|---|---|
| `Supplier<T>` | `get()` | `() -> T`（**工厂 / 惰性求值**，无输入） |
| `UnaryOperator<T>` | `apply(T t)` | `T -> T`（输入输出同类型，继承 `Function`） |
| `BinaryOperator<T>` | `apply(T t1, T t2)` | `(T,T) -> T`（归约场景常用，继承 `BiFunction`） |

> [!warning] 为什么需要原始类型特化
> 泛型只能绑定**引用类型**。`Predicate<Integer>` 会把每个 `int` **装箱**成 `Integer`，在大数据量流处理中带来显著开销。
> 因此第 5 章的数值流（`IntStream`）与第 7 章的性能讨论都依赖这些特化接口。**能用 `IntPredicate` 就别用 `Predicate<Integer>`。**

#### 3.5 类型检查、类型推断以及限制

> [!note] 根本事实
> Lambda 表达式**本身并不包含它在实现哪个函数式接口的信息**，因此编译器**需要类型检查**。

##### 3.5.1 类型检查

- **Lambda 的类型是从使用 Lambda 的上下文推断出来的**。
- 上下文（**接受它传递的方法的参数**，或**接受它的值的局部变量**）中 Lambda 表达式需要的类型称为**目标类型**。
- **匹配要求**：Lambda 的签名必须与函数描述符一致；**如果 Lambda 表达式抛出一个异常，那么抽象方法所声明的 `throws` 语句也必须与之匹配**。

```
类型检查流程：
  找出目标类型（函数式接口 F）
      ↓
  找出 F 的抽象方法签名（函数描述符）
      ↓
  检查 Lambda 的参数列表 / 返回类型 / 异常列表是否与该签名兼容
      ↓
  兼容 → 编译通过，生成 F 的实例
```

##### 3.5.2 同样的 Lambda，不同的函数式接口

有了**目标类型**的概念，**同一个 Lambda 表达式可以与不同的函数式接口联系起来，只要它们的抽象方法签名兼容**。

```java
// Callable 与 PrivilegedAction 都代表"什么也不接受且返回一个泛型 T"
Callable<Integer> c = () -> 42;
PrivilegedAction<Integer> p = () -> 42;
```

**特殊的 void 兼容规则**：

> **如果一个 Lambda 的主体是一个「语句表达式」，它就和一个返回 `void` 的函数描述符兼容**（当然参数列表也要兼容）。

```java
// List.add 返回 boolean，但下面两种赋值都合法：
Predicate<String> p = s -> list.add(s);   // Predicate 需要 T -> boolean ✓
Consumer<String>  b = s -> list.add(s);   // Consumer  需要 T -> void   ✓（void 兼容规则）
```

**经典编译失败题**：

```java
Object o = () -> { System.out.println("Tricky example"); };   // ✗ 编译错误
```

> [!warning] 原因
> 此 Lambda 表达式的**上下文（目标类型）是 `Object`，而 `Object` 不是一个函数式接口**。
> 修正办法：显式指定函数式接口，例如 `Runnable r = () -> {...};`。

##### 3.5.3 类型推断

- Java 编译器会**从上下文（目标类型）推断出用什么函数式接口来配合 Lambda 表达式**；
- 这意味着它**也可以推断出适合 Lambda 的签名**（函数描述符通过目标类型得到）；
- 好处：**编译器可以了解 Lambda 表达式的参数类型**，于是**可以在 Lambda 语法中省去标注参数类型**。

```java
// 显式写参数类型
Comparator<Apple> c1 = (Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight());
// 省略参数类型（编译器从目标类型 Comparator<Apple> 推断出 a1、a2 是 Apple）
Comparator<Apple> c2 = (a1, a2) -> a1.getWeight().compareTo(a2.getWeight());
```

> [!note] 何时必须写类型
> 当**目标类型无法唯一确定**（如重载方法导致歧义）时，编译器推断不出参数类型，需要**显式声明参数类型或强制转型**来消除歧义。

##### 3.5.4 使用局部变量

- Lambda 表达式允许使用**自由变量**（不是参数，而是在**外层作用域**中定义的变量），就像匿名类一样。它们被称作**捕获 Lambda**。
- 例：下面的 Lambda 捕获了 `portNumber` 变量：

```java
int portNumber = 1337;
Runnable r = () -> System.out.println(portNumber);   // 捕获了局部变量 portNumber
```

**限制（核心考点）**：

| 变量类型 | 能否被 Lambda 捕获 | 限制 |
|---|---|---|
| **实例变量** | 可以，**没有限制** | 无 |
| **静态变量** | 可以，**没有限制** | 无 |
| **局部变量** | 可以，但**必须显式声明为 `final`，或事实上是 `final`** | **只能捕获一次赋值**（effectively final） |

> [!warning] 反例：无法编译
> ```java
> int portNumber = 1337;
> Runnable r = () -> System.out.println(portNumber);
> portNumber = 31337;    // ✗ 编译错误：portNumber 被赋值两次，不是 effectively final
> ```

**为什么局部变量有这些限制（原理解释，必背）**：

1. 实例变量和局部变量背后的实现有一个**关键不同**：**实例变量存储在堆中，而局部变量保存在栈上**。
2. 如果 Lambda 可以直接访问局部变量，而 Lambda 又**在另一个线程中使用**，那么**使用 Lambda 的线程可能会在分配该变量的线程将这个变量收回之后，去访问该变量**。
3. 因此，**Java 在访问自由局部变量时，实际上是在访问它的副本，而不是访问原始变量**。
4. 如果局部变量**仅仅赋值一次**，那么"副本 vs 原值"就没有区别——因此就有了这个限制。
5. 补充：**捕获实例变量可以被看作捕获最终局部变量 `this`**。

> [!info] 建议复习原书图表：图 3-5 —— 方法引用的三类
> 核心结论：**判断一个方法引用属于哪一类，看"方法的接收者是谁"**：是类名（静态方法）、是 Lambda 的某个参数（任意类型实例方法）、还是外部已存在的对象（现有对象实例方法）。

#### 3.6 方法引用

**方法引用** 让你可以**重复使用现有的方法定义，并像 Lambda 一样传递它们**。在一些情况下，比起 Lambda，它们**更易读，感觉也更自然**。

##### 3.6.1 管中窥豹

**基本思想**：
- 方法引用可以被看作**仅仅调用特定方法的 Lambda 的一种快捷写法**。
- 如果一个 Lambda 代表的只是"**直接调用这个方法**"，那最好还是**用名称来调用它**，而不是去描述如何调用它。
- **方法引用就是让你根据已有的方法实现来创建 Lambda 表达式**；显式地指明方法名称，**代码的可读性会更好**。
- 可以把方法引用看作**针对仅仅涉及单一方法的 Lambda 的语法糖**（表达同样的事情，写的代码更少）。

**语法**：**目标引用放在分隔符 `::` 前，方法的名称放在后面**。

```java
Apple::getWeight      // 引用 Apple 类中定义的方法 getWeight
                      // 注意：不需要括号，因为你没有实际调用这个方法
// 等价于：
(Apple a) -> a.getWeight()
```

**如何构建方法引用（三类，必背）**：

| 类别 | 形式 | 例子 | 等价 Lambda |
|---|---|---|---|
| ① **指向静态方法** | `类名::静态方法名` | `Integer::parseInt` | `(String s) -> Integer.parseInt(s)` |
| ② **指向任意类型实例方法** | `类型名::实例方法名` | `String::length` | `(String s) -> s.length()` |
| ③ **指向现有对象的实例方法** | `对象名::实例方法名` | `expensiveTransaction::getValue` | `() -> expensiveTransaction.getValue()` |

> [!warning] ② 与 ③ 的区别（原文称"乍看起来有点儿晕"）
> - **第 ② 类**：你在引用**一个对象的方法，而这个对象本身是 Lambda 的一个参数**。
>   例如 `(String s) -> s.toUpperCase()` 可以写作 `String::toUpperCase`。
>   （语料此处写作 `s.toUppeCase()`，为原文笔误，正确应为 `toUpperCase()`，此处显式标注。）
> - **第 ③ 类**：你在 Lambda 中调用**一个已经存在的外部对象**中的方法。
>   例如 `() -> expensiveTransaction.getValue()` 可以写作 `expensiveTransaction::getValue`。
>
> 判断口诀：**Lambda 参数里有没有那个"接收者"**？有 → ②；没有（是外部已有变量）→ ③。

**练习（原文给出，必做）**：

```java
(1) Function<String, Integer> stringToInteger = (String s) -> Integer.parseInt(s);
(2) BiPredicate<List<String>, String> contains = (list, element) -> list.contains(element);
```

**答案**：

```java
// (1) Lambda 把参数直接传给了 Integer 的静态方法 parseInt
//     → 属于第 ① 类（调用静态方法）
Function<String, Integer> stringToInteger = Integer::parseInt;

// (2) Lambda 用其"第一个参数"调用 contains 方法；第一个参数是 List 类型
//     → 属于第 ② 类（指向任意类型实例方法）
BiPredicate<List<String>, String> contains = List::contains;
// 理由：目标类型的函数描述符是 (List<String>, String) -> boolean，
//       而 List::contains 可以被解包成这个函数描述符。
```

##### 3.6.2 构造函数引用

**语法**：对于一个现有构造函数，可以利用它的名称和关键字 **`new`** 来创建引用：**`ClassName::new`**。
**它的功能与指向静态方法的引用类似。**

```java
// 无参构造函数，适合 Supplier 的签名 () -> Apple
Supplier<Apple> c1 = Apple::new;             // 等价于 () -> new Apple()
Apple a1 = c1.get();                         // ★ 注意：Supplier 的方法是 get()，不是 apply()

// 一个参数的构造函数，匹配 Function<T, R>
Function<Integer, Apple> c2 = Apple::new;    // 等价于 (weight) -> new Apple(weight)
Apple a2 = c2.apply(110);

// 两个参数的构造函数，匹配 BiFunction<T, U, R>
BiFunction<String, Integer, Apple> c3 = Apple::new;   // (color, weight) -> new Apple(color, weight)
Apple a3 = c3.apply("green", 110);
```

> [!warning] 易错点
> `Supplier` 的抽象方法是 **`get()`**，`Function` 的才是 **`apply()`**。
> 语料在此处有一句孤立的 "apply是Function的方法"，正是对这个易错点的提醒。

**有趣应用：把构造函数映射到字符串值**

```java
// 用 Map 把"水果名"映射到"构造函数"，实现按名创建不同重量的水果
static Map<String, Function<Integer, Fruit>> map = new HashMap<>();
static {
    map.put("apple",  Apple::new);
    map.put("orange", Orange::new);
    // ...
}
public static Fruit giveMeFruit(String fruit, Integer weight) {
    return map.get(fruit.toLowerCase())    // 取出构造函数引用
              .apply(weight);              // 用它创建对象
}
```

**三个以上参数的构造函数**：

- 需要与构造函数引用的签名匹配的函数式接口，但**语言本身并没有提供这样的函数式接口**，你可以**自己创建一个**：

```java
@FunctionalInterface
public interface TriFunction<T, U, V, R> {
    R apply(T t, U u, V v);      // 函数描述符：(T, U, V) -> R
}

// 使用：Color 有 Color(int, int, int) 构造函数
TriFunction<Integer, Integer, Integer, Color> colorFactory = Color::new;
```

> [!warning] 语料缺失说明
> 语料中提到"我们会在 **3.7 节**中更详细地讨论"（指用方法引用重写的排序实例），但**本语料中未包含 3.7 节内容**。
> 按原书结构，3.7 节为「Lambda 和方法引用实战」（用 `Comparator` 链排序苹果的案例）。此处如实标注缺失，不编造。

#### 3.8 复合 Lambda 表达式的有用方法

> [!note] 为什么函数式接口里还能有更多方法？
> 许多函数式接口，如 `Comparator`、`Function`、`Predicate`，都提供了允许你**进行复合**的方法——即**把多个简单的 Lambda 复合成复杂的表达式**（两个谓词做 `or`；一个函数的结果成为另一个函数的输入）。
> **窍门**：这些复合方法都是**默认方法，也就是说它们不是抽象方法**——因此不违背"只有一个抽象方法"的函数式接口定义（见第 9 章 **默认方法**）。

##### 3.8.1 比较器复合

```java
// 静态方法 Comparator.comparing：根据"提取用于比较的键值的 Function"返回一个 Comparator
Comparator<Apple> c = Comparator.comparing(Apple::getWeight);
```

**① 逆序**：用不着建立另一个 Comparator 实例。接口有一个**默认方法 `reversed()`** 使给定的比较器逆序：

```java
inventory.sort(comparing(Apple::getWeight).reversed());    // 按重量递减排序
```

**② 比较器链**：如果两个苹果一样重怎么办？**`thenComparing`** 方法就是做这个用的——
它**接受一个函数作为参数**（就像 `comparing` 一样），**如果两个对象用第一个 Comparator 比较之后是一样的，就提供第二个 Comparator**：

```java
// 先按重量比较，重量相同再按原产国排序
inventory.sort(comparing(Apple::getWeight)
         .reversed()                       // 逆序
         .thenComparing(Apple::getCountry));  // 二级排序键
```

##### 3.8.2 谓词复合

`Predicate` 接口包括三个方法：**`negate`、`and` 和 `or`**，让你可以**重用已有的 Predicate 来创建更复杂的谓词**。

```java
Predicate<Apple> redApple = a -> "red".equals(a.getColor());

// ① negate：返回一个 Predicate 的"非"
Predicate<Apple> notRedApple = redApple.negate();      // 苹果不是红的

// ② and：两个 Lambda 组合 —— 红色且较重
Predicate<Apple> redAndHeavyApple = redApple.and(a -> a.getWeight() > 150);

// ③ or：进一步组合 —— 要么是重（150 克以上）的红苹果，要么是绿苹果
Predicate<Apple> redAndHeavyOrGreen =
    redApple.and(a -> a.getWeight() > 150)             // 红且重
            .or(a -> "green".equals(a.getColor()));    // 或 绿
```

> [!warning] 优先级陷阱
> `and` 与 `or` 是**从左到右依次结合**的，并不保证你心中设想的优先级。
> 上例中 `redApple.and(heavy).or(green)` 等价于 `(red && heavy) || green`。
> 若需要别的优先级，**必须用括号显式构造子谓词**，不要依赖方法链的顺序。

##### 3.8.3 函数复合

`Function` 接口配了 **`andThen`** 和 **`compose`** 两个默认方法，**它们都会返回 `Function` 的一个实例**。

```java
Function<Integer, Integer> f = x -> x + 1;    // 加 1
Function<Integer, Integer> g = x -> x * 2;    // 乘 2

// andThen：先对输入应用给定函数，再对输出应用另一个函数 → g(f(x))
Function<Integer, Integer> h = f.andThen(g);  // h(x) = g(f(x)) = (x+1)*2
System.out.println(h.apply(1));               // 输出 4

// compose：先把参数里那个函数作用于输入，再把函数本身作用于结果 → f(g(x))
Function<Integer, Integer> h2 = f.compose(g); // h2(x) = f(g(x)) = (x*2)+1
System.out.println(h2.apply(1));              // 输出 3
```

| 方法 | 数学含义 | 调用 `h.apply(x)` 的执行顺序 |
|---|---|---|
| `f.andThen(g)` | $g(f(x))$ | 先 `f` 后 `g` |
| `f.compose(g)` | $f(g(x))$ | 先 `g` 后 `f` |

> [!note] 记忆法
> **`andThen` = "然后再"**（顺着写）；**`compose` = "复合"**（参数先执行）。两者的方向正好相反，是选择题高频考点。

### 第 4 章 引入流

> [!abstract] 第 4 章主线
> 本章建立 **Stream** 的**概念模型**：流 = 从源生成的元素序列 + 数据处理操作 + 流水线 + 内部迭代。
> 三个必须刻进肌肉记忆的结论：**① 流只能遍历一次；② 流是"按需计算"的延迟集合，集合是"全部算好"的内存结构；③ 没有终端操作，中间操作一个都不会执行（惰性求值）。**

#### 4.1 流是什么

流是 Java API 的新成员，它允许你**以声明性方式处理数据集合**（通过查询语句来表达，而不是临时编写一个实现）。就现在来说，可以把它看成**遍历数据集的高级迭代器**。此外，**流还可以透明地并行处理**。

**对比：Java 7 vs Java 8**（需求：返回低热量的菜肴名称，并按卡路里排序）

```java
// ===== Java 7：命令式，全程手写控制流 =====
List<Dish> lowCaloricDishes = new ArrayList<>();
for (Dish d : menu) {                              // 1. 显式遍历做筛选
    if (d.getCalories() < 400) {
        lowCaloricDishes.add(d);
    }
}
Collections.sort(lowCaloricDishes, new Comparator<Dish>() {   // 2. 匿名类排序
    public int compare(Dish d1, Dish d2) {
        return Integer.compare(d1.getCalories(), d2.getCalories());
    }
});
List<String> lowCaloricDishesName = new ArrayList<>();
for (Dish d : lowCaloricDishes) {                  // 3. 再遍历一次提取名称
    lowCaloricDishesName.add(d.getName());
}

// 还引入了一个只用作中间结果的垃圾变量 lowCaloricDishes

// ===== Java 8：声明式 =====
List<String> lowCaloricDishesName =
    menu.stream()                                  // 从 menu 得到流
        .filter(d -> d.getCalories() < 400)        // 筛选
        .sorted(comparing(Dish::getCalories))      // 排序
        .map(Dish::getName)                        // 提取名称
        .collect(toList());                        // 归约成 List
```

**新方法的三个显而易见的好处（原文逐条）**：

| 好处 | 说明 |
|---|---|
| ① **声明性** | 说明**想要完成什么**（筛选低热量菜肴），而不是**如何实现**（循环 + if 控制流）。配合 **行为参数化**，可以轻松应对变化——要筛高卡路里只需换个 Lambda，**用不着复制粘贴代码** |
| ② **可链接** | 把几个基础操作链接起来表达复杂流水线（`filter` → `sorted` → `map` → `collect`），**同时保持代码清晰可读**。filter 的结果传给 sorted，再传给 map，最后传给 collect |
| ③ **与线程模型无关** | `filter`/`sorted`/`map`/`collect` 是**高层次构件**，内部实现**可以是单线程的，也可能透明地充分利用多核架构** |

> [!info] 建议复习原书图表：图 4-1 —— 命令式 vs Stream 版本对比
> 核心结论：**命令式版本必须引入一个只用作中间结果的"垃圾变量"（`lowCaloricDishes`），而 Stream 版本把它彻底消除**——流水线本身就是中间结果的载体。

#### 4.2 流简介

- Java 8 中的集合支持一个新的 **`stream()`** 方法，它返回一个流（接口定义在 **`java.util.stream.Stream`** 里）。
- 还有很多其他方法可以得到流：**利用数值范围**、**从 I/O 资源生成流元素**（见第 5 章）。

**简短定义**：流是「**从支持数据处理操作的源生成的元素序列**」。拆成五个要点：

| 要点 | 含义 |
|---|---|
| ① **元素序列** | 像集合一样提供访问特定元素类型的一组**有序值**的接口。但**集合讲的是数据**（以特定时间/空间复杂度存储和访问元素，如 `ArrayList` vs `LinkedList`），**流讲的是计算**（`filter`、`sorted`、`map`） |
| ② **源** | 流使用一个提供数据的源：**集合、数组或输入/输出资源**。★ **从有序集合生成流时会保留原有的顺序**——由列表生成的流，元素顺序与列表一致 |
| ③ **数据处理操作** | 支持类似数据库的操作与函数式语言常用操作：`filter`、`map`、`reduce`、`find`、`match`、`sort` 等。流操作**可以顺序执行，也可并行执行** |
| ④ **流水线** | **很多流操作本身会返回一个流**，这样多个操作可以链接起来形成一个大的流水线 |
| ⑤ **内部迭代** | 与使用迭代器显式迭代的集合不同，**流的迭代操作是在背后进行的** |

**示例流水线（取热量最高的三道菜名）**

```java
List<String> threeHighCaloricDishNames =
    menu.stream()                                  // 数据源：菜肴列表（菜单）
        .filter(d -> d.getCalories() > 300)        // 中间操作 → 返回 Stream
        .map(Dish::getName)                        // 中间操作 → 返回 Stream
        .limit(3)                                  // 中间操作 → 返回 Stream
        .collect(toList());                        // 终端操作 → 返回 List（不是流）
```

> [!note] 本例的两个关键观察（原文强调）
> 1. **`collect` 之前没有任何结果产生，实际上根本就没有从 `menu` 里选择元素**——链中的方法调用**都在排队等待，直到调用 `collect`**。
> 2. 声明式表达"查找热量最高的三道菜的菜名"——你**并没有去实现**筛选（filter）、提取（map）或截断（limit）功能，**Streams 库已经自带了**。
>    因此 **Stream API 在决定如何优化这条流水线时更为灵活**：例如筛选、提取和截断可以**一次进行**，并在**找到这三道菜后立即停止**（短路优化）。

#### 4.3 流与集合

- 集合概念和流概念都提供了配合"代表元素型有序值"的数据接口。所谓**有序**，指**一般按顺序取用值，而不是随机取用**。
- **关键差异在于"什么时候进行计算"**：

| 维度 | 集合（Collection） | 流（Stream） |
|---|---|---|
| 本质 | **内存中的数据结构**，包含目前所有的值 | **概念上固定的数据结构**（不能添加/删除元素） |
| 计算时机 | 每个元素**都得先算出来**才能添加到集合中 | **按需计算**（惰性） |
| 内存占用 | 全部元素常驻内存 | 只生成消费者需要的那些值 |
| 类比 | 一张已经拍好的 DVD | 一个**延迟创建的集合**：**只有消费者要求时才计算值**（生产者-消费者关系） |

> [!note] 生产者-消费者视角
> 用户仅仅从流中**提取需要的值**，而这些值——**在用户看不见的地方**——**只会按需生成**。

##### 4.3.1 只能遍历一次

- **和迭代器类似，流只能遍历一次。遍历完之后，就说这个流已经被消费掉了。**
- 你可以**从原始数据源那里再获得一个新的流**来重新遍历一遍（就像迭代器一样）。

> [!warning] 高频运行时异常
> ```java
> Stream<Dish> s = menu.stream();
> s.forEach(System.out::println);   // OK
> s.forEach(System.out::println);   // ✗ 抛出 IllegalStateException: stream has already
>                                   //   been operated upon or closed（流已被消费掉）
> ```
> 修正：每次重新调用 `menu.stream()` 拿新流。

##### 4.3.2 外部迭代与内部迭代

| 类型 | 谁做迭代 | 例子 |
|---|---|---|
| **外部迭代** | 使用 `Collection` 接口需要**用户去做迭代**（如 for-each） | `for (Dish d : menu) {...}` |
| **内部迭代** | **Streams 库帮你把迭代做了** | `menu.stream().filter(...)` |

> [!note] 内部迭代成立的前提
> 流利用了内部迭代替你把迭代做了，**但只有你已经预先定义好了能够隐藏迭代的操作列表（例如 `filter` 或 `map`），这个才有用**。
> 换言之：内部迭代的威力依赖于**库提供了一整套"行为参数化"的操作**——这正是第 1 章所说的 Stream 与 Lambda 必须一起出现的原因。

#### 4.4 流操作

`java.util.stream.Stream` 中的 `Stream` 接口定义了许多操作，分为**两大类**：

| 类别 | 定义 | 返回 | 例子 |
|---|---|---|---|
| **中间操作**（intermediate） | **可以连接起来**的流操作 | **另一个流** | `filter`、`map`、`sorted`、`distinct`、`limit`、`skip` |
| **终端操作**（terminal） | **关闭流**的操作 | **任何不是流的值**（`List`、`Integer`，甚至 `void`） | `collect`、`count`、`forEach`、`reduce`、`anyMatch`、`findFirst` |

##### 4.4.1 中间操作

- 诸如 `filter` 或 `sorted` 等中间操作**会返回另一个流**，这让多个操作可以连接起来形成一个查询。
- **重要的是：除非流水线上触发一个终端操作，否则中间操作不会执行任何处理**——它们会**在终端操作时一次性全部处理**。

> [!warning] 惰性求值（lazy）核心考点
> 中间操作**只是把操作登记到流水线上**，不产生任何计算。
> 因此 `Stream.of(1,2,3).map(i -> { System.out.println(i); return i*2; });` **不会打印任何东西**——因为没有终端操作。

##### 4.4.2 终端操作

- 终端操作会**从流的流水线生成结果**。其结果是**任何不是流的值**，比如 `List`、`Integer`，甚至 `void`。

```java
// forEach 是返回 void 的终端操作：对源中的每道菜应用一个 Lambda
menu.stream().forEach(System.out::println);
```

**判断练习（原文给出）**：

```java
long count = menu.stream()
                 .filter(d -> d.getCalories() > 300)   // 中间
                 .distinct()                           // 中间
                 .limit(3)                             // 中间
                 .count();                             // 终端
```

> [!note] 答案与判据
> 流水线中最后一个操作 **`count` 返回一个 `long`，这是一个非 `Stream` 的值**，因此**它是终端操作**。
> 前面的 `filter`、`distinct`、`limit` **都是连接起来的，并返回一个 `Stream`**，因此它们是中间操作。
> **通用判据：看返回类型——返回 `Stream` 的是中间操作，返回其它任何东西的是终端操作。**

##### 4.4.3 使用流

**流的使用一般包括三件事**：

1. 一个**数据源**（如集合）来执行一个查询；
2. 一个**中间操作链**，形成一条流的流水线；
3. 一个**终端操作**，执行流水线，并能生成结果。

> [!note] 与构建器模式的类比（原文给出，帮助理解）
> 流的流水线背后的理念**类似于构建器模式**：
> - 构建器模式中有一个**调用链用来设置一套配置** → 对流来说就是**一个中间操作链**；
> - 接着是**调用 `build()` 方法** → 对流来说就是**终端操作**。

### 第 5 章 使用流

> [!abstract] 第 5 章主线
> 本章是 Stream 的**算子字典**，四大类操作：**筛选切片（5.1）→ 映射（5.2）→ 查找匹配（5.3）→ 归约（5.4）**，再补充**数值流（5.6）**与**构建流（5.7）**。
> 复习目标：**看到需求能立刻写出流水线**，并且知道每个算子**返回什么**、**是否短路**、**是否有状态**。

#### 5.1 筛选和切片

##### 5.1.1 用谓词筛选

- `Streams` 接口支持 **`filter`** 方法。该操作**接受一个谓词（一个返回 boolean 的函数）作为参数**，并**返回一个包括所有符合谓词的元素的流**。

```java
Stream<T> filter(Predicate<? super T> predicate);   // 签名：T -> boolean，返回 Stream<T>

List<Dish> vegetarianMenu =
    menu.stream().filter(Dish::isVegetarian).collect(toList());
```

##### 5.1.2 筛选各异的元素

- 流支持 **`distinct`** 方法，返回一个**元素各异**的流——**根据流所生成元素的 `hashCode` 和 `equals` 方法实现**来判断重复。

```java
Stream<T> distinct();    // 去重的依据是 equals/hashCode，不是 ==

List<Integer> numbers = Arrays.asList(1, 2, 1, 3, 3, 2, 4);
numbers.stream()
       .filter(i -> i % 2 == 0)     // 先筛偶数：2, 2, 4
       .distinct()                  // 再去重：2, 4
       .forEach(System.out::println);
```

> [!warning] 易错点
> `distinct` 是**有状态操作**（需要记住历史见过的元素，见 5.4.2 末尾），在并行流中**需要额外的缓冲与通信开销**，大数据量时不便宜。

##### 5.1.3 截短流

- 流支持 **`limit(n)`** 方法，返回一个**不超过给定长度**的流；所需长度作为参数传给 `limit`。
- **如果流是有序的，则最多会返回前 `n` 个元素。**
- ★ **`limit` 也可以用在无序流上**（比如源是一个 `Set`）——**这种情况下 `limit` 的结果不会以任何顺序排列**。

```java
Stream<T> limit(long maxSize);

List<Dish> dishes = menu.stream()
                        .filter(d -> d.getCalories() > 300)
                        .limit(3)               // 只取前 3 个
                        .collect(toList());
```

##### 5.1.4 跳过元素

- 流支持 **`skip(n)`** 方法，返回一个**扔掉了前 `n` 个元素**的流。
- **如果流中元素不足 `n` 个，则返回一个空流。**
- ★ **`limit(n)` 和 `skip(n)` 是互补的。**

```java
Stream<T> skip(long n);

// 跳过前 2 道热量超过 300 的菜，返回剩下的
List<Dish> dishes = menu.stream().filter(d -> d.getCalories() > 300)
                        .skip(2).collect(toList());
```

| 算子 | 参数 | 返回 | 特性 |
|---|---|---|---|
| `filter` | `Predicate<T>` | `Stream<T>` | 无状态 |
| `distinct` | 无 | `Stream<T>` | **有状态**（需历史） |
| `limit(n)` | `long` | `Stream<T>` | **有状态 + 短路** |
| `skip(n)` | `long` | `Stream<T>` | **有状态** |

#### 5.2 映射

一个非常常见的数据处理套路就是**从某些对象中选择信息**。比如在 SQL 里你可以从表中选择一列。**Stream API 通过 `map` 和 `flatMap` 方法提供了类似的工具**。

##### 5.2.1 对流中每一个元素应用函数

- 流支持 **`map`** 方法，它**接受一个函数作为参数**。这个函数**会被应用到每个元素上，并将其映射成一个新的元素**。

```java
<R> Stream<R> map(Function<? super T, ? extends R> mapper);   // T -> R

// 提取菜名：getName 返回 String，所以 map 输出的是 Stream<String>
List<String> dishNames = menu.stream().map(Dish::getName).collect(toList());

// 每个单词有几个字母
List<String> words = Arrays.asList("Java 8", "Lambdas", "In", "Action");
List<Integer> wordLengths = words.stream()
                                 .map(String::length)          // Stream<Integer>
                                 .collect(toList());
```

> [!note] 类型变化是关键
> `map` **可以改变流的元素类型**（`Stream<Dish>` → `Stream<String>`），而 `filter` 不改变类型。
> 注意：**如果 Lambda 返回的是数组（如 `word.split("")`），`map` 得到的是 `Stream<String[]>`**——这正是 5.2.2 要解决的问题。

##### 5.2.2 流的扁平化

**需求**：给定单词列表 `["Hello","World"]`，返回其中各不相同的字符：`["H","e","l","o","W","r","d"]`。

**失败的尝试**：

```java
words.stream()
     .map(word -> word.split(""))     // ✗ 每个单词映射成 String[]
     .distinct()                      // ✗ 去重的是"数组"而不是字符
     .collect(toList());
```

> [!warning] 问题根源
> 传给 `map` 的 Lambda **为每个单词返回了一个 `String[]`**，因此 `map` 返回的流实际上是 **`Stream<String[]>`** 类型。
> 你真正想要的是用 **`Stream<String>`** 来表示一个字符流。

**半成品方案**：`Arrays.stream()` 可以**接受一个数组并产生一个流**：

```java
String[] arrayOfWords = {"Goodbye", "World"};
Stream<String> streamOfwords = Arrays.stream(arrayOfWords);   // String[] → Stream<String>
// 但 map(Arrays::stream) 会得到 Stream<Stream<String>> —— 流里套流，仍然搞不定
```

**正确方案：使用 `flatMap`**

```java
List<String> uniqueCharacters =
    words.stream()
         .map(w -> w.split(""))          // Stream<String[]>
         .flatMap(Arrays::stream)        // 把每个 String[] 扁平成 Stream<String> 并合并
         .distinct()                     // 现在去重的是"字符"
         .collect(Collectors.toList());
```

> [!note] `flatMap` 的语义（原文定义，背下来）
> **`flatMap` 方法的效果是：各个数组并不是分别映射成一个流，而是映射成流的内容。**
> 所有使用 `flatMap(Arrays::stream)` 时生成的单个流**都被合并起来，即扁平化为一个流**。
> 一句话：**`flatMap` 让你把一个流中的每个值都换成另一个流，然后把所有的流连接起来成为一个流。**

```java
<R> Stream<R> flatMap(Function<? super T, ? extends Stream<? extends R>> mapper);
```

> [!info] 建议复习原书图表：图 5-5 / 5-6 —— map 与 flatMap 对比
> 核心结论：**`map` 是一层包装（每个元素 → 一个流，得到流的流）；`flatMap` 是"换成内容再连接"，结果只有一层。**

#### 5.3 查找和匹配

另一个常见的数据处理套路是**看看数据集中的某些元素是否匹配一个给定的属性**。

##### 5.3.1 检查谓词是否至少匹配一个元素

**`anyMatch`** 方法可以回答"**流中是否有一个元素能匹配给定的谓词**"。

```java
boolean anyMatch(Predicate<? super T> predicate);    // 返回 boolean → 终端操作

if (menu.stream().anyMatch(Dish::isVegetarian)) {
    System.out.println("The menu is (somewhat) vegetarian friendly!!");
}
```

> [!note] 判据复习
> **`anyMatch` 方法返回一个 `boolean`，因此是一个终端操作。不返回 `Stream` 的操作都是终端操作。**

##### 5.3.2 检查谓词是否匹配所有元素

```java
boolean allMatch(Predicate<? super T> predicate);    // 全部匹配
boolean noneMatch(Predicate<? super T> predicate);   // 全部不匹配

// allMatch：流中的元素是否都能匹配给定谓词
boolean isHealthy = menu.stream().allMatch(d -> d.getCalories() < 1000);

// noneMatch：与 allMatch 相对，确保流中没有任何元素与给定谓词匹配
boolean isHealthy2 = menu.stream().noneMatch(d -> d.getCalories() >= 1000);
```

> [!note] 短路（short-circuiting）
> **`anyMatch`、`allMatch` 和 `noneMatch` 这三个操作都用到了所谓的"短路"**——
> 这是 **Java 中 `&&` 和 `||` 运算符短路在流中的版本**：不需要处理完整个流就能得出答案。
> 同理，`limit`、`findFirst`、`findAny` 也是短路操作。

##### 5.3.3 查找元素

**`findAny`** 方法将**返回当前流中的任意元素**。它可以与其他流操作结合使用。

```java
Optional<T> findAny();     // 返回 Optional<T> → 终端操作

// 找一道素食菜肴
Optional<Dish> dish = menu.stream()
                          .filter(Dish::isVegetarian)
                          .findAny();          // 在利用短路找到结果时立即结束
```

**为什么返回 Optional**：

- `Optional<T>` 类（`java.util.Optional`）是一个**容器类，代表一个值存在或不存在**。
- 因为 **`findAny` 可能什么元素都没找到**——引入 `Optional<T>` **就不用返回众所周知容易出问题的 `null`**（详见第 10 章）。

**Optional 的常用方法（此处先行了解）**：

| 方法 | 行为 |
|---|---|
| `isPresent()` | Optional **包含值时返回 `true`**，否则返回 `false` |
| `ifPresent(Consumer<T> block)` | **值存在时执行给定的代码块** |
| `T get()` | 值存在时返回值，**否则抛出 `NoSuchElementException`** |
| `T orElse(T other)` | 值存在时返回值，**否则返回一个默认值** |

##### 5.3.4 查找第一个元素

- 有些流有一个**出现顺序（encounter order）**来指定流中项目出现的**逻辑顺序**（比如由 `List` 或排序好的数据列生成的流）。对于这种流，你可能想要找到第一个元素，为此有 **`findFirst`** 方法。

```java
Optional<T> findFirst();

// 找出第一个平方能被 3 整除的数
List<Integer> someNumbers = Arrays.asList(1, 2, 3, 4, 5);
Optional<Integer> firstSquareDivisibleByThree =
    someNumbers.stream()
               .map(x -> x * x)
               .filter(x -> x % 3 == 0)
               .findFirst();        // 9
```

> [!warning] findFirst vs findAny（高频考点）
> **`findFirst` 在并行上限制更多。** 如果你**不关心返回的元素是哪个**，请使用 **`findAny`**，因为**它在使用并行流时限制较少**。
> 记忆：**并行流优先 `findAny`**；只有真的需要"顺序上的第一个"才用 `findFirst`。

#### 5.4 归约

此类查询需要**将流中所有元素反复结合起来，得到一个值**（比如一个 `Integer`）。这样的查询可被归类为**归约操作（将流归约成一个值）**。在函数式编程语言中称为 **fold**。

##### 5.4.1 元素求和

```java
// 传统 for-each
int sum = 0;
for (int x : numbers) { sum += x; }

// reduce
int sum = numbers.stream().reduce(0, (a, b) -> a + b);
```

**`reduce` 接受两个参数**：

1. 一个**初始值**，这里是 `0`；
2. 一个 **`BinaryOperator<T>`**，用来将两个元素结合起来产生一个新值，这里用的是 lambda `(a, b) -> a + b`。

```java
T reduce(T identity, BinaryOperator<T> accumulator);
Optional<T> reduce(BinaryOperator<T> accumulator);   // 无初始值版本
```

**执行过程（原文描述）**：

```
reduce(0, (a,b) -> a+b) 作用于流 [4, 5, 3, 9]：
  0 + 4 → 4    （0 是初始值作第一个参数 a，流的第一个元素 4 作 b）
  4 + 5 → 9    （累积值 9）
  9 + 3 → 12
 12 + 9 → 21   （最终归约成一个值）
```

```java
// 乘法同理，只需换一个 Lambda
int product = numbers.stream().reduce(1, (a, b) -> a * b);

// Java 8 的 Integer 新增了静态 sum 方法，用方法引用更简洁
int sum = numbers.stream().reduce(0, Integer::sum);
```

**无初始值的 reduce**：

```java
Optional<Integer> sum = numbers.stream().reduce((a, b) -> (a + b));
```

> [!warning] 为什么无初始值版本返回 `Optional`
> 考虑**流中没有任何元素**的情况：`reduce` **无法返回其和，因为它没有初始值**。
> 这就是为什么结果**被包裹在一个 `Optional` 对象里，以表明和可能不存在**。

##### 5.4.2 最大值和最小值

```java
// reduce 接受：一个初始值 + 一个把两个流元素结合起来的 Lambda
Optional<Integer> max = numbers.stream().reduce(Integer::max);
Optional<Integer> min = numbers.stream().reduce(Integer::min);
```

**练习：怎样用 `map` 和 `reduce` 数一数流中有多少个菜？**

```java
// 思路：把流中每个元素都映射成数字 1，然后用 reduce 求和 —— 这就是 map-reduce 模式
int count = menu.stream()
                .map(d -> 1)
                .reduce(0, (a, b) -> a + b);
```

> [!note] 更好的写法
> 也可使用**内置的 `count` 方法**计算流中元素的个数：`long count = menu.stream().count();`
> 结论：**诸如 `sum` 和 `max` 等内置的方法可以让常见归约模式的代码再简洁一点儿**——能用内置就别手写 reduce。

**reduce 的好处 & 并行化**：

- 相比于逐步迭代求和，**使用 `reduce` 的好处在于：这里的迭代被内部迭代抽象掉了**，这让**内部实现得以选择并行执行 reduce 操作**。
- **使用流对所有元素并行求和时，你的代码几乎不用修改**：把 `stream()` 换成 `parallelStream()`。

**流操作：无状态和有状态（原文分类，重要）**

| 类别 | 定义 | 例子 | 内部状态规模 |
|---|---|---|---|
| **无状态** | 从输入流中获取每一个元素，在输出流中得到 **0 或 1 个结果**；**没有内部状态**（假设用户提供的 Lambda 也没有内部可变状态） | `map`、`filter` | 无 |
| **有状态（有界）** | 需要内部状态来**累积结果**，但**不管流中有多少元素要处理，内部状态都是有界的** | `reduce`、`sum`、`max` | **有界**（小） |
| **有状态（无界）** | 从流中排序和删除重复项时都**需要知道先前的历史** | `sort`、`distinct` | **无界** |

> [!warning] 无界有状态操作的风险
> **排序要求所有元素都放入缓冲区后才能给输出流加入一个项目**，这一操作的**存储要求是无界的**。
> **要是流比较大或是无限的，就可能会有问题**（例如对一个无限流调用 `sorted()` 会耗尽内存）。

> [!warning] 语料缺失说明
> 语料在 5.4.2 之后**直接跳到 5.6 数值流，缺少 5.5 节**（原书 5.5 为「付诸实践」——交易员与交易的实战练习，`anyMatch`/`findAny`/`reduce` 的综合应用）。此处如实标注，不编造内容。

#### 5.6 数值流

**问题**：

```java
int calories = menu.stream()
                   .map(Dish::getCalories)     // Stream<Integer>，不是 Stream<int>
                   .reduce(0, Integer::sum);
```

> [!warning] 它有一个**暗含的装箱成本**——每个 `int` 都被包装成 `Integer`。
> 而且 **`Streams` 接口没有定义 `sum` 方法**，下面这种方法**不存在**（编译错误）：
> ```java
> int calories = menu.stream().map(Dish::getCalories).sum();   // ✗ Stream<T> 没有 sum()
> ```

##### 5.6.1 原始类型流特化

Java 8 引入了**三个原始类型特化流接口**来解决这个问题：`IntStream`、`DoubleStream`、`LongStream`，分别将流中的元素特化为 `int`、`double`、`long`，从而**避免了暗含的装箱成本**。

| 特性 | 说明 |
|---|---|
| 专用归约方法 | 每个接口都带来了常用数值归约的新方法，如**求和的 `sum`**、**找最大元素的 `max`** |
| 转回对象流 | 还有在必要时**把它们转换回对象流**的方法（`boxed()`） |

**① 映射到数值流**：常用方法是 **`mapToInt`、`mapToDouble` 和 `mapToLong`**——它们的工作方式和 `map` 一样，只是**返回的是一个特化流，而不是 `Stream<T>`**。

```java
IntStream mapToInt(ToIntFunction<? super T> mapper);
LongStream mapToLong(ToLongFunction<? super T> mapper);
DoubleStream mapToDouble(ToDoubleFunction<? super T> mapper);

// mapToInt 从每道菜中提取热量，返回 IntStream（而不是 Stream<Integer>）
int calories = menu.stream()
                   .mapToInt(Dish::getCalories)   // IntStream
                   .sum();                        // IntStream 才有 sum()
```

> [!note] 空流的默认值
> **如果流是空的，`sum` 默认返回 `0`**（`IntStream.sum()` 返回 `int`，不是 `Optional`）。

**② 转换回对象流**：

```java
// IntStream 的 map 操作接受的 Lambda 必须接受 int 并返回 int（一个 IntUnaryOperator），
// 只能产生原始整数。若要生成 Dish 这类值，需要先用 boxed() 转回 Stream<Integer>
Stream<Integer> boxed();

IntStream intStream = menu.stream().mapToInt(Dish::getCalories);
Stream<Integer> stream = intStream.boxed();   // 每个 int 装箱成一个 Integer
```

**③ 默认值 `OptionalInt`**：

- 如果你要计算 `IntStream` 中的**最大元素**，由于**没有默认值**，假如没有元素的话会出错。
- `Optional` 类是可以表示值存在或不存在的容器；**对于三种原始流特化，也分别有一个 Optional 原始类型特化版本：`OptionalInt`、`OptionalDouble` 和 `OptionalLong`**。

```java
OptionalInt maxCalories = menu.stream().mapToInt(Dish::getCalories).max();
// 无元素时没有默认值，需要自己给
int max = maxCalories.orElse(1);
```

> [!warning] 与 `Optional<Integer>` 的区别
> `OptionalInt` **没有 `map`/`flatMap`/`filter` 方法**（功能明显少于 `Optional<T>`），也没有 `Optional<Integer>` 那样的通用性。
> 拿 `OptionalInt` 后通常直接 `orElse(default)` 或 `ifPresent(...)` 消费掉。

##### 5.6.2 数值范围

Java 8 引入了两个可以用于 **`IntStream` 和 `LongStream`** 的静态方法，帮助生成数值范围：**`range`** 和 **`rangeClosed`**。
两个方法都是**第一个参数接受起始值，第二个参数接受结束值**：

| 方法 | 是否包含结束值 | 例子 |
|---|---|---|
| `IntStream.range(start, end)` | **不包含**结束值 | `range(1, 5)` → 1, 2, 3, 4 |
| `IntStream.rangeClosed(start, end)` | **包含**结束值 | `rangeClosed(1, 5)` → 1, 2, 3, 4, 5 |

```java
// 1 到 100 之间的勾股数（a*a + b*b == c*c）
IntStream.rangeClosed(1, 100)
         .filter(b -> Math.sqrt(a*a + b*b) % 1 == 0)
         .boxed()
         .map(b -> new int[]{a, b, (int) Math.sqrt(a*a + b*b)});
```

#### 5.7 构建流

如何从**值序列、数组、文件**来创建流，甚至**由生成函数来创建无限流**。

##### 5.7.1 由值创建流

```java
// Stream.of：接受任意数量的参数，通过显式值创建流
Stream<String> stream = Stream.of("Java 8 ", "Lambdas ", "In ", "Action");
stream.map(String::toUpperCase).forEach(System.out::println);

// Stream.empty：得到一个空流
Stream<String> emptyStream = Stream.empty();
```

##### 5.7.2 由数组创建流

```java
// Arrays.stream：接受一个数组作为参数
int[] numbers = {2, 3, 5, 7, 11, 13};
int sum = Arrays.stream(numbers).sum();      // 原始类型 int[] → IntStream，直接 sum
```

##### 5.7.3 由文件生成流

- Java 中用于处理文件等 I/O 操作的 **NIO API（非阻塞 I/O）已更新，以便利用 Stream API**。
- **`java.nio.file.Files` 中的很多静态方法都会返回一个流**。一个很有用的方法是 **`Files.lines`，它会返回一个由指定文件中的各行构成的字符串流**。

```java
// 统计文件中有多少个不重复的单词
long uniqueWords = 0;
try (Stream<String> lines = Files.lines(Paths.get("data.txt"), Charset.defaultCharset())) {
    uniqueWords = lines.flatMap(line -> Arrays.stream(line.split(" ")))  // 扁平成单词流
                       .distinct()                                       // 去重
                       .count();                                         // 计数
} catch (IOException e) {
    // 处理异常
}
```

> [!note] `flatMap` 在此的作用
> 使用 **`flatMap` 产生一个扁平的单词流，而不是给每一行生成一个单词流**（即避免 `Stream<Stream<String>>`）。

##### 5.7.4 由函数生成流：创建无限流

Stream API 提供了两个静态方法来从函数生成流：**`Stream.iterate`** 和 **`Stream.generate`**。

> [!warning] 无限流的定义
> 这两个操作可以创建所谓的**无限流**——**不像从固定集合创建的流那样有固定大小**。
> 由 `iterate` 和 `generate` 产生的流**会用给定的函数按需创建值，因此可以无穷无尽地计算下去**。
> **应该使用 `limit(n)` 来对这种流加以限制，否则会打印无穷多个值。**

**① 迭代 `iterate`**：

```java
static <T> Stream<T> iterate(final T seed, final UnaryOperator<T> f);

Stream.iterate(0, n -> n + 2)
      .limit(10)
      .forEach(System.out::println);      // 0, 2, 4, ..., 18
```

- ★ **这种 `iterate` 操作基本上是顺序的，因为结果取决于前一次应用。**
- 此操作将生成一个**无界的无限流**——**这个流没有结尾，因为值是按需计算的，可以永远计算下去**。我们使用 **`limit` 显式限制流的大小**。
- **一般来说，在需要依次生成一系列值的时候应该使用 `iterate`**，比如一系列日期：1 月 31 日、2 月 1 日，依此类推（第 12 章的 `LocalDate` 配合 `iterate` 是典型用法）。

**② 生成 `generate`**：

```java
static <T> Stream<T> generate(Supplier<T> s);

// generate 不是依次对每个新生成的值应用函数的，它接受一个 Supplier<T> 提供新的值
Stream.generate(Math::random)
      .limit(5)
      .forEach(System.out::println);      // 5 个 0 到 1 之间的随机双精度数
```

| 对比 | `iterate` | `generate` |
|---|---|---|
| 参数 | `种子 seed` + `UnaryOperator<T>` | `Supplier<T>` |
| 是否依赖前一个值 | **是**（`n -> n + 2`） | **否**（每个值独立产生） |
| 典型用途 | 依次生成序列（日期、斐波那契） | 生成随机数、常量流 |
| 并行友好度 | 基本顺序 | 更适合并行 |

> [!note] 补充（原文提到）
> 语料此处仅说明"你可以用 `limit` 方法显式限制流的大小，否则流将会无限长"。
> 另需注意：`generate` 在并行流中若 `Supplier` 有状态（如自己维护计数器），结果不可靠——可改用 `IntStream.range` 等。

#### 5.8 算子速查表（本章汇总）

| 操作 | 类型 | 参数 | 返回 | 短路 | 有状态 |
|---|---|---|---|---|---|
| `filter` | 中间 | `Predicate<T>` | `Stream<T>` | 否 | 否 |
| `distinct` | 中间 | — | `Stream<T>` | 否 | **是（无界）** |
| `limit(n)` | 中间 | `long` | `Stream<T>` | **是** | 是 |
| `skip(n)` | 中间 | `long` | `Stream<T>` | 否 | 是 |
| `map` | 中间 | `Function<T,R>` | `Stream<R>` | 否 | 否 |
| `flatMap` | 中间 | `Function<T,Stream<R>>` | `Stream<R>` | 否 | 否 |
| `sorted()` | 中间 | 可选 `Comparator<T>` | `Stream<T>` | 否 | **是（无界）** |
| `mapToInt/Long/Double` | 中间 | `ToXxxFunction<T>` | `IntStream/LongStream/DoubleStream` | 否 | 否 |
| `anyMatch` | **终端** | `Predicate<T>` | `boolean` | **是** | 否 |
| `allMatch` | **终端** | `Predicate<T>` | `boolean` | **是** | 否 |
| `noneMatch` | **终端** | `Predicate<T>` | `boolean` | **是** | 否 |
| `findAny` | **终端** | — | `Optional<T>` | **是** | 否 |
| `findFirst` | **终端** | — | `Optional<T>` | **是** | 否 |
| `forEach` | **终端** | `Consumer<T>` | `void` | 否 | 否 |
| `count` | **终端** | — | `long` | 否 | 否 |
| `reduce` | **终端** | `T identity, BinaryOperator<T>` | `T` / `Optional<T>` | 否 | **是（有界）** |
| `collect` | **终端** | `Collector<T,A,R>` | `R` | 否 | **是（有界）** |

### 第 6 章 用流收集数据

> [!abstract] 第 6 章主线
> `collect` 是 Stream 最强大的终端操作：它接受一个 **`Collector`（收集器）**，把"如何汇总"也参数化。
> 三层递进：**用现成工厂（6.2 归约汇总 / 6.3 分组 / 6.4 分区）→ 理解 `Collector` 接口的五个方法（6.5）→ 能自定义收集器**。
> 核心对照：**[命令式] 写很多代码做一件简单的事 → **Stream** + `groupingBy` 一句话搞定。**

**开篇对比（原文给出的震撼例子）**

```java
// 指令式：按货币对交易分组，要写一坨
Map<Currency, List<Transaction>> transactionsByCurrencies = new HashMap<>();
for (Transaction transaction : transactions) {
    Currency currency = transaction.getCurrency();
    List<Transaction> transactionsForCurrency = transactionsByCurrencies.get(currency);
    if (transactionsForCurrency == null) {
        transactionsForCurrency = new ArrayList<>();
        transactionsByCurrencies.put(currency, transactionsForCurrency);
    }
    transactionsForCurrency.add(transaction);
}

// 函数式：一句话
Map<Currency, List<Transaction>> transactionsByCurrencies =
    transactions.stream().collect(groupingBy(Transaction::getCurrency));
```

#### 6.1 收集器简介

> [!note] 函数式编程的主要优势（原文总结）
> 前一个例子清楚地展示了函数式编程相对于指令式编程的一个主要优势：**你只需指出希望的结果——"做什么"，而不用操心执行的步骤——"如何做"。**
> 在上一个例子里，**传递给 `collect` 方法的参数是 `Collector` 接口的一个实现**，也就是**给 Stream 中元素做汇总的方法**。

##### 6.1.1 收集器用作高级归约

- **对流调用 `collect` 方法将对流中的元素触发一个归约操作**（由 `Collector` 来参数化）。
- **`Collectors` 实用类提供了很多静态工厂方法**，可以方便地创建常见收集器的实例，只要拿来用就可以了。
- **最直接和最常用的收集器是 `toList` 静态方法**，它会把流中所有的元素收集到一个 `List` 中：

```java
List<Transaction> transactions = transactionStream.collect(Collectors.toList());
```

##### 6.1.2 预定义收集器

预定义收集器即那些可以从 **`Collectors`** 类提供的工厂方法（例如 `groupingBy`）创建的收集器。它们主要提供**三大功能**：

| 功能 | 代表工厂方法 |
|---|---|
| ① **将流元素归约和汇总为一个值** | `counting`、`maxBy`、`minBy`、`summingInt`、`averagingInt`、`summarizingInt`、`joining`、`reducing` |
| ② **元素分组** | `groupingBy`（单/双/三参数） |
| ③ **元素分区** | `partitioningBy` |

```java
// 约定：全文假定已静态导入 Collectors 的所有工厂方法
import static java.util.stream.Collectors.*;
// 于是可以写 counting() 而用不着写 Collectors.counting()
```

> [!tip] 强烈建议
> 实际开发中一律 `import static java.util.stream.Collectors.*;`，流水线可读性会有质的提升。

#### 6.2 归约和汇总

- 在**需要将流项目重组成集合时，一般会使用收集器**（`Stream` 方法 `collect` 的参数）。
- 再宽泛一点：**但凡要把流中所有的项目合并成一个结果时就可以用**。这个结果可以是任何类型，可以**复杂如代表一棵树的多级映射**，或是**简单如一个整数**。

```java
// counting：数一数菜单里有多少种菜
long howManyDishes = menu.stream().collect(Collectors.counting());
// 更直接的写法（推荐）
long howManyDishes = menu.stream().count();
```

##### 6.2.1 查找流中的最大值和最小值

可以使用两个收集器，**`Collectors.maxBy`** 和 **`Collectors.minBy`**，来计算流中的最大或最小值。
**这两个收集器接收一个 `Comparator` 参数来比较流中的元素**。

```java
Comparator<Dish> dishCaloriesComparator = Comparator.comparingInt(Dish::getCalories);
Optional<Dish> mostCalorieDish = menu.stream().collect(maxBy(dishCaloriesComparator));
```

> [!warning] 返回 `Optional` 的原因
> 流可能为空，此时"最大值"不存在——所以 `maxBy`/`minBy` 返回 `Optional<Dish>`。
> 若确定非空或想给默认值，用 **`collectingAndThen`** 解包（见 6.3.2）。

##### 6.2.2 汇总

**① 求和**：`Collectors.summingInt` 接受**一个把对象映射为求和所需 `int` 的函数**，并返回一个收集器；该收集器传给普通的 `collect` 方法后即执行汇总。

```java
int totalCalories = menu.stream().collect(summingInt(Dish::getCalories));
// 遍历流时：把每一道菜都映射为其热量，然后把这个数字累加到一个累加器（初始值 0）
```

- **`Collectors.summingLong` 和 `Collectors.summingDouble`** 作用完全一样，用于求和字段为 `long` 或 `double` 的情况。

**② 求平均**：`Collectors.averagingInt`，连同对应的 **`averagingLong`** 和 **`averagingDouble`**，可以计算数值的平均数：

```java
double avgCalories = menu.stream().collect(averagingInt(Dish::getCalories));
```

**③ 一次拿到全部统计信息**：`summarizingInt`（以及 `summarizingLong`、`summarizingDouble`）

```java
IntSummaryStatistics menuStatistics =
    menu.stream().collect(summarizingInt(Dish::getCalories));

// 打印结果（原文给出的真实输出，务必记住这个格式）：
// IntSummaryStatistics{count=9, sum=4300, min=120, average=477.777778, max=800}
```

| 工厂方法 | 返回统计类型 |
|---|---|
| `summarizingInt` | `IntSummaryStatistics` |
| `summarizingLong` | `LongSummaryStatistics` |
| `summarizingDouble` | `DoubleSummaryStatistics` |

`IntSummaryStatistics` 提供的取值方法：`getCount()`、`getSum()`、`getMin()`、`getAverage()`、`getMax()`。

> [!note] 何时用 summarizing
> 一次遍历同时拿到 count/sum/min/average/max——**避免为了多个指标遍历多次流**（尤其当源是 I/O 流、无法重复遍历时，这一步是必需的）。

##### 6.2.3 连接字符串

**`joining`** 工厂方法返回的收集器会**把对流中每一个对象应用 `toString` 方法得到的所有字符串连接成一个字符串**。

```java
// 无参版：直接拼接
String shortMenu = menu.stream().map(Dish::getName).collect(joining());
// porkbeefchickenfrench friesriceseason fruitpizzaprawnssalmon

// 重载版：接受元素之间的分界符
String shortMenu = menu.stream().map(Dish::getName).collect(joining(", "));
// pork, beef, chicken, french fries, rice, season fruit, pizza, prawns, salmon
```

> [!info] 建议复习原书图表：图 6-3 —— 归约操作的通用工作原理
> 核心结论：**利用累积函数，把一个初始化为起始值的累加器，与"把转换函数应用到流中每个元素上得到的结果"不断迭代合并起来**——这正是 `reducing(identity, mapper, op)` 三参数形式的可视化。

##### 6.2.4 广义的归约汇总

> [!note] 核心结论
> 前面讨论的**所有收集器，都是一个可以用 `reducing` 工厂方法定义的归约过程的特殊情况**。
> **`Collectors.reducing` 工厂方法是所有这些特殊情况的一般化。**

**① 三参数形式**

```java
int totalCalories = menu.stream().collect(reducing(0, Dish::getCalories, (i, j) -> i + j));
```

三个参数的含义：

| 位置 | 含义 | 本例 |
|---|---|---|
| 第 1 个 | **归约操作的起始值**，也是**流中没有元素时的返回值** | `0`（数值和的合适起点） |
| 第 2 个 | **转换函数**：把菜肴转换成一个表示其所含热量的 `int` | `Dish::getCalories` |
| 第 3 个 | **`BinaryOperator`**：将两个项目累积成一个同类型的值 | `(i, j) -> i + j` |

**② 单参数形式**

```java
// 找热量最高的菜
Optional<Dish> mostCalorieDish = menu.stream().collect(
        reducing((d1, d2) -> d1.getCalories() > d2.getCalories() ? d1 : d2));
```

> [!note] 单参数 reducing 的等价解释
> **可以把单参数 `reducing` 创建的收集器看作三参数方法的特殊情况**：它把**流中的第一个项目作为起点**，把**恒等函数**（即一个函数仅仅是返回其输入参数）**作为转换函数**。
> 这也意味着：**要是把单参数 `reducing` 收集器传给空流的 `collect` 方法，收集器就没有起点，因此返回一个 `Optional<Dish>` 对象。**

**③ 收集框架的灵活性：以不同的方法执行同样的操作**

```java
// 引用 Integer.sum，不必自己写表达同一操作的 Lambda
int totalCalories = menu.stream().collect(reducing(0, Dish::getCalories, Integer::sum));

// counting 收集器其实也是用三参数 reducing 实现的（JDK 源码形态）
public static <T> Collector<T, ?, Long> counting() {
    return reducing(0L, e -> 1L, Long::sum);   // 每个元素映射成 1L，再相加
}
```

**④ 练习：哪一种 `reducing` 用法能合法替代 `joining`？**

```java
// 原写法
String shortMenu = menu.stream().map(Dish::getName).collect(joining());

// 语句 1
String shortMenu = menu.stream().map(Dish::getName).collect(reducing((s1, s2) -> s1 + s2)).get();
// 语句 2
String shortMenu = menu.stream().collect(reducing((d1, d2) -> d1.getName() + d2.getName())).get();
// 语句 3
String shortMenu = menu.stream().collect(reducing("", Dish::getName, (s1, s2) -> s1 + s2));
```

> [!warning] 答案与原因（高频考点）
> **语句 1 和语句 3 是有效的，语句 2 无法编译。**
> 语句 2 无法编译的原因：**`reducing` 接受的参数是一个 `BinaryOperator<T>`，也就是一个 `BiFunction<T,T,T>`**——它需要的函数**必须能接受两个参数，然后返回一个相同类型的值**。
> 但语句 2 的 Lambda **接受的参数是两个菜（`Dish`），返回的却是一个字符串（`String`）**，类型不匹配。
>
> 补充：虽然语句 1 和语句 3 都能合法替代 `joining`，**始终建议使用 `joining` 收集器**（语义清晰，且内部用 `StringBuilder` 而不是反复创建字符串）。

> [!note] 选型原则（原文"根据情况选择最佳解决方案"）
> 函数式编程**通常提供了多种方法来执行同一个操作**。
> 收集器**比 `Stream` 接口上直接提供的方法用起来更复杂**，但好处是**能提供更高水平的抽象和概括，也更容易重用和自定义**。

#### 6.3 分组

一个常见的数据库操作是**根据一个或多个属性对集合中的项目进行分组**。

```java
// 按类型给菜单分类
Map<Dish.Type, List<Dish>> dishesByType = menu.stream().collect(groupingBy(Dish::getType));
// 结果：
// {FISH=[prawns, salmon], OTHER=[french fries, rice, season fruit, pizza], MEAT=[pork, beef, chicken]}
```

- 给 `groupingBy` 方法传递了一个 **`Function`（以方法引用的形式）**，它提取了流中每一道 `Dish` 的 `Dish.Type`。
- 我们把这个 Function 叫作**分类函数**，因为它用来把流中的元素分成不同的组。
- **分组操作的结果是一个 `Map`**：**把分组函数返回的值作为映射的键**，**把流中所有具有这个分类值的项目的列表作为对应的映射值**。

**分类函数可以很复杂**（不必是简单的属性访问器）：

```java
// 按热量区间分类：diet / normal / fat
public enum CaloricLevel { DIET, NORMAL, FAT }

Map<CaloricLevel, List<Dish>> dishesByCaloricLevel = menu.stream().collect(
    groupingBy(dish -> {
        if (dish.getCalories() <= 400)      return CaloricLevel.DIET;
        else if (dish.getCalories() <= 700) return CaloricLevel.NORMAL;
        else                                return CaloricLevel.FAT;
    }));
```

##### 6.3.1 多级分组

可以使用**双参数版本的 `Collectors.groupingBy`** 工厂方法创建的收集器——它**除了普通的分类函数之外，还可以接受 `collector` 类型的第二个参数**。
要进行二级分组，**把一个内层 `groupingBy` 传递给外层 `groupingBy`**，并定义一个为流中项目分类的二级标准：

```java
Map<Dish.Type, Map<CaloricLevel, List<Dish>>> dishesByTypeCaloricLevel =
    menu.stream().collect(
        groupingBy(Dish::getType,                    // 一级分类：按类型
                   groupingBy(dish -> {              // 二级分类：按热量等级
                       if (dish.getCalories() <= 400)      return CaloricLevel.DIET;
                       else if (dish.getCalories() <= 700) return CaloricLevel.NORMAL;
                       else                                return CaloricLevel.FAT;
                   })));
// {MEAT={DIET=[chicken], NORMAL=[beef], FAT=[pork]},
//  FISH={DIET=[prawns], NORMAL=[salmon]},
//  OTHER={DIET=[rice, seasonal fruit], NORMAL=[french fries, pizza]}}
```

- **这种多级分组操作可以扩展至任意层级，n 级分组就会得到一个代表 n 级树形结构的 n 级 `Map`。**

> [!info] "桶"模型（原文给出的理解方式，非常好用）
> 把 `groupingBy` 看作**"桶"**比较容易明白：
> **第一个 `groupingBy` 给每个键建立了一个桶**，然后**再用下游的收集器去收集每个桶中的元素**，以此得到 n 级分组。

##### 6.3.2 按子组收集数据

可以把第二个 `groupingBy` 收集器传给外层收集器实现多级分组。但**进一步说，传给第一个 `groupingBy` 的第二个收集器可以是任何类型，而不一定是另一个 `groupingBy`**。

**① 计数**：

```java
Map<Dish.Type, Long> typesCount = menu.stream().collect(groupingBy(Dish::getType, counting()));
// {MEAT=3, FISH=2, OTHER=4}
```

**② 恒等式（必记）**：

> [!note] **普通的单参数 `groupingBy(f)`（其中 `f` 是分类函数）实际上是 `groupingBy(f, toList())` 的简便写法。**

**③ 求每组最大值**：

```java
Map<Dish.Type, Optional<Dish>> mostCaloricByType = menu.stream()
        .collect(groupingBy(Dish::getType,
                            maxBy(comparingInt(Dish::getCalories))));
// {FISH=Optional[salmon], OTHER=Optional[pizza], MEAT=Optional[pork]}
```

**④ 把收集器的结果转换为另一种类型：`collectingAndThen`**

上例中每个值上包装的 `Optional` **没什么用**，你可能想要把它们去掉——即**把收集器返回的结果转换为另一种类型**。
可以使用 **`Collectors.collectingAndThen`** 工厂方法返回的收集器：

- 这个工厂方法**接受两个参数——要转换的收集器以及转换函数**，并**返回另一个收集器**。
- 这个收集器**相当于旧收集器的一个包装**，`collect` 操作的**最后一步就是将返回值用转换函数做一个映射**。
- ★ **这个操作放在这里是安全的，因为 `reducing` 收集器永远都不会返回 `Optional.empty()`**（分组得到的每个桶都非空）。

```java
Map<Dish.Type, Dish> mostCaloricByType = menu.stream()
        .collect(groupingBy(Dish::getType,
                 collectingAndThen(
                     maxBy(comparingInt(Dish::getCalories)),   // 要转换的收集器
                     Optional::get)));                         // 转换函数：解包
// {FISH=salmon, OTHER=pizza, MEAT=pork}
```

**⑤ 与 `groupingBy` 联合使用的其他收集器**

```java
// 对每一组分别求热量总和
Map<Dish.Type, Integer> totalCaloriesByType = menu.stream()
        .collect(groupingBy(Dish::getType, summingInt(Dish::getCalories)));
```

- 通过 `groupingBy` 第二个参数传递的收集器，**将会对分到同一组中的所有流元素执行进一步归约操作**。
- **`mapping`** 收集器：**其目的是在累加之前对每个输入元素应用一个映射函数**，这样就可以**让接受特定类型元素的收集器适应不同类型的对象**。

```java
// 对于每种类型的 Dish，菜单中都有哪些 CaloricLevel？
Map<Dish.Type, Set<CaloricLevel>> caloricLevelsByType = menu.stream().collect(
    groupingBy(Dish::getType,
               mapping(dish -> {                       // 转换函数：Dish → CaloricLevel
                   if (dish.getCalories() <= 400)      return CaloricLevel.DIET;
                   else if (dish.getCalories() <= 700) return CaloricLevel.NORMAL;
                   else                                return CaloricLevel.FAT;
               },
               toSet())));                             // 下游收集器：收集成 Set
// {OTHER=[DIET, NORMAL], MEAT=[DIET, NORMAL, FAT], FISH=[DIET, NORMAL]}
```

> [!note] `mapping` vs `map`
> `Collectors.mapping` 是**收集器层面的映射**（适配下游收集器的输入类型）；`Stream.map` 是**流层面的映射**（改变流元素类型）。
> 在 `groupingBy` 的下游一定要用 `mapping`，因为那里拿到的是"子流"，已经不是 `Stream` 了。

#### 6.4 分区

**分区是分组的特殊情况**：

- 由**一个谓词（返回一个布尔值的函数）**作为分类函数，它称为**分区函数**。
- 分区函数返回一个布尔值，这意味着**得到的分组 `Map` 的键类型是 `Boolean`**，于是它**最多可以分为两组——`true` 一组，`false` 一组**。

```java
Map<Boolean, List<Dish>> partitionedMenu =
    menu.stream().collect(partitioningBy(Dish::isVegetarian));
// {false=[pork, beef, chicken, prawns, salmon],
//  true=[french fries, rice, season fruit, pizza]}

// 通过键为 true 的值找出所有素食菜肴
List<Dish> vegetarianDishes = partitionedMenu.get(true);
```

> [!note] 分区 vs 筛选（原文对比）
> **用同样的分区谓词，对菜单 `List` 创建的流作筛选，然后把结果收集到另外一个 `List` 中也可以获得相同的结果：**
> ```java
> List<Dish> vegetarianDishes = menu.stream().filter(Dish::isVegetarian).collect(toList());
> ```
> 但分区多保留了一份 `false` 组的数据——这正是它的价值。

##### 6.4.1 分区的优势

> [!note] 分区的真正好处
> **分区的好处在于保留了分区函数返回 `true` 或 `false` 的两套流元素列表。**
> `partitioningBy` 工厂方法有一个**重载版本，可以传递第二个收集器**。

```java
// 找到素食和非素食中热量最高的菜
Map<Boolean, Dish> mostCaloricPartitionedByVegetarian = menu.stream().collect(
    partitioningBy(Dish::isVegetarian,
                   collectingAndThen(maxBy(comparingInt(Dish::getCalories)), Optional::get)));
// {false=pork, true=pizza}
```

**多级分区练习（原文三问，必做）**：

```java
// (1) 二级分区：先按素食分，再按热量 > 500 分
menu.stream().collect(partitioningBy(Dish::isVegetarian,
                                     partitioningBy(d -> d.getCalories() > 500)));
// 产生以下二级 Map：
// { false={false=[chicken, prawns, salmon], true=[pork, beef]},
//   true={false=[rice, season fruit], true=[french fries, pizza]}}

// (2) 这样写行不行？
menu.stream().collect(partitioningBy(Dish::isVegetarian, partitioningBy(Dish::getType)));
// ✗ 无法编译！

// (3) 统计每个分区的元素数
menu.stream().collect(partitioningBy(Dish::isVegetarian, counting()));
// 得到：{false=5, true=4}
```

> [!warning] (2) 为什么无法编译
> **因为 `partitioningBy` 需要一个谓词，也就是返回一个布尔值的函数。方法引用 `Dish::getType` 不能用作谓词**（它返回 `Dish.Type`，不是 `boolean`）。
> 若要多级分区，内层必须传一个返回 boolean 的 Lambda（如 (1) 的 `d -> d.getCalories() > 500`）。

**`Collectors` 类的静态工厂方法汇总表**（必背）

| 工厂方法 | 返回类型 | 作用 | 示例输出/说明 |
|---|---|---|---|
| `toList` | `List<T>` | 收集为 List | `[pork, beef, ...]` |
| `toSet` | `Set<T>` | 收集为 Set（去重） | `[pork, beef, ...]`（无序） |
| `toCollection` | `Collection<T>` | 收集到指定集合 | `toCollection(ArrayList::new)` |
| `toMap(kMapper, vMapper)` | `Map<K,V>` | 收集为 Map | 键冲突会抛 `IllegalStateException` |
| `toMap(k, v, mergeFn)` | `Map<K,V>` | 带冲突合并函数的 Map | 冲突时保留/替换由 mergeFn 决定 |
| `toConcurrentMap` | `ConcurrentMap<K,V>` | 并发 Map | 并行收集场景 |
| `counting` | `Long` | 计数 | `9` |
| `maxBy(comp)` / `minBy(comp)` | `Optional<T>` | 最值 | `Optional[pork]` |
| `summingInt/Long/Double` | `Integer/Long/Double` | 求和 | `4300` |
| `averagingInt/Long/Double` | `Double` | 求平均 | `477.777778` |
| `summarizingInt/Long/Double` | `XxxSummaryStatistics` | 一次拿全部统计 | `IntSummaryStatistics{count=9, sum=4300, ...}` |
| `joining()` / `joining(delim)` / `joining(delim, prefix, suffix)` | `String` | 字符串连接 | `pork, beef, chicken` |
| `reducing(...)` | 视参数 | 广义归约 | 见 6.2.4 |
| `groupingBy(f)` / `groupingBy(f, downstream)` / `groupingBy(f, mapFactory, downstream)` | `Map<K, List<T>>` / `Map<K, D>` | 分组 | `{MEAT=[pork, beef], ...}` |
| `partitioningBy(p)` / `partitioningBy(p, downstream)` | `Map<Boolean, ...>` | 分区 | `{false=[...], true=[...]}` |
| `collectingAndThen(c, f)` | 视 `f` | 收集后转换 | 解包 `Optional` |
| `mapping(f, downstream)` | 视 downstream | 收集前映射 | 子组提取属性 |

#### 6.5 收集器接口

`Collector` 接口的定义：

```java
public interface Collector<T, A, R> {
    Supplier<A> supplier();
    BiConsumer<A, T> accumulator();
    Function<A, R> finisher();
    BinaryOperator<A> combiner();
    Set<Characteristics> characteristics();
}
```

**三个泛型参数的含义**：

| 泛型 | 含义 |
|---|---|
| **`T`** | **流中要收集的项目的泛型** |
| **`A`** | **累加器的类型**——累加器是在收集过程中**用于累积部分结果的对象** |
| **`R`** | **收集操作得到的对象（通常但并不一定是集合）的类型** |

**示例**：`ToListCollector<T>` 将 `Stream<T>` 中的所有元素收集到一个 `List<T>` 里，签名如下：

```java
public class ToListCollector<T> implements Collector<T, List<T>, List<T>>
//                                              ↑T      ↑A        ↑R
```

##### 6.5.1 理解 Collector 接口声明的方法

- **前四个方法都会返回一个会被 `collect` 方法调用的函数**；
- **第五个方法 `characteristics` 则提供了一系列特征**——也就是**一个提示列表，告诉 `collect` 方法在执行归约操作的时候可以应用哪些优化（比如并行化）**。

**① 建立新的结果容器：`supplier` 方法**

- 必须返回一个**结果为空的 `Supplier`**，也就是一个**无参数函数**，调用时**创建一个空的累加器实例**，供数据收集过程使用。
- 对于将累加器本身作为结果返回的收集器（如 `ToListCollector`），**在对空流执行操作时，这个空的累加器也代表了收集过程的结果**。

```java
public Supplier<List<T>> supplier() {
    return () -> new ArrayList<T>();
}
// 也可以只传递一个构造函数引用
public Supplier<List<T>> supplier() {
    return ArrayList::new;
}
```

**② 将元素添加到结果容器：`accumulator` 方法**

- 返回**执行归约操作的函数**。
- 当遍历到流中**第 n 个元素**时，这个函数执行时会有两个参数：**保存归约结果的累加器（已收集了流中的前 n-1 个项目）**，以及**第 n 个元素本身**。
- **该函数返回 `void`，因为累加器是原位更新**——函数的执行**改变了累加器的内部状态**以体现遍历的元素的效果。

```java
public BiConsumer<List<T>, T> accumulator() {
    return (list, item) -> list.add(item);   // 把当前项目加进已遍历项目的列表
}
// 使用方法引用更简洁
public BiConsumer<List<T>, T> accumulator() {
    return List::add;
}
```

**③ 对结果容器应用最终转换：`finisher` 方法**

- 在遍历完流后，`finisher` 方法必须返回**在累积过程的最后要调用的一个函数**，以便**将累加器对象转换为整个集合操作的最终结果**。
- 通常，就像 `ToListCollector` 的情况一样，**累加器对象恰好符合预期的最终结果，因此无需转换**，所以 `finisher` 方法**只需返回 identity 函数**：

```java
public Function<List<T>, List<T>> finisher() {
    return Function.identity();
}
```

> [!note] 这三个方法已经足以对流进行**顺序归约**。实践中的实现细节可能还要复杂一点：**一方面是因为流的延迟性质**（可能在 `collect` 操作之前还需要完成其他中间操作的流水线），**另一方面则是理论上可能要进行并行归约**。

**④ 合并两个结果容器：`combiner` 方法**

- `combiner` 方法返回一个供归约操作使用的函数，它定义了**对流的各个子部分进行并行处理时，各个子部分归约所得的累加器要如何合并**。
- 对于 `toList` 而言，只要**把从流的第二个部分收集到的项目列表加到遍历第一部分时得到的列表后面**就行：

```java
public BinaryOperator<List<T>> combiner() {
    return (list1, list2) -> { list1.addAll(list2); return list1; };
}
```

> [!note] 有了该方法，**就可以对流进行并行归约了**——这是并行流收集的关键（见第 7 章）。

**⑤ `characteristics` 方法**

最后一个方法 `characteristics` 会返回一个**不可变的 `Characteristics` 集合**，它定义了收集器的行为——**尤其是关于流是否可以并行归约，以及可以使用哪些优化的提示**。
`Characteristics` 是一个**包含三个项目的枚举**：

| 枚举值 | 含义 |
|---|---|
| **`UNORDERED`** | **归约结果不受流中项目的遍历和累积顺序的影响** |
| **`CONCURRENT`** | **`accumulator` 函数可以从多个线程同时调用，且该收集器可以并行归约流**。如果收集器**没有标为 `UNORDERED`，那它仅在用于无序数据源时才可以并行归约** |
| **`IDENTITY_FINISH`** | **表明完成器方法返回的函数是一个恒等函数，可以跳过**。这种情况下，**累加器对象将会直接用作归约过程的最终结果**。这也意味着，**将累加器 `A` 不加检查地转换为结果 `R` 是安全的** |

原文对 `ToListCollector` 的判断：

> - 它是 **`IDENTITY_FINISH`** 的——因为用来累积流中元素的 `List` **已经是我们要的最终结果，用不着进一步转换**；
> - 它**并不是 `UNORDERED`**（语料原文此处表述为"因为不是有序的"，语义上有歧义/疑为笔误；按常理应理解为"**因为需要保持元素的累积顺序**"，此处如实标注）；
> - 它是 **`CONCURRENT`** 的，但**仅仅在背后的数据源无序时才会并行处理**。

> [!warning] 与 JDK 实际实现对照（补充，非原文）
> JDK 中 `Collectors.toList()` 返回的收集器 characteristics 实际为 **`IDENTITY_FINISH`（不含 `CONCURRENT`）**——因为 `ArrayList` 不是线程安全的，并行归约时靠 `combiner` 合并各子部分的 `ArrayList`，而不是让多线程并发调用同一个 `accumulator`。
> 复习时以"CONCURRENT 意味着 accumulator 可被多线程并发调用（通常需要线程安全的容器，如 `ConcurrentHashMap`）"这一机制理解为准。

##### 6.5.2 全部融合到一起

```java
// 自定义收集器可安全替代原生实现
List<Dish> dishes = menuStream.collect(new ToListCollector<Dish>());

// 标准写法
List<Dish> dishes = menuStream.collect(toList());
```

> [!note] 两者差异
> **`toList` 是一个工厂，而 `ToListCollector` 必须用 `new` 来实例化。**

**不必实现 `Collector` 接口的捷径**：

- 对于 **`IDENTITY_FINISH`** 的收集操作，还有一种方法可以得到同样的结果而**无需从头实现新的 `Collectors` 接口**——
- **`Stream` 有一个重载的 `collect` 方法，可以接受另外三个函数——`supplier`、`accumulator` 和 `combiner`**，其语义和 `Collector` 接口的相应方法返回的函数完全相同：

```java
List<Dish> dishes = menuStream.collect(
        ArrayList::new,          // supplier：建立结果容器
        List::add,               // accumulator：添加元素
        List::addAll);           // combiner：合并两个容器
```

> [!warning] 这个重载 collect 的限制
> **`collect` 方法不能传递任何 `Characteristics`，所以它永远都是一个 `IDENTITY_FINISH` 和 `CONCURRENT` 但并非 `UNORDERED` 的收集器。**
> 因此它**无法表达"结果顺序无关（UNORDERED）"这一优化提示**，也就**拿不到对应的并行优化**——需要精细控制时还是得实现 `Collector` 接口。

### 第 7 章 并行数据处理与性能

> [!abstract] 第 7 章主线
> 本章讲三件事：**① 并行流怎么用、有哪些坑（7.1）；② 底层 **ForkJoinPool** 分支/合并框架（7.2）；③ 决定并行效率的真正因素——**Spliterator** 的**可分解性**（7.3）。
> 一句话总纲：**并行流不是免费的，它的正确性依赖"无共享可变状态"，它的性能依赖"数据源能否低成本均匀拆分 + 合并代价是否小"。**

#### 7.1 并行流

`Stream` 接口可以让你非常方便地处理元素：**通过对收集源调用 `parallelStream` 方法来把集合转换为并行流**。

> [!note] 并行流的定义
> **并行流就是一个把内容分成多个数据块，并用不同的线程分别处理每个数据块的流。**
> 这样一来，你就可以**自动把给定操作的工作负荷分配给多核处理器的所有内核，让它们都忙起来**。

##### 7.1.1 将顺序流转换为并行流

```java
// 对顺序流调用 parallel 方法，让归约过程（求和）并行运行
public static long parallelSum(long n) {
    return Stream.iterate(1L, i -> i + 1)
                 .limit(n)
                 .parallel()                                  // ← 顺序流 → 并行流
                 .reduce(0L, Long::sum);
}
```

- **Stream 在内部分成了几块**，因此可以**对不同的块独立并行进行归约操作**，最后**同一个归约操作会将各个子流的部分归约结果合并起来，得到整个原始流的归约结果**。

> [!warning] `parallel()` 的真实行为（高频考点）
> 对顺序流调用 `parallel` 方法**并不意味着流本身有任何实际的变化**。
> **它在内部实际上就是设了一个 `boolean` 标志**，表示**你想让调用 `parallel` 之后进行的所有操作都并行执行**。
> 类似地，**对并行流调用 `sequential` 方法就可以把它变成顺序流**。
>
> 你可能以为把这两个方法结合起来，就能**更细化地控制遍历流时哪些操作并行、哪些顺序**——**但这是错觉**：最后一次调用的那个方法会**影响整条流水线**，不存在"局部并行"。
> 例：`.parallel().filter(...).sequential().map(...).parallel()` 最终整条流水线都是并行的。

**配置并行流使用的线程池**

| 问题 | 答案 |
|---|---|
| 并行流的线程从哪儿来？ | **并行流内部使用了默认的 `ForkJoinPool`** |
| 有多少个线程？ | **默认的线程数量就是你的处理器数量**，这个值由 **`Runtime.getRuntime().availableProcessors()`** 得到 |
| 怎么自定义？ | 通过系统属性 **`java.util.concurrent.ForkJoinPool.common.parallelism`** 改变线程池大小 |

```java
System.setProperty("java.util.concurrent.ForkJoinPool.common.parallelism", "12");
```

> [!warning] 三个必须知道的约束
> 1. 这是一个**全局设置**，因此**它将影响代码中所有的并行流**。
> 2. **目前还无法专为某一个并行流指定这个值**。
> 3. **一般而言，让 `ForkJoinPool` 的大小等于处理器数量是个不错的默认值**——不建议随便改。

##### 7.1.2 测量流性能

> [!warning] 语料缺失说明
> 语料在 7.1.1 之后**直接跳到 7.1.3，缺少 7.1.2 节**（原书 7.1.2 为「测量流性能」，用 JMH 之类的基准框架对比顺序流/并行流/`for` 循环/`LongStream.rangeClosed` 的求和性能，并给出"用 `LongStream.rangeClosed` 替代 `iterate` 才能并行化"这一关键结论）。此处如实标注，不编造具体测量数值。

##### 7.1.3 正确使用并行流

> [!warning] 错用并行流的首要原因（本书最重要的警告之一）
> **错用并行流而产生错误的首要原因，就是使用的算法改变了某些共享状态。**

```java
// ✗ 错误示范：共享可变累加器
public static long sideEffectSum(long n) {
    Accumulator accumulator = new Accumulator();
    LongStream.rangeClosed(1, n).parallel().forEach(accumulator::add);
    return accumulator.total;
}
public class Accumulator {
    public long total = 0;
    public void add(long value) { total += value; }   // ← 改变了共享状态
}
```

**为什么错（原理剖析）**：

1. **每次访问 `total` 都会出现数据竞争**。
2. **`total += value` 这一句看似简单，却不是一个原子操作**（读—改—写三步）。
3. **问题的根源在于：`forEach` 中调用的方法有副作用，它会改变多个线程共享的对象的可变状态。**
4. **如果你尝试用同步来修复，那就完全失去并行的意义了。**

> [!note] 唯一正确的做法
> **要是你想用并行 Stream 又不想引发类似的意外，就必须避免这种情况**——即**保持无副作用、无共享可变状态**。
> 正确写法是把累加交给框架的归约操作：`LongStream.rangeClosed(1, n).parallel().reduce(0L, Long::sum);`

##### 7.1.4 高效使用并行流

> [!note] 总原则（原文明确表态）
> 一般而言，**想给出任何关于什么时候该用并行流的定量建议都是不可能也毫无意义的**——因为任何类似"仅当至少有一千个（或一百万个或随便什么数字）元素时才用并行流"的建议，**对于某台特定机器上的某个特定操作可能是对的，但在略有差异的另一种情况下可能就是大错特错**。
> **如果有疑问，测量。把顺序流转成并行流轻而易举，但却不一定是好事。**

**六条定性准则（必背，面试高频）**：

| # | 准则 | 细节 |
|---|---|---|
| ① | **测量** | 有疑问就测，不要凭感觉 |
| ② | **留意装箱** | **自动装箱和拆箱操作会大大降低性能**。Java 8 有原始类型流（`IntStream`、`LongStream`、`DoubleStream`）来避免这种操作，**但凡有可能都应该用这些流** |
| ③ | **顺序依赖的操作在并行上更慢** | **特别是 `limit` 和 `findFirst` 等依赖于元素顺序的操作，它们在并行流上执行的代价非常大**。例如 **`findAny` 会比 `findFirst` 性能好**，因为它不一定要按顺序执行。**你总是可以调用 `unordered` 方法把有序流变成无序流**——如果你需要流中的 n 个元素而不是专门要前 n 个，对**无序并行流**调用 `limit` 可能比有序流更高效 |
| ④ | **小数据量不要用** | **对于较小的数据量，选择并行流几乎从来都不是一个好的决定**（并行化本身的开销大于收益） |
| ⑤ | **考虑数据结构是否易于分解** | **例如 `ArrayList` 的拆分效率比 `LinkedList` 高得多**——前者**用不着遍历就可以平均拆分**，后者**必须遍历**。**用 `range` 工厂方法创建的原始类型流也可以快速分解** |
| ⑥ | **考虑合并步骤的代价** | 要考虑**终端操作中合并步骤的代价是大是小**（例如 `Collector` 中的 **`combiner` 方法**）。**如果这一步代价很大，那么组合各子流部分结果所付出的代价就可能会超出通过并行流得到的性能提升** |

> [!info] 建议复习原书图表：图 7-1 —— 并行流的分块与归约
> 核心结论：**并行流的归约 = 分块独立归约 + 用同一个归约操作合并各子流的部分结果**——因此归约函数必须满足**结合律**（`(a⊕b)⊕c == a⊕(b⊕c)`），否则并行结果不可靠。

**数据源可分解性排序（记忆用）**：

| 数据源 | 分解效率 | 原因 |
|---|---|---|
| `ArrayList` / 数组 | **极好** | 随机访问，可 O(1) 算出中点并平均拆分 |
| `IntStream.range(...)` | **极好** | 数值范围可直接二分 |
| `HashSet` / `TreeSet` | 好 / 中等 | 可拆但不一定均匀 |
| `LinkedList` | **差** | 必须遍历到中点才能拆 |
| `Stream.iterate(...)` | **极差（甚至不可并行）** | 每个值依赖前一个值，本质顺序 |

#### 7.2 分支/合并框架

**目的**：**以递归方式将可以并行的任务拆分成更小的任务，然后将每个子任务的结果合并起来生成整体结果**。
- 它是 **`ExecutorService` 接口的一个实现**，把子任务分配给线程池（称为 **ForkJoinPool**）中的工作线程。

##### 7.2.1 使用 RecursiveTask

- 要把任务提交到这个池，必须创建 **`RecursiveTask<R>`** 的一个子类——**`R` 是并行化任务（以及所有子任务）产生的结果类型**；
- **如果任务不返回结果，则是 `RecursiveAction` 类型**（当然它可能会更新其他非局部结构）。
- 要定义 `RecursiveTask`，**只需实现它唯一的抽象方法 `compute`**：

```java
protected abstract R compute();
```

> [!note] `compute` 的双重职责
> 这个方法**同时定义了 ① 将任务拆分成子任务的逻辑，以及 ② 无法再拆分或不方便再拆分时生成单个子任务结果的逻辑**。
> 因此它的实现类似于下面的伪代码：

```java
if (任务足够小或不可再分) {
    顺序计算该任务的结果
} else {
    将任务分成两个子任务
    递归调用本方法，拆分每个子任务
    等待所有子任务完成
    合并每个子任务的结果
}
```

**完整示例：并行对前 n 个自然数求和**

```java
// 1) 定义 RecursiveTask
public class ForkJoinSumCalculator extends RecursiveTask<Long> {
    private final long[] numbers;
    private final int start;
    private final int end;
    public static final long THRESHOLD = 10_000;      // 不再拆分的下限

    public ForkJoinSumCalculator(long[] numbers) { this(numbers, 0, numbers.length); }
    private ForkJoinSumCalculator(long[] numbers, int start, int end) {
        this.numbers = numbers; this.start = start; this.end = end;
    }

    @Override
    protected Long compute() {
        int length = end - start;
        if (length <= THRESHOLD) {
            return computeSequentially();            // ① 足够小 → 顺序计算
        }
        // ② 拆分：左半 + 右半
        ForkJoinSumCalculator leftTask =
            new ForkJoinSumCalculator(numbers, start, start + length / 2);
        leftTask.fork();                             // 把左子任务排进 ForkJoinPool
        ForkJoinSumCalculator rightTask =
            new ForkJoinSumCalculator(numbers, start + length / 2, end);
        Long rightResult = rightTask.compute();      // 右子任务复用当前线程直接算
        Long leftResult  = leftTask.join();          // 等待左子任务结果
        return leftResult + rightResult;             // ③ 合并
    }

    private long computeSequentially() {
        long sum = 0;
        for (int i = start; i < end; i++) { sum += numbers[i]; }
        return sum;
    }
}

// 2) 提交到池
public static long forkJoinSum(long n) {
    long[] numbers = LongStream.rangeClosed(1, n).toArray();
    ForkJoinTask<Long> task = new ForkJoinSumCalculator(numbers);
    return new ForkJoinPool().invoke(task);         // 用 invoke 启动并行计算
}
```

> [!warning] 关于 `ForkJoinPool` 实例的数量
> **使用多个 `ForkJoinPool` 是没有什么意义的。**
> 正是出于这个原因，**一般来说把它实例化一次，然后把实例保存在静态字段中，使之成为单例**。
> - 创建时用了**默认的无参数构造函数**，这意味着**想让线程池使用 JVM 能够使用的所有处理器**。
> - 更确切地说，该构造函数将使用 **`Runtime.availableProcessors()`** 的返回值来决定线程池使用的线程数。
> - ★ **请注意 `availableProcessors` 方法虽然看起来是返回处理器数，但它实际上返回的是可用内核的数量，包括超线程生成的虚拟内核。**

**运行过程（原文描述）**：

1. 把任务传给 `ForkJoinPool` 时，这个任务**由池中的一个线程执行**，该线程**调用任务的 `compute` 方法**。
2. 该方法**检查任务是否小到足以顺序执行**；如果不够小，**把要求和的数组分成两半，分给两个新的 `ForkJoinSumCalculator`，它们也由 `ForkJoinPool` 安排执行**。
3. 这一过程**可以递归重复**，把原任务分为更小的任务，直到**满足不方便或不可能再进一步拆分的条件**。
4. 这时会**顺序计算每个任务的结果**，然后由分支过程创建的**（隐含的）任务二叉树遍历回到它的根**。
5. 接下来**合并每个子任务的部分结果**，从而得到总任务的结果。

##### 7.2.2 使用分支/合并框架的最佳做法

| # | 做法 | 原因 |
|---|---|---|
| ① | **必须在两个子任务的计算都开始之后再调用 `join`** | **对一个任务调用 `join` 方法会阻塞调用方，直到该任务做出结果**。否则**你得到的版本会比原始的顺序算法更慢更复杂**，因为**每个子任务都必须等待另一个子任务完成才能启动** |
| ② | **不应该在 `RecursiveTask` 内部使用 `ForkJoinPool` 的 `invoke` 方法** | 相反，你应该**始终直接调用 `compute` 或 `fork`**；**只有顺序代码才应该用 `invoke` 来启动并行计算** |
| ③ | **对其中一个子任务调用 `compute`，另一个调用 `fork`** | 对子任务调用 `fork` 可以把它排进 `ForkJoinPool`。**同时对左右两个子任务调用 `fork` 效率更低**——直接对其中一个调用 `compute`，**可以为这个子任务重用同一线程**，从而**避免在线程池中多分配一个任务造成的开销** |
| ④ | **不要指望用 IDE 的栈跟踪调试分支/合并计算** | **调用 `compute` 的线程并不是概念上的调用方**（后者是调用 `fork` 的那个），所以栈跟踪不反映逻辑关系 |
| ⑤ | **把 I/O 放一个子任务、计算放另一个** | 这样**计算就可以和输入/输出同时进行** |
| ⑥ | **不要理所当然认为并行更快** | 一个任务**可以分解成多个独立的子任务**，才能让性能在并行化时有所提升；**所有这些子任务的运行时间都应该比分出新任务所花的时间长** |
| ⑦ | **测量前要"预热"** | 分支/合并框架**需要"预热"，或者说要执行几遍才会被 JIT 编译器优化**——所以**测量性能之前跑几遍程序很重要**。同时要知道**编译器内置的优化可能带来优势（例如执行死码分析——删去从未被使用的计算）** |

##### 7.2.3 工作窃取

**为什么需要它**：

- **分出大量的小任务一般来说都是一个好的选择**。
- 理想情况下，划分并行任务时**应该让每个任务都用完全相同的时间完成，让所有的 CPU 内核都同样繁忙**。
- 不幸的是，实际中，**每个子任务所花的时间可能天差地别**——要么**划分策略效率低**，要么有**不可预知的原因**（如磁盘访问慢、需要和外部服务协调执行）。

**工作窃取（work stealing）机制**：

1. 这些任务**差不多被平均分配到 `ForkJoinPool` 中的所有线程上**。
2. **每个线程都为分配给它的任务保存一个双向链式队列**，**每完成一个任务，就会从队列头上取出下一个任务**开始执行。
3. 某个线程可能**早早完成了分配给它的所有任务**（队列已空），而其他线程还很忙。
4. 这时，**这个线程并没有闲下来，而是随机选了一个别的线程，从队列的尾巴上"偷走"一个任务**。
5. **这个过程一直继续下去，直到所有的任务都执行完毕，所有的队列都清空。**

> [!note] 结论（原文点明）
> **这就是为什么"要划成许多小任务而不是少数几个大任务"——这有助于更好地在工作线程之间平衡负载。**
> 一般来说，**这种工作窃取算法用于在池中的工作线程之间重新分配和平衡任务**。

> [!info] 建议复习原书图表：图 7-4 —— 工作窃取示意
> 核心结论：**空闲线程从"忙线程队列的尾部"偷任务（尾部通常是最大的、尚未被拆分执行的任务块），从而既减少竞争又自然实现负载均衡。**

#### 7.3 Spliterator

`Spliterator` 是 Java 8 中加入的另一个新接口，这个名字代表**"可分迭代器"（splitable iterator）**。

- **和 `Iterator` 一样，`Spliterator` 也用于遍历数据源中的元素**，但**它是为了并行执行而设计的**。
- **Java 8 已经为集合框架中包含的所有数据结构提供了一个默认的 `Spliterator` 实现。**
- **集合实现了 `Spliterator` 接口，接口提供了一个 `spliterator` 方法。**

```java
public interface Spliterator<T> {
    boolean tryAdvance(Consumer<? super T> action);
    Spliterator<T> trySplit();
    long estimateSize();
    int characteristics();
}
```

| 方法 | 说明 |
|---|---|
| `tryAdvance` | 行为**类似于普通的 `Iterator`**：**按顺序一个一个使用 `Spliterator` 中的元素，并且如果还有其他元素要遍历就返回 `true`** |
| `trySplit` | **专为 `Spliterator` 接口设计**——**它可以把一些元素划出去分给第二个 `Spliterator`（由该方法返回），让它们两个并行处理** |
| `estimateSize` | **估计还剩下多少元素要遍历**——**即使不那么确切，能快速算出一个值也有助于让拆分均匀一点** |
| `characteristics` | 返回一个 **`int`**，代表 **`Spliterator` 本身特性集的编码**。**使用 `Spliterator` 的客户可以用这些特性来更好地控制和优化它的使用** |

##### 7.3.1 拆分过程

**将 Stream 拆分成多个部分的算法是一个递归过程**：

```
第 1 步：对第一个 Spliterator 调用 trySplit，生成第二个 Spliterator
第 2 步：对这两个 Spliterator 调用 trySplit，这样总共就有了四个
第 3 步：框架不断对 Spliterator 调用 trySplit，直到它返回 null
         （表明它处理的数据结构不能再分割）
第 4 步：递归拆分终止 —— 这时所有的 Spliterator 调用 trySplit 都返回了 null
```

> [!note] **这个拆分过程也受 `Spliterator` 本身的特性影响，而特性是通过 `characteristics` 方法声明的。**

**Spliterator 的特性（`characteristics` 返回的编码位）**：

| 特性 | 含义 |
|---|---|
| `ORDERED` | 元素有既定的遍历顺序（如 `List`、数组） |
| `DISTINCT` | 元素两两不重复 |
| `SORTED` | 按某个比较器有序遍历 |
| `SIZED` | **`estimateSize()` 的返回值是精确的** |
| `SUBSIZED` | **`trySplit()` 创建的其他 `Spliterator` 也有确切大小** |
| `NONNULL` | 遍历的元素不会是 `null` |
| `IMMUTABLE` | 数据源不可变（遍历期间不会被添加/修改） |
| `CONCURRENT` | 数据源可被并发修改而无需外部同步 |

##### 7.3.2 实现你自己的 Spliterator

**需求**：开发一个简单的方法来数一个 `String` 中的单词数。

**① 以函数式风格重写单词计数器**

```java
// 把 String 转换成流。★ 原始类型流仅限于 int、long、double，
// 所以只能用 Stream<Character>（这意味着有装箱开销）
Stream<Character> stream = IntStream.range(0, SENTENCE.length())
                                    .mapToObj(SENTENCE::charAt);
```

归约时必须**保留由两个变量组成的状态**：一个 `int` 用来计数，一个 `boolean` 用来记住上一个 `Character` 是不是空格。
**因为 Java 没有元组（tuple，用来表示由异类元素组成的有序列表的结构，不需要包装对象），所以你必须创建一个新类 `WordCounter` 来把这个状态封装起来**：

```java
class WordCounter {
    private final int counter;          // 已数出的单词数
    private final boolean lastSpace;    // 上一个字符是否是空格

    public WordCounter(int counter, boolean lastSpace) {
        this.counter = counter; this.lastSpace = lastSpace;
    }

    // 定义如何更改状态：更确切地说是"用哪个状态来建立新的 WordCounter"，因为这个类是不可变的
    public WordCounter accumulate(Character c) {
        if (Character.isWhitespace(c)) {
            return lastSpace ? this : new WordCounter(counter, true);
        } else {
            return lastSpace ? new WordCounter(counter + 1, false) : this;
        }
    }

    // 对作用于 Character 流两个不同子部分的两个 WordCounter 的部分结果进行汇总
    public WordCounter combine(WordCounter wordCounter) {
        return new WordCounter(counter + wordCounter.counter, wordCounter.lastSpace);
    }

    public int getCounter() { return counter; }
}

// 归约 Character 流
private static int countWords(Stream<Character> stream) {
    WordCounter wordCounter = stream.reduce(new WordCounter(0, true),
                                            WordCounter::accumulate,   // accumulator
                                            WordCounter::combine);     // combiner
    return wordCounter.getCounter();
}
```

> [!note] 不可变性是关键
> `accumulate` 方法**定义了如何更改 `WordCounter` 的状态，或更确切地说是"用哪个状态来建立新的 `WordCounter`"，因为这个类是不可变的**。
> **每次遍历到 `Stream` 中的一个新的 `Character` 时，就会调用 `accumulate` 方法**；**调用第二个方法 `combine` 时，会对作用于 Character 流的两个不同子部分的两个 `WordCounter` 的部分结果进行汇总**（把两个内部计数器加起来）。

**② 让 WordCounter 并行工作 —— 结果出错！**

```java
System.out.println("Found " + countWords(stream.parallel()) + " words");
// 不幸的是，这次的输出是：
// Found 25 words        ← 正确答案是 19（示例句子），这里明显不对
```

> [!warning] 出错原因（本章最经典的例子）
> 问题的根源并不难找：**因为原始的 `String` 在任意位置拆分，所以有时一个词会被分为两个词，然后数了两次。**
> **这就说明：拆分流会影响结果，而把顺序流换成并行流就可能使结果出错。**
> 换言之——**归约函数必须是"与拆分方式无关的（结合律成立）"，否则并行化的结果不可靠**。

**③ 解决方案：自定义只在词尾拆分的 `Spliterator`**

```java
class WordCounterSpliterator implements Spliterator<Character> {
    private final String string;
    private int currentChar = 0;

    public WordCounterSpliterator(String string) { this.string = string; }

    // 把 String 中当前位置的 Character 传给 Consumer，并让位置加一
    @Override
    public boolean tryAdvance(Consumer<? super Character> action) {
        action.accept(string.charAt(currentChar++));
        return currentChar < string.length();     // 还有元素要遍历 → true
    }

    // ★ 最重要的方法：定义拆分数据结构的逻辑
    @Override
    public Spliterator<Character> trySplit() {
        int currentSize = string.length() - currentChar;
        if (currentSize < 10) {                  // 下限：低于它就不再拆
            return null;                         // null 表示无需进一步拆分
        }
        // 从待解析 String 块的中间开始试探，找到第一个空格才在此处拆开
        for (int splitPos = currentSize / 2 + currentChar;
                 splitPos < string.length(); splitPos++) {
            if (Character.isWhitespace(string.charAt(splitPos))) {
                Spliterator<Character> spliterator =
                    new WordCounterSpliterator(string.substring(currentChar, splitPos));
                currentChar = splitPos;          // 当前 Spliterator 从拆分点继续
                return spliterator;
            }
        }
        return null;
    }

    @Override
    public long estimateSize() {
        return string.length() - currentChar;    // 总长度与当前位置的差
    }

    @Override
    public int characteristics() {
        return ORDERED + SIZED + SUBSIZED + NONNULL + IMMUTABLE;
    }
}
```

**各部分的解释（原文逐条）**：

| 部分 | 说明 |
|---|---|
| 构造 | 这个 `Spliterator` **由要解析的 `String` 创建，并遍历其中的 `Character`，同时保存了当前正在遍历的字符位置** |
| `tryAdvance` | **把 `String` 中当前位置的 `Character` 传给 `Consumer`，并让位置加一**。作为参数传递的 `Consumer` **是一个 Java 内部类**，在遍历流时**将要处理的 `Character` 传给了一系列要对其执行的函数**（这里只有一个归约函数，即 `WordCounter` 的 `accumulate` 方法）。**如果新的指针位置小于 `String` 的总长，且还有要遍历的 `Character`，则 `tryAdvance` 返回 `true`** |
| `trySplit` | **是 `Spliterator` 中最重要的一个方法**，因为它**定义了拆分要遍历的数据结构的逻辑**。就像 `RecursiveTask` 的 `compute` 方法一样，**首先要设定不再进一步拆分的下限**。这里用了**一个非常低的下限——10 个 `Character`，仅仅是为了保证程序会对那个比较短的 `String` 做几次拆分**；**在实际应用中，你肯定要用更高的下限来避免生成太多的任务** |
| `estimateSize` | **还需要遍历的元素数，就是这个 `Spliterator` 解析的 `String` 的总长度和当前遍历的位置的差** |
| `characteristics` | 告诉框架这个 Spliterator 是 **`ORDERED`**（顺序就是 String 中各个 Character 的次序）、**`SIZED`**（`estimateSize` 的返回值是精确的）、**`SUBSIZED`**（`trySplit` 创建的其他 Spliterator 也有确切大小）、**`NONNULL`**（String 中不能有为 null 的 Character）和 **`IMMUTABLE`**（在解析 String 时不能再添加 Character，因为 String 本身是一个不可变类）的 |

**④ 运用 `WordCounterSpliterator`**

```java
Spliterator<Character> spliterator = new WordCounterSpliterator(SENTENCE);
Stream<Character> stream = StreamSupport.stream(spliterator, true);   // ← true = 并行流
System.out.println("Found " + countWords(stream) + " words");         // 结果正确
```

> [!note] 关键点
> **传给 `StreamSupport.stream` 工厂方法的第二个布尔参数意味着你想创建一个并行流。**
> 这样我们就在"**使用并行带来的性能**"与"**只在词尾拆分以保证正确性**"之间取得了平衡。

### 第 9 章 Java 默认方法

> [!abstract] 第 9 章主线
> 传统上接口只能声明方法，实现类必须提供全部实现——**一旦给接口加新方法，所有实现类都会编译失败**。Java 8 用 **默认方法**（`default` 修饰符 + 方法体）+ **接口静态方法** 打破这一环。
> 由此带来两件事：**① 接口可以平滑演进**（这是 Stream 能加进 `Collection` 的前提，呼应第 1 章）；**② 行为的多继承**，从而引出**冲突解决三规则**与 **`X.super.m()`** 语法。

> [!warning] 关于章节编号
> 本书（本语料目录）**没有第 8 章**——第 7 章之后直接是第 9 章。第 9 章是紧接第 7 章的下一个成员，文末 `## 未纳入源文件` 有专门说明。

#### 9.1 不断演进的 API 与兼容性

**问题的由来**：

- 传统上，Java 程序的接口是**将相关方法按照约定组合到一起**的方式。**实现接口的类必须为接口中定义的每个方法提供一个实现**，或者**从父类中继承它的实现**。
- 但是，**一旦类库的设计者需要更新接口、向其中加入新的方法，这种方式就会出现问题**。
- 现实情况是：**现存的实体类往往不在接口设计者的控制范围之内**，这些实体类为了适配新的接口约定也需要进行修改。
- **由于 Java 8 的 API 在现存的接口上引入了非常多的新方法，这种变化带来的问题也愈加严重。**

**Java 8 的解决方案**：**Java 8 中的接口现在支持在声明方法的同时提供实现**，通过两种方式完成：

| 方式 | 说明 |
|---|---|
| ① **接口内声明静态方法** | Java 8 允许在接口内声明 `static` 方法 |
| ② **默认方法** | Java 8 引入的新功能：**通过默认方法可以指定接口方法的默认实现**。换句话说，**接口能提供方法的具体实现**。因此，**实现接口的类如果不显式地提供该方法的具体实现，就会自动继承默认的实现** |

> [!note] 机制的价值
> **这种机制可以使你平滑地进行接口的优化和演进。**

**示例：`List.sort` 与 `Comparator.naturalOrder`**

```java
// List 接口中的 sort 方法是 Java 8 中全新的方法
default void sort(Comparator<? super E> c) {
    Collections.sort(this, c);       // 委托给既有的工具类
}
// 返回类型之前的新 default 修饰符 —— 通过它，我们能够知道一个方法是否为默认方法

List<Integer> numbers = Arrays.asList(3, 5, 1, 2, 6);
numbers.sort(Comparator.naturalOrder());   // naturalOrder 是 Comparator 的全新静态方法
```

- **`Comparator.naturalOrder`** 是 `Comparator` 接口的一个**全新的静态方法**，它**返回一个 `Comparator` 对象，并按自然序列对其中的元素进行排序**（即标准的字母数字方式排序）。

> [!warning] 为什么非要默认方法（原文核心论点）
> **向接口添加方法是诸多问题的罪恶之源**——一旦接口发生变化，实现这些接口的类往往也需要更新，提供新添方法的实现才能适配接口的变化。
> **如果你对接口以及它所有相关的实现有完全的控制，这可能不是个大问题。但是这种情况是极少的。**
> **这就是引入默认方法的目的：它让类可以自动地继承接口的一个默认实现。**

**静态方法及接口（消除伴随工具类）**：

- **同时定义接口以及工具辅助类（companion class）是 Java 语言常用的一种模式**，工具类定义了与接口实例协作的很多静态方法。
- 比如，**`Collections` 就是处理 `Collection` 对象的辅助类**。
- **由于静态方法可以存在于接口内部，你代码中的这些辅助类就没有了存在的必要**，你可以**把这些静态方法转移到接口内部**。
- **为了保持后向的兼容性，这些类依然会存在于 Java 应用程序的接口之中**（即 `Collections` 不会被删掉）。

**三种类型的兼容性（重要概念）**：

| 兼容性 | 定义 | 向接口添加新方法是否兼容？ |
|---|---|---|
| **二进制级兼容** | **现有的二进制执行文件能无缝持续链接（包括验证、准备和解析）和运行** | ✅ **是**兼容的——**如果新添加的方法不被调用，接口已经实现的方法可以继续运行，不会出现错误** |
| **源代码级兼容** | **引入变化之后，现有的程序依然能成功编译通过** | ❌ **不是**源码级兼容——**遗留代码并没有实现新引入的方法，所以它们无法顺利通过编译** |
| **函数行为兼容** | **变更发生之后，程序接受同样的输入能得到同样的结果** | ✅ **是**兼容的——**新添加的方法在程序中并未被调用** |

> [!note] 三者的关系（原文表述）
> **向接口添加新方法是二进制级的兼容，但最终编译实现接口的类时却会发生编译错误。**
> 这正是默认方法要解决的痛点：**让"加方法"同时满足这三种兼容**。

#### 9.2 概述默认方法

- **默认方法由 `default` 修饰符修饰，并像类中声明的其他方法一样包含方法体**。

```java
public interface Sized {
    int size();                              // 抽象方法
    default boolean isEmpty() {              // 默认方法
        return size() == 0;                  // 有方法体，调用了抽象方法
    }
}
```

> [!note] **这样任何一个实现了 `Sized` 接口的类都会自动继承 `isEmpty` 的实现。因此，向提供了默认实现的接口添加方法就是源码兼容的。**

**Java 8 中的抽象类 vs 抽象接口**：

| 对比点 | 抽象类 | 接口（含默认方法） |
|---|---|---|
| 抽象 + 有方法体 | ✅ 都能包含抽象方法和包含方法体的实现 | ✅ 都能 |
| 继承数量 | **一个类只能继承一个抽象类** | **一个类可以实现多个接口** |
| 通用状态 | **可以通过实例变量（字段）保存一个通用状态** | **接口不能有实例变量** |

> [!warning] 选型结论
> 需要**保存状态** → 只能用抽象类；
> 只是**复用行为代码**且希望**可多继承组合** → 用带默认方法的接口。

#### 9.3 默认方法的使用模式

默认方法的**两种用例**：**① 可选方法；② 行为的多继承**。

##### 9.3.1 可选方法

**背景问题**：类实现了接口，**却刻意地将一些方法的实现留白**。

- 以 `Iterator` 接口为例：`Iterator` 定义了 `hasNext`、`next`，**还定义了 `remove` 方法**。
- **Java 8 之前，由于用户通常不会使用该方法，`remove` 方法常被忽略**。
- 因此，**实现 `Iterator` 接口的类通常会为 `remove` 方法放置一个空的实现**——**这些都是些毫无用处的模板代码**。

**采用默认方法之后**：你可以**为这种类型的方法提供一个默认的实现**，这样**实体类就无需在自己的实现中显式地提供一个空方法**。

```java
interface Iterator<T> {
    boolean hasNext();
    T next();
    default void remove() {                              // Java 8 的默认实现
        throw new UnsupportedOperationException();        // 不支持就直接抛异常
    }
}
```

> [!note] 收益
> **通过这种方式，你可以减少无效的模板代码。实现 `Iterator` 接口的每一个类都不需要再声明一个空的 `remove` 方法了，因为它现在已经有一个默认的实现。**
> （顺带的好处：语义更诚实——不支持就明确抛 `UnsupportedOperationException`，而不是静默空实现。）

##### 9.3.2 行为的多继承

> [!note] 定义
> **默认方法让之前无法想象的事儿以一种优雅的方式得以实现，即行为的多继承**——这是一种**让类从多个来源重用代码的能力**。
> 前提：**Java 的类只能继承单一的类，但是一个类可以实现多接口。**
> **类型的多继承**：Java 8 中接口方法可以包含实现，**类可以从多个接口中继承它们的行为（即实现的代码）**。
> **保持接口的精致性和正交性能帮助你在现有的代码基上最大程度地实现代码复用和行为组合。**

**① 利用正交方法的精简接口**

> 场景：为游戏定义多个具有不同特质的形状。有的形状需要调整大小，但不需要旋转；有的需要旋转和移动，但不需要调整大小。**这种情况下，你怎么设计才能尽可能地重用代码？**

```java
// 定义一个单独的 Rotatable 接口，提供两个抽象方法 + 一个基于它们的默认方法
public interface Rotatable {
    void setRotationAngle(int angleInDegrees);     // 抽象：由实现类提供
    int getRotationAngle();                        // 抽象：由实现类提供

    default void rotateBy(int angleInDegrees) {    // 默认：由上面两个抽象方法推导
        setRotationAngle((getRotationAngle() + angleInDegrees) % 360);
    }
}
```

> [!note] 与模板设计模式的相似之处
> **这种方式和模板设计模式有些相似，都是以其他方法需要实现的方法定义好框架算法。**
> **实现了 `Rotatable` 的所有类都需要提供 `setRotationAngle` 和 `getRotationAngle` 的实现，但与此同时它们也会天然地继承 `rotateBy` 的默认实现。**

类似地，可以定义 `Moveable` 和 `Resizable`：

```java
public interface Moveable {
    int getX(); void setX(int x);
    int getY(); void setY(int y);
    default void moveHorizontally(int distance) { setX(getX() + distance); }
    default void moveVertically(int distance)   { setY(getY() + distance); }
}

public interface Resizable {
    int getWidth();  void setWidth(int width);
    int getHeight(); void setHeight(int height);
    default void setRelativeSize(int wFactor, int hFactor) {
        setWidth(getWidth() / wFactor);
        setHeight(getHeight() / hFactor);
    }
}
```

**② 组合接口**

通过组合这些接口，可以为游戏创建不同的实体类：

```java
// Monster 可以移动、旋转和缩放 —— 只需 implements 三个接口，无需复制粘贴代码
public class Monster implements Rotatable, Moveable, Resizable {
    // 只需实现 6 个抽象方法，12 个默认方法自动继承
}

// 另一个类：能移动和旋转，但不能缩放 —— 同样无需复制粘贴
public class Sun implements Rotatable, Moveable {
    // 复用 Moveable 和 Rotatable 接口的默认实现
}
```

> [!tip] 设计启示
> 这就是"**正交接口 + 默认方法**"的价值：**行为被切成最小可组合的单元**，任何组合都无需重写代码。

#### 9.4 解决冲突的规则

**问题**：**有可能出现一个类继承了多个方法而它们使用的却是同样的函数签名。这种情况下，类会选择使用哪一个函数？** → 这就是**菱形继承问题**。

##### 9.4.1 解决问题的三条规则

如果一个类**使用相同的函数签名从多个地方**（比如另一个类或接口）**继承了方法**，通过**三条规则**可以进行判断：

| 规则 | 内容 |
|---|---|
| **(1) 类中的方法优先级最高** | **类或父类中声明的方法的优先级高于任何声明为默认方法的优先级** |
| **(2) 子接口的优先级更高** | 若无法依据第一条判断：**函数签名相同时，优先选择拥有最具体实现的默认方法的接口，即如果 `B` 继承了 `A`，那么 `B` 就比 `A` 更加具体** |
| **(3) 显式覆盖** | 若还是无法判断：**继承了多个接口的类必须通过显式覆盖和调用期望的方法，显式地选择使用哪一个默认方法的实现** |

##### 9.4.2 选择提供了最具体实现的默认方法的接口

```java
public interface A { default void hello() { System.out.println("Hello from A"); } }
public interface B extends A { default void hello() { System.out.println("Hello from B"); } }
public class C implements B, A { }        // 或 implements A, B 都一样
```

> [!note]
> **按照规则 (2)，应该选择的是提供了最具体实现的默认方法的接口。由于 `B` 比 `A` 更具体，所以应该选择 `B` 的 `hello` 方法。程序会打印输出 `"Hello from B"`。**

**变体一：`C` 继承自 `D`，而 `D` 实现了 `A`**

```java
public class D implements A { }                       // D 未覆盖 hello，拥有 A 的默认方法
public class C extends D implements B, A { }          // C 继承 D，同时实现 B 和 A
```

> [!note]
> **依据规则 (1)，类中声明的方法具有更高的优先级。`D` 并未覆盖 `hello` 方法，可是它实现了接口 `A`，所以它就拥有了接口 `A` 的默认方法。**
> **规则 (2) 说如果类或者父类没有对应的方法，那么就应该选择提供了最具体实现的接口中的方法。因此，编译器会在接口 `A` 和接口 `B` 的 `hello` 方法之间做选择。由于 `B` 更加具体，所以程序会再次打印输出 `"Hello from B"`。**

**变体二：如果 `D` 显式覆盖了从 `A` 继承的 `hello` 方法**

```java
public class D implements A {
    public void hello() { System.out.println("Hello from D"); }
}
public class C extends D implements B, A { }
```

> [!note]
> **这次输出 `"Hello from D"`**——因为**规则 (1) 优先：类（含父类）中声明的方法优先级最高**，规则 (2) 根本用不上。

> [!warning] 记忆顺序
> **永远先看类/父类中是否有该方法 → 再看哪个接口更具体 → 都不行就显式覆盖。**

##### 9.4.3 冲突及如何显式地消除歧义

**假设 `B` 不再继承 `A`**：

```java
public interface A { default void hello() { System.out.println("Hello from A"); } }
public interface B { default void hello() { System.out.println("Hello from B"); } }
public class C implements B, A { }        // ✗ 编译错误
```

> [!warning] 编译错误原文
> 这时**规则 (2) 就无法进行判断了，因为从编译器的角度看没有哪一个接口的实现更加具体**。
> Java 编译器会抛出编译错误：
> **`Error: class C inherits unrelated defaults for hello() from types B and A.`**

**冲突的解决**：

> 解决这种两个可能的有效方法之间的冲突**没有太多方案；你只能显式地决定你希望在 `C` 中使用哪一个方法**。
> 为了达到这个目的，你可以**覆盖类 `C` 中的 `hello` 方法，在它的方法体内显式地调用你希望调用的方法**。
> **Java 8 中引入了一种新的语法 `X.super.m(…)`，其中 `X` 是你希望调用的 `m` 方法所在的父接口。**

```java
public class C implements B, A {
    @Override
    public void hello() {
        B.super.hello();      // ← 显式选择调用父接口 B 的默认实现
    }
}
// 输出："Hello from B"

// 也可以两者都不用，自己写全新实现，或者两者都用：
public class C implements B, A {
    @Override
    public void hello() {
        A.super.hello();      // 先调用 A 的
        B.super.hello();      // 再调用 B 的
    }
}
```

> [!warning] `X.super.m()` 的适用条件
> **`X` 必须是当前类的"直接父接口"**，且该方法在 `X` 中是**默认方法**（抽象方法没有实现可调用）。
> 注意与 `super.m()` 区分：`super.m()` 调用父类，**`X.super.m()` 调用父接口**。

##### 9.4.4 菱形继承问题

**标准菱形**：`D implements B, C`，而 `B extends A`、`C extends A`，只有 `A` 声明了默认方法。

```java
public interface A { default void hello() { System.out.println("Hello from A"); } }
public interface B extends A { }
public interface C extends A { }
public class D implements B, C { }
```

> [!note]
> 这种情况下类 `D` 中的默认方法到底继承自什么地方——源自 `B` 的默认方法，还是源自 `C` 的默认方法？
> **实际上只有一个方法声明可以选择。只有 `A` 声明了一个默认方法。由于这个接口是 `D` 的父接口，代码会打印输出 `"Hello from A"`。**
> （这是菱形继承中**不冲突**的情形——两条路径最终指向同一个声明。）

**变体一：`B` 中也提供了同样的默认 `hello` 方法**

> **根据规则 (2)，编译器会选择提供了更具体实现的接口中的方法。由于 `B` 比 `A` 更加具体，所以编译器会选择 `B` 中声明的默认方法。**

**变体二：`B` 和 `C` 都用相同签名声明了 `hello`**

> **如果 `B` 和 `C` 都使用相同的函数签名声明了 `hello` 方法，就会出现冲突，需要显式地指定使用哪个方法**（用 9.4.3 的 `X.super.m()` 语法）。

**变体三：在 `C` 接口中添加一个抽象的 `hello` 方法**

```java
public interface C extends A {
    void hello();        // ← 这次添加的是抽象方法，不是默认方法
}
public class D implements B, C { }   // ✗ 编译错误：D 必须实现 hello
```

> [!warning] 结论（易被忽略的一条）
> **这个新添加到 `C` 接口中的抽象方法 `hello` 比由接口 `A` 继承而来的 `hello` 方法拥有更高的优先级，因为 `C` 接口更加具体。**
> **因此，类 `D` 现在需要为 `hello` 显式地添加实现，否则该程序无法通过编译。**
> 即：**更具体的接口中的抽象方法会"覆盖掉"父接口的默认方法，把实现责任重新推给实现类。**

### 第 10 章 用 Optional 取代 null

> [!abstract] 第 10 章主线
> 本章解决 Java 世界的"十亿美元错误"：`NullPointerException`。
> 核心思想：**不要再用 `null` 表示"缺失"，改用 `Optional<T>` 把"可能缺失"这件事写进类型系统**，从而**强迫调用方处理缺失情况**。
> 复习重点：**创建（`empty`/`of`/`ofNullable`）→ 转换（`map`）→ 链接（`flatMap`）→ 取值（`orElse`/`orElseGet`/`orElseThrow`/`ifPresent`/`get`）→ 过滤（`filter`）→ 组合（两个 Optional）**。

#### 10.1 如何为缺失的值建模

**可能产生 `NullPointerException` 的例子**：

```java
// 经典三层引用链：任一层为 null 就炸
public String getCarInsuranceName(Person person) {
    return person.getCar().getInsurance().getName();     // NPE 高发
}
```

##### 10.1.1 采用防御式检查减少 NullPointerException

**第一次尝试：深层质疑（deep doubt）**

```java
public String getCarInsuranceName(Person person) {
    if (person != null) {
        Car car = person.getCar();
        if (car != null) {
            Insurance insurance = car.getInsurance();
            if (insurance != null) {
                return insurance.getName();
            }
        }
    }
    return "Unknown";      // 如果引用链上任何一个解变量为 null，就返回 "Unknown"
}
```

> [!warning] "深层质疑"的问题（原文批判）
> 它**不断重复着一种模式：每次你不确定一个变量是否为 null 时，都需要添加一个进一步嵌套的 if 块，也增加了代码缩进的层数**。
> **很明显，这种方式不具备扩展性，同时还牺牲了代码的可读性。**

**第二次尝试：提前返回（多个退出点）**

```java
public String getCarInsuranceName(Person person) {
    if (person == null) return "Unknown";
    Car car = person.getCar();
    if (car == null) return "Unknown";
    Insurance insurance = car.getInsurance();
    if (insurance == null) return "Unknown";
    return insurance.getName();
}
```

> [!warning] 第二种方案的问题（原文批判，两条）
> 1. **远非理想**：现在这个方法有了**四个截然不同的退出点**，**使得代码的维护异常艰难**。
> 2. **更糟的是**：发生 null 时返回的默认值（字符串 `"Unknown"`）**在三个不同的地方重复出现**——**出现拼写错误的概率不小**。

> [!note] 根本缺陷（原文点明）
> **这种流程是极易出错的；如果你忘记检查了那个可能为 null 的属性会怎样？**
> ——答案就是 `NullPointerException` 又回来了，而且**编译器不会给你任何提示**。

##### 10.1.2 null 带来的种种问题

> [!warning] 语料缺失说明
> 语料中 **10.1.2 只有标题、没有正文内容**（原文此处应有对 null 问题的系统列举：它是错误之源、使代码膨胀、破坏 Java 的"万物皆对象"哲学、在类型系统里开了个口子、自身无语义等）。此处如实标注缺失。

复习提示（**以下为按本章主题归纳的通用要点，非语料原文**）：

| null 的问题 | 说明 |
|---|---|
| **错误之源** | `NullPointerException` 是 Java 程序最常见的异常 |
| **代码膨胀** | 到处都是 null 检查，代码可读性急剧下降 |
| **无语义** | `null` 自身没有任何语义，无法表达"缺失"的含义（是没查？还是不允许？） |
| **破坏 Java 哲学** | Java 一直强调"万物皆对象"，`null` 却在类型系统上开了个口子 |
| **类型系统漏洞** | `null` 可以赋给任何引用类型，编译器**无法帮你检查** |
| **无解** | 一个 null 值什么信息都没有，无法追溯"为什么缺失" |

#### 10.2 Optional 类入门

**Java 8 中引入了一个新的类 `java.util.Optional<T>`——这是一个封装 Optional 值的类。**

> [!note] 建模方式的转变（原文核心例子）
> 如果你知道**一个人可能有也可能没有车**，那么 `Person` 类内部的 `car` 变量**就不应该声明为 `Car`**（遭遇某人没有车时把 null 引用赋值给它），
> 而是应该**直接将其声明为 `Optional<Car>` 类型**。

```java
public class Person {
    private Optional<Car> car;             // 可能为 Optional.empty()
    public Optional<Car> getCar() { return car; }
}
public class Car {
    private Optional<Insurance> insurance;
    public Optional<Insurance> getInsurance() { return insurance; }
}
public class Insurance {
    private String name;                   // ★ 注意：name 是 String，不是 Optional<String>
    public String getName() { return name; }
}
```

**两种状态**：

| 状态 | 建模 |
|---|---|
| **变量存在** | **`Optional` 类只是对类简单封装** |
| **变量不存在** | **缺失的值会被建模成一个"空"的 `Optional` 对象，由方法 `Optional.empty()` 返回** |

- **`Optional.empty()` 方法是一个静态工厂方法，它返回 `Optional` 类的特定单一实例**（即单例，可以复用）。

**`null` 引用 vs `Optional.empty()` 的本质区别**：

> [!note] 原文论断（必背）
> **从语义上，你可以把它们当作一回事儿，但是实际中它们之间的差别非常大：**
> - **如果你尝试解引用一个 `null`，一定会触发 `NullPointerException`**；
> - **不过使用 `Optional.empty()` 就完全没事儿，它是 `Optional` 类的一个有效对象，多种场景都能调用，非常有用。**

**使用 Optional 而非 null 的"非常重要而又实际"的语义区别**：

> [!note]
> **在声明变量时使用的是 `Optional<Car>` 类型，而不是 `Car` 类型——这句声明非常清楚地表明了这里发生变量缺失是允许的。**

**重构的意义：让"哪些允许缺失、哪些必须存在"显式化**

> [!note] 原文核心论证（非常好用）
> 看到 insurance 公司的名称被声明成 **`String` 类型，而不是 `Optional<String>`**，这非常清楚地表明**声明为 insurance 公司的类型必须提供公司名称**。
> 使用这种方式，**一旦解引用 insurance 公司名称时发生 `NullPointerException`，你就能非常确定地知道出错的原因**：
> - **不再需要为其添加 null 的检查，因为 null 的检查只会掩盖问题，并未真正地修复问题**；
> - **insurance 公司必须有个名字，所以如果你遇到一个公司没有名称，你需要调查你的数据出了什么问题，而不应该再添加一段代码，将这个问题隐藏。**
>
> **使用 `Optional`，能非常清晰地界定出变量值的缺失是结构上的问题，还是你算法上的缺陷，抑或是你数据中的问题。**

#### 10.3 应用 Optional 的几种模式

##### 10.3.1 创建 Optional 对象

| 方式 | 代码 | 说明 |
|---|---|---|
| **声明一个空的 Optional** | `Optional<Car> optCar = Optional.empty();` | 得到一个空 `Optional` |
| **依据一个非空值创建** | `Optional<Car> optCar = Optional.of(car);` | ★ **如果 `car` 是一个 `null`，这段代码会立即抛出一个 `NullPointerException`**——**而不是等到你试图访问 `car` 的属性值时才返回一个错误**（快速失败，便于定位） |
| **可接受 null 的 Optional** | `Optional<Car> optCar = Optional.ofNullable(car);` | **如果 `car` 是 `null`，那么得到的 `Optional` 对象就是个空对象** |

> [!tip] 选型口诀
> **确定非 null → `of()`；可能 null → `ofNullable()`；明确表示"没有" → `empty()`。**

##### 10.3.2 使用 map 从 Optional 对象中提取和转换值

**需求**：从 insurance 公司对象中提取公司的名称。传统写法要先判 null：

```java
String name = null;
if (insurance != null) {
    name = insurance.getName();
}
```

**用 `map`**：

```java
Optional<Insurance> optInsurance = Optional.ofNullable(insurance);
Optional<String> name = optInsurance.map(Insurance::getName);
```

> [!note] `map` 的工作方式（原文定义）
> `map` 操作**会将提供的函数应用于流的每个元素**。**你可以把 `Optional` 对象看成一种特殊的集合数据，它至多包含一个元素**：
> - **如果 `Optional` 包含一个值，那函数就将该值作为参数传给 `map`，对该值进行转换**；
> - **如果 `Optional` 为空，就什么也不做。**

##### 10.3.3 使用 flatMap 链接 Optional 对象

**失败尝试：链式 `map` 会嵌套**

```java
Optional<Person> optPerson = Optional.of(person);
Optional<String> name = optPerson
        .map(Person::getCar)             // getCar 返回 Optional<Car>
        .map(Car::getInsurance)          // ✗ 编译错误
        .map(Insurance::getName);
```

> [!warning] 为什么无法通过编译
> `optPerson` 是 `Optional<Person>` 类型的变量，调用 `map` 方法应该没有问题。
> **但 `getCar` 返回的是一个 `Optional<Car>` 类型的对象，这意味着 `map` 操作的结果是一个 `Optional<Optional<Car>>` 类型的对象。**
> **因此，它对 `getInsurance` 的调用是非法的**——因为**最外层的 optional 对象包含了另一个 optional 对象的值，而它当然不会支持 `getInsurance` 方法**。

**`flatMap` 解决该问题**：

> [!note] 原文类比（与 Stream 的 flatMap 对照）
> 使用流时，**`flatMap` 方法接受一个函数作为参数，这个函数的返回值是另一个流**。这个方法会应用到流中的每一个元素，最终形成一个新的流的流。**但是 `flatMap` 会用流的内容替换每个新生成的流。换句话说，由方法生成的各个流会被合并或者扁平化为一个单一的流。**
> **这里你希望的结果其实也是类似的，但是你想要的是将两层的 optional 合并为一个。**
> （语料此处把 `flatMap` 拼写为 `flagMap`，为原文笔误，显式标注。）

**正确写法（重构后的完整代码）**：

```java
public String getCarInsuranceName(Optional<Person> person) {
    return person.flatMap(Person::getCar)               // Optional<Car>
                 .flatMap(Car::getInsurance)            // Optional<Insurance>
                 .map(Insurance::getName)               // Optional<String>
                 .orElse("Unknown");                    // String（缺失时用默认值）
}
```

> [!note] 设计价值（原文强调）
> **它通过类型系统让你的域模型中隐藏的知识显式地体现在你的代码中**——**声明方法接受一个 `Optional` 参数，或者将结果作为 `Optional` 类型返回，方法的使用者就很清楚地知道它可以接受空值，或者它可能返回一个空值。**

> [!warning] Optional 不要用作类的字段（重要！）
> **由于 `Optional` 类设计时就没特别考虑将其作为类的字段使用，所以它也并未实现 `Serializable` 接口。**
> **如果你一定要实现序列化的域模型，作为替代方案，建议提供一个能访问声明为 `Optional`、变量值可能缺失的接口**——即字段仍是 `Car`，但 getter 返回 `Optional<Car>`：

```java
public class Person {
    private Car car;                                   // 字段保持普通类型（可序列化）
    public Optional<Car> getCar() {                    // getter 返回 Optional
        return Optional.ofNullable(car);
    }
}
```

##### 10.3.4 默认行为及解引用 Optional 对象

**`orElse` 方法**可以读取这个变量的值，**使用它你还可以定义一个默认值**——**遭遇空的 Optional 变量时，默认值会作为该方法的调用返回值**。

`Optional` 类提供了多种读取实例变量值的方法：

| 方法 | 行为 | 评价 |
|---|---|---|
| **`get()`** | **如果变量存在，直接返回封装的变量值；否则抛出一个 `NoSuchElementException`** | ★ **是最简单但又最不安全的方法**。**除非你非常确定 Optional 变量一定包含值，否则使用这个方法是个相当糟糕的主意**。**即便相对于嵌套式的 null 检查，它也并未体现出多大的改进** |
| **`orElse(T other)`** | **允许你在 Optional 对象不包含值时提供一个默认值** | 常用；但**默认值总是会被计算**（即使不需要） |
| **`orElseGet(Supplier<? extends T> other)`** | **`orElse` 方法的延迟调用版**——**`Supplier` 方法只有在 Optional 对象不含值时才执行调用** | ★ **如果创建默认值是件耗时费力的工作，你应该考虑采用这种方式（借此提升程序性能）**；或者**你需要非常确定某个方法仅在 Optional 为空时才进行调用** |
| **`orElseThrow(Supplier<? extends X> exceptionSupplier)`** | **和 `get` 非常类似，遭遇 Optional 对象为空时都会抛出一个异常，但是使用 `orElseThrow` 你可以定制希望抛出的异常类型** | 需要抛业务异常时使用 |
| **`ifPresent(Consumer<? super T>)`** | **让你能在变量值存在时执行一个作为参数传入的方法，否则就不进行任何操作** | 只做副作用（如打印），不返回值 |

```java
// orElse vs orElseGet 的关键差异
Optional<String> opt = Optional.of("value");
opt.orElse(computeExpensiveDefault());      // ✗ computeExpensiveDefault() 总会执行
opt.orElseGet(() -> computeExpensiveDefault());  // ✓ 只在 opt 为空时才执行
```

> [!warning] 反例（必须记住）
> **不要用 `isPresent()` + `get()` 的老套路**——那只是把 null 检查换了个写法，没有体现 Optional 的价值：
> ```java
> // ✗ 不地道
> if (opt.isPresent()) { doSomething(opt.get()); }
> // ✓ 地道
> opt.ifPresent(this::doSomething);
> ```

##### 10.3.5 两个 Optional 对象的组合

**需求**：方法接受一个 `Person` 和一个 `Car` 对象，以此查询满足该组合的最便宜的保险公司：

```java
public Insurance findCheapestInsurance(Person person, Car car) {
    // 不同的保险公司提供的查询服务；对比所有数据
    return cheapestCompany;
}
```

**目标**：该方法的 null-安全版本——**接受两个 Optional 对象作为参数，返回值是一个 `Optional<Insurance>` 对象；如果传入的任何一个参数值为空，它的返回值亦为空**。

**第一想法（`isPresent` + `get`，不地道）**：

```java
public Optional<Insurance> nullSafeFindCheapestInsurance(
        Optional<Person> person, Optional<Car> car) {
    if (person.isPresent() && car.isPresent()) {
        return Optional.of(findCheapestInsurance(person.get(), car.get()));
    } else {
        return Optional.empty();
    }
}
```

> [!warning] 原文批评
> **该方法的具体实现和你之前曾经实现的 null 检查太相似了**——方法接受一个 `Person` 和一个 `Car` 对象作为参数，而二者都有可能为 null。
> 利用 `Optional` 类提供的特性，**有没有更好或更地道的方式来实现这个方法呢？**

**地道写法：一行搞定，无需任何条件判断**

```java
public Optional<Insurance> nullSafeFindCheapestInsurance(
        Optional<Person> person, Optional<Car> car) {
    return person.flatMap(p -> car.map(c -> findCheapestInsurance(p, c)));
}
```

> [!note] 巧妙之处（用三元操作符的思路理解）
> 这相当于：`person 存在 ? (car 存在 ? Optional.of(结果) : empty) : empty`。
> - 外层用 **`flatMap`**：因为内层 `car.map(...)` 返回的是 `Optional<Insurance>`，`flatMap` 负责**把两层拍平**；
> - 内层用 **`map`**：因为 `findCheapestInsurance(p, c)` 返回的是 `Insurance`（普通值），`map` 会自动包装成 `Optional`。
>
> **记忆法：内层函数返回 Optional → 外层必须用 flatMap；内层返回普通值 → 用 map。**

##### 10.3.6 使用 filter 剔除特定的值

**需求**：检查保险公司的名称是否为 `"CambridgeInsurance"`。

```java
// 传统写法：先判 null 再取属性
if (insurance != null && "CambridgeInsurance".equals(insurance.getName())) {
    System.out.println("ok");
}
```

**用 `filter` 重构**：

```java
Optional<Insurance> optInsurance = ...;
optInsurance.filter(insurance -> "CambridgeInsurance".equals(insurance.getName()))
            .ifPresent(x -> System.out.println("ok"));
```

> [!note] `filter` 的语义（原文定义）
> **`filter` 方法接受一个谓词作为参数。**
> - **如果 `Optional` 对象的值存在，并且它符合谓词的条件，`filter` 方法就返回其值**；
> - **否则它就返回一个空的 `Optional` 对象。**

```java
// 综合示例：找年龄 >= 18 的人的车险公司名，找不到就抛自定义异常
public String getCarInsuranceName(Optional<Person> person) {
    return person.filter(p -> p.getAge() >= 18)
                 .flatMap(Person::getCar)
                 .flatMap(Car::getInsurance)
                 .map(Insurance::getName)
                 .orElseThrow(() -> new IllegalArgumentException("No insurance"));
}
```

#### 10.4 使用 Optional 的实战示例

##### 10.4.1 用 Optional 封装可能为 null 的值

**场景**：`Map<String, Object>` 用 key 取值时，**如果 map 中没有与 key 关联的值，该次调用就会返回一个 `null`**：

```java
Object value = map.get("key");      // 可能是 null
```

使用 `Optional` 封装 map 的返回值，可以对这段代码进行优化。要达到这个目的有两种方式：

| 方式 | 评价 |
|---|---|
| **笨拙的 `if-then-else` 判断语句** | **毫无疑问这种方式会增加代码的复杂度** |
| **`Optional.ofNullable`**（推荐） | 一行搞定 |

```java
Optional<Object> value = Optional.ofNullable(map.get("key"));
```

> [!tip] 通用模式
> **凡是"现存 API 可能返回 null"的地方，都可以用 `Optional.ofNullable(...)` 包一层，立刻获得 Optional 的全部能力。**

##### 10.4.2 异常与 Optional 的对比

**背景**：由于某种原因函数无法返回某个值时，除了返回 `null`，**Java API 比较常见的替代做法是抛出一个异常**。例如 **`Integer.parseInt(String)`**——**发生 String 无法转换为 int 时，代码发出一个遭遇非法参数的信号**。
**唯一的不同是，这次你需要使用 `try/catch` 语句，而不是使用 if 条件判断来控制一个变量的值是否非空。**

**替代方案**：**你也可以用空的 `Optional` 对象，对遭遇无法转换的 `String` 时返回的非法值进行建模**——这时你期望 `parseInt` 的返回值是一个 optional：

```java
// 把可能抛异常的方法包装成返回 Optional 的工具方法
public class OptionalUtility {
    public static Optional<Integer> stringToInt(String s) {
        try {
            return Optional.of(Integer.parseInt(s));
        } catch (NumberFormatException e) {
            return Optional.empty();          // 用"空"表示转换失败
        }
    }
}

// 以后就能直接调用
Optional<Integer> result = OptionalUtility.stringToInt("123");
```

> [!note] 收益
> **你可以将多个类似的方法封装到一个工具类中**（称之为 `OptionalUtility`），**以后就能直接调用 `OptionalUtility.stringToInt` 方法，将 `String` 转换为一个 `Optional<Integer>` 对象**——调用方无需写 try/catch。

**基础类型 Optional 的取舍（重要建议）**：

> [!warning] 不推荐使用基础类型的 Optional
> `Optional` 也提供了类似的基础类型——**`OptionalInt`、`OptionalLong` 以及 `OptionalDouble`**。
> **不推荐大家使用基础类型的 Optional，原因有二：**
> 1. **基础类型的 Optional 不支持 `map`、`flatMap` 以及 `filter` 方法**（功能大幅缩水，无法链式组合）；
> 2. **使用基础类型 Stream 的场景**（尤其是 Stream 包含大量元素时）**出于性能考量是不错的选择**，**但对 `Optional` 对象而言这个理由就不成立了——因为 `Optional` 对象最多只包含一个值**（没有装箱开销的规模化问题）。

##### 10.4.3 把所有内容整合起来

> [!warning] 语料缺失说明
> 语料中 **10.4.3 只有标题、没有正文内容**（原书此处为用 `Optional` 重构"读取 properties 文件里的 int 值"的综合实战示例）。此处如实标注缺失，不编造。

**整合后的完整实战范式（按本章方法归纳）**：

```java
// 场景：从 Properties 中读取一个整数配置项，读不到就用默认值
public static int readDuration(Properties props, String name) {
    return Optional.ofNullable(props.getProperty(name))   // Optional<String>：可能为 null
                   .flatMap(OptionalUtility::stringToInt) // Optional<Integer>：转换可能失败
                   .filter(i -> i > 0)                    // 必须为正数，否则视为无效
                   .orElse(0);                            // 任何一步失败 → 默认值 0
}
```

> [!note] 这条流水线的价值
> `ofNullable` 处理"不存在" → `flatMap` 处理"转换失败" → `filter` 处理"值不合法" → `orElse` 兜底。
> **四种失败原因在一行里被统一处理，且没有任何 null 检查和 try/catch。**

### 第 11 章 CompletableFuture：组合式异步编程

> [!abstract] 第 11 章主线
> 分支/合并框架与并行流是**并行**（把一件事拆开同时做）；本章的 `Future` / **CompletableFuture** 是**并发**（在同一个 CPU 上让多个松耦合任务交替执行、最大化吞吐量）。
> 主线：**`Future` 的五个局限 → `CompletableFuture` 手工完成 + `supplyAsync` → 异步查询的性能权衡 → 流水线组合（`thenApply`/`thenCompose`/`thenCombine`）→ 响应完成事件（`thenAccept`）**。

> [!note] 本章定调（原文开篇）
> 分支/合并框架以及并行流**将一个操作切分为多个子操作，在多个不同的核、CPU 甚至是机器上并行地执行这些子操作**。
> **如果你的意图是实现并发，而非并行**，或者**你的主要目标是在同一个 CPU 上执行几个松耦合的任务，充分利用 CPU 的核，让其足够忙碌，从而最大化程序的吞吐量**——那么 **`Future` 接口，尤其是它的新版实现 `CompletableFuture`，是处理这种情况的利器**。

#### 11.1 Future 接口

**它建模了一种异步计算，返回一个执行运算结果的引用，当运算结束后，这个引用被返回给调用方。**
在 `Future` 中触发那些潜在耗时的操作，**把调用线程解放出来**，让它能继续执行其他有价值的工作，**不再需要呆呆等待耗时的操作完成**。

**基本用法**：通常你只需要**将耗时的操作封装在一个 `Callable` 对象中，再将它提交给 `ExecutorService`**。

```java
ExecutorService executor = Executors.newCachedThreadPool();
Future<Double> futurePrice = executor.submit(new Callable<Double>() {
    public Double call() { return calculatePrice(product); }
});
// 主线程继续干别的事……
double price = futurePrice.get();      // 阻塞直到结果可用
```

> [!warning] 超时问题（原文明确建议）
> **如果该长时间运行的操作永远不返回了会怎样？**
> 为了处理这种可能性，**虽然 `Future` 提供了一个无需任何参数的 `get` 方法，我们还是推荐大家使用重载版本的 `get` 方法，它接受一个超时的参数**——通过它，**你可以定义你的线程等待 `Future` 结果的最长时间**。

```java
double price = futurePrice.get(1, TimeUnit.SECONDS);   // 推荐：带超时
```

##### 11.1.1 Future 接口的局限性

**下面这些场景不好用 `Future` 实现（五条，必背）**：

| # | 局限 | 说明 |
|---|---|---|
| ① | **将两个异步计算合并为一个** | **这两个异步计算之间相互独立，同时第二个又依赖于第一个的结果** |
| ② | **等待 Future 集合中的所有任务都完成** | 没有直接的 `allOf` 能力 |
| ③ | **仅等待 Future 集合中最快结束的任务完成** | **有可能因为它们试图通过不同的方式计算同一个值**——没有 `anyOf` 能力 |
| ④ | **通过编程方式完成一个 Future 任务的执行** | **即"以手工设定异步操作结果的方式"完成** |
| ⑤ | **应对 Future 的完成事件** | **即当 Future 的完成事件发生时会收到通知，并能使用 Future 计算的结果进行下一步的操作，不只是简单地阻塞等待操作的结果** |

> [!note] 解决方案（原文类比，非常关键）
> **可使用 `CompletableFuture` 类。**
> **`CompletableFuture` 和 `Future` 的关系就跟 `Stream` 和 `Collection` 的关系一样**——即新版是老版的"计算视角"升级：一个描述结果，一个描述计算。

##### 11.1.2 使用 CompletableFuture 构建异步应用

**本章贯穿的示例场景**：**查询多个在线商店，依据给定的产品或服务找出最低的价格**（"最佳价格查询"应用）。

#### 11.2 实现异步 API

```java
public class Shop {
    public double getPrice(String product) {
        // 待实现
    }
}
```

- 该方法的内部实现**会查询商店的数据库，但也有可能执行一些其他耗时的任务**。

##### 11.2.1 将同步方法转换为异步方法

**需要将 `getPrice` 转换为 `getPriceAsync` 方法，并修改它的返回值**：

```java
public Future<Double> getPriceAsync(String product) {
    CompletableFuture<Double> futurePrice = new CompletableFuture<>();   // ① 创建
    new Thread(() -> {                                                   // ② 另起线程算
        try {
            double price = calculatePrice(product);
            futurePrice.complete(price);          // ③ 计算完成 → 手工设置结果
        } catch (Exception ex) {
            futurePrice.completeExceptionally(ex);  // 异常也要传递出去（见 11.2.2）
        }
    }).start();
    return futurePrice;                          // ④ 不等计算结束，直接返回 Future
}
```

**流程说明（原文）**：
1. 你创建了一个**代表异步计算的 `CompletableFuture` 对象实例**，它**在计算完成时会包含计算的结果**。
2. 接着，你**调用 fork 创建了另一个线程去执行实际的价格计算工作**。
3. **不等该耗时计算任务结束，直接返回一个 `Future` 实例**。
4. **当请求的产品价格最终计算得出时，你可以使用它的 `complete` 方法，结束 `CompletableFuture` 对象的运行，并设置变量的值**。

**调用方**：

```java
Future<Double> futurePrice = shop.getPriceAsync("my favorite product");
// … 这段时间主线程可以做别的事
try {
    double price = futurePrice.get();
    System.out.printf("Price is %.2f%n", price);
} catch (Exception e) {
    throw new RuntimeException(e);
}
```

##### 11.2.2 错误处理

**问题**：**如果价格计算过程中产生了错误会怎样呢？**

> [!warning] 错误处理的严重后果（原文描述）
> **非常不幸，这种情况下你会得到一个相当糟糕的结果：**
> 1. **用于提示错误的异常会被限制在试图计算商品价格的当前线程的范围内，最终会杀死该线程**；
> 2. **而这会导致等待 `get` 方法返回结果的客户端永久地被阻塞。**
>
> 于是：
> - **客户端可以使用重载版本的 `get` 方法（带超时参数）来避免发生这样的情况。这是一种值得推荐的做法**；
> - **但也因为如此，你不会有机会发现计算商品价格的线程内到底发生了什么问题才引发了这样的失效。**

**正确做法**：为了让客户端能了解商店无法提供请求商品价格的原因，**你需要使用 `CompletableFuture` 的 `completeExceptionally` 方法，将导致 `CompletableFuture` 内发生问题的异常抛出**。

```java
// 抛出后，客户端会得到一个 ExecutionException（原文给出的真实栈信息）
// java.util.concurrent.ExecutionException: java.lang.RuntimeException: product not available
//     at java.util.concurrent.CompletableFuture.get(CompletableFuture.java:2237)
//     at lambdasinaction.chap11.AsyncShopClient.main(AsyncShopClient.java:14)
//     ... 5 more
// Caused by: java.lang.RuntimeException: product not available
//     at lambdasinaction.chap11.AsyncShop.calculatePrice(AsyncShop.java:36)
//     at lambdasinaction.chap11.AsyncShop.lambda$getPrice$0(AsyncShop.java:23)
//     at lambdasinaction.chap11.AsyncShop$$Lambda$1/24071475.run(Unknown Source)
//     at java.lang.Thread.run(Thread.java:744)
```

> [!note] 关键价值
> 有了 `completeExceptionally`，**客户端就能拿到一个带有完整 `cause` 链的 `ExecutionException`**，从而知道"为什么拿不到价格"，而不是被永久阻塞或只拿到一个超时。

**更简洁的写法：工厂方法 `supplyAsync`**

采用 `supplyAsync` 方法后，**你可以用一行语句重写上面的 `getPriceAsync`**：

```java
public Future<Double> getPriceAsync(String product) {
    return CompletableFuture.supplyAsync(() -> calculatePrice(product));
}
```

> [!note] `supplyAsync` 要点
> - **`supplyAsync` 方法接受一个生产者（`Supplier`）作为参数，返回一个 `CompletableFuture` 对象**，该对象**完成异步执行后会读取调用生产者方法的返回值**。
> - **生产者方法会交由 `ForkJoinPool` 池中的某个执行线程（`Executor`）运行**（默认通用池）。
> - **但你也可以使用 `supplyAsync` 方法的重载版本，传递第二个参数指定不同的执行线程执行生产者方法**（自定义 `Executor`）——这是 11.3.3 的关键。

#### 11.3 让你的代码免受阻塞之苦

**顺序版本**（同步查询所有商店）：

```java
public List<String> findPrices(String product) {
    return shops.stream()
                .map(shop -> String.format("%s price is %.2f",
                                           shop.getName(), shop.getPrice(product)))
                .collect(toList());
}
```

##### 11.3.1 使用并行流对请求进行并行操作

```java
public List<String> findPrices(String product) {
    return shops.parallelStream()                     // ← 只改这一处
                .map(shop -> String.format("%s price is %.2f",
                                           shop.getName(), shop.getPrice(product)))
                .collect(toList());
}
```

> [!note] 原文给出的实测结论
> **完成所有操作的总耗时只有 1 秒多一点儿**（4 个商店的示例）。

##### 11.3.2 使用 CompletableFuture 发起异步请求

```java
public List<String> findPrices(String product) {
    // ① 第一个 map：为每个商店创建 CompletableFuture（立即发起异步请求）
    List<CompletableFuture<String>> priceFutures =
        shops.stream()
             .map(shop -> CompletableFuture.supplyAsync(
                     () -> String.format("%s price is %.2f",
                                         shop.getName(), shop.getPrice(product))))
             .collect(toList());

    // ② 第二个 map：等待所有 future 完成，把值抽取出来
    return priceFutures.stream()
                       .map(CompletableFuture::join)     // join 不抛受检异常
                       .collect(toList());
}
```

**要点**：

- 你会得到一个 **`List<CompletableFuture<String>>`**，列表中的每个 `CompletableFuture` 对象**在计算完成后都包含商店的 `String` 类型的名称**。
- **需要等待所有的 future 执行完毕，将其包含的值抽取出来，填充到列表中才能返回。**
- 为实现这个效果，你可以**向最初的 `List<CompletableFuture<String>>` 施加第二个 map 操作，对 List 中的所有 future 对象执行 `join` 操作**，一个接一个地等待它们运行结束。

> [!note] **`join` vs `get`（高频考点）**
> **`CompletableFuture` 类中的 `join` 方法和 `Future` 接口中的 `get` 有相同的含义**，并且也声明在 `Future` 接口中，**它们唯一的不同是 `join` 不会抛出任何检测到的（受检）异常**。
> **使用它你不再需要使用 try/catch 语句块**（在 Stream 的 Lambda 里尤其重要——Lambda 不允许抛受检异常）。

> [!warning] **为什么必须用两条流水线，而不能合并成一条？（本章最重要的陷阱）**
> 这里**使用了两个不同的 `Stream` 流水线，而不是在同一个处理流的流水线上一个接一个地放置两个 map 操作——这其实是有缘由的**：
> **考虑流操作之间的延迟特性**，如果你**在单一流水线中处理流，发向不同商家的请求只能以同步、顺序执行的方式才会成功**。
> 因为**每个创建 `CompletableFuture` 对象的动作只能在前一个操作结束之后才能执行**——即"创建 → join → 再创建下一个"。
>
> **图的对比结论**：
> - **上半部分（单一流水线）**：执行流程是**顺序的**。事实上，**新的 `CompletableFuture` 对象只有在前一个操作完全结束之后才能创建**。
> - **下半部分（两条流水线）**：**先将 `CompletableFuture` 对象聚集到一个列表中，让对象们可以在等待其他对象完成操作之前就能启动**。
>
> **记忆：先 collect 成 List 让所有异步任务"点火"，再 join 收结果。**

> [!info] 建议复习原书图表：图 11-4 —— 单一流水线 vs 两条流水线
> 核心结论：**顺序流水线会把异步退化成同步**；必须先收集 future 再统一 join，才能真正并发。

> [!note] 性能结论
> **该版本用时比并行的慢，但比顺序的快**（原文实测结论）——原因见 11.3.3。

##### 11.3.3 寻找更好的方案

**并行流版本为什么在商店变多时退化？**

> [!warning] 原文实测现象
> 并行流版本在 4 个商店时工作得非常好——**那是因为它能并行地执行四个任务，所以它几乎能为每个商家分配一个线程**。
> **但是，如果你想要增加第五个商家**，"最佳价格查询"应用的并行流版本**这次比之前也多消耗了差不多 1 秒钟的时间**——
> **因为可以并行运行（通用线程池中处于可用状态的）的四个线程现在都处于繁忙状态**，都在对前 4 个商店进行查询，**第五个查询只能等到前面某一个操作完成释放出空闲线程才能继续**。

**`CompletableFuture` 版本为什么也不太令人满意？**

- **究其原因都一样：它们内部采用的是同样的通用线程池，默认都使用固定数目的线程，具体线程数取决于 `Runtime.getRuntime().availableProcessors()` 的返回值。**

> [!note] `CompletableFuture` 的决定性优势（本章结论）
> **`CompletableFuture` 具有一定的优势，因为它允许你对执行器（`Executor`）进行配置，尤其是线程池的大小**，让它以更适合应用需求的方式进行配置，满足程序的要求——**而这是并行流 API 无法提供的**。

```java
// 自定义线程池，把 I/O 密集型任务的并发度从 N_CPU 提高到与商店数量匹配
Executor executor = Executors.newFixedThreadPool(
        Math.min(shops.size(), 100),                 // 上限保护
        new ThreadFactory() {                        // 用守护线程，不阻止 JVM 退出
            public Thread newThread(Runnable r) {
                Thread t = new Thread(r);
                t.setDaemon(true);
                return t;
            }
        });

CompletableFuture.supplyAsync(() -> shop.getPrice(product), executor);  // 传入自定义 Executor
```

> [!tip] 线程池大小的经验公式（本章实践结论）
> 对于 **I/O 密集型**（如远程查询）：线程数 ≈ **任务数**（远大于 CPU 核数），但要有上限；
> 对于 **CPU 密集型**：线程数 ≈ **CPU 核数**。
> 并行流的通用池无法调整大小，正是它在 I/O 场景下笨拙的根源。

#### 11.4 对多个异步任务进行流水线操作

**场景延续**：拿到商店返回的价格字符串后，还需要**解析成 `Quote` 对象 → 再计算折扣 → 得到最终报价**。

**① 同步转换用 `thenApply`**

- 第一个转换的结果是一个 **`Stream<CompletableFuture<String>>`**，一旦运行结束，**每个 `CompletableFuture` 对象中都会包含对应 shop 返回的字符串**。
- 现在你需要进行第二次转换，**将字符串转变为订单**。
- **由于一般情况下解析操作不涉及任何远程服务，也不会进行任何 I/O 操作，它几乎可以在第一时间进行，所以能够采用同步操作，不会带来太多的延迟。**
- 由于这个原因，你可以**对第一步中生成的 `CompletableFuture` 对象调用它的 `thenApply`，将一个由字符串转换 `Quote` 的方法作为参数传递给它**：

```java
CompletableFuture<Quote> quoteFuture =
    priceFuture.thenApply(text -> parse(text));      // 同步转换：沿用同一线程
```

**② 有依赖的异步流水线用 `thenCompose`**

- **`thenCompose` 方法允许你对两个异步操作进行流水线**：**第一个操作完成时，将其结果作为参数传递给第二个操作**。
- 换句话说：**你可以创建两个 `CompletableFuture` 对象，对第一个 `CompletableFuture` 对象调用 `thenCompose`，并向其传递一个函数**；**当第一个 `CompletableFuture` 执行完毕后，它的结果将作为该函数的参数**，**这个函数的返回值是以第一个 `CompletableFuture` 的返回做输入计算出的第二个 `CompletableFuture` 对象**。
- **使用这种方式，即使 Future 在向不同的商店收集报价，主线程还是能继续执行其他重要的操作**（比如响应 UI 事件）。

```java
CompletableFuture<Double> finalPrice =
    shopFuture.thenCompose(shop -> getPriceFuture(shop, product));
//          ↑ 函数返回 CompletableFuture<Double>，被"拍平"，不会嵌套成
//            CompletableFuture<CompletableFuture<Double>>
```

> [!note] **`Async` 后缀版本的含义（重要规则）**
> **`thenCompose` 方法也提供了一个以 `Async` 后缀结尾的版本 `thenComposeAsync`。**
> - **名称中不带 `Async` 的方法和它的前一个任务一样，在同一个线程中运行**；
> - **名称以 `Async` 结尾的方法会将后续的任务提交到一个线程池，所以每个任务是由不同的线程处理的**。
>
> **就这个例子而言，第二个 `CompletableFuture` 对象的结果取决于第一个 `CompletableFuture`，所以无论你使用哪个版本，对于最终的结果或者大致的时间而言都没有多少差别。**

##### 11.4.4 将两个 CompletableFuture 对象整合起来，无论它们是否存在依赖

**两种情形对照**：

| 情形 | 方法 | 说明 |
|---|---|---|
| **有依赖**：对一个 `CompletableFuture` 调用 `thenCompose`，**第二个 `CompletableFuture` 需要使用第一个的执行结果作为输入** | **`thenCompose`** | 串行：先 1 后 2 |
| **无依赖**：**需要将两个完全不相干的 `CompletableFuture` 对象的结果整合起来，而且你也不希望等到第一个任务完全结束才开始第二项任务** | **`thenCombine`** | 并行：1 和 2 同时跑，都完成后合并 |

- 无依赖的情况**应该使用 `thenCombine` 方法**，它**接收名为 `BiFunction` 的第二参数，这个参数定义了当两个 `CompletableFuture` 对象完成计算后，结果如何合并**。
- **同 `thenCompose` 方法一样，`thenCombine` 方法也提供一个 `Async` 的版本**。
- **这里，如果使用 `thenCombineAsync` 会导致 `BiFunction` 中定义的合并操作被提交到线程池中，由另一个任务以异步的方式执行。**

```java
// 两个独立任务并行执行，都完成后合并结果
CompletableFuture<Double> futurePriceInUSD =
    CompletableFuture.supplyAsync(() -> shop.getPrice(product))       // 任务 1：查价格
        .thenCombine(
            CompletableFuture.supplyAsync(() -> exchangeService.getRate(Money.EUR, Money.USD)),  // 任务 2：查汇率
            (price, rate) -> price * rate);                            // BiFunction：合并
```

> [!warning] 语料缺失说明
> 语料在 11.4 节中**只出现了 "11.4.4" 这一编号，缺少 11.4.1 / 11.4.2 / 11.4.3 的小节标题与内容**（原书对应：`thenApply` 同步转换、`thenCompose` 异步流水线、`thenCompose` 与 `thenCombine` 的对比等）。本笔记按其描述内容补齐了 `thenApply` / `thenCompose` 的说明并予以标注。

##### 11.4.5 CompletableFuture 组合运算全景（方法归纳）

| 方法 | 参数 | 返回 | 语义 |
|---|---|---|---|
| `supplyAsync(Supplier<T>)` / `supplyAsync(Supplier<T>, Executor)` | `Supplier<T>` | `CompletableFuture<T>` | 异步执行并产生结果 |
| `runAsync(Runnable)` | `Runnable` | `CompletableFuture<Void>` | 异步执行无返回值任务 |
| **`thenApply(Function<T,R>)`** | 同步转换函数 | `CompletableFuture<R>` | 拿上一步结果做**同步**转换 |
| **`thenCompose(Function<T,CompletableFuture<R>>)`** | 返回 future 的函数 | `CompletableFuture<R>` | **有依赖**的两个异步操作串成流水线（拍平） |
| **`thenCombine(CompletableFuture<U>, BiFunction<T,U,R>)`** | 另一个 future + 合并函数 | `CompletableFuture<R>` | **无依赖**的两个异步操作并行，都完成后合并 |
| **`thenAccept(Consumer<T>)`** | 消费函数 | **`CompletableFuture<Void>`** | 只消费结果，不产生新值 |
| `thenRun(Runnable)` | `Runnable` | `CompletableFuture<Void>` | 完成后执行一个动作，不关心结果 |
| **`allOf(CompletableFuture<?>...)`** | future 数组 | `CompletableFuture<Void>` | **等待所有任务完成**（对应局限 ②） |
| **`anyOf(CompletableFuture<?>...)`** | future 数组 | `CompletableFuture<Object>` | **只等最快完成的那个**（对应局限 ③） |
| `join()` | — | `T` | 与 `get` 同义，**不抛受检异常** |
| `complete(T)` / `completeExceptionally(Throwable)` | 值 / 异常 | `boolean` | **手工完成** future（对应局限 ④） |

> [!note] 对应回顾
> `allOf` / `anyOf` / `complete()` 正好分别解决了 11.1.1 中 `Future` 的局限 ②③④；`thenAccept` 与各类回调则解决了局限 ⑤。

#### 11.5 响应 CompletableFuture 的 completion 事件

```java
findPricesStream("myPhone").map(f -> f.thenAccept(System.out::println));
```

> [!note] `thenAccept`（原文定义）
> **Java 8 的 `CompletableFuture` 通过 `thenAccept` 方法提供了这一功能，它接收 `CompletableFuture` 执行完毕后的返回值做参数。**
> **方法也提供了一个异步版本，名为 `thenAcceptAsync`。**
> **异步版本的方法会对处理结果的消费者进行调度，从线程池中选择一个新的线程继续执行，不再由同一个线程完成 `CompletableFuture` 的所有任务。**

> [!warning] 返回类型的连锁效应（易错点）
> **由于 `thenAccept` 方法已经定义了如何处理 `CompletableFuture` 返回的结果，一旦 `CompletableFuture` 计算得到结果，它就返回一个 `CompletableFuture<Void>`。**
> 所以，**`map` 操作返回的是一个 `Stream<CompletableFuture<Void>>`**。
> **对这个 `CompletableFuture<Void>` 对象，你能做的事非常有限，只能等待其运行结束**（例如再 `join()` 一下或 `allOf(...).join()`）。

```java
// 正确姿势：map 触发回调后，还要等所有回调跑完
CompletableFuture[] futures = findPricesStream("myPhone")
        .map(f -> f.thenAccept(System.out::println))
        .toArray(CompletableFuture[]::new);
CompletableFuture.allOf(futures).join();      // 等待全部完成
```

> [!warning] 语料缺失说明
> 语料中 11.5 节在第三条之后中断，**后续内容缺失**（原书后续为"付诸实践：封装一个异步的 BestPriceFinder"、以及异常处理 `exceptionally` / `handle` / `whenComplete` 的更多讨论）。此处如实标注。

#### 11.6 异常处理补充（API 归纳）

> [!note] 说明
> 以下三个异常处理方法是 **CompletableFuture** 的标准 API，语料未展开描述，此处按 API 语义归纳补全并标注。

| 方法 | 触发时机 | 能否拿到异常 | 能否改变结果 | 类比 |
|---|---|---|---|---|
| **`exceptionally(Function<Throwable, T>)`** | **仅在上游异常时**调用 | ✅ 是 | ✅ 可以**返回一个恢复值** | 类似 `catch` 后给默认值 |
| **`handle(BiFunction<T, Throwable, R>)`** | **无论正常还是异常都会调用** | ✅ 是 | ✅ 可以返回新结果 | 类似 `finally` + `catch` 合一 |
| **`whenComplete(BiConsumer<T, Throwable>)`** | **无论正常还是异常都会调用** | ✅ 是 | ❌ **不能改变结果**（原样传递） | 类似 `try-with-resources` 的回调 / 记日志 |

```java
// ① exceptionally：出错时给一个兜底值（恢复语义）
CompletableFuture<Double> safe =
    priceFuture.exceptionally(ex -> Double.MAX_VALUE);   // 出错就用"无穷大"表示查不到

// ② handle：一次处理成功与失败两种路径
CompletableFuture<String> handled =
    priceFuture.handle((price, ex) ->
        ex != null ? "N/A" : String.format("%.2f", price));

// ③ whenComplete：只做副作用（日志/监控），结果原样往下传
CompletableFuture<Double> logged =
    priceFuture.whenComplete((price, ex) -> {
        if (ex != null) log.error("查询失败", ex);
        else            log.info("价格 {}", price);
    });
// 注意：whenComplete 不会"吞掉"异常 —— 若不接 exceptionally/handle，
//      异常仍会在下游 join()/get() 时抛出
```

> [!warning] 异常传播规则
> 1. 异步任务里抛出的异常**不会打印到主线程**，而是**被封装进 `CompletionException`**，在 `join()` / `get()` 时抛出；
> 2. `join()` 抛的是**非受检**的 `CompletionException`；`get()` 抛的是**受检**的 `ExecutionException`；
> 3. **`exceptionally` / `handle` 之后的流水线视为"已恢复"**，下游不再看到异常；`whenComplete` 则**不影响**异常传播。

### 第 12 章 新的日期和时间 API

> [!abstract] 第 12 章主线
> `java.time` 用**不可变、线程安全、语义清晰**的值类型全面取代 `java.util.Date` / `Calendar`。
> 三条主线：**① 表示时间点（`LocalDate` / `LocalTime` / `LocalDateTime` / `Instant`）→ ② 表示时间段（`Duration` / `Period`）→ ③ 操纵、格式化与时区（`TemporalAdjuster` / `DateTimeFormatter` / `ZoneId`）**。
> 贯穿全章的设计决定：**所有日期时间对象都是不可修改的**。

#### 12.1 LocalDate、LocalTime、Instant、Duration 以及 Period

全部位于 **`java.time` 包**。

##### 12.1.1 使用 LocalDate 和 LocalTime

**`LocalDate`**：

- **该类的实例是一个不可变对象**；
- **它只提供了简单的日期，并不含当天的时间信息**；
- **它也不附带任何与时区相关的信息**。

```java
// 通过静态工厂方法 of 创建
LocalDate date = LocalDate.of(2014, 3, 18);
int year  = date.getYear();           // 2014
Month month = date.getMonth();        // MARCH（枚举，比 int 更安全）
int day   = date.getDayOfMonth();     // 18
DayOfWeek dow = date.getDayOfWeek();  // TUESDAY
int len   = date.lengthOfMonth();     // 31（当月天数）
boolean leap = date.isLeapYear();     // false
```

**用 `TemporalField` 读取同样的信息**：

- 还可以**通过传递一个 `TemporalField` 参数给 `get` 方法拿到同样的信息**。
- **`TemporalField` 是一个接口，它定义了如何访问 temporal 对象某个字段的值**；**`ChronoField` 枚举实现了这一接口**，所以你可以**很方便地使用 `get` 方法得到枚举元素的值**。

```java
int year  = date.get(ChronoField.YEAR);
int month = date.get(ChronoField.MONTH_OF_YEAR);
int day   = date.get(ChronoField.DAY_OF_MONTH);
```

**`LocalTime`**：一天中的时间（如 `13:45:20`）用 `LocalTime` 表示。

- **你可以使用 `of` 重载的两个工厂方法创建 `LocalTime` 的实例**：**第一个重载函数接收小时和分钟**，**第二个重载函数同时还接收秒**。
- **同 `LocalDate` 一样，`LocalTime` 类也提供了一些 getter 方法访问这些变量的值**。

```java
LocalTime time = LocalTime.of(13, 45, 20);   // 13:45:20
int hour = time.getHour();                   // 13
int minute = time.getMinute();               // 45
int second = time.getSecond();               // 20
```

**用 `parse` 从字符串创建**：

```java
LocalDate date = LocalDate.parse("2014-03-18");
LocalTime time = LocalTime.parse("13:45:20");
```

- **`LocalDate` 和 `LocalTime` 都可以通过解析代表它们的字符串创建**，使用静态方法 `parse`。
- **你可以向 `parse` 方法传递一个 `DateTimeFormatter`**——**该类的实例定义了如何格式化一个日期或者时间对象**，**它是替换老版 `java.util.DateFormat` 的推荐替代品**。

> [!warning] 解析失败的行为
> **一旦传递的字符串参数无法被解析为合法的 `LocalDate` 或 `LocalTime` 对象，这两个 `parse` 方法都会抛出一个继承自 `RuntimeException` 的 `DateTimeParseException` 异常。**

##### 12.1.2 合并日期和时间

**复合类名叫 `LocalDateTime`**——**是 `LocalDate` 和 `LocalTime` 的合体**。**它同时表示了日期和时间，但不带有时区信息**。

```java
// ① 直接创建
LocalDateTime dt1 = LocalDateTime.of(2014, Month.MARCH, 18, 13, 45, 20);
// ② 合并日期和时间对象
LocalDateTime dt2 = LocalDateTime.of(date, time);
// ③ 通过各自的 atTime / atDate 方法
LocalDateTime dt3 = date.atTime(13, 45, 20);
LocalDateTime dt4 = date.atTime(time);
LocalDateTime dt5 = time.atDate(date);

// 反向提取：toLocalDate / toLocalTime
LocalDate date1 = dt1.toLocalDate();
LocalTime time1 = dt1.toLocalTime();
```

##### 12.1.3 机器的日期和时间格式

- **从计算机的角度来看，建模时间最自然的格式是表示一个持续时间段上某个点的单一大整型数**。
- 这也是新的 **`java.time.Instant`** 类对时间建模的方式——**基本上它是以 Unix 元年时间（UTC 时区 1970 年 1 月 1 日午夜时分）开始所经历的秒数进行计算**。

```java
// 向静态工厂方法 ofEpochSecond 传递一个代表秒数的值
Instant instant = Instant.ofEpochSecond(3);
// 增强的重载版本：第二个以纳秒为单位的参数，对传入的秒数进行调整
Instant instant2 = Instant.ofEpochSecond(3, 0);
Instant instant3 = Instant.ofEpochSecond(2, 1_000_000_000);   // 2 秒 + 10 亿纳秒 = 3 秒
Instant instant4 = Instant.ofEpochSecond(4, -1_000_000_000);  // 4 秒 - 10 亿纳秒 = 3 秒
// ★ 重载版本会调整纳秒参数，确保保存的纳秒分片在 0 到 999 999 999 之间；
//   因此上面几个调用返回"几乎同样的 Instant 对象"
```

> [!warning] `Instant` 的局限（原文给出反例）
> **`Instant` 的设计初衷是为了便于机器使用。它包含的是由秒及纳秒所构成的数字。所以，它无法处理那些我们非常容易理解的时间单位。**
> ```java
> int day = Instant.now().get(ChronoField.DAY_OF_MONTH);   // ✗ 抛出异常
> ```
> 即：**`Instant` 不支持"天/月/年"这类人类时间单位**，需要时先用 `ZoneId` 转成 `ZonedDateTime` / `LocalDateTime`。

##### 12.1.4 定义 Duration 或 Period

**共同基础**：**所有类都实现了 `Temporal` 接口**——**`Temporal` 接口定义了如何读取和操纵为时间建模的对象的值**。

**`Duration`（秒/纳秒级）**：

- **需要创建两个 `Temporal` 对象之间的 duration**——**`Duration` 类的静态工厂方法 `between` 就是为这个目的而设计的**。
- **你可以创建两个 `LocalTimes` 对象、两个 `LocalDateTimes` 对象，或者两个 `Instant` 对象之间的 duration**：

```java
Duration d1 = Duration.between(time1, time2);
Duration d2 = Duration.between(dateTime1, dateTime2);
Duration d3 = Duration.between(instant1, instant2);
```

> [!warning] 两个混用陷阱
> 1. **由于 `LocalDateTime` 和 `Instant` 是为不同的目的而设计的**（**一个是为了便于人阅读使用，另一个是为了便于机器处理**），所以**你不能将二者混用**——**如果你试图在这两类对象之间创建 duration，会触发一个 `DateTimeException` 异常**。
> 2. **由于 `Duration` 类主要用于以秒和纳秒衡量时间的长短，你不能仅向 `between` 方法传递一个 `LocalDate` 对象做参数**（`LocalDate` 没有时间精度）。

**`Period`（年/月/日级）**：

- **如果你需要以年、月或者日的方式对多个时间单位建模，可以使用 `Period` 类**。
- **使用该类的工厂方法 `between`，你可以得到两个 `LocalDate` 之间的时长**：

```java
Period tenDays = Period.between(LocalDate.of(2014, 3, 8), LocalDate.of(2014, 3, 18));
```

**便利工厂方法（直接创建实例）**：

```java
Duration threeMinutes = Duration.ofMinutes(3);
Duration threeMinutes2 = Duration.of(3, ChronoUnit.MINUTES);      // 通用写法
Duration twoDays = Duration.ofDays(2);

Period tenDays    = Period.ofDays(10);
Period threeWeeks = Period.ofWeeks(3);
Period twoYearsSixMonthsOneDay = Period.of(2, 6, 1);              // 2 年 6 个月 1 天
```

**`Duration` vs `Period` 对照**：

| 维度 | `Duration` | `Period` |
|---|---|---|
| 度量单位 | **秒 + 纳秒**（精确的时间量） | **年 / 月 / 日**（日历时间量） |
| `between` 支持的类型 | `LocalTime`、`LocalDateTime`、`Instant` | **`LocalDate`** |
| 典型工厂 | `ofMinutes`、`ofDays`、`of(3, ChronoUnit.MINUTES)` | `ofDays`、`ofWeeks`、`ofMonths`、`ofYears`、`of(2,6,1)` |
| 用途 | 机器侧耗时、超时、间隔 | 人类侧的"3 个月后"、"10 天" |

> [!note] 不可变性（本章最重要的设计决定，原文原句）
> **截至目前，我们介绍的这些日期-时间对象都是不可修改的，这是为了更好地支持函数式编程，确保线程安全，保持领域模式一致性而做出的重大设计决定。**

#### 12.2 操纵、解析和格式化日期

**修改要"创建副本"**：

- 已经有一个 `LocalDate` 对象，想要创建它的一个修改版，**最直接也最简单的方法是使用 `withAttribute` 方法**。
- **`withAttribute` 方法会创建对象的一个副本，并按照需要修改它的属性**。

```java
LocalDate date1 = LocalDate.of(2014, 3, 18);
LocalDate date2 = date1.withYear(2011);              // 2011-03-18
LocalDate date3 = date2.withDayOfMonth(25);          // 2011-03-25
LocalDate date4 = date3.with(ChronoField.MONTH_OF_YEAR, 9);   // 更通用的 with
```

> [!warning] 不变性陷阱（必考）
> **下面的这段代码中所有的方法都返回一个修改了属性的对象。它们都不会修改原来的对象！**

**加减时间（声明式）**：

```java
LocalDate date1 = LocalDate.of(2014, 3, 18);
LocalDate date2 = date1.plusWeeks(1);          // 加一周
LocalDate date3 = date2.minusYears(3);         // 减三年
LocalDate date4 = date3.plus(6, ChronoUnit.MONTHS);   // 通用 plus，接受 TemporalUnit
```

> [!note] `plus` / `minus` 的来源
> **最后一行使用的 `plus` 方法也是通用方法，它和 `minus` 方法都声明于 `Temporal` 接口中。**
> **通过这些方法，对 `TemporalUnit` 对象加上或者减去一个数字，我们能非常方便地将 `Temporal` 对象前溯或者回滚至某个时间段。**

> [!warning] 经典无效语句（原文特意指出）
> ```java
> LocalDate date = LocalDate.of(2014, 3, 18);
> date = date.with(ChronoField.MONTH_OF_YEAR, 9);      // 有效：赋值回来了
> date = date.plusYears(2).minusDays(10);               // 有效：链式赋值
> date.withYear(2011);                                  // ✗ 没有任何可见效果！
> // 因为它像前面的操作一样只是创建了一个新的 LocalDate 实例，
> // 而我们并没有将这个新创建的值赋给任何变量
> ```

##### 12.2.1 使用 TemporalAdjuster

**需求**：需要进行一些更加复杂的操作——**将日期调整到下个周日、下个工作日，或者是本月的最后一天**。
这时，**你可以使用重载版本的 `with` 方法，向其传递一个提供了更多定制化选择的 `TemporalAdjuster` 对象，更加灵活地处理日期**。
**对于最常见的用例，日期和时间 API 已经提供了大量预定义的 `TemporalAdjuster`**（`TemporalAdjusters` 类中的工厂方法）。

| 工厂方法 | 含义 |
|---|---|
| `dayOfWeekInMonth(n, dow)` | 当月第 n 个星期几 |
| `firstDayOfMonth()` / `lastDayOfMonth()` | 当月第一天 / 最后一天 |
| `firstDayOfNextMonth()` / `firstDayOfNextYear()` | 下月/明年第一天 |
| `firstInMonth(dow)` / `lastInMonth(dow)` | 当月第一个/最后一个星期几 |
| `next(dow)` / `previous(dow)` | 下一个/上一个指定星期几（不含当天） |
| `nextOrSame(dow)` / `previousOrSame(dow)` | 下一个/上一个指定星期几（**含当天**） |

```java
LocalDate date = LocalDate.of(2014, 3, 18);
date.with(TemporalAdjusters.nextOrSame(DayOfWeek.SUNDAY));  // 下一个周日（可能是当天）
date.with(TemporalAdjusters.lastDayOfMonth());              // 当月最后一天
```

**自定义 `TemporalAdjuster`**：

> [!note] 它是一个函数式接口
> **`TemporalAdjuster` 接口只声明了单一的一个方法**，并带有 `@FunctionalInterface` 注解：
> ```java
> @FunctionalInterface
> public interface TemporalAdjuster {
>     Temporal adjustInto(Temporal temporal);
> }
> ```
> **`TemporalAdjuster` 接口的实现需要定义如何将一个 `Temporal` 对象转换为另一个 `Temporal` 对象。**

```java
// 自定义：计算下一个工作日（跳过周六周日）
public class NextWorkingDay implements TemporalAdjuster {
    @Override
    public Temporal adjustInto(Temporal temporal) {
        DayOfWeek dow = DayOfWeek.of(temporal.get(ChronoField.DAY_OF_WEEK));
        int dayToAdd = 1;                                    // 周一~周五：+1 天
        if (dow == DayOfWeek.FRIDAY)   dayToAdd = 3;         // 周五 → 下周一
        else if (dow == DayOfWeek.SATURDAY) dayToAdd = 2;    // 周六 → 下周一
        return temporal.plus(dayToAdd, ChronoUnit.DAYS);
    }
}

date = date.with(new NextWorkingDay());
```

**用 Lambda 直接传行为**：

> [!note] **由于 `TemporalAdjuster` 是一个函数式接口，你只能以 Lambda 表达式的方式向该 adjuster 接口传递行为。**
> （语料此处代码有笔误 `ayOfWeek.of`，应为 `DayOfWeek.of`，显式标注。）

```java
date = date.with(temporal -> {
    DayOfWeek dow = DayOfWeek.of(temporal.get(ChronoField.DAY_OF_WEEK));
    int dayToAdd = 1;
    if (dow == DayOfWeek.FRIDAY) dayToAdd = 3;
    else if (dow == DayOfWeek.SATURDAY) dayToAdd = 2;
    return temporal.plus(dayToAdd, ChronoUnit.DAYS);
});
```

> [!tip] 推荐写法
> **如果你想要使用 Lambda 表达式定义 `TemporalAdjuster` 对象，推荐使用 `TemporalAdjusters` 类的静态工厂方法 `ofDateAdjuster`**——**它接受一个 `UnaryOperator<LocalDate>`**（类型更具体，不用自己处理 `Temporal` 的泛型转换）：

```java
TemporalAdjuster nextWorkingDay = TemporalAdjusters.ofDateAdjuster(
    date -> { /* 对 LocalDate 做调整并返回新的 LocalDate */ });
```

##### 12.2.2 打印输出及解析日期、时间对象

**① 预定义格式器常量**：

- **创建格式器最简单的方法是通过它的静态工厂方法以及常量**。
- **像 `BASIC_ISO_DATE` 和 `ISO_LOCAL_DATE` 这样的常量是 `DateTimeFormatter` 类的预定义实例**。
- **所有的 `DateTimeFormatter` 实例都能用于以一定的格式创建代表特定日期或时间的字符串**。

```java
LocalDate date = LocalDate.of(2014, 3, 18);
String s1 = date.format(DateTimeFormatter.BASIC_ISO_DATE);   // "20140318"
String s2 = date.format(DateTimeFormatter.ISO_LOCAL_DATE);   // "2014-03-18"
```

**② 反向解析**：

- **你也可以通过解析代表日期或时间的字符串重新创建该日期对象**。
- **所有的日期和时间 API 都提供了表示时间点或者时间段的工厂方法**，你可以使用工厂方法 `parse` 达到重创该日期对象的目的：

```java
LocalDate date1 = LocalDate.parse("20140318", DateTimeFormatter.BASIC_ISO_DATE);
LocalDate date2 = LocalDate.parse("2014-03-18", DateTimeFormatter.ISO_LOCAL_DATE);
```

> [!note] 线程安全（对比老 API 的关键优势）
> **和老的 `java.util.DateFormat` 相比较，所有的 `DateTimeFormatter` 实例都是线程安全的。**
> **所以，你能够以单例模式创建格式器实例**（就像 `DateTimeFormatter` 所定义的那些常量），**并能在多个线程间共享这些实例**。

**③ 自定义模式（pattern）**：

```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
LocalDate date = LocalDate.of(2014, 3, 18);
String formattedDate = date.format(formatter);            // "18/03/2014"
LocalDate date2 = LocalDate.parse(formattedDate, formatter);
```

**常用模式字母**（必记）：

| 字母 | 含义 | 示例 |
|---|---|---|
| `y` / `yyyy` | 年 | `2014` |
| `M` / `MM` | 月（数字） | `03` |
| `MMM` / `MMMM` | 月（文本） | `Mar` / `March` |
| `d` / `dd` | 日 | `18` |
| `H` / `HH` | 小时（0-23） | `13` |
| `m` / `mm` | 分 | `45` |
| `s` / `ss` | 秒 | `20` |
| `S` | 毫秒分之一 | `123` |
| `E` / `EEEE` | 星期 | `Tue` / `Tuesday` |
| `a` | 上午/下午 | `PM` |
| `z` / `Z` | 时区名 / 偏移量 | `CST` / `+0800` |
| `V` | 时区 ID | `Asia/Shanghai` |

> [!warning] `yyyy` vs `YYYY`（经典坑）
> **`y` 是"日历年"，`Y` 是"周年（week-based-year）"**——跨年那一周用 `YYYY` 会得到意外结果。
> 日期格式一律用 **`yyyy-MM-dd HH:mm:ss`**。

**④ 更细粒度的控制：`DateTimeFormatterBuilder`**：

- **`DateTimeFormatterBuilder` 类还提供了更复杂的格式器**——你可以**选择恰当的方法，一步一步地构造自己的格式器**。
- 另外，**它还提供了非常强大的解析功能**：

| 功能 | 说明 |
|---|---|
| **区分大小写的解析** | 可配置大小写敏感/不敏感 |
| **柔性解析** | **允许解析器使用启发式的机制去解析输入，不精确地匹配指定的模式** |
| **填充** | 指定字段的填充方式 |
| **可选节** | **在格式器中指定可选节**（用 `optionalStart()` / `optionalEnd()`） |

```java
DateTimeFormatter italianFormatter = new DateTimeFormatterBuilder()
        .appendLiteral("Day: ")          // 字面量
        .appendValue(ChronoField.DAY_OF_MONTH)
        .appendLiteral(", month: ")
        .appendValue(ChronoField.MONTH_OF_YEAR)
        .appendLiteral(", year: ")
        .appendValue(ChronoField.YEAR)
        .parseCaseInsensitive()          // 区分大小写解析（此处为不敏感）
        .toFormatter(Locale.ITALIAN);
```

#### 12.3 处理不同的时区和历法

**`ZoneId`**：

- **时区的处理是新版日期和时间 API 新增加的重要功能**，**使用新版 API 时区的处理被极大地简化了**。
- **新的 `java.time.ZoneId` 类是老版 `java.util.TimeZone` 的替代品**。
- ★ **它的设计目标就是要让你无需为时区处理的复杂和繁琐而操心，比如处理日光时（Daylight Saving Time，DST）这种问题。**
- **跟其他日期和时间类一样，`ZoneId` 类也是无法修改的**。

**时区规则**：

- **时区是按照一定的规则将区域划分成的标准时间相同的区间**。
- **在 `ZoneRules` 这个类中包含了 40 个这样的实例**（语料原文如此）。
- **你可以简单地通过调用 `ZoneId` 的 `getRules()` 得到指定时区的规则**。
- **每个特定的 `ZoneId` 对象都由一个地区 ID 标识**：

```java
ZoneId romeZone = ZoneId.of("Europe/Rome");
ZoneRules rules = romeZone.getRules();
```

**从老 API 迁移**：

```java
// Java 8 的新方法 toZoneId：把老的时区对象转换为 ZoneId
ZoneId zoneId = TimeZone.getDefault().toZoneId();
```

**构造 `ZonedDateTime`**（为时间点添加时区信息）：

```java
LocalDate date = LocalDate.of(2014, Month.MARCH, 18);
ZonedDateTime zdt1 = date.atStartOfDay(romeZone);                 // 当天开始时刻

LocalDateTime dateTime = LocalDateTime.of(2014, Month.MARCH, 18, 13, 45);
ZonedDateTime zdt2 = dateTime.atZone(romeZone);                   // 指定时间 + 时区

Instant instant = Instant.now();
ZonedDateTime zdt3 = instant.atZone(romeZone);                    // 机器时间 + 时区
```

> [!info] 建议复习原书图表：图 12-1 —— ZonedDateTime 的组成部分
> 核心结论：**`ZonedDateTime = LocalDateTime + ZoneId + ZoneOffset`**——它同时持有"本地日期时间"与"相对于 UTC 的偏移量"，因此能正确处理日光时（DST）这类规则变化。

**`LocalDateTime` ⇄ `Instant` 互转**（必须借助 `ZoneId`）：

```java
LocalDateTime dateTime = LocalDateTime.of(2014, Month.MARCH, 18, 13, 45);
Instant instantFromDateTime = dateTime.toInstant(romeZone);       // → Instant

Instant instant = Instant.now();
LocalDateTime timeFromInstant = LocalDateTime.ofInstant(instant, romeZone);  // ← Instant
```

##### 12.3.1 利用和 UTC/格林尼治时间的固定偏差计算时区

- **另一种比较通用的表达时区的方式是利用当前时区和 UTC/格林尼治的固定偏差**。比如，基于这个理论，你可以说"**纽约落后于伦敦 5 小时**"。
- 这种情况下，**你可以使用 `ZoneOffset` 类**——**它是 `ZoneId` 的一个子类**，**表示的是当前时间和伦敦格林尼治子午线时间的差异**：

```java
ZoneOffset newYorkOffset = ZoneOffset.of("-05:00");
// "-05:00" 的偏差实际上对应的是美国东部标准时间

LocalDateTime dateTime = LocalDateTime.of(2014, Month.MARCH, 18, 13, 45);
OffsetDateTime dateTimeInNewYork = OffsetDateTime.of(dateTime, newYorkOffset);
```

> [!warning] 不推荐的原因
> **注意，使用这种方式定义的 `ZoneOffset` 并未考虑任何日光时的影响，所以在大多数情况下，不推荐使用。**
> **由于 `ZoneOffset` 也是 `ZoneId`，所以你可以像使用 `ZoneId` 那样使用它**，**甚至可以创建 `OffsetDateTime`**——**它使用 ISO-8601 的历法系统，以相对于 UTC/格林尼治时间的偏差方式表示日期时间**。
> 结论：**涉及真实地理时区时永远用 `ZoneId`；只有处理纯偏移量（如日志里的 `+0800`）才用 `ZoneOffset`。**

##### 12.3.2 使用别的日历系统

- **ISO-8601 日历系统是世界文明日历系统的事实标准**。
- **但是，Java 8 中另外还提供了 4 种其他的日历系统**。这些日历系统**每一个都有一个对应的日期类**，分别是 **`ThaiBuddhistDate`、`MinguoDate`、`JapaneseDate` 以及 `HijrahDate`**。
- **所有这些类以及 `LocalDate` 都实现了 `ChronoLocalDate` 接口**，能够对（非公历的）日期进行建模。

```java
// 利用 LocalDate 对象创建其他日历系统的实例
LocalDate date = LocalDate.of(2014, Month.MARCH, 18);
JapaneseDate japaneseDate = JapaneseDate.from(date);

// 为某个 Locale 显式创建日历系统
Chronology japaneseChronology = Chronology.ofLocale(Locale.JAPAN);
ChronoLocalDate now = japaneseChronology.dateNow();
```

> [!warning] 官方建议（重要）
> **日期及时间 API 的设计者建议我们使用 `LocalDate`，尽量避免使用 `ChronoLocalDate`。**
> **原因是开发者在他们的代码中可能会做一些假设，而这些假设在不同的日历系统中可能不成立**——
> 例如："**一个月天数不会超过 31 天**"、"**一年包括 12 个月**"、"**一年中包含的月份数目是固定的**"。
>
> **因此：尽量在你的应用中使用 `LocalDate`（包括存储、操作、业务规则的解读）；**
> **不过如果你需要将程序的输入或者输出本地化，这时你应该使用 `ChronoLocalDate` 类。**

#### 12.4 全章速查：老 API vs 新 API

| 需求 | 老 API（`java.util`） | 新 API（`java.time`） |
|---|---|---|
| 日期（不含时间） | `java.util.Date`（其实是时间戳） | **`LocalDate`** |
| 时间（不含日期） | `Date` 的一部分 | **`LocalTime`** |
| 日期 + 时间（无时区） | `Date` / `Calendar` | **`LocalDateTime`** |
| 机器时间戳 | `Date.getTime()`（毫秒） | **`Instant`**（秒 + 纳秒） |
| 日期 + 时间 + 时区 | `Calendar` + `TimeZone` | **`ZonedDateTime`** |
| 时区 | `TimeZone` | **`ZoneId`** |
| 固定偏移 | — | **`ZoneOffset`** |
| 时间量（秒/纳秒） | 手工算毫秒差 | **`Duration`** |
| 时间量（年/月/日） | 手工算 | **`Period`** |
| 格式化 | **`SimpleDateFormat`（非线程安全！）** | **`DateTimeFormatter`（线程安全）** |
| 可变性 | **`Date` / `Calendar` 可变** | **全部不可变** |
| 月份表示 | `0-11`（`Calendar` 的著名坑） | **`Month` 枚举 / `1-12`** |
| 起始年份 | 1900（`Date` 的 `getYear()`） | 真实年份 |

> [!warning] 老 API 三大经典坑（迁移时必查）
> 1. **`Calendar` 的月份是 0 基**（`Calendar.MARCH == 2`）；
> 2. **`Date.getYear()` 返回的是"年份 - 1900"**；
> 3. **`SimpleDateFormat` 不是线程安全的**，多线程共享会出错——而 `DateTimeFormatter` 可以安全地做成单例常量。

---

## 未纳入源文件

> [!warning] 原目录缺少第 8 章（如实标注，不编造）
> 本合集依据 11 个章节语料文件生成，章节编号依次为：**1、2、3、4、5、6、7、9、10、11、12**。
> **原目录中不存在第 8 章**——第 7 章「并行数据处理与性能」之后，直接就是第 9 章「Java 默认方法」。
> 本篇**不补写、不推测第 8 章的内容**；此处仅作说明，以免复习时误以为笔记遗漏。

**其余语料层面的缺失（已在正文中就近标注，此处汇总）**：

| 位置 | 缺失情况 |
|---|---|
| 1.1 / 1.1.1 | 语料中缺少 `1.1` 与 `1.1.1` 的小节标题（直接从"基本实现思路"跳到 `1.1.2 流处理`） |
| 1.4 / 1.5 | 语料中出现**两个 `1.4`**（"多线程并非易事"与"默认方法"），属原文编号冲突；本篇按语义把后者记为 1.5 |
| 3.7 | 语料提到"我们会在 3.7 节中更详细地讨论"，但**未包含 3.7 节内容**（原书为「Lambda 和方法引用实战」） |
| 5.5 | 语料在 5.4.2 之后直接跳到 5.6，**缺少 5.5 节**（原书为「付诸实践」） |
| 7.1.2 | 语料**缺少 7.1.2「测量流性能」**（本篇未编造具体测量数值） |
| 10.1.2 | 语料**只有标题、无正文**（null 带来的种种问题） |
| 10.4.3 | 语料**只有标题、无正文**（把所有内容整合起来） |
| 11.4.1 ~ 11.4.3 | 语料只出现 `11.4.4` 编号，**缺少 11.4.1/11.4.2/11.4.3 的小节标题** |
| 11.5（后半） | 语料在 11.5 第三条之后中断，**后续内容缺失** |

**原文笔误（已在正文标注，未替原文圆过去）**：

| 位置 | 笔误 | 正确 |
|---|---|---|
| 3.6.1 | `s.toUppeCase()` | `toUpperCase()` |
| 3.6.2 | 孤立句 "apply是Function的方法" | `Supplier` 的方法才是 `get()`，`Function` 的是 `apply()` |
| 6.5.1 | "它并不是 UNORDERED，因为不是有序的"（语义矛盾/疑为笔误） | 应为"需要保持元素累积顺序"，且 JDK 实际 `toList()` 并不带 `CONCURRENT` |
| 10.3.3 | `flagMap` | `flatMap` |
| 12.1.3 | "0 到 999 999999 之间" | 0 到 999 999 999 |
| 12.2.1 | `ayOfWeek.of` | `DayOfWeek.of` |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> **第 1-2 章 动机与行为参数化**
> 1. 说出 Java 8 四大特性的因果链：为什么**先有 Stream，才被迫发明 Lambda 和默认方法**？
> 2. 一等公民 vs 二等公民：Java 8 之前哪些东西"在运行时不能传递"？Java 8 如何把它们变成一等值？
> 3. 为什么判断行为用 `Predicate<T>` 比 `Function<T, Boolean>` 好？（两点理由）
> 4. 什么是"环绕执行（execute around）模式"？用 `BufferedReaderProcessor` 写出它的完整四步。
> 5. 行为参数化的五次改进分别是什么？为什么"用 flag 区分属性"是最差方案（三条理由）？
>
> **第 3 章 Lambda 与函数式接口**
> 6. 默写 Lambda 的两种基本语法，并解释 `(Integer i) -> return "Alan" + i;` 与 `(String s) -> {"IronMan";}` 为什么都非法。
> 7. `Predicate` / `Consumer` / `Function` / `Supplier` / `UnaryOperator` / `BinaryOperator` 的抽象方法名与函数描述符分别是什么？
> 8. 为什么要提供 `IntPredicate`、`ToIntFunction` 这类原始类型特化接口？
> 9. 什么是"目标类型"？为什么 `Object o = () -> {...}` 编译不过？
> 10. 什么是 **void 兼容规则**？为什么 `Consumer<String> b = s -> list.add(s);` 合法？
> 11. Lambda 捕获局部变量为什么要求 **effectively final**？（从堆/栈与线程的角度解释）
> 12. **方法引用** 的三类分别是什么？`String::length` 与 `expensiveTransaction::getValue` 有何本质区别？
> 13. 构造函数引用的写法？三个以上参数的构造函数该怎么办？
> 14. `f.andThen(g)` 与 `f.compose(g)` 分别等价于什么？`Comparator` 的 `reversed()` 与 `thenComparing()` 怎么用？
>
> **第 4-5 章 Stream**
> 15. 流 vs 集合：计算时机、内存占用、能否增删元素、能否重复遍历，逐项对比。
> 16. 为什么"没有终端操作，中间操作一个都不会执行"？举一个能验证它的例子。
> 17. 判定中间操作与终端操作的唯一判据是什么？
> 18. `map` 与 `flatMap` 的本质区别？`Stream<String[]>` 如何变成 `Stream<String>`？
> 19. `findFirst` 与 `findAny` 在并行流上的差异与取舍？
> 20. `reduce` 有哪几种重载？无初始值版本为什么返回 `Optional`？
> 21. 无状态 / 有状态（有界）/ 有状态（无界）三类操作分别有哪些代表？为什么无限流上不能 `sorted()`？
> 22. 为什么要引入 `IntStream` / `LongStream` / `DoubleStream`？`range` 与 `rangeClosed` 的区别？
> 23. `iterate` 与 `generate` 的区别？为什么说 `iterate` 基本是顺序的？
>
> **第 6 章 Collectors**
> 24. `groupingBy(f)` 等价于什么？`partitioningBy` 与 `groupingBy` 的关系？
> 25. 说出 `summarizingInt` 返回的 `IntSummaryStatistics` 提供了哪 5 个取值方法，以及示例输出长什么样。
> 26. `reducing` 的三参数形式各参数含义？为什么 `reducing((d1,d2) -> d1.getName()+d2.getName())` 编译不过？
> 27. `collectingAndThen` 解决什么问题？为什么在 `groupingBy + maxBy` 后用它解包 `Optional` 是安全的？
> 28. `mapping` 收集器和 `Stream.map` 的差别？什么场景必须用 `mapping`？
> 29. `Collector<T, A, R>` 三个泛型分别是什么？五个方法 `supplier/accumulator/finisher/combiner/characteristics` 各干什么？
> 30. `Characteristics` 的三个枚举值 `UNORDERED` / `CONCURRENT` / `IDENTITY_FINISH` 各是什么含义？
> 31. 三参数的 `collect(supplier, accumulator, combiner)` 重载有什么限制？
>
> **第 7 章 并行**
> 32. 调用 `parallel()` 到底发生了什么？能不能做到"流水线局部并行"？
> 33. 并行流默认的线程池是什么？线程数怎么算？怎么改？改动有什么副作用？
> 34. 共享可变累加器导致并行求和出错的根本原因是什么？为什么加 `synchronized` 不是解法？
> 35. 六条高效使用并行流的准则分别是什么？哪些操作在并行上反而更慢？
> 36. `ArrayList` 与 `LinkedList` 的拆分效率为什么差这么多？
> 37. 分支/合并框架的三条最佳做法（join 时机、不要在 RecursiveTask 内 invoke、fork 与 compute 的搭配）？
> 38. 什么是**工作窃取**？为什么要把任务划小？
> 39. `Spliterator` 的四个方法各干什么？哪些 `characteristics` 值？
> 40. 为什么 `WordCounter` 的例子并行后会数出 25 个词？自定义 `Spliterator` 如何解决？
>
> **第 9-10 章 默认方法与 Optional**
> 41. 默认方法解决什么问题？二进制/源代码/函数行为三种兼容性，向接口加新方法各是否兼容？
> 42. 抽象类 vs 带默认方法的接口：两点关键区别？
> 43. 冲突解决的三条规则（按优先级）？`X.super.m()` 语法怎么用、有什么限制？
> 44. 菱形继承中：只有 A 有默认方法时选谁？B 和 C 都有时怎么办？C 里声明**抽象** `hello()` 会怎样？
> 45. `Optional` 的三种创建方式及其 null 行为差异？
> 46. `map` 与 `flatMap` 在 `Optional` 上怎么选？为什么链式 `map(Person::getCar).map(Car::getInsurance)` 编译不过？
> 47. `orElse` 与 `orElseGet` 的性能差别？`get()` 为什么不推荐使用？
> 48. 两个独立 `Optional` 组合的地道写法是什么（一行）？
> 49. 为什么不推荐 `OptionalInt` / `OptionalLong` / `OptionalDouble`？为什么 `Optional` 不适合做字段？
>
> **第 11-12 章 CompletableFuture 与 java.time**
> 50. `Future` 的五个局限分别是什么？`CompletableFuture` 分别用什么能力解决？
> 51. `join()` 与 `get()` 的唯一区别是什么？为什么在 Stream 的 Lambda 里必须用 `join()`？
> 52. 为什么必须把 future **先 collect 成 List、再 join**，而不能写成一条流水线？
> 53. 并行流版本在商店数 > CPU 核数时为什么退化？`CompletableFuture` 的决定性优势是什么？
> 54. `thenApply` / `thenCompose` / `thenCombine` 三者的适用场景？方法名带 `Async` 与不带的区别？
> 55. `exceptionally` / `handle` / `whenComplete` 三者的触发时机与"能否改变结果"分别是什么？
> 56. `LocalDate` / `LocalTime` / `LocalDateTime` / `Instant` 各自表示什么？哪些带时区？
> 57. `Duration` 与 `Period` 的适用类型与度量单位？
> 58. `Instant.now().get(ChronoField.DAY_OF_MONTH)` 为什么会抛异常？
> 59. 为什么 `date.withYear(2011);` 这一句"没有任何效果"？
> 60. `DateTimeFormatter` 相比 `SimpleDateFormat` 的关键优势？`ZoneId` 相比 `TimeZone` 的关键优势？
> 61. 老 API 的三大经典坑（月份 0 基、年份 -1900、SimpleDateFormat 非线程安全）分别是什么？

---

## 核心术语索引（双链）

| 术语 | 章节 | 一句话 |
|---|---|---|
| **行为参数化** | 2 | 把代码块准备好但不执行，推迟到以后被调用 |
| **Lambda** | 3 | 可传递的匿名函数：参数列表 + 箭头 + 主体 |
| **函数式接口** | 3 | 只定义一个抽象方法的接口，是 Lambda 的目标类型 |
| **方法引用** | 3 | `类名::静态方法` / `类型::实例方法` / `对象::实例方法` / `ClassName::new` |
| **Stream** | 4、5 | 从源生成的元素序列，支持数据处理操作与内部迭代 |
| **惰性求值** | 4 | 没有终端操作，中间操作一个都不执行 |
| **内部迭代** | 4 | Streams 库替你做迭代，而非客户端 for-each |
| **Collectors** | 6 | `Collectors` 工厂类提供的归约/分组/分区收集器 |
| **并行流** | 7 | 把内容分块、用不同线程分别处理的流 |
| **ForkJoinPool** | 7 | 分支/合并框架的线程池，默认大小 = 可用处理器数 |
| **工作窃取** | 7 | 空闲线程从别的线程队列**尾部**偷任务，实现负载均衡 |
| **Spliterator** | 7 | "可分迭代器"，`trySplit` 决定数据源的可分解性 |
| **默认方法** | 9 | `default` 修饰的接口方法，用于接口平滑演进与行为多继承 |
| **Optional** | 10 | 表示"值存在或不存在"的容器，取代 null |
| **CompletableFuture** | 11 | 可组合、可手工完成、可响应完成事件的 Future |
| **java.time** | 12 | 不可变、线程安全的新日期时间 API |
| **TemporalAdjuster** | 12 | 函数式接口，用于"下个工作日"这类复杂日期调整 |
| **DateTimeFormatter** | 12 | 线程安全的格式化器，取代 `SimpleDateFormat` |

---

## 相关笔记

- [[Java]]
- [[Java8]]
- **Lambda**
- **函数式接口**
- **方法引用**
- **Stream**
- **Collectors**
- **Optional**
- **默认方法**
- **CompletableFuture**
- **ForkJoinPool**
- **Spliterator**
- **行为参数化**
- **并行流**
- **java.time**
- **DateTimeFormatter**
- **工作窃取**
- **内部迭代**
- **惰性求值**
- **TemporalAdjuster**

