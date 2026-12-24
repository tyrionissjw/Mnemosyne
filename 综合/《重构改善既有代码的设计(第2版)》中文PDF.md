---
title: "《重构：改善既有代码的设计（第2版）》中文PDF"
source: "cf6b00f3a38be09c.txt"
author: "[美] 马丁·福勒（Martin Fowler）/ 熊节、林从羽 译"
tags:
  - 综合/重构
  - 软件工程/代码质量
  - 重构/手法名录
  - JavaScript
  - 复习笔记
date: 2026-09-26
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 406745
---

# 《重构：改善既有代码的设计（第2版）》中文PDF

> [!abstract] 全书主线与本篇用法
> 这是 Martin Fowler《重构》**出版 20 年后的第 2 版**（中文版 2019，人民邮电出版社，ISBN 978-7-115-50865-2）。第 2 版最重要的三个变化：**①示例语言从 Java 改为 JavaScript；②不再那么"面向对象"，透露出函数式编程的影响；③新增约 15 个重构手法，删去/合并了若干第 1 版手法。**
> 本书给出 **60 多个**经过验证的重构手法，每个手法都回答三件事：**动机（为什么要做）→ 做法（一步步怎么做）→ 范例（长什么样）**。
> **本篇定位：重构手法速查手册。** 核心是第 6～12 章的**全部 61 个手法**，每个手法按「曾用名 / 反向重构 → 动机 → 做法（逐步）→ 范例代码」四段展开，**目录里的手法一个都不跳过**。

> [!tip] 第 1 版 vs 第 2 版差异（速记）
> | 维度 | 第 1 版 | 第 2 版 |
> | --- | --- | --- |
> | 示例语言 | Java | **JavaScript** |
> | 风格取向 | 强面向对象 | **弱化面向对象，引入函数式管道（如以管道取代循环）** |
> | 手法数量 | 约 70 | **60 多个（新增约 15 个，删去若干）** |
> | 新增手法举例 | — | **移动语句、拆分循环、拆分变量、以管道取代循环、搬移语句到调用者、函数组合成变换、以委托取代子类、以委托取代超类** 等 |
> | 改名手法举例 | 提炼方法 Extract Method | **提炼函数 Extract Function** |
> | 删去/弱化的手法 | 如"隐藏方法""移除对参数的赋值"等 | 不再单独成条目 |

> [!warning] 语料说明（影响阅读方式）
> 本语料为 **PDF 文本抽取**，只有 `<<<PAGE n>>>` 页码标记，**没有标题层级标记**。因此本笔记的标题页码以 **`<<<PAGE n>>>` 为准**（如 `#### 6.1 提炼函数（Extract Function）（p166）`）；同时保留正文交叉引用里的**原书印刷页码**（如"提炼函数（106）"），两者并列标注，**不做换算、不做推测**。
> 另外，**原书"做法"是编号列表，抽取后编号丢失**，本笔记按原文段落顺序**逐条编号展开**，一条都不合并。

> [!info] 建议复习原书图表：第 165 页 - 第 6 章开篇的"手法关系图"（正文描述）
> **核心结论**：第一组重构的组织逻辑是——**提炼/内联（函数与变量）→ 改名（改变函数声明、变量改名，后者需先封装变量）→ 组合（引入参数对象、函数组合成类/变换）→ 拆阶段（拆分阶段）**。"形成函数并给函数命名，这是低层级重构的精髓。"

## 目录：全部重构手法速查表

> [!note] 用法
> 下表是**复习入口**。想不起来某个手法"叫什么"时，先查这里；点开对应小节看动机/做法/范例。

| # | 手法 | 英文名 | 所属 | 反向重构 |
| --- | --- | --- | --- | --- |
| 6.1 | 提炼函数（p166） | Extract Function | 第一组 | 内联函数（6.2） |
| 6.2 | 内联函数（p171） | Inline Function | 第一组 | 提炼函数（6.1） |
| 6.3 | 提炼变量（p176） | Extract Variable | 第一组 | 内联变量（6.4） |
| 6.4 | 内联变量（p178） | Inline Variable | 第一组 | 提炼变量（6.3） |
| 6.5 | 改变函数声明（p180） | Change Function Declaration | 第一组 | — |
| 6.6 | 封装变量（p186） | Encapsulate Variable | 第一组 | （反向极少做） |
| 6.7 | 变量改名（p191） | Rename Variable | 第一组 | — |
| 6.8 | 引入参数对象（p193） | Introduce Parameter Object | 第一组 | — |
| 6.9 | 函数组合成类（p197） | Combine Functions into Class | 第一组 | — |
| 6.10 | 函数组合成变换（p201） | Combine Functions into Transform | 第一组 | — |
| 6.11 | 拆分阶段（p207） | Split Phase | 第一组 | — |
| 7.1 | 封装记录（p224） | Encapsulate Record | 封装 | — |
| 7.2 | 封装集合（p232） | Encapsulate Collection | 封装 | — |
| 7.3 | 以对象取代基本类型（p240） | Replace Primitive with Object | 封装 | — |
| 7.4 | 以查询取代临时变量（p244） | Replace Temp with Query | 封装 | — |
| 7.5 | 提炼类（p246） | Extract Class | 封装 | 内联类（7.6） |
| 7.6 | 内联类（p251） | Inline Class | 封装 | 提炼类（7.5） |
| 7.7 | 隐藏委托关系（p253） | Hide Delegate | 封装 | 移除中间人（7.8） |
| 7.8 | 移除中间人（p256） | Remove Middle Man | 封装 | 隐藏委托关系（7.7） |
| 7.9 | 替换算法（p258） | Substitute Algorithm | 封装 | — |
| 8.1 | 搬移函数（p266） | Move Function | 搬移特性 | — |
| 8.2 | 搬移字段（p275） | Move Field | 搬移特性 | — |
| 8.3 | 搬移语句到函数（p281） | Move Statements into Function | 搬移特性 | 搬移语句到调用者（8.4） |
| 8.4 | 搬移语句到调用者（p285） | Move Statements to Callers | 搬移特性 | 搬移语句到函数（8.3） |
| 8.5 | 以函数调用取代内联代码（p290） | Replace Inline Code with Function Call | 搬移特性 | — |
| 8.6 | 移动语句（p291） | Slide Statements | 搬移特性 | — |
| 8.7 | 拆分循环（p296） | Split Loop | 搬移特性 | — |
| 8.8 | 以管道取代循环（p299） | Replace Loop with Pipeline | 搬移特性 | — |
| 8.9 | 移除死代码（p303） | Remove Dead Code | 搬移特性 | — |
| 9.1 | 拆分变量（p311） | Split Variable | 重新组织数据 | — |
| 9.2 | 字段改名（p315） | Rename Field | 重新组织数据 | — |
| 9.3 | 以查询取代派生变量（p317） | Replace Derived Variable with Query | 重新组织数据 | — |
| 9.4 | 将引用对象改为值对象（p321） | Change Reference to Value | 重新组织数据 | 将值对象改为引用对象（9.5） |
| 9.5 | 将值对象改为引用对象（p325） | Change Value to Reference | 重新组织数据 | 将引用对象改为值对象（9.4） |
| 10.1 | 分解条件表达式（p332） | Decompose Conditional | 简化条件逻辑 | — |
| 10.2 | 合并条件表达式（p335） | Consolidate Conditional Expression | 简化条件逻辑 | — |
| 10.3 | 以卫语句取代嵌套条件表达式（p338） | Replace Nested Conditional with Guard Clauses | 简化条件逻辑 | — |
| 10.4 | 以多态取代条件表达式（p343） | Replace Conditional with Polymorphism | 简化条件逻辑 | — |
| 10.5 | 引入特例（p350） | Introduce Special Case | 简化条件逻辑 | — |
| 10.6 | 引入断言（p358） | Introduce Assertion | 简化条件逻辑 | — |
| 11.1 | 将查询函数和修改函数分离（p378） | Separate Query from Modifier | 重构 API | — |
| 11.2 | 函数参数化（p382） | Parameterize Function | 重构 API | — |
| 11.3 | 移除标记参数（p385） | Remove Flag Argument | 重构 API | — |
| 11.4 | 保持对象完整（p388） | Preserve Whole Object | 重构 API | — |
| 11.5 | 以查询取代参数（p391） | Replace Parameter with Query | 重构 API | 以参数取代查询（11.6） |
| 11.6 | 以参数取代查询（p395） | Replace Query with Parameter | 重构 API | 以查询取代参数（11.5） |
| 11.7 | 移除设值函数（p398） | Remove Setting Method | 重构 API | — |
| 11.8 | 以工厂函数取代构造函数（p401） | Replace Constructor with Factory Function | 重构 API | — |
| 11.9 | 以命令取代函数（p407） | Replace Function with Command | 重构 API | 以函数取代命令（11.10） |
| 11.10 | 以函数取代命令（p413） | Replace Command with Function | 重构 API | 以命令取代函数（11.9） |
| 12.1 | 函数上移（p425） | Pull Up Method | 处理继承关系 | 函数下移（12.4） |
| 12.2 | 字段上移（p427） | Pull Up Field | 处理继承关系 | 字段下移（12.5） |
| 12.3 | 构造函数本体上移（p429） | Pull Up Constructor Body | 处理继承关系 | — |
| 12.4 | 函数下移（p431） | Push Down Method | 处理继承关系 | 函数上移（12.1） |
| 12.5 | 字段下移（p432） | Push Down Field | 处理继承关系 | 字段上移（12.2） |
| 12.6 | 以子类取代类型码（p433） | Replace Type Code with Subclasses | 处理继承关系 | 移除子类（12.7） |
| 12.7 | 移除子类（p440） | Remove Subclass | 处理继承关系 | 以子类取代类型码（12.6） |
| 12.8 | 提炼超类（p443） | Extract Superclass | 处理继承关系 | 折叠继承体系（12.9） |
| 12.9 | 折叠继承体系（p445） | Collapse Hierarchy | 处理继承关系 | 提炼超类（12.8） |
| 12.10 | 以委托取代子类（p447） | Replace Subclass with Delegate | 处理继承关系 | — |
| 12.11 | 以委托取代超类（p458） | Replace Superclass with Delegate | 处理继承关系 | — |

> [!warning] 页码说明
> 上表中 6.1～7.9、8.1、9.1、10.1、11.1、12.1 的页码来自语料 `<<<PAGE n>>>` 标记（章节首节，已核对）；其余手法的页码按章节起始页 + 正文实际 `<<<PAGE n>>>` 逐步核对后填写。如与原书印刷页码（正文交叉引用括号内数字）不一致，**以 `<<<PAGE n>>>` 为准，二者并列标注**。

---

## 第一篇 第一组重构（第 6 章，p165）

> [!abstract] 第 6 章开篇（p165）
> 在重构名录的开头，作者先介绍**一组他认为最有用的重构**：
> - 最常用：**提炼函数（106）** 把代码提炼到函数中、**提炼变量（119）** 来提炼变量。
> - 既然重构是应对变化，也常用它们的反向重构：**内联函数（115）**、**内联变量（123）**。
> - 提炼的关键在于**命名**：改函数名用 **改变函数声明（124）**；改变量名用 **变量改名（137）**（但**需要先做封装变量（132）**）；给形式参数改名时，可先用 **引入参数对象（140）** 把常在一起的参数组合成对象。
> - **"形成函数并给函数命名，这是低层级重构的精髓。"**
> - 有了函数就要组合成更高层级模块：**函数组合成类（144）** / **函数组合成变换（149）**（处理只读数据尤佳）/ **拆分阶段（154）**。

### 6.1 提炼函数（Extract Function）（p166）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 提炼函数（Extract Method）——**第 1 版叫 Extract Method** |
| **反向重构** | 内联函数（115）→ 见 6.2 |
| **原书交叉引用页码** | 106 |

**速览（原文开篇代码，原样保留）：**

```javascript
// 重构前
function printOwing(invoice) {
　printBanner();
　let outstanding = calculateOutstanding();
　//print details
　console.log(`name: ${invoice.customer}`);
　console.log(`amount: ${outstanding}`);
}
// 重构后
function printOwing(invoice) {
　printBanner();
　let outstanding = calculateOutstanding();
　printDetails(outstanding);
　function printDetails(outstanding) {
　　console.log(`name: ${invoice.customer}`);
　　console.log(`amount: ${outstanding}`);
　}
}
```

> [!note] 动机（核心考点）
> 1. **这是作者最常用的重构之一**。（"函数/function"换成面向对象语言的"方法/method"、"过程/procedure"、"子程序/subroutine"同样适用。）
> 2. **何时该把代码放进独立函数**——三种观点：
>    - **按长度**：一个函数应能在一屏中显示。
>    - **按复用**：被用过不止一次的代码单独放函数；只用一次则保持内联。
>    - **作者的观点（最合理）**：**"将意图与实现分开"**——**如果你需要花时间浏览一段代码才能弄清它到底在干什么，就应该提炼到一个函数中，并根据它所做的事命名**。以后再读到时，一眼看到用途，大多数时候不必关心函数如何达成用途。
> 3. 接受这个原则后的习惯：**写非常小的函数，通常只有几行**。**"一个函数一旦超过 6 行，就开始散发臭味"**，甚至经常写只有 1 行的函数。
> 4. **Kent Beck 的 Smalltalk 例子**：早期 Smalltalk 只有黑白屏，高亮需反转视频显示，因此图像显示类有一个 `highlight` 方法，其实现**只是调用 `reverse` 方法**。**方法名比实现还长，但这并不重要**，因为**意图与实现之间有着相当大的距离**。（由此作者接受了"函数名的长度不重要"的观念。）
> 5. **性能疑虑可以放下**：如今"由于函数调用影响性能"已非常罕见；**短函数常常能让编译器的优化功能运转更良好**（更容易被缓存）。遵循性能优化的一般指导方针：**不要过早担心性能**。
> 6. **小函数得有个好名字**，必须在命名上花心思。**大函数中代码顶上的那句注释，往往提示了一个好名字。**

> [!tip] 做法（逐步，原书为编号列表，抽取后编号丢失，此处按原文顺序编号）
> 1. **创造一个新函数，根据这个函数的意图来对它命名**（以它"**做什么**"来命名，而不是以它"**怎样做**"命名）。
>    - 如果想要提炼的代码非常简单（例如只是一个函数调用），**只要新函数的名称能够以更好的方式昭示代码意图，我还是会提炼它**；但**如果想不出一个更有意义的名称，这就是一个信号——可能我不应该提炼这块代码**。
>    - 不一定非得马上想出最好的名字，有时在提炼过程中好名字才会出现。
>    - 有时提炼后使用发现不合适，**再把它内联回去，这完全没问题**——只要学到了东西，时间就没白费。
> 2. **如果编程语言支持嵌套函数，就把新函数嵌套在源函数里**——这能减少后面需要处理的超出作用域的变量个数。稍后可以再用**搬移函数（198）**把它搬出去。
> 3. **将待提炼的代码从源函数复制到新建的目标函数中。**
> 4. **仔细检查提炼出的代码**，看看其中是否引用了**作用域限于源函数、在新函数中访问不到的变量**。若是，**以参数的形式将它们传递给新函数**。
>    - 如果新函数嵌套在源函数内部，就不存在变量作用域问题。
>    - 这些变量通常是**局部变量或者源函数的参数**；最通用的做法是**都作为参数传递**。**只要没在提炼部分对这些变量赋值，处理起来就没什么难度。**
>    - **如果某个变量是在提炼部分之外声明但只在提炼部分被使用，就把变量声明也搬移到提炼部分代码中去。**
>    - **如果变量按值传递给提炼部分又在提炼部分被赋值，就必须多加小心**：如果只有一个这样的变量，我会尝试**将提炼出的新函数变成一个查询（query），用其返回值给该变量赋值**。
>    - **如果在提炼部分被赋值的局部变量太多，最好先放弃提炼**——先使用**拆分变量（240）**或者**以查询取代临时变量（178）**简化变量使用情况，再考虑提炼。
> 5. **所有变量都处理完之后，编译。**（如果语言支持编译期检查，编译很有用——**编译器经常会帮你找到没有被恰当处理的变量**。）
> 6. **在源函数中，将被提炼代码段替换为对目标函数的调用。**
> 7. **测试。**
> 8. **查看其他代码是否有与被提炼的代码段相同或相似之处。**如果有，考虑使用**以函数调用取代内联代码（222）**令其调用提炼出的新函数。（有些重构工具直接支持这一步；不支持就快速搜索一下。）

#### 范例一：无局部变量（p169）

**重构前：**

```javascript
function printOwing(invoice) {
　let outstanding = 0;
　console.log("***********************");
　console.log("**** Customer Owes ****");
　console.log("***********************");
　// calculate outstanding
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　// record due date
　const today = Clock.today;
　invoice.dueDate = new Date(today.getFullYear(), today.getMonth(), today.getDate() + 30);
　//print details
　console.log(`name: ${invoice.customer}`);
　console.log(`amount: ${outstanding}`);
　console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

> [!note] `Clock.today` 是什么
> 这是一个 **Clock Wrapper[mf-cw]**，即**封装系统时钟调用的对象**。作者**尽量避免在代码中直接调用 `Date.now()` 这样的函数**，因为这会导致**测试行为不可预测**，以及**诊断故障时难以复现出错时的情况**。

**提炼"打印横幅"（剪切、粘贴、插入调用）：**

```javascript
function printOwing(invoice) {
　let outstanding = 0;
　printBanner();
　// calculate outstanding
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　// record due date
　const today = Clock.today;
　invoice.dueDate = new Date(today.getFullYear(), today.getMonth(), today.getDate() + 30);
　//print details
　console.log(`name: ${invoice.customer}`); 
　console.log(`amount: ${outstanding}`);
　console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
function printBanner() {
　console.log("***********************");
　console.log("**** Customer Owes ****");
　console.log("***********************");
}
```

**再提炼"打印详细信息"（嵌套函数，可直接访问外层变量）：**

```javascript
function printOwing(invoice) {
　let outstanding = 0;
　printBanner();
　// calculate outstanding
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　// record due date
　const today = Clock.today;
　invoice.dueDate = new Date(today.getFullYear(), today.getMonth(), today.getDate() + 30);
　printDetails();
　function printDetails() { 
　　console.log(`name: ${invoice.customer}`); 
　　console.log(`amount: ${outstanding}`);
　　console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

> [!warning] 语言不支持嵌套函数时
> 上面的例子把 `printDetails` **嵌套在 `printOwing` 内部**，这样前者能访问到后者内部定义的所有变量。**如果语言不支持嵌套函数，就必须提炼出顶层函数**，此时必须细心处理"**只存在于源函数作用域**"的变量——**包括源函数的参数以及源函数内部定义的临时变量**。

#### 范例二：有局部变量（p171）

- **最简单的情况**：被提炼代码段**只是读取**这些变量的值，并不修改它们 → **简单地将它们当作参数传给目标函数**。

```javascript
function printOwing(invoice) {
　let outstanding = 0;
　printBanner();
　// calculate outstanding
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　// record due date
　const today = Clock.today;
　invoice.dueDate = new Date(today.getFullYear(), today.getMonth(), today.getDate() + 30);
　printDetails(invoice, outstanding);
}
function printDetails(invoice, outstanding) {
　console.log(`name: ${invoice.customer}`);
　console.log(`amount: ${outstanding}`);
　console.log(`due: ${invoice.dueDate.toLocaleDateString()}`);
}
```

- **如果局部变量是一个数据结构（数组、记录、对象），而被提炼代码段又修改了这个结构中的数据**，也可以如法炮制（因为是改结构内部数据，不是改变量绑定）。

```javascript
function printOwing(invoice) {
　let outstanding = 0;
　printBanner();
　// calculate outstanding
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　recordDueDate(invoice);
　printDetails(invoice, outstanding);
}
function recordDueDate(invoice) {
　const today = Clock.today;
　invoice.dueDate = new Date(today.getFullYear(), today.getMonth(), today.getDate() + 30);
}
```

#### 范例三：对局部变量再赋值（p172）

> [!warning] 关键规则
> - **如果发现源函数的参数被赋值，应该马上使用拆分变量（240）将其变成临时变量。**
> - 被赋值的临时变量分两种情况：
>   1. **只在被提炼代码段中使用** → 把该临时变量的**声明移到被提炼代码段中**，一起提炼出去。若变量的初始化和使用离得远，可用**移动语句（223）** 把针对该变量的操作放到一起。
>   2. **被提炼代码段之外的代码也使用了这个变量** → **需要返回修改后的值**。

**逐步演示（起点）：**

```javascript
function printOwing(invoice) {
　let outstanding = 0;
　printBanner();
　// calculate outstanding
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　recordDueDate(invoice);
　printDetails(invoice, outstanding);
}
```

**第 1 步：把变量声明移动到使用处之前。**

```javascript
function printOwing(invoice) {
　printBanner();
　// calculate outstanding
　let outstanding = 0;
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　recordDueDate(invoice);
　printDetails(invoice, outstanding);
}
```

**第 2 步：把想要提炼的代码复制到目标函数中。**

```javascript
function printOwing(invoice) {
　printBanner();
　// calculate outstanding
　let outstanding = 0;
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　recordDueDate(invoice);
　printDetails(invoice, outstanding);
}
function calculateOutstanding(invoice) {
　let outstanding = 0;
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　return outstanding;
}
```

**第 3 步：修改原代码调用新函数，并把返回值存入原变量。**

> 由于 `outstanding` 的声明已被搬移到新函数中，**就不需要再将其作为参数传入**。它是提炼代码段中**唯一被重新赋值**的变量，所以**可以直接返回它**。
> 作者的 JS 环境编译期提供不了价值（"简直还不如文本编辑器的语法分析有用"），所以"编译"一步可跳过。

```javascript
function printOwing(invoice) {
　printBanner();
　let outstanding = calculateOutstanding(invoice);
　recordDueDate(invoice);
　printDetails(invoice, outstanding);
}
function calculateOutstanding(invoice) {
　let outstanding = 0;
　for (const o of invoice.orders) {
　　outstanding += o.amount;
　}
　return outstanding;
}
```

**第 4 步：修改返回值的名字使其符合编码风格，并把原变量声明成 `const`。**

```javascript
function printOwing(invoice) {
　printBanner();
　const outstanding = calculateOutstanding(invoice);
　recordDueDate(invoice);
　printDetails(invoice, outstanding);
}
function calculateOutstanding(invoice) {
　let result = 0;
　for (const o of invoice.orders) {
　　result += o.amount;
　}
　return result;
}
```

> [!question] 自测：如果需要返回的变量不止一个，怎么办？
> **最好的选择通常是：挑选另一块代码来提炼。** 作者**比较喜欢让每个函数只返回一个值**，所以会**安排多个函数用以返回多个值**。
> 如果真的有必要提炼一个函数并返回多个值，可以**构造并返回一个记录对象**——不过**通常更好的办法还是回过头来重新处理局部变量**，常用手法是**以查询取代临时变量（178）**和**拆分变量（240）**。

> [!tip] 关于"把提炼出的函数搬移到别的上下文"
> 作者偏好小步前进，**本能做法是先提炼成嵌套函数，再移入新上下文**。但麻烦在于**处理局部变量的困难无法提前发现，直到开始最后的搬移时才突然暴露**。所以：*即便可以先提炼成嵌套函数，或许也应该至少将目标函数放在源函数的同级，这样就能立即看出提炼的范围是否合理。*

---

### 6.2 内联函数（Inline Function）（p175）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 内联函数（Inline Method） |
| **反向重构** | 提炼函数（106） |
| **原书交叉引用页码** | 115 |

**速览：**

```javascript
// 重构前
function getRating(driver) {
　return moreThanFiveLateDeliveries(driver) ? 2 : 1;
}
function moreThanFiveLateDeliveries(driver) {
　return driver.numberOfLateDeliveries > 5;
}
// 重构后
function getRating(driver) {
　return (driver.numberOfLateDeliveries > 5) ? 2 : 1;
}
```

> [!note] 动机
> 1. 本书经常**以简短的函数表现动作意图**，使代码更清晰易读。但有时会遇到某些函数，**其内部代码和函数名称同样清晰易读**；也可能你重构了该函数的内部实现，**使其内容和其名称变得同样清晰** → **就应该去掉这个函数，直接使用其中的代码**。
>    - **"间接性可能带来帮助，但非必要的间接性总是让人不舒服。"**
> 2. **另一种使用场景**：手上有一群**组织不甚合理**的函数 → 可以**将它们都内联到一个大型函数中，再以我喜欢的方式重新提炼出小函数**。
> 3. **如果代码中有太多间接层**，使得系统中的所有函数**都似乎只是对另一个函数的简单委托**，造成我在委托动作之间晕头转向 → 通常使用内联函数。**"通过内联手法，我可以找出那些有用的间接层，同时将无用的间接层去除。"**

> [!tip] 做法（逐步）
> 1. **检查函数，确定它不具多态性。**（**如果该函数属于一个类，并且有子类继承了这个函数，那么就无法内联。**）
> 2. **找出这个函数的所有调用点。**
> 3. **将这个函数的所有调用点都替换为函数本体。**
> 4. **每次替换之后，执行测试。**（**不必一次完成整个内联操作**。如果某些调用点比较难以内联，**可以等到时机成熟后再来处理**。）
> 5. **删除该函数的定义。**

> [!warning] 复杂情况请放弃
> 对于**递归调用、多返回点、内联至另一个对象中而该对象并无访问函数**等复杂情况，作者可以写上好几页 —— **之所以不写，原因很简单：如果你遇到了这样的复杂情况，就不应该使用这个重构手法。**

#### 范例一：最简单情况（p176）

```javascript
// 前
function rating(aDriver) {
　return moreThanFiveLateDeliveries(aDriver) ? 2 : 1;
}
function moreThanFiveLateDeliveries(aDriver) { 
　return aDriver.numberOfLateDeliveries > 5;
}
// 后：把被调用函数的 return 语句复制出来，粘贴到调用处取代函数调用
function rating(aDriver) {
  return aDriver.numberOfLateDeliveries > 5 ? 2 : 1;
}
```

#### 范例二：形式参数名与调用处变量名不同（p177）

```javascript
// 前：形参叫 dvr，调用处变量叫 aDriver
function rating(aDriver) {
　return moreThanFiveLateDeliveries(aDriver) ? 2 : 1;
}
function moreThanFiveLateDeliveries(dvr) {
　return dvr.numberOfLateDeliveries > 5;
}
// 后：内联时需要做些微调
function rating(aDriver) {
  return aDriver.numberOfLateDeliveries > 5 ? 2 : 1;
}
```

#### 范例三：需要逐行搬移（p177）

```javascript
// 前
function reportLines(aCustomer) {
　const lines = [];
　gatherCustomerData(lines, aCustomer);
　return lines;
}
function gatherCustomerData(out, aCustomer) {
　out.push(["name", aCustomer.name]);
　out.push(["location", aCustomer.location]);
}
```

> [!note] 作者的两种做法
> 这段代码还不算麻烦，**大多数时候还是一步到位完成重构，只是需要做些调整**。
> **如果想更谨慎些，也可以每次搬移一行代码**——可以**首先对第一行代码使用搬移语句到调用者（217）**，作者这里还是用简单的"剪切-粘贴-调整"方式。

**中间态（只搬了第一行）：**

```javascript
function reportLines(aCustomer) {
　const lines = [];
　lines.push(["name", aCustomer.name]);
　gatherCustomerData(lines, aCustomer); 
　return lines;
}
function gatherCustomerData(out, aCustomer) {
　out.push(["name", aCustomer.name]); 
　out.push(["location", aCustomer.location]);
}
```

**完成态：**

```javascript
function reportLines(aCustomer) {
　const lines = [];
　lines.push(["name", aCustomer.name]);
　lines.push(["location", aCustomer.location]);
　return lines;
}
```

> [!note] 重点：始终小步前进
> 大多数时候由于平时写的函数都很小，内联函数**可以一步完成，顶多需要一点代码调整**。但如果遇到复杂情况，**我会每次内联一行代码**。
> 哪怕只是处理一行代码也可能遇到麻烦，那么就会使用更精细的**搬移语句到调用者（217）**，**将步子再拆细一点**。
> **"有时我会自信满满地快速完成重构，然后测试却失败了，这时我会回退到上一个能通过测试的版本，带着一点儿懊恼，以更小的步伐再次重构。"**

---

### 6.3 提炼变量（Extract Variable）（p179）

| 项 | 内容 |
| --- | --- |
| **曾用名** | **引入解释性变量（Introduce Explaining Variable）** |
| **反向重构** | 内联变量（123） |
| **原书交叉引用页码** | 119 |

**速览：**

```javascript
// 重构前
return order.quantity * order.itemPrice -
　Math.max(0, order.quantity - 500) * order.itemPrice * 0.05 +
　Math.min(order.quantity * order.itemPrice * 0.1, 100);
// 重构后
const basePrice = order.quantity * order.itemPrice;
const quantityDiscount = Math.max(0, order.quantity - 500) * order.itemPrice * 0.05;
const shipping = Math.min(basePrice * 0.1, 100);
return basePrice - quantityDiscount + shipping;
```

> [!note] 动机
> 1. **表达式有可能非常复杂而难以阅读**，局部变量可以帮助**将表达式分解为比较容易管理的形式**。面对一块复杂逻辑时，局部变量使我能**给其中的一部分命名**，从而更好地理解这部分逻辑要干什么。
> 2. **这样的变量在调试时也很方便**——它们给**调试器和打印语句提供了便利的抓手**。
> 3. **命名的上下文选择**：如果这个名字**只在当前函数中有意义** → 提炼变量是**不错的选择**；但如果这个变量名**在更宽的上下文中也有意义** → 考虑**将其暴露出来，通常以函数的形式**。（在更宽的范围可以访问到这个名字，就意味着**其他代码也可以用到这个表达式，而不用把它重写一遍**，这样能**减少重复**，并且能**更好地表达意图**。）
> 4. **"暴露得更宽"的坏处是需要额外的工作量**：
>    - 如果工作量很大 → **暂时搁下，稍后再用以查询取代临时变量（178）来处理**。
>    - 如果很简单 → **立即动手**。好例子：**如果我处理的这段代码属于一个类，对这个新的变量使用提炼函数（106）会很容易。**

> [!tip] 做法（逐步）
> 1. **确认要提炼的表达式没有副作用。**
> 2. **声明一个不可修改的变量**，把你想要提炼的表达式复制一份，**以该表达式的结果值给这个变量赋值**。
> 3. **用这个新变量取代原来的表达式。**
> 4. **测试。**
> 5. **如果该表达式出现了多次，请用这个新变量逐一替换，每次替换之后都要执行测试。**

#### 范例一：简单计算（逐步）（p180）

**起点：**

```javascript
function price(order) {
　//price is base price - quantity discount + shipping
　return order.quantity * order.itemPrice -
　　Math.max(0, order.quantity - 500) * order.itemPrice * 0.05 +
　　Math.min(order.quantity * order.itemPrice * 0.1, 100);
}
```

**提炼 `basePrice`（底价 = 数量 × 单价）：**

```javascript
function price(order) {
　//price is base price - quantity discount + shipping
　const basePrice = order.quantity * order.itemPrice;
　return order.quantity * order.itemPrice -
　　Math.max(0, order.quantity - 500) * order.itemPrice * 0.05 +
　　Math.min(order.quantity * order.itemPrice * 0.1, 100);
}
```

**用新变量取代原来的表达式（共出现 2 处，逐一替换）：**

```javascript
function price(order) {
　//price is base price - quantity discount + shipping
　const basePrice = order.quantity * order.itemPrice;
　return basePrice -
　　Math.max(0, order.quantity - 500) * order.itemPrice * 0.05 +
　　Math.min(order.quantity * order.itemPrice * 0.1, 100);
}
```

```javascript
function price(order) {
　//price is base price - quantity discount + shipping
　const basePrice = order.quantity * order.itemPrice;
　return basePrice -
　　Math.max(0, order.quantity - 500) * order.itemPrice * 0.05 +
　　Math.min(basePrice * 0.1, 100);
}
```

**再提炼 `quantityDiscount`（批发折扣）：**

```javascript
function price(order) {
　//price is base price - quantity discount + shipping
　const basePrice = order.quantity * order.itemPrice;
　const quantityDiscount = Math.max(0, order.quantity - 500) * order.itemPrice * 0.05;
　return basePrice -
　　quantityDiscount +
　　Math.min(basePrice * 0.1, 100);
}
```

**最后提炼 `shipping`（运费），并删掉注释（代码已能自我表达）：**

```javascript
function price(order) {
　const basePrice = order.quantity * order.itemPrice;
　const quantityDiscount = Math.max(0, order.quantity - 500) * order.itemPrice * 0.05;
　const shipping = Math.min(basePrice * 0.1, 100);
　return basePrice - quantityDiscount + shipping;
}
```

#### 范例二：在一个类中（提炼成方法而非变量）（p181）

**起点：**

```javascript
class Order {
　constructor(aRecord) {
　　this._data = aRecord;
　}
　get quantity() {return this._data.quantity;}
　get itemPrice() {return this._data.itemPrice;}
　get price() {
　　return this.quantity * this.itemPrice -
　　　Math.max(0, this.quantity - 500) * this.itemPrice * 0.05 +
　　　Math.min(this.quantity * this.itemPrice * 0.1, 100);
　}
}
```

**结果：因为这些变量名的概念适用于整个 `Order` 类，而不仅仅是"计算价格"的上下文，所以作者更愿意把它们提炼成方法。**

```javascript
class Order {
　constructor(aRecord) {
　　this._data = aRecord;
　}
　get quantity() {return this._data.quantity;}
　get itemPrice() {return this._data.itemPrice;}
　get price() {
　　return this.basePrice - this.quantityDiscount + this.shipping;
　}
　get basePrice()        {return this.quantity * this.itemPrice;}
　get quantityDiscount() {return Math.max(0, this.quantity - 500) * this.itemPrice * 0.05;}
　get shipping()         {return Math.min(this.basePrice * 0.1, 100);}
}
```

> [!note] 升华：对象的好处
> **"这是对象带来的一大好处：它们提供了合适的上下文，方便分享相关的逻辑和数据。"**
> 在如此简单的情况下好处还不太明显；**但在一个更大的类当中，如果能找出可以共用的行为，赋予它独立的概念抽象，给它起一个好名字，对于使用对象的人会很有帮助。**

### 6.4 内联变量（Inline Variable）（p183）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 内联临时变量（Inline Temp） |
| **反向重构** | 提炼变量（119） |
| **原书交叉引用页码** | 123 |

**速览：**

```javascript
// 重构前
let basePrice = anOrder.basePrice;
return (basePrice > 1000);
// 重构后
return anOrder.basePrice > 1000;
```

> [!note] 动机
> 在一个函数内部，**变量能给表达式提供有意义的名字，因此通常变量是好东西**。但：
> 1. **有时候，这个名字并不比表达式本身更具表现力。**
> 2. **还有些时候，变量可能会妨碍重构附近的代码。**
> 若果真如此，**就应该通过内联的手法消除变量**。

> [!tip] 做法（逐步）
> 1. **检查确认变量赋值语句的右侧表达式没有副作用。**
> 2. **如果变量没有被声明为不可修改，先将其变为不可修改，并执行测试。**（**这是为了确保该变量只被赋值一次。**）
> 3. **找到第一处使用该变量的地方，将其替换为直接使用赋值语句的右侧表达式。**
> 4. **测试。**
> 5. **重复前面两步，逐一替换其他所有使用该变量的地方。**
> 6. **删除该变量的声明点和赋值语句。**
> 7. **测试。**

> [!warning] 易错
> 第 2 步（先变成不可修改再测试）是**保障前提**：只有确保变量只被赋值一次，才能安全地把它内联掉。

---

### 6.5 改变函数声明（Change Function Declaration）（p185）

| 项 | 内容 |
| --- | --- |
| **别名** | **函数改名（Rename Function）** |
| **曾用名** | 函数改名（Rename Method） |
| **曾用名** | 添加参数（Add Parameter） |
| **曾用名** | 移除参数（Remove Parameter） |
| **别名** | 修改签名（Change Signature） |
| **原书交叉引用页码** | 124 |

**速览：**

```javascript
function circum(radius) {...}
function circumference(radius) {...}
```

> [!abstract] 动机（本章最重要的动机论述之一）
> 1. **函数是我们把程序拆分成小块的主要方式。函数声明则展现了如何将这些小块组合在一起工作——可以说，它们就是软件系统的关节。** 和任何构造体一样，**系统的好坏很大程度上取决于关节**。好的关节使添加新部件很容易；糟糕的关节则不断招致麻烦，难以看清软件行为，需求变化时难以找到合适的修改点。**"还好，软件是软的，我可以改变这些关节，只是要小心修改。"**
> 2. **最重要的元素当属函数的名字。** 好名字让人一眼看出用途而不必查看实现。**"我很少能第一次就把名字起对。"**
>    - **"就算这个名字有点迷惑人，还是放着别管吧——说到底，不过就是一个名字而已。"邪恶的混乱魔王就是这样引诱我的。为了拯救程序的灵魂，绝不能上了他的当。**
>    - **如果我看到一个函数的名字不对，一旦发现了更好的名字，就得尽快给函数改名。**
>    - **改进函数名字的好办法：先写一句注释描述这个函数的用途，再把这句注释变成函数的名字。**
> 3. **对于参数，道理一样。** 函数的参数列表阐述了函数如何与外部世界共处，它设置了一个上下文，**只有在这个上下文中我才能使用这个函数**。
>    - 例：一个把某人的电话号码转换成特定格式的函数，参数是"人（person）" → 就没法用来处理公司（company）的电话号码。**如果把参数由"人"改成"电话号码"，这段逻辑就能被更广泛地使用。**
>    - **修改参数列表不仅能增加函数的应用范围，还能改变连接一个模块所需的条件，从而去除不必要的耦合。** 上例中修改后，"处理电话号码格式"的模块**就无须了解"人"这个概念**。
>    - **"减少模块彼此之间的信息依赖，当我要做出修改时就能减轻我大脑的负担。"**
> 4. **如何选参数没有简单规则。** 例：判断支付是否逾期的函数，参数是"支付（payment）对象"还是"支付的到期日"？
>    - 用支付对象 → **与支付对象的接口耦合**，但好处是**可轻松访问其他属性**，当"逾期"逻辑变化时**不用修改所有调用处**——即**提高了该函数的封装度**。
>    - 作者的态度：**"对这道难题，唯一正确的答案是'没有正确答案'，而且答案还会随着时间变化。所以我发现掌握改变函数声明重构手法至关重要，这样当我想好代码中应该有哪些关节时，才能使代码随着我的理解而演进。"**
> 5. **改名场景的称呼约定**：如果只是用于改名，作者会称这个重构为**函数改名（Rename Function）**。**从做法的角度，不管是改名还是修改参数列表，做法都是一样的。**

> [!warning] 这是一个"有两套做法"的重构
> 作者说：本书大部分重构只展示一套做法，**改变函数声明是一个例外**。进行此重构时，**要先查看变更的范围，自问是否能一步到位地修改函数声明及其所有调用者**：
> - 可以 → **简单的做法**。
> - 不行（**调用者很多 / 修改不容易 / 要修改的是多态函数 / 对函数声明的修改比较复杂**）→ **迁移式做法**。

#### 做法 A：简单的做法（p187）

> 1. **如果想要移除一个参数，需要先确定函数体内没有使用该参数。**
> 2. **修改函数声明，使其成为你期望的状态。**
> 3. **找出所有使用旧的函数声明的地方，将它们改为使用新的函数声明。**
> 4. **测试。**

> [!tip] 小步原则
> **最好能把大的修改拆成小的步骤**——如果既想修改函数名又想添加参数，**最好分成两步来做**（先改名 → 测试 → 再加参数 → 再测试）。
> **"并且，不论何时，如果遇到了麻烦，请撤销修改，并改用迁移式做法。"**

#### 做法 B：迁移式做法（p187）

> 1. **如果有必要的话，先对函数体内部加以重构，使后面的提炼步骤易于开展。**
> 2. **使用提炼函数（106）将函数体提炼成一个新函数。**
>    - **如果你打算沿用旧函数的名字，可以先给新函数起一个易于搜索的临时名字。**
> 3. **如果提炼出的函数需要新增参数，用前面的简单做法添加即可。**
> 4. **测试。**
> 5. **对旧函数使用内联函数（115）。**
> 6. **如果新函数使用了临时的名字，再次使用改变函数声明（124）将其改回原来的名字。**
> 7. **测试。**

**多态与已发布 API 的额外处理：**

| 情况 | 处理 |
| --- | --- |
| **函数属于具有多态性的类** | 对于该函数的**每个实现版本**，都需要通过"提炼出一个新函数"的方式**添加一层间接**，并把旧函数的调用转发给新函数。**若多态性在类继承体系中体现 → 只需要在超类上转发**；**若各实现类没有共同超类 → 需要在每个实现类上做转发** |
| **已对外发布的 API** | 提炼出新函数之后**可以暂停重构，将原函数声明为"不推荐使用"（deprecated）**，给客户端一点时间转为使用新函数；**等有信心所有客户端都已迁移，再移除旧函数声明** |

#### 范例一：函数改名（简单做法）（p188）

```javascript
// 前：名字太过简略
function circum(radius) {
  return 2 * Math.PI * radius;
}
// 后：先改声明，再改所有调用处
function circumference(radius) {
  return 2 * Math.PI * radius;
}
```

> [!note] 找调用点的难度（重要经验）
> 在不同的编程语言环境中，"找到所有调用旧函数的地方"难度各异：
> - **静态类型 + 趁手的 IDE** → 最好的体验，**通常可以全自动完成函数改名，出错概率极低**。
> - **没有静态类型** → 需要多花工夫；**即便再好的搜索工具，也可能会找出很多同名但并非同一函数的地方**。

> [!warning] 简单做法的缺点（何时改用迁移式）
> **必须一次性修改所有调用者和函数声明**。只有不多的几处调用者、或者有可靠的自动化重构工具时才没问题。否则：
> - **调用者很多** → 棘手。
> - **函数名字不唯一** → 可能误改。例：想给 `Person` 类的 `changeAddress` 改名，但 `InsuranceAgreement` 类中也有同名函数且不想改后者。
> **"修改越是复杂，我就越不希望一步到位地完成。"** 若简单做法出错 → **回滚到上一个已知正确的状态，改用迁移式做法再来一遍**。

#### 范例二：函数改名（迁移式做法）（p189）

```javascript
// 起点
function circum(radius) {
  return 2 * Math.PI * radius;
}
// 第 1 步：对整个函数体使用提炼函数（106）
function circum(radius) {
  return circumference(radius);
}
function circumference(radius) {
  return 2 * Math.PI * radius;
}
// 第 2 步：测试通过后，对旧函数使用内联函数（115）——
// 找出所有调用旧函数的地方，改为调用新函数；每次修改后都可以测试，小步前进
```

> [!note] 适用于已发布 API
> 大多数重构手法只用于修改我有权修改的代码，**但这个重构同样适用于已发布 API**（使用这些 API 的代码我无权修改）。
> 创建出 `circumference` 之后**可以暂停重构**，将 `circum` 标记为 `deprecated`，**耐心等待客户端改用新函数，等他们改完再删除 `circum`**。
> **"即便永远也抵达不了'删除 circum 函数'这个快乐的终点，至少新代码有了一个更好的名字。"**

#### 范例三：添加参数（p189）

**起点（图书馆软件的 `Book` 类）：**

```javascript
class Book...
addReservation(customer) {
  this._reservations.push(customer);
}
```

需求：支持"高优先级预订"，需要给 `addReservation` **额外添加一个参数**标记进入普通队列还是优先队列。

**第 1 步：提炼出新函数，起一个容易搜索的临时名字 `zz_addReservation`。**

```javascript
class Book...
addReservation(customer) {
  this.zz_addReservation(customer);
}
zz_addReservation(customer) { 
  this._reservations.push(customer);
}
```

**第 2 步：在新函数声明中增加参数，并修改旧函数中的调用处（用简单做法完成这一步）。**

```javascript
class Book...
addReservation(customer) {
  this.zz_addReservation(customer, false);
}
zz_addReservation(customer, isPriority) {
  this._reservations.push(customer);
}
```

**第 3 步：在修改调用方之前，先应用引入断言（302），确保调用方一定会用到新参数。**

```javascript
class Book...
zz_addReservation(customer, isPriority) {
  assert(isPriority === true || isPriority === false);
  this._reservations.push(customer);
}
```

> [!note] 为什么要先加断言
> **现在，如果我在修改调用方时出了错、没有提供新参数，这个断言会帮我抓到错误**——"**以我过去的经验来看，比我更容易出错的程序员怕是不多**。"

**第 4 步：对源函数使用内联函数（115），使调用者转而使用新函数（每次只改一个调用者）；最后把新函数改回原来的名字。**

#### 范例四：把参数改为属性（p191）

**起点：**

```javascript
function inNewEngland(aCustomer) {
  return ["MA", "CT", "ME", "VT", "NH", "RI"].includes(aCustomer.address.state);
}
```

```javascript
调用方...
const newEnglanders = someCustomers.filter(c => inNewEngland(c));
```

目标：`inNewEngland` 只用到了顾客所在的州（state）这项信息，希望改成**接受州代码（state code）作为参数**，去掉对"顾客"概念的依赖。

**第 1 步：先用提炼变量（119）提炼出想要的新参数。**

```javascript
function inNewEngland(aCustomer) {
  const stateCode = aCustomer.address.state;
  return ["MA", "CT", "ME", "VT", "NH", "RI"].includes(stateCode);
}
```

**第 2 步：再用提炼函数（106）创建新函数（临时名字 `xxNEWinNewEngland`，好记且独特）。**

```javascript
function inNewEngland(aCustomer) {
  const stateCode = aCustomer.address.state;
  return xxNEWinNewEngland(stateCode);
}
function xxNEWinNewEngland(stateCode) {
  return ["MA", "CT", "ME", "VT", "NH", "RI"].includes(stateCode);
}
```

**第 3 步：在源函数中使用内联变量（123），把刚提炼出来的参数内联回去。**

```javascript
function inNewEngland(aCustomer) {
  return xxNEWinNewEngland(aCustomer.address.state);
}
```

**第 4 步：用内联函数（115）把旧函数内联到调用处（效果就是把旧调用处改为调用新函数，可每次改一个调用处）。**

```javascript
调用方...
const newEnglanders = someCustomers.filter(c => xxNEWinNewEngland(c.address.state));
```

**第 5 步：旧函数被内联完之后，再次使用改变函数声明，把新函数改回旧名字。**

```javascript
调用方...
const newEnglanders = someCustomers.filter(c => inNewEngland(c.address.state));
```

```javascript
顶层作用域...
function inNewEngland(stateCode) {
  return ["MA", "CT", "ME", "VT", "NH", "RI"].includes(stateCode);
}
```

> [!note] 与自动化重构工具的关系
> **自动化重构工具减少了迁移式做法的用武之地，同时也使迁移式做法更加高效。** 工具可以安全地处理相当复杂的改名、参数变更；**即便工具无法自动完成整个重构，还是可以更快、更安全地完成关键的提炼和内联步骤**，从而简化整个过程。

---

### 6.6 封装变量（Encapsulate Variable）（p194）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 自封装字段（Self-Encapsulate Field） |
| **曾用名** | 封装字段（Encapsulate Field） |
| **原书交叉引用页码** | 132 |

**速览：**

```javascript
// 重构前
let defaultOwner = {firstName: "Martin", lastName: "Fowler"};
// 重构后
let defaultOwnerData = {firstName: "Martin", lastName: "Fowler"};
export function defaultOwner()       {return defaultOwnerData;}
export function setDefaultOwner(arg) {defaultOwnerData = arg;}
```

> [!abstract] 动机（"为什么数据比函数难重构"）
> 1. **函数相对容易调整**，因为函数只有一种用法——调用。改名或搬移函数时，**总可以比较容易地保留旧函数作为转发函数**（旧代码调旧函数，旧函数再调新函数）。这种转发函数通常不会存在太久，但**的确能够简化重构过程**。
> 2. **数据就麻烦得多，因为没办法设计这样的转发机制。** 如果我把数据搬走，**就必须同时修改所有引用该数据的代码**，否则程序就不能运行。
>    - 可访问范围很小（如小函数内的临时变量）→ 不成问题。
>    - **可访问范围变大 → 重构难度随之增大，这也是"全局数据是大麻烦"的原因。**
> 3. **所以，想要搬移一处被广泛使用的数据，最好的办法往往是先以函数形式封装所有对该数据的访问** —— **把"重新组织数据"的困难任务转化为"重新组织函数"这个相对简单的任务。**
> 4. **封装数据的价值还不止于此**：
>    - 提供一个**清晰的观测点**，可由此**监控数据的变化和使用情况**；
>    - 可以**轻松添加数据被修改时的验证或后续逻辑**。
> 5. **作者的习惯**：**对于所有可变的数据，只要它的作用域超出单个函数，我就会将其封装起来，只允许通过函数访问。数据的作用域越大，封装就越重要。**
>    - 处理遗留代码时：**一旦需要修改或增加使用可变数据的代码，就借机把这份数据封装起来**，避免继续加重耦合一份已经广泛使用的数据。
> 6. **与"字段私有"原理相同**：面向对象强调对象数据应保持 private，背后是同样原理。**每当看见一个 public 字段，我就会考虑使用封装变量**（此时常被称为**封装字段**）缩小其可见范围。
>    - 更激进的观点认为即便在类内部也应通过访问函数使用字段，这种做法称为**"自封装"**。
>    - 作者态度：**大体而言自封装有点儿过度了——如果一个类大到需要将字段自封装起来的程度，那么首先应该考虑把这个类拆小。不过在分拆类之前，自封装字段倒是一个有用的步骤。**
> 7. **不可变数据更重要**：**"封装数据很重要，不过，不可变数据更重要。"** 如果数据不能修改，就根本不需要更新前的验证或逻辑钩子；**可以放心地复制数据而不用搬移原来的数据**——不用修改使用旧数据的代码，也不用担心有些代码获得过时失效的数据。**"不可变性是强大的代码防腐剂。"**

> [!tip] 做法（逐步）
> 1. **创建封装函数，在其中访问和更新变量值。**
> 2. **执行静态检查。**
> 3. **逐一修改使用该变量的代码，将其改为调用合适的封装函数。每次替换之后，执行测试。**
> 4. **限制变量的可见性。**
>    - **有时没办法阻止直接访问变量。若果真如此，可以试试将变量改名，再执行测试，找出仍在直接使用该变量的代码。**
> 5. **测试。**
> 6. **如果变量的值是一个记录，考虑使用封装记录（162）。**

#### 范例：封装全局变量（p195）

**起点：**

```javascript
let defaultOwner = {firstName: "Martin", lastName: "Fowler"};
```

**使用它的代码 / 更新它的代码：**

```javascript
spaceship.owner = defaultOwner;
defaultOwner = {firstName: "Rebecca", lastName: "Parsons"};
```

**第 1 步：定义读取和写入函数，做基础封装。**

```javascript
function getDefaultOwner() {return defaultOwner;}
function setDefaultOwner(arg) {defaultOwner = arg;}
```

**第 2 步：把引用处改为调用取值函数，把赋值处改为调用设值函数（每次替换后测试）。**

```javascript
spaceship.owner = getDefaultOwner();
setDefaultOwner({firstName: "Rebecca", lastName: "Parsons"});
```

**第 3 步：处理完之后限制可见性。** 用意有二：**一来检查是否遗漏引用，二来保证以后的代码也不会直接访问该变量**。在 JavaScript 中可以把变量和访问函数搬移到单独文件，**只导出访问函数**：

```javascript
defaultOwner.js...
let defaultOwner = {firstName: "Martin", lastName: "Fowler"}; 
export function getDefaultOwner()    {return defaultOwner;} 
export function setDefaultOwner(arg) {defaultOwner = arg;}
```

> [!tip] 无法限制访问时的替代手段
> 如果条件不允许限制对变量的访问 → **将变量改名，然后再次执行测试，检查是否仍有代码在直接使用该变量**。
> 这阻止不了未来的代码直接访问变量，不过**可以给变量起个有意义又难看的名字**（例如 `__privateOnly_defaultOwner`）**提醒后来的客户端**。

**第 4 步：作者不喜欢 `get` 前缀，于是给取值函数改名（并把底层变量改名为 `defaultOwnerData`）。**

```javascript
defaultOwner.js...
let defaultOwnerData = {firstName: "Martin", lastName: "Fowler"}; 
export function getdefaultOwner()      {return defaultOwnerData;} 
export function setDefaultOwner(arg) {defaultOwnerData = arg;}
```

> [!warning] 强烈反对的做法：重载取值/设值函数
> JavaScript 有一种惯例：**给取值函数和设值函数起同样的名字，根据有没有传入参数来区分**。作者把这种做法称为**"重载取值/设值函数"（Overloaded Getter Setter）[mf-orgs]**，并且**强烈反对这种做法**。
> 所以：**虽然我不喜欢 `get` 前缀，但我会保留 `set` 前缀。**

#### 封装值（更深一层的封装）（p197）

> [!warning] 基础封装的局限
> 前面的基本手法**只封装了对最外层数据的引用**——能控制对该数据结构的访问和重新赋值，**但并不能控制对结构内部数据项的修改**：

```javascript
const owner1 = defaultOwner(); 
assert.equal("Fowler", owner1.lastName, "when set"); 
const owner2 = defaultOwner();
owner2.lastName = "Parsons";
assert.equal("Parsons", owner1.lastName, "after change owner2"); // is this ok?
```

很多时候基础封装已经足够，但也有很多时候需要**不仅控制对变量引用的修改，还要控制对变量内容的修改**。两个办法：

**办法一：修改取值函数，使其返回该数据的一份副本（作者最喜欢的做法）。**

```javascript
defaultOwner.js...
let defaultOwnerData = {firstName: "Martin", lastName: "Fowler"};
export function defaultOwner()       {return Object.assign({}, defaultOwnerData);} 
export function setDefaultOwner(arg) {defaultOwnerData = arg;}
```

- **对于列表数据尤其常用这一招**：返回副本后，客户端可以随便修改，**但不会影响到共享的这份数据**。
- **小心**：有些代码可能希望能修改共享的数据。**若果真如此，我就只能依赖测试来发现问题了。**

**办法二：阻止对数据的修改，例如通过封装记录（162）。**

```javascript
let defaultOwnerData = {firstName: "Martin", lastName: "Fowler"};
export function defaultOwner()       {return new Person(defaultOwnerData);} 
export function setDefaultOwner(arg) {defaultOwnerData = arg;}
class Person { 
　constructor(data) {
　　this._lastName = data.lastName; 
　　this._firstName = data.firstName
　}
　get lastName() {return this._lastName;}
　get firstName() {return this._firstName;}
　// and so on for other properties
```

> 现在，如果客户端调用 `defaultOwner()` 获得数据、再尝试对其属性（`lastName`/`firstName`）重新赋值，**赋值不会产生任何效果**。

> [!note] 后续演进与总结
> - **"侦测和阻止修改数据结构内部的数据项"通常只是个临时处置。随后我可以去除这些修改逻辑，或者提供适当的修改函数。这些都处理完之后，我就可以修改取值函数，使其返回一份数据副本。**
> - **设值函数也可以返回一份副本**，取决于数据从哪儿来、是否需要保留对源数据的连接以便知悉源数据变化。**如果不需要这样一条连接，设值函数返回副本就有好处：可以防止因为源数据发生变化而造成的意外事故。**
> - **"很多时候可能没必要复制一份数据，不过多一次复制对性能的影响通常也都可以忽略不计。但是，如果不做复制，风险则是未来可能会陷入漫长而困难的调试排错过程。"**
> - **注意层级**：上面提到的副本、类封装等措施**只在数据记录结构中深入了一层**；想走得更深入需要更多层级的复制或封装。
> - **一言以蔽之：数据被使用得越广，就越是值得花精力给它一个体面的封装。**

---

### 6.7 变量改名（Rename Variable）（p199）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 137 |
| **注意** | 6.7 在语料中**没有"曾用名/反向重构"标注行**；且本节的步骤小节标题是**"机制"**而非"做法"（原文如此） |

**速览：**

```javascript
let a = height * width;
let area = height * width;
```

> [!note] 动机
> 1. **好的命名是整洁编程的核心。** 变量可以很好地解释一段程序在干什么——**如果变量名起得好的话**。
> 2. 我经常把名字起错：有时因为**想得不够仔细**，有时因为**对问题的理解加深了**，还有时因为**程序的用途随着用户的需求改变了**。
> 3. **使用范围越广，名字的好坏就越重要。**
>    - 只在一行的 lambda 表达式中使用的变量，**跟踪起来很容易**——这样的变量我经常**只用一个字母命名**（用途在上下文中很清晰）。**短函数的参数名也常常很简单。**
>    - 不过在 **JavaScript 这样的动态类型语言中，我喜欢把类型信息也放进名字里**（于是变量名可能叫 `aCustomer`）。
>    - **对于作用域超出一次函数调用的字段，则需要更用心命名。这是我最花心思的地方。**

> [!tip] 机制（逐步，原文标题即"机制"）
> 1. **如果变量被广泛使用，考虑运用封装变量（132）将其封装起来。**
> 2. **找出所有使用该变量的代码，逐一修改。**
>    - **如果在另一个代码库中使用了该变量，这就是一个"已发布变量"（published variable），此时不能进行这个重构。**
> 3. **如果变量值从不修改，可以将其复制到一个新名字之下，然后逐一修改使用代码，每次修改后执行测试。**
> 4. **测试。**

#### 范例（p200）

- **变量只作用于一个函数（临时变量或参数）** → **最简单，根本不需要范例**：找到所有引用，改过来，然后测试。
- **变量作用域不止于单个函数** → 各处都有使用：

```javascript
let tpHd = "untitled";
```

```javascript
// 有些地方读取
result += `<h1>${tpHd}</h1>`;
// 另一些地方更新
tpHd = obj['articleTitle'];
```

**通常的反应是运用封装变量（132）：**

```javascript
result += `<h1>${title()}</h1>`;
setTitle(obj['articleTitle']); 
　function title()       {return tpHd;}
　function setTitle(arg) {tpHd = arg;}
```

**然后就可以给变量改名：**

```javascript
let _title = "untitled";
function title()       {return _title;}
function setTitle(arg) {_title = arg;}
```

> [!note] 要不要把包装函数内联回去？
> 可以继续重构，**将包装函数内联回去，让所有调用者变回直接使用变量的状态**。**不过我很少这样做**——**"如果这个变量被广泛使用，以至于我感到需要先做封装才敢改名，那就有必要保持这个状态，将变量封装在函数后面。"**
> （如果我确实想内联，在重构过程中我会将取值函数命名为 `getTitle`，并且其中的变量名也不会以下划线开头。）

#### 给常量改名（p201）

> 如果我想改名的是一个**常量**（或者在客户端看来就像是常量的元素），**可以复制这个常量**，这样**既不需要封装，又可以逐步完成改名**。

```javascript
// 原
const cpyNm = "Acme Gooseberries";
// 第 1 步：复制这个常量
const companyName = "Acme Gooseberries"; 
const cpyNm = companyName;
// 第 2 步：逐一修改引用旧常量的代码，使其引用新的常量
// 第 3 步：全部修改完成后，删掉旧的常量
```

> [!tip] 顺序有讲究
> **我喜欢先声明新的常量名，然后把新常量复制给旧的名字。这样最后删除旧名字时会稍微容易一点，如果测试失败，再把旧常量放回来也稍微容易一点。**
> **这个做法不仅适用于常量，也同样适用于客户端只能读取的变量**（例如 JavaScript 模块中导出的变量）。

### 6.8 引入参数对象（Introduce Parameter Object）（p202）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 140 |

**速览：**

```javascript
// 重构前
function amountInvoiced(startDate, endDate) {...} 
function amountReceived(startDate, endDate) {...} 
function amountOverdue(startDate, endDate) {...}
// 重构后
function amountInvoiced(aDateRange) {...} 
function amountReceived(aDateRange) {...} 
function amountOverdue(aDateRange) {...}
```

> [!note] 动机
> 1. 我常会看见**一组数据项总是结伴同行，出没于一个又一个函数**——这样一组数据就是所谓的**数据泥团**，我喜欢代之以一个数据结构。
> 2. 将数据组织成结构是有价值的，因为：**①让数据项之间的关系变得明晰；②参数列表也能缩短；③经过重构之后，所有使用该数据结构的函数都会通过同样的名字来访问其中的元素，从而提升代码的一致性。**
> 3. **这项重构真正的意义在于，它会催生代码中更深层次的改变。** 一旦识别出新的数据结构，我就可以重组程序的行为来使用这些结构——**创建出函数来捕捉围绕这些数据的共用行为**（可能只是一组共用函数，也可能用一个类把数据结构与使用数据的函数组合起来）。
> 4. 这个过程会**改变代码的概念图景**，将这些数据结构**提升为新的抽象概念**，帮助我更好地理解问题域。**"果真如此，这个重构过程会产生惊人强大的效用——但如果不用引入参数对象开启这个过程，后面的一切都不会发生。"**

> [!tip] 做法（逐步）
> 1. **如果暂时还没有一个合适的数据结构，就创建一个。**
>    - **我倾向于使用类**，因为稍后把行为放进来会比较容易。**我通常会尽量确保这些新建的数据结构是值对象[mf-vo]。**
> 2. **测试。**
> 3. **使用改变函数声明（124）给原来的函数新增一个参数，类型是新建的数据结构。**
> 4. **测试。**
> 5. **调整所有调用者，传入新数据结构的适当实例。每修改一处，执行测试。**
> 6. **用新数据结构中的每项元素，逐一取代参数列表中与之对应的参数项，然后删除原来的参数。测试。**

#### 范例：温度读数范围（p203）

**数据：**

```javascript
const station = { name: "ZB1",
　　　　　　　　　readings: [
　　　　　　　　　　{temp: 47, time: "2016-11-10 09:10"},
　　　　　　　　　　{temp: 53, time: "2016-11-10 09:20"},
　　　　　　　　　　{temp: 58, time: "2016-11-10 09:30"},
　　　　　　　　　　{temp: 53, time: "2016-11-10 09:40"},
　　　　　　　　　　{temp: 51, time: "2016-11-10 09:50"},
　　　　　　　　　]
　　　　　　　　};
```

**原函数与调用方：**

```javascript
function readingsOutsideRange(station, min, max) { 
　return station.readings
　　.filter(r => r.temp < min || r.temp > max);
}
```

```javascript
调用方
alerts = readingsOutsideRange(station,
　　　　　　　　　　　　　　　operatingPlan.temperatureFloor, 
　　　　　　　　　　　　　　　operatingPlan.temperatureCeiling);
```

> [!note] 为什么这里需要引入参数对象
> 调用代码从另一个对象中**抽出两项数据，转手又把这一对数据传递**给 `readingsOutsideRange`。`operatingPlan` 用了另外的名字（`temperatureFloor`/`temperatureCeiling`）来表示温度范围的下限和上限，**与 `readingsOutsideRange` 中所用的名字不同**。**像这样用两项各不相干的数据来表示一个范围的情况并不少见，最好是将其组合成一个对象。**

**第 1 步：为要组合的数据声明一个类。**

```javascript
class NumberRange { 
　constructor(min, max) {
　　this._data = {min: min, max: max};
　}
　get min() {return this._data.min;} 
　get max() {return this._data.max;}
}
```

> [!note] 为什么是类而不是普通 JS 对象
> **我声明了一个类，而不是基本的 JavaScript 对象，因为这个重构通常只是一系列重构的起点，随后我会把行为搬移到新建的对象中。既然类更适合承载数据与行为的组合，我就直接从声明一个类开始。**
> **同时在这个新类中我不会提供任何更新数据的函数，因为我有可能将其处理成值对象（Value Object）[mf-vo]。在使用这个重构手法时，大多数情况下我都会创建值对象。**

**第 2 步：用改变函数声明（124）把新对象作为参数传入。**

```javascript
function readingsOutsideRange(station, min, max, range) { 
　return station.readings
　　.filter(r => r.temp < min || r.temp > max);
}
```

> 在 JavaScript 中此时不需要修改调用方代码，但**在其他语言中必须在调用处为新参数传入 `null`**：

```javascript
调用方
alerts = readingsOutsideRange(station,
　　　　　　　　　　　　　　　operatingPlan.temperatureFloor, 
　　　　　　　　　　　　　　　operatingPlan.temperatureCeiling, 
　　　　　　　　　　　　　　　null);
```

**第 3 步：挨个找到调用处，传入合适的温度范围（仍不改变行为，测试仍应通过）。**

```javascript
调用方
const range = new NumberRange(operatingPlan.temperatureFloor, operatingPlan.temperatureCeiling
);
alerts = readingsOutsideRange(station,
　　　　　　　　　　　　　　　operatingPlan.temperatureFloor, 
　　　　　　　　　　　　　　　operatingPlan.temperatureCeiling, 
　　　　　　　　　　　　　　　range);
```

**第 4 步：开始修改使用参数的代码（先从"最大值"开始，测试通过后再处理另一个）。**

```javascript
function readingsOutsideRange(station, min, max, range) { 
　return station.readings
　　.filter(r => r.temp < min || r.temp > range.max);
}
```

```javascript
function readingsOutsideRange(station, min, range) { 
　return station.readings
　　.filter(r => r.temp < range.min || r.temp > range.max);
}
```

**第 5 步（长征第一步之后）：把行为搬进"范围"类。**

```javascript
function readingsOutsideRange(station, range) { 
　return station.readings
　　.f ilter(r => !range.contains(r.temp));
}
```

```javascript
class NumberRange...
contains(arg) {return (arg >= this.min && arg <= this.max);}
```

> [!abstract] 升华：从"参数对象"到"真正的抽象"
> **一旦识别出"范围"这个概念，那么每当我在代码中发现"最大/最小值"这样一对数字时，我就会考虑是否可以将其改为使用"范围"类。**（例如马上就会考虑把 `operatingPlan` 类中的 `temperatureFloor` 和 `temperatureCeiling` 替换为 `temperatureRange`。）
> **在观察这些成对出现的数字如何被使用时，我会发现一些有用的行为，并将其搬移到"范围"类中，简化其使用方法。** 比如可能会先给这个类加上"基于数值判断相等性"的函数，**使其成为一个真正的值对象**。

---

### 6.9 函数组合成类（Combine Functions into Class）（p207）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 144 |

**速览：**

```javascript
// 重构前
function base(aReading) {...}
function taxableCharge(aReading) {...} 
function calculateBaseCharge(aReading) {...}
// 重构后
class Reading { 
  base() {...}
  taxableCharge() {...} 
  calculateBaseCharge() {...}
}
```

> [!note] 动机
> 1. **类在大多数现代编程语言中都是基本的构造**：它们把**数据与函数捆绑到同一个环境中**，将一部分数据与函数暴露给其他程序元素以便协作。**它们是面向对象语言的首要构造，在其他程序设计方法中也同样有用。**
> 2. **如果发现一组函数形影不离地操作同一块数据**（通常是将这块数据作为参数传递给函数），**我就认为，是时候组建一个类了。** 好处：
>    - 给这些函数**提供一个共用的环境**；
>    - 在对象内部调用这些函数**可以少传许多参数**，从而简化函数调用；
>    - **这样一个对象也可以更方便地传递给系统的其他部分。**
> 3. **除了组织已有函数，这个重构还给我们一个机会，去发现其他的计算逻辑，将它们也重构到新的类当中。**
> 4. **与函数组合成变换（149）的选择**：看程序整体的上下文。**使用类有一大好处：客户端可以修改对象的核心数据，通过计算得出的派生数据则会自动与核心数据保持一致。**
> 5. 类似的一组函数**也可以组合成一个嵌套函数**，但**我通常更倾向于类而非嵌套函数，因为后者测试起来比较困难**；**如果想对外暴露多个函数，也必须采用类的形式**。
> 6. 在有些语言中**类不是一等公民而函数则是**，可以用**"函数作为对象"（Function As Object）[mf-fao]** 的形式来实现这个重构。

> [!tip] 做法（逐步）
> 1. **运用封装记录（162）对多个函数共用的数据记录加以封装。**
>    - **如果多个函数共用的数据还未组织成记录结构，则先运用引入参数对象（140）将其组织成记录。**
> 2. **对于使用该记录结构的每个函数，运用搬移函数（198）将其移入新类。**
>    - **如果函数调用时传入的参数已经是新类的成员，则从参数列表中去除之。**
> 3. **用以处理该数据记录的逻辑可以用提炼函数（106）提炼出来，并移入新类。**

#### 范例：茶水供给设施的"读数"（p208）

> [!info] 背景（原文设定）
> 作者虚构了一种**向老百姓供给茶水的公共设施**。每个月软件读取茶水计量器的数据，得到类似这样的读数（reading）：

```javascript
reading = {customer: "ivan", quantity: 10, month: 5, year: 2017};
```

**客户端 1（计算基础费用）：**

```javascript
客户端1...
const aReading = acquireReading();
const baseCharge = baseRate(aReading.month, aReading.year) * aReading.quantity;
```

**客户端 2（计算应税费用——比基本费用少，因为政府认为每个市民都有权免税享受一定量的茶水）：**

```javascript
客户端2...
const aReading = acquireReading();
const base = (baseRate(aReading.month, aReading.year) * aReading.quantity); 
const taxableCharge = Math.max(0, base - taxThreshold(aReading.year));
```

**客户端 3（别人已经提炼过一次函数）：**

```javascript
客户端3...
const aReading = acquireReading();
const basicChargeAmount = calculateBaseCharge(aReading);
function calculateBaseCharge(aReading) {
  return baseRate(aReading.month, aReading.year) * aReading.quantity;
}
```

> [!note] 为什么要变成类
> 想把前两处客户端改为使用 `calculateBaseCharge`，**但这样一个顶层函数的问题在于：它通常位于一个文件中，读者不一定能想到来这里寻找它**。
> **我更愿意对代码多做些修改，让该函数与其处理的数据在空间上有更紧密的联系。为此目的，不妨把数据本身变成一个类。**

**第 1 步：运用封装记录（162）将记录变成类。**

```javascript
class Reading {
　constructor(data) {
　　this._customer = data.customer;
　　this._quantity = data.quantity;
　　this._month = data.month;
　　this._year = data.year;
　}
　get customer() {return this._customer;}
　get quantity() {return this._quantity;}
　get month()    {return this._month;}
　get year()     {return this._year;}
}
```

**第 2 步：用 Reading 类包装原始读数，再搬移 `calculateBaseCharge`。**

```javascript
客户端3...
const rawReading = acquireReading(); 
const aReading = new Reading(rawReading);
const basicChargeAmount = aReading.calculateBaseCharge;
```

```javascript
class Reading...
get calculateBaseCharge() {
  return baseRate(this.month, this.year) * this.quantity;
}
```

**第 3 步：搬移的同时顺便用函数改名（124）按自己喜欢的风格改名。**

```javascript
get baseCharge() {
  return baseRate(this.month, this.year) * this.quantity;
}
```

> [!note] 统一访问原则
> **用这个名字，Reading 类的客户端将不知道 `baseCharge` 究竟是一个字段还是推演计算出的值。这是好事，它符合"统一访问原则"（Uniform Access Principle）[mf-ua]。**

**第 4 步：修改客户端 1（不再重复计算基础费用，可顺手用内联变量（123）去掉 `baseCharge` 变量）。**

```javascript
客户端1...
const rawReading = acquireReading(); 
const aReading = new Reading(rawReading);
const baseCharge = aReading.baseCharge;
```

**第 5 步：修改客户端 2 使用 `baseCharge` 属性；再提炼并搬移"计算应税费用"的逻辑。**

```javascript
客户端2...
const rawReading = acquireReading(); 
const aReading = new Reading(rawReading);
const taxableCharge = Math.max(0, aReading.baseCharge - taxThreshold(aReading.year));
```

```javascript
function taxableChargeFn(aReading) {
  return Math.max(0, aReading.baseCharge - taxThreshold(aReading.year));
}
```

```javascript
class Reading...
get taxableCharge() {
  return Math.max(0, this.baseCharge - taxThreshold(this.year));
}
```

```javascript
客户端3...
const rawReading = acquireReading(); 
const aReading = new Reading(rawReading);
const taxableCharge = aReading.taxableCharge;
```

> [!note] 关于可变数据
> **由于所有派生数据都是在使用时计算得出的，所以对存储下来的读数进行修改也没问题。**
> **一般而论，我更倾向于使用不可变的数据；但很多时候我们必须得使用可变数据**（比如 **JavaScript 整个语言生态在设计时就没有考虑数据的不可变性**）。**如果数据确有可能被更新，那么用类将其封装起来会很有帮助。**

---

### 6.10 函数组合成变换（Combine Functions into Transform）（p213）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 149 |
| **第 2 版新增** | 与 6.9 互为替代方案，第 1 版无此手法 |

**速览：**

```javascript
// 重构前
function base(aReading) {...}
function taxableCharge(aReading) {...}
// 重构后
function enrichReading(argReading) {
  const aReading = _.cloneDeep(argReading);
  aReading.baseCharge = base(aReading);
  aReading.taxableCharge = taxableCharge(aReading);
  return aReading;
}
```

> [!note] 动机
> 1. 在软件中经常需要**把数据"喂"给一个程序，让它再计算出各种派生信息**。这些派生数值可能**在几个不同地方用到**，因此这些计算逻辑**也常会在用到派生数据的地方重复**。
> 2. **我更愿意把所有计算派生数据的逻辑收拢到一处**，这样**始终可以在固定的地方找到和更新这些逻辑，避免到处重复**。
> 3. 一个方式是采用**数据变换（transform）函数**：**接受源数据作为输入，计算出所有的派生数据，将派生数据以字段形式填入输出数据**。有了变换函数，**我就始终只需要到变换函数中去检查计算派生数据的逻辑**。
> 4. **与函数组合成类（144）的区别（关键！）**：
>    - 常根据代码库已有编程风格选择用哪个。
>    - **如果代码中会对源数据做更新，那么使用类要好得多**；**如果使用变换，派生数据会被存储在新生成的记录中，一旦源数据被修改，我就会遭遇数据不一致。**
> 5. **只用提炼函数（106）也能避免重复，但孤立存在的函数常常很难找到**——**只有把函数和它们操作的数据放在一起，用起来才方便**。引入变换（或者类）都是为了让相关的逻辑找起来方便。

> [!tip] 做法（逐步）
> 1. **创建一个变换函数，输入参数是需要变换的记录，并直接返回该记录的值。**
>    - **这一步通常需要对输入的记录做深复制（deep copy）。此时应该写个测试，确保变换不会修改原来的记录。**
> 2. **挑选一块逻辑，将其主体移入变换函数中，把结果作为字段添加到输出记录中。修改客户端代码，令其使用这个新字段。**
>    - **如果计算逻辑比较复杂，先用提炼函数（106）提炼之。**
> 3. **测试。**
> 4. **针对其他相关的计算逻辑，重复上述步骤。**

#### 范例（与 6.9 同一批"读数"数据，p214）

**第 1 步：创建变换函数，先只做复制（用 Lodash 的 `cloneDeep` 做深复制）。**

```javascript
function enrichReading(original) { 
  const result = _.cloneDeep(original); 
  return result;
}
```

> [!note] 命名习惯
> **这个变换函数返回的本质上仍是原来的对象，只是添加了更多的信息在上面。对于这种函数，我喜欢用"enrich"（增强）这个词来给它命名。如果它生成的是跟原来完全不同的对象，我就会用"transform"（变换）来命名它。**

**第 2 步：客户端先用上 `enrichReading`（尽管暂时什么都没做），再搬移计算逻辑。**

```javascript
客户端3...
const rawReading = acquireReading();
const aReading = enrichReading(rawReading);
const basicChargeAmount = calculateBaseCharge(aReading);
```

```javascript
function enrichReading(original) {
  const result = _.cloneDeep(original);
  result.baseCharge = calculateBaseCharge(result);
  return result;
}
```

> [!note] 可变性的取舍（原文明确表态）
> **在变换函数内部，我乐得直接修改结果对象，而不是每次都复制一个新对象。我喜欢不可变的数据，但在大部分编程语言中，保持数据完全不可变很困难。**
> **在程序模块的边界处，我做好了心理准备，多花些精力来支持不可变性。但在较小的范围内，我可以接受可变的数据。**
> **另外，我把这里用到的变量命名为 `aReading`，表示它是一个累积变量（accumulating variable）。这样当我把更多的逻辑搬移到变换函数 `enrichReading` 中时，这个变量名也仍然适用。**

**第 3 步：客户端改用增强后的字段；所有调用都改完后，把 `calculateBaseCharge` 内嵌到 `enrichReading` 中。**

```javascript
客户端3...
const rawReading = acquireReading();
const aReading = enrichReading(rawReading); 
const basicChargeAmount = aReading.baseCharge;
```

> [!warning] 陷阱与防御性测试
> **在编写 `enrichReading` 函数时，我让它返回了增强后的读数记录，这背后隐含的意思是原始的读数记录不会被修改。所以我最好为此加个测试。**

```javascript
it('check reading unchanged', function() {
  const baseReading = {customer: "ivan", quantity: 15, month: 5, year: 2017}; 
  const oracle = _.cloneDeep(baseReading);
  enrichReading(baseReading); 
  assert.deepEqual(baseReading, oracle);
});
```

**第 4 步：客户端 1 改用新字段（可考虑用内联变量（123）去掉 `baseCharge` 变量）。**

```javascript
客户端1...
const rawReading = acquireReading();
const aReading = enrichReading(rawReading);
const baseCharge = aReading.baseCharge;
```

**第 5 步：处理"计算应税费用"的逻辑——先用上变换函数，再改用新字段、内联变量，最后把计算逻辑搬进变换函数。**

```javascript
const rawReading = acquireReading();
const aReading = enrichReading(rawReading); 
const base = aReading.baseCharge;
const taxableCharge = Math.max(0, base - taxThreshold(aReading.year));
```

```javascript
const rawReading = acquireReading();
const aReading = enrichReading(rawReading);
const taxableCharge = Math.max(0, aReading.baseCharge - taxThreshold(aReading.year));
```

```javascript
function enrichReading(original) { 
  const result = _.cloneDeep(original);
  result.baseCharge = calculateBaseCharge(result);
  result.taxableCharge = Math.max(0, result.baseCharge - taxThreshold(result.year));
  return result;
}
```

```javascript
const rawReading = acquireReading();
const aReading = enrichReading(rawReading); 
const taxableCharge = aReading.taxableCharge;
```

> [!warning] 增强后记录的"大问题"（决定选型的关键）
> **增强后的读数记录有一个大问题：如果某个客户端修改了一项数据的值，会发生什么？** 比如说，如果某处代码修改了 `quantity` 字段的值，**就会导致数据不一致**。
> - **在 JavaScript 中，避免这种情况最好的办法是不要使用本重构手法，改用函数组合成类（144）。**
> - **如果编程语言支持不可变的数据结构，那么就没有这个问题了**，那样的语言中会更常用到变换。
> - **但即便编程语言不支持数据结构不可变，如果数据是在只读的上下文中被使用**（例如在网页上显示派生数据），**还是可以使用变换**。

---

### 6.11 拆分阶段（Split Phase）（p219）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 154 |

**速览：**

```javascript
// 重构前
const orderData = orderString.split(/\s+/);
const productPrice = priceList[orderData[0].split("-")[1]]; 
const orderPrice = parseInt(orderData[1]) * productPrice;
// 重构后
const orderRecord = parseOrder(order);
const orderPrice = price(orderRecord, priceList);
function parseOrder(aString) {
　const values = aString.split(/\s+/); 
　return ({
　　productID: values[0].split("-")[1], 
　　quantity: parseInt(values[1]),
　});
}
function price(order, priceList) {
　return order.quantity * priceList[order.productID];
}
```

> [!note] 动机
> 1. **每当看见一段代码在同时处理两件不同的事，我就想把它拆分成各自独立的模块**——这样到了需要修改时，**我就可以单独处理每个主题，而不必同时在脑子里考虑两个不同的主题**。如果运气好，**可能只需要修改其中一个模块，完全不用回忆起另一个模块的诸般细节**。
> 2. **最简洁的拆分方法之一，就是把一大段行为分成顺序执行的两个阶段。**
>    - 可能有一段处理逻辑，其**输入数据的格式不符合计算逻辑的要求**，所以得**先对输入数据做一番调整，使其便于处理**。
>    - 也可能是把数据处理逻辑**分成顺序执行的多个步骤，每个步骤负责的任务全然不同**。
> 3. **编译器是最典型的例子**：接受文本（源代码）→ 转换成可执行格式（目标码）。拆分成一系列阶段很有帮助：**首先对文本做词法分析，然后把 token 解析成语法树，然后再对语法树做几步转换（如优化），最后生成目标码。每一步都有边界明确的范围，我可以聚焦思考其中一步，而不用理解其他步骤的细节。**
> 4. **什么时候用**：在大型软件中阶段拆分很常见；**即便只有不大的一块代码，只要我发现了有益的将其拆分成多个阶段的机会，同样可以运用拆分阶段**。
>    - **最明显的线索**：**如果一块代码中出现了上下几段，各自使用不同的一组数据和函数**，将这些代码片段拆分成各自独立的模块，能更明确地标示出它们之间的差异。

> [!tip] 做法（逐步）
> 1. **将第二阶段的代码提炼成独立的函数。**
> 2. **测试。**
> 3. **引入一个中转数据结构，将其作为参数添加到提炼出的新函数的参数列表中。**
> 4. **测试。**
> 5. **逐一检查提炼出的"第二阶段函数"的每个参数。如果某个参数被第一阶段用到，就将其移入中转数据结构。每次搬移之后都要执行测试。**
>    - **有时第二阶段根本不应该使用某个参数。果真如此，就把使用该参数得到的结果全都提炼成中转数据结构的字段，然后用搬移语句到调用者（217）把使用该参数的代码行搬移到"第二阶段函数"之外。**
> 6. **对第一阶段的代码运用提炼函数（106），让提炼出的函数返回中转数据结构。**
>    - **也可以把第一阶段提炼成一个变换（transform）对象。**

#### 范例：计算订单价格（p220）

**起点（前两行算与商品相关的价格，后两行算配送成本）：**

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate;
　const shippingPerCase = (basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = quantity * shippingPerCase;
　const price = basePrice - discount + shippingCost; 
　return price;
}
```

> **"后续的修改可能还会使价格和配送的计算逻辑变复杂，但只要这两块逻辑相对独立，将这段代码拆分成两个阶段就是有价值的。"**

**第 1 步：提炼第二阶段（配送成本计算）。**

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate;
　const price = applyShipping(basePrice, shippingMethod, quantity, discount);
　return price;
}
function applyShipping(basePrice, shippingMethod, quantity, discount) {
　const shippingPerCase = (basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = quantity * shippingPerCase;
　const price = basePrice - discount + shippingCost; 
　return price;
}
```

> **"第二阶段需要的数据都以参数形式传入。在真实环境下，参数的数量可能会很多，但我对此并不担心，因为很快就会将这些参数消除掉。"**

**第 2 步：引入中转数据结构 `priceData`。**

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate;
　const priceData = {};
　const price = applyShipping(priceData, basePrice, shippingMethod, quantity, discount); 
　return price;
}
function applyShipping(priceData, basePrice, shippingMethod, quantity, discount) { 
　const shippingPerCase = (basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = quantity * shippingPerCase;
　const price = basePrice - discount + shippingCost; 
　return price;
}
```

**第 3 步：逐一检查参数，把"第一阶段用到"的搬进中转结构。**

- `basePrice`：**在第一阶段创建** → 移入中转结构，从参数列表去掉。
- `shippingMethod`：**第一阶段没有使用** → **保留原样**。
- `quantity`：**在第一阶段用到，但不是在那里创建的**，其实可以留在参数列表中 —— **但我更倾向于把尽可能多的参数搬移到中转数据结构中**。
- `discount`：如法炮制。

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate; 
　const priceData = {basePrice: basePrice};
　const price = applyShipping(priceData, basePrice, shippingMethod, quantity, discount); 
　return price;
}
function applyShipping(priceData, basePrice, shippingMethod, quantity, discount) { 
　const shippingPerCase = (priceData.basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = quantity * shippingPerCase;
　const price = priceData.basePrice - discount + shippingCost; 
　return price;
}
```

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate;
　const priceData = {basePrice: basePrice, quantity: quantity};
　const price = applyShipping(priceData, shippingMethod, quantity, discount); 
　return price;
}
function applyShipping(priceData, shippingMethod, quantity, discount) {
　const shippingPerCase = (priceData.basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = priceData.quantity * shippingPerCase;
　const price = priceData.basePrice - discount + shippingCost; 
　return price;
}
```

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate;
　const priceData = {basePrice: basePrice, quantity: quantity, discount:discount}; 
　const price = applyShipping(priceData, shippingMethod, discount);
　return price;
}
function applyShipping(priceData, shippingMethod, discount) {
　const shippingPerCase = (priceData.basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = priceData.quantity * shippingPerCase;
　const price = priceData.basePrice - priceData.discount + shippingCost; 
　return price;
}
```

**第 4 步：把第一阶段提炼成独立函数，令其返回中转数据。**

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const priceData = calculatePricingData(product, quantity); 
　const price = applyShipping(priceData, shippingMethod); 
　return price;
}
function calculatePricingData(product, quantity) {
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate;
　return {basePrice: basePrice, quantity: quantity, discount:discount};
}
function applyShipping(priceData, shippingMethod) {
　const shippingPerCase = (priceData.basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = priceData.quantity * shippingPerCase;
　const price = priceData.basePrice - priceData.discount + shippingCost; 
　return price;
}
```

**第 5 步：把两个函数中最后一个多余的 `const` 变量内联消除掉（作者的"洁癖"）。**

```javascript
function priceOrder(product, quantity, shippingMethod) { 
　const priceData = calculatePricingData(product, quantity); 
　return applyShipping(priceData, shippingMethod);
}
function calculatePricingData(product, quantity) { 
　const basePrice = product.basePrice * quantity;
　const discount = Math.max(quantity - product.discountThreshold, 0)
　　　　　* product.basePrice * product.discountRate;
　return {basePrice: basePrice, quantity: quantity, discount:discount};
}
function applyShipping(priceData, shippingMethod) {
　const shippingPerCase = (priceData.basePrice > shippingMethod.discountThreshold)
　　　　　? shippingMethod.discountedFee : shippingMethod.feePerCase; 
　const shippingCost = priceData.quantity * shippingPerCase;
　return priceData.basePrice - priceData.discount + shippingCost;
}
```

> [!question] 第 6 章自测
> 1. 提炼函数时，"想不出更有意义的名字"意味着什么？被赋值的局部变量太多时该怎么办？
> 2. 内联函数的前置检查是什么？为什么多态函数不能内联？
> 3. 提炼变量 vs 提炼成函数（以查询取代临时变量）的选择标准是什么？
> 4. 改变函数声明的两套做法分别何时用？迁移式做法的 7 步是什么？
> 5. 封装变量的"返回副本"与"封装记录"两个办法各解决什么问题？作者对"重载取值/设值函数"的态度？
> 6. 函数组合成类 vs 函数组合成变换：**唯一的关键区别**是什么？
> 7. 拆分阶段里，"中转数据结构"要解决什么问题？哪些参数应该搬进去、哪些不该？

---

## 第二篇 封装（第 7 章，p224）

> [!abstract] 第 7 章开篇（p224）
> **"分解模块时最重要的标准，也许就是识别出那些模块应该对外界隐藏的小秘密了[Parnas]。"**
> - **数据结构**无疑是最常见的一种秘密 → 用 **封装记录（162）** 或 **封装集合（170）** 隐藏细节。
> - 即便是**基本类型**的数据，也能通过 **以对象取代基本类型（174）** 进行封装——**"这样做后续所带来的巨大收益通常令人惊喜"**。
> - 另一项经常在重构时挡道的是**临时变量**：需要确保它们的计算次序正确，还得保证其他需要它们的地方能获得其值 → **以查询取代临时变量（178）** 可以帮上大忙，**特别是在分解一个过长的函数时**。
> - **类是为隐藏信息而生的。** 第 6 章已介绍**函数组合成类（144）**；此外一般的提炼/内联操作对类也适用 → **提炼类（182）** 和 **内联类（186）**。
> - 除了类的内部细节，用 **隐藏委托关系（189）** 隐藏类之间的关联关系通常也很有帮助；**但过多隐藏也会导致冗余的中间接口**，此时就需要它的反向重构 **移除中间人（192）**。

### 7.1 封装记录（Encapsulate Record）（p225）

| 项 | 内容 |
| --- | --- |
| **曾用名** | **以数据类取代记录（Replace Record with Data Class）** |
| **原书交叉引用页码** | 162 |

**速览：**

```javascript
// 重构前
organization = {name: "Acme Gooseberries", country: "GB"};
// 重构后
class Organization { 
　constructor(data) {
　　this._name = data.name; 
　　this._country = data.country;
　}
　get name()    {return this._name;} 
　set name(arg) {this._name = arg;}
　get country()    {return this._country;} 
　set country(arg) {this._country = arg;}
}
```

> [!abstract] 动机
> 1. 记录型结构是多数编程语言提供的常见特性：**能直观地组织起存在关联的数据**，让我可以把数据**作为有意义的单元传递**，而不仅是一堆数据的拼凑。
> 2. **但简单的记录型结构也有缺陷，最恼人的一点是：它强迫我清晰地区分"记录中存储的数据"和"通过计算得到的数据"。**
>    - 例：描述一个整数闭区间，可以用 `{start: 1, end: 5}`，或者 `{start: 1, length: 5}`（甚至 `{end: 5, length: 5}`）。**但不论如何存储，这 3 个值都是我想知道的**：区间的起点（start）、终点（end）、长度（length）。
> 3. **这就是对于可变数据，我总是更偏爱使用类对象而非记录的原因。**
>    - 对象可以**隐藏结构的细节**，仅为这 3 个值提供对应的方法；**该对象的用户不必追究存储的细节和计算的过程**。
>    - **这种封装还有助于字段的改名**：可以重新命名字段，**但同时提供新老字段名的访问方法**，这样可以**渐进地修改调用方，直到替换全部完成**。
> 4. **注意：偏爱对象是"对可变数据而言"。** 如果数据不可变，**大可直接将这 3 个值保存在记录里**，需要做数据变换时增加一个填充步骤即可；**重命名记录也一样简单，可以复制一个字段并逐步替换引用点**。
> 5. **记录型结构的两种类型**：
>    - ①**需要声明合法的字段名字**；
>    - ②**可以随便用任何字段名字**——常由语言库本身实现，通过类的形式提供，称为**散列（hash）、映射（map）、散列映射（hashmap）、字典（dictionary）或关联数组（associative array）** 等。
>    - 使用第 ② 类的**缺陷：一条记录上持有什么字段往往不够直观**（想知于是起点/终点还是起点/长度，只有查看创建点和使用点，别无他法）。若只在小范围使用问题不大，**但若使用范围变宽，"数据结构不直观"就会造成更多困扰**。
> 6. **嵌套结构同样值得封装**：程序中间常需要互相传递**嵌套的列表或散列映射结构**，这些数据后续常需序列化成 JSON 或 XML。**封装能帮我更好地应对结构变更或值修改**。

> [!tip] 做法（逐步）
> 1. **对持有记录的变量使用封装变量（132），将其封装到一个函数中。**
>    - **记得为这个函数取一个容易搜索的名字。**
> 2. **创建一个类，将记录包装起来，并将记录变量的值替换为该类的一个实例。然后在类上定义一个访问函数，用于返回原始的记录。修改封装变量的函数，令其使用这个访问函数。**
> 3. **测试。**
> 4. **新建一个函数，让它返回该类的对象，而非那条原始的记录。**
> 5. **对于该记录的每处使用点，将原先返回记录的函数调用替换为那个返回实例对象的函数调用。使用对象上的访问函数来获取数据的字段，如果该字段的访问函数还不存在，那就创建一个。每次更改之后运行测试。**
>    - **如果该记录比较复杂，例如是个嵌套结构，那么先重点关注客户端对数据的更新操作，对于读取操作可以考虑返回一个数据副本或只读的数据代理。**
> 6. **移除类对原始记录的访问函数，那个容易搜索的返回原始数据的函数也要一并删除。**
> 7. **测试。**
> 8. **如果记录中的字段本身也是复杂结构，考虑对其再次应用封装记录（162）或封装集合（170）手法。**

#### 范例：封装一条简单记录（p227）

**起点（程序中大量使用的常量）：**

```javascript
const organization = {name: "Acme Gooseberries", country: "GB"};
```

**读取与更新的地方：**

```javascript
result += `<h1>${organization.name}</h1>`;
organization.name = newName;
```

**第 1 步：先施展封装变量（132）——刻意取一个又丑又长、容易搜索的名字。**

```javascript
function getRawDataOfOrganization() {return organization;}
读取的例子...
result += `<h1>${getRawDataOfOrganization().name}</h1>`;
更新的例子...
getRawDataOfOrganization().name = newName;
```

> [!note] 为什么名字要"又丑又长"
> **这里施展的不全是标准的封装变量（132）手法，我刻意为设值函数取了一个又丑又长、容易搜索的名字，因为我有意不让它在这次重构中活得太久。**
> **"封装记录意味着，仅仅替换变量还不够，我还想控制它的使用方式。我可以用类来替换记录，从而达到这一目的。"**

**第 2 步：用类替换记录。**

```javascript
class Organization { 
  constructor(data) {
    this._data = data;
  }
}
顶层作用域
const organization = new Organization({name: "Acme Gooseberries", country: "GB"});
function getRawDataOfOrganization() {return organization._data;}
function getOrganization() {return organization;}
```

**第 3 步：把所有更新点替换为设值函数、所有读取点替换为取值函数。**

```javascript
class Organization...
set name(aString) {this._data.name = aString;}
客户端...
getOrganization().name = newName;
```

```javascript
class Organization...
get name() {return this._data.name;}
客户端...
result += `<h1>${getOrganization().name}</h1>`;
```

**第 4 步：完成替换后，"兑现之前的死亡威胁"，为那个名称丑陋的函数送终。**

```javascript
function getRawDataOfOrganization() {return organization._data;}
function getOrganization() {return organization;}
```

**第 5 步：把 `_data` 里的字段展开到对象中（作者倾向）。**

```javascript
class Organization { 
　constructor(data) {
　　this._name = data.name; 
　　this._country = data.country;
　}
　get name()    {return this._name;}
　set name(aString) {this._name = aString;} 
　get country()    {return this._country;}
　set country(aCountryCode) {this._country = aCountryCode;}
}
```

> [!note] 展开 vs 保留 `_data`
> **这样做有一个好处，能够使外界无须再引用原始的数据记录——直接持有原始的记录会破坏封装的完整性。**
> **但有时也可能不适合将对象展开到独立的字段里，此时我就会先将 `_data` 复制一份，再进行赋值。**

#### 范例：封装嵌套记录（p229）

**数据（一组顾客信息，保存在散列映射中，通过顾客 ID 索引）：**

```javascript
"1920": {
　name: "martin", 
　id: "1920",
　usages: { 
　　"2016": {
　　　"1": 50,
　　　"2": 55,
　　　// remaining months of the year
　　}, 
　　"2015": {
　　　"1": 70,
　　　"2": 63,
　　　// remaining months of the year
　　}
　}
},
"38673": {
　name: "neal",
　id: "38673",
　// more customers in a similar form
```

**更新与读取（可进到更深层级）：**

```javascript
更新的例子...
customerData[customerID].usages[year][month] = amount;
读取的例子...
function compareUsage (customerID, laterYear, month) {
　const later = customerData[customerID].usages[laterYear][month]; 
　const earlier = customerData[customerID].usages[laterYear - 1][month]; 
　return {laterAmount: later, change: later - earlier};
}
```

**第 1 步：仍是封装变量（132）。**

```javascript
function getRawDataOfCustomers() {return customerData;} 
function setRawDataOfCustomers(arg) {customerData = arg;}
更新的例子...
getRawDataOfCustomers()[customerID].usages[year][month] = amount;
读取的例子...
function compareUsage (customerID, laterYear, month) {
  const later = getRawDataOfCustomers()[customerID].usages[laterYear][month]; 
  const earlier = getRawDataOfCustomers()[customerID].usages[laterYear - 1][month]; 
  return {laterAmount: later, change: later - earlier};
}
```

**第 2 步：创建类容纳整个数据结构。**

```javascript
class CustomerData { 
  constructor(data) {
    this._data = data;
  }
}
```

```javascript
顶层作用域...
function getCustomerData() {return customerData;}
function getRawDataOfCustomers() {return customerData._data;}
function setRawDataOfCustomers(arg) {customerData = new CustomerData(arg);}
```

**第 3 步：最重要的是妥善处理好那些更新操作。**

> **"当我查看 `getRawDataOfCustomers` 的所有调用者时，总是特别关注那些对数据做修改的地方。"**

先用提炼函数（106）把层层深入的查找提炼成函数，再用搬移函数（198）搬进新的顾客数据类。

```javascript
更新的例子...
setUsage(customerID, year, month, amount);
顶层作用域...
function setUsage(customerID, year, month, amount) { 
  getRawDataOfCustomers()[customerID].usages[year][month] = amount;
}
```

```javascript
更新的例子...
getCustomerData().setUsage(customerID, year, month, amount);
class CustomerData...
setUsage(customerID, year, month, amount) { 
  this._data[customerID].usages[year][month] = amount;
}
```

> [!note] 核心原则
> **"封装大型的数据结构时，我会更多关注更新操作。凸显更新操作，并将它们集中到一处地方，是此次封装过程最重要的一部分。"**

**如何确认替换是否真正完成？——让 `getRawDataOfCustomers` 返回深复制副本。**

```javascript
顶层作用域...
function getCustomerData() {return customerData;}
function getRawDataOfCustomers() {return customerData.rawData;}
function setRawDataOfCustomers(arg) {customerData = new CustomerData(arg);}
class CustomerData...
get rawData() {
  return _.cloneDeep(this._data);
}
```

> **"如果测试覆盖足够全面，那么当我真的遗漏了一些更新点时，测试就会报错。"**（作者使用了 lodash 库辅助生成深复制的副本。）

> [!note] 另一个方式：只读数据代理
> **返回一份只读的数据代理**——如果客户端代码尝试修改对象的结构，**该数据代理就会抛出异常**。
> **这在有些编程语言中能轻易实现，但用 JavaScript 实现可就麻烦了**（作者留给读者作为练习）。
> **或者，我可以复制一份数据，递归冻结副本的每个字段，以此阻止对它的任何修改企图。**

**读取操作的三种选择：**

| 方案 | 做法 | 评价 |
| --- | --- | --- |
| **① 与设值函数同等待遇** | 把所有对数据的读取**提炼成函数并搬移到 `CustomerData` 类中** | **美妙之处**：为 `customerData` 提供了一份**清晰的 API 列表**，清楚描绘了该类的全部用途，**我只需阅读类的代码，就能知道数据的所有用法**。**缺点**：**会使代码量剧增**，特别是当对象有许多用途时 |
| **② 直接返回原始数据的副本** | 用前面写的 `rawData` 方法返回深复制副本 | 简单，但**复制巨大数据结构时代价颇高**（可能引发性能问题）；**还可能带来困惑**——客户端可能期望对该数据的修改会反映到原数据上。**若采用只读代理或冻结副本，就可以在此时提供一个有意义的错误信息** |
| **③ 循环应用封装记录** | 把顾客记录变成一个类，对 `usage` 字段应用**封装集合（170）** 并为它创建一个类；通过访问函数控制更新点，例如对 usage 对象应用**将引用对象改为值对象（252）** | **更可靠的控制粒度**，但**处理大型数据结构时异常繁复**；**如果更新点没那么多，大可不必这么做** |

```javascript
// 方案 ① 示例
class CustomerData...
usage(customerID, year, month) {
  return this._data[customerID].usages[year][month];
}
顶层作用域...
function compareUsage (customerID, laterYear, month) {
  const later = getCustomerData().usage(customerID, laterYear, month); 
  const earlier = getCustomerData().usage(customerID, laterYear - 1, month); 
  return {laterAmount: later, change: later - earlier};
}
```

```javascript
// 方案 ② 示例
class CustomerData...
get rawData() {
  return _.cloneDeep(this._data);
}
顶层作用域...
function compareUsage (customerID, laterYear, month) {
  const later = getCustomerData().rawData[customerID].usages[laterYear][month]; 
  const earlier = getCustomerData().rawData[customerID].usages[laterYear - 1][month]; 
  return {laterAmount: later, change: later - earlier};
}
```

> [!tip] 作者的务实建议
> **现代编程语言大多提供直观的语法，以支持从深层的列表和散列[mf-lh]结构中获得数据，因此直接把这样的数据结构给到客户端，也不失为一种选择。**
> **有时，合理混用取值函数和新对象可能更明智**：**即使用取值函数来封装数据的深层查找操作，但更新数据时则用对象来包装其结构**，而非直接操作未经封装的数据。
> （更多细节见作者文章 *"Refactoring Code to Load a Document"[mf-ref-doc]*。）

### 7.2 封装集合（Encapsulate Collection）（p235）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 170 |

**速览：**

```javascript
// 重构前
class Person {
  get courses() {return this._courses;}
  set courses(aList) {this._courses = aList;}
// 重构后
class Person {
  get courses() {return this._courses.slice();} 
  addCourse(aCourse) { ... } 
  removeCourse(aCourse) { ... }
```

> [!abstract] 动机
> 1. **我喜欢封装程序中的所有可变数据。** 这使我**很容易看清楚数据被修改的地点和修改方式**，这样当我需要更改数据结构时就非常方便。
> 2. **封装集合时人们常常犯一个错误：只对集合变量的访问进行了封装，但依然让取值函数返回集合本身。** 这使得**集合的成员变量可以直接被修改，而封装它的类则全然不知、无法介入**。
> 3. 为避免此种情况，**我会在类上提供一些修改集合的方法——通常是"添加"和"移除"方法**。这样就可使**对集合的修改必须经过类**，当程序演化变大时，**我依然能轻易找出修改点**。
> 4. **"只要团队拥有良好的习惯，就不会在模块以外修改集合，仅仅提供这些修改方法似乎也就足够。然而，依赖于别人的好习惯是不明智的，一个细小的疏忽就可能带来难以调试的 bug。更好的做法是，不要让集合的取值函数返回原始集合，这就避免了客户端的意外修改。"**

> [!note] 三种避免直接修改集合的方法（作者逐一评价）
> | 方法 | 做法 | 作者评价 |
> | --- | --- | --- |
> | **① 永远不直接返回集合的值** | 不直接使用集合的字段，而是通过定义类上的方法代替，比如把 `aCustomer.orders.size` 替换为 `aCustomer.numberOfOrders` | **我不同意这种做法。** 现代编程语言都提供了丰富的集合类和标准接口，能组合成很多有价值的用法（如**集合管道（Collection Pipeline）[mf-cp]**）。**使用特殊的类方法来处理这些场景，会增加许多额外代码，使集合操作容易组合的特性大打折扣** |
> | **② 只读代理 / 只读视图** | 以某种形式限制集合的访问权，只允许读操作。如 Java 中可返回集合的一个**只读代理**（读取允许，更改则**抛出异常**）；有些库把集合建立在迭代器或枚举对象的基础上 | 可行，语言支持时最省事 |
> | **③ 返回集合的副本**（**也许最常见的做法**） | 为集合提供取值函数，但**令其返回一个集合的副本**。即使有人修改了副本，被封装的集合也不会受影响 | **可能带来一些困惑**（对习惯于通过修改返回值来修改原集合的开发者），但**更多情况下开发者已习惯于取值函数返回副本**。**如果集合很大可能带来性能问题，好在多数列表都没有那么大**——性能优化基本守则（见 2.8 节）依然适用 |

> [!warning] 代理 vs 副本的关键区别
> **使用数据代理和数据复制的另一个区别是：对源数据的修改会反映到代理上，但不会反映到副本上。** 大多数时候影响不大，**因为通过此种方式访问的列表通常生命周期都不长**。

> [!tip] 最重要的一条
> **采用哪种方法并无定式，最重要的是在同一个代码库中做法要保持一致。** 我建议**只用一种方案**，这样每个人都能很快习惯它，并在每次调用集合的访问函数时**期望相同的行为**。

> [!tip] 做法（逐步）
> 1. **如果集合的引用尚未被封装起来，先用封装变量（132）封装它。**
> 2. **在类上添加用于"添加集合元素"和"移除集合元素"的函数。**
> 3. **如果存在对该集合的设值函数，尽可能先用移除设值函数（331）移除它。如果不能移除该设值函数，至少让它返回集合的一份副本。**
> 4. **执行静态检查。**
> 5. **查找集合的引用点。如果有调用者直接修改集合，令该处调用使用新的添加/移除元素的函数。每次修改后执行测试。**
> 6. **修改集合的取值函数，使其返回一份只读的数据，可以使用只读代理或数据副本。**
> 7. **测试。**

#### 范例：Person 与 Course（p236）

**起点：**

```javascript
class Person...
constructor (name) { 
  this._name = name; 
  this._courses = [];
}
get name() {return this._name;}
get courses() {return this._courses;}
set courses(aList) {this._courses = aList;}
class Course...
constructor(name, isAdvanced) { 
  this._name = name; 
  this._isAdvanced = isAdvanced;
}
get name() {return this._name;}
get isAdvanced() {return this._isAdvanced;}
```

**客户端使用课程集合获取信息：**

```javascript
numAdvancedCourses = aPerson.courses
  .f ilter(c => c.isAdvanced)
  .length
;
```

> [!warning] 封装不完整的典型
> 有些开发者可能觉得这个类已经得到了恰当的封装，毕竟**所有的字段都被访问函数保护到了**。但我要指出：**对课程列表的封装还不完整**。
> - 诚然，**对列表整体的任何更新操作，都能通过设值函数得到控制**：
>   ```javascript
>   客户端代码...
>   const basicCourseNames = readBasicCourseNames(filename);
>   aPerson.courses = basicCourseNames.map(name => new Course(name, false));
>   ```
> - **但客户端也可能发现，直接更新课程列表显然更容易**：
>   ```javascript
>   客户端代码...
>   for(const name of readBasicCourseNames(filename)) { 
>     aPerson.courses.push(new Course(name, false));
>   }
>   ```
> **这就破坏了封装性，因为以此种方式更新列表 Person 类根本无从得知。这里仅仅封装了字段引用，而未真正封装字段的内容。**

**第 1 步：为类添加"添加课程"和"移除课程"的方法。**

```javascript
class Person...
addCourse(aCourse) { 
  this._courses.push(aCourse);
}
removeCourse(aCourse, fnIfAbsent = () => {throw new RangeError();}) { 
  const index = this._courses.indexOf(aCourse);
  if (index === -1) fnIfAbsent();
  else this._courses.splice(index, 1);
}
```

> [!note] 移除不存在的元素怎么办
> **我可以耸耸肩装作没看见，也可以抛出错误。这里我默认让它抛出错误，但留给客户端一个自己处理的机会**（通过 `fnIfAbsent` 回调参数）。

**第 2 步：让直接修改集合值的地方改用新方法。**

```javascript
客户端代码...
for(const name of readBasicCourseNames(filename)) { 
  aPerson.addCourse(new Course(name, false));
}
```

**第 3 步：有了单独的添加和移除方法，`setCourse` 设值函数通常就没必要存在了 → 用移除设值函数（331）移除它。**

> **如果出于其他原因，必须提供一个设值方法作为 API，我至少要确保用一份副本给字段赋值，不去修改通过参数传入的集合。**

```javascript
class Person...
set courses(aList) {this._courses = aList.slice();}
```

**第 4 步：让取值函数返回一份副本，确保所有修改都通过正确的方法进行。**

```javascript
class Person...
get courses() {return this._courses.slice();}
```

> [!note] 作者的态度（复习金句）
> **"总的来讲，我觉得对集合保持适度的审慎是有益的，我宁愿多复制一份数据，也不愿去调试因意外修改集合招致的错误。"**
> **修改操作并不总是显而易见的**——比如**在 JavaScript 中原生的数组排序函数 `sort()` 就会修改原数组**，而在其他语言中默认都是为更改集合的操作返回一份副本。
> **任何负责管理集合的类都应该总是返回数据副本**，但我还养成了一个习惯：**只要我做的事看起来可能改变集合，我也会返回一个副本。**

---

### 7.3 以对象取代基本类型（Replace Primitive with Object）（p240）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 以对象取代数据值（Replace Data Value with Object） |
| **曾用名** | 以类取代类型码（Replace Type Code with Class） |
| **原书交叉引用页码** | 174 |

**速览：**

```javascript
// 重构前
orders.filter(o => "high" === o.priority
               || "rush" === o.priority);
// 重构后
orders.filter(o => o.priority.higherThan(new Priority("normal")))
```

> [!abstract] 动机
> 1. **开发初期，你往往决定以简单的数据项表示简单的情况**（比如使用数字或字符串等）。但随着开发的进行，**你可能会发现这些简单数据项不再那么简单了**。
>    - 例：一开始用一个字符串表示"电话号码"，随后它又需要**"格式化""抽取区号"**之类的特殊行为。**这类逻辑很快便会占领代码库，制造出许多重复代码，增加使用时的成本。**
> 2. **一旦我发现对某个数据的操作不仅仅局限于打印时，我就会为它创建一个新类。**
> 3. **一开始这个类也许只是简单包装一下简单类型的数据，不过只要类有了，日后添加的业务逻辑就有地可去了。**
>    - **"这些小小的封装值开始可能价值甚微，但只要悉心照料，它们很快便能成长为有用的工具。创建新类无须太大的工作量，但我发现它们往往对代码库有深远的影响。"**
>    - **"实际上，许多经验丰富的开发者认为，这是他们的工具箱里最实用的重构手法之一——尽管其价值常为新手程序员所低估。"**

> [!tip] 做法（逐步）
> 1. **如果变量尚未被封装起来，先使用封装变量（132）封装它。**
> 2. **为这个数据值创建一个简单的类。类的构造函数应该保存这个数据值，并为它提供一个取值函数。**
> 3. **执行静态检查。**
> 4. **修改第一步得到的设值函数，令其创建一个新类的对象并将其存入字段，如果有必要的话，同时修改字段的类型声明。**
> 5. **修改取值函数，令其调用新类的取值函数，并返回结果。**
> 6. **测试。**
> 7. **考虑对第一步得到的访问函数使用函数改名（124），以便更好反映其用途。**
> 8. **考虑应用将引用对象改为值对象（252）或将值对象改为引用对象（256），明确指出新对象的角色是值对象还是引用对象。**

#### 范例：订单优先级（p241）

**起点：**

```javascript
class Order...
constructor(data) { 
  this.priority = data.priority;
  // more initialization
```

```javascript
客户端...
highPriorityCount = orders.filter(o => "high" === o.priority
                                   || "rush" === o.priority)
                          .length;
```

**第 1 步：对数据值使用封装变量（132）——"无论何时，当我与一个数据值打交道时，第一件事一定是对它使用封装变量"。**

```javascript
class Order...
get priority()        {return this._priority;} 
set priority(aString) {this._priority = aString;}
```

> **现在构造函数中第一行初始化代码就会使用我刚刚创建的设值函数了。这使它成了一个自封装的字段，因此我暂可放任原来的引用点不理，先对字段进行处理。**

**第 2 步：为优先级字段创建一个简单的值类。**

```javascript
class Priority {
  constructor(value) {this._value = value;} 
  toString() {return this._value;}
}
```

> [!note] 为什么用 `toString()` 而不是 `value` 取值函数
> **这里的转换函数我更倾向于使用 `toString` 而不用取值函数（value）。对类的客户端而言，一个返回字符串描述的 API 应该更能传达"发生了数据转换"的信息，而使用取值函数取用一个字段就缺乏这方面的感觉。**

**第 3 步：修改访问函数，使其用上新类。**

```javascript
class Order...
get priority()        {return this._priority.toString();}
set priority(aString) {this._priority = new Priority(aString);}
```

**第 4 步：应用函数改名（124）——原取值函数返回的是字符串描述而非 Priority 对象，名字有误导。**

```javascript
class Order...
get priorityString() {return this._priority.toString();}
set priority(aString) {this._priority = new Priority(aString);}
```

```javascript
客户端...
highPriorityCount = orders.filter(o => "high" === o.priorityString
                                   || "rush" === o.priorityString)
                          .length;
```

> **这里设值函数的名字倒没有使我不满，因为函数的参数能够清晰地表达其意图。**

**第 5 步（正式手法之外）：添加直接返回 Priority 对象的取值函数，让客户端可以使用对象。**

```javascript
class Order...
get priority()        {return this._priority;}
get priorityString()  {return this._priority.toString();}
set priority(aString) {this._priority = new Priority(aString);}
```

```javascript
客户端...
highPriorityCount = orders.filter(o => "high" === o.priority.toString()
                                   || "rush" === o.priority.toString())
                          .length;
```

**第 6 步：让 Priority 类的构造函数支持幂等——传入 Priority 实例时直接返回它。**

```javascript
class Priority...
constructor(value) {
  if (value instanceof Priority) return value;
  this._value = value;
}
```

**第 7 步：让 Priority 类容纳更多业务行为（校验 + 比较逻辑）。**

```javascript
class Priority...
constructor(value) {
  if (value instanceof Priority) return value; 
  if (Priority.legalValues().includes(value))
    this._value = value; 
  else
    throw new Error(`<${value}> is invalid for Priority`);
}
toString() {return this._value;}
get _index() {return Priority.legalValues().findIndex(s => s === this._value);} 
static legalValues() {return ['low', 'normal', 'high', 'rush'];}
equals(other) {return this._index === other._index;} 
higherThan(other) {return this._index > other._index;} 
lowerThan(other) {return this._index < other._index;}
```

> [!note] 值对象的确认
> **修改的过程中，我发觉它实际上已经担负起值对象（value object）的角色，因此我又为它添加了一个 `equals` 方法，并确保它的值不可修改。**

**最终客户端代码：**

```javascript
客户端...
highPriorityCount = orders.filter(o => o.priority.higherThan(new Priority("normal")))
                          .length;
```

---

### 7.4 以查询取代临时变量（Replace Temp with Query）（p245）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 178 |

**速览：**

```javascript
// 重构前
const basePrice = this._quantity * this._itemPrice; 
if (basePrice > 1000)
  return basePrice * 0.95; 
else
  return basePrice * 0.98;
// 重构后
get basePrice() {this._quantity * this._itemPrice;}
...
if (this.basePrice > 1000) 
  return this.basePrice * 0.95;
else
  return this.basePrice * 0.98;
```

> [!note] 动机
> 1. 临时变量的一个作用是**保存某段代码的返回值，以便在函数的后面部分使用它**。它**既能解释含义，还能避免重复计算**。但**尽管使用变量很方便，很多时候还是值得更进一步，将它们抽取成函数**。
> 2. **如果我正在分解一个冗长的函数**，那么**将变量抽取到函数里能使函数的分解过程更简单**——因为**我就不再需要将变量作为参数传递给提炼出来的小函数**。
> 3. **将变量的计算逻辑放到函数中，也有助于在提炼得到的函数与原函数之间设立清晰的边界**，这能帮我**发现并避免难缠的依赖及副作用**。
> 4. **改用函数还能避免重复**：每当我在不同的地方看见同一段变量的计算逻辑，我就会想方设法将它们挪到同一个函数里。
> 5. **这项重构手法在类中施展效果最好**，因为**类为待提炼函数提供了一个共同的上下文**。
>    - **如果不是在类中**，我很可能会在顶层函数中拥有过多参数，**这将冲淡提炼函数所能带来的诸多好处**。
>    - **使用嵌套的小函数可以避免这个问题，但又限制了我在相关函数间分享逻辑的能力。**

> [!warning] 适用范围（重要限制）
> **以查询取代临时变量（178）只适用于处理某些类型的临时变量：那些只被计算一次且之后不再被修改的变量。**
> - 最简单的情况：这个临时变量**只被赋值一次**。
> - 但在更复杂的代码片段里，**变量也可能被多次赋值**——此时应该**将这些计算代码一并提炼到查询函数中**。
> - **待提炼的逻辑多次计算同样的变量时，应该能得到相同的结果。**
> - **因此，对于那些做快照用途的临时变量（从变量名往往可见端倪，比如 `oldAddress` 这样的名字），就不能使用本手法。**

> [!tip] 做法（逐步）
> 1. **检查变量在使用前是否已经完全计算完毕，检查计算它的那段代码是否每次都能得到一样的值。**
> 2. **如果变量目前不是只读的，但是可以改造成只读变量，那就先改造它。**
> 3. **测试。**
> 4. **将为变量赋值的代码段提炼成函数。**
>    - **如果变量和函数不能使用同样的名字，那么先为函数取个临时的名字。**
> 5. **确保待提炼函数没有副作用。若有，先应用将查询函数和修改函数分离（306）手法隔离副作用。**
> 6. **测试。**
> 7. **应用内联变量（123）手法移除临时变量。**

#### 范例：Order 类（p246）

**起点：**

```javascript
class Order...
  constructor(quantity, item) { 
    this._quantity = quantity; 
    this._item = item;
  }
  get price() {
    var basePrice = this._quantity * this._item.price; 
    var discountFactor = 0.98;
    if (basePrice > 1000) discountFactor -= 0.03; 
    return basePrice * discountFactor;
  }
}
```

**第 1 步：先把 `basePrice` 声明成 `const` 并运行测试。**

```javascript
class Order...
　constructor(quantity, item) { 
　　this._quantity = quantity; 
　　this._item = item;
　}
　get price() {
　　const basePrice = this._quantity * this._item.price; 
　　var discountFactor = 0.98;
　　if (basePrice > 1000) discountFactor -= 0.03; 
　　return basePrice * discountFactor;
　}
}
```

> **"这可以很好地防止我遗漏了对变量的其他赋值点——对于这么个小函数是不太可能的，但当我处理更大的函数时就不一定了。"**

**第 2 步：把赋值操作的右边提炼成一个取值函数。**

```javascript
class Order...
get price() {
　const basePrice = this.basePrice;
　var discountFactor = 0.98;
　if (basePrice > 1000) discountFactor -= 0.03; 
　return basePrice * discountFactor;
}
　get basePrice() {
　　return this._quantity * this._item.price;
　}
```

**第 3 步：测试，然后应用内联变量（123）。**

```javascript
class Order...
get price() {
　const basePrice = this.basePrice;
　var discountFactor = 0.98;
　if (this.basePrice > 1000) discountFactor -= 0.03; 
　return this.basePrice * discountFactor;
}
```

**第 4 步：对 `discountFactor` 重复同样步骤——先应用提炼函数（106）。**

```javascript
class Order...
get price() {
　const discountFactor = this.discountFactor;
　return this.basePrice * discountFactor;
}
　get discountFactor() {
　　var discountFactor = 0.98;
　　if (this.basePrice > 1000) discountFactor -= 0.03; 
　　return discountFactor;
}
```

> **这里我需要将对 `discountFactor` 的两处赋值一起搬移到新提炼的函数中，之后就可以将原变量一起声明为 `const`。**

**第 5 步：内联变量。**

```javascript
get price() {
  return this.basePrice * this.discountFactor;
}
```

### 7.5 提炼类（Extract Class）（p249）

| 项 | 内容 |
| --- | --- |
| **反向重构** | 内联类（186）→ 见 7.6 |
| **原书交叉引用页码** | 182 |

**速览：**

```javascript
// 重构前
class Person {
　get officeAreaCode() {return this._officeAreaCode;} 
　get officeNumber()   {return this._officeNumber;}
// 重构后
class Person {
　get officeAreaCode() {return this._telephoneNumber.areaCode;} 
　get officeNumber()   {return this._telephoneNumber.number;}
}
class TelephoneNumber {
　get areaCode() {return this._areaCode;} 
　get number()   {return this._number;}
}
```

> [!note] 动机
> 1. **"一个类应该是一个清晰的抽象，只处理一些明确的责任"** ——但实际工作中**类会不断成长扩展**：**你会在这儿加入一些功能，在那儿加入一些数据**。给某个类添加一项新责任时，**你会觉得不值得为这项责任分离出一个独立的类**。于是随着责任不断增加，**这个类会变得过分复杂。很快，你的类就会变成一团乱麻。**
> 2. 设想你有一个**维护大量函数和数据的类**——这样的类往往**因为太大而不易理解**。此时需要考虑**哪些部分可以分离出去**。
>    - **如果某些数据和某些函数总是一起出现，某些数据经常同时变化甚至彼此相依，这就表示你应该将它们分离出去。**
>    - **一个有用的测试：问你自己，如果你搬移了某些字段和函数，会发生什么事？其他字段和函数是否因此变得无意义？**
> 3. **另一个往往在开发后期出现的信号——类的子类化方式**：
>    - **如果你发现子类化只影响类的部分特性**；
>    - **或如果你发现某些特性需要以一种方式来子类化，某些特性则需要以另一种方式子类化**；
>    - **这就意味着你需要分解原来的类。**

> [!tip] 做法（逐步）
> 1. **决定如何分解类所负的责任。**
> 2. **创建一个新的类，用以表现从旧类中分离出来的责任。**
>    - **如果旧类剩下的责任与旧类的名称不符，为旧类改名。**
> 3. **构造旧类时创建一个新类的实例，建立"从旧类访问新类"的连接关系。**
> 4. **对于你想搬移的每一个字段，运用搬移字段（207）搬移之。每次更改后运行测试。**
> 5. **使用搬移函数（198）将必要函数搬移到新类。先搬移较低层函数（也就是"被其他函数调用"多于"调用其他函数"者）。每次更改后运行测试。**
> 6. **检查两个类的接口，去掉不再需要的函数，必要时为函数重新取一个适合新环境的名字。**
> 7. **决定是否公开新的类。如果确实需要，考虑对新类应用将引用对象改为值对象（252）使其成为一个值对象。**

#### 范例：从 Person 中提炼 TelephoneNumber（p250）

**起点：**

```javascript
class Person...
get name() 　 {return this._name;} 
set name(arg) {this._name = arg;}
get telephoneNumber() {return `(${this.officeAreaCode}) ${this.officeNumber}`;} 
get officeAreaCode() 　　{return this._officeAreaCode;}
set officeAreaCode(arg)　{this._officeAreaCode = arg;} 
get officeNumber() {return this._officeNumber;}
set officeNumber(arg) {this._officeNumber = arg;}
```

**第 1 步：定义一个空的 `TelephoneNumber` 类。**

```javascript
class TelephoneNumber {
}
```

**第 2 步：在构造 `Person` 类时创建 `TelephoneNumber` 实例。**

```javascript
class Person...
constructor() {
  this._telephoneNumber = new TelephoneNumber();
}
```

**第 3 步：用搬移字段（207）逐个搬移字段（每次搬完运行测试）。**

```javascript
class TelephoneNumber...
get officeAreaCode()    {return this._officeAreaCode;} 
set officeAreaCode(arg) {this._officeAreaCode = arg;}
class Person...
get officeAreaCode()    {return this._telephoneNumber.officeAreaCode;} 
set officeAreaCode(arg) {this._telephoneNumber.officeAreaCode = arg;}
```

```javascript
class TelephoneNumber...
get officeNumber() {return this._officeNumber;} 
set officeNumber(arg) {this._officeNumber = arg;}
class Person...
get officeNumber() {return this._telephoneNumber.officeNumber;} 
set officeNumber(arg) {this._telephoneNumber.officeNumber = arg;}
```

**第 4 步：搬移对电话号码的取值函数。**

```javascript
class TelephoneNumber...
get telephoneNumber() {return `(${this.officeAreaCode}) ${this.officeNumber}`;}
class Person...
get telephoneNumber() {return this._telephoneNumber.telephoneNumber;}
```

**第 5 步：清理——"电话号码"显然不该拥有"办公室"（office）的概念，因此重命名。**

```javascript
class TelephoneNumber...
get areaCode()    {return this._areaCode;} 
set areaCode(arg) {this._areaCode = arg;}
get number()    {return this._number;} 
set number(arg) {this._number = arg;}
class Person...
get officeAreaCode()    {return this._telephoneNumber.areaCode;} 
set officeAreaCode(arg) {this._telephoneNumber.areaCode = arg;} 
get officeNumber()    {return this._telephoneNumber.number;} 
set officeNumber(arg) {this._telephoneNumber.number = arg;}
```

**第 6 步：`TelephoneNumber` 类上有一个对自己（telephone number）的取值函数也没什么道理 → 应用函数改名（124）。**

```javascript
class TelephoneNumber...
toString() {return `(${this.areaCode}) ${this.number}`;}
class Person...
get telephoneNumber() {return this._telephoneNumber.toString();}
```

> [!note] 后续：把新类暴露给更多客户端
> **"电话号码"对象一般还具有复用价值**，因此我考虑将新提炼的类暴露给更多的客户端。需要访问 `TelephoneNumber` 对象时，**只须把 Person 类中那些 office 开头的访问函数搬移过来并略作修改即可**。
> **但这样 `TelephoneNumber` 就更像一个值对象（Value Object）[mf-vo]了，因此我会先对它使用将引用对象改为值对象（252）**（那个重构手法所用的范例，**正是基于本章电话号码例子的延续** → 见 9.4）。

---

### 7.6 内联类（Inline Class）（p254）

| 项 | 内容 |
| --- | --- |
| **反向重构** | 提炼类（182）→ 见 7.5 |
| **原书交叉引用页码** | 186 |

**速览：**

```javascript
// 重构前
class Person {
　get officeAreaCode() {return this._telephoneNumber.areaCode;} 
　get officeNumber() 　{return this._telephoneNumber.number;}
}
class TelephoneNumber {
　get areaCode() {return this._areaCode;} 
　get number() {return this._number;}
}
// 重构后
class Person {
　get officeAreaCode() {return this._officeAreaCode;} 
　get officeNumber()　 {return this._officeNumber;}
```

> [!note] 动机
> 1. **内联类正好与提炼类（182）相反。如果一个类不再承担足够责任，不再有单独存在的理由**（**这通常是因为此前的重构动作移走了这个类的责任**），我就会**挑选这一"萎缩类"的最频繁用户（也是一个类），以本手法将"萎缩类"塞进另一个类中**。
> 2. **另一个场景**：手头有两个类，想**重新安排它们肩负的职责**，并让它们产生关联。这时我发现**先用本手法将它们内联成一个类，再用提炼类（182）去分离其职责会更加简单**。
>    - **"这是重新组织代码时常用的做法：有时把相关元素一口气搬移到位更简单，但有时先用内联手法合并各自的上下文，再使用提炼手法再次分离它们会更合适。"**

> [!tip] 做法（逐步）
> 1. **对于待内联类（源类）中的所有 public 函数，在目标类上创建一个对应的函数，新创建的所有函数应该直接委托至源类。**
> 2. **修改源类 public 方法的所有引用点，令它们调用目标类对应的委托方法。每次更改后运行测试。**
> 3. **将源类中的函数与数据全部搬移到目标类，每次修改之后进行测试，直到源类变成空壳为止。**
> 4. **删除源类，为它举行一个简单的"丧礼"。**

#### 范例：把 TrackingInformation 内联进 Shipment（p255）

**起点：**

```javascript
class TrackingInformation {
　get shippingCompany()    {return this._shippingCompany;} 
　set shippingCompany(arg) {this._shippingCompany = arg;} 
　get trackingNumber()    {return this._trackingNumber;} 
　set trackingNumber(arg) {this._trackingNumber = arg;} 
　get display()            {
　　return `${this.shippingCompany}: ${this.trackingNumber}`;
　}
}
class Shipment...
get trackingInfo() {
　return this._trackingInformation.display;
}
get trackingInformation() {return this._trackingInformation;} 
set trackingInformation(aTrackingInformation) {
　this._trackingInformation = aTrackingInformation;
}
```

> **`TrackingInformation` 类过去可能有很多光荣职责，但现在我觉得它已不再能肩负起它的责任，因此我希望将它内联到 `Shipment` 类里。**

**第 1 步：寻找源类方法的调用点，在目标类创建委托方法并调整客户端。**

```javascript
调用方...
aShipment.trackingInformation.shippingCompany = request.vendor;
class Shipment...
  set shippingCompany(arg) {this._trackingInformation.shippingCompany = arg;}
```

> **"对于 `TrackingInformation` 类中所有为客户端调用的方法，我将施以相同的手法。这之后，我就可以将源类中的所有东西都搬移到 `Shipment` 类中去。"**

**第 2 步：对 `display` 方法应用内联函数（115）。**

```javascript
class Shipment...
get trackingInfo() {
  return `${this.shippingCompany}: ${this.trackingNumber}`;
}
```

**第 3 步：继续搬移"收货公司"（shipping company）字段。**

```javascript
get shippingCompany() {return this._trackingInformation._shippingCompany;} 
set shippingCompany(arg) {this._trackingInformation._shippingCompany = arg;}
```

> [!note] 这里没有走完整的搬移字段流程
> **"我并未遵循搬移字段（207）的全部步骤，因为此处我只是改由目标类 `Shipment` 来引用 `shippingCompany`，那些从源类搬移引用至目标类的步骤在此并不需要。"**

**第 4 步：重复直到搬迁完成，删除 `TrackingInformation` 类。**

```javascript
class Shipment...
get trackingInfo() {
　return `${this.shippingCompany}: ${this.trackingNumber}`;
}
get shippingCompany()    {return this._shippingCompany;} 
set shippingCompany(arg) {this._shippingCompany = arg;} 
get trackingNumber()    {return this._trackingNumber;} 
set trackingNumber(arg) {this._trackingNumber = arg;}
```

---

### 7.7 隐藏委托关系（Hide Delegate）（p258）

| 项 | 内容 |
| --- | --- |
| **反向重构** | 移除中间人（192）→ 见 7.8 |
| **原书交叉引用页码** | 189 |

**速览：**

```javascript
// 重构前
manager = aPerson.department.manager;
// 重构后
manager = aPerson.manager; 
class Person {
  get manager() {return this.department.manager;}
}
```

> [!abstract] 动机
> 1. **一个好的模块化的设计，"封装"即使不是其最关键特征，也是最关键特征之一。**
> 2. **"封装"意味着每个模块都应该尽可能少了解系统的其他部分。如此一来，一旦发生变化，需要了解这一变化的模块就会比较少——这会使变化比较容易进行。**
> 3. **"当我们初学面向对象技术时就被教导，封装意味着应该隐藏自己的字段。随着经验日渐丰富，你会发现，有更多可以（而且值得）封装的东西。"**
> 4. **如果某些客户端先通过服务对象的字段得到另一个对象（受托类），然后调用后者的函数，那么客户就必须知晓这一层委托关系。万一受托类修改了接口，变化会波及通过服务对象使用它的所有客户端。**
> 5. **我可以在服务对象上放置一个简单的委托函数，将委托关系隐藏起来，从而去除这种依赖。这么一来，即使将来委托关系发生变化，变化也只会影响服务对象，而不会直接波及所有客户端。**

> [!tip] 做法（逐步）
> 1. **对于每个委托关系中的函数，在服务对象端建立一个简单的委托函数。**
> 2. **调整客户端，令它只调用服务对象提供的函数。每次调整后运行测试。**
> 3. **如果将来不再有任何客户端需要取用 Delegate（受托类），便可移除服务对象中的相关访问函数。**
> 4. **测试。**

#### 范例：Person / Department（p259）

**起点：**

```javascript
class Person...
constructor(name) { 
　this._name = name;
}
get name() {return this._name;}
get department()    {return this._department;} 
set department(arg) {this._department = arg;}
class Department...
get chargeCode() {return this._chargeCode;} 
set chargeCode(arg) {this._chargeCode = arg;} 
get manager() {return this._manager;}
set manager(arg) {this._manager = arg;}
```

**客户端（必须先取得 Department 对象）：**

```javascript
客户端代码...
manager = aPerson.department.manager;
```

> **"这样的编码就对客户端揭露了 `Department` 的工作原理，于是客户知道：`Department` 负责追踪'经理'这条信息。如果对客户隐藏 `Department`，可以减少耦合。"**

**在 Person 中建立一个简单的委托函数：**

```javascript
class Person...
get manager() {return this._department.manager;}
```

**修改 Person 的所有客户端改用新函数；完成对 Department 所有函数的修改并相应修改所有客户端后，就可以移除 Person 中的 `department` 访问函数了。**

---

### 7.8 移除中间人（Remove Middle Man）（p261）

| 项 | 内容 |
| --- | --- |
| **反向重构** | 隐藏委托关系（189）→ 见 7.7 |
| **原书交叉引用页码** | 192 |

**速览：**

```javascript
// 重构前
manager = aPerson.manager; 
class Person {
　get manager() {return this.department.manager;}
// 重构后
manager = aPerson.department.manager;
```

> [!abstract] 动机
> 1. 隐藏委托关系（189）谈到了"封装受托对象"的好处，**但是这层封装也是有代价的**。
> 2. **每当客户端要使用受托类的新特性时，你就必须在服务端添加一个简单委托函数。随着受托类的特性（功能）越来越多，更多的转发函数就会使人烦躁。**
> 3. **服务类完全变成了一个中间人（81）**，此时就应该**让客户直接调用受托类**。
>    - **"（这个味道通常在人们狂热地遵循迪米特法则时悄然出现。我总觉得，如果这条法则当初叫作'偶尔有用的迪米特建议'，如今能少很多烦恼。）"**
> 4. **很难说什么程度的隐藏才是合适的。** 还好，有了隐藏委托关系（189）和删除中间人，**我大可不必操心这个问题，因为我可以在系统运行过程中不断进行调整**。
>    - **"随着代码的变化，'合适的隐藏程度'这个尺度也相应改变。6 个月前恰如其分的封装，现今可能就显得笨拙。重构的意义就在于：你永远不必说对不起——只要把出问题的地方修补好就行了。"**

> [!tip] 做法（逐步）
> 1. **为受托对象创建一个取值函数。**
> 2. **对于每个委托函数，让其客户端转为连续的访问函数调用。每次替换后运行测试。**
> 3. **替换完委托方法的所有调用点后，你就可以删掉这个委托方法了。**
>    - **这能通过可自动化的重构手法来完成：你可以先对受托字段使用封装变量（132），再应用内联函数（115）内联所有使用它的函数。**

#### 范例（p262）

**起点：**

```javascript
客户端代码...
manager = aPerson.manager;
class Person...
get manager() {return this._department.manager;}
class Department...
get manager() {return this._manager;}
```

> **"像这样，使用和封装 `Department` 都很简单。但如果大量函数都这么做，我就不得不在 `Person` 之中安置大量委托行为。这就该是移除中间人的时候了。"**

**第 1 步：在 Person 中建立一个获取受托对象的函数。**

```javascript
class Person...
get department() {return this._department;}
```

**第 2 步：逐一处理每个客户端，使它们直接通过受托对象完成工作。**

```javascript
客户端代码...
manager = aPerson.department.manager;
```

**第 3 步：完成替换后，从 Person 中移除 `manager` 方法；可重复此法移除其他类似的简单委托函数。**

> [!note] 可以混用两种用法（作者的务实态度）
> **我可以混用两种用法。有些委托关系非常常用，因此我想保住它们，这样可使客户端代码调用更友好。**
> **何时应该隐藏委托关系，何时应该移除中间人，对我而言没有绝对的标准——代码环境自然会给出该使用哪种手法的线索，具备思考能力的程序员应能分辨出何种手法更佳。**

> [!tip] 有自动化重构工具时的变招
> 1. **先对 `department` 应用封装变量（132）**，让 `manager` 的取值函数调用 `department` 的取值函数：
>    ```javascript
>    class Person...
>    get manager() {return this.department.manager;}
>    ```
>    **在 JavaScript 中，调用取值函数的语法跟取用普通字段看起来很像，但通过移除 `department` 字段的下划线，我想表达出这里是调用了取值函数而非直接取用字段的区别。**
> 2. **然后对 `manager` 方法应用内联函数（115），一口气替换它的所有调用点。**

---

### 7.9 替换算法（Substitute Algorithm）（p264）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 195 |

**速览：**

```javascript
// 重构前
function foundPerson(people) {
　for(let i = 0; i < people.length; i++) { 
　　if (people[i] === "Don") {
　　　return "Don";
　　}
　　if (people[i] === "John") { 
　　　return "John";
　　}
　　if (people[i] === "Kent") { 
　　　return "Kent";
　　}
　}
　return "";
}
// 重构后
function foundPerson(people) {
　const candidates = ["Don", "John", "Kent"];
　return people.find(p => candidates.includes(p)) || '';
}
```

> [!abstract] 动机
> 1. **"我从没试过给猫剥皮，听说有好几种方法，我敢肯定，其中某些方法会比另一些简单。算法也是如此。"**
> 2. **如果我发现做一件事可以有更清晰的方式，我就会用比较清晰的方式取代复杂的方式。**
>    - **"重构"可以把一些复杂的东西分解为较简单的小块，但有时你就必须壮士断腕，删掉整个算法，代之以较简单的算法。**
> 3. **随着对问题有了更多理解，我往往会发现，在原先的做法之外，有更简单的解决方案**，此时我就需要改变原先的算法。
> 4. **如果我开始使用程序库，而其中提供的某些功能/特性与我自己的代码重复，那么我也需要改变原先的算法。**
> 5. **有时我会想修改原先的算法，让它去做一件与原先略有差异的事。这时候可以先把原先的算法替换为一个较易修改的算法，这样后续的修改会轻松许多。**

> [!warning] 前置条件
> **使用这项重构手法之前，我得确定自己已经尽可能分解了原先的函数。替换一个巨大且复杂的算法是非常困难的，只有先将它分解为较简单的小型函数，我才能很有把握地进行算法替换工作。**

> [!tip] 做法（逐步）
> 1. **整理一下待替换的算法，保证它已经被抽取到一个独立的函数中。**
> 2. **先只为这个函数准备测试，以便固定它的行为。**
> 3. **准备好另一个（替换用）算法。**
> 4. **执行静态检查。**
> 5. **运行测试，比对新旧算法的运行结果。如果测试通过，那就大功告成；否则，在后续测试和调试过程中，以旧算法为比较参照标准。**

> [!question] 第 7 章自测
> 1. 封装记录时，为什么"只封装变量还不够"？嵌套记录的读取有哪三种方案？
> 2. 封装集合最常犯的错误是什么？作者对"永远不直接返回集合"这种做法的态度是什么？
> 3. 以对象取代基本类型的触发条件是什么？为什么作者偏好 `toString()` 而非 `value` 取值函数？
> 4. 以查询取代临时变量**不适用于**哪类临时变量？为什么？
> 5. 提炼类的两个信号（数据/函数共现 + 子类化方式）分别是什么？
> 6. 隐藏委托关系 vs 移除中间人：各自的触发点是什么？作者对"迪米特法则"的吐槽是什么？

---

## 第三篇 搬移特性（第 8 章，p266）

> [!abstract] 第 8 章开篇（p266）
> **"到目前为止，我介绍的重构手法都是关于如何新建、移除或重命名程序的元素。此外，还有另一种类型的重构也很重要，那就是在不同的上下文之间搬移元素。"**
> - **搬移函数（198）** —— 在类与其他模块之间搬移函数；**搬移字段（207）** —— 对字段做类似的搬移。
> - **搬移语句到函数（213）** 和 **搬移语句到调用者（217）** —— 将语句搬入函数或从函数中搬出。
> - **移动语句（223）** —— 在函数内部调整语句的顺序。
> - **以函数调用取代内联代码（222）** —— 当一些语句做的事已有现成的函数代替时，消除重复。
> - **对付循环的两个常用手法**：**拆分循环（227）** 确保每个循环只做一件事；**以管道取代循环（231）** 直接消灭整个循环。
> - **移除死代码（237）** —— **"我相信一定会是任何一个合格程序员的至爱……没什么能比手刃一段长长的无用代码更令一个程序员感到满足的了。"**

### 8.1 搬移函数（Move Function）（p267）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 搬移函数（Move Method） |
| **原书交叉引用页码** | 198 |

**速览：**

```javascript
class Account {
　get overdraftCharge() {...}
class AccountType {
    get overdraftCharge() {...}
```

> [!abstract] 动机
> 1. **模块化是优秀软件设计的核心所在，好的模块化能够让我在修改程序时只需理解程序的一小部分。**
> 2. 为了设计出高度模块化的程序，我得保证**互相关联的软件要素都能集中到一块**，并确保**块与块之间的联系易于查找、直观易懂**。
> 3. **我对模块设计的理解并不是一成不变的**——随着对代码的理解加深，我会知道那些软件要素如何组织最为恰当。**要将这种理解反映到代码上，就得不断地搬移这些元素。**
> 4. **任何函数都需要具备上下文环境才能存活。** 这个上下文可以是全局的，但更多时候由某种形式的模块提供。对面向对象程序而言，**类作为最主要的模块化手段，其本身就能充当函数的上下文**；通过嵌套的方式，**外层函数也能为内层函数提供一个上下文**。
> 5. **搬移函数最直接的一个动因是：它频繁引用其他上下文中的元素，而对自身上下文中的元素却关心甚少。** 此时让它去与那些更亲密的元素相会，**通常能取得更好的封装效果，因为系统别处就可以减少对当前模块的依赖**。
> 6. 同样，如果我在整理代码时发现**需要频繁调用一个别处的函数**，我也会考虑搬移这个函数。
>    - 有时你在函数内部定义了一个**帮助函数**，而该帮助函数可能在别的地方也有用处 → 搬移到更通用的地方。
>    - 同理，定义在一个类上的函数，可能挪到另一个类中去更方便我们调用。
> 7. **是否需要搬移函数常常不易抉择。** 需要仔细检查：函数当前上下文与目标上下文的区别、调用者都有谁、它自身又调用了哪些函数、被调用函数需要什么数据……
>    - **在搬移过程中，我通常会发现需要为一整组函数创建一个新的上下文，此时就可以用函数组合成类（144）或提炼类（182）创建一个。**
>    - **"尽管为函数选择一个最好的去处不太容易，但决定越难做，通常说明'搬移这个函数与否'的重要性也越低。我发现好的做法是先把函数安置到某一个上下文里去，这样我就能发现它们是否契合，如果不太合适我可以再把函数搬移到别的地方。"**

> [!tip] 做法（逐步）
> 1. **检查函数在当前上下文里引用的所有程序元素（包括变量和函数），考虑是否需要将它们一并搬移。**
>    - **如果发现有些被调用的函数也需要搬移，我通常会先搬移它们。这样可以保证移动一组函数时，总是从依赖最少的那个函数入手。**
>    - **如果该函数拥有一些子函数，并且它是这些子函数的唯一调用者，那么你可以先将子函数内联进来，一并搬移到新家后再重新提炼出子函数。**
> 2. **检查待搬移函数是否具备多态性。**
>    - **在面向对象的语言里，还需要考虑该函数是否覆写了超类的函数，或者为子类所覆写。**
> 3. **将函数复制一份到目标上下文中。调整函数，使它能适应新家。**
>    - **如果函数里用到了源上下文（source context）中的元素，我就得将这些元素一并传递过去——要么通过函数参数，要么是将当前上下文的引用传递到新的上下文那边去。**
>    - **搬移函数通常意味着，我还得给它起个新名字，使它更符合新的上下文。**
> 4. **执行静态检查。**
> 5. **设法从源上下文中正确引用目标函数。**
> 6. **修改源函数，使之成为一个纯委托函数。**
> 7. **测试。**
> 8. **考虑对源函数使用内联函数（115）。**
>    - **也可以不做内联，让源函数一直做委托调用。但如果调用方直接调用目标函数也不费太多周折，那么最好还是把中间人移除掉。**

#### 范例一：搬移内嵌函数至顶层（p269）

**起点（计算 GPS 轨迹记录总距离的函数）：**

```javascript
function trackSummary(points) { 
　const totalTime = calculateTime();
　const totalDistance = calculateDistance(); 
　const pace = totalTime / 60 / totalDistance ; 
　return {
　　time: totalTime, 
　　distance: totalDistance, 
　　pace: pace
　};
　function calculateDistance() { 
　　let result = 0;
　　for (let i = 1; i < points.length; i++) { 
　　　result += distance(points[i-1],  points[i]);
　　}
　　return result;
　}
　function distance(p1,p2) { ... } 
　function radians(degrees) { ... } 
　function calculateTime() { ... }
}
```

> 目标：**把 `calculateDistance` 搬移到顶层**，这样就能单独计算轨迹的距离，而不必算出汇总报告的其他部分。

**第 1 步：把函数复制一份到顶层作用域，并改个临时名字。**

```javascript
　function top_calculateDistance() { 
　　let result  =  0;
　　for (let i = 1; i < points.length; i++) { 
　　　result += distance(points[i-1],  points[i]);
　　}
　　return result;
　}
```

> **"复制函数时，我习惯为函数一并改个名，这样可让'它们有不同的作用域'这个信息显得一目了然。现在我还不想花费心思考虑它正确的名字该是什么，因此我暂且先用一个临时的名字。"**
> 此时**静态分析器会抱怨新函数里多了两个未定义的符号**：`distance` 和 `points`。

**第 2 步：`points` 作为参数传入。**

```javascript
function top_calculateDistance(points) {
　let result =0;
　for (let i = 1; i < points.length; i++) { 
　　result += distance(points[i-1],  points[i]);
　}
　return result;
}
```

**第 3 步：处理 `distance`——把它连同 `radians` 一起搬移。**

```javascript
function trackSummary...
function distance(p1,p2) {
　const EARTH_RADIUS = 3959; // in miles
　const dLat = radians(p2.lat) - radians(p1.lat); 
　const dLon = radians(p2.lon) - radians(p1.lon); 
　const a = Math.pow(Math.sin(dLat / 2),2)
　　　　　+ Math.cos(radians(p2.lat))
　　　　　* Math.cos(radians(p1.lat))
　　　　　* Math.pow(Math.sin(dLon / 2), 2);
　const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a)); 
　return EARTH_RADIUS * c;
}
function radians(degrees) { 
　return degrees * Math.PI / 180;
}
```

> **"我留意到 `distance` 函数中只调用了 `radians` 函数，后者已经没有再引用当前上下文里的任何元素。因此与其将 `radians` 作为参数，我更倾向于将它也一并搬移。不过我不需要一步到位……"**

**第 4 步：先把这两个函数搬进 `calculateDistance` 里，让静态检查和测试帮忙检查有无遗漏。**

```javascript
　function calculateDistance() {
　　let result = 0;
　　for (let i = 1; i < points.length; i++) { 
　　　result += distance(points[i-1], points[i]);
　　}
　　return result;
　 function distance(p1,p2) { ... } 
　 function radians(degrees) { ... }
}
```

> **"这样做的好处是，我可以充分发挥静态检查和测试的作用，让它们帮我检查有无遗漏的东西。"**

**第 5 步：放心地复制到 `top_calculateDistance` 中。**

```javascript
function top_calculateDistance(points) {
　let result = 0;
　for (let i = 1; i < points.length; i++) { 
　　result += distance(points[i-1],  points[i]);
　}
　return result;
 function distance(p1,p2) { ... } 
 function radians(degrees) { ... }
}
```

> **"这次复制操作同样不会改变程序现有行为，但给了静态分析器更多介入的机会，增加了暴露错误的概率。假如我在上一步没有发现 `distance` 函数内部还调用了 `radians` 函数，那么这一步就会被分析器检查出来。"**

**第 6 步：在原 `calculateDistance` 函数体内调用新函数（然后运行测试）。**

```javascript
　function calculateDistance() {
　　return top_calculateDistance(points);
　}
```

**第 7 步：移除只起委托作用的原函数（此处调用点不多，作为嵌套函数作用范围也小）。**

```javascript
function trackSummary(points) { 
　const totalTime = calculateTime();
　const totalDistance = top_calculateDistance(points); 
　const pace = totalTime / 60 / totalDistance ; 
　return {
　　time: totalTime, 
　　distance: totalDistance, 
　　pace: pace
　};
}
```

**第 8 步：为顶层函数认真想个名字（先用内联变量（123）处理同名变量，再用改变函数声明（124）改名）。**

```javascript
function trackSummary(points) { 
　const totalTime = calculateTime();
　const pace = totalTime / 60 / totalDistance(points) ;
　return {
　　time: totalTime,
　　distance: totalDistance(points), 
　　pace: pace
　};
}
function totalDistance(points) {
　let result = 0;
　for (let i = 1; i < points.length; i++) {
　　result += distance(points[i-1], points[i]);
　}
　return result;
}
```

> [!note] 如果必须保留变量
> **如果出于某些原因，实在需要保留该变量，那么我建议将该变量改个其他的名字**，比如 `totalDistanceCache` 或 `distance` 等。

**第 9 步：把 `distance` 和 `radians` 也提升到顶层（因为它们未使用 `totalDistance` 中的任何变量或函数）。**

```javascript
function trackSummary(points) { ... } 
function totalDistance(points) { ... } 
function distance(p1,p2) { ... } 
function radians(degrees) { ... }
```

> [!warning] 作者对嵌套函数的态度（值得记住）
> 有些人更倾向于将 `distance` 和 `radians` 保留在 `totalDistance` 内以限制可见性。**在某些语言里这个顾虑也许有其道理，但新的 ES 2015 规范为 JavaScript 提供了一个美妙的模块化机制，利用它来控制函数的可见性是再好不过了。**
> **"通常来说，我对嵌套函数还是心存警惕的，因为很容易在里面编写一些私有数据，并且在函数之间共享，这可能会增加代码的阅读和重构难度。"**

#### 范例二：在类之间搬移函数（p273）

**起点（Account 类，按账户类型决定"透支金额计费"算法）：**

```javascript
class Account...
get bankCharge() { 
　let result = 4.5;
　if (this._daysOverdrawn > 0) result += this.overdraftCharge;
　return result;
}
get overdraftCharge() {
　if (this.type.isPremium) { 
　　const baseCharge = 10;
　　if (this.daysOverdrawn <= 7) 
　　　return baseCharge;
　　else
　　　return baseCharge + (this.daysOverdrawn - 7) * 0.85;
　}
　else
　　return this.daysOverdrawn * 1.75;
}
```

**第 1 步：观察被搬移函数使用的每一项特性，考虑是否值得一起移动。**

> **此例中我需要让 `daysOverdrawn` 字段留在 `Account` 类中，因为它会随不同种类的账户而变化。**

**第 2 步：把函数主体复制到 `AccountType` 类中并做调整。**

```javascript
class AccountType...
overdraftCharge(daysOverdrawn) {
　if (this.isPremium) {
　　const baseCharge  =  10; 
　　if (daysOverdrawn <= 7)
　　　return baseCharge;
　　else
　　　return baseCharge + (daysOverdrawn - 7) * 0.85;
　}
　else
　　return daysOverdrawn * 1.75;
}
```

> [!note] 传值还是传对象？（关键设计决策）
> **`isPremium` 如今只需简单地从 `this` 上获取，但 `daysOverdrawn` 怎么办？我是直接传值，还是把整个 account 对象传过来？**
> **为了方便，我选择先简单传一个值**；不过**如果后续还需要 account 对象上除了 `daysOverdrawn` 以外的更多数据**（例如需要根据账户类型来决定如何从 account 对象上取用数据），**那么我很可能会改变主意，转而选择传入整个 account 对象**。

**第 3 步：把原方法代之以一个委托调用。**

```javascript
class Account...
get overdraftCharge() {
　return this.type.overdraftCharge(this.daysOverdrawn);
}
```

**第 4 步：决定保留委托函数还是内联它。**

```javascript
// 内联的结果
class Account...
get bankCharge() {
　let result = 4.5;
　if (this._daysOverdrawn > 0)
　　result += this.type.overdraftCharge(this.daysOverdrawn);
　return result;
}
```

**第 5 步（可选）：如果需要传递的数据变多，改为传入整个 account 对象。**

```javascript
class Account...
get overdraftCharge() {
　return this.type.overdraftCharge(this);
}
class AccountType…
overdraftCharge(account) {
　if (this.isPremium) {
　　const baseCharge = 10;
　　if (account.daysOverdrawn <= 7) 
　　　return baseCharge;
　　else
　　　return baseCharge + (account.daysOverdrawn - 7) * 0.85;
　}
　else
　　return account.daysOverdrawn * 1.75;
}
```

### 8.2 搬移字段（Move Field）（p276）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 207 |

**速览：**

```javascript
// 重构前
class Customer {
  get plan() {return this._plan;}
  get discountRate() {return this._discountRate;}
// 重构后
class Customer {
  get plan() {return this._plan;}
  get discountRate() {return this.plan.discountRate;}
```

> [!abstract] 动机（这一节是全书对"数据结构重要性"最集中的论述）
> 1. **"编程活动中你需要编写许多代码，为系统实现特定的行为，但往往数据结构才是一个健壮程序的根基。"**
>    - **一个适应于问题域的良好数据结构，可以让行为代码变得简单明了**；
>    - **而一个糟糕的数据结构则将招致许多无用代码，这些代码更多是在差劲的数据结构中间纠缠不清，而非为系统实现有用的行为。**
>    - **代码凌乱，势必难以理解；不仅如此，坏的数据结构本身也会掩藏程序的真实意图。**
> 2. 好的数据结构至关重要——**不过这也与编程活动的许多方面一样，它们都很难一次做对**。
>    - 通常会做些预先设计；**如果你具备一些领域驱动设计（domain-driven design）方面的经验和知识，往往有助于你更好地设计数据结构**。
>    - **但即便经验再丰富、技能再熟练，我仍然发现我在进行初版设计时往往还是会犯错。** 在不断编程的过程中，对问题域的理解会加深——**"这个星期看来合理而正确的设计决策，到了下个星期可能就不再正确了。"**
> 3. **如果我发现数据结构已经不适应于需求，就应该马上修缮它。如果容许瑕疵存在并进一步累积，它们就会经常使我困惑，并且使代码愈来愈复杂。**

> [!note] 三个"该搬移了"的信号
> 1. **每当调用某个函数时，除了传入一个记录参数，还总是需要同时传入另一条记录的某个字段一起作为参数。** → **总是一同出现、一同作为函数参数传递的数据，最好是规整到同一条记录中**，以体现它们之间的联系。
> 2. **修改的难度**：**如果修改一条记录时，总是需要同时改动另一条记录，那么说明很可能有字段放错了位置。**
> 3. **如果我更新一个字段时，需要同时在多个结构中做出修改**，那也表明**该字段需要被搬移到一个集中的地点，这样每次只需修改一处地方**。

> [!note] 类 vs 裸记录
> **"类只是一种多了实例函数的记录"**，它与其他任何数据结构一样都需要保持健康。
> **不过类的实例函数确实简化了搬移数据的操作**，因为它已经将数据的存取封装到访问函数中——**当我搬移数据时，只需要相应修改访问函数的引用，该字段的所有客户端依然可以正常工作**。
> 因此**如果数据已经用类进行了封装，这个重构手法会更容易进行**（下面的做法也做了这个假设）。**如果你要搬移的数据是裸记录、没有任何封装，虽然类似的搬移仍然能够进行，但情况就会复杂一些。**

> [!tip] 做法（逐步）
> 1. **确保源字段已经得到了良好封装。**
> 2. **测试。**
> 3. **在目标对象上创建一个字段（及对应的访问函数）。**
> 4. **执行静态检查。**
> 5. **确保源对象里能够正常引用目标对象。**
>    - **也许你已经有现成的字段或方法得到目标对象。如果没有，看看是否能简单地创建一个方法完成此事。如果还是不行，你可能就得在源对象里创建一个字段用于存储目标对象了。这次修改可能留存很久，但你也可以只做临时修改，等到系统其他部分的重构完成就回来移除它。**
> 6. **调整源对象的访问函数，令其使用目标对象的字段。**
>    - **如果源类的所有实例对象都共享对目标对象的访问权，那么可以考虑先更新源类的设值函数，让它修改源字段时，对目标对象上的字段做同样的修改。然后，再通过引入断言（302），当检测到源字段与目标字段不一致时抛出错误。一旦你确定改动没有引入任何可观察的行为变化，就可以放心地让访问函数直接使用目标对象的字段了。**
> 7. **测试。**
> 8. **移除源对象上的字段。**
> 9. **测试。**

#### 范例：把 discountRate 从 Customer 搬到 CustomerContract（p278）

**起点：**

```javascript
class Customer...
constructor(name, discountRate) {
　this._name = name; 
　this._discountRate = discountRate;
　this._contract = new CustomerContract(dateToday());
}
get discountRate() {return this._discountRate;} 
becomePreferred() {
　this._discountRate += 0.03;
　// other nice things
}
applyDiscount(amount) {
　return amount.subtract(amount.multiply(this._discountRate));
}
class CustomerContract...
constructor(startDate) {
  this._startDate = startDate;
}
```

**第 1 步：用封装变量（132）将对 `_discountRate` 字段的访问封装起来。**

```javascript
class Customer...
constructor(name, discountRate) {
　this._name = name; 
　this._setDiscountRate(discountRate);
　this._contract = new CustomerContract(dateToday());
}
get discountRate() {return this._discountRate;}
_setDiscountRate(aNumber) {this._discountRate = aNumber;}
becomePreferred() {
　this._setDiscountRate(this.discountRate + 0.03);
　// other nice things
}
applyDiscount(amount)  {
　return amount.subtract(amount.multiply(this.discountRate));
}
```

> **"我通过定制的 `applyDiscount` 方法来更新字段，而不是使用通常的设值函数，这是因为我不想为字段暴露一个 public 的设值函数。"**

**第 2 步：在 `CustomerContract` 中添加对应字段和访问函数。**

```javascript
class CustomerContract...
constructor(startDate, discountRate) {
　this._startDate = startDate; 
　this._discountRate = discountRate;
}
get discountRate()　　{return this._discountRate;} 
set discountRate(arg) {this._discountRate = arg;}
```

**第 3 步：修改 Customer 的访问函数（遇到了错误！）。**

> [!warning] 真实踩坑
> 直接替换后收到错误：**"Cannot set property 'discountRate' of undefined"**。
> 原因：**我们先调用了 `_setDiscountRate` 函数，而此时 `CustomerContract` 对象尚未创建出来。**
> 修复方式：**先撤销代码回到上一个可工作状态，然后再应用移动语句（223）手法，将 `_setDiscountRate` 函数调用语句挪动到创建对象的语句之后。**

```javascript
class Customer...
constructor(name, discountRate) {
  this._name = name; 
  this._setDiscountRate(discountRate);
  this._contract = new CustomerContract(dateToday());
}
```

**第 4 步：搬移完语句后运行测试；测试通过后，再次修改访问函数让它使用 `_contract` 对象上的字段。**

```javascript
class Customer...
get discountRate() {return this._contract.discountRate;}
_setDiscountRate(aNumber) {this._contract.discountRate = aNumber;}
```

> **"在 JavaScript 中，使用类的字段无须事先声明，因此替换完访问函数，实际上已经没有其他字段再需要我删除。"**

#### 搬移裸记录（p280）

> [!warning] 裸记录的情况
> **搬移字段对类的实例对象通常较易进行**（类天然支持把数据访问包装到方法中）。**如果我要搬移的字段是裸记录，并且被许多函数直接访问，那么这项重构仍然很有意义，只不过情况会复杂不少。**
> 做法：
> 1. **先为记录创建相应的访问函数**，并修改所有读取和更新记录的地方，使它们引用新创建的访问函数。
> 2. **如果待搬移的字段是不可变（immutable）的**，那么**可以在设值函数中同时更新源字段和目标字段**，然后再逐步迁移读取记录的调用点。
> 3. **不过，我依然会尽可能先用封装记录（162）手法将记录封装成类**，如此一来后续修改会更加简单。

#### 范例：搬移字段到共享对象（p280）

**起点（Account 类上有一个代表"利率"的字段）：**

```javascript
class Account...
constructor(number, type, interestRate) {
　this._number = number;
　this._type = type; 
　this._interestRate = interestRate;
}
get interestRate() {return this._interestRate;}
class AccountType...
constructor(nameString) {
  this._name = nameString;
}
```

> **"我不希望让每个账户自己维护一个利率字段，利率应该取决于账户本身的类型，因此我想将它搬移到 `AccountType` 中去。"**

**第 1 步：在 `AccountType` 上创建对应字段及访问函数（利率字段已通过访问函数良好封装）。**

```javascript
class AccountType...
constructor(nameString, interestRate) {
  this._name = nameString; 
  this._interestRate = interestRate;
}
get interestRate() {return this._interestRate;}
```

> [!warning] 关键风险：这次改动**还叫"重构"吗**？
> **在重构之前，每个账户都自己维护一份利率数据，而现在我要让所有相同类型的账户共享同一个利率值。**
> - **如果当前类型相同的账户确实拥有相同的利率，那么这次重构就能成立**，因为这不会引起可观测的行为变化。
> - **但只要存在一个特例（同一类型的账户可能有不同的利率值），那么这样的修改就不叫重构了，因为它会改变系统的可观测行为。**
> - **倘若账户的数据保存在数据库中，那我就应该检查一下数据库，确保同一类型的账户都拥有与其账户类型匹配的利率值。**

**第 2 步：在 Account 类引入断言（302），确保出现异常的利率数据时能够及时发现。**

```javascript
class Account...
constructor(number, type, interestRate) {
  this._number = number;
  this._type = type;
  assert(interestRate === this._type.interestRate);
  this._interestRate = interestRate;
}
get interestRate() {return this._interestRate;}
```

> **"我会保留这条断言，让系统先运行一段时间，看看是否会在这捕获到错误。或者，除了添加断言，我还可以将错误记录到日志里。"**

**第 3 步：一段时间后，确定确实没有引起行为变化，让 Account 直接访问 `AccountType` 上的字段，并完全删除原字段。**

```javascript
class Account...
constructor(number, type) {
  this._number = number;
  this._type = type;
}
get interestRate() {return this._type.interestRate;}
```

---

### 8.3 搬移语句到函数（Move Statements into Function）（p283）

| 项 | 内容 |
| --- | --- |
| **反向重构** | 搬移语句到调用者（217）→ 见 8.4 |
| **原书交叉引用页码** | 213 |

**速览：**

```javascript
// 重构前
result.push(`<p>title: ${person.photo.title}</p>`); 
result.concat(photoData(person.photo));
function photoData(aPhoto) { 
　return [
　　`<p>location: ${aPhoto.location}</p>`,
　　`<p>date: ${aPhoto.date.toDateString()}</p>`,
 ];
}
// 重构后
result.concat(photoData(person.photo));
function photoData(aPhoto) { 
　return [
　　`<p>title: ${aPhoto.title}</p>`,
　　`<p>location: ${aPhoto.location}</p>`,
　　`<p>date: ${aPhoto.date.toDateString()}</p>`,
　];
}
```

> [!note] 动机
> 1. **"要维护代码库的健康发展，需要遵守几条黄金守则，其中最重要的一条当属'消除重复'。"**
> 2. **如果我发现调用某个函数时，总有一些相同的代码也需要每次执行，那么我会考虑将此段代码合并到函数里头。** 这样：
>    - **日后对这段代码的修改只需改一处地方**；
>    - **还能对所有调用者同时生效**。
>    - **如果将来代码对不同的调用者需有不同的行为，那时再通过搬移语句到调用者（217）将它（或其一部分）搬移出来也十分简单。**
> 3. **如果某些语句与一个函数放在一起更像一个整体，并且更有助于理解，那我就会毫不犹豫地将语句搬移到函数里去。**
> 4. **如果它们与函数不像一个整体，但仍应与函数一起执行，那我可以用提炼函数（106）将语句和函数一并提炼出去。**（下面描述的做法基本就是这个，只是**多了内联和改名的步骤**——这些清理工作通常有其必要性，可以在完成核心步骤后再择机完成。）

> [!tip] 做法（逐步）
> 1. **如果重复的代码段离调用目标函数的地方还有些距离，则先用移动语句（223）将这些语句挪动到紧邻目标函数的位置。**
> 2. **如果目标函数仅被唯一一个源函数调用，那么只需将源函数中的重复代码段剪切并粘贴到目标函数中即可，然后运行测试。本做法的后续步骤至此可以忽略。**
> 3. **如果函数不止一个调用点，那么先选择其中一个调用点应用提炼函数（106），将待搬移的语句与目标函数一起提炼成一个新函数。给新函数取个临时的名字，只要易于搜索即可。**
> 4. **调整函数的其他调用点，令它们调用新提炼的函数。每次调整之后运行测试。**
> 5. **完成所有引用点的替换后，应用内联函数（115）将目标函数内联到新函数里，并移除原目标函数。**
> 6. **对新函数应用函数改名（124），将其改名为原目标函数的名字。**
>    - **如果你能想到更好的名字，那就用更好的那个。**

#### 范例：生成相片 HTML（p284）

**起点：**

```javascript
function renderPerson(outStream, person) {
　const result = [];
　result.push(`<p>${person.name}</p>`);
　result.push(renderPhoto(person.photo));
　result.push(`<p>title: ${person.photo.title}</p>`);
　result.push(emitPhotoData(person.photo));
　return result.join("\n");
}
function photoDiv(p) { 
　return [
　　"<div>",
　　`<p>title:  ${p.title}</p>`, 
　　emitPhotoData(p),
　　"</div>",
　].join("\n");
}
function emitPhotoData(aPhoto) {
　const result = [];
　result.push(`<p>location: ${aPhoto.location}</p>`);
　result.push(`<p>date: ${aPhoto.date.toDateString()}</p>`); 
　return result.join("\n");
}
```

> **`emitPhotoData` 函数有两个调用点，每个调用点前面都有一行类似的重复代码**（打印 title）。**如果只有一个调用点，那我大可直接把代码复制并粘贴过去就完事，但若调用点不止一个，那我就更倾向于用更安全的手法小步前进。**

**第 1 步：选择其中一个调用点，应用提炼函数（106）——把想搬移的语句与 `emitPhotoData` 一起提炼到新函数。**

```javascript
function photoDiv(p) { 
　return [
　　"<div>",
　　zznew(p),
　　"</div>",
　].join("\n");
}
function zznew(p) {
　return [
　　`<p>title: ${p.title}</p>`, 
　　emitPhotoData(p),
　].join("\n");
}
```

**第 2 步：逐一查看 `emitPhotoData` 的其他调用点，找到该函数与其前面的重复语句，一并换成对新函数的调用。**

```javascript
function renderPerson(outStream, person) {
　const result = []; 
　result.push(`<p>${person.name}</p>`); 
　result.push(renderPhoto(person.photo)); 
　result.push(zznew(person.photo));
　return  result.join("\n");
}
```

**第 3 步：替换完所有调用点后，应用内联函数（115）将 `emitPhotoData` 内联到新函数中。**

```javascript
function zznew(p) { 
　return [
　　`<p>title: ${p.title}</p>`,
　　`<p>location: ${p.location}</p>`,
　　`<p>date: ${p.date.toDateString()}</p>`,
　].join("\n");
}
```

**第 4 步：对新提炼的函数应用函数改名（124），并调整参数命名使之与编程风格一致。**

```javascript
function renderPerson(outStream, person) {
　const result = []; 
　result.push(`<p>${person.name}</p>`); 
　result.push(renderPhoto(person.photo)); 
　result.push(emitPhotoData(person.photo)); 
　return result.join("\n");
}
function photoDiv(aPhoto) { 
　return [
　　"<div>", 
　　emitPhotoData(aPhoto), 
　　"</div>",
　].join("\n");
}
function emitPhotoData(aPhoto) { 
　return [
　　`<p>title: ${aPhoto.title}</p>`,
　　`<p>location: ${aPhoto.location}</p>`,
　　`<p>date: ${aPhoto.date.toDateString()}</p>`,
　].join("\n");
}
```

### 8.4 搬移语句到调用者（Move Statements to Callers）（p287）

| 项 | 内容 |
| --- | --- |
| **反向重构** | 搬移语句到函数（213）→ 见 8.3 |
| **原书交叉引用页码** | 217 |

**速览：**

```javascript
// 重构前
emitPhotoData(outStream, person.photo); 
function  emitPhotoData(outStream, photo) {
　outStream.write(`<p>title: ${photo.title}</p>\n`); 
　outStream.write(`<p>location: ${photo.location}</p>\n`);
}
// 重构后
emitPhotoData(outStream, person.photo); 
outStream.write(`<p>location: ${person.photo.location}</p>\n`);
function emitPhotoData(outStream, photo) {
　outStream.write(`<p>title: ${photo.title}</p>\n`);
}
```

> [!abstract] 动机
> 1. **"作为程序员，我们的职责就是设计出结构一致、抽象合宜的程序，而程序抽象能力的源泉正是来自函数。"**
> 2. **与其他抽象机制的设计一样，我们并非总能平衡好抽象的边界。随着系统能力发生演进（通常只要是有用的系统，功能都会演进），原先设定的抽象边界总会悄无声息地发生偏移。**
> 3. **对于函数来说，这样的边界偏移意味着曾经视为一个整体、一个单元的行为，如今可能已经分化出两个甚至是多个不同的关注点。**
> 4. **函数边界发生偏移的一个征兆是：以往在多个地方共用的行为，如今需要在某些调用点面前表现出不同的行为。**
>    - 于是**我们得把表现不同的行为从函数里挪出，并搬移到其调用处**。
>    - 这种情况下，**我会使用移动语句（223）手法，先将表现不同的行为调整到函数的开头或结尾，再使用本手法将语句搬移到其调用点**。
>    - **只要差异代码被搬移到调用点，我就可以根据需要对其进行修改。**
> 5. **适用边界**：这个手法**比较适合处理边界仅有些许偏移的场景**。**但有时调用点和调用者之间的边界已经相去甚远，此时便只能重新进行设计了**——最好的办法是**先用内联函数（115）合并双方的内容，调整语句的顺序，再提炼出新的函数来，以形成更合适的边界**。

> [!tip] 做法（逐步）
> 1. **最简单的情况下，原函数非常简单，其调用者也只有寥寥一两个，此时只需把要搬移的代码从函数里剪切出来并粘贴回调用端去即可，必要的时候做些调整。运行测试。如果测试通过，那就大功告成，本手法可以到此为止。**
> 2. **若调用点不止一两个，则需要先用提炼函数（106）将你不想搬移的代码提炼成一个新函数，函数名可以临时起一个，只要后续容易搜索即可。**
>    - **如果原函数是一个超类方法，并且有子类进行了覆写，那么还需要对所有子类的覆写方法进行同样的提炼操作，保证继承体系上每个类都有一份与超类相同的提炼函数。接着将子类的提炼函数删除，让它们引用超类提炼出来的函数。**
> 3. **对原函数应用内联函数（115）。**
> 4. **对提炼出来的函数应用改变函数声明（124），令其与原函数使用同一个名字。**
>    - **如果你能想到更好的名字，那就用更好的那个。**

#### 范例：`emitPhotoData` 两处调用（p288）

**起点：**

```javascript
function renderPerson(outStream, person) {
　outStream.write(`<p>${person.name}</p>\n`);
　renderPhoto(outStream, person.photo); 
　emitPhotoData(outStream, person.photo);
}
function listRecentPhotos(outStream, photos) { 
　photos
　　.filter(p => p.date > recentDateCutoff())
　　.forEach(p => {
　　　outStream.write("<div>\n");
　　　emitPhotoData(outStream, p);
　　　outStream.write("</div>\n");
　　});
}
function emitPhotoData(outStream, photo) {
　outStream.write(`<p>title: ${photo.title}</p>\n`); 
　outStream.write(`<p>date: ${photo.date.toDateString()}</p>\n`); 
　outStream.write(`<p>location: ${photo.location}</p>\n`);
}
```

> 需求：**修改软件，支持 `listRecentPhotos` 函数以不同方式渲染相片的 location 信息，而 `renderPerson` 的行为则保持不变。** 为使这次修改更容易进行，**将 `emitPhotoData` 函数最后那行代码搬移到其调用端**。
> **"一般来说，像这样简单的场景，我都会直接将 `emitPhotoData` 的最后一行剪切并粘贴到两个调用它的函数后面。但为了演示这项重构手法如何在更复杂的场景下运作，这里我还是遵从更详细也更安全的步骤。"**

**第 1 步：用提炼函数（106）把最终希望留在 `emitPhotoData` 里的语句先提炼出去。**

```javascript
function  emitPhotoData(outStream, photo) {
　zztmp(outStream,  photo);
　outStream.write(`<p>location: ${photo.location}</p>\n`);
}
function zztmp(outStream, photo) { 
　outStream.write(`<p>title: ${photo.title}</p>\n`);
　outStream.write(`<p>date: ${photo.date.toDateString()}</p>\n`);
}
```

> **"新提炼出来的函数一般只会短暂存在，因此我在命名上不需要太认真，不过，取个容易搜索的名字会很有帮助。提炼完成后运行一下测试，确保提炼出来的新函数能正常工作。"**

**第 2 步：对 `emitPhotoData` 的调用点逐一应用内联函数（115）——先从 `renderPerson` 开始，测试通过后再前往下一个调用点。**

```javascript
function renderPerson(outStream, person) {
　outStream.write(`<p>${person.name}</p>\n`);
　renderPhoto(outStream, person.photo); 
　zztmp(outStream,  person.photo);
　outStream.write(`<p>location: ${person.photo.location}</p>\n`);
}
```

```javascript
function listRecentPhotos(outStream, photos) { 
　photos
　　.filter(p => p.date > recentDateCutoff())
　　.forEach(p => { 
　　　outStream.write("<div>\n"); 
　　　zztmp(outStream, p);
　　　outStream.write(`<p>location: ${p.location}</p>\n`);
　　　outStream.write("</div>\n");
　　});
}
```

**第 3 步：移除（内联掉）外面的 `emitPhotoData` 函数。**

```javascript
function emitPhotoData(outStream, photo) { 
　zztmp(outStream, photo);
　outStream.write(`<p>location: ${photo.location}</p>\n`);
}
function zztmp(outStream, photo) { 
　outStream.write(`<p>title: ${photo.title}</p>\n`);
　outStream.write(`<p>date: ${photo.date.toDateString()}</p>\n`);
}
```

**第 4 步：把 `zztmp` 改名为原函数的名字 `emitPhotoData`，完成重构。**

```javascript
function renderPerson(outStream, person) {
　outStream.write(`<p>${person.name}</p>\n`);
　renderPhoto(outStream, person.photo); 
　emitPhotoData(outStream, person.photo);
　outStream.write(`<p>location: ${person.photo.location}</p>\n`);
}
function listRecentPhotos(outStream, photos) { 
　photos
　　.filter(p => p.date > recentDateCutoff())
　　.forEach(p => { 
　　　outStream.write("<div>\n");
　　　emitPhotoData(outStream, p);
　　　outStream.write(`<p>location: ${p.location}</p>\n`); 
　　　outStream.write("</div>\n");
　　});
}
function emitPhotoData(outStream, photo) {
　outStream.write(`<p>title: ${photo.title}</p>\n`); 
　outStream.write(`<p>date: ${photo.date.toDateString()}</p>\n`);
}
```

---

### 8.5 以函数调用取代内联代码（Replace Inline Code with Function Call）（p292）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 222 |

**速览：**

```javascript
// 重构前
let appliesToMass = false; 
for(const s of states) {
  if (s === "MA") appliesToMass = true;
}
// 重构后
appliesToMass = states.includes("MA");
```

> [!note] 动机
> 1. **善用函数可以帮助我将相关的行为打包起来，这对于提升代码的表达力大有裨益**——**一个命名良好的函数，本身就能极好地解释代码的用途，使读者不必了解其细节**。
> 2. **函数同样有助于消除重复**，因为同一段代码我不需要编写两次，每次调用一下函数即可。
> 3. **当我需要修改函数的内部实现时，也不需要四处寻找有没有漏改的相似代码。**
>    - （当然，我可能需要检查函数的所有调用点，判断它们是否都应该使用新的实现，**但通常很少需要这么仔细，即便需要，也总好过四处寻找相似代码**。）
> 4. **如果我见到一些内联代码，它们做的事情仅仅是已有函数的重复，我通常会以一个函数调用取代内联代码。**

> [!warning] 需要特殊对待的情况（判断"是否真重复"的方法）
> **有一种情况需要特殊对待，那就是当内联代码与函数之间只是外表相似但其实并无本质联系时。** 这种情况下，**当我改变了函数实现时，并不期望对应内联代码的行为发生改变**。
> **判断内联代码与函数之间是否真正重复，从函数名往往可以看出端倪：**
> - **如果一个函数命名得当，也确实与内联代码做了一样的事，那么这个名字用在内联代码的语境里也应该十分协调；**
> - **如果函数名显得不协调**，可能是因为**命名本身就比较糟糕**（此时可以运用**函数改名（124）** 来解决），也可能是因为**函数与内联代码彼此的用途确实有所不同**。
> - **若是后者的情况，我就不应该用函数调用取代该内联代码。**
>
> **"我发现，配合一些库函数使用，会使本手法效果更佳，因为我甚至连函数体都不需要自己编写了，库已经提供了相应的函数。"**

> [!tip] 做法（逐步）
> 1. **将内联代码替代为对一个既有函数的调用。**
> 2. **测试。**

---

### 8.6 移动语句（Slide Statements）（p294）

| 项 | 内容 |
| --- | --- |
| **曾用名** | **合并重复的代码片段（Consolidate Duplicate Conditional Fragments）** |
| **原书交叉引用页码** | 223 |
| **第 2 版变化** | 作者在 5.2 节明说：写第 1 版时曾考虑过"移动语句"，当时觉得没必要收进名录，**写第 2 版时改变了想法**（即本手法为**第 2 版新增**） |

**速览：**

```javascript
// 重构前
const pricingPlan = retrievePricingPlan(); 
const order = retreiveOrder();
let charge;
const chargePerUnit = pricingPlan.unit;
// 重构后
const pricingPlan = retrievePricingPlan(); 
const chargePerUnit = pricingPlan.unit; 
const order = retreiveOrder();
let charge;
```

> [!note] 动机
> 1. **让存在关联的东西一起出现，可以使代码更容易理解。** **如果有几行代码取用了同一个数据结构，那么最好是让它们在一起出现，而不是夹杂在取用其他数据结构的代码中间。**
> 2. **另一种常见的"关联"就是关于变量的声明和使用。有人喜欢在函数顶部一口气声明函数用到的所有变量，我个人则喜欢在第一次需要使用变量的地方再声明它。**
> 3. **通常来说，把相关代码搜集到一处，往往是另一项重构（通常是提炼函数（106））开始之前的准备工作。**
>    - **相比于仅仅把几行相关的代码移动到一起，将它们提炼到独立的函数往往能起到更好的抽象效果。**
>    - **但如果起先存在关联的代码就没有彼此在一起，那么我也很难应用提炼函数（106）的手法。**

> [!tip] 做法（逐步）
> 1. **确定待移动的代码片段应该被搬往何处。仔细检查待移动片段与目的地之间的语句，看看搬移后是否会影响这些代码正常工作。如果会，则放弃这项重构。**
>    - **往前移动代码片段时，如果片段中声明了变量，则不允许移动到任何变量的声明语句之前。**
>    - **往后移动代码片段时，如果有语句引用了待移动片段中的变量，则不允许移动到该语句之后。**
>    - **往后移动代码片段时，如果有语句修改了待移动片段中引用的变量，则不允许移动到该语句之后。**
>    - **往后移动代码片段时，如果片段中修改了某些元素，则不允许移动到任何引用了这些元素的语句之后。**
> 2. **剪切源代码片段，粘贴到上一步选定的位置上。**
> 3. **测试。**
>    - **如果测试失败，那么尝试减小移动的步子：要么是减少上下移动的行数，要么是一次搬移更少的代码。**

#### 范例：变量声明语句的移动（p295）

**示例代码（编号便于讨论）：**

```javascript
 1 const pricingPlan = retrievePricingPlan(); 
 2 const order = retreiveOrder();
 3 const baseCharge = pricingPlan.base; 
 4 let charge;
 5 const chargePerUnit = pricingPlan.unit; 
 6 const units = order.units;
 7 let discount;
 8 charge = baseCharge + units * chargePerUnit;
 9 let discountableUnits = Math.max(units - pricingPlan.discountThreshold, 0); 
10 discount = discountableUnits * pricingPlan.discountFactor;
11 if (order.isRepeat) discount += 20; 
12 charge = charge - discount;
13 chargeOrder(charge);
```

> [!tip] 移动代码时要想清楚两件事
> **① 本次调整的目标是什么**（通常取决于代码所在的上下文）；**② 该目标能否达到**。
> 最简单的情况：我希望**元素的声明点和使用点互相靠近**，因此目标便是**将声明语句移动到靠近使用处**。不过大多数时候，我移动代码的动机都是**因为想做另一项重构**，比如在应用提炼函数（106）之前先将相关代码集中到一块。
> 确定目标后要思考能否做到：**如果我把代码移动过去，执行次序的不同会不会使代码之间产生干扰，甚至于改变程序的可观测行为？**

**安全的移动（变量声明语句）：**

- **把第 7 行 `let discount` 移动到第 10 行上面** → **安全**，因为**变量声明没有副作用，也不会引用其他变量**，所以可以安全地把声明语句往后移动，一直移动到引用 `discount` 变量的语句之上。**此种类型的语句移动十分常见——当我要提炼函数（106）时，通常得先将相关变量的声明语句搬移过来。**
- **把第 2 行 `const order = ...` 移动到使用它的第 6 行上面** → 同样毫无障碍。

> [!note] 为什么无副作用代码如此重要
> **"上面搬移变量声明语句之所以顺利，除了因为语句本身没有副作用，还得益于我移动语句时跨过的代码片段同样没有副作用。事实上，对于没有副作用的代码，我几乎可以随心所欲地编排它们的顺序，这也是优秀的程序员都会尽量编写无副作用代码的原因之一。"**

> [!question] 但我从何得知第 2 行代码没有副作用呢？
> **我只有深入检查 `retrieveOrder()` 函数的内部实现，才能真正确保它确实没有副作用**（除了检查函数本身，**还得检查它内部调用的函数都没有副作用，以及它调用的函数内部调用的函数都没有副作用……一直检查到调用链的底端**）。
> **实践中，我编写代码总是尽量遵循命令与查询分离（Command-Query Separation）[mf-cqs] 原则，在这个前提下，我可以确定任何有返回值的函数都不存在副作用。**
> **但只有在我了解代码库的前提下才如此自信；如果我对代码库还不熟悉，我就得更加小心。**
> **"但在我自己的编码过程中，我确实总是尽量遵循命令与查询分离的模式，因为它让我一眼就能看清代码有无副作用，而这件事情真是价值不菲。"**

**不安全的移动（有副作用/被引用）：**

| 想做的移动 | 是否可行 | 原因 |
| --- | --- | --- |
| 把第 11 行（`if(order.isRepeat)...`）挪到段落底部 | **行不通** | 中间第 12 行引用了 `discount` 变量，而第 11 行中可能改动这个变量 |
| 把第 13 行（`chargeOrder(charge)`）往上搬 | **行不通** | 第 13 行引用的 `charge` 变量在第 12 行会被修改 |
| 把第 8 行（`charge = baseCharge + ...`）移到第 9～11 行中间任意地方 | **可行** | 这几行都未修改任何变量的状态 |

> [!warning] 一条参考规则（但不是绝对的）
> **移动代码时，最容易遵守的一条规则是：如果待移动代码片段中引用的变量在另一个代码片段中被修改了，那我就不能安全地将前者移动到后者之后；同样，如果前者会修改后者中引用的变量，也一样不能安全地进行上述移动。**
> **但这条规则仅仅作为参考，它也不是绝对的**——例如下面这个例子，虽然两条语句都修改了彼此之间的变量，但仍能安全地调整它们的先后顺序：
> ```javascript
> a = a + 10;
> a = a + 5;
> ```
> **"但无论如何，要判断一次语句移动是否安全，都意味着我得真正理解代码的工作原理，以及运算符之间的组合方式等。"**

> [!tip] 两个实用建议
> 1. **正因此项重构如此需要关注状态更新，所以我会尽量移除那些会更新元素状态的代码。** 比如此例中的 `charge` 变量，**在移动其相关的代码之前，我会先看看是否能对它应用拆分变量（240）手法**。
> 2. **处理更复杂的数据结构时，判断代码段之间是否存在相互干扰会困难得多——这时测试扮演了重要角色**：每次移动代码之后运行测试。**如果测试覆盖足够全面，我就会对这次重构比较有信心；但如果测试覆盖不够，我就得小心一些了——通常，我会先改善代码的测试，然后再进行重构。**

**如果移动过后测试失败了怎么办？**

> **"那么意味着我得减小移动的步子，比如一次先移动 5 行，而不是 10 行；或者先移动到那些看着比较可能出错的代码上面，但不越过它，看看效果。"**
> **"同时，测试失败也可能是一个征兆，提醒我这次移动可能还不是时候，可能还需要在别处先做一些其他的工作。"**

#### 范例：包含条件逻辑的移动（p297）

> [!note] 两个方向的用途
> - **从条件分支中移走代码** → 通常是要**消除重复逻辑**。
> - **将代码移入条件分支** → 通常是反过来，**有意添加一些重复逻辑**。

**两个分支里有相同的语句：**

```javascript
let result;
if (availableResources.length === 0) {
　result = createResource(); 
　allocatedResources.push(result);
} else {
　result = availableResources.pop();
　allocatedResources.push(result);
}
return result;
```

**把重复代码从条件分支中移走，只在 if-else 块末尾保留一句：**

```javascript
let result;
if (availableResources.length === 0) {
　result = createResource();
} else {
　result = availableResources.pop();
}
allocatedResources.push(result);
return result;
```

> **这个手法同样可以反过来用，也就是把一个语句分别搬移到不同的条件分支里，这样会在每个条件分支里留下同一段重复的代码。**

#### 延伸阅读：交换语句位置（Swap Statement）

> [!info] 相关手法
> 除了本书介绍的方法，作者还见过一个十分相似的重构手法，名叫**"交换语句位置"（Swap Statement）[wake-swap]**。
> - 该手法**同样适用于移动相邻的代码片段**，只不过**适用的是只有一条语句的片段**。
> - **可以把它想成移动语句手法的一个特例**——待移动的代码片段以及它所跨过的代码片段**都只有一条语句**。
> - 作者对这项手法很感兴趣，**"毕竟我也一直在强调小步修改——有时甚至小步到于初学重构的人看来都很不可思议的地步"**。
> - **但最后作者还是选择在本手法中介绍如何移动范围更大的代码片段，因为"我自己平时就是这么做的"。** **我只有在处理大范围的语句移动遇到困难时才会变得小步、一次只移动一条语句**，但即便是这样的困难我也很少遇见。**无论如何，当代码过于复杂凌乱时，小步的移动通常会更加顺利。**

### 8.7 拆分循环（Split Loop）（p299）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 227 |

**速览：**

```javascript
// 重构前
let averageAge = 0;
let totalSalary = 0;
for (const p of people) {
　averageAge += p.age;
　totalSalary += p.salary;
}
averageAge = averageAge / people.length;
// 重构后
let totalSalary = 0;
for (const p of people) { 
　totalSalary += p.salary;
}
let averageAge = 0;
for (const p of people) {
　averageAge += p.age;
}
averageAge = averageAge / people.length;
```

> [!note] 动机
> 1. **"你常常能见到一些身兼多职的循环，它们一次做了两三件事情，不为别的，就因为这样可以只循环一次。"**
> 2. **但如果你在一次循环中做了两件不同的事，那么每当需要修改循环时，你都得同时理解这两件事情。如果能够将循环拆分，让一个循环只做一件事情，那就能确保每次修改时你只需要理解要修改的那块代码的行为就可以了。**
> 3. **拆分循环还能让每个循环更容易使用。**
>    - **如果一个循环只计算一个值，那么它直接返回该值即可**；
>    - **但如果循环做了太多件事，那就只得返回结构型数据或者通过局部变量传值了。**
>    - **因此，一般拆分循环后，我还会紧接着对拆分得到的循环应用提炼函数（106）。**

> [!warning] 关于"执行两次循环"的不安（作者的答复）
> **这项重构手法可能让许多程序员感到不安，因为它会迫使你执行两次循环。对此，我一贯的建议也与 2.8 节里所明确指出的一致：先进行重构，然后再进行性能优化。**
> - **我得先让代码结构变得清晰，才能做进一步优化；**
> - **如果重构之后该循环确实成了性能的瓶颈，届时再把拆开的循环合到一起也很容易。**
> - **但实际情况是，即使处理的列表数据更多一些，循环本身也很少成为性能瓶颈，更何况拆分出循环来通常还使一些更强大的优化手段变得可能。**

> [!tip] 做法（逐步）
> 1. **复制一遍循环代码。**
> 2. **识别并移除循环中的重复代码，使每个循环只做一件事。**
> 3. **测试。**
> 4. **完成循环拆分后，考虑对得到的每个循环应用提炼函数（106）。**

#### 范例：总薪水 + 最年轻员工年龄（p300）

**起点：**

```javascript
let youngest = people[0] ? people[0].age : Infinity; 
let totalSalary = 0;
for (const p of people) {
　if (p.age < youngest) youngest = p.age; 
　totalSalary += p.salary;
}
return `youngestAge: ${youngest}, totalSalary: ${totalSalary}`;
```

**第 1 步：复制一遍循环代码。**

```javascript
let youngest = people[0] ? people[0].age : Infinity; 
let totalSalary = 0;
for (const p of people) {
　if (p.age < youngest) youngest = p.age; 
　totalSalary += p.salary;
}
for (const p of people) {
　if (p.age < youngest) youngest = p.age; 
　totalSalary += p.salary;
}
return `youngestAge: ${youngest}, totalSalary: ${totalSalary}`;
```

**第 2 步：删除循环中重复的计算逻辑（否则会累加出错误的结果）。**

> **"如果循环中的代码没有副作用，那便可以先留着它们不删除，可惜上述例子并不符合这种情况。"**

```javascript
let youngest = people[0] ? people[0].age : Infinity; 
let totalSalary = 0;
for (const p of people) {
　if (p.age < youngest) youngest = p.age;
　totalSalary += p.salary;
}
for (const p of people) {
　if (p.age < youngest) youngest = p.age;
　totalSalary += p.salary;
}
return `youngestAge: ${youngest}, totalSalary: ${totalSalary}`;
```

**第 3 步：用移动语句（223）把与循环相关的变量先搬移到一起（为提炼函数做准备）。**

```javascript
let totalSalary = 0;
for (const p of people) {
　totalSalary += p.salary;
}
let youngest = people[0] ? people[0].age : Infinity;
for (const p of people) {
　if (p.age < youngest) youngest = p.age;
}
return `youngestAge: ${youngest}, totalSalary: ${totalSalary}`;
```

**第 4 步：应用提炼函数（106）。**

```javascript
return `youngestAge: ${youngestAge()}, totalSalary: ${totalSalary()}`;
function totalSalary() {
　let totalSalary = 0;
　for (const p of people) {
　　totalSalary += p.salary;
　}
　return totalSalary;
}
function youngestAge() {
　let youngest = people[0] ? people[0].age : Infinity;
　for (const p of people) {
　　if (p.age < youngest) youngest = p.age;
　}
　return youngest;
}
```

**第 5 步（进一步）：对累加计算用以管道取代循环（231），对最年轻年龄用替换算法（195）。**

```javascript
return `youngestAge: ${youngestAge()}, totalSalary: ${totalSalary()}`; 
function totalSalary() {
　return people.reduce((total,p) => total + p.salary, 0);
}
function youngestAge() {
　return Math.min(...people.map(p => p.age));
}
```

> **"对于像 `totalSalary` 这样的累加计算，我绝少能抵挡得住进一步使用以管道取代循环（231）重构它的诱惑；而对于 `youngestAge` 的计算，显然可以用替换算法（195）替之以更好的算法。"**

---

### 8.8 以管道取代循环（Replace Loop with Pipeline）（p303）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 231 |
| **第 2 版新增** | 体现第 2 版"函数式编程影响"的典型手法 |

**速览：**

```javascript
// 重构前
const names = [];
for (const i of input) {
  if (i.job === "programmer") 
    names.push(i.name);
}
// 重构后
const names = input
  .filter(i => i.job === "programmer")
  .map(i => i.name)
;
```

> [!abstract] 动机
> 1. **"与大多数程序员一样，我入行的时候也有人告诉我，迭代一组集合时得使用循环。不过时代在发展，如今越来越多的编程语言都提供了更好的语言结构来处理迭代过程，这种结构就叫作集合管道（collection pipeline）。"**
> 2. **集合管道[mf-cp] 是这样一种技术：它允许我使用一组运算来描述集合的迭代过程，其中每种运算接收的入参和返回值都是一个集合。**
> 3. **最常见的两种运算**：
>    - **`map` 运算**：用一个函数作用于输入集合的**每一个元素**上，将集合**变换**成另外一个集合。
>    - **`filter` 运算**：用一个函数从输入集合中**筛选出符合条件的元素子集**。
>    - **运算得到的集合可以供管道的后续流程使用。**
> 4. **"我发现一些逻辑如果采用集合管道来编写，代码的可读性会更强——我只消从头到尾阅读一遍代码，就能弄清对象在管道中间的变换过程。"**

> [!tip] 做法（逐步）
> 1. **创建一个新变量，用以存放参与循环过程的集合。**
>    - **也可以简单地复制一个现有的变量赋值给新变量。**
> 2. **从循环顶部开始，将循环里的每一块行为依次搬移出来，在上一步创建的集合变量上用一种管道运算替代之。每次修改后运行测试。**
> 3. **搬移完循环里的全部行为后，将循环整个删除。**
>    - **如果循环内部通过累加变量来保存结果，那么移除循环后，将管道运算的最终结果赋值给该累加变量。**

#### 范例：CSV 中筛选印度办公室（p304）

**数据：**

```
office, country, telephone 
Chicago, USA, +1 312 373 1000
Beijing, China, +86 4008 900 505
Bangalore, India, +91 80 4064 9570
Porto Alegre, Brazil, +55 51 3079 3550
Chennai, India, +91 44 660 44766
... (more data follows)
```

**起点：**

```javascript
function acquireData(input) { 
　const lines = input.split("\n");
　let firstLine = true;
　const result = [];
　for (const line of lines) {
　　if (firstLine) {
　　　firstLine = false; 
　　　continue;
　　}
　　if (line.trim() === "") continue; 
　　const record = line.split(",");
　　if (record[1].trim() === "India") {
　　　result.push({city: record[0].trim(), phone: record[2].trim()});
　　}
　}
　return result;
}
```

**第 1 步：创建独立变量存放参与循环的集合。**

```javascript
　const loopItems = lines
　for (const line of loopItems) {
```

**第 2 步：循环第一部分是忽略 CSV 第一行 → 用 `slice` 替代。**

```javascript
　const loopItems = lines
　　　　.slice(1);
　for (const line of loopItems) {
　　if (firstLine) {
　　　firstLine = false;
　　　continue;
　　}
　　if (line.trim() === "") continue; 
　　const record = line.split(",");
　　if (record[1].trim() === "India") {
　　　result.push({city: record[0].trim(), phone: record[2].trim()});
　　}
　}
```

> **"从循环中删除代码还有一个好处，那就是 `firstLine` 这个控制变量也可以一并移除了——无论何时，删除控制变量总能使我身心愉悦。"**

**第 3 步：移除空行 → 用 `filter` 替代。**

```javascript
　const loopItems = lines
　　　　.slice(1)
　　　　.filter(line => line.trim() !== "")
　　　　;
　for (const line of loopItems) {
　　if (line.trim() === "") continue;
　　const  record = line.split(",");
　　if (record[1].trim() === "India") {
　　　result.push({city: record[0].trim(), phone: record[2].trim()});
　　}
　}
```

> **"编写管道运算时，我喜欢让结尾的分号单占一行，这样方便调整管道的结构。"**

**第 4 步：把一行转换成数组 → 用 `map` 替代。**

> **"然后我们还发现，原来的 `record` 命名其实有误导性，它没有体现出'转换得到的结果是数组'这个信息，不过既然现在还在做其他重构，先不动它会比较安全，回头再为它改名也不迟。"**

```javascript
　const loopItems = lines
　　　　.slice(1)
　　　　.filter(line => line.trim() !== "")
　　　　.map(line => line.split(","))
　　　　;
　for (const line of loopItems) { 
　　const record = line;.split(",");
　　if (record[1].trim() === "India") {
　　　result.push({city: record[0].trim(), phone: record[2].trim()});
　　}
　}
```

**第 5 步：筛选印度办公室 → 又一个 `filter`。**

```javascript
　const loopItems = lines
　　　　.slice(1)
　　　　.filter(line => line.trim() !== "")
　　　　.map(line => line.split(","))
　　　　.filter(record => record[1].trim() === "India")
　　　　;
　for (const line of loopItems) { 
　　const record = line;
　　if (record[1].trim() === "India") {
　　　result.push({city: record[0].trim(), phone: record[2].trim()});
　　}
　}
```

**第 6 步：把结果映射成需要的记录格式 → `map`。**

```javascript
　const loopItems = lines
　　　　.slice(1)
　　　　.filter(line => line.trim() !== "")
　　　　.map(line => line.split(","))
　　　　.filter(record => record[1].trim() === "India")
　　　　.map(record => ({city: record[0].trim(), phone: record[2].trim()}))
　　　　;
　for (const line of loopItems) { 
　　const record = line; 
　　result.push(line);
　}
```

**第 7 步：循环剩下的唯一作用就是对累加变量赋值 → 把管道结果直接赋给累加变量，删除整个循环。**

```javascript
function acquireData(input) { 
　const lines = input.split("\n"); 
　const result = lines
　　　　.slice(1)
　　　　.filter(line => line.trim() !== "")
　　　　.map(line => line.split(","))
　　　　.filter(record => record[1].trim() === "India")
　　　　.map(record => ({city: record[0].trim(), phone: record[2].trim()}))
　　　　;
　return result;
}
```

**第 8 步（清理）：内联 `result` 变量、为函数变量改名、调整布局使其读起来像个表格。**

```javascript
function acquireData(input) { 
　const lines = input.split("\n"); 
　return lines
　　　　.slice (1)
　　　　.filter (line => line.trim() !== "")
　　　　.map   (line => line.split(","))
　　　　.filter (fields => fields[1].trim() === "India")
　　　　.map   (fields => ({city: fields[0].trim(), phone: fields[2].trim()}))
　　　　;
}
```

> **"我还想过是否要内联 `lines` 变量，但我感觉它还算能解释该行代码的意图，因此我还是将它留在了原处。"**
> **延伸阅读**：更多用集合管道替代循环的案例，见作者文章 *"Refactoring with Loops and Collection Pipelines"[mf-ref-pipe]*。

---

### 8.9 移除死代码（Remove Dead Code）（p309）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 237 |

**速览：**

```javascript
if(false) { 
  doSomethingThatUsedToMatter();
}
```

> [!abstract] 动机
> 1. **"事实上，我们部署到生产环境甚至是用户设备上的代码，从来未因代码量太大而产生额外费用。就算有几行用不上的代码，似乎也不会因此拖慢系统速度，或者占用过多的内存，大多数现代的编译器还会自动将无用的代码移除。"**
> 2. **但当你尝试阅读代码、理解软件的运作原理时，无用代码确实会带来很多额外的思维负担。**
>    - **它们周围没有任何警示或标记能告诉程序员，让他们能够放心忽略这段函数，因为已经没有任何地方使用它了。**
>    - **当程序员花费了许多时间，尝试理解它的工作原理时，却发现无论怎么修改这段代码都无法得到期望的输出。**
> 3. **一旦代码不再被使用，我们就该立马删除它。**
>    - **"有可能以后又会需要这段代码，但我从不担心这种情况；就算真的发生，我也可以从版本控制系统里再次将它翻找出来。"**
>    - **"如果我真的觉得日后它极有可能再度启用，那还是要删掉它，只不过可以在代码里留一段注释，提一下这段代码的存在，以及它被移除的那个提交版本号——但老实讲，我已经记不得我上次撰写这样的注释是什么时候了，当然也未曾因为不写而感到过遗憾。"**
> 4. **关于"注释掉"的旧做法**：**"在以前，业界对于死代码的处理态度多是注释掉它。在版本控制系统还未普及、用起来又不太方便的年代，这样做有其道理；但现在版本控制系统已经相当普及。如今哪怕是一个极小的代码库我都会把它放进版本控制，这些无用代码理应可以放心清理了。"**

> [!tip] 做法（逐步）
> 1. **如果死代码可以从外部直接引用，比如它是一个独立的函数时，先查找一下还有无调用点。**
> 2. **将死代码移除。**
> 3. **测试。**

> [!question] 第 8 章自测
> 1. 搬移函数时，为什么"先搬移被它调用的函数"？传值还是传对象，作者的判断标准是什么？
> 2. 搬移字段的三个信号是什么？为什么"类"比"裸记录"更容易搬移字段？
> 3. 搬移字段到共享对象时，什么情况下这**就不叫重构了**？作者用什么手段来确认？
> 4. 搬移语句到函数 vs 搬移语句到调用者：各自的做法中"提炼 + 内联 + 改名"的顺序是什么？
> 5. 移动语句的四条"不允许"分别是什么？为什么"命令与查询分离"对这个手法价值不菲？
> 6. 拆分循环为什么值得"执行两次循环"？作者的一贯建议是什么？
> 7. 以管道取代循环的做法要点是什么？为什么作者让结尾分号单占一行？

---

## 第四篇 重新组织数据（第 9 章，p311）

> [!abstract] 第 9 章开篇（p311）
> **"数据结构在程序中扮演着重要的角色，所以毫不意外，我有一组重构手法专门用于数据结构的组织。"**
> - **将一个值用于多个不同的用途，这就是催生混乱和 bug 的温床** → 用 **拆分变量（240）** 将不同用途分开。
> - **给变量起个好名字不容易但又非常重要** → 常用 **变量改名（137）**。
> - **但有些多余的变量最好是彻底消除掉** → 比如通过 **以查询取代派生变量（248）**。
> - **引用和值的混淆经常会造成问题** → 用 **将引用对象改为值对象（252）** 和 **将值对象改为引用对象（256）** 在两者之间切换。


> [!question] 第 9 章自测（先看题，答不出再往下翻）
> 1. 一个变量"被赋值多次"在什么情况下是**合理的**、不需要拆分？
> 2. 拆分变量时，为什么作者要把新变量声明成 `const`？
> 3. 字段改名的"最重量级做法"要动哪 **4 个地方**？为什么它反而**降低**了重构难度？
> 4. 以查询取代派生变量时，作者为什么要**先放一个断言**再改读取点？
> 5. 引用对象 vs 值对象：更新内部对象属性时，两者的操作差异是什么？什么情况下**不该**把引用改成值？

---

### 9.1 拆分变量（Split Variable）（p312）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 移除对参数的赋值（Remove Assignments to Parameters） |
| **曾用名** | 分解临时变量（Split Temp） |
| **原书交叉引用页码** | 240 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
let temp = 2 * (height + width);
console.log(temp);
temp = height * width;
console.log(temp);
// 重构后
const perimeter = 2 * (height + width);
console.log(perimeter);
const area = height * width;
console.log(area);
```

> [!note] 动机
> 1. **变量有各种不同的用途，其中某些用途会很自然地导致临时变量被多次赋值。** 两个典型例子：
>    - **循环变量（loop variable）**：会随循环的每次运行而改变，例如 `for (let i=0; i<10; i++)` 语句中的 `i`；
>    - **结果收集变量（collecting variable）**：负责将"通过整个函数的运算"而构成的某个值收集起来。
> 2. **除了这两种情况，还有很多变量用于保存一段冗长代码的运算结果，以便稍后使用。这种变量应该只被赋值一次。**
> 3. **如果它们被赋值超过一次，就意味它们在函数中承担了一个以上的责任。如果变量承担多个责任，它就应该被替换（分解）为多个变量，每个变量只承担一个责任。**
> 4. **同一个变量承担两件不同的事情，会令代码阅读者糊涂。**

> [!tip] 做法（逐步）
> 1. **在待分解变量的声明及其第一次被赋值处，修改其名称。**
> 2. **如果稍后的赋值语句是"`i = i + 某表达式`形式"，意味着这是一个结果收集变量，就不要分解它。** 结果收集变量常用于**累加、字符串拼接、写入流或者向集合添加元素**。
> 3. **如果可能的话，将新的变量声明为不可修改。**
> 4. **以该变量的第二次赋值动作为界，修改此前对该变量的所有引用，让它们引用新变量。**
> 5. **测试。**
> 6. **重复上述过程。每次都在声明处对变量改名，并修改下次赋值之前的引用，直至到达最后一处赋值。**

> [!warning] 易错点：别把"结果收集变量"当成分解对象
> 判断标准只有一条：**赋值语句的形式是不是 `i = i + 某表达式`**。是 → 它在"收集"结果，属于累加/拼接/写流/加集合，**不要拆**；不是（如 `acc = 全新表达式`）→ 它换了含义，必须拆。

#### 范例：苏格兰布丁运动的距离（p313）

**起点（牛顿第二定律）：静止的苏格兰布丁受初始力开始运动，一段时间后第二个力再次加速。**

```javascript
function distanceTravelled (scenario, time) {
　let result;
　let acc = scenario.primaryForce / scenario.mass;
　let primaryTime = Math.min(time, scenario.delay);
　result = 0.5 * acc * primaryTime * primaryTime;
　let secondaryTime = time - scenario.delay;
　if (secondaryTime > 0) {
　　let primaryVelocity = acc * scenario.delay;
　　acc = (scenario.primaryForce + scenario.secondaryForce) / scenario.mass;
　　result += primaryVelocity * secondaryTime + 0.5 * acc * secondaryTime * secondaryTime;
　}
　return result;
}
```

> [!note] 观察点
> **`acc` 被赋值两次，因此承担两个责任：① 保存第一个力造成的初始加速度；② 保存两个力共同造成的加速度。** 这就是要分解的东西。

**第 1 步：在函数开始处改名，并把新变量声明为 `const`；把新变量声明之后、第二次赋值之前的所有引用改用新变量；在第二次赋值处重新声明 `acc`。**

```javascript
function distanceTravelled (scenario, time) {
　let result;
　const primaryAcceleration = scenario.primaryForce / scenario.mass;
　let primaryTime = Math.min(time, scenario.delay);
　result = 0.5 * primaryAcceleration * primaryTime * primaryTime;
　let secondaryTime = time - scenario.delay;
　if (secondaryTime > 0) {
　　let primaryVelocity = primaryAcceleration * scenario.delay;
　　let acc = (scenario.primaryForce + scenario.secondaryForce) / scenario.mass;
　　result += primaryVelocity * secondaryTime + 0.5 * acc * secondaryTime * secondaryTime;
　}
　return result;
}
```

**第 2 步：继续处理第二次赋值——这次把原变量完全删掉，代之以承担第二个责任的新变量。**

```javascript
function distanceTravelled (scenario, time) {
　let result;
　const primaryAcceleration = scenario.primaryForce / scenario.mass;
　let primaryTime = Math.min(time, scenario.delay);
　result = 0.5 * primaryAcceleration * primaryTime * primaryTime;
　let secondaryTime = time - scenario.delay;
　if (secondaryTime > 0) {
　　let primaryVelocity = primaryAcceleration * scenario.delay;
　　const secondaryAcceleration = (scenario.primaryForce + scenario.secondaryForce) / scenario.mass;
　　result += primaryVelocity * secondaryTime +
　　　0.5 * secondaryAcceleration * secondaryTime * secondaryTime;
　}
　return result;
}
```

> [!info] 建议复习原书提示框：第 314 页 - "符号高亮"
> **核心结论**：**如果编辑器能高亮显示一个符号在函数内或文件内出现的所有位置，理解变量被如何使用会相当便利**——大部分现代编辑器都可以轻松做到。这是手工做拆分变量时的效率前提。

> [!abstract] 作者原话收尾
> **"现在，这段代码肯定可以让你想起更多其他重构手法。尽情享受吧。（我敢保证，这比吃苏格兰布丁强多了——你知道他们都在里面放了些什么东西吗？）"**

#### 范例：对输入参数赋值（p315）

**另一种情况：变量以输入参数的形式声明，又在函数内部被再次赋值。**

```javascript
// 重构前
function discount (inputValue, quantity) {
　if (inputValue > 50) inputValue = inputValue - 2;
　if (quantity > 100) inputValue = inputValue - 1;
　return inputValue;
}
```

> [!note] 问题所在
> **`inputValue` 有两个用途：既是函数的输入，也负责把结果带回给调用方。**（由于 JavaScript 的参数是**按值传递**的，函数内部对 `inputValue` 的修改不会影响调用方。）

**第 1 步：拆分 `inputValue`。**

```javascript
function discount (originalInputValue, quantity) {
　let inputValue = originalInputValue;
　if (inputValue > 50) inputValue = inputValue - 2;
　if (quantity > 100) inputValue = inputValue - 1;
　return inputValue;
}
```

**第 2 步：用变量改名（137）给两个变量换上更好的名字。**

```javascript
function discount (inputValue, quantity) {
　let result = inputValue;
　if (inputValue > 50) result = result - 2;
　if (quantity > 100) result = result - 1;
　return result;
}
```

> [!warning] 一个容易被忽略的细节（作者解释）
> 第 2 步中作者**修改了第二行代码，把 `inputValue` 作为判断条件的基准数据**。**虽说这里用 `inputValue` 还是 `result` 效果都一样，但在作者看来，这行代码的含义是"根据原始输入值做判断，然后修改结果值"，而不是"根据当前结果值做判断"——尽管两者的效果恰好一样。**

---

### 9.2 字段改名（Rename Field）（p316）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 本章开篇未给出（正文引用的相关手法页码：封装记录 162、改变函数声明 124、函数改名 124） |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
class Organization {
  get name() {...}
}
// 重构后
class Organization {
  get title() {...}
}
```

> [!note] 动机
> 1. **命名很重要，对于程序中广泛使用的记录结构，其中字段的命名格外重要。**
> 2. **Fred Brooks 的名言："只给我看你的工作流程却隐藏表单，我将仍然一头雾水。但是如果你给我展示表单，或许不需要流程图，就能柳暗花明。"** 作者补注：现在已经不太有人画流程图了，但**道理还是一样的——数据结构是理解程序行为的关键**。
> 3. **既然数据结构如此重要，就很有必要保持它们的整洁。** 在一个软件上做的工作越多，对数据的理解就越深，所以很有必要把加深的理解融入程序中。
> 4. **记录结构中的字段可能需要改名，类的字段也一样。在类的使用者看来，取值和设值函数就等于是字段。对这些函数的改名，跟裸记录结构的字段改名一样重要。**

> [!tip] 做法（逐步）
> 1. **如果记录的作用域较小，可以直接修改所有该字段的代码，然后测试。后面的步骤就都不需要了。**
> 2. **如果记录还未封装，请先使用封装记录（162）。**
> 3. **在对象内部对私有字段改名，对应调整内部访问该字段的函数。**
> 4. **测试。**
> 5. **如果构造函数的参数用了旧的字段名，运用改变函数声明（124）将其改名。**
> 6. **运用函数改名（124）给访问函数改名。**

#### 范例：给字段改名（p317）

**起点是一个常量：**

```javascript
const organization = {name: "Acme Gooseberries", country: "GB"};
```

**第 1 步：由于该对象被很多地方使用，且有些代码会更新 `name` 字段，先用封装记录（162）封装。**

```javascript
class Organization {
　constructor(data) {
　　this._name = data.name;
　　this._country = data.country;
　}
　get name()　{return this._name;}
　set name(aString) {this._name = aString;}
　get country()　{return this._country;}
　set country(aCountryCode) {this._country = aCountryCode;}
}
const organization = new Organization({name: "Acme Gooseberries", country: "GB"});
```

> [!note] 为什么要先封装——4 个改动点
> **对字段改名时，有 4 个地方需要留意：取值函数、设值函数、构造函数以及内部数据结构。**
> 听起来似乎增加了工作量，**但现在可以分别小步修改这 4 处，而不必一次修改所有地方，所以其实是降低了重构的难度。**

> [!warning] 作者的反直觉结论
> **"小步修改就意味着每一步出错的可能性大大减小，因此会省掉很多工作量——如果我从不犯错，小步前进不会节省工作量；但'从不犯错'这样的梦，我很久以前就已经不做了。"**
> **何时用全套重量级做法由你自己判断——如果在重构过程中破坏了测试，作者通常视之为一个信号，说明需要改用更渐进的方式来重构。**

**第 2 步：在对象内部对私有字段改名（`_name` → `_title`），调整取值/设值函数。**

```javascript
class Organization {
　constructor(data) {
　　this._title = data.name;
　　this._country = data.country;
　}
　get name()　{return this._title;}
　set name(aString) {this._title = aString;}
　get country()　{return this._country;}
　set country(aCountryCode) {this._country = aCountryCode;}
}
```

**第 3 步：让构造函数同时接受新旧两个名字（新名字优先），以便调用方逐个迁移。**

```javascript
class Organization {
　constructor(data) {
　　this._title = (data.title !== undefined) ? data.title : data.name;
　　this._country = data.country;
　}
　get name()　　　　{return this._title;}
　set name(aString) {this._title = aString;}
　get country()　　 {return this._country;}
　set country(aCountryCode) {this._country = aCountryCode;}
}
// 调用方逐一改为：
const organization = new Organization({title: "Acme Gooseberries", country: "GB"});
```

**第 4 步：调用方全部迁移后，去掉构造函数中对 `name` 的支持。**

```javascript
class Organization {
　constructor(data) {
　　this._title = data.title;
　　this._country = data.country;
　}
　get name()　　　　{return this._title;}
　set name(aString) {this._title = aString;}
　get country()　　 {return this._country;}
　set country(aCountryCode) {this._country = aCountryCode;}
}
```

**第 5 步：对每个访问函数运用函数改名（124）。**

```javascript
class Organization {
　constructor(data) {
　　this._title = data.title;
　　this._country = data.country;
　}
　get title()  {return this._title;}
　set title(aString) {this._title = aString;}
　get country()  　{return this._country;}
　set country(aCountryCode) {this._country = aCountryCode;}
}
```

> [!info] 不可变数据结构的捷径
> **有些编程语言允许将数据结构声明为不可变。在这种情况下，可以把旧字段的值复制到新名字下，逐一修改使用方代码，然后删除旧字段。**
> **核心结论**：**对于可变的数据结构，重复数据会招致灾难；而不可变的数据结构则没有这些麻烦。这也是大家愿意使用不可变数据的原因。**

---

### 9.3 以查询取代派生变量（Replace Derived Variable with Query）（p320）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 248 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
get discountedTotal() {return this._discountedTotal;}
set discount(aNumber) {
　const old = this._discount;
　this._discount = aNumber;
　this._discountedTotal += old - aNumber;
}
// 重构后
get discountedTotal() {return this._baseTotal - this._discount;}
set discount(aNumber) {this._discount = aNumber;}
```

> [!note] 动机
> 1. **可变数据是软件中最大的错误源头之一。** 对数据的修改常常导致代码的各个部分以丑陋的形式互相耦合：**在一处修改数据，却在另一处造成难以发现的破坏。**
> 2. **很多时候完全去掉可变数据并不现实，但作者强烈建议：尽量把可变数据的作用域限制在最小范围。**
> 3. **有些变量其实可以很容易地随时计算出来。如果能去掉这些变量，也算朝着消除可变性的方向迈出了一大步。** 好处是：**计算常能更清晰地表达数据的含义，而且避免了"源数据修改时忘了更新派生变量"的错误。**

> [!warning] 合理的例外情况（不要无脑消除派生变量）
> **如果计算的源数据是不可变的，并且我们可以强制要求计算的结果也是不可变的，那么就不必重构消除计算得到的派生变量。**
> 因此**"根据源数据生成新数据结构"的变换操作可以保持不变**，即便可以将其替换为计算操作。
> 这是**两种不同的编程风格**：
>
> | 风格 | 做法 | 适用场景 |
> | --- | --- | --- |
> | **对象风格** | 把一系列计算得出的属性包装在数据结构中 | **源数据会被修改**，必须负责管理派生数据结构的整个生命周期 |
> | **函数风格** | 将一个数据结构变换为另一个数据结构 | **源数据不可变**，或**派生数据用过即弃** |

> [!tip] 做法（逐步）
> 1. **识别出所有对变量做更新的地方。如有必要，用拆分变量（240）分割各个更新点。**
> 2. **新建一个函数，用于计算该变量的值。**
> 3. **用引入断言（302）断言该变量和计算函数始终给出同样的值。**
> 4. **如有必要，用封装变量（132）将这个断言封装起来。**
> 5. **测试。**
> 6. **修改读取该变量的代码，令其调用新建的函数。**
> 7. **测试。**
> 8. **用移除死代码（237）去掉变量的声明和赋值。**

#### 范例：ProductionPlan 的 production（p321）

**起点——"虽小，却完美展示了代码的丑陋"：**

```javascript
class ProductionPlan...
get production() {return this._production;}
applyAdjustment(anAdjustment) {
　this._adjustments.push(anAdjustment);
　this._production += anAdjustment.amount;
}
```

> [!note] 丑在哪里
> **"丑与不丑，全在观者。我看到的丑陋之处是重复——不是常见的代码重复，而是数据的重复。"**
> 对生产计划做调整时，**不光要把调整的信息保存下来，还要根据调整信息修改一个累计值——后者完全可以即时计算，而不必每次更新。**

**第 1 步：用引入断言（302）验证"可以即时计算"这个猜想（作者自称"我是个谨慎的人"）。**

```javascript
class ProductionPlan...
get production() {
　assert(this._production === this.calculatedProduction);
　return this._production;
}
get calculatedProduction() {
　return this._adjustments
　　.reduce((sum, a) => sum + a.amount, 0);
}
```

**第 2 步：运行测试。如果断言没有失败，就不再返回该字段，改为返回即时计算的结果。**

```javascript
class ProductionPlan...
get production() {
  assert(this._production === this.calculatedProduction);
  return this.calculatedProduction;
}
```

**第 3 步：用内联函数（115）把计算逻辑内联到 `production` 函数内。**

```javascript
class ProductionPlan...
get production() {
  return this._adjustments
    .reduce((sum, a) => sum + a.amount, 0);
}
```

**第 4 步：用移除死代码（237）扫清使用旧变量的地方。**

```javascript
class ProductionPlan...
applyAdjustment(anAdjustment) {
  this._adjustments.push(anAdjustment);
  this._production += anAdjustment.amount;
}
```

#### 范例：不止一个数据来源（p322）

**起点：累计值受多个数据来源影响（构造函数传入初始值）。**

```javascript
class ProductionPlan...
constructor (production) {
　this._production = production;
　this._adjustments = [];
}
get production() {return this._production;}
applyAdjustment(anAdjustment) {
　this._adjustments.push(anAdjustment);
　this._production += anAdjustment.amount;
}
```

> [!warning] 为什么不能直接加断言
> **如果照上面的方式运用引入断言（302），只要 `production` 的初始值不为 0，断言就会失败。**
> 解法：**必须先运用拆分变量（240），把"初始值"和"累计增量"拆开。**

**第 1 步：拆分变量——`_initialProduction` + `_productionAccumulator`。**

```javascript
constructor (production) {
　this._initialProduction = production;
　this._productionAccumulator = 0;
　this._adjustments = [];
}
get production() {
　return this._initialProduction + this._productionAccumulator;
}
```

**第 2 步：现在才可以使用引入断言（302）。**

```javascript
class ProductionPlan...
get production() {
　assert(this._productionAccumulator === this.calculatedProductionAccumulator);
　return this._initialProduction + this._productionAccumulator;
}
get calculatedProductionAccumulator() {
　return this._adjustments
　　.reduce((sum, a) => sum + a.amount, 0);
}
```

> [!note] 与前一范例的差异
> **接下来的步骤跟前一个范例一样；不过作者更愿意保留 `calculatedProductionAccumulator` 这个属性，而不把它内联消去。**

---

### 9.4 将引用对象改为值对象（Change Reference to Value）（p324）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 252 |
| **反向重构** | 将值对象改为引用对象（9.5，交叉引用 256） |

**速览：**

```javascript
// 重构前（引用对象：原地修改内部对象）
class Product {
  applyDiscount(arg) {this._price.amount -= arg;}
// 重构后（值对象：整个替换）
class Product {
  applyDiscount(arg) {
    this._price = new Money(this._price.amount - arg, this._price.currency);
  }
```

> [!note] 动机
> 1. **在把一个对象（或数据结构）嵌入另一个对象时，位于内部的这个对象可以被视为引用对象，也可以被视为值对象。**
> 2. **两者最明显的差异在于如何更新内部对象的属性：**
>
> | 视角 | 更新内部对象属性时的做法 |
> | --- | --- |
> | **引用对象** | **保留原对象不动，更新内部对象的属性**（原地改） |
> | **值对象** | **替换整个内部对象**，新换上的对象会有你想要的属性值 |
>
> 3. **如果把一个字段视为值对象，我可以把内部对象的类也变成值对象 [mf-vo]。**
> 4. **值对象通常更容易理解，主要因为它们是不可变的。** 一般说来，不可变的数据结构处理起来更容易：
>    - **可以放心地把不可变的数据值传给程序的其他部分，而不必担心对象中包装的数据被偷偷修改；**
>    - **可以在程序各处复制值对象，而不必操心维护内存链接；**
>    - **值对象在分布式系统和并发系统中尤为有用。**

> [!warning] 何时**不应该**使用本手法
> **如果想在几个对象之间共享一个对象，以便几个对象都能看见对共享对象的修改，那么这个共享的对象就应该是引用。**

> [!tip] 做法（逐步）
> 1. **检查重构目标是否为不可变对象，或者是否可修改为不可变对象。**
> 2. **用移除设值函数（331）逐一去掉所有设值函数。**
> 3. **提供一个基于值的相等性判断函数，在其中使用值对象的字段。**
>    - **大多数编程语言都提供了可覆写的相等性判断函数。通常你还必须同时覆写生成散列码的函数。**

#### 范例：Person 与 TelephoneNumber（p325）

**起点（这是提炼类（182）留下的结果）：**

```javascript
class Person...
constructor() {
　this._telephoneNumber = new TelephoneNumber();
}
get officeAreaCode()　　{return this._telephoneNumber.areaCode;}
set officeAreaCode(arg) {this._telephoneNumber.areaCode = arg;}
get officeNumber()　　{return this._telephoneNumber.number;}
set officeNumber(arg) {this._telephoneNumber.number = arg;}
class TelephoneNumber...
get areaCode()    {return this._areaCode;}
set areaCode(arg) {this._areaCode = arg;}
get number()    {return this._number;}
set number(arg) {this._number = arg;}
```

> [!note] 时机
> **趁着还只有一个指向新类的引用，现在是时候使用"将引用对象改为值对象"将其变成值对象。**

**第 1 步：把 `TelephoneNumber` 变成不可变的——移除设值函数（331）。其第一步是用改变函数声明（124）把两个字段的初始值加到构造函数中，并迫使构造函数调用设值函数。**

```javascript
class TelephoneNumber...
constructor(areaCode, number) {
  this._areaCode = areaCode;
  this._number = number;
}
```

**第 2 步：逐一查看设值函数的调用者，将其改为"重新赋值整个对象"。先从地区代码开始。**

```javascript
class Person...
get officeAreaCode()    {return this._telephoneNumber.areaCode;}
set officeAreaCode(arg) {
　this._telephoneNumber = new TelephoneNumber(arg, this.officeNumber);
}
get officeNumber()　  {return this._telephoneNumber.number;}
set officeNumber(arg) {this._telephoneNumber.number = arg;}
```

**第 3 步：对其他字段重复上述步骤。**

```javascript
class Person...
get officeAreaCode()    {return this._telephoneNumber.areaCode;}
set officeAreaCode(arg) {
  this._telephoneNumber = new TelephoneNumber(arg, this.officeNumber);
}
get officeNumber()    {return this._telephoneNumber.number;}
set officeNumber(arg) {
　this._telephoneNumber = new TelephoneNumber(this.officeAreaCode, arg);
}
```

**第 4 步：提供基于值的相等性判断。**

```javascript
class TelephoneNumber...
equals(other) {
　if (!(other instanceof TelephoneNumber)) return false;
　return this.areaCode === other.areaCode &&
　　this.number === other.number;
}
```

**对应测试（作者特意用了不寻常的格式，让读者一眼看出上下两次构造函数调用完全一样）：**

```javascript
it('telephone equals', function() {
　assert(　　　　new TelephoneNumber("312", "555-0142")
　　　　 .equals(new TelephoneNumber("312", "555-0142")));
});
```

> [!warning] 易错点：JavaScript 的短板（原文明确指出）
> **"是不是真正的值对象，要看是否基于值判断相等性。在这个领域中，JavaScript 做得不好：语言和核心库都不支持将'基于引用的相等性判断'换成'基于值的相等性判断'。我唯一能做的就是创建自己的 `equals` 函数。"**
> 对比：**在 Ruby 中可以覆写 `==` 运算符；在 Java 中可以覆写 `Object.equals()` 方法。在覆写相等性判断的同时，通常还需要覆写生成散列码的方法（如 Java 的 `Object.hashCode()`），以确保用到散列码的集合在使用值对象时一切正常。**

> [!info] 多客户端时的补充工作
> **如果有多个客户端使用了 `TelephoneNumber` 对象，重构过程还是一样，只是在运用移除设值函数（331）时要修改多处客户端代码。另外，有必要添加几个测试，检查电话号码不相等以及与非电话号码和 `null` 值比较相等性等情况。**

---

### 9.5 将值对象改为引用对象（Change Value to Reference）（p328）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 256 |
| **反向重构** | 将引用对象改为值对象（9.4，交叉引用 252） |

**速览：**

```javascript
// 重构前
let customer = new Customer(customerData);
// 重构后
let customer = customerRepository.get(customerData.id);
```

> [!note] 动机
> 1. **一个数据结构中可能包含多个记录，而这些记录都关联到同一个逻辑数据结构。**（例如：读取一系列订单数据，其中有多条订单属于同一个顾客。）
> 2. **两种处理方式：**
>
> | 视角 | 后果 |
> | --- | --- |
> | **值对象** | **每份订单数据中都会复制顾客的数据** |
> | **引用对象** | **对于一个顾客，只有一份数据结构，会有多个订单与之关联** |
>
> 3. **如果共享的数据永远不修改，两种处理方式都合理。** 把同一份数据复制多次可能造成一点困扰，但这种情况很常见，不会造成太大问题；过多的数据复制可能造成内存占用问题，**但就跟所有性能问题一样，这种情况并不常见**。
> 4. **如果共享的数据需要更新，将其复制多份的做法就会遇到巨大的困难：我必须找到所有的副本，更新所有对象。只要漏掉一个副本没有更新，就会遭遇麻烦的数据不一致。**
> 5. **这种情况下，可以考虑将多份数据副本变成单一的引用，这样对顾客数据的修改就会立即反映在该顾客的所有订单中。**

> [!warning] 本手法带来的必然后果（代价）
> **"把值对象改为引用对象会带来一个结果：对于一个客观实体，只有一个代表它的对象。这通常意味着我会需要某种形式的仓库，在仓库中可以找到所有这些实体对象。只为每个实体创建一次对象，以后始终从仓库中获取该对象。"**

> [!tip] 做法（逐步）
> 1. **为相关对象创建一个仓库（如果还没有这样一个仓库的话）。**
> 2. **确保构造函数有办法找到关联对象的正确实例。**
> 3. **修改宿主对象的构造函数，令其从仓库中获取关联对象。每次修改后执行测试。**

#### 范例：Order 与 Customer（p329）

**起点：`Order` 实例从一个 JSON 文件创建，数据中有顾客 ID，用它创建 `Customer` 对象。**

```javascript
class Order...
constructor(data) {
  this._number = data.number;
  this._customer = new Customer(data.customer);
  // load other data
}
get customer() {return this._customer;}
class Customer...
constructor(id) {
  this._id = id;
}
get id() {return this._id;}
```

> [!note] 问题
> **以这种方式创建的 `Customer` 对象是值对象。如果有 5 个订单都属于 ID 为 123 的顾客，就会有 5 个各自独立的 `Customer` 对象。** 对其中一个的修改不会反映在其他几个身上；想给 `Customer` 增强信息（如从客户服务获取更多资料），**必须用同样的数据更新所有 5 个对象**。
> **"重复的对象总是会让我紧张——用多个对象代表同一个实体（例如一名顾客），这会招致混乱。如果 `Customer` 对象是可变的，问题就更加严重，因为各个对象之间的数据可能不一致。"**

**第 1 步：创建仓库对象 [mf-repos]（存储实体的地方，各应用程序会各有不同；最简单的情况下使用一个仓库对象）。**

```javascript
let _repositoryData;
export function initialize() {
　_repositoryData = {};
　_repositoryData.customers = new Map();
}
export function registerCustomer(id) {
　if (! _repositoryData.customers.has(id))
　　_repositoryData.customers.set(id, new Customer(id));
　return findCustomer(id);
}
export function findCustomer(id) {
　return _repositoryData.customers.get(id);
}
```

> [!note] 仓库的作用
> **仓库对象允许根据 ID 注册顾客，并且对于一个 ID 只会创建一个 `Customer` 对象。** 使用时**可能仓库对象已经存在了，那么就可以直接使用它**。

**第 2 步：弄清楚 `Order` 的构造函数如何获得正确的 `Customer` 对象（本例中很简单，输入数据流里已包含顾客 ID），然后修改构造函数。**

```javascript
class Order...
constructor(data) {
　this._number = data.number;
　this._customer = registerCustomer(data.customer);
　// load other data
}
get customer() {return this._customer;}
```

> [!abstract] 效果
> **现在，如果我在一条订单中修改了顾客信息，就会同步反映在该顾客拥有的所有订单中。**

> [!info] 另一种常见做法（第 331 页补充）
> **我在第一个引用该顾客信息的 `Order` 对象中新建了 `Customer` 对象。另一个常见的做法是：首先获取一份包含所有 `Customer` 对象的列表，将其填入仓库对象，然后在读取 `Order` 对象时关联到对应的 `Customer` 对象。**
> **核心结论**：**如果这样做，那么 `Order` 对象包含的顾客 ID 必须指向一个仓库中已有的 `Customer` 对象，否则就表示程序中有错误。**

> [!warning] 全局仓库的耦合问题（作者明确警告）
> **"上面的代码还有一个问题：构造函数与一个全局的仓库对象耦合。全局对象必须小心对待：它们就像强力的药物，少用一点儿大有益处，用过量就是毒药。"**
> **如果想解决这个问题，可以将仓库对象作为参数传递给构造函数。**

> [!question] 第 9 章手法定位速记
> | 症状 | 用哪个手法 |
> | --- | --- |
> | 一个变量被赋值多次、承担多个责任 | **9.1 拆分变量** |
> | 记录/类字段名字不好，且被广泛使用 | **9.2 字段改名**（先封装记录，再改 4 处） |
> | 变量可以即时算出来却被人肉维护 | **9.3 以查询取代派生变量**（先断言，后替换） |
> | 想在多处共享并看到修改 | 保持**引用对象**；反之改 **9.4 值对象**（不可变） |
> | 数据被复制多份且需要更新 | **9.5 值对象改引用对象**（引入仓库） |

---

## 第五篇 简化条件逻辑（第 10 章，p332）

> [!abstract] 第 10 章开篇（p332）
> **"程序的大部分威力来自条件逻辑，但很不幸，程序的复杂度也大多来自条件逻辑。我经常借助重构把条件逻辑变得更容易理解。"**
> - 复杂的条件表达式 → **分解条件表达式（260）**
> - 需要厘清逻辑组合 → **合并条件表达式（263）**
> - "在主要处理逻辑之前先做检查"的意图 → **以卫语句取代嵌套条件表达式（266）**
> - 一处 switch 逻辑处理了几种情况 → **以多态取代条件表达式（272）**
> - 很多条件逻辑用于处理特殊情况（例如处理 `null` 值），且处理方式大多相同 → **引入特例（289）**（常被称作**引入空对象**）
> - 想明确地表述（以及检查）程序的状态 → **引入断言（302）**（"虽然我很喜欢去除条件逻辑，但……引入断言是一个不错的补充"）

> [!question] 第 10 章自测（先看题，答不出再往下翻）
> 1. 分解条件表达式号称只是**哪个手法的一个应用场景**？为什么要单独强调它？
> 2. 合并条件表达式的第一个前置检查是什么？有副作用时先做哪个重构？
> 3. 顺序执行的条件表达式用什么运算符合并？嵌套的 `if` 呢？
> 4. 卫语句传递的**语义**和 `if/else` 有何不同？作者对"单一出口"规则的态度是什么？
> 5. 以多态取代条件表达式的两种适用场景分别是什么？作者对"所有条件逻辑都应该用多态取代"的态度是什么？

---

### 10.1 分解条件表达式（Decompose Conditional）（p333）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 260 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
if (!aDate.isBefore(plan.summerStart) && !aDate.isAfter(plan.summerEnd))
　charge = quantity * plan.summerRate;
else
　charge = quantity * plan.regularRate + plan.regularServiceCharge;
// 重构后
if (summer())
　charge = summerCharge();
else
　charge = regularCharge();
```

> [!note] 动机
> 1. **"程序之中，复杂的条件逻辑是最常导致复杂度上升的地点之一。"** 必须编写代码检查不同的条件分支，根据不同的条件做不同的事，然后很快就会得到一个相当长的函数。
> 2. **大型函数本身就会使代码的可读性下降，而条件逻辑则会使代码更难阅读。**
> 3. **在带有复杂条件逻辑的函数中，代码（包括检查条件分支的代码和真正实现功能的代码）会告诉我发生的事，但常常让我弄不清楚为什么会发生这样的事，这就说明代码的可读性的确大大降低了。**
> 4. **和任何大块头代码一样，可以将其分解为多个独立的函数，根据每个小块代码的用途为新函数命名。** 对条件逻辑而言，还能带来额外好处：**可以突出条件逻辑，更清楚地表明每个分支的作用，并且突出每个分支的原因。**

> [!warning] 作者的自省（重要定位）
> **"本重构手法其实只是提炼函数（106）的一个应用场景。但我要特别强调这个场景，因为我发现它经常会带来很大的价值。"**

> [!tip] 做法（逐步）
> 1. **对条件判断和每个条件分支分别运用提炼函数（106）手法。**

#### 范例：冬季/夏季不同单价（p333）

**起点：计算购买某样商品的总价（总价 = 数量 × 单价）。**

```javascript
if (!aDate.isBefore(plan.summerStart) && !aDate.isAfter(plan.summerEnd))
　charge = quantity * plan.summerRate;
else
　charge = quantity * plan.regularRate + plan.regularServiceCharge;
```

**第 1 步：把条件判断提炼到一个独立的函数中。**

```javascript
if (summer())
　charge = quantity * plan.summerRate;
else
　charge = quantity * plan.regularRate + plan.regularServiceCharge;
function summer() {
　return !aDate.isBefore(plan.summerStart) && !aDate.isAfter(plan.summerEnd);
}
```

**第 2 步：提炼条件判断为真的分支。**

```javascript
if (summer())
　charge = summerCharge();
else
　charge = quantity * plan.regularRate + plan.regularServiceCharge;
function summer() {
　return !aDate.isBefore(plan.summerStart) && !aDate.isAfter(plan.summerEnd);
}
function summerCharge() {
　return quantity * plan.summerRate;
}
```

**第 3 步：提炼条件判断为假的分支。**

```javascript
if (summer())
　charge = summerCharge();
else
　charge = regularCharge();
function summer() {
　return !aDate.isBefore(plan.summerStart) && !aDate.isAfter(plan.summerEnd);
}
function summerCharge() {
　return quantity * plan.summerRate;
}
function regularCharge() {
　return quantity * plan.regularRate + plan.regularServiceCharge;
}
```

**第 4 步（作者的收尾习惯）：用三元运算符重新安排条件语句。**

```javascript
charge = summer() ? summerCharge() : regularCharge();
function summer() {
　return !aDate.isBefore(plan.summerStart) && !aDate.isAfter(plan.summerEnd);
}
function summerCharge() {
　return quantity * plan.summerRate;
}
function regularCharge() {
　return quantity * plan.regularRate + plan.regularServiceCharge;
}
```

> [!note] 提炼顺序记忆
> **先条件判断 → 再真分支 → 再假分支；最后可选地改成三元表达式。** 三步全部是提炼函数（106）的机械应用。

---

### 10.2 合并条件表达式（Consolidate Conditional Expression）（p336）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 263 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
if (anEmployee.seniority < 2) return 0;
if (anEmployee.monthsDisabled > 12) return 0;
if (anEmployee.isPartTime) return 0;
// 重构后
if (isNotEligibleForDisability()) return 0;
function isNotEligibleForDisability() {
　return ((anEmployee.seniority < 2)
　　　　　|| (anEmployee.monthsDisabled > 12)
　　　　　|| (anEmployee.isPartTime));
}
```

> [!note] 动机
> 1. **有时会发现这样一串条件检查：检查条件各不相同，最终行为却一致。如果发现这种情况，就应该使用"逻辑或"和"逻辑与"将它们合并为一个条件表达式。**
> 2. **合并的两个重要原因：**
>    - **① 合并后的条件代码会表述"实际上只有一次条件检查，只不过有多个并列条件需要检查而已"，从而使这一次检查的用意更清晰。** 合并前后代码效果相同，但**原先代码传达出的信息却是"这里有一些各自独立的条件测试，它们只是恰好同时发生"**。
>    - **② 这项重构往往可以为使用提炼函数（106）做好准备。将检查条件提炼成一个独立的函数对于厘清代码意义非常有用，因为它把描述"做什么"的语句换成了"为什么这样做"。**

> [!warning] 何时**不要**合并（作者给出的反向判据）
> **"条件语句的合并理由也同时指出了不要合并的理由：如果我认为这些检查的确彼此独立，的确不应该被视为同一次检查，我就不会使用本项重构。"**

> [!tip] 做法（逐步）
> 1. **确定这些条件表达式都没有副作用。**
>    - **如果某个条件表达式有副作用，可以先用将查询函数和修改函数分离（306）处理。**
> 2. **使用适当的逻辑运算符，将两个相关条件表达式合并为一个。**
>    - **顺序执行的条件表达式用逻辑或来合并，嵌套的 `if` 语句用逻辑与来合并。**
> 3. **测试。**
> 4. **重复前面的合并过程，直到所有相关的条件表达式都合并到一起。**
> 5. **可以考虑对合并后的条件表达式实施提炼函数（106）。**

#### 范例：用逻辑或合并（p337）

**起点：`disabilityAmount` 里一连串条件检查都指向同样的结果。**

```javascript
function disabilityAmount(anEmployee) {
　if (anEmployee.seniority < 2) return 0;
　if (anEmployee.monthsDisabled > 12) return 0;
　if (anEmployee.isPartTime) return 0;
　// compute the disability amount
```

**第 1 步：先合并前两个（顺序执行的条件检查用逻辑或）。**

```javascript
function disabilityAmount(anEmployee) {
　if ((anEmployee.seniority < 2)
　　　|| (anEmployee.monthsDisabled > 12)) return 0;
　if (anEmployee.isPartTime) return 0;
　// compute the disability amount
```

**第 2 步：测试，然后把下一个条件检查也合并进来。**

```javascript
function disabilityAmount(anEmployee) {
　if ((anEmployee.seniority < 2)
　　　|| (anEmployee.monthsDisabled > 12)
　　　|| (anEmployee.isPartTime)) return 0;
　// compute the disability amount
```

**第 3 步：合并完成后，对这句条件表达式使用提炼函数（106）。**

```javascript
function disabilityAmount(anEmployee) {
　if (isNotEligableForDisability()) return 0;
　// compute the disability amount
function isNotEligableForDisability() {
　return ((anEmployee.seniority < 2)
　　　　　|| (anEmployee.monthsDisabled > 12)
　　　　　|| (anEmployee.isPartTime));
}
```

> [!info] 原文不一致标注
> 本节**速览（第 336 页图示）中函数名写作 `isNotEligibleForDisability`，而第 338 页范例代码中写作 `isNotEligableForDisability`（拼写为 Eligable，少一个 i）**。**原文此处前后拼写不一致，本笔记不做统一，照原文保留。**

#### 范例：使用逻辑与（p338）

**嵌套 `if` 语句的情况用逻辑与合并。**

```javascript
// 重构前
if (anEmployee.onVacation)
　if (anEmployee.seniority > 10)
　　return 1;
return 0.5;
// 重构后
if ((anEmployee.onVacation)
　　&& (anEmployee.seniority > 10)) return 1;
return 0.5;
```

> [!note] 混杂两种情况的应对
> **"如果原来的条件逻辑混杂了这两种情况，我也会根据需要组合使用逻辑与和逻辑或运算符。在这种时候，代码很可能变得混乱，所以我会频繁使用提炼函数（106），把代码变得可读。"**

---

### 10.3 以卫语句取代嵌套条件表达式（Replace Nested Conditional with Guard Clauses）（p339）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 266 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
function getPayAmount() {
　let result;
　if (isDead)
　　result = deadAmount();
　else {
　　if (isSeparated)
　　　result = separatedAmount();
　　else {
　　　if (isRetired)
　　　　result = retiredAmount();
　　　else
　　　　result = normalPayAmount();
　　}
　}
　return result;
}
// 重构后
function getPayAmount() {
　if (isDead) return deadAmount();
　if (isSeparated) return separatedAmount();
　if (isRetired) return retiredAmount();
　return normalPayAmount();
}
```

> [!note] 动机：条件表达式的两种风格
>
> | 风格 | 特征 | 该用的结构 |
> | --- | --- | --- |
> | **① 两个条件分支都属于正常行为** | 分支同等重要 | **`if...else...`** |
> | **② 只有一个条件分支是正常行为，另一个分支是异常情况** | 某条件极其罕见 | **单独检查该条件，为真时立刻返回——即"卫语句"（guard clauses）** |
>
> **"这两类条件表达式有不同的用途，这一点应该通过代码表现出来。"**

> [!abstract] 本手法的精髓
> **"以卫语句取代嵌套条件表达式的精髓就是：给某一条分支以特别的重视。如果使用 `if-then-else` 结构，你对 if 分支和 else 分支的重视是同等的……卫语句就不同了，它告诉阅读者：'这种情况不是本函数的核心逻辑所关心的，如果它真发生了，请做一些必要的整理工作，然后退出。'"**

> [!warning] 对"单一出口"规则的明确反驳（易错点）
> **"'每个函数只能有一个入口和一个出口'的观念，根深蒂固于某些程序员的脑海里。我发现，当我处理他们编写的代码时，经常需要使用以卫语句取代嵌套条件表达式。"**
> **"现今的编程语言都会强制保证每个函数只有一个入口，至于'单一出口'规则，其实不是那么有用。在我看来，保持代码清晰才是最关键的：如果单一出口能使这个函数更清楚易读，那么就使用单一出口；否则就不必这么做。"**

> [!tip] 做法（逐步）
> 1. **选中最外层需要被替换的条件逻辑，将其替换为卫语句。**
> 2. **测试。**
> 3. **有需要的话，重复上述步骤。**
> 4. **如果所有卫语句都引发同样的结果，可以使用合并条件表达式（263）合并之。**

#### 范例：payAmount（p340）

**起点：只有还在公司上班的员工才需要支付工资，函数要检查两种"员工已经不在公司上班"的情况。**

```javascript
function payAmount(employee) {
　let result;
　if(employee.isSeparated) {
　　result = {amount: 0, reasonCode:"SEP"};
　}
　else {
　　if (employee.isRetired) {
　　　result = {amount: 0, reasonCode: "RET"};
　　}
　　else {
　　　// logic to compute amount
　　　lorem.ipsum(dolor.sitAmet);1
　　　consectetur(adipiscing).elit();
　　　sed.do.eiusmod = tempor.incididunt.ut(labore) && dolore(magna.aliqua);
　　　ut.enim.ad(minim.veniam);
　　　result = someFinalComputation();
　　}
　}
　return result;
}
```

**第 1 步：先处理最顶上的条件逻辑（作者"一如既往地喜欢小步前进"）。**

```javascript
function payAmount(employee) {
　let result;
　if (employee.isSeparated) return {amount: 0, reasonCode: "SEP"};
　if (employee.isRetired) {
　　result = {amount: 0, reasonCode: "RET"};
　}
　else {
　　// logic to compute amount
　　lorem.ipsum(dolor.sitAmet);
　　consectetur(adipiscing).elit();
　　sed.do.eiusmod = tempor.incididunt.ut(labore) && dolore(magna.aliqua);
　　ut.enim.ad(minim.veniam);
　　result = someFinalComputation();
　}
　return result;
}
```

**第 2 步：执行测试，然后继续下一步。**

```javascript
function payAmount(employee) {
　let result;
　if (employee.isSeparated) return {amount: 0, reasonCode: "SEP"};
　if (employee.isRetired)   return {amount: 0, reasonCode: "RET"};
　// logic to compute amount
　lorem.ipsum(dolor.sitAmet);
　consectetur(adipiscing).elit();
　sed.do.eiusmod = tempor.incididunt.ut(labore) && dolore(magna.aliqua);
　ut.enim.ad(minim.veniam);
　result = someFinalComputation();
　return result;
}
```

**第 3 步：此时 `result` 变量已经没有用处了，把它删掉。**

```javascript
function payAmount(employee) {
　let result;
　if (employee.isSeparated) return {amount: 0, reasonCode: "SEP"};
　if (employee.isRetired)   return {amount: 0, reasonCode: "RET"};
　// logic to compute amount
　lorem.ipsum(dolor.sitAmet);
　consectetur(adipiscing).elit();
　sed.do.eiusmod = tempor.incididunt.ut(labore) && dolore(magna.aliqua);
　ut.enim.ad(minim.veniam);
　return someFinalComputation();
}
```

> [!note] 收尾原则
> **"能减少一个可变变量总是好的。"**

#### 范例：将条件反转（p341）

> [!info] 出处
> **审阅本书第 1 版的初稿时，Joshua Kerievsky 指出：我们常常可以将条件表达式反转，从而实现以卫语句取代嵌套条件表达式。为了拯救我可怜的想象力，他还好心帮我想了一个例子。**

**起点：**

```javascript
function adjustedCapital(anInstrument) {
　let result = 0;
　if (anInstrument.capital > 0) {
　　if (anInstrument.interestRate > 0 && anInstrument.duration > 0) {
　　　result = (anInstrument.income / anInstrument.duration) * anInstrument.adjustmentFactor;
　　}
　}
　return result;
}
```

**第 1 步：插入卫语句时把相应的条件反转。**

```javascript
function adjustedCapital(anInstrument) {
　let result = 0;
　if (anInstrument.capital <= 0) return result;
　if (anInstrument.interestRate > 0 && anInstrument.duration > 0) {
　　result = (anInstrument.income / anInstrument.duration) * anInstrument.adjustmentFactor;
　}
　return result;
}
```

**第 2 步：下一个条件稍微复杂，分两步反转——先加入一个逻辑非操作。**

```javascript
function adjustedCapital(anInstrument) {
　let result = 0;
　if (anInstrument.capital <= 0) return result;
　if (!(anInstrument.interestRate > 0 && anInstrument.duration > 0)) return result;
　result = (anInstrument.income / anInstrument.duration) * anInstrument.adjustmentFactor;
　return result;
}
```

> [!warning] 别在卫语句里留逻辑非
> **"但是在这样的条件表达式中留下一个逻辑非，会把我的脑袋拧成一团乱麻，所以我把它简化成下面这样："**（即按德摩根律展开）

```javascript
function adjustedCapital(anInstrument) {
　let result = 0;
　if (anInstrument.capital <= 0) return result;
　if (anInstrument.interestRate <= 0 || anInstrument.duration <= 0) return result;
　result = (anInstrument.income / anInstrument.duration) * anInstrument.adjustmentFactor;
　return result;
}
```

**第 3 步：两行逻辑语句引发的结果一样，用合并条件表达式（263）将其合并。**

```javascript
function adjustedCapital(anInstrument) {
　let result = 0;
　if (   anInstrument.capital      <= 0
　　　|| anInstrument.interestRate <= 0
　　　|| anInstrument.duration     <= 0) return result;
　result = (anInstrument.income / anInstrument.duration) * anInstrument.adjustmentFactor;
　return result;
}
```

**第 4 步：彻底移除 `result` 变量（它一开始设为 0 代表卫语句触发的返回值，后来又被赋最终结果，承担两重责任）。**

```javascript
function adjustedCapital(anInstrument) {
　if (   anInstrument.capital    　<= 0
　　　|| anInstrument.interestRate <= 0
　　　|| anInstrument.duration　　 <= 0) return 0;
　return (anInstrument.income / anInstrument.duration) * anInstrument.adjustmentFactor;
}
```

---

### 10.4 以多态取代条件表达式（Replace Conditional with Polymorphism）（p344）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 272 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
switch (bird.type) {
　case 'EuropeanSwallow':
　　return "average";
　case 'AfricanSwallow':
　　return (bird.numberOfCoconuts > 2) ? "tired" : "average";
　case 'NorwegianBlueParrot':
　　return (bird.voltage > 100) ? "scorched" : "beautiful";
　default:
　　return "unknown";
// 重构后
class EuropeanSwallow {
　get plumage() {
　　return "average";
　}
class AfricanSwallow {
　get plumage() {
　　 return (this.numberOfCoconuts > 2) ? "tired" : "average";
　}
class NorwegianBlueParrot {
　get plumage() {
　　 return (this.voltage > 100) ? "scorched" : "beautiful";
}
```

> [!note] 动机
> 1. **"复杂的条件逻辑是编程中最难理解的东西之一，因此我一直在寻求给条件逻辑添加结构。"** 很多时候可以将条件逻辑拆分到不同的场景（或者叫高阶用例）。这种拆分**有时用条件逻辑本身的结构就足以表达，但使用类和多态能把逻辑的拆分表述得更清晰**。
> 2. **常见场景一：构造一组类型，每个类型处理各自的一种条件逻辑。**（例：图书、音乐、食品分属不同类型的商品，处理方式不同。）**最明显的征兆就是有好几个函数都有基于类型代码的 `switch` 语句** → 针对 `switch` 语句中的每种分支逻辑创建一个类，用多态承载各类型特有的行为，去除重复的分支逻辑。
> 3. **常见场景二：有一个基础逻辑，在其上又有一些变体。** 基础逻辑可能是最常用的，也可能是最简单的。**把基础逻辑放进超类**，这样可以先理解这部分逻辑、暂时不管各种变体，然后把每种变体逻辑单独放进一个子类，其中的代码着重强调与基础逻辑的差异。

> [!warning] 别滥用多态（作者明确反对"一切皆多态"）
> **"多态是面向对象编程的关键特性之一。跟其他一切有用的特性一样，它也很容易被滥用。我曾经遇到有人争论说所有条件逻辑都应该用多态取代。我不赞同这种观点。我的大部分条件逻辑只用到了基本的条件语句——`if/else` 和 `switch/case`，并不需要劳师动众地引入多态。但如果发现如前所述的复杂条件逻辑，多态是改善这种情况的有力工具。"**

> [!tip] 做法（逐步）
> 1. **如果现有的类尚不具备多态行为，就用工厂函数创建之，令工厂函数返回恰当的对象实例。**
> 2. **在调用方代码中使用工厂函数获得对象实例。**
> 3. **将带有条件逻辑的函数移到超类中。**
>    - **如果条件逻辑还未提炼至独立的函数，首先对其使用提炼函数（106）。**
> 4. **任选一个子类，在其中建立一个函数，使之覆写超类中容纳条件表达式的那个函数。将与该子类相关的条件表达式分支复制到新函数中，并对它进行适当调整。**
> 5. **重复上述过程，处理其他条件分支。**
> 6. **在超类函数中保留默认情况的逻辑。或者，如果超类应该是抽象的，就把该函数声明为 `abstract`，或在其中直接抛出异常，表明计算责任都在子类中。**

#### 范例：鸟儿的速度与羽毛（p345）

**起点：有两个不同的操作（`plumage` 与 `airSpeedVelocity`），其行为都随着"鸟的类型"变化。**

```javascript
function plumages(birds) {
　return new Map(birds.map(b => [b.name, plumage(b)]));
}
function speeds(birds) {
　return new Map(birds.map(b => [b.name, airSpeedVelocity(b)]));
}
function plumage(bird) {
　switch (bird.type) {
　case 'EuropeanSwallow':
　　return "average";
　case 'AfricanSwallow':
　　return (bird.numberOfCoconuts > 2) ? "tired" : "average";
　case 'NorwegianBlueParrot':
　　return (bird.voltage > 100) ? "scorched" : "beautiful";
　default:
　　return "unknown";
　}
}
function airSpeedVelocity(bird) {
　switch (bird.type) {
　case 'EuropeanSwallow':
　　return 35;
　case 'AfricanSwallow':
　　return 40 - 2 * bird.numberOfCoconuts;
　case 'NorwegianBlueParrot':
　　return (bird.isNailed) ? 0 : 10 + bird.voltage / 10;
　default:
　　return null;
　}
}
```

**第 1 步：对两个函数使用函数组合成类（144），把数据搬进 `Bird` 类。**

```javascript
function plumage(bird) {
　return new Bird(bird).plumage;
}
function airSpeedVelocity(bird) {
　return new Bird(bird).airSpeedVelocity;
}
class Bird {
　constructor(birdObject) {
　　Object.assign(this, birdObject);
　}
　get plumage() {
　　switch (this.type) {
　　case 'EuropeanSwallow':
　　　return "average";
　　case 'AfricanSwallow':
　　　return (this.numberOfCoconuts > 2) ? "tired" : "average";
　　case 'NorwegianBlueParrot':
　　　return (this.voltage > 100) ? "scorched" : "beautiful";
　　default:
　　　return "unknown";
　　}
　}
　get airSpeedVelocity() {
　　switch (this.type) {
　　case 'EuropeanSwallow':
　　　return 35;
　　case 'AfricanSwallow':
　　　return 40 - 2 * this.numberOfCoconuts;
　　case 'NorwegianBlueParrot':
　　　return (this.isNailed) ? 0 : 10 + this.voltage / 10;
　　default:
　　　return null;
　　}
　}
}
```

**第 2 步：为每种鸟创建子类，用一个工厂函数实例化合适的子类对象。**

```javascript
function plumage(bird) {
　return createBird(bird).plumage;
}
function airSpeedVelocity(bird) {
　return createBird(bird).airSpeedVelocity;
}
　function createBird(bird) {
　　switch (bird.type) {
　　case 'EuropeanSwallow':
　　　return new EuropeanSwallow(bird);
　　case 'AfricanSwallow':
　　　return new AfricanSwallow(bird);
　　case 'NorweigianBlueParrot':
　　　return new NorwegianBlueParrot(bird);
　　default:
　　　return new Bird(bird);
　　}
　}
　class EuropeanSwallow extends Bird {
　}
　class AfricanSwallow extends Bird {
　}
　class NorwegianBlueParrot extends Bird {
　}
```

> [!info] 原文不一致标注
> **工厂函数中 `case 'NorweigianBlueParrot'` 拼写为 Norweigian（多一个 i），与其余各处的 `NorwegianBlueParrot` 不一致；第 349 页的最终版本已写作 `NorwegianBlueParrot`。原文此处笔误，照原文保留并标注。**

**第 3 步：先从 `plumage` 开始，从 `switch` 语句中选一个分支，在适当的子类中覆写。**

```javascript
class EuropeanSwallow...
get plumage() {
  return "average";
}
```

**第 4 步（关键）：在超类中把对应的逻辑分支改为抛出异常——"因为我总是偏执地担心出错"。**

```javascript
class Bird...
get plumage() {
　switch (this.type) {
　case 'EuropeanSwallow':
　　throw "oops";
　case 'AfricanSwallow':
　　return (this.numberOfCoconuts > 2) ? "tired" : "average";
　case 'NorwegianBlueParrot':
　　return (this.voltage > 100) ? "scorched" : "beautiful";
　default:
　　return "unknown";
　}
}
```

**第 5 步：编译并测试；顺利的话接着处理下一个分支。**

```javascript
class AfricanSwallow...
get plumage() {
   return (this.numberOfCoconuts > 2) ? "tired" : "average";
}
// 然后是挪威蓝鹦鹉的分支
class NorwegianBlueParrot...
get plumage() {
   return (this.voltage >100) ? "scorched" : "beautiful";
}
```

**第 6 步：超类函数保留下来处理默认情况。**

```javascript
class Bird...
get plumage() {
  return "unknown";
}
```

**最终代码（`airSpeedVelocity` 如法炮制，并对顶层两个函数做了内联处理，p349）：**

```javascript
function plumages(birds) {
　return new Map(birds
　　　　　　　　 .map(b => createBird(b))
　　　　　　　　 .map(bird => [bird.name, bird.plumage]));
}
function speeds(birds) {
　return new Map(birds
　　　　　　　　 .map(b => createBird(b))
　　　　　　　　 .map(bird => [bird.name, bird.airSpeedVelocity]));
}
function createBird(bird) {
　switch (bird.type) {
　case 'EuropeanSwallow':
　　return new EuropeanSwallow(bird);
　case 'AfricanSwallow':
　　return new AfricanSwallow(bird);
　case 'NorwegianBlueParrot':
　　return new NorwegianBlueParrot(bird);
　default:
　　return new Bird(bird);
　}
}
class Bird {
　constructor(birdObject) {
　　Object.assign(this, birdObject);
　}
　get plumage() {
　　return "unknown";
　}
　get airSpeedVelocity() {
　　return null;
　}
}
class EuropeanSwallow extends Bird {
　get plumage() {
　　return "average";
　}
　get airSpeedVelocity() {
　　return 35;
　}
}
class AfricanSwallow extends Bird {
　get plumage() {
　　return (this.numberOfCoconuts > 2) ? "tired" : "average";
　}
　get airSpeedVelocity() {
　　return 40 - 2 * this.numberOfCoconuts;
　}
}
class NorwegianBlueParrot extends Bird {
　get plumage() {
　　return (this.voltage > 100) ? "scorched" : "beautiful";
　}
　get airSpeedVelocity() {
　　return (this.isNailed) ? 0 : 10 + this.voltage / 10;
　}
}
```

> [!note] 关于"不必要的超类"（作者的取舍）
> **"看着最终的代码，可以看出 `Bird` 超类并不是必需的。在 JavaScript 中，多态不一定需要类型层级，只要对象实现了适当的函数就行。但在这个例子中，我愿意保留这个不必要的超类，因为它能帮助阐释各个子类与问题域之间的关系。"**

#### 范例：用多态处理变体逻辑（p350）

> [!abstract] 本范例的定位
> **前一个例子是"清晰的泛化体系"（超类是抽象的"鸟"，子类是各种具体的鸟）。作者指出：这是教科书中经常讨论的继承和多态，但并不是实践中使用继承的唯一方式，实际上很可能不是最常用或最好的方式。**
> **另一种使用继承的情况：我想表达某个对象与另一个对象大体类似，但又有一些不同之处。**

**起点：一家评级机构对远洋航船的航行做投资评级（"A" 或 "B"）。**

```javascript
function rating(voyage, history) {
　const vpf = voyageProfitFactor(voyage, history);
　const vr = voyageRisk(voyage);
　const chr = captainHistoryRisk(voyage, history);
　if (vpf * 3 > (vr + chr * 2)) return "A";
　else return "B";
}
function voyageRisk(voyage) {
　let result = 1;
　if (voyage.length > 4) result += 2;
　if (voyage.length > 8) result += voyage.length - 8;
　if (["china", "east-indies"].includes(voyage.zone)) result += 4;
　return Math.max(result, 0);
}
function captainHistoryRisk(voyage, history) {
　let result = 1;
　if (history.length < 5) result += 4;
　result += history.filter(v => v.profit < 0).length;
　if (voyage.zone === "china" && hasChina(history)) result -= 2;
　return Math.max(result, 0);
}
function hasChina(history) {
　return history.some(v => "china" === v.zone);
}
function voyageProfitFactor(voyage, history) {
　let result = 2;
　if (voyage.zone === "china") result += 1;
　if (voyage.zone === "east-indies") result += 1;
　if (voyage.zone === "china" && hasChina(history)) {
　　result += 3;
　　if (history.length > 10) result += 1;
　　if (voyage.length > 12) result += 1;
　　if (voyage.length > 18) result -= 1;
　}
　else {
　　if (history.length > 8) result += 1;
　　if (voyage.length > 14) result -= 1;
　}
　return result;
}
```

**调用方代码（记住这组测试数据，后面一直用到）：**

```javascript
const voyage = {zone: "west-indies", length: 10};
const history = [
　{zone: "east-indies", profit: 5},
　{zone: "west-indies", profit: 15},
　{zone: "china",　　　 profit: -2},
　{zone: "west-africa", profit: 7},
];
const myRating = rating(voyage, history);
```

> [!note] 要重构的信号
> **代码中有两处同样的条件逻辑，都在询问"是否有到中国的航程"以及"船长是否曾去过中国"。** 如果要引入更多的特殊逻辑，这个重构就很有用——**这些重复的"中国因素"会混淆视听，让基础逻辑难以理解。**

**第 1 步：用函数组合成类（144）建立类结构，安放基础逻辑。**

```javascript
function rating(voyage, history) {
　return new Rating(voyage, history).value;
}
class Rating {
　constructor(voyage, history) {
　　this.voyage = voyage;
　　this.history = history;
　}
　get value() {
　　const vpf = this.voyageProfitFactor;
　　const vr = this.voyageRisk;
　　const chr = this.captainHistoryRisk;
　　if (vpf * 3 > (vr + chr * 2)) return "A";
　　else return "B";
　}
　get voyageRisk() {
　　let result = 1;
　　if (this.voyage.length > 4) result += 2;
　　if (this.voyage.length > 8) result += this.voyage.length - 8;
　　if (["china", "east-indies"].includes(this.voyage.zone)) result += 4;
　　return Math.max(result, 0);
　}
　get captainHistoryRisk() {
　　let result = 1;
　　if (this.history.length < 5) result += 4;
　　result += this.history.filter(v => v.profit < 0).length;
　　if (this.voyage.zone === "china" && this.hasChinaHistory) result -= 2;
　　return Math.max(result, 0);
　}
　get voyageProfitFactor() {
　　let result = 2;
　　if (this.voyage.zone === "china") result += 1;
　　if (this.voyage.zone === "east-indies") result += 1;
　　if (this.voyage.zone === "china" && this.hasChinaHistory) {
　　　result += 3;
　　　if (this.history.length > 10) result += 1;
　　　if (this.voyage.length > 12) result += 1;
　　　if (this.voyage.length > 18) result -= 1;
　　}
　　else {
　　　if (this.history.length > 8) result += 1;
　　　if (this.voyage.length > 14) result -= 1;
　　}
　　return result;
　}
　get hasChinaHistory() {
　　return this.history.some(v => "china" === v.zone);
　}
}
```

**第 2 步：另建一个空的子类，用来安放与超类不同的行为。**

```javascript
class ExperiencedChinaRating extends Rating {
}
```

**第 3 步：建立工厂函数，在需要时返回变体类；修改所有调用方代码使用工厂函数。**

```javascript
function createRating(voyage, history) {
　if (voyage.zone === "china" && history.some(v => "china" === v.zone))
　　return new ExperiencedChinaRating(voyage, history);
　else return new Rating(voyage, history);
}
function rating(voyage, history) {
  return createRating(voyage, history).value;
}
```

**第 4 步：处理第一处变体——在子类中覆写 `captainHistoryRisk`。**

```javascript
class ExperiencedChinaRating
get captainHistoryRisk() {
  const result = super.captainHistoryRisk - 2;
  return Math.max(result, 0);
}
class Rating...
get captainHistoryRisk() {
　let result = 1;
　if (this.history.length < 5) result += 4;
　result += this.history.filter(v => v.profit < 0).length;
　return Math.max(result, 0);
}
```

**第 5 步：`voyageProfitFactor` 的变体更麻烦——"我不能直接从超类中删掉变体行为，因为在超类中还有另一条执行路径。我又不想把整个超类中的函数复制到子类中。" 所以先用提炼函数（106）把整个条件逻辑块提炼出来。**

```javascript
class Rating...
get voyageProfitFactor() {
　let result = 2;
　if (this.voyage.zone === "china") result += 1;
　if (this.voyage.zone === "east-indies") result += 1;
　result += this.voyageAndHistoryLengthFactor;
　return result;
}
get voyageAndHistoryLengthFactor() {
　let result = 0;
　if (this.voyage.zone === "china" && this.hasChinaHistory) {
　　result += 3;
　　if (this.history.length > 10) result += 1;
　　if (this.voyage.length > 12) result += 1;
　　if (this.voyage.length > 18) result -= 1;
　}
　else {
　　if (this.history.length > 8) result += 1;
　　if (this.voyage.length > 14) result -= 1;
　}
　return result;
}
```

> [!warning] 作者自评的味道
> **"函数名中出现 'And' 字样是一个很不好的味道，不过我会暂时容忍它，先聚焦子类化操作。"**

**第 6 步：在超类和子类中各留一半（超类留下 `else` 分支，子类留下"中国经验"分支）。**

```javascript
class Rating...
get voyageAndHistoryLengthFactor() {
　let result = 0;
　if (this.history.length > 8) result += 1;
　if (this.voyage.length > 14) result -= 1;
　return result;
}
class ExperiencedChinaRating...
get voyageAndHistoryLengthFactor() {
　let result = 0;
　result += 3;
　if (this.history.length > 10) result += 1;
　if (this.voyage.length > 12) result += 1;
　if (this.voyage.length > 18) result -= 1;
　return result;
}
```

> [!note] 到此重构已"严格结束"
> **"严格说来，重构到这儿就结束了——我已经把变体行为分离到了子类中，超类的逻辑理解和维护起来更简单了，只有在进入子类代码时我才需要操心变体逻辑。子类的代码表述了它与超类的差异。"**
> **但作者认为至少应该谈谈如何处理这个丑陋的新函数：引入一个函数以便子类覆写，这在处理"基础和变体"的继承关系时是常见操作，但这样一个难看的函数只会妨碍——而不是帮助——别人理解其中的逻辑。**

**第 7 步：名字里的 "And" 说明包含两件事，用提炼函数（106）把"历史航行数"相关逻辑提炼出来（超类与子类都要做）。**

```javascript
class Rating...
get voyageAndHistoryLengthFactor() {
　let result = 0;
　result += this.historyLengthFactor;
　if (this.voyage.length > 14) result -= 1;
　return result;
}
get historyLengthFactor() {
　return (this.history.length > 8) ? 1 : 0;
}
class ExperiencedChinaRating...
get voyageAndHistoryLengthFactor() {
　let result = 0;
　result += 3;
　result += this.historyLengthFactor;
　if (this.voyage.length > 12) result += 1;
　if (this.voyage.length > 18) result -= 1;
　return result;
}
get historyLengthFactor() {
　return (this.history.length > 10) ? 1 : 0;
}
```

**第 8 步：在超类中使用搬移语句到调用者（217）。**

```javascript
class Rating...
get voyageProfitFactor() {
　let result = 2;
　if (this.voyage.zone === "china") result += 1;
　if (this.voyage.zone === "east-indies") result += 1;
　result += this.historyLengthFactor;
　result += this.voyageAndHistoryLengthFactor;
　return result;
}
get voyageAndHistoryLengthFactor() {
　let result = 0;
　result += this.historyLengthFactor;
　if (this.voyage.length > 14) result -= 1;
　return result;
}
class ExperiencedChinaRating...
get voyageAndHistoryLengthFactor() {
　let result = 0;
　result += 3;
　result += this.historyLengthFactor;
　if (this.voyage.length > 12) result += 1;
　if (this.voyage.length > 18) result -= 1;
　return result;
}
```

**第 9 步：用函数改名（124）改掉难听的名字，并简化为三元表达式。**

```javascript
class Rating...
get voyageProfitFactor() {
　let result = 2;
　if (this.voyage.zone === "china") result += 1;
　if (this.voyage.zone === "east-indies") result += 1;
　result += this.historyLengthFactor;
　result += this.voyageLengthFactor;
　return result;
}
get voyageLengthFactor() {
　return (this.voyage.length > 14) ? - 1: 0;
}
class ExperiencedChinaRating...
get voyageLengthFactor() {
　let result = 0;
　result += 3;
　if (this.voyage.length > 12) result += 1;
　if (this.voyage.length > 18) result -= 1;
　return result;
}
```

**第 10 步（收尾）：作者认为"在'航程数'因素上加 3 分"这个逻辑不合理，应该把这 3 分加在最终结果上。**

```javascript
class ExperiencedChinaRating...
get voyageProfitFactor() {
  return super.voyageProfitFactor + 3;
}
get voyageLengthFactor() {
  let result = 0;
  if (this.voyage.length > 12) result += 1;
  if (this.voyage.length > 18) result -= 1;
  return result;
}
```

**最终结果（p357-358）：基础 `Rating` 类中不再考虑"中国经验"的复杂性：**

```javascript
class Rating {
　constructor(voyage, history) {
　　this.voyage = voyage;
　　this.history = history;
　}
　get value() {
　　const vpf = this.voyageProfitFactor;
　　const vr = this.voyageRisk;
　　const chr = this.captainHistoryRisk;
　　if (vpf * 3 > (vr + chr * 2)) return "A";
　　else return "B";
　}
　get voyageRisk() {
　　let result = 1;
　　if (this.voyage.length > 4) result += 2;
　　if (this.voyage.length > 8) result += this.voyage.length - 8;
　　if (["china", "east-indies"].includes(this.voyage.zone)) result += 4;
　　return Math.max(result, 0);
　}
　get captainHistoryRisk() {
　　let result = 1;
　　if (this.history.length < 5) result += 4;
　　result += this.history.filter(v => v.profit < 0).length;
　　return Math.max(result, 0);
　}
　get voyageProfitFactor() {
　　let result = 2;
　　if (this.voyage.zone === "china") result += 1;
　　if (this.voyage.zone === "east-indies") result += 1;
　　result += this.historyLengthFactor;
　　result += this.voyageLengthFactor;
　　return result;
　}
　get voyageLengthFactor() {
　　return (this.voyage.length > 14) ? - 1: 0;
　}
　get historyLengthFactor() {
　　return (this.history.length > 8) ? 1 : 0;
　}
}
```

**与"中国经验"相关的代码则清晰表述出在基本逻辑之上的一系列变体逻辑：**

```javascript
class ExperiencedChinaRating extends Rating {
　get captainHistoryRisk() {
　　const result = super.captainHistoryRisk - 2;
　　return Math.max(result, 0);
　}
　get voyageLengthFactor() {
　　let result = 0;
　　if (this.voyage.length > 12) result += 1;
　　if (this.voyage.length > 18) result -= 1;
　　return result;
　}
　get historyLengthFactor() {
　　return (this.history.length > 10) ? 1 : 0;
　}
　get voyageProfitFactor() {
　　return super.voyageProfitFactor + 3;
　}
}
```

> [!info] 本范例用到的手法链（复习时按此顺序回顾）
> **函数组合成类（144）→ 建空子类 → 工厂函数 → 子类覆写（超类分支改抛异常）→ 提炼函数（106）造"可覆写点" → 提炼函数拆掉 "And" → 搬移语句到调用者（217）→ 函数改名（124）→ 三元简化 → 收尾调整。**

---

### 10.5 引入特例（Introduce Special Case）（p359）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 引入 Null 对象（Introduce Null Object） |
| **原书交叉引用页码** | 289 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
if (aCustomer === "unknown") customerName = "occupant";
// 重构后
class UnknownCustomer {
    get name() {return "occupant";}
```

> [!note] 动机
> 1. **"一种常见的重复代码是这种情况：一个数据结构的使用者都在检查某个特殊的值，并且当这个特殊值出现时所做的处理也都相同。如果我发现代码库中有多处同样方式应对同一个特殊值，我就会想要把这个处理逻辑收拢到一处。"**
> 2. **处理办法是使用"特例"（Special Case）模式：创建一个特例元素，用以表达对这种特例的共用行为的处理。这样就可以用一个函数调用取代大部分特例检查逻辑。**
> 3. **特例有几种表现形式：**
>
> | 需求 | 形式 |
> | --- | --- |
> | **只需要从这个对象读取数据** | **提供一个字面量对象（literal object），其中所有的值都是预先填充好的** |
> | **除简单的数值之外还需要更多的行为** | **创建一个特殊对象，其中包含所有共用行为所对应的函数** |
>
> 4. **特例对象可以由一个封装类来返回，也可以通过变换插入一个数据结构。**

> [!abstract] Null 对象与特例的关系
> **"一个通常需要特例处理的值就是 `null`，这也是这个模式常被叫作 'Null 对象'（Null Object）模式的原因——我喜欢说：Null 对象是特例的一种特例。"**

> [!tip] 做法（逐步）
> 1. **我们从一个作为容器的数据结构（或者类）开始，其中包含一个属性，该属性就是我们要重构的目标。容器的客户端每次使用这个属性时，都需要将其与某个特例值做比对。我们希望把这个特例值替换为代表这种特例情况的类或数据结构。**
> 2. **给重构目标添加检查特例的属性，令其返回 `false`。**
> 3. **创建一个特例对象，其中只有检查特例的属性，返回 `true`。**
> 4. **对"与特例值做比对"的代码运用提炼函数（106），确保所有客户端都使用这个新函数，而不再直接做特例值的比对。**
> 5. **将新的特例对象引入代码中，可以从函数调用中返回，也可以在变换函数中生成。**
> 6. **修改特例比对函数的主体，在其中直接使用检查特例的属性。**
> 7. **测试。**
> 8. **使用函数组合成类（144）或函数组合成变换（149），把通用的特例处理逻辑都搬移到新建的特例对象中。**
>    - **特例类对于简单的请求通常会返回固定的值，因此可以将其实现为字面记录（literal record）。**
> 9. **对特例比对函数使用内联函数（115），将其内联到仍然需要的地方。**

#### 范例：Site / Customer / "unknown"（p360）

**起点：公共事业公司在各个场所（site）安装服务；大多数场所对应一个顾客，但有些场所没有（原住户搬走、新住户未知），此时 `customer` 字段被填充为字符串 `"unknown"`。**

```javascript
class Site...
get customer() {return this._customer;}
class Customer...
get name()           {...}
get billingPlan()    {...}
set billingPlan(arg) {...}
get paymentHistory() {...}
```

**客户端四处典型代码：**

```javascript
// 客户端1
const aCustomer = site.customer;
// ... lots of intervening code ...
let customerName;
if (aCustomer === "unknown") customerName = "occupant";
else customerName = aCustomer.name;
// 客户端2
const plan = (aCustomer === "unknown") ?
　　　registry.billingPlans.basic
　　　: aCustomer.billingPlan;
// 客户端3
if (aCustomer !== "unknown") aCustomer.billingPlan = newPlan;
// 客户端4
const weeksDelinquent = (aCustomer === "unknown") ?
      0
      : aCustomer.paymentHistory.weeksDelinquentInLastYear;
```

> [!note] 触发重构的信号
> **"到处都在检查这种特例，再加上对特例的处理方式高度一致，这些现象告诉我：是时候使用特例对象（Special Case Object）模式了。"** 通用应对：**用 `"occupant"`（居民）作为顾客名、使用基本的计价套餐、认为这家顾客没有欠费。**

**第 1 步：给 `Customer` 添加一个指示"这个顾客是否未知"的函数；再给"未知的顾客"专门创建一个类。**

```javascript
class Customer...
get isUnknown() {return false;}
class UnknownCustomer {
  get isUnknown() {return true;}
}
```

> [!warning] 易错点：这里**故意不声明继承**
> **"注意，我没有把 `UnknownCustomer` 类声明为 `Customer` 的子类。在其他编程语言（尤其是静态类型的编程语言）中，我会需要继承关系。但 JavaScript 是一种动态类型语言，按照它的子类化规则，这里不声明继承关系反而更好。"**

**第 2 步（本手法的关键难点与破解技巧）：作者指出——"下面就是麻烦之处了。我必须在所有期望得到 `"unknown"` 值的地方返回这个新的特例对象，并修改所有检查 `"unknown"` 值的地方，令其使用新的 `isUnknown` 函数。"**

> [!abstract] "一大块难吃的食物"与解药
> **"一般而言，我总是希望细心安排修改过程，使我可以每次做一点小修改，然后马上测试。但如果我修改了 `Customer` 类，使其返回 `UnknownCustomer` 对象（而非 `"unknown"` 字符串），那么就必须同时修改所有客户端……这两个修改必须一次完成。我感觉这一大步修改就像一大块难吃的食物一样难以下咽。"**
> **"还好，遇到这种困境时，有一个常用的技巧可以帮忙。如果有一段代码需要在很多地方做修改（例如我们这里的'与特例做比对'的代码），我会先对其使用提炼函数（106）。"**

**第 3 步：提炼出 `isUnknown` 函数，并在其中"放一个陷阱"捕捉意料之外的值。**

```javascript
function isUnknown(arg) {
　if (!((arg instanceof Customer) || (arg === "unknown")))
　　throw new Error(`investigate bad value: <${arg}>`);
　return (arg === "unknown");
}
```

> [!tip] 陷阱的作用
> **"我会放一个陷阱，捕捉意料之外的值。如果在重构过程中我犯了错误，引入了奇怪的行为，这个陷阱会帮我发现。"**

**第 4 步：逐一修改所有客户端（每次改完都能测试）。**

```javascript
// 客户端1
let customerName;
if (isUnknown(aCustomer)) customerName = "occupant";
else customerName = aCustomer.name;
// 客户端2
const plan = (isUnknown(aCustomer)) ?
      registry.billingPlans.basic
      : aCustomer.billingPlan;
// 客户端3
if (!isUnknown(aCustomer)) aCustomer.billingPlan = newPlan;
// 客户端4
const weeksDelinquent = isUnknown(aCustomer) ?
      0
      : aCustomer.paymentHistory.weeksDelinquentInLastYear;
```

**第 5 步：修改 `Site` 类，令其在顾客未知时返回 `UnknownCustomer` 对象。**

```javascript
class Site...
get customer() {
  return (this._customer === "unknown") ? new UnknownCustomer() : this._customer;
}
```

**第 6 步：修改 `isUnknown` 函数的判断逻辑。做完这步修改之后可以做一次全文搜索，应该没有任何地方使用 `"unknown"` 字符串了。**

```javascript
function isUnknown(arg) {
　if (!(arg instanceof Customer || arg instanceof UnknownCustomer))
　　throw new Error(`investigate bad value: <${arg}>`);
　return arg.isUnknown;
}
```

**第 7 步：开始"有趣的部分"——逐一查看客户端处理特例的逻辑，用函数组合成类（144）把它们替换为一个共同的、符合预期的值。先看 `name`：**

```javascript
// 客户端1（改前）
let customerName;
if (isUnknown(aCustomer)) customerName = "occupant";
else customerName = aCustomer.name;
// 在 UnknownCustomer 类中添加一个合适的函数
class UnknownCustomer...
get name() {return "occupant";}
// 然后去掉所有条件代码
const customerName = aCustomer.name;
```

> [!note] 后续可选
> **"测试通过之后，我可能会用内联变量（123）把 `customerName` 变量也消除掉。"**

**第 8 步：处理 `billingPlan`（读 + 写）。**

```javascript
class UnknownCustomer...
get billingPlan()  {return registry.billingPlans.basic;}
set billingPlan(arg) { /* ignore */ }
// 读取的例子
const plan = aCustomer.billingPlan;
// 更新的例子
aCustomer.billingPlan = newPlan;
```

> [!warning] 特例对象的可变性（反直觉但重要）
> **"对于该属性的写操作，当前的代码没有对未知顾客调用过设值函数，所以在特例对象中，我会保留设值函数，但其中什么都不做。"**
> **"特例对象是值对象，因此应该始终是不可变的，即便它们替代的原对象本身是可变的。"**

**第 9 步：最后一个例子更麻烦——特例对象需要返回另一个对象，后者又有其自己的属性。**

```javascript
// 一般的原则是：如果特例对象需要返回关联对象，被返回的通常也是特例对象。
class UnknownCustomer...
get paymentHistory() {return new NullPaymentHistory();}
class NullPaymentHistory...
get weeksDelinquentInLastYear() {return 0;}
// 客户端
const weeksDelinquent = aCustomer.paymentHistory.weeksDelinquentInLastYear;
```

> [!note] 一般原则（记忆点）
> **"如果特例对象需要返回关联对象，被返回的通常也是特例对象。"**

**第 10 步：处理"不想使用特例对象逻辑"的例外客户端——只在客户端保留特例检查，并改用 `aCustomer` 身上的 `isUnknown`（即对全局 `isUnknown` 函数使用内联函数（115））。**

```javascript
// 例外客户端（比如 23 处用 "occupant"，还有一处用别的值）
const name = ! isUnknown(aCustomer) ? aCustomer.name : "unknown occupant";
// 改为
const name = aCustomer.isUnknown ? "unknown occupant" : aCustomer.name;
```

**收尾：处理完所有客户端代码后，全局的 `isUnknown` 函数应该没人再调用了，可以用移除死代码（237）将其移除。**

#### 范例：使用对象字面量（p366）

> [!abstract] 何时改用字面量
> **"我们在上面处理的其实是一些很简单的值，却要创建一个这样的类，未免有点儿大动干戈。但在上面这个例子中，我必须创建这样一个类，因为 `Customer` 类是允许使用者更新其内容的。但如果面对一个只读的数据结构，我就可以改用字面量对象（literal object）。"**

**这次的场景几乎完全一样，除了一件事：没有客户端对 `Customer` 对象做更新操作（客户端只有 1、2、3，分别处理 name / billingPlan / paymentHistory）。**

**第 1 步：同样先加 `isUnknown`，但特例对象是一个字面量。**

```javascript
class Customer...
get isUnknown() {return false;}
// 顶层作用域
function createUnknownCustomer() {
  return {
    isUnknown: true,
  };
}
```

**第 2 步：对检查特例的条件逻辑运用提炼函数（106），并让所有客户端改用它。**

```javascript
function isUnknown(arg) {
  return (arg === "unknown");
}
```

**第 3 步：修改 `Site` 类和 `isUnknown` 函数，开始使用特例对象。**

```javascript
class Site...
get customer() {
  return (this._customer === "unknown") ? createUnknownCustomer() : this._customer;
}
// 顶层作用域
function isUnknown(arg) {
  return arg.isUnknown;
}
```

**第 4 步：把"以标准方式应对特例"的地方都替换成使用特例字面量的值（逐个属性推进）。**

```javascript
// 先加名字
function createUnknownCustomer() {
  return {
    isUnknown: true,
    name: "occupant",
  };
}
// 客户端1
const customerName = aCustomer.name;
// 再加计价套餐
function createUnknownCustomer() {
  return {
    isUnknown: true,
    name: "occupant",
    billingPlan: registry.billingPlans.basic,
  };
}
// 客户端2
const plan = aCustomer.billingPlan;
// 最后加嵌套的空支付记录对象
function createUnknownCustomer() {
  return {
    isUnknown: true,
    name: "occupant",
    billingPlan: registry.billingPlans.basic,
    paymentHistory: {
      weeksDelinquentInLastYear: 0,
    },
  };
}
// 客户端3
const weeksDelinquent = aCustomer.paymentHistory.weeksDelinquentInLastYear;
```

> [!warning] 字面量必须冻结 + 作者的偏好
> **"如果使用了这样的字面量，应该使用诸如 `Object.freeze` 的方法将其冻结，使其不可变。通常，我还是喜欢用类多一点。"**

#### 范例：使用变换（p366）

> [!abstract] 定位
> **"前面两个例子都涉及了一个类，其实本重构手法也同样适用于记录，只要增加一个变换步骤即可。"**

**输入是一个简单的记录结构（正常与"未知顾客"两种形态）：**

```javascript
// 正常
{
　name: "Acme Boston",
　location: "Malden MA",
　// more site details
　customer: {
　　name: "Acme Industries",
　　billingPlan: "plan-451",
　　paymentHistory: {
　　　weeksDelinquentInLastYear: 7
　　　//more
　　},
　　// more
　}
}
// 顾客未知（customer 字段标记为字符串 "unknown"）
{
  name: "Warehouse Unit 15",
  location: "Malden MA",
  // more site details
  customer: "unknown",
}
```

**第 1 步：先让 `Site` 数据结构经过一次变换，目前变换中只做了深复制，没有对数据做任何处理。**

```javascript
// 客户端1
　const rawSite = acquireSiteData();
　const site = enrichSite(rawSite);
　const aCustomer = site.customer;
　// ... lots of intervening code ...
　let customerName;
　if (aCustomer === "unknown") customerName = "occupant";
　else customerName = aCustomer.name;
function enrichSite(inputSite) {
　return _.cloneDeep(inputSite);
}
```

**第 2 步：对"检查未知顾客"的代码运用提炼函数（106）。**

```javascript
function isUnknown(aCustomer) {
  return aCustomer === "unknown";
}
```

**第 3 步：开始对 `Site` 数据做增强，首先给 `customer` 字段加上 `isUnknown` 属性。**

```javascript
function enrichSite(aSite) {
　const result = _.cloneDeep(aSite);
　const unknownCustomer = {
　　isUnknown: true,
　};
　if (isUnknown(result.customer)) result.customer = unknownCustomer;
　else result.customer.isUnknown = false;
　return result;
}
```

**第 4 步：修改检查特例的条件逻辑，开始使用新的属性——原来的检查逻辑也保留不动，所以现在的检查逻辑既能应对原来的 `Site` 数据，也能应对增强后的 `Site` 数据。**

```javascript
function isUnknown(aCustomer) {
  if (aCustomer === "unknown") return true;
  else return aCustomer.isUnknown;
}
```

**第 5～7 步：测试，然后针对特例使用函数组合成变换（149），把各属性的通用处理逻辑逐个搬进增强函数（每搬一个测一次）。**

```javascript
// 搬"名字"
function enrichSite(aSite) {
　const result = _.cloneDeep(aSite);
　const unknownCustomer = {
　　isUnknown: true,
　　name: "occupant",
　};
　if (isUnknown(result.customer)) result.customer = unknownCustomer;
　else result.customer.isUnknown = false;
　return result;
}
// 客户端1
const customerName = aCustomer.name;
// 搬"计价套餐"
function enrichSite(aSite) {
　const result = _.cloneDeep(aSite);
　const unknownCustomer = {
　　isUnknown: true,
　　name: "occupant",
　　billingPlan: registry.billingPlans.basic,
　};
　if (isUnknown(result.customer)) result.customer = unknownCustomer;
　else result.customer.isUnknown = false;
　return result;
}
// 客户端2
const plan = aCustomer.billingPlan;
// 搬最后一处（支付记录）
function enrichSite(aSite) {
　const result = _.cloneDeep(aSite);
　const unknownCustomer = {
　　isUnknown: true,
　　name: "occupant",
　　billingPlan: registry.billingPlans.basic,
　　paymentHistory: {
　　　weeksDelinquentInLastYear: 0,
　　}
　};
　if (isUnknown(result.customer)) result.customer = unknownCustomer;
　else result.customer.isUnknown = false;
　return result;
}
// 客户端3
const weeksDelinquent = aCustomer.paymentHistory.weeksDelinquentInLastYear;
```

> [!question] 10.5 三种形态怎么选
> | 输入 | 选哪种 |
> | --- | --- |
> | 类，且**可写**（有设值函数） | **特例类**（`UnknownCustomer`），设值函数留空实现 |
> | 类/记录，且**只读** | **对象字面量**（配 `Object.freeze`） |
> | 裸记录（无类） | **变换**（`enrichSite`）里注入特例字面量 |

---

### 10.6 引入断言（Introduce Assertion）（p375）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 302 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
if (this.discountRate)
  base = base - (this.discountRate * base);
// 重构后
assert(this.discountRate>= 0);
if (this.discountRate)
  base = base - (this.discountRate * base);
```

> [!note] 动机
> 1. **"常常会有这样一段代码：只有当某个条件为真时，该段代码才能正常运行。"**（例：平方根计算只对正值才能进行；某个对象可能假设一组字段中至少有一个不等于 `null`。）
> 2. **这样的假设通常并没有在代码中明确表现出来，你必须阅读整个算法才能看出。有时程序员会以注释写出这样的假设，而我要介绍的是一种更好的技术——使用断言明确标明这些假设。**
> 3. **断言是一个条件表达式，应该总是为真。**
>
> | 断言的性质 | 说明 |
> | --- | --- |
> | **失败的含义** | **表示程序员犯了错误** |
> | **失败的处理** | **断言的失败不应该被系统任何地方捕捉** |
> | **对程序行为的影响** | **整个程序的行为在有没有断言出现的时候都应该完全一样**（有些语言中可在编译期用一个开关完全禁用掉） |
>
> 4. **断言的价值不只是"发现错误"，更是交流** —— **"它们告诉阅读者，程序在执行到这一点时，对当前状态做了何种假设。"另外断言对调试也很有帮助。而且，因为它们在交流上很有价值，即使解决了当下正在追踪的错误，我还是倾向于把断言留着。**
> 5. **"自测试的代码降低了断言在调试方面的价值，因为逐步逼近的单元测试通常能更好地帮助调试，但我仍然看重断言在交流方面的价值。"**

> [!tip] 做法（逐步）
> 1. **如果你发现代码假设某个条件始终为真，就加入一个断言明确说明这种情况。**
> 2. **因为断言应该不会对系统运行造成任何影响，所以"加入断言"永远都应该是行为保持的。**

#### 范例：折扣率（p376）

**起点：顾客会获得一个折扣率（discount rate），可用于其购买的所有商品。**

```javascript
class Customer...
applyDiscount(aNumber) {
  return (this.discountRate)
    ? aNumber - (this.discountRate * aNumber)
    : aNumber;
}
```

> [!note] 隐含假设
> **"这里有一个假设：折扣率永远是正数。我可以用断言明确标示出这个假设。但在一个三元表达式中没办法很简单地插入断言，所以我首先要把这个表达式转换成 `if-else` 的形式。"**

**第 1 步：三元 → `if-else`。**

```javascript
class Customer...
applyDiscount(aNumber) {
  if (!this.discountRate) return aNumber;
  else return aNumber - (this.discountRate * aNumber);
}
```

**第 2 步：加入断言。**

```javascript
class Customer...
applyDiscount(aNumber) {
  if (!this.discountRate) return aNumber;
  else {
    assert(this.discountRate >= 0);
    return aNumber - (this.discountRate * aNumber);
  }
}
```

**第 3 步（作者更愿意的做法）：把断言放在设值函数上。**

```javascript
class Customer...
set discountRate(aNumber) {
  assert(null === aNumber || aNumber >= 0);
  this._discountRate = aNumber;
}
```

> [!abstract] 为什么放在设值函数上
> **"如果在 `applyDiscount` 函数处发生断言失败，我还得先费力搞清楚非法的折扣率值起初是从哪儿放进去的。"**
> **"真正引起错误的源头有可能很难发现——也许是输入数据中误写了一个减号，也许是某处代码做数据转换时犯了错误。像这样的断言对于发现错误源头特别有帮助。"**

> [!warning] 不要滥用断言（两条硬边界，必背）
> 1. **"我不会使用断言来检查所有'我认为应该为真'的条件，只用来检查'必须为真'的条件。"** 滥用断言可能造成代码重复，尤其在处理条件逻辑时 → **很有必要去掉条件逻辑中的重复，通常可以借助提炼函数（106）**。
> 2. **"我只用断言预防程序员的错误。如果要从某个外部数据源读取数据，那么所有对输入值的检查都应该是程序的一等公民，而不能用断言实现——除非我对这个外部数据源有绝对的信心。"**
> 3. **"断言是帮助我们跟踪 bug 的最后一招，所以，或许听来讽刺，只有当我认为断言绝对不会失败的时候，我才会使用断言。"**

> [!info] "看得到的副作用"提示（与 11.1 呼应）
> 本章多处提到 **命令与查询分离** 与 **"看得到的副作用"**；**缓存**是一个合法例外：**将查询所得结果缓存于某个字段中，虽然改变了对象中缓存的状态，但这一修改是察觉不到的，因为不论如何查询，总是获得相同结果。**

---

## 第六篇 重构 API（第 11 章，p378）

> [!abstract] 第 11 章开篇（p378）
> **"模块和函数是软件的骨肉，而 API 则是将骨肉连接起来的关节。易于理解和使用的 API 非常重要，但同时也很难获得。随着对软件理解的加深，我会学到如何改进 API，这时我便需要对 API 进行重构。"**
> - 更新数据的函数与只读函数混在一起 → **将查询函数和修改函数分离（306）**
> - 两个函数功能非常相似、只有一些数值不同 → **函数参数化（310）**
> - 有些参数其实只是一个标记，据其不同函数有截然不同的行为 → **移除标记参数（314）**
> - 数据结构在函数间传递时被毫无必要地拆开 → **保持对象完整（319）**
> - 信息"何时作为参数传入、何时调用函数获得" → **以查询取代参数（324）** 与 **以参数取代查询（327）** 反复推敲
> - 希望尽可能保持对象不可变 → **移除设值函数（331）**
> - 需要比构造函数更多的灵活性 → **以工厂函数取代构造函数（334）**
> - 一个特别复杂的函数、围绕它传入传出一大堆数据 → **以命令取代函数（337）**；简化后可反向 **以函数取代命令（344）**

> [!question] 第 11 章自测（先看题，答不出再往下翻）
> 1. 命令与查询分离（CQS）是一条什么规则？作者对它的态度是"绝对遵守"还是"尽量遵守"？
> 2. 什么叫"看得到的副作用"？**缓存**算不算破坏 CQS？
> 3. 判断"标记参数"的两条标准是什么？布尔标记为什么尤其糟糕？
> 4. 有多个标记参数时，作者给的建议和信号分别是什么？

---

### 11.1 将查询函数和修改函数分离（Separate Query from Modifier）（p379）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 306 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
function getTotalOutstandingAndSendBill() {
  const result = customer.invoices.reduce((total, each) => each.amount + total, 0);
  sendBill();
  return result;
}
// 重构后
function totalOutstanding() {
  return customer.invoices.reduce((total, each) => each.amount + total, 0);
}
function sendBill() {
  emailGateway.send(formatBill(customer));
}
```

> [!note] 动机
> 1. **"如果某个函数只是提供一个值，没有任何看得到的副作用，那么这是一个很有价值的东西。我可以任意调用这个函数，也可以把调用动作搬到调用函数的其他地方。这种函数的测试也更容易。简而言之，需要操心的事情少多了。"**
> 2. **"明确表现出'有副作用'与'无副作用'两种函数之间的差异，是个很好的想法。下面是一条好规则：任何有返回值的函数，都不应该有看得到的副作用——命令与查询分离（Command-Query Separation）[mf-cqs]。"**
> 3. **"有些程序员甚至将此作为一条必须遵守的规则。就像对待任何东西一样，我并不绝对遵守它，不过我总是尽量遵守，而它也回报我很好的效果。"**
> 4. **如果遇到一个"既有返回值又有副作用"的函数，我就会试着将查询动作从修改动作中分离出来。**

> [!warning] 合法例外："看得到的副作用"
> **"有一种常见的优化办法是：将查询所得结果缓存于某个字段中，这样一来后续的重复查询就可以大大加快速度。虽然这种做法改变了对象中缓存的状态，但这一修改是察觉不到的，因为不论如何查询，总是获得相同结果。"**

> [!tip] 做法（逐步）
> 1. **复制整个函数，将其作为一个查询来命名。**
>    - **如果想不出好名字，可以看看函数返回的是什么。查询的结果会被填入一个变量，这个变量的名字应该能对函数如何命名有所启发。**
> 2. **从新建的查询函数中去掉所有造成副作用的语句。**
> 3. **执行静态检查。**
> 4. **查找所有调用原函数的地方。如果调用处用到了该函数的返回值，就将其改为调用新建的查询函数，并在下面马上再调用一次原函数。每次修改之后都要测试。**
> 5. **从原函数中去掉返回值。**
> 6. **测试。**
> 7. **完成重构之后，查询函数与原函数之间常会有重复代码，可以做必要的清理。**

#### 范例：alertForMiscreant（p380）

**起点：遍历一份恶棍（miscreant）名单，检查一群人（people）里是否混进了恶棍。发现则返回其名字并拉响警报；有多名恶棍时也只汇报找出的第一名。**

```javascript
function alertForMiscreant (people) {
　for (const p of people) {
　　if (p === "Don") {
　　　setOffAlarms();
　　　return "Don";
　　}
　　if (p === "John") {
　　　setOffAlarms();
　　　return "John";
　　}
　}
　return "";
}
```

**第 1 步：复制整个函数，用它的查询部分功能为其命名（`findMiscreant`）。**

```javascript
function findMiscreant (people) {
　for (const p of people) {
　　if (p === "Don") {
　　　setOffAlarms();
　　　return "Don";
　　}
　　if (p === "John") {
　　　setOffAlarms();
　　　return "John";
　　}
　}
　return "";
}
```

**第 2 步：在新建的查询函数中去掉副作用（去掉 `setOffAlarms()`）。**

```javascript
function findMiscreant (people) {
　for (const p of people) {
　　if (p === "Don") {
　　　return "Don";
　　}
　　if (p === "John") {
　　　return "John";
　　}
　}
　return "";
}
```

**第 3 步：找到所有原函数的调用者，改为"先查询、再修改"。**

```javascript
// 改前
const found = alertForMiscreant(people);
// 改后
const found = findMiscreant(people);
alertForMiscreant(people);
```

**第 4 步：从修改函数中去掉所有返回值。**

```javascript
function alertForMiscreant (people) {
　for (const p of people) {
　　if (p === "Don") {
　　　setOffAlarms();
　　　return;
　　}
　　if (p === "John") {
　　　setOffAlarms();
　　　return;
　　}
　}
　return;
}
```

**第 5 步：去掉重复——用替换算法（195）让修改函数使用查询函数。**

```javascript
function alertForMiscreant (people) {
  if (findMiscreant(people) !== "") setOffAlarms();
}
```

> [!note] 结果对比
> **修改函数只剩一行"判断 + 触发"，查询函数纯读、可任意调用、易测试。**

---

### 11.2 函数参数化（Parameterize Function）（p383）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 令函数携带参数（Parameterize Method） |
| **原书交叉引用页码** | 310 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
function tenPercentRaise(aPerson) {
  aPerson.salary = aPerson.salary.multiply(1.1);
}
function fivePercentRaise(aPerson) {
  aPerson.salary = aPerson.salary.multiply(1.05);
}
// 重构后
function raise(aPerson, factor) {
  aPerson.salary = aPerson.salary.multiply(1 + factor);
}
```

> [!note] 动机
> **"如果我发现两个函数逻辑非常相似，只有一些字面量值不同，可以将其合并成一个函数，以参数的形式传入不同的值，从而消除重复。这个重构可以使函数更有用，因为重构后的函数还可以用于处理其他的值。"**

> [!tip] 做法（逐步）
> 1. **从一组相似的函数中选择一个。**
> 2. **运用改变函数声明（124），把需要作为参数传入的字面量添加到参数列表中。**
> 3. **修改该函数所有的调用处，使其在调用时传入该字面量值。**
> 4. **测试。**
> 5. **修改函数体，令其使用新传入的参数。每使用一个新参数都要测试。**
> 6. **对于其他与之相似的函数，逐一将其调用处改为调用已经参数化的函数。每次修改后都要测试。**
> 7. **如果第一个函数经过参数化以后不能直接替代另一个与之相似的函数，就先对参数化之后的函数做必要的调整，再做替换。**

#### 范例一：涨薪（简单情形，p383）

```javascript
// 显然可以用参数化的函数替换
function raise(aPerson, factor) {
  aPerson.salary = aPerson.salary.multiply(1 + factor);
}
```

#### 范例二：baseCharge 的计费档次（复杂情形，p384）

**起点：三个"档次"函数逻辑相似，但不像第一个例子那样一目了然。**

```javascript
function baseCharge(usage) {
　if (usage < 0) return usd(0);
　const amount =
　　　　bottomBand(usage) * 0.03
　　　　+ middleBand(usage) * 0.05
　　　　+ topBand(usage) * 0.07;
　return usd(amount);
}
function bottomBand(usage) {
　return Math.min(usage, 100);
}
function middleBand(usage) {
　return usage > 100 ? Math.min(usage, 200) - 100 : 0;
}
function topBand(usage) {
　return usage > 200 ? usage - 200 : 0;
}
```

> [!tip] 起手选择（作者的启发式）
> **"在尝试对几个相关的函数做参数化操作时，我会先从中挑选一个，在上面添加参数，同时留意其他几种情况。在类似这样处理'范围'的情况下，通常从位于中间的范围开始着手较好。所以我首先选择了 `middleBand` 函数来添加参数，然后调整其他的调用者来适应它。"**

**第 1 步：`middleBand` 使用了两个字面量 100 和 200（下界和上界），用改变函数声明（124）加上这两个参数，并顺手改名。**

```javascript
function withinBand(usage, bottom, top) {
　return usage > 100 ? Math.min(usage, 200) - 100 : 0;
}
function baseCharge(usage) {
　if (usage < 0) return usd(0);
　const amount =
　　　　bottomBand(usage) * 0.03
　　　　+ withinBand(usage, 100, 200) * 0.05
　　　　+ topBand(usage) * 0.07;
　return usd(amount);
}
```

**第 2 步：在函数体内部，逐个把字面量改为使用新传入的参数（每改一个测一次）。**

```javascript
function withinBand(usage, bottom, top) {
  return usage > bottom ? Math.min(usage, 200) - bottom : 0;
}
// 然后是另一个
function withinBand(usage, bottom, top) {
  return usage > bottom ? Math.min(usage, top) - bottom : 0;
}
```

**第 3 步：把原本调用 `bottomBand` / `topBand` 的地方也改为调用参数化了的新函数（上界用 `Infinity`）。**

```javascript
function baseCharge(usage) {
　if (usage < 0) return usd(0);
　const amount =
　　　　withinBand(usage, 0, 100) * 0.03
　　　　+ withinBand(usage, 100, 200) * 0.05
　　　　+ withinBand(usage, 200, Infinity) * 0.07;
　return usd(amount);
}
function bottomBand(usage) {
　return Math.min(usage, 100);
}
function topBand(usage) {
　　return usage > 200 ? usage - 200 : 0;
}
```

> [!warning] 卫语句该不该删？
> **"照现在的逻辑，`baseCharge` 一开始的卫语句已经可以去掉了。不过，尽管这条语句已经失去了逻辑上的必要性，我还是愿意把它留在原地，因为它阐明了'传入的 `usage` 参数为负数'这种情况是如何处理的。"**

---

### 11.3 移除标记参数（Remove Flag Argument）（p387）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 以明确函数取代参数（Replace Parameter with Explicit Methods） |
| **原书交叉引用页码** | 314 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
function setDimension(name, value) {
　if (name === "height") {
　　this._height = value;
　　return;
　}
　if (name === "width") {
　　this._width = value;
　　return;
　}
}
// 重构后
function setHeight(value) {this._height = value;}
function setWidth (value) {this._width = value;}
```

> [!note] 动机：什么是"标记参数"
> **"'标记参数'是这样的一种参数：调用者用它来指示被调函数应该执行哪一部分逻辑。"**

**标记参数的三种常见形态：**

```javascript
// ① 布尔型
function bookConcert(aCustomer, isPremium) { ... }
bookConcert(aCustomer, true);
// ② 枚举型
bookConcert(aCustomer, CustomerType.PREMIUM);
// ③ 字符串（或符号）
bookConcert(aCustomer, "premium");
// 更好的写法：明确函数
premiumBookConcert(aCustomer);
```

> [!warning] 为什么不喜欢标记参数
> 1. **"它们让人难以理解到底有哪些函数可以调用、应该怎么调用。拿到一份 API 以后，我首先看到的是一系列可供调用的函数，但标记参数却隐藏了函数调用中存在的差异性。"**
> 2. **"使用这样的函数，我还得弄清标记参数有哪些可用的值。"**
> 3. **"布尔型的标记尤其糟糕，因为它们不能清晰地传达其含义——在调用一个函数时，我很难弄清 `true` 到底是什么意思。如果明确用一个函数来完成一项单独的任务，其含义会清晰得多。"**
> 4. **"移除标记参数不仅使代码更整洁，并且能帮助开发工具更好地发挥作用。去掉标记参数后，代码分析工具能更容易地体现出'高级'和'普通'两种预订逻辑在使用时的区别。"**

> [!question] 判断"到底是不是标记参数"的两条标准（必背）
>
> | 情况 | 是否标记参数 |
> | --- | --- |
> | **调用者传入的是程序中流动的数据** | **不算** |
> | **调用者直接传入字面量值** | **是** |
> | **函数实现内部，参数值只是作为数据传给其他函数** | **不算** |
> | **参数值影响了函数内部的控制流** | **是** |

> [!warning] 多个标记参数怎么办
> **"如果一个函数有多个标记参数，可能就不得不将其保留，否则我就得针对各个参数的各种取值的所有组合情况提供明确函数。不过这也是一个信号，说明这个函数可能做得太多，应该考虑是否能用更简单的函数来组合出完整的逻辑。"**

> [!tip] 做法（逐步）
> 1. **针对参数的每一种可能值，新建一个明确函数。**
> 2. **如果主函数有清晰的条件分发逻辑，可以用分解条件表达式（260）创建明确函数；否则，可以在原函数之上创建包装函数。**
> 3. **对于"用字面量值作为参数"的函数调用者，将其改为调用新建的明确函数。**

#### 范例：deliveryDate 的 isRush（p388）

**起点：多处代码调用一个函数计算物流（shipment）的到货日期。**

```javascript
// 调用代码A
aShipment.deliveryDate = deliveryDate(anOrder, true);
// 调用代码B
aShipment.deliveryDate = deliveryDate(anOrder, false);
```

> [!note] 第一反应
> **"面对这样的代码，我立即开始好奇：参数里这个布尔值是什么意思？是用来干什么的？"**

**函数主体：**

```javascript
function deliveryDate(anOrder, isRush) {
　if (isRush) {
　　let deliveryTime;
　　if (["MA", "CT"] 　　.includes(anOrder.deliveryState)) deliveryTime = 1;
　　else if (["NY", "NH"].includes(anOrder.deliveryState)) deliveryTime = 2;
　　else deliveryTime = 3;
　　return anOrder.placedOn.plusDays(1 + deliveryTime);
　}
　else {
　　let deliveryTime;
　　if (["MA", "CT", "NY"].includes(anOrder.deliveryState)) deliveryTime = 2;
　　else if (["ME", "NH"] .includes(anOrder.deliveryState)) deliveryTime = 3;
　　else deliveryTime = 4;
　　return anOrder.placedOn.plusDays(2 + deliveryTime);
　}
}
```

**第 1 步：使用分解条件表达式（260）拆出两个明确函数。**

```javascript
function deliveryDate(anOrder, isRush) {
　if (isRush) return rushDeliveryDate(anOrder);
　else　　　　return regularDeliveryDate(anOrder);
}
function rushDeliveryDate(anOrder) {
　let deliveryTime;
　if (["MA", "CT"]     .includes(anOrder.deliveryState)) deliveryTime = 1;
　else if (["NY", "NH"].includes(anOrder.deliveryState)) deliveryTime = 2;
　else deliveryTime = 3;
　return anOrder.placedOn.plusDays(1 + deliveryTime);
}
function regularDeliveryDate(anOrder) {
　let deliveryTime;
　if (["MA", "CT", "NY"].includes(anOrder.deliveryState)) deliveryTime = 2;
　else if (["ME", "NH"] .includes(anOrder.deliveryState)) deliveryTime = 3;
　else deliveryTime = 4;
　return anOrder.placedOn.plusDays(2 + deliveryTime);
}
```

**第 2 步：修改调用方代码（这两个函数能更好地表达调用者的意图）。**

```javascript
// 改前
aShipment.deliveryDate = deliveryDate(anOrder,true);
// 改后
aShipment.deliveryDate = rushDeliveryDate(anOrder);
```

**第 3 步：处理完所有调用处，就可以移除 `deliveryDate` 函数。**

> [!warning] 什么时候**不用**移除标记参数（重要边界）
> **"这个参数是标记参数，不仅因为它是布尔类型，而且还因为调用方以字面量的形式直接设置参数值。如果所有调用 `deliveryDate` 的代码都像这样："**
> ```javascript
> const isRush = determineIfRush(anOrder);
> aShipment.deliveryDate = deliveryDate(anOrder, isRush);
> ```
> **"那我对这个函数的签名没有任何意见（不过我还是想用分解条件表达式（260）清理其内部实现）。"**
> **"可能有一些调用者给这个参数传入的是字面量，将其作为标记参数使用；另一些调用者则传入正常的数据。若果真如此，我还是会使用移除标记参数（314），但不修改传入正常数据的调用者，重构结束时也不删除 `deliveryDate` 函数。这样我就提供了两套接口，分别支持不同的用途。"**

#### 延伸：标记参数不在最外层分发时（p390）

> [!warning] 直接拆分条件逻辑的前提
> **"直接拆分条件逻辑是实施本重构的好方法，但只有当'根据参数值做分发'的逻辑发生在函数最外层（或者可以比较容易地将其重构至函数最外层）的时候，这一招才好用。"**

**纠结版本的 `deliveryDate`（`isRush` 散布在函数各处）：**

```javascript
function deliveryDate(anOrder, isRush) {
　let result;
　let deliveryTime;
　if (anOrder.deliveryState === "MA" || anOrder.deliveryState === "CT")
　　deliveryTime = isRush? 1 : 2;
　else if (anOrder.deliveryState === "NY" || anOrder.deliveryState === "NH") {
　　deliveryTime = 2;
　　if (anOrder.deliveryState === "NH" && !isRush)
　　　deliveryTime = 3;
　}
　else if (isRush)
　　deliveryTime = 3;
　else if (anOrder.deliveryState === "ME")
　　deliveryTime = 3;
　else
　　deliveryTime = 4;
　result = anOrder.placedOn.plusDays(2 + deliveryTime);
　if (isRush) result = result.minusDays(1);
　return result;
}
```

**退而求其次的做法：在 `deliveryDate` 之上添加两个包装函数。**

```javascript
function rushDeliveryDate (anOrder) {return deliveryDate(anOrder, true);}
function regularDeliveryDate(anOrder) {return deliveryDate(anOrder, false);}
```

> [!note] 包装函数的本质
> **"本质上，这两个包装函数分别代表了 `deliveryDate` 函数一部分的使用方式。不过它们并非从原函数中拆分而来，而是用代码文本强行定义的。"**
> **随后同样可以逐一替换原函数的调用者。如果没有任何一个调用者向 `isRush` 参数传入正常的数据，我最后会限制原函数的可见性，或是将其改名（例如改为 `deliveryDateHelperOnly`），让人一见即知不应直接使用这个函数。**

---

### 11.4 保持对象完整（Preserve Whole Object）（p392）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 319 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
const low = aRoom.daysTempRange.low;
const high = aRoom.daysTempRange.high;
if (aPlan.withinRange(low, high))
// 重构后
if (aPlan.withinRange(aRoom.daysTempRange))
```

> [!note] 动机
> 1. **"如果我看见代码从一个记录结构中导出几个值，然后又把这几个值一起传递给一个函数，我会更愿意把整个记录传给这个函数，在函数体内部导出所需的值。"**
> 2. **"传递整个记录"的方式能更好地应对变化：如果将来被调的函数需要从记录中导出更多的数据，我就不用为此修改参数列表。并且传递整个记录也能缩短参数列表，让函数调用更容易看懂。**
> 3. **如果有很多函数都在使用记录中的同一组数据，处理这部分数据的逻辑常会重复，此时可以把这些处理逻辑搬移到完整对象中去。**

> [!warning] 何时**不想**用本手法
> **"也有时我不想采用本重构手法，因为我不想让被调函数依赖完整对象，尤其是在两者不在同一个模块中的时候。"**

> [!info] 与坏味道的关系（三条例外/延伸）
> 1. **从一个对象中抽取出几个值，单独对这几个值做某些逻辑操作，这是一种代码坏味道（依恋情结），通常标志着这段逻辑应该被搬移到对象中。**
> 2. **保持对象完整经常发生在引入参数对象（140）之后**，我会搜寻使用原来的数据泥团的代码，代之以使用新的对象。
> 3. **如果几处代码都在使用对象的一部分功能，可能意味着应该用提炼类（182）把这一部分功能单独提炼出来。**
> 4. **还有一种常被忽视的情况：调用者将自己的若干数据作为参数，传递给被调用函数。这种情况下，我可以将调用者的自我引用（在 JavaScript 中就是 `this`）作为参数，直接传递给目标函数。**

> [!tip] 做法（逐步）
> 1. **新建一个空函数，给它以期望中的参数列表（即传入完整对象作为参数）。**
> 2. **给这个函数起一个容易搜索的名字，这样到重构结束时方便替换。**
> 3. **在新函数体内调用旧函数，并把新的参数（即完整对象）映射到旧的参数列表（即来源于完整对象的各项数据）。**
> 4. **执行静态检查。**
> 5. **逐一修改旧函数的调用者，令其使用新函数，每次修改之后执行测试。**
> 6. **修改之后，调用处用于"从完整对象中导出参数值"的代码可能就没用了，可以用移除死代码（237）去掉。**
> 7. **所有调用处都修改过来之后，使用内联函数（115）把旧函数内联到新函数体内。**
> 8. **给新函数改名，从重构开始时的容易搜索的临时名字，改为使用旧函数的名字，同时修改所有调用处。**

#### 范例：室温监控系统（p393）

**场景：系统记录房间一天的最高/最低温度，将实际温度范围与温度控制计划（heating plan）比较，不符合计划就发出警告。**

```javascript
// 调用方
const low = aRoom.daysTempRange.low;
const high = aRoom.daysTempRange.high;
if (!aPlan.withinRange(low, high))
  alerts.push("room temperature went outside range");
class HeatingPlan...
withinRange(bottom, top) {
　return (bottom >= this._temperatureRange.low) && (top <= this._temperatureRange.high);
}
```

**第 1 步：在 `HeatingPlan` 类中新添一个空函数，赋予合理的参数列表（用同样名字 + 易替换前缀）。**

```javascript
class HeatingPlan...
xxNEWwithinRange(aNumberRange) {
}
```

**第 2 步：在新函数体内调用现有的 `withinRange` 函数，完成"新参数列表 → 旧参数列表"的映射。**

```javascript
class HeatingPlan...
xxNEWwithinRange(aNumberRange) {
  return this.withinRange(aNumberRange.low, aNumberRange.high);
}
```

**第 3 步：逐一修改调用处（每次替换一处，改后测试）。**

```javascript
// 调用方
const low = aRoom.daysTempRange.low;
const high = aRoom.daysTempRange.high;
if (!aPlan.xxNEWwithinRange(aRoom.daysTempRange))
  alerts.push("room temperature went outside range");
```

> [!note] 死代码清理
> **"在修改调用处时，我可能会发现一些代码在修改后已经不再需要，此时可以使用移除死代码（237）。"**（上例中 `low` / `high` 两个变量最终会被清掉。）

**第 4 步：全部替换完成后，用内联函数（115）将旧函数内联到新函数体内。**

```javascript
class HeatingPlan...
xxNEWwithinRange(aNumberRange) {
　return (aNumberRange.low >= this._temperatureRange.low) &&
　　(aNumberRange.high <= this._temperatureRange.high);
}
```

**第 5 步：去掉难看的前缀，同时修改所有调用者。**

```javascript
class HeatingPlan...
withinRange(aNumberRange) {
　return (aNumberRange.low >= this._temperatureRange.low) &&
　　(aNumberRange.high <= this._temperatureRange.high);
}
// 调用方
if (!aPlan.withinRange(aRoom.daysTempRange))
  alerts.push("room temperature went outside range");
```

> [!tip] 为什么用 `xxNEW` 这种怪前缀
> **"就算我所使用的开发环境不支持可靠的函数改名操作，有这个极具特色的前缀在，我也可以很方便地全局替换。"**

#### 范例：换个方式创建新函数（p396）

> [!abstract] 定位
> **"在上面的示例中，我直接编写了新函数。大多数时候，这一步非常简单，也是创建新函数最容易的方式。不过有时还会用到另一种方式：可以完全通过重构手法的组合来得到新函数。"**

**第 1 步：从一处调用现有函数的代码开始，先用两次提炼变量（119）让"可提炼的函数雏形"显现出来——先把对旧函数的调用从条件判断中解放出来。**

```javascript
// 调用方（起点）
const low = aRoom.daysTempRange.low;
const high = aRoom.daysTempRange.high;
if (!aPlan.withinRange(low, high))
  alerts.push("room temperature went outside range");
// 第一次提炼变量：把调用从条件判断中解放出来
const low = aRoom.daysTempRange.low;
const high = aRoom.daysTempRange.high;
const isWithinRange = aPlan.withinRange(low, high);
if (!isWithinRange)
  alerts.push("room temperature went outside range");
// 第二次提炼变量：把输入参数也提炼出来
const tempRange = aRoom.daysTempRange;
const low = tempRange.low;
const high = tempRange.high;
const isWithinRange = aPlan.withinRange(low, high);
if (!isWithinRange)
  alerts.push("room temperature went outside range");
```

**第 2 步：用提炼函数（106）创建新函数。**

```javascript
// 调用方
const tempRange = aRoom.daysTempRange;
const isWithinRange = xxNEWwithinRange(aPlan, tempRange);
if (!isWithinRange)
  alerts.push("room temperature went outside range");
// 顶层作用域
function xxNEWwithinRange(aPlan, tempRange) {
  const low = tempRange.low;
  const high = tempRange.high;
  const isWithinRange = aPlan.withinRange(low, high);
  return isWithinRange;
}
```

**第 3 步：由于旧函数属于另一个上下文（`HeatingPlan` 类），用搬移函数（198）把新函数也搬过去。**

```javascript
// 调用方
const tempRange = aRoom.daysTempRange;
const isWithinRange = aPlan.xxNEWwithinRange(tempRange);
if (!isWithinRange)
  alerts.push("room temperature went outside range");
class HeatingPlan...
xxNEWwithinRange(tempRange) {
  const low = tempRange.low;
  const high = tempRange.high;
  const isWithinRange = this.withinRange(low, high);
  return isWithinRange;
}
```

**第 4 步：剩下的过程跟前面一样——替换其他调用者，然后把旧函数内联到新函数中；重构刚开始时为清晰分离而提炼的几个变量，现在可以内联回去。**

> [!note] 这种方式的优点
> **"它完全是由其他重构手法组合而成的。如果我使用的开发工具支持可靠的提炼和内联操作，用这种方式进行本重构会特别流畅。"**

---

### 11.5 以查询取代参数（Replace Parameter with Query）（p398）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 以函数取代参数（Replace Parameter with Method） |
| **原书交叉引用页码** | 324 |
| **反向重构** | 以参数取代查询（11.6，交叉引用 327） |

**速览：**

```javascript
// 重构前
availableVacation(anEmployee, anEmployee.grade);
function availableVacation(anEmployee, grade) {
  // calculate vacation...
// 重构后
availableVacation(anEmployee)
function availableVacation(anEmployee) {
  const grade = anEmployee.grade;
  // calculate vacation...
```

> [!note] 动机
> 1. **"函数的参数列表应该总结该函数的可变性，标示出函数可能体现出行为差异的主要方式。和任何代码中的语句一样，参数列表应该尽量避免重复，并且参数列表越短就越容易理解。"**
> 2. **"如果调用函数时传入了一个值，而这个值由函数自己来获得也是同样容易，这就是重复。这个本不必要的参数会增加调用者的难度，因为它不得不找出正确的参数值，其实原本调用者是不需要费这个力气的。"**
> 3. **"'同样容易'四个字，划出了一条判断的界限。去除参数也就意味着'获得正确的参数值'的责任被转移……一般而言，我习惯于简化调用方，因此我愿意把责任移交给函数本身，但如果函数难以承担这份责任，就另当别论了。"**

> [!warning] 不使用本手法的最常见原因（必背）
> 1. **"移除参数可能会给函数体增加不必要的依赖关系——迫使函数访问某个程序元素，而我原本不想让函数了解这个元素的存在。"** 这种"不必要的依赖关系"除了新增的以外，也可能是我想要稍后去除的（例如为了去除一个参数，可能会在函数体内调用一个有问题的函数，或是从一个对象中获取某些原本想要剥离出去的数据）。
> 2. **"如果想要去除的参数值只需要向另一个参数查询就能得到，这是使用以查询取代参数最安全的场景。如果可以从一个参数推导出另一个参数，那么几乎没有任何理由要同时传递这两个参数。"**
> 3. **"如果在处理的函数具有引用透明性……这样的函数既容易理解又容易测试，我不想使其失去这种优秀品质。我不会去掉它的参数，让它去访问一个可变的全局变量。"**

> [!tip] 做法（逐步）
> 1. **如果有必要，使用提炼函数（106）将参数的计算过程提炼到一个独立的函数中。**
> 2. **将函数体内引用该参数的地方改为调用新建的函数。每次修改后执行测试。**
> 3. **全部替换完成后，使用改变函数声明（124）将该参数去掉。**

#### 范例：Order 的折扣档次（p399）

**起点：**

```javascript
class Order...
get finalPrice() {
　const basePrice = this.quantity * this.itemPrice;
　let discountLevel;
　if (this.quantity > 100) discountLevel = 2;
　else discountLevel = 1;
　return this.discountedPrice(basePrice, discountLevel);
}
discountedPrice(basePrice, discountLevel) {
　switch (discountLevel) {
　　case 1: return basePrice * 0.95;
　　case 2: return basePrice * 0.9;
　}
}
```

**第 1 步：用**以查询取代临时变量（178）**简化，得到 `discountLevel` 取值函数。**

```javascript
class Order...
get finalPrice() {
　const basePrice = this.quantity * this.itemPrice;
　return this.discountedPrice(basePrice, this.discountLevel);
}
get discountLevel() {
　return (this.quantity > 100) ? 2 : 1;
}
```

> [!note] 作者的观察
> **"到这一步，已经不需要再把 `discountLevel` 的计算结果传给 `discountedPrice` 了，后者可以自己调用 `discountLevel` 函数，不会增加任何难度。"**

**第 2 步：把 `discountedPrice` 函数中用到这个参数的地方全都改为直接调用 `discountLevel` 函数。**

```javascript
class Order...
discountedPrice(basePrice, discountLevel) {
　switch (this.discountLevel) {
　　case 1: return basePrice * 0.95;
　　case 2: return basePrice * 0.9;
　}
}
```

**第 3 步：用改变函数声明（124）移除该参数。**

```javascript
class Order...
get finalPrice() {
　const basePrice = this.quantity * this.itemPrice;
　return this.discountedPrice(basePrice, this.discountLevel);
}
discountedPrice(basePrice, discountLevel) {
　switch (this.discountLevel) {
　　case 1: return basePrice * 0.95;
　　case 2: return basePrice * 0.9;
　}
}
```

> [!info] 原文呈现提示
> 语料第 400-401 页处，`finalPrice` 与 `discountedPrice` 的代码在"改名/去参数"过程中的中间态**前后两次展示的差异极小**（`discountedPrice(basePrice, discountLevel)` 的参数列表在最终展示中仍保留）。**本笔记按原文逐步照录，不做推测性补全。**

---

### 11.6 以参数取代查询（Replace Query with Parameter）（p402）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 327 |
| **反向重构** | 以查询取代参数（11.5，交叉引用 324） |

**速览：**

```javascript
// 重构前
targetTemperature(aPlan)
function targetTemperature(aPlan) {
  currentTemperature = thermostat.currentTemperature;
  // rest of function...
// 重构后
targetTemperature(aPlan, thermostat.currentTemperature)
function targetTemperature(aPlan, currentTemperature) {
  // rest of function...
```

> [!note] 动机
> 1. **"在浏览函数实现时，我有时会发现一些令人不快的引用关系，例如，引用一个全局变量，或者引用另一个我想要移除的元素。为了解决这些令人不快的引用，我需要将其替换为函数参数，从而将处理引用关系的责任转交给函数的调用者。"**
> 2. **"需要使用本重构的情况大多源于我想要改变代码的依赖关系——为了让目标函数不再依赖于某个元素，我把这个元素的值以参数形式传递给该函数。"**
> 3. **权衡："如果把所有依赖关系都变成参数，会导致参数列表冗长重复；如果作用域之间的共享太多，又会导致函数间依赖过度。我一向不善于微妙的权衡，所以'能够可靠地改变决定'就显得尤为重要，这样随着我的理解加深，程序也能从中受益。"**
> 4. **引用透明性（referential transparency）："如果一个函数用同样的参数调用总是给出同样的结果"，这样的函数理解起来更容易。如果一个函数使用了另一个元素，而后者不具引用透明性，那么包含该元素的函数也就失去了引用透明性。只要把"不具引用透明性的元素"变成参数传入，函数就能重获引用透明性。**
> 5. **常见模式："在负责逻辑处理的模块中只有纯函数，其外再包裹处理 I/O 和其他可变元素的逻辑代码。借助以参数取代查询，我可以提纯程序的某些组成部分，使其更容易测试、更容易理解。"**

> [!warning] 代价（不要只看到好处）
> **"不过以参数取代查询并非只有好处。把查询变成参数以后，就迫使调用者必须弄清如何提供正确的参数值，这会增加函数调用者的复杂度，而我在设计接口时通常更愿意让接口的消费者更容易使用。归根到底，这是关于程序中责任分配的问题，而这方面的决策既不容易，也不会一劳永逸——这就是我需要非常熟悉本重构（及其反向重构）的原因。"**

> [!tip] 做法（逐步）
> 1. **对执行查询操作的代码使用提炼变量（119），将其从函数体中分离出来。**
> 2. **现在函数体代码已经不再执行查询操作（而是使用前一步提炼出的变量），对这部分代码使用提炼函数（106）。**
> 3. **给提炼出的新函数起一个容易搜索的名字，以便稍后改名。**
> 4. **使用内联变量（123），消除刚才提炼出来的变量。**
> 5. **对原来的函数使用内联函数（115）。**
> 6. **对新函数改名，改回原来函数的名字。**

#### 范例：温控系统（p403）

**起点：用户可以从温控终端（thermostat）指定温度，但目标温度必须在温度控制计划（heating plan）允许的范围内。**

```javascript
class HeatingPlan...
get targetTemperature() {
  if (thermostat.selectedTemperature > this._max) return this._max;
  else if (thermostat.selectedTemperature < this._min) return this._min;
  else return thermostat.selectedTemperature;
}
// 调用方
if    (thePlan.targetTemperature > thermostat.currentTemperature) setToHeat();
else if(thePlan.targetTemperature<thermostat.currentTemperature)setToCool();
else setOff();
```

> [!note] 问题
> **"作为程序员，我更担心的是 `targetTemperature` 函数依赖于全局的 `thermostat` 对象。我可以把需要这个对象提供的信息作为参数传入，从而打破对该对象的依赖。"**

**第 1 步：用提炼变量（119）把"希望作为参数传入的信息"提炼出来。**

```javascript
class HeatingPlan...
get targetTemperature() {
　const selectedTemperature = thermostat.selectedTemperature;
　if      (selectedTemperature > this._max) return this._max;
　else if (selectedTemperature < this._min) return this._min;
　else return selectedTemperature;
}
```

**第 2 步：用提炼函数（106）把整个函数体提炼出来，只剩"计算参数值"的逻辑还在原地。**

```javascript
class HeatingPlan...
get targetTemperature() {
　const selectedTemperature = thermostat.selectedTemperature;
　return this.xxNEWtargetTemperature(selectedTemperature);
}
xxNEWtargetTemperature(selectedTemperature) {
　if      (selectedTemperature > this._max) return this._max;
　else if (selectedTemperature < this._min) return this._min;
　else return selectedTemperature;
}
```

**第 3 步：把刚才提炼出来的变量内联回去，于是旧函数就只剩一个简单的调用。**

```javascript
class HeatingPlan...
get targetTemperature() {
  return this.xxNEWtargetTemperature(thermostat.selectedTemperature);
}
```

**第 4 步：对原函数使用内联函数（115）。**

```javascript
// 调用方
if   (thePlan.xxNEWtargetTemperature(thermostat.selectedTemperature) >
　　　thermostat.currentTemperature)
　setToHeat();
else if (thePlan.xxNEWtargetTemperature(thermostat.selectedTemperature) <
　　　　 thermostat.currentTemperature)
　setToCool();
else
　setOff();
```

**第 5 步：把新函数改名，用回旧函数的名字（得益于之前那个容易搜索的名字，只要把前缀去掉就行）。**

```javascript
// 调用方
if   (thePlan.targetTemperature(thermostat.selectedTemperature) >
　　　thermostat.currentTemperature)
　setToHeat();
else if (thePlan.targetTemperature(thermostat.selectedTemperature) <
　　　　 thermostat.currentTemperature)
　setToCool();
else
　setOff();
class HeatingPlan...
targetTemperature(selectedTemperature) {
　if      (selectedTemperature > this._max) return this._max;
　else if (selectedTemperature < this._min) return this._min;
　else return selectedTemperature;
}
```

> [!warning] 调用方看起来更笨重——这是"常见情况"，不是失败
> **"调用方的代码看起来比重构之前更笨重了，这是使用本重构手法的常见情况。将一个依赖关系从一个模块中移出，就意味着将处理这个依赖关系的责任推回给调用者。这是为了降低耦合度而付出的代价。"**

> [!abstract] 但收益不止于解耦（第 405-406 页的核心结论）
> **"但是，去除对 `thermostat` 对象的耦合，并不是本重构带来的唯一收益。`HeatingPlan` 类本身是不可变的——字段的值都在构造函数中设置，任何函数都不会修改它们。（不用费心去查看整个类的代码，相信我就好。）在不可变的 `HeatingPlan` 基础上，把对 `thermostat` 的依赖移出函数体之后，我又使 `targetTemperature` 函数具备了引用透明性。从此以后，只要在同一个 `HeatingPlan` 对象上用同样的参数调用 `targetTemperature` 函数，我会始终得到同样的结果。如果 `HeatingPlan` 的所有函数都具有引用透明性，这个类会更容易测试，其行为也更容易理解。"**

> [!info] JavaScript 的局限（作者明说）
> **"JavaScript 的类模型有一个问题：无法强制要求类的不可变性——始终有办法修改对象的内部数据。尽管如此，在编写一个类的时候明确说明并鼓励不可变性，通常也就足够了。尽量让类保持不可变通常是一个好的策略，以参数取代查询则是达成这一策略的利器。"**

---

### 11.7 移除设值函数（Remove Setting Method）（p407）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 331 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
class Person {
  get name() {...}
  set name(aString) {...}
// 重构后
class Person {
  get name() {...}
```

> [!note] 动机
> 1. **"如果为某个字段提供了设值函数，这就暗示这个字段可以被改变。如果不希望在对象创建之后此字段还有机会被改变，那就不要为它提供设值函数（同时将该字段声明为不可变）。这样一来，该字段就只能在构造函数中赋值，我'不想让它被修改'的意图会更加清晰，并且可以排除其值被修改的可能性——这种可能性往往是非常大的。"**
> 2. **两种常见情况：**
>
> | 情况 | 特征 | 处理 |
> | --- | --- | --- |
> | **① 始终通过访问函数读写字段（含构造函数内）** | **构造函数成为设值函数的唯一使用者** | **更愿意去除设值函数，清晰表达"构造之后不应该再更新字段值"的意图** |
> | **② 客户端通过"创建脚本"构造对象** | **先调构造函数，再一系列设值函数调用；脚本执行完后部分/全部字段不应再被修改** | **也会想办法去除设值函数，更清晰地表达意图** |

> [!tip] 做法（逐步）
> 1. **如果构造函数尚无法得到想要设入字段的值，就使用改变函数声明（124）将这个值以参数的形式传入构造函数。在构造函数中调用设值函数，对字段设值。**
> 2. **如果想移除多个设值函数，可以一次性把它们的值都传入构造函数，这能简化后续步骤。**
> 3. **移除所有在构造函数之外对设值函数的调用，改为使用新的构造函数。每次修改之后都要测试。**
> 4. **如果不能把"调用设值函数"替换为"创建一个新对象"（例如你需要更新一个多处共享引用的对象），请放弃本重构。**
> 5. **使用内联函数（115）消去设值函数。如果可能的话，把字段声明为不可变。**
> 6. **测试。**

#### 范例：Person 的 id（p408）

**起点：**

```javascript
class Person...
get name() {return this._name;}
set name(arg) {this._name = arg;}
get id() {return this._id;}
set id(arg) {this._id = arg;}
// 目前这样创建新对象
const martin = new Person();
martin.name = "martin";
martin.id = "1234";
```

> [!note] 意图
> **"对象创建之后，`name` 字段可能会改变，但 `id` 字段不会。为了更清晰地表达这个设计意图，我希望移除对应 `id` 字段的设值函数。"**

**第 1 步：用改变函数声明（124）在构造函数中添加对应的参数。**

```javascript
class Person...
constructor(id) {
  this.id = id;
}
```

**第 2 步：调整创建脚本，改为从构造函数设值 `id` 字段值（所有创建 `Person` 对象的地方都要如此修改，每次修改之后要执行测试）。**

```javascript
const martin = new Person("1234");
martin.name = "martin";
martin.id = "1234";
```

**第 3 步：全部修改完成后，用内联函数（115）消去设值函数。**

```javascript
class Person...
constructor(id) {
  this._id = id;
}
get name() {return this._name;}
set name(arg) {this._name = arg;}
get id() {return this._id;}
set id(arg) {this._id = arg;}
```

> [!warning] 本手法的硬性前提（放弃条件）
> **如果不能把"调用设值函数"替换为"创建一个新对象"（例如你需要更新一个**多处共享引用**的对象），**请放弃本重构**。**

---

### 11.8 以工厂函数取代构造函数（Replace Constructor with Factory Function）（p410）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 以工厂函数取代构造函数（Replace Constructor with Factory Method） |
| **原书交叉引用页码** | 334 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
leadEngineer = new Employee(document.leadEngineer, 'E');
// 重构后
leadEngineer = createEngineer(document.leadEngineer);
```

> [!note] 动机：构造函数的"丑陋局限性"
> **"很多面向对象语言都有特别的构造函数，专门用于对象的初始化……但与一般的函数相比，构造函数又常有一些丑陋的局限性。"**
>
> | 局限 | 说明（以 Java 为例） |
> | --- | --- |
> | **只能返回当前类的实例** | **无法根据环境或参数信息返回子类实例或代理对象** |
> | **名字固定** | **无法使用比默认名字更清晰的函数名** |
> | **需要特殊操作符调用** | **在很多语言中是 `new` 关键字，所以在要求普通函数的场合就难以使用** |
>
> **"工厂函数就不受这些限制。工厂函数的实现内部可以调用构造函数，但也可以换成别的方式实现。"**

> [!tip] 做法（逐步）
> 1. **新建一个工厂函数，让它调用现有的构造函数。**
> 2. **将调用构造函数的代码改为调用工厂函数。**
> 3. **每修改一处，就执行测试。**
> 4. **尽量缩小构造函数的可见范围。**

#### 范例：员工薪资系统（p411）

**起点：`Employee` 类及其使用方。**

```javascript
class Employee...
constructor (name, typeCode) {
  this._name = name;
  this._typeCode = typeCode;
}
get name() {return this._name;}
get type() {
  return Employee.legalTypeCodes[this._typeCode];
}
static get legalTypeCodes() {
  return {"E": "Engineer", "M": "Manager", "S": "Salesman"};
}
// 调用方1
candidate = new Employee(document.name, document.empType);
// 调用方2
const leadEngineer = new Employee(document.leadEngineer, 'E');
```

**第 1 步：创建工厂函数，其中把对象创建的责任直接委派给构造函数。**

```javascript
// 顶层作用域
function createEmployee(name, typeCode) {
  return new Employee(name, typeCode);
}
```

**第 2 步：找到构造函数的调用者，逐一修改（每修改一处执行测试）。**

```javascript
// 第一处修改很简单
candidate = createEmployee(document.name, document.empType);
// 第二处可以这样使用工厂函数
const leadEngineer = createEmployee(document.leadEngineer, 'E');
```

**第 3 步：作者不喜欢这里的类型码——"以字符串字面量的形式传入类型码，一般来说都是坏味道"，所以更愿意再新建一个工厂函数，把"员工类别"的信息嵌在函数名里体现。**

```javascript
// 调用方
const leadEngineer = createEngineer(document.leadEngineer);
// 顶层作用域
function createEngineer(name) {
  return new Employee(name, 'E');
}
```

> [!note] 工厂函数的价值落点
> **工厂函数把"类型码/构造细节"封装进函数名，调用方再也看不到 `'E'` 这类字面量。**

---

### 11.9 以命令取代函数（Replace Function with Command）（p413）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 以函数对象取代函数（Replace Method with Method Object） |
| **原书交叉引用页码** | 337 |
| **反向重构** | 以函数取代命令（11.10，交叉引用 344） |

**速览：**

```javascript
// 重构前
function score(candidate, medicalExam, scoringGuide) {
  let result = 0;
  let healthLevel = 0;
  // long body code
}
// 重构后
class Scorer {
  constructor(candidate, medicalExam, scoringGuide) {
    this._candidate = candidate;
    this._medicalExam = medicalExam;
    this._scoringGuide = scoringGuide;
  }
  execute() {
    this._result = 0;
    this._healthLevel = 0;
    // long body code
  }
}
```

> [!note] 动机：命令对象带来的能力
> **"将函数封装成自己的对象，有时也是一种有用的办法。这样的对象我称之为'命令对象'（command object），或者简称'命令'（command）。这种对象大多只服务于单一函数，获得对该函数的请求，执行该函数，就是这种对象存在的意义。"**
> 与普通函数相比，**命令对象提供了更大的控制灵活性和更强的表达能力**：
> - **除了函数调用本身，命令对象还可以支持附加的操作，例如撤销操作；**
> - **可以通过命令对象提供的方法来设值命令的参数值，从而支持更丰富的生命周期管理能力；**
> - **可以借助继承和钩子对函数行为加以定制；**
> - **如果编程语言支持对象但不支持函数作为一等公民，通过命令对象就可以给函数提供大部分相当于一等公民的能力；**
> - **即便编程语言本身并不支持嵌套函数，也可以借助命令对象的方法和字段把复杂的函数拆解开，而且在测试和调试过程中可以直接调用这些方法。**

> [!warning] 95% 的时候选函数（作者的明确建议）
> **"我们不能忘记，命令对象的灵活性也是以复杂性作为代价的。所以，如果要在作为一等公民的函数和命令对象之间做个选择，95% 的时候我都会选函数。只有当我特别需要命令对象提供的某种能力而普通的函数无法提供这种能力时，我才会考虑使用命令对象。"**

> [!info] 术语澄清（原文特别说明"命令"一词的两种含义）
>
> | 语境 | "命令"指什么 | 作者的偏好 |
> | --- | --- | --- |
> | **本书此处的"命令对象"** | **一个对象，其中封装了一个函数调用请求**（遵循《设计模式》[gof] 的命令模式） | 先用完整"命令对象"设定上下文，再视情况简称"命令" |
> | **命令与查询分离原则（CQS）中的"命令"** | **对象所拥有的、调用后可改变对象可观察状态的函数** | **"我尽量避免使用这个意义上的'命令'一词，而更愿意称其为'修改函数'（modifier）或者'改变函数'（mutator）。"** |

> [!tip] 做法（逐步）
> 1. **为想要包装的函数创建一个空的类，根据该函数的名字为其命名。**
> 2. **使用搬移函数（198）把函数移到空的类里。**
> 3. **保持原来的函数作为转发函数，至少保留到重构结束之前才删除。**
> 4. **遵循编程语言的命名规范来给命令对象起名。如果没有合适的命名规范，就给命令对象中负责实际执行命令的函数起一个通用的名字，例如 "execute" 或者 "call"。**
> 5. **可以考虑给每个参数创建一个字段，并在构造函数中添加对应的参数。**

#### 范例：给保险申请评分（p415）

> [!note] 作者的前置说明
> **"一个典型的应用场景就是拆解复杂的函数，以便我理解和修改。要想真正展示这个重构手法的价值，我需要一个长而复杂的函数，但这写起来太费事，你读起来也麻烦。所以我在这里展示的函数其实很短，并不真的需要本重构手法，还望读者权且包涵。"**

**起点：**

```javascript
function score(candidate, medicalExam, scoringGuide) {
　let result = 0;
　let healthLevel = 0;
　let highMedicalRiskFlag = false;
　if (medicalExam.isSmoker) {
　　healthLevel += 10;
　　highMedicalRiskFlag = true;
　}
　let certificationGrade = "regular";
　if (scoringGuide.stateWithLowCertification(candidate.originState)) {
　　certificationGrade = "low";
　　result -= 5;
　}
　// lots more code like this
　result -= Math.max(healthLevel - 5, 0);
　return result;
}
```

**第 1 步：创建一个空的类，用搬移函数（198）把函数搬进去（原函数保留为转发函数）。**

```javascript
function score(candidate, medicalExam, scoringGuide) {
　return new Scorer().execute(candidate, medicalExam, scoringGuide);
}
　class Scorer {
　　execute (candidate, medicalExam, scoringGuide) {
　　　let result = 0;
　　　let healthLevel = 0;
　　　let highMedicalRiskFlag = false;
　　　if (medicalExam.isSmoker) {
　　　　healthLevel += 10;
　　　　highMedicalRiskFlag = true;
　　}
　　let certificationGrade = "regular";
　　if (scoringGuide.stateWithLowCertification(candidate.originState)) {
　　　certificationGrade = "low";
　　　result -= 5;
　　}
　　// lots more code like this
　　result -= Math.max(healthLevel - 5, 0);
　　return result;
　}
}
```

**第 2 步：作者更愿意在命令对象的构造函数中传入参数，而不让 `execute` 函数接收参数——每次搬移一个参数到构造函数。**

```javascript
function score(candidate, medicalExam, scoringGuide) {
  return new Scorer(candidate).execute(candidate, medicalExam, scoringGuide);
}
class Scorer...
constructor(candidate){
　this._candidate = candidate;
}
execute (candidate, medicalExam, scoringGuide) {
　let result = 0;
　let healthLevel = 0;
　let highMedicalRiskFlag = false;
　if (medicalExam.isSmoker) {
　　healthLevel += 10;
　　highMedicalRiskFlag = true;
　}
　let certificationGrade = "regular";
　if (scoringGuide.stateWithLowCertification(this._candidate.originState)) {
　　certificationGrade = "low";
　　result -= 5;
　}
　// lots more code like this
　result -= Math.max(healthLevel - 5, 0);
　return result;
}
```

**第 3 步：继续处理其他参数。**

```javascript
function score(candidate, medicalExam, scoringGuide) {
  return new Scorer(candidate, medicalExam, scoringGuide).execute();
}
class Scorer...
constructor(candidate, medicalExam, scoringGuide){
　this._candidate = candidate;
　this._medicalExam = medicalExam;
　this._scoringGuide = scoringGuide;
}
execute () {
　let result = 0;
　let healthLevel = 0;
　let highMedicalRiskFlag = false;
　if (this._medicalExam.isSmoker) {
　　this._healthLevel += 10;
　　this._highMedicalRiskFlag = true;
　}
　let certificationGrade = "regular";
　if (this._scoringGuide.stateWithLowCertification(this._candidate.originState)) {
　　certificationGrade = "low";
　　result -= 5;
　}
　// lots more code like this
　result -= Math.max(healthLevel - 5, 0);
　return result;
}
```

> [!abstract] 为什么会这样做（设计理由）
> **"在这样一个简单的拆解场景中，这一点带来的影响不大；但如果我要处理的命令需要更复杂的参数设置周期或者大量定制，上述做法就会带来很多便利：多个命令类可以分别从各自的构造函数中获得各自不同的参数，然后又排成队列挨个执行，因为它们的 `execute` 函数签名都一样。"**

**第 4 步（为什么要做这个重构）：把所有局部变量都变成字段，每次修改一处。**

```javascript
class Scorer...
execute () {
　this._result = 0;
　let healthLevel = 0;
　let highMedicalRiskFlag = false;
　if (this._medicalExam.isSmoker) {
　　healthLevel += 10;
　　highMedicalRiskFlag = true;
　}
　let certificationGrade = "regular";
　if (this._scoringGuide.stateWithLowCertification(this._candidate.originState)) {
　　certificationGrade = "low";
　　this._result -= 5;
　}
　// lots more code like this
　this._result -= Math.max(healthLevel - 5, 0);
　return this._result;
}
// 重复上述过程，直到所有局部变量都变成字段
execute () {
　this._result = 0;
　this._healthLevel = 0;
　this._highMedicalRiskFlag = false;
　if (this._medicalExam.isSmoker) {
　　this._healthLevel += 10;
　　this._highMedicalRiskFlag = true;
　}
　this._certificationGrade = "regular";
　if (this._scoringGuide.stateWithLowCertification(this._candidate.originState)) {
　　this._certificationGrade = "low";
　　this._result -= 5;
　}
　// lots more code like this
　this._result -= Math.max(this._healthLevel - 5, 0);
　return this._result;
}
```

> [!info] 作者的小幽默
> **"重复上述过程，直到所有局部变量都变成字段。（'把局部变量变成字段'这个重构手法是如此简单，以至于我都没有在重构名录中给它一席之地。对此我略感愧疚。）"**

**第 5 步：现在函数的所有状态都已经移到命令对象中，可以放心使用提炼函数（106），而不用纠结于局部变量的作用域之类问题。**

```javascript
class Scorer...
execute () {
　this._result = 0;
　this._healthLevel = 0;
　this._highMedicalRiskFlag = false;
　this.scoreSmoking();
　this._certificationGrade = "regular";
　if (this._scoringGuide.stateWithLowCertification(this._candidate.originState)) {
　　this._certificationGrade = "low";
　　this._result -= 5;
　}
　// lots more code like this
　this._result -= Math.max(this._healthLevel - 5, 0);
　return this._result;
}
scoreSmoking() {
　if (this._medicalExam.isSmoker) {
　　this._healthLevel += 10;
　　this._highMedicalRiskFlag = true;
　}
}
```

> [!note] 与嵌套函数的对比（作者的选择）
> **"这样我就可以像处理嵌套函数一样处理命令对象。实际上，在 JavaScript 中运用此重构手法时，的确可以考虑用嵌套函数来代替命令对象。不过我还是会使用命令对象，不仅因为我对命令对象更熟悉，而且还因为我可以针对命令对象中任何一个函数进行测试和调试。"**

---

### 11.10 以函数取代命令（Replace Command with Function）（p420）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 344 |
| **反向重构** | 以命令取代函数（11.9，交叉引用 337） |

**速览：**

```javascript
// 重构前
class ChargeCalculator {
　constructor (customer, usage){
　　this._customer = customer;
　　this._usage = usage;
　}
　execute() {
　　return this._customer.rate * this._usage;
　}
}
// 重构后
function charge(customer, usage) {
  return customer.rate * usage;
}
```

> [!note] 动机
> **"命令对象为处理复杂计算提供了强大的机制。借助命令对象，可以轻松地将原本复杂的函数拆解为多个方法，彼此之间通过字段共享状态；拆解后的方法可以分别调用；开始调用之前的数据状态也可以逐步构建。但这种强大是有代价的。大多数时候，我只是想调用一个函数，让它完成自己的工作就好。如果这个函数不是太复杂，那么命令对象可能显得费而不惠，我就应该考虑将其变回普通的函数。"**

> [!tip] 做法（逐步）
> 1. **运用提炼函数（106），把"创建并执行命令对象"的代码单独提炼到一个函数中。**
>    - **这一步会新建一个函数，最终这个函数会取代现在的命令对象。**
> 2. **对命令对象在执行阶段用到的函数，逐一使用内联函数（115）。**
>    - **如果被调用的函数有返回值，请先对调用处使用提炼变量（119），然后再使用内联函数（115）。**
> 3. **使用改变函数声明（124），把构造函数的参数转移到执行函数。**
> 4. **对于所有的字段，在执行函数中找到引用它们的地方，并改为使用参数。每次修改后都要测试。**
> 5. **把"调用构造函数"和"调用执行函数"两步都内联到调用方（也就是最终要替换命令对象的那个函数）。**
> 6. **测试。**
> 7. **用移除死代码（237）把命令类消去。**

#### 范例：ChargeCalculator（p421）

**起点：一个很小的命令对象与使用方。**

```javascript
class ChargeCalculator {
　constructor (customer, usage, provider){
　　this._customer = customer;
　　this._usage = usage;
　　this._provider = provider;
　}
　get baseCharge() {
　　return this._customer.baseRate * this._usage;
　}
　get charge() {
　　return this.baseCharge + this._provider.connectionCharge;
　}
}
// 使用方
monthCharge = new ChargeCalculator(customer, usage, provider).charge;
```

> [!note] 判断
> **"命令类足够小、足够简单，变成函数更合适。"**

**第 1 步：用提炼函数（106）把命令对象的创建与调用过程包装到一个函数中。**

```javascript
// 调用方
monthCharge = charge(customer, usage, provider);
// 顶层作用域
function charge(customer, usage, provider) {
  return new ChargeCalculator(customer, usage, provider).charge;
}
```

**第 2 步：处理支持函数（这里是 `baseCharge`）。对于有返回值的函数，先用提炼变量（119）把返回值提炼出来。**

```javascript
class ChargeCalculator...
get baseCharge() {
  return this._customer.baseRate * this._usage;
}
get charge() {
  const baseCharge = this.baseCharge;
  return baseCharge + this._provider.connectionCharge;
}
```

**第 3 步：对支持函数使用内联函数（115）。**

```javascript
class ChargeCalculator...
get charge() {
  const baseCharge = this._customer.baseRate * this._usage;
  return baseCharge + this._provider.connectionCharge;
}
```

**第 4 步：把构造函数传入的数据移到主函数——先用改变函数声明（124）把构造函数的参数逐一添加到 `charge` 函数上。**

```javascript
class ChargeCalculator...
constructor (customer, usage, provider){
　this._customer = customer;
　this._usage = usage;
　this._provider = provider;
}
charge(customer, usage, provider) {
　const baseCharge = this._customer.baseRate * this._usage;
　return baseCharge + this._provider.connectionCharge;
}
// 顶层作用域
function charge(customer, usage, provider) {
  return new ChargeCalculator(customer, usage, provider)
                      .charge(customer, usage, provider);
}
```

**第 5 步：修改 `charge` 函数的实现，改为使用传入的参数——可以小步进行，每次使用一个参数。**

```javascript
class ChargeCalculator...
charge(customer, usage, provider) {
　const baseCharge = customer.baseRate * this._usage;
　return baseCharge + this._provider.connectionCharge;
}
```

> [!warning] 一个容易被忽略的细节（为什么要删掉构造函数中的赋值）
> **"构造函数中对 `this._customer` 字段的赋值不删除也没关系，因为反正没人使用这个字段。但我更愿意去掉这条赋值语句，因为去掉它以后，如果在函数实现中漏掉了一处对字段的使用没有修改，测试就会失败。（如果我真的犯了这个错误而测试没有失败，我就应该考虑增加测试了。）"**

**第 6 步：其他参数也如法炮制，直到 `charge` 函数不再使用任何字段。**

```javascript
class ChargeCalculator...
charge(customer, usage, provider) {
  const baseCharge = customer.baseRate * usage;
  return baseCharge + provider.connectionCharge;
}
```

**第 7 步：把所有逻辑都内联到顶层的 `charge` 函数中（这是内联函数（115）的一种特殊情况，需要把构造函数和执行函数一并内联）。**

```javascript
// 顶层作用域
function charge(customer, usage, provider) {
    const baseCharge = customer.baseRate * usage;
    return baseCharge + provider.connectionCharge;
}
```

**第 8 步：现在命令类已经是死代码了，用移除死代码（237）给它一个体面的葬礼。**

> [!question] 11.9 / 11.10 何时用哪个
> | 情况 | 手法 |
> | --- | --- |
> | 函数又长又复杂、想拆解、想逐步构建参数、想撤销/定制 | **11.9 以命令取代函数** |
> | 命令类小而简单、只想"调一下完事" | **11.10 以函数取代命令** |
> | 拿不准 | **作者：95% 的情况选函数** |

---

## 第七篇 处理继承关系（第 12 章，p425）

> [!abstract] 第 12 章开篇（p425）
> **"在最后一章里，我将介绍面向对象编程技术里最为人熟知的一个特性：继承。与任何强有力的特性一样，继承机制十分实用，却也经常被误用，而且常得等你用上一段时间，遇见了痛点，才能察觉误用所在。"**
> - **特性（主要是函数和字段）在继承体系里上下调整**：函数上移（350）、字段上移（353）、构造函数本体上移（355）、函数下移（359）、字段下移（361）
> - **为继承体系添加新类或删除旧类**：提炼超类（375）、移除子类（369）、折叠继承体系（380）
> - **一个字段仅仅作为类型码使用、根据其值触发不同行为**：以子类取代类型码（362）
> - **继承被用于错误的地方 / 原本适合继承的场景变得不再合适**：以委托取代子类（381）、以委托取代超类（399）

> [!question] 第 12 章自测（先看题，答不出再往下翻）
> 1. 函数上移最麻烦的一点是什么？作者给的两个前置手法是什么？
> 2. 判断若干字段是否"重复"的唯一办法是什么？
> 3. 构造函数本体上移为什么不能直接用"提炼函数 + 函数上移"？
> 4. 直接继承 vs 间接继承（类型码包装成类）：分别在什么情况下选？
> 5. 作者对"组合优于继承 / 继承有害"的态度是什么？

---

### 12.1 函数上移（Pull Up Method）（p426）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 350 |
| **反向重构** | 函数下移（12.4，交叉引用 359） |

**速览：**

```javascript
// 重构前
class Employee {...}
class Salesman extends Employee {
　get name() {...}
}
class Engineer extends Employee {
　get name() {...}
}
// 重构后
class Employee {
　get name() {...}
}
class Salesman extends Employee {...}
class Engineer extends Employee {...}
```

> [!note] 动机
> 1. **"避免重复代码是很重要的。重复的两个函数现在也许能够正常工作，但假以时日却只会成为滋生 bug 的温床。无论何时，只要系统内出现重复，你就会面临'修改其中一个却未能修改另一个'的风险。"**
> 2. **"如果某个函数在各个子类中的函数体都相同（它们很可能是通过复制粘贴得到的），这就是最显而易见的函数上移适用场合。"**
> 3. **"我也可以只管放心地重构，再看看测试程序会不会发牢骚，但这就需要我对我的测试有充分的信心。我发现，观察这些可能重复的函数之间的差异往往大有收获：它们经常会向我展示那些我忘记测试的行为。"**
> 4. **函数上移常常紧随其他重构而被使用。** 如果若干个身处不同子类内的函数可以通过某种形式的参数调整成为相同的函数，**最简单的办法就是先分别对这些函数应用函数参数化（310），然后应用函数上移。**

> [!warning] 最麻烦的一点（必背）
> **"函数上移过程中最麻烦的一点就是，被提升的函数可能会引用只出现于子类而不出现于超类的特性。此时，我就得用字段上移（353）和函数上移先将这些特性（类或者函数）提升到超类。"**
> **"如果两个函数工作流程大体相似，但实现细节略有差异，那么我会考虑先借助塑造模板函数（Form Template Method）[mf-ft] 构造出相同的函数，然后再提升它们。"**

> [!tip] 做法（逐步）
> 1. **检查待提升函数，确定它们是完全一致的。**
> 2. **如果它们做了相同的事情，但函数体并不完全一致，那就先对它们进行重构，直到其函数体完全一致。**
> 3. **检查函数体内引用的所有函数调用和字段都能从超类中调用到。**
> 4. **如果待提升函数的签名不同，使用改变函数声明（124）将那些签名都修改为你想要在超类中使用的签名。**
> 5. **在超类中新建一个函数，将某一个待提升函数的代码复制到其中。**
> 6. **执行静态检查。**
> 7. **移除一个待提升的子类函数。**
> 8. **测试。**
> 9. **逐一移除待提升的子类函数，直到只剩下超类中的函数为止。**

#### 范例：Employee / Department 的年度成本（p428）

**起点：两个子类中各有一个函数做了相同的事情。**

```javascript
class Employee extends Party...
get annualCost() {
  return this.monthlyCost * 12;
}
class Department extends Party...
get totalAnnualCost() {
  return this.monthlyCost * 12;
}
```

> [!note] 检查发现
> **"两个函数都引用了 `monthlyCost` 属性，但后者并未在超类中定义，而是在两个子类中各自定义了一份实现。因为 JavaScript 是动态语言，这样做没有问题；但如果是在一门静态语言里，我就必须将 `monthlyCost` 声明为 `Party` 类上的抽象函数，否则编译器就会报错。"**

**第 1 步：两个函数名字不同，用改变函数声明（124）统一函数名。**

```javascript
class Department...
get annualCost() {
  return this.monthlyCost * 12;
}
```

**第 2 步：从其中一个子类中将 `annualCost` 函数复制到超类。**

```javascript
class Party...
get annualCost() {
  return this.monthlyCost * 12;
}
```

**第 3 步：静态检查（静态语言里可编译一次）；在 JavaScript 里编译帮不上忙，因此直接先从 `Employee` 中移除 `annualCost` 函数，测试，接着移除 `Department` 类中的 `annualCost` 函数。**

> [!warning] 遗留问题与"陷阱函数"（SubclassResponsibilityError）
> **"这项重构手法至此即告完成，但还有一个遗留问题需要解决：`annualCost` 函数中调用了 `monthlyCost`，但后者并未在 `Party` 类中显式声明。当然代码仍能正常工作，这得益于 JavaScript 是动态语言，它能自动帮你调用子类上的同名函数。但若能明确传达出'继承 `Party` 类的子类需要提供一个 `monthlyCost` 实现'这个信息，无疑也有很大的价值，特别是对日后需要添加子类的后来者。"**

```javascript
class Party...
get monthlyCost() {
  throw new SubclassResponsibilityError();
}
```

> [!info] 术语
> **"我称上述抛出的错误为一个'子类未履行职责错误'，这是从 Smalltalk 借鉴来的名字。"**

---

### 12.2 字段上移（Pull Up Field）（p430）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 353 |
| **反向重构** | 字段下移（12.5，交叉引用 361） |

**速览（原文用 Java 示例）：**

```java
// 重构前
class Employee {...} // Java
class Salesman extends Employee {
　private String name;
}
class Engineer extends Employee {
　private String name;
}
// 重构后
class Employee {
　protected String name;
}
class Salesman extends Employee {...}
class Engineer extends Employee {...}
```

> [!note] 动机
> 1. **"如果各子类是分别开发的，或者是在重构过程中组合起来的，你常会发现它们拥有重复特性，特别是字段更容易重复。"**
> 2. **"判断若干字段是否重复，唯一的办法就是观察函数如何使用它们。如果它们被使用的方式很相似，我就可以将它们提升到超类中去。"**（注意：**"这样的字段有时拥有近似的名字，但也并非绝对如此。"**）
> 3. **"本项重构可从两方面减少重复：首先它去除了重复的数据声明；其次它使我可以将使用该字段的行为从子类移至超类，从而去除重复的行为。"**
> 4. **"许多动态语言不需要在类定义中定义字段，相反，字段是在第一次被赋值的同时完成声明。在这种情况下，字段上移基本上是应用构造函数本体上移（355）后的必然结果。"**

> [!tip] 做法（逐步）
> 1. **针对待提升之字段，检查它们的所有使用点，确认它们以同样的方式被使用。**
> 2. **如果这些字段的名称不同，先使用变量改名（137）为它们取个相同的名字。**
> 3. **在超类中新建一个字段。**
>    - **新字段需要对所有子类可见（在大多数语言中 `protected` 权限便已足够）。**
> 4. **移除子类中的字段。**
> 5. **测试。**

> [!info] 原文说明
> **本节原文（第 430-431 页）未给出独立范例**——只有动机 + 做法 + 上面的 Java 速览示意。实际用法参见 **12.8 提炼超类** 范例中"先用字段上移把 `name` 字段搬到超类"的那一段（p455-456）。

---

### 12.3 构造函数本体上移（Pull Up Constructor Body）（p432）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 355 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
class Party {...}
class Employee extends Party {
　constructor(name, id, monthlyCost) {
　　super();
　　this._id = id;
　　this._name = name;
　　this._monthlyCost = monthlyCost;
　}
}
// 重构后
class Party {
　constructor(name){
　　this._name = name;
　}
}
class Employee extends Party {
　constructor(name, id, monthlyCost) {
　　super(name);
　　this._id = id;
　　this._monthlyCost = monthlyCost;
　}
}
```

> [!note] 动机
> **"构造函数是很奇妙的东西。它们不是普通函数，使用它们比使用普通函数受到更多的限制。"**
> **"如果我看见各个子类中的函数有共同行为，我的第一个念头就是使用提炼函数（106）将它们提炼到一个独立函数中，然后使用函数上移（350）将这个函数提升至超类。但构造函数的出现打乱了我的算盘，因为它们附加了特殊的规则，对一些做法与函数的调用次序有所限制。要对付它们，我需要略微不同的做法。"**

> [!tip] 逃生舱
> **"如果重构过程过于复杂，我会考虑转而使用以工厂函数取代构造函数（334）。"**

> [!tip] 做法（逐步）
> 1. **如果超类还不存在构造函数，首先为其定义一个。确保让子类调用超类的构造函数。**
> 2. **使用移动语句（223）将子类中构造函数中的公共语句移动到超类的构造函数调用语句之后。**
> 3. **逐一移除子类间的公共代码，将其提升至超类构造函数中。对于公共代码中引用到的变量，将其作为参数传递给超类的构造函数。**
> 4. **测试。**
> 5. **如果存在无法简单提升至超类的公共代码，先应用提炼函数（106），再利用函数上移（350）提升之。**

#### 范例：Employee / Department 的 name（p433）

**起点：**

```javascript
class Party {}
class Employee extends Party {
　constructor(name, id, monthlyCost) {
　　super();
　　this._id = id;
　　this._name = name;
　　this._monthlyCost = monthlyCost;
　}
　// rest of class...
class Department extends Party {
　constructor(name, staff){
　　super();
　　this._name = name;
　　this._staff = staff;
　}
　// rest of class...
```

**第 1 步：用移动语句（223）把 `Employee` 中对 `name` 的赋值移动到 `super()` 调用后面。**

```javascript
class Employee extends Party {
  constructor(name, id, monthlyCost) {
    super();
    this._name = name;
    this._id = id;
    this._monthlyCost = monthlyCost;
  }
  // rest of class...
```

**第 2 步：测试；之后将这行公共代码提升至超类的构造函数中。由于其中引用了子类构造函数传入的参数 `name`，于是将该参数一并传给超类构造函数。**

```javascript
class Party...
constructor(name){
  this._name = name;
}
class Employee...
constructor(name, id, monthlyCost) {
  super(name);
  this._id = id;
  this._monthlyCost = monthlyCost;
}
class Department...
constructor(name, staff){
  super(name);
  this._staff = staff;
}
```

**第 3 步：运行测试，然后大功告成。**

> [!abstract] 一般模式
> **"多数时候，一个构造函数的工作原理都是这样：先（通过 `super` 调用）初始化共用的数据，再由各个子类完成额外的工作。但是，偶尔也需要将共用行为的初始化提升至超类，这时问题便来了。"**

#### 延伸：无法简单提升的公共代码（p434）

**场景：公共代码在调用前需要先为子类字段赋值。**

```javascript
class Employee...
constructor (name) {...}
get isPrivileged() {...}
assignCar() {...}
class Manager extends Employee...
constructor(name, grade) {
  super(name);
  this._grade = grade;
  if (this.isPrivileged) this.assignCar(); // every subclass does this
}
get isPrivileged() {
  return this._grade >4;
}
```

> [!warning] 障碍
> **"这里我无法简单地提升 `isPrivileged` 函数至超类，因为调用它之前需要先为 `grade` 字段赋值，而该字段只能在子类的构造函数中初始化。"**

**解法：先对这部分公共代码使用提炼函数（106），再使用函数上移（350）将提炼得到的函数提升至超类。**

```javascript
// 第 1 步：提炼
class Manager...
constructor(name, grade) {
  super(name);
  this._grade = grade;
  this.finishConstruction();
}
finishConstruction() {
  if (this.isPrivileged) this.assignCar();
}
// 第 2 步：上移
class Employee...
finishConstruction() {
  if (this.isPrivileged) this.assignCar();
}
```

---

### 12.4 函数下移（Push Down Method）（p436）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 359 |
| **反向重构** | 函数上移（12.1，交叉引用 350） |

**速览：**

```javascript
// 重构前
class Employee {
  get quota {...}
}
class Engineer extends Employee {...}
class Salesman extends Employee {...}
// 重构后
class Employee {...}
class Engineer extends Employee {...}
class Salesman extends Employee {
  get quota {...}
}
```

> [!note] 动机
> **"如果超类中的某个函数只与一个（或少数几个）子类有关，那么最好将其从超类中挪走，放到真正关心它的子类中去。"**

> [!warning] 适用前提（重要限制）
> **"这项重构手法只有在超类明确知道哪些子类需要这个函数时适用。如果超类不知晓这个信息，那我就得用以多态取代条件表达式（272），只留些共用的行为在超类。"**

> [!tip] 做法（逐步）
> 1. **将超类中的函数本体复制到每一个需要此函数的子类中。**
> 2. **删除超类中的函数。**
> 3. **测试。**
> 4. **将该函数从所有不需要它的那些子类中删除。**
> 5. **测试。**

> [!info] 原文说明
> **本节原文（第 436-437 页）未给出独立范例**，只有动机 + 做法 + 上面的速览示意。

---

### 12.5 字段下移（Push Down Field）（p438）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 361 |
| **反向重构** | 字段上移（12.2，交叉引用 353） |

**速览（原文用 Java 示例）：**

```java
// 重构前
class Employee {   // Java
　private String quota;
}
class Engineer extends Employee {...}
class Salesman extends Employee {...}
// 重构后
class Employee {...}
class Engineer extends Employee {...}
class Salesman extends Employee {
　protected String quota;
}
```

> [!note] 动机
> **"如果某个字段只被一个子类（或者一小部分子类）用到，就将其搬移到需要该字段的子类中。"**

> [!tip] 做法（逐步）
> 1. **在所有需要该字段的子类中声明该字段。**
> 2. **将该字段从超类中移除。**
> 3. **测试。**
> 4. **将该字段从所有不需要它的那些子类中删掉。**
> 5. **测试。**

> [!info] 原文说明
> **本节原文（第 438-439 页）未给出独立范例**，只有动机 + 做法 + 上面的 Java 速览示意。

---

### 12.6 以子类取代类型码（Replace Type Code with Subclasses）（p440）

| 项 | 内容 |
| --- | --- |
| **包含旧重构** | 以 State/Strategy 取代类型码（Replace Type Code with State/Strategy） |
| **包含旧重构** | 提炼子类（Extract Subclass） |
| **原书交叉引用页码** | 362 |
| **反向重构** | 移除子类（12.7，交叉引用 369） |

**速览：**

```javascript
// 重构前
function createEmployee(name, type) {
  return new Employee(name, type);
}
// 重构后
function createEmployee(name, type) {
  switch (type) {
    case "engineer": return new Engineer(name);
    case "salesman": return new Salesman(name);
    case "manager": return new Manager (name);
}
```

> [!note] 动机
> 1. **"软件系统经常需要表现'相似但又不同的东西'，比如员工可以按职位分类（工程师、经理、销售），订单可以按优先级分类（加急、常规）。表现分类关系的第一种工具是类型码字段——根据具体的编程语言，可能实现为枚举、符号、字符串或者数字。类型码的取值经常来自给系统提供数据的外部服务。"**
> 2. **"大多数时候，有这样的类型码就够了。但也有些时候，我可以再多往前一步，引入子类。继承有两个诱人之处："**
>    - **① "你可以用多态来处理条件逻辑。如果有几个函数都在根据类型码的取值采取不同的行为，多态就显得特别有用。引入子类之后，我可以用以多态取代条件表达式（272）来处理这些函数。"**
>    - **② "另外，有些字段或函数只对特定的类型码取值才有意义，例如'销售目标'只对'销售'这类员工才有意义。此时我可以创建子类，然后用字段下移（361）把这样的字段放到合适的子类中去。当然，我也可以加入验证逻辑，确保只有当类型码取值正确时才使用该字段，不过子类的形式能更明确地表达数据与类型之间的关系。"**

> [!question] 直接继承 vs 间接继承（本节最关键的决策）
>
> | 方案 | 做法 | 优点 | 限制 |
> | --- | --- | --- | --- |
> | **直接继承** | 让"工程师"成为"员工"的子类 | **比较简单** | **职位类别就不能用在其他场合了；如果员工的类别是可变的，也不能用** |
> | **间接继承** | 员工类包含"员工类别"属性，从后者继承出"工程师""经理"等子类型 | 类别可复用、可动态改变 | 需要先用**以对象取代基本类型（174）**把类型码包装成"员工类别"类，然后对其使用**以子类取代类型码（362）** |

> [!tip] 做法（逐步）
> 1. **自封装类型码字段。**
> 2. **任选一个类型码取值，为其创建一个子类。覆写类型码类的取值函数，令其返回该类型码的字面量值。**
> 3. **创建一个选择器逻辑，把类型码参数映射到新的子类。**
>    - **如果选择直接继承的方案，就用以工厂函数取代构造函数（334）包装构造函数，把选择器逻辑放在工厂函数里；如果选择间接继承的方案，选择器逻辑可以保留在构造函数里。**
> 4. **测试。**
> 5. **针对每个类型码取值，重复上述"创建子类、添加选择器逻辑"的过程。每次修改后执行测试。**
> 6. **去除类型码字段。**
> 7. **测试。**
> 8. **使用函数下移（359）和以多态取代条件表达式（272）处理原本访问了类型码的函数。全部处理完后，就可以移除类型码的访问函数。**

#### 范例：直接继承（p441）

**起点（作者吐槽："这个员工管理系统的例子已经被用烂了……"）：**

```javascript
class Employee...
constructor(name, type){
  this.validateType(type);
  this._name = name;
  this._type = type;
}
validateType(arg) {
  if (!["engineer", "manager", "salesman"].includes(arg))
    throw new Error(`Employee cannot be of type ${arg}`);
}
toString() {return `${this._name} (${this._type})`;}
```

**第 1 步：用封装变量（132）将类型码自封装起来。**

```javascript
class Employee...
get type() {return this._type;}
toString() {return `${this._name} (${this.type})`;}
```

> [!note] 细节
> **"请注意，`toString` 函数的实现中去掉了 `this._type` 的下划线，改用新建的取值函数了。"**

**第 2 步：从 "engineer" 开始，采用直接继承方案创建子类，只要覆写类型码的取值函数、返回适当的字面量值。**

```javascript
class Engineer extends Employee {
  get type() {return "engineer";}
}
```

> [!warning] 为什么不把选择器逻辑放在构造函数里
> **"虽然 JavaScript 的构造函数也可以返回其他对象，但如果把选择器逻辑放在这儿，它会与字段初始化逻辑相互纠缠，搞得一团混乱。所以我会先运用以工厂函数取代构造函数（334），新建一个工厂函数以便安放选择器逻辑。"**

```javascript
function createEmployee(name, type) {
  return new Employee(name, type);
}
```

**第 3 步：把选择器逻辑放在工厂函数中，从而开始使用新的子类。**

```javascript
function createEmployee(name, type) {
  switch (type) {
    case "engineer": return new Engineer(name, type);
  }
  return new Employee(name, type);
}
```

> [!tip] 作者的"偏执"验证法（务必记住）
> **"测试，确保一切运转正常。不过由于我的偏执，我随后会修改 `Engineer` 类中覆写的 `type` 函数，让它返回另外一个值，再次执行测试，确保会有测试失败，这样我才能肯定：新建的子类真的被用到了。然后我把 `type` 函数的返回值改回正确的状态，继续处理别的类型。我一次处理一个类型，每次修改后都执行测试。"**

**第 4 步：逐个类型重复（创建子类 + 添加选择器逻辑）。**

```javascript
class Salesman extends Employee {
　get type() {return "salesman";}
}
class Manager extends Employee {
　get type() {return "manager";}
}
function createEmployee(name, type) {
　switch (type) {
　　case "engineer": return new Engineer(name, type);
　　case "salesman": return new Salesman(name, type);
　　case "manager":  return new Manager (name, type);
　}
　return new Employee(name, type);
}
```

**第 5 步：全部修改完成后，去掉类型码字段及其在超类中的取值函数（子类中的取值函数仍然保留）。**

```javascript
class Employee...
constructor(name, type){
　this.validateType(type);
　this._name = name;
　this._type = type;
}
get type() {return this._type;}
toString() {return `${this._name} (${this.type})`;}
```

**第 6 步：测试；然后移除验证逻辑，"因为分发逻辑做的是同一回事"。**

```javascript
class Employee...
constructor(name, type){
　this.validateType(type);
　this._name = name;
}
function createEmployee(name, type) {
　switch (type) {
　　case "engineer": return new Engineer(name, type);
　　case "salesman": return new Salesman(name, type);
　　case "manager":  return new Manager (name, type);
　　default: throw new Error(`Employee cannot be of type ${type}`);
　}
　return new Employee(name, type);
}
```

**第 7 步：构造函数的类型参数已经没用了，用改变函数声明（124）把它干掉。**

```javascript
class Employee...
constructor(name, type){
　this._name = name;
}
function createEmployee(name, type) {
　switch (type) {
　　case "engineer": return new Engineer(name, type);
　　case "salesman": return new Salesman(name, type);
　　case "manager": return new Manager (name, type);
　　default: throw new Error(`Employee cannot be of type ${type}`);
　}
}
```

> [!note] 收尾
> **"子类中获取类型码的访问函数——`get type` 函数——仍然留着。通常我会希望把这些函数也干掉，不过可能需要多花点儿时间，因为有其他函数使用了它们。我会用以多态取代条件表达式（272）和函数下移（359）来处理这些访问函数。到某个时候，已经没有代码使用类型码的访问函数了，我再用移除死代码（237）给它们送终。"**

#### 范例：使用间接继承（p444）

**场景变化：已经有了"全职员工"和"兼职员工"两个子类，不能再根据员工类别代码创建子类；另外可能允许员工类别动态调整。**

```javascript
class Employee...
constructor(name, type){
　this.validateType(type);
　this._name = name;
　this._type = type;
}
validateType(arg) {
　if (!["engineer", "manager", "salesman"].includes(arg))
　　throw new Error(`Employee cannot be of type ${arg}`);
}
get type()    {return this._type;}
set type(arg) {this._type = arg;}
get capitalizedType() {
　return this._type.charAt(0).toUpperCase() + this._type.substr(1).toLowerCase();
}
toString() {
　return `${this._name} (${this.capitalizedType})`;
}
```

**第 1 步：用以对象取代基本类型（174）包装类型码。**

```javascript
class EmployeeType {
  constructor(aString) {
    this._value = aString;
  }
  toString() {return this._value;}
}
class Employee...
constructor(name, type){
　this.validateType(type);
　this._name = name;
　this.type = type;
}
validateType(arg) {
　if (!["engineer", "manager", "salesman"].includes(arg))
　　throw new Error(`Employee cannot be of type ${arg}`);
}
get typeString()  {return this._type.toString();}
get type()    {return this._type;}
set type(arg) {this._type = new EmployeeType(arg);}
get capitalizedType() {
　return this.typeString.charAt(0).toUpperCase()
　　+ this.typeString.substr(1).toLowerCase();
}
toString() {
　return `${this._name} (${this.capitalizedType})`;
}
```

**第 2 步：用"以子类取代类型码（362）"的老套路，把员工类别代码变成子类（选择器逻辑这次保留在构造函数/静态工厂里）。**

```javascript
class Employee...
set type(arg) {this._type = Employee.createEmployeeType(arg);}
　static createEmployeeType(aString) {
　　switch(aString) {
　　　case "engineer": return new Engineer();
　　　case "manager":  return new Manager ();
　　　case "salesman": return new Salesman();
　　　default: throw new Error(`Employee cannot be of type ${aString}`);
　　}
　}
class EmployeeType {
}
class Engineer extends EmployeeType {
　toString() {return "engineer";}
}
class Manager extends EmployeeType {
　toString() {return "manager";}
}
class Salesman extends EmployeeType {
　toString() {return "salesman";}
}
```

> [!note] 是否保留空的 `EmployeeType` 超类
> **"如果重构到此为止的话，空的 `EmployeeType` 类可以去掉。但我更愿意留着它，用来明确表达各个子类之间的关系。并且有一个超类，也方便把其他行为搬移进去，例如我专门放在 `toString` 函数里的'名字大写'逻辑，就可以搬到超类。"**

```javascript
class Employee...
toString() {
  return `${this._name} (${this.type.capitalizedName})`;
}
class EmployeeType...
get capitalizedName() {
  return this.toString().charAt(0).toUpperCase()
    + this.toString().substr(1).toLowerCase();
}
```

> [!info] 与第 1 版的关系（作者说明）
> **"熟悉本书第 1 版的读者大概能看出，这个例子来自第 1 版的'以 State/Strategy 取代类型码'重构手法。现在我认为这是以间接继承的方式使用以子类取代类型码，所以就不再将其作为一个单独的重构手法了。（而且我也一直不喜欢那个老重构手法的名字。）"**

---

### 12.7 移除子类（Remove Subclass）（p447）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 以字段取代子类（Replace Subclass with Fields） |
| **原书交叉引用页码** | 369 |
| **反向重构** | 以子类取代类型码（12.6，交叉引用 362） |

**速览：**

```javascript
// 重构前
class Person {
　get genderCode() {return "X";}
}
class Male extends Person {
　get genderCode() {return "M";}
}
class Female extends Person {
　get genderCode() {return "F";}
}
// 重构后
class Person {
  get genderCode() {return this._genderCode;}
}
```

> [!note] 动机
> 1. **"子类很有用，它们为数据结构的多样和行为的多态提供支持，它们是针对差异编程的好工具。但随着软件的演化，子类所支持的变化可能会被搬移到别处，甚至完全去除，这时子类就失去了价值。"**
> 2. **"有时添加子类是为了应对未来的功能，结果构想中的功能压根没被构造出来，或者用了另一种方式构造，使该子类不再被需要了。"**
> 3. **"子类存在着就有成本，阅读者要花心思去理解它的用意，所以如果子类的用处太少，就不值得存在了。此时，最好的选择就是移除子类，将其替换为超类中的一个字段。"**

> [!tip] 做法（逐步）
> 1. **使用以工厂函数取代构造函数（334），把子类的构造函数包装到超类的工厂函数中。**
>    - **如果构造函数的客户端用一个数组字段来决定实例化哪个子类，可以把这个判断逻辑放到超类的工厂函数中。**
> 2. **如果有任何代码检查子类的类型，先用提炼函数（106）把类型检查逻辑包装起来，然后用搬移函数（198）将其搬到超类。每次修改后执行测试。**
> 3. **新建一个字段，用于代表子类的类型。**
> 4. **将原本针对子类的类型做判断的函数改为使用新建的类型字段。**
> 5. **删除子类。**
> 6. **测试。**

> [!warning] 一次移除多个子类时
> **"本重构手法常用于一次移除多个子类，此时需要先把这些子类都封装起来（添加工厂函数、搬移类型检查），然后再逐个将它们折叠到超类中。"**

#### 范例：Person / Male / Female（p448）

**起点：代码中遗留了两个子类。**

```javascript
class Person...
constructor(name) {
　this._name = name;
}
get name()    {return this._name;}
get genderCode() {return "X";}
// snip
class Male extends Person {
　get genderCode() {return "M";}
}
class Female extends Person {
　get genderCode() {return "F";}
}
```

> [!note] 判断
> **"如果子类就干这点儿事，那真的没必要存在。不过，在移除子类之前，通常有必要检查使用方代码是否有依赖于特定子类的行为，这样的行为需要被搬移到子类中。在这个例子里，我找到一些客户端代码基于子类的类型做判断，不过这也不足以成为保留子类的理由。"**

**第 1 步：先把"创建子类对象"封装成工厂函数（以工厂函数取代构造函数（334））。最直接的方式是为每个构造函数分别创建一个工厂函数。**

```javascript
// 客户端
const numberOfMales = people.filter(p => p instanceof Male).length;
// 方式一：为每个构造函数分别创建工厂函数
function createPerson(name) {
　return new Person(name);
}
function createMale(name) {
　return new Male(name);
}
function createFemale(name) {
　return new Female(name);
}
```

> [!note] 为什么这里作者选了另一种
> **"虽然这是最直接的选择，但这样的对象经常是从输入源加载出来，直接根据性别代码创建对象。"**

```javascript
// 实际的数据加载代码
function loadFromInput(data) {
　const result = [];
　data.forEach(aRecord => {
　　let p;
　　switch (aRecord.gender) {
　　　case 'M': p = new Male(aRecord.name); break;
　　　case 'F': p = new Female(aRecord.name); break;
　　　default: p = new Person(aRecord.name);
　　}
　　result.push(p);
　});
　return result;
}
```

**第 2 步：先用提炼函数（106）把"选择哪个类来实例化"的逻辑提炼成工厂函数。**

```javascript
function createPerson(aRecord) {
　let p;
　switch (aRecord.gender) {
　　case 'M': p = new Male(aRecord.name); break;
　　case 'F': p = new Female(aRecord.name); break;
　　default: p = new Person(aRecord.name);
　}
　return p;
}
function loadFromInput(data) {
　const result = [];
　data.forEach(aRecord => {
　　result.push(createPerson(aRecord));
　});
　return result;
}
```

**第 3 步：清理——先用内联变量（123）简化 `createPerson`，再用以管道取代循环（231）简化 `loadFromInput`。**

```javascript
function createPerson(aRecord) {
　switch (aRecord.gender) {
　　case 'M': return new Male  (aRecord.name);
　　case 'F': return new Female(aRecord.name);
　　default:  return new Person(aRecord.name);
　}
}
function loadFromInput(data) {
  return data.map(aRecord => createPerson(aRecord));
}
```

**第 4 步：处理 `instanceof`——"这从来不会是什么好味道"。先用提炼函数（106）把类型检查逻辑提炼出来，再用搬移函数（198）将其移到 `Person` 类。**

```javascript
// 客户端
const numberOfMales = people.filter(p => isMale(p)).length;
function isMale(aPerson) {return aPerson instanceof Male;}
// 搬移后
class Person...
get isMale() {return this instanceof Male;}
// 客户端
const numberOfMales = people.filter(p => p.isMale).length;
```

> [!warning] "超类引用子类"的权衡
> **"重构到这一步，所有与子类相关的知识都已经安全地包装在超类和工厂函数中。（对于'超类引用子类'这种情况，通常我会很警惕，不过这段代码用不了一杯茶的工夫就会被干掉，所以也不用太担心。）"**

**第 5 步：添加一个字段来表示子类之间的差异（用来自别处的类型代码即可），初始化时先设置为默认值。**

```javascript
class Person...
constructor(name, genderCode) {
  this._name = name;
  this._genderCode = genderCode || "X";
}
get genderCode() {return this._genderCode;}
```

> [!info] 作者的建模提醒（原文原样保留）
> **"在初始化时先将其设置为默认值。（顺便说一句，虽然大多数人可以归类为男性或女性，但确实有些人不是这两种性别中的任何一种。忽视这些人的存在，是一个常见的建模错误。）"**

**第 6 步：从"男性"开始折叠——先修改工厂函数令其返回 `Person` 对象，再修改所有 `instanceof` 检查逻辑改为使用性别代码字段；测试，删除 `Male` 子类，再次测试。**

```javascript
function createPerson(aRecord) {
  switch (aRecord.gender) {
    case 'M': return new Person(aRecord.name, "M");
    case 'F': return new Female(aRecord.name);
    default: return new Person(aRecord.name);
  }
}
class Person...
get isMale() {return "M" === this._genderCode;}
```

**第 7 步：对 `Female` 子类也如法炮制。**

```javascript
function createPerson(aRecord) {
  switch (aRecord.gender) {
    case 'M': return new Person(aRecord.name, "M");
    case 'F': return new Person(aRecord.name, "F");
    default: return new Person(aRecord.name);
  }
}
```

> [!warning] 类型代码分配"失衡"要修掉（作者的洁癖）
> **"类型代码的分配有点儿失衡，默认情况没有类型代码，这种情况让我很烦心。未来阅读代码的人会一直好奇背后的原因。所以我更愿意现在做点儿修改，给所有情况都平等地分配类型代码——只要不会引入额外的复杂性就好。"**

```javascript
function createPerson(aRecord) {
  switch (aRecord.gender) {
    case 'M': return new Person(aRecord.name, "M");
    case 'F': return new Person(aRecord.name, "F");
    default: return new Person(aRecord.name, "X");
  }
}
class Person...
constructor(name, genderCode) {
  this._name = name;
  this._genderCode = genderCode || "X";
}
```

---

### 12.8 提炼超类（Extract Superclass）（p453）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 375 |
| **反向重构** | 折叠继承体系（12.9，交叉引用 380） |

**速览：**

```javascript
// 重构前
class Department {
　get totalAnnualCost() {...}
　get name() {...}
　get headCount() {...}
}
class Employee {
　get annualCost() {...}
　get name() {...}
　get id() {...}
}
// 重构后
class Party {
　get name() {...}
　get annualCost() {...}
}
class Department extends Party {
　get annualCost() {...}
　get headCount() {...}
}
class Employee extends Party {
　get annualCost() {...}
　get id() {...}
}
```

> [!note] 动机
> 1. **"如果我看见两个类在做相似的事，可以利用基本的继承机制把它们的相似之处提炼到超类。我可以用字段上移（353）把相同的数据搬到超类，用函数上移（350）搬移相同的行为。"**
> 2. **"很多技术作家在谈到面向对象时，认为继承必须预先仔细计划，应该根据'真实世界'的分类结构建立对象模型。真实世界的分类结构可以作为设计继承关系的提示，但还有很多时候，合理的继承关系是在程序演化的过程中才浮现出来的：我发现了一些共同元素，希望把它们抽取到一处，于是就有了继承关系。"**
> 3. **"另一种选择就是提炼类（182）。这两种方案之间的选择，其实就是继承和委托之间的选择，总之目的都是把重复的行为收拢一处。提炼超类通常是比较简单的做法，所以我会首选这个方案。即便选错了，也总有以委托取代超类（399）这瓶后悔药可吃。"**

> [!tip] 做法（逐步）
> 1. **为原本的类新建一个空白的超类。**
> 2. **如果需要的话，用改变函数声明（124）调整构造函数的签名。**
> 3. **测试。**
> 4. **使用构造函数本体上移（355）、函数上移（350）和字段上移（353）手法，逐一将子类的共同元素上移到超类。**
> 5. **检查留在子类中的函数，看它们是否还有共同的成分。如果有，可以先用提炼函数（106）将其提炼出来，再用函数上移（350）搬到超类。**
> 6. **检查所有使用原本的类的客户端代码，考虑将其调整为使用超类的接口。**

#### 范例：Employee 与 Department（p454）

**起点：两个类都有名字（name），也都有月度成本（monthly cost）和年度成本（annual cost）的概念。**

```javascript
class Employee {
　constructor(name, id, monthlyCost) {
　　this._id = id;
　　this._name = name;
　　this._monthlyCost = monthlyCost;
　}
　get monthlyCost() {return this._monthlyCost;}
　get name() {return this._name;}
　get id() {return this._id;}
　get annualCost() {
　　return this.monthlyCost * 12;
　}
}
class Department {
　constructor(name, staff){
　　this._name = name;
　　this._staff = staff;
　}
　get staff() {return this._staff.slice();}
　get name() {return this._name;}
　get totalMonthlyCost() {
　　return this.staff
　　　.map(e => e.monthlyCost)
　　　.reduce((sum, cost) => sum + cost);
　}
　get headCount() {
　　return this.staff.length;
　}
　get totalAnnualCost() {
　　return this.totalMonthlyCost * 12;
　}
}
```

**第 1 步：创建一个空的超类，让原来的两个类都继承它。**

```javascript
class Party {}
class Employee extends Party {
　constructor(name, id, monthlyCost) {
　　super();
　　this._id = id;
　　this._name = name;
　　this._monthlyCost = monthlyCost;
　}
　// rest of class...
class Department extends Party {
　constructor(name, staff){
　　super();
　　this._name = name;
　　this._staff = staff;
　}
　// rest of class...
```

> [!tip] 作者的起手习惯
> **"在提炼超类时，我喜欢先从数据开始搬移，在 JavaScript 中就需要修改构造函数。我先用字段上移（353）把 `name` 字段搬到超类中。"**

**第 2 步：字段上移（在 JavaScript 中体现为构造函数本体上移）。**

```javascript
class Party...
constructor(name){
  this._name = name;
}
class Employee...
constructor(name, id, monthlyCost) {
  super(name);
  this._id = id;
  this._monthlyCost = monthlyCost;
}
class Department...
constructor(name, staff){
  super(name);
  this._staff = staff;
}
```

**第 3 步：把数据搬到超类的同时，用函数上移（350）把相关的函数也一起搬移——首先是 `name` 函数。**

```javascript
class Party...
get name() {return this._name;}
// class Employee / class Department 中的同名函数随后移除
```

**第 4 步：发现两个"年度成本"函数实现非常相似，但它们各自使用的 `monthlyCost` 和 `totalMonthlyCost` 名字和实现都不同，"意图却是一致"——用改变函数声明（124）将名字统一。**

```javascript
// 原状
class Employee...
get annualCost() {
  return this.monthlyCost * 12;
}
class Department...
get totalAnnualCost() {
  return this.totalMonthlyCost * 12;
}
// 先统一 Department 侧的函数名
class Department...
get totalAnnualCost() {
  return this.monthlyCost * 12;
}
get monthlyCost() { ... }
// 再统一计算年度成本的函数名
class Department...
get annualCost() {
  return this.monthlyCost * 12;
}
```

**第 5 步：现在可以用函数上移（350）把这个函数搬到超类了。**

```javascript
class Party...
get annualCost() {
  return this.monthlyCost * 12;
}
// class Employee / class Department 中的 annualCost 随后移除
```

> [!note] 结果
> **超类 `Party` 持有 `name` + `annualCost`；`Employee` 保留 `id`，`Department` 保留 `headCount`（以及各自的 `monthlyCost` 实现）。**

---

### 12.9 折叠继承体系（Collapse Hierarchy）（p459）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 380 |
| **反向重构** | 提炼超类（12.8，交叉引用 375） |

**速览：**

```javascript
// 重构前
class Employee {...}
class Salesman extends Employee {...}
// 重构后
class Employee {...}
```

> [!note] 动机
> **"在重构类继承体系时，我经常把函数和字段上下移动。随着继承体系的演化，我有时会发现一个类与其超类已经没多大差别，不值得再作为独立的类存在。此时我就会把超类和子类合并起来。"**

> [!tip] 做法（逐步）
> 1. **选择想移除的类：是超类还是子类？**
>    - **"我选择的依据是看哪个类的名字放在未来更有意义。如果两个名字都不够好，我就随便挑一个。"**
> 2. **使用字段上移（353）、字段下移（361）、函数上移（350）和函数下移（359），把所有元素都移到同一个类中。**
> 3. **调整即将被移除的那个类的所有引用点，令它们改而引用合并后留下的类。**
> 4. **移除我们的目标；此时它应该已经成为一个空类。**
> 5. **测试。**

> [!info] 原文说明
> **本节原文（第 459-460 页）未给出独立范例**，只有动机 + 做法 + 上面的速览示意。

---

### 12.10 以委托取代子类（Replace Subclass with Delegate）（p461）

| 项 | 内容 |
| --- | --- |
| **原书交叉引用页码** | 381 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
class Order {
　get daysToShip() {
　　return this._warehouse.daysToShip;
　}
}
class PriorityOrder extends Order {
　get daysToShip() {
　　return this._priorityPlan.daysToShip;
　}
}
// 重构后
class Order {
　get daysToShip() {
　　return (this._priorityDelegate)
　　　? this._priorityDelegate.daysToShip
　　　: this._warehouse.daysToShip;
　}
}
class PriorityOrderDelegate {
　get daysToShip() {
　　return this._priorityPlan.daysToShip
　}
}
```

> [!note] 动机
> 1. **"如果一个对象的行为有明显的类别之分，继承是很自然的表达方式。我可以把共用的数据和行为放在超类中，每个子类根据需要覆写部分特性。在面向对象语言中，继承很容易实现，因此也是程序员熟悉的机制。"**
> 2. **但继承有两个短板：**
>
> | 短板 | 说明 |
> | --- | --- |
> | **① 继承这张牌只能打一次** | **导致行为不同的原因可能有多种，但继承只能用于处理一个方向上的变化。例如：希望"人"的行为既按"年龄段"不同、又按"收入水平"不同——使用继承的话，子类可以是"年轻人"和"老人"，也可以是"富人"和"穷人"，但不能同时采用两种继承方式。** |
> | **② 继承引入了非常紧密的关系** | **在超类上做任何修改，都很可能破坏子类，所以我必须非常小心，并且充分理解子类如何从超类派生。如果两个类的逻辑分处不同的模块、由不同的团队负责，问题就会更麻烦。** |
>
> 3. **"这两个问题用委托都能解决。对于不同的变化原因，我可以委托给不同的类。委托是对象之间常规的关系。与继承关系相比，使用委托关系时接口更清晰、耦合更少。因此，继承关系遇到问题时运用以委托取代子类是常见的情况。"**

> [!warning] 作者对"组合优于继承 / 继承有害"的态度（必背）
> **"有一条流行的原则：'对象组合优于类继承'（'组合'跟'委托'是同一回事）。很多人把这句话解读为'继承有害'，并因此声称绝不应该使用继承。我经常使用继承，部分是因为我知道，如果稍后需要改变，我总可以使用以委托取代子类。继承是一种很有价值的机制，大部分时候能达到效果，不会带来问题。所以我会从继承开始，如果开始出现问题，再转而使用委托。"**
> **"这种用法与前面说的原则实际上是一致的——这条出自名著《设计模式》[gof] 的原则解释了如何让继承和组合协同工作。这条原则之所以强调'组合优于继承'，其实是对彼时继承常被滥用的回应。"**

> [!info] 与设计模式的关系
> **"熟悉《设计模式》一书的读者可以这样来理解本重构手法，就是用状态（State）模式或者策略（Strategy）模式取代子类。这两个模式在结构上是相同的，都是由宿主对象把责任委托给另一个继承体系。以委托取代子类并非总需要建立一个继承体系来接受委托（下面第一个例子就没有），不过建立一个状态或策略的继承体系经常都是有用的。"**

> [!tip] 做法（逐步）
> 1. **如果构造函数有多个调用者，首先用以工厂函数取代构造函数（334）把构造函数包装起来。**
> 2. **创建一个空的委托类，这个类的构造函数应该接受所有子类特有的数据项，并且经常以参数的形式接受一个指回超类的引用。**
> 3. **在超类中添加一个字段，用于安放委托对象。**
> 4. **修改子类的创建逻辑，使其初始化上述委托字段，放入一个委托对象的实例。**
>    - **这一步可以在工厂函数中完成，也可以在构造函数中完成（如果构造函数有足够的信息以创建正确的委托对象的话）。**
> 5. **选择一个子类中的函数，将其移入委托类。使用搬移函数（198）手法搬移上述函数，不要删除源类中的委托代码。**
>    - **如果这个方法用到的其他元素也应该被移入委托对象，就把它们一并搬移。如果它用到的元素应该留在超类中，就在委托对象中添加一个字段，令其指向超类的实例。**
> 6. **如果被搬移的源函数还在子类之外被调用了，就把留在源类中的委托代码从子类移到超类，并在委托代码之前加上卫语句，检查委托对象存在。如果子类之外已经没有其他调用者，就用移除死代码（237）去掉已经没人使用的委托代码。**
> 7. **如果有多个委托类，并且其中的代码出现了重复，就使用提炼超类（375）手法消除重复。此时如果默认行为已经被移入了委托类的超类，源超类的委托函数就不再需要卫语句了。**
> 8. **测试。**
> 9. **重复上述过程，直到子类中所有函数都搬到委托类。**
> 10. **找到所有调用子类构造函数的地方，逐一将其改为使用超类的构造函数。**
> 11. **测试。**
> 12. **运用移除死代码（237）去掉子类。**

#### 范例：演出预订（Booking / PremiumBooking）（p463）

**起点：**

```javascript
class Booking...
constructor(show, date) {
  this._show = show;
  this._date = date;
}
// 子类：专门用于预订高级（premium）票，要考虑各种附加服务（extra）
class PremiumBooking extends Booking...
constructor(show, date, extras) {
  super(show, date);
  this._extras = extras;
}
```

**三处有代表性的差异：**

```javascript
// ① 简单的覆写：常规票只在非高峰日提供"对话创作者"环节（talkback）
class Booking...
get hasTalkback() {
　return this._show.hasOwnProperty('talkback') && !this.isPeakDay;
}
class PremiumBooking...
get hasTalkback() {
  return this._show.hasOwnProperty('talkback');
}
// ② 覆写但调用了超类方法（子类扩展超类行为）
class Booking...
get basePrice() {
  let result = this._show.price;
  if (this.isPeakDay) result += Math.round(result * 0.15);
  return result;
}
class PremiumBooking...
get basePrice() {
  return Math.round(super.basePrice + this._extras.premiumFee);
}
// ③ 子类独有的行为（超类中没有）
class PremiumBooking...
get hasDinner() {
  return this._extras.hasOwnProperty('dinner') && !this.isPeakDay;
}
```

> [!note] 作者对继承在此例中"还算好用"的诚实评价（p465）
> **"继承在这个例子中工作良好。即使不了解子类，我同样也可以理解超类的逻辑。子类只描述自己与超类的差异——既避免了重复，又清晰地表述了自己引入的差异。"**
> **"说真的，它也并非如此完美。超类的一些结构只在特定的子类存在时才有意义……所以，尽管大部分时候我可以修改超类而不必理解子类，但如果刻意不关注子类的存在，在修改超类时偶尔有可能会破坏子类。不过，如果这种'偶尔'发生得不太频繁，继承就还是划算的——只要我有良好的测试，当子类被破坏时就能及时发现。"**

> [!question] 那为什么要改？（三个动因）
> 1. **"因为继承只能使用一次，如果我有别的原因想使用继承，并且这个新的原因比'高级预订'更有必要，就需要换一种方式来处理高级预订。"**
> 2. **"另外，我可能需要动态地把普通预订升级成高级预订，例如提供 `aBooking.bePremium()` 这样一个函数。"**
> 3. **"有时我需要修改数据本身的结构，而不重建整个数据结构。如果一个 `Booking` 对象被很多地方引用，也很难将其整个替换掉。此时，就有必要允许在'普通预订'和'高级预订'之间来回转换。"**

**第 1 步：客户端直接调用两个类的构造函数，去除子类会改变对象创建的方式，所以先用以工厂函数取代构造函数（334）把构造函数封装起来。**

```javascript
// 顶层作用域
function createBooking(show, date) {
  return new Booking(show, date);
}
function createPremiumBooking(show, date, extras) {
  return new PremiumBooking (show, date, extras);
}
// 进行普通预订的客户端
aBooking = createBooking(show, date);
// 进行高级预订的客户端
aBooking = createPremiumBooking(show, date, extras);
```

**第 2 步：新建委托类。构造函数参数有两部分：首先是指向 `Booking` 对象的反向引用，随后是只有子类才需要的那些数据。**

```javascript
class PremiumBookingDelegate...
constructor(hostBooking, extras) {
  this._host = hostBooking;
  this._extras = extras;
}
```

> [!note] 为什么需要反向引用
> **"我需要传入反向引用，是因为子类的几个函数需要访问超类中的数据。有继承关系的时候，访问这些数据很容易；而在委托关系中，就得通过反向引用来访问。"**

**第 3 步：在"创建高级预订"的工厂函数中把委托对象与 `Booking` 对象关联起来。**

```javascript
// 顶层作用域
function createPremiumBooking(show, date, extras) {
  const result = new PremiumBooking (show, date, extras);
  result._bePremium(extras);
  return result;
}
class Booking...
_bePremium(extras) {
  this._premiumDelegate = new PremiumBookingDelegate(this, extras);
}
```

> [!tip] 两个细节
> 1. **`_bePremium` 函数以下划线开头，表示这个函数不应该被当作 `Booking` 类的公共接口。当然，如果最终我们希望允许普通预订转换成高级预订，这个函数也可以成为公共接口。**
> 2. **也可以在 `Booking` 类的构造函数中构建它与委托对象之间的联系（通过额外参数，或通过 `extras` 参数来表示）。"不过我还是更愿意在工厂函数中构建这层联系，因为这样可以把意图表达得更明确。"**

**第 4 步：搬移 `hasTalkback`（简单覆写）。用搬移函数（198）把子类中的函数搬到委托类；原本访问超类数据的代码改为调用 `_host` 对象。**

```javascript
class PremiumBookingDelegate...
get hasTalkback() {
  return this._host._show.hasOwnProperty('talkback');
}
class PremiumBooking...
get hasTalkback() {
  return this._premiumDelegate.hasTalkback;
}
```

**第 5 步：测试；然后把子类中的函数删掉（只留委托转发）——此时"应该有一些测试失败，因为原本有些代码会用到子类上的 `hasTalkback` 函数"。修复方法：在超类的函数中添加适当的分发逻辑。**

```javascript
class Booking...
get hasTalkback() {
  return (this._premiumDelegate)
    ? this._premiumDelegate.hasTalkback
    : this._show.hasOwnProperty('talkback') && !this.isPeakDay;
}
```

**第 6 步：处理 `basePrice`——"有一点儿小麻烦：子类中调用了超类中的同名函数（在这种'子类扩展超类行为'的用法中，这种情况很常见）。把子类的代码移到委托类时，需要继续调用超类的逻辑——但我不能直接调用 `this._host.basePrice`，这会导致无穷递归，因为 `_host` 对象就是 `PremiumBooking` 对象自己。"**

> [!warning] 无穷递归陷阱（必背）
> 委托类里**不能**调用 `this._host.basePrice`（会递归回超类的分发逻辑）。作者给了两个解法：

**解法一：用提炼函数（106）把"基本价格"的计算逻辑提炼出来，把分发逻辑与价格计算逻辑拆开。**

```javascript
class Booking...
get basePrice() {
　return (this._premiumDelegate)
　　? this._premiumDelegate.basePrice
　　: this._privateBasePrice;
}
get _privateBasePrice() {
　let result = this._show.price;
　if (this.isPeakDay) result += Math.round(result * 0.15);
　return result;
}
class PremiumBookingDelegate...
get basePrice() {
  return Math.round(this._host._privateBasePrice + this._extras.premiumFee);
}
```

**解法二（作者更偏爱）：重新定义委托对象中的函数，使其成为基础函数的扩展。**

```javascript
class Booking...
get basePrice() {
  let result = this._show.price;
  if (this.isPeakDay) result += Math.round(result * 0.15);
  return (this._premiumDelegate)
    ? this._premiumDelegate.extendBasePrice(result)
    : result;
}
class PremiumBookingDelegate...
extendBasePrice(base) {
  return Math.round(base + this._extras.premiumFee);
}
```

> [!note] 选择理由
> **"两种办法都可行，我更偏爱后者一点儿，因为需要的代码较少。"**

**第 7 步：处理只存在于子类中的函数 `hasDinner`——搬到委托类，并在 `Booking` 类中添加分发逻辑。**

```javascript
class PremiumBookingDelegate...
get hasDinner() {
  return this._extras.hasOwnProperty('dinner') && !this._host.isPeakDay;
}
class Booking...
get hasDinner() {
  return (this._premiumDelegate)
    ? this._premiumDelegate.hasDinner
    : undefined;
}
```

> [!info] 关于返回 `undefined`
> **"在 JavaScript 中，如果尝试访问一个没有定义的属性，就会得到 `undefined`，所以我在这个函数中也这样做。（尽管我直觉认为应该抛出错误，我所熟悉的其他面向对象动态语言就是这样做的。）"**

**第 8 步：所有行为都搬移出去后，修改工厂函数令其返回超类的实例；运行测试；然后删除子类。**

> [!warning] 作者对本重构的诚实评价（不要以为它总是"提升质量"）
> **"只看这个重构本身，我并不觉得代码质量得到了提升。继承原本很好地应对了需求场景，换成委托以后，我增加了分发逻辑、双向引用，复杂度上升不少。不过这个重构可能还是值得的，因为现在'是否高级预订'这个状态可以改变了，并且我也可以用继承来达成其他目的了。如果有这些需求的话，去除原有的继承关系带来的损失可能还是划算的。"**

#### 范例：取代继承体系（p471）

**场景：鸟儿（bird）系统即将区分"野生的"（wild）与"家养的"（captive）。"但继承只能用一次，所以如果想用子类来表现'野生'和'家养'的差异，就得先去掉关于'不同品种'的继承关系。"**

**起点（品种继承体系）：**

```javascript
function createBird(data) {
　switch (data.type) {
　　case 'EuropeanSwallow':
　　　return new EuropeanSwallow(data);
　　case 'AfricanSwallow':
　　　return new AfricanSwallow(data);
　　case 'NorweigianBlueParrot':
　　　return new NorwegianBlueParrot(data);
　　default:
　　　return new Bird(data);
　}
}
class Bird {
　constructor(data) {
　　this._name = data.name;
　　this._plumage = data.plumage;
　}
　get name()  {return this._name;}
　get plumage() {
　　return this._plumage || "average";
　}
　get airSpeedVelocity() {return null;}
}
class EuropeanSwallow extends Bird {
　get airSpeedVelocity() {return 35;}
}
class AfricanSwallow extends Bird {
　constructor(data) {
　　super (data);
　　this._numberOfCoconuts = data.numberOfCoconuts;
　}
　get airSpeedVelocity() {
　　return 40 - 2 * this._numberOfCoconuts;
　}
}
class NorwegianBlueParrot extends Bird {
　constructor(data) {
　　super (data);
　　this._voltage = data.voltage;
　　this._isNailed = data.isNailed;
　}
　get plumage() {
　　if (this._voltage > 100) return "scorched";
　　else return this._plumage || "beautiful";
　}
　get airSpeedVelocity() {
　　return (this._isNailed) ? 0 : 10 + this._voltage / 10;
　}
}
```

> [!tip] 多子类时的策略
> **"在涉及多个子类时，我会一次处理一个子类，先从简单的开始——在这里，最简单的当属 EuropeanSwallow（欧洲燕）。我先给它建一个空的委托类。"**（`class EuropeanSwallowDelegate {}`；**"委托类中暂时还没有传入任何数据或反向引用。在这个例子里，我会在需要时再引入这些参数。"**）

**第 1 步：决定如何初始化委托字段——由于构造函数接受的唯一参数 `data` 包含了所有信息，作者决定在构造函数中初始化委托字段，并建一个按类型码选择委托对象的函数。**

```javascript
class Bird...
constructor(data) {
　this._name = data.name;
　this._plumage = data.plumage;
　this._speciesDelegate = this.selectSpeciesDelegate(data);
}
　selectSpeciesDelegate(data) {
　　switch(data.type) {
　　　case 'EuropeanSwallow':
　　　　return new EuropeanSwallowDelegate();
　　　default: return null;
　　}
　}
```

**第 2 步：用搬移函数（198）搬移 `airSpeedVelocity`，修改超类函数加入分发，然后删除子类。**

```javascript
class EuropeanSwallowDelegate...
get airSpeedVelocity() {return 35;}
class EuropeanSwallow...
get airSpeedVelocity() {return this._speciesDelegate.airSpeedVelocity;}
class Bird...
get airSpeedVelocity() {
  return this._speciesDelegate ? this._speciesDelegate.airSpeedVelocity : null;
}
```

**第 3 步：处理 AfricanSwallow——委托类的构造函数这次需要传入 `data` 参数。**

```javascript
class AfricanSwallowDelegate...
constructor(data) {
  this._numberOfCoconuts = data.numberOfCoconuts;
}
class Bird…
selectSpeciesDelegate(data) {
　switch(data.type) {
　　case 'EuropeanSwallow':
　　　return new EuropeanSwallowDelegate();
　　case 'AfricanSwallow':
　　　return new AfricanSwallowDelegate(data);
　　default: return null;
　}
}
class AfricanSwallowDelegate...
get airSpeedVelocity() {
  return 40 - 2 * this._numberOfCoconuts;
}
class AfricanSwallow...
get airSpeedVelocity() {
  return this._speciesDelegate.airSpeedVelocity;
}
// 然后删掉 AfricanSwallow 子类
```

**第 4 步：处理 NorwegianBlueParrot（步骤同上，直接展示结果）。**

```javascript
class NorwegianBlueParrotDelegate...
constructor(data) {
  this._voltage = data.voltage;
  this._isNailed = data.isNailed;
}
get airSpeedVelocity() {
  return (this._isNailed) ? 0 : 10 + this._voltage / 10;
}
```

**第 5 步（本范例真正的难点）：NorwegianBlueParrot 还覆写了 `plumage`。搬移不难，但需要修改构造函数，放入对 `Bird` 对象的反向引用。**

```javascript
class NorwegianBlueParrot...
get plumage() {
  return this._speciesDelegate.plumage;
}
class NorwegianBlueParrotDelegate...
get plumage() {
　if (this._voltage > 100) return "scorched";
　else return this._bird._plumage || "beautiful";
}
constructor(data, bird) {
　this._bird = bird;
　this._voltage = data.voltage;
　this._isNailed = data.isNailed;
}
class Bird...
selectSpeciesDelegate(data) {
　switch(data.type) {
　　case 'EuropeanSwallow':
　　　return new EuropeanSwallowDelegate();
　　case 'AfricanSwallow':
　　　return new AfricanSwallowDelegate(data);
　　case 'NorweigianBlueParrot':
　　　return new NorwegianBlueParrotDelegate(data, this);
　　default: return null;
　}
}
```

> [!warning] 麻烦之处：不能让 `Bird.plumage` 无条件转发
> **"麻烦之处在于如何去掉子类中的 `plumage` 函数。如果我像下面这么干就会得到一大堆错误，因为其他品种的委托类没有 `plumage` 这个属性。"**
> ```javascript
> class Bird...
> get plumage() {
>   if (this._speciesDelegate)
>     return this._speciesDelegate.plumage;
>   else
>     return this._plumage || "average";
> }
> ```

**方案 A（作者强烈反对）：显式类型检查。**

```javascript
class Bird...
get plumage() {
  if (this._speciesDelegate instanceof NorwegianBlueParrotDelegate)
    return this._speciesDelegate.plumage;
  else
    return this._plumage || "average";
}
```

> [!warning] 作者的评价
> **"不过我超级反感这种做法，希望你也能闻出同样的坏味道。像这样的显式类型检查几乎总是坏主意。"**

**方案 B：在其他委托类中实现默认行为——但这又造成了 `plumage` 默认行为的重复，"如果这还不够糟糕的话，还有一个'额外奖励'：构造函数中给 `_bird` 反向引用赋值的代码也会重复。"**

```javascript
class EuropeanSwallowDelegate...
get plumage() {
  return this._bird._plumage || "average";
}
class AfricanSwallowDelegate...
get plumage() {
  return this._bird._plumage || "average";
}
```

**方案 C（正解）：用提炼超类（375）从各个代理类中提炼出一个共同继承的超类。**

```javascript
class SpeciesDelegate {
　constructor(data, bird) {
　　this._bird = bird;
　}
　get plumage() {
　　return this._bird._plumage || "average";
　}
class EuropeanSwallowDelegate extends SpeciesDelegate {
class AfricanSwallowDelegate extends SpeciesDelegate {
　constructor(data, bird) {
　　super(data,bird);
　　this._numberOfCoconuts = data.numberOfCoconuts;
}
class NorwegianBlueParrotDelegate extends SpeciesDelegate {
　constructor(data, bird) {
　　super(data, bird);
　　this._voltage = data.voltage;
　　this._isNailed = data.isNailed;
}
```

**第 6 步：有了共同的超类以后，就可以把 `SpeciesDelegate` 字段默认设置为这个超类的实例，并把 `Bird` 类中的默认行为搬移到 `SpeciesDelegate` 超类中——于是 `Bird` 中的分发逻辑彻底消失。**

```javascript
class Bird...
selectSpeciesDelegate(data) {
　switch(data.type) {
　　case 'EuropeanSwallow':
　　　return new EuropeanSwallowDelegate(data, this);
　　case 'AfricanSwallow':
　　　return new AfricanSwallowDelegate(data, this);
　　case 'NorweigianBlueParrot':
　　　return new NorwegianBlueParrotDelegate(data, this);
　　default: return new SpeciesDelegate(data, this);
　}
}
// rest of bird’s code...
get plumage() {return this._speciesDelegate.plumage;}
get airSpeedVelocity() {return this._speciesDelegate.airSpeedVelocity;}
class SpeciesDelegate...
get airSpeedVelocity() {return null;}
```

**最终状态（p478-479）：**

```javascript
function createBird(data) {
　return new Bird(data);
}
class Bird {
　constructor(data) {
　　this._name = data.name;
　　this._plumage = data.plumage;
　　this._speciesDelegate = this.selectSpeciesDelegate(data);
　}
　get name()    {return this._name;}
　get plumage() {return this._speciesDelegate.plumage;}
　get airSpeedVelocity() {return this._speciesDelegate.airSpeedVelocity;}
　selectSpeciesDelegate(data) {
　　switch(data.type) {
　　　case 'EuropeanSwallow':
　　　　return new EuropeanSwallowDelegate(data, this);
　　　case 'AfricanSwallow':
　　　　return new AfricanSwallowDelegate(data, this);
　　　case 'NorweigianBlueParrot':
　　　　return new NorwegianBlueParrotDelegate(data, this);
　　　default: return new SpeciesDelegate(data, this);
　　}
　}
　// rest of bird’s code...
}
class SpeciesDelegate {
　constructor(data, bird) {
　　this._bird = bird;
　}
　get plumage() {
　　return this._bird._plumage || "average";
　}
　get airSpeedVelocity() {return null;}
}
class EuropeanSwallowDelegate extends SpeciesDelegate {
　get airSpeedVelocity() {return 35;}
}
class AfricanSwallowDelegate extends SpeciesDelegate {
　constructor(data, bird) {
　　super(data,bird);
　　this._numberOfCoconuts = data.numberOfCoconuts;
　}
　get airSpeedVelocity() {
　　return 40 - 2 * this._numberOfCoconuts;
　}
}
class NorwegianBlueParrotDelegate extends SpeciesDelegate {
　constructor(data, bird) {
　　super(data, bird);
　　this._voltage = data.voltage;
　　this._isNailed = data.isNailed;
　}
　get airSpeedVelocity() {
　　return (this._isNailed) ? 0 : 10 + this._voltage / 10;
　}
　get plumage() {
　　if (this._voltage > 100) return "scorched";
　　else return this._bird._plumage || "beautiful";
　}
}
```

> [!abstract] 本范例的收获（作者自问自答）
> **"除了给 `Bird` 类重新被继承的机会，从这个重构中我还有什么收获？新的继承体系范围更收拢了，只涉及各个品种不同的数据和行为，各个品种相同的代码则全都留在了 `Bird` 中，它未来的子类也将得益于这些共用的行为。"**
> **"我喜欢这种办法，因为它简化了 `Bird` 类中的委托函数。我可以一目了然地看到哪些行为已经被委托给 `SpeciesDelegate`，哪些行为还留在 `Bird` 类中。"**

> [!tip] 留给读者的练习 + 作者的金句（p480）
> **"在前面的'演出预订'的例子中，我也可以采用同样的手法，创建一个委托超类。这样在 `Booking` 类中就不需要分发逻辑，直接调用委托对象即可，让继承关系来搞定分发。不过写到这儿，我要去吃晚饭了，就把这个练习留给读者吧。"**
> **"从这两个例子看来，'对象组合优于类继承'这句话更确切的表述可能应该是'审慎地组合使用对象组合与类继承，优于单独使用其中任何一种'——不过这就不太上口了。"**

---

### 12.11 以委托取代超类（Replace Superclass with Delegate）（p481）

| 项 | 内容 |
| --- | --- |
| **曾用名** | 以委托取代继承（Replace Inheritance with Delegation） |
| **原书交叉引用页码** | 399 |
| **反向重构** | — |

**速览：**

```javascript
// 重构前
class List {...}
class Stack extends List {...}
// 重构后
class Stack {
  constructor() {
    this._storage = new List();
  }
}
class List {...}
```

> [!note] 动机：经典误用——让栈继承列表
> **"在对象技术发展早期，有一个经典的误用继承的例子：让栈（stack）继承列表（list）。这个想法的出发点是想复用列表类的数据存储和操作能力。虽说复用是一件好事，但这个继承关系有问题：列表类的所有操作都会出现在栈类的接口上，然而其中大部分操作对一个栈来说并不适用。更好的做法应该是把列表作为栈的字段，把必要的操作委派给列表就行了。"**
> **"这就是一个用得上以委托取代超类手法的例子——如果超类的一些函数对子类并不适用，就说明我不应该通过继承来获得超类的功能。"**

> [!warning] 合理继承关系的两个特征（判断标准，必背）
>
> | 特征 | 说明 |
> | --- | --- |
> | **① 子类用得上超类的所有函数** | 否则不该继承 |
> | **② 子类的所有实例都应该是超类的实例** | **"通过超类的接口来使用子类的实例应该完全不出问题"** |
>
> **反例（作者命名）："假如我有一个车模（car model）类，其中有名称、引擎大小等属性，我可能想复用这些特性来表示真正的汽车（car），并在子类上添加 VIN 编号、制造日期等属性。然而汽车终归不是模型。这是一种常见而又经常不易察觉的建模错误，我称之为'类型与实例名不符实'（type-instance homonym）[mf-tih]。"**

> [!note] 其他使用理由与代价
> 1. **"使用委托关系能更清晰地表达'这是另一个东西，我只是需要用到其中携带的一些功能'这层意思。"**
> 2. **"即便在子类继承是合理的建模方式的情况下，如果子类与超类之间的耦合过强，超类的变化很容易破坏子类的功能，我还是会使用以委托取代超类。"**
> 3. **代价："这样做的缺点就是，对于宿主类（也就是原来的子类）和委托类（也就是原来的超类）中原本一样的函数，现在我必须在宿主类中挨个编写转发函数。不过还好，这种转发函数虽然写起来乏味，但它们都非常简单，几乎不可能出错。"**
> 4. **作者的态度："有些人在这个方向上走得更远，他们建议完全避免使用继承，但我不同意这种观点。……所以我的建议是，首先（尽量）使用继承，如果发现继承有问题，再使用以委托取代超类。"**

> [!tip] 做法（逐步）
> 1. **在子类中新建一个字段，使其引用超类的一个对象，并将这个委托引用初始化为超类的新实例。**
> 2. **针对超类的每个函数，在子类中创建一个转发函数，将调用请求转发给委托引用。每转发一块完整逻辑，都要执行测试。**
>    - **大多数时候，每转发一个函数就可以测试，但一对设值/取值必须同时转移，然后才能测试。**
> 3. **当所有超类函数都被转发函数覆写后，就可以去掉继承关系。**

#### 范例：Scroll 与 CatalogItem（p482）

**场景：古城图书馆给上古卷轴（scroll）编制目录（catalog），每份卷轴有 ID、标题（title）和一系列标签（tag）。**

```javascript
class CatalogItem...
constructor(id, title, tags) {
　this._id = id;
　this._title = title;
　this._tags = tags;
}
get id() {return this._id;}
get title() {return this._title;}
hasTag(arg) {return this._tags.includes(arg);}
// 卷轴需要日常清扫，因此 Scroll 继承了 CatalogItem，并扩展出"需要清扫"相关的数据
class Scroll extends CatalogItem...
constructor(id, title, tags, dateLastCleaned) {
　super(id, title, tags);
　this._lastCleaned = dateLastCleaned;
}
needsCleaning(targetDate) {
　const threshold = this.hasTag("revered") ? 700 : 1500;
　return this.daysSinceLastCleaning(targetDate) > threshold ;
}
daysSinceLastCleaning(targetDate) {
　return this._lastCleaned.until(targetDate, ChronoUnit.DAYS);
}
```

> [!warning] 建模错误在哪
> **"真实存在的卷轴和只存在于纸面上的目录项，是完全不同的两种东西。比如说，关于'如何治疗灰鳞病'的卷轴可能有好几卷，但在目录上却只记录一个条目。"**
> **"这样的建模错误很多时候可以置之不理……如果这些数据从不发生改变，我完全可以接受这样的表现形式。但如果需要更新其中某处数据，我就必须非常小心，确保同一个目录项对应的所有数据副本都被正确地更新。"**
> **"就算没有数据更新的问题，我还是希望改变这两个类之间的关系。把'目录项'作为'卷轴'的超类很可能会把未来的程序员搞迷糊，因此这是一个糟糕的模型。"**

**第 1 步：在 `Scroll` 类中创建一个属性，令其指向一个新建的 `CatalogItem` 实例。**

```javascript
class Scroll extends CatalogItem...
constructor(id, title, tags, dateLastCleaned) {
  super(id, title, tags);
  this._catalogItem = new CatalogItem(id, title, tags);
  this._lastCleaned = dateLastCleaned;
}
```

**第 2 步：对于子类中用到所有属于超类的函数，逐一创建转发函数。**

```javascript
class Scroll...
get id() {return this._catalogItem.id;}
get title() {return this._catalogItem.title;}
hasTag(aString) {return this._catalogItem.hasTag(aString);}
```

**第 3 步：去除 `Scroll` 与 `CatalogItem` 之间的继承关系。**

```javascript
class Scroll extends CatalogItem{
  constructor(id, title, tags, dateLastCleaned) {
    super(id, title, tags);
    this._catalogItem = new CatalogItem(id, title, tags);
    this._lastCleaned = dateLastCleaned;
  }
}
```

> [!note] 基本重构到此完成，但本例还有收尾工作
> **"前面的重构把 `CatalogItem` 变成了 `Scroll` 的一个组件：每个 `Scroll` 对象包含一个独一无二的 `CatalogItem` 对象。在使用本重构的很多情况下，这样处理就够了。但在这个例子中，更好的建模方式应该是：关于灰鳞病的一个目录项，对应于图书馆中的 6 份卷轴，因为这 6 份卷轴都是同一个标题。这实际上是要运用将值对象改为引用对象（256）。"**

**第 4 步（前置修复）：原来 `Scroll` 类使用了 `CatalogItem` 类的 `id` 字段来保存自己的 ID。"但如果我把 `CatalogItem` 当作引用来处理，那么透过这个引用获得的 ID 就应该是目录项的 ID，而不是卷轴的 ID。也就是说，我需要在 `Scroll` 类上添加 `id` 字段……这一步既可以说是搬移，也可以说是拆分。"**

```javascript
class Scroll...
constructor(id, title, tags, dateLastCleaned) {
  this._id = id;
  this._catalogItem = new CatalogItem(null, title, tags);
  this._lastCleaned = dateLastCleaned;
}
get id() {return this._id;}
```

> [!warning] 临时状态要能识别
> **"用 `null` 作为 ID 值创建目录项，这种操作一般而言应该触发警报了，不过这只是我在重构过程中的临时状态，可以暂时忍受。等我重构完成，多个卷轴会指向一个共享的目录项，而后者也会有合适的 ID。"**

**第 5 步：将值对象改为引用对象（256）的第一步——找到或创建一个仓库对象（repository）。作者发现有一个仓库对象负责提供 `CatalogItem` 对象，并用 ID 作为索引。**

```javascript
// 当前的加载程序
加载程序...
const scrolls = aDocument
　　　.map(record => new Scroll(record.id,
　　　　　　　　　　　　　　　　record.catalogData.title,
　　　　　　　　　　　　　　　　record.catalogData.tags,
　　　　　　　　　　　　　　　　LocalDate.parse(record.lastCleaned)));
```

> [!note] 一个容易被忽略的点
> **"我的下一项任务就是要想办法把这个 ID 值放进 `Scroll` 对象的构造函数。还好，输入数据中有这个值，不过之前一直被无视了，因为在使用继承的时候用不着。"**

**第 6 步：运用改变函数声明（124），把整个目录对象以及目录项的 ID 都作为参数传给 `Scroll` 的构造函数。**

```javascript
// 加载程序
const scrolls = aDocument
　　　.map(record => new Scroll(record.id,
　　　　　　　　　　　　　　　　record.catalogData.title,
　　　　　　　　　　　　　　　　record.catalogData.tags,
　　　　　　　　　　　　　　　　LocalDate.parse(record.lastCleaned),
　　　　　　　　　　　　　　　　record.catalogData.id,
　　　　　　　　　　　　　　　　catalog));
class Scroll...
constructor(id, title, tags, dateLastCleaned, catalogID, catalog) {
　this._id = id;
　this._catalogItem = new CatalogItem(null, title, tags);
　this._lastCleaned = dateLastCleaned;
}
```

**第 7 步：修改 `Scroll` 的构造函数，用传入的 `catalogID` 来查找对应的 `CatalogItem` 对象，并引用这个对象（而不再新建 `CatalogItem` 对象）。**

```javascript
class Scroll...
constructor(id, title, tags, dateLastCleaned, catalogID, catalog) {
  this._id = id;
  this._catalogItem = catalog.get(catalogID);
  this._lastCleaned = dateLastCleaned;
}
```

**第 8 步：`Scroll` 的构造函数已经不再需要传入 `title` 和 `tags` 这两个参数了，用改变函数声明（124）把它们去掉。**

```javascript
class Scroll...
constructor(id, title, tags, dateLastCleaned, catalogID, catalog) {
　this._id = id;
　this._catalogItem = catalog.get(catalogID);
　this._lastCleaned = dateLastCleaned;
}
```

> [!info] 原文呈现提示
> 语料第 485-486 页 `Scroll` 构造函数在"去掉 `title`/`tags` 参数"这一步的**最终签名仍写作 `constructor(id, title, tags, dateLastCleaned, catalogID, catalog)`**（与正文"已经不需要……把它们去掉"的表述存在呈现上的不一致）。**本笔记按原文照录，不做推测性改写，并在此显式标注该不一致。**

> [!question] 12.10 / 12.11 怎么区分
> | 场景 | 手法 |
> | --- | --- |
> | **子类**是超类的一种变体，但"变化的维度"不止一个 / 需要动态切换 | **12.10 以委托取代子类**（超类保留，子类被替换为委托对象 + 分发逻辑） |
> | **超类**的一部分函数对子类不适用 / 子类实例其实不是超类实例（类型与实例名不符实） | **12.11 以委托取代超类**（去掉继承，改为字段持有 + 转发函数） |

---

## 附录：原书索引（未展开）

> [!info] 语料末尾（p487 ~ p496）为参考文献与索引，本笔记不逐条转录
> - **p487 ~ p492：参考文献（Bibliography）。** 作者说明："在以下网址可以找到这份参考文献的在线版本：`https://martinfowler.com/books/refactoring-bibliography.html`。本参考文献中很多条目都指向 'bliki'——这是 martinfowler.com 网站的一个栏目，我在其中简要介绍了一些软件开发中用到的词汇。在撰写本书的过程中，我决定不把这些名词解释放在本书正文中，而是引导读者去 bliki 查看。"
>   语料中出现的条目示例：`[Ambler & Sadalage]`《Refactoring Databases》(2006, ISBN 0321293533)、`[Beck SBPP]`《Smalltalk Best Practice Patterns》(1997, ISBN 013476904X)、`[Feathers]`《Working Effectively with Legacy Code》(2004, ISBN 0131177052)、`[Fields et al.]`《Refactoring Ruby Edition》(2009, ISBN 0321603508)、`[Ford et al.]`《Building Evolutionary Architectures》(2017, ISBN 1491986360)、`[Forsgren et al.]`《Accelerate》等。**其余条目本笔记不逐条展开。**
> - **p493：重构手法索引（按英文名排序）**，每条给出"英文名 / 中文名 / 原书印刷页码"。例如：`Split Variable 拆分变量 240`、`Split Loop 拆分循环 227`、`Split Phase 拆分阶段 154`、`Substitute Algorithm 替换算法 195`、`Replace Temp with Query 以查询取代临时变量 178`、`Replace Type Code with Subclasses 以子类取代类型码 362`、`Slide Statements 移动语句 223`、`Separate Query from Modifier 将查询函数和修改函数分离 306`、`Replace Superclass with Delegate 以委托取代超类 399`。**页码均为原书印刷页码，与正文 `<<<PAGE n>>>` 编号体系并列，不做换算。本索引不逐条转录。**
> - **p495 ~ p496：坏味道与重构手法速查表**（坏味道英文名 / 中文名 / 页码 / 常用重构）。**本笔记不逐条转录**；复习时若需"从坏味道反查该用哪个手法"，直接查原书第 495-496 页此表即可。

---

## 复习检查清单

> [!question] 全书自测（合上书能答出来才算过关，共 40 题）
> **第 6 章 第一组重构**
> 1. 提炼函数时，作者说"对于我来说，最关键是**什么**"？什么时候不该提炼（什么时候内联更好）？
> 2. 提炼变量的动机里，作者提到的两个方向分别是什么？反向手法是什么？
> 3. 改变函数声明的**迁移式做法**有哪几步？为什么要"先提炼、再内联"？
> 4. 封装变量为什么要"先复制数据、再搬移设值函数"？不可变数据为什么可以不封装？
> 5. 引入参数对象的价值在哪？函数组合成类 与 函数组合成变换 如何取舍？
> 6. 拆分阶段的关键产物是什么（中间数据结构）？
>
> **第 7 章 封装**
> 7. 封装记录时，为什么要保留一个"原始数据的副本"？嵌套记录怎么封装？
> 8. 封装集合的原则是什么（为什么不能直接返回内部集合本身）？
> 9. 以对象取代基本类型：什么时候一个基本类型该变成对象？
> 10. 提炼类 与 内联类 的触发信号分别是什么？
> 11. 隐藏委托关系 与 移除中间人 是反向的——什么时候该隐藏、什么时候该移除？
>
> **第 8 章 搬移特性**
> 12. 搬移函数的判断标准是什么（什么叫"上下文"）？嵌套函数 vs 类间搬移的做法差异？
> 13. 搬移字段的三个信号是什么？搬移字段到共享对象时，什么情况下**就不能重构成了**？
> 14. 搬移语句到函数 与 搬移语句到调用者 各自的做法中，"提炼 + 内联 + 改名"的顺序是什么？
> 15. 移动语句的四条"不允许"分别是什么？为什么"命令与查询分离"对这个手法价值不大？
> 16. 拆分循环为什么值得"执行两次循环"？作者的建议是什么？
> 17. 以管道取代循环的做法要点是什么？为什么作者让结尾分括号单占一行？
> 18. 移除死代码：作者对"版本控制系统普及后是否还需要保留注释掉的代码"的态度是什么？
>
> **第 9 章 重新组织数据**
> 19. 拆分变量时，什么情况下**不该拆**（结果收集变量的判据是什么）？为什么新变量要声明为 `const`？
> 20. 字段改名的"最重量级做法"要动哪 4 个地方？为什么作者说它反而**降低**了难度？
> 21. 不可变数据结构下，字段改名有什么捷径？为什么可变数据结构不能这么做？
> 22. 以查询取代派生变量时，为什么要**先加断言**再替换读取点？"对象风格"与"函数风格"如何取舍？
> 23. 多个数据来源导致断言必然失败时，必须先做哪个手法？
> 24. 引用对象 vs 值对象：更新内部对象属性时的操作差异是什么？什么情况下**不该**把引用改成值？
> 25. JavaScript 在实现"值对象"上的短板是什么？作者怎么解决？
> 26. 将值对象改为引用对象必然引入什么？作者对全局仓库对象的警告是什么？
>
> **第 10 章 简化条件逻辑**
> 27. 分解条件表达式其实只是哪个手法的应用场景？提炼的顺序是什么？
> 28. 合并条件表达式的第一个前置检查是什么？有副作用时先做哪个重构？顺序执行用 `||` 还是 `&&`？
> 29. 卫语句传递的语义与 `if/else` 有何不同？作者对"单一出口"规则的态度是什么？
> 30. 反转条件时，作者为什么不接受在卫语句里留一个逻辑非？
> 31. 以多态取代条件表达式的两种适用场景？作者对"所有条件逻辑都该用多态"的态度？
> 32. 引入特例的三种形态（特例类 / 字面量 / 变换）分别在什么输入下选用？特例对象的可变性要求？
> 33. "特例对象需要返回关联对象"时的一般原则是什么？
> 34. 断言的三条性质是什么？作者说"只有当我认为断言绝对不会失败的时候，我才会使用断言"——为什么？
> 35. 外部数据输入的校验能用断言实现吗？
>
> **第 11 章 重构 API**
> 36. 命令与查询分离（CQS）规则是什么？作者对它的态度？**缓存**算不算破坏 CQS？
> 37. 判断"标记参数"的两条标准是什么？多个标记参数时作者的信号是什么？
> 38. 保持对象完整：新函数为什么要用 `xxNEW` 这种怪前缀？什么时候**不想**用本手法？
> 39. 以查询取代参数 与 以参数取代查询 的取舍核心是什么（引用透明性 / 责任分配）？
> 40. 移除设值函数的**放弃条件**是什么？以命令取代函数 vs 以函数取代命令，作者的"95%"建议是什么？
>
> **第 12 章 处理继承关系**
> 41. 函数上移最麻烦的一点是什么？作者对 `monthlyCost` 未声明的问题推荐什么"陷阱"？
> 42. 判断若干字段是否重复的唯一办法是什么？动态语言下字段上移通常是什么的必然结果？
> 43. 构造函数本体上移为什么不能直接用"提炼函数 + 函数上移"？遇到无法简单提升的公共代码怎么办？
> 44. 函数下移 / 字段下移的适用前提是什么？超类不知道哪些子类需要时怎么办？
> 45. 以子类取代类型码：直接继承 vs 间接继承各有什么限制？作者的"偏执"验证法是什么？
> 46. 移除子类的做法里，为什么要先把构造函数包装成工厂函数、把 `instanceof` 搬进超类？
> 47. 提炼超类 vs 提炼类，怎么选？选错了有什么后悔药？
> 48. 以委托取代子类时，**无穷递归陷阱**是如何产生的？作者的两种解法及偏好？
> 49. 作者对"显式类型检查（`instanceof NorwegianBlueParrotDelegate`）"的评价是什么？正解是什么？
> 50. 以委托取代超类的两个"合理继承"判据是什么？"类型与实例名不符实"指什么？

> [!tip] 复习路线建议
> 1. **先背目录表**：61 个手法的名字 + 英文名 + 反向重构，这是索引。
> 2. **再背"症状 → 手法"**：本文每个章节末尾的速查表（第 9 章、第 10.5、第 11.9/11.10、第 12.10/12.11 都有）。
> 3. **最后看范例代码**：每个手法只记"起点一帧 + 终点一帧"，做法步骤记关键词（提炼 / 内联 / 改名 / 搬移 / 断言 / 工厂）。
> 4. **易错点单独过一遍**：所有 `[!warning]` 块。

---

## 相关笔记

- **重构**
- **代码坏味道**
- **提炼函数**
- **内联函数**
- **封装**
- **命令与查询分离**
- **引用透明性**
- **值对象**
- **不可变数据**
- **多态**
- [[设计模式]]
- **工厂函数**
- **委托与继承**
- **断言与防御式编程**
- [[单元测试]]
- [[JavaScript]]
- **软件工程**
- **代码质量**
- **整洁代码**
- **Martin Fowler**

